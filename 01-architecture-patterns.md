# Data platform architecture patterns (Databricks)

**Topic:** Defining architecture patterns across data ingestion, transformation, storage, sharing and consumption.
**Status:** Draft 1, 27 December 2026. Living document.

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

**Questions to rehearse**

1. How do you choose between batch and streaming?
2. When would you use dbt rather than declarative pipelines?
3. How do you protect health data while keeping it useful for analytics and AI?
4. How do you get teams to adopt the patterns?
5. How would you handle a team that needs an exception?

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
