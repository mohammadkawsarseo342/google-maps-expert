---
name: review-generation-system
description: Build a compliant system to ask every customer for a review the same way — no incentives, no gating, no fake reviews.
---

# Review Generation System

## When to use

Review count/rating lagging competitors, reviews arriving in bursts then stopping, or staff asking inconsistently (or worse, selectively).

## Inputs

Gather these first. If an input is missing, ask the owner or mark it **not checked** — never guess it.

- How customers complete a purchase/job (till, invoice, job sheet, booking system) — where an ask can be attached
- Current review count, average rating and reviews per month for the last 6 months, dated, or 'not checked'
- The profile's review link (Google's short review link/QR from the profile) — tested
- Staff who interact with customers and what they currently say, owner-confirmed
- Any existing incentive/gating practice to stop immediately, disclosed honestly

## Steps

1. State the rules before the system: Google prohibits paid/incentivised reviews and selectively soliciting positive reviews; the US FTC Consumer Reviews and Testimonials Rule (16 CFR Part 465, effective 21 October 2024) bans fake reviews, sentiment-conditioned incentives, undisclosed insider reviews and suppression. Other countries have their own consumer law — the system must satisfy the strictest applicable rule: ask everyone, offer nothing, screen nobody.
2. Kill gating first: no 'rate us 1–5, happy go to Google, unhappy go to a form', no asking only customers who seemed delighted, no star-rating pre-screen. The same ask, same link, same moment for every customer.
3. Pick the ask moment at peak genuine completion: job finished and checked, meal served well, treatment complete — attached to an existing step (invoice, receipt, follow-up text/email, QR card handed over) so it happens without relying on memory.
4. Write the exact words: short, honest, no suggested rating or wording. Example shape: 'Thanks for choosing us. If you have a minute, an honest Google review helps neighbours find us: [link].' Never 'leave us 5 stars', never provide review text to copy.
5. Make it effortless: tested short review link, QR code on invoice/counter card/vehicle, and one polite reminder maximum in an existing follow-up message. Test the link/QR as a customer would; a broken link silently kills the system.
6. Train staff on the prohibitions explicitly: no discounts/gifts/prize entries for reviews, no reviewing the business themselves or asking family to, no arguing with reviewers, no asking a customer to change/remove a review. Insider reviews without disclosure violate the FTC rule; on Google they are conflict-of-interest content.
7. Set a realistic cadence target from real job volume (e.g. asks attached to 100% of completed jobs; reviews received will be a fraction). Track asks sent vs reviews received monthly; a sudden spike pattern looks bought and can trigger Google review removals/restrictions.
8. Handle the unhappy-customer path without gating: everyone gets the same public link; separately, make it easy to contact the business directly to fix problems (phone/email on invoice) — offered to all, not as a diversion only for the unhappy.
9. Audit monthly: review velocity, rating trend, any reviews Google removed, and staff compliance. If a third-party 'reputation' vendor proposes incentives, gating or bought reviews, reject it in writing — the profile and the business carry the legal risk.

## Output

A review system SOP: ask moment, exact ask wording (in-person, text, email, invoice), tested link/QR placement, staff do/don't list, monthly tracking sheet, and explicit stop-list of prohibited practices.


## Quality bar

- Every customer gets the same ask; nothing of value is offered; nobody is screened.
- Link/QR tested end-to-end as a customer.
- Targets derive from real job volume, not a promised rating or count.

## Rules

- No fake, bought, AI-written-as-customer, staff or family reviews — under the FTC rule an AI-generated review posted as a customer's is a fake review.
- Google may remove fake reviews, pause new reviews, unpublish existing ones and display a warning on profiles caught with fake reviews; the short-term rating gain is not worth the profile.
- Real data only: every name, address, phone, rating, review count, call count and ranking observation comes from `data/business.json`, a dated export/screenshot the owner supplied, or a named primary source. Nothing is estimated into existence.
- Untested means **not checked**. An empty field means ask the owner, never invent a plausible value.
- No guarantee of Top 3 Map Pack placement, any ranking position, calls, direction requests, reviews or revenue. Google decides local results mainly on relevance, distance and prominence; distance and competitors are outside this pack's control. There is no way to request or pay Google for a better local ranking.
- No fake reviews, no incentivised reviews, no review gating (asking only happy customers, or screening by star rating first), no staff/family reviews presented as customer reviews, and no suppression of negative reviews.
- Sample data stays labelled SAMPLE and is never reported as the business's real data.
