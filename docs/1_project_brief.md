# Project Brief: Lead Collection App for Bangkok Multi‑Tenant ICP

## Executive Summary

Build a **simple lead‑collection app/process** to compile **1,000 initial contacts** for **user testing** of our product concept. We will target **enterprise, building‑level operators** in **Bangkok metro** (office towers, community malls, large condos, housing estates). Method: enumerate targets via **Google Places API**, capture **public contact details** (email/phone, address, map link), deduplicate, and export a **CSV/Sheet**. **Facebook Lookalike** creation is **future scope**, but we will format data to be **Lookalike‑ready**.

## Problem Statement

We lack **real, contactable leads** among building‑level operators in Bangkok. Without a verified contact list, we cannot run **user tests** or validate interest efficiently. We need a **repeatable, lightweight** way to gather **1,000 contacts** quickly.

## Proposed Solution

Create a **minimal app/process** that:

* Uses **Google Places API** (Text/Nearby Search → Place Details) to find **office towers, community malls, large condos, housing estates** in **Bangkok metro**.
* Extracts **name, phone/email (if present), address, maps link** (+ website, notes).
* Deduplicates by **name+address** and **phone**; normalizes phone to **E.164**.
* Outputs two files: **Master CSV/Sheet (1,000 rows)** and **Lookalike‑ready CSV** (email/phone/name/city/province/country).

## Target Users

### Primary User Segment: Building/Property Operators (Bangkok)

Property managers, juristic offices, and operations leaders for **office towers, community malls, large condos, housing estates**.

### Secondary User Segment: Internal Growth/Research Team

Internal users who will **contact leads**, run **user tests**, and later use the **Lookalike seed** for ads.

## Goals & Success Metrics

### Business Objectives

* Compile **≥1,000 contacts** for confirmed ICPs in **Bangkok**.
* Enforce **category mix = 25% each** (office towers, community malls, large condos, housing estates).
* Create a **Lookalike‑ready** file for future campaigns.

### User Success Metrics

* % rows with **phone or email** ≥ **80%**.
* **Bounce rate** (invalid numbers/emails on first pass) ≤ **20%**.

### Key Performance Indicators (KPIs)

* **Contacts per day**: **150–250/day** until 1,000.
* **Valid contact ratio**: ≥ 0.8.
* **Dedupe rate**: ≤ 10% after final pass.

## MVP Scope

### Core Features (Must Have)

* **Query & fetch:** Run Places Search for **Bangkok metro** across the four ICP categories.
* **Details & normalize:** Pull **phone/website**, add **maps link**, normalize **phone (E.164)**.
* **Dedupe & QA:** Merge duplicates by **phone** or **name+address**; flag missing contact info.
* **Export:** Produce **Master CSV/Sheet (1,000 rows)** and **Lookalike‑ready CSV**.

### Out of Scope for MVP

* Running ad campaigns or creating Lookalike Audience.
* Any kiosk/product build beyond lead collection.

### MVP Success Criteria

A **1,000‑row** list with **≥80%** rows containing **phone or email**, plus **address** and **maps link**; files delivered in CSV/Sheet format.

## Post-MVP Vision

* Expand to **nearby provinces**; broaden categories (industrial estates, business parks).
* Light enrichment: scrape public websites to backfill missing **emails** (if easily available).
* Add **simple dashboard** for list health (valid/invalid contacts, category coverage).

## Technical Considerations

### Platform Requirements

* **Tech stack:** **Python 3.11** script + **Google Places API** (Text/Nearby Search + Place Details).
* **Execution:** Local or cloud VM; outputs to CSV and Google Sheets.

### Configuration

Provide a **single config file** (YAML/JSON) to change target keywords and location easily.

**Config example (YAML):**

```yaml
run:
  api_key_env: GOOGLE_MAPS_API_KEY
  throttle_rps: 3            # safe baseline; backoff on 429/OVER_QUERY_LIMIT
  max_retries: 5
  backoff_seconds: [1, 2, 4, 8, 16]
  pagination_pause_seconds: 2  # for next_page_token readiness

coverage:
  mode: grid                  # start with inner Bangkok; then expand
  center: { lat: 13.7563, lng: 100.5018 }
  radius_km: 12               # inner Bangkok first
  cell_km: 1.5                # grid cell size to avoid blind spots
  expand_steps_km: [15, 20]   # expand to all districts after inner core

categories:
  quota_each: 0.25            # 25% per category
  list:
    - key: office_tower
      keywords: ["office building", "office tower", "อาคารสำนักงาน"]
      types: ["premise"]
    - key: community_mall
      keywords: ["community mall", "lifestyle mall", "ศูนย์การค้า"]
      types: ["shopping_mall"]
    - key: large_condo
      keywords: ["condominium", "นิติบุคคลอาคารชุด", "juristic office"]
      types: ["condominium", "establishment"]
    - key: housing_estate
      keywords: ["หมู่บ้านจัดสรร", "นิติบุคคลหมู่บ้าน", "housing estate"]
      types: ["establishment"]

output:
  master_csv: outputs/master_contacts.csv
  lookalike_csv: outputs/lookalike_seed.csv
```

### Architecture Considerations

* **Modules:** `search_grid.py` (grid + query planner), `places_client.py` (API calls + rate limit), `details_enricher.py` (Place Details), `dedupe.py`, `export.py`.
* **Idempotency:** persist processed `place_id`s to avoid duplicates on re‑runs.
* **Logging:** structured logs (JSON) per row; error log for retries/timeouts.

### Rate Limits & Resilience

* Respect **OVER\_QUERY\_LIMIT**: exponential backoff using `backoff_seconds`.
* Keep **RPS throttle** (e.g., 3 RPS) and **pagination pause** (≥2s) before using `next_page_token`.
* Automatic retry on transient statuses; stop after `max_retries` and record for later rerun.

## Constraints & Assumptions

### Constraints

* **Bangkok coverage:** **all districts**, starting with **inner Bangkok** (radius ≈12 km from city center), then expand.
* **Category mix:** enforce **25% each** across 4 ICP categories.
* **Timeline:** 1–2 weeks to assemble 1,000 contacts.
* **Team:** Single operator can run with minimal support.
* **Budget:** API usage + minimal tooling cost.

### Key Assumptions

* Public contact info on Google Maps is sufficient to hit **1,000** rows.
* Phone numbers are acceptable where emails are absent.
* Data will be formatted to be Lookalike‑ready for later use.

## Risks & Open Questions

### Key Risks

* **Missing emails** for many targets → rely on **phone + maps link**.
* **Duplicates** across categories; dedupe discipline required.
* **Category noise** (e.g., condo entries that are sales offices, not management).

### Open Questions

* None critical at this time; config above covers **keywords** and **location**. Confirm if we should **attempt website email backfill** (optional) or keep **Places‑only**.

### Areas Needing Further Research

* Fast, reliable way to backfill **emails** from public websites (if desired).
* Any building operator lists from **industry associations** to supplement Places data.

## Appendices

### A. Research Summary

Provided separately by the user (Market Research & Competitor Research docs).

### B. Stakeholder Input

{{stakeholder\_feedback}}

### C. References

{{relevant\_links\_and\_docs}}

## Next Steps

### Immediate Actions

1. Confirm **district coverage** and **per‑category quotas** (or “any mix to 1,000”).
2. Approve **tooling choice** (Python script vs. Apps Script + Sheets).
3. Generate **query pack** (keywords, types) per ICP for **Bangkok**.
4. Run **fetch → details → dedupe → export** to reach **1,000 contacts**.
5. Deliver **Master CSV/Sheet** and **Lookalike‑ready CSV**.

### PM Handoff

This Project Brief provides the full context for the **lead‑collection app/process** and is ready for PM handoff. PM should create a lightweight task plan and coordinate script execution, dedupe QA, and delivery of the two CSV files, asking for any necessary clarification or suggesting improvements.
