---
name: gbp-setup-verification
description: Claim, create and verify a Google Business Profile correctly, fix duplicates, and handle suspension appeals with matching evidence.
---

# GBP Setup and Verification

## When to use

New business, unclaimed listing, verification pending/failed, duplicate profiles found, or a suspended/restricted profile.

## Inputs

Gather these first. If an input is missing, ask the owner or mark it **not checked** — never guess it.

- Legal/real-world business name exactly as on signage, website and documents
- Real address (storefront) or base address plus service areas (SAB), confirmed by the owner
- Primary phone under the business's direct control and website URL (not a redirect)
- Business licence/registration, tax certificate or utility bill showing the same name and address, for verification/appeal evidence
- Whether a profile already exists (search Maps for name + phone + address first) and who owns it, or 'not checked'
- Suspension notice/appeals-tool status screenshot if suspended, or 'not applicable'

## Steps

1. Search Google Maps/Search for the business name, phone and address before creating anything. One profile per business location; a duplicate for the same location risks suspension of both. Claim the existing profile instead of creating a second one.
2. Confirm eligibility: staffed location customers can visit during stated hours, or a genuine service-area business. Virtual offices, co-working desks without permanent staffing/signage, P.O. boxes and remote mailboxes are not eligible addresses.
3. Enter the real-world name only — as on signage and stationery. No added keywords, services, city names, taglines, hours, phone, URL, ALL CAPS or special characters. Google states unnecessary information in the name can result in suspension.
4. Storefront: show the precise address including suite/unit. SAB: enter the base address for verification but hide it publicly and list service areas instead (Google guidance: areas within roughly a two-hour drive; up to 20 areas). Hybrid only if customers genuinely visit and staff are present during hours.
5. Accept the verification method Google assigns — it is determined automatically by business type, region and public information and cannot be chosen or changed. Methods include phone/SMS code, email link, live video recording, postcard code, and in some cases Search Console or bulk verification for eligible multi-location brands.
6. Video verification: record live in one unedited take (at least 30 seconds, from a mobile device) showing the location/street signage, evidence the business exists (signage, equipment, branded vehicle for SABs) and evidence you manage it (unlocking, till/POS, business documents). Pre-recorded video is a common failure.
7. Postcard: codes typically arrive within about 14 days and expire after 30 days. Do not edit name, address or category while waiting — edits can invalidate the code; requesting a new code cancels the old one. Review after submission can take up to five business days.
8. Duplicates: if two profiles exist for one location, keep the verified one with reviews/history, report/request removal or merge of the duplicate through Google's tools, and record dates. Never build reviews on a duplicate you plan to delete.
9. Suspension: read the decision in the Business Profile appeals tool first (reason, date, policy link, appeal eligibility). Fix every guideline violation before appealing — appeals are effectively one shot, decisions can take up to five business days. Attach evidence whose name and address match the profile exactly (registration, licence, tax certificate, utility bill, signage photos).
10. Never create a new profile while suspended or while an appeal is pending, and never appeal twice with the same unchanged profile. If the Google account itself is restricted, fix the account first — a restricted account suspends every profile it manages.

## Output

A setup/verification record: profile claimed or created, verification method assigned and status with dates, duplicate check result, evidence list, and — if suspended — violations fixed plus appeal submission record. Unknowns marked 'not checked'.


## Quality bar

- Name, address and phone match signage/documents character-for-character.
- No duplicate profile left unaddressed; no ineligible address used.
- Appeal (if any) was filed only after fixes, with matching evidence.

## Rules

- Do not use a tracking phone number as the primary GBP number if it breaks NAP consistency; keep the real local number primary (see `call-tracking-analysis`).
- Sensitive categories (e.g. locksmiths and other high-risk services) face extra scrutiny and may need added verification — prepare licence evidence up front.
- Real data only: every name, address, phone, rating, review count, call count and ranking observation comes from `data/business.json`, a dated export/screenshot the owner supplied, or a named primary source. Nothing is estimated into existence.
- Untested means **not checked**. An empty field means ask the owner, never invent a plausible value.
- No guarantee of Top 3 Map Pack placement, any ranking position, calls, direction requests, reviews or revenue. Google decides local results mainly on relevance, distance and prominence; distance and competitors are outside this pack's control. There is no way to request or pay Google for a better local ranking.
- No fake reviews, no incentivised reviews, no review gating (asking only happy customers, or screening by star rating first), no staff/family reviews presented as customer reviews, and no suppression of negative reviews.
- Sample data stays labelled SAMPLE and is never reported as the business's real data.
