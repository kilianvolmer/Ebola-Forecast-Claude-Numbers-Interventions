# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-11-03 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-11-03T00:00Z — only material already committed in this repository at that moment
**Output CSV:** `forecasts/numbers/2026-11-03.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — the case plateau held for a sixth week and the raised marginal CFR consolidated rather than continuing to climb; the decisive new feature this round is a reporting artefact, not a change in the epidemic.** On 2026-10-30 INSP sitrep N°169 published national cumulative confirmed deaths of **5,372** (CFR 51.6%), incorporating an Ituri data-harmonisation carried out on 29 October that raised that province's cumulative death count from **3,436 to 3,750** (3,769 in the provincial table). One day later, N°170 published **5,103** (CFR 48.8%) and Ituri **3,483** — the harmonisation was withdrawn at both national and provincial level. The processed series carries 2026-10-30 confirmed deaths as **blank** (the pipeline's `insp_gap_fallbacks` entry for that date holds the rejected 5,372) and 2026-10-31 as 5,103. I anchor on the series, but I now carry an explicit **~22% probability that a step of roughly +280 confirmed deaths is re-applied somewhere inside the four-week window**, which fattens the death upper tail sharply without moving the death median. My previous round's +1 horizon is 7/8 resolved and is running **+1.4% on cases and −1.2% on deaths** against the pro-rata medians — the best simultaneous result of the series — so the method is kept and only re-levelled.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-10-31** (last row `DRC,2026-10-31,10467,5103,2824,,,980,`). Every day 2026-10-09 → 2026-10-31 carries a confirmed-case value; the only blank in the recent record is **2026-10-30 confirmed deaths** (plus 2026-10-07 and 2026-10-08, unchanged for four rounds) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds `latest_date: 2026-10-29` (cases 10,351, deaths 5,026, recovered 2,788, isolation 1,101). **10-30 and 10-31 come from `insp_gap_fallbacks` / `insp_fallback`**: 10-30 = SitRep N°169 (`insp.cd/sitrep-n169-mve-bdbv-30-10-2026/`, cases 10,414, **deaths 5,372**), 10-31 = SitRep N°170 (`insp.cd/sitrep-n170-mve-bdbv-31-10-2026/`, 10,467 / 5,103 / 2,824 / 980). The 10-30 death value of 5,372 **exceeds** the 10-31 value of 5,103, so it is non-monotone and the combined series correctly drops it to blank. `github_parser_conflicts` contains one new entry (2026-10-27) touching only `national_suspected_cases_in_isolation`; **no conflict or override touches any confirmed-case or confirmed-death value inside the window used to set the base** |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP daily reports for reporting days **2026-10-25 → 2026-10-31** (screened 2026-10-28 … 2026-11-03) and three **Africa CDC Bundibugyo sitreps** (files dated 2026-10-26, 2026-10-27 and **2026-11-01**), all screened 2026-11-03 |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1103) with the day-by-day INSP narrative for SitReps **N°164 → N°170** (reporting days 25–31 October), each day's provincial case split and the community / intra-CTE split of each day's deaths, the national lab positivity, and the harmonisation passage quoted in §3; Ituri provincial record (l. 2201); North Kivu (l. 6620); health-zone records for Mongbwalu (l. 2954), Rwampara (l. 3807), Bunia (l. 4695), Butembo (l. 7323), Katwa (l. 8096), Nizi (l. 9455); Tshopo (l. 19418), Nord-Ubangi (l. 23603); Africa CDC situation reports Nos 153/154/159 (ll. 21791, 23465, 23683) |
| `data/npi-summaries/npi_summary.json` | **Daily national and provincial laboratory volume and positivity through 31 October (l. 4101)** — the central quantitative input; alerts and verification through 31 October (l. 973); isolation / CTE admissions, discharges and bed occupancy (l. 6495); points-of-entry screening (l. 8436) |
| `data/context-summaries/context_summary.json` | National and provincial contact follow-up day by day through 31 October (l. 5911); Ituri's complete failure to transmit alert and contact data on 25 October (ll. 8266, 33177); the Tshopo **health-personnel strike and assaults on response teams** disturbing surveillance 26–31 October (l. 34307); Africa CDC health-worker counts (l. 712) |
| `data/pharma-summaries/pharma_summary.json` | ERVEBO frontline-provider campaign head-counts through 31 October (ll. 7651, 7654); the fact that several research programmes continue in Ituri (ll. 5132, 5474) — head-counts and existence only |
| `forecasts/numbers/2026-10-27.csv`, `reasoning/2026-10-27_numbers-forecast.md` | My previous round, used as a prior and scored in §8. **No `prior_forecasts/` mount this session** |

Latest authoritative report in repo: **INSP SitRep N°170, reporting day 2026-10-31**. Latest independent cross-checks: **Africa CDC situation report No. 159** (published 1 November 2026, reporting through 30 October) and **WHO AFRO external situation report 23** (through 19 October), the latter still the only external 21-day growth estimate in the repository.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples analysed and the resulting positivity percentages, alert and contact-follow-up head-counts and coverage rates, bed occupancy and admission/discharge counts, vaccination head-counts — together with the high-level statement that no pharmaceutical intervention is operating at a scale capable of bending the national curve inside the window. Where `pharma_summary.json` mixes campaign head-counts with research-programme material, I took only the head-counts and the bare fact that programmes are ongoing. I did not retrieve, restate, transform or reconstruct any laboratory, sampling, diagnostic, pathogen-handling, clinical-treatment, dosing or study-design detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate and ignored the rest.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-September = 31+28+31+30+31+30+31+31+30 = **273**; to end-October = 273+31 = **304**.
- 2026-10-31 → day-of-year 304; (304−1) mod 7 = 303 mod 7; 7×43 = 301, so 303−301 = **2**; Thu+2 = **Saturday** ✓ (so the anchor is again a Saturday, as last round).
- 2026-11-03 → day 307; 306 − 301 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).
- 2026-11-08 → day 312; 311 − 308 = 3 → **Sunday** ✓. 11-15 → day 319; 318 − 315 = 3 → Sunday ✓. 11-22 → day 326; 325 − 322 = 3 → Sunday ✓. 11-29 → day 333; 332 − 329 = 3 → Sunday ✓.

The first four Sundays strictly after 2026-11-03 are therefore **11-08, 11-15, 11-22, 11-29**, matching the contract.

**Anchor.** `anchor_date` = **2026-10-31** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **10,467 confirmed cases** and **5,103 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-10-31,10467,5103,2824,,,980,`; the metadata `insp_fallback` block for 2026-10-31 (SitRep N°170) with `national_cumulative_confirmed_cases: "10467"`, `..._deaths: "5103"`; and the N°170 narrative in `spread_summary.json` l. 1103 — *"53 new confirmed cases … in three provinces — Ituri (32), Nord-Kivu (18) and Haut-Uélé (3) — together with 45 confirmed deaths (26 community deaths confirmed by post-mortem swab, namely Ituri 13, Nord-Kivu 12 and Haut-Uélé 1, and 19 deaths of confirmed cases in treatment centres, Ituri 15 and Nord-Kivu 4); 53 of 421 samples analysed were positive for Bundibugyo virus (12.6% positivity) … Cumulative national totals reach 10 467 confirmed cases and 5 103 confirmed deaths (case fatality 48.8%), with 67 of 178 health zones (37.6%) affected across eight provinces."* Reported cumulative CFR 5,103/10,467 = **48.753%**, matching INSP's printed 48.8% ✓. Case closure: 10,414 + 53 = 10,467 ✓.

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-11-08 | **8** | 11-01 … 11-08 inclusive — a **bridging interval one day longer than a week** (Oct has 31 days: 31−31 = 0 days left in October, then 8 days of November to 11-08) |
| +2 | 2026-11-15 | 15 | the 7 days 11-09 … 11-15 |
| +3 | 2026-11-22 | 22 | the 7 days 11-16 … 11-22 |
| +4 | 2026-11-29 | 29 | the 7 days 11-23 … 11-29 |

`cumulative` = the reported cumulative count on `horizon_date`.

**Consequence of the Saturday anchor.** The +1 window is 8 days: Sunday 11-01 plus the full Mon–Sun week 11-02…11-08. As in the last three rounds I apply **no day-of-week adjustment** — the Sunday weight has flipped from lowest (49 on 09-27, 61 on 09-20) to highest (88 on 10-11, 97 on 10-18) and back toward the middle (96 on 10-25) inside eight weeks. Instead I take a day-of-week-balanced base (the trailing-14 weekly rate, which contains each weekday exactly twice) and scale it by 8/7, absorbing the extra day into σ_L.

## 3. Pipeline closure, and the one-day death excursion

The INSP narrative in `spread_summary.json` l. 1103 gives national new confirmed cases and deaths for every reporting day 10-25 → 10-31. Combined with the CSV cumulatives:

| day | SitRep | new cases (narrative, provincial split) | cum. cases (CSV) | implied daily | new deaths (community + CTE) | cum. deaths (CSV) | implied daily |
|---|---|---|---|---|---|---|---|
| 10-24 (Sat) | N°163 | 88 | 9,964 | 88 | 38 (26+12) | 4,841 | 38 |
| 10-25 (Sun) | N°164 | 96 (NK 58, Ituri 32, Tshopo 6) | 10,060 | **96** ✓ | 46 (40+6) | 4,887 | **46** ✓ |
| 10-26 (Mon) | N°165 | 81 (Ituri 36, NK 36, HU 6, Tshopo 3) | 10,141 | **81** ✓ | 41 (28+13) | 4,928 | **41** ✓ |
| 10-27 (Tue) | N°166 | 52 (Ituri 31, NK 16, Tshopo 3, HU 2) | 10,193 | **52** ✓ | 32 (20+12) | 4,960 | **32** ✓ |
| 10-28 (Wed) | N°167 | **78** (Ituri 40, NK 30, HU 6, Tshopo 2) | 10,274 | **81** ⚠ | 32 (18+14) | 4,992 | **32** ✓ |
| 10-29 (Thu) | N°168 | 77 (NK 45, Ituri 28, HU 3, Tshopo 1) | 10,351 | **77** ✓ | 34 (20+14) | 5,026 | **34** ✓ |
| 10-30 (Fri) | N°169 | 63 (Ituri 34, NK 25, HU 4) | 10,414 | **63** ✓ | 32 (23+9) | **blank** | — |
| 10-31 (Sat) | N°170 | 53 (Ituri 32, NK 18, HU 3) | 10,467 | **53** ✓ | 45 (26+19) | 5,103 | — |

Checks, all by hand:
- **Case closure holds on six of seven days:** 9,964+96 = 10,060 ✓; 10,060+81 = 10,141 ✓; 10,141+52 = 10,193 ✓; 10,274+77 = 10,351 ✓; 10,351+63 = 10,414 ✓; 10,414+53 = 10,467 ✓. The one gap is **10-28**, where the narrative's provincial split sums to 78 (40+30+6+2) and the lab report also gives 78 positives, but the series moves 10,193 → 10,274, i.e. **81**. Three cases, 0.6% of a week. **Per the data-discipline rule the `data/processed/` series governs:** I use 81. The alternative narrative reading would put the 7-day case total at 500 rather than 503 (−0.6%), which changes no published value at the stated precision.
- **Seven-day case total (series):** 96+81+52+81+77+63+53 = **503**. Cross-check against the cumulatives: 10,467 − 9,964 = **503** ✓.
- **How I handle the blank 2026-10-30 death cell.** The series publishes no value. The narrative does: N°169 records **32 confirmed deaths on 30 October** (23 community post-mortem — Ituri 12, Nord-Kivu 8, Haut-Uélé 3 — plus 9 intra-CTE, Ituri 7 and Nord-Kivu 2) and N°170 records **45 on 31 October**. Taking the two published neighbours, 5,026 (10-29) + 32 + 45 = **5,103** = the 10-31 value exactly. So the blank is *bridgeable*: the week's seven daily death counts are 46, 41, 32, 32, 34, 32, 45, summing to **262**, and 5,103 − 4,841 = **262** ✓. **I do not impute a value into the series.** I use only the 7-day total (262), which is what the anchor arithmetic requires, and I note in §7.1 that the single missing day is one reason σ_L is not cut further.
- **Why the cell is blank — the Ituri death harmonisation.** N°169 printed national cumulative deaths of **5,372** (CFR 51.6%) and stated that the totals *"incorporate a data-harmonisation exercise carried out on 29 October 2026 for Ituri Province, affecting 97% of its health zones and raising its cumulative death count from 3436 to 3750"* (3,769 in the provincial table). The metadata `insp_gap_fallbacks` entry for 2026-10-30 carries that 5,372. It exceeds the 10-31 value of 5,103, so the combined series drops it. N°170 then printed Ituri at **7,412 confirmed cases and 3,483 confirmed deaths (CFR 47.0%)** against N°169's 7,380 / 3,769 — the harmonisation was withdrawn at provincial level too. Arithmetic of the step: Ituri's pre-harmonisation 10-30 total was 3,436 + 19 (its 10-30 deaths: 12 community + 7 CTE) = **3,455**, and 3,455 + 28 (its 10-31 deaths: 13 + 15) = **3,483** ✓. So the withdrawn step was 3,769 − 3,455 = **314** on the provincial table, 3,750 − 3,455 = **295** on the highlights, and 5,372 − 5,058 = **314** nationally. I size it at **≈280** (slightly below the printed values, to allow for a partial or phased re-application) and attach probability to it in §7.3.
- **Independent cross-check.** Africa CDC situation report No. 159 (published 1 November 2026, reporting through 30 October) is in the repository and corroborates the provincial picture (e.g. Nord-Ubangi at 6 cumulative confirmed cases, 1 death, 2 of 11 health zones, no new case on the reporting day; continued Kenyan and Nigerian imported outbreaks, excluded from the DRC series). The summary does not restate DRC national cumulatives, so the only external 21-day growth estimate remains **WHO AFRO SR23** (through 19 October): *1,466 confirmed cases in 29 Sep – 19 Oct against 1,328 in 8–28 Sep (+10.4%), and 692 confirmed deaths against 644 (+7.5%)* → **1.0335/week for cases, 1.0244/week for deaths**.

## 4. Reporting artefacts identified and how they were handled

**4.1 One discrete harmonisation, published and withdrawn inside 24 hours.** Described in §3. The outbreak's precedents are that harmonisations *do* eventually land: the June DHIS2 harmonisation, the 22 July provincial-database harmonisation, the 22 July consolidation (+369 confirmed cases and +236 deaths in one day), the August North Kivu and Haut-Uélé death harmonisations. Against that, this one was explicitly reversed the next day at both national and provincial level, which is evidence it failed validation. I split the difference: **median unaffected, upper tail materially fattened** (§7.3).

**4.2 No other backlog, reclassification or consolidation language in the window.** A full-text search of `spread_summary.json` for backlog / retrospective / reclassification / harmonisation / consolidation returns matches dated June–August 2026 plus the single 29 October Ituri exercise. Daily case closure is exact on six of seven days.

**4.3 Testing volume has turned DOWN while cases held flat — the opposite of last week.** From `npi_summary.json` l. 4101, national samples analysed and positives:

| day | samples | positives | positivity | Ituri (samples / pos) | North Kivu (samples / pos) |
|---|---|---|---|---|---|
| 10-25 | 479 | 96 | 20.1% | 257 / 32 | 189 / 58 |
| 10-26 | 383 | 81 | 21.4% | 185 / 36 | 156 / 36 |
| 10-27 | 474 | 52 | 11.0% | 238 / 31 | 213 / 16 |
| 10-28 | 488 | 78 | 16.0% | 230 / 40 | 239 / 30 |
| 10-29 | 430 | 77 | 17.9% | 218 / 28 | 172 / 45 |
| 10-30 | 439 | 63 | 14.4% | 206 / 34 | 208 / 25 |
| 10-31 | 421 | 53 | 12.6% | 216 / 32 | 167 / 18 |

Seven-day totals by hand: samples 479+383 = 862; +474 = 1,336; +488 = 1,824; +430 = 2,254; +439 = 2,693; +421 = **3,114**. Positives 96+81 = 177; +52 = 229; +78 = 307; +77 = 384; +63 = 447; +53 = **500**. Positivity 500/3,114 = **16.06%**, on **444.9 samples/day** and 71.4 positives/day.

Four consecutive matched blocks:
- **10-04…10-10:** 2,824 samples, 434 positives → 15.37%, **403.4/day**, 62.0 cases/day
- **10-12…10-18:** 3,147 samples, 487 positives → 15.48%, **449.6/day**, 69.6 cases/day
- **10-19…10-24:** 3,063 samples, 422 positives → 13.78%, **510.5/day**, 70.3 cases/day
- **10-25…10-31:** 3,114 samples, 500 positives → **16.06%**, **444.9/day**, **71.4 cases/day**

**This reverses last round's reading.** Throughput fell **12.8%/day** and positivity rose **2.3 points**, while reported cases per day were again essentially flat (70.3 → 71.4). Last round I discounted part of the case level as testing scale-up; that discount is no longer supported — the reported case count held up on 13% fewer samples. I therefore **retire the "counts are volume-driven" downward argument** and let the level stand on its own. Provincially, **Ituri**: 1,550 samples / 233 positives = **15.03%** on 221.4/day, against 1,491 / 219 = 14.69% on 248.5/day — volume **−10.9%/day**, positivity +0.3 pt, cases/day **−8.8%** (36.5 → 33.3). **North Kivu**: 1,344 / 228 = **16.96%** on 192.0/day, against 1,372 / 177 = 12.90% on 228.7/day — volume **−16%/day**, positivity **+4.1 pt**, cases/day **+10.4%** (29.5 → 32.6).

**4.4 Alert transmission improved slightly; Ituri went dark for one day.** Alerts (`npi_summary.json` l. 973): 1,839 (10-25, **five** provinces), 4,203 (10-26, six), 3,990 (10-27, five), 3,743 (10-28, six), 2,790 (10-29, five), 3,802 (10-30, six), 3,246 (10-31, five). Sum 23,613, mean **3,373/day**, against 3,407.5/day the week before — flat. Coverage improved from four-to-five provinces to five-to-six. But on **25 October Ituri — 71.7% of the cumulative burden that day — transmitted no alert indicators and no contact-follow-up data at all** (`context_summary.json` ll. 8266, 33177), and its 1,839-alert national total is the thinnest day in the record. Validated-as-suspect rates ran 12.2–16.3%.

**4.5 Geographic footprint essentially stable; one new zone.** The count moved from 66 of 178 health zones (37.1%) to **67 of 178 (37.6%)** on 10-28 and held there through 10-31, across the same eight provinces (Ituri 28/36, Nord-Kivu 17/34, Haut-Uélé 7/13, Tshopo 7/23, Bas-Uélé 4/11, Sud-Kivu 1/34, Sud-Ubangi 1/16, Nord-Ubangi 2/11) and 246 of 3,104 health areas (7.9%). Ituri's share of cumulative confirmed cases continued its slow drift down: 71.7% (10-25) → 71.5% → 71.4% → 71.2% → 71.0% → 70.9% → **70.8% (10-31)**.

**4.6 Response indicators: Ituri improving, North Kivu deteriorating.** National contact follow-up (`context_summary.json` l. 5911): 81.6% on 10-25 (16,205 of 19,853, **Ituri absent**), 84.5% on 10-26 (29,528 of 34,935), 85.4% on 10-27, **87.2% on 10-28** (31,489 of 36,095), then falling back on 10-29 → 10-31. Provincially on 10-31: **Ituri 94.3% (16,133 of 17,106)** against 76.7% in early October and a pool up from 13,634 on 10-28; **North Kivu 79.3% (12,314 of 15,533, with Beni at 66.2% and Kalunguta at 61.9%)**; Haut-Uélé 79.4%. INSP attributes the Tshopo shortfall (69.0% on 10-28, the lowest in the country) to a **strike of health personnel together with aggressions and threats against the response teams**, which it reports as disturbing surveillance and contact follow-up on 26–31 October (l. 34307), with 502 contacts unreachable in the province on 26 October. Points of entry: 303,464 travellers on 10-27 and 330,106 on 10-28, 97% screened, reporting completeness 83–85%.

**4.7 Care-pipeline pressure has shifted from Ituri to North Kivu — and this matters for the death series.** From `npi_summary.json` l. 6495: **Ituri** occupancy fell from 48–49% a week earlier to 40.3% (10-25), 40.6%, 34%, 37%, 40%, 38% and **37% on 10-31** (385 patients: 135 confirmed, 250 suspected), with the Kasenyi treatment centre not reporting on 10-30 because of a **strike of its providers**. **North Kivu** ran 497 (10-25), 536, 523, 508, 546, 506 patients under care with centre occupancy **86.3–88.5%** and **154–188 patients held outside the treatment and transit structures**. National patients in isolation: 980 at the anchor. Recoveries rose 2,670 → 2,824 over the seven days = **22.0/day**, up from 20.0/day.

**4.8 Ascertainment tilt flattened.** Community post-mortem confirmations as a share of the day's confirmed cases: 40/96, 28/81, 20/52, 18/78, 20/77, 23/63, 26/53 → **175 of 500 = 35.0%**, against 144 of 422 = 34.1% the week before. Intra-CTE deaths: 6+13+12+14+14+9+19 = **87 over 7 days = 12.4/day**, down from 16.0/day. Confirmations among the living: (500 − 175)/7 = **46.4/day**, essentially unchanged from 46.3/day. So the post-mortem share has stopped climbing and the intra-CTE death rate has fallen back — which is why I let the marginal CFR drift down rather than up (§6).

## 5. Case dynamics (arithmetic)

### 5.1 Trailing-7 totals

Trailing seven-day confirmed cases, cum(d) − cum(d−7):

| ending | value | | ending | value |
|---|---|---|---|---|
| 10-24 | 9,964 − 9,455 = **509** | | 10-28 | 10,274 − 9,765 = **509** |
| 10-25 | 10,060 − 9,552 = **508** | | 10-29 | 10,351 − 9,816 = **535** |
| 10-26 | 10,141 − 9,637 = **504** | | 10-30 | 10,414 − 9,876 = **538** |
| 10-27 | 10,193 − 9,704 = **489** | | 10-31 | 10,467 − 9,964 = **503** |

Sum of the eight = 509+508 = 1,017; +504 = 1,521; +489 = 2,010; +509 = 2,519; +535 = 3,054; +538 = 3,592; +503 = 4,095. Mean = 4,095/8 = **511.9**. Band 489–538, no trend; the anchor's 503 sits slightly below the middle.

Daily counts over the last 14 days: 61, 51, 60, 88, 96, 81, 52, 81, 77, 63, 53 — with 85, 67 at the front (10-19, 10-20). Mean of the last 7 = **71.86/day**; mean of the last 14 = 1,012/14 = **72.29/day**; mean of the last 21 = 1,489/21 = **70.90/day**; mean of the last 28 = 1,923/28 = **68.68/day**.

### 5.2 Saturday-aligned weekly totals (the anchor is a Saturday)

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 09-26 | 8,067 | 395 | — |
| 10-03 | 8,544 | 477 | 1.208 |
| 10-10 | 8,978 | 434 | 0.910 |
| 10-17 | 9,455 | 477 | 1.099 |
| 10-24 | 9,964 | 509 | 1.067 |
| 10-31 | **10,467** | **503** | **0.988** |

The series has turned down for the first time since 10-10, but by 1.2% — well inside its own noise.

### 5.3 Top-down rate estimators (all by hand)

**Log-linear fit to the six Saturday weeks** (395, 477, 434, 477, 509, 503; x = 0…5). ln: 5.978886, 6.167516, 6.073045, 6.167516, 6.232447, 6.220590. Sum = 36.840000, mean **6.140000**. x̄ = 2.5, Sxx = 2(6.25+2.25+0.25) = **17.5**.
Deviations: −0.161114, +0.027516, −0.066955, +0.027516, +0.092447, +0.080590.
Sxy = (−2.5)(−0.161114) + (−1.5)(0.027516) + (−0.5)(−0.066955) + (0.5)(0.027516) + (1.5)(0.092447) + (2.5)(0.080590) = 0.402785 − 0.041274 + 0.033478 + 0.013758 + 0.138671 + 0.201475 = **0.748893**.
slope = 0.748893/17.5 = 0.042794 → **r = e^0.042794 = 1.0437**; fitted level at x = 5: e^(6.140000 + 0.106985) = e^6.246985 = **516.5**.
Residuals: −0.054129, +0.091707, −0.045558, +0.006119, +0.028256, −0.026395 (sum 0.000000 ✓); Σ² = 0.002930+0.008410+0.002076+0.0000374+0.000798+0.000697 = **0.014948** on 4 df → s = **0.0611** in logs (down from 0.0670 last round).

**Saturday-week geometric means.** 395 → 503 over 5 steps: ln(1.273418) = 0.241704, /5 = 0.048341 → **1.0495/week**. 434 → 503 over 3 steps: ln(1.158986) = 0.147546, /3 = 0.049182 → **1.0504/week**. 477 → 503 over 2 steps: ln(1.054507) = 0.053072, /2 = 0.026536 → **1.0269/week**. 509 → 503 over 1 step: **0.9882/week**.

**Day-of-week-balanced 14-day blocks** (each weekday exactly twice), as weekly rates: 867/2 = 433.5 (to 09-26); 872/2 = 436.0 (10-03); 911/2 = 455.5 (10-10); 911/2 = 455.5 (10-17); 986/2 = 493.0 (10-24); 1,012/2 = **506.0 (10-31)**. Last step 506.0/493.0 = **1.0264/week**; over 5 steps 433.5 → 506.0: ln(1.167243) = 0.154636, /5 = 0.030927 → **1.0314/week**.

**21-day blocks**, weekly rates: 1,344/3 = 448.0 (to 10-03), 1,306/3 = 435.3 (10-10), 1,388/3 = 462.7 (10-17), 1,420/3 = 473.3 (10-24), 1,489/3 = **496.3 (10-31)**. Last step 496.3/473.3 = **1.0486/week**; over 4 steps: ln(1.107813) = 0.102376, /4 = 0.025594 → **1.0259/week**.

**28-day blocks**: 1,897/4 = 474.25 (to 10-24), 1,923/4 = **480.75 (10-31)**; step **1.0137/week**.

**Independent estimate.** WHO AFRO SR23: +10.4% over 21 days → **1.0335/week**.

**Long-window.** Sunday week ending 08-16 (5,021 − 4,381 = 640/week, the peak) → Sunday week ending 10-25 (10,060 − 9,552 = 508) is 10 weekly steps: 508/640 = 0.79375; ln = −0.230987, /10 = −0.023099 → **0.9772/week**.

So the estimators now span **r ≈ 0.977 to 1.050** (last round: 0.970 to 1.083), with a centre of gravity around **1.02–1.03**. The spread has narrowed by about a third, which is the main justification for cutting σ_r in §7.1.

### 5.4 Provincial decomposition — Ituri easing, North Kivu still accelerating

| province | 6 d to 10-24 | 7 d to 10-31 (narrative) | per-day ratio | samples/day (prior wk → now) | positivity (prior wk → now) |
|---|---|---|---|---|---|
| Ituri | 219 (36.5/d) | **233 (33.3/d)** | **0.91** | 248.5 → **221.4** | 14.69% → **15.03%** |
| North Kivu | 177 (29.5/d) | **228 (32.6/d)** | **1.10** | 228.7 → **192.0** | 12.90% → **16.96%** |
| Haut-Uélé | 21 (3.5/d) | 24 (3.43/d) | 0.98 | — | — |
| Tshopo | 4 (0.67/d) | 15 (2.14/d) | 3.21 | — | — |
| Nord-Ubangi | 1 | 0 | — | — | — |
| **total** | **422 (70.3/d)** | **500 (71.4/d)** | **1.02** | 510.5 → **444.9** | 13.78% → **16.06%** |

Provincial sums checked by hand: Ituri 32+36+31+40+28+34+32 = **233**; North Kivu 58+36+16+30+45+25+18 = **228**; Haut-Uélé 0+6+2+6+3+4+3 = **24**; Tshopo 6+3+3+2+1+0+0 = **15**. Total 233+228+24+15 = **500**, three below the series' 503 (the 10-28 gap, §3).

- **Ituri is easing on counts for a second week** (38.0 → 36.5 → 33.3 cases/day), now on *falling* sample volume with positivity flat — so this is no longer the clean "more testing, fewer cases" signature of last week, and I damp it accordingly. Its contact-follow-up pool grew to 17,106 with 94.3% seen, which can feed future confirmations.
- **North Kivu is still the engine**: 32.6 cases/day against 29.5, positivity up 4.1 points on 16% fewer samples, centre occupancy 86–88.5% with 150–190 patients outside the structures, follow-up down to 79.3%. Beni alone ran 13 of the 18 confirmations on 10-31 and 13 of 25 on 10-30.
- **Tshopo has re-ignited and then gone quiet**: 6, 3, 3, 2, 1, 0, 0 across the week, against 4 cases in the previous six days — amid a health-personnel strike and assaults on the response teams, which both suppress and delay reporting.
- **The remaining periphery is near zero**: Haut-Uélé ~3.4/day; Nord-Ubangi, Bas-Uélé, Sud-Ubangi and Sud-Kivu contributed nothing countable in the week.

### 5.5 Forward build and chosen central path

**Base level L.** Candidates at the anchor: trailing-7 = 503; trailing-14 weekly rate = 506; trailing-21 = 496.3; trailing-28 = 480.75; mean of the last eight trailing-7s = 511.9; six-week Saturday log-linear fitted = 516.5.

I take the **trailing-14 weekly rate (506)** as the day-of-week-balanced estimator — it contains each weekday exactly twice, so it is immune to the Sunday instability of §2 — with a small centring uplift: the 14-day window is centred ~3.5 days before the anchor, so at r ≈ 1.01/week the level *at* the anchor is 506 × 1.01^0.5 ≈ 508.5. Rounding between that, the trailing-7 (503) and the mean-of-trailing-7s (512), I carry **L = 507/week (72.43/day)**, up from 495 last round. (Using the narrative's 500 rather than the series' 503 would move L by ~0.6%, i.e. nothing at the stated precision.)

**Scenario mixture (top-down).** Three coherent stories about the *sustained* weekly factor from L = 507:

| scenario | weight | r path | W1, W2, W3, W4 |
|---|---|---|---|
| A. Easing resumes (Ituri — 70.8% of cumulative burden — down 8.8%/day over the week and 12% over the fortnight; Ituri follow-up up to 94.3% on a 17,106 pool; Ituri CTE occupancy down from 48% to 37%; intra-CTE deaths down 16.0 → 12.4/day; the Saturday-week series turned down 509 → 503; one new health zone in two weeks) | **0.25** | 0.95, 0.93, 0.92, 0.91 | 482, 448, 412, 375 |
| B. Plateau (eight trailing-7 values in a 489–538 band with no trend; cases/day 69.6 → 70.3 → 71.4 over three weeks; eight provinces, 67 zones; alerts flat at ~3,373/day) | **0.45** | 1.00, 1.00, 0.99, 0.98 | 507, 507, 502, 492 |
| C. Continued intensification (North Kivu +10.4%/day for a second week, positivity 12.9% → 17.0%, occupancy 86–88.5% with 150–190 patients outside structures, follow-up down to 79.3% with Beni at 66.2%; national positivity up 2.3 points on 13% *fewer* samples, so counts are not volume-driven; Tshopo strike and assaults suppressing and delaying counts; WHO AFRO's independent "+10.4%/21 days, renewed intensification"; Ituri transmitted no alert or contact data at all on 10-25) | **0.30** | 1.06, 1.05, 1.04, 1.03 | 537, 564, 587, 604 |

Arithmetic of the scenario paths: A: 507×0.95 = 481.65; ×0.93 = 447.93; ×0.92 = 412.09; ×0.91 = 375.00. B: 507; 507; ×0.99 = 501.93; ×0.98 = 491.89. C: 507×1.06 = 537.42; ×1.05 = 564.29; ×1.04 = 586.86; ×1.03 = 604.47.

Weighted means: W1 = 0.25(481.65)+0.45(507)+0.30(537.42) = 120.41+228.15+161.23 = **509.79**; W2 = 111.98+228.15+169.29 = **509.42**; W3 = 103.02+225.87+176.06 = **504.95**; W4 = 93.75+221.35+181.34 = **496.44**. For a right-skewed mixture the median sits below the mean, by about 1.5% at +1 widening to 2.7% at +4: 509.79×0.985 = 502.1; 509.42×0.982 = 500.2; 504.95×0.977 = 493.3; 496.44×0.973 = 483.0 → **≈502, 500, 493, 483**.

**Provincial build (bottom-up).** Scaling the seven-day provincial totals to the series level (×503/500 = 1.006): Ituri 234, North Kivu 229, Haut-Uélé 24, Tshopo 15, others 0 → 502 ≈ 503 ✓.
- **Ituri** 234 at r = 0.98, 0.97, 0.96, 0.95 → **229, 222, 214, 203** (measured 0.91/week; damped hard, because this is now easing on *falling* test volume, and because I made the equivalent inference about Ituri three rounds ago and was wrong within a week)
- **North Kivu** 229 at r = 1.04, 1.03, 1.02, 1.01 → **238, 245, 250, 253** (measured 1.10; damped hard, because NK's weekly series 121/173/187/153/173/207/228 swings ±20% routinely)
- **Haut-Uélé** 24 flat → **24, 24, 24, 24**
- **Tshopo** 15 → **10, 9, 8, 8** (the 15 is front-loaded — 6 on 10-25, 0 on 10-30 and 10-31 — and the province's reporting is disrupted by a strike; I decay toward its longer-run 5–10/week)
- **Nord-Ubangi + Bas-Uélé + Sud-Ubangi together** → **2, 2, 2, 2** (zero observed, but Africa CDC No. 159 still lists Nord-Ubangi as affected with 6 cumulative cases; the boundary between "no case" and "no report" is unresolved)
Build totals: 229+238+24+10+2 = **503**; 222+245+24+9+2 = **502**; 214+250+24+8+2 = **498**; 203+253+24+8+2 = **490**.

**Blend** (simple average of the two routes): (502+503)/2 = 502.5 → **503**; (500+502)/2 = **501**; (493+498)/2 = 495.5 → **495**; (483+490)/2 = 486.5 → **487**.

Implied sustained weekly factors from L = 507: 503/507 = 0.992; 501/503 = 0.996; 495/501 = 0.988; 487/495 = 0.984. Geometric mean (487/507)^(1/4): ln(0.960552) = −0.040247, /4 = −0.010062, e^−0.010062 = **0.990/week**. That sits above the long-window geometric (0.977) and below every short-window estimator (0.988–1.050) and below WHO AFRO's 1.034. **It is again a plateau held marginally below flat**, because the largest province is easing on counts for a second week while the second-largest is accelerating, and the two nearly cancel.

**Converting to the horizons.** The +1 interval is **8 days**, so `new` at +1 = 503 × 8/7 = 574.86 → **575**. Horizons +2…+4 are 7 days each and take the weekly values directly.

**Median new cases: +1 = 575 (8 days), +2 = 501, +3 = 495, +4 = 487.**
**Median cumulative cases: 10,467 → 11,042 → 11,543 → 12,038 → 12,525.**

Cross-checks:
- Per-day: 575/8 = **71.88/day** at +1, against the anchor's day-of-week-balanced 72.29/day = **99.4%** — the +1 window is a near-pure persistence forecast. +4 runs at 487/7 = 69.6/day = **96.2%** of the current rate.
- Total +4 increment 575+501+495+487 = **2,058** over 29 days = **70.97/day = 98.2%** of the anchor rate.
- Observed 29-day increment ending 10-31 = 10,467 − 8,442 (10-02) = **2,025**; my forward 29 days is 2,058, i.e. **+1.6%**.
- Sanity bracket: four weeks flat at 507 ≈ 2,100 over 29 days; a sustained 0.95 gives 482+448+412+375 = 1,717 (29-day-adjusted ≈ 1,786); a sustained 1.05 gives 532+559+587+616 = 2,294 (≈ 2,370). My 2,058 sits just under flat, as intended.

## 6. Deaths (arithmetic)

### 6.1 The marginal CFR consolidated rather than continuing to climb

Trailing-7 confirmed deaths, cum(d) − cum(d−7), using the series where published and the bridged 10-30 value (5,058) only where a 10-30 end-point is needed: 280 (10-24), 285 (10-25), 282 (10-26), 273 (10-27), 265 (10-28), 269 (10-29), [255 (10-30)], **262 (10-31)**. The run peaked at 285 on 10-25 and has drifted down ~8% since.

Saturday-aligned weekly deaths: 202 (to 09-26), 213 (10-03), 222 (10-10), 225 (10-17), 280 (10-24), **262 (10-31)**; ratios 1.054, 1.042, 1.014, 1.244, **0.936**.

Pooled windows at the anchor, and the same windows one week earlier:

| window ending 2026-10-31 | deaths | cases | marginal CFR | same window ending 2026-10-24 |
|---|---|---|---|---|
| trailing 7 d | 5,103−4,841 = **262** | 503 | **52.09%** | 55.01% |
| trailing 14 d | 5,103−4,561 = **542** | 1,012 | **53.56%** | 51.22% |
| trailing 21 d | 5,103−4,336 = **767** | 1,489 | **51.51%** | 51.20% |
| trailing 28 d | 5,103−4,114 = **989** | 1,923 | **51.43%** | 49.55% |
| trailing 35 d | 5,103−3,901 = **1,202** | 2,400 | **50.08%** | 49.83% |
| cumulative | 5,103 | 10,467 | **48.75%** | 48.58% |

The five pooled marginals now sit in a **3.5-point band, 50.1%–53.6%**, against a 5.5-point band (49.6–55.0%) last round and a 0.7-point band (47.2–47.9%) two rounds ago. **The September-to-October step-up is real and has consolidated at roughly 51–53%; it is not continuing upward.** The 7-day reading fell 55.0% → 52.1%; the 14-day rose 51.2% → 53.6% only because the very high 10-25 week entered it.

**Mechanism, at the population level, from the repository.** Community post-mortem confirmations held at 35.0% of all confirmations (against 34.1%), confirmations among the living held at 46.4/day (against 46.3), and **intra-CTE deaths fell from 16.0/day to 12.4/day** (§4.8). Care-pipeline pressure moved from Ituri (occupancy 48% → 37%, 397–422 → 385 patients) to North Kivu (occupancy 86–88.5%, 150–190 patients outside structures). Ituri recoveries nationally rose to 22.0/day from 20.0/day. Net: the forces that drove the step-up have stopped intensifying, so I let the marginal CFR drift gently down rather than up. I use these only as high-level population-health context for a reported-count forecast; no clinical or operational detail is used or reconstructed.

### 6.2 Chosen death path

Two routes, deliberately reconciled rather than one trusted:
- **Level route.** Recent daily death rate: 262/7 = **37.43/day** (trailing-7), 542/14 = **38.71/day** (trailing-14), 175/5 = 35.0/day (last five days, 10-27…10-31). A base of ≈38.0/day (266/week) × 8 days = **304** at +1.
- **CFR route.** 575 forecast cases × a marginal CFR of 0.520 — the trailing-7 value, which also sits between the trailing-21/28 (51.4–51.5%) and the trailing-14 (53.6%) — gives **299** at +1.

I carry the midpoint, **+1 = 301 deaths**, i.e. 37.63/day (between the realised trailing-7 of 37.43 and trailing-14 of 38.71) and an implied marginal CFR of 301/575 = **52.35%**.

For +2…+4 I let the marginal CFR drift down toward the 28-day pooled value (51.4%) and slightly below, reflecting the flattening of the ascertainment tilt and the fall in intra-CTE deaths:
- +2: 501 × 0.518 = 259.5 → **260**
- +3: 495 × 0.514 = 254.4 → **254**
- +4: 487 × 0.510 = 248.4 → **248**

**Median new deaths: 301 (8 days), 260, 254, 248.**
**Median cumulative deaths: 5,103 → 5,404 → 5,664 → 5,918 → 6,166.**

Cross-checks:
- Weekly-equivalent death rates: 301 × 7/8 = **263.4**, then 260, 254, 248. Against the trailing-7 (262) and trailing-14 (271) — the path starts at the trailing-7 and drifts down ~1.3%/week.
- Implied sustained weekly death factor from 266: (248/266)^(1/4) = e^(ln0.932331/4) = e^(−0.070068/4) = e^−0.017517 = **0.983/week**, against 0.990/week for cases — i.e. the marginal CFR falls about 0.75%/week, from 52.35% to 51.0%.
- Implied cumulative reported CFR: 5,404/11,042 = **48.94%**; 5,664/11,543 = **49.07%**; 5,918/12,038 = **49.16%**; 6,166/12,525 = **49.23%** — rising gently from the anchor's 48.75%, as it must while the marginal (51.0–52.4%) exceeds the cumulative. Every value lies inside the observed range of pooled marginals since September (45.5–55.0%) and far below the resolved-outcome ratio 5,103/(5,103+2,824) = 5,103/7,927 = **64.37%** at the anchor.
- Total +4 death increment 301+260+254+248 = **1,063** on 2,058 cases = **51.65%** — consistent with the chosen marginals.
- WHO AFRO's independent 21-day death growth (+7.5% = 1.024/week) is above my 0.983 median; scenario C and the σ_r term cover it.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,&nbsp;&nbsp; k = 1…4

with m_k the medians of §5.5/§6.2 and three independent standard-normal shocks:

- **ξ, σ_L = 0.055** — uncertainty in the *current level* (507/week), shared identically by all four horizons. **Lowered from 0.060**: every day 10-09 → 10-31 carries a confirmed-case value, daily case closure is exact on six of seven new days, the laboratory positives reconcile with the series to within 3 over the week, and the week's seven narrative death counts sum exactly to the series' 262. Not lowered further because (i) the **+1 bridge is 8 days** and includes a Sunday whose relative weight has flipped twice in eight weeks, (ii) the **2026-10-30 confirmed-death cell is blank**, and (iii) **10-28 disagrees with both the narrative and the lab positives by 3 cases**.
- **ε, σ_r = 0.085** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. **Lowered from 0.095** because the estimator spread narrowed from 0.970–1.083 to 0.977–1.050 and the log residual scatter about the Saturday fit fell from 0.0670 to 0.0611. A 90% interval on r of 0.990 × exp(±1.645 × 0.085 × 1.10) = 0.990 × exp(±0.153827) = 0.990 × [0.857420, 1.166287] = **[0.849, 1.155]**, which brackets every estimator in §5.3 with room: 0.977, 0.988, 1.014, 1.026 (14-day step), 1.026 (21-day blocks), 1.027, 1.031, 1.034 (WHO AFRO), 1.044, 1.049, 1.050.
- **η_k, σ_obs = 0.090** — independent week-to-week observation noise. **Lowered slightly from 0.095**: alert transmission widened from four-to-five provinces to five-to-six, and the lab/series reconciliation is tight. Not lowered further because **Ituri transmitted no alert or contact data at all on 25 October**, a **health-personnel strike and assaults on response teams** disturbed surveillance in Tshopo on 26–31 October, the **Kasenyi treatment centre did not report on 30 October** because of a providers' strike, and daily case counts swung 52 → 96 inside the week.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. With σ_L² = 0.003025, σ_r² = 0.007225, σ_obs² = 0.008100, the correlation between the +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.003025 + 0.028900)/(0.135462 × 0.355985) = 0.031925/0.048222 ≈ **0.66**, rising to (0.003025 + 12×0.007225)/(0.275953 × 0.355985) = 0.089725/0.098238 ≈ **0.91** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window** — a week that comes in high does not make the next week more likely to come in low. That is a deliberately band-widening choice, since the realised Saturday-week log-ratios alternate in direction (1.208, 0.910, 1.099, 1.067, 0.988), but eleven steps cannot support estimating a lag-1 term.

Per-horizon log-sd for `new` (cases), σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = **0.011125**:
- k=1: √(0.011125 + 0.007225) = √0.018350 = **0.135462**
- k=2: √(0.011125 + 0.028900) = √0.040025 = **0.200062**
- k=3: √(0.011125 + 0.065025) = √0.076150 = **0.275953**
- k=4: √(0.011125 + 0.115600) = √0.126725 = **0.355985**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs²):
- +2 (m = 575, 501; Σ = 1,076; w = 0.534387, 0.465613): Σwk = 1.465613, squared 2.147822; Σw² = 0.502365 → √(0.003025 + 0.015518 + 0.004069) = √0.022612 = **0.150373**
- +3 (Σ = 1,571; w = 0.365996, 0.318905, 0.315086): Σwk = 1.949064, squared 3.798850; Σw² = 0.334932 → √(0.003025 + 0.027447 + 0.002713) = √0.033185 = **0.182167**
- +4 (Σ = 2,058; w = 0.279398, 0.243440, 0.240525, 0.236637): Σwk = 2.434401, squared 5.926308; Σw² = 0.251175 → √(0.003025 + 0.042823 + 0.002035) = √0.047883 = **0.218822**
- +1 is identical to `new`.

Every σ is then inflated by **1.10** for model misspecification (σ_lo), and σ_hi = 1.10 × σ_lo gives a **right-skewed** distribution (upside risks — a laboratory catch-up batch, a new ignition, a consolidation release, counts suppressed by the Tshopo strike or Ituri's dark day surfacing later — are fatter than downside ones). Final σ for cases:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.149008 / 0.163909 | 0.220068 / 0.242075 | 0.303548 / 0.333903 | 0.391584 / 0.430742 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.149008 / 0.163909 | 0.165410 / 0.181951 | 0.200384 / 0.220422 | 0.240704 / 0.264774 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1, m = 575**: lo90 = 575 × exp(−1.6449 × 0.149008) = 575 × exp(−0.245123) = 575 × 0.782608 = 450.0 → **450**; lo50 = 575 × exp(−0.100506) = 575 × 0.904379 = 520.02 → **520**; hi50 = 575 × exp(0.110556) = 575 × 1.116899 = 642.22 → **642**; hi90 = 575 × exp(0.269612) = 575 × 1.309456 = 752.94 → 753, then bumped to **791**.
- **cases `new` +4, m = 487**: lo90 = 487 × exp(−1.6449 × 0.391584) = 487 × exp(−0.644097) = 487 × 0.525136 = 255.74 → **256**; median **487**; hi90 = 487 × exp(0.708518) = 487 × 2.030977 = 989.09 → 989, bumped to **1,053**.
- **cases `cumulative` +3 increment, m = 1,571**: lo90 = 1,571 × exp(−1.6449 × 0.200384) = 1,571 × 0.719204 = 1,129.87 → 1,130, so cumulative = 10,467 + 1,130 = **11,597**; median 10,467 + 1,571 = **11,543**.

**The hi90 bump (cases).** At every horizon the strict lognormal 95th percentile is raised by **5.0% (+1), 5.5% (+2), 6.0% (+3), 6.5% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up batch; a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); counts suppressed by the Tshopo strike or Ituri's silent 25 October surfacing later; a genuine new ignition (one new health zone appeared on 28 October, and Nord-Ubangi showed on 16 October that the outbreak can still reach a new province). Cases `new`: 753→**791**, 746→**787**, 857→**909**, 989→**1,053**. Cases `cumulative` increment: 1,451→**1,531**, 2,258→**2,393**, 3,181→**3,388** (the +1 cumulative uses the same 791).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 450+349 = 799 | **820** | ✓ ≥ |
| cases lo10 at +2 | 564+487 = 1,051 | **1,054** | ✓ ≥ |
| cases median at +2 | 575+501 = 1,076 | **1,076** | ✓ = |
| cases hi10 at +2 | 587+516 = 1,103 | **1,101** | ✓ ≤ |
| cases hi50 at +2 | 642+590 = 1,232 | **1,217** | ✓ ≤ |
| cases lo90 at +3 | 450+349+300 = 1,099 | **1,130** | ✓ ≥ |
| cases lo10 at +3 | 564+487+476 = 1,527 | **1,533** | ✓ ≥ |
| cases hi10 at +3 | 587+516+516 = 1,619 | **1,615** | ✓ ≤ |
| cases lo90 at +4 | 450+349+300+256 = 1,355 | **1,385** | ✓ ≥ |
| cases lo10 at +4 | 564+487+476+464 = 1,991 | **1,997** | ✓ ≥ |
| cases median at +4 | 575+501+495+487 = 2,058 | **2,058** | ✓ = |
| cases hi10 at +4 | 587+516+516+514 = 2,133 | **2,128** | ✓ ≤ |
| cases hi50 at +4 | 642+590+620+651 = 2,503 | **2,460** | ✓ ≤ |
| cases hi90 at +4 | 791+787+909+1,053 = 3,540 | **3,388** | ✓ ≤ |
| deaths lo90 at +2 | 230+177 = 407 | **416** | ✓ ≥ |
| deaths lo10 at +2 | 295+252 = 547 | **548** | ✓ ≥ |
| deaths hi10 at +2 | 308+269 = 577 | **575** | ✓ ≤ |
| deaths lo10 at +4 | 295+252+244+236 = 1,027 | **1,029** | ✓ ≥ |
| deaths hi10 at +4 | 308+269+265+262 = 1,104 | **1,101** | ✓ ≤ |
| deaths hi90 at +4 | 555+500+515+555 = 2,125 | **1,781** | ✓ ≤ |

The margin is 1–5 units at the inner quantiles and 30–350 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (10,467 + 450 = 10,917 … 10,467 + 791 = 11,258; 5,103 + 230 = 5,333 … 5,103 + 555 = 5,658).

### 7.3 Deaths — lognormal part plus an explicit harmonisation point mass

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature. **σ_CFR is lowered this round** — to **0.062 (+1), 0.072, 0.082, 0.092 (+4)** for `new` (from 0.075/0.085/0.095/0.105), and 0.062, 0.067, 0.072, 0.077 for the `cumulative` increment (the CFR error averages across weeks). The reason is §6.1: the five pooled marginal windows now agree within 3.5 points (50.1–53.6%) where last round they spanned 5.5 points and the regime was visibly still moving. The resulting 90% range on the +1 marginal is roughly **0.473–0.580** around 0.524, and about **0.370–0.700** at +4.

Combined base σ for deaths `new`: √(σ_case,k² + σ_CFR,k²) = √(0.018350+0.003844) = √0.022194 = 0.148977 (+1); √(0.040025+0.005184) = √0.045209 = 0.212624 (+2); √(0.076150+0.006724) = √0.082874 = 0.287879 (+3); √(0.126725+0.008464) = √0.135189 = 0.367681 (+4). For the cumulative increment: 0.148977 (+1); √(0.022612+0.004489) = 0.164624 (+2); √(0.033185+0.005184) = 0.195879 (+3); √(0.047883+0.005929) = 0.231974 (+4). Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.163875 / 0.180262 | 0.233886 / 0.257275 | 0.316667 / 0.348334 | 0.404449 / 0.444894 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.163875 / 0.180262 | 0.181086 / 0.199195 | 0.215467 / 0.237014 | 0.255171 / 0.280688 |

Worked example (deaths `new` +1, m = 301): lo90 = 301 × exp(−1.6449 × 0.163875) = 301 × exp(−0.269558) = 301 × 0.763717 = 229.88 → **230**; lo50 = 301 × exp(−0.110534) = 301 × 0.895356 = 269.50 → **270**; hi50 = 301 × exp(0.121587) = 301 × 1.129288 = 339.92 → **340**; hi80 = 301 × exp(0.231024) = 301 × 1.259894 = 379.23 → **379**; strict lognormal hi90 = 301 × exp(0.296533) = 301 × 1.345200 = 404.91 → 405.

**The harmonisation point mass.** On top of the lognormal I mix in a discrete jump of **+280 confirmed deaths**, representing re-application of the Ituri data-harmonisation of 29 October (printed national step 314; printed Ituri steps 295 on the highlights and 314 on the provincial table; sized at 280 to allow for a partial or phased re-application). I assign a **total probability of 0.22** across the window, decaying slightly with horizon because the longer it stays withdrawn the less likely it returns: **p₁ = 0.07 (8-day window), p₂ = 0.06, p₃ = 0.05, p₄ = 0.04** (per-day 0.0088, 0.0086, 0.0071, 0.0057). The cumulative-increment rows use the running sums 0.07, 0.13, 0.18, 0.22.

Because each p_k < 0.07, the jump touches **only the 95th percentile** of each `new` row and the 95th percentile of each cumulative row; every other quantile is pure lognormal. Solving P(X > x) = 0.05 for the mixture, by hand (Φ evaluated from the standard normal table at the stated z):
- **deaths `new` +1**: 0.93·P(L>x) + 0.07·P(L>x−280) = 0.05. At x = 555: ln(555/301) = 0.611965, z = 0.611965/0.180262 = 3.395 → P(L>555) ≈ 0.0003; ln(275/301) = −0.090287, z = −0.090287/0.163875 = −0.551 → P(L>275) = 0.7092. 0.93(0.0003) + 0.07(0.7092) = 0.0003 + 0.0496 = **0.0499 ≈ 0.05** → hi90 = **555**.
- **deaths `new` +2** (p = 0.06), at x = 500: ln(500/260) = 0.653926, z = 2.542 → 0.0055; ln(220/260) = −0.167054, z = −0.714 → P = 0.7625. 0.94(0.0055) + 0.06(0.7625) = 0.0052 + 0.0458 = **0.0510** → hi90 = **500**.
- **deaths `new` +3** (p = 0.05), between x = 510 (0.0527) and x = 520 (0.0474) → hi90 = **515**.
- **deaths `new` +4** (p = 0.04), between x = 550 (0.0522) and x = 560 (0.0480) → hi90 = **555**.
- **deaths `cumulative` increment +2** (p = 0.13), between 880 (0.0582) and 900 (0.0477) → **896** → cumulative 5,103 + 896 = **5,999**.
- **deaths `cumulative` increment +3** (p = 0.18), between 1,280 (0.0582) and 1,330 (0.0416) → **1,305** → **6,408**.
- **deaths `cumulative` increment +4** (p = 0.22), between 1,760 (0.0545) and 1,800 (0.0459) → **1,781** → **6,884**.

This replaces the generic +5.0/5.5/6.0/6.5% hi90 bump on deaths (which would have given 425/419/477/550); the mixture value is larger at every horizon, and it already subsumes the generic discrete-event risk. The visible consequence is a **large gap between hi80 and hi90 on the death rows** (379 → 555 at +1): that is honest, and it is what a point mass looks like. Note the sanity check: had the harmonisation stood, the reported 7-day death increment to 10-31 would have been 5,417 − 4,841 = **576** instead of 262. A 95th percentile of 555 over 8 days is calibrated directly to an outcome that the record printed four days before the anchor.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **48.85%–48.93%** (lognormal) or 50.26% if the harmonisation lands; +2 **48.90%–49.07%** / 50.00%; +3 **48.94%–49.20%** / 49.83%; +4 **48.96%–49.59%** / 49.69%. The whole grid sits between the anchor's 48.75% and ~50.3%, below every pooled marginal measured this round (50.1–53.6%) and far below the 64.37% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ~41%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **341 → 438 → 609 → 797**; `cumulative` increment **341 → 711 → 1,263 → 2,003**. As fractions of the median: `new` 0.59 → 0.87 → 1.23 → 1.64; `cumulative` increment 0.59 → 0.66 → 0.80 → 0.97. Deaths, 90% `new` widths: **325 → 323 → 364 → 427**; as fractions of the median 1.08 → 1.24 → 1.43 → 1.72 (with the lognormal-only parts being 0.58 → 0.85 → 1.18 → 1.56).

- **Cases are tighter than last round at every horizon** (0.59 vs 0.64 at +1; 1.64 vs 1.85 at +4), because σ_r fell 0.095 → 0.085 and σ_obs 0.095 → 0.090 on the back of a narrower estimator spread, a tighter log-residual scatter, full daily publication and a seven-day lab/series reconciliation within 3 cases.
- **+1 is the tightest** because every reporting day in the anchor window is published, case closure holds on six of seven, the laboratory positives match the confirmed counts day by day, and most confirmations landing in the next eight days come from infections that have already occurred. It is not tighter still because the bridge is 8 days with a Sunday of unstable weight.
- **Deaths are relatively wider than cases at every horizon**, and much wider at +1, entirely because of the harmonisation point mass. Strip it out and the death bands are *narrower* than last round's (0.58 vs 0.72 at +1) — the CFR regime is better identified now than it was a week ago; it is the *reporting* of deaths, not their level, that is uncertain.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.977 (long-window geometric) against 1.050 (Saturday geometrics). Four weeks of that disagreement is a factor of (1.050/0.977)⁴ = 1.33; my +4 `new` 90% band spans a factor of 1,053/256 = **4.11** once observation noise and the discrete-event bump are added.

## 8. Scoring the previous round

`forecasts/numbers/2026-10-27.csv` was issued from anchor **2026-10-24 (9,964 / 4,841)** with horizon +1 = **2026-11-01** over 8 days (10-25…11-01). **No horizon has fully resolved** — the series ends 2026-10-31, so 7 of the 8 days of the +1 window are in. A partial score:

| target | prior median (8 d) | pro-rata ×7/8 | prior 10% band (×7/8) | prior 50% band (×7/8) | prior 90% band (×7/8) | realised 7 of 8 days | verdict |
|---|---|---|---|---|---|---|---|
| DRC new cases, 10-25→11-01 | **567** | 496.1 | 486.5–507.5 | 444.5–559.1 | 379.8–698.3 | **503** | **+1.4% — inside the central 10% band** |
| DRC new deaths, 10-25→11-01 | **303** | 265.1 | 259.0–272.1 | 234.5–303.6 | 196.9–386.8 | **262** | **−1.2% — inside the central 10% band** |
| Marginal CFR call (0.534 at +1) | — | — | — | — | — | 262/503 = **52.09%** | **2.5 points high — the best CFR call of the series** |
| Base weekly level (495) | — | — | — | — | — | realised trailing-14 rate **506** | **2.2% low** |
| Sustained weekly factor (0.9929) | — | — | — | — | — | realised Saturday-week factor 503/509 = **0.988** | **essentially exact** |

**Verdict: the best round of the series, on both metrics simultaneously.** To land exactly on the prior +1 medians, 2026-11-01 would have to print **64 new cases and 41 new deaths** — both squarely inside the recent daily ranges (52–96 cases; 32–46 deaths). The prior round's +2 median (495 cases over 11-02…11-08) is also consistent with this round's +1 median of 575 over 8 days: 575 − ~70 for 11-01 ≈ 505.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 inside the 50% band on every target; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 inside the central 10% band on every target; 10-13 low ~17%; 10-20 cases near-exact, deaths low ~15–20%; **10-27 inside the central 10% band on both metrics**. Of thirteen scored rounds, six low, four high, three central — no systematic directional bias. The persistent historical failure mode has been **lagging genuine regime changes by one round**; raising the CFR last round corrected that lag for the first time.

**What I changed as a result.**
- **Kept the method unchanged** — base from the day-of-week-balanced trailing-14, three-scenario mixture blended with a provincial build, CFR route reconciled with a level route. It worked on both metrics.
- **Re-levelled**: L 495 → **507** (realised trailing-14 weekly rate 506); marginal CFR 0.534 → **0.5235** at +1, decaying to 0.510 at +4 (the step-up consolidated at 51–53% rather than continuing to 55%+).
- **Narrowed σ_r (0.095 → 0.085) and σ_obs (0.095 → 0.090)**: the estimator spread contracted from 0.970–1.083 to 0.977–1.050, the Saturday-fit log residual from 0.0670 to 0.0611, and alert transmission widened.
- **Narrowed σ_CFR (0.075/0.085/0.095/0.105 → 0.062/0.072/0.082/0.092)**: five pooled marginal windows now agree within 3.5 points.
- **Added an explicit discrete death component** for the withdrawn Ituri harmonisation — a ~22% chance of a +280 step inside the window. This is the first time I have modelled a named, dated, already-printed reporting event rather than a generic tail bump.
- **Retired the "testing scale-up inflates reported counts" caveat** as a downward argument on the case median: national throughput fell 12.8%/day this week while reported cases held and positivity rose 2.3 points.
- **Still no day-of-week estimator**, even with an 8-day bridge: the Sunday weight has flipped twice in eight weeks.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul and 3 Oct; consolidated totals absorbed every gap, so gaps shift timing not level.
- **10,467 / 5,103 belongs to reporting day 2026-10-31**, verified three ways (CSV row; metadata `insp_fallback` for SitRep N°170; the N°170 narrative's 53 new cases and 45 new deaths against the 10-30 case row and the bridged 10-30 death value).
- **The 2026-10-30 confirmed-death blank is a withdrawn harmonisation, not a missing report.** The series governs: I use only the 7-day total of 262 (which closes exactly against the seven published daily death counts) and never write a value into the series. The 5,372 in the metadata is treated as a rejected observation, and the probability that it returns is carried explicitly in §7.3, not in the median.
- **The 3-case disagreement between the N°167 narrative (78 new cases) and the series-implied 81 on 2026-10-28 is immaterial.** The `data/processed/` series governs. Using the narrative instead would lower the base level by 0.6%.
- **The +1 window is an 8-day bridge containing one extra Sunday.** I scale the day-of-week-balanced weekly rate by 8/7 and make no day-of-week adjustment. If Sundays stay high (96 on 10-25, 97 on 10-18, 88 on 10-11), the +1 median is a little low; if September's low-Sunday pattern returns, it is a little high. Both are inside the band.
- 2026-10-07 and 2026-10-08 remain blank in the series; their contribution is fully captured by the 10-09 cumulative, and they lie outside every window used to set the base level or the CFR.
- **The marginal-CFR level is a reported-series phenomenon**, driven by a tilt toward post-mortem ascertainment, not by an inference about true lethality. I forecast reported counts only.
- All eight provinces continue to be counted inside the national total as they are at the anchor; Sud-Kivu, Sud-Ubangi, Bas-Uélé and Nord-Ubangi together contribute a handful.
- Positive re-samplings continue to be excluded from "new confirmed cases" (North Kivu's 38 follow-up re-samples on 10-30 and Ituri's on 10-31 are reported separately from the new-sample positives).
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The ERVEBO campaign in the repository is a frontline-provider programme: North Kivu had vaccinated **800 of 7,105 expected frontline providers in Beni (11.3%) as of 30 October, rising to 1,000 (14.1%) on 31 October**, having received 2,600 doses of which 1,600 remained (`pharma_summary.json` ll. 7651, 7654); Ituri's provider campaign and several research programmes continue. Against a national curve running at ~507 confirmed cases a week in a population of millions, a few thousand vaccinated frontline providers cannot shift reported counts by 2026-11-29 on population-level arithmetic alone. I record this as a **null effect within the window** — not as an assumption that such interventions are absent or ineffective, only that the evidence does not support a measurable effect on reported counts at these horizons. I take only the head-counts and the fact that programmes exist; no design, protocol or clinical detail.
- **Non-pharmaceutical effects are supported, mixed in sign, and already embedded in the observed data.** Working downward: Ituri contact follow-up up to 94.3% on a 17,106 pool; Ituri CTE occupancy down from 48% to 37%; recoveries up to 22.0/day; only one new health zone in two weeks; 97% screening at 303,000–330,000 traveller passages. Working upward, and also already in the measured 503: North Kivu follow-up down to 79.3% (Beni 66.2%, Kalunguta 61.9%) with centre occupancy 86–88.5% and 150–190 patients outside the structures; a **health-personnel strike and assaults on response teams in Tshopo**, which INSP states are disturbing surveillance and contact follow-up and which left 502 contacts unreachable; a **providers' strike at the Kasenyi treatment centre**; Ituri transmitting no alert or contact data at all on 25 October. I do not credit or debit any of these a second time on top of the observed data; together they are why my median is a plateau rather than the mild growth most rate estimators favour.
- The medevacked cases in Europe and the Kenyan and Nigerian importations stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **Whether the Ituri death harmonisation returns.** This is the single largest uncertainty in the round and the weakest judgement in it. A formal reconciliation between the national Data Management pillar and the provincial incident management team, affecting 97% of Ituri's health zones, was published and then withdrawn within 24 hours. Every comparable exercise earlier in this outbreak (June DHIS2, 22 July provincial databases, August North Kivu and Haut-Uélé death harmonisations) eventually landed. I chose p = 0.22 over four weeks and a size of 280. I can defend the order of magnitude and not the number.
- **The sign of the sustained weekly case rate.** Eleven estimators span 0.977 to 1.050 and nine are above 1, but the Saturday-week series 395/477/434/477/509/503 contains a trough and a peak in six points. I cannot distinguish "plateau" from "slow growth"; my median of 0.990 is a decision under genuine ambiguity, and σ_r = 0.085 is sized to say so.
- **Whether Ituri's easing is real.** Cases/day −8.8% for a second week is the clearest two-week signal in the dataset, but it is now on *falling* sample volume with flat positivity, which is a much weaker signature than last week's −4% on +19% volume with −3.5 points positivity. I therefore damp Ituri to r = 0.98–0.95 rather than extrapolating 0.91.
- **North Kivu's trajectory.** Weekly 121, 173, 187, 153, 173, ~207, 228, with single days at 58 (10-25) and 16 (10-27). Anything from 0.85 to 1.30 is consistent with its own history. I carry 1.01–1.04.
- **Tshopo.** 14 cases in the week to 10-18, 4 in the six days to 10-24, 15 in the week to 10-31 with the last two days at zero — all while a health-personnel strike and assaults on response teams disrupt its surveillance. I carry 8–10/week; that is a guess within a factor of two.
- **Why Ituri's cumulative CFR (47.0%) remains ~20 points below North Kivu's zone-level CFRs** (Katwa 61.1%, Butembo 58.2%) while Ituri now supplies the larger share of intra-CTE deaths. I record the arithmetic and decline to explain it; it is why I do not use a provincial-mix model for deaths.
- **The comparability of the contact-follow-up denominators.** They moved from 19,853 across five provinces (Ituri absent) to 34,935 across six to 36,095 within four days. I use only the direction of the pool size and of the rate.
- **Incomplete provincial transmission.** Five of eight provinces on four of the seven days, and Ituri — 71.7% of the burden — silent on alerts and contacts for 25 October. Case notification on those days looks normal, so I assume it was unaffected; that is an assumption, and part of why the distribution is right-skewed.
- **Nord-Ubangi, Bas-Uélé, Sud-Ubangi, Sud-Kivu.** Zero confirmed cases countable in the week, but all four remain listed as affected provinces. I carry 2/week for the group; that is a guess within an order of magnitude.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With 35.0% of confirmations arriving post-mortem, contact follow-up at 79–94% against a 95% threshold and local zones at 62–71%, reported counts remain a lower bound on infections, and the reported CFR (48.75% cumulative; 64.37% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 8-day bridging interval** 2026-11-01 … 2026-11-08 (`days_from_anchor` = 8); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 15 / 22 / 29).
- Cumulative quantiles ≥ anchor (10,467 cases, 5,103 deaths) at every quantile and horizon — the minima are 10,917 and 5,333 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 10,917 ≤ 11,287 ≤ 11,597 ≤ 11,852; cases median 11,042 ≤ 11,543 ≤ 12,038 ≤ 12,525; cases hi90 11,258 ≤ 11,998 ≤ 12,860 ≤ 13,855; deaths lo90 5,333 ≤ 5,519 ≤ 5,675 ≤ 5,802; deaths median 5,404 ≤ 5,664 ≤ 5,918 ≤ 6,166; deaths hi90 5,658 ≤ 5,999 ≤ 6,408 ≤ 6,884).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 10,467+450 = 10,917 … 10,467+791 = 11,258; deaths 5,103+230 = 5,333 … 5,103+555 = 5,658.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly; `country` = DRC on every row; `forecast_date` = 2026-11-03 and `anchor_date` = 2026-10-31 on every row.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited with its line reference in §1. All arithmetic in §3–§7 was done by hand and is shown.
