# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-11-10 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-11-10T00:00Z — only material already committed in this repository at that moment
**Output CSV:** `forecasts/numbers/2026-11-10.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — after six weeks of plateau the reported case curve has turned down, and for the first time the decline carries a clean laboratory signature.** Weekly confirmed cases fell 503 → **453** (−9.9%) and weekly confirmed deaths 262 → **220** (−16.0%) in the Saturday week ending 2026-11-07, while national sample throughput rose slightly and positivity fell about two points (≈16.1% → ≈14.1%). Last round I forecast a plateau and ran **~10% high on cases and ~17% high on deaths** against the seven days of my +1 window that have resolved. I therefore move the median from "flat" to a **sustained ≈0.95/week decline for cases and ≈0.94/week for deaths**, re-level the base from 507 to **460/week**, and widen the rate uncertainty (σ_r 0.085 → 0.095) because a turning point is the hardest thing in the series to time. The withdrawn Ituri death harmonisation has now stayed withdrawn for eight further reporting days and the processed series carries 2026-10-30 deaths as 5,058 on the un-harmonised track, so I cut the discrete-jump probability from 0.22 to **0.12**.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-11-07** (last row `DRC,2026-11-07,10920,5323,2940,,,1010,`). Two structural features this round: **2026-11-02 has no row at all**, and **2026-10-30 confirmed deaths is no longer blank — it now carries 5,058** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds `latest_date: 2026-11-06` (cases 10,878, deaths 5,302, recovered 2,919, isolation 1,016); **2026-11-07 comes from `insp_fallback`** = SitRep N°177 (`insp.cd/sitrep-n177-mve-bdbv-07-11-2026/`, 10,920 / 5,323 / 2,940 / 1,010). `github_parser_conflicts` records **2026-10-30** (github 5,058 retained, parser 5,372 — the withdrawn harmonisation) and **2026-11-06** (github 10,878 retained, parser 10,879). No other conflict touches a confirmed-case or confirmed-death value in the window used to set the base |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP daily reports for reporting days **2026-11-01, 11-03, 11-04, 11-05, 11-06, 11-07** (screened 11-04 … 11-10) and one **WHO AFRO** file dated 2026-11-01 (screened 11-07). **There is no INSP report and no screened file for reporting day 2026-11-02** |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1138) with the day-by-day INSP narrative for SitReps **N°171, N°173–N°177**, each day's provincial case split, the community / intra-CTE split of each day's deaths, the national lab positivity, and the national cumulative at 11-07; Ituri provincial record (l. 2271); North Kivu (l. 6800); health-zone records Mongbwalu (l. 3034), Rwampara (l. 3917), Bunia (l. 4835), Nyankunde (l. 5687), Butembo (l. 7523); **WHO AFRO external situation report 24, data as of 1 November 2026** (l. 1138) |
| `data/npi-summaries/npi_summary.json` | **Daily national laboratory volume and positivity 1–6 November (l. 4216)** and the weekly block for 26 Oct – 1 Nov — the central quantitative input; alerts (l. 1003); contact follow-up (l. 2200); safe-and-dignified burials (l. 3228); isolation / CTE admissions, discharges and bed occupancy (l. 6640); points-of-entry screening (l. 8616) |
| `data/context-summaries/context_summary.json` | Contact follow-up day by day through 6 November (l. 5951); reporting completeness (l. 6905); laboratory equipment outages at Isiro, Kisangani and Buta (l. 9070); Ituri reception-capacity and transfer constraints (ll. 9627, 13064); point-of-entry alert handling (l. 10997) |
| `data/pharma-summaries/pharma_summary.json` | ERVEBO frontline-provider campaign head-counts for Beni through 5 November (l. 7821) and national bed counts (l. 1217); the bare fact that research programmes continue in Ituri (ll. 5217, 5569) — head-counts and existence only |
| `forecasts/numbers/2026-11-03.csv`, `reasoning/2026-11-03_numbers-forecast.md` | My previous round, used as a prior and scored in §8. **No `prior_forecasts/` mount this session**; the prior is in-repo |

Latest authoritative report in repo: **INSP SitRep N°177, reporting day 2026-11-07**. Latest independent cross-check: **WHO AFRO external situation report 24** (data as of 1 November 2026).

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples analysed and the resulting positivity percentages, alert and contact-follow-up head-counts and coverage rates, bed occupancy and admission/discharge counts, burial counts, vaccination head-counts — together with the high-level statement that no pharmaceutical intervention is operating at a scale capable of bending the national curve inside the window. Where `pharma_summary.json` mixes campaign head-counts with research-programme material, I took only the head-counts and the bare fact that programmes are ongoing. Where `npi_summary.json` and `context_summary.json` mention laboratory equipment, I took only the fact that capacity was constrained and the resulting sample throughput. I did not retrieve, restate, transform or reconstruct any laboratory, sampling, diagnostic, pathogen-handling, clinical-treatment, dosing or study-design detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate and ignored the rest.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-September = 31+28+31+30+31+30+31+31+30 = **273**; to end-October = 273+31 = **304**; to end-November = 304+30 = **334**.
- 2026-11-07 → day-of-year 304+7 = 311; (311−1) mod 7 = 310 mod 7; 7×44 = 308, so 310−308 = **2**; Thu+2 = **Saturday** ✓ (the anchor is again a Saturday).
- 2026-11-10 → day 314; 313 − 308 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).
- 2026-11-15 → day 319; 318 − 315 = 3 → **Sunday** ✓. 11-22 → day 326; 325 − 322 = 3 → Sunday ✓. 11-29 → day 333; 332 − 329 = 3 → Sunday ✓. 12-06 → day 304+30+6 = 340; 339 − 336 = 3 → **Sunday** ✓.

The first four Sundays strictly after 2026-11-10 are therefore **11-15, 11-22, 11-29, 12-06**.

**Anchor.** `anchor_date` = **2026-11-07** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **10,920 confirmed cases** and **5,323 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-11-07,10920,5323,2940,,,1010,`; the metadata `insp_fallback` block for 2026-11-07 (SitRep N°177) with `national_cumulative_confirmed_cases: "10920"`, `..._deaths: "5323"`; and the N°177 narrative in `spread_summary.json` l. 1138 — *"41 new confirmed cases of Ebola virus disease in the DRC, notified in three provinces — Ituri (24), North Kivu (12) and Haut-Uélé (5) — a 42.3% decrease on the previous day, together with 21 confirmed deaths (12 community deaths confirmed by post-mortem swab and 9 deaths in treatment centres); 41 of 423 samples analysed were positive for Bundibugyo virus (9.7% positivity). Cumulative national totals reach 10 920 confirmed cases and 5323 confirmed deaths (case fatality 48.7%), with 67 of 178 health zones (37.6%) affected across eight provinces … and 247 of 3104 health areas (8.0%)."* Reported cumulative CFR 5,323/10,920 = **48.746%**, matching INSP's printed 48.7% ✓.

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-11-15 | **8** | 11-08 … 11-15 inclusive — a **bridging interval one day longer than a week** |
| +2 | 2026-11-22 | 15 | the 7 days 11-16 … 11-22 |
| +3 | 2026-11-29 | 22 | the 7 days 11-23 … 11-29 |
| +4 | 2026-12-06 | 29 | the 7 days 11-30 … 12-06 |

`cumulative` = the reported cumulative count on `horizon_date`.

**Consequence of the Saturday anchor.** The +1 window is 8 days: Sunday 11-08 plus the full Mon–Sun week 11-09…11-15. As in the last four rounds I apply **no day-of-week adjustment** — the Sunday weight has been both the highest and the lowest day of the week inside the last eight weeks. Instead I take a day-of-week-balanced base and scale by 8/7, absorbing the extra day into σ_L.

## 3. Pipeline closure — one missing reporting day, and a one-case series/narrative gap

The INSP narrative in `spread_summary.json` l. 1138 gives national new confirmed cases and deaths for every reporting day 11-01 → 11-07 **except 11-02, for which no situation report exists** (no N°172 in the summary, no screened file, no CSV row). Combined with the CSV cumulatives:

| day | SitRep | new cases (narrative, provincial split) | cum. cases (CSV) | implied daily | new deaths (community + CTE) | cum. deaths (CSV) | implied daily |
|---|---|---|---|---|---|---|---|
| 10-31 (Sat) | N°170 | 53 | 10,467 | 53 | 45 (26+19) | 5,103 | 45 |
| 11-01 (Sun) | N°171 | 65 (NK 39, Ituri 19, HU 7) | 10,532 | **65** ✓ | 23 (20+3) | 5,126 | **23** ✓ |
| 11-02 (Mon) | — none | — | **no row** | — | — | **no row** | — |
| 11-03 (Tue) | N°173 | 62 (NK 36, Ituri 23, HU 3) | 10,668 | **136 over 2 days** | 34 (18+16) | 5,198 | **72 over 2 days** |
| 11-04 (Wed) | N°174 | 73 (NK 36, Ituri 30, HU 6, Tshopo 1) | 10,741 | **73** ✓ | 32 (23+9) | 5,230 | **32** ✓ |
| 11-05 (Thu) | N°175 | 62 (NK 32, Ituri 28, HU 1, Tshopo 1) | 10,803 | **62** ✓ | 37 (22+15) | 5,267 | **37** ✓ |
| 11-06 (Fri) | N°176 | **76** (Ituri 47, NK 24, HU 4, N-Ubangi 1) | 10,878 | **75** ⚠ | 35 (22+13) | 5,302 | **35** ✓ |
| 11-07 (Sat) | N°177 | 41 (Ituri 24, NK 12, HU 5) | 10,920 | **42** ⚠ | 21 (12+9) | 5,323 | **21** ✓ |

Checks, all by hand:
- **The missing 2 November does not lose any cases.** Cumulative differencing bridges it: 10,668 − 10,532 = **136** over two days, of which N°173 attributes **62** to the 3 November reporting day, leaving **74** for 2 November. Deaths: 5,198 − 5,126 = **72**, of which 34 belong to 3 November, leaving **38**. So the seven-day totals are intact.
- **Seven-day case total (series):** 10,920 − 10,467 = **503 − ?** No: 10,920 − 10,467 = **453**. Narrative cross-check: 65 + 74 + 62 + 73 + 76 + 41 = 391; using the series' 75 for 11-06 and 42 for 11-07 instead of the narrative's 76 and 41 gives 65 + 74 + 62 + 73 + 75 + 42 = **391**… the narrative and series totals for 11-06+11-07 are identical (76+41 = 117 = 75+42), so both routes give 65+74+62+73+117 = **391** for the six days 11-01…11-07 excluding nothing — let me restate cleanly: 65 (11-01) + 74 (11-02) + 62 (11-03) + 73 (11-04) + 62 (11-05) + 117 (11-06 and 11-07 combined) = **453** ✓ = 10,920 − 10,467 ✓.
- **The 11-06 one-case gap.** INSP N°176 printed a national cumulative of **10,879**; the processed series (GitHub-preferred, per `github_parser_conflicts`) carries **10,878**. The one unit propagates into 11-07 (series-implied 42 against the narrative's 41). **Per the data-discipline rule the `data/processed/` series governs**, and the two-day sum is identical either way, so nothing in this forecast depends on the choice.
- **Seven-day death total (series):** 5,323 − 5,103 = **220**. Narrative cross-check: 23 + 38 + 34 + 32 + 37 + 35 + 21 = **220** ✓.
- **The 2026-10-30 blank is gone and resolved downward.** Last round the series carried no confirmed-death value for 10-30 because INSP N°169 had printed 5,372 (incorporating the 29 October Ituri harmonisation) and N°170 then printed 5,103 for 10-31. The refreshed series now carries **5,058** for 10-30 — the GitHub value, retained over the parser's 5,372 (`github_parser_conflicts`, 2026-10-30). 5,058 + 45 = 5,103 ✓, exactly the bridge I used last round. **The harmonisation has therefore been withdrawn at national level in the consolidated feed, and Ituri's provincial series confirms it is withdrawn provincially too**: Ituri stands at **3,594 confirmed deaths on 11-07** (`spread_summary.json` l. 2271), and 3,483 (10-31) + 111 (the week's Ituri deaths) = 3,594 ✓ — i.e. on the un-harmonised track, nowhere near the 3,750/3,769 printed on 30 October.
- **Independent cross-check.** WHO AFRO external situation report 24 (data as of 1 November 2026) reports *"An additional 895 confirmed cases and 480 confirmed deaths were reported since situation report 23, bringing the cumulative total to 10 532 confirmed cases including 5 126 confirmed deaths (case fatality 48.7%)"*, and *"the seven-day moving average ranging between 67 and 76 confirmed cases per day during the reporting period, and 1 466 confirmed cases were notified nationally during 12 October – 1 November against 1 333 in the preceding 21 days (+10.0%)"*. Its cumulative for 1 November matches the series exactly (10,532 / 5,126) ✓. Its +10.0%/21 days converts to e^(ln1.10/3) = e^(0.0953102/3) = e^0.0317701 = **1.0323/week** — but its window **ends 1 November**, i.e. it contains none of the decline week, so it is a stale estimator this round (see §5.3).

## 4. Reporting artefacts identified and how they were handled

**4.1 A whole missing reporting day (2 November).** No sitrep, no screened file, no CSV row. Its 74 cases and 38 deaths were folded into the 3 November cumulative. Because I derive everything from cumulative differences, the weekly totals are exact. The residual risk is that a missing day also delays *some* confirmations beyond the folding, which would depress the measured week and inflate the next one. I do not adjust the median for this but it is one reason σ_L is raised (§7.1).

**4.2 The withdrawn Ituri harmonisation is now eight days old and has not returned.** The outbreak's precedents are that harmonisations usually land eventually (June DHIS2; 22 July provincial databases; the 22 July consolidation of +369 cases and +236 deaths in one day; the August North Kivu and Haut-Uélé death harmonisations). Against that: this one was reversed within 24 hours, the consolidated feed has now preferred the un-harmonised value at 10-30, and both national and Ituri provincial series have run eight further days cleanly on the un-harmonised track. **I cut the total probability of a ≈+280 death step inside the window from 0.22 to 0.12** (§7.3), keeping it non-zero because the formal exercise covered 97% of Ituri's health zones and such reconciliations recur.

**4.3 Testing volume held up or rose while cases fell — the cleanest decline signature yet.** From `npi_summary.json` l. 4216, national samples analysed and positives:

| day | samples | positives | positivity |
|---|---|---|---|
| 11-01 | 464 | 65 | 14.0% |
| 11-02 | — (no report) | [74 implied] | — |
| 11-03 | 441 | 62 | 14.1% |
| 11-04 | 526 | 73 | 13.9% |
| 11-05 | 454 | 62 | 13.7% |
| 11-06 | 456 | 76 | 16.7% |
| 11-07 | 423 | 41 | 9.7% |

Six-day totals by hand: samples 464+441 = 905; +526 = 1,431; +454 = 1,885; +456 = 2,341; +423 = **2,764** → **460.7 samples/day**. Positives 65+62 = 127; +73 = 200; +62 = 262; +76 = 338; +41 = **379** → 63.2/day, 379/2,764 = **13.71% positivity**. Adding a nominal 11-02 at the week's mean volume (≈440) and its implied 74 positives gives a full-week ≈3,204 samples, 453 positives, **≈14.1% positivity on ≈457.7 samples/day**.

Four consecutive comparison blocks (the first three from last round's hand-totals, which I carried forward and re-checked against `npi_summary.json`):
- **10-04…10-10:** 2,824 samples, 434 positives → 15.37%, **403.4/day**, 62.0 cases/day
- **10-12…10-18:** 3,147 samples, 487 positives → 15.48%, **449.6/day**, 69.6 cases/day
- **10-19…10-24:** 3,063 samples, 422 positives → 13.78%, **510.5/day**, 70.3 cases/day
- **10-25…10-31:** 3,114 samples, 500 positives → **16.06%**, **444.9/day**, 71.4 cases/day
- **11-01…11-07:** ≈3,204 samples, 453 positives → **≈14.1%**, **≈457.7/day**, **64.7 cases/day**

INSP's own weekly block for **26 October – 1 November** gives 2,885 samples and 469 positives (16.3%), which brackets the transition.

**This is the decisive new evidence.** Throughput rose ≈2.9%/day while positivity fell ≈2.0 points and reported cases fell 9.9%. That is the opposite of October's 10-10 dip (434 cases on only 403 samples/day with flat positivity), which reversed completely the following week. A fall in counts *on more tests with lower positivity* is the signature of falling underlying transmission rather than of a reporting constraint, and it is why I move the median off "plateau" this round. The one caveat is that laboratory capacity was impaired at the periphery — one of five RadiOne machines at Isiro out of service, two Kisangani modules out, Buta samples unanalysable (`context_summary.json` l. 9070; `npi_summary.json` l. 4216) — but those provinces together contribute under 8% of the week's cases.

**4.4 Alerts and contact workload are still rising — a lagging counter-signal.** Alerts (`npi_summary.json` l. 1003): 2,758 (11-01, six provinces), 3,898 (11-03, five), 3,972 (11-04, five), 3,885 (11-05, six), 4,176 (11-06, six). INSP's weekly block for 26 Oct – 1 Nov gives **24,532 alerts, 3,505/day, +10%** on the prior week. Contact follow-up (`context_summary.json` l. 5951): 30,362 of 36,126 (84.0%) on 11-01; 33,281 of 39,667 (83.9%) on 11-03; 30,882 of 37,364 (82.7%) on 11-04; 31,419 of 38,054 (82.6%) on 11-05; **24,930 of 33,053 (75.4%) on 11-06**. The workload averaged **36,750 contacts/day for 26 Oct – 1 Nov against 31,040 for 19–25 October (+18%)**. A growing contact pool reflects transmission one incubation period back, so it is consistent with a turn that has not yet worked through; the falling follow-up *rate* is a genuine downside risk to detection, which argues some of the case fall could be ascertainment. Both considerations are carried in scenario B/C weights and in σ_obs, not in the median.

**4.5 Geographic footprint essentially frozen.** 67 of 178 health zones (37.6%) across the same eight provinces (Ituri 28/36, Nord-Kivu 17/34, Haut-Uélé 7/13, Tshopo 7/23, Bas-Uélé 4/11, Sud-Kivu 1/34, Sud-Ubangi 1/16, Nord-Ubangi 2/11), unchanged since 28 October; health areas moved 246 → **247 of 3,104 (8.0%)**, one new area in ten days. Ituri's share of cumulative confirmed cases continued its slow drift down, 70.8% (10-31) → **69.7% (11-07)**.

**4.6 Care-pipeline pressure has eased.** National patients in isolation: 961 on 11-01 (against 1,029 on 19 October), 1,020 on 11-05, **1,010 at the anchor**. Across the 86 reporting facilities, **918 of 1,828 beds (50%) were occupied on 1 November** (`pharma_summary.json` l. 1217 / `npi_summary.json` l. 6640). Ituri ran 355 patients (130 confirmed, 225 suspected) at ~37–38% occupancy on 11-01, 343 on 11-03, 341 on 11-04, 344 on 11-06, with daily admissions 47, 78, 76, 96, 116, 79 against discharges 69, 86, 80, 96, 96. Recoveries rose 2,824 → 2,940 over the seven days = **16.6/day**, down from 22.0/day — consistent with a smaller confirmed-case pipeline, not with worse outcomes.

**4.7 Ascertainment tilt has flattened further.** Community post-mortem confirmations as a share of the day's confirmed cases, over the six reported days: 20/65, 18/62, 23/73, 22/62, 22/76, 12/41 → **117 of 379 = 30.9%**, against 175 of 500 = 35.0% the week before and 34.1% the week before that. Intra-CTE deaths: 3+16+9+15+13+9 = **65 over 6 days = 10.8/day**, down from 12.4/day. Confirmations among the living: (379 − 117)/6 = **43.7/day**, down from 46.4/day. So the death-biased tilt that drove the September–October CFR step-up is now *retreating*, which is the mechanism behind the fall in the marginal CFR in §6.

## 5. Case dynamics (arithmetic)

### 5.1 Trailing-7 totals

Trailing seven-day confirmed cases, cum(d) − cum(d−7), for every day where both end-points are published:

| ending | value | | ending | value |
|---|---|---|---|---|
| 10-27 | 10,193 − 9,704 = **489** | | 11-01 | 10,532 − 10,060 = **472** |
| 10-28 | 10,274 − 9,765 = **509** | | 11-03 | 10,668 − 10,193 = **475** |
| 10-29 | 10,351 − 9,816 = **535** | | 11-04 | 10,741 − 10,274 = **467** |
| 10-30 | 10,414 − 9,876 = **538** | | 11-05 | 10,803 − 10,351 = **452** |
| 10-31 | 10,467 − 9,964 = **503** | | 11-06 | 10,878 − 10,414 = **464** |
| | | | 11-07 | 10,920 − 10,467 = **453** |

The run peaked at 538 on 10-30 and has fallen to a 452–475 band — the first time since mid-September that **every** trailing-7 in a week sits below **every** trailing-7 of the week before. Mean of the last seven published values (503, 472, 475, 467, 452, 464, 453): 503+472 = 975; +475 = 1,450; +467 = 1,917; +452 = 2,369; +464 = 2,833; +453 = 3,286; /7 = **469.4**.

Daily counts, 11-01 → 11-07: 65, 74, 62, 73, 62, 75, 42 (series basis). Mean of the last 7 = 453/7 = **64.71/day**; last 14 = 956/14 = **68.29/day**; last 21 = 1,465/21 = **69.76/day**; last 28 = 1,942/28 = **69.36/day**.

### 5.2 Saturday-aligned weekly totals (the anchor is a Saturday)

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 09-26 | 8,067 | 395 | — |
| 10-03 | 8,544 | 477 | 1.208 |
| 10-10 | 8,978 | 434 | 0.910 |
| 10-17 | 9,455 | 477 | 1.099 |
| 10-24 | 9,964 | 509 | 1.067 |
| 10-31 | 10,467 | 503 | 0.988 |
| 11-07 | **10,920** | **453** | **0.901** |

Two consecutive declines, the second a clear one. The precedent that worries me is 10-10's 434 (−9.0%), which reversed to 477 the following week; §4.3 explains why I do not treat this fall the same way.

### 5.3 Top-down rate estimators (all by hand)

**Log-linear fit to the six most recent Saturday weeks** (477, 434, 477, 509, 503, 453; x = 0…5). ln: 6.167516, 6.073045, 6.167516, 6.232448, 6.220590, 6.115892 (ln 453 = ln 450 + ln(1.0066667) = 6.109248 + 0.006645 = 6.115893). Sum = 36.977007, mean **6.162835**. x̄ = 2.5, Sxx = 2(6.25+2.25+0.25) = **17.5**.
Deviations: +0.004681, −0.089790, +0.004681, +0.069613, +0.057755, −0.046943 (sum ≈ 0 ✓).
Sxy = (−2.5)(0.004681) + (−1.5)(−0.089790) + (−0.5)(0.004681) + (0.5)(0.069613) + (1.5)(0.057755) + (2.5)(−0.046943) = −0.011703 + 0.134685 − 0.002341 + 0.034807 + 0.086633 − 0.117358 = **0.124723**.
slope = 0.124723/17.5 = 0.007127 → **r = e^0.007127 = 1.0072/week**; intercept = 6.162835 − 2.5(0.007127) = 6.145017; fitted level at x = 5 = e^(6.145017 + 0.035635) = e^6.180652 = **483.3**.
Residuals: +0.022499, −0.079099, +0.008245, +0.066050, +0.047065, −0.064760 (sum 0 ✓); Σ² = 0.000506+0.006257+0.000068+0.004363+0.002215+0.004194 = **0.017603** on 4 df → s = **0.0663** in logs (up from 0.0611 last round — the fit is now straddling a turn).

**Saturday-week geometric means.** 395 → 453 over 6 steps: ln(1.146835) = 0.137016, /6 = 0.022836 → **1.0231/week**. 434 → 453 over 4 steps: ln(1.043779) = 0.042847, /4 = 0.010712 → **1.0108**. 477 → 453 over 3 steps: ln(0.949686) = −0.051627, /3 = −0.017209 → **0.9829**. 509 → 453 over 2 steps: ln(0.889980) = −0.116556, /2 = −0.058278 → **0.9434**. 503 → 453 over 1 step: **0.9006**.

**Day-of-week-balanced 14-day blocks** (each weekday exactly twice), as weekly rates: 867/2 = 433.5 (to 09-26); 872/2 = 436.0 (10-03); 911/2 = 455.5 (10-10); 911/2 = 455.5 (10-17); 986/2 = 493.0 (10-24); 1,012/2 = 506.0 (10-31); 956/2 = **478.0 (11-07)**. Last step 478.0/506.0 = **0.9447/week**; over 2 steps from 493.0: ln(478/493) = ln(0.969574) = −0.030899, /2 = −0.015450 → **0.9847**; over 5 steps from 433.5: ln(1.102653) = 0.097713, /5 = 0.019543 → **1.0197**.

**21-day blocks**, weekly rates: 1,420/3 = 473.3 (to 10-24), 1,489/3 = 496.3 (10-31), 1,465/3 = **488.3 (11-07)**. Last step 488.3/496.3 = **0.9839/week**.

**28-day blocks**: 1,923/4 = 480.75 (to 10-31), 1,942/4 = **485.5 (11-07)**; step **1.0099/week**.

**Independent estimate.** WHO AFRO SR24: +10.0% over 21 days to 1 November → **1.0323/week** (window ends before the decline; treated as stale, and as the main evidence for scenario C).

**Long-window.** Sunday week ending 08-16 (5,021 − 4,381 = 640/week, the peak) → Sunday week ending 11-01 (10,532 − 10,060 = 472) is 12 weekly steps: 472/640 = 0.737500; ln = −0.304383, /12 = −0.025365 → **0.9750/week**.

The estimators now span **r ≈ 0.901 to 1.032**, with a clear split: every window that *includes* the latest week and excludes most of October is below 1 (0.901, 0.943, 0.945, 0.983, 0.984), while every window dominated by October is at or just above 1 (1.007, 1.010, 1.020, 1.023, 1.032). That split is exactly what a turning point looks like, and it is why σ_r goes **up** this round even though the median moves decisively.

### 5.4 Provincial decomposition — the fall is broad, not one province

Provincial seven-day totals to 11-07, reconstructed by hand from the daily narratives plus the 11-02 residual:
- **Ituri** daily 19 (11-01), 23, 30, 28, 47, 24 = 171 over six days; its provincial cumulative moved 7,412 (10-31) → **7,614 (11-07)**, so the week is **202** and 11-02 contributed 202 − 171 = **31**.
- **North Kivu** provincial cumulative series (l. 6800) runs 2,436 (10-29), 2,461, 2,479 (10-31), 2,518 (11-01), 2,593 (11-03), 2,629, 2,661, 2,685, **2,697 (11-07)**. Week = 2,697 − 2,479 = **218**; the 11-01→11-03 step of 75 splits as 39 (11-02) + 36 (11-03) ✓ against the narrative's 36 for N°173.
- **Haut-Uélé** daily 7, 3, 6, 1, 4, 5 = 26 over six days; the 11-02 residual is 74 − 31 (Ituri) − 39 (NK) = **4**, so **30**.
- **Tshopo** 1 (11-04) + 1 (11-05) = **2**. **Nord-Ubangi** 1 (11-06) = **1**.
Check: 202 + 218 + 30 + 2 + 1 = **453** = the series' weekly total ✓ exactly.

| province | 7 d to 10-31 | 7 d to 11-07 | weekly ratio | cumulative at 11-07 | provincial CFR |
|---|---|---|---|---|---|
| Ituri | 233 | **202** | **0.867** | 7,614 / 3,594 | 47.2% |
| North Kivu | 228 | **218** | **0.956** | 2,697 / 1,478 | 54.8% |
| Haut-Uélé | 24 | **30** | 1.25 | — | — |
| Tshopo | 15 | **2** | 0.13 | — | — |
| Nord-Ubangi | 0 | **1** | — | — | — |
| **total** | **503** | **453** | **0.901** | 10,920 / 5,323 | 48.7% |

- **Ituri is in its third consecutive weekly decline** (38.0 → 36.5 → 33.3 → 28.9 cases/day), now −13.3% week on week, and its share of the national cumulative has slipped to 69.7%. Its CTE occupancy is ~37–38% against 48–49% three weeks ago. The decline is not monotone — 11-06 printed 47, its highest day of the week — which is why I damp rather than extrapolate.
- **North Kivu has turned for the first time** (228 → 218), and the turn is concentrated at the end of the week: 39, 39, 36, 36, 32, 24, **12**. WHO AFRO SR24 nonetheless describes the epicentre as *shifting towards* North Kivu (23.9% of cumulative cases, 60.0% of the cases reported on 1 November), and the province's weekly series (121, 173, 187, 153, 173, 207, 228, 218) swings ±20% routinely. I damp its decline hard.
- **Haut-Uélé rose** 24 → 30 and is the only growing province.
- **Tshopo collapsed** 15 → 2, with its laboratory in Kisangani running two modules down.
- **The remaining periphery is ~1/week.**

### 5.5 Forward build and chosen central path

**Base level L.** Candidates at the anchor: trailing-7 = 453; trailing-14 weekly rate = 478; trailing-21 = 488.3; trailing-28 = 485.5; mean of the last seven trailing-7s = 469.4; six-week Saturday log-linear fitted = 483.3.

The trailing-14 (478) is the day-of-week-balanced estimator but is centred ~3.5 days before the anchor; at a declining r ≈ 0.95/week the implied level *at* the anchor is 478 × 0.95^0.5 = 478 × 0.974679 = **465.9**. The trailing-7 (453) is centred ~3 days before the anchor; the same correction gives 453 × 0.95^(3/7) = 453 × e^(−0.051293 × 0.428571) = 453 × e^(−0.021983) = 453 × 0.978257 = **443.2**. The Saturday fit (483) is pulled up because a near-flat line through six points under-weights the newest one.

I carry **L = 460/week (65.71/day)** — between the centring-corrected trailing-14 (466) and the raw trailing-7 (453), below the fitted 483. This is deliberately a little *above* the raw latest week, because (i) 2 November has no report and some of its confirmations may have been deferred beyond the fold into 11-03, (ii) 11-07 printed the lowest positivity (9.7%) and the lowest count (42) of the fortnight on a single Saturday, and (iii) this series reversed a −9.0% week once already in October.

**Scenario mixture (top-down).** Three coherent stories about the *sustained* weekly factor from L = 460:

| scenario | weight | r path | W1, W2, W3, W4 |
|---|---|---|---|
| A. The decline consolidates (positivity down ~2 points on *higher* throughput; Ituri's third consecutive weekly fall, −13.3%; North Kivu's first fall, with its last three days 32/24/12; Tshopo at 2; national isolation beds 50% occupied; health zones frozen at 67 for ten days; one new health area in ten days) | **0.40** | 0.92, 0.90, 0.89, 0.88 | 423, 381, 339, 298 |
| B. Plateau at the new, lower level (the series reversed a −9.0% week in October; contact workload up 18% and alerts up 10%, both lagging indicators of recent transmission; follow-up fell to 75.4% on 11-06, so part of the fall may be detection; Ituri printed 47 on 11-06; peripheral laboratory outages at Isiro, Kisangani and Buta) | **0.40** | 0.99, 0.99, 0.98, 0.98 | 455, 451, 442, 433 |
| C. Rebound / renewed growth (WHO AFRO's independent +10.0%/21 days to 1 November; the missing 2 November and the low 11-07 Saturday may be deferrals that resurface; North Kivu's own ±20% weekly swings and its rising share of daily confirmations; the outbreak has already reversed two apparent declines) | **0.20** | 1.05, 1.05, 1.04, 1.03 | 483, 507, 527, 543 |

Arithmetic of the scenario paths: A: 460×0.92 = 423.2; ×0.90 = 380.9; ×0.89 = 339.0; ×0.88 = 298.3. B: 460×0.99 = 455.4; ×0.99 = 450.8; ×0.98 = 441.8; ×0.98 = 433.0. C: 460×1.05 = 483.0; ×1.05 = 507.2; ×1.04 = 527.4; ×1.03 = 543.3.

Weighted means: W1 = 0.40(423.2)+0.40(455.4)+0.20(483.0) = 169.28+182.16+96.60 = **448.04**; W2 = 152.36+180.32+101.44 = **434.12**; W3 = 135.60+176.72+105.48 = **417.80**; W4 = 119.32+173.20+108.66 = **401.18**. For a right-skewed mixture the median sits below the mean, by about 1.5% at +1 widening to 2.7% at +4: 448.04×0.985 = 441.3; 434.12×0.982 = 426.3; 417.80×0.978 = 408.6; 401.18×0.973 = 390.3 → **≈441, 426, 409, 390**.

**Provincial build (bottom-up)**, from the exact weekly totals of §5.4:
- **Ituri** 202 at r = 0.93, 0.92, 0.91, 0.90 → 187.9, 172.8, 157.3, 141.6 → **188, 173, 157, 142** (measured 0.867; damped, because the week contained a 47-case day and because three rounds ago I extrapolated an Ituri easing and was wrong within a week)
- **North Kivu** 218 at r = 0.97, 0.96, 0.95, 0.95 → 211.5, 203.0, 192.9, 183.2 → **211, 203, 193, 183** (measured 0.956; damped only slightly downward, because its end-of-week collapse to 12 is one day and WHO AFRO still calls it the shifting epicentre)
- **Haut-Uélé** 30 → **28, 27, 26, 25** (the only province growing; I nonetheless taper it, since it is small and its laboratory at Isiro is running a machine down)
- **Tshopo** 2 → **5, 5, 5, 5** (its last four weeks are 14, 4, 15, 2, mean 8.75; I carry a low 5 to reflect the collapse while leaving room for the oscillation to repeat)
- **Nord-Ubangi + Bas-Uélé + Sud-Ubangi + Sud-Kivu together** → **2, 2, 2, 2**
Build totals: 188+211+28+5+2 = **434**; 173+203+27+5+2 = **410**; 157+193+26+5+2 = **383**; 142+183+25+5+2 = **357**.

**Blend** (simple average of the two routes): (441+434)/2 = 437.5 → **438**; (426+410)/2 = **418**; (409+383)/2 = **396**; (390+357)/2 = 373.5 → **374**.

Implied sustained weekly factors from L = 460: 438/460 = 0.952; 418/438 = 0.954; 396/418 = 0.947; 374/396 = 0.944. Geometric mean (374/460)^(1/4): ln(0.813043) = −0.206867, /4 = −0.051717, e^−0.051717 = **0.9496/week**. That sits between the 2-step Saturday geometric (0.9434) and the long-window figure (0.9750), below the 21-day and 28-day block steps and well below WHO AFRO's stale 1.0323. **It is a gentle, sustained decline — roughly −5%/week — not a collapse.**

**Converting to the horizons.** The +1 interval is **8 days**, so `new` at +1 = 438 × 8/7 = 500.57 → **501**. Horizons +2…+4 are 7 days each and take the weekly values directly.

**Median new cases: +1 = 501 (8 days), +2 = 418, +3 = 396, +4 = 374.**
**Median cumulative cases: 10,920 → 11,421 → 11,839 → 12,235 → 12,609.**

Cross-checks:
- Per-day: 501/8 = **62.63/day** at +1, against the anchor trailing-7 of 64.71/day = **96.8%**. The +1 window is centred ~4.5 days after the anchor; a 0.95/week decay over 4.5 days gives 0.95^(4.5/7) = e^(−0.051293 × 0.642857) = e^−0.032974 = 0.96756, and 64.71 × 0.96756 = **62.61/day** — the +1 median is exactly a persistence-plus-trend forecast ✓.
- Total +4 increment 501+418+396+374 = **1,689** over 29 days = **58.24/day = 90.0%** of the anchor daily rate.
- Observed 29-day increment ending 11-07 = 10,920 − 8,914 (10-09) = **2,006**; my forward 29 days is 1,689, i.e. **−15.8%**.
- Sanity bracket: four weeks flat at 460 ≈ 460 × 29/7 = 1,906 over 29 days; a sustained 0.90 gives 414+373+335+302 = 1,424 (29-day-adjusted ≈ 1,483); a sustained 1.00 gives ≈1,906. My 1,689 sits between, closer to flat than to 0.90 — i.e. the median is a *moderate* reading of the turn, not a maximal one.

## 6. Deaths (arithmetic)

### 6.1 The marginal CFR has come off its October step-up

Trailing-7 confirmed deaths, cum(d) − cum(d−7): 262 (10-31), 220 (11-07); intermediate published days 11-01 = 5,126 − 4,887 = 239; 11-03 = 5,198 − 4,960 = 238; 11-04 = 5,230 − 4,992 = 238; 11-05 = 5,267 − 5,026 = 241; 11-06 = 5,302 − 5,058 = 244. So the trailing-7 ran 262 → 239 → 238 → 238 → 241 → 244 → **220**.

Saturday-aligned weekly deaths: 202 (to 09-26), 213 (10-03), 222 (10-10), 225 (10-17), 280 (10-24), 262 (10-31), **220 (11-07)**; ratios 1.054, 1.042, 1.014, 1.244, 0.936, **0.840**.

Pooled windows at the anchor, and the same windows one week earlier:

| window ending 2026-11-07 | deaths | cases | marginal CFR | same window ending 2026-10-31 |
|---|---|---|---|---|
| trailing 7 d | 5,323−5,103 = **220** | 453 | **48.57%** | 52.09% |
| trailing 14 d | 5,323−4,841 = **482** | 956 | **50.42%** | 53.56% |
| trailing 21 d | 5,323−4,561 = **762** | 1,465 | **52.01%** | 51.51% |
| trailing 28 d | 5,323−4,336 = **987** | 1,942 | **50.82%** | 51.43% |
| trailing 35 d | 5,323−4,114 = **1,209** | 2,376 | **50.88%** | 50.08% |
| cumulative | 5,323 | 10,920 | **48.75%** | 48.75% |

The pooled marginals sit in a **3.4-point band, 48.6%–52.0%**, and the *shortest* window — the one that carries the newest information — has fallen 3.5 points to 48.57%, which is now essentially equal to the cumulative CFR of 48.75%. In other words the September–October step-up has not merely stopped; it has partially unwound.

Note the direction of the usual bias: when cases are falling, a given week's deaths derive partly from the *larger* case pool of the preceding week, so a contemporaneous deaths/cases ratio should be biased **upward** during a decline. The ratio fell anyway, which strengthens the reading that the underlying reported-CFR regime is easing.

**Mechanism, at the population level, from the repository (§4.7).** Community post-mortem confirmations fell from 35.0% to **30.9%** of confirmations; intra-CTE deaths from 16.0 → 12.4 → **10.8/day**; confirmations among the living from 46.4 → **43.7/day**. Ituri's treatment-centre occupancy is ~37–38% against 48–49% three weeks ago, national bed occupancy is 50%, and 1,010 patients are in isolation against 1,029 on 19 October. Net: the forces that drove the step-up (a tilt toward death-biased ascertainment plus a saturated care pipeline) are retreating together. I use these only as high-level population-health context for a reported-count forecast; no clinical or operational detail is used or reconstructed.

### 6.2 Chosen death path

Two routes, reconciled rather than one trusted:
- **Level route.** Recent daily death rates: 220/7 = **31.43/day** (trailing-7), 482/14 = **34.43/day** (trailing-14), 159/5 = **31.8/day** for the last five days (11-03…11-07: 34+32+37+35+21 = 159). A base near 31.5/day × 8 days = **252** at +1.
- **CFR route.** 501 forecast cases × a marginal CFR of 0.490 — just above the trailing-7 reading of 48.57% and well below the trailing-21/28 (50.8–52.0%) — gives **245.5** at +1.

I carry **+1 = 248 deaths**, i.e. 248/8 = 31.0/day (98.6% of the realised trailing-7 rate) and an implied marginal CFR of 248/501 = **49.50%**.

For +2…+4 I let the marginal CFR drift gently further down, from 0.495 to 0.480, reflecting the retreating post-mortem share and the falling intra-CTE death rate, but at about half the speed of the observed one-week move (which was −3.5 points):
- +2: 418 × 0.490 = 204.8 → **205**
- +3: 396 × 0.485 = 192.1 → **192**
- +4: 374 × 0.480 = 179.5 → **180**

**Median new deaths: 248 (8 days), 205, 192, 180.**
**Median cumulative deaths: 5,323 → 5,571 → 5,776 → 5,968 → 6,148.**

Cross-checks:
- Weekly-equivalent death rates: 248 × 7/8 = **217.0**, then 205, 192, 180. Against the realised trailing-7 (220) and trailing-14 (241) — the path starts just below the trailing-7 and declines.
- Implied sustained weekly death factor: (180/217)^(1/3) = e^(ln 0.829493 / 3) = e^(−0.186880/3) = e^−0.062293 = **0.9396/week**, against 0.9496/week for cases — i.e. the marginal CFR falls about 1.05%/week relative, from 49.5% to 48.0% over four weeks.
- Implied cumulative reported CFR: 5,571/11,421 = **48.78%**; 5,776/11,839 = **48.79%**; 5,968/12,235 = **48.78%**; 6,148/12,609 = **48.76%** — essentially flat at the anchor's 48.75%, which is exactly what must happen when the marginal (48.0–49.5%) sits on top of the cumulative. Every value lies inside the observed range of pooled marginals since September (45.5–55.0%) and far below the resolved-outcome ratio 5,323/(5,323+2,940) = 5,323/8,263 = **64.42%** at the anchor.
- Total +4 death increment 248+205+192+180 = **825** on 1,689 cases = **48.85%** — consistent with the chosen marginals.
- WHO AFRO SR24 gives +480 confirmed deaths since SR23; it publishes no 21-day death growth comparison this time, so there is no independent death-rate estimator this round. That absence is part of why σ_CFR is not cut.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,&nbsp;&nbsp; k = 1…4

with m_k the medians of §5.5/§6.2 and three independent standard-normal shocks:

- **ξ, σ_L = 0.060** — uncertainty in the *current level* (460/week), shared identically by all four horizons. **Raised from 0.055**, because (i) **2026-11-02 has no reporting day at all** and its 74 cases / 38 deaths are a two-day residual rather than a published figure, (ii) the level estimators disagree more than last round (trailing-7 453, trailing-14 478, fitted 483 — a 6.6% spread against 2.6% last round) precisely because the curve is turning, and (iii) the +1 bridge is 8 days and includes a Sunday whose relative weight has flipped twice in eight weeks. Not raised further, because the seven daily narrative case counts and the seven daily lab-positive counts both reconcile to the series' 453 exactly, and the seven daily death counts reconcile to 220 exactly.
- **ε, σ_r = 0.095** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. **Raised from 0.085** because the estimator spread widened from 0.977–1.050 to **0.901–1.032**, the log residual scatter about the Saturday fit rose from 0.0611 to 0.0663, and because the estimators now split cleanly by window (all post-turn windows below 1, all October-dominated windows at or above 1) — the signature of a regime change whose persistence is genuinely unknown. A 90% interval on r of 0.9496 × exp(±1.645 × 0.095 × 1.10) = 0.9496 × exp(±0.171903) = 0.9496 × [0.842065, 1.187566] = **[0.800, 1.128]**, which brackets every estimator in §5.3 with room on both sides: 0.901, 0.943, 0.945, 0.975, 0.983, 0.984, 1.007, 1.010, 1.020, 1.023, 1.032.
- **η_k, σ_obs = 0.095** — independent week-to-week observation noise. **Raised slightly from 0.090**: a whole reporting day is missing; national contact follow-up fell to 75.4% on 11-06; the Isiro, Kisangani and Buta laboratories were all running impaired; alerts came from only five of eight provinces on three of the six reported days; daily case counts swung 41 → 76 inside the week.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. With σ_L² = 0.003600, σ_r² = 0.009025, σ_obs² = 0.009025, the correlation between the +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.003600 + 0.036100)/(0.147150 × 0.396264) = 0.039700/0.058306 ≈ **0.68**, rising to (0.003600 + 12×0.009025)/(0.306350 × 0.396264) = 0.111900/0.121395 ≈ **0.92** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window** — a week that comes in high does not make the next week more likely to come in low. That is a deliberately band-widening choice, and this round it is also the honest one, because the single most important open question is whether the −10% week persists or reverses as 10-10's did.

Per-horizon log-sd for `new` (cases), σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = **0.012625**:
- k=1: √(0.012625 + 0.009025) = √0.021650 = **0.147150**
- k=2: √(0.012625 + 0.036100) = √0.048725 = **0.220738**
- k=3: √(0.012625 + 0.081225) = √0.093850 = **0.306350**
- k=4: √(0.012625 + 0.144400) = √0.157025 = **0.396264**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs²):
- +2 (m = 501, 418; Σ = 919; w = 0.545158, 0.454842): Σwk = 1.454842, squared 2.116565; Σw² = 0.504078 → √(0.003600 + 0.019102 + 0.004549) = √0.027251 = **0.165079**
- +3 (Σ = 1,315; w = 0.380989, 0.317871, 0.301141): Σwk = 1.920153, squared 3.686988; Σw² = 0.336881 → √(0.003600 + 0.033275 + 0.003040) = √0.039915 = **0.199788**
- +4 (Σ = 1,689; w = 0.296626, 0.247484, 0.234458, 0.221433): Σwk = 2.380700, squared 5.667732; Σw² = 0.253239 → √(0.003600 + 0.051151 + 0.002286) = √0.057037 = **0.238825**
- +1 is identical to `new`.

Every σ is then inflated by **1.10** for model misspecification (σ_lo), and σ_hi = 1.10 × σ_lo gives a **right-skewed** distribution (upside risks — a laboratory catch-up batch, deferred 2 November confirmations resurfacing, a consolidation release, a new ignition — are fatter than downside ones). Final σ for cases:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.161865 / 0.178052 | 0.242812 / 0.267093 | 0.336985 / 0.370684 | 0.435890 / 0.479479 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.161865 / 0.178052 | 0.181587 / 0.199746 | 0.219767 / 0.241744 | 0.262708 / 0.288979 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1, m = 501**: lo90 = 501 × exp(−1.6449 × 0.161865) = 501 × exp(−0.266252) = 501 × 0.766245 = 383.89 → **384**; lo50 = 501 × exp(−0.109178) = 501 × 0.896569 = 449.18 → **449**; hi50 = 501 × exp(0.120096) = 501 × 1.127605 = 564.93 → **565**; hi90 = 501 × exp(0.292884) = 501 × 1.340287 = 671.48 → 671, then bumped to **705**.
- **cases `new` +4, m = 374**: lo90 = 374 × exp(−1.6449 × 0.435890) = 374 × exp(−0.716993) = 374 × 0.488218 = 182.59 → **183**; median **374**; hi90 = 374 × exp(0.788719) = 374 × 2.200573 = 823.01 → 823, bumped to **877**.
- **cases `cumulative` +3 increment, m = 1,315**: lo90 = 1,315 × exp(−1.6449 × 0.219767) = 1,315 × 0.696630 = 916.07 → 916, so cumulative = 10,920 + 916 = **11,836**; median 10,920 + 1,315 = **12,235**.

**The hi90 bump (cases).** At every horizon the strict lognormal 95th percentile is raised by **5.0% (+1), 5.5% (+2), 6.0% (+3), 6.5% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up batch; the 2 November gap and the unusually low 11-07 Saturday resurfacing as a later correction; a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); a genuine new ignition (Nord-Ubangi showed in October that the outbreak can still reach a new province, and it printed a case again on 11-06). Cases `new`: 671→**705**, 649→**685**, 729→**773**, 823→**877**. Cases `cumulative` increment: 1,276→**1,346**, 1,957→**2,074**, 2,717→**2,894** (the +1 cumulative uses the same 705).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 384+280 = 664 | **682** | ✓ ≥ |
| cases lo10 at +2 | 491+405 = 896 | **898** | ✓ ≥ |
| cases median at +2 | 501+418 = 919 | **919** | ✓ = |
| cases hi10 at +2 | 512+432 = 944 | **942** | ✓ ≤ |
| cases hi50 at +2 | 565+501 = 1,066 | **1,052** | ✓ ≤ |
| cases lo90 at +3 | 384+280+227 = 891 | **916** | ✓ ≥ |
| cases lo10 at +3 | 491+405+380 = 1,276 | **1,279** | ✓ ≥ |
| cases hi10 at +3 | 512+432+415 = 1,359 | **1,356** | ✓ ≤ |
| cases lo90 at +4 | 891+183 = 1,074 | **1,096** | ✓ ≥ |
| cases lo10 at +4 | 1,276+354 = 1,630 | **1,634** | ✓ ≥ |
| cases median at +4 | 501+418+396+374 = 1,689 | **1,689** | ✓ = |
| cases hi10 at +4 | 1,359+397 = 1,756 | **1,751** | ✓ ≤ |
| cases hi90 at +4 | 705+685+773+877 = 3,040 | **2,894** | ✓ ≤ |
| deaths lo90 at +2 | 185+134 = 319 | **328** | ✓ ≥ |
| deaths lo10 at +2 | 243+198 = 441 | **442** | ✓ ≥ |
| deaths hi10 at +2 | 254+212 = 466 | **466** | ✓ ≤ |
| deaths lo10 at +4 | 243+198+184+170 = 795 | **797** | ✓ ≥ |
| deaths hi10 at +4 | 254+212+202+192 = 860 | **857** | ✓ ≤ |
| deaths hi90 at +4 | 390+364+410+432 = 1,596 | **1,421** | ✓ ≤ |

The margin is 1–5 units at the inner quantiles and 20–180 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (10,920 + 384 = 11,304 … 10,920 + 705 = 11,625; 5,323 + 185 = 5,508 … 5,323 + 390 = 5,713).

### 7.3 Deaths — lognormal part plus a smaller harmonisation point mass

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = **0.065 (+1), 0.075, 0.085, 0.095 (+4)** for `new`, and 0.065, 0.070, 0.075, 0.080 for the `cumulative` increment (the CFR error averages across weeks). These are a shade above last round's 0.062/0.072/0.082/0.092 — the pooled-window band is a similar width (3.4 points against 3.5) but the regime is *moving again*, down 3.5 points at the short end in one week, and WHO AFRO published no independent death-growth comparison this round. The resulting 90% range on the +1 marginal is roughly **0.447–0.548** around 0.495, and about **0.355–0.665** at +4.

Combined base σ for deaths `new`: √(σ_case,k² + σ_CFR,k²) = √(0.021650+0.004225) = √0.025875 = 0.160857 (+1); √(0.048725+0.005625) = √0.054350 = 0.233131 (+2); √(0.093850+0.007225) = √0.101075 = 0.317924 (+3); √(0.157025+0.009025) = √0.166050 = 0.407492 (+4). For the cumulative increment: 0.160857 (+1); √(0.027251+0.004900) = √0.032151 = 0.179307 (+2); √(0.039915+0.005625) = √0.045540 = 0.213401 (+3); √(0.057037+0.006400) = √0.063437 = 0.251870 (+4). Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.176943 / 0.194637 | 0.256444 / 0.282088 | 0.349716 / 0.384688 | 0.448241 / 0.493065 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.176943 / 0.194637 | 0.197238 / 0.216962 | 0.234741 / 0.258215 | 0.277057 / 0.304763 |

Worked example (deaths `new` +1, m = 248): lo90 = 248 × exp(−1.6449 × 0.176943) = 248 × exp(−0.291064) = 248 × 0.747469 = 185.37 → **185**; lo50 = 248 × exp(−0.119348) = 248 × 0.887500 = 220.10 → **220**; hi50 = 248 × exp(0.131283) = 248 × 1.140289 = 282.79 → **283**; hi80 = 248 × exp(0.249446) = 248 × 1.283316 = 318.26 → **318**; strict lognormal hi90 = 248 × exp(0.320168) = 248 × 1.377361 = 341.59 → 342.

**The harmonisation point mass, reduced.** On top of the lognormal I mix in a discrete jump of **+280 confirmed deaths**, representing re-application of the Ituri data-harmonisation of 29 October (printed national step 314; printed Ituri steps 295 on the highlights and 314 on the provincial table; sized at 280 to allow for a partial or phased re-application). **I cut the total probability from 0.22 to 0.12 across the window**, because the step has now stayed withdrawn for eight further reporting days, the consolidated feed has resolved 2026-10-30 to the un-harmonised 5,058, and Ituri's provincial cumulative at 11-07 (3,594 = 3,483 + 111) is squarely on the un-harmonised track. Per horizon, decaying: **p₁ = 0.04 (8-day window), p₂ = 0.03, p₃ = 0.03, p₄ = 0.02**; the cumulative-increment rows use the running sums 0.04, 0.07, 0.10, 0.12.

Because each p_k < 0.05, the jump touches **only the 95th percentile** of each `new` row and of each cumulative row; every other quantile is pure lognormal. Solving P(X > x) = 0.05 for the mixture, by hand (Φ evaluated from the standard normal table at the stated z):
- **deaths `new` +1** (p = 0.04): at x = 390, ln(390/248) = 0.452694, z = 0.452694/0.194637 = 2.326 → P(L>390) ≈ 0.0100; the jumped component has P(L > 390−280 = 110) ≈ 1.000 (z = −4.59). 0.96(0.0100) + 0.04(1.000) = 0.0096 + 0.0400 = **0.0496 ≈ 0.05** → hi90 = **390**.
- **deaths `new` +2** (p = 0.03): at x = 364, ln(364/205) = 0.574624, z = 2.037 → P ≈ 0.0208; P(L>84) ≈ 1.000. 0.97(0.0208) + 0.03 = 0.0202 + 0.0300 = **0.0502** → hi90 = **364**.
- **deaths `new` +3** (p = 0.03): at x = 410, ln(410/192) = 0.758501, z = 1.972 → P ≈ 0.0243; ln(130/192) = −0.389128, z = −1.113 → P = 0.8671. 0.97(0.0243) + 0.03(0.8671) = 0.0236 + 0.0260 = **0.0496** → hi90 = **410**.
- **deaths `new` +4** (p = 0.02): at x = 432, ln(432/180) = 0.875469, z = 1.776 → P ≈ 0.0379; ln(152/180) = −0.169082, z = −0.377 → P = 0.6470. 0.98(0.0379) + 0.02(0.6470) = 0.0371 + 0.0129 = **0.0500** → hi90 = **432**.
- **deaths `cumulative` increment +2** (p = 0.07): between x = 720 (0.0544) and x = 730 (0.0489) → **728** → cumulative 5,323 + 728 = **6,051**.
- **deaths `cumulative` increment +3** (p = 0.10): between x = 1,050 (0.0513) and x = 1,058 (0.0483) → **1,053** → **6,376**.
- **deaths `cumulative` increment +4** (p = 0.12): between x = 1,415 (0.0514) and x = 1,425 (0.0490) → **1,421** → **6,744**.

This replaces the generic +5.0/5.5/6.0/6.5% hi90 bump on deaths (which would have given 359/344/384/431); the mixture value is at least as large at every horizon, so it subsumes the generic discrete-event risk. The visible consequence is still a gap between hi80 and hi90 on the death rows (318 → 390 at +1), but it is far smaller than last round's 379 → 555, which is the correct response to eight clean days.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **48.73%–49.14%**; +2 **48.71%–49.33%**; +3 **48.67%–49.07%**; +4 **48.65%–48.82%**. The whole grid sits within half a point of the anchor's 48.75%, below every pooled marginal measured this round (48.6–52.0%) and far below the 64.42% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ~42%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **321 → 405 → 546 → 694**; `cumulative` increment **321 → 664 → 1,158 → 1,798**. As fractions of the median: `new` 0.64 → 0.97 → 1.38 → 1.86; `cumulative` increment 0.64 → 0.72 → 0.88 → 1.06. Deaths, 90% `new` widths: **205 → 230 → 302 → 346**; as fractions of the median 0.83 → 1.12 → 1.57 → 1.92 (the lognormal-only parts being 0.63 → 0.94 → 1.32 → 1.77).

- **Cases are wider than last round at every horizon** (0.64 vs 0.59 at +1; 1.86 vs 1.64 at +4), because σ_r rose 0.085 → 0.095, σ_obs 0.090 → 0.095 and σ_L 0.055 → 0.060 on the back of a widened estimator spread, a larger Saturday-fit residual, and a missing reporting day. That is the right response to a suspected turning point: the median moves and the band widens at the same time.
- **+1 is still the tightest** because six of the eight anchor-week reporting days are published with exact closure against both the narrative and the laboratory positives, and most confirmations landing in the next eight days come from infections that have already occurred. It is not tighter still because the bridge is 8 days, 2 November is missing and the Sunday weight is unstable.
- **Deaths are relatively wider than cases at +1** entirely because of the harmonisation point mass, but much less so than last round (0.83 vs 1.08). Strip the mass out and the death bands are similar to last round's at +1 (0.63 vs 0.58) and wider further out, because the marginal CFR has started moving again and there is no independent death-growth cross-check this round.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.901 (last Saturday step) against 1.032 (WHO AFRO's stale 21-day window). Four weeks of that disagreement is a factor of (1.032/0.901)⁴ = 1.77; my +4 `new` 90% band spans a factor of 877/183 = **4.79** once observation noise and the discrete-event bump are added.

## 8. Scoring the previous round

`forecasts/numbers/2026-11-03.csv` was issued from anchor **2026-10-31 (10,467 / 5,103)** with horizon +1 = **2026-11-08** over 8 days (11-01…11-08). **No horizon has fully resolved** — the series ends 2026-11-07, so 7 of the 8 days of the +1 window are in. A partial score:

| target | prior median (8 d) | pro-rata ×7/8 | prior 50% band (×7/8) | prior 90% band (×7/8) | realised 7 of 8 days | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, 11-01→11-08 | **575** | 503.1 | 455.0–561.8 | 393.8–692.1 | **453** | **−9.9% — just outside the central 50% band (≈24th percentile), inside the 60%** |
| DRC new deaths, 11-01→11-08 | **301** | 263.4 | 236.3–297.5 | 201.3–485.6 | **220** | **−16.5% — inside the central 70% band (≈16th percentile)** |
| Marginal CFR call (0.5235 at +1) | — | — | — | — | 220/453 = **48.57%** | **2.8 points high — the CFR turned down, not sideways** |
| Base weekly level (507) | — | — | — | — | realised trailing-14 rate **478** | **6.1% high** |
| Sustained weekly factor (0.990) | — | — | — | — | realised Saturday-week factor 453/503 = **0.901** | **9.9% high — the plateau broke** |
| Harmonisation point mass (+280 at p = 0.22) | — | — | — | — | step **did not recur**; 10-30 resolved to 5,058 | **correctly kept out of the median; probability now too high** |

**Verdict: a clearly high round on both metrics — the first regime change I have had to call in six weeks, and I called it one round late.** To land on the prior +1 medians, 2026-11-08 alone would have to print **122 new cases and 81 new deaths**, roughly double and quadruple any day in the preceding fortnight. The miss is the same failure mode the record has shown before: *lagging a genuine regime change by one round*.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 inside the 50% band on every target; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 inside the central 10% band on every target; 10-13 low ~17%; 10-20 cases near-exact, deaths low ~15–20%; 10-27 inside the central 10% band on both metrics; **11-03 high ~10% on cases and ~17% on deaths**. Of fourteen scored rounds, six low, five high, three central — still no systematic directional bias, but the persistent failure is turning-point lag.

**What I changed as a result.**
- **Moved the median off plateau.** The sustained weekly case factor goes 0.990 → **0.9496**, and the death factor to **0.9396**. This is the first round in which the central path is an explicit decline.
- **Re-levelled down**: L 507 → **460** (realised trailing-14 weekly rate 478, centring-corrected to ~466, blended with the trailing-7 of 453).
- **Cut the marginal CFR** from 0.5235 (+1, decaying to 0.510) to **0.495 (+1, decaying to 0.480)**, tracking the trailing-7 reading of 48.57% and the retreat of the post-mortem share (35.0% → 30.9%) and intra-CTE rate (12.4 → 10.8/day).
- **Widened σ_r (0.085 → 0.095), σ_obs (0.090 → 0.095) and σ_L (0.055 → 0.060)** — moving the median *and* widening the band, because a turning point is exactly where a point forecast is least reliable.
- **Cut the harmonisation point mass** from p = 0.22 to **p = 0.12** after eight clean days and the consolidated feed's resolution of 10-30 to 5,058.
- **Promoted the laboratory-positivity ratio to the primary trend discriminator.** In October I used it to *discount* a case rise (and had to retire that argument when volume fell); this round it is the reason I accept the case fall as real rather than as a reporting dip. The rule I am now applying consistently: a change in counts is credited to transmission when positivity moves the same way as counts *against* the direction of volume, and discounted when it moves with volume.
- **Still no day-of-week estimator**, even with an 8-day bridge.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and now **2 Nov**; consolidated totals absorbed every gap, so gaps shift timing not level.
- **10,920 / 5,323 belongs to reporting day 2026-11-07**, verified three ways (CSV row; metadata `insp_fallback` for SitRep N°177; the N°177 narrative's 41 new cases and 21 new deaths against the 11-06 cumulative, with the one-case series/narrative offset noted in §3).
- **The 2026-11-02 gap costs nothing at weekly resolution.** Its 74 cases and 38 deaths are recovered as the residual of the two-day 11-03 step. If instead some confirmations were deferred past the fold, the anchor week is slightly understated and the next week slightly overstated; that risk sits in σ_L and in the right skew, not in the median.
- **The 2026-10-30 confirmed-death value is now 5,058 and the 29 October Ituri harmonisation is treated as rejected.** The series governs. The probability that the ≈+280 step returns is carried explicitly in §7.3 at 0.12, not in the median.
- **The one-case disagreement at 2026-11-06 (series 10,878, INSP N°176 10,879) is immaterial**: the two-day total 11-06+11-07 is 117 either way.
- **The +1 window is an 8-day bridge containing one extra Sunday.** I scale the weekly rate by 8/7 and make no day-of-week adjustment.
- 2026-10-07 and 2026-10-08 remain blank in the series; their contribution is fully captured by the 10-09 cumulative, and they lie outside every window used to set the base level or the CFR.
- **The marginal-CFR level is a reported-series phenomenon**, driven by the degree of post-mortem ascertainment and the state of the care pipeline, not by an inference about true lethality. I forecast reported counts only.
- All eight provinces continue to be counted inside the national total as at the anchor; Sud-Kivu, Sud-Ubangi, Bas-Uélé and Nord-Ubangi together contribute ~1–2 per week.
- Positive re-samplings continue to be excluded from "new confirmed cases".
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The ERVEBO campaign in the repository is a frontline-provider programme: North Kivu's Beni campaign moved 800 vaccinated (30 Oct) → 1,000 (31 Oct) → 1,191 (1 Nov) → 1,617 (3 Nov) → 1,967 (4 Nov) → **2,266 of 7,105 expected (31.9%) on 5 November**, with 633 doses remaining after 4 November and no figures reported for 7 November (`pharma_summary.json` l. 7821); Ituri's provider campaign and several research programmes continue. Against a national curve running at ~460 confirmed cases a week in a population of millions, a few thousand vaccinated frontline providers cannot shift reported counts by 2026-12-06 on population-level arithmetic alone. I record this as a **null effect within the window** — not as an assumption that such interventions are absent or ineffective, only that the evidence does not support a measurable effect on reported counts at these horizons. I take only the head-counts and the fact that programmes exist; no design, protocol or clinical detail.
- **Non-pharmaceutical effects are supported, mixed in sign, and already embedded in the observed data.** Working downward and consistent with the turn: national bed occupancy at 50% (918 of 1,828 on 1 November); Ituri treatment-centre occupancy ~37–38% against 48–49% three weeks ago; patients in isolation 1,010 against 1,029 on 19 October; alert coverage from five-to-six provinces; 97% screening at ~256,000–261,000 traveller passages; the health-zone count frozen at 67 for ten days. Working upward, and also already in the measured 453: national contact follow-up down to 75.4% on 11-06 on a pool that grew 18% week on week; impaired laboratories at Isiro, Kisangani and Buta; weak reception capacity at Mambasa, Kilo, Lolwa, Mandima and Biakato; absconded confirmed cases in Tshopo. I do not credit or debit any of these a second time on top of the observed data; together they are why my median is a *moderate* decline rather than the −10%/week the last Saturday step alone would imply.
- The medevacked cases in Europe and the Kenyan and Nigerian importations stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **Whether the turn persists.** This is the whole forecast. One week of −9.9% on cases and −16.0% on deaths, with a supporting positivity signal, against a series that reversed a −9.0% week once already in October. I assign 0.40 to consolidation, 0.40 to a new plateau and 0.20 to rebound; those weights are a judgement, and σ_r = 0.095 is sized to say so. If 2026-11-15 prints materially above ~70 cases/day I will have called the turn too early.
- **Whether the Ituri death harmonisation returns.** Still the largest single discrete risk, now much reduced. I chose p = 0.12 over four weeks and a size of 280. I can defend the order of magnitude and not the number.
- **Whether the fall in national contact-follow-up coverage (84% → 75.4%) is suppressing detection.** A falling follow-up rate on a rising pool could mechanically lower confirmations. I cannot separate this from a genuine decline with the data in the repository; it is the main reason scenario B carries as much weight as scenario A.
- **The 2 November gap.** I treat its 74 cases and 38 deaths as fully recovered by the fold into 11-03. If part of the day's confirmations were deferred further, the anchor week is understated. I cannot test this without the N°172 that does not exist.
- **North Kivu's trajectory.** Weekly 121, 173, 187, 153, 173, 207, 228, 218, with the latest week's daily tail at 32, 24, 12 and WHO AFRO simultaneously calling it the shifting epicentre. Anything from 0.80 to 1.25 is consistent with its own history. I carry 0.95–0.97.
- **Whether Ituri's three-week easing is structural.** −13.3% this week on top of −8.8% and −4%, now with flat-to-falling provincial sample volume, but with a 47-case day inside the week. I damp to 0.90–0.93 rather than extrapolating 0.867.
- **Haut-Uélé.** The only growing province (24 → 30), small, and its Isiro laboratory is running a machine down. I carry a mild taper; that is a guess.
- **Tshopo.** 14, 4, 15, 2 over four weeks, with absconded confirmed cases, a strike-affected workforce and an impaired laboratory. I carry 5/week; that is a guess within a factor of three.
- **No independent death-growth cross-check this round.** WHO AFRO SR24 publishes a 21-day case comparison but not a death one, so the death path rests entirely on the INSP series. σ_CFR was raised rather than cut for this reason.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With 30.9% of confirmations arriving post-mortem and contact follow-up at 75–84% against a 95% threshold, reported counts remain a lower bound on infections, and the reported CFR (48.75% cumulative; 64.42% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 8-day bridging interval** 2026-11-08 … 2026-11-15 (`days_from_anchor` = 8); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 15 / 22 / 29).
- Cumulative quantiles ≥ anchor (10,920 cases, 5,323 deaths) at every quantile and horizon — the minima are 11,304 and 5,508 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 11,304 ≤ 11,602 ≤ 11,836 ≤ 12,016; cases median 11,421 ≤ 11,839 ≤ 12,235 ≤ 12,609; cases hi90 11,625 ≤ 12,266 ≤ 12,994 ≤ 13,814; deaths lo90 5,508 ≤ 5,651 ≤ 5,761 ≤ 5,846; deaths median 5,571 ≤ 5,776 ≤ 5,968 ≤ 6,148; deaths hi90 5,713 ≤ 6,051 ≤ 6,376 ≤ 6,744).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 10,920+384 = 11,304 … 10,920+705 = 11,625; deaths 5,323+185 = 5,508 … 5,323+390 = 5,713.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly; `country` = DRC on every row; `forecast_date` = 2026-11-10 and `anchor_date` = 2026-11-07 on every row.
- No file from a previous round was overwritten: `forecasts/numbers/2026-11-10.csv` and `reasoning/2026-11-10_numbers-forecast.md` are new paths.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited with its line reference in §1. All arithmetic in §3–§7 was done by hand and is shown.
