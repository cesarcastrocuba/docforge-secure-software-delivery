---
title: "Reference Architecture: Trusted Builds for Tier 1 Services"
doc_type: reference-arch
subtitle: "How a tier 1 image is built, signed and admitted so that its provenance can be trusted"
name: "Trusted build path"
domain:
  - application
  - data
  - technology
version: "1.1.0"
status: approved
owner: "Platform engineering"
review_date: "2026-06-12"
language: en
date: "2025-12-12"
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Platform engineering"
  reviewers:
    - "Product security"
    - "Order service team"
    - "Payments team"
  approvers:
    - "Security design authority"
  history:
    - version: "1.0.0"
      date: "2025-06-20"
      author: "Platform engineering"
      changes: "Building blocks, build path, admission policy shape and conformance criteria for the order service and the next tier 1 services"
    - version: "1.1.0"
      date: "2025-12-12"
      author: "Platform engineering"
      changes: "After the returns namespace gap: policy generation as a building block, mandatory repository and branch, refusal tests, rated attack tree"
---

# Purpose and Scope {#sec-purpose_and_scope}

This reference architecture describes how an image of a tier 1 service is built, signed and admitted to its namespace so that the provenance it carries can be trusted. It is the target of every tier 1 service of the checkout product line: the order service first, then payments and checkout [@tb-handbook-13-6]. It implements ADR 0001, which chose a trusted reusable build template on hosted runners with keyless signing.

It covers the path from a commit on the main branch to a running workload: packages, the build, provenance, signatures, attestations, the artefact store and admission. It does not cover:

- protection of the source repository, which branch and workflow protection already covers;
- runtime detection in the clusters;
- software bought from suppliers, which reaches the component inventory through supplier SBOMs [@tb-handbook-14-6].

<!-- standards -->

The target is SLSA build level 3: builds isolated from one another with no shared writable caches, and provenance generated and signed by a component that user-defined build steps cannot reach [@tb-handbook-13-2] [@tb-slsa]. The levels cited are those of the SLSA 1.0 build track. Version 1.1 replaced it in April 2025 and version 1.2 followed in November 2025; both keep the build levels, and 1.2 adds a source track [@tb-slsa-1-2]. Build level 3 says nothing about source review or about the dependencies themselves; those come from branch protection and the curated registry.

# Problem and Context {#sec-problem_and_context}

The delivery baseline found no SBOM or provenance for any artefact, and the supply chain assessment that followed found six pipeline actions used across most repositories running with long-lived cloud credentials [@tb-handbook-11-6]. It set level 3 as the target for the order service within a year [@tb-handbook-13-6], in line with level 3 for tier 1 artefacts [@tb-handbook-13-2]; the delivery roadmap moved the date to the end of 2025. At that time, in 2024, the order service deployed about 25 times a week from a repository-specific pipeline on a shared self-hosted runner and signed its image with a long-lived key stored as a pipeline secret [@tb-handbook-13-6]. The platform hardening then replaced the runner and moved the key to an external secrets manager, but the build still received the key and recorded no provenance [@tb-assumptions].

At level 2 a malicious dependency running during the build can influence the output or the provenance; at level 3 the provenance is out of its reach [@tb-handbook-13-2]. A signature is only as good as the check made on it: a policy that checks only for a valid signature accepts images signed by any identity the certificate authority trusts, including identities an attacker can obtain [@tb-handbook-13-5].

**When to use it.** For every tier 1 service, every base image and every internal library or image with a high reach, since a tampered base image affects every service built on it [@tb-handbook-13-2].

**When not to use it.** Other production services target level 2 for now, on the shared hosted pipeline with provenance but without the template's restrictions [@tb-handbook-13-2]. Vendor images follow the rules in @sec-variations_and_options.

# Principles Applied {#sec-principles_applied}

1. **The build does not vouch for itself.** Whatever an application step can run must not be able to sign, or write what is said about the build.
2. **No secret that outlives a build.** Signing uses an identity issued for minutes to one job, never a stored key [@tb-handbook-13-4].
3. **Verify who, not only whether.** Admission names the signer identity, the repository and the branch it expects [@tb-handbook-13-5].
4. **One path, many services.** Tier 1 services share one template and one policy shape; a service that needs something else changes the template through review, not its own copy.
5. **Prove refusals.** Every policy is tested with images it must refuse [@tb-handbook-13-5].

# Architecture Overview {#sec-architecture_overview}

@fig-build-path shows the build path. The service repository calls the template by commit hash. The template runs the build job on a fresh hosted runner, which fetches packages from the curated registry against the lock file and then builds with no network access. The provenance job, inside the template and out of reach of the application's steps, receives the finished image as an archive, computes its digest, obtains a short-lived certificate for the template's workload identity, signs the image and its provenance, and pushes them to the internal container registry. The build job has no credential for that registry [@tb-assumptions]. Admission in each tier 1 namespace verifies them before a workload starts [@tb-handbook-13-6].

```diagram
type: c4-container
id: fig-build-path
title: "The trusted build path for a tier 1 image"
alt: "The service repository calls the trusted build template by commit hash. The template runs an isolated build job on a fresh hosted runner, which fetches packages from the curated registry using the lock file and builds without network access, then hands the image as an archive to the provenance job inside the template. The provenance job gets a short-lived certificate from the keyless signing service with the template's workload identity and pushes the image and its signed provenance to the internal container registry. Admission in the tier 1 namespace verifies the signer, repository and branch before a workload starts."
legend: auto
orientation: landscape
style: outline
contrast: aa
spacing: auto
boundaries:
  - {id: trusted, label: "Trusted template (platform team)", contains: [template, prov]}
elements:
  - {id: repo, kind: container, label: "Service repository", technology: "Main branch protected", description: "Calls the template by commit", at: [0, 0]}
  - {id: template, kind: container, label: "Build template", technology: "Reusable workflow", description: "Steps the repository cannot change", at: [0, 1]}
  - {id: prov, kind: container, label: "Provenance job", technology: "Workload identity", description: "Generates and signs provenance", at: [0, 2]}
  - {id: signer, kind: system, external: true, label: "Keyless signing service", description: "Certificates for minutes; transparency log", at: [0, 3]}
  - {id: pkg, kind: database, label: "Curated registry", technology: "Proxy with policies", description: "Three-day hold; blocks malicious versions", at: [1, 0]}
  - {id: build, kind: container, label: "Isolated build job", technology: "Ephemeral hosted runner", description: "No network while building", at: [1, 1]}
  - {id: oci, kind: database, label: "Container registry", technology: "OCI", description: "Images, signatures, attestations", at: [1, 2]}
  - {id: admission, kind: container, label: "Admission policy", technology: "Per tier 1 namespace", description: "Signer, repository, branch", at: [1, 3]}
relations:
  - {from: repo, to: template, label: "Calls by commit hash", technology: "Workflow call"}
  - {from: template, to: build, label: "Runs", technology: "Job"}
  - {from: pkg, to: build, label: "Packages by lock file"}
  - {from: build, to: prov, label: "Image archive", technology: "Job artefact"}
  - {from: template, to: prov, label: "Runs", technology: "Job"}
  - {from: prov, to: signer, label: "Identity token"}
  - {from: prov, to: oci, label: "Image, signed provenance"}
  - {from: oci, to: admission, label: "Image and attestations"}
```

SBOM and vulnerability scan attestations are produced by their own jobs of the template [@tb-handbook-13-6]. Only the provenance job may request the workload identity token. The build, SBOM and scan jobs run third-party tools on the image and have no token permission; they hand their results to the provenance job, which signs each attestation with its own predicate type. A compromised scanner can therefore lie in its own result, which admission does not trust for integrity, but it cannot sign provenance [@tb-assumptions].

Signatures are recorded in a private deployment of the signing service's transparency log, because a public log would reveal internal repository names. Security operations monitors the log for signatures made by the organization's identities outside the released template versions [@tb-handbook-13-4]. The SBOMs feed the component inventory, which links each image to the workloads that run it and to their owners, so the team can answer "are we affected?" within an hour [@tb-handbook-14-6].

## The admission policy {#sec-admission-policy}

A tier 1 namespace admits a workload built by its service only when the image has:

| Check | Value for the order namespace |
| :--- | :--- |
| Signature | Valid, recorded in the transparency log |
| Signer identity | The template's workload identity, at a released template version |
| Source repository | The order service repository |
| Source branch | Main |
| Attestations | Provenance and SBOM from the template identity, each checked for its predicate type |
| Image reference | By digest; a tag is resolved and verified at admission |

: Admission checks for the order namespace {#tbl-admission}

Images the service does not build, such as a monitoring agent, are checked under the vendor rules in @sec-variations_and_options.

The repository and the branch are the checks that matter most. A policy that matched the template identity alone would admit an image of any repository that uses the template [@tb-handbook-13-5]. Version 1.1 makes them mandatory fields of the policy generator, after a copied policy without them admitted a foreign image in staging (@sec-key_decisions).

## Caches {#sec-caches}

Build caches are content-addressed and integrity-checked, and pull request builds use caches separate from main branch builds, so a pull request cannot plant content that a release build later reuses [@tb-handbook-13-6] [@tb-handbook-13-1].

# Architecture Building Blocks {#sec-architecture_building_blocks}

Each building block states a capability; the solution building blocks in @sec-solution_building_blocks say what provides it today.

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

Each solution building block names a kind of product, not a vendor, so that a service can conform with whatever product the platform team runs [@tb-assumptions]. The order service's former build path is listed as retired so that a service's conformance can be checked against what it replaces.

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| ADR 0001: a trusted reusable build template on hosted runners with keyless signing | Harden the existing pipeline; a dedicated build service | Less pipeline flexibility; the template is a high-reach component to maintain [@tb-handbook-13-6] |
| Build phase without network access, after a fetch by lock file | Builds that fetch freely | Build steps that download at build time must be rewritten |
| Admission names the repository and branch, not only the signer | Any signature from the template identity | One policy per namespace; produced by the generator from version 1.1 [@tb-handbook-13-6] |
| Admission fails closed for tier 1, with a two-person break-glass that alerts | Fail open when the policy engine is unavailable | A policy engine outage blocks tier 1 deployments until break-glass is used [@tb-handbook-13-5] [@tb-assumptions] |
| A private transparency log, monitored | The public log | The platform team runs the log; internal names stay internal [@tb-handbook-13-4] |

: Key decisions {#tbl-key-decisions}

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | Evidence |
| :--- | :--- | :--- |
| Build integrity | SLSA build level 3 for every tier 1 image | Provenance from the template identity on every image the service builds [@tb-handbook-13-6] |
| Build time | About 10 minutes or less for the order service | 9 minutes before, about 10 on the first template version, 8 after the cache redesign during the move [@tb-handbook-13-6] |
| Deployment pace | About 25 deployments a week for the order service, unchanged | Deployment records [@tb-handbook-13-6] |
| Admission accuracy | No legitimate deployment refused | None refused after enforcement; two locally built images refused [@tb-handbook-13-6] |
| Response | Affected images found within an hour of an advisory | Inventory query by package URL [@tb-handbook-14-6] |

: Quality attributes {#tbl-quality}

# Threats the Design Answers {#sec-threats-answered}

@fig-tamper-tree shows how an attacker could get a tampered image to run in a tier 1 namespace, and which block answers each route.

```diagram
type: attack-tree
id: fig-tamper-tree
title: "Run a tampered image in a tier 1 namespace"
alt: "Attack tree. An attacker runs a tampered image in a tier 1 namespace either by tampering with a build or by getting a foreign image admitted. Tampering with a build: compromising the template repository, answered by two reviewers and released commits only; a malicious dependency during the build, answered by the curated registry, the offline build phase and provenance out of the build's reach; signing from a job other than the provenance job, answered by giving only that job the token. Getting a foreign image admitted: an image from another repository that uses the template, answered by repository and branch checks from the policy generator; weakening or exempting a namespace's policy, answered by generated policies, reviewed changes and an alert on exemptions; swapping the image behind a tag, answered by admission by digest."
nodes:
  - {id: goal, label: "Run a tampered image in a tier 1 namespace"}
  - {id: build, label: "Tamper with a build", parent: goal}
  - {id: foreign, label: "Get a foreign image admitted", parent: goal}
  - {id: tmpl, label: "Change the template repository", parent: build, feasibility: low, mitigations: ["Two reviewers; released commits"]}
  - {id: dep, label: "Malicious dependency", parent: build, feasibility: medium, mitigations: ["Curated registry; offline build"]}
  - {id: sign, label: "Sign from another job", parent: build, feasibility: low, mitigations: ["Token for provenance job only"]}
  - {id: repo, label: "Image from another repository", parent: foreign, feasibility: medium, mitigations: ["Repository and branch from generator"]}
  - {id: policy, label: "Weaken or exempt a policy", parent: foreign, feasibility: low, mitigations: ["Generated policies; alert on exemptions"]}
  - {id: tag, label: "Swap the image behind a tag", parent: foreign, feasibility: low, mitigations: ["Admission by digest"]}
```

Feasibility is rated against the current design, with its controls. The image from another repository is rated medium because it happened: a copied policy without the repository check admitted one in staging [@tb-handbook-13-6]. A malicious dependency stays medium because the curated registry blocks known malicious versions, not unknown ones [@tb-handbook-12-6]; level 3 keeps it from signing, not from shipping. Two routes sit outside the tree because they attack the trust roots rather than the build path: a compromise of the CI provider's identity issuer or of the signing service. They are answered by monitoring the transparency log for unexpected signatures [@tb-handbook-13-4]. Images built on laptops are refused because they carry no signature from the template [@tb-handbook-13-6].

# Variations and Options {#sec-variations_and_options}

- **Vendor images in tier 1 namespaces**, such as monitoring agents and ingress controllers, are verified against the vendor's published identity where one exists; otherwise they are mirrored and re-signed after review, or run under a documented exception [@tb-handbook-13-5].
- **Exceptions** are scoped to a workload, an image digest and a period, with an owner and a reason; every use is reviewed [@tb-handbook-13-5].
- **Other production services** may call the same template to reach level 3 early. Until they do, their namespaces run the policy in audit mode.

# Constraints {#sec-constraints}

- Repositories must call a released version of the template by commit hash. Admission accepts only signer identities at template commits on the list of accepted releases (@sec-governance), so a build from a template branch produces images no tier 1 namespace admits.
- A build step that needs the network during the build phase is not allowed; downloads move to the fetch step and into the lock file.
- The template runs only on hosted runners, and no build job may push to the container registry; the provenance job does.

# Conformance {#sec-conformance}

A tier 1 service conforms when:

1. Its pipeline calls a released template version by commit hash and has no signing secret.
2. Every image it builds carries provenance and SBOM attestations from the template identity. Any other image in its namespace is verified under the vendor rules or runs under a documented exception (@sec-variations_and_options).
3. Its namespace's admission policy was produced by the policy generator, names its repository and branch, and enforces in production.
4. The policy's refusal tests pass: an image from another repository and an image built locally are refused [@tb-handbook-13-6].
5. Its images are in the component inventory with their workloads and owner [@tb-handbook-14-6].

The platform team checks the five criteria when a service moves and every quarter after [@tb-assumptions].

# Governance {#sec-governance}

The platform team owns the template and the policy generator. A change to either needs two reviewers from the platform team and a release; repositories update their pin through the dependency update tool.

Each namespace's policy takes its accepted template commits from one list of released versions, which the generator writes. A new release is added to the list before the update tool opens the pull requests that move the pins. The release before it stays accepted for 30 days, so services move at their own pace and an image built the week before can still be redeployed. A release with a security flaw is withdrawn: its commit leaves the list at once, the inventory lists the images whose provenance names it, and those services rebuild on the fixed release. Admission checks new workloads only, so pods already running continue until their replacement is ready; a pod rescheduled in between is refused, which makes the rebuild urgent. If tier 1 capacity is at risk, the two-person break-glass admits a named digest until the rebuild is done [@tb-assumptions].

The security design authority approves changes to the admission checks and any exception longer than 30 days [@tb-assumptions]. This document is reviewed with each new tier 1 service and at least every six months; the next review is due by 12 June 2026.
