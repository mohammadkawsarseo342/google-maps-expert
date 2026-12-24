---
name: call-tracking-analysis
description: Measure calls from Google Maps properly — Performance 'calls' are taps, not connected calls — without breaking NAP consistency.
---

# Call Tracking and Analysis

## When to use

Owner asks 'how many calls did Maps bring?', ads/SEO spend needs call evidence, or missed calls are suspected.

## Inputs

Gather these first. If an input is missing, ask the owner or mark it **not checked** — never guess it.

- GBP Performance calls/directions/website clicks by month, with date range, or 'not checked'
- Phone setup: number(s) shown on GBP/website, who answers, hours, voicemail/overflow behaviour
- Call log/CRM records if any (date, answered/missed, outcome), or 'not checked'
- Whether a call-tracking provider/number is in use and where it is displayed

## Steps

1. Explain the metric first: GBP Performance 'Calls' counts taps on the call button, not connected conversations; customers who copy the number and dial manually are not counted, and GBP chat/call history ended 31 July 2024, so there is no Google call log to audit. Report taps as taps.
2. Keep NAP safe: the primary GBP phone stays the real local number consistent with website/citations. If tracking numbers are used, confine them to channels where they do not corrupt citations (e.g. website dynamic insertion, ads), and use GBP's additional-phone field only as Google allows — never replace the primary number with a tracking number that later gets recycled.
3. Build the call log the business controls: date/time, source if known (Maps/website/ads/referral — asked or tracked), answered or missed, outcome (booked, quoted, wrong number, spam). Even a simple spreadsheet beats guessing; template in `data/reporting-templates/`.
4. Analyse answer performance: missed-call rate by hour/day vs stated opening hours, voicemail callback time, and calls arriving when profile hours say open but nobody answers. Fixing answer coverage often converts more than any ranking gain.
5. Compare like with like: calls/directions/website clicks month vs same month last year (seasonality) and vs the pre-change baseline from `google-maps-master`, noting profile changes, holidays, weather/events and ad spend in the same window. Correlation is reported as correlation.
6. Quality over count: booked jobs/revenue per source where the CRM honestly supports it; where outcome data is missing, say 'not tracked' rather than assigning values to taps.
7. Spam/robocall filtering: note spam share separately so a 'calls up' headline is not robocalls. Google automated calls may also contact the business to confirm pricing/availability — staff should answer accurately and log them, not treat them as customers.

## Output

A call measurement sheet: Performance taps vs logged answered/missed/outcome by month, answer-rate findings, source split where honestly known, and fixes (hours, overflow, callback process).


## Quality bar

- Taps never reported as connected calls or customers.
- Primary GBP number remains the consistent real number.
- Comparisons use matched periods with confounders noted.

## Rules

- No invented call values, conversion rates or revenue attribution.
- Do not record calls or use tracking in ways that break local consent/privacy law; owner confirms lawful setup.
- Real data only: every name, address, phone, rating, review count, call count and ranking observation comes from `data/business.json`, a dated export/screenshot the owner supplied, or a named primary source. Nothing is estimated into existence.
- Untested means **not checked**. An empty field means ask the owner, never invent a plausible value.
- No guarantee of Top 3 Map Pack placement, any ranking position, calls, direction requests, reviews or revenue. Google decides local results mainly on relevance, distance and prominence; distance and competitors are outside this pack's control. There is no way to request or pay Google for a better local ranking.
- No fake reviews, no incentivised reviews, no review gating (asking only happy customers, or screening by star rating first), no staff/family reviews presented as customer reviews, and no suppression of negative reviews.
- Sample data stays labelled SAMPLE and is never reported as the business's real data.
