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
      changes: "Review three months after launch: AR-07 recorded from the campaign leak (closed in December), AR-08 from monitoring, AR-09 accepted, AR-10 from exception EX-01; review method changed"
---

# Executive Summary {#sec-executive_summary}

Saved carts let signed-in customers save a cart, share it with a link and turn it into an order later [@cart-handbook-3-6]. The feature is part of the tier 1 checkout service and had to ship before the sale. This review looked at the design twice: once before the build, and once three months after launch.

The design review checked the draft design against the threat model and the requirements, and found six places where it did not yet meet them, three of them high. The worst was a shared view built by hiding the owner's personal fields, which would have shared any field added later. All six were closed before the penetration test, and the test found no issue in the feature [@cart-handbook-3-6].

The second review found that the feature's own controls held: the fraud team recorded no abuse in three months, and about 2,000 attempts a week to open expired or invalid links were blocked [@cart-handbook-3-6]. The leak came through an integration. A marketing campaign created share links for customers and carried their tokens into a system that hundreds of people could read [@cart-handbook-3-6]. Its fix (AR-07) closed the share endpoint to internal callers and added a rule for other teams' integrations. Two findings stay open (AR-08, AR-10) and one is accepted (AR-09).

<!-- standards -->

# Scope and Method {#sec-scope_and_method}

The design review on 24 September 2025 was a 30-minute conversation about the design before code was written, linked to the threat model, the format the product line uses for high-risk changes [@cart-handbook-6-2]. The refund flow was reviewed the same way, with a product security specialist and a fraud analyst [@cart-handbook-6-6]. The reviewers read the threat model 1.0.0 and the requirements 1.0.0 beforehand and checked the draft design against them, rather than reading code.

The second review on 6 February 2026 used three months of production data and the incident record of the campaign leak [@cart-assumptions]. It also asked a question the first review had not: who else uses what this feature creates?

## Evidence read {#sec-evidence}

| Evidence | Version 1.0 | Version 1.1 |
| :--- | :--- | :--- |
| Threat model | 1.0.0, 13 threats | 1.1.0, 15 threats |
| Security requirements | 1.0.0, 23 requirements | 1.1.0, 25 requirements |
| Sequence of save, share and convert | Design draft | As built |
| Pre-sale penetration test report | — | No finding in the feature |
| Monitoring of link opens | — | Three months |
| Campaign leak record | — | Revocation and change |

: Evidence read in each review {#tbl-evidence}

# Business Drivers {#sec-business_drivers}

- Ship before the sale season, eight weeks after the kick-off, in two sprints [@cart-handbook-3-6].
- Never expose a customer's address through a link: a competitor's sharing feature had done exactly that [@cart-handbook-3-6].
- Do not let saved carts become a way to game prices, promotions or limited stock.
- Keep security work proportionate. The requirements took about four person-days against a 40-day feature [@cart-handbook-3-6]. That is 10%; the target was under 10%. The figure covers the requirements and the threat model; this review and its six fixes took about three person-days more, inside the feature's estimate [@cart-assumptions].

# Architectural Approaches {#sec-architectural_approaches}

The design adds saved carts to the checkout service rather than building a new service. The carts sit next to the active cart, with its ownership and pricing rules. Three approaches carry most of the security:

- **A capability link.** A share link carries a random 128-bit token that expires after 14 days [@cart-handbook-3-6]. Anyone who holds the token can read the cart, and nothing else. The token is stored only as a hash.
- **A separate shared view.** The shared view is built from items and quantities. It is not the owner's view with fields removed.
- **Price at the last moment.** A saved cart holds no price. Conversion prices it as a new order, re-validates promotions and applies quantity limits [@cart-handbook-3-6].

The sequence below shows the link holder's path as agreed in the design review, after AR-01, AR-04 and AR-05 [@cart-assumptions]. It starts after the browser has fetched the page for the link. That GET returns a page with no cart data and an *Open cart* button, and the token is posted only when the person presses it. A link preview that fetches the page, or a mail scanner that also runs its script, therefore sees no cart and is not counted as an open. A scanner that presses buttons would still open the cart; it would see items and quantities.

```diagram
type: sequence
id: fig-open-link
title: "Opening a shared cart after the design review"
alt: "When the link holder presses Open cart, the page posts the share token to the storefront back end for front end. The back end asks the checkout service to exchange it. The checkout service checks the token hash, expiry, revocation and the owner's account, records the open and returns a cart reference that ends when the link expires. The back end sets a host-only, secure, HttpOnly, strict same-site cookie and replaces the address with one without the token. On the next request with the cookie, the back end asks the checkout service for the shared view, the service checks expiry and revocation again and returns items and quantities only, and the back end returns the shared cart to the link holder."
participants:
  - {id: holder, kind: person, label: Link holder}
  - {id: bff, kind: container, label: Storefront BFF}
  - {id: svc, kind: container, label: Checkout service}
messages:
  - {from: holder, to: bff, label: "Open cart pressed: POST token"}
  - {from: bff, to: svc, label: "Exchange: hash, expiry, revocation"}
  - {from: svc, to: bff, label: Cart reference; open recorded, kind: reply}
  - {from: bff, to: holder, label: "__Host- cookie; address without token", kind: reply}
  - {from: holder, to: bff, label: Shared cart with cookie}
  - {from: bff, to: svc, label: "Shared view; expiry, revocation again"}
  - {from: svc, to: bff, label: Items and quantities only, kind: reply}
  - {from: bff, to: holder, label: Shared cart, kind: reply}
```

The reviewers considered two alternatives. Sharing by invitation to a signed-in recipient would remove the capability token, but it needs every family member to hold an account, and the feature would not ship before the sale [@cart-assumptions]. Putting the token in the URL fragment, which browsers leave out of the request, would keep it out of request URLs and access logs; the service would still receive it, in the body of the POST. The team kept the query string to ship on time and recorded the gap as exception EX-01 in the requirements; AR-10 tracks the move.

# Findings {#sec-findings}

AR-01 to AR-06 come from the design review of September 2025. AR-07 to AR-10 come from the first three months in production.

<!-- review-findings -->

<!-- review-summary -->

## Finding details {#sec-finding-details}

**AR-01, the shared view.** The session had already required that a shared cart shows items and quantities only, and AC-04 tests that a new field stays out [@cart-handbook-3-6]. The draft served the shared cart from the owner's cart endpoint with a flag that removed name and address. Every new field on the cart, such as a gift message or a delivery note, would then be shared until someone remembered to hide it, and AC-04 would fail. The fix is structural. The shared view now has its own allow list, and a contract test fails if a new field appears in it.

**AR-02, the stored price.** The draft saved the cart's total so that customers would see "the price you saved". Conversion would have reused it, which turns every expired promotion into a permanent one. The fix is to store no price at all. The owner's view shows the current price, and conversion prices the cart as new [@cart-handbook-3-6].

**AR-03, limits in the client.** The storefront limited link opens, but the checkout service accepted any rate from anything that called it directly. A rule enforced only in a client is not enforced: the sign-in codes failed exactly that way when the mobile app used an older client library that skipped a rule [@cart-handbook-4-6].

**AR-07, integrations.** The campaign's tool carried the link, token included, into the email tracking system, where hundreds of marketing staff could read it [@cart-handbook-3-6]. It got the links by calling the share endpoint for each customer through the internal service interface, which accepted internal callers [@cart-assumptions]. So the campaign created links that no customer had chosen to share, and the design review of September had not asked who else would build on the feature. About 31,000 links stood next to customers' email addresses, and the data protection officer documented the leak as a personal data breach that did not need notification [@cart-assumptions]. The fixes were in place on 12 December 2025, before this review, which records them as AR-07. The share endpoint now accepts only the customer's own session, and the catalogue requires that an integration carrying a capability token is reviewed by the team that owns the token [@cart-handbook-3-6].

**AR-08, invalid opens.** About 2,000 blocked opens a week is a trickle against checkout's capacity, and against 128-bit tokens it finds nothing [@cart-handbook-3-6]. It matters as a signal: a few automated clients probe the feature and are slowed, not stopped, by per-client limits. Blocking them at the edge before the sale removes them before the peak, when the same limits would also slow real customers.

# Risks and Non-Risks {#sec-risks_and_non_risks}

| Item | Kind | Why |
| :--- | :--- | :--- |
| Guessing share links | Non-risk | 128-bit tokens make guessing futile at any rate; limits and alerts catch the clients that try |
| Prices and promotions | Non-risk | No price is stored; conversion prices as new |
| Limited stock | Non-risk | Saved carts reserve nothing |
| Integrations by other teams | Risk | Depends on teams recognising a capability token; AR-07 |
| Automated clients in the next sale | Risk | The limits held through the November peak, but the clients adapt; AR-08 |
| Links forwarded beyond the family | Risk, accepted | The sharer sees the number of opens, but not whether one person or twenty made them; AR-09 |
| Token in the URL of the first request | Risk, accepted until June 2026 | Exception EX-01; AR-10 |

: Risks and non-risks after three months {#tbl-risks}

## Why the design review missed AR-07 {#sec-miss}

The design review looked at the feature as the checkout team would build it. The threat model had no flow out of the checkout team, so the review had nothing to ask about one, and nobody asked who could call the share endpoint besides the storefront. The campaign did not change saved carts; it consumed them. The method change for later reviews is one question on every tier 1 review agenda: which other teams will use what this feature creates, and what will they carry?

# Recommendations {#sec-recommendations}

1. Keep capability tokens in the trigger questions of the change template. A change that creates or carries one is a threat model trigger, wherever it is built.
2. Block clients at the edge after a threshold of invalid opens before the next sale (AR-08).
3. Move the token to the URL fragment (AR-10) and narrow exception EX-01 to what remains: the link itself, in the message the sharer sent.
4. Revisit AR-09 when link opens by many clients become measurable; until then the 14-day expiry limits a forwarded link.
5. Reuse the separate-view pattern of AR-01 for every other share feature in the storefront.

# Action Plan {#sec-action_plan}

| Action | Owner | Due | Finding |
| :--- | :--- | :--- | :--- |
| Edge blocking of clients with repeated invalid opens, before the next sale | Platform team | 31 March 2026 | AR-08 |
| Sharer notification when a link is opened widely, re-decided | Checkout product owner | 30 June 2026 | AR-09 |
| Token in the URL fragment | Checkout team | 30 June 2026 | AR-10 |
| Integration question on every tier 1 review agenda | Head of product security | Done | AR-07 |

: Actions after version 1.1 {#tbl-actions}

# Follow-up {#sec-follow_up}

The next review comes with the next change to sharing, or in one year. The checkout champion keeps the threat model and requirements current when other teams add integrations. The checkout product owner reviews AR-09 by its due date and either accepts it again with a new date or funds the notification.
