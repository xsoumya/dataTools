# Data platform architecture patterns (Databricks)

**Topic:** Defining architecture patterns across data ingestion, transformation, storage, sharing and consumption.
**Status:** Draft 2, 27 December 2026. Living document.

Design choices below are proposals for discussion, not a description of any organisation's actual platform.

## 1. What a pattern is

A pattern is a reusable, approved way to solve a recurring problem. Each one states:
**when to use it, when not to, the standard components, the controls, and who owns it.**

## 2. Principles

1. Start from the consumer and the latency they need, not from the tool.
2. Prefer managed and declarative services over custom code.
3. One governed copy of data; share it rather than duplicate it.
4. Classify and protect sensitive data (health, PII) from the point of landing.
5. Everything is code: pipelines, permissions and infrastructure.
6. Keep the pattern count small. Exceptions need a recorded decision.

## 3. Reference flow

```mermaid
flowchart LR
  S[Sources: databases, SaaS, events, files] --> I[Ingestion]
  I --> B[Bronze: raw]
  B --> SI[Silver: conformed]
  SI --> G[Gold: data products]
  G --> C[BI, AI, applications]
  G --> SH[Sharing]
  UC[Unity Catalog: access, lineage, audit] -.governs.- B
  UC -.- SI
  UC -.- G
```

## 4. Ingestion

| Pattern | Use when | Standard approach | Watch for |
|---|---|---|---|
| Managed connector | Supported SaaS or database | Lakeflow Connect (Fivetran where there is a gap) | Connector coverage, cost |
| Change data capture | Operational databases, e.g. PostgreSQL | Log-based CDC into bronze, then apply changes | Deletes, ordering, schema drift |
| Event streaming | Low-latency events | Kafka into Structured Streaming or declarative pipelines | Replay, duplicates, contracts |
| File landing | Partner or batch files, logs | Auto Loader from cloud storage | Late or malformed files |
| Query in place | Exploration or data that should not move | Lakehouse Federation | Load on the source, performance |

**Every ingestion has:** a named owner, a data contract, a classification, reconciliation checks and a replay method.

## 5. Transformation

| Layer | Purpose | Rules |
|---|---|---|
| Bronze | Faithful, replayable history | Append only, add load metadata, restricted access |
| Silver | Cleansed, conformed entities | Deduplicate, apply quality expectations, model by domain |
| Gold | Data products for consumers | Dimensional or wide models, agreed definitions, service levels |

- Default engine: Lakeflow Spark Declarative Pipelines for streaming and incremental loads; dbt for SQL-led modelling. Choose one per data product.
- Orchestration: Lakeflow Jobs.
- Failed records: quarantine and alert. Stop the pipeline only for critical rules.

## 6. Storage

- Delta Lake as the default table format; consider Iceberg access where other engines need it.
- Unity Catalog layout: catalog per environment and domain, schema per layer or product.
- Managed tables by default; external only with a stated reason.
- Liquid clustering and predictive optimisation in place of hand-tuned partitioning.
- Define retention, deletion and recovery per classification.

## 7. Sharing

| Consumer | Pattern |
|---|---|
| Another internal domain | Unity Catalog grants on published gold products |
| External partner | Delta Sharing, with agreement, expiry and audit |
| Joint analysis on sensitive data | Clean rooms |
| Application needing events | Publish to Kafka |

## 8. Consumption

| Need | Pattern |
|---|---|
| Dashboards and reporting | SQL warehouse with AI/BI or the enterprise BI tool |
| Natural-language questions | Genie over curated gold tables with defined metrics |
| Machine learning and GenAI | Feature tables, MLflow, Model Serving |
| Low-latency application lookups | Lakebase or a serving store synced from gold |

## 9. Cross-cutting controls

- **Access:** group-based, least privilege; attribute-based policies, row filters and column masks.
- **Security:** private connectivity, encryption, secrets management, audit logs.
- **Regulation to check:** Privacy Act and Australian Privacy Principles, APRA CPS 234 and CPS 230.
- **Operations:** lineage, freshness and quality monitoring, cost tags and budgets.
- **Delivery:** Git, CI/CD, Declarative Automation Bundles, Terraform.

## 10. Example decision record

**Decision:** Log-based CDC for an operational PostgreSQL source.
**Why:** Captures deletes and limits load on the source.
**Rejected:** Nightly full extract (stale, costly); querying in place (affects the source).
**Consequence:** Needs replication slot monitoring and a re-snapshot procedure.

## 11. Interview preparation

**Questions and model answers**

Speak to the headline first, then expand. Add your own example where marked.

### Q1. How do you choose between batch and streaming?

**Headline:** The business decision sets the latency; I choose the cheapest pattern that meets it.

I ask what decision or action depends on the data, how quickly it must happen, and what it costs if the data is late. A fraud check needs seconds. A monthly regulatory report does not.

I then look at the source. An event stream suits streaming naturally, while a system that publishes an end-of-day extract gains nothing from it. I also weigh operations: an always-on stream needs monitoring, replay, state management and on-call support.

There is a useful middle ground. Incremental processing run on a schedule (for example, an available-now trigger) reads only new data, keeps checkpoints and shuts down afterwards. If the need later tightens, the same logic can run continuously with limited change.

**Trade-off to name:** lower latency buys freshness at the price of cost and complexity.

**Likely follow-up:** *How do you handle late or duplicate events?* Watermarks for lateness, idempotent writes and keys for deduplication, and raw history in bronze so I can replay.

**Your example:** _a case where you chose one, and why._

### Q2. When would you use dbt rather than declarative pipelines?

**Headline:** dbt for SQL-led modelling of data already landed; declarative pipelines for streaming and incremental engineering.

dbt suits teams that work mainly in SQL and want version-controlled models, tests, documentation and a clear dependency graph. It fits silver-to-gold business modelling well.

Lakeflow Spark Declarative Pipelines suits streaming sources, change data capture and incremental processing, where the platform manages ordering, retries and checkpoints, and expectations enforce quality inline.

They can sit side by side: declarative pipelines up to silver, dbt for gold. The risk is two ways of doing the same thing, so I would publish a clear boundary, keep one owner per data product, and make sure lineage and monitoring cover both.

**Trade-off to name:** flexibility for teams against the support cost of two toolsets.

**Likely follow-up:** *What if the team only knows SQL?* Declarative pipelines also support SQL, so skills alone do not decide it.

**Your example:** _where you used dbt and what it solved._

### Q3. How do you protect health data while keeping it useful for analytics and AI?

**Headline:** Classify early, restrict by default, and give each use the least identifiable data that still works.

First, classify at ingestion and tag columns in Unity Catalog, so controls follow the data. Raw bronze access is limited to pipeline identities and a small support group.

Second, apply attribute-based policies, column masks and row filters. Analysts see masked or tokenised identifiers; re-identification needs a separate, audited approval.

Third, match the data to the purpose. Trend analysis rarely needs names or full dates of birth. I would use pseudonymised or aggregated gold products, and confirm that the use is consistent with why the data was collected and the consent given.

For AI, the same permissions must apply to Genie, models and retrieval indexes. Prompts, outputs and logs can carry sensitive data too, so they need the same classification and retention rules.

Finally, prove it works: audit logs, access reviews, lineage and deletion testing.

**Trade-off to name:** stronger de-identification can reduce analytical value. Pseudonymised data can still be re-identified, so it remains sensitive.

**Likely follow-up:** *What about non-production?* Use synthetic or masked data, not copies of production.

**Your example:** _a sensitive-data control you designed._

### Q4. How do you get teams to adopt the patterns?

**Headline:** Make the right way the easiest way.

I would start with two or three patterns that a real delivery needs, and build them with that team rather than writing a large standard in advance.

Each pattern gets a short guide, a working template, a deployment bundle and built-in controls, so a team starts with security, monitoring and CI/CD already in place.

I would run design clinics, name an owner for each pattern and take changes by pull request. I would measure adoption: share of new pipelines using a pattern, time to onboard a source, number of exceptions and incidents.

**Trade-off to name:** early consistency against delivery speed. Guardrails for security are mandatory; most other guidance can evolve.

**Likely follow-up:** *What about existing pipelines?* Migrate when they are changing anyway, or when risk justifies it.

**Your example:** _a standard you got others to use, and the result._

### Q5. How would you handle a team that needs an exception?

**Headline:** Understand the need, decide quickly, and record it.

I ask what requirement the pattern fails to meet. Sometimes it can meet it with a small change. Sometimes the pattern is wrong and should be updated.

If an exception is justified, I record the reason, risks, compensating controls, owner and a review date in a decision record. Security, privacy and regulatory controls need approval from their owners, not just from me.

I review exceptions together. Repeated requests of the same kind are a signal to add or change a pattern.

**Trade-off to name:** short-term delivery against long-term support cost.

**Likely follow-up:** *What if you disagree with the team?* Set out the options and risks, then take it to the design authority with a recommendation.

**Your example:** _an exception you approved or declined._

**Your examples (fill in only what you actually did)**

| Theme | Situation | Your action | Measured result |
|---|---|---|---|
| Ingestion patterns (Kafka, PostgreSQL, logs) | | | |
| Domain data models and data products | | | |
| Governance, lineage and reconciliation | | | |
| Migration to a new platform | | | |

**Questions to ask them**

- Where is the platform up to, and which domains come first?
- Which patterns already exist, and where are teams working around them?

## Next topics

- [ ] Platform foundations: cloud, connectivity, security, governance
- [ ] Data modelling and standards
- [ ] Data products
- [ ] Roadmap and stakeholder management
