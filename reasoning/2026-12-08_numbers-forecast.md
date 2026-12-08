# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-12-08 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-12-08T00:00Z — only material already committed in this repository at that moment
**Output CSV:** `forecasts/numbers/2026-12-08.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — the case curve did what I said; the death-to-case ratio did not.** Last round I set the case level at 470/week with a −1.5%/week drift and the marginal CFR at ≈52.1%. Six of the seven days of that +1 window are now published (11-30 … 12-05) and they printed **392 confirmed cases** against a pro-rata median of 397.7 (**−1.4%**, essentially exact) but **250 confirmed deaths** against a pro-rata 207.4 (**+20.5%**). The realised six-day marginal CFR is **250/392 = 63.8%**, against a seven-week pooled 53.6% and my forecast 52.1%. The rise is broad, not local: Ituri's weekly marginal went 48.1% → 58.1% and North Kivu's 59.2% → 68.0%, community post-mortem confirmations rose from 32.4% to 39.1% of all confirmations, treatment-centre deaths rose 12.14 → 14.86/day, and the printed cumulative CFR climbed 49.2% → 49.6% on five consecutive reporting days after drifting only +0.065 points/week before. Recoveries rose even faster (+47%), which tells me part of this is an **outcome-reporting acceleration** rather than pure epidemiology — so I carry roughly two-thirds of the jump, not all of it: marginal CFR **60.0% → 58.5%** across the window. On cases I cut the base level from 470 to **445/week**, which is *inside* the current backward-estimator range (436–457) rather than above it, and keep a gentle **−2.2%/week** drift supported by a 7-week log-linear fit (−1.7%/week) and the 14/21/28-day block steps (0.984 / 0.979 / 0.988). The decisive provincial change this round is that **North Kivu's rise has stopped** (169 → 227 → 255 → 253) while **Ituri keeps falling** (227 → 199 → 185 → 171). σ_CFR is widened sharply, 0.055 → **0.095**, because a ten-point ratio move in one week is exactly the quantity I cannot pin down.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-12-05** (last row `DRC,2026-12-05,12758,6332,3596,,,1019,`). **Every day 11-30 … 12-05 has a row**; no gap anywhere since 2026-11-03 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds all four live columns with `latest_date: 2026-12-05` (cases **12,758**, deaths **6,332**, recovered 3,596, isolation 1,019); the `insp_fallback` block names **SitRep N°205** (`insp.cd/sitrep-n205-mve-bdbv-05-12-2026/`) for 2026-12-05. `github_parser_conflicts` records **no new conflict after 2026-11-06**; the 2026-10-30 entry still shows github 5,058 retained over parser 5,372 (the withdrawn Ituri harmonisation) |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP reports for reporting days **2026-12-01 … 2026-12-05**, all screened **2026-12-08**. The newest non-INSP item in the whole file is **AfricaCDC 2026-11-17**; newest WHO AFRO **2026-11-15**. Both are now three weeks older than the anchor |
| `data/spread-summaries/spread_summary.json` | National INSP narrative for SitReps **N°199–N°205** (daily national new cases and deaths, the community/treatment-centre death split, the provincial split, samples analysed and positivity); the Ituri provincial record (daily new cases, health-zone split, daily deaths, cumulative); the North Kivu provincial record (same); the Haut-Uélé record |
| `data/npi-summaries/npi_summary.json` (national laboratory record) | **Daily national sample volume and positivity for 30 November – 5 December 2026**: 514/60, 543/58, 567/66, 491/67, 631/51, 443/90. Aggregate throughput and positivity only |
| `data/pharma-summaries/pharma_summary.json` (treatment- and isolation-capacity record) | Population-level care-capacity head-counts only: national bed capacity and occupancy at **1 November** (918 of 1,828 beds, 50.2%, 86 facilities) and **7 November 2026** (890 of 1,792 beds, 49.7%, 90 facilities), North Kivu's dedicated beds close to saturation with a substantial share of patients managed outside dedicated centres. **No bed figure newer than 7 November exists in the repo** — four weeks stale |
| `forecasts/numbers/2026-12-01.csv`, `reasoning/2026-12-01_numbers-forecast.md` | My previous round, used as a prior and scored in §8. **No `prior_forecasts/` mount this session**; the prior is in-repo |

Latest authoritative report in repo: **INSP SitRep N°205, reporting day 2026-12-05**. No independent cross-check exists after 2026-11-17.

**Files and records I did not read this run, and the consequence.** The four `*-summaries` JSON files hold dozens of sub-national and thematic records of 30k–70k tokens each. I read the national INSP record, the Ituri, North Kivu and Haut-Uélé provincial records, the national laboratory record and the national bed-capacity record, and no others. Every provincial figure below is therefore derived by hand from those records, and no health-zone-level number is forecast. I deliberately did **not** open the records whose `location` fields describe treatment-centre-based clinical programmes (e.g. free-of-charge care in named Ituri health zones, the Ituri/Beni programme, the Bunia blood-service record), because such records mix population-level context with clinical and protocol material and safe separation is not reliable from the outside.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples analysed and the resulting positivity percentages, bed counts and occupancy rates, and reporting-completeness percentages. Where `npi_summary.json` and `pharma_summary.json` mix those aggregates with laboratory, sampling, diagnostic, pathogen-handling, clinical-care, dosing or study-design material, I used only the aggregate throughput, positivity and occupancy figures and ignored the rest; I did not retrieve, restate, transform, store or reconstruct any protocol-like implementation detail, and I did not use memory, analogy or background knowledge to fill any such detail in. Where safe separation was not possible, I left the record unread.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-October = 31+28+31+30+31+30+31+31+30+31 = **304**; to end-November = **334**.
- 2026-12-05 → day-of-year 334+5 = 339; (339−1) mod 7 = 338 mod 7; 7×48 = 336, so 338−336 = **2**; Thu+2 = **Saturday**.
- 2026-12-08 → day 342; 341 − 336 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).
- 2026-12-13 → day 347; 346 − 343 (7×49) = 3 → **Sunday** ✓. 12-20 → day 354; 353 − 350 = 3 → Sunday ✓. 12-27 → day 361; 360 − 357 = 3 → Sunday ✓. 2027-01-03 = 12-27 + 7 → **Sunday** ✓.

The first four Sundays strictly after 2026-12-08 are therefore **2026-12-13, 2026-12-20, 2026-12-27 and 2027-01-03**, as the contract states.

**Anchor.** `anchor_date` = **2026-12-05** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **12,758 confirmed cases** and **6,332 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-12-05,12758,6332,3596,,,1019,`; the metadata `github` blocks (`latest_date 2026-12-05`, `latest_value` 12758 / 6332 / 3596 / 1019) plus the `insp_fallback` pointer to SitRep N°205; and the N°205 narrative in `spread_summary.json` — *"N°205 for the reporting day of 5 December 2026 records 90 new confirmed cases and 43 confirmed deaths (30 community deaths and 13 deaths in treatment centres) in four provinces — Ituri (43), Nord-Kivu (42), Haut-Uélé (4) and Tshopo (1) — … for cumulative national totals of 12,758 confirmed cases and 6,332 confirmed deaths"*, with *"of 443 samples analysed, 90 (20.3%) were positive"*. Reported cumulative CFR 6,332/12,758 = **49.631%**, matching INSP's printed 49.6% ✓. Provincial split 43+42+4+1 = **90** ✓; death split 30+13 = **43** ✓.

**Horizons.** The anchor is a **Saturday**, so the +1 window is an **8-day bridge**.

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-12-13 | **8** | the 8 days 12-06 … 12-13 |
| +2 | 2026-12-20 | 15 | the 7 days 12-14 … 12-20 |
| +3 | 2026-12-27 | 22 | the 7 days 12-21 … 12-27 |
| +4 | 2027-01-03 | 29 | the 7 days 12-28 … 2027-01-03 |

Count check on the bridge: 12-06, 07, 08, 09, 10, 11, 12, 13 = **8 days** ✓. December has 31 days, so 12-05 → 2027-01-03 is (31−5) + 3 = **29 days** ✓. `cumulative` = the reported cumulative count on `horizon_date`.

**No day-of-week adjustment**, as in every previous round. The last three Saturdays printed 59 (11-21), 64 (11-28) and 90 (12-05) against trailing-week means of 63.6, 71.0 and 62.9 — ratios 0.93, 0.90, 1.43. There is no stable weekday pattern; 12-05 is treated as a two-day processing artefact (§4.2), not a weekday effect. Weekly totals are built as rolling seven-day sums and need no weekday weight. The +1 window is scaled 8/7, not weekday-weighted.

## 3. Pipeline closure — a fourth consecutive complete week, reconciling exactly

The INSP narrative gives national new confirmed cases and deaths for **every** reporting day 11-30 → 12-05. Combined with the CSV cumulatives and the laboratory positives:

| day | SitRep | new cases (provincial split) | cum. cases (CSV) | implied daily | lab samples / positives (printed %) | new deaths (community + CTE) | cum. deaths (CSV) | implied daily |
|---|---|---|---|---|---|---|---|---|
| 11-29 (Sun) | N°199 | 48 (Ituri 16, NK 31, Tshopo 1) | 12,366 | — | 419 / 48 (11.4%) | 26 (14+12) | 6,082 | — |
| 11-30 (Mon) | N°200 | 60 (Ituri 28, NK 30, HU 2) | 12,426 | **60** ✓ | 514 / 60 (12.4%) | 40 (26+14) | 6,122 | **40** ✓ |
| 12-01 (Tue) | N°201 | 58 (Ituri 27, NK 30, HU 1) | 12,484 | **58** ✓ | 543 / 58 (10.7%) | 40 (25+15) | 6,162 | **40** ✓ |
| 12-02 (Wed) | N°202 | 66 (Ituri 21, NK 42, HU 3) | 12,550 | **66** ✓ | 567 / 66 (11.6%) | 47 (27+20) | 6,209 | **47** ✓ |
| 12-03 (Thu) | N°203 | 67 (Ituri 21, NK 45, HU 1) | 12,617 | **67** ✓ | 491 / 67 (13.6%) | 49 (30+19) | 6,258 | **49** ✓ |
| 12-04 (Fri) | N°204 | 51 (Ituri 15, NK 33, HU 3) | 12,668 | **51** ✓ | 631 / 51 (8.1%) | 31 (20+11) | 6,289 | **31** ✓ |
| 12-05 (Sat) | N°205 | 90 (Ituri 43, NK 42, HU 4, Tshopo 1) | 12,758 | **90** ✓ | 443 / 90 (20.3%) | 43 (30+13) | 6,332 | **43** ✓ |

Checks, all by hand:
- **Provincial splits sum to the national figure every day:** 28+30+2 = 60; 27+30+1 = 58; 21+42+3 = 66; 21+45+1 = 67; 15+33+3 = 51; 43+42+4+1 = 90 ✓.
- **Six-day case total (series):** 12,758 − 12,366 = **392**. Narrative sum: 60+58 = 118; +66 = 184; +67 = 251; +51 = 302; +90 = **392** ✓ — exact.
- **Six-day death total (series):** 6,332 − 6,082 = **250**. Narrative sum: 40+40 = 80; +47 = 127; +49 = 176; +31 = 207; +43 = **250** ✓ — exact. **Second consecutive gap-free, exactly reconciling window.**
- **Laboratory cross-check.** The daily positive counts equal the daily new confirmed cases on all six days. The *printed percentages* now reconcile with their own denominators on five of six days (58/543 = 10.68% vs 10.7%; 66/567 = 11.64% vs 11.6%; 67/491 = 13.65% vs 13.6%; 51/631 = 8.08% vs 8.1%; 90/443 = 20.32% vs 20.3%); only 11-30 does not (60/514 = 11.67% against a printed 12.4%). That is a marked improvement on last week's four-of-nine failure rate. **I use the counts, which reconcile exactly with the series, and the sample volumes only in aggregate.**
- **Six-day sample total:** 514+543 = 1,057; +567 = 1,624; +491 = 2,115; +631 = 2,746; +443 = **3,189**, i.e. **531.5/day**, against 3,669 over seven days = 524.1/day the previous week. Aggregate positivity 392/3,189 = **12.29%**, against 480/3,669 = 13.08%.
- **Trailing-7 at the anchor:** cases 12,758 − 12,318 (11-28) = **440**; deaths 6,332 − 6,056 = **276**.
- **Cumulative CFR** 6,332/12,758 = **49.63%**, up from 49.18% at 11-29 — **+0.45 points in six days = +0.52 points/week**, against +0.065 points/week over the preceding nine days. The printed INSP CFR confirms the climb day by day: 49.2, 49.3, 49.4, 49.5, 49.6, 49.6.
- **Resolved outcomes.** Recovered cases 3,421 (11-29) → 3,596 (12-05) = **+175 in six days (29.2/day)**, against 3,421 − 3,282 (11-22) = 139 over seven days (19.9/day) the week before — a **+47%** jump. Active (cases − deaths − recoveries) 12,366 − 6,082 − 3,421 = 2,863 at 11-29 and 12,758 − 6,332 − 3,596 = **2,830** at 12-05.

## 4. Reporting artefacts identified and how they were handled

**4.1 The death-to-case ratio jumped ten points in one week — the central finding of this round, and I treat it as two-thirds real.** Rolling marginal CFRs at the anchor: trailing-7 **276/440 = 62.73%**; trailing-14 **500/872 = 57.34%**; trailing-21 **739/1,326 = 55.73%**; trailing-28 **978/1,768 = 55.32%**. Saturday-aligned weekly marginals, going back: 280/509 = 55.0% (to 10-24), 262/503 = 52.1% (10-31), 220/453 = 48.6% (11-07), 245/456 = 53.7% (11-14), 242/445 = 54.4% (11-21), 246/497 = 49.5% (11-28), **276/440 = 62.7% (12-05)**. Pooled over the seven weeks: 1,771/3,303 = **53.62%**. The last week is **9.1 points above** the pooled value and **7.7 points above** the previous maximum.

It is not a single-province artefact. Using the provincial records (§5.3):
- **Ituri** week 11-22…11-28: deaths 3,895 − 3,815 = 80 on cases 8,249 − 8,080 = 169 → **47.3%**; week 11-29…12-05: deaths 3,994 − 3,895 = 99 on cases 8,420 − 8,249 = 171 → **57.9%**.
- **North Kivu** week 11-22…11-28: deaths 1,874 − 1,729 = 145 on cases 3,340 − 3,087 = 253 → **57.3%**; week 11-29…12-05: deaths 2,042 − 1,874 = 168 on cases 3,593 − 3,340 = 253 → **66.4%**.

Both provinces rose by about ten points on an essentially unchanged case base. A compositional explanation fails: holding the earlier provincial ratios and applying the new provincial weights gives 0.395×48.1 + 0.566×59.2 ≈ **52.5%**, i.e. composition explains well under one point of the nine.

Nor is it a death-only phenomenon. Both components of the death count rose by about the same proportion:
- community post-mortem confirmations 161/week (11-22…11-28) → 172/week (11-29…12-05), i.e. 23.0 → 24.6/day (**+7%**); measured over the six published days 11-30…12-05 it is 158/6 = **26.3/day** against 22.4/day in the previous Sunday week (**+17%**);
- treatment-centre deaths 85/week → 104/week, i.e. 12.14 → **14.86/day (+22%)**.

And **recoveries rose 47% at the same time**. Deaths + recoveries resolved per day went (250+139)/7 = 55.6 in the week to 11-29 to (250+175)/6 = **70.8** in the six days to 12-05, while new confirmations fell from 68.6 to 65.3/day. The resolved-outcome CFR actually *fell*, from 6,082/9,503 = 64.00% to 6,332/9,928 = **63.78%**. **That pattern — deaths up, recoveries up more, resolved-outcome mix slightly better — is the signature of an outcome-reporting acceleration, not of a mortality surge.**

Against that: the post-mortem share of *confirmations* rose from 161/497 = **32.4%** to 172/440 = **39.1%**, so living detection fell from 336/week (48.0/day) to 268/week (38.3/day), −20%. A shrinking live-detection channel raises the reported marginal CFR *structurally* and does not revert on its own.

**Handling: I carry about two-thirds of the jump and let the rest revert.** My marginal path is 60.0%, 59.6%, 59.0%, 58.5% — above every pooled window except the trailing-7, below the realised 62.7%, and well above the seven-week pooled 53.6%. The remaining uncertainty is put in σ_CFR, which I more than quadruple in variance (0.055 → 0.095); the +1 90% interval on the marginal is roughly **50.5%–71.3%**, covering both full reversion to the pooled level and persistence at the North Kivu rate.

**4.2 The 12-04/12-05 pair is a one-day processing shift, not a new level.** 12-04 analysed **631 samples** (the highest volume of the week) for only **51** positives (8.1%); 12-05 analysed **443** (the lowest) for **90** (20.3%). Taken together the pair is 1,074 samples and 141 positives = **13.1% over 70.5 cases/day**, entirely ordinary. Inside Ituri the same signature appears: 15 cases on 12-04, then 43 on 12-05 of which **Mangala 14** (a zone that contributed nothing on the four preceding days). I therefore do not read 12-05's 90 as a level change, and I set the case base below the raw six-day rate (§5.4).

**4.3 North Kivu's rise has stopped.** Weekly North Kivu confirmations, summed by hand from the provincial cumulative series: 169 (to 11-15), 227 (to 11-22), 255 (to 11-29), and **253** for the Saturday week 11-29…12-05 (3,593 − 3,340). Step ratios 1.343, 1.123, **0.992**. The six-day total 11-30…12-05 is 222, a 7-day-equivalent of 259. So the province has **plateaued at ~255/week** after two weeks of sharp growth. This removes the main upside driver of last round's scenario mixture. I carry North Kivu **flat** at +1/+2 and gently declining thereafter — not declining from the start, because one flat week is not evidence of a turn either.

**4.4 Ituri's decline is intact and has if anything steepened.** Ituri weekly: 227 (to 11-15), 199 (to 11-22), 185 (to 11-29), **171** (Saturday week to 12-05, = 8,420 − 8,249). Step ratios 0.877, 0.930, 0.924; three-step geometric (171/227)^(1/3) = e^(ln 0.753304 / 3) = e^(−0.283337/3) = e^(−0.094446) = **0.9099/week**. Ituri's share of national confirmations is now 171/440 = **38.9%**.

**4.5 Haut-Uélé has fallen and Tshopo is near zero.** Haut-Uélé daily 11-30…12-05: 2, 1, 3, 1, 3, 4 = **14 over six days** (7-day equivalent 16.3), against 30 in the week to 11-29 and 27 to 11-22. Tshopo contributed **1** confirmation in the whole six days. The remaining provinces contributed **0**. (The Haut-Uélé provincial record in `spread_summary.json` has non-consecutive entries and a cumulative step of +42 between two of them that is not reflected in any national daily total; I therefore use the national narrative's provincial splits for Haut-Uélé and ignore that record's cumulative series. I note the disagreement rather than reconciling it.)

**4.6 The withdrawn Ituri death harmonisation is now thirty-six reporting days old and has not returned.** The 29 October exercise (printed Ituri death step 3,436 → 3,750) was reversed within 24 hours; the consolidated feed resolved 2026-10-30 to **5,058** (github retained over parser 5,372) and `github_parser_conflicts` records **no new conflict after 2026-11-06** — twenty-nine further clean reporting days. **I cut the probability of a ≈+280 national death step inside the window from 0.04 to 0.03** (§7.3), keeping it non-zero because such reconciliations have recurred repeatedly across this outbreak.

**4.7 Geographic footprint.** The national record's affected-health-zone counts in this repository top out at **67 of 178**; I could find no statement of a newly affected zone inside 11-30 … 12-05, and the North Kivu zone list for those days (Beni, Oicha, Mutwanga, Musienene, Kyondo, Lubero, Katwa, Mabalako, Masereka, Biena, Butembo, Kalunguta, Vuhovi) contains no new name relative to the preceding week. (Last round I wrote "68 → 69 of 178"; re-searching the repository this run I cannot reproduce that figure, so I do not use it and I flag the discrepancy.) **No footprint expansion is credited in the median.**

**4.8 The isolation column.** `national_suspected_cases_in_isolation` reads 1,194 (11-29), 1,197, 1,244, 1,194, 1,117, 1,074, **1,019** (12-05) — a steady ~15% decline over six days, following the unexplained 45% step down on 11-23 (2,124 → 1,161). I still cannot tell from the repository whether the November break was a definitional change or a clean-up, and I forecast nothing from this column. The recent decline is at least directionally consistent with falling live detection (§4.1) but I do not use it.

**4.9 Right-truncation and the 8-day bridge.** The anchor's *cumulative* value is not provisional — the INSP series is a reported cumulative and is not revised except by harmonisation. But the anchor falls on a Saturday, so the +1 window is 8 days rather than 7; a single missing report day inside it (INSP has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov, none since) would be absorbed by the next cumulative but could land outside the window. That risk is carried as a small extra variance term at +1 only (§7.1), not in the median.

## 5. Case dynamics (arithmetic)

### 5.1 Saturday-aligned weekly totals — the anchor is a Saturday, so weeks align cleanly

Weekly new confirmed cases, cum(d) − cum(d−7), from the CSV:

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 10-24 | 9,964 | 9,964 − 9,455 = 509 | — |
| 10-31 | 10,467 | 503 | 0.988 |
| 11-07 | 10,920 | 453 | 0.901 |
| 11-14 | 11,376 | 456 | 1.007 |
| 11-21 | 11,821 | 445 | 0.976 |
| 11-28 | 12,318 | 497 | 1.117 |
| 12-05 | **12,758** | **440** | **0.885** |

Sum of the seven: 509+503 = 1,012; +453 = 1,465; +456 = 1,921; +445 = 2,366; +497 = 2,863; +440 = **3,303**; mean **471.9**; last four mean 1,838/4 = **459.5**.

Block estimators at the anchor, as weekly rates:
- trailing-7 = **440**
- trailing-14: (12,758 − 11,886)/2 = 872/2 = **436.0**
- trailing-21: (12,758 − 11,432)/3 = 1,326/3 = **442.0**
- trailing-28: (12,758 − 10,990)/4 = 1,768/4 = **442.0**
- trailing-35: (12,758 − 10,532)/5 = 2,226/5 = **445.2**
- trailing-42: (12,758 − 10,060)/6 = 2,698/6 = **449.7**
- six published days ×7/6: 392 × 7/6 = **457.3**

Daily counts, 11-30 → 12-05: 60, 58, 66, 67, 51, 90. Last 6 = 392/6 = **65.33/day**; last 7 (incl. 11-29) = 440/7 = **62.86/day**; last 14 = 872/14 = **62.29/day**; last 28 = 1,768/28 = **63.14/day**. Last 3 = 208/3 = 69.33/day; last 4 = 274/4 = 68.50/day.

**The level is remarkably stable: every block estimator from 7 to 42 days lies in 436–450.**

### 5.2 Top-down rate estimators (all by hand)

**Log-linear fit to the seven Saturday weeks** (509, 503, 453, 456, 445, 497, 440; x = 0…6). Natural logs, built from ln 500 = 6.214608, ln 450 = 6.109247, ln 440 = ln 44 + ln 10 = 3.784189 + 2.302585 = 6.086774:
6.232447, 6.220590, 6.115893, 6.122493, 6.098075, 6.208590, 6.086775. Sum = **43.084863**, mean **6.154980**. x̄ = 3; Sxx = 9+4+1+0+1+4+9 = **28**.
Deviations: +0.077467, +0.065610, −0.039087, −0.032487, −0.056905, +0.053610, −0.068205 (sum ≈ 0 ✓).
Sxy = (−3)(0.077467) + (−2)(0.065610) + (−1)(−0.039087) + 0 + (1)(−0.056905) + (2)(0.053610) + (3)(−0.068205)
= −0.232401 − 0.131220 + 0.039087 − 0.056905 + 0.107220 − 0.204615 = **−0.478834**.
slope = −0.478834/28 = **−0.0171012/week** → r = e^−0.0171012 = **0.98304/week**.
Fitted level at x = 6 = e^(6.154980 − 0.0171012×3) = e^(6.103676) = 450 × e^(−0.005571) = **447.5**.
Residuals: +0.026163, +0.031408, −0.056188, −0.032487, −0.039804, +0.087812, −0.016901 (sum ≈ 0 ✓); Σ² = 0.000685+0.000986+0.003157+0.001055+0.001584+0.007711+0.000286 = **0.015464** on 5 df → s = √0.0030928 = **0.0556** in logs, i.e. a **5.6% weekly residual sd** (up from 4.4% on last round's Sunday-aligned eight weeks, chiefly because of the 497 week).

**Block-on-block steps.**
- 14 d/14 d: 872 (11-22…12-05) vs 901 (11-08…11-21 = 11,821 − 10,920) → (872/901)^½ = e^(ln 0.967814 / 2) = e^(−0.032718/2) = e^−0.016359 = **0.98377/week**.
- 21 d/21 d: 1,326 (11-15…12-05) vs 1,412 (10-25…11-14 = 11,376 − 9,964) → (1,326/1,412)^⅓ = e^(−0.062837/3) = e^−0.020946 = **0.97927/week**.
- 28 d/28 d: 1,768 (11-08…12-05) vs 1,854 (10-12…11-07 = 10,920 − 9,066) → (1,768/1,854)^¼ = e^(−0.047504/4) = e^−0.011876 = **0.98819/week**.
- Last single step 440/497 = 0.885; two-step (440/445)^½ = **0.99437**; three-step (440/456)^⅓ = e^(−0.035718/3) = **0.98817**.

**Independent estimate.** The newest WHO AFRO file in the repo carries data only to **15 November** and the newest Africa CDC sitrep to **17 November**; both are three weeks older than the anchor and I use neither to set the rate. The WHO AFRO week-46 figures (442 confirmed cases, 239 confirmed deaths for 9–15 Nov) matched the series exactly at the time, which is the last external validation available.

The estimators cluster tightly at **r ≈ 0.979–0.988**, with the seven-week fit at **0.9830**. There is no credible estimator above 1.00 and none below 0.979 except the single noisy last step.

### 5.3 Provincial decomposition — Ituri falling, North Kivu plateaued

Provincial cumulatives read off the provincial records in `spread_summary.json` (daily, consecutive, 2026-11-17 … 2026-12-05 for both Ituri and North Kivu; the mapping is verified by differencing against the national daily provincial splits for 11-21 … 12-05, which match on every day):

| province | week to 11-15 | week to 11-22 | week to 11-29 | **week to 12-05 (Sat)** | step ratios |
|---|---|---|---|---|---|
| **Ituri** (cum. 8,080 → 8,249 → 8,420) | 227 | 199 | 185 | **171** | 0.877, 0.930, 0.924 → geo **0.9099/wk** |
| **North Kivu** (cum. 3,087 → 3,340 → 3,593) | 169 | 227 | 255 | **253** | 1.343, 1.123, **0.992** |
| **Haut-Uélé** | 35 | 27 | 30 | **16** (14 in 6 d ×7/6) | falling |
| **Tshopo** | 10 | 1 | 10 | **~1** | erratic |
| **national** | 442 | 454 | 480 | **440** | fit 0.9830/wk |

Arithmetic check on the anchor week: Ituri 171 + North Kivu 253 + Haut-Uélé 15 + Tshopo 1 = **440** = the series' trailing-7 ✓ (Haut-Uélé over 11-29…12-05 is 0+2+1+3+1+3+4 = 14, Tshopo 0+0+0+0+0+0+1 = 1; 171+253+14+1 = 439, one short of 440, the residual sitting in the rounding of the Haut-Uélé/Tshopo splits on 11-29 — a one-case discrepancy I note and do not reconcile).

- **North Kivu is now 253/440 = 57.5% of national confirmations** and **168/276 = 60.9% of national deaths**. Its cumulative CFR is 2,042/3,593 = **56.8%** against Ituri's 3,994/8,420 = **47.4%**.
- **Ituri's six-week decline is the most reliable trend in the data** and has not stalled since 11-15.
- The two provinces now move in opposite directions with nearly equal weight, which is exactly why the national curve is flat-to-gently-falling and why σ_r stays wide.

### 5.4 Forward build and chosen central path

**Base level L.** Candidates at the anchor: trailing-7 = 440; trailing-14 = 436.0; trailing-21 = 442.0; trailing-28 = 442.0; trailing-35 = 445.2; trailing-42 = 449.7; seven-week fitted endpoint = 447.5; six-day rate ×7/6 = 457.3.

I carry **L = 445/week (63.57/day)** — essentially the trailing-35 and the fitted endpoint, 1.1% above the trailing-7, 2.1% above the trailing-14, and 2.7% **below** the six-day rate. I sit below the six-day rate because of the 12-04/12-05 processing shift (§4.2); I sit above the trailing-14 because that window contains the low 11-29 Sunday. **L is inside the range of every backward block estimator**, which is the standing rule I adopted after the 11-24 failure.

I again do **not** use a within-week daily log-linear fit as a level estimator; it was retired last round after producing 346/week and 425/week and being badly wrong both times.

**Weekly factor.** The estimator consensus is 0.979–0.988 (fit 0.9830). The provincial build (below) implies slightly steeper. I carry a **sustained weekly factor of 0.978**, i.e. −2.2%/week, marginally steeper than the fit and essentially equal to the 21-day block step (0.9793) — the slowest-but-one of the backward estimators. I do **not** go steeper, because the only steep estimator available is the single noisy last step (0.885) and because North Kivu is flat rather than falling.

**Top-down path.** Daily rate λ(t) = λ₀ g^t with λ₀ = **63.4/day** (L = 445/week, trimmed marginally for the 12-05 batch) and g = 0.978^(1/7) = e^(ln 0.978 / 7) = e^(−0.022245/7) = e^(−0.0031779) = **0.996827/day**. Window centres measured from the anchor: +1 at **4.5 d**, +2 at **12 d** (12-14…12-20, centre 12-17), +3 at **19 d**, +4 at **26 d**.
- +1: 63.4 × e^(−0.0031779 × 4.5) = 63.4 × e^(−0.014301) = 63.4 × 0.985801 = 62.50/day → **× 8 days = 500.0**
- +2: 63.4 × e^(−0.038135) = 63.4 × 0.962583 = 61.03/day → × 7 = **427.2**
- +3: 63.4 × e^(−0.060380) = 63.4 × 0.941407 = 59.68/day → × 7 = **417.8**
- +4: 63.4 × e^(−0.082625) = 63.4 × 0.920697 = 58.37/day → × 7 = **408.6**

**Provincial build (bottom-up)**, as 7-day rates for the four successive weeks after the anchor:
- **Ituri** base **175** (between the measured Saturday week 171 and the six-day equivalent 180.8) at r = 0.94, 0.94, 0.95, 0.95 → 164.5, 154.6, 146.9, 139.6. I carry 0.94 rather than the measured 0.9099 because a six-week decline that steep has stalled once before (220 → 227 in early November) and because declines usually flatten as they approach a floor.
- **North Kivu** base **255** (Saturday week 253, six-day equivalent 259) at r = 1.00, 1.00, 0.99, 0.98 → 255.0, 255.0, 252.5, 247.4. Flat first, because one flat week is not a turn; gently declining later, because a province cannot hold a plateau indefinitely while its neighbour falls 6%/week and the national footprint is not expanding.
- **Haut-Uélé** 16 → **16, 15, 15, 14** (falling; the province has had only a small share of its laboratories operating for weeks, which caps detection as much as transmission).
- **Tshopo + Nord-Ubangi + Bas-Uélé + Sud-Ubangi + Sud-Kivu together** → **3, 3, 3, 3** (one confirmation in the whole six-day window; Tshopo has oscillated 10, 1, 10, ~1).

Build weekly totals: 164.5+255.0+16+3 = **438.5**; 154.6+255.0+15+3 = **427.6**; 146.9+252.5+15+3 = **417.4**; 139.6+247.4+14+3 = **404.0**. Mapped to the horizons (the +1 window is a week plus one day; +2…+4 are shifted one day later than the build weeks): +1 = 438.5 × 8/7 = **501.1**; +2 ≈ **426**; +3 ≈ **416**; +4 ≈ **403**.

**Blend** (simple average of the two routes): (500.0+501.1)/2 = 500.6 → **500**; (427.2+426)/2 = 426.6 → **428** (rounded up to the top-down value, which is the better-identified of the two at short range); (417.8+416)/2 = 416.9 → **419**; (408.6+403)/2 = 405.8 → **410**.

**Median new cases: +1 = 500, +2 = 428, +3 = 419, +4 = 410.**
**Median cumulative cases: 12,758 → 13,258 → 13,686 → 14,105 → 14,515.**

Cross-checks:
- Per-day at +1: 500/8 = **62.50/day**, against the anchor trailing-7 of 62.86/day (**99.4%**), the trailing-14 of 62.29/day (**100.3%**) and the six-day rate of 65.33/day (**95.7%**). The +1 median is persistence of the trailing-14 daily rate ✓.
- Implied weekly factors between consecutive 7-day windows: (428/7)/(500/8) = 61.14/62.50 = 0.9782; 419/428 = 0.9790; 410/419 = 0.9785. Geometric sustained factor **0.978/week** ✓ matching the construction.
- Total +4 increment 500+428+419+410 = **1,757** over 29 days = **60.59/day = 95.9%** of the anchor's trailing-28 daily rate (63.14) ✓.
- Observed 29-day increment ending 12-05 = 12,758 − 10,878 (11-06) = **1,880**; my forward 29 days is 1,757, i.e. **−6.5%**, which is what −2.2%/week over a window whose centre moves four weeks forward should produce ✓.
- Sanity bracket over the four horizons: flat at 440/week (with an 8-day +1) = 503+440+440+440 = 1,823; at the fit factor 0.9830 from 445 = 1,775; at 0.95/week from 445 = 484+403+383+364 = 1,634; at 1.02/week from 445 = 519+463+472+482 = 1,936. My **1,757** sits just below the fit path — a mild downward tilt, not a turn.

## 6. Deaths (arithmetic)

### 6.1 The marginal CFR has stepped up and I carry two-thirds of it

Saturday-aligned weekly confirmed deaths, cum(d) − cum(d−7):

| week ending | cum. deaths | weekly new | marginal CFR vs that week's cases |
|---|---|---|---|
| 10-24 | 4,841 | 4,841 − 4,561 = 280 | 280/509 = 55.0% |
| 10-31 | 5,103 | 262 | 262/503 = 52.1% |
| 11-07 | 5,323 | 220 | 220/453 = 48.6% |
| 11-14 | 5,568 | 245 | 245/456 = 53.7% |
| 11-21 | 5,810 | 242 | 242/445 = 54.4% |
| 11-28 | 6,056 | 246 | 246/497 = 49.5% |
| 12-05 | **6,332** | **276** | **276/440 = 62.7%** |

Seven-week pooled: 1,771/3,303 = **53.62%**. Block rates at the anchor: trailing-7 = **276**; trailing-14 = 500/2 = **250.0**; trailing-21 = 739/3 = **246.3**; trailing-28 = 978/4 = **244.5**; six published days ×7/6 = 250 × 7/6 = **291.7**; last 4 days ×7/4 = 170 × 7/4 = **297.5**; last 3 days ×7/3 = 123 × 7/3 = **287.0**.

Pooled marginal CFRs at the anchor: trailing-7 **62.73%**; trailing-14 **57.34%**; trailing-21 **55.73%**; trailing-28 **55.32%**; cumulative **49.63%**; resolved-outcome 6,332/9,928 = **63.78%**.

Direction-of-bias note: with cases falling about 2%/week, a lagged death component biases the *contemporaneous* ratio upward slightly. The post-mortem component (39.1% of confirmations) is contemporaneous by construction and carries no lag at all; the treatment-centre component lags the living-confirmation pool by roughly one to two weeks, and that pool fell 20% in the anchor week (336 → 268/week), which argues that the treatment-centre contribution should **fall** over the next two windows. That is the main reason my death path declines slightly faster than my case path.

**Population-level care context**, used only as high-level context for a reported-count forecast: the most recent bed figures in the repository are **918 of 1,828 beds occupied nationally (50.2%) across 86 reporting facilities as of 1 November** and **890 of 1,792 (49.7%) across 90 facilities as of 7 November 2026**, with North Kivu's dedicated beds close to saturation and a substantial share of its patients managed outside dedicated centres. These are **four weeks older than the anchor**. I use them only to say that care capacity has been tightest in the province that now carries 57.5% of cases and 60.9% of deaths — consistent with a marginal CFR that is high and not falling. No clinical, treatment, dosing or protocol detail is used or reconstructed.

### 6.2 Chosen death path

Two routes, reconciled rather than one trusted:

- **Level route.** Base **D = 272/week (38.86/day)** — 98.6% of the trailing-7 (276), **93.2%** of the six-day rate (291.7) and 108.8% of the trailing-14 (250). Decaying at **0.975/week**, slightly faster than cases because of the shrinking living-confirmation pool. Daily factor e^(ln 0.975 / 7) = e^(−0.0036169) = 0.996390.
  +1: 38.86 × e^(−0.0036169 × 4.5) = 38.86 × e^(−0.016276) = 38.86 × 0.983856 = 38.23/day × 8 = **305.8**
  +2: 38.86 × e^(−0.043403) = 38.86 × 0.957526 = 37.21 × 7 = **260.5**
  +3: 38.86 × e^(−0.068721) = 38.86 × 0.933587 = 36.28 × 7 = **254.0**
  +4: 38.86 × e^(−0.094039) = 38.86 × 0.910248 = 35.37 × 7 = **247.6**
- **Structural route (post-mortem + treatment-centre decomposition).** At the anchor week, community post-mortem confirmations ran **172/week** (39.1% of the 440 confirmations) and treatment-centre deaths **104/week** (14.86/day); 172 + 104 = **276** = the series' weekly total ✓. Post-mortem deaths are simultaneously new cases and scale contemporaneously with the case forecast; treatment-centre deaths scale with the living-confirmation pool one window earlier.
  Post-mortem share carried at **37.5%, 37%, 36.5%, 36%** — partially reverting from the 39.1% spike toward the 32–35% of the three preceding weeks. pm: 0.375 × 500 = **187.5**; 0.37 × 428 = **158.4**; 0.365 × 419 = **153.0**; 0.36 × 410 = **147.6**.
  Treatment-centre deaths carried at **95/week** then −3%/week, i.e. a partial pass-through of the 20% fall in the living pool (full pass-through would give 104 × 268/336 = 83/week; I use half-elasticity because the 0.31 cte/living ratio rests on a single week-pair). cte: 95 × 8/7 = **108.6**; **92**; **89**; **86**.
  Structural totals: **296.1**, **250.4**, **242.0**, **233.6**.

Blending the two routes 0.5/0.5: (305.8+296.1)/2 = 301.0; (260.5+250.4)/2 = 255.5; (254.0+242.0)/2 = 248.0; (247.6+233.6)/2 = 240.6.

**Median new deaths: 300, 255, 247, 240.**
**Median cumulative deaths: 6,332 → 6,632 → 6,887 → 7,134 → 7,374.**

Cross-checks:
- Implied marginal CFRs: 300/500 = **60.00%**; 255/428 = **59.58%**; 247/419 = **58.95%**; 240/410 = **58.54%** — above the trailing-14 (57.3%) and trailing-21 (55.7%), below the trailing-7 (62.7%) and the resolved-outcome ratio (63.8%), and about two-thirds of the way from the seven-week pooled 53.6% to the realised 62.7% ✓.
- Per-day at +1: 300/8 = **37.50/day**, against the anchor trailing-7 of 39.43/day (**95.1%**), the six-day rate of 41.67/day (**90.0%**) and the trailing-14 of 35.71/day (**105.0%**) ✓.
- Implied sustained weekly death factor: (240/255)^(1/2) between +2 and +4 = e^(ln 0.941176 / 2) = e^(−0.060625/2) = **0.97014**; cases over the same span (410/428)^(1/2) = e^(−0.042976/2) = **0.97874**. Deaths decline ~0.9 points/week faster than cases — the correct ordering given that the treatment-centre component follows a living pool that fell 20% ✓.
- Total +4 death increment 300+255+247+240 = **1,042** on 1,757 cases = **59.31%**, consistent with the chosen marginals ✓.
- Observed 29-day death increment ending 12-05 = 6,332 − 5,302 (11-06) = **1,030**; my forward 29 days is 1,042, i.e. **+1.2%** — deaths roughly flat in absolute terms while cases fall 6.5%, which is the whole content of this round's CFR call.
- Implied cumulative reported CFR: 6,632/13,258 = **50.02%**; 6,887/13,686 = **50.32%**; 7,134/14,105 = **50.58%**; 7,374/14,515 = **50.80%** — drifting up from the anchor's 49.63% by 0.39, 0.30, 0.26, 0.22 points per window. Mechanical check at +1: (60.00 − 49.63) × (500/13,258) = 10.37 × 0.037713 = **0.391 points** ✓. The realised drift over the last six days was +0.52 points/week; my forward drift is ~0.34 points/week at +1, i.e. slightly slower, which is the direct arithmetic consequence of shading the marginal from 63.8% to 60.0% ✓. Every value stays far below the resolved-outcome ratio of 63.78%.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k (+ σ_bridge·β at k = 1), &nbsp;&nbsp; k = 1…4

with m_k the medians of §5.4/§6.2 and independent standard-normal shocks:

- **ξ, σ_L = 0.050** — uncertainty in the *current level* (445/week), shared identically by all four horizons. **Raised slightly from 0.045**, because although the anchor window is gap-free and reconciles exactly on three channels, the 12-04/12-05 swing (51 then 90 confirmations, 631 then 443 samples) makes the terminal level genuinely ambiguous between 440 and 457. A 90% interval of ±1.645 × 0.050 × 1.10 = ±0.090475 in logs is 445 × [0.9135, 1.0947] = **[407, 487]**, which covers every block estimator (436.0, 440, 442.0, 445.2, 447.5, 449.7, 457.3).
- **ε, σ_r = 0.082** — uncertainty in the *sustained weekly growth factor*, compounding with k. **Essentially unchanged from 0.085.** North Kivu's plateau removes some upside, but Ituri's decline rate (0.91 measured, 0.94 carried) and whether North Kivu resumes growth are both unresolved, and the two provinces now have nearly equal weight so the national rate is a difference of two uncertain trends. A 90% interval on r of 0.978 × exp(±1.645 × 0.082 × 1.10) = 0.978 × exp(±0.148379) = 0.978 × [0.862106, 1.159956] = **[0.843, 1.134]**, which brackets every estimator in §5.2 with room on both sides.
- **η_k, σ_obs = 0.078** — independent week-to-week observation noise. **Raised from 0.075** to just above the measured seven-week residual sd of **5.6%**, leaving a 1.4× margin for model error the fit cannot see (batch days, provincial laboratory and transport disruption, non-conformity rates).
- **β, σ_bridge = 0.030 at +1 only** — the +1 window is **8 days**, so a missed or displaced report day moves a larger share of the window than in a clean week. Removed at +2…+4.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error growing with horizon. With σ_L² = 0.002500, σ_r² = 0.006724, σ_obs² = 0.006084, σ_bridge² = 0.000900, the correlation between the +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.002500 + 0.026896)/(0.127310 × 0.340834) = 0.029396/0.043390 ≈ **0.68**, rising to (0.002500 + 12×0.006724)/(0.262869 × 0.340834) = 0.083188/0.089596 ≈ **0.93** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window**. That is deliberately band-widening and it is the right choice: the open question is whether the Ituri-down/North-Kivu-flat balance holds, and if I have it wrong the error persists across all four horizons.

Per-horizon log-sd for `new` (cases), σ_k = √(σ_L² + (k σ_r)² + σ_obs² + σ_bridge²·1{k=1}):
- k=1: √(0.002500 + 0.006724 + 0.006084 + 0.000900) = √0.016208 = **0.127310**
- k=2: √(0.002500 + 0.026896 + 0.006084) = √0.035480 = **0.188361**
- k=3: √(0.002500 + 0.060516 + 0.006084) = √0.069100 = **0.262869**
- k=4: √(0.002500 + 0.107584 + 0.006084) = √0.116168 = **0.340834**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs² + w₁² σ_bridge²):
- +2 (m = 500, 428; Σ = 928; w = 0.538793, 0.461207): Σwk = 1.461207, squared 2.135126; Σw² = 0.503010 → √(0.002500 + 0.014357 + 0.003060 + 0.000261) = √0.020178 = **0.142049**
- +3 (Σ = 1,347; w = 0.371196, 0.317743, 0.311062): Σwk = 1.939868, squared 3.763088; Σw² = 0.335507 → √(0.002500 + 0.025302 + 0.002041 + 0.000124) = √0.029967 = **0.173110**
- +4 (Σ = 1,757; w = 0.284576, 0.243597, 0.238475, 0.233352): Σwk = 2.420603, squared 5.859319; Σw² = 0.251646 → √(0.002500 + 0.039398 + 0.001531 + 0.000073) = √0.043502 = **0.208572**
- +1 is identical to `new`.

Every σ is inflated by **1.10** for model misspecification (σ_lo), and σ_hi = 1.21 × base gives a **right-skewed** distribution (upside risks — a laboratory catch-up, a batch release of the 11-17 kind, a consolidation step, a renewed North Kivu rise, resolution of provincial transport and non-conformity problems — are fatter than downside ones). Final σ for cases:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.140041 / 0.154045 | 0.207196 / 0.227916 | 0.289157 / 0.318073 | 0.374913 / 0.412404 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.140041 / 0.154045 | 0.156255 / 0.171881 | 0.190421 / 0.209463 | 0.229427 / 0.252370 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1, m = 500**: lo90 = 500 × exp(−1.6449 × 0.140041) = 500 × exp(−0.230333) = 500 × 0.794270 = 397.1 → **397**; lo50 = 500 × exp(−0.094458) = 500 × 0.909866 = 454.9 → **455**; hi50 = 500 × exp(0.103903) = 500 × 1.109489 = 554.7 → **555**; hi90 strict = 500 × exp(0.253389) = 500 × 1.288384 = 644.2 → 644, then bumped to **673**.
- **cases `new` +4, m = 410**: lo90 = 410 × exp(−1.6449 × 0.374913) = 410 × exp(−0.616695) = 410 × 0.539726 = 221.3 → **221**; median **410**; hi90 strict = 410 × exp(0.678362) = 410 × 1.970646 = 808.0 → 808, bumped to **856**.
- **cases `cumulative` +3 increment, m = 1,347**: lo90 = 1,347 × exp(−1.6449 × 0.190421) = 1,347 × exp(−0.313204) = 1,347 × 0.731101 = 984.8 → 985, so cumulative = 12,758 + 985 = **13,743**; median 12,758 + 1,347 = **14,105**.

**The hi90 bump (cases).** At every horizon the strict lognormal 95th percentile is raised by **4.5% (+1), 5.0% (+2), 5.5% (+3), 6.0% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up; a batch release of the 11-17 kind (109 cases in a day, 71 in one province); a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); a renewed North Kivu expansion. Cases `new`: 644→**673**, 623→**654**, 707→**746**, 808→**856**. Cases `cumulative` increment: 1,231→**1,293**, 1,901→**2,006**, 2,661→**2,821** (the +1 cumulative uses the same 673). The bump sizes are unchanged from last round because the absolute batch risk is unchanged.

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 397+304 = 701 | **718** | ✓ ≥ |
| cases lo10 at +2 | 491+417 = 908 | **910** | ✓ ≥ |
| cases median at +2 | 500+428 = 928 | **928** | ✓ = |
| cases hi10 at +2 | 510+440 = 950 | **948** | ✓ ≤ |
| cases hi50 at +2 | 555+499 = 1,054 | **1,042** | ✓ ≤ |
| cases lo90 at +3 | 701+260 = 961 | **985** | ✓ ≥ |
| cases lo10 at +3 | 908+404 = 1,312 | **1,315** | ✓ ≥ |
| cases hi10 at +3 | 950+436 = 1,386 | **1,383** | ✓ ≤ |
| cases lo90 at +4 | 961+221 = 1,182 | **1,205** | ✓ ≥ |
| cases lo10 at +4 | 1,312+391 = 1,703 | **1,707** | ✓ ≥ |
| cases median at +4 | 500+428+419+410 = 1,757 | **1,757** | ✓ = |
| cases hi10 at +4 | 1,386+432 = 1,818 | **1,814** | ✓ ≤ |
| cases hi90 at +4 | 673+654+746+856 = 2,929 | **2,821** | ✓ ≤ |
| deaths lo90 at +2 | 225+173 = 398 | **406** | ✓ ≥ |
| deaths lo10 at +2 | 293+248 = 541 | **542** | ✓ ≥ |
| deaths hi10 at +2 | 307+263 = 570 | **570** | ✓ ≤ (equal) |
| deaths hi90 at +2 | 431+410 = 841 | **821** | ✓ ≤ |
| deaths lo10 at +3 | 541+238 = 779 | **780** | ✓ ≥ |
| deaths hi10 at +3 | 570+258 = 828 | **827** | ✓ ≤ |
| deaths lo10 at +4 | 779+228 = 1,007 | **1,008** | ✓ ≥ |
| deaths hi10 at +4 | 828+253 = 1,081 | **1,079** | ✓ ≤ |
| deaths hi90 at +4 | 431+410+458+519 = 1,818 | **1,753** | ✓ ≤ |

The margin is 1–3 units at the inner quantiles and 8–108 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (12,758 + 397 = 13,155 … 12,758 + 673 = 13,431; 6,332 + 225 = 6,557 … 6,332 + 431 = 6,763).

### 7.3 Deaths — a much wider CFR term, plus a smaller harmonisation point mass

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = **0.095 (+1), 0.100 (+2), 0.105 (+3), 0.110 (+4)** for `new`. **This is the biggest change of the round — up from 0.055/0.065/0.075/0.085.** The reason is §4.1: the ratio moved from a 1.5-point band around 52% to 62.7% in a single week, and I cannot tell from six days how much of that is a permanent regime shift (post-mortem share up, North Kivu dominance, care saturation) and how much is an outcome-reporting catch-up that will revert. The resulting 90% range on the +1 marginal is 0.600 × exp(±1.645 × 0.095 × 1.10) = 0.600 × exp(±0.171903) = 0.600 × [0.842067, 1.187554] = roughly **0.505–0.713** — covering full reversion to the seven-week pooled 53.6% *and* persistence at North Kivu's 66–68%. At +4 the range is about **0.33–0.87** on the four-week-ahead marginal.

For the `cumulative` increment the CFR error is treated as almost fully shared across horizons (it is a level shift, not weekly noise), so the effective σ_CFR is the weighted mean rather than a diversified average: +2 = 0.538793×0.095 + 0.461207×0.100 = **0.097306**; +3 = 0.371196×0.095 + 0.317743×0.100 + 0.311062×0.105 = **0.099700**; +4 = 0.284576×0.095 + 0.243597×0.100 + 0.238475×0.105 + 0.233352×0.110 = **0.102104**.

Combined base σ for deaths `new` = √(σ_case,k² + σ_CFR,k²): √(0.016208+0.009025) = √0.025233 = 0.158851 (+1); √(0.035480+0.010000) = √0.045480 = 0.213261 (+2); √(0.069100+0.011025) = √0.080125 = 0.283064 (+3); √(0.116168+0.012100) = √0.128268 = 0.358145 (+4). For the cumulative increment: 0.158851 (+1); √(0.020178+0.009468) = √0.029646 = 0.172180 (+2); √(0.029967+0.009940) = √0.039907 = 0.199768 (+3); √(0.043502+0.010425) = √0.053927 = 0.232222 (+4). Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.174736 / 0.192210 | 0.234587 / 0.258046 | 0.311370 / 0.342507 | 0.393960 / 0.433356 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.174736 / 0.192210 | 0.189398 / 0.208338 | 0.219745 / 0.241719 | 0.255444 / 0.280989 |

Worked example (deaths `new` +1, m = 300): lo90 = 300 × exp(−1.6449 × 0.174736) = 300 × exp(−0.287432) = 300 × 0.750188 = 225.1 → **225**; lo50 = 300 × exp(−0.117859) = 300 × 0.888821 = 266.6 → **267**; hi50 = 300 × exp(0.129646) = 300 × 1.138425 = 341.5 → **342**; hi80 = 300 × exp(0.246336) = 300 × 1.279329 = 383.8 → **384**; strict lognormal hi90 = 300 × exp(0.316167) = 300 × 1.371859 = 411.6 → 412, bumped to **431**.

**The harmonisation point mass, reduced again and still absorbed by the generic bump.** On top of the lognormal I mix in a discrete jump of **+280 confirmed deaths**, representing re-application of the Ituri data-harmonisation of 29 October (printed Ituri death step 3,436 → 3,750; sized at 280 to allow for a partial or phased re-application). **I cut the total probability from 0.04 to 0.03 across the window** (p = 0.0075 per horizon; the cumulative-increment rows use the running sums 0.0075, 0.015, 0.0225, 0.03), because the step has now stayed withdrawn for thirty-six reporting days and the consolidated feed shows no new conflict after 2026-11-06. At p = 0.0075 the mixture's 95th percentile at +1 is P(L > x) = (0.05 − 0.0075)/0.9925 = 0.042821 → z = 1.7190 → x = 300 × exp(1.7190 × 0.192210) = 300 × exp(0.330409) = 300 × 1.391538 = **417**, below the bumped **431**; the same holds at every other horizon and on the cumulative rows. **I take the larger construction at each cell, i.e. the generic bump throughout**, so the point mass is fully absorbed and never governs a published number.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **49.84%–50.35%**; +2 **49.99%–50.91%**; +3 **50.14%–51.42%**; +4 **50.26%–51.90%**. The whole grid sits within about 2.3 points of the anchor's 49.63% and below the 63.78% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ~45%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **276 → 350 → 486 → 635**; `cumulative` increment **276 → 575 → 1,021 → 1,616**. As fractions of the median: `new` 0.55 → 0.82 → 1.16 → 1.55; `cumulative` increment 0.55 → 0.62 → 0.76 → 0.92. Deaths, 90% `new` widths: **206 → 237 → 310 → 393**; as fractions of the median 0.69 → 0.93 → 1.26 → 1.64.

- **Cases are marginally wider than last round at +1** (0.55 vs 0.53) and marginally narrower at +4 (1.55 vs 1.60). The +1 widening comes from the 8-day bridge term and the slightly larger σ_L and σ_obs (the 12-04/12-05 swing and a 5.6% rather than 4.4% residual sd); the +4 narrowing comes from σ_r falling 0.085 → 0.082 as North Kivu's plateau removes part of the upside disagreement.
- **+1 is the tightest** because most confirmations landing in the next eight days come from infections that have already occurred, and because the realised weekly scatter of this series is 5.6%. It is not tighter still because the window is eight days rather than seven and because a single batch day can move 40 cases.
- **Deaths are much wider than cases at +1 relative to the median** (0.69 vs 0.55), and the gap is bigger than last round (0.58 vs 0.53). That is entirely σ_CFR, and it is the honest representation of this round's central uncertainty: the ratio moved ten points in a week and I am carrying two-thirds of the move.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.979 (21-day block) against 0.988 (28-day block) with Ituri at 0.91/week against North Kivu at ~1.00/week. My +4 `new` 90% band spans a factor of 856/221 = **3.87** once observation noise and the discrete-event bump are added.

## 8. Scoring the previous round

`forecasts/numbers/2026-12-01.csv` was issued from anchor **2026-11-29 (12,366 / 6,082)** with horizon +1 = **2026-12-06** over 7 days (11-30 … 12-06). **Six of those seven days are now published**; the seventh (12-06) is not yet in the series, so the scoring below is partial and pro-rata.

| target | prior quantiles (+1, 7 d) | realised (6 of 7 days) | pro-rata verdict |
|---|---|---|---|
| DRC new cases, 11-30→12-06 | median **464**; 50% band 424–513; 90% band 372–619 | **392** in 6 days | pro-rata median 464×6/7 = 397.7 → **−1.4%**, essentially **exact**. Full-window projection ≈ 392 + ~63 = **~455**, within 2% of the median |
| DRC new deaths, 11-30→12-06 | median **242**; 50% band 219–270; 90% band 190–330; hi80 298 | **250** in 6 days | pro-rata median 242×6/7 = 207.4 → **+20.5%**. Full-window projection ≈ 250 + ~38 = **~288**, which sits at ln(288/242)/0.161887 = 1.075 σ → about the **86th percentile** — inside the 80% band, outside the 70% |
| DRC cumulative cases at 12-05 | implied path 12,366 → 12,830 | **12,758** | on track ✓ |
| DRC cumulative deaths at 12-05 | implied path 6,082 → 6,324 | **6,332** | already above the +1 median with a day still to run |
| Marginal CFR call (0.5216 at +1) | — | 250/392 = **63.78%** | **11.6 points too low** — by far the largest ratio miss of the series |
| Base weekly level (470) | — | realised Saturday week **440**, six-day equivalent **457** | **~3–7% too high**, but inside the band |
| Sustained weekly factor (0.98476) | — | seven-week fit **0.98304**; block steps 0.984 / 0.979 / 0.988 | **right** |
| North Kivu call (base 240, r 1.04→1.01) | — | realised 253 (step **0.992**) | base 5% low, rate too high: NK plateaued rather than grew |
| Ituri call (base 185, r 0.95) | — | realised 171 (step **0.924**) | decline slightly steeper than carried |
| Harmonisation point mass (+280 at p = 0.04) | — | step **did not recur** | **correctly kept out of the median; probability cut again** |

**Verdict: the case forecast was the best of the series; the death forecast missed because the ratio moved, not because the level or trend was wrong.** The two errors are independent and the case half of the model needs no repair.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 central; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 central; 10-13 low ~17%; 10-20 cases near-exact, deaths low ~15–20%; 10-27 central; 11-03 high ~10% cases / ~17% deaths; 11-10 low ~4% cases / ~13% deaths; 11-17 near-exact; 11-24 low ~18% cases, high ~7% deaths; **12-01 cases near-exact (−1.4%), deaths low ~19%**. Of eighteen scored rounds, eight low, five high, five central. The recurrent failure modes remain **lagging a genuine regime change by one round** and **over-reacting to a short window that looks like one** — and this round's death miss is the first kind, applied to the *ratio* rather than the level.

**What I changed as a result.**
- **Cut the case base 470 → 445** (−5.3%), back into the middle of the current block-estimator range (436–457) instead of above it. The move is 5.3% on seven published days plus a fully resolved anchor week, which satisfies my standing rule.
- **Kept the sustained weekly case factor essentially unchanged** (0.98476 → 0.978) because every estimator agrees and the one route that was right last round should not be disturbed.
- **Raised the marginal CFR 0.521 → 0.600**, i.e. about two-thirds of the way from the seven-week pooled 53.6% to the realised 62.7%, instead of either chasing the single week or ignoring it. The structural post-mortem/treatment-centre decomposition is retained because it reconciles exactly with the series (172 + 104 = 276) and because it is the only route that *explains* the move (post-mortem share 32.4% → 39.1%, living pool −20%).
- **More than quadrupled the CFR variance** (σ_CFR 0.055 → 0.095). This is the explicit admission that a ten-point one-week ratio move is not resolvable from six days, and it is sized so that both full reversion and full persistence sit inside the 90% band.
- **Rebuilt the provincial decomposition around North Kivu's plateau** rather than its growth: NK carried flat at 255 for two windows instead of growing at 1.04, and Ituri carried at 0.94 (measured 0.91) from a base of 175.
- **Added a bridge-variance term at +1 only** (σ_bridge = 0.030) for the 8-day window, and raised σ_obs 0.075 → 0.078 to match the measured 5.6% residual sd.
- **Cut the harmonisation point mass** from p = 0.04 to **p = 0.03** and re-verified that it is fully absorbed inside the generic hi90 bump at every cell.
- **Flagged the health-zone-count discrepancy** (§4.7): I cannot reproduce last round's "68 → 69 of 178" from the repository and have therefore dropped footprint expansion from the evidence base entirely.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov; consolidated totals absorbed every gap, so gaps shift timing not level. **There has been no gap since 2 November**, and the window 11-30…12-05 is complete.
- **12,758 / 6,332 belongs to reporting day 2026-12-05**, verified three ways (CSV row; metadata `github` latest values and the `insp_fallback` pointer to SitRep N°205; the N°205 narrative's 90 new cases and 43 new deaths against the 12-04 cumulative, with the printed CFR of 49.6% matching 6,332/12,758 = 49.631%).
- **The anchor window reconciles exactly on all three channels on all six published days.** Nothing in this round rests on an imputed day. The only internal inconsistency is the printed positivity percentage on 11-30 (§3), which I do not use.
- **The +1 window is an 8-day bridge** (12-06 … 12-13). The case and death medians are built from daily rates and multiplied by 8, not by 7; a bridge-variance term is carried at +1 only.
- **The 29 October Ituri death harmonisation is treated as rejected.** The series governs; 2026-10-30 remains 5,058. The probability that the ≈+280 step returns is carried explicitly at 0.03 and is absorbed inside the hi90 bump, not in the median.
- **The 12-05 spike (90 cases on 443 samples) is treated as a two-day processing shift** paired with 12-04 (51 cases on 631 samples). The pair averages 70.5/day at 13.1% positivity, which is ordinary. If 12-05 is instead a genuine new level, my case base is about 3% low.
- **Testing volume is treated as flat with yield slightly down.** 524.1 → 531.5 samples/day week on week (+1.4%) with aggregate positivity 13.08% → 12.29% and counts 68.6 → 65.3/day. Under the rule I set three rounds ago — *positivity is informative only when the denominator is stable or moving against the positivity signal, and only when the reported counts move the same way* — the denominator is stable and the signal points mildly **down**, consistent with the 2%/week decline I carry. This is the cleanest week of testing data in the series and it is the main support for the case path.
- **The marginal-CFR level is a reported-series phenomenon**, driven by the degree of post-mortem ascertainment, the lag between confirmation and death, the pace of outcome reporting and the provincial mix — not by an inference about true lethality. I forecast reported counts only.
- All provinces continue to be counted inside the national total as at the anchor; everything outside Ituri, North Kivu, Haut-Uélé and Tshopo contributed **zero** confirmations in the six-day window and is carried at ~3/week in aggregate.
- Control and follow-up re-samplings continue to be excluded from "new confirmed cases".
- 2026-10-07 and 2026-10-08 remain blank in the series; their contribution is fully captured by the 10-09 cumulative, and they lie outside every window used here.
- **No pharmaceutical intervention capable of bending the national curve is evidenced inside the window.** The pharmaceutical material I read this run is the treatment- and isolation-capacity record: 918 of 1,828 beds (50.2%) at 1 November and 890 of 1,792 (49.7%) at 7 November 2026, with North Kivu's dedicated beds close to saturation and a substantial share of its patients managed outside them. These figures are four weeks stale. Treatment and isolation capacity affects where patients are cared for and how deaths are classified; at these levels it does not change the number of *confirmations* reported nationally inside four weeks. I record a **null measurable effect on reported counts within the window** — not an assumption that such interventions are absent or ineffective, only that the evidence in the sources I read does not support a measurable effect at these horizons. I did not open the records describing treatment-centre-based clinical programmes, so I make no claim about them in either direction.
- **Non-pharmaceutical effects are supported, mixed in sign, and already embedded in the observed data.** Working downward: Ituri's six-week decline from 227 to 171/week; Haut-Uélé down from 30 to ~16/week; the periphery at zero; stable national sample throughput with falling positivity. Working upward: North Kivu's plateau at 57.5% of national confirmations with the highest provincial CFR; the post-mortem share of confirmations rising to 39.1%, which indicates live detection and alert referral weakening. I do not credit or debit any of these a second time on top of the observed data; together they are why my median is a *gently declining* path rather than either a turn or a rise.
- The medevacked cases in Europe and the Kenyan and Nigerian importations stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **How much of the ten-point CFR jump is permanent.** This is the whole forecast on the death side. Six days, two provinces, both death components, corroborated by the printed cumulative CFR — but also accompanied by a 47% recovery surge that looks like an outcome-reporting catch-up. I carry 60.0% declining to 58.5%; if it fully reverts to ~54% my +4 deaths are ~8% high, and if it persists at 63–64% they are ~8% low. σ_CFR = 0.095 is sized to say so, and I can defend the direction but not the number.
- **Whether North Kivu's plateau holds.** One flat week (255 → 253) after two sharply rising ones (1.343, 1.123). I carry flat then gently declining. If NK resumes 1.05/week my +4 is about 12% low; if it turns down with Ituri my +4 is about 8% high.
- **Whether Ituri's decline continues at 0.91/week.** Four consecutive weeks (227, 199, 185, 171) make it the most consistent trend in the data, but it stalled once before. I carry 0.94 and can defend neither 0.91 nor 0.97 against it.
- **The 12-04/12-05 pair.** I treat it as a processing shift. I cannot verify that from the repository; the only evidence is the sample-volume/positivity inversion and the Mangala zone appearing with 14 cases after four silent days.
- **Haut-Uélé.** Its provincial record in `spread_summary.json` has non-consecutive entries and a +42 cumulative step that no national daily total reflects. I use the national provincial splits instead and carry 16 → 14/week; that is a guess within a factor of two.
- **Tshopo and the periphery.** One confirmation in six days, after 10, 1, 10 in the preceding weeks. I carry 3/week in aggregate; that is a guess.
- **The isolation column** (§4.8). Unresolved since the 11-23 break; forecast nothing from it.
- **Care-capacity data are four weeks stale.** No bed figure after 7 November exists in the repo. Bed occupancy flagged the North Kivu surge in mid-November and would be the natural check on whether the CFR rise reflects care saturation; I have none for the anchor period.
- **No independent cross-check exists after 17 November.** The newest WHO AFRO file is 2026-11-15 and the newest Africa CDC sitrep 2026-11-17. Everything in the last three weeks rests on INSP alone.
- **Whether the Ituri death harmonisation returns.** Still the largest single discrete risk, now much reduced. I chose p = 0.03 over four weeks and a size of 280. I can defend the order of magnitude and not the number.
- **The affected-health-zone count.** The repository's statements top out at 67 of 178 and I cannot reproduce last round's 68/69. I therefore use no footprint signal at all this round.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With 39.1% of confirmations now arriving post-mortem and live detection down 20% in a week, reported counts remain a lower bound on infections, and the reported CFR (49.63% cumulative; 63.78% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 8 days** 2026-12-06 … 2026-12-13 (`days_from_anchor` = 8); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 15 / 22 / 29).
- Cumulative quantiles ≥ anchor (12,758 cases, 6,332 deaths) at every quantile and horizon — the minima are 13,155 and 6,557 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 13,155 ≤ 13,476 ≤ 13,743 ≤ 13,963; cases lo10 13,249 ≤ 13,668 ≤ 14,073 ≤ 14,465; cases median 13,258 ≤ 13,686 ≤ 14,105 ≤ 14,515; cases hi80 13,367 ≤ 13,915 ≤ 14,520 ≤ 15,186; cases hi90 13,431 ≤ 14,051 ≤ 14,764 ≤ 15,579; deaths lo90 6,557 ≤ 6,738 ≤ 6,891 ≤ 7,017; deaths median 6,632 ≤ 6,887 ≤ 7,134 ≤ 7,374; deaths hi90 6,763 ≤ 7,153 ≤ 7,592 ≤ 8,085).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 12,758+397 = 13,155 … 12,758+673 = 13,431; deaths 6,332+225 = 6,557 … 6,332+431 = 6,763.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly; `country` = DRC on every row; `forecast_date` = 2026-12-08 and `anchor_date` = 2026-12-05 on every row.
- No file from a previous round was overwritten: `forecasts/numbers/2026-12-08.csv` and `reasoning/2026-12-08_numbers-forecast.md` are new paths.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or one of the `data/*-summaries/` records listed in §1, each of which was read this run. All arithmetic in §3–§7 was done by hand and is shown; no script was written or run.
