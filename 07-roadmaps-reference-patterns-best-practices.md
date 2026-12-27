# Architecture roadmaps, reference patterns and best practices

**Status:** Draft 1, 27 December 2026. Living document. All plans and examples are illustrative proposals.

Related: `01` architecture patterns, `05` roadmap and stakeholders, `06` principles and governance. `05` outlines one engagement; this covers the broader data landscape.

## 1. What "contributing" means here

The data platform is one part of a wider landscape: operational systems, integration, analytics, AI and legacy warehouses. The aim is to shape direction across them, working with other architects rather than around them.

## 2. Building a roadmap

```mermaid
flowchart LR
  D[Business drivers] --> C[Current state] --> T[Target state] --> G[Gaps] --> W[Work packages] --> R[Sequenced roadmap]
  R -.quarterly review.-> D
```

| Step | Questions | Output |
|---|---|---|
| Drivers | Which outcomes and risks matter? | Short list with owners |
| Current state | What exists, what hurts, what is ending support? | Capability and system map |
| Target state | What must be true in two to three years? | One-page target view |
| Gaps | What is missing or duplicated? | Gap register |
| Work packages | What delivers value in under a quarter or two? | Scoped items with dependencies |
| Sequence | What must come first? | Now, next, later |

TOGAF's Architecture Development Method follows a similar path; use as much of it as the decision needs.

### Prioritisation
Score each item from 1 to 5 on value, risk reduction, reuse and effort. Priority = (value + risk reduction + reuse) / effort. Use the score to start the discussion, not to end it.

### Illustrative roadmap

| Capability | Now (0 to 6 months) | Next (6 to 12) | Later (12+) |
|---|---|---|---|
| Ingestion | Standard CDC and file patterns | Event streaming, self-service onboarding | Retire bespoke feeds |
| Governance | Ownership, classification, access | Automated quality and lineage reporting | Federated domain ownership |
| Consumption | First data products | Shared metrics, Genie on curated data | Governed AI use cases at scale |
| Legacy | Inventory and dependencies | Migrate priority workloads | Decommission |

## 3. Reference patterns

A reference pattern is a worked, reusable design. Keep each to about two pages.

### Template
| Field | Content |
|---|---|
| Name and version | |
| Problem | |
| Use when / do not use when | |
| Diagram and components | |
| Security and data classification | |
| Operations: monitoring, recovery, cost | |
| Template repository | |
| Owner and review date | |

### Candidate catalogue
1. Database change data capture to lakehouse
2. Event streaming ingestion
3. Secure partner data exchange
4. Domain data product publication
5. Serving data to applications
6. Retrieval for GenAI over governed documents
7. Legacy warehouse workload migration

Lifecycle: proposed, trial, approved, deprecated. A pattern is approved only after one real use.

## 4. Best practices

| Area | Practice |
|---|---|
| Design | Record significant decisions and the options rejected |
| Delivery | Version control, automated tests, promotion through environments |
| Data | Contracts with producers; reconcile critical data |
| Security | Least privilege; no production data in development without controls |
| Operations | Freshness and failure alerts; runbooks; tested recovery |
| Cost | Tag, report and review the largest workloads |
| AI | Curated, permissioned data; evaluate outputs; keep a human accountable |

Share them through short guides in Git, templates, a community of practice and design clinics.

## 5. Legacy migration

| Choice | Use when |
|---|---|
| Retire | No real consumers remain |
| Retain | Change cost or risk outweighs benefit for now |
| Rehost or convert | Logic is sound and needs to move quickly |
| Redesign | Logic or model no longer fits |

Move in slices by business capability, run in parallel, reconcile, get owner sign-off, then decommission.

## 6. Questions and model answers

### Q1. How do you build a data architecture roadmap?
**Headline:** Start from business outcomes and sequence by value and dependency.

I confirm the drivers, map the current state, agree a target view and break the gap into work that delivers something each quarter. I make dependencies and assumptions visible and review it quarterly.
**Trade-off:** a detailed long-range plan looks reassuring but dates quickly, so only the near term is detailed.

### Q2. How do you balance strategy with delivery pressure?
**Headline:** Build the strategic pattern through real projects.

Each delivery adds a reusable piece. Where a tactical shortcut is needed, I record it as debt with an owner and a date to revisit.

### Q3. How do you influence teams you do not manage?
**Headline:** Be useful to them.

I learn their constraints, offer working templates, involve them in the design and give credit. Standards they helped write are easier to adopt.

### Q4. How do you keep reference patterns current?
**Headline:** Give each an owner and a review date.

I track use and exceptions, accept changes by pull request and deprecate with a migration note.

### Q5. How would you connect the data platform to the broader landscape?
**Headline:** Agree the boundaries and interfaces.

I work with integration, application and security architects on who owns events, APIs and master data, and how operational systems consume analytical results. Shared definitions and contracts matter more than one tool.

**Your example:** _a roadmap or cross-team design you shaped, and what happened._
