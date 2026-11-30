# Public File Sharing pseudocode

This document translates [Public File Sharing specification](../README.md) into
implementation-neutral algorithms. The specification remains authoritative.
Manifests, paths, lengths, catalog records, and downloaded bytes are untrusted.

## 1. Constants, terms, and exact prices

```text
SERVICE_ID = "cr2se.public-file-sharing"
SERVICE_VERSION = 1
PRICING_MODEL = "cr2se.public-file-sharing.v1"
SHARE_ID_SIZE = 32

Terms:
    minimumPrice; manifestByteFactor; downloadByteFactor; catalogPrice
    maximumManifestBytes; maximumDownloadBytes; maximumFiles
    maximumCatalogResults; maximumCatalogRecordLifetimeSeconds
    maximumCatalogClockSkewSeconds

function ceilFraction(n, d): require d > 0; return (n + d - 1) div d
function manifestPrice(N, t):
    return uint64Fit(max(t.minimumPrice,
        ceilFraction(BigInt(N)*t.manifestByteFactor.n,
                     t.manifestByteFactor.d)))
function downloadPrice(D, t):
    return uint64Fit(max(t.minimumPrice,
        ceilFraction(BigInt(D)*t.downloadByteFactor.n,
                     t.downloadByteFactor.d)))
```

Offering validation requires the exact service/version/model, identity
precondition, no fixed `price`, all pricing and `info` fields, positive
nonzero denominators, `minimumPrice` and `catalogPrice` of at least one, and the
specified bounds (including manifest >= 70 and download >= 16384). Calculate
prices at advertised maxima using arbitrary precision and reject overflow.

## 2. Canonical manifests

```text
function buildManifest(pieceSize, inputFiles):
    require pieceSize satisfies the specification bounds
    files = []
    for source in inputFiles:
        path = validateCanonicalComponentPath(source.path)
        stream source exactly once into consecutive pieces of at most pieceSize
        record piece hashes = SHA256(each exact piece)
        record fileSize and fileHash = SHA256(all exact file bytes)
        files.append(record)
    sort files by canonical component-by-component byte ordering
    reject duplicate paths and file count overflow
    encoded = encodeManifestV1Exactly(files, pieceSize) // fixed tags/BE widths
    require parseManifestV1(encoded) reproduces the same records
    return {manifest: encoded, shareId: SHA256(encoded)}

function parseAndValidateManifest(bytes, terms):
    require length(bytes) <= terms.maximumManifestBytes
    parse version, pieceSize, fileCount, records with checked arithmetic
    require fileCount in 1 .. terms.maximumFiles
    validate UTF-8 components, component lengths, hashes, piece counts,
            file-size/piece-size consistency, canonical ordering, and EOF
    require encodeManifestV1Exactly(parsed) == bytes
    return parsed
```

The canonical field layout and tags are exactly those in the normative
specification; implementations must not substitute JSON, platform paths,
locale sorting, hex hashes, or native-endian integers.

## 3. Hosting and manifest retrieval

```text
function hostShare(manifestBytes, fileSource, terms):
    manifest = parseAndValidateManifest(manifestBytes, terms)
    verify every file size, file hash, piece boundary, and piece hash
    snapshot = durableImmutableSnapshot(manifestBytes, fileSource)
    shareStore.publishAtomically(SHA256(manifestBytes), snapshot)

function manifestOperation(requester, offering, input):
    require input.operation == "manifest"
    require length(input.shareId) == 32
    require 70 <= input.maximumManifestBytes <= offering.maximumManifestBytes
    snapshot = shareStore.open(input.shareId) or fail shareUnavailable
    require SHA256(snapshot.manifest) == input.shareId
    require length(snapshot.manifest) <= input.maximumManifestBytes
    price = manifestPrice(length(snapshot.manifest), offering)
    agreeAndReserve(requester, offering.creditIssuer, price)
    returnAndCommitExactly({operation:"manifest", shareId:input.shareId,
        manifest:snapshot.manifest, price:price})
```

Share existence is checked before acceptance. Failure or an incomplete output
releases the reservation and is not charged.

## 4. Piece download

```text
function downloadOperation(requester, offering, input):
    require input.operation == "download"
    require length(input.shareId) == 32
    // Locate the share before acceptance; its stored manifest is the validated one.
    snapshot = shareStore.open(input.shareId) or fail shareUnavailable
    manifest = snapshot.validatedManifest
    file = manifest.files[input.fileIndex] or fail InvalidRange
    require input.pieceCount > 0
    range = checkedConsecutivePieceRange(
        file, input.firstPiece, input.pieceCount)
    D = exactLogicalByteLength(range) // final piece may be shorter
    require 1 <= D <= offering.maximumDownloadBytes
    price = downloadPrice(D, offering)
    agreeAndReserve(requester, offering.creditIssuer, price)
    bytes = snapshot.readExactFileRange(input.fileIndex, range)
    require length(bytes) == D
    returnAndCommitExactly({operation:"download", shareId:input.shareId,
        fileIndex:input.fileIndex, firstPiece:input.firstPiece,
        pieceCount:input.pieceCount, data:bytes, price:price})

function verifyDownload(manifest, output):
    split output.data at manifest-defined piece boundaries
    require every SHA256(piece) equals its manifest piece hash
    if complete file assembled:
        require its length and SHA256 equal file record
    return PASS; on mismatch return FAIL; unavailable data returns INCONCLUSIVE
```

Downloaders write only beneath a selected root, reject traversal and path
collisions, use temporary files, verify before atomic publication, and do not
follow unsafe links.

## 5. Catalog and checks

```text
function catalogOperation(requester, offering, afterShareId, limit, now):
    require 1 <= limit <= offering.maximumCatalogResults
    page = catalog.positiveShareRecordsOrderedByShareId(
        exclusiveAfter = afterShareId, limit = limit + 1)
    records = first limit entries of page
    more = length(page) > limit
    for record in records:
        Discovery.validateShareRecord(record)
        require record.hostId == localIdentityId
        require record.available
        require record.issuedAt <= now + maximumCatalogClockSkewSeconds
        require record.expiresAt > now
        require record.expiresAt - record.issuedAt
                <= maximumCatalogRecordLifetimeSeconds
        require shareStore currently hosts record.shareId
    agreeAndReserve(..., offering.catalogPrice)
    returnAndCommitExactly({operation:"catalog", catalogAt:now,
                            shareRecords:records, more:more,
                            price:offering.catalogPrice})
```

Manifest check validates canonical encoding and `SHA256(manifest)==shareId`.
Download check validates the selected piece hashes. Catalog check validates
canonical signed positive Discovery records, ordering, bounds, provider, time,
and returned price. Complete contradictory evidence is `FAIL`; missing data or
a local limit is `INCONCLUSIVE`. Checks are local and add no charge.

## 6. Version 2 piece trees and range proofs

Version 2 ([specification section 23](../README.md#23-version-2-service-hash-tree-manifests))
uses `SERVICE_VERSION = 2` with the same pricing model. Its manifest records a
piece root per file instead of piece hashes, and its download output carries a
range proof.

```text
function largestPowerOfTwoBelow(m): // m >= 2
    k = 1
    while 2*k < m: k = 2*k
    return k

function treeHash(D, lo, hi):          // RFC 9162 Merkle Tree Hash
    if hi == lo: return SHA256(empty)
    if hi - lo == 1: return SHA256(0x00 || D[lo])
    k = largestPowerOfTwoBelow(hi - lo)
    return SHA256(0x01 || treeHash(D, lo, lo+k) || treeHash(D, lo+k, hi))

function rangeProof(D, lo, hi, a, b):   // returned pieces [a, b)
    if b <= lo or hi <= a: return [treeHash(D, lo, hi)]
    if a <= lo and hi <= b: return []
    k = largestPowerOfTwoBelow(hi - lo)
    return rangeProof(D, lo, lo+k, a, b) || rangeProof(D, lo+k, hi, a, b)

function verifyRange(pieceRoot, n, a, b, leaves, proofBytes):
    require length(proofBytes) mod 32 == 0
    hashes = split proofBytes into 32-byte values; next = 0
    function root(lo, hi):
        if b <= lo or hi <= a:
            require next < length(hashes); next = next + 1
            return hashes[next - 1]
        if a <= lo and hi <= b: return treeHash(leaves, lo - a, hi - a)
        k = largestPowerOfTwoBelow(hi - lo)
        left = root(lo, lo + k); right = root(lo + k, hi)
        return SHA256(0x01 || left || right)
    computed = root(0, n)
    require next == length(hashes) and computed == pieceRoot
```

Recursion depth is at most 33, and the proof never exceeds 64 hashes.

```text
function buildManifestV2(pieceSize, inputFiles):
    as buildManifest, but for each file stream its pieces into an incremental
    tree builder (one pending subtree hash per level) and record
    pieceRoot = treeHash(pieceHashes, 0, pieceCount) instead of the hashes
    encoded = encodeManifestV2Exactly(files, pieceSize)   // version byte 2
    return {manifest: encoded, shareId: SHA256(encoded)}

function parseAndValidateManifestV2(bytes, terms):
    as parseAndValidateManifest with version byte 2 and file records of
    (components, fileSize, pieceCount, pieceRoot, fileHash)
    require pieceCount matches fileSize and pieceSize
    require pieceCount > 0 or pieceRoot == SHA256(empty)

function downloadOperationV2(requester, offering, input):
    as downloadOperation, with the share located under a version 2 offering
    proof = rangeProof(snapshot.verifiedPieceHashes(input.fileIndex), 0, n,
                       input.firstPiece, input.firstPiece + input.pieceCount)
    returnAndCommitExactly({...version 1 download output..., proof: proof})

function verifyDownloadV2(manifest, output):
    split output.data at manifest-defined piece boundaries
    leaves = SHA256(each piece)
    verifyRange(file.pieceRoot, file.pieceCount, output.firstPiece,
                output.firstPiece + output.pieceCount, leaves, output.proof)
    mark the pieces (and optionally their leaves) verified
    if complete file assembled: require its length and SHA256 equal file record
    return PASS; contradiction returns FAIL; unavailable data returns INCONCLUSIVE
```

A host serves `verifiedPieceHashes` and interior tree hashes from a retained
tree it has checked against the piece root, never from unverified storage.
