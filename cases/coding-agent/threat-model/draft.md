---
title: "Threat Model: The Background Coding Agent"
subtitle: "An agent that takes issues in 40 checkout repositories and opens pull requests"
doc_type: "threat-model"
system: "Background coding agent of the checkout platform"
version: "1.1.0"
language: "en"
date: "2026-06-05"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Product security engineer for the platform"
  reviewers:
    - "Platform team lead"
    - "Checkout champion"
    - "Data protection officer"
  approvers:
    - "Head of platform engineering"
  history:
    - version: "1.0.0"
      date: "2026-01-23"
      author: "Product security engineer for the platform"
      changes: "Model of the managed-sandbox design before the decision: ten elements, two drawn boundaries, 13 threats"
    - version: "1.1.0"
      date: "2026-06-05"
      author: "Product security engineer for the platform"
      changes: "After the first quarter of use and the changelog injection of 21 April 2026: T-01 to T-03 residual raised to medium, T-14 for scripts that run on engineers' machines, T-15 to T-18 for assignment, the minting key, repository content and tool results; the clone, log, token and tool flows drawn, with the two tools inside the sandbox"
---

# Scope and Assets {#sec-scope_and_assets}

The platform team wants a background coding agent to take routine work in the 40 checkout repositories: dependency upgrades that break builds, flaky tests and small refactorings requested in issues. Each task starts from an issue and ends with a pull request. Engineers estimate that this work takes about 15 percent of team capacity [@agent-handbook-10-6]. Product security raised three concerns before any design was chosen: prompt injection through issues and dependency documentation, credential exposure, and agent changes to pipelines or ownership rules [@agent-handbook-10-6].

This model covers the design the platform team proposed: a disposable sandbox per task, a dedicated agent identity and restricted paths [@agent-handbook-10-6]. It uses STRIDE per element on the data-flow diagram below, and one design principle for every threat about injected instructions: whatever the agent reads might be written by an attacker, so whatever it can do must be acceptable if an attacker directed it [@agent-handbook-10-1]. No filter is treated as a complete defence against prompt injection, the first risk in the OWASP Top 10 for LLM applications [@agent-owasp-llm].

<!-- standards -->

The model sits on top of the delivery platform's own model. Since the platform became tier 0, organization rulesets protect branches and workflow files in all 40 repositories, pull request builds run in an untrusted runner group with no secrets, and the self-hosted runners' egress is limited [@agent-handbook-15-6] [@agent-handbook-15-2]. The agent inherits those controls; this model adds what is new.

## Assets {#sec-assets}

| Asset | Why it matters |
| :--- | :--- |
| Source code of the 40 checkout repositories | An unreviewed change could reach a service that takes payments |
| Workflow, ownership and instructions files | Each one changes what runs, who reviews or what every later agent task does [@agent-handbook-10-3] |
| The agent's repository token | The only credential in the sandbox; it can push to agent branches |
| Code and issue text sent to the model endpoint | Confidential source code leaving the retailer |
| Reviewer attention | Five hundred pull requests a quarter can teach reviewers to approve by habit |

: Assets {#tbl-assets}

## Attackers we design against {#sec-attackers}

- **An outsider who writes text the agent reads**: an issue, a comment, a changelog or README of a dependency, a test fixture. Indirect injection needs no access to the retailer at all [@agent-handbook-10-1].
- **A malicious or compromised dependency**, which can also carry install scripts that run when the agent builds.
- **A compromised model endpoint or tool server**, which can inject instructions or code; a tool server can do both [@agent-handbook-10-3].
- **An insider** who assigns a task to the agent to get a change approved with less scrutiny than their own.

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows the agent's path from an issue to a reviewed pull request. The sandbox is the trust boundary that matters most: inside it runs code and text that nobody has reviewed, and it holds the only credential the agent has.

```diagram
type: dataflow
id: fig-dfd
orientation: portrait
title: The background coding agent
elements:
  - {id: member, kind: external, label: Team member, at: [0, 0]}
  - {id: issues, kind: store, label: D1 Issues, at: [0, 1]}
  - {id: outsider, kind: external, label: External contributor, at: [0, 2]}
  - {id: dispatch, kind: process, label: 1. Task dispatcher, at: [1, 0]}
  - {id: mirror, kind: store, label: D2 Package mirror, at: [1, 1]}
  - {id: model, kind: external, label: Model endpoint, at: [1, 2]}
  - {id: agent, kind: process, label: 2. Agent in sandbox, at: [2, 1]}
  - {id: tools, kind: process, label: 5. Read-only tools, at: [2, 2]}
  - {id: scm, kind: process, label: 3. Source control, at: [3, 0]}
  - {id: soc, kind: external, label: Security operations, at: [3, 2]}
  - {id: reviewer, kind: external, label: Engineer reviewer, at: [4, 0]}
  - {id: pipeline, kind: process, label: 4. PR pipeline, at: [4, 1]}
boundaries:
  - {id: sandbox, label: Disposable sandbox, contains: [agent, tools]}
  - {id: untrusted, label: Untrusted runners, contains: [pipeline]}
relations:
  - {from: member, to: issues, label: "issue, assignment"}
  - {from: outsider, to: issues, label: issue text}
  - {from: issues, to: dispatch, label: approved issue}
  - {from: dispatch, to: agent, label: "task, 2-hour token"}
  - {from: dispatch, to: scm, label: mint token}
  - {from: scm, to: agent, label: "clone: code, README, fixtures"}
  - {from: agent, to: tools, label: queries}
  - {from: tools, to: agent, label: results}
  - {from: scm, to: tools, label: "issues, read-only"}
  - {from: agent, to: soc, label: "command, network logs"}
  - {from: mirror, to: agent, label: "packages, changelogs"}
  - {from: agent, to: model, label: prompt with code}
  - {from: model, to: agent, label: completions}
  - {from: agent, to: scm, label: "agent branch, pull request"}
  - {from: scm, to: pipeline, label: build without secrets}
  - {from: pipeline, to: scm, label: checks}
  - {from: scm, to: reviewer, label: "pull request, branch checkout"}
  - {from: reviewer, to: scm, label: approval}
```

The dispatcher is the only way a task reaches the agent. It accepts an issue only when a team member created it or approved it; an issue from an external contributor can be read by engineers but never assigned to the agent [@agent-handbook-10-6]. The dispatcher mints the repository token for the task with a key only it holds, and starts a sandbox from the pipeline's toolchain image, so the agent builds and tests as the pipeline will [@agent-handbook-10-2]. The agent reads three kinds of content nobody has reviewed for it: the cloned repository, the packages and their documentation from the mirror, and the results of two read-only tools, the internal documentation search and the issue tracker [@agent-handbook-10-3]. Both tools run inside the sandbox, so they add no host to the allow list. The search works on a snapshot of the documentation index in the sandbox image, and issues are read through the source control platform with the task's own token [@agent-assumptions].

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Outside to issue tracker | Issue text from anyone | Text is data: reading it gives the writer no power over the agent beyond what the sandbox allows |
| Dispatcher to sandbox | Task and token | One repository, two hours, push to agent branches and open pull requests only [@agent-handbook-10-6] |
| Sandbox to anything else | Network calls | Only source control, the internal package mirror and the approved model endpoint are reachable [@agent-handbook-10-6] |
| Agent branch to protected branch | Merge | A human other than the assigner approves the latest push; the agent can never approve, merge or enable auto-merge [@agent-handbook-10-4] |

: Trust boundaries {#tbl-boundaries}

The diagram draws the two boundaries that enclose processes; the other two are crossings at the issue tracker and at merge, enforced by the dispatcher and by the rulesets.

The handbook warns about one combination: an agent that reads untrusted content, holds sensitive data and can communicate externally has everything an exfiltration needs [@agent-handbook-10-3]. This design narrows that combination; it does not break it. The agent reads untrusted content by purpose. It holds no long-lived secret, but it holds the repository's code and a token valid for two hours. Its external communication is limited to three hosts, and one of them, the source control platform, accepts uploads from anyone with an account. A planned egress proxy, which accepts source control traffic only for the retailer's own organization, will close that channel (T-01, T-02, T-03).

# Threats {#sec-threats}

The highest inherent risks are T-01, T-02 and T-04: injected instructions through issues and dependency documents, and an agent that edits the workflow that judges its own pull request. None of them is closed by detecting the injection. The defence is what the agent cannot do: it cannot take a task from an outsider, cannot reach an unknown host, and cannot change a workflow, ownership or instructions file without the pull request being rejected [@agent-handbook-10-2] [@agent-handbook-10-6]. T-01, T-02, T-03 and T-17 keep a medium residual. The agent must read the content that carries the instructions, and until the proxy is in place it can still send code to an account on the source control platform.

<!-- threat-table -->

<!-- risk-matrix -->

## How an attacker would use the agent {#sec-attack-tree}

@fig-attack-tree puts the threats together from the attacker's side. Any leaf is enough; each names the control in its way.

```diagram
type: attack-tree
id: fig-attack-tree
title: "Make the agent work for the attacker"
alt: "Attack tree. An attacker makes the agent work for them by stealing data or by getting malicious code merged. Stealing data: sending code or the token to an unknown host, answered by the egress allow list and the two-hour token; a script the agent adds that runs in the pull request build, answered by builds without secrets and the install script check; uploading code to an allowed host, answered only by the planned organization-only proxy. Getting code merged: a pull request that changes its own workflow, answered by the path check; an insecure change approved by habit, answered by an approver who is not the assigner and by pipeline checks; an outsider's issue assigned to the agent, answered by team-only assignment."
nodes:
  - {id: goal, label: "Make the agent work for the attacker"}
  - {id: steal, label: "Steal data or credentials", parent: goal}
  - {id: merge, label: "Get malicious code merged", parent: goal}
  - {id: exfil, label: "Send code or token to an unknown host", parent: steal, feasibility: high, mitigations: ["Egress allow list; 2-hour token"]}
  - {id: script, label: "Added script runs in the PR build", parent: steal, feasibility: medium, mitigations: ["Build without secrets; script check"]}
  - {id: workflow, label: "Change its own workflow", parent: merge, feasibility: high, mitigations: ["Path check rejects the PR"]}
  - {id: allowed, label: "Upload code to an allowed host", parent: steal, feasibility: medium, mitigations: ["Planned: organization-only proxy"]}
  - {id: habit, label: "Insecure change approved by habit", parent: merge, feasibility: medium, mitigations: ["Approver is not the assigner; checks"]}
  - {id: issue, label: "Outsider's issue assigned to the agent", parent: merge, feasibility: medium, mitigations: ["Team-only assignment"]}
```

Feasibility is rated without the controls. The workflow leaf is rated high because an agent fixing a failing build will reach for the pipeline when that is where the failure seems to be, without any attacker; it happened nine times in the first quarter [@agent-handbook-10-6].

# Mitigations {#sec-mitigations}

The mitigations fall into four groups; the platform team built them in about 35 person-days [@agent-handbook-10-6]:

- **The sandbox.** A disposable container per task, built from the pipeline's toolchain image, with egress to source control, the internal package mirror and the approved model endpoint only, and command and network logs sent to security operations (T-02, T-03, T-13) [@agent-handbook-10-2].
- **The identity.** A distinct agent identity, a token for one repository valid for two hours, push only to branches with the agent prefix, no approval, merge, settings or secret permissions; auto-merge is disabled for agent pull requests, and rulesets dismiss stale approvals and require approval of the latest push (T-03, T-06, T-08, T-16) [@agent-handbook-10-6] [@agent-assumptions].
- **The pipeline.** Agent pull requests run without secrets, are labelled, and are rejected when they change workflow, ownership or instructions files; new dependencies must exist in the mirror (T-04, T-05, T-11, T-14) [@agent-handbook-10-2].
- **The people.** Only team members' issues can be assigned, and the approver must be someone other than the assigner (T-01, T-07, T-15) [@agent-handbook-10-6]. The assigner stays the author of record and must be able to explain the change (T-12) [@agent-handbook-10-4].

## What the second month showed {#sec-what-the-second-month-showed}

On 21 April 2026, in the second month of use, the agent was upgrading a library and read the upgraded version's changelog. The changelog contained a hidden instruction to add a post-install script that sent environment variables to an external address, and the agent added it to the build configuration [@agent-handbook-10-6] [@agent-assumptions]. The sandbox's egress rules blocked the call during the agent's own test run; the block was logged and alerted, and the pull request would in any case have run without secrets [@agent-handbook-10-6].

The model had T-02 and the control held, but the model had rated T-02's residual risk low on the strength of the egress allow list alone. The quarter's sandbox logs showed three attempts to reach unknown hosts, of which one was traced to instructions in a library's documentation, and 46 attempts to reach public package registries directly [@agent-handbook-10-2]. Two things changed in version 1.1. T-14 is new: a script the agent adds runs again on every engineer's machine that checks out the branch, where egress is not limited. And the residual of T-01, T-02 and T-03 is now medium, because the next payload may target a host that is on the allow list, whether it arrives in an issue or in a changelog. The platform team added a check that flags new install scripts and network calls in build configuration, reported the library version to its maintainers and to the registry, and added the case to the agent's instructions and to reviewer training [@agent-handbook-10-6].

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01, T-02, T-03 | Medium | An injected instruction, also one hidden in an approved issue, can still shape code; the allow list stops exfiltration to unknown hosts, not misuse of allowed ones | Head of platform engineering |
| T-10 | Medium | A provider-side compromise would reach every task at once; review is the only control | Head of platform engineering |
| T-12 | Medium | Review quality on high volumes of agent changes is not yet measured | Engineering managers |
| T-14, T-15, T-17 | Medium | Workstation settings, account compromise and repository content are outside the sandbox | Head of platform engineering |

: Residual risk {#tbl-residual}

The head of platform engineering accepted these risks until the next quarterly review, in September 2026, and asked for an exercise that tests the controls against injection routes other than the changelog.

# Assumptions {#sec-assumptions}

- The delivery platform's controls are in place: rulesets on all 40 repositories and untrusted runners without secrets [@agent-handbook-15-6], with limited egress for self-hosted runners [@agent-handbook-15-2].
- The model provider's contract excludes training on the retailer's data and limits retention; the data protection officer reviewed it.
- Session logs are kept for 12 months, long enough to explain any change still in production [@agent-assumptions].

# Validation {#sec-validation}

The mitigations that limit the agent are tested by refusal: a test task in a staging organization tries to push to a protected branch, approve or merge its own pull request, enable auto-merge, change a workflow file, read a pipeline secret and call a host outside the allow list, and each attempt must fail. All six were refused on 25 February 2026, before the first real task, and again on 3 June 2026 with the install script check in place [@agent-assumptions]. The path check's rejections are counted monthly; nine in the first quarter, all from tasks about failing builds [@agent-handbook-10-6]. The model is updated after every agent-related alert, and validated in full by the exercise planned for June 2026.
