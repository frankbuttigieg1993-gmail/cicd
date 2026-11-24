# Standard CICD Engineering, Release & Application Promotion Workflow

<!--
Design Rationale — Canonical Engineering Lifecycle

This 16-step lifecycle establishes the required execution sequence for AI-assisted engineering changes across the central CICD repository and consuming application repositories.

The process addresses common engineering and AI-agent failure modes, including incomplete context, incorrect assumptions, unauthorised changes, insufficient validation, false-positive CI/CD results, premature PR promotion, temporary development dependencies and unsupported claims of successful completion.

The sequence separates requirements analysis, implementation, integration validation, human review, immutable CICD release publication and final application validation to ensure changes are verified before progressing through the engineering lifecycle.

AGENTS.md defines WHAT is permitted and required, SKILL.md defines HOW engineering activities are executed, and this document defines WHEN activities occur and in WHAT ORDER.

Existing engineering tests, quality gates, repository protections and human approvals remain authoritative. The lifecycle does not introduce separate AI-specific evaluation gates where existing engineering controls provide sufficient verification.
-->

This 16-step process describes the standard engineering lifecycle for a central CICD repository and its consuming application repositories. It uses one semantic version for the entire CICD repository, immutable release tags created on merged commits, and evidence-based validation.

1. **Requirements Analysis and Pipeline Selection:** GitHub Copilot analyses the user prompt, identifies the target pipeline (PR or Build), confirms the authorised change scope and reads the applicable `AGENTS.md` and `SKILL.md` files.

2. **Repository Convention Discovery and Planning:** Inspect existing composite actions, reusable workflows and application caller workflows. Identify established engineering conventions, define acceptance criteria and prepare the implementation and validation plan.

3. **Create CICD Feature Branch:** Create a task feature branch from `main` in the CICD repository. Implement the authorised CICD change using established repository conventions and appropriate development and release reference strategies.

4. **Create Application Feature Branch:** Create a corresponding feature branch from `main` in the affected application repository. Temporarily update its caller workflow to reference the authorised CICD feature branch only for cross-repository development and integration validation.

5. **Perform Local Validation:** Validate YAML syntax, composite-action metadata, workflow dependencies, repository references and relevant functionality. Confirm that changes follow existing conventions and do not affect unrelated workflows.

6. **Create Both Draft PRs:** Before creating each PR, verify the current branch contains the intended changes and reconcile its local and remote refs and commit SHAs with existing PRs. Check whether an appropriate active PR already exists. Do not treat a matching branch name or a merged/closed PR as an automatic blocker. Follow the central `github-actions-development` Skill for detailed reconciliation. Create cross-referenced Draft PRs targeting `main` in both repositories. Document implementation details, acceptance criteria, temporary references, cross-repository dependencies and the validation plan.

7. **Classify the CICD Release and Apply the PR Label:** Copilot evaluates the change and applies **exactly one** semantic-version label to the CICD Draft PR:
   - `release:patch` — Backward-compatible bug fix.
   - `release:minor` — New backward-compatible functionality.
   - `release:major` — Breaking change.

   Copilot must document the reason for its classification. If the appropriate classification is ambiguous, it must request clarification rather than guessing.

8. **Execute End-to-End Feature-Branch Validation:** Run the application PR Pipeline against the CICD feature branch. Inspect workflow, job and step statuses, retrieve actual execution logs and verify the functionality against acceptance criteria. Validate relevant edge cases and failure conditions where applicable. Investigate failures, remediate authorised issues and record evidence in both PRs.

9. **Promote CICD PR to Ready for Review:** Once the required validation and governance conditions are satisfied, update the CICD PR with supporting evidence, confirm the final reference strategy and transition it from Draft to Ready for Review. Request the required human review.

10. **Review and Merge CICD PR:** Obtain the required human approval and merge the CICD PR through the approved GitHub process. GitHub's native auto-merge may be used where configured and authorised.

11. **Automatically Create the Semantic-Version Release:** After the CICD PR merges, the release pipeline reads the PR's release label, determines the next semantic version, creates an **immutable tag on the actual merged commit** representing the entire CICD repository, and publishes the GitHub Release.

12. **Update the Application Draft PR:** Replace the temporary development/integration feature-branch reference with the newly published immutable CICD release reference. Commit and push the change to trigger the application PR Pipeline again. Final application references must not remain dependent on temporary feature branches.

13. **Execute Final Application Validation:** Validate the application against the released immutable CICD version. Inspect workflow, job and step statuses, retrieve actual execution logs, verify functionality including relevant edge cases and failure conditions where applicable, and confirm no temporary feature-branch references remain. Document the final evidence in the application PR.

14. **Promote Application PR to Ready for Review:** Once applicable validation and governance requirements are satisfied, transition the application PR from Draft to Ready for Review and request review from the designated reviewer (`frankbuttigieg93-png`).

15. **Final Human Review and Merge:** The human reviewer evaluates the application changes, CICD release version, execution evidence and outstanding findings. Once approved, merge the application PR through the established GitHub process.

16. **Final Reporting and Cleanup:** Record the CICD release version, PR URLs, commit SHAs, validation results, execution logs and final outcomes. Remove temporary feature branches only when explicitly authorised and no longer referenced. Preserve immutable release tags and supporting evidence.

## Important governance requirement

Every CICD PR that triggers semantic-version release automation **MUST have exactly one valid release classification label before being promoted to Ready for Review**.

The `cicd/AGENTS.md` file should establish this policy. The `github-actions-development/SKILL.md` file should describe how the agent analyses the change, selects the label, applies it to the PR and verifies that GitHub recorded it.

Determine the appropriate semantic-version classification by evaluating the nature and compatibility impact of the proposed CICD changes.

Apply exactly one release classification label:
- release:patch for backward-compatible fixes.
- release:minor for backward-compatible functionality.
- release:major for breaking changes.
The classification must be justified using the actual changes and their compatibility impact. Do not infer the classification from examples, branch names or previous executions.

## Key architectural principle

**Requirements → Convention Discovery → Implement → Draft PRs → Release Classification → Feature-Branch Validation → CICD Review & Merge → Immutable Semantic Release → Application Adoption → Final Validation → Application Review & Merge → Evidence & Cleanup.**
