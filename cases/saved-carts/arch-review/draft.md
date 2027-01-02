# Architecture Review: Saved Carts

*The design before the build, and the feature three months after launch*

2026-02-06
<a id="sec-executive_summary"></a>

# Executive Summary

Saved carts let signed-in customers save a cart, share it with a link and turn it into an order later [1]. The feature is part of the tier 1 checkout service and had to ship before the sale. This review looked at the design twice: once before the build, and once three months after launch.

The design review checked the draft design against the threat model and the requirements, and found six places where it did not yet meet them, three of them high. The worst was a shared view built by hiding the owner's personal fields, which would have shared any field added later. All six were closed before the penetration test, and the test found no issue in the feature [1].

The second review found that the feature's own controls held: the fraud team recorded no abuse in three months, and about 2,000 attempts a week to open expired or invalid links were blocked [1]. The leak came through an integration. A marketing campaign created share links for customers and carried their tokens into a system that hundreds of people could read [1]. Its fix (AR-07) closed the share endpoint to internal callers and added a rule for other teams' integrations. Two findings stay open (AR-08, AR-10) and one is accepted (AR-09).

This document follows [SEI Architecture Tradeoff Analysis Method (ATAM)](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), ISO/IEC/IEEE 42010:2022 and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_method"></a>

# Scope and Method

The design review on 24 September 2025 was a 30-minute conversation about the design before code was written, linked to the threat model, the format the product line uses for high-risk changes [2]. The refund flow was reviewed the same way, with a product security specialist and a fraud analyst [3]. The reviewers read the threat model 1.0.0 and the requirements 1.0.0 beforehand and checked the draft design against them, rather than reading code.

The second review on 6 February 2026 used three months of production data and the incident record of the campaign leak [4]. It also asked a question the first review had not: who else uses what this feature creates?

<a id="sec-evidence"></a>

## Evidence read

<a id="tbl-evidence"></a>**Table 1.** Evidence read in each review

| Evidence | Version 1.0 | Version 1.1 |
| :--- | :--- | :--- |
| Threat model | 1.0.0, 13 threats | 1.1.0, 15 threats |
| Security requirements | 1.0.0, 23 requirements | 1.1.0, 25 requirements |
| Sequence of save, share and convert | Design draft | As built |
| Pre-sale penetration test report | — | No finding in the feature |
| Monitoring of link opens | — | Three months |
| Campaign leak record | — | Revocation and change |

<a id="sec-business_drivers"></a>

# Business Drivers

- Ship before the sale season, eight weeks after the kick-off, in two sprints [1].
- Never expose a customer's address through a link: a competitor's sharing feature had done exactly that [1].
- Do not let saved carts become a way to game prices, promotions or limited stock.
- Keep security work proportionate. The requirements took about four person-days against a 40-day feature [1]. That is 10%; the target was under 10%. The figure covers the requirements and the threat model; this review and its six fixes took about three person-days more, inside the feature's estimate [4].

<a id="sec-architectural_approaches"></a>

# Architectural Approaches

The design adds saved carts to the checkout service rather than building a new service. The carts sit next to the active cart, with its ownership and pricing rules. Three approaches carry most of the security:

- **A capability link.** A share link carries a random 128-bit token that expires after 14 days [1]. Anyone who holds the token can read the cart, and nothing else. The token is stored only as a hash.
- **A separate shared view.** The shared view is built from items and quantities. It is not the owner's view with fields removed.
- **Price at the last moment.** A saved cart holds no price. Conversion prices it as a new order, re-validates promotions and applies quantity limits [1].

The sequence below shows the link holder's path as agreed in the design review, after AR-01, AR-04 and AR-05 [4]. It starts after the browser has fetched the page for the link. That GET returns a page with no cart data and an *Open cart* button, and the token is posted only when the person presses it. A link preview that fetches the page, or a mail scanner that also runs its script, therefore sees no cart and is not counted as an open. A scanner that presses buttons would still open the cart; it would see items and quantities.

<a id="fig-open-link"></a>

![When the link holder presses Open cart, the page posts the share token to the storefront back end for front end. The back end asks the checkout service to exchange it. The checkout service checks the token hash, expiry, revocation and the owner's account, records the open and returns a cart reference that ends when the link expires. The back end sets a host-only, secure, HttpOnly, strict same-site cookie and replaces the address with one without the token. On the next request with the cookie, the back end asks the checkout service for the shared view, the service checks expiry and revocation again and returns items and quantities only, and the back end returns the shared cart to the link holder.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: Opening a shared cart after the design review

The reviewers considered two alternatives. Sharing by invitation to a signed-in recipient would remove the capability token, but it needs every family member to hold an account, and the feature would not ship before the sale [4]. Putting the token in the URL fragment, which browsers leave out of the request, would keep it out of request URLs and access logs; the service would still receive it, in the body of the POST. The team kept the query string to ship on time and recorded the gap as exception EX-01 in the requirements; AR-10 tracks the move.

<a id="sec-findings"></a>

# Findings

AR-01 to AR-06 come from the design review of September 2025. AR-07 to AR-10 come from the first three months in production.

<a id="tbl-review-findings"></a>**Table 2.** Architecture review findings

| ID | Title | Severity | Quality attribute | Status | Owner | Due | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AR-01 | The draft builds the shared view by hiding personal fields of the owner's view and would fail AC-04 | High | Security | Mitigated | Checkout team | 2025-10-03 | Build the shared view from an allow list of item fields so that a field added later is not shared by default |
| AR-02 | The draft stores the price a cart was saved at and conversion reuses it | High | Security | Mitigated | Checkout team | 2025-10-03 | Store items and quantities only and price the cart as a new order at conversion |
| AR-03 | Limits on link opens exist only in the storefront | High | Availability | Mitigated | Checkout team | 2025-10-10 | Enforce per-account limits in the checkout service and per-client limits at the edge; alert on the invalid-token rate |
| AR-07 | The share endpoint let an internal integration create links for customers and nothing required its review | High | Security | Mitigated | Head of product security | 2025-12-12 | Accept only the customer's own session on the share endpoint and require the owning team's review for any integration that creates or carries a capability token |
| AR-04 | The token stays in the address bar and access logs on every request and link previews would open the cart | Medium | Security | Mitigated | Checkout team | 2025-10-10 | Return a page with no cart data on GET; exchange the token by POST for a cart cookie only when the person presses Open cart; replace the address; drop tokens from logs |
| AR-05 | Revocation waits for a one-hour cache to expire against the level 3 requirement SC-22 | Medium | Security | Mitigated | Checkout team | 2025-10-10 | Check revocation and account status in the service on every open and on every request with the cart cookie |
| AR-06 | No load profile for saved cart reads during the sale | Medium | Performance | Mitigated | Checkout team | 2025-10-24 | Add saved cart reads and link opens to the pre-sale load test at three times the expected rate |
| AR-08 | About 2000 invalid-token opens a week come from a few automated clients that limits slow but do not stop | Low | Security | Open | Platform team | 2026-03-31 | Treat repeated invalid opens as a signal: block those clients at the edge for the sale and pass them to the fraud team |
| AR-09 | A sharer is not told when a link is opened from many clients | Low | Security | Accepted | Checkout product owner | 2026-06-30 | Notify the sharer when a link is opened from more than a set number of clients and offer to revoke it |
| AR-10 | The share token still travels in the query string of the first request | Low | Security | Open | Checkout team | 2026-06-30 | Move the token to the URL fragment so that it is in no request URL and in no access log; keep the POST exchange that hands it to the service in the request body |

<a id="tbl-review-summary"></a>**Table 3.** Findings by severity and status

| Severity | Open | Accepted | Mitigated | Closed | Total | Share |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Critical | 0 | 0 | 0 | 0 | 0 | 0.0% |
| High | 0 | 0 | 4 | 0 | 4 | 40.0% |
| Medium | 0 | 0 | 3 | 0 | 3 | 30.0% |
| Low | 2 | 1 | 0 | 0 | 3 | 30.0% |
| **Total** | **2** | **1** | **7** | **0** | **10** | **100.0%** |

<a id="sec-finding-details"></a>

## Finding details

**AR-01, the shared view.** The session had already required that a shared cart shows items and quantities only, and AC-04 tests that a new field stays out [1]. The draft served the shared cart from the owner's cart endpoint with a flag that removed name and address. Every new field on the cart, such as a gift message or a delivery note, would then be shared until someone remembered to hide it, and AC-04 would fail. The fix is structural. The shared view now has its own allow list, and a contract test fails if a new field appears in it.

**AR-02, the stored price.** The draft saved the cart's total so that customers would see "the price you saved". Conversion would have reused it, which turns every expired promotion into a permanent one. The fix is to store no price at all. The owner's view shows the current price, and conversion prices the cart as new [1].

**AR-03, limits in the client.** The storefront limited link opens, but the checkout service accepted any rate from anything that called it directly. A rule enforced only in a client is not enforced: the sign-in codes failed exactly that way when the mobile app used an older client library that skipped a rule [5].

**AR-07, integrations.** The campaign's tool carried the link, token included, into the email tracking system, where hundreds of marketing staff could read it [1]. It got the links by calling the share endpoint for each customer through the internal service interface, which accepted internal callers [4]. So the campaign created links that no customer had chosen to share, and the design review of September had not asked who else would build on the feature. About 31,000 links stood next to customers' email addresses, and the data protection officer documented the leak as a personal data breach that did not need notification [4]. The fixes were in place on 12 December 2025, before this review, which records them as AR-07. The share endpoint now accepts only the customer's own session, and the catalogue requires that an integration carrying a capability token is reviewed by the team that owns the token [1].

**AR-08, invalid opens.** About 2,000 blocked opens a week is a trickle against checkout's capacity, and against 128-bit tokens it finds nothing [1]. It matters as a signal: a few automated clients probe the feature and are slowed, not stopped, by per-client limits. Blocking them at the edge before the sale removes them before the peak, when the same limits would also slow real customers.

<a id="sec-risks_and_non_risks"></a>

# Risks and Non-Risks

<a id="tbl-risks"></a>**Table 4.** Risks and non-risks after three months

| Item | Kind | Why |
| :--- | :--- | :--- |
| Guessing share links | Non-risk | 128-bit tokens make guessing futile at any rate; limits and alerts catch the clients that try |
| Prices and promotions | Non-risk | No price is stored; conversion prices as new |
| Limited stock | Non-risk | Saved carts reserve nothing |
| Integrations by other teams | Risk | Depends on teams recognising a capability token; AR-07 |
| Automated clients in the next sale | Risk | The limits held through the November peak, but the clients adapt; AR-08 |
| Links forwarded beyond the family | Risk, accepted | The sharer sees the number of opens, but not whether one person or twenty made them; AR-09 |
| Token in the URL of the first request | Risk, accepted until June 2026 | Exception EX-01; AR-10 |

<a id="sec-miss"></a>

## Why the design review missed AR-07

The design review looked at the feature as the checkout team would build it. The threat model had no flow out of the checkout team, so the review had nothing to ask about one, and nobody asked who could call the share endpoint besides the storefront. The campaign did not change saved carts; it consumed them. The method change for later reviews is one question on every tier 1 review agenda: which other teams will use what this feature creates, and what will they carry?

<a id="sec-recommendations"></a>

# Recommendations

1. Keep capability tokens in the trigger questions of the change template. A change that creates or carries one is a threat model trigger, wherever it is built.
2. Block clients at the edge after a threshold of invalid opens before the next sale (AR-08).
3. Move the token to the URL fragment (AR-10) and narrow exception EX-01 to what remains: the link itself, in the message the sharer sent.
4. Revisit AR-09 when link opens by many clients become measurable; until then the 14-day expiry limits a forwarded link.
5. Reuse the separate-view pattern of AR-01 for every other share feature in the storefront.

<a id="sec-action_plan"></a>

# Action Plan

<a id="tbl-actions"></a>**Table 5.** Actions after version 1.1

| Action | Owner | Due | Finding |
| :--- | :--- | :--- | :--- |
| Edge blocking of clients with repeated invalid opens, before the next sale | Platform team | 31 March 2026 | AR-08 |
| Sharer notification when a link is opened widely, re-decided | Checkout product owner | 30 June 2026 | AR-09 |
| Token in the URL fragment | Checkout team | 30 June 2026 | AR-10 |
| Integration question on every tier 1 review agenda | Head of product security | Done | AR-07 |

<a id="sec-follow_up"></a>

# Follow-up

The next review comes with the next change to sharing, or in one year. The checkout champion keeps the threat model and requirements current when other teams add integrations. The checkout product owner reviews AR-09 by its due date and either accepts it again with a new date or funds the notification.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 3.6: Security requirements for saved carts*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch03-security-requirements-and-abuse-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 6.2: Risk-based review depth*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch06-secure-code-review.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 6.6: Reviewing the refund flow*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch06-secure-code-review.qmd
4. DocForge secure software delivery examples (2026). *Saved carts case: illustrative assumptions (cases/saved-carts/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/saved-carts/assumptions.yaml
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 4.6: Threat modelling a change, not a system*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch04-threat-modelling-in-delivery-teams.qmd
