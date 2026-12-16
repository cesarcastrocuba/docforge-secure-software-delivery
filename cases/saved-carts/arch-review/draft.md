---
title: "Architecture Review: Saved Carts"
subtitle: "The design before the build, and the feature three months after launch"
doc_type: "arch-review"
system: "Saved carts in the checkout service"
review_date: "2025-09-24"
reviewers:
  - "Lead reviewer (product security engineer)"
  - "Checkout champion"
  - "Fraud analyst"
  - "Checkout architect"
scope: "The saved carts design: the share link, the shared view, conversion, limits and revocation; from version 1.1 also the integrations that other teams built on the feature"
method: "lightweight"
language: "en"
date: "2026-02-06"
data:
  findings: "data/findings.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Product security"
  reviewers:
    - "Checkout product owner"
  approvers:
    - "Head of product security"
  history:
    - version: "1.0.0"
      date: "2025-09-24"
      author: "Lead reviewer"
      changes: "Design review before the build: six findings, all to close before the pre-sale penetration test"
    - version: "1.1.0"
      date: "2026-02-06"
      author: "Lead reviewer"
      changes: "Review three months after launch: AR-07 from the campaign leak, AR-08 from monitoring, AR-09 accepted; review method changed"
---

# Executive Summary {#sec-executive_summary}

Saved carts let signed-in customers save a cart, share it with a link and turn it into an order later [@cart-handbook-3-6]. The feature is part of the tier 1 checkout service and had to ship before the sale. This review looked at the design twice: once before the build, and once three months after launch.

The design review found six issues, three of them high. The worst was a shared view built by hiding the owner's personal fields, which would have shared any field added later. All six were closed before the penetration test, and the test found no issue in the feature [@cart-handbook-3-6].

The second review found that the design held: no abuse in three months, and blocked link-guessing at about 2,000 attempts a week [@cart-handbook-3-6]. The one leak came from outside the design. A marketing campaign carried share tokens into a system that hundreds of people could read. Its fix is a rule for other teams' integrations (AR-07), not a change to saved carts. One finding stays open (AR-08) and one is accepted (AR-09).

<!-- standards -->

# Scope and Method {#sec-scope_and_method}

The design review on 24 September 2025 took 30 minutes and followed the handbook's staged approach for tier 1 changes: a short design review with a product security specialist and a fraud analyst, based on the threat model update, before the code is split into small pull requests [@cart-handbook-6-6]. The reviewers read the threat model 1.0.0 and the requirements 1.0.0 beforehand, and the review agreed rules rather than reading code.

The second review on 6 February 2026 used three months of production data and the incident record of the campaign leak [@cart-assumptions]. It also asked a question the first review had not: who else uses what this feature creates?

## Evidence read {#sec-evidence}

| Evidence | Version 1.0 | Version 1.1 |
| :--- | :--- | :--- |
| Threat model | 1.0.0, 13 threats | 1.1.0, with T-12 |
| Security requirements | 1.0.0, 22 requirements | 1.1.0, with SC-22 |
| Sequence of save, share and convert | Design draft | As built |
| Pre-sale penetration test report | — | No finding in the feature |
| Monitoring of link opens | — | Three months |
| Campaign leak record | — | Revocation and change |

: Evidence read in each review {#tbl-evidence}

# Business Drivers {#sec-business_drivers}

- Ship before the sale season, eight weeks after the kick-off, in two sprints [@cart-handbook-3-6].
- Never expose a customer's address through a link: a competitor's sharing feature had done exactly that [@cart-handbook-3-6].
- Do not let saved carts become a way to game prices, promotions or limited stock.
- Keep security work proportionate. The requirements took about four person-days against a 40-day feature [@cart-handbook-3-6].

# Architectural Approaches {#sec-architectural_approaches}

The design adds saved carts to the checkout service rather than building a new service. The carts sit next to the active cart, with its ownership and pricing rules. Three approaches carry most of the security:

- **A capability link.** A share link carries a random token. Anyone who holds the token can read the cart, and nothing else. The token is stored only as a hash and expires after 14 days [@cart-handbook-3-6].
- **A separate shared view.** The shared view is built from items and quantities. It is not the owner's view with fields removed.
- **Price at the last moment.** A saved cart holds no price. Conversion prices it as a new order, re-validates promotions and applies quantity limits [@cart-handbook-3-6].

The sequence below shows the link holder's path as agreed in the design review, after AR-01, AR-04 and AR-05 [@cart-assumptions].

```diagram
type: sequence
id: fig-open-link
title: "Opening a shared cart after the design review"
alt: "The link holder opens the share link in the storefront back end for front end. The back end asks the checkout service to exchange the token. The checkout service looks up the token hash in the saved carts store, checks expiry, revocation and the owner's account, records the open and returns a cart-scoped reference. The back end sets a short-lived cookie and redirects to a clean address without the token, sent with no referrer. On the next request with the cookie, the checkout service returns the shared view built from the allow list of item fields."
participants:
  - {id: holder, kind: person, label: Link holder}
  - {id: bff, kind: container, label: Storefront BFF}
  - {id: svc, kind: container, label: Checkout service}
  - {id: store, kind: database, label: Saved carts}
messages:
  - {from: holder, to: bff, label: Open link with token}
  - {from: bff, to: svc, label: Exchange token}
  - {from: svc, to: store, label: "Token hash; expiry, revocation, owner"}
  - {from: svc, to: bff, label: Cart-scoped reference, kind: reply}
  - {from: bff, to: holder, label: "Cookie; redirect without token", kind: reply}
  - {from: bff, to: svc, label: Shared view with cookie}
  - {from: svc, to: bff, label: Items and quantities only, kind: reply}
```

The reviewers considered and rejected an alternative: sharing by email invitation to a signed-in recipient. It would remove the capability token, but most family members do not have an account, and the feature would not ship before the sale.

# Findings {#sec-findings}

<!-- review-findings -->

<!-- review-summary -->

## Finding details {#sec-finding-details}

**AR-01, the shared view.** The draft served the shared cart from the owner's cart endpoint with a flag that removed name and address. Every new field on the cart, such as a gift message or a delivery note, would then be shared until someone remembered to hide it. The fix is structural. The shared view now has its own allow list, and a contract test fails if a new field appears in it.

**AR-02, the stored price.** The draft saved the cart's total so that customers would see "the price you saved". Conversion would have reused it, which turns every expired promotion into a permanent one. The fix is to store no price at all. The owner's view shows the current price, and conversion prices the cart as new [@cart-handbook-3-6].

**AR-03, limits in the client.** The storefront limited link opens, but the checkout service accepted any rate from anything that called it directly. A rule enforced only in a client is not enforced [@cart-handbook-4-6].

**AR-07, integrations.** The campaign used saved carts exactly as designed and still leaked tokens. Its email tool put the link, token included, into the tracking system, where hundreds of marketing staff could read it [@cart-handbook-3-6]. Neither review had asked who else would build on the feature. The rule now sits in the change template: an integration that carries a capability token is reviewed by the team that owns the token [@cart-handbook-3-6].

# Risks and Non-Risks {#sec-risks_and_non_risks}

| Item | Kind | Why |
| :--- | :--- | :--- |
| Guessing share links | Non-risk | 128-bit tokens, rate limits and alerts; about 2,000 attempts a week blocked |
| Prices and promotions | Non-risk | No price is stored; conversion prices as new |
| Limited stock | Non-risk | Saved carts reserve nothing |
| Integrations by other teams | Risk | Depends on teams recognising a capability token; AR-07 |
| Automated clients in the next sale | Risk | They adapt to limits; AR-08 |
| Links forwarded beyond the family | Risk, accepted | A sharer cannot see how widely a link travelled; AR-09 |

: Risks and non-risks after three months {#tbl-risks}

## Why the design review missed AR-07 {#sec-miss}

The design review looked at the feature as the checkout team would build it. The threat model had no flow out of the checkout team, so the review had nothing to ask about one. The campaign did not change saved carts; it consumed them. The method change for later reviews is one question on every tier 1 review agenda: which other teams will use what this feature creates, and what will they carry?

# Recommendations {#sec-recommendations}

1. Keep capability tokens in the trigger questions of the change template. A change that creates or carries one is a threat model trigger, wherever it is built.
2. Block clients at the edge after a threshold of invalid opens before the next sale (AR-08).
3. Revisit AR-09 when link opens by many clients become measurable; until then the 14-day expiry limits a forwarded link.
4. Reuse the separate-view pattern of AR-01 for every other share feature in the storefront.

# Action Plan {#sec-action_plan}

| Action | Owner | Due | Finding |
| :--- | :--- | :--- | :--- |
| Edge blocking of clients with repeated invalid opens | Platform team | 31 March 2026 | AR-08 |
| Sharer notification when a link is opened widely, re-decided | Checkout product owner | 30 June 2026 | AR-09 |
| Integration question on every tier 1 review agenda | Head of product security | Done | AR-07 |

: Actions after version 1.1 {#tbl-actions}

# Follow-up {#sec-follow_up}

The next review comes with the next change to sharing, or in one year. The checkout champion keeps the threat model and requirements current when other teams add integrations. The checkout product owner reviews AR-09 by its due date and either accepts it again with a new date or funds the notification.
