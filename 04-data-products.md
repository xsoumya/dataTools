# Data products

**Status:** Draft 1, 27 December 2026. Design choices are proposals.

## 1. Definition

A data product is data that a named team publishes for others to rely on, with a defined meaning, quality and service level.

## 2. Product specification template

| Field | Example (illustrative) |
|---|---|
| Name | Claims summary |
| Owner | Claims domain |
| Purpose and users | Claims trend reporting for analysts |
| Grain | One row per claim line |
| Classification | Sensitive health information |
| Freshness | Daily by 7:00 am |
| Quality rules | Unique claim line key; member key present |
| Access | On approval by the owner; identifiers masked |
| Version and support | v1; owning team's support queue |

## 3. Lifecycle

```mermaid
flowchart LR
  A[Need] --> B[Contract] --> C[Build] --> D[Publish] --> E[Monitor] --> F[Change or retire]
```

## 4. Questions and model answers

### Q1. What makes a good data product?

**Headline:** People can find it, understand it, trust it and get access to it.

It has an owner, clear definitions, measured quality, a stated freshness level, documented lineage and controlled access. It also has real users. A table nobody uses is not a product.

### Q2. How do you decide which to build first?

**Headline:** Value, feasibility and reuse.

I pick a product tied to a business outcome, with available data, a willing owner and more than one likely consumer. It should also exercise the platform patterns.

**Trade-off:** a quick single-use win builds confidence, while a reusable product pays off later.

### Q3. Who owns data quality?

**Headline:** The domain that produces the data owns it; the platform provides the tools.

Rules are agreed with consumers, run in the pipeline and reported openly. Issues are fixed at source where possible, not patched downstream.

**Your example:** _a reusable dataset you delivered and who used it._
