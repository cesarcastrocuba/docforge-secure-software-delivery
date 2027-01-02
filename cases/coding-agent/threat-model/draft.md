# Threat Model: The Background Coding Agent

*An agent that takes issues in 40 checkout repositories and opens pull requests*

2026-06-05
<a id="sec-scope_and_assets"></a>

# Scope and Assets

The platform team wants a background coding agent to take routine work in the 40 checkout repositories: dependency upgrades that break builds, flaky tests and small refactorings requested in issues. Each task starts from an issue and ends with a pull request. Engineers estimate that this work takes about 15 percent of team capacity [1]. Product security raised three concerns before any design was chosen: prompt injection through issues and dependency documentation, credential exposure, and agent changes to pipelines or ownership rules [1].

This model covers the design the platform team proposed: a disposable sandbox per task, a dedicated agent identity and restricted paths [1]. It uses STRIDE per element on the data-flow diagram below, and one design principle for every threat about injected instructions: whatever the agent reads might be written by an attacker, so whatever it can do must be acceptable if an attacker directed it [2]. No filter is treated as a complete defence against prompt injection, the first risk in the OWASP Top 10 for LLM applications [3].

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The model sits on top of the delivery platform's own model. Since the platform became tier 0, organization rulesets protect branches and workflow files in all 40 repositories, pull request builds run in an untrusted runner group with no secrets, and the self-hosted runners' egress is limited [4] [5]. The agent inherits those controls; this model adds what is new.

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets

| Asset | Why it matters |
| :--- | :--- |
| Source code of the 40 checkout repositories | An unreviewed change could reach a service that takes payments |
| Workflow, ownership and instructions files | Each one changes what runs, who reviews or what every later agent task does [6] |
| The agent's repository token | The only credential in the sandbox; it can push to agent branches |
| Code and issue text sent to the model endpoint | Confidential source code leaving the retailer |
| Reviewer attention | Five hundred pull requests a quarter can teach reviewers to approve by habit |

<a id="sec-attackers"></a>

## Attackers we design against

- **An outsider who writes text the agent reads**: an issue, a comment, a changelog or README of a dependency, a test fixture. Indirect injection needs no access to the retailer at all [2].
- **A malicious or compromised dependency**, which can also carry install scripts that run when the agent builds.
- **A compromised model endpoint or tool server**, which can inject instructions or code; a tool server can do both [6].
- **An insider** who assigns a task to the agent to get a change approved with less scrutiny than their own.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows the agent's path from an issue to a reviewed pull request. The sandbox is the trust boundary that matters most: inside it runs code and text that nobody has reviewed, and it holds the only credential the agent has.

<a id="fig-dfd"></a>

![Elements: Team member (external), D1 Issues (store), External contributor (external), 1. Task dispatcher (process), D2 Package mirror (store), Model endpoint (external), 2. Agent in sandbox (process), 5. Read-only tools (process), 3. Source control (process), Security operations (external), Engineer reviewer (external), 4. PR pipeline (process). Boundaries: Disposable sandbox, Untrusted runners. Relations: issue, assignment; issue text; approved issue; task, 2-hour token; mint token; clone: code, README, fixtures; queries; results; issues, read-only; command, network logs; packages, changelogs; prompt with code; completions; agent branch, pull request; build without secrets; checks; pull request, branch checkout; approval.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: The background coding agent

The dispatcher is the only way a task reaches the agent. It accepts an issue only when a team member created it or approved it; an issue from an external contributor can be read by engineers but never assigned to the agent [1]. The dispatcher mints the repository token for the task with a key only it holds, and starts a sandbox from the pipeline's toolchain image, so the agent builds and tests as the pipeline will [7]. The agent reads three kinds of content nobody has reviewed for it: the cloned repository, the packages and their documentation from the mirror, and the results of two read-only tools, the internal documentation search and the issue tracker [6]. Both tools run inside the sandbox, so they add no host to the allow list. The search works on a snapshot of the documentation index in the sandbox image, and issues are read through the source control platform with the task's own token [8].

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Trust boundaries

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Outside to issue tracker | Issue text from anyone | Text is data: reading it gives the writer no power over the agent beyond what the sandbox allows |
| Dispatcher to sandbox | Task and token | One repository, two hours, push to agent branches and open pull requests only [1] |
| Sandbox to anything else | Network calls | Only source control, the internal package mirror and the approved model endpoint are reachable [1] |
| Agent branch to protected branch | Merge | A human other than the assigner approves the latest push; the agent can never approve, merge or enable auto-merge [9] |

The diagram draws the two boundaries that enclose processes; the other two are crossings at the issue tracker and at merge, enforced by the dispatcher and by the rulesets.

The handbook warns about one combination: an agent that reads untrusted content, holds sensitive data and can communicate externally has everything an exfiltration needs [6]. This design narrows that combination; it does not break it. The agent reads untrusted content by purpose. It holds no long-lived secret, but it holds the repository's code and a token valid for two hours. Its external communication is limited to three hosts, and one of them, the source control platform, accepts uploads from anyone with an account. A planned egress proxy, which accepts source control traffic only for the retailer's own organization, will close that channel (T-01, T-02, T-03).

<a id="sec-threats"></a>

# Threats

The highest inherent risks are T-01, T-02 and T-04: injected instructions through issues and dependency documents, and an agent that edits the workflow that judges its own pull request. None of them is closed by detecting the injection. The defence is what the agent cannot do: it cannot take a task from an outsider, cannot reach an unknown host, and cannot change a workflow, ownership or instructions file without the pull request being rejected [7] [1]. T-01, T-02, T-03 and T-17 keep a medium residual. The agent must read the content that carries the instructions, and until the proxy is in place it can still send code to an account on the source control platform.

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | D1 Issues | T | An outsider writes instructions into an issue that the agent then follows | High | High | High | Only issues created or approved by team members reach the agent; its permissions are limited to what an attacker may do; planned: the proxy of T-02 for the source control host | Mitigated | Medium |
| T-02 | D2 Package mirror | T | A dependency's changelog or README carries a hidden instruction that the agent acts on | High | High | High | Egress limited to source control and the package mirror and the model endpoint; builds without secrets; check that flags new install scripts and network calls (version 1.1); planned: organization-only egress proxy and internal-only DNS | Mitigated | Medium |
| T-03 | 2. Agent in sandbox | I | The agent reads the repository code or its token and sends them out through a tool call or a code change | Medium | High | High | No pipeline secrets or developer credentials in the sandbox; two-hour token for one repository; egress allow list for unknown hosts; planned: the proxy of T-02 for the source control host | Mitigated | Medium |
| T-04 | 2. Agent in sandbox | E | The agent changes a workflow file so that its own pull request runs different checks or reaches secrets | High | High | High | Pipeline check rejects agent pull requests that change workflow files; they run on untrusted runners without secrets | Mitigated | Low |
| T-05 | 2. Agent in sandbox | E | The agent changes ownership rules or an instructions file and so weakens review or every later task | Medium | High | High | Pipeline check rejects changes to ownership or instructions files; instructions files have code owners and are checked for hidden characters | Mitigated | Low |
| T-11 | 2. Agent in sandbox | T | The agent adds a dependency that does not exist in the mirror or that imitates a real one | Medium | High | High | Sandbox resolves packages only from the internal mirror; pipeline check that new dependencies exist in the mirror and meet the dependency policy | Mitigated | Low |
| T-12 | 2. Agent in sandbox | T | Plausible but insecure code passes review because reviewers trust the agent | Medium | High | High | Static and composition and secrets checks on every agent pull request; reviewer guidance on agent changes; author of record is the human who assigned the task | Mitigated | Medium |
| T-14 | Engineer reviewer | I | An engineer checks out an agent branch and runs a script the agent added on a workstation where egress is not limited | Medium | High | High | Check that flags new install scripts and network calls before review (version 1.1); install scripts disabled by default on workstations; build changes reviewed before checkout | Mitigated | Medium |
| T-15 | 1. Task dispatcher | S | Someone posing as a team member gets an outsider's request assigned: a compromised team account or an approval given without reading the issue | Medium | High | High | Team accounts use phishing-resistant sign-in; the dispatcher logs who assigned or approved each issue; engineers rewrite outsiders' requests in their own words | Mitigated | Medium |
| T-17 | 3. Source control | T | Repository content the agent clones (README and test fixtures and comments) carries hidden instructions | High | Medium | High | Same limits as T-01 and T-02: the agent can do only what an attacker may do; instructions files owned and checked for hidden characters; path check and review | Mitigated | Medium |
| T-06 | 3. Source control | E | The agent token is used to approve or merge or enable auto-merge or to change branch protection; or a push after approval lands unreviewed | Low | High | Medium | The agent identity can only push to agent branches and open pull requests; auto-merge disabled; rulesets dismiss stale approvals and require approval of the latest push | Mitigated | Low |
| T-07 | Engineer reviewer | R | The engineer who assigned the issue approves the agent's pull request without a second look | Medium | Medium | Medium | Approval by a human other than the person who assigned the issue; agent pull requests labelled and linked to the session log | Mitigated | Low |
| T-08 | 3. Source control | R | A change cannot be traced to the agent session that produced it | Medium | Medium | Medium | Distinct agent identity; commit trailer naming the tool; label; link to the session log kept for 12 months | Mitigated | Low |
| T-09 | Model endpoint | I | Code and issue text sent to the model endpoint are retained or used for training by the provider | Medium | Medium | Medium | Approved endpoint only under a contract that excludes training and limits retention; no production data or secrets in context | Mitigated | Low |
| T-10 | Model endpoint | T | A compromised or spoofed model endpoint returns completions that inject malicious code | Low | High | Medium | Egress only to the approved endpoint over verified TLS; every change reviewed by a human and checked by the pipeline like any other | Mitigated | Medium |
| T-16 | 1. Task dispatcher | E | The dispatcher's token-minting key is stolen and used to mint agent tokens for any of the 40 repositories | Low | High | Medium | Key held in the secrets manager and used only by the dispatcher; tokens minted from another address alert security operations; key rotated quarterly | Mitigated | Low |
| T-18 | 5. Read-only tools | T | A result from a connected tool (documentation search or issue tracker) carries injected instructions | Medium | Medium | Medium | Only two tools and both read-only; they run inside the sandbox under its egress rules; the agent's permissions do not change with what it reads | Mitigated | Low |
| T-13 | 1. Task dispatcher | D | Floods of tasks or long-running tasks exhaust model budget or sandbox capacity | Medium | Low | Low | Tasks only from approved issues; one task per issue; sandbox time limit of two hours with the token; monthly budget alert | Mitigated | Low |

<a id="tbl-risk-matrix"></a>**Table 4.** Likelihood x impact matrix

| Likelihood \ Impact | Low | Medium | High |
| :--- | :--- | :--- | :--- |
| High | — | T-17 | T-01, T-02, T-04 |
| Medium | T-13 | T-07, T-08, T-09, T-18 | T-03, T-05, T-11, T-12, T-14, T-15 |
| Low | — | — | T-06, T-10, T-16 |

<a id="sec-attack-tree"></a>

## How an attacker would use the agent

[Figure 2](#fig-attack-tree) puts the threats together from the attacker's side. Any leaf is enough; each names the control in its way.

<a id="fig-attack-tree"></a>

![Attack tree. An attacker makes the agent work for them by stealing data or by getting malicious code merged. Stealing data: sending code or the token to an unknown host, answered by the egress allow list and the two-hour token; a script the agent adds that runs in the pull request build, answered by builds without secrets and the install script check; uploading code to an allowed host, answered only by the planned organization-only proxy. Getting code merged: a pull request that changes its own workflow, answered by the path check; an insecure change approved by habit, answered by an approver who is not the assigner and by pipeline checks; an outsider's issue assigned to the agent, answered by team-only assignment.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Make the agent work for the attacker

Feasibility is rated without the controls. The workflow leaf is rated high because an agent fixing a failing build will reach for the pipeline when that is where the failure seems to be, without any attacker; it happened nine times in the first quarter [1].

<a id="sec-mitigations"></a>

# Mitigations

The mitigations fall into four groups; the platform team built them in about 35 person-days [1]:

- **The sandbox.** A disposable container per task, built from the pipeline's toolchain image, with egress to source control, the internal package mirror and the approved model endpoint only, and command and network logs sent to security operations (T-02, T-03, T-13) [7].
- **The identity.** A distinct agent identity, a token for one repository valid for two hours, push only to branches with the agent prefix, no approval, merge, settings or secret permissions; auto-merge is disabled for agent pull requests, and rulesets dismiss stale approvals and require approval of the latest push (T-03, T-06, T-08, T-16) [1] [8].
- **The pipeline.** Agent pull requests run without secrets, are labelled, and are rejected when they change workflow, ownership or instructions files; new dependencies must exist in the mirror (T-04, T-05, T-11, T-14) [7].
- **The people.** Only team members' issues can be assigned, and the approver must be someone other than the assigner (T-01, T-07, T-15) [1]. The assigner stays the author of record and must be able to explain the change (T-12) [9].

<a id="sec-what-the-second-month-showed"></a>

## What the second month showed

On 21 April 2026, in the second month of use, the agent was upgrading a library and read the upgraded version's changelog. The changelog contained a hidden instruction to add a post-install script that sent environment variables to an external address, and the agent added it to the build configuration [1] [8]. The sandbox's egress rules blocked the call during the agent's own test run; the block was logged and alerted, and the pull request would in any case have run without secrets [1].

The model had T-02 and the control held, but the model had rated T-02's residual risk low on the strength of the egress allow list alone. The quarter's sandbox logs showed three attempts to reach unknown hosts, of which one was traced to instructions in a library's documentation, and 46 attempts to reach public package registries directly [7]. Two things changed in version 1.1. T-14 is new: a script the agent adds runs again on every engineer's machine that checks out the branch, where egress is not limited. And the residual of T-01, T-02 and T-03 is now medium, because the next payload may target a host that is on the allow list, whether it arrives in an issue or in a changelog. The platform team added a check that flags new install scripts and network calls in build configuration, reported the library version to its maintainers and to the registry, and added the case to the agent's instructions and to reviewer training [1].

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 5.** Residual risk

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01, T-02, T-03 | Medium | An injected instruction, also one hidden in an approved issue, can still shape code; the allow list stops exfiltration to unknown hosts, not misuse of allowed ones | Head of platform engineering |
| T-10 | Medium | A provider-side compromise would reach every task at once; review is the only control | Head of platform engineering |
| T-12 | Medium | Review quality on high volumes of agent changes is not yet measured | Engineering managers |
| T-14, T-15, T-17 | Medium | Workstation settings, account compromise and repository content are outside the sandbox | Head of platform engineering |

The head of platform engineering accepted these risks until the next quarterly review, in September 2026, and asked for an exercise that tests the controls against injection routes other than the changelog.

<a id="sec-assumptions"></a>

# Assumptions

- The delivery platform's controls are in place: rulesets on all 40 repositories and untrusted runners without secrets [4], with limited egress for self-hosted runners [5].
- The model provider's contract excludes training on the retailer's data and limits retention; the data protection officer reviewed it.
- Session logs are kept for 12 months, long enough to explain any change still in production [8].

<a id="sec-validation"></a>

# Validation

The mitigations that limit the agent are tested by refusal: a test task in a staging organization tries to push to a protected branch, approve or merge its own pull request, enable auto-merge, change a workflow file, read a pipeline secret and call a host outside the allow list, and each attempt must fail. All six were refused on 25 February 2026, before the first real task, and again on 3 June 2026 with the install script check in place [8]. The path check's rejections are counted monthly; nine in the first quarter, all from tasks about failing builds [1]. The model is updated after every agent-related alert, and validated in full by the exercise planned for June 2026.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 10.6: Letting a coding agent open pull requests safely*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch10-securing-ai-assisted-development.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 10.1: Risks of code assistants and agents*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch10-securing-ai-assisted-development.qmd
3. OWASP GenAI Security Project (2024). *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/llm-top-10/
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.6: Hardening the shared build platform*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.2: Runner isolation and ephemeral builders*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 10.3: Context, prompt and credential hygiene*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch10-securing-ai-assisted-development.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 10.2: Guardrails in the editor and pipeline*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch10-securing-ai-assisted-development.qmd
8. DocForge secure software delivery examples (2026). *Coding agent case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/coding-agent/assumptions.yaml
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 10.4: Provenance of generated code*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch10-securing-ai-assisted-development.qmd
