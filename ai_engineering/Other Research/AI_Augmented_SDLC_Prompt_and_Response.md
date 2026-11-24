# User Prompt (verbatim)

I want to learn how people are incorporating AI for the SDLC and if I need to redesign the SDLC for If we take the phases from this screenshot as an example. 
I can definitely see how you would incorporate AI into the Build, Test and Release phase but not the other phases

---

# AI-Augmented Software Development Lifecycle (AI-SDLC)
## How AI fits into Requirements, Design, Build, Test, Release and Operate

I think this is an important next topic for your learning programme, particularly given everything you've accomplished across Exercises 1–4.

**My recommendation is that you don't need to completely redesign your existing Software Development Lifecycle (SDLC) to incorporate AI. Instead, you should consider how AI can augment each phase while preserving the engineering controls, accountability and governance you already have.**

However, there is a distinction between two approaches:

1. **AI-Assisted SDLC:** AI helps engineers perform activities within the existing lifecycle.
2. **Agentic SDLC:** AI agents autonomously execute and coordinate activities across multiple lifecycle phases, subject to defined controls.

Your previous exercises have already demonstrated aspects of both.

The interesting opportunity now is to understand how AI can contribute to the entire lifecycle, not just writing code.

---

# 1. AI Across the Six SDLC Phases

Your screenshot shows the following lifecycle:

**Requirements → Design → Build → Test → Release → Operate**

This remains a perfectly valid high-level SDLC model.

AI can contribute to every phase.

| SDLC phase | Traditional engineering activities | How AI can contribute | Example from your exercises |
|---|---|---|---|
| **1. Requirements** | Gather requirements, understand business objectives, define acceptance criteria | Analyse business intent, identify ambiguities, generate user stories and lightweight specifications | Exercise 4: You provided the objective, and Copilot established the technical scope and investigated requirements |
| **2. Design** | Define architecture, select technologies, design integrations and workflows | Research architecture patterns, evaluate alternatives, propose designs and identify risks | Exercise 1: Copilot examined existing GitHub Actions conventions before implementing the composite action |
| **3. Build** | Develop application code, infrastructure and automation | Generate code, refactor, implement features and remediate defects | Exercises 1 and 4 |
| **4. Test** | Execute functional, integration, performance and security testing | Generate test cases, investigate failures, improve coverage and analyse results | Exercise 4: Copilot diagnosed and corrected the failing Java tests |
| **5. Release** | Package, approve, version and deploy software | Prepare PRs, analyse release readiness, generate release notes and coordinate releases | Exercise 1: Copilot coordinated the CICD release and Java application adoption |
| **6. Operate** | Monitor systems, troubleshoot incidents, maintain reliability | Investigate incidents, correlate telemetry, identify root causes and recommend remediation | Exercises 2 and 3: AWS and EKS networking troubleshooting |

Notice something important.

**Your Exercises 2 and 3 were predominantly examples of AI being incorporated into the Operate phase of the SDLC.**

You were using AI to investigate infrastructure and networking problems in an operational environment.

This is commonly associated with **AIOps (Artificial Intelligence for IT Operations)**.

Let's examine the phases you were less familiar with.

---

# 2. Requirements — From Business Intent to Engineering Specifications

This is where Intent-Driven Development and Spec-Driven Development become particularly relevant.

Traditionally, a business analyst, product owner or engineer gathers requirements and translates them into engineering work.

AI can assist with that translation.

## Example: A business requirement

Imagine a product owner says:

> We need our Java application to provide better visibility into its health and availability.

This is a business intent.

It doesn't specify the implementation.

An AI agent could help the engineer explore:

- What does application health mean?
- Should the application expose a health endpoint?
- What information should it return?
- Should the endpoint report dependency health?
- What security considerations apply?
- How will success be measured?

The AI could then propose a lightweight specification.

### Example specification

| Requirement | Description |
|---|---|
| Intent | Improve application health visibility |
| Functional requirement | Provide an application health endpoint |
| Availability | Endpoint must be accessible to authorised monitoring systems |
| Security | Do not expose sensitive configuration |
| Acceptance criteria | Health endpoint returns the expected status |
| Validation | Automated integration tests |
| Deliverable | Reviewable application PR |

The engineer reviews the proposed requirements and resolves ambiguities.

The AI can then decompose the specification into implementation tasks.

### Where AI adds value

AI is particularly useful for identifying requirements that may have been overlooked.

For example:

**Business requirement:** Provide a health endpoint.

**AI observation:** Should the endpoint report healthy when the application is running but its database is unavailable?

That's a valuable requirements clarification.

It may prevent an incorrect design from being implemented.

### Important distinction

AI should not independently invent business requirements and treat them as authorised.

It can propose requirements, identify gaps and ask clarifying questions.

**The business owner remains accountable for deciding what the system must achieve.**

---

# 3. Design — AI as an Architecture and Engineering Research Assistant

This is another area where AI can provide substantial value.

Design involves determining how requirements should be implemented.

Traditionally, engineers and architects evaluate:

- Architecture patterns.
- Technology choices.
- Integration requirements.
- Security controls.
- Scalability.
- Availability.
- Operational complexity.
- Cost.
- Maintainability.

AI can assist with those activities.

## Example: Designing an AWS-hosted application

Suppose the requirement is:

> Design a highly available Java application running on AWS.

You could ask an AI architecture agent to propose alternative solutions.

For example:

| Option | Architecture | Considerations |
|---|---|---|
| A | EC2 Auto Scaling + Application Load Balancer | Greater infrastructure management |
| B | ECS Fargate + Application Load Balancer | Managed container execution |
| C | Amazon EKS | Kubernetes flexibility with additional operational complexity |

The AI could compare these alternatives against your requirements.

It could also query relevant MCP servers to inspect your existing AWS environment.

### Potential multi-agent design process

This links directly to your interest in subagents.

```text id="bz322c"
                  ENGINEERING REQUIREMENTS
                            |
                            v
                     DESIGN AGENT
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
       RESEARCH AGENT   CONTEXT AGENT   SECURITY AGENT
             |              |              |
             v              v              v
       AWS Reference    AWS MCP Server   IAM / Security
       Architectures    Existing Infra   Requirements
             |              |              |
             +--------------+--------------+
                            |
                            v
                      DESIGN AGENT
                            |
                            v
                 PROPOSED ARCHITECTURE
                            |
                            v
                     HUMAN REVIEW
```

The Research Agent investigates architecture patterns.

The Context Agent retrieves information about the existing environment.

The Security Agent assesses relevant security requirements.

The Design Agent consolidates the findings into an architecture proposal.

The human architect reviews the recommendation.

### Potential deliverables

AI could help produce:

- High-level architecture diagrams.
- Component descriptions.
- Integration specifications.
- Architecture Decision Records (ADRs).
- Threat models.
- Cost estimates.
- Implementation plans.

**The key benefit is not that AI replaces the architect. It helps the architect research, compare and validate design alternatives more efficiently.**

---

# 4. Build — AI-Assisted and Agentic Software Engineering

This is the phase you're already most familiar with.

Your Exercises 1 and 4 demonstrated how an AI agent can:

- Inspect existing repositories.
- Understand engineering instructions.
- Investigate defects.
- Modify application code.
- Implement GitHub Actions.
- Execute validation.
- Prepare PRs.

Your existing framework provides the governance structure.

| Component | Role |
|---|---|
| `AGENTS.md` | Defines WHAT is permitted |
| `SKILL.md` | Defines HOW engineering activities are performed |
| Canonical workflow | Defines WHEN and in WHAT ORDER activities occur |
| Lightweight specification | Defines WHAT the specific task must achieve |
| GitHub Copilot | Executes authorised engineering work |
| GitHub Actions | Validates the resulting implementation |

You don't need to replace this architecture.

It already supports intent-driven engineering.

The next evolution would be introducing specialised subagents where task decomposition provides genuine benefits.

---

# 5. Test — AI-Assisted Quality Engineering

You've already explored this extensively through Exercise 4.

However, AI can contribute to testing beyond simply executing existing tests.

For example:

| Activity | AI contribution |
|---|---|
| Test design | Generate test scenarios from requirements |
| Unit testing | Propose and implement unit tests |
| Integration testing | Identify integration boundaries and test cases |
| Regression testing | Analyse code changes and recommend regression coverage |
| Test failure analysis | Investigate logs and identify likely causes |
| Security testing | Assist with interpreting findings |
| Test maintenance | Identify obsolete or duplicated tests |

### Example

Suppose the specification says:

> The health endpoint must return HTTP 503 when the database is unavailable.

An AI agent could generate test cases covering:

- Database available.
- Database unavailable.
- Database connection timeout.
- Unexpected database error.

The existing test framework would execute those tests.

The CI/CD pipeline would enforce the results.

This is where our previous discussion about AI Evals becomes relevant.

**You don't need a separate AI Eval framework merely because AI generated the tests or code.**

Your existing deterministic testing tools remain the appropriate mechanism for validating application behaviour.

---

# 6. Release — AI-Assisted Release Engineering

Your Exercise 1 already demonstrated a sophisticated example of AI-assisted release management.

You established:

- Coordinated CICD and Java application PRs.
- Human review and merge.
- Semantic versioning.
- Immutable release references.
- Application adoption of published reusable workflows.
- Post-release validation.

AI can assist with release preparation and coordination.

For example:

| Release activity | AI contribution |
|---|---|
| Release planning | Identify dependencies and release order |
| Change analysis | Summarise changes included in the release |
| Release notes | Generate release documentation |
| Risk assessment | Identify potential compatibility issues |
| Deployment readiness | Summarise build, test and security evidence |
| Rollback planning | Propose recovery procedures |
| Post-release validation | Analyse deployment and application health |

### Example from Exercise 4

Your CICD repository published release `v3.1.1`.

The Java application subsequently adopted that immutable release.

An AI agent could coordinate the release sequence while your GitHub rulesets and human approvals enforce the required governance.

This is an example of **AI-assisted release orchestration**.

The AI coordinates the process, but it doesn't need unrestricted authority to approve or merge changes.

---

# 7. Operate — AI-Assisted Operations and AIOps

This is where your AWS and EKS troubleshooting exercises fit.

The Operate phase includes:

- Monitoring.
- Incident detection.
- Troubleshooting.
- Root-cause analysis.
- Performance management.
- Capacity planning.
- Reliability engineering.
- Operational remediation.

AI can assist across these activities.

## Example: Exercise 3

You used GitHub Copilot with Kubernetes and AWS MCP integrations to investigate EKS networking failures.

That is an example of AI-assisted operational troubleshooting.

A more advanced architecture might look like this:

```text id="wzb8og"
                   MONITORING / ALERT
                           |
                           v
                    INCIDENT AGENT
                           |
             +-------------+-------------+
             |                           |
             v                           v
       KUBERNETES AGENT             AWS AGENT
             |                           |
             v                           v
       Kubernetes MCP               AWS MCP
             |                           |
             v                           v
       Pods / Services              VPC / SG / NACL
       NetworkPolicies              Routes / Subnets
             |                           |
             +-------------+-------------+
                           |
                           v
                    ROOT-CAUSE ANALYSIS
                           |
                           v
                    PROPOSED REMEDIATION
                           |
                           v
                     HUMAN APPROVAL
                           |
                           v
                    AUTHORISED CHANGE
                           |
                           v
                    POST-CHANGE CHECKS
```

This would extend your previous troubleshooting exercise into a more complete operational workflow.

The key distinction is that diagnosis and remediation have different risk profiles.

An agent may be permitted to inspect infrastructure autonomously but require explicit approval before changing production resources.

---

# 8. Do You Need to Redesign the SDLC?

**Not necessarily. I would distinguish between augmenting the SDLC and redesigning how work flows through it.**

Your six phases remain relevant.

AI doesn't eliminate the need for requirements, design, testing or operations.

However, it can change how work moves between those phases.

### Traditional SDLC

```text id="26x8yy"
Requirements
     |
     v
Design
     |
     v
Build
     |
     v
Test
     |
     v
Release
     |
     v
Operate
```

### AI-Augmented SDLC

```text id="t7bes9"
             HUMAN INTENT / REQUIREMENTS
                         |
                         v
                AI-ASSISTED DESIGN
                         |
                         v
                 AGENTIC BUILD
                         |
                         v
                 AUTOMATED TEST
                         |
                         v
                GOVERNED RELEASE
                         |
                         v
                AI-ASSISTED OPERATE
                         |
                         |
                         +------+
                                |
                                v
                     FEEDBACK INTO
                  REQUIREMENTS / DESIGN
```

In practice, both traditional and AI-augmented development can be iterative. AI does not introduce feedback loops for the first time; it can make them faster and more automated.

### What actually changes?

| Dimension | Traditional approach | AI-augmented approach |
|---|---|---|
| Requirements | Humans analyse and document | AI assists with analysis and specification |
| Design | Architects research and design | AI assists with research and alternative evaluation |
| Build | Developers implement | Agents assist or autonomously implement |
| Test | Engineers design and execute tests | AI assists with test generation and analysis |
| Release | Engineers coordinate releases | AI assists with release orchestration |
| Operate | Operations teams investigate incidents | AI assists with monitoring and diagnosis |
| Governance | Human and technical controls | Human and technical controls remain, with AI-specific risks addressed |

The underlying lifecycle remains recognisable.

**What changes is the allocation of work between humans, AI agents and deterministic automation.**

---

# 9. Where Intent-Driven and Spec-Driven Development Fit

This is where your recent learning connects to the broader SDLC.

Intent-driven development is particularly relevant to Requirements and early Design.

Spec-driven development becomes useful when requirements must be translated into explicit engineering contracts.

However, neither is limited to those phases.

| SDLC phase | Intent-driven example | Specification-driven example |
|---|---|---|
| Requirements | Improve application reliability | Define availability and recovery requirements |
| Design | Propose a secure AWS architecture | Define network boundaries and interface contracts |
| Build | Remediate failing tests | Implement a defined REST API contract |
| Test | Investigate unexpected failures | Execute tests against acceptance criteria |
| Release | Prepare the application for production | Verify release readiness requirements |
| Operate | Investigate degraded connectivity | Validate against defined operational SLOs |

Your preferred approach—**intent-driven development with lightweight specifications**—can work across the entire SDLC.

The level of specification should increase when the risk, complexity or need for precise interfaces increases.

---

# 10. How Multi-Agent Engineering Changes the SDLC

This is potentially the most significant architectural change.

Instead of one AI agent assisting with one phase, you could have an orchestrator coordinating specialised agents across multiple phases.

For example:

```text id="1lzfjh"
                      HUMAN ENGINEER
                            |
                            v
                      BUSINESS INTENT
                            |
                            v
                    ORCHESTRATOR AGENT
                            |
                            v
                  LIGHTWEIGHT SPECIFICATION
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
    RESEARCH AGENT     CONTEXT AGENT     DESIGN AGENT
          |                 |                 |
          +-----------------+-----------------+
                            |
                            v
                       CODING AGENT
                            |
                            v
                     TESTING AGENT
                            |
                            v
                    EXISTING CI/CD
                            |
                            v
                    GOVERNED RELEASE
                            |
                            v
                    OPERATIONS AGENT
                            |
                            v
                   OPERATIONAL FEEDBACK
```

This is an illustrative target architecture.

It doesn't mean every engineering task needs seven agents.

For a simple code change, a single Copilot agent may be more efficient.

For a complex engineering objective spanning AWS, Kubernetes, application code and CI/CD, specialised agents may provide useful separation of responsibilities.

---

# 11. What Would I Change in Your Existing Framework?

Given what you've already built, I would make relatively few changes initially.

| Existing component | Recommendation |
|---|---|
| `AGENTS.md` | Retain as the authoritative repository governance document |
| `SKILL.md` | Retain as the reusable engineering execution procedure |
| Canonical 16-step workflow | Retain for CICD engineering and release activities |
| GitHub Actions | Continue using existing build, test and security controls |
| GitHub rulesets | Preserve mandatory checks and human approval |
| Lightweight specifications | Introduce when requirements need clarification or shared context |
| Subagents | Introduce selectively for complex tasks |
| AI Evals | Use when evaluating agent behaviour adds value beyond existing engineering validation |

I would not attempt to turn your canonical 16-step CICD workflow into a universal SDLC.

That workflow governs a particular engineering and release process.

The six-phase SDLC is a broader model that includes business requirements, architecture, operations and feedback.

They operate at different levels.

**Your canonical workflow can remain a specialised engineering procedure within the Build, Test and Release phases of the broader SDLC.**

---

# 12. The Most Important Change: Human Accountability

One area I would explicitly design for is the division of responsibility between humans and AI.

| Activity | AI responsibility | Human responsibility |
|---|---|---|
| Business requirements | Analyse and propose | Confirm business intent and priorities |
| Architecture | Research and recommend | Approve significant design decisions |
| Implementation | Develop within authorised scope | Review consequential changes |
| Testing | Generate and execute tests | Own acceptance criteria and risk decisions |
| Release | Prepare and coordinate | Authorise protected releases |
| Operations | Investigate and recommend | Approve high-impact remediation |

This doesn't mean a human must approve every minor action.

The appropriate approval boundary depends on risk.

For example, a read-only EKS investigation can often proceed autonomously.

A change to production security groups should require stronger controls.

**The objective is not to introduce HITL everywhere. It is to retain meaningful human accountability at consequential decision points.**

This is consistent with what you learned during Exercise 1.

---

# 13. My Recommendation for Your Next Learning Stage

I would approach AI adoption across the SDLC in three stages.

### Stage 1 — AI-Assisted SDLC

Use AI within the existing lifecycle.

Examples include requirements analysis, architecture research, coding, testing and operational troubleshooting.

You have already demonstrated several of these capabilities.

### Stage 2 — Intent-Driven SDLC

Introduce lightweight specifications and allow AI agents to translate objectives into engineering tasks.

This builds directly on our recent discussion about intent-driven and spec-driven development.

### Stage 3 — Agentic SDLC

Introduce an orchestrator and specialised subagents where they provide genuine value.

For example, a Research Agent, Context Agent, Design Agent, Coding Agent and Validation Agent.

Keep existing deterministic engineering controls and risk-based human approval boundaries.

You could evaluate whether multi-agent orchestration improves efficiency, reliability or maintainability compared with your current single-agent approach.

---

# 14. Final Assessment

I wouldn't redesign your SDLC simply because AI is now involved.

**I would retain Requirements → Design → Build → Test → Release → Operate as your high-level lifecycle and progressively introduce AI capabilities within each phase.**

Your four exercises already provide practical examples:

| Exercise | Primary SDLC contribution |
|---|---|
| Exercise 1 — AI-Delegated GitHub Engineering | Build, Test and Release |
| Exercise 2 — AWS Networking Troubleshooting | Operate |
| Exercise 3 — EKS Networking Troubleshooting | Operate |
| Exercise 4 — Autonomous CI/CD Remediation | Build and Test, with Release coordination |

The two areas you haven't explicitly explored as standalone exercises are **Requirements and Design**.

Those are also the phases where your interest in intent-driven development, lightweight specifications, research agents and MCP-enabled context gathering becomes particularly relevant.

### The principle I would adopt

**Keep the SDLC. Evolve how work is performed within it.**

Use AI to accelerate requirements discovery, architecture research, implementation, validation and operations.

Use lightweight specifications to establish clear outcomes without unnecessary documentation.

Introduce specialised agents only when the complexity justifies them.

And preserve the existing engineering controls that already work.

**A particularly valuable next exercise would be to start with a business requirement rather than an existing technical problem, then use AI to progress through Requirements → Design → Build → Test → Release → Operate.**

That would allow you to explore the parts of the AI-augmented SDLC you haven't yet tested, while building directly on your existing GitHub Actions, AWS and EKS experience.
