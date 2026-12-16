---
title: "Threat Model: Saved Carts"
subtitle: "A change model on the checkout service's living threat model"
doc_type: "threat-model"
system: "Saved carts in the checkout service"
version: "1.1.0"
language: "en"
date: "2025-12-12"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Checkout champion"
  reviewers:
    - "Product security engineer"
    - "Fraud analyst"
    - "Data protection officer"
  approvers:
    - "Checkout product owner"
  history:
    - version: "1.0.0"
      date: "2025-09-19"
      author: "Checkout champion"
      changes: "Change model of saved carts after the abuse case session: four new flows, one new trust boundary, 13 threats"
    - version: "1.1.0"
      date: "2025-12-12"
      author: "Checkout champion"
      changes: "T-12 added after share tokens reached the marketing email tracking system; campaign flow drawn; residual risk updated"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers one change to the checkout service: saved carts. Signed-in customers save a cart, share it with family members through a link, and turn it into an order later, possibly at a different price [@cart-handbook-3-6]. The checkout service is tier 1 because it initiates payments, and the feature touches personal data, pricing and promotions [@cart-handbook-3-6].

The checkout service already has a living threat model, stored with its code. This document adds the change to that model instead of redoing it. The method is the change model of the handbook: STRIDE on the new flows, the existing attack trees where they apply, and abuse cases written with the people who know how the business is abused [@cart-handbook-4-6]. Payment is out of scope; conversion hands a cart to the existing order flow unchanged.

<!-- standards -->

The trigger questions of the change template all answered yes: a new way to reach data without signing in, personal data, prices and a tier 1 service. The checkout champion ran a one-hour session with a fraud analyst and a product security engineer on 17 September 2025 [@cart-handbook-3-6] [@cart-assumptions].

## Assets {#sec-assets}

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Customers' names and delivery addresses | A competitor leaked addresses through guessable share links [@cart-handbook-3-6] | Customer profile, read by the checkout service |
| Share tokens | Anyone holding one can see a cart without signing in | Saved carts store (as hashes) and the links customers send |
| Prices and promotions | A saved cart can outlive the promotion it was built in [@cart-handbook-3-6] | Pricing and promotions service |
| Limited stock | Carts could hold items away from other customers [@cart-handbook-3-6] | Inventory, read at conversion |
| Checkout availability in the sale | The sale season starts eight weeks after the kick-off [@cart-handbook-3-6] | Checkout service |

: Assets {#tbl-assets}

## Attackers we design against {#sec-attackers}

- **A curious or hostile link holder**: a family member, or anyone a link was forwarded to.
- **A bargain hunter** who games prices, promotions and limited stock, often with scripts.
- **An outside attacker** who enumerates links or identifiers at scale.
- **A well-meaning colleague** in another team who builds on the feature without knowing its rules. Version 1.0 did not list this attacker; @sec-what-launch-showed explains why version 1.1 does.

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows the change. The new flows are saving and sharing, opening a shared cart, converting a cart and, from version 1.1, the campaign email. The new trust boundary is the link holder: for the first time, a person who has not signed in reaches a customer's data in the checkout service [@cart-handbook-4-6].

```diagram
type: dataflow
id: fig-dfd
orientation: portrait
title: Saved carts in the checkout service
elements:
  - {id: customer, kind: external, label: Signed-in customer, at: [0, 0]}
  - {id: bff, kind: process, label: 1. Storefront BFF, at: [0, 1]}
  - {id: family, kind: external, label: Link holder, at: [0, 2]}
  - {id: carts, kind: store, label: D1 Saved carts, at: [1, 0]}
  - {id: checkout, kind: process, label: 2. Checkout service, at: [1, 1]}
  - {id: pricing, kind: process, label: 3. Pricing, at: [1, 2]}
  - {id: profile, kind: store, label: D2 Customer profile, at: [2, 0]}
  - {id: order, kind: process, label: 4. Order flow, at: [2, 1]}
  - {id: campaign, kind: process, label: 5. Campaign email, at: [3, 0]}
  - {id: payment, kind: external, label: Existing payment flow, at: [3, 1]}
  - {id: tracking, kind: external, label: Email tracking system, at: [4, 0]}
boundaries:
  - {id: team, label: Checkout team, contains: [carts, checkout]}
  - {id: marketing, label: Marketing, contains: [campaign]}
relations:
  - {from: customer, to: bff, label: "save, share, convert"}
  - {from: family, to: bff, label: share link}
  - {from: bff, to: checkout, label: "cart requests, token"}
  - {from: checkout, to: carts, label: "carts, token hashes"}
  - {from: profile, to: checkout, label: owner name}
  - {from: checkout, to: pricing, label: items to price}
  - {from: pricing, to: order, label: "prices, valid promotions"}
  - {from: checkout, to: order, label: converted cart}
  - {from: order, to: payment, label: order}
  - {from: checkout, to: campaign, label: saved carts}
  - {from: campaign, to: tracking, label: "links, tracked"}
```

Tokens are stored only as hashes, so the saved carts store cannot leak a working link. The checkout service reads the owner's name from the profile for the owner's own view; the shared view never reads it. The campaign flow belongs to marketing and was added a month after launch; it is drawn because the leak in version 1.1 travelled along it.

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Internet to storefront | Customers and link holders | A link holder is not signed in: only the token decides what they see |
| Storefront to checkout service | Cart requests | The service, not the client, decides what each caller may read or change [@cart-handbook-4-6] |
| Checkout team to marketing | Saved carts for campaigns | Nothing that grants access leaves the checkout team's systems |

: Trust boundaries of the change {#tbl-boundaries}

# Threats {#sec-threats}

<!-- threat-table -->

<!-- risk-matrix -->

The highest risks are T-02 and T-05: a link or an identifier that shows a customer's address. They are the competitor's leak and the commonest flaw in APIs that expose objects by identifier. Both are closed in the service, not in the client, because a rule enforced only in a client is not enforced [@cart-handbook-4-6].

## Abuse cases {#sec-abuse-cases}

The session listed 11 abuse cases [@cart-handbook-3-6]. Each maps to threats in the table and to acceptance criteria in the security requirements.

| Abuse case | Who | Threats |
| :--- | :--- | :--- |
| Guess or enumerate share links | Outside attacker | T-01, T-08 |
| Use a shared link to see the sharer's address | Link holder | T-02 |
| Convert a saved cart at an expired promotional price | Bargain hunter | T-03 |
| Save carts in bulk to hold limited stock | Bargain hunter | T-04 |
| Change a cart identifier to read someone else's cart | Signed-in customer | T-05 |
| Harvest links from referrers or logs | Outside attacker | T-06 |
| Change the sharer's cart through the link | Link holder | T-07 |
| Put a misleading message in a cart name | Link holder or sharer | T-09 |
| Keep using a link after the sharer withdraws it | Link holder | T-10, T-11 |
| Convert several carts to exceed a quantity limit | Bargain hunter | T-13 |
| Scrape prices and stock through shared carts | Outside attacker | T-08 |

: Abuse cases from the session {#tbl-abuse}

## How the feature could be abused {#sec-attack-tree}

@fig-attack-tree puts the abuse together from the attacker's side. Any one leaf is enough; each names the control in its way.

```diagram
type: attack-tree
id: fig-attack-tree
title: "Get value from someone else's saved cart"
alt: "Attack tree. An attacker gets value from someone else's saved cart by reading personal data or by gaining money or stock. Personal data: guessing a share link, answered by 128-bit tokens and rate limits; changing a cart identifier, answered by ownership checks in the service; reading a leaked link, answered by no-referrer, token exchange and review of integrations that carry tokens. Money or stock: converting at an expired price, answered by re-pricing at conversion; holding limited stock, answered by no reservation and 20 carts at most; exceeding quantity limits, answered by the same limits at conversion."
nodes:
  - {id: goal, label: "Get value from someone else's saved cart"}
  - {id: data, label: "Read personal data", parent: goal}
  - {id: money, label: "Gain money or stock", parent: goal}
  - {id: guess, label: "Guess a share link", parent: data, feasibility: low, mitigations: ["128-bit tokens; rate limits"]}
  - {id: idor, label: "Change a cart identifier", parent: data, feasibility: medium, mitigations: ["Ownership check in service"]}
  - {id: leaked, label: "Read a leaked link", parent: data, feasibility: medium, mitigations: ["No-referrer; integration review"]}
  - {id: price, label: "Convert at an expired price", parent: money, feasibility: high, mitigations: ["Re-price at conversion"]}
  - {id: stock, label: "Hold limited stock", parent: money, feasibility: medium, mitigations: ["No reservation; 20 carts"]}
  - {id: limits, label: "Exceed quantity limits", parent: money, feasibility: medium, mitigations: ["Same limits at conversion"]}
```

Feasibility is rated without the controls. In version 1.0, the leaked-link leaf covered referrers and logs only. The campaign showed a third route: a system outside the checkout team that stores links.

# Mitigations {#sec-mitigations}

The session produced one mitigation per threat. Each is a backlog item with an acceptance criterion, and 12 of the 14 criteria are automated tests in the checkout pipeline [@cart-handbook-3-6]. The two manual ones are the limit on link opens, checked in the load test before the sale (T-08), and the absence of tokens from access logs, checked by inspection (T-06). Version 1.1 added a fifteenth, manual by nature: the review of integrations that carry a token (T-12). The security requirements document holds the criteria and their ASVS references. The work took about four person-days across the team, the champion and the specialists, against a feature estimate of 40 person-days [@cart-handbook-3-6].

Three decisions shaped the design more than any single control:

- **No stock reservation.** It removes a class of abuse (T-04) instead of limiting it, and costs customers nothing: a saved cart was never a promise of stock [@cart-handbook-3-6].
- **Re-price at conversion.** A saved cart stores items and quantities, never a price. The order flow prices it as if it were new, so no stored price can be replayed (T-03) [@cart-handbook-3-6].
- **The shared view is a different view.** It is built from items and quantities, not by hiding fields of the owner's view, so a new field added later is not shared by default (T-02).

## What launch showed {#sec-what-launch-showed}

The feature went live on 3 November 2025 and the penetration test before the sale found no issue in it [@cart-handbook-3-6] [@cart-assumptions]. A month later marketing started a campaign that emailed customers their saved carts with a "buy now" link. The link was built in marketing's email tool and carried the share token in clear into the email tracking system. Hundreds of marketing staff could read those links there [@cart-handbook-3-6].

No control in version 1.0 was wrong; the model had no flow out of the checkout team. The requirement that share links are visible only to the sharer and the people they choose had been applied to the feature, not to integrations other teams built on it [@cart-handbook-3-6]. Version 1.1 adds the campaign flow, the colleague as an attacker and T-12. The exposed tokens were revoked, and the campaign now links to the signed-in cart page [@cart-handbook-3-6].

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-08 | Medium | Automated clients adapt to limits; the sale is when they try hardest | Checkout product owner |
| T-12 | Medium | Review depends on other teams knowing that a token is a capability | Checkout product owner |
| T-02, T-05 | Low | Covered by tests that call the service directly, not through the storefront | Checkout champion |

: Residual risk {#tbl-residual}

The checkout product owner accepted these residual risks until the review of the feature three months after launch. That review is the architecture review, version 1.1.

# Assumptions {#sec-assumptions}

- The service template's authentication and session handling are correct; the checkout service's system model covers them.
- The storefront loads no third-party script on the shared cart page; the page has its own content security policy.
- Dates, the cart name limit, the retention period and the ratings are the case's own [@cart-assumptions].

# Validation {#sec-validation}

Every mitigation is checked by its acceptance criterion. The tests for T-02 and T-05 call the checkout service directly, without the storefront, so a client that forgets a rule cannot hide a gap [@cart-handbook-4-6]. The penetration test before the sale covered the shared cart page and the conversion. Monitoring reports invalid-token opens per week, which feeds T-08. The model is updated when a flow is added, including flows that other teams build on the feature.
