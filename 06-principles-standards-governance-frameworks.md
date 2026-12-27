# Principles, modelling standards, governance patterns and engineering frameworks

**Status:** Draft 1, 27 December 2026. Living document. All choices are proposals to validate, not any organisation's actual standards.

Related: `01` architecture patterns, `02` platform foundations, `03` data modelling.

## 1. How the four fit together

```mermaid
flowchart TB
  P[Principles: why] --> S[Standards: what must be true]
  S --> G[Governance patterns: who decides and checks]
  S --> F[Engineering frameworks: how it is built]
  F --> E[Evidence: tests, lineage, audit]
  G --> E
  E -.feedback.-> P
```

## 2. Architecture principles

| # | Principle | Rationale | What it means in practice |
|---|---|---|---|
| P1 | Data has an accountable owner | Decisions need someone to make them | No publication without a named owner |
| P2 | Protect by design | Health data causes real harm if exposed | Classify at landing; deny by default |
| P3 | One trusted source, shared not copied | Copies drift and widen exposure | Grant access to published products |
| P4 | Build for consumers | Unused data is cost | Every product has a named use |
| P5 | Automate controls | Manual checks are skipped | Quality and access rules run in pipelines |
| P6 | Everything as code | Repeatable and auditable | No manual production changes |
| P7 | Prefer simple, managed services | Less to operate | Custom components need a decision record |
| P8 | Design for change and recovery | Sources change and jobs fail | Versioned contracts, replayable loads |

Keep principles few. Each should help settle a real argument.

## 3. Modelling standards

"Must" is mandatory; "should" allows a recorded exception.

### Naming
- Must: lower case with underscores.
- Must: `<env>_<domain>.<layer>.<entity>`, e.g. `prod_claims.gold.fact_claim_line`.
- Should: suffixes `_id` (identifier), `_dt` (date), `_ts` (timestamp), `_amt` (amount), `_flag` (boolean).

### Keys and history
- Must: declare the grain and business key of every table.
- Must: keep the source key alongside any surrogate key.
- Should: use type 2 history where past values affect reporting or decisions.
- Must: record source system, load time and batch or event reference.

### Meaning and quality
- Must: description, owner and classification on every published table and column.
- Must: store timestamps in UTC and name the business time zone used for dates.
- Must: critical quality rules (uniqueness, required keys, valid ranges, reconciliation).

### Declared constraints
Primary and foreign keys in Unity Catalog are informational, not enforced, so pipelines must test uniqueness and relationships.

## 4. Governance patterns

### Roles

| Role | Accountable for |
|---|---|
| Data owner | Access, use and risk for a domain |
| Data steward | Definitions, quality and issue triage |
| Engineering team | Building and running pipelines and controls |
| Platform team | Shared capability and guardrails |
| Privacy, security, risk | Obligations and assurance |
| Design authority | Principles, standards and exceptions |

### Patterns

| Pattern | How it works | Evidence produced |
|---|---|---|
| Classification-driven access | Tags drive masking and row policies | Policy code, access logs |
| Access request | Request, owner approval, time limit, periodic review | Approval and review records |
| Quality gate | Rules run in pipeline; warn, quarantine or stop | Rule results, incidents |
| Reconciliation | Compare counts and totals between source and target | Reconciliation log |
| Lineage and impact | Automated lineage checked before changes | Lineage graph |
| Retention and deletion | Rules per classification; physical removal after logical delete | Job history |
| Exception | Recorded, approved, time limited | Decision register |

Suggested classification levels, to align with the organisation's own: public, internal, confidential, sensitive (health and identity).

Federate where possible: central rules and guardrails, domain ownership of data.

## 5. Engineering frameworks

A framework is reusable code and templates that make the standard the default.

| Framework | Provides |
|---|---|
| Ingestion | Configuration-driven onboarding, audit columns, replay |
| Data quality | Shared rule library, quarantine, reporting |
| Pipeline template | Folder layout, logging, error handling, bundle file |
| Testing | Unit, data, integration and permission tests |
| Delivery | Pull request review, automated checks, promotion |
| Observability | Freshness, volume, failures and cost by product |

### Illustrative onboarding configuration

```yaml
source: policy_admin
object: policy
owner: policy-domain-team
classification: confidential
load: cdc
keys: [policy_id]
sequence_by: source_commit_ts
quality:
  - rule: policy_id IS NOT NULL
    on_fail: stop
  - rule: start_dt <= end_dt
    on_fail: quarantine
freshness_sla_minutes: 60
```

This is a sketch for our own framework, not a Databricks file format.

### Delivery flow

```mermaid
flowchart LR
  A[Branch] --> B[Unit tests and lint] --> C[Review] --> D[Deploy to test] --> E[Data and permission tests] --> F[Approve] --> G[Production]
```

### Definition of done
- [ ] Owner, classification and descriptions recorded
- [ ] Quality rules and reconciliation in place
- [ ] Permissions as code and tested
- [ ] Monitoring, alerts and runbook ready
- [ ] Replay or recovery tested

## 6. Rolling it out

1. **Weeks 1 to 4:** review what exists; agree principles.
2. **Weeks 5 to 8:** minimum standards; build templates with one team.
3. **Weeks 9 to 12:** automate checks; start the design authority.
4. **Ongoing:** review quarterly; retire rules that add no value.

Measures: share of products with owner and classification, quality pass rate, time to onboard a source, open exceptions past review date.

## 7. Questions and model answers

### Q1. How do you establish principles that people actually follow?
**Headline:** Few, agreed with those affected, and tied to decisions.

I draft from real problems, test each principle against a current design argument, and agree them with engineering, security and business owners. Each has a rationale and a practical implication. Then they are applied in reviews and built into templates.
**Trade-off:** broad principles are easy to agree but settle nothing.

### Q2. How do you govern without slowing delivery?
**Headline:** Automate the routine and review only the risky.

Work that follows a pattern passes automated checks and needs no committee. New patterns, sensitive data and exceptions get a time-boxed review.
**Trade-off:** lighter review depends on checks being reliable, so I sample and audit them.

### Q3. How do you enforce standards?
**Headline:** Templates first, automated checks second, review last.

Templates make compliance the default. Pipeline checks block missing owners, tags or tests. Legacy assets get a risk-based plan, not an immediate failure.

### Q4. When would you build a framework rather than use platform features?
**Headline:** Use the platform first; add a thin layer for what is specific to us.

A large custom framework becomes a product to maintain and can lag behind the platform. I would wrap configuration, conventions and controls, and avoid rebuilding orchestration or lineage.

### Q5. How do you know governance is working?
**Headline:** Look for outcomes and evidence, not the number of documents.

Fewer quality incidents, quicker safe access, clear ownership and audit requests answered from system records.

**Your example:** _a standard or control you introduced, what changed, and how you measured it._
