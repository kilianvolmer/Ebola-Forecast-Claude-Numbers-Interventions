# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-08-11

One coherent pass covering reported case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting. Repository data only.
The companion `reasoning/2026-08-04_all-forecast.md` was read as a prior and is explicitly scored
against below (§3.3); it was not copied — its central judgement (a plateau tipping into decline)
is **reversed** by the 3–7 August data.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths, recoveries, suspects in isolation / under investigation, 2026-05-14 → last usable row **4 209 / 1 916 / 828 recoveries / 595 in isolation** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance of that last row: GitHub series `latest_date 2026-08-08, latest_value 4209/1916/828/595`; `insp_fallback` block showing the pipeline needed a fallback for **2026-08-07** (INSP SitRep **N°085**, `sitrep-n085-mvebdb-07-08-2026`), and two mis-parsed gap fallbacks for 2026-08-05 (N°083, only 14 673 suspects-under-investigation recovered) and 2026-08-06 (N°084, garbage values 5/53/3) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at 20 since 2026-06-21 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot 2026-07-21 and 2026-07-28, identical: 20 confirmed, 2 deaths, 18 recoveries, 0 admissions, 0 contacts under follow-up, 831 listed / 821 completed, 15 imported + 5 local, 2 482 persons tested, 5 465 travellers screened |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 615-623, status **active**, last confirmed case **2026-08-07**) with the full INSP N°080–N°085 and Africa CDC brief No. 77–No. 82 daily narrative; **Uganda country record (l. 2829-2837, status `ended`)**; province records Ituri (1239), North Kivu (3913), Haut-Uélé (10529), Tshopo (10819), South Kivu (6004, `ended`); health-zone records Aru (6524, last case **2026-08-05**), Beni (7176, 08-05), Katwa (4613, 08-05), Butembo (4235, 08-04), Tchomia (8958, 08-03), Mahagi (11347, 07-27), Ariwara (11033, 07-20), Isiro (11706, 08-05), Wamba (10285, 08-01), Lubero (12037), **Gombari (12091, first case 08-05)**, **Bafwasende (12118, first case 08-05)**; France (10041) and Germany (11857) medevac records |
| `data/context-summaries/context_summary.json` | Epidemic-trajectory / risk-assessment record (l. 15840, INSP N°081–N°082 and WHO weekly 12 through 4 Aug); laboratory & positivity record (6260, through **7 Aug**); alert-management record (5726, through **7 Aug**); community-death / ascertainment-at-death record (13630, through **7 Aug**); regional readiness & priority tiers (4863, WHO 2 Aug); Bas-Uele preparedness (18988, samples referred to Tshopo on 3 and 6 Aug); Haut-Uélé community reach (19277) and burial refusal at Isiro (19399, 7 Aug); Ituri research/vaccination gap (19348, PARTNERS 60 / EBO-PEP 41 participants on 5 Aug); Tshopo absconding (19416); North Kivu point-of-control assault at Mukulia (19450, 7 Aug); South Kivu imported death from Tshopo (19382) |
| `data/npi-summaries/npi_summary.json` | Contact follow-up record (l. 1085, through **7 Aug**: 83.4%, 14 923 of 17 896); isolation/bed record (3585, through **7 Aug**: 595 patients in 860 beds = 69.2%, Rwampara/ISTM/Nizi saturated) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS (l. 3501) and EBO-PEP (3672): PARTNERS **60 participants** on 5 Aug (40 CTE CME, 20 CTE Elikya); no licensed BDBV vaccine |
| `data/*-summaries/screened_reports.json` | Report inventory: INSP dailies to **2026-08-07** (screened 08-11), Africa CDC briefs to **2026-08-07** (screened 08-11), latest **AfroWHO weekly = 2026-08-02** (screened 08-07) — all AfroWHO weeklies fall on Sundays, re-verifying the Sunday reporting week |
| `forecasts/all/*/2026-08-04.csv`, `reasoning/2026-08-04_all-forecast.md` | Prior round: schema, row structure and calibration scoring |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-08-11** (run context; no clock available). 2026-08-11 is a Tuesday.
* **Affected set = {DRC} only**, unchanged from the prior round. Uganda's country record is still
  `status: "ended"` (last confirmed case 2026-06-21; MoH declared the outbreak over 28 July 2026);
  WHO's weekly 12 (data 2 Aug) records the full 42 days elapsed, no contact under follow-up, and
  Africa CDC briefs No. 79–No. 82 (4–7 Aug) retain Uganda "only as historical continental totals…
  not included in DRC operational indicators". Uganda's risk therefore lives in exactly one file,
  `spread`, as the highest-probability **neighbour**. France (imported responder, silent) and
  Germany (medevacked aid worker) stay excluded as medevac-only imports.
* `anchor_date` = **2026-08-07**; DRC anchor **4 209 cumulative confirmed cases, 1 916 confirmed
  deaths** (crude CFR 45.5%), 828 recoveries, 53 of 140 health zones in five provinces,
  595 patients in isolation of 860 beds.
  * **Date reconciliation (the one in-repo disagreement this round).** `DRC_numerical_data_daily.csv`
    labels the row 4 209 / 1 916 / 828 / 595 as **2026-08-08**. Two more authoritative sources date
    exactly those figures to the reporting day **7 August**: INSP SitRep **N°085** ("for the
    reporting day of 7 August 2026 records 4,209 cumulative confirmed cases and 1,916 confirmed
    deaths (case fatality 45.5%), with 89 new confirmed cases") and Africa CDC executive brief
    **No. 82** for reporting date 7 August (4 209 / 1 916 / **828 recoveries**). The metadata file
    independently corroborates this: its `insp_fallback` block records that the combined series was
    **missing 2026-08-07** and went looking for `sitrep-n085-mvebdb-07-08-2026`, i.e. the GitHub row
    carries the publication date rather than the reporting day. The arithmetic closes exactly:
    N°084 (6 Aug) 4 120 + 89 stated new = 4 209 ✓ and 1 887 + 29 stated deaths = 1 916 ✓.
    National MoH (INSP) is ranked above the derived aggregator, so `anchor_date` = 2026-08-07.
  * Cross-check of every other early-August row against the INSP narrative: 08-02 3 802/1 707 (N°080)
    ✓, 08-03 3 874/1 751 (N°081) ✓, 08-04 3 973/1 801 (N°082) ✓. The CSV rows dated 08-05 and 08-06
    are broken extractions (08-05 blank except 14 673 suspects; 08-06 "5 cases / 53 deaths"), and are
    **replaced** by the narrative values N°083 = 4 053/1 850 (5 Aug) and N°084 = 4 120/1 887 (6 Aug).
* Reporting week ends **Sunday**, re-verified from the AfroWHO weekly series
  (05-24, 05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, 07-19, 07-26, **08-02** — all 7 days apart).
* Horizons = next four Sunday week-endings on/after 2026-08-11, `days_from_anchor` from 08-07:
  **+1 2026-08-16 (9 d), +2 2026-08-23 (16 d), +3 2026-08-30 (23 d), +4 2026-09-06 (30 d)**.
  `+0` = `anchor_date`, so cumulative = anchor + running sum of the "new" legs. **The +1 leg spans
  9 days** (8–16 August), the other three span 7 days each; this is stated because it is the one
  structural difference from the prior round, where the anchor happened to fall on a Sunday.
* `current_week_ending` = **2026-08-09** (epidemiological week 32, 3–9 August). It is the most
  recent *completed* reporting week as of the forecast date, but only **five of its seven days**
  (3–7 August) are covered by the repo; 8 and 9 August are entirely absent. That right-truncation
  is what §7 quantifies.
* Neighbour set (10) = mandated 9 + Uganda: **Uganda, South Sudan, Rwanda, Central African Republic,
  Burundi, Kenya, Republic of the Congo, Tanzania, Zambia, Angola**, plus `ANY_NEIGHBOUR`.
  `source_countries` = `DRC`.

## 3. Numbers (`forecasts/all/numbers/2026-08-11.csv`)

### 3.1 Weekly (Sunday) series rebuilt from the daily file + INSP narrative

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 06-28 | 26 | 1 307 (WHO) | 377 (WHO) | 259 | 110 | 0.42 |
| 07-05 | 27 | 1 624 | 521 | 317 | 144 | 0.45 |
| 07-12 | 28 | 1 963 | 719 | 339 | 198 | 0.58 |
| 07-19 | 29 | 2 423 | 967 | 460 | 248 | 0.54 |
| 07-26 | 30 | 3 262 | 1 437 | 839 (clean 567) | 470 (clean 296) | 0.56 |
| 08-02 | 31 | 3 802 | 1 707 | **540** | **270** | 0.50 |
| **08-09** | **32** | 4 209 *(5 of 7 days)* | 1 916 *(5 of 7 days)* | **407 → ≈570 (7-day)** | **209 → ≈293** | **0.51** |

Week 32 day by day, from the INSP narrative, every stated daily count reconciling with the
cumulative difference: 3 Aug +72 (Ituri 58, NK 12, HU 2), 4 Aug +99 (Ituri 85, NK 10, HU 4),
5 Aug +80, 6 Aug +67 (Ituri 42, NK 11, HU 13, Tshopo 1), 7 Aug +89 (Ituri 73, NK 12, HU 4).
Sum 407 = 4 209 − 3 802 ✓. Deaths +44, +50, +49, +37, +29 = 209 = 1 916 − 1 707 ✓.
Five-day rate 407/5 = **81.4 cases/day** and 209/5 = **41.8 deaths/day**; grossing up to seven days
gives **570 cases and 293 deaths** for week 32.

### 3.2 Artifact separation

* **Cases in week 32 are clean.** Every day's stated new confirmations equal the cumulative
  difference exactly (72, 99, 80, 67, 89). No block reconciliation of the 22-July type (+272/+174)
  occurred. WHO's weekly 12 independently certifies week 31 at exactly "540 confirmed cases and
  270 confirmed deaths", so the two preceding weeks now also reconcile between sources.
* **Deaths in week 32 do carry backfill.** On 4 August the narrative states 52 deaths while the
  cumulative rose 50 (a −2 North Kivu correction of a provincial total that exceeded the sum of its
  health zones); on 6 August the narrative states **15** new confirmed deaths while the cumulative
  rose **37** (+22 retrospective). Net over the week the two roughly offset (+20), so 209 is taken at
  face value but the death intervals are widened relative to the case intervals.
* **The prior round's read is not confirmed.** `reasoning/2026-08-04_all-forecast.md` forecast the
  week ending 08-09 at median **515** new cases (50% 443–592, 90% 319–798) and read the epidemic as
  a plateau tipping into decline (peak_decline 0.19 at +1 rising to 0.42 at +4). The realised
  week-32 nowcast is **≈570**, inside the 50% band but **above** the median, and the three
  corroborating signals the prior round leaned on have not continued to fall (below). The prior's
  central judgement is therefore reversed here, not repeated.

### 3.3 Growth, doubling time, Rt proxy

* 1-week: 570/540 = **1.056/week** → r = ln(1.056)/7 = **+0.0078/day**, doubling 89 d.
* 2-week (against clean week 30): (570/567)^(1/2) = **1.003/week** → r ≈ **+0.0004/day**, flat.
* 3-week: (570/460)^(1/3) = **1.074/week** → r = **+0.0102/day**, doubling 68 d.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.78,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  r = +0.0078 → (1.0421)^2.78 = **1.12**; r = +0.0004 → **1.01**; r = +0.0102 → **1.16**.
  **Rt now sits at or just above 1** — last round it straddled 1 with the one-week value at 0.91.
* Blend adopted for the central path: **r ≈ +0.003/day at the anchor, i.e. ≈ ×1.02/week**, decaying
  to ≈ ×0.96/week by +4 as the response matures.

Why the prior round's decline signals did not carry through:
1. **Ituri positivity stopped falling.** 30 Jul – 2 Aug it was 25.7, 27.1, 23.1, 25.2%; 3–7 Aug it
   is 23.3%, **36.8%** (91 of 247 on 4 Aug), ≈23.6% (70 of 297 on 5 Aug), 20.8% (42 of 202 on
   6 Aug), with national positivity **27.3%** (89 of 326) on 7 August. Sample volume is steady at
   ~200–300/day. So the −32% step recorded last round was a one-off level shift, not a trend.
2. **Ituri's share of daily confirmations rebounded** from 66.2–76.8% (30 Jul – 2 Aug) to
   **80.6% (3 Aug), 85.9% (4 Aug), 62.7% (6 Aug), 82.0% (7 Aug)** — the epicentre is not handing
   the epidemic over to the periphery, it is running it again.
3. **Ituri daily confirmations rose**: 58, 85, ≈63, 42, 73 (mean 64.2/day) against ≈60/day in
   week 31 — Ituri's weekly total goes ≈423 → ≈449.
4. **The two authorities are unambiguous.** WHO's weekly 12 (data 2 Aug) concludes the outbreak
   "continues to expand rapidly… remains in an **expansion phase** despite an increasingly robust
   response", the largest BDBV outbreak ever and second largest Ebola outbreak in history. INSP on
   3, 4, 5, 6 and 7 August repeats "sustained transmission phase with a high level of viral
   circulation" and adds explicit **geographic diffusion**: two new health zones in two distinct
   provinces within 24 hours on 5 August (**Gombari** in Haut-Uélé, **Bafwasende** in Tshopo),
   taking the country from 51 to **53 of 140** health zones and 246 of 3 104 health areas.
5. **Haut-Uélé is becoming established.** WHO: "continued increases in Isiro and Wamba indicate that
   the outbreak is becoming increasingly established in Haut-Uele". Daily HU confirmations 2, 4, ≈6,
   **13**, 4 in week 32 (≈41/week) against ≈20/week in week 31, on 6 of 13 health zones, with only
   **1 of 13** planned laboratories operational, contact follow-up at **50.1%** and, on 7 August,
   denial of the disease and a body removed by the family against a safe burial at Isiro.

Offsetting evidence that keeps the median flat rather than climbing:
* **North Kivu has turned over.** INSP records week 31 as North Kivu's highest week of the outbreak
  (**101** cases after 82 in week 30); week 32 runs 12, 10, ≈10, 11, 12 = 55 in five days ⇒ ≈**77**.
  Provincial positivity 14.4 → 13.6 → 13.2 → 10.2 → 8.2%.
* **Case-finding is not collapsing**: national contact follow-up recovered from 75.3% (4 Aug) to
  77.7%, 83.7% and **83.4%** (7 Aug), Ituri at 88.8%.
* **Isolation load is falling** (707 → 717 → 674 → 694 → 721 → **595** on 7 Aug, 69.2% of 860 beds),
  though Rwampara, ISTM and Nizi ETCs are saturated.
* **No pharmaceutical effect.** PARTNERS had **60** participants on 5 August and EBO-PEP 41 — 101
  against 4 209 cases (2.4%); there is no licensed BDBV vaccine and INSP reports **no vaccination
  data at all** for Ituri. Nothing in the forecast is attributed to a product.
* **Surveillance quality is deteriorating on the alert side**: 82.3% of alerts investigated within
  24 h on 3 Aug, 71.2%/65.6% on 4 Aug, 90.3% on 5 Aug, and on 7 August only **305 of 443 (68.8%)**
  validated suspected cases investigated across the four provinces that reported (Tshopo transmitted
  nothing), INSP itself calling surveillance performance "weak". This caps the *reported* series
  from above and feeds §6.

### 3.4 Central path — component model

Weekly components at week 32 and their forward multipliers:

| Component | wk 31 | wk 32 (est.) | ×wk33 | ×wk34 | ×wk35 | ×wk36 | wk33–36 |
|---|---|---|---|---|---|---|---|
| Ituri | ≈423 | **449** | 1.00 | 0.99 | 0.97 | 0.95 | 449, 444, 431, 409 |
| North Kivu | 101 | **77** | 0.99 | 0.97 | 0.97 | 0.97 | 76, 74, 72, 70 |
| Haut-Uélé | ≈20 | **41** | 1.20 | 1.15 | 1.12 | 1.08 | 49, 56, 63, 68 |
| Tshopo / South Kivu | ≈2 | **3** | — | — | — | — | 4, 5, 6, 7 |
| **Total (notification basis)** | 546 | **570** | | | | | **578, 579, 572, 554** |

Episodic retrospective backfill allowance **+10/week** — far below the prior round's +45, because
week 32's case reporting shows **zero** block additions and because WHO's weekly consolidation for
2 August is now in the repo and matched INSP exactly. Documented case backfills 17 Jun – 7 Aug
(DHIS2 clean-up 17 Jun; WHO reallocation of 77 cases 5 Jul; +272 on 22 Jul; Haut-Uélé 16 → 38 on
25 Jul; Katwa +6 on 2 Aug) ≈ 355 over ~7.5 weeks ≈ 47/week, but none of it in the last 12 days, so
the allowance is trimmed hard and the residual expectation is carried in the upper interval leg
instead.

⇒ weekly path 588, 589, 582, 564. Top-down cross-check at ×1.02, ×1.00, ×0.98, ×0.96 from 570:
581, 581, 570, 547. The two converge within 3%. **Adopted weekly medians: 585, 585, 575, 555.**

Mapping onto the horizons (the +1 leg is 9 days):
* +1 = residual of week 32 (8–9 Aug at 81.4/day ≈ **163**) + week 33 (**585**) = **748 → 750**.
* +2 = week 34 = **585**; +3 = week 35 = **575**; +4 = week 36 = **555**.
* Daily-rate check: 750/9 = 83.3/day, 585/7 = 83.6/day — internally consistent.

Cumulative: 4 209 + 750 = **4 959**; + 585 = **5 544**; + 575 = **6 119**; + 555 = **6 674**.
Weekly-equivalent ratios against the current 570: 583/570 = 1.02, 1.03, 1.01, 0.97 — a **high flat
plateau with a slight upward tilt**, not a decline. No turning point is imposed; §4 gives
peak_decline only 0.11 at +1.

### 3.5 Deaths (data-estimated CFR, lagging cases)

Weekly deaths ÷ weekly new cases: 0.584 (wk28), 0.539 (wk29), 0.522 clean (wk30), 0.500 (wk31),
**0.514** (wk32 est.). Daily ratios in week 32: 44/72 = 0.61, 50/99 = 0.51, 49/80 = 0.61,
37/67 = 0.55, 29/89 = 0.33. Cumulative CFR 44.1% (26 Jul) → 44.9% (2 Aug) → **45.5%** (7 Aug).
Known-outcome CFR = 1 916/(1 916 + 828) = **69.8%**. Africa CDC (7 Aug) puts provincial CFR from
33.3% (South Kivu) to **67.0%** (North Kivu); 30 of 44 (3 Aug), 37 of 52 (4 Aug) and 33 of 49
(5 Aug) confirmed deaths were community deaths confirmed by post-mortem swab, i.e. ≈2/3.

Path: **0.505, 0.500, 0.495, 0.490** — a slow easing, justified by North Kivu's falling share
(whose *cumulative* 67% is inflated by retrospective death additions, its incident ratio being
≈0.5) and by Ituri's improved contact follow-up (88.8%), and capped from below by Haut-Uélé's
rising share with 1 of 13 laboratories.

New deaths: 750 × 0.505 = **379**; 585 × 0.500 = **293**; 575 × 0.495 = **285**;
555 × 0.490 = **272**. Cumulative **2 295, 2 588, 2 873, 3 145**; cumulative CFR
**46.3 → 46.7 → 47.0 → 47.1%** — a decelerating continuation of the observed 44.1 → 44.9 → 45.5%
rise, which is arithmetically forced because the weekly ratio (≈0.50) sits above the cumulative CFR
(0.455) and therefore drags it upward.

### 3.6 Intervals

Bands are placed on the cumulative **increment**, so every cumulative quantile is ≥ the anchor and
monotone in horizon. They are marginally narrower than the prior round's at +1 (the prior round's
50% band contained the outturn and the anchor week now reconciles cleanly across INSP, Africa CDC
and WHO) but wider than the prior round's from +2 onward, because directional uncertainty at a
flat Rt ≈ 1 is maximal and `unreported_this_week` = 0.615 (§7) means the anchor week itself will be
revised upward.

Increment multipliers — 90%: [0.66, 1.45], [0.58, 1.58], [0.51, 1.70], [0.45, 1.83];
50%: [0.87, 1.14], [0.82, 1.20], [0.78, 1.25], [0.74, 1.30].
Worked example at +4, where the median increment is 2 465 cases:
lo90 = 4 209 + 0.45 × 2 465 = 4 209 + 1 109 = **5 318**; lo50 = 4 209 + 0.74 × 2 465 = **6 033**;
hi50 = 4 209 + 1.30 × 2 465 = **7 414**; hi90 = 4 209 + 1.83 × 2 465 = **8 720**.

Weekly-new legs compound week-on-week ratio uncertainty (observed clean ratios 0.95, 1.06, 1.23,
1.36, plus the reported-basis extremes 1.82 and 0.64 produced by the July backfill), giving +4
weekly new cases **211–999**: a genuine sustained decline sits inside the lower 90% leg and a
Haut-Uélé/Ituri-driven rebound inside the upper.
Death bands combine the case bands with a weekly death:case range of 0.35–0.63 and are widened
relative to cases for the +22 retrospective-death event of 6 August. Implied cumulative CFR at
matching quantile pairs at +4: lo90 2 432/5 318 = **45.7%**, lo50 46.4%, median 47.1%, hi50 48.1%,
hi90 4 227/8 720 = **48.5%** — in band at every horizon, bracketing the observed 45.5% and well
inside the 40–58% envelope the outbreak has shown.

## 4. Turning points (`forecasts/all/turning_points/2026-08-11.csv`)

**Operational classification** (endpoint of +k, not the extreme touched), on weekly reported new
confirmed cases W(+k) against the current W(0) = **570** (the week-32 nowcast):
* `reacceleration`: W(+k) > 1.25 × W(0) = **713** and rising at the endpoint.
* `continued_trend`: W(+k) ∈ [0.95, 1.25] × W(0) = **[542, 713]** with the established high-level
  sustained-transmission regime still running at the endpoint.
* `plateau`: W(+k) ∈ [0.85, 1.25] × W(0) = **[485, 713]** with growth stopped / turned over at the
  endpoint and no sustained decline — where up-then-down paths land.
* `peak_decline`: W(+k) < 0.85 × W(0) = **485** with the decline sustained over the final ≥ 2 weeks.

Current regime read: **growth has resumed slightly**. Rt proxy 1.01–1.16; WHO "expansion phase";
INSP "sustained transmission with a high level of viral circulation" plus explicit geographic
diffusion to 53 health zones; Haut-Uélé doubling; alert investigation 68.8% on 7 August. Against
that, North Kivu has passed its own peak, isolation load is at its lowest since early July, and
contact follow-up has recovered to 83.4%. So mass concentrates on `continued_trend` near-term and
migrates toward `peak_decline` with horizon — the mirror image of the prior round.

Artifact vs real turn: the +22 retrospective death addition of 6 August does **not** raise
`reacceleration` (it is a database event); symmetrically the 42-case day of 6 August is **not** read
as a turn, because the 5-day mean is 81.4 and the two adjacent days are 67 and 89.

Quantitative tie to §3.6 — the two files were fitted against each other by reading probabilities off
the weekly-new quantile legs and then discounting for the "sustained"/"rising at the endpoint"
qualifiers:
* P(W(+4) < 485): +4 legs (0.05, 211), (0.25, 383), (0.50, 555) ⇒ 0.25 + 0.25 × (485−383)/(555−383)
  = **0.398**; discounted to **0.32** for the two-week-sustained requirement = peak_decline at +4 ✓.
* P(W(+3) < 485): legs (0.05, 259), (0.25, 426), (0.50, 575) ⇒ **0.349** → **0.26** ✓.
* P(W(+2) < 485): legs (0.05, 310), (0.25, 462), (0.50, 585) ⇒ **0.297** → **0.18** ✓.
* P(W(+1) < 485): threshold scaled to the 9-day leg, 485 × 9/7 = 624; legs (0.05, 480), (0.25, 645)
  ⇒ **0.225** → **0.11**, because a single low week cannot be a *sustained* decline ✓.
* P(W(+1) > 713 weekly ⇔ 917 over 9 days): legs (0.50, 750), (0.75, 863), (0.95, 1 065) ⇒ **0.197**
  → **0.15** after the rising-at-endpoint requirement ✓.
* P(W(+4) > 713): legs (0.50, 555), (0.75, 733), (0.95, 999) ⇒ **0.278** → **0.21** ✓.

DRC cases: continued_trend 0.44 / 0.36 / 0.30 / 0.25; plateau 0.30 / 0.28 / 0.24 / 0.22;
peak_decline 0.11 / 0.18 / 0.26 / 0.32; reacceleration 0.15 / 0.18 / 0.20 / 0.21 (each set sums to
1.00; any_substantial_change 0.56 / 0.64 / 0.70 / 0.75).

DRC deaths lag cases (onset-to-death interval, plus the demonstrated retrospective death
harmonisation), so every death `any_substantial_change` is set strictly below the case value at the
same horizon: 0.50 / 0.58 / 0.65 / 0.70 versus 0.56 / 0.64 / 0.70 / 0.75. Allocation: continued_trend
0.50 / 0.42 / 0.35 / 0.30; plateau 0.28 / 0.29 / 0.28 / 0.26; peak_decline 0.09 / 0.14 / 0.20 / 0.26;
reacceleration 0.13 / 0.15 / 0.17 / 0.18. All values interior; the series are point-in-time and are
not required to be monotone (continued_trend falls, peak_decline and reacceleration rise).

Uganda has no rows: with the outbreak declared over and zero contacts under follow-up there is no
regime to change; its re-introduction hazard lives entirely in §5.

## 5. Spillover (`forecasts/all/spread/2026-08-11.csv`)

`source_countries = DRC`. Ten neighbours + `ANY_NEIGHBOUR`. Terminal (+4) importation probabilities
and their drivers, all in-repo:

* **Uganda 0.290** (prior round 0.280). Realized precedent: 20 confirmed cases, 15 imported, most
  recently a DRC–Uganda truck driver symptomatic 15 June, entering 19 June, isolated 20 June. WHO
  (data 2 Aug) states Uganda "remains at high risk of reintroduction because of the ongoing outbreak
  in the neighbouring Democratic Republic of the Congo, transmission continuing along cross-border
  mobility corridors". The corridor is **more** active than last round: **Aru's last confirmed case
  moved from 22 July to 5 August**, Beni to 5 August, Katwa to 5 August, Butembo to 4 August,
  Tchomia to 3 August (Mahagi 27 July and Ariwara 20 July are the only two that have gone quiet).
  Base rate: 0 events in the 7 weeks since 21 June ⇒ Jeffreys posterior weekly hazard 0.5/7.5 =
  0.067 ⇒ 1 − 0.933⁴ = **0.242**; lifted for the larger (4 209 vs 3 802) and no-longer-declining DRC
  epidemic and for Aru/Beni reactivation, trimmed for hardened controls (32 points of entry, mobile
  laboratories at Bwera and Arua under 24 h, the joint Kasenyi cross-border laboratory) ⇒ **0.290**.
  P(local | imported) ≈ **0.40** (5 local followed 15 imports, but 831/831 contacts completed
  follow-up) ⇒ local 0.116.
* **South Sudan 0.170** (prior 0.150). Haut-Uélé, which borders it, roughly doubled its weekly
  incidence (≈20 → ≈41), reached a sixth of 13 health zones with **Gombari** on 5 August, still has
  **1 of 13** planned laboratories operating, ran contact follow-up at **50.1%** on 6–7 August and
  saw a burial refused with the body removed by the family at Isiro on 7 August. Offsets: Priority
  1B, a completed repeat readiness assessment with significant improvement (19 July), and WHO's
  2 August note that regional deployments now include South Sudan.
* **Rwanda 0.070** (prior 0.075). Borders North Kivu, but North Kivu has passed its peak (101 → ≈77)
  and the Rwanda-adjacent Goma zone ended (last case 25 May); Rwanda joined the countries with a
  completed repeat readiness assessment on 2 August.
* **Central African Republic 0.055** (prior 0.048). Raised because **Bas-Uele**, which borders CAR,
  is now generating suspected cases: Tshopo's laboratory "received and unpacked 12 samples from
  suspected cases coming from Bas-Uele" on 3 August and continued to receive them on 6 August, while
  Bas-Uele has no confirmation capacity of its own; the joint INSP/COUSP–WHO preparedness mission to
  Buta shows the authorities treat the corridor as at risk. Regional deployment ongoing in CAR.
* **Burundi 0.040** (prior 0.042). Adjacent South Kivu is `ended` (3 positives of 300 samples =
  1.0%), but WHO records an imported confirmed death from Tshopo generating new contacts there, so
  the reduction is minimal.
* **Republic of the Congo 0.032** (prior 0.028). Raised on the Tshopo/Kisangani riverine-urban hub:
  Tshopo went from 5 to **6 of 23** health zones with **Bafwasende** on 5 August, and INSP treats
  the province as an epidemic zone for its strategic position and large-scale-spread risk. Still
  small: Tshopo's cumulative testing stood at 7 positives of 51 tests and it transmitted no data at
  all on 7 August.
* **Kenya 0.026** (prior 0.028). No DRC land border; exposure via the Mombasa–Kampala corridor and
  air travel, and Uganda is case-free; Kenya completed a repeat readiness assessment on 2 August.
* **Tanzania 0.019, Zambia 0.012, Angola 0.010.** No affected zone adjacent; all three have
  completed repeat readiness assessments showing improvement.

Hazards are accumulated with weights **0.28 / 0.52 / 0.76 / 1.00**, i.e. days elapsed from the
anchor (9/16/23/30 → 0.30/0.53/0.77/1.00) shaded slightly down at +1 and +2 because the
border-adjacent components (Haut-Uélé, Aru/Beni) are growing rather than constant.

`ANY_NEIGHBOUR = 1 − Π(1 − pᵢ)`: imported **0.187 / 0.327 / 0.446 / 0.550**
(Σpᵢ = 0.202 / 0.377 / 0.549 / 0.724; max pᵢ = 0.081 / 0.151 / 0.220 / 0.290 — the bound
max ≤ ANY ≤ Σ holds at every horizon); local **0.075 / 0.136 / 0.194 / 0.250**
(Σpᵢ = 0.077 / 0.144 / 0.210 / 0.277). Every series is non-decreasing, local ≤ imported for each
neighbour and for the aggregate, and all probabilities are interior. Readiness-based dampening is
evidence-based (Priority 1A/1B/2 tiers, 58% average readiness score, named repeat assessments,
named regional deployments); the assumed *sensitivity of neighbour detection*, which sets the
local:imported ratio at 0.40 for Uganda and 0.37 elsewhere, is flagged as a **structural prior**.

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-08-11.csv`)

Signals triangulated for DRC at 2026-08-07:
1. **Observed-vs-plausible CFR.** Reported 1 916/4 209 = **45.5%**; Africa CDC's provincial spread on
   7 August runs 33.3% (South Kivu) to **67.0%** (North Kivu), with Ituri — the best-ascertained
   province (most decentralised laboratories, most ETC beds, 88.8% contact follow-up) — at 41.7% on
   2 August. Taking a true CFR of ≈36% and death ascertainment 0.70: true deaths = 1 916/0.70 =
   2 737, true cases = 2 737/0.36 = 7 603, case reporting rate = 4 209/7 603 = **0.554**. At
   0.72/37% the same arithmetic gives 0.585; at 0.68/35% it gives 0.523. Central ≈ **0.55**.
2. **Detection route.** Only 32.4% of confirmed cases were ever found through contact follow-up (WHO,
   5 July). National contact follow-up 78.4% (3 Aug) → 75.3% (4 Aug) → 77.7% → 83.7% → **83.4%**
   (7 Aug), still short of the 95% threshold, with Haut-Uélé at **50.1%** and North Kivu 77.1%.
   Whole health zones with cumulative cases carry **no contacts listed at all** (Bambu, Damas,
   Kambala, Kilo, Lolwa on 4 August).
3. **Alert-side ascertainment is deteriorating.** 24-h alert investigation 82.3% (3 Aug), 71.2%/65.6%
   (4 Aug), 90.3% (5 Aug), 93.8% (6 Aug) but INSP's own challenge for 6 August cites a **27.8%**
   investigation rate "compromising early detection and the interruption of transmission chains",
   and on 7 August only **305 of 443 (68.8%)** validated suspected cases were investigated across
   the four provinces that reported. Ituri, the epicentre, ran 61.9% (3 Aug) and **49.0%** (4 Aug).
4. **Testing saturation and blind spots.** National positivity 27.3% on 7 August (89 of 326); Ituri
   20.8–36.8% on 200–300 samples/day; Haut-Uélé has **1 of 13** planned laboratories; **Tshopo
   transmitted no laboratory data at all on 7 August** and no alert table either; North Kivu's
   reporting completeness was 25 of 34 health zones (73.5%); proximity laboratories are still
   missing at Rwampara, Fataki, Bambu-mine, Boga and Mambasa, with INSP's own stated impact "long
   confirmation delays and undetected transmission".
5. **Ascertainment at death.** 30 of 44 (66.7%), 37 of 52 (71.2%) and 33 of 49 (67.3%) confirmed
   deaths on 3, 4 and 5 August were **community deaths confirmed by post-mortem swab**; community
   deaths were 35.3%, 28.0% and 20.1% of all validated suspects on 3, 5 and 7 August. Deaths are
   frequently the detection event, which is why death ascertainment exceeds case ascertainment.
6. **Measured backlog.** +22 retrospective deaths on 6 August against 15 notified; a −2 North Kivu
   correction on 4 August; Bas-Uele's suspects still awaiting confirmation in Tshopo.
7. **Access/refusal/security.** Burial refusal and removal of a body by the family at Isiro (7 Aug);
   a patient absconding from the Tshopo treatment centre (5 Aug); the **Mukulia point of control
   assaulted by provincial deputies** and the Vulindi post's equipment removed (7 Aug), listed by
   INSP among the causes of insufficient point-of-entry functionality and restricted access.

⇒ **DRC cases reporting_rate 0.550** (50% 0.465–0.635; 90% 0.345–0.760) ⇒ underreporting_rate
**0.450** and factor **1.82** (1.57–2.15; 1.32–2.90). This is a small *worsening* on the prior
round's 0.565, driven by signals 3 and 4 (alert investigation 92.0% on 2 August → 68.8% on
7 August; Tshopo and Haut-Uélé slides missing) and only partly offset by the recovery of contact
follow-up to 83.4%.
**DRC deaths reporting_rate 0.690** (0.600–0.770; 0.470–0.870) ⇒ **0.310** and factor **1.45**
(1.30–1.67; 1.15–2.13) — better than cases because deaths are frequently the detection event and are
actively swabbed post mortem, but capped well below 1 by signals 5 and 6.

Implied true CFR = (1 916/0.690)/(4 209/0.550) = 2 777/7 653 = **36.3%** against the reported 45.5%;
the case-vs-death ascertainment gap accounts for the 9.2-point excess, and it is the same gap that
generates the 46.3 → 47.1% reported-CFR path of §3.5.

Uganda has no rows (no active transmission), so the "Uganda ≤ DRC" constraint is vacuous. Had it
applied, Uganda's reporting rate would have been ≈0.90 — far above DRC's — since Uganda tested
2 482 persons for 20 cases (0.81% positivity) and completed 831/831 contact follow-ups.

## 7. Late reporting for the 2026-08-09 cohort (`forecasts/all/future_underreporting/2026-08-11.csv`)

Right-truncation for epidemiological week 32 (3–9 August) as seen on 11 August is **much larger than
last round's**, and for a structural reason: the repo's newest INSP report is N°085 for the
reporting day of **7 August**, so **two of the week's seven days (8 and 9 August) are entirely
missing**. At the observed 81.4 cases/day and 41.8 deaths/day those two days are worth ≈163 cases
and ≈84 deaths. What is outstanding:
* the two missing report days (the dominant term, ≈2/7 = 28.6% of the week at face value);
* the **WHO weekly consolidation for the week ending 9 August is absent** (latest AfroWHO weekly =
  2 August), and WHO consolidations have previously reallocated cases (77 on 5 July);
* explicitly pending items on 7 August: **Tshopo transmitted no alert data and no laboratory data at
  all**; Haut-Uélé presented no alert table on 5 August; North Kivu's laboratory reporting is listed
  by INSP as incomplete; Bas-Uele's 12 referred samples were still unreturned;
* the standing confirmation pipeline: 1 of 13 Haut-Uélé laboratories operational, proximity
  laboratories still missing at Rwampara, Fataki, Bambu-mine, Boga and Mambasa;
* the demonstrated habit of episodic retrospective additions, heavier on deaths (+22 on 6 August
  against 15 notified; +174 deaths vs +272 cases on 22 July, i.e. +16.8% vs +10.7%).

⇒ visible share of the week's *eventual reported* total ≈ **0.70 for cases** (5/7 = 0.714 trimmed
for episodic later additions) and ≈ **0.66 for deaths** (same truncation plus the heavier
retrospective death tail).

**Cases.** Eventual reported share of truth = 0.550 (§6) ⇒ visible now = 0.70 × 0.550 = 0.385 ⇒
`unreported_this_week` = **0.615**. Recoverable within four weeks = 0.550 − 0.385 = 0.165, arriving
front-loaded because the two missing daily reports are mechanical catch-up rather than laboratory
delay: **0.115 / 0.030 / 0.012 / 0.005** (Σ = 0.162). Residual 0.500 / 0.470 / 0.458 / **0.453**,
against the permanent 0.450 of §6 — the 0.003 gap is backfill expected after +4.
Identity: 0.115 + 0.030 + 0.012 + 0.005 + 0.453 = 0.615 ✓.

**Deaths.** Eventual reported share = 0.690 ⇒ visible now = 0.66 × 0.690 = 0.455 ⇒
`unreported_this_week` = **0.545**. Recoverable = 0.235: **0.150 / 0.050 / 0.022 / 0.010**
(Σ = 0.232); residual 0.395 / 0.345 / 0.323 / **0.313** against the permanent 0.310 ✓.
Identity: 0.150 + 0.050 + 0.022 + 0.010 + 0.313 = 0.545 ✓.

`still_unreported_fraction` legs are built by subtracting the same median backfill path from each
leg of `unreported_this_week`, so every leg is non-increasing and the ordering
lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 is preserved at every horizon; all fractions lie in [0, 1] and
the bands are wide (cases `unreported_this_week` 90% 0.425–0.775).

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The medians are flat with a slight upward tilt (weekly-equivalent
   ratios 1.02, 1.03, 1.01, 0.97 against the current 570), so `continued_trend` is **modal at +1 and
   +2** (0.44, 0.36) and `peak_decline` is small near-term (0.11) and grows only with horizon
   (0.32 at +4). The link is quantitative, not narrative: peak_decline was read off the weekly-new
   lower legs (P(W(+4) < 485) ≈ 0.40, discounted to 0.32) and reacceleration off the upper legs
   (P(W(+1) > 917 over 9 days) ≈ 0.20, discounted to 0.15). **Changed:** the first draft carried the
   prior round's declining path and its peak_decline-heavy regime split; both were reversed once
   week 32 was reconstructed (570 vs 540) and the three prior-round decline signals were shown not to
   have continued (positivity flat at 21–27%, Ituri's share back to 80–86%, WHO explicitly
   "expansion phase"). Because the direction flipped, the +2..+4 intervals were **widened** rather
   than narrowed even though the anchor week now reconciles cleanly.
2. **Numbers ↔ underreporting.** A 90% reporting-rate band of 0.345–0.760 (factor 1.32–2.90) is why
   the numbers' 90% intervals are wide and right-skewed (+4 cumulative cases 5 318–8 720): the same
   surveillance instability that hides cases also moves the reported series. The forecast CFR path
   (46.3 → 47.1% cumulative, 0.49–0.505 weekly) is the direct reported-CFR consequence of the
   0.550 case / 0.690 death reporting-rate pair, whose implied true CFR is 36.3%; a flat-45.5% CFR
   path would contradict that pair. **Changed:** the case reporting rate was first drafted unchanged
   at 0.565; it was cut to 0.550 after the alert-investigation series (92.0% on 2 Aug → 68.8% on
   7 Aug) and the Tshopo/Haut-Uélé reporting gaps were assembled, and the numbers' intervals were
   widened to match.
3. **Late reporting ↔ underreporting.** `still_unreported_+4` (cases 0.453, deaths 0.313) sits just
   above the permanent `underreporting_rate` (0.450, 0.310) — same order and ≥, as instructed. The
   recoverable backfill (0.165 cases, 0.235 deaths) is counted once, as delay, never as permanent
   undercount; the residual is constructed to converge on §6 by design. The step up from last
   round's 0.520 to 0.615 for cases is **entirely** the two missing report days, not a change in the
   permanent undercount, which moved only 0.435 → 0.450.
4. **Late reporting ↔ numbers.** `unreported_this_week` = 0.615 for cases is why the +1 leg is built
   explicitly as *(residual of week 32) + (week 33)* = 163 + 585 rather than as a single opaque
   nine-day number: the 8–9 August gap is modelled, not ignored. It is also why the recent 42-case
   day (6 August) is read cautiously rather than as a turn, why the backfill allowance is retained at
   +10/week despite week 32 showing none, and why the near-term intervals stay wide (+1 weekly new
   480–1 065).
5. **Spillover ↔ the rest.** Same affected set, same anchor, same hotspot reads. The deliverables
   agree on *where* the epidemic is moving: Ituri stable-to-up, North Kivu past its peak, Haut-Uélé
   establishing, Tshopo extending along the Nia-Nia axis — so Uganda (Aru now active to 5 August,
   Beni/Katwa/Butembo/Tchomia all active) and South Sudan (Haut-Uélé ≈20 → ≈41 cases/week, 1 of 13
   laboratories, 50.1% contact follow-up) are lifted, CAR is lifted on the Bas-Uele referrals,
   Republic of the Congo on Bafwasende, while Rwanda is trimmed because North Kivu has turned over
   and Burundi held down by South Kivu's `ended` status. Because the national numbers are no longer
   declining, the hazard weights were changed from the prior round's linear 0.25/0.50/0.75/1.00 to
   the elapsed-days-with-slight-back-loading 0.28/0.52/0.76/1.00.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a
   neighbour, so its re-introduction risk is counted exactly once.
7. **Anchor-date reconciliation propagated everywhere.** `anchor_date` = 2026-08-07 and
   `days_from_anchor` = 9/16/23/30 appear identically in `numbers`, `turning_points` and `spread`;
   `underreporting` and `future_underreporting` carry the same `anchor_date` without horizons.

## 9. Self-check

* Row counts: numbers **16** (16/country, one country); turning_points **40** (40/country);
  spread **88** (8 × 10 neighbours + 8 ANY_NEIGHBOUR); underreporting **6** (6/country);
  future_underreporting **18** (18/country).
* Headers byte-identical to the prior round's for all five targets.
* Interval ordering lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 verified in all four interval files.
* Numbers: cumulative = anchor + running Σ new (4 209 + 750 + 585 + 575 + 555 = 6 674;
  1 916 + 379 + 293 + 285 + 272 = 3 145); every cumulative quantile ≥ the anchor and monotone in
  horizon; all values non-negative integers; implied cumulative CFR 45.7–48.5% at matching quantile
  pairs, bracketing the observed 45.5%.
* Turning points: {continued_trend, plateau, peak_decline, reacceleration} sums to 1.00 at all eight
  country-metric-horizon cells; any_substantial_change = 1 − continued_trend exactly; death change
  < case change at every horizon (0.50<0.56, 0.58<0.64, 0.65<0.70, 0.70<0.75); no 0.00 or 1.00.
* Spillover: non-decreasing across +1..+4 for all 22 series; local ≤ imported for every neighbour and
  for ANY_NEIGHBOUR; max pᵢ ≤ ANY ≤ Σ pᵢ at all four horizons for both events
  (e.g. +4 imported: 0.290 ≤ 0.550 ≤ 0.724); all probabilities interior.
* Underreporting: underreporting_rate = 1 − reporting_rate and factor = 1/reporting_rate at every
  quantile with legs correctly mirrored (1/0.760 = 1.32 is the *lo90* of the factor;
  1/0.345 = 2.90 the *hi90*).
* Late reporting: unreported_this_week = Σ late_report_+k + still_unreported_+4 exactly for both
  metrics; still_unreported non-increasing in every quantile leg; all fractions in [0, 1].
* Shared-frame columns identical across every CSV that carries them: forecast_date 2026-08-11,
  anchor_date 2026-08-07, days_from_anchor 9/16/23/30, horizon_date 2026-08-16/23/30 and 2026-09-06,
  current_week_ending 2026-08-09.
* Every figure above traces to one of the files listed in §1; no external or remembered numbers.
