# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-10-20 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** everything committed in the repository as of 2026-10-20
**Output CSV:** `forecasts/numbers/2026-10-20.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — the easing I forecast last round did not happen; the curve is a plateau at ~480–490 confirmed cases/week and I am abandoning the declining median.** Last round I moved the median sustained weekly factor to 0.960 on a positivity signal that has since proved misleading. The eight days that have resolved since came in at **574 confirmed cases against a median of 474 (17% low, ~85th percentile of my own band)** and **266 deaths against 236 (11% low, ~73rd percentile)**. The three completed Sunday weeks now read **487 → 463 → 486**: no trend at all. Laboratory volume has risen a further 11% (403 → 450 samples/day) with **positivity essentially flat (15.37% → 15.48%)**, the contact pool has resumed growing (≈30,900 → ≈33,760), Ituri's positivity has turned *up* (17.06% → 18.23%) and Ituri bed occupancy has climbed back from 31% to 34–40%. A new, eighth province (Nord-Ubangi) ignited on 16 October. I therefore set the median sustained weekly factor to **≈0.988 — a plateau with a barely perceptible downward drift** — and carry a marginal CFR of **≈47.1%**, down from 48.5% last round, tracking the realised 21-day value.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths, 2026-05-14 → **2026-10-18** (last row `DRC,2026-10-18,9552,4602,2550,,,937,`). Every day 2026-10-09 → 2026-10-18 is present. The only remaining blanks in the recent record are **2026-10-07 and 2026-10-08** (unchanged from last round); **2026-10-03, previously a blank that I had to derive, is now populated at 8544 / 4114 — exactly the values I derived by hand last round** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds downloaded fresh this run, `latest_date: 2026-10-16` (cases 9415, deaths 4536, recovered 2522, isolation 916). **10-17 and 10-18 come from `insp_gap_fallbacks` / `insp_fallback`**: 10-17 = SitRep N°156 (`insp.cd/sitrep-n156-mve-bdbv-17-10-2026/`, 9455 / 4561 / 2530 / 925) and 10-18 = SitRep N°157 (`insp.cd/sitrep-n157-mve-bdbv-18-10-2026/`, 9552 / 4602 / 2550 / 937). 10-15 also carried by fallback (N°154, 9348 / 4510). No conflict or override touches any confirmed-case or confirmed-death value in the forecast-relevant window |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP daily reports for reporting days **2026-10-11 → 2026-10-18**, screened 2026-10-15 … 2026-10-20. **The latest WHO AFRO external situation report in the repo is still `2026-10-04_afro_who_reports.pdf` (SR21) and the latest Africa CDC file is still `2026-10-02_bundibugyo_sitrep.pdf`** — so there is **no new independent weekly cross-check this round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1033) with the day-by-day INSP narrative for SitReps **N°150 → N°157** (reporting days 11–18 October), including the provincial split of each day's new cases and the community / intra-CTE split of each day's deaths; Ituri provincial record (l. 2061); North Kivu provincial record (l. 6245); health-zone records for Bunia (l. 4410), Rwampara (l. 3587), Mongbwalu (l. 2794), Butembo (l. 6888), Katwa (l. 7596), Nyankunde (l. 5237); the **Nord-Ubangi / Wapinda records (l. 21846, 21867)** |
| `data/npi-summaries/npi_summary.json` | **Daily national and provincial laboratory volume and positivity through 18 October (l. 3826)** — the central quantitative input; alerts and verification through 18 October (l. 903); safe-burial alerts, completion and swabbing in Ituri (l. 2938); national isolation / bed-occupancy counts (l. 6125) |
| `data/context-summaries/context_summary.json` | National contact follow-up day by day through 18 October (l. 5731, with the comparability caveat at l. 34895); the Butuhe point of control closed since the 26 September security incident (l. 35547); the Bunia provider strike of 14 October (l. 16607) and the PK12 Isiro strike of 18 October (l. 36536) |
| `data/pharma-summaries/pharma_summary.json` | ERVEBO campaign totals and provincial coverage through 18 October (l. 7235, 7668); Ituri CTE admissions, exits and recoveries for reporting days 12–18 October (l. 2340); the Ituri blood-supply constraint 15–18 October (l. 4022) |
| `forecasts/numbers/2026-10-13.csv`, `reasoning/2026-10-13_numbers-forecast.md` | My previous round, used as a prior and scored in §8. No `prior_forecasts/` mount this session |

Latest authoritative report in repo: **INSP SitRep N°157, reporting day 2026-10-18**.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples analysed and the resulting positivity percentages, alert and contact-follow-up coverage, bed occupancy, burial and swabbing coverage, vaccination head-counts — together with the high-level statement that no pharmaceutical intervention is operating at a scale capable of bending the national curve inside the window. I did not retrieve, restate, transform or reconstruct any laboratory, sampling, diagnostic, pathogen-handling, clinical-treatment, dosing or trial-protocol detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate and ignored the rest.

## 2. Frame

**Day-of-week check.** 2026-01-01 is a Thursday. Day-of-year for 2026-10-18 = 31+28+31+30+31+30+31+31+30+18 = **291**; (291 − 1) mod 7 = 290 mod 7 = 3; Thu + 3 = **Sunday** ✓. So 10-19 is Monday and the contract's 2026-10-20 is a Tuesday ✓. The first four Sundays strictly after 2026-10-20 are **10-25, 11-01, 11-08, 11-15**, matching the contract.

**Anchor.** `anchor_date` = **2026-10-18** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **9,552 confirmed cases** and **4,602 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-10-18,9552,4602,2550,,,937,`; the metadata `insp_fallback` block for 2026-10-18 (SitRep N°157) with `national_cumulative_confirmed_cases: "9552"`, `..._deaths: "4602"`; and the N°157 narrative in `spread_summary.json` l. 1033 — *"97 new confirmed cases in the DRC, reported from three provinces — North Kivu (48), Ituri (42) and Haut-Uélé (7) — together with 41 confirmed deaths of the day (30 community deaths confirmed by post-mortem swab and 11 deaths in Ebola treatment centres: 6 in Ituri, 4 in North Kivu and 1 in Haut-Uélé). The country reaches 9,552 cumulative confirmed cases and 4,602 confirmed deaths (case fatality 48.2%)."* Reported cumulative CFR 4,602/9,552 = **48.18%**, matching INSP's printed 48.2% ✓.

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-10-25 | **7** | 10-19 … 10-25 inclusive — the bridging interval is **exactly one week** this round |
| +2 | 2026-11-01 | 14 | the 7 days 10-26 … 11-01 |
| +3 | 2026-11-08 | 21 | the 7 days 11-02 … 11-08 |
| +4 | 2026-11-15 | 28 | the 7 days 11-09 … 11-15 |

`cumulative` = the reported cumulative count on `horizon_date`.

**This is the first round in which the +1 bridging interval is exactly 7 days.** The anchor falls on a Sunday, so no day-of-week estimator is needed at all. That removes the single component that failed in each of my last two rounds (§8) and is the main reason σ_L comes down.

## 3. Pipeline closure: every reporting day reconciles

The INSP narrative in `spread_summary.json` l. 1033 gives national new confirmed cases and deaths for every reporting day 10-11 → 10-18. Combined with the CSV cumulatives:

| day | SitRep | national new cases (narrative) | cum. cases (CSV) | implied daily (CSV) | national new deaths (narrative) | cum. deaths (CSV) | implied daily (CSV) |
|---|---|---|---|---|---|---|---|
| 10-04 (Sun) | N°143 | 59 | 8,603 | 59 | 34 | 4,148 | 34 |
| 10-05 (Mon) | N°144 | 62 | 8,665 | 62 | 30 | 4,178 | 30 |
| 10-06 (Tue) | N°145 | 63 | 8,728 | 63 | 27 | 4,205 | 27 |
| 10-07 (Wed) | N°146 | 59 | *(blank)* | — | 37 | *(blank)* | — |
| 10-08 (Thu) | N°147 | 58 | *(blank)* | — | 33 | *(blank)* | — |
| 10-09 (Fri) | N°148 | 69 | 8,914 | (186 over 3 d) | 40 | 4,315 | (110 over 3 d) |
| 10-10 (Sat) | N°149 | 64 | 8,978 | 64 | 21 | 4,336 | 21 |
| 10-11 (Sun) | N°150 | 88 (Ituri 56, NK 28, HU 4) | 9,066 | **88** | 45 (37 community + 8 CTE) | 4,381 | **45** |
| 10-12 (Mon) | N°151 | 79 (Ituri 40, NK 27, HU 8, Tshopo 4) | 9,144 | **78** | 29 (18 + 11) | 4,410 | **29** |
| 10-13 (Tue) | N°152 | 68 (Ituri 41, NK 25, HU 2) | 9,212 | **68** | 31 (20 + 11) | 4,441 | **31** |
| 10-14 (Wed) | N°153 | 65 (Ituri 31, NK 28, HU 5, Tshopo 1) | 9,277 | **65** | 37 (22 + 15) | 4,478 | **37** |
| 10-15 (Thu) | N°154 | 71 (Ituri 41, NK 22, Tshopo 7, HU 1) | 9,348 | **71** | 32 (18 + 14) | 4,510 | **32** |
| 10-16 (Fri) | N°155 | 67 (Ituri 44, NK 14, HU 7, **Nord-Ubangi 2**) | 9,415 | **67** | 26 (18 + 8) | 4,536 | **26** |
| 10-17 (Sat) | N°156 | 40 (Ituri 27, NK 9, HU 2, Tshopo 2) | 9,455 | **40** | 25 (9 + 16) | 4,561 | **25** |
| 10-18 (Sun) | N°157 | 97 (NK 48, Ituri 42, HU 7) | **9,552** | **97** | 41 (30 + 11) | **4,602** | **41** |

Checks, all by hand:
- **Three-day block 10-07…10-09 closes exactly:** 8,914 − 8,728 = 186 = 59 + 58 + 69 ✓; 4,315 − 4,205 = 110 = 37 + 33 + 40 ✓. The 10-07/10-08 blanks therefore lose daily resolution, not level, and they lie outside the window I use to set the forward base.
- **2026-10-03 is now printed in the CSV at 8,544 / 4,114**, exactly the values I derived arithmetically last round (§3 of `reasoning/2026-10-13_numbers-forecast.md`). The largest unverified number in the previous analysis has been confirmed, retrospectively validating that round's weekly closure.
- **Week to 10-11 (cases):** 62+63+59+58+69+64+88 = **463**, and 9,066 − 8,603 = **463** ✓.
- **Week to 10-18 (cases):** 78+68+65+71+67+40+97 = **486**, and 9,552 − 9,066 = **486** ✓.
- **Week to 10-11 (deaths):** 30+27+37+33+40+21+45 = **233**, and 4,381 − 4,148 = **233** ✓.
- **Week to 10-18 (deaths):** 29+31+37+32+26+25+41 = **221**, and 4,602 − 4,381 = **221** ✓.
- **Provincial closure, 10-12…10-18:** Ituri 40+41+31+41+44+27+42 = **266**; North Kivu 27+25+28+22+14+9+48 = **173**; Haut-Uélé 8+2+5+1+7+2+7 = **32**; Tshopo 4+0+1+7+0+2+0 = **14**; Nord-Ubangi 0+0+0+0+2+0+0 = **2**; Bas-Uélé/South Kivu 0. Sum = 266+173+32+14+2 = **487**, against the CSV's 486 — a **one-unit discrepancy** traced in the next bullet.
- **The one disagreement with the series.** N°150 reports 88 new cases on 10-11 but prints the cumulative as **9,065**, while the CSV (GitHub feed) carries **9,066**; 8,978 + 88 = 9,066, so the sitrep's own two numbers are inconsistent by one. N°151 then prints 79 new on 10-12 against the CSV's implied 78, re-converging on 9,144. **The discrepancy is exactly one case, confined to 10-11/10-12, and it cancels by 10-12.** Per the data-discipline rule I take the `data/processed/` series as the reference (463 and 486 for the two weeks) and note the narrative's 464 / 485 alternative. It changes no forecast value at the stated precision.

## 4. Reporting artefacts identified and how they were handled

**4.1 No backlog dump, reclassification or harmonisation in the window.** A full-text search of `spread_summary.json` for backlog / retrospective / reclassification / harmonisation / consolidation language returns nothing dated after August; every match is from the June–August record. Daily, weekly and provincial closure is exact to one unit (§3). The precedent for a discrete release remains 2026-07-22 (+369 confirmed cases and +236 deaths in one day); it is carried only in the `hi90` bump (§7.1).

**4.2 The 10-17 / 10-18 weekend pattern is notification timing, not signal.** Saturday 10-17 produced **40** cases (the lowest daily count since 2026-07-06-ish levels, on 411 samples at only **9.7%** positivity and the week's lowest alert count, 2,659) and Sunday 10-18 produced **97** (500 samples, **19.4%** positivity). The two days together are 137 = **68.5/day**, bang on the week's mean of 69.4. I read 10-17 as a partial-notification day with same-week catch-up, which the weekly total already absorbs. Because the +1 window is a whole Sunday-to-Sunday week, no day-of-week adjustment is needed and none is made.

**4.3 The laboratory signal is now neutral, and that is the decisive change from last round.** From `npi_summary.json` l. 3826, national samples analysed and positives:

| day | samples | positives | positivity |
|---|---|---|---|
| 10-11 | 423 | 88 | 20.8% |
| 10-12 | 419 | 79 | 18.9% |
| 10-13 | 394 | 68 | 17.3% |
| 10-14 | 506 | 65 | 12.8% |
| 10-15 | 462 | 71 | 15.4% |
| 10-16 | 455 (Ituri 155, NK 239, HU 28, Tshopo 7, Bas-Uélé 26) | 65 (+2 Nord-Ubangi) | ≈14.7% |
| 10-17 | 411 | 40 | 9.7% |
| 10-18 | 500 | 97 | 19.4% |

Three consecutive matched weeks, computed by hand:
- **10-04…10-10:** 2,824 samples, 434 positives → **15.37%**, **403.4 samples/day**, 62.0 cases/day
- **10-05…10-11:** 311+523+393+390+431+445+423 = **2,916** samples, 62+63+59+58+69+64+88 = **463** positives → **15.88%**, **416.6/day**, 66.1 cases/day
- **10-12…10-18:** 419+394+506+462+455+411+500 = **3,147** samples, 79+68+65+71+67+40+97 = **487** positives → **15.48%**, **449.6/day**, 69.6 cases/day

So over two weeks **volume is up 11.5% (403.4 → 449.6/day), positivity is flat (15.37% → 15.48%, +0.11 pt) and cases per day are up 12.3%**. Last round the same comparison showed volume +8.7% with positivity **−1.5 pt**, and I read that as an easing underlying curve; the following week delivered +12% cases. **The positivity-direction test gave a false signal and I now demote it from a driver of the median to a tiebreaker** (§8). On this round's reading it is neutral-to-mildly-adverse: reported counts are rising because testing is scaling at constant yield, which for a *reported-count* forecast is an upward force for as long as throughput keeps expanding.

Provincially: **Ituri** 1,459 samples (227+196+244+270+155+165+202) / 266 positives = **18.23%** on 208.4/day, against 1,243 / 212 = 17.06% on 177.6/day a fortnight earlier — volume **+17.3%**, positivity **+1.2 pt**, cases/day **+25%** (30.3 → 38.0). Ituri is re-accelerating on every measure. **North Kivu** is the volatile one: 9 cases on 10-17 and 14 on 10-16 (239 samples, only **5.9%** positivity) but **48 on 10-18** — the highest provincial total of the day, ahead of Ituri for the first time in the record I read (l. 6245). Its weekly total is 173, against 187 two weeks earlier: flat, with enormous day-to-day swing.

**4.4 The detection funnel is wider again and alert reporting remains intermittent.** Alerts (`npi_summary.json` l. 903): 2,503 (10-11, six provinces), 3,098 (10-12, five), 3,140 (10-13, six), **4,048 (10-14, six)**, 3,779 (10-15, five), 3,320 (10-16, five), 2,659 (10-17, five), 3,244 (10-18, six). Mean ≈3,224/day against ≈3,100/day on complete-coverage days a fortnight ago. **Five of the eight days had only five provinces transmitting** — pure reporting noise, and the reason σ_obs is not cut further.

**4.5 Geographic spread has widened, not narrowed — a new province.** On 16 October (N°155) **Nord-Ubangi became the eighth affected province** through the newly affected **Wapinda** health zone (`spread_summary.json` l. 21846, 21867), standing at 2 confirmed cases and 1 confirmed death, 1 of its 11 zones affected. The national count moved to **66 of 178 affected health zones (37.1%)** and 246 of 3,104 health areas (7.9%). On 10-17 and 10-18 INSP reports **no new health zone in the last 24 hours**, with the count holding at 66/178. Ituri's share of cumulative confirmed cases continues to drift down: 75.0% (WHO, 10-04) → 74.1% (10-08) → 73.2% (10-16/17) → **72.9% (10-18)**. Note the published zone *denominator* has moved (151 → 167 → 178) across the record as INSP revised the at-risk list, so the percentage is not comparable over time; the numerator (66 affected zones) is.

**4.6 Response indicators moved the wrong way this week.** National contacts under follow-up (`context_summary.json` l. 5731): 32,864 (10-13), 33,264 (10-14), 35,306 (10-15), 33,125 (10-16), 35,162 (10-17), 32,744 (10-18) — mean ≈**33,760**, against ≈**30,900** over 10-02…10-09. **The contact pool has resumed growing (+9%) after a week of being flat**, which was my plateau signal last round. Follow-up rates: 77.6% (10-12), 81.8% (10-13), 78.0% (10-14), 79.2% (10-15), 79.1% (10-16), 80.0% (10-17), **76.9% (10-18)** — mean ≈79%, against ≈83% the week before, and far below the 95% threshold INSP prints each day; Ituri 69.9% and Bunia **26.0% (936 of 3,599)** on 10-18. INSP itself warns (l. 34895) that the published national rate is not comparable day to day because the set of reporting provinces changes. Safe burials in Ituri (`npi_summary.json` l. 2938): completion 80.9% (10-11), 70.8%, 69.9%, 64.9%, 59.6% (10-16), 83.1% (10-17), **57.9% (10-18)** with 21 failed burials that day; swabbing 76–82%. A provider strike for non-payment hit the **Bunia** health zone on 14 October and the **PK12 Isiro** point of control on 18 October; the **Butuhe** point of control in North Kivu has been closed since the 26 September security incident for more than three weeks.

**4.7 Bed pressure has climbed back.** Ituri bed occupancy (`npi_summary.json` l. 6125): 36.0% (10-12), 34.0% (10-13), 40.0% (10-14), 37.0% (10-16), against 30.6–35.5% a week earlier. Ituri CTE admissions (`pharma_summary.json` l. 2340): 100, 80, 88, 60, 72, **114, 104** on 10-12…10-18, against 45–81 the week before. National patients in isolation/CTE 899 (10-12), 903 (10-13), 916 (10-16). Recoveries rose from 2,356 to **2,550** over the eight days — 24.3/day, against 17.9/day the week before. The whole care pipeline is handling more people, consistent with a plateau-to-rising incidence and with a *falling* marginal CFR (more cases detected alive).

**4.8 Death-biased ascertainment persists but has eased slightly.** Community post-mortem confirmations as a share of the day's deaths: 37/45 (10-11), 18/29, 20/31, 22/37, 18/32, 18/26, 9/25, **30/41 (10-18)**. The Ituri laboratory record splits positives into living and deceased: 34 living of 56 (10-11), 30/40, 31/41, 18/31, 31/41, 34/44, 22/27, 28/42 (10-18) — summing to **228 living of 266 Ituri confirmations (85.7%)**, a high living share that mechanically depresses the *same-week* marginal CFR because those deaths, if they occur, accrue later.

## 5. Case dynamics (arithmetic)

### 5.1 Trailing-7 totals: a plateau, with the 10-15 peak already behind

Trailing seven-day confirmed cases, cum(d) − cum(d−7), using the derived cumulatives of §3 where the two blanks fall inside a window:

| ending | value | | ending | value |
|---|---|---|---|---|
| 10-10 | 8,978 − 8,544 = **434** | | 10-15 | 9,348 − 8,845 = **503** |
| 10-11 | 9,066 − 8,603 = **463** | | 10-16 | 9,415 − 8,914 = **501** |
| 10-12 | 9,144 − 8,665 = **479** | | 10-17 | 9,455 − 8,978 = **477** |
| 10-13 | 9,212 − 8,728 = **484** | | 10-18 | 9,552 − 9,066 = **486** |
| 10-14 | 9,277 − 8,787 = **490** | | | |

The trailing-7 rose from 434 to a local maximum of **503 on 10-15** and has settled at **486**. There is no trend in either direction across the eight days; the band is 477–503 apart from the 10-10 starting point.

Daily counts over the last 14 days: 62, 63, 59, 58, 69, 64, 88, 78, 68, 65, 71, 67, 40, 97. Mean of the last 7 = **69.4/day**; mean of the last 14 = **67.8/day**.

### 5.2 Sunday-ending weekly totals

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 08-16 | 5,021 | 640 | 1.137 ← peak week |
| 08-23 | 5,584 | 563 | 0.880 |
| 08-30 | 6,100 | 516 | 0.917 |
| 09-06 | 6,686 | 586 | 1.136 |
| 09-13 | 7,258 | 572 | 0.976 |
| 09-20 | 7,733 | 475 | 0.830 |
| 09-27 | 8,116 | **383** | 0.806 |
| 10-04 | 8,603 | **487** | 1.272 |
| 10-11 | 9,066 | **463** | 0.951 |
| 10-18 | **9,552** | **486** | **1.050** |

**Every value in this round's table is fully observed.** For the first time in four rounds no weekly total rests on an estimate. The last three weeks are 487, 463, 486 — mean **478.7**, coefficient of variation 2.8%. The 383 of the week to 09-27 now stands out as an isolated trough, not the start of a decline.

### 5.3 Top-down rate estimators

Log-linear fit to the last **five** Sunday weekly totals (475, 383, 487, 463, 486; x = 0…4). ln values 6.16331, 5.94803, 6.18826, 6.13773, 6.18621; mean **6.124708**; deviations +0.038602, −0.176678, +0.063552, +0.013022, +0.061502; Sxx = 10; Sxy = (−2)(0.038602) + (−1)(−0.176678) + 0 + (1)(0.013022) + (2)(0.061502) = −0.077204 + 0.176678 + 0.013022 + 0.123004 = **+0.235500**; slope = **+0.023550** → **r = e^0.02355 = 1.0238**; fitted current level e^(6.124708 + 0.04710) = e^6.171808 = **479**.
Log-linear on the last **four** (383, 487, 463, 486): mean ln 6.1150575; Sxx = 5; Sxy = (−1.5)(−0.1670275) + (−0.5)(0.0732025) + (0.5)(0.0226725) + (1.5)(0.0712025) = 0.2505413 − 0.0366013 + 0.0113363 + 0.1068038 = **+0.3320801**; slope **+0.0664160** → **r = 1.0687**; fitted level e^6.2146815 = **500**.
Log-linear on the last **three** (487, 463, 486): slope = (ln486 − ln487)/2 = (6.18621 − 6.18826)/2 = **−0.001025** → **r = 0.9990**; fitted level e^6.169708 = **478**.
Geometric mean weekly ratio over the last **eight** weekly steps (563 → 486): ln(0.863233) = −0.147085, /8 = −0.018386 → **0.9818/week**.
Over the last **six** steps (586 → 486): ln(0.829352) = −0.187113, /6 = −0.031186 → **0.9693/week**.
Over the last **four** steps (475 → 486): ln(1.023158) = +0.022894, /4 = +0.005723 → **1.0057/week**.
Matched-window ratios, free of any estimate: **Sunday-week** 463 → 486 = **1.0497**; **trailing-7 offset by seven days** 434 (to 10-10) → 477 (to 10-17) = **1.0991**; **trailing-14** 870 (to 10-04) → 949 (to 10-18) = 1.0908 over two weeks = **1.0444/week**.

Residual scatter about the five-week log-linear: fitted ln at x = 0…4 are 6.077608, 6.101158, 6.124708, 6.148258, 6.171808; residuals +0.085702, −0.153128, +0.063552, −0.010528, +0.014402; Σ² = 0.0073448 + 0.0234482 + 0.0040389 + 0.0001108 + 0.0002074 = **0.0351501** on 3 df → s = **0.1082** in logs, **down from 0.1406 last round** as the 383 outlier is absorbed.

So the top-down estimators span **r ≈ 0.969 to 1.099**, with four of seven above 1 and a centre of gravity near **1.01–1.02**. The two estimators below 1 (0.9693 and 0.9818) are the long-window geometric means, which are still carrying the August decline from 640/week; every estimator built from the last four weeks alone is at or above 1.

### 5.4 Provincial decomposition — Ituri the engine, North Kivu flat but volatile

| province | 7 d to 10-10 | 7 d to 10-17 | **7 d to 10-18** | ratio (10-10 → 10-18) | samples/day (10-04…10-10 → 10-12…10-18) | positivity (same windows) |
|---|---|---|---|---|---|---|
| Ituri | 212 | 280 | **266** | **1.255** | 177.6 → 208.4 | 17.06% → **18.23%** |
| North Kivu | 187 | 153 | **173** | 0.925 | 182.6 → ≈195 | 14.63% → ≈15% |
| Haut-Uélé | 22 | 29 | **32** | 1.455 | — | — |
| Tshopo | 10 | 14 | **14** | 1.400 | — | — |
| Bas-Uélé | 3 | 0 | **0** | — | — | — |
| Nord-Ubangi | 0 | 2 | **2** | new | — | — |
| **total** | **434** | **477** | **486 (487 by narrative)** | **1.120** | 403.4 → 449.6 | 15.37% → 15.48% |

**Ituri has reversed direction.** Its weekly series runs 242 (to 09-26), 272 (09-27…10-03), 212 (10-04…10-10), 280 (10-11…10-17), **266** (10-12…10-18): oscillating in a 212–280 band with no net trend over five weeks, but at the top of that band now, with positivity up, testing up 17% and CTE admissions up ~50%. Bunia ran 20, 16, 11, 7, —, —, 14 over the window (cumulative 1,812 on 10-10 and rising); Rwampara 1, 2, —, 8, —, —, 7 (1,167 cumulative on 10-18).
**North Kivu is flat but wildly volatile.** Weekly: 121, 173, 187, 153, **173**. The 10-18 day of **48** — its highest of the outbreak-to-date run I read, and the first day it outscored Ituri — sits two days after a 14-case day at 5.9% positivity. I treat this as high-variance noise around a flat ~170/week level rather than an inflection; Butembo (1 case on 10-18, 312 cumulative) and Katwa (5 on 10-18, 644 cumulative) are both running low and steady. Its provincial CFR remains the country's highest.
**The periphery is growing from a small base.** Haut-Uélé 22 → 32, Tshopo 10 → 14, Nord-Ubangi 0 → 2. Together 36 → 48/week: +33%, but only 10% of the national total.

### 5.5 Forward build and chosen central path

**Base level.** I take **L = 486/week** — the anchor trailing-7, Sunday-aligned, fully observed, containing no derived or estimated day. I do *not* blend it down toward the three-week mean (478.7): last round's post-mortem (§8) shows the base level was never the problem, the sustained rate was. I also do not damp it for the 10-17/10-18 swing, because that swing is entirely inside the week and the weekly total already nets it out.

**Scenario mixture (top-down).** Three coherent stories about the *sustained* weekly factor from L = 486:

| scenario | weight | r path | W1, W2, W3, W4 |
|---|---|---|---|
| A. Decline resumes (the long-window geometric means are 0.969–0.982 and still describe a nine-week downtrend from 640; sample throughput plateaus at ~450/day so the testing-driven component of the recent rise stops; the periphery's growth is from a base too small to matter; no new health zone on 10-17 or 10-18) | **0.25** | 0.94, 0.92, 0.91, 0.90 | 457, 420, 383, 344 |
| B. Plateau (three Sunday weeks at 487/463/486; positivity flat; 66 affected zones across eight provinces; contact follow-up stuck at ~79%, 16 points below threshold; burial completion swinging 58–83% with failed burials) | **0.45** | 1.00, 0.99, 0.98, 0.97 | 486, 481, 472, 457 |
| C. Continued modest growth (Ituri re-accelerating on rising positivity and +50% CTE admissions; contact pool back to +9%/week; alerts up to 3,200–4,000/day; an eighth province ignited on 10-16; Butuhe closed three weeks; strikes at Bunia and PK12 Isiro; laboratory throughput still expanding ~11%/week) | **0.30** | 1.07, 1.06, 1.05, 1.04 | 520, 551, 579, 602 |

Weighted means: W1 = 0.25(457) + 0.45(486) + 0.30(520) = 114.25 + 218.70 + 156.00 = **488.95**; W2 = 105.00 + 216.45 + 165.30 = **486.75**; W3 = 95.75 + 212.40 + 173.70 = **481.85**; W4 = 86.00 + 205.65 + 180.60 = **472.25**. For a right-skewed mixture the median sits below the mean, by about 1.5% at +1 widening to 3% at +4: **≈482, 477, 470, 458**.

**Provincial build (bottom-up), from the 7 d to 10-18:**
- **Ituri** 266 at r = 1.00, 0.99, 0.98, 0.97 → **266, 263, 258, 250**. (Measured 1.255 over a fortnight, but five weeks of 242/272/212/280/266 say the province oscillates in a band rather than trends; I hold it at the top of the band and let it drift.)
- **North Kivu** 173 at r = 1.01, 1.01, 1.00, 0.99 → **175, 177, 177, 175**. (Measured 0.925 over a fortnight but 1.13 over the last week; flat is the only defensible reading of 121/173/187/153/173.)
- **Haut-Uélé** 32 → **30, 30, 29, 28** (it has run 17–32/week for seven weeks; 32 is the top of its range, so I pull back slightly).
- **Tshopo** 14 → **13, 13, 12, 12**.
- **Bas-Uélé** 0 → **2, 2, 2, 2** (it reported 3 two weeks ago and 0 last week; the boundary between "no case" and "no report" is unresolved).
- **Nord-Ubangi** 2 → **3, 3, 3, 3** (a newly ignited zone typically reports a handful in its first weeks).
Build totals: 266+175+30+13+2+3 = **489**; 263+177+30+13+2+3 = **488**; 258+177+29+12+2+3 = **481**; 250+175+28+12+2+3 = **470**.

**Blend** (simple average of the two routes): (482+489)/2 = 485.5; (477+488)/2 = 482.5; (470+481)/2 = 475.5; (458+470)/2 = 464. I carry **W(10-25) = 485, W(11-01) = 482, W(11-08) = 475, W(11-15) = 464**.

Implied weekly ratios from L = 486: 485/486 = 0.998; 482/485 = 0.994; 475/482 = 0.985; 464/475 = 0.977. Geometric mean (464/486)^(1/4): ln(0.954733) = −0.046332, /4 = −0.011583, e^−0.011583 = **0.9885/week**. That sits above the six-week geometric mean (0.969) and the eight-step one (0.982), just below the three-week fit (0.999) and the five-week fit (1.024), and well below the matched-window ratios (1.044–1.099). **It is a plateau with a barely perceptible downward drift, not a decline.**

**Median new cases: 485, 482, 475, 464.**
**Median cumulative cases: 9,552 → 10,037 → 10,519 → 10,994 → 11,458.**

Cross-checks:
- Per-day: 485/7 = **69.3/day** at +1, against the anchor week's **69.4/day** — the +1 window is a straight persistence forecast. +4 runs at 464/7 = 66.3/day = **95.5%** of the current rate.
- Total +4 increment 1,906 over 28 days = **68.1/day = 98.1%** of the anchor rate.
- Observed 28-day increment ending 10-18 = 9,552 − 7,733 = **1,819**; my forward 28 days is 1,906, i.e. **4.8% above** the last 28 days. But the last 28 days contain the 383 trough week; the realised rate over the last **21** days is 1,436/3 = 478.7/week = 1,915 per 28 days, so my 1,906 is **0.5% below** the last-three-weeks rate. That is the comparison I weight.
- Sanity bracket: four weeks flat at 486 = **1,944**; four weeks at a sustained 0.95 = 462+439+417+396 = **1,714**; four weeks at a sustained 1.05 = 510+536+563+591 = **2,200**. My 1,906 sits just below flat, as intended.

**Why ≈0.99 and not 0.96.** Last round I chose 0.960 and the realised one-week factor from my base was 486/432 = **1.125**. Every argument I used for the decline has since weakened or reversed: positivity stopped falling, the contact pool resumed growing, Ituri turned up, a new province ignited, and the one estimator that supported a steep decline (the Mon–Sat ratio built on the then-unverified 10-03) is now moot because 10-03 has been published at exactly the derived value and the series has moved on. A median of ~0.99 is the honest reading of "three flat weeks, flat positivity on rising volume, response indicators drifting the wrong way, but a nine-week downtrend that has not yet been formally broken."

**Why not an explicit rise.** Four of the seven rate estimators are above 1, and the matched-window ratios reach 1.10. But those ratios are inflated by their *starting* point: the 7 d to 10-10 (434) was itself a local low. Measured Sunday-week to Sunday-week the last two steps are 0.951 and 1.050 — a wash. A sustained r ≥ 1.05 requires the testing scale-up (+11%/week) to continue for another month, which laboratory capacity makes unlikely. A sustained 1.00 sits near my `hi40`–`hi50` at +4; a sustained 1.05 near `hi70`.

## 6. Deaths (arithmetic)

### 6.1 Weekly deaths and the marginal CFR

| week ending | cum. deaths | weekly new | ratio | marginal CFR (deaths ÷ cases of the same week) |
|---|---|---|---|---|
| 09-13 | 3,510 | 284 | 1.029 | 284/572 = 49.7% |
| 09-20 | 3,732 | 222 | 0.782 | 222/475 = 46.7% |
| 09-27 | 3,924 | 192 | 0.865 | 192/383 = 50.1% |
| 10-04 | 4,148 | 224 | 1.167 | 224/487 = 46.0% |
| 10-11 | 4,381 | **233** | 1.040 | 233/463 = **50.3%** |
| 10-18 | **4,602** | **221** | 0.949 | 221/486 = **45.5%** |

Longer windows at the anchor, far more stable than any single week:
- trailing 7 days (10-12…10-18): 4,602 − 4,381 = **221** deaths on 486 cases = **45.47%**
- trailing 14 days (10-05…10-18): 4,602 − 4,148 = **454** on 949 = **47.84%**
- trailing 21 days (09-28…10-18): 4,602 − 3,924 = **678** on 1,436 = **47.21%**
- trailing 28 days (09-21…10-18): 4,602 − 3,732 = **870** on 1,819 = **47.83%**
- trailing 35 days: 4,602 − 3,510 = **1,092** on 2,294 = **47.60%**
- cumulative reported CFR at the anchor: 4,602/9,552 = **48.18%**
- six-week pooled: (284+222+192+224+233+221)/(572+475+383+487+463+486) = 1,376/2,866 = **48.01%**

The weekly marginal has oscillated **45.5–50.3%** since September with no trend, alternating high/low week by week (46.7, 50.1, 46.0, 50.3, 45.5) — a timing effect, because community post-mortem confirmations enter both series on the same day while intra-CTE deaths lag their own confirmations. The 14/21/28/35-day pooled values cluster tightly at **47.2–47.9%**, and they have drifted down by roughly 0.6 pt since last round (then 47.8/48.5/48.0%).

**Drivers, both directions.**
*Downward:* the living share of Ituri confirmations is **85.7%** (228 of 266, §4.8), so a larger fraction of this week's cases are being found alive and their deaths, if any, fall outside the window; recoveries accelerated to 24.3/day from 17.9/day; CTE admissions rose ~50% in Ituri, meaning more cases reach care; the latest single week printed 45.5%.
*Upward:* 30 of 41 deaths on 10-18 were still community post-mortem confirmations; Ituri safe-burial completion fell to **57.9% on 10-18** with 21 failed burials; an Ituri blood-supply constraint ran 15–18 October (resolved on 10-18 with 100 units received); a provider strike hit Bunia on 14 October; North Kivu, whose cumulative CFR is the country's highest, took 43.2% of the final day's cases.
*Counter-evidence to a mix argument:* the two provinces' *measured* marginals keep inverting relative to their cumulative ones, so I let provincial mix move the national marginal by well under a point.

I take marginal CFRs of **0.472, 0.471, 0.470, 0.469** — essentially the realised 21-day value (47.21%), a shade above it to respect the 14- and 28-day values (both 47.8%), held well above the latest single week (45.5%) because single weeks oscillate ±2.5 pt around a stable ~47.5% mean, and drifting down 0.1 pt per week for the rising living share and rising recoveries. This is **1.5 pt below last round's 0.487–0.484**, a change the realised +1 (266/574 = **46.34%**) supports.

The arithmetic:
- 485 × 0.472 = 228.92 → **+1 = 229**
- 482 × 0.471 = 227.02 → **+2 = 227**
- 475 × 0.470 = 223.25 → **+3 = 223**
- 464 × 0.469 = 217.62 → **+4 = 218**

**Median new deaths: 229, 227, 223, 218.**
**Median cumulative deaths: 4,602 → 4,831 → 5,058 → 5,281 → 5,499.**

Cross-checks:
- Per-day: 229/7 = **32.7/day**, against the anchor week's 221/7 = 31.6/day and the 14-day rate of 454/14 = **32.4/day**. The +1 median sits on the 14-day rate, not the single low week — deliberate, since 45.5% is the bottom of the oscillation.
- Weekly ratios of the death path against the anchor week's 221: 229/221 = 1.036, then 227/229 = 0.991, 223/227 = 0.982, 218/223 = 0.978 — the death curve tracks the case curve at ~0.985/week once the first step corrects the low-CFR week, as it must when the marginal is flat.
- Implied cumulative reported CFR: 4,831/10,037 = **48.13%**; 5,058/10,519 = **48.08%**; 5,281/10,994 = **48.04%**; 5,499/11,458 = **47.99%** — easing gently from the anchor's 48.18%, as it must while the marginal (~47.0–47.2%) sits below the cumulative. Every value is inside the observed weekly marginal range (45.5–50.3%) and far below the resolved-outcome ratio 4,602/(4,602 + 2,550) = **64.35%** at the anchor.
- Total +4 death increment 897 on 1,906 cases = **47.06%**, consistent with the chosen marginals.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,&nbsp;&nbsp; k = 1…4

with m_k the medians of §5.5/§6.1 and three independent standard-normal shocks:

- **ξ, σ_L = 0.055** — uncertainty in the *current level* (486/week), shared identically by all four horizons. **Lowered from 0.070** because (i) the +1 window is a clean seven days from a Sunday anchor, so **no day-of-week estimator enters the forecast at all** — the component that failed in each of my last two rounds is simply absent; (ii) every Sunday week in §5.2 is now fully observed, with the previously derived 10-03 value confirmed by publication; (iii) eight consecutive reporting days (N°150–157) reconcile to the CSV to within one unit, and the laboratory positives match the confirmed cases day by day, so no batch is pending. Not lowered further, because **there is no new independent WHO or Africa CDC cross-check this round** (latest is 10-04) and the narrative/CSV disagree by one unit on 10-11.
- **ε, σ_r = 0.095** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. A 90% interval on r of 0.9885 × exp(±1.645 × 0.095 × 1.10) = 0.9885 × exp(±0.171906) = **[0.832, 1.174]**, which brackets every estimator in §5.3: the six-step geometric (0.969), the eight-step (0.982), the three-week fit (0.999), the four-step geometric (1.006), the five-week fit (1.024), the trailing-14 per-week (1.044), the Sunday-week ratio (1.050), the four-week fit (1.069) and the offset trailing-7 ratio (1.099). **Raised slightly from 0.090**, even though the estimator spread narrowed, because my last two rounds mis-read the *sign* of the sustained rate and the realised weekly factors still swing 0.806 → 1.272 → 0.951 → 1.050. The honest statement is that I do not know the sign, only that the level is ~480.
- **η_k, σ_obs = 0.095** — independent week-to-week observation noise. **Lowered from 0.105**, sized from the 0.1082 log residual scatter about the five-week trend (§5.3, down from 0.1406), of which part is trend curvature already captured by ε. The reduction is earned: no missing sitrep, no new parser failure, every weekly total observed. It is not cut further because five of the last eight days had only five of the affected provinces transmitting alert data, two blanks (10-07/10-08) persist in the series, a 40-case Saturday sat next to a 97-case Sunday, and two provider strikes began inside the window.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. At the model σ the correlation between the +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.003025 + 0.036100)/(0.145172 × 0.395537) = 0.039125/0.057421 ≈ **0.68**, rising to (0.003025 + 12×0.009025)/(0.305409 × 0.395537) = 0.111325/0.120800 ≈ **0.92** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window** — a week that comes in high does not make the next week more likely to come in low. That is a deliberately band-widening choice, since the realised weekly log-ratios have a mildly negative lag-1 autocorrelation (0.806, 1.272, 0.951, 1.050 alternate), but nine steps cannot support estimating it.

Per-horizon log-sd for `new`, σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = 0.003025 + 0.009025 = 0.012050 and σ_r² = 0.009025:
- k=1: √(0.012050 + 0.009025) = √0.021075 = **0.145172**
- k=2: √(0.012050 + 0.036100) = √0.048150 = **0.219431**
- k=3: √(0.012050 + 0.081225) = √0.093275 = **0.305409**
- k=4: √(0.012050 + 0.144400) = √0.156450 = **0.395537**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs²):
- +2 (m = 485, 482; Σ = 967; w = 0.501551, 0.498449): Σwk = 1.498449, squared 2.245350; Σw² = 0.500004 → √(0.003025 + 0.020264 + 0.004513) = √0.027802 = **0.166739**
- +3 (Σ = 1,442; w = 0.336338, 0.334258, 0.329404): Σwk = 1.993066, squared 3.972312; Σw² = 0.333358 → √(0.003025 + 0.035855 + 0.003009) = √0.041889 = **0.204668**
- +4 (Σ = 1,906; w = 0.254459, 0.252885, 0.249213, 0.243442): Σwk = 2.481636, squared 6.158518; Σw² = 0.250071 → √(0.003025 + 0.055581 + 0.002257) = √0.060863 = **0.246705**
- +1 is identical to `new`.

Every σ is then inflated by **1.10** for model misspecification, and σ_hi = 1.10 × σ_lo gives a **right-skewed** distribution (upside risks — a laboratory catch-up batch, a new ignition, a backlog release — are fatter than downside ones). Final σ for cases:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.159689 / 0.175658 | 0.241374 / 0.265511 | 0.335950 / 0.369545 | 0.435091 / 0.478600 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.159689 / 0.175658 | 0.183413 / 0.201754 | 0.225135 / 0.247649 | 0.271376 / 0.298514 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- cases `new` +1, m = 485: lo90 = 485 × exp(−1.6449 × 0.159689) = 485 × exp(−0.262670) = 485 × 0.768996 = 372.96 → **373**; lo50 = 485 × exp(−0.6745 × 0.159689) = 485 × exp(−0.107710) = 485 × 0.897888 = 435.47 → **435**; hi50 = 485 × exp(0.6745 × 0.175658) = 485 × exp(0.118481) = 485 × 1.125787 = 546.01 → **546**; hi90 = 485 × exp(1.6449 × 0.175658) = 485 × 1.335024 = 647.49 → 647, then bumped to **680**.
- cases `new` +4, m = 464: lo90 = 464 × exp(−1.6449 × 0.435091) = 464 × exp(−0.715671) = 464 × 0.488864 = 226.83 → **227**; median **464**; hi90 = 464 × exp(1.6449 × 0.478600) = 464 × 2.197404 = 1,019.6 → 1,020, bumped to **1,086**.
- cases `cumulative` +3 increment, m = 1,442: lo90 = 1,442 × exp(−1.6449 × 0.225135) = 1,442 × 0.690500 = 995.7 → 996, so cumulative = 9,552 + 996 = **10,548**; median 9,552 + 1,442 = **10,994**.

**The hi90 bump.** At every horizon the strict lognormal 95th percentile is raised by **5.0% (+1), 5.5% (+2), 6.0% (+3), 6.5% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up batch, a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day), a repeat of the 10-17/10-18 pattern in which a partial-notification day is followed by a large catch-up that spills across a Sunday boundary, or a genuine new ignition (Nord-Ubangi showed on 16 October that the outbreak can still reach a new province). Cases `new`: 647→**680**, 746→**787**, 872→**925**, 1,020→**1,086**. Cases `cumulative` increment: 1,348→**1,422**, 2,167→**2,297**, 3,115→**3,317** (the +1 cumulative uses the same 680).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 373+324 = 697 | **715** | ✓ ≥ |
| cases lo10 at +2 | 475+468 = 943 | **945** | ✓ ≥ |
| cases hi10 at +2 | 496+498 = 994 | **992** | ✓ ≤ |
| cases median at +2 | 485+482 = 967 | **967** | ✓ = |
| cases lo10 at +3 | 475+468+455 = 1,398 | **1,402** | ✓ ≥ |
| cases hi10 at +3 | 496+498+498 = 1,492 | **1,488** | ✓ ≤ |
| cases lo90 at +4 | 373+324+273+227 = 1,197 | **1,220** | ✓ ≥ |
| cases lo50 at +4 | 435+410+379+346 = 1,570 | **1,587** | ✓ ≥ |
| cases median at +4 | 485+482+475+464 = 1,906 | **1,906** | ✓ = |
| cases hi50 at +4 | 546+577+609+641 = 2,373 | **2,331** | ✓ ≤ |
| cases hi90 at +4 | 680+787+925+1,086 = 3,478 | **3,317** | ✓ ≤ |
| deaths lo10 at +2 | 224+220 = 444 | **445** | ✓ ≥ |
| deaths hi10 at +2 | 235+235 = 470 | **469** | ✓ ≤ |
| deaths lo10 at +4 | 224+220+213+206 = 863 | **866** | ✓ ≥ |
| deaths hi10 at +4 | 235+235+234+232 = 936 | **933** | ✓ ≤ |
| deaths hi90 at +4 | 328+379+444+521 = 1,672 | **1,596** | ✓ ≤ |

The margin is 1–5 units at the inner quantiles and 150–200 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (9,552 + 373 = 9,925 … 9,552 + 680 = 10,232; 4,602 + 173 = 4,775 … 4,602 + 328 = 4,930).

### 7.3 Deaths

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = 0.058 (+1), 0.070, 0.082, 0.092 (+4) for `new`, and 0.058, 0.064, 0.070, 0.076 for the `cumulative` increment (the CFR error averages across weeks). That corresponds to a 90% range on the marginal CFR of about **0.425–0.524 at +1** widening to **0.397–0.554 at +4** — against an observed weekly range of 45.5–50.3% since September. Combined σ (before the 1.10 skew factor that produces σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.171963 / 0.189159 | 0.253359 / 0.278695 | 0.347849 / 0.382634 | 0.446706 / 0.491376 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.171963 / 0.189159 | 0.196460 / 0.216106 | 0.237938 / 0.261731 | 0.283961 / 0.312357 |

Worked example (deaths `new` +1, m = 229): lo90 = 229 × exp(−1.6449 × 0.171963) = 229 × exp(−0.282862) = 229 × 0.753624 = 172.58 → **173**; lo50 = 229 × exp(−0.115989) = 229 × 0.890485 = 203.92 → **204**; hi50 = 229 × exp(0.127588) = 229 × 1.136082 = 260.16 → **260**; hi90 = 229 × 1.364999 = 312.58 → 313, bumped to **328**.

The hi90 bump for deaths uses the same per-horizon factors: 313→**328**, 359→**379**, 418→**444**, 489→**521** on `new`; 651→**686**, 1,044→**1,107**, 1,499→**1,596** on the cumulative increment.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **48.11%–48.18%**; +2 **48.09%–48.19%**; +3 **48.02%–48.18%**; +4 **47.94%–48.16%**. The whole grid sits within a quarter-point of the anchor's 48.18%, inside the observed weekly marginal range, and well below the 64.35% resolved-outcome ratio. Mismatched corners (low deaths with high cases → 40%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **307 → 463 → 652 → 859**; `cumulative` **307 → 707 → 1,301 → 2,097**. As fractions of the median: `new` 0.63 → 0.96 → 1.37 → 1.85; `cumulative` increment 0.63 → 0.73 → 0.90 → 1.10. Deaths, 90% `new` widths: **155 → 229 → 318 → 416**.

- **+1 is the tightest, and tighter than any previous round in relative terms** (0.63 of the median, against 0.68 last round and 0.67 the round before). The reason is structural, not optimism: the bridging interval is **exactly seven days from a Sunday anchor**, so for the first time the +1 forecast contains **no estimated day** — last round 11% of the +1 median was an estimated Sunday that came in 63% above the estimate. Add eight reporting days that close exactly against the sitreps, laboratory positives that match confirmed cases daily, and the fact that most confirmations landing in the next seven days come from infections that have already occurred.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.969 (six-step geometric) against 1.099 (offset trailing-7). Four weeks of that disagreement is a factor of (1.099/0.969)⁴ = 1.63; my +4 `new` 90% band spans a factor of 1,086/227 = **4.78** once observation noise and the discrete-event bump are added.
- **Net slightly narrower than last round at the long horizons.** Last round's +4 `cumulative` 90% width was 1,694 on a median increment of 1,634 (ratio 1.04); this round it is 2,097 on 1,906 (ratio **1.10**). So in *relative* terms the +4 band is **wider**, deliberately: σ_r went up, because the lesson of the last two rounds is that I have been over-confident about the direction of the sustained rate, not about the level. The narrowing is concentrated where the evidence genuinely improved — at +1.

## 8. Scoring the previous round

`forecasts/numbers/2026-10-13.csv` was issued from anchor **2026-10-10 (8,978 / 4,336)** with horizon +1 = **2026-10-18** over 8 days (10-11…10-18). **The whole window is now realised**: cases **+574** (9,552 − 8,978), deaths **+266** (4,602 − 4,336).

| target | prior median | prior 10% band | prior 50% band | prior 70% band | prior 90% band | realised | percentile | verdict |
|---|---|---|---|---|---|---|---|---|
| DRC new cases, 10-11→10-18 | **474** | 464–485 | 422–538 | 397–576 | 358–678 | **574** | ≈**85th** | inside the 70% band, at its upper edge |
| DRC cases cumulative 10-18 | **9,452** | 9,442–9,463 | 9,400–9,516 | 9,375–9,554 | 9,336–9,656 | **9,552** | ≈85th | same |
| DRC new deaths, 10-11→10-18 | **236** | 231–242 | 209–270 | 195–291 | 175–344 | **266** | ≈**73rd** | inside the 50% band |
| DRC deaths cumulative 10-18 | **4,572** | 4,567–4,578 | 4,545–4,606 | 4,531–4,627 | 4,511–4,680 | **4,602** | ≈73rd | same |
| Marginal CFR call (0.487 at +1) | — | — | — | — | — | 266/574 = **46.34%** | — | **1.4 pt high** |
| Sunday 10-11 (estimated at 54 cases / 31 deaths) | — | — | — | — | — | **88 / 45** | — | cases **63% low**; deaths **45% low** |
| Week to 10-18 (forecast 420) | — | — | — | — | — | **486** | — | **13.6% low** |
| Derived 10-03 value (102 cases / 34 deaths) | — | — | — | — | — | **published at 8,544 / 4,114 ⇒ 102 / 34** | — | **exact** |

**Verdict: a miss on the low side on both metrics, but contained.** Both point realisations fell inside the issued 90% band, and deaths inside the 50% band; cases only just squeezed inside the 70% band. Median errors: cases **−17.4%**, deaths **−11.3%**.

**Diagnosis — where the 100-case error came from.**
1. **The day-of-week estimator failed again, and in the same direction.** I put Sunday 10-11 at 54 cases; it printed **88**. That is **34 of the 100-case shortfall (34%)**. This estimator has now failed low twice in a row (21% low on 10-03+10-04, 63% low on 10-11). Its failure mode is that it is built on five weeks of Sunday ratios in a series whose day-of-week structure is unstable (Sunday was the low day through September; it is now, on both 10-11 and 10-18, the *high* day).
2. **The sustained-rate call was wrong, and that is the larger share.** I forecast 420 for the week to 10-18; it printed **486** — **66 of the shortfall (66%)**. My median weekly factor was 0.960; the realised factor from my own base of 432 was **1.125**.
3. **The input that misled me was the positivity-direction test.** I wrote that "a flat reported count delivered on more testing at lower yield means the underlying transmission intensity is flat to easing" and made it "a formal input to the median." The following week delivered +12% cases on a further +8% testing with positivity *back up*. One week of positivity movement is not a reliable signal of direction in this series.
4. **What worked.** The marginal-CFR anchoring on long realised windows was right again (0.487 against a realised 46.3% — the smallest error of any component). The scenario-mixture construction is sound; the weights were wrong, not the structure. The hand-derivation of the blank 2026-10-03 was **exactly right** — the published value is 8,544 / 4,114, matching my 102 cases / 34 deaths to the unit.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 inside the 50% band on every target; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 inside the central 10% band on every target; **10-13 low ~17%**. Of eleven scored rounds, six were low and four high — no systematic directional bias, but a clear pattern of **chasing the most recent weekly move** and being punished when the series oscillates.

**What I changed as a result.**
- **Abandoned the declining median.** The sustained weekly factor moves from **0.960 to 0.9885**, essentially persistence. Scenario weights move from (growth 0.20 / plateau 0.45 / decline 0.35) to (**growth 0.30 / plateau 0.45 / decline 0.25**).
- **Demoted the positivity-direction test** from a formal input to the median to a tiebreaker used only when it agrees with the count data. This round it is neutral (positivity flat on rising volume), so it does not move the median at all.
- **Eliminated the day-of-week estimator from the forecast.** It is not needed because the anchor is a Sunday and the +1 interval is exactly seven days. Where I previously had to estimate 11–22% of the +1 median, I now estimate 0%.
- **Took the raw anchor week (486) as the base without blending it down.** Three rounds of post-mortems say the base level has never been the error source.
- **Lowered the marginal CFR from ~48.5% to ~47.1%**, tracking the realised 21-day value, after the +1 CFR call came in 1.4 pt high.
- **Lowered σ_L (0.070 → 0.055) and σ_obs (0.105 → 0.095)** where the evidence genuinely improved (clean 7-day bridge, all weeks observed, no missing sitrep), and **raised σ_r (0.090 → 0.095)** where it did not — my repeated failure to call the sign of the sustained rate.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul and 3 Oct; consolidated totals absorbed every gap, so gaps shift timing not level. The 3 Oct gap has now been filled retrospectively at exactly the derived value, which supports that assumption.
- **9,552 / 4,602 belongs to reporting day 2026-10-18**, verified three ways (CSV row; metadata `insp_fallback` for SitRep N°157; the N°157 narrative's 97 new cases and 41 new deaths against the 10-17 row).
- **The whole +1 window is a standard reporting week.** No estimated day enters the +1 median. If a sitrep goes missing inside 10-19…10-25 the level will still be absorbed by the next consolidated cumulative, as it has been every previous time.
- **The one-unit disagreement between the N°150 narrative (cum. 9,065) and the CSV (9,066) on 2026-10-11 is immaterial** and cancels by 10-12. The `data/processed/` series governs.
- 2026-10-07 and 2026-10-08 remain blank in the series; their contribution is fully captured by the 10-09 cumulative, and they lie outside the window used to set the base level.
- All eight provinces continue to be counted inside the national total as they are at the anchor; South Kivu contributes nothing; Nord-Ubangi contributes a handful.
- Positive re-samplings continue to be excluded from "new confirmed cases".
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The ERVEBO campaign in the repository stands at roughly **8,500 persons vaccinated across 15 health zones as of 4 October**, with the mid-October provincial cumulatives being **Ituri 1,260** (as of 17 October), **Haut-Uélé 589** (470 Isiro, 80 Pawa, 39 Wamba, as of 17 October), **Bas-Uélé 1,500 of a 13,202 target (11.4%)** with stock exhausted until 500 further doses arrived on 18 October, and — new this round — **North Kivu's compassionate campaign reaching 322 frontline providers in Beni out of a 7,105 sub-target (4.5%) as of 18 October** (`pharma_summary.json` l. 7235, 7668). These are frontline-provider campaigns of a few hundred to a few thousand people, concentrated outside or only just reaching the epicentre, against a national curve running at ~486 confirmed cases a week. On population-level arithmetic alone they cannot shift reported counts by 2026-11-15. I record this as a **null effect within the window** — not as an assumption that such interventions are absent or ineffective, only that the evidence does not support a measurable effect on reported counts at these horizons. The North Kivu campaign is new enough that I note it as a possible downward influence *beyond* the window.
- **Non-pharmaceutical effects are supported but, on net, mildly adverse this round — and are already embedded in the observed data.** Working downward: laboratory volume up 11%, recoveries up 36%, CTE admissions up ~50% so more cases reach care, no new health zone on 10-17 or 10-18. Working upward, and also already in the measured 486: the contact pool back to +9%/week with follow-up down from ~83% to ~79% (Bunia 26.0%), Ituri safe-burial completion at 57.9% with 21 failed burials on 10-18, a new eighth province, a point of control closed three weeks, and provider strikes at Bunia (14 Oct) and PK12 Isiro (18 Oct). I do not credit or debit any of these a second time on top of the observed data; together they are why my median is a plateau rather than a decline.
- The medevacked case in Europe and the single Kenyan exportation stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **The sign of the sustained weekly rate.** Seven estimators span 0.969 to 1.099 and four are above 1. The last two Sunday-week steps are 0.951 and 1.050. I cannot distinguish "plateau" from "slow decline" from "slow growth" with nine weekly observations, two of which (383 and 487) are outliers in opposite directions. My median of 0.9885 is a decision under genuine ambiguity, and σ_r = 0.095 is sized to say so.
- **How much of the recent rise is testing scale-up.** National throughput has risen 403 → 417 → 450 samples/day over three weeks at flat positivity. If throughput keeps expanding, reported counts keep rising independently of incidence; if it saturates at ~450/day, they flatten. I cannot forecast laboratory capacity from the aggregates in the repository, and I did not try.
- **North Kivu's trajectory.** Weekly 121, 173, 187, 153, 173, with a single day at 48 (10-18) two days after a day at 14 on 239 samples (5.9% positivity). Anything from 0.80 to 1.30 is consistent with its own history. I carry it flat.
- **Whether Ituri's turn upward is real or a testing artefact.** Cases +25%/fortnight on +17% samples with positivity +1.2 pt. Positivity rising alongside volume normally means genuine intensification, but I was wrong about this exact inference in the opposite direction last round, so I damp Ituri to flat rather than extrapolating 1.25.
- **Nord-Ubangi.** Two confirmed cases and one death in a single newly affected zone, roughly 700 km from the epicentre, with no transmission chain detail available at the population level in the repo. I carry 3/week, which is a guess within an order of magnitude.
- **The comparability of the contact-follow-up rate.** INSP itself states (`context_summary.json` l. 34895) that the national rate is not comparable day to day because the set of reporting provinces changes — 32,744 contacts across *seven* provinces on 10-18 against 35,162 across *six* on 10-17. I use only the direction of the pool size, not the level.
- **Incomplete provincial alert transmission on five of the last eight days.** The daily case totals on those days look normal, so I assume case notification was unaffected, but this is an assumption.
- **Whether reported cases are now capped below true incidence.** Alerts ~3,200/day, samples ~450/day: the funnel is wider than throughput. I forecast the **reported** series, so I make no median adjustment; it is part of why the distribution is right-skewed.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV. The boundary between "no case" and "no report" in Bas-Uélé (3 then 0), Tshopo and Sud-Ubangi is unresolved.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With a large share of confirmed deaths ascertained post-mortem in the community (30 of 41 on 10-18), burial completion at 58–83%, contact follow-up at ~79% and Bunia at 26%, reported counts remain a lower bound on infections, and the reported CFR (48.18% cumulative; 64.35% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 7-day bridging interval** 2026-10-19 … 2026-10-25 (`days_from_anchor` = 7); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 14 / 21 / 28).
- Cumulative quantiles ≥ anchor (9,552 cases, 4,602 deaths) at every quantile and horizon — the minima are 9,925 and 4,775 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 9,925 ≤ 10,267 ≤ 10,548 ≤ 10,772; cases median 10,037 ≤ 10,519 ≤ 10,994 ≤ 11,458; cases hi90 10,232 ≤ 10,974 ≤ 11,849 ≤ 12,869; deaths lo90 4,775 ≤ 4,932 ≤ 5,061 ≤ 5,164; deaths median 4,831 ≤ 5,058 ≤ 5,281 ≤ 5,499; deaths hi90 4,930 ≤ 5,288 ≤ 5,709 ≤ 6,198).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 9,552+373 = 9,925 … 9,552+680 = 10,232; deaths 4,602+173 = 4,775 … 4,602+328 = 4,930.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 rows; header matches the specification exactly; `country` = DRC on every row; `forecast_date` = 2026-10-20 and `anchor_date` = 2026-10-18 on every row.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited with its line reference in §1. All arithmetic in §3–§7 was done by hand and is shown.
