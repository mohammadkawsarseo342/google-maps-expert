---
name: map-pack-ranking-audit
description: Diagnose why a business does or does not appear in the Map Pack for specific searches and places, using relevance, distance and prominence evidence.
---

# Map Pack Ranking Audit

## When to use

Owner asks 'why aren't we Top 3?', visibility dropped, or before spending on ads/content to fix a Maps problem.

## Inputs

Gather these first. If an input is missing, ask the owner or mark it **not checked** — never guess it.

- Target searches in customers' words (e.g. 'emergency plumber', 'dentist near me') and the places/areas that matter, owner-confirmed
- Dated observations: for each search + searcher location, who appears in the Map Pack and where this business appears (or not in top 20), with screenshots/notes
- Own profile facts: primary category, review count/rating, profile completeness, website location page — dated
- Same facts for the observed Top 3 competitors, or 'not checked' per competitor
- Any recent changes: suspension, category/name/address edits, hours change, review spike/removal, website change — with dates

## Steps

1. Fix the observation method first: rankings vary by searcher location, device and personalisation, so record search term, searcher location (or 'near [place]' wording), date/time and device for every check. One check from the owner's office proves almost nothing.
2. Use a grid or multi-point check where possible (several points across the service area) so distance effects are visible: a business can be #1 near its door and invisible five miles away. Report the pattern, not a single rank.
3. Score relevance: primary category fit vs competitors, services listed, description/website match for the search term. A category mismatch is fixable; note it as the first lever.
4. Score distance honestly: how far is this business from the searcher/place compared with those shown? If competitors are simply closer, say so — no profile edit moves the building, and fake addresses/virtual offices risk suspension.
5. Score prominence: review count, average rating, review recency, links/mentions across the web, and how well known the brand is vs competitors. Google names links and review count under prominence; more reviews and positive ratings can help, per Google.
6. Check for self-inflicted invisibility: suspended/duplicate profile, wrong primary category, hidden address for a storefront (or shown home address for an SAB), wrong hours ('closed now' can suppress), missing website, recent drastic edits under review.
7. Check the website side: does a location/service page exist that matches the search and the profile (same name, address, phone, services)? Local relevance is corroborated by the site; a profile pointing to a generic homepage is weaker evidence.
8. Separate facts from expert opinion: Google publishes relevance/distance/prominence and little else — no weights. Label practitioner beliefs (e.g. photo volume, post frequency effects) as opinion, never as Google-confirmed factors.
9. Produce a prioritised fix list ordered by controllability and evidence: eligibility/duplicates → category → completeness/hours → review system → citations/website corroboration → photos/posts/services. Attach the expected mechanism ('improves relevance match for X searches'), never a promised position.

## Output

An audit sheet per search/area: dated observations, relevance/distance/prominence findings vs Top 3, self-inflicted issues, and a prioritised fix list with mechanisms. Unknowns marked 'not checked'.


## Quality bar

- Observations are dated, located and repeatable — not one screenshot.
- Distance limits are named where they, not optimisation, explain absence.
- Every recommendation states its mechanism; none promises Top 3.

## Rules

- Never report a single 'your ranking is #X' without search term, searcher location and date.
- Do not recommend keyword-stuffed names, fake locations or duplicate profiles because competitors appear to benefit — report them as policy violations instead.
- Real data only: every name, address, phone, rating, review count, call count and ranking observation comes from `data/business.json`, a dated export/screenshot the owner supplied, or a named primary source. Nothing is estimated into existence.
- Untested means **not checked**. An empty field means ask the owner, never invent a plausible value.
- No guarantee of Top 3 Map Pack placement, any ranking position, calls, direction requests, reviews or revenue. Google decides local results mainly on relevance, distance and prominence; distance and competitors are outside this pack's control. There is no way to request or pay Google for a better local ranking.
- No fake reviews, no incentivised reviews, no review gating (asking only happy customers, or screening by star rating first), no staff/family reviews presented as customer reviews, and no suppression of negative reviews.
- Sample data stays labelled SAMPLE and is never reported as the business's real data.
