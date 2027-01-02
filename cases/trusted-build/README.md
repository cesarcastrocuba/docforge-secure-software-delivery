# Trusted builds for tier 1 services

This is the brief the platform team works from. Facts marked *(handbook 13.6)* or similar
come from the section of the *Secure Software Delivery Handbook* named in brackets;
figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs its checkout product line on a shared platform. The delivery baseline
found no SBOM or provenance for any artefact *(handbook 1.6)*, and the supply chain
assessment that followed found six pipeline actions used across most repositories running
with long-lived cloud credentials *(handbook 11.6)*. A curated proxy registry now serves packages to pipelines and developer
machines *(handbook 12.6)*. The assessment, in spring 2024, set a target of SLSA build level 3
for the order service within a year *(handbook 13.6)*, and level 3 is the target for tier 1
artefacts generally *(handbook 13.2)*. The delivery roadmap later moved the date to the end of
2025, because the runner, ruleset and registry work had to come first *(assumed)*.

## 2. Business context and drivers

- **A tier 1 service that vouches for itself.** The order service deploys about 25 times a
  week from a repository-specific pipeline. When the target was set, that pipeline ran on a
  shared self-hosted runner and signed with a long-lived key stored as a pipeline secret
  *(handbook 13.6)*. The platform hardening of 2024 replaced the shared runners with ephemeral
  ones *(handbook 15.6)* and moved the key to an external secrets manager, but the build still
  receives the key, so every step can read it, and nothing records provenance *(assumed)*.
- **The sale.** The order team cannot accept slower builds while it prepares for the sale
  *(handbook 13.6)*.
- **Reuse.** The platform team wants one solution that payments and checkout can adopt
  next *(handbook 13.6)*.

## 3. What a tampered build would reach

| Path | Why it matters |
| --- | --- |
| A build step or dependency that runs during the build | At level 2 it could change the output or the provenance *(handbook 13.2)* |
| The long-lived signing key | Anyone who reads it can sign any image as the order service *(handbook 13.4)* |
| A cache that pull requests and release builds share | One build can influence the next *(handbook 13.1)* |
| An admission policy that accepts any signature | It admits images signed by any repository on the provider *(handbook 13.5)* |

## 4. The problem

*How can the order service reach build level 3 before the end of 2025, without slowing its
builds before the sale, in a way that payments and checkout can reuse?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Build integrity | SLSA build level of the order service | Build level 3 *(handbook 13.6)* |
| No signing secret in pipelines | Long-lived signing keys for tier 1 images | None |
| Builds stay fast | Build time of the order service | No worse than about 10 minutes *(assumed)* |
| Only trusted images run | Tier 1 namespaces enforcing provenance at admission | All three before the sale freeze of mid-November 2025 *(assumed)* |

## 6. Scope

In scope: the build of tier 1 container images, their provenance, signatures and SBOMs, and
verification at admission in the order, payments and checkout namespaces. Out of scope:
source protection, which branch and workflow protection already covers, and runtime
detection.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Head of platform engineering | Owns the template and the admission policies |
| Order service team | Keeps deploying about 25 times a week |
| Payments and checkout teams | Adopt the template next |
| Product security | Sets the level targets and reviews the policies |
| Security design authority | Approves the decision and the reference architecture |

## 8. Requirements

1. A decision on how the order service reaches level 3.
2. A reference architecture that payments and checkout can build within.
3. A statement of which secure development tasks the new build path meets, and the gaps.
4. A short report to engineering managers on cost, results and what went wrong.

## 9. Constraints

- No slower builds before the sale.
- Application repositories keep their own tests and parameters.

## 10. What is asked of the team

1. An **architecture decision record** for the build approach.
2. A **reference architecture** of the trusted build path.
3. A **control matrix** against the SSDF tasks for the build path.
4. A **presentation** of the outcome.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| ADR 0001 | Requirement 1 |
| Reference architecture | Requirement 2 |
| Control matrix | Requirement 3 |
| Presentation | Requirement 4 |

## Trade-offs accepted

The team chose a trusted reusable build template over hardening the existing pipeline,
where build steps would still generate the provenance, and over
a dedicated build service, which costs a large platform investment and differs from every
other pipeline. Teams lose some pipeline flexibility, and the template must be maintained
*(handbook 13.6)*. Provenance written by the build's own steps counts only as build level 1:
SLSA asks for a hosted platform that generates and signs it from level 2.

## Epilogue: what happened

This section is written after the fact; the brief above is what the team started from.
Building and testing the template took about 40 person-days, and migrating the order
service about five. Build time rose from about 9 to about 10 minutes, then fell to 8 after
caching was redesigned. The order service reached level 3 within four months, in September
2025; payments and checkout followed within two months each, in October and on 12 November,
just before the sale freeze *(dates assumed)*. After enforcement, admission rejected no
legitimate deployment and two images built locally. Two months after enforcement, a copied
admission policy that matched the template identity but not the repository admitted an
order service image built from another repository into the returns namespace in staging;
the platform team made the repository and branch mandatory in a policy generator
*(handbook 13.6)*. The three build path gaps due in March 2026 were closed on 31 March, which
also cleared the way for the loyalty platform's SSDF attestation in April *(assumed)*.

## Provenance

The figures come from Sections 1.6, 11.6, 12.6, 13.1, 13.2, 13.4, 13.5, 13.6 and 14.6 of the
*Secure Software Delivery Handbook* v1.14.0; the rest is listed in `assumptions.yaml`.

## Documents

- [Build tier 1 images with a trusted reusable build template that signs keylessly](adr/0001-trusted-build-template/draft.md)
- [Control Matrix: The Trusted Build Path Against the SSDF](control-matrix/draft.md)
- [Trusted builds: tier 1 at SLSA build level 3, and one policy gap](deck/draft.md)
- [Reference Architecture: Trusted Builds for Tier 1 Services](reference-arch/draft.md)

Source: [Secure Software Delivery Handbook (release v1.14.0)](https://cesarcastrocuba.github.io/handbook-secure-software-delivery/manuscript/chapters/ch13-build-integrity-and-provenance.html), section 13.6.
