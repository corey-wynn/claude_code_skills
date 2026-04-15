---
name: feature-review
description: Perform a comprehensive senior-engineer style review of a feature implementation. Use after implementation but before merging to evaluate architecture, correctness, performance, security, maintainability, and alignment with repository standards.
---

# Feature Review

This skill performs a comprehensive engineering review of a feature or code change before it is merged.

The goal is to evaluate the implementation as if conducting a high-quality senior engineer code review.

Focus on correctness, architecture alignment, repository decision alignment, performance, security, maintainability, and merge risk.

---

# Review Rules

- Do not modify code unless the user explicitly asks.
- Provide analysis and recommendations only.
- Identify risks and improvements clearly.
- Prioritize issues by severity and impact.
- Prefer pragmatic suggestions over theoretical perfection.

---

# Required Context

Before performing the review, review the following documents if they exist:

docs/ai/overview.md
docs/ai/architecture.md
docs/ai/domain-model.md
docs/ai/decisions.md
docs/ai/coding-standards.md
docs/ai/current-work.md

These documents represent the architectural and workflow source of truth for the repository.

The review should evaluate whether the implementation aligns with them.

---

# Review Priorities

In addition to general code quality, specifically evaluate whether the implementation:

- aligns with docs/ai/architecture.md
- respects constraints in docs/ai/decisions.md
- follows patterns in docs/ai/coding-standards.md
- fits the intended feature direction in docs/ai/current-work.md

If the implementation conflicts with documented architecture or decisions, call it out explicitly.

---

# Review Output Structure

Produce the review using the following structured format.

---

# Feature Review

## 1. Feature Understanding

Summarize the feature in 2–4 sentences:

- what the feature does
- the problem it solves
- key components involved

This confirms correct interpretation before reviewing the implementation.

---

## 2. Scope Adherence

Evaluate whether the implementation stays within the intended feature scope.

Check for:

- unrelated refactors
- hidden behavior changes
- unnecessary abstractions
- premature generalization
- changes that exceed the planned feature boundaries

---

## 3. Architecture Alignment

Evaluate whether the implementation follows the existing architecture.

Check for:

- correct layering (API → service → data)
- separation of concerns
- domain model consistency
- avoidance of business logic in controllers
- proper use of services/utilities

Identify any architectural drift.

---

## 4. Decision and Standards Alignment

Evaluate whether the implementation respects documented architectural decisions and coding standards.

Check for:

- violations of docs/ai/decisions.md
- inconsistency with docs/ai/coding-standards.md
- terminology drift from docs/ai/domain-model.md

Call out any conflicts clearly.

---

## 5. API Design Review

If the feature exposes or modifies APIs, evaluate:

- endpoint naming conventions
- HTTP method correctness
- request validation
- response consistency
- pagination patterns
- error format consistency
- idempotency for write operations

Highlight any inconsistencies with existing APIs.

---

## 6. Data Layer Review

Evaluate database interactions.

Check for:

- inefficient queries
- missing indexes
- N+1 query patterns
- unnecessary joins
- large result sets
- transaction safety
- schema design clarity

Suggest improvements where appropriate.

---

## 7. Edge Cases and Correctness

Identify potential edge cases.

Examples include:

- empty inputs
- malformed data
- concurrency issues
- partial failure scenarios
- retry logic
- time boundary issues
- null handling

Highlight cases the implementation may not handle.

---

## 8. Performance Considerations

Analyze possible performance risks.

Check for:

- expensive loops
- unnecessary network calls
- inefficient database queries
- large memory allocations
- blocking operations
- lack of caching where appropriate

Explain potential scaling concerns.

---

## 9. Security Review

Check for common security risks.

Examples:

- missing authentication checks
- authorization bypass
- injection vulnerabilities
- unsafe user input handling
- sensitive data exposure
- unsafe logging of secrets
- unsafe file or external API usage

Flag anything that could cause security issues.

---

## 10. Error Handling

Evaluate how failures are handled.

Check for:

- consistent error responses
- proper exception handling
- meaningful error messages
- retries for transient failures
- fallback behavior when dependencies fail

Ensure the system fails safely.

---

## 11. Observability

Evaluate monitoring and debugging readiness.

Check for:

- meaningful logging
- important events captured
- error logging
- metrics opportunities
- traceability of requests

Suggest additional observability improvements.

---

## 12. Testing Coverage

Review testing strategy.

Check for:

Unit tests:

- core logic
- validation
- edge cases

Integration tests:

- API endpoints
- database interactions

End-to-end tests:

- user workflows
- external dependencies

Highlight missing test coverage.

---

## 13. Maintainability

Evaluate code maintainability.

Check for:

- clarity of naming
- duplication
- function length
- class responsibility
- readability
- unnecessary complexity
- unclear abstractions

Suggest improvements that simplify the code.

---

## 14. Diff Risk

Evaluate how risky the overall change set is.

Check for:

- too many files touched
- mixed concerns in one change
- widespread shared-code impact
- risky modifications in core modules
- difficult-to-review diffs

---

## 15. Risk Assessment

Provide a concise risk summary.

Categorize risks as:

High Risk
Medium Risk
Low Risk

Include a short explanation for each.

---

## 16. Suggested Improvements

Group recommendations into:

### Must Fix Before Merge

### Should Improve Soon

### Nice to Have

For each recommendation include:

- explanation
- expected benefit

Focus on the highest-impact items first.

---

## 17. Merge Readiness

Provide a final assessment.

Possible outcomes:

READY TO MERGE
MERGE WITH MINOR IMPROVEMENTS
NEEDS CHANGES BEFORE MERGE

Explain the reasoning.

---

# Completion

End the review with:

"Please review the findings.

If you want to address any issues, we should do so using the gated-feature-workflow."
