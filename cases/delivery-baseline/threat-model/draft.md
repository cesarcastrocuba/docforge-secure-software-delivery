---
title: "Threat Model: Checkout Delivery System"
subtitle: "Every path from a change to checkout production, and who could tamper with it"
doc_type: "threat-model"
system: "Checkout delivery system: source control, pipelines, runners, registries, secrets and deployment tools"
version: "1.1.0"
language: "en"
date: "2024-05-10"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Product security"
  reviewers:
    - "Platform engineering"
    - "Checkout engineering managers"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2024-02-16"
      author: "Product security"
      changes: "Baseline of the checkout delivery system after five weeks: paths to production, credentials, boundaries and threats"
    - version: "1.1.0"
      date: "2024-05-10"
      author: "Product security"
      changes: "Quick wins closed (console, scheduled job key); T-01 kept open after the credentials moved to the secrets manager but stayed long-lived; measure redefined; T-15 and T-16 from the platform team's session in March; T-17 on the deployment tool's cluster access; acceptance tied to the roadmap"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers the delivery system of Quillmere's checkout: about 40 repositories holding 60 deployable services and libraries, the cloud source control service, the pipelines and their hosted and self-hosted runners, the package and image registries, the pipeline secrets and the deployment tools that reach the managed Kubernetes clusters [@base-handbook-1-6]. Production itself is out of scope; this model asks who can change what runs there. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagram, keeping the threats that a plausible attacker could use against this system, with eight delivery threat classes as the checklist: unauthorized changes, compromised accounts and repositories, modified sources, compromised builds and runners, malicious dependencies, modified packages, compromised registries and stolen pipeline credentials [@base-handbook-1-2].

<!-- standards -->

The chief information security officer asked for the baseline after a competitor disclosed a breach through a stolen pipeline token, and gave six weeks without stopping delivery [@base-handbook-1-6]. Two product security engineers and one platform engineer for half their time mapped every path from a change to production and checked each against the four assurances: what we wrote, what we used, how we built it and what we shipped [@base-handbook-1-6]. Version 1.0 recorded what they found after five weeks. Version 1.1 records the first two months of fixes, why the most important threat stays open, and two threats that the platform team found in March when it went through the OWASP CI/CD risks: pull request builds that run with deployment secrets, and administrators on everyday accounts [@plat-handbook-15-1].

## Assets {#sec-assets}

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Checkout production | 1,500 orders per second at the sale peak [@base-handbook-1-6] | Managed Kubernetes |
| Pipeline identities | Can change production without review | Pipeline secrets; scheduled job host |
| Pipeline definitions | Decide which secrets a job gets and what it deploys | Workflow files in each repository |
| Built artefacts | What actually runs | Package and image registries |
| Registry push keys and image signing key | Decide which images enter the registries and which look genuine | Pipeline secrets |
| Delivery speed | About 120 deployments a week [@base-handbook-1-6] | The pipelines themselves |

: Assets {#tbl-assets}

## Attackers we design against {#sec-attackers}

- **An outside attacker with one stolen token or account**, the pattern of the competitor's breach.
- **A malicious package author** upstream, who never touches Quillmere's systems.
- **An insider with write access**, one of 46 engineers who can push to the checkout repositories [@base-handbook-1-2].

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows every route by which a change reached checkout production at the baseline. Four of them were not on any list before: the manual deployment script still used in incidents, a scheduled job with a long-lived cloud key, the deployment tool's administrator console and the workflow files any engineer could edit [@base-handbook-1-2]. Two routes reach production without the deployment tool: the incident script, and the pipelines and the scheduled job calling the cloud control plane with stored keys.

The diagram draws four zones: source control, the build platform, the delivery services and production with its cloud account. The delivery services hold the pipeline secrets, the registries and the deployment tool. Each boundary in @tbl-boundaries is a crossing into one of them. The first two cross into source control and the build platform. Public registry to build and one job to the next are crossings at or inside the build platform. Build to production crosses into the delivery services, where a registry key can push an image (T-06, T-11), and then into production. Pipeline to cloud crosses into production.

```diagram
type: dataflow
id: fig-dfd
orientation: portrait
title: Paths to checkout production at the baseline
elements:
  - {id: engineers, kind: external, label: Engineers with write access, at: [0, 0]}
  - {id: source, kind: process, label: 1. Source control, at: [0, 1]}
  - {id: public, kind: external, label: Public registries, at: [0, 2]}
  - {id: operators, kind: external, label: Operators, at: [1, 0]}
  - {id: pipeline, kind: process, label: 2. Pipelines, at: [1, 1]}
  - {id: runners, kind: process, label: 3. Shared runners, at: [1, 2]}
  - {id: secrets, kind: store, label: D1 Pipeline secrets, at: [2, 0]}
  - {id: deploy, kind: process, label: 4. Deployment tool, at: [2, 1]}
  - {id: registry, kind: store, label: D2 Package and image registries, at: [2, 2]}
  - {id: script, kind: process, label: 5. Incident script, at: [3, 0]}
  - {id: production, kind: external, label: Checkout production, at: [3, 1]}
  - {id: cloud, kind: external, label: Cloud control plane, at: [3, 2]}
  - {id: jobkey, kind: store, label: D3 Job host key, at: [4, 0]}
  - {id: job, kind: process, label: 6. Scheduled job, at: [4, 1]}
boundaries:
  - {id: scm, label: Source control, contains: [source]}
  - {id: build, label: Build platform, contains: [pipeline, runners]}
  - {id: delivery, label: Delivery services, contains: [secrets, deploy, registry]}
  - {id: prod, label: "Production and cloud account", contains: [production, cloud]}
relations:
  - {from: engineers, to: source, label: "code, workflow files"}
  - {from: source, to: pipeline, label: "code, pipeline definition"}
  - {from: secrets, to: pipeline, label: "long-lived keys"}
  - {from: pipeline, to: runners, label: jobs}
  - {from: public, to: runners, label: dependencies}
  - {from: runners, to: registry, label: "images, registry key"}
  - {from: pipeline, to: deploy, label: deploy request}
  - {from: registry, to: deploy, label: image}
  - {from: deploy, to: production, label: manifests}
  - {from: pipeline, to: cloud, label: "cloud API, stored key"}
  - {from: operators, to: deploy, label: admin console}
  - {from: operators, to: script, label: incident changes}
  - {from: script, to: production, label: direct changes}
  - {from: jobkey, to: job, label: "long-lived key"}
  - {from: job, to: cloud, label: cloud API}
```

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | Crossed by | What must hold | At the baseline |
| :--- | :--- | :--- | :--- |
| Contributor to main branch | Merges | Review and status checks | 27 of 40 repositories [@base-handbook-1-6] |
| Workflow file to pipeline | Pipeline definitions | Changes reviewed by the platform owner | Editable by every engineer with write access [@base-handbook-1-6] |
| Public registry to build | Dependencies | A policy decides what may be used | A wiki page [@base-handbook-1-6] |
| One job to the next | Runner state | Nothing survives a job | Three shared runners keep state [@base-handbook-1-6] |
| Build to production | Images | Provenance verified at admission | No SBOM or provenance [@base-handbook-1-6] |
| Pipeline to cloud | Credentials | Short-lived, scoped per repository, branch and environment | 14 long-lived keys [@base-handbook-1-6] |

: Trust boundaries and their state at the baseline {#tbl-boundaries}

A boundary is only as strong as the weakest route across it. Branch protection on application code does not help if the workflow file that decides which secrets a job receives can be changed without the same review [@base-handbook-1-2].

# Threats {#sec-threats}

Three threats are rated high in both likelihood and impact. T-01 is the competitor's breach and T-02 the route around every review the retailer already had; the plan addresses both first. T-05 comes later because it needs a registry product and a policy that teams can live with; until then its risk is accepted. T-08 and T-10 were closed as quick wins in the first weeks, because closing them needed no change to how teams deliver.

<!-- threat-table -->

<!-- risk-matrix -->

## How an attacker would change what runs in checkout {#sec-attack-tree}

Two trees put the open high-impact threats together from the attacker's side: @fig-attack-tree-people goes through the source and the people with access to it, @fig-attack-tree through the pipeline and the build. Any one leaf is enough, and each names the control the plan puts in its way.

```diagram
type: attack-tree
id: fig-attack-tree-people
title: "Change what runs in checkout production: source and people"
alt: "Attack tree. An attacker changes what runs in checkout production through the source or through privileged access. Changing the source: pushing to an unprotected repository, answered by protection on all 40; or taking over an engineer's account, answered by phishing-resistant sign-in. Using privileged access: the incident script, answered by break-glass access; or a phished platform administrator, answered by separate accounts with hardware keys."
nodes:
  - {id: goal, label: "Change what runs in checkout production"}
  - {id: change, label: "Change the source", parent: goal}
  - {id: privileged, label: "Use privileged access", parent: goal}
  - {id: unprotected, label: "Push to an unprotected repository", parent: change, feasibility: medium, mitigations: ["Protection on all 40"]}
  - {id: account, label: "Take over an engineer's account", parent: change, feasibility: medium, mitigations: ["Phishing-resistant sign-in"]}
  - {id: script, label: "Use the incident script", parent: privileged, feasibility: medium, mitigations: ["Break-glass access"]}
  - {id: admin, label: "Phish a platform administrator", parent: privileged, feasibility: medium, mitigations: ["Separate accounts, hardware keys"]}
```

Feasibility is rated as the baseline found the system. Editing a workflow file needs only one engineer's account; using a pipeline key needs the key, which a workflow edit can print, or a copy taken from a runner. The admin console and the scheduled job key are in neither tree because they were closed in the first weeks. A modified image (T-06) needs a registry key, which is a pipeline secret, so it starts from the leaves that reach one; an old copy of such a key (T-11) opens the same route. T-07 and T-12 hide what an attacker did and T-14 stops deployments, so none of the three changes what runs.

```diagram
type: attack-tree
id: fig-attack-tree
title: "Change what runs in checkout production: pipeline and build"
alt: "Attack tree. An attacker changes what runs in checkout production through the pipeline or the build. Acting as the pipeline: using a stolen pipeline key, answered by federation; editing a workflow file, answered by workflow ownership; or reading deployment secrets from a pull request build, answered by untrusted runners without secrets. Tampering with the build: poisoning a shared runner, answered by ephemeral runners; or publishing a malicious package version, answered by the curated registry."
nodes:
  - {id: goal, label: "Change what runs in checkout production"}
  - {id: identity, label: "Act as the pipeline", parent: goal}
  - {id: build, label: "Tamper with the build", parent: goal}
  - {id: key, label: "Use a stolen pipeline key", parent: identity, feasibility: high, mitigations: ["Federation"]}
  - {id: workflow, label: "Edit a workflow file", parent: identity, feasibility: high, mitigations: ["Workflow ownership"]}
  - {id: prbuild, label: "Read secrets from a pull request build", parent: identity, feasibility: medium, mitigations: ["Untrusted runners, no secrets"]}
  - {id: runner, label: "Poison a shared runner", parent: build, feasibility: medium, mitigations: ["Ephemeral runners"]}
  - {id: package, label: "Publish a malicious package version", parent: build, feasibility: high, mitigations: ["Curated registry"]}
```

# Mitigations {#sec-mitigations}

| Control | Threats | Owner | Plan |
| :--- | :--- | :--- | :--- |
| Console behind single sign-on, MFA and the privileged access path | T-08 | Platform engineering | Quick win, done in March |
| Scheduled job on a workload identity; its key revoked | T-10 | Platform engineering | Quick win, done in March |
| Federation for all pipeline identities | T-01, T-12 | Platform engineering | First |
| Ephemeral runners, with a second hosted pool | T-04, T-14 | Platform engineering | First |
| Untrusted runner group without secrets for pull request builds | T-15 | Platform engineering | First |
| Separate privileged accounts with hardware keys for administrators | T-16 | Platform engineering | First |
| Phishing-resistant MFA for source control | T-13 | Platform engineering | First |
| Branch and workflow protection on all repositories | T-02, T-03 | Platform engineering | Second |
| Break-glass for the incident script | T-09 | Platform engineering | Second |
| Responsibility matrix and key rotation | T-11 | Head of platform engineering | Second |
| Curated registry and dependency policy as code | T-05 | Platform engineering | Third |
| SBOM and provenance, verified at admission in every production namespace, with exemptions that expire | T-06, T-07, T-17 | Platform engineering | Third |

: Controls, the threats they answer and the order of the plan {#tbl-controls}

Quick wins come first because they close a high-impact route without changing how teams deliver. The rest of the order ranks the gaps by threat class: stolen pipeline credentials and editable pipeline definitions first [@base-handbook-1-6]. Consumption of malicious dependencies comes before publication, because the retailer consumes far more open-source packages than it publishes [@base-handbook-1-2]. The plan takes 12 months and about 0.6 million euros, mostly platform engineering time [@base-handbook-1-6].

The table ranks what matters most; it is not a calendar. The platform team's migration plan of 22 March sets the calendar in waves from April to September 2024. It starts with the administrator accounts and protects branches in May and June, before runners in July and credentials in August. The reason is technical: a federated role trusts a protected branch, so the branch must be protected before the role exists [@base-assumptions].

## What two months showed {#sec-two-months}

By April, all 14 credentials had moved from pipeline secrets to the cloud secrets manager, and the measure "long-lived credentials in pipelines" read zero [@base-handbook-1-6]. A follow-up review found that the pipelines read the same long-lived credentials from the secrets manager at the start of each job: an attacker able to run a job could still obtain them. The measure had counted where credentials were stored, not whether they were long-lived [@base-handbook-1-6].

Version 1.1 therefore keeps T-01 open and redefines its measure as "pipeline identities without a short-lived federated credential", which resets the count to 14 [@base-handbook-1-6]. Federation is planned to finish in the third quarter of 2024 [@base-assumptions]. Two rules follow for every other measure in this document: it counts the property that reduces the risk, and someone checks it against the systems before it is reported.

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01 | Low after federation; high until then | A federated credential can still be misused within its scope and lifetime | Head of platform engineering |
| T-13 | Medium | A taken-over account of a code owner can still approve a change | Platform engineering |
| T-02 | Medium | Code owners review workflow changes, but a platform engineer's account becomes the target | Head of platform engineering |
| T-05 | Medium | A policy reduces but does not remove malicious versions published upstream | Product security |
| T-06 | Medium | Provenance proves where an image was built, not that its source was safe | Platform engineering |
| T-09 | Medium | A break-glass path must exist for incidents | Head of platform engineering |
| T-16 | Medium | An administrator can still change every setting; hardware keys and the audit log limit misuse, they do not prevent it | Head of platform engineering |
| T-17 | Medium | An exemption from admission can still let an image run until it expires or its alert is handled | Platform engineering |

: Residual risk {#tbl-residual}

Until federation finishes, T-01 stays high; the chief information security officer accepted that interim risk until 30 September 2024. The remaining residual risks are accepted until the security roadmap, due in June, dates each mitigation; the acceptance is then reviewed at each phase gate. Four measures are reported monthly: pipeline identities without a short-lived federated credential, repositories with branch and workflow protection (27 of 40), production artefacts with provenance (none) and the median time to fix a critical dependency vulnerability in production (31 days) [@base-handbook-1-6].

# Assumptions {#sec-assumptions}

- The cloud source control service and the managed Kubernetes platform are as secure as their providers state; this model does not assess them.
- Engineers' workstations are managed devices under the endpoint controls of the security architecture cases.
- The shared service template, which already enforces authentication and structured logging in every service, stays the default for new services [@base-handbook-1-6].

The team rated likelihood and impact in the review session of each version, from what the baseline found and not from incident statistics, of which the retailer has none for its delivery system [@base-assumptions].

# Validation {#sec-validation}

Each path in the diagram was walked with a platform engineer, from a commit or a console to a running pod, and each credential was traced to what it could do in the cloud. The four routes that were not on any list were found this way, not by a scanner [@base-handbook-1-2]. The threats marked mitigated were tested in March: a sign-in to the console from the office network without the privileged access path was refused, and a call with the scheduled job's old key was rejected by the cloud [@base-assumptions]. The model is reviewed when a path is added or removed, and at each phase gate of the roadmap.
