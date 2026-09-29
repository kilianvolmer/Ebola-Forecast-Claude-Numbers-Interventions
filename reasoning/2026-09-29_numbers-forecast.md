# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-09-29 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-09-29T06:00Z
**Output CSV:** `forecasts/numbers/2026-09-29.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This is a forecast of *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Header note.** Prior rounds in this repo used a narrower header (`median,lo50,hi50,lo90,hi90`) and included Uganda rows. The current spec supersedes that: DRC only, and the full 19-column quantile header. Uganda does not appear.

**Headline.** The national curve has now declined for **three consecutive weeks** at an almost constant rate (Sunday-to-Sunday weekly confirmed cases 572 → 475 → ≈380; matched Monday–Saturday ratios of **0.805** and **0.807** in the last two windows), and the decline is now corroborated by the laboratory: national samples analysed rose ~17% week-on-week while pooled positivity fell from ~19% to **13.6%**, with volume up and positivity down in *both* major provinces. That removes the main caveat of the last two rounds, in which Ituri's reported flatness rested on a 40% contraction in testing. I therefore move the median from last round's ~0.96/week to a **~0.90/week** path, but I do not adopt the measured 0.80–0.83 as the median, because one large health zone — **Mandima (Ituri)** — is unambiguously flaring (25 confirmed cases on 26 September against 9 the day before, +177.8%; cumulative 59 on 16 Sep → 118 on 26 Sep) and because declines of this kind normally decelerate. Deaths are carried at a marginal CFR of ~0.50 easing to ~0.485, a little above last round, because the realised week printed **51.1%**.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths, 2026-05-14 → **2026-09-26** (last row `DRC,2026-09-26,8067,3901,,,,,`). Every day 2026-08-20 → 2026-09-26 is present for cases; deaths are present every day except **2026-09-16** (blank). Recovered runs to 2026-09-22 (1,951) then has three anomalous small values (70 / 56 / 43 on 09-23/24/25) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub column feeds ran to **2026-09-21** (cases 7,773; deaths 3,759). `insp_fallback` for 2026-09-26 → SitRep **N°135** (`insp.cd/sitrep-n135-mve-bdbv-26-09-2026/`), cases **8,067** / deaths **3,901**; `insp_gap_fallbacks` also carry 09-25 → N°134 (7,989 / 3,852), 09-24 → N°133 (7,946 / 3,833), 09-23 → N°132 (7,890 / 3,799), 09-22 → N°131 (7,820 / 3,779), 09-20 → N°129 (7,733 / 3,732). The `national_cumulative_recovered_cases` values of 70 / 56 / 43 for 09-23/24/25 are evident parse failures and are not used |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo: **INSP through 2026-09-26** (SitRep N°135, screened 2026-09-29); **AfroWHO 2026-09-20** (= external situation report 19, screened 2026-09-23); **Africa CDC through 2026-09-21** (screened 2026-09-25) |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 923) with the full daily narrative for SitReps **N°129 → N°135** (reporting days 20–26 September) including the provincial split of every day's new cases and the community/intra-CTE split of every day's deaths; and **WHO external situation report 19, data as of 2026-09-20**. Provincial records for Ituri (l. 1846) and North Kivu (l. 5645); health-zone records for Mandima (l. 14891), Bunia (l. 3945), Rwampara (l. 3227), Mongbwalu (l. 2529), Nizi (l. 7985), Katwa (l. 6816), Kilo (l. 8163) |
| `data/npi-summaries/npi_summary.json` | **Laboratory volume and positivity by province, 20–26 September (l. 3381)** — the single most important new evidence this round; alerts and suspect validation (l. 793); safe burials and post-mortem swabs (l. 2603) |
| `data/context-summaries/context_summary.json` | Contact follow-up by province through 26 September (l. 5391); treatment-centre occupancy and the Matanda opening (l. 13036); INSP's own key messages for 22–26 September, including the 26 September statement on Ituri and Mandima (l. 20784); community deaths as a share of confirmed deaths (l. 23618); North Kivu intra-CTE mortality and provincial CFR (l. 18371); unpaid community-engagement and IPC/WASH staff in North Kivu (l. 30024, 30305); Tshopo front-line provider infections (l. 577); Bas-Uélé isolation gaps (l. 28605); Haut-Uélé weak reporting (l. 24332); swab failures at Beni (l. 27279) |
| `data/pharma-summaries/pharma_summary.json` | Therapeutic research status (l. 4576); experimental treatment / post-exposure prophylaxis cohort in Tshopo (l. 6403); ERVEBO front-line-worker vaccination status and totals (l. 6706, 6981, 6984) |
| `reasoning/2026-09-22_numbers-forecast.md` + `forecasts/numbers/2026-09-22.csv` | My previous round, used as a prior and scored in §8 |

Latest authoritative report in repo: **INSP SitRep N°135, reporting day 2026-09-26**. Latest WHO weekly: **SR19, data as of 2026-09-20**. Latest Africa CDC: **2026-09-21**.

**Safety boundary.** I used only population-level surveillance aggregates (counts, positivity percentages, alert and follow-up coverage, bed occupancy) and the high-level statement that no pharmaceutical intervention capable of bending the national curve is in force. I did not retrieve, restate or reconstruct any laboratory, sampling, diagnostic, clinical-treatment, dosing or trial-protocol detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate.

## 2. Frame

**Day-of-week check.** 2026-01-01 is a Thursday. Day-of-year for 2026-09-26 = 31+28+31+30+31+30+31+31+26 = 269; (269−1) mod 7 = 268 mod 7 = 2; Thu+2 = **Saturday**. doy(09-29) = 272; 271 mod 7 = 5; Thu+5 = **Tuesday** ✓ (matches the runtime contract). doy(10-04) = 277; 276 mod 7 = 3 → **Sunday** ✓; 10-11, 10-18, 10-25 follow at +7 ✓.

**Anchor.** `anchor_date` = **2026-09-26**, the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **8,067 confirmed cases** and **3,901 confirmed deaths**.

Unlike the previous two rounds, the CSV is *not* behind the newest sitrep: the last CSV row (09-26) and the newest screened INSP report (N°135, reporting day 09-26, screened 09-29) are the same day, so there is no fresher external value to substitute. Cross-check against the narrative: SitRep N°135 records **78 new confirmed cases** and cumulative deaths rising by 49; 7,989 + 78 = **8,067** ✓ and 3,852 + 49 = **3,901** ✓. Reported cumulative CFR 3,901/8,067 = **48.36%**, matching the "48.4% nationally" INSP prints on 26 September (`context_summary.json` l. 18371) ✓.

**Horizons.** The first four Sundays strictly after 2026-09-29:

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-10-04 | **8** | 09-27 … 10-04 inclusive — a **bridging interval of 8 days**: Sunday 09-27 (which closes the current, partly observed reporting week) plus the complete week 09-28…10-04 |
| +2 | 2026-10-11 | 15 | the 7 days 10-05 … 10-11 |
| +3 | 2026-10-18 | 22 | the 7 days 10-12 … 10-18 |
| +4 | 2026-10-25 | 29 | the 7 days 10-19 … 10-25 |

`cumulative` = the reported cumulative count on `horizon_date`.

## 3. Pipeline closure and provincial reconciliation

Every day 2026-09-20 → 2026-09-26 is present in the CSV with a matching INSP narrative. Daily new cases and the provincial split from `spread_summary.json` l. 923:

| day | SitRep | cum. cases | new | Ituri | N. Kivu | H.-Uélé | Tshopo | B.-Uélé | S. Ubangi | cum. deaths | new (community + intra-CTE) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 09-20 (Sun) | N°129 | 7,733 | 61 | 34 | 23 | 4 | 0 | 0 | 0 | 3,732 | 33 (22+11) |
| 09-21 | N°130 | 7,773 | 40 | 19 | 13 | 5 | 3 | 0 | 0 | 3,759 | 27 (14+13) |
| 09-22 | N°131 | 7,820 | 47 | 35 | 11 | 0 | 0 | 0 | 1 | 3,779 | 20 (13+7) |
| 09-23 | N°132 | 7,890 | 70 | 31 | 31 | 6 | 1 | 1 | 0 | 3,799 | 20 (11+9) |
| 09-24 | N°133 | 7,946 | 56 | 35 | 17 | 3 | 0 | 1 | 0 | 3,833 | 34 (23+11) |
| 09-25 | N°134 | 7,989 | 43 | 31 | 9 | 3 | 0 | 0 | 0 | 3,852 | 19 (10+9) |
| 09-26 (Sat) | N°135 | 8,067 | 78 | 57 | 17 | 3 | 0 | 1 | 0 | 3,901 | 49 (34+15) |

Every daily split sums to its national total (09-20: 34+23+4 = 61 ✓; 09-23: 31+31+6+1+1 = 70 ✓; 09-26: 57+17+3+1 = 78 ✓). Seven-day totals: cases 61+40+47+70+56+43+78 = **395**, and 8,067 − 7,672 = **395** ✓ exact. Deaths 33+27+20+20+34+19+49 = **202**, and 3,901 − 3,699 = **202** ✓ exact.

Provincial seven-day totals 09-20…09-26: Ituri 34+19+35+31+35+31+57 = **242**; North Kivu 23+13+11+31+17+9+17 = **121**; Haut-Uélé 4+5+0+6+3+3+3 = **24**; Tshopo **4**; Bas-Uélé **3**; Sud Ubangi **1**. Sum 242+121+24+4+3+1 = **395** ✓.

Cross-checked against the cumulative provincial totals INSP prints for 26 September: Ituri **6,155** cases and **2,834** deaths (`spread_summary.json` l. 1846) and 5,913 + 242 = 6,155 ✓, 2,703 + 131 = 2,834 ✓; North Kivu **1,523** cases and **906** deaths (l. 5645) and 1,402 + 121 = 1,523 ✓, 850 + 56 = 906 ✓. Provincial seven-day deaths therefore: Ituri **131**, North Kivu **56**, remainder **15**; 131 + 56 + 15 = 202 ✓.

**WHO SR19 (data as of 2026-09-20) reproduces my weekly decomposition exactly.** `spread_summary.json` l. 923: *"during the most recent 21 days (31 August - 20 September 2026), 1,633 confirmed cases were reported nationally, a decrease of 5.0% on the preceding 21 days, with declines in Ituri (-25.8%) and Haut-Uélé (-18.3%) offset by a sharp increase in Nord-Kivu (+72.7%) and an increase in Tshopo (from 10 to 20 cases), while Bas-Uélé reported three cases and Sud-Ubangi one."*
- National: my Sunday weeks 586 (to 09-06) + 572 (to 09-13) + 475 (to 09-20) = **1,633** ✓ exact. Preceding 21 days = 640 + 563 + 516 = 1,719; 1,633/1,719 = 0.9500 = **−5.0%** ✓
- Ituri: 349 + 294 + 288 = **931**; −25.8% implies a previous 21-day total of 931/0.742 = 1,255, of which my week to 08-30 supplies 361 ✓ consistent
- North Kivu: 203 + 242 + 144 = **589**; +72.7% implies a previous 589/1.727 = 341, of which my week to 08-30 supplies 108 ✓ consistent
- Haut-Uélé: 31 + 28 + 30 = **89**; Tshopo 3 + 6 + 11 = **20** ✓ exactly as WHO states; Bas-Uélé 0 + 1 + 2 = **3** ✓; Sud Ubangi **1** ✓
- Cross-total 931 + 589 + 89 + 20 + 3 + 1 = **1,633** ✓

This is the **third consecutive round** in which an independent authoritative source reproduces the weekly provincial decomposition to the unit. Note the timing, though: SR19's window ends 09-20 and therefore contains the whole of North Kivu's rise and only the first week of its fall. Its +72.7% is an accurate statement about a period that has ended; it is not a forward rate.

WHO SR19 also records **63 affected health zones**, of which **14 (22.2%) reported no case** in 31 Aug – 20 Sep and 49 (77.8%) reported at least one — up from 13 of 62 in SR18. INSP's own count is **61 of 151 health zones (40.4%)** at 09-21 (`spread_summary.json` l. 15810); the two counters use different denominators and I do not reconcile them. WHO assesses the risk of further spread as **very high within the country and high for neighbouring countries**, and the outbreak remains a PHEIC.

## 4. Reporting artefacts identified and how they were handled

**4.1 The current reporting week is 6/7 observed.** 09-26 is a Saturday, so the reporting week ending Sunday 2026-09-27 is observed for six of seven days (**334 cases, 169 deaths**, 09-21…09-26). I never compare that partial against a full week; the six-day figure is compared only against the **matched Monday–Saturday** window of the previous weeks.

**4.2 Sunday day-of-week factor, re-estimated on six Sundays.** Sundays and the ratio of each to the mean of the six preceding days of its own week: 08-16 76/94.0 = 0.809; 08-23 70/82.2 = 0.852; 08-30 59/76.2 = 0.775; 09-06 82/84.0 = 0.976; 09-13 58/85.7 = 0.677; **09-20 61/69.0 = 0.884**. Mean **0.829**. Equivalently as a share of its own week: 11.9%, 12.4%, 11.4%, 14.0%, 10.1%, 12.8% — mean **12.1%**.
Current six-day mean = 334/6 = 55.67/day, so **Sunday 09-27 ≈ 0.829 × 55.67 = 46**, and the week to 09-27 ≈ 334 + 46 = **380**; the share estimator gives 334/0.879 = **380.0** ✓ the two agree exactly.
*Calibration of this estimator.* Last round it predicted Sunday 09-20 = 56 and the week to 09-20 = 470; realised **61** and **475** — 8% low on the Sunday, 1.1% low on the week. The round before it was 21% high on the Sunday and 2.6% high on the week. Unbiased but noisy at the day level; at the weekly level the error has been ≤3% three times running, which is small relative to the +1 band.
For deaths the Sunday shares are 14.4%, 12.6%, 14.4%, 18.5%, 12.3% and 09-20 33/222 = 14.9% — mean **14.52%** — giving **Sunday 09-27 ≈ 29 deaths** and a week to 09-27 of 169/0.8548 = **198**.

**4.3 The decline is NOT a testing artefact — and this round the laboratory evidence is unambiguous in both major provinces.** From `npi_summary.json` l. 3381, samples analysed and positives by day:
*Ituri* — 09-20 116 (34 pos, 29.3%); 09-21 172 (19, 11.0%); 09-22 190 (35, 18.4%); 09-23 257 (31, 12.1%); 09-24 202 (35, 17.3%); 09-25 315 (31, 9.8%); 09-26 212 (57, 26.9%). Week total **1,464 samples, 242 positives = 16.5% on 209 samples/day**. The previous week (09-13…09-19) was 1,311 samples, 298 positives = **22.7% on 187 samples/day**. So Ituri's throughput is **up 12%** and its positivity **down 6.2 points**. This reverses the main caveat of the last two rounds, in which Ituri's flat-to-falling count sat on a 40% testing contraction at rising positivity; the contraction has unwound (09-25 at 315 samples is the highest daily Ituri volume in the record I have).
*North Kivu* — 229 (23, 10.0%); 180 (13, 7.2%); 130 (11, 8.5%); 162 (31, 19.1%); 218 (17, 7.8%); 135 (9, 6.7%); 179 (17, 9.5%). Week total **1,233 samples, 121 positives = 9.8% on 176 samples/day**, against 1,095 samples, 133 positives = **12.1% on 156 samples/day** the week before. Volume **up 13%**, positivity **down 2.3 points**. North Kivu's fall is now two weeks old and confirmed by two independent instruments.
*National* — daily totals 395, 384, 328, 453, 446, 474, 422 = **2,902 samples, 395 positives = 13.6% on 415 samples/day**, against roughly 2,480 samples and 472 positives (~19.0%) the previous week. **Testing up ~17%, positivity down ~5.4 points, confirmed cases down 16%.** In every province with meaningful volume the positives reconcile exactly with the reported confirmed cases (Ituri 242 = 242 ✓; North Kivu 121 = 121 ✓), so there is no laboratory backlog waiting to land.

**4.4 The detection funnel is roughly stable, not collapsing.** `npi_summary.json` l. 793: alerts 1,764 (09-20), 1,898, 2,806, 2,173, 1,877, 1,924, 2,340 (09-26) — mean **2,112/day** against ~2,317/day the previous week, i.e. down ~9% while samples analysed rose 17%. On 09-20, 318 alerts were validated as suspected cases and 313 (98.4%) investigated; INSP reports 95.1%–98.1% of validated suspects investigated within 24 h on 22–25 September (`context_summary.json` l. 20784). Alert volume down slightly with testing up and investigation completeness near-total is consistent with a genuine fall in incidence rather than a surveillance shutdown.

**4.5 Contact follow-up is deteriorating.** National contact follow-up: 81.4% (09-20), 84.5% (09-21), 78.3% (09-22), 83.4% (09-23), 79.2% (09-24), 77.8% (09-25), **74.7% (09-26, 23,187 of 31,034)** (`context_summary.json` l. 5391). INSP itself calls the rate "fluctuating". Falling follow-up is an upside risk to *true* incidence two to three weeks out and a modest downside risk to *reported* counts; it is one reason I do not set the median at the measured 0.80.

**4.6 Community post-mortem ascertainment remains the majority of deaths, and swab coverage in Ituri has worsened.** Of the 202 confirmed deaths in the window, **127 (62.9%) were community deaths confirmed by post-mortem swab** and 75 were intra-CTE; on 09-26 alone 34 of 49 (69.4%) were community deaths, 27 of them in Ituri (`context_summary.json` l. 23618). Burial and swab coverage: Ituri 61 of 78 burials (78.2%) with 13 bodies unswabbed on 09-20; 76 of 94 (80.9%) on 09-21; **55 of 91 (60.4%) with 25 swab failures on 09-23**; four swab failures at Beni on 09-25 after a cemetery incident (`npi_summary.json` l. 2603; `context_summary.json` l. 27279). Because a community post-mortem confirmation is simultaneously a new *case* and a new *death*, unswabbed bodies remove units from both series; the effect on reported counts is downward and on the marginal CFR roughly neutral.

**4.7 A parse artefact in the isolation column (does not affect the forecast).** `national_suspected_cases_in_isolation` reads 453 / 446 / 474 for 09-23 / 09-24 / 09-25 — exactly the *national samples analysed* on those days (453, 446, 474 per `npi_summary.json` l. 3381), against 885 on 09-22. The column has clearly captured the wrong grid cell on those days. Likewise `national_cumulative_recovered_cases` reads 70 / 56 / 43 on 09-23/24/25 (non-monotonic, and 7 on 09-12 and 09-17), an evident parse failure. Neither column enters this forecast; the confirmed-case and confirmed-death columns close exactly against the narratives (§3), so the artefact is confined to the ancillary columns.

**4.8 No dump or harmonisation in the window.** Nothing in `spread_summary.json` for 09-20 → 09-26 records a reclassification, backlog release or database integration, and daily and provincial closure is exact. The precedent for such an event is 2026-07-22 (+369 confirmed cases and +236 deaths in one day); it is carried only in the upper tail.

**4.9 One missing death value.** The deaths cell for 2026-09-16 is blank; 09-15 = 3,577 and 09-17 = 3,639, so 62 deaths fall across those two days. This affects only the historical trailing-7 reconstruction for 09-16/09-17 (split 31/31) and not any weekly total used here, since both days lie inside the same Sunday week.

## 5. Case dynamics (arithmetic)

### 5.1 Sunday-ending national weekly confirmed cases

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 08-16 | 5,021 | 640 | 1.137 ← peak week |
| 08-23 | 5,584 | 563 | 0.880 |
| 08-30 | 6,100 | 516 | 0.917 |
| 09-06 | 6,686 | 586 | 1.136 |
| 09-13 | 7,258 | 572 | 0.976 |
| 09-20 | 7,733 | **475** | **0.830** |
| 09-27 | *(8,113 est.)* | **≈380 est.** (334 observed of 7 days + 46) | **≈0.800** |

The load-bearing comparison, free of the Sunday estimate, is the **matched Monday–Saturday window**: 09-07…09-12 = 514; 09-14…09-19 = 414; **09-21…09-26 = 40+47+70+56+43+78 = 334**. Ratios **414/514 = 0.805** and **334/414 = 0.807** — two consecutive weeks at essentially the same rate.

Trailing 7-day totals, day by day through the window: 472 (to 09-19), 475, 428, 416, 415, 405, 375, **395 (to 09-26)**. The level has fallen 17% in a week but the *within-week* path flattened at the end (415, 405, 375, 395), and 09-26 at 78 is the highest single day since 09-14. The anchor's trailing-7 of **395 (56.4/day)** and the week-to-09-27 estimate of **380 (54.3/day)** are consistent with each other: shifting the window one day earlier at r = 0.80/week scales by 0.80^(1/7) = 0.969, and 395 × 0.969 = 383 ≈ 380 ✓.

### 5.2 Top-down rate estimators

Log-linear fit to the last **five** weekly totals (516, 586, 572, 475, 380; x = 0…4). ln values 6.2461, 6.3733, 6.3491, 6.1633, 5.9402; mean 6.21440; Sxx = 10; Sxy = (−2)(0.0317)+(−1)(0.1589)+0+(1)(−0.0511)+(2)(−0.2742) = −0.8218; slope = **−0.08218** → **r = 0.921**; fitted current level e^(6.37876 − 0.32872) = **424**.
Log-linear on the last **four** (586, 572, 475, 380; x = 0…3): mean 6.20648; Sxx = 5; Sxy = −0.74255; slope **−0.14851** → **r = 0.862**; fitted current level e^(6.42977 − 0.44553) = **397**.
Three-week geometric: (380/572)^(1/2) = **0.815**. Two-week: 380/475 = **0.800**.
Residual scatter about the 7-week log-linear (640…380) is σ ≈ **0.117** in logs, which sizes the weekly observation noise.

So the top-down estimators span **r ≈ 0.80–0.92** with a fitted current level of **397–424**. Note that last round I blended *upward* to a fitted level above the raw week and that contributed to failing high; this round I take the raw **380** as the level and put the disagreement into r.

### 5.3 Provincial decomposition — a broad decline with one large flare inside it

| province | wk 09-06 | wk 09-13 | wk 09-20 | 6 d to 09-19 | **6 d to 09-26** | matched ratio | wk to 09-27 est. | cum. 09-26 |
|---|---|---|---|---|---|---|---|---|
| Ituri | 349 | 294 | 288 | 254 | **208** | **0.819** | ≈240 | 6,155 |
| North Kivu | 203 | 242 | 144 | 121 | **98** | **0.810** | ≈113 | 1,523 |
| Haut-Uélé | 31 | 28 | 30 | 26 | **20** | 0.769 | ≈23 | — |
| Tshopo | 3 | 6 | 11 | 11 | **4** | 0.364 | ≈5 | — |
| Bas-Uélé | 0 | 1 | 2 | 2 | **3** | — | ≈3 | — |
| Sud Ubangi | 0 | 1 | 0 | 0 | **1** | — | ≈1 | — |
| **total** | **586** ✓ | **572** ✓ | **475** ✓ | **414** ✓ | **334** ✓ | **0.807** | **≈385** | **8,067** ✓ |

The provincial build for the week to 09-27 (240 + 113 + 23 + 5 + 3 + 1 = **385**) agrees with the national estimator (**380**) to within 1.3%; I carry **380**.

**Both large provinces are now falling at the same rate.** Unlike the last two rounds, in which one province rose while the other fell, Ituri (0.819) and North Kivu (0.810) are now moving together — which means their errors no longer cancel, and is a reason for wider bands at the far horizon even as the median declines.

**The flare inside Ituri: Mandima.** Mandima health zone cumulative confirmed cases (`spread_summary.json` l. 14891, plus INSP's 26 September key messages at `context_summary.json` l. 20784): 47 (09-12), 56 (09-14), 57 (09-15), **59 (09-16)**, 66 (09-22), 75 (09-23), 84 (09-24), 93 (09-25, +9), **118 (09-26, +25)**. INSP states the +25 day is **+177.8%** on the previous day, that Mandima concentrates **43.9% of Ituri's new confirmed cases** (25/57 ✓) and **74.1% of the province's community deaths**. Taking Mandima at ~62 cumulative on 09-19, its weekly count went from roughly **15 to ~56**, i.e. ×3.7, while the **rest of Ituri fell from ~283 to ~186 (×0.66)**. So Ituri's headline −18% is a steep decline in most of the province plus one igniting zone detected largely through post-mortem swabs — the signature of a late-found transmission chain.
Elsewhere: North Kivu's 09-26 cases came from Beni and **Mabalako** (6 each), Katwa (2), Kalunguta, Mutwanga and Oicha (1 each); Tshopo has confirmed its 11th and 12th front-line provider infections with a facility closure recommended (`context_summary.json` l. 577); Bas-Uélé still has no treatment centre and no ambulance (l. 28605); Haut-Uélé has only three of seven health zones reporting regularly (l. 24332).

### 5.4 Forward build and chosen central path

**Provincial build.**
- **Ituri, split in two.** Rest-of-Ituri at **0.85/week** (above its measured 0.66, because a one-week ×0.66 in a province whose four-week geometric is 0.90 should not be extrapolated): 182 → 155, 132, 112, 95. Mandima at **1.25, 1.05, 0.90, 0.80** (rise, plateau, turn — the usual zone-level flare shape once a response is mounted, and the 25-case day is partly a burst of post-mortem confirmations of transmission that has already occurred): 58 → 73, 76, 69, 55. Ituri total → **228, 208, 181, 150**.
- **North Kivu at 0.88, 0.89, 0.90, 0.90**: 113 → **99, 88, 79, 71**. Its own measured rates are 0.595 then 0.785, and the laboratory says the fall is real; I damp because the province's community-alert notification is capturing only 18–31% of expected signals with community-engagement staff unpaid for over four months and a protest movement recorded on 09-21, because 86.6% of its IPC/WASH pillar is unpaid, and because Mabalako and Beni re-appeared together on 09-26 in a corridor with a long transmission history. Offsetting this, the **Matanda treatment centre at Katwa opened officially on 09-21**, lifting the province's standards-compliant capacity to **308 beds** and dropping occupancy from over-saturation to **66.2%**, and the ITAV centre at Butembo was handed over the same day — capacity is no longer the binding constraint it was.
- **Haut-Uélé at 0.95**: 23 → **22, 21, 20, 19**.
- **Tshopo ≈ 6, 6, 6, 5**; **Bas-Uélé 3 each week**; **Sud Ubangi 1 each week**.

Provincial build totals for the weeks ending 10-04 / 10-11 / 10-18 / 10-25:
228+99+22+6+3+1 = **359**; 208+88+21+6+3+1 = **327**; 181+79+20+6+3+1 = **290**; 150+71+19+5+3+1 = **249**.

**Top-down path** from level 380 at r = 0.90, 0.89, 0.88, 0.87: 342, 304, 268, 233.

**Blend** (simple average of the two, rounded): **345, 310, 276, 245**.
Implied weekly ratios against the 380 base: 345/380 = 0.908, 310/345 = 0.899, 276/310 = 0.890, 245/276 = 0.888; geometric mean (245/380)^(1/4) = **0.896**.

**Convert the first step to the 8-day +1 window:** Sunday 09-27 (**46**, §4.2) + week to 10-04 (**345**) = **391**.

**Median new cases: 391 (8 days), 310, 276, 245.**
**Median cumulative: 8,067 → 8,458 → 8,768 → 9,044 → 9,289.**

Cross-checks:
- Per-day: 391/8 = 48.9; 310/7 = 44.3; 276/7 = 39.4; 245/7 = 35.0, against the anchor trailing-7 of **56.4/day**. The +1 window runs at 87% of the current rate and +4 at 62%.
- Total +4 increment 1,222 over 29 days = **42.1/day = 75%** of the anchor rate.
- Observed 8-day increments: 654 (to 09-13), 533 (to 09-20), ≈441 (to 09-27, est.) — ratios 0.815, 0.827. My forecast 391 continues that sequence at ratio **0.887**, i.e. an explicit and modest deceleration of the decline.
- Two-component sanity: Ituri at 0.85 with **no** Mandima flare and North Kivu at 0.88 would give a four-week total of ~1,110; Ituri at 0.95 with Mandima doubling twice and North Kivu flat would give ~1,700. My 1,222 sits between, nearer the lower scenario.

**Why a declining median, and why not the measured 0.80.** I am not imposing a turn; the turn happened three weeks ago and four instruments corroborate it — weekly cases 572 → 475 → ≈380; matched six-day ratios 0.805 and 0.807; national positivity 19.0% → 13.6% on 17% more samples, with volume up and positivity down in both major provinces; weekly deaths 284 → 222 → ≈198. What I decline to do is extrapolate the measured **0.80** as the median, for three reasons: (i) Mandima is demonstrably igniting and adds tens of cases a week that the aggregate rate does not yet reflect; (ii) contact follow-up has fallen to 74.7% and community-alert capture in North Kivu is ~20–50% of expected, so the response is not tightening in the way a sustained 0.80 would require; (iii) Ebola declines characteristically decelerate as the remaining chains become the hardest to reach, and a sustained 0.80/week implies an effective reproduction number of about 0.80^(15/7) = **0.62** per ~15-day generation, which is at the optimistic edge of what large responses achieve, whereas my 0.896 implies **≈0.79**. A sustained 0.80 is not excluded — it sits around my `lo70`–`lo80` at +4.

**Why not flat or rising.** A flat median would require treating three weeks of decline as reporting artefact, which the positivity-on-volume data contradict directly, and would require Mandima to carry the entire national curve.

## 6. Deaths (arithmetic)

### 6.1 Weekly deaths and the marginal CFR

| week ending | cum. deaths | weekly new | ratio | marginal CFR (deaths ÷ cases of the same week) |
|---|---|---|---|---|
| 08-30 | 2,950 | 270 | 0.894 | 270/516 = 52.3% |
| 09-06 | 3,226 | 276 | 1.022 | 276/586 = 47.1% |
| 09-13 | 3,510 | 284 | 1.029 | 284/572 = 49.7% |
| 09-20 | 3,732 | **222** | **0.782** | 222/475 = **46.7%** |
| 09-27 | *(3,930 est.)* | **≈198 est.** (169 observed + 29) | **≈0.892** | 198/380 = **≈52.1%** |

Trailing-7 at the anchor: **202/395 = 51.1%**. Pooled over the last two weeks (222+198)/(475+380) = 420/855 = **49.1%**; over three weeks 704/1,427 = **49.3%**. Cumulative reported CFR at the anchor **48.36%**.

Provincial marginal CFR over the seven days to 09-26: **Ituri 131/242 = 54.1%** (against 48.3% the week before; its cumulative is 2,834/6,155 = **46.0%**, matching INSP's printed 46.0%); **North Kivu 56/121 = 46.3%** (its cumulative is 906/1,523 = **59.5%**, matching INSP's printed 59.5%, with intra-CTE mortality reported at **39%**); the small provinces 15/32 = 46.9%.

**Drivers, both directions.**
*Upward:* a declining case curve mechanically lifts the marginal ratio for one to two weeks because intra-CTE deaths lag admissions; the Mandima flare is being found chiefly through post-mortem swabs (27 of Ituri's community deaths on 09-26, 74.1% of them in Mandima), and every such confirmation contributes one case and one death; North Kivu's intra-CTE mortality is 39% and Bas-Uélé still has no treatment centre or ambulance.
*Downward:* the Matanda opening cut North Kivu occupancy to 66.2% so patients are no longer being turned away; Ituri's cumulative CFR is 46.0% and its weekly marginal has oscillated 46–56%; unswabbed bodies and swab failures remove community deaths from the numerator.

I take marginal CFRs of **0.500, 0.495, 0.490, 0.485** — just under the latest week's 51–52%, easing toward the three-week pooled 49.3% and a little below it, on the view that the lag-driven bulge unwinds as the case curve's rate of decline flattens. This is a deliberate upward revision from last round's 0.480/0.478/0.475/0.472, which the realised 51.1% showed to be too low.

391 × 0.500 = 195.5 → **196**; 310 × 0.495 = 153.5 → **153**; 276 × 0.490 = 135.2 → **135**; 245 × 0.485 = 118.8 → **119**.

**Median new deaths: 196 (8 days), 153, 135, 119.**
**Median cumulative deaths: 3,901 → 4,097 → 4,250 → 4,385 → 4,504.**

Cross-check against the death series in its own right: in 7-day-equivalent terms my path is 196 × 7/8 = 171.5, then 153, 135, 119, i.e. ratios against the 198 estimate of 0.866, then 0.898, 0.877, 0.881 — a ~0.88/week death decline against a ~0.90/week case decline, which is the right relation for a curve whose fall is flattening and whose deaths lag by about a week. The measured death ratios were 0.782 and 0.892 (geometric 0.835), so my path is damped in the same direction and by about the same amount as the case path.

Implied cumulative reported CFR: 4,097/8,458 = **48.44%**; 4,250/8,768 = **48.47%**; 4,385/9,044 = **48.49%**; 4,504/9,289 = **48.49%** — a shade above the anchor's 48.36%, as it must be while the marginal rate (~49–50%) exceeds the cumulative rate. Every value stays inside the observed weekly marginal range (46.7%–57.3% since August) and far below the resolved-outcome ratio 3,779/(3,779+1,951) = **65.9%** at 09-22, the latest date on which both deaths and recovered are populated and trustworthy.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

I derive `new` and `cumulative` from **one joint predictive distribution over the four weekly increments**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,  k = 1…4

with m_k the medians of §5.4, and three independent standard-normal shocks:
- **ξ, σ_L = 0.06** — uncertainty in the *current level* (380/week), shared identically by all four horizons. Sources: the Sunday-09-27 estimate (§4.2, historically ≤3% at the weekly level), residual reporting noise.
- **ε, σ_r = 0.08** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. A 90% interval on r of 0.90 × exp(±1.645×0.08) = **[0.79, 1.03]**, which brackets the measured 0.800–0.830, the four-week log-linear 0.862, the five-week 0.921, and a mild re-acceleration.
- **η_k, σ_obs = 0.09** — independent week-to-week observation noise, sized from the 0.117 log residual scatter about the seven-week trend (§5.2), of which part is trend curvature already captured by ε.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. Correlation between the +1 and +4 log-increments is about (0.0036 + 1×4×0.0064)/(0.151×0.379) ≈ 0.51 in logs at the model σ, rising to ~0.9 between +3 and +4. Practically: a path that is high at +1 is very likely high at +4. Only σ_obs diversifies.

Per-horizon log-sd, σ_k = √(σ_L² + (k σ_r)² + σ_obs²): **0.134, 0.193, 0.263, 0.338**.
For the cumulative, with weights w_k = m_k/Σm (0.320, 0.254, 0.226, 0.200), σ_cum = √(σ_L² + (Σ w_k k)²σ_r² + (Σ w_k²)σ_obs²). Σ w_k·k = 2.306, Σ w_k² = 0.258, so at +4: √(0.0036 + (2.306×0.08)² + 0.258×0.0081) = √(0.0036+0.03404+0.00209) = **0.199**. Same construction gives **0.134 (+1), 0.145 (+2), 0.170 (+3)**.

I then inflate every σ by **1.12** for model misspecification, and use σ_hi = 1.12 × σ_lo to give a **right-skewed** distribution (upside risks — a Mandima-type flare, a backlog release, a new focus — are fatter than downside ones). Final σ:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.151 / 0.169 | 0.216 / 0.242 | 0.295 / 0.330 | 0.379 / 0.425 |
| cases `cumulative`, σ_lo / σ_hi | 0.151 / 0.169 | 0.162 / 0.181 | 0.191 / 0.214 | 0.223 / 0.250 |

Quantiles are m·exp(∓z_p σ) with z = 1.645, 1.282, 1.036, 0.842, 0.674, 0.524, 0.385, 0.253, 0.126 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked example (cases `new` +4, m = 245): lo90 = 245·exp(−1.645×0.379) = 245×0.5361 = **131**; lo50 = 245·exp(−0.674×0.379) = 245×0.7746 = **190**; hi50 = 245·exp(0.674×0.425) = 245×1.3317 = **326**; hi90 = 245·exp(1.645×0.425) = 245×2.0120 = 493, then bumped to **515** (below).

**The hi90 bump.** At every horizon the strict lognormal 95th percentile is raised by 4–6% to carry the *discrete* upside events the lognormal does not: a backlog or database-integration release on the scale of 2026-07-22 (+369 cases, +236 deaths in one day), a Mandima-style flare in a second zone, or a result batch from a newly seeded province. Cases `new`: 516→**540**, 462→**480**, 475→**495**, 493→**515**. Cases `cumulative` increment: 944→**975**, 1,389→**1,430**, 1,844→**1,900** (the +1 cumulative uses the same 540).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — i.e. cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and every quantile; the binding cases:

| check at +4 | Σ of `new` quantiles | `cumulative` quantile | OK |
|---|---|---|---|
| cases lo90 | 305+217+170+131 = 823 | **847** | ✓ ≥ |
| cases lo50 | 353+268+226+190 = 1,037 | **1,051** | ✓ ≥ |
| cases lo10 | 384+302+266+234 = 1,186 | **1,188** | ✓ ≥ |
| cases hi10 | 399+320+288+259 = 1,266 | **1,261** | ✓ ≤ |
| cases hi50 | 438+365+345+326 = 1,474 | **1,446** | ✓ ≤ |
| cases hi90 | 540+480+495+515 = 2,030 | **1,900** | ✓ ≤ |
| deaths lo90 | 149+105+81+63 = 398 | **408** | ✓ ≥ |
| deaths hi90 | 280+245+250+258 = 1,033 | **970** | ✓ ≤ |

The margin is small at the inner quantiles (1,186 vs 1,188) and large at the outer ones, which is exactly the signature of near-comonotone increments with a small independent noise component — the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (8,067 + 305 = 8,372 … 8,067 + 540 = 8,607; 3,901 + 149 = 4,050 … 3,901 + 280 = 4,181).

### 7.3 Deaths

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = 0.0665 (+1) rising to 0.098 (+4) on the low side, 0.075 → 0.110 on the high side. That corresponds to a 90% range on the marginal CFR of about **0.45–0.56 at +1** widening to **0.42–0.58 at +4** — against an observed weekly range of 46.7%–57.3% since August, provincial marginals of 54.1% (Ituri) and 46.3% (North Kivu) in the latest week, and North Kivu's 59.5% cumulative. Combined σ:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.165 / 0.185 | 0.230 / 0.257 | 0.308 / 0.344 | 0.391 / 0.439 |
| deaths `cumulative`, σ_lo / σ_hi | 0.165 / 0.185 | 0.177 / 0.198 | 0.206 / 0.231 | 0.238 / 0.266 |

The hi90 bump for deaths: 266→**280**, 234→**245**, 238→**250**, 245→**258** on `new`; 483→**500**, 708→**730**, 934→**970** on the cumulative increment.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **48.37%–48.58%**; +2 **48.37%–48.67%**; +3 **48.35%–48.76%**; +4 **48.34%–48.87%**. The whole grid sits within half a point of the anchor's 48.36%, inside the observed weekly marginal range, and well below the 65.9% resolved-outcome ratio. Mismatched corners (low deaths with high cases → 43.2%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **235 → 263 → 325 → 384**; `cumulative` **235 → 438 → 716 → 1,053**. As fractions of the median: `new` 0.60 → 0.85 → 1.18 → 1.57; `cumulative` 0.60 → 0.63 → 0.73 → 0.86. Deaths, 90% `new` widths: **131 → 140 → 169 → 195**.

- **+1 is the tightest**, both absolutely and relatively, because the anchor is only three days old, four consecutive clean reporting windows have closed exactly against the sitrep narratives, the laboratory positives reconcile to the unit with the case counts (so no batch is pending), and most of the confirmations that will land in the next eight days come from infections that have already occurred. It is nonetheless **not** as tight as a pure seven-day forecast would be, because the window is **8 days** and its first day is a Sunday estimated from a day-of-week factor whose historical spread is 0.677–0.976.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: the two-week measurement says 0.80, the four-week fit 0.86, the five-week fit 0.92, and the provincial build with a growing Mandima says ~0.91. Four weeks of that disagreement is a factor of (0.92/0.80)⁴ = 1.75, which is essentially the width of the +4 band.
- **Wider than last round at the far horizon in relative terms** (+4 `cumulative` 90% width 1,053 on a median increment of 1,222 = 0.86, against 1,850 on 1,781 = 1.04 last round — narrower, in fact). The narrowing is earned: the laboratory now corroborates the case trend in *both* major provinces rather than contradicting it in one, the testing contraction that fattened last round's upper tail has unwound, and the decline is three weeks old rather than one. The remaining asymmetry to the upside is Mandima, Mabalako/Beni, Tshopo's health-worker cluster and the standing backlog precedent.

## 8. Scoring the previous round

`forecasts/numbers/2026-09-22.csv` was issued from anchor **2026-09-19 (7,672 / 3,699)** with horizon +1 = **2026-09-27** over 8 days. The repo now runs to 09-26, so **seven of the eight days are realised**: cases **+395**, deaths **+202** (cumulative 8,067 / 3,901). Adding the Sunday-09-27 estimates of §4.2 (46 cases, 29 deaths) gives an estimated realisation of **≈441 cases / ≈231 deaths**, cumulative ≈8,113 / ≈3,930.

| target | prior median | prior 50% | prior 90% | realised (7 d) | est. full 8 d | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, 09-19→09-27 | 514 | 470–580 | 420–700 | **395** | **≈441** | **outside 50%, inside 90%** (≈21 above lo90; ~12th percentile) |
| DRC cases cumulative 09-27 | 8,186 | 8,142–8,252 | 8,092–8,372 | 8,067 | **≈8,113** | **outside 50%, inside 90%** |
| DRC new deaths, 09-19→09-27 | 247 | 210–298 | 180–385 | **202** | **≈231** | **inside 50%** (~37th percentile) |
| DRC deaths cumulative 09-27 | 3,946 | 3,909–3,999 | 3,879–4,084 | 3,901 | **≈3,930** | **inside 50%** |
| Marginal CFR call (0.480 at +1) | — | — | — | 202/395 = **51.1%** | ≈0.524 | **~4 pp too low** |
| Week to 09-20 (estimated at 470) | — | — | — | **475** | — | 1.1% low |
| Week to 09-27 (implied ~458) | — | — | — | — | **≈380** | 21% high |

**The round failed high by ~17% on cases** (median 514 against ≈441) — outside the 50% band, inside the 90% band, near its lower edge — while the **death call was good** (inside the 50% band), because two errors partly cancelled: the case path was too high and the CFR too low.

**Diagnosis.** Two specific judgments went wrong, both of them deliberate dampings:
1. I set Ituri at **0.95/week**, explicitly *above* every one of its own estimators (0.905–0.922) and above WHO's 0.909, on the reasoning that its flat week rested on 40% less testing at higher positivity. Ituri came in at **0.819** on the matched window — and the testing contraction reversed (volume up 12%, positivity down 6.2 points), so the premise of the adjustment was wrong.
2. I set North Kivu at **1.06 then ~0.96**, refusing to extrapolate its −47% week. It came in at **0.810** — a second week of decline. The refusal to extrapolate was directionally reasonable (0.81 is much milder than 0.53) but the *level* I chose, a small upward reversion, was not supported.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 inside the 50% band on every target; 09-15 high ~22%; 09-22 high ~17%. **Two consecutive high rounds, both caused by damping the observed decline too hard.**

**What I changed as a result.**
- The median weekly factor moves from **~0.965 to ~0.896**, and I no longer set any province *above* all of its own estimators. Ituri's non-Mandima part is carried at 0.85 (vs measured 0.66) and North Kivu at 0.88 (vs measured 0.81) — damped, but by far less than last round.
- I take the **raw** current weekly level (380) rather than a log-linear fitted level above it (424). Last round's upward level adjustment was a second, independent source of the high bias.
- The **marginal CFR is raised** from 0.480/0.478/0.475/0.472 to 0.500/0.495/0.490/0.485, following the realised 51.1%.
- The provincial narrative is now built around the **sub-provincial** unit that is actually moving (Mandima), because the nine-round pattern is that my worst errors come from treating a province as a single homogeneous rate. Mandima carries the flare risk explicitly in the median, instead of being smuggled in as a generic upward damping of the whole province.
- The **upper tail is relatively narrower** than last round because the testing-contraction caveat that justified it has resolved; the residual fatness is tied to named, dated hazards rather than a general unknown.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. The last five reporting windows (08-31 → 09-26) have closed exactly, daily and provincially; I assume that continues.
- **8,067 / 3,901 belongs to reporting day 2026-09-26** (SitRep N°135), verified two ways: the CSV row and the narrative's 78 new cases and 49 new deaths against the 09-25 row. Unlike the last two rounds there is no fresher sitrep to substitute for the CSV.
- **The reporting week ending 2026-09-27 is 6/7 observed.** The Sunday-09-27 estimate of 46 cases / 29 deaths rests on a factor estimated from six Sundays spanning 0.677–0.976. If Sunday 09-27 comes in at 30 or 65, the +1 median is wrong by ±19 — well inside the 50% band, which is 85 wide.
- All seven provinces continue to be counted inside the national total as they are at the anchor. South Kivu contributes nothing (WHO SR19: its only affected zone, Miti-Murhesa, reported no case in 31 Aug – 20 Sep and its last confirmed case is dated 29 May 2026).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The ERVEBO campaign in the repository is a *front-line-worker* campaign — 4,944 health-care and front-line workers vaccinated across 12 health zones in 5 provinces as of 20 September, with the North Kivu roll-out still not started as of 26 September — and it uses a vaccine WHO says should not be used programmatically for this virus species. The experimental-treatment and post-exposure-prophylaxis cohort reported by INSP stands at 164 persons cumulatively with 139 under prophylaxis, and a therapeutic trial is under way. On population-level arithmetic alone, a few thousand vaccinated workers and a few hundred treated persons cannot shift a ~380-case/week national curve within four weeks. I record this as a **null effect within the window**, not as an assumption that such interventions are absent or ineffective — only that the evidence does not support a measurable effect on reported counts by 2026-10-25.
- **Non-pharmaceutical effects are supported and already embedded in the observed decline**, not added on top: the Matanda (Katwa) and ITAV (Butembo) treatment-centre handovers on 21 September relieved North Kivu's bed saturation (occupancy from over-saturated to 66.2% on a 308-bed denominator), and the 17% expansion in laboratory throughput improves case-finding. Because these took effect at the start of the observed week, their contribution is inside the measured 0.81 and I do not credit them again.
- Working against them, and also embedded: national contact follow-up has fallen to 74.7%; North Kivu's community-engagement workforce and 86.6% of its IPC/WASH pillar are unpaid; Ituri's burial-swab coverage slipped to 60.4% on 09-23. These are the reason my median is above the measured rate rather than at it.
- The medevacked case in Europe stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **Whether Mandima's flare grows, plateaus or is a burst of retrospective post-mortem confirmations.** It went from ~15 to ~56 cases in a week and 25 in a single day, of which a large share are community deaths — the classic signature of a chain found late. I carry it at 1.25 then a turn, but the honest range is anything from "resolves in two weeks" to "becomes a second epicentre". It is the single largest reason my median is not at the measured 0.80, and it is a major part of the upper tail.
- **Whether the ~0.81/week decline persists.** Two clean weeks at the same rate is a real signal but not proof of a sustained rate, and declines normally decelerate. The forward rate is the dominant uncertainty at +3 and +4 and I place a 90% interval of roughly [0.79, 1.03] on it.
- **North Kivu's community-alert capture.** Only 17.6%–30.9% of expected community alerts were notified on 20–21 September, with community-engagement agents unpaid for over four months and a protest recorded at a health-zone office. Its laboratory volume and positivity say the decline is real, but I cannot size how much of the province's community signal is going uncaptured.
- **The falling contact-follow-up rate (74.7% on 09-26, from 84.5% five days earlier).** I cannot convert this into either a case-count adjustment or a forward transmission adjustment; it widens the band in both directions and is not in the median.
- **Ituri's burial and swab coverage.** 13 bodies unswabbed on 09-20, 25 swab failures on 09-23, swab failures at Beni on 09-25 after a cemetery incident. Each unswabbed body removes a potential case *and* a potential death; the net effect on reported counts is downward and on the CFR roughly neutral, but I cannot size it.
- **The Sunday-09-27 estimate**, which carries directly into the +1 median (§4.2).
- **Ancillary columns of the reference series.** `national_suspected_cases_in_isolation` has captured the samples-analysed figure on 09-23/24/25 and `national_cumulative_recovered_cases` has three implausible values in the same window; `national_cumulative_suspected_cases` has been empty since 04 August and `national_cumulative_suspected_deaths` since 11 July. None is forecast, and the resolved-outcome CFR bound uses the last trustworthy pair (09-22).
- **Sub-national forecasts.** The provincial and health-zone decomposition is used to build the national path; no sub-national number is published. Haut-Uélé has only three of seven health zones reporting regularly, Bas-Uélé and Sud Ubangi notify sporadically.
- **Suspected and probable cases**, and the boundary between "no case" and "no report" in the smaller provinces.
- **True incidence and true CFR.** With ~63% of confirmed deaths ascertained post-mortem in the community, burial-swab coverage at 60–81% in Ituri, contact follow-up at 74.7% and community-alert capture in North Kivu at a fifth to a half of expected, reported counts remain a lower bound on infections and the reported CFR (48.36% cumulative; 65.9% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values non-negative integers.
- `new` at **+1 covers the 8-day bridging interval** 2026-09-27 … 2026-10-04 (`days_from_anchor` = 8); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 15 / 22 / 29).
- Cumulative quantiles ≥ anchor (8,067 cases, 3,901 deaths) at every quantile and horizon; non-decreasing across horizons at every one of the 19 quantiles — checked column by column.
- **+1 cumulative = anchor + +1 new at every quantile**: cases 8,067+305 = 8,372 … 8,067+540 = 8,607; deaths 3,901+149 = 4,050 … 3,901+280 = 4,181.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 rows; header matches the specification exactly; `country` = DRC on every row.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited with its line reference in §1.
