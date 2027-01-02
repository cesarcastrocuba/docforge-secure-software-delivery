# Reference Architecture: Trusted Builds for Tier 1 Services

*How a tier 1 image is built, signed and admitted so that its provenance can be trusted*

2025-12-12
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

This reference architecture describes how an image of a tier 1 service is built, signed and admitted to its namespace so that the provenance it carries can be trusted. It is the target of every tier 1 service of the checkout product line: the order service first, then payments and checkout [1]. It implements ADR 0001, which chose a trusted reusable build template on hosted runners with keyless signing.

It covers the path from a commit on the main branch to a running workload: packages, the build, provenance, signatures, attestations, the artefact store and admission. It does not cover:

- protection of the source repository, which branch and workflow protection already covers;
- runtime detection in the clusters;
- software bought from suppliers, which reaches the component inventory through supplier SBOMs [2].

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The target is SLSA build level 3: builds isolated from one another with no shared writable caches, and provenance generated and signed by a component that user-defined build steps cannot reach [3] [4]. The levels cited are those of the SLSA 1.0 build track. Version 1.1 replaced it in April 2025 and version 1.2 followed in November 2025; both keep the build levels, and 1.2 adds a source track [5]. Build level 3 says nothing about source review or about the dependencies themselves; those come from branch protection and the curated registry.

<a id="sec-problem_and_context"></a>

# Problem and Context

The delivery baseline found no SBOM or provenance for any artefact, and the supply chain assessment that followed found six pipeline actions used across most repositories running with long-lived cloud credentials [6]. It set level 3 as the target for the order service within a year [1], in line with level 3 for tier 1 artefacts [3]; the delivery roadmap moved the date to the end of 2025. At that time, in 2024, the order service deployed about 25 times a week from a repository-specific pipeline on a shared self-hosted runner and signed its image with a long-lived key stored as a pipeline secret [1]. The platform hardening then replaced the runner and moved the key to an external secrets manager, but the build still received the key and recorded no provenance [7].

At level 2 a malicious dependency running during the build can influence the output or the provenance; at level 3 the provenance is out of its reach [3]. A signature is only as good as the check made on it: a policy that checks only for a valid signature accepts images signed by any identity the certificate authority trusts, including identities an attacker can obtain [8].

**When to use it.** For every tier 1 service, every base image and every internal library or image with a high reach, since a tampered base image affects every service built on it [3].

**When not to use it.** Other production services target level 2 for now, on the shared hosted pipeline with provenance but without the template's restrictions [3]. Vendor images follow the rules in [Variations and Options](#sec-variations_and_options).

<a id="sec-principles_applied"></a>

# Principles Applied

1. **The build does not vouch for itself.** Whatever an application step can run must not be able to sign, or write what is said about the build.
2. **No secret that outlives a build.** Signing uses an identity issued for minutes to one job, never a stored key [9].
3. **Verify who, not only whether.** Admission names the signer identity, the repository and the branch it expects [8].
4. **One path, many services.** Tier 1 services share one template and one policy shape; a service that needs something else changes the template through review, not its own copy.
5. **Prove refusals.** Every policy is tested with images it must refuse [8].

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 1](#fig-build-path) shows the build path. The service repository calls the template by commit hash. The template runs the build job on a fresh hosted runner, which fetches packages from the curated registry against the lock file and then builds with no network access. The provenance job, inside the template and out of reach of the application's steps, receives the finished image as an archive, computes its digest, obtains a short-lived certificate for the template's workload identity, signs the image and its provenance, and pushes them to the internal container registry. The build job has no credential for that registry [7]. Admission in each tier 1 namespace verifies them before a workload starts [1].

<a id="fig-build-path"></a>

![The service repository calls the trusted build template by commit hash. The template runs an isolated build job on a fresh hosted runner, which fetches packages from the curated registry using the lock file and builds without network access, then hands the image as an archive to the provenance job inside the template. The provenance job gets a short-lived certificate from the keyless signing service with the template's workload identity and pushes the image and its signed provenance to the internal container registry. Admission in the tier 1 namespace verifies the signer, repository and branch before a workload starts.](draft_files/diagram-1.svg)

Figure 1. Container diagram: The trusted build path for a tier 1 image

SBOM and vulnerability scan attestations are produced by their own jobs of the template [1]. Only the provenance job may request the workload identity token. The build, SBOM and scan jobs run third-party tools on the image and have no token permission; they hand their results to the provenance job, which signs each attestation with its own predicate type. A compromised scanner can therefore lie in its own result, which admission does not trust for integrity, but it cannot sign provenance [7].

Signatures are recorded in a private deployment of the signing service's transparency log, because a public log would reveal internal repository names. Security operations monitors the log for signatures made by the organization's identities outside the released template versions [9]. The SBOMs feed the component inventory, which links each image to the workloads that run it and to their owners, so the team can answer "are we affected?" within an hour [2].

<a id="sec-admission-policy"></a>

## The admission policy

A tier 1 namespace admits a workload built by its service only when the image has:

<a id="tbl-admission"></a>**Table 1.** Admission checks for the order namespace

| Check | Value for the order namespace |
| :--- | :--- |
| Signature | Valid, recorded in the transparency log |
| Signer identity | The template's workload identity, at a released template version |
| Source repository | The order service repository |
| Source branch | Main |
| Attestations | Provenance and SBOM from the template identity, each checked for its predicate type |
| Image reference | By digest; a tag is resolved and verified at admission |

Images the service does not build, such as a monitoring agent, are checked under the vendor rules in [Variations and Options](#sec-variations_and_options).

The repository and the branch are the checks that matter most. A policy that matched the template identity alone would admit an image of any repository that uses the template [8]. Version 1.1 makes them mandatory fields of the policy generator, after a copied policy without them admitted a foreign image in staging ([Key Decisions](#sec-key_decisions)).

<a id="sec-caches"></a>

## Caches

Build caches are content-addressed and integrity-checked, and pull request builds use caches separate from main branch builds, so a pull request cannot plant content that a release build later reuses [1] [10].

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

Each building block states a capability; the solution building blocks in [Solution Building Blocks](#sec-solution_building_blocks) say what provides it today.

<a id="tbl-reference-abbs"></a>**Table 2.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-05 | Data | Attestations for SBOM and scans | Separate jobs attach an SBOM and a vulnerability scan result to each image as signed attestations | Platform engineering |
| ABB-06 | Data | Artefact store | Stores images together with their signatures and attestations under the image digest | Platform engineering |
| ABB-09 | Data | Component inventory | Links every production image's SBOM to the workloads that run it and to their owners | Platform engineering |
| ABB-02 | Application | Trusted build template | One versioned build definition owned by the platform team; repositories call it by commit hash and pass parameters but cannot change its steps | Platform engineering |
| ABB-04 | Application | Provenance generation and signing | A job that application steps cannot influence records what was built from which source and signs the image and the provenance with a short-lived identity | Platform engineering |
| ABB-07 | Application | Admission verification | Admits a workload only if its image carries provenance from the expected signer identity repository and branch | Platform engineering |
| ABB-08 | Application | Policy generation | Produces each namespace's admission policy from a few mandatory fields and tests it with images that must be refused | Platform engineering |
| ABB-01 | Technology | Curated package registry | The only source of third-party packages for builds and developer machines; blocks known malicious versions and holds new ones before use | Platform engineering |
| ABB-03 | Technology | Isolated build environment | A fresh environment per build that keeps no state between builds and shares no writable cache; dependencies are fetched first and the build phase runs without network access | Platform engineering |
| ABB-10 | Technology | Signing trust root | Issues short-lived certificates to workload identities and records every signature in a log that is monitored for unexpected signatures | Platform engineering |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

Each solution building block names a kind of product, not a vendor, so that a service can conform with whatever product the platform team runs [7]. The order service's former build path is listed as retired so that a service's conformance can be checked against what it replaces.

<a id="tbl-reference-sbbs"></a>**Table 3.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Internal proxy registry with curation policies | ABB-01 | — | Current | Platform engineering |
| SBB-02 | Reusable workflow on hosted runners | ABB-02, ABB-03 | — | Current | Platform engineering |
| SBB-03 | CI workload identity and keyless signing | ABB-04 | — | Current | Platform engineering |
| SBB-04 | SBOM generator and image scanner | ABB-05 | — | Current | Platform engineering |
| SBB-05 | Internal container registry | ABB-06 | — | Current | Platform engineering |
| SBB-06 | Cluster admission policy engine | ABB-07 | — | Current | Platform engineering |
| SBB-07 | Policy generator in the platform repository | ABB-08 | — | Current | Platform engineering |
| SBB-08 | SBOM inventory | ABB-09 | — | Current | Platform engineering |
| SBB-09 | Repository-specific pipeline with a signing key secret | ABB-03, ABB-04 | — | Retired | Platform engineering |
| SBB-10 | Private signing service and transparency log | ABB-10 | — | Current | Platform engineering |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 4.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-05 | Attestations for SBOM and scans | Data | SBB-04 | Current |
| ABB-06 | Artefact store | Data | SBB-05 | Current |
| ABB-09 | Component inventory | Data | SBB-08 | Current |
| ABB-02 | Trusted build template | Application | SBB-02 | Current |
| ABB-04 | Provenance generation and signing | Application | SBB-03, SBB-09 | Current |
| ABB-07 | Admission verification | Application | SBB-06 | Current |
| ABB-08 | Policy generation | Application | SBB-07 | Current |
| ABB-01 | Curated package registry | Technology | SBB-01 | Current |
| ABB-03 | Isolated build environment | Technology | SBB-02, SBB-09 | Current |
| ABB-10 | Signing trust root | Technology | SBB-10 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

<a id="tbl-key-decisions"></a>**Table 5.** Key decisions

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| ADR 0001: a trusted reusable build template on hosted runners with keyless signing | Harden the existing pipeline; a dedicated build service | Less pipeline flexibility; the template is a high-reach component to maintain [1] |
| Build phase without network access, after a fetch by lock file | Builds that fetch freely | Build steps that download at build time must be rewritten |
| Admission names the repository and branch, not only the signer | Any signature from the template identity | One policy per namespace; produced by the generator from version 1.1 [1] |
| Admission fails closed for tier 1, with a two-person break-glass that alerts | Fail open when the policy engine is unavailable | A policy engine outage blocks tier 1 deployments until break-glass is used [8] [7] |
| A private transparency log, monitored | The public log | The platform team runs the log; internal names stay internal [9] |

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-quality"></a>**Table 6.** Quality attributes

| Attribute | Target | Evidence |
| :--- | :--- | :--- |
| Build integrity | SLSA build level 3 for every tier 1 image | Provenance from the template identity on every image the service builds [1] |
| Build time | About 10 minutes or less for the order service | 9 minutes before, about 10 on the first template version, 8 after the cache redesign during the move [1] |
| Deployment pace | About 25 deployments a week for the order service, unchanged | Deployment records [1] |
| Admission accuracy | No legitimate deployment refused | None refused after enforcement; two locally built images refused [1] |
| Response | Affected images found within an hour of an advisory | Inventory query by package URL [2] |

<a id="sec-threats-answered"></a>

# Threats the Design Answers

[Figure 2](#fig-tamper-tree) shows how an attacker could get a tampered image to run in a tier 1 namespace, and which block answers each route.

<a id="fig-tamper-tree"></a>

![Attack tree. An attacker runs a tampered image in a tier 1 namespace either by tampering with a build or by getting a foreign image admitted. Tampering with a build: compromising the template repository, answered by two reviewers and released commits only; a malicious dependency during the build, answered by the curated registry, the offline build phase and provenance out of the build's reach; signing from a job other than the provenance job, answered by giving only that job the token. Getting a foreign image admitted: an image from another repository that uses the template, answered by repository and branch checks from the policy generator; weakening or exempting a namespace's policy, answered by generated policies, reviewed changes and an alert on exemptions; swapping the image behind a tag, answered by admission by digest.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Run a tampered image in a tier 1 namespace

Feasibility is rated against the current design, with its controls. The image from another repository is rated medium because it happened: a copied policy without the repository check admitted one in staging [1]. A malicious dependency stays medium because the curated registry blocks known malicious versions, not unknown ones [11]; level 3 keeps it from signing, not from shipping. Two routes sit outside the tree because they attack the trust roots rather than the build path: a compromise of the CI provider's identity issuer or of the signing service. They are answered by monitoring the transparency log for unexpected signatures [9]. Images built on laptops are refused because they carry no signature from the template [1].

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Vendor images in tier 1 namespaces**, such as monitoring agents and ingress controllers, are verified against the vendor's published identity where one exists; otherwise they are mirrored and re-signed after review, or run under a documented exception [8].
- **Exceptions** are scoped to a workload, an image digest and a period, with an owner and a reason; every use is reviewed [8].
- **Other production services** may call the same template to reach level 3 early. Until they do, their namespaces run the policy in audit mode.

<a id="sec-constraints"></a>

# Constraints

- Repositories must call a released version of the template by commit hash. Admission accepts only signer identities at template commits on the list of accepted releases ([Governance](#sec-governance)), so a build from a template branch produces images no tier 1 namespace admits.
- A build step that needs the network during the build phase is not allowed; downloads move to the fetch step and into the lock file.
- The template runs only on hosted runners, and no build job may push to the container registry; the provenance job does.

<a id="sec-conformance"></a>

# Conformance

A tier 1 service conforms when:

1. Its pipeline calls a released template version by commit hash and has no signing secret.
2. Every image it builds carries provenance and SBOM attestations from the template identity. Any other image in its namespace is verified under the vendor rules or runs under a documented exception ([Variations and Options](#sec-variations_and_options)).
3. Its namespace's admission policy was produced by the policy generator, names its repository and branch, and enforces in production.
4. The policy's refusal tests pass: an image from another repository and an image built locally are refused [1].
5. Its images are in the component inventory with their workloads and owner [2].

The platform team checks the five criteria when a service moves and every quarter after [7].

<a id="sec-governance"></a>

# Governance

The platform team owns the template and the policy generator. A change to either needs two reviewers from the platform team and a release; repositories update their pin through the dependency update tool.

Each namespace's policy takes its accepted template commits from one list of released versions, which the generator writes. A new release is added to the list before the update tool opens the pull requests that move the pins. The release before it stays accepted for 30 days, so services move at their own pace and an image built the week before can still be redeployed. A release with a security flaw is withdrawn: its commit leaves the list at once, the inventory lists the images whose provenance names it, and those services rebuild on the fixed release. Admission checks new workloads only, so pods already running continue until their replacement is ready; a pod rescheduled in between is refused, which makes the rebuild urgent. If tier 1 capacity is at risk, the two-person break-glass admits a named digest until the rebuild is done [7].

The security design authority approves changes to the admission checks and any exception longer than 30 days [7]. This document is reviewed with each new tier 1 service and at least every six months; the next review is due by 12 June 2026.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.6: Reaching SLSA build level 3 for the order service*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 14.6: Answering are we affected in one hour*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch14-sbom-vex-and-transparency.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.2: SLSA build levels*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
4. Open Source Security Foundation (2023). *SLSA specification v1.0: build track*. https://slsa.dev/spec/v1.0/levels
5. Open Source Security Foundation (2025). *Announcing SLSA v1.2*. https://slsa.dev/blog/2025/11/announce-slsa-v1.2
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 11.6: Mapping the checkout's supply chain*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch11-software-supply-chain-threats.qmd
7. DocForge secure software delivery examples (2026). *Trusted build case: illustrative assumptions (cases/trusted-build/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/trusted-build/assumptions.yaml
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.5: Verification at admission*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.4: Signing artifacts*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.1: Hermetic and reproducible builds*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 12.6: A curated registry for the storefront*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch12-dependency-management.qmd
