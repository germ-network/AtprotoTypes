# @germ-network/atprototypes

## 0.13.1

### Patch Changes

- [#89](https://github.com/germ-network/AtprotoTypes/pull/89) [`75cc51a`](https://github.com/germ-network/AtprotoTypes/commit/75cc51ab8e9d8b5ef3fddfc450a046a1f11b839b) Thanks [@germ-mark-llm](https://github.com/germ-mark-llm)! - Service endpoint validation also screens the host as WHATWG URL parsing reads it (the reading `URL.origin` uses), rejecting hosts it rewrites to blocked addresses or reserved names, or cannot parse.

## 0.13.0

### Minor Changes

- [#84](https://github.com/germ-network/AtprotoTypes/pull/84) [`c81a084`](https://github.com/germ-network/AtprotoTypes/commit/c81a084f2e46d00e32fbe53e96fdab4bb797a825) Thanks [@ThisIsMissEm](https://github.com/ThisIsMissEm)! - Raise the minimum Swift version to 6.3 and the minimum platforms to iOS 18 and
  macOS 15.

## 0.12.0

### Minor Changes

- [#81](https://github.com/germ-network/AtprotoTypes/pull/81) [`d1c4109`](https://github.com/germ-network/AtprotoTypes/commit/d1c4109116fb7668f7954d65c2888bf308504bc6) Thanks [@anna-germ](https://github.com/anna-germ)! - An `OptionalResultRequest` (getRecord, getBlob, resolveHandle) types a 404 whose body names one of its `notFoundCodes` as `.xrpcError(status: .notFound, …)`, as it already typed the 400. tranquil PDSes send a missing record as `404 RecordNotFound`, which surfaced as `.unrecognized(404)`. Adds the `ResponseParsing.notFoundErrors` requirement, defaulted.

## 0.11.0

### Minor Changes

- [#78](https://github.com/germ-network/AtprotoTypes/pull/78) [`630caa1`](https://github.com/germ-network/AtprotoTypes/commit/630caa1d07002e8199470fe3a6aef58b907ab933) Thanks [@germ-mark](https://github.com/germ-mark)! - Align public API names with Swift conventions, including `queryItems` and `rawValue`, while retaining deprecated compatibility accessors where practical. `QueryParametrizable` conformers must now implement `queryItems`; existing calls to `asQueryItems()` remain available as a deprecated forwarding method.

## 0.10.0

### Minor Changes

- [#75](https://github.com/germ-network/AtprotoTypes/pull/75) [`8d809ff`](https://github.com/germ-network/AtprotoTypes/commit/8d809ff90804ac1de8f1338fb807759e3acc13d8) Thanks [@germ-mark](https://github.com/germ-mark)! - `PutRecordOutput.commit`, `PutRecordOutput.validationStatus` and `DeleteRecordOutput.commit` are now optional, so a PDS no-op (identical record, or deleting a missing record) decodes. `PutRecordOutput.ValidationStatus` is now an open `RawRepresentable` struct with `.valid` and `.unknown`, so unrecognized values decode instead of throwing.

## 0.9.0

### Minor Changes

- [#73](https://github.com/germ-network/AtprotoTypes/pull/73) [`485bd1b`](https://github.com/germ-network/AtprotoTypes/commit/485bd1b365a7d457bbb03f34f6e0dd51d9a00b0e) Thanks [@germ-mark](https://github.com/germ-mark)! - Add a `did:plc` audit-log verifier: `Atproto.PLC.LogVerifying` in `AtprotoTypes` (the injection seam, with `Atproto.PLC.LogUnavailable` as the refuse-by-default conformer), and the real verifier in `AtprotoTypesVerify`. Given the signed operation log a relay serves, it checks that the genesis operation hashes to the DID, that every entry's CID is the SHA-256 of its DAG-CBOR bytes, that the `prev` chain is unbroken, and that every signature verifies under a rotation key the log itself established — then renders the document the last live operation implies. `AtprotoTypesVerifyMocks` gains `PLCFixture` for building such logs in a consumer's tests.

## 0.8.0

### Minor Changes

- [#71](https://github.com/germ-network/AtprotoTypes/pull/71) [`5167148`](https://github.com/germ-network/AtprotoTypes/commit/5167148b0a8674c797039d19495c0f6b77efbe04) Thanks [@germ-mark](https://github.com/germ-mark)! - Add `Atproto.RecordSwap` and `PutRecord.Input.Schema.init(…, swap:)`, so a `putRecord` can send `swapRecord: null` (the Lexicon spec distinguishes null from omitted; the reference PDS reads null as "no record may exist"). The existing `swapRecord: CID?` init encodes as before.

## 0.7.0

### Minor Changes

- [#69](https://github.com/germ-network/AtprotoTypes/pull/69) [`8e00dd8`](https://github.com/germ-network/AtprotoTypes/commit/8e00dd81013fef864de2b0f3dde7ad7fcbdc119b) Thanks [@germ-mark](https://github.com/germ-mark)! - Widen the `swift-crypto` dependency to `from: "5.0.0"`.

  Part of the org-wide move to swift-crypto 5. Builds and the full test suite
  (56 tests) pass against 5.0.0 unchanged.

## 0.6.1

### Patch Changes

- [#67](https://github.com/germ-network/AtprotoTypes/pull/67) [`9a3e063`](https://github.com/germ-network/AtprotoTypes/commit/9a3e0631a79f99f4f483ec9d1a5270fba3ef70dd) Thanks [@germ-mark](https://github.com/germ-mark)! - Fix build against GermConvenience 0.8.0, which split `HTTPDataResponse` out
  of the base `GermConvenience` library into a new `GermConvenienceHTTP`
  product. Adds the `GermConvenienceHTTP` product dependency and the matching
  import, and raises the floor to `from: "0.8.0"`.

  No public API change — this only restores buildability against current
  GermConvenience releases.

## 0.6.0

### Minor Changes

- [#66](https://github.com/germ-network/AtprotoTypes/pull/66) [`2114160`](https://github.com/germ-network/AtprotoTypes/commit/2114160dab3bf7ad91764dbf3f2bf3a8a8a10cbd) Thanks [@germ-mark](https://github.com/germ-mark)! - `ProofVerifying.verifyRecordProof` now returns `Atproto.Repo.RecordProof` (`.present(Proof)` / `.absent`) instead of `Proof`. A validly-signed MST proof that a record is _not_ in the repo at a path is a successful verification, not a failure — the commit is signed and DID-matched, and the MST proves the path empty. Previously this case threw `AtprotoTypesVerify`'s `ProofError.recordNotInTree`, a concrete error type no base-module caller can catch by type; now a caller distinguishes proof-of-absence from a verification failure without importing the verify module at all. Every other outcome (malformed proof, bad signature, wrong DID, incomplete CAR) still throws.

### Patch Changes

- [#64](https://github.com/germ-network/AtprotoTypes/pull/64) [`339a229`](https://github.com/germ-network/AtprotoTypes/commit/339a229403374166eb248e6165a37181dd250338) Thanks [@germ-mark](https://github.com/germ-mark)! - `RepoSigningKey(atprotoKeyIn:did:)` selected the `#atproto` verification method with `$0.id == "#atproto" || $0.id.hasSuffix("#atproto")`. The equality disjunct is dead: any id equal to `"#atproto"` also has that suffix, so the `hasSuffix` check alone decides every case. Simplified to the suffix match. Behavior-neutral — no change to which documents are accepted.

## 0.5.1

### Patch Changes

- [#60](https://github.com/germ-network/AtprotoTypes/pull/60) [`70591ec`](https://github.com/germ-network/AtprotoTypes/commit/70591ec6065c3b73dc2ee57fda4fd819f6de08b0) Thanks [@germ-mark](https://github.com/germ-mark)! - `Atproto.DIDDocument.VerificationMethod`'s memberwise initializer is now public, matching its `Service` sibling. Only code inside this package could construct one, so a resolver adapter in another package that is handed a signing key directly rather than a DID document — Slingshot's `resolveMiniDoc`, which returns `signing_key` on the wire — had no way to publish it and shipped `verificationMethod: []`. `AtprotoTypesVerify`'s `RepoSigningKey` then refuses every document that resolver produces, and since `optimizedResolve` races it against plc.directory, whether a repo proof verifies depends on which resolver wins.

## 0.5.0

### Minor Changes

- [#51](https://github.com/germ-network/AtprotoTypes/pull/51) [`3729867`](https://github.com/germ-network/AtprotoTypes/commit/372986720797b10388ceb87087a168133df19554) Thanks [@germ-mark](https://github.com/germ-mark)! - add EndpointPolicy so a development build can reach a loopback PDS over http

- [#51](https://github.com/germ-network/AtprotoTypes/pull/51) [`28b2294`](https://github.com/germ-network/AtprotoTypes/commit/28b2294fd480d6fbe142909b140c3ead8f7ecb30) Thanks [@germ-mark](https://github.com/germ-mark)! - reject non-https, loopback/private-range, reserved-TLD, and single-label PDS service endpoints

- [#54](https://github.com/germ-network/AtprotoTypes/pull/54) [`d0f526f`](https://github.com/germ-network/AtprotoTypes/commit/d0f526fb332656d24402776094b5ef31896782ad) Thanks [@germ-mark](https://github.com/germ-mark)! - `AtprotoTypesVerify` now verifies secp256k1 repo commit signatures, not just P-256 — a from-scratch, verify-only Swift port (field/scalar arithmetic, Jacobian point operations, SEC1 decompression, ECDSA), since most Bluesky accounts sign with this curve and swift-crypto has no k256 support. Checked against Wycheproof's secp256k1 test vectors and a P256K-backed differential oracle in `AtprotoTypesVerifyTests` (test-only dependency; nothing new ships in the product). `AtprotoTypesVerifyMocks`'s fixture signer is now a protocol (`RepoFixtureSigningKey`) instead of concrete P256, so a consumer's tests can build synthetic k256 repos too.

- [#54](https://github.com/germ-network/AtprotoTypes/pull/54) [`2ea1805`](https://github.com/germ-network/AtprotoTypes/commit/2ea1805462363028ecb23200a7ace679796fb439) Thanks [@germ-mark](https://github.com/germ-mark)! - Add `AtprotoTypesVerify` and `AtprotoTypesVerifyMocks`: CAR framing, DAG-CBOR, MST proof walking, CID recomputation, and P-256 repo commit-signature verification, plus fixture-building support for building synthetic signed repos in tests. Additive products — a consumer that never links the new products pays nothing for their existing (e.g. an App Clip target). The existing `AtprotoTypes` target gains one small addition of its own: an `Atproto.Repo` seam (`RecordPath`, `Proof`, `ProofVerifying`, `ProofUnavailable`) cheap enough for a space-constrained consumer to link even when it doesn't want the verifier itself.

- [#58](https://github.com/germ-network/AtprotoTypes/pull/58) [`bf05899`](https://github.com/germ-network/AtprotoTypes/commit/bf05899d911d2cb8d17155102bd05b2ec47daf34) Thanks [@germ-mark](https://github.com/germ-mark)! - Two fixes to `Atproto.DIDDocument`:

  `verified(expecting:did:)` shadowed its own `did:` parameter and never checked it, so the DID-matches-document-id check `Resolver.swift`'s own doc comment claims is enforced never actually ran. Both the synchronous and async (`verified(resolver:)`, now taking an optional `expectedDid:`) overloads check it and throw `documentIdMismatch` on a mismatch. Everywhere in the current call graph this was traced to be a provable no-op except one site (a plc.directory response accepted without comparing its `id` to the requested DID) — this closes that gap directly.

  `DIDDocument`'s decode was stricter than the canonical schema: `@context`, `verificationMethod`, `service`, and `VerificationMethod.publicKeyMultibase` are now optional, `@context` accepts a bare string as well as an array, and `Service.serviceEndpoint` is now `URL?` (an object-shaped endpoint, or a string that doesn't parse as a `URL`, decodes to `nil` rather than failing the whole document). PLC-issued documents hid this — plc.directory emits one uniform, tool-generated shape — but did:web documents are self-hosted and far more likely to be minimal or hand-authored.

### Patch Changes

- [#59](https://github.com/germ-network/AtprotoTypes/pull/59) [`8adbeca`](https://github.com/germ-network/AtprotoTypes/commit/8adbecaf892588406ac809110ffb11ccadf3506a) Thanks [@germ-mark](https://github.com/germ-mark)! - Fix the build: `AtprotoTypesVerify`'s `RepoSigningKey` still unwrapped `DIDDocument.verificationMethod` and `VerificationMethod.publicKeyMultibase` as non-optional after they became optional in the canonical-schema relaxation. Both absent cases now refuse with `noAtprotoSigningKey`, matching the existing empty-list behaviour, with regression tests for each.

- [#55](https://github.com/germ-network/AtprotoTypes/pull/55) [`17738ad`](https://github.com/germ-network/AtprotoTypes/commit/17738adb76eea59389a4c7bea10a6925c0e0086f) Thanks [@germ-mark](https://github.com/germ-mark)! - Screen PDS endpoint hosts without Network.framework, so the package builds on
  Linux and Android. Readings are unchanged on Apple platforms: dotted quads go
  through a reimplementation of `IPv4Address`'s grammar pinned by tests, every
  other v4 shape defers to the platform's `inet_aton` exactly as `IPv4Address`
  did, and IPv6 moves to `inet_pton`.

## 0.4.7

### Patch Changes

- [#49](https://github.com/germ-network/AtprotoTypes/pull/49) [`7575e37`](https://github.com/germ-network/AtprotoTypes/commit/7575e372c9a3cc839219febe9ae5e45baa40d0e6) Thanks [@germ-mark](https://github.com/germ-mark)! - preserve the body-decode error when a recognized response fails to parse

- [#48](https://github.com/germ-network/AtprotoTypes/pull/48) [`4036c82`](https://github.com/germ-network/AtprotoTypes/commit/4036c827e6a4a5294c66b248aec5999c92a03063) Thanks [@germ-mark](https://github.com/germ-mark)! - add JSONDecoder.atproto (dataDecodingStrategy .atprotoBase64) accepting the data model's unpadded base64, route XRPC response parsing through it, and emit $bytes unpadded

## 0.4.6

### Patch Changes

- [#45](https://github.com/germ-network/AtprotoTypes/pull/45) [`c695a72`](https://github.com/germ-network/AtprotoTypes/commit/c695a7200d59995ae48f2eb982617694494a22b3) Thanks [@germ-mark](https://github.com/germ-mark)! - add ref definition in support of a union protocol

## 0.4.5

### Patch Changes

- [#43](https://github.com/germ-network/AtprotoTypes/pull/43) [`28d0cf0`](https://github.com/germ-network/AtprotoTypes/commit/28d0cf00c2c7459a354913308beb1f554f98a400) Thanks [@germ-mark](https://github.com/germ-mark)! - adopt swift-libp2p/swift-bases.git

## 0.4.4

### Patch Changes

- [#41](https://github.com/germ-network/AtprotoTypes/pull/41) [`868f1a0`](https://github.com/germ-network/AtprotoTypes/commit/868f1a00c60d5aebcaa15db08965a8c52c27aefd) Thanks [@germ-mark](https://github.com/germ-mark)! - add public blob and link inits

- [#41](https://github.com/germ-network/AtprotoTypes/pull/41) [`03fdb71`](https://github.com/germ-network/AtprotoTypes/commit/03fdb71e3c79c61ce2c612e912dda76a0d8be1c3) Thanks [@germ-mark](https://github.com/germ-mark)! - reduce spurious atprotoIdentifier init throws

## 0.4.3

### Patch Changes

- [#38](https://github.com/germ-network/AtprotoTypes/pull/38) [`f3368e3`](https://github.com/germ-network/AtprotoTypes/commit/f3368e32aa93d34f1e187bc1b37149fd5f83b8cd) Thanks [@anna-germ](https://github.com/anna-germ)! - Enforce limit bounds on listRecords

## 0.4.2

### Patch Changes

- [#36](https://github.com/germ-network/AtprotoTypes/pull/36) [`f625409`](https://github.com/germ-network/AtprotoTypes/commit/f625409e52aaea1d83b58866bacd25b06d9fdd6f) Thanks [@germ-mark](https://github.com/germ-mark)! - Datetime is properly namespaced as a LexiconString

## 0.4.1

### Patch Changes

- [#34](https://github.com/germ-network/AtprotoTypes/pull/34) [`afecb9b`](https://github.com/germ-network/AtprotoTypes/commit/afecb9b789b69e641c2cc65a8a04b7829a832f4b) Thanks [@germ-mark](https://github.com/germ-mark)! - We must always verify the handle we get back from the did doc.

  To do this:

  - we make the parsed handle a private `unverifiedDidDoc` getter
  - we define a `Atproto.DiDDoc.Verified` object that contains the bare doc, a verified handle, and (for convenience), a typed DiD
  - We provide an asynchronous verifier taking a resolve closure, as well as a synchronous verifier if we started from a handle and already resolved it to the did.

  The async verifier requires a call to a handle resolver (to DiD), so we add the `com.atproto.identity.resolveHandle` lexicon)

  We also add a protocol for XRPC requests that define "NotFound" error codes, so we can share code (implemented in https://github.com/germ-network/AtprotoClient/pull/25) among calls that catch the specified "not found" errors and return an optional result

## 0.4.0

### Minor Changes

- [#23](https://github.com/germ-network/AtprotoTypes/pull/23) [`cac58f9`](https://github.com/germ-network/AtprotoTypes/commit/cac58f91f70376ca04af4111057804b54538c6ee) Thanks [@germ-mark](https://github.com/germ-mark)! - # Renaming

  - collect most types under the `Atproto` namespace
  - reserve `Lexicon` namespace for Lexicon definitions
  - Adopt nested naming where appropriate
    - e.g. XRPCRequest -> XRPC.Request

  # Mocks
  - make a new `AtprotoTypesMocks` target
    - This way, Tests and Previews can import
  - keep the `Mockable` target separate as it may get broken out into a higher package if needed in shared libraries
  - Downstream adopters can similarly make their own Mock target

  # Protocol Changes

  **Raw Representable** Many types here are represented over the wire as strings, but have restrictions applied at parse time. Each of them had boilerplate code to encode and decode from a bare String value in a JSON object

  In this PR, we conform these types to `RawRepresentable` (implicitly String), getting compiler synthesis of encoding and decoding.

  This also standardizes our accessor for the underlying string value as `.rawValue`. Unfortunately it also changes us to a failable initializer (`init?`) instead of throwing.

  - `Atproto.AnyRecordKey` shows how we still implement a throwing initializer and add logging to convert it to a failable init.

  **FixedString**

  - There are a number of situations where we want to decode a fixed value from JSON. e.g. `literal:self`. This doesn't map neatly to our synthesized coding. The previous implementation correctly encoded the fixed value, but never checked equality on decode, and adding it manually would be more boilerplate.

  What we needed was a type that would only successfully decode to the fixed string value. The default implementation of `Decode` for the protocol `FixedString` implements this check once.

  **NSID**
  NSID was previously typealiased as a string. While deferring further structure checking of NSID, we

  - define it as a concrete type to leave room for future structure checking
  - Separately define types for where NSID is used
    - `RecordId` and `Xrpc.EndpointId` protocols where NSID is used as format. Both are encoded (the former in the encoding of a record, the latter in the encoding of a procedure Input), so it's useful to conform it to `FixedString` to facilitate coding and decoding

### Patch Changes

- [#26](https://github.com/germ-network/AtprotoTypes/pull/26) [`49adc1b`](https://github.com/germ-network/AtprotoTypes/commit/49adc1ba7b3e1f8a9c06102e583f387319420442) Thanks [@anna-germ](https://github.com/anna-germ)! - Add format checking for Handle and ATURI inits

## 0.3.4

### Patch Changes

- [#31](https://github.com/germ-network/AtprotoTypes/pull/31) [`d591b88`](https://github.com/germ-network/AtprotoTypes/commit/d591b88d848ebd92e5b9d007ad3626452afd2bd7) Thanks [@anna-germ](https://github.com/anna-germ)! - Adjust datetime formatting rules

## 0.3.3

### Patch Changes

- [#29](https://github.com/germ-network/AtprotoTypes/pull/29) [`357543e`](https://github.com/germ-network/AtprotoTypes/commit/357543e67eee86f672d88051492c0ed723026f0d) Thanks [@anna-germ](https://github.com/anna-germ)! - Add Datetime object for ISO 8601 encoding

## 0.3.2

### Patch Changes

- [#27](https://github.com/germ-network/AtprotoTypes/pull/27) [`edd73f8`](https://github.com/germ-network/AtprotoTypes/commit/edd73f8cc74432ebc959aa7651e4eafdf59c818c) Thanks [@germ-mark](https://github.com/germ-mark)! - correctly parse bare data when result is a Data

## 0.3.1

### Patch Changes

- [#24](https://github.com/germ-network/AtprotoTypes/pull/24) [`7fd9ad0`](https://github.com/germ-network/AtprotoTypes/commit/7fd9ad0ddb245d937acebf26d14a403e6b919b57) Thanks [@anna-germ](https://github.com/anna-germ)! - Remove at:// from DID Doc handle getter

## 0.3.0

### Minor Changes

- [#21](https://github.com/germ-network/AtprotoTypes/pull/21) [`abb4eaa`](https://github.com/germ-network/AtprotoTypes/commit/abb4eaacbb0aaed5fa9ed587781fec9cd267da7e) Thanks [@germ-mark](https://github.com/germ-mark)! - remove duplicate AtIdentifier.Handle typealias

- [#21](https://github.com/germ-network/AtprotoTypes/pull/21) [`3405f4b`](https://github.com/germ-network/AtprotoTypes/commit/3405f4bd684a205395d7bffdfca78f650dca5f77) Thanks [@germ-mark](https://github.com/germ-mark)! - fix schema for Lexicon.Com.Atproto.Repo.DeleteRecord to specify required rkey

## 0.2.3

### Patch Changes

- [#19](https://github.com/germ-network/AtprotoTypes/pull/19) [`289cc57`](https://github.com/germ-network/AtprotoTypes/commit/289cc5759dd28284942b6ea0097e55af388b4d2f) Thanks [@germ-mark](https://github.com/germ-mark)! - Make LexiconBytes' CodingKeys public
  Make LiteralRecordKey Equatable
  Add default implementation of Codable to LiteralRecordKey
  Import HTTPTypes as a dependency
  Add LiteralRecordKey tests

## 0.2.2

### Patch Changes

- [#17](https://github.com/germ-network/AtprotoTypes/pull/17) [`2676c83`](https://github.com/germ-network/AtprotoTypes/commit/2676c831876836d61c504b40c0c6e4079ed7b195) Thanks [@germ-mark](https://github.com/germ-mark)! - allow PutRecordResult encoding, access to PutRecord Input Schema properties for testing, remove duplicate PutRecord lexicon definiton

## 0.2.1

### Patch Changes

- [#13](https://github.com/germ-network/AtprotoTypes/pull/13) [`b23c992`](https://github.com/germ-network/AtprotoTypes/commit/b23c99210d22187d6b1aa115fb1f167405cc89ce) Thanks [@anna-germ](https://github.com/anna-germ)! - Add AT URI type

- [#13](https://github.com/germ-network/AtprotoTypes/pull/13) [`0746bcc`](https://github.com/germ-network/AtprotoTypes/commit/0746bcc67b2ccbbdce8629d84300c47a82c30422) Thanks [@anna-germ](https://github.com/anna-germ)! - Make AtIdentifier Decodable

- [#15](https://github.com/germ-network/AtprotoTypes/pull/15) [`17e2176`](https://github.com/germ-network/AtprotoTypes/commit/17e21768474c3c80ed960b9d2fa6b975855c7891) Thanks [@germ-mark](https://github.com/germ-mark)! - Add a DefaultableRecordKey protocol for literal and TID record keys

- [#14](https://github.com/germ-network/AtprotoTypes/pull/14) [`eff8af3`](https://github.com/germ-network/AtprotoTypes/commit/eff8af3b115ae848fac1ce0ca82c05cf359bac4c) Thanks [@germ-mark](https://github.com/germ-mark)! - Change to a RecordKey Protocol, which has
  - a LiteralRecordKey protocol for literals
  - conformance for the AnyRecordKey, NSID, and TID Record key types

## 0.2.0

### Minor Changes

- [#11](https://github.com/germ-network/AtprotoTypes/pull/11) [`36c5500`](https://github.com/germ-network/AtprotoTypes/commit/36c5500959137da32d8ec8cbe9e00dfd4991725a) Thanks [@anna-germ](https://github.com/anna-germ)! - Add support for deleting records from repos

  This adds support for the com.atproto.repo.deleteRecord lexicon procedure. When using this package with AtprotoClient, the following code can be used to delete a record from the authenticated account's repository:

  ```
  try await call(
  	Lexicon.App.Bsky.Actor.GetProfile.self,
  	parameters: .init(
  		repo: .did(did),
  		rkey: rkey
  	)
  )
  ```

- [#11](https://github.com/germ-network/AtprotoTypes/pull/11) [`586171e`](https://github.com/germ-network/AtprotoTypes/commit/586171e020d409644ebfb4ce92773e893774b380) Thanks [@anna-germ](https://github.com/anna-germ)! - Add record key struct and replace record key typealias

### Patch Changes

- [#11](https://github.com/germ-network/AtprotoTypes/pull/11) [`290c344`](https://github.com/germ-network/AtprotoTypes/commit/290c3447e2c24ffa6545fde353ab574f43636e71) Thanks [@anna-germ](https://github.com/anna-germ)! - Add Atproto TID type

## 0.1.2

### Patch Changes

- [#9](https://github.com/germ-network/AtprotoTypes/pull/9) [`1c53ffa`](https://github.com/germ-network/AtprotoTypes/commit/1c53ffa69759fd022ca5fbf82a34d50da6c8244d) Thanks [@germ-mark](https://github.com/germ-mark)! - add a public init for Atproto.DiDDocument

## 0.1.1

### Patch Changes

- [#7](https://github.com/germ-network/AtprotoTypes/pull/7) [`4f3cc4b`](https://github.com/germ-network/AtprotoTypes/commit/4f3cc4bf65ab21834c2dfc74e1ffdc3779a567c0) Thanks [@germ-mark](https://github.com/germ-mark)! - correctly point to version 0.1.1 of GermConvenience instead of a branch

## 0.1.0

### Minor Changes

- [#2](https://github.com/germ-network/AtprotoTypes/pull/2) [`6f0e4cd`](https://github.com/germ-network/AtprotoTypes/commit/6f0e4cd2370dcf27d5ec9a5a856ca1aacefe597c) Thanks [@germ-mark](https://github.com/germ-mark)! - In this PR:

  - All XRPC calls get a `Parameters` type
  - Procedures get an `Input` type
  - We define an empty query params (which most procedures will use)
  - Rename the xrpc` Result` to `Output`
  - rename xrpc `acceptValue` -> `outputEncoding`

### Patch Changes

- [#3](https://github.com/germ-network/AtprotoTypes/pull/3) [`1326dc1`](https://github.com/germ-network/AtprotoTypes/commit/1326dc1004b61ed3f39a887e986a6d58408774f1) Thanks [@germ-mark](https://github.com/germ-mark)! - stacking on top of PR2, narrow xrpc response parsing for

  - the error codes defined in the api spec
  - the error values defined in lexicon
  - the error schema defined for atproto xrpc (https://atproto.com/specs/xrpc#error-responses)
