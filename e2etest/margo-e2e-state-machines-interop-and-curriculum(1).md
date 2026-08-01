# Margo Compose-Path E2E State Machines, Interop Test Slicing & Training Curriculum

| Field | Value |
|---|---|
| Date | 2026-08-01 |
| Register | Engineer/architect |
| Scope | GA1 Compose interoperability test group ("Compose Coalition") — compose-only path |
| Status | Draft for review — open decisions listed in §7 |

## 0. Scope & Assumptions

Stated assumptions (correct me on any):

1. **Compose-only path.** `compose.v1` (TWG-ratified) is the sole component type under test. `quadlet.v1` (Belden-proposed via WG-PROPOSAL-02, **not ratified**) appears only as an optional curriculum annex, dashed.
2. **Publishing per The Helm Way** (WG-PROPOSAL-00/-01): OCI registry, `oras push`, `repository` + `revision`, Margo media types, OCI digest integrity. `docker compose publish` output is an R1 entry failure.
3. **Identity baseline (PINNED): MIAF PR2 mTLS/X.509-SVID is the test target.** ⚠ Honest flag: PR2 is an unratified SUP that inverts the ratified PR1 transport (RFC 9421 HTTP Message Signatures, pull-based HTTPS REST). Consequence: GA1 results on S3 are **interop evidence for the SUP**, not conformance claims against the ratified spec — every report must carry this caveat until TWG ratification. PR1 RFC 9421 remains the fallback path if ratification slips past GA1.
4. **Signing (PINNED): Notation (Notary v2) is the S2 profile.** ⚠ Honest flag: the spec's informative example names cosign, and WG-PROPOSAL-00 defers signing policy entirely; pinning Notation is a **coalition-local profile decision** that needs a follow-up signing SUP to become normative. Notation signatures attach via the OCI 1.1 Referrers API — Zot's referrers support must be validated as an S2 precondition.
5. Device role: **Standalone Device** (Compose orchestration), single WFM per device.
6. **Secrets delivery is in scope** per **WG-PROPOSAL-04 Rev 1** (Margo Secrets Service role, KV-v2-profiled retrieval, OpenBao reference implementation, `systemd-creds`/TPM sealing) and **WG-PROPOSAL-05** (registry credentials over the same channel). ⚠ Both are coalition drafts, pre-submission and unratified — dashed in all visuals; transitively dependent on MIAF PR2, with the PR1 RFC 9421 fallback binding specified. Tested via GT-9/GT-10.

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

**Key invariants**
- D-INV-1: Device never applies an update whose artifact digest fails verification — current workloads remain unchanged (spec §4.2.3.3 step 3).
- D-INV-2: Degraded (offline) never stops running workloads.
- D-INV-3: Capability changes trigger re-reporting; WFM must not target incompatible workloads.
- D-INV-4: Decommission ends with **residue zero** (see SM-D) and identity revocation.

---

## 2. SM-B — App Packaging State Machine (`compose.v1`, The Helm Way)

Vendor-side pipeline from authored Compose to discoverable catalog entry.

```mermaid
stateDiagram-v2
    [*] --> Authored
    Authored --> Validated : structure gates pass
    Authored --> Rejected : abs paths / traversal /\nsetuid bits / multi-top-dir / bad compose.yaml
    Validated --> Archived : tar.gz — single top-level dir\n== component name
    Archived --> Pushed : oras push\nartifactType compose.v1+json\nlayer mediaType compose.v1.tar.gzip
    Archived --> Rejected : docker compose publish\n(incompatible artifactType,\nmulti-layer-per-file) — R1 entry failure
    Pushed --> Signed : notation sign (Notary v2)\nvia OCI Referrers API\n(⚠ coalition-pinned, not yet normative)
    Pushed --> Described : signing optional in spec today
    Signed --> Described : ApplicationDescription\nrepository=oci:// + revision=SemVer\n(no leading v, + → _)
    Described --> Published : WFM catalog import /\nApp Store listing
    Published --> Referenced : used in ApplicationDeployment
    Published --> Deprecated : new revision supersedes
    Deprecated --> Yanked : registry delete / revocation
    Referenced --> Deprecated
    Yanked --> [*]
```

**Key invariants**
- P-INV-1: `revision` is SemVer 2.0, no leading `v`, `+` replaced by `_` in OCI tags.
- P-INV-2: One archive = one manifest = one digest; digest is the sole integrity anchor (no extra hash field).
- P-INV-3: A yanked revision must fail cleanly at pull time on devices, never half-install.

---

## 3. SM-C — WFM (Fleet Manager) State Machine

Per-deployment view on the manager side; the ETag is the synchronization primitive.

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

**Key invariants**
- W-INV-1: Rollback is not a special verb — it is a new desired state pointing at revision N-1 (declarative model; no atomic-rollback claim).
- W-INV-2: All served artifacts are immutable, digest-referenced; the WFM must never mutate a published bundle in place.
- W-INV-3: Fleet convergence is derived exclusively from Deployment Status reports, never assumed.

---

## 4. SM-D — Workload Lifecycle on Device (superset of spec status states)

Spec-visible states (Deployment Status API): **Pending · Installing · Installed · Removing · Removed · Failed**. The internal expansion below is what actually has to be tested; brackets show which spec state each internal state reports as.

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

**Key invariants**
- L-INV-1: A failed update leaves either revision N running or a clean, reported `Failed` — never a half-applied state (no atomic rollback claim; recovery is explicit).
- L-INV-2: Container/workload identity keys on **unit name**, never container ID.
- L-INV-3: `Removed` implies residue zero: no orphan volumes, networks, images (subject to shared-image GC policy), unit files, env/param files, or secrets.
- L-INV-4: Restart idempotency (`--replace`) and `StopTimeout=` placement in `[Container]` are conformance-visible on Quadlet-based implementations.

---

## 5. Identity Overlay — MIAF (applies to SM-A and every API arrow)

> ⚠ **Maturity flag:** MIAF PR2 is a SUP under review, **not ratified**, and is the **pinned test target** for this program (§0.3). It replaces PR1's RFC 9421 HTTP Message Signatures with mTLS using X.509-SVIDs, drops `{clientId}` from URL paths, and removes PR1 onboarding/certificate endpoints — inverting the ratified PR1 transport. All S3 results are SUP-validation evidence, dashed until ratification; PR1 RFC 9421 is the documented fallback.

```mermaid
stateDiagram-v2
    [*] --> Unprovisioned
    Unprovisioned --> Bootstrapped : PR2 baseline —\noperator pre-provisions SVID\n(spiffe://<td>/margo/…)
    Bootstrapped --> Active : Trust Bundle retrieved &\nvalidated (Initial Trust Bootstrap)
    Active --> Rotating : before SVID expiry
    Rotating --> Active : new SVID installed
    Active --> Expired : rotation missed
    Active --> Revoked : Operator Revocation Playbook
    Expired --> Bootstrapped : re-provision
    Revoked --> [*]
```

Identity test hooks: SVID expiry **mid-deployment**, Trust Bundle refresh failure, cross-Trust-Domain rejection, inspection-proxy MITM rejection, ES256/PS256 algorithm matrix (verifiers must accept both).

---

## 6. E2E Interop Test Slicing

### 6.1 Stream ownership of transitions (maps to the five GA1 streams)

| Stream | State-machine coverage | Core assertions |
|---|---|---|
| **S1 — OCI Way** | SM-B Authored→Published | Media types exact-match; archive structure gates; `oras push` round-trip; `docker compose publish` artifact **rejected**; revision/tag rules |
| **S2 — Artifact Signatures** | SM-B Signed; SM-D SignatureVerify | Notation sign→verify across vendors (trust policy exchange); Zot Referrers API precondition; unsigned policy behavior; tampered blob rejected; cert rotation |
| **S3 — MIAF Identity** | Overlay §5; every API call in SM-A/C | mTLS X.509-SVID auth matrix (MIAF PR2 target — SUP evidence, not conformance); ES256+PS256 verifier matrix; SVID rotation, revocation, cross-domain rejection; PR1 RFC 9421 fallback slice |
| **S4 — Lifecycle & Residue** | SM-C, SM-D end-to-end; WG-P-04/-05 delivery paths | Status-state sequence conformance; update; rollback-as-desired-state; delete → residue-zero audit script (now incl. secrets + registry auth entries); secret rotation without workload loss; credential rotation without restart |
| **S5 — Monitoring & Observability** | Cross-cutting | Every SM-D transition emits a correlatable signal; OTEL collector present with **explicit memory budget** (OCB build, `GOMEMLIMIT`) on constrained devices |

### 6.2 Golden threads (cross-stream E2E scenarios — the actual PlugFest scripts)

| ID | Thread | Path through the machines | Pass criterion |
|---|---|---|---|
| GT-1 | Fresh install, happy path | SM-B publish → SM-C compose+publish → SM-A sync → SM-D → Installed | Vendor A app + Vendor B WFM + Vendor C device converge; status sequence Pending→Installing→Installed observed |
| GT-2 | Update N→N+1 | New revision through full loop | Running workload replaced; no orphan units; correct status sequence |
| GT-3 | Rollback | Failed update → WFM republishes N-1 | Device converges on N-1; `Failed` was reported with error code; no half-state |
| GT-4 | Delete + residue-zero | Removal published → ResidueCleanup | Audit script finds zero residue (units, containers, volumes, networks, images per policy, params, secrets) |
| GT-5 | Tamper rejection | Digest mismatch; bad signature; wrong mediaType | Halt + `Failed` report; **current workloads untouched** (D-INV-1) |
| GT-6 | Offline resilience | Degraded during and after install | Workloads keep running; sync resumes; ETag/304 behavior correct |
| GT-7 | Identity lifecycle | SVID/cert rotation mid-fleet; revocation | Rotated device continues; revoked device rejected on next poll; no workload disruption from rotation |
| GT-8 | Caching & retrieval modes | Bundle archive vs individual YAMLs; If-None-Match | Identical convergence result both retrieval paths; 304 honored |
| GT-9 | Secret delivery (WG-P-04) | `kind: secret` param → Secrets endpoint fetch over mTLS → sealed at rest → injected → rotated → destroyed on removal | Value absent from manifest/YAML/params/logs/status; TPM-sealed (or FDE+declared); rotation re-injects; removal leaves zero secret residue |
| GT-10 | Private registry pull (WG-P-05) | `registryAuthRef` → typed credential fetch → auth.json (0600) → archive + image pull from authenticated Zot → removal cleans auth entries | Pull succeeds only with credential; 401 without → Halt + `REGISTRY_AUTH_REJECTED`, workloads untouched; valid credential does NOT bypass Notation verification; last-workload removal purges auth entry |

### 6.3 Gap check — what the original list missed

Your list (compose path, Helm Way, signatures, MIAF, OTEL, update/rollback/deletion) omits these lifecycle-relevant areas — recommend adding each to a stream:

1. **Parametrization** — `margo-params.env` delivery + `Target.pointer` resolution (Helm Way element 5). → S1/S4.
2. **Device capability reporting & workload–device matching** — mis-targeting is a real interop failure class. → S4.
3. **ETag / If-None-Match caching + bundle-vs-individual retrieval** — spec-mandated, easy to get wrong. → S4 (GT-8).
4. **apiVersion evolution / version skew** (WG-PROPOSAL-03 territory) — old device vs new WFM manifest and vice versa. → S1.
5. **Concurrency:** manifest updated *while* an install is in flight — serialization behavior. → S4.
6. **Secrets in workloads** — ✅ **addressed by WG-PROPOSAL-04** (secretRef + Secrets endpoint over MIAF mTLS, TPM/`systemd-creds` sealing, FDE fallback with `secretsAtRest` capability declaration, secrets in residue-zero). Tested via GT-9. Standing caveat: Podman `file` driver alone is never at-rest protection.
6a. **Device→registry authentication** — ✅ **addressed by WG-PROPOSAL-05** (typed `registry-credential.v1` payload over the WG-P-04 channel, `registryAuthRef`, least-privilege by manifest, pull-scope only, auth entries in residue-zero). Tested via GT-10. Note: this was an *unlisted* gap — the spec is entirely silent on registry auth today.
7. **Air-gap path** — OCI Layout / pre-staged images, no registry polling. → S1 optional slice.
8. **Registry unavailability / retry-backoff semantics.** → S1/S4.
9. **Clock skew** — signature and SVID validity windows on devices without NTP. → S2/S3.
10. **Status error-code conformance** — machine-readable error codes, not just states. → S4/S5.
11. **Decommission / re-onboard** — full device offboarding incl. identity revocation and wipe. → S3/S4.
12. **Shared-image GC policy after rollback** — when is image N safe to delete. → S4.

---

## 7. Pinned Decisions (2026-08-01)

| # | Decision | Resolution | Follow-up action |
|---|---|---|---|
| PD-1 | Signature tooling profile for S2 | **Notation (Notary v2)** | Draft coalition signing SUP; validate Zot OCI 1.1 Referrers API support; define trust-policy/trust-store exchange format between vendors. ⚠ Deviates from spec's cosign example — flag in all S2 reports |
| PD-2 | Identity baseline for GA1 testing | **MIAF PR2 mTLS as target** | All S3 reports caveated as SUP-validation evidence (unratified); maintain PR1 RFC 9421 fallback slice; track MIAF ratification at TWG |
| PD-3 | Residue-zero definition for images | Open — recommend policy-driven retention (rollback window), window declared per test | Confirm at stream S4 kickoff |
| PD-4 | Secrets delivery mechanism | **WG-PROPOSAL-04 Rev 1** — Margo Secrets Service (MSS) *role* with KV-v2-profiled retrieval contract; **OpenBao named reference implementation** (server + agent), `systemd-creds` TPM sealing on device; sealed-parameter (SOPS+age) as informative air-gap profile | Submit SUP; MPL 2.0 clearance via IP Counsel; validate WFM→OpenBao policy-sync glue (least-privilege-by-manifest is NOT native OpenBao behavior); ⚠ transitively depends on unratified MIAF PR2 (PR1 RFC 9421 fallback binding specified) |
| PD-5 | OCI registry credential distribution | **WG-PROPOSAL-05** — typed `registry-credential.v1` over the WG-P-04 channel; `registryAuthRef` in deployments; pull-scope only | Submit SUP alongside WG-P-04 (hard dependency); validate against authenticated Zot in S4/GT-10 |

---

## 8. Training Curriculum — "Compose Coalition Onboarding Course"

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
| `margo-reading-the-standard-part-1-what-margo-specifies` | **Update** — GA1 status, ratified vs proposed map |
| `margo-reading-the-standard-part-2-the-pull-model` | **Update** — ETag/304 detail, bundle vs individual YAML, status-state table |
| `margo-reading-the-standard-part-3-the-application-package` | **Update** — align to WG-PROPOSAL-01 outcome (packageLocation deprecation, media types) |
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
| **New:** "Signing Margo artifacts with Notation: trust policies, trust stores, and verification on device" — incl. why the coalition pinned Notation and the path to a normative signing SUP | **New** |

### Module 4 — Identity: RFC 9421 today, MIAF/SPIFFE next (stream S3)
| Article | Status |
|---|---|
| `zero-trust-for-ot-iec-62443-pki-machine-identity` | **Update** — extend with Margo Trust Domain framing |
| **New:** "MIAF explained: SPIFFE IDs, SVIDs, Trust Bundles for Margo" — with the PR1↔PR2 delta table and unratified flag | **New** |

### Module 5 — The Device Side (SM-A/SM-D; stream S4)
| Article | Status |
|---|---|
| `intro-into-podman-quadlet-part-1…part-3` | Reuse (implementation reference; Compose remains the contract) |
| `why-quadlet-is-different-part-2 / part-3` | **Update** — both still WIP; finish before course launch or drop from required reading |
| `intro-into-podman-quadlet-part-4-a-margo-profile-proposal` + `declarative-without-elasticity-tax-margo-quadlets` | Optional annex only — `quadlet.v1` **unratified**, dashed |
| **New:** "Workload lifecycle E2E: install, update, rollback, delete, residue-zero" — narrative form of SM-D + GT-2/3/4 | **New** |
| **New:** "Secrets on the edge, done honestly: WG-PROPOSAL-04, TPM sealing, and why `file` driver isn't encryption" — secretRef flow, `systemd-creds`, rotation, residue | **New** |
| **New:** "Pulling from private registries: WG-PROPOSAL-05 registry credentials end-to-end" — `registryAuthRef`, auth.json hygiene, failure semantics, why auth never bypasses Notation verification | **New** |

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
- **Reuse as-is:** 13 articles · **Update:** 7 articles (4× Reading-the-Standard, 2× WIP Quadlet parts, 1× zero-trust) · **New:** 9 articles (incl. WG-P-04 secrets and WG-P-05 registry credentials).
- **Delivery format (PINNED): javatask.dev article series + companion labs repo.** Articles carry theory (Modules 0–6); the labs repo carries executable material — GT-1…GT-10 scripts, residue-audit script (extended: secrets + auth.json entries), Notation trust-policy templates, MIAF demo Trust Domain (root CA + SVID provisioning, building on the existing SME-grade artifact bundle), a mock Secrets endpoint implementing WG-P-04/-05 (for vendors testing device-side conformance before their WFM partner is ready), an authenticated Zot compose stack for GT-10, and a compose-archive validator implementing the §2 structure gates. Module 7 lives primarily in the repo; each lab README links back to its article.
- Exit criterion per module = ability to execute the mapped stream; course completion = vendor executes GT-1 end-to-end against a reference counterpart.

---

*Prepared for the Margo GA1 Compose interoperability program. `quadlet.v1` content flagged unratified throughout. Sources: MARGO-SPEC (PR1), WG-PROPOSAL-00/-01/-02/-03, MIAF PR2 SUP (unratified), javatask.dev article inventory (2026-08-01).*
