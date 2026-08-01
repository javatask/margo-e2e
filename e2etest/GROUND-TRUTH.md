# Margo Compose-Path E2E Ground Truth — Ratification Status & Test Scope

| Field | Value |
|---|---|
| Date | 2026-08-01 |
| Register | WG Chair — governance ground truth for the Compose Coalition E2E program |
| Verified by | `gh` CLI against `github.com/margo/specification-enhancements` (live PR state), cross-checked by margo-schema-architect + margo-tech-reviewer |
| Supersedes | Ratification claims in `margo-e2e-state-machines-interop-and-curriculum(1).md` §0, §5, §7 |
| Status | Ground truth — authoritative reference for GA1 test planning |

## 0. Why this document exists

The source curriculum doc pins several artifacts as test targets but blends **ratified**, **draft-but-not-ours**, and **draft-and-ours** items under a single informal label ("MIAF PR2", "coalition-pinned"). Two independent reviews (margo-schema-architect, margo-tech-reviewer) confirm this conflation is systemic and must be corrected before the doc is used as an E2E ground truth. This document is the single canonical status table. Every downstream test plan, PlugFest script, and curriculum module MUST cite this table rather than re-deriving ratification status from memory.

**Rule applied throughout:** ratification status is a fact about an upstream PR's merge state, verified live via `gh pr view`, not an assumption. Where the WG Chair (this role) and the SUP owner have authority to advance our own drafts through the Cat 2 process, that intent is stated separately as a **planning assumption**, never conflated with confirmed upstream fact.

## 1. Verified Ratification Status (live GitHub state, checked 2026-08-01)

| # | Artifact | Curriculum doc label | PR | State | Merged | Governs |
|---|---|---|---|---|---|---|
| R1 | **The Helm Way** — canonical OCI component publishing pattern (SUP-00) | "Publishing per The Helm Way" | [#67](https://github.com/margo/specification-enhancements/pull/67) | MERGED | 2026-07-24 | `oras push`, `repository`+`revision`, Margo media types, digest integrity |
| R2 | **The OCI Way** — Application Registry as OCI Registry | (implicit, foundational) | [#22](https://github.com/margo/specification-enhancements/pull/22) | MERGED | 2025-10-31 | OCI Distribution Spec v1.1.0 as the app registry transport |
| R3 | **compose.v1** — Compose OCI publishing & archive structure (SUP-01) | "`compose.v1` (TWG-ratified)" | [#68](https://github.com/margo/specification-enhancements/pull/68) | MERGED | 2026-07-24 | Archive structure gates, `compose.v1+json` artifact type — curriculum's claim was correct |
| R4 | **MIAF core framework** — roles, Trust Domain, MIS pattern | "MIAF PR2" (unqualified) | [#38](https://github.com/margo/specification-enhancements/pull/38) | **MERGED** | 2026-06-22 | Identity/authorization role model, Trust Domain concepts |
| R5 | **WFM Identity Profile** | (not separately named) | [#58](https://github.com/margo/specification-enhancements/pull/58) | MERGED | 2026-06-22 | WFM-side identity profile built on MIAF core |
| R6 | **MIAF Credential Provisioning and Acquisition** — SVID issuance, trust-bundle mechanics, mTLS/X.509-SVID credential lifecycle | "MIAF PR2" (same label as R4 — this is the conflation) | [#84](https://github.com/margo/specification-enhancements/pull/84) | **OPEN / DRAFT** | not merged | The actual mTLS/X.509-SVID acquisition mechanics the curriculum's Identity Overlay (§5) exercises |
| R7 | **Quadlet component type** (`quadlet.v1`) | "Belden-proposed, not ratified" | [#69](https://github.com/margo/specification-enhancements/pull/69) | OPEN | not merged | Correctly flagged as dashed/annex-only in curriculum — no correction needed |
| R8 | **PR1 — RFC 9421 HTTP Message Signatures** transport | "PR1 remains fallback" | (base spec, pre-dates this fork's PR history) | Ratified (normative baseline) | — | Current sole ratified transport-authentication mechanism for the Margo Management Interface |

### 1.1 The correction that matters most

The curriculum doc's blanket statement *"MIAF PR2 mTLS/X.509-SVID... is an unratified SUP"* is **imprecise**, because "MIAF" now spans two PRs with different status:

- **R4 (PR #38, MERGED):** the identity/authorization *framework* — roles, Trust Domain, the MIS role pattern. This is ratified baseline. Test assertions that only exercise this layer (role model, authorization concepts) are **conformance-testable now**, not merely "SUP evidence."
- **R6 (PR #84, OPEN/DRAFT):** the *credential provisioning and acquisition* mechanics — SVID issuance, trust-bundle validation, the actual mTLS/X.509-SVID transport binding that inverts PR1's RFC 9421 model. **This is the part that is genuinely unratified**, and it is specifically what the curriculum's Identity Overlay (§5) and Stream S3 exercise operationally.

**Net effect on S3 (MIAF Identity stream):** results must be sub-scoped, not uniformly dashed:

| S3 assertion class | Depends on | Classification |
|---|---|---|
| Identity/authorization role model, Trust Domain structure | R4 (#38, merged) | Conformance-testable |
| SVID issuance, trust-bundle discovery/refresh, mTLS handshake, cross-domain rejection | R6 (#84, draft) | SUP-validation evidence only, dashed, caveated |

PR1 (RFC 9421) remains the required fallback and primary ratified transport — **R4 being merged does not promote mTLS/SVID to a ratified alternative transport.** No PR currently ratifies mTLS/X.509-SVID as a transport-authentication replacement for RFC 9421. This is confirmed by tech-review Q2: "no PR establishes mTLS/SVID as a ratified alternative to RFC 9421... today."

### 1.2 Interoperability risk of citing #84 as settled

PR #84 is an active draft (9 commits as of 2026-07-31, ongoing reviewer discussion on bootstrap-anchor decoupling, key non-exportability, and a still-open protocol choice for the *forthcoming* enrollment SUP — EST vs ACME vs CMP). Any device-side or WFM-side implementation coded against #84's current text risks rework before merge. Ground-truth test scripts that assume specific API shapes from #84 (SVID issuance endpoint, trust-bundle format) **MUST** flag those shapes as provisional in the same PR-tracking table above, re-verified before each PlugFest cycle rather than assumed stable.

## 2. Our Own Drafts — Status and Planning Assumption

These are Belden/Andrii-authored artifacts, not yet submitted upstream. Per WG Chair authority and the explicit instruction to plan on the assumption that we will vote and merge what is within our authority to advance, these are tracked as **intended-ratified** for planning purposes — but this is a stated assumption, not a merged-PR fact, and must never be presented to external vendors as ratified without the actual upstream PR/vote.

| Artifact | Local location | Upstream PR | Current state | Planning assumption |
|---|---|---|---|---|
| **SUP-03 — OCI Artifact Signing for Margo** (adopts CNCF Notary Project by reference: Signature Spec, COSE/JWS envelopes, Trust Store & Trust Policy) | `specification-enhancements` branch `sup-03-oci-signature` (local only) | **None yet** — not opened upstream | Local draft, split into normative spec + informative implementation guide | WG Chair intent: submit as draft PR to `margo/specification-enhancements`, run P1→P2→P3, target vote/merge within GA1 window. Treat as **intended baseline for S2**, superseding the curriculum's weaker "coalition-pinned, cosign is the spec's informative example" framing — SUP-03 formally adopts Notary Project specs by reference, which is a stronger and more precise technical basis than an ad hoc tooling pin. |
| **WG-PROPOSAL-04 Rev 1 — Margo Secrets Delivery** (MSS role, KV-v2-profiled retrieval, OpenBao reference implementation) | `specification-enhancements/proposals/secret-delivery/sup-04-secret-delivery.md` | **None yet** — not opened upstream | Local file, Rev 1, coalition draft pre-submission | WG Chair intent: submit alongside WG-PROPOSAL-05 (hard dependency per SUP-04 text); route OpenBao MPL 2.0 embedding through IP Counsel before product commitment (flagged in source doc — do not skip this gate even under a "assume we will merge" planning stance). |
| **WG-PROPOSAL-05 — Registry credential distribution** (`registry-credential.v1`, `registryAuthRef`) | Not found as a standalone local file — referenced only inside the curriculum doc (§0.6, PD-5) and inside SUP-04's dependency list | **None yet** | Referenced but not yet drafted as its own document locally | Must be authored as its own SUP file before submission; currently exists only as a cited dependency, not a citable document. Track separately — do not let its slots (`registryAuthRef`) be conflated with SUP-04's (`secretRef`), per tech-review finding MIAF-6. |

### 2.1 Honest dependency chain for our drafts

SUP-04's AuthN model (Change 4) binds to **R6 (#84, draft)** for the primary mTLS/X.509-SVID channel, with **R8 (PR1/RFC 9421)** as the documented fallback. This means: **even under our own "assume we will vote and merge SUP-03/SUP-04" planning stance, SUP-04's primary transport binding is still hostage to an upstream PR (#84) we do not own and cannot unilaterally advance.** This is a real schedule risk for GA1, not a formality — flagged by both subagent reviews independently. Recommendation: SUP-04 conformance claims should default to the PR1/RFC 9421 binding for GA1 evidence, with the mTLS/#84 binding as an explicitly optional accelerated path if #84 merges in time.

## 3. Canonical PR Reference Table (use this exact table in all derivative docs)

Per tech-review condition #1: every future document, curriculum module, or test script MUST use explicit PR numbers, never bare "MIAF PR2/PR3" shorthand.

| Short name to use | PR # | State |
|---|---|---|
| MIAF-core | #38 | MERGED |
| MIAF-credential-provisioning | #84 | DRAFT |
| WFM-identity-profile | #58 | MERGED |
| helm-way | #67 | MERGED |
| oci-way | #22 | MERGED |
| compose-oci (compose.v1) | #68 | MERGED |
| quadlet-type | #69 | DRAFT |
| oci-signing (ours) | none yet (local: `sup-03-oci-signature`) | LOCAL DRAFT |
| secrets-delivery (ours) | none yet (local file, `proposals/secret-delivery/`) | LOCAL DRAFT |
| registry-credentials (ours, referenced only) | none | NOT YET AUTHORED |

## 4. Required corrections to the curriculum doc before use as E2E test spec

Per margo-tech-reviewer's formal conditions (all MUST before this material is used to script GT-1…GT-10):

1. Replace every unqualified "MIAF" / "MIAF PR2" / "MIAF PR3" reference with the explicit PR number from §3 above.
2. Split S3 stream reporting into two lanes per §1.1: MIAF-core assertions (conformance-testable) vs MIAF-credential-provisioning assertions (SUP-evidence, dashed).
3. Retain the PR1/RFC 9421 fallback requirement in full — do not weaken it; it is the only ratified transport-auth mechanism today.
4. Flag PR #84-derived API shapes (SVID issuance, trust-bundle discovery) as provisional/moving-target in every place they're cited concretely.
5. Track WG-PROPOSAL-05 as its own artifact, separate from SUP-04, so `registryAuthRef` and `secretRef` are never conflated in test assertions.
6. Any reference to SUP-03 or SUP-04 in vendor-facing curriculum material MUST carry the "local draft, not yet submitted upstream" flag from §2, until an actual PR number exists.

## 5. WG Disposition

```
## WG Disposition: E2E Ground Truth — Ratification Status Correction
**Category**: Cat 1 (editorial/classification correction — no normative text changed)
**Decision**: ACCEPT WITH MODIFICATIONS
**Rationale**: The curriculum doc's engineering caution was directionally correct (mTLS/SVID transport is genuinely unratified) but mislabeled, conflating ratified MIAF-core (#38) with draft MIAF-credential-provisioning (#84). This ground-truth doc is the corrected reference; the curriculum doc requires the six edits in §4 before use in GA1 test scripting.
**Action items**:
  - margo-spec-editor: apply §4 corrections to the curriculum doc's §0, §5, §6.1, Module 4
  - margo-schema-architect: author WG-PROPOSAL-05 as a standalone SUP file (currently only cited, not written)
  - WG Chair: submit SUP-03 and SUP-04 as draft PRs upstream to start the P1 clock; do not let "assume we will merge" substitute for actually opening the PRs
  - WG Chair: route SUP-04's OpenBao MPL 2.0 embedding through IP Counsel before any product commitment, regardless of planning-assumption status
**Breaking change**: NO (classification/labeling only; no schema or API change)
**Affects**: e2etest curriculum doc §0/§5/§6.1/Module 4; S3 stream test scoring methodology; SUP-04 dependency documentation
```

---

*Ground truth compiled by the Margo WG Chair role. Verified via `gh` CLI live queries against `github.com/margo/specification-enhancements`, 2026-08-01. Subagent validation: margo-schema-architect (technical/slot accuracy), margo-tech-reviewer (ratification framing, breaking-change risk). Local draft status of SUP-03/SUP-04 verified via `git branch -a` / `git ls-remote` against the `javatask/specification-enhancements` fork — no upstream PR exists for either as of this date.*
