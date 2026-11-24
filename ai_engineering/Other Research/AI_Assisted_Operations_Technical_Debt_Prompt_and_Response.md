# Original User Question

Can I use AI to analyse my solution during the operation phase and create technical debt items?
For example, review logs and create tickets for server errors, suggest logging improvements, etc

---

# Verbatim Assistant Response

# AI-Assisted Operations — Automated Technical Debt Discovery and Management

**Yes. This is an excellent use case for AI in the Operate phase of the SDLC, and I think it's potentially more valuable than simply using AI to troubleshoot individual incidents.**

You can use AI to continuously analyse application logs, infrastructure telemetry, monitoring alerts and operational trends to **identify defects, recommend improvements and create technical debt items in your work-management system**.

For example, an AI agent could:

- Analyse application logs and identify recurring HTTP 500 errors.
- Detect excessive warnings, exceptions or repeated retries.
- Identify missing or inadequate logging.
- Correlate application errors with recent deployments.
- Recommend improvements to error handling, observability and resilience.
- Create Jira or GitHub Issues containing evidence, impact assessments and suggested remediation.
- Identify recurring problems that warrant architectural improvements rather than one-off fixes.

This would extend your AI-Augmented SDLC from simply supporting operations to **using operational evidence to drive continuous engineering improvement**.

Importantly, I wouldn't redesign your SDLC to achieve this.

I'd introduce it as a capability within the existing **Operate → Requirements/Design/Build feedback loop**.

---

## 1. How It Would Work

Consider your Java application running in AWS.

You already have experience with GitHub Actions, AWS CloudWatch, Kubernetes and MCP integrations.

A possible architecture would be:

```text id="svtjnr"
                 JAVA APPLICATION
                        |
                        v
                APPLICATION LOGS
                        |
                        v
             CLOUDWATCH / LOG PLATFORM
                        |
                        v
             SCHEDULED ANALYSIS JOB
                        |
                        v
                AI ANALYSIS
                        |
             +----------+----------+
             |          |          |
             v          v          v
          ERRORS     LOGGING     TECHNICAL
         ANALYSIS   IMPROVEMENT    DEBT
             |          |          |
             +----------+----------+
                        |
                        v
               PROPOSED FINDINGS
                        |
                        v
              DEDUPLICATION / REVIEW
                        |
                        v
                JIRA / GITHUB ISSUE
                        |
                        v
               ENGINEERING BACKLOG
                        |
                        v
              REQUIREMENTS / DESIGN
                        |
                        v
                BUILD / TEST / RELEASE
```

The important point is that **AI doesn't need to monitor the application continuously itself**.

Your existing monitoring platform should continue performing deterministic monitoring and alerting.

AI can be invoked periodically or in response to significant events to analyse the evidence and identify opportunities for improvement.

This is usually simpler, cheaper and more maintainable than running an autonomous AI agent continuously.

---

# 2. Practical Example — Detecting HTTP 500 Errors

Imagine your Java application produces the following logs:

```text id="c6dxix"
2026-11-23 10:01:12 ERROR PaymentController
HTTP 500 - Failed to process payment

2026-11-23 10:01:12 ERROR PaymentService
java.sql.SQLTransientConnectionException:
Connection pool exhausted

2026-11-23 10:02:15 ERROR PaymentController
HTTP 500 - Failed to process payment

2026-11-23 10:02:15 ERROR PaymentService
java.sql.SQLTransientConnectionException:
Connection pool exhausted
```

A traditional monitoring solution might detect that HTTP 500 errors have increased and generate an alert.

An AI agent could go further.

It could analyse the logs and identify:

**Observation:** Repeated HTTP 500 responses are associated with database connection-pool exhaustion.

**Potential root cause:** The application may have insufficient database connections, long-running queries or connections that are not being released correctly.

**Operational impact:** Payment requests are failing.

**Recommended investigation:** Examine connection-pool metrics, database performance and connection lifecycle management.

**Potential technical debt:** Improve connection-pool observability, error handling and resilience.

Notice that the AI should distinguish between **observed evidence** and **hypotheses**.

The logs demonstrate connection-pool exhaustion. They don't independently establish why the pool was exhausted.

---

# 3. AI-Generated Technical Debt Ticket

The AI could automatically prepare a ticket.

For example:

### Jira / GitHub Issue

**Title:** Investigate recurring database connection-pool exhaustion causing HTTP 500 errors

| Field | Example |
|---|---|
| Type | Technical Debt / Reliability |
| Component | Java Application |
| Severity | High |
| Source | CloudWatch application logs |
| First observed | 23 November 2026 |
| Evidence | Repeated HTTP 500 responses and SQL connection-pool exceptions |
| Potential impact | Failed payment requests |
| Suspected cause | Database connection-pool exhaustion |
| Recommended action | Investigate pool configuration, query duration and connection management |
| Acceptance criteria | Identify the underlying cause and demonstrate that the relevant failure condition is addressed |

### Suggested ticket description

**Problem**

Application logs show repeated HTTP 500 errors associated with database connection-pool exhaustion.

**Evidence**

Multiple occurrences of `SQLTransientConnectionException` were observed during failed payment requests.

**Investigation required**

Review database connection-pool configuration, active connection usage, query execution times and connection lifecycle management.

**Suggested improvements**

- Introduce metrics for active, idle and pending database connections.
- Improve error handling when the connection pool is exhausted.
- Review connection timeout settings.
- Assess whether additional load or resilience testing is required.

**Acceptance criteria**

- Root cause identified and documented.
- Appropriate remediation implemented.
- Relevant tests completed.
- Monitoring can detect future connection-pool exhaustion.

**Important:** The ticket should not claim that increasing the pool size is the correct solution without further investigation.

That would be a hypothesis, not an established remediation.

---

# 4. Other Technical Debt AI Could Identify

This is where the approach becomes particularly useful.

| Category | What AI analyses | Potential technical debt item |
|---|---|---|
| **Application errors** | Repeated exceptions, HTTP 500 responses | Improve exception handling or resolve recurring defects |
| **Logging quality** | Missing context, inconsistent formats | Introduce structured JSON logging |
| **Observability** | Missing metrics, insufficient diagnostic information | Add application or dependency metrics |
| **Performance** | Slow requests, latency trends | Investigate inefficient queries or bottlenecks |
| **Reliability** | Repeated retries, timeouts, connection failures | Improve retry policies and resilience |
| **Security** | Security-related logs and findings | Investigate recurring authentication failures |
| **Infrastructure** | Resource saturation, restarts, scaling events | Review capacity and scaling configuration |
| **CI/CD** | Recurring pipeline failures and flaky tests | Improve pipeline reliability |
| **Maintainability** | Repeated operational workarounds | Automate recurring recovery procedures |
| **Documentation** | Repeated incidents with unclear recovery steps | Improve runbooks and troubleshooting documentation |

Some findings represent defects or incidents rather than technical debt. The classification should reflect whether the item concerns an immediate failure, an underlying design weakness or a longer-term improvement.

---

# 5. Detecting Logging Improvements

Your suggestion about logging improvements is particularly interesting.

AI can analyse whether existing logs provide sufficient information to diagnose operational problems.

For example:

### Current logging

```text id="g98t91"
ERROR: Database connection failed
```

This tells the engineer that something failed.

But it doesn't provide much diagnostic context.

AI might recommend:

```json id="7ybrys"
{
  "timestamp": "2026-11-23T10:01:12Z",
  "level": "ERROR",
  "service": "java-application",
  "component": "PaymentService",
  "event": "database_connection_failure",
  "correlation_id": "abc123",
  "error_type": "SQLTransientConnectionException",
  "duration_ms": 30000
}
```

This is an illustrative structured log.

The benefit is that operational teams can correlate failures across components and requests.

However, AI should also check that logging recommendations don't introduce sensitive information.

For example, avoid logging:

- Passwords.
- Authentication tokens.
- Personal information.
- Database connection strings containing credentials.
- Sensitive request payloads.

### How would AI identify the improvement?

It could compare observed log fields against an organisation's logging standards.

For example:

| Logging requirement | Observed | Assessment |
|---|---|---|
| Timestamp | Yes | PASS |
| Severity | Yes | PASS |
| Application/component | Yes | PASS |
| Correlation ID | No | Improvement |
| Error classification | No | Improvement |
| Sensitive data excluded | Requires inspection | Unverified |

The AI could then create a technical debt ticket recommending improved structured logging.

This is a good example of using AI to identify an engineering improvement rather than merely react to an incident.

---

# 6. How Would You Automate This?

I would start with a relatively simple architecture.

You don't need a complex agent framework.

### Option A — Scheduled analysis

A scheduled job runs periodically.

For example:

**Every 24 hours:**

1. Query CloudWatch Logs for relevant application errors.
2. Aggregate repeated errors.
3. Collect supporting metrics.
4. Provide the evidence to an AI model.
5. Ask the model to identify actionable findings.
6. Check for existing tickets.
7. Create draft issues or proposed backlog items.
8. Produce a summary report.

The scheduling and data collection can be deterministic.

AI is used for the analysis and recommendations.

### Option B — Event-driven analysis

An existing monitoring alert triggers the analysis.

For example:

```text id="6adh95"
CLOUDWATCH ALARM
       |
       v
EVENTBRIDGE / EVENT PROCESSOR
       |
       v
COLLECT RELEVANT EVIDENCE
       |
       v
AI ANALYSIS
       |
       v
PROPOSED TECHNICAL DEBT ITEM
       |
       v
JIRA / GITHUB ISSUE
```

This is useful when you want AI analysis to occur in response to meaningful operational events.

I would generally favour event-driven analysis for significant incidents and scheduled analysis for broader technical debt discovery.

---

# 7. How MCP Fits Into This Architecture

MCP is optional.

You could use an MCP server to give an AI agent access to:

- CloudWatch logs.
- AWS resource information.
- Kubernetes resources.
- GitHub Actions logs.
- Existing Jira or GitHub issues.

This is similar to what you explored in Exercises 2 and 3.

However, **you do not need MCP simply to retrieve logs or call an API**.

A conventional application could query CloudWatch using the AWS SDK, collect the relevant information and pass it to an LLM.

MCP becomes useful when you want a reusable tool interface that an AI agent can invoke dynamically.

For your first implementation, I would use whichever integration is simplest and already available.

---

# 8. How Would You Prevent Duplicate or Low-Quality Tickets?

This is one of the most important operational considerations.

Without controls, an AI system could generate large numbers of repetitive or low-value tickets.

I would introduce a small number of safeguards.

| Control | Purpose |
|---|---|
| Error aggregation | Group repeated occurrences into a single finding |
| Deduplication | Check existing open issues before creating new ones |
| Evidence requirement | Require actual logs or metrics |
| Confidence classification | Distinguish confirmed findings from hypotheses |
| Severity thresholds | Avoid creating tickets for insignificant events |
| Human review | Approve proposed backlog items initially |
| Rate limits | Prevent excessive ticket creation |

For example, instead of creating 200 tickets for 200 identical exceptions, the system could create one ticket containing:

- Number of occurrences.
- First and last observed timestamps.
- Affected service.
- Relevant error messages.
- Potential impact.
- Supporting evidence.

You also need to account for data privacy and retention. Logs may contain sensitive information, so redact or minimise them before sending them to an external AI service.

---

# 9. How This Fits Into Your Technology-Agnostic AI-SDLC

This is where the idea becomes particularly valuable.

Your SDLC remains:

**Requirements → Design → Build → Test → Release → Operate**

AI-assisted technical debt discovery creates a feedback mechanism:

```text id="urchrd"
                    OPERATE
                       |
                       v
               LOGS / TELEMETRY
                       |
                       v
                 AI ANALYSIS
                       |
                       v
              TECHNICAL FINDINGS
                       |
                       v
               ENGINEERING BACKLOG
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
```

This closes the loop between operational evidence and engineering improvement.

The approach is technology-agnostic.

For example:

| Generic capability | Possible implementation |
|---|---|
| Telemetry collection | CloudWatch, Azure Monitor, Splunk, Elastic |
| Scheduling | GitHub Actions, EventBridge, cron |
| AI analysis | An approved LLM or AI agent |
| Context retrieval | APIs, SDKs, MCP |
| Work management | Jira, Azure Boards, GitHub Issues |
| Engineering implementation | Existing SDLC |
| Verification | Existing tests, reviews and quality gates |

You don't need to redesign the SDLC.

You are improving the way operational findings become actionable engineering work.

---

# 10. How I Would Apply This to Your Previous Exercises

### Exercise 2 — AWS Networking

Instead of waiting for an engineer to ask why two EC2 instances cannot communicate, an AI-assisted analysis could review relevant connectivity evidence and propose an investigation ticket.

It should not assume that every denied connection represents a defect.

### Exercise 3 — EKS Networking

AI could analyse recurring pod restarts, failed readiness probes, service connectivity errors and relevant networking events.

It could create tickets recommending further investigation or improvements to observability.

### Exercise 4 — CI/CD Remediation

This is particularly relevant.

Your original problem involved failing Java tests that were incorrectly reported as successful.

An AI-assisted operational review of CI/CD logs could have identified:

**Observation:** Gradle reported failed tests while the GitHub Actions Unit Tests job concluded successfully.

**Potential ticket:** Correct CI/CD failure propagation so that failed tests result in failed required checks.

That is exactly the type of engineering improvement your proposed system could identify.

It could also identify recurring dependency-resolution failures, flaky tests and insufficient pipeline diagnostics.

---

# 11. My Recommended Starting Point

Given your preference for avoiding overengineering, I would start with a small proof of concept.

**Use your existing Java application and GitHub Actions environment.**

You already have the repositories, workflow logs and engineering governance.

### Initial scope

Analyse the last 20 completed Java PR Pipeline runs.

Have AI identify:

- Repeated Gradle failures.
- Flaky or inconsistent test outcomes.
- Missing or misleading failure reporting.
- Opportunities to improve logging and diagnostics.
- Recurring pipeline reliability problems.

Produce a report containing a maximum of five proposed engineering improvements.

Initially, I would **not allow automatic ticket creation**.

Review the findings manually to establish whether the recommendations are useful.

Once the results are consistently actionable, introduce draft GitHub Issues or Jira tickets with deduplication and human review.

This avoids building unnecessary infrastructure before proving the value.

---

# 12. Final Assessment

**Yes — AI-assisted technical debt discovery is a strong use case for the Operate phase of your AI-Augmented SDLC.**

It extends AI beyond responding to individual engineering requests.

Instead, AI can proactively examine operational evidence, identify recurring weaknesses and recommend improvements.

The important architectural distinction is:

**Monitoring tools detect events. AI interprets patterns and proposes improvements. Existing engineering processes determine what gets implemented.**

I would not replace your monitoring, alerting or issue-management systems.

I would use AI to connect them more effectively.

### My recommendation

Start with **read-only operational analysis and proposed technical debt reports**.

Then progressively introduce ticket creation once you have confidence in the quality of the findings.

Keep remediation and production changes within your existing governance framework.

**This would be an excellent example of AI supporting continuous improvement across the SDLC, particularly the feedback loop from Operate back into Requirements, Design and Build.**
