---
name: gbp-profile-optimization
description: Complete and keep accurate every Business Profile field: name, address/service area, hours, phone, website, description, attributes and opening date.
---

# GBP Profile Optimization

## When to use

Profile incomplete, hours wrong, holiday hours coming, attributes missing, or a quarterly accuracy audit.

## Inputs

Gather these first. If an input is missing, ask the owner or mark it **not checked** — never guess it.

- Real-world name, address/service areas, primary phone, website URL — confirmed by owner
- Regular hours plus holiday/special hours for the next 90 days, confirmed by owner
- Attributes that are factually true (e.g. wheelchair accessible entrance, parking, Wi-Fi, women-led, payment methods) — owner-confirmed, not assumed
- Business description facts: what it does, who it serves, since when, service area — no prices/promotions supplied as facts unless owner confirms they are current
- Current profile field values or screenshots, dated, or 'not checked'

## Steps

1. Name: real-world name only, exactly as signage/website. Remove any added keywords, city, service, tagline, hours or phone from the name field — Google warns this can cause suspension, however well it seems to rank for competitors.
2. Address/service area: storefront shows precise address; SAB hides address and lists service areas within roughly a two-hour drive (up to 20). Keep areas distinct per location for multi-location brands so they do not overlap confusingly.
3. Hours: set regular hours to when staff are actually present and customers are served; add special/holiday hours ahead of public holidays. Wrong hours produce 'closed when Google said open' reviews and wasted trips. Note Google may call/text some businesses to confirm details — keep details confirmable.
4. Phone and website: primary phone answered by the business, website landing page that matches the profile (ideally the location page). No redirecting URLs, premium-rate numbers, or numbers not under the business's direct control.
5. Description: up to 750 characters of factual, customer-helpful text — what the business does, who for, where, and what makes it distinct, in plain language. No links of any type, no prices or promotions, no keyword lists, no ALL CAPS hype. Google rejects descriptions that break these rules.
6. Attributes: tick only attributes that are factually true and verifiable on visit (accessibility, amenities, service options, payment, identity attributes the owner wants shown). False attributes are a trust and policy problem, not a ranking trick.
7. Opening date, appointment/booking links, menu/services links where eligible: add only real, working destinations; test each link. Remove dead links rather than leaving them.
8. Suggest-an-edit watch: the public can suggest edits to hours, phone and more. Check the profile monthly (and after holidays) for unauthorised changes; keep a dated record of correct values in `data/business.json` so drift is spotted fast.
9. Removed features check: do not add chat expectations (ended 31 July 2024) or seed Q&A (API discontinued 3 Nov 2025; public Q&A being replaced by AI answers drawn from profile fields and reviews — another reason fields must be complete and accurate). Where eligible, text/WhatsApp contact options may be offered to verified profiles in select regions; only add a number that is actually monitored.

## Output

A completed profile checklist with before/after values and dates, description text ready for owner approval, attributes confirmed true, special hours set, and a monthly drift-check reminder. Unconfirmed fields listed as questions.


## Quality bar

- Every field is accurate today, not aspirational.
- Description has no links, prices, promotions or keyword stuffing.
- Hours including holidays match when staff are present.

## Rules

- Accuracy beats completeness theatre: an empty optional field is better than a false attribute or invented opening date.
- Batch significant edits (name/address/category) with owner approval; rapid drastic edits are a suspension trigger.
- Real data only: every name, address, phone, rating, review count, call count and ranking observation comes from `data/business.json`, a dated export/screenshot the owner supplied, or a named primary source. Nothing is estimated into existence.
- Untested means **not checked**. An empty field means ask the owner, never invent a plausible value.
- No guarantee of Top 3 Map Pack placement, any ranking position, calls, direction requests, reviews or revenue. Google decides local results mainly on relevance, distance and prominence; distance and competitors are outside this pack's control. There is no way to request or pay Google for a better local ranking.
- No fake reviews, no incentivised reviews, no review gating (asking only happy customers, or screening by star rating first), no staff/family reviews presented as customer reviews, and no suppression of negative reviews.
- Sample data stays labelled SAMPLE and is never reported as the business's real data.
