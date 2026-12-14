# Onboarding – Generic Process and Reference Guidance

**Purpose:** Reusable WP4 instructions for all partners and scenarios. Maintained centrally by WP4. Do not copy this document into individual partner trackers.

**Scope:** Stages 1–8 provide generic onboarding and provisioning instructions; Stage 9 is documented only as a hand-off to the use-case tracker, where interoperability test execution and results are recorded.

**Status rule:** All scenario-specific applicability, exact test-case IDs, owners, evidence, results and sign-off belong in the use case's copy of [webuild-scenario-tracking-template.md](webuild-scenario-tracking-template.md), in the use case's own repository. Generic examples below are not mandatory test-case selections.

## Table of Contents

- [Identification and Wallet Setup](#identification-and-wallet-setup)
  - [Stage 1 – Role identification](#stage-1--role-identification)
  - [Stage 2 – Wallet initialization and deployment](#stage-2--wallet-initialization-and-deployment)
- [ITB Onboarding and Basic Conformance](#itb-onboarding-and-basic-conformance)
  - [Stage 3 – ITB onboarding](#stage-3--itb-onboarding)
  - [Stage 4. ITB Basic Conformance (CS-Basic)](#stage-4-itb-basic-conformance-cs-basic)
- [Trust and Role-Specific Conformance](#trust-and-role-specific-conformance)
  - [Stage 5 – WEBUILD Trust List Registration](#stage-5--webuild-trust-list-registration)
    - [General procedure](#general-procedure)
    - [Reference: Access / Registration Certificate registries](#reference-access--registration-certificate-registries)
    - [5.1 Relying Party (Verifier)](#51-relying-party-verifier)
    - [5.2 Issuer](#52-issuer)
    - [5.2.5 Sectoral & bilateral EAAs for EUDI Wallets (e.g., SCA, PCF Auditors, DPC)](#525-sectoral--bilateral-eaas-for-eudi-wallets-eg-sca-pcf-auditors-dpc)
    - [5.2.6 Issuer of other EUDI credentials (e.g., Employee, A1)](#526-issuer-of-other-eudi-credentials-eg-employee-a1)
    - [5.2.7 Issuer of EBW credentials](#527-issuer-of-ebw-credentials)
    - [5.3 Intermediary / Transit](#53-intermediary--transit)
    - [5.4 Wallet Provider](#54-wallet-provider)
    - [Holder role exception](#holder-role-exception)
    - [Stage 5 checklist](#stage-5-checklist)
  - [Stage 6 – Trust conformance (CS-Trust)](#stage-6--trust-conformance-cs-trust)
  - [Stage 7 – Sectorial-specific conformance (use-case-dependent)](#stage-7--sectorial-specific-conformance-use-case-dependent)
- [Prerequisites Provisioning and MVP Execution](#prerequisites-provisioning-and-mvp-execution)
  - [Stage 8 – Generic prerequisite provisioning guidance](#stage-8--generic-prerequisite-provisioning-guidance)
  - [8.1 Credential selection and dependencies](#81-credential-selection-and-dependencies)
    - [Credential dependency chain](#credential-dependency-chain)
    - [Role-specific provisioning guidance](#role-specific-provisioning-guidance)
    - [8.2.1 Personal Identification Data (PID)](#821-personal-identification-data-pid)
    - [8.2.2 QEAA to EUDI Wallet](#822-qeaa-to-eudi-wallet)
    - [8.2.3 EAA to EUDI Wallet](#823-eaa-to-eudi-wallet)
    - [8.2.4 European Business Wallet Owner Identification Data (EBWOID)](#824-european-business-wallet-owner-identification-data-ebwoid)
    - [8.2.5 European Union Company Credential (EUCC)](#825-european-union-company-credential-eucc)
    - [8.2.6 QEAA for business wallet](#826-qeaa-for-business-wallet)
    - [8.2.7 EAA for business wallet](#827-eaa-for-business-wallet)
    - [8.2.8 Company Self-Attested Attestations (Self-EAA)](#828-company-self-attested-attestations-self-eaa)
  - [Stage 9 – MVP interoperability execution](#stage-9--mvp-interoperability-execution)

## Identification and Wallet Setup

### Stage 1 – Role identification

1. Identify the use case, scenario, partner and business role (e.g., supplier, buyer, bank).
2. Confirm each technical role: 
   - Holder (natural and/or legal person)
   - Verifier/Relying Party
   - Issuer
   - Intermediary 
   A partner may have multiple technical roles.
3. Identify the required EUDI Wallet and/or Enterprise Business Wallet (EBW) implementations for each role.
4. Record the approved role assignment and wallet inventory in the scenario-specific partner tracker.

**Exit criterion:** Roles and wallet requirements have been confirmed by the use-case level.

### Stage 2 – Wallet initialization and deployment

**Goal:** A conformant wallet instance matching your role is installed and reachable.

**Actions**

1. Choose your wallet from the [WEBUILD WP4 Wallets Directory]([https://webuild-consortium.github.io/wp4-wallets-group/](https://wallets.webuildconsortium.eu/)), or deploy your own WEBUILD-conformant business wallet.

| Wallet type                          | Needed when                                          | Directory filter                              | 
|:-------------------------------------|:-----------------------------------------------------|:----------------------------------------------|
| **EUDI Wallet** (natural person)     | The use case has a Holder played by a natural person | `Wallets that can be used by natural persons` |
| **EBW** (Enterprise Business Wallet) | A legal entity acts as Holder, Verifier/RP or Issuer | `Wallets that can be used by legal persons`   |

3. Install the **EUDI Wallet first**. Activating an EBW needs an **EBWOID**, and issuing the EBWOID requires a natural person with an EUDI Wallet to authorize it (see Stage 8, EBWOID guidance).
3. If you use several distinct EUDI Wallet implementations, track each one separately.

**Exit criteria:** Wallet(s) installed; EBW endpoint reachable (if applicable).
**Record in tracker:** Provider, app name, version, role, endpoint URL.

---

## ITB Onboarding and Basic Conformance

### Stage 3 – ITB onboarding

**Goal:** You can log in to the Interoperability Test Bed and coordinate testing.

*Prerequisite: Wallet access sufficient to begin ITB testing (Stage 2).*

**Actions**

1. Request ITB credentials: email **Nico** or **Ester** (*contact details to be added*) or ask on Slack. Portal: [ITB Login Portal](https://dev-i4mlab.aegean.gr/itb/app#/login)
2. Join Slack channel [#wp4-testing](https://we-build-consortium.slack.com/archives/C09K65GLKT2).
1. Request ITB access as described in the [ITB user guide, section 2.1](https://github.com/webuild-consortium/wp4-interop-test-bed/blob/main/docs/user-guide-interoperability-test-bed.md#21-obtaining-the-access): post in the [#itb-support](https://we-build-consortium.slack.com/archives/C09K65GLKT2) Slack channel with your organisation, intended roles and targeted protocol versions.
2. Log in to the [ITB portal](https://dev-i4mlab.aegean.gr/itb/app#/login) once you have received your credentials.

**Exit criteria:** You can log in to the ITB; you are in #itb-support.
**Record in tracker:** ITB username, date of access.

---

### Stage 4. ITB Basic Conformance (CS-Basic)

**Goal:** Your wallet can receive and present credentials (no trust check).

*Prerequisite: Stage 3.*

**How to run any CTS block**

1. Log in to the ITB.
2. Open **My Conformance Statements** → **Base Protocols**.
3. Execute the tests of each block one by one, according to your use-case definition.

| Block                  | Purpose                                               | Test cases                                                                                                                                        | Notes                                                                                                   |
|:-----------------------|:------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------|
| **CS-01 Issuance**     | The wallet can receive credentials/attestations       | At least one, defined by the use case. Illustrative example: `VCI-006` in `PA3.Scenario1` (pre-authorized code, SD-JWT, X.509, without BWUA)                   | **Key Attestation (KA) is required.**                                                                   |
| **CS-02 Presentation** | The wallet can present requested claims to a Verifier | At least one, defined by the use case. Illustrative example: `VP-001` in `PA3.Scenario1` (DCQL request for `urn:eu.europa.ec.eudi:pid:1`, claim `family_name`) | Flow: retrieve the `openid4vp` request → present the credential → check and log the transaction status. |

> **Naming:** In the tracker, CS-01 and CS-02 are grouped as **CS-Basic**. Run them once per wallet type (EBW and each EUDI Wallet).

**Exit criteria:** All specified CS-01 and CS-02 test cases passed for every wallet you operate.
**Record in tracker:** Test case ID, execution date, result link or screenshot.

---

**Scenario-specific rule:** The use-case lead selects the applicable CS-01/CS-02 cases; the partner tracker records test IDs, runs, evidence and results. Do not treat the examples above as universally mandatory.

## Trust and Role-Specific Conformance

### Stage 5 – WE BUILD Trust List Registration

To establish ecosystem-wide trust and interoperability within WE BUILD, participating organisations must complete the applicable registration and certification procedures according to their roles, credential types and intended wallet interactions.

The WE BUILD trust framework distinguishes between three complementary mechanisms:

| Trust mechanism           | Purpose                                                                                                                | European regulatory counterpart                                     |
|:--------------------------|:-----------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------|
| Trusted Lists             | Establish trust in credential issuers, wallet providers and other trusted ecosystem participants.                      | European Trusted Lists and Lists of Trusted Entities, as applicable |
| Access Certificates       | Enable participant authentication during wallet interactions.                                                          | National registration and access certificate infrastructure         |
| Registration Certificates | Provide information about registered intended uses, participant roles and represented organisations, where applicable. | National relying party registration infrastructure                  |

**Note:** Depending on the business scenario, an organisation may perform multiple roles and therefore be subject to multiple registration requirements.

**General onboarding guidance:**

- WP4 – [Trusted Lists Onboarding](https://github.com/webuild-consortium/wp4-trust-group/blob/main/task1-use-cases/subtask1-1-onboarding/trusted-lists-onboarding.md)
- WP4 – [Relying Party Registry Onboarding](https://github.com/webuild-consortium/wp4-trust-group/blob/main/task1-use-cases/subtask1-1-onboarding/relying-party-registry-onboarding.md)
- Raidiam – [WE BUILD Ecosystem Documentation](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs)

#### General Procedure

| Procedure                                 | Reference                                                                                                                                                     |
|:------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Trusted List registration                 | [Trusted Lists Onboarding](https://github.com/webuild-consortium/wp4-trust-group/blob/main/task1-use-cases/subtask1-1-onboarding/trusted-lists-onboarding.md) |
| Participant onboarding                    | [Register as Participant](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/register-as-participant/)                               |
| Access Certificate                        | [Request Access Certificate](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/request-wrpac/)                                      |
| Intended use and Registration Certificate | [Manage Intended Uses and Certificates](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/manage-intended-uses-and-certificates/)   |
| Registration verification                 | [Wallet Relying Party Registry](https://data.sandbox.eudi.raidiam.io/wrp)                                                                                     |

Additional guidance: [WP4 – Relying Party Registry Onboarding](https://github.com/webuild-consortium/wp4-trust-group/blob/main/task1-use-cases/subtask1-1-onboarding/relying-party-registry-onboarding.md).

### 5.1 Issuance

Issuer registration depends on the **credential category** and the **target wallet ecosystem**.

#### 5.1.1 PID, PuB-EAA and QEAA Providers (Independent of EUDI Wallet or EBW)

Registration in the corresponding Trusted List is required independently of the target wallet ecosystem, where applicable.

| Credential category | Trusted List                 |
|:--------------------|:-----------------------------|
| PuB-EAA             | WEBUILD – Pub-EAA Providers  |
| QEAA                | WEBUILD – QEAA Providers     |
| PID                 | WEBUILD – PID Providers      |

**Procedure:** Trusted List registration – [IDunion Trusted Lists Console](https://console.dev.idunion.info/trusted-lists/OsVKoh6j).

#### 5.1.2 Issuance to EUDI Wallets – Sectoral and Bilateral EAA Providers

If your use case involves EAAs in the EUDI Wallet and requires additional registration to establish trust or issuer authorization, follow the applicable Trusted List registration procedure.

| Trusted List                     | Purpose                               |
|:---------------------------------|:--------------------------------------|
| Chamber of Auditors EAA Provider | Trusted PCF Auditors                  |
| UseCase Bank SCA                 | Bank-issued SCA Attestations          |
| UseCase DPC                      | Digital Payment Credentials           |
| Other                            | Respective use-case-specific registry |

**Procedure:** Trusted List registration – [IDunion Trusted Lists Console](https://console.dev.idunion.info/trusted-lists/OsVKoh6j).

#### 5.1.3 Issuance to EUDI Wallets – All Attestation Types

In addition to applicable Trusted List registration, the following requirements apply:

| Credential category | Access Certificate | Registration Certificate |
|:---|:---|:---|
| PID, PuB-EAA, QEAA | Required | Per intended use |
| Sectoral EAAs (SCA, PCF Auditor, DPC, etc.) | Required | Per intended use |
| Other EAAs (Employee, A1, PWN, etc.) | Required | Per intended use |

**Procedure:**

| Steps    | Description                                | Refernce                                                                                                                                                                                                                                                                   |
|:---------|:-------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| :------  | :--------------                            | :-----------                                                                                                                                                                                                                                                               |
| Step 1   | **Register as a Participant**              | [Register as Participant](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/register-as-participant/).                                                                                                                                           |
| Step 2   | **Obtain the Access Certificate**          | [Request Access Certificate](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/request-wrpac/).                                                                                                                                                  |
| Step 3   | **Obtain the Registration Certificate(s)** | Repeat for each intended use: Register the intended use and obtain the corresponding Registration Certificate: [Manage Intended Uses and Certificates](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/manage-intended-uses-and-certificates/).|
| Step 4   | **Verify the Registration**                | Verify the registration: [Wallet Relying Party Registry](https://data.sandbox.eudi.raidiam.io/wrp).                                                                                                                                                                        |

If a required Trusted List or List of Trusted Entities (LoTE) is unavailable, contact **info@idunion.eu**, providing the use-case reference, credential types, expected participants and applicable restrictions.

#### 5.1.4 Issuance to EUDI Wallets as an Intermediary / Transit

An intermediary performs issuance activities on behalf of one or more registered target organisations.

| Steps   | Description                                 | Refernce                                                                                                                                                                                                            |
|:--------|:--------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| :------ | :--------------                             | :-----------                                                                                                                                                                                                        |
| Step 1  | **Register as a Participant**               | [Register as Participant](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/register-as-participant/).                                                                                    |
| Step 2  | **Obtain the Access Certificate**           | [Request Access Certificate](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/request-wrpac/).                                                                                           |
| Step 3  | **Register Target Organisation**            | Repeat for each target organisation represented: [Register as Participant](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/register-as-participant/).                                   |
| Step 4  | **Obtain the  Registration Certificate(s)** | Repeat for each intended use and traget organisation : [Manage Intended Uses and Certificates](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/manage-intended-uses-and-certificates/). |
| Step 5  | **Verify the Registration**                 | Verify the registration: [Wallet Relying Party Registry](https://data.sandbox.eudi.raidiam.io/wrp).                                                                                                                 |

**Applicable trust anchor:** WEBUILD – WP4 – Group 5 – Trust Registry Infrastructure Access Certificate Authority.

#### 5.1.5 Issuance of EAAs to European Business Wallets (EBW)

No additional registration is required by default unless specified by the use case.

**Note:** The general requirement for Access and Registration Certificates in EBW-to-EBW interactions remains subject to WP4 alignment.

### 5.2 Holder

Pure **Holders** using EUDI Wallets or European Business Wallets do not require dedicated registry entries.

Trust is established through credential verification, issuer trust, cryptographic integrity, validity and holder binding, where applicable.

### 5.3 Relying Party (Verifier)

#### 5.3.1 Verification from EUDI Wallets (No Intermediary Role)

Applies to all relevant credentials presented through EUDI Wallets, including PID, SCA, DPC, PCF Auditor, Employee, A1, PWN, etc.

| Steps    | Description                                 | Refernce                                                                                                                                                                                                                                                                   |
|:---------|:--------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| :------  | :--------------                             | :-----------                                                                                                                                                                                                                                                               |
| Step 1   | **Register as a Participant**               | [Register as Participant](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/register-as-participant/).                                                                                                                                           |
| Step 2   | **Obtain the Access Certificate**           | [Request Access Certificate](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/request-wrpac/).                                                                                                                                                  |
| Step 3   | **Obtain the  Registration Certificate(s)** | Repeat for each intended use: Register the intended use and obtain the corresponding Registration Certificate: [Manage Intended Uses and Certificates](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/manage-intended-uses-and-certificates/).|
| Step 4   | **Verify the Registration**                 | Verify the registration: [Wallet Relying Party Registry](https://data.sandbox.eudi.raidiam.io/wrp).                                                                                                                                                                        |

#### 5.3.2 Verification from EUDI Wallets as an Intermediary

An intermediary performs verification activities on behalf of one or more registered target organisations.

| Steps   | Description                                 | Refernce                                                                                                                                                                                                            |
|:--------|:--------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| :------ | :--------------                             | :-----------                                                                                                                                                                                                        |
| Step 1  | **Register as a Participant**               | [Register as Participant](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/register-as-participant/).                                                                                    |
| Step 2  | **Obtain the Access Certificate**           | [Request Access Certificate](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/request-wrpac/).                                                                                           |
| Step 3  | **Register Target Organisation**            | Repeat for each target organisation represented: [Register as Participant](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/register-as-participant/).                                   |
| Step 4  | **Obtain the  Registration Certificate(s)** | Repeat for each intended use and traget organisation : [Manage Intended Uses and Certificates](https://www.raidiam.com/developers/docs/raidiam-webuild-eudi-ecosystem-docs/manage-intended-uses-and-certificates/). |
| Step 5  | **Verify the Registration**                 | Verify the registration: [Wallet Relying Party Registry](https://data.sandbox.eudi.raidiam.io/wrp).                                                                                                                 |

**Applicable trust anchor:** WEBUILD – WP4 – Group 5 – Trust Registry Infrastructure Access Certificate Authority.

#### 5.3.3 Verification from European Business Wallets

No additional registration is required by default unless specified by the use case.

**Note:** General Access and Registration Certificate requirements for EBW-to-EBW interactions remain subject to WP4 alignment.

### 5.4 Wallet Provider

| Registry                   | Procedure                                                                                                                                  |
|:---------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------|
| WEBUILD – Wallet Providers | [Wallet Provider Onboarding](https://github.com/webuild-consortium/wp4-wallets-group/blob/main/guidance/trusted-list-onboarding/README.md) |

Applies to providers of EUDI Wallet and European Business Wallet solutions.

---

### Stage 6 – Trust conformance (CS-Trust)

**Goal:** Demonstrate the applicable trust-framework integration using the ITB. The generic reference covers wallet trust and, where relevant, Wallet Unit Attestation ([CS-01, CS-02, CS-04](https://github.com/webuild-consortium/wp4-architecture/blob/main/conformance-specs/README.md)). Baseline trust validation is being specified in CS-018 (pre-flight).

**Applicability:** Defined by the use-case lead for each technical role and wallet implementation. The business-wallet validation specification is marked **to be confirmed** in the source guidance.

**Procedure:** Select the approved CS-Trust cases in the ITB, execute them, and record test case IDs, execution date, results and evidence in the partner tracker.

**Exit criterion:** Every applicable CS-Trust case has passed, or an approved exception is recorded.

### Stage 7 – Sectorial-specific conformance (use-case-dependent)

*Prerequisites: Stage 3 passed; Stage 5 trust registration and Stage 6 trust conformance completed where required.*

| Block            | What it validates                                                                                                   | Applies to   | Status of definition |
|:-----------------|:--------------------------------------------------------------------------------------------------------------------|:-------------|:---|
| **CS-Issuer**    | The entity can successfully trigger EAA issuance                                                                    | EBW and EUDI | Defined |
| **CS-Signature** | The wallet can present a PID, obtain a QES via a QTSP and sign the document hash                                    | EUDI         | Defined |
| **CS-QERDS**     | The wallet can communicate over the QERDS channel | EUDI/EBW     | Defined |

ITB blocks and the WBCS they test: CS-Issuer → CS-01, CS-Signature → CS-03, CS-QERDS → CS-15 / CS-16. See the [WBCS list](https://github.com/webuild-consortium/wp4-architecture/blob/main/conformance-specs/README.md). *Extensions for further processes: to be added.*

**Exit criteria:** All blocks required by the use-case definition passed.
**Record in tracker:** Test case ID, execution date, result link.

---

## Prerequisites Provisioning and MVP Execution

### Stage 8 – Generic prerequisite provisioning guidance

**Principle:** The use-case defines which credentials, schemas, proof requests, issuers and test data are required for each Holder, Verifier and Issuer. The approved scenario tracker is the source of those requirements. The following is a reference catalog and procedural guide, not a universal checklist.

### 8.1 Credential selection and dependencies

**Reference ID note:** The source credential catalog uses legacy IDs 8.1–8.8; the detailed instructions below are grouped as subsections 8.2.1–8.2.8. These are reference identifiers only, not partner-tracker task IDs.

#### Credential dependency chain

Obtain credentials in this order. Skip what your use case does not need.

| ID  | Credential                                               | Held in     | Requires first               | Test issuer                                           |
|:---:|:---------------------------------------------------------|:------------|:-----------------------------|:------------------------------------------------------|
| 8.1 | **PID** (Person Identification Data)                     | EUDI Wallet | EUDI Wallet installed        | PID test issuers (see 8.1)                            |
| 8.2 | **QEAA** (e.g., qualified attestation)                   | EUDI Wallet | EUDI Wallet installed        | issued to eudi wallet by QTSP Provider (see 8.2)      |
| 8.3 | **EAA** (ex. Employee,A1,.....)                          | EUDI Wallet | EUDI Wallet installed        | issued to eudi wallet by other entities see 8.3)      |
| 8.4 | **EBWOID** (European Business Wallet Owner Identification Data) | EBW | PID + EBW installed | EBWOID Issuers see 8.4)                               |
| 8.5 | **EUCC** (EU Company Credential)                         | EBW         | EBWOID                       | EUCC issuers (see 8.5                                  |
| 8.6 | **QEAA** (ex. VAT,TAX,...)                               | EBW         |                              | issued by QTSP (contact QTSP Provider) (8.6)          |
| 8.7 | **EAA** (ex. IBAN,SCA,.....)                             | EBW         | EBW OID + process to obtain  | issued to your company wallet by other entities (8.7) |
| 8.8 | **Self-EAA** (ex. CompanyInfo, ContactPerson, VAT, etc.) | EBW         | EBW + imported schemas       | Self-issued via your company wallet (8.8)             |

Rulebook catalog: [webuild-attestation-rulebooks-catalog](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks)

#### Role-specific provisioning guidance

* **As holder:** Obtain the credential (section "How to obtain").
* **As verifier/RP:** Import the schema into your EBW and prepare the DCQL query (section "Prepare proof request") with the respective VCT 
* **As issuer:** Import the schema into your EBW and use the test data provided in the respective schemas folder
---

#### 8.2.1 Personal Identification Data (PID)

**Rulebook:** [rb-pid](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-pid)

##### How to obtain

1. **Prepare attributes:** see the mandatory attributes in the [PID Rulebook, section 3.2](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/blob/main/rulebooks/rb-pid/README.md#32-mandatory-attributes) (e.g. `family_name`, `given_name`, `birth_date`).
2. **Choose a PID issuer:**
   a. choose a **predefined** test PID Issuer ( if your use case defined one)
   b. choose a **generic** PID Test Issuers or a **country** PID issuer (according to your use case) from the [List of PID issuers](https://github.com/webuild-consortium/wp4-pid-ebwoid-group/blob/main/List%20of%20issuers.md#pid-issuers), maintained by the PID/EBWOID group. It includes country issuers and generic test issuers supporting multiple countries. Note that some test issuers are not registered in the WE BUILD trusted lists.

There are several ways to obtain the PID Attestation, depending on the issuer and supported issuance flow. **Please refer to the respective issuer's instructions for the applicable process.**
**Option 1 – Via the Issuer Service**
1. **Fill in** the required data fields.
2. **Accept in wallet:** scan the QR code with your mobile EUDI Wallet and accept.
**Option 2 – Directly via the  Wallet**
Initiate the credential issuance process directly from the Wallet, following the supported issuer flow.
**Option 3 – Via a Federated Account**
Use a supported federated account to authenticate and initiate the credential issuance process, according to the issuer's requirements.


##### Prepare proof request (RP)
* Import `PID.schema.json` into your EBW (or ask your wallet provider to enable it).
* Build the request yourself, or use `PID.dcql.standard.json`. Baseline test: `urn:eu.europa.ec.eudi:pid:1` with `family_name`.

---
#### 8.2.2 QEAA to EUDI Wallet 
- To be completed for the relevant scenario.
- 
#### 8.2.3 EAA to EUDI Wallet 
- To be completed for the relevant scenario (e.g., Employee or SCA).

#### 8.2.4 European Business Wallet Owner Identification Data (EBWOID)

**Rulebook:** [rb-ebwoid](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-ebwoid)

*Prerequisites: PID in your EUDI Wallet (8.1); company EBW installed.*

##### How to obtain

1. **Get authorized-person data:** look up the legal representative (name, surname, birthdate, location) in public registers.
2. **Choose an EBWOID issuer**
   a. choose a **predefined** test EBWOID Issuer ( if your use case defined one)
   b. choose a **generic** EBWOID Issuers or a **country** Issuers (according to your use case) from the [List of EBWOID issuers](https://github.com/webuild-consortium/wp4-pid-ebwoid-group/blob/main/List%20of%20issuers.md#ebwoid-issuers), maintained by the PID/EBWOID group. It includes country issuers and generic test issuers supporting multiple countries.

There are several ways to obtain the EBWOID Attestation, depending on the issuer and supported issuance flow. **Please refer to the respective issuer's instructions for the applicable process.**

**Option 1 – Via the Issuer Service**
1. **Access the issuer service and select the company:** the company for which the EBWOID will be selected
2. **Verify the legal representative:** Use the EUDI Wallet (with the PID obtained in Section 8.1) to verify the identity of the company's legal representative.
3. **Claim the credential** : the issuer generate the offer and this can be take it over to the company business wallet manually, semi-manual or automatic depends on the company policy and issuer process.
**Option 2 – Directly via the Business Wallet**
Initiate the credential issuance process directly from the Business Wallet, following the supported issuer flow.
**Option 3 – Via a Federated Account**
Use a supported federated account to authenticate and initiate the credential issuance process, according to the issuer's requirements.

##### Prepare proof request (RP)
* Import `EBWOID.schema.json`; use `EBWOID.dcql.standard.json` or build your own.

---

#### 8.2.5 European Union Company Credential (EUCC)

**Rulebook:** [rb-eucc](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-eucc)

*Prerequisite: EBWOID in your company EBW (8.4).*

##### How to obtain

1. **Initiate issuance:** An EBWOID is required.
2. **Choose a generic EUCC issuer supporting multiple countries:**
   [Bundesanzeiger Attested Issuance Page](https://eida-issuer.spherity.dev/attested-issuance/eucc).

There are several ways to obtain the EUCC Attestation, depending on the issuer and supported issuance flow. **Please refer to the respective issuer's instructions for the applicable process.**

**Option 1 – Via the Issuer Service**
1. **Request proof & Present EBWOID :** this can be done manually, semi-manual or automatic depends on the company policy and issuer process
2. **Claim the credential** : the issuer generate the offer and this can be take it over to the company business wallet manually, semi-manual or automatic depends on the company policy and issuer process
**Option 2 – Directly via the Business Wallet**
Initiate the credential issuance process directly from the Business Wallet, following the supported issuer flow.
**Option 3 – Via a Federated Account**
Use a supported federated account to authenticate and initiate the credential issuance process, according to the issuer's requirements.


##### Prepare proof request (RP)

* Import `EUCC.schema.json`; use `EUCC.dcql.standard.json` or build your own.

---
#### 8.2.6 QEAA for business wallet 
To be completed by the use-case lead. 

#### 8.2.7 EAA for business wallet 

Ex:
| Attestation | Rulebook | Schema | DCQL |
|:---|:---|:---|:---|
| **IBAN-OV** | [rb-iban-ov](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-iban-ov) | `ibanov.schema.json` | `ibanov.dcql.standard.json` |
| **SCA** | [rb-sca-iban](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-sca-iban), [rb-sca-card-dpc](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-sca-card-dpc), [rb-sca-user](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-sca-user) | `sca.schema.json` | `sca.dcql.standard.json` |
| **GS1** | [rb-company-info](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-company-info) | `gs1.schema.json` | `gs1.dcql.standard.json` |
etc 


####### How to obtain it, repeated per attestation

1. **Load schemas:** make sure the rulebook schema is imported in your company wallet.
2. **Prepare data:** gather the mandatory fields. Demo data can be taken from the rulebook definition.
3. **Trigger issuance:** start the issuer process, enter the data and copy the Credential Offer. *(To confirm: which issuer or tool performs this step.)*
4. **Accept in wallet:** paste the offer into your company wallet, review, confirm.

##### Prepare proof request (RP)

Import the schema files from the table into your EBW, then build the request yourself or use the matching `*.dcql.standard.json` file.



#### 8.2.8 Company Self-Attested Attestations (Self-EAA)

Ex:
| Attestation | Rulebook | Schema | DCQL |
|:---|:---|:---|:---|
| **CompanyInfo** | [rb-company-info](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-company-info) | `CompanyInfo.schema.json` | `CompanyInfo.dcql.standard.json` |
all other self attested 

####### How to obtain it, repeated per attestation

1. **Load schemas:** make sure the rulebook schema is imported in your company wallet.
2. **Prepare data:** gather the mandatory fields. Demo data can be taken from the rulebook definition.
3. **Trigger issuance:** start the issuer process, enter the data and copy the Credential Offer. *(To confirm: which issuer or tool performs this step.)*
4. **Accept in wallet:** paste the offer into your company wallet, review, confirm.

##### Prepare proof request (RP)

Import the schema files from the table into your EBW, then build the request yourself or use the matching `*.dcql.standard.json` file.

### Stage 9 – MVP interoperability execution

Stage 9 is **tracked only in the scenario/partner tracker**. The use-case lead defines the end-to-end test steps and acceptance criteria; participating partners record each execution run, actual result, evidence, defects, retests and final approval. This generic onboarding document does not store MVP test results.

WP4 owns this generic document. Proposed changes should be reviewed centrally; scenario-specific selections and evidence must remain in the trackers.
