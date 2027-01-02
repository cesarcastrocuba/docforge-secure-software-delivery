# Two years of secure delivery

*What the programme changed, what it cost and what our measures missed*

Product security · 2026-10-09
# Two years of secure delivery

<sub>LEADERSHIP TEAM REVIEW</sub>

What the programme changed, what it cost and what our measures missed

<details>
<summary>Speaker notes</summary>

Leadership asked for results, costs, remaining gaps and a proposal for the third year. Two years count from the baseline of February 2024; the review was held in October 2026, after the reassessment and the attestation. We show each baseline weakness with its value today, then the gap we found while preparing this review.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 1.6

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 23.6

<details>
<summary>Speaker notes</summary>

We still report the SAMM reassessment, but on its own slide and not as the headline.

</details>

## What changed

Every weakness of the baseline has a value today

<sub>SCORECARD</sub>

## Checkout's baseline weaknesses are closed, except full provenance in two teams' services

| Measure | Baseline | Now |
|:--- |:--- |:--- |
| Long-lived pipeline credentials | 14 | None |
| Runners | Three shared, stateful | Ephemeral and hosted |
| Branch and workflow protection | 27 of 40 repositories | 40 of 40 |
| SBOM for checkout production images | None | All |
| Provenance at SLSA Build Level 3 | None | Order, payments, checkout only |
| Median days to fix a critical dependency flaw | 31 | 9 |
| Dependency policy | A wiki page | Three-page policy, internal registry |
| Lead time from merge to production | Three days | Under four hours |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 23.6

<details>
<summary>Speaker notes</summary>

Delivery held at about 120 deployments a week throughout. The last three long-lived credentials went when the legacy registry was retired. The roadmap promised level 3 for every checkout and loyalty image by December 2025. We missed that: storefront, customer accounts and loyalty have level 2 provenance, and their namespaces still run the admission policy in audit mode. So the P3 gate is not met and the plateau stays open. In December 2025 the chief information security officer renewed the acceptance of threat T-06, a modified image that nothing refuses, for the images of storefront, customer accounts and loyalty only. It expires on 30 June 2027, when they must have moved; the head of platform engineering owns the move. These values cover the 40 repositories in the service catalogue only.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 23.6

<details>
<summary>Speaker notes</summary>

The library flaw is the response of July 2026; the 70 days are 48 saved there and 22 in the last PCI DSS preparation. We do not claim payback: the savings we can measure are small next to the cost. The bigger benefit, the breach that did not happen, cannot be measured.

</details>

<sub>SAMM REASSESSMENT</sub>

## The product line met eight of its nine maturity targets

- Average of 30 streams: 1.1 at baseline, 1.8 in January 2026
- Build process at level 3 for the payment service
- Threat assessment reached 1.5 against a target of 2
- Loyalty SSDF attestation signed in April, no exceptions
- Median time to fix critical findings across the product line: 34 days to 9

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 2.6

<details>
<summary>Speaker notes</summary>

Threat assessment is the one target we missed. Champions run it, and it is the practice that slips first when teams are busy. It stays a target for the third year. The nine target streams gained 12 points and the other streams 9, mostly from platform defaults and training; 21 points over 30 streams is the 0.7. The attestation came three and a half months after the plan ended. Root-cause reviews and build tool settings closed in January. The December review of the build path had also found three practices open again on the platform loyalty shares: repository exclusions from the branch rules, laptops that could push images, and no retention rule for attestations. They closed on 31 March, and the chief technology officer signed on 17 April. The SSDF asks for provenance and a way to verify a release, not for a SLSA level, so level 2 for loyalty is no exception. The attestation is against the current SSDF; the mapping will be updated when its next version, which NIST published as a draft last December, is final.

</details>

<sub>WHAT IT COST</sub>

## Checkout cost 1.4 million euros, more than twice its first plan

| Checkout | Million euros | What it covers |
|:--- |:--- |:--- |
| Plan of 2024 | About 0.6 | 12 months of platform work |
| Testing and bug bounty | About 0.4 | Never in the plan |
| Second year of work | About 0.4 | Not in the 2024 plan; the supply chain plan had estimated 0.8 for it |
| Spent in two years | About 1.4 | All of the above |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Sections 11.6 and 23.6

<details>
<summary>Speaker notes</summary>

The 0.6 and the 1.4 million come from the budget and the accounts. The first plan covered a year of building; the second year cost half of what the supply chain plan had estimated for it. External testing, which shows whether the controls hold, was in neither plan. The 1.1 million plan for the whole product line contained the 0.6, not the 1.4; the rest came from the platform and testing budgets. From the third year, testing and running costs are in the plan from the start.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Sections 1.6 and 2.6

<details>
<summary>Speaker notes</summary>

Both measures went green without any reduction in risk. Each headline measure now has a counter-measure next to it on the dashboard.

</details>

<sub>COVERAGE BY REPOSITORY GROUP</sub>

## The acquired chain's repositories were never counted

<a id="fig-deck-coverage"></a>

![Coverage matrix. Checkout's 40 repositories in the service catalogue have full coverage of federated credentials, branch and workflow protection and SBOMs, and partial coverage of provenance at Build Level 3, which covers order, payments and checkout. The acquired chain's remaining systems (supplier portal, SaaS and store integrations), about 15 repositories with their own pipelines, were never added to the catalogue; their coverage is close to the original baseline: partial branch protection and none of the other controls.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Delivery controls by repository group

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 23.6

<details>
<summary>Speaker notes</summary>

Every coverage measure was computed over the 40 checkout repositories in the service catalogue. The acquired chain's remaining systems, about fifteen repositories with their own pipelines, were never added to the catalogue. They are the supplier portal, two SaaS integrations and store integration services; the web shop had already gone in January. Their coverage is close to the original baseline, so the matrix shows what that baseline had: partial branch protection and nothing else. We will replace it with measured values.

</details>

<sub>PROPOSAL FOR THE THIRD YEAR</sub>

## Bring the acquired chain onto the paved road first

### Count it

- Acquired systems on the scorecard
- Their baseline measured by end of January

### Close it

- Paved road for their pipelines
- Federation and protection first

### Keep it honest

- Coverage from a reconciled inventory
- Gaps reported as openly as results

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 23.6

<details>
<summary>Speaker notes</summary>

The order repeats the one that worked for checkout: credentials and protection first, then registry and provenance. The head of platform engineering owns it; the cost comes to the budget review in February 2027 with the measured baseline.

</details>

## Checkout is protected; the acquired chain is next

Next: the acquired chain's baseline, reported at the next quarterly review
