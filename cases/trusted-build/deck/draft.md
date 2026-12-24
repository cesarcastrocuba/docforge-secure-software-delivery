---
title: "Trusted builds: tier 1 at SLSA build level 3, and one policy gap"
subtitle: "What the build template cost, what it bought, and what a copied policy taught us"
author: "Head of platform engineering"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-01-23"
topic: "SLSA build level 3 for tier 1 services"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Engineering managers of the checkout product line
# Trusted builds: tier 1 at SLSA build level 3, and one policy gap
What the build template cost, what it bought, and what a copied policy taught us

Note:
The order, payments and checkout services now build through one template and run only images it signed. Build level 3 covers the build only: source review and the dependencies themselves come from branch protection and the curated registry (handbook, Section 13.6).

---

<!-- layout: section -->
# Why the build
Anything that ran in the build could sign as the order service

---

<!-- layout: cards -->
Kicker: The order service before the template
# Every build step could reach the signing key

## Signing
- A long-lived key
- Handed to every build

## Isolation
- Own pipeline per repository
- One cache for all builds

## Pace
- About 25 deploys a week
- No slower builds before the sale

Source: [@tb-handbook, Section 13.6]

Note:
In 2024 the service also shared a self-hosted runner that kept state between jobs. The platform hardening replaced it and moved the key to a secrets manager, but the build job still received the key. At level 2 a malicious dependency running in the build can change the output or the provenance. Level 3 puts provenance out of its reach.

---

<!-- layout: comparison -->
Kicker: Three ways to reach level 3
# A shared template was the only option one team could build and reuse

| Option | Reaches level 3 | Reusable by payments and checkout |
| :--- | :--- | :--- |
| Harden the existing pipeline | No: steps still write provenance | Partly |
| Dedicated build service | Yes | Yes, at a large platform cost |
| Trusted reusable build template {.highlight} | Yes | Yes |

Source: [@tb-handbook, Section 13.6]

Note:
The price of the template is flexibility: a build step it does not offer needs a template change reviewed by the platform team.

---

<!-- layout: section -->
# What we built
One template, no keys, and admission that asks who built the image

---

<!-- layout: cards -->
<!-- condensed: keep -->
Kicker: The build path
# The build cannot vouch for itself any more

## Template
- Called by commit hash
- Steps repositories cannot change

## Signing
- Separate provenance job
- Keyless, workload identity

## Admission
- Template identity required
- Repository and main branch

Source: [@tb-handbook, Section 13.6]

Note:
Dependencies come from the internal registry by lock file and the build phase has no network access. SBOM and scan attestations are added by their own jobs.

---

<!-- layout: content -->
Kicker: Adoption
# All three tier 1 services enforced provenance before the sale freeze

```diagram
type: units
id: fig-deck-adoption
title: "Tier 1 namespaces enforcing build level 3 provenance"
unit: "one service"
note: "month of production enforcement"
steps: ["Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]
series: [{label: "Admission enforced", counts: [0, 0, 0, 1, 2, 3, 3]}, {label: "Not yet", counts: [3, 3, 3, 2, 1, 0, 0]}]
```

Source: [@tb-handbook, Section 13.6]

Note:
The order service reached level 3 within four months of the decision; payments and checkout followed within two months each. Checkout was last, on 12 November, days before the freeze.

---

<!-- layout: content -->
Kicker: Results
# The template and first move took 45 person-days; builds ended faster

- Template: about 40 person-days; order service move: about 5
- Build time: about 9 minutes, briefly 10, then 8 after the cache redesign
- After enforcement: no legitimate deployment refused
- Two images built on laptops refused at admission
- Long-lived signing key revoked

Source: [@tb-handbook, Section 13.6]

Note:
The cache redesign made caches content-addressed and integrity-checked, with pull request caches kept apart from main branch caches. The payments and checkout moves came on top of the 45 days.

---

<!-- layout: section -->
# What we missed
A policy is only as strict as its identity match

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Two months after enforcement
# A copied policy trusted the template and forgot the repository

- The order policy was copied for a new returns namespace
- The copy matched organization and template, not repository
- An order image from another repository's branch was admitted
- Staging only; a policy review found it

Source: [@tb-handbook, Section 13.6]

Note:
Any repository that uses the template gets the template's identity. Without the repository and branch, the policy admits all of them.

---

<!-- layout: cards -->
Kicker: What changed
# Policies are now generated and tested with images they must refuse

## Generator
- Repository and branch mandatory
- No hand-written policies

## Tests
- Images from other repositories
- Images built on laptops

## Review
- Every namespace's policy
- Against the generator

Source: [@tb-handbook, Section 13.6]

Note:
The same rule applies to every signature check we write: name who may sign, from where, not only that a signature is valid.

---

<!-- layout: cards -->
Kicker: Still open
# The open gaps sit around the build, not in it

## Evidence
- Refusal reports reviewed monthly
- Attestation retention rule

## Endpoints
- Laptops can push images
- Push only from the template

## Defaults
- Hardening flags per service
- Secure defaults in the template

Source: [@tb-assumptions]

Note:
The control matrix lists the owners and due dates: refusal reports and the template release with secure defaults by the end of January, the rest by the end of March. The fifth gap is the check that no tier 1 repository is excluded from the branch rulesets.

---

<!-- layout: closing -->
# Check who built it, not only that it is signed
Next: storefront, customer accounts and loyalty, still at level 2 in audit mode
