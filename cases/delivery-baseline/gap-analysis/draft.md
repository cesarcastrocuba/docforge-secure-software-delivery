---
title: "Gap Analysis: Secure Development of the Commerce Product Line"
doc_type: "gap-analysis"
subtitle: "SAMM practices and the checkout delivery baseline against risk-based targets"
scope: "Development practices of the commerce product line (16 teams) and the checkout delivery system: people and process, information about what is built and found, shared applications and delivery technology"
baseline_date: "2024-05-03"
target_date: "2025-12-31"
version: "1.0.0"
status: "Approved"
owner: "Head of product security"
language: "en"
date: "2024-05-24"
data:
  blocks: "data/blocks.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Head of product security"
  reviewers:
    - "Head of platform engineering"
    - "Checkout engineering managers"
    - "External SAMM facilitator"
  approvers:
    - "Chief information security officer"
    - "Chief technology officer"
  history:
    - version: "1.0.0"
      date: "2024-05-24"
      author: "Head of product security"
      changes: "Gaps from the SAMM assessment and the checkout delivery baseline, grouped into nine work packages for the roadmap"
---

# Purpose and Scope {#sec-purpose_scope}

The board asked how the retailer's secure development compared with its peers, and a business partner asked for an attestation against the Secure Software Development Framework (SSDF) for the loyalty platform [@base-handbook-2-6] [@base-ssdf]. Before anyone could answer either question, the product security team needed two things: a picture of how the commerce product line develops software, and a picture of how its changes reach checkout production. The first came from an assessment against the OWASP Software Assurance Maturity Model (SAMM) version 2 [@base-samm]; the second from the baseline of the checkout delivery system finished in February [@base-handbook-1-6].

This analysis puts both into one set of building blocks. Each block is something the product line has or needs: a team, a process, a kind of information, a shared application or a piece of delivery technology. Each gap gets a resolution and a work package, and the roadmap places the work packages in time. The commerce product line has about 140 engineers in 16 teams, including the five teams that build the checkout, and a product security team of four specialists [@base-handbook-2-6].

The SAMM scores per stream, the choice of the nine target streams and the dates are illustrative [@base-assumptions].

<!-- standards -->

## How the assessment was run {#sec-assessment}

Two product security specialists and an external facilitator interviewed 38 people over four weeks, from 8 April to 3 May 2024: engineering managers, developers from every team, platform engineers, the product owners of checkout and loyalty, and the incident manager [@base-handbook-2-6]. Every positive answer needed one example of evidence, such as a pipeline configuration, a test report or a ticket, and each stream was scored at the level whose basics were met, not at the level of its most advanced tool. The assessment cost about 80 person-days, the interviewees' time included [@base-handbook-2-6].

The baseline of the checkout delivery system used a different method. It traced every path by which a change can reach production, from an engineer's commit to a running pod, and recorded who controls each step [@base-handbook-1-6]. Its threat model is the companion of this document. Where the two methods disagreed, the baseline won, because it was checked against the systems themselves. For example, secret management was scored from the 14 long-lived cloud credentials the baseline found, and not from the interviews, which described a secrets manager that the pipelines did not use.

The three options for building the plan were adopting the activities most common among BSIMM participants, buying an application security platform, or a SAMM assessment with targets set from the retailer's own risks [@base-handbook-2-6]. The steering group chose the third. This document is its first product.

# Baseline Architecture {#sec-baseline}

The product line averaged 1.1 across SAMM streams. It reached level 2 in secure deployment and security testing, where the platform team had invested, and stayed below level 1 in threat assessment, security requirements and defect management [@base-handbook-2-6]. The scores hide a dependency: security tests existed, but none was derived from a requirement or a threat, so the strongest practice rested on the weakest ones.

The delivery baseline showed the same pattern in the checkout's own system [@base-handbook-1-6]:

- 14 long-lived cloud credentials stored as pipeline secrets;
- three self-hosted runners shared across repositories that keep state between jobs;
- workflow files editable by every engineer with write access, which is 46 people [@base-handbook-1-2];
- branch protection on 27 of 40 repositories;
- no software bill of materials (SBOM) or provenance for any artefact, and a dependency policy that existed only as a wiki page;
- a median of 31 days to fix a critical dependency vulnerability in production.

Nothing in the baseline was a failure of one team. Every gap was a default that nobody owned: the pipelines and runners belonged to the platform team, the repositories to the stream-aligned teams, and the rules for both to nobody.

# Target Architecture {#sec-target}

The target is the product line at the end of the 18-month plan, on 31 December 2025. The target describes practices and controls that every team uses because the platform makes them the default, not because each team builds them. There will be no standing credential that reaches production. Every repository will be protected and every production image will carry an SBOM and provenance. Findings will sit in one place with an owner and a due date. Threat assessment will be triggered by the kind of change, and requirements will be set by the risk tier of the service. A fifth product security specialist and a champion in every team will carry the practices [@base-handbook-2-6].

# SAMM Results and Targets {#sec-samm-result}

Targets were set for nine streams: level 2 for most of them, and level 3 for the build process because the payment service runs on it [@base-handbook-2-6]. Level 3 was not set anywhere else. The assessment recorded 22 stream-level gaps across these streams and the other practices [@base-handbook-2-6]; the table shows only the target streams.

| Practice | Stream | Baseline | Target | Reason for the target | Blocks |
| :--- | :--- | :---: | :---: | :--- | :--- |
| Strategy and metrics | Measure and improve | 0.5 | 2 | The board's question needs measures that are reviewed | B-21 |
| Policy and compliance | Policy and standards | 0.5 | 2 | SSDF attestation; the wiki policy is not enforced | B-07, B-08 |
| Education and guidance | Organization and culture | 0.5 | 2 | Four specialists cannot reach 16 teams | B-02, B-22 |
| Threat assessment | Threat modeling | 0.5 | 2 | Changes to payment paths are not modelled | B-04, B-20 |
| Security requirements | Software requirements | 0.5 | 2 | Tests have nothing to be derived from | B-05 |
| Secure build | Build process | 1 | 3 | The payment service; no provenance | B-11, B-14, B-15 |
| Secure build | Software dependencies | 1 | 2 | No SBOM; public registries used directly | B-10, B-16 |
| Secure deployment | Secret management | 1 | 2 | 14 long-lived credentials to production | B-13, B-14 |
| Defect management | Defect tracking | 0.5 | 2 | Median 31 days; findings spread across tools | B-06, B-09 |

: Baseline and target per SAMM stream (scores per stream are illustrative) {#tbl-samm}

No target was met at the baseline. Security testing was left at level 2. Adding test types before tests can be derived from requirements and threats would only produce more findings that nobody owns [@base-handbook-2-6].

The secure deployment practice scored 2 overall. Deployment automation scored high: 120 deployments a week through one pipeline [@base-handbook-1-6]. Secret management scored 1. The practice score is an average of the two streams, and it hid the credentials that the threat model ranks first.

# Gap Matrices {#sec-gap_matrix}

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

Two blocks carry over unchanged. The shared service template already provides authentication and structured logging. Security testing in the pipelines already runs; it changes only when requirements give it something to test against.

The dependencies set the order. Federation (B-14) comes before the long-lived credentials (B-13) and the shared runners (B-18) can be removed. Branch and workflow protection (B-17) comes before provenance (B-11), because provenance signed by a build that anyone can edit proves only that the build ran. Findings in one place (B-09) come before remediation targets (B-06), because a target cannot be measured without them. Threat assessment and requirements need the inventory with risk tiers (B-20) to know which services need them.

The SSDF view comes from the same blocks [@base-ssdf]. B-17 answers PS.1 (protect all forms of code). B-10 and B-11 answer PS.2 and PS.3 (release integrity and provenance data for each release). B-14, B-15 and B-18 answer PO.5 (secure development environments). B-16 answers PW.4 (reuse well-secured software). B-06 and B-09 answer RV.1 and RV.2. The partner receives a dated plan of action for each SSDF task that is not yet met, instead of an attestation with exceptions [@base-handbook-2-6].

# Stakeholder Concerns and Impact {#sec-impact}

The checkout engineering managers asked that no control slow the 120 weekly deployments. Each technical gap is therefore closed by a platform default with a short migration per repository, not by a review step: the federation, the runners, the registry and the provenance live in the shared pipeline [@base-handbook-1-6].

The head of platform engineering asked who owns the work. The platform team owns the blocks of WP-01, WP-02, WP-06 and WP-07. The fifth product security specialist works with platform engineering on them, instead of reviewing teams' code.

Team leads were cautious about champions without protected time. Managers agree each champion's ten percent before the champion is named, and the champions' time is part of the budget [@base-handbook-2-6].

The loyalty platform owner needs dates for the partner. The SSDF tasks of PS.2 and PS.3 close last, in the third phase, so the plan of action shows that date.

# Transition and Next Steps {#sec-next_steps}

The 18-month plan costs about 1.1 million euros of the 1.2 million budget, people time included. The money pays for the fifth specialist, the champions' protected time, platform engineering for the security defaults and a training platform [@base-handbook-2-6]. The checkout's remediation of its delivery threats is funded from the same plan and not on top of it.

The roadmap groups the nine work packages into six initiatives over three phases of six months [@base-handbook-2-6]:

1. inventory and risk tiers (WP-08);
2. platform security defaults (WP-01, WP-02, WP-06, WP-07);
3. security requirements and threat modelling (WP-05);
4. defect management and remediation targets (WP-04);
5. champions and training (WP-03);
6. measurement (WP-09).

Federation and protection start first because the threat model ranks them first. Threat assessment starts in the second phase, once the champions exist to run it.

The steering group will review four measures each quarter [@base-handbook-2-6]:

- the assessed SAMM score of each target stream;
- the share of services on the paved road;
- the median time to fix critical findings;
- the share of high-risk changes with a threat model.

The product line will be reassessed when the 18 months end.
