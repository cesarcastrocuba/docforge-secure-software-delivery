---
title: "Control Matrix: The Search Model Pipeline Against NIST SP 800-218A"
subtitle: "SSDF tasks and the AI profile's additions for the open embedding model in product search"
doc_type: "control-matrix"
scope: "The pipeline that takes the open embedding model from the internal registry to product search: registry entry, experiment environment, evaluation set and gate, release configuration, inference nodes, indexer and query service"
framework: "other"
version: "1.0.0"
status: "Approved"
owner: "Head of search"
review_date: "2026-12-12"
language: "en"
date: "2026-06-12"
data:
  controls: "data/controls.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Head of search"
  reviewers:
    - "Product security"
    - "Platform team"
    - "Data science lead"
  approvers:
    - "Security design authority"
  history:
    - version: "1.0.0"
      date: "2026-06-12"
      author: "Head of search"
      changes: "SSDF and SP 800-218A status of the search model pipeline after all traffic and the blocked upgrade of 3 June"
---

# Scope and Context {#sec-scope_and_context}

This matrix states which tasks of NIST SP 800-218A the pipeline of the open embedding model in product search meets [@srch-sp800-218a]. SP 800-218A is the community profile of the Secure Software Development Framework for generative AI and dual-use foundation models. It keeps the SSDF's practices, adds a practice for the integrity of training, testing, fine-tuning and aligning data (PW.3), adds tasks for monitoring development environments (PO.5.3) and for protecting data and model weights (PS.1.2, PS.1.3), and modifies others. The retailer did not train this model, but SP 800-218A applies to those who acquire and use models as well as those who produce them, and the tasks for model weights, evaluation data and adversarial testing apply directly to search.

The pipeline is the one ADR 0001 chose: the registry's open model, served in-house, pinned by checksum and released only through an evaluation gate [@srch-assumptions]. Search went to all traffic on 18 May 2026, and on 3 June the gate stopped a candidate model upgrade [@srch-assumptions].

It answers two questions. For the security design authority: which tasks does the pipeline meet for the first customer-facing open model, so that the next team can follow it? For data science: what must be in place before the model is fine-tuned on the retailer's own data?

<!-- standards -->

The task names are short labels; the full text of each task is in SP 800-218A. Where the retailer reports against NIST CSF 2.0, the matrix names the subcategory, the same one that the matrix of the trusted build path uses for a shared task.

# Method {#sec-method}

The matrix lists 30 of the profile's tasks. The pipeline touches 29 of them; the thirtieth, PW.6.1, is listed as excluded because a reader might expect it here. The tasks of the platform's trusted build path, which builds the query service and the indexer like any other service, are left to that path's own matrix.

| Source | What it gave the matrix |
| :--- | :--- |
| Registry records | Admission of the model, its checksum, the maintainers and their approvals |
| ML-BOM | The model's source, version, checksum and the services that use it [@srch-handbook-10-5] |
| Search repository | Release configuration, branch rules, gate job and harness version |
| Gate results | Every release since the canary, and the blocked upgrade of 3 June |
| Security requirements 1.1.1 | The requirements, their verification and exception EX-01 |
| Canary records | The hidden-term finding, the catalogue-wide check and the seller response |

: Evidence behind the statuses {#tbl-sources}

A task is **implemented** when the pipeline meets it for every release and the evidence comes from the pipeline's own records; **partial** when it holds for part of the task; **planned** when the work is scheduled; **not-implemented** when nothing is scheduled. Product security checked each status against its evidence before approval [@srch-assumptions].

# Statement of Applicability {#sec-statement_of_applicability}

The summary counts all 30 listed tasks, including the excluded one. The table after it gives the status, owner and evidence of each.

<!-- control-summary -->

<!-- control-matrix -->

# Exclusions {#sec-exclusions}

PW.6.1 asks for build tools with security features for compiled code. The model is not built by the retailer, and the services are built on the trusted build path.

<!-- control-exclusions -->

# Implementation Status {#sec-implementation_status}

Twenty-one tasks are implemented, most of them by the decision to treat the model as a dependency: it comes from the registry (PW.4.1), it is evaluated on the retailer's own tests before approval (PW.4.4), its checksum is pinned and checked (PS.2.1), and every release records the model and the gate result (PO.3.3, PS.3.1) [@srch-handbook-10-5].

<!-- control-coverage -->

Two of the new tasks of SP 800-218A carried the canary. PW.3.3, adversarial samples in testing data, is what made the gate useful: on 3 June a candidate model improved relevance by about 4 percent but let 64 adversarial cases into the top ten, and the gate blocked it [@srch-assumptions]. All 64 used terms stuffed in plain sight or misleading titles, a class of 105 cases written in February: 61 percent of the class against a limit of 2 percent, where the approved model fails in one case. The limit has applied to each abuse class since 8 May, so that cases the indexer neutralises cannot dilute the ones that depend on the model. The April listings stayed out, because the indexer strips hidden text before any model reads it. Without the February cases, the upgrade would have looked like a plain improvement. PS.1.2, protection of testing data, follows from it: whoever can edit the adversarial set can weaken the gate, so the set lives in a versioned repository with restricted write access.

@fig-llm shows how the pipeline answers the risks of the OWASP Top 10 for LLM Applications 2025 [@srch-owasp-llm]. An embedding model turns text into vectors and generates nothing, so five of the ten do not apply. A **full** cell is answered by a control that holds for every release; a **partial** cell has a known gap.

```diagram
type: coverage-matrix
id: fig-llm
title: "OWASP risks for LLM applications and the search model pipeline"
alt: "Coverage matrix in three groups. Supply: supply chain is partly answered, because model files have checksums but no signatures; data and model poisoning is partly answered, because seller text is cleaned but click data has no controls. Runtime: vector and embedding weaknesses are partly answered by hidden-text removal, description caps and the gate, with the seller limit new; sensitive information disclosure is partly answered, because names typed into queries stay in the logs for 90 days; unbounded consumption is fully answered. Not applicable: prompt injection, improper output handling, excessive agency, system prompt leakage and misinformation, because the model generates no text and calls no tools."
legend: none
columns:
  - id: supply
    label: Supply
    items:
      - {label: "LLM03 Supply chain", coverage: partial}
      - {label: "LLM04 Data and model poisoning", coverage: partial}
  - id: runtime
    label: Runtime
    items:
      - {label: "LLM08 Vector and embedding weaknesses", coverage: partial}
      - {label: "LLM10 Unbounded consumption", coverage: full}
      - {label: "LLM02 Sensitive information disclosure", coverage: partial}
  - id: na
    label: No generated text or tools
    items:
      - {label: "LLM01 Prompt injection", coverage: not-applicable}
      - {label: "LLM05 Improper output handling", coverage: not-applicable}
      - {label: "LLM06 Excessive agency", coverage: not-applicable}
      - {label: "LLM07 System prompt leakage", coverage: not-applicable}
      - {label: "LLM09 Misinformation", coverage: not-applicable}
```

Sensitive information disclosure is partial because log masking recognises email addresses, phone numbers and order numbers, not names. A name typed into a query stays in the log for 90 days, next to a session pseudonym and not a customer identifier; the data protection officer accepted that remainder [@srch-assumptions].

Vector and embedding weaknesses stay partial although hidden text is answered at indexing: visible stuffing is held back only by the pinned model, the seller limit and the gate. The gate tests only abuse the team has thought of, and the per-seller limit in the top ten went live only on 15 May, three days before all traffic [@srch-assumptions]. The weekly audit of the top ten for the 500 most popular queries (SC-11) is the control for what the suite does not yet know.

The six partial tasks fall into three groups:

- **Model integrity without signatures.** PS.1.3 and PS.3.2: the checksum pinned in the search repository stops any file swap after pinning. Nothing yet proves that a pinned entry passed admission (PS.1.3). Exception EX-01 of the requirements accepts this until the end of 2026, with two maintainers approving each entry and the gate as compensating controls. Nothing binds an admitted version to its publisher either, and the publisher's own training cannot be traced from a model card (PS.3.2). The retailer's signature will not change that, so it is a separate accepted residual [@srch-assumptions].
- **Data that is not the model's.** PW.3.1 and PW.3.2: seller text is cleaned before embedding, and the evaluation set and index are traceable, but click data has no analysis or provenance. That is the reason ADR 0001 ruled out fine-tuning for now.
- **Upstream.** PO.1.3 and RV.1.1: a public hub accepts no requirements and publishes no advisory feed for models; the registry's admission criteria and the runtime's advisories are what the retailer has.

# Gaps and Treatment {#sec-gaps_and_treatment}

| Tasks | Gap | Treatment | Owner | Due |
| :--- | :--- | :--- | :--- | :--- |
| PS.1.3 | Nothing proves that a pinned entry passed admission | Admission service signs entries after scanning; signature verified at load (SC-24) | Platform team | 31 December 2026 (EX-01) |
| PS.3.2 | Admitted versions not bound to their publisher, who signs no releases | Accepted residual: a new version is pinned no earlier than 30 days after publication, and passes the gate | Data science | Reviewed in the quarterly model review |
| PO.5.3 | Experiment environment not monitored | Runtime monitoring of the experiment project, where new model files are first loaded | Platform team | September 2026 |
| PW.3.1, PW.3.2 | No integrity or provenance controls on click data | Bot filtering, per-seller click anomaly checks and dataset records before any fine-tune | Data science | Before a fine-tuning proposal |
| RV.1.2 | Search not yet in the external tester's scope | Search and the indexer in the September test, with seller abuse in scope | Product security | September 2026 |
| RV.1.1 | No advisory feed for model issues | Data science watches the model's hub page and issue tracker; reviewed in the quarterly model review | Data science | Quarterly |
| PO.1.3 | Hub accepts no requirements | Accepted residual: admission criteria (licence, format, model card, maintainer activity) take their place | Platform team | Reviewed yearly |

: Gaps and treatment {#tbl-treatment}

The head of search reports the open rows to the security design authority every quarter [@srch-assumptions].

# Approval {#sec-approval}

Approved by the security design authority on 12 June 2026. The matrix is reviewed every six months, before any fine-tuning of the model, and when another team proposes an open model for a customer feature. A task moves to implemented only when the pipeline meets it for every release and the evidence comes from its own records.
