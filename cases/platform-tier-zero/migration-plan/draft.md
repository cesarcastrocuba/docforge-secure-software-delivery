# Migration Plan: The Delivery Platform to Tier 0

*Hardening the shared build and deployment platform of checkout in five waves, without stopping 120 deployments a week*

2025-01-24
<a id="sec-context_and_scope"></a>

# Context and Scope

The source control and CI/CD platform of checkout holds the keys to deploy and sign every service. It was run as a developer tool. The delivery baseline found long-lived cloud credentials in pipelines, shared runners that kept state between jobs, workflow files that every engineer with write access could change, and branch protection on 27 of 40 repositories [1]. The platform team's threat model with the OWASP CI/CD risks added two findings: pull requests from branches of the same repository ran with deployment secrets, and platform administrators used their everyday accounts [2].

This plan moves the platform to tier 0, alongside the identity provider and secrets management: separate privileged administration, reviewed configuration changes, and monitoring by security operations [2]. It hardens the existing platform in place rather than migrating to a new one, because a new platform would disrupt delivery for months, and fixing repository by repository would leave shared runners and platform settings untouched [3]. The baseline's own 12-month plan had put federation and ephemeral runners first [1]; the platform team reordered the work by what one stolen account could change fastest, and this plan follows that order [3].

In scope are the 40 checkout repositories, the runners, the platform's administration and audit, pipeline credentials and secrets. Out of scope are the cloud landing zone, which has its own owner, build provenance, which a trusted build template will add later in the delivery programme, and the replacement of the legacy image registry, which the programme's roadmap plans as its own work package [4].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The workloads here are platform components, not applications. The strategy column borrows the 7 Rs to say what happens to each component: *replatform* keeps the component's job but moves it onto a hardened setting (new accounts, rulesets, runner groups, a secrets manager), *refactor* changes the component itself (the job token and the templates), and *retire* removes it. No component is rehosted, relocated, repurchased or retained as it is.

<a id="sec-baseline"></a>

# Baseline

[Figure 1](#fig-baseline) shows the platform at the start. Builds run on a mix of hosted runners and three self-hosted runners shared across repositories, which keep state between jobs [1]. Either kind runs pull request builds and main branch deployments alike, with the same secrets, including 14 long-lived cloud credentials [1]. Administrators work from their everyday accounts. The platform's audit log stays in the platform.

<a id="fig-baseline"></a>

![Developers push to the source control platform, where 13 of the 40 repositories have no branch protection and any engineer with write access can change workflow files. Pull request builds and main branch deployments run on hosted runners and on three shared self-hosted runners, which keep state between jobs; every job can read the pipeline secrets, including 14 long-lived cloud credentials used to deploy to the production cloud accounts. Platform administrators use their everyday accounts. The platform audit log is not sent to security operations.](draft_files/diagram-1.svg)

Figure 1. Container diagram: Baseline: one trust zone for every build

<a id="tbl-baseline"></a>**Table 1.** Baseline

| Item | At the start | Source |
| :--- | :--- | :--- |
| Repositories with branch protection on the default branch | 27 of 40 | [1] |
| Long-lived cloud credentials stored as pipeline secrets | 14 | [1] |
| Shared self-hosted runners that keep state | Three, shared across repositories | [1] |
| Production deployments | About 120 a week | [3] |
| Platform team | Eight engineers, with other commitments | [3] |

<a id="sec-target"></a>

# Target

[Figure 2](#fig-target) shows the platform after wave 5. Administrators use separate privileged accounts with hardware keys. Organization rulesets protect default and release branches and workflow files in every repository. All runners are ephemeral and sit in separate groups [5]: pull request builds run in an untrusted group with no secrets; main branch builds run in a trusted group; deployments run in a deployment group that accepts only the shared deployment template at a pinned commit. Every group has egress limited to the source control platform, the package proxy and, for the deployment group, the cloud endpoints it deploys to [5]. The package proxy only caches public packages for now; the curated registry of the delivery programme will put a policy on it. A deployment job waits for the production environment's protection rules (an approval for the checkout services and a deployment branch limited to the protected default branch) before it can request a token [6]. It then obtains a short-lived cloud role through federation, with a trust policy that names the repository, the protected branch, the deployment workflow and the environment [3] [6]. Remaining secrets live in an external secrets manager. The platform's audit log streams to security operations, with alerts on ruleset and administrator changes [7].

<a id="fig-target"></a>

![Engineers open pull requests in source control, where organization rulesets protect default and release branches and workflow files in all 40 repositories. Pull request builds run on an untrusted group of ephemeral runners with no secrets. Merged changes build on a trusted group of ephemeral runners. Deployments run on a separate deployment runner group that accepts only the deployment template at a pinned commit; after the production environment's protection rules pass, it exchanges a workload identity token for a short-lived role in the production cloud accounts under a trust policy on repository, branch, workflow and environment, and reads remaining secrets from an external secrets manager. Every runner group has limited egress. Administrators use separate privileged accounts with hardware keys. The platform audit log streams to security operations.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Target: the delivery platform as tier 0

The target has five acceptance criteria [3]: rulesets on all 40 repositories, no long-lived cloud credentials, no secrets in pull request builds, ephemeral runners only, and the platform's audit log at security operations.

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | Platform administrator accounts | Replatform | 1 | Low | Platform team | Separate privileged accounts with hardware keys and a sealed break-glass account | — |
| WL-02 | Platform audit log | Replatform | 1 | Low | Platform team | Streamed to the security operations platform with alerts on ruleset and administrator changes | — |
| WL-03 | Default job token | Refactor | 1 | Medium | Platform team | Read-only by default with write scopes declared per workflow and later per job in the shared templates | — |
| WL-04 | Branch and workflow protection of 40 repositories | Replatform | 2 | Medium | Platform team | Organization rulesets on default and release branches with platform approval for workflow and ownership files and a blocking workflow linter | WL-01 |
| WL-05 | Shared build and deployment templates | Refactor | 2 | Medium | Platform team | Versioned templates that carry the new controls and are adopted repository by repository | — |
| WL-06 | Pull request builds | Replatform | 3 | Medium | Platform team | Untrusted ephemeral runner group with no secrets and no cloud roles | WL-04, WL-05 |
| WL-07 | Shared stateful runners | Retire | 3 | Medium | Platform team | Replaced by ephemeral trusted build runners and a deployment runner group restricted to the deployment template at a pinned commit; hosts wiped after two weeks without jobs | WL-06 |
| WL-08 | 14 long-lived cloud credentials | Retire | 4 | High | Platform team | Federated roles generated from templates with trust policies on repository and branch and workflow and environment; three keys of the legacy image registry follow when that registry is retired | WL-04, WL-05, WL-07 |
| WL-09 | Remaining pipeline secrets | Replatform | 5 | Medium | Platform team | 22 secrets in an external secrets manager with an owner per secret and per-environment scopes and rotation | WL-08 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 2 | 22.2% |
| Retain | 0 | 0.0% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 5 | 55.6% |
| Refactor | 2 | 22.2% |
| **Total** | **9** | **100.0%** |

Two components are retired rather than hardened: the shared runners, because a runner that keeps state lets one job influence the next and cannot be made safe by configuration [5], and the 14 long-lived credentials, because federation removes the stored secret altogether, so there is nothing left in the pipeline to copy [6]. The 14 do not go at the same time. Eleven call the cloud's own interfaces and move to federated roles in wave 4. The other three push images to a legacy registry that accepts only static keys; no trust policy can replace them, so they go when the registry goes [6]. The shared templates are refactored and adopted repository by repository; they carry most of the new controls to the teams, so a product team spends about two days in total rather than redesigning its pipelines [3].

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

The waves are ordered by risk: first what an attacker with one stolen account could change in minutes, last what needs the earlier waves in place [3]. Each wave starts when the previous one is accepted, except the 14-day unused period of the last credentials in wave 4, which runs into the first weeks of wave 5; wave 5 touches different secrets, so the overlap is accepted rather than lengthening the plan. The plan finishes before the sale freeze from mid-November [4].

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — Platform administrator accounts; WL-02 — Platform audit log; WL-03 — Default job token | 3 |
| 2 | WL-04 — Branch and workflow protection of 40 repositories; WL-05 — Shared build and deployment templates | 2 |
| 3 | WL-06 — Pull request builds; WL-07 — Shared stateful runners | 2 |
| 4 | WL-08 — 14 long-lived cloud credentials | 1 |
| 5 | WL-09 — Remaining pipeline secrets | 1 |

<a id="tbl-plan-waves"></a>**Table 5.** Waves of the plan

| Wave | Months | What changes | Why in this order |
| :--- | :--- | :--- | :--- |
| 1 | April 2024 | Privileged administrator accounts, a sealed break-glass account, audit log streaming with first alerts, read-only default job token | An administrator account can disable every later control; the audit log lets security operations watch the rest of the plan |
| 2 | May to June 2024 | Organization rulesets and a blocking workflow linter; shared templates published | Trust policies in wave 4 will name protected branches, so branches must be protected first. The linter found 17 places where untrusted text reached a shell command [7] |
| 3 | July 2024 | Untrusted, trusted and deployment runner groups, all ephemeral and with limited egress; the shared runners leave service | Removes secrets from code nobody has reviewed |
| 4 | August 2024 | 11 of the 14 long-lived cloud credentials replaced by federated roles; production environment protection rules | Needs protected branches (wave 2) and trusted runners (wave 3) for the trust conditions |
| 5 | September 2024 | The 22 remaining secrets to the external secrets manager, 15 of them rotated automatically [8] | Only secrets that federation cannot replace are left to move |

<a id="sec-wave_criteria"></a>

## Entry and exit criteria

<a id="tbl-wave-criteria"></a>**Table 6.** Entry and exit criteria

| Gate | Entry criteria | Exit criteria (acceptance) |
| :--- | :--- | :--- |
| Each wave | Previous wave accepted; change announced to teams a week ahead; rollback rehearsed in a test organization | Controls in place for all 40 repositories; deployments within their normal weekly range; no open incident caused by the wave |
| Wave 1 | Hardware keys issued to every administrator | No administrator right left on an everyday account; ruleset and administrator changes reach security operations and raise an alert in a test |
| Wave 4, each credential | Federated role generated from the template; trust policy tested from an unintended branch and a fork, and refused | Credential unused for 14 days, then revoked |
| Plan close | All five waves accepted | The target's five acceptance criteria hold, or the chief information security officer accepts an exception with an owner and an end date; shared runners switched off |

<a id="sec-dependencies"></a>

# Dependencies

- Trust policies in wave 4 require the repository, the protected branch, the deployment workflow and the environment; a policy that names only the organization would let any repository or fork obtain production credentials [6]. They depend on wave 2.
- Product teams adopt the shared templates in waves 2 and 3, each repository before its deployments move to the deployment runner group. In waves 4 and 5 they only take later template versions, which carry the federated roles and the new secret references. The total is about two days per team [3].
- Security operations needs the audit log stream and the first alert rules in wave 1, before rulesets exist to protect.
- The deployment runner group of wave 3 accepts only the deployment template at a pinned commit, so a repository moves only after it has adopted the wave 2 templates; the last of the 40 does so by the end of July.

[Figure 3](#fig-deploy) shows a deployment after wave 4, the path every checkout service uses from then on. The trust policy accepts a token only from the platform's issuer, for the cloud's audience, with the expected repository, protected branch, deployment workflow and environment; anything else is refused before a role exists [6].

<a id="fig-deploy"></a>

![A pull request build runs on an untrusted ephemeral runner with no secrets and reports its checks. After an independent approval the change is merged to the protected default branch. The deployment job is queued on the deployment runner group and waits until the production environment's protection rules pass. It then asks the platform for a workload identity token whose claims name the repository, branch, workflow and environment, with the platform as issuer and the cloud as audience, and exchanges it with the cloud for a short-lived role whose trust policy checks those claims. The cloud returns the role and the job deploys.](draft_files/diagram-3.svg)

Figure 3. Sequence diagram: A deployment after wave 4

<a id="sec-cutover"></a>

# Cutover

No wave has a single cutover moment for the whole estate; each moves repository by repository or credential by credential, during working hours, never on a day with a planned release of the order or payments services [4].

- **Administrators (wave 1)** move one at a time: the privileged account and its hardware key are issued, the administrator signs in with it, and only then is the right removed from the everyday account. The break-glass account is created last, its key sealed, its use time-limited and alerted.
- **Job token (wave 1)**: before the organization default becomes read-only, the platform team lists from the audit log which workflows used write scopes in the previous month and opens a one-line change in each to declare them; the default changes once those changes are merged. The shared templates of wave 2 then declare scopes per job.
- **Rulesets (wave 2)** are set per ruleset, not per repository: each new ruleset starts in evaluate mode for two weeks, with a daily report of what it would have blocked, then moves to active. Repositories join an active ruleset in batches of ten a day; a repository that is not ready waits on an explicit exclusion list rather than keeping the ruleset in evaluate mode for everyone. The workflow linter runs in report mode during the same two weeks, then blocks.
- **Runners (wave 3)** move by runner group: a repository's pull request workflows switch to the untrusted group, then its main branch builds to the trusted group and its deployments to the deployment group. The shared runners are moved to a runner group that no repository may use and receive no new jobs for two weeks.
- **Credentials (wave 4)** move one at a time: the role is created, the pipeline switches, the old credential stays unused for 14 days and is then revoked.
- **Secrets (wave 5)** move one at a time: each gets an owner, is written to the secrets manager with its environment scope, the pipeline switches, and the copy in the platform secret store is deleted after one successful production deployment. The wave ends with a drill that rotates every secret of the order service's pipelines; it took 50 minutes [8].

The trigger to roll back is any one of: deployments of a service blocked for more than an hour by the change, a failed production deployment caused by it, or a loss of audit events at security operations.

<a id="sec-rollback"></a>

# Rollback

<a id="tbl-rollback"></a>**Table 7.** Rollback per wave

| Wave | How it is reversed | Time to reverse |
| :--- | :--- | :--- |
| 1 | If a privileged account cannot sign in, the sealed break-glass account is used under its time limit, with an alert to security operations; rights are never restored to everyday accounts | Minutes |
| 1, job token | The failing workflow declares the missing write scope in its own file; the organization default stays read-only | Under an hour |
| 2, rulesets | The affected repository is put on the ruleset's exclusion list, or a new ruleset goes back to evaluate mode; the linter goes back to report mode | Minutes |
| 3 | The repository's workflows fall back to hosted runners or to a freshly built pool in the same runner group; pull request builds never go back to the old shared runners, which stay in their empty group | Under an hour |
| 4 | The pipeline switched back to the old credential during its 14 days unused; never after revocation | Under an hour |
| 5 | Until the old copy is deleted after the first successful production deployment, the pipeline reads it from the platform secret store again; after that, the secret is fixed forward in the secrets manager | Under an hour |

Every rollback is recorded with its reason and reviewed at the wave's acceptance. After revocation, wave 4 rolls forward only: a revoked credential is never restored.

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

The work took about 110 person-days of platform team time over two quarters and about two days per product team. Deployments continued at about 120 a week with no outage caused by the changes. At acceptance, all 40 repositories had organization rulesets, pull request builds had no secrets, all runners were ephemeral, and security operations received the platform's audit logs [3].

The fifth criterion, no long-lived cloud credentials, was met for 11 of 14. The chief information security officer accepted the plan on 11 October 2024 with the other three as an exception until 15 November, owned by the head of platform engineering. Until then each of the three could only push to the legacy registry, and any use from outside the pipeline's addresses alerted security operations. The new image registry took over the last pushes and the three keys were revoked on 14 November, one day before the exception ended [6] [4].

Acceptance was evidence-based: the ruleset coverage report, the runner registry, the cloud accounts' credential reports, the job logs of pull request builds showing no secrets, and an alert raised at security operations for a test ruleset change [4]. These checks do not prove that the design holds against an attacker who starts from a developer's laptop. A purple team exercise in May 2025 will test that.

<a id="sec-decommissioning"></a>

# Decommissioning

The three shared runners were deregistered and their hosts wiped after two weeks without jobs. The 14 long-lived credentials were revoked in the cloud accounts, 11 by the end of September and the last three on 14 November. Their copies were deleted from the cloud secrets manager, where they had been moved in the spring of 2024 before anyone had made them short-lived, and from the platform secret store. Evidence: the runner registry, the cloud accounts' credential reports and the secret store's inventory, attached to the acceptance record [4].

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 8.** Risks

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| A ruleset blocks an urgent fix | A service cannot deploy a security fix | Evaluate mode first; a bypass procedure in which one privileged administrator acts and a second approves in the change record, alerted to security operations; the platform enforces only that the actor is a bypass role, so the second approval is checked in the weekly review |
| A trust policy is too broad | Any repository or fork obtains production roles | Policies generated from templates and tested from unintended contexts [6] |
| The legacy registry is not replaced before the freeze (closed on 14 November 2024) | Three static keys would have stayed valid through the sale | The exception had an end date, 15 November, with the rule that the keys are revoked even if the move slips. The registry was replaced and the keys were revoked on 14 November |
| A repository falls outside the ruleset | Its branches and workflows are unprotected | Weekly policy check comparing every repository with the ruleset baseline |
| Platform team time | Waves slip into the freeze | Waves sized so wave 5 ends in September; product teams choose their own days for the templates within waves 2 and 3 |

**Amendment, version 1.2.** Three months after completion, a team created a repository for a gift card service by importing an older repository from an acquired company's source control instance. The import landed outside the naming pattern that the ruleset targeted, so no branch protection applied, and its workflow used a long-lived token copied from the old platform. The weekly policy check found it four days later [3]. The risk "a repository falls outside the ruleset" had happened, and its mitigation was too slow. The ruleset now targets all repositories by default with explicit exclusions, the token was revoked, repository imports join the platform change process [3], and a detection on the platform's audit log raises an alert within minutes of a repository that the ruleset does not cover [4].

<a id="sec-communication"></a>

# Communication

<a id="tbl-communication"></a>**Table 9.** Communication

| Audience | What | When | Channel |
| :--- | :--- | :--- | :--- |
| Engineering managers | The wave, what changes for their teams, the rollback trigger | A week before each wave | Engineering managers' meeting and a written note |
| All engineers | What a pull request build can no longer do, and how to request a scope | At the start of waves 2 and 3 | Engineering channel; template release notes |
| Security operations | New alerts and the audit events behind them | Wave 1, then with each new rule | Detection backlog |
| Chief information security officer | Progress against the five acceptance criteria | Monthly | Programme report |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 1.6: Baseline of the checkout delivery system*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.1: Threat model of a pipeline*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.6: Hardening the shared build platform*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
4. DocForge secure software delivery examples (2026). *Platform tier 0 case: illustrative assumptions (cases/platform-tier-zero/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/platform-tier-zero/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.2: Runner isolation and ephemeral builders*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.3: Pipeline identity and federation*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.4: Protecting source control*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.5: Secrets in pipelines*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
