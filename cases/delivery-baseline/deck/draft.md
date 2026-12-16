---
title: "Two years of secure delivery"
subtitle: "What the programme changed, what it cost and what our measures missed"
author: "Product security"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-03-13"
topic: "Secure software delivery"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Leadership team review
# Two years of secure delivery
What the programme changed, what it cost and what our measures missed

Note:
Leadership asked for results, costs, remaining gaps and a proposal for the third year [@base-handbook, Section 23.6]. We show each baseline weakness with its value today, then the gap we found while preparing this review.

---

<!-- layout: section -->
# Where we started
The checkout delivery system before the programme

---

<!-- layout: cards -->
Kicker: The baseline
# Anyone with a key or a commit could change checkout production

## Keys
- 14 long-lived cloud credentials in pipelines
- Three shared runners keeping state

## Changes
- Workflow files editable by all writers
- Branch protection on 27 of 40 repositories

## What shipped
- No SBOM or provenance
- Median 31 days to fix a critical dependency flaw

Source: [@base-handbook, Section 1.6]

Note:
The baseline traced every path from a commit to a running pod. The ranking and the 12-month plan for these paths are in the threat model of the delivery system.

---

<!-- layout: comparison -->
Kicker: How we report
# We report outcomes against the baseline, with the stories behind them

| Option | Shows | Main drawback |
| :--- | :--- | :--- |
| Activity report | Tools deployed and practices introduced | Effort, not results |
| Maturity score | SAMM before and after | Little link to business outcomes |
| Scorecard with stories {.highlight} | Baseline and current values, plus real events | Needs reliable data for every measure |

Source: [@base-handbook, Section 23.6]

Note:
We still report the SAMM reassessment, but on its own slide and not as the headline.

---

<!-- layout: section -->
# What changed
Every weakness of the baseline has a value today

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Scorecard
# Every baseline weakness is closed, and delivery is faster

| Measure | Baseline | Now |
| :--- | :--- | :--- |
| Long-lived pipeline credentials | 14 | None |
| Runners | Three shared, stateful | Ephemeral and hosted |
| Branch and workflow protection | 27 of 40 repositories | 40 of 40 |
| SBOM for checkout production images | None | All |
| Provenance at SLSA Build Level 3 | None | Order, payments, checkout |
| Median days to fix a critical dependency flaw | 31 | 9 |
| Lead time from merge to production | Three days | Under four hours |

Source: [@base-handbook, Section 23.6]

Note:
Delivery held at about 120 deployments a week throughout. The last three long-lived credentials went when the legacy registry was retired.

---

<!-- layout: cards -->
Kicker: What it bought
# The programme already pays back in saved effort and fewer escapes

## Saved effort
- Critical library flaw: 12 person-days, not 60
- PCI DSS preparation: 8 person-days, not 30

## Fewer problems
- Escapes to production: 23 a year to 13
- 37 malicious package versions blocked

## Trust
- Engineers who say checks find real problems: 38% to 71%
- Audit evidence produced continuously

Source: [@base-handbook, Section 23.6]

Note:
Over two years the checkout programme cost about 1.4 million euros, mostly platform and product security time, plus external testing and the bug bounty.

---

<!-- layout: content -->
Kicker: SAMM reassessment
# The product line met eight of its nine maturity targets

- Average across streams: 1.1 at baseline, 1.8 at the reassessment
- Level 3 reached in the build process, for the payment service
- Threat assessment reached 1.5 against a target of 2
- SSDF attestation for the loyalty platform signed without exceptions
- Median time to fix critical findings: 34 days to 9

Source: [@base-handbook, Section 2.6]

Note:
Threat assessment is the one target we missed. Champions run it, and it is the practice that slips first when teams are busy. It stays a target for the third year.

---

<!-- layout: cards -->
Kicker: Two measures that misled us
# We changed two measures when teams met them on paper

## Credentials
- All 14 moved to a secrets manager
- Still long-lived: redefined as "not federated"

## Accepted risk
- Findings closed as accepted: 6% to 31%
- Now two approvals and an expiry date

Source: [@base-handbook, Sections 1.6 and 2.6]

Note:
Both measures went green without any reduction in risk. Each headline measure now has a counter-measure next to it on the dashboard.

---

<!-- layout: section -->
# What we missed
The scorecard counted only what the catalogue listed

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Coverage by repository group
# The acquired chain's 15 repositories were never counted

```diagram
type: coverage-matrix
id: fig-deck-coverage
title: "Delivery controls by repository group"
alt: "Coverage matrix. Checkout's 40 repositories in the service catalogue have full coverage of federated credentials, branch and workflow protection and SBOMs, and partial coverage of provenance at Build Level 3, which covers order, payments and checkout. The acquired chain's e-commerce systems, about 15 repositories with their own pipelines, were never added to the catalogue; their coverage is close to the original baseline and is shown as none."
columns:
  - {id: checkout, label: "Checkout, 40", items: [{label: Federation, coverage: full}, {label: Branch protection, coverage: full}, {label: SBOM, coverage: full}, {label: Provenance, coverage: partial}]}
  - {id: acquired, label: "Acquired, about 15", items: [{label: Federation, coverage: none}, {label: Branch protection, coverage: none}, {label: SBOM, coverage: none}, {label: Provenance, coverage: none}]}
```

Source: [@base-handbook, Section 23.6]

Note:
Every coverage measure was computed over the 40 checkout repositories in the service catalogue. The acquired chain joined after the acquisition, and its systems were never added. Their coverage is close to the original baseline; we show it as none until each control is measured.

---

<!-- layout: cards -->
Kicker: Proposal for the third year
# Bring the acquired chain onto the paved road first

## Count it
- Acquired systems on the scorecard
- Their own baseline, measured

## Close it
- Paved road for their pipelines
- Federation and protection first

## Keep it honest
- Coverage from a reconciled inventory
- Gaps reported as openly as results

Source: [@base-handbook, Section 23.6]

Note:
The order repeats the one that worked for checkout: credentials and protection first, then registry and provenance.

---

<!-- layout: closing -->
# Checkout is protected; the acquired chain is next
Next: the acquired chain's baseline, reported at the next quarterly review
