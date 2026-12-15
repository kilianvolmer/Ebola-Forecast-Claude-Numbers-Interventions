# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-12-15 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-12-15T06:08Z — only material already committed in this repository at that moment. No web access.
**Output CSV:** `forecasts/numbers/2026-12-15.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — last round's call was right on both metrics, and the new week says "flat, not falling".** The 12-08 round set the case level at 445/week with a −2.2%/week drift and the marginal CFR at 60.0%. Seven of the eight days of its +1 window are now published (12-06 … 12-12) and they printed **452 confirmed cases** against a pro-rata median of 437.5 (**+3.3%**) and **266 confirmed deaths** against a pro-rata 262.5 (**+1.3%**). Projected to the full eight days (≈516 cases, ≈302 deaths) both land near the 55th–62nd percentile of last round's bands. The CFR call in particular was vindicated: the realised Saturday-week marginal is **266/452 = 58.85%** against a forecast 60.0%, after the previous round had missed the ratio by 11.6 points. What has changed is the **trend**: **Ituri's six-week decline stopped** (171 → 170/week, step 0.994) and **North Kivu resumed growth** (253 → 270/week, step 1.067). Every weekly-rate estimator now sits between **0.973 and 1.009**, so I soften the drift from −2.2%/week to **−1.5%/week**, lift the base from 445 to **453/week** (trailing-7 = 452; block range 446–464), and raise σ_r because the *sign* of the national trend is now genuinely ambiguous. On deaths I track the realised ratio down from 60.0% to **≈58.6%** declining gently, and cut σ_CFR from 0.095 to **0.085** now that two consecutive weeks define the elevated regime rather than one. New this round: a **holiday-reporting variance term at +2 and +3** (the windows containing 25 December and 1 January), treated as a shift between adjacent windows rather than a level change.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-12-12** (last row `DRC,2026-12-12,13210,6598,3721,,,1082,`). **Every day 12-06 … 12-12 has a row**; no gap anywhere since 2026-11-03 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds all four live columns with `latest_date: 2026-12-12` (cases **13,210**, deaths **6,598**, recovered 3,721, isolation 1,082); the `insp_fallback` block names **SitRep N°212** (`insp.cd/sitrep-n212-mve-bdbv-12-12-2026/`) for 2026-12-12. `github_parser_conflicts` for 12-06 … 12-12 are all of the *parser-read-the-daily-not-the-cumulative* kind (e.g. parser 52 vs github 13,210 on 12-12) and `github_retained` in every case — **no harmonisation-type conflict since 2026-11-06** |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP reports for reporting days **2026-12-06 … 2026-12-12**, screened 12-09 … 12-14. The newest non-INSP item in the whole file is **AfricaCDC 2026-11-17**; newest WHO AFRO **2026-11-15**. Both are now four weeks older than the anchor |
| `data/spread-summaries/spread_summary.json` | National INSP narrative for SitReps **N°206–N°212** (daily national new cases and deaths, the community/treatment-centre death split, the provincial split, the affected-health-zone count); the Ituri and North Kivu provincial records (daily new cases, daily deaths, provincial cumulatives) |
| `data/npi-summaries/npi_summary.json` | Population-level surveillance and laboratory **aggregates only**: daily national alert volumes and validation rates (10–12 Dec); national contact-follow-up rates and contact pools (6–12 Dec); aggregate provincial sample throughput for 6–12 Dec (counts received / analysed and the resulting positivity percentages); points-of-entry traveller throughput and screening rates |
| `data/pharma-summaries/pharma_summary.json` | Population-level care-capacity head-counts and **vaccination-coverage head-counts only**: North Kivu treatment-centre bed occupancy 9–12 Dec (679, 685, 682, 673 patients; 451/562 then 448/562, ≈77–80%); numbers of persons vaccinated per day and cumulatively by province (§6.3) |
| `data/context-summaries/context_summary.json` | Pillar-level challenges and partner-support context for 6–12 Dec; front-line-worker infection counts by province (stable at 180/47/32/12/1 through 12 Dec) |
| `forecasts/numbers/2026-12-08.csv`, `reasoning/2026-12-08_numbers-forecast.md` | My previous round, used as a prior and scored in §8. **No `prior_forecasts/` mount this session**; the prior is in-repo |

Latest authoritative report in repo: **INSP SitRep N°212, reporting day 2026-12-12**. No independent cross-check exists after 2026-11-17.

**Files and records I did not read this run, and the consequence.** The four `*-summaries` JSON files hold dozens of sub-national and thematic records. I read the national INSP record, the Ituri and North Kivu provincial records, the national/provincial laboratory-throughput record, the alert and contact-follow-up records, the care-capacity record, the vaccination-coverage record and the coordination/points-of-entry context records, and no others. Every provincial figure below is derived by hand from those records; no health-zone-level number is forecast. I deliberately did **not** open the records whose `location` fields describe treatment-centre-based clinical programmes, trial sites, the Bunia blood service, or named-product case management, because such records mix population-level context with clinical and protocol material and safe separation is not reliable from the outside.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples received/analysed and the resulting positivity percentages, alert volumes, contact-follow-up percentages, bed head-counts and occupancy rates, numbers of persons vaccinated, traveller-screening rates. Where the summary files mix those aggregates with laboratory, sampling, diagnostic, pathogen-handling, clinical-care, dosing, product-specific treatment or study-design material, I used only the aggregate figure and ignored the rest; I did not retrieve, restate, transform, store or reconstruct any protocol-like implementation detail, and I did not use memory, analogy or background knowledge to fill any such detail in. Where safe separation was not possible, I left the record unread. Nothing below names or describes a clinical product, regimen or procedure.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-November = 31+28+31+30+31+30+31+31+30+31+30 = **334**.
- 2026-12-12 → day-of-year 334+12 = 346; (346−1) mod 7 = 345 mod 7; 7×49 = 343, so 345−343 = **2**; Thu+2 = **Saturday**.
- 2026-12-15 → day 349; 348−343 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).
- 2026-12-20 → day 354; 353−350 (7×50) = 3 → **Sunday** ✓. 12-27 → day 361; 360−357 = 3 → Sunday ✓. 2027-01-03 = 12-27 + 7 → Sunday ✓. 2027-01-10 = +7 → Sunday ✓.

The first four Sundays strictly after 2026-12-15 are therefore **2026-12-20, 2026-12-27, 2027-01-03 and 2027-01-10**, as the contract states.

**Anchor.** `anchor_date` = **2026-12-12** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **13,210 confirmed cases** and **6,598 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-12-12,13210,6598,3721,,,1082,`; the metadata `github` blocks (`latest_date 2026-12-12`, `latest_value` 13210 / 6598 / 3721 / 1082) plus the `insp_fallback` pointer to SitRep N°212; and the N°212 narrative in `spread_summary.json` — *"N°212 for the reporting day of 12 December 2026 records 52 new confirmed cases and 23 confirmed deaths (14 community deaths and 9 deaths in treatment centres) nationally … notified in three provinces: Ituri (14), North Kivu (35) and Haut-Uélé (3) … Cumulative national totals reach 13,210 confirmed cases and 6,598 confirmed deaths (case fatality 49.9%)"*. Checks: provincial split 14+35+3 = **52** ✓; death split 14+9 = **23** ✓; reported cumulative CFR 6,598/13,210 = **49.947%**, matching INSP's printed 49.9% ✓ (and N°211: 6,575/13,158 = 49.97% against a printed 50.0% ✓).

**Horizons.** The anchor is a **Saturday**, so the +1 window is again an **8-day bridge**.

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-12-20 | **8** | the 8 days 12-13 … 12-20 |
| +2 | 2026-12-27 | 15 | the 7 days 12-21 … 12-27 |
| +3 | 2027-01-03 | 22 | the 7 days 12-28 … 2027-01-03 |
| +4 | 2027-01-10 | 29 | the 7 days 2027-01-04 … 2027-01-10 |

Count check on the bridge: 12-13, 14, 15, 16, 17, 18, 19, 20 = **8 days** ✓. December has 31 days, so 12-12 → 2027-01-03 is (31−12) + 3 = **22 days** ✓ and → 01-10 is **29 days** ✓. `cumulative` = the reported cumulative count on `horizon_date`.

**No day-of-week adjustment**, as in every previous round. The last four Sundays printed 70 (11-08), 56 (11-15), 65 (11-22), 48 (11-29) and 82 (12-06) against trailing-week means of 64.7, 65.1, 63.6, 71.0 and 67.7 — ratios 1.08, 0.86, 1.02, 0.68, 1.21. There is no stable weekday pattern. Weekly totals are built as rolling seven-day sums and need no weekday weight. The +1 window is scaled 8/7, not weekday-weighted.

## 3. Pipeline closure — a complete, exactly reconciling Saturday-aligned week

The INSP narrative gives national new confirmed cases and deaths for **every** reporting day 12-06 → 12-12. Against the CSV cumulatives:

| day | SitRep | new cases (provincial split) | cum. cases (CSV) | implied daily | new deaths (community + CTE) | cum. deaths (CSV) | implied daily |
|---|---|---|---|---|---|---|---|
| 12-05 (Sat) | N°205 | 90 | 12,758 | — | 43 (30+13) | 6,332 | — |
| 12-06 (Sun) | N°206 | 82 (NK 49, Ituri 32, HU 1) | 12,840 | **82** ✓ | 52 (36+16) | 6,384 | **52** ✓ |
| 12-07 (Mon) | N°207 | 48 (NK 36, Ituri 11, HU 1) | 12,888 | **48** ✓ | 32 (15+17) | 6,416 | **32** ✓ |
| 12-08 (Tue) | N°208 | 68 (NK 38, Ituri 28, HU 2) | 12,956 | **68** ✓ | 29 (15+14) | 6,445 | **29** ✓ |
| 12-09 (Wed) | N°209 | 81 (NK 41, Ituri 39, Tshopo 1) | 13,037 | **81** ✓ | 50 (35+15) | 6,495 | **50** ✓ |
| 12-10 (Thu) | N°210 | 68 (NK 42, Ituri 24, HU 2) | 13,105 | **68** ✓ | 50 (27+23) | 6,545 | **50** ✓ |
| 12-11 (Fri) | N°211 | 53 (NK 29, Ituri 22, HU 2) | 13,158 | **53** ✓ | 30 (15+15) | 6,575 | **30** ✓ |
| 12-12 (Sat) | N°212 | 52 (NK 35, Ituri 14, HU 3) | 13,210 | **52** ✓ | 23 (14+9) | 6,598 | **23** ✓ |

Checks, all by hand:
- **Provincial splits sum to the national figure every day:** 49+32+1 = 82; 36+11+1 = 48; 38+28+2 = 68; 41+39+1 = 81; 42+24+2 = 68; 29+22+2 = 53; 35+14+3 = 52 ✓.
- **Seven-day case total (series):** 13,210 − 12,758 = **452**. Narrative sum: 82+48 = 130; +68 = 198; +81 = 279; +68 = 347; +53 = 400; +52 = **452** ✓ — exact.
- **Seven-day death total (series):** 6,598 − 6,332 = **266**. Narrative sum: 52+32 = 84; +29 = 113; +50 = 163; +50 = 213; +30 = 243; +23 = **266** ✓ — exact. **Third consecutive gap-free, exactly reconciling window, and the first that is a clean seven days.**
- **Death-component split sums every day:** 36+16 = 52; 15+17 = 32; 15+14 = 29; 35+15 = 50; 27+23 = 50; 15+15 = 30; 14+9 = 23 ✓. Week totals: community post-mortem **157**, treatment-centre **109**, 157+109 = **266** ✓.
- **Provincial weekly totals:** Ituri 32+11+28+39+24+22+14 = **170**; North Kivu 49+36+38+41+42+29+35 = **270**; Haut-Uélé 1+1+2+0+2+2+3 = **11**; Tshopo **1**. Sum 170+270+11+1 = **452** ✓ — this week the provincial build reconciles to the national total exactly, unlike last week's one-case residual.
- **Independent provincial cross-check.** The Ituri record gives cumulative **8,590** cases / **4,089** deaths at 12-12 against 8,420 / 3,994 at 12-05 → **+170 / +95** ✓ matching the daily sums. The North Kivu record gives **3,863** / **2,212** against 3,593 / 2,042 → **+270 / +170** ✓. Provincial deaths 95+170 = 265 against a national 266, the one residual being Haut-Uélé ✓.
- **Trailing-7 at the anchor:** cases **452**; deaths **266**. Marginal CFR **266/452 = 58.85%**.
- **Cumulative CFR** 6,598/13,210 = **49.95%**, up from 49.63% at 12-05 — **+0.32 points/week**, exactly the drift my 12-08 round projected (+0.34 points at +1). The printed INSP CFR tracks it day by day: 49.7, 49.8, 49.7, 49.8, 49.9, 50.0, 49.9.
- **Resolved outcomes.** Recovered 3,596 (12-05) → 3,721 (12-12) = **+125 in seven days (17.9/day)**, against +175 in six days (29.2/day) the week before. The recovery surge I flagged last round as an outcome-reporting catch-up has **reverted**, which is consistent with reading it as a reporting artefact rather than a change in outcomes. Active (cases − deaths − recoveries) = 13,210 − 6,598 − 3,721 = **2,891** against 2,830 at 12-05.
- **Footprint.** N°206–N°212 all state *"no new health zone was affected … the national count remaining **69 of 178** affected health zones (38.8%) … and 249 of 3,104 health areas (8.0%)"*, with **19 health zones at ≥42 days without a new confirmed case and 5 more between 22 and 42 days**. The footprint is stable and the inactive tail is lengthening.

## 4. Reporting artefacts identified and how they were handled

**4.1 Ituri's decline has stopped and North Kivu has resumed growth — the central finding of this round.** Saturday-aligned provincial weeks, differenced by hand from the provincial cumulatives:

| province | wk to 11-15 | wk to 11-22 | wk to 11-29 | wk to 12-05 | **wk to 12-12** | step ratios |
|---|---|---|---|---|---|---|
| **Ituri** (8,080 → 8,249 → 8,420 → 8,590) | 227 | 199 | 185 | 171 | **170** | 0.877, 0.930, 0.924, **0.994** |
| **North Kivu** (3,087 → 3,340 → 3,593 → 3,863) | 169 | 227 | 255 | 253 | **270** | 1.343, 1.123, 0.992, **1.067** |
| **Haut-Uélé** | 35 | 27 | 30 | ~15 | **11** | falling |
| **Tshopo + periphery** | 10 | 1 | 10 | ~1 | **1** | erratic, near zero |
| **national** | 456 | 445 | 497 | 440 | **452** | 8-week fit 0.9853/wk |

Last round I carried Ituri down at 0.94/week and North Kivu flat at 255. Ituri came in **3.3% above** my build and North Kivu **5.9% above** it. Both errors point the same way, and together they are why the national week printed 452 rather than my 438.5 build. **I therefore stop extrapolating the Ituri decline aggressively and stop assuming the North Kivu plateau.** North Kivu is now **270/452 = 59.7%** of national confirmations and **170/266 = 63.9%** of national deaths; Ituri is 37.6% and 35.7%.

**4.2 No single-day batch artefact this week, unlike last week.** The daily series 82, 48, 68, 81, 68, 53, 52 has a spread (max/min = 1.71) well inside the ordinary range for this series, with no 90-on-443-samples inversion of the 12-05 kind. The high day (12-06, 82) is a Sunday and the low days (12-07, 48; 12-12, 52) are a Monday and a Saturday — no weekday pattern (§2). **I treat the whole week as a clean level reading**, which is why `L` is set at the trailing-7 rather than trimmed below it as last round.

**4.3 The last three days are soft, and I do not chase them.** 12-10, 12-11, 12-12 printed 68, 53, 52 = 173 over three days = **57.67/day = 404/week-equivalent**, against 64.57/day for the full week. Three days is noise: the equivalent three-day run a week earlier (12-03, 12-04, 12-05: 67, 51, 90) was 69.3/day. Rolling seven-day sums over the week read 474, 462, 472, 487, 488, 490, **452** — the fall at the end is the 90 of 12-05 dropping out of the window, not a new level (490 − 90 + 52 = 452 ✓). **The softness is carried in the lower half of the bands (the lo50–lo60 of the +1 `new` row is 456–467, i.e. a 57–58/day path), not in the median.**

**4.4 The marginal CFR partially reverted, as I forecast.** Saturday-aligned weekly marginals: 55.0% (10-24), 52.1% (10-31), 48.6% (11-07), 53.7% (11-14), 54.4% (11-21), 49.5% (11-28), **62.7%** (12-05), **58.9%** (12-12). The 12-05 spike has come back about one third of the way. The components moved the way the structural story predicted: community post-mortem confirmations **172 → 157/week** (share of confirmations **39.1% → 34.7%**, back inside the 32–35% band of October–November), treatment-centre deaths **104 → 109/week** (14.86 → 15.57/day), and the living-confirmation pool recovered **268 → 295/week (+10%)**. Recoveries fell back from 29.2 to 17.9/day (§3). **Reading: the 12-05 week was a genuine ratio step up plus a one-week outcome-reporting catch-up; the step is real, the catch-up has unwound.** I carry ≈58.6% declining gently (§6).

**4.5 Laboratory throughput is stable-to-up and yield is drifting down.** North Kivu samples analysed, 12-06 … 12-12: 253, 181, 290, 299, 210, 259, 300 = **1,792 in the week (256/day)**, against 270 provincial confirmations (pooled 15.1%). Positivity **on new samples** in the province fell across the week: 19.4%, 23.7%, 15%, 11%, 15%, 9.5%, **6.7%**. Ituri analysed 237, 189, 270, 244 on the four days the record states. Under the rule I set several rounds ago — *positivity is informative only when the denominator is stable or moving against the positivity signal, and only when the reported counts move the same way* — the denominator is stable-to-rising while new-sample yield falls, which points **down**, but the reported counts have not yet followed. **This is the main reason my median is a gentle decline rather than the flat-to-rising path the raw provincial steps alone would imply.** I use only aggregate counts and the printed percentages.

**4.6 One narrative inconsistency, noted not reconciled.** N°208 describes its 68 cases as *"a 17.2% increase on the previous day (58 cases)"*, but the series and N°207 both give **48** for 12-07 (12,888 − 12,840). 68/58 = 1.172, so the sitrep's comparator is internally consistent with a 58 that appears nowhere else. **The series governs**; the daily increments reconcile exactly on all seven days (§3), so nothing in this forecast depends on the narrative's comparator.

**4.7 The withdrawn Ituri death harmonisation is now forty-three reporting days old and has not returned.** The 29 October exercise (printed Ituri death step 3,436 → 3,750) was reversed within 24 hours; 2026-10-30 remains **5,058** in the consolidated feed. The December `github_parser_conflicts` entries are all parser-read-the-daily artefacts (parser 52/23 against github 13,210/6,598 on 12-12) and are `github_retained`. **I cut the probability of a ≈+280 national death step inside the window from 0.03 to 0.02** (§7.3), keeping it non-zero because such reconciliations have recurred repeatedly across this outbreak.

**4.8 Holiday reporting is a new, unquantifiable window risk.** The +2 window contains 25 December and the +3 window contains 1 January. The repository contains no precedent for this outbreak (it began in May 2026) and nothing in the INSP narrative announces a change of cadence. A slowed laboratory or reporting cadence over a public holiday typically **moves confirmations between adjacent windows** rather than changing the level: a missed report day is absorbed by the next cumulative, so it only matters if it lands on or straddles a horizon Sunday. I therefore add an independent per-window term σ_hol = 0.035 to the +2 and +3 `new` rows, and treat the +2 and +3 holiday shocks as **negatively correlated (ρ = −0.5)** inside the cumulative rows so that most of a deferral cancels in the running total (§7.1). **No median adjustment.** INSP has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov — none since 2 November — and every Sunday since 11-01 is present in the series.

**4.9 The isolation column.** `national_suspected_cases_in_isolation` reads 970 (12-06), 1,013, 1,073, 1,082, 1,053, 1,083, **1,082** (12-12) — recovering from the 1,019 trough of 12-05 but still far below the 2,000–2,200 of mid-November, after the unexplained 45% step down on 11-23 (2,124 → 1,161). I still cannot tell from the repository whether the November break was a definitional change or a clean-up, and **I forecast nothing from this column**.

**4.10 Right-truncation and the 8-day bridge.** The anchor's *cumulative* value is not provisional — the INSP series is a reported cumulative and is not revised except by harmonisation. But the anchor falls on a Saturday, so the +1 window is 8 days; a missing report day at the window boundary would be absorbed by the next cumulative and could land outside the window. That risk is carried as a small extra variance term at +1 only (σ_bridge = 0.030), not in the median.

## 5. Case dynamics (arithmetic)

### 5.1 Saturday-aligned weekly totals

Weekly new confirmed cases, cum(d) − cum(d−7), from the CSV:

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 10-24 | 9,964 | 9,964 − 9,455 = 509 | — |
| 10-31 | 10,467 | 503 | 0.988 |
| 11-07 | 10,920 | 453 | 0.901 |
| 11-14 | 11,376 | 456 | 1.007 |
| 11-21 | 11,821 | 445 | 0.976 |
| 11-28 | 12,318 | 497 | 1.117 |
| 12-05 | 12,758 | 440 | 0.885 |
| 12-12 | **13,210** | **452** | **1.027** |

Sum of the eight: 509+503 = 1,012; +453 = 1,465; +456 = 1,921; +445 = 2,366; +497 = 2,863; +440 = 3,303; +452 = **3,755**; mean **469.4**; last four mean 1,834/4 = **458.5**; first four mean 1,921/4 = **480.25**. Four-week-block ratio 458.5/480.25 = 0.95471 → **−1.15%/week**.

Block estimators at the anchor, as weekly rates:
- trailing-7 = **452**
- trailing-14: (13,210 − 12,318)/2 = 892/2 = **446.0**
- trailing-21: (13,210 − 11,821)/3 = 1,389/3 = **463.0**
- trailing-28: (13,210 − 11,376)/4 = 1,834/4 = **458.5**
- trailing-35: (13,210 − 10,920)/5 = 2,290/5 = **458.0**
- trailing-42: (13,210 − 10,467)/6 = 2,743/6 = **457.2**
- trailing-49: (13,210 − 9,964)/7 = 3,246/7 = **463.7**

Daily counts, 12-06 → 12-12: 82, 48, 68, 81, 68, 53, 52. Last 7 = 452/7 = **64.57/day**; last 14 = 892/14 = **63.71/day**; last 21 = 1,389/21 = **66.14/day**; last 28 = 1,834/28 = **65.50/day**; last 4 = 254/4 = 63.50/day; last 3 = 173/3 = 57.67/day.

**Every block estimator from 7 to 49 days lies in 446–464 — a ±2% range, the tightest of the series.**

### 5.2 Top-down rate estimators (all by hand)

**Log-linear fit to the eight Saturday weeks** (509, 503, 453, 456, 445, 497, 440, 452; x = 0…7). Natural logs built from ln 500 = 6.214608, ln 450 = 6.109248, ln 440 = ln 44 + ln 10 = 3.784189 + 2.302585 = 6.086774:
6.232447, 6.220590, 6.115893, 6.122493, 6.098075, 6.208590, 6.086775, 6.113682. Sum = **49.198545**, mean **6.149818**. x̄ = 3.5; Sxx = 2(3.5² + 2.5² + 1.5² + 0.5²) = 2(12.25+6.25+2.25+0.25) = **42**.
Deviations: +0.082629, +0.070772, −0.033925, −0.027325, −0.051743, +0.058772, −0.063043, −0.036136 (sum ≈ 0 ✓).
Sxy = (−3.5)(0.082629) + (−2.5)(0.070772) + (−1.5)(−0.033925) + (−0.5)(−0.027325) + (0.5)(−0.051743) + (1.5)(0.058772) + (2.5)(−0.063043) + (3.5)(−0.036136)
= −0.289202 − 0.176930 + 0.050888 + 0.013663 − 0.025872 + 0.088158 − 0.157608 − 0.126476 = **−0.623379**.
slope = −0.623379/42 = **−0.0148424/week** → r = e^−0.0148424 = **0.98527/week**.
Fitted level at x = 7 = e^(6.149818 − 0.0148424×3.5) = e^(6.097870) = 450 × e^(−0.011378) = 450 × 0.988687 = **444.9**.
Residuals: +0.030681, +0.033666, −0.056188, −0.034746, −0.044322, +0.081036, −0.025937, +0.015812 (sum ≈ 0 ✓); Σ² = 0.000941+0.001133+0.003157+0.001207+0.001964+0.006567+0.000673+0.000250 = **0.015892** on 6 df → s = √0.0026487 = **0.0515** in logs, i.e. a **5.1% weekly residual sd** (down from 5.6% on last round's seven weeks).

**Block-on-block steps.**
- 14 d/14 d: 892 (11-29…12-12) vs 942 (11-15…11-28 = 12,318 − 11,376) → (892/942)^½ = e^(ln 0.946921 / 2) = e^(−0.054524/2) = e^−0.027262 = **0.97311/week**.
- 21 d/21 d: 1,389 (11-22…12-12) vs 1,354 (11-01…11-21, i.e. w3+w4+w5 = 453+456+445) → (1,389/1,354)^⅓ = e^(0.025520/3) = e^0.008507 = **1.00854/week**.
- 28 d/28 d: 1,834 (11-15…12-12) vs 1,921 (10-18…11-14) → (1,834/1,921)^¼ = e^(−0.046353/4) = e^−0.011588 = **0.98848/week**.
- Last single step 452/440 = **1.027**; two-step (452/497)^½ = e^(−0.094895/2) = **0.95366**; three-step (452/445)^⅓ = e^(0.015608/3) = **1.00522**.

**Independent estimate.** The newest WHO AFRO file in the repo carries data only to **15 November** and the newest Africa CDC sitrep to **17 November**; both are four weeks older than the anchor and I use neither to set the rate. The WHO AFRO week-46 figures (442 confirmed cases, 239 confirmed deaths for 9–15 Nov) matched the series exactly at the time, which is still the last external validation available.

**The estimators now span 0.973 to 1.009, with the eight-week fit at 0.9853 and the four-week block ratio at 0.9547.** Unlike last round, there is a credible estimator **above** 1.00. The honest reading is *flat with a gentle downward tilt*, not a decline.

### 5.3 Forward build and chosen central path

**Base level L.** Candidates at the anchor: 446.0, 452, 457.2, 458.0, 458.5, 463.0, 463.7; eight-week fitted endpoint 444.9. The mean of the 7/14/21/28-day estimators is (452 + 446.0 + 463.0 + 458.5)/4 = 1,819.5/4 = **454.9**.

I carry **L = 453/week (64.71/day)** — essentially the trailing-7, 1.6% above the trailing-14, 1.2% below the trailing-28, and **inside the range of every backward block estimator** (the standing rule adopted after the 11-24 failure). I do not trim below the trailing-7 this round because, unlike last round, there is **no batch artefact to trim for** (§4.2).

I again do **not** use a within-week daily log-linear fit as a level estimator; it was retired two rounds ago after producing 346/week and 425/week and being badly wrong both times.

**Weekly factor.** Estimator consensus 0.973–1.009; eight-week fit 0.9853; four-week block 0.9547. The provincial build (below) implies ≈0.985 as well. I carry a **sustained weekly factor of 0.985**, i.e. **−1.5%/week** — softened from last round's 0.978 because Ituri stalled and North Kivu re-accelerated, and because the 21-day block estimator is now **above** 1.00. I do not go to 1.00, because new-sample positivity is falling (§4.5), Haut-Uélé is shrinking, the footprint is static at 69/178 with 19 zones past 42 days, and the four-week block ratio is 0.955.

**Top-down path.** Daily rate λ(t) = λ₀ g^t with λ₀ = **64.71/day** and g = 0.985^(1/7) = e^(ln 0.985 / 7) = e^(−0.015114/7) = e^(−0.0021592) = **0.9978431/day**. Window centres measured from the anchor: +1 at **4.5 d** (12-13…12-20), +2 at **12 d**, +3 at **19 d**, +4 at **26 d**.
- +1: 64.71 × e^(−0.0021592 × 4.5) = 64.71 × e^(−0.0097164) = 64.71 × 0.990331 = 64.084/day → **× 8 days = 512.7**
- +2: 64.71 × e^(−0.0259104) = 64.71 × 0.974422 = 63.055 → × 7 = **441.4**
- +3: 64.71 × e^(−0.0410248) = 64.71 × 0.959805 = 62.109 → × 7 = **434.8**
- +4: 64.71 × e^(−0.0561392) = 64.71 × 0.945408 = 61.177 → × 7 = **428.2**

**Provincial build (bottom-up)**, as 7-day rates for the four successive weeks after the anchor:
- **Ituri** base **170** at r = **0.96** each week → 163.2, 156.7, 150.4, 144.4. I carry 0.96 rather than the four-step geometric 0.930 or the last step 0.994: the five-week sequence 227, 199, 185, 171, 170 is a decline that has visibly flattened, and a decline usually flattens further as it approaches a floor — but one flat week after four falling ones is not a stall either.
- **North Kivu** base **270** at r = **1.02, 1.01, 1.00, 0.99** → 275.4, 278.2, 278.2, 275.4. The three-week geometric is (270/255)^⅓ = e^(0.057158/3) = **1.0192** and the two-week is (270/253)^½ = e^(0.065017/2) = **1.0330**; I carry growth that decays to flat and then turns, because the 11-15 → 12-12 sequence 169, 227, 255, 253, 270 is decelerating overall (1.343, 1.123, 0.992, 1.067) and because provincial new-sample positivity is falling sharply (§4.5) while the provincial footprint is static at 18 of 34 health zones.
- **Haut-Uélé** 11 → **11, 10, 10, 9** (35 → 27 → 30 → ~15 → 11 over five weeks).
- **Tshopo + Nord-Ubangi + Bas-Uélé + Sud-Ubangi + Sud-Kivu together** → **2, 2, 2, 2** (one confirmation in the whole week; five of the eight affected provinces notified nothing on every one of the seven days).

Build weekly totals: 163.2+275.4+11+2 = **451.6**; 156.7+278.2+10+2 = **446.9**; 150.4+278.2+10+2 = **440.6**; 144.4+275.4+9+2 = **430.8**. Implied national weekly factors 0.9896, 0.9859, 0.9778 — i.e. the bottom-up route independently produces ≈−1.5%/week ✓. Mapped to the horizons (the +1 window is a week plus one day): +1 = 451.6 × 8/7 = **516.1**; +2 = **446.9**; +3 = **440.6**; +4 = **430.8**.

**Blend** (simple average of the two routes): (512.7+516.1)/2 = 514.4 → **514**; (441.4+446.9)/2 = 444.2 → **444**; (434.8+440.6)/2 = 437.7 → **438**; (428.2+430.8)/2 = 429.5 → **430**.

**Median new cases: +1 = 514, +2 = 444, +3 = 438, +4 = 430.**
**Median cumulative cases: 13,210 → 13,724 → 14,168 → 14,606 → 15,036.**

Cross-checks:
- Per-day at +1: 514/8 = **64.25/day**, against the anchor trailing-7 of 64.57/day (**99.5%**), the trailing-14 of 63.71/day (**100.8%**) and the last four days' 63.50/day (**101.2%**). The +1 median is persistence of the trailing-7 daily rate ✓.
- Implied weekly factors between consecutive 7-day windows: (444/7)/(514/8) = 63.43/64.25 = 0.98724; 438/444 = 0.98649; 430/438 = 0.98174. Geometric sustained factor **0.985/week** ✓ matching the construction.
- Total +4 increment 514+444+438+430 = **1,826** over 29 days = **62.97/day = 96.1%** of the anchor's trailing-28 daily rate (65.50) ✓.
- Observed 29-day increment ending 12-12 = 13,210 − 11,316 (11-13) = **1,894**; my forward 29 days is 1,826, i.e. **−3.6%**, which is what −1.5%/week over a window whose centre moves four weeks forward should produce ✓.
- Sanity bracket over the four horizons: flat at 452/week (with an 8-day +1) = 517+452+452+452 = 1,873; at the fit factor 0.9853 from 453 = 1,827; at 0.95/week from 453 = 493+410+390+370 = 1,663; at 1.03/week from 453 = 533+481+495+510 = 2,019. My **1,826** sits essentially on the fit path — a mild downward tilt, not a turn.

## 6. Deaths (arithmetic)

### 6.1 The marginal CFR stepped up, then gave back a third of it

Saturday-aligned weekly confirmed deaths, cum(d) − cum(d−7):

| week ending | cum. deaths | weekly new | marginal CFR vs that week's cases |
|---|---|---|---|
| 10-24 | 4,841 | 280 | 280/509 = 55.0% |
| 10-31 | 5,103 | 262 | 262/503 = 52.1% |
| 11-07 | 5,323 | 220 | 220/453 = 48.6% |
| 11-14 | 5,568 | 245 | 245/456 = 53.7% |
| 11-21 | 5,810 | 242 | 242/445 = 54.4% |
| 11-28 | 6,056 | 246 | 246/497 = 49.5% |
| 12-05 | 6,332 | 276 | 276/440 = 62.7% |
| 12-12 | **6,598** | **266** | **266/452 = 58.9%** |

Eight-week pooled: 2,037/3,755 = **54.25%**. Block rates at the anchor: trailing-7 = **266**; trailing-14 = 542/2 = **271.0**; trailing-21 = 788/3 = **262.7**; trailing-28 = 1,030/4 = **257.5**; trailing-35 = 1,275/5 = **255.0**; trailing-42 = 1,495/6 = **249.2**.

Pooled marginal CFRs at the anchor: trailing-7 **58.85%**; trailing-14 542/892 = **60.76%**; trailing-21 788/1,389 = **56.73%**; trailing-28 1,030/1,834 = **56.16%**; cumulative **49.95%**; resolved-outcome 6,598/10,319 = **63.94%**.

**Direction-of-bias note.** With cases roughly flat, a lagged death component biases the contemporaneous ratio only slightly. The post-mortem component (34.7% of confirmations) is contemporaneous by construction; the treatment-centre component lags the living-confirmation pool by roughly one to two weeks, and that pool **rose** 268 → 295/week (+10%) in the anchor week, which argues the treatment-centre contribution should be **flat to slightly up** over the next two windows rather than falling as I assumed last round. That is why my death path this round declines only slightly faster than my case path, instead of markedly faster.

**Population-level care context**, used only as high-level context for a reported-count forecast. The newest national bed figures in the repository remain **918 of 1,828 beds occupied (50.2%) at 1 November** and **890 of 1,792 (49.7%) at 7 November 2026** — now five weeks stale. For North Kivu, where the deaths now are, the repository does carry current head-counts: **679 patients in beds on 9 December, 685 on 10 December (451 of 562 beds), 682 on 11 December (448 of 562, 79.7%), 673 on 12 December (≈77%)**. That is high but **no longer the near-saturation reported in early November**, which is consistent with a marginal CFR that is elevated but has stopped rising. No clinical, treatment, dosing or protocol detail is used or reconstructed.

### 6.2 Chosen death path

Two routes, reconciled rather than one trusted:

- **Level route.** Base **D = 265/week (37.857/day)** — 99.6% of the trailing-7 (266), 97.8% of the trailing-14 (271.0), 102.9% of the trailing-28 (257.5). Decaying at **0.978/week**, slightly faster than cases (0.985) because the elevated ratio is already partially reverting. Daily factor e^(ln 0.978 / 7) = e^(−0.022245/7) = e^(−0.0031779) = 0.9968271.
  +1: 37.857 × e^(−0.0031779 × 4.5) = 37.857 × e^(−0.0143006) = 37.857 × 0.985801 = 37.319/day × 8 = **298.6**
  +2: 37.857 × e^(−0.0381348) = 37.857 × 0.962583 = 36.440 × 7 = **255.1**
  +3: 37.857 × e^(−0.0603801) = 37.857 × 0.941407 = 35.638 × 7 = **249.5**
  +4: 37.857 × e^(−0.0826254) = 37.857 × 0.920697 = 34.854 × 7 = **244.0**
- **Structural route (post-mortem + treatment-centre decomposition).** At the anchor week, community post-mortem confirmations ran **157/week** (34.7% of the 452 confirmations) and treatment-centre deaths **109/week** (15.57/day); 157 + 109 = **266** = the series' weekly total ✓. Post-mortem deaths are simultaneously new cases and scale contemporaneously with the case forecast; treatment-centre deaths scale with the living-confirmation pool one window earlier.
  Post-mortem share carried at **34.5%, 34%, 33.5%, 33%** — a gentle continued reversion toward the 32–35% of October–November. pm: 0.345 × 514 = **177.3**; 0.34 × 444 = **151.0**; 0.335 × 438 = **146.7**; 0.33 × 430 = **141.9**.
  Treatment-centre deaths carried at **110/week** for the +1 week-equivalent then −2%/week, a partial pass-through of the 10% rise in the living pool (full pass-through from 109 × 295/268 would give 120/week; I use roughly half-elasticity because the ratio rests on two week-pairs). cte: 110 × 8/7 = **125.7**; **108**; **106**; **104**.
  Structural totals: **303.0**, **259.0**, **252.7**, **245.9**.

Blending the two routes 0.5/0.5: (298.6+303.0)/2 = 300.8; (255.1+259.0)/2 = 257.1; (249.5+252.7)/2 = 251.1; (244.0+245.9)/2 = 245.0.

**Median new deaths: 301, 257, 251, 245.**
**Median cumulative deaths: 6,598 → 6,899 → 7,156 → 7,407 → 7,652.**

Cross-checks:
- Implied marginal CFRs: 301/514 = **58.56%**; 257/444 = **57.88%**; 251/438 = **57.31%**; 245/430 = **56.98%** — just below the realised trailing-7 (58.85%), below the trailing-14 (60.76%), above the trailing-21 (56.73%) and trailing-28 (56.16%), and well above the eight-week pooled 54.25% ✓. The path says *the step up is real and persists, with a slow drift back toward the four-week pooled level*.
- Per-day at +1: 301/8 = **37.63/day**, against the anchor trailing-7 of 38.00/day (**99.0%**) and the trailing-14 of 38.71/day (**97.2%**) ✓.
- Implied sustained weekly death factor between +2 and +4: (245/257)^½ = e^(ln 0.953307 / 2) = e^(−0.047826/2) = **0.97637**; cases over the same span (430/444)^½ = e^(−0.032034/2) = **0.98411**. Deaths decline ~0.8 points/week faster than cases — the ratio drifts down, which is what partial reversion means ✓.
- Total +4 death increment 301+257+251+245 = **1,054** on 1,826 cases = **57.72%**, consistent with the chosen marginals ✓.
- Observed 29-day death increment ending 12-12 = 6,598 − 5,532 (11-13) = **1,066**; my forward 29 days is 1,054, i.e. **−1.1%** — deaths essentially flat in absolute terms while cases fall 3.6%.
- Implied cumulative reported CFR: 6,899/13,724 = **50.27%**; 7,156/14,168 = **50.51%**; 7,407/14,606 = **50.71%**; 7,652/15,036 = **50.89%** — drifting up from the anchor's 49.95% by 0.32, 0.24, 0.20, 0.18 points per window. Mechanical check at +1: (58.56 − 49.95) × (514/13,724) = 8.61 × 0.037453 = **0.322 points** ✓. The realised drift over the anchor week was **+0.32 points**, so my +1 drift is an exact continuation ✓. Every value stays far below the resolved-outcome ratio of 63.94%.

### 6.3 Which intervention effects the evidence supports inside the window

I assess this rather than assuming it either way, and I use only population-level coverage and capacity aggregates.

- **Vaccination — real, ongoing, and too small to separate inside four weeks.** The repository's vaccination-pillar records give daily and cumulative numbers of persons vaccinated: in **North Kivu**, 232 on 8 December, 288 on 9 December, 346 on 10 December, 513 on 11 December, 458 on 12 December (so ≈1,837 in five days, and the daily figure roughly doubled across the week); in **Haut-Uélé**, cumulative 6,099 (8 Dec) → 6,559 (9–10 Dec) → 7,263 (11 Dec) persons vaccinated against 8,087 pre-registered; in **Ituri**, cumulative totals in the low thousands at Bunia as of 12 December. The programme is directed mainly at front-line providers and high-risk contacts. Against a national base of ≈450 confirmations and ≈2.9 million people in the affected zones, a few hundred doses a day cannot produce a *measurable, separable* bend in the national reported-case curve within four weeks, and whatever effect the programme has had to date is already embedded in the flat-to-gently-declining series I am extrapolating. The repository additionally records that **efficacy research for the vaccine in use against this virus species is itself still ongoing**, so I credit no species-specific efficacy effect in either direction. **Recorded as a null measurable effect on reported counts within the window** — not an assumption that the intervention is absent or ineffective. I did not open, use or restate any clinical, product, dosing or protocol material.
- **Case management / capacity — affects classification of deaths, not the number of confirmations.** North Kivu bed occupancy ≈77–80% (§6.1), easing from near-saturation in early November. This supports the marginal CFR staying elevated but not rising further; it is already in the ratio path. No effect on the case median.
- **Non-pharmaceutical measures — supported, mixed in sign, already embedded in the observed data.** Working downward: 19 health zones now at ≥42 days without a confirmed case and 5 more between 22 and 42 days; the national footprint static at **69 of 178 zones (38.8%)** and 249 of 3,104 health areas for seven consecutive reports; falling new-sample positivity in North Kivu (19.4% → 6.7%); points-of-entry screening at ≈96% of 163,000–168,000 daily travellers in Ituri; Haut-Uélé down to 11/week and five of eight provinces at zero. Working upward: contact follow-up stuck at **75–84%** against a 95% threshold (North Kivu 78.5% and Haut-Uélé 75.4% on 12 December), with 31,353 contacts listed and 8,600 under active follow-up; alert volumes high and flat (4,593 / 4,849 / 4,787 on 10–12 December) with only ~9–10% validated; North Kivu re-accelerating. **I do not credit or debit any of these a second time on top of the observed data**; together they are why the median is a gently declining path rather than either a turn or a rise.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k (+ σ_bridge·β at k = 1) (+ σ_hol·θ_k at k = 2, 3), &nbsp;&nbsp; k = 1…4

with m_k the medians of §5.3/§6.2 and standard-normal shocks:

- **ξ, σ_L = 0.048** — uncertainty in the *current level* (453/week), shared identically by all four horizons. **Cut slightly from 0.050**: the anchor week is gap-free, reconciles exactly on all seven days and on both provincial records, and every block estimator from 7 to 49 days lies in a ±2% range. It is not cut further because the last three days printed a 404/week-equivalent (§4.3). A 90% interval of ±1.645 × 0.048 × 1.10 = ±0.086856 in logs is 453 × [0.91681, 1.09074] = **[415, 494]**, covering every block estimator (446.0 … 463.7) with room on both sides.
- **ε, σ_r = 0.088** — uncertainty in the *sustained weekly growth factor*, compounding with k. **Raised from 0.082.** This is the main widening of the round: the estimators now straddle 1.00 (0.973 / 0.9853 / 0.98848 / **1.00854**), Ituri's decline has stalled and North Kivu has re-accelerated, so the national rate is a difference of two uncertain trends of nearly equal weight and the *sign* is no longer settled. A 90% interval on r of 0.985 × exp(±1.645 × 0.088 × 1.10) = 0.985 × exp(±0.159246) = 0.985 × [0.852778, 1.172628] = **[0.840, 1.155]**, which brackets every estimator in §5.2 with room.
- **η_k, σ_obs = 0.075** — independent week-to-week observation noise. **Cut from 0.078** to sit just above the measured eight-week residual sd of **5.1%**, leaving a 1.47× margin for model error the fit cannot see.
- **β, σ_bridge = 0.030 at +1 only** — the +1 window is **8 days**, so a missed or displaced report day moves a larger share of the window than in a clean week. Removed at +2…+4.
- **θ_k, σ_hol = 0.035 at +2 and +3 only** — **new this round** (§4.8): the Christmas and New Year windows. Treated as **negatively correlated between +2 and +3 (ρ = −0.5)** inside the cumulative rows, because a deferral out of one window mostly lands in the next and cancels in a running total; carried in full in the `new` rows, where it does not cancel.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error growing with horizon. With σ_L² = 0.002304, σ_r² = 0.007744, σ_obs² = 0.005625, σ_bridge² = 0.000900, σ_hol² = 0.001225, the correlation between the +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.002304 + 0.030976)/(0.128737 × 0.363088) = 0.033280/0.046742 ≈ **0.71**, rising to (0.002304 + 12×0.007744)/(0.280803 × 0.363088) = 0.095232/0.101956 ≈ **0.93** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs and σ_hol diversify. I assume **no mean reversion inside the forecast window.** That is deliberately band-widening and it is the right choice: the open question is whether North Kivu's re-acceleration outruns Ituri's flattening, and if I have it wrong the error persists across all four horizons.

Per-horizon log-sd for `new` (cases), σ_k = √(σ_L² + (k σ_r)² + σ_obs² + σ_bridge²·1{k=1} + σ_hol²·1{k∈{2,3}}):
- k=1: √(0.002304 + 0.007744 + 0.005625 + 0.000900) = √0.016573 = **0.128737**
- k=2: √(0.002304 + 0.030976 + 0.005625 + 0.001225) = √0.040130 = **0.200325**
- k=3: √(0.002304 + 0.069696 + 0.005625 + 0.001225) = √0.078850 = **0.280803**
- k=4: √(0.002304 + 0.123904 + 0.005625) = √0.131833 = **0.363088**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs² + w₁² σ_bridge² + H·σ_hol²), where H = w₂² at +2 and H = w₂² + w₃² − w₂w₃ at +3 and +4 (the ρ = −0.5 cancellation):
- **+2** (m = 514, 444; Σ = 958; w = 0.536534, 0.463466): Σwk = 1.463466, squared 2.141733; Σw² = 0.502670; H = 0.214801 → √(0.002304 + 0.016585 + 0.002827 + 0.000259 + 0.000263) = √0.022238 = **0.149124**
- **+3** (Σ = 1,396; w = 0.368195, 0.318052, 0.313754): Σwk = 1.945561, squared 3.785207; Σw² = 0.335167; H = 0.101157+0.098442−0.099791 = 0.099808 → √(0.002304 + 0.029313 + 0.001885 + 0.000122 + 0.000122) = √0.033746 = **0.183698**
- **+4** (Σ = 1,826; w = 0.281490, 0.243154, 0.239869, 0.235487): Σwk = 2.429353, squared 5.901756; Σw² = 0.251352; H = 0.058336 → √(0.002304 + 0.045704 + 0.001414 + 0.000071 + 0.000072) = √0.049565 = **0.222632**
- **+1** is identical to `new`.

Every σ is inflated by **1.10** for model misspecification (σ_lo), and σ_hi = **1.21** × base gives a **right-skewed** distribution (upside risks — a laboratory catch-up, a batch release, a consolidation step, a renewed North Kivu expansion — are fatter than downside ones). Final σ for cases:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.141611 / 0.155772 | 0.220358 / 0.242393 | 0.308883 / 0.339771 | 0.399397 / 0.439336 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.141611 / 0.155772 | 0.164036 / 0.180440 | 0.202068 / 0.222275 | 0.244895 / 0.269385 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1, m = 514**: lo90 = 514 × exp(−1.6449 × 0.141611) = 514 × exp(−0.232956) = 514 × 0.792183 = 407.2 → **407**; lo50 = 514 × exp(−0.095517) = 514 × 0.908903 = 467.2 → **467**; hi50 = 514 × exp(0.105068) = 514 × 1.110786 = 570.9 → **571**; hi90 strict = 514 × exp(0.256229) = 514 × 1.292048 = 664.1 → 664, then bumped to **694**.
- **cases `new` +4, m = 430**: lo90 = 430 × exp(−1.6449 × 0.399397) = 430 × exp(−0.656969) = 430 × 0.518421 = 222.9 → **223**; median **430**; hi90 strict = 430 × exp(0.722654) = 430 × 2.059894 = 885.8 → 886, bumped to **939**.
- **cases `cumulative` +3 increment, m = 1,396**: lo90 = 1,396 × exp(−1.6449 × 0.202068) = 1,396 × exp(−0.332382) = 1,396 × 0.717211 = 1,001.2 → 1,001, so cumulative = 13,210 + 1,001 = **14,211**; median 13,210 + 1,396 = **14,606**.

**The hi90 bump (cases).** At every horizon the strict lognormal 95th percentile is raised by **4.5% (+1), 5.0% (+2), 5.5% (+3), 6.0% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up; a batch release of the 11-17 kind (109 cases in a day); a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); a renewed North Kivu expansion. Cases `new`: 664→**694**, 662→**695**, 766→**808**, 886→**939**. Cases `cumulative` increment: 1,289→**1,354**, 2,012→**2,123**, 2,844→**3,015** (the +1 cumulative uses the same 694). The bump sizes are unchanged from last round because the absolute batch risk is unchanged.

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 407+309 = 716 | **731** | ✓ ≥ |
| cases lo10 at +2 | 505+432 = 937 | **938** | ✓ ≥ |
| cases median at +2 | 514+444 = 958 | **958** | ✓ = |
| cases hi10 at +2 | 524+458 = 982 | **980** | ✓ ≤ |
| cases hi50 at +2 | 571+523 = 1,094 | **1,082** | ✓ ≤ |
| cases lo90 at +3 | 716+264 = 980 | **1,001** | ✓ ≥ |
| cases lo10 at +3 | 937+421 = 1,358 | **1,361** | ✓ ≥ |
| cases hi10 at +3 | 982+457 = 1,439 | **1,436** | ✓ ≤ |
| cases lo90 at +4 | 980+223 = 1,203 | **1,221** | ✓ ≥ |
| cases lo10 at +4 | 1,358+409 = 1,767 | **1,771** | ✓ ≥ |
| cases median at +4 | 514+444+438+430 = 1,826 | **1,826** | ✓ = |
| cases hi10 at +4 | 1,439+454 = 1,893 | **1,889** | ✓ ≤ |
| cases hi90 at +4 | 694+695+808+939 = 3,136 | **3,015** | ✓ ≤ |
| deaths lo90 at +2 | 228+172 = 400 | **408** | ✓ ≥ |
| deaths lo10 at +2 | 295+249 = 544 | **545** | ✓ ≥ |
| deaths hi10 at +2 | 308+266 = 574 | **573** | ✓ ≤ |
| deaths hi90 at +2 | 428+419 = 847 | **827** | ✓ ≤ |
| deaths lo10 at +3 | 544+241 = 785 | **786** | ✓ ≥ |
| deaths hi10 at +3 | 574+263 = 837 | **835** | ✓ ≤ |
| deaths lo10 at +4 | 785+233 = 1,018 | **1,019** | ✓ ≥ |
| deaths hi10 at +4 | 837+259 = 1,096 | **1,093** | ✓ ≤ |
| deaths hi90 at +4 | 428+419+479+551 = 1,877 | **1,823** | ✓ ≤ |

The margin is 1–4 units at the inner quantiles and 8–121 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (13,210 + 407 = 13,617 … 13,210 + 694 = 13,904; 6,598 + 228 = 6,826 … 6,598 + 428 = 7,026).

### 7.3 Deaths — CFR uncertainty, narrowed, plus a smaller harmonisation point mass

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = **0.085 (+1), 0.092 (+2), 0.098 (+3), 0.104 (+4)**, **down from 0.095/0.100/0.105/0.110**. The cut is justified because the question has narrowed: last round a single week had moved the ratio ten points and I could not tell whether it was real; this round a **second** week has printed 58.9%, both death components behaved as the structural story predicted (post-mortem share back to 34.7%, treatment-centre deaths up with the living pool), and the recovery surge that signalled an outcome-reporting catch-up has unwound. The resulting 90% range on the +1 marginal is 0.5856 × exp(±1.645 × 0.085 × 1.10) = 0.5856 × exp(±0.153804) = 0.5856 × [0.857442, 1.166258] = roughly **0.502–0.683** — still covering full reversion to the eight-week pooled 54.25% *and* persistence at North Kivu's 63.0%. At +4 the range on the four-week-ahead marginal is about **0.36–0.84**.

For the `cumulative` increment the CFR error is treated as almost fully shared across horizons (a level shift, not weekly noise), so the effective σ_CFR is the weighted mean: +2 = 0.536534×0.085 + 0.463466×0.092 = **0.088244**; +3 = 0.368195×0.085 + 0.318052×0.092 + 0.313754×0.098 = **0.091306**; +4 = 0.281490×0.085 + 0.243154×0.092 + 0.239869×0.098 + 0.235487×0.104 = **0.094295**.

Combined base σ for deaths `new` = √(σ_case,k² + σ_CFR,k²): √(0.016573+0.007225) = √0.023798 = 0.154266 (+1); √(0.040130+0.008464) = √0.048594 = 0.220441 (+2); √(0.078850+0.009604) = √0.088454 = 0.297412 (+3); √(0.131833+0.010816) = √0.142649 = 0.377689 (+4). For the cumulative increment: 0.154266 (+1); √(0.022238+0.007787) = √0.030025 = 0.173277 (+2); √(0.033746+0.008337) = √0.042083 = 0.205142 (+3); √(0.049565+0.008892) = √0.058457 = 0.241780 (+4). Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.169693 / 0.186662 | 0.242485 / 0.266733 | 0.327153 / 0.359869 | 0.415458 / 0.457004 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.169693 / 0.186662 | 0.190605 / 0.209665 | 0.225653 / 0.248218 | 0.265958 / 0.292554 |

Worked example (deaths `new` +1, m = 301): lo90 = 301 × exp(−1.6449 × 0.169693) = 301 × exp(−0.279147) = 301 × 0.756429 = 227.7 → **228**; lo50 = 301 × exp(−0.114458) = 301 × 0.891848 = 268.5 → **268**; hi50 = 301 × exp(0.125904) = 301 × 1.134174 = 341.4 → **341**; hi80 = 301 × exp(0.239227) = 301 × 1.270268 = 382.4 → **382**; strict lognormal hi90 = 301 × exp(0.307041) = 301 × 1.359396 = 409.2 → 409, bumped (+4.5%) to **428**.

**The harmonisation point mass, reduced again.** On top of the lognormal I mix in a discrete jump of **+280 confirmed deaths**, representing re-application of the Ituri data-harmonisation of 29 October. **I cut the total probability from 0.03 to 0.02 across the window** (p = 0.005 per horizon; the cumulative-increment rows use the running sums 0.005, 0.010, 0.015, 0.020), because the step has now stayed withdrawn for forty-three reporting days and the consolidated feed shows no harmonisation-type conflict after 2026-11-06. Absorption check — for the `new` rows at p = 0.005 the mixture's 95th percentile is P(L > x) = (0.05 − 0.005)/0.995 = 0.045226 → z = 1.6922, giving 301×exp(1.6922×0.186662) = **413** (< 428), 257×exp(1.6922×0.266733) = **404** (< 419), 251×exp(1.6922×0.359869) = **462** (< 479), 245×exp(1.6922×0.457004) = **531** (< 551) — all absorbed inside the generic bump. For the cumulative rows: +1 **413** < 428 ✓; +2 at p = 0.010 → z = 1.7458 → 558×exp(0.366036) = **805** < 827 ✓; +3 at p = 0.015 → z = 1.8050 → 809×exp(0.448033) = **1,266** < 1,284 ✓; **+4 at p = 0.020 → z = 1.8720 → 1,054×exp(0.547661) = 1,823 > the bumped 1,807**. Following the standing rule — *take the larger construction at each cell* — the deaths `cumulative` +4 hi90 is set to **1,823**, i.e. 6,598 + 1,823 = **8,421** (it remains inside the comonotone bound of 1,877, §7.2). This is the **only** cell in the CSV where the point mass, rather than the generic bump, governs the published number.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **50.13%–50.53%**; +2 **50.25%–50.98%**; +3 **50.36%–51.41%**; +4 **50.44%–51.80%**. The whole grid sits within about 1.9 points of the anchor's 49.95% and far below the 63.94% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ~44%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **287 → 386 → 544 → 716**; `cumulative` increment **287 → 623 → 1,122 → 1,794**. As fractions of the median: `new` 0.56 → 0.87 → 1.24 → 1.67; `cumulative` increment 0.56 → 0.65 → 0.80 → 0.98. Deaths, 90% `new` widths: **200 → 247 → 332 → 427**; as fractions of the median 0.66 → 0.96 → 1.32 → 1.74.

- **Cases are essentially unchanged at +1** (0.56 vs 0.55 last round) and **wider at +3/+4** (1.24/1.67 vs 1.16/1.55). The +3/+4 widening is σ_r 0.082 → 0.088 plus the holiday term: the sign of the national trend is no longer settled, with one estimator above 1.00 for the first time in six rounds.
- **+1 is the tightest** because most confirmations landing in the next eight days come from infections that have already occurred, and because the realised weekly scatter of this series is 5.1%. It is not tighter still because the window is eight days rather than seven and because a single batch day can move 40 cases.
- **Deaths are wider than cases at +1 relative to the median** (0.66 vs 0.56), but the gap has narrowed from last round (0.69 vs 0.55). That is σ_CFR falling 0.095 → 0.085: a second confirming week has reduced, not eliminated, the ratio uncertainty.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.973 (14-day block) against 1.009 (21-day block), with Ituri at ~0.99/week against North Kivu at ~1.02–1.07/week. My +4 `new` 90% band spans a factor of 939/223 = **4.21** once observation noise and the discrete-event bump are added.
- **The holiday term adds little to the cumulative rows by design** (§4.8): it raises the +2 `new` width by about 1.5% but the +3 and +4 cumulative widths by under 0.3%, because a deferral between adjacent windows cancels in a running total.

## 8. Scoring the previous round

`forecasts/numbers/2026-12-08.csv` was issued from anchor **2026-12-05 (12,758 / 6,332)** with horizon +1 = **2026-12-13** over 8 days (12-06 … 12-13). **Seven of those eight days are now published**; the eighth (12-13) is not yet in the series, so the scoring below is partial and pro-rata.

| target | prior quantiles (+1, 8 d) | realised (7 of 8 days) | pro-rata verdict |
|---|---|---|---|
| DRC new cases, 12-06→12-13 | median **500**; 50% band 455–555; 90% band 397–673 | **452** in 7 days | pro-rata median 500×7/8 = 437.5 → **+3.3%**. Full-window projection ≈ 452 + ~64 = **~516**, between hi10 (510) and hi20 (520) → about the **62nd percentile** — comfortably inside the 20% band |
| DRC new deaths, 12-06→12-13 | median **300**; 50% band 267–342; 90% band 225–431 | **266** in 7 days | pro-rata median 300×7/8 = 262.5 → **+1.3%**. Full-window projection ≈ 266 + ~36 = **~302**, just above the median → about the **53rd percentile** — essentially exact |
| DRC cumulative cases at 12-12 | implied path 12,758 → 13,258 at 12-13 | **13,210** | on track ✓ |
| DRC cumulative deaths at 12-12 | implied path 6,332 → 6,632 at 12-13 | **6,598** | on track ✓ |
| Marginal CFR call (0.600 at +1) | — | 266/452 = **58.85%** | **1.15 points high** — a direct hit after the previous round's 11.6-point miss. Carrying two-thirds of the ten-point jump was the right call |
| Base weekly level (445) | — | realised Saturday week **452** | **1.6% low**, inside the band |
| Sustained weekly factor (0.978) | — | realised step **1.027**; eight-week fit **0.9853**; blocks 0.973 / 1.009 / 0.988 | **too steep** — the main error of the round |
| North Kivu call (base 255, r = 1.00) | — | realised **270** (step 1.067) | **5.9% low**; the plateau did not hold |
| Ituri call (base 175, r = 0.94 → 164.5) | — | realised **170** (step 0.994) | **3.3% low**; the decline stalled |
| Haut-Uélé call (16/week) | — | realised **11** | 45% high, but only ~1% of the national total |
| Harmonisation point mass (+280 at p = 0.03) | — | step **did not recur** | **correctly kept out of the median; probability cut again** |
| Health-zone footprint (dropped as unverifiable) | — | **69 of 178 (38.8%)**, stated in all seven sitreps | the figure I could not reproduce last round **is** in the repository; restored (§3) |

**Verdict: the best-calibrated round of the series on both metrics.** Cases landed at ≈62nd percentile and deaths at ≈53rd. The one real error is the **trend**: I carried −2.2%/week against a realised +2.7% single step, because I extrapolated an Ituri decline that stalled and assumed a North Kivu plateau that broke.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 central; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 central; 10-13 low ~17%; 10-20 cases near-exact, deaths low ~15–20%; 10-27 central; 11-03 high ~10% cases / ~17% deaths; 11-10 low ~4% cases / ~13% deaths; 11-17 near-exact; 11-24 low ~18% cases, high ~7% deaths; 12-01 cases near-exact (−1.4%), deaths low ~19%; **12-08 cases low ~3%, deaths low ~1% — central**. Of nineteen scored rounds, nine low, five high, five central. The recurrent failure modes remain **lagging a genuine regime change by one round** and **over-reacting to a short window that looks like one**; this round's trend error is the first kind, applied to the *provincial decomposition*.

**What I changed as a result.**
- **Raised the case base 445 → 453** (+1.8%), to the trailing-7 and the middle of a 446–464 block range, and **stopped trimming below the trailing-7** because there is no batch artefact this week to trim for.
- **Softened the sustained weekly case factor 0.978 → 0.985** (−2.2%/week → −1.5%/week). This is the main median change and it is the direct lesson of §8: both provincial calls erred in the same direction and the national step printed above 1.00.
- **Rebuilt the provincial decomposition** around Ituri *flattening* (base 170 at 0.96/week, not 175 at 0.94) and North Kivu *growing then turning* (base 270 at 1.02/1.01/1.00/0.99, not 255 flat). Haut-Uélé cut 16 → 11.
- **Lowered the marginal CFR 60.0% → 58.6%** and let it drift to 57.0%, tracking the realised 58.85% rather than either the 62.7% spike or the 54.25% eight-week pooled value, and **restored a flat-to-rising treatment-centre component** because the living-confirmation pool recovered +10% instead of falling further.
- **Cut σ_CFR 0.095 → 0.085** (and the +2…+4 values correspondingly): two consecutive weeks now define the elevated regime, and the recovery-surge artefact unwound as diagnosed.
- **Raised σ_r 0.082 → 0.088** because the sign of the national trend is now genuinely contested, and **cut σ_L 0.050 → 0.048** and **σ_obs 0.078 → 0.075** because the anchor week is clean and the residual sd fell to 5.1%.
- **Added a holiday-reporting term** at +2 and +3 (σ_hol = 0.035, ρ = −0.5 between the two inside cumulative rows), with no median adjustment.
- **Cut the harmonisation point mass** from p = 0.03 to **p = 0.02** and re-ran the absorption check cell by cell; it governs exactly one published number (deaths cumulative +4 hi90).
- **Restored the affected-health-zone signal** (69 of 178, static for seven reports, with 19 zones past 42 days) after last round dropped it as unverifiable.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov; consolidated totals absorbed every gap, so gaps shift timing not level. **There has been no gap since 2 November**, and the window 12-06…12-12 is complete.
- **13,210 / 6,598 belongs to reporting day 2026-12-12**, verified three ways (CSV row; metadata `github` latest values plus the `insp_fallback` pointer to SitRep N°212; the N°212 narrative's 52 new cases and 23 new deaths against the 12-11 cumulative, with the printed CFR of 49.9% matching 6,598/13,210 = 49.947%).
- **The anchor week reconciles exactly on four independent channels on all seven days** — national cumulatives, national narrative dailies, provincial splits, and the Ituri and North Kivu provincial cumulative records. Nothing in this round rests on an imputed day. The only internal inconsistency is N°208's "(58 cases)" comparator (§4.6), which I do not use.
- **The +1 window is an 8-day bridge** (12-13 … 12-20). The case and death medians are built from daily rates and multiplied by 8, not by 7; a bridge-variance term is carried at +1 only.
- **The 29 October Ituri death harmonisation is treated as rejected.** The series governs; 2026-10-30 remains 5,058. The probability that the ≈+280 step returns is carried explicitly at 0.02 and governs exactly one published cell.
- **Holiday reporting is assumed to shift counts between adjacent windows, not to change the level.** If instead INSP suspends reporting for several days around 25 December or 1 January and the backlog lands after 2027-01-10, my +2/+3 are high and my +4 low; if it lands inside the window the cumulative rows are unaffected. The σ_hol term is sized for the first case and the ρ = −0.5 treatment for the second.
- **Testing volume is treated as stable-to-rising with yield falling.** North Kivu analysed 1,792 samples in the anchor week (256/day) with new-sample positivity falling 19.4% → 6.7% across the week; Ituri analysed 237/189/270/244 on the four days reported. Under my standing rule the denominator is stable-to-rising and the signal points mildly **down**, which is the main support for carrying −1.5%/week rather than flat.
- **The marginal-CFR level is a reported-series phenomenon**, driven by the degree of post-mortem ascertainment, the lag between confirmation and death, the pace of outcome reporting and the provincial mix — not by an inference about true lethality. I forecast reported counts only.
- All provinces continue to be counted inside the national total as at the anchor; five of the eight affected provinces notified **zero** confirmations on every day of the anchor week and are carried at ~2/week in aggregate.
- Control and follow-up re-samplings continue to be excluded from "new confirmed cases".
- 2026-10-07 and 2026-10-08 remain blank in the series; their contribution is fully captured by the 10-09 cumulative, and they lie outside every window used here.
- **Pharmaceutical interventions: a null *measurable* effect on reported counts within the window** (§6.3) — not an assumption that they are absent or ineffective, only that the population-level coverage evidence in the sources I read (hundreds of persons vaccinated per day against ≈450 confirmations per week, mostly front-line providers and high-risk contacts, with efficacy research against this virus species itself still ongoing per the repository) does not support a measurable, separable effect at these horizons. I did not open the records describing treatment-centre-based clinical programmes, so I make no claim about them in either direction.
- **Non-pharmaceutical effects are supported, mixed in sign, and already embedded in the observed data** (§6.3). I do not credit or debit any of them a second time.
- The medevacked cases in Europe and the Kenyan and Nigerian importations stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **Whether North Kivu's re-acceleration continues.** The sequence 169, 227, 255, 253, 270 is one flat week inside a rising run. I carry 1.02 decaying to 0.99. If NK runs at 1.05/week my +4 is about 11% low; if it turns down with the falling positivity my +4 is about 7% high. This is the single largest uncertainty of the round and it is what σ_r = 0.088 is sized for.
- **Whether Ituri's decline has genuinely stopped or merely paused.** 227, 199, 185, 171, 170. One flat week after four falling ones. I carry 0.96 and can defend neither 0.99 nor 0.93 against it.
- **The conflict between falling new-sample positivity and rising North Kivu confirmations.** Positivity on new samples in the province fell from ~19–24% to ~7–10% across the anchor week while confirmations rose 6.7%. Either detection is broadening ahead of transmission (bearish for future counts) or the denominator composition changed. I cannot tell from the repository, and I split the difference by carrying a gentle decline.
- **Holiday reporting.** No precedent exists in this outbreak's record and no announcement appears in the sitreps. σ_hol = 0.035 with ρ = −0.5 is a judgement, not a measurement.
- **How much of the CFR step is permanent.** Two weeks at 58.9% and 62.7% against six weeks at 48.6–55.0%. I carry 58.6% drifting to 57.0%. If it reverts to ~54% my +4 deaths are ~5% high; if it persists at 61% they are ~7% low.
- **Haut-Uélé.** 35, 27, 30, ~15, 11 over five weeks. I carry 11 → 9; that is a guess within a factor of two, worth ~1% of the national total.
- **Tshopo and the periphery.** One confirmation in the whole week. I carry 2/week in aggregate; that is a guess.
- **The isolation column** (§4.9). Unresolved since the 11-23 break; forecast nothing from it.
- **National care-capacity data are five weeks stale.** No *national* bed figure after 7 November exists in the repo; I have current North Kivu occupancy only.
- **No independent cross-check exists after 17 November.** The newest WHO AFRO file is 2026-11-15 and the newest Africa CDC sitrep 2026-11-17. Everything in the last four weeks rests on INSP alone.
- **Whether the Ituri death harmonisation returns.** Still the largest single discrete risk, now much reduced. I chose p = 0.02 over four weeks and a size of 280. I can defend the order of magnitude and not the number.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With 34.7% of confirmations arriving post-mortem and contact follow-up at 75–84% against a 95% threshold, reported counts remain a lower bound on infections, and the reported CFR (49.95% cumulative; 63.94% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 8 days** 2026-12-13 … 2026-12-20 (`days_from_anchor` = 8); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 15 / 22 / 29).
- Cumulative quantiles ≥ anchor (13,210 cases, 6,598 deaths) at every quantile and horizon — the minima are 13,617 and 6,826 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 13,617 ≤ 13,941 ≤ 14,211 ≤ 14,431; cases lo10 13,715 ≤ 14,148 ≤ 14,571 ≤ 14,981; cases median 13,724 ≤ 14,168 ≤ 14,606 ≤ 15,036; cases hi80 13,838 ≤ 14,417 ≤ 15,066 ≤ 15,788; cases hi90 13,904 ≤ 14,564 ≤ 15,333 ≤ 16,225; deaths lo90 6,826 ≤ 7,006 ≤ 7,156 ≤ 7,279; deaths median 6,899 ≤ 7,156 ≤ 7,407 ≤ 7,652; deaths hi90 7,026 ≤ 7,425 ≤ 7,882 ≤ 8,421).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 13,210+407 = 13,617 … 13,210+694 = 13,904; deaths 6,598+228 = 6,826 … 6,598+428 = 7,026.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly and the schema of `forecasts/numbers/2026-12-08.csv`; `country` = DRC on every row; `forecast_date` = 2026-12-15 and `anchor_date` = 2026-12-12 on every row.
- No file from a previous round was overwritten: `forecasts/numbers/2026-12-15.csv` and `reasoning/2026-12-15_numbers-forecast.md` are new paths. No other file in the repository was touched.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or one of the `data/*-summaries/` records listed in §1, each of which was read this run. All arithmetic in §3–§7 was done by hand and is shown; no script was written or run.
