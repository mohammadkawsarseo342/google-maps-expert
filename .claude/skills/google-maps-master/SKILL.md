---
name: google-maps-master
description: Orchestrator for Google Maps / Business Profile work: audits data completeness, checks eligibility and suspension risk first, then routes to the specialist skills in evidence order.
---

# Google Maps Master

## When to use

Start every Maps engagement here, before any profile edit, review push or report. Also use it when the owner asks 'why are we not in the Top 3?' so the answer is diagnosed, not guessed.

## Inputs

Gather these first. If an input is missing, ask the owner or mark it **not checked** — never guess it.

- `data/business.json` filled with real facts (see `data/business-example.json` for shape, labelled SAMPLE)
- Business type: storefront customers visit, service-area business (SAB) that travels to customers, or hybrid — confirmed by the owner
- Current profile status: claimed/verified, suspended, duplicate suspected, or not checked — with date
- Latest GBP Performance export/screenshots (calls, direction requests, website clicks, searches) with date range, or 'not checked'
- Review count and average rating as shown on the profile today, with date, or 'not checked'
- The owner's goal in their words (calls, directions, bookings, visibility in named areas)

## Steps

1. Check eligibility before optimisation: a real business making in-person contact during stated hours, either at a staffed location customers can visit or travelling to customers in a service area. Flag virtual offices, P.O. boxes, remote mailboxes and fake addresses as suspension risks, not tactics.
2. Audit `data/business.json` field by field. List every empty or unverified field as a question for the owner; do not proceed on guessed name, address, phone, hours or categories.
3. Check the three Google-named local factors in order: relevance (does the profile match the search — primary category, complete accurate info), distance (how far from the searcher or named place — largely unchangeable), prominence (how well known — reviews, links, mentions). State which factor is the actual bottleneck with evidence.
4. Scan for suspension triggers before recommending edits: keyword-stuffed name, duplicate profiles, address/service-area mismatch, drastic recent name/category/address changes, ineligible address. If any exist, route to `gbp-setup-verification` first.
5. Confirm removed features are not in the plan: GBP chat and call history ended 31 July 2024; the Q&A API was discontinued 3 November 2025 and public Q&A is being replaced by AI answers; free Google Business Profile websites shut down in 2024. Do not promise chat leads, Q&A seeding or a Google-hosted site.
6. Route in evidence order: setup/verification and duplicates → categories → profile completeness → reviews system → citations → photos/posts/services → call measurement → competitor comparison → reporting. Name the next skill and exactly what input it needs.
7. Set the measurement baseline before changes: dated calls (taps on the call button, not connected calls), direction requests, website clicks, searches and views from the Performance report. No baseline, no before/after claim later.
8. Write the plan as dated actions with an owner for each (owner, staff, or this pack drafting for approval). Profile edits that change name, address or category need owner approval first because they can trigger re-verification or suspension.

## Output

A one-page routing plan: eligibility verdict, data gaps as questions, bottleneck factor (relevance/distance/prominence) with evidence, suspension risks found, baseline metrics with dates (or 'not checked'), and the ordered skill sequence with required inputs.


## Quality bar

- Every claim traces to supplied data or a dated check; gaps are listed, not filled.
- Distance limits are stated honestly where they cap what optimisation can do.
- No Top 3, ranking or call-volume promise appears anywhere in the plan.

## Rules

- Never recommend a second profile for the same location, a fake/virtual address, or keywords added to the business name — each is a documented suspension trigger.
- If the profile is suspended, stop optimisation and route to the appeals path in `gbp-setup-verification`; do not create a replacement profile.
- Real data only: every name, address, phone, rating, review count, call count and ranking observation comes from `data/business.json`, a dated export/screenshot the owner supplied, or a named primary source. Nothing is estimated into existence.
- Untested means **not checked**. An empty field means ask the owner, never invent a plausible value.
- No guarantee of Top 3 Map Pack placement, any ranking position, calls, direction requests, reviews or revenue. Google decides local results mainly on relevance, distance and prominence; distance and competitors are outside this pack's control. There is no way to request or pay Google for a better local ranking.
- No fake reviews, no incentivised reviews, no review gating (asking only happy customers, or screening by star rating first), no staff/family reviews presented as customer reviews, and no suppression of negative reviews.
- Sample data stays labelled SAMPLE and is never reported as the business's real data.
