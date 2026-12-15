# Crypto-agility and the move away from P-256

**Authors:**

- Sarah Amandusson, Digg, Sweden
- Leif Johansson, SIROS Foundation, Sweden

*Supporting analysis: [Crypto-agility and post-quantum readiness analysis](crypto-agility-analysis.md)*

## Context

Almost every trust relationship in WE BUILD rests on elliptic-curve signatures, mostly ECDSA with P-256 (ES256): issuer signatures on SD-JWT VC and mdoc, the certificates of Relying Parties and Attestation Providers, trusted lists, device-bound keys in Wallet Units, and the qualified certificates, signatures and seals of QTSPs.

In December 2026 that basis changed:

- On 2 December, the US Office of the National Cyber Director, NSA and CISA stated that newly disclosed discoveries affect the security of some cryptography in use today, and urged a faster move to post-quantum cryptography. Eight technology companies backed the statement the same day. No algorithms were named.
- On 3 December, Google announced that Chrome will stop trusting certificate authority (CA) keys using ECDSA P-256 from 15 March 2027, and encouraged moving server keys off P-256 and enabling hybrid ML-KEM key exchange.
- On 10 December, Apple's Root Program policy v2.1 stopped new subordinate CA certificates with P-256 keys, stops P-256 CA keys from signing subscriber certificates from 15 January 2027, and blocks all CA certificates with P-256 keys, for every trust purpose, from 15 March 2027.

This is no longer only a long-term post-quantum question. From 15 March 2027, during the pilots, any WE BUILD endpoint whose TLS certificate chains through a P-256 CA key will fail on iPhones and in Chrome. The CSs are not ready for a change of algorithm: CS-002 requires "strict adherence to P-256 (secp256r1) with ES256 for signing", while CS-004 and CS-005 already allow ES256, ES384 and ES512.

The weaknesses have not been published, so we do not know whether larger curves such as P-384 are safe or only buy time. The industry is using P-384 (CNSA 1.0) and RSA ≥ 3072 as the interim replacement for CA keys. Post-quantum signatures (ML-DSA) are not yet available in the formats WE BUILD uses (JOSE/COSE, SD-JWT VC, mdoc, ETSI signature formats), and phone secure hardware does not support them.

The trade-off: changing algorithms now costs work during the pilots and may conflict with the CS set frozen for MS17 (#415). Not changing them risks failing endpoints from 15 March 2027 and leaves no path to post-quantum cryptography.

## Decision

1. **Crypto-agility in every WBCS.** A WBCS MUST NOT exclusively support a single signature or key agreement algorithm. It MUST identify algorithms by their registered identifiers (JOSE `alg`, COSE algorithm, X.509 signature algorithm), state which algorithms an implementation MUST accept, and state how a new algorithm is added. Wording such as "strict adherence to P-256" is removed at each CS's next version.
2. **Verifiers and Wallet Units MUST minimally accept P-384 and ES384.** In the next version of each affected CS, verifiers, Wallet Units and Attestation Providers MUST be able to validate ES384 (P-384) signatures and certificate chains, in addition to ES256.
3. **No new P-256 CA keys.** CAs and trusted list operators run for WE BUILD (including the Access CA, registration certificate issuers and trusted list signers) MUST NOT create new CA or signing keys on P-256. They use P-384 or RSA ≥ 3072. Existing P-256 CA keys are replaced in a planned rotation; the date is set with the Trust group.
4. **TLS endpoints ready by 15 March 2027.** Every pilot participant MUST make sure that the TLS certificate chains of its issuer, verifier, wallet backend and QTSP endpoints contain no P-256 CA key before 15 March 2027. Participants SHOULD enable hybrid ML-KEM key exchange (X25519MLKEM768) where their TLS stack supports it. This is an operational requirement set outside WE BUILD; it is checked in the ITB and at interop events.
5. **Attestation Providers MUST prefer P-384 for issuer keys** held on the server side (HSMs). ES256 remains allowed for issuer signatures during the pilots.
6. **Device-bound keys stay on P-256 during the pilots.** Hardware support for other algorithms is emerging, but not yet across the devices, formats and certifications the pilots rely on. The risk is limited by short-lived attestations and fast revocation, and tracked as an open topic. This point does not apply to Business Wallet keys held in an HSM or KMS.
7. **QTSPs and long-term signatures.** For new keys used for qualified certificates, electronic seals, signatures, timestamps and QERDS evidence, QTSPs in WE BUILD SHOULD use P-384 or RSA ≥ 3072. Signed objects that must stay verifiable for years SHOULD be protected by preservation measures (for example archive timestamps with a stronger algorithm). The QTSP group is asked to confirm what is feasible under the ETSI standards and their supervisory bodies.
8. **Post-quantum target.** Issuers, verifiers and wallet providers SHOULD support ML-DSA for signatures and ML-KEM for key agreement, combined with a classical algorithm (hybrid) during the transition. WE BUILD adopts them when they are registered for JOSE/COSE and supported by the formats it uses, starting where no phone hardware is involved (issuer signatures, trusted lists, relying party certificates).
9. **MS17 is not changed.** This ADR does not change the CS set or versions agreed for MS17. Points 1, 2 and 5 apply from the next CS versions, as a security-driven change under the ADR "Baseline protocols, formats and versions" (#393). Points 3 and 4 apply now, because the external deadline does not move.

## Consequences

What becomes easier:

- Endpoints keep working after 15 March 2027 on iPhones and in Chrome.
- A later move to post-quantum or hybrid signatures needs a new algorithm identifier, not a redesign of every CS.
- QTSPs and Attestation Providers can rotate to stronger keys without breaking verifiers.

What becomes more difficult:

- Every CS that names algorithms needs a revision, and test cases for ES384 must be added to the ITB.
- Wallet Units and verifiers must support more than one curve.
- CA rotation within WE BUILD's own trust infrastructure must be planned and communicated.
- QTSPs may depend on HSM support, certification and supervisory acceptance they do not control.

How we address the risks:

- The CS changes are made after MS17, so the frozen test set is not disturbed.
- The Trust group plans the CA rotation; the Testing group adds negative and ES384 tests (cf. wp4-interop-test-bed#64).
- Gaps that WE BUILD cannot close (SCA and Dynamic Linking with new algorithms, post-quantum keys in phone hardware, ETSI updates) are reported to the Commission through the gap report.

## Advice

Once merged, this is our consortium’s decision. This does not mean all
participants agree it is the best possible decision. In the decision
making process, we have heard the following advice.

- yyyy-mm-dd, Name, Affiliation, Country: OK or summary of advice
