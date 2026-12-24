# Google Maps When Claude Is an Expert

Better Data. Better Skills. Better Rankings.

Most businesses do not lose on Google Maps because they lack a trick. They lose because the profile is incomplete or inaccurate, the primary category is wrong, reviews stopped months ago, the phone number differs across the web, or competitors are simply closer. This pack gives Claude 16 skills plus a `data/` folder holding your business's real facts, so the work is diagnosis from evidence — relevance, distance, prominence — instead of generic checklists.

**Honesty first, including about the image that promotes this pack:** the graphic says "Top 3 Map Pack • Review Conversion • More Inbound Calls". That is a direction of work, **not a promise**. This pack explicitly refuses to guarantee Top 3 placement, any ranking position, any number of calls, direction requests, reviews or revenue. Google decides local results mainly on relevance, distance and prominence; there is no way to request or pay Google for a better local ranking, distance cannot be edited, and competitors act too. Anyone guaranteeing Top 3 is guessing with your money — or planning policy violations (fake addresses, keyword-stuffed names, bought reviews) that get profiles suspended.

The honesty rule runs through every skill: **Claude never invents the data.** No invented ratings, review counts, call numbers, rankings or competitor figures. Untested means "not checked". Sample data is labelled SAMPLE. No fake reviews, no incentivised reviews, no review gating — Google prohibits them, and in the US the FTC Consumer Reviews and Testimonials Rule (16 CFR Part 465, effective 21 October 2024) bans fake reviews, sentiment-conditioned incentives, undisclosed insider reviews and suppression.

Current-practice notes baked in: GBP chat and call history ended 31 July 2024; the Q&A API was discontinued 3 November 2025 and public Q&A is being replaced by AI answers drawn from profile fields and reviews; free GBP websites shut down in 2024; verification method is assigned by Google, not chosen; Performance "calls" are taps on the call button, not connected calls.

## The 16 skills

| # | Skill | What it does |
|---|---|---|
| 1 | `google-maps-master` | Google Maps Master — Orchestrator for Google Maps / Business Profile work. |
| 2 | `gbp-setup-verification` | GBP Setup and Verification — Claim, create and verify a Google Business Profile correctly, fix duplicates, and handle suspension appeals with matching evidence. |
| 3 | `gbp-category-optimization` | GBP Category Optimization — Choose the primary and additional Business Profile categories that most accurately describe the business — the strongest relevance lever the owner controls. |
| 4 | `gbp-profile-optimization` | GBP Profile Optimization — Complete and keep accurate every Business Profile field. |
| 5 | `map-pack-ranking-audit` | Map Pack Ranking Audit — Diagnose why a business does or does not appear in the Map Pack for specific searches and places, using relevance, distance and prominence evidence. |
| 6 | `local-keyword-research` | Local Keyword Research — Find the searches local customers actually use — service + place, 'near me', problem-based — and map each to profile fields and website pages. |
| 7 | `review-generation-system` | Review Generation System — Build a compliant system to ask every customer for a review the same way — no incentives, no gating, no fake reviews. |
| 8 | `review-response-management` | Review Response Management — Respond to positive and negative Google reviews promptly, personally and without policy violations; flag only reviews that truly break policy. |
| 9 | `review-conversion-optimization` | Review Conversion Optimization — Turn review strength into calls and bookings. |
| 10 | `citation-nap-management` | Citation and NAP Management — Keep name, address and phone consistent across the web — core directories, Apple Business Connect, Bing Places and industry listings — and clean up duplicates/wrong data. |
| 11 | `gbp-photos-media` | GBP Photos and Media — Plan and manage real Business Profile photos/video. |
| 12 | `gbp-posts-updates` | GBP Posts and Updates — Publish useful Google Business Profile posts — updates, offers, events — that are current, accurate and not spammy. |
| 13 | `gbp-services-products` | GBP Services and Products — List services (and products where eligible) accurately with real descriptions and only real prices, mapped to keyword clusters and website pages. |
| 14 | `call-tracking-analysis` | Call Tracking and Analysis — Measure calls from Google Maps properly — Performance 'calls' are taps, not connected calls — without breaking NAP consistency. |
| 15 | `competitor-map-analysis` | Competitor Map Analysis — Compare the business with the Map Pack competitors who actually appear — categories, reviews, completeness, prominence — using dated observations only. |
| 16 | `maps-reporting` | Maps Reporting — Monthly Google Maps reporting the owner can trust. |

## Architecture

```
google-maps-expert/
  .claude/skills/            16 skills, one SKILL.md each (see table)
  data/
    business.json            your real facts (fill this first)
    business-example.json    labelled SAMPLE showing the shape
    gbp-templates/           profile audit, category plan, photo/post plan
    review-templates/        compliant ask scripts, review log
    citation-templates/      citation register, NAP consistency check
    reporting-templates/     monthly report, call log
    keyword-templates/       local keyword map, Map Pack audit sheet
  examples/
    google-maps-expert-example.md   labelled SAMPLE walkthrough
  WORKFLOW.md                30-day plan
  GLOSSARY.md                plain-English terms
  README.md
  LICENSE                    MIT
```

## How to use

### 1. Clone or copy the pack into a project
Copy the whole folder into your project so `.claude/skills/` sits at the project root. With Claude Code the skills load directly; keep `data/` beside them — the skills read it. One copy per business location, so data never leaks between clients.

### 2. Or use it as a Claude.ai Project
Create a Project, upload the SKILL.md files you need plus your filled `data/` sheets as project knowledge, and paste the relevant skill's instructions at the start of a chat when you want that workflow followed exactly. File access does not travel automatically: you attach exports/screenshots yourself and save updated sheets back to your copy.

### 3. Fill the data first — with real facts
Fill `data/business.json` (see labelled `data/business-example.json` for shape): real-world name, business type, address/service areas, phone, website, categories, hours, review figures with dates, Performance baseline with date range. Empty fields mean ask, never invent.

### 4. Start with google-maps-master
It checks eligibility and suspension risk, audits data completeness, identifies whether relevance, distance or prominence is the bottleneck, and routes you to the specialist skills in evidence order. Then follow `WORKFLOW.md`.

## Rules

1. **Real data only.** Every figure comes from supplied data, a dated observation/export, or a named primary source.
2. **"Not checked" is a valid answer.** Never fill gaps with plausible values.
3. **No guarantees.** No Top 3, ranking, call, review or revenue promises — ever, including in client-facing copy drafted with this pack.
4. **Real name only.** No keywords, city, services or taglines added to the business name; Google warns this can cause suspension.
5. **One profile per location.** No duplicates, fake/virtual addresses, P.O. boxes or remote mailboxes as business addresses.
6. **Reviews honestly.** Ask every customer the same way; offer nothing; screen nobody; no staff/family/fake reviews; no suppression.
7. **Accuracy over theatre.** False attributes, stale prices/hours and stock-as-premises photos are worse than empty fields.
8. **Measure honestly.** Calls = call-button taps unless a call log proves connected calls; matched-period comparisons; confounders disclosed.
9. **Owner approves identity changes.** Name/address/category edits and offers/prices need owner approval before publishing.

## FAQ

### Will this get me into the Top 3 Map Pack?
No pack can promise that, and this one explicitly does not. It fixes the controllable causes of absence — eligibility, duplicates, category, completeness, review system, citations, measurement — and tells you honestly when distance or competitor prominence is the binding constraint. That is the legitimate path toward the Map Pack; the position itself is Google's decision, per searcher, per location.

### Do I need Claude Code?
No. Skills are plain Markdown: use them in a Claude.ai Project or paste one into any Claude chat with your data. You cannot skip the data either way.

### Can I use this for clients?
Yes, MIT-licensed, including commercially. Keep one `data/` copy per client location, get owner approval for identity changes and offers, and report under the same honesty rules — especially no Top 3 guarantees in proposals.

### Can I offer a discount for reviews, or only ask happy customers?
No. Google prohibits incentivised reviews and selectively soliciting positive reviews (gating). The FTC rule bans sentiment-conditioned incentives and fake/suppressed reviews in the US, with civil penalties for knowing violations. Ask every customer the same way, offer nothing — the review-generation skill gives exact compliant wording.

### My competitor stuffs keywords in their name and ranks. Should I?
No. Google states unnecessary information in the business name can result in suspension. Report genuine violations with evidence through Google's flows if you choose, and out-execute legitimately. Copying the violation risks your profile, reviews and visibility in one enforcement action.

### How long until results?
Accuracy fixes (hours, phone, category) can help as soon as Google reprocesses the profile; review velocity and prominence build over weeks to months; distance never changes. Anyone giving you a date for Top 3 is guessing. Measure calls/directions monthly against matched periods.

## Licence

MIT — see `LICENSE`. © 2026 Mohammad Kawsar.
