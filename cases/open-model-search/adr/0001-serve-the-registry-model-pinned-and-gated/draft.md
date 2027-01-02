# Serve the registry's open embedding model in product search, pinned by checksum and released through an evaluation gate

2026-01-16
<a id="sec-context"></a>

# Context and Problem Statement

Product search matches keywords, and about 11 percent of searches return nothing [1]. The search team wants semantic search: the query and each product turned into vectors by an embedding model and matched by meaning, blended with the keyword score. The data science team already uses an open model for search embeddings in internal tools, from the internal model registry, which accepts only safetensors files with checksums recorded in a machine learning bill of materials [2].

Product search would be the first customer-facing use of an open model. It runs on every query, about 1.4 million a day, and it ranks text written by about 600 marketplace sellers as well as by the retailer [1]. A model is a dependency: one replaced in a registry, or a fine-tuned model built from an unapproved base, can change product behaviour without any code change [2]. A new version adopted without evaluation can do the same [1].

Where should the embedding model come from, and how is it pinned and changed, so that search improves without the retailer losing control of what ranks first?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight:

- The model that runs in production is exactly the one approved: known source, safe format, checksum checked at load time [2].
- No change to the model, the index pipeline or the ranking blend reaches customers without an evaluation that includes abuse by sellers, the same way code changes pass tests [3].
- Customer queries stay in the retailer's estate; queries can hold names, emails and order numbers [1].
- The licence allows use in a commercial product; models, like datasets, can come with unclear licences [2].
- Search keeps working, with keyword results, when the model does not.

<a id="sec-considered_options"></a>

# Considered Options

1. A model provider's embedding service
2. The registry's open model, served in-house, pinned and gated
3. A model fine-tuned in-house on click data

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "The registry's open model, served in-house, pinned and gated", because it is the only option that keeps queries in the estate and lets the retailer decide which model version ranks products, with evidence for each change [2].

- **Source and format.** The query service and the indexing pipeline load the embedding model only from the internal registry, in safetensors format; the licence, Apache 2.0, was reviewed when the model entered the registry [1].
- **Pinning.** The release configuration of each service names the registry entry by its SHA-256 checksum, not by a name or a "latest" tag. The service refuses to start if the file it loads does not match. A new model version is a configuration change in the search repository, reviewed by two engineers like code [1]. Checksums recorded in the inventory and checked at load time prevent silent replacement [2].
- **Inventory.** The model's source, version and checksum, and the services that use it, are recorded in the ML-BOM alongside the services' software components [2]; CycloneDX, the retailer's SBOM format, can describe machine learning models [4].
- **Evaluation gate.** A pipeline job runs the evaluation suite on any change to the model, the index pipeline or the ranking blend: judged queries for relevance and adversarial listings for abuse. A candidate that lowers relevance, or lets adversarial listings into the top ten, beyond the gate's thresholds does not release [3] [1].
- **Serving.** The model runs on the platform's inference nodes with no network egress, behind the query service; queries over 256 tokens are cut, and if the model exceeds its 150 ms budget or fails, the service returns keyword results [1].

[Figure 1](#fig-gate) shows how a model version reaches production.

<a id="fig-gate"></a>

![Data science registers a new model version in the internal model registry, which accepts only safetensors and records the checksum in the ML-BOM. A change to the search release configuration naming the new checksum triggers the pipeline, which fetches the model from the registry, verifies the checksum and runs the evaluation suite. Only if the gate passes does the pipeline deploy the query service, which verifies the checksum again at start-up.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: A model version on its way to product search

<a id="sec-consequences"></a>

## Consequences

- Good, because queries never leave the estate and no provider can change the model under the retailer.
- Good, because a model change becomes a reviewed, tested release with a record, like any dependency upgrade [2].
- Good, because the registry, the ML-BOM and the pipeline already exist; the search team adds the gate and the pinned configuration, not a new platform.
- Bad, because the retailer serves the model: inference nodes, capacity for peak trading and the evaluation suite are its own cost, estimated at about 6,500 euros a month [1].
- Bad, because the adversarial part of the suite is only as good as the abuse it imagines; sellers will find tricks the suite does not have, and each one found has to be added.
- Neutral, because model files have checksums but no signatures; the registry is the trust anchor until model signing is practical [2].

<a id="sec-confirmation"></a>

## Confirmation

Before the canary, the pipeline must refuse a configuration naming a checksum that is not in the registry, and the query service must refuse to start with a model file whose checksum differs from its configuration. The gate must fail a deliberately degraded candidate. The search team reports relevance, the adversarial top-ten rate and keyword fallbacks weekly during the canary [1].

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## A model provider's embedding service

The query service and the indexer call a provider's embedding API.

- Good, because no serving capacity is needed and the provider's models are strong.
- Bad, because every customer query goes to the provider, and the data protection officer would need a new processing assessment for search.
- Bad, because the provider can change or retire the model behind the API; re-embedding 180,000 products on the provider's schedule would change every ranking at once [1].

## The registry's open model, served in-house, pinned and gated

The open model already approved for internal tools, served by the platform, pinned by checksum, every change through an evaluation gate.

- Good, because the model is already in the registry in a safe format with its checksum [2], and its licence was reviewed at admission [1].
- Good, because pinning and the gate make the retailer, not a hub or a provider, the one that decides when rankings change.
- Bad, because serving and evaluating are in-house work.

## A model fine-tuned in-house on click data

Data science fine-tunes the open model on the retailer's search and click logs.

- Good, because a model tuned to the retailer's catalogue and customers would rank better.
- Bad, because click data can be poisoned: automated clicks by a seller would teach the model to favour their listings. SP 800-218A expects data to be analysed for poisoning and its provenance tracked before use [3]; the retailer has no such controls for click data yet [1].
- Bad, because training on query logs turns customers' searches into training data, which the logs' purpose does not cover [1].

<a id="sec-more_information"></a>

# More Information

The security requirements of semantic search follow from this decision. Fine-tuning is not ruled out: it is revisited when the controls on training data that NIST SP 800-218A adds for AI models, analysing data for poisoning before use and tracking its provenance, are in place for click data [3]. The decision is also revisited if the model is used for anything other than ranking, such as generating text shown to customers.

# References

1. DocForge secure software delivery examples (2026). *Open model in product search case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/open-model-search/assumptions.yaml
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 10.5: The model and dataset supply chain*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch10-securing-ai-assisted-development.qmd
3. National Institute of Standards and Technology (2024). *NIST SP 800-218A: Secure Software Development Practices for Generative AI and Dual-Use Foundation Models: An SSDF Community Profile*. https://doi.org/10.6028/NIST.SP.800-218A
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 14.1: SBOM formats*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch14-sbom-vex-and-transparency.qmd
