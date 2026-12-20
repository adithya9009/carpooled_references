# Carpooled — BMC Research Framework and Section 1 Analysis

**Repository:** `adithya9009/carpooled_references`  
**Research purpose:** Business Model Canvas (BMC) contest submission  
**Research snapshot date:** 20 December 2026  
**Status:** Working research document. Findings must be updated if newer evidence becomes available.

---

## Research framework — all six sections

This framework defines the research required for the Carpooled BMC. It separates verified external evidence, proposed product capabilities, assumptions, and evidence still to be collected. It does not imply that Carpooled has launched or that a pilot has occurred.

### Section 1 — Competitor analysis

**Objective:** Understand existing alternatives, their customer propositions, pricing, coverage, strengths, and publicly evidenced customer pain points.

**Competitor set:**
- Quick Ride — Indian carpooling, bikepooling and taxi platform.
- sRide — carpooling and Taxipool platform with a professional-commuter focus.
- BlaBlaCar — major intercity carpooling platform in India.

**Research questions:**
1. What transport categories and use cases does each competitor support?
2. What prices, fees, subscriptions or cost-sharing rules are publicly disclosed?
3. Which cities and routes are explicitly listed?
4. What trust, verification, matching, booking, cancellation and support features are documented?
5. What customer complaints recur in public reviews or independent reporting?
6. Which gaps are genuinely evidenced, and which are merely opportunities Carpooled would like to address?

**Evidence required:** Official product/pricing/terms pages, app-store listings and reviews, reputable independent reporting, and dated examples. Customer reviews are anecdotal signals, not representative surveys.

**Deliverable:** Competitor matrix, evidence-backed customer pain points, defensible differentiation statement, source log.

**Current status:** Preliminary desk research completed; direct app-flow tests, systematic review sampling and comparable live-journey price checks remain outstanding.

### Section 2 — Unit economics

**Objective:** Estimate whether one completed booking can generate positive contribution and determine the booking volume required to cover fixed costs.

**Correct unit of analysis:** One completed booking. Do not treat a journey's entire fare as Carpooled revenue.

**Required calculations:**
- Gross booking value (GBV) = total journey amount paid or contributed.
- Platform revenue per booking = commission and/or service fee actually retained by Carpooled.
- Variable cost per booking = payment processing + variable maps/routing/API usage + variable support/verification/refund costs.
- Contribution per booking = platform revenue − variable costs.
- Monthly operating contribution = contribution per booking × completed bookings.
- Break-even bookings per month = monthly fixed operating costs ÷ contribution per booking.

**Inputs to research:** Proposed take rate, payment gateway pricing, hosting/database costs, maps/routing pricing, verification costs, customer support assumptions, refunds/cancellations, fixed development and maintenance costs.

**Rules:** Label every assumed value; cite every sourced price; show low/base/high scenarios; do not invent real transaction data. Separate private carpool cost-sharing from commercial-provider fares and platform revenue.

**Deliverable:** Transparent calculation sheet, assumptions register, sensitivity analysis and break-even estimate.

**Current status:** Formula and cost categories identified; numerical inputs and a selected monetisation model are not yet validated.

### Section 3 — Market validation

**Objective:** Test whether the problem is important enough that intended users would actually adopt the proposed service.

**Research questions:**
1. How do people currently arrange daily and intercity travel?
2. What problems do passengers and providers experience?
3. Which transport categories are most relevant?
4. How often would respondents use a service like this?
5. What trust, safety, reliability and price conditions would affect adoption?
6. Would providers list availability and respond to requests?

**Evidence required:** A clearly described survey sample, neutral questions, response counts, respondent profile at a non-identifying level, interview notes with consent, and provider feedback. Distinguish stated interest from actual usage or willingness to pay.

**Deliverable:** Survey summary, interview themes, demand signals, limitations and implications for product scope.

**Current status:** Not yet validated. Survey design and real responses are still required. Do not fabricate survey results or interview quotes.

### Section 4 — Business model validation

**Objective:** Select a coherent way for Carpooled to earn revenue while keeping private cost-sharing distinct from commercial transport.

**Models to evaluate:**
- Booking commission on eligible commercial-provider bookings.
- Passenger-facing platform/service fee.
- Provider subscription or listing plan.
- Freemium access with paid provider tools or premium features.
- Category-specific combinations, if operationally and legally appropriate.

**Validation questions:** Who pays? At what event? What value do they receive? Is the fee acceptable? Does it conflict with cost-sharing rules for private carpooling? What happens on cancellations, refunds and failed matches?

**Evidence required:** Competitor pricing, customer/provider willingness-to-pay research, payment-processing costs, regulatory and contractual review.

**Deliverable:** Primary model, secondary/optional revenue streams, pricing logic, and explanation of why the model fits each transport category.

**Current status:** Candidate revenue streams identified; primary model not selected or validated.

### Section 5 — Social and environmental impact

**Objective:** Explain the potential public benefit and define measurable indicators without presenting hypothetical benefits as achieved results.

**Potential social outcomes:** Better discovery of shared journeys, improved utilisation of existing transport capacity, cost-sharing opportunities for private journeys, and discovery for eligible professional providers.

**Potential environmental outcomes:** Higher vehicle occupancy and fewer separate vehicle trips, but only when a shared booking replaces journeys that otherwise would have occurred separately.

**Indicators to define:**
- Completed shared journeys.
- Average occupancy per completed journey.
- Share of journeys that replaced a separate trip.
- Estimated vehicle-kilometres avoided.
- Estimated fuel and emissions avoided.
- Passenger cost difference against a stated alternative.
- Cancellations and unsuccessful matches (to avoid overstating impact).

**Method:** State assumptions and baseline clearly. Do not equate all shared rides with avoided vehicle trips. Use a recognised emissions factor only after selecting a defensible methodology.

**Deliverable:** Impact logic, formulas, scenario estimates and measurement plan.

**Current status:** Potential impacts and indicators identified; no actual usage or measured environmental outcomes exist.

### Section 6 — Prototype evidence

**Objective:** Show what has actually been designed or implemented and distinguish it from roadmap concepts.

**Evidence to collect:**
- Actual screenshots or a recorded demonstration of the current prototype.
- A feature-by-feature status: implemented, partially implemented, mock-up, planned.
- Demonstration of search, route matching, provider discovery, booking confirmation and cancellation only where those flows really work.
- Test cases, observed outputs, limitations and known defects.
- Architecture evidence only as supporting material, not as proof of a working user-facing product.

**Rules:** Never present a specification, mock-up or planned feature as a working feature. Do not fabricate screenshots, users, bookings or test results.

**Deliverable:** Prototype evidence slide and concise implementation-status table.

**Current status:** Product/technical specification exists in the repository, but this research record does not establish that the proposed consumer app workflows are implemented and working. Actual prototype evidence is still required.

---

# Section 1 — Competitor analysis: full research record

## 1.1 Executive conclusion

The competitor review shows that important parts of Carpooled's concept already exist in the market. Quick Ride combines carpooling, bikepooling and taxi services; sRide offers carpooling and Taxipool; BlaBlaCar has a substantial intercity carpooling presence in India.

Therefore, Carpooled must **not** claim that it is the first platform to combine carpooling with taxis, that competitors lack recurring rides, or that competitors only support passenger-initiated discovery.

The defensible proposed distinction is narrower: Carpooled is designed as a category-specific shared-transport discovery marketplace spanning private carpooling and professional transport categories (such as autos, taxis, vans/minibuses and buses), with passenger-led and provider-led discovery workflows. This remains a product-design hypothesis; competitor research alone does not prove uniqueness, customer demand or execution advantage.

Public reviews reveal recurring customer-experience concerns around ride availability, cancellations, payment/wallet clarity, pickup coordination and support. These concerns create opportunities for Carpooled's design, but individual reviews do not establish the frequency of a problem across the whole customer base.

## 1.2 Competitor profiles

### A. Quick Ride

**Positioning and coverage**
- Google Play describes Quick Ride as a carpool, bikepool and taxi booking app.
- Its listing reports a strong presence in Bengaluru, Delhi-NCR, Mumbai, Pune, Chennai, Hyderabad, Kolkata, Kochi and Trivandrum.
- The Google Play listing snapshot retrieved for this research showed approximately 4.5 stars and 105,000 ratings/reviews, with 5M+ downloads. Store metrics change over time and are not independently audited measures of service quality.

**Public customer-review signals**
- A 2 October 2026 reviewer described repeated difficulty finding a match, a ride that was accepted but not started, a wallet deduction, and difficulty recovering wallet funds.
- A 24 November 2026 reviewer described a payment/confirmation interface problem and a disputed deduction where the reviewer said the ride did not take place.
- A 22 July 2026 reviewer reported that a scheduled taxi had not been assigned after the pickup time and that support advised cancellation.
- Other displayed reviews mention unclear pickup/drop-off details, communication difficulty, stuck wallet balances, and support responsiveness.

**Interpretation**
These are examples of reported user experiences, not verified findings about every transaction or a statistically representative sample. They suggest areas worth testing: match reliability, booking-state clarity, payment-state transparency, wallet/refund rules, pickup information and escalation support.

**Potential Carpooled response**
- Make the booking state explicit: requested, provider accepted, participant confirmed, locked, in progress, completed or cancelled.
- Do not treat a proposed match as a confirmed booking.
- Show payment amount, payment status, refund eligibility and wallet terms before confirmation.
- Show clear pickup/drop-off details and provide a documented issue-reporting route.

**Sources**
- Google Play listing and displayed reviews: https://play.google.com/store/apps/details?id=com.disha.quickride
- Quick Ride terms (effective 31 October 2026): https://quickride.in/carpool-terms-and-conditions.php
- Quick Ride official website: https://www.quickride.in/

### B. sRide

**Positioning and coverage**
- Google Play describes sRide as a carpooling app for professionals and advertises verified profiles, work-email verification, in-app chat, GPS tracking and rider reviews.
- Its product is also described as Carpool & Taxipool; therefore, it would be inaccurate to describe sRide as only a private-car commute platform.
- The Google Play snapshot retrieved for this research showed approximately 3.7 stars, around 84,700–84,900 reviews and 1M+ downloads. Figures vary slightly between listing snapshots and should be rechecked before final publication.

**Public customer-review signals**
- A 4 December 2026 reviewer complained that a paid subscription was required to book, that listed users did not appear to follow their stated availability, and that rides were cancelled at short notice.
- A 5 December 2026 reviewer described an account-balance expiry concern and said they had not understood the time limit before adding funds.
- A 8 December 2026 reviewer described a payment for a ride that they said was not taken and dissatisfaction with the refund/support process.
- Other displayed reviews object to a fixed membership model for occasional users and request a per-ride payment alternative.

**Interpretation**
These reviews indicate potential friction around subscription value, provider reliability, cancellations, prepaid balances and refunds. They do not prove that the subscription or service is universally unsatisfactory. The official listing also advertises trust and communication features, which should be acknowledged in a fair comparison.

**Potential Carpooled response**
- Explain any subscription or service fee before users commit.
- Consider a pay-per-booking option for occasional users if unit economics support it.
- Display provider availability with a freshness timestamp and require reconfirmation.
- Publish clear cancellation, balance-expiry and refund terms.

**Sources**
- Google Play listing and displayed reviews: https://play.google.com/store/apps/details?id=co.sride
- Alternate listing snapshot: https://play.google.com/store/apps/details?hl=en&id=co.sride

### C. BlaBlaCar

**Positioning and India context**
- BlaBlaCar is a major intercity carpooling platform in India.
- TechCrunch's 25 October 2025 report described India as BlaBlaCar's largest market at that time and reported strong growth in intercity carpooling. The article's market and passenger figures are company-provided or estimates cited in the reporting, not Carpooled market research.
- The report describes driver-posted journeys and the platform's use of identity checks, ratings/reviews and meeting-point logic.

**Publicly reported customer concerns**
- The TechCrunch investigation reported that some users found customer support difficult to reach and received automated responses.
- It also reported user frustration with last-minute cancellations by drivers or passengers, including cancellations around the meeting point.
- The report noted the absence of live location sharing at the time of publication.
- The same report described BlaBlaCar's response: it uses a blended support model, said more than 70% of trips in India were made with drivers who completed government ID verification, and explained that identity verification is one part of a broader trust-and-safety framework.
- The article also described the company's meeting-point logic, which is intended to improve pickup coordination in Indian conditions.

**Interpretation**
This reporting gives stronger context than isolated reviews, but it is dated October 2025 and should not be treated as proof that every limitation remains unchanged in December 2026. In particular, live-location functionality may have changed since publication and needs a current app check.

**Potential Carpooled response**
- Make journey status and pickup coordination central to the booking flow.
- Provide clear cancellation notices and a structured recovery process.
- Offer support escalation and traceable complaint status.
- Treat identity verification as one layer of trust, not the only safety measure.

**Sources**
- TechCrunch, 25 October 2025: https://techcrunch.com/2025/10/25/india-the-market-blablacar-once-walked-away-from-is-now-its-biggest/
- BlaBlaCar India terms: https://legal.blablacar.com/en-in/terms-and-conditions/

## 1.3 Cross-competitor customer pain-point matrix

| Pain point | Quick Ride evidence | sRide evidence | BlaBlaCar evidence | Strength of evidence |
|---|---|---|---|---|
| Ride availability / matching reliability | Review examples report difficulty finding a match or taxi assignment | Review example questions whether listed availability is dependable | Not a central finding in the cited report | Public review examples; anecdotal |
| Last-minute cancellation | Not established by the examples selected here | Review example reports last-minute cancellations | Reported by TechCrunch from user accounts | Review example plus independent reporting |
| Payment / wallet clarity | Reviews report disputed deductions and wallet/refund concerns | Reviews report prepaid balance, subscription and refund concerns | Not established as a major concern in the cited article | Public review examples; anecdotal |
| Subscription value | Not established by selected evidence | Reviews object to paid membership and fixed subscription for occasional users | Not the focus of cited reporting | Public review examples |
| Pickup coordination | Review example reports unclear pickup/drop-off information | Not established by selected evidence | TechCrunch discusses meeting-point coordination and product changes | Review example plus independent reporting |
| Customer support | Review examples complain about responsiveness | Review examples complain about refund/support handling | TechCrunch reports users having difficulty reaching support | Review examples plus independent reporting |
| Live location | Not established by selected evidence | Listing advertises GPS tracking | TechCrunch reported absence at article date | Time-sensitive; recheck current product |

**Evidence discipline:** “Not established” means the sources selected for this research did not substantiate the issue. It does not mean the competitor lacks the feature or never experiences the problem.

## 1.4 What Carpooled can credibly claim

### Proposed differentiation
Carpooled proposes to unify:
1. Private carpooling with transparent cost-sharing.
2. Professional transport discovery, including taxis and other eligible provider categories.
3. Passenger-led discovery (a passenger searches for a suitable journey/provider).
4. Provider-led discovery (a provider lists availability and discovers compatible requests).
5. Category-specific matching rules rather than applying one generic matching flow to every vehicle type.
6. Recurring journey discovery and user-controlled confirmation.

### Claims to avoid
Do not claim:
- “Carpooled is India's first all-in-one shared transport platform.”
- “No competitor combines carpooling and taxis.”
- “Competitors do not support recurring journeys.”
- “Competitors only allow passengers to search.”
- “Carpooled has better matching or higher reliability.”
- “Carpooled reduces emissions by a stated percentage” without a defined baseline and measured/defensible calculation.

The current evidence does not support these statements.

### Recommended contest wording
> Carpooled proposes a unified, category-specific shared-transport discovery marketplace. Unlike products primarily positioned around a particular commute or intercity carpool use case, Carpooled is designed to connect passengers with both private vehicle owners and professional transport providers. Its proposed differentiation is the integration of passenger-led and provider-led discovery, recurring journey matching and transport-category-specific workflows. This positioning is a design hypothesis that requires prototype testing and customer validation.

## 1.5 Presentation-ready competitor weakness summary

- **Quick Ride:** Public reviews include reports of unsuccessful matching or cab assignment, unclear booking/payment states, wallet/refund concerns and pickup/communication issues.
- **sRide:** Public reviews include concerns about paid membership value, provider availability, last-minute cancellations, prepaid balances and refund handling.
- **BlaBlaCar:** Independent reporting has documented user concerns about support access and last-minute cancellations, while also describing product efforts to improve meeting-point coordination and the company's layered verification approach.

**Carpooled opportunity:** Design for explicit booking confirmation, reliable availability signals, transparent charges/refunds, clear pickup coordination, cancellation handling and traceable customer support.

## 1.6 Remaining validation tasks for Section 1

1. Test current versions of the competitor apps using eligible adult accounts and lawful, ordinary user flows; record date, app version, location and what was actually observed.
2. Compare equivalent sample journeys (same route, date/time, passenger count and booking conditions). Record the displayed fare and fees; do not compare unrelated routes.
3. Review a defined sample of recent reviews per competitor, classify them using the same categories, and report counts with the sampling method. Avoid selecting only negative reviews.
4. Check whether BlaBlaCar has introduced live location sharing or other relevant product changes since the October 2025 report.
5. Verify current subscription and payment terms for sRide and current platform fee disclosures for Quick Ride.
6. Obtain direct user interviews about alternatives used and problems experienced; do not present competitor-review analysis as Carpooled customer validation.

## 1.7 Section 1 final status

**Completed for desk-research purposes:** competitor set, initial feature positioning, public review examples, independent reporting, cross-competitor pain-point matrix, proposed responses and a defensible differentiation statement.

**Not yet complete as primary research:** systematic review sampling, direct app testing, like-for-like live price comparisons, current feature verification and interviews with intended users.

The section is therefore **preliminary desk research completed; validation pending**. It is suitable as a research foundation, but any final contest claims should retain the caveats above.

---

## Source register

All URLs below were consulted for this research snapshot on 20 December 2026. Store ratings, review counts and displayed review content can change.

1. Quick Ride — Google Play listing and customer reviews: https://play.google.com/store/apps/details?id=com.disha.quickride
2. Quick Ride — Carpooling terms, effective 31 October 2026: https://quickride.in/carpool-terms-and-conditions.php
3. Quick Ride — official website: https://www.quickride.in/
4. sRide — Google Play listing and customer reviews: https://play.google.com/store/apps/details?id=co.sride
5. BlaBlaCar India — TechCrunch investigation, 25 October 2025: https://techcrunch.com/2025/10/25/india-the-market-blablacar-once-walked-away-from-is-now-its-biggest/
6. BlaBlaCar — India terms and conditions: https://legal.blablacar.com/en-in/terms-and-conditions/

## Research integrity notes

- Company websites and app-store descriptions establish what companies advertise, not independent proof of performance.
- Google Play review excerpts are individual user reports. They can identify hypotheses but cannot establish complaint prevalence or causation.
- Independent journalism provides context but can become outdated as apps change.
- Carpooled's architecture, feature list and proposed matching logic are not proof of an implemented product.
- No survey results, interviews, Carpooled usage metrics, completed bookings, financial results or measured environmental savings are asserted in this document.


---

# Section 2 — Unit economics: research and illustrative model

## 2.1 Executive summary

The correct unit for Carpooled's unit economics is **one successfully completed booking**. The full fare paid by a passenger is not Carpooled's revenue. Platform revenue is only the commission or service fee retained by Carpooled.

For this contest model, the recommended starting hypothesis is:
- **Private carpooling:** transparent cost-sharing between participants; no commercial commission is assumed in the base case.
- **Professional transport bookings:** test a hypothetical 10% commission on completed bookings, charged to the provider or otherwise transparently disclosed.
- **No revenue is recognised on an unsuccessful match or cancelled booking** in the base calculation.

The 10% commission is a modelling assumption for scenario analysis. It is not a verified Carpooled price, an industry standard, or evidence of provider willingness to pay.

## 2.2 Separate the transaction types

| Transaction type | Journey money | Proposed Carpooled revenue in this model |
|---|---|---|
| Private carpool | Participants share eligible journey costs | ₹0 assumed platform commission in base case; any future service fee requires separate validation and clear disclosure |
| Professional transport | Passenger pays a commercial fare to a provider | Hypothetical 10% provider commission on a completed booking |
| Failed match / cancelled booking | No completed journey | ₹0 in the base case; do not assume a cancellation fee without a defined policy |

This separation is important: private cost-sharing should not be described as taxi-style commercial revenue.

## 2.3 Core formulas

Let:
- GBV = gross booking value (the full booking amount).
- c = platform commission rate.
- PG = payment gateway cost, including applicable tax on the gateway fee.
- V = other variable operating cost attributable to the booking.
- F = monthly fixed operating cost.
- N = number of completed bookings per month.

Then:

1. **Platform revenue per booking** = GBV × c
2. **Payment processing cost** = amount processed × gateway rate × (1 + GST rate on the gateway service)
3. **Contribution per booking** = platform revenue − payment processing cost − other variable costs
4. **Monthly contribution** = contribution per booking × N
5. **Monthly operating result before excluded costs/taxes** = monthly contribution − F
6. **Break-even completed bookings per month** = F ÷ contribution per booking, rounded up, provided contribution per booking is positive.

Do not subtract the provider's fare payout from Carpooled revenue if the model records only Carpooled's commission as revenue. If the platform collects and remits the full fare, the payment-processing cost may nevertheless be calculated on the full amount processed.

## 2.4 Published cost benchmarks

### Payment gateway

- Razorpay's published standard domestic Payment Gateway rate is 2% plus applicable GST, with no standard setup fee or annual maintenance charge described in its February 2026 article. The article also describes a limited new-merchant offer; this model does **not** rely on that offer. Actual rates depend on the merchant agreement, payment method and applicable terms.
- Cashfree's published pricing article lists 1.95% for several domestic card, net-banking and wallet methods, excluding 18% GST, and says pricing differs by payment method. The model uses Razorpay's 2% reference rate as a simple conservative illustrative input, not as a selected vendor.

### Routing and mapping

Google Maps Platform publishes usage-based India pricing, including monthly free usage thresholds and per-event pricing for Routes APIs. Carpooled's proposed technical design instead identifies OSRM as its routing engine. Therefore:
- Do not add Google Maps charges automatically to the base case.
- If OSRM is self-hosted, account for the compute, storage, bandwidth, monitoring and maintenance needed to operate it.
- If a paid maps/routing provider is later selected, calculate API cost from actual request volume and the relevant SKU.

### Hosting

AWS Lightsail publicly lists small virtual-server plans starting at US$5/month. This is only a reference point for a basic virtual server. It is not a complete production cost estimate and does not include a validated Carpooled architecture, high availability, managed database, backups, monitoring, security, support or scale requirements.

### Sources
1. Razorpay, “Payment Gateway Pricing and Fees Explained,” 13 February 2026: https://razorpay.com/blog/razorpay-payment-gateway-pricing-explained/
2. Cashfree, “Payment Gateway Charges in India”: https://www.cashfree.com/blog/payment-gateway-charges-india-free-payment-gateway/
3. Google Maps Platform India pricing: https://developers.google.com/maps/billing-and-pricing/pricing-india
4. Google Maps Routes API billing: https://developers.google.com/maps/documentation/routes/usage-and-billing
5. AWS Lightsail pricing: https://aws.amazon.com/lightsail/pricing/

## 2.5 Illustrative base-case calculation

This example demonstrates the calculation method. **Every business input below is hypothetical**, not an observed Carpooled transaction.

### Assumptions

| Input | Illustrative value | Classification |
|---|---:|---|
| Completed professional booking fare (GBV) | ₹500 | Hypothetical example |
| Provider commission | 10% | Proposed assumption; unvalidated |
| Gateway rate | 2% | Published Razorpay standard domestic rate used as benchmark |
| GST on gateway fee | 18% | Applied to gateway service fee in this illustration |
| Other variable costs per completed booking | ₹3 | Hypothetical allocation for routing/notifications/support |
| Monthly fixed operating costs | ₹30,000 | Hypothetical contest scenario, not a vendor quote |

### Calculation

1. Platform revenue = ₹500 × 10% = **₹50.00**
2. Gateway fee before GST = ₹500 × 2% = **₹10.00**
3. GST on gateway fee = ₹10 × 18% = **₹1.80**
4. Total payment processing cost = ₹10 + ₹1.80 = **₹11.80**
5. Other variable costs = **₹3.00**
6. Total variable cost = ₹11.80 + ₹3.00 = **₹14.80**
7. Contribution per completed booking = ₹50 − ₹14.80 = **₹35.20**
8. Contribution as a share of GBV = ₹35.20 ÷ ₹500 = **7.04%**
9. Break-even bookings at ₹30,000 fixed cost = ₹30,000 ÷ ₹35.20 = 852.27, therefore **853 completed bookings per month**.

This is contribution before fixed costs and before any costs not included in the illustrative model (for example, taxes on Carpooled's own revenue, refunds, fraud losses, insurance, compliance, salaries, marketing, customer acquisition, chargebacks and exceptional support).

## 2.6 Sensitivity to commission rate

Holding the ₹500 GBV, full-fare payment processing cost of ₹11.80, other variable cost of ₹3 and monthly fixed cost of ₹30,000 constant:

| Commission assumption | Platform revenue | Contribution per booking | Break-even bookings/month |
|---:|---:|---:|---:|
| 5% | ₹25.00 | ₹10.20 | 2,942 |
| 10% | ₹50.00 | ₹35.20 | 853 |
| 12% | ₹60.00 | ₹45.20 | 664 |

This illustrates why the commission rate, payment collection structure and provider willingness to pay materially affect viability. A higher commission improves the model mathematically but may reduce provider acceptance or booking conversion; that trade-off must be tested rather than assumed away.

## 2.7 Payment-flow sensitivity

The base case assumes the gateway processes the full ₹500 fare. If Carpooled instead collects only its ₹50 commission separately from the provider, the gateway fee may apply to that smaller collected amount, depending on the actual payment flow, gateway contract and settlement arrangement.

Illustrative alternative:
- Gateway fee = ₹50 × 2% = ₹1.00.
- GST on gateway fee = ₹0.18.
- Other variable cost = ₹3.00.
- Contribution = ₹50 − ₹1.18 − ₹3 = **₹45.82**.
- Break-even at ₹30,000 fixed cost = ₹30,000 ÷ ₹45.82 = 654.73, therefore **655 bookings/month**.

This is not automatically achievable or necessarily the correct legal/accounting structure. It is a sensitivity case to show why the payment flow must be selected and verified.

## 2.8 What the model does not yet include

The following items require quotes, product decisions or primary research before a defensible full financial forecast can be produced:

- Hosting for the selected backend, database, OSRM routing and backups.
- Monitoring, security, logging and data retention.
- Payment gateway rates under an actual merchant agreement and refund/chargeback costs.
- Identity/provider verification costs and the scope of checks.
- Customer support time per booking and escalation costs.
- Marketing and customer acquisition cost.
- Staff/developer costs and ongoing maintenance.
- Legal, regulatory, insurance and compliance costs for each transport category.
- Taxes on Carpooled's own revenue and the correct accounting treatment of collected fares.
- Cancellation, refund, fraud and failed-payment rates.
- Actual completed-booking volume and provider acceptance of the proposed commission.

## 2.9 Research questions to validate

1. Would professional transport providers accept a 10% commission, or would they prefer a fixed fee or subscription?
2. Should the commission be charged only on completed bookings?
3. Would the passenger pay the provider directly, or would Carpooled process the full fare?
4. Would private carpool users accept any platform service fee, and what value would justify it?
5. Which routing approach will be used: self-hosted OSRM, a paid provider, or a hybrid?
6. What is the realistic monthly fixed-cost budget for the contest scenario?
7. What booking cancellation and refund assumptions are reasonable?

## 2.10 Recommended presentation wording

> Carpooled's proposed revenue model separates private cost-sharing from commercial transport. Private carpool journeys are modelled as transparent expense-sharing, while professional transport bookings may generate platform revenue through a commission on completed bookings. For illustrative unit economics, the model assumes a ₹500 booking value and a 10% commission, producing ₹50 platform revenue. After an illustrative payment-processing cost of ₹11.80 and ₹3 in other variable costs, contribution is ₹35.20 per completed booking. With hypothetical monthly fixed costs of ₹30,000, the illustrative break-even point is 853 completed bookings per month. These are planning assumptions, not actual Carpooled financial results; they require validation with providers, payment providers and operating-cost quotes.

## 2.11 Section 2 status

**Completed:** Unit of analysis, formulas, separation of private and commercial transport economics, public payment/hosting/routing cost references, illustrative base case, commission sensitivity and break-even calculation.

**Pending validation:** Provider willingness to pay, selected commission model, actual payment flow and gateway agreement, hosting/routing architecture costs, fixed-cost budget, cancellation/refund assumptions and actual booking volume.

**Status:** Preliminary financial model completed using transparent assumptions; commercial and cost validation pending.


---

# Section 2 addendum — Current private-carpooling scope and 10% fee scenario

**Research snapshot:** 20 December 2026  
**Status:** Illustrative financial scenario; not validated pricing or actual operating results.

## 2.12 — Current-scope revision

The current Carpooled concept is restricted to **private carpooling** for this research phase. Professional transport categories (commercial taxis, autos, vans/minibuses and buses) are deferred and must not be included in the current product scope, revenue forecast or break-even model.

This addendum supersedes the earlier Section 2 assumption that a 10% commission applies only to professional transport bookings. For the requested scenario below, a **hypothetical 10% platform commission/fee is modelled on a private carpool journey's stated amount**. This is a financial what-if, not a recommendation or a validated pricing policy. Whether a percentage fee is compatible with the intended private cost-sharing model, relevant platform terms and applicable Indian law requires separate review. Do not describe the entire shared fare as Carpooled revenue.

## 2.13 — Revised infrastructure assumptions

The scenario models one completed journey and assumes a high-edit case: the customer selects pickup and destination once, then performs **four additional location reload/edit cycles**. Each additional cycle is assumed to trigger two Autocomplete Requests and one Routes Essentials request. The initial selection triggers four Autocomplete Requests and one Routes Essentials request.

Average API events in this four-reload case:

| Event | Calculation | Events |
|---|---:|---:|
| Native Maps SDK display | Five map displays | 5 |
| Routes Essentials | 1 initial + 4 reloads | 5 |
| Autocomplete Requests | 4 initial + (4 × 2) | 12 |

**Important Maps SKU distinction:** This model assumes the native mobile Maps SDK, not Dynamic Maps. Google's India pricing table lists Maps SDK with unlimited usage and no per-event price; Dynamic Maps is a different SKU with a listed rate of $2.10 per 1,000 events after its free cap. The previous illustrative model incorrectly applied the Dynamic Maps rate to native Maps SDK displays. This addendum corrects that distinction. The model nevertheless removes Google's free usage allowances for billable Routes and Autocomplete events, applying the first published paid-tier rates from the first event.

Google India rates used:
- Maps SDK: $0 per map display (unlimited SKU).
- Routes: Compute Routes Essentials: $1.50 per 1,000 requests.
- Autocomplete Requests: $0.85 per 1,000 requests.

Four-reload Google API cost:
- Routes: 5 × $1.50 / 1,000 = $0.00750.
- Autocomplete: 12 × $0.85 / 1,000 = $0.01020.
- Native Maps SDK: 5 × $0 = $0.
- Total = $0.01770 per journey.
- At the illustrative exchange rate ₹90/USD: **₹1.593 per journey**.

The exact Google billing SKU depends on implementation. Autocomplete session billing, Places Details calls, geocoding, map tiles, Navigation SDK, route matrices or other features could change the bill. This scenario counts only the stated SKUs and request pattern.

## 2.14 — Oracle Cloud PAYG allocation

Assumed OCI deployment:
- VM.Standard.E4.Flex: 1 OCPU and 4 GB RAM.
- 50 GB block volume.
- Balanced block-volume performance: 10 VPUs/GB.
- 730 operating hours per month.
- PAYG rates, not Always Free capacity.
- Oracle India published price list used for the INR calculation.

| OCI component | Rate and calculation | Monthly estimate |
|---|---|---:|
| E4 OCPU | ₹2.3245/hour × 730 | ₹1,696.89 |
| E4 memory | ₹0.13947/GB-hour × 4 GB × 730 | ₹407.25 |
| Block storage | ₹2.37099/GB-month × 50 GB | ₹118.55 |
| Block performance | ₹0.158066/VPU-GB-month × 10 × 50 GB | ₹79.03 |
| **Total OCI PAYG** | | **₹2,301.72/month** |

At 10,000 completed journeys per month, allocated OCI cost is:
- ₹2,301.72 / 10,000 = **₹0.230172 per journey**.

This is a single-VM cost model, not an uptime or high-availability guarantee. It excludes separate managed database, backup, monitoring, load balancer, support, data-transfer and redundancy costs. The exact region, billing configuration and boot-volume setup must be checked in OCI's cost estimator before purchase.

## 2.15 — Payment-processing assumption

The scenario assumes:
- Razorpay standard domestic gateway benchmark: 2% of the full amount processed.
- GST on the gateway fee: 18%.
- Effective modelled gateway cost: 2% × 1.18 = **2.36% of the full fare**.
- Carpooled processes the full fare, not merely its 10% fee.

This is a deliberately conservative payment-flow assumption. Actual payment method, provider agreement, split-settlement structure and merchant pricing can change the fee. Standard UPI bank MDR and the gateway provider's own platform fee are not the same thing; use the merchant's written quote and settlement report for a real forecast.

## 2.16 — 10% fee scenario: ₹200 and ₹500 journeys

### Per-journey calculation

| Item | ₹200 journey | ₹500 journey |
|---|---:|---:|
| Passenger's total payment / illustrative GBV | ₹200.00 | ₹500.00 |
| Driver's 90% share | ₹180.00 | ₹450.00 |
| Carpooled gross 10% fee | ₹20.00 | ₹50.00 |
| Gateway at 2% of full fare | -₹4.00 | -₹10.00 |
| GST on gateway fee (18%) | -₹0.72 | -₹1.80 |
| Total gateway cost | -₹4.72 | -₹11.80 |
| Google Maps APIs (four-reload case) | -₹1.593 | -₹1.593 |
| OCI allocation at 10,000 journeys/month | -₹0.230 | -₹0.230 |
| **Remaining contribution per journey** | **₹13.457** | **₹36.377** |

Rounded presentation values:
- ₹200 fare: approximately **₹13.46 remaining per completed journey**.
- ₹500 fare: approximately **₹36.38 remaining per completed journey**.

These amounts are **not net profit**. They are modelled contribution after the listed gateway and infrastructure costs, before Carpooled's own output GST/tax treatment and all omitted operating costs.

### Monthly illustration at 10,000 completed journeys

Assume all 10,000 journeys have the same fare in each separate scenario:

| Item | All journeys at ₹200 | All journeys at ₹500 |
|---|---:|---:|
| Gross platform fees (10%) | ₹2,00,000 | ₹5,00,000 |
| Gateway fees including GST | -₹47,200 | -₹1,18,000 |
| Google Maps API cost | -₹15,930 | -₹15,930 |
| OCI PAYG fixed monthly cost | -₹2,301.72 | -₹2,301.72 |
| **Remaining modelled contribution** | **₹1,34,568.28** | **₹3,63,768.28** |

This monthly result assumes the 10% fee is actually collected on all completed journeys, no failed/cancelled bookings are charged, and the payment gateway charges the full fare. It is not a forecast of actual demand.

## 2.17 — Infrastructure-only break-even

To cover only the modelled OCI monthly fixed cost, contribution before OCI allocation is:
- ₹200 fare: ₹20 − ₹4.72 gateway − ₹1.593 Maps = ₹13.687.
- ₹500 fare: ₹50 − ₹11.80 gateway − ₹1.593 Maps = ₹36.607.

Break-even completed journeys to cover ₹2,301.72/month OCI:
- ₹200 average fare: ₹2,301.72 / ₹13.687 = 168.18, rounded up to **169 journeys/month**.
- ₹500 average fare: ₹2,301.72 / ₹36.607 = 62.88, rounded up to **63 journeys/month**.

This is **infrastructure-only break-even**, not company break-even. It excludes all other fixed and variable operating costs. It also assumes the fee is legally and commercially usable for private carpooling.

## 2.18 — Tax and omitted-cost sensitivity

The contribution figures above do not deduct GST on Carpooled's own platform service revenue. The accounting result depends on whether the quoted 10% fee is GST-inclusive or GST-exclusive and on Carpooled's registration and tax treatment.

If, purely as a sensitivity, the 10% fee is **GST-inclusive at 18%**, the platform's revenue before other costs would be ₹20/1.18 = ₹16.95 on a ₹200 fare and ₹50/1.18 = ₹42.37 on a ₹500 fare. After the same gateway, Maps and OCI allocation assumptions, the remaining amount would be approximately:
- **₹10.41 per ₹200 journey**.
- **₹28.75 per ₹500 journey**.

If GST is charged on top of the 10% fee, the platform fee revenue may remain ₹20/₹50 before costs, but the customer/provider pays an additional tax amount. These are illustrative tax sensitivities, not tax advice or a determination of the applicable GST treatment.

Still excluded from both scenarios:
- SMS/OTP, push-notification providers and email.
- Verification and trust/safety operations.
- Refunds, chargebacks, fraud and failed-payment costs.
- Customer support, moderation and dispute resolution.
- Marketing and customer acquisition.
- Salaries, development, maintenance and legal/compliance costs.
- Backups, managed database, observability, redundancy and disaster recovery.
- Taxes on Carpooled's revenue and any other statutory obligations.

## 2.19 — Profitability conclusion and interpretation

**Conclusion:** Under the stated assumptions, a 10% fee produces positive contribution after the modelled payment gateway and infrastructure costs in both fare examples:
- Approximately ₹13.46 per ₹200 journey.
- Approximately ₹36.38 per ₹500 journey.

At 10,000 completed journeys per month, the modelled contribution is approximately ₹1.35 lakh if every journey is ₹200, or ₹3.64 lakh if every journey is ₹500. If the 10% fee is GST-inclusive, the illustrative contribution falls to about ₹10.41 and ₹28.75 per journey respectively.

It is therefore **positive at the infrastructure-and-payment level**, but it cannot yet be called profitable as a business. A full profitability conclusion requires customer acquisition, support, verification, refunds, engineering, compliance, tax and other operating costs, as well as evidence that users/providers accept the fee. For private carpooling in particular, the percentage fee's compatibility with the intended cost-sharing model must be reviewed before treating it as a viable policy.

## 2.20 — Sources for this addendum

1. Google Maps Platform India pricing (Maps SDK, Routes Essentials, Autocomplete Requests): https://developers.google.com/maps/billing-and-pricing/pricing-india
2. Google Maps Platform India pricing FAQ: https://developers.google.com/maps/billing-and-pricing/india/
3. Oracle India OCI price list (E4 compute, memory, block storage and performance): https://www.oracle.com/in/cloud/price-list/
4. Oracle OCI IaaS/PaaS service highlights (E4 shape details): https://www.oracle.com/in/cloud/iaas-paas/
5. Razorpay standard Payment Gateway pricing: https://razorpay.com/pricing/
6. Razorpay pricing explanation and 2% + applicable GST benchmark: https://razorpay.com/blog/razorpay-payment-gateway-pricing-explained/

**Research integrity:** All booking volumes, four-reload behaviour, fee rates used as Carpooled assumptions, and journey mix are illustrative. Vendor prices are public reference rates, not a Carpooled contract or quote. No actual Carpooled revenue, profit, customer demand, provider acceptance or completed journeys are claimed.

---

# Section 3 addendum — Market evidence and proposed pilot validation

**Research snapshot:** 20 December 2026  
**Scope:** Private carpooling only. Professional transport categories are deferred from the current Carpooled scope.  
**Status:** Preliminary desk research completed; Carpooled-specific demand and product-market fit remain unvalidated. No pilot has yet been conducted.

## 3.1 — Purpose and central question

Section 3 addresses whether enough passengers and private vehicle owners have a recurring problem that Carpooled could solve, and whether they would actually use the proposed platform.

The central question is not simply whether people like the idea of carpooling. It is whether compatible passengers and drivers can be matched reliably, whether both sides are comfortable completing journeys, and whether users return.

## 3.2 — Preliminary external evidence

### Existing Indian carpooling activity

BlaBlaCar reported that India had become its largest market and announced a target/expectation of nearly 20 million passenger journeys in India during 2025. This is a company-reported figure and should not be described as an independently audited market-size estimate. It is evidence that an established private-carpooling category has substantial activity, not proof that those users would adopt Carpooled.

### Commuter interest

A CEEW urban-mobility study reported that 45% of surveyed private-car users had considered carpooling with colleagues, while 55% had not. The study also indicated that interest in app-based shared mobility was lower than general consideration of carpooling. These findings are useful directional evidence, but the study's sample, date, geography and exact question wording must be shown if the statistic is used in a presentation.

### Adoption factors

An Indian carpooling study published in 2016 identified cost savings as an important motivation and additional travel time, walking to pickup points and waiting as potential barriers. Because the study is older, it should be used as contextual evidence rather than a current measurement of customer preferences.

### Trust and safety

Research on carpooling adoption barriers in Delhi identified perceived safety as a significant concern. This supports including identity/trust measures, transparent trip information, user controls and clear reporting/support processes in the product hypotheses. It does not establish that any specific feature alone will make the service safe.

**Interpretation:** Existing research supports the existence of a carpooling category and plausible motivations/barriers. It does not establish Carpooled's own demand, conversion, retention, willingness to pay or matching success.

## 3.3 — What is known versus what remains hypothetical

| Topic | Current evidence | Status for Carpooled |
|---|---|---|
| Existing carpooling activity in India | Public company-reported activity and published mobility research | Category-level evidence exists |
| Commuter interest | Published survey findings indicate some interest | Directional; not Carpooled-specific |
| Cost savings as a motivation | Identified in prior research | Plausible hypothesis |
| Extra time and pickup inconvenience | Identified as possible adoption barriers | Must be tested with intended users |
| Trust and safety concerns | Identified in prior research | Must inform design and pilot measures |
| Passenger adoption of Carpooled | No Carpooled user data | Unvalidated |
| Driver willingness to list seats | No Carpooled driver data | Unvalidated |
| Match and completion rates | No operational pilot data | Unvalidated |
| Repeat usage | No retention data | Unvalidated |
| Acceptance of a 10% fee | No willingness-to-pay evidence or legal determination | Unvalidated; not an adopted pricing policy |

## 3.4 — Five hypotheses to test

The team currently considers the following hypotheses plausible. These are beliefs to test, not findings or proven facts:

1. **Passenger demand:** Some passengers will consider sharing a private car journey when the route, timing, cost contribution and trust conditions are acceptable.
2. **Driver supply:** Some private vehicle owners will consider listing available seats on journeys they already intend to make.
3. **Matching feasibility:** A sufficient number of users may share compatible routes and time windows for useful matches to occur.
4. **User acceptance:** Passengers and drivers may accept the proposed product experience and transparent cost-sharing arrangement.
5. **Repeat usage:** Users may return when the platform reliably helps them find and complete suitable journeys.

The pilot is intended to test these hypotheses using observed behaviour, not to confirm them in advance.

## 3.5 — Proposed initial pilot

A limited pilot is proposed as a future validation step. It has not been launched, and no pilot results are claimed.

**Pilot objective:** Test whether the private-carpooling workflow can attract both sides of the marketplace and support successful, repeatable shared journeys within a defined geography and user group.

**Proposed pilot scope:**
- Select one bounded geography or a small set of compatible corridors.
- Recruit adult participants who voluntarily agree to take part.
- Include both potential passengers and private vehicle owners.
- Test journey listing, discovery, matching, participant confirmation, trip status, cancellation and feedback workflows only to the extent those features are implemented.
- Use clear participant information, consent, safety procedures and an appropriate legal/compliance review before any real-world operation.
- Start with a limited cohort and defined operating period; do not infer nationwide demand from a small local pilot.

The pilot should not be presented as an actual plan already underway. It is a proposed validation strategy for the contest.

## 3.6 — Pilot success metrics

| Metric | Definition | Why it matters |
|---|---|---|
| Passenger activation | Eligible passengers who complete the required onboarding/search action | Measures initial demand |
| Driver activation | Eligible vehicle owners who publish a usable journey listing | Measures supply |
| Match rate | Search requests receiving at least one compatible candidate | Tests marketplace liquidity |
| Confirmation rate | Proposed matches accepted by the relevant participants | Tests match quality and trust |
| Completion rate | Confirmed journeys that are reported as completed | Tests operational reliability |
| Cancellation rate | Confirmed journeys cancelled before completion, segmented by reason | Identifies reliability problems |
| Time to match | Time between a valid search and a compatible match | Measures discovery efficiency |
| Repeat-use rate | Participants who complete another journey within a defined follow-up window | Tests retention |
| Cost-sharing acceptance | Whether participants accept the disclosed contribution and understand its calculation | Tests pricing comprehension |
| Safety/support incidents | Reports, response time and resolution status, recorded under a defined process | Tracks risk and support needs |
| User satisfaction | Post-journey feedback using consistent questions | Identifies product improvements |

Report both numerator and denominator for every percentage. For example, a completion rate should be reported as completed journeys divided by confirmed journeys, with the actual counts and measurement period.

## 3.7 — Proposed survey methodology

Before a pilot, a short survey can help identify current travel behaviour, pain points and willingness to consider carpooling. Survey responses are stated preferences, not proof of actual usage.

**Illustrative sample target:** 100–150 adult respondents, with a proposed mix of approximately 75 potential passengers and 50 private vehicle owners. This is a planning target only, not a statistically representative sample or collected response count.

**Suggested collection method:** A voluntary online questionnaire, approximately 5–8 minutes long. Record the survey period, recruitment channels, geography, eligibility criteria and response count. Avoid collecting unnecessary personal or precise location information.

### Suggested neutral questions

**Current travel behaviour**
1. How frequently do you travel to work, education or other regular destinations?
2. What is your usual mode of transport for these journeys?
3. How often do you travel alone in a private car?
4. Do you currently share journeys with colleagues, friends or other people?

**Passenger interest**
5. Would you consider sharing a private car journey with someone travelling along a similar route?
6. What factors would influence that decision?
7. How much additional travel time would you consider acceptable?
8. What concerns might prevent you from using a carpooling platform?

**Driver interest**
9. Do you own or regularly use a private car?
10. Would you consider sharing available seats on a journey you already intend to make?
11. What conditions would influence your willingness to offer seats?
12. Would you prefer to list individual journeys, recurring journeys, or either?

**Product and pricing**
13. Would a platform that helps find compatible private journeys be useful to you?
14. Which trust, trip-information and communication features would matter most?
15. Would you consider paying a separate platform fee? If yes, under what conditions?
16. What would make you use such a platform repeatedly?

Questions should not imply that Carpooled is already operating or that a particular fee is established. Avoid leading wording such as “Would you love an affordable, safe and convenient carpooling app?”

## 3.8 — Analysis plan and limitations

Survey results should be reported with:
- Number of responses and number of valid responses for each question.
- Respondent profile at a non-identifying level.
- Passenger and driver responses analysed separately.
- Actual counts alongside percentages.
- Recruitment method and survey dates.
- Missing responses and other limitations.
- Clear separation between stated interest, existing behaviour and observed pilot behaviour.

A convenience sample recruited through personal networks or social media is subject to selection bias. A 100–150 person survey can provide early directional feedback, but it should not be represented as a statistically representative estimate of the Indian market.

Do not invent survey results, interview quotes, pilot participants, matches, completed journeys or retention figures.

## 3.9 — Judge-facing explanation

> Preliminary research indicates that private carpooling is an established category in India and that published mobility studies identify potential commuter interest, cost savings as a motivation, and time, convenience and trust as important adoption factors. However, we do not claim that these findings prove demand for Carpooled. We propose an initial, limited pilot to test whether passengers and private vehicle owners will actually participate, whether compatible journeys can be matched and completed, whether users accept the cost-sharing arrangement, and whether they return to use the service. We will use measured pilot results to refine the matching experience, trust measures and business model before considering wider expansion.

**Recommended phrasing:** “We hypothesise that users will adopt Carpooled; the pilot will test that hypothesis.” Do not say the pilot will merely “confirm” an outcome already assumed to be true.

## 3.10 — Section 3 preliminary conclusion

**Category-level opportunity:** Supported by existing Indian carpooling activity and published research.

**Carpooled-specific product-market fit:** Not established.

**Next evidence required:** A documented survey, adult passenger/driver interviews where appropriate, and a carefully scoped pilot with measurable activation, matching, completion, cancellation and repeat-use metrics.

**Presentation status:** The opportunity and proposed validation methodology can be presented. Adoption, demand, retention, willingness to pay and operational performance must remain explicitly unproven until evidence is collected.

## 3.11 — Sources and research integrity

The preliminary evidence discussed in this section was drawn from:
1. BlaBlaCar's 2025 India market announcement/reporting, including its company-reported passenger activity and forecast.
2. Council on Energy, Environment and Water (CEEW) urban mobility research on private-car users' consideration of carpooling and app-based shared mobility.
3. An Indian carpooling adoption study published in 2016 examining motivations and barriers such as cost savings and additional travel time.
4. Research on carpooling adoption barriers in Delhi, including perceived safety concerns.

These sources provide context, not direct evidence about Carpooled. Before the final presentation, verify the exact report titles, publication dates, sample descriptions, question wording and source URLs for every statistic selected for a slide. Do not use a statistic if its original source and methodology cannot be checked.

**Research integrity:** No Carpooled survey or pilot data is represented in this addendum. All sample sizes, pilot procedures and metrics are proposed plans, not completed activities.



---

# Section 4 addendum — Business model validation

**Research snapshot:** 20 December 2026  
**Current product scope:** Private carpooling only. Professional transport categories are deferred.  
**Status:** Candidate monetisation models researched; no pricing model has been selected, legally cleared or validated with Carpooled users. No pilot or revenue is claimed.

## 4.1 — Purpose and scope

This section evaluates how Carpooled could earn platform revenue without confusing the driver's contribution toward an existing private journey with the platform's own service revenue.

The current concept is limited to private carpooling. Therefore:
- Do not include taxi, commercial auto, van/minibus or bus commissions in the current business model.
- Do not describe a private driver's cost contribution as Carpooled revenue.
- Treat any platform fee as a separate charge for a clearly described platform service.
- Do not assume that a percentage fee is automatically compatible with private cost-sharing rules. Its structure, disclosure, tax treatment and legal implications require review.

The commercial question is not merely which fee produces the highest theoretical revenue. It is which model users understand and accept, covers the platform's actual costs, and remains consistent with the private-carpooling proposition.

## 4.2 — Regulatory and contractual context

### Central-government position

A Lok Sabha answer dated 31 July 2025 stated that the Motor Vehicle Aggregator Guidelines, 2025 had been issued and that non-commercial ride-sharing was neither prohibited nor regulated by the central government under the position described in that answer. This is not a blanket legal approval for every private-carpooling platform or every fee structure. State-level rules, other applicable laws and the actual operating model still matter.

### Aggregator guidelines and state discretion

The Ministry of Road Transport and Highways' 2025 Aggregator Guidelines provide a revised framework for aggregators and indicate that state governments may adopt the guidelines and add provisions. The exact state position and applicability to a proposed private-carpooling service must be checked before operation.

### Cost-sharing versus platform revenue

BlaBlaCar's India terms, effective 15 June 2026, distinguish the driver's contribution toward actual journey costs from separate platform service fees. The terms state that the driver's contribution should be limited to actual journey costs and should not generate a benefit or profit for the driver. They separately describe service fees charged by the platform to passengers and/or drivers, with fee information disclosed in the booking flow.

This is a useful example of how a platform can contractually distinguish driver cost-sharing from its own service revenue. It is not a legal ruling that Carpooled may copy the same model without review.

### Competitor pricing signal

Quick Ride's public pricing/help pages describe platform fees, but the publicly visible pages have shown differing fee descriptions. Do not quote a definitive Quick Ride percentage in the presentation without checking the live terms and the precise category/transaction to which it applies.

**Practical conclusion:** Keep three financial flows separate in the model: (1) the driver's genuine journey-cost contribution, (2) any separately disclosed Carpooled service fee, and (3) Carpooled's own operating costs. Obtain state-specific legal and tax review before collecting fees or arranging payments.

## 4.3 — Candidate revenue models

### Model A — Percentage-based passenger platform fee

A percentage fee is calculated from a disclosed booking or journey amount. A 10% rate can be used as a financial sensitivity, but it is not an adopted price.

**Potential advantages**
- Revenue increases with the value of the booking.
- Easy to express as a percentage.
- May be straightforward to compare across different booking amounts.

**Risks and limitations**
- A percentage linked to the journey contribution may be perceived as increasing the cost of sharing.
- Users may not understand whether the percentage is part of the driver's contribution or a separate platform charge.
- Payment-processing cost depends on whether the gateway processes the full journey amount or only the platform fee.
- The fee's compatibility with the private cost-sharing model, platform terms and applicable law requires review.
- A positive contribution in a spreadsheet does not establish willingness to pay or business profitability.

**Validation required:** Test clear fee disclosures at different journey values, measure acceptance, obtain payment-provider settlement details and complete legal/tax review.

### Model B — Fixed passenger service fee

A fixed amount is charged for a completed booking, independent of the journey amount. Illustrative test points could include ₹5 and ₹10; these are research scenarios, not proposed final prices.

**Potential advantages**
- Easier for passengers to understand before confirming.
- Does not rise automatically with the driver's journey-cost contribution.
- Revenue per completed booking is more predictable when booking volume is known.

**Risks and limitations**
- The same fee can feel proportionally expensive on a short or low-cost journey.
- A low fee may not cover payment processing and support costs.
- Charging on a failed match or cancelled booking could create dissatisfaction; the charge event and refund rules must be explicit.
- Payment gateway minimums, taxes and payment-method mix may materially affect the net amount retained.

**Validation required:** Compare acceptance of a fixed fee against a no-fee baseline and test whether the fee is understood as payment for a platform service.

### Model C — Freemium passenger membership

Basic discovery could remain free, with an optional paid membership for non-essential convenience features, if those features are actually implemented and deliver measurable value.

Possible future premium features to evaluate include saved recurring searches, additional journey alerts or advanced matching preferences. These are product concepts, not claims about current functionality.

**Potential advantages**
- Reduces the barrier to trying the service.
- Can create recurring revenue if users receive ongoing value.
- Avoids charging every occasional user for every booking.

**Risks and limitations**
- Users may not subscribe before the marketplace has enough compatible journeys.
- A subscription can be poor value for occasional users.
- Essential safety, identity, complaint and booking-transparency features should not be paywalled.
- Subscription renewal, cancellation and refund terms must be clear.

**Market signal:** Mint reported in June 2026 that BlaBlaCar planned to introduce a premium membership in India from 2027, while exploring a freemium approach. This is evidence that subscription-led monetisation is being considered by an established platform, not proof that Indian Carpooled users will pay for membership.

**Validation required:** Test stated interest and, later, actual conversion/renewal behaviour only after the product provides the promised premium value.

### Model D — Driver subscription

A private vehicle owner could optionally pay for tools that help manage listings or recurring journey preferences, if such tools are implemented and provide clear value.

**Potential advantages**
- Potentially predictable recurring revenue.
- Less directly tied to the value of an individual journey.
- Could suit frequent users if the service demonstrably saves time.

**Risks and limitations**
- Charging drivers before passenger demand is established could reduce supply.
- A subscription may be unattractive to occasional drivers.
- It may create pressure to list journeys for financial return, which would conflict with the principle that private drivers should share costs on journeys they already intend to make.
- No willingness-to-pay evidence currently supports this model.

**Validation required:** Defer until repeat usage and driver-side value are demonstrated. Do not make driver payment a prerequisite for basic participation in an early validation pilot.

## 4.4 — Comparative assessment

| Model | Revenue predictability | User-price clarity | Main risk | Current assessment |
|---|---|---|---|---|
| Percentage passenger fee | Depends on booking value and completed volume | Moderate; percentage must be clearly separated from cost contribution | May be perceived as increasing the cost of sharing; legal and payment-flow questions | Keep as a sensitivity, not a selected policy |
| Fixed passenger fee | Depends mainly on completed booking volume | High if disclosed upfront | Can be disproportionately high on short journeys | Strong candidate for controlled testing |
| Passenger freemium | Potentially recurring, but conversion is unknown | High if free/paid boundaries are clear | Weak perceived value before marketplace liquidity | Consider only after core utility exists |
| Driver subscription | Potentially recurring | High if benefits are explicit | Could deter driver supply or distort participation incentives | Defer until driver value is proven |

No model can be selected solely from this comparison. The decision depends on measured user acceptance, completed-booking volume, payment costs, support burden, legal review and the features actually delivered.

## 4.5 — Payment collection and contribution economics

The payment flow can materially change the economics.

**Scenario 1: Gateway processes the full journey amount.**  
If the platform collects the entire amount and later settles the driver's share, gateway charges may apply to the full amount processed. The platform must also account for settlement timing, refunds, chargebacks, reconciliation and any applicable payment-provider requirements.

**Scenario 2: Gateway processes only a separately collected platform fee.**  
If the driver and passenger settle the journey contribution separately and the platform collects only its own service fee, the gateway charge may apply to a smaller amount. This can improve the modelled contribution, but it is only a valid assumption if the actual payment arrangement, contracts, user disclosures and legal requirements support it.

Do not assume split settlement, direct payment or a particular payment structure without confirmation from the payment provider and legal review.

For every candidate price, calculate:

- **Gross platform revenue** = service fee actually retained by Carpooled.
- **Payment cost** = gateway charges and applicable taxes on those charges.
- **Other variable cost** = per-booking maps/routing, verification, support, refunds and notifications.
- **Contribution per completed booking** = gross platform revenue − payment cost − other variable costs.
- **Monthly contribution** = contribution per booking × completed bookings.
- **Company break-even** = total monthly fixed costs divided by contribution per booking, provided contribution is positive.

The existing Section 2 scenarios are illustrative and do not include all operating costs. Their infrastructure and payment assumptions must be reconciled with the final payment architecture before being presented as a forecast.

## 4.6 — Recommended validation sequence

The recommended sequence is a research plan, not a decision to launch or charge users:

1. **Keep the initial proposed pilot simple.** Test the private-carpooling workflow and basic user experience without assuming that a fee has already been accepted.
2. **Measure actual operating costs.** Record API usage, payment-provider charges, support time, refunds, cancellations and other variable costs using real pilot data if a pilot is approved and conducted.
3. **Test price comprehension.** Show participants clearly separated examples of a fixed passenger service fee and a percentage-based service fee. Ask what they understand the fee to pay for and whether they would accept it.
4. **Compare willingness with behaviour.** Treat survey answers as stated preference. Do not describe them as actual willingness to pay until a real, properly disclosed transaction or equivalent behavioural test supports that conclusion.
5. **Review legal and tax treatment.** Confirm the applicable state position, the service-fee structure, payment collection, consumer disclosures, refunds and tax treatment before real fee collection.
6. **Select a model only after evidence.** Choose the simplest model that users understand, supports the cost-sharing proposition and has a credible path to covering operating costs.

Do not paywall essential trust or safety measures. Do not encourage drivers to make journeys solely to earn platform-related income.

## 4.7 — Key assumptions and unanswered questions

| Question | Current position | Evidence still required |
|---|---|---|
| Will passengers pay a separate platform fee? | Unknown | Neutral survey followed by behavioural validation |
| Is a fixed fee preferable to a percentage? | Unknown | Comparative price-comprehension and acceptance tests |
| Will users subscribe? | Unknown | Product value, conversion and renewal evidence |
| Will drivers accept any platform charge? | Unknown | Driver interviews and observed participation |
| Which party should pay the fee? | Not decided | User research, cost allocation and legal review |
| Should the platform process the full journey amount? | Not decided | Payment-provider confirmation and legal/operational design |
| What is the correct tax treatment? | Not determined | Qualified tax/accounting review |
| Is the fee structure compatible with private cost-sharing? | Not determined | State-specific legal review and contract review |
| Does the model cover full operating costs? | Not established | Actual cost data and complete break-even model |

## 4.8 — Judge-facing explanation

> Carpooled is focused on private carpooling. Our business model separates the driver's contribution towards the cost of a journey they already intend to make from any service revenue earned by the platform. We are evaluating different ways to fund the platform, including a fixed passenger service fee, a percentage-based fee and an optional membership model. Each has different effects on user acceptance, payment costs and revenue predictability. We have not selected a final price because it must be tested with users and reviewed for legal and tax suitability. In the proposed initial pilot, we intend to measure actual operating costs and test whether users understand and accept alternative fee structures. Our objective is to build a financially sustainable service without turning private cost-sharing into commercial passenger transport.

## 4.9 — Section 4 conclusion

**What the research supports:** Platform service revenue can be conceptually distinguished from a private driver's contribution toward actual journey costs. Public competitor terms provide an example of that distinction, and market reporting indicates that established platforms are exploring membership-based monetisation.

**What remains unproven:** Carpooled users' willingness to pay, the best fee payer, the best pricing structure, actual payment costs, the legal treatment of the proposed service and full business profitability.

**Recommended current position:** Keep a fixed passenger service fee as a leading candidate for testing, retain the 10% percentage fee only as a financial sensitivity, and defer subscriptions until the platform demonstrates recurring value. Do not present any of these as an adopted price or validated revenue stream.

## 4.10 — Sources

1. Government of India, Lok Sabha answer on carpooling and ride-sharing, 31 July 2025: https://sansad.in/getFile/loksabhaquestions/annex/185/AU2507_qH2eKc.pdf?source=pqals
2. Ministry of Road Transport and Highways, Motor Vehicle Aggregator Guidelines 2025: https://morth.nic.in/sites/default/files/notifications_document/Motor%20Vehicle%20Aggregator%20Guidelines%202025.pdf
3. BlaBlaCar India Terms and Conditions, effective 15 June 2026: https://legal.blablacar.com/en-in/terms-and-conditions/
4. Mint, reporting on BlaBlaCar's India expansion and planned premium membership, 30 June 2026: https://www.livemint.com/companies/blablacar-india-expansion-long-distance-carpooling/amp-11782783395086.html
5. Quick Ride official pricing page: https://quickride.in/pricing.php
6. Quick Ride official help page: https://www.quickride.in/help.php
7. Business Standard, reporting on the legal uncertainty around carpooling and state-level approaches, 3 July 2026: https://www.business-standard.com/industry/news/carpooling-india-legal-grey-area-motor-vehicle-aggregator-guidelines-126070300000_1.html

**Research integrity:** Government guidance and platform terms are not a substitute for legal advice. Competitor terms describe those companies' own arrangements and do not automatically establish what Carpooled may do. Prices, membership plans and policies can change. All Carpooled prices, conversion rates, booking volumes and revenue projections remain hypothetical until tested. No actual Carpooled pilot, customer payment, subscription, revenue or profit is claimed.

## Section 5 — Social and Environmental Impact

TBD

## Section 6 — Prototype Evidence

TBD
