# AI-Augmented SDLC — Operating Model: Prompt, Executive Summary and Verbatim Response

## Original User Prompt (Verbatim)

I want to simplify this and compare it to the traditional SDLC approach with the phases we discussed. I want to use the scenario and the responses you gave me in this markdown file as the basis for this exercise.&#x20;



Let's say a BA came to me and defined a business requirement of 'We need our Java application to provide better visibility into its health and availability'.



Before AI, we would sit together and discuss the requirement phase in detail and break it up into user stories and tasks which includes activities for the design phase.



All of this process is manual and it heavily relies on the experience of the team to think about the factors that should be considered (such as the ones you mentioned) and the following

1) What application health means?
2) Should downstream systems count?
3) What dashboards, reports monitoring and alerting do we have in place today and where's the gap?
4) How will this be presented to stakeholders and what does this mean for developers, testers, stakeholders and different roles



If I think about how to augment AI into this process. I see it as another tool, resource or 'AI Engineer' during this process.&#x20;



For example,

1) Requirements phase: it can help me to ask the right questions
2) Design Phase: it can help me to analyse 'What dashboards, reports monitoring and alerting do we have in place today and where's the gap?', compare solutions and what you mentioned in Phase 2 of the document
3) Build Phase: Exactly what you said in Phase 3 of the document where it builds the health endpoints, makes the changes, raises a PR, tests them and gives evidence (similar to what we demonstrated in Exercises 1-4)

The rest of the phases are obvious



So AI is basically just another member of the team that you can delegate these tasks too.

Is this a fair statement or is there more to it?

---

## Executive Summary — Revised Position

**AI is an additional engineering capability that can be delegated activities across the existing SDLC, operating with appropriate context, verification and governance while humans retain accountability for consequential decisions.**

The traditional six-phase lifecycle—**Requirements → Design → Build → Test → Release → Operate**—does not need to be replaced. AI can help business analysts identify missing questions, assist architects with technical discovery and option analysis, implement authorised changes, support testing and releases, and analyse operational evidence. The essential difference from a human team member is that AI requires deliberately supplied or retrieved context, independent verification of consequential outputs, and enforceable permissions. A maintainable, technology-agnostic operating model is **Delegate → Contextualise → Verify → Govern**. Reuse existing SDLC artefacts, engineering standards, CI/CD quality gates and human approvals rather than adding AI-specific processes without demonstrated benefit.

---

## Assistant Response (Verbatim)

# AI-Augmented SDLC — Is AI Simply Another Member of the Engineering Team?

## 1. Executive Summary

**Yes. I think your interpretation is fundamentally correct, and it's probably the simplest and most practical way to explain how AI can be incorporated into an existing Software Development Lifecycle.**

Rather than redesigning the SDLC around AI, you can treat AI as **another engineering capability available to the team**, much like a developer, tester, business analyst or architect.

The important distinction is that AI isn't literally another employee. It doesn't possess human accountability, professional judgement or independent authority. But from a **work delegation and execution perspective**, it can fulfil many of the same functions.

I would describe your approach as:

> **AI becomes an additional engineering resource that can assist with or execute activities throughout the existing SDLC, using the same requirements, engineering standards, validation processes and governance controls as the rest of the team.**

However, there are three important considerations beyond simply treating AI as another team member:

1. **Context:** AI needs access to the relevant information to perform its assigned work.
2. **Verification:** AI-generated outputs must be validated using appropriate engineering controls.
3. **Governance:** AI must operate within explicitly defined permissions and accountability boundaries.

These aren't entirely new concepts. They already exist in traditional software engineering.

The difference is how we implement them for AI.

---

# 2. Traditional SDLC vs AI-Augmented SDLC

Let's use your exact scenario:

**Business requirement:**

> We need our Java application to provide better visibility into its health and availability.

In the traditional approach, the BA would work with developers, architects, testers, operations engineers and other stakeholders to understand the requirement.

Together, they would identify the gaps, agree on a solution and break the work into user stories and implementation tasks.

AI doesn't fundamentally change that process.

**It changes who—or what—can perform some of those activities.**

| SDLC phase | Traditional approach | AI-augmented approach |
|---|---|---|
| **Requirements** | BA, engineers and stakeholders discuss requirements, identify ambiguities and create user stories | AI participates in requirements analysis, suggests questions, identifies gaps and drafts user stories |
| **Design** | Architects and engineers investigate existing systems, research options and propose a solution | AI investigates existing systems, retrieves context, compares alternatives and proposes designs |
| **Build** | Developers implement the approved solution | AI implements authorised changes, writes code and prepares PRs |
| **Test** | Testers and developers create tests, execute validation and investigate defects | AI generates tests, investigates failures and assists with remediation |
| **Release** | DevOps engineers coordinate releases and deployments | AI prepares releases, analyses readiness and coordinates authorised activities |
| **Operate** | Operations teams monitor systems and investigate incidents | AI analyses telemetry, investigates incidents and recommends improvements |

**The six phases remain unchanged.**

The activities remain largely the same.

The difference is that AI can now participate in performing them.

This is exactly the direction I would take for a technology-agnostic AI-SDLC operating model.

---

# 3. Requirements Phase — AI as a Business Analysis Assistant

Your example is particularly relevant here.

Traditionally, when the BA presents the requirement, an experienced engineer or architect asks questions such as:

- What does application health actually mean?
- Does it include downstream dependencies?
- What monitoring and alerting already exist?
- What are the gaps?
- Who needs access to the information?
- How should the information be presented?
- What does success look like?

The quality of this discussion depends heavily on the knowledge and experience of the people involved.

**AI can improve this process by acting as an additional participant that helps identify questions and considerations the team might otherwise overlook.**

### Example

The BA provides:

> We need our Java application to provide better visibility into its health and availability.

You ask AI:

> Analyse this requirement from the perspectives of a business analyst, solution architect, developer, tester and operations engineer.
>
> Identify ambiguities, missing requirements, operational considerations and questions that should be discussed with stakeholders.
>
> Do not propose an implementation yet.

AI might identify the following:

| Area | Question | Relevant stakeholder |
|---|---|---|
| Application health | What constitutes a healthy application? | BA / Operations |
| Dependencies | Should downstream systems influence health status? | Architect / Developer |
| Monitoring | What monitoring capabilities already exist? | Operations |
| Alerting | Who receives alerts and under what conditions? | Operations / Business |
| Reporting | Do stakeholders require historical availability reporting? | BA / Business |
| Security | Who can access health information? | Security / Architect |
| Testing | How will we validate dependency failures? | Tester / Developer |
| Availability | Are there agreed availability targets or SLAs? | Business / Operations |

### What's the benefit?

AI doesn't replace the requirements workshop.

It helps make the workshop more comprehensive.

An experienced engineer might already identify most of these questions.

A less experienced team might overlook some.

AI can help establish a more consistent starting point.

**This is particularly useful for improving requirements quality across engineering teams with different levels of experience.**

### What I wouldn't do

I wouldn't automatically create a lengthy Business Requirements Document, `SPEC.md` and `TASKS.md` simply because AI is involved.

If your existing process uses Jira user stories and acceptance criteria, continue using those.

AI can help produce them.

**The existing work-management system remains the source of truth.**

---

# 4. Design Phase — AI as an Engineering Research and Architecture Assistant

This is where I think AI can add significant value beyond simply generating documentation.

You mentioned:

> What dashboards, reports, monitoring and alerting do we have in place today, and where's the gap?

Traditionally, an engineer would investigate the existing environment.

They might:

1. Review the Java application.
2. Inspect existing monitoring tools.
3. Review infrastructure configuration.
4. Examine dashboards and alerts.
5. Identify missing capabilities.
6. Research potential solutions.
7. Propose an architecture.

This can be time-consuming.

### With AI

You could delegate much of that investigation.

For example:

> Review the approved health-monitoring requirements.
>
> Inspect the existing Java application, infrastructure configuration, monitoring dashboards and alerting capabilities using authorised read-only access.
>
> Identify existing capabilities and gaps against the requirements.
>
> Research appropriate implementation options.
>
> Recommend the simplest maintainable solution, reusing existing capabilities where possible.
>
> Provide evidence supporting your findings and explain the trade-offs.

This is similar to what you demonstrated in Exercises 2 and 3.

There, Copilot used MCP integrations to retrieve AWS and Kubernetes information.

Here, the objective would be to understand the existing application and monitoring architecture.

### Example output

Suppose AI discovers:

| Requirement | Existing capability | Gap |
|---|---|---|
| Application availability | ALB health checks | Basic availability only |
| Dependency health | No dependency-specific health indicators | Missing |
| Monitoring dashboard | Existing CloudWatch dashboard | Limited application-level visibility |
| Alerting | ALB unhealthy-target alarm | No application dependency alerts |
| Historical availability | Existing monitoring metrics | Reporting requirements not fully met |

These are hypothetical findings; the agent would need to inspect the real environment before reporting them.

AI could then recommend extending Spring Boot Actuator and integrating the relevant metrics with existing monitoring capabilities.

### What's different from the traditional approach?

The engineering activity is essentially the same.

The difference is that AI can perform much of the information gathering, comparison and initial analysis.

**The architect remains responsible for accepting the design, but AI can significantly reduce the research and discovery effort.**

This is a strong example of AI-assisted engineering rather than merely AI-generated documentation.

---

# 5. Build, Test, Release and Operate

I agree that these phases are more straightforward to understand because you've already demonstrated them.

| Phase | Example from your exercises | AI contribution |
|---|---|---|
| **Build** | Exercise 1 | Implement GitHub Actions functionality |
| **Test** | Exercise 4 | Investigate failing tests and implement remediation |
| **Release** | Exercises 1 and 4 | Coordinate PRs, versioned releases and application adoption |
| **Operate** | Exercises 2 and 3 | Investigate AWS and EKS networking failures |

Your existing framework already supports these activities.

For example, during Build:

- The engineer provides the objective and authorised scope.
- Copilot reads the relevant engineering context.
- Copilot implements the changes.
- Existing CI/CD controls validate the result.
- Humans retain mandatory PR review and merge authority.

There's no need to redesign that process simply because AI performs the implementation.

Similarly, during Operate, AI can analyse monitoring information and recommend improvements.

Your recent idea about using AI to review logs and generate technical debt tickets is another example of AI acting as an additional engineering resource.

---

# 6. Where AI Is Different From a Human Team Member

This is the one area where I would qualify your statement.

**AI can be treated like a team member for task delegation, but not for accountability, trust or access management.**

There are several differences.

| Dimension | Human engineer | AI agent |
|---|---|---|
| Accountability | Can be personally accountable for decisions | Accountability remains with people and the organisation |
| Context | Builds knowledge through experience and ongoing participation | Requires relevant context to be supplied or retrieved |
| Reliability | Can make mistakes | Can make mistakes and generate plausible unsupported claims |
| Permissions | Uses assigned identity and access rights | Requires controlled tool access and appropriately scoped credentials |
| Decision-making | Exercises professional judgement | Produces recommendations or actions based on model behaviour and available context |
| Validation | Work requires appropriate review and testing | Work requires appropriate review and testing |
| Availability | Limited by working hours and workload | Can execute on demand, subject to infrastructure and service limits |
| Consistency | Varies with experience and individual judgement | Can vary between executions, even with similar inputs |

The main architectural implication is that **AI should not be granted authority simply because it has been assigned responsibility for a task**.

For example, an AI agent can be delegated responsibility for preparing a production deployment.

That doesn't mean it should automatically have permission to approve and execute the deployment.

This is similar to segregation of duties in traditional engineering governance.

---

# 7. The Three Additional Capabilities You Need

If I were incorporating AI into an existing enterprise SDLC, I would focus on three capabilities.

## A. Context Engineering

AI needs access to the information required to perform its assigned task.

For example:

| SDLC phase | Relevant context |
|---|---|
| Requirements | Business objectives, policies, existing requirements |
| Design | Architecture, infrastructure, standards, monitoring configuration |
| Build | Source code, engineering conventions, specifications |
| Test | Acceptance criteria, test suites, test reports |
| Release | Release procedures, deployment dependencies, validation evidence |
| Operate | Logs, metrics, alerts, incident history |

Your `AGENTS.md`, `SKILL.md` and canonical workflow are practical examples of context engineering.

But those particular files aren't necessarily required across every SDLC phase.

The general principle is:

**Provide the AI with relevant, authoritative context for the task it has been delegated.**

## B. Verification

AI-generated outputs need appropriate validation.

However, as we discussed previously, this doesn't necessarily require a new AI Eval framework.

For example:

| AI activity | Verification |
|---|---|
| Requirements analysis | BA and stakeholder review |
| Architecture recommendation | Architecture review |
| Code implementation | Tests, code review and security scans |
| Test generation | Test execution and coverage assessment |
| Release preparation | Existing release checks |
| Incident investigation | Actual telemetry and operational evidence |

**Reuse existing engineering verification wherever possible.**

## C. Governance

AI must operate within defined boundaries.

Examples include:

- Read-only access during discovery.
- Scoped repository permissions during implementation.
- No unauthorised production modifications.
- Mandatory approval for consequential changes.
- Existing quality and security controls remain enforced.

Your HITL versus No-HITL experiment demonstrated that human intervention doesn't need to occur after every engineering activity.

Instead, it should occur at meaningful governance boundaries.

---

# 8. Do You Need an AI-Specific SDLC?

**My recommendation is no.**

I wouldn't introduce a separate AI-SDLC that duplicates the traditional lifecycle.

Instead, I would describe the approach as:

## AI-Augmented SDLC

The existing SDLC remains the foundation.

AI becomes an additional execution capability within each phase.

Conceptually:

```text id="vrqcl7"
                  ENGINEERING TEAM
                        |
        +---------------+---------------+
        |                               |
        v                               v
   HUMAN RESOURCES                 AI CAPABILITY
        |                               |
        +---------------+---------------+
                        |
                        v
                EXISTING SDLC
                        |
                        v
                   REQUIREMENTS
                        |
                        v
                     DESIGN
                        |
                        v
                     BUILD
                        |
                        v
                      TEST
                        |
                        v
                    RELEASE
                        |
                        v
                    OPERATE
                        |
                        v
                    FEEDBACK
```

Both humans and AI contribute to the same engineering process.

The distinction is which activities are delegated, what authority is granted and how the outputs are verified.

This is much simpler than creating a parallel AI-specific development lifecycle.

---

# 9. What Would Actually Change in an Organisation?

This is where I think the practical implications become clearer.

You wouldn't necessarily need to change the SDLC phases.

Instead, you would update how work is allocated and executed.

| Area | Traditional approach | AI-augmented approach |
|---|---|---|
| Team responsibilities | Tasks assigned to engineers | Appropriate tasks can also be delegated to AI |
| Requirements workshops | Humans identify questions and gaps | AI helps identify additional questions and gaps |
| Architecture discovery | Engineers manually inspect systems | AI assists with evidence gathering and analysis |
| Implementation | Developers write code | AI can implement authorised changes |
| Quality assurance | Existing testing and reviews | Existing testing and reviews remain |
| Governance | Permissions and approvals | Permissions and approvals extended to AI execution |
| Engineering standards | Coding standards and runbooks | Standards made accessible to AI |
| Knowledge management | Documentation for humans | Documentation structured for both humans and AI |

The most significant changes would be in **task delegation, context availability and permissions**, not the lifecycle itself.

---

# 10. Is There Anything More to It?

Yes, but I wouldn't overcomplicate the initial operating model.

There are two additional considerations worth understanding.

### 1. AI can work across traditional role boundaries

A human engineer may specialise in development, testing, architecture or operations.

An AI system can assist with activities across those domains, provided it has the necessary context and tools.

For example, the same AI assistant could:

- Analyse a business requirement.
- Inspect an existing application.
- Research an architecture.
- Implement code.
- Generate tests.
- Investigate deployment failures.

This can reduce handoff effort.

However, the AI's ability to perform activities across domains doesn't eliminate the need for specialist review when appropriate.

### 2. AI can make existing processes more continuous

Traditionally, some engineering activities happen at scheduled points.

For example:

- Architecture reviews during Design.
- Code reviews during Build.
- Operational reviews after incidents.
- Technical debt assessments during planning.

AI can make some of these activities easier to perform more frequently.

For example, operational logs could be periodically analysed to identify potential technical debt.

That feedback could produce new backlog items for the Requirements phase.

This doesn't require a new SDLC.

It improves the feedback loop within the existing lifecycle.

---

# 11. My Recommended Operating Model

I would simplify the technology-agnostic framework we've been discussing to four principles.

| Principle | Description |
|---|---|
| **1. Delegate** | Identify SDLC activities where AI can assist or execute work |
| **2. Contextualise** | Provide the information, standards and constraints needed |
| **3. Verify** | Validate AI outputs using existing engineering controls |
| **4. Govern** | Enforce permissions, accountability and approval boundaries |

That's essentially the operating model.

You don't need to mandate:

- A separate AI-specific SDLC.
- A new specification document for every task.
- A dedicated AI Eval framework.
- A new governance process for every SDLC phase.
- A complex orchestration architecture.

Those capabilities can be introduced selectively when there's a demonstrated need.

---

# 12. Final Assessment

**Your statement is fair: AI can be treated as another engineering resource that participates in the existing SDLC.**

I would make one small adjustment to the wording.

Rather than saying:

> AI is another member of the engineering team.

I would say:

> **AI is an additional engineering capability that can be delegated activities across the existing SDLC, operating with appropriate context, verification and governance while humans retain accountability for consequential decisions.**

That is more technically accurate and suitable for an enterprise operating model.

It also aligns with your previous exercises.

Exercise 1 demonstrated AI-delegated engineering.

Exercises 2 and 3 demonstrated AI-assisted operational investigation.

Exercise 4 demonstrated autonomous defect remediation.

Your health-monitoring example extends those principles into Requirements and Design.

### My recommendation

**Keep the traditional SDLC. Introduce AI as another engineering resource. Apply existing standards and controls.**

Focus on identifying where AI provides measurable value rather than introducing new processes simply because AI is involved.

The core operating model can be expressed in four words:

**Delegate → Contextualise → Verify → Govern**

I think that's a strong, maintainable and technology-agnostic foundation for incorporating AI into the SDLC.
