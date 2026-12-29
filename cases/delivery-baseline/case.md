---
title: Baseline and plan of the secure delivery programme
summary: The retailer maps every path by which a change reaches checkout production, measures its development practices against SAMM, plans 18 months of work in six initiatives and reports two years of results, including the gaps its own measures had hidden.
source:
  title: Secure Software Delivery Handbook (release v1.14.0)
  url: https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
  section: "1.6"
---
# Baseline and plan of the secure delivery programme

This is the brief the product security team works from. Facts marked *(handbook
1.6)* or similar come from the section of the *Secure Software Delivery Handbook*
named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group, the retailer of the architecture and security cases, sells
online and in stores. Its checkout is built by five stream-aligned teams (storefront,
checkout, order, payments and customer accounts) and a platform team of eight. About 40
repositories hold 60 deployable services and libraries: a JVM language for the back end
and TypeScript for the storefront and its back end for front end. Code is hosted on a
cloud source control service; builds run on hosted runners and on self-hosted runners in
the primary cloud; services run on managed Kubernetes *(handbook 1.6)*.

The checkout deploys about 120 times a week and must stay available during the annual
sale, when traffic peaks at 1,500 orders per second *(handbook 1.6)*. It sits in the
wider commerce product line: about 140 engineers in 16 teams, with a product security
team of four specialists *(handbook 2.6)*.

## 2. Business context and drivers

- **A competitor's breach.** A competitor disclosed a breach through a stolen pipeline
  token in December 2023 *(assumed)*, and the chief information security officer asked
  for a baseline of the checkout delivery system within six weeks, without stopping
  delivery *(handbook 1.6)*.
- **The board's question.** The board asked how secure development compared with peers
  *(handbook 2.6)*.
- **A partner's attestation request.** A business partner asked for an SSDF attestation
  for the loyalty platform *(handbook 2.6)*.
- **A budget.** About 1.2 million euros over 18 months for the product line, people time
  included *(handbook 2.6)*.

## 3. Current state

| Area | Before the programme |
| --- | --- |
| Write access | 46 engineers with write access to the checkout repositories *(handbook 1.2)* |
| Pipeline credentials | 14 long-lived cloud credentials stored as pipeline secrets *(handbook 1.6)* |
| Runners | Three self-hosted runners shared across repositories, keeping state between jobs *(handbook 1.6)* |
| Pipeline definitions | Workflow files editable by every engineer with write access *(handbook 1.6)* |
| Branch protection | 27 of 40 repositories *(handbook 1.6)* |
| What was shipped | No SBOM or provenance for any artefact; dependency policy only on a wiki *(handbook 1.6)* |
| Fixing | Median 31 days to fix a critical dependency vulnerability in production *(handbook 1.6)* |
| Maturity | SAMM average 1.1 across the 30 streams of the product line *(handbook 2.6)* |

## 4. The problem

*Which paths can change what runs in checkout production, which of them does nobody
control, and what should the programme fix first with a fixed budget and without slowing
120 deployments a week?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| No standing keys to production | Pipeline identities without a short-lived federated credential | 14 *(handbook 1.6)* | 0 |
| Every path reviewed | Repositories with branch and workflow protection | 27 of 40 *(handbook 1.6)* | 40 of 40 |
| Know what was shipped | Production artefacts with provenance | None *(handbook 1.6)* | All of checkout |
| Fix fast | Median days to fix a critical dependency vulnerability in checkout production | 31 *(handbook 1.6)* | Under 10 *(assumed)* |
| Practices at target | SAMM targets met | None of 9 | All 9 *(handbook 2.6)* |

## 6. Scope

In scope: the checkout delivery system (source control, pipelines, runners, registries,
secrets, deployment tools) and the development practices of the commerce product line.
Out of scope: the production runtime's own security, which the security architecture
cases cover.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Chief information security officer | Sponsor; monthly measures |
| Head of platform engineering | Owns the delivery platform and most of the work |
| Product security team | Runs the baseline, the assessment and the programme |
| Checkout engineering managers | Delivery speed during the change |
| Loyalty platform owner | The partner's attestation |

## 8. Requirements

1. Map the paths to production of the checkout and the threats on each.
2. Measure the product line's practices against SAMM and set risk-based targets.
3. Plan the work within the budget, in phases, with measures.
4. Report the results after two years.

## 9. Constraints

- Delivery may not stop, and the annual sale is a change freeze *(assumed)*.
- Two product security engineers and half of one platform engineer for the baseline
  *(handbook 1.6)*.

## 10. Assumptions and open questions

Dates, the ratings of the threat model, the SAMM scores per practice other than those the
handbook gives, the initiative names and the work package dates are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked of the security team

1. A **threat model** of the checkout delivery system.
2. A **gap analysis** of the product line against its SAMM targets and the baseline.
3. A **roadmap** of the 18-month programme.
4. A **presentation** of two years of results for the leadership team.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Threat model | Requirement 1 |
| Gap analysis | Requirement 2 |
| Roadmap | Requirement 3 |
| Presentation | Requirement 4 |

## Trade-offs accepted

The baseline mapped paths instead of scanning code, which needed platform engineers'
time; the plan set targets per stream from the retailer's own risks instead of copying
common practice, which needed interviews with 38 busy people *(handbook 1.6, 2.6)*.

## What happened

The baseline took five weeks and about 60 person-days. Its first measure was met on
paper within two months: the 14 credentials moved to the secrets manager, but stayed
long-lived, so the measure was redefined and federation finished the following quarter
*(handbook 1.6)*. Three of the 14 pushed images to a legacy registry that accepts only static
keys; they were retired with it one quarter later *(handbook 15.3)*. In the first phase, remediation targets led teams to close findings as
accepted risk, from 6% to 31% in two months, until acceptance needed two approvals and
an expiry date *(handbook 2.6)*.

After two years, long-lived pipeline credentials were gone, all 40 repositories were
protected and the median fix time was 9 days *(handbook 23.6)*. Eight of the nine SAMM targets were met; threat assessment stopped at 1.5 *(handbook 2.6)*. The loyalty attestation was
signed without exceptions *(handbook 2.6)*, but only on 17 April 2026: a review of the shared build path in December had
reopened three practices, and the chief technology officer waited until they were closed on 31 March *(assumed)*. Checkout had cost 1.4 million
euros over the two years from the baseline *(handbook 23.6)* against a first plan of 0.6 million *(handbook 1.6)*. Preparing the
review also showed that the acquired chain's 15 remaining repositories (supplier portal, two
SaaS integrations and store integration services) had never been counted *(handbook 23.6)*.

## Provenance

The figures come from Sections 1.2, 1.6, 2.1, 2.2, 2.4, 2.5, 2.6, 15.1, 15.3 and 23.6 of the *Secure Software
Delivery Handbook* v1.14.0. The acquired chain and its closing date of 1 November 2024 are those of
the enterprise architecture and security architecture cases.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Data engineering cases*: [Every value check passed](https://cesarcastrocuba.github.io/docforge-data-engineering/site/price-pipeline/index.html)
