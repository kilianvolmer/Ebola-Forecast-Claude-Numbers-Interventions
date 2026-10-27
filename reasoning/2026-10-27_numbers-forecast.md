# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-10-27 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** everything committed in this repository as of 2026-10-27
**Output CSV:** `forecasts/numbers/2026-10-27.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — cases are holding at ~490–510 confirmed/week with a mild upward tilt, but the decisive change this round is in the deaths series: the marginal case-fatality ratio has stepped up from ~47% to ~51–55% over two weeks, and my previous round's death median is already certain to be too low.** The case level moved from 486/week (anchor 10-18) to a trailing-7 of **509** and a trailing-14 weekly rate of **493** at the new anchor (10-24); WHO AFRO's external situation report 23 (reporting through 19 October, read in `spread_summary.json` l. 1068) independently describes "renewed intensification of transmission" with **+10.4% confirmed cases over 21 days**. Against that, Ituri — 72.4% of the cumulative burden — has eased on every laboratory measure (volume +19%/day, positivity 18.23% → 14.69%, cases/day −4%), while North Kivu has accelerated (+19% cases/day). I therefore keep a **flat case median (~0.993/week sustained)** off a **higher base (495/week)**, and I raise the **marginal CFR from 0.472 to ≈0.534 at +1**, decaying to 0.516 at +4. The `+1` interval is an **8-day bridge** (2026-10-25 … 2026-11-01) because the anchor falls on a Saturday.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-10-24** (last row `DRC,2026-10-24,9964,4841,2670,,,1008,`). Every day 2026-10-09 → 2026-10-24 is populated. The only remaining blanks in the recent record are **2026-10-07 and 2026-10-08**, unchanged for three rounds |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds `latest_date: 2026-10-21` (cases 9765, deaths 4727, recovered 2618, isolation 1091). **10-22, 10-23 and 10-24 come from `insp_gap_fallbacks` / `insp_fallback`**: 10-22 = SitRep N°161 (9816/4757), 10-23 = SitRep N°162 (9876/4803), 10-24 = SitRep N°163 (`insp.cd/sitrep-n163-mve-bdbv-24-10-2026/`, 9964/4841/2670/1008). 10-20 also carried by fallback (N°159, 9704/4687). The `github_parser_conflicts` list contains **no entry after 2026-10-11**, so no conflict or override touches any confirmed-case or confirmed-death value inside the window used to set the base |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP daily reports for reporting days **2026-10-19 → 2026-10-24** (screened 2026-10-22 … 2026-10-27) and, new this round, **`2026-10-19_afro_who_reports.pdf`** screened 2026-10-22 — the first fresh WHO AFRO external situation report since 2026-10-04 |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1068) with the day-by-day INSP narrative for SitReps **N°158 → N°163** (reporting days 19–24 October) including each day's provincial case split and the community / intra-CTE split of each day's deaths, plus the **WHO AFRO SR23 passage** quoted in §4.3; Ituri provincial record (l. 2131); North Kivu provincial record (l. 6420); health-zone records for Bunia (l. 4545), Rwampara (l. 3692), Beni (l. 11814), Butembo (l. 7088), Katwa (l. 7826), Oicha (l. 10800), Mabalako (l. 21879), Mutwanga (l. 22132), Mandima (l. 17111), Mambasa (l. 14335), Lita (l. 13334), Nizi (l. 9150), Aru (l. 10517), Tchomia (l. 14841), Nia-Nia (l. 15798), Musienene (l. 16542), Isiro (l. 20342), Wamba (l. 17479); Haut-Uélé (l. 18142), Tshopo (l. 18743), Kabondo (l. 21010) |
| `data/npi-summaries/npi_summary.json` | **Daily national and provincial laboratory volume and positivity through 24 October (l. 3966)** — the central quantitative input; alerts and verification through 24 October (l. 938); national contact follow-up (l. 2070); safe-burial alerts, completion and swabbing in Ituri (l. 3043) and North Kivu (l. 15261); isolation / CTE admissions, discharges and bed occupancy (l. 6320); points-of-entry screening (l. 8191); decontamination (l. 9530); the Butuhe point of control still closed (l. 19455) |
| `data/context-summaries/context_summary.json` | National contact follow-up day by day through 24 October (l. 5806), with INSP's own warning (l. 35993) that the published figures are **internally inconsistent within a single report on 23 October** (32,023/36,218 = 88.4% in the surveillance section vs 31,923/36,218 = 88.1% in the key messages) and that the national denominator is not comparable day to day |
| `data/pharma-summaries/pharma_summary.json` | ERVEBO campaign head-counts and provincial cumulatives through 24 October (l. 7927, 7459); Ituri CTE admissions, exits and recoveries for reporting days 22–24 October (l. 2395); the **persistent Ituri blood-supply shortfall, still unresolved on 24 October** (l. 4112); recovered-patient follow-up coverage (l. 4744); free-of-charge-care subsidy deficit in Haut-Uélé (l. 323) |
| `forecasts/numbers/2026-10-20.csv`, `reasoning/2026-10-20_numbers-forecast.md` | My previous round, used as a prior and scored in §8. No `prior_forecasts/` mount this session |

Latest authoritative report in repo: **INSP SitRep N°163, reporting day 2026-10-24**; latest independent cross-check: **WHO AFRO external situation report 23, 19 October 2026**.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples analysed and the resulting positivity percentages, alert and contact-follow-up head-counts and coverage rates, bed occupancy and admission/discharge counts, burial and swabbing coverage, vaccination head-counts — together with the high-level statement that no pharmaceutical intervention is operating at a scale capable of bending the national curve inside the window. Where `pharma_summary.json` mixes campaign head-counts with research-programme material, I took only the head-counts and the fact that programmes are ongoing. I did not retrieve, restate, transform or reconstruct any laboratory, sampling, diagnostic, pathogen-handling, clinical-treatment, dosing or study-design detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate and ignored the rest.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-September = 31+28+31+30+31+30+31+31+30 = **273**.
- 2026-10-18 → day-of-year 273+18 = 291; (291−1) mod 7 = 290 mod 7 = 290−287 = 3; Thu+3 = **Sunday** ✓ (matches last round).
- 2026-10-24 → day 297; (297−1) mod 7 = 296−294 = 2; Thu+2 = **Saturday** ✓.
- 2026-10-27 → day 300; 299 mod 7 = 299−294 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).
- Cumulative days to end-October = 273+31 = **304**. 2026-11-01 → day 305; 304 mod 7 = 304−301 = 3 → **Sunday** ✓. 11-08 → day 312; 311−308 = 3 → Sunday ✓. 11-15 → day 319; 318−315 = 3 → Sunday ✓. 11-22 → day 326; 325−322 = 3 → Sunday ✓.

So the first four Sundays strictly after 2026-10-27 are **11-01, 11-08, 11-15, 11-22**, matching the contract.

**Anchor.** `anchor_date` = **2026-10-24** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **9,964 confirmed cases** and **4,841 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-10-24,9964,4841,2670,,,1008,`; the metadata `insp_fallback` block for 2026-10-24 (SitRep N°163, `insp.cd/sitrep-n163-mve-bdbv-24-10-2026/`) with `national_cumulative_confirmed_cases: "9964"`, `..._deaths: "4841"`; and the N°163 narrative in `spread_summary.json` l. 1068 — *"88 new confirmed cases in three provinces — Ituri (44), Nord-Kivu (39) and Haut-Uélé (5) — with 26 community deaths confirmed by post-mortem swab (14 in Nord-Kivu, 11 in Ituri and 1 in Haut-Uélé) and 12 deaths of confirmed cases in treatment centres (6 in Ituri and 6 in Nord-Kivu), for 38 confirmed deaths on the day. Of 512 samples analysed, 88 (17.2%) were positive … Cumulative national totals reach 9964 confirmed cases and 4841 confirmed deaths (case fatality 48.6%), with 66 of 178 health zones (37.1%) affected across eight provinces."* Reported cumulative CFR 4,841/9,964 = **48.58%**, matching INSP's printed 48.6% ✓. Arithmetic closure: 9,876 + 88 = 9,964 ✓ and 4,803 + 38 = 4,841 ✓.

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-11-01 | **8** | 10-25 … 11-01 inclusive — a **bridging interval one day longer than a week** (Oct has 31 days: 31−24 = 7 days to 10-31, +1 = 8) |
| +2 | 2026-11-08 | 15 | the 7 days 11-02 … 11-08 |
| +3 | 2026-11-15 | 22 | the 7 days 11-09 … 11-15 |
| +4 | 2026-11-22 | 29 | the 7 days 11-16 … 11-22 |

`cumulative` = the reported cumulative count on `horizon_date`.

**Consequence of the Saturday anchor.** The +1 window is 8 days and contains **two Sundays' worth of structure** relative to a Saturday-aligned week — specifically it picks up Sunday 10-25 *in addition to* the full Mon–Sun week 10-26…11-01. Sundays have recently been the single highest day (88 on 10-11, 97 on 10-18) after being the *lowest* day in September (49 on 09-27, 61 on 09-20). Because that day-of-week signature has reversed twice in six weeks and my day-of-week estimator failed low twice (§8 of the 2026-10-20 file), **I do not apply any day-of-week adjustment**. Instead I take a day-of-week-balanced base (the trailing-14 rate, which contains each weekday exactly twice) and scale it by 8/7. The extra day is absorbed into σ_L instead.

## 3. Pipeline closure: every reporting day reconciles except one

The INSP narrative in `spread_summary.json` l. 1068 gives national new confirmed cases and deaths for every reporting day 10-19 → 10-24. Combined with the CSV cumulatives:

| day | SitRep | national new cases (narrative) | cum. cases (CSV) | implied daily (CSV) | new deaths (narrative: community + CTE) | cum. deaths (CSV) | implied daily (CSV) |
|---|---|---|---|---|---|---|---|
| 10-18 (Sun) | N°157 | 97 | 9,552 | 97 | 41 (30+11) | 4,602 | 41 |
| 10-19 (Mon) | N°158 | 85 (Ituri 43, NK 33, HU 6, Tshopo 2, N-Ubangi 1) | 9,637 | **85** | 44 (29+15: CTE Ituri 10, NK 4, HU 1) | 4,646 | **44** |
| 10-20 (Tue) | N°159 | 67 (Ituri 37, NK 29, Tshopo 1) | 9,704 | **67** | 41 (23+18: CTE Ituri 14, HU 3, NK 1) | 4,687 | **41** |
| 10-21 (Wed) | N°160 | **71** (Ituri 40, NK 27, HU 4) | 9,765 | **61** ⚠ | **41** (23+18) | 4,727 | **40** ⚠ |
| 10-22 (Thu) | N°161 | 51 (Ituri 27, NK 20, HU 4) | 9,816 | **51** | 30 (12+18) | 4,757 | **30** |
| 10-23 (Fri) | N°162 | 60 (NK 29, Ituri 28, HU 2, Tshopo 1) | 9,876 | **60** | 46 (31+15) | 4,803 | **46** |
| 10-24 (Sat) | N°163 | 88 (Ituri 44, NK 39, HU 5) | 9,964 | **88** | 38 (26+12) | 4,841 | **38** |

Checks, all by hand:
- **Daily closure holds on five of the six days:** 9,552+85 = 9,637 ✓; 9,637+67 = 9,704 ✓; 9,765+51 = 9,816 ✓; 9,816+60 = 9,876 ✓; 9,876+88 = 9,964 ✓. Deaths: 4,602+44 = 4,646 ✓; 4,646+41 = 4,687 ✓; 4,727+30 = 4,757 ✓; 4,757+46 = 4,803 ✓; 4,803+38 = 4,841 ✓.
- **The one disagreement with the series — 2026-10-21.** N°160 states 71 new cases (Ituri 40 + NK 27 + HU 4 = 71, and 71 of 580 samples = 12.24%, matching its printed 12.3%) but prints the cumulative as **9,765**; 9,704 + 71 = 9,775, so the sitrep is internally inconsistent by **10 cases**. The GitHub feed (metadata `latest_date: 2026-10-21, latest_value: 9765`) carries the printed cumulative, and the series re-converges from 10-22 onward. The same day is off by one on deaths (23+18 = 41 vs the series' 40). **Per the data-discipline rule the `data/processed/` series governs**: I use 61 cases and 40 deaths for 10-21. The alternative narrative reading would put the 6-day case total at 422 rather than 412 (+2.4%) and the death total at 240 rather than 239. I record both and note below where the difference matters (it shifts the base level by under 1%, i.e. nothing at the stated precision).
- **Six-day totals (series):** cases 85+67+61+51+60+88 = **412**; deaths 44+41+40+30+46+38 = **239**. Cross-checked against the cumulatives: 9,964 − 9,552 = **412** ✓; 4,841 − 4,602 = **239** ✓.
- **Provincial closure 10-19…10-24 (narrative basis):** Ituri 43+37+40+27+28+44 = **219**; North Kivu 33+29+27+20+29+39 = **177**; Haut-Uélé 6+0+4+4+2+5 = **21**; Tshopo 2+1+0+0+1+0 = **4**; Nord-Ubangi **1**. Sum 219+177+21+4+1 = **422**, i.e. the narrative total — consistent internally, 10 above the series for the reason above.
- **Independent cross-check.** WHO AFRO external situation report 23 (reporting through 19 October) states cumulative national totals of **9,637 confirmed cases and 4,646 confirmed deaths (CFR 48.2%)** — **exactly** the 10-19 row of the series. This is the first fresh WHO AFRO cross-check since 2026-10-04 and it matches to the unit.

## 4. Reporting artefacts identified and how they were handled

**4.1 No backlog dump, reclassification or harmonisation in the window.** A full-text search of `spread_summary.json` for backlog / retrospective / reclassification / harmonisation / consolidation language returns 42 matches, **every one of them dated June–August 2026** (the July laboratory backlog, the 24–26 July consolidations, the August Katwa and Haut-Uélé death harmonisations). Nothing in September or October. Daily closure is exact except for the single 10-21 inconsistency. The precedent for a discrete release remains 2026-07-22 (+369 confirmed cases and +236 deaths in one day); it is carried only in the `hi90` bump (§7.1).

**4.2 The 10-21 inconsistency is the largest narrative/series gap I have recorded.** Ten cases is 1.6% of a week. It is confined to one day, cancels by 10-22, and does not move any forecast value at the stated precision — but it is the reason σ_L does not fall this round despite the WHO AFRO match.

**4.3 Testing volume is still expanding and positivity has now turned down.** From `npi_summary.json` l. 3966, national samples analysed and positives:

| day | samples | positives | positivity | Ituri (samples / pos) | North Kivu (samples / pos) |
|---|---|---|---|---|---|
| 10-19 | 514 | 85 | 16.5% | 278 / 43 | 199 / 33 |
| 10-20 | 462 | 67 | 14.5% | 227 / 37 | 209 / 29 |
| 10-21 | 580 | 71 | 12.3% | 272 / 40 | 278 / 27 |
| 10-22 | 545 | 51 | 9.4% | 232 / 27 | 278 / 20 |
| 10-23 | 450 | 60 | 13.3% | 225 / 28 | 179 / 29 |
| 10-24 | 512 | 88 | 17.2% | 257 / 44 | 229 / 39 |

Six-day totals by hand: samples 514+462 = 976; +580 = 1,556; +545 = 2,101; +450 = 2,551; +512 = **3,063**. Positives 85+67+71+51+60+88 = **422**. Positivity 422/3,063 = **13.78%**, on **510.5 samples/day**.

Three consecutive matched blocks:
- **10-04…10-10:** 2,824 samples, 434 positives → 15.37%, **403.4/day**, 62.0 cases/day
- **10-12…10-18:** 3,147 samples, 487 positives → 15.48%, **449.6/day**, 69.6 cases/day
- **10-19…10-24:** 3,063 samples, 422 positives → **13.78%**, **510.5/day**, 70.3 cases/day

So over two further weeks **volume is up 13.5%/day again, positivity has fallen 1.7 points, and cases per day are essentially flat (69.6 → 70.3)**. Provincially, **Ituri**: 1,491 samples / 219 positives = **14.69%** on 248.5/day, against 1,459 / 266 = 18.23% on 208.4/day the week before — volume **+19.2%/day**, positivity **−3.5 pt**, cases/day **−4%** (38.0 → 36.5). **North Kivu**: 1,372 samples / 177 positives = **12.90%** on 228.7/day, against ≈195/day at ≈15% — volume **+17%/day**, positivity **−2 pt**, cases/day **+19%** (24.7 → 29.5).

**Per the lesson of two rounds ago I treat the positivity direction as a tiebreaker, not a driver of the median.** Its reading here is mildly downward for underlying intensity and mildly upward for reported counts (throughput still expanding at constant-to-falling yield keeps the reported count up). It therefore roughly cancels and does not move the median; it is the main reason I do **not** chase the 1.065–1.082 short-window growth estimators of §5.3.

**4.4 The detection funnel is wider and alert transmission is still incomplete.** Alerts (`npi_summary.json` l. 938): 3,184 (10-19, six provinces), 3,856 (10-20, **seven**), 3,210 (10-21, five), 3,104 (10-22, five), 4,068 (10-23, five, with 626 of North Kivu's 2,074 unverified including 972 carried over), 3,023 (10-24, **four**). Sum 20,445, mean **3,407.5/day**, against ≈3,224/day the week before. **Only four of the eight affected provinces transmitted on 10-24** — the thinnest coverage in the record I have read. Validated-as-suspect rates ran 14.0–17.5%.

**4.5 Geographic footprint has stopped widening.** The count has held at **66 of 178 health zones (37.1%) across eight provinces** on every day 10-19 → 10-24, with INSP stating "no new health zone was affected in the last 24 hours" each day. That is the first full week without a new zone since Nord-Ubangi ignited on 16 October. Ituri's share of cumulative confirmed cases continues its slow drift down: 73.2% (10-16/17) → 72.9% (10-18) → **72.4% (10-23/24)**. WHO AFRO SR23 adds that of the 66 affected zones, **50 (75.8%) reported at least one new confirmed case in the 21 days 29 September – 19 October**, and that **case incidence increased in 31 zones and decreased in 21**.

**4.6 The independent WHO AFRO read is "renewed intensification".** SR23 states: *"Nationally, 1466 confirmed cases were reported during that 21-day period compared with 1328 during 8 – 28 September (+10.4%), and 692 confirmed deaths compared with 644 (+7.5%), indicating renewed intensification of transmission."* +10.4% over 21 days is **+3.4%/week**; +7.5% is **+2.4%/week** for deaths. This is the only estimate in the repo produced outside the INSP pipeline, and it points the same way as my short-window estimators.

**4.7 Response indicators improved this week — the first clear improvement in a month.** National contacts under follow-up (`context_summary.json` l. 5806; `npi_summary.json` l. 2070): 31,725 (10-19, 77.8% seen), 33,736 (10-21, 84.8%), 28,067 (10-22, 89.1%), 36,218 (10-23, 88.4%), **37,552 (10-24, 87.1%)**. The **pool has grown ~11%** (≈33,760 → ≈37,550 at the comparable end-points) *and* the **follow-up rate has risen from ≈79% to ≈87%**, though still below INSP's 95% threshold and with Bunia-type local failures persisting (Nia-Nia 66.0%, Wamba 69.7%, Lita 70.7%, Beni 71.3%, Kalunguta 71.4% on 10-24). INSP itself flags (l. 35993) that the figures were **internally inconsistent within the single report of 23 October** and that the denominator is not comparable day to day, so I use direction only. Ituri safe burials on 10-24: 56 of 78 alerts carried out (**71.8%**), 56 bodies swabbed, 22 (28.2%) not carried out with resistance; North Kivu 53 burials against 61 alerts with 61 bodies swabbed. Points of entry: 313,576 travellers, 98% screened; the **Butuhe point of control in North Kivu remains closed since 26 September** (l. 19455).

**4.8 Care-pipeline pressure is up, and this matters for the death series.** Ituri (`npi_summary.json` l. 6320; `pharma_summary.json` l. 2395): 10-21, 151 admissions against 104 discharges → 499 hospitalized, occupancy **48%**; 10-22, 102 against 102 → 499, **49.2%**, of whom **64 critical**; 10-23, 93 against 99 → 397, **38%**; 10-24, 88 against 76 → **422 hospitalized, 40%**. North Kivu on 10-24: 156 admissions against 108 discharges → **495 under care**, 147 of them outside CTE/transit structures, overall occupancy ~83% on 10-23. National patients in isolation rose 937 (10-18) → 1,091 (10-21) → 1,130 (10-22) → 1,008 (10-24). **An Ituri blood-supply shortfall relative to CTE and hospital needs is reported as unresolved on 22, 23 and 24 October** (`pharma_summary.json` l. 4112). Recoveries rose 2,550 → 2,670 over the six days = **20.0/day**, *down* from 24.3/day the week before.

**4.9 Ascertainment has tilted further toward post-mortem detection.** Community post-mortem confirmations as a share of the day's confirmed cases: 29/85, 23/67, 23/71, 12/51, 31/60, 26/88 → **144 of 422 = 34.1%**, against **135 of 487 = 27.7%** the week before. Equivalently, confirmations among the living fell from 352/7 = **50.3/day** to 278/6 = **46.3/day** (−8%), while post-mortem confirmations rose from 19.3/day to **24.0/day** (+24%). Intra-CTE deaths rose from 86/7 = 12.3/day to 96/6 = **16.0/day** (+30%). Both components of the death count are up; one of them (the community component) is simultaneously a case count, so the two series are mechanically coupled.

## 5. Case dynamics (arithmetic)

### 5.1 Trailing-7 totals

Trailing seven-day confirmed cases, cum(d) − cum(d−7):

| ending | value | | ending | value |
|---|---|---|---|---|
| 10-18 | 9,552 − 9,066 = **486** | | 10-22 | 9,816 − 9,348 = **468** |
| 10-19 | 9,637 − 9,144 = **493** | | 10-23 | 9,876 − 9,415 = **461** |
| 10-20 | 9,704 − 9,212 = **492** | | 10-24 | 9,964 − 9,455 = **509** |
| 10-21 | 9,765 − 9,277 = **488** | | | |

Mean of the seven = (486+493+492+488+468+461+509)/7 = 3,397/7 = **485.3**. The band is 461–509 with no trend; the 509 at the anchor is the top of the band and is lifted by Sunday 10-18's 97 sitting inside it.

Daily counts over the last 14 days: 78, 68, 65, 71, 67, 40, 97, 85, 67, 61, 51, 60, 88 — and 10-11's 88 at the front. Mean of the last 6 = **68.7/day**; mean of the last 7 = 72.7/day; mean of the last 14 = **70.4/day**; mean of the last 21 = 1,420/21 = **67.6/day**.

### 5.2 Saturday-aligned weekly totals (the anchor is a Saturday)

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 09-26 | 8,067 | 395 | — |
| 10-03 | 8,544 | 477 | 1.208 |
| 10-10 | 8,978 | 434 | 0.910 |
| 10-17 | 9,455 | 477 | 1.099 |
| 10-24 | **9,964** | **509** | **1.067** |

Sunday-aligned weeks, for continuity with previous rounds: 487 (to 10-04), 463 (10-11), 486 (10-18); the week to 10-25 is 6/7 complete at 412.

### 5.3 Top-down rate estimators (all by hand)

**Log-linear fit to the five Saturday weeks** (395, 477, 434, 477, 509; x = 0…4). ln: 5.978886, 6.167516, 6.073045, 6.167516, 6.232447. Sum = 30.619410, mean **6.123882**. Deviations: −0.144996, +0.043634, −0.050837, +0.043634, +0.108565. Sxx = 10; Sxy = (−2)(−0.144996)+(−1)(0.043634)+0+(1)(0.043634)+(2)(0.108565) = 0.289992 − 0.043634 + 0.043634 + 0.217130 = **+0.507122**; slope = **+0.0507122** → **r = e^0.0507122 = 1.0520**; fitted level at x = 4: e^(6.123882+0.101424) = e^6.225306 = **505**.
Residuals about that fit: −0.043572, +0.094346, −0.050837, −0.007078, +0.007141; Σ² = 0.0018985+0.0089012+0.0025844+0.0000501+0.0000510 = **0.0134852** on 3 df → s = **0.0670** in logs.

**Saturday-week geometric means.** Over 4 steps (395 → 509): ln(1.288608) = 0.253575, /4 = 0.063394 → **1.0654/week**. Over 2 steps (434 → 509): ln(1.172811) = 0.159399, /2 = 0.079700 → **1.0830/week**. Over 3 steps from the post-trough level (477 → 509): ln(1.067086) = 0.064927, /3 = 0.021642 → **1.0219/week**.

**Day-of-week-balanced 14-day blocks** (each weekday exactly twice), expressed as weekly rates: 8,067−7,200 = 867 → 433.5 (to 09-26); 8,544−7,672 = 872 → 436.0 (10-03); 8,978−8,067 = 911 → 455.5 (10-10); 9,455−8,544 = 911 → 455.5 (10-17); 9,964−8,978 = 986 → **493.0 (10-24)**. Last step 493.0/455.5 = **1.0823/week**; over 4 steps (433.5 → 493.0): ln(1.137255) = 0.128633, /4 = 0.032158 → **1.0327/week**.

**21-day blocks**, weekly rates: 1,344/3 = 448.0 (to 10-03), 1,306/3 = 435.3 (10-10), 1,388/3 = 462.7 (10-17), 1,420/3 = **473.3 (10-24)**. Over 3 steps: ln(1.056473) = 0.054940, /3 = 0.018313 → **1.0185/week**.

**Independent estimate.** WHO AFRO SR23: +10.4% over 21 days → **1.0335/week**.

**Long-window.** Sunday 08-16 (640/week, the peak) → Sunday 10-18 (486/week) is 9 weekly steps: ln(0.759375) = −0.275254, /9 = −0.030584 → **0.9699/week**. This is the only estimator below 1, and it is dominated by the August–September decline that has clearly stopped.

So the estimators span **r ≈ 0.970 to 1.083**, with eight of nine at or above 1 and a centre of gravity around **1.02–1.04**.

### 5.4 Provincial decomposition — Ituri easing, North Kivu accelerating

| province | 7 d to 10-18 | 6 d to 10-24 (narrative) | per-day ratio | samples/day (prior wk → now) | positivity (prior wk → now) |
|---|---|---|---|---|---|
| Ituri | 266 (38.0/d) | **219 (36.5/d)** | **0.96** | 208.4 → **248.5** | 18.23% → **14.69%** |
| North Kivu | 173 (24.7/d) | **177 (29.5/d)** | **1.19** | ≈195 → **228.7** | ≈15% → **12.90%** |
| Haut-Uélé | 32 (4.6/d) | 21 (3.5/d) | 0.76 | — | — |
| Tshopo | 14 (2.0/d) | 4 (0.7/d) | 0.33 | — | — |
| Nord-Ubangi | 2 | 1 | — | — | — |
| **total** | **487 (69.6/d)** | **422 (70.3/d)** | **1.01** | 449.6 → **510.5** | 15.48% → **13.78%** |

**Ituri is the clearest easing signal in the whole dataset**: cases per day down 4% while the province analysed 19% more samples and its positivity fell 3.5 points. Its zone-level records show Bunia at 10, 9, 9, 4 cases on 10-19…10-22 (cumulative 1,927 on 10-22) and Rwampara at 4, 2, 2, 4 (cumulative 1,179) — both running at roughly half their early-October daily counts.
**North Kivu is the engine now**: 29.5 cases/day against 24.7, with Beni (13, 16, 9, 8, 10 on 10-19…10-23; cumulative 560), Mandima 15 on 10-23, Mabalako 5, Oicha 2–4, Mutwanga 2, Musienene 2, Butembo 3–4, Katwa 2–3. Its provincial record also documents **movement of a confirmed case out of Mutwanga through the Foner Kasindi point of control toward the Ugandan border** — a spread risk, not a DRC-count effect.
**The periphery has shrunk**: Haut-Uélé 4.6 → 3.5/day, Tshopo 2.0 → 0.7/day, Nord-Ubangi still 1–2/week. Together ~5/day, 7% of the national total.

### 5.5 Forward build and chosen central path

**Base level L.** Candidates at the anchor: trailing-7 = 509; trailing-14 weekly rate = 493; trailing-21 = 473; last 6 days × 7/6 = 412 × 7/6 = 480.7; mean of the last seven trailing-7s = 485.3; Saturday-week log-linear fitted = 505.

I take the **trailing-14 weekly rate (493)** as the day-of-week-balanced estimator — it contains each weekday exactly twice, so it is immune to the Sunday instability of §2 — and apply a small centring uplift: the 14-day window is centred ~3.5 days before the anchor, so at r ≈ 1.02/week the level at the anchor is 493 × 1.02^0.5 ≈ 498. Rounding between that and the mean-of-trailing-7s, I carry **L = 495/week (70.714/day)**. (Using the narrative's 422 rather than the series' 412 for the last six days would move L by under 1%; it changes no published value.)

**Scenario mixture (top-down).** Three coherent stories about the *sustained* weekly factor from L = 495:

| scenario | weight | r path | W1, W2, W3, W4 |
|---|---|---|---|
| A. Easing resumes (Ituri — 72.4% of the burden — down 4%/day on +19% testing and −3.5 pt positivity; national positivity −1.7 pt; no new health zone for a week; contact follow-up up from 79% to 87%; laboratory throughput cannot keep expanding 13%/week, and when it saturates the testing-driven component of reported counts stops) | **0.25** | 0.95, 0.93, 0.92, 0.91 | 470, 437, 402, 366 |
| B. Plateau (seven trailing-7 values in a 461–509 band with no trend; three Sunday weeks 487/463/486; cases/day 69.6 → 70.3; eight provinces, 66 zones, stable) | **0.45** | 1.00, 1.00, 0.99, 0.98 | 495, 495, 490, 480 |
| C. Continued intensification (WHO AFRO's independent "+10.4% over 21 days, renewed intensification", incidence up in 31 zones vs down in 21; North Kivu +19%/day; contact pool +11%; alerts 3,408/day; four of eight provinces failing to transmit alerts, so counts may be suppressed; Butuhe closed five weeks) | **0.30** | 1.07, 1.06, 1.05, 1.04 | 530, 561, 590, 613 |

Weighted means: W1 = 0.25(470.25)+0.45(495)+0.30(529.65) = 117.56+222.75+158.90 = **499.2**; W2 = 109.33+222.75+168.42 = **500.5**; W3 = 100.58+220.50+176.85 = **497.9**; W4 = 91.53+216.09+183.93 = **491.6**. For a right-skewed mixture the median sits below the mean, by about 1.5% at +1 widening to 2.7% at +4: **≈492, 491, 487, 478**.

**Provincial build (bottom-up).** Scaling the six-day provincial totals to a week and to the series level (×7/6 and ×412/422): Ituri 255, NK 207, HU 25, Tshopo 5, Nord-Ubangi 1, Bas-Uélé 0 → 493/week (consistent with the trailing-14 rate, as it must be).
- **Ituri** 255 at r = 0.98, 0.97, 0.96, 0.95 → **250, 242, 233, 221** (the only province with a coherent easing signal across counts, volume and positivity; damped rather than extrapolated, because I was wrong about this exact inference in the opposite direction two rounds ago)
- **North Kivu** 207 at r = 1.04, 1.03, 1.02, 1.01 → **215, 222, 226, 228** (measured 1.19 over the fortnight, damped hard because NK's weekly series 121/173/187/153/173/207 swings ±20% routinely)
- **Haut-Uélé** 25 flat → **25, 25, 25, 25**
- **Tshopo** 5 → **6, 6, 7, 7** (WHO AFRO flags "renewed upward activity"; its 6-day count of 4 is below its recent run rate)
- **Nord-Ubangi** 1 → **2, 2, 2, 2**; **Bas-Uélé** 0 → **1, 1, 1, 1** (the boundary between "no case" and "no report" is unresolved)
Build totals: 250+215+25+6+2+1 = **499**; 242+222+25+6+2+1 = **498**; 233+226+25+7+2+1 = **494**; 221+228+25+7+2+1 = **484**.

**Blend** (simple average of the two routes): (492+499)/2 = 495.5 → **496**; (491+498)/2 = 494.5 → **495**; (487+494)/2 = 490.5 → **490**; (478+484)/2 = **481**.

Implied sustained weekly factors from L = 495: 496/495 = 1.002; 495/496 = 0.998; 490/495 = 0.990; 481/490 = 0.982. Geometric mean (481/495)^(1/4): ln(0.971717) = −0.028692, /4 = −0.007173, e^−0.007173 = **0.9929/week**. That sits above the long-window geometric (0.970) and below every short-window estimator (1.018–1.083) and below WHO AFRO's 1.034. **It is a plateau, held flat deliberately against evidence that mildly favours growth**, because (i) 13.5%/week growth in laboratory throughput cannot continue for another month and part of the recent case rise is that throughput, and (ii) the largest province is easing.

**Converting to the horizons.** The +1 interval is **8 days**, so `new` at +1 = 496 × 8/7 = 566.86 → **567**. Horizons +2…+4 are 7 days each and take the weekly values directly. (Period centres are shifted ~0.2 week later than the nominal scenario weeks by the 8-day bridge; at r ≈ 0.993 that is a factor of 0.9986, i.e. under one case — ignored.)

**Median new cases: +1 = 567 (8 days), +2 = 495, +3 = 490, +4 = 481.**
**Median cumulative cases: 9,964 → 10,531 → 11,026 → 11,516 → 11,997.**

Cross-checks:
- Per-day: 567/8 = **70.9/day** at +1, against the anchor's day-of-week-balanced 70.4/day — the +1 window is a near-pure persistence forecast. +4 runs at 481/7 = 68.7/day = **97.2%** of the current rate.
- Total +4 increment 567+495+490+481 = **2,033** over 29 days = **70.1/day = 99.1%** of the anchor rate.
- Observed 29-day increment ending 10-24 = 9,964 − 7,989 (09-25) = **1,975**; my forward 29 days is 2,033, i.e. **+2.9%**. The last 29 days contain part of the late-September trough, so a small forward uplift is consistent with a flat median.
- Sanity bracket: four weeks flat at 495 ≈ 2,060 over 29 days; a sustained 0.95 gives 470+437+402+366 ≈ 1,790 (29-day-adjusted ≈ 1,857); a sustained 1.05 gives 530+561+590+613 = 2,294 (≈ 2,370). My 2,033 sits just under flat, as intended.

## 6. Deaths (arithmetic) — the substantive change this round

### 6.1 The marginal CFR has stepped up

Trailing-7 confirmed deaths, cum(d) − cum(d−7): 221 (10-18), 236 (10-19), 246 (10-20), 249 (10-21), 247 (10-22), 267 (10-23), **280 (10-24)**. Six increases in seven days, +27% over the week — this is a sustained move, not one noisy day.

Saturday-aligned weekly deaths: 202 (to 09-26), 213 (10-03), 222 (10-10), 225 (10-17), **280 (10-24)**; ratios 1.054, 1.042, 1.014, **1.244**.

Pooled windows at the anchor, and the same windows one week earlier:

| window ending 2026-10-24 | deaths | cases | marginal CFR | same window ending 2026-10-18 |
|---|---|---|---|---|
| trailing 7 d | 4,841−4,561 = **280** | 509 | **55.01%** | 45.47% |
| trailing 14 d | 4,841−4,336 = **505** | 986 | **51.22%** | 47.84% |
| trailing 21 d | 4,841−4,114 = **727** | 1,420 | **51.20%** | 47.21% |
| trailing 28 d | 4,841−3,901 = **940** | 1,897 | **49.55%** | 47.83% |
| trailing 35 d | 4,841−3,699 = **1,142** | 2,292 | **49.83%** | 47.60% |
| cumulative | 4,841 | 9,964 | **48.58%** | 48.18% |

The 14-day marginal has climbed **47.75% → 49.07% → 51.22%** over three successive weekly readings (deaths/cases: 435/911, 447/911, 505/986) — roughly **+1.7 points per week for two weeks**. Last round all the pooled windows clustered at 47.2–47.9%; they now sit at 49.6–55.0%. This is a **regime change in the reported series**, not single-week oscillation.

**Mechanism, at the population level, from the repository.**
*Composition of the death count.* Community post-mortem confirmations rose 19.3 → **24.0/day** (+24%) and intra-CTE deaths rose 12.3 → **16.0/day** (+30%); both components moved, so no single pathway explains it.
*Ascertainment tilt.* Confirmations among the living fell 50.3 → 46.3/day while post-mortem confirmations rose; the post-mortem share of all confirmations went 27.7% → **34.1%** (§4.9). Cases increasingly enter the series at death, which raises the measured marginal CFR without any change in true lethality.
*Provincial mix is **not** the explanation.* Over the four days with complete provincial death splits (10-21…10-24) I count Ituri deaths (13+14)+(5+13)+(13+9)+(11+6) = **84** on 139 Ituri cases = **60.4%**, North Kivu (8+4)+(6+5)+(17+4)+(14+6) = **64** on 115 = **55.7%**, Haut-Uélé 7 on 15. Total 155 against the series' 154 for those days (the 10-21 one-unit gap). Ituri's *measured marginal* is now higher than North Kivu's, even though Ituri's cumulative CFR (~43–44% at zone level: Bunia 33.8%, Rwampara 35.1%, Nizi 36.6%) is far below North Kivu's (Beni 67.7%, Katwa 61.1%, Butembo 59.6%). So the rise is driven by a within-province shift, chiefly in Ituri, and I do **not** credit a mix story.
*Supporting context.* Ituri carried 397–499 hospitalized patients with **64 critical on 22 October**, and INSP reports the **blood supply as insufficient relative to CTE and hospital needs on 22, 23 and 24 October** (unresolved for ten days); Ituri recoveries slowed to 20.0/day from 24.3/day; safe-burial completion ran 66–72% with resistance recorded. I use these only as high-level population-health context for a higher reported CTE death count; no clinical or operational detail is used or reconstructed.

### 6.2 Chosen death path

Two routes, deliberately reconciled rather than one trusted:
- **Level route.** Recent daily death rate: 239/6 = **39.83/day** (last 6 days), 280/7 = 40.0/day (trailing-7), 505/14 = **36.07/day** (trailing-14). A base of ≈38.9/day (272/week) × 8 days = **311** at +1.
- **CFR route.** 567 forecast cases × a marginal CFR between the trailing-7 (55.0%) and the trailing-14/21 (51.2%) — say 0.525 — gives **298** at +1.

I carry the midpoint, **+1 = 303 deaths**, i.e. 37.9/day and an implied marginal CFR of 303/567 = **53.4%**. This sits above the 14-day realised rate (36.07/day) and below the last-6-day rate (39.83/day): a median that concedes most of the observed step-up while allowing partial reversion, which is the balanced reading of a two-week trend whose latest value is also its maximum.

For +2…+4 I decay the marginal CFR about a third of the way back toward the pre-shift regime over four weeks:
- +2: 495 × 0.528 = 261.4 → **261**
- +3: 490 × 0.522 = 255.8 → **256**
- +4: 481 × 0.516 = 248.2 → **248**

**Median new deaths: 303 (8 days), 261, 256, 248.**
**Median cumulative deaths: 4,841 → 5,144 → 5,405 → 5,661 → 5,909.**

Cross-checks:
- Weekly-equivalent death rates: 303 × 7/8 = **265.1**, then 261, 256, 248. Against the trailing-7 (280) and trailing-14 (252.5) — the path sits between them and drifts down. Implied sustained weekly death factor from 272: (248/272)^(1/4) = e^(ln0.911765/4) = e^(−0.092373/4) = e^−0.023093 = **0.977/week**, against 0.993/week for cases — i.e. the marginal CFR falls about 1.6%/week, from 53.4% to 51.6%.
- Implied cumulative reported CFR: 5,144/10,531 = **48.85%**; 5,405/11,026 = **49.02%**; 5,661/11,516 = **49.16%**; 5,909/11,997 = **49.25%** — rising gently from the anchor's 48.58%, as it must while the marginal (51.6–53.4%) exceeds the cumulative. Every value is inside the observed range of pooled marginals (45.5–55.0% since September) and far below the resolved-outcome ratio 4,841/(4,841+2,670) = **64.45%** at the anchor.
- Total +4 death increment 303+261+256+248 = **1,068** on 2,033 cases = **52.5%** — consistent with the chosen marginals.
- WHO AFRO's independent 21-day death growth (+7.5% = 1.024/week) is above my 0.977 median; my scenario C covers it.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,&nbsp;&nbsp; k = 1…4

with m_k the medians of §5.5/§6.2 and three independent standard-normal shocks:

- **ξ, σ_L = 0.060** — uncertainty in the *current level* (495/week), shared identically by all four horizons. **Raised from 0.055** because (i) the **+1 bridge is 8 days, not 7**, and the extra day is a Sunday whose relative weight has flipped from lowest to highest in six weeks, so 1/8 of the +1 median rests on a day-of-week structure I explicitly refuse to model; (ii) the **10-case internal inconsistency in SitRep N°160 on 10-21** is the largest narrative/series gap in the record. Not raised further because the series is populated on every day 10-09 → 10-24, daily closure is exact on five of the six new days, and **WHO AFRO SR23 reproduces the 10-19 cumulatives (9,637 / 4,646) to the unit** — the first independent confirmation in three weeks.
- **ε, σ_r = 0.095** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. A 90% interval on r of 0.9929 × exp(±1.645 × 0.095 × 1.10) = 0.9929 × exp(±0.171906) = **[0.836, 1.180]**, which brackets every estimator in §5.3: the long-window geometric (0.970), the 21-day blocks (1.019), the post-trough Saturday geometric (1.022), the 14-day blocks over four steps (1.033), WHO AFRO (1.034), the five-week Saturday log-linear (1.052), the four-step Saturday geometric (1.065), the 14-day last step (1.082) and the two-step Saturday geometric (1.083). **Unchanged at 0.095**: the estimator spread is as wide as last round and still straddles 1.
- **η_k, σ_obs = 0.095** — independent week-to-week observation noise. **Unchanged.** The log residual scatter about the five-week Saturday fit is only 0.067, which would argue for a cut; I decline, because that low scatter is an artefact of fitting a rising line through five points, because **only four of eight provinces transmitted alert data on 10-24** and five on three other days, because North Kivu carried 626 unverified alerts on 10-23 (972 of them carried over), and because daily case counts swung 51 → 88 inside the last three days.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. With σ_L² = 0.003600, σ_obs² = 0.009025, σ_r² = 0.009025, the correlation between the +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.003600 + 0.036100)/(0.147140 × 0.396263) = 0.039700/0.058303 ≈ **0.68**, rising to (0.003600 + 12×0.009025)/(0.306349 × 0.396263) = 0.111900/0.121375 ≈ **0.92** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window** — a week that comes in high does not make the next week more likely to come in low. That is a deliberately band-widening choice, since the realised weekly log-ratios have a mildly negative lag-1 autocorrelation (1.208, 0.910, 1.099, 1.067 alternate in direction), but ten steps cannot support estimating it.

Per-horizon log-sd for `new` (cases), σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = **0.012625**:
- k=1: √(0.012625 + 0.009025) = √0.021650 = **0.147140**
- k=2: √(0.012625 + 0.036100) = √0.048725 = **0.220737**
- k=3: √(0.012625 + 0.081225) = √0.093850 = **0.306349**
- k=4: √(0.012625 + 0.144400) = √0.157025 = **0.396263**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs²):
- +2 (m = 567, 495; Σ = 1,062; w = 0.533898, 0.466102): Σwk = 1.466102, squared 2.149455; Σw² = 0.502298 → √(0.003600 + 0.019399 + 0.004533) = √0.027532 = **0.165928**
- +3 (Σ = 1,552; w = 0.365335, 0.318943, 0.315722): Σwk = 1.950387, squared 3.804009; Σw² = 0.334875 → √(0.003600 + 0.034331 + 0.003022) = √0.040953 = **0.202369**
- +4 (Σ = 2,033; w = 0.278898, 0.243483, 0.241023, 0.236596): Σwk = 2.435317, squared 5.930769; Σw² = 0.251138 → √(0.003600 + 0.053525 + 0.002266) = √0.059391 = **0.243702**
- +1 is identical to `new`.

Every σ is then inflated by **1.10** for model misspecification, and σ_hi = 1.10 × σ_lo gives a **right-skewed** distribution (upside risks — a laboratory catch-up batch, a new ignition, a backlog release, suppressed counts from the provinces that failed to transmit — are fatter than downside ones). Final σ for cases:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.161854 / 0.178039 | 0.242811 / 0.267092 | 0.336984 / 0.370682 | 0.435889 / 0.479478 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.161854 / 0.178039 | 0.182521 / 0.200773 | 0.222606 / 0.244867 | 0.268072 / 0.294879 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1, m = 567**: lo90 = 567 × exp(−1.6449 × 0.161854) = 567 × exp(−0.266233) = 567 × 0.766262 = 434.47 → **434**; lo50 = 567 × exp(−0.6745 × 0.161854) = 567 × exp(−0.109170) = 567 × 0.896577 = 508.36 → **508**; hi50 = 567 × exp(0.6745 × 0.178039) = 567 × exp(0.120087) = 567 × 1.127595 = 639.35 → **639**; hi90 = 567 × exp(1.6449 × 0.178039) = 567 × 1.340250 = 759.92 → 760, then bumped to **798**.
- **cases `new` +4, m = 481**: lo90 = 481 × exp(−1.6449 × 0.435889) = 481 × exp(−0.716997) = 481 × 0.488216 = 234.83 → **235**; median **481**; hi90 = 481 × exp(1.6449 × 0.479478) = 481 × 2.200540 = 1,058.5 → 1,058, bumped to **1,127**.
- **cases `cumulative` +3 increment, m = 1,552**: lo90 = 1,552 × exp(−1.6449 × 0.222606) = 1,552 × 0.693388 = 1,076.1 → 1,076, so cumulative = 9,964 + 1,076 = **11,040**; median 9,964 + 1,552 = **11,516**.

**The hi90 bump.** At every horizon the strict lognormal 95th percentile is raised by **5.0% (+1), 5.5% (+2), 6.0% (+3), 6.5% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up batch; a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); counts suppressed by the four-to-five-province alert transmission of 10-21…10-24 surfacing later; or a genuine new ignition (Nord-Ubangi showed on 16 October that the outbreak can still reach a new province, and SR23 records incidence rising in 31 of 66 affected zones). Cases `new`: 760→**798**, 768→**810**, 902→**956**, 1,058→**1,127**. Cases `cumulative` increment: 1,478→**1,559**, 2,322→**2,461**, 3,301→**3,516** (the +1 cumulative uses the same 798).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 434+332 = 766 | **787** | ✓ ≥ |
| cases lo10 at +2 | 556+480 = 1,036 | **1,038** | ✓ ≥ |
| cases hi10 at +2 | 580+512 = 1,092 | **1,089** | ✓ ≤ |
| cases median at +2 | 567+495 = 1,062 | **1,062** | ✓ = |
| cases lo10 at +3 | 556+480+470 = 1,506 | **1,509** | ✓ ≥ |
| cases hi10 at +3 | 580+512+513 = 1,605 | **1,601** | ✓ ≤ |
| cases lo90 at +4 | 434+332+281+235 = 1,282 | **1,308** | ✓ ≥ |
| cases lo50 at +4 | 508+420+390+358 = 1,676 | **1,697** | ✓ ≥ |
| cases lo10 at +4 | 556+480+470+455 = 1,961 | **1,966** | ✓ ≥ |
| cases median at +4 | 567+495+490+481 = 2,033 | **2,033** | ✓ = |
| cases hi10 at +4 | 580+512+513+511 = 2,116 | **2,110** | ✓ ≤ |
| cases hi50 at +4 | 639+593+629+665 = 2,526 | **2,480** | ✓ ≤ |
| cases hi90 at +4 | 798+810+956+1,127 = 3,691 | **3,516** | ✓ ≤ |
| deaths lo10 at +2 | 296+253 = 549 | **550** | ✓ ≥ |
| deaths hi10 at +2 | 311+271 = 582 | **580** | ✓ ≤ |
| deaths lo10 at +4 | 296+253+245+234 = 1,028 | **1,030** | ✓ ≥ |
| deaths hi10 at +4 | 311+271+269+264 = 1,115 | **1,111** | ✓ ≤ |
| deaths hi90 at +4 | 442+441+514+597 = 1,994 | **1,907** | ✓ ≤ |

The margin is 1–5 units at the inner quantiles and 90–180 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (9,964 + 434 = 10,398 … 9,964 + 798 = 10,762; 4,841 + 225 = 5,066 … 4,841 + 442 = 5,283).

### 7.3 Deaths

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature. **σ_CFR is raised sharply this round** — to **0.075 (+1), 0.085, 0.095, 0.105 (+4)** for `new` (from 0.058/0.070/0.082/0.092), and 0.075, 0.078, 0.084, 0.090 for the `cumulative` increment (the CFR error averages across weeks). The reason is §6.1: the marginal CFR demonstrably moved 3.4 points in one week and now sits outside the entire September–mid-October range, so I genuinely do not know whether 55% persists, 48% returns, or the climb continues. The resulting 90% range on the +1 marginal is roughly **0.464–0.616** around 0.534, and about **0.395–0.722** at +4 — wide, deliberately.

Combined σ for deaths `new`: √(σ_case,k² + σ_CFR,k²) = √0.027275 = 0.165151 (+1), √0.055950 = 0.236538 (+2), √0.102875 = 0.320742 (+3), √0.168050 = 0.409939 (+4). For the cumulative increment: √0.033616 = 0.183346 (+2), √0.048009 = 0.219110 (+3), √0.067491 = 0.259790 (+4). Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.181666 / 0.199833 | 0.260192 / 0.286211 | 0.352816 / 0.388097 | 0.450933 / 0.496026 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.181666 / 0.199833 | 0.201681 / 0.221849 | 0.241021 / 0.266123 | 0.285769 / 0.314346 |

Worked example (deaths `new` +1, m = 303): lo90 = 303 × exp(−1.6449 × 0.181666) = 303 × exp(−0.298822) = 303 × 0.741691 = 224.73 → **225**; lo50 = 303 × exp(−0.122534) = 303 × 0.884676 = 268.06 → **268**; hi50 = 303 × exp(0.134787) = 303 × 1.144292 = 346.72 → **347**; hi90 = 303 × 1.389168 = 420.92 → 421, bumped to **442**.

The hi90 bump for deaths uses the same per-horizon factors: 421→**442**, 418→**441**, 485→**514**, 561→**597** on `new`; 812→**857**, 1,270→**1,346**, 1,791→**1,907** on the cumulative increment.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **48.72%–49.09%**; +2 **48.80%–49.45%**; +3 **48.85%–49.80%**; +4 **48.86%–50.06%**. The whole grid sits between the anchor's 48.58% and ~50%, below every pooled marginal measured this round (49.6–55.0%) and far below the 64.45% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ~41%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **364 → 478 → 675 → 892**; `cumulative` **364 → 772 → 1,385 → 2,208**. As fractions of the median: `new` 0.64 → 0.97 → 1.38 → 1.85; `cumulative` increment 0.64 → 0.73 → 0.89 → 1.09. Deaths, 90% `new` widths: **217 → 271 → 371 → 479**; as fractions of the median 0.72 → 1.04 → 1.45 → 1.93.

- **+1 is the tightest, but relatively slightly wider than last round** (0.64 of the median against 0.63) because the bridge is 8 days with a Sunday of unstable weight rather than a clean Sunday-to-Sunday week. It stays tight because every reporting day in the anchor window is published, five of six close exactly, the laboratory positives match the confirmed counts day by day, WHO AFRO independently reproduces the 10-19 cumulatives, and most confirmations landing in the next eight days come from infections that have already occurred.
- **Deaths are relatively wider than cases at every horizon this round** (0.72 vs 0.64 at +1; 1.93 vs 1.85 at +4), reversing the usual ordering. That is the direct consequence of raising σ_CFR: the case level is better measured than the lethality of the reported cohort right now.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.970 (long-window geometric) against 1.083 (two-step Saturday geometric). Four weeks of that disagreement is a factor of (1.083/0.970)⁴ = 1.75; my +4 `new` 90% band spans a factor of 1,127/235 = **4.80** once observation noise and the discrete-event bump are added.

## 8. Scoring the previous round

`forecasts/numbers/2026-10-20.csv` was issued from anchor **2026-10-18 (9,552 / 4,602)** with horizon +1 = **2026-10-25** over 7 days (10-19…10-25). **No horizon has fully resolved** — the series ends 2026-10-24, so 6 of the 7 days of the +1 window are in. A partial score:

| target | prior median | prior 10% band | prior 50% band | prior 70% band | prior 90% band | realised 6 of 7 days | pro-rata (×6/7) expectation | verdict |
|---|---|---|---|---|---|---|---|---|
| DRC new cases, 10-19→10-25 | **485** | 475–496 | 435–546 | 411–582 | 373–680 | **412** (series) / 422 (narrative) | 415.7 | **cases running 0.9% below the median — effectively exact** |
| DRC new deaths, 10-19→10-25 | **229** | 224–235 | 204–260 | 192–279 | 173–328 | **239** | 196.3 | **deaths running 21.8% above the pro-rata median; already above the median with a day to go** |
| Marginal CFR call (0.472 at +1) | — | — | — | — | — | 239/412 = **58.0%** | — | **10.8 points low** |
| Base weekly level (486) | — | — | — | — | — | 6-day rate ×7/6 = 480.7; trailing-7 = 509 | — | good |
| Sustained weekly factor (0.9885) | — | — | — | — | — | realised Saturday-week factor 509/477 = **1.067** | — | low again, but inside the band |

**Verdict: the case forecast is on track to be my best of the series; the death forecast is already certain to miss high.** To land on the prior median of 485 cases, 10-25 would have to print 73 — squarely within the recent daily range of 40–97. To land on the prior median of 229 deaths, 10-25 would have to print **−10**, which is impossible: the +1 death outcome is already ≥ 239 and will exceed the median. On a typical 38-death Sunday the week lands near 277, which sits between the prior `hi60` (269) and `hi70` (279) — about the **84th percentile**, inside the 70% band but near its edge.

**Diagnosis.** The error is entirely in the marginal CFR, not in the case level and not in the case growth rate. I set 0.472 on the realised 21-day value (47.21%) and held it above the latest single week (45.5%) on the argument that single weeks oscillate ±2.5 points around a stable ~47.5% mean. That argument was correct for the whole of September and the first half of October, and wrong now: the series has made a genuine level shift, visible in the 14-day window (47.75 → 49.07 → 51.22%) and not just in the 7-day one. I also note that last round's secondary call — *"a falling marginal CFR because more cases are being detected alive"* — was exactly backwards: the living share of confirmations has since **fallen** (§4.9).

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 inside the 50% band on every target; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 inside the central 10% band on every target; 10-13 low ~17%; **10-20 cases near-exact, deaths low ~15–20%**. Of twelve scored rounds, six were low, four high, two central — no systematic directional bias, but a persistent pattern of **lagging genuine regime changes by one round**, which is what happened to the CFR this time.

**What I changed as a result.**
- **Raised the marginal CFR from 0.472 to ≈0.534 at +1**, decaying to 0.516 at +4 — anchored between the realised trailing-7 (55.0%) and trailing-14/21 (51.2%) rather than on the 21-day value alone, which is now stale.
- **Raised σ_CFR from 0.058/0.070/0.082/0.092 to 0.075/0.085/0.095/0.105**, so the death bands now carry genuine uncertainty about whether the shift persists, reverts or continues. Deaths are now the *relatively* wider of the two metrics.
- **Kept the case method unchanged** — it worked. Base from the day-of-week-balanced trailing-14 (495/week, up from 486), scenario mixture with weights shifted marginally toward growth (easing 0.25 / plateau 0.45 / growth 0.30, unchanged in weights but with the growth branch now supported by an independent WHO AFRO assessment).
- **Still no day-of-week estimator**, even though the 8-day bridge would tempt one: the Sunday weight flipped from lowest to highest within six weeks, so I widened σ_L (0.055 → 0.060) rather than modelling it.
- **Demoted the "living share" argument** that I used last round to justify a falling CFR; the data went the other way and I now read the post-mortem share as an upward force on the reported CFR.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul and 3 Oct; consolidated totals absorbed every gap, so gaps shift timing not level. The 3 Oct gap was filled retrospectively at exactly the value I derived two rounds ago, which supports that assumption.
- **9,964 / 4,841 belongs to reporting day 2026-10-24**, verified three ways (CSV row; metadata `insp_fallback` for SitRep N°163; the N°163 narrative's 88 new cases and 38 new deaths against the 10-23 row).
- **The +1 window is an 8-day bridge containing one extra Sunday.** I scale the day-of-week-balanced weekly rate by 8/7 and make no day-of-week adjustment. If the recent pattern of high Sundays persists, the +1 median is a little low; if September's pattern of low Sundays returns, it is a little high. Both are inside the band.
- **The 10-case disagreement between the N°160 narrative (71 new cases) and the series-implied 61 on 2026-10-21 is immaterial** and cancels by 10-22; the same day is one death off. The `data/processed/` series governs. Using the narrative instead would raise the base level by under 1%.
- 2026-10-07 and 2026-10-08 remain blank in the series; their contribution is fully captured by the 10-09 cumulative, and they lie outside every window used to set the base level or the CFR.
- **The marginal-CFR step-up is a reported-series phenomenon**, driven by a tilt toward post-mortem ascertainment and higher intra-CTE mortality, not by an inference about true lethality. I forecast reported counts only.
- All eight provinces continue to be counted inside the national total as they are at the anchor; South Kivu contributes nothing; Nord-Ubangi and Bas-Uélé contribute a handful.
- Positive re-samplings continue to be excluded from "new confirmed cases".
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The ERVEBO campaign in the repository is a frontline-provider programme: Ituri's cumulative stands at **1,311 (21 Oct) → 1,502 (22 Oct) → 1,613 (23 Oct)** persons vaccinated (`pharma_summary.json` l. 7927), against a national campaign cumulative reported in early October around **6,900–8,500** across all provinces; North Kivu and Bas-Uélé did not transmit vaccination data on 23 October, and Tshopo is reported stocked out amid strong community demand. Several research programmes are recorded as ongoing in Ituri; I take only the fact of their existence and their head-counts, not their design. Against a national curve running at ~495 confirmed cases a week in a population of millions, a few thousand vaccinated frontline providers cannot shift reported counts by 2026-11-22 on population-level arithmetic alone. I record this as a **null effect within the window** — not as an assumption that such interventions are absent or ineffective, only that the evidence does not support a measurable effect on reported counts at these horizons.
- **Non-pharmaceutical effects are supported and, on net, mildly favourable this round — and are already embedded in the observed data.** Working downward: laboratory volume up 13.5%/day with positivity down 1.7 points; contact follow-up up from ~79% to ~87% on an 11% larger pool; no new health zone for a full week; 98% screening at 313,576 traveller passages; household and facility decontamination running at 84–100% in Ituri and Haut-Uélé. Working upward, and also already in the measured 412: alert transmission from only four to five of eight provinces on four of six days; 626 unverified North Kivu alerts on 10-23; Ituri safe-burial completion 66–72% with resistance; the Butuhe point of control closed five weeks; documented movement of a confirmed case toward the Ugandan border; a confirmed case absconding from a Haut-Uélé treatment centre; a free-of-charge-care subsidy deficit in the seven most affected Haut-Uélé zones. I do not credit or debit any of these a second time on top of the observed data; together they are why my median is a plateau rather than the mild growth the rate estimators favour.
- The medevacked case in Europe and the single Kenyan exportation stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **The sign of the sustained weekly case rate.** Nine estimators span 0.970 to 1.083 and eight are above 1, but the only one above 1 that is *not* built on the last five weeks is WHO AFRO's 1.034. The Saturday-week series 395/477/434/477/509 contains a trough (395) and a peak (509) in five points. I cannot distinguish "plateau" from "slow growth" with the data available; my median of 0.993 is a decision under genuine ambiguity, and σ_r = 0.095 is sized to say so.
- **Whether the marginal-CFR step-up persists.** It is two weeks old on the 14-day window and one week old on the 7-day one. It could be a durable ascertainment shift, a transient cohort effect (patients admitted in mid-October dying now), or partly an artefact of the 10-21 reporting inconsistency. I split the difference and widened σ_CFR by ~30%; that is the weakest single judgement in this round.
- **How much of the reported case level is testing scale-up.** National throughput has risen 403 → 450 → 510 samples/day over three weeks while positivity fell 15.37% → 15.48% → 13.78%. If throughput keeps expanding, reported counts keep rising independently of incidence; if it saturates near 510/day, they flatten. I cannot forecast laboratory capacity from the aggregates in the repository, and I did not try.
- **Whether Ituri's easing is real.** Cases/day −4% on +19% samples with positivity −3.5 points is the textbook signature of genuine easing, but I made the equivalent inference two rounds ago and was wrong within a week. I therefore damp Ituri to r = 0.98–0.95 rather than extrapolating the measured ratio.
- **North Kivu's trajectory.** Weekly 121, 173, 187, 153, 173, ~207, with single days at 48 (10-18) and 39 (10-24) against 9 (10-17) and 14 (10-16). Anything from 0.85 to 1.30 is consistent with its own history. I carry 1.01–1.04.
- **Why Ituri's measured marginal CFR (60.4% over 10-21…10-24) now exceeds North Kivu's (55.7%)** when its cumulative CFR is 20 points lower. I record the arithmetic and decline to explain it; it is why I do not use a provincial-mix model for deaths.
- **The comparability of the contact-follow-up figures.** INSP's own report of 23 October is internally inconsistent (88.4% in one section, 88.1% in another, on the same denominator), and the national denominator moved from 28,067 across five provinces to 36,218 across five to 37,552 within three days. I use only the direction of the pool size and of the rate.
- **Incomplete provincial alert transmission on four of the last six days**, including only four of eight provinces on 10-24. Daily case totals on those days look normal, so I assume case notification was unaffected — but this is an assumption, and it is part of why the distribution is right-skewed.
- **Nord-Ubangi and Bas-Uélé.** One and zero confirmed cases respectively in the last six days, with 210 alerts left unclassified in Nord-Ubangi on 10-20. I carry 1–2/week each; that is a guess within an order of magnitude.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With 34.1% of confirmations now arriving post-mortem, burial completion at 66–72% with recorded resistance, contact follow-up at ~87% against a 95% threshold and local zones at 66–71%, reported counts remain a lower bound on infections, and the reported CFR (48.58% cumulative; 64.45% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 8-day bridging interval** 2026-10-25 … 2026-11-01 (`days_from_anchor` = 8); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 15 / 22 / 29).
- Cumulative quantiles ≥ anchor (9,964 cases, 4,841 deaths) at every quantile and horizon — the minima are 10,398 and 5,066 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 10,398 ≤ 10,751 ≤ 11,040 ≤ 11,272; cases median 10,531 ≤ 11,026 ≤ 11,516 ≤ 11,997; cases hi90 10,762 ≤ 11,523 ≤ 12,425 ≤ 13,480; deaths lo90 5,066 ≤ 5,246 ≤ 5,393 ≤ 5,508; deaths median 5,144 ≤ 5,405 ≤ 5,661 ≤ 5,909; deaths hi90 5,283 ≤ 5,698 ≤ 6,187 ≤ 6,748).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 9,964+434 = 10,398 … 9,964+798 = 10,762; deaths 4,841+225 = 5,066 … 4,841+442 = 5,283.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly; `country` = DRC on every row; `forecast_date` = 2026-10-27 and `anchor_date` = 2026-10-24 on every row.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited with its line reference in §1. All arithmetic in §3–§7 was done by hand and is shown.
