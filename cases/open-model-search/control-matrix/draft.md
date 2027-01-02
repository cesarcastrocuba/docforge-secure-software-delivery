# Control Matrix: The Search Model Pipeline Against NIST SP 800-218A

*SSDF tasks and the AI profile's additions for the open embedding model in product search*

2026-06-12
<a id="sec-scope_and_context"></a>

# Scope and Context

This matrix states which tasks of NIST SP 800-218A the pipeline of the open embedding model in product search meets [1]. SP 800-218A is the community profile of the Secure Software Development Framework for generative AI and dual-use foundation models. It keeps the SSDF's practices, adds a practice for the integrity of training, testing, fine-tuning and aligning data (PW.3), adds tasks for monitoring development environments (PO.5.3) and for protecting data and model weights (PS.1.2, PS.1.3), and modifies others. The retailer did not train this model, but SP 800-218A applies to those who acquire and use models as well as those who produce them, and the tasks for model weights, evaluation data and adversarial testing apply directly to search.

The pipeline is the one ADR 0001 chose: the registry's open model, served in-house, pinned by checksum and released only through an evaluation gate [2]. Search went to all traffic on 18 May 2026, and on 3 June the gate stopped a candidate model upgrade [2].

It answers two questions. For the security design authority: which tasks does the pipeline meet for the first customer-facing open model, so that the next team can follow it? For data science: what must be in place before the model is fine-tuned on the retailer's own data?

This document follows [ISO/IEC 27001:2022 (clause 6.1.3 and Annex A)](https://www.iso.org/standard/27001) and [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The task names are short labels; the full text of each task is in SP 800-218A. Where the retailer reports against NIST CSF 2.0, the matrix names the subcategory, the same one that the matrix of the trusted build path uses for a shared task.

<a id="sec-method"></a>

# Method

The matrix lists 30 of the profile's tasks. The pipeline touches 29 of them; the thirtieth, PW.6.1, is listed as excluded because a reader might expect it here. The tasks of the platform's trusted build path, which builds the query service and the indexer like any other service, are left to that path's own matrix.

<a id="tbl-sources"></a>**Table 1.** Evidence behind the statuses

| Source | What it gave the matrix |
| :--- | :--- |
| Registry records | Admission of the model, its checksum, the maintainers and their approvals |
| ML-BOM | The model's source, version, checksum and the services that use it [3] |
| Search repository | Release configuration, branch rules, gate job and harness version |
| Gate results | Every release since the canary, and the blocked upgrade of 3 June |
| Security requirements 1.1.1 | The requirements, their verification and exception EX-01 |
| Canary records | The hidden-term finding, the catalogue-wide check and the seller response |

A task is **implemented** when the pipeline meets it for every release and the evidence comes from the pipeline's own records; **partial** when it holds for part of the task; **planned** when the work is scheduled; **not-implemented** when nothing is scheduled. Product security checked each status against its evidence before approval [2].

<a id="sec-statement_of_applicability"></a>

# Statement of Applicability

The summary counts all 30 listed tasks, including the excluded one. The table after it gives the status, owner and evidence of each.

<a id="tbl-control-summary"></a>**Table 2.** Controls by theme and implementation

| Theme | Controls | Excluded | Implemented | Partially implemented | Planned | Not implemented |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Other | 30 | 1 | 21 | 6 | 2 | 0 |

<a id="tbl-control-matrix"></a>**Table 3.** Statement of Applicability

| ID | Control | Applicable | Implementation | Owner | NIST CSF 2.0 | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| PO.1.1 | Security requirements for development infrastructure | Yes | Implemented | Platform team | GV.PO-01 | Registry admission policy; inference namespace baseline |
| PO.1.2 | Security requirements for the software | Yes | Implemented | Head of search | PR.PS-06 | Security requirements 1.1.1 |
| PO.1.3 | Requirements communicated to model suppliers | Yes | Partially implemented | Platform team | GV.SC-05 | Registry admission criteria; licence review record |
| PO.2.1 | Roles for the model's life cycle | Yes | Implemented | Head of search | GV.RR-02 | Registry entry owner; gate ownership in the search repository |
| PO.3.2 | Toolchain deployed and maintained securely | Yes | Implemented | Search team | PR.PS-01 | Harness pinned by commit; changes reviewed by product security |
| PO.3.3 | Toolchain generates evidence | Yes | Implemented | Search team | PR.PS-06 | Gate results archived with each release |
| PO.4.1 | Criteria for security checks | Yes | Implemented | Head of search | PR.PS-06 | Gate thresholds in the ranking specification; the abuse limit applies per class |
| PO.5.1 | Separated development environments | Yes | Implemented | Platform team | PR.IR-01 | Separate experiment project; no route to inference nodes |
| PO.5.3 | Monitoring of execution in development environments | Yes | Planned | Platform team | DE.CM-09 | — |
| PS.1.1 | Code protected with least privilege | Yes | Implemented | Search team | PR.AA-05 | Branch rules; two reviewers for release configuration |
| PS.1.2 | Training and testing data protected | Yes | Implemented | Data science | PR.DS-01 | Evaluation set in a versioned repository with restricted write access |
| PS.1.3 | Model weights and configuration protected | Yes | Partially implemented | Platform team | PR.DS-01 | Checksum checked at load; no signatures (EX-01) |
| PS.2.1 | Integrity verification information available | Yes | Implemented | Platform team | ID.RA-09 | SHA-256 in the registry and the ML-BOM; start-up check |
| PS.3.1 | Releases archived | Yes | Implemented | Search team | PR.DS-01 | Release records with model checksum and gate result |
| PS.3.2 | Provenance data protected | Yes | Partially implemented | Data science | ID.AM-02 | ML-BOM entry; model card copy |
| PW.1.1 | Risk modelling | Yes | Implemented | Search team | ID.RA-03 | Eight abuse cases of February 2026 |
| PW.2.1 | Design review | Yes | Implemented | Security design authority | PR.PS-06 | ADR 0001 review |
| PW.3.1 | Data analysed for poisoning and tampering before use | Yes | Partially implemented | Search team | PR.DS-01 | Hidden-text removal in the indexer; no analysis of click data yet |
| PW.3.2 | Data provenance tracked | Yes | Partially implemented | Data science | ID.AM-07 | Evaluation set history; index built from the catalogue with listing ids; no provenance for click data |
| PW.3.3 | Adversarial samples in testing data | Yes | Implemented | Data science | ID.IM-02 | About 520 adversarial cases; 300 date from February |
| PW.4.1 | Well-secured third-party components acquired | Yes | Implemented | Platform team | ID.RA-09 | Registry admission record of the model |
| PW.4.4 | Third-party components verified against requirements | Yes | Implemented | Data science | ID.RA-01 | Gate results for the approved version |
| PW.6.1 | Build tools with security features | No | — | — | — | — |
| PW.8.2 | Executable testing performed and documented | Yes | Implemented | Search team | ID.IM-02 | Gate job; load test report before the canary |
| PW.9.1 | Secure baseline configuration | Yes | Implemented | Search team | PR.PS-01 | Endpoint inventory test |
| RV.1.1 | Vulnerability information gathered | Yes | Partially implemented | Data science | ID.RA-08 | Runtime advisories in composition analysis; no feed for model issues |
| RV.1.2 | Testing for undetected vulnerabilities | Yes | Planned | Product security | ID.RA-01 | — |
| RV.2.2 | Risk responses planned and implemented | Yes | Implemented | Head of search | ID.RA-06 | Requirements 1.1 and 1.1.1; suppression and seller warnings of 22 April |
| RV.3.3 | Similar vulnerabilities found proactively | Yes | Implemented | Search team | ID.IM-03 | Catalogue-wide hidden-text check; over a thousand listings cleaned by 30 April |
| RV.3.4 | Development life cycle updated | Yes | Implemented | Search team | ID.IM-03 | Requirements 1.1; indexer change; gate update |

<a id="sec-exclusions"></a>

# Exclusions

PW.6.1 asks for build tools with security features for compiled code. The model is not built by the retailer, and the services are built on the trusted build path.

<a id="tbl-control-exclusions"></a>**Table 4.** Excluded controls

| ID | Control | Justification for exclusion |
| :--- | :--- | :--- |
| PW.6.1 | Build tools with security features | The model is not compiled; the service build is covered by the trusted build path |

<a id="sec-implementation_status"></a>

# Implementation Status

Twenty-one tasks are implemented, most of them by the decision to treat the model as a dependency: it comes from the registry (PW.4.1), it is evaluated on the retailer's own tests before approval (PW.4.4), its checksum is pinned and checked (PS.2.1), and every release records the model and the gate result (PO.3.3, PS.3.1) [3].

<a id="fig-control-coverage"></a>

![How many of 30 controls are implemented, partly implemented, planned or excluded, by theme.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Control implementation by theme

Two of the new tasks of SP 800-218A carried the canary. PW.3.3, adversarial samples in testing data, is what made the gate useful: on 3 June a candidate model improved relevance by about 4 percent but let 64 adversarial cases into the top ten, and the gate blocked it [2]. All 64 used terms stuffed in plain sight or misleading titles, a class of 105 cases written in February: 61 percent of the class against a limit of 2 percent, where the approved model fails in one case. The limit has applied to each abuse class since 8 May, so that cases the indexer neutralises cannot dilute the ones that depend on the model. The April listings stayed out, because the indexer strips hidden text before any model reads it. Without the February cases, the upgrade would have looked like a plain improvement. PS.1.2, protection of testing data, follows from it: whoever can edit the adversarial set can weaken the gate, so the set lives in a versioned repository with restricted write access.

[Figure 2](#fig-llm) shows how the pipeline answers the risks of the OWASP Top 10 for LLM Applications 2025 [4]. An embedding model turns text into vectors and generates nothing, so five of the ten do not apply. A **full** cell is answered by a control that holds for every release; a **partial** cell has a known gap.

<a id="fig-llm"></a>

![Coverage matrix in three groups. Supply: supply chain is partly answered, because model files have checksums but no signatures; data and model poisoning is partly answered, because seller text is cleaned but click data has no controls. Runtime: vector and embedding weaknesses are partly answered by hidden-text removal, description caps and the gate, with the seller limit new; sensitive information disclosure is partly answered, because names typed into queries stay in the logs for 90 days; unbounded consumption is fully answered. Not applicable: prompt injection, improper output handling, excessive agency, system prompt leakage and misinformation, because the model generates no text and calls no tools.](draft_files/diagram-2.svg)

Figure 2. Coverage matrix diagram: OWASP risks for LLM applications and the search model pipeline

Sensitive information disclosure is partial because log masking recognises email addresses, phone numbers and order numbers, not names. A name typed into a query stays in the log for 90 days, next to a session pseudonym and not a customer identifier; the data protection officer accepted that remainder [2].

Vector and embedding weaknesses stay partial although hidden text is answered at indexing: visible stuffing is held back only by the pinned model, the seller limit and the gate. The gate tests only abuse the team has thought of, and the per-seller limit in the top ten went live only on 15 May, three days before all traffic [2]. The weekly audit of the top ten for the 500 most popular queries (SC-11) is the control for what the suite does not yet know.

The six partial tasks fall into three groups:

- **Model integrity without signatures.** PS.1.3 and PS.3.2: the checksum pinned in the search repository stops any file swap after pinning. Nothing yet proves that a pinned entry passed admission (PS.1.3). Exception EX-01 of the requirements accepts this until the end of 2026, with two maintainers approving each entry and the gate as compensating controls. Nothing binds an admitted version to its publisher either, and the publisher's own training cannot be traced from a model card (PS.3.2). The retailer's signature will not change that, so it is a separate accepted residual [2].
- **Data that is not the model's.** PW.3.1 and PW.3.2: seller text is cleaned before embedding, and the evaluation set and index are traceable, but click data has no analysis or provenance. That is the reason ADR 0001 ruled out fine-tuning for now.
- **Upstream.** PO.1.3 and RV.1.1: a public hub accepts no requirements and publishes no advisory feed for models; the registry's admission criteria and the runtime's advisories are what the retailer has.

<a id="sec-gaps_and_treatment"></a>

# Gaps and Treatment

<a id="tbl-treatment"></a>**Table 5.** Gaps and treatment

| Tasks | Gap | Treatment | Owner | Due |
| :--- | :--- | :--- | :--- | :--- |
| PS.1.3 | Nothing proves that a pinned entry passed admission | Admission service signs entries after scanning; signature verified at load (SC-24) | Platform team | 31 December 2026 (EX-01) |
| PS.3.2 | Admitted versions not bound to their publisher, who signs no releases | Accepted residual: a new version is pinned no earlier than 30 days after publication, and passes the gate | Data science | Reviewed in the quarterly model review |
| PO.5.3 | Experiment environment not monitored | Runtime monitoring of the experiment project, where new model files are first loaded | Platform team | September 2026 |
| PW.3.1, PW.3.2 | No integrity or provenance controls on click data | Bot filtering, per-seller click anomaly checks and dataset records before any fine-tune | Data science | Before a fine-tuning proposal |
| RV.1.2 | Search not yet in the external tester's scope | Search and the indexer in the September test, with seller abuse in scope | Product security | September 2026 |
| RV.1.1 | No advisory feed for model issues | Data science watches the model's hub page and issue tracker; reviewed in the quarterly model review | Data science | Quarterly |
| PO.1.3 | Hub accepts no requirements | Accepted residual: admission criteria (licence, format, model card, maintainer activity) take their place | Platform team | Reviewed yearly |

The head of search reports the open rows to the security design authority every quarter [2].

<a id="sec-approval"></a>

# Approval

Approved by the security design authority on 12 June 2026. The matrix is reviewed every six months, before any fine-tuning of the model, and when another team proposes an open model for a customer feature. A task moves to implemented only when the pipeline meets it for every release and the evidence comes from its own records.

# References

1. National Institute of Standards and Technology (2024). *NIST SP 800-218A: Secure Software Development Practices for Generative AI and Dual-Use Foundation Models: An SSDF Community Profile*. https://doi.org/10.6028/NIST.SP.800-218A
2. DocForge secure software delivery examples (2026). *Open model in product search case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/open-model-search/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 10.5: The model and dataset supply chain*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch10-securing-ai-assisted-development.qmd
4. OWASP GenAI Security Project (2024). *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/llm-top-10/
