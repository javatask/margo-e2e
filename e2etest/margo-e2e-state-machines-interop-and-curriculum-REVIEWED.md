# Margo Compose-Path E2E State Machines, Interop Test Slicing & Training Curriculum (Reviewed)

| Field | Value |
|---|---|
| Date | 2026-08-01 |
| Register | Engineer/architect — reviewed by WG Chair |
| Scope | GA1 Compose interoperability test group ("Compose Coalition") — compose-only path |
| Status | **Reviewed against `e2etest/GROUND-TRUTH.md`** — corrections applied inline, marked `[REVIEWED]` |
| Ground truth | [`e2etest/GROUND-TRUTH.md`](./GROUND-TRUTH.md) — authoritative ratification status, verified via `gh` CLI 2026-08-01 |

> **How to read this doc:** original content is unchanged except where marked `[REVIEWED]`. Each correction cites the ground truth doc section that drove it. Links to our own unmerged drafts (SUP-03 signing, SUP-04 secrets) now point to the actual fork branches so reviewers can read the real text, not a paraphrase.

---

## 0. Scope & Assumptions

1. **Compose-only path.** `compose.v1` is the sole component type under test. **`[REVIEWED — GT §1 R3]`** Confirmed ratified: [PR #68](https://github.com/margo/specification-enhancements/pull/68), merged 2026-07-24. `quadlet.v1` (Belden-proposed via WG-PROPOSAL-02) remains correctly flagged not ratified — [PR #69](https://github.com/margo/specification-enhancements/pull/69), still OPEN. Appears only as an optional curriculum annex, dashed.
2. **Publishing per The Helm Way** (SUP-00) and **The OCI Way**: OCI registry, `oras push`, `repository` + `revision`, Margo media types, OCI digest integrity. `docker compose publish` output is an R1 entry failure. **`[REVIEWED — GT §1 R1/R2]`** Both confirmed ratified: The Helm Way [PR #67](https://github.com/margo/specification-enhancements/pull/67) merged 2026-07-24; The OCI Way (App Registry as OCI Registry) [PR #22](https://github.com/margo/specification-enhancements/pull/22) merged 2025-10-31. No correction needed — this line was already accurate.
3. **Identity baseline: MIAF is split into two PRs with different ratification status — this line required correction.** **`[REVIEWED — GT §1.1]`**
   - **MIAF core framework** ([PR #38](https://github.com/margo/specification-enhancements/pull/38), merged 2026-06-22) — roles, Trust Domain, MIS role pattern. **This is ratified baseline.** Test assertions that only exercise the identity/authorization role model are conformance-testable now, not "SUP evidence."
   - **MIAF Credential Provisioning and Acquisition** ([PR #84](https://github.com/margo/specification-enhancements/pull/84), still **OPEN/DRAFT** as of 2026-08-01) — this is the document that actually defines SVID issuance, trust-bundle validation, and the mTLS/X.509-SVID transport binding that inverts PR1's RFC 9421 model. **This is the genuinely unratified part**, and it is what the Identity Overlay (§5 below) and Stream S3 actually exercise operationally.
   - Consequence: GA1 results on S3 must be **sub-scoped**, not uniformly dashed — see the corrected §5 and §6.1 below. PR1 RFC 9421 remains the fallback path and the only ratified transport-authentication mechanism; PR #38 being merged does **not** promote mTLS/SVID to a ratified alternative transport.
   - WFM Identity Profile ([PR #58](https://github.com/margo/specification-enhancements/pull/58)) is also merged and builds on MIAF core.
4. **Signing (PINNED): Notation (Notary v2) is the S2 profile — upgraded from "coalition-local profile decision" to a formal draft SUP.** **`[REVIEWED — GT §2]`** This is no longer just a pin; it is now backed by an authored draft: **[SUP-03 — OCI Artifact Signing for Margo](https://github.com/javatask/specification-enhancements/blob/sup-03-oci-signature/proposals/oci-signature/sup-03-oci-signature.md)** ([implementation guide](https://github.com/javatask/specification-enhancements/blob/sup-03-oci-signature/proposals/oci-signature/sup-03-oci-signature-guide.md)), authored by Andrii Melashchenko (Belden). SUP-03 formally adopts the **CNCF Notary Project** specifications by reference (Signature Specification, COSE and JWS signature envelopes, Signing and Verification Workflow, Trust Store and Trust Policy) rather than an ad hoc tool pin — this is a stronger technical basis than the spec's informative cosign example. **Honest status: this SUP exists only on a branch in the `javatask/specification-enhancements` fork — no PR has been opened upstream to `margo/specification-enhancements` yet.** Treat as "intended baseline for S2, pending submission," not as normative. Notation signatures still attach via the OCI 1.1 Referrers API — Zot's referrers support remains an S2 precondition.
5. Device role: **Standalone Device** (Compose orchestration), single WFM per device. No correction needed.
6. **Secrets delivery is in scope** per **[WG-PROPOSAL-04 Rev 1 — Margo Secrets Delivery](https://github.com/javatask/specification-enhancements/blob/secret-delivery/proposals/secret-delivery/sup-04-secret-delivery.md)** (Margo Secrets Service role, KV-v2-profiled retrieval, OpenBao reference implementation, `systemd-creds`/TPM sealing) and **WG-PROPOSAL-05** (registry credentials over the same channel). **`[REVIEWED — GT §2, §2.1]`** SUP-04 is a real, detailed draft — read it at the link above rather than relying on this summary. Corrections:
   - SUP-04 exists only as a file on the `secret-delivery` branch of the `javatask/specification-enhancements` fork; **no upstream PR opened yet.**
   - **WG-PROPOSAL-05 does not yet exist as its own document anywhere** — it is currently only *referenced* inside SUP-04's dependency list and inside this curriculum doc. It must be authored as a standalone SUP before submission. Do not conflate its `registryAuthRef` slot with SUP-04's `secretRef` slot — they are different documents with different scopes.
   - Both are **transitively dependent on PR #84** (MIAF Credential Provisioning, draft/unmerged), not on MIAF core (#38, merged) — this is the same PR2/PR3 conflation flagged in GT §1.1 and §4 item 1, and it independently appears inside SUP-04's own text. The PR1 RFC 9421 fallback binding is specified in SUP-04 Change 4 and remains the safer default for GA1 evidence until #84 merges.
   - IP Counsel gate: SUP-04 flags that OpenBao's MPL 2.0 license requires IP Counsel clearance before any product commitment — this is a real gate, not a formality, even under a plan to advance our own SUPs quickly.

---

## 1. SM-A — Margo Device State Machine

Covers the device from factory to decommission. The sync loop is the operational steady state.

```mermaid
stateDiagram-v2
    [*] --> FactoryDefault
    FactoryDefault --> Provisioned : identity material installed\n(PR1 cert / MIAF SVID — see overlay)
    Provisioned --> Onboarding : WFM Client onboarding API
    Onboarding --> CapabilityReported : Device Capabilities API\n(id, vendor, model, role, resources, peripherals, interfaces)
    Onboarding --> OnboardFailed : auth rejected / clientId conflict
    OnboardFailed --> Onboarding : retry / operator fix
    CapabilityReported --> SyncIdle
    state SyncLoop {
        SyncIdle --> SyncActive : manifest ETag changed\n(GET /clients/{id}/deployments)
        SyncActive --> SyncIdle : reconciliation complete\n+ status reported
        SyncIdle --> SyncIdle : 304 Not Modified\n(If-None-Match)
    }
    CapabilityReported --> CapabilityReported : capability change → re-report
    SyncIdle --> Degraded : WFM unreachable
    Degraded --> SyncIdle : connectivity restored
    note right of Degraded : workloads keep running;\nno cloud dependency for operation
    SyncIdle --> Maintenance : operator action
    Maintenance --> SyncIdle
    SyncIdle --> Decommissioned : offboard\n(revoke identity, wipe workloads + residue)
    Decommissioned --> [*]
```

**`[REVIEWED]`** "MIAF SVID" label on the `Provisioned` transition should be read as **PR #84 SVID** specifically (draft), not MIAF core (#38, merged) — the acquisition mechanics being tested here are #84's subject matter.

**Key invariants** (unchanged, no ground-truth conflict)
- D-INV-1: Device never applies an update whose artifact digest fails verification — current workloads remain unchanged (spec §4.2.3.3 step 3).
- D-INV-2: Degraded (offline) never stops running workloads.
- D-INV-3: Capability changes trigger re-reporting; WFM must not target incompatible workloads.
- D-INV-4: Decommission ends with **residue zero** (see SM-D) and identity revocation.

---

## 2. SM-B — App Packaging State Machine (`compose.v1`, The Helm Way)

Vendor-side pipeline from authored Compose to discoverable catalog entry. **`[REVIEWED]`** No ground-truth conflicts — `compose.v1` (#68) and The Helm Way (#67) are both confirmed merged.

```mermaid
stateDiagram-v2
    [*] --> Authored
    Authored --> Validated : structure gates pass
    Authored --> Rejected : abs paths / traversal /\nsetuid bits / multi-top-dir / bad compose.yaml
    Validated --> Archived : tar.gz — single top-level dir\n== component name
    Archived --> Pushed : oras push\nartifactType compose.v1+json\nlayer mediaType compose.v1.tar.gzip
    Archived --> Rejected : docker compose publish\n(incompatible artifactType,\nmulti-layer-per-file) — R1 entry failure
    Pushed --> Signed : notation sign (Notary v2)\nvia OCI Referrers API\n(SUP-03, draft — see §0.4)
    Pushed --> Described : signing optional in spec today
    Signed --> Described : ApplicationDescription\nrepository=oci:// + revision=SemVer\n(no leading v, + → _)
    Described --> Published : WFM catalog import /\nApp Store listing
    Published --> Referenced : used in ApplicationDeployment
    Published --> Deprecated : new revision supersedes
    Deprecated --> Yanked : registry delete / revocation
    Referenced --> Deprecated
    Yanked --> [*]
```

**Key invariants** (unchanged)
- P-INV-1: `revision` is SemVer 2.0, no leading `v`, `+` replaced by `_` in OCI tags.
- P-INV-2: One archive = one manifest = one digest; digest is the sole integrity anchor (no extra hash field).
- P-INV-3: A yanked revision must fail cleanly at pull time on devices, never half-install.

---

## 3. SM-C — WFM (Fleet Manager) State Machine

Per-deployment view on the manager side; the ETag is the synchronization primitive. **`[REVIEWED]`** No ground-truth conflicts.

```mermaid
stateDiagram-v2
    [*] --> AppOnboarded : ApplicationDescription imported\n(catalog)
    AppOnboarded --> DeploymentComposed : ApplicationDeployment authored\n(params resolved, targets selected\nvia capability match)
    DeploymentComposed --> ManifestPublished : State Manifest updated\n→ new ETag
    ManifestPublished --> AwaitingPoll
    AwaitingPoll --> ServingArtifacts : device GET manifest (200)\nthen YAMLs or bundle archive
    AwaitingPoll --> AwaitingPoll : 304 (unchanged)
    ServingArtifacts --> StatusIngesting : Deployment Status API\nPending → Installing → …
    StatusIngesting --> Converged : Installed reported\nby all targeted devices
    StatusIngesting --> DriftDetected : Failed / stale / partial fleet
    DriftDetected --> Remediating : operator or policy decision
    Remediating --> ManifestPublished : rollback = publish previous\nrevision as new desired state
    Converged --> ManifestPublished : next update
    Converged --> RemovalPublished : workload removed from manifest
    RemovalPublished --> RemovedConfirmed : Removed status\nfrom all devices
    RemovedConfirmed --> [*]
```

**Key invariants** (unchanged)
- W-INV-1: Rollback is not a special verb — it is a new desired state pointing at revision N-1 (declarative model; no atomic-rollback claim).
- W-INV-2: All served artifacts are immutable, digest-referenced; the WFM must never mutate a published bundle in place.
- W-INV-3: Fleet convergence is derived exclusively from Deployment Status reports, never assumed.

---

## 4. SM-D — Workload Lifecycle on Device (superset of spec status states)

**`[REVIEWED]`** No ground-truth conflicts on lifecycle mechanics. `SignatureVerify` step correctly references "notation verify (trust policy + trust store)" — this now maps directly to SUP-03's normative text (Trust Store and Trust Policy section, adopted by reference from the Notary Project spec).

```mermaid
stateDiagram-v2
    [*] --> Received : ApplicationDeployment in manifest [Pending]
    Received --> DigestVerify : [Installing]
    DigestVerify --> Halted : mismatch → current workloads\nunchanged [Failed]
    DigestVerify --> ArtifactPull : archive + container images
    ArtifactPull --> SignatureVerify : notation verify\n(trust policy + trust store)
    ArtifactPull --> Halted : registry unreachable / yanked [Failed]
    SignatureVerify --> Halted : invalid / untrusted key [Failed]
    SignatureVerify --> Extract : security constraints enforced\n(no traversal, no setuid, symlink jail)
    Extract --> ParamApply : margo-params.env from\nParameter targets/pointers
    ParamApply --> Convert : implementation step —\ne.g. podlet Compose→Quadlet\n(BeldenOS; vendor-specific)
    Convert --> Activate : daemon-reload + start\n(--replace for idempotency)
    Activate --> Running : health OK [Installed]
    Activate --> Halted : unit failed [Failed]
    Running --> Updating : new revision in manifest\n[Installing]
    Updating --> Running : Reload + Restart succeeded [Installed]
    Updating --> RollbackPending : failure surfaced [Failed]
    RollbackPending --> Received : WFM publishes revision N-1
    Running --> Removing : workload absent from manifest [Removing]
    Removing --> ResidueCleanup : stop units
    ResidueCleanup --> Removed : units, containers, volumes,\nnetworks, images, params, secrets\nremoved; journald policy applied [Removed]
    Removed --> [*]
    Halted --> Received : corrected desired state
```

**Key invariants** (unchanged)
- L-INV-1: A failed update leaves either revision N running or a clean, reported `Failed` — never a half-applied state (no atomic rollback claim; recovery is explicit).
- L-INV-2: Container/workload identity keys on **unit name**, never container ID.
- L-INV-3: `Removed` implies residue zero: no orphan volumes, networks, images (subject to shared-image GC policy), unit files, env/param files, or secrets.
- L-INV-4: Restart idempotency (`--replace`) and `StopTimeout=` placement in `[Container]` are conformance-visible on Quadlet-based implementations.

---

## 5. Identity Overlay — MIAF (applies to SM-A and every API arrow)

**`[REVIEWED — GT §1.1, correction required]`** The maturity flag below has been rewritten. The original text said "MIAF PR2 is a SUP under review, not ratified" as a single blanket statement — this is imprecise now that MIAF core (#38) is merged.

> ⚠ **Corrected maturity flag:** MIAF is two documents with different status. **MIAF core** ([PR #38](https://github.com/margo/specification-enhancements/pull/38), **merged** 2026-06-22) defines the identity/authorization role framework, Trust Domain concepts, and the MIS role pattern — this is ratified baseline. **MIAF Credential Provisioning and Acquisition** ([PR #84](https://github.com/margo/specification-enhancements/pull/84), **still OPEN/DRAFT**) defines the actual SVID issuance, trust-bundle validation, and mTLS/X.509-SVID transport mechanics diagrammed below — **this is the part that is genuinely unratified** and inverts PR1's RFC 9421 transport. PR #84 is an active draft with open reviewer threads (bootstrap-anchor decoupling, key non-exportability, an still-undecided enrollment protocol choice among EST/ACME/CMP) — treat any API shape drawn from it as provisional, re-verified before each PlugFest cycle. All S3 results involving the state machine below remain SUP-validation evidence, dashed until #84 ratifies; PR1 RFC 9421 is the documented, currently-ratified fallback.

```mermaid
stateDiagram-v2
    [*] --> Unprovisioned
    Unprovisioned --> Bootstrapped : PR#84 baseline —\noperator pre-provisions SVID\n(spiffe://<td>/margo/…)
    Bootstrapped --> Active : Trust Bundle retrieved &\nvalidated (Initial Trust Bootstrap)
    Active --> Rotating : before SVID expiry
    Rotating --> Active : new SVID installed
    Active --> Expired : rotation missed
    Active --> Revoked : Operator Revocation Playbook
    Expired --> Bootstrapped : re-provision
    Revoked --> [*]
```

Identity test hooks: SVID expiry **mid-deployment**, Trust Bundle refresh failure, cross-Trust-Domain rejection, inspection-proxy MITM rejection, ES256/PS256 algorithm matrix (verifiers must accept both). All of these hooks exercise PR #84 mechanics specifically and remain SUP-evidence-only.

---

## 6. E2E Interop Test Slicing

### 6.1 Stream ownership of transitions (maps to the five GA1 streams)

**`[REVIEWED — GT §1.1, §4 item 2]`** S3 row corrected to sub-scope MIAF-core (conformance-testable) from MIAF-credential-provisioning (SUP-evidence only), per ground truth's required correction #2.

| Stream | State-machine coverage | Core assertions |
|---|---|---|
| **S1 — OCI Way** | SM-B Authored→Published | Media types exact-match; archive structure gates; `oras push` round-trip; `docker compose publish` artifact **rejected**; revision/tag rules. Ratified basis: [PR #67](https://github.com/margo/specification-enhancements/pull/67) (Helm Way), [PR #22](https://github.com/margo/specification-enhancements/pull/22) (OCI Way), [PR #68](https://github.com/margo/specification-enhancements/pull/68) (compose.v1) — all merged. |
| **S2 — Artifact Signatures** | SM-B Signed; SM-D SignatureVerify | Notation sign→verify across vendors (trust policy exchange per [SUP-03](https://github.com/javatask/specification-enhancements/blob/sup-03-oci-signature/proposals/oci-signature/sup-03-oci-signature.md)); Zot Referrers API precondition; unsigned policy behavior; tampered blob rejected; cert rotation. SUP-03 is a draft, not yet submitted upstream — see §0.4. |
| **S3 — MIAF Identity** *(split)* | Overlay §5; every API call in SM-A/C | **Conformance-testable now** (PR #38, merged): identity/authorization role model, Trust Domain structure assertions. **SUP-evidence only, dashed** (PR #84, draft): mTLS X.509-SVID auth matrix, ES256+PS256 verifier matrix, SVID rotation/revocation, cross-domain rejection. PR1 RFC 9421 fallback slice remains required and ratified. |
| **S4 — Lifecycle & Residue** | SM-C, SM-D end-to-end; [SUP-04](https://github.com/javatask/specification-enhancements/blob/secret-delivery/proposals/secret-delivery/sup-04-secret-delivery.md)/WG-PROPOSAL-05 delivery paths | Status-state sequence conformance; update; rollback-as-desired-state; delete → residue-zero audit script (now incl. secrets + registry auth entries); secret rotation without workload loss; credential rotation without restart. SUP-04 dependency note: primary AuthN binds to PR #84 (draft), fallback binds to PR1/RFC 9421 (ratified) — default GA1 evidence to the PR1 binding. |
| **S5 — Monitoring & Observability** | Cross-cutting | Every SM-D transition emits a correlatable signal; OTEL collector present with **explicit memory budget** (OCB build, `GOMEMLIMIT`) on constrained devices |

### 6.2 Golden threads (cross-stream E2E scenarios — the actual PlugFest scripts)

**`[REVIEWED]`** No changes to pass criteria; GT-9/GT-10 dependency labels corrected below.

| ID | Thread | Path through the machines | Pass criterion |
|---|---|---|---|
| GT-1 | Fresh install, happy path | SM-B publish → SM-C compose+publish → SM-A sync → SM-D → Installed | Vendor A app + Vendor B WFM + Vendor C device converge; status sequence Pending→Installing→Installed observed |
| GT-2 | Update N→N+1 | New revision through full loop | Running workload replaced; no orphan units; correct status sequence |
| GT-3 | Rollback | Failed update → WFM republishes N-1 | Device converges on N-1; `Failed` was reported with error code; no half-state |
| GT-4 | Delete + residue-zero | Removal published → ResidueCleanup | Audit script finds zero residue (units, containers, volumes, networks, images per policy, params, secrets) |
| GT-5 | Tamper rejection | Digest mismatch; bad signature; wrong mediaType | Halt + `Failed` report; **current workloads untouched** (D-INV-1) |
| GT-6 | Offline resilience | Degraded during and after install | Workloads keep running; sync resumes; ETag/304 behavior correct |
| GT-7 | Identity lifecycle | SVID/cert rotation mid-fleet; revocation | Rotated device continues; revoked device rejected on next poll; no workload disruption from rotation. **`[REVIEWED]`** Exercises PR #84 mechanics — SUP-evidence, not conformance, until #84 merges. |
| GT-8 | Caching & retrieval modes | Bundle archive vs individual YAMLs; If-None-Match | Identical convergence result both retrieval paths; 304 honored |
| GT-9 | Secret delivery ([SUP-04](https://github.com/javatask/specification-enhancements/blob/secret-delivery/proposals/secret-delivery/sup-04-secret-delivery.md)) | `kind: secret` param → Secrets endpoint fetch over mTLS → sealed at rest → injected → rotated → destroyed on removal | Value absent from manifest/YAML/params/logs/status; TPM-sealed (or FDE+declared); rotation re-injects; removal leaves zero secret residue. **`[REVIEWED]`** mTLS binding depends on PR #84 (draft); default to PR1/RFC 9421 for GA1 evidence per SUP-04 Change 4 fallback. |
| GT-10 | Private registry pull (WG-PROPOSAL-05) | `registryAuthRef` → typed credential fetch → auth.json (0600) → archive + image pull from authenticated Zot → removal cleans auth entries | Pull succeeds only with credential; 401 without → Halt + `REGISTRY_AUTH_REJECTED`, workloads untouched; valid credential does NOT bypass Notation verification; last-workload removal purges auth entry. **`[REVIEWED]`** WG-PROPOSAL-05 does not exist as a standalone document yet — must be authored before this thread can run against real conformance text. |

### 6.3 Gap check — what the original list missed

Unchanged from original — this section's substance was not affected by the ratification review. One correction: item 4 below.

1. **Parametrization** — `margo-params.env` delivery + `Target.pointer` resolution (Helm Way element 5). → S1/S4.
2. **Device capability reporting & workload–device matching** — mis-targeting is a real interop failure class. → S4.
3. **ETag / If-None-Match caching + bundle-vs-individual retrieval** — spec-mandated, easy to get wrong. → S4 (GT-8).
4. **apiVersion evolution / version skew** (WG-PROPOSAL-03 territory) — old device vs new WFM manifest and vice versa. → S1. **`[REVIEWED]`** Note: "WG-PROPOSAL-03" here is a different document from the MIAF PR #38/#84 pair — do not confuse the two numbering schemes (informal WG-P-NN labels vs. actual GitHub PR numbers). This doc's own §0 uses "WG-PROPOSAL-02/-03/-04/-05" as informal coalition names, which is a separate numbering track from the upstream PR numbers cited throughout this review. Recommend the coalition adopt PR-number-first citation going forward to avoid the exact conflation this review exists to fix.
5. **Concurrency:** manifest updated *while* an install is in flight — serialization behavior. → S4.
6. **Secrets in workloads** — ✅ addressed by [SUP-04](https://github.com/javatask/specification-enhancements/blob/secret-delivery/proposals/secret-delivery/sup-04-secret-delivery.md) (secretRef + Secrets endpoint over MIAF mTLS, TPM/`systemd-creds` sealing, FDE fallback with `secretsAtRest` capability declaration, secrets in residue-zero). Tested via GT-9. Standing caveat: Podman `file` driver alone is never at-rest protection.
6a. **Device→registry authentication** — addressed *in concept* by WG-PROPOSAL-05 (typed `registry-credential.v1` payload, `registryAuthRef`, least-privilege by manifest, pull-scope only, auth entries in residue-zero) — but **the document itself does not exist yet**; this remains a real spec gap, not just an untested one. Tested via GT-10 once authored.
7. **Air-gap path** — OCI Layout / pre-staged images, no registry polling. → S1 optional slice.
8. **Registry unavailability / retry-backoff semantics.** → S1/S4.
9. **Clock skew** — signature and SVID validity windows on devices without NTP. → S2/S3.
10. **Status error-code conformance** — machine-readable error codes, not just states. → S4/S5.
11. **Decommission / re-onboard** — full device offboarding incl. identity revocation and wipe. → S3/S4.
12. **Shared-image GC policy after rollback** — when is image N safe to delete. → S4.

---

## 7. Pinned Decisions (2026-08-01) — corrected

**`[REVIEWED — GT §5]`** Table below replaces the original; corrections in bold.

| # | Decision | Resolution | Follow-up action |
|---|---|---|---|
| PD-1 | Signature tooling profile for S2 | **Notation (Notary v2), now backed by [SUP-03](https://github.com/javatask/specification-enhancements/blob/sup-03-oci-signature/proposals/oci-signature/sup-03-oci-signature.md), authored, adopts CNCF Notary Project specs by reference** | Submit SUP-03 as a draft PR to `margo/specification-enhancements` to start the P1 clock; validate Zot OCI 1.1 Referrers API support; trust-policy/trust-store exchange format already defined in SUP-03's normative text — verify it against vendor implementations rather than re-deriving it |
| PD-2 | Identity baseline for GA1 testing | **Split: MIAF core ([#38](https://github.com/margo/specification-enhancements/pull/38)) is merged/ratified and usable as conformance baseline for role/authz assertions. MIAF Credential Provisioning ([#84](https://github.com/margo/specification-enhancements/pull/84)) remains the actual mTLS/SVID test target and is still draft/unratified.** | All S3 reports involving SVID issuance/mTLS binding caveated as SUP-validation evidence; role/authz-model S3 assertions may be reported as conformance evidence; maintain PR1 RFC 9421 fallback slice; track #84 merge status at TWG |
| PD-3 | Residue-zero definition for images | Open — recommend policy-driven retention (rollback window), window declared per test | Confirm at stream S4 kickoff |
| PD-4 | Secrets delivery mechanism | **[SUP-04 Rev 1](https://github.com/javatask/specification-enhancements/blob/secret-delivery/proposals/secret-delivery/sup-04-secret-delivery.md)** — Margo Secrets Service (MSS) *role* with KV-v2-profiled retrieval contract; **OpenBao named reference implementation** (server + agent), `systemd-creds` TPM sealing on device; sealed-parameter (SOPS+age) as informative air-gap profile | Submit SUP-04 as a draft PR upstream; MPL 2.0 clearance via IP Counsel before any product commitment; validate WFM→OpenBao policy-sync glue (least-privilege-by-manifest is NOT native OpenBao behavior); **primary AuthN binding transitively depends on PR #84 (draft, not ours to advance) — default GA1 evidence to the PR1 RFC 9421 fallback binding SUP-04 already specifies** |
| PD-5 | OCI registry credential distribution | **WG-PROPOSAL-05** — typed `registry-credential.v1` over the SUP-04 channel; `registryAuthRef` in deployments; pull-scope only | **This document does not exist yet — author it as a standalone SUP before submission.** Submit alongside SUP-04 (hard dependency, per SUP-04's own text); validate against authenticated Zot in S4/GT-10 once authored |

---

## 8. Training Curriculum — "Compose Coalition Onboarding Course"

**`[REVIEWED]`** Curriculum content unchanged; two module updates below reflect the ratification correction so the course doesn't teach the stale framing.

Goal: any new vendor entering the Compose interoperability group can go from zero to executing GT-1…GT-8. Built on javatask.dev; each module lists **Reuse / Update / New** status per source.

### Module 0 — Orientation: Why Margo, why open edge
| Article | Status |
|---|---|
| `software-defined-edge-part-2-open-by-standard-margo` | Reuse |
| `what-the-margo-community-learned-by-doing` | Reuse |
| `everyone-has-only-one-container` | Reuse (context) |

### Module 1 — Reading the Standard (architecture, pull model, WFM Client)
| Article | Status |
|---|---|
| `margo-reading-the-standard-part-1-what-margo-specifies` | **Update** — GA1 status, ratified vs proposed map, using PR-number citations per §6.3 item 4 recommendation |
| `margo-reading-the-standard-part-2-the-pull-model` | **Update** — ETag/304 detail, bundle vs individual YAML, status-state table |
| `margo-reading-the-standard-part-3-the-application-package` | **Update** — align to compose.v1 (PR #68) outcome (packageLocation deprecation, media types) |
| `margo-reading-the-standard-part-4-the-wfm-client` | **Update** — reconciliation loop mapped to SM-A/SM-D of this doc |

### Module 2 — Packaging the Compose Way (SM-B; feeds stream S1)
| Article | Status |
|---|---|
| `the-helm-way-margo-oci-publishing-pattern` | Reuse |
| `the-helm-way-field-tested` | Reuse |
| `packaging-the-industrial-edge-part-1…part-5` | Reuse — part 4 ("fixing compose") is the S1 core reading |
| **New:** "Compose Archive validation & the R1 entry gate" — walkthrough of structure rules, `oras push`, and why `docker compose publish` fails | **New** |

### Module 3 — Signing & Provenance (SM-B Signed; stream S2)
| Article | Status |
|---|---|
| `oci-substrate-part-1-what-the-registry-already-knows` / `part-3-provenance-is-a-byproduct` | Reuse (supplementary) |
| **New:** "Signing Margo artifacts with Notation: trust policies, trust stores, and verification on device" — now grounded directly in **[SUP-03](https://github.com/javatask/specification-enhancements/blob/sup-03-oci-signature/proposals/oci-signature/sup-03-oci-signature.md)** and its [implementation guide](https://github.com/javatask/specification-enhancements/blob/sup-03-oci-signature/proposals/oci-signature/sup-03-oci-signature-guide.md) rather than an informal pin; cover the CNCF Notary Project adoption-by-reference and the path to upstream submission | **New** |

### Module 4 — Identity: RFC 9421 today, MIAF/SPIFFE next (stream S3)
| Article | Status |
|---|---|
| `zero-trust-for-ot-iec-62443-pki-machine-identity` | **Update** — extend with Margo Trust Domain framing |
| **New:** "MIAF explained: SPIFFE IDs, SVIDs, Trust Bundles for Margo" — **`[REVIEWED]`** rewrite as a PR #38 (merged, role/authz framework) vs. PR #84 (draft, credential provisioning/SVID mechanics) delta table, replacing the original single "PR1↔PR2 unratified" framing that this review corrected | **New** |

### Module 5 — The Device Side (SM-A/SM-D; stream S4)
| Article | Status |
|---|---|
| `intro-into-podman-quadlet-part-1…part-3` | Reuse (implementation reference; Compose remains the contract) |
| `why-quadlet-is-different-part-2 / part-3` | **Update** — both still WIP; finish before course launch or drop from required reading |
| `intro-into-podman-quadlet-part-4-a-margo-profile-proposal` + `declarative-without-elasticity-tax-margo-quadlets` | Optional annex only — `quadlet.v1` (PR #69) **still open, unratified**, dashed |
| **New:** "Workload lifecycle E2E: install, update, rollback, delete, residue-zero" — narrative form of SM-D + GT-2/3/4 | **New** |
| **New:** "Secrets on the edge, done honestly: SUP-04, TPM sealing, and why `file` driver isn't encryption" — secretRef flow, `systemd-creds`, rotation, residue; link directly to [SUP-04](https://github.com/javatask/specification-enhancements/blob/secret-delivery/proposals/secret-delivery/sup-04-secret-delivery.md) | **New** |
| **New:** "Pulling from private registries: WG-PROPOSAL-05 registry credentials end-to-end" — `registryAuthRef`, auth.json hygiene, failure semantics, why auth never bypasses Notation verification. **`[REVIEWED]`** Flag prominently that WG-PROPOSAL-05 is not yet authored — this module cannot ship until the SUP exists | **New** |

### Module 6 — Observability (stream S5)
| Article | Status |
|---|---|
| **New:** "OTEL on constrained Margo devices: OCB custom builds, GOMEMLIMIT, and what every lifecycle transition must emit" | **New** |
| `agentic-observability-langfuse-arize-production` | Optional (adjacent) |

### Module 7 — Capstone: Running the Interop Streams
| Article | Status |
|---|---|
| **New:** "The Compose Coalition test-runner handbook" — GT-1…GT-8 scripts, evidence collection, pass/fail criteria, how to file results | **New** |
| **New:** "Negative testing: tamper, offline, skew, concurrency" — the §6.3 gap list as lab exercises | **New** |

### Curriculum summary
- **Reuse as-is:** 13 articles · **Update:** 7 articles (4× Reading-the-Standard, 2× WIP Quadlet parts, 1× zero-trust) · **New:** 9 articles (incl. SUP-04 secrets and WG-PROPOSAL-05 registry credentials, the latter blocked on authoring).
- **Delivery format (PINNED): javatask.dev article series + companion labs repo.** Articles carry theory (Modules 0–6); the labs repo carries executable material — GT-1…GT-10 scripts, residue-audit script (extended: secrets + auth.json entries), Notation trust-policy templates (per SUP-03), MIAF demo Trust Domain (root CA + SVID provisioning per PR #84's draft mechanics), a mock Secrets endpoint implementing SUP-04/WG-PROPOSAL-05 (for vendors testing device-side conformance before their WFM partner is ready), an authenticated Zot compose stack for GT-10, and a compose-archive validator implementing the §2 structure gates. Module 7 lives primarily in the repo; each lab README links back to its article.
- Exit criterion per module = ability to execute the mapped stream; course completion = vendor executes GT-1 end-to-end against a reference counterpart.

---

## Reviewer's note

This review found the original document's engineering instincts sound — it correctly identified that *something* about MIAF's mTLS/SVID transport is unratified and correctly hedged S3/GT-9/GT-10 results as SUP-evidence rather than conformance. The correction is precision, not reversal: MIAF is two PRs, not one, and only one of them (#84, credential provisioning) is still draft. The Helm Way, The OCI Way, and `compose.v1` were already correctly described as ratified. SUP-03 and SUP-04 are real, substantive drafts on the `javatask/specification-enhancements` fork — link to them directly rather than summarizing, since summaries are exactly what caused the PR #38/#84 conflation in the first place. WG-PROPOSAL-05 is the one clear gap: it is cited four times across this document as if it were a document, and it does not yet exist.

*Reviewed by the Margo WG Chair role against `e2etest/GROUND-TRUTH.md`, verified via `gh` CLI against `github.com/margo/specification-enhancements`, 2026-08-01. Original source: `margo-e2e-state-machines-interop-and-curriculum(1).md`.*
