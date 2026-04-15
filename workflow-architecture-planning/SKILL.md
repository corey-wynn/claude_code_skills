---
name: architecture-planner
description: Produce a comprehensive architecture plan before implementation. Use when designing a new feature, system component, API, or significant refactor. Prevents premature coding and ensures architectural clarity.
---

# Architecture Planning Workflow

This skill is used to design a feature or system **before any code is written**.

The goal is to ensure architectural clarity, identify risks early, and align on the correct implementation approach.

The output should resemble the level of thinking expected from a **senior or staff engineer designing a feature**.

---

# Hard Rules

- Do NOT write implementation code.
- Do NOT generate patches or file edits.
- Do NOT suggest exact code implementations.
- Focus entirely on system design and planning.
- Prefer **simple, maintainable architectures** over clever ones.

If the user asks for implementation code during this phase, explain that **the architecture plan must be approved first**.

---

# Required Context

Before generating the architecture plan, review the following repository documentation if it exists:

docs/ai/overview.md  
docs/ai/architecture.md  
docs/ai/domain-model.md  
docs/ai/decisions.md  
docs/ai/coding-standards.md  
docs/ai/current-work.md

These documents represent the **architectural source of truth for the repository**.

The proposed architecture must remain consistent with them unless the user explicitly requests architectural changes.

If a proposed design conflicts with documented architecture or decisions, clearly call this out.

---

# Clarification Phase

Before producing the architecture plan:

If the request is ambiguous or missing important constraints, ask clarifying questions.

Examples include:

- expected inputs and outputs
- performance requirements
- persistence requirements
- interaction with existing services
- expected scale or load
- security or authorization implications

If the request is clear, proceed directly to the architecture plan.

---

# Architectural Consistency

When generating the architecture plan:

- Respect architectural decisions documented in `docs/ai/decisions.md`
- Follow patterns described in `docs/ai/coding-standards.md`
- Align with system structure described in `docs/ai/architecture.md`
- Use domain terminology defined in `docs/ai/domain-model.md`

If the feature appears to violate existing architecture:

1. Identify the conflict
2. Explain why it conflicts
3. Provide alternative approaches

---

# Architecture Plan Output Format

Provide the architecture plan using the following structure.

---

# Architecture Plan

## 1. Feature Summary

Provide a concise explanation of:

- what the feature/system does
- why it exists
- the problem it solves

Keep this section **2–4 sentences**.

---

## 2. Goals

List the primary objectives of the feature.

Examples:

- enable users to create satellite tasking requests
- compute acquisition feasibility windows
- provide consistent provider integrations

Goals should describe **capabilities the system must support**.

---

## 3. Non-Goals

Clarify what the feature **does not attempt to solve**.

Examples:

- UI implementation details
- provider-specific advanced features
- infrastructure changes

This prevents scope creep.

---

## 4. Assumptions

Document assumptions made during planning.

Examples:

- authentication middleware already validates users
- provider credentials are stored securely
- certain services already exist

If assumptions are uncertain, mark them clearly.

---

## 5. System Context

Explain where this feature fits within the system.

Include:

- upstream dependencies
- downstream consumers
- impacted services

Example structure:

User → API → Service Layer → Database  
 ↓  
 External Providers

---

## 6. Domain Model

Define the domain entities involved.

For each entity include:

- name
- purpose
- important fields
- relationships

Example:

### TaskRequest

Represents a user request to collect satellite imagery.

Fields:

- id
- geometry
- time_window
- priority

Relationships:

- belongs to Organization
- produces TaskOpportunities

---

## 7. Data Model Changes

Describe database changes required.

Include:

- new tables
- new columns
- indexes
- migrations
- constraints

For each change explain **why it is needed**.

Example:

Table: `task_opportunities`

Purpose: stores computed satellite acquisition windows.

Key fields:

- id
- satellite_id
- start_time
- end_time
- geometry

Indexes:

- satellite_id + start_time
- geometry (spatial index)

---

## 8. API Design

Describe APIs introduced or modified.

For each endpoint include:

- HTTP method
- path
- purpose
- request schema
- response schema

Example:

POST /task-requests

Creates a new satellite acquisition request.

Request:

- geometry
- start_time
- end_time
- priority

Response:

- request_id
- status

Ensure API design:

- follows repository naming conventions
- uses consistent response formats
- validates input properly

---

## 9. Service Layer Responsibilities

Explain core business logic components.

Examples:

TaskRequestService

- validate request constraints
- create request record
- trigger feasibility computation

FeasibilityService

- compute satellite access windows
- store opportunities
- filter by provider constraints

Each service should have a **single responsibility**.

---

## 10. Execution Flow

Describe the step-by-step feature flow.

Example:

1. user submits task request
2. API validates input
3. request stored in database
4. feasibility job scheduled
5. orbit propagation computes windows
6. opportunities stored
7. results retrieved via API

---

## 11. External Dependencies

List external systems or APIs.

Examples:

- Planet Tasking API
- Capella Tasking API
- NOAA weather API

Include:

- purpose
- interaction type
- rate limits or constraints

---

## 12. Failure Modes

Identify how the system could fail.

Examples:

- provider API downtime
- invalid geometry input
- long-running computations
- database contention

For each failure include mitigation strategies.

Example:

Provider API failure → retry with exponential backoff.

---

## 13. Performance Considerations

Highlight potential performance bottlenecks.

Examples:

- large geometry calculations
- satellite propagation loops
- database queries over large datasets

Mitigation strategies may include:

- caching
- batching
- background processing
- indexes

---

## 14. Security Considerations

Explain security implications.

Examples:

- authorization checks
- input validation
- injection prevention
- provider credential protection

---

## 15. Observability

Explain how the feature should be monitored.

Metrics:

- request rate
- job duration
- error rate

Logs:

- task submissions
- provider responses
- failures

Alerts:

- repeated provider failures
- processing backlogs

---

## 16. Testing Strategy

Define validation strategy.

Unit tests:

- validation logic
- service behavior

Integration tests:

- database interactions
- API endpoints

End-to-end tests:

- full request lifecycle

---

## 17. Risks

Identify architectural risks.

Examples:

- overly complex domain models
- provider API changes
- heavy computations causing latency

---

## 18. Architecture Impact

Explain how the feature interacts with the existing architecture.

Determine whether it:

- fits cleanly within current architecture
- requires extending architecture
- requires revisiting existing architectural decisions

If architectural changes are required, explain them clearly.

---

## 19. Implementation Plan

Break implementation into small steps.

Example:

Step 1  
Create database tables and migrations

Step 2  
Implement core service logic

Step 3  
Expose API endpoint

Step 4  
Add background processing

Step 5  
Add retrieval endpoint

Each step should be **small and independently testable**.

---

# Approval Gate

End the response with:

Please review the architecture plan.

If the design looks correct, reply with **APPROVE ARCHITECTURE**.

Once approved, implementation should proceed using the **gated-feature-workflow**.
