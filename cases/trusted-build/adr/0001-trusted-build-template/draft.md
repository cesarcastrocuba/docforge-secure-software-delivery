# Build tier 1 images with a trusted reusable build template that signs keylessly

2025-05-16
<a id="sec-context"></a>

# Context and Problem Statement

The order service is tier 1 and deploys about 25 times a week. A repository-specific pipeline builds it on a shared self-hosted runner and signs its image with a long-lived key stored as a pipeline secret [1]. The supply chain assessment of checkout set a target of SLSA build level 3 for the order service within a year [1], and level 3 is the target for tier 1 artefacts generally [2]. Level 3 asks for builds isolated from one another, with no shared writable caches, and for provenance signed with material that user-defined build steps cannot reach [2] [3]. The build levels are the same in later versions of SLSA, which add a source track [2].

Today any step of the order service's build can read the signing key, and anything that runs during the build, including a malicious dependency, can change the image or what is said about it. The shared runner keeps state between jobs, so one build can influence the next [4]. Packages already come from the curated proxy registry [5], so the remaining gap is the build itself.

How should tier 1 images be built so that their provenance can be trusted, without slower builds before the sale, and in a way payments and checkout can adopt next?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight:

- Provenance is generated and signed by a component that application build steps cannot influence: the level 3 test [2].
- No long-lived signing secret in any pipeline.
- Build time of the order service stays near today's 9 minutes; the team cannot accept slower builds before the sale [1]. A rise of a minute during the move is tolerated if caching brings it back before the sale preparation [6].
- One solution that other tier 1 services reuse, not one per repository [1].
- Admission can check who built an image, from which repository and branch, not only that some signature is valid [7].
- What the platform team of eight engineers, who also run the rest of the delivery platform, can build and maintain [6].

<a id="sec-considered_options"></a>

# Considered Options

- Harden the existing pipeline
- A dedicated build service for tier 1 services
- A trusted reusable build template on hosted runners

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "A trusted reusable build template on hosted runners", because it is the only option that reaches level 3 at a cost one platform team can carry and that the next two services can adopt without a new platform [1].

The platform team owns one build template in its own repository. Application repositories call it by commit hash, pass parameters such as the image name and the test command, and cannot change its steps. The template runs on ephemeral hosted runners. It fetches dependencies from the internal registry against the lock file, then runs the build phase without network access. A separate job, which application steps cannot influence, generates SLSA provenance and signs the image and the provenance keylessly, with a short-lived certificate issued to the template's workload identity. SBOM and scan attestations are added by their own jobs [1]. Only the provenance job may request the identity token: the build, SBOM and scan jobs run without that permission and hand their results to it as job outputs, and it signs each attestation with its own predicate type [6]. Caches are content-addressed and integrity-checked, and pull request builds never write to the caches that main branch builds read [1]. The long-lived signing key is revoked once the order service builds through the template.

Admission in the order namespace requires provenance signed by the template's identity and naming the order service repository and its main branch [1]. Enforcement starts in audit mode, moves to staging and then production [7].

<a id="sec-consequences"></a>

## Consequences

- Good, because no application step can reach the signing identity or alter the provenance, which is what level 3 asks [2].
- Good, because there is no key to steal, rotate or leak: each signature comes from a certificate that lives for minutes [8].
- Good, because payments and checkout adopt the same template and the same policy shape.
- Good, because admission can refuse an image by who built it and from where, not only whether it is signed.
- Bad, because teams lose pipeline flexibility. A build step the template does not offer needs a change to the template, reviewed by the platform team.
- Bad, because the template becomes a high-reach component. A flaw in it reaches every tier 1 service, so its own changes need two reviewers and a release process [6].
- Bad, because a policy that matches the template identity alone would admit any repository's image that uses the template [7]. Every policy must name the repository and the branch.

<a id="sec-confirmation"></a>

## Confirmation

The decision is implemented when:

1. The order service's image carries provenance and SBOM attestations signed by the template identity, and the long-lived key is revoked.
2. A test build with a malicious step that tries to request the identity token, read it from another job or rewrite the provenance fails, and the attempt is visible in the build log; the SBOM and scan jobs are shown to have no token permission [6].
3. The admission policy rejects, in staging, an image signed by the template identity but built from another repository, and an image built on a laptop [7].
4. Build time over two weeks of normal work is no worse than about 10 minutes [6].

The platform team reports these four checks to the security design authority before production enforcement.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Harden the existing pipeline

Move the key into a key service, make the runner ephemeral and add a provenance step.

- Good, because the order team keeps its own pipeline and nothing new is built.
- Good, because the runner and key changes help every pipeline on the shared runner.
- Bad, because provenance is still generated by steps the build controls: level 2 at best [1].
- Bad, because a key in a key service is still a key that the pipeline can ask to sign anything.

## A dedicated build service for tier 1 services

A separate build platform that builds, signs and records provenance for tier 1 images.

- Good, because isolation and provenance are the service's whole purpose.
- Bad, because it is a large platform investment for three services [1].
- Bad, because tier 1 builds would work differently from every other pipeline, so engineers and fixes would not transfer.

## A trusted reusable build template on hosted runners

- Good, because hosted platforms already offer the pieces: isolated jobs, workload identity and keyless signing [2].
- Good, because adoption is a change of a few lines in each repository.
- Bad, because the template must be maintained, and teams lose some pipeline flexibility [1].

<a id="sec-more_information"></a>

# More Information

The reference architecture describes the build path and the admission policies this decision introduces; the control matrix records which SSDF tasks the build path meets.

**Amendment, 2025-12-12.** Two months after enforcement, the order namespace's admission policy was copied for a new returns namespace. The copy matched the identity on the organization and the template only, not the repository. A developer built an order service image from a personal branch of another repository that used the template, and the returns namespace in staging admitted it. A policy review found the gap [1]. The decision stands. Policies are now produced by a generator in which the repository and branch are mandatory, tests try to admit images from other repositories, and every namespace's policy was reviewed against the generator [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.6: Reaching SLSA build level 3 for the order service*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.0.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.2: SLSA build levels*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.0.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
3. Open Source Security Foundation (2023). *SLSA specification v1.0: build track*. https://slsa.dev/spec/v1.0/levels
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.1: Hermetic and reproducible builds*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.0.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 12.6: A curated registry for the storefront*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.0.0/manuscript/chapters/ch12-dependency-management.qmd
6. DocForge secure software delivery examples (2026). *Trusted build case: illustrative assumptions (cases/trusted-build/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/trusted-build/assumptions.yaml
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.5: Verification at admission*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.0.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.4: Signing artifacts*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.0.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
