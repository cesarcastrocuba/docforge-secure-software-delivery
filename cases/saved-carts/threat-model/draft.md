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
      changes: "Change model of saved carts after the abuse case session: three new flows, one new trust boundary, 13 threats"
    - version: "1.0.1"
      date: "2025-10-03"
      author: "Checkout champion"
      changes: "After the design review: token exchange by POST for a cart cookie when the person opens the cart, revocation checked on every request, T-14 for link previews and scanners"
    - version: "1.1.0"
      date: "2025-12-12"
      author: "Checkout champion"
      changes: "T-15 added after share tokens reached the marketing email tracking system; campaign flows drawn; residual risk updated"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers one change to the checkout service: saved carts. Signed-in customers save a cart, share it with family members through a link, and turn it into an order later, possibly at a different price [@cart-handbook-3-6]. The checkout service is tier 1 because it initiates payments, and the feature touches personal data, pricing and promotions [@cart-handbook-3-6].

The checkout service already has a living threat model, stored with its code. This document adds the change to that model instead of redoing it. The method is a change model on the living model: STRIDE on the new flows, an attack tree for the feature, and abuse cases written with the people who know how the business is abused [@cart-handbook-4-1]. Payment is out of scope; conversion hands a cart to the existing order flow unchanged.

<!-- standards -->

The change met the triggers for a model: a new external entry point and a change to a tier 1 function [@cart-handbook-4-1]. It also reaches personal data without a sign-in and touches prices. The checkout champion ran a one-hour session with a fraud analyst and a product security engineer on 17 September 2025 [@cart-handbook-3-6] [@cart-assumptions].

## Assets {#sec-assets}

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Customers' names and delivery addresses | A competitor leaked addresses through guessable share links [@cart-handbook-3-6] | Customer profile, read by the checkout service |
| Share tokens | Anyone holding one can see a cart without signing in | Saved carts store (as hashes) and the links customers send |
| Prices and promotions | A saved cart can outlive the promotion it was built in [@cart-handbook-3-6] | Pricing and promotions service |
| Limited stock | Carts saved in bulk could hold items away from other customers [@cart-handbook-3-6] | Inventory service, read at conversion |
| Checkout availability in the sale | The sale season starts eight weeks after the kick-off [@cart-handbook-3-6] | Checkout service |

: Assets {#tbl-assets}

## Attackers we design against {#sec-attackers}

- **A curious or hostile link holder**: a family member, or anyone a link was forwarded to.
- **A bargain hunter** who games prices, promotions and limited stock, often with scripts.
- **An outside attacker** who enumerates links or identifiers at scale.
- **A well-meaning colleague** in another team who builds on the feature without knowing its rules. Version 1.0 did not list this attacker; @sec-what-launch-showed explains why version 1.1 does.

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows the change. The three new flows are saving and sharing, opening a shared cart and converting a cart; version 1.1 adds the campaign flows. The new trust boundary is the link holder: for the first time, a person who has not signed in reaches a customer's data in the checkout service. The internet boundary runs between the two people at the top and the storefront back end; it is not drawn as a box.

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
  - {id: inventory, kind: external, label: Inventory service, at: [2, 2]}
  - {id: campaign, kind: process, label: 5. Campaign email, at: [3, 0]}
  - {id: payment, kind: external, label: Existing payment flow, at: [3, 1]}
  - {id: tracking, kind: external, label: Email tracking system, at: [4, 0]}
boundaries:
  - {id: team, label: Checkout team, contains: [carts, checkout]}
  - {id: marketing, label: Marketing, contains: [campaign]}
relations:
  - {from: customer, to: bff, label: "save, share, convert"}
  - {from: family, to: bff, label: "link; token by POST"}
  - {from: bff, to: family, label: "items, quantities"}
  - {from: bff, to: checkout, label: "cart requests, token"}
  - {from: checkout, to: carts, label: "carts, token hashes"}
  - {from: profile, to: checkout, label: owner name}
  - {from: checkout, to: pricing, label: items to price}
  - {from: pricing, to: order, label: "prices, valid promotions"}
  - {from: checkout, to: order, label: converted cart}
  - {from: inventory, to: order, label: stock}
  - {from: order, to: payment, label: order}
  - {from: campaign, to: checkout, label: create links}
  - {from: checkout, to: campaign, label: links with tokens}
  - {from: campaign, to: tracking, label: tracked links}
```

Tokens are stored only as hashes, so the saved carts store cannot leak a working link: a token exists in clear only in the response that creates it and in the link the sharer sends. The checkout service reads the owner's name from the profile for the owner's own view; the shared view never reads it. The campaign flows belong to marketing and were added a month after launch. Marketing's email tool called the checkout service's share endpoint for each customer in the campaign, through the internal service interface, and received a fresh link with its token. They are drawn because the leak in version 1.1 travelled along them.

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Internet to storefront | Customers and link holders | A link holder is not signed in: only the token decides what they see |
| Storefront to checkout service | Cart requests | The service, not the client, decides what each caller may read or change |
| Checkout team to marketing | Link requests and links (version 1.1) | A link is created only by the customer who shares it, in their own session, and goes only where they send it |

: Trust boundaries of the change {#tbl-boundaries}

# Threats {#sec-threats}

T-02 is the only threat rated high for both likelihood and impact: a shared view that shows the sharer's address is the competitor's leak. Five others are rated medium and high: T-01, T-05, T-06, T-08 and T-15. The team put T-05 beside T-02 for one reason. A share token shows items and quantities at worst, while a cart identifier that is not checked opens the owner's own view, with name and address. Both are closed in the service, not in the client. The sign-in codes showed why: a rule sat in the client library, and an app with an older version of it skipped the rule [@cart-handbook-4-6].

<!-- threat-table -->

<!-- risk-matrix -->

## Abuse cases {#sec-abuse-cases}

The session listed 11 abuse cases [@cart-handbook-3-6]; the first four rows are the ones the session ranked first [@cart-assumptions]. Each maps to threats in the table, and through them to the acceptance criteria in the security requirements.

| Abuse case | Who | Threats |
| :--- | :--- | :--- |
| Guess or enumerate share links | Outside attacker | T-01, T-08 |
| Use a shared link to see the sharer's address | Link holder | T-02 |
| Convert a saved cart at an expired promotional price | Bargain hunter | T-03 |
| Save carts in bulk to hold limited stock | Bargain hunter | T-04 |
| Change a cart identifier to read someone else's cart | Signed-in customer | T-05 |
| Harvest links from referrers or logs | Outside attacker | T-06 |
| Change the sharer's cart through the link | Link holder | T-07 |
| Put script in a cart name to attack whoever displays it | Signed-in customer | T-09 |
| Keep using a link after the sharer withdraws it | Link holder | T-11 |
| Convert several carts to exceed a quantity limit | Bargain hunter | T-12 |
| Scrape prices and stock through shared carts | Outside attacker | T-08 |

: Abuse cases from the session {#tbl-abuse}

## How the feature could be abused {#sec-attack-tree}

@fig-attack-tree puts the abuse together from the attacker's side. Any one leaf is enough; each names the control in its way.

```diagram
type: attack-tree
id: fig-attack-tree
title: "Get value out of saved carts"
alt: "Attack tree. An attacker gets value out of saved carts by reading other customers' personal data or by gaining money or stock. Personal data: guessing a share link, answered by 128-bit tokens and rate limits; changing a cart identifier, answered by ownership checks in the service; reading a leaked link, answered by the POST exchange, no-referrer and review of integrations that carry tokens. Money or stock: converting at an expired price, answered by re-pricing at conversion; holding limited stock, answered by no reservation and 20 carts at most; exceeding quantity limits, answered by the same limits at conversion."
nodes:
  - {id: goal, label: "Get value out of saved carts"}
  - {id: data, label: "Read another customer's data", parent: goal}
  - {id: money, label: "Gain money or stock", parent: goal}
  - {id: guess, label: "Guess a share link", parent: data, feasibility: high, mitigations: ["128-bit tokens; rate limits"]}
  - {id: idor, label: "Change a cart identifier", parent: data, feasibility: medium, mitigations: ["Ownership check in service"]}
  - {id: leaked, label: "Read a leaked link", parent: data, feasibility: medium, mitigations: ["POST exchange; no-referrer; integration review"]}
  - {id: price, label: "Convert at an expired price", parent: money, feasibility: high, mitigations: ["Re-price at conversion"]}
  - {id: stock, label: "Hold limited stock", parent: money, feasibility: medium, mitigations: ["No reservation; 20 carts"]}
  - {id: limits, label: "Exceed quantity limits", parent: money, feasibility: medium, mitigations: ["Same limits at conversion"]}
```

Feasibility is rated without the controls: a guessable link is exactly how the competitor leaked addresses. In version 1.0, the leaked-link leaf covered referrers and logs only. The design review added link previews (T-14), and the campaign showed a fourth route: a system outside the checkout team that creates and stores links.

# Mitigations {#sec-mitigations}

Each mitigation is a backlog item. The session wrote 14 acceptance criteria for them, 12 automated as tests in the checkout pipeline [@cart-handbook-3-6]. The two manual ones are the limit on link opens, checked in the load test before the sale (T-08), and the absence of tokens from access logs, checked by inspection (T-06). The design review added three automated criteria for the token exchange, the cart cookie and revocation (T-06, T-11, T-14), and version 1.1 a manual one: the review of integrations that carry a token (T-15). That is 18 criteria, 15 of them automated. The security requirements document holds the criteria and their ASVS references. The requirements work, before the design review, took about four person-days across the team, the champion and the specialists, against a feature estimate of 40 person-days [@cart-handbook-3-6].

Three decisions shaped the design more than any single control:

- **No stock reservation.** It removes a class of abuse (T-04) instead of limiting it, and costs customers nothing: a saved cart was never a promise of stock [@cart-handbook-3-6].
- **Re-price at conversion.** A saved cart stores items and quantities, never a price. The order flow prices it as if it were new, so no stored price can be replayed (T-03) [@cart-handbook-3-6].
- **The shared view is a different view.** The session required that a shared cart shows items and quantities only [@cart-handbook-3-6]. The design review made it structural: the view is built from an allow list of item fields, not by hiding fields of the owner's view, so a field added later is not shared by default (T-02).

## What launch showed {#sec-what-launch-showed}

The feature went live on 3 November 2025 and the penetration test before the sale found no issue in it [@cart-handbook-3-6] [@cart-assumptions]. A month later marketing started a campaign that emailed customers their saved carts with a "buy now" link. The link was built by a marketing tool outside the checkout team's control and carried the share token in clear in the email tracking system, where hundreds of marketing staff could read it [@cart-handbook-3-6]. The tool got the tokens by calling the share endpoint for each customer, which the internal service interface allowed [@cart-assumptions].

Two things were wrong. The model had no flow out of the checkout team, so nobody asked who else could create a link. And the share endpoint trusted internal callers: it let a service create a link that no customer had chosen to share. The requirement that share links are visible only to the sharer and the people they choose had been applied to the feature, not to integrations other teams built on it [@cart-handbook-3-6]. Version 1.1 adds the campaign flows, the colleague as an attacker and T-15, and the share endpoint now accepts only the customer's own session. The exposed tokens were revoked, and the campaign now links to the signed-in cart page [@cart-handbook-3-6].

The leak was also a personal data breach. The tracking system held about 31,000 links next to the email addresses they were sent to, so a colleague who opened one could see what a named customer meant to buy. The data protection officer assessed it on 9 December, the day after it was found. The readers were staff bound by confidentiality, the shared view shows no name or delivery address, and every token had been revoked. The officer judged a risk to customers unlikely, so the breach was documented under Article 33(5) of the GDPR and not notified to the supervisory authority under Article 33(1) [@cart-gdpr] [@cart-assumptions].

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-08 | Medium | The limits, set from last year's sale profile, held through the November peak; the season is still running and automated clients keep probing | Checkout product owner |
| T-15 | Medium | Review depends on other teams knowing that a token is a capability | Checkout product owner |
| T-06, T-14 | Low, under exception EX-01 | The link stays in the message the sharer sent and its token in the URL of the first request: whoever stores either can open the cart for up to 14 days and sees items and quantities. EX-01 in the security requirements accepts this until 30 June 2026 | Checkout product owner |
| T-02, T-05 | Low | Covered by tests that call the service directly, not through the storefront | Checkout champion |

: Residual risk {#tbl-residual}

The checkout product owner accepted these residual risks until the feature's review three months after launch, planned for February 2026; the exception for T-06 and T-14 has its own date.

# Assumptions {#sec-assumptions}

- The service template's authentication, session handling and logging are correct; the checkout service's system model covers them [@cart-handbook-1-6].
- The storefront loads no third-party script on the shared cart page; the page has its own content security policy.
- The ratings are the judgement of the three people in the session; the fraud analyst set the likelihoods for prices and stock from last season's cases [@cart-assumptions].

# Validation {#sec-validation}

Every mitigation is checked by an acceptance criterion, except the open records of T-10, whose count the sharer sees, and the retention job of T-13, checked by its monthly report. The tests for T-02 and T-05 call the checkout service directly, without the storefront, so a client that forgets a rule cannot hide a gap [@cart-handbook-4-6]. The penetration test before the sale covered the shared cart page and the conversion. Monitoring reports invalid-token opens per week, which feeds T-01 and T-08. The model is updated when a flow is added, including flows that other teams build on the feature.
