# Data modelling and standards

**Status:** Draft 1, 27 December 2026. Design choices are proposals.

## 1. Which model where

| Layer | Approach | Reason |
|---|---|---|
| Bronze | Source structure | Traceability and replay |
| Silver | Domain entities; Data Vault only if sources are many and volatile | Integration and history |
| Gold | Dimensional models or purpose-built wide tables | Easy and fast to consume |

## 2. Illustrative health insurance domains

Member, Policy, Product, Claim, Provider, Payment, Consent. Confirm the real domains and definitions with the business.

## 3. Standards worth setting

- Naming for catalogs, schemas, tables and columns
- Business definitions and an owner for every published field
- Keys, and how the same member is matched across systems
- History: when to overwrite (SCD type 1) and when to keep versions (SCD type 2)
- Time zones, effective dates and late corrections
- Classification tags
- Quality rules and schema change rules

## 4. Questions and model answers

### Q1. How do you approach modelling a new domain?

**Headline:** Start with the business questions and processes, not the source tables.

I work with domain experts to name the entities, events and definitions, and agree the grain of each fact. I draft a conceptual model, then logical, then physical. I profile the source data early because it often contradicts the description. I test the model against real questions before building widely.

**Trade-off:** a thorough enterprise model takes too long, so I model one domain while agreeing the shared entities.

### Q2. Dimensional model or Data Vault?

**Headline:** Dimensional for consumption; Data Vault only where integration complexity justifies it.

Data Vault handles many changing sources and full history well, but adds tables, joins and skills. Where sources are few and stable, conformed silver entities with dimensional gold are simpler to run.

### Q3. How do you handle schema changes?

**Headline:** Additive changes flow; breaking changes are managed.

Contracts state what producers promise. New optional fields can be accepted. Renames, removals and type changes need notice, a version and a migration window. Automated checks catch changes before consumers do.

**Your example:** _a domain model or mapping you led._
