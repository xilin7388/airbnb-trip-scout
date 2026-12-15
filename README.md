# 🏔️ Airbnb Trip Scout — Multi-Criteria Geospatial Lodging Optimizer

[![Methodology & Workflow](https://img.shields.io/badge/Methodology%20%26%20Skill-SKILL.md-10b981?style=for-the-badge&logo=markdown&logoColor=white)](./SKILL.md)
[![Sample Output](https://img.shields.io/badge/3--Tab%20Decision%20Matrix-Preview-181717?style=for-the-badge&logo=googlesheets&logoColor=white)](#sample-output-3-tab-decision-matrix)

An AI-assisted **multi-criteria geospatial decision engine** for group lodging research. It transforms messy, unstructured vacation-rental listings across multiple date windows into a normalized, winter-routed, tax-inclusive **3-tab Decision Matrix** ranked by true all-in cost per person and an independent **1–10 Fit Score**.

<img src="./docs/screenshots/decision-matrix.png" alt="Airbnb Trip Scout — Anonymized Sample Decision Matrix" width="100%" />

---

## The Analytical Problem

Group trip planning breaks down on standard booking platforms because the metrics that actually drive a good decision are either hidden, distorted, or inconsistent across listings:

1. **Inflated Headcount & Hidden Sofa Beds:** A home advertised as *"Sleeps 10"* often only has 6–8 real sleeping spots and relies on living-room pull-out couches or open-area beds — forcing manual room-by-room auditing across dozens of tabs.
2. **Pre-Tax Pricing Distortion:** Search-card nightly teasers omit 15–20% local short-term rental (STR) lodging taxes and platform fees, making cheaper-looking listings more expensive all-in than competitors.
3. **Blurred Locations & Winter Road Traps:** Airbnb obscures exact addresses into approximate map circles. Straight-line distances in mountain regions routinely mislead travelers when winter-closed passes or unplowed seasonal roads add 20–40 minutes to actual driving time.
4. **Headcount & Date-Window Volatility:** Group trips rarely stay static — headcount grows (`6 → 10 → 12`), dates shift by ±1–2 days, and new anchor destinations (ski base, dining hub, airport) get added mid-planning. Re-researching from scratch every time wastes hours.

**Airbnb Trip Scout** solves these as a structured **quantitative decision-modeling and geospatial optimization problem** — auditing every candidate once, caching normalized bed/bath/GPS state locally, and enabling instant zero-rescrape scenario pivots.

---

## Methodology & Architecture

<img src="./docs/screenshots/analytical-pipeline.png" alt="Airbnb Trip Scout — End-to-End Analytical Architecture" width="100%" />

### 1. Multi-Window Extraction & Structural Normalization
- **Parallel Market Scans:** Audits 1 to N date windows simultaneously within a bounded geospatial search area, excluding platform "similar dates" noise.
- **Room-by-Room Capacity Modeling:** Parses unstructured sleeping-arrangement text into structured bed inventories (`kings`, `queens`, `doubles`, `bunks`, `singles`, `sofa_beds`, `open_area_beds`), computing three distinct capacity tiers:
  - **Solo Capacity:** 1 guest per real bed (zero sharing)
  - **Comfortable Capacity:** Honors custom sharing constraints (e.g., *max 2 shared queens, zero sofa beds*)
  - **Stretch Capacity (`Base + 4`):** Automatically evaluates whether a listing absorbs late group additions without re-scraping
- **Bath-to-Guest Ratios & All-In Cost Normalization:** Computes exact `guests per bathroom` ratios and normalizes every listing to **all-in checkout totals including local STR taxes** (`Stay Total`, `Per Night`, `Per Person @ Base`, and `Est. $/Person @ Stretch`).

### 2. Geospatial Estimation & Winter Road Vetting
- **Single Cached GPS Estimate:** Extracts one approximate `(lat, lng)` pin per listing strictly validated against the search bounding box, then reverse-geocodes it once to a human-readable anchor (`Near <Street>, <Town>`).
- **Road-Network Routing:** Computes real driving distance (miles), travel time (minutes), compass direction (`N–NW`), and clickable Google Maps directions links to each target destination.
- **Seasonal / Winter Road Check:** Flags routes traversing known seasonal/winter-closed roads (`scripts/seasonal_roads.json`), mountain-pass keywords (`Pass`, `Notch`, `Gap`, `Forest Rd`), or abnormally slow segments (`< 20 mph`), automatically rerouting via plowed main corridors when winter mode is active.

### 3. Independent Multi-Criteria Fit Scoring (`1–10`)
Rather than ranking solely by lowest price, every listing receives an independent **Agent Fit Score (`1–10`)** paired with a concise trade-off rationale weighing six decision factors:
- **True All-In Value (`$/Person`)** at target headcount
- **Sleeping Comfort & Privacy** (real beds vs. open-area / sofa-bed compromises, stretch headroom)
- **Proximity & Transit Access** (drive time to primary destination, walkability, free ski shuttle / bus lines)
- **Bathroom Ratio** (`guests / bath` comfort threshold)
- **Key Amenities** (private vs. shared hot tub, heated garage / EV charging)
- **Booking Risk** (review score + review volume confidence, free-cancellation window vs. non-refundable terms)

---

## Sample Output: 3-Tab Decision Matrix

Every run publishes a clean, mobile-friendly, collaborative **3-tab Decision Matrix** (with clickable Column A listing hyperlinks and Google Maps route formulas):

| Tab | Purpose |
| :--- | :--- |
| **`Search Logic & Methodology`** | Full audit trail of trip parameters, target coordinates, hard qualification rules, tax methodology, seasonal road checks, and top-pick summaries. |
| **`Qualifying`** | Listings passing 100% of hard constraints, ranked by **All-In `$/Person` ascending** alongside **Fit Score (`1–10`)**, **Stretch Max**, **Baths (G/B)**, and cancellation terms. |
| **`Full Market Scan (All N)`** | Complete record of every audited listing — including rejected properties marked `NO` with explicit fail reasons (e.g., *relies on sofa bed*) so groups never second-guess what was filtered out. |

### Zero-Rescrape Scenario Pivoting
Because normalized bed inventories, bath counts, and cached GPS coordinates are stored in a single local state file, follow-up questions run locally in seconds with **zero re-scraping**:
- **Headcount growth:** Recompute qualifying listings, bath ratios, and `$/person` when a group expands (e.g., `6 → 10 → 12`).
- **Constraint tuning:** Tighten or loosen max shared beds, sofa-bed rules, minimum bathroom ratios, or max drive times.
- **New target destinations:** Geocode a new anchor (e.g., airport, hot springs, downtown) and append a routed distance column using existing cached coordinates.

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Complete AI-agent workflow specification and analytical rules |
| [`scripts/geo.py`](./scripts/geo.py) | Geospatial geocoding, OSRM road-network routing, winter road vetting, and bed-capacity modeling CLI |
| [`scripts/sheet_writer.py`](./scripts/sheet_writer.py) | 3-tab Decision Matrix builder, formula generator, and zero-rescrape scenario recomputation CLI |
| [`scripts/extract_listing.js`](./scripts/extract_listing.js) | Read-only DOM extraction helper for listing capacities, ratings, and bounded map coordinates |
| [`scripts/seasonal_roads.json`](./scripts/seasonal_roads.json) | Extensible configuration of seasonal road closures, pass heuristics, and speed thresholds |
| [`examples/sample_sierra_ski_enriched.json`](./examples/sample_sierra_ski_enriched.json) | 100% anonymized synthetic dataset for testing dry-run matrix generation |

### Quick Dry-Run Test (Anonymized Sample Data)
```bash
python3 scripts/sheet_writer.py write \
  --input examples/sample_sierra_ski_enriched.json \
  --title "Sample Sierra Ski Decision Matrix" \
  --dry-run
```

---

## Privacy & Guardrails
- **Strict Read-Only Exploration:** Never initiates bookings, messages hosts, submits payment details, or bypasses anti-bot challenges.
- **Zero-PII Output Design:** All sample visuals, JSON fixtures, and exported matrices are strictly trip-scoped with zero personal addresses, emails, or private calendar data.
