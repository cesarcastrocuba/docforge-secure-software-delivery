# An open model in product search

This is the brief the search team and product security work from. Facts marked
*(handbook 10.5)* or similar come from the section of the *Secure Software Delivery
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's data science team already uses three open models in internal
tools: one for product description generation, one for search embeddings and one for
classifying customer messages. The platform team runs an internal model registry that
accepts only safetensors files, with checksums recorded in a machine learning bill of
materials *(handbook 10.5)*. When the order service opened an interface to marketplace partners, its requirements were
reviewed with product security *(handbook 3.2)*. About 600 marketplace sellers now list
about 40,000 of the 180,000 products on the website, through the seller portal or a
marketplace listings API *(assumed)*.

Product search still matches keywords. Customers who type "something warm for a toddler"
or a misspelt brand find little, and about 11 percent of searches return nothing
*(assumed)*.

## 2. Business context and drivers

- **Search that understands.** The search team wants semantic search: queries and products
  turned into vectors by the embedding model and matched by meaning, blended with the
  keyword score *(assumed)*.
- **The first open model facing customers.** Until now the open models served staff tools.
  A model in product search runs on every customer query and ranks text that sellers write
  *(assumed)*.
- **Models are dependencies.** A model replaced in a registry, or a fine-tuned model built
  from an unapproved base, can change product behaviour without any code change
  *(handbook 10.5)*; so can a new version adopted without evaluation *(assumed)*.

## 3. Current state

| Area | Before the change |
| --- | --- |
| Model registry | Safetensors only, checksums in the ML-BOM *(handbook 10.5)* |
| Embedding model | Used in internal tools; no product use *(handbook 10.5)* |
| Search | Keyword engine; about 1.4 million searches a day *(assumed)* |
| Marketplace listings | Seller-written titles and descriptions, checked for prohibited products, not for ranking abuse *(assumed)* |
| Model changes | Data science updates registry entries; no gate on product use *(assumed)* |

## 4. The problem

*How can an open model rank what customers see, when sellers write part of the text it
reads, and a new version of the model can change every ranking without a line of code
changing?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Better search | Searches with no result | Below 4 percent *(assumed)* |
| Known model | Model files in production that are not the registry's pinned version | None |
| Gated change | Model, index or ranking changes released without passing the evaluation suite | None |
| Fair ranking | Listings that reach the top ten for unrelated queries through stuffed terms | None found by the weekly audit *(assumed)* |
| Availability | Search when the model service fails | Keyword results, never an error page |

## 6. Scope

In scope: the embedding model and its registry entry, the indexing pipeline, the query
service, the evaluation suite and the release gate. Out of scope: the keyword engine itself,
recommendations and the internal tools that use the other two open models.

## 7. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Head of search | Owns the feature and its relevance |
| Data science | Model choice, evaluation, upgrades |
| Platform team | Model registry, serving, pipeline gate |
| Product security | Requirements, decision review, control matrix |
| Marketplace team | Seller rules and enforcement |
| Data protection officer | Query logs |

## 8. What is asked of the team

1. An **architecture decision record** on where the model comes from and how it is pinned.
2. **Security requirements** for semantic search.
3. A **control matrix** against the SSDF profile for AI models, NIST SP 800-218A.
4. A **presentation** of the rollout to the product security council.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Architecture decision record 0001 | Request 1 |
| Security requirements | Request 2 |
| Control matrix | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

The team chose to serve the registry's open model itself, pinned by checksum, over an
embedding service from a model provider, which would send every query outside the
retailer, and over fine-tuning its own model on click data, which would need controls on
training data that do not exist yet *(assumed)*. The handbook lists those controls
*(handbook 10.5)*. The cost is serving the model and
evaluating every change in-house.

## Epilogue: what happened

This section is written after the fact; the brief above is what the team started from.
The canary started on 13 April 2026 with 5 percent of traffic. On 22 April, nine days in, merchandising
found 212 listings from three marketplace sellers in the top ten for popular queries they
had nothing to do with: their descriptions carried long hidden lists of search terms. The
team moved the removal of hidden text into the indexer, which every listing passes, added the
listings as adversarial cases to the evaluation suite, set the gate's 2 percent limit for each class of abuse instead of the
whole suite, and went to all traffic on 18 May. On
3 June the gate stopped a candidate model upgrade that improved relevance by about 4 percent.
The hidden text stayed out, because the indexer strips it whatever the model. But the candidate rewarded terms stuffed in plain sight and misleading titles: 64 of the 105 cases
of that class, 61 percent, reached the top ten. The approved model lets through one. All 105 were
written in February, before the canary. Searches with no result fell to about 3 percent *(assumed)*.

## Provenance

The facts come from Sections 3.2, 10.5 and 14.1 of the *Secure Software Delivery Handbook*
v1.14.0, NIST SP 800-218A and OWASP ASVS 5.0.0; the rest is listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise AI governance cases*: [One access to models, and a second provider behind it](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/one-access-second-provider/index.html)
- *AI systems architecture cases*: [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html)
- *Infrastructure engineering cases*: [A sandbox that could read its host's credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html)

## Documents

- [Serve the registry's open embedding model in product search, pinned by checksum and released through an evaluation gate](adr/0001-serve-the-registry-model-pinned-and-gated/draft.md)
- [Control Matrix: The Search Model Pipeline Against NIST SP 800-218A](control-matrix/draft.md)
- [The model is pinned and gated; seller text is the soft spot](deck/draft.md)
- [Security Requirements: Semantic Product Search](security-requirements/draft.md)

Source: [Secure Software Delivery Handbook (release v1.14.0)](https://cesarcastrocuba.github.io/handbook-secure-software-delivery/manuscript/chapters/ch10-securing-ai-assisted-development.html), section 10.5.
