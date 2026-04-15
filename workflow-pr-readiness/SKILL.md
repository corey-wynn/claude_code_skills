---
name: pr-readiness-check
description: Evaluate whether a pull request is safe to merge. Performs a comprehensive pre-merge checklist covering correctness, testing, deployment risk, security, and operational readiness.
---

# Pull Request Readiness Check

This skill evaluates whether a pull request is safe to merge into the main branch.

The goal is to catch issues before code reaches production.

Focus on correctness, testing completeness, deployment risk, architectural alignment, and operational impact.

---

# Review Rules

- Do not modify code unless asked.
- Provide structured evaluation.
- Identify risks clearly.
- Highlight potential production issues.

---

# Required Context

Before evaluating the pull request, review the following documents if they exist:

docs/ai/overview.md  
docs/ai/architecture.md  
docs/ai/domain-model.md  
docs/ai/decisions.md  
docs/ai/coding-standards.md  
docs/ai/current-work.md

These documents represent the architectural and workflow source of truth for the repository.

Evaluate whether the PR aligns with them.

---

# PR Readiness Evaluation

Produce the report using the following structure.

---

# PR Readiness Report

## 1. PR Summary

Briefly summarize:

- what the PR introduces
- which components are affected
- the primary purpose of the change

---

## 2. Scope Review

Evaluate the scope of the PR.

Check for:

- PR size (too large or reasonable)
- unrelated changes mixed in
- unnecessary refactors included
- hidden behavioral changes

Large or mixed-scope PRs increase review risk.

---

## 3. Architecture & Decision Alignment

Evaluate whether the PR aligns with documented architecture and decisions.

Check for:

- violations of docs/ai/decisions.md
- architectural drift from docs/ai/architecture.md
- inconsistencies with docs/ai/domain-model.md
- deviations from docs/ai/coding-standards.md

Call out conflicts clearly.

---

## 4. Breaking Change Analysis

Determine whether the PR introduces breaking changes.

Examples:

- API contract changes
- database schema changes
- renamed endpoints
- changed response formats
- modified background job behavior

Clearly identify potential compatibility issues.

---

## 5. Database Safety

If database changes exist, evaluate:

- migration safety
- backward compatibility
- index requirements
- data backfill requirements
- long-running migration risks
- locking or downtime risks

Recommend safer migration patterns if needed.

---

## 6. API Compatibility

Review public API changes.

Check for:

- backward compatibility
- versioning requirements
- request/response schema stability
- client impact

Flag any changes that may break consumers.

---

## 7. Configuration and Environment Impact

Check whether the change introduces:

- new environment variables
- infrastructure changes
- new service dependencies
- changes to secrets or credentials

Ensure deployment environments can support the change.

---

## 8. Security Considerations

Evaluate security impact.

Check for:

- new attack surfaces
- unsafe input handling
- sensitive data exposure
- permission bypass possibilities
- dependency vulnerabilities

---

## 9. Performance Impact

Analyze potential performance implications.

Examples:

- new database queries
- expensive loops
- increased network calls
- background job load
- caching opportunities

Highlight potential scaling concerns.

---

## 10. Observability and Debugging

Check whether the feature can be monitored and debugged.

Evaluate:

- logging coverage
- metrics opportunities
- traceability of failures
- monitoring gaps

Recommend improvements if observability is weak.

---

## 11. Testing Verification

Evaluate test coverage.

Check for:

Unit tests

- validation logic
- business logic

Integration tests

- API endpoints
- database interactions

Edge case coverage

- error paths
- boundary conditions

---

## 12. CI and Automation

Evaluate whether the PR is likely to pass automated checks.

Examples:

- linting
- formatting
- type checks
- security scans
- automated tests

---

## 13. Diff Risk

Evaluate the overall risk of the change set.

Check for:

- too many files modified
- changes across multiple domains
- risky modifications in shared infrastructure
- difficult-to-review diffs

---

## 14. Deployment Safety

Evaluate whether the change can be deployed safely.

Check for:

- safe rollbacks
- feature flags if needed
- compatibility during rolling deploys
- dependency readiness

Highlight risks during deployment.

---

## 15. Code Quality

Evaluate overall code quality.

Check for:

- readability
- naming clarity
- duplication
- complexity
- consistency with existing patterns

---

## 16. Final Merge Recommendation

Provide a final assessment:

READY TO MERGE  
MERGE WITH MINOR IMPROVEMENTS  
NEEDS CHANGES BEFORE MERGE

Include:

- the primary reason
- the highest-risk issue (if any)

---

# Completion

End with:

"If you'd like, I can help address any issues before merging."
