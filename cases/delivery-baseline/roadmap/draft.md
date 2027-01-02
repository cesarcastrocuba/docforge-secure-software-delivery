# Roadmap: Secure Delivery Programme of the Commerce Product Line

*Eighteen months, six initiatives, three phases*

2024-10-11
<a id="sec-context_and_drivers"></a>

# Context and Drivers

The commerce product line has about 140 engineers in 16 teams and a product security team of four specialists [1]. Its checkout deploys about 120 times a week and peaks at 1,500 orders per second during the annual sale [2]. This roadmap turns the gap analysis of May 2024 into 18 months of work, from July 2024 to December 2025. It also carries the work the threat model of the delivery system started in the first quarter of 2024, so its horizon begins there.

Four drivers shape it:

- **The delivery system is the shortest path to checkout production.** The baseline found 14 long-lived cloud credentials in pipelines and workflow files that 46 engineers could edit. A competitor had just been breached through a stolen pipeline token [2] [3].
- **The board's question.** The board asked how secure development compares with peers, and it expects a measured answer, not a list of tools [1].
- **A partner's attestation.** A business partner asked for an SSDF attestation for the loyalty platform. Until the attestation can be signed, the partner receives a dated plan of action [1] [4].
- **A fixed budget and no slowdown.** About 1.2 million euros over 18 months, people time included, and no control that stops 120 deployments a week [1] [2].

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline Architecture

The SAMM assessment of April 2024 averaged 1.1 across streams. It found level 2 in secure deployment and security testing and below level 1 in threat assessment, security requirements and defect management [1]. The baseline of the checkout delivery system found:

- shared stateful runners;
- branch protection on only 27 of 40 repositories;
- no SBOM or provenance for any artefact;
- a dependency policy that existed only on a wiki;
- a median of 31 days to fix a critical dependency vulnerability [2].

The threat model of the delivery system ranks the threats and orders the controls. Federation and ephemeral runners come first, protection of branches and workflow files second, and the curated registry and provenance third. That 12-month plan of about 0.6 million euros [2] is funded inside this roadmap, not added to it [1]. Fitting it into the product line's capacity moved the curated registry to the second phase and provenance to the third. The chief information security officer therefore renewed three acceptances of the threat model:

- T-01 until 15 November 2024, only for the three legacy-registry credentials; the chief information security officer extended it on 27 September 2024, and this version confirms it;
- T-05 until the P2 gate;
- T-06 until the P3 gate, because until then nothing checks at admission where an image was built.

<a id="sec-target_architecture"></a>

# Target Architecture

At the end of 2025 the product line meets its nine SAMM targets: level 3 in the build process and level 2 in the other eight streams [1]. Most of the target is a property of the delivery platform, so teams get it by default:

- every pipeline identity uses a short-lived federated credential, and every job runs on a runner created for it and destroyed after it; this covers the loyalty platform, which builds on the same platform;
- every repository has branch protection, and code owners review every workflow file;
- dependencies come through a curated registry whose policy is code;
- every checkout and loyalty image carries an SBOM and provenance at SLSA Build Level 3, signed by the build platform with keys no build step can read and verified when it is admitted to the cluster.

The rest is practice in the teams. There are five product security specialists and a champion in every team. Threat assessment is triggered by the kind of change, and requirements follow each service's risk tier. Findings sit in one place with an owner and a due date. Critical dependency vulnerabilities in checkout production are fixed in a median of under 10 days, against 31 at the baseline [5].

<a id="sec-gap_analysis"></a>

# Gap Analysis

The gap analysis of 24 May 2024 grouped the assessment's 22 stream-level gaps and the delivery baseline into building blocks [6]. It also holds the SSDF plan of action that the loyalty partner received. Every new or eliminated block belongs to exactly one work package below. Two blocks carry over unchanged: the shared service template and security testing in the pipelines.

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

<a id="sec-plateau-p1"></a>

## P1 Paths under control

July to December 2024. Each package is placed in the plateau whose gate it must pass; several start earlier or run longer. At the end of P1 no stored key and no unreviewed change can deploy to checkout or loyalty production. One path stays open until P3: a pipeline job that is compromised can still push an image, and nothing refuses it at admission (T-06).

Federation and ephemeral runners finished in September, except for three credentials that only the legacy registry accepts (WP-01). The platform team's rulesets have protected all 40 checkout repositories since June. What is left of WP-02 is the loyalty repositories, the break-glass procedure for the incident script and the responsibility matrix; all three finish before the sale freeze. The new image registry, the first step of WP-06, is brought forward to October so that the three credentials retire before the freeze too. Every service gets an owner and a risk tier (WP-08), findings move into one place with remediation targets (WP-04), and the fifth specialist and a champion in every team are in place (WP-03).

**Gate:**

- no pipeline identity without a short-lived federated credential; the three legacy-registry credentials revoked by 15 November;
- 40 of 40 checkout repositories and every loyalty repository protected;
- every high and critical finding in one place with an owner; the medium and low ones follow by March 2025, when WP-04 ends;
- a champion with protected time in every team.

<a id="sec-plateau-p2"></a>

## P2 Practices in teams

January to June 2025. Practice moves into the teams. Threat assessment and requirements by tier start with tier 1 services, run by the champions with product security (WP-05). The curated registry replaces direct use of public registries, pipeline by pipeline, between January and March (WP-06).

**Gate:**

- every tier 1 service with a requirement set;
- no build pulls from a public registry directly;
- the dependency policy enforced by the registry, and the wiki page withdrawn.

<a id="sec-plateau-p3"></a>

## P3 Evidence of what ships

July to December 2025. The platform proves what it ships. The design and the build template of WP-07 start in the second quarter, as soon as both registries are in place. SBOM and provenance are then added for every checkout image, the payment path first, and after that for loyalty. The partner's SSDF practices for release integrity (PS.2, PS.3) close in this plateau, together with design review (PW.2) and root causes (RV.3) [4]. The attestation itself is not a gate: it is signed when a check of all 19 practices finds none open. The product line is reassessed when the 18 months end (WP-09).

**Gate:**

- admission refuses a checkout or loyalty image without valid provenance;
- the reassessment is reported to the steering group.

<a id="sec-work_packages"></a>

# Work Packages

Each package has one owner and starts only after the packages it depends on have delivered what it needs.

<a id="tbl-roadmap-packages"></a>**Table 1.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| WP-01 — Federated short-lived credentials and ephemeral runners | P1 Paths under control | 2024 Q1 | 2024 Q3 | — | Platform engineering |
| WP-02 — Branch and workflow protection with break-glass and a responsibility matrix | P1 Paths under control | 2024 Q2 | 2024 Q4 | — | Platform engineering |
| WP-03 — Fifth specialist and champions with a training platform | P1 Paths under control | 2024 Q3 | 2024 Q4 | — | Head of product security |
| WP-04 — Findings in one place and remediation targets | P1 Paths under control | 2024 Q3 | 2025 Q1 | — | Product security |
| WP-08 — Service inventory with owners and risk tiers | P1 Paths under control | 2024 Q3 | 2024 Q3 | — | Head of product security |
| WP-06 — Curated dependency registry and federated image registry | P2 Practices in teams | 2024 Q4 | 2025 Q1 | WP-01 | Platform engineering |
| WP-09 — Programme measures and reassessment | P3 Evidence of what ships | 2024 Q4 | 2025 Q4 | WP-08 | Head of product security |
| WP-05 — Threat assessment and security requirements by risk tier | P2 Practices in teams | 2025 Q1 | 2025 Q4 | WP-03, WP-08 | Product security |
| WP-07 — SBOM and provenance at SLSA Build Level 3 for checkout and loyalty | P3 Evidence of what ships | 2025 Q2 | 2025 Q4 | WP-01, WP-02, WP-06 | Platform engineering |

<a id="tbl-roadmap-timeline"></a>**Table 2.** Transition timeline

| ID | 2024 Q1 | 2024 Q2 | 2024 Q3 | 2024 Q4 | 2025 Q1 | 2025 Q2 | 2025 Q3 | 2025 Q4 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| WP-01 | ■ | ■ | ■ |  |  |  |  |  |
| WP-02 |  | ■ | ■ | ■ |  |  |  |  |
| WP-03 |  |  | ■ | ■ |  |  |  |  |
| WP-04 |  |  | ■ | ■ | ■ |  |  |  |
| WP-08 |  |  | ■ |  |  |  |  |  |
| WP-06 |  |  |  | ■ | ■ |  |  |  |
| WP-09 |  |  |  | ■ | ■ | ■ | ■ | ■ |
| WP-05 |  |  |  |  | ■ | ■ | ■ | ■ |
| WP-07 |  |  |  |  |  | ■ | ■ | ■ |

The packages form six initiatives [6]:

<a id="tbl-initiatives"></a>**Table 3.** Initiatives and their packages

| Initiative | Packages |
| :--- | :--- |
| Inventory and risk tiers | WP-08 |
| Platform security defaults | WP-01, WP-02, WP-06, WP-07 |
| Security requirements and threat modelling | WP-05 |
| Defect management and remediation targets | WP-04 |
| Champions and training | WP-03 |
| Measurement | WP-09 |

Each initiative is defined by the outcome it must change. Tools are one of its means. The roadmap buys two products, the curated registry and the training platform. Neither is an initiative of its own [6].

<a id="tbl-cost"></a>**Table 4.** Cost of the plan

| Item | Cost | Basis |
| :--- | :--- | :--- |
| Whole plan, people time included | About 1.1 million euros of the 1.2 million budget | [1] |
| Checkout delivery controls (WP-01, WP-02, WP-06, WP-07) | About 0.6 million euros, mostly platform engineering time, inside the plan; external testing and the bug bounty not included | [2] [5] |
| Everything else: fifth specialist, champions' protected time, training platform, findings store and requirements (WP-03, WP-04, WP-05, WP-08, WP-09) | About 0.5 million euros, the rest of the plan | [1] |

The remaining 0.1 million euros is held as contingency for the third phase, where provenance at Build Level 3 depends on runner changes that are not yet sized [5].

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

<a id="tbl-risks"></a>**Table 5.** Dependencies and risks

| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| A measure is met on paper | High: it happened twice in 2024 | High | Each measure counts the property that reduces risk, and each is checked against the systems once a quarter [2] [1] |
| A control slows the 120 weekly deployments | Medium | High | Platform defaults with a short migration per repository instead of review steps; deployment lead time on the steering group's dashboard [2] |
| Champions lose their protected time | Medium | Medium | Managers agree each champion's ten percent before the champion is named; the guild's attendance is reported quarterly |
| The annual sale freezes changes from mid-November to the end of December | Certain | Medium | No platform migration in the freeze; the WP-02 rollouts and the move to the new image registry end by 15 November; the P1 gate is checked in the first week of January [5] |
| Systems of the chain whose acquisition closes on 1 November 2024 stay outside the inventory | Medium | High | The acquired repositories enter WP-08's inventory, with their own baseline, when the integration programme hands them over [5] |
| Provenance at Build Level 3 needs more runner work than planned | Medium | Medium | The payment path first; contingency held for the third phase |

<a id="sec-acceptance"></a>

## Accepted risk is not a fix

In the first months of the first phase, WP-04 introduced remediation targets measured from the date a finding is reported. Teams met the targets by closing findings as accepted risk without review. In two months, the share of findings closed as accepted rose from 6% to 31% [1]. The median fix time looked better, but no finding had been fixed faster.

Version 1.1 changes the rule. A team that cannot fix a high or critical finding in time may ask to accept it. Acceptance then needs the approval of the product owner and of a product security specialist, and it carries an expiry date. The dashboard shows accepted findings separately from fixed ones [1]. The figure below shows the rule.

<a id="fig-acceptance"></a>

![The findings tracker opens a finding with a due date. The team decides whether it can fix the finding in time. If yes, it fixes and closes it. If no, it asks the product owner, with a reason, to accept the finding; if the product owner does not approve, the team fixes it. If the product owner approves, a product security specialist decides; if not, the team fixes it. If both approve, the tracker records the acceptance with an expiry date and shows it apart from fixed findings. At expiry the finding returns to the team to be fixed.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: Accepting a high or critical finding after version 1.1

Two approvals cost time. The rule therefore applies to high and critical findings only. Medium and low findings can still be accepted by the team, with an expiry date [5].

<a id="sec-credentials-measure"></a>

## The credentials measure

The first measure of the programme was met on paper before the roadmap existed. All 14 credentials moved to the secrets manager, but they stayed long-lived, and the pipelines still read them at the start of each job [2]. The measure now counts pipeline identities without a short-lived federated credential [2]. When WP-01 finished in September 2024 it stood at three. Those three credentials push images to the legacy registry, which accepts only static keys. They retire with that registry by 15 November, when the last image pushes have moved to the registry that accepts federated credentials [5]. Until then each of them can only push to the legacy registry, and security operations is alerted when one is used from outside the pipeline's addresses.

<a id="sec-governance"></a>

# Governance

The programme reports to the existing engineering steering group, chaired by the chief technology officer; it adds no new forum [6]. Each quarter the steering group reviews four measures:

- the assessed SAMM score of each target stream;
- the share of services on the paved road;
- the median time to fix critical findings;
- the share of high-risk changes with a threat model.

Accepted findings are reported next to the fix time, not inside it. A plateau closes only when its gate is met. The roadmap is revised at each gate, and when a measure misses its target in two quarters in a row.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 2.6: From SAMM assessment to an 18-month plan*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch02-secure-development-programmes-and-maturity.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 1.6: Baseline of the checkout delivery system*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 1.2: The delivery system as an attack surface*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
4. National Institute of Standards and Technology (2022). *NIST SP 800-218, Secure Software Development Framework (SSDF) Version 1.1*. https://csrc.nist.gov/pubs/sp/800/218/final
5. DocForge secure software delivery examples (2026). *Delivery baseline case: illustrative assumptions (cases/delivery-baseline/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/delivery-baseline/assumptions.yaml
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 2.4: Building the programme roadmap*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch02-secure-development-programmes-and-maturity.qmd
