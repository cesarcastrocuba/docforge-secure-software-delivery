---
title: "Control Matrix: The Trusted Build Path Against the SSDF"
subtitle: "Which NIST SP 800-218 tasks the build path for tier 1 images meets, and what is left"
doc_type: "control-matrix"
scope: "The trusted build path for tier 1 container images of the checkout product line: packages, the build template, provenance and signing, attestations, the container registry and admission in the order, payments and checkout namespaces"
framework: "other"
version: "1.1.0"
status: "Approved"
owner: "Head of platform engineering"
review_date: "2026-06-12"
language: "en"
date: "2025-12-12"
data:
  controls: "data/controls.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of platform engineering"
  reviewers:
    - "Product security"
    - "Order service team"
  approvers:
    - "Security design authority"
  history:
    - version: "1.0.0"
      date: "2025-09-19"
      author: "Head of platform engineering"
      changes: "SSDF status of the build path before production enforcement in the order namespace"
    - version: "1.1.0"
      date: "2025-12-12"
      author: "Head of platform engineering"
      changes: "After the returns namespace gap and the payments and checkout moves: PO.4.1 fix recorded, PS.1.1 restated as partial, PO.4.2 restated, gaps updated"
---

# Scope and Context {#sec-scope_and_context}

This matrix states which tasks of the NIST Secure Software Development Framework (SSDF) the trusted build path meets for tier 1 images [@tb-ssdf]. The build path is the one ADR 0001 chose and the reference architecture describes: a reusable template that application repositories call by commit hash, an isolated build on hosted runners, provenance generated and signed keylessly by a job the application cannot influence, and admission that checks the signer, the repository and the branch [@tb-handbook-13-6].

It answers two questions. For product security and the auditors of the checkout product line: which SSDF tasks does the build path give every tier 1 service that uses it? For the service teams: what stays theirs? The order service moved first and reached SLSA build level 3; payments and checkout followed on the same template within two months each [@tb-handbook-13-6].

The matrix follows NIST SP 800-218, the SSDF version 1.1, and names NIST CSF 2.0 subcategories; it is not an ISO/IEC 27001 Statement of Applicability. The ids are SSDF task ids; the names are this matrix's short labels, not the text of the framework. Where the retailer reports against NIST CSF 2.0, the matrix names the subcategory each task serves.

# Method {#sec-method}

The platform team listed the SSDF tasks that the build path touches: 17 of them. Three tasks that an auditor might expect the build path to meet are listed and excluded, because other practices of the product line own them. The rest of the framework, such as design and threat modelling, is left out rather than excluded.

| Source | What it gave the matrix |
| :--- | :--- |
| ADR 0001 and its confirmation checks | What the template and the signing job do, and the four checks before enforcement |
| The reference architecture | The building blocks, the admission checks and the conformance criteria |
| Template repository | Branch rules, reviewers and released versions |
| Admission logs in audit and enforce mode | Refusals by namespace; no legitimate deployment refused, two locally built images refused [@tb-handbook-13-6] |
| The component inventory | SBOMs linked to workloads and owners [@tb-handbook-14-6] |
| The returns namespace review | The policy gap and its fixes [@tb-handbook-13-6] |

: Evidence behind the statuses {#tbl-sources}

A task is **implemented** when the build path, or the platform and product security teams that own it, perform it for every tier 1 image without action by the service team, and the evidence comes from their own records; **partial** when it covers part of the task or part of the services; **planned** when the work is scheduled but not done. Product security checked each status against its evidence before approval [@tb-assumptions].

# Statement of Applicability {#sec-statement_of_applicability}

The summary counts all 20 tasks listed, including the three excluded ones. The table after it gives the status, owner and evidence of each.

<!-- control-summary -->

<!-- control-matrix -->

# Exclusions {#sec-exclusions}

Code review (PW.7.1), code testing (PW.8.2) and the response to vulnerabilities (RV.2.2) are listed because an auditor reading "secure build" might expect them here. The template runs the tests a service passes and records the scan, but it does not decide what is reviewed, which tests exist or how fast a vulnerability is fixed. The product line's review policy and vulnerability management own them.

<!-- control-exclusions -->

# Implementation Status {#sec-implementation_status}

Eleven of the 17 tasks are implemented. Nine of them are performed by the template, the registry, admission or the inventory, and hold for a service from the day it calls the template; two, roles (PO.2.1) and vulnerability information (RV.1.1), by the platform and product security teams. The tasks that matter most for build integrity are among them. PO.3.3 and PS.2.1 give every image provenance and a signature from a component the build cannot reach, which is SLSA build level 3 [@tb-handbook-13-2]. PW.4.1 brings every package through the curated registry, which blocks known malicious versions and holds new ones for three days [@tb-handbook-12-6]. PS.3.2 puts every tier 1 image's SBOM in the inventory, so that the team can answer "are we affected, where, and who owns it?" within an hour [@tb-handbook-14-6].

<!-- control-coverage -->

PO.5.1 includes the caches. During the move, before production enforcement, they were redesigned as content-addressed, integrity-checked caches separated for pull requests, so a pull request build cannot write what a main branch build later reads; level 3 allows no shared writable caches [@tb-handbook-13-6] [@tb-handbook-13-2]. PS.1.1 is partial. Provenance names a repository and a branch, and since January 2025 organization rulesets protect the default branch of every repository unless it is on an explicit exclusion list [@tb-handbook-15-6]. Two controls watch the exceptions: detection DET-0107 alerts on every new exclusion and bypass actor, and a weekly policy check compares every repository with the ruleset baseline [@tb-handbook-15-6] [@tb-assumptions]. Both accept an exclusion or a bypass actor that was approved earlier. Nobody yet looks for one when a service moves to the template, and the provenance does not show it [@tb-assumptions].

The four confirmation checks of ADR 0001 were run before production enforcement and reported to the security design authority on 18 September 2025. The order service's image carried both attestations and the old signing key was revoked. The malicious test step got no identity token and could not change the provenance. Staging refused the image from another repository and the one built on a laptop. Two weeks of normal builds averaged about 8 minutes, against a limit of about 10 [@tb-assumptions].

PO.4.1 was implemented in version 1.0, and the returns namespace showed that a criterion written down is not a criterion enforced. A copy of the order policy that matched only the organization and the template admitted, in staging, an order service image built from another repository's personal branch [@tb-handbook-13-6]. The criteria were right; the copy dropped two of them. Version 1.1 records the fix under PO.4.1: policies come from a generator in which the repository and branch are mandatory, and each policy is tested with images it must refuse.

# Gaps and Treatment {#sec-gaps_and_treatment}

| Tasks | Gap | Treatment | Owner | Due |
| :--- | :--- | :--- | :--- | :--- |
| PO.4.2 | Admission refusals and exceptions are logged but not reviewed on a schedule | Monthly refusal report to product security; every exception reviewed at expiry | Platform engineering | 31 January 2026 |
| PO.5.2 | Laptops can still build and push images to a personal namespace of the registry | Push to the container registry only from the template identity; laptops keep read access | Platform engineering | 31 March 2026 |
| PS.3.1 | Attestations have no retention rule tied to deployable images | Keep an image's attestations as long as any environment may deploy the image, plus one year | Platform engineering | 31 March 2026 |
| PS.1.1 | A repository whose exclusion or bypass actor was approved before the service moved could still feed a tier 1 build | Compare both lists with the tier 1 repositories when a service moves and every quarter | Platform engineering | 31 March 2026 |
| PW.6.1, PW.6.2 | Hardening flags are a service parameter, and nothing checks them | Secure defaults per language in the template, and a check that fails the build on an undocumented opt-out | Platform engineering | 30 January 2026, with the next template release |

: Gaps and treatment {#tbl-treatment}

Loyalty builds on the same platform and registry, so PO.5.2, PS.1.1 and PS.3.1 are also open for the SSDF attestation that a partner expects for loyalty. The chief technology officer signs it only after the three are closed, and their treatment covers the loyalty repositories and images as well [@tb-assumptions]. None of the gaps stops a tier 1 service from reaching build level 3: they concern evidence, endpoints and defaults around the build, not the build's integrity.

# Approval {#sec-approval}

Approved by the security design authority on 12 December 2025, with the reference architecture 1.1.0. The matrix is reviewed when a new tier 1 service moves to the template, when the template changes its signing or admission behaviour, and at least every six months. A task moves to implemented only when the build path performs it for every tier 1 service without action by the service team.
