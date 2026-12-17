# Crypto-agility and the move away from P-256

**Authors:**

- Sarah Amandusson, Digg, Sweden
- Leif Johansson, SIROS Foundation, Sweden
- Lal Chandran, iGrant.io, Sweden
- George J Padayatti, iGrant.io, Sweden
- Foteinos Mergoupis-Anagnou, GRNET, Greece

*Supporting analysis: [Crypto-agility and post-quantum readiness analysis](crypto-agility-analysis.md)*

## Context

Almost every trust relationship in WE BUILD rests on elliptic-curve signatures, mostly ECDSA with P-256 (ES256): issuer signatures on SD-JWT VC and mdoc, the certificates of Relying Parties and Attestation Providers, trusted lists, device-bound keys in Wallet Units, and the qualified certificates, signatures and seals of QTSPs.

In December 2026 that basis changed:

- On 2 December, the US Office of the National Cyber Director, NSA and CISA stated that newly disclosed discoveries affect the security of some cryptography in use today, and urged a faster move to post-quantum cryptography. Eight technology companies backed the statement the same day. No algorithms were named.
- On 3 December, Google announced that Chrome will stop trusting certificate authority (CA) keys using ECDSA P-256 from 15 March 2027, and encouraged moving server keys off P-256 and enabling hybrid ML-KEM key exchange.
- On 10 December, Apple's Root Program policy v2.1 stopped new subordinate CA certificates with P-256 keys, stops P-256 CA keys from signing subscriber certificates from 15 January 2027, and blocks all CA certificates with P-256 keys, for every trust purpose, from 15 March 2027.
- Mozilla Firefox and Microsoft Edge set the same date, 15 March 2027. Windows removes trust in P-256 root CAs earlier, on 23 February 2027.

This is no longer only a long-term post-quantum question. From 15 March 2027, during the pilots, any WE BUILD endpoint whose publicly trusted TLS certificate chains through a P-256 CA key will fail in Chrome, Firefox, Edge and on Apple devices. Windows rejects chains to a P-256 root from 23 February 2027. The CSs are not ready for a change of algorithm: CS-002 requires "strict adherence to P-256 (secp256r1) with ES256 for signing", while CS-004 and CS-005 already allow ES256, ES384 and ES512.

The weaknesses have not been published, so we do not know whether larger curves such as P-384 are safe or only buy time. The industry is using P-384 (CNSA 1.0) and RSA ≥ 3072 as the interim replacement for CA keys. Post-quantum signatures (ML-DSA) are registered for JOSE and COSE (RFC 9964) and included in ETSI TS 119 312 V2.1.1, and some phones now support ML-DSA keys in secure hardware. The gaps are in hybrid (composite) signatures, in support in SD-JWT VC, mdoc and the ETSI signature formats and their implementations, and in device coverage.

The trade-off: changing algorithms now costs work during the pilots and may conflict with the CS set frozen for MS17 (#415). Not changing them risks failing endpoints from February 2027 and leaves no path to post-quantum cryptography.

## Decision

1. **Crypto-agility in every WBCS.** A WBCS MUST NOT exclusively support a single signature or key agreement algorithm. It MUST identify algorithms by their registered identifiers (JOSE `alg`, COSE algorithm, X.509 signature algorithm), state for each object (request, credential, key binding, response encryption) which algorithms an implementation MUST accept, and state how a new algorithm is added. Where a profile fixes one algorithm today (for example HAIP for response encryption), implementations SHOULD be ready for an update of that profile. Wording such as "strict adherence to P-256" is removed at each CS's next version.
2. **Verifiers and Wallet Units MUST minimally accept P-384 and ES384.** In the next version of each affected CS, verifiers, Wallet Units and Attestation Providers MUST be able to validate ES384 (P-384) signatures and certificate chains, in addition to ES256.
3. **No new P-256 CA keys.** CAs and trusted list operators run for WE BUILD (including the Access CA, registration certificate issuers and trusted list signers) MUST NOT create new CA or signing keys on P-256. They use P-384. A new key is used only when verifiers and Wallet Units can validate it (point 2). Existing P-256 CA keys and trusted list signing keys are replaced in a planned rotation; the date is set with the Trust group.
4. **Public TLS endpoints ready by 23 February 2027.** Every pilot participant MUST make sure that the publicly trusted TLS certificate chains of its issuer, verifier, wallet backend and QTSP endpoints contain no P-256 CA key before 23 February 2027, when Windows removes trust in P-256 roots. Browsers and Apple devices follow on 15 March 2027. This point covers the browser and operating system root programs; WE BUILD's own CAs are covered by point 3. Participants SHOULD enable hybrid ML-KEM key exchange (X25519MLKEM768) where their TLS stack supports it. This is an operational requirement set outside WE BUILD; it is checked in the ITB, with the clients that call the endpoints, and at interop events.
5. **Attestation Providers SHOULD use P-384 for new issuer keys** held on the server side (HSM or KMS). ES256 remains allowed for issuer signatures during the pilots.
6. **Device-bound keys stay on P-256 during the pilots.** Hardware support for other algorithms is emerging, but not yet across the devices, formats and certifications the pilots rely on. The risk is limited by short-lived attestations and fast revocation, and tracked as an open topic. This point does not apply to Business Wallet keys held in an HSM or KMS.
7. **QTSPs and long-term signatures.** For new keys used for qualified certificates, electronic seals, signatures, timestamps and QERDS evidence, QTSPs in WE BUILD SHOULD use P-384 or RSA ≥ 3072. Signed objects that must stay verifiable for years SHOULD be protected by preservation measures (for example archive timestamps at the LTA level of each format, applied while the original algorithm is still trusted and made with a stronger key). The QTSP group is asked to confirm what is feasible under the ETSI standards and their supervisory bodies.
8. **Post-quantum target.** Issuers, verifiers and wallet providers SHOULD support ML-DSA for signatures and ML-KEM for key agreement, combined with a classical algorithm (hybrid) during the transition. ML-DSA is already registered for JOSE and COSE (RFC 9964). WE BUILD adopts them when hybrid (composite) signatures are specified for JOSE and COSE, and when SD-JWT VC, mdoc, the ETSI signature formats and their implementations support them, starting where no phone hardware is involved (issuer signatures, trusted lists, relying party certificates).
9. **MS17 is not changed.** This ADR does not change the CS set or versions agreed for MS17. Points 1, 2, 3 and 5 apply from the next CS versions, as a security-driven change under the ADR "Baseline protocols, formats and versions" (#393). Point 7 applies now as guidance, as the QTSP group confirms what is feasible. Point 4 applies now, because the external deadline does not move, and can be sent to all partners as an operational notice before this ADR is approved. WE BUILD's own CAs and trusted lists do not rely on browser trust, so they keep P-256 during MS17. Validation comes first: new P-384 keys (points 3 and 5) are used only after verifiers and Wallet Units can validate them (point 2).

## Consequences

What becomes easier:

- Public endpoints keep working after the Windows, browser and Apple dates in February and March 2027.
- A later move to post-quantum or hybrid signatures needs a new algorithm identifier, not a redesign of every CS.
- QTSPs and Attestation Providers can rotate to stronger keys without breaking verifiers.

What becomes more difficult:

- Every CS that names algorithms needs a revision, and test cases for ES384 must be added to the ITB.
- Wallet Units and verifiers must support more than one curve.
- The rotation of CA and trusted list signing keys within WE BUILD's own trust infrastructure must be planned and communicated.
- QTSPs may depend on HSM support, certification and supervisory acceptance they do not control.

How we address the risks:

- The CS changes are made after MS17, so the frozen test set is not disturbed.
- The Trust group plans the CA rotation; the Testing group adds negative and ES384 tests, so that a fast move from P-256 to P-384 is tested before it is needed (cf. wp4-interop-test-bed#64). A realistic first test is an ES384 credential with an ES256 key binding.
- Validation support is in place before any new key is used.
- Gaps that WE BUILD cannot close (SCA and Dynamic Linking with new algorithms, post-quantum keys in phone hardware, ETSI updates) are reported to the Commission through the gap report.

## Advice

Once merged, this is our consortium’s decision. This does not mean all
participants agree it is the best possible decision. In the decision
making process, we have heard the following advice.

- yyyy-mm-dd, Name, Affiliation, Country: OK or summary of advice
