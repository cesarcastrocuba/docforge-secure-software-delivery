---
title: "Security Requirements: Semantic Product Search"
subtitle: "ASVS 5.0.0 level 2 requirements for the open embedding model in product search"
doc_type: "security-requirements"
system: "Semantic product search: the query service, the indexing pipeline, the embedding model served on the platform's inference nodes and the evaluation gate"
target_level: 2
asvs_version: "5.0.0"
version: "1.1.1"
status: "Approved"
owner: "Head of search"
language: "en"
date: "2026-05-15"
data:
  requirements: "data/requirements.csv"
document_control:
  version: "1.1.1"
  status: "Approved"
  owner: "Head of search"
  reviewers:
    - "Product security engineer"
    - "Data science lead"
    - "Marketplace team"
    - "Data protection officer"
  approvers:
    - "Security design authority"
  history:
    - version: "1.0.0"
      date: "2026-03-06"
      author: "Head of search"
      changes: "21 requirements from ADR 0001 and the abuse case session; acceptance criteria for the canary"
    - version: "1.1.0"
      date: "2026-05-08"
      author: "Head of search"
      changes: "After the hidden-term finding of 22 April: requirements renumbered by area; SC-09 and SC-10 restated; SC-11 and SC-12 new for description length and seller limits, SC-11 with the weekly audit; SC-24 new as a gap with exception EX-01; the 2 percent limit of the gate (SC-07, AC-03) set per abuse class"
    - version: "1.1.1"
      date: "2026-05-15"
      author: "Head of search"
      changes: "SC-12 met: the ranking service enforces the seller limit; publisher risk separated from EX-01; statuses before all traffic on 18 May"
---

# Scope {#sec-scope}

These requirements apply to semantic product search: the query service that embeds each customer query, the indexing pipeline that embeds every product, the open embedding model served on the platform's inference nodes, and the evaluation gate that releases any change to them [@srch-assumptions]. The keyword engine, recommendations and the internal tools that use the retailer's other two open models are out of scope.

<!-- standards -->

The requirement texts are the team's own words. The ASVS column gives the requirement each traces to [@srch-asvs]. ASVS has no chapter for machine learning, so the model's supply chain is traced to its requirements for third-party components: an inventory from trusted sources (V15.1.2), components from the expected repository (V15.2.4), risky components and their isolation (V15.1.4, V15.2.5) and how components are updated (V15.1.1). A model is treated as a dependency like any other [@srch-handbook-10-5]. The evaluation gate (SC-07) and the weekly audit of the top ten (in SC-11) go beyond ASVS. The gate is traced to the update requirement because it governs how the model is updated, and the audit to the documented limits it checks, but nothing in ASVS asks for either.

## How the set was built {#sec-selection}

The set has four sources. A new external interface triggers a review of requirements with product security, as it did when the order service opened its interface to marketplace partners [@srch-handbook-3-2]; semantic search was reviewed the same way.

1. **The decision record.** ADR 0001 chose to serve the registry's open model pinned by checksum and gated by evaluation: SC-01 to SC-04, SC-07, SC-08, SC-13, SC-14 and SC-16.
2. **The catalogue.** Product security's requirements for a service that handles personal data gave SC-05, SC-06, SC-15 and SC-17 to SC-23: model reviews, dependencies, anti-automation, query injection, logs, network and endpoints.
3. **The abuse case session.** The search team's champion, a product security engineer, a data scientist and a marketplace analyst listed eight abuse cases in February [@srch-assumptions]: SC-09 and SC-10.
4. **The canary.** Version 1.1 adds what the hidden-term finding of 22 April showed: SC-11, SC-12 and SC-24 [@srch-assumptions].

The table gives today's answer to each abuse case. In version 1.0, A-02 had none beyond the weekly audit of the top ten.

| Abuse case | Who | Requirement |
| :--- | :--- | :--- |
| A-01 A seller hides or stuffs popular search terms in a description, or writes a misleading title, to rank for them | Marketplace seller | SC-07, SC-09, SC-10, SC-11, SC-12 |
| A-02 A seller floods results with near-identical listings | Marketplace seller | SC-12 |
| A-03 A swapped model file, or a malicious version admitted to the registry and then pinned, changes every ranking | Insider, compromised maintainer account or compromised publisher | SC-02, SC-03, SC-07, SC-24; the publisher side is an accepted residual (@sec-exceptions) |
| A-04 A model upgrade quietly brings back an abuse that was fixed | Nobody, by accident | SC-07, SC-08 |
| A-05 Long or crafted queries exhaust inference capacity at peak | Automated client | SC-13, SC-14, SC-15 |
| A-06 A competitor scrapes the catalogue through search | Automated client | SC-15 |
| A-07 Customers' typed emails and order numbers end up in logs or training data | Nobody, by accident | SC-18, SC-19, SC-20 |
| A-08 The embedding service is used to embed arbitrary text, revealing the model's behaviour | External attacker | SC-23 |

: Abuse cases and the requirements that answer them {#tbl-abuse}

An embedding model does not follow instructions, so the classic prompt injection of a chat assistant does not apply: no hidden text can make it do something. Hidden text can, however, move a vector, and so move a listing up the ranking. That is data poisoning of the index rather than of the model, and the OWASP list for LLM applications names it beside the weaknesses of vector stores [@srch-owasp-llm].

# Target Level {#sec-target_level}

Search handles queries that can hold personal data and decides which products customers see first, so it targets ASVS level 2. Four level 3 requirements are included. Three are there because the model is the feature's riskiest component: loading it only from the expected repository (SC-02), documenting model files as risky (SC-03) and isolating the inference nodes (SC-04). The fourth, automatic deletion of query logs after 90 days (SC-20), is there because the data protection officer asked for a fixed retention period for text that customers type freely [@srch-assumptions].

<!-- requirements-summary -->

# Requirements {#sec-requirements}

The requirements are grouped by area: SC-01 to SC-08 cover the model and its releases, SC-09 to SC-12 the text of sellers, SC-13 to SC-17 load, failure and queries, SC-18 to SC-23 data, logging and exposure. SC-24 is the open gap.

<!-- requirements-table -->

## Acceptance criteria {#sec-criteria}

| Criterion | Requirement | Abuse case | How |
| :--- | :--- | :--- | :--- |
| AC-01 The query service does not start when the model file's checksum differs from its configuration | SC-02 | A-03 | Test |
| AC-02 The pipeline refuses a configuration naming a checksum that is not in the registry | SC-02 | A-03 | Test |
| AC-03 A candidate that lowers relevance by more than 1 percent, or lets more than 2 percent of the adversarial listings of any abuse class into the top ten, does not release | SC-07 | A-01, A-04 | Test |
| AC-04 A vector made by another model version is never returned | SC-08 | A-04 | Test |
| AC-05 Text in white on white, in hidden elements or in zero-width characters does not reach the embedding | SC-09 | A-01 | Test |
| AC-06 A description longer than 200 tokens is embedded only up to that length | SC-11 | A-01 | Test |
| AC-07 A 300-token query is cut to 256 tokens; at peak load the 95th percentile stays within 150 ms | SC-13, SC-14 | A-05 | Load test |
| AC-08 With the inference nodes stopped, search returns keyword results | SC-16 | A-05 | Test |
| AC-09 Sample queries with an email, a phone number and an order number appear masked in the logs | SC-19 | A-07 | Test |
| AC-10 The production endpoint list contains no endpoint that embeds caller-supplied text | SC-23 | A-08 | Test |
| AC-11 A listing with hidden text sent through the marketplace listings API, which bypasses the seller portal, reaches the index without that text | SC-10 | A-01 | Test |
| AC-12 A query for which one seller has more than three relevant listings returns at most three of them in the top ten | SC-12 | A-01, A-02 | Test |

: Acceptance criteria {#tbl-criteria}

AC-03 counts three classes of abuse separately: hidden text, visible stuffing (which includes misleading titles) and oversized descriptions. Until version 1.1 the 2 percent applied to the whole suite. The April listings took the suite from about 300 cases to about 520, and the indexer strips them whatever the model, so the same limit would have allowed 10 failures instead of 6. All 10 could have been among the 105 cases of visible stuffing, where only the model decides. Per class, visible stuffing may fail in 2 of its 105 cases. The approved model fails in one, and in none of the other two classes [@srch-assumptions].

AC-11 and AC-12 test the two controls whose absence let the April listings through. The thresholds of the gate, the token limits and the latency budget are in the ranking specification, owned by the head of search [@srch-assumptions].

AC-09 does not cover names. A query can hold a person's name, and no pattern separates a name from a brand, so masking does not remove it. Three limits reduce what a name in the log can do: the customer identifier is replaced by a session pseudonym (SC-19), the logs are deleted after 90 days (SC-20) and they are used for relevance analysis only. The data protection officer accepted that remainder with version 1.1 [@srch-assumptions].

# Gaps and Plan {#sec-gaps_and_plan}

<!-- requirements-gaps -->

SC-24 is the one gap at the target level, and exception EX-01 accepts it until the end of 2026. SC-12, the gap of version 1.1, was closed on 15 May, before all traffic: the ranking service now limits a seller to three of the top ten results [@srch-assumptions].

SC-09 to SC-12 come from the canary. On 22 April, nine days into the canary at 5 percent of traffic, merchandising found 212 listings from three marketplace sellers in the top ten for popular queries they had nothing to do with [@srch-assumptions]. Each description opened with a block of popular search terms hidden by styling, within the model's input window, and the terms were broken with zero-width characters so that the seller portal's prohibited-term check did not match them. Keyword search had ranked the listings low because it weighted titles; the embedding of a description dominated by the block sat close to every query in it. The listings were suppressed the same day, and the marketplace team warned the sellers under the marketplace rules. Version 1.0 had abuse case A-01 and SC-09, but SC-09 removed only hidden markup, not invisible characters, and it ran in the seller portal, which listings sent through the marketplace listings API never pass. Version 1.1 moves removal into the indexing pipeline (SC-10), widens it (SC-09), limits the embedded description to its first 200 tokens and makes the weekly audit a requirement (SC-11) and limits each seller in the top ten (SC-12). The cap does not stop visible stuffing within those 200 tokens; the pinned model, the seller limit and the gate answer that. The gate had passed the canary release because its hidden-text cases were loaded through the seller portal, where markup was removed, and none of them used invisible characters. The 212 listings joined the adversarial part of the suite and are now sent through the listings API, so a change to the indexer that lets hidden text through again fails the gate.

SC-24 concerns how a model enters the registry, not what happens after. The checksum pinned in the search repository, reviewed by two engineers, already stops a file being swapped between the registry and the service, or inside the registry, because the service refuses a file that does not match its own configuration (SC-02). What the pin cannot tell is whether the pinned version should have been trusted in the first place [@srch-assumptions]. Two different things can go wrong before the pin.

- **Inside the retailer.** A compromised maintainer account, or anyone who can write to the registry, could place a file that never passed admission, and the team would pin it. The plan is for the registry's admission service, separate from the maintainers, to sign each entry after scanning, and for the service to verify that signature at load. Until then the two-maintainer approval and the gate, which would catch a version that changes rankings, are the compensating controls (EX-01).
- **At the publisher.** A compromised publisher could release a malicious version that is properly admitted. The admission service would sign that file too, because its signature says that the file passed the retailer's admission, not who made it. Only a publisher's signature would bind the file to the publisher, and this publisher does not sign its releases. This risk stays after EX-01 closes, so it is accepted separately in @sec-exceptions.

# Verification {#sec-verification}

"Test" means an automated test in the search pipeline; "inspection" a recurring check of configuration or a report; "review" a reviewed document. Fourteen of the 24 requirements are verified by tests. Twelve of those run in the pipeline on every change, so a release that breaks one of them does not reach customers. SC-14 is checked by a load test, run before the canary and again before the sale season, and the test for SC-24 waits for signed registry entries. The evaluation gate is itself a test: it runs on every change to the model, the index pipeline or the ranking blend, and its results are kept with the release.

# Exceptions {#sec-exceptions}

| Id | Requirement | What is accepted | Residual threat | Approved by | Review by |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EX-01 | SC-24 (V15.1.2, level 2) | Model files admitted on two maintainers' approval and a scan, without a signature | A-03, inside the retailer: a file placed in the registry without passing admission and then pinned, caught only if it changes rankings that the gate measures | Security design authority, 15 May 2026 | 31 December 2026 |

: Accepted exceptions {#tbl-exceptions}

EX-01 closes when the admission service signs registry entries and the query service verifies the signature.

**Accepted residual: a compromised publisher (A-03).** No requirement is unmet, because SC-24 asks for a publisher's signature only where the publisher signs. The security design authority accepted the risk on 15 May 2026 with its own control: a new version of the model is pinned no earlier than 30 days after its publication, so that others have time to report a tampered release. The gate and the safetensors format limit what such a file could do. The acceptance has no closing date; it is reviewed in each quarterly model review (SC-05) and ends if the publisher starts to sign [@srch-assumptions].
