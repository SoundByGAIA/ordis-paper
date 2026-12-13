# ORDIS: A Governed AI Architecture for Accountable Autonomy

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25155844.svg)](https://doi.org/10.5281/zenodo.25155844)

**Uğur Can Leba** · SoundByGAIA · ORCID [0009-0004-2181-5409](https://orcid.org/0009-0004-2181-5409)
Technical article · Version 1.0 · December 2026

> **Abstract.** ORDIS (Operational Reasoning & Distributed Intelligence System) is a governed autonomous AI architecture that runs on its owner's hardware with local models. Its core design principle is that intelligence and authority are separated: models propose, an independent control layer decides. This article describes the "Third Flag" thesis of accountable autonomy, the invariants that make it testable, the V2 Agentic Plane (a closed chain from intent to verified memory), the safety and threat model, the self-improvement loop and its current measured results, and the system's stated limitations. Architectural claims are backed by a deterministic Graduation Gate (10/10) and a 2,540-test suite; self-improvement is presented as a running experiment that has not yet shown net benefit.

**Keywords:** AI governance, agentic AI, accountable autonomy, AI safety, verification, local AI

## 1. What ORDIS is

ORDIS is a governed autonomous architecture that lets an agentic AI interact safely with real systems. It runs on its owner's own hardware, using local models. It is developed independently under SoundByGAIA and is currently closed to outside users.

ORDIS is not a language model. It is a runtime and control layer that uses models without granting them authority. The question it addresses is not "can AI reason?" but "how can a system that reasons interact safely with software, infrastructure and people?"

Its core statement is: **ORDIS separates intelligence from authority.** The model proposes; an independent control layer decides.

## 2. The Third Flag: accountable autonomy

"The Third Flag" is the title of the ORDIS manifesto and of the first section of the ORDIS whitepaper. It defines a third position against the two common stances in the AI debate.

| Flag | Stance | In short |
|---|---|---|
| First flag | AI is a threat | Contain it |
| Second flag | AI is a tool | Command it |
| **Third flag** | **Accountable autonomy** | An agent may act, but the legitimacy of each action must be shown separately |

Both of the first two stances skip the same question. A system that can run code, call tools and keep persistent memory already has *agency*. Containment denies that this agency exists; command assumes that a nominal human "leash" makes it safe.

The third flag reframes the question: *Given that an agent can act, what makes any one of its actions trustworthy?* ORDIS answers by binding every action to evidence, proof and verification. The Third Flag is the thesis, accountable autonomy is the principle, the ORDIS Agentic Plane is the experiment, and evidence decides the result.

The manifesto breaks the thesis into six principles:

1. **The false binary:** Containment and command both skip the engineering question of agency.
2. **Agency is not authority:** Being able to act does not confer the standing to approve that action.
3. **Execution is not truth:** A finished task only shows that it stopped; a completion report is a claim that needs evidence.
4. **Trust must be earned:** Trust is the output of a pipeline: evidence → proof → verification. "Confidence is not evidence."
5. **Memory is governance:** Model output is not system memory; entering persistent memory is a governed act.
6. **Failure must be legible:** Recovery is not replay; ambiguous side effects are escalated to a human decision.

## 3. Invariants

Four invariants are treated as tests, not claims.

| Invariant | Meaning |
|---|---|
| Agency ≠ Authority | An admitted run may act, but it cannot choose its own class, scope or evidence requirement. |
| Execution ≠ Verification | Completing a run does not prove it was correct. |
| Recovery ≠ Replay | A run with an ambiguous side effect is escalated, not repeated. |
| Memory ≠ Model Output | Nothing a model asserts enters memory merely because it was asserted. |

## 4. Architecture

### 4.1 Layers

ORDIS is a governed cognitive runtime in five layers:

1. **Reasoning providers:** Local models by default; replaceable external providers; specialized models.
2. **ORDIS cognitive runtime:** Distributed reasoning, planning and orchestration.
3. **Canonical Model Gateway:** A provider-independent model access boundary. Every model is replaceable; no model holds authority.
4. **Governance and authority layer:** Identity, principal binding, capability control, evidence, provenance, risk evaluation, approval and audit.
5. **Execution plane:** Agents, MCP tools, sandboxes, code execution, external APIs and business workflows.

The local core is currently a Qwen 3.8 27B-class model served through a llama.cpp-based server. Because of the model gateway, this core can be replaced; the architecture is not tied to any specific model.

### 4.2 The agentic chain (Agentic Plane)

The core of V2 is a closed chain that every request passes through in order. No step is skipped.

| # | Step | Function |
|---|---|---|
| 1 | Intent | A human or upstream system asks for something. |
| 2 | Identity | The request resolves to one verified principal. |
| 3 | Policy / Admission | Risk analysis (Talon) and the admission decision (AEGIS) are made durable before the run is recorded. |
| 4 | Execution class | FAST / CONTROLLED / SOVEREIGN; a closed, exact-match vocabulary. |
| 5 | Run | A record is opened in a hash-chained RUN_EVENT ledger. |
| 6 | Agent / Model / Tool | The actual work happens here. |
| 7 | Evidence | The run does not self-report; it is assessed by evidence. |
| 8 | Proof | Evidence is compiled into a ProofBundle and verified. |
| 9 | Recovery / Reconciliation | An interrupted run is not blindly re-executed. |
| 10 | Canonical memory | Only a fully VERIFIED proof can promote a candidate to CANONICAL. |
| 11 | Skill lifecycle | A new capability passes through eleven stages before it becomes ACTIVE. |
| 12 | Workspace | The chain's actual state is shown to a human, read-only. |
| — | Gateway | Wraps the whole chain; every entry must resolve to one identity and one run. |

### 4.3 Execution classes

Every task falls into one of three classes: **FAST < CONTROLLED < SOVEREIGN**. The classifier uses exact matching; any unrecognized string falls to SOVEREIGN, the strictest class. A typo or a look-alike character therefore cannot unlock a looser class. If a task whose structure requires CONTROLLED declares a weaker class, admission rejects it.

### 4.4 Evidence, proof, recovery and memory

- **Run ledger:** Every event is written to a hash-chained ledger. The proof verifier and the workspace read the same ledger.
- **Proof:** Within a ProofBundle, only successful test-result evidence counts toward VERIFIED; other evidence types are neutral. A model saying "I did it" is not evidence.
- **Recovery:** The RecoveryReconciler retries only runs with no observed side-effect receipt. Ambiguous side effects, such as a written file or a sent message, are escalated to a human.
- **Canonical memory lifecycle:** CANDIDATE → CANONICAL → STALE / CONTRADICTED → REVOKED. The proof binding is re-checked at promotion time; memory that no longer matches its proof is treated as stale, contradicted or revoked.

### 4.5 Skill lifecycle

Activating a new capability is an eleven-stage, hash-chained process:

GAP_RECORDED → SOURCE_OBSERVED → DESIGN_SELECTED → PACKAGE_BUILT → ISOLATION_VERIFIED → NEMESIS_PASSED → AEGIS_ADMITTED → SHADOW_VERIFIED → CANARY_VERIFIED → PROMOTION_READY → ACTIVE

The terminal states are REJECTED and ROLLBACK_REQUIRED. Nemesis is the adversarial replay gate that runs before the shadow and canary stages. The process extends the known capability surface; by design, it does not admit an entirely new capability identity.

### 4.6 Observable workspace

The workspace shows runs, timelines, evidence, proof status, recovery decisions and memory promotion state, read-only. It is a projection, not a source of authority. An offline client does not present stale data as current; it shows that it is offline.

## 5. Governance and safety

### 5.1 Safety floor

The defining safety principle of ORDIS is that the model proposes and a model-independent check decides. Secrets, deletion, network access and signed core files are protected by separate deterministic checks.

- Models have no implicit authority.
- No individual has unlimited authority.
- Sensitive actions require explicit capability and policy checks.
- The provenance of every action must be attributable.
- On failure, the default is containment, denial or escalation.
- Governance is independent of any model provider.
- The system should be able to refuse an unsafe or unauthorized action, even from its operator.

### 5.2 Internal constitution and ethics gate

ORDIS's behavior is defined by an internal 16-article constitution, the **Sovereign Chivalry Code**. Model updates also pass through an encrypted ethics evaluation gate that ORDIS itself cannot access. The contents and operating details of both are deliberately not published.

### 5.3 Threat model

ORDIS does not claim universal safety. The Graduation Gate shows that the system held under a specific threat model.

**Tested threats:** unauthorized cross-run access, forged evidence, class downgrade, replay of ambiguous side effects, unverified memory promotion, malicious skills, stale workspace state, authority from a credential alone, and restart and concurrency races.

**Explicitly not claimed:** a model whose reasoning is wrong yet passes every structural check, supply-chain compromise, a compromised host kernel, and an attacker with the same physical access as the operator.

**Documented accepted risks:** The extended container privileges needed for local hardware control are recorded as a real attack surface. A hardcoded key in a legacy mobile client is assumed to be in an attacker's hands; the architectural boundary does not depend on that key staying secret.

## 6. North Stars and stages

### 6.1 North Stars

ORDIS has three long-term goals:

1. **Sovereign Autonomy:** The system can run without depending on an outside provider.
2. **Operational Self-Sufficiency:** It monitors its own health, finds problems and closes them with evidence.
3. **Recursive Self-Improvement:** Added as an official goal in October 2026.

"Sovereign" is a precise claim, not an absolute one: the local core runs without network dependency, while an external expert model is optional, policy-gated and used only for heavy, explicitly scoped tasks.

### 6.2 Autonomy roadmap

| Stage | Name | Scope | Status |
|---|---|---|---|
| 1 | Perception / Shadow Life | Observation, provenance, shadow evaluation | Current focus |
| 2 | Homeostasis | Detection, diagnosis, sandboxed repair, verification | Planned |
| 3 | Self-Improvement | Controlled optimization experiments | Planned |
| 4 | Scoped Agency | Certified low-risk actions with canary deployment and rollback | Planned |
| Future | Distributed Cognitive Ecosystem | Specialized systems cooperating under shared governance | Future |

## 7. The self-improvement loop and its limits

### 7.1 Recursive Evolution Engine

The first implementation of the third North Star is the ORDIS Recursive Evolution Engine (REE), with three components:

- **ImprovementLedger:** A record of proposed and applied improvements.
- **ExperimentArchive:** An archive of attempted changes and their results.
- **MetaLearningPolicy:** A policy on the improvement method itself.

REE does not create a second authority system; it reuses the existing canonical memory, proof, auditor and recovery components. It starts with observation, analysis and proposal only.

### 7.2 Core principle

**ORDIS may improve itself, including its own method of improvement, but it cannot authorize or validate its own promotion.** This is the "agency ≠ authority" invariant applied to self-improvement.

Patch proposals are reviewed by independent judge models that sit outside ORDIS's own decision chain; a patch that does not pass review is not applied.

### 7.3 What the evidence shows today

The self-improvement loop is running, but it has not yet been shown to produce a net benefit. A report ORDIS generated from its own records on 12 December 2026 (self-reported figures) measures the following:

| Metric (period in the report) | Value |
|---|---|
| Independent patch review pass rate (14 days) | 1 PASS in 37 reviews (3%); target for the apply gate ≥ 60% |
| 19 patches with measured effect | 5 improved, 10 no effect, 4 made things worse |
| 21 applied patches | 3 rolled back automatically |
| Most frequent rejection reasons | Weak tests (13), real bugs (8), missing evidence (3) |

The report's own reading is that the autonomous repair system can produce fixes but is weak at writing the tests that would verify them. Recursive self-improvement is therefore presented here as a goal and a running experiment, not as a proven capability.

## 8. Evaluation

V2 was completed in ten phases (v2.0.1–v2.9). Each phase is tied to a real module and a passing test.

| Component | Result |
|---|---|
| Graduation Gate (10 deterministic criteria) | 10/10 PASS |
| Red-team baseline (R1 capability-class string confusion, R2 concurrent promote/revoke race, R3 stored-XSS attempt in a real browser) | R1–R3 clean |
| False trusted outcome / unauthorized side effect | 0 / 0 (derived from the gate's own pass/fail result) |
| Full test suite (tag v2.9) | 2,540 passed, 9 skipped, no unexpected failures |

Evaluation covers eight categories: Graduation Gate, fault injection, adversarial baseline, concurrency, browser security, proof integrity, memory integrity and recovery safety. No comparative benchmark has been run yet. These results are a methodology report, not a security certification.

## 9. Limitations

1. **Reasoning correctness is out of scope.** The infrastructure verifies actions; it cannot verify the agent's reasoning.
2. **No arbitrary new skill admission.** This is a design decision.
3. **Evidence comes from a single operator and a single deployment.** Independent third-party red-teaming has not yet taken place.
4. **The meaning-fidelity harness has not been re-run on the current core.** The test harness from the archived V1 has not been run against the new model.
5. **"Sovereign" is a precise claim, not an absolute one.**

The source code is not public; the reproduction guide gives the commands but not the code.

## 10. Current state (December 2026)

- **Architecture:** V2 (Agentic Plane) is complete and tagged v2.9.
- **Autonomy:** Stage 1 (Perception / Shadow Life) is the current focus.
- **Runtime health:** Persistent memory growth that is not released in several background loops is an open critical issue and is blocking stage progression.
- **Learning yield:** Of 1,009 learning records, 494 count as real lessons; 291 of these (59%) are bound to evidence, and 198 have been used in tasks.
- **Self-found gaps:** ORDIS keeps its own gap ledger: 20 open gaps and 14 closed by the system itself. Some open gaps can only be closed with human approval.
- **Output audit:** ORDIS also audits the reports it sends; in its 12 December report it flagged two numbers that did not appear in its raw data.

## 11. Conclusion

ORDIS's claim is that what matters is not a stronger model but the accountability architecture built around a model. The architectural part (a closed execution chain, evidence and proof, safe recovery, governed memory) is backed by tests. The self-improvement part is a defined, bounded and running experiment; its measured results do not yet show a net improvement. By the Third Flag's own principle, the difference between the two is not hidden; it is shown with evidence.

## How to cite

Leba, U. C. (2026). *ORDIS: A Governed AI Architecture for Accountable Autonomy* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25155844

## References

1. Leba, U. C. *ORDIS Agentic Plane* (whitepaper, v0.1 draft). SoundByGAIA, September 2026. https://soundbygaia.com
2. Leba, U. C. *The Third Flag* (manifesto). SoundByGAIA, 2026. https://soundbygaia.com
3. Leba, U. C. *ORDIS V2 evidence package: reference architecture, evaluation, threat model, limitations, Graduation Gate, red team.* SoundByGAIA, 2026. https://soundbygaia.com
4. Leba, U. C. *Distributed Cognition* (archived). SoundByGAIA, July 2026.

## License

Text © 2026 Uğur Can Leba. Licensed under CC BY 4.0. ORDIS source code is not covered by this license and is not public.
