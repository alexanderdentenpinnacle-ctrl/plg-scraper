---
name: "desplenter-lead-scrape"
description: "Scrape local trade businesses (roofing, GC, plumbing, any niche/state) for Desplenter Marketing LLC: check each business for a website FIRST, keep only no-website / dead-site leads, then run phones through the mobile + litigator scrub API and export CSVs ready for desplenter-lead-import."
---

# Desplenter lead scrape → website check → phone scrub → CSV

Use when Alex asks for a new Desplenter web-lead list, e.g. "scrape plumbers in UT", "pull 500 roofers in FL for Desplenter", "next Desplenter list, same as before".
The output feeds the **desplenter-lead-import** skill unchanged, so the CSV columns must match exactly.

## Inputs (assume defaults, don't ask)
- **Niche** (Roofing, GC, Plumbing, HVAC, ...) and **State**: required. If either is missing, ask in one line.
- **Cities**: default = the state's 10 largest metros, then work outward.
- **Target**: default 500 clean leads. Stop when reached.

## 1. Collect businesses
Search Google Maps / Google Business listings for `<niche> in <city>, <STATE>` (in the Chrome tab Alex has open). For each listing record: Business, Phone, Address, City, State, Zip, Website (the listing's website link, if any), Social Links (Facebook, Instagram, Yelp, Nextdoor, Angi, etc.).
- Normalize phone to 10 digits (drop leading 1). Skip listings without a valid 10-digit phone.
- Dedupe by phone and by business name + city.
- Skip national or regional firms and franchises (Turner, Skanska, Power Design, Harper Limbach, Lane Valente, Convergint, Gilbane, HITT, Hypower, Roto-Rooter, Mr. Rooter, Benjamin Franklin, etc.). List what you skipped.
- Owner name: take it from the state license lookup or the state business registry (e.g. Sunbiz for FL) when it's quick. Otherwise leave First/Last Name blank. Contact Type = `Owner` if found from a registry/license, else `Business`.

## 2. Website check (FIRST, before any API spend)
For every business, decide whether it has a real website **before** sending its phone to the scrub API. Only no-website leads go on to step 3.
1. **Listing has a website link** → fetch it (10 s timeout, follow redirects).
   - Loads and is the business's own domain → **has website**. Drop it from this list (put it on the redesign file, see Outputs).
   - Unreachable, DNS error, expired/parked domain, "coming soon", or default host page → **dead site**. Keep it: `Web Need = Hot, dead site`, put the domain in Website, the problem in Web Issues.
   - Link is only a Facebook / Yelp / Linktree / Google Sites / directory page → **social only**. Keep it: `Web Need = Hot, no website`, Website blank, the link goes in Social Links.
2. **Listing has no website link** → web search `"<Business>" <City> <STATE>` and check the first page of results for an own domain (Squarespace, Wix, GoDaddy, WordPress, own .com). If one is found and loads, treat it as **has website** and drop it. This is what stops "you don't have a website" texts to businesses that do. If nothing is found → `Web Need = Hot, no website`.
3. Fill the remaining web columns:
   - **Demo Assets**: what's public to build a demo from (logo, photos, reviews, services list) or `nothing public found`. Never write "has website X" here for a kept lead; if you found a real site, the lead should have been dropped.
   - **Demo Ready**: `Yes` (logo + photos + services), `Maybe` (some), `Thin` (name + phone only), `Unchecked`.

## 3. Phone scrub API (mobile + litigators)
Run only the leads that survived step 2, in batches.
- **API: `<SCRUB_API_NAME>`** at `<SCRUB_API_HOST>`. TODO (Alex): fill in the service name, endpoint and request format. The API key is never pasted into chat or this file: it's saved as a network secret on the environment (Claude asks with the secure credential form), or entered in the service's web UI.
- Keep a lead only if the line type is **mobile/wireless** AND it is **not** a known litigator / TCPA serial plaintiff (and not on the federal DNC if the API returns that).
- Set **Line Type** from the API response (`Mobile`). Drop landline, VoIP, toll-free, invalid and litigator hits, and count each reason.
- If the API fails or returns errors for a batch, stop and report. Never export unscrubbed numbers.

## 4. Export
CSV columns, in this exact order (what desplenter-lead-import expects):
`First Name, Last Name, Phone, Address, City, State, Zip, Business, Niche, Contact Type, Website, Web Need, Web Issues, Demo Ready, Demo Assets, Social Links, Line Type`
- Phone as 10 digits, text. Zip as 5-digit text (keep leading zeros).
- Sort Demo Ready: Yes → Maybe → Thin → Unchecked.
- File name: `<Niche>_Web_Leads_<STATE>_<YYYY-MM-DD>_Part_<N>.csv`, 500 rows per part.
- Separate file `<Niche>_Redesign_Leads_<STATE>_<YYYY-MM-DD>.csv` for businesses that have a working site, same columns, `Web Need = Redesign`, Line Type blank (they were not scrubbed). Don't scrub or import them unless Alex asks.

## 5. Verify, then hand off
Before sending the files, check: every row has a 10-digit phone, no duplicate phones, every Line Type = Mobile, no kept row has a working own domain, no national firms. Then offer: "Import these into Zoho and enroll? (desplenter-lead-import)".

## Reply format
Short: businesses found → had a website (dropped to redesign file) → sent to scrub → removed (landline / VoIP / litigator / DNC / invalid) → clean mobile leads exported, per file. Then the file names.
