# WE BUILD - Conformance Specification:  Credential Issuance

Version 1.7
Date: 09 December 2026

**Revision history**

* Version 1.7 (09 December 2026): Solved issue [#249](https://github.com/webuild-consortium/wp4-architecture/issues/249) and introduced "eu-eaa-offer://" as the custom URL scheme to invoke the EUDI Wallet.<br/>Issue 249 concerns communication between the business wallet and the Issuer, encompassing both user-facing and machine-to-machine interactions.<br/>The following scenarios are possible:
  * user interaction at both the business wallet and the Issuer,
  * user interaction on one side only, 
  * a fully automated process without any user interaction.
* Version 1.6 (1 December 2026): Removed `nonce` from the Pushed Authorisation Request, resolving issue [#412](https://github.com/webuild-consortium/wp4-architecture/issues/412).
* Version 1.5 (4 November 2026): Allowed the Pre-Authorised Code grant without a Transaction Code under defined conditions, resolving issue [#361](https://github.com/webuild-consortium/wp4-architecture/issues/361).
* Version 1.4 (12 October 2026): Aligned with TS-03 v1.5.2, resolving issue [#330](https://github.com/webuild-consortium/wp4-architecture/issues/330).
* Version 1.3 (28 August 2026): Clarified that re-issuance and the Deferred Credential Endpoint are OPTIONAL for Issuers, resolving issue [#297](https://github.com/webuild-consortium/wp4-architecture/issues/297).
* Version 1.2 (15 July 2026): Added the re-issuance chapter, resolving issue [#244](https://github.com/webuild-consortium/wp4-architecture/issues/244).
* Version 1.1 (10 July 2026): Added the pre-authorised code-flow to support payments
* Version 1.0 (28 November 2025): Initial version.

**Authors / Contributors**: WP4 Architecture

* Lal Chandran, iGrant.io, Sweden
* Sander Dijkhuis, Cleverbase, The Netherlands
* George J Padayatti, iGrant.io, Sweden
* Nikolaos Triantafyllou, University of Aegean, Greece
* Malin Norlander, Bolagsverket, Sweden
* Tomasz Blachowicz, Mastercard, Poland
* George Fourtounis, GRNET, Greece
* Peter Kooi, Belastingdienst, The Netherlands

## Table Of Contents

- [WE BUILD - Conformance Specification:  Credential Issuance](#we-build---conformance-specification--credential-issuance)
- [1. Introduction](#1-introduction)
- [2. Scope](#2-scope)
- [3. Normative Language](#3-normative-language)
- [4. Roles and Components](#4-roles-and-components)
- [5. Protocol Overview](#5-protocol-overview)
- [6. High-level Flows](#6-high-level-flows)
  - [6.1 Wallet-initiated Issuance Flow](#61-wallet-initiated-issuance-flow)
    - [6.1.1 Configuration and discovery](#611-configuration-and-discovery)
    - [6.1.2 User selects credential](#612-user-selects-credential)
    - [6.1.3 Pushed Authorisation Request (PAR)](#613-pushed-authorisation-request-par)
    - [6.1.4 User authorisation](#614-user-authorisation)
    - [6.1.5 Token request](#615-token-request)
    - [6.1.6 Credential request](#616-credential-request)
    - [6.1.7 Storage](#617-storage)
  - [6.2 Issuer-initiated Issuance via Credential Offer](#62-issuer-initiated-issuance-via-credential-offer)
    - [6.2.1 Issuance decision](#621-issuance-decision)
    - [6.2.2 Credential Offer creation](#622-credential-offer-creation)
    - [6.2.3 Credential Offer delivery and Wallet invocation](#623-credential-offer-delivery-and-wallet-invocation)
    - [6.2.4 WU processes the offer](#624-wu-processes-the-offer)
    - [6.2.5 Authorisation and token exchange (Authorisation Code grant)](#625-authorisation-and-token-exchange-authorisation-code-grant)
    - [6.2.6 Token request (Pre-Authorised Code grant)](#626-token-request-pre-authorised-code-grant)
    - [6.2.7 Credential Request, validation and storage](#627-credential-request-validation-and-storage)
  - [6.3 Deferred Credential Request](#63-deferred-credential-request)
  - [6.4 Re-issuance Flow](#64-re-issuance-flow)
    - [6.4.1 Re-issuance triggers](#641-re-issuance-triggers)
    - [6.4.2 Re-issuance using the Refresh Token grant](#642-re-issuance-using-the-refresh-token-grant)
    - [6.4.3 Fallback to the full authorisation flow](#643-fallback-to-the-full-authorisation-flow)
  - [6.5 M2M - Wallet-initiated Issuance Flow](#65-m2m---wallet-initiated-issuance-flow)
    - [6.5.1 Configuration and discovery](#651-configuration-and-discovery)
    - [6.5.2 User selects credential](#652-user-selects-credential)
    - [6.5.3 Interactive Authorisation flow](#653-interactive-authorisation-flow)
    - [6.5.4 Intermediate Authorisation Challenge Request](#654-intermediate-authorisation-challenge-request)
    - [6.5.5 Token request](#655-token-request)
    - [6.5.6 Credential request](#656-credential-request)
    - [6.5.7 Storage](#657-storage)
  - [6.6 M2M - Issuer-initiated Issuance via Credential Offer](#66-m2m---issuer-initiated-issuance-via-credential-offer)
    - [6.6.1 Issuance decision](#661-issuance-decision)
    - [6.6.2 Credential Offer creation](#662-credential-offer-creation)
    - [6.6.3 Credential Offer delivery and Wallet invocation](#663-credential-offer-delivery-and-wallet-invocation)
    - [6.6.4 WU processes the offer](#664-wu-processes-the-offer)
    - [6.6.5 Authorisation and token exchange (Authorisation Code grant)](#665-authorisation-and-token-exchange-authorisation-code-grant)
    - [6.6.6 Token request (Pre-Authorised Code grant)](#666-token-request-pre-authorised-code-grant)
    - [6.6.7 Credential Request, validation and storage](#667-credential-request-validation-and-storage)
- [7. Normative Requirements](#7-normative-requirements)
  - [7.1 Common requirements (WU and Issuer)](#71-common-requirements-wu-and-issuer)
  - [7.2 Credential Offer](#72-credential-offer)
  - [7.3 Authorisation Endpoint and PAR](#73-authorisation-endpoint-and-par)
  - [7.4 Token Endpoint and Wallet Attestation](#74-token-endpoint-and-wallet-attestation)
  - [7.5 Credential Endpoint](#75-credential-endpoint)
  - [7.6 Deferred Credential Endpoint](#76-deferred-credential-endpoint)
  - [7.7 Server Metadata](#77-server-metadata)
  - [7.8 Re-issuance](#78-re-issuance)
  - [7.9 Authorization Challenge Endpoint](79-Authorization-Challenge-Endpoint)
- [8. Interface Definitions](#8-interface-definitions)
  - [8.1 WU Invocation Interface](#81-wu-invocation-interface)
  - [8.2 Credential Offer Interface](#82-credential-offer-interface)
  - [8.3 PAR Endpoint](#83-par-endpoint)
  - [8.4 Token Endpoint](#84-token-endpoint)
  - [8.5 Credential Endpoint](#85-credential-endpoint)
  - [8.6 Deferred Credential Endpoint](#86-deferred-credential-endpoint)
  - [8.7 Metadata Endpoints](#87-metadata-endpoints)
  - [8.8 Authorization Challenge Endpoint (ACE)](#88-authorization-challenge-endpoint-ace)
- [9. Conformance](#9-conformance)
- [References](#references)
- [Annex A: Business Wallet Interaction Matrix and Routing Logic](#annex-a-business-wallet-interaction-matrix-and-routing-logic)
   - [A.1 Interaction Matrix](#a1-interaction-matrix)
   - [A.2 Credential Offer Endpoint Discovery](#a2-credential-offer-endpoint-discovery)
- [Annex B: Issuer Authentication for Credential Offer Push](#annex-b-issuer-authentication-for-credential-offer-push)
   - [B.1 Introduction](#b1-introduction)
   - [B.2 Authentication mechanism](#b2-authentication-mechanism)
   - [B.3 JWT Header](#b3-jwt-header)
   - [B.4 JWT Claims](#b4-jwt-claims)
   - [B.5 HTTP POST request](#b5-http-post-request)
   - [B.6 Example Issuer Authentication Assertion](#b6-example-issuer-authentication-assertion)
   - [B.7 Issuer Authentication and Validation](#b7-issuer-authentication-and-validation)


# 1. Introduction

This document defines the **WE BUILD Consortium Conformance Specification (CS)** for high assurance credential issuance based on the decision recorded in WE BUILD [ADR Base Protocols](https://github.com/webuild-consortium/architecture/blob/main/adr/base-protocols.md).

It profiles:

* OpenID for Verifiable Credential Issuance (OpenID4VCI) v1.0 [1]
* OpenID for Verifiable Credential Issuance (OpenID4VCI) v1.1 - Editor's draft [14]
* The OpenID4VC High Assurance Interoperability Profile (HAIP) 1.0 - Implementers Draft 1 [2]

The aim is to ensure that Wallet Units and Credential Issuers within the WE BUILD ecosystem interoperate consistently for the **issuance of SD-JWT-VC credentials** [3] with high security and privacy.

This specification focuses **only on issuance**. Presentation, verification of requirements, and trust management are out of scope and covered in separate documents. The document is used to build the WE BUILD Interoperability Test Bed Plus (ITB+) [4].

> [!NOTE]
> **OpenID4VCI 1.1 introduces the mechanism of 'Interactive Authorisation', designed to provide a comprehensive user experience for mobile apps (EUDI wallets). This mechanism also serves as an effective solution for M2M (machine-to-machine) communication.<br/><br/>
However, an official ADR (Architectural Decision Record) decision regarding the adoption of OpenID4VCI 1.1 and 'Interactive Authorisation' is still pending.<br/><br/>
To ensure M2M support can be provided in anticipation of that decision, this conformance specification has been prepared accordingly.
Pending this decision, the implementation of this functionality (section 6.5, 6.6, 7.9 and 8.8) is OPTIONAL. Issuers and (business) wallet providers who find it beneficial to implement this feature are free to do so, but are not yet required to.**


# 2. Scope

This specification defines:

* A profile of OpenID4VCI for issuing SD-JWT-VC credentials
* Requirements for:
    * Wallets that receive credentials
    * Credential Issuers and their Authorisation Servers
* Support for:
    * Wallet-initiated issuance
    * Re-issuance of previously issued attestations
    * Issuer-initiated issuance via Credential Offer, using the Authorisation Code grant or the Pre-Authorised Code grant
    * The area of ​​application is browser-mediated and machine-to-machine (M2M) flows.

This document describes:

* Protocol flows for high assurance issuance
* Interfaces and endpoints, including Wallet invocation, Credential Offer, Pushed Authorisation Requests (PAR), Token Endpoint, Credential Endpoint and metadata

# 3. Normative Language

The keywords MUST, MUST NOT, REQUIRED, SHALL, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL are to be interpreted as commonly used in technical specifications.

# 4. Roles and Components

This specification uses the following roles:

* **Wallet Unit (WU):** A client application or component acting on behalf of the Holder to obtain and store Verifiable Credentials.
* **Holder:** The subject or representative of the subject who controls the Wallet Unit.
* **Attestation Provider (Issuer):** The entity that decides to issue Verifiable Credentials and controls issuance policy.
* **Authorisation Server (AS):** The OAuth 2.0 and OpenID provider responsible for authenticating the user and issuing tokens for the Issuer. It may be co-located with the Issuer.


# 5. Protocol Overview

The WE BUILD issuance profile is based on the OAuth 2.0 Authorisation Code Flow and the OpenID4VCI Pre-Authorised Code Flow (grant type `urn:ietf:params:oauth:grant-type:pre-authorized_code`) with the following mandatory features:

* Authorisation Code Flow for Wallet-initiated and Issuer-initiated issuance, and Pre-Authorised Code Flow for Issuer-initiated issuance (See NOTES **CS01_02**, **CS01_03**, **CS01_04**,**CS01_05** and **CS01_07**)
* OpenID4VCI SD-JWT-VC credential format profile (See NOTE **CS01_01**)
* Sender-constrained tokens, for example, using Demonstration of Proof of Possession (DPoP) or mutual TLS
* PKCE with `S256` code challenge method for all authorisation requests (Authorisation Code Flow)
* Pushed Authorisation Requests (PAR) for all authorisation requests (Authorisation Code Flow; the Pre-Authorised Code Flow does not use the Authorisation Endpoint and therefore involves no authorisation request)
* Wallet Unit Attestation (WUA = WIA + KA), per ARF 2.9 [6] and TS-03 [5] and profiled in CS-04 [7]: the WIA is used for client authentication at the PAR and Token endpoints (Authorisation Code Flow) or at the Token endpoint (Pre-Authorised Code Flow), and the KA for key binding at the Credential Endpoint

Issuance can be:

* **Wallet-initiated**: the Holder starts from the (B)WU and selects a credential type
* **Issuer-initiated**: the Issuer provides a **Credential Offer** that the (B)WU consumes, using either the Authorisation Code grant or the Pre-Authorised Code grant

Both modes are required in this profile.

> [!NOTE]
> **CS01_01**: ISO18013-5 and ISO18013-7 will be supported in subsequent versions, based on use-case requirements.

> [!NOTE]
> **CS01_02**: HAIP [2] mandates only the Authorisation Code Flow. Support for the Pre-Authorised Code Flow is a WE BUILD extension profiled directly on OpenID4VCI [1], for Issuer-initiated use cases where the Issuer has authenticated the Holder and prepared the issuance before the Wallet interaction starts; it is therefore used for Issuer-initiated issuance only (section 7.1).

> [!NOTE]
> **CS01_03**: OpenID4VCI [1] makes the Transaction Code (`tx_code`) OPTIONAL at the protocol level, but section 13.6.1 states that Pre-Authorised Code replay "must be prevented using other means" and names the Transaction Code as the single mitigation the design facilitates for that purpose. The other controls available in this profile, namely short-lived single-use codes and WIA client authentication, restrict redemption to attested Wallet Units but do not bind the code to the intended Holder (NOTE **CS01_04**). This profile therefore REQUIRES a Transaction Code by default for Credential Offers that use the Pre-Authorised Code grant, delivered via a channel separate from the Credential Offer (sections 7.2 and 7.4). The Transaction Code MAY be omitted only for Credential Offers delivered same-device, within a session in which the Issuer has authenticated the Holder, and using a Pre-Authorised Code with a lifetime of no more than 5 minutes (section 7.2). Same-device delivery removes the shoulder-surfing attack described in OpenID4VCI [1] section 13.6.1, but it does not prevent the interception of the Credential Offer link, for example by another app that registers the `openid-credential-offer://` scheme, or the leakage of that link. WIA client authentication does not mitigate these attacks (NOTE **CS01_04**). This profile accepts this residual risk for the short lifetime of the Pre-Authorised Code.

> [!NOTE]
> **CS01_04**: The Pre-Authorised Code Flow provides no PKCE-like mechanism to protect the Pre-Authorised Code. Unlike the authorisation code, which is bound to the WU session via PKCE and to the DPoP key via `dpop_jkt` at PAR (section 7.3), the Pre-Authorised Code is not bound to a session or key, so anyone who obtains a valid code can attempt to redeem it (OpenID4VCI [1], section 13.6.1). The WIA client authentication required at the Token Endpoint (section 7.4) restricts redemption to attested Wallet Units but does not bind the code to the intended Holder: an attacker who obtains the code, for example by scanning a QR code over the Holder's shoulder, can redeem it in their own attested Wallet Unit. Pre-Authorised Codes are therefore short-lived and single-use (section 7.2), and a Transaction Code is REQUIRED to bind the code to the Holder unless the conditions in section 7.2 apply (NOTE **CS01_03**).

> [!NOTE]
> **CS01_05**: OpenID4VCI [1] section 13.6.2 describes a Transaction Code phishing attack, in which an attacker operating a Credential Issuer site induces the Holder to enter into the Wallet a Transaction Code issued by an unrelated service, such as a payment service, and thereby obtains access to that service. OpenID4VCI RECOMMENDS that Wallets interact with trusted Credential Issuers only, and states that the Wallet MAY show the End-User the Credential Issuer endpoint before the Transaction Code is sent. Where a Transaction Code is used for the Pre-Authorised Code grant (NOTE **CS01_03**), both mitigations are profiled as normative requirements in section 7.2.

> [!NOTE]
> **CS01_06**: The authorisation request has no `nonce` parameter. OAuth 2.0 and OpenID4VCI [1] section 5.1 do not define one for this request. RFC 9126 [10] section 7.5 names PKCE, a unique `state` or the OIDC `nonce` as alternative ways to prevent request URI swapping, and this profile requires both PKCE with `S256` and `state`.

> [!NOTE]
> **CS01_07**: Issuance can take place to the EUDI Wallet and to the EB Wallet (EBW). The EUDI Wallet resides on the holder's mobile device. The EBW is a server-based application. The EUDI Wallet is invoked using the custom scheme "eu-eaa-offer://" ([11] section 4.1 requirement GEN-REQ-4.1-06). Since the EBW is a server-based application, it is invoked using the standard "https://" scheme.

> [!NOTE]
> **CS01_06**: The authorisation request has no `nonce` parameter. OAuth 2.0 and OpenID4VCI [1] section 5.1 do not define one for this request. RFC 9126 [10] section 7.5 names PKCE, a unique `state` or the OIDC `nonce` as alternative ways to prevent request URI swapping, and this profile requires both PKCE with `S256` and `state`.

# 6. High-level Flows

This section presents the flows as text-based sequence descriptions.

Before discussing the various options, it is useful to outline a number of underlying principles and key considerations.

OpenID4VCI 1.1 [14] introduces a mechanism that enables native communication between the wallet and the issuer. In this context, native means direct communication, without browser intervention.
This mechanism is designed to support applications that wish to manage the user authorisation process via a native experience. However, it also offers opportunities for machine-to-machine (M2M) communication, as this type of interaction also takes place without browser intervention.
This mechanism is called 'Interactive Authorisation'.

As a consequence there are two ways for the wallet to obtain an access token, provided that this functionality is supported:
* the browser-mediated route - communication via the front-channel, 
* the native route, called 'Interactive Authorisation' - communication via the back-channel. 

The Authorisation server indicates in its metadata whether 'Interactive Authorisation' is supported, but it is at all times the wallet that decides whether it wishes to use it. This applies to both wallet-initiated and issuer-initiated scenarios.

Furthermore, in the issuer-initiated scenario, the method by which the credential offer is presented to the wallet is also a relevant factor. The following options can be identified:
1. fully interactive - user interaction involved on both sides (issuer and wallet);
2. fully automated (M2M) - no user interaction involved at all;
3. semi-interactive/semi-automated (U2M) - user interaction occurs only on the issuer's side. The issuance of the verifiable credential is accepted automatically by the business wallet.

The first point applies to both the EUDI Wallet and EBW. In this case the credential offer must be presented via the front-channel.
Two and three apply exclusively to EBW. In that case, it is preferable to present the credential offer via the back-channel, allowing the process on the EBW side to be fully automated.<br/>The mirrored variant of three is not taken into account, as it falls under the category 'wallet-initiated'.

> [!NOTE]
>Issuers must be aware that in case of 'Interactive Authorisation' it is not possible for the Authorisation server to perform browser-based redirects if its internal operations require them.


## 6.1 Wallet-initiated Issuance Flow

**Actors**: Holder, WU, Issuer (AS and Credential Issuer).

The starting point for wallet-initiated flows is that the WU possesses the Issuer's identifier (`credential_issuer`; in URL format). How the WU did obtain the Issuer's identifier is out of scope of this specification.


### 6.1.1 Configuration and discovery

1. The WU retrieves Issuer metadata, which includes:
    * Credential Issuer metadata
    * Mapping between credential types and `scope` values
	* The name of one or more OAuth 2.0 Authorisation servers

2. The WU retrieves Issuer's Authorisation Server metadata, which includes:
    *  `authorization_endpoint`: REQUIRED.<br/>The URL where the WU redirects the user to log in and grant authorisation (default behavior. Pattern 'browser-mediated interactive flow').
    * `scopes_supported`: A list of the access scopes that the server supports.

### 6.1.2 User selects credential

1. The Holder chooses a credential type, for example, a PID, QEAA or business credential.
2. The WU selects the appropriate Issuer and the corresponding `scope` value.

### 6.1.3 Pushed Authorisation Request (PAR)

1. The WU constructs an authorisation request containing, at a minimum:
	* `client_id`
 	* `scope` identifying the credential type
	* `code_challenge` using PKCE `S256`
 	* `redirect_uri`
    * `response_type=code`
    * `state`
2. The WU sends this request to Issuer's Authorisation server's PAR endpoint, with client authentication bound to the (B)WUA depending on the type of wallet used (EUDI wallet: WUA; EBW: BWUA).
3. The PAR endpoint returns a `request_uri` and a validity period.

### 6.1.4 User authorisation

1. The WU directs (redirect) the Holder’s user-agent to the Authorisation endpoint with the `request_uri` obtained from PAR.
2. The Holder authenticates to the AS in accordance with Issuer’s policy.<br/>For instance retrieving data from the wallet using OpenID4VP [12].
3. The Holder consents to the issuance of the requested credential.
4. The AS redirects back to the WU with an authorisation `code` and `state`.

### 6.1.5 Token request

1. The WU sends a token request to the Token Endpoint, including:
   * `grant_type=authorization_code`
   * `code`
   * `redirect_uri`
   * `code_verifier` matching the earlier `code_challenge`
   * client authentication using (B)WUA (EUDI wallet: WUA; EBW: BWUA).
2. The Token Endpoint validates the request and returns:
   * sender-constrained `access_token`
   * optional `refresh_token` for credential refresh

### 6.1.6 Credential request

1. The WU sends a request to the Credential Endpoint containing:
	* `Authorization: DPoP {access_token}`
 	* the requested credential format (SD-JWT-VC; see NOTE **CS01_01**)
  	* a `proof` object using the `JWT` proof type that binds the credential to the WU’s subject key

3. The Credential Issuer validates:
	* the access token and its sender-constraining mechanism
 	* the proof JWT
  	* issuance policy

5. The Issuer returns the issued SD-JWT-VC.


### 6.1.7 Storage

1. The WU validates the credential signature and Issuer binding.
2. The WU stores the credential under the Holder's control.


## 6.2 Issuer-initiated Issuance via Credential Offer

**Actors**: Holder, WU, Issuer (AS and Credential Issuer).

Issuer-initiated issuance always starts from a **Credential Offer**. The offer carries the `authorization_code` grant, the `urn:ietf:params:oauth:grant-type:pre-authorized_code` grant, or both (section 8.2). Sections 6.2.1 to 6.2.4 are common to both grants. The flows diverge only at the token step, 6.2.5 for the Authorisation Code grant and 6.2.6 for the Pre-Authorised Code grant, and converge again at 6.2.7.

Where the Pre-Authorised Code grant is used, the Issuer authenticates the Holder and prepares the issuance **before** the Wallet interaction starts. That grant does not use the Authorisation Endpoint or PAR: the WU exchanges the Pre-Authorised Code for an Access Token directly at the Token Endpoint (OpenID4VCI [1], Pre-Authorized Code Flow). Because there is no authorisation request, no PKCE-like mechanism protects the Pre-Authorised Code (see NOTE **CS01_04**).

### 6.2.1 Issuance decision

1. The Holder interacts with the Issuer through an Issuer-specific business process, for example, digital onboarding, customer due diligence or contract signing.
2. As part of this process, the Issuer authenticates the Holder and obtains the consent and data required for issuance. How this is done is out of scope of this specification.
3. Following successful internal checks, the Issuer decides to issue one or more credentials.

Part of this process involves determining the type of wallet involved and, in the case of a business wallet, obtaining the EBWOID (or Legal Name) of the intended business wallet owner. The method for determining this is left to the issuer.

The EBWOID (or legal name) will be used to retrieve the business wallet’s credential-offer endpoint from the European Digital Directory (EDD) [13].


### 6.2.2 Credential Offer creation

1. The Issuer constructs a **Credential Offer object** (section 8.2) that includes:
   * the `credential_issuer` identifier
   * `credential_configuration_ids`: one or more identifiers, each matching a key in `credential_configurations_supported` in the Credential Issuer metadata (section 7.7)
   * a `grants` object carrying one or both of:
     * `authorization_code`, optionally with `issuer_state`
     * `urn:ietf:params:oauth:grant-type:pre-authorized_code`, containing a short-lived, single-use `pre-authorized_code` and, unless the conditions in section 7.2 apply, a `tx_code` object

2. Where the offer uses the Pre-Authorised Code grant with a `tx_code` object, the Issuer generates the Transaction Code and delivers it to the Holder via a channel **separate** from the Credential Offer, for example, by text message or email (section 7.2, NOTE **CS01_03**).

### 6.2.3 Credential Offer delivery and Wallet invocation

**The target wallet is an EUDI-wallet**

The Issuer delivers the offer to the Holder by one of:
* displaying a QR code that encodes a URL which uses the `eu-eaa-offer://` or `openid-credential-offer://` scheme to invoke the WU
* sending a link that uses the `eu-eaa-offer://` or `openid-credential-offer://` scheme to a device with a registered WU (front-channel; redirect).

Both same-device and cross-device delivery methods MUST be supported.<br/>
Credential Offers without a `tx_code` object MUST NOT be delivered as a QR code (section 7.2).

**The target wallet is a business wallet**

1. The Issuer retrieves the WU's `credential_offer_endpoint` by using the lookup service at EDD ([13] section 6.5.3, details in Annex C.)
   
2. The Issuer sends the Credential Offer to the WU's `credential_offer_endpoint` over the front-channel (redirect).

### 6.2.4 WU processes the offer

1.	The WU is triggered via the front-channel (redirect) and receives the Credential Offer.

2. The WU verifies that the `credential_issuer` value identifies a trusted Credential Issuer, and terminates processing otherwise (section 7.2, NOTE **CS01_05**).

3.	The WU parses the offer and determines:
   * Issuer base URL
   * the offered `credential_configuration_ids`
   * which grant type(s) the offer carries, and for the Pre-Authorised Code grant the `pre-authorized_code` and the `tx_code` requirements (`input_mode`, `length`, `description`)

4. The WU retrieves Issuer metadata and resolves each `credential_configuration_ids` value against `credential_configurations_supported`, obtaining the credential type and, for the Authorisation Code grant, the `scope` value to use in the authorisation request (section 7.7).

5. The WU displays the offer to the Holder and asks for confirmation to proceed.

### 6.2.5 Authorisation and token exchange (Authorisation Code grant)

1. The WU initiates the Authorisation Code Flow using PAR as defined in Section 6.1, using the `scope` values resolved in 6.2.4 and including `issuer_state` unchanged where the offer provided one.

2. The remainder of the flow, including authorisation, token request, credential request and storage, is identical to the Wallet-initiated flow.

### 6.2.6 Token request (Pre-Authorised Code grant)

1. Where the offer contains a `tx_code` object, the WU prompts the Holder to enter the Transaction Code received from the Issuer, rendering the input screen according to the `tx_code` object and displaying its `description` where present. Before submitting, the WU displays the Credential Issuer endpoint to which the Transaction Code will be sent (section 7.2, NOTE **CS01_05**).

2. The WU sends a token request directly to the Token Endpoint, without any prior Authorisation Endpoint or PAR interaction, including:
   * `grant_type=urn:ietf:params:oauth:grant-type:pre-authorized_code`
   * `pre-authorized_code` from the Credential Offer
   * `tx_code` entered by the Holder, where the offer contains a `tx_code` object
   * client authentication using (B)WUA (EUDI wallet: WUA; EBW: BWUA).

3. The Token Endpoint validates the Pre-Authorised Code and, where one was required, the Transaction Code, and returns:
   * sender-constrained `access_token`
   * optional `refresh_token` for credential refresh

### 6.2.7 Credential Request, validation and storage

The Wallet sends a Credential Request (or Batch Request) to the Credential Endpoint, including:

* `Authorization: DPoP {access_token}`
* SD‑JWT‑VC configuration
* `proof` object

Credential validation and storage are identical to the Wallet-initiated flow, Sections 6.1.6 and 6.1.7. Deferred issuance applies as described in Section 6.3.

## 6.3 Deferred Credential Request

Support for deferred issuance is OPTIONAL for Issuers (section 7.6). Where supported, deferred issuance applies to both wallet-initiated and issuer-initiated flows.

When the Credential Issuer cannot immediately produce one or more credentials:

1. The Issuer returns:
    * `transaction_id`
    * optional `interval` (retry hint)

2. The WU MUST store the `transaction_id` associated with the pending credential(s).

3. The WU periodically retries the Deferred Credential Endpoint with the `transaction_id` until:
    * the credential is successfully issued, or
    * the Issuer signals an unrecoverable error.

4. Batch requests may contain a mix of immediate and deferred items. Each deferred item receives its own `transaction_id` and can be polled independently.

## 6.4 Re-issuance Flow

Re-issuance is the replacement of an attestation that already exists in a Wallet Unit by an attestation of the same attestation type, issued by the same Attestation Provider to the same Wallet Unit. Re-issuance keeps a valid technical attestation available throughout the administrative validity of the underlying attestation, is always initiated by the WU, and, to the maximum extent possible, requires no User authentication or interaction (ARF 2.9 [6], Annex 2, Topic 10, ISSU_42; Discussion Paper for Topic B [9]).

Support for re-issuance is OPTIONAL for Issuers. The Issuer requirements in this section and in sections 7.8 and 8.4 apply where the Issuer supports re-issuance (section 9).

**Actors**: Holder, WU, Issuer (AS and Credential Issuer).

### 6.4.1 Re-issuance triggers

Re-issuance can be triggered by:

* **Approaching end of technical validity**: the WU initiates re-issuance ahead of expiry, some time before the existing attestation expires (ARF 2.9 [6], ISSU_50).
* **Attribute value changes**: when the value of one or more attributes changes, the Issuer revokes the existing attestation and, where the User's contact details are known, notifies the User out of band with a request to obtain a re-issued attestation (ARF 2.9 [6], VCR_09).
* **Depletion of once-only or batch credentials**: the WU initiates re-issuance when the supply of single-use or batch-issued attestations is exhausted.
* **Manual re-issuance**: the User manually initiates re-issuance of an attestation from the WU (ARF 2.9 [6], ISSU_58).

### 6.4.2 Re-issuance using the Refresh Token grant

The primary re-issuance mechanism is the OpenID4VCI Refresh Token grant at the Token Endpoint, so that re-issuance requires no User authentication or interaction to the maximum extent possible.

1. During the original issuance, the Issuer returns a `refresh_token` alongside the `access_token` (section 6.1.5). The refresh token is sender-constrained (DPoP-bound) and bound to the WU that received the original attestation (section 7.8).
2. When a re-issuance trigger occurs, the WU sends a token request to the Token Endpoint, including:
   * `grant_type=refresh_token`
   * the `refresh_token` issued during the previous exchange
   * a DPoP proof using the key to which the refresh token is bound
   * client authentication using the (B)WUA, as at the original Token Request (section 7.4)
4. The Token Endpoint validates the refresh token, the DPoP proof and the (B)WUA, verifies that re-issuance is to the same WU as the existing attestation, and returns:
   * a new sender-constrained `access_token`
   * a rotated `refresh_token` for the next re-issuance
5. The WU sends a Credential Request to the Credential Endpoint as in section 6.1.6, using the new access token, and presenting a fresh Key Attestation where required, so that the Issuer can verify that the re-issued device-bound attestation is bound to the same WSCA/WSCD as the attestation it replaces (section 7.8).
6. The Issuer returns the re-issued attestation in the profiled credential format.
7. The WU validates and stores the re-issued attestation, compares its attribute values with those of the existing attestation and notifies the User of any differences, and deletes the replaced attestation after successful re-issuance (section 7.8).

Because no authorisation code is involved, no front-channel User interaction takes place in this flow.

### 6.4.3 Fallback to the full authorisation flow

Where no valid refresh token exists, or the Authorisation Server requires re-authentication (for example, after attribute value changes), the WU falls back to the full Authorisation Code Flow (section 6.1) or processes a new Credential Offer (section 6.2). The remainder of the flow, including authorisation, token request, credential request and storage, is identical to those flows.

> [!NOTE]
> CS01_02: Batch issuance and batch re-issuance per ARF 2.9 [6] and the Discussion Paper for Topic B [9] will be specified in a subsequent version of this document.


## 6.5 M2M - Wallet-initiated Issuance Flow

This section provides support for the following processing operations:
1. fully automated (M2M) - no user interaction involved at all;
3. semi-interactive/semi-automated (U2M) - user interaction occurs only on the business wallet's side. The issuance of the verifiable credential is done automatically by the issuer.

**Actors**: Holder, WU, Issuer (AS and Credential Issuer).

The starting point for wallet-initiated flows is that the WU possesses the Issuer's identifier (`credential_issuer`; in URL format). How the WU did obtain the Issuer's identifier is out of scope of this specification.

### 6.5.1 Configuration and discovery

1. The WU retrieves Issuer metadata, which includes:
    * Credential Issuer metadata
    * Mapping between credential types and `scope` values
	* The name of one or more OAuth 2.0 Authorisation servers

2. The WU retrieves Issuer's Authorisation Server metadata, which includes:
    *  `require_interactive_authorization`: OPTIONAL.<br/>A boolean indicating whether the Authorisation server only accepts Interactive Authorisation for credential issuance. If omitted, the default value is false.<br/>This parameter MUST NOT be present if `authorization_challenge_endpoint` is omitted.<br/>Note that the presence of authorization_challenge_endpoint is sufficient for a WU to determine that it can use Interactive Authorisation.
    * `authorization_challenge_endpoint`: OPTIONAL.<br/>The `authorization_challenge_endpoint` is an HTTP API at the Authorisation server that accepts HTTP POST requests with parameters in the HTTP request message body using the application/x-www-form-urlencoded format.
    * `scopes_supported`: A list of the access scopes that the server supports.

`authorization_challenge_endpoint` ('Interactive Authorisation') is therefore the alternative to `authorization_endpoint` (browser-mediated). Use of `authorization_endpoint` requires communication via the front-channel, whereas `authorization_challenge_endpoint` provides the functionality via the back-channel.

### 6.5.2 User selects credential

1. The Holder chooses a credential type, for example, a PID, QEAA or business credential.
2. The WU selects the appropriate Issuer and the corresponding `scope` value.

### 6.5.3 Interactive Authorisation flow

Interaction occurs directly between the WU and Issuer's Authorisation server rather than being intermediated by a browser.
The WU selected this method based on the presence of the parameter `authorization_challenge_endpoint` in Issuer's Authorisation server metadata. By doing so, the WU indicates a preference for back-channel communication.<br/>It is up to the Issuer's Authorisation server to decide whether to accommodate this or to enforce front-channel communication instead. After all, according to Issuer's Authorisation server, there may be reasons why 'front-channel' communication is more suitable for the specific case (e.g. additional user input is required or various cards are needed from both the EUDI wallet and EBW).

The WU constructs an authorisation request containing, at a minimum:
	* `client_id`
 	* `scope` identifying the credential type
	* `code_challenge` using PKCE `S256`
 	* `redirect_uri`
    * `response_type=code`
    * `state`
    * `nonce`
    * `interaction_types_supported`, comma-separated list of strings indicating the types of interactions that the WU supports.
   	   * MUST contain the following value for M2M<br/>"urn:openid:dcp:ia:openid4vp_presentation"
   	   * MUST contain the following values in case of U2M<br/>"urn:openid:dcp:ia:openid4vp_presentation", "urn:openid:dcp:ia:auth_via_web"
2. The WU sends this request to the Authorisation server's `authorization_challenge_endpoint` (ACE), with client authentication bound to the BWUA (EBW).
3. The `authorization_challenge_endpoint` response is either an authorisation code or an error code.<br/>The following situations may occur:
	* The data in the initial request is sufficient to grant access.
		* The response is an authorisation code.
	* The data in the initial request is not sufficient to grant access.
 		* The response is an error code.
   			* `error` : "insufficient_authorization"
      		* `interaction_type_required`: "urn:openid:dcp:ia:openid4vp_presentation"
        	* `auth_session`: session_id voor binding subsequent requests to this session
         	* `openid4vp_request`
  	* If the Authorisation server determines that authorisation via the web (using a browser) is more appropriate, and if `interaction_type_required` contains the value "urn:openid:dcp:ia:auth_via_web"
 		* The response is an error code.
   			* `error` : "insufficient_authorization"
      		* `interaction_type_required`: "urn:openid:dcp:ia:auth_via_web"
        	* `request_uri`: "urn:ietf:params:oauth:request_uri:218swRPh4QX8ZfXKb413i936OxB"
         	* `expires_in`<br/><br/>If the (initial) request contains `code_challenge`, the request can be stored, just like the PAR endpoint (6.1.3), and the request URI under which this authorisation request is stored can be returned immediately (`request_uri`). Processing can then continue directly at 6.1.4 User authorisation, else processing must continue at 6.1.3 Pushed Authorisation Request (PAR).<br/>


### 6.5.4 Intermediate Authorisation Challenge Request

1. The WU constructs an authorisation request containing, at a minimum:
	* `auth_session`
 	* `openid4vp_response`<br/>this is the answer on a previous response (error, `interaction_type_required`: "urn:openid:dcp:ia:openid4vp_presentation")
2. The WU sends this request to the Authorisation server's `authorization_challenge_endpoint` (ACE), with client authentication bound to the BWUA (EBW).
3. The `authorization_challenge_endpoint` response is either an authorisation code or an error code. See above (6.5.4), except that initial must be read as intermediate.


### 6.5.5 Token request

Same as 6.1.5

### 6.5.6 Credential request

Same as 6.1.6


### 6.5.7 Storage

Same as 6.1.7


## 6.6 M2M - Issuer-initiated Issuance via Credential Offer

This section provides support for the following processing operations:
1. fully automated (M2M) - no user interaction involved at all;
3. semi-interactive/semi-automated (U2M) - user interaction occurs only on the issuer's side. The issuance of the verifiable credential is accepted automatically by the business wallet.

**Actors**: Holder, WU, Issuer (AS and Credential Issuer).

Issuer-initiated issuance always starts from a **Credential Offer**. The offer carries the `authorization_code` grant, the `urn:ietf:params:oauth:grant-type:pre-authorized_code` grant, or both (section 8.2). Sections 6.2.1 to 6.2.4 are common to both grants. The flows diverge only at the token step, 6.2.5 for the Authorisation Code grant and 6.2.6 for the Pre-Authorised Code grant, and converge again at 6.2.7.

Where the Pre-Authorised Code grant is used, the Issuer authenticates the Holder and prepares the issuance **before** the Wallet interaction starts. That grant does not use the Authorisation Endpoint or PAR: the WU exchanges the Pre-Authorised Code for an Access Token directly at the Token Endpoint (OpenID4VCI [1], Pre-Authorized Code Flow). Because there is no authorisation request, no PKCE-like mechanism protects the Pre-Authorised Code (see NOTE **CS01_04**).

The following rules apply for using the Pre-Authorised Code grant.

**Fully automated mode** – i.e., no user interface on either the Issuer's side or the WU's side.<br/>The Pre-Authorised Code grant type MUST NOT be used. The WU MUST always authenticate the Wallet Owner, allowing it to verify that neither the Wallet nor the EBWOID has been revoked.

**Semi-automated mode** – i.e., a user interface on the Issuer's side, but no user interface on the WU's side.<br/>The Pre-Authorised Code grant type MAY be used, but only if the Wallet Owner has already been authenticated by the WU during a preceding step. In this case, the Credential Offer MUST NOT include a Transaction Code (tx-code), as there is no user interaction on the WU's side.

### 6.6.1 Issuance decision

1. The Holder interacts with the Issuer through an Issuer-specific business process, for example, digital onboarding, customer due diligence or contract signing.
2. As part of this process, the Issuer authenticates the Holder and obtains the consent and data required for issuance. How this is done is out of scope of this specification.
3. Following successful internal checks, the Issuer decides to issue one or more credentials.

Part of this process involves determining the type of wallet involved and, in the case of a business wallet, obtaining the EBWOID (or Legal Name) of the intended business wallet owner. The method for determining this is left to the issuer.

The EBWOID (or legal name) will be used to retrieve the business wallet’s credential-offer endpoint from the European Digital Directory (EDD) [13].

> [!NOTE]
>In a fully automated scenario, this step is either skipped or handled in another manner preferred by the issuer.


### 6.6.2 Credential Offer creation

1. The Issuer constructs a **Credential Offer object** (section 8.2) that includes:
   * the `credential_issuer` identifier
   * `credential_configuration_ids`: one or more identifiers, each matching a key in `credential_configurations_supported` in the Credential Issuer metadata (section 7.7)
   * a `grants` object carrying one or both of:
     * `authorization_code`, optionally with `issuer_state`
     * `urn:ietf:params:oauth:grant-type:pre-authorized_code`, containing a short-lived, single-use `pre-authorized_code`, but not a `tx_code` object

### 6.6.3 Credential Offer delivery and Wallet invocation

**The target wallet is a business wallet**

1. The Issuer retrieves the WU's `credential_offer_push_endpoint` by using the lookup service at EDD ([13] section 6.5.3, details in Annex C.)
   
If the lookup does not yield a `credential_offer_push_endpoint`, the business wallet does not support M2M. In that case, the only alternative is interactive processing (section 6.2).

2. The Issuer sends the Credential Offer to the WU's `credential_offer_push_endpoint` over the back-channel (POST).
   * The Issuer MUST identify itself with Issuer Authentication. (Annex B).
   * Because the Credential Offer Object is not signed, the Credential Offer MUST be transferred by reference (use of `credential_offer_uri`).

If the WU determines that automated processing is not applicable to the case at hand, it MAY respond with an error (HTTP status code 403; see 6.6.4). In such a scenario, the Issuer MAY continue with 6.2.3, provided that the mode allows for this (semi-interactive/semi-automated (U2M)).

### 6.6.4 WU processes the offer

1. The WU is triggered via the back-channel (POST) and receives the Credential Offer.

2. The WU verifies the `ebw_issuer_assertion` with which the Issuer has identified itself. If one or more checks fail, the WU aborts the process.

3. The WU retrieves the `credential_offer'.

4. The WU verifies that the `credential_issuer` value identifies a trusted Credential Issuer, and terminates processing otherwise (section 7.2, NOTE **CS01_05**).

5. The WU parses the offer and determines:
   * Issuer base URL
   * the offered `credential_configuration_ids`
   * which grant type(s) the offer carries, and for the Pre-Authorised Code grant the `pre-authorized_code`.

6. The WU retrieves Issuer metadata and resolves each `credential_configuration_ids` value against `credential_configurations_supported`, obtaining the credential type and, for the Authorisation Code grant, the `scope` value to use in the authorisation request (section 7.7).

7. The WU verifies, based on it's policy, whether automated processing (M2M) is permitted for the authenticated Issuer and the credential type being offered.<br/>
   * If the WU accepts the credential offer, it MUST respond with HTTP status code 202 (Accepted).<br/>
   * If the WU, according to its policy, does not wish to process the credential in question via an automated (M2M) method, it MUST respond with an error (HTTP status code 403; see 6.6.3).

   The Issuer expects the credential issuance to be processed automatically.<br/>The WU MUST therefore be able to accept a pushed Credential Offer without requiring any interaction from the Wallet Owner, provided that an approval rule exists for the authenticated Issuer and the credential type being offered.<br/>An exception applies to the re-issuance of an attestation that the Wallet Owner has previously accepted (see Section 6.4), which does not require an approval rule. All approval rules MUST be transparent to the Wallet Owner and remain under the Wallet Owner's control.


### 6.6.5 Authorisation and token exchange (Authorisation Code grant)

1. The WU initiates the Authorisation Code Flow as defined in Section 6.5, using the `scope` values resolved in 6.6.4 and including `issuer_state` unchanged where the offer provided one.

2. The remainder of the flow, including authorisation, token request, credential request and storage, is identical to the M2M Wallet-initiated flow (section 6.5).

### 6.6.6 Token request (Pre-Authorised Code grant)

1. The WU sends a token request directly to the Token Endpoint, without any prior Authorisation Endpoint (ACE), including:
   * `grant_type=urn:ietf:params:oauth:grant-type:pre-authorized_code`
   * `pre-authorized_code` from the Credential Offer
   * client authentication bound to the BWUA (EBW).

3. The Token Endpoint validates the Pre-Authorised Code and returns:
   * sender-constrained `access_token`
   * optional `refresh_token` for credential refresh

### 6.6.7 Credential Request, validation and storage

The Wallet sends a Credential Request (or Batch Request) to the Credential Endpoint, including:

* `Authorization: DPoP {access_token}`
* SD‑JWT‑VC configuration
* `proof` object

Credential validation and storage are identical to the Wallet-initiated flow, Sections 6.1.6 and 6.1.7. Deferred issuance applies as described in Section 6.3.


# 7. Normative Requirements

This section summarises the mandatory requirements for WE BUILD implementations.

## 7.1 Common requirements (WU and Issuer)

Both WU and Issuer **MUST**:

1. Support the Authorisation Code Flow for Wallet-initiated and Issuer-initiated credential issuance. Grant types other than `authorization_code` and `urn:ietf:params:oauth:grant-type:pre-authorized_code` MUST NOT be used for credential issuance.
2. Support the SD-JWT-VC credential format profile as defined for OpenID4VCI.
3. Support sender-constrained tokens, for example, using DPoP or mutual TLS.
4. Support PKCE with the `S256` code challenge method for all authorisation requests.
5. Use the (B)WUA ((B)WIA and KA) as defined in CS-04 [7] and CS-05[13];<br/>CS-04 is authoritative for WUA structure, validity, revocation and binding, and this specification references it rather than restating those rules. The same applies to CS-05, but in the context of the BWUA.

WUs **MUST** additionally:

1. Support the Pre-Authorised Code Flow (grant type `urn:ietf:params:oauth:grant-type:pre-authorized_code`) for Issuer-initiated issuance, since a Wallet Unit does not control which grant type an Issuer offers.

WUs (EBW) **MUST** additionally:

1. Ensure that the business wallet’s credential-offer endpoint is discoverable via the EDD lookup service (see also CS-05 section 7.4.2 [13]).

Both WU (EBW) and Issuer **MAY**:

1. Support the Interactive Authorisation mechanism for M2M.<br/>Through this mechanism, the EB wallet can automatically request a verifiable credential.

Issuers **MAY** additionally:

1. Support the Pre-Authorised Code Flow for Issuer-initiated issuance where the use case calls for it (NOTE **CS01_02**). Issuers that do so MUST meet the additional requirements in sections 7.2, 7.4 and 7.7.

## 7.2 Credential Offer

Issuers **MUST**:

1. Support the grant type `authorization_code` in Credential Offers, aligned with OpenID4VCI.
2. Include `credential_configuration_ids` in every Credential Offer, each value matching a key in `credential_configurations_supported` in the Credential Issuer metadata (section 7.7). Credential Offers do not carry `scope` values in either grant type; the Wallet resolves the `scope` for the Authorisation Code Flow from Issuer metadata (OpenID4VCI [1], sections 4.1.1 and 5.1.2).
3. Support both same-device and cross-device sending of Credential Offers.
4. Support at least the `openid-credential-offer://` custom URL scheme for Wallet invocation.

Issuers that support the Pre-Authorised Code Flow (section 7.1) **MUST** additionally:

1. Support the grant type `urn:ietf:params:oauth:grant-type:pre-authorized_code` in Credential Offers, aligned with OpenID4VCI.
2. Ensure that each `pre-authorized_code` is short-lived and single-use.
3. Include a `tx_code` object in every Credential Offer that uses the `urn:ietf:params:oauth:grant-type:pre-authorized_code` grant type, as the replay mitigation required by OpenID4VCI [1] section 13.6.1, except where all of the conditions in item 5 are met (NOTES **CS01_03** and **CS01_04**).
4. Where a `tx_code` object is included, deliver the Transaction Code to the Holder via a channel separate from the Credential Offer, for example, by text message or email (OpenID4VCI [1], section 4.1.1).
5. Where a Credential Offer that uses the `urn:ietf:params:oauth:grant-type:pre-authorized_code` grant type does not include a `tx_code` object, ensure that all of the following apply:
    * the Credential Offer is delivered same-device, within a session in which the Issuer has authenticated the Holder (for example, an `openid-credential-offer://` link opened from the Issuer's authenticated app or web session), and is never delivered as a QR code; and
    * the `pre-authorized_code` has a lifetime of no more than 5 minutes.

WUs **MUST**:

1. Be able to parse a Credential Offer that uses `authorization_code` as the grant type.
2. Resolve each `credential_configuration_ids` value against `credential_configurations_supported` in the Issuer metadata, and use the `scope` value from the resolved entry in the authorisation request.
3. Support invocation via the `openid-credential-offer://` custom URL scheme.
4. Be able to parse a Credential Offer that uses `urn:ietf:params:oauth:grant-type:pre-authorized_code` as the grant type, including the `tx_code` object and its `input_mode`, `length` and `description` parameters.
5. Where the Credential Offer contains a `tx_code` object (including an empty one), prompt the Holder for the Transaction Code, supporting both the `numeric` (default) and `text` input modes, and send the entered value in the `tx_code` parameter of the Token Request.
6. Where the `authorization_code` grant object in a Credential Offer contains an `issuer_state` value, include it unchanged as the `issuer_state` parameter of the subsequent authorisation request (OpenID4VCI [1], section 4.1.1).
7. Process Credential Offers only from Credential Issuers that the WU trusts, terminating processing where the `credential_issuer` value is not trusted (OpenID4VCI [1], section 13.6.2, NOTE **CS01_05**).

WUs **SHOULD**:

1. Display the Credential Issuer endpoint to which a Transaction Code will be sent, and ask the Holder for confirmation, before submitting the Token Request (OpenID4VCI [1], section 13.6.2, NOTE **CS01_05**).

WUs (EUDI-wallet) **SHOULD**:

1. Also support invocation via the custom URL scheme `eu-eaa-offer://`, as this is the method prescribed by ETSI.


## 7.3 Authorisation Endpoint and PAR

The requirements in this section apply to the Authorisation Code Flow only. The Pre-Authorised Code Flow does not use the Authorisation Endpoint or PAR; its Token Endpoint requirements are given in section 7.4.

Issuers **MUST**:

1. Require Pushed Authorisation Requests (PAR) for all authorisation requests. Direct front-channel authorisation requests without PAR MUST NOT be used.
2. Ensure that the Wallet authenticates at the PAR endpoint using the same method as used for client authentication at the Token Endpoint.
3. Verify the WIA presented at the PAR endpoint as at the Token Endpoint, including that its `x5c` signing certificate chains to a trust anchor on the Trusted List for Wallet Providers (see section 7.4; TS-03 [5], clause 2.2.1.2; CS-04 [7]).

WUs **MUST**:

1. Use PAR for all authorisation requests.
2. Use the `scope` parameter to indicate the credential type to be issued. Each `scope` value MUST map to a specific credential type that is known from Issuer metadata or from the Credential Offer.
3. Ensure that the `client_id` in the PAR request matches the `sub` claim in the WIA (Wallet Instance Attestation) JWT used for client authentication.
4. Include `dpop_jkt` (the JWK Thumbprint of the DPoP key that the WU uses at the Token Request) in the PAR request to bind the issued authorisation code to the DPoP key (RFC 9449 [8], Section 10), so that the sender-constraint holds from PAR through to the Access Token. Binding the code at PAR is the OpenID4VCI / RFC 9449 mechanism and is to be confirmed for this profile.

## 7.4 Token Endpoint and Wallet Attestation

WUs **MUST**:

1. Authenticate at the Token Endpoint using the (B)WIA, a Wallet Attestation per OpenID4VCI [1] v1.0 Appendix E (`typ: oauth-client-attestation+jwt`), sent with its Proof-of-Possession (`oauth-client-attestation-pop+jwt`) in the PAR and Token Request. The WIA is profiled in CS-04 [7], the BWIA in CS-05 [13] (TS-03 [5], clause 2.2.1.1).
2. Convey the Wallet Provider signing certificate in the `x5c` JOSE header of the WIA, with intermediate certificates as needed. The Wallet Provider identity is inferred from this certificate; `iss` is not used (TS-03 [5], clause 2.2.1).
3. Ensure the `sub` claim in the WIA equals the `client_id` used in PAR and Token Requests.

Issuers **MUST**:

1. Verify the WIA signature under the signing certificate in the `x5c` JOSE header, and verify that this certificate chains to a trust anchor on the Trusted List for Wallet Providers, using `x5c` intermediate certificates as needed (TS-03 [5], clause 2.2.1.2).
2. Verify that the WIA has not expired (TS-03 [5], clause 2.2.1.2).
3. Verify the WIA Proof-of-Possession under the `cnf` key (TS-03 [5], clause 2.2.1.2).

Issuers **SHOULD**:

1. Support refresh tokens for credential refresh, following OpenID4VCI guidance on refresh usage and lifetime. Where re-issuance is supported, sender-constrained refresh tokens are REQUIRED and are specified normatively in section 7.8.

> [!NOTE]
> TS-03 [5] v1.5.2 removed the v1.5.1 requirements that the WU uses the WIA `cnf` key as the DPoP key and checks the Access Token `cnf.jkt` against that key. This profile does not require them (CS-04 [7], section 7.3). The Access Token is sender-constrained as in section 7.1, item 3.

In the Pre-Authorised Code Flow, WUs **MUST** additionally:

1. Authenticate at the Token Endpoint using the WIA and its Proof-of-Possession as specified in items 1 and 2 above; since this flow has no PAR step, both are sent with the Token Request only. OpenID4VCI [1] makes client authentication OPTIONAL for the `urn:ietf:params:oauth:grant-type:pre-authorized_code` grant type; this profile REQUIRES it.
2. Include the `pre-authorized_code` from the Credential Offer in the Token Request, together with, where the Credential Offer contained a `tx_code` object, the Transaction Code entered by the Holder in the `tx_code` parameter (section 7.2).
3. Where DPoP is used, send the DPoP proof with the Token Request. Because this flow has no PAR step (and hence no `dpop_jkt` code binding, section 7.3), the DPoP binding is established at the Token Request.

In the Pre-Authorised Code Flow, Issuers **MUST** additionally:

1. Reject Token Requests that use the `urn:ietf:params:oauth:grant-type:pre-authorized_code` grant type without client authentication with a valid WIA. Anonymous access (`pre-authorized_grant_anonymous_access_supported`) MUST NOT be offered.
2. Verify that the `pre-authorized_code` was issued by their AS, has not expired and has not been used before, returning the `invalid_grant` error otherwise (OpenID4VCI [1], Token Error Response).
3. Verify the `tx_code` parameter against the Credential Offer, returning `invalid_grant` if the Transaction Code value is wrong, and `invalid_request` if a Transaction Code is provided but not expected, or expected but not provided.
4. Where a Transaction Code is required, limit the number of failed Transaction Code attempts for a given `pre-authorized_code` and invalidate that code once the limit is exceeded (OpenID4VCI [1], section 13.6.1).

In the Pre-Authorised Code Flow, Issuers **SHOULD**:

1. Issue Access Tokens that are valid only for the credential(s) indicated in the corresponding Credential Offer.
2. Treat Transaction Codes as short-lived and single-use.

## 7.5 Credential Endpoint

Issuers **MUST**:

1. Support the `JWT` proof type in the Credential Endpoint.
2. Support the SD-JWT-VC credential format and validate the proof binding between the Wallet subject and credential.
3. Where a Key Attestation (KA) is required, accept the KA in the `key_attestation` header of the `jwt` proof, verify the KA (its signature under the `x5c` signing certificate, chaining to a trust anchor on the Trusted List for Wallet Providers) and verify the proof of possession under the key at index 0 of `attested_keys` (TS-03 [5], clauses 2.2.2.1 and 2.2.2.2; CS-04 [7], section 7.3).
4. Where `key_attestations_required` is published, verify the KA's `key_storage` and `user_authentication` against the required levels and decide acceptability per issuance policy. The KA claims are defined in CS-04 [7] / TS-03 [5], clause 2.3.2.
5. Re-check the revocation status of the WIA and KA during the credential's validity period as specified in CS-04 [7], section 7.2 (TS-03 [5], clause 2.4.3).

Wallets **MUST**:

1. Send a proof JWT that contains claims required by the Issuer to bind the credential to the Wallet’s subject key.
2. Validate the returned SD-JWT-VC, including:
    * signature
    * Issuer identifier
    * key binding and any status information, according to the SD-JWT-VC profile
3. Where the Issuer requires a Key Attestation, include the KA in the `key_attestation` header of the `jwt` proof, signed by the key at index 0 of `attested_keys` (TS-03 [5], clause 2.2.2.1; CS-04 [7]).
4. Where the Issuer requires key-attestation levels, present a KA whose `key_storage` and `user_authentication` meet or exceed the required levels; a higher level satisfies the requirement, and a lower level MUST NOT be used.

## 7.6 Deferred Credential Endpoint

Issuers **MAY** support a `deferred_credential_endpoint`. Support for deferred issuance is OPTIONAL for Issuers, as in OpenID4VCI [1].

Issuers that support deferred issuance **MUST**:

* Return a `transaction_id` (as defined in OpenID4VCI v1.0 §8.3) when issuance is delayed.
* Validate `transaction_id` and ensure proper lifetime and binding to the issuance session.
* Publish endpoint in metadata.

Issuers that support deferred issuance **SHOULD**:

* Provide clear retry guidance via the `interval` parameter.
* Return explicit errors when the `transaction_id` is expired or the credential cannot be issued.

Wallets **MUST**:

* Recognise deferred responses and store the `transaction_id`.
* Call the Deferred Credential Endpoint with the `transaction_id` until the credential is ready or the transaction ends.
* Distinguish *pending* vs *failed* issuance in UI.

Wallets **SHOULD**:

* Apply poll intervals/back‑off.
* Allow users to stop polling.


## 7.7 Server Metadata

Issuers **MUST** publish metadata that includes:

1. OAuth 2.0 and OpenID configuration, including Authorisation, Token and PAR endpoints.
2. Credential Issuer metadata that describes:
    * all supported credential types, as entries in `credential_configurations_supported`
    * for each entry, the `scope` value that the Wallet uses in authorisation requests
3. `grant_types_supported` in the Authorisation Server metadata, listing `authorization_code` and, where the Issuer supports the Pre-Authorised Code Flow (section 7.1), `urn:ietf:params:oauth:grant-type:pre-authorized_code`; when this parameter is published it replaces the default values defined for OAuth Authorisation Server Metadata, so every supported grant type MUST be listed. The `pre-authorized_grant_anonymous_access_supported` parameter MUST NOT be set to `true`, since client authentication with the WIA is required (section 7.4).

Wallets **MUST**:

1. Retrieve and process Issuer metadata, including `credential_configurations_supported` and the `scope` value of each entry.
2. Resolve the `credential_configuration_ids` values of a Credential Offer against that metadata, and use the resolved `scope` values when constructing authorisation requests.

Issuers **MAY**:

1. Publish a `key_attestations_required` object in Credential Issuer metadata stating the minimum acceptable `key_storage` and `user_authentication` levels (ISO 18045 AVA_VAN), per OpenID4VCI [1] Appendix D. The KA claims are defined in CS-04 [7] / TS-03 [5], clause 2.3.2.

## 7.8 Re-issuance

Support for re-issuance is OPTIONAL for Issuers (section 6.4). The Issuer requirements in this section apply where the Issuer supports re-issuance.

Issuers that support re-issuance **MUST**:

1. Issue sender-constrained refresh tokens (DPoP-bound), and support the OpenID4VCI features that enable re-issuance of attestations (ARF 2.9 [6], ISSU_63; OpenID4VCI [1], section 14.5).
2. Verify that a re-issued device-bound attestation is bound to the same WSCA/WSCD as the attestation it replaces, using the DPoP-bound refresh token and, where required, a fresh Key Attestation, reusing the KA mechanism defined in section 7.5 and CS-04 [7] (ARF 2.9 [6], ISSU_65).
3. Define the refresh token lifetime and rotation relative to the administrative validity of the credential, and return explicit errors when re-issuance is refused.

WUs **MUST**:

1. Request re-issuance some time before the existing attestation expires (ARF 2.9 [6], ISSU_50).
2. Give the User the option to manually initiate re-issuance for any attestation, attempt to start the process immediately when the User does so, and notify the User if the request did not succeed (ARF 2.9 [6], ISSU_58).
3. Compare the attribute values of the re-issued attestation with those of the existing attestation and notify the User of any differences (ARF 2.9 [6], ISSU_59).
4. Handle re-issuance refusals gracefully, for example by retrying after an appropriate delay and applying back-off, consistent with section 7.6 (ARF 2.9 [6], ISSU_60).
5. Delete the replaced attestation after successful re-issuance and no longer present it (ARF 2.9 [6], ISSU_62).

**Wallet Unit Attestation.** On the `refresh_token` grant, the WU re-presents the WIA as client authentication at the Token Endpoint, in the same way as on the original Token Request (section 7.4), together with the DPoP proof for the key to which the refresh token is bound. Re-issuance of the WIA and KA themselves takes place without User action (ARF 2.9 [6], ISSU_42). Where the WUA has rotated, the WU presents the current valid WIA and, at the Credential Endpoint, a Key Attestation for the current keys, which the Issuer verifies as for first issuance. CS-04 [7] is authoritative for WUA structure, validity, revocation and binding, and this specification references it rather than restating those rules (section 7.1, item 6).

## 7.9 Authorization Challenge Endpoint

Issuers **MUST**:

1. Ensure that the Wallet authenticates at the Authorization Challenge Endpoint (ACE) endpoint using the same method as used for client authentication at the Token Endpoint.
2. Verify the BWIA presented at the ACE endpoint as at the Token Endpoint, including that its `x5c` signing certificate chains to a trust anchor on the Trusted List for Wallet Providers (see section 7.4; TS-03 [5], clause 2.2.1.1; CS-04 [7]).

WUs **MUST**:

1. Use the `scope` parameter to indicate the credential type to be issued. Each `scope` value MUST map to a specific credential type that is known from Issuer metadata or from the Credential Offer.
2. Ensure that the `client_id` in the authorisation request matches the `sub` claim in the (B)WIA ((Business) Wallet Instance Attestation) JWT used for client authentication.
3. Include `dpop_jkt` (the JWK Thumbprint of the WIA `cnf` key) in the authorisation request to bind the issued authorisation code to the DPoP key (RFC 9449 [8], Section 10), so that the sender-constraint holds from ACE through to the Access Token. TS-03 [5] mandates the `cnf.jkt` check at the Token Request (section 7.4); binding the code at ACE is the OpenID4VCI / RFC 9449 mechanism and is to be confirmed for this profile.

# 8. Interface Definitions

This section defines the logical interfaces for conformance. Exact URL paths are deployment-specific and discovered through metadata.


## 8.1 WU Invocation Interface

**EUDI Wallet**
* **Direction**: Issuer to Wallet
* **Transport**: custom URL scheme and optional QR code
* **Requirement**:
	* Wallets and Issuers MUST support the `openid-credential-offer://` scheme as a minimal mechanism to invoke wallets in both same-device and cross-device scenarios.
    * Wallets and issuers SHOULD also support the `eu-eaa-offer://` scheme as a mechanism for to invoke wallets in both same-device and cross-device scenarios.<br/>
ETSI prescribes the use of the custom URL scheme `eu-eaa-offer://`.

**Example (illustrative)** 

```
openid-credential-offer://?credential_offer_uri=...
```

```
eu-eaa-offer://?credential_offer_uri=...
```

The concrete parameters and encoding follow HAIP and OpenID4VCI guidance on Credential Offers.


**EB Wallet**
* **Direction**: Issuer to Wallet
* **Method**: `GET`  - Browser-mediated
              `POST` - M2M 

**Example (illustrative)** 

_Browser-mediated_
```
HTTP/1.1 302 Found
Location: https://example.business_wallet.com/credential_offer?credential_offer_uri=...
```

_Interactive Authorisation / M2M_
```
POST /credential-offer-push HTTP/1.1
Host: wallet.example.eu
Content-Type: application/x-www-form-urlencoded

ebw_issuer_assertion=eyJ0eXAiOiJpc3N1ZXItYXV0aGVudGljYXRpb24rand0...&
credential_offer_uri=...
```

**Response** Accepted

```
HTTP/1.1 202 Accepted
Content-Type: application/json
```


**Response** If the EBW owner doesn't permit the requested processing mode

```
HTTP/1.1 403 Forbidden
Content-Type: application/json
{
  "error": "automatic_processing_not_supported",
  "error_description": "Automatic processing is not supported for this credential offer. Interactive processing is required."
}
```


## 8.2 Credential Offer Interface

* **Direction**: Issuer to WU

The **Credential Offer object** MUST contain at least:

* `credential_issuer`: base URL identifying the Issuer
* `credential_configuration_ids`: non-empty array of strings, each matching a key in `credential_configurations_supported` in the Credential Issuer metadata (section 7.7)
* `grants`: object that includes `authorization_code`, `urn:ietf:params:oauth:grant-type:pre-authorized_code`, or both

When the `grants` object contains the `authorization_code` grant type, that grant object MAY contain:

* `issuer_state`: an opaque string created by the Issuer that binds the subsequent authorisation request to the context of this offer.
* `authorization_server`: identifies the Authorisation Server to use with this grant type. It MUST be used when the `authorization_servers` parameter in the Credential Issuer metadata has multiple entries, and MUST NOT be used otherwise.

When the `grants` object contains the `urn:ietf:params:oauth:grant-type:pre-authorized_code` grant type, that grant object MUST contain:

* `pre-authorized_code`: short-lived, single-use code to be sent in the subsequent Token Request

and MUST also contain, unless the conditions in section 7.2 (Issuer MUST item 5) are met:

* `tx_code`: object indicating that a Transaction Code is required, as replay mitigation (sections 7.2 and 7.4, NOTES **CS01_03** and **CS01_04**), with the OPTIONAL parameters:
    * `input_mode`: `numeric` (default) or `text`
    * `length`: length of the Transaction Code
    * `description`: guidance for the Holder on how to obtain the Transaction Code (maximum 300 characters)

and MAY contain:

* `authorization_server`: as defined for the `authorization_code` grant object above.

> [!NOTE]
> Credential Offers do not carry `scope` values, in either grant type. The wallet resolves the `scope` required for the Authorisation Code Flow by looking up each `credential_configuration_ids` value in `credential_configurations_supported` in the Credential Issuer metadata (OpenID4VCI [1], sections 4.1.1 and 5.1.2).

The exact JSON structure MUST comply with OpenID4VCI Credential Offer definitions.

## 8.3 PAR Endpoint

* **Direction**: Wallet to Issuer (AS)
* **Method**: `POST`

**Request (logical fields)**

* `client_id`
* `scope`
* `code_challenge` using PKCE `S256`
* `code_challenge_method=S256`
* `redirect_uri`
* `response_type=code`
* `state`
* `nonce`
* `issuer_state`, when provided in the `authorization_code` grant object of a Credential Offer (section 8.2)

**Response**

* `request_uri`
* `expires_in`

All PAR requests MUST be client-authenticated according to Section 7.4.


## 8.4 Token Endpoint

* **Direction**: WU to Issuer (AS)
* **Method**: `POST`

**Request (logical fields — Authorisation Code grant)**

* `grant_type=authorization_code`
* `code`
* `redirect_uri`
* `code_verifier`
* client authentication using Wallet attestation JWT, for example, `client_assertion` and `client_assertion_type`

**Request (logical fields — Pre-Authorised Code grant)**

* `grant_type=urn:ietf:params:oauth:grant-type:pre-authorized_code`
* `pre-authorized_code`
* `tx_code`: the Transaction Code value entered by the Holder; present if and only if the Credential Offer contained a `tx_code` object (section 7.2)
* client authentication using Wallet attestation JWT, for example, `client_assertion` and `client_assertion_type`

**Response**

* `access_token` (sender-constrained)
* `token_type`
* `expires_in`
* optional `refresh_token`

**Refresh Token grant**

Where the Issuer supports re-issuance (section 6.4), the Token Endpoint also supports the `refresh_token` grant.

**Request (logical fields)**

* `grant_type=refresh_token`
* `refresh_token` issued during a previous token exchange
* DPoP proof for the key to which the refresh token is bound
* client authentication using the WIA, as for the `authorization_code` grant

**Response**

* `access_token` (sender-constrained)
* `token_type`
* `expires_in`
* `refresh_token` (rotated for the next re-issuance)

**Error Respond**

In line with the OpenID4VCI [1] Token Error Response, the AS returns:

* `invalid_grant` (for example, an expired, revoked or unknown refresh token), the WU MUST fall back to the full Authorisation Code Flow with PAR (section 6.1) or a new Credential Offer (section 6.2). The `pre-authorized_code` is invalid, expired or already used, or the Transaction Code value is wrong
* `invalid_request`: a Transaction Code was provided but not expected, or expected but not provided
* `invalid_client`: the Token Request lacks the client authentication required by this profile

## 8.5 Credential Endpoint

* **Direction**: WU to Issuer
* **Method**: `POST`
**Request (logical fields)**

* HTTP header: `Authorization: DPoP {access_token}`
* Body:
    * `credential_configuration_id` or `credential_identifier`, identifying the requested credential configuration.
    * `proofs` object containing a single `jwt` parameter, whose value is a non-empty array of JWT key proofs

The Credential Format (`dc+sd-jwt`) is determined by the corresponding entry in `credential_configurations_supported` in the Credential Issuer metadata

**Response**

* `credentials`: array of objects, each containing an SD-JWT-VC credential (Credential Format `dc+sd-jwt`, OpenID4VCI [1], Appendix A.3), or
* `transaction_id`, where issuance is deferred (section 8.6)

## 8.6 Deferred Credential Endpoint

This endpoint is OPTIONAL for Issuers (section 7.6). Issuers that support deferred issuance provide it as follows.

**Direction:** WU → Issuer \
**Method:** POST
**Request (logical fields)**

* HTTP header:
    * `Authorization: DPoP {access_token}`
    * `Content-Type: application/json`
* Body parameters:
* `transaction_id`

**Response**

A Deferred Credential Response MAY either provide the issued credentials or indicate that issuance is still pending.


If credential issuance is complete:

* The response MUST contain the **credentials** parameter
* HTTP status code MUST be **200 (OK)**.

If credential issuance is still pending

* The response MUST contain:
    * **transaction_id**: MUST match the request.
    * **interval:** recommended waiting time before retrying.
* HTTP status code MUST be **202 (Accepted)**.

**Error Response**
If the Deferred Credential Request is invalid, the Issuer returns an error response. 

* <code>invalid_transaction_id:</code> Indicates that the `transaction_id` was not issued by the Credential Issuer or has already been used.
* If the Credential Issuer can no longer issue the credential(s), it returns `credential_request_denied`. The WU stops retrying for the given `transaction_id`.

## 8.7 Metadata Endpoints

Issuers **MUST** publish:

* OpenID Provider and OAuth discovery document
* Credential Issuer metadata document

The latter MUST include:
* supported credential types
* for each type, the associated `scope` value

WU uses these documents for dynamic configuration.

## 8.8 Authorization Challenge Endpoint (ACE)

* **Direction**: Wallet to Issuer (AS)
* **Method**: `POST`

**Request (logical fields - Initial Authorisation Challenge Request)**

* `client_id`
* `scope` identifying the credential type
* `code_challenge` using PKCE `S256`
* `redirect_uri`
* `response_type=code`
* `state`
* `nonce`
* `issuer_state`, when provided in the `authorization_code` grant object of a Credential Offer (section 8.2)
* `interaction_types_supported`, comma-separated list of strings indicating the types of interactions that the wallet supports.
   	* MUST contain the following value for M2M (EBW)<br/>"urn:openid:dcp:ia:openid4vp_presentation"
   	* MUST contain the following values in in case of U2M (see 6.5):<br/>"urn:openid:dcp:ia:openid4vp_presentation", "urn:openid:dcp:ia:auth_via_web"

**Request (logical fields - Intermediate Authorisation Challenge Request)**
* `auth_session`
* `openid4vp_response` the answer on a previous response (error, `interaction_type_required`: "urn:openid:dcp:ia:openid4vp_presentation")

**Response**
* `code`

**Response - Require Presentation**
* `error` : "insufficient_authorization"
* `interaction_type_required`: "urn:openid:dcp:ia:openid4vp_presentation"
* `auth_session`: session_id for binding subsequent requests to this session
* `openid4vp_request`

**Response - Authorisation via Web**
* `error` : "insufficient_authorization"
* `interaction_type_required`: "urn:openid:dcp:ia:auth_via_web"
* `request_uri`: "urn:ietf:params:oauth:request_uri:<id>"
* `expires_in`

All ACE requests MUST be client-authenticated according to Section 7.4.


# 9. Conformance

An implementation **conforms to this specification as a Wallet Provider** if it:

1. Implements the WU requirements in Sections 6 and 7.
2. Supports the interfaces defined for WU behaviour in Section 8.
3. Uses SD-JWT-VC and OpenID4VCI as profiled by the OpenID4VC High Assurance Interoperability Profile Implementer’s Draft, Section 4.
4. Implements the WU re-issuance requirements in sections 6.4 and 7.8.

An implementation **conforms to this specification as an Issuer** if it:

1. Implements the Issuer requirements in Sections 6 and 7.
2. Publishes server metadata, including type to `scope` mappings.
3. Provides the PAR, Token, Credential and WU invocation interfaces described in Section 8.
4. Where it supports re-issuance, implements the Issuer re-issuance requirements in sections 6.4 and 7.8, including the Refresh Token grant at the Token Endpoint (section 8.4). Support for re-issuance is OPTIONAL for Issuers (section 6.4).

Profiles may define additional constraints for specific WE BUILD credential types, such as PID, QEAA, or business credentials. Such profiles MUST NOT relax the mandatory requirements in this document. The specific issuance will be taken into a separate CS.

# References

[1]	OpenID Foundation (2025) OpenID for Verifiable Credential Issuance 1.0. OpenID Foundation. Available at: [https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) (Accessed: 24 November 2025).

[2]	OpenID Foundation (2025) OpenID4VC High Assurance Interoperability Profile 1.0 - Implementers Draft 1. OpenID Foundation. Available at: [https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-ID1.html](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-ID1.html)  (Accessed: 24 November 2025)

[3] IETF (2025) SD‑JWT‑based Verifiable Credentials. IETF. Available at: https://www.ietf.org/archive/id/draft-ietf-oauth-sd-jwt-vc-09.html (Accessed: 24 November 2025).

[4]	WE BUILD (2025) Interoperability Test Bed - Reference Specification, 12 November, Available at: [https://github.com/webuild-consortium/wp4-interop-test-bed/blob/main/docs/reference-implementation-interoperability-test-bed.md](https://github.com/webuild-consortium/wp4-interop-test-bed/blob/main/docs/reference-implementation-interoperability-test-bed.md) (Accessed: 24 November 2025).

[5] European Commission (2026) Wallet Unit Attestation (TS3). eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications. Available at: [https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts3-wallet-unit-attestation.md](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts3-wallet-unit-attestation.md), version 1.5.2 (Accessed: 12 October 2026).

[6] European Commission (2026) The European Digital Identity Wallet Architecture and Reference Framework, version 2.9.0. Available at: [https://eudi.dev/2.9.0/architecture-and-reference-framework-main/](https://eudi.dev/2.9.0/architecture-and-reference-framework-main/) (Accessed: 5 June 2026).

[7] WE BUILD (2026) Conformance Specification CS-04: Individual Wallet Unit Attestation (WUA) Lifecycle. webuild-consortium/wp4-architecture.

[8] IETF (2023) RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP). Available at: [https://www.rfc-editor.org/rfc/rfc9449](https://www.rfc-editor.org/rfc/rfc9449) (Accessed: 5 June 2026).

[9] European Digital Identity Cooperation Group (2025) The European Digital Identity Wallet Architecture and Reference Framework, Discussion Paper for Topic B: Re-issuance and batch issuance of PIDs and Attestations, version 0.9, 17 February. Available at: [https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/blob/v2.9.0/docs/discussion-topics/b-re-issuance-and-batch-issuance-of-pids-and-attestations.md](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/blob/v2.9.0/docs/discussion-topics/b-re-issuance-and-batch-issuance-of-pids-and-attestations.md) (Accessed: 10 July 2026).

[10] IETF (2021) RFC 9126: OAuth 2.0 Pushed Authorization Requests. Available at: [https://www.rfc-editor.org/rfc/rfc9126](https://www.rfc-editor.org/rfc/rfc9126)

[11] ETSI (2026) ETSI TS 119 472-3 V1.1.1: Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 3: Profiles for issuance of EAA or PID. Available at: [https://www.etsi.org/deliver/etsi_ts/119400_119499/11947203/01.01.01_60/ts_11947203v010101p.pdf](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947203/01.01.01_60/ts_11947203v010101p.pdf) (Accessed: 13 October 2026).

[12] WE BUILD (2026) Conformance Specification CS-02: Credential Presentation. webuild-consortium/wp4-architecture.

[13] WE BUILD (2026) Conformance Specification CS-05: Business Wallet Unit Attestation (BWUA) Lifecycle.

[14] OpenID Foundation (2026) OpenID for Verifiable Credential Issuance 1.1 - Editor's draft. (Published 1 October 2026) OpenID Foundation. Available at: [(https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-1_1-wg-draft.html)](https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-1_1-wg-draft.html) (Accessed: 13 October 2026).


# Annex A: Business Wallet Interaction Matrix and Routing Logic

This annex outlines the integration matrix for Credential Offer delivery covering both Personal Wallets and server-based Business Wallets. Furthermore, it describes a dynamic fallback mechanism implemented by the Issuer to maximize interoperability without requiring prior profiling of the Business Wallet's capabilities.

## A.1 Interaction Matrix

The architecture supports five distinct interaction scenarios based on the source context (where the issuance is triggered) and the target context (how the wallet receives and processes the offer).

| Scenario | Initiation | Source Context | Target Context | Protocol / Transport Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Issuer | Issuer + Browser | Personal Wallet + Browser | **Deep Link / QR Code:** Browser redirect via custom URI scheme (`openid-credential-offer://`) triggering the local mobile wallet application. |
| **2** | Issuer | Issuer + Browser | Business Wallet + Browser | **Credential Offer Endpoint (HTTP GET):** Browser redirect (`HTTP 302`) to the Business Wallet’s Credential-Offer endpoint (resolved via the EDD) with the offer payload in the query parameters. |
| **3** | Issuer | Issuer + Browser | Business Wallet M2M | **Direct HTTP POST:** Back-channel server-to-server call from the Issuer to the Business Wallet's Credential-Offer endpoint (resolved via the EDD) for automated asynchronous processing. |
| **4** | Wallet | Issuer M2M | Business Wallet + Browser | **Wallet-Initiated Flow:** The Business Wallet triggers the issuance by calling the standardized **Authorization Challenge Endpoint** on the Issuer, initiating the flow from within the wallet's browser context. |
| **5** | Issuer | Issuer M2M | Business Wallet M2M | **Direct HTTP POST:** Pure Machine-to-Machine (M2M) automated delivery via a back-channel server-to-server call using the Business Wallet's Credential-Offer endpoint resolved via the EDD. |

---

## A.2 Credential Offer Endpoint Discovery

### A.2.1 Introduction

For issuer-initiated credential issuance, the Issuer needs to determine the appropriate endpoint of the target Business Wallet to which the Credential Offer must be delivered.

Two distinct delivery mechanisms are supported:

**Interactive delivery**: The Credential Offer is delivered via the front-channel, using HTTP GET and browser-mediated redirection.<br/>
**M2M delivery**: The Credential Offer is delivered via the back-channel, using HTTP POST for automated processing by the Business Wallet.
To support these two mechanisms, the EDD must distinguish between the corresponding endpoints.

### A.2.2 Endpoint definitions

The following endpoint entries are defined for Business Wallets in the EDD:

1. credential_offer_endpoint

   This endpoint identifies the URL to which the Issuer directs the Holder's browser when delivering an interactive Credential Offer.

   This entry is MANDATORY for every Business Wallet registered in the EDD.
   Delivery takes place via the front-channel, using HTTP GET and browser-mediated redirection.
   The endpoint is expected to provide the appropriate user-facing functionality for receiving and processing the Credential Offer.

2. credential_offer_push_endpoint

   This endpoint identifies the URL to which the Issuer sends a Credential Offer for automated processing by the Business Wallet.

   This entry is OPTIONAL.
   Delivery takes place via the back-channel, using HTTP POST.
   The endpoint is intended for direct machine-to-machine communication and does not require browser interaction.
   Its presence indicates that the Business Wallet supports receiving Credential Offers through this M2M mechanism.

### A.2.3 Architectural considerations

The two endpoints represent separate communication capabilities and are not interchangeable.<br/>
The mandatory credential_offer_endpoint ensures that every registered Business Wallet can receive interactive issuer-initiated Credential Offers.

The optional credential_offer_push_endpoint enables Business Wallet providers to expose a dedicated endpoint for M2M processing, without requiring their public-facing portal infrastructure to handle machine-to-machine API traffic.

This separation allows Business Wallet providers to maintain distinct infrastructure, security policies and network configurations for user-facing portal services and M2M API services, while preserving interoperability through the EDD.


# Annex B: Issuer Authentication for Credential Offer Push

## B.1 Introduction

When using the M2M issuer-initiated issuance flow, the Issuer delivers a Credential Offer to the Business Wallet by sending an HTTP POST request to the Business Wallet's `credential_offer_push_endpoint`.

The Business Wallet MUST be able to establish the identity of the Issuer before accepting a Credential Offer. This allows the Business Wallet to determine whether the Issuer is trusted and authorised to offer the credential type concerned.

For this purpose, WeBuild defines a JWT-based Issuer Authentication mechanism. The mechanism uses a digitally signed JSON Web Token (JWT), referred to as an **Issuer Authentication Assertion**, to authenticate the Issuer to the receiving Business Wallet.

The Issuer Authentication Assertion MUST be signed using the private key corresponding to the Issuer's Access Certificate. The Access Certificate is used to establish the Issuer's identity and its relationship with the WeBuild trust framework.

This mechanism is specific to the WeBuild Credential Offer Push interaction. It does not implement OAuth 2.0 Client Authentication and does not require an OAuth 2.0 Authorisation Server.

## B.2 Authentication mechanism

The Issuer MUST authenticate itself using a signed JWT Issuer Authentication Assertion.<br/>
The Issuer Authentication Assertion MUST be generated specifically for the HTTP POST request delivering the Credential Offer.

The Issuer Authentication Assertion MUST be included in the HTTP POST request using the following parameter:

| Parameter | Requirement | Description |
|---|---|---|
| `ebw_issuer_assertion` | REQUIRED | Contains the signed JWT Issuer Authentication Assertion. |

The Issuer Authentication Assertion MUST be signed using the private key corresponding to the public key contained in the Issuer's Access Certificate.<br/>
The Access Certificate MUST have been issued by a QTSP listed as a Wallet Relying Parties Access Certificate Provider on the List of Trusted Entities (LoTE).

The Business Wallet MUST validate the certificate chain and establish that the issuing QTSP is authorised to issue such Access Certificates.<br/>
The Business Wallet MUST establish the identity of the Issuer from the validated Access Certificate.

## B.3 JWT Header

The JWT header MUST contain the following parameters:

| Parameter | Requirement | Description |
|---|---|---|
| `typ` | REQUIRED | MUST contain the value `ebw-issuer-authentication+jwt`. |
| `alg` | REQUIRED | Identifies the asymmetric signing algorithm. |
| `kid` | REQUIRED | Identifies the signing key contained in the Access Certificate. |
| `x5c` | REQUIRED | Contains the Issuer's Access Certificate and, where necessary, the certificate chain. |

The `typ` header parameter MUST contain the value `ebw-issuer-authentication+jwt` to explicitly identify the JWT as an Issuer Authentication Assertion used for the WeBuild Credential Offer Push interaction.

The `alg` parameter MUST identify an asymmetric signing algorithm permitted by the applicable WeBuild cryptographic security profile.

The use of `none` and symmetric signing algorithms MUST NOT be accepted.

The `kid` parameter MUST identify the public key contained in the Issuer's Access Certificate.

The `x5c` parameter MUST contain the Issuer's Access Certificate. Additional certificates MAY be included to enable the Business Wallet to validate the certificate chain.

The Business Wallet MUST NOT blindly trust certificates included in the `x5c` header. The certificates MUST be validated against the applicable WeBuild trust framework.

## B.4 JWT Claims

The JWT payload MUST contain the following claims:

| Claim | Requirement | Description |
|---|---|---|
| `iss` | REQUIRED | Identifies the Issuer using the identifier contained in the Access Certificate. |
| `sub` | REQUIRED | Identifies the Issuer. MUST contain the same identifier as `iss`. |
| `aud` | REQUIRED | Identifies the intended receiving Business Wallet. |
| `iat` | REQUIRED | Identifies the time at which the JWT was issued. |
| `exp` | REQUIRED | Identifies the expiration time of the JWT. |
| `jti` | REQUIRED | Contains a unique identifier for the JWT, used for replay protection. |

### B.4.1 Issuer identification

The `iss` and `sub` claims MUST contain the Issuer identifier associated with the Issuer's Access Certificate.<br/>
The Business Wallet MUST verify that both claims correspond to the identity established through validation of the Access Certificate.<br/>The `iss` and `sub` claims MUST contain identical values.

### B.4.2 Audience restriction

The `aud` claim MUST contain the unique identifier (`ebwoid_id`) of the intended receiving Business Wallet, as registered in the European Digital Directory (EDD).<br/>
The `aud` claim MUST contain only the identifier of the intended receiving Business Wallet.<br/>
The Business Wallet MUST reject an Issuer Authentication Assertion if the `aud` claim does not contain its own `ebwoid_id` as its sole audience value.<br/>
Audience values MUST be compared using an exact string comparison.

### B.4.3 Validity period

The `iat` claim MUST identify the time at which the Issuer Authentication Assertion was generated.<br/>
The `exp` claim MUST define a short validity period.<br/>
The maximum permitted validity period MUST be specified by the applicable WeBuild security profile.<br/>
The Business Wallet MUST reject an Issuer Authentication Assertion that is expired or has an invalid validity period.<br/>
The Business Wallet MUST take into account an explicitly defined clock tolerance when validating the `iat` and `exp` claims.

### B.4.4 Unique identifier and replay protection

The `jti` claim MUST contain a unique identifier for each Issuer Authentication Assertion.<br/>
The Business Wallet MUST ensure that a previously processed `jti` cannot be reused.<br/>
The Business Wallet MUST record the `jti` before processing the Credential Offer.<br/>
The recording and validation of `jti` values MUST be implemented in a manner that prevents concurrent reuse of the same assertion.<br/>
The Business Wallet MUST retain the recorded `jti` for at least the period during which the corresponding assertion could still be accepted, taking the permitted clock tolerance into account.<br/>
A new Issuer Authentication Assertion MUST be generated for each new HTTP POST request.

## B.5 HTTP POST request

The Issuer sends the Credential Offer URI and the Issuer Authentication Assertion in a single HTTP POST request.<br/>
The request MUST be structured as follows:

```
POST /credential-offer-push HTTP/1.1
Host: wallet.example.eu
Content-Type: application/x-www-form-urlencoded

ebw_issuer_assertion=eyJ0eXAiOiJpc3N1ZXItYXV0aGVudGljYXRpb24rand0...&
credential_offer_uri=https%3A%2F%2Fissuer.example.eu%2Foffers%2F12345
```

The `ebw_issuer_assertion` parameter contains the complete signed JWT in compact serialization format.<br/>
The `credential_offer_uri` parameter contains the URI identifying the Credential Offer, as defined in Section 6.6.

The HTTP request MUST use the `application/x-www-form-urlencoded` content type.<br/>
Each required request parameter MUST occur exactly once.<br/>
The Business Wallet MUST authenticate and authorise the Issuer before retrieving or processing the Credential Offer identified by `credential_offer_uri`.

## B.6 Example Issuer Authentication Assertion

The following example illustrates an Issuer Authentication Assertion created by an Issuer.

### JWT Header

```json
{
  "typ": "ebw-issuer-authentication+jwt",
  "alg": "ES256",
  "kid": "issuer-signing-key-01",
  "x5c": [
    "<base64-encoded-Issuer-Access-Certificate>"
  ]
}
```

### JWT Payload

```json
{
  "iss": "<Issuer identifier from Access Certificate>",
  "sub": "<Issuer identifier from Access Certificate>",
  "aud": "SEBOLREG.123456789",
  "iat": 1796900000,
  "exp": 1796900060,
  "jti": "7f8a9b10-1234-5678-9012-abcdef123456"
}
```

The example uses ES256 for illustrative purposes only. The permitted signing algorithms are defined by the applicable WeBuild cryptographic security profile.

## B.7 Issuer Authentication and Validation

Upon receiving an HTTP POST request, the Business Wallet MUST perform the following checks before retrieving or processing the Credential Offer:

1. Verify that all required request parameters are present and occur exactly once.
2. Extract the Issuer Authentication Assertion from the `ebw_issuer_assertion` parameter.
3. Validate the JWT structure and verify that the `typ` header parameter contains `ebw-issuer-authentication+jwt`.
4. Verify that the `alg` header parameter specifies an algorithm permitted by the applicable WeBuild cryptographic security profile.
5. Extract the Issuer's Access Certificate from the JWT `x5c` header.
6. Validate the certificate chain against the applicable WeBuild trust framework.
7. Verify that the issuing QTSP is listed as a Wallet Relying Parties Access Certificate Provider on the LoTE.
8. Verify the validity and status of the Access Certificate, including applicable revocation checks.
9. Verify that the Access Certificate is valid for the intended purpose and contains the required key usage.
10. Verify the JWT signature using the public key contained in the Access Certificate.
11. Verify that the `kid` header parameter identifies the public key contained in the Access Certificate.
12. Verify that the `iss` and `sub` claims correspond to the Issuer identifier established through the Access Certificate.
13. Verify that the `aud` claim contains the `ebwoid_id` of the receiving Business Wallet as its sole audience value.
14. Verify the validity period using the `iat` and `exp` claims.
15. Verify that the `jti` value has not previously been used and record it to prevent replay.
16. Establish that the authenticated Issuer is recognised and trusted within the applicable WeBuild trust framework.
17. Verify that the Issuer is authorised to offer the credential type concerned.

Only after successful completion of these checks MAY the Business Wallet retrieve the Credential Offer identified by `credential_offer_uri`.

If any authentication or authorisation check fails, the Business Wallet MUST reject the request and MUST NOT process the Credential Offer.
