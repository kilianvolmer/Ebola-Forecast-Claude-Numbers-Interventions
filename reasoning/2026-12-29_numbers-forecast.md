# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-12-29 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-12-29T06:16Z — only material already committed in this repository at that moment. No web access.
**Output CSV:** `forecasts/numbers/2026-12-29.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — the national curve did not continue down; it went back up, and the single most consequential feature of this round is a retrospective step booked into the cumulative on 26 December.** The Saturday-aligned week to 2026-12-26 printed **445 confirmed cases** (from 427) and **271 confirmed deaths** (from 245). But only **411 cases and 253 deaths of that were notified as "new in the past 24 hours"**: on 26 December the reported cumulative jumped **+81 cases and +48 deaths** against a notified 47 and 34, a **+34 / +14 retrospective booking** that sits almost entirely in North Kivu (+33 cases, +14 deaths) with +1 case in Ituri. So the reported series and the notification flow now tell different stories — reported +4.2% on the week, notified −3.7% — and the honest read is that the underlying notification level is drifting down slowly (≈−1 to −2%/week) while the reported cumulative is topped up intermittently. I set every base level **between the notified and the reported figure** and widened the level-uncertainty term to cover the gap.

Two further structural features. First, the **anchor is a Friday (2026-12-25)** because the final two CSV rows (12-26, 12-27) have *blank* confirmed-case and confirmed-death fields — the parser read those sitreps' daily cells. Second, **both of those days are nonetheless recoverable in-repo** (cumulative 14,082 / 7,114 on 12-26 and **14,141 / 7,139** on 12-27), so **two of the nine days of the +1 bridging window are already observed**. That method was validated this round: last round I reconstructed 2026-12-19 as 13,637 / 6,843 from exactly the same two channels, and the consolidated series now carries that row verbatim. Conditioning on 140 banked cases and 73 banked deaths is why the +1 band is the tightest I have published (90% width 0.46× the median, against 0.52× last round).

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-12-25** (`DRC,2026-12-25,14001,7066,3945,,,846,`), plus `DRC,2026-12-26,,,,,,229,` and `DRC,2026-12-27,,,3963,,,900,` whose confirmed-case and confirmed-death fields are **blank**. Every day from 2026-11-03 onward has a row; no gap |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds the live columns with `latest_date: 2026-12-25` (cases **14,001**, deaths **7,066**, recovered 3,945, isolation 846). `insp_fallback` / `insp_gap_fallbacks` for **2026-12-27** (SitRep N°227) carry `"national_cumulative_confirmed_cases": "59"`, `"...deaths": "26"` and for **2026-12-26** (N°226) `"47"` / `"34"` — i.e. the *daily* cells, which is why the combined file blanked both. `github_parser_conflicts` for 12-06 … 12-25 are all of the same parser-read-the-daily-not-the-cumulative kind and `github_retained`; the 12-19 entry now shows `github_value 13637 / 6843`, confirming last round's reconstruction exactly. **No harmonisation-type conflict since 2026-11-06** |
| `data/spread-summaries/spread_summary.json` | National INSP narrative for SitReps **N°220–N°227** (daily national new cases and deaths, the community/treatment-centre death split, the provincial split, the national cumulative, the affected-health-zone count); the Ituri and North Kivu provincial records (daily new cases and deaths, provincial cumulatives); Bunia, Rwampara, Butembo, Katwa, Mongbwalu health-zone records used only as consistency checks |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP reports for reporting days **2026-12-26 and 2026-12-27**, both screened 2026-12-29. The newest non-INSP item in the whole file remains **AfricaCDC 2026-11-17**; newest WHO AFRO **2026-11-15** — now six weeks older than the anchor |
| `data/npi-summaries/npi_summary.json` | Population-level surveillance **aggregates only**: daily national alert volumes and validation rates (24–27 Dec); national and provincial contact-follow-up rates and contact pools (24–27 Dec); aggregate provincial sample throughput for 24–27 Dec (counts received / analysed and the resulting positivity percentages); safe-burial alert and swab completion rates; points-of-entry traveller throughput and completeness |
| `data/pharma-summaries/pharma_summary.json` | Population-level care-capacity head-counts and **vaccination-coverage head-counts only**: North Kivu patients-in-beds 24–27 Dec (613, 604, data unavailable, 674; occupancy 454/562 on 27 Dec); Ituri 207–209 patients at ≈22% occupancy; Haut-Uélé 12 patients at 6% occupancy; numbers of persons vaccinated per day and cumulatively by province, and doses received/remaining |
| `data/context-summaries/context_summary.json` | Pillar-level challenges and partner-support context for 26–27 Dec; front-line-worker infection counts by province; contact-follow-up deterioration; burial-deferral counts; the national/provincial cumulative-lethality figures INSP prints |
| `forecasts/numbers/2026-12-22.csv`, `reasoning/2026-12-22_numbers-forecast.md` | My previous round, used as a prior and scored in §8. **No `prior_forecasts/` mount this session**; the prior is in-repo |

Latest authoritative report in repo: **INSP SitRep N°227, reporting day 2026-12-27** (published 28 December). No independent cross-check exists after 2026-11-17.

**Files and records I did not read this run, and the consequence.** The four `*-summaries` JSON files hold dozens of sub-national and thematic records. I read the national INSP record, the Ituri and North Kivu provincial records, five health-zone records as arithmetic checks, the laboratory-throughput record, the alert and contact-follow-up records, the burial record, the care-capacity head-count record, the vaccination-coverage record and the coordination/points-of-entry context records, and no others. Every provincial figure below is derived by hand from those records; no health-zone-level number is forecast.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples received/analysed and the resulting positivity percentages, alert volumes, contact-follow-up percentages, burial-alert completion rates, bed and patient head-counts and occupancy rates, numbers of persons vaccinated and doses received/remaining, traveller-screening completeness. Several records in `pharma_summary.json` mix those aggregates with clinical and protocol-like material (case-management programmes, named products, prophylaxis regimens, trial and survey designs); one record in `npi_summary.json` names a laboratory consumable. From those records I took **nothing but the head-counts, coverage percentages and aggregate throughput counts** and ignored the remainder. I did not retrieve, restate, transform, store or reconstruct any laboratory method, sampling or diagnostic procedure, pathogen-handling step, clinical-care instruction, dose or regimen, or study design, and I did not use memory, analogy or background knowledge to fill any such detail in. Where safe separation was not reliable, I left the passage unused. Nothing below names or describes a clinical product, regimen, platform or procedure.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-November = 31+28+31+30+31+30+31+31+30+31+30 = **334**.
- 2026-12-25 → day-of-year 334+25 = 359; (359−1) mod 7 = 358 mod 7; 7×51 = 357, so 358−357 = **1**; Thu+1 = **Friday**.
- 2026-12-27 → day 361; 360−357 = 3; Thu+3 = **Sunday** ✓.
- 2026-12-29 → day 363; 362−357 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).

2026-12-27 is a Sunday but is **not strictly after** 2026-12-29, so it is not a horizon. The first four Sundays strictly after 2026-12-29 are therefore **2027-01-03, 2027-01-10, 2027-01-17 and 2027-01-24** (12-27 + 7, +14, +21, +28), as the contract states.

**Anchor.** `anchor_date` = **2026-12-25** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases *or* deaths. The 2026-12-26 and 2026-12-27 rows exist but report **neither** (both fields blank on both days), so neither can be the anchor. Anchors: **14,001 confirmed cases** and **7,066 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-12-25,14001,7066,3945,,,846,`; the metadata `github` blocks (`latest_date 2026-12-25`, `latest_value` 14001 / 7066 / 3945 / 846); and the N°225 narrative in `spread_summary.json` — *"records 55 new confirmed cases nationally in the past 24 hours (down 22.5% from 71 the previous day), notified in only two provinces, Ituri (14) and North Kivu (41) … together with 45 confirmed deaths (25 community and 20 in treatment centres). Cumulatively the country has recorded 14,001 confirmed cases and 7,066 confirmed deaths (case fatality 50.5%)"*. Checks: provincial split 14+41 = **55** ✓ = 14,001 − 13,946; death split 25+20 = **45** ✓ = 7,066 − 7,021; 55/71 = 0.7746, i.e. −22.5% ✓ matching the printed figure; cumulative CFR 7,066/14,001 = **50.47%**, matching the 50.5% INSP prints ✓.

**The 12-26 and 12-27 days are observed even though the series rows are blank.** Two independent in-repo channels give each:
- (i) the metadata fallback blocks carry the sitreps' *daily* cells — 12-26: `47` cases / `34` deaths (N°226); 12-27: `59` cases / `26` deaths (N°227);
- (ii) the narratives give the **running cumulative**: N°226 *"reports 47 new confirmed cases … down 14.5% from 55 the day before, together with 34 confirmed deaths (14 community deaths confirmed by post-mortem swab and 20 deaths in treatment centres). Cumulatively the country has recorded **14,082 confirmed cases and 7,114 confirmed deaths** (case fatality 50.5%)"*; N°227 *"reports 59 new confirmed cases … up 25.5% from 47 the day before, together with 26 confirmed deaths (17 community and 9 in treatment centres). Cumulatively the country has recorded **14,141 confirmed cases and 7,139 confirmed deaths** (case fatality 50.5%)"*.

Arithmetic: 14,082 + 59 = **14,141** ✓; 7,139/14,141 = **50.48%**, matching the printed 50.5% ✓. 14,001 + 47 = 14,048 ≠ 14,082 — a **+34 discrepancy** at 12-26 (and 7,066 + 34 = 7,100 ≠ 7,114, **+14**). §3 and §4.2 resolve where that lands.

**Precedent, and why I condition on these days.** Last round the 2026-12-19 row was blank for exactly the same parser reason and I reconstructed it as 13,637 / 6,843 from the narrative plus the fallback block. The series now reads `DRC,2026-12-19,13637,6843,...` and the metadata `github_parser_conflicts` entry for 12-19 shows `github_value 13637 / 6843` against `parser_value 71 / 43`. **The reconstruction method was exactly right.** Because INSP cumulatives are running totals, the 140 cases and 73 deaths added across 12-26 and 12-27 **will be inside** whatever cumulative is published on 2027-01-03. I therefore condition on them (§7.1).

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2027-01-03 | **9** | the 9 days 12-26 … 2027-01-03 (of which 12-26 and 12-27 are observed) |
| +2 | 2027-01-10 | 16 | the 7 days 2027-01-04 … 2027-01-10 |
| +3 | 2027-01-17 | 23 | the 7 days 2027-01-11 … 2027-01-17 |
| +4 | 2027-01-24 | 30 | the 7 days 2027-01-18 … 2027-01-24 |

Count checks: 12-26, 27, 28, 29, 30, 31, 01-01, 02, 03 = **9 days** ✓. December has 31 days, so 12-25 → 2027-01-03 is (31−25)+3 = **9** ✓, → 01-10 is **16** ✓, → 01-17 is **23** ✓, → 01-24 is **30** ✓. `cumulative` = the reported cumulative count on `horizon_date`.

**No day-of-week adjustment**, as in every previous round. The last five Sundays printed 68 (12-13), 72 (12-20) and 59 (12-27) against trailing-week means of 64.6, 61.0 and 58.8 — ratios 1.05, 1.18, 1.00. There is no stable weekday pattern. Weekly totals are built as rolling seven-day sums; the +1 window is scaled by days, not weekday-weighted.

## 3. Pipeline closure — a complete week, with one unexplained step

The INSP narrative gives national new confirmed cases and deaths for **every** reporting day 12-20 → 12-27. Against the CSV cumulatives (and, for 12-26/12-27, the narrative cumulative):

| day | SitRep | new cases (provincial split) | cum. cases | series Δ | new deaths (community + CTE) | cum. deaths | series Δ |
|---|---|---|---|---|---|---|---|
| 12-19 (Sat) | N°219 | 71 (Ituri 25, NK 46) | 13,637 | — | 43 (28+15) | 6,843 | — |
| 12-20 (Sun) | N°220 | 72 (Ituri 23, NK 48, HU 1) | 13,709 | **72** ✓ | 36 (26+10) | 6,879 | **36** ✓ |
| 12-21 (Mon) | N°221 | 50 (Ituri 15, NK 35) | 13,759 | **50** ✓ | 38 (24+14) | 6,917 | **38** ✓ |
| 12-22 (Tue) | N°222 | 69 (NK 47, Ituri 19, Tshopo 3) | 13,828 | **69** ✓ | 38 (26+12) | 6,955 | **38** ✓ |
| 12-23 (Wed) | N°223 | 47 (NK 28, Ituri 16, HU 3) | 13,875 | **47** ✓ | 19 (12+7) | 6,974 | **19** ✓ |
| 12-24 (Thu) | N°224 | 71 (NK 50, Ituri 20, Tshopo 1) | 13,946 | **71** ✓ | 43 (28+15) | 7,021 | **47** ⚠ (+4) |
| 12-25 (Fri) | N°225 | 55 (Ituri 14, NK 41) | 14,001 | **55** ✓ | 45 (25+20) | 7,066 | **45** ✓ |
| 12-26 (Sat) | N°226 | 47 (Ituri 10, NK 37) | 14,082* | **81** ⚠ (+34) | 34 (14+20) | 7,114* | **48** ⚠ (+14) |
| 12-27 (Sun) | N°227 | 59 (NK 46, Ituri 12, HU 1) | 14,141* | **59** ✓ | 26 (17+9) | 7,139* | **25** ⚠ (−1) |

\* narrative cumulative; the CSV rows for 12-26 and 12-27 are blank (§2).

Checks, all by hand:
- **Provincial splits sum to the narrative national figure every day:** 23+48+1 = 72; 15+35 = 50; 47+19+3 = 69; 28+16+3 = 47; 50+20+1 = 71; 14+41 = 55; 10+37 = 47; 12+46+1 = 59 ✓.
- **Death-component splits sum every day:** 26+10 = 36; 24+14 = 38; 26+12 = 38; 12+7 = 19; 28+15 = 43; 25+20 = 45; 14+20 = 34; 17+9 = 26 ✓.
- **Seven-day case total to 12-26 (series/narrative cumulative):** 14,082 − 13,637 = **445**. Narrative daily sum 72+50 = 122; +69 = 191; +47 = 238; +71 = 309; +55 = 364; +47 = **411** — a **+34 residual booked on 12-26**.
- **Seven-day death total to 12-26:** 7,114 − 6,843 = **271**. Narrative daily sum 36+38 = 74; +38 = 112; +19 = 131; +43 = 174; +45 = 219; +34 = **253** — residuals **+4 (12-24)** and **+14 (12-26)**.
- **Where the step lands, by province.** Ituri cumulative 8,723 (12-19) → 8,746, 8,761, 8,780, 8,796, 8,816, 8,830, **8,841** (12-26) → 8,853 (12-27); daily sum 23+15+19+16+20+14+10 = **117** against a cumulative rise of 8,841 − 8,723 = **118** (+1). North Kivu 4,150 (12-19) → 4,198, 4,233, 4,280, 4,308, 4,358, 4,399, **4,469** (12-26) → 4,515 (12-27); daily sum 48+35+47+28+50+41+37 = **286** against a cumulative rise of 4,469 − 4,150 = **319** (**+33**). 33 + 1 = **34** ✓ — the national step is North Kivu's, plus one case in Ituri. On deaths, Ituri 4,170 → 4,240 = +70 against a daily sum of 12+11+10+3+14+11+5 = 66 (+4, the 12-24 residual sits here); North Kivu 2,373 → 2,569 = **+196** against a daily sum of 24+26+25+15+29+34+29 = 182 (**+14**).
- **Provincial weekly totals, week to 12-26:** Ituri **118**, North Kivu **319** (286 notified), Haut-Uélé 1+0+0+3+0+0+0 = **4**, Tshopo 0+0+3+0+1+0+0 = **4**, everything else **0**. Sum 118+319+4+4 = **445** ✓ against the series week.
- **Anchor-day provincial reconciliation.** At 12-27, Ituri 8,853 + North Kivu 4,515 = 13,368; national 14,141 − 13,368 = **773** for the six other provinces, against 764 at 12-18 — a rise of 9 over nine days, matching Haut-Uélé's 2 plus Tshopo's 4 plus the step residuals ✓.
- **Trailing-7 at 12-27:** cases 14,141 − 13,709 = **432**; deaths 7,139 − 6,879 = **260**. Marginal CFR **260/432 = 60.19%**.
- **Cumulative CFR** 7,139/14,141 = **50.48%**, against 50.18% at 12-19 — **+0.30 points/week**, faster than the +0.23 of the previous week. INSP's printed figure tracks it: 50.2 … 50.5.
- **Resolved outcomes.** Recovered 3,849 (12-19) → 3,963 (12-27) = **+114 in eight days (14.25/day)**, down from 18.3/day — a holiday discharge-reporting slowdown, not necessarily a clinical change. Active (cases − deaths − recoveries) = 14,141 − 7,139 − 3,963 = **3,039** against 2,945 at 12-19.
- **Footprint.** N°220–N°227 all state the national count remaining **69 of 178** affected health zones (38.8%) and **249 of 3,104** health areas (8.0%). The footprint has now been static for **twenty-two consecutive reports**. Sud-Ubangi is 95 days, Bas-Uélé 78 days and Nord-Ubangi 45 days since their last confirmed case (all past or near the 42-day threshold).

## 4. Reporting artefacts identified and how they were handled

**4.1 The blank 12-26/12-27 rows are a parser artefact, not a reporting gap — and both are recoverable.** §2 documents the two channels per day, and the 12-19 precedent proves the method. Consequence: the **anchor** is 12-25 (series rule), but the **information set** runs to 12-27. The +1 window therefore has **two of nine days observed**, so I model +1 as `140 + (7-day lognormal)` for cases and `73 + (7-day lognormal)` for deaths. Had I ignored 12-26/12-27 I would have had to widen +1 by roughly a quarter for no reason; had I moved the anchor to 12-27 I would have violated the spec. This is stated explicitly so a reader can undo it.

**4.2 The +34 / +14 step of 26 December is the central finding of the round.** It is not explained anywhere in the narratives I read: N°226 reports 47 new cases and 34 new deaths, names only Ituri (10) and North Kivu (37), says six of eight provinces notified none, and states that no new health zone was affected — yet its cumulative table advances 81 cases and 48 deaths. The step is almost entirely North Kivu's (+33 cases, +14 deaths). Three readings are available from the repository and I cannot separate them:
1. a **backlog/reconciliation booking** into the cumulative table (the outbreak record contains several precedents of this kind, including a 29 October Ituri exercise and smaller July/August harmonisations);
2. a **holiday-disrupted report** — 26 December is the one day in the window on which North Kivu's clinical data were not transmitted at all, only six provinces sent alert data, and Haut-Uélé sent no contact data, so the "new in 24 h" cell may simply have under-counted what the table already contained;
3. an accumulation of **one- and few-unit daily residuals** released at once (the +4 on 12-24 is the same phenomenon at small scale).

Whichever it is, the **reported cumulative at 12-27 is 14,141 / 7,139** and that is what I condition on. For projecting *forward* increments, however, I do **not** annualise the step: I set the base levels between the notified flow and the reported total (§5.3, §6.2) and widen σ_L to cover the gap (§7.1).

**4.3 Reported and notified now disagree in sign.** Saturday-aligned weeks:

| week ending | reported (series) cases | notified cases | reported deaths | notified deaths |
|---|---|---|---|---|
| 12-12 | 452 | 452 | 266 | 266 |
| 12-19 | 427 | 426 | 245 | 244 |
| **12-26** | **445** | **411** | **271** | **253** |

Reported step 445/427 = **1.042**; notified step 411/427 = **0.962**. Over the last fortnight the series added **38 cases and 18 deaths** beyond the notified dailies. The nine-week log-linear fit (§5.2), which uses the reported series, gives **0.9885/week**; a notified-only 14-day-on-14-day comparison gives **0.953/week**. The truth is in between and I carry **0.988/week** with a level set below the reported total.

**4.4 Provincial decomposition.** Saturday-aligned provincial weeks, differenced by hand from the provincial cumulatives:

| province | wk to 11-21 | wk to 11-28 | wk to 12-05 | wk to 12-12 | wk to 12-19 | **wk to 12-26** | step ratios |
|---|---|---|---|---|---|---|---|
| **Ituri** (… 8,590 → 8,723 → 8,841) | 199 | 185 | 171 | 170 | 133 | **118** | 0.930, 0.924, 0.994, 0.782, **0.887** |
| **North Kivu** (… 3,863 → 4,150 → 4,469) | 227 | 255 | 253 | 270 | 287 | **319** (286 notified) | 1.123, 0.992, 1.067, 1.063, **1.112** (0.997 notified) |
| **Haut-Uélé** | 27 | 30 | ~15 | 11 | 6 | **4** | falling |
| **Tshopo + periphery** | 1 | 10 | ~1 | 1 | 0 | **4** | noise |
| **national** | 445 | 497 | 440 | 452 | 427 | **445** | 9-week fit 0.9885/wk |

Ituri has now fallen for six consecutive weeks and is **26.5%** of national confirmations and 25.8% of national deaths; North Kivu is **71.7%** of confirmations and **72.3%** of deaths (196/271). Because the growing province now carries nearly three-quarters of the weight, a *constant* pair of provincial rates makes the national rate drift upward over the window. That is why my bottom-up build is flatter than the top-down fit, and why I did **not** extrapolate either the single reported step (1.042) or the single notified step (0.962).

**4.5 No single-day batch artefact other than 12-26.** The daily notified series 72, 50, 69, 47, 71, 55, 47, 59 has max/min = 1.53, inside the ordinary range, and the high days are a Sunday, a Tuesday and a Thursday — no weekday pattern (§2). N°226's "down 14.5% from 55" is 47/55 ✓ and N°227's "up 25.5% from 47" is 59/47 ✓; both day-on-day claims reconcile, so the anomaly is confined to the cumulative table.

**4.6 Laboratory throughput fell over the holiday while yield held or rose — a suppression signal, not a decline signal.** North Kivu samples analysed, 24–27 Dec: **315, 287, 230, 208** (≈260/day), against ≈345/day on 16–19 Dec. Positivity on new samples in the province: **19% (34/177), 13% (23/178), 17% (16/96), 21% (25/117)** — against 18% then 14% the previous week. Ituri received/analysed **217** on 26 December. Under the rule I set several rounds ago — *positivity is informative only when the denominator is stable or moving against the positivity signal* — the denominator fell ≈25% while positivity held or rose, which points to **throughput-limited confirmation over 24–27 December**, i.e. part of the low notified flow is a testing artefact with catch-up risk in January. This is one reason I do not sit the base on the notified trailing-7 (398/week) and one reason the distribution stays right-skewed.

**4.7 Holiday reporting — half observed, half ahead.** The Christmas half of the risk is now **in the data** (the 12-26 disruption, §4.2; the recovery slowdown, §3; the lab throughput fall, §4.6). The **+1 at-risk window (12-28 … 2027-01-03) contains 31 December and 1 January**; +2, +3 and +4 are clean. I therefore carry an independent per-window term σ_hol = **0.040 at +1** and a reduced **0.022 at +2** (catch-up spill), treated as **negatively correlated (ρ = −0.5)** inside the cumulative rows so most of a deferral cancels in the running total, and carried in full in the `new` rows where it does not cancel. **No median adjustment.** INSP has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov — none since 2 November — and every day since is present.

**4.8 Right-truncation and the 9-day bridge.** The anchor's *cumulative* value is not provisional — the INSP series is a reported cumulative and is not revised except by harmonisation (which, as §4.2 shows, does happen). The anchor falls on a Friday, so the +1 window is 9 days, but only **7 are at risk**, so I cut σ_bridge to **0.022** at +1 only.

**4.9 The withdrawn Ituri death harmonisation is now sixty reporting days old — but the mechanism is demonstrably live.** The 29 October exercise (printed Ituri death step 3,436 → 3,750) was reversed within 24 hours; 2026-10-30 remains **5,058** in the consolidated feed, and every December `github_parser_conflicts` entry is a parser-daily artefact and `github_retained`. However, the 12-26 step (§4.2) is a reconciliation of exactly this family at one-eighth the scale. I therefore **raise** the probability of a ≈+280 national death step inside the window from 0.015 to **0.02** (§7.3). At that probability it governs exactly one published cell (deaths cumulative +4 hi90).

**4.10 The isolation column, and a static front-line-worker count.** `national_suspected_cases_in_isolation` reads 1,036 (12-18), 909, 946, 890, 929, 909, 874, 846 (12-25), **229** (12-26), **900** (12-27). The 229 is an **artefact**, not a collapse: `pharma_summary.json` states that on 26 December *"229 patients were in isolation or in the Ebola treatment centres **excluding North Kivu**, whose clinical data of the day were not available"*. I forecast nothing from this column. Separately, `context_summary.json` gives cumulative front-line professionals affected as **297 at 27 December (180 Ituri, 47 North Kivu, 57 Haut-Uélé, 12 Tshopo, 1 Bas-Uélé)**, *"unchanged for an eighth and a ninth consecutive day"* — i.e. flat since 19 December. I forecast nothing from it and it does not enter the national series.

## 5. Case dynamics (arithmetic)

### 5.1 Saturday-aligned weekly totals

Weekly new confirmed cases, cum(d) − cum(d−7):

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 10-31 | 10,467 | 503 | — |
| 11-07 | 10,920 | 453 | 0.901 |
| 11-14 | 11,376 | 456 | 1.007 |
| 11-21 | 11,821 | 445 | 0.976 |
| 11-28 | 12,318 | 497 | 1.117 |
| 12-05 | 12,758 | 440 | 0.885 |
| 12-12 | 13,210 | 452 | 1.027 |
| 12-19 | 13,637 | 427 | 0.945 |
| 12-26 | **14,082** | **445** | **1.042** |

Sum of the nine: 503+453 = 956; +456 = 1,412; +445 = 1,857; +497 = 2,354; +440 = 2,794; +452 = 3,246; +427 = 3,673; +445 = **4,118**; mean **457.6**.

Block estimators at the **anchor (12-25, 14,001)**, as weekly rates:
- trailing-7 = 14,001 − 13,566 (12-18) = **435**
- trailing-14 = (14,001 − 13,105)/2 = 896/2 = **448.0**
- trailing-21 = (14,001 − 12,668)/3 = 1,333/3 = **444.3**
- trailing-28 = (14,001 − 12,254)/4 = 1,747/4 = **436.8**

Block estimators at the **information frontier (12-27, 14,141)**, which is what I actually build on:
- trailing-7 = 14,141 − 13,709 = **432**; trailing-14 = (14,141 − 13,278)/2 = 863/2 = **431.5**; trailing-21 = (14,141 − 12,840)/3 = 1,301/3 = **433.7**; trailing-28 = (14,141 − 12,366)/4 = 1,775/4 = **443.8**; trailing-35 = (14,141 − 11,886)/5 = 2,255/5 = **451.0**; trailing-42 = (14,141 − 11,432)/6 = 2,709/6 = **451.5**; trailing-49 = (14,141 − 10,990)/7 = 3,151/7 = **450.1**.

**Notified-only** block estimators at 12-27 (daily cells summed): last 7 (12-21 … 12-27) = 50+69+47+71+55+47+59 = **398**; last 14 (12-14 … 12-27) = 829 → **414.5/week**; last 21 (12-07 … 12-27) = 1,267 → **422.3/week**.

Daily counts (series increments), 12-21 → 12-27: 50, 69, 47, 71, 55, 81, 59. Last 7 = 432/7 = **61.71/day**; last 14 = 863/14 = **61.64/day**; last 21 = 1,301/21 = **61.95/day**.

**The block estimators now span 398 (notified-7) to 451 (trailing-35), i.e. ±6% around 424 — twice as wide as last round's ±3.1%, entirely because of the reported-versus-notified wedge.**

### 5.2 Top-down rate estimators (all by hand)

**Log-linear fit to the nine Saturday weeks** (503, 453, 456, 445, 497, 440, 452, 427, 445; x = 0…8). Natural logs built from ln 500 = 6.2146081, ln 450 = 6.1092476, ln 440 = 6.0867747, ln 400 = 5.9914645:
6.2205902, 6.1158921, 6.1224928, 6.0980745, 6.2085900, 6.0867747, 6.1136822, 6.0567889, 6.0980745. Sum = **55.1209599**, mean **6.1245511**. x̄ = 4; Sxx = 2(16+9+4+1) = **60**.
Deviations: +0.0960391, −0.0086590, −0.0020583, −0.0264766, +0.0840389, −0.0377764, −0.0108689, −0.0677622, −0.0264766 (sum = 0 ✓).
Sxy = (−4)(0.0960391) + (−3)(−0.0086590) + (−2)(−0.0020583) + (−1)(−0.0264766) + 0 + (1)(−0.0377764) + (2)(−0.0108689) + (3)(−0.0677622) + (4)(−0.0264766)
= −0.3841564 + 0.0259770 + 0.0041166 + 0.0264766 − 0.0377764 − 0.0217378 − 0.2032866 − 0.1059064 = **−0.6962934**.
slope = −0.6962934/60 = **−0.0116049/week** → r = e^−0.0116049 = **0.98846/week**.
Fitted level at x = 8 = e^(6.1245511 − 0.0116049×4) = e^(6.0781315) = 440 × e^(−0.0086432) = 440 × 0.9913941 = **436.2**.
Residuals: +0.0496195, −0.0434737, −0.0252681, −0.0380815, +0.0840389, −0.0261715, +0.0123409, −0.0329475, +0.0199430 (sum = 0 ✓); Σ² = 0.00246210+0.00188996+0.00063848+0.00145020+0.00706254+0.00068495+0.00015230+0.00108554+0.00039772 = **0.01582379** on 7 df → s = √0.00226054 = **0.04754** in logs, i.e. a **4.75% weekly residual sd** (5.03% last round).

**Block-on-block steps** (all ending 12-26).
- 14 d/14 d: (14,082 − 13,210)/(13,210 − 12,318) = 872/892 = 0.977578 → (·)^½ = e^(−0.0226770/2) = **0.98873/week**.
- 21 d/21 d: (14,082 − 12,758)/(12,758 − 11,376) = 1,324/1,382 = 0.958032 → (·)^⅓ = e^(−0.0428610/3) = **0.98581/week**.
- 28 d/28 d: (14,082 − 12,318)/(12,318 − 10,467) = 1,764/1,851 = 0.952998 → (·)^¼ = e^(−0.0481290/4) = **0.98804/week**.
- Last single step 445/427 = **1.04215**; two-step (445/452)^½ = e^(−0.0156080/2) = **0.99223**; four-step (445/497)^¼ = e^(−0.1105110/4) = **0.97275**.
- **Notified-only** 14/14: 829/912 = 0.909 → (·)^½ = e^(−0.0953940/2) = **0.95342/week**.

**Independent estimate.** The newest WHO AFRO file in the repo carries data only to **15 November** and the newest Africa CDC sitrep to **17 November**; both are six weeks older than the anchor and I use neither to set the rate.

**The estimators span 0.953 (notified) to 1.042 (reported single step), with the nine-week fit at 0.9885 and the three multi-week blocks at 0.9858–0.9887.** The honest reading is *a gentle, genuine decline whose steepness is contested and whose sign depends on which measure you use for the last week*.

### 5.3 Forward build and chosen central path

**Base level L.** Candidates at the 12-27 frontier: notified-7 **398**, notified-14 **414.5**, notified-21 **422.3**, series trailing-7 **432**, trailing-14 **431.5**, trailing-21 **433.7**, trailing-28 **443.8**, trailing-35 **451.0**; nine-week fitted endpoint **436.2**.

I carry **L = 424/week (60.571/day)**, measured as a 7-day rate centred on **2026-12-24** (the midpoint of 12-21 … 12-27). It is 1.9% below the series trailing-7 (432), 2.8% below the fitted endpoint (436.2), and 6.5% above the notified trailing-7 (398). The reasoning:
- I do **not** sit on the series trailing-7, because 34 of the last week's 445 is a one-off booking that should not be annualised (§4.2);
- I do **not** sit on the notified trailing-7, because that week contains Christmas, a day on which North Kivu transmitted no clinical data, and a ≈25% fall in laboratory throughput with flat-to-rising positivity (§4.6), i.e. part of the notified shortfall is suppression with catch-up risk;
- 424 is inside the range of every backward block estimator — the standing rule adopted after the 11-24 failure.

**Weekly factor.** Estimator consensus: nine-week fit 0.9885; 14/14 0.9887; 21/21 0.9858; 28/28 0.9880; bottom-up build (below) 0.986; notified 14/14 0.953; reported single step 1.042. I carry a **sustained weekly factor of 0.988**, i.e. **−1.2%/week** — essentially the fit and the three multi-week blocks, which agree closely. I do not go steeper because North Kivu has grown for seven consecutive weeks and now carries 72% of the weight; I do not go to 1.00 because Ituri is falling at ≈0.90/week, Haut-Uélé is nearly out, three provinces are past or near the 42-day threshold, and the footprint has been static for twenty-two reports.

**Top-down path.** Daily rate λ(t) = λ₀ g^t with λ₀ = **60.5714/day at 2026-12-24** and g = 0.988^(1/7) = e^(ln 0.988 / 7) = e^(−0.0120726/7) = e^(−0.0017247) = **0.9982768/day**.
- **+1** = 140 (observed, 12-26 and 12-27) + 7 days 12-28…01-03 whose centre is 12-31, i.e. **7 d** after 12-24: 60.5714 × e^(−0.0120726) = 60.5714 × 0.9880000 = 59.8445/day → × 7 = 418.9 → **558.9**
- **+2**, centre 01-07 = **14 d**: 60.5714 × e^(−0.0241452) = 60.5714 × 0.9761439 = 59.1264 → × 7 = **413.9**
- **+3**, centre 01-14 = **21 d**: 60.5714 × e^(−0.0362179) = 60.5714 × 0.9644300 = 58.4149 → × 7 = **408.9**
- **+4**, centre 01-21 = **28 d**: 60.5714 × e^(−0.0482905) = 60.5714 × 0.9528569 = 57.7140 → × 7 = **404.0**

**Provincial build (bottom-up)**, as 7-day rates for the four successive weeks after 12-26:
- **Ituri** base **120** at **r = 0.92/week** → 110.4, 101.6, 93.4, 85.9. Derivation: a log-linear fit to the seven Ituri weeks (227, 199, 185, 171, 170, 133, 118) gives, with Sxx = 28 and Sxy = −2.8533106, slope = **−0.1019040** → r = e^−0.1019040 = **0.9031/week**, fitted endpoint e^(5.1253031 − 0.1019040×3) = e^4.8195911 = **123.9**. I set the base at **120**, between the observation (118) and the fit (123.9), and the rate at **0.92**, a little shallower than the fitted 0.903 because declines flatten near a floor. Last round's 135 at 0.93 came in 6.4% high — a big improvement on the 18.5% miss before, so I move only one notch further.
- **North Kivu** base **300** at **r = 1.04, 1.03, 1.015, 1.005** → 312.0, 321.4, 326.2, 327.8. A log-linear fit to the seven reported NK weeks (169, 227, 255, 253, 270, 287, 319) gives, with Sxx = 28 and Sxy = +2.4320696, slope = **+0.08686** → r = **1.0907/week**, fitted endpoint e^(5.5218017 + 0.08686×3) = e^5.7823817 = **324.5**. Multi-week geometrics on the reported series: (319/270)^½ = 1.0869, (319/253)^⅓ = 1.0803, (319/255)^¼ = 1.0576; on the notified series: (286/270)^½ = 1.0292, (286/253)^⅓ = 1.0417, (286/255)^¼ = 1.0291. The base **300** sits between the notified 286 and the reported 319 (and 7.5% below the fit endpoint); the rate starts at 1.04 — above the notified geometrics, below the reported ones — and decays to just above flat. **I deliberately start above the notified geometric because I have now under-called this province three rounds running (§8).**
- **Haut-Uélé** 4 → **4, 4, 3, 3** (27 → 30 → ~15 → 11 → 6 → 4 over six weeks).
- **Tshopo + Sud-Kivu + Bas-Uélé + Sud-Ubangi + Nord-Ubangi together** → **2, 2, 2, 2** (4 confirmations in the anchor week, all Tshopo; five or six of the eight affected provinces notified nothing on every day).

Build weekly totals: 110.4+312.0+4+2 = **428.4**; 101.6+321.4+4+2 = **429.0**; 93.4+326.2+3+2 = **424.6**; 85.9+327.8+3+2 = **418.7**. Implied national weekly factors against the reported 445: 0.963, then 1.001, 0.990, 0.986 — geometric over four weeks (418.7/445)^¼ = e^(−0.0608210/4) = **0.98489/week**. Mapped to the horizons (the +1 window is 9 days, of which two are observed): +1 = 140 + 428.4 = **568.4**; +2 = **429.0**; +3 = **424.6**; +4 = **418.7**.

**Blend** (simple average of the two routes): (558.9+568.4)/2 = 563.65 → **564**; (413.9+429.0)/2 = 421.45 → **421**; (408.9+424.6)/2 = 416.75 → **417**; (404.0+418.7)/2 = 411.35 → **411**.

**Median new cases: +1 = 564, +2 = 421, +3 = 417, +4 = 411.**
**Median cumulative cases: 14,001 → 14,565 → 14,986 → 15,403 → 15,814.**

Cross-checks:
- Per-day at +1: 564/9 = **62.67/day**. Stripping the two observed days: (564 − 140)/7 = 424/7 = **60.57/day** for 12-28…01-03, against the frontier trailing-7 of 61.71/day (**98.2%**), the trailing-14 of 61.64/day (**98.3%**) and the notified trailing-7 of 56.86/day (**106.5%**). The +1 median is near-persistence of the reported trailing-7 daily rate ✓.
- Implied weekly factors between consecutive 7-day windows: 421/424 = 0.99292; 417/421 = 0.99050; 411/417 = 0.98561. Geometric sustained factor ≈ **0.9897/week** — a shade flatter than the 0.988 input because the bottom-up route's North Kivu growth lifts +2 ✓.
- Total +4 increment 564+421+417+411 = **1,813** over 30 days = **60.43/day**.
- Observed 30-day increment ending 12-25 = 14,001 − 12,089 (11-25) = **1,912** = 63.73/day; my forward 30 days is **94.8%** of that, which is what −1.2%/week over a window whose centre moves ≈4.3 weeks forward should produce (0.988^4.3 = 0.9494) ✓.
- Sanity bracket over the four horizons: flat at the reported 445/week (with the 9-day +1) = 585+445+445+445 = 1,920; flat at the notified 411 = 551+411+411+411 = 1,784; at the fit factor 0.9885 = ≈1,830; at 0.96/week = ≈1,700; at 1.02/week = ≈1,950. My **1,813** sits just below the fit path and just above the flat-notified path ✓.

## 6. Deaths (arithmetic)

### 6.1 The marginal CFR stopped reverting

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
| 12-19 | 6,843 | 245 | 245/427 = 57.4% |
| 12-26 | **7,114** | **271** | **271/445 = 60.90%** |

Nine-week pooled: deaths **2,273** on cases **4,118** = **55.20%**. Last four weeks pooled: (276+266+245+271)/(440+452+427+445) = 1,058/1,764 = **59.98%** — the elevated regime has now held for **four consecutive weeks**, and the three-step reversion I banked on last round reversed.

Block rates at the 12-27 frontier: trailing-7 = **260**; trailing-14 = 504/2 = **252.0**; trailing-21 = 755/3 = **251.7**; trailing-28 = 1,057/4 = **264.3**; trailing-35 = 1,307/5 = **261.4**; trailing-42 = 1,546/6 = **257.7**. Notified-only trailing-7 = 38+38+19+43+45+34+26 = **243**.

Pooled marginal CFRs at the frontier: trailing-7 260/432 = **60.19%**; trailing-14 504/863 = **58.40%**; trailing-21 755/1,301 = **58.03%**; trailing-28 1,057/1,775 = **59.55%**; cumulative **50.48%**; resolved-outcome 7,139/(7,139+3,963) = 7,139/11,102 = **64.30%**.

**Composition.** Week to 12-26: community post-mortem **155** (26+24+26+12+28+25+14), treatment-centre **98** (10+14+12+7+15+20+20), total 253 against the series' 271 (the +4 and +14 residuals, §3). Week to 12-19: 158 and 86. Week to 12-12: 157 and 109. So post-mortem confirmations are **essentially flat for three weeks (157, 158, 155)** while the treatment-centre component went 109 → 86 → **98** — the 86 was a dip, not a new level, which is exactly what I assumed last round (I carried 95). Post-mortem share of notified confirmations 34.7% → 37.0% → **37.7%**; of reported confirmations 34.7% → 37.0% → **34.8%**. The living-confirmation pool (notified cases − post-mortem) went 295 → 269 → **256**, −4.8% on the week.

**Direction-of-bias note.** The post-mortem component is contemporaneous by construction and scales with the case forecast; it has been remarkably stable in absolute terms while cases fell, which is why its *share* keeps creeping up. The treatment-centre component lags the living-confirmation pool by roughly one to two weeks; that pool fell 4.8%, which supports a treatment-centre contribution that is flat to slightly down from 98.

**Population-level care context**, used only as high-level context for a reported-count forecast. The newest *national* bed figures in the repository remain 918 of 1,828 beds occupied (50.2%) at 1 November and 890 of 1,792 (49.7%) at 7 November — now seven weeks stale. For North Kivu, where the deaths now are, the repository carries current head-counts: **613 patients in beds on 24 December**, **604 on 25 December** (130 admissions, 139 discharges), clinical data **not available on 26 December**, and **674 on 27 December** (205 confirmed, 469 suspected, 29 critical; overall occupancy **454 of 562 beds = 81%**) after 132 admissions and 63 discharges. For Ituri, **207 patients on 26 December** and **209 on 27 December** at ≈**22%** occupancy; Haut-Uélé **12 patients at 6%** occupancy. North Kivu pressure is rising again at the end of the window while Ituri's is low — consistent with a marginal CFR that stays elevated rather than reverting quickly. No clinical, treatment, dosing or protocol detail is used or reconstructed.

### 6.2 Chosen death path

Three routes, averaged rather than one trusted:

- **Level route.** Base **D = 258/week (36.8571/day) centred on 2026-12-24** — between the notified trailing-7 (243) and the reported trailing-7 (260), 2.4% above the trailing-14 (252.0), 2.4% below the trailing-28 (264.3). Decaying at **0.985/week**, slightly faster than cases (0.988) because the marginal ratio should drift down from 60% even if it does not revert to 55%. Daily factor e^(ln 0.985 / 7) = e^(−0.0021591) = 0.9978432.
  +1: 73 observed + 36.8571 × e^(−0.0151137) × 7 = 73 + 36.8571 × 0.9850000 × 7 = 73 + 254.1 = **327.1**
  +2: 36.8571 × e^(−0.0302274) × 7 = 36.8571 × 0.9702250 × 7 = **250.3**
  +3: 36.8571 × e^(−0.0453411) × 7 = 36.8571 × 0.9556718 × 7 = **246.6**
  +4: 36.8571 × e^(−0.0604548) × 7 = 36.8571 × 0.9413318 × 7 = **242.9**
- **CFR route.** Marginal CFR carried at **58.5%, 58.0%, 57.5%, 57.0%** — just below the frontier trailing-7 (60.19%), at the trailing-14/21 (58.40/58.03%), and drifting gently down; a far gentler reversion than last round's 57.7 → 56.3, because the ratio bounced back up.
  +1: 73 + 0.585 × 424 = 73 + 248.0 = **321.0**; +2: 0.580 × 421 = **244.2**; +3: 0.575 × 417 = **239.8**; +4: 0.570 × 411 = **234.3**.
- **Structural route (post-mortem + treatment-centre decomposition).** Post-mortem share of *reported* cases carried at **35.0%, 34.8%, 34.5%, 34.2%** (three-week realised: 34.7, 37.0, 34.8; two-week mean 35.9%). pm at +1 = 0.350 × 424 = **148.4**; +2 = 0.348 × 421 = **146.5**; +3 = 0.345 × 417 = **143.9**; +4 = 0.342 × 411 = **140.6**. Treatment-centre deaths carried at **97/week** then −3%/week (three-week realised 109, 86, 98, mean 97.7; living pool −4.8%): 97, 94.1, 91.3, 88.6.
  Structural totals: +1 = 73 + 148.4 + 97 = **318.4**; +2 = **240.6**; +3 = **235.2**; +4 = **229.2**.

Averaging the three routes: (327.1+321.0+318.4)/3 = 322.2; (250.3+244.2+240.6)/3 = 245.0; (246.6+239.8+235.2)/3 = 240.5; (242.9+234.3+229.2)/3 = 235.5.

**Median new deaths: 322, 245, 240, 235.**
**Median cumulative deaths: 7,066 → 7,388 → 7,633 → 7,873 → 8,108.**

Cross-checks:
- Implied marginal CFRs: 322/564 = **57.09%**; 245/421 = **58.19%**; 240/417 = **57.55%**; 235/411 = **57.18%**.
- Stripping the observed days, the **+1 forward-looking marginal is (322−73)/(564−140) = 249/424 = 58.73%** — below the realised trailing-7 (60.19%), just above the trailing-14 (58.40%) and trailing-21 (58.03%), below the trailing-28 (59.55%) and well above the nine-week pooled 55.20% ✓. The path says *the elevated regime is real and unwinds only slowly*.
- Per-day at +1 (unknown part): 249/7 = **35.57/day**, against the frontier trailing-7 of 37.14/day (**95.8%**) and the trailing-14 of 36.00/day (**98.8%**) ✓.
- Implied sustained weekly death factor between +2 and +4: (235/245)^½ = e^(ln 0.959184 / 2) = e^(−0.0416787/2) = **0.97938**; cases over the same span (411/421)^½ = e^(−0.0240384/2) = **0.98805**. Deaths decline ≈0.9 points/week faster than cases — mild ratio reversion ✓.
- Total +4 death increment 322+245+240+235 = **1,042** on 1,813 cases = **57.47%**, consistent with the chosen marginals ✓.
- Observed 30-day death increment ending 12-25 = 7,066 − 5,943 (11-25) = **1,123**; my forward 30 days is 1,042, i.e. **92.8%** of it ✓.
- Implied cumulative reported CFR: 7,388/14,565 = **50.72%**; 7,633/14,986 = **50.93%**; 7,873/15,403 = **51.11%**; 8,108/15,814 = **51.27%** — drifting up from the anchor's 50.47% by 0.25, 0.21, 0.18, 0.16 points per window. Mechanical check at +1: (57.09 − 50.47) × (564/14,565) = 6.62 × 0.038723 = **0.256 points** ✓; scaled to seven days that is 0.256 × 7/9 = 0.20, against the realised +0.30 points over the week to 12-27 — my path drifts slightly more slowly, consistent with assuming partial reversion ✓. Every value stays far below the resolved-outcome ratio of 64.3%.

### 6.3 Which intervention effects the evidence supports inside the window

I assess this rather than assuming it either way, and I use only population-level coverage and capacity aggregates.

- **Vaccination — newly scaled up in the right place, newly supply-constrained, and still not separable inside four weeks.** The repository's vaccination-pillar records give daily and cumulative numbers of persons vaccinated: in **North Kivu**, 704 persons on 23 December, 243 on 24 December, **none on 25 December** (the pillar citing a financing and supply rupture), **834 on 26 December** (777 at Beni, 57 at Katwa, including 313 high-risk contacts) and **598 on 27 December** (all four health areas in the Beni health zone), taking the provincial cumulative from **10,643 on 19 December to 14,369 on 27 December** — of whom 11,092 front-line providers and 3,277 contacts, 2,073 of them high-risk — against **14,500 doses received, with 130 remaining**. Haut-Uélé remains at **10,077 of 10,602** pre-registered (95%, no dose remaining); Tshopo has reached ≈**14,968** persons and ≈100% of its provincial target, in a province with no confirmations in the anchor week. This is a genuine, material change from last round (tens of persons a day to hundreds), concentrated in exactly the health zone driving national incidence. But: it began on ~23 December, the provincial supply is now **effectively exhausted**, the programme is targeted at front-line providers and high-risk contacts rather than the general population, and against ≈430 confirmations per week nationally the signal cannot be *measurably separated* from week-to-week noise inside four weeks. **Recorded as a null measurable effect on the reported-count median**, but it is one of the two reasons I decay North Kivu's growth rate from 1.04 to 1.005 rather than holding it at the fitted 1.09. I took only the head-counts, dose counts and coverage percentages from these records and used no clinical, product, dosing, prophylaxis or study-design material from them.
- **Case management / capacity — affects classification of deaths, not the number of confirmations.** North Kivu occupancy 81% and the patient head-count rising 604 → 674 across 25–27 December; Ituri at 22%; Haut-Uélé at 6% (§6.1). This supports a marginal CFR that stays elevated rather than reverting quickly, which is already in the ratio path. No effect on the case median.
- **Non-pharmaceutical measures — supported, mixed in sign, deteriorating at the margin, already embedded in the observed data.** Working downward: the national footprint static at **69 of 178 zones (38.8%)** and 249 of 3,104 health areas for twenty-two consecutive reports; Haut-Uélé down to 4/week; **Sud-Ubangi at 95 days, Bas-Uélé at 78 and Nord-Ubangi at 45 days since their last confirmed case**; points-of-entry completeness 100% of 62 sites in Ituri on 26 December for ≈150,000 passages; burial-swab completion 70–82% in Ituri. Working upward: **national contact follow-up deteriorating sharply — 84% (25 Dec) → 80% (26 Dec) → 71.2% (16,400 of 23,018) on 27 December, with North Kivu at 65%** against a 95% threshold, in the province carrying 72% of cases; North Kivu deferring **65–76 burial alerts a day, 57–60 of them at Beni**; alert volumes high and lumpy (5,362 / 4,150 / 5,006 / 3,953 on 24–27 December) with only 7–9% validated and only 78–82% of validated alerts investigated; renewed strikes and aggression against response teams named among the infection-prevention pillar's challenges. **I do not credit or debit any of these a second time on top of the observed data**; together they are why the median is a gently declining path rather than either a turn or a rise, and why the upper tail is fat.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**. Write N₁ = 140 + U₁ (140 observed across 12-26 and 12-27, §2) and N_k = exposed_k for k ≥ 2, with

&nbsp;&nbsp;&nbsp;&nbsp;ln(exposed_k) = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k (+ σ_bridge·β at k = 1) (+ σ_hol,k·θ_k at k = 1, 2)

and standard-normal shocks. Exposed medians: **424, 421, 417, 411** for cases; **249, 245, 240, 235** for deaths.

- **ξ, σ_L = 0.055** — uncertainty in the *current level* (424/week), shared identically by all four horizons. **Raised from 0.050** because the block estimators have spread from ±3.1% to ±6% (398 to 451) once the reported-versus-notified wedge is included (§4.3). A 90% interval of 424 × exp(±1.645 × 0.055 × 1.10) = 424 × exp(±0.0995) = 424 × [0.9053, 1.1046] = **[384, 468]**, covering the notified trailing-7 and the trailing-35 with room on both sides.
- **ε, σ_r = 0.092** — uncertainty in the *sustained weekly growth factor*, compounding with k. **Raised from 0.090.** The national rate is a difference of two fast-moving provincial trends (Ituri ≈0.90/week at 26.5% weight, North Kivu ≈1.00–1.11/week at 72% weight) whose weights are shifting, and North Kivu's own rate is itself ambiguous between 0.997 (notified) and 1.112 (reported). A 90% interval on r of 0.988 × exp(±1.645 × 0.092 × 1.10) = 0.988 × exp(±0.1664800) = 0.988 × [0.8466, 1.1812] = **[0.836, 1.167]**, bracketing every estimator in §5.2 and both provincial rates with room.
- **η_k, σ_obs = 0.075** — independent week-to-week observation noise, sitting above the measured nine-week residual sd of **4.75%**, leaving a 1.58× margin for model error the fit cannot see.
- **β, σ_bridge = 0.022 at +1 only** — **cut from 0.025**: the +1 window is 9 days but only 7 are at risk, so a displaced report day moves a smaller share of the unknown part.
- **θ_k, σ_hol = 0.040 at +1 and 0.022 at +2** (§4.7): the New Year window is +1; +2 carries only catch-up spill. Treated as **negatively correlated between +1 and +2 (ρ = −0.5)** inside the cumulative rows, because a deferral out of one window mostly lands in the next and cancels in a running total; carried in full in the `new` rows, where it does not cancel.

Per-horizon log-sd for the **exposed** part, σ_k = √(σ_L² + (k σ_r)² + σ_obs² + σ_bridge²·1{k=1} + σ_hol,k²·1{k∈{1,2}}):
- k=1: √(0.003025 + 0.008464 + 0.005625 + 0.000484 + 0.001600) = √0.019198 = **0.1385569**
- k=2: √(0.003025 + 0.033856 + 0.005625 + 0.000484) = √0.042990 = **0.2073403**
- k=3: √(0.003025 + 0.076176 + 0.005625) = √0.084826 = **0.2912490**
- k=4: √(0.003025 + 0.135424 + 0.005625) = √0.144074 = **0.3795708**

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error growing with horizon. The correlation between the **exposed** +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.003025 + 0.033856)/(0.1385569 × 0.3795708) = 0.036881/0.0525907 ≈ **0.70**, rising to (0.003025 + 12×0.008464)/(0.2912490 × 0.3795708) = 0.104593/0.1105532 ≈ **0.95** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs and σ_hol diversify. I assume **no mean reversion inside the forecast window.** That is deliberately band-widening and it is the right choice: the open question is whether North Kivu's growth outruns Ituri's decline, and if I have it wrong the error persists across all four horizons. Because 140 of the +1 cases are banked, the *total* +1 row is less correlated with the others than its exposed part is — the shared shocks are attenuated at +1 by the factor 424/564 = 0.752.

**For the `cumulative` increment** the exposed weights are v_j = exposed_j / Σexposed, and
σ_exposed = √(σ_L² + (Σ v_j j)² σ_r² + (Σ v_j²) σ_obs² + v₁² σ_bridge² + H), with H = v₁²σ_h1² + v₂²σ_h2² + 2ρ v₁v₂ σ_h1σ_h2 at +2…+4 (ρ = −0.5) and H = v₁²σ_h1² at +1; the result is then scaled by (Σexposed / total increment) to convert it into a log-sd on the total (which includes the fixed 140 or 73).

**Cases.** Exposed sums 424 / 845 / 1,262 / 1,673; total increments 564 / 985 / 1,402 / 1,813.
- **+2** (v = 0.5017751, 0.4982249): Σv_j j = 1.4982249, squared 2.2446779; Σv² = 0.5000064; v₁² = 0.2517783; v₁v₂ = 0.2499968; H = 0.00040285 + 0.00012014 − 0.00021999 = 0.00030300 → σ² = 0.003025 + 0.01899895 + 0.00281254 + 0.00012186 + 0.00030300 = 0.02526135 → σ_exposed = 0.1589382; × (845/985) = **0.1363518**
- **+3** (v = 0.3359746, 0.3335975, 0.3304279): Σv_j j = 1.9944533, squared 3.9778438; Σv² = 0.3333487; v₁² = 0.1128789; v₁v₂ = 0.1120804; H = 0.00013584 → σ² = 0.003025 + 0.03366846 + 0.00187521 + 0.00005463 + 0.00013584 = 0.03875914 → σ_exposed = 0.1968734; × (1,262/1,402) = **0.1772141**
- **+4** (v = 0.2534369, 0.2516438, 0.2492529, 0.2456664): Σv_j j = 2.4871488, squared 6.1859092; Σv² = 0.2500337; v₁² = 0.0642302; v₁v₂ = 0.0637795; H = 0.00007729 → σ² = 0.003025 + 0.05235793 + 0.00140644 + 0.00003109 + 0.00007729 = 0.05689775 → σ_exposed = 0.2385325; × (1,673/1,813) = **0.2201132**
- **+1** is identical to `new`.

Every σ is inflated by **1.10** for model misspecification (σ_lo), and σ_hi = **1.21** × base gives a **right-skewed** distribution (upside risks — a post-holiday laboratory catch-up, a batch release, another cumulative-table reconciliation of the 12-26 kind, a renewed North Kivu expansion — are fatter than downside ones). Final σ for cases:

| | +1 (on the exposed 424) | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.152413 / 0.167654 | 0.228074 / 0.250882 | 0.320374 / 0.352411 | 0.417528 / 0.459281 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.152413 / 0.167654 | 0.149987 / 0.164986 | 0.194936 / 0.214429 | 0.242125 / 0.266337 |

Quantiles are **140 + 424·exp(∓z_p σ)** at +1 and m·exp(∓z_p σ) at +2…+4, with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1**: lo90 = 140 + 424 × exp(−1.6449 × 0.152413) = 140 + 424 × exp(−0.2507034) = 140 + 424 × 0.7782531 = 140 + 330.0 = **470**; lo50 = 140 + 424 × exp(−0.1028023) = 140 + 382.6 = **523**; hi50 = 140 + 424 × exp(0.1130824) = 140 + 474.8 = **615**; hi90 strict = 140 + 424 × exp(0.2757735) = 140 + 558.6 = 698.6 → 699, then bumped to **730**.
- **cases `new` +4, m = 411**: lo90 = 411 × exp(−1.6449 × 0.417528) = 411 × exp(−0.6867897) = 411 × 0.5031888 = 206.8 → **207**; median **411**; hi90 strict = 411 × exp(0.7554657) = 411 × 2.1286032 = 874.9 → 875, bumped to **928**.
- **cases `cumulative` +3 increment, m = 1,402**: lo90 = 1,402 × exp(−1.6449 × 0.194936) = 1,402 × exp(−0.3206590) = 1,402 × 0.7256706 = 1,017.4 → 1,017, so cumulative = 14,001 + 1,017 = **15,018**; median 14,001 + 1,402 = **15,403**.

**The hi90 bump (cases).** At every horizon the strict lognormal 95th percentile is raised by **4.5% (+1), 5.0% (+2), 5.5% (+3), 6.0% (+4)** to carry *discrete* upside events the lognormal cannot: a post-holiday laboratory catch-up (the throughput fall of §4.6 makes this more likely than last round); another cumulative-table reconciliation of the 12-26 kind (+81 in a day); a batch release of the 11-17 kind (109 cases in a day); a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); a renewed North Kivu expansion. Cases `new`: 699→**730**, 636→**668**, 745→**786**, 875→**928**. Cases `cumulative` increment: 1,292→**1,357**, 1,995→**2,105**, 2,810→**2,979** (the +1 cumulative uses the same 730). The bump sizes are unchanged from last round because the absolute batch risk is unchanged.

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and all nineteen quantiles; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 470+289 = 759 | **770** | ✓ ≥ |
| cases lo10 at +2 | 556+409 = 965 | **967** | ✓ ≥ |
| cases median at +2 | 564+421 = 985 | **985** | ✓ = |
| cases hi10 at +2 | 573+434 = 1,007 | **1,006** | ✓ ≤ |
| cases hi50 at +2 | 615+499 = 1,114 | **1,101** | ✓ ≤ |
| cases lo90 at +3 | 759+246 = 1,005 | **1,017** | ✓ ≥ |
| cases lo10 at +3 | 965+401 = 1,366 | **1,368** | ✓ ≥ |
| cases hi10 at +3 | 1,007+436 = 1,443 | **1,440** | ✓ ≤ |
| cases lo90 at +4 | 1,005+207 = 1,212 | **1,217** | ✓ ≥ |
| cases lo10 at +4 | 1,366+390 = 1,756 | **1,759** | ✓ ≥ |
| cases median at +4 | 564+421+417+411 = 1,813 | **1,813** | ✓ = |
| cases hi10 at +4 | 1,443+435 = 1,878 | **1,875** | ✓ ≤ |
| cases hi90 at +4 | 730+668+786+928 = 3,112 | **2,979** | ✓ ≤ |
| deaths lo90 at +2 | 259+163 = 422 | **426** | ✓ ≥ |
| deaths lo10 at +2 | 316+237 = 553 | **555** | ✓ ≥ |
| deaths hi10 at +2 | 328+254 = 582 | **581** | ✓ ≤ |
| deaths hi90 at +2 | 436+404 = 840 | **816** | ✓ ≤ |
| deaths lo90 at +3 | 422+138 = 560 | **565** | ✓ ≥ |
| deaths lo10 at +3 | 553+230 = 783 | **785** | ✓ ≥ |
| deaths hi10 at +3 | 582+251 = 833 | **832** | ✓ ≤ |
| deaths lo90 at +4 | 560+115 = 675 | **677** | ✓ ≥ |
| deaths lo10 at +4 | 783+223 = 1,006 | **1,008** | ✓ ≥ |
| deaths hi10 at +4 | 833+250 = 1,083 | **1,080** | ✓ ≤ |
| deaths hi90 at +4 | 436+404+467+546 = 1,853 | **1,786** | ✓ ≤ |

The margin is 2–5 units at the inner quantiles and 11–133 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (14,001 + 470 = 14,471 … 14,001 + 730 = 14,731; 7,066 + 259 = 7,325 … 7,066 + 436 = 7,502).

### 7.3 Deaths — CFR uncertainty, widened again, plus a larger harmonisation point mass

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = **0.085 (+1), 0.092 (+2), 0.099 (+3), 0.106 (+4)**, **up from 0.080/0.088/0.095/0.102**. The increase is justified because the ratio stopped reverting and bounced (62.7 → 58.9 → 57.4 → **60.9**): last round I treated three orderly steps as identification of a reverting regime, and the fourth step reversed it. The resulting 90% range on the **+1 forward-looking marginal** is 0.5873 × exp(±1.645 × 0.085 × 1.10) = 0.5873 × exp(±0.1538) = 0.5873 × [0.8574, 1.1663] = roughly **0.504–0.685** — covering full reversion to the nine-week pooled 55.2% *and* a return to the 12-05 spike of 62.7% and beyond. At +4 the range on the four-week-ahead marginal is about **0.34–0.86**.

Combined base σ for deaths `new` = √(σ_case,k² + σ_CFR,k²): √(0.019198+0.007225) = √0.026423 = **0.1625515** (+1, on the exposed 249); √(0.042990+0.008464) = √0.051454 = **0.2268348** (+2); √(0.084826+0.009801) = √0.094627 = **0.3076150** (+3); √(0.144074+0.011236) = √0.155310 = **0.3941573** (+4).

For the `cumulative` increment the CFR error is treated as almost fully shared across horizons (a level shift, not weekly noise), so the effective σ_CFR is the exposure-weighted mean, and the exposed death weights (249, 245, 240, 235) are used throughout:
- **+2** (v = 0.5040486, 0.4959514): Σv_j j = 1.4959514, squared 2.1369529 → 2.2378705; Σv² = 0.5000329; H = 0.00030556 → case part = 0.003025+0.01894134+0.00281268+0.00012297+0.00030556 = 0.02520755; σ_CFR,eff = 0.5040486(0.085)+0.4959514(0.092) = 0.0884717 → squared 0.00782723 → total 0.03303478 → σ_exposed = 0.1817548; × (494/567) = **0.1583553**
- **+3** (v = 0.3392371, 0.3180026 → 0.3337875, 0.3269755): Σv_j j = 1.9877386, squared 3.9511046; Σv² = 0.3334088; H = 0.00013841 → case part = 0.03853668; σ_CFR,eff = 0.0919142 → squared 0.00844822 → total 0.04698490 → σ_exposed = 0.2167600; × (734/807) = **0.1971540**
- **+4** (v = 0.2569659, 0.2528380, 0.2476780, 0.2425180): Σv_j j = 2.4757479, squared 6.1293278; Σv² = 0.2501178; H = 0.00007942 → case part = 0.05642191; σ_CFR,eff = 0.0953302 → squared 0.00908785 → total 0.06550976 → σ_exposed = 0.2559487; × (969/1,042) = **0.2380207**

Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.178807 / 0.196687 | 0.249518 / 0.274470 | 0.338377 / 0.372214 | 0.433573 / 0.476930 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.178807 / 0.196687 | 0.174191 / 0.191610 | 0.216869 / 0.238556 | 0.261823 / 0.288005 |

Worked example (deaths `new` +1, m = 322 = 73 + 249): lo90 = 73 + 249 × exp(−1.6449 × 0.178807) = 73 + 249 × exp(−0.2941313) = 73 + 249 × 0.7451785 = 73 + 185.6 = **259**; lo50 = 73 + 249 × exp(−0.1206055) = 73 + 220.7 = **294**; hi50 = 73 + 249 × exp(0.1326656) = 73 + 284.3 = **357**; hi80 = 73 + 249 × exp(0.2520743) = 73 + 320.4 = **393**; strict lognormal hi90 = 73 + 249 × exp(0.3235212) = 73 + 344.1 = 417.1 → 417, bumped (+4.5%) to **436**.

**The harmonisation point mass, increased.** On top of the lognormal I mix in a discrete jump of **+280 confirmed deaths**, representing re-application of the Ituri data-harmonisation of 29 October. **I raise the total probability from 0.015 to 0.02 across the window** (p = 0.005 per horizon; the cumulative-increment rows use the running sums 0.005, 0.010, 0.015, 0.020), because the 26 December cumulative step (§4.2) is a live demonstration of the same mechanism at one-eighth the scale. Absorption check — for the `new` rows at p = 0.005 the mixture's 95th percentile solves P(L > x) = (0.05 − 0.005)/0.995 = 0.0452261 → z = 1.6925, giving 73 + 249×exp(1.6925×0.196687) = **420** (< 436), 245×exp(1.6925×0.274470) = **390** (< 404), 240×exp(1.6925×0.372214) = **451** (< 467), 235×exp(1.6925×0.476930) = **527** (< 546). For the cumulative rows: +1 **420** < 436 ✓; +2 at p = 0.010 → z = 1.7461 → 567×exp(0.3345801) = **792** < 816 ✓; +3 at p = 0.015 → z = 1.8050 → 807×exp(0.4306941) = **1,241** < 1,261 ✓; +4 at p = 0.020 → z = 1.8714 → 1,042×exp(0.5389565) = **1,786** > the generic bumped 1,773, so **deaths cumulative +4 hi90 is set to 14,001-equivalent 7,066 + 1,786 = 8,852** — the one published cell this round governed by the point mass rather than by the generic bump. (It remains inside the comonotone bound: 1,786 ≤ 436+404+467+546 = 1,853 ✓.)

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **50.62%–50.93%**; +2 **50.72%–51.32%**; +3 **50.81%–51.70%**; +4 **50.88%–52.13%**. The whole grid sits within about 1.7 points of the anchor's 50.47% and far below the 64.3% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ≈45%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **260 → 379 → 540 → 721**; `cumulative` increment **260 → 587 → 1,088 → 1,762**. As fractions of the median: `new` 0.46 → 0.90 → 1.29 → 1.75; `cumulative` increment 0.46 → 0.60 → 0.78 → 0.97. Deaths, 90% `new` widths: **177 → 241 → 329 → 431**; as fractions of the median 0.55 → 0.98 → 1.37 → 1.83.

- **+1 is the tightest band I have published** (0.46× the median, against 0.52× last round), for one reason: **two of the nine days are already observed** (§4.1), so 140/564 = **24.8%** of the +1 case median carries zero variance. It is not tighter still because the remaining seven days span New Year (σ_hol), because a single batch day or a reconciliation booking can move 35–80 cases, and because the realised weekly scatter of this series is 4.75%.
- **Cases are slightly wider at +3/+4** than last round (1.29/1.75 against 1.26/1.71). That is σ_r 0.090 → 0.092 and σ_L 0.050 → 0.055: the national rate is now not only a difference of two fast-moving provincial trends but is measured on a series whose last week differs by 8% depending on whether you count notifications or the cumulative table.
- **Deaths are wider than cases at +1 relative to the median** (0.55 vs 0.46), and the gap has widened again relative to the medians (σ_CFR rose from 0.080 to 0.085). A fourth week that moved *against* reversion restores, rather than resolves, the ratio uncertainty.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.953 (notified fortnight) against 1.042 (reported single step), with the fit and blocks at 0.986–0.989, and with Ituri at ≈0.90/week against North Kivu at 1.00–1.11/week. My +4 `new` 90% band spans a factor of 928/207 = **4.48** once observation noise and the discrete-event bump are added.
- **The holiday term adds little to the cumulative rows by design** (§4.7): it raises the +1 `new` width by about 2% but the +3 and +4 cumulative widths by under 0.2%, because a deferral between adjacent windows cancels in a running total.

## 8. Scoring the previous round

`forecasts/numbers/2026-12-22.csv` was issued from anchor **2026-12-18 (13,566 / 6,800)** with horizon +1 = **2026-12-27** over 9 days (12-19 … 12-27). **All nine of those days are now observable** (the last two via the narrative cumulative, §2), so this is a complete, not pro-rata, score.

| target | prior quantiles (+1, 9 d) | realised | verdict |
|---|---|---|---|
| DRC new cases, 12-19→12-27 | median **564→560**; 50% band 513–617; 90% band 453–744 | 14,141 − 13,566 = **575** | between hi10 (570) and hi20 (581) → ≈ the **57th percentile**; median **−2.6%**. Inside the 20% central interval |
| DRC new deaths, 12-19→12-27 | median **325**; 50% band 294–364; 90% band 255–448 | 7,139 − 6,800 = **339** | exactly hi20 → the **60th percentile**; median **−4.1%**. Inside the 20% central interval |
| DRC cumulative cases at 12-27 | median **14,126**; 90% band 14,019–14,310 | **14,141** | −0.1% on the median; ≈p57 |
| DRC cumulative deaths at 12-27 | median **7,125**; 90% band 7,055–7,248 | **7,139** | −0.2% on the median; p60 |
| Marginal CFR call (57.67% on the unknown part) | — | (339−43)/(575−71) = 296/504 = **58.73%** | **1.1 points low** — third consecutive near-hit; the ratio level is the reliable part of the model |
| Base weekly level (433) | — | reported week **445**, notified **411** | **2.7% low vs reported, 5.4% high vs notified** — the first round in which the two disagree in sign |
| Sustained weekly factor (0.987) | — | reported step 1.042; notified step 0.962; nine-week fit 0.9885; blocks 0.986–0.989 | **right on the multi-week view**, uninformative against the single step |
| **Ituri call (base 135, r = 0.93 → 125.6)** | — | realised **118** (step 0.887) | **6.4% high** — a large improvement on the previous round's 18.5% |
| **North Kivu call (base 287, r = 1.04 → 298.5)** | — | realised **319** reported (step 1.112) / 286 notified | **6.4% low on reported — the third consecutive under-call of this province** |
| Haut-Uélé call (5/week) | — | realised **4** | near-exact |
| Periphery call (1/week) | — | realised **4** (all Tshopo) | low, ≈1% of the national total |
| Post-mortem share call (36.0%) | — | 155/445 = **34.8%** reported, 155/411 = 37.7% notified | within ±1.5 points on the reported basis |
| Treatment-centre death call (95/week) | — | realised **98** | **3% low** — correct call that the 86 was a dip, after being 28% high the round before |
| Harmonisation point mass (+280 at p = 0.015) | — | no +280 step, but a **+34 / +14 cumulative reconciliation did occur on 12-26** | correctly kept out of the median; **probability raised** because the mechanism fired at smaller scale |
| Holiday term placed at +1/+2 | — | Christmas visibly disrupted 12-26 reporting | correct placement; now moved to +1 (New Year) and a reduced +2 |

**Verdict: the best-calibrated +1 of the series — both metrics inside the 20% central interval, both marginally low (p57 and p60).** The low bias came almost entirely from the +34/+14 reconciliation, which no model would have anticipated; on the notified basis the prior was 5.4% *high* on cases. The two provincial calls erred in opposite directions for the **third** round running (Ituri high, North Kivu low), and with North Kivu now at 72% of the national total, that cancellation will stop protecting me.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 central; 09-15 high ≈22%; 09-22 high ≈17%; 09-29 low ≈22%; 10-06 central; 10-13 low ≈17%; 10-20 cases near-exact, deaths low ≈15–20%; 10-27 central; 11-03 high ≈10% cases / ≈17% deaths; 11-10 low ≈4% cases / ≈13% deaths; 11-17 near-exact; 11-24 low ≈18% cases, high ≈7% deaths; 12-01 cases near-exact (−1.4%), deaths low ≈19%; 12-08 central (cases −3%, deaths −1%); 12-15 high ≈5% cases, ≈7% deaths; **12-22 central (cases −2.6%, deaths −4.1%)**. Of twenty-one scored rounds, nine low, six high, six central. The recurrent failure modes remain **lagging a genuine regime change by one round** and **over-reacting to a short window that looks like one**.

**What I changed as a result.**
- **Conditioned on the observed 2026-12-26 and 2026-12-27 days** (cumulative 14,082/7,114 and 14,141/7,139) recovered from the N°226/N°227 narratives and the metadata fallback blocks, while keeping the anchor at 12-25 per the spec. The +1 row is a *shifted* lognormal (140 cases and 73 deaths banked; 424 and 249 at risk), which is why its band is the tightest of the series. The method is validated by the fact that last round's identical reconstruction of 12-19 now appears verbatim in the series.
- **New this round: an explicit reported-versus-notified wedge.** Every base level is set between the notified flow and the reported cumulative total rather than on either, and σ_L is widened to cover the gap. This is the direct lesson of the 12-26 step.
- **Lowered the case base 433 → 424** (−2.1%), measured at the 12-27 frontier.
- **Recalibrated Ituri: base 135 → 120 at 0.93 → 0.92/week**, from a seven-week log-linear fit giving r = 0.903 and a fitted endpoint of 123.9.
- **Raised North Kivu again: base 287 → 300, rates 1.04 / 1.03 / 1.015 / 1.005** (was 1.04 / 1.025 / 1.01 / 0.995), because I have under-called the province three rounds running and its fitted rate is 1.091; the decay to just above flat is the one place the newly scaled Beni vaccination effort enters the median.
- **Raised Haut-Uélé 5 → 4 (flat) and the periphery 1 → 2.**
- **Firmed the sustained national factor 0.987 → 0.988**, matching the nine-week fit and all three multi-week blocks.
- **Raised the marginal CFR path 57.7→56.3 to 58.7→57.2** (58.73% on the unknown part of +1), tracking a ratio that bounced to 60.9% instead of continuing to revert.
- **Rebuilt the death composition**: post-mortem share 36.0% → 35.0% of reported cases, treatment-centre component 95 → 97/week (the 86 of two weeks ago was indeed a dip; it printed 98).
- **Raised σ_CFR 0.080 → 0.085** (and +2…+4 correspondingly): the reversion regime is no longer identified.
- **Raised σ_L 0.050 → 0.055** (block spread widened from ±3.1% to ±6%) and **σ_r 0.090 → 0.092.**
- **Moved the holiday term to +1 (0.040) and a reduced +2 (0.022)**; **cut σ_bridge 0.025 → 0.022** because only 7 of the 9 bridge days are at risk.
- **Raised the harmonisation point mass** from p = 0.015 to **p = 0.02**; it now governs exactly one published cell (deaths cumulative +4 hi90 = 8,852).

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov; consolidated totals absorbed every gap, so gaps shift timing not level. **There has been no gap since 2 November**, and 12-20 … 12-27 is complete.
- **14,001 / 7,066 belongs to reporting day 2026-12-25**, verified three ways (CSV row; metadata `github` latest values; the N°225 narrative's 55 new cases and 45 new deaths against the 12-24 cumulative, with the printed national lethality of 50.5% matching 7,066/14,001 = 50.47%).
- **2026-12-26 and 2026-12-27 are treated as observed but are not the anchor.** The CSV reports neither cumulative on those dates, so the spec's anchor rule gives 12-25. The cumulative values 14,082/7,114 and 14,141/7,139 are nonetheless used as information, from two in-repo channels (§2) and with the 12-19 precedent as direct validation. **If those cumulatives were later revised or withdrawn, my +1 row would be wrong by roughly the size of the revision and too narrow by roughly a quarter.** This is the single assumption on which the +1 row most depends.
- **The 26 December cumulative step (+34 cases, +14 deaths) is treated as a genuine addition to the reported series but not as a new flow level.** If instead the 12-26 table is simply correct and the "new in 24 h" cell under-reported, then the true notification level is ≈445/week and my medians are ≈3–5% low. If instead the step is a one-off that will not recur, my medians are ≈2–3% high. I split the difference by setting bases between the two, and σ_L is sized for the gap. **This is the largest single judgement call of the round.**
- **The anchor week reconciles on four independent channels on all eight days** — national cumulatives, national narrative dailies, provincial splits, and the Ituri and North Kivu provincial cumulative records — with residuals of +4 (12-24, deaths), +34/+14 (12-26) and −1 (12-27, deaths). The series governs in every case.
- **The +1 window is a 9-day bridge** (12-26 … 2027-01-03), of which two days are observed. The case and death medians are built from daily rates and multiplied by 7 for the at-risk part; a reduced bridge-variance term is carried at +1 only.
- **The 29 October Ituri death harmonisation is treated as rejected.** The series governs; 2026-10-30 remains 5,058. The probability that a ≈+280 step returns is carried explicitly at 0.02 and governs one published cell.
- **Holiday reporting is assumed to shift counts between adjacent windows, not to change the level.** If instead INSP suspends reporting for several days around 1 January and the backlog lands after 2027-01-24, my +1 is high and my +4 low; if it lands inside the window the cumulative rows are unaffected. The σ_hol term is sized for the first case and the ρ = −0.5 treatment for the second. The Christmas half of this risk is now observed rather than assumed.
- **Testing volume is treated as temporarily suppressed with yield flat-to-rising.** North Kivu analysed 315/287/230/208 samples on 24–27 December (≈260/day against ≈345/day the previous week) with new-sample positivity 19%, 13%, 17%, 21%; Ituri analysed 217 on 26 December. Under my standing rule this is a **suppression** signal with January catch-up risk, which is why the base is above the notified trailing-7 and the distribution stays right-skewed.
- **The marginal-CFR level is a reported-series phenomenon**, driven by the degree of post-mortem ascertainment, the lag between confirmation and death, the pace of outcome reporting and the provincial mix — not by an inference about true lethality. I forecast reported counts only.
- All provinces continue to be counted inside the national total as at the anchor; **five or six of the eight affected provinces notified zero confirmations on every day of the anchor week** and are carried at ≈2/week in aggregate plus Haut-Uélé at 3–4.
- Control and follow-up re-samplings continue to be excluded from "new confirmed cases".
- 2026-10-07, 2026-10-08, 2026-12-26 and 2026-12-27 are blank for the confirmed columns in the series; the first two lie outside every window used here, and the last two are handled in §2.
- **Pharmaceutical interventions: a null *measurable* effect on reported counts within the window** (§6.3) — not an assumption that they are absent or ineffective. The North Kivu vaccination effort genuinely scaled up on 23–27 December (704, 243, 0, 834, 598 persons a day; provincial cumulative 10,643 → 14,369 of 14,500 doses received, 130 remaining), which is a real change; but it is too recent, too targeted and now too supply-constrained to be separated from noise in national reported counts inside four weeks. It is the stated reason the North Kivu growth rate decays rather than persisting at the fitted 1.09. I took only head-counts, dose counts and coverage percentages from those records.
- **Non-pharmaceutical effects are supported, mixed in sign, deteriorating at the margin, and already embedded in the observed data** (§6.3). I do not credit or debit any of them a second time.
- The medevacked cases in Europe and the Kenyan and Nigerian importations stay excluded from the DRC series. The one Haut-Uélé case notified at Watsa on 27 December and described as imported from Beni is inside the national total already and is not separately modelled.

## 10. Where the data were too thin for a defensible forecast

- **The 26 December step.** Nothing in the repository explains why the cumulative table advanced 81 cases and 48 deaths against a notified 47 and 34. I offer three readings (§4.2) and can rule none out. Every base level in this forecast depends on how that 34/14 is apportioned between "level" and "one-off", and I split it roughly in half.
- **Whether North Kivu keeps growing.** The reported sequence 169, 227, 255, 253, 270, 287, 319 is seven weeks of growth that has never turned; the notified last step is 0.997. I carry 1.04 decaying to 1.005. With the province at 72% of the national total, **this is the dominant uncertainty of the forecast**: if North Kivu runs at 1.07/week my +4 is about 14% low; if it turns at 0.97 my +4 is about 10% high. σ_r = 0.092 is sized for this.
- **Whether Ituri's decline continues at 0.89/week or flattens.** 227, 199, 185, 171, 170, 133, 118 — four shallow steps, one flat week, then 0.78 and 0.89. I carry base 120 at 0.92 and can defend neither 0.87 nor 0.96 against it.
- **The blank 12-26/12-27 rows.** I reconstruct them from two in-repo channels and use them. The 12-19 precedent is strong evidence the method is right, but if the pipeline's blanking reflects a genuine data problem rather than a parser mis-map, my +1 row is both wrong and too narrow (§9).
- **Holiday reporting over New Year.** No precedent in this outbreak's record and no announcement in the sitreps. σ_hol = 0.040 at +1 with ρ = −0.5 against a reduced +2 is a judgement, not a measurement.
- **How much of the CFR level is permanent.** Four weeks at 62.7%, 58.9%, 57.4%, 60.9% (pooled 60.0%) against five earlier weeks at 48.6–54.4% (pooled ≈51.7%). I carry 58.7% drifting to 57.0%. If it reverts to ≈55% my +4 deaths are ≈4% high; if it holds at 60% they are ≈5% low.
- **The treatment-centre death component.** 109, 86, 98 over three weeks against a living pool of 295, 269, 256. I carry 97/week declining 3%/week and cannot tell from the repository whether the 20-per-day prints of 25–26 December are a new level or outcome-reporting timing.
- **Haut-Uélé and the periphery.** Haut-Uélé 27, 30, ~15, 11, 6, 4 over six weeks; Tshopo jumped from 0 to 4 in the anchor week. I carry 4→3 and 2/week respectively; guesses within a factor of two, together worth ≈1.5% of the national total. A re-ignition anywhere would sit in the upper tail, not the median.
- **The isolation column** (§4.10). Unresolved since the 11-23 break, and the 229 of 26 December is a coverage artefact; I forecast nothing from it.
- **National care-capacity data are seven weeks stale.** No *national* bed figure after 7 November exists in the repo; I have current North Kivu, Ituri and Haut-Uélé occupancy only.
- **No independent cross-check exists after 17 November.** The newest WHO AFRO file is 2026-11-15 and the newest Africa CDC sitrep 2026-11-17. Everything in the last six weeks rests on INSP alone.
- **Whether the Ituri death harmonisation returns.** Still the largest single discrete risk. I chose p = 0.02 over four weeks and a size of 280. I can defend the order of magnitude and not the number.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With ≈35–38% of confirmations arriving post-mortem and national contact follow-up down to 71.2% (65% in North Kivu) against a 95% threshold, reported counts remain a lower bound on infections, and the reported CFR (50.48% cumulative; 64.3% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 9 days** 2026-12-26 … 2027-01-03 (`days_from_anchor` = 9); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 16 / 23 / 30).
- Cumulative quantiles ≥ anchor (14,001 cases, 7,066 deaths) at every quantile and horizon — the minima are 14,471 and 7,325 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 14,471 ≤ 14,771 ≤ 15,018 ≤ 15,218; cases lo10 14,557 ≤ 14,968 ≤ 15,369 ≤ 15,760; cases median 14,565 ≤ 14,986 ≤ 15,403 ≤ 15,814; cases hi80 14,667 ≤ 15,218 ≤ 15,846 ≤ 16,552; cases hi90 14,731 ≤ 15,358 ≤ 16,106 ≤ 16,980; deaths lo90 7,325 ≤ 7,492 ≤ 7,631 ≤ 7,743; deaths median 7,388 ≤ 7,633 ≤ 7,873 ≤ 8,108; deaths hi90 7,502 ≤ 7,882 ≤ 8,327 ≤ 8,852).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 14,001+470 = 14,471 … 14,001+730 = 14,731; deaths 7,066+259 = 7,325 … 7,066+436 = 7,502.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly and the schema of `forecasts/numbers/2026-12-22.csv`; `country` = DRC on every row; `forecast_date` = 2026-12-29 and `anchor_date` = 2026-12-25 on every row.
- No file from a previous round was overwritten: `forecasts/numbers/2026-12-29.csv` and `reasoning/2026-12-29_numbers-forecast.md` are new paths. No other file in the repository was touched.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or one of the `data/*-summaries/` records listed in §1, each of which was read this run. All arithmetic in §3–§7 was done by hand and is shown; no script was written or run.
