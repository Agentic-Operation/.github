# Agentic Operations Trust Model 
*AO-TM-001*

| Field | Value |
|---|---|
| Document ID | AO-TM-001 |
| Title | Agentic Operations Trust Model — the trust semantics and continuous decision loop for accountable agentic operations |
| Version | 1.0.0 |
| Status | Accepted introduction (imported from source document v1.0.0) |
| Source document | *Agentic Operations Trust Model* v1.0.0, 2026-09-24, author Emmanuel A. Otchere (exported 2026-11-23) |
| Import date | 2026-11-29 |
| Classification | Trust model definition and orientation for this organization. It composes with, and does not redefine, AOP programme normative clauses |
| Owning organization | Agentic-Operation |
| Repository | `.github` |
| Controlling baseline | [AO-CBC-001 — Conceptual Baseline and Cross-Programme Boundary Contract](../architecture/AO-CBC-001-conceptual-baseline.md) |
| Related assurance document | [AO-OAR-001 — Operational Assurance Review](AO-OAR-001-operational-assurance-review.md), section 6 and finding OAR-05 |
| Related change record | [CR-AO-ORG-003 — Trust model integration across the organization](../../change-requests/CR-AO-ORG-003-trust-model-integration.md) |
| Related programme | [Agentic Operating Procedure](https://github.com/agentic-operating-procedure), [Technehub Lab](https://github.com/technehub-labs) |

## 1. Purpose of this document

This document is the organization-level home of the **Agentic Operations Trust Model**: the trust semantics and the continuous decision loop that govern every consequential action performed by human and non-human actors operating under this organization's contracts and services.

The model answers finding **OAR-05** of [AO-OAR-001](AO-OAR-001-operational-assurance-review.md) — *"Enterprise trust and human-agent authority need a coherent organizational policy layer around the AOP enforcement model"* — by defining that policy layer at the level of trust semantics. It deliberately does **not** duplicate, copy or redefine AOP normative clauses: the AOP programme owns the enforcement architecture (authority checks, fail-closed enforcement, scoped credentials, append-only audit), and this model defines how identity, authority, capability, evidence and containment **compose around** such enforcement.

The central position of the model:

> **Trust is not a permanent property of an agent. It is a contextual, time-bounded, evidence-dependent, and revocable decision about whether a particular action should be permitted now.**

A second, equally important distinction runs through the whole document:

> **Autonomy level is not trust level.** An organization can have a high degree of operational autonomy while still having immature agent governance. Conversely, an organization can have strong agent governance controls while operating only at a lower autonomy level.

## 2. Executive summary

Agentic Operations is the operating model by which an enterprise designs, deploys, supervises, governs, and continuously improves AI agents as accountable actors within its business processes, driven by the domain model that constitutes the core engine and trusted foundation in pursuit of measurable business outcomes. It leverages agency to drive perception and context, make decisions, and execute actions against external systems continuously and with non-trivial independence. It is not synonymous with automation, not orchestration, not AI-assisted work. It is a step shift in autonomous operations, where the human shifts: from operator to author of policies and constraints, from per-decision approver to policy-setter and exception-handler.

The concept introduces a step change in the operating relationship between people, software and enterprise systems. The defining characteristic is not that software uses artificial intelligence. It is that software is granted bounded authority to interpret context, make decisions, invoke capabilities and produce operational outcomes with limited human intervention.

That change creates a new architectural requirement. An enterprise cannot safely grant an agent authority merely because the agent is identifiable, authenticated or technically capable. It must continuously establish whether the agent is acting for the right principal, under valid authority, within an appropriate scope, using sufficient evidence, and within a context in which the action remains acceptable.

The Agentic Operations Trust Model provides that architecture. It presents the transition in operating models in a way that does not eliminate "human accountability". It changes where and how accountability is expressed. In conventional operations, a human operator frequently establishes intent, evaluates evidence, selects an action, executes the action and verifies the result. In an agentic operating model, these activities may be distributed across agents and control services. The human therefore moves from being the executor of every operational decision to being the author and owner of the policies, authority boundaries, risk thresholds and exception mechanisms that govern autonomous execution.

The central architectural problem is consequently not simply how to authenticate an agent. It is **how to establish and continuously enforce the conditions under which an agent may act**.

The model defines those conditions through five assurance domains:

- Identity and Provenance
- Authority and Delegation
- Capability and Policy
- Context, Evidence and Evaluation
- Intervention, Revocation and Containment

These domains should not be interpreted as a simple linear stack. They form a continuous assurance loop around every consequential agent action.

The model answers seven questions:

1. Who or what is acting?
2. On whose authority is it acting?
3. What is it permitted to do?
4. Is the proposed action appropriate in the current context?
5. What evidence supports the decision?
6. What happened as a result?
7. How quickly can authority or execution be constrained when conditions change?

The objective is not to create an abstract trust score. The objective is to create a **machine-enforceable decision architecture** in which authority is explicit, bounded, attributable, observable and revocable. The model therefore treats trust as a decision outcome, not as a permanent property of an agent.

## 3. Introduction

Enterprise operations are moving from systems that execute predefined procedures toward systems that can interpret context, select actions and coordinate across multiple services. This transition is occurring in environments where operational events already occur at machine speed.

Telecommunications networks provide a particularly clear example. A service degradation may simultaneously involve radio access, transport, core network functions, cloud infrastructure, customer services and contractual service obligations. A traditional operating model can distribute investigation across multiple specialist teams. An agentic operating model can instead distribute analysis and execution across specialized digital workers operating under explicit authority.

The architectural question is therefore not simply whether an agent can perform a task. The question is:

> **Under what conditions should an autonomous system be permitted to perform that task without a human making the individual decision?**

This question cannot be answered by identity alone. A known agent can be compromised. An authorized agent can operate outside its intended context. A valid capability can be used at the wrong time. A well engineered agent can act on defective evidence. A correct decision can produce an unacceptable operational outcome.

Agentic Operations therefore requires a trust architecture that connects identity, authority, authorization, context, evidence, outcome and intervention. The model presented in this document is designed to provide that architecture.

The model is deliberately complementary to established security and risk-management disciplines. It does not replace enterprise identity, authorization, Zero Trust, AI risk management, software supply chain security, observability or operational governance. Instead, it defines how those disciplines should compose around autonomous operational authority.

## 4. Agentic Operations and trust models

### 4.1 Agentic Operations (AgenticOps)

Agentic Operations is the operation of enterprise systems through software agents that can interpret context, make decisions and execute actions with bounded independence. With reference to Technehub Lab **IG1579**: Agentic Operations is the operating model by which an enterprise designs, deploys, supervises, governs, and continuously improves AI agents as accountable actors within its business processes, driven by the domain model that constitutes the core engine and trusted foundation in pursuit of measurable business outcomes.

The human remains essential, but the human's role changes from repeated execution toward system-level governance. The human establishes:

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

### 4.2 Generic trust model

A **trust model** is the specification of who trusts whom, for what, on what evidence, for how long, and under what conditions that trust is rescinded.

It is not to be confused with a security policy, an identity system, or an authentication mechanism. While these concepts provide grounding for the implementations that instantiate a trust model, the model itself is a concrete contract that sits one layer above them to answer the question: *"What does it mean for an entity in this system to be trusted, and what justifies that judgment?"*

#### 4.2.1 Core components

Every trust model, explicit or implicit, decomposes into the same primitives:

| Component | Question it answers |
|---|---|
| Trustor / Principal / Authority | Who is granting trust? |
| Trustee / Actor | Who (or what) is being trusted? |
| Scope | For which actions or capabilities? |
| Basis / Context | On what evidence, credential, attestation, reputation, behavior? |
| Lifetime / Context | How long does the assertion hold? |
| Revocation / Evidence / Intervention | How is trust rescinded when conditions change? |
| Propagation | Does trust extend transitively (A → B → C), and how is attenuation handled? |

A model that omits any of these defaults implicitly, usually to "trust everything forever" or "trust nothing". Neither is useful in production.

![Figure 6 — The Agentic Operations Trust Model as a delegation assertion](../../profile/assets/trust-model-figure-1.png)

*Figure 6. The Agentic Operations Trust Model expressed as a delegation assertion between trustor and trustee. Read this as the **design-time and delegation-time contract**: it establishes *potential* authority. A token is a credential or capability artifact, not the accountable trustee, and the agent definition must be distinguished from the deployed workload instance receiving the grant. Every consequential action still requires contextual trust evaluation (Section 6) before execution.*

The central assertion, stated precisely:

> **Principal P delegates capability C to workload W for scope S until time T, subject to evidence E, constraints K, and revocation conditions R.**

#### 4.2.2 Three layers to manage — trust, identity and authorization are different

A robust Agentic Operations architecture separates three propositions.

**Identity** asks: *Is this the actor it claims to be?*

**Authorization** asks: *Is this actor permitted to perform this action?*

**Trust decision** asks: *Given the actor, authority, context, evidence and current conditions, should the system permit the action now?*

These propositions are related but not interchangeable:

- An authenticated agent can be unauthorized.
- An authorized agent can be anomalous.
- An authorized and authenticated agent can still be acting on inadequate evidence.

The trust decision must therefore remain contextual. A frequent source of architectural failure is conflating these layers. A sound enterprise trust model treats them as separate but composable:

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

## 5. The five trust assurance domain aspects

The model consists of five assurance domain aspects and a decision loop that is a cross-cutting assurance model complementing the Technehub Lab Open Digital Architecture and supported frameworks in the AI&Data and Autonomous Networks missions, by defining the conditions under which autonomous and agentic capabilities can exercise operational authority.

### 5.1 Aspect 1: Identity and Provenance

This aspect establishes the identity and provenance of the actor and its execution environment. It answers:

> **Who or what is acting, how was it established, and what is its operational provenance?**

Evidence may include workload identity, cryptographic credentials, software provenance, deployment identity, runtime attestation and environment attributes.

Build provenance and runtime attestation must remain distinct. Software supply chain frameworks such as SLSA establish evidence concerning how artifacts were produced. Runtime attestation addresses the execution environment. Neither, by itself, establishes that an agent will behave correctly.

### 5.2 Aspect 2: Authority and Delegation

This domain establishes the chain of authority from the accountable principal to the agent performing the action. It answers:

> **Who authorized the action, what authority was delegated, and what constraints apply?**

Delegation must preserve the identity of the acting agent. The architecture should prefer explicit delegation semantics over indistinguishable impersonation. Authority must narrow or remain bounded as it moves through an agent hierarchy.

### 5.3 Aspect 3: Capability and Policy

This domain determines what the agent is permitted to do. It answers:

> **What can the agent invoke, under which policies, and within what operational boundaries?**

A capability should be specific enough to express the actual permitted action rather than merely granting a broad role. A useful capability representation includes:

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

The capability does not mean that the action must be permitted. It means that the actor possesses a **potential authority** that must still pass contextual policy evaluation.

### 5.4 Aspect 4: Context, Evidence and Evaluation

This domain determines whether the conditions supporting continued autonomous action remain valid. It answers:

> **What does the agent know, how current and relevant is that information, what confidence exists, and how will the outcome be evaluated?**

Evidence should include:

- action history
- policy decisions
- observed outcomes
- anomalous behavior
- data quality
- model evaluation
- environmental changes
- failed actions
- human overrides
- downstream verification

The objective is not necessarily to reduce all evidence to a single trust score. Instead, evidence should feed **explicit policy predicates and risk decisions**.

### 5.5 Aspect 5: Intervention and Containment

This domain establishes how authority and execution are constrained when trust conditions fail. It answers:

> **How can the operation be stopped, authority withdrawn, impact contained, and the resulting state recovered?**

Containment must address:

- credential revocation
- capability invalidation
- workload isolation
- network restriction
- tool restriction
- transaction cancellation
- rollback
- compensating action
- human escalation

Revocation is therefore one part of containment rather than the entire containment mechanism.

## 6. The trust decision loop

The five domain aspects operate as a continuous control loop. This loop is the central architectural construct of the model.

![Figure 7 — The AgenticOps Trust Decision Loop](../../profile/assets/trust-model-figure-2.png)

*Figure 7. The trust decision loop, integrated with the five trust assurance domain aspects. This is the **runtime contextual-trust and containment loop**: containment is reachable from evaluation, from execution and from monitoring — not only as a terminal activity after evaluation.*

**Operating premise.** This is a continuous control loop, guiding every action from initial proposal to final resolution. The process begins when an agent proposes an action (intent), prompting the system to establish the acting workload and principal context (identity). From there, it reconstructs the authority and delegation chain to identify the applicable action authority. With the actor's permissions understood, the policy decision point evaluates the action within its current context, assessing relevant evidence against policy and risk requirements. This evaluation dictates the response of the policy enforcement point, which ultimately permits, constrains, or denies execution.

Once the action is processed, the system records the resulting operational effect. Crucially, this outcome does not mark the end of the process; rather, it becomes foundational evidence for subsequent decisions. If trust conditions shift or risks emerge, the system initiates containment by reducing, suspending, or terminating authority and execution. Through this continuous cycle, the evaluation and containment phases seamlessly feed back into the initial intent, ensuring trust is dynamically verified for every subsequent action.

**Evidence enters the loop from both sides.** Ex-ante evidence (identity and provenance, data quality, source and context evidence, simulation results where applicable) feeds the contextual policy decision *before* enforcement. Ex-post evidence (execution response, observed state, service impact, human overrides, recovery results) feeds evaluation and learning *after* enforcement. Neither path is optional; evidence must not be assumed to enter the decision only after execution.

**Policy outcomes.** The contextual decision is not binary. The policy decision point may respond with `permit`, `permit_with_constraints`, `deny`, `escalate`, `read_only`, or `alternative_safe_procedure`. A failed pre-execution check must not be converted into permission merely because the actor possesses a valid capability.

**Containment tracks.** When containment is invoked, agent/platform containment (suspend actor, revoke credentials, invalidate capability, restrict tools, isolate workload, roll back deployment) and operational/service containment (abort the change, stop remaining actions, invoke compensation, restore a safe state, activate an alternative safe procedure, escalate) are separate tracks and may proceed in parallel.

### 6.1 The five trust objects

For implementation, the model distinguishes five objects. Conflating them is the most common architectural failure:

| Object | Meaning | Typical lifetime |
|---|---|---|
| **Identity assertion** | This is the identified agent workload and environment instance | Workload/session lifetime |
| **Delegation grant** | An accountable principal delegates bounded authority to an actor | Longer-lived, but explicitly expirable and revocable |
| **Capability** | The actor potentially can invoke a constrained action on specified resources | Grant or environment lifetime |
| **Contextual trust decision** | Given current evidence, state, risk, behavior, and constraints, this action should be permitted, constrained, denied, or escalated | One decision context |
| **Execution permit** | A short-lived authorization bound to the exact canonical action and approval | One action or execution attempt |

The essential rule:

> **Identity establishes who is acting; delegation establishes from whom authority originates; capability establishes what could be invoked; the trust decision establishes whether invocation is acceptable now; and the permit controls what can actually execute.**

This prevents a standing delegation or a valid Agent Card from being mistaken for approval of a specific consequential action.

## 7. Trust invariants

Every consequential autonomous action should satisfy six invariants.

### 7.1 Least Authority

An agent receives only the authority required for the task. Broad standing privileges should not be the default architecture.

### 7.2 Monotonic Delegation

Delegated authority must not exceed the authority of the delegating actor. For a delegation chain `Principal → Orchestrator → Specialist → Executor`, the effective authority of each successor must remain within the authority available to its predecessor.

### 7.3 Bounded Lifetime

Authority must have an explicit lifetime. A capability that has no expiry transforms temporary authorization into persistent privilege.

### 7.4 Explicit Accountability

Every consequential action must be attributable to:

- the executing agent
- the principal
- the delegation chain
- the applicable capability
- the policy decision
- the evidence used
- the resulting outcome

Accountability is therefore a property of the complete execution record rather than merely the identity of the final agent.

### 7.5 Contextual Authorization

Possession of a capability does not automatically authorize execution. Authorization must consider relevant context, including:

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

### 7.6 Fail Closed Under Uncertainty

When the system cannot establish the conditions required for safe execution, it must transition to a defined degraded state. The degraded state may be:

- deny
- read-only
- quarantine
- human approval
- reduced capability
- alternative safe procedure

The architecture must never rely on an undocumented assumption that uncertainty means "continue".

### 7.7 Operational rule

Applying the invariants to any consequential action produces the following operational rule:

> No valid identity, no action.
> No valid delegation, no action.
> No accepted evidence, no action.
> No required ex-ante assurance acceptance, no high-impact action.
> No exact action-bound permit, no execution.
> No validated recovery, no autonomous execution.

## 8. Technical foundations

### 8.1 Workload identity

Agent identity should be cryptographically verifiable and bound to the workload and execution context. Implementation options include workload identity systems, certificates, signed credentials and federated credentials. The model should specify required properties rather than mandate a particular technology.

### 8.2 Software provenance

The enterprise should retain evidence concerning:

- source revision
- build process
- dependencies
- artifact digest
- build identity
- deployment identity

SLSA provides an established provenance model for establishing how software artifacts were produced. It should therefore be treated as a supply chain evidence mechanism rather than as a runtime trust mechanism.

### 8.3 Delegation

A delegation grant should express:

`Issuer → Subject → Action → Resource → Constraints → Expiry → Parent Grant`

The verifier should establish:

- the issuer is authorized to delegate
- the grant has not expired
- the grant has not been revoked
- the child scope does not exceed the parent scope
- the delegation depth remains within policy
- the chain terminates at an accepted trust anchor

### 8.4 Capability

Capability design should move from broad roles toward constrained authority. For example:

> `place_purchase_order` — resource: `vendor.acme` — maximum value: 5000 USD — transaction count: 1 — validity: 30 minutes — risk: R2 — evidence: manager-approved purchase request

This is materially stronger than `procurement-agent = approver`.

### 8.5 Policy decision and enforcement

The architecture should explicitly separate:

- **Policy Decision Point (PDP)** — determines whether the proposed action satisfies policy.
- **Policy Enforcement Point (PEP)** — controls whether the action can actually reach the target resource.

The agent should never be its own final enforcement point.

### 8.6 Evidence

Evidence should be structured into at least four categories:

| Evidence class | Examples |
|---|---|
| Identity evidence | workload identity, attestation |
| Authority evidence | delegation chain, capability |
| Decision evidence | input state, policy evaluation, model version |
| Outcome evidence | system response, service impact, rollback |

This structure makes audit and incident reconstruction considerably more precise.

## 9. Operational example

### 9.1 Wireless optimization closed loop (Technehub Lab IG1496)

Technehub Lab IG1496 provides a real operational example. The Wireless Optimization Agent Case Study (China Mobile Guangdong Province, v1.0.0) explicitly describes an agentic paradigm: an end-to-end closed-loop process

> Identify → Diagnose → Decide → Execute → Evaluate

combining telemetry, automated root cause analysis, intent-driven policy orchestration, automated execution and proactive risk control with rollback. This is a concrete industry example of the exact pattern this model formalizes, and serves as a worked example. The trust model overlays its five assurance domains:

| IG1496 flow | Trust model control |
|---|---|
| Identify | Identity, provenance and evidence |
| Diagnose | Evidence and evaluation |
| Decide | Capability, policy and risk |
| Execute | Authority, delegation and enforcement |
| Evaluate | Evidence, outcome and containment |

For high-impact operational change domains (such as telecom network change), the closed loop is extended to: **Certify → Identify → Diagnose → Propose → Simulate → Decide → Authorize → Execute → Verify → Evaluate** — adding ex-ante simulation assurance before the contextual decision, an explicit authorization step issuing an action-bound permit, and post-change verification before evaluation.

### 9.2 Zero-trust agents for autonomous networks (Technehub Lab Catalyst)

The Zero-trust agents for Autonomous Networks Catalyst describes a vendor-neutral zero-trust pattern using an IPOE model — **Identity, Policy, Observability and Evidence**. It states that approved agents enter production, actions are bounded by delegated authority and policy, runtime behavior is visible across agent, tool and model interactions, and critical decisions have end-to-end evidence. This maps closely to this model:

| This trust model | Technehub Lab Catalyst |
|---|---|
| Identity & Provenance | Identity |
| Authority & Delegation | Delegated authority |
| Capability & Policy | Policy |
| Evidence & Evaluation | Observability + Evidence |
| Revocation & Containment | Governance / runtime control |

This mapping is important because it corroborates the conceptual model as converging with work already being explored inside Technehub Lab.

## 10. Governance and accountability

Agentic Operations introduces a new governance object: **the autonomous decision**. Governance must therefore extend beyond traditional application ownership.

For each agentic operation, the enterprise should identify:

- business owner
- principal accountable for authority
- agent owner
- policy owner
- capability owner
- platform owner
- security owner
- evidence owner
- incident owner
- audit authority

The critical distinction is between technical ownership and accountability for the consequences of autonomous authority. An agent cannot be the ultimate organizational bearer of accountability. The architecture must preserve the human or organizational principal behind the delegation.

## 11. Terminology and abbreviations

| Term | Definition |
|---|---|
| AgenticOps (Agentic Operations) | The operating model by which an enterprise designs, deploys, supervises, governs, and continuously improves AI agents as accountable actors within its business processes, driven by the domain model that constitutes the core engine and trusted foundation in pursuit of measurable business outcomes (IG1579) |
| Trust model | The specification of who trusts whom, for what, on what evidence, for how long, and under what conditions that trust is rescinded |
| Trust decision | The contextual decision whether a proposed action should be permitted, constrained, denied or escalated now |
| Capability | A bounded representation of potential authority: actor, action, resource, constraints, validity, required evidence, risk class |
| Execution permit | A short-lived authorization bound to the exact canonical action and its approval |
| Containment | The set of mechanisms that stop execution, withdraw authority, restrict impact and recover state; revocation is one part of containment |
| PDP / PEP | Policy Decision Point / Policy Enforcement Point — deliberately separated so the agent is never its own final enforcement point |
| SLSA | Supply-chain Levels for Software Artifacts — provenance evidence framework |

## 12. Document history

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0.0 | 2026-09-24 | Emmanuel A. Otchere | Initial release of the source document |
| 1.0.0 (AO-TM-001 import) | 2026-11-29 | Agentic-Operation | Imported into `.github/docs/assurance/` as the organization-level trust model home; captions annotated with the design-time vs runtime distinction and the five trust objects; operational rule and high-impact-change loop extension integrated from the model synthesis; answers OAR-05 |

## 13. References

- Technehub Lab **IG1579** — Agentic Operations definition.
- Technehub Lab **IG1496** — Wireless Optimization Agent Case Study, China Mobile Guangdong Province, v1.0.0.
- Technehub Lab **Zero-trust agents for Autonomous Networks Catalyst** — IPOE pattern.
- [SLSA](https://slsa.dev) — Supply-chain Levels for Software Artifacts.
- [Agentic Operating Procedure programme](https://github.com/agentic-operating-procedure) — owns the enforcement architecture this model composes with; see especially [aop-architecture — trust architecture](https://github.com/agentic-operating-procedure/aop-architecture/blob/main/docs/aop-trust-architecture-architecture-scope.md).
- [AO-OAR-001 — Operational Assurance Review](AO-OAR-001-operational-assurance-review.md), section 6 (*Enterprise trust model for human and non-human work*) and finding OAR-05.
