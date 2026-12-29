---
title: The delivery platform as tier 0
summary: The platform team hardens the shared source control and CI/CD platform of checkout in five waves ordered by risk, keeps 120 deployments a week moving, and finds that a repository imported from an acquired company sat outside the protection for four days.
source:
  title: Secure Software Delivery Handbook (release v1.14.0)
  url: https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
  section: "15.6"
---
# The delivery platform as tier 0

This is the brief the platform team works from. Facts marked *(handbook 15.6)* or similar
come from the section of the *Secure Software Delivery Handbook* named in brackets;
figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group builds checkout with five stream-aligned teams on one source control
and CI/CD platform *(handbook 1.6)*. The delivery baseline found 14 long-lived cloud
credentials stored as pipeline secrets, builds on a mix of hosted runners and three
self-hosted runners shared across repositories that kept state between jobs, workflow files editable by every engineer with write access, and branch
protection on 27 of 40 repositories *(handbook 1.6)*. A threat modelling session with the
OWASP CI/CD risks added that pull request builds ran with deployment secrets and that
platform administrators used their everyday accounts *(handbook 15.1)*.

## 2. Business context and drivers

- **The platform holds the keys.** It can deploy and sign every checkout service, yet it is
  run as a developer tool *(handbook 15.1)*.
- **Delivery cannot stop.** About 120 production deployments a week continue, including
  through the sale season *(handbook 15.6)*.
- **A small team.** The platform team has eight engineers with other commitments
  *(handbook 15.6)*.

## 3. The problem

*How can the delivery platform get the controls of a tier 0 system, in an order that
closes the worst paths first, without stopping deployments?*

## 4. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Protected source | Repositories under organization rulesets | All 40 |
| No stored cloud keys | Long-lived cloud credentials in pipelines | None |
| Untrusted code has no secrets | Pull request builds with secrets | None |
| No shared state | Runners that are not ephemeral | None |
| Visible platform | Platform audit log at security operations | Streaming, with alerts |
| Delivery unchanged | Production deployments a week | About 120 *(handbook 15.6)* |

## 5. Scope

In scope: the 40 checkout repositories, runners, platform administration and audit,
pipeline credentials and secrets. Out of scope: the cloud landing zone, build
provenance and the replacement of the legacy image registry, which the delivery programme's
roadmap plans separately *(assumed)*.

## 6. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Head of platform engineering | Owns the platform and the plan |
| Product teams | Adopt the shared templates; keep deploying |
| Security operations | Receives the audit log and the alerts |
| Product security | Ran the threat model; reviews trust policies |
| Chief information security officer | Approves the plan and accepts it |

## 7. What is asked of the team

1. A **migration plan** that takes the platform to tier 0 in waves.
2. A **detection specification** for the platform's most important control.
3. A **presentation** of the outcome to engineering managers and security operations.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Migration plan | Request 1 |
| Detection specification | Request 2 |
| Presentation | Request 3 |

The baseline's own 12-month plan put federation and ephemeral runners first
*(handbook 1.6)*; this case follows the platform team's later order, by what one stolen
account could change fastest *(handbook 15.6)*.

## Trade-offs accepted

The team hardened the existing platform rather than fixing repository by repository,
which would leave shared runners and platform settings untouched, or migrating to a new
platform, which would disrupt delivery for months. The cost is coordination across teams,
staged over two quarters *(handbook 15.6)*.

## Epilogue: what happened

This section is written after the fact; the brief above is what the team started from.
The work took about 110 person-days of platform team time over two quarters and about two
days per product team; deployments continued at about 120 a week with no outage caused by
the changes. The plan was accepted in October 2024 with one exception: three of the 14
credentials pushed images to a legacy registry that accepts only static keys, and they were
revoked when that registry was retired in the next quarter *(handbook 15.3)*. From then on
every objective was met. A purple team exercise the following year,
starting from a compromised developer laptop, could not reach production through the
pipeline. Three months after completion, a repository imported from an acquired company's
instance sat outside the ruleset, with a copied long-lived token, until the weekly policy
check found it four days later *(handbook 15.6)*.

## Provenance

The figures come from Sections 1.6 and 15.1 to 15.6 of the *Secure Software
Delivery Handbook* v1.14.0; the rest is listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *AI software engineering cases*: [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html)
- *Cloud and network architecture cases*: [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html)
- *Infrastructure engineering cases*: [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html)
