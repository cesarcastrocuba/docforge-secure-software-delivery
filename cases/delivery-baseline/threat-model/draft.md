# Threat Model: Checkout Delivery System

*Every path from a change to checkout production, and who could tamper with it*

2024-05-10
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers the delivery system of Quillmere's checkout: about 40 repositories holding 60 deployable services and libraries, the cloud source control service, the pipelines and their hosted and self-hosted runners, the package and image registries, the pipeline secrets and the deployment tools that reach the managed Kubernetes clusters [1]. Production itself is out of scope; this model asks who can change what runs there. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagram, keeping the threats that a plausible attacker could use against this system, with the delivery threat classes of the handbook as the checklist: unauthorized changes, compromised accounts and repositories, modified sources, compromised builds and runners, malicious dependencies, modified packages, compromised registries and stolen pipeline credentials [2].

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The chief information security officer asked for the baseline after a competitor disclosed a breach through a stolen pipeline token, and gave six weeks without stopping delivery [1]. Two product security engineers and one platform engineer for half their time mapped every path from a change to production and checked each against the four assurances: what we wrote, what we used, how we built it and what we shipped [1]. Version 1.0 recorded what they found after five weeks. Version 1.1 records the first two months of fixes and why the most important threat stays open.

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Checkout production | 1,500 orders per second at the sale peak [1] | Managed Kubernetes |
| Pipeline identities | Can change production without review | Pipeline secrets; scheduled job host |
| Pipeline definitions | Decide which secrets a job gets and what it deploys | Workflow files in each repository |
| Built artefacts | What actually runs | Package and image registries |
| Registry push keys | Decide which images enter the registries | Pipeline secrets |
| Delivery speed | About 120 deployments a week [1] | The pipelines themselves |

<a id="sec-attackers"></a>

## Attackers we design against

- **An outside attacker with one stolen token or account**, the pattern of the competitor's breach.
- **A malicious package author** upstream, who never touches Quillmere's systems.
- **An insider with write access**, one of 46 engineers who can push to the checkout repositories [2].

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows every route by which a change reached checkout production at the baseline. Four of them were not on any list before: the manual deployment script still used in incidents, a scheduled job with a long-lived cloud key, the deployment tool's administrator console and the workflow files any engineer could edit [2]. Two routes reach production without the deployment tool: the incident script, and the pipelines and the scheduled job calling the cloud control plane with stored keys.

The diagram draws three zones: source control, the build platform and production with its cloud account. Each boundary in [Table 2](#tbl-boundaries) is a crossing into one of them. The first two cross into source control and the build platform. Public registry to build and one job to the next are crossings at or inside the build platform. Build to production and pipeline to cloud cross into production.

<a id="fig-dfd"></a>

![Elements: Engineers with write access (external), 1. Source control (process), Public registries (external), D1 Pipeline secrets (store), 2. Pipelines (process), 3. Shared runners (process), Operators (external), 4. Deployment tool (process), D2 Package and image registries (store), 5. Incident script (process), Checkout production (external), Cloud control plane (external), D3 Job host key (store), 6. Scheduled job (process). Boundaries: Source control, Build platform, Production and cloud account. Relations: code, workflow files; code, pipeline definition; long-lived keys; jobs; dependencies; images, registry key; deploy request; image; manifests; cloud API, stored key; admin console; incident changes; direct changes; long-lived key; cloud API.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Paths to checkout production at the baseline

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Trust boundaries and their state at the baseline

| Boundary | Crossed by | What must hold | At the baseline |
| :--- | :--- | :--- | :--- |
| Contributor to main branch | Merges | Review and status checks | 27 of 40 repositories [1] |
| Workflow file to pipeline | Pipeline definitions | Changes reviewed by the platform owner | Editable by every engineer with write access [1] |
| Public registry to build | Dependencies | A policy decides what may be used | A wiki page [1] |
| One job to the next | Runner state | Nothing survives a job | Three shared runners keep state [1] |
| Build to production | Images | Provenance verified at admission | No SBOM or provenance [1] |
| Pipeline to cloud | Credentials | Short-lived, scoped per repository, branch and environment | 14 long-lived keys [1] |

A boundary is only as strong as the weakest route across it. Branch protection on application code protects nothing if the workflow file that decides which secrets a job receives can be changed without the same review [2].

<a id="sec-threats"></a>

# Threats

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | pipeline | S | A stolen long-lived cloud credential from a pipeline secret lets an attacker act as the pipeline in the cloud and change production without any review | High | High | High | Federation between the pipeline platform and the cloud: each job gets a short-lived credential scoped to its repository branch and environment; the 14 stored keys retired | Open | Low |
| T-02 | source | T | An engineer or a stolen account edits a workflow file to change which secrets a job receives or what it deploys | High | High | High | Workflow files owned by the platform team through code owners; changes to them need a platform review; pipeline definitions read from the protected branch only | Open | Medium |
| T-03 | source | T | A change is merged without review in one of the 13 repositories without branch protection | Medium | High | High | Branch protection with required review and status checks on all 40 repositories enforced by an organization rule rather than per repository | Open | Low |
| T-04 | runners | T | A job from one repository leaves files or processes on a shared self-hosted runner that alter the next job's build | Medium | High | High | Ephemeral runners created per job and destroyed after it; self-hosted runners only where hosted ones cannot work and never shared across repositories | Open | Low |
| T-05 | public | T | A malicious or vulnerable package version is pulled from a public registry into the build; in the storefront it could skim card data from the payment page | High | High | High | Curated internal registry that proxies public registries with a policy and holds new versions back; dependency policy as code instead of a wiki page | Open | Medium |
| T-06 | registry | T | A modified image is pushed to the registry with a registry key and deployed because nothing checks where it was built | Medium | High | High | Provenance generated by the build platform and signed with keys that no user-defined build step can read (SLSA Build Level 3); verification at admission to the cluster | Open | Medium |
| T-07 | registry | R | After an incident nobody can say which dependencies or which build produced what runs in production | High | Medium | High | SBOM for every production image; provenance links the image to its source commit and build | Open | Low |
| T-08 | deploy | E | The deployment tool's administrator console reachable from the office network lets anyone with its password deploy anything | Medium | High | High | Console behind single sign-on with multi-factor authentication and reachable only through the privileged access path; local admin account disabled | Mitigated | Low |
| T-09 | script | E | The manual deployment script used during incidents changes production with no review and no record | Medium | High | High | Break-glass procedure with a named approver; script replaced by a pipeline job with an emergency approval; every use reviewed afterwards | Open | Medium |
| T-10 | job | S | The scheduled job's long-lived cloud key is copied from its host and used elsewhere | Medium | High | High | The job runs as a workload identity with a short-lived credential; the key is revoked | Mitigated | Low |
| T-13 | engineers | S | An engineer's source control account is taken over by phishing or a stolen session and used to push or approve changes | Medium | High | High | Phishing-resistant multi-factor authentication for source control; approvals by code owners other than the author; sign-in alerts | Open | Medium |
| T-11 | secrets | I | Registry push keys are never rotated because nobody owns them | Medium | Medium | Medium | Responsibility matrix gives the registries and their keys to the platform team; rotation and expiry monitored until federated pushes replace the keys | Open | Low |
| T-12 | pipeline | R | Actions taken with pipeline identities in the cloud cannot be traced to the repository and job that took them | Medium | Medium | Medium | Federated credentials carry repository branch and job in their claims; cloud audit logs kept and sent to security monitoring | Open | Low |
| T-14 | pipeline | D | A runner or pipeline outage blocks a fix to checkout during the annual sale | Low | High | Medium | Hosted runners as the default with a second runner pool; a tested emergency deployment job with break-glass approval | Open | Low |

<a id="tbl-risk-matrix"></a>**Table 4.** Likelihood x impact matrix

| Likelihood \ Impact | Low | Medium | High |
| :--- | :--- | :--- | :--- |
| High | — | T-07 | T-01, T-02, T-05 |
| Medium | — | T-11, T-12 | T-03, T-04, T-06, T-08, T-09, T-10, T-13 |
| Low | — | — | T-14 |

Three threats are rated high in both likelihood and impact. T-01 is the competitor's breach and T-02 the route around every review the retailer already had; the plan addresses both first. T-05 comes later because it needs a registry product and a policy that teams can live with, and its acceptance is the longest. T-08 and T-10 were closed as quick wins in the first weeks, because closing them needed no change to how teams deliver.

<a id="sec-attack-tree"></a>

## How an attacker would change what runs in checkout

[Figure 2](#fig-attack-tree) puts the threats together from the attacker's side: any one leaf is enough. Each leaf names the control the plan puts in its way.

<a id="fig-attack-tree"></a>

![Attack tree. An attacker changes what runs in checkout production by acting as the pipeline: using a pipeline key, answered by federation, or editing a workflow file, answered by workflow ownership; by changing the source: pushing to an unprotected repository, answered by protection on all repositories; by tampering with the build: poisoning a shared runner, answered by ephemeral runners, or publishing a malicious package version, answered by the curated registry; or by using the incident script, answered by break-glass access.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Change what runs in checkout production

Feasibility is rated as the baseline found the system. Editing a workflow file needs only one engineer's account; using a pipeline key needs the key, which a workflow edit can print, or a copy taken from a runner. The admin console and the scheduled job key are not in the tree because they were closed in the first weeks. A modified image (T-06) needs a registry key, which is a pipeline secret, so it starts from the leaves that reach one.

<a id="sec-mitigations"></a>

# Mitigations

<a id="tbl-controls"></a>**Table 5.** Controls, the threats they answer and the order of the plan

| Control | Threats | Owner | Plan |
| :--- | :--- | :--- | :--- |
| Console behind single sign-on, MFA and the privileged access path | T-08 | Platform engineering | Quick win, done in March |
| Scheduled job on a workload identity; its key revoked | T-10 | Platform engineering | Quick win, done in March |
| Federation for all pipeline identities | T-01, T-12 | Platform engineering | First |
| Ephemeral runners, with a second hosted pool | T-04, T-14 | Platform engineering | First |
| Phishing-resistant MFA for source control | T-13 | Platform engineering | First |
| Branch and workflow protection on all repositories | T-02, T-03 | Platform engineering | Second |
| Break-glass for the incident script | T-09 | Platform engineering | Second |
| Responsibility matrix and key rotation | T-11 | Head of platform engineering | Second |
| Curated registry and dependency policy as code | T-05 | Platform engineering | Third |
| SBOM and provenance, verified at admission | T-06, T-07 | Platform engineering | Third |

Quick wins come first because they close a high-impact route without changing how teams deliver. The rest of the order ranks the gaps by the threat classes of the handbook: stolen pipeline credentials and editable pipeline definitions first [1]. Consumption of malicious dependencies comes before publication, because the retailer consumes far more open-source packages than it publishes [2]. The plan takes 12 months and about 0.6 million euros, mostly platform engineering time [1].

<a id="sec-two-months"></a>

## What two months showed

By April, all 14 credentials had moved from pipeline secrets to the cloud secrets manager, and the measure "long-lived credentials in pipelines" read zero [1]. A follow-up review found that the pipelines read the same long-lived credentials from the secrets manager at the start of each job: an attacker able to run a job could still obtain them. The measure had counted where credentials were stored, not whether they were long-lived [1].

Version 1.1 therefore keeps T-01 open and redefines its measure as "pipeline identities without a short-lived federated credential", which resets the count to 14 [1]. Federation is planned to finish in the third quarter of 2024 [3].

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 6.** Residual risk

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01 | Low after federation; high until then | A federated credential can still be misused within its scope and lifetime | Head of platform engineering |
| T-13 | Medium | A taken-over account of a code owner can still approve a change | Platform engineering |
| T-02 | Medium | Code owners review workflow changes, but a platform engineer's account becomes the target | Head of platform engineering |
| T-05 | Medium | A policy reduces but does not remove malicious versions published upstream | Product security |
| T-06 | Medium | Provenance proves where an image was built, not that its source was safe | Platform engineering |
| T-09 | Medium | A break-glass path must exist for incidents | Head of platform engineering |

Until federation finishes, T-01 stays high; the chief information security officer accepted that interim risk until 30 September 2024. The remaining residual risks are accepted until the security roadmap, due in June, dates each mitigation; the acceptance is then reviewed at each phase gate. Four measures are reported monthly: pipeline identities without a short-lived federated credential, repositories with branch and workflow protection (27 of 40), production artefacts with provenance (none) and the median time to fix a critical dependency vulnerability in production (31 days) [1].

<a id="sec-assumptions"></a>

# Assumptions

- The cloud source control service and the managed Kubernetes platform are as secure as their providers state; this model does not assess them.
- Engineers' workstations are managed devices under the endpoint controls of the security architecture cases.
- The shared service template, which already enforces authentication and structured logging in every service, stays the default for new services [1].

Dates and the ratings of the threat list are the case's own [3].

<a id="sec-validation"></a>

# Validation

Each path in the diagram was walked with a platform engineer, from a commit or a console to a running pod, and each credential was traced to what it could do in the cloud. The four routes that were not on any list were found this way, not by a scanner [2]. The model is reviewed when a path is added or removed, and each monthly measure is checked against the threat it is meant to show.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 1.6: Baseline of the checkout delivery system*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.0.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 1.2: The delivery system as an attack surface*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.0.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
3. DocForge secure software delivery examples (2026). *Delivery baseline case: illustrative assumptions (cases/delivery-baseline/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/delivery-baseline/assumptions.yaml
