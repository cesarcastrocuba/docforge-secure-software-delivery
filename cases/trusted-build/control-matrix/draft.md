# Control Matrix: The Trusted Build Path Against the SSDF

*Which NIST SP 800-218 tasks the build path for tier 1 images meets, and what is left*

2025-12-12
<a id="sec-scope_and_context"></a>

# Scope and Context

This matrix states which tasks of the NIST Secure Software Development Framework (SSDF) the trusted build path meets for tier 1 images [1]. The build path is the one ADR 0001 chose and the reference architecture describes: a reusable template that application repositories call by commit hash, an isolated build on hosted runners, provenance generated and signed keylessly by a job the application cannot influence, and admission that checks the signer, the repository and the branch [2].

It answers two questions. For product security and the auditors of the checkout product line: which SSDF tasks does the build path give every tier 1 service that uses it? For the service teams: what stays theirs? The order service moved first and reached SLSA build level 3; payments and checkout followed on the same template within two months each [2].

The matrix follows NIST SP 800-218, the SSDF version 1.1, and names NIST CSF 2.0 subcategories; it is not an ISO/IEC 27001 Statement of Applicability. The ids are SSDF task ids; the names are this matrix's short labels, not the text of the framework. Where the retailer reports against NIST CSF 2.0, the matrix names the subcategory each task serves.

<a id="sec-method"></a>

# Method

The platform team listed the SSDF tasks that the build path touches: 17 of them. Three tasks that an auditor might expect the build path to meet are listed and excluded, because other practices of the product line own them. The rest of the framework, such as design and threat modelling, is left out rather than excluded.

<a id="tbl-sources"></a>**Table 1.** Evidence behind the statuses

| Source | What it gave the matrix |
| :--- | :--- |
| ADR 0001 and its confirmation checks | What the template and the signing job do, and the four checks before enforcement |
| The reference architecture | The building blocks, the admission checks and the conformance criteria |
| Template repository | Branch rules, reviewers and released versions |
| Admission logs in audit and enforce mode | Refusals by namespace; no legitimate deployment refused, two locally built images refused [2] |
| The component inventory | SBOMs linked to workloads and owners [3] |
| The returns namespace review | The policy gap and its fixes [2] |

A task is **implemented** when the build path, or the platform and product security teams that own it, perform it for every tier 1 image without action by the service team, and the evidence comes from their own records; **partial** when it covers part of the task or part of the services; **planned** when the work is scheduled but not done. Product security checked each status against its evidence before approval [4].

<a id="sec-statement_of_applicability"></a>

# Statement of Applicability

The summary counts all 20 tasks listed, including the three excluded ones. The table after it gives the status, owner and evidence of each.

<a id="tbl-control-summary"></a>**Table 2.** Controls by theme and implementation

| Theme | Controls | Excluded | Implemented | Partially implemented | Planned | Not implemented |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Other | 20 | 3 | 11 | 5 | 1 | 0 |

<a id="tbl-control-matrix"></a>**Table 3.** Statement of Applicability

| ID | Control | Applicable | Implementation | Owner | NIST CSF 2.0 | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| PO.2.1 | Roles and responsibilities for the build path | Yes | Implemented | Head of platform engineering | GV.RR-02 | Ownership in the platform repository; design authority approvals |
| PO.3.1 | Tools specified for the toolchain | Yes | Implemented | Platform engineering | PR.PS-06 | Template definition at each released version |
| PO.3.2 | Toolchain deployed and maintained securely | Yes | Implemented | Platform engineering | PR.PS-01 | Branch rules of the template repository; release tags; pin updates |
| PO.3.3 | Tools produce evidence of secure practice | Yes | Implemented | Platform engineering | PR.PS-06 | Provenance; SBOM and scan attestations on every tier 1 image; signed only by the provenance job |
| PO.4.1 | Criteria for security checks defined | Yes | Implemented | Product security | PR.PS-06 | Admission checks table in the reference architecture |
| PO.4.2 | Evidence of the checks gathered and kept | Yes | Partially implemented | Platform engineering | PR.PS-04 | Admission refusal logs; exceptions register; refusal reports are not yet reviewed on a schedule |
| PO.5.1 | Build environments separated and protected | Yes | Implemented | Platform engineering | PR.IR-01 | Ephemeral hosted runners; offline build phase; content-addressed caches separated for pull requests |
| PO.5.2 | Development endpoints secured | Yes | Partially implemented | Platform engineering | PR.PS-01 | Laptops use the curated registry; their images are refused at admission but can still be pushed to a personal registry namespace |
| PS.1.1 | Code stored with least privilege | Yes | Partially implemented | Platform engineering | PR.AA-05 | Organization rulesets on all repositories by default; alert on every new exclusion or bypass actor (DET-0107); weekly policy check; no check yet of exclusions and bypass actors that exist when a service moves |
| PS.2.1 | Integrity verification information available | Yes | Implemented | Platform engineering | ID.RA-09 | Keyless signatures recorded in the private transparency log which security operations monitors; verified at admission |
| PS.3.1 | Release files and data archived | Yes | Partially implemented | Platform engineering | PR.DS-01 | Images and attestations kept in the container registry; no retention rule yet |
| PS.3.2 | Provenance data collected and shared | Yes | Implemented | Platform engineering | ID.AM-02 | SBOM per tier 1 image in the component inventory linked to workloads and owners |
| PW.4.1 | Components acquired from secured sources | Yes | Implemented | Platform engineering | ID.RA-09 | Curated registry is the only source; fetch by lock file; offline build phase |
| PW.4.4 | Acquired components verified over their life | Yes | Implemented | Platform engineering | ID.RA-01 | Scan attestation at build; inventory query by package URL when an advisory appears |
| PW.6.1 | Build tool security features used | Yes | Partially implemented | Service teams | PR.PS-06 | Parameters per service; no check that a service sets them |
| PW.6.2 | Build tool security settings decided | Yes | Planned | Platform engineering | PR.PS-06 | Defaults per language in the template release of 30 January 2026 |
| PW.7.1 | Code review practice | No | — | — | — | — |
| PW.8.2 | Code testing practice | No | — | — | — | — |
| RV.1.1 | Vulnerability information gathered | Yes | Implemented | Product security | ID.RA-08 | Quarterly rehearsal of the inventory query |
| RV.2.2 | Risk responses for vulnerabilities | No | — | — | — | — |

<a id="sec-exclusions"></a>

# Exclusions

Code review (PW.7.1), code testing (PW.8.2) and the response to vulnerabilities (RV.2.2) are listed because an auditor reading "secure build" might expect them here. The template runs the tests a service passes and records the scan, but it does not decide what is reviewed, which tests exist or how fast a vulnerability is fixed. The product line's review policy and vulnerability management own them.

<a id="tbl-control-exclusions"></a>**Table 4.** Excluded controls

| ID | Control | Justification for exclusion |
| :--- | :--- | :--- |
| PW.7.1 | Code review practice | Outside the build path: code review is the service teams' practice under the product line's review policy |
| PW.8.2 | Code testing practice | Outside the build path: the template runs the tests a service passes but does not define them |
| RV.2.2 | Risk responses for vulnerabilities | Outside the build path: remediation targets belong to vulnerability management |

<a id="sec-implementation_status"></a>

# Implementation Status

Eleven of the 17 tasks are implemented. Nine of them are performed by the template, the registry, admission or the inventory, and hold for a service from the day it calls the template; two, roles (PO.2.1) and vulnerability information (RV.1.1), by the platform and product security teams. The tasks that matter most for build integrity are among them. PO.3.3 and PS.2.1 give every image provenance and a signature from a component the build cannot reach, which is SLSA build level 3 [5]. PW.4.1 brings every package through the curated registry, which blocks known malicious versions and holds new ones for three days [6]. PS.3.2 puts every tier 1 image's SBOM in the inventory, so that the team can answer "are we affected, where, and who owns it?" within an hour [3].

<a id="fig-control-coverage"></a>

![How many of 20 controls are implemented, partly implemented, planned or excluded, by theme.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Control implementation by theme

PO.5.1 includes the caches. During the move, before production enforcement, they were redesigned as content-addressed, integrity-checked caches separated for pull requests, so a pull request build cannot write what a main branch build later reads; level 3 allows no shared writable caches [2] [5]. PS.1.1 is partial. Provenance names a repository and a branch, and since January 2025 organization rulesets protect the default branch of every repository unless it is on an explicit exclusion list [7]. Two controls watch the exceptions: detection DET-0107 alerts on every new exclusion and bypass actor, and a weekly policy check compares every repository with the ruleset baseline [7] [4]. Both accept an exclusion or a bypass actor that was approved earlier. Nobody yet looks for one when a service moves to the template, and the provenance does not show it [4].

The four confirmation checks of ADR 0001 were run before production enforcement and reported to the security design authority on 18 September 2025. The order service's image carried both attestations and the old signing key was revoked. The malicious test step got no identity token and could not change the provenance. Staging refused the image from another repository and the one built on a laptop. Two weeks of normal builds averaged about 8 minutes, against a limit of about 10 [4].

PO.4.1 was implemented in version 1.0, and the returns namespace showed that a criterion written down is not a criterion enforced. A copy of the order policy that matched only the organization and the template admitted, in staging, an order service image built from another repository's personal branch [2]. The criteria were right; the copy dropped two of them. Version 1.1 records the fix under PO.4.1: policies come from a generator in which the repository and branch are mandatory, and each policy is tested with images it must refuse.

<a id="sec-gaps_and_treatment"></a>

# Gaps and Treatment

<a id="tbl-treatment"></a>**Table 5.** Gaps and treatment

| Tasks | Gap | Treatment | Owner | Due |
| :--- | :--- | :--- | :--- | :--- |
| PO.4.2 | Admission refusals and exceptions are logged but not reviewed on a schedule | Monthly refusal report to product security; every exception reviewed at expiry | Platform engineering | 31 January 2026 |
| PO.5.2 | Laptops can still build and push images to a personal namespace of the registry | Push to the container registry only from the template identity; laptops keep read access | Platform engineering | 31 March 2026 |
| PS.3.1 | Attestations have no retention rule tied to deployable images | Keep an image's attestations as long as any environment may deploy the image, plus one year | Platform engineering | 31 March 2026 |
| PS.1.1 | A repository whose exclusion or bypass actor was approved before the service moved could still feed a tier 1 build | Compare both lists with the tier 1 repositories when a service moves and every quarter | Platform engineering | 31 March 2026 |
| PW.6.1, PW.6.2 | Hardening flags are a service parameter, and nothing checks them | Secure defaults per language in the template, and a check that fails the build on an undocumented opt-out | Platform engineering | 30 January 2026, with the next template release |

Loyalty builds on the same platform and registry, so PO.5.2, PS.1.1 and PS.3.1 are also open for the SSDF attestation that a partner expects for loyalty. The chief technology officer signs it only after the three are closed, and their treatment covers the loyalty repositories and images as well [4]. None of the gaps stops a tier 1 service from reaching build level 3: they concern evidence, endpoints and defaults around the build, not the build's integrity.

<a id="sec-approval"></a>

# Approval

Approved by the security design authority on 12 December 2025, with the reference architecture 1.1.0. The matrix is reviewed when a new tier 1 service moves to the template, when the template changes its signing or admission behaviour, and at least every six months. A task moves to implemented only when the build path performs it for every tier 1 service without action by the service team.

# References

1. National Institute of Standards and Technology (2022). *NIST SP 800-218, Secure Software Development Framework (SSDF) Version 1.1*. https://csrc.nist.gov/pubs/sp/800/218/final
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.6: Reaching SLSA build level 3 for the order service*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 14.6: Answering are we affected in one hour*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch14-sbom-vex-and-transparency.qmd
4. DocForge secure software delivery examples (2026). *Trusted build case: illustrative assumptions (cases/trusted-build/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/trusted-build/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 13.2: SLSA build levels*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch13-build-integrity-and-provenance.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 12.6: A curated registry for the storefront*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch12-dependency-management.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.6: Hardening the shared build platform*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
