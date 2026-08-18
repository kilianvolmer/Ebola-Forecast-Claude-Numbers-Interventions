# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC; Uganda closed but retained)

**forecast_date:** 2026-08-18 (Tuesday; from the run context, no clock available)
**Output CSV:** `forecasts/numbers/2026-08-18.csv` (first run for this date — no `_v*` suffix)
**Prior companions:** `reasoning/2026-08-11_numbers-forecast.md` + `forecasts/numbers/2026-08-11.csv`, and the 2026-08-04 / 2026-07-28 rounds. Used as priors and scored in §8, not copied. Schema, column names and row structure are identical to all three prior rounds.

Basis: **reported laboratory-confirmed** cases and confirmed deaths (the INSP / WHO / Africa CDC headline series). Suspected and probable cases are excluded. This forecasts *reported counts* only — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline change from the prior round: the three-week plateau has broken upward.** The trailing 7-day confirmed-case total rose monotonically from 546 (window ending 08-08) to 651 (window ending 08-15); a sixth province (Bas Uélé) and two more health zones were added; Ituri's test positivity climbed to 30.9%. I replace the prior round's plateau-with-mild-decline median with a **damped-growth** median, and raise the marginal CFR from 0.50 to ~0.54.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected series, 2026-05-14 → last row `DRC,2026-08-15,4945,2325,1040` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance and, decisively, the extraction faults: `insp_fallback` for **2026-08-15** → SitRep **N°093** (`insp.cd/sitrep-n093-mvebdb-15-08-2026/`); `insp_gap_fallbacks` for 08-12 (N°090), 08-13 (N°091), 08-14 (N°092) which carry **swapped deaths/recovered values** (§4.1), plus the still-uncorrected 08-05 (N°083) and 08-06 (N°084) failures |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 678, through reporting day **2026-08-15**, SitRep N°093); Ituri (l. 1356); North Kivu (l. 4220); Haut-Uélé (l. 11396); Tshopo (l. 11738, 13253); **Bas Uélé (l. 13190-13198, the new sixth province)**; South Kivu (l. 6463); Uganda (l. 3049-3057); Aru zone record (l. 7007) |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo: INSP reports for **2026-08-08 … 2026-08-15** (screened 08-14 → 08-17); Africa CDC files named through 2026-08-09, with brief **No. 85 (reporting day 2026-08-10)** reaching the corpus via the mis-named `2026-07-10_bundibugyo_sitrep.pdf` entry (`spread_summary.json` DRC `report_history`, `date_report` 2026-08-10); newest AfroWHO still **2026-08-02** (no WHO weekly SR13 in repo) |
| `data/npi-summaries/npi_summary.json` | Laboratory volume and positivity (l. 2251); alerts (l. 523); contact follow-up (l. 1175); safe burials (l. 1728, 9640); case-management capacity (l. 3855); points of entry (l. 4901); decontamination / IPC rings (l. 5790, 9327); community feedback (l. 6120, 10559); strikes and non-payment (l. 12190); Tshopo IPC (l. 12406) — all through 15 August 2026 |
| `data/pharma-summaries/pharma_summary.json` | Ituri bed capacity and occupancy (l. 852, 1490); CTE saturation at Rwampara / Nizi / Bambu / ISTM / Kigonze / Nyankunde / Rwankole (l. 2762, 3192, 3754, 4060, 4162); Haut-Uélé capacity exceeded, no standard CTE (l. 3958); PARTNERS / EBO-PEP trial scale (l. 2549, 3671, 3857); Tshopo experimental PEP (l. 4769) |
| `data/context-summaries/context_summary.json` | Reconciliation problems (l. 3847); contact follow-up (l. 4441); occupancy and saturation (l. 10508); health-worker infections (l. 482); absconding (l. 7930, 17375); strikes and non-payment (l. 12426); community obstruction (l. 14907); community-death share (l. 18822); Haut-Uélé surveillance weakness (l. 19275); South Kivu quiescence (l. 17903) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` + `..._numerical_values.csv` + `..._metadata.json` | Uganda series ends **2026-07-28**; dashboard `as_of` 2026-07-28, **"Updated 21 days ago"**; 20 confirmed cases, 2 deaths, 18 recoveries, 0 admissions, **0 contacts under follow-up**, 831 contacts listed / 821 completed 21 d, 2,482 tested, 5,465 travellers screened |

Latest authoritative report in repo: **INSP SitRep N°093, reporting day 2026-08-15**. Latest Africa CDC brief: **No. 85, reporting date 2026-08-10**. Latest WHO AFRO weekly remains external situation report **12**, data as of **2026-08-02** — i.e. the WHO weekly is now 13 days stale and there is **no WHO validation of the acceleration described below**. That widens my intervals (§7).

## 2. Reporting-week convention (re-verified)

2026-01-01 is a Thursday (2024-01-01 Mon; +2 for leap 2024 → Wed 2025; +1 → Thu 2026). Day-of-year for 2026-08-16 = 31+28+31+30+31+30+31+16 = 228; (228−1) mod 7 = 227 mod 7 = 3; Thu+3 = **Sunday**. WHO AFRO data-as-of dates run 05-18, 05-24, 05-31, …, 07-26, 08-02 — a strict Sunday ladder. Confirmed, unchanged from all three prior rounds. So 2026-08-15 is a **Saturday** and 2026-08-18 a **Tuesday** (matching the run context's Tuesday round dates).

Next four Sunday week-endings **on/after** forecast_date 2026-08-18: **2026-08-23 (+1), 2026-08-30 (+2), 2026-09-06 (+3), 2026-09-13 (+4)**. Checks: doy(08-23) = 235, 234 mod 7 = 3 → Sunday ✓; doy(09-13) = 256, 255 mod 7 = 3 → Sunday ✓. Note 2026-08-16 falls *before* the round date and is therefore not a horizon; it enters the +1 increment instead.

`days_from_anchor`: DRC 8 / 15 / 22 / 29; Uganda 26 / 33 / 40 / 47. Horizon +0 = `anchor_date`, so cumulative = anchor + running sum of the "new" medians (verified in §7). The DRC `+1` "new" row is therefore an **8-day** increment (08-16 → 08-23), not a 7-day one; `+2`…`+4` are clean 7-day weeks. Prior rounds used the same convention (8-day +1 on 07-28, 12-day Uganda +1 on 08-04, 9-day +1 on 08-11).

## 3. Anchors

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-08-15** | **4,945** | **2,325** | INSP SitRep N°093, reporting day 15 August 2026, via `spread_summary.json` l. 678; value also in `DRC_numerical_data_daily.csv` row 2026-08-15 and in `..._metadata.json` `insp_fallback` |
| Uganda | **2026-07-28** | **20** | **2** | `numerical_data_uganda_numerical_values.csv` row 2026-07-28 (MoH dashboard as-of date); re-confirmed by Africa CDC brief No. 83 (08-08 continental total 4,314 = DRC 4,294 + Uganda 20; deaths 1,962 = 1,960 + 2) |

**The prior round's date arbitration is now vindicated.** Last round I over-rode the CSV's `2026-08-08` label on the value 4,209 and assigned it to reporting day **08-07** (SitRep N°085). This round's spread summary confirms it explicitly: N°085 = 08-07 = 4,209/1,916 and **N°086 = 08-08 = 4,294/1,960**. The CSV therefore has no 08-07 row, mislabels 4,209 as 08-08, and omits 4,294 entirely; from 08-09 onward its date labels match the sitrep reporting days exactly (N°087→08-09, N°088→08-10, N°089→08-11, N°090→08-12, N°091→08-13, N°092→08-14, N°093→08-15, each cross-checked against `insp_gap_fallbacks`). **All arithmetic below uses the PDF-derived series, not the raw CSV.**

**Provincial reconciliation of the DRC anchor** (all from `spread_summary.json`, reporting day 2026-08-15):
Cases: Ituri 4,194 + North Kivu 596 + Haut-Uélé 138 + Tshopo 13 + South Kivu 3 + Bas Uélé 1 = **4,945** ✓ exact.
Anchor CFR: 2,325 / 4,945 = **47.02%** — matches the 47.0% printed by INSP ✓.
(One residual ±1: `context_summary.json` l. 19592 has Tshopo's "eleventh confirmed case" on 13 August, which with the 15 August case gives 12, against 13 by national subtraction. Immaterial to a national weekly total.)

**Scope.** DRC is the only country with active transmission — six affected provinces, last confirmed case 2026-08-15, and INSP's own report of 08-15 states a geographic extent of 55 of 151 health zones. Uganda's MoH declared its outbreak over on 2026-07-28; `spread_summary.json` records Uganda `"status": "ended"`, last confirmed case 2026-06-21, and "any later confirmed case in the country would constitute a re-introduction". I nevertheless keep Uganda in the CSV with a **median of zero and cumulative frozen at 20 / 2**, for continuity with the three prior rounds and because the honest quantity there is now a **re-introduction hazard**, which WHO rates high (§7). The medevacked aid worker in Europe (12 July) stays excluded as a recovered medevac-only case with no local transmission.

## 4. Reporting artefacts identified and how they were handled

1. **The pipeline mislabelled three days' deaths.** `DRC_numerical_data_daily.csv` rows 08-12/13/14 read deaths = 634 / 749 / 777 and recovered = 2,184 / 2,214 / 2,272; `insp_gap_fallbacks` for N°090/091/092 confirm the same assignment. This is a **column swap**: deaths must be monotone between 2,128 (08-11) and 2,325 (08-15), and 2,184/2,214/2,272 fit exactly, while 634/749/777 fit neither deaths nor recoveries (which were 918 on 08-11 and 1,040 on 08-15). The spread summary's readings of N°090 ("2,184 confirmed deaths"), N°091 ("2,214") and N°092 ("2,272") settle it. **I take 2,184 / 2,214 / 2,272 as the deaths and treat recoveries as unknown for those three days.** Anyone using the CSV columns as labelled would compute a 1,494-death fall and a 1,266-recovery jump.
2. **The 08-05 / 08-06 corruption is still in the file** (blank row and the impossible `5, 53, 3, 4, 2`). Rebuilt from `spread_summary.json`: 08-05 4,053/1,850 (N°083), 08-06 4,120/1,887 (N°084).
3. **No large retrospective dump this period — but testing volume rose.** National samples analysed: 326 (08-07), 400, 405, 376, **516 (08-11)**. The record 118-case day of 08-11 came with the highest sample count of the outbreak, so *part* of that spike is ascertainment, not incidence. Against that, Ituri positivity rose while volume fell: 210/53 = 25.2% (08-02), 297/70 = 23.6% (08-05), 202/42 = 20.8% (08-06), 249/80 (08-12), **336/93 = 27.7% (08-14)**, **288/89 = 30.9% (08-15)**. Rising positivity on flat-to-lower volume is a genuine-incidence signal, so I treat the week's rise as mostly real and put the "it was mostly testing" scenario in the lower half of the band.
4. **Small corrections continue.** Haut-Uélé's cumulative was harmonised with the provincial team on 08-12 (`spread_summary.json` l. 11396). On 08-15 INSP records that one Makiso-Kisangani case of 14 August had been omitted from N°092, so the national cumulative rises by **102 while 101 new cases are reported** (`context_summary.json` l. 3847). Reported-new vs cumulative-difference also diverge by 1 on 08-11 (118 vs 117) and 08-12 (100 vs 99), and by 3 on 08-12 deaths (53 vs 56). **I use cumulative differences throughout** — they are what a cumulative forecast is scored against.
5. **130 Ituri treatment-centre deaths remain "to be allocated" by health zone** on 08-15 (`context_summary.json` l. 3847). They are inside the national total, so they do not bias my national arithmetic, but they cap the credibility of any provincial death split.
6. **Right-truncation.** Two days (08-16, 08-17) are unobserved at the round date, and Sunday 08-16 completes the week ending 08-16. I estimate that day rather than assume it away (§5.4).
7. **Weekend dip persists but is noisy.** Recent Sundays 07-26 62, 08-02 54, 08-09 87 — a 0.67–1.06 spread against the preceding Monday-Saturday daily mean. The observed 08-10…08-15 window is Monday-Saturday, i.e. the *high* six days, so naïve ×7/6 scaling would overstate the week.
8. **Positive re-samplings are still excluded from "new confirmed cases"**: Ituri returned 21 re-samples on 08-11, 13 on 08-12, 16 on 08-13 and 8 on 08-14. Using positives instead of new confirmations would inflate the trend by roughly 10-25%.

## 5. DRC — case dynamics (arithmetic)

### 5.1 The daily series since the last anchor (PDF-derived, cumulative differences)

| day | SitRep | cum. cases | new | cum. deaths | new |
|---|---|---|---|---|---|
| 08-07 | N°085 | 4,209 | +89 | 1,916 | +29 |
| 08-08 | N°086 | 4,294 | +85 | 1,960 | +44 |
| 08-09 | N°087 | 4,381 | +87 | 2,011 | +51 |
| 08-10 | N°088 | 4,449 | +68 | 2,061 | +50 |
| 08-11 | N°089 | 4,566 | **+117** | 2,128 | +67 |
| 08-12 | N°090 | 4,665 | +99 | 2,184 | +56 |
| 08-13 | N°091 | 4,727 | +62 | 2,214 | +30 |
| 08-14 | N°092 | 4,843 | +116 | 2,272 | +58 |
| 08-15 | N°093 | 4,945 | +102 | 2,325 | +53 |

Sum 08-10…08-15 = 68+117+99+62+116+102 = **564** = 4,945 − 4,381 ✓. Deaths 50+67+56+30+58+53 = **314** = 2,325 − 2,011 ✓.

### 5.2 Weekly (Sunday-ending) national confirmed cases

| week ending | cum. cases | weekly new (raw) | de-dumped | ratio vs prev. |
|---|---|---|---|---|
| 07-05 | 1,624 | 317 | 317 | 1.224 |
| 07-12 | 1,963 | 339 | 339 | 1.069 |
| 07-19 | 2,423 | 460 | 460 | 1.357 |
| 07-26 | 3,262 | 839 | **567** (= 839 − 272 WHO retro) | 1.233 |
| 08-02 | 3,802 | 540 | 540 | **0.952** |
| 08-09 | 4,381 | **579** | 579 | **1.072** |
| 08-16 | *~5,025 est.* | *~645* | *~645* | ***~1.114*** |

Geometric mean of the last two ratios = (1.072 × 1.114)^(1/2) = (1.1942)^(1/2) = **1.093**, i.e. ≈ **+9%/week**.

### 5.3 Three independent confirmations that the plateau has broken

**(a) Monday-Saturday, like-for-like** (removes the Sunday effect entirely):
07-27…08-01 = 3,748 − 3,262 = **486**; 08-03…08-08 = 4,294 − 3,802 = **492** (×1.012); 08-10…08-15 = 4,945 − 4,381 = **564** (×**1.146**).

**(b) Trailing 7-day totals**, the cleanest smoother available, rising monotonically over eight consecutive days:
546 (08-08), 579, 575, 593, 612, 607, 634, **651 (08-15)**.
The 7-day-apart ratio 651/546 = **1.192**. A least-squares fit of ln(total) on day over those eight points gives slope Σ(t−t̄)(y−ȳ)/Σ(t−t̄)² = 0.9420/42 = 0.02243/day, i.e. exp(0.02243 × 7) = **1.170/week**. Because the windows overlap, this is autocorrelated and is my *upper* read, not my median.

**(c) Test positivity is up, not just volume** (§4.3): Ituri 20.8-25.2% in early August → 27.7% (08-14) → **30.9% (08-15)**.

So the three estimators of current weekly growth are **1.09 (non-overlapping weeks), 1.15 (Monday-Saturday), 1.17-1.19 (trailing-7)**. Nothing in the data supports a plateau, let alone a turn.

### 5.4 Estimating the unobserved Sunday 08-16

Two estimators:
- Day-of-week ratio: Sunday ÷ preceding Monday-Saturday daily mean = 62/75.8 = 0.818 (07-26), 54/81.0 = 0.667 (08-02), 87/82.0 = 1.061 (08-09); mean **0.849**. Applied to the 08-10…08-15 daily mean of 564/6 = 94.0 → **79.8**.
- Sunday levels 62 → 54 → 87 grown at ~1.09/week → 95.

I take **80**, so the week ending 08-16 ≈ 564 + 80 = **644 → 645**, and the cumulative at 08-16 ≈ 5,025.

### 5.5 Provincial decomposition — the decisive read

Provincial cumulatives from the five province records; 7-day-equivalents for the current week add an apportioned Sunday 08-16.

| province | wk to 08-02 | wk to 08-09 | 08-10→08-15 (6 d) | wk to 08-16 (7-d equiv.) | direction |
|---|---|---|---|---|---|
| Ituri | 416 (3,317) | **444** (3,761) | 433 (4,194) | ~**501** | **re-accelerating, ×1.13** |
| North Kivu | ~115 (418) | 77 (495) | 101 (596) | ~**106** | up on its own peak |
| Haut-Uélé | 22 (61) | **52** (113) | 25 (138) | ~**27** | eased, but 08-10 had *no data* |
| Tshopo | ~4 | ~0 (9) | 4 (13) | ~**5** | creeping up, now 7/23 zones |
| Bas Uélé | 0 | 0 | **1** (Buta) | ~**1** | **new province** |
| South Kivu | 0 | 0 | 0 | **0** | closed (65 d at 08-14) |
| **total** | **540** ✓ | **579** ✓ | **564** ✓ | ~**645** | **growth, broad-based** |

Closure at the anchor: 4,194 + 596 + 138 + 13 + 3 + 1 = 4,945 ✓ exact, so the decomposition is reliable.

Ituri's national share fell for weeks (88.9% on 07-26 → 86.4% on 08-07) but has now **stabilised at 84.8-85.7%** (08-12 to 08-15) while its absolute weekly count rose — i.e. the epicentre is growing again, not merely being diluted. On 08-11 Ituri "doubled its incidence in twenty-four hours" (98 cases, 83.1% of the national total), and on 08-15 it took 88.1% of the day's confirmations across twelve health zones led by Bunia (41) and Mangala (15).

**Geographic expansion resumed and reached a sixth province.** 53 zones (08-05 to 08-11) → **54 on 08-12** with **Bas Uélé / Buta** (a male in his twenties, onset 01 August, community death confirmed by post-mortem swab — the province's only case, in 1 of its 11 zones, with no stated route of introduction) → **55 on 08-13** with Tshopo health zone. Provinces: five → **six**. WHO's last assessment (SR12, 08-02) already called the outbreak "still in an **expansion phase** … along major internal and cross-border mobility corridors"; the two weeks since have added a province and two zones.

### 5.6 Corroborating non-case indicators

- **Ituri case-management is being overrun even as capacity is thrown at it.** Beds 845 (08-11) → 973 (08-12) → 985 (08-13) → **991 (08-14/15)**; a new Mongbwalu CTE was inaugurated 08-14. But absolute occupancy rose 375 → 438 → 528 → 545 → **548** over the same four days, and INSP reports simultaneous saturation at **Rwampara, Nizi (200% for confirmed cases), Bambu (both confirmed and suspected sides), ISTM, Kigonze, Nyankunde and Rwankole**, with extensions of Nizi / ISTM / Bambu still "outstanding logistics needs" on 08-15. Admissions 116 on 08-15 against 116 exits, of which 23 were deaths and **8 escapees**.
- **Haut-Uélé has no standard treatment centre in any of its six affected zones** on 08-13 and 08-14, reception capacity exceeded at Isiro and Boma Mangbetu (53 patients for 78 beds mounted on 08-12), an **in-hospital lethality of 51% at Isiro**, contact follow-up of **61%** on both 08-14 and 08-15 (the weakest of all provinces), and a need for 10 additional ambulances.
- **Contact tracing is being outrun by the caseload.** National follow-up was 83.2% on 08-14 (13,987 of **16,802**) and 85.3% on 08-15 (20,791 of **24,383**) — the denominator grew 45% in a single day. Ituri's expected IPC rings jumped from 115 (08-14) to **171 (08-15)**, of which only 23 and then **21** could be opened (20% then 12%).
- **Response degradation is documented and worsening.** Strike of the decontamination workers at Nizi (08-14, 08-15); the Kasenyi CTE reported no case-management data on 08-12 owing to a strike; non-payment of point-of-entry providers in Ituri and North Kivu and of police at the Katwa and Kitatumba CTEs; PPE stockouts in North Kivu (08-13); Tshopo IPC scorecards at 12% (08-15); 17 health areas flagged as problem zones in North Kivu; 14 unresolved community incidents in Musienene alone; resistance to safe burials at Mungamba, refusal of household decontamination at Kilo and Rwampara ("chlorinated water brings Ebola"); 2,187 screening refusals on 08-15; 22 cumulative escapes in North Kivu.
- **Health-worker infection continues into new areas**: a confirmed provider admitted at Isiro (Haut-Uélé) on 08-14, and a doctor of Lita general referral hospital among Ituri's 08-15 admissions.
- **Recoveries**: 828 (08-07) → 1,040 (08-15), +212 in eight days ≈ 186/week, up from ~141/week — real but far below the ~645 weekly incidence.
- **No licensed vaccine.** `pharma_summary.json` records only the WHO-sponsored **PARTNERS** therapeutic trial (MBP134 + remdesivir, opened 2 July) and **EBO-PEP** (ALIMA). Pillar-level enrolment was **22 participants** (19 on product/placebo, 3 on remdesivir) as of 01 August, EBO-PEP **41** on 05 August (33 CTE CME, 8 CTE Elikya), and Tshopo reports **20 high-risk contacts** on experimental treatment cumulatively with 11 ongoing (08-15). Tens of participants against ~645 cases/week cannot bend the curve inside a four-week window; there is no ring-vaccination brake of the kind that bent DRC's Zaire-virus curves.

### 5.7 Chosen central path

Growth factors **1.09, 1.07, 1.05, 1.04** applied to the 645 baseline — i.e. I take the growth signal seriously (the non-overlapping-week read of 1.09 for week 1) but damp it, because (i) part of the 08-11 spike was testing volume, (ii) Ituri's daily series is heavily batched (41 on 08-13 against 98 on 08-11 and 116 on 08-14), (iii) capacity is expanding fast, and (iv) this series has already produced one down-week (0.952 to 08-02) and does not sustain a single rate.

- wk to 08-23: 645 × 1.09 = 703 → **705**
- wk to 08-30: 705 × 1.07 = 754 → **755**
- wk to 09-06: 755 × 1.05 = 793 → **790**
- wk to 09-13: 790 × 1.04 = 822 → **820**

Province-built cross-check for the first horizon: Ituri 501 × 1.07 = 536; North Kivu 105 (flat-to-up, capacity-capped, provincial CFR 69.9%); Haut-Uélé 35 (between its 52 and 27 weeks, 61% follow-up, no CTE); Tshopo 5; Bas Uélé 1; South Kivu 0; retrospective-harmonisation allowance **+15** → **697**, against the top-down 705 ✓. Later weeks: 560+110+38+6+2+20 = 736; 585+112+40+7+2+20 = 766; 605+112+42+8+3+25 = 795 — all within ~3% of the top-down path.

**The +1 row is an 8-day increment**: Sunday 08-16 (~80, §5.4) plus the week ending 08-23 (705) = **785**. Cross-check: 8 days × ~97/day = 776 ✓ (the observed 08-10…08-15 mean was 94/day and rising).

Cumulative cases: 4,945 → **5,730 / 6,485 / 7,275 / 8,095**.

**Why not renewed exponential growth as the median.** Sustaining 1.17/week (the trailing-7 read) to +4 would give ~3,964 of new cases and a cumulative near 8,900 — that is my hi50 region, not my median, because the estimator overlaps its own windows, because Ituri bed capacity grew 17% in four days, and because national contact follow-up went *up* to 85.3% even as its denominator grew 45%.

**Why not a plateau or turning point as the median.** No week has fallen below the one before since 08-02; the trailing-7 total rose on eight consecutive days; positivity rose to 30.9%; a sixth province and two zones were added; multiple CTEs are saturated with extensions outstanding; IPC ring opening collapsed to 12%; strikes and non-payment are documented on the most recent reporting days; and there is no vaccine. Three flat weeks were a plateau; two rising weeks are not a peak.

## 6. DRC — CFR / deaths (arithmetic)

Cumulative reported CFR: 44.1% (07-26) → 44.9% (08-02) → 45.9% (08-09) → 46.3% (08-10) → 46.6% (08-11) → 46.8% (08-12/13) → 46.9% (08-14) → **47.02% (08-15)**. Climbing ~**+1.0 pp/week**, decelerating within the last three days.

Marginal (weekly) reported deaths ÷ weekly reported cases — raw, i.e. including retrospective additions, which is the correct operator for projecting *reported* cumulative deaths:

- to 07-19: 248/460 = 53.9%
- to 07-26: 470/839 = **56.0%** (de-dumped (470−174)/567 = 52.2%)
- to 08-02: 270/540 = **50.0%**
- to 08-09: 304/579 = **52.5%**
- 08-10→08-15 (6 d): 314/564 = **55.7%**
- pooled last two weeks + partial: (304+314)/(579+564) = 618/1,143 = **54.1%**
- pooled last three: (270+304+314)/(540+579+564) = 888/1,683 = 52.8%

**The marginal CFR is rising, not falling.** The prior round held it at ~0.50; realised for 08-10…08-15 is **55.7%**. Reasons the mix keeps it high:
- **Community deaths remain the bulk of confirmed mortality**: 28 of 53 (08-12), 14 of 30 (08-13), 38 of 58 = 65.5% (08-14), 33 of 53 = 62.3% (08-15). Detection at or after death mechanically inflates the reported CFR.
- **North Kivu's CFR is 69.9%** (588/411 on 08-14, from 71.4% on 08-12) and its weekly share rose from 77 to ~106.
- **Haut-Uélé** has no standard CTE and 51% in-hospital lethality at Isiro, though its cumulative CFR has *fallen* (48.4% on 08-07 → 44.9% on 08-15) as living cases begin to be found (all three of 08-15 alive; 12 Wamba cases on 08-14 with 2 community deaths).
- Offsetting mildly: Ituri now detects more living than deceased cases (59 vs 30 on 08-15; 54 vs 31 on 08-14), recoveries rose to ~186/week, capacity reached 991 beds, and a new Mongbwalu CTE opened.

I take **0.54, 0.53, 0.52, 0.52** — the pooled recent value with a very mild decline.
785 × 0.54 = 424 → 425; 755 × 0.53 = 400; 790 × 0.52 = 411 → 410; 820 × 0.52 = 426 → 425.

**Median new deaths: 425, 400, 410, 425.** Cross-check on +1: 8 days × 52.3 deaths/day (the observed 08-10…08-15 mean) = 418 ✓.
Cumulative: 2,325 → **2,750 / 3,150 / 3,560 / 3,985**.

Implied cumulative reported CFR: 2,750/5,730 = 48.0%; 3,150/6,485 = 48.6%; 3,560/7,275 = 48.9%; 3,985/8,095 = **49.2%** — extending the observed 44.1 → 44.9 → 45.9 → 47.0 trajectory at a decelerating +1.0, +0.6, +0.3, +0.3 pp/week, and bounded above by the resolved-outcome ratio 2,325/(2,325+1,040) = **69.1%**. Implied marginal CFRs on the median path are 54.1 / 53.0 / 51.9 / 51.8% — all inside the observed 50.0-56.0% band of the last four weeks.

## 7. Interval construction

Bands are placed on the **cumulative increment** from the anchor, so cumulative ≥ anchor by construction, and the median cumulative path is exactly anchor + running sum of the "new" medians:
4,945 + 785 = 5,730; + 755 = 6,485; + 790 = 7,275; + 820 = 8,095 ✓
2,325 + 425 = 2,750; + 400 = 3,150; + 410 = 3,560; + 425 = 3,985 ✓

Cumulative bounds are quantiles of the **total** increment, not sums of per-week bounds (summing bounds would over-widen).

Case bands, expressed as the implied sustained weekly growth from the estimated ~645 baseline (against the 0.95-1.36 range actually seen week to week):
- **lo90 at +4 = +1,520** ⇒ ~0.85/week — a fast genuine turnaround (Ituri's re-acceleration proving to be a batching artefact, Haut-Uélé and Tshopo contained) and/or a reporting interruption. Cumulative counts cannot fall, so this is the floor, not a decline in the total.
- **lo50 at +4 = +2,545** ⇒ an immediate return to a ~600/week plateau followed by mild decline (the "it was mostly testing volume" scenario, §4.3).
- **median +3,150** ⇒ the damped path of §5.7, averaging ~1.06/week.
- **hi50 at +4 = +3,790** ⇒ ~1.17/week sustained, i.e. the trailing-7 log-fit rate holding for four more weeks (≈3,964 on a clean run).
- **hi90 at +4 = +5,420** ⇒ ~1.25/week sustained (≈4,733) **plus ~600 of harmonisation dumps** — Bas Uélé and Tshopo becoming genuine second fronts along the Nia-Nia / Kisangani / Buta axis, Bunia and Mangala running away, and/or another 272-scale database integration. The upper tail is deliberately right-skewed: every large artefact of this outbreak bar one two-unit correction has pushed counts *up*, and this round's largest single artefact (the swapped death columns) was a **downward** corruption of a series that was in fact rising.

90% cumulative-case widths: 610 → 1,440 → 2,510 → 3,900. 50% widths: 235 → 455 → 775 → 1,245. "New"-row 90% widths: 610 → 730 → 975 → 1,175; 50%: 235 → 255 → 325 → 380. All monotonically widening.

Death bands compound case uncertainty with a marginal-CFR range of ~0.42-0.62 (observed weekly raw range 50-58% recently, wider historically) and allow an extra death-only harmonisation stream — the outbreak has produced +11 North Kivu deaths (07-27), +7 then +4 Haut-Uélé deaths (07-30, 08-02), a −2 North Kivu correction (08-04) and a +3 divergence on 08-12. 90% cumulative-death widths: 415 → 830 → 1,405 → 2,085; 50%: 150 → 255 → 425 → 655.

Implied cumulative CFR at the band corners, pairing lo-with-lo and hi-with-hi (weekly case and death errors are strongly correlated): +1 47.6-49.6%, +2 48.1-50.0%, +3 48.2-50.4%, +4 48.6-50.4%. The whole grid lies in **47.6% – 50.4%**, bounded below by the anchor 47.0% and above by the recent marginal 50.0-55.7%. Mismatched corners (lo deaths with hi cases → 30.5%) are *not* intended as joint scenarios; they fall below any cumulative CFR observed since 20 June.

Intervals are **wider than the prior round's** at matching horizon numbers, for four reasons: (a) the level itself is now changing rather than flat, and a growth rate is harder to pin than a plateau; (b) the three current growth estimators disagree materially (1.09 / 1.15 / 1.17-1.19); (c) part of the rise is testing volume and part is genuine, and the split is not resolvable from the repo; (d) **there is no WHO weekly newer than SR12 (data as of 08-02)** in the repo, so the acceleration rests on INSP dailies plus Africa CDC briefs through 08-10 with no independent weekly reconciliation, and the pipeline demonstrably mislabelled three of the last four days' deaths.

### Uganda

Outbreak declared over 2026-07-28; last confirmed case 2026-06-21; 0 contacts under follow-up with 821 of 831 contacts having completed 21-day follow-up; the MoH dashboard has not moved in **21 days**; Africa CDC brief No. 83 (08-08) still carries 20 / 2 inside its continental total of 4,314 cases and 1,962 deaths. Median **0** new cases and 0 new deaths at every horizon; cumulative frozen at **20 / 2**. The entire forecast lives in the upper tail as a **re-introduction hazard**.

Hazard estimate from in-repo data. Weekly new confirmed cases in `numerical_data_uganda_cases.csv` by Sunday week-ending: 1, 3, 5, 10, 0, 1, 0, 0, 0, 0, 0 — and, extending with Africa CDC's confirmations of 20/2 through 08-08, **zero for 58 consecutive days (8.29 weeks)** since the last case of 2026-06-21. Two estimators:
- Jeffreys/Gamma(0.5, 8.29) posterior on 0 events: mean 0.5/8.29 = **6.0%/week**; median ≈ 0.227/8.29 = **2.7%/week**.
- Rate-ratio test: in its first ~5 weeks Uganda imported 15 cases while DRC's cumulative reached 1,048 (≈1.4%). Since 06-21 DRC has added 4,945 − 1,048 = **3,897** cases; at 1.4% that predicts ~56 importations against **0 observed**, so the effective import ratio has collapsed by >98%. The border regime (measures from 27 May, mobile labs at Bwera, Arua and the DRC-side Kasenyi) plus the outbreak's *westward and northward* drift (Nia-Nia → Wamba → Isiro → Gombari → Buta, and now Kisangani) explain it.

I take **≈5%/week** — below the Jeffreys mean because of the collapsed rate ratio, above its median because DRC's weekly incidence is ~20% higher than a week ago and the Uganda-border Ituri zones remain live: `spread_summary.json` l. 7007 records **Aru's seventh confirmed case on 9 August (six of seven fatal)**, and Mahagi and Ariwara remain affected.

At 0.71 / 1.71 / 2.71 / 3.71 weeks beyond forecast_date, P(no confirmed case) ≈ **0.964 / 0.916 / 0.869 / 0.824** — all comfortably above 0.75, so the 25th *and* 75th percentiles are both 0 at every horizon. That is the calibrated answer, not a degenerate one. P(≥1 importation) = 3.6% / 8.4% / 13.1% / 17.6%.

The 95th percentile is set from that hazard times Uganda's own cluster experience (15 imported → 5 local, ≈0.33 secondary cases per importation, but with a fat tail — the May Kampala cluster produced four health-worker cases). Cumulative case hi90 = **21 / 22 / 23 / 24**; "new" case hi90 = 1 / 1 / 2 / 2. At +1 the strict 95th percentile is 0 (P(≥1) = 3.6% < 5%); I publish 1 because the hazard estimate is itself uncertain and a near-zero median must not collapse the upper bound to zero. Death hi90 tracks Uganda's observed CFR of 2/20 = 10.0% with room for a pre-admission community death: cumulative **2 / 3 / 3 / 4**, i.e. 4/24 = 16.7% at the +4 corner — above Uganda's 10% but near WHO's confirmed-plus-probable 3/21 = 14.3%, and defensible at a 95th percentile given that importations are detected late (Aru's own CFR is 6/7 = 85.7%). At +1 a death requires both an importation and a fatal outcome, a joint probability under 2%, so cumulative deaths hi90 stays at 2.

Uganda's hi90 is again **lower** than the prior round's at the same horizon count (24 vs 25 cases at +4) *despite* horizons being seven days longer, because another full week of zeros has accrued with all chains closed. It stays firmly positive because WHO states that Uganda "remains at high risk of reintroduction because of the ongoing outbreak in the neighbouring Democratic Republic of the Congo", and DRC's weekly incidence is now roughly triple what it was when Uganda last imported a case. Integer granularity makes the Uganda bands non-decreasing rather than strictly widening; that is the tightest widening achievable on integers.

## 8. Scoring the prior round

`forecasts/numbers/2026-08-11.csv` horizon +1 targeted 2026-08-16 from anchor 08-07 (9 days). Realised, using the PDF-derived series through 08-15 plus the estimated Sunday 08-16 (§5.4): cases 4,945 + 80 − 4,209 = **~816**; deaths 2,325 + ~45 − 1,916 = **~454**.

| target | prior median | prior 50% | prior 90% | **realised / est.** | verdict |
|---|---|---|---|---|---|
| DRC new cases, 08-07→08-16 | 700 | 620-790 | 490-940 | **~816** | **above hi50**, inside 90% |
| DRC cases cumulative 08-16 | 4,909 | 4,829-4,999 | 4,699-5,149 | **~5,025** | **above hi50**, inside 90% |
| DRC new deaths, 08-07→08-16 | 360 | 310-415 | 235-540 | **~454** | **above hi50**, inside 90% |
| DRC deaths cumulative 08-16 | 2,276 | 2,226-2,331 | 2,151-2,456 | **~2,370** | **above hi50**, inside 90% |
| Uganda cases / deaths cumulative | 20 / 2 | 20 / 2 | 20-22 / 2-3 | **20 / 2** | on median |

The prior round's plateau call was **wrong**: the epidemic re-accelerated in the week it was made, and all four DRC quantities landed above the 75th percentile while staying inside the 90% band. Its date arbitration (4,209 = 08-07) was right and is now independently confirmed (§3).

**All three prior rounds have mis-set the DRC medians in the same direction** — 07-28 assumed 1.16/week growth and failed low on its 50% interval, while 08-04 and 08-11 assumed a plateau and the realised values came in above their 50% intervals. That persistent bias is why I (i) accept the growth signal for the median rather than damping it to flat, (ii) nudged the first-week growth factor from 1.08 to 1.09 after the province-level cross-check, and (iii) keep a deliberately right-skewed upper tail. The prior round's marginal-CFR assumption of 0.50 is corrected to **0.54** on the realised 55.7%.

## 9. Key assumptions

- INSP keeps publishing daily and the confirmed-case definition is unchanged. It has now missed 12 and 26 Jun, 2 and 16 Jul, 28-29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. Separately, the **repo's extraction pipeline** produced a death/recovered column swap on 08-12/13/14 and remains broken for 08-05/06; I assume the reports themselves stay available and are reconciled retrospectively.
- 4,945 / 2,325 belongs to reporting day **2026-08-15** (SitRep N°093, corroborated by `insp_fallback`).
- The deaths for 08-12/13/14 are 2,184 / 2,214 / 2,272 (§4.1). If instead the CSV's literal 634/749/777 were right, the death series would be non-monotone and the anchor unreachable, so this is not a live alternative.
- Haut-Uélé, Tshopo and now **Bas Uélé** continue to be counted **inside** the national total as they are at the anchor (verified by the exact provincial reconciliation in §3).
- South Kivu contributes nothing (65 days without a case at 08-14).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- No licensed vaccine becomes available inside the window; PARTNERS and EBO-PEP remain trials of tens of participants.
- Uganda's border measures and point-of-entry screening remain in place; nothing in `npi_summary.json` records their lifting after the end-of-outbreak declaration.
- The medevacked aid worker in Europe (12 July) stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **No WHO weekly since SR12 (data as of 2026-08-02).** The entire acceleration signal rests on INSP dailies (through 08-15) and Africa CDC briefs (through 08-10) with no independent weekly reconciliation and no updated 21-day active-zone table. This is the largest single gap this round and is reflected in the widened bands (§7).
- **The testing-volume vs incidence split.** National samples analysed jumped to 516 on 08-11 with 118 confirmations, while Ituri positivity rose to 30.9% on 08-15 on 288 samples. Both signals point up, but the repo does not let me apportion the week's rise between ascertainment and incidence. The "mostly testing" scenario sits at lo50.
- **Sub-national forecasts.** I used the provincial decomposition to build the national path but publish no provincial numbers. Haut-Uélé transmitted **no data at all** for 08-10, harmonised its cumulative on 08-12, and has been revised repeatedly (7 → 14 → 22 → 16 → 38 → 61 → 138); North Kivu is repeatedly re-based; 130 Ituri treatment-centre deaths remain unallocated by health zone; Tshopo shows a ±1 discrepancy between its own count (11 on 08-13) and national subtraction; Bas Uélé has exactly one case.
- **The Sunday 08-16 value** is estimated from the day-of-week pattern (0.849 × 94.0 = 80), not read from a report. Its three source ratios span 0.67-1.06, so it carries roughly ±25 of uncertainty on its own. It enters only the +1 increment (~80 of 785).
- **Whether the re-acceleration is a level shift or a batching artefact.** Ituri's dailies alternate 98 / 67 / 41 / 116 / 89 — a signature of batched laboratory releases as much as of incidence. This is the single largest source of error in the median and is why the +4 90% band spans 0.85-1.25 weekly growth.
- **Suspected/probable cases.** The suspected series in `DRC_numerical_data_daily.csv` is non-monotonic and definitionally unstable; `national_cumulative_suspected_deaths` has been empty since 11 July, `national_cumulative_suspected_cases` and `..._under_investigation` since 04 August, and `national_suspected_cases_in_isolation` since 11 August. Not forecast.
- **Uganda's central path** carries essentially no information beyond "zero, and the outbreak is closed". The published upper bounds are a stated importation hazard, not an extrapolation, and should be read as such.
- **True incidence and true CFR.** With Ituri positivity at 30.9%, national contact follow-up at 85.3% but 61% in Haut-Uélé, only 12% of Ituri's expected IPC rings opened on 08-15, and roughly two thirds of confirmed deaths occurring in the community, reported counts are a lower bound on infections and the reported CFR (47.0% cumulative; 2,325/3,365 = 69.1% among resolved outcomes) is inflated by death-biased ascertainment. Only the *reported* series is forecast.
