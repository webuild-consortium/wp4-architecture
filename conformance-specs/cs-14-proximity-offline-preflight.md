# WE BUILD - Pre-flight Conformance Specification CS-014: Proximity / Offline Presentation

Version 0.1 / Pre-flight (draft for discussion)
Date: 10 December 2026

**Revision history**

* Version 0.1 (10 December 2026): First draft for discussion. Lightweight profile of ISO/IEC 18013-5 for proximity presentation, as agreed in issue #251. Depends on the ADR "Baseline protocols, formats and versions" (PR #393), which brings proximity into scope.

**Authors / Contributors**: WP4 Architecture Group

* Sarah Amandusson, Digg
* *(contributors from SC1, PA2 and the Wallet Providers Group welcome)*

Table Of Contents

- [1. Introduction](#1-introduction)
- [2. Scope](#2-scope)
- [3. Normative Language](#3-normative-language)
- [4. Roles and Components](#4-roles-and-components)
- [5. Protocol Overview](#5-protocol-overview)
- [6. High-level Flows](#6-high-level-flows)
- [7. Normative Requirements](#7-normative-requirements)
- [8. Interface Definitions](#8-interface-definitions)
- [9. Open Topics for Testing Feedback](#9-open-topics-for-testing-feedback)
- [10. Conformance](#10-conformance)
- [References](#references)

# 1. Introduction

This document is a **pre-flight conformance specification** as defined in the ADR "Pre-flight CS" [1]. It enables early testing of **proximity presentation**: a Holder presents attestations from a Wallet Unit to a Verifier device that is physically close, over a short-range channel, without the presentation depending on a live internet connection.

The ADR "Baseline protocols, formats and versions" [2] selects ISO/IEC 18013-5 [3] as the protocol for proximity, and mdoc as the credential format for proximity, for use cases that need it. This CS profiles ISO/IEC 18013-5 for WE BUILD. It keeps to what ISO/IEC 18013-5 already defines, names the choices WE BUILD makes where the standard allows options, and lists the open topics that testing must answer before a full CS can be written.

As agreed in issue #251, this is a separate, lightweight CS. Remote presentation, including mdoc presented over OpenID4VP, stays in CS-002 [4].

# 2. Scope

**In scope:**

* Proximity presentation of mdoc attestations from a Wallet Unit to a Verifier, using ISO/IEC 18013-5 [3] device engagement, session establishment and data retrieval.
* Supervised and unsupervised proximity, where the Verifier may be operated by a person (for example a gate operator) or run unattended (for example a gate terminal).
* Offline verification by the Verifier: validating the presentation without contacting the Attestation Provider at the time of presentation.
* Verifier (mdoc reader) authentication towards the Wallet Unit.
* Use cases driving this CS: **SC1 Scenario 1.2** (identification and secure access at a port terminal gate: EBWOID and Employee Attestation / PoE presented by the driver) [5]. **PA2 Scenario B2+** (in-store payment) may use this CS as a proof of concept; see section 2.1.

**Out of scope:**

* Remote presentation, including mdoc over OpenID4VP and over the Digital Credentials API (CS-002 [4], CS-007).
* Issuance. Attestations are issued remotely per CS-001 before the proximity presentation.
* ISO/IEC 18013-7 (online presentation of mdoc) and server retrieval.
* Presentation of SD-JWT VC over a proximity channel.
* Payment terminal interfaces. Point-of-sale terminals use EMV Contactless [8], which is not an EUDI Wallet protocol and is outside WE BUILD.
* Strong Customer Authentication with Dynamic Linking over proximity. TS12 [7] covers SD-JWT VC over OpenID4VP only, and ISO/IEC 18013-5 has no equivalent of the OpenID4VP `transaction_data` mechanism. This is reported as a gap (section 9, OT-6).
* Physical access decisions taken after verification (for example opening a gate). The outcome is not returned to the wallet.

## 2.1 Use of this CS for payment scenarios

PA2 Scenario B2+ (single-tap in-store payment combining a Digital Payment Credential with a proof of eligibility) is an MVP+ scenario. Since no specification covers SCA with Dynamic Linking over proximity, and real point-of-sale terminals do not implement ISO/IEC 18013-5, B2+ can use this CS only as a **proof of concept**: a Verifier app acting as the merchant device, presenting non-SCA attestations (for example age, student ID or loyalty card) in mdoc format. Results feed into the gap report (OT-6) and the next version of this CS. Conformance to this CS says nothing about readiness for production card payments.

# 3. Normative Language

The keywords **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are to be interpreted as described in RFC 2119 [9].

# 4. Roles and Components

* **Holder:** the natural person presenting attestations, for example a driver acting for a transport company.
* **Wallet Unit (WU):** the mdoc in ISO/IEC 18013-5 terms. An EUDI Wallet, or a mobile client of a European Business Wallet holding attestations issued to the employee.
* **Verifier:** the mdoc reader in ISO/IEC 18013-5 terms, operated by or for a Relying Party (for example a terminal operator or port community system), possibly through an intermediary.
* **Attestation Provider:** issues the mdoc attestations (for example EBWOID provider, the company's EBW issuing the PoE).
* **Trusted lists:** the WE BUILD trusted lists, used by the Verifier to validate Attestation Providers, and by the Wallet Unit to validate the Verifier.

# 5. Protocol Overview

ISO/IEC 18013-5 [3] defines three phases:

1. **Device engagement:** the Wallet Unit shows a QR code or offers NFC engagement. The engagement carries the Wallet Unit's ephemeral key and the supported data retrieval methods.
2. **Session establishment:** the Verifier creates its own ephemeral key. Both sides derive session keys, and all further messages are encrypted.
3. **Data retrieval:** the Verifier sends a signed request (reader authentication) for specific data elements. The Holder approves on the Wallet Unit. The Wallet Unit returns the selected data elements with issuer data authentication (Mobile Security Object signed by the Attestation Provider) and mdoc authentication (proof that the response comes from the device holding the attestation key, bound to the session).

Security properties that matter here: the request is authenticated, so the Holder sees who is asking; only the requested elements are disclosed; the response is bound to the session and to the device key; the Verifier can validate everything offline against cached trust information.

# 6. High-level Flows

## 6.1 Proximity presentation at a checkpoint (SC1 Scenario 1.2)

1. The driver opens the Wallet Unit, which shows a QR code (or the driver taps an NFC reader) for device engagement.
2. The Verifier scans the QR code (or reads NFC), establishes the session over BLE and sends a signed request for the EBWOID data elements and the Employee Attestation (PoE) data elements it needs.
3. The Wallet Unit validates the reader authentication, shows the Holder who is asking and what is requested, and asks for approval.
4. The Holder approves. The Wallet Unit returns the selected data elements with issuer data authentication and mdoc authentication.
5. The Verifier validates the response offline: session binding, mdoc authentication, issuer signature against cached trusted lists, validity period and, where available, cached status information.
6. The Relying Party takes its access decision outside the wallet exchange.

# 7. Normative Requirements

## 7.1 Wallet Unit

The Wallet Unit **MUST**:

1. Support device engagement by QR code as defined in ISO/IEC 18013-5 [3].
2. Support data retrieval over BLE, in mdoc peripheral server mode as defined in ISO/IEC 18013-5 [3].
3. Use session encryption as defined in ISO/IEC 18013-5 [3] for all requests and responses.
4. Validate reader authentication when the request contains it, and show the Holder the identity of the Verifier taken from the reader authentication certificate before asking for approval.
5. Ask the Holder for approval before releasing data elements, and release only the data elements the Holder approves.
6. Return issuer data authentication and mdoc authentication for every returned document.

The Wallet Unit **SHOULD**:

1. Support NFC device engagement.
2. Support BLE mdoc central client mode as well.
3. Warn the Holder, or refuse, when a request has no reader authentication or the reader authentication fails (see OT-3).

The Wallet Unit **MAY** support NFC or Wi-Fi Aware data retrieval.

## 7.2 Verifier

The Verifier **MUST**:

1. Support QR code device engagement and BLE data retrieval in mdoc peripheral server mode (that is, act as BLE central client).
2. Sign every request with reader authentication as defined in ISO/IEC 18013-5 [3], using a certificate that identifies the Relying Party (see OT-3).
3. Request only the data elements needed for the purpose.
4. Validate issuer data authentication against the WE BUILD trusted lists, using a copy cached no longer ago than the maximum age set in OT-4.
5. Validate mdoc authentication and the session binding.
6. Check the validity period in the Mobile Security Object.

The Verifier **SHOULD** check status information where the attestation carries it and a cached status list is available (OT-5).

## 7.3 Attestation Provider

The Attestation Provider **MUST**:

1. Issue the attestations used in proximity in mdoc format, with the docType and namespaces defined in the attestation's rulebook (OT-2).
2. Bind the mdoc to a device key held by the Wallet Unit.
3. Sign the Mobile Security Object with a key whose certificate chains to a WE BUILD trusted list.

# 8. Interface Definitions

This pre-flight CS uses the interfaces of ISO/IEC 18013-5 [3] unchanged: device engagement structure, session establishment, `DeviceRequest` (with `ReaderAuth`) and `DeviceResponse` (with `IssuerSigned` and `DeviceSigned`). The docTypes and namespaces come from the rulebooks of the attestations presented. No WE BUILD-specific extensions are defined in this version.

# 9. Open Topics for Testing Feedback

| # | Topic | Question | Who can answer |
|---|---|---|---|
| OT-1 | Learning goals | What must SC1.2 learn from proximity that it could not learn with remote presentation (issue #251)? What does PA2 B2+ want to learn from a proof of concept? | SC1, PA2 |
| OT-2 | mdoc rulebooks | EBWOID and Employee Attestation (PoE) need mdoc docTypes and namespaces. The DPC, student ID and loyalty rulebooks are SD-JWT VC only today. | Rulebook group, SC1, PA2 |
| OT-3 | Reader authentication certificate | Is the reader authentication certificate the Relying Party's WRPAC (as for remote presentation), or a separate reader certificate? How are registration certificates (WRPRC) handled offline? Relates to CS-018. | Trust group |
| OT-4 | Offline trust | Maximum age of cached trusted lists and how Verifiers obtain them. | Trust group |
| OT-5 | Revocation offline | Whether status lists are carried and checked offline, and the maximum age of a cached status list. Relates to CS-010. | Trust group, Wallet Providers Group |
| OT-6 | SCA over proximity | Dynamic Linking for SCA over ISO/IEC 18013-5 is not specified anywhere (TS12 covers SD-JWT VC over OpenID4VP only). To be reported as a gap to the Commission. | PA2, WP4 |
| OT-7 | EBWOID with the employee | How the EBWOID reaches the driver's Wallet Unit (separate attestation, or chained into the PoE). Chaining (CS-021) is SD-JWT VC only in the pilots. | SC1, PID/EBWOID group |
| OT-8 | Testing | The ITB tests remote flows. Proximity needs a local Verifier app; propose testing at interop events with a shared reference reader, and self-test reports. | Testing group |
| OT-9 | Wallet support | Which WE BUILD wallets support ISO/IEC 18013-5 today (QR + BLE)? | Wallet Providers Group |

# 10. Conformance

An implementation conforms to this pre-flight CS as a **Wallet Unit**, **Verifier** or **Attestation Provider** if it implements the MUST requirements in section 7 for that role. As a pre-flight CS, conformance is shown by test reports from interop events or self-testing with a reference reader until the ITB supports proximity (OT-8). This CS is not part of the MS17 CS set.

# References

[1] WE BUILD (2026) ADR "Pre-flight CS". Available at: [adr/pre-flight-CS.md](../adr/pre-flight-CS.md)

[2] WE BUILD (2026) ADR "Baseline protocols, formats and versions" (draft, PR #393).

[3] ISO/IEC 18013-5:2021 Personal identification — ISO-compliant driving licence — Part 5: Mobile driving licence (mDL) application.

[4] WE BUILD (2026) Conformance Specification CS-002: Credential Presentation. Available at: [cs-02-credential-presentation.md](cs-02-credential-presentation.md)

[5] WE BUILD (2026) D2.1 Pilot Design, SC1 Scenario 1.2 "Identify and security access".

[6] WE BUILD (2026) Issue #251 "CS-014 Proximity / Offline profile". Available at: https://github.com/webuild-consortium/wp4-architecture/issues/251

[7] European Commission (2025) Technical Specification 12: Specification of Strong Customer Authentication (SCA) Implementation with the Wallet, v1.0.1. Available at: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications

[8] EMVCo, EMV Contactless Specifications for Payment Systems.

[9] IETF RFC 2119 Key words for use in RFCs to Indicate Requirement Levels. Available at: https://datatracker.ietf.org/doc/html/rfc2119
