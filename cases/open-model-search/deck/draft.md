# The model is pinned and gated; seller text is the soft spot

*Semantic search with an open model: three months of results*

Search team and product security · 2026-07-10
# The model is pinned and gated; seller text is the soft spot

<sub>PRODUCT SECURITY COUNCIL</sub>

Semantic search with an open model: three months of results

<details>
<summary>Speaker notes</summary>

In January the security design authority approved product search on the open embedding model from our registry. It is the first open model that customers meet. This is what the controls did, what got through in the canary, and what we ask before anyone fine-tunes it.

</details>

## What we built

A model treated as a dependency, not as a download

<sub>THE DECISION OF JANUARY</sub>

## We serve the registry's model ourselves, pinned and gated

| | Provider's embedding API | Registry model, pinned and gated | Fine-tuned on clicks |
|:--- |:--- |:--- |:--- |
| Where queries go | To the provider | Stay in our estate | Stay, and become training data |
| Who changes the model | The provider | We do, through the gate | We do |
| Main risk | Rankings change on the provider's schedule | Abuse the suite does not know | Poisoned clicks |

Source: DocForge secure software delivery examples (2026). *Open model in product search case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/open-model-search/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The registry already accepted only safetensors files with checksums in the ML-BOM, and the model was already approved for internal tools. Fine-tuning waits for controls on click data that we do not have yet.

</details>

<sub>WHERE EACH CONTROL SITS</sub>

## No model, index or ranking change reaches customers without the gate

### Model

- Loaded from the registry only
- Pinned by checksum, checked at start

### Gate

- Relevance and adversarial listings
- On model, index or ranking change

### Runtime

- No egress from inference nodes
- Keyword results if the model fails

Source: DocForge secure software delivery examples (2026). *Open model in product search case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/open-model-search/assumptions.yaml

<details>
<summary>Speaker notes</summary>

A model change is a one-line change of a checksum in the search repository, reviewed like code. The service refuses to start if the file does not match.

</details>

## The canary

Seller text moved listings up; the model was never tampered with

<sub>APRIL TO JUNE</sub>

## Sellers' hidden terms got through; the gate stopped the upgrade

<a id="fig-deck-canary"></a>

![Timeline. The canary starts on 13 April with 5 percent of traffic. On 22 April merchandising finds 212 marketplace listings with hidden search terms in the top ten, and they are suppressed the same day. By 30 April a catalogue-wide check has cleaned over a thousand more listings. On 8 May the requirements are updated. All traffic moves on 18 May. On 3 June the gate blocks a candidate model that let 61 percent of the visible-stuffing cases into the top ten, against a limit of 2 percent.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: Canary to the blocked upgrade

Source: DocForge secure software delivery examples (2026). *Open model in product search case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/open-model-search/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Three sellers had hidden blocks of popular search terms in white text and zero-width characters. Keyword search ranked them low because it weighted titles; the embedding read the whole description. The same check on the whole catalogue found the trick in over a thousand listings that had not reached a top ten yet.

</details>

<sub>WHY IT GOT THROUGH</sub>

## Our hidden-text check ran where the listings API does not go

### Cause

- Check in the seller portal only
- Invisible characters not covered
- Whole description embedded

### Fix

- Hidden text removed at indexing
- First 200 tokens embedded
- Three listings per seller in top ten

### For every change

- April listings in the gate
- Weekly top-ten audit

Source: DocForge secure software delivery examples (2026). *Open model in product search case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/open-model-search/assumptions.yaml

<details>
<summary>Speaker notes</summary>

Marketplace sellers send listings through the marketplace listings API as well as the seller portal. A control placed in one entry point did not cover the other, so the check moved to the indexing pipeline, which every listing passes. Zero-width characters broke up the hidden terms so that the portal's term check did not match them.

</details>

<sub>AGAINST THE TARGETS OF THE BRIEF</sub>

## Search met every target, and the gate stopped one bad upgrade

| Measure | Target | Result |
|:--- |:--- |:--- |
| Searches with no result | Below 4 percent | About 3 percent, from 11 |
| Unpinned model files in production | None | None |
| Changes released without the gate | None | None |
| Stuffed listings in weekly audits | None | None since 18 May |
| Search when the model fails | Keyword results | Yes, in every fault-injection test |
| Upgrades blocked by the gate | Not a target | One, on 3 June |

Source: DocForge secure software delivery examples (2026). *Open model in product search case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/open-model-search/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The blocked candidate improved relevance by about 4 percent and let 64 adversarial cases into the top ten. All 64 have terms stuffed in plain sight or misleading titles, a class of 105 cases: 61 percent, against a limit of 2, where our approved model lets one through. Since May the limit applies to each class of abuse; before, the many cases the indexer strips could have hidden a few that depend on the model. The April listings stayed out, because the indexer strips hidden text whatever the model. The cases that caught it were written in February; without them it would have shipped as an improvement. Serving costs about 6,500 euros a month.

</details>

<sub>WHAT WE ASK THE COUNCIL TO APPROVE</sub>

## Sign the models, test the search, no fine-tune without data controls

### Sign

- Registry entries signed at admission
- Signature checked at load

### Test

- Search in the September external test
- Seller abuse in scope

### Fine-tune later

- Only after click data has poisoning checks
- And a recorded provenance

Source: National Institute of Standards and Technology (2024). *NIST SP 800-218A: Secure Software Development Practices for Generative AI and Dual-Use Foundation Models: An SSDF Community Profile*. https://doi.org/10.6028/NIST.SP.800-218A

<details>
<summary>Speaker notes</summary>

SP 800-218A adds tasks for exactly these: protecting model weights, analysing data for poisoning before use and tracking its provenance. Our matrix of June shows them partial. Our signature proves that a file passed our own admission. It does not protect us from a compromised publisher, who signs nothing, so we wait 30 days after publication before we pin a new version. Data science would like to fine-tune on clicks this year; we recommend waiting until bot and seller click anomalies are filtered and the dataset is recorded.

</details>

## A model we chose, pinned, and tested against sellers

Next: signed model files, the external test, and data controls before any fine-tune
