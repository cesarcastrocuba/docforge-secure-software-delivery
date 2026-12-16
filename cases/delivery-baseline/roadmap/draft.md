---
title: "Roadmap: Secure Delivery Programme of the Commerce Product Line"
subtitle: "Eighteen months, six initiatives, three phases"
doc_type: "roadmap"
baseline: "SAMM average 1.1; 14 long-lived pipeline credentials; 27 of 40 checkout repositories protected; no SBOM or provenance; median 31 days to fix a critical dependency vulnerability"
target: "Nine SAMM target streams met; no standing credential to production; every repository protected; provenance for every checkout and loyalty image; critical dependency vulnerabilities in checkout fixed in under 10 days"
horizon: "2024-Q1 to 2025-Q4"
language: "en"
date: "2024-10-11"
data:
  work_packages: "data/work_packages.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of product security"
  reviewers:
    - "Head of platform engineering"
    - "Checkout engineering managers"
    - "Loyalty platform owner"
  approvers:
    - "Chief information security officer"
    - "Chief technology officer"
  history:
    - version: "1.0.0"
      date: "2024-06-14"
      author: "Head of product security"
      changes: "Nine work packages in six initiatives and three phases, from the gap analysis of 24 May 2024"
    - version: "1.1.0"
      date: "2024-10-11"
      author: "Head of product security"
      changes: "Rule for accepting high and critical findings after the first months of WP-04; WP-01 finished with three legacy-registry credentials left; risk for the acquired chain's systems"
---

# Context and Drivers {#sec-context_and_drivers}

The commerce product line has about 140 engineers in 16 teams and a product security team of four specialists [@base-handbook-2-6]. Its checkout deploys about 120 times a week and peaks at 1,500 orders per second during the annual sale [@base-handbook-1-6]. This roadmap turns the gap analysis of May 2024 into 18 months of work, from July 2024 to December 2025. It also carries the work the threat model of the delivery system started in the first quarter of 2024, so its horizon begins there.

Four drivers shape it:

- **The delivery system is the shortest path to checkout production.** The baseline found 14 long-lived cloud credentials in pipelines and workflow files that 46 engineers could edit. A competitor had just been breached through a stolen pipeline token [@base-handbook-1-6] [@base-handbook-1-2].
- **The board's question.** The board asked how secure development compares with peers, and it expects a measured answer, not a list of tools [@base-handbook-2-6].
- **A partner's attestation.** A business partner asked for an SSDF attestation for the loyalty platform. Until the attestation can be signed, the partner receives a dated plan of action [@base-handbook-2-6] [@base-ssdf].
- **A fixed budget and no slowdown.** About 1.2 million euros over 18 months, people time included, and no control that stops 120 deployments a week [@base-handbook-2-6] [@base-handbook-1-6].

<!-- standards -->

# Baseline Architecture {#sec-baseline_architecture}

The SAMM assessment of April 2024 averaged 1.1 across streams. It found level 2 in secure deployment and security testing and below level 1 in threat assessment, security requirements and defect management [@base-handbook-2-6]. The baseline of the checkout delivery system found:

- shared stateful runners;
- branch protection on only 27 of 40 repositories;
- no SBOM or provenance for any artefact;
- a dependency policy that existed only on a wiki;
- a median of 31 days to fix a critical dependency vulnerability [@base-handbook-1-6].

The threat model of the delivery system ranks the threats and orders the controls. Federation and ephemeral runners come first, protection of branches and workflow files second, and the curated registry and provenance third. That 12-month plan of about 0.6 million euros [@base-handbook-1-6] is funded inside this roadmap, not added to it [@base-assumptions]. Fitting it into the product line's capacity moved the curated registry to the second phase and provenance to the third. The chief information security officer therefore renewed the acceptance of the residual risks of the threat model, T-05 to the P2 gate and T-06 to the P3 gate.

# Target Architecture {#sec-target_architecture}

At the end of 2025 the product line meets its nine SAMM targets: level 3 in the build process and level 2 in the other eight streams [@base-handbook-2-6]. Most of the target is a property of the delivery platform, so teams get it by default:

- every pipeline identity uses a short-lived federated credential, and every job runs on a runner created for it and destroyed after it; this covers the loyalty platform, which builds on the same platform;
- every repository has branch protection, and code owners review every workflow file;
- dependencies come through a curated registry whose policy is code;
- every checkout and loyalty image carries an SBOM and provenance at SLSA Build Level 3, signed by the build platform with keys no build step can read and verified when it is admitted to the cluster.

The rest is practice in the teams. There are five product security specialists and a champion in every team. Threat assessment is triggered by the kind of change, and requirements follow each service's risk tier. Findings sit in one place with an owner and a due date. Critical dependency vulnerabilities in checkout production are fixed in a median of under 10 days, against 31 at the baseline [@base-assumptions].

# Gap Analysis {#sec-gap_analysis}

The gap analysis of 24 May 2024 grouped the assessment's 22 stream-level gaps and the delivery baseline into building blocks [@base-handbook-2-4]. It also holds the SSDF plan of action that the loyalty partner received. Every new or eliminated block belongs to exactly one work package below. Two blocks carry over unchanged: the shared service template and security testing in the pipelines.

# Transition Plateaus {#sec-transition_plateaus}

## P1 Paths under control {#sec-plateau-p1}

July to December 2024. Each package is placed in the plateau whose gate it must pass; several start earlier or run longer. Nobody can reach checkout or loyalty production with a stored key or an unreviewed change. Federation and ephemeral runners finished in September, except for three credentials that only the legacy registry accepts (WP-01). Protection and break-glass are rolled out per repository and finish before the sale freeze (WP-02). Every service gets an owner and a risk tier (WP-08), findings move into one place with remediation targets (WP-04), and the fifth specialist and a champion in every team are in place (WP-03).

**Gate:**

- no pipeline identity without a short-lived federated credential, other than the three legacy-registry credentials, which retire in WP-06;
- 40 of 40 checkout repositories and every loyalty repository protected;
- every finding in one place with an owner;
- a champion with protected time in every team.

## P2 Practices in teams {#sec-plateau-p2}

January to June 2025. Practice moves into the teams. Threat assessment and requirements by tier start with tier 1 services, run by the champions with product security (WP-05). The curated registry replaces direct use of public registries from January, and image pushes move to a registry that accepts federated credentials, which retires the legacy registry and its last three static keys (WP-06).

**Gate:**

- every tier 1 service with a requirement set;
- no build pulls from a public registry directly;
- no long-lived credential in any pipeline.

## P3 Evidence of what ships {#sec-plateau-p3}

July to December 2025. The platform proves what it ships. SBOM and provenance are added for every checkout image, the payment path first, and then for loyalty (WP-07). The partner's SSDF practices for release integrity (PS.2, PS.3) close in this plateau [@base-ssdf]. The product line is reassessed when the 18 months end (WP-09).

**Gate:**

- admission refuses a checkout or loyalty image without valid provenance;
- the reassessment is reported to the steering group.

# Work Packages {#sec-work_packages}

<!-- roadmap-plan -->

The packages form six initiatives [@base-handbook-2-4]:

| Initiative | Packages |
| :--- | :--- |
| Inventory and risk tiers | WP-08 |
| Platform security defaults | WP-01, WP-02, WP-06, WP-07 |
| Security requirements and threat modelling | WP-05 |
| Defect management and remediation targets | WP-04 |
| Champions and training | WP-03 |
| Measurement | WP-09 |

: Initiatives and their packages {#tbl-initiatives}

Each initiative is defined by the outcome it must change. Tools are one of its means. The roadmap buys two products, the curated registry and the training platform. Neither is an initiative of its own [@base-handbook-2-4].

| Item | Cost | Basis |
| :--- | :--- | :--- |
| Whole plan, people time included | About 1.1 million euros of the 1.2 million budget | [@base-handbook-2-6] |
| Checkout delivery controls (WP-01, WP-02, WP-06, WP-07) | About 0.6 million euros, mostly platform engineering time, inside the plan | [@base-handbook-1-6] [@base-assumptions] |
| Fifth specialist, champions' protected time and training platform (WP-03) | Inside the plan; split not published | [@base-handbook-2-6] |

: Cost of the plan {#tbl-cost}

The remaining 0.1 million euros is held as contingency for the third phase, where provenance at Build Level 3 depends on runner changes that are not yet sized [@base-assumptions].

# Dependencies and Risks {#sec-dependencies_and_risks}

| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| A measure is met on paper | High: happened twice | High | Each measure counts the property that reduces risk, and each is checked against the systems once a quarter [@base-handbook-1-6] [@base-handbook-2-6] |
| A control slows the 120 weekly deployments | Medium | High | Platform defaults with a short migration per repository instead of review steps; deployment lead time on the steering group's dashboard [@base-handbook-1-6] |
| Champions lose their protected time | Medium | Medium | Managers agree each champion's ten percent before the champion is named; the guild's attendance is reported quarterly |
| The annual sale freezes changes from mid-November to the end of December | Certain | Medium | No platform migration in the freeze; WP-02 rollouts end by 15 November; the P1 gate is checked in the first week of January [@base-assumptions] |
| Systems of the chain whose acquisition closes on 1 November 2024 stay outside the inventory | Medium | High | The acquired repositories enter WP-08's inventory, with their own baseline, when the integration programme hands them over [@base-assumptions] |
| Provenance at Build Level 3 needs more runner work than planned | Medium | Medium | The payment path first; contingency held for the third phase |

: Dependencies and risks {#tbl-risks}

## Accepted risk is not a fix {#sec-acceptance}

In the first months of the first phase, WP-04 introduced remediation targets measured from the date a finding is reported. Teams met the targets by closing findings as accepted risk without review. In two months, the share of findings closed as accepted rose from 6% to 31% [@base-handbook-2-6]. The median fix time looked better, but no finding had been fixed faster.

Version 1.1 changes the rule. A team that cannot fix a high or critical finding in time may ask to accept it. Acceptance then needs the approval of the product owner and of a product security specialist, and it carries an expiry date. The dashboard shows accepted findings separately from fixed ones [@base-handbook-2-6]. The figure below shows the rule.

```diagram
type: swimlane
orientation: landscape
id: fig-acceptance
title: "Accepting a high or critical finding after version 1.1"
alt: "The findings tracker opens a finding with a due date. The team decides whether it can fix the finding in time. If yes, it fixes and closes it. If no, it asks the product owner, with a reason, to accept the finding; if the product owner does not approve, the team fixes it. If the product owner approves, a product security specialist decides; if not, the team fixes it. If both approve, the tracker records the acceptance with an expiry date and shows it apart from fixed findings. At expiry the finding returns to the team to be fixed."
lanes:
  - {id: tracker, label: Findings tracker}
  - {id: team, label: Team}
  - {id: owner, label: Product owner}
  - {id: security, label: Product security}
steps:
  - {id: open, lane: tracker, kind: task, label: Opens finding with due date, at: 0}
  - {id: intime, lane: team, kind: decision, label: "Fix in time?", at: 0}
  - {id: po, lane: owner, kind: decision, label: "Owner approves?", at: 0}
  - {id: ps, lane: security, kind: decision, label: "Security approves?", at: 0}
  - {id: record, lane: tracker, kind: task, label: "Records acceptance with expiry", at: 2}
  - {id: fix, lane: team, kind: task, label: Fixes and closes, at: 1}
flows:
  - {from: open, to: intime}
  - {from: intime, to: fix, label: "yes"}
  - {from: intime, to: po, label: "no"}
  - {from: po, to: ps, label: "yes"}
  - {from: po, to: fix, label: "no"}
  - {from: ps, to: record, label: "yes"}
  - {from: record, to: fix, label: "at expiry"}
  - {from: ps, to: fix, label: "no"}
```

Two approvals cost time. The rule therefore applies to high and critical findings only. Medium and low findings can still be accepted by the team, with an expiry date [@base-assumptions].

## The credentials measure {#sec-credentials-measure}

The first measure of the programme was met on paper before the roadmap existed. All 14 credentials moved to the secrets manager, but they stayed long-lived, and the pipelines still read them at the start of each job [@base-handbook-1-6]. The measure now counts pipeline identities without a short-lived federated credential [@base-handbook-1-6]. When WP-01 finished in September 2024 it stood at three. Those three credentials push images to the legacy registry, which accepts only static keys. They retire with that registry when image pushes move to a registry that accepts federated credentials in WP-06 [@base-assumptions].

# Governance {#sec-governance}

The programme reports to the existing engineering steering group, chaired by the chief technology officer; it adds no new forum [@base-handbook-2-4]. Each quarter the steering group reviews four measures:

- the assessed SAMM score of each target stream;
- the share of services on the paved road;
- the median time to fix critical findings;
- the share of high-risk changes with a threat model.

Accepted findings are reported next to the fix time, not inside it. A plateau closes only when its gate is met. The roadmap is revised at each gate, and when a measure misses its target in two quarters in a row.
