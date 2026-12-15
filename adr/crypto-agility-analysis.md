# Supporting analysis: Crypto-agility and post-quantum readiness

*This document supports the [Architecture Decision Record](./crypto-agility.md). It records the background, the parts of the ecosystem affected, the reasoning about P-384 and the open questions that informed the decision but are too detailed for the ADR itself.*

---

## Background

**What has been said.** On 2 December 2026, the US Office of the National Cyber Director, NSA and CISA said that AI companies have disclosed discoveries affecting the security of some cryptography in use today. They said the threat is not yet immediate or widespread, and urged a faster move to post-quantum cryptography [1]. Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle backed this the same day [2]. NSA issued a separate advisory for US national security systems, prioritising its post-quantum suite CNSA 2.0 [3]. On 5 December, Anthropic and OpenAI added that the weaknesses lie in the underlying mathematics, do not affect NIST's post-quantum standards, and that they will move their own systems to post-quantum cryptography in the first half of 2027 [4]. None of the statements names the affected algorithms.

**What has been done.** On 3 December, Google announced that Chrome will stop trusting CA keys using ECDSA P-256 from 15 March 2027 [5]. The rule applies to CA keys in the chain (roots, intermediates, cross-certificates), not to the key of the end-entity certificate, and Chrome recommends CAs that are CNSA 1.0 compliant (P-384, RSA ≥ 3072) and hybrid ML-KEM key exchange [6]. On 10 December, Apple's Root Program policy v2.1 followed: no new subordinate CA certificates with P-256 keys from 10 December, no P-256 CA keys signing subscriber certificates from 15 January 2027, and all CA certificates with P-256 keys blocked for every trust purpose, including S/MIME, from 15 March 2027 [7]. Mozilla has announced that Firefox will stop trusting P-256 CA keys on 15 March 2027. Microsoft Edge follows by the same date, and Windows removes trust in P-256 roots on 23 February 2027.

**What it means for us.** The P-256 change is no longer a rumour but a date during the pilots. It also shows the industry's interim answer: move CA keys to P-384 or RSA ≥ 3072 now, and to post-quantum algorithms later.

**The EU direction.** The Commission Recommendation (EU) 2024/1101 and the NIS Cooperation Group roadmap of June 2025 ask Member States to start the transition to post-quantum cryptography by the end of 2026, with high-risk systems first [9][10].

## What is affected

| Part of the ecosystem | If the cryptography fails | Now | Longer term |
| --- | --- | --- | --- |
| TLS endpoints of issuers, verifiers, wallet backends and QTSPs | From 15 March 2027: connections fail on iPhones and in Chrome if a P-256 CA key is in the chain. If P-256 is broken: impersonation of endpoints | Certificates from CAs without P-256 keys; hybrid ML-KEM key exchange | Post-quantum certificates (for example Merkle Tree Certificates) as browsers adopt them |
| Issuers of PID, EBWOID and attestations | False identities that verifiers trust | P-384 for issuer keys in server HSMs; ready to rotate keys and reissue | ML-DSA, combined with P-384, once SD-JWT VC and mdoc support it |
| Trusted lists and WE BUILD CAs (Access CA, registration certificates) | Everything signed below them becomes untrustworthy | No new P-256 keys; planned rotation to P-384 | ML-DSA |
| Relying Party certificates (WRPAC, WRPRC) | Impersonation of Relying Parties, undermining user consent | P-384 and short certificate lifetimes | ML-DSA |
| QTSPs: qualified certificates, signatures, seals, timestamps, QERDS evidence | Forged signatures and seals on documents that must stay valid for years | P-384 or RSA ≥ 3072 for new keys; preservation of existing signed objects | Post-quantum signatures once the ETSI standards are updated |
| Device-bound keys in the wallet's secure hardware | Stolen attestations can be presented by someone else | Few options: keep P-256, limit harm with short-lived attestations and fast revocation | Post-quantum keys in phone hardware, which depends on vendors |
| Key exchange and encryption (TLS, encrypted wallet responses) | Data recorded today can be decrypted later | Hybrid ML-KEM in TLS where supported | ML-KEM everywhere, including encrypted wallet responses |

The pace is set by two things: the external date of 15 March 2027 for TLS chains, and phone secure hardware, which follows product cycles of several years.

## Signatures and seals: the QTSP perspective

Electronic signatures and seals are hit harder than most of the ecosystem, because their value lies in staying verifiable for years after they were made.

- **Forgery after the fact.** If a signature algorithm is broken, an attacker can create new signatures that look as if they were made in the past. A seal on a company register extract or an invoice, or QERDS evidence of delivery, loses its value as proof, even if it was made correctly.
- **Long-lived CA keys.** QTSP root and issuing CA keys typically live for many years. Keys created on P-256 today may need to be replaced well before they expire.
- **Preservation.** Signed objects that must stay verifiable need protection before an algorithm becomes unsafe, for example by archive timestamps or re-sealing with a stronger algorithm. These services exist (qualified preservation services), but they must be used in time.
- **Not under the browsers' control.** Qualified certificates are trusted through EU trusted lists, not through the Chrome or Apple root programs. The browsers' dates therefore do not apply to the validation of qualified signatures directly. They do apply to QTSP web endpoints and, where a QTSP's CA is also in Apple's root program, possibly to other uses on Apple devices.
- **Standards.** The algorithms QTSPs may use follow ETSI TS 119 312 and the EU agreed cryptographic mechanisms. Post-quantum algorithms are not yet in the signature formats (CAdES, XAdES, PAdES, JAdES) that QTSPs use.

## P-384 as a bridge

P-384 uses the same mathematics as P-256, with larger numbers. If the new weaknesses lie in that mathematics, a larger curve may buy time, but we cannot know how much until the weaknesses are published.

Even so, P-384 is the industry's interim choice. It was the NSA's own standard (CNSA 1.0) before post-quantum, Chrome recommends CNSA 1.0 compliant CAs, and it is widely supported in HSMs and standards today. The NSA itself plans to phase out equipment that cannot support its post-quantum suite (CNSA 2.0) by the end of 2030 [11]. P-384 is therefore a bridge, not the destination.

Combining P-384 with ML-DSA (hybrid) also hedges the other way. Anthropic's research from November 2026 makes it somewhat less confident in the long-term mathematics behind ML-KEM and ML-DSA, although it is no practical break [12]. With a hybrid, an attacker must break both.

P-384 does not help where hardware supports only P-256, which as far as we know is the case for most phone secure elements.

## Open questions

### For the QTSP group

1. Which curves and key sizes do your CA, signing, sealing and timestamping keys use today, and can your HSMs create P-384 or RSA ≥ 3072 keys now?
2. Are any of your CAs in the Apple or Chrome root programs, and does the March 2027 date affect any of your services beyond TLS?
3. What do your supervisory bodies and conformity assessment bodies require before you change algorithms for qualified services?
4. How should signed objects made in the pilots (seals, signatures, QERDS evidence) be preserved, and is that in scope for WE BUILD?
5. When do you expect post-quantum or hybrid signatures in the ETSI signature formats and in your products?

### For the Trust group and the Wallet Providers Group

6. Which keys in the WE BUILD trust infrastructure (Access CA, registration certificates, trusted list signers) use P-256 today, and what is a realistic rotation date?
7. Which WE BUILD wallets can validate ES384 signatures and certificate chains today?
8. Do any phone secure elements used in WE BUILD support P-384, or post-quantum keys?

### For the Commission and the other pilots

9. Will the Commission bring forward post-quantum and crypto-agility requirements in the implementing acts for the EUDI Wallet and in the proposed European Business Wallet regulation?
10. Who coordinates the algorithm choice across the LSPs, so that pilots do not diverge?
11. How will SCA with Dynamic Linking (TS12) handle a change of algorithm?
12. Will the affected algorithms be disclosed to European authorities, and through which channel?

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
