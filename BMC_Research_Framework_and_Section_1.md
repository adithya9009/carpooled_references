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
