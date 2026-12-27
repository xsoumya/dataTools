# Working with engineers, platform, security, cloud and delivery teams

**Status:** Draft 1, 28 December 2026. Living document. Scenarios are illustrative.

Related: `05` stakeholders, `06` governance and frameworks, `07` roadmaps.

## 1. Approach

Involve people early, agree who decides what, design with them, and stay until it works in production.

## 2. What each group needs

| Group | Cares about | You bring | You need from them | Rhythm |
|---|---|---|---|---|
| Data engineers | Clear, workable design | Patterns, data models, design support | Feasibility, effort, feedback | Design huddles, code and design reviews |
| Platform | Supportability, consistency | Forecast demand, pattern requirements | Capabilities, guardrails | Fortnightly backlog review |
| Security and privacy | Risk and evidence | Data flows, classification, control design | Requirements, approval | From discovery, then at design gates |
| Cloud | Network, cost, resilience | Connectivity and capacity needs | Landing zone, networking | When design changes infrastructure |
| Delivery leads | Dates, scope, dependencies | Options, sequencing, risks | Priorities, resourcing | Weekly dependency check |
| Business and data owners | Outcomes | Plain-language choices | Definitions, access decisions | At milestones |

## 3. Who decides

R = does the work, A = accountable, C = consulted, I = informed. Agree this with the teams; it varies by organisation.

| Activity | Architect | Data eng | Platform | Security | Cloud | Delivery |
|---|---|---|---|---|---|---|
| Solution design | A/R | C | C | C | C | I |
| Pipeline build | C | A/R | C | I | I | I |
| Platform guardrails | C | C | A/R | C | C | I |
| Security controls approval | R | C | C | A | C | I |
| Network and infrastructure | C | I | C | C | A/R | I |
| Plan and dependencies | C | C | C | C | C | A/R |

## 4. Flow for one solution

```mermaid
flowchart LR
  A[Discovery] --> B[Options] --> C[Design review] --> D[Thin slice] --> E[Build] --> F[Readiness] --> G[Run and learn]
```

| Stage | Done when |
|---|---|
| Discovery | Outcome, data, constraints and owners are known |
| Options | At least two options with cost and risk |
| Design review | Security, platform and cloud concerns recorded and assigned |
| Thin slice | One source flows end to end with controls on |
| Build | Tests and reviews pass |
| Readiness | Monitoring, runbook, recovery and support agreed |
| Run and learn | Patterns updated from what happened |

## 5. Making it scale

- Use templates and configuration so a new source needs little new design.
- Test expected data volume and growth, not only today's.
- Set freshness, recovery and cost targets before building.
- Publish decisions where engineers work: in the repository.
- Keep one visible list of risks and dependencies, each with an owner and date.

## 6. Handling common tensions

| Situation | Response |
|---|---|
| Security review is late in the plan | Share data flows in discovery; agree standard controls once per pattern |
| Delivery date is at risk | Offer reduced scope; keep mandatory controls |
| Engineers disagree with the design | Test both with a short time-boxed spike |
| Platform lacks a capability | Raise it with evidence; agree an interim solution with an end date |
| Cloud network request is slow | Identify it early and track it as a dependency |

## 7. Questions and model answers

### Q1. How do you work with these teams to deliver a solution?
**Headline:** Early involvement, clear ownership, a thin slice first.

I bring the teams in at discovery, agree who decides what, and put options rather than a finished design in front of them. We prove one path end to end, including security and monitoring, then scale it with templates. I stay involved through build and go-live.
**Trade-off:** early consultation takes time but costs less than rework.

### Q2. What do you do when security blocks a design?
**Headline:** Find the risk behind the objection.

I ask what could go wrong and what evidence would satisfy them, then redesign or add compensating controls. If there is still a gap, the accountable risk owner decides, with the options written down. I do not work around the control.

### Q3. How do you make sure the solution scales?
**Headline:** Define what scale means, then test it.

Volume, sources, users and teams all grow differently. I set targets, load test the riskiest part, and use repeatable patterns so onboarding effort does not grow with every source.

### Q4. How do you support engineers without becoming a bottleneck?
**Headline:** Give them clear boundaries and working examples.

Engineers decide within the pattern. I review what is new or risky, run short design sessions and write decisions down.

**Your example:** _Situation, the teams involved, the tension, what you did, the measured result._
