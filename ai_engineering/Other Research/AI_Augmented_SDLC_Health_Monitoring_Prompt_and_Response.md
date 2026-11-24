# Prompt

Could you please take this scenario 'We need our Java application to provide better visibility into its health and availability' and walk me through all of the phases with AI

---

# Response

# AI-Augmented SDLC — End-to-End Practical Walkthrough
## Scenario: Improving Java Application Health and Availability Monitoring

Let's take your scenario and walk through all six SDLC phases, demonstrating **what the human does, what AI does, what information AI needs, what it produces, and how we verify the outcome**.

I'll use the approach we've agreed on:

- Retain the existing six-phase SDLC.
- Use intent-driven development with lightweight specifications.
- Allow AI to investigate and recommend solutions rather than prescribe every implementation detail.
- Reuse existing engineering controls.
- Introduce human approval only where it adds value.
- Avoid unnecessary documentation, AI evaluation frameworks and multi-agent orchestration.

We'll also connect the example to your previous four exercises.

One important assumption: **this is a hypothetical implementation scenario, not an assessment of the current state of your Java repository.** Your application may already have some of the capabilities discussed.

---

# 1. The Starting Point — Business Intent

Imagine a business stakeholder approaches the engineering team with the following request:

> We need our Java application to provide better visibility into its health and availability.

That's the entire initial requirement.

The stakeholder hasn't specified:

- What application health means.
- How availability should be measured.
- Which monitoring technologies should be used.
- Whether existing capabilities can be reused.
- What operational information needs to be exposed.
- What constitutes a successful implementation.

This is an excellent candidate for AI-assisted requirements analysis.

The objective is to progress from this high-level business intent to a working, monitored application.

### Our SDLC

```text id="ng0lge"
BUSINESS INTENT
      |
      v
1. REQUIREMENTS
      |
      v
2. DESIGN
      |
      v
3. BUILD
      |
      v
4. TEST
      |
      v
5. RELEASE
      |
      v
6. OPERATE
      |
      v
OPERATIONAL FEEDBACK
      |
      +----> REQUIREMENTS / DESIGN
```

Throughout this walkthrough, we'll distinguish between **AI-generated recommendations** and **decisions that require human authorisation**.

---

# 2. Phase 1 — Requirements

## Objective

Translate the business intent into clear requirements and measurable success criteria.

This is where AI helps us understand **WHAT the business actually needs**, rather than immediately deciding HOW to build it.

## Step 1.1 — Human provides the business intent

The stakeholder supplies:

> We need our Java application to provide better visibility into its health and availability.

The engineer asks an AI assistant to analyse the requirement.

### Example AI prompt

> Analyse the following business requirement:
>
> "We need our Java application to provide better visibility into its health and availability."
>
> Identify ambiguities, missing requirements, relevant stakeholders and proposed acceptance criteria.
>
> Do not propose a technical implementation yet.
>
> Produce a lightweight Business Requirements Report.

Notice that the prompt deliberately prevents the AI from jumping straight into coding.

### Step 1.2 — AI analyses the requirement

The AI identifies several questions.

| Area | AI clarification question | Why it matters |
|---|---|---|
| Application health | What does healthy mean? | Running doesn't necessarily mean operational |
| Availability | How should availability be measured? | Determines monitoring requirements |
| Dependencies | Which external services are critical? | A dependency failure may affect application health |
| Monitoring | Is there an existing monitoring platform? | Avoids duplicating capabilities |
| Access | Who should see health information? | Determines security requirements |
| Alerting | Should operational teams receive notifications? | Determines operational behaviour |
| Reporting | Is historical availability reporting required? | Determines data-retention needs |

The AI should not invent answers to these questions.

It should present them to the relevant stakeholder.

## Step 1.3 — Human clarifies the requirements

For our example, let's assume the business owner confirms:

1. Operations must know whether the application is running.
2. Operations must know whether critical dependencies are available.
3. Existing monitoring capabilities should be reused where possible.
4. Health information must not expose sensitive data.
5. Operations should be alerted when the application becomes unavailable.
6. Availability should be measurable over time.

These become the agreed business requirements.

## Step 1.4 — AI produces the Business Requirements Report

The AI could produce a lightweight document.

### Example: `BUSINESS_REQUIREMENTS.md`

| ID | Business requirement |
|---|---|
| BR-001 | Operations must be able to determine whether the application is operational. |
| BR-002 | Critical dependency failures must be identifiable. |
| BR-003 | Health information must be accessible to authorised monitoring systems. |
| BR-004 | Sensitive application information must not be exposed. |
| BR-005 | Existing monitoring capabilities should be reused where practical. |
| BR-006 | Operations must receive alerts for application unavailability. |
| BR-007 | Historical availability must be measurable. |

### Acceptance criteria

At the business level, we might define:

- Operations can determine whether the application is available.
- Critical dependency failures are visible.
- Monitoring systems can retrieve application health information.
- Alerts are generated when defined availability conditions are breached.
- Historical availability can be reviewed.

These are deliberately technology-independent.

We haven't decided whether to use Spring Boot Actuator, CloudWatch, Prometheus or anything else.

### Human responsibility

The business owner reviews and approves the requirements.

AI assists with analysis, but the business owner remains accountable for what is required.

### Phase 1 outcome

| Item | Result |
|---|---|
| Input | Business intent |
| AI activity | Requirements analysis and clarification |
| Deliverable | Lightweight Business Requirements Report |
| Verification | Business stakeholder review |
| Decision | Requirements accepted |

**This is an example of AI-assisted Requirements Engineering.**

---

# 3. Phase 2 — Design

## Objective

Determine **HOW to satisfy the approved business requirements**, taking account of the existing application, infrastructure and engineering standards.

This is where AI can act as an architecture research and design assistant.

It is also where your previous experience with MCP becomes relevant.

## Step 2.1 — AI discovers the existing technical environment

Before recommending a solution, AI should inspect the current application and relevant infrastructure.

For your Java application, it might examine:

| Source | Information required |
|---|---|
| Java repository | Application framework, existing endpoints and dependencies |
| `build.gradle` | Spring Boot and monitoring dependencies |
| Application configuration | Existing health and monitoring settings |
| Deployment configuration | How the application is deployed |
| Infrastructure | Load balancers, compute resources and networking |
| Monitoring platform | Existing metrics, dashboards and alerting |
| Security configuration | Authentication, network restrictions and permissions |

This is similar to the **read-only context verification** you performed before Exercise 4.

The difference is that the agent is now investigating the existing architecture to inform a design, rather than investigating a known test failure.

### Example AI prompt

> Review the approved Business Requirements Report.
>
> Perform a read-only assessment of the Java application and its deployment environment.
>
> Identify existing health-monitoring capabilities, relevant dependencies, infrastructure integrations and engineering constraints.
>
> Recommend a solution that reuses existing capabilities where practical.
>
> Do not modify application code or infrastructure.
>
> Provide design alternatives, trade-offs and a recommended architecture.

### Where MCP fits

If the application is deployed in AWS, the AI could use an authorised MCP integration to inspect relevant infrastructure.

For example:

- EC2 or ECS configuration.
- Application Load Balancer target groups.
- CloudWatch monitoring.
- Existing alarms.
- Relevant IAM permissions.

This is the same general principle you explored during Exercises 2 and 3.

**MCP provides access to context and tools. It does not itself make the architectural decision.**

The AI uses retrieved evidence to inform its recommendation.

## Step 2.2 — AI evaluates potential solutions

Suppose the application uses Spring Boot.

The AI might identify several options.

| Option | Description | Advantages | Considerations |
|---|---|---|---|
| A | Custom Java health endpoint | Flexible implementation | Additional code and maintenance |
| B | Spring Boot Actuator | Reuses framework capabilities | Requires appropriate configuration |
| C | External infrastructure health checks | Minimal application changes | May not detect internal dependency failures |
| D | Combined application and infrastructure monitoring | Broader operational visibility | Requires integration and configuration |

The AI might recommend **Option D**, using Spring Boot Actuator for application health and an existing monitoring platform for operational visibility.

This is a hypothetical recommendation. The correct design depends on what the read-only discovery actually finds.

## Step 2.3 — AI proposes an architecture

For illustration, assume the organisation already uses AWS CloudWatch and the Java application is deployed behind an Application Load Balancer.

A possible architecture is:

```text id="zxws2q"
                  JAVA APPLICATION
                         |
                         v
                SPRING BOOT ACTUATOR
                         |
              +----------+----------+
              |                     |
              v                     v
        APPLICATION             DEPENDENCY
          HEALTH                  HEALTH
              |                     |
              +----------+----------+
                         |
                         v
                  HEALTH ENDPOINT
                         |
              +----------+----------+
              |                     |
              v                     v
       LOAD BALANCER          MONITORING
       HEALTH CHECK           INTEGRATION
              |                     |
              v                     v
       TARGET HEALTH          CLOUDWATCH
                                    |
                                    v
                              ALARMS / DASHBOARD
                                    |
                                    v
                              OPERATIONS TEAM
```

The exact monitoring integration depends on the deployment architecture. For example, an external collector may be needed to translate application health information into CloudWatch metrics.

The health endpoint should also distinguish between different health concepts where appropriate.

For example:

**Liveness:** Is the application process functioning?

**Readiness:** Is the application ready to serve traffic?

A temporary database outage should not automatically cause a liveness probe to restart an otherwise functioning application.

These are design considerations that the AI should identify.

## Step 2.4 — AI produces a lightweight specification

Once the design is agreed, the AI translates it into technical requirements.

### Example: `SPEC.md`

| ID | Technical requirement |
|---|---|
| TR-001 | The application must expose an appropriate health endpoint. |
| TR-002 | The health capability must distinguish application availability from critical dependency readiness. |
| TR-003 | Health information must not expose sensitive configuration. |
| TR-004 | The monitoring platform must collect relevant availability information. |
| TR-005 | Defined unavailability conditions must trigger alerts. |
| TR-006 | The solution must preserve existing application behaviour. |

### Technical acceptance criteria

- The health endpoint returns the expected status.
- A simulated critical dependency failure produces the expected readiness response.
- Monitoring detects the defined failure condition.
- An alert is generated under the agreed conditions.
- Sensitive information is not exposed.
- Existing application tests continue to pass.

Notice that the specification is still relatively lightweight.

We are defining observable behaviour, not documenting every line of implementation.

## Step 2.5 — Human reviews the design

The engineer or architect reviews:

- The proposed architecture.
- Reuse of existing capabilities.
- Security implications.
- Operational dependencies.
- Implementation complexity.
- Acceptance criteria.

For this example, assume the design is approved.

### Phase 2 outcome

| Item | Result |
|---|---|
| Input | Approved business requirements |
| AI activity | Technical discovery, research and design |
| Deliverables | Architecture proposal and lightweight `SPEC.md` |
| Verification | Engineering and architecture review |
| Decision | Design accepted |

**This is AI-assisted Solution Architecture and Design.**

---

# 4. Phase 3 — Build

## Objective

Implement the approved design using the existing engineering framework.

This is where your Exercises 1 and 4 become directly relevant.

You already demonstrated that GitHub Copilot can investigate repositories, implement changes, validate them and prepare PRs.

We would reuse that approach.

## Step 3.1 — Human delegates implementation

The engineer provides the approved specification.

### Example AI prompt

> Implement the approved Java Application Health Monitoring specification.
>
> Inspect the existing repository and follow the applicable engineering instructions.
>
> Reuse existing application capabilities where practical.
>
> Implement only the changes required to satisfy the approved specification.
>
> Preserve existing functionality, security controls and CI/CD behaviour.
>
> Execute appropriate local validation and prepare a reviewable pull request.
>
> Do not approve or merge the PR.

This is **intent-driven implementation bounded by a lightweight specification**.

## Step 3.2 — AI reads the engineering context

In your existing environment, the agent would read:

| Component | Responsibility |
|---|---|
| `AGENTS.md` | What the agent is permitted to do |
| `SKILL.md` | How relevant engineering activities should be performed |
| Canonical workflow | When and in what order applicable activities occur |
| `SPEC.md` | What this particular implementation must achieve |

The first three are reusable engineering context.

The specification is task-specific.

## Step 3.3 — AI implements the solution

Assuming the approved design uses Spring Boot Actuator, the agent might:

1. Confirm the existing Spring Boot version.
2. Check whether Actuator is already available.
3. Configure appropriate health endpoints.
4. Implement health indicators for critical dependencies where needed.
5. Restrict access to sensitive management endpoints.
6. Add or update relevant tests.
7. Update monitoring integration configuration.
8. Prepare the implementation for validation.

The exact changes should be determined from the existing codebase.

For example, if Actuator is already configured correctly, the agent should not create a duplicate health-monitoring implementation.

This is one of the benefits of allowing AI to investigate before coding.

## Step 3.4 — AI creates the PR

The agent prepares a pull request containing:

- The implemented changes.
- A summary of the solution.
- References to the requirements.
- Test evidence.
- Known limitations.
- Any required deployment considerations.

Your existing GitHub governance remains applicable.

### Phase 3 outcome

| Item | Result |
|---|---|
| Input | Approved specification |
| AI activity | Code implementation and configuration |
| Deliverable | Reviewable PR |
| Verification | Code review and initial automated checks |
| Governance | Existing repository rules |

**This is AI-assisted or autonomous software engineering, depending on the authority granted to the agent.**

---

# 5. Phase 4 — Test

## Objective

Verify that the implementation satisfies the approved requirements.

This phase illustrates an important principle from our AI Evals discussion:

**We don't need to create a separate AI evaluation framework merely because an AI agent implemented the solution.**

Use existing testing capabilities wherever possible.

## Step 4.1 — AI derives test scenarios from the specification

The AI examines the acceptance criteria and proposes test cases.

For example:

| Test | Scenario | Expected result |
|---|---|---|
| T-001 | Application is healthy | Health endpoint reports healthy |
| T-002 | Critical dependency becomes unavailable | Readiness reports the appropriate failure |
| T-003 | Dependency recovers | Readiness returns to healthy |
| T-004 | Unauthorised user requests sensitive health details | Access is denied or sensitive details are withheld |
| T-005 | Monitoring detects application unavailability | Defined alarm condition is met |
| T-006 | Existing application functionality is exercised | No unintended regression |

The AI could implement appropriate automated tests.

## Step 4.2 — Existing test tools execute validation

For your Java application, this could involve:

- JUnit tests.
- Gradle.
- Integration tests.
- Security scanning.
- GitHub Actions.

For monitoring integration, an additional controlled test may be required to verify that the monitoring platform actually receives health information and generates the expected alert.

A successful Java unit-test run alone cannot prove that external monitoring works.

## Step 4.3 — AI investigates failures

Suppose the tests reveal that the application reports healthy even when a critical dependency is unavailable.

The AI could:

1. Inspect the failing test.
2. Examine the health indicator configuration.
3. Identify the cause.
4. Implement an authorised correction.
5. Rerun the tests.
6. Update the PR evidence.

This is similar to Exercise 4.

## Step 4.4 — Existing quality gates enforce the outcome

Conceptually:

```text id="sxqaue"
       AI IMPLEMENTATION
               |
               v
          PULL REQUEST
               |
               v
        CI/CD VALIDATION
               |
       +-------+-------+
       |       |       |
       v       v       v
     BUILD   TESTS   SECURITY
       |       |       |
       +-------+-------+
               |
               v
        REQUIRED CHECKS
               |
       +-------+-------+
       |               |
       v               v
      PASS            FAIL
       |               |
       v               v
   PR REVIEW       REMEDIATION
```

There is no need to duplicate the existing tests with another AI-specific evaluation layer.

### Phase 4 outcome

| Item | Result |
|---|---|
| Input | Implemented solution and acceptance criteria |
| AI activity | Test generation, failure analysis and remediation |
| Deliverable | Verified implementation and test evidence |
| Verification | Existing automated tests and relevant integration checks |
| Governance | Mandatory quality gates |

**This is AI-assisted Quality Engineering.**

---

# 6. Phase 5 — Release

## Objective

Safely deploy the validated solution into the target environment.

This is another area where your previous work is directly relevant.

Exercise 1 demonstrated how AI can coordinate release activities while preserving human approval boundaries.

## Step 5.1 — AI assesses release readiness

Before release, the agent could review:

- Required CI/CD checks.
- Test results.
- Security scan outcomes.
- Deployment dependencies.
- Configuration changes.
- Monitoring integration requirements.
- Rollback procedures.

It could produce a concise release-readiness summary.

### Example

| Release criterion | Expected evidence |
|---|---|
| Build | Successful |
| Unit tests | Passed |
| Integration tests | Passed |
| Security checks | Required checks satisfied |
| Monitoring configuration | Validated |
| Deployment configuration | Reviewed |
| Rollback procedure | Available |
| Required approvals | Obtained |

These are proposed criteria, not actual results from your repository.

## Step 5.2 — Human approves the release

The appropriate authorised person approves the deployment according to organisational policy.

The level of approval should reflect the risk.

For example, enabling an existing health endpoint may be relatively low risk.

Changing production load-balancer health checks can have significant availability implications.

## Step 5.3 — AI assists with deployment

Depending on the deployment platform and granted permissions, AI could:

- Prepare release notes.
- Coordinate deployment steps.
- Inspect deployment logs.
- Monitor deployment progress.
- Identify failures.
- Recommend rollback when required.

The actual deployment can continue to be performed by existing deterministic automation.

AI does not need to replace your deployment pipeline.

## Step 5.4 — Post-deployment verification

After deployment, the team verifies that:

- The application is available.
- The health endpoint behaves correctly.
- Monitoring receives health information.
- Alerts work as expected.
- Existing application functionality remains operational.

### Phase 5 outcome

| Item | Result |
|---|---|
| Input | Validated implementation |
| AI activity | Release preparation, coordination and analysis |
| Deliverable | Deployed monitoring capability |
| Verification | Deployment and post-release checks |
| Governance | Existing release approvals |

**This is AI-assisted Release Engineering.**

---

# 7. Phase 6 — Operate

## Objective

Use the implemented capability to monitor application health, detect failures and support operational troubleshooting.

This is where Exercises 2 and 3 become particularly relevant.

You previously used AI and MCP integrations to investigate AWS and EKS networking problems.

The same principles apply here.

## Step 6.1 — Monitoring detects an issue

Suppose the application becomes unavailable.

The monitoring platform detects that the health checks are failing.

An alert is generated.

For example:

> Java application readiness checks have failed for three consecutive monitoring intervals.

This is an operational event.

It does not necessarily mean AI needs to be involved.

The monitoring platform should continue to detect and alert on failures independently.

## Step 6.2 — AI assists with incident investigation

An operations engineer asks:

> Investigate why the Java application is reporting unhealthy.

The AI can use authorised tools to retrieve relevant evidence.

For example:

| Source | Information |
|---|---|
| Application health endpoint | Current health status |
| Application logs | Exceptions and errors |
| Monitoring platform | Metrics and alarm history |
| Deployment platform | Deployment and instance status |
| AWS infrastructure | Relevant networking and infrastructure state |
| Recent releases | Changes preceding the incident |

This is similar to Exercise 2.

If the application runs on EKS, Kubernetes and AWS MCP integrations could also be useful, as demonstrated in Exercise 3.

## Step 6.3 — AI analyses the evidence

Suppose the application reports that a database dependency is unavailable.

The AI investigates:

- Database connectivity.
- Application configuration.
- Recent deployments.
- Relevant network controls.
- Dependency health.
- Error logs.

It then produces an evidence-based diagnosis.

For example:

> The application readiness check is failing because its configured database dependency is unavailable. Application logs show connection timeouts, and the monitoring platform recorded the failures beginning shortly after a network configuration change.

This is an illustrative diagnosis. A real investigation would need to verify that the evidence supports the conclusion.

## Step 6.4 — AI recommends remediation

The AI might recommend:

- Restoring database connectivity.
- Correcting an application configuration.
- Investigating a networking restriction.
- Rolling back a problematic deployment.

For production changes, the appropriate human approval and technical permissions remain in force.

The agent should not treat permission to investigate as permission to modify production infrastructure.

## Step 6.5 — Operational feedback

Suppose the incident reveals that the monitoring system detected the failure correctly but didn't provide enough diagnostic information.

That becomes a new improvement requirement.

For example:

> Improve health-monitoring diagnostics so operations can distinguish database connectivity failures from application configuration failures.

This feeds back into Requirements and Design.

### Phase 6 outcome

| Item | Result |
|---|---|
| Input | Monitoring alerts and operational telemetry |
| AI activity | Incident investigation and root-cause analysis |
| Deliverable | Diagnosis, remediation recommendation and operational report |
| Verification | Monitoring evidence and post-remediation health checks |
| Governance | Operational permissions and change approval |

**This is AI-assisted Operations and AIOps.**

---

# 8. The Complete End-to-End View

Now let's consolidate the six phases.

| Phase | Human responsibility | AI responsibility | Primary deliverable | Verification |
|---|---|---|---|---|
| **Requirements** | Confirm business needs | Analyse intent and clarify requirements | Business Requirements Report | Business approval |
| **Design** | Approve consequential architecture decisions | Research, inspect context and propose solutions | Architecture and lightweight specification | Architecture review |
| **Build** | Authorise implementation scope | Implement the approved solution | Code and PR | Code review and initial checks |
| **Test** | Own acceptance criteria | Generate tests and investigate failures | Validated implementation | Automated testing |
| **Release** | Authorise protected releases | Prepare and coordinate release activities | Deployed capability | Release and deployment checks |
| **Operate** | Own operational risk and remediation decisions | Investigate incidents and analyse telemetry | Operational findings | Monitoring and incident validation |

The central idea is that AI contributes to each phase, but **the nature of its contribution changes**.

During Requirements, AI primarily analyses and clarifies.

During Design, it researches and recommends.

During Build, it implements.

During Test, it helps verify and remediate.

During Release, it coordinates and analyses readiness.

During Operate, it investigates and supports incident response.

---

# 9. What Does the AI Need at Each Phase?

This is an important part of making the approach technology-agnostic.

The AI needs different context depending on the engineering activity.

| Phase | Context required |
|---|---|
| Requirements | Business objectives, stakeholder needs, constraints |
| Design | Approved requirements, existing architecture, technical standards |
| Build | Approved specification, repository context, engineering procedures |
| Test | Acceptance criteria, implementation, test strategy |
| Release | Validation evidence, release procedures, deployment dependencies |
| Operate | Telemetry, infrastructure state, incident history, operational procedures |

This is where **context engineering** becomes a cross-cutting capability across the entire SDLC.

Your `AGENTS.md`, `SKILL.md` and canonical workflow are examples of context engineering applied to Build, Test and Release.

The same principle can be extended to Requirements, Design and Operate without requiring those phases to adopt the same files.

For example, a Requirements Agent might need business policies and stakeholder documentation rather than a GitHub repository Skill.

The context should match the task.

---

# 10. Where Does Governance Fit?

I would not create a separate AI governance process for each SDLC phase.

Instead, establish common principles and apply them according to risk.

| Governance principle | Example |
|---|---|
| Authorisation | AI can only perform permitted actions |
| Least privilege | Read-only discovery does not require write permissions |
| Accountability | Humans remain responsible for consequential decisions |
| Verification | AI-generated outputs require appropriate validation |
| Traceability | Important decisions and changes have supporting evidence |
| Security | Existing security controls must not be weakened |
| Human oversight | Approval requirements reflect the risk of the action |

For example:

- Requirements analysis can generally proceed without a formal approval for every AI-generated suggestion.
- Architecture recommendations can be generated autonomously, but consequential decisions may require review.
- Code changes can be implemented autonomously within authorised scope.
- Existing CI/CD checks validate the implementation.
- Production infrastructure changes may require explicit approval.

This is consistent with what you learned during your HITL versus No-HITL experiments.

**Human involvement should be based on risk and accountability, not introduced automatically at every AI interaction.**

---

# 11. Do You Need Additional Documents?

Given your preference for simplicity, I would keep documentation minimal.

For this scenario, I would use:

| Artefact | Purpose | Required? |
|---|---|---|
| Business Requirements Report | Establishes the business objective and requirements | Yes, for this exercise |
| Architecture proposal | Documents the selected technical approach | Useful |
| Lightweight `SPEC.md` | Defines implementation requirements and acceptance criteria | Useful |
| `TASKS.md` | Tracks implementation activities | Optional |
| Existing `AGENTS.md` | Provides repository governance | Reuse |
| Existing `SKILL.md` | Provides engineering procedures | Reuse |
| Canonical workflow | Governs relevant CI/CD lifecycle activities | Reuse |
| Existing CI/CD reports | Provide validation evidence | Reuse |
| Operational documentation | Explains monitoring and incident response | Useful |

You don't need to maintain a separate document for every phase.

For a small implementation, the architecture proposal and specification could be combined.

Similarly, task tracking could remain in your existing issue-management system.

---

# 12. How This Relates to Your Previous Exercises

Your four exercises already provide practical experience across much of this lifecycle.

| Exercise | SDLC phase | What you demonstrated |
|---|---|---|
| **Exercise 1** | Build, Test, Release | AI-delegated GitHub engineering, reusable actions, validation and governed releases |
| **Exercise 2** | Operate | AWS networking investigation using AI and MCP |
| **Exercise 3** | Operate | EKS networking troubleshooting using Kubernetes and AWS context |
| **Exercise 4** | Build, Test, Release | Autonomous diagnosis, remediation, validation and release coordination |

The health-monitoring scenario would add explicit experience in:

**Requirements:** Translating business intent into approved requirements.

**Design:** Using AI to investigate an existing system and propose a solution.

It would also connect those phases to the engineering and operational activities you've already explored.

---

# 13. My Recommended Operating Model

For your technology-agnostic AI-Augmented SDLC, I would use the following model:

### At every SDLC phase

**1. Establish intent**

What outcome are we trying to achieve?

**2. Provide relevant context**

What information, standards and constraints does AI need?

**3. Define the AI's role**

Is AI analysing, recommending, implementing or investigating?

**4. Execute the activity**

Allow AI to perform the authorised work.

**5. Verify the outcome**

Use the most appropriate existing validation mechanism.

**6. Apply governance**

Enforce permissions, accountability and necessary approvals.

**7. Capture feedback**

Use the results to improve the current solution or future activities.

This model is independent of GitHub Copilot, AWS, GitHub Actions or any particular AI platform.

It also avoids requiring multiple agents or a dedicated AI Eval framework.

---

# 14. Final Assessment

Your Java application health-monitoring scenario demonstrates that AI can contribute meaningfully to all six phases of the SDLC.

The most important lesson is that **AI does not perform the same role in every phase**.

In Requirements, it helps translate business intent into requirements.

In Design, it evaluates technical options.

In Build, it implements the solution.

In Test, it helps validate the implementation.

In Release, it assists with deployment readiness and coordination.

In Operate, it supports monitoring, incident investigation and troubleshooting.

You don't need to redesign the six-phase lifecycle to achieve this.

Instead, you need a consistent way of determining **what AI should do, what context it needs, how its outputs are verified and what governance applies**.

### My recommendation

I would use this scenario as the reference example for your technology-agnostic AI-SDLC operating model.

It is particularly useful because it demonstrates the progression from:

**Business intent → Requirements → Architecture → Implementation → Validation → Release → Operations → Feedback**

And it reinforces the approach we've established throughout your learning programme:

**Start with intent, use lightweight specifications, reuse existing engineering controls, and introduce only the AI capabilities that provide measurable value.**

That is a practical foundation for incorporating AI across the entire SDLC without unnecessarily increasing engineering complexity.
