# Two years of secure delivery

*What the programme changed, what it cost and what our measures missed*

Product security · 2026-03-13
# Two years of secure delivery

<sub>LEADERSHIP TEAM REVIEW</sub>

What the programme changed, what it cost and what our measures missed

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

Leadership asked for results, costs, remaining gaps and a proposal for the third year. We show each baseline weakness with its value today, then the gap we found while preparing this review.

</details>

## Where we started

The checkout delivery system before the programme

<sub>THE BASELINE</sub>

## Anyone with a key or a commit could change checkout production

### Keys

- 14 long-lived cloud credentials in pipelines
- Three shared runners keeping state

### Changes

- Workflow files editable by all writers
- Branch protection on 27 of 40 repositories

### What shipped

- No SBOM or provenance
- Median 31 days to fix a critical dependency flaw

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 1.6

<details>
<summary>Speaker notes</summary>

The baseline traced every path from a commit to a running pod. The ranking and the 12-month plan for these paths are in the threat model of the delivery system.

</details>

<sub>HOW WE REPORT</sub>

## We report outcomes against the baseline, with the stories behind them

| Option | Shows | Main drawback |
|:--- |:--- |:--- |
| Activity report | Tools deployed and practices introduced | Effort, not results |
| Maturity score | SAMM before and after | Little link to business outcomes |
| Scorecard with stories | Baseline and current values, plus real events | Needs reliable data for every measure |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

We still report the SAMM reassessment, but on its own slide and not as the headline.

</details>

## What changed

Every weakness of the baseline has a value today

<sub>SCORECARD</sub>

## Checkout's baseline weaknesses are closed except provenance for two services

| Measure | Baseline | Now |
|:--- |:--- |:--- |
| Long-lived pipeline credentials | 14 | None |
| Runners | Three shared, stateful | Ephemeral and hosted |
| Branch and workflow protection | 27 of 40 repositories | 40 of 40 |
| SBOM for checkout production images | None | All |
| Provenance at SLSA Build Level 3 | None | Order, payments, checkout |
| Median days to fix a critical dependency flaw | 31 | 9 |
| Dependency policy | A wiki page | Three-page policy, internal registry |
| Lead time from merge to production | Three days | Under four hours |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

Delivery held at about 120 deployments a week throughout. The last three long-lived credentials went when the legacy registry was retired. Provenance covers order, payments and checkout; storefront and customer accounts follow this year. These values cover the 40 repositories in the service catalogue only.

</details>

<sub>WHAT IT BOUGHT</sub>

## Measured so far: 70 person-days saved and 10 fewer escapes a year

### Saved effort

- Critical library flaw: 12 person-days, not 60
- PCI DSS preparation: 8 person-days, not 30

### Fewer problems

- Escapes to production: 23 a year to 13
- 37 malicious package versions blocked

### Trust

- Engineers who say checks find real problems: 38% to 71%
- Audit evidence produced continuously

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

We do not claim payback yet: the savings we can measure are small next to the cost on the next slide. The bigger benefit, the breach that did not happen, cannot be measured.

</details>

<sub>SAMM REASSESSMENT</sub>

## The product line met eight of its nine maturity targets

- Average across streams: 1.1 at baseline, 1.8 at the reassessment
- Build process at level 3 for the payment service
- Threat assessment reached 1.5 against a target of 2
- Loyalty SSDF attestation signed without exceptions
- Median time to fix critical findings across the product line: 34 days to 9

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 2.6

<details>
<summary>Speaker notes</summary>

Threat assessment is the one target we missed. Champions run it, and it is the practice that slips first when teams are busy. It stays a target for the third year.

</details>

<sub>WHAT IT COST</sub>

## Checkout's programme cost more than the plan because it ran longer and wider

| Figure | Scope | Period |
|:--- |:--- |:--- |
| About 1.1 million euros planned | Product line, people time included | 18 months |
| About 1.4 million euros spent | Checkout, plus external testing and the bug bounty | Two years |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Sections 2.6 and 23.6

<details>
<summary>Speaker notes</summary>

The two figures are not the same scope. The plan covered the product line's practices for 18 months; the checkout figure adds external testing, the bug bounty and the six months after the plan. We will report both on one basis from the third year.

</details>

## What we missed

Measures that went green without less risk

<sub>TWO MEASURES THAT MISLED US</sub>

## We changed two measures when teams met them on paper

### Credentials

- All 14 moved to a secrets manager
- Still long-lived: redefined as "not federated"

### Accepted risk

- Findings closed as accepted: 6% to 31%
- Now two approvals and an expiry date

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Sections 1.6 and 2.6

<details>
<summary>Speaker notes</summary>

Both measures went green without any reduction in risk. Each headline measure now has a counter-measure next to it on the dashboard.

</details>

<sub>COVERAGE BY REPOSITORY GROUP</sub>

## The acquired chain's repositories were never counted

<a id="fig-deck-coverage"></a>

![Coverage matrix. Checkout's 40 repositories in the service catalogue have full coverage of federated credentials, branch and workflow protection and SBOMs, and partial coverage of provenance at Build Level 3, which covers order, payments and checkout. The acquired chain's e-commerce systems, about 15 repositories with their own pipelines, were never added to the catalogue; their coverage is close to the original baseline: partial branch protection and none of the other controls.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Delivery controls by repository group

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

Every coverage measure was computed over the 40 checkout repositories in the service catalogue. The acquired chain joined after the acquisition, and its systems were never added. Their coverage is close to the original baseline, so the matrix shows what that baseline had: partial branch protection and nothing else. We will replace it with measured values.

</details>

<sub>PROPOSAL FOR THE THIRD YEAR</sub>

## Bring the acquired chain onto the paved road first

### Count it

- Acquired systems on the scorecard
- Their baseline measured by end of June

### Close it

- Paved road for their pipelines
- Federation and protection first

### Keep it honest

- Coverage from a reconciled inventory
- Gaps reported as openly as results

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 23.6

<details>
<summary>Speaker notes</summary>

The order repeats the one that worked for checkout: credentials and protection first, then registry and provenance. The head of platform engineering owns it; the cost comes to the budget review in June with the measured baseline.

</details>

## Checkout is protected; the acquired chain is next

Next: the acquired chain's baseline, reported at the next quarterly review
