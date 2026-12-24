---
title: "Build tier 1 images with a trusted reusable build template that signs keylessly"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2025-05-16"
decision_makers:
  - "Head of platform engineering"
  - "Security design authority"
consulted:
  - "Order service team"
  - "Payments and checkout teams"
  - "Product security"
informed:
  - "Engineering managers of the checkout product line"
  - "Security operations"
tags:
  - "supply-chain"
  - "slsa"
  - "build"
language: "en"
---

# Context and Problem Statement {#sec-context}

The order service is tier 1 and deploys about 25 times a week. In spring 2024 the supply chain assessment of checkout found it built by a repository-specific pipeline on a shared self-hosted runner, with its image signed by a long-lived key stored as a pipeline secret, and set a target of SLSA build level 3 within a year [@tb-handbook-13-6]. Level 3 is the target for tier 1 artefacts generally [@tb-handbook-13-2]. The delivery roadmap moved the date to the end of 2025, after the work on runners, rulesets and the package registry [@tb-assumptions]. Level 3 asks for builds isolated from one another, with no shared writable caches, and for provenance signed with material that user-defined build steps cannot reach [@tb-handbook-13-2] [@tb-slsa]. SLSA 1.1, which replaced 1.0 in April 2025, leaves the build levels as they were.

That earlier work is done. Builds run on ephemeral runners, the key has moved to the external secrets manager [@tb-assumptions], and packages come from the curated proxy registry [@tb-handbook-12-6]. The build itself is still open. The pipeline hands the signing key to the build job, so any step can read it, and anything that runs during the build, including a malicious dependency, can change the image. No provenance is recorded. Pull request builds and main branch builds share a cache, so one build can still influence the next [@tb-handbook-13-1].

How should tier 1 images be built so that their provenance can be trusted, without slower builds before the sale, and in a way payments and checkout can adopt next?

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

In order of weight:

- Provenance is generated and signed by a component that application build steps cannot influence: the level 3 test [@tb-handbook-13-2].
- No long-lived signing secret in any pipeline.
- Build time of the order service stays near today's 9 minutes; the team cannot accept slower builds before the sale [@tb-handbook-13-6]. A rise of a minute during the move is tolerated if caching brings it back before the sale preparation [@tb-assumptions].
- One solution that other tier 1 services reuse, not one per repository [@tb-handbook-13-6].
- Admission can check who built an image, from which repository and branch, not only that some signature is valid [@tb-handbook-13-5].
- What the platform team of eight engineers, who also run the rest of the delivery platform, can build and maintain [@tb-assumptions].

# Considered Options {#sec-considered_options}

- Harden the existing pipeline
- A dedicated build service for tier 1 services
- A trusted reusable build template on hosted runners

# Decision Outcome {#sec-decision_outcome}

Chosen option: "A trusted reusable build template on hosted runners", because it is the only option that reaches level 3 at a cost one platform team can carry and that the next two services can adopt without a new platform [@tb-handbook-13-6].

The platform team owns one build template in its own repository. Application repositories call it by commit hash, pass parameters such as the image name and the test command, and cannot change its steps. The template runs on ephemeral hosted runners. It fetches dependencies from the internal registry against the lock file, then runs the build phase without network access. A separate job, which application steps cannot influence, generates SLSA provenance and signs the image and the provenance keylessly, with a short-lived certificate issued to the template's workload identity. The build job has no credential for the container registry: it hands over the image as an archive, and the provenance job computes the digest, pushes the image and signs that digest [@tb-assumptions]. SBOM and scan attestations are added by their own jobs [@tb-handbook-13-6]. Only the provenance job may request the identity token: the build, SBOM and scan jobs run without that permission and hand their results to it, and it signs each attestation with its own predicate type [@tb-assumptions]. Caches are content-addressed and integrity-checked, and pull request builds never write to the caches that main branch builds read [@tb-handbook-13-6]. The long-lived signing key is revoked once the order service builds through the template.

Admission in the order namespace requires provenance signed by the template's identity and naming the order service repository and its main branch [@tb-handbook-13-6]. Enforcement starts in audit mode, moves to staging and then production [@tb-handbook-13-5].

## Consequences {#sec-consequences}

- Good, because no application step can reach the signing identity or alter the provenance, which is what level 3 asks [@tb-handbook-13-2].
- Good, because there is no key to steal, rotate or leak: each signature comes from a certificate that lives for minutes [@tb-handbook-13-4].
- Good, because payments and checkout adopt the same template and the same policy shape.
- Good, because admission can refuse an image by who built it and from where, not only whether it is signed.
- Bad, because teams lose pipeline flexibility. A build step the template does not offer needs a change to the template, reviewed by the platform team.
- Bad, because the template becomes a high-reach component. A flaw in it reaches every tier 1 service, so its own changes need two reviewers and a release process [@tb-assumptions].
- Bad, because a policy that matches the template identity alone would admit any repository's image that uses the template [@tb-handbook-13-5]. Every policy must name the repository and the branch.

## Confirmation {#sec-confirmation}

The decision is implemented when:

1. The order service's image carries provenance and SBOM attestations signed by the template identity, and the long-lived key is revoked.
2. A test build with a malicious step that tries to request the identity token, read it from another job or rewrite the provenance fails, and the attempt is visible in the build log; the SBOM and scan jobs are shown to have no token permission [@tb-assumptions].
3. The admission policy rejects, in staging, an image signed by the template identity but built from another repository, and an image built on a laptop [@tb-handbook-13-5].
4. Build time over two weeks of normal work is no worse than about 10 minutes [@tb-assumptions].

The platform team reports these four checks to the security design authority before production enforcement.

# Pros and Cons of the Options {#sec-pros_and_cons}

## Harden the existing pipeline

Keep the repository-specific pipeline, move the key into a key service that signs on request, and add a provenance step.

- Good, because the order team keeps its own pipeline and nothing new is built.
- Good, because the key can no longer be copied out of a build.
- Bad, because provenance is still generated by steps the build controls [@tb-handbook-13-6]. SLSA counts that as build level 1: from level 2 the hosted platform must generate and sign the provenance itself [@tb-slsa].
- Bad, because a key in a key service is still a key that the pipeline can ask to sign anything.

## A dedicated build service for tier 1 services

A separate build platform that builds, signs and records provenance for tier 1 images.

- Good, because isolation and provenance are the service's whole purpose.
- Bad, because it is a large platform investment for three services [@tb-handbook-13-6].
- Bad, because tier 1 builds would work differently from every other pipeline, so engineers and fixes would not transfer.

## A trusted reusable build template on hosted runners

- Good, because hosted platforms already offer the pieces: isolated jobs, workload identity and keyless signing [@tb-handbook-13-2].
- Good, because adoption is a change of a few lines in each repository.
- Bad, because the template must be maintained, and teams lose some pipeline flexibility [@tb-handbook-13-6].

# More Information {#sec-more_information}

The reference architecture describes the build path and the admission policies this decision introduces; the control matrix records which SSDF tasks the build path meets.

**Amendment, 2025-12-12.** Two months after enforcement, the order namespace's admission policy was copied for a new returns namespace. The copy matched the organization and the template only, and left out the repository. A developer built an order service image from a personal branch of another repository that used the template, and the returns namespace in staging admitted it. A policy review found the gap [@tb-handbook-13-6]. The decision stands. Policies are now produced by a generator in which the repository and branch are mandatory, tests try to admit images from other repositories, and every namespace's policy was reviewed against the generator [@tb-handbook-13-6].
