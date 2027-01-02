# Trusted builds: tier 1 at SLSA build level 3, and one policy gap

*What the build template cost, what it bought, and what a copied policy taught us*

Head of platform engineering · 2026-01-23
# Trusted builds: tier 1 at SLSA build level 3, and one policy gap

<sub>ENGINEERING MANAGERS OF THE CHECKOUT PRODUCT LINE</sub>

What the build template cost, what it bought, and what a copied policy taught us

<details>
<summary>Speaker notes</summary>

The order, payments and checkout services now build through one template and run only images it signed. Build level 3 covers the build only: source review and the dependencies themselves come from branch protection and the curated registry.

</details>

## Why the build

Anything that ran in the build could sign as the order service

<sub>THE ORDER SERVICE BEFORE THE TEMPLATE</sub>

## Every build step could reach the signing key

### Signing

- A long-lived key
- Handed to every build

### Isolation

- Own pipeline per repository
- One cache for all builds

### Pace

- About 25 deploys a week
- No slower builds before the sale

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 13.6

<details>
<summary>Speaker notes</summary>

In 2024 the service also shared a self-hosted runner that kept state between jobs. The platform hardening replaced it and moved the key to a secrets manager, but the build job still received the key. At level 2 a malicious dependency running in the build can change the output or the provenance. Level 3 puts provenance out of its reach.

</details>

<sub>THREE WAYS TO REACH LEVEL 3</sub>

## A shared template was the only option one team could build and reuse

| Option | Reaches level 3 | Reusable by payments and checkout |
|:--- |:--- |:--- |
| Harden the existing pipeline | No: steps still write provenance | Partly |
| Dedicated build service | Yes | Yes, at a large platform cost |
| Trusted reusable build template | Yes | Yes |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 13.6

<details>
<summary>Speaker notes</summary>

The price of the template is flexibility: a build step it does not offer needs a template change reviewed by the platform team.

</details>

## What we built

One template, no keys, and admission that asks who built the image

<sub>THE BUILD PATH</sub>

## The build cannot vouch for itself any more

### Template

- Called by commit hash
- Steps repositories cannot change

### Signing

- Separate provenance job
- Keyless, workload identity

### Admission

- Template identity required
- Repository and main branch

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 13.6

<details>
<summary>Speaker notes</summary>

Dependencies come from the internal registry by lock file and the build phase has no network access. SBOM and scan attestations are added by their own jobs.

</details>

<sub>ADOPTION</sub>

## All three tier 1 services enforced provenance before the sale freeze

<a id="fig-deck-adoption"></a>

![Elements: units-rule (units), unit-2-1-1 (units), unit-2-1-2 (units), unit-2-1-3 (units), unit-2-2-1 (units), unit-2-2-2 (units), unit-2-2-3 (units), unit-2-3-1 (units), unit-2-3-2 (units), unit-2-3-3 (units), unit-1-4-1 (units), unit-2-4-1 (units), unit-2-4-2 (units), unit-1-5-1 (units), unit-1-5-2 (units), unit-2-5-1 (units), unit-1-6-1 (units), unit-1-6-2 (units), unit-1-6-3 (units), unit-1-7-1 (units), unit-1-7-2 (units), unit-1-7-3 (units).](draft_files/diagram-1.svg)

Figure 1. Units diagram: Tier 1 namespaces enforcing build level 3 provenance

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 13.6

<details>
<summary>Speaker notes</summary>

The order service reached level 3 within four months of the decision; payments and checkout followed within two months each. Checkout was last, on 12 November, days before the freeze.

</details>

<sub>RESULTS</sub>

## The template and first move took 45 person-days; builds ended faster

- Template: about 40 person-days; order service move: about 5
- Build time: about 9 minutes, briefly 10, then 8 after the cache redesign
- After enforcement: no legitimate deployment refused
- Two images built on laptops refused at admission
- Long-lived signing key revoked

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 13.6

<details>
<summary>Speaker notes</summary>

The cache redesign made caches content-addressed and integrity-checked, with pull request caches kept apart from main branch caches. The payments and checkout moves came on top of the 45 days.

</details>

## What we missed

A policy is only as strict as its identity match

<sub>TWO MONTHS AFTER ENFORCEMENT</sub>

## A copied policy trusted the template and forgot the repository

- The order policy was copied for a new returns namespace
- The copy matched organization and template, not repository
- An order image from another repository's branch was admitted
- Staging only; a policy review found it

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 13.6

<details>
<summary>Speaker notes</summary>

Any repository that uses the template gets the template's identity. Without the repository and branch, the policy admits all of them.

</details>

<sub>WHAT CHANGED</sub>

## Policies are now generated and tested with images they must refuse

### Generator

- Repository and branch mandatory
- No hand-written policies

### Tests

- Images from other repositories
- Images built on laptops

### Review

- Every namespace's policy
- Against the generator

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 13.6

<details>
<summary>Speaker notes</summary>

The same rule applies to every signature check we write: name who may sign, from where, not only that a signature is valid.

</details>

<sub>STILL OPEN</sub>

## The open gaps sit around the build, not in it

### Evidence

- Refusal reports reviewed monthly
- Attestation retention rule

### Endpoints

- Laptops can push images
- Push only from the template

### Defaults

- Hardening flags per service
- Secure defaults in the template

Source: DocForge secure software delivery examples (2026). *Trusted build case: illustrative assumptions (cases/trusted-build/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/trusted-build/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The control matrix lists the owners and due dates: refusal reports and the template release with secure defaults by the end of January, the rest by the end of March. The fifth gap is the check that no tier 1 repository is excluded from the branch rulesets.

</details>

## Check who built it, not only that it is signed

Next: storefront, customer accounts and loyalty, still in audit mode
