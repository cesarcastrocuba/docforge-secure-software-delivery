---
title: "Migration Plan: The Delivery Platform to Tier 0"
subtitle: "Hardening the shared build and deployment platform of checkout in five waves, without stopping 120 deployments a week"
doc_type: "migration-plan"
program: "Secure delivery programme: platform hardening"
version: "1.2.0"
status: "Approved"
owner: "Head of platform engineering"
start: "2024-04-01"
end: "2024-09-30"
language: "en"
date: "2025-01-24"
diagram_style: "outline"
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Head of platform engineering"
  reviewers:
    - "Product security"
    - "Security operations"
    - "Engineering managers of the checkout product line"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2024-03-22"
      author: "Head of platform engineering"
      changes: "Baseline, target, five waves ordered by risk, cutover and rollback per wave"
    - version: "1.1.0"
      date: "2024-10-11"
      author: "Head of platform engineering"
      changes: "Waves 1 to 5 accepted with one exception until 15 November: three credentials of the legacy image registry; shared runners and the other 11 long-lived cloud credentials decommissioned"
    - version: "1.2.0"
      date: "2025-01-24"
      author: "Head of platform engineering"
      changes: "Exception closed: the last three credentials revoked on 14 November. After the gift card repository import: rulesets target all repositories by default, imports join the platform change process, a near-real-time detection replaces reliance on the weekly check"
---

# Context and Scope {#sec-context_and_scope}

The source control and CI/CD platform of checkout holds the keys to deploy and sign every service. It was run as a developer tool. The delivery baseline found long-lived cloud credentials in pipelines, shared runners that kept state between jobs, workflow files that every engineer with write access could change, and branch protection on 27 of 40 repositories [@plat-handbook-1-6]. The platform team's threat model with the OWASP CI/CD risks added two findings: pull requests from branches of the same repository ran with deployment secrets, and platform administrators used their everyday accounts [@plat-handbook-15-1].

This plan moves the platform to tier 0, alongside the identity provider and secrets management: separate privileged administration, reviewed configuration changes, and monitoring by security operations [@plat-handbook-15-1]. It hardens the existing platform in place rather than migrating to a new one, because a new platform would disrupt delivery for months, and fixing repository by repository would leave shared runners and platform settings untouched [@plat-handbook-15-6]. The baseline's own 12-month plan had put federation and ephemeral runners first [@plat-handbook-1-6]; the platform team reordered the work by what one stolen account could change fastest, and this plan follows that order [@plat-handbook-15-6].

In scope are the 40 checkout repositories, the runners, the platform's administration and audit, pipeline credentials and secrets. Out of scope are the cloud landing zone, which has its own owner, build provenance, which a trusted build template will add later in the delivery programme, and the replacement of the legacy image registry, which the programme's roadmap plans as its own work package [@plat-assumptions].

<!-- standards -->

The workloads here are platform components, not applications. The strategy column borrows the 7 Rs to say what happens to each component: *replatform* keeps the component's job but moves it onto a hardened setting (new accounts, rulesets, runner groups, a secrets manager), *refactor* changes the component itself (the job token and the templates), and *retire* removes it. No component is rehosted, relocated, repurchased or retained as it is.

# Baseline {#sec-baseline}

@fig-baseline shows the platform at the start. Builds run on a mix of hosted runners and three self-hosted runners shared across repositories, which keep state between jobs [@plat-handbook-1-6]. Either kind runs pull request builds and main branch deployments alike, with the same secrets, including 14 long-lived cloud credentials [@plat-handbook-1-6]. Administrators work from their everyday accounts. The platform's audit log stays in the platform.

```diagram
type: c4-container
id: fig-baseline
title: "Baseline: one trust zone for every build"
alt: "Developers push to the source control platform, where 13 of the 40 repositories have no branch protection and any engineer with write access can change workflow files. Pull request builds and main branch deployments run on hosted runners and on three shared self-hosted runners, which keep state between jobs; every job can read the pipeline secrets, including 14 long-lived cloud credentials used to deploy to the production cloud accounts. Platform administrators use their everyday accounts. The platform audit log is not sent to security operations."
legend: auto
orientation: landscape
contrast: aa
spacing: auto
elements:
  - {id: dev, kind: person, label: "Engineers", description: "Write access to 40 repositories", at: [0, 0]}
  - {id: scm, kind: container, label: "Source control", technology: "27 of 40 protected", description: "Workflow files editable by all", at: [0, 1]}
  - {id: admin, kind: person, label: "Platform administrators", description: "Everyday accounts", at: [0, 2]}
  - {id: runners, kind: container, label: "Runners", technology: "Hosted + 3 shared self-hosted", description: "Pull requests and deployments alike", at: [1, 1]}
  - {id: secrets, kind: database, label: "Pipeline secrets", technology: "Platform secret store", description: "14 long-lived cloud credentials", at: [1, 0]}
  - {id: cloud, kind: system, external: true, label: "Production cloud accounts", description: "Checkout services", at: [1, 2]}
relations:
  - {from: dev, to: scm, label: "Push, open pull requests"}
  - {from: admin, to: scm, label: "Change settings"}
  - {from: scm, to: runners, label: "Every build", technology: "Jobs"}
  - {from: secrets, to: runners, label: "All secrets to all jobs"}
  - {from: runners, to: cloud, label: "Deploy with stored keys"}
```

| Item | At the start | Source |
| :--- | :--- | :--- |
| Repositories with branch protection on the default branch | 27 of 40 | [@plat-handbook-1-6] |
| Long-lived cloud credentials stored as pipeline secrets | 14 | [@plat-handbook-1-6] |
| Shared self-hosted runners that keep state | Three, shared across repositories | [@plat-handbook-1-6] |
| Production deployments | About 120 a week | [@plat-handbook-15-6] |
| Platform team | Eight engineers, with other commitments | [@plat-handbook-15-6] |

: Baseline {#tbl-baseline}

# Target {#sec-target}

@fig-target shows the platform after wave 5. Administrators use separate privileged accounts with hardware keys. Organization rulesets protect default and release branches and workflow files in every repository. All runners are ephemeral and sit in separate groups [@plat-handbook-15-2]: pull request builds run in an untrusted group with no secrets; main branch builds run in a trusted group; deployments run in a deployment group that accepts only the shared deployment template at a pinned commit. Every group has egress limited to the source control platform, the package proxy and, for the deployment group, the cloud endpoints it deploys to [@plat-handbook-15-2]. The package proxy only caches public packages for now; the curated registry of the delivery programme will put a policy on it. A deployment job waits for the production environment's protection rules (an approval for the checkout services and a deployment branch limited to the protected default branch) before it can request a token [@plat-handbook-15-3]. It then obtains a short-lived cloud role through federation, with a trust policy that names the repository, the protected branch, the deployment workflow and the environment [@plat-handbook-15-6] [@plat-handbook-15-3]. Remaining secrets live in an external secrets manager. The platform's audit log streams to security operations, with alerts on ruleset and administrator changes [@plat-handbook-15-4].

```diagram
type: c4-container
id: fig-target
title: "Target: the delivery platform as tier 0"
alt: "Engineers open pull requests in source control, where organization rulesets protect default and release branches and workflow files in all 40 repositories. Pull request builds run on an untrusted group of ephemeral runners with no secrets. Merged changes build on a trusted group of ephemeral runners. Deployments run on a separate deployment runner group that accepts only the deployment template at a pinned commit; after the production environment's protection rules pass, it exchanges a workload identity token for a short-lived role in the production cloud accounts under a trust policy on repository, branch, workflow and environment, and reads remaining secrets from an external secrets manager. Every runner group has limited egress. Administrators use separate privileged accounts with hardware keys. The platform audit log streams to security operations."
legend: auto
orientation: landscape
contrast: aa
spacing: auto
boundaries:
  - {id: tier0, label: "Tier 0 delivery platform", contains: [scm, untrusted, trusted, deploy]}
elements:
  - {id: dev, kind: person, label: "Engineers", description: "Pull requests only", at: [0, 0]}
  - {id: scm, kind: container, label: "Source control", technology: "Organization rulesets", description: "All 40 repositories", at: [0, 1]}
  - {id: untrusted, kind: container, label: "Untrusted runners", technology: "Ephemeral", description: "Pull requests, no secrets", at: [0, 2]}
  - {id: vault, kind: database, label: "Secrets manager", technology: "External", description: "Scoped per environment", at: [0, 3]}
  - {id: soc, kind: system, external: true, label: "Security operations", description: "Audit log and alerts", at: [1, 0]}
  - {id: trusted, kind: container, label: "Trusted runners", technology: "Ephemeral", description: "Main branch builds", at: [1, 1]}
  - {id: deploy, kind: container, label: "Deployment runners", technology: "Pinned template only", description: "Environment rules first", at: [1, 2]}
  - {id: cloud, kind: system, external: true, label: "Production cloud", description: "Federated roles only", at: [1, 3]}
relations:
  - {from: dev, to: scm, label: "Pull requests"}
  - {from: scm, to: untrusted, label: "Pull request builds", technology: "Jobs"}
  - {from: scm, to: trusted, label: "Merged changes", technology: "Jobs"}
  - {from: trusted, to: deploy, label: "Artifact", technology: "Registry"}
  - {from: vault, to: deploy, label: "Scoped secrets", technology: "API"}
  - {from: deploy, to: cloud, label: "Short-lived role", technology: "Federation"}
  - {from: scm, to: soc, label: "Audit log", technology: "Streaming"}
```

The target has five acceptance criteria [@plat-handbook-15-6]: rulesets on all 40 repositories, no long-lived cloud credentials, no secrets in pull request builds, ephemeral runners only, and the platform's audit log at security operations.

# Strategy by Workload {#sec-strategy_by_workload}

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

Two components are retired rather than hardened: the shared runners, because a runner that keeps state lets one job influence the next and cannot be made safe by configuration [@plat-handbook-15-2], and the 14 long-lived credentials, because federation removes the stored secret altogether, so there is nothing left in the pipeline to copy [@plat-handbook-15-3]. The 14 do not go at the same time. Eleven call the cloud's own interfaces and move to federated roles in wave 4. The other three push images to a legacy registry that accepts only static keys; no trust policy can replace them, so they go when the registry goes [@plat-handbook-15-3]. The shared templates are refactored and adopted repository by repository; they carry most of the new controls to the teams, so a product team spends about two days in total rather than redesigning its pipelines [@plat-handbook-15-6].

# Waves and Schedule {#sec-waves_and_schedule}

The waves are ordered by risk: first what an attacker with one stolen account could change in minutes, last what needs the earlier waves in place [@plat-handbook-15-6]. Each wave starts when the previous one is accepted, except the 14-day unused period of the last credentials in wave 4, which runs into the first weeks of wave 5; wave 5 touches different secrets, so the overlap is accepted rather than lengthening the plan. The plan finishes before the sale freeze from mid-November [@plat-assumptions].

<!-- migration-waves -->

| Wave | Months | What changes | Why in this order |
| :--- | :--- | :--- | :--- |
| 1 | April 2024 | Privileged administrator accounts, a sealed break-glass account, audit log streaming with first alerts, read-only default job token | An administrator account can disable every later control; the audit log lets security operations watch the rest of the plan |
| 2 | May to June 2024 | Organization rulesets and a blocking workflow linter; shared templates published | Trust policies in wave 4 will name protected branches, so branches must be protected first. The linter found 17 places where untrusted text reached a shell command [@plat-handbook-15-4] |
| 3 | July 2024 | Untrusted, trusted and deployment runner groups, all ephemeral and with limited egress; the shared runners leave service | Removes secrets from code nobody has reviewed |
| 4 | August 2024 | 11 of the 14 long-lived cloud credentials replaced by federated roles; production environment protection rules | Needs protected branches (wave 2) and trusted runners (wave 3) for the trust conditions |
| 5 | September 2024 | The 22 remaining secrets to the external secrets manager, 15 of them rotated automatically [@plat-handbook-15-5] | Only secrets that federation cannot replace are left to move |

: Waves of the plan {#tbl-plan-waves}

## Entry and exit criteria {#sec-wave_criteria}

| Gate | Entry criteria | Exit criteria (acceptance) |
| :--- | :--- | :--- |
| Each wave | Previous wave accepted; change announced to teams a week ahead; rollback rehearsed in a test organization | Controls in place for all 40 repositories; deployments within their normal weekly range; no open incident caused by the wave |
| Wave 1 | Hardware keys issued to every administrator | No administrator right left on an everyday account; ruleset and administrator changes reach security operations and raise an alert in a test |
| Wave 4, each credential | Federated role generated from the template; trust policy tested from an unintended branch and a fork, and refused | Credential unused for 14 days, then revoked |
| Plan close | All five waves accepted | The target's five acceptance criteria hold, or the chief information security officer accepts an exception with an owner and an end date; shared runners switched off |

: Entry and exit criteria {#tbl-wave-criteria}

# Dependencies {#sec-dependencies}

- Trust policies in wave 4 require the repository, the protected branch, the deployment workflow and the environment; a policy that names only the organization would let any repository or fork obtain production credentials [@plat-handbook-15-3]. They depend on wave 2.
- Product teams adopt the shared templates in waves 2 and 3, each repository before its deployments move to the deployment runner group. In waves 4 and 5 they only take later template versions, which carry the federated roles and the new secret references. The total is about two days per team [@plat-handbook-15-6].
- Security operations needs the audit log stream and the first alert rules in wave 1, before rulesets exist to protect.
- The deployment runner group of wave 3 accepts only the deployment template at a pinned commit, so a repository moves only after it has adopted the wave 2 templates; the last of the 40 does so by the end of July.

@fig-deploy shows a deployment after wave 4, the path every checkout service uses from then on. The trust policy accepts a token only from the platform's issuer, for the cloud's audience, with the expected repository, protected branch, deployment workflow and environment; anything else is refused before a role exists [@plat-handbook-15-3].

```diagram
type: sequence
id: fig-deploy
title: "A deployment after wave 4"
alt: "A pull request build runs on an untrusted ephemeral runner with no secrets and reports its checks. After an independent approval the change is merged to the protected default branch. The deployment job is queued on the deployment runner group and waits until the production environment's protection rules pass. It then asks the platform for a workload identity token whose claims name the repository, branch, workflow and environment, with the platform as issuer and the cloud as audience, and exchanges it with the cloud for a short-lived role whose trust policy checks those claims. The cloud returns the role and the job deploys."
participants:
  - {id: scm, kind: container, label: Source control}
  - {id: untrusted, kind: container, label: Untrusted runner}
  - {id: deploy, kind: container, label: Deployment runner}
  - {id: cloud, kind: system, label: Cloud account}
messages:
  - {from: scm, to: untrusted, label: "Pull request build, no secrets"}
  - {from: untrusted, to: scm, label: Checks, kind: reply}
  - {from: scm, to: deploy, label: "Deploy job after approved merge and environment rules"}
  - {from: deploy, to: scm, label: Request identity token}
  - {from: scm, to: deploy, label: "Token: repository, branch, workflow, environment, issuer, audience", kind: reply}
  - {from: deploy, to: cloud, label: Exchange token}
  - {from: cloud, to: deploy, label: Short-lived role, kind: reply}
  - {from: deploy, to: cloud, label: Deploy}
```

# Cutover {#sec-cutover}

No wave has a single cutover moment for the whole estate; each moves repository by repository or credential by credential, during working hours, never on a day with a planned release of the order or payments services [@plat-assumptions].

- **Administrators (wave 1)** move one at a time: the privileged account and its hardware key are issued, the administrator signs in with it, and only then is the right removed from the everyday account. The break-glass account is created last, its key sealed, its use time-limited and alerted.
- **Job token (wave 1)**: before the organization default becomes read-only, the platform team lists from the audit log which workflows used write scopes in the previous month and opens a one-line change in each to declare them; the default changes once those changes are merged. The shared templates of wave 2 then declare scopes per job.
- **Rulesets (wave 2)** are set per ruleset, not per repository: each new ruleset starts in evaluate mode for two weeks, with a daily report of what it would have blocked, then moves to active. Repositories join an active ruleset in batches of ten a day; a repository that is not ready waits on an explicit exclusion list rather than keeping the ruleset in evaluate mode for everyone. The workflow linter runs in report mode during the same two weeks, then blocks.
- **Runners (wave 3)** move by runner group: a repository's pull request workflows switch to the untrusted group, then its main branch builds to the trusted group and its deployments to the deployment group. The shared runners are moved to a runner group that no repository may use and receive no new jobs for two weeks.
- **Credentials (wave 4)** move one at a time: the role is created, the pipeline switches, the old credential stays unused for 14 days and is then revoked.
- **Secrets (wave 5)** move one at a time: each gets an owner, is written to the secrets manager with its environment scope, the pipeline switches, and the copy in the platform secret store is deleted after one successful production deployment. The wave ends with a drill that rotates every secret of the order service's pipelines; it took 50 minutes [@plat-handbook-15-5].

The trigger to roll back is any one of: deployments of a service blocked for more than an hour by the change, a failed production deployment caused by it, or a loss of audit events at security operations.

# Rollback {#sec-rollback}

| Wave | How it is reversed | Time to reverse |
| :--- | :--- | :--- |
| 1 | If a privileged account cannot sign in, the sealed break-glass account is used under its time limit, with an alert to security operations; rights are never restored to everyday accounts | Minutes |
| 1, job token | The failing workflow declares the missing write scope in its own file; the organization default stays read-only | Under an hour |
| 2, rulesets | The affected repository is put on the ruleset's exclusion list, or a new ruleset goes back to evaluate mode; the linter goes back to report mode | Minutes |
| 3 | The repository's workflows fall back to hosted runners or to a freshly built pool in the same runner group; pull request builds never go back to the old shared runners, which stay in their empty group | Under an hour |
| 4 | The pipeline switched back to the old credential during its 14 days unused; never after revocation | Under an hour |
| 5 | Until the old copy is deleted after the first successful production deployment, the pipeline reads it from the platform secret store again; after that, the secret is fixed forward in the secrets manager | Under an hour |

: Rollback per wave {#tbl-rollback}

Every rollback is recorded with its reason and reviewed at the wave's acceptance. After revocation, wave 4 rolls forward only: a revoked credential is never restored.

# Validation and Acceptance {#sec-validation_and_acceptance}

The work took about 110 person-days of platform team time over two quarters and about two days per product team. Deployments continued at about 120 a week with no outage caused by the changes. At acceptance, all 40 repositories had organization rulesets, pull request builds had no secrets, all runners were ephemeral, and security operations received the platform's audit logs [@plat-handbook-15-6].

The fifth criterion, no long-lived cloud credentials, was met for 11 of 14. The chief information security officer accepted the plan on 11 October 2024 with the other three as an exception until 15 November, owned by the head of platform engineering. Until then each of the three could only push to the legacy registry, and any use from outside the pipeline's addresses alerted security operations. The new image registry took over the last pushes and the three keys were revoked on 14 November, one day before the exception ended [@plat-handbook-15-3] [@plat-assumptions].

Acceptance was evidence-based: the ruleset coverage report, the runner registry, the cloud accounts' credential reports, the job logs of pull request builds showing no secrets, and an alert raised at security operations for a test ruleset change [@plat-assumptions]. These checks do not prove that the design holds against an attacker who starts from a developer's laptop. A purple team exercise in May 2025 will test that.

# Decommissioning {#sec-decommissioning}

The three shared runners were deregistered and their hosts wiped after two weeks without jobs. The 14 long-lived credentials were revoked in the cloud accounts, 11 by the end of September and the last three on 14 November. Their copies were deleted from the cloud secrets manager, where they had been moved in the spring of 2024 before anyone had made them short-lived, and from the platform secret store. Evidence: the runner registry, the cloud accounts' credential reports and the secret store's inventory, attached to the acceptance record [@plat-assumptions].

# Risks {#sec-risks}

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| A ruleset blocks an urgent fix | A service cannot deploy a security fix | Evaluate mode first; a bypass procedure in which one privileged administrator acts and a second approves in the change record, alerted to security operations; the platform enforces only that the actor is a bypass role, so the second approval is checked in the weekly review |
| A trust policy is too broad | Any repository or fork obtains production roles | Policies generated from templates and tested from unintended contexts [@plat-handbook-15-3] |
| The legacy registry is not replaced before the freeze (closed on 14 November 2024) | Three static keys would have stayed valid through the sale | The exception had an end date, 15 November, with the rule that the keys are revoked even if the move slips. The registry was replaced and the keys were revoked on 14 November |
| A repository falls outside the ruleset | Its branches and workflows are unprotected | Weekly policy check comparing every repository with the ruleset baseline |
| Platform team time | Waves slip into the freeze | Waves sized so wave 5 ends in September; product teams choose their own days for the templates within waves 2 and 3 |

: Risks {#tbl-risks}

**Amendment, version 1.2.** Three months after completion, a team created a repository for a gift card service by importing an older repository from an acquired company's source control instance. The import landed outside the naming pattern that the ruleset targeted, so no branch protection applied, and its workflow used a long-lived token copied from the old platform. The weekly policy check found it four days later [@plat-handbook-15-6]. The risk "a repository falls outside the ruleset" had happened, and its mitigation was too slow. The ruleset now targets all repositories by default with explicit exclusions, the token was revoked, repository imports join the platform change process [@plat-handbook-15-6], and a detection on the platform's audit log raises an alert within minutes of a repository that the ruleset does not cover [@plat-assumptions].

# Communication {#sec-communication}

| Audience | What | When | Channel |
| :--- | :--- | :--- | :--- |
| Engineering managers | The wave, what changes for their teams, the rollback trigger | A week before each wave | Engineering managers' meeting and a written note |
| All engineers | What a pull request build can no longer do, and how to request a scope | At the start of waves 2 and 3 | Engineering channel; template release notes |
| Security operations | New alerts and the audit events behind them | Wave 1, then with each new rule | Detection backlog |
| Chief information security officer | Progress against the five acceptance criteria | Monthly | Programme report |

: Communication {#tbl-communication}
