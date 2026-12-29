# DocForge secure software delivery examples

Worked secure software delivery cases from the *Secure Software Delivery Handbook*, each with the documents a security team writes
for it, built with [DocForge](https://github.com/cesarcastrocuba/docforge) and its
security and architecture packs.

Every case happens in the handbook's reference retailer, Quillmere Retail Group, the same
fictitious company as the
[enterprise](https://github.com/cesarcastrocuba/docforge-enterprise-architecture),
[solutions](https://github.com/cesarcastrocuba/docforge-solutions-architecture) and
[software architecture](https://github.com/cesarcastrocuba/docforge-software-architecture)
examples, so the documents of one case are the context of the next.

The library has a case site for each of its handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), secure software delivery (this site) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

All eight cases are published. They share one company, one platform and one timeline, from the
delivery baseline of February 2024 to the emergency updates of October and November 2026.

| Case | The question | Documents |
| --- | --- | --- |
| [Baseline and plan of the secure delivery programme](cases/delivery-baseline/case.md) | Which paths can change what runs in checkout production, and what should a fixed budget fix first? | Threat model, gap analysis, roadmap, presentation |
| [A coding agent that opens pull requests](cases/coding-agent/case.md) | Where should a background coding agent run, and with which permissions, so that an injected instruction gets nothing more than a reviewed pull request? | Threat model, architecture decision record, exercise plan, presentation |
| [An open model in product search](cases/open-model-search/case.md) | How can an open model rank what customers see, when sellers write part of the text it reads and a new version can change every ranking without a code change? | ADR, security requirements, control matrix, presentation |
| [A critical library flaw across 60 components](cases/library-flaw/case.md) | How does the retailer find, protect and fix every affected component within its targets, and prove each fix? | Incident report, incident response playbook, vulnerability disclosure policy, presentation |
| [19 of 19: an emergency patch that was not running](cases/emergency-patch/case.md) | How does the retailer close a flaw in a runtime within hours, and know that the correction is running on every site? | Incident postmortem, architecture decision record, incident response playbook, presentation |
| [The delivery platform as tier 0](cases/platform-tier-zero/case.md) | How can the shared build and deployment platform get tier 0 controls without stopping 120 deployments a week? | Migration plan, detection specification, presentation |
| [Secure design of saved carts](cases/saved-carts/case.md) | Which requirements and abuse cases does a shared-cart feature need, and can the work fit two sprints before the sale? | Threat model, security requirements, architecture review, presentation |
| [Trusted builds for tier 1 services](cases/trusted-build/case.md) | How can a tier 1 service reach SLSA build level 3 without slower builds, in a way the next services can reuse? | Architecture decision record, reference architecture, control matrix, presentation |
