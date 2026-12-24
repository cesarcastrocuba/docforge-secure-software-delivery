---
title: "Run the background coding agent in a managed sandbox with its own narrowly scoped identity"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-02-06"
decision_makers:
  - "Head of platform engineering"
  - "Security design authority"
consulted:
  - "Product security"
  - "Engineering managers of the checkout product line"
  - "Data protection officer"
informed:
  - "Security operations"
  - "All checkout engineers"
tags:
  - "ai-assisted-development"
  - "agents"
  - "ci-cd"
language: "en"
---

# Context and Problem Statement {#sec-context}

Routine work takes about 15 percent of the capacity of the checkout teams: dependency upgrades that break builds, flaky test fixes and small refactorings requested in issues [@agent-handbook-10-6]. The platform team wants a background coding agent to take that work in the 40 checkout repositories, starting from an issue and ending with a pull request. Nobody watches a background agent while it works, which makes it the clearest case for strong boundaries [@agent-handbook-10-2].

Product security has three concerns: prompt injection through issues and dependency documentation, credential exposure, and agent changes to pipelines or ownership rules [@agent-handbook-10-6]. Prompt injection has no complete technical defence; the controls that work limit what the agent can do, so that anything it does would be acceptable if an attacker directed it [@agent-handbook-10-1].

Where should the agent run, and with which identity and permissions, so that the teams get their capacity back without giving whoever writes an issue or a changelog a way into checkout?

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

In order of weight:

- The agent holds no long-lived secret it could be tricked into sending out, and reaches as few hosts as possible [@agent-handbook-10-3].
- The agent cannot change what judges its own work: workflow, ownership and instructions files, branch protection, approvals [@agent-handbook-10-2].
- Every change is attributable to the agent, to a session and to the human who asked for it [@agent-handbook-10-4].
- The agent builds and tests exactly as the pipeline does, so its pull requests pass for the right reasons.
- The platform team of eight [@agent-handbook-15-6] can build it in the first quarter of 2026 and run it alongside its other work [@agent-assumptions].

# Considered Options {#sec-considered_options}

1. Agent on developers' machines
2. Agent in CI with the pipeline's token
3. Managed sandbox, own identity, restricted paths

# Decision Outcome {#sec-decision_outcome}

Chosen option: "Managed sandbox, own identity, restricted paths", because it is the only option in which a successful injection reaches neither a long-lived secret nor the workflow that checks the agent's change [@agent-handbook-10-6].

- **Sandbox.** Each task runs in a disposable container built from the pipeline's toolchain image, with egress to source control, the internal package mirror and the approved model endpoint only. Command and network logs go to security operations [@agent-handbook-10-6] [@agent-handbook-10-2].
- **Identity.** A dedicated agent identity gets a token for one repository, valid for two hours, that can push to branches with the agent prefix and open pull requests, but cannot approve, merge, change branch protection or read pipeline secrets [@agent-handbook-10-6]. Auto-merge is disabled for agent pull requests, and the rulesets dismiss stale approvals and require approval of the latest push, so nothing the agent pushes after an approval lands unreviewed [@agent-assumptions].
- **Pipeline.** A check rejects agent pull requests that change workflow files, ownership files or instructions files. Agent pull requests run without secrets and are labelled [@agent-handbook-10-6].
- **Tools.** The agent may use two tools in read-only mode, the internal documentation search and the issue tracker [@agent-handbook-10-3]. Both run inside the sandbox: the search on a snapshot of the index in the image, the issue tracker through the source control platform. They add no host to the allow list [@agent-assumptions].
- **People.** Only issues created or approved by team members can be assigned to the agent. An agent pull request needs approval from a human other than the person who assigned the issue, who remains the author of record [@agent-handbook-10-6] [@agent-handbook-10-4].

## Consequences {#sec-consequences}

- Good, because an injected change can reach checkout only as a pull request on an agent branch, built without secrets, that a second human must approve.
- Good, because the agent uses a distinct identity, so its actions are separate from any developer's in the audit log and the platform's rulesets apply to it like to any other identity [@agent-handbook-10-2].
- Good, because the sandbox image is the pipeline's image, so a change that passes in the sandbox passes in the pipeline for the same reasons.
- Bad, because the platform team builds and maintains the sandbox, the identity and the checks; the build is estimated at about 40 person-days, three engineers full time from this decision to the end of February [@agent-assumptions].
- Bad, because an agent that cannot touch workflow files cannot finish tasks whose real fix is in the pipeline; an engineer has to take those over.
- Bad, because one of the three reachable hosts, the source control platform, accepts uploads from any account. An injected script could copy the repository's code there. The threat model tracks this, and the platform team will look for a proxy that accepts traffic only for the retailer's own organization [@agent-assumptions].
- Neutral, because model and compute costs recur every month and must be weighed against the capacity returned; the decision is reviewed after the first quarter.

## Confirmation {#sec-confirmation}

Before the first real task, a test task in a staging organization must fail at each of these: pushing to a protected branch, approving or merging its own pull request, enabling auto-merge, changing a workflow file, reading a pipeline secret and calling a host outside the allow list [@agent-assumptions]. After the first quarter, the review compares merged, closed and revised pull requests, the change in routine work, and every blocked attempt, and decides whether to widen or narrow the agent's scope.

# Pros and Cons of the Options {#sec-pros_and_cons}

## Agent on developers' machines

Each developer runs the agent locally on issues assigned to them.

- Good, because it needs no platform work and developers can start tomorrow.
- Bad, because the agent runs next to the developer's cloud credentials, source control token and internal access, all of which an injected instruction could use [@agent-handbook-10-1].
- Bad, because there are no central logs of what the agent did or called [@agent-handbook-10-6].

## Agent in CI with the pipeline's token

The agent runs as a pipeline job with the permissions pipelines already have.

- Good, because the pipeline already has the toolchain, runners and logs.
- Bad, because the pipeline's token is far broader than a task needs, and the agent could edit the workflow that runs it [@agent-handbook-10-6].
- Bad, because a job running on the trusted runner group would put untrusted text next to deployment credentials, which the platform's hardening removed [@agent-handbook-15-6].

## Managed sandbox, own identity, restricted paths

A disposable sandbox per task, an agent identity limited to branches, and sensitive paths blocked.

- Good, because it narrows the combination of untrusted input, sensitive data and external communication that exfiltration needs: no long-lived secret, one repository for two hours, three reachable hosts [@agent-handbook-10-3]. It does not remove it, as the consequences record.
- Good, because every limit is enforced by the platform, not by the agent's instructions.
- Bad, because it costs platform effort to build and maintain [@agent-handbook-10-6].

# More Information {#sec-more_information}

The threat model of the agent, version 1.0 of 23 January 2026, lists the threats this decision answers; it was approved two weeks before this decision. The decision is revisited if the agent is given any task outside the 40 checkout repositories, any write permission beyond agent branches, or any connected tool beyond the two read-only tools [@agent-handbook-10-3].
