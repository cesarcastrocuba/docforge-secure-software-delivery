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
      changes: "T-01 kept open after the credentials moved to the secrets manager but stayed long-lived; measure redefined"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers the delivery system of Quillmere's checkout: about 40 repositories holding 60 deployable services and libraries, the cloud source control service, the pipelines and their hosted and self-hosted runners, the package and image registries, the pipeline secrets and the deployment tools that reach the managed Kubernetes clusters [@base-handbook-1-6]. Production itself is out of scope; this model asks who can change what runs there. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagram, with the delivery threat classes of the handbook as the checklist: unauthorized changes, compromised accounts and repositories, modified sources, compromised builds and runners, malicious dependencies, modified packages, compromised registries and stolen pipeline credentials [@base-handbook-1-2].

<!-- standards -->

The chief information security officer asked for the baseline after a competitor disclosed a breach through a stolen pipeline token, and gave six weeks without stopping delivery [@base-handbook-1-6]. Two product security engineers and one platform engineer for half their time mapped every path from a change to production and checked each against the four assurances: what we wrote, what we used, how we built it and what we shipped [@base-handbook-1-6]. Version 1.0 recorded what they found after five weeks. Version 1.1 records the first two months of fixes and why the most important threat stays open.

## Assets {#sec-assets}

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Checkout production | 1,500 orders per second at the sale peak [@base-handbook-1-6] | Managed Kubernetes |
| Pipeline identities | Can change production without review | Pipeline secrets; scheduled job host |
| Pipeline definitions | Decide which secrets a job gets and what it deploys | Workflow files in each repository |
| Built artefacts | What actually runs | Package and image registries |
| Signing and registry keys | Vouch for artefacts | Pipeline secrets |
| Delivery speed | About 120 deployments a week [@base-handbook-1-6] | The pipelines themselves |

: Assets {#tbl-assets}

## Attackers we design against {#sec-attackers}

- **An outside attacker with one stolen token or account**, the pattern of the competitor's breach.
- **A malicious package author** upstream, who never touches Quillmere's systems.
- **An insider with write access**, one of 46 engineers who can push to the checkout repositories [@base-handbook-1-2].

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows every route by which a change reached checkout production at the baseline. Four of them were not on any list before: the manual deployment script still used in incidents, a scheduled job with a long-lived cloud key, the deployment tool's administrator console and the workflow files any engineer could edit [@base-handbook-1-2]. The boundary marks the build platform, where code becomes an artefact. The incident script stands for both routes that bypass the pipelines: the script itself and the scheduled job that holds its own long-lived cloud key.

```diagram
type: dataflow
id: fig-dfd
orientation: portrait
title: Paths to checkout production at the baseline
elements:
  - {id: engineers, kind: external, label: Engineers with write access, at: [0, 0]}
  - {id: source, kind: process, label: 1. Source control, at: [0, 1]}
  - {id: public, kind: external, label: Public registries, at: [0, 2]}
  - {id: secrets, kind: store, label: D1 Pipeline secrets, at: [1, 0]}
  - {id: pipeline, kind: process, label: 2. Pipelines, at: [1, 1]}
  - {id: runners, kind: process, label: 3. Shared runners, at: [1, 2]}
  - {id: script, kind: process, label: 5. Incident script, at: [3, 0]}
  - {id: deploy, kind: process, label: 4. Deployment tool, at: [2, 1]}
  - {id: registry, kind: store, label: D2 Package and image registries, at: [2, 2]}
  - {id: operators, kind: external, label: Operators, at: [2, 0]}
  - {id: production, kind: external, label: Checkout production, at: [3, 1]}
boundaries:
  - {id: build, label: Build platform, contains: [pipeline, runners]}
relations:
  - {from: engineers, to: source, label: "code, workflow files"}
  - {from: source, to: pipeline, label: "code, pipeline definition"}
  - {from: secrets, to: pipeline, label: long-lived cloud keys}
  - {from: pipeline, to: runners, label: jobs}
  - {from: public, to: runners, label: dependencies}
  - {from: runners, to: registry, label: images}
  - {from: pipeline, to: deploy, label: deploy request}
  - {from: registry, to: deploy, label: image}
  - {from: deploy, to: production, label: manifests}
  - {from: operators, to: deploy, label: admin console}
  - {from: operators, to: script, label: incident changes}
  - {from: script, to: production, label: direct changes}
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

A boundary is only as strong as the weakest route across it. Branch protection on application code protects nothing if the workflow file that decides which secrets a job receives can be changed without the same review [@base-handbook-1-2].

# Threats {#sec-threats}

<!-- threat-table -->

<!-- risk-matrix -->

The two threats rated high after mitigation are the ones the plan addresses first. T-01 is the competitor's breach; T-02 is the route around every review the retailer already had.

## How an attacker would change what runs in checkout {#sec-attack-tree}

@fig-attack-tree puts the threats together from the attacker's side: any one leaf is enough. Each leaf names the control the plan puts in its way.

```diagram
type: attack-tree
id: fig-attack-tree
title: "Change what runs in checkout production"
alt: "Attack tree. An attacker changes what runs in checkout production by using a pipeline key, answered by federation; by editing a workflow file, answered by workflow ownership; by poisoning a shared runner, answered by ephemeral runners; by publishing a malicious package version, answered by the curated registry; by pushing to an unprotected repository, answered by protection on all repositories; or by using the admin console or the incident script, answered by break-glass access."
nodes:
  - {id: goal, label: "Change what runs in checkout production"}
  - {id: identity, label: "Act as the pipeline", parent: goal}
  - {id: build, label: "Tamper with the build", parent: goal}
  - {id: key, label: "Use a stolen pipeline key", parent: identity, feasibility: high, mitigations: ["Federation"]}
  - {id: workflow, label: "Edit a workflow file", parent: identity, feasibility: high, mitigations: ["Workflow ownership"]}
  - {id: runner, label: "Poison a shared runner", parent: build, feasibility: medium, mitigations: ["Ephemeral runners"]}
  - {id: package, label: "Publish a malicious package version", parent: build, feasibility: medium, mitigations: ["Curated registry"]}
  - {id: unprotected, label: "Push to an unprotected repository", parent: build, feasibility: medium, mitigations: ["Protection on all 40"]}
  - {id: console, label: "Use the admin console or incident script", parent: goal, feasibility: medium, mitigations: ["Break-glass access"]}
```

Feasibility is rated as the baseline found the system. The two high leaves need nothing more than what one engineer's laptop already holds.

# Mitigations {#sec-mitigations}

| Control | Threats | Owner | Plan |
| :--- | :--- | :--- | :--- |
| Federation for all pipeline identities | T-01, T-10, T-12 | Platform engineering | First |
| Ephemeral runners | T-04 | Platform engineering | First |
| Branch and workflow protection on all repositories | T-02, T-03 | Platform engineering | Second |
| Break-glass for the console and the incident script | T-08, T-09 | Platform engineering | Second |
| Curated registry and dependency policy as code | T-05 | Product security | Third |
| SBOM and provenance, verified at admission | T-06, T-07 | Platform engineering | Third |
| Responsibility matrix and key rotation | T-11 | Head of platform engineering | Second |

: Controls, the threats they answer and the order of the plan {#tbl-controls}

The order follows the handbook's ranking of threat classes for a retailer that consumes far more open-source packages than it publishes: stolen pipeline credentials and editable pipeline definitions first, consumption of malicious dependencies before publication of its own [@base-handbook-1-2]. The plan takes 12 months and about 0.6 million euros, mostly platform engineering time [@base-handbook-1-6].

## What two months showed {#sec-two-months}

By April, all 14 credentials had moved from pipeline secrets to the cloud secrets manager, and the measure "long-lived credentials in pipelines" read zero [@base-handbook-1-6]. A follow-up review found that the pipelines read the same long-lived credentials from the secrets manager at the start of each job: an attacker able to run a job could still obtain them. The measure had counted where credentials were stored, not whether they were long-lived [@base-handbook-1-6].

Version 1.1 therefore keeps T-01 open and redefines its measure as "pipeline identities without a short-lived federated credential", which resets the count to 14 [@base-handbook-1-6]. Federation is planned to finish in the third quarter of 2024 [@base-assumptions].

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01 | High until federation | Every stored key is still a path to production | Head of platform engineering |
| T-02 | Medium | Code owners review workflow changes, but a platform engineer's account becomes the target | Head of platform engineering |
| T-05 | Medium | A policy reduces but does not remove malicious versions published upstream | Product security |
| T-06 | Medium | Provenance proves where an image was built, not that its source was safe | Platform engineering |
| T-09 | Medium | A break-glass path must exist for incidents | Head of platform engineering |

: Residual risk {#tbl-residual}

The chief information security officer accepted these residual risks for the plan's 12 months, with the four measures reported monthly: pipeline identities without a short-lived federated credential, repositories with branch and workflow protection (27 of 40), production artefacts with provenance (none) and the median time to fix a critical dependency vulnerability in production (31 days) [@base-handbook-1-6].

# Assumptions {#sec-assumptions}

- The cloud source control service and the managed Kubernetes platform are as secure as their providers state; this model does not assess them.
- Engineers' workstations are managed devices under the endpoint controls of the security architecture cases.
- The shared service template, which already enforces authentication and structured logging in every service, stays the default for new services [@base-handbook-1-6].

Dates and the ratings of the threat list are the case's own [@base-assumptions].

# Validation {#sec-validation}

Each path in the diagram was walked with a platform engineer, from a commit or a console to a running pod, and each credential was traced to what it could do in the cloud. The four routes that were not on any list were found this way, not by a scanner [@base-handbook-1-2]. The model is reviewed when a path is added or removed, and each monthly measure is checked against the threat it is meant to show.
