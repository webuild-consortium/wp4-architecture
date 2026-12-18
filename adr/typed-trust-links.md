# Typed trust links for EAA Provider identity and authorisation

**Authors:**

- Leif Johansson, SIROS Foundation, Sweden

**Related ADRs:** [EAA Provider Identity Verification via Attestation Chaining](EAA-Chaining.md), [Verify EAA issuer key binding via an AuthZEN API call](eaa-key-binding-authzen.md), [Complementary hybrid trust model for EAA Provider identity verification](eaa-provider-identity-hybrid-trust-model.md), [Extend TS11 credential metadata with OpenID Federation Trust Marks](openid-federation-trust-marks.md), [Mutual identification](mutual_identification.md).

## Context

The hybrid trust model lets the rulebook of each EAA type select attestation chaining or the AuthZEN registry query. Both mechanisms answer one question: is the key that signed the EAA bound to the legal person identified by the EUID?

Verifiers in WE BUILD need answers to further questions:

- **Issuance authorisation.** May this legal person issue this EAA type? For role-bound types such as diplomas, professional licences or inspection certificates, identity is not enough: any EBWOID holder can produce a chain-valid EAA of any type.
- **Request authorisation.** May this verifier request this EAA type, for this purpose?
- **Delegation.** May this key act for this legal person, within this scope, for example for one department, site or device?

With the current mechanisms, each further question needs a new mechanism of its own: another claim in the EBWOID (as `cnf_signing` is for issuing keys), or another registry action. The Trust Marks ADR covers issuance authorisation for OpenID Federation trust authorities. TS11 `trustedAuthorities` entries combine with OR, so a rulebook cannot require identity from one framework and authorisation from another.

The same structure already exists outside WE BUILD:

- OpenID Federation for Wallet Architectures (draft 06, §7.4 and §8.7) verifies a credential issuer through a trust chain, the credential key in issuer metadata, and trust marks for entitlement to issue a credential type.
- X.509 PKI separates identity certificates from attribute certificates and constrains delegation with name constraints.

## Decision

1. **Link model.** A *trust link* is a signed statement with these properties: issuer; subject (an EUID or a federation Entity Identifier); an optional bound key; link type; scope; validity period; and status. A verifier establishes trust in an EAA by finding the trust links that the EAA’s rulebook requires.

2. **Initial link types.**

   | Link type | Asserts |
   | --- | --- |
   | `identity` | This key belongs to the legal person with this EUID |
   | `issuing-key` | This key may sign EAAs for this legal person, within this scope |
   | `issuance-authorisation` | This legal person may issue these EAA types |
   | `delegation` | This key may act for this legal person within a narrower scope |
   | `request-authorisation` | This verifier may request these EAA types for this purpose |

   Further link types are added to the rulebooks catalogue with a definition and a schema. Adding one changes no protocol.

3. **Existing mechanisms are link encodings.**

   | Encoding | Link types it carries | Transport |
   | --- | --- | --- |
   | EBWOID (SD-JWT VC, ADR #168) | `identity` | `atc` header (embedded) |
   | Issuing Attestation (ADR #168) | `issuing-key`, `delegation` | `atc` header (embedded) |
   | AuthZEN key-binding decision (#336) | `identity` + `issuing-key` | Query (by reference) |
   | X.509 e-seal certificate | `identity` + `issuing-key` | `x5c` header |
   | OpenID Federation Subordinate Statement and `openid_credential_issuer` `jwks` | `identity` + `issuing-key` | `trust_chain` header or federation resolution |
   | OpenID Federation trust mark | `issuance-authorisation`, `request-authorisation` | Entity Configuration |
   | WE BUILD authorisation attestation (SD-JWT VC with Token Status List) | `issuance-authorisation`, `request-authorisation` | `atc` header (embedded) |

4. **Key binding and scope.** A link binds a key only through its encoding’s native key field: `cnf` in SD-JWT VC, `jwks` in OpenID Federation, `subjectPublicKeyInfo` in X.509. Link roles are expressed by link type, never by new key claims. Along a path, each link’s scope is equal to or narrower than its parent’s. Paths join on the subject identifier.

5. **Rulebook policy.** The rulebook of an EAA type lists the required link types. For each required type it lists the accepted encodings and trust anchors. All required link types must be satisfied; any accepted encoding satisfies a type. This refines decision 1 of the hybrid trust model: the rulebook selects mechanisms per link type, not per EAA type. A TS11 `trustedAuthorities` entry with `trustMarkId` is one way to satisfy `issuance-authorisation`.

6. **Evaluation.** The verifier collects the links, embedded in the EAA or fetched by reference, and evaluates them against the rulebook policy. The decision is the same whichever way the links arrived. If the status of a required link cannot be obtained, the verifier rejects the EAA.

7. **Pilot scope.**
   - `identity` and `issuing-key` through the CS-021 encodings, including the Issuing Attestation.
   - One `issuance-authorisation` link type for one role-bound rulebook, encoded as an OpenID Federation trust mark and as a WE BUILD authorisation attestation.
   - Chaining and typed links are compared in the pilots.

## Verification walkthrough (informative)

Example: a university with EUID `SE123` issues a diploma, a role-bound EAA type.

**Before issuance.**

- The university holds:
  - its EBWOID, signed by the QTSP, binding wallet key `K_w` to `SE123`;
  - a self-issued Issuing Attestation, signed with `K_w`, binding its HSM key `K_hsm` to `SE123`;
  - an `issuance-authorisation` link from the national accreditation body: “`SE123` may issue diplomas”.
- The verifier is configured with the LoTE, the list of accreditation bodies, and the rulebook policy for diplomas: `identity` + `issuing-key` + `issuance-authorisation`.

```mermaid
sequenceDiagram
    participant AB as Accreditation body
    participant Q as QTSP (EBWOID provider)
    participant U as University (EUID SE123)
    participant H as Holder wallet
    participant V as Verifier
    Note over V: Configured: LoTE, accreditation body list,<br/>rulebook policies
    Q->>U: EBWOID (SE123, K_w)
    Note over U: Self-issues Issuing Attestation:<br/>K_hsm for SE123, signed with K_w
    AB->>U: issuance-authorisation link (SE123 may issue diplomas)
    U->>H: Diploma signed with K_hsm, links in the header
    H->>V: Present diploma (OpenID4VP)
    Note over V: 1. Policy for the vct<br/>2. identity: EBWOID to QTSP in LoTE<br/>3. issuing-key: Issuing Attestation under K_w<br/>4. Diploma signature under K_hsm<br/>5. issuance-authorisation from a listed body<br/>6. Accept only if all paths are present and valid
```

**Verification.**

1. **Policy.** The verifier reads the diploma’s `vct` and looks up the required link types.

2. **`identity`.** It validates the EBWOID up to the QTSP in the LoTE, with status and expiry. Result: `SE123` and `K_w`.

3. **`issuing-key`.** It validates the Issuing Attestation under `K_w`, with `sub` = `SE123`, a scope that includes diplomas, and its status. Result: `K_hsm`.

4. **EAA signature.** It validates the diploma’s signature under `K_hsm`, and checks that `iss` corresponds to `SE123`.

5. **`issuance-authorisation`.** It validates the link against the accreditation bodies the rulebook accepts, with `sub` = `SE123`, a scope that includes diplomas, and its status.

6. **Decision.** It accepts when every required link type is satisfied and every link is valid. Otherwise it rejects.

With the X.509 encoding, steps 2 and 3 become one e-seal certificate for `K_hsm`. With OpenID Federation, they become a trust chain plus `openid_credential_issuer` `jwks`, and step 5 becomes a trust mark. With the AuthZEN registry, steps 2 and 3 become one query. A self-attesting EAA type has no step 5.

## Consequences

What becomes easier?

- New authorisation questions are answered by adding a link type and a rulebook entry. The EBWOID, the protocols and the verifier code paths stay the same.
- Rulebooks for role-bound EAA types can require issuer authorisation in addition to identity.
- Chaining, the AuthZEN registry, X.509 and OpenID Federation interoperate under one policy model. EAAs remain verifiable by verifiers that support only one of them, when the rulebook accepts that encoding.
- The EBWOID keeps a single standard `cnf` once the Issuing Attestation carries the issuing key. This removes the need for two proofs of possession in one OpenID4VCI request.

What becomes more difficult?

- The rulebooks catalogue needs governance for link types, their schemas, and the anchors accepted for each authorisation type.
- Verifiers evaluate more than one link per EAA, and each link’s status must be fresh. The offline window is the shortest status validity among the required links.
- OpenID Federation Entity Identifiers are https URLs; EUIDs are not. Using the OpenID Federation encoding requires an EUID-to-Entity-Identifier mapping, for example an Entity Identifier hosted per EUID by the EBWOID provider.
- The `atc` header remains a WE BUILD-specific JOSE header.

How do we address the risks introduced by this change?

- Start with five link types and one authorisation pilot. Extend the set from pilot results.
- Express rulebook policies in the existing TS11 metadata where possible, and extend `TrustAuthority` with a link type field instead of defining a new format.
- Specify the maximum status age per link type in the rulebook.
- Propose the link-type registry and the `atc` processing rules to ETSI ESI and the OpenID Foundation together with the pilot results.

## Advice

Once merged, this is our consortium’s decision. This does not mean all participants agree it is the best possible decision. In the decision making process, we have heard the following advice.

- yyyy-mm-dd, Name, Affiliation, Country: OK or summary of advice
