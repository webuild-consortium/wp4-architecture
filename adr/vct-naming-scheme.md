# VCT naming scheme: URN by default, URL where the issuer publishes its own metadata

**Authors:**

- Lal Chandran, iGrant.io, Sweden
- Alexander Manecke, Deutsche Telekom, Germany
- George J Padayatti, iGrant.io, Sweden
- Sarah Amandusson, Digg, Sweden

## Context

Every SD-JWT VC carries a `vct` claim that identifies its type. Wallets, issuers and verifiers compare this value as an exact string, so all parties must use the same one. [SD-JWT VC](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) allows any collision-resistant name, including a URN or an HTTPS URL, and leaves the choice to the ecosystem.

WE BUILD has not made that choice ([#357](https://github.com/webuild-consortium/wp4-architecture/issues/357)). The [rulebooks catalogue](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog) therefore contains several incompatible styles:

| Style in use | Example |
| --- | --- |
| Prefix with colons | `eu.we-build:companyinfo:1` |
| Prefix with dots | `eu.we-build.ereceipt.1` |
| Unregistered `uri:` scheme | `uri:eu.ebw.oid.1` |
| EU namespace, for types that are not in the EU rulebooks catalogue | `urn:eudi:eucc:1`, `eu.europa.ec.eudi.cor.1` |
| HTTPS URL | `https://webuildconsortium.eu/sca/sca-iban/1.0` |
| Bare name | `PWNCredential` |

Some rulebooks also disagree with their own schema or sample ([catalogue #328](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/issues/328)). That work waits for this decision.

The tradeoff is between a stable name and easy retrieval of type metadata, such as display information and claim definitions:

- **A URN** does not depend on a domain or on hosting, and matches the PID type `urn:eudi:pid:1`. It cannot be fetched directly, so consumers need an agreed place to look it up.
- **An HTTPS URL** can be fetched directly. It ties the type to a domain that must stay available and under the right control for as long as credentials are in use.

Three recent developments affect the decision:

1. **Type metadata is optional.** ETSI TS 119 472-1 v1.2.1 requires `vct` to point to type metadata and requires `vct#integrity`. On 4 December 2026 the European Commission published an [erratum](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/693) that sets both requirements aside until ETSI revises the text. The erratum is interim guidance without legal effect, and the published ETSI text is unchanged. Making every WE BUILD type resolvable satisfies both.
2. **Types are matched on claims in the credential, not on metadata.** Under two Commission errata of 23 November 2026 ([#681](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/681), [#684](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/issues/684)), a credential matches a requested type if that type equals its `vct` or is listed in its `aka_vcts` claim. SD-JWT VC draft 28 says the same, and limits `extends` to the inheritance of type metadata.
3. **TS11 does not define a lookup by `vct`.** The [TS11](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md) catalogue has no `vct` field or query parameter. A TS11-compliant registry therefore also needs a defined mapping from URN to type metadata.

## Decision

WE BUILD supports both URNs and HTTPS URLs as `vct` values, with URNs as the default (option C in [#357](https://github.com/webuild-consortium/wp4-architecture/issues/357)). This decision follows the [proposal of 26 October 2026](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-6412110611) and the discussion that followed it. The key words SHALL, SHOULD and MAY are used as in RFC 2119.

### 1. Reuse EU identifiers unchanged

- Where an [EU rulebook](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog) already defines the credential, WE BUILD SHALL use its identifiers as they are. For PID, the SD-JWT VC `vct` is `urn:eudi:pid:1` and the mdoc `docType` is `eu.europa.ec.eudi.pid.1`. A PID Provider may also use a national `vct` derived from `urn:eudi:pid:1`, such as `urn:eudi:pid:de:1` (see section 5). National types are always in the `urn:eudi:pid:` namespace. The `docType` is the same for all PIDs.
- WE BUILD SHALL NOT create identifiers under `urn:eudi:`, `eu.europa.ec.` or any other namespace it does not control.
- If an EU rulebook later defines a type that WE BUILD has already named, WE BUILD SHALL switch to the EU identifier at the next major version of that type.

### 2. Name WE BUILD types as `urn:webuild:<type>:<major>`

Example: `urn:webuild:companyinfo:1`

- `<type>` SHALL be lowercase ASCII letters and digits, starting with a letter. The only separator allowed is a single `-` between words.
- `<type>` SHALL NOT contain the use case, so that one type can serve several use cases.
- `<major>` is a positive integer. It SHALL increase on a breaking change, such as removing or renaming a claim, changing its meaning, or adding a mandatory claim. It SHALL NOT change otherwise. Minor versions are recorded in the rulebook and not in the identifier.
- `svc`, `proc`, `erds` and `sc5` SHALL NOT be used as `<type>`, because [CS-17](../conformance-specs/cs-17-smp-bdxl.md) already uses them after `urn:webuild:`.

Valid values match this expression:

```text
^urn:webuild:[a-z][a-z0-9]*(-[a-z0-9]+)*:[1-9][0-9]*$
```

The rulebooks catalogue is the allocation register. A name is allocated when its rulebook is merged, and SHALL NOT be reused for another type.

### 3. Pair each type with an mdoc `docType`

The `docType` of a WE BUILD type SHALL be `eu.webuildconsortium.<type>.<major>`, with the same `<type>` and `<major>` as the URN. The rulebook SHALL state this value even if it defines only an SD-JWT VC encoding, so that the pair is known if mdoc is added later. Only the value is needed, not an mdoc encoding or schema.

Example: `urn:webuild:companyinfo:1` and `eu.webuildconsortium.companyinfo.1`

### 4. Use HTTPS URLs only where the issuer publishes its own metadata

A rulebook SHALL specify an HTTPS `vct` only where each issuer publishes its own type metadata. The URL SHALL be under the issuer's control, and the issuer SHALL serve the metadata at that exact URL for as long as credentials of that type are valid.

This applies mainly to the [TS12](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts12-electronic-payments-SCA-implementation-with-wallet.md) payment credentials: `sca-card-dpc`, `sca-iban` and `sca-user`. TS12 allows URNs, but the metadata of these credentials is published per issuer. It includes `transaction_data_types` and the `category` that tells the wallet it is an SCA attestation. An HTTPS URL also fits the `string (URI)` type in the DPC rulebook.

The common types that these credentials extend, under `https://webuildconsortium.eu/sca/`, also keep their HTTPS identifiers. WE BUILD publishes them, not an issuer, so this is an exception. The reason is that TS12 requires wallets to support retrieval from the `vct` URL and from a local cache, but not from a registry. WE BUILD SHALL serve their metadata at those URLs. The existing `docType` values of the payment types are also kept.

### 5. Match types on `vct` and `aka_vcts`

- A wallet or verifier SHALL treat a credential as being of a requested type if, and only if, that type is identical to the `vct` value or to one of the `aka_vcts` values. Comparison is case-sensitive. No type hierarchy or type metadata needs to be resolved to match a type.
- A credential whose type is derived from other types SHALL list each of those types in `aka_vcts`. The claim SHALL NOT be selectively disclosable.
- `extends` SHALL be used only to inherit type metadata. Neither `extends` nor a shared prefix establishes a match.
- A matching type does not show that the issuer is authorised. Verifiers SHALL check that separately.

**Scope for MS17.** For milestone [MS17](../blueprint/09-roadmap.md), this rule applies to all types, through CS-02. Two groups of types derive from another type today: the SCA payment types, and national PID types such as `urn:eudi:pid:de:1`. A PID of a national type lists `urn:eudi:pid:1` in `aka_vcts`, so that it matches a request for `urn:eudi:pid:1`.

Example of a payment credential issued by a bank:

```json
{
  "vct": "https://issuer.bank.example/credentials/sca/iban/1.0",
  "aka_vcts": [
    "https://webuildconsortium.eu/sca/sca-iban/1.0",
    "https://webuildconsortium.eu/sca/1.0"
  ]
}
```

### 6. Resolve URNs against the WE BUILD verifiable data registry

Every `urn:webuild:` type SHALL be resolvable to its type metadata in the WE BUILD verifiable data registry (VDR). The VDR SHALL comply with TS11 and SHALL also publish the index used below. For the pilots, the VDR is the `webuild-consortium` section of the [SIROS credential registry](https://registry.siros.org/), which is generated from the rulebooks catalogue.

The mapping from URN to type metadata is fixed, so that every verifier resolves a type in the same way. A consumer that retrieves the type metadata of a `urn:webuild:` type SHALL do so as follows:

1. Use a valid cached copy, if there is one.
2. Otherwise, get the index at `https://registry.siros.org/.well-known/vctm-registry.json`.
3. Select the entry where `organization` is `webuild-consortium` and `vct` is identical to the URN. If there is not exactly one such entry, resolution fails.
4. Get the document at `formats.vctm.url` in that entry.
5. Reject the document if its `vct` is not identical to the URN, or if `vct#integrity` is present in the credential and does not match.

Consumers SHALL NOT construct the metadata address from the URN. Inheritance works the same with URNs: the same steps resolve a `urn:webuild:` value in `extends`, using `extends#integrity` in step 5.

In addition:

- Wallets MAY instead use the display and claims information in the OpenID4VCI issuer metadata received at issuance, for both URN and HTTPS types. Where the two differ, the wallet SHOULD display what the issuer supplied.
- Wallets and verifiers SHOULD retrieve the index and metadata in advance and cache them, rather than at each presentation.
- A credential SHALL NOT be rejected only because its type metadata is unavailable, unless a conformance specification requires that metadata, as CS-12 does for payments.
- If an issuer includes `vct#integrity`, the published type metadata SHALL NOT change during the lifetime of the credential.

### 7. Change over once

Rulebooks, schemas and samples SHALL move to the identifiers in the annex in one coordinated change under catalogue [#328](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/issues/328). The new identifiers SHALL be used for MS17. The Architecture Group sets the exact date with the testbed (ITB).

Until an end date set by the Architecture Group, issuers MAY list the former identifier in `aka_vcts`, so that verifiers that have not yet changed still find a match. Bare names such as `PWNCredential` are not collision-resistant and SHALL NOT be listed.

This option works only where the wallet and the verifier match on `aka_vcts`, as CS-02 requires.

## Alternatives considered

| Alternative | Why it was not chosen |
| --- | --- |
| URNs only | Payment credentials depend on issuer-published metadata, and TS12 does not require wallets to use a registry. |
| HTTPS URLs only | Every type would depend on the project's domain and hosting, which may not outlive the project. PID would still need a URN. |
| Both, without a default | This is the current situation. Each rulebook would keep choosing for itself. |
| Keep `eu.we-build:<type>:1` | It is the most common form today, but it is neither a URN nor a resolvable URL, and it differs from the PID convention. |

## Consequences

**What becomes easier**

- Rulebook authors have one pattern to follow, and catalogue checks can validate it automatically.
- One type can be shared across use cases, and its SD-JWT VC and mdoc identifiers are known as a pair.
- Verifiers can match derived types without fetching metadata.
- Most types no longer depend on the availability or ownership of a domain.

**What becomes more difficult**

- Most rulebooks, schemas and samples change, as do the issuers, wallets and verifiers that use them. These are breaking changes to values exchanged in the pilots.
- Wallets and verifiers that retrieve type metadata for URNs must implement the VDR mapping.
- Wallets and verifiers that compare only `vct` today must also compare `aka_vcts`.
- Issuers of derived types must add `aka_vcts`.
- CS-02 needs the matching rule for MS17. CS-01 does not need to change for MS17. It refers to SD-JWT VC draft 09, which does not have `aka_vcts` but requires claims that are not understood to be ignored.

**How we address the risks**

| Risk | Response |
| --- | --- |
| `webuild` is not a registered URN namespace, so RFC 8141 does not recognise these names as valid URNs and uniqueness is not guaranteed globally. | Accepted for the pilots. The catalogue ensures uniqueness within WE BUILD. |
| The project has an end date, and the identifiers may still be in use after it. | Ownership of the namespace is resolved when the project closes. The options include registering it, transferring it, or moving to EU identifiers. |
| The VDR depends on one operator, and the format of its index is not part of TS11. | Consumers cache. The index is built with open source tooling from the public catalogue, so another party can host it. A change of address requires an update to this ADR. |
| Retrieving metadata can reveal when a credential is used. | Metadata is retrieved in advance and cached. |
| ETSI may not adopt the Commission errata as published. | The Architecture Group reviews sections 5 and 6 when ETSI publishes the revised text. |

**Follow-up**

| Action | Where |
| --- | --- |
| Apply the annex to rulebooks, schemas and samples. PR [#330](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/pull/330) currently proposes `urn:ebw:oid:1`, `urn:eudi:vat:2` and `urn:eudi:eu-poa:1`, which do not follow this ADR. | Catalogue [#328](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/issues/328), [#329](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/pull/329), [#330](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/pull/330) |
| State the `docType` in each rulebook that does not have one, as described in section 3. | Rulebook owners, as part of catalogue [#328](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/issues/328) |
| Add the naming pattern and the `docType` pair to the rulebook template. | Catalogue |
| For MS17: replace matching through `extends` with `aka_vcts`, as proposed in [catalogue #314](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/issues/314). | CS-12 and the three SCA rulebooks |
| For MS17: add the matching rule on `vct` and `aka_vcts`. | CS-02 |
| Add `aka_vcts` with `urn:eudi:pid:1` to the PID example that uses `urn:eudi:pid:de:1`. | PID rulebook |
| After MS17: refer to an SD-JWT VC version that defines `aka_vcts` (draft 18 or later). | CS-01 |
| Serve type metadata at the WE BUILD SCA base URLs. | Payments use case |
| Check the VDR against TS11, and make sure that each `vct` appears once for `webuild-consortium` in its index. | VDR operator (WE BUILD) |
| Test the VDR mapping, HTTPS retrieval, and matching on `vct` and `aka_vcts`. | ITB |

## Advice

Once merged, this is our consortium's decision. This does not mean all participants agree it is the best possible decision. In the decision making process, we have heard the following advice.

Comments on issue [#357](https://github.com/webuild-consortium/wp4-architecture/issues/357), given before this text was written:

- [2026-10-21](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-6311939149), George Fourtounis, Greece: Hosting metadata for URLs is a burden and a risk. Inheritance is harder with URNs.
- [2026-11-02](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-6581405779), Nikolaos Triantafyllou, Greece: Supports the proposal. Define URN resolution clearly, and test it in the ITB.
- [2026-11-03](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-6609013754), Stefan Kauhaus, Germany: Agrees with the proposal and the ITB remarks.
- [2026-12-14](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-7698967403), Michal Stava, Czech Republic: Can support both.
- [2026-12-14](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-7704298839), José San Juan, Spain: Supports both. Prefers URLs, because they are simpler to resolve.
- [2026-12-15](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-7750902288), Leif Johansson, Sweden: Fully agrees. The SIROS registry supports resolution.
- [2026-12-16](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-7765192937), Tiago Do Couto, the Netherlands: Both work. Uses issuer metadata for URNs.
- [2026-12-16](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-7773720987), Vasileios Markopoulos, Greece: Agrees with URNs as the default. Rulebooks should be able to choose HTTPS where useful.
- [2026-12-16](https://github.com/webuild-consortium/wp4-architecture/issues/357#issuecomment-7776245780), Alex Chernyshev, the Netherlands: Both work, using issuer metadata. Keep EU identifiers unchanged. Matching through `extends` would need clear rules.

## Annex: initial allocation

Current values are those in the catalogue on 14 December 2026. Where rulebook, schema and sample differ, the schema value is shown. Existing names and major versions are kept where possible. Rulebook owners confirm their entry during review.

| Current `vct` | New `vct` |
| --- | --- |
| `urn:eudi:pid:1` | Unchanged |
| `https://webuildconsortium.eu/sca/…` (three types and their base) | Unchanged |
| `eu.we-build:<type>:1` for `approvedsupplier`, `authorisedsignatories`, `authorizedserviceprovider`, `companyinfo`, `contactperson`, `control`, `duns`, `einvoice`, `esgcertificate`, `gln`, `iban-ov`, `ownership`, `paymentterms`, `site`, `ubo` | `urn:webuild:<type>:1` |
| `eu.we-build.<type>.1` for `ds-membership`, `ereceipt`, `lei`, `pda1` | `urn:webuild:<type>:1` |
| `uri:eu.ebw.oid.1` | `urn:webuild:ebwoid:1` |
| `urn:eudi:eucc:1` | `urn:webuild:eucc:1` |
| `uri:eu.eudi.eu-poa.1` | `urn:webuild:eu-poa:1` |
| `uri:eu.eudi.vat.3` | `urn:webuild:vat:3` |
| `eu.europa.ec.eudi.cor.1` | `urn:webuild:cor:1` |
| `eu.europa.ec.eudi.taxid.1` | `urn:webuild:taxid:1` |
| `eu.europa.ec.eudi:employee:1` | `urn:webuild:employee:1` |
| `urn:eu.europa.ec.eudi:ferry_boarding_pass:1` | `urn:webuild:ferry-boarding-pass:1` |
| `urn:eu.europa.ec.eudi:ferry_loyalty_card:1` | `urn:webuild:ferry-loyalty-card:1` |
| `eu.webuildconsortium.helloworld.v1` | `urn:webuild:helloworld:1` |
| `PWNCredential` | `urn:webuild:pwn:1` |
| `VerifiableStudentID` | `urn:webuild:student-id:1` |
| `VerifiableVerifiedSkill` | `urn:webuild:verified-skill:1` |
| `https://webuildconsortium.eu/credentials/microcredential/1.0` | `urn:webuild:microcredential:1` (issuers do not publish their own metadata; see section 4) |
| `https://credentials.webuild.eu/power-of-x/v7` | `urn:webuild:power-of-x:7` (issuers do not publish their own metadata; see section 4) |
| eCMR, mdoc only: `docType` `eu.webuildconsortium.ecmr.attestation.v1` | `docType` `eu.webuildconsortium.ecmr.1`; `urn:webuild:ecmr:1` reserved |
| Tax residence certificate and social security contribution: not yet defined | Owners choose a name under section 2 |
