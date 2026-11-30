# Design decisions

This revision organizes and completes the existing draft. It leaves
[Motivation.md](./Motivation.md) unchanged and preserves the standard service
identifiers, cryptographic byte layouts, and existing deterministic vectors.

| Decision | Reason and effect |
|---|---|
| Use modules with specifications, inputs, outputs, pseudocode and diagrams | Explicit boundaries support independent implementation and monolith, component or process composition. |
| Define a minimum useful node profile | Identity, Cryptography, Transport, Peer Control, Ledger, Board, Services and Storage provide paid retention/recovery; Node API and other families are optional. |
| Require Services alongside Storage | Schema, invocation, check and settlement coordination are necessary to use the required resource service. |
| Separate local persistence from the paid Storage service | Ledger, keys and other family stores can start and recover without buying leases or creating circular dependencies. |
| Distinguish shared codecs from optional runtimes | File catalogs use Discovery's share-record format without needing an indexer; configured contacts suffice for core bootstrap. |
| Define recoverable local coordination across stores | Split processes preserve service/accounting invariants through prepared effects, durable decisions and idempotent status/commit ports. No generic peer replay or atomic fair exchange is added. |
| Rename Network to Transport and Encryption to Cryptography | The former handles streams; the latter also signs and hashes. |
| Rename Open Social Messaging to Public Feeds and Page to Static Pages | Clearer documentation names; wire identifiers stay unchanged. |
| Add Peer Protocol | Defines previously missing metadata, invocation, streaming, quote, check, and ledger-control messages. |
| Keep the seven service families separate | Their ownership, addressing, persistence, and verification rules differ. |
| Keep issuer-specific credits and local trust | Preserves mutual contribution without a global currency or reputation authority. |
| Specify spending versus issuing credits | Wanted work can pay with requester-issued credits without a fictitious self-balance. |
| Keep one 121-byte transfer layout | Resolves contradictory transfer layouts and removes invented expiry/nonce fields from pseudocode. |
| Permit metering only for Computation | Reconciles its bounded final charge with the common pre-agreed-price rule. |
| Allow advisory retry timing on temporary refusals | An optional `retryAfterSeconds` on `resource_limit` lets requesters back off and retry pre-acceptance refusals without guessing, and rate limits refuse exchanges instead of silently closing connections that carry accepted work. |
| Add Hosted Publications as a new service | Pages and Feeds define the provider as the publisher, so phones that cannot accept connections cannot publish. A new `cr2se.hosted-publication` service lets any provider host publisher-signed, optionally audience-encrypted pages and feed posts by reusing Messaging placement rules; existing Pages and Feeds stay valid and unchanged. |
| Accept Hosted Publications version 1 | Accepted after an independent implementation (TalkSphere) covered HP-01..HP-15 with the vectors. Restricted manifest entries size and hash the stored envelope; one host never holds equal sequences of one kind, so HP-05 seeds distinct sequences. Not in version 1: hiding audience encryption keys from hosts (the envelope lists recipients, a stated metadata leak), retraction tombstones and a cross-host latest-version hint (absence proves nothing; readers query several hosts). |
| Distinguish rejection from uncertain completion | Lost responses cannot safely imply rollback of a durable remote operation. |
| Define local authentication, versioning, and blob handles | Removes Node API placeholders without coupling clients to filesystem paths or one language. |
| Treat metadata exchanges as bounded control traffic | Makes bootstrap possible while keeping resource services priced. |
| Correct Discovery and Messaging pseudocode | Aligns record hashes, cursors, included checks, renewal, receipts, and release credits with the service specifications. |
| Align Discovery keys, record times and candidate groups | The identity key is the raw ID, records need issuedAt < expiresAt, and a candidate's tied address records are returned together within indexerLimit, so a referral cannot hide equivocation ([#17](https://github.com/beothorn/CR2SE/issues/17), [#18](https://github.com/beothorn/CR2SE/issues/18), [#19](https://github.com/beothorn/CR2SE/issues/19)). |
| Report a lost Discovery placement distinctly | `discovery_record_unavailable` lets a retention check fail on lost bytes without confusing that with a refused, already consumed allowance, so indexers stay accountable for paid retention ([#20](https://github.com/beothorn/CR2SE/issues/20)). |
| Locate shares before paying and keep catalog pages current | File Sharing pseudocode looks the share up before any reservation, requires the 70-byte manifest bound, and returns only current positive host-signed catalog records with `more` ([#22](https://github.com/beothorn/CR2SE/issues/22), [#23](https://github.com/beothorn/CR2SE/issues/23)). |
| Give shareUnavailable a wire code | `share_unavailable` lets a downloader learn that one host lacks a share without confusing it with a concealed refusal; a host may still conceal with `not_available`, which asserts nothing ([#21](https://github.com/beothorn/CR2SE/issues/21)). |
| Add hash-tree manifests as File Sharing version 2 | A version 1 manifest lists 32 bytes per piece and moves in one unresumable invocation, so share size depended on piece size. Version 2 records one RFC 9162 piece root per file and returns a range proof (at most 64 hashes, unpriced) with each download, so every piece is verified on arrival from any host and the manifest depends only on file count and names. Version 1 is unchanged; each offering serves only its own manifest version, and Discovery records need no version field because the share ID commits to it ([#24](https://github.com/beothorn/CR2SE/issues/24)). |
| Time and bound Computation result text | Conversion of the evaluation value to result text is inside the timed, billed interval, because it can run requester code; a throwing conversion is `executionError` and an unfinished one `timeLimitReached` ([#25](https://github.com/beothorn/CR2SE/issues/25)). Offerings advertise `maximumResultBytes`, and a longer result is a billed `executionError`, so an oversized result is never free computation ([#26](https://github.com/beothorn/CR2SE/issues/26)). |

This is a draft revision, not a claim of compatibility with an already deployed
version 1 implementation. The new peer binding and completed local API need
independent interoperability testing before a stable release is declared.

## Deliberate boundaries

- There is no global consensus, automatic arbitration, or atomic fair exchange
  across two or three peers. Third-party settlement can remain unsettled.
- There is no transparent identity recovery or rotation. Backups are necessary.
- There is no automatic lease replication, free broadcast, or guaranteed discovery.
- There is no generic NAT traversal or relay service in version 1. An already
  usable TCP route is required.
- Computation selects an explicit language/version and its evaluation semantics.
  This does not select the language used to implement a node or client. A
  different result convention, such as captured stdout, needs a custom contract.
- Public content stays public. Paid access limits participation and resource use;
  it cannot stop an authorized reader from copying the bytes elsewhere.
- Key portability alone is insufficient for data recovery. Lease references and
  encryption metadata must survive too.

These boundaries are stated so a PoC can test the intended features without
depending on mechanisms the protocol has not defined.
