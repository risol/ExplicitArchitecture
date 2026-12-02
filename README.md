# Explicit Architecture: Software Architecture for Understandable, Evolvable, Verifiable Systems

**Version: V1.4**

**Languages / 语言 / 言語:** [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

---

### 1. Definition

**Explicit Architecture is a software architecture design method centered on system understandability, traceable behavior, and controlled change.**

It calls for clear, discoverable expression of a system’s core capabilities, module responsibilities, critical control flows, dependencies, shared rules, and testing boundaries. This lets developers and AI understand the system within a limited context, make focused changes, and verify the results reliably through layered tests.

Explicit Architecture does not prescribe one folder layout, layering style, or technology stack. It uses a set of actionable design constraints to keep software clear in structure, sound in responsibility, and controlled in complexity while meeting real functional, operational, security, and reliability requirements and continuing to evolve.

### 2. Core Principles

**1. Capability & Kernel Boundaries — Keep core capabilities and shared mechanisms distinct**

Organize the project around its core capabilities and concepts. When a system has a shared execution kernel or foundational runtime mechanisms, make the responsibilities of each capability and the shared mechanism explicit. Capability modules own their domain rules; the shared kernel owns execution mechanisms and common invariants that must hold across capabilities. Do not centralize code in the kernel solely for reuse, and do not reimplement global rules in the name of local autonomy. When correctness depends on coordination of call order, state, or recovery across multiple components, identify who owns the complete behavior and lifecycle, expose operations that express complete intent, and coordinate internal steps so callers do not maintain internal ordering and invariants. Ownership can be implemented by collaborating components with clear responsibilities; it does not require one object or module.

**2. Structural Transparency — Make structure and critical paths visible**

Project structure, module names, application entry points, and architecture documentation should clearly express the system’s composition, module responsibilities, dependency directions, and main runtime paths. The application composition root or corresponding assembly code should show how modules are assembled, while external entry points should delegate work to modules with clear responsibilities. Critical architecture information should not depend on memory, extensive file searches, or invisible framework conventions.

**3. Responsibility Cohesion — Organize around responsibility, reasons for change, and test boundaries**

Keep related rules, state, implementations, and tests together when they share meaning, collaborate closely, or change for the same reason. Introduce a new module or abstraction when responsibilities, reasons for change, dependencies, or testing boundaries are genuinely different and the split lowers overall complexity. Let cohesion, collaboration cost, and change patterns determine module size; do not use line count, directory count, or code reuse rate as the sole measure.

**4. Explicit Control Flow — Make critical control flow traceable**

Make critical decisions, call order, state transitions, side effects, error handling, retries, and recovery traceable in code or a clear execution contract. Events, callbacks, asynchronous jobs, and framework mechanisms are valid choices when their triggers, execution semantics, state effects, and failure handling are explicit. Critical business or system behavior must not depend on undiscoverable implicit control logic. Operation contracts should specify applicable preconditions, results, state changes, and failure and recovery semantics. When state changes are subject to business constraints, ordering dependencies, or concurrent contention, explicitly model state and lifecycle: identify the state owner, allowed transitions, triggers, preconditions, invariants, outcomes, and conflict and recovery semantics. Choose a form proportionate to the complexity; no particular object or state machine is required.

**5. Explicit Dependencies & Assembly — Make dependencies and assembly explicit**

Keep module dependencies visible and their direction stable, and have modules collaborate through clear interfaces or contracts. The application composition root connects modules and their infrastructure dependencies. Modules should not depend back on the application entry point or unnecessarily on other modules’ internals. Add interfaces and abstractions when there is a real need for replacement, isolation, independent evolution, or a stable contract. Avoid circular dependencies, implicit global dependencies, and unnecessary indirection.

**6. Necessary Complexity — Let real needs and risks drive complexity**

Abstractions, layers, patterns, and infrastructure should serve confirmed functional needs, operating constraints, and risks. Do not omit necessary persistence, state recovery, access control, budget management, version consistency, or failure handling for the sake of surface simplicity. Also avoid overdesign without a real basis. Be able to explain the problem each important structural choice solves, the value it provides, and the effect of removing it.

**7. Local Change & Shared Invariants — Balance local change with shared invariants**

Let independently changing responsibilities evolve within their owning modules. Give rules that must remain consistent across modules one clear authority. Shared rules should be unified because their meaning and invariants match, not because their code looks similar. Stable contracts let modules use shared rules without duplication or semantic drift, while keeping a shared module from becoming a god module that owns all business logic.

Keep cross-layer state changes to a minimum. The authority for a constrained state transition applies its rules, coordinates the required steps, and commits the change. Other layers request operations, report observed facts, or query state through explicit contracts. Pass only the information the receiving layer needs to fulfill its responsibility. For handoffs involving concurrency or recovery, specify which facts must be persisted, when dependent work may proceed, and how to handle duplicate delivery, unknown outcomes, and concurrent conflicts.

Where processes, concurrency, or persistence are involved, enforce required consistency through appropriate persistence, authoritative state transitions, or other mechanisms, not in-process call order alone. Use transactions, conditional updates, or similar mechanisms where a transition must be atomic. For workflows involving external side effects or long-running work, specify intermediate states and applicable recording, acknowledgment, retry, or compensation semantics. Locality should reduce unnecessary change propagation while preserving required consistency.

**8. Composable Testability — Make tests focused and composable**

Rules should be independently verifiable where practical, and capabilities should be tested in progressively larger compositions through clear contracts. Unit tests verify local rules; use-case tests verify complete operations; protocol and integration tests verify module collaboration; end-to-end tests verify real runtime paths. Give every test layer a clear purpose and make failures easy to locate. For systems that depend on models, distinguish deterministic software behavior tests from model behavior evaluations, and design each strategy for its validation goal, stability, and cost.

**9. Sufficient Context — Provide the smallest sufficient context**

Project structure, module documentation, public contracts, important constraints, and tests should help developers and AI quickly understand a local task and its necessary upstream and downstream context. This allows reliable work without requiring an understanding of the whole system. Use cohesive modules, focused dependencies, clear names, and progressive information loading to lower the cost of understanding. Context efficiency means the smallest sufficient information for the task, not the fewest files, the smallest modules, or a large collection of tiny packages.

**10. Layered Feedback & Executable Constraints — Provide layered feedback and make constraints executable**

Make key invariants executable wherever practical: express them in types and contracts when possible, validate runtime rules at authoritative boundaries, and verify architectural rules with automated tests, static analysis, and architecture checks. According to risk, test critical ordering, invariants, valid and invalid transitions, recovery paths, and contention. When a constraint is violated, reject the invalid operation at the responsible boundary or fail the relevant build or CI check with actionable feedback. Provide fast feedback first, then use more costly integration, real-model, and end-to-end checks according to change risk, impact, and release stage. Keep these checks and rules current as the system evolves.

**11. Design Fitness & Reassessment — Continuously reassess project design**

Compliance with architecture rules alone does not establish that a project design fits actual needs. Continuously reassess the domain model, capability boundaries, responsibility and state ownership, collaboration, and consistency requirements against business scenarios and system evolution. When similar boundary checks, state synchronization, or cross-module fixes recur, investigate their causes, decide whether to adjust the model, boundaries, or contracts, and validate any adjustment against representative scenarios. Recurring fixes can also reflect inherent business complexity, external constraints, or changing requirements; their frequency alone does not prove a design is wrong. Weigh the expected benefits, migration cost, and risk of changes, while retaining necessary boundary handling.

### 3. Architecture Decision Criteria

Every important architecture decision should have clear answers to these questions:

- **Capability and boundary:** Who owns the complete operation, its lifecycle, and shared rules? Must callers maintain internal steps or invariants? Does encapsulation reduce overall complexity?
- **Structure and context:** Can someone find the relevant responsibilities from the project structure and entry points, and obtain the context needed for the task?
- **Behavior and state:** Does the contract specify allowed transitions, triggers, outcomes, and failure recovery? How are concurrent conflicts resolved, and who ensures required consistency? If a crash, cancellation, or duplicate delivery occurs immediately after a handoff, who decides the next step? Which durable records provide the facts for that decision?
- **Dependencies and complexity:** Are dependencies necessary and their directions stable? What real problem does a new abstraction or infrastructure component solve?
- **Change and sharing:** Which modules will a change affect? Which effects can be avoided, and which shared invariants must remain consistent?
- **Verification and feedback:** Can invalid operations be rejected at the appropriate boundary, and can critical behavior be verified through composable tests suited to the risk?
- **Design fitness:** Do recurring boundary or state fixes expose a problem in the model, responsibilities, ownership, or collaboration? Are the expected benefits of a design change worth its migration cost and risk?

If these questions do not have clear answers, the design needs further clarification.

### 4. Overall Design Goal

Explicit Architecture aims to lower the cost of understanding, change propagation, and verification as much as practical while meeting real operating requirements. Code volume, module count, and abstraction depth are design choices rather than measures of success.

Its purpose is to:

- Give necessary complexity a clear owner and a traceable expression.
- Protect cross-module consistency through an explicit source of authority.
- Let independent responsibilities evolve locally and be verified independently.
- Make system structure, behavior, and constraints discoverable to people and AI.
- Continuously verify critical behavior and constraints through tests and feedback.
- Reassess whether the project design fits actual scenarios and feedback from change.

### 5. Core Declaration

**Make Structure Visible. Make Behavior Explicit. Keep Dependencies Clear. Preserve Shared Invariants. Keep Changes Local. Make Tests Composable.**

### 6. In One Sentence

**Explicit Architecture is a software architecture method that uses clear capability boundaries, visible project structure, traceable control flow, stable dependencies, consistent shared invariants, and composable tests to enable reliable understanding, focused change, and continuous evolution within a limited context.**

---
