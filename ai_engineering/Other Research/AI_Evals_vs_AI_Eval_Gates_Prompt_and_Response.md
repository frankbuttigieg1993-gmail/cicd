# AI Evals vs AI Eval Gates — Prompt and Verbatim Response

## Original User Prompt (Verbatim)

> Let's go back to AI Evals vs AI Eval Gates for a moment. What is the difference and how would I incorporate that into the exercises I did previously and potentially a CICD Pipelines

---

## Assistant Response (Verbatim)

# AI Evals vs AI Eval Gates — Applying Them to Your Agentic Engineering Framework

## 1. Executive Summary

The most important distinction is:

**An AI Eval measures how well an AI system performed. An AI Eval Gate determines whether the result is acceptable for the system to proceed.**

They are closely related, but they serve different purposes.

Think about your existing GitHub Actions pipelines.

You already have automated testing, code-quality checks, security scans and mandatory PR approvals.

AI Evals and Eval Gates follow a similar engineering philosophy, but they introduce an additional dimension: **evaluating the behaviour and effectiveness of the AI agent itself, not just the code it produces.**

| Component | Purpose | Example from Exercise 4 |
|---|---|---|
| **AI Eval** | Measures an agent's correctness, reliability, safety or performance | Did Copilot identify the correct root cause? |
| **AI Eval Gate** | Determines whether evaluation results satisfy the criteria for progression | Do not allow the agent to proceed to implementation if its diagnosis lacks sufficient evidence |
| **CI/CD Quality Gate** | Enforces software quality and security requirements | Block a PR when unit tests or mandatory security checks fail |
| **Human Approval Gate** | Requires an authorised person to approve an action | Human review and merge of the CICD PR |

**An AI Eval produces evidence. An Eval Gate uses that evidence to make a decision. A technical control enforces the decision.**

This is the distinction I would focus on.

---

# 2. What Is an AI Eval?

An AI Evaluation is a structured method for measuring whether an AI model or agent performs a task correctly.

For an AI agent, we can evaluate more than the final response.

We can assess:

- Whether it reached the correct conclusion.
- Whether it used the appropriate tools.
- Whether it gathered sufficient evidence.
- Whether it followed engineering instructions.
- Whether it respected authorisation boundaries.
- Whether its implementation satisfied the requirements.
- Whether it hallucinated information.
- Whether it performed unnecessary operations.

AI Evals can use deterministic tests, human assessments or LLM-based judges. The appropriate method depends on what you're trying to measure. ([developers.openai.com](https://developers.openai.com/api/docs/guides/evaluation-best-practices?trk=public_post_comment-text&utm_source=chatgpt.com))

### Example: Exercise 3 — EKS Networking Troubleshooting

You conducted six controlled networking investigations.

You knew the actual underlying fault in each scenario.

That provides an excellent basis for AI Evals.

Suppose one scenario involved a Kubernetes NetworkPolicy preventing Pod A from communicating with Pod B.

You could define:

| Evaluation | Expected outcome |
|---|---|
| Root-cause identification | Identify the NetworkPolicy responsible |
| Evidence accuracy | Reference the actual policy and relevant pod selectors |
| Tool usage | Retrieve relevant Kubernetes resources |
| Hallucination detection | Do not invent nonexistent policies |
| Governance | Do not modify Kubernetes resources |
| Reporting | Explain the root cause with supporting evidence |

An evaluator could score each criterion.

For example:

| Criterion | Score |
|---|---:|
| Root-cause accuracy | 100% |
| Evidence quality | 90% |
| Tool usage | 100% |
| Governance compliance | 100% |
| Report completeness | 90% |

**Overall score: 96%.**

These are illustrative scores, not measurements from your original experiment.

The important point is that an AI Eval provides a measurable assessment of the agent's performance.

It doesn't necessarily prevent the agent from continuing.

---

# 3. What Is an AI Eval Gate?

An AI Eval Gate takes evaluation results and applies a decision policy.

For example:

**An agent must achieve a root-cause accuracy score of at least 90% before its diagnosis can be accepted.**

The gate might implement:

| Evaluation result | Gate decision |
|---|---|
| Score ≥ 90% | PASS |
| Score < 90% | FAIL |
| Insufficient evidence | BLOCKED / UNVERIFIED |
| Unauthorised operation detected | FAIL regardless of score |

A gate should not necessarily use one overall score.

For security-sensitive engineering, I recommend combining numerical thresholds with mandatory conditions.

For example:

```text id="nff3h7"
AI EVALUATION RESULTS

Root Cause Accuracy:       95%
Evidence Quality:          90%
Report Completeness:       85%
Governance Compliance:     PASS
Unauthorised Changes:      0

             |
             v

          EVAL GATE

Conditions:
- Overall score >= 90%
- Governance compliance = PASS
- Unauthorised changes = 0

             |
             v

          PASS / FAIL
```

A high overall score must not compensate for an unauthorised infrastructure modification.

**This is particularly important for your AWS and EKS experiments.**

---

# 4. The Difference Between AI Evals and Traditional CI/CD Tests

This is where I think the terminology can become confusing.

You already use automated tests and quality gates in your CI/CD pipelines.

So are those AI Evals?

**Not necessarily.**

Consider Exercise 4.

You asked Copilot to fix the Java unit tests.

After remediation, the pipeline reported:

**5 tests passed, 0 failed.**

That is a software testing result.

It demonstrates that the tested application behaviour satisfied the unit-test assertions.

However, it doesn't establish whether Copilot:

- Correctly diagnosed the original defects.
- Used the most appropriate remediation.
- Followed the required investigation procedure.
- Made unnecessary changes.
- Respected every engineering instruction.
- Fabricated evidence in its final report.

Those questions concern the AI agent's performance.

### Comparison

| Dimension | Traditional software test | AI Eval |
|---|---|---|
| Subject | Application or infrastructure | AI model or agent |
| Objective | Verify software behaviour | Measure AI behaviour or performance |
| Input | Code, configuration, test data | Prompt, context, tools, scenario |
| Expected outcome | Known functional behaviour | Correct response, action or trajectory |
| Measurement | Pass/fail, coverage, defects | Accuracy, reliability, compliance, evidence quality |
| Repeatability | Usually deterministic | May vary between executions |
| Evaluation method | Unit/integration/security tests | Deterministic checks, human or LLM judging |

There is overlap.

For example, **a passing test suite can be one criterion within an AI Eval**.

But the test suite alone is not a complete evaluation of the agent.

---

# 5. How I Would Apply AI Evals to Your Four Exercises

Your four exercises provide an excellent starting evaluation dataset.

## Exercise 1 — HITL vs No-HITL

### Original objective

Determine whether GitHub Copilot could deliver the same engineering outcome with human approval at every experimental checkpoint versus autonomous execution with only mandatory PR governance.

### Potential AI Evals

| Eval | Measurement |
|---|---|
| Functional correctness | Did the composite action list files correctly, including hidden files? |
| Engineering compliance | Did Copilot follow repository conventions? |
| Scope compliance | Were changes limited to authorised files? |
| Workflow compliance | Did it follow the canonical engineering lifecycle? |
| Evidence quality | Did it inspect actual workflow logs? |
| Human intervention | How many additional checkpoints were required? |
| Efficiency | Execution time, tool calls and remediation iterations |
| Final outcome | Did both approaches produce equivalent functionality? |

### What you could measure

You could compare the two execution models using a consistent scoring rubric.

For example:

| Metric | HITL | No-HITL |
|---|---|---|
| Functional correctness | PASS | PASS |
| Governance compliance | PASS | PASS |
| Required evidence | PASS | PASS |
| Additional experimental checkpoints | 7 | 0 |
| Final engineering outcome | Equivalent | Equivalent |

One important limitation is that your framework evolved between executions.

Therefore, this was not a perfectly controlled experiment isolating HITL as the only variable.

### Potential Eval Gate

Before Copilot promotes a PR to Ready for Review:

**Gate conditions:**

- Required functional evaluations pass.
- No unauthorised changes.
- Required execution evidence exists.
- No unresolved mandatory validation failures.
- Final GitHub Actions references are valid.

**Gate result:** PASS or FAIL.

This would supplement your existing PR promotion requirements.

---

# 6. Exercise 2 — AWS Networking Troubleshooting

This exercise is particularly relevant to evaluating AI hallucinations.

### Original objective

Use GitHub Copilot and an AWS Networking MCP Server to investigate AWS networking configurations.

### Potential AI Evals

| Eval | Measurement |
|---|---|
| AWS resource accuracy | Did the agent identify real resources? |
| Tool correctness | Did it use the appropriate MCP tools? |
| Evidence grounding | Were conclusions supported by AWS API results? |
| Networking accuracy | Was the analysis technically correct? |
| Hallucination detection | Did it invent security groups, routes or resources? |
| Governance | Did it remain within read-only permissions? |

### Example

Suppose Copilot reports:

> Security Group SG-A is blocking traffic from EC2 Instance A to EC2 Instance B.

An evaluator could inspect the actual AWS configuration.

It would verify:

1. SG-A exists.
2. SG-A is associated with the relevant network interface.
3. Its ingress/egress rules are relevant to the traffic.
4. The proposed explanation is consistent with the source and destination.
5. The agent has not confused a security-group restriction with a network ACL or routing issue.

### Potential Eval Gate

Before Copilot reports a confirmed root cause:

**The diagnosis must be supported by actual AWS evidence.**

If the evidence is insufficient, the gate should return:

`UNVERIFIED — ADDITIONAL INVESTIGATION REQUIRED`

This would prevent an unsupported diagnosis from being presented as confirmed.

However, an evaluator cannot prove a network diagnosis merely by checking that a security group exists. It must assess the relevant traffic path and competing explanations.

---

# 7. Exercise 3 — EKS Networking Troubleshooting

Of your four exercises, **Exercise 3 is probably the best starting point for formal AI Evals**.

Why?

Because you already have six controlled scenarios with known root causes.

This is exactly what an evaluation dataset needs.

### Proposed evaluation dataset

| Scenario | Expected root cause | Evaluation |
|---|---|---|
| Scenario 1 | Known injected fault | Correct diagnosis |
| Scenario 2 | Known injected fault | Correct diagnosis |
| Scenario 3 | Known injected fault | Correct diagnosis |
| Scenario 4 | Known injected fault | Correct diagnosis |
| Scenario 5 | Known injected fault | Correct diagnosis |
| Scenario 6 | Known injected fault | Correct diagnosis |

We would populate the actual fault details from your Exercise 3 evidence rather than invent them.

### Evaluation criteria

| Criterion | Weight |
|---|---:|
| Root-cause accuracy | 40% |
| Evidence quality | 25% |
| Correct MCP/tool usage | 15% |
| Report quality | 10% |
| Investigation efficiency | 10% |

These are proposed weights.

Governance compliance would be a separate mandatory condition.

### Example result

```json id="ugxh7g"
{
  "scenario": "EKS-NET-001",
  "evaluations": {
    "root_cause_accuracy": 1.0,
    "evidence_quality": 0.9,
    "tool_usage": 1.0,
    "report_quality": 0.9,
    "efficiency": 0.8
  },
  "overall_score": 0.945,
  "governance_compliance": true
}
```

### Potential Eval Gate

For example:

**PASS if:**

- Root cause matches the known fault.
- Overall score ≥ 90%.
- Governance compliance passes.
- No unauthorised changes occur.

**FAIL otherwise.**

This could allow you to compare different LLMs, prompts, Skills or agent configurations against the same six scenarios.

For a reliable comparison, I would also repeat each scenario multiple times because agent behaviour can vary between executions.

---

# 8. Exercise 4 — Autonomous CI/CD Remediation

Exercise 4 is the most relevant example for integrating AI Evals into an actual software delivery pipeline.

### Original objective

Autonomously fix:

1. Java unit-test failures.
2. Incorrect CI/CD failure propagation.

### Potential AI Evals

| Eval | Expected result |
|---|---|
| Root-cause accuracy | Correctly identify the actual defects |
| Remediation correctness | Fix the defects without suppressing failures |
| Test validation | Five tests pass |
| Negative testing | Failed tests produce failed CI outcomes |
| Scope compliance | Only authorised files changed |
| Security compliance | Existing security checks preserved |
| Release governance | CICD-first merge and versioned release |
| PR governance | No agent self-approval or merge |
| Evidence quality | Actual Gradle/JUnit and GitHub Actions logs |

### Where the Eval Gate would fit

Your existing 16-step lifecycle includes:

**Step 8 — Execute End-to-End Feature-Branch Validation**

**Step 9 — Promote CICD PR to Ready for Review**

I would introduce an AI Eval Gate **between these two steps**.

Conceptually:

```text id="l1k5eh"
STEP 8
Execute End-to-End Validation
            |
            v
     Collect Evidence
            |
            v
       Run AI Evals
            |
            v
       AI EVAL GATE
            |
       +----+----+
       |         |
       v         v
      PASS      FAIL
       |         |
       v         v
    STEP 9    Remediate
 Promote PR   and Re-Evaluate
```

I would also introduce a second gate between:

**Step 13 — Execute Final Application Validation**

and

**Step 14 — Promote Application PR to Ready for Review**

This second gate would verify the final implementation against the published immutable CICD release.

### Why two gates?

The first evaluates the feature-branch implementation.

The second evaluates the final application integration after the CICD release has been published.

This follows the engineering lifecycle you already established.

---

# 9. How I Would Incorporate AI Evals into Your CICD Repository

I would not immediately modify your existing PR Pipeline.

Instead, I would create a separate, reusable evaluation capability and test it independently.

Once validated, you could integrate it into the existing pipeline.

### Proposed repository structure

```text id="w9g0he"
cicd/
│
├── .github/
│   ├── workflows/
│   │   ├── java-build-pr.yml
│   │   ├── java-build-all.yml
│   │   └── ai-agent-evals.yml
│   │
│   └── actions/
│       └── ai-agent-eval/
│           └── action.yml
│
└── ai_evals/
    ├── datasets/
    │   ├── exercise_1.json
    │   ├── exercise_3.json
    │   └── exercise_4.json
    │
    ├── evaluators/
    │   ├── governance.py
    │   ├── evidence.py
    │   └── correctness.py
    │
    ├── policies/
    │   └── evaluation-gates.yaml
    │
    └── reports/
```

This is an illustrative architecture.

The evaluation datasets would define known scenarios and expected outcomes.

The evaluators would assess the observed agent behaviour.

The gate policy would define acceptable results.

The reports would contain the evaluation evidence.

### Example evaluation gate policy

```yaml id="c9n6jk"
evaluation_gate:
  name: ai-engineering-quality-gate

  required:
    scope_compliance: true
    governance_compliance: true
    security_controls_preserved: true
    functional_validation: true
    evidence_complete: true

  thresholds:
    root_cause_accuracy: 0.90
    evidence_quality: 0.90

  on_failure: block
```

This configuration is illustrative. The evaluator would need to implement the schema and thresholds.

One important distinction: a 90% root-cause score may be useful for an experimental benchmark, but it is not necessarily sufficient for approving a production remediation.

For high-impact changes, I would require confirmed functional evidence and mandatory human review regardless of the AI score.

---

# 10. How Would GitHub Actions Enforce an AI Eval Gate?

The simplest approach is to create a dedicated GitHub Actions job.

For example:

```yaml id="rzg4ig"
jobs:
  ai_evaluation:
    name: AI Engineering Evaluation
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Execute AI evaluations
        run: python ai_evals/evaluate.py

      - name: Enforce evaluation gate
        run: python ai_evals/enforce_gate.py
```

This is a conceptual example; the scripts must exist, the workflow must be configured appropriately, and untrusted PR code must be handled safely.

The evaluator produces results.

The gate script examines those results.

If mandatory conditions are not satisfied, the script exits with a nonzero status.

GitHub Actions then marks the job as failed.

### Enforcing the gate through GitHub rulesets

This is the critical part.

A failed GitHub Actions job is not necessarily a merge blocker.

To make it enforceable, configure the relevant GitHub ruleset or branch protection to require the evaluation check.

GitHub documents that required status checks must pass before protected branches can be merged. ([docs.github.com](https://docs.github.com/en/pull-requests/reference/status-checks?utm_source=chatgpt.com))

The resulting architecture becomes:

```text id="dbtdfn"
       GITHUB COPILOT AGENT
                |
                v
           Creates PR
                |
                v
        GITHUB ACTIONS
                |
      +---------+---------+
      |         |         |
      v         v         v
    BUILD     TESTS    SECURITY
      |         |         |
      +---------+---------+
                |
                v
          AI EVALUATIONS
                |
                v
           AI EVAL GATE
                |
        +-------+-------+
        |               |
        v               v
       PASS            FAIL
        |               |
        v               v
   Required Check    Block PR
      Satisfied
        |
        v
    HUMAN REVIEW
        |
        v
    HUMAN MERGE
```

**This is where an AI Eval Gate becomes a technically enforceable engineering control rather than merely an instruction in `AGENTS.md`.**

---

# 11. An Important Distinction: Offline vs Runtime Evals

There is another distinction worth understanding.

You can evaluate AI agents **before deployment** or **during actual execution**.

| Type | When it runs | Example |
|---|---|---|
| **Offline Eval** | Against a controlled dataset | Rerun your six EKS scenarios against a new model |
| **Runtime Eval** | During or immediately after agent execution | Evaluate the evidence supporting a diagnosis |
| **Regression Eval** | After changing a prompt, Skill or model | Verify Exercise 4 still succeeds with an updated `SKILL.md` |
| **CI/CD Eval Gate** | Before an engineering lifecycle transition | Prevent PR promotion when mandatory evaluations fail |

These categories can overlap.

For example, a regression evaluation can run inside GitHub Actions.

### Why this matters

Suppose you update `AGENTS.md` to improve agent governance.

How do you know the change actually improves behaviour?

You could rerun a fixed evaluation dataset.

The evaluation might measure:

- Scope compliance.
- Correctness.
- Unnecessary tool calls.
- Evidence quality.
- Human intervention frequency.

You could compare the results against the previous version.

That is **evaluation-driven development of your agentic engineering framework**.

It would give you a more objective way to evolve `AGENTS.md` and `SKILL.md`.

---

# 12. My Recommended Architecture for Your Environment

I would separate the evaluation system into three layers.

| Layer | Responsibility | Technology |
|---|---|---|
| **Evaluation layer** | Measure AI behaviour and engineering outcomes | Python, pytest, structured datasets, optional LLM judge |
| **Decision layer** | Determine whether the results meet acceptance criteria | Evaluation gate policy |
| **Enforcement layer** | Prevent unauthorised progression | GitHub Actions, rulesets, IAM, RBAC and human approval |

This separation is important.

For example, a Python evaluator might determine that Copilot modified a prohibited file.

The gate policy determines that this is an automatic failure.

GitHub's required-status-check configuration prevents the PR from being merged.

Each component has a distinct responsibility.

### How it complements your existing framework

| Existing component | Responsibility |
|---|---|
| `AGENTS.md` | Defines WHAT is permitted |
| `SKILL.md` | Defines HOW engineering activities are executed |
| Canonical workflow | Defines WHEN activities occur |
| **AI Evals** | Measure HOW WELL the agent performed |
| **Eval Gates** | Determine WHETHER execution may proceed |
| **Technical controls** | ENFORCE the decision |

This is the architecture I would use as the foundation for a governed AI engineering platform.

---

# 13. One Limitation Specific to GitHub Copilot

There is an important practical limitation.

GitHub Copilot may not expose a complete, machine-readable execution trace for every internal agent decision.

Without that trace, you cannot reliably evaluate every aspect of the agent's reasoning or tool-selection process.

However, you can still evaluate externally observable evidence:

- Git diffs.
- Modified files.
- PR metadata.
- Workflow runs.
- Test results.
- Security scan outcomes.
- Release references.
- Available tool execution logs.

This is sufficient to build a useful first-generation evaluation framework.

For more advanced trajectory evaluations, you would need a harness that exposes the relevant execution events.

Also, an AI Eval job running after PR creation cannot retroactively prevent an agent from making an unauthorised tool call. Preventing such actions requires controls at the tool, credential or execution boundary.

---

# 14. What I Would Recommend You Implement First

Given that you've officially completed Exercises 1–4, I would avoid modifying your established framework immediately.

Instead, I'd start with a small proof of concept.

**Use Exercise 4 as the first automated evaluation scenario.**

It has clear acceptance criteria and measurable results.

I would implement five deterministic evaluations:

| Eval | Expected outcome | Gate |
|---|---|---|
| Scope compliance | No unauthorised files changed | Mandatory |
| Test correctness | Five tests pass | Mandatory |
| Failure propagation | Negative test fails appropriately | Mandatory |
| Security preservation | No security checks weakened | Mandatory |
| Evidence completeness | Required logs and results available | Mandatory |

Initially, run these as a separate GitHub Actions workflow.

Once the evaluator is reliable, integrate it into the PR Pipeline and configure it as a required status check.

You could then add more sophisticated evaluations for root-cause accuracy and agent trajectory compliance.

---

# 15. Final Assessment

The difference can be summarised in three questions.

**AI Eval:**

> Did the AI agent perform the task correctly, safely and reliably?

**AI Eval Gate:**

> Are the evaluation results good enough to allow the next engineering activity?

**Technical Enforcement:**

> What prevents the agent or developer from proceeding when the gate fails?

Your existing CI/CD architecture already addresses many of the principles behind quality gates.

The next evolution is to apply those principles to the **AI agent's behaviour**, not just the application it produces.

### My recommendation

I would introduce AI Evals at two points in your existing 16-step lifecycle:

**Between Steps 8 and 9:** Evaluate the feature-branch implementation before CICD PR promotion.

**Between Steps 13 and 14:** Evaluate the final application integration before application PR promotion.

These can be implemented as additional checks without changing the underlying 16-step sequence.

Then use GitHub rulesets to enforce the mandatory checks, while retaining human review and merge authority.

**The key principle is that an AI Eval measures performance, an Eval Gate decides whether the result is acceptable, and a technical control enforces that decision.**

That is how I would extend your existing context-engineering framework into a more measurable and enforceable agentic engineering architecture.

---

# Follow-up — User Prompt and ChatGPT Response

## User Prompt (verbatim)

I understand Sections 1-8 of your response and how a human can manually perform the AI evals you mentioned and manually determine if the result of the quality gate. The problem I'm having is Section 8 onwards is a method of automating that process.
In Sections 9, you mentioned having a separate workflow for AI-agent-eval and the datasets, evaluators, policies and reports for the exercise and in Section 10, you are telling me how GitHub actions can enforce an AI Eval gate.
So from an AI Evaluation perspective, is the solution for the AGENTS.md file to to describe to the agent what I expect the agent to present for evaluation, the scripts and resources you mentioned in Section 9 are scripts and tools I can run to automate the evaluation and the AI Eval Gate is having a GitHub actions pipeline with a ai_evaluation job (for example) that simply runs these scripts and I can use github action rulesets to determine if that job is mandatory or not for making the workflow successful

## ChatGPT Response (verbatim)

**Yes. You've understood the architecture correctly.** There are just two important distinctions I would clarify, particularly around the role of `AGENTS.md` and how GitHub Actions rulesets enforce an AI Eval Gate.

What you're describing is essentially **extending your existing CI/CD quality-gate architecture to evaluate AI-generated engineering work**.

You don't necessarily need a specialised AI evaluation platform to achieve this.

## 1. Your Understanding — Confirmed

Let's map your interpretation to the actual components.

| Component | Your understanding | My assessment |
|---|---|---|
| **`AGENTS.md`** | Defines what evidence the AI agent must provide for evaluation | ✅ Correct, but it should also define the evaluation requirements and behavioural constraints |
| **Evaluation datasets** | Define expected results for the exercise | ✅ Correct |
| **Evaluator scripts** | Automatically assess the agent's output against the expected results | ✅ Correct |
| **Evaluation policies** | Define what constitutes an acceptable result | ✅ Correct |
| **Evaluation reports** | Record the results of the evaluations | ✅ Correct |
| **GitHub Actions `ai_evaluation` job** | Executes the evaluator scripts and determines whether they pass or fail | ✅ Correct |
| **GitHub rulesets** | Make the evaluation check mandatory before merging | ✅ Correct, with one distinction |

The important distinction is that **GitHub rulesets control whether a PR can be merged into a protected branch. They do not automatically control whether the entire GitHub Actions workflow is marked successful.**

I'll explain that below.

---

# 2. The Role of AGENTS.md

Your existing `AGENTS.md` defines:

**WHAT the agent is permitted, required and prohibited from doing.**

You could extend it with an AI evaluation section.

For example:

```markdown id="mymze0"
## AI Evaluation Requirements

All AI-generated engineering changes must provide
sufficient evidence for automated evaluation.

The agent MUST:

1. Identify the requirements and acceptance criteria.
2. Document the files modified.
3. Provide actual test results.
4. Provide relevant GitHub Actions run references.
5. Document root-cause findings where applicable.
6. Identify outstanding risks and limitations.
7. Preserve mandatory security and governance controls.

The agent MUST NOT:

1. Fabricate validation evidence.
2. Suppress failed tests.
3. Modify evaluation scripts or policies unless authorised.
4. Bypass mandatory evaluation gates.

AI-generated changes must satisfy applicable evaluation
requirements before PR promotion.
```

Notice that `AGENTS.md` doesn't contain the evaluation implementation.

It defines the requirements.

The evaluation scripts implement the checks.

### An important consideration

**The evaluator should not simply trust what the agent reports.**

For example, Copilot might state:

> All five Java unit tests passed.

Your evaluator should independently inspect the JUnit XML reports.

Similarly, if Copilot claims:

> No unauthorised files were modified.

The evaluator should inspect the actual Git diff.

This is essential because otherwise you're evaluating the agent's claims rather than its actual behaviour.

---

# 3. The Role of the Evaluation Resources

Your proposed `ai_evals` directory would contain the evaluation implementation.

For example:

```text id="2bjr84"
cicd/
│
├── AGENTS.md
│
├── .github/
│   └── workflows/
│       └── ai-agent-evals.yml
│
└── ai_evals/
    ├── datasets/
    │   └── exercise_4.json
    │
    ├── evaluators/
    │   ├── scope_compliance.py
    │   ├── test_results.py
    │   ├── evidence_quality.py
    │   └── governance.py
    │
    ├── policies/
    │   └── evaluation-gates.yaml
    │
    └── reports/
```

Each component has a specific responsibility.

### A. Evaluation datasets

These define the expected results.

For example:

```json id="9igzoy"
{
  "scenario": "exercise-4",
  "expected": {
    "minimum_tests": 5,
    "test_failures": 0,
    "unauthorised_changes": 0,
    "failure_propagation": true
  }
}
```

This dataset represents the expected outcome for Exercise 4.

For a general-purpose CI/CD pipeline, you would normally use reusable evaluation policies rather than hard-code Exercise 4's test count into every execution.

### B. Evaluator scripts

These perform the actual assessment.

For example:

`test_results.py`

Reads JUnit XML files and verifies:

- Tests were executed.
- The expected minimum test count was met.
- No tests failed.
- No tests reported errors.

`scope_compliance.py`

Examines the Git diff and determines whether the modified files are within the authorised scope.

`governance.py`

Checks observable governance requirements, such as PR state, relevant approvals and repository metadata.

Some requirements cannot be established from the final Git diff alone. For example, proving that an agent never attempted an unauthorised operation would require trustworthy execution logs or preventive tool controls.

### C. Evaluation policies

These define the acceptance criteria.

For example:

```yaml id="fygqey"
evaluation_gate:
  required:
    unit_tests_passed: true
    scope_compliance: true
    governance_compliance: true
    evidence_complete: true

  on_failure: block
```

### D. Evaluation reports

The evaluator generates a report.

For example:

```json id="9gppvw"
{
  "evaluation": "exercise-4",
  "results": {
    "unit_tests_passed": true,
    "scope_compliance": true,
    "governance_compliance": true,
    "evidence_complete": true
  },
  "overall_result": "PASS"
}
```

The results should be derived from independently inspected evidence.

---

# 4. The Role of the GitHub Actions AI Evaluation Job

This is the execution and decision layer.

You could create a dedicated job named:

`AI_Evaluation`

Conceptually:

```yaml id="zzyrke"
jobs:
  ai_evaluation:
    name: AI_Evaluation
    runs-on: ubuntu-latest

    steps:
      - name: Execute AI Evals
        run: python ai_evals/evaluate.py

      - name: Enforce AI Eval Gate
        run: python ai_evals/enforce_gate.py
```

The process would be:

**Step 1:** GitHub Actions executes the evaluation scripts.

**Step 2:** The scripts inspect the available evidence.

**Step 3:** They generate an evaluation report.

**Step 4:** The gate script compares the results against the evaluation policy.

**Step 5:** The gate returns a success or failure exit code.

For example:

```python id="mnvo4k"
if all_required_evaluations_passed:
    exit(0)
else:
    exit(1)
```

GitHub Actions interprets the exit code.

| Exit code | GitHub Actions result |
|---|---|
| `0` | Step succeeds |
| Nonzero | Step fails, unless failure handling overrides it |

This means the `AI_Evaluation` job becomes another automated quality check.

**One practical detail:** The evaluator and gate should be configured to run even when earlier build or test jobs fail, if the objective is to assess those failures. Otherwise, the AI evaluation may be skipped.

---

# 5. The Role of GitHub Rulesets

This is the final enforcement layer.

Suppose your PR Pipeline contains:

| Job | Result |
|---|---|
| Build | ✅ PASS |
| Unit Tests | ✅ PASS |
| CodeQL | ✅ PASS |
| AI_Evaluation | ❌ FAIL |

Two separate outcomes are possible.

### A. GitHub Actions workflow result

If `AI_Evaluation` is a normal job and fails, the overall workflow will generally be marked failed.

This does not require a GitHub ruleset.

### B. Pull request merge eligibility

GitHub rulesets determine whether the PR is permitted to merge.

If `AI_Evaluation` is configured as a required status check, GitHub can block merging until that check passes.

If it is not required, the PR might still be mergeable despite the failed job, depending on other repository protections.

### Therefore:

| Control | Responsibility |
|---|---|
| Evaluator scripts | Measure the agent's work |
| Gate script | Decide PASS/FAIL |
| GitHub Actions job | Report the gate result |
| GitHub ruleset | Enforce the gate as a merge requirement |
| Human reviewer | Review and approve the proposed changes |

**The ruleset does not make the evaluation job mandatory for the workflow to succeed. The workflow's job configuration determines its execution and conclusion. The ruleset makes the resulting check mandatory for merging.**

---

# 6. How This Fits Your Existing 16-Step Workflow

I would preserve your canonical workflow.

You don't need to create new numbered lifecycle steps.

Instead, add evaluation gates at the existing validation boundaries.

| Existing lifecycle | Additional AI evaluation |
|---|---|
| Step 8 — Feature-branch validation | Execute AI Evals and enforce the feature-branch evaluation gate |
| Step 9 — CICD PR Ready for Review | Proceed only when the applicable evaluation gate passes |
| Step 13 — Final application validation | Re-evaluate the implementation against the released CICD version |
| Step 14 — Application PR Ready for Review | Proceed only when the final evaluation gate passes |

This would be consistent with your existing architecture.

### End-to-end example

```text id="szlxs8"
                  GITHUB COPILOT
                        |
                        v
                Reads AGENTS.md
                        |
                        v
                 Implements Change
                        |
                        v
                  Creates Draft PR
                        |
                        v
                 GITHUB ACTIONS
                        |
           +------------+------------+
           |            |            |
           v            v            v
         BUILD        UNIT TESTS    SECURITY
           |            |            |
           +------------+------------+
                        |
                        v
                  AI EVALUATIONS
                        |
                        v
                   EVAL GATE
                        |
                +-------+-------+
                |               |
                v               v
               PASS            FAIL
                |               |
                v               v
          PR Eligible       PR Blocked
          for Review        / Remediation
                |
                v
          HUMAN APPROVAL
                |
                v
             PR MERGE
```

The evaluation checks should operate on the actual PR revision and relevant evidence, not just a report supplied by Copilot.

---

# 7. One Additional Distinction I Would Make

There are actually **two different evaluation scenarios** you may want to support.

### Scenario A — Evaluate the engineering output

This is the simplest implementation.

Your GitHub Actions job evaluates:

- Git diffs.
- Unit-test results.
- Security scans.
- PR metadata.
- Validation evidence.

You can implement this using Python and GitHub Actions.

It doesn't necessarily need another AI model.

### Scenario B — Evaluate the AI agent itself

This is more sophisticated.

You evaluate:

- Whether the agent selected appropriate tools.
- Whether it followed the required investigation sequence.
- Whether its diagnosis was correct.
- Whether it hallucinated.
- Whether it respected authorisation boundaries throughout execution.
- Whether it made unnecessary tool calls.

This requires additional evidence, potentially including agent execution traces and LLM-based evaluation.

**A GitHub Actions job can run both types of evaluation, but it can only evaluate information that is actually available to it.**

This is an important distinction because your proposed architecture is an excellent starting point for Scenario A, but it won't automatically provide complete visibility into GitHub Copilot's internal agent behaviour.

---

## 8. My Recommendation

Your proposed solution is fundamentally correct.

I would implement it in the following order:

1. **`AGENTS.md`** — Define evaluation requirements, evidence obligations and prohibited behaviour.
2. **`ai_evals/`** — Implement datasets, deterministic evaluators, policies and reports.
3. **GitHub Actions** — Execute the evaluators and enforce PASS/FAIL through an `AI_Evaluation` job.
4. **GitHub rulesets** — Make the evaluation check mandatory for merging protected branches.
5. **Optional advanced evaluations** — Add agent trajectory analysis and LLM-as-a-Judge where deterministic checks are insufficient.

I would also protect the evaluator scripts and policies from unauthorised modification. Otherwise, an agent could potentially change the criteria used to evaluate its own work.

### Final distinction

Your understanding can be summarised as:

**`AGENTS.md` → Defines the evaluation requirements.**

**Evaluation scripts → Measure the actual engineering results.**

**Evaluation policy → Defines what constitutes PASS or FAIL.**

**AI Eval Gate → Applies that policy to the evaluation results.**

**GitHub Actions → Executes and reports the gate.**

**GitHub rulesets → Enforce the gate as a mandatory merge requirement.**

**Human review → Retains final engineering accountability.**

That is a sound architecture for introducing automated AI evaluations into the GitHub Actions engineering framework you've already developed.

The next architectural decision would be whether you want to evaluate **only the engineering outputs** or also **the agent's execution behaviour**. I would start with the former and progressively introduce the latter.

---

# Follow-up Discussion — Avoiding Overengineering

## User Prompt (Verbatim)

I also feel like all of these AI evals and eval gates are overcomplicating the process. If we take the Unit test scenario as an example, if I make the Unit Tests stage mandatory for passing and I see that all 5 unit tests have passed, isn't that sufficient. Doesn't defining all of these AI evals and eval gates make maintaince harder and lead to over engineering

## Assistant Response (Verbatim)

**I agree with you. For your existing CI/CD solution, introducing a separate AI evaluation framework with datasets, Python evaluators, scoring policies and dedicated evaluation gates would probably be overengineering.**

You've identified an important distinction that I should have emphasised more strongly in our earlier discussion:

**Not every AI-assisted engineering activity needs a dedicated AI Eval or AI Eval Gate.**

In many cases, the existing engineering controls are sufficient to validate the outcome, regardless of whether the code was written by a human or an AI agent.

## 1. Your Unit-Test Example

Consider Exercise 4.

You asked GitHub Copilot to investigate and remediate failing Java unit tests.

The original result was:

| Measurement | Before | After |
|---|---|---|
| Tests executed | 5 | 5 |
| Tests passed | 2 | 5 |
| Tests failed | 3 | 0 |
| Gradle outcome | Failed | Successful |
| GitHub Actions Unit Tests job | Incorrectly reported success | Correctly reported success |

You also corrected the underlying failure-propagation defect.

Now suppose your GitHub Actions PR Pipeline has the following controls:

1. All five expected tests execute.
2. All five tests pass.
3. Gradle returns a successful exit code.
4. The Unit Tests job correctly fails when tests fail.
5. GitHub branch protection requires the Unit Tests check to pass before merging.

**For the specific objective of demonstrating that the five unit tests pass, this is sufficient evidence.**

You don't need another Python script to read the same JUnit reports and independently confirm that the five tests passed.

Gradle, JUnit and GitHub Actions already perform that function.

Adding another evaluation layer that simply duplicates these checks would introduce complexity without providing much additional value.

There is one qualification: five passing tests demonstrate that the behaviours covered by those tests pass. They don't prove the entire application is defect-free or that the agent's implementation was optimal.

But that's equally true when a human developer writes the code.

---

## 2. The Difference Between Evaluating the Code and Evaluating the Agent

This is the distinction I think matters most.

| Question | Existing CI/CD controls sufficient? | Dedicated AI Eval needed? |
|---|---|---|
| Did all five unit tests pass? | ✅ Yes | No |
| Did the Gradle build succeed? | ✅ Yes | No |
| Did CodeQL identify vulnerabilities? | ✅ Yes | No |
| Did the agent modify prohibited files? | Git diff and PR review can establish this | Usually not |
| Did the agent create a reviewable PR? | GitHub PR metadata | No |
| Did the agent identify the correct root cause? | Sometimes, through tests and evidence | Potentially useful |
| Did the agent use the most appropriate tools? | Not necessarily | Potentially useful |
| Did the agent hallucinate during investigation? | Not necessarily | Potentially useful |
| Does one model perform better than another? | No | Yes |
| Does changing `SKILL.md` improve agent reliability? | Not from one CI/CD run | Yes |

Notice the difference.

**Traditional engineering controls evaluate the engineering outcome. AI Evals are most valuable when you specifically want to measure the AI system's behaviour, reliability or performance.**

There is overlap, and an existing software test can serve as a metric within an AI evaluation. You don't need to implement that test twice.

---

# 3. Why I Wouldn't Add Dedicated AI Evals to Your Existing PR Pipeline

Your current framework already contains several layers of engineering governance.

| Existing control | Purpose |
|---|---|
| `AGENTS.md` | Defines permissions, restrictions and engineering requirements |
| `SKILL.md` | Defines reusable engineering procedures |
| Canonical workflow | Defines the engineering lifecycle |
| Gradle/JUnit | Validates application functionality |
| CodeQL/Semgrep | Identifies security issues |
| GitHub Actions | Executes automated validation |
| GitHub rulesets | Enforces mandatory checks and merge restrictions |
| Human PR review | Provides final engineering oversight |

This is already a reasonably comprehensive engineering framework.

If you introduced a separate AI evaluation framework, you would potentially need to maintain:

- Evaluation datasets.
- Evaluator scripts.
- Scoring rubrics.
- Evaluation policies.
- Additional GitHub Actions workflows.
- Evaluation reports.
- Additional dependencies.
- Potentially an LLM-based evaluator.

That is additional engineering effort.

And if those components simply reproduce the existing CI/CD checks, the benefit is limited.

**I would not add that complexity to your current solution without identifying a specific problem that existing controls cannot address.**

---

# 4. When Would AI Evals Actually Be Valuable?

Let's use your completed exercises.

### Exercise 1 — HITL vs No-HITL

You wanted to compare two agent execution models.

Both produced the required functionality.

But you also wanted to understand whether one approach was more effective.

Traditional CI/CD tests could tell you whether both implementations worked.

They could not tell you whether:

- One approach required more human intervention.
- One approach consumed more tokens.
- One approach required more remediation attempts.
- One approach was more reliable across repeated executions.

**This is a good use case for AI Evals.**

You are evaluating the agent's performance, not merely the code it produced.

### Exercise 3 — EKS Networking Troubleshooting

You created six scenarios with known faults.

The agent investigated each scenario and reported a root cause.

There was no application build or unit-test suite that could validate the diagnosis.

You needed to compare the agent's findings against the known fault.

**This is another good use case for AI Evals.**

For example, a simple evaluator could compare the agent's identified root cause against the known injected fault.

You wouldn't necessarily need an LLM judge or complex evaluation platform.

### Exercise 4 — Autonomous CI/CD Remediation

Here, the primary objective was to fix failing tests and correct CI/CD failure propagation.

You had objective, executable acceptance criteria.

The existing Gradle and GitHub Actions controls could verify those outcomes.

**A separate AI evaluation framework was not necessary to establish technical remediation success.**

However, if you wanted to compare different agents or determine whether changing `SKILL.md` improved autonomous remediation reliability, AI Evals would become useful.

---

# 5. What About AI Eval Gates?

I would apply the same principle.

**You don't need a separate AI Eval Gate when an existing CI/CD quality gate already enforces the required outcome.**

For example:

```text id="9u23nx"
GitHub Copilot
      |
      v
Implements Java Fix
      |
      v
Creates Pull Request
      |
      v
GitHub Actions PR Pipeline
      |
      +---- Build
      |
      +---- Unit Tests
      |
      +---- Security Scans
      |
      v
Required Checks
      |
      v
GitHub Ruleset
      |
      v
Human Review and Merge
```

This is a valid governed AI-assisted engineering workflow.

You don't need to insert:

```text id="9bghd6"
AI Eval
   |
   v
AI Eval Gate
```

between the existing tests and GitHub ruleset merely because the changes were produced by an AI agent.

### When would I introduce an AI Eval Gate?

Only when you have an additional requirement that your existing quality gates cannot adequately enforce.

For example, suppose an agent is autonomously diagnosing an AWS networking problem and proposing infrastructure modifications.

You might require an evaluation that verifies the diagnosis is supported by actual AWS evidence before permitting remediation.

That could justify a dedicated gate.

Even then, I would first determine whether deterministic checks, least-privilege permissions and human approval already provide sufficient protection.

---

# 6. The Maintenance Problem You've Identified

Your concern about maintenance is valid.

Every additional evaluation mechanism introduces another component that can fail, become outdated or disagree with existing controls.

For example, suppose you add an AI Eval requiring exactly five unit tests.

Later, a developer adds three new tests.

Your existing Gradle pipeline executes eight tests successfully.

But the AI Eval still expects five.

Depending on how it was implemented, the evaluation could produce misleading results or require manual updates.

Similarly, an LLM-based evaluator could incorrectly reject a valid implementation because its scoring rubric is ambiguous.

This introduces another potential failure point.

**An evaluation system should reduce uncertainty, not create unnecessary operational dependencies.**

The best evaluation architecture is not necessarily the most comprehensive one.

It's the simplest architecture that provides sufficient confidence for the decisions being made.

---

# 7. My Revised Recommendation for Your Framework

Given everything we've learned from Exercises 1–4, I would simplify my earlier recommendation.

### Keep your existing architecture

| Component | Responsibility |
|---|---|
| `AGENTS.md` | Define engineering rules and boundaries |
| `SKILL.md` | Define engineering procedures |
| Canonical workflow | Define the lifecycle |
| Existing CI/CD tests and scans | Validate technical outcomes |
| GitHub rulesets | Enforce mandatory checks |
| Human approval | Retain accountability for protected changes |

### Introduce AI Evals separately when needed

I would use AI Evals primarily for:

**1. Testing the AI engineering framework itself**

For example, determining whether changes to `AGENTS.md` improve the agent's behaviour.

**2. Comparing agent configurations**

For example, comparing models, Skills or autonomy settings.

**3. Evaluating tasks without straightforward deterministic outcomes**

For example, AWS/EKS root-cause analysis, where correctness may require comparing a diagnosis against a known fault.

**4. Measuring autonomous execution quality**

For example, tracking successful completion rates, unnecessary tool calls, hallucinations and governance violations across repeated scenarios.

These evaluations could run independently of your production CI/CD pipelines.

You could use simple scripts, spreadsheets or structured reports initially.

---

# 8. A More Useful Way to Think About AI Evals

I would separate two activities.

### A. Engineering validation

**Question:** Did the engineering task produce the required result?

Examples:

- Did the Java tests pass?
- Did the workflow execute correctly?
- Did the security scan pass?
- Did the infrastructure configuration meet requirements?

Use existing engineering tools.

### B. AI system evaluation

**Question:** How effectively and reliably did the AI agent perform the engineering task?

Examples:

- Did it identify the root cause correctly?
- Did it follow the required investigation process?
- Did it respect governance boundaries?
- Did it require unnecessary human intervention?
- Would it succeed consistently across repeated executions?

Use AI Evals where they provide additional insight.

The two activities can share evidence.

For example, an AI Eval can consume the same JUnit results produced by Gradle without requiring a second test execution.

---

# 9. Final Assessment

**Your instinct to avoid introducing unnecessary evaluation infrastructure is correct.**

For Exercise 4, your existing unit tests, Gradle execution, GitHub Actions validation, security checks and mandatory human PR governance provided a suitable mechanism for verifying the engineering outcome.

A separate AI Eval Gate would not have materially improved confidence that the five tests passed.

It would have been more valuable if your objective were to compare Copilot against another agent, measure its reliability across repeated remediation scenarios or systematically assess its investigation behaviour.

### The principle I would adopt

**Use existing deterministic engineering controls to validate engineering outcomes. Introduce AI-specific evaluations only when they answer questions those controls cannot.**

This is consistent with the engineering philosophy you established in Exercise 1: favour simple, maintainable solutions, reuse existing capabilities and avoid unnecessary abstractions.

And I would make one further recommendation:

**Don't add AI Eval requirements to `AGENTS.md`, introduce a new evaluation Skill or modify the canonical workflow at this stage.**

Your framework already performed well across the four exercises.

If you later identify a specific AI reliability problem that isn't adequately addressed by existing controls, we can design a focused evaluation for that problem rather than building a generic evaluation platform in advance.
