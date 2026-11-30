# Agentic Operations Trust Model
*AO-TM-001*

| Field | Value |
|---|---|
| Document ID | AO-TM-001 |
| Title | Agentic Operations Trust Model — the trust semantics and continuous decision loop for accountable agentic operations |
| Version | 1.1.0-draft |
| Status | Draft — restructured edition. Normative for this organization upon acceptance. Answers OAR-05 of AO-OAR-001. |
| Source document | *Agentic Operations Trust Model* v1.0.0, 2026-09-24, author Emmanuel A. Otchere (exported 2026-11-23; imported 2026-11-29; restructured 2026-11-30) |
| Classification | Trust model definition and orientation for this organization. It composes with, and does not redefine, AOP programme normative clauses. |
| Owning organization | Agentic-Operation |
| Repository | `.github` |
| Controlling baseline | [AO-CBC-001 — Conceptual Baseline and Cross-Programme Boundary Contract](../architecture/AO-CBC-001-conceptual-baseline.md) |
| Related assurance document | [AO-OAR-001 — Operational Assurance Review](AO-OAR-001-operational-assurance-review.md), section 6 and finding OAR-05 |
| Related change record | [CR-AO-ORG-003 — Trust model integration across the organization](../../change-requests/CR-AO-ORG-003-trust-model-integration.md) |
| Related programme | [Agentic Operating Procedure](https://github.com/agentic-operating-procedure), [Technehub Lab](https://github.com/technehub-labs) |

## Conformance language

The key words **MUST**, **MUST NOT**, **SHOULD**, and **MAY** in this document are to be interpreted as described in RFC 2119. Statements of fact about the model (definitions, mappings, examples) are descriptive; statements using conformance keywords are requirements on implementations of the model. Where this document says an actor or platform "must" do something without the conformance keyword, the sentence is a definition of the model's semantics rather than a requirement.

## Document map

This document has two axes. **Section 4** defines what trust *is* in agentic operations and how it is expressed as a grant. **Sections 5–8** define how that trust is operationalized: the five assurance domains (Section 5), the five trust objects (Section 6), the runtime decision loop (Section 7), and the six invariants plus operational rule that every consequential action MUST satisfy (Section 8). Sections 9–11 cover technical foundations, validation against industry practice, and governance.

## 1. Purpose and scope

This document is the organization-level home of the **Agentic Operations Trust Model**: the trust semantics and the continuous decision loop that govern every consequential action performed by human and non-human actors operating under this organization's contracts and services.

The model answers finding **OAR-05** of [AO-OAR-001](AO-OAR-001-operational-assurance-review.md): *"Enterprise trust and human-agent authority need a coherent organizational policy layer around the AOP enforcement model."* It defines that policy layer at the level of trust semantics.

**Scope boundary.** This model deliberately does **not** duplicate, copy or redefine AOP normative clauses. The AOP programme owns the enforcement architecture (authority checks, fail-closed enforcement, scoped credentials, append-only audit). This model defines how identity, authority, capability, evidence and containment **compose around** such enforcement. Out of scope: enterprise identity infrastructure, authentication protocols, AI risk management frameworks, and supply chain security, all of which this model references but does not specify.

The central position of the model:

> **Trust is not a permanent property of an agent. It is a contextual, time-bounded, evidence-dependent, and revocable decision about whether a particular action should be permitted now.**

A second, equally important distinction runs through the whole document:

> **Autonomy level is not trust level.** An organization can have a high degree of operational autonomy while still having immature agent governance. Conversely, an organization can have strong agent governance controls while operating only at a lower autonomy level.

## 2. Executive summary

Agentic Operations is the operating model by which an enterprise deploys AI agents as accountable actors within its business processes, with bounded authority to interpret context, make decisions, and execute actions. It is not automation, not orchestration, and not AI-assisted work. The human shifts from operator to author of policies and constraints, and from per-decision approver to policy-setter and exception-handler.

That shift creates a new architectural requirement: an enterprise MUST NOT grant an agent authority merely because the agent is identifiable, authenticated, or technically capable. It must continuously establish whether the agent is acting for the right principal, under valid authority, within appropriate scope, using sufficient evidence, and in a context in which the action remains acceptable.

This model defines those conditions through **five assurance domains** (Section 5):

1. Identity and Provenance
2. Authority and Delegation
3. Capability and Policy
4. Context, Evidence and Evaluation
5. Intervention, Revocation and Containment

The domains are not a linear stack. They form a **continuous decision loop** (Section 7) around every consequential agent action, operating in two phases: standing authority established at design and delegation time (Section 4.3), and contextual authorization evaluated at runtime.

The model answers seven questions:

- **Q1.** Who or what is acting?
- **Q2.** On whose authority is it acting?
- **Q3.** What is it permitted to do?
- **Q4.** Is the proposed action appropriate in the current context?
- **Q5.** What evidence supports the decision?
- **Q6.** What happened as a result?
- **Q7.** How quickly can authority or execution be constrained when conditions change?

The objective is not an abstract trust score. It is a **machine-enforceable decision architecture** in which authority is explicit, bounded, attributable, observable and revocable. The model treats trust as a decision outcome, not as a permanent property of an agent.

## 3. Background: from execution to bounded authority

Enterprise operations are moving from systems that execute predefined procedures toward systems that can interpret context, select actions and coordinate across multiple services. This transition is occurring in environments where operational events already occur at machine speed.

Telecommunications networks provide a particularly clear example. A service degradation may simultaneously involve radio access, transport, core network functions, cloud infrastructure, customer services and contractual service obligations. A traditional operating model can distribute investigation across multiple specialist teams. An agentic operating model can instead distribute analysis and execution across specialized digital workers operating under explicit authority.

The architectural question is therefore not simply whether an agent can perform a task:

> **Under what conditions should an autonomous system be permitted to perform that task without a human making the individual decision?**

This question cannot be answered by identity alone. Each layer of assurance addresses a distinct failure mode:

- A known agent can be compromised.
- An authorized agent can operate outside its intended context.
- A valid capability can be used at the wrong time.
- A well engineered agent can act on defective evidence.
- A correct decision can produce an unacceptable operational outcome.

Agentic Operations therefore requires a trust architecture that connects identity, authority, authorization, context, evidence, outcome and intervention.

**Positioning.** The model is deliberately complementary to established security and risk-management disciplines. It does not replace enterprise identity, authorization, Zero Trust, AI risk management, software supply chain security, observability or operational governance. It defines how those disciplines compose around autonomous operational authority.

## 4. Foundations

### 4.1 Agentic Operations (AgenticOps)

Agentic Operations is the operation of enterprise systems through software agents that can interpret context, make decisions and execute actions with bounded independence. With reference to Technehub Lab **IG1579**: Agentic Operations is the operating model by which an enterprise designs, deploys, supervises, governs, and continuously improves AI agents as accountable actors within its business processes, driven by the domain model that constitutes the core engine and trusted foundation in pursuit of measurable business outcomes.

The human remains essential, but the human's role changes from repeated execution toward system-level governance.

The human establishes:

- objectives
- policies
- authority boundaries
- risk classes
- exception conditions
- escalation requirements
- accountability
- acceptable operating envelopes

The agent performs:

- perception
- correlation
- reasoning
- planning
- execution within authority
- verification
- escalation

The trust model connects the two.

### 4.2 The generic trust model

A **trust model** is the specification of who trusts whom, for what, on what evidence, for how long, and under what conditions that trust is rescinded.

It is not a security policy, an identity system, or an authentication mechanism. Those disciplines ground the implementations that instantiate a trust model; the model itself is a concrete contract one layer above them, answering: *"What does it mean for an entity in this system to be trusted, and what justifies that judgment?"*

#### 4.2.1 Core components

Every trust model, explicit or implicit, decomposes into the same seven primitives:

| Component | Question it answers |
|---|---|
| Trustor / Principal | Who is granting trust? |
| Trustee / Actor | Who or what is being trusted? |
| Scope | For which actions or capabilities? |
| Basis | On what evidence, credential, attestation, reputation or behavior? |
| Lifetime | How long does the assertion hold? |
| Revocation | How is trust rescinded when conditions change? |
| Propagation | Does trust extend transitively (A → B → C), and how is attenuation handled? |

A model that omits any of these components defaults implicitly, usually to "trust everything forever" or "trust nothing". Neither is useful in production.

The central assertion, stated precisely:

> **Principal P delegates capability C to workload W for scope S until time T, subject to evidence E, constraints K, and revocation conditions R.**

Formally, a trust grant is the tuple:

> `grant = ⟨P, C, W, S, T, E, K, R⟩`

| Field | Name | Elaborated by |
|---|---|---|
| `P` | Principal (trustor) | Domain 2 (Authority and Delegation); Invariant 8.4 (Explicit Accountability) |
| `C` | Capability | Domain 3 (Capability and Policy); Section 9.4 |
| `W` | Workload (trustee) | Domain 1 (Identity and Provenance); Section 9.1 |
| `S` | Scope | Invariant 8.1 (Least Authority); Section 8.3 delegation chain |
| `T` | Lifetime | Invariant 8.3 (Bounded Lifetime) |
| `E` | Required evidence | Domain 4; Section 9.6 evidence taxonomy |
| `K` | Constraints | Invariant 8.5 (Contextual Authorization) |
| `R` | Revocation conditions | Domain 5 (Intervention and Containment) |

![Figure 1 — The Agentic Operations Trust Model as a delegation assertion](../../profile/assets/trust-model-figure-1.png)

*Figure 1. The Agentic Operations Trust Model expressed as a delegation assertion between trustor and trustee. Read this as the **design-time and delegation-time contract**: it establishes *potential* authority. A token is a credential or capability artifact, not the accountable trustee, and the agent definition must be distinguished from the deployed workload instance receiving the grant. Every consequential action still requires contextual trust evaluation (Section 7) before execution.*

#### 4.2.2 Three layers to manage — trust, identity and authorization are different

A robust Agentic Operations architecture separates three propositions.

**Identity** asks: *Is this the actor it claims to be?*

**Authorization** asks: *Is this actor permitted to perform this action?*

**Trust decision** asks: *Given the actor, authority, context, evidence and current conditions, should the system permit the action now?*

These propositions are related but not interchangeable:

- An authenticated agent can be unauthorized.
- An authorized agent can be anomalous.
- An authorized and authenticated agent can still be acting on inadequate evidence.

The trust decision MUST therefore remain contextual. A frequent source of architectural failure is conflating these layers:

| Layer | Question | Failure mode if conflated |
|---|---|---|
| Identity trust | Is this entity who it claims to be? | Identity assertion is mistaken for behavioral trustworthiness |
| Capability / authorization trust | Is this entity permitted to do what it is asking to do? | A strong identity grants implicit permission |
| Behavioral / reputational trust | Given its observed track record, should we continue to extend trust? | One-time vetting gives lifetime trust |

#### 4.2.3 The fundamental tension

Every trust model sits somewhere on a spectrum it cannot escape:

- **Centralized assurance** — single root of trust, federated IdP. High consistency, single point of compromise.
- **Decentralized assurance** — web of trust, distributed consensus, reputation graphs. Resilient, but expensive to bootstrap and reconcile.

There is no fixed correct position. The right answer is a deliberate choice per trust relationship, made with eyes open to what is being sacrificed.

### 4.3 Two phases: standing authority and contextual authorization

The model operates in two phases, and keeping them distinct is essential to its soundness.

**Phase 1 — Standing authority (design-time and delegation-time).** Before any action is proposed, the organization establishes *potential* authority: workload identity, the delegation chain from accountable principal to agent, and bounded capabilities. This is the contract of Figure 1 and the grant tuple of Section 4.2.1. Standing authority answers Q1–Q3.

**Phase 2 — Contextual authorization (runtime).** When a consequential action is proposed, standing authority is *not sufficient*. The system evaluates the action against current context and evidence, issues a short-lived, action-bound permit or denial, and monitors the outcome. This is the decision loop of Figure 2 (Section 7). Contextual authorization answers Q4–Q7.

The most common architectural failure is to treat Phase 1 as complete authorization: conflating a valid capability, a standing delegation, or an Agent Card with approval of a specific consequential action. The five trust objects (Section 6) exist precisely to prevent this conflation, and the operational rule (Section 8.7) formalizes it.

## 5. The five trust assurance domains

The model consists of five assurance domain aspects and a decision loop that cross-cuts them, complementing the Technehub Lab Open Digital Architecture and supported frameworks in the AI&Data and Autonomous Networks missions.

Each domain answers specific questions from Section 2. Together they cover Q1–Q7; the loop of Section 7 binds them into a continuous cycle.

### 5.1 Domain 1: Identity and Provenance

**Answers Q1** (who or what is acting) and grounds **Q5** (evidence basis).

> **Who or what is acting, how was it established, and what is its operational provenance?**

Evidence may include workload identity, cryptographic credentials, software provenance, deployment identity, runtime attestation and environment attributes.

Build provenance and runtime attestation MUST remain distinct. Software supply chain frameworks such as SLSA establish evidence concerning how artifacts were produced. Runtime attestation addresses the execution environment. Neither, by itself, establishes that an agent will behave correctly.

### 5.2 Domain 2: Authority and Delegation

**Answers Q2** (on whose authority) and constrains **Q3**.

> **Who authorized the action, what authority was delegated, and what constraints apply?**

Delegation MUST preserve the identity of the acting agent. The architecture SHOULD prefer explicit delegation semantics over indistinguishable impersonation. Authority MUST narrow or remain bounded as it moves through an agent hierarchy.

### 5.3 Domain 3: Capability and Policy

**Answers Q3** (what is permitted).

> **What can the agent invoke, under which policies, and within what operational boundaries?**

A capability SHOULD be specific enough to express the actual permitted action rather than merely granting a broad role. A useful capability representation includes:

- actor
- action
- resource
- audience
- transaction or budget limit
- geographic or tenant boundary
- temporal validity
- required evidence
- risk class
- delegation reference
- policy context

Possession of a capability does not mean the action is permitted. It means the actor holds a **potential authority** that MUST still pass contextual policy evaluation (Domain 4).

### 5.4 Domain 4: Context, Evidence and Evaluation

**Answers Q4** (is the action appropriate now) and **Q5** (what evidence supports the decision), and grounds **Q6**.

> **What does the agent know, how current and relevant is that information, what confidence exists, and how will the outcome be evaluated?**

Evidence SHOULD span the four canonical classes of Section 9.6: identity evidence, authority evidence, decision evidence and outcome evidence, entering the loop ex-ante and ex-post as described in Section 7.2.

The objective is not necessarily to reduce all evidence to a single trust score. Instead, evidence SHOULD feed **explicit policy predicates and risk decisions**.

### 5.5 Domain 5: Intervention, Revocation and Containment

**Answers Q7** (how quickly can authority be constrained) and closes the loop on **Q6**.

> **How can the operation be stopped, authority withdrawn, impact contained, and the resulting state recovered?**

Containment SHOULD address:

- credential revocation
- capability invalidation
- workload isolation
- network restriction
- tool restriction
- transaction cancellation
- rollback
- compensating action
- human escalation

Revocation is one part of containment, not the entire containment mechanism.

## 6. The five trust objects

The five trust objects are the implementable core of the model. Conflating them is the most common architectural failure.

The essential rule:

> **Identity establishes who is acting; delegation establishes from whom authority originates; capability establishes what could be invoked; the trust decision establishes whether invocation is acceptable now; and the permit controls what can actually execute.**

| Object | Meaning | Typical lifetime | Phase (Section 4.3) |
|---|---|---|---|
| **Identity assertion** | The identified agent workload and environment instance | Workload/session lifetime | Standing |
| **Delegation grant** | An accountable principal delegates bounded authority to an actor | Longer-lived, but explicitly expirable and revocable | Standing |
| **Capability** | The actor potentially can invoke a constrained action on specified resources | Grant or environment lifetime | Standing |
| **Contextual trust decision** | Given current evidence, state, risk, behavior, and constraints, this action should be permitted, constrained, denied, or escalated | One decision context | Runtime |
| **Execution permit** | A short-lived authorization bound to the exact canonical action and approval | One action or execution attempt | Runtime |

This separation prevents a standing delegation or a valid Agent Card from being mistaken for approval of a specific consequential action.

## 7. The trust decision loop

The five domains operate as a continuous control loop. This loop is the central architectural construct of the model.

![Figure 2 — The AgenticOps Trust Decision Loop](../../profile/assets/trust-model-figure-2.png)

*Figure 2. The trust decision loop, integrated with the five trust assurance domains. This is the **runtime contextual-trust and containment loop**: containment is reachable from evaluation, from execution and from monitoring — not only as a terminal activity after evaluation.*

### 7.1 Operating premise

This is a continuous control loop, guiding every action from initial proposal to final resolution.

1. An agent proposes an action (**intent**), prompting the system to establish the acting workload and principal context (**identity**, Domain 1).
2. The system reconstructs the authority and delegation chain to identify the applicable action authority (Domain 2).
3. With the actor's permissions understood (Domain 3), the **policy decision point** evaluates the action within its current context, assessing relevant evidence against policy and risk requirements (Domain 4).
4. This evaluation dictates the response of the **policy enforcement point**, which permits, constrains, or denies execution.
5. The system records the resulting operational effect. The outcome does not end the process: it becomes foundational evidence for subsequent decisions.
6. If trust conditions shift or risks emerge, the system initiates **containment** (Domain 5), reducing, suspending, or terminating authority and execution.

Through this continuous cycle, evaluation and containment feed back into subsequent intent, ensuring trust is dynamically verified for every action.

### 7.2 Evidence enters the loop from both sides

Evidence MUST NOT be assumed to enter the decision only after execution.

**Ex-ante evidence** (identity and provenance, data quality, source and context evidence, simulation results where applicable) feeds the contextual policy decision *before* enforcement.

**Ex-post evidence** (execution response, observed state, service impact, human overrides, recovery results) feeds evaluation and learning *after* enforcement.

Neither path is optional. Section 9.6 defines the canonical evidence taxonomy; ex-ante and ex-post are the two points at which those classes enter the loop.

### 7.3 Policy outcomes

The contextual decision is not binary. The policy decision point responds with exactly one outcome from the enumerated response set:

`permit` · `permit_with_constraints` · `deny` · `escalate` · `read_only` · `alternative_safe_procedure`

A failed pre-execution check MUST NOT be converted into permission merely because the actor possesses a valid capability.

### 7.4 Containment tracks

When containment is invoked, two tracks operate and MAY proceed in parallel:

- **Agent/platform containment:** suspend actor, revoke credentials, invalidate capability, restrict tools, isolate workload, roll back deployment.
- **Operational/service containment:** abort the change, stop remaining actions, invoke compensation, restore a safe state, activate an alternative safe procedure, escalate.

## 8. Trust invariants

Every consequential autonomous action MUST satisfy six invariants. The operational rule of Section 8.7 is their corollary.

### 8.1 Least Authority

An agent receives only the authority required for the task. Broad standing privileges SHOULD NOT be the default architecture.

### 8.2 Monotonic Delegation

Delegated authority MUST NOT exceed the authority of the delegating actor. For a delegation chain `Principal → Orchestrator → Specialist → Executor`, the effective authority of each successor MUST remain within the authority available to its predecessor.

### 8.3 Bounded Lifetime

Authority MUST have an explicit lifetime (`T` in the grant tuple). A capability that has no expiry transforms temporary authorization into persistent privilege.

### 8.4 Explicit Accountability

Every consequential action MUST be attributable to:

- the executing agent
- the principal
- the delegation chain
- the applicable capability
- the policy decision
- the evidence used
- the resulting outcome

Accountability is therefore a property of the complete execution record rather than merely the identity of the final agent.

### 8.5 Contextual Authorization

Possession of a capability does not automatically authorize execution. Authorization MUST consider relevant context, including:

- current system state
- resource sensitivity
- operational conditions
- risk classification
- time
- location
- tenant
- evidence quality
- concurrent changes
- active containment conditions

### 8.6 Fail Closed Under Uncertainty

When the system cannot establish the conditions required for safe execution, it MUST transition to a defined degraded state. The degraded state may be:

- deny
- read-only
- quarantine
- human approval
- reduced capability
- alternative safe procedure

The architecture MUST NOT rely on an undocumented assumption that uncertainty means "continue".

### 8.7 The operational rule (corollary)

Applying the invariants to any consequential action produces the following operational rule:

> No valid identity, no action.
> No valid delegation, no action.
> No accepted evidence, no action.
> No required ex-ante assurance acceptance, no high-impact action.
> No exact action-bound permit, no execution.
> No validated recovery, no autonomous execution.

## 9. Technical foundations

### 9.1 Workload identity

Agent identity SHOULD be cryptographically verifiable and bound to the workload and execution context. Implementation options include workload identity systems, certificates, signed credentials and federated credentials. The model specifies required properties rather than mandating a particular technology.

### 9.2 Software provenance

The enterprise SHOULD retain evidence concerning:

- source revision
- build process
- dependencies
- artifact digest
- build identity
- deployment identity

SLSA provides an established provenance model for establishing how software artifacts were produced. It SHOULD therefore be treated as a supply chain evidence mechanism rather than as a runtime trust mechanism.

### 9.3 Delegation

A delegation grant SHOULD express:

`Issuer → Subject → Action → Resource → Constraints → Expiry → Parent Grant`

This is the chain form of the grant tuple `⟨P, C, W, S, T, E, K, R⟩` of Section 4.2.1.

The verifier MUST establish:

- the issuer is authorized to delegate
- the grant has not expired
- the grant has not been revoked
- the child scope does not exceed the parent scope
- the delegation depth remains within policy
- the chain terminates at an accepted trust anchor

### 9.4 Capability

Capability design SHOULD move from broad roles toward constrained authority. For example:

> `place_purchase_order` — resource: `vendor.acme` — maximum value: 5000 USD — transaction count: 1 — validity: 30 minutes — risk: R2 — evidence: manager-approved purchase request

This is materially stronger than `procurement-agent = approver`.

### 9.5 Policy decision and enforcement

The architecture MUST explicitly separate:

- **Policy Decision Point (PDP)** — determines whether the proposed action satisfies policy.
- **Policy Enforcement Point (PEP)** — controls whether the action can actually reach the target resource.

The agent MUST NOT be its own final enforcement point.

### 9.6 Evidence taxonomy

Evidence SHOULD be structured into four canonical classes. This taxonomy is authoritative for the model; Sections 5.4 and 7.2 reference it.

| Evidence class | Examples | Enters the loop |
|---|---|---|
| Identity evidence | workload identity, attestation | Ex-ante |
| Authority evidence | delegation chain, capability | Ex-ante |
| Decision evidence | input state, policy evaluation, model version | Ex-ante |
| Outcome evidence | system response, service impact, rollback | Ex-post |

This structure makes audit and incident reconstruction considerably more precise.

## 10. Validation against industry practice

The model is corroborated by two independent industry sources. The takeaway in both cases: the conceptual model converges with patterns already being explored and deployed, which increases confidence that it formalizes a real operating requirement rather than an abstraction.

### 10.1 Wireless optimization closed loop (Technehub Lab IG1496)

Technehub Lab IG1496 provides a real operational example. The Wireless Optimization Agent Case Study (China Mobile Guangdong Province, v1.0.0) explicitly describes an agentic paradigm: an end-to-end closed-loop process

> Identify → Diagnose → Decide → Execute → Evaluate

combining telemetry, automated root cause analysis, intent-driven policy orchestration, automated execution and proactive risk control with rollback. This is a concrete industry instance of the exact pattern this model formalizes. The trust model overlays its five assurance domains:

| IG1496 flow | Trust model control |
|---|---|
| Identify | Identity, provenance and evidence |
| Diagnose | Evidence and evaluation |
| Decide | Capability, policy and risk |
| Execute | Authority, delegation and enforcement |
| Evaluate | Evidence, outcome and containment |

#### 10.1.1 The high-impact extended loop

For high-impact operational change domains (such as telecom network change), the closed loop is extended to:

> **Certify → Identify → Diagnose → Propose → Simulate → Decide → Authorize → Execute → Verify → Evaluate**

The extension applies when the domain meets the criteria for high impact: consequential infrastructure or customer-facing change, limited reversibility, or regulatory/contractual exposure. It adds three controls to the base loop:

- **Certify** — ex-ante qualification of the agent and its capability set before entering the loop.
- **Simulate** — ex-ante simulation assurance before the contextual decision (Section 7.2).
- **Authorize / Verify** — an explicit authorization step issuing an action-bound permit (the execution permit of Section 6), and post-change verification before evaluation.

### 10.2 Zero-trust agents for autonomous networks (Technehub Lab Catalyst)

The Zero-trust agents for Autonomous Networks Catalyst describes a vendor-neutral zero-trust pattern using an IPOE model — **Identity, Policy, Observability and Evidence**. It states that approved agents enter production, actions are bounded by delegated authority and policy, runtime behavior is visible across agent, tool and model interactions, and critical decisions have end-to-end evidence. This maps closely to this model:

| This trust model | Technehub Lab Catalyst |
|---|---|
| Identity & Provenance (Domain 1) | Identity |
| Authority & Delegation (Domain 2) | Delegated authority |
| Capability & Policy (Domain 3) | Policy |
| Context, Evidence & Evaluation (Domain 4) | Observability + Evidence |
| Intervention, Revocation & Containment (Domain 5) | Governance / runtime control |

**Takeaway.** The mapping corroborates the conceptual model as converging with work already being explored inside Technehub Lab. An independent zero-trust pattern reaches the same domain decomposition, which supports the claim that the five domains are natural categories of the problem space rather than artifacts of one design.

## 11. Governance and accountability

Agentic Operations introduces a new governance object: **the autonomous decision**. Governance must therefore extend beyond traditional application ownership.

For each agentic operation, the enterprise SHOULD identify owners and map each to the trust object or domain they govern:

| Governance role | Governs (trust object / domain) |
|---|---|
| Business owner | The business process and its outcomes |
| Principal accountable for authority | Delegation grant (source of all delegated authority) |
| Agent owner | Identity assertion (agent definition and workload instance) |
| Policy owner | Policy decision point and policy predicates (Domain 3, 4) |
| Capability owner | Capability lifecycle and scope (Domain 3) |
| Platform owner | Execution environment, PEP, runtime attestation (Domain 1, 3) |
| Security owner | Threat model, credential and revocation infrastructure (Domain 5) |
| Evidence owner | Evidence taxonomy and records (Domain 4, Section 9.6) |
| Incident owner | Containment tracks and recovery (Domain 5) |
| Audit authority | Complete execution record (Invariant 8.4) |

The critical distinction is between technical ownership and accountability for the consequences of autonomous authority. An agent cannot be the ultimate organizational bearer of accountability. The architecture MUST preserve the human or organizational principal behind the delegation.

## 12. Terminology and abbreviations

| Term | Definition |
|---|---|
| Agentic Operations (AgenticOps) | The operating model by which an enterprise designs, deploys, supervises, governs, and continuously improves AI agents as accountable actors within its business processes, driven by the domain model that constitutes the core engine and trusted foundation in pursuit of measurable business outcomes (IG1579) |
| Agentic Operating Procedure (AOP) | The related programme owning the enforcement architecture (authority checks, fail-closed enforcement, scoped credentials, append-only audit) with which this model composes |
| Trust model | The specification of who trusts whom, for what, on what evidence, for how long, and under what conditions that trust is rescinded |
| Trust decision | The contextual decision whether a proposed action should be permitted, constrained, denied or escalated now |
| Trust anchor | The accepted root of a delegation chain at which verification terminates |
| Capability | A bounded representation of potential authority: actor, action, resource, constraints, validity, required evidence, risk class |
| Execution permit | A short-lived authorization bound to the exact canonical action and its approval |
| Containment | The set of mechanisms that stop execution, withdraw authority, restrict impact and recover state; revocation is one part of containment |
| Standing authority | Potential authority established at design-time and delegation-time (identity, delegation, capability) |
| Contextual authorization | The runtime phase in which standing authority is evaluated against current context and evidence for a specific action |
| Ex-ante evidence | Evidence available before enforcement: identity and provenance, data quality, source and context evidence, simulation results |
| Ex-post evidence | Evidence produced after enforcement: execution response, observed state, service impact, human overrides, recovery results |
| Fail closed | The requirement that uncertainty transitions the system to a defined degraded state rather than permitting continuation |
| PDP / PEP | Policy Decision Point / Policy Enforcement Point — deliberately separated so the agent is never its own final enforcement point |
| SLSA | Supply-chain Levels for Software Artifacts — provenance evidence framework |
| Consequential action | An action whose operational outcome can affect systems, services, customers or contractual obligations, and which is therefore subject to this model's decision loop |

## 13. Document history

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0.0 | 2026-09-24 | Emmanuel A. Otchere | Initial release of the source document |
| 1.0.0 (AO-TM-001) | 2026-11-29 | Agentic-Operation | Imported into `.github/docs/assurance/` as the organization-level trust model home; captions annotated with the design-time vs runtime distinction and the five trust objects; operational rule and high-impact-change loop extension integrated from the model synthesis; answers OAR-05 |
| 1.1.0-draft | 2026-11-30 | Agentic-Operation | Restructured edition: two-phase (standing vs contextual) frame promoted to Section 4.3; five trust objects promoted to own section; Q1–Q7 questions numbered and mapped to domains; RFC 2119 conformance language introduced; formal grant tuple with field-to-domain mapping; six invariants + operational rule as corollary; canonical evidence taxonomy with ex-ante/ex-post mapping; governance roles mapped to trust objects; high-impact loop criteria defined; figures renumbered 1–2; terminology expanded; duplication across former sections 2–3 removed; import line-break artifacts fixed |


## 14. References

- Agentic Operation definition source - [Agentic Operation](https://github.com/agentic-operation)
- [SLSA](https://slsa.dev) — Supply-chain Levels for Software Artifacts
- IETF RFC 2119 — *Key words for use in RFCs to Indicate Requirement Levels*
- [Agentic Operating Procedure programme](https://github.com/agentic-operating-procedure) — owns the enforcement architecture this model composes with; see especially [aop-architecture — trust architecture](https://github.com/agentic-operating-procedure/aop-architecture/blob/main/docs/aop-trust-architecture-architecture-scope.md)
- [AO-OAR-001 — Operational Assurance Review](AO-OAR-001-operational-assurance-review.md), section 6 (*Enterprise trust model for human and non-human work*) and finding OAR-05
- [AO-CBC-001 — Conceptual Baseline and Cross-Programme Boundary Contract](../architecture/AO-CBC-001-conceptual-baseline.md)
