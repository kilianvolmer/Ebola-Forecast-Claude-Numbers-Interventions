# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-12-22 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-12-22T06:05Z — only material already committed in this repository at that moment. No web access.
**Output CSV:** `forecasts/numbers/2026-12-22.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — the national curve has finally turned down, but only because Ituri is collapsing faster than North Kivu is growing.** The Saturday-aligned week to 2026-12-19 printed **427 confirmed cases** (from 452) and **245 confirmed deaths** (from 266) — the lowest weekly case total since the week to 2026-10-10. The whole of that −25 is a provincial crossover: **Ituri fell 170 → 133 (step 0.78)** while **North Kivu rose 270 → 287 (step 1.06)**, its sixth consecutive week of growth, and Haut-Uélé fell 11 → 6. North Kivu is now **67.2%** of national confirmations. Last round I carried Ituri at 0.96/week and it came in 18.5% below my build; I carried North Kivu at 1.02/week and it came in 4.2% above — the **second consecutive round** both calls erred in those directions. I therefore recalibrate hard: **Ituri base 135 at 0.93/week** (was 170 at 0.96) and **North Kivu base 287 at 1.04 decaying to 0.995** (was 270 at 1.02 → 0.99). The two routes — top-down (−1.3%/week) and bottom-up (−0.8%/week) — now disagree in magnitude but agree in sign, and I blend to a **sustained −1.3%/week**.

Two structural features make this round different from every previous one. First, the **anchor is a Friday (2026-12-18)** because the final CSV row (2026-12-19) has *blank* confirmed-case and confirmed-death fields — the parser read that sitrep's daily cell, not its cumulative. Second, and more usefully, **the 2026-12-19 daily increments are nonetheless recoverable in-repo** (71 cases, 43 deaths; cumulative 13,637 / 6,843), from both the N°219 narrative in `spread_summary.json` and the `insp_fallback` block of the metadata. One of the nine days of the +1 bridging window is therefore **already observed**, and I condition on it: the +1 predictive distribution is a *shifted* lognormal, 71 banked plus 489 at risk, which is why the +1 band is the tightest I have published (90% width 0.52× the median against 0.56× last round).

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-12-18** (`DRC,2026-12-18,13566,6800,3815,,,1036,`), plus a final row `DRC,2026-12-19,,,3849,,,909,` whose confirmed-case and confirmed-death fields are **blank**. Every day 12-13 … 12-18 has a row; no gap anywhere since 2026-11-02 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds all four live columns with `latest_date: 2026-12-18` (cases **13,566**, deaths **6,800**, recovered 3,815, isolation 1,036). The `insp_fallback` block for **2026-12-19** names SitRep N°219 (`insp.cd/sitrep-n219-mve-bdbv-19-12-2026/`) and carries `national_cumulative_confirmed_cases: "71"`, `national_cumulative_confirmed_deaths: "43"` — i.e. the *daily* cells, which is why the combined file left 12-19 blank. `github_parser_conflicts` for 12-13 … 12-18 are all of the same parser-read-the-daily-not-the-cumulative kind and `github_retained` in every case — **no harmonisation-type conflict since 2026-11-06** |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP reports for reporting days **2026-12-13 … 2026-12-19**, screened 12-16 … 12-22. The newest non-INSP item in the whole file remains **AfricaCDC 2026-11-17**; newest WHO AFRO **2026-11-15**. Both are now five weeks older than the anchor |
| `data/spread-summaries/spread_summary.json` | National INSP narrative for SitReps **N°213–N°219** (daily national new cases and deaths, the community/treatment-centre death split, the provincial split, the affected-health-zone count); the Ituri and North Kivu provincial records (daily new cases, daily deaths, provincial cumulatives); a handful of health-zone records used only as consistency checks |
| `data/npi-summaries/npi_summary.json` | Population-level surveillance **aggregates only**: daily national alert volumes and validation rates (16–19 Dec); national and provincial contact-follow-up rates and contact pools (16–19 Dec); aggregate provincial sample throughput for 16–19 Dec (counts received / analysed and the resulting positivity percentages); points-of-entry traveller throughput and screening rates; decontamination/ring-opening completion rates |
| `data/pharma-summaries/pharma_summary.json` | Population-level care-capacity head-counts and **vaccination-coverage head-counts only**: North Kivu treatment-centre bed occupancy 16–19 Dec (684, 703, 623, 578 patients; 435/562 = 77% then 459/562); Ituri bed occupancy ≈26–30%; numbers of persons vaccinated per day and cumulatively by province |
| `data/context-summaries/context_summary.json` | Pillar-level challenges and partner-support context for 16–19 Dec; front-line-worker infection counts by province; the national/provincial cumulative-lethality figures INSP prints |
| `forecasts/numbers/2026-12-15.csv`, `reasoning/2026-12-15_numbers-forecast.md` | My previous round, used as a prior and scored in §8. **No `prior_forecasts/` mount this session**; the prior is in-repo |

Latest authoritative report in repo: **INSP SitRep N°219, reporting day 2026-12-19**. No independent cross-check exists after 2026-11-17.

**Files and records I did not read this run, and the consequence.** The four `*-summaries` JSON files hold dozens of sub-national and thematic records. I read the national INSP record, the Ituri and North Kivu provincial records, a few health-zone records as arithmetic checks, the laboratory-throughput record, the alert and contact-follow-up records, the care-capacity head-count record, the vaccination-coverage record and the coordination/points-of-entry context records, and no others. Every provincial figure below is derived by hand from those records; no health-zone-level number is forecast.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples received/analysed and the resulting positivity percentages, alert volumes, contact-follow-up percentages, bed head-counts and occupancy rates, numbers of persons vaccinated, traveller-screening rates. Several records in `pharma_summary.json` mix those aggregates with clinical and protocol-like material (treatment-centre case-management programmes, named products, prophylaxis regimens, trial designs). From those records I took **nothing but the head-counts** — patients in beds, beds occupied, persons vaccinated — and ignored the remainder; I did not retrieve, restate, transform, store or reconstruct any laboratory method, sampling or diagnostic procedure, pathogen-handling step, clinical-care instruction, dose or regimen, or study design, and I did not use memory, analogy or background knowledge to fill any such detail in. Where safe separation was not reliable, I left the passage unused. Nothing below names or describes a clinical product, regimen or procedure.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-November = 31+28+31+30+31+30+31+31+30+31+30 = **334**.
- 2026-12-18 → day-of-year 334+18 = 352; (352−1) mod 7 = 351 mod 7; 7×50 = 350, so 351−350 = **1**; Thu+1 = **Friday**.
- 2026-12-22 → day 356; 355−350 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).
- 2026-12-27 → day 361; 360−357 = 3; Thu+3 = **Sunday** ✓. 2027-01-03 = 12-27+7 → Sunday ✓; 01-10 ✓; 01-17 ✓.

The first four Sundays strictly after 2026-12-22 are therefore **2026-12-27, 2027-01-03, 2027-01-10 and 2027-01-17**, as the contract states.

**Anchor.** `anchor_date` = **2026-12-18** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases *or* deaths. The 2026-12-19 row exists but reports **neither** (both fields blank), so it cannot be the anchor. Anchors: **13,566 confirmed cases** and **6,800 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-12-18,13566,6800,3815,,,1036,`; the metadata `github` blocks (`latest_date 2026-12-18`, `latest_value` 13566 / 6800 / 3815 / 1036); and the N°218 narrative in `spread_summary.json` — *"N°218 for the reporting day of 18 December 2026 records 73 new confirmed cases nationally … an increase of 52.1% on the previous day (48 cases), together with 33 confirmed deaths (22 community deaths confirmed by post-mortem swab and 11 deaths in treatment centres) … North Kivu (53), Ituri (19) and Haut-Uele (1)"*. Checks: provincial split 53+19+1 = **73** ✓ = 13,566 − 13,493; death split 22+11 = **33** ✓ = 6,800 − 6,767; 73/48 = 1.521 ✓ matching the printed 52.1%; cumulative CFR 6,800/13,566 = **50.125%**, matching the 50.1% INSP prints for 18 December in `context_summary.json` ✓.

**The 2026-12-19 day is observed even though the series row is blank.** Two independent in-repo channels give it: (i) the metadata `insp_fallback` block for 2026-12-19 carries `"national_cumulative_confirmed_cases": "71"` and `"national_cumulative_confirmed_deaths": "43"` — the sitrep's *daily* cells, mis-mapped by the parser, which is why the combined file blanked them; (ii) the N°219 narrative states *"71 new confirmed cases nationally in the past 24 hours and 43 confirmed deaths (28 community deaths confirmed by post-mortem swab and 15 deaths in treatment centres), bringing the cumulative national total to 13,637 confirmed cases and 6,843 confirmed deaths (case fatality 50.2%)"*. Arithmetic: 13,566+71 = **13,637** ✓; 6,800+43 = **6,843** ✓; 6,843/13,637 = **50.18%**, matching the printed 50.2% ✓; the provincial split is Ituri 25 + North Kivu 46 = **71** ✓ with all six other provinces at zero. The parser-daily mapping is confirmed on every recent day: parser 73/33 on 12-18 = the series increment 73/33; 48/26 on 12-17 ✓; 53/31 on 12-16 ✓; 46/32 on 12-15 ✓; 68/43 on 12-14 ✓; 52/23 on 12-12 ✓.

Because INSP cumulatives are running totals, the 71 cases and 43 deaths of 12-19 **will be inside** whatever cumulative is published on 2026-12-27. I therefore **condition on them** (§7.1). This is the first round in which part of the +1 window is already observed at issue time.

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-12-27 | **9** | the 9 days 12-19 … 12-27 (of which 12-19 is observed) |
| +2 | 2027-01-03 | 16 | the 7 days 12-28 … 2027-01-03 |
| +3 | 2027-01-10 | 23 | the 7 days 2027-01-04 … 2027-01-10 |
| +4 | 2027-01-17 | 30 | the 7 days 2027-01-11 … 2027-01-17 |

Count checks: 12-19, 20, 21, 22, 23, 24, 25, 26, 27 = **9 days** ✓. December has 31 days, so 12-18 → 2027-01-03 is (31−18)+3 = **16** ✓, → 01-10 is **23** ✓, → 01-17 is **30** ✓. `cumulative` = the reported cumulative count on `horizon_date`.

**No day-of-week adjustment**, as in every previous round. The last five Sundays printed 48 (11-29), 82 (12-06), 68 (12-13) against trailing-week means of 71.0, 67.7, 64.6 — ratios 0.68, 1.21, 1.05. There is no stable weekday pattern. Weekly totals are built as rolling seven-day sums. The +1 window is scaled by days, not weekday-weighted.

## 3. Pipeline closure — a complete, near-exactly reconciling Saturday-aligned week

The INSP narrative gives national new confirmed cases and deaths for **every** reporting day 12-13 → 12-19. Against the CSV cumulatives (and, for 12-19, the narrative cumulative):

| day | SitRep | new cases (provincial split) | cum. cases | implied daily | new deaths (community + CTE) | cum. deaths | implied daily |
|---|---|---|---|---|---|---|---|
| 12-12 (Sat) | N°212 | 52 | 13,210 | — | 23 (14+9) | 6,598 | — |
| 12-13 (Sun) | N°213 | 67 (Ituri 15, NK 51, HU 1) | 13,278 | **68** ⚠ | 36 (29+7) | 6,635 | **37** ⚠ |
| 12-14 (Mon) | N°214 | 68 (Ituri 27, NK 38, HU 3) | 13,346 | **68** ✓ | 43 (26+17) | 6,678 | **43** ✓ |
| 12-15 (Tue) | N°215 | 46 (Ituri 15, NK 30, HU 1) | 13,392 | **46** ✓ | 32 (19+13) | 6,710 | **32** ✓ |
| 12-16 (Wed) | N°216 | 53 (Ituri 17, NK 36) | 13,445 | **53** ✓ | 31 (20+11) | 6,741 | **31** ✓ |
| 12-17 (Thu) | N°217 | 48 (Ituri 15, NK 33) | 13,493 | **48** ✓ | 26 (14+12) | 6,767 | **26** ✓ |
| 12-18 (Fri) | N°218 | 73 (NK 53, Ituri 19, HU 1) | 13,566 | **73** ✓ | 33 (22+11) | 6,800 | **33** ✓ |
| 12-19 (Sat) | N°219 | 71 (Ituri 25, NK 46) | 13,637* | **71** | 43 (28+15) | 6,843* | **43** |

\* narrative cumulative; the CSV row for 12-19 is blank (§2).

Checks, all by hand:
- **Provincial splits sum to the narrative national figure every day:** 15+51+1 = 67; 27+38+3 = 68; 15+30+1 = 46; 17+36 = 53; 15+33 = 48; 53+19+1 = 73; 25+46 = 71 ✓.
- **Death-component splits sum every day:** 29+7 = 36; 26+17 = 43; 19+13 = 32; 20+11 = 31; 14+12 = 26; 22+11 = 33; 28+15 = 43 ✓.
- **Seven-day case total (series + narrative cumulative):** 13,637 − 13,210 = **427**. Narrative daily sum: 67+68 = 135; +46 = 181; +53 = 234; +48 = 282; +73 = 355; +71 = **426** — a **one-case residual** at 12-13 (narrative 67 against a series increment of 68). The series governs; the residual is 0.2% of the week and nothing below depends on it.
- **Seven-day death total:** 6,843 − 6,598 = **245**. Narrative sum: 36+43 = 79; +32 = 111; +31 = 142; +26 = 168; +33 = 201; +43 = **244** — the same one-unit residual at 12-13.
- **Provincial weekly totals:** Ituri 15+27+15+17+15+19+25 = **133**; North Kivu 51+38+30+36+33+53+46 = **287**; Haut-Uélé 1+3+1+0+0+1+0 = **6**; everything else **0**. Sum 133+287+6 = **426** ✓ against the narrative 426.
- **Independent provincial cross-check.** The Ituri record gives cumulative **8,723** cases / **4,170** deaths at 12-19 against 8,590 / 4,089 at 12-12 → **+133 / +81** ✓ matching the daily sums. The North Kivu record gives **4,150** / **2,373** against 3,863 / 2,212 → **+287 / +161** ✓. Provincial deaths 81+161 = 242 against a national 245 (residual: Haut-Uélé plus the 12-13 unit) ✓.
- **Anchor-day provincial reconciliation.** Ituri 8,698 (12-18) + North Kivu 4,104 (= 4,150 − 46) = 12,802; national 13,566 − 12,802 = **764** for the six other provinces, against 757 at 12-12 — a rise of 7 over six days, matching Haut-Uélé's 6 plus the one-unit residual ✓.
- **Trailing-7 at 12-19:** cases **427**; deaths **245**. Marginal CFR **245/427 = 57.38%**.
- **Cumulative CFR** 6,843/13,637 = **50.18%**, up from 49.95% at 12-12 — **+0.23 points/week**, a slower drift than the +0.32 of the previous week (because the marginal ratio is falling). INSP's printed figure tracks it: 50.0, 50.0, 50.1, 50.1, 50.1, 50.1, 50.2.
- **Resolved outcomes.** Recovered 3,721 (12-12) → 3,849 (12-19) = **+128 in seven days (18.3/day)**, essentially identical to the previous week's +125 (17.9/day). The reversion I diagnosed two rounds ago has held. Active (cases − deaths − recoveries) = 13,637 − 6,843 − 3,849 = **2,945** against 2,891 at 12-12.
- **Footprint.** N°213–N°219 all state the national count remaining **69 of 178** affected health zones (38.8%) and **249 of 3,104** health areas (8.0%). The footprint has now been static for **fourteen consecutive reports**. Ituri remains at 28 of 36 zones (77.8%).

## 4. Reporting artefacts identified and how they were handled

**4.1 The blank 12-19 row is a parser artefact, not a reporting gap — and it is recoverable.** §2 documents the two channels and the six-day verification of the parser-daily mapping. Consequence for the forecast: the **anchor** is 12-18 (series rule), but the **information set** runs to 12-19. The +1 window therefore has one of nine days observed, and I model +1 as `71 + (8-day lognormal)`. If I had instead ignored 12-19 I would have had to widen +1 by roughly 15% for no reason; if I had moved the anchor to 12-19 I would have violated the spec. This is the single most consequential modelling choice of the round and it is stated explicitly so a reader can undo it.

**4.2 The provincial crossover is the central finding.** Saturday-aligned provincial weeks, differenced by hand from the provincial cumulatives:

| province | wk to 11-15 | wk to 11-22 | wk to 11-29 | wk to 12-05 | wk to 12-12 | **wk to 12-19** | step ratios |
|---|---|---|---|---|---|---|---|
| **Ituri** (… 8,420 → 8,590 → 8,723) | 227 | 199 | 185 | 171 | 170 | **133** | 0.877, 0.930, 0.924, 0.994, **0.782** |
| **North Kivu** (… 3,593 → 3,863 → 4,150) | 169 | 227 | 255 | 253 | 270 | **287** | 1.343, 1.123, 0.992, 1.067, **1.063** |
| **Haut-Uélé** | 35 | 27 | 30 | ~15 | 11 | **6** | falling |
| **Tshopo + periphery** | 10 | 1 | 10 | ~1 | 1 | **0** | at zero |
| **national** | 456 | 445 | 497 | 440 | 452 | **427** | 8-week fit 0.9864/wk |

The national −25 decomposes exactly: Ituri −37, North Kivu +17, Haut-Uélé −5, periphery −1 → **−26**, against the series' −25 (the one-unit residual) ✓. North Kivu is now **287/427 = 67.2%** of national confirmations and **161/245 = 65.7%** of national deaths; Ituri is 31.1% and 33.1%. Because the growing province is gaining weight, a *constant* pair of provincial rates would make the national rate drift **upward** over the forecast window even while both provinces behave as observed. That compositional effect is why my bottom-up build (−0.8%/week) is flatter than my top-down fit (−1.3%/week), and it is the main reason I did **not** extrapolate the national 0.945 single step.

**4.3 No single-day batch artefact this week.** The daily series 68, 68, 46, 53, 48, 73, 71 has max/min = 1.59, inside the ordinary range. The high days are a Friday and a Saturday and the low day a Tuesday — no weekday pattern (§2). I therefore treat the week as a clean level reading. N°218's own "52.1% increase on the previous day" is simply 73/48 and reconciles exactly (§2) — unlike N°208 two rounds ago, there is no phantom comparator this week.

**4.4 The last three days are *hard*, not soft — and I do not chase them either.** 12-17, 12-18, 12-19 printed 48, 73, 71 = 192 over three days = **64.0/day = 448/week-equivalent**, against 61.0/day for the full week. Rolling seven-day sums across the week read 452, 468, 466, 444, 429, 424, 408, **427** — the rise at the end is the 52 of 12-12 dropping out, not a new level (408 − 52 + 71 = 427 ✓). Three days is noise. **The firmness is carried in the upper half of the +1 band (hi40–hi60 of the +1 `new` row is 604–633, a ~63–65/day path), not in the median.**

**4.5 The marginal CFR is reverting in an orderly way, for the third consecutive week.** Saturday-aligned weekly marginals: 48.6% (11-07), 53.7% (11-14), 54.4% (11-21), 49.5% (11-28), **62.7%** (12-05), **58.9%** (12-12), **57.4%** (12-19). The 12-05 spike has now given back about half. But the *composition* moved differently from last round's structural story: community post-mortem confirmations held **157 → 158/week** (share of confirmations **34.7% → 37.0%**, rising because the denominator fell), while **treatment-centre deaths fell 109 → 86/week** (15.57 → 12.29/day). The living-confirmation pool fell 295 → **269/week**. So the whole of the death decline sits in the treatment-centre component, which is also the noisier one. I read the 86 as partly genuine (the pool is smaller) and partly outcome-reporting timing, and carry **95/week** forward rather than 86 (§6.2).

**4.6 Laboratory throughput is stable and yield has stopped falling.** North Kivu samples analysed, 16–19 Dec: 376, 277, 435, 292 (≈345/day over those four days), against 287 provincial confirmations for the week. Positivity **on new samples** in the province: 18% (18 Dec), 14% (26/183, 19 Dec) — against 19.4% → 6.7% across the previous week. Ituri received/tested 228, 244, 266, 231, with new-sample positivity 16.8% (16/95) on 19 December. Under the rule I set several rounds ago — *positivity is informative only when the denominator is stable or moving against the positivity signal, and only when the reported counts move the same way* — the denominator is stable and the yield has **flattened in North Kivu and is mid-teens in Ituri**. Last round's sharply falling North Kivu yield pointed down and the province nonetheless grew; this round the yield signal is neutral. **I therefore no longer lean on positivity to justify a decline, which is part of why the carried national rate softened from 0.985 to 0.987.**

**4.7 Operational disruption in North Kivu.** `npi_summary.json` records that on 16 December infection-prevention and burial activities in the Beni health zone were **paralysed by a strike**, with only 7 of 63 rings opened (11.1%) and 9 of 66 households decontaminated; the strike was **lifted at the end of 17 December** after a session with the provincial coordinator, and ring-opening recovered to 72.4% (17 Dec), 82% (18 Dec) and 75.5% (19 Dec). A two-day interruption of field activity plausibly displaced some confirmations from 16–17 December (53, 48) into 18–19 December (73, 71). **I treat this as a within-week displacement with no level effect**, which is an additional reason to use the weekly total (427) rather than any three-day run.

**4.8 Holiday reporting — the window has moved onto the risk.** The **+1 window (12-19 … 12-27) now contains 24–26 December** and the **+2 window (12-28 … 01-03) contains 31 December and 1 January**. +3 and +4 are clean. The repository contains no precedent for this outbreak (it began in May 2026) and nothing in the INSP narrative announces a change of cadence; the only occurrence of "holiday" anywhere in `data/` is a July WHO logistics note about warehouse access, not reporting. A slowed laboratory or reporting cadence over a public holiday typically **moves confirmations between adjacent windows** rather than changing the level. I therefore add an independent per-window term σ_hol = **0.040** (up from 0.035) to the **+1 and +2** `new` rows, and treat the +1 and +2 holiday shocks as **negatively correlated (ρ = −0.5)** inside the cumulative rows so most of a deferral cancels in the running total (§7.1). **No median adjustment.** INSP has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov — none since 2 November — and every day since is present in the series.

**4.9 The withdrawn Ituri death harmonisation is now fifty reporting days old.** The 29 October exercise (printed Ituri death step 3,436 → 3,750) was reversed within 24 hours; 2026-10-30 remains **5,058** in the consolidated feed. Every December `github_parser_conflicts` entry is a parser-daily artefact and `github_retained`. **I cut the probability of a ≈+280 national death step inside the window from 0.02 to 0.015** (§7.3), keeping it non-zero because such reconciliations have recurred repeatedly across this outbreak. At that probability it is **fully absorbed** by the generic upper-tail bump in every cell this round — unlike last round, where it governed one published number.

**4.10 The isolation column, and a front-line-worker count that jumped.** `national_suspected_cases_in_isolation` reads 1,102 (12-13), 1,104, 1,135, 1,135, 1,143, 1,036, **909** (12-19) — a sharp fall at the end, consistent with the North Kivu bed head-count falling 703 → 623 → 578 across 17–19 December after 191 and 181 discharges. I still cannot tell from the repository whether the November break (2,124 → 1,161 on 11-23) was definitional or a clean-up, and **I forecast nothing from this column**. Separately, `context_summary.json` gives cumulative front-line professionals affected as **297 at 19 December (180 Ituri, 47 North Kivu, 57 Haut-Uélé, 12 Tshopo, 1 Bas-Uélé)** against 272 (…, 32 Haut-Uélé, …) at 12 December — a +25 step confined to Haut-Uélé, a province that reported only 6 confirmations all week. That is a retrospective count update, not incident transmission; **I forecast nothing from it** and it does not enter the national series.

**4.11 Right-truncation and the 9-day bridge.** The anchor's *cumulative* value is not provisional — the INSP series is a reported cumulative and is not revised except by harmonisation. But the anchor falls on a Friday, so the +1 window is 9 days. With 12-19 observed, only 8 days are at risk, so I **cut** σ_bridge from 0.030 to **0.025** at +1 only.

## 5. Case dynamics (arithmetic)

### 5.1 Saturday-aligned weekly totals

Weekly new confirmed cases, cum(d) − cum(d−7):

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 10-31 | 10,467 | 10,467 − 9,964 = 503 | — |
| 11-07 | 10,920 | 453 | 0.901 |
| 11-14 | 11,376 | 456 | 1.007 |
| 11-21 | 11,821 | 445 | 0.976 |
| 11-28 | 12,318 | 497 | 1.117 |
| 12-05 | 12,758 | 440 | 0.885 |
| 12-12 | 13,210 | 452 | 1.027 |
| 12-19 | **13,637** | **427** | **0.945** |

Sum of the eight: 503+453 = 956; +456 = 1,412; +445 = 1,857; +497 = 2,354; +440 = 2,794; +452 = 3,246; +427 = **3,673**; mean **459.1**. Last four mean 1,816/4 = **454.0**; first four mean 1,857/4 = **464.25**. Four-week-block ratio 454.0/464.25 = 0.97792 over four weeks → **−0.56%/week**.

Block estimators at the **anchor (12-18, 13,566)**, as weekly rates:
- trailing-7 = 13,566 − 13,158 (12-11) = **408**
- trailing-14 = (13,566 − 12,668)/2 = 898/2 = **449.0**
- trailing-21 = (13,566 − 12,254)/3 = 1,312/3 = **437.3**
- trailing-28 = (13,566 − 11,762)/4 = 1,804/4 = **451.0**
- trailing-35 = (13,566 − 11,316)/5 = 2,250/5 = **450.0**
- trailing-42 = (13,566 − 10,878)/6 = 2,688/6 = **448.0**
- trailing-49 = (13,566 − 10,414)/7 = 3,152/7 = **450.3**

Block estimators at the **information frontier (12-19, 13,637)**, which is what I actually build on:
- trailing-7 = **427**; trailing-14 = 879/2 = **439.5**; trailing-21 = 1,319/3 = **439.7**; trailing-28 = 1,816/4 = **454.0**; trailing-35 = 2,261/5 = **452.2**; trailing-42 = 2,717/6 = **452.8**; trailing-49 = 3,170/7 = **452.9**.

Daily counts, 12-13 → 12-19: 68, 68, 46, 53, 48, 73, 71. Last 7 = 427/7 = **61.00/day**; last 14 = 879/14 = **62.79/day**; last 21 = 1,319/21 = **62.81/day**; last 28 = 1,816/28 = **64.86/day**; last 3 = 192/3 = 64.00/day.

**The block estimators now span 427–455 (±3.1% around 441) — wider than last round's ±2%, because the trailing-7 has detached downward.**

### 5.2 Top-down rate estimators (all by hand)

**Log-linear fit to the eight Saturday weeks** (503, 453, 456, 445, 497, 440, 452, 427; x = 0…7). Natural logs built from ln 500 = 6.2146081, ln 450 = 6.1092476, ln 440 = ln 44 + ln 10 = 3.7841896 + 2.3025851 = 6.0867747, ln 400 = 5.9914645:
6.2205902, 6.1158921, 6.1224928, 6.0980745, 6.2085900, 6.0867747, 6.1136822, 6.0567889. Sum = **49.0228854**, mean **6.1278607**. x̄ = 3.5; Sxx = 2(3.5²+2.5²+1.5²+0.5²) = 2(12.25+6.25+2.25+0.25) = **42**.
Deviations: +0.0927295, −0.0119686, −0.0053679, −0.0297862, +0.0807293, −0.0410860, −0.0141785, −0.0710718 (sum ≈ 0 ✓).
Sxy = (−3.5)(0.0927295) + (−2.5)(−0.0119686) + (−1.5)(−0.0053679) + (−0.5)(−0.0297862) + (0.5)(0.0807293) + (1.5)(−0.0410860) + (2.5)(−0.0141785) + (3.5)(−0.0710718)
= −0.3245533 + 0.0299215 + 0.0080519 + 0.0148931 + 0.0403647 − 0.0616290 − 0.0354463 − 0.2487513 = **−0.5771487**.
slope = −0.5771487/42 = **−0.0137416/week** → r = e^−0.0137416 = **0.98635/week**.
Fitted level at x = 7 = e^(6.1278607 − 0.0137416×3.5) = e^(6.0797650) = 440 × e^(−0.0070097) = 440 × 0.9930148 = **436.9**.
Residuals: +0.0446338, −0.0463227, −0.0259804, −0.0366570, +0.0876001, −0.0204735, +0.0201756, −0.0229761 (sum ≈ 0 ✓); Σ² = 0.00199218+0.00214579+0.00067498+0.00134374+0.00767378+0.00041916+0.00040705+0.00052790 = **0.01518458** on 6 df → s = √0.00253076 = **0.0503** in logs, i.e. a **5.0% weekly residual sd** (5.1% last round).

**Block-on-block steps** (all ending 12-19).
- 14 d/14 d: 879 (12-06…12-19) vs 937 (11-22…12-05 = 12,758 − 11,821) → (879/937)^½ = e^(ln 0.938100 / 2) = e^(−0.0638950/2) = e^−0.0319475 = **0.96856/week**.
- 21 d/21 d: 1,319 (11-29…12-19) vs 1,328 (11-08…11-28 = 12,318 − 10,990) → (1,319/1,328)^⅓ = e^(−0.0068001/3) = **0.99774/week**.
- 28 d/28 d: 1,816 (11-22…12-19) vs 1,857 (10-25…11-21 = 11,821 − 9,964) → (1,816/1,857)^¼ = e^(−0.0223262/4) = **0.99443/week**.
- Last single step 427/452 = **0.94469**; two-step (427/440)^½ = e^(−0.0299902/2) = **0.98512**; four-step (427/445)^¼ = e^(−0.0412854/4) = **0.98973**.

**Independent estimate.** The newest WHO AFRO file in the repo carries data only to **15 November** and the newest Africa CDC sitrep to **17 November**; both are five weeks older than the anchor and I use neither to set the rate.

**The estimators span 0.945 to 0.998, with the eight-week fit at 0.9864, the two-step at 0.985 and the four-week block ratio at 0.9944.** The honest reading is *a gentle, genuine decline whose steepness is contested*, with the single 0.945 step the outlier.

### 5.3 Forward build and chosen central path

**Base level L.** Candidates at the 12-19 frontier: 427, 439.5, 439.7, 452.2, 452.8, 452.9, 454.0; eight-week fitted endpoint 436.9. The mean of the 7/14/21/28-day estimators is (427 + 439.5 + 439.7 + 454.0)/4 = 1,760.2/4 = **440.0**.

I carry **L = 433/week (61.857/day)**, measured as a 7-day rate centred on **2026-12-16** (the midpoint of 12-13…12-19). It is 1.4% above the trailing-7 (427), 0.9% below the eight-week fitted endpoint (436.9), 1.5% below the trailing-14 and **inside the range of every backward block estimator** (427–454) — the standing rule adopted after the 11-24 failure. I do not sit on the trailing-7 itself because that week contains a two-day field-activity interruption in Beni (§4.7) and because six of the seven other block estimators are above it.

**Weekly factor.** Estimator consensus 0.945–0.998; eight-week fit 0.9864; four-week block 0.9944; two-step 0.9851. The bottom-up provincial build (below) implies **0.9917**. I carry a **sustained weekly factor of 0.987**, i.e. **−1.3%/week** — a touch softer than last round's 0.985, because (i) the bottom-up route is now *flatter* than the top-down one thanks to the compositional shift toward growing North Kivu (§4.2), and (ii) the positivity signal that argued for a steeper decline last round has flattened (§4.6). I do not go to 1.00 because Ituri is falling at ~0.9/week, Haut-Uélé is nearly out, the periphery is at zero, and the footprint has been static for fourteen reports.

**Top-down path.** Daily rate λ(t) = λ₀ g^t with λ₀ = **61.857/day at 2026-12-16** and g = 0.987^(1/7) = e^(ln 0.987 / 7) = e^(−0.0130851/7) = e^(−0.0018693) = **0.9981324/day**.
- **+1** = 71 (observed, 12-19) + 8 days 12-20…12-27 whose centre is 12-23.5, i.e. **7.5 d** after 12-16: 61.857 × e^(−0.0018693×7.5) = 61.857 × e^(−0.0140198) = 61.857 × 0.9860781 = 60.996/day → × 8 = 488.0 → **559.0**
- **+2**, centre 12-31 = **15 d**: 61.857 × e^(−0.0280395) = 61.857 × 0.9723500 = 60.147 → × 7 = **421.0**
- **+3**, centre 01-07 = **22 d**: 61.857 × e^(−0.0411246) = 61.857 × 0.9597094 = 59.365 → × 7 = **415.6**
- **+4**, centre 01-14 = **29 d**: 61.857 × e^(−0.0542097) = 61.857 × 0.9472335 = 58.593 → × 7 = **410.2**

**Provincial build (bottom-up)**, as 7-day rates for the four successive weeks after 12-19:
- **Ituri** base **135** at **r = 0.93/week** → 125.6, 116.8, 108.6, 101.0. Derivation of the base and rate: a log-linear fit to the six Ituri weeks (227, 199, 185, 171, 170, 133) gives, with Sxx = 17.5 and Sxy = −1.6121449, slope = **−0.0921226** → r = e^−0.0921226 = **0.912/week**, fitted endpoint e^(5.1844062 − 0.0921226×2.5) = e^4.9540997 = **141.8**. The last observation (133) is below that fit; I set the base at **135**, between the observation and the fit, and the rate at **0.93**, shallower than the fitted 0.912 because a single 0.782 step after four steps of 0.88–0.99 is partly noise and declines flatten near a floor. **This is still a far steeper call than last round's 170 at 0.96, which is the direct lesson of §8.**
- **North Kivu** base **287** at **r = 1.04, 1.025, 1.01, 0.995** → 298.5, 305.9, 309.0, 307.5, which I round to **298, 306, 309, 307**. The multi-week geometrics are (287/270)^½ = **1.0310**, (287/253)^⅓ = **1.0429**, (287/255)^¼ = **1.0300**; the last step is 1.063 and the six-week sequence 169, 227, 255, 253, 270, 287 is decelerating overall (1.343, 1.123, 0.992, 1.067, 1.063). I carry growth that decays to flat and then just turns. I deliberately start **above** the multi-week geometric (1.04 rather than 1.03) because I have now under-called this province twice running (§8), and because its contact follow-up is the worst in the country at 65.6–67.6% against a 95% threshold.
- **Haut-Uélé** 6 → **5, 5, 4, 4** (35 → 27 → 30 → ~15 → 11 → 6 over six weeks).
- **Tshopo + Sud-Kivu + Bas-Uélé + Sud-Ubangi + Nord-Ubangi together** → **1, 1, 1, 1** (zero confirmations in the whole anchor week; six of the eight affected provinces notified nothing on every one of the seven days).

Build weekly totals: 125.6+298+5+1 = **429.6**; 116.8+306+5+1 = **428.8**; 108.6+309+4+1 = **422.6**; 101.0+307+4+1 = **413.0**. Implied national weekly factors 429.6/427 = 1.0061, 0.9981, 0.9855, 0.9773 — geometric over four weeks (413.0/427)^¼ = e^(−0.0333360/4) = **0.99170/week**, i.e. the bottom-up route independently produces ≈**−0.8%/week**, flatter than the top-down −1.3% for exactly the compositional reason in §4.2. Mapped to the horizons (the +1 window is 9 days, of which 12-19 is observed): +1 = 71 + 429.6 × 8/7 = 71 + 491.0 = **562.0**; +2 = **428.8**; +3 = **422.6**; +4 = **413.0**.

**Blend** (simple average of the two routes): (559.0+562.0)/2 = 560.5 → **560**; (421.0+428.8)/2 = 424.9 → **425**; (415.6+422.6)/2 = 419.1 → **419**; (410.2+413.0)/2 = 411.6 → **412**.

**Median new cases: +1 = 560, +2 = 425, +3 = 419, +4 = 412.**
**Median cumulative cases: 13,566 → 14,126 → 14,551 → 14,970 → 15,382.**

Cross-checks:
- Per-day at +1: 560/9 = **62.22/day**. Stripping the observed day: (560 − 71)/8 = **61.13/day** for 12-20…12-27, against the anchor-week trailing-7 of 61.00/day (**100.2%**), the trailing-14 of 62.79/day (**97.3%**) and the last three days' 64.00/day (**95.5%**). The +1 median is persistence of the trailing-7 daily rate ✓.
- Implied weekly factors between consecutive 7-day windows: (425/7)/(489/8) = 60.71/61.13 = 0.99313; 419/425 = 0.98588; 412/419 = 0.98330. Geometric sustained factor ≈ **0.987/week** ✓ matching the construction.
- Total +4 increment 560+425+419+412 = **1,816** over 30 days = **60.53/day**.
- Observed 30-day increment ending 12-18 = 13,566 − 11,680 (11-18) = **1,886** = 62.87/day; my forward 30 days is **96.3%** of that, which is what −1.3%/week over a window whose centre moves ~4.3 weeks forward should produce ✓.
- Sanity bracket over the four horizons: flat at 427/week (with the 9-day +1) = 549+427+427+427 = 1,830; at the fit factor 0.9864 = ~1,820; at 0.96/week = ~1,696; at 1.02/week = ~1,952. My **1,816** sits essentially on the fit path — a mild downward tilt, not a collapse ✓.

## 6. Deaths (arithmetic)

### 6.1 The marginal CFR keeps reverting; the composition flipped

Saturday-aligned weekly confirmed deaths, cum(d) − cum(d−7):

| week ending | cum. deaths | weekly new | marginal CFR vs that week's cases |
|---|---|---|---|
| 10-31 | 5,103 | 262 | 262/503 = 52.1% |
| 11-07 | 5,323 | 220 | 220/453 = 48.6% |
| 11-14 | 5,568 | 245 | 245/456 = 53.7% |
| 11-21 | 5,810 | 242 | 242/445 = 54.4% |
| 11-28 | 6,056 | 246 | 246/497 = 49.5% |
| 12-05 | 6,332 | 276 | 276/440 = 62.7% |
| 12-12 | 6,598 | 266 | 266/452 = 58.9% |
| 12-19 | **6,843** | **245** | **245/427 = 57.38%** |

Eight-week pooled: deaths 262+220+245+242+246+276+266+245 = **2,002** on cases **3,673** = **54.51%**. Block rates at the 12-19 frontier: trailing-7 = **245**; trailing-14 = 511/2 = **255.5**; trailing-21 = 787/3 = **262.3**; trailing-28 = 1,033/4 = **258.3**; trailing-35 = 1,275/5 = **255.0**; trailing-42 = 1,520/6 = **253.3**.

Pooled marginal CFRs: trailing-7 **57.38%**; trailing-14 511/879 = **58.13%**; trailing-21 787/1,319 = **59.67%**; trailing-28 1,033/1,816 = **56.88%**; cumulative **50.18%**; resolved-outcome 6,843/(6,843+3,849) = 6,843/10,692 = **64.00%**.

**Composition.** Week to 12-19: community post-mortem **158** (29+26+19+20+14+22+28), treatment-centre **86** (7+17+13+11+12+11+15), total 244 against the series' 245 (§3). Week to 12-12: 157 and 109. So post-mortem confirmations are **flat in absolute terms for two weeks** while treatment-centre deaths fell **21%**. Post-mortem share of confirmations rose 34.7% → **37.0%** because the denominator fell. The living-confirmation pool (cases minus post-mortem confirmations) went 268 → 295 → **269**.

**Direction-of-bias note.** The post-mortem component is contemporaneous by construction and scales with the case forecast. The treatment-centre component lags the living-confirmation pool by roughly one to two weeks; that pool fell 9% in the anchor week, which supports a treatment-centre contribution that is **flat to slightly down** — but not down 21% in one step. Last round I assumed a flat-to-rising treatment-centre component and it fell; this round I assume a mild decline from a level above the latest print.

**Population-level care context**, used only as high-level context for a reported-count forecast. The newest *national* bed figures in the repository remain **918 of 1,828 beds occupied (50.2%) at 1 November** and **890 of 1,792 (49.7%) at 7 November** — now six weeks stale. For North Kivu, where the deaths now are, the repository carries current head-counts: **684 patients in beds on 16 December (435 of 562 beds, 77%), 703 on 17 December (459 of 562, 81.7%), 623 on 18 December, 578 on 19 December (187 confirmed and 391 suspected, 39 critical)**, with 191 then 181 discharges on the last two days. For Ituri, **317 patients on 17 December (occupancy 30%)**, **335 on 18 December**, and an overall occupancy of **26%** on 19 December. Pressure is easing from the November near-saturation, which is consistent with a marginal CFR that is elevated but falling. No clinical, treatment, dosing or protocol detail is used or reconstructed.

### 6.2 Chosen death path

Two routes, reconciled rather than one trusted:

- **Level route.** Base **D = 248/week (35.4286/day) centred on 2026-12-16** — 1.2% above the trailing-7 (245), 2.9% below the trailing-14 (255.5), 4.0% below the trailing-28 (258.3). Decaying at **0.985/week**, slightly faster than cases (0.987) because the marginal ratio is still reverting. Daily factor e^(ln 0.985 / 7) = e^(−0.0151136/7) = e^(−0.0021591) = 0.9978432.
  +1: 43 observed + 35.4286 × e^(−0.0021591×7.5) × 8 = 43 + 35.4286 × e^(−0.0161932) × 8 = 43 + 35.4286 × 0.9839372 × 8 = 43 + 278.9 = **321.9**
  +2: 35.4286 × e^(−0.0323864) × 7 = 35.4286 × 0.9681324 × 7 = **240.1**
  +3: 35.4286 × e^(−0.0475000) × 7 = 35.4286 × 0.9536106 × 7 = **236.5**
  +4: 35.4286 × e^(−0.0626136) × 7 = 35.4286 × 0.9393069 × 7 = **232.9**
- **Structural route (post-mortem + treatment-centre decomposition).** At the anchor week, community post-mortem confirmations ran **158/week** (37.0% of the 427 confirmations) and treatment-centre deaths **86/week**; 158+86 = 244 ≈ the series' 245 ✓. Post-mortem deaths are simultaneously new cases and scale contemporaneously with the case forecast; treatment-centre deaths scale with the living-confirmation pool one window earlier.
  Post-mortem share carried at **36.0%, 35.5%, 35.0%, 34.5%** — a gentle reversion from 37.0% toward the 32–35% of October–November, two-week mean 35.8%. pm at +1 = 28 (observed, 12-19) + 0.36 × 489 = 28 + 176.0 = **204.0**; +2 = 0.355 × 425 = **150.9**; +3 = 0.35 × 419 = **146.7**; +4 = 0.345 × 412 = **142.1**.
  Treatment-centre deaths carried at **95/week-equivalent** then −2%/week — above the latest print of 86 and below the 109 of the week before, i.e. roughly the mean of the last two weeks discounted for the 9% fall in the living pool. cte at +1 = 15 (observed) + 95 × 8/7 = 15 + 108.6 = **123.6**; +2 = 93.1; +3 = 91.2; +4 = 89.4.
  Structural totals: **327.6**, **244.0**, **237.9**, **231.5**.

Blending the two routes 0.5/0.5: (321.9+327.6)/2 = 324.75; (240.1+244.0)/2 = 242.05; (236.5+237.9)/2 = 237.2; (232.9+231.5)/2 = 232.2.

**Median new deaths: 325, 242, 237, 232.**
**Median cumulative deaths: 6,800 → 7,125 → 7,367 → 7,604 → 7,836.**

Cross-checks:
- Implied marginal CFRs: 325/560 = **58.04%**; 242/425 = **56.94%**; 237/419 = **56.56%**; 232/412 = **56.31%**. Stripping the observed day, the **+1 forward-looking marginal is (325−43)/(560−71) = 282/489 = 57.67%** — just above the realised trailing-7 (57.38%), below the trailing-14 (58.13%) and trailing-21 (59.67%), above the trailing-28 (56.88%) and well above the eight-week pooled 54.51% ✓. The path says *the step up is real but still unwinding, slowly*.
- Per-day at +1 (unknown part): 282/8 = **35.25/day**, against the anchor trailing-7 of 35.00/day (**100.7%**) and the trailing-14 of 36.50/day (**96.6%**) ✓.
- Implied sustained weekly death factor between +2 and +4: (232/242)^½ = e^(ln 0.958678 / 2) = e^(−0.0422063/2) = **0.97912**; cases over the same span (412/425)^½ = e^(−0.0310638/2) = **0.98458**. Deaths decline ~0.5 points/week faster than cases — the ratio drifts down, which is what partial reversion means ✓.
- Total +4 death increment 325+242+237+232 = **1,036** on 1,816 cases = **57.05%**, consistent with the chosen marginals ✓.
- Observed 30-day death increment ending 12-18 = 6,800 − 5,715 (11-18) = **1,085**; my forward 30 days is 1,036, i.e. **95.5%** of it ✓.
- Implied cumulative reported CFR: 7,125/14,126 = **50.44%**; 7,367/14,551 = **50.63%**; 7,604/14,970 = **50.79%**; 7,836/15,382 = **50.94%** — drifting up from the anchor's 50.13% by 0.31, 0.19, 0.16, 0.15 points per window. Mechanical check at +1: (58.04 − 50.125) × (560/14,126) = 7.915 × 0.039643 = **0.314 points** ✓; scaled to seven days that is 0.314 × 7/9 = 0.24, against the realised +0.23 points over the week to 12-19 ✓. Every value stays far below the resolved-outcome ratio of 64.0%.

### 6.3 Which intervention effects the evidence supports inside the window

I assess this rather than assuming it either way, and I use only population-level coverage and capacity aggregates.

- **Vaccination — real, reaching high coverage in its target group, and still too small to separate inside four weeks.** The repository's vaccination-pillar records give daily and cumulative numbers of persons vaccinated: in **North Kivu**, 34 on 16 December, 85 on 17 December, 113 on 18 December, 188 on 19 December, cumulative **10,643** persons, against 10,500 doses received in the province of which 10,257 had been used by 15 December — i.e. the provincial supply is effectively **exhausted**; in **Haut-Uélé**, **10,077 of 10,602** pre-registered persons vaccinated (**95% coverage**, 12 of 13 health zones, no dose remaining); in **Ituri**, cumulative **6,235** persons (≈77% of its pre-registered group). The programme is directed at front-line providers and high-risk contacts. Against a national base of ≈430 confirmations per week and millions of people in the affected zones, a few tens-to-hundreds of doses a day — now supply-constrained in the two provinces that carry 98% of cases — cannot produce a *measurable, separable* bend in the national reported-case curve within four weeks, and whatever effect the programme has had to date is already embedded in the series I am extrapolating. **Recorded as a null measurable effect on reported counts within the window** — not an assumption that the intervention is absent or ineffective. I took only the head-counts and coverage percentages from these records and used no clinical, product, dosing, prophylaxis or study-design material from them.
- **Case management / capacity — affects classification of deaths, not the number of confirmations.** North Kivu bed occupancy 77–82% and the patient head-count falling 703 → 578 across 17–19 December; Ituri at 26–30% occupancy (§6.1). This supports the marginal CFR continuing to ease rather than re-spiking; it is already in the ratio path. No effect on the case median.
- **Non-pharmaceutical measures — supported, mixed in sign, already embedded in the observed data.** Working downward: the national footprint static at **69 of 178 zones (38.8%)** and 249 of 3,104 health areas for fourteen consecutive reports; Haut-Uélé down to 6/week and six of eight provinces at zero for a full week; points-of-entry screening at ≈96% of 155,000–178,000 daily travellers in Ituri with 76–98% point completeness; safe-burial swabbing at 78–80% of alerts in Ituri with no body left unswabbed in North Kivu on 18 December. Working upward: contact follow-up stuck at **73.5–78.9%** nationally against a 95% threshold, with **North Kivu at 65.6–67.6%** (the worst in the country, and the province is 67% of cases); alert volumes high and flat (4,531 / 5,533 / 5,361 / 5,172 on 16–19 December) with only 8–11% validated; a two-day strike paralysing decontamination and burial work in Beni on 16–17 December (§4.7); ring-opening and household decontamination completion rates of 33–82% in North Kivu; IPC scorecard means of 46.9–49% across assessed North Kivu facilities. **I do not credit or debit any of these a second time on top of the observed data**; together they are why the median is a gently declining path rather than either a turn or a rise.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**. Write N₁ = 71 + U₁ (71 observed on 12-19, §2) and N_k = exposed_k for k ≥ 2, with

&nbsp;&nbsp;&nbsp;&nbsp;ln(exposed_k) = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k (+ σ_bridge·β at k = 1) (+ σ_hol·θ_k at k = 1, 2)

and standard-normal shocks. Exposed medians: **489, 425, 419, 412** for cases; **282, 242, 237, 232** for deaths.

- **ξ, σ_L = 0.050** — uncertainty in the *current level* (433/week), shared identically by all four horizons. **Raised from 0.048** because the block estimators have spread from ±2% to ±3.1% (427–454) as the trailing-7 detached downward. A 90% interval of 433 × exp(±1.645 × 0.050 × 1.10) = 433 × exp(±0.0904750) = 433 × [0.913498, 1.094695] = **[396, 474]**, covering every block estimator with room on both sides.
- **ε, σ_r = 0.090** — uncertainty in the *sustained weekly growth factor*, compounding with k. **Raised from 0.088.** The national rate is now a difference of two large, fast-moving, opposite provincial trends (Ituri ≈0.91/week at 31% weight, North Kivu ≈1.03–1.06/week at 67% weight) whose weights are themselves shifting, so a small error in either provincial rate compounds into the national one. A 90% interval on r of 0.987 × exp(±1.645 × 0.090 × 1.10) = 0.987 × exp(±0.1628550) = 0.987 × [0.849712, 1.176870] = **[0.839, 1.162]**, which brackets every estimator in §5.2 and both provincial rates with room.
- **η_k, σ_obs = 0.075** — independent week-to-week observation noise, sitting just above the measured eight-week residual sd of **5.0%**, leaving a 1.49× margin for model error the fit cannot see.
- **β, σ_bridge = 0.025 at +1 only** — **cut from 0.030**: the +1 window is 9 days but only 8 are at risk, so a displaced report day moves a smaller share of the unknown part than it would have.
- **θ_k, σ_hol = 0.040 at +1 and +2 only** — **moved from +2/+3 and raised from 0.035** (§4.8): the Christmas window is now +1 and the New Year window +2. Treated as **negatively correlated between +1 and +2 (ρ = −0.5)** inside the cumulative rows, because a deferral out of one window mostly lands in the next and cancels in a running total; carried in full in the `new` rows, where it does not cancel.

Per-horizon log-sd for the **exposed** part, σ_k = √(σ_L² + (k σ_r)² + σ_obs² + σ_bridge²·1{k=1} + σ_hol²·1{k∈{1,2}}):
- k=1: √(0.002500 + 0.008100 + 0.005625 + 0.000625 + 0.001600) = √0.018450 = **0.1358308**
- k=2: √(0.002500 + 0.032400 + 0.005625 + 0.001600) = √0.042125 = **0.2052437**
- k=3: √(0.002500 + 0.072900 + 0.005625) = √0.081025 = **0.2846489**
- k=4: √(0.002500 + 0.129600 + 0.005625) = √0.137725 = **0.3711132**

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error growing with horizon. With σ_L² = 0.002500, σ_r² = 0.008100, σ_obs² = 0.005625, the correlation between the **exposed** +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.002500 + 0.032400)/(0.1358308 × 0.3711132) = 0.034900/0.050409 ≈ **0.69**, rising to (0.002500 + 12×0.008100)/(0.2846489 × 0.3711132) = 0.099700/0.105641 ≈ **0.94** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs and σ_hol diversify. I assume **no mean reversion inside the forecast window.** That is deliberately band-widening and it is the right choice: the open question is whether North Kivu's growth outruns Ituri's collapse, and if I have it wrong the error persists across all four horizons. Note that because 71 of the +1 cases are banked, the *total* +1 row is less correlated with the others than the exposed part is — the shared shocks are attenuated at +1 by the factor 489/560 = 0.873.

**For the `cumulative` increment** the exposed weights are v_j = exposed_j / Σexposed, and
σ_exposed = √(σ_L² + (Σ v_j j)² σ_r² + (Σ v_j²) σ_obs² + v₁² σ_bridge² + H σ_hol²), with H = v₁² + v₂² − v₁v₂ at +2…+4 (the ρ = −0.5 cancellation) and H = v₁² at +1; the result is then scaled by (Σexposed / total increment) to convert it into a log-sd on the total (which includes the fixed 71 or 43).

**Cases.** Exposed sums 489 / 914 / 1,333 / 1,745; total increments 560 / 985 / 1,404 / 1,816.
- **+2** (v = 0.5350109, 0.4649891): Σv_j j = 1.4649891, squared 2.1461935; Σv² = 0.5024514; v₁v₂ = 0.2487690; H = 0.2536827 → σ² = 0.002500 + 2.1461935(0.008100) + 0.5024514(0.005625) + 0.2862367(0.000625) + 0.2536827(0.001600) = 0.002500+0.0173842+0.0028263+0.0001789+0.0004059 = 0.0232953 → σ_exposed = 0.1526280; × (914/985) = **0.1416270**
- **+3** (v = 0.3668417, 0.3188297, 0.3143286): Σv_j j = 1.9474869, squared 3.7927052; Σv² = 0.3350277; H = 0.1192657 → σ² = 0.002500+0.0307209+0.0018846+0.0000841+0.0001908 = 0.0353804 → σ_exposed = 0.1880968; × (1,333/1,404) = **0.1785861**
- **+4** (v = 0.2802292, 0.2435530, 0.2401146, 0.2361032): Σv_j j = 2.4320918, squared 5.9150705; Σv² = 0.2512461; H = 0.0695958 → σ² = 0.002500+0.0479121+0.0014133+0.0000491+0.0001114 = 0.0519859 → σ_exposed = 0.2280042; × (1,745/1,816) = **0.2190919**
- **+1** is identical to `new`.

Every σ is inflated by **1.10** for model misspecification (σ_lo), and σ_hi = **1.21** × base gives a **right-skewed** distribution (upside risks — a laboratory catch-up, a batch release, a consolidation step, a renewed North Kivu expansion — are fatter than downside ones). Final σ for cases:

| | +1 (on the exposed 489) | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.149414 / 0.164355 | 0.225768 / 0.248345 | 0.313114 / 0.344425 | 0.408224 / 0.449047 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.149414 / 0.164355 | 0.155790 / 0.171369 | 0.196445 / 0.216089 | 0.241001 / 0.265101 |

Quantiles are **71 + 489·exp(∓z_p σ)** at +1 and m·exp(∓z_p σ) at +2…+4, with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1**: lo90 = 71 + 489 × exp(−1.6449 × 0.149414) = 71 + 489 × exp(−0.2457466) = 71 + 489 × 0.7821054 = 71 + 382.5 = 453.5 → **453**; lo50 = 71 + 489 × exp(−0.1007797) = 71 + 442.1 = **513**; hi50 = 71 + 489 × exp(0.1108577) = 71 + 546.3 = **617**; hi90 strict = 71 + 489 × exp(0.2703480) = 71 + 640.8 = 711.8 → 712, then bumped to **744**.
- **cases `new` +4, m = 412**: lo90 = 412 × exp(−1.6449 × 0.408224) = 412 × exp(−0.6714876) = 412 × 0.5109496 = 210.5 → **211**; median **412**; hi90 strict = 412 × exp(0.7386374) = 412 × 2.0931395 = 862.4 → 862, bumped to **914**.
- **cases `cumulative` +3 increment, m = 1,404**: lo90 = 1,404 × exp(−1.6449 × 0.196445) = 1,404 × exp(−0.3231645) = 1,404 × 0.7238508 = 1,016.3 → 1,016, so cumulative = 13,566 + 1,016 = **14,582**; median 13,566 + 1,404 = **14,970**.

**The hi90 bump (cases).** At every horizon the strict lognormal 95th percentile is raised by **4.5% (+1), 5.0% (+2), 5.5% (+3), 6.0% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up after the holidays; a batch release of the 11-17 kind (109 cases in a day); a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); a renewed North Kivu expansion. Cases `new`: 712→**744**, 639→**671**, 738→**779**, 862→**914**. Cases `cumulative` increment: 1,306→**1,371**, 2,003→**2,113**, 2,809→**2,978** (the +1 cumulative uses the same 744). The bump sizes are unchanged from last round because the absolute batch risk is unchanged.

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and all nineteen quantiles; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 453+293 = 746 | **762** | ✓ ≥ |
| cases lo10 at +2 | 551+413 = 964 | **966** | ✓ ≥ |
| cases median at +2 | 560+425 = 985 | **985** | ✓ = |
| cases hi10 at +2 | 570+438 = 1,008 | **1,006** | ✓ ≤ |
| cases hi50 at +2 | 617+502 = 1,119 | **1,106** | ✓ ≤ |
| cases lo90 at +3 | 746+250 = 996 | **1,016** | ✓ ≥ |
| cases lo10 at +3 | 964+403 = 1,367 | **1,370** | ✓ ≥ |
| cases hi10 at +3 | 1,008+438 = 1,446 | **1,443** | ✓ ≤ |
| cases lo90 at +4 | 996+211 = 1,207 | **1,222** | ✓ ≥ |
| cases lo10 at +4 | 1,367+391 = 1,758 | **1,762** | ✓ ≥ |
| cases median at +4 | 560+425+419+412 = 1,816 | **1,816** | ✓ = |
| cases hi10 at +4 | 1,446+436 = 1,882 | **1,878** | ✓ ≤ |
| cases hi90 at +4 | 744+671+779+914 = 3,108 | **2,978** | ✓ ≤ |
| deaths lo90 at +2 | 255+162 = 417 | **424** | ✓ ≥ |
| deaths lo10 at +2 | 319+235 = 554 | **555** | ✓ ≥ |
| deaths hi10 at +2 | 332+250 = 582 | **581** | ✓ ≤ |
| deaths hi90 at +2 | 448+396 = 844 | **820** | ✓ ≤ |
| deaths lo10 at +3 | 554+227 = 781 | **783** | ✓ ≥ |
| deaths hi10 at +3 | 582+248 = 830 | **828** | ✓ ≤ |
| deaths lo10 at +4 | 781+220 = 1,001 | **1,003** | ✓ ≥ |
| deaths hi10 at +4 | 830+246 = 1,076 | **1,074** | ✓ ≤ |
| deaths hi90 at +4 | 448+396+455+529 = 1,828 | **1,752** | ✓ ≤ |

The margin is 1–4 units at the inner quantiles and 7–130 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (13,566 + 453 = 14,019 … 13,566 + 744 = 14,310; 6,800 + 255 = 7,055 … 6,800 + 448 = 7,248).

### 7.3 Deaths — CFR uncertainty, narrowed again, plus a smaller harmonisation point mass

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = **0.080 (+1), 0.088 (+2), 0.095 (+3), 0.102 (+4)**, **down from 0.085/0.092/0.098/0.104**. The cut is justified because the ratio has now reverted in three orderly steps (62.7 → 58.9 → 57.4) rather than jumping; the regime is identified even if its floor is not. The resulting 90% range on the **+1 forward-looking marginal** is 0.5767 × exp(±1.645 × 0.080 × 1.10) = 0.5767 × exp(±0.1447600) = 0.5767 × [0.865229, 1.155765] = roughly **0.499–0.667** — still covering full reversion to the eight-week pooled 54.5% *and* a return to the 12-05 spike of 62.7%. At +4 the range on the four-week-ahead marginal is about **0.35–0.86**.

Combined base σ for deaths `new` = √(σ_case,k² + σ_CFR,k²): √(0.018450+0.006400) = √0.024850 = **0.1576388** (+1, on the exposed 282); √(0.042125+0.007744) = √0.049869 = **0.2233138** (+2); √(0.081025+0.009025) = √0.090050 = **0.3000833** (+3); √(0.137725+0.010404) = √0.148129 = **0.3848752** (+4).

For the `cumulative` increment the CFR error is treated as almost fully shared across horizons (a level shift, not weekly noise), so the effective σ_CFR is the exposure-weighted mean, and the exposed death weights (282, 242, 237, 232) are used throughout:
- **+2** (v = 0.5381679, 0.4618321): Σv_j j = 1.4618321, squared 2.1369529; Σv² = 0.5029134; H = 0.2543665 → case part = 0.002500+0.0173093+0.0028289+0.0001810+0.0004070 = 0.0232262; σ_CFR,eff = 0.5381679(0.080)+0.4618321(0.088) = 0.0836946 → total 0.0302310 → σ_exposed = 0.1738706; × (524/567) = **0.1606883**
- **+3** (v = 0.3705651, 0.3180026, 0.3114323): Σv_j j = 1.9408672, squared 3.7669655; Σv² = 0.3354341; H = 0.1206036 → case part = 0.0351781; σ_CFR,eff = 0.0872155 → total 0.0427846 → σ_exposed = 0.2068444; × (761/804) = **0.1957827**
- **+4** (v = 0.2839879, 0.2437059, 0.2386707, 0.2336355): Σv_j j = 2.4219538, squared 5.8658614; Σv² = 0.2515910; H = 0.0708321 → case part = 0.0516924; σ_CFR,eff = 0.0906696 → total 0.0599134 → σ_exposed = 0.2447721; × (993/1,036) = **0.2346119**

Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.173403 / 0.190743 | 0.245645 / 0.270210 | 0.330092 / 0.363101 | 0.423363 / 0.465699 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.173403 / 0.190743 | 0.176757 / 0.194433 | 0.215361 / 0.236897 | 0.258073 / 0.283880 |

Worked example (deaths `new` +1, m = 325 = 43 + 282): lo90 = 43 + 282 × exp(−1.6449 × 0.173403) = 43 + 282 × exp(−0.2852310) = 43 + 282 × 0.7518435 = 43 + 212.0 = 255.0 → **255**; lo50 = 43 + 282 × exp(−0.1169611) = 43 + 250.9 = **294**; hi50 = 43 + 282 × exp(0.1286562) = 43 + 320.7 = **364**; hi80 = 43 + 282 × exp(0.2444362) = 43 + 360.1 = **403**; strict lognormal hi90 = 43 + 282 × exp(0.3137430) = 43 + 385.9 = 428.9 → 429, bumped (+4.5%) to **448**.

**The harmonisation point mass, reduced again.** On top of the lognormal I mix in a discrete jump of **+280 confirmed deaths**, representing re-application of the Ituri data-harmonisation of 29 October. **I cut the total probability from 0.02 to 0.015 across the window** (p = 0.00375 per horizon; the cumulative-increment rows use the running sums 0.00375, 0.0075, 0.01125, 0.015), because the step has now stayed withdrawn for fifty reporting days and the consolidated feed shows no harmonisation-type conflict after 2026-11-06. Absorption check — for the `new` rows at p = 0.00375 the mixture's 95th percentile solves P(L > x) = (0.05 − 0.00375)/0.99625 = 0.046425 → z = 1.6810, giving 43 + 282×exp(1.6810×0.190743) = **432** (< 448), 242×exp(1.6810×0.270210) = **381** (< 396), 237×exp(1.6810×0.363101) = **436** (< 455), 232×exp(1.6810×0.465699) = **508** (< 529). For the cumulative rows: +1 **432** < 448 ✓; +2 at p = 0.0075 → z = 1.7185 → 567×exp(0.3341328) = **792** < 820 ✓; +3 at p = 0.01125 → z = 1.7600 → 804×exp(0.4169389) = **1,220** < 1,252 ✓; +4 at p = 0.015 → z = 1.8051 → 1,036×exp(0.5124525) = **1,729** < 1,752 ✓. **This round the point mass is absorbed by the generic bump in every single cell** — last round it governed deaths cumulative +4 hi90. No published number rests on it.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **50.32%–50.65%**; +2 **50.42%–51.01%**; +3 **50.50%–51.35%**; +4 **50.57%–51.69%**. The whole grid sits within about 1.6 points of the anchor's 50.13% and far below the 64.0% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ~45%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **291 → 378 → 529 → 703**; `cumulative` increment **291 → 609 → 1,097 → 1,756**. As fractions of the median: `new` 0.52 → 0.89 → 1.26 → 1.71; `cumulative` increment 0.52 → 0.62 → 0.78 → 0.97. Deaths, 90% `new` widths: **193 → 234 → 317 → 413**; as fractions of the median 0.59 → 0.97 → 1.34 → 1.78.

- **+1 is the tightest band I have published** (0.52× the median, against 0.56× last round and 0.55× the round before), for one reason only: **one of the nine days is already observed** (§4.1), so 12.7% of the +1 case median carries zero variance. It is not tighter still because the remaining eight days span Christmas (σ_hol), because a single batch day can move 40 cases, and because the realised weekly scatter of this series is 5.0%.
- **Cases are slightly wider at +3/+4** than last round (1.26/1.71 against 1.24/1.67). That is σ_r 0.088 → 0.090 and σ_L 0.048 → 0.050: the national rate is now a difference of two fast-moving provincial trends whose weights are shifting, which compounds.
- **Deaths are wider than cases at +1 relative to the median** (0.59 vs 0.52), and the gap has narrowed again (0.66 vs 0.56 last round). That is σ_CFR falling 0.085 → 0.080 plus the partial observation of 12-19's 43 deaths: a third orderly reverting week has reduced, not eliminated, the ratio uncertainty.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.945 (single step) against 0.998 (21-day block) and 0.992 (bottom-up build), with Ituri at ≈0.91/week against North Kivu at ≈1.03–1.06/week. My +4 `new` 90% band spans a factor of 914/211 = **4.33** once observation noise and the discrete-event bump are added.
- **The holiday term adds little to the cumulative rows by design** (§4.8): it raises the +1 and +2 `new` widths by about 1.5–3% but the +3 and +4 cumulative widths by under 0.3%, because a deferral between adjacent windows cancels in a running total.

## 8. Scoring the previous round

`forecasts/numbers/2026-12-15.csv` was issued from anchor **2026-12-12 (13,210 / 6,598)** with horizon +1 = **2026-12-20** over 8 days (12-13 … 12-20). **Seven of those eight days are now observable** (12-13 … 12-19); the eighth (12-20) is not yet in the repository, so the scoring below is partial and pro-rata.

| target | prior quantiles (+1, 8 d) | realised (7 of 8 days) | pro-rata verdict |
|---|---|---|---|
| DRC new cases, 12-13→12-20 | median **514**; 50% band 467–571; 90% band 407–694 | **427** in 7 days | pro-rata median 514×7/8 = 449.75 → **−5.1%**. Full-window projection ≈ 427 + ~61 = **~488**, essentially at lo30 (487) → about the **30th percentile** — inside the 40% band |
| DRC new deaths, 12-13→12-20 | median **301**; 50% band 268–341; 90% band 228–428 | **245** in 7 days | pro-rata median 301×7/8 = 263.4 → **−7.0%**. Full-window projection ≈ 245 + ~35 = **~280**, between lo40 (275) and lo30 (282) → about the **32nd percentile** — inside the 40% band |
| DRC cumulative cases at 12-19 | implied path 13,210 → 13,724 at 12-20 | **13,637** at 12-19 | running ≈6% below the median path |
| DRC cumulative deaths at 12-19 | implied path 6,598 → 6,899 at 12-20 | **6,843** at 12-19 | running ≈6% below the median path |
| Marginal CFR call (0.5856 at +1) | — | 245/427 = **57.38%** | **1.2 points high** — second consecutive near-hit; the ratio work is now the reliable part of the model |
| Base weekly level (453) | — | realised Saturday week **427** | **6.1% high** |
| Sustained weekly factor (0.985) | — | realised step **0.945**; eight-week fit **0.9864**; blocks 0.969 / 0.998 / 0.994 | **about right on the multi-week view**, too shallow against the realised step |
| **Ituri call (base 170, r = 0.96 → 163.2)** | — | realised **133** (step 0.782) | **18.5% high — the dominant error of the round** |
| **North Kivu call (base 270, r = 1.02 → 275.4)** | — | realised **287** (step 1.063) | **4.2% low — the second consecutive under-call of this province** |
| Haut-Uélé call (11/week) | — | realised **6** | 83% high, ~1% of the national total |
| Post-mortem share call (34.5%) | — | realised **158/427 = 37.0%** | 2.5 points low |
| Treatment-centre death call (110/week) | — | realised **86** | **28% high** — I assumed a flat-to-rising component and it fell |
| Harmonisation point mass (+280 at p = 0.02) | — | step **did not recur** | correctly kept out of the median; probability cut again |
| Holiday term placed at +2/+3 | — | window has since moved | now correctly at +1/+2 |

**Verdict: inside the 40% band on both metrics, but low-biased for the first time in three rounds, and the two provincial calls erred in opposite directions for the second round running.** The national miss (−5%) is much smaller than either provincial miss (−18.5% and +4.2%) because they partly cancel — which is exactly the kind of luck that will stop working when one province dominates. North Kivu is now 67% of the national total, so from here my national error will be close to my North Kivu error.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 central; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 central; 10-13 low ~17%; 10-20 cases near-exact, deaths low ~15–20%; 10-27 central; 11-03 high ~10% cases / ~17% deaths; 11-10 low ~4% cases / ~13% deaths; 11-17 near-exact; 11-24 low ~18% cases, high ~7% deaths; 12-01 cases near-exact (−1.4%), deaths low ~19%; 12-08 central (cases −3%, deaths −1%); **12-15 high ~5% cases, ~7% deaths**. Of twenty scored rounds, nine low, six high, five central. The recurrent failure modes remain **lagging a genuine regime change by one round** and **over-reacting to a short window that looks like one**; this round's error is the first kind, applied again to the *provincial decomposition*.

**What I changed as a result.**
- **Conditioned on the observed 2026-12-19 day** (71 cases, 43 deaths) recovered from the N°219 narrative and the metadata `insp_fallback` block, while keeping the anchor at 12-18 per the spec. The +1 row is now a *shifted* lognormal (71 banked + 489 at risk), which is why its band is the tightest of the series. **New this round.**
- **Lowered the case base 453 → 433** (−4.4%), at the 12-19 frontier, 1.4% above the trailing-7 and 0.9% below the eight-week fitted endpoint.
- **Recalibrated Ituri hard: base 135 at 0.93/week** (was 170 at 0.96), from a six-week log-linear fit giving r = 0.912 and a fitted endpoint of 141.8. This is the direct lesson of the 18.5% miss.
- **Raised North Kivu again: base 287 at 1.04 / 1.025 / 1.01 / 0.995** (was 270 at 1.02 / 1.01 / 1.00 / 0.99), starting *above* the multi-week geometric (1.030–1.043) because I have under-called this province twice running.
- **Cut Haut-Uélé 11 → 5** and the periphery 2 → 1.
- **Softened the sustained national factor 0.985 → 0.987**, because the bottom-up route is now flatter than the top-down one (compositional shift toward the growing province) and because the positivity signal that argued for a steeper decline has flattened.
- **Lowered the marginal CFR 58.6% → 58.0%** (57.7% on the unknown part of +1), drifting to 56.3%, tracking the realised 57.38%.
- **Rebuilt the death composition**: post-mortem share raised 34.5% → 36.0%, treatment-centre component cut 110 → 95/week — above the latest print of 86 and below the prior 109, because the 21% one-week fall outruns the 9% fall in the living pool.
- **Cut σ_CFR 0.085 → 0.080** (and +2…+4 correspondingly): three consecutive orderly reverting weeks.
- **Raised σ_r 0.088 → 0.090** and **σ_L 0.048 → 0.050** (block spread widened from ±2% to ±3.1%).
- **Moved the holiday term from +2/+3 to +1/+2** and raised it 0.035 → 0.040; **cut σ_bridge 0.030 → 0.025** because only 8 of the 9 bridge days are at risk.
- **Cut the harmonisation point mass** from p = 0.02 to **p = 0.015**; it is now absorbed in every cell and governs no published number.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov; consolidated totals absorbed every gap, so gaps shift timing not level. **There has been no gap since 2 November**, and 12-13 … 12-19 is complete.
- **13,566 / 6,800 belongs to reporting day 2026-12-18**, verified three ways (CSV row; metadata `github` latest values; the N°218 narrative's 73 new cases and 33 new deaths against the 12-17 cumulative, with the printed national lethality of 50.1% matching 6,800/13,566 = 50.125%).
- **2026-12-19 is treated as observed but is not the anchor.** The CSV reports neither cumulative on that date, so the spec's anchor rule gives 12-18. The 71/43 increments are nonetheless used as information, from two in-repo channels (§2), on the basis that INSP cumulatives are running totals so those increments must be inside the 2026-12-27 cumulative. **If the 12-19 figures were later revised or withdrawn, my +1 row would be too high by roughly the size of the revision and too narrow by roughly 15%.** This is the single assumption on which the +1 row most depends.
- **The anchor week reconciles on four independent channels on all seven days** — national cumulatives, national narrative dailies, provincial splits, and the Ituri and North Kivu provincial cumulative records — with a **one-unit residual on 12-13** (narrative 67/36 against a series increment of 68/37). The series governs; the residual is 0.2% of the week.
- **The +1 window is a 9-day bridge** (12-19 … 12-27), of which 12-19 is observed. The case and death medians are built from daily rates and multiplied by 8 for the at-risk part; a reduced bridge-variance term is carried at +1 only.
- **The 29 October Ituri death harmonisation is treated as rejected.** The series governs; 2026-10-30 remains 5,058. The probability that the ≈+280 step returns is carried explicitly at 0.015 and governs no published cell.
- **Holiday reporting is assumed to shift counts between adjacent windows, not to change the level.** If instead INSP suspends reporting for several days around 25 December or 1 January and the backlog lands after 2027-01-17, my +1/+2 are high and my +4 low; if it lands inside the window the cumulative rows are unaffected. The σ_hol term is sized for the first case and the ρ = −0.5 treatment for the second. **No precedent exists in this outbreak's record and no announcement appears in the sitreps.**
- **The Beni strike of 16–17 December is treated as a within-week displacement** of field activity, not a level change (§4.7). It is one reason I use the weekly total rather than any three-day run, and one reason I do not sit the base exactly on the trailing-7.
- **Testing volume is treated as stable with yield flat.** North Kivu analysed 376/277/435/292 samples on 16–19 December with new-sample positivity 18% then 14%; Ituri tested 228/244/266/231 with new-sample positivity 16.8% on 19 December. Under my standing rule the signal is now **neutral**, which is why I softened the carried decline from −1.5% to −1.3%/week.
- **The marginal-CFR level is a reported-series phenomenon**, driven by the degree of post-mortem ascertainment, the lag between confirmation and death, the pace of outcome reporting and the provincial mix — not by an inference about true lethality. I forecast reported counts only.
- All provinces continue to be counted inside the national total as at the anchor; **six of the eight affected provinces notified zero confirmations on every day of the anchor week** and are carried at ~1/week in aggregate.
- Control and follow-up re-samplings continue to be excluded from "new confirmed cases".
- 2026-10-07, 2026-10-08 and 2026-12-19 are blank for the confirmed columns in the series; the first two lie outside every window used here, and the third is handled in §2.
- **Pharmaceutical interventions: a null *measurable* effect on reported counts within the window** (§6.3) — not an assumption that they are absent or ineffective, only that the population-level coverage evidence in the sources I read (tens-to-hundreds of persons vaccinated per day against ≈430 confirmations per week, targeted at front-line providers and high-risk contacts, with provincial dose supply reported exhausted in Haut-Uélé and effectively exhausted in North Kivu) does not support a measurable, separable effect at these horizons. I took only head-counts and coverage percentages from those records.
- **Non-pharmaceutical effects are supported, mixed in sign, and already embedded in the observed data** (§6.3). I do not credit or debit any of them a second time.
- The medevacked cases in Europe and the Kenyan and Nigerian importations stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **Whether North Kivu keeps growing.** The sequence 169, 227, 255, 253, 270, 287 is six weeks of growth decelerating but never turning. I carry 1.04 decaying to 0.995. With the province at 67% of the national total, **this is now the dominant uncertainty of the forecast**: if North Kivu runs at 1.06/week my +4 is about 12% low; if it turns down at 0.97 my +4 is about 9% high. σ_r = 0.090 is sized for this.
- **Whether Ituri's collapse continues at 0.78/week or reverts toward 0.95.** 227, 199, 185, 171, 170, 133 — four shallow steps, one flat week, then a very steep one. I carry base 135 at 0.93 and can defend neither 0.88 nor 0.97 against it. Last round I was 18.5% high here.
- **The 12-19 blank row.** I reconstruct it from two in-repo channels and use it. If the pipeline's blanking reflects a genuine data problem rather than a parser mis-map, my +1 row is both too high and too narrow (§9).
- **Holiday reporting.** No precedent in this outbreak's record and no announcement in the sitreps. σ_hol = 0.040 with ρ = −0.5, placed at +1 and +2, is a judgement, not a measurement.
- **The treatment-centre death component.** 104, 109, **86** over three weeks against a living pool of 268, 295, 269. The 21% fall outruns the 9% fall in the pool. I carry 95/week and cannot tell from the repository whether 86 is the new level or a reporting-timing dip. If 86 is the level, my +2…+4 deaths are ~4% high.
- **How much of the CFR step is permanent.** Three weeks at 62.7%, 58.9%, 57.4% against six weeks at 48.6–55.0%. I carry 57.7% drifting to 56.3%. If it reverts to ~54% my +4 deaths are ~4% high; if it stalls at 59% they are ~5% low.
- **Haut-Uélé.** 35, 27, 30, ~15, 11, 6 over six weeks. I carry 5 → 4; a guess within a factor of two, worth ~1% of the national total. Its front-line-worker count also jumped 32 → 57 with no corresponding case activity (§4.10), which I cannot explain from the repository.
- **The periphery.** Zero confirmations in the whole week across six provinces. I carry 1/week in aggregate; that is a guess, and a re-ignition anywhere would sit in the upper tail, not the median.
- **The isolation column** (§4.10). Unresolved since the 11-23 break, and it fell 1,143 → 909 across 17–19 December; I forecast nothing from it.
- **National care-capacity data are six weeks stale.** No *national* bed figure after 7 November exists in the repo; I have current North Kivu and Ituri occupancy only.
- **No independent cross-check exists after 17 November.** The newest WHO AFRO file is 2026-11-15 and the newest Africa CDC sitrep 2026-11-17. Everything in the last five weeks rests on INSP alone.
- **Whether the Ituri death harmonisation returns.** Still the largest single discrete risk, now much reduced. I chose p = 0.015 over four weeks and a size of 280. I can defend the order of magnitude and not the number.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With 37.0% of confirmations arriving post-mortem and contact follow-up at 73.5–78.9% nationally (65.6–67.6% in North Kivu) against a 95% threshold, reported counts remain a lower bound on infections, and the reported CFR (50.18% cumulative; 64.0% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 9 days** 2026-12-19 … 2026-12-27 (`days_from_anchor` = 9); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 16 / 23 / 30).
- Cumulative quantiles ≥ anchor (13,566 cases, 6,800 deaths) at every quantile and horizon — the minima are 14,019 and 7,055 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 14,019 ≤ 14,328 ≤ 14,582 ≤ 14,788; cases lo10 14,117 ≤ 14,532 ≤ 14,936 ≤ 15,328; cases median 14,126 ≤ 14,551 ≤ 14,970 ≤ 15,382; cases hi80 14,241 ≤ 14,793 ≤ 15,418 ≤ 16,117; cases hi90 14,310 ≤ 14,937 ≤ 15,679 ≤ 16,544; deaths lo90 7,055 ≤ 7,224 ≤ 7,364 ≤ 7,478; deaths median 7,125 ≤ 7,367 ≤ 7,604 ≤ 7,836; deaths hi90 7,248 ≤ 7,620 ≤ 8,052 ≤ 8,552).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 13,566+453 = 14,019 … 13,566+744 = 14,310; deaths 6,800+255 = 7,055 … 6,800+448 = 7,248.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly and the schema of `forecasts/numbers/2026-12-15.csv`; `country` = DRC on every row; `forecast_date` = 2026-12-22 and `anchor_date` = 2026-12-18 on every row.
- No file from a previous round was overwritten: `forecasts/numbers/2026-12-22.csv` and `reasoning/2026-12-22_numbers-forecast.md` are new paths. No other file in the repository was touched.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or one of the `data/*-summaries/` records listed in §1, each of which was read this run. All arithmetic in §3–§7 was done by hand and is shown; no script was written or run.
