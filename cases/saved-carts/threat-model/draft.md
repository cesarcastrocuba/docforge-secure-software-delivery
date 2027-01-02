# Threat Model: Saved Carts

*A change model on the checkout service's living threat model*

2025-12-12
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers one change to the checkout service: saved carts. Signed-in customers save a cart, share it with family members through a link, and turn it into an order later, possibly at a different price [1]. The checkout service is tier 1 because it initiates payments, and the feature touches personal data, pricing and promotions [1].

The checkout service already has a living threat model, stored with its code. This document adds the change to that model instead of redoing it. The method is a change model on the living model: STRIDE on the new flows, an attack tree for the feature, and abuse cases written with the people who know how the business is abused [2]. Payment is out of scope; conversion hands a cart to the existing order flow unchanged.

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The change met the triggers for a model: a new external entry point and a change to a tier 1 function [2]. It also reaches personal data without a sign-in and touches prices. The checkout champion ran a one-hour session with a fraud analyst and a product security engineer on 17 September 2025 [1] [3].

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Customers' names and delivery addresses | A competitor leaked addresses through guessable share links [1] | Customer profile, read by the checkout service |
| Share tokens | Anyone holding one can see a cart without signing in | Saved carts store (as hashes) and the links customers send |
| Prices and promotions | A saved cart can outlive the promotion it was built in [1] | Pricing and promotions service |
| Limited stock | Carts saved in bulk could hold items away from other customers [1] | Inventory service, read at conversion |
| Checkout availability in the sale | The sale season starts eight weeks after the kick-off [1] | Checkout service |

<a id="sec-attackers"></a>

## Attackers we design against

- **A curious or hostile link holder**: a family member, or anyone a link was forwarded to.
- **A bargain hunter** who games prices, promotions and limited stock, often with scripts.
- **An outside attacker** who enumerates links or identifiers at scale.
- **A well-meaning colleague** in another team who builds on the feature without knowing its rules. Version 1.0 did not list this attacker; [What launch showed](#sec-what-launch-showed) explains why version 1.1 does.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows the change. The three new flows are saving and sharing, opening a shared cart and converting a cart; version 1.1 adds the campaign flows. The new trust boundary is the link holder: for the first time, a person who has not signed in reaches a customer's data in the checkout service. The internet boundary runs between the two people at the top and the storefront back end; it is not drawn as a box.

<a id="fig-dfd"></a>

![Elements: Signed-in customer (external), 1. Storefront BFF (process), Link holder (external), D1 Saved carts (store), 2. Checkout service (process), 3. Pricing (process), D2 Customer profile (store), 4. Order flow (process), Inventory service (external), 5. Campaign email (process), Existing payment flow (external), Email tracking system (external). Boundaries: Checkout team, Marketing. Relations: save, share, convert; link; token by POST; items, quantities; cart requests, token; carts, token hashes; owner name; items to price; prices, valid promotions; converted cart; stock; order; create links; links with tokens; tracked links.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Saved carts in the checkout service

Tokens are stored only as hashes, so the saved carts store cannot leak a working link: a token exists in clear only in the response that creates it and in the link the sharer sends. The checkout service reads the owner's name from the profile for the owner's own view; the shared view never reads it. The campaign flows belong to marketing and were added a month after launch. Marketing's email tool called the checkout service's share endpoint for each customer in the campaign, through the internal service interface, and received a fresh link with its token. They are drawn because the leak in version 1.1 travelled along them.

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Trust boundaries of the change

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Internet to storefront | Customers and link holders | A link holder is not signed in: only the token decides what they see |
| Storefront to checkout service | Cart requests | The service, not the client, decides what each caller may read or change |
| Checkout team to marketing | Link requests and links (version 1.1) | A link is created only by the customer who shares it, in their own session, and goes only where they send it |

<a id="sec-threats"></a>

# Threats

T-02 is the only threat rated high for both likelihood and impact: a shared view that shows the sharer's address is the competitor's leak. Five others are rated medium and high: T-01, T-05, T-06, T-08 and T-15. The team put T-05 beside T-02 for one reason. A share token shows items and quantities at worst, while a cart identifier that is not checked opens the owner's own view, with name and address. Both are closed in the service, not in the client. The sign-in codes showed why: a rule sat in the client library, and an app with an older version of it skipped the rule [4].

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | 2. Checkout service | S | An attacker guesses or enumerates share links and opens other customers' carts | Medium | High | High | Share tokens of 128 random bits from a cryptographically secure generator; tokens expire after 14 days; opens of invalid tokens rate-limited and monitored | Mitigated | Low |
| T-02 | 2. Checkout service | I | The shared view shows the sharer's name or delivery address to the link holder | High | High | High | The shared view is built in the service from an allow list of item fields: items and quantities only | Mitigated | Low |
| T-03 | 3. Pricing | T | A customer converts a saved cart after a promotion ends and pays the promotional price | High | Medium | High | Conversion re-prices every item and re-validates every promotion at the time of the order | Mitigated | Low |
| T-05 | 2. Checkout service | E | A signed-in customer reads or changes another customer's saved cart by changing its identifier | Medium | High | High | Ownership checked in the service for every cart identifier; share tokens are separate from cart identifiers and grant read access only | Mitigated | Low |
| T-06 | 1. Storefront BFF | I | A share token leaks through the Referer header to third-party scripts or through access logs | Medium | High | High | Shared cart page sends Referrer-Policy no-referrer and loads no third-party scripts; tokens dropped from access logs; from 1.0.1 the page exchanges the token by a POST for a cart-scoped cookie and removes it from the address bar; the first request still carries it in its URL (exception EX-01) | Mitigated | Low |
| T-08 | 2. Checkout service | D | Automated clients open links or save carts at a rate that degrades checkout at the sale peak | Medium | High | High | Per-client limits at the edge and per-account limits in the service on link opens and saves; anti-automation on the shared cart page; alerts on invalid-token rates | Mitigated | Medium |
| T-14 | 1. Storefront BFF | I | Link-preview services and URL scanners in messaging and mail fetch a share link and keep it | High | Medium | High | A GET of the link returns a page shell with generic preview metadata and no cart data; the token is posted only when a person presses Open cart so a scanner that runs the page's script opens nothing; the link itself stays in the message for up to 14 days (exception EX-01) | Mitigated | Low |
| T-15 | 5. Campaign email | I | An integration built by another team creates share links for customers and copies them into a system many people can read | Medium | High | High | The share endpoint accepts only the signed-in customer's own session; campaign links go to the signed-in cart page and carry no token; exposed tokens revoked; integrations that carry a capability token are reviewed by the team that owns the token | Mitigated | Medium |
| T-04 | D1 Saved carts | D | Saved carts in bulk hold limited stock away from other customers | Medium | Medium | Medium | Saved carts never reserve stock; at most 20 saved carts per customer | Mitigated | Low |
| T-07 | 2. Checkout service | T | A link holder uses the token to change the sharer's cart | Medium | Medium | Medium | The token grants read access only; a link holder can copy the items into their own cart and nothing else | Mitigated | Low |
| T-12 | 4. Order flow | T | Converting a saved cart bypasses per-customer quantity limits on limited items | Medium | Medium | Medium | Conversion applies the same quantity limits as a new order | Mitigated | Low |
| T-09 | D1 Saved carts | T | A cart name carries script that runs in the owner's pages or in the support tool that lists a customer's carts | Low | Medium | Low | Cart names validated in the service as plain text of at most 40 characters and encoded on output | Mitigated | Low |
| T-10 | 2. Checkout service | R | A sharer cannot tell whether or how often a link was opened | Medium | Low | Low | Opens recorded per token with time and client type and no personal data of the opener; the sharer sees the number of opens but not of distinct people or devices | Mitigated | Low |
| T-11 | 2. Checkout service | E | A link keeps granting access after the sharer revokes it or closes the account | Low | Medium | Low | Revocation and account status checked in the service on every open and from 1.0.1 on every request with the cart cookie; tokens deleted with the account | Mitigated | Low |
| T-13 | D1 Saved carts | I | Saved carts and their links keep personal data longer than the feature needs | Medium | Low | Low | Saved carts deleted after 90 days without use; links expire after 14 days | Mitigated | Low |

<a id="tbl-risk-matrix"></a>**Table 4.** Likelihood x impact matrix

| Likelihood \ Impact | Low | Medium | High |
| :--- | :--- | :--- | :--- |
| High | — | T-03, T-14 | T-02 |
| Medium | T-10, T-13 | T-04, T-07, T-12 | T-01, T-05, T-06, T-08, T-15 |
| Low | — | T-09, T-11 | — |

<a id="sec-abuse-cases"></a>

## Abuse cases

The session listed 11 abuse cases [1]; the first four rows are the ones the session ranked first [3]. Each maps to threats in the table, and through them to the acceptance criteria in the security requirements.

<a id="tbl-abuse"></a>**Table 5.** Abuse cases from the session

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

<a id="sec-attack-tree"></a>

## How the feature could be abused

[Figure 2](#fig-attack-tree) puts the abuse together from the attacker's side. Any one leaf is enough; each names the control in its way.

<a id="fig-attack-tree"></a>

![Attack tree. An attacker gets value out of saved carts by reading other customers' personal data or by gaining money or stock. Personal data: guessing a share link, answered by 128-bit tokens and rate limits; changing a cart identifier, answered by ownership checks in the service; reading a leaked link, answered by the POST exchange, no-referrer and review of integrations that carry tokens. Money or stock: converting at an expired price, answered by re-pricing at conversion; holding limited stock, answered by no reservation and 20 carts at most; exceeding quantity limits, answered by the same limits at conversion.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Get value out of saved carts

Feasibility is rated without the controls: a guessable link is exactly how the competitor leaked addresses. In version 1.0, the leaked-link leaf covered referrers and logs only. The design review added link previews (T-14), and the campaign showed a fourth route: a system outside the checkout team that creates and stores links.

<a id="sec-mitigations"></a>

# Mitigations

Each mitigation is a backlog item. The session wrote 14 acceptance criteria for them, 12 automated as tests in the checkout pipeline [1]. The two manual ones are the limit on link opens, checked in the load test before the sale (T-08), and the absence of tokens from access logs, checked by inspection (T-06). The design review added three automated criteria for the token exchange, the cart cookie and revocation (T-06, T-11, T-14), and version 1.1 a manual one: the review of integrations that carry a token (T-15). That is 18 criteria, 15 of them automated. The security requirements document holds the criteria and their ASVS references. The requirements work, before the design review, took about four person-days across the team, the champion and the specialists, against a feature estimate of 40 person-days [1].

Three decisions shaped the design more than any single control:

- **No stock reservation.** It removes a class of abuse (T-04) instead of limiting it, and costs customers nothing: a saved cart was never a promise of stock [1].
- **Re-price at conversion.** A saved cart stores items and quantities, never a price. The order flow prices it as if it were new, so no stored price can be replayed (T-03) [1].
- **The shared view is a different view.** The session required that a shared cart shows items and quantities only [1]. The design review made it structural: the view is built from an allow list of item fields, not by hiding fields of the owner's view, so a field added later is not shared by default (T-02).

<a id="sec-what-launch-showed"></a>

## What launch showed

The feature went live on 3 November 2025 and the penetration test before the sale found no issue in it [1] [3]. A month later marketing started a campaign that emailed customers their saved carts with a "buy now" link. The link was built by a marketing tool outside the checkout team's control and carried the share token in clear in the email tracking system, where hundreds of marketing staff could read it [1]. The tool got the tokens by calling the share endpoint for each customer, which the internal service interface allowed [3].

Two things were wrong. The model had no flow out of the checkout team, so nobody asked who else could create a link. And the share endpoint trusted internal callers: it let a service create a link that no customer had chosen to share. The requirement that share links are visible only to the sharer and the people they choose had been applied to the feature, not to integrations other teams built on it [1]. Version 1.1 adds the campaign flows, the colleague as an attacker and T-15, and the share endpoint now accepts only the customer's own session. The exposed tokens were revoked, and the campaign now links to the signed-in cart page [1].

The leak was also a personal data breach. The tracking system held about 31,000 links next to the email addresses they were sent to, so a colleague who opened one could see what a named customer meant to buy. The data protection officer assessed it on 9 December, the day after it was found. The readers were staff bound by confidentiality, the shared view shows no name or delivery address, and every token had been revoked. The officer judged a risk to customers unlikely, so the breach was documented under Article 33(5) of the GDPR and not notified to the supervisory authority under Article 33(1) [5] [3].

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 6.** Residual risk

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-08 | Medium | The limits, set from last year's sale profile, held through the November peak; the season is still running and automated clients keep probing | Checkout product owner |
| T-15 | Medium | Review depends on other teams knowing that a token is a capability | Checkout product owner |
| T-06, T-14 | Low, under exception EX-01 | The link stays in the message the sharer sent and its token in the URL of the first request: whoever stores either can open the cart for up to 14 days and sees items and quantities. EX-01 in the security requirements accepts this until 30 June 2026 | Checkout product owner |
| T-02, T-05 | Low | Covered by tests that call the service directly, not through the storefront | Checkout champion |

The checkout product owner accepted these residual risks until the feature's review three months after launch, planned for February 2026; the exception for T-06 and T-14 has its own date.

<a id="sec-assumptions"></a>

# Assumptions

- The service template's authentication, session handling and logging are correct; the checkout service's system model covers them [6].
- The storefront loads no third-party script on the shared cart page; the page has its own content security policy.
- The ratings are the judgement of the three people in the session; the fraud analyst set the likelihoods for prices and stock from last season's cases [3].

<a id="sec-validation"></a>

# Validation

Every mitigation is checked by an acceptance criterion, except the open records of T-10, whose count the sharer sees, and the retention job of T-13, checked by its monthly report. The tests for T-02 and T-05 call the checkout service directly, without the storefront, so a client that forgets a rule cannot hide a gap [4]. The penetration test before the sale covered the shared cart page and the conversion. Monitoring reports invalid-token opens per week, which feeds T-01 and T-08. The model is updated when a flow is added, including flows that other teams build on the feature.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 3.6: Security requirements for saved carts*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch03-security-requirements-and-abuse-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 4.1: Lightweight and continuous threat modelling*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch04-threat-modelling-in-delivery-teams.qmd
3. DocForge secure software delivery examples (2026). *Saved carts case: illustrative assumptions (cases/saved-carts/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/saved-carts/assumptions.yaml
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 4.6: Threat modelling a change, not a system*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch04-threat-modelling-in-delivery-teams.qmd
5. European Union (2016). *Regulation (EU) 2016/679, General Data Protection Regulation*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 1.6: Baseline of the checkout delivery system*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
