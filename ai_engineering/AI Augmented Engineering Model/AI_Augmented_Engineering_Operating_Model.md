# AI-Augmented Engineering Operating Model

**Version:** 1.0 — initial reference model  
**Status:** Draft for adaptation; not an approved enterprise policy  
**Audience:** DevOps, Platform Engineering, development, architecture, security, operations and delivery leadership  
**Basis:** Supplied `cicd.zip`, `AI Notes.zip`, and the documented outcomes of Exercises 1–4 discussed with the author.

## 1. Executive summary

**AI is an additional engineering capability that can be delegated activities across the existing SDLC, operating with appropriate context, verification and governance while humans retain accountability for consequential decisions.**

This model augments—not replaces—the existing six-phase lifecycle: **Requirements → Design → Build → Test → Release → Operate**. It is intentionally technology-agnostic: GitHub Copilot, GitHub Actions, MCP, AWS and Kubernetes are implementation examples rather than mandatory components. AI may assist with analysis, execute bounded engineering work or conduct authorised read-only investigations. Existing engineering standards, tests, security controls and human decision rights remain authoritative.

The operating pattern is **Delegate → Contextualise → Verify → Govern**, with feedback from operational outcomes. Use the simplest effective mix of human work, deterministic automation and AI. Do not introduce custom agent harnesses, mandatory multi-agent orchestration, AI-specific evaluation platforms or new approval stages without a demonstrated need.

## 2. Purpose, scope and non-goals

**Purpose:** Provide a reusable way to decide what engineering activities to delegate to AI, what context and permissions it needs, how to validate results, and who retains accountability.

**In scope:** AI assistance and authorised autonomous activity across the SDLC; repository instructions and execution procedures; tool integrations; risk-based guardrails; evidence and handoffs; selective adoption and improvement.

**Not in scope:** Replacing the SDLC; training or hosting foundation models; mandating a specific AI vendor; creating a separate AI bureaucracy; treating model instructions as enforceable access controls; requiring AI Evals where existing checks already establish correctness.

**Applicability:** This model is a proposed enterprise-neutral abstraction. The CICD repository's policies govern that repository specifically; its exact PR/Build selection and two-repository release process must not be imposed on unrelated projects.

## 3. Operating principles

| Principle | Practical meaning |
|---|---|
| Delegate | Give AI a bounded objective, expected outcome, relevant constraints and explicit authority. |
| Contextualise | Supply current, authoritative requirements, code, architecture, policies and operational evidence. |
| Verify | Use the existing acceptance criteria, engineering tests, logs, review and evidence; distinguish facts from hypotheses. |
| Govern | Enforce least privilege, protected actions and accountable human decision-making independently of the model. |
| Reuse before adding | Prefer existing tools, checks, documentation and workflows; add AI-specific mechanisms only for a real gap. |
| Preserve traceability | Retain the task, changes, validation, approvals, exceptions and final result in existing systems. |
| Improve from feedback | Convert operational findings and delivery lessons into prioritised engineering work. |

## 4. AI participation across the existing SDLC

| Phase | Typical human ownership | Suitable AI delegation | Required context | Appropriate verification and handoff |
|---|---|---|---|---|
| **Requirements** | BA/business owner decides needs and priorities | Identify ambiguity, ask clarifying questions, draft user stories and acceptance criteria | Business intent, stakeholders, existing capabilities, constraints | Stakeholder acceptance of requirements; approved backlog item |
| **Design** | Architect/engineering team owns consequential design decisions | Inspect current state, compare options, identify gaps, propose maintainable architecture | Approved requirements, repository, deployment, monitoring and standards | Evidence-based design review; approved technical approach |
| **Build** | Engineering owner accepts implementation | Make scoped code/configuration changes and prepare PRs | Approved scope, codebase, conventions, instructions, permissions | Build, static checks, reviewable PR and change evidence |
| **Test** | Team owns acceptance and quality decisions | Generate appropriate tests, investigate failures, remediate within scope | Acceptance criteria, test suite, logs, expected outcomes | Actual test outcomes and failure propagation; required checks |
| **Release** | Authorised release owner controls protected release decisions | Prepare readiness evidence, coordinate permitted release steps, investigate failures | Release policy, approved artefacts, deployment dependencies | Required approvals, immutable artefacts where applicable, deployment checks |
| **Operate** | Service owner/operations owns production risk | Read logs and telemetry, diagnose incidents, propose improvements or draft technical debt | Monitoring, logs, infrastructure, incidents, runbooks | Verified evidence, approved changes, backlog triage and feedback |

### Reference scenario: Java application health and availability

**Business intent:** “We need our Java application to provide better visibility into its health and availability.”

- **Requirements:** AI identifies questions about liveness/readiness, downstream dependencies, availability targets, dashboards, alerting, access and stakeholders. The BA resolves ambiguities and approves acceptance criteria.
- **Design:** AI inspects the existing Java application and authorised monitoring context read-only, identifies existing capabilities and gaps, and proposes options. A possible choice is framework-provided health endpoints integrated with existing monitoring, but that is a hypothesis until discovery confirms the environment.
- **Build:** AI implements only the approved changes and prepares a reviewable PR using existing repository conventions.
- **Test:** Existing unit/integration checks validate application behaviour; controlled monitoring checks verify alerting and dependency-failure scenarios that unit tests alone cannot prove.
- **Release:** Existing release and deployment controls apply; protected changes receive required approval.
- **Operate:** Monitoring detects failures deterministically. AI analyses evidence and may propose deduplicated, evidence-linked defect or technical debt tickets for human triage.

Avoid mandating a standalone `SPEC.md` or `TASKS.md` for every task. Use existing issues and acceptance criteria; create lightweight specifications when complexity or risk justifies them.

## 5. Delegation and autonomy

| Mode | Example | Boundary |
|---|---|---|
| Assist | Suggest questions in a requirements workshop | Human evaluates and decides. |
| Read-only investigation | Inspect AWS/Kubernetes networking or CI logs | Tool identities restrict changes; findings remain evidence-based. |
| Bounded execution | Implement Java changes, run tests, create Draft PR | Scoped repositories/files; required checks and protected review/merge remain. |
| Governed end-to-end execution | Coordinate multiple authorised steps through review handoffs | Agent cannot infer permission for protected actions; stop/escalate when authority or evidence is missing. |

Autonomy and privilege are separate: a long-running read-only investigation may be highly autonomous while having no write access. Task-specific permissions should be explicit, time-bounded where feasible and enforced by the platform.

## 6. Four-layer governance and guardrail model

| Layer | Role | Example from the supplied engineering framework |
|---|---|---|
| **1. Agent instructions** | Communicate authorised scope, prohibited behaviour, data handling and evidence expectations | `AGENTS.md`, applicable repository policies and task prompt |
| **2. Agent harness and MCP** | Mediate tool availability, tool approvals and execution behaviour | GitHub Copilot agent environment, configured MCP integrations and tool controls |
| **3. Infrastructure and engineering controls** | Independently enforce permissions and validate engineering outcomes | AWS IAM, Kubernetes RBAC, GitHub rulesets, Gradle/JUnit, security checks, CI/CD jobs |
| **4. Human governance** | Retain accountability for consequential decisions | Requirements/design approval, PR review/merge, protected release and production-change approval |

**Do not assume platform defaults are complete guarantees.** Confirm relevant Copilot/harness settings and the permissions behind MCP tools. A statement in `AGENTS.md` is guidance; IAM, RBAC and repository protections are enforceable boundaries.

### Minimum guardrails by risk

| Task risk | Minimum approach |
|---|---|
| Low: drafting questions or non-sensitive documentation | Approved AI service, appropriate data handling, human acceptance of useful output |
| Moderate: repository changes | Scoped authorisation, applicable instructions, PR, tests/scans, existing branch protection |
| High: production investigation/remediation | Least-privilege read-only discovery, protected write actions, operational evidence, explicit approval and rollback/incident controls |

**AI-specific failure modes to account for:** hallucinations and unsupported claims; stale or incomplete context; misleading green CI status; prompt injection in retrieved content; sensitive data disclosure; tool failures; out-of-scope execution; excessive retries or resource consumption. Address these with existing controls first and introduce additional checks only for a demonstrated gap.

## 7. Context and instruction architecture

The supplied CICD repository demonstrates a useful three-part separation:

| Artefact | Question answered | Responsibility |
|---|---|---|
| `AGENTS.md` | **WHAT** is permitted and required? | Scope, repository ownership, security expectations, evidence and approval policy |
| `SKILL.md` | **HOW** should the task be performed? | Reusable technical runbook and failure handling |
| Canonical engineering lifecycle | **WHEN and in WHAT ORDER?** | Dependency ordering, PR/release handoffs, validation stages |

These are **implementation examples**, not mandatory file formats for every team. Other platforms may provide equivalent policies, procedures and workflows. Use one authoritative location per requirement, concise cross-references and explanatory rationale where it prevents future maintainers from undoing an important control.

### Source-specific example

In `cicd.zip`, `AGENTS.md` requires explicit PR or Build Pipeline selection for relevant existing-pipeline work, limits changes to the selected scope, and permits only narrowly defined preliminary read-only instruction verification before selection. The shared `.github/skills/github-actions-development/SKILL.md` describes implementation and validation procedure. `.github/Canoncial Engineering Lifecycle.md` defines the standard 16-step CICD-first release sequence. These constraints are specific to the supplied CICD solution.

## 8. Verification, evaluations and evidence

**Use ordinary engineering validation for ordinary engineering outcomes.** If Java unit tests, Gradle execution, actual job logs and required checks establish the requested behaviour, do not create a second AI-specific test layer to repeat them.

| Output | Suitable verification |
|---|---|
| Requirements and design | Stakeholder/architect review against current evidence |
| Java change | Gradle/JUnit, relevant integration tests, code review |
| Reusable workflow | Actual workflow/job/step logs, known expected output and failure propagation |
| AWS/EKS diagnosis | Live authorised API evidence, connectivity observations and corroboration |
| AI-generated technical debt ticket | Real log/metric references, deduplication and backlog triage |

Use AI Evals when assessing **the AI system's behaviour** across variable tasks—such as repeated diagnostic correctness, instruction compliance or answer grounding—and only when the value justifies the maintenance. A gate may run these evaluations in CI/CD, but is not inherently required for every AI-generated change.

**Evidence rule:** Green status alone does not prove correct behaviour. Record expected versus observed results, executing steps, source timestamps/SHAs, limitations and any unverified findings. Do not promote or claim completion when required evidence is missing.

## 9. Practical case studies — Exercises 1–4

These are learning-exercise outcomes, not claims of general agent reliability or evidence that the same outcome will occur in another organisation.

| Exercise | Engineering use case | Demonstrated operating-model lesson |
|---|---|---|
| **1 — AI-delegated GitHub engineering (HITL/No-HITL)** | Develop a reusable file-listing composite action and integrate it into a Java PR pipeline | AI can perform bounded delivery work while repository policy, immutable releases and human PR boundaries remain in force. HITL checkpoints are a task-specific experimental choice, not a universal requirement. |
| **2 — AWS networking troubleshooting** | Use Copilot with a local AWS networking MCP integration to inspect AWS network controls | External tools supply current context; the model interprets evidence; AWS IAM independently controls permitted API operations. |
| **3 — EKS networking troubleshooting** | Diagnose Kubernetes NetworkPolicy, AWS security-group and NACL connectivity scenarios | Cross-layer evidence matters. The instructed and uninstructed tests both identified reported causes; added context principally improved explanation completeness in some scenarios, not uniformly speed. |
| **4 — Autonomous CI/CD remediation** | Investigate Java test failures and CI/CD test-failure propagation | Actual Gradle/JUnit evidence matters more than a green job; scoped remediation and coordinated CICD release/application adoption can proceed while humans retain protected review and merge decisions. |

**Exercise 4 nuance:** A historical run reported three failing tests while a Unit Tests job concluded success. This supported investigation of failure propagation, but historical results should not be represented as proof of a current failure without fresh evidence. The exercise also involved an unrelated security-policy finding that must not be conflated with the authorised remediation.

## 10. CICD implementation reference — 16-step lifecycle

The supplied canonical lifecycle is a **specific delivery pattern for shared CICD workflows consumed by application repositories**, not a universal SDLC replacement.

| Steps | Stage | Why it matters |
|---|---|---|
| 1–2 | Select, discover, plan | Establish explicit scope and current evidence before engineering work |
| 3–5 | Implement and locally validate | Isolate changes, preserve unrelated work and catch basic failures |
| 6–7 | Draft PRs and release classification | Make cross-repository dependencies visible; apply exactly one `release:patch/minor/major` label |
| 8 | Feature-branch integration validation | Inspect actual execution evidence before CICD promotion |
| 9–11 | CICD human review, merge, immutable release | Prevent an unreleased branch from becoming a permanent dependency |
| 12–13 | Application adopts published release and revalidates | Verify the actual version that the application will consume |
| 14–16 | Application review, merge, reporting | Preserve human approval, audit evidence and safe cleanup |

The source lifecycle says temporary branches are cleaned up when no longer referenced; the latest repository policy and Skill additionally require explicit authorisation for deletion. Apply the stricter explicit authorisation rule. Changes to governance files or protected workflows require their own task authorisation.

## 11. Adoption approach for a team or client

Start with a business problem rather than an AI tool. A small adoption path is:

1. **Select a bounded use case:** e.g., requirements clarification, read-only operational diagnosis or PR remediation.
2. **Check readiness:** approved AI service, data classification, repository/tool access, ownership and existing engineering checks.
3. **Define success in plain terms:** accepted requirements, correct diagnosis, functioning change, useful time saved or reduced rework; avoid speculative productivity percentages.
4. **Run a supervised pilot:** use current engineering processes and capture actual evidence and friction points.
5. **Adjust permissions and instructions:** only for observed gaps; preserve technical enforcement and accountable approvals.
6. **Expand selectively:** standardise the successful pattern through existing platform documentation and reusable tooling.

**Adoption challenges:** client investment and trust, data governance, access to relevant context, stakeholder acceptance, change management and operating ownership. Productivity attribution can be subjective; keep measurement proportionate and focus on useful business and engineering outcomes.

## 12. Ownership, change management and future extension

| Area | Suggested accountable owner | Review trigger |
|---|---|---|
| Business requirements | Business owner / BA | Requirement or acceptance criteria change |
| Engineering policy and access | Engineering leadership / security | New tools, permissions, risks or approval boundaries |
| Technical procedures | Platform/DevOps engineering | Repeated execution issue or improved reusable method |
| Lifecycle sequence | Engineering delivery owner | Handoff or release-order defect |
| AI provider and data use | Organisational AI/security owners | Vendor, retention or classification change |
| Evaluation and measurement | Relevant service/engineering owner | Evidence of inadequate existing validation |

**Future work, not prerequisites:** End-to-end Exercise 5 using the Java health-monitoring scenario; a lightweight client adoption playbook; selective AI Evals for non-deterministic diagnosis; periodic review of GitHub Actions/Copilot AI integration talks; and relevant AWS/Kubernetes certifications. Do not expand this model into a comprehensive policy until a real organisational need and accountable owner exist.

## 13. Source map and evidence limitations

**Directly inspected from `cicd.zip`:** `AGENTS.md`; `.github/skills/github-actions-development/SKILL.md`; `.github/Canoncial Engineering Lifecycle.md`; `README.md`; `ai_engineering/AI_Engineering_Framework_README.md`; and the repository's workflow/action directory structure. The archive also contains Java PR and Build reusable workflows, composite actions, and release automation.

**Directly inspected from `AI Notes.zip`:** Archive inventory, including the sample agent-repository harness structure and bundled learning references. The archive includes PDF/DOCX learning notes that were not exhaustively extracted for this initial operating-model draft; their contents are not treated as independently verified evidence here.

**Additional case-study context:** Exercise 1–4 outcomes and AI-SDLC/governance decisions established in our previous discussions. These provide learning context but are not substitutes for a current live repository or production-environment verification.

**Important limitations:** The supplied archive is a snapshot, not live GitHub configuration. GitHub ruleset settings, current IAM/RBAC permissions, latest workflow runs and the complete Java application repository were not independently verified for this document. Do not interpret the model as a security audit, formal compliance assessment or approval to change infrastructure.

---

**Core statement:** Keep the SDLC. Delegate bounded work to AI. Supply authoritative context. Verify real outcomes. Enforce critical restrictions outside the model. Preserve human accountability.
