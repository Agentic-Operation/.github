# CR-AO-ORG-003 — Organization-Wide Integration of the Agentic Operations Trust Model

| Field | Value |
|---|---|
| Change ID | CR-AO-ORG-003 |
| Title | Integrate the Agentic Operations Trust Model across the organization: canonical document, profile section, figures and per-repository trust-model alignment |
| Version | 0.1.0 |
| Status | Accepted |
| Change class | Organization documentation and assurance governance |
| Owning organization | Agentic-Operation |
| Target repositories | `.github`, `agent-profile-management`, `agent-bootstrap-management`, `agent-discovery-card`, `agent-registry`, `model-authority`, `agent-rollout-controller`, `agent-orchestrator`, `tool-mcp-manager`, `agent-conformance`, `agent-standard-docs` |
| Controlling baseline | [AO-CBC-001 — Conceptual Baseline and Cross-Programme Boundary Contract](../architecture/AO-CBC-001-conceptual-baseline.md) |
| Related documents | [AO-TM-001 — Agentic Operations Trust Model](../docs/assurance/AO-TM-001-agentic-operations-trust-model.md), [AO-OAR-001](../docs/assurance/AO-OAR-001-operational-assurance-review.md) finding OAR-05 |
| Source document | *Agentic Operations Trust Model* v1.0.0 (2026-09-24, Emmanuel A. Otchere) with its accompanying model synthesis |
| Target artefacts | `docs/assurance/AO-TM-001-agentic-operations-trust-model.md`, `profile/README.md`, `profile/assets/trust-model-figure-1.png`, `profile/assets/trust-model-figure-2.png`, per-repository `README.md`, per-repository `CHANGELOG.md` |

## 1. Change summary

This change establishes the **Agentic Operations Trust Model** as the cross-cutting assurance model of the organization and integrates it across the estate:

- **`.github`**: imports the source document v1.0.0 as [AO-TM-001](../docs/assurance/AO-TM-001-agentic-operations-trust-model.md) under `docs/assurance/`, adds two source diagrams (`profile/assets/trust-model-figure-1.png`, `trust-model-figure-2.png`), adds a *The Agentic Operations Trust Model* section to the organization profile (with Figures 6–7 continuing the profile's figure numbering), a trust-model routing row in the documentation and authority map, and cross-links from the assurance and autonomy sections.
- **Ten repositories**: each `README.md` gains a short *Trust model alignment* section mapping the repository to the five trust assurance domain aspects, stating the binding invariant(s), and linking to the org-level definition. `agent-profile-management` embeds Figure 6 (delegation assertion); `agent-orchestrator` embeds Figure 7 (trust decision loop) by reference to the canonical PNGs in `.github`.
- **Changelogs**: each touched repository (except `.github`, which records change requests directly) gains an `[Unreleased]` changelog entry referencing this change request.

## 2. Problem and rationale

Finding **OAR-05** of AO-OAR-001 records that *"enterprise trust and human-agent authority need a coherent organizational policy layer around the AOP enforcement model"*. The source document provides exactly that layer — trust semantics (identity, authority, capability, contextual trust decision, execution permit), a continuous decision loop, six invariants, and technical foundations — without duplicating AOP normative clauses: it composes around enforcement (PDP/PEP separation, fail-closed containment) rather than redefining it.

Without integration, the model exists only outside the organization's repositories, and the individual repositories make security-adjacent claims (integrity verification, scopes, rollback, conformance gates) without a shared trust vocabulary. Integrating the model gives every repository an explicit position in a common assurance frame, and gives readers a single authoritative definition.

## 3. Scope and target artefacts

- `docs/assurance/AO-TM-001-agentic-operations-trust-model.md` (`.github`): full markdown import of source v1.0.0 — executive summary, trust model primitives, the three layers (identity / authorization / trust decision), five assurance domain aspects, the trust decision loop with the five trust objects, six invariants with the operational rule, technical foundations, the IG1496 and Zero-trust-agents mappings, governance and accountability roles, terminology, document history and references. Figure captions note the design-time vs runtime distinction per the accompanying synthesis. This document is orientation and definition; it does not modify any normative specification.
- `profile/README.md` (`.github`): new `## The Agentic Operations Trust Model` section between *Reference architecture* and *Repository map*; one routing row in the authority map; cross-link sentences in the assurance and autonomy sections.
- `profile/assets/trust-model-figure-{1,2}.png` (`.github`): the two source diagrams, single-homed here; other repositories reference them via raw URLs.
- Per-repository `README.md`: one `## Trust model alignment` section (≤ ~15 lines) with the repository's assurance-domain mapping and invariant; no other content changes.
- Per-repository `CHANGELOG.md`: one `[Unreleased]` entry referencing this change request.
- Not in scope: normative specification text, schemas, API definitions, validators, service code, the published site (`Agentic-Operation.github.io`), and AO-OAR-001 (referenced, not edited).

## 4. Repository-to-assurance-domain mapping

| Repository | Assurance domain aspect(s) | Binding invariant(s) |
|---|---|---|
| `agent-profile-management` (Spec-443) | Authority and Delegation; Identity and Provenance | Explicit Accountability; Least Authority |
| `agent-bootstrap-management` (Spec-444) | Identity and Provenance; Capability and Policy | Bounded Lifetime |
| `agent-discovery-card` (Spec-445) | Identity and Provenance | Explicit Accountability |
| `agent-registry` | Identity and Provenance | Contextual Authorization (discovery is not authorization) |
| `agent-orchestrator` | Authority and Delegation | Monotonic Delegation |
| `tool-mcp-manager` | Capability and Policy | Least Authority |
| `model-authority` | Capability and Policy; Identity and Provenance | Bounded Lifetime (dependency change invalidates inherited trust) |
| `agent-rollout-controller` | Intervention and Containment | Fail Closed Under Uncertainty |
| `agent-conformance` | Context, Evidence and Evaluation | Explicit Accountability |
| `agent-standard-docs` | Cross-cutting publication surface | — |

## 5. Acceptance criteria

- AO-TM-001 exists under `docs/assurance/` with the OAR-05 linkage stated, and both figures render from `profile/assets/` in the organization profile.
- Every touched repository's README carries the trust-model alignment section with correct domain mapping and working links to the org-level section and AO-TM-001.
- No normative artefact (spec text, schema, API, validator, service implementation) is modified.
- Existing CI in the touched repositories passes.
- The published documentation site is unchanged.

## 6. Out of scope

- A dedicated trust-model page in `agent-standard-docs` or on the published site (possible follow-up).
- Telecom-change-specific extensions (simulation gate, change decision envelope) beyond the summary already recorded in AO-TM-001 §9.1.
- The AOP programme's repositories: this change references AOP as the enforcement authority and does not alter it.

## 7. Implementation record

Implemented on 2026-11-29. Each repository lands through its own pull request referencing this change request; the `.github` pull request merges first so that raw-image references from the other repositories resolve.
