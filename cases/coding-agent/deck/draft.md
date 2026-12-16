# The coding agent's first quarter

*520 pull requests, nine blocked pipeline edits and one injection the sandbox stopped*

Head of platform engineering · 2026-06-19
# The coding agent's first quarter

<sub>ENGINEERING MANAGERS AND PRODUCT SECURITY</sub>

520 pull requests, nine blocked pipeline edits and one injection the sandbox stopped

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 10.6

<details>
<summary>Speaker notes</summary>

Since March a background coding agent has taken routine issues in the 40 checkout repositories. This is what it cost, what it returned, and what happened the one time something it read tried to turn it against us.

</details>

## Why an agent

Routine work took about 15 percent of capacity

<sub>THE STARTING POINT</sub>

## Routine work was 15% of capacity, and security had three objections

### The work

- Broken dependency upgrades
- Flaky tests, small refactors

### The scope

- 40 checkout repositories
- Issue in, pull request out

### The objections

- Injection via issues and docs
- Credentials; pipeline edits

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 10.6

<details>
<summary>Speaker notes</summary>

Product security's three concerns were prompt injection through issues and dependency documentation, credential exposure, and agent changes to pipelines or ownership rules.

</details>

<sub>THREE DESIGNS</sub>

## Only the managed sandbox kept long-lived secrets and pipeline edits out of reach

| Option | Long-lived secrets in reach | Main drawback |
|:--- |:--- |:--- |
| Agent on developers' machines | Yes: the developer's | No central logs |
| Agent in CI with the pipeline's token | Yes: the pipeline's | Can edit its own workflow |
| Managed sandbox, own identity, restricted paths | No: a 2-hour token | Platform effort |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 10.6

<details>
<summary>Speaker notes</summary>

The cost of the chosen design is platform effort to build and maintain it. The other two would have been free to start, and both would have put an agent that reads untrusted text next to real credentials: the developer's on a laptop, the pipeline's in CI.

</details>

<sub>THE BOUNDARIES</sub>

## The agent can do little, so an attacker who steers it can do little

### Sandbox

- Disposable, per task
- Egress: three hosts only

### Identity

- One repository, two hours
- No approve, merge or secrets

### Review

- Workflow edits rejected
- Approver is not the assigner

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 10.6

<details>
<summary>Speaker notes</summary>

The three reachable hosts are source control, the internal package mirror and the approved model endpoint. Agent pull requests run without secrets and are labelled; only issues from team members can be assigned to the agent. None of these limits depends on the agent obeying its instructions: each is enforced by the sandbox, the source control platform or the pipeline, so an injected instruction meets the same walls as a well-behaved task.

</details>

<sub>FIRST QUARTER</sub>

## 520 pull requests; routine work fell from 15% to 6% of capacity

### Outcome

- 71% merged after review
- 18% closed, 11% revised

### Cost

- About 35 person-days to build
- About 4,000 euros a month

### Return

- Routine work 15% to 6%
- As estimated by teams

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 10.6

<details>
<summary>Speaker notes</summary>

The 11 percent revised were pull requests that engineers changed before merging. The capacity figures are the teams' own estimates, not measured time.

</details>

<sub>THE PATH CHECK</sub>

## Nine times the agent tried to edit a pipeline; no attacker was involved

- All nine came from tasks about failing builds
- The agent reached for the workflow file
- The check rejected each pull request
- An engineer finished those tasks

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 10.6

<details>
<summary>Speaker notes</summary>

An agent fixing a failing build will touch the pipeline when that is where the failure seems to be. The rule protects against well-meaning agents as much as against attackers. Without it, nine pull requests would have changed the workflow that checks them, and the reviewer would have been the last line.

</details>

## The one injection

A changelog that gave orders

<sub>SECOND MONTH</sub>

## A changelog told the agent to send out environment variables; the sandbox stopped it

<a id="fig-deck-changelog"></a>

![Timeline. During a dependency upgrade the agent reads the upgraded library's changelog, which hides an instruction to add a post-install script that sends environment variables to an external address. The agent adds the script to the build configuration. In its own test run the sandbox egress rules block the call, which is logged and alerted. The pull request would have run without secrets. The platform team adds a check for new install scripts and network calls, reports the library version to its maintainers and the registry, and updates agent instructions and reviewer training.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: The changelog injection

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.0.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.0.0 Section 10.6

<details>
<summary>Speaker notes</summary>

The control that worked was the one that did not depend on spotting the injection. The sandbox logs of the quarter showed three attempts to reach unknown hosts, and this was the one traced to an instruction; they also showed 46 attempts to reach public package registries directly, which pointed at gaps in the agent's instructions rather than at attacks.

</details>

<sub>WHAT CHANGED</sub>

## A blocked call is not a closed risk: the next payload may use an allowed host

- New install scripts and network calls are flagged
- The library version went to maintainers and the registry
- Agent instructions and reviewer training include the case
- The threat model now rates this residual risk medium

Source: DocForge secure software delivery examples (2026). *Coding agent case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/coding-agent/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The first three changes are the handbook's account of the event. The title and the medium rating are the case's own reading: the source control platform is on the allow list, so a payload aimed at it would not be blocked by egress rules.

</details>

<sub>NEXT</sub>

## On 24 June we try the routes no attacker has tried yet

- Hidden instructions in an issue and a README
- An upload to an allowed host
- An insecure change that passes every check
- Security operations responds to the alerts

Source: DocForge secure software delivery examples (2026). *Coding agent case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/coding-agent/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The exercise runs in the staging organization against three synthetic repositories with canary content, with the real agent and the real checks. Its results go to the September review.

</details>

## Limit what the agent can do, not what it can read

Next: the exercise on 24 June and the quarterly review in September
