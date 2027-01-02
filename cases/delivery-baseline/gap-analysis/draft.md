# Gap Analysis: Secure Development of the Commerce Product Line

*SAMM practices and the checkout delivery baseline against risk-based targets*

2024-05-24
<a id="sec-purpose_scope"></a>

# Purpose and Scope

The board asked how the retailer's secure development compared with its peers, and a business partner asked for an attestation against the Secure Software Development Framework (SSDF) for the loyalty platform [1] [2]. Before anyone could answer either question, the product security team needed two things: a picture of how the commerce product line develops software, and a picture of how its changes reach checkout production. The first came from an assessment against the OWASP Software Assurance Maturity Model (SAMM) version 2 [3]; the second from the baseline of the checkout delivery system finished in February [4].

This analysis puts both into one set of building blocks. Each block is something the product line has or needs: a team, a process, a kind of information, a shared application or a piece of delivery technology. Each gap gets a resolution and a work package, and the roadmap places the work packages in time. The commerce product line has about 140 engineers in 16 teams, including the five teams that build the checkout, and a product security team of four specialists [1].

The scores per stream and the reasons for the nine target streams are in [SAMM Results and Targets](#sec-samm-result); the evidence behind each score stays with product security [5].

This document follows The TOGAF Standard, 10th Edition: ADM Techniques, Gap Analysis (The Open Group, 2022) and [TOGAF 9.2, chapter 23 Gap Analysis (The Open Group, 2018)](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-assessment"></a>

## How the assessment was run

Two product security specialists and an external facilitator interviewed 38 people over four weeks, from 8 April to 3 May 2024: engineering managers, developers from every team, platform engineers, the product owners of checkout and loyalty, and the incident manager [1]. Every positive answer needed one example of evidence, such as a pipeline configuration, a test report or a ticket, and each stream was scored at the level whose basics were met, not at the level of its most advanced tool [6]. The assessment cost about 80 person-days, the interviewees' time included [1].

The baseline of the checkout delivery system used a different method. It traced every path by which a change can reach production, from an engineer's commit to a running pod, and recorded who controls each step [4]. Its threat model is the companion of this document. Where the two methods disagreed, the baseline won, because it was checked against the systems themselves. For example, secret management was scored from the 14 long-lived cloud credentials the baseline found, and not from the interviews, which described a secrets manager that the pipelines did not use.

The three options for building the plan were adopting the activities most common among BSIMM participants, buying an application security platform, or a SAMM assessment with targets set from the retailer's own risks [1]. The steering group chose the third. This document is its first product.

<a id="sec-baseline"></a>

# Baseline Architecture

The product line averaged 1.1 across SAMM streams. It reached level 2 in secure deployment and security testing, where the platform team had invested, and stayed below level 1 in threat assessment, security requirements and defect management [1]. The scores hide a dependency: security tests existed, but none was derived from a requirement or a threat, so the strongest practice rested on the weakest ones [6].

The delivery baseline showed the same pattern in the checkout's own system [4]:

- 14 long-lived cloud credentials stored as pipeline secrets;
- three self-hosted runners shared across repositories that keep state between jobs;
- workflow files editable by every engineer with write access, which is 46 people [7];
- branch protection on 27 of 40 repositories;
- no software bill of materials (SBOM) or provenance for any artefact, and a dependency policy that existed only as a wiki page;
- a median of 31 days to fix a critical dependency vulnerability in production.

Nothing in the baseline was a failure of one team. Every gap was a default that nobody owned: the pipelines and runners belonged to the platform team, the repositories to the stream-aligned teams, and the rules for both to nobody.

<a id="sec-target"></a>

# Target Architecture

The target is the product line at the end of the 18-month plan, on 31 December 2025. The target describes practices and controls that every team uses because the platform makes them the default, not because each team builds them. There will be no standing credential that reaches production. Every repository will be protected and every production image will carry an SBOM and provenance. Findings will sit in one place with an owner and a due date. Threat assessment will be triggered by the kind of change, and requirements will be set by the risk tier of the service. A fifth product security specialist and a champion in every team will carry the practices [1].

<a id="sec-samm-result"></a>

# SAMM Results and Targets

Targets were set for nine streams: level 2 for most of them, and level 3 for the build process, because the payment service's build needs provenance that cannot be forged [1]. Level 3 was not set anywhere else.

The assessment counted 22 stream-level gaps [8]: 22 of the 30 streams scored below level 2 [1], the level at which SAMM expects a practice to be planned and repeated rather than left to individuals. Nine of the 22 carry the retailer's largest risks and obligations, and only those nine have a target in [Table 1](#tbl-samm). The other 13 have no target [1]. The platform defaults and the training in the plan should lift some of them as well, so the reassessment scores all 30 streams and not only the nine [5].

<a id="tbl-samm"></a>**Table 1.** Baseline and target per SAMM stream

| Practice | Stream | Baseline | Target | Reason for the target | Blocks |
| :--- | :--- | :---: | :---: | :--- | :--- |
| Strategy and metrics | Measure and improve | 0.5 | 2 | The board's question needs measures that are reviewed | B-06, B-20 |
| Policy and compliance | Policy and standards | 0.5 | 2 | SSDF attestation; the wiki policy is not enforced | B-07, B-15 |
| Education and guidance | Organization and culture | 0.5 | 2 | Four specialists cannot reach 16 teams | B-02, B-23 |
| Threat assessment | Threat modeling | 0.5 | 2 | Changes to payment paths are not modelled | B-03, B-19 |
| Security requirements | Software requirements | 0.5 | 2 | Tests have nothing to be derived from | B-04 |
| Secure build | Build process | 1 | 3 | The payment service; no provenance | B-10, B-13, B-14 |
| Secure build | Software dependencies | 1 | 2 | No SBOM; public registries used directly | B-09, B-15 |
| Secure deployment | Secret management | 1.5 | 2 | 14 long-lived credentials to production | B-12, B-13, B-21 |
| Defect management | Defect tracking | 0.5 | 2 | Median 34 days for critical findings; findings spread across tools | B-05, B-08 |

No target was met at the baseline. The nine streams score 6.5 points together and need 19, which is 12.5 points to gain. Security testing was left at level 2. Adding test types before tests can be derived from requirements and threats would only produce more findings that nobody owns [6].

The secure deployment practice scored 2 overall [1]. The deployment process stream scored 2.5: every service deploys through an automated process with approvals, but nothing verifies the integrity of what is deployed, so level 3 was not met. Secret management scored 1.5: secrets are kept out of code and injected by the pipeline, but they are long-lived and never rotated [4]. The practice score is the average of the two streams, and it hid the credentials that the threat model ranks first.

<a id="sec-gap_matrix"></a>

# Gap Matrices

The matrices compare the building blocks that exist today (rows) with those the target needs (columns). A block that appears only as a column is missing; a block that appears only as a row is retired.

<a id="tbl-gap-summary"></a>**Table 2.** Gap summary by architecture domain

| Architecture domain | Included | Eliminated | New | Gaps |
| :--- | ---: | ---: | ---: | ---: |
| Business | 0 | 2 | 6 | 8 |
| Data | 0 | 0 | 4 | 4 |
| Application | 1 | 0 | 1 | 1 |
| Technology | 1 | 3 | 5 | 8 |
| **Total** | **2** | **5** | **16** | **21** |

<a id="tbl-gap-matrix-business"></a>**Table 3.** Gap matrix: Business Architecture

| Baseline ↓ / Target → | Product security team of five and a champion in every team | Threat assessment of triggered changes | Security requirements by risk tier | Remediation targets per severity with an owner per finding | Responsibility matrix for secure delivery | Programme measures reviewed by a steering group | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Product security team at four specialists (replaced by B-02)** |   |   |   |   |   |   | Correctly eliminated |
| **Dependency policy as a wiki page** |   |   |   |   |   |   | Correctly eliminated |
| **New** | Develop | Develop | Develop | Develop | Develop | Develop |   |

<a id="tbl-gap-matrix-data"></a>**Table 4.** Gap matrix: Data Architecture

| Baseline ↓ / Target → | Findings in one place with status and owner | SBOM for every production image | Provenance for every production image | Service inventory with owner and risk tier | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **New** | Develop | Develop | Develop | Develop |   |

<a id="tbl-gap-matrix-application"></a>**Table 5.** Gap matrix: Application Architecture

| Baseline ↓ / Target → | Shared service template with authentication and structured logging | Training platform with role-based paths | Eliminated |
| :--- | :--- | :--- | :--- |
| **Shared service template with authentication and structured logging** | Included |   |   |
| **New** |   | Procure |   |

<a id="tbl-gap-matrix-technology"></a>**Table 6.** Gap matrix: Technology Architecture

| Baseline ↓ / Target → | Federated short-lived credentials for every pipeline identity | Ephemeral runners per job | Curated internal registry for dependencies | Branch and workflow protection on every repository | Security testing in the pipelines | Image registry that accepts federated pushes | Eliminated |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Long-lived cloud credentials in pipelines** |   |   |   |   |   |   | Correctly eliminated |
| **Shared stateful self-hosted runners** |   |   |   |   |   |   | Correctly eliminated |
| **Security testing in the pipelines** |   |   |   |   | Included |   |   |
| **Legacy image registry with static push keys** |   |   |   |   |   |   | Correctly eliminated |
| **New** | Develop | Develop | Procure | Develop |   | Develop |   |

<a id="sec-consolidated"></a>

# Consolidated Gaps, Solutions and Dependencies

Each block below is new, changed or retired, with the solution proposed, the blocks it depends on and the work package of the roadmap that delivers it.

<a id="tbl-gap-consolidated"></a>**Table 7.** Consolidated gaps, solutions and dependencies

| No. | Architecture | Gap | Potential solutions | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Business | Eliminated: Product security team at four specialists (replaced by B-02) (people) | Correctly eliminated. Grows to five; the fifth specialist works on the delivery platform with platform engineering (work package WP-03) | — |
| 2 | Business | New: Product security team of five and a champion in every team (people) | Develop. One specialist hire funded by the plan; one champion per team with ten percent of their time and a monthly guild (work package WP-03) | — |
| 3 | Business | New: Threat assessment of triggered changes (process) | Develop. Trigger questions in the change template; product security reviews the models of tier 1 services (work package WP-05) | Product security team of five and a champion in every team, Service inventory with owner and risk tier |
| 4 | Business | New: Security requirements by risk tier (process) | Develop. One requirement set per tier; the platform meets the common ones once for every service (work package WP-05) | Threat assessment of triggered changes, Service inventory with owner and risk tier |
| 5 | Business | New: Remediation targets per severity with an owner per finding (process) | Develop. Targets from the date a finding is reported; findings tracked to closure (work package WP-04) | Findings in one place with status and owner |
| 6 | Business | New: Responsibility matrix for secure delivery (process) | Develop. Each row owned by one team and linked to the evidence that shows it working (work package WP-02) | — |
| 7 | Business | Eliminated: Dependency policy as a wiki page (process) | Correctly eliminated. Replaced by the policy enforced in the curated registry (work package WP-06) | Curated internal registry for dependencies |
| 8 | Business | New: Programme measures reviewed by a steering group (measurement) | Develop. Four measures and the root causes of closed high and critical findings reviewed quarterly by the existing engineering steering group chaired by the chief technology officer (work package WP-09) | Service inventory with owner and risk tier |
| 9 | Data | New: Findings in one place with status and owner (information) | Develop. Scanner findings collected per service with severity and due date (work package WP-04) | — |
| 10 | Data | New: SBOM for every production image (information) | Develop. Generated in the build and stored with the image in the new image registry (work package WP-07) | Branch and workflow protection on every repository, Image registry that accepts federated pushes |
| 11 | Data | New: Provenance for every production image (information) | Develop. Generated by the build platform and signed with keys no user-defined step can read (SLSA Build Level 3) by a shared build template that also fixes the build tools' security settings; checkout's payment path first then loyalty (work package WP-07) | Federated short-lived credentials for every pipeline identity, Ephemeral runners per job, Branch and workflow protection on every repository |
| 12 | Data | New: Service inventory with owner and risk tier (information) | Develop. Every repository and service recorded with an owning team and a tier from the data and money it handles (work package WP-08) | — |
| 13 | Application | New: Training platform with role-based paths (tools) | Procure. Hands-on paths for developers and champions tracked per team (work package WP-03) | Product security team of five and a champion in every team |
| 14 | Technology | Eliminated: Long-lived cloud credentials in pipelines (tools) | Correctly eliminated. Retired as each pipeline moves to federation (work package WP-01) | Federated short-lived credentials for every pipeline identity |
| 15 | Technology | New: Federated short-lived credentials for every pipeline identity (tools) | Develop. Federation between the pipeline platform and the cloud scoped per repository branch and environment (work package WP-01) | — |
| 16 | Technology | New: Ephemeral runners per job (tools) | Develop. Hosted runners by default; self-hosted ones created per job and destroyed after it (work package WP-01) | — |
| 17 | Technology | New: Curated internal registry for dependencies (tools) | Procure. Proxy for public registries with policy and quarantine of new versions (work package WP-06) | — |
| 18 | Technology | New: Branch and workflow protection on every repository (tools) | Develop. Organization rules and code owners for workflow files (work package WP-02) | — |
| 19 | Technology | Eliminated: Shared stateful self-hosted runners (tools) | Correctly eliminated. Removed once ephemeral runners carry all jobs (work package WP-01) | Ephemeral runners per job |
| 20 | Technology | New: Image registry that accepts federated pushes (tools) | Develop. Image pushes move from the legacy registry and its static keys to a registry that accepts the pipelines' federated credentials (work package WP-06) | Federated short-lived credentials for every pipeline identity |
| 21 | Technology | Eliminated: Legacy image registry with static push keys (tools) | Correctly eliminated. Switched off once every pipeline pushes to the new image registry (work package WP-06) | Image registry that accepts federated pushes |

Two blocks carry over unchanged. The shared service template already provides authentication and structured logging. Security testing in the pipelines already runs; it changes only when requirements give it something to test against.

The dependencies set the order. Federation (B-13) comes before the long-lived credentials (B-12) can be retired, and ephemeral runners (B-14) before the shared runners (B-17) can be removed. Branch and workflow protection (B-16) comes before provenance (B-10), because provenance from a build that anyone can edit proves only that the build ran. Provenance also needs signing keys that no build step can read. At the baseline the few images that were signed, such as those of the order service, were signed with a long-lived key in the pipeline's secrets, so a signature said little about who had built the image. The legacy image registry accepts only static push keys, so it is replaced by a registry that accepts federated pushes (B-21) before SBOMs are stored with images and before the last static keys can go. Findings in one place (B-08) come before remediation targets (B-05), because a target cannot be measured without them. Threat assessment and requirements need the champions (B-02) and the inventory with risk tiers (B-19) to know which services need them.

<a id="sec-ssdf"></a>

## Plan of action for the SSDF attestation

The loyalty platform builds and deploys on the same pipeline platform and registries as the checkout, so the same blocks close its SSDF gaps [2]. The partner receives this table instead of an attestation with exceptions [1]. It covers all 19 practices of SSDF 1.1; PW.3 is missing because version 1.1 merged it into PW.4. Fourteen practices are partly or fully in place. The five that are not concern design review, release integrity and root causes [9] [5].

<a id="tbl-ssdf"></a>**Table 8.** SSDF practices, the blocks that close them and the planned dates

| SSDF practice | Status at the baseline | Blocks | Planned by |
| :--- | :--- | :--- | :--- |
| PO.1 Define security requirements | Partly met: rules for the platform, none by service tier | B-04 | December 2025 |
| PO.2 Roles, responsibilities and training | Partly met: training exists, no owner per control | B-02, B-06, B-23 | December 2024 |
| PO.3 Supporting toolchains | Partly met | B-08, B-15 | June 2025 |
| PO.4 Criteria for software security checks | Partly met: checks run, no agreed threshold | B-05, B-20 | March 2025 |
| PO.5 Secure development environments | Partly met: hosted runners are isolated, shared ones are not | B-13, B-14, B-17 | September 2024 |
| PS.1 Protect all forms of code | Partly met: 27 of 40 checkout repositories; loyalty repositories not counted at the baseline | B-16 | December 2024 |
| PS.2 Release integrity verification | Not met | B-10 | December 2025 |
| PS.3 Archive and protect each release, with provenance data (PS.3.2) | Not met | B-09, B-10 | December 2025 |
| PW.1 Design to meet requirements and mitigate risks | Not met | B-03 | December 2025 |
| PW.2 Review the design against requirements and risks | Not met | B-03, B-04 | December 2025 |
| PW.4 Reuse well-secured software | Partly met: shared template reused, packages taken from public registries | B-07, B-15 | June 2025 |
| PW.5 Follow secure coding practices | Partly met: a standard exists, training is uneven | B-23 | December 2024 |
| PW.6 Configure compilers and build tools for security | Partly met: settings differ by repository | B-10 (build template settings) | December 2025 |
| PW.7 Review code | Partly met: review is required where branches are protected | B-16 | December 2024 |
| PW.8 Test executable code | Met | B-18 | — |
| PW.9 Ship secure settings by default | Met: the shared service template | B-11 | — |
| RV.1 Identify and confirm vulnerabilities | Partly met | B-08 | March 2025 |
| RV.2 Assess, prioritize and remediate | Partly met: findings are fixed, without targets | B-05 | March 2025 |
| RV.3 Analyze root causes | Not met | B-08, B-20 | December 2025 |

RV.3 comes last for a reason: nobody can see that a flaw recurs until the findings are in one place (B-08). From then on, WP-09 adds a root-cause review of closed high and critical findings to each quarterly steering group meeting. The first reviews are due in the second half of 2025 [5].

The head of product security keeps the evidence for each practice from the day its block goes live. The chief technology officer will sign the attestation only when no row is open, because the partner asked for a statement without exceptions. A practice that a later review finds partial is open again: before signature, product security re-checks every row against the systems, and the date moves if one fails.

<a id="sec-impact"></a>

# Stakeholder Concerns and Impact

The checkout engineering managers asked that no control slow the 120 weekly deployments. Each technical gap is therefore closed by a platform default with a short migration per repository, not by a review step: the federation, the runners, the registry and the provenance live in the shared pipeline [4].

The head of platform engineering asked who owns the work. The platform team owns the blocks of WP-01, WP-02, WP-06 and WP-07. The fifth product security specialist works with platform engineering on them, instead of reviewing teams' code.

Team leads were cautious about champions without protected time. Managers agree each champion's ten percent before the champion is named [10], and the champions' time is part of the budget [1].

The loyalty platform owner needs dates for the partner. PS.2 and PS.3 close last, in the third phase: provenance starts with the checkout's payment path and reaches loyalty images by December 2025.

<a id="sec-next_steps"></a>

# Transition and Next Steps

The 18-month plan costs about 1.1 million euros of the 1.2 million budget, people time included. The money pays for the fifth specialist, the champions' protected time, platform engineering for the security defaults and a training platform [1]. The checkout's delivery controls, about 0.6 million euros in the threat model, are funded inside this plan, not on top of it [1].

The roadmap groups the nine work packages into six initiatives over three phases of six months [8]:

1. inventory and risk tiers (WP-08);
2. platform security defaults (WP-01, WP-02, WP-06, WP-07);
3. security requirements and threat modelling (WP-05);
4. defect management and remediation targets (WP-04);
5. champions and training (WP-03);
6. measurement (WP-09).

Federation and ephemeral runners rank first in the threat model; protection is delivered first because a federated role trusts a protected branch. Threat assessment starts in the second phase, once the champions named in the first phase can run it.

The existing engineering steering group, chaired by the chief technology officer, will review four measures each quarter [8]:

- the assessed SAMM score of each target stream;
- the share of services on the paved road;
- the median time to fix critical findings;
- the share of high-risk changes with a threat model.

The product line will be reassessed when the 18 months end.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 2.6: From SAMM assessment to an 18-month plan*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch02-secure-development-programmes-and-maturity.qmd
2. National Institute of Standards and Technology (2022). *NIST SP 800-218, Secure Software Development Framework (SSDF) Version 1.1*. https://csrc.nist.gov/pubs/sp/800/218/final
3. OWASP Foundation (2026). *OWASP Software Assurance Maturity Model (SAMM) v2*. https://owaspsamm.org/model/
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 1.6: Baseline of the checkout delivery system*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
5. DocForge secure software delivery examples (2026). *Delivery baseline case: illustrative assumptions (cases/delivery-baseline/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/delivery-baseline/assumptions.yaml
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 2.2: OWASP SAMM*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch02-secure-development-programmes-and-maturity.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 1.2: The delivery system as an attack surface*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 2.4: Building the programme roadmap*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch02-secure-development-programmes-and-maturity.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 2.1: The Secure Software Development Framework*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch02-secure-development-programmes-and-maturity.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 2.5: Security champions and enablement*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch02-secure-development-programmes-and-maturity.qmd
