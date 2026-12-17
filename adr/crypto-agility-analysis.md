# Supporting analysis: Crypto-agility and post-quantum readiness

*This document supports the [Architecture Decision Record](./crypto-agility.md). It records the background, the parts of the ecosystem affected, the reasoning about P-384 and the open questions that informed the decision but are too detailed for the ADR itself.*

---

## Background

**What has been said.** On 2 December 2026, the US Office of the National Cyber Director, NSA and CISA said that AI companies have disclosed discoveries affecting the security of some cryptography in use today. They said the threat is not yet immediate or widespread, and urged a faster move to post-quantum cryptography [1]. Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle backed this the same day [2]. NSA issued a separate advisory for US national security systems, prioritising its post-quantum suite CNSA 2.0 [3]. On 5 December, Anthropic and OpenAI added that the weaknesses lie in the underlying mathematics, do not affect NIST's post-quantum standards, and that they will move their own systems to post-quantum cryptography in the first half of 2027 [4]. None of the statements names the affected algorithms.

**What has been done.** On 3 December, Google announced that Chrome will stop trusting CA keys using ECDSA P-256 from 15 March 2027 [5]. The rule applies to CA keys in the chain (roots, intermediates, cross-certificates), not to the key of the end-entity certificate, and Chrome recommends CAs that are CNSA 1.0 compliant (P-384, RSA ≥ 3072) and hybrid ML-KEM key exchange [6]. On 10 December, Apple's Root Program policy v2.1 followed: no new subordinate CA certificates with P-256 keys from 10 December, no P-256 CA keys signing subscriber certificates from 15 January 2027, and all CA certificates with P-256 keys blocked for every trust purpose, including S/MIME, from 15 March 2027 [7]. Mozilla has announced that Firefox will stop trusting P-256 CA keys on 15 March 2027 [8][13]. Microsoft Edge follows by the same date [14], and Windows removes trust in P-256 roots on 23 February 2027 [15].

**What it means for us.** The P-256 change is no longer a rumour but a date during the pilots. It also shows the industry's interim answer: move CA keys to P-384 or RSA ≥ 3072 now, and to post-quantum algorithms later.

**The EU direction.** The Commission Recommendation (EU) 2024/1101 and the NIS Cooperation Group roadmap of June 2025 ask Member States to start the transition to post-quantum cryptography by the end of 2026, with high-risk systems first [9][10].

## What is affected

| Part of the ecosystem | If the cryptography fails | Now | Longer term |
| --- | --- | --- | --- |
| TLS endpoints of issuers, verifiers, wallet backends and QTSPs | From 23 February 2027 (Windows, P-256 roots) and 15 March 2027 (Chrome, Firefox, Edge, Apple): connections fail if a P-256 CA key is in the chain. If P-256 is broken: impersonation of endpoints | Certificates from CAs without P-256 keys; hybrid ML-KEM key exchange | Post-quantum certificates (for example Merkle Tree Certificates) as browsers adopt them |
| Issuers of PID, EBWOID and attestations | False identities that verifiers trust | P-384 for issuer keys in server HSMs or KMS; ready to rotate keys and reissue | ML-DSA, combined with P-384, once SD-JWT VC and mdoc support it |
| Trusted lists and WE BUILD CAs (Access CA, registration certificates) | Everything signed below them becomes untrustworthy | P-256 during MS17; after it, no new P-256 keys and a planned rotation to P-384 | ML-DSA |
| Relying Party certificates (WRPAC, WRPRC) | Impersonation of Relying Parties, undermining user consent | P-384 and short certificate lifetimes | ML-DSA |
| QTSPs: qualified certificates, signatures, seals, timestamps, QERDS evidence | Forged signatures and seals on documents that must stay valid for years | P-384 or RSA ≥ 3072 for new keys; preservation of existing signed objects | Post-quantum signatures once the ETSI standards are updated |
| Device-bound keys in the wallet's secure hardware | Stolen attestations can be presented by someone else | Few options: keep P-256, limit harm with short-lived attestations and fast revocation | Post-quantum keys in phone hardware (first ML-DSA support in iOS 26 and Android 17), which depends on vendors |
| Key exchange and encryption (TLS, encrypted wallet responses) | Data recorded today can be decrypted later | Hybrid ML-KEM in TLS where supported | ML-KEM everywhere, including encrypted wallet responses |

The pace is set by two things: the external dates of 23 February and 15 March 2027 for TLS chains, and phone secure hardware, which follows product cycles of several years.

## Public TLS endpoints: practical checks

Point 4 of the ADR does not need a CS change. A P-256 key in the server certificate itself is not affected; only the CA keys in the chain are. Each participant:

- checks the full chain of its public endpoints, including the intermediates and the root;
- moves to a P-384 or RSA chain where a CA uses P-256, before 23 February 2027;
- checks the chain again at each renewal, since a 90-day certificate issued now can run past 15 March 2027;
- where certificates renew automatically over ACME, sets the preferred chain explicitly, since the CA's default chain can bring back a P-256 chain, and does not serve a P-256 cross-signed certificate;
- tests with the clients that actually call its endpoints, not only browsers: wallet apps and backend-to-backend calls use the trust store of Android, the container image or the runtime, each updated on its own schedule;
- ships a new pin before the switch where a client pins the current P-256 intermediate or root, since the client rejects the new chain otherwise (the same order as points 3 and 9 of the ADR).

A chain check in the ITB, made with the same kind of clients, confirms that everyone is ready.

## Signatures and seals: the QTSP perspective

Electronic signatures and seals are hit harder than most of the ecosystem, because their value lies in staying verifiable for years after they were made.

- **Forgery after the fact.** If a signature algorithm is broken, an attacker can create new signatures that look as if they were made in the past. A seal on a company register extract or an invoice, or QERDS evidence of delivery, loses its value as proof, even if it was made correctly.
- **Long-lived CA keys.** QTSP root and issuing CA keys typically live for many years. Keys created on P-256 today may need to be replaced well before they expire. Moving to P-384 does not bring in a new algorithm: ETSI TS 119 312 V2.1.1 recommends both P-256 and P-384 [16]. The work is in the CA re-key: key ceremony, CP/CPS updates and a new entry in the trusted list, with old and new CAs overlapping so that existing certificates still validate. RSA keys below 3000 bits cannot be used for new certificates after 31 December 2026.
- **Preservation.** Signed objects that must stay verifiable need protection before an algorithm becomes unsafe, for example by archive timestamps or re-sealing with a stronger algorithm. These services exist (qualified preservation services), but they must be used in time. For QERDS evidence, CS-15 already requires 10 years of retention and extension from JAdES-B-T to JAdES-B-LTA. The same approach works for signed and sealed documents, using the LTA level of each format. Two things matter: the archive timestamp must be applied while the original algorithm is still trusted, and the timestamping authority must itself use a stronger key, since a P-256 timestamp over a P-256 seal does not help. Attestations are better handled through short validity and re-issuance, unless a relying party keeps them as evidence.
- **Not under the browsers' control.** Qualified certificates are trusted through EU trusted lists, not through the Chrome or Apple root programs. The browsers' dates therefore do not apply to the validation of qualified signatures directly. They do apply to QTSP web endpoints and, where a QTSP's CA is also in Apple's root program, possibly to other uses on Apple devices. If the weakness in P-256 is serious, other trust frameworks may follow the platforms, so QTSPs should plan for this.
- **Standards.** The algorithms QTSPs may use follow ETSI TS 119 312 and the EU agreed cryptographic mechanisms. ETSI TS 119 312 V2.1.1 (June 2026) already recommends ML-DSA and SLH-DSA, and its Table 3.3 pairs ECDSA P-256 or P-384 with ML-DSA-65 for CAdES, XAdES and PAdES [16]. JAdES is not in that table, which matters for WE BUILD because QERDS evidence uses JAdES. What remains is support in the format specifications, HSMs, validation software and qualified timestamping.

## P-384 as a bridge

P-384 uses the same mathematics as P-256, with larger numbers. If the new weaknesses lie in that mathematics, a larger curve may buy time, but we cannot know how much until the weaknesses are published.

Even so, P-384 is the industry's interim choice. It was the NSA's own standard (CNSA 1.0) before post-quantum, Chrome recommends CNSA 1.0 compliant CAs, and it is widely supported in HSMs and standards today. The NSA itself plans to phase out equipment that cannot support its post-quantum suite (CNSA 2.0) by the end of 2030 [11]. P-384 is therefore a bridge, not the destination.

Combining P-384 with ML-DSA (hybrid) also hedges the other way. Anthropic's research from November 2026 makes it somewhat less confident in the long-term mathematics behind ML-KEM and ML-DSA, although it is no practical break [12]. With a hybrid, an attacker must break both.

P-384 does not help where hardware supports only P-256. This is the case for the Apple Secure Enclave and Android StrongBox; the Android TEE also supports P-384, so P-384 support must be checked per device. Post-quantum keys are arriving: iOS 26 offers ML-DSA keys in the Secure Enclave, and Android 17 offers hardware-backed ML-DSA keys on some devices. Coverage and certification are not yet there for the pilots, so P-256 remains the practical choice for device-bound keys. This limitation is about phones: Business Wallet keys in an HSM or KMS are not bound by it.

## Open questions

### For the QTSP group

1. Which keys do you use for CA, signing, sealing and timestamping? For each key: the algorithm and size, the expiry date, and whether it sits in an HSM or a remote signing service. For each HSM: can it create P-384 or RSA ≥ 3072 keys now, and does its qualified certification cover that algorithm?
2. Are any of your CAs in the Apple or Chrome root programs, and does the March 2027 date affect any of your services beyond TLS?
3. What do your supervisory bodies and conformity assessment bodies require before you change algorithms for qualified services (a new conformity assessment or only a notification), and what are the lead times? The QTSP group is asked to collect these requirements.
4. How should signed objects made in the pilots (seals, signatures, QERDS evidence) be preserved, and is that in scope for WE BUILD?

   *Input so far:* in scope for QERDS evidence, which CS-15 already covers. See **Preservation** above.
5. When do you expect hybrid signatures in JAdES, and post-quantum signatures in your HSMs, validation software and timestamping services?

### For the Trust group and the Wallet Providers Group

6. Which keys in the WE BUILD trust infrastructure (Access CA, registration certificates, trusted list signers) use P-256 today, and what is a realistic rotation date?

   *Input so far:* the certificates in the current LoTL entries all use P-256, several are valid until 2029, and the signing certificate tool defaults to P-256. Change that default first, then set a rotation date that also covers trusted list signing keys.
7. Which WE BUILD wallets can validate ES384 signatures and certificate chains today?

   *Input so far:* iGrant.io (Organisation Wallet Suite, Data Wallet App and Data Verifier App) largely supports ES384 validation in software, though some gaps remain on Android for credentials signed with an `x5c` certificate chain. ETSI plugtests and similar tests do not test ES384. This cannot be fully tested in WE BUILD today: the LoTL entries all use P-256, CS-02 allows only ES256, and the ITB has no ES384 test cases. Device-bound keys stay on P-256, so a realistic test is an ES384 credential with an ES256 key binding.
8. Do any phone secure elements used in WE BUILD support P-384, or post-quantum keys?

   *Input so far:* see **P-384 as a bridge** above.

### For the Commission and the other pilots

9. Will the Commission bring forward post-quantum and crypto-agility requirements in the implementing acts for the EUDI Wallet and in the proposed European Business Wallet regulation?

   *Input so far:* part of this is in place. Implementing Regulation (EU) 2026/1731 points wallet providers to the ECCG Agreed Cryptographic Mechanisms, which is a maintained list [17]. It also names specific algorithms, such as ES256 for wallet and key attestations, and those need an amendment to change. As an LSP, WE BUILD gives input to the Commission: it anticipates likely updates of the specifications and tests that the ecosystem can handle a fast move from P-256 to P-384.
10. Who coordinates the algorithm choice across the LSPs, so that pilots do not diverge?

    *Proposal:* use the ECCG Agreed Cryptographic Mechanisms as the common baseline, with each pilot profiling from it, and be ready for its update. When the algorithms change, coordinate the timing: validation support first, then issuance.
11. How will SCA with Dynamic Linking (TS12) handle a change of algorithm?

    *Input so far:* there are two parts. The hash over the transaction data is already agile, since `transaction_data_hashes_alg` identifies the algorithm. The signature is made with the device-bound key, so it follows point 6 of the ADR and stays on ES256 during the pilots. Changing it later depends on phone hardware and on the verifiers at the payment service providers. This is one likely test scenario, but perhaps not the only one.
12. Will the affected algorithms be disclosed to European authorities, and through which channel?

    *Input so far:* WE BUILD asks this through the gap report. Until more is known, WE BUILD follows the ECCG Agreed Cryptographic Mechanisms and does not draw its own conclusions about which algorithms are affected.

## Sources

[1] ONCD, NSA and CISA (2 December 2026) Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf

[2] Joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle on transition to post-quantum cryptography (2 December 2026). https://openai.com/index/joint-statement-post-quantum-cryptography/

[3] NSA (2 December 2026) Cybersecurity Advisory: Immediate Actions to Push Toward Post-Quantum (PP-26-4956). https://www.nsa.gov/Press-Room/News-Highlights/index.html

[4] Anthropic and OpenAI (5 December 2026) Joint statement on cryptography. https://www.anthropic.com/news/joint-statement-cryptography

[5] Google (3 December 2026) Keeping HTTPS connections safe in Chrome. https://blog.google/security/keeping-https-connections-safe-in-chrome/

[6] Encryption Consulting (December 2026) Chrome's ECDSA P-256 CA Distrust on March 15, 2027. https://www.encryptionconsulting.com/chrome-p256-ca-distrust-march-2027/

[7] Apple Root Program policy v2.1 (10 December 2026). https://github.com/apple/apple-root-program/commit/cd39a393402bfaab4c14a982fffab7a03e223b62 ; summary: https://postquantum.com/security-pqc/apple-root-program-p256-ca-deadlines/

[8] Mozilla (3 December 2026) Post-quantum transition. https://blog.mozilla.org/en/mozilla/post-quantum-transition/

[9] Commission Recommendation (EU) 2024/1101 on a Coordinated Implementation Roadmap for the transition to Post-Quantum Cryptography. https://eur-lex.europa.eu/eli/reco/2024/1101/oj

[10] NIS Cooperation Group (June 2025) A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography. https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography

[11] PostQuantum.com (December 2024) NSA updates CNSA 2.0 guidance (FAQ v2.1). https://postquantum.com/security-pqc/nsa-cnsa-2-0-faq-v2-1-update/ (secondary source; to be replaced by the NSA FAQ)

[12] CyberScoop (December 2026) on the NSA advisory and Anthropic's lattice research. https://cyberscoop.com/?p=91799

[13] Mozilla dev-security-policy (December 2026) P-256 CA distrust date. https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c

[14] Microsoft Edge (4 December 2026) Post-quantum certificate changes coming to Microsoft Edge. https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/

[15] Microsoft Trusted Root Program, Announcements. https://github.com/TrustedRootProgram/Program-Requirements/blob/main/Announcements.md

[16] ETSI TS 119 312 V2.1.1 (June 2026) Electronic Signatures and Trust Infrastructures (ESI); Cryptographic Suites. https://www.etsi.org/deliver/etsi_ts/119300_119399/119312/02.01.01_60/ts_119312v020101p.pdf

[17] Commission Implementing Regulation (EU) 2026/1731. https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj
