# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-07-28 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-07-28.csv` (first run for this date — no `_v*` suffix)
**Prior companion:** none — `reasoning/` was empty and `forecasts/` did not exist before this run, so there is no prior forecast to update from.

Basis: **reported laboratory-confirmed** cases and confirmed deaths (the series INSP/WHO/Africa CDC headline). Suspected/probable cases are **not** included. This forecasts reported counts only — not true incidence, not under-ascertainment, not curve-shape change.

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries, 2026-05-14 → 2026-07-25 (last row) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → 2026-07-21 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda single row 2026-07-21: 20 confirmed cases, 2 deaths, 18 recoveries, 0 admissions, 0 contacts under follow-up, 831 contacts listed / 821 completed 21 d, 2,482 tested |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 500-508, through 2026-07-25); Uganda country record (2374-2382); Ituri (1008-1016); North Kivu (3302-3310); Haut-Uélé (8612-8620); Tshopo (8767-8774) |
| `data/context-summaries/context_summary.json` | surveillance/data-quality entries: DRC "cases outside known chains" (l. 15587-15591), Haut-Uélé weak surveillance (15876-15880), Tshopo erratic alert investigation (16217-16221) |
| `data/pharma-summaries/pharma_summary.json` | case-management/capacity record (l. 1105), EBO-PEP / vaccine-strategy record (l. 3181), ETC build-out (1679, 2336, 2352, 2820, 3326) |
| `data/npi-summaries/npi_summary.json` | Uganda border measures (l. 6948-7147); DRC RCCE/POE/lab expansion (10416-10506) |

Latest report in repo: **INSP situation report for reporting day 2026-07-25** (published 2026-07-26). Latest WHO AFRO: 2026-07-19. Latest Africa CDC brief: 2026-07-21.

## 2. Reporting-week convention (verified)

WHO AFRO report dates in `report_history` are 2026-05-24, 05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, 07-19 — a strict 7-day cadence. 2026-05-31 is a Sunday (1 Jan 2026 = Thursday; 31 May = day 151; (151-1) mod 7 = 3 → Thu+3 = Sun), so the whole ladder is **Sunday week-endings**. Confirmed.

Next four Sunday week-endings on/after 2026-07-28: **2026-08-02 (+1), 2026-08-09 (+2), 2026-08-16 (+3), 2026-08-23 (+4)**.

## 3. Anchors

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | 2026-07-25 | **3,200** | **1,405** | `DRC_numerical_data_daily.csv` last row; independently stated in `spread_summary.json` DRC record ("3,200 confirmed cases and 1,405 confirmed deaths, case fatality 43.9%"). Check: 1405/3200 = 43.91% ✓ |
| Uganda | 2026-07-21 | **20** | **2** | `numerical_data_uganda_numerical_values.csv` (2026-07-21); `numerical_data_uganda_cases.csv` cumulative 20; Africa CDC brief 2026-07-21 in spread summary ("20 confirmed cases, two deaths, case fatality 10.0%") ✓ |

`days_from_anchor`: DRC 8/15/22/29; Uganda 12/19/26/33. Horizon +0 = anchor_date, so cumulative = anchor + running sum of the weekly-new medians. Note horizon +1 for DRC spans **8** days (26 Jul–2 Aug), not 7 — allowed for in the arithmetic below.

**Source reconciliation.** No conflict needed to be resolved: on every matching date WHO's national totals equal INSP's (550/101 on 07 Jun; 808/192 on 14 Jun; 1048/267 on 21 Jun; 1624/521 on 05 Jul) and Africa CDC reproduces INSP exactly (1,502/473 on 02 Jul; 2,536/1,033 on 21 Jul). Where only WHO reported (2026-06-28: 1,307 / 377) I used WHO, and it interpolates cleanly between INSP's 1,274/360 (27 Jun) and 1,333/399 (29 Jun). Provincial sub-totals reconcile to the national anchor: Ituri 2,848 + North Kivu 306 + South Kivu 3 + Haut-Uélé 38 + Tshopo ~5 = ~3,200.

## 4. Reporting artefacts identified (and how they were handled)

1. **2026-07-22 database-integration dump.** Cumulative cases 2,536 → 2,905 (+369) and deaths 1,033 → 1,269 (+236) in one day, while INSP notified only **97 new cases and 62 deaths** that day and stated the jump "resulted mainly from the integration of the harmonised Ituri and North Kivu provincial databases and did not reflect the notifications of the previous 24 hours alone". Retrospective excess = 369 − 97 = **272 cases**; 236 − 62 = **174 deaths**. Ituri's own record confirms it (+347 cumulative on 22 Jul against 73 notified → +274 retrospective).
2. Earlier equivalents: 28 May backlog clearance (+85 in a day, "much of the sharp increase was attributed to clearance of a backlog of laboratory results"); 17 Jun DHIS2 cleaning/harmonisation; 11 Jun North Kivu revised **down** 44 → 40; 05 Jul WHO retrospectively reallocated 77 previously unallocated cases and 10 deaths; 18 Jul Haut-Uélé revised **down** 22 → 16 cases after harmonisation with Nia-Nia. So dumps recur roughly every 2–4 weeks, in both directions, at 80–280 cases.
3. **Ascertainment scale-up.** Two new provinces integrated into reporting on 10 Jul (Haut-Uélé, Tshopo); Ebola testing only *started* in Haut-Uélé on 21 Jul; new diagnostic labs installed in Logo (20 Jul) and Kasenyi/Tchomia (23–24 Jul). Part of the recent apparent acceleration is detection, not incidence.
4. **Right-truncation.** No data in repo for 26–28 July; the anchor is 3 days before forecast_date.

Consequence: I model the **underlying notification rate** for the central path and add a separate, explicit allowance for future retrospective additions; dump risk is pushed mainly into the upper tail (which is why the case hi90 is markedly right-skewed).

## 5. DRC — case growth read (arithmetic)

Cumulative confirmed cases at Sunday week-endings, and weekly increments:

| week ending | cum. cases | weekly new | ratio vs prev. |
|---|---|---|---|
| 05-24 | 105 | — | — |
| 05-31 | 321 | 216 | — |
| 06-07 | 550 | 229 | 1.060 |
| 06-14 | 808 | 258 | 1.127 |
| 06-21 | 1,048 | 240 | 0.930 |
| 06-28 | 1,307 (WHO) | 259 | 1.079 |
| 07-05 | 1,624 | 317 | 1.224 |
| 07-12 | 1,963 | 339 | 1.069 |
| 07-19 | 2,423 | 460 | 1.357 |
| 07-25 (6 d) | 3,200 | 777 raw | — |

De-dumping the last window: INSP daily notified new cases 20–25 Jul = 50 + 63 + 97 + 68 + 102 + 125 = **505 over 6 days** = 84.2/day; 777 − 505 = 272 retrospective (item 1 above). 7-day-equivalent underlying = 505 × 7/6 = **589**, giving ratio 589/460 = **1.280**.

- Geometric mean of the last three weekly ratios: (1.069 × 1.357 × 1.280)^(1/3) = 1.8567^(1/3) = **1.229/week**.
- Whole-outbreak mean: (589/216)^(1/7) = 2.727^(1/7) = **1.154/week**.
- Last two ratios only: (1.357 × 1.280)^(1/2) = **1.318/week**.

So growth in weekly incidence is not decaying — it has *increased* over the last three weeks. Within the last window the daily rate itself rose: 20–22 Jul mean (50+63+97)/3 = 70/day vs 23–25 Jul mean (68+102+125)/3 = **98/day**.

Where the growth sits:
- **Ituri** (89% of cases): weekly new 280 (to 28 Jun) → 295 (to 05 Jul) → 388 (to 12 Jul) → 414 in 6 days to 25 Jul (~483/wk equiv.); notified 115 of the national 125 on 25 Jul (92%). Accelerating.
- **North Kivu**: 177 (12 Jul) → 239 (19 Jul) → 306 (25 Jul); ~62–69/week, roughly flat. Not the driver, but CTE occupancy 119–136% and provincial CFR now 64.1%.
- **Haut-Uélé**: 16 → 38 cases in the six days to 25 Jul (+5, +6, +2, +6, +3), fifth health zone (Rungu) affected 23 Jul, testing only started 21 Jul. Small but exploding and near-blind.
- **South Kivu**: 3 cases, 53+ days without a case as of 19 Jul — closed chain, no contribution.
- Affected health zones 42 (11 Jul) → 47 (19 Jul) → 48 (23 Jul) of 140, across 5 provinces.

**Chosen central growth: damped, still-growing.** Weekly growth factors 1.16, 1.12, 1.08, 1.05 applied to a starting daily notification rate d₀ = **90/day** (between the 6-day mean 84 and the 3-day mean 98, discounting part of the 24–25 Jul spike as lab catch-up given the 11,100 → 12,010 rise in suspected-under-investigation).

Increment over n days at daily factor f: d₀·f·(fⁿ−1)/(f−1).
- +1 (8 d, f = 1.16^(1/7) = 1.02143): 90 × 8.812 = **793**; end rate 90 × 1.1849 = 106.6/day
- +2 (7 d, f = 1.12^(1/7) = 1.01632): 106.6 × 7.472 = **797**; end rate 119.4/day
- +3 (7 d, f = 1.08^(1/7) = 1.01106): 119.4 × 7.317 = **874**; end rate 129.0/day
- +4 (7 d, f = 1.05^(1/7) = 1.00699): 129.0 × 7.199 = **928**

Plus a retrospective-addition allowance of 0 / +50 / +50 / +50 (one dump just occurred on 22 Jul, so none is assumed in week 1; ~150 over the window, at the low end of the observed 80–280-per-dump range).

**Median weekly-new cases: 790, 845, 925, 980.** Cumulative: 3,200 → **3,990 / 4,835 / 5,760 / 6,740**. That is weekly incidence rising ~60% over four weeks (660 → ~980/wk) while cumulative roughly doubles because the epidemic is already large.

Why not a turning point: no licensed Bundibugyo vaccine exists — the pharma record shows only *preparatory works on vaccine strategies* and the **EBO-PEP** trial of obeldesivir as post-exposure prophylaxis (launched 13 Jul), so the ring-vaccination brake that bent DRC's Zaire-virus curves is absent here. WHO (05 Jul) puts only 32.4% of confirmed cases detected through contact follow-up; INSP recorded **0 of 27** new Ituri cases on 12 Jul as previously listed contacts and puts the cumulative share at 15–20%; 92.3% of investigated confirmed deaths (397/430) occurred in the community or before admission. Haut-Uélé 24-h alert-investigation rate collapsed to 8.9–11.5% on 24–25 Jul with ~40 alerts carried over daily and contact follow-up 64.8–72.1%; Tshopo's fell to 18.2% on 25 Jul. Nothing in the data supports imposing a peak inside the window.
Why damped rather than pure exponential: ETCs are at/above capacity (national occupancy 93–100%, North Kivu 119–160%), recoveries are accelerating (180 on 28 Jun → 273 → 331 → 469 on 19 Jul → 571 on 25 Jul, i.e. ~+120/wk), the six Ituri hotspots have been transmitting 10+ weeks, lab throughput is finite, and part of the 1.28–1.36 recent ratios is ascertainment. Four-week extrapolation of 1.28/week (→ +4,000 to +4,500 cases) is inside my 90% band but not the median.

## 6. DRC — CFR / deaths read (arithmetic)

Cumulative reported CFR: 18.4% (07 Jun) → 23.8% → 25.5% → 28.8% → 32.1% → 36.6% → 39.9% (19 Jul) → **43.9%** (25 Jul). Steady rise of ~3.3–4.5 pp/week, driven by death-biased ascertainment (post-mortem swabbing of community deaths).

Marginal (weekly) deaths ÷ weekly cases:
- to 06-14: 91/258 = 35.3%; to 06-21: 75/240 = 31.3%; to 06-28: 110/259 = 42.5%
- to 07-05: 144/317 = 45.4%; to 07-12: 198/339 = 58.4%; to 07-19: 248/460 = 53.9%
- 20–25 Jul, de-dumped: (438 − 174)/505 = 264/505 = **52.3%**
- last three weeks pooled: (198+248+264)/(339+460+505) = 710/1,304 = **54.5%**
- the 22 Jul dump itself carried 174/272 = 64% — retrospective data are community-death-heavy.

Because most confirmations are of already-dead patients, death reporting is close to synchronous with case reporting, so a marginal ratio is the right operator (no long lag correction). I take **0.51, 0.50, 0.49, 0.48** — just below the recent 52–55%, reflecting the improving recovery stream (resolved outcomes 1,405 + 571 = 1,976 of 3,200 at anchor) and expanding alive-case detection, but with no assumption of a step change.

**Median weekly-new deaths: 400, 420, 450, 470.** Cumulative: 1,405 → **1,805 / 2,225 / 2,675 / 3,145**.
Implied cumulative reported CFR: 1805/3990 = 45.2%; 2225/4835 = 46.0%; 2675/5760 = 46.4%; 3145/6740 = **46.7%** — a continuing but decelerating rise from 43.9%, within the data-supported 40–50% band. At the 50% bounds: 2765/6100 = 45.3% and 3600/7600 = 47.4%. At the 90% bounds at +4: 2185/5050 = 43.3% and 4900/9700 = 50.5%. Nothing outside band.

## 7. Uganda — read

Last confirmed case **2026-06-21** (truck driver on the DRC–Uganda route, symptomatic 15 Jun, entered 19 Jun, isolated 20 Jun). At the 2026-07-21 anchor: 20 confirmed cases, 2 confirmed deaths, 18 recoveries, **0** patients in isolation, **0** contacts under follow-up, all 831 listed contacts through 21-day follow-up, 2,482 persons tested (positivity 20/2,482 = 0.81%). `numerical_data_uganda_cases.csv` shows 0 new cases on every one of the 30 days from 22 Jun to 21 Jul. Africa CDC: Uganda entered the **42-day countdown on 2026-07-16** after the last patient's second negative test and discharge — 16 Jul + 42 d = **27 Aug**, i.e. *after* horizon +4, so the chain is contained-but-not-closed and Uganda is correctly still in scope. The spread summary records Uganda's status as "silent", not ended.

WHO counts Uganda at 21 cases (20 confirmed + 1 probable) and 3 deaths (2 confirmed + 1 probable). I forecast the **confirmed** series (20 / 2), consistent with the DRC basis and with the processed file. Anyone reading a WHO table should add +1 case / +1 probable death.

**Median: 0 new cases and 0 new deaths every week; cumulative stays 20 / 2.** The whole forecast is in the upper tail: renewed importation. Upside drivers in the data — DRC border health zones Mahagi (first case 15 Jul), Aru and Ariwara now affected, and Africa CDC repeatedly warning that "sustained mobility keeps cross-border risk high"; Uganda's own outbreak grew to 20 cases from a handful of importations in five weeks. Downside/braking measures in the NPI record — suspension of cross-border public transport (4 weeks) and of DRC flights, suspension of weekly markets in border sub-counties, UPDF-backed control of gatherings, strengthened border patrols, Entebbe self-screening forms, mobile labs at Bwera and Arua, POE screening.

I take ~10–15%/week probability of a newly *confirmed* Ugandan case, rising slightly with DRC incidence. P(no case by +k) ≈ 0.88^k = 0.88 / 0.77 / 0.68 / 0.60, all above 0.25, so the 25th and 75th percentiles are both 0 (cumulative 20 / 2) at every horizon — that is the honest calibrated answer, not a degenerate one. The 95th percentile allows for an importation plus a Kampala-style secondary cluster: cumulative case hi90 = 23 / 26 / 30 / 34, weekly-new hi90 = 3 / 4 / 5 / 6 (widening because the importation hazard scales with the forecast DRC incidence). Deaths hi90 tracks Uganda's own observed CFR of 2/20 = 10% with room for worse (34 cases × ~18% = 6): cumulative 3 / 4 / 5 / 6.

## 8. Interval construction and assumptions

- Bands are placed on the **cumulative increment** from the anchor, so cumulative ≥ anchor by construction; the median cumulative path is exactly anchor + running sum of the weekly-new medians. Cumulative interval bounds are quantiles of the *total* increment, not sums of the per-week bounds (the weekly errors are strongly correlated, so summing bounds would over-widen).
- DRC case bands span roughly weekly growth 0.85–1.45 (against the 0.93–1.36 range actually observed week to week) plus dump/interruption risk; the upper tail is deliberately right-skewed (hi90 at +4 = 9,700 ⇒ ~1.28/week sustained, plus two large harmonisation dumps) because every artefact seen so far except two small province-level corrections has pushed counts *up*. The lower tail (lo90 at +4 = 5,050 ⇒ ~460/week, i.e. back to the 12–19 Jul rate) covers a genuine plateau or a reporting stoppage, not a decline: cumulative counts cannot fall.
- DRC death bands compound case uncertainty with a marginal-CFR range of ~0.40–0.62 (observed weekly range 31–58%) and allow a further death-only harmonisation dump like the +174 of 22 Jul.
- Widths increase monotonically with horizon for all four DRC series (90% cumulative case width 900 → 1,800 → 3,100 → 4,650; 90% cumulative death width 650 → 1,300 → 2,050 → 2,715). Uganda's small-integer bands are non-decreasing (the tightest widening achievable on integers; deaths-new hi90 repeats 2 at +2 and +3).
- Assumptions: INSP keeps publishing daily (it missed 12 Jun, 26 Jun, 2 Jul and 16 Jul; consolidated totals absorbed the gaps, so gaps shift timing not level); the confirmed-case definition and the exclusion of suspected/probable cases are unchanged; South Kivu contributes nothing; Haut-Uélé/Tshopo cases continue to be counted in the national total as they are at the anchor; the medevacked aid worker in Europe (12 Jul) is excluded as a recovered/medevac-only case in a third country with no local transmission.

## 9. Where the data were too thin for a defensible forecast

- **Haut-Uélé and Tshopo separately.** Both are inside the DRC national number but their own series are unusable on their own: Haut-Uélé's count was revised 7 → 14 → 22 → 16 → 38 in a fortnight, its alert-investigation rate is 9–12%, no provincial report reached the national level on 14–15 Jul, and testing only began 21 Jul; Tshopo has ~4–5 cases, 18–49 alerts a day of which 4–24 are investigated, and all samples negative to date. No sub-national forecast is offered.
- **Suspected cases / probable cases.** The suspected series in `DRC_numerical_data_daily.csv` is non-monotonic and definitionally unstable (516 on 18 May, 1,077 on 26 May, 349 on 28 May, 340 on 25 Jul); it is not forecast.
- **Uganda's central path** carries almost no information beyond "still zero" — 30 consecutive zero days and 0 contacts under follow-up. The forecast there is essentially a stated importation hazard, not an extrapolation, and should be read as such.
- **True incidence and true CFR.** With 15–20% of cases linked to listed contacts and 92% of confirmed deaths occurring in the community, reported counts are a lower bound on infections and reported CFR (43.9%, or 71% among resolved outcomes) is inflated by death-biased ascertainment. Only the *reported* series is forecast.
