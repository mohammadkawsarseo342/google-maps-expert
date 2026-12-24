---
name: citation-nap-management
description: Keep name, address and phone consistent across the web — core directories, Apple Business Connect, Bing Places and industry listings — and clean up duplicates/wrong data.
---

# Citation and NAP Management

## When to use

Moved premises, changed phone/name, inconsistent listings found, new business needing core citations, or duplicates confusing Google/customers.

## Inputs

Gather these first. If an input is missing, ask the owner or mark it **not checked** — never guess it.

- Canonical NAP exactly as on GBP/signage/documents, owner-confirmed
- Old names/addresses/phones still circulating, with where seen
- Existing listings the owner controls (logins held by owner, never shared in chat) or 'not checked'
- Industry/vertical directories that matter for this trade and area, owner-confirmed
- Website contact page NAP and LocalBusiness schema values, or 'not checked'

## Steps

1. Lock the canonical NAP from `data/business.json` first: one name format, one address format, one primary phone. Every citation decision compares against this; if GBP itself is wrong, fix GBP before citations.
2. Audit before building: search name + old phone, name + old address, and phone alone; record each listing found (platform, URL, NAP shown, claimed or not, date checked). Duplicates and wrong-data listings are the priority, not new submissions.
3. Claim and correct the core set first: Google Business Profile, Apple Business Connect (Apple Maps), Bing Places, plus the major data aggregators/directories relevant to the country, and the top industry directories customers actually use. Quality and accuracy over hundreds of low-value submissions.
4. Fix in order of customer impact: wrong phone/address anywhere a customer might act on it, duplicates splitting reviews, then missing core listings. Use each platform's claim/edit/duplicate-report flow; keep a dated log of submissions and outcomes.
5. Keep categories, hours, website and description consistent with GBP on each listing, adapted only where a platform's fields differ. A citation with different hours recreates the 'closed when open' problem off-Google.
6. Website corroboration: contact page and footer NAP match canonical exactly; LocalBusiness schema (name, address, phone, geo, openingHours, sameAs to profiles) matches visible page content — schema must reflect real, visible facts, never invented ratings or addresses.
7. Moves/rebrands: update GBP first, then core citations, then the long tail; keep the old phone forwarding if possible during transition and monitor for new duplicates created by aggregators re-importing old data.
8. Do not buy bulk citation blasts with spun descriptions or fake addresses, and do not create listings for locations that do not exist. Citations corroborate a real business; they do not manufacture prominence for a fake one.
9. Re-audit quarterly: core listings still accurate, no new duplicates, hours updated for holidays everywhere customers look. Record check dates; 'not checked' where access is lacking.

## Output

A citation register: platform, URL, NAP shown, claimed status, action taken, date; canonical NAP sheet; duplicate/wrong-data fix log; quarterly re-check list.


## Quality bar

- Canonical NAP matches GBP, signage and website exactly.
- Wrong-phone/address listings and duplicates fixed before new listings added.
- No fake locations, spun bulk submissions or invented schema facts.

## Rules

- Never share listing-account passwords in chat or store them in the pack; the owner holds logins and grants access through platform roles where available.
- Consistency supports trust and matching; do not promise a ranking lift from citation count.
- Real data only: every name, address, phone, rating, review count, call count and ranking observation comes from `data/business.json`, a dated export/screenshot the owner supplied, or a named primary source. Nothing is estimated into existence.
- Untested means **not checked**. An empty field means ask the owner, never invent a plausible value.
- No guarantee of Top 3 Map Pack placement, any ranking position, calls, direction requests, reviews or revenue. Google decides local results mainly on relevance, distance and prominence; distance and competitors are outside this pack's control. There is no way to request or pay Google for a better local ranking.
- No fake reviews, no incentivised reviews, no review gating (asking only happy customers, or screening by star rating first), no staff/family reviews presented as customer reviews, and no suppression of negative reviews.
- Sample data stays labelled SAMPLE and is never reported as the business's real data.
