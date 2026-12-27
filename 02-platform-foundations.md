# Platform foundations: cloud, connectivity, security and governance

**Status:** Draft 1, 27 December 2026. Design choices are proposals, not any organisation's actual platform.

## 1. Building blocks

```mermaid
flowchart TB
  IAM[Identity and groups] --> WS[Workspaces per environment]
  NET[Private networking] --> WS
  WS --> UC[Unity Catalog]
  UC --> ST[Cloud storage]
  WS --> OPS[Logging, monitoring, cost]
  IAC[Terraform and CI/CD] -.provisions.-> WS
  IAC -.provisions.-> NET
```

## 2. Decisions to make

| Area | Recommended starting point | Why |
|---|---|---|
| Environments | Separate dev, test and prod workspaces and catalogs | Limits the impact of mistakes |
| Identity | Single sign-on, automated group sync, service principals for jobs | No shared or personal production credentials |
| Network | Private connectivity, controlled outbound traffic | Reduces exposure and data exfiltration |
| Compute | Serverless where policy allows, otherwise cluster policies | Less to operate, bounded cost |
| Encryption and secrets | Encryption in transit and at rest, managed secrets; own keys where required | Meets security obligations |
| Governance | Unity Catalog with named owners and stewards | One place for access, lineage and audit |
| Provisioning | Terraform for infrastructure, bundles for jobs and pipelines | Repeatable and reviewable |
| Resilience | Agreed recovery time and point objectives per data product | Sets the recovery design and its cost |

## 3. Minimum before the first production workload

- [ ] Identity and access model approved
- [ ] Network design reviewed by security
- [ ] Data classification applied
- [ ] Audit logs collected and monitored
- [ ] Recovery tested
- [ ] Cost tags and budget alerts on
- [ ] Support ownership agreed

## 4. Questions and model answers

### Q1. How would you set up a Databricks platform for a large enterprise?

**Headline:** A small, secure, automated foundation first, then grow with real use cases.

I start with obligations and constraints: data sensitivity, regulation, cloud standards and recovery needs. I agree the identity, network, environment and catalog design with security, cloud and platform teams. It is all provisioned as code. I then prove it with one real data product end to end, which exposes gaps that a design review misses.

**Trade-off:** time spent on foundations against early delivery. I fix what is costly to change later, such as identity, network and catalog layout.

### Q2. How do you design access control?

**Headline:** Group-based, least privilege, managed as code.

People get access through groups tied to roles, never one by one. Jobs run as service principals. Data owners approve access to their products. Sensitive columns and rows are protected by tag-driven policies. Privileged access is temporary and logged, and access is reviewed on a schedule.

**Trade-off:** very fine-grained roles are precise but hard to maintain.

### Q3. How do you control cost?

**Headline:** Make cost visible to the team that creates it.

I tag workloads by domain and product, report from system tables, set budgets and alerts, and limit compute through policies. Then I review the most expensive jobs regularly and tune them.

**Trade-off:** tight limits save money but can block legitimate work, so there needs to be a quick way to ask for more.

**Your example:** _a cloud foundation or security control you built._
