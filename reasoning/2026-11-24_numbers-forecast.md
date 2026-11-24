# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-11-24 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-11-24T00:00Z — only material already committed in this repository at that moment
**Output CSV:** `forecasts/numbers/2026-11-24.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — for the first time in this outbreak, falling counts and falling laboratory yield point the same way, but only for two days.** The anchor week (Sat 11-14 → Fri 11-20) printed 446 confirmed cases against 438 the week before (+1.8%), so the *weekly* series is still flat. What is new is the shape *inside* the week: 56, 72, **109**, 67, **43**, **39**, with national laboratory volume at its record high on the two low days (753 and 625 samples) and positivity collapsing to **5.7%** and **6.2%** from 16.3% on 11-17. Last round I demoted positivity to a tilt because it fell while volume rose by 29% and counts stayed flat — a denominator effect. This week volume is flat week-on-week (591.7 → 602.0 samples/day) and the *counts themselves* fell, so the two signals agree. I therefore cut the base level from 455 to **420/week** (a 6% haircut on the raw trailing-7 of 446) and steepen the sustained weekly factor from 0.9719 to **≈0.9387**, while deliberately stopping well short of the last-three-day run rate (≈348/week). Against this I **raise** the marginal CFR from 0.515 to **≈0.560**, because the pooled death windows have moved up again (trailing-7 **54.5%**) and a declining case curve mechanically lifts the contemporaneous death/case ratio. Uncertainty widens on the level (σ_L 0.050 → 0.070) and the rate (σ_r 0.088 → 0.092) precisely because my median now sits below almost every weekly estimator. The Ituri death-harmonisation point mass is cut again, 0.08 → **0.05**, after twenty-one clean reporting days.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-11-20** (last row `DRC,2026-11-20,11762,5775,3240,,,2036,`). **Every day 11-14 … 11-20 has a row** — a second consecutive gap-free week. 11-21, 11-22 and 11-23 are not yet published |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds all four live columns with `latest_date: 2026-11-20` (cases **11,762**, deaths **5,775**, recovered 3,240, isolation 2,036); the `insp_fallback` block names **SitRep N°190** (`insp.cd/sitrep-n190-mve-bdbv-20-11-2026/`) for 2026-11-20. `github_parser_conflicts` records **no new conflict after 2026-11-06**; the 2026-10-30 entry still shows github 5,058 retained over parser 5,372 (the withdrawn Ituri harmonisation) |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP daily reports for reporting days **2026-11-15 … 2026-11-20** (screened 11-18 … 11-23), a **WHO AFRO** file dated 2026-11-15 (screened 11-19) and **Africa CDC** sitreps dated 2026-11-09, 11-10, 11-14, 11-15 and 11-17 (screened 11-21) |
| `data/spread-summaries/spread_summary.json` | The DRC national record with the day-by-day INSP narrative for SitReps **N°185–N°190** (each day's national new cases and deaths, the community/treatment-centre death split and the provincial split); the Ituri, North Kivu and health-zone records at 2026-11-20 (Ituri 8,028 / 3,791; North Kivu 3,055 / 1,708; Rwampara, Bunia, Nyankunde, Nizi, Butembo, Katwa, Oicha); and the **WHO AFRO external situation report with data as of 15 November 2026** (68 health zones, 248 health areas, cumulative 11 432 / 5 593, week-46 totals, the 21-day comparisons) |
| `data/npi-summaries/npi_summary.json` | **Daily national laboratory volume and positivity for 15–20 November**; daily alert counts for 17–20 November; contact follow-up for 19 and 20 November; safe-and-dignified burials in Ituri and North Kivu; points-of-entry screening |
| `data/context-summaries/context_summary.json` | WHO AFRO's own trend statement ("no downward trend over the last six weeks"; three-week totals −6.7% cases, −4.6% deaths); the DHIS2 onset-based curve (370 in week 43, 306 in week 44, weeks 44–46 incomplete, median onset-to-report delay 5 days, 90th percentile 14 days); the 51 pending Nord-Ubangi samples and the restored Nord-Ubangi laboratory; a pre-stockout of laboratory consumables (cryotubes) on 19 November; the Tchomia strike on 15, 17 and 18 November; the Bas-Uélé providers' strike on 17 November; Ituri's 493 confirmed deaths still "to be allocated" on 20 November; reporting-completeness caveats |
| `data/pharma-summaries/pharma_summary.json` | Vaccination head-counts only: North Kivu cumulative 3,352 (15 Nov) → 3,901 (17 Nov) → 4,370 (18 Nov), with 458 doses administered on 19 Nov; Ituri pre-stock-out alert on vaccines with ten people vaccinated on 17 Nov (cumulative 443 at Bunia); plus North Kivu case-management head-counts. Head-counts and the bare fact that programmes continue — nothing else |
| `forecasts/numbers/2026-11-17.csv`, `reasoning/2026-11-17_numbers-forecast.md` | My previous round, used as a prior and scored in §8. **No `prior_forecasts/` mount this session**; the prior is in-repo |

Latest authoritative report in repo: **INSP SitRep N°190, reporting day 2026-11-20**. Latest independent cross-check: **WHO AFRO external situation report, data as of 15 November 2026**.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples analysed and the resulting positivity percentages, alert and contact-follow-up head-counts and coverage rates, bed occupancy and patient counts, burial counts, vaccination head-counts — together with the high-level statement that no pharmaceutical intervention is operating at a scale capable of bending the national curve inside the window. Where `pharma_summary.json` mixes campaign head-counts with research-programme material, I took only the head-counts and the bare fact that programmes are ongoing; I did not read, restate or reconstruct any protocol, design, dosing or clinical content. Where `npi_summary.json` and `context_summary.json` mention laboratories or clinical care, I took only the aggregate throughput, positivity and occupancy numbers and the fact that capacity was constrained. I did not retrieve, restate, transform or reconstruct any laboratory, sampling, diagnostic, pathogen-handling, clinical-treatment, dosing or study-design detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate and ignored the rest.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-October = 31+28+31+30+31+30+31+31+30+31 = **304**; to end-November = **334**.
- 2026-11-20 → day-of-year 304+20 = 324; (324−1) mod 7 = 323 mod 7; 7×46 = 322, so 323−322 = **1**; Thu+1 = **Friday** ✓ (the anchor is a Friday this round, not a Saturday).
- 2026-11-24 → day 328; 327 − 322 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).
- 2026-11-29 → day 333; 332 − 329 (7×47) = 3 → **Sunday** ✓. 12-06 → day 340; 339 − 336 = 3 → Sunday ✓. 12-13 → day 347; 346 − 343 = 3 → Sunday ✓. 12-20 → day 354; 353 − 350 = 3 → **Sunday** ✓.

The first four Sundays strictly after 2026-11-24 are therefore **11-29, 12-06, 12-13, 12-20**.

**Anchor.** `anchor_date` = **2026-11-20** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **11,762 confirmed cases** and **5,775 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-11-20,11762,5775,3240,,,2036,`; the metadata `github` blocks (`latest_date 2026-11-20`, `latest_value` 11762 / 5775 / 3240 / 2036) plus the `insp_fallback` pointer to SitRep N°190; and the N°190 narrative in `spread_summary.json` — *"situation report N°190 for the reporting day of 20 November 2026 records 39 new confirmed cases and 23 confirmed deaths (17 community deaths and 6 in treatment centres) in three provinces — Ituri (23), Nord-Kivu (15) and Haut-Uélé (1) — a 9.3% decrease on the previous day, for cumulative national totals of 11,762 confirmed cases and 5,775 confirmed deaths (case fatality 49.1%); of 625 samples analysed, 39 (6.2%) were positive."* Reported cumulative CFR 5,775/11,762 = **49.099%**, matching INSP's printed 49.1% ✓. Provincial split 23+15+1 = **39** ✓; death split 17+6 = **23** ✓.

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-11-29 | **9** | 11-21 … 11-29 inclusive — a **bridging interval two days longer than a week** |
| +2 | 2026-12-06 | 16 | the 7 days 11-30 … 12-06 |
| +3 | 2026-12-13 | 23 | the 7 days 12-07 … 12-13 |
| +4 | 2026-12-20 | 30 | the 7 days 12-14 … 12-20 |

`cumulative` = the reported cumulative count on `horizon_date`.

**Consequence of the Friday anchor.** The +1 window is **9 days**: Sat 11-21, the full Sun–Sat week, and Sun 11-29 — it contains **two Sundays and two Saturdays**. As in the last six rounds I apply **no day-of-week adjustment**: the three most recent Sundays printed 70 (11-08), 65 (11-01) and 56 (11-15) against weekly means of 65.1, 64.7 and 63.7, and the two most recent Saturdays printed 60 (11-14) and 42 (11-07) against 65.1 and 64.7 — i.e. weekend days are within normal daily scatter, and an explicit weekday weight would add noise, not information. I take a day-of-week-balanced base, scale by 9/7, and absorb the two extra days into σ_L.

## 3. Pipeline closure — a second complete week, reconciling three ways

The INSP narrative gives national new confirmed cases and deaths for **every** reporting day 11-15 → 11-20. Combined with the CSV cumulatives and the laboratory positives:

| day | SitRep | new cases (narrative, provincial split) | cum. cases (CSV) | implied daily | lab samples / positives | new deaths (community + CTE) | cum. deaths (CSV) | implied daily |
|---|---|---|---|---|---|---|---|---|
| 11-14 (Sat) | N°184 | 60 | 11,376 | — | 634 / 60 | 36 (14+22) | 5,568 | — |
| 11-15 (Sun) | N°185 | 56 (Ituri 23, NK 29, HU 3, Tshopo 1) | 11,432 | **56** ✓ | 435 / 56 ✓ | 25 (18+7) | 5,593 | **25** ✓ |
| 11-16 (Mon) | N°186 | 72 (Ituri 30, NK 36, HU 6) | 11,504 | **72** ✓ | 488 / 72 ✓ | 39 printed (20+19) | 5,630 | **37** ✗ (see below) |
| 11-17 (Tue) | N°187 | 109 (NK 71, Ituri 35, HU 2, Tshopo 1) | 11,613 | **109** ✓ | 668 / 109 ✓ | 48 (34+14) | 5,678 | **48** ✓ |
| 11-18 (Wed) | N°188 | 67 (Ituri 33, NK 28, HU 6) | 11,680 | **67** ✓ | 643 / 67 ✓ | 37 (24+13) | 5,715 | **37** ✓ |
| 11-19 (Thu) | N°189 | 43 (Ituri 26, NK 16, HU 1) | 11,723 | **43** ✓ | 753 / 43 ✓ | 37 (22+15) | 5,752 | **37** ✓ |
| 11-20 (Fri) | N°190 | 39 (Ituri 23, NK 15, HU 1) | 11,762 | **39** ✓ | 625 / 39 ✓ | 23 (17+6) | 5,775 | **23** ✓ |

Checks, all by hand:
- **Provincial splits sum to the national figure every day:** 23+29+3+1 = 56; 30+36+6 = 72; 71+35+2+1 = 109; 33+28+6 = 67; 26+16+1 = 43; 23+15+1 = 39 ✓.
- **Six-day case total (series):** 11,762 − 11,376 = **386**. Narrative sum: 56+72 = 128; +109 = 237; +67 = 304; +43 = 347; +39 = **386** ✓.
- **Six-day death total (series):** 5,775 − 5,568 = **207**. Narrative sum: 25+39 = 64; +48 = 112; +37 = 149; +37 = 186; +23 = **209** — a **2-death discrepancy**, located entirely on 11-16, where N°186 prints 39 new deaths (20 community + 19 treatment-centre) but its own cumulative 5,630 is only 37 above the previous day's 5,593. **The series governs: I use 37.** This is the only reconciliation failure of the week and it is immaterial to the forecast (0.97% of the week's deaths); it is carried in σ_obs, not in the median.
- **Laboratory cross-check.** The daily positives in `npi_summary.json` (56, 72, 109, 67, 43, 39) equal the daily new confirmed cases **exactly on all six days**; 56+72+109+67+43+39 = **386** ✓.
- **Trailing-7 case total at the anchor:** 11,762 − 11,316 (11-13) = **446**. Trailing-7 deaths: 5,775 − 5,532 = **243**.
- **Independent cross-check.** WHO AFRO (data as of 15 November 2026) gives cumulative national totals of **11 432 confirmed cases including 5 593 confirmed deaths** — exactly the series' 11-15 values ✓ — and **68 health zones and 248 health areas across eight provinces** with Watsa (Haut-Uélé) the only newly affected zone. It reports epidemiological **week 46 (9–15 Nov) = 442 confirmed cases**, which equals the series' 11,432 − 10,990 = **442** exactly ✓. Its 21-day comparison: *"nationally 1 369 confirmed cases were reported in [weeks 44–46, 26 Oct – 15 Nov] against 1 468 during weeks 41–43 (5–25 October) (−6.7%)"*; the series' own versions are 11,432 − 10,060 = **1,372** and 10,060 − 8,603 = **1,457** (−5.8%). The denominators differ by 0.8% and the numerators by 0.2% — close agreement, and I note the small disagreement rather than reconciling it.
- **Provincial cumulatives printed at 11-20 reconcile with my daily sums exactly.** Ituri 7,858 (my 11-14 derivation last round) + 170 = **8,028** = the figure printed in N°190 ✓; North Kivu 2,860 + 195 = **3,055** = the printed figure ✓. Shares: 8,028/11,762 = 68.25% against INSP's printed 68.3% ✓; 3,055/11,762 = 25.97%.

## 4. Reporting artefacts identified and how they were handled

**4.1 The decisive new evidence: counts and laboratory yield fall together on record testing volume.** National samples analysed and positives (`npi_summary.json`):

| day | samples | positives | positivity |
|---|---|---|---|
| 11-15 | 435 | 56 | 12.9% |
| 11-16 | 488 | 72 | 14.8% |
| 11-17 | 668 | 109 | 16.3% |
| 11-18 | 643 | 67 | 10.4% |
| 11-19 | **753** | 43 | **5.7%** |
| 11-20 | 625 | 39 | **6.2%** |

Six-day totals by hand: samples 435+488 = 923; +668 = 1,591; +643 = 2,234; +753 = 2,987; +625 = **3,612** → **602.0 samples/day**. Positives **386** → 64.3/day; 386/3,612 = **10.69% positivity**.

Consecutive comparison blocks (earlier figures from last round's reading of the same file):
- **10-25…10-31:** 3,114 samples, 500 positives → 16.06%, 444.9/day
- **11-01…11-07:** ≈3,204 samples, 453 positives → ≈14.1%, ≈457.7/day
- **11-08…11-14:** 4,142 samples, 456 positives → 11.01%, 591.7/day
- **11-15…11-20:** 3,612 samples, 386 positives → **10.69%**, **602.0/day**

**Volume is now flat week-on-week (+1.7%), so the rule I adopted last round does not fire.** That rule was: *when sample volume moves by more than ~15% week on week, positivity is dominated by the denominator and is evidence about case-finding effort, not transmission.* Here the denominator is stable, and within the week the **two lowest-positivity days carried the two highest sample volumes** (753 and 625 against a six-day mean of 602). That is the opposite of a denominator effect: it is a genuine fall in yield. And unlike last round, the counts themselves fell with it (43, 39 — the two lowest daily counts since 11-07's 42). **Counts and positivity now agree, which is why I move the level down this round where I refused to last round.**

Counterweight, and the reason I do not simply extrapolate the last two days: **11-17 printed 109 cases, 71 of them in North Kivu, on 668 samples at 16.3% positivity.** A single day at 2.8× the trailing-7 daily mean, concentrated in one province, has the signature of a batch release. If 11-17 pulled confirmations forward, 11-19 and 11-20 are partly depleted and will rebound. I size this risk explicitly in scenario C (§5.5, weight 0.18) rather than in the median.

**4.2 National totals still cover only the laboratories and provinces that transmitted.** N°189 and N°190 both describe "the laboratories transmitting data" and alerts "in the six provinces transmitting data" (Bas-Uélé, Nord-Ubangi, Ituri, North Kivu, Sud-Ubangi, Tshopo). Only three provinces reported cases on 11-18, 11-19 and 11-20. Since the non-reporting provinces together contribute ~1–2 confirmed cases a week, this cannot explain the fall; but it is a chronic feature of the series, carried in σ_obs.

**4.3 The withdrawn Ituri harmonisation is now twenty-one reporting days old and has not returned.** The 29 October exercise (printed Ituri death step 3,436 → 3,750) was reversed within 24 hours; the consolidated feed resolved 2026-10-30 to **5,058** (github retained over parser 5,372) and `github_parser_conflicts` records **no new conflict after 2026-11-06**. N°190 prints Ituri's cumulative confirmed deaths at **3,791**, squarely on the un-harmonised track (my 11-14 derivation of 3,715 plus 76 over six days = 3,791 ✓), not the ≈4,070 the harmonised track would now imply. `context_summary.json` records that Ituri's health-zone table of **20 November again carries 493 confirmed deaths as "to be allocated"** — the same figure as on 16 October and 12 November. That is a *within-province* zone-allocation backlog and is already inside the national total. **I cut the probability of a ≈+280 national death step inside the window from 0.08 to 0.05** (§7.3), keeping it non-zero because such reconciliations have recurred repeatedly in this outbreak (June DHIS2; 22 July provincial databases; the August North Kivu and Haut-Uélé death harmonisations).

**4.4 Isolation column is partly carried forward and is not a case signal.** `national_suspected_cases_in_isolation` reads 1,681 (11-14), **1,681** (11-15), 1,743 (11-16), **1,743** (11-17), 1,722, 2,079, 2,036. Two pairs of identical consecutive values indicate carry-forward, not measurement. The level has roughly doubled since 11-07 (1,010), which corroborates heavy suspect throughput but says nothing about confirmed incidence. I forecast nothing from it.

**4.5 Alerts are flat-to-rising; contact coverage has improved.** Alerts (`npi_summary.json`): 4,258 (11-17, six provinces), 4,495 (11-18, seven), 4,565 (11-19, six), 4,604 (11-20, six) — against 4,108–4,429 the previous week, so the alert pipeline is **not** shrinking. Validation rates 10.4%, 11.7%, 11.3%, 12.4%. Contact follow-up: 25,501 of 29,891 seen (**85.3%**) on 11-19, up from 79.2% the previous day; 28,945 of 35,643 (**81.2%**) on 11-20 in only five provinces. Against the previous week's pool of ≈34,935/day at 82.0% coverage, the pool is slightly smaller and coverage slightly better. **Rising alerts against falling confirmations is the single most important internal tension in this round**: it is consistent with a falling true incidence inside a still-intense case-finding effort, and it is also consistent with a two-day reporting dip. Both readings are carried (scenarios A and C).

**4.6 Geographic footprint stopped expanding.** N°190: *"no new health zone was affected in the country during the [period]."* WHO AFRO at 15 November: **68 of 178 health zones** and **248 health areas**, with **48 of the 68 affected zones** reporting at least one new confirmed case during weeks 44–46 — against **51 of 67** in the previous report's 21-day window. Fewer zones actively reporting is a mild contraction signal.

**4.7 Care-pipeline pressure moved sharply the *other* way in North Kivu.** North Kivu treatment-centre occupancy went 35% (153 of 434 beds, 11-14) → 514 patients (11-15) → 521 (11-16) → **72% (11-17)** → **82.7% (359 of 434, 11-18)** → **83.2% (361 of 434, 11-19)**, with confirmed inpatients rising 116 → 139, and 243–279 further patients managed outside the standardised treatment network. Nord-Ubangi recorded **160% bed occupancy (40 patients for 25 beds)** on 15 November. Ituri occupancy stayed 36–37% with saturation at Mambasa, Kilo, Mangala and Mandima. **Hospital pressure is a leading indicator and it is rising in North Kivu while confirmations fall** — the main quantitative reason scenario C keeps a weight of 0.18. Recoveries rose 3,083 → 3,240 = 157 over six days = **26.2/day**, up from 20.4/day.

**4.8 Ascertainment tilt rose again.** Community post-mortem confirmations over the six days: 18+20+34+24+22+17 = **135 of 386 = 35.0%**, against 32.0% the previous week and 30.9% the week before. Treatment-centre deaths 7+19+14+13+15+6 = **74 over 6 days = 12.3/day**, down from 14.1/day. Confirmations among the living (386 − 135)/6 = **41.8/day**, down from 44.3/day. So the death-biased tilt is still widening, which is the mechanism behind the CFR rise in §6.

**4.9 Supply and workforce frictions that could suppress or displace counts.** A **pre-stockout of laboratory consumables (cryotubes)** reported on 19 November; 51 Nord-Ubangi samples pending or awaiting re-collection on 15 November with the provincial laboratory only just restored (31 samples, all negative) after about a day's suspension; a providers' strike in Bas-Uélé on 17 November; the Tchomia strike continuing on 15, 17 and 18 November; shortages of burial teams at Damas, Mambasa and Gety; Ituri's burial realisation rate 64–68% with only 8–11 bodies swabbed on 18 and 20 November against 69 of 94 on 17 November. A collapse in post-mortem swabbing directly removes community confirmations from the count — and community confirmations are 35% of all confirmations. **This is a genuine alternative explanation for part of the 11-19/11-20 fall** and is one reason I do not extrapolate it.

## 5. Case dynamics (arithmetic)

### 5.1 Trailing-7 totals and daily counts

Trailing seven-day confirmed cases, cum(d) − cum(d−7), for every day of the anchor week:

| ending | value | | ending | value |
|---|---|---|---|---|
| 11-14 | 11,376 − 10,920 = **456** | | 11-18 | 11,680 − 11,197 = **483** |
| 11-15 | 11,432 − 10,990 = **442** | | 11-19 | 11,723 − 11,254 = **469** |
| 11-16 | 11,504 − 11,042 = **462** | | 11-20 | 11,762 − 11,316 = **446** |
| 11-17 | 11,613 − 11,114 = **499** | | | |

Mean of the six values after the anchor week opened (442, 462, 499, 483, 469, 446): 442+462 = 904; +499 = 1,403; +483 = 1,886; +469 = 2,355; +446 = **2,801**; /6 = **466.8**. The band 442–499 is wider than last week's 438–458, because of the 11-17 spike. The last reading, 446, is the lowest of the six.

Daily counts, 11-15 → 11-20: 56, 72, 109, 67, 43, 39. Mean of the last 7 (incl. 60 on 11-14) = 446/7 = **63.71/day**; last 14 = 884/14 = **63.14/day**; last 21 = 1,348/21 = **64.19/day**; last 28 = 1,886/28 = **67.36/day**. **Last 3 days = 149/3 = 49.67/day; last 2 days = 82/2 = 41.0/day.**

### 5.2 Friday-aligned weekly totals (the anchor is a Friday)

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 10-09 | 8,914 | 8,914 − 8,442 = 472 | — |
| 10-16 | 9,415 | 9,415 − 8,914 = 501 | 1.061 |
| 10-23 | 9,876 | 9,876 − 9,415 = 461 | 0.920 |
| 10-30 | 10,414 | 10,414 − 9,876 = 538 | 1.167 |
| 11-06 | 10,878 | 10,878 − 10,414 = 464 | 0.863 |
| 11-13 | 11,316 | 11,316 − 10,878 = 438 | 0.944 |
| 11-20 | **11,762** | **446** | **1.018** |

Three weeks of 464, 438, 446 — mean 449.3, range 6%. **The weekly series is flat.** The whole case for a lower median rests on the shape *inside* the last week and on the positivity collapse, not on the weekly totals.

### 5.3 Top-down rate estimators (all by hand)

**Log-linear fit to the six most recent Friday weeks** (501, 461, 538, 464, 438, 446; x = 0…5). ln: 6.216606, 6.133398, 6.287858, 6.139884, 6.082219, 6.100319. Sum = 36.960284, mean **6.160047**. x̄ = 2.5, Sxx = 2(6.25+2.25+0.25) = **17.5**.
Deviations: +0.056559, −0.026649, +0.127811, −0.020163, −0.077828, −0.059728 (sum ≈ 0 ✓).
Sxy = (−2.5)(0.056559) + (−1.5)(−0.026649) + (−0.5)(0.127811) + (0.5)(−0.020163) + (1.5)(−0.077828) + (2.5)(−0.059728)
= −0.141398 + 0.039974 − 0.063906 − 0.010082 − 0.116742 − 0.149320 = **−0.441474**.
slope = −0.441474/17.5 = −0.0252271 → **r = e^−0.0252271 = 0.9751/week**; intercept = 6.160047 + 0.063068 = 6.223115; fitted level at x = 5 = e^(6.223115 − 0.126136) = e^6.096979 = **444.5**.
Residuals: −0.006509, −0.064490, +0.115197, −0.007550, −0.039988, +0.003339 (sum ≈ 0 ✓); Σ² = 0.0000424+0.0041589+0.0132703+0.0000570+0.0015990+0.0000111 = **0.0191387** on 4 df → s = **0.0692** in logs.

**Day-of-week-balanced 14-day blocks** (each weekday exactly twice), as weekly rates: 11,316 − 10,414 = 902 → 451.0 (to 11-13); 11,762 − 10,878 = 884 → **442.0 (to 11-20)**. Last step 442.0/451.0 = **0.9801/week**.

**21-day blocks**, weekly rates: 1,440/3 = 480.0 (to 11-13); 1,348/3 = **449.3 (to 11-20)**. Step 449.3/480.0 = **0.9360/week**.

**28-day blocks**: 1,901/4 = 475.25 (to 11-13); 1,886/4 = **471.5 (to 11-20)**. Step 471.5/475.25 = **0.9921/week**.

**Friday-week geometric means.** 501 → 446 over 5 steps: ln(0.890220) = −0.116260, /5 = −0.023252 → **0.9770**. 472 → 446 over 6 steps: ln(0.944915) = −0.056667, /6 = −0.009445 → **0.9906**. 438 → 446 over 1 step: **1.0183**.

**Independent estimate (WHO AFRO, data as of 15 November).** Weeks 44–46 vs 41–43: 1,369 vs 1,468 (−6.7%) → ln(0.932561)/3 = −0.069812/3 = −0.023271 → **0.9770/week**. The series' own version (1,372 vs 1,457): ln(0.941661)/3 = −0.060107/3 = −0.020036 → **0.9802/week**.

**Onset-based estimate.** WHO AFRO reports DHIS2 confirmed cases by week of symptom onset at **370 in week 43 and 306 in week 44** (−17.3%), with weeks 44–46 still incomplete (median onset-to-report delay 5 days, 90th percentile 14 days). Because of that right-truncation I use this only as directional support for a decline, not as a rate.

The estimators span **r ≈ 0.936 to 1.018**, centred at **≈0.977**. Six of the eight sit between 0.936 and 0.992. WHO AFRO's own narrative judgement is explicitly more conservative: *"the national seven-day average has held between 61 and 76 confirmed cases per day since the beginning of October and between 62 and 65 during week 46 … with no downward trend over the last six weeks."* **My chosen rate of 0.9387 sits below all but one estimator, and I inflate σ_r to say so.**

### 5.4 Provincial decomposition — the Ituri decline is the engine, North Kivu is the noise

Provincial six-day totals to 11-20, summed by hand from the daily narratives (§3), and seven-day totals using 11-14's split (Ituri 28, NK 25, HU 2, Tshopo 5):
- **Ituri** 23+30+35+33+26+23 = 23+30 = 53; +35 = 88; +33 = 121; +26 = 147; +23 = **170**; 7-day (with 11-14's 28) = **198**
- **North Kivu** 29+36+71+28+16+15 = 29+36 = 65; +71 = 136; +28 = 164; +16 = 180; +15 = **195**; 7-day = **220**
- **Haut-Uélé** 3+6+2+6+1+1 = **19**; 7-day = **21**
- **Tshopo** 1+0+1+0+0+0 = **2**; 7-day = **7**
- Periphery **0**
Check: 170 + 195 + 19 + 2 = **386** = the series' six-day total ✓; 198+220+21+7 = **446** = the trailing-7 ✓.

| province | 7 d to 11-06 (approx.) | 7 d to 11-13 (approx.) | 7 d to 11-20 | derived cumulative at 11-20 | printed at 11-20 |
|---|---|---|---|---|---|
| Ituri | ~233 | ~241 | **198** | 7,830 + 198 = **8,028** | **8,028** ✓ |
| North Kivu | ~218 | ~150 | **220** | 2,835 + 220 = **3,055** | **3,055** ✓ |
| Haut-Uélé | ~30 | ~36 | **21** | — | — |
| Tshopo | ~2 | ~9 | **7** | — | — |
| **total** | **464** | **438** | **446** | **11,762 / 5,775** | ✓ |

- **Ituri fell 18% week on week** (241 → 198) and is corroborated by WHO AFRO: Bunia 170 → 149, Rwampara 71 → 48, and "Mandima, Bunia and Rwampara reported fewer cases" between the two 21-day periods, while Ituri's own three-week total drove the national −6.7%. Against that, **Mongbwalu rose 10 → 22** and **Kilo re-ignited with five cases after none**. Ituri's weekly path 266 → 256 → 233 → 202 → 244 → 198 is a noisy slow decline; over six steps (266 → 198) that is (198/266)^(1/5) = e^(ln(0.744361)/5) = e^(−0.295085/5) = e^−0.059017 = **0.9427/week**.
- **North Kivu rose 47% week on week** (150 → 220), entirely on 11-17's 71. Its last three days are 28, 16, 15 = 59 → 138/week equivalent. WHO AFRO meanwhile reports NK week 46 = **169, down from 202 in week 45**, and the country's largest 21-day zone decreases in **Butembo (52 → 23)** and **Katwa (61 → 36)**. NK's weekly history (121, 173, 187, 153, 173, 207, 228, 218, 163, 220) swings ±25–45% routinely. I treat 220 as inflated by the batch and 138 as deflated by its aftermath.
- **Haut-Uélé fell back** (36 → 21) after adding Watsa on 11 November; WHO AFRO records nine Watsa cases over weeks 44–46 after none before.
- **Tshopo** continues to oscillate (14, 4, 15, 2, 11, 7) with a burial pillar that fails on several days.
- **The remaining periphery is ~0–2/week**, with Nord-Ubangi's laboratory restored on 15 November and 51 samples pending.

### 5.5 Forward build and chosen central path

**Base level L.** Candidates at the anchor: raw trailing-7 = 446; trailing-14 weekly rate = 442.0; trailing-21 = 449.3; trailing-28 = 471.5; six-week Friday log-linear fitted = 444.5; six-day block ×7/6 = 386 × 7/6 = **450.3**; mean of the six published trailing-7s = 466.8; **last-3-day rate ×7 = 347.7**; last-2-day rate ×7 = 287.

The short-window estimators cluster tightly at **442–450** — but every one of them is a backward average that still contains 11-16 and 11-17. Two corrections pull the anchor-date level below them:
1. **Centring.** The trailing-7 is centred ~3 days before the anchor; at r ≈ 0.96/week that is 446 × e^(ln(0.96) × 3/7) = 446 × e^(−0.040822 × 0.428571) = 446 × e^−0.017495 = 446 × 0.982657 = **438.3**. The trailing-14 is centred ~6.5 days before: 442 × e^(−0.040822 × 6.5/7) = 442 × e^−0.037907 = 442 × 0.962803 = **425.5**.
2. **The within-week gradient.** A log-linear fit through the seven daily values 60, 56, 72, 109, 67, 43, 39 (x = 0…6) gives, by hand: ln = 4.094345, 4.025352, 4.276666, 4.691348, 4.204693, 3.761200, 3.663562; sum 28.717166, mean 4.102452; Sxx = 28; Sxy = (−3)(−0.008107)+(−2)(−0.077100)+(−1)(0.174214)+0+(1)(0.102241)+(2)(−0.341252)+(3)(−0.438890) = 0.024321+0.154200−0.174214+0.102241−0.682504−1.316670 = **−1.892626**; slope = −0.067594/day. The *fitted endpoint* at x = 6 is e^(4.305233 − 0.405563) = e^3.899670 = **49.4/day = 346/week**. I do **not** use this fit's slope (×7 it implies 0.62/week, which is absurd and is driven by the 109 outlier sitting at the centre of the window), but its endpoint is a legitimate — if very noisy — estimate of where the daily rate now stands.

So the honest range for the anchor-date level is **≈346 to ≈450**. I carry **L = 420/week (60.0/day)**: a 5.8% haircut on the raw trailing-7, below both centring-corrected values' midpoint (432) but a long way above the end-of-week fit (346). The haircut is the price of taking the positivity collapse seriously; the floor at 420 is the price of two days being two days and of the 11-17 batch plausibly having depleted them.

**Scenario mixture (top-down).** Three coherent stories about the *sustained* weekly factor from L = 420:

| scenario | weight | r path | W1, W2, W3, W4 |
|---|---|---|---|
| A. **The turn is real.** Counts and positivity fell together on record volume (43 and 39 cases on 753 and 625 samples, 5.7% and 6.2%); Ituri down 18% with Bunia, Rwampara and Mandima all falling in WHO AFRO's 21-day comparison; Katwa 61→36 and Butembo 52→23; the onset-based DHIS2 curve 370 (wk 43) → 306 (wk 44); 48 of 68 zones reporting cases against 51 of 67; no new health zone; recoveries up to 26.2/day; contact coverage 81–85% | **0.38** | 0.90, 0.89, 0.88, 0.87 | 378.0, 336.4, 296.0, 257.6 |
| B. **Gentle drift from a flat plateau.** Weekly totals 464, 438, 446 are flat; WHO AFRO states there is "no downward trend over the last six weeks" and the 7-day average has sat at 61–76/day since 1 October; the 21-day totals fell only 6.7%; the six-week Friday fit says 0.975 and the 14-day block step 0.980 | **0.44** | 0.98, 0.97, 0.97, 0.96 | 411.6, 399.3, 387.3, 371.8 |
| C. **The dip is post-batch depletion and the level rebounds.** 11-17 printed 109 (NK 71) — a batch signature; North Kivu bed occupancy went 35% → 83% in five days with confirmed inpatients 116 → 139; Nord-Ubangi at 160% occupancy; alerts rose to 4,604 with validation at 12.4%; Ituri's Mongbwalu (10→22) and Kilo (0→5) are re-igniting; the cryotube pre-stockout, the Bas-Uélé and Tchomia strikes and Ituri's collapse in post-mortem swabbing (8–11 bodies on 18 and 20 Nov against 69 on 17 Nov) could all be suppressing confirmations that will resurface | **0.18** | 1.05, 1.03, 1.02, 1.02 | 441.0, 454.2, 463.3, 472.6 |

Arithmetic of the scenario paths: A: 420×0.90 = 378.0; ×0.89 = 336.4; ×0.88 = 296.0; ×0.87 = 257.6. B: 420×0.98 = 411.6; ×0.97 = 399.3; ×0.97 = 387.3; ×0.96 = 371.8. C: 420×1.05 = 441.0; ×1.03 = 454.2; ×1.02 = 463.3; ×1.02 = 472.6.

Weighted means: W1 = 0.38(378.0)+0.44(411.6)+0.18(441.0) = 143.64+181.10+79.38 = **404.12**; W2 = 127.83+175.69+81.76 = **385.28**; W3 = 112.48+170.41+83.39 = **366.29**; W4 = 97.89+163.59+85.07 = **346.55**. For a right-skewed mixture the median sits below the mean, by about 1.5% at +1 widening to 3.0% at +4: 404.12×0.985 = 398.1; 385.28×0.980 = 377.6; 366.29×0.975 = 357.1; 346.55×0.970 = 336.2 → **≈398, 378, 357, 336**.

**Provincial build (bottom-up)**, from the exact weekly totals of §5.4:
- **Ituri** base **200** (the 7-day 198, rounded, with no credit for the five-week trend either way) at r = 0.95, 0.94, 0.93, 0.92 → 190.0, 178.6, 166.1, 152.8 → **190, 179, 166, 153**. I carry a mild decline rather than the measured 0.82 of this single week or the 0.9427 five-week geometric, splitting the difference toward the latter.
- **North Kivu** base **185** (between the raw 220, which contains the 71-case batch, and the last-three-day run rate of 138) at r = 0.95, 0.93, 0.92, 0.91 → 175.8, 163.4, 150.4, 136.8 → **176, 163, 150, 137**. I do not extrapolate either 1.47 or 0.63; the province's weekly history swings ±25–45% and its bed occupancy is rising.
- **Haut-Uélé** 21 → **21, 20, 19, 18** (fell back from 36 after Watsa's ignition; small and erratic; the Isiro and Wamba equipment is arriving rather than leaving)
- **Tshopo** 7 → **6, 6, 5, 5** (last six weeks 14, 4, 15, 2, 11, 7, mean 8.8; a low-but-non-trivial carry)
- **Nord-Ubangi + Bas-Uélé + Sud-Ubangi + Sud-Kivu together** → **2, 2, 2, 2** (the Nord-Ubangi laboratory is operational again with 51 samples pending)
Build totals: 190+176+21+6+2 = **395**; 179+163+20+6+2 = **370**; 166+150+19+5+2 = **342**; 153+137+18+5+2 = **315**.

**Blend** (simple average of the two routes): (398+395)/2 = 396.5 → **397**; (378+370)/2 = **374**; (357+342)/2 = 349.5 → **350**; (336+315)/2 = 325.5 → **326**.

Implied sustained weekly factors from L = 420: 397/420 = 0.9452; 374/397 = 0.9421; 350/374 = 0.9358; 326/350 = 0.9314. Geometric mean (326/420)^(1/4): ln(0.776190) = −0.253149, /4 = −0.063287, e^−0.063287 = **0.9387/week**. That sits just above the 21-day block step (0.9360) and below everything else — the 14-day step (0.9801), the six-week fit (0.9751), WHO AFRO's 21-day (0.9770), the 28-day step (0.9921). **It is a decline of roughly −6.1%/week, about double the drift I carried last round, and it is the most aggressive turn call I have made in this series.** The justification is the conjunction of falling counts and falling yield on record volume; the hedge is a wide σ_r and a 0.44 weight on near-plateau.

**Converting to the horizons.** The +1 interval is **9 days**, so `new` at +1 = 397 × 9/7 = 3,573/7 = 510.43 → **510**. Horizons +2…+4 are 7 days each and take the weekly values directly.

**Median new cases: +1 = 510 (9 days), +2 = 374, +3 = 350, +4 = 326.**
**Median cumulative cases: 11,762 → 12,272 → 12,646 → 12,996 → 13,322.**

Cross-checks:
- Per-day: 510/9 = **56.67/day** at +1, against the anchor trailing-7 of 63.71/day = **89.0%**, and against the last-3-day rate of 49.67/day = **114.1%**. The +1 median sits between persistence of the week and persistence of the last three days, nearer the former.
- Consistency with L and r: the +1 window is centred 5 days after the anchor; 60.0/day × e^(ln(0.9387) × 5/7) = 60.0 × e^(−0.063263 × 0.714286) = 60.0 × e^−0.045188 = 60.0 × 0.955818 = 57.35/day → ×9 = 516. My 510 is 1.2% below that, the bottom-up route having pulled it down ✓.
- Total +4 increment 510+374+350+326 = **1,560** over 30 days = **52.0/day = 81.6%** of the anchor daily rate.
- Observed 30-day increment ending 11-20 = 11,762 − 9,765 (10-21) = **1,997**; my forward 30 days is 1,560, i.e. **−21.9%**.
- Sanity bracket: four weeks flat at 446 ≈ 446 × 30/7 = 1,911; a sustained 0.955/week from 446 gives 548 (9 d) + 407 + 388 + 371 = 1,714; a sustained 0.92/week from 420 gives 497 + 356 + 327 + 301 = 1,481. My 1,560 sits between the last two — a *moderate* reading of a turn, not the steepest available.

## 6. Deaths (arithmetic)

### 6.1 The marginal CFR has risen for a third consecutive week

Trailing-7 confirmed deaths, cum(d) − cum(d−7): 245 (11-14); 11-15 = 5,593 − 5,354 = 239; 11-16 = 5,630 − 5,387 = 243; 11-17 = 5,678 − 5,433 = 245; 11-18 = 5,715 − 5,471 = 244; 11-19 = 5,752 − 5,505 = 247; **11-20 = 5,775 − 5,532 = 243**. The band **239–247** is the tightest week-long run of trailing-7 deaths in the entire series. **Deaths are not falling.**

Friday-aligned weekly deaths: 235 (to 10-09), 221 (10-16), 267 (10-23), 255 (10-30), 244 (11-06), 230 (11-13), **243 (11-20)**; ratios 0.940, 1.208, 0.955, 0.957, 0.943, **1.057**.

Pooled windows at the anchor, and the same windows at the previous anchor:

| window ending 2026-11-20 | deaths | cases | marginal CFR | same window ending 2026-11-13 |
|---|---|---|---|---|
| trailing 7 d | 5,775−5,532 = **243** | 446 | **54.48%** | 52.51% |
| trailing 14 d | 5,775−5,302 = **473** | 884 | **53.51%** | 52.99% |
| trailing 21 d | 5,775−5,058 = **717** | 1,348 | **53.19%** | 50.90% |
| trailing 28 d | 5,775−4,803 = **972** | 1,886 | **51.54%** | 51.73% |
| trailing 35 d | 5,775−4,536 = **1,239** | 2,347 | **52.79%** | 51.19% |
| cumulative | 5,775 | 11,762 | **49.10%** | 48.88% |

The pooled marginals sit in a **2.9-point band, 51.5%–54.5%**, centred on **≈53.0%** — about **1.5 points above** the 51.5% I used last round and **4.4 points above** the 49.5% I used the round before. The sequence of trailing-7 marginals is now 48.6% (11-07) → 53.7% (11-14) → **54.5% (11-20)**: three weeks of rising ratio, and the mechanism is visible — the community post-mortem share of confirmations went 30.9% → 32.0% → **35.0%** (§4.8).

Direction-of-bias note: with cases flat the contemporaneous ratio is nearly unbiased; **with cases falling it is biased upward**, because treatment-centre deaths are drawn from the larger case cohorts of one to two weeks earlier. Since I am forecasting a fall in cases, I must expect the marginal CFR to rise further at +1 and then stabilise as the lag works through.

**Independent death cross-check — the first in several rounds.** WHO AFRO (data as of 15 November) reports the three-week totals falling by **4.6% for deaths** against 6.7% for cases between weeks 41–43 and 44–46. The series' own version: deaths 10-26…11-15 = 5,593 − 4,887 = **706**; deaths 10-05…10-25 = 4,887 − 4,148 = **739**; 706/739 = 0.95535, a fall of **4.5%** — agreement to 0.1 point ✓. Per week: ln(0.95535)/3 = −0.045680/3 = −0.015227 → **0.9849/week** for deaths against 0.9770–0.9802/week for cases. **Deaths have been declining about 0.5–0.6 points/week more slowly than cases**, which is exactly the lag-plus-ascertainment pattern above, and it is why the death path below declines more slowly than the case path at +1.

**Population-level context from the repository**, used only as high-level context for a reported-count forecast: North Kivu treatment-centre occupancy rose from 35% (11-14) to 83.2% (361 of 434 beds, 11-19) with confirmed inpatients 116 → 139 and 243–279 patients managed outside the standardised network; Nord-Ubangi stood at 160% occupancy; Ituri held 36–37% with saturation at Mambasa, Kilo, Mangala and Mandima; provider strikes continued at Tchomia and in Bas-Uélé; Ituri's burial realisation rate was 64–68% with only 8–11 bodies swabbed on 18 and 20 November; recoveries rose to 26.2/day; free-of-charge care was launched in Katwa. Net: care capacity is tightening in North Kivu while death ascertainment stays strongly death-biased and post-mortem swabbing is itself unreliable — consistent with a marginal CFR that is flat-to-rising in the reported series. No clinical, treatment or protocol detail is used or reconstructed.

### 6.2 Chosen death path

Two routes, reconciled rather than one trusted:

- **Level route.** Recent daily death rates: 243/7 = **34.71/day** (trailing-7), 473/14 = **33.79/day** (trailing-14), 207/6 = 34.50/day (the six-day block), 97/3 = 32.33/day (last three days). Base **D = 238/week (34.0/day)**, decaying more slowly than cases at 0.96, 0.95, 0.94, 0.93 per week. Cumulative log-decay: after 1 wk −0.040822; after 2 −0.092115; after 3 −0.153990; after 4 −0.226561. Window centres in weeks after the anchor: 5/7 = 0.7143, 12.5/7 = 1.7857, 19.5/7 = 2.7857, 26.5/7 = 3.7857. Interpolating: at 0.7143 wk, 0.7143(−0.040822) = −0.029158 → ×0.971263; at 1.7857 wk, −0.040822 + 0.7857(−0.051293) = −0.081123 → ×0.922080; at 2.7857 wk, −0.092115 + 0.7857(−0.061875) = −0.140730 → ×0.868722; at 3.7857 wk, −0.153990 + 0.7857(−0.072571) = −0.211008 → ×0.809761.
  +1 = 238 × (9/7) × 0.971263 = 306.0 × 0.971263 = **297**; +2 = 238 × 0.922080 = **219**; +3 = 238 × 0.868722 = **207**; +4 = 238 × 0.809761 = **193**.
- **Structural route (post-mortem + treatment-centre decomposition).** At the anchor week, community post-mortem confirmations ran 135/6 = 22.5/day → 157.5/week and treatment-centre deaths 74/6 = 12.33/day → 86.3/week; 157.5 + 86.3 = 243.8 ≈ the series' 243 ✓. Post-mortem deaths are *simultaneously* new cases, so they scale **contemporaneously** with the case forecast at 35.0%; treatment-centre deaths lag by roughly 1–2 weeks and scale with living confirmations (65% of cases) one window earlier.
  +1: pm = 0.35 × 510 = 178.5; cte ≈ 12.33 × 9 = 111.0 (driven by the anchor week's living confirmations, 446 × 0.65 = 290/week = 41.4/day) → **289.5 ≈ 290**.
  +2: pm = 0.35 × 374 = 130.9; living confirmations in +1 = 510 × 0.65/9 = 36.8/day → cte/day = 12.33 × (36.8/41.4) = 10.96 → ×7 = 76.7 → **207.6 ≈ 208**.
  +3: pm = 0.35 × 350 = 122.5; living in +2 = 374 × 0.65/7 = 34.7/day → cte/day = 12.33 × 0.838 = 10.33 → ×7 = 72.3 → **194.8 ≈ 195**.
  +4: pm = 0.35 × 326 = 114.1; living in +3 = 350 × 0.65/7 = 32.5/day → cte/day = 12.33 × 0.785 = 9.68 → ×7 = 67.8 → **181.9 ≈ 182**.

Blending 0.4 × level route + 0.6 × structural route gives 293, 212, 200, 186, implying marginal CFRs of 57.5%, 56.7%, 57.1%, 57.1% — **above every pooled window measured this round**. I judge that too strong a claim on four weeks of a rising ratio, so I shade the path down to an implied marginal of **≈56.0%**, a 1.5-point rise on the anchor's 54.5% rather than a 3-point one:

**Median new deaths: 286 (9 days), 209, 196, 183.**
**Median cumulative deaths: 5,775 → 6,061 → 6,270 → 6,466 → 6,649.**

Cross-checks:
- Implied marginal CFRs: 286/510 = **56.08%**; 209/374 = **55.88%**; 196/350 = **56.00%**; 183/326 = **56.13%** — 1.4–1.6 points above the trailing-7 (54.48%) and 3.0 points above the pooled centre (53.0%), which is the amount a 11% case fall plus a 35% post-mortem share mechanically produces.
- Per-day: 286/9 = **31.78/day** at +1, against the anchor trailing-7 of 34.71/day (91.6%) and the last-three-day rate of 32.33/day (98.3%). The +1 death median is essentially the last-three-day run rate ✓.
- Weekly-equivalent death rates: 286 × 7/9 = **222.4**, then 209, 196, 183 — starting below the realised trailing-7 (243) and trailing-14 (236.5).
- Implied sustained weekly death factor: (183/222.4)^(1/3) = e^(ln(0.822842)/3) = e^(−0.194972/3) = e^−0.064991 = **0.9371/week**, against (326/397)^(1/3) = e^(−0.197020/3) = **0.9364/week** for cases. After +1 the two series decline at the same rate; the lag effect is concentrated entirely in the first window, which is the right structure ✓.
- Implied cumulative reported CFR: 6,061/12,272 = **49.39%**; 6,270/12,646 = **49.58%**; 6,466/12,996 = **49.75%**; 6,649/13,322 = **49.91%** — drifting up 0.16–0.29 points/week from the anchor's 49.10%, against a realised drift of 48.94% (11-14) → 49.10% (11-20) = +0.19 points/week ✓. Every value lies far below the resolved-outcome ratio 5,775/(5,775+3,240) = 5,775/9,015 = **64.06%** at the anchor.
- Total +4 death increment 286+209+196+183 = **874** on 1,560 cases = **56.03%** ✓ consistent with the chosen marginals.
- Observed 30-day death increment ending 11-20 = 5,775 − 4,727 (10-21) = **1,048**; my forward 30 days is 874, i.e. **−16.6%**, against −21.9% for cases — the correct relative ordering given WHO AFRO's −4.6% deaths vs −6.7% cases ✓.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,&nbsp;&nbsp; k = 1…4

with m_k the medians of §5.5/§6.2 and three independent standard-normal shocks:

- **ξ, σ_L = 0.070** — uncertainty in the *current level* (420/week), shared identically by all four horizons. **Raised from 0.050.** The anchor week closed completely and reconciles on three channels, which argues for a low σ_L; but this round the level is genuinely contested in a way it was not last round: the backward estimators say 442–450, the centring corrections say 425–438, the end-of-week daily fit says 346, and I chose 420 by judgement. A 90% interval of ±1.645 × 0.070 × 1.10 = ±0.126665 in logs is 420 × [0.881, 1.135] = **[370, 477]**, which covers the raw trailing-7 (446) and the centring-corrected trailing-14 (425) but not the end-of-week fit (346) — a deliberate statement that I think the two-day collapse overstates the level shift.
- **ε, σ_r = 0.092** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. **Raised slightly from 0.088**, even though the estimator spread narrowed to 0.936–1.018 (an 8.8% range). The reason is not the spread but the *position*: my chosen 0.9387 lies below seven of the eight estimators and below WHO AFRO's explicit judgement that there is "no downward trend over the last six weeks". When the median departs from the consensus of the backward estimators, the honest response is a wider rate band, not a narrower one. A 90% interval on r of 0.9387 × exp(±1.645 × 0.092 × 1.10) = 0.9387 × exp(±0.166474) = 0.9387 × [0.846648, 1.181155] = **[0.795, 1.109]**, which brackets every estimator in §5.3 (0.936, 0.975, 0.977, 0.980, 0.991, 0.992, 1.018) with room on both sides, and in particular leaves ample room for the plateau to be right.
- **η_k, σ_obs = 0.095** — independent week-to-week observation noise. **Raised from 0.090** because daily counts swung 39 → 109 inside the anchor week (against 52 → 83 the week before), because N°186's printed death count disagrees with the cumulative step by 2, because Ituri's post-mortem swabbing collapsed from 69 bodies on 11-17 to 8–11 on 11-18 and 11-20, because a cryotube pre-stockout was declared on 19 November, and because only three of eight provinces reported cases on each of the last three days.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. With σ_L² = 0.004900, σ_r² = 0.008464, σ_obs² = 0.009025, the correlation between the +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.004900 + 0.033856)/(0.149630 × 0.386457) = 0.038756/0.057828 ≈ **0.67**, rising to (0.004900 + 12×0.008464)/(0.300168 × 0.386457) = 0.106468/0.116003 ≈ **0.92** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window** — a week that comes in high does not make the next week more likely to come in low. That is a deliberately band-widening choice, and it is the right one here: the open question is whether the two-day collapse is the start of a decline or a two-day artefact, and if it is an artefact the error persists across all four horizons.

Per-horizon log-sd for `new` (cases), σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = **0.013925**:
- k=1: √(0.013925 + 0.008464) = √0.022389 = **0.149630**
- k=2: √(0.013925 + 0.033856) = √0.047781 = **0.218588**
- k=3: √(0.013925 + 0.076176) = √0.090101 = **0.300168**
- k=4: √(0.013925 + 0.135424) = √0.149349 = **0.386457**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs²):
- +2 (m = 510, 374; Σ = 884; w = 0.576923, 0.423077): Σwk = 1.423077, squared 2.025148; Σw² = 0.511834 → √(0.004900 + 0.017141 + 0.004619) = √0.026660 = **0.163279**
- +3 (Σ = 1,234; w = 0.413290, 0.303079, 0.283631): Σwk = 1.870341, squared 3.498175; Σw² = 0.343113 → √(0.004900 + 0.029608 + 0.003097) = √0.037605 = **0.193921**
- +4 (Σ = 1,560; w = 0.326923, 0.239744, 0.224359, 0.208974): Σwk = 2.315384, squared 5.361003; Σw² = 0.258363 → √(0.004900 + 0.045376 + 0.002332) = √0.052608 = **0.229364**
- +1 is identical to `new`.

Every σ is then inflated by **1.10** for model misspecification (σ_lo), and σ_hi = 1.10 × σ_lo (i.e. 1.21 × base) gives a **right-skewed** distribution (upside risks — a laboratory catch-up batch, the pending Nord-Ubangi samples, a consolidation release, a new ignition, the North Kivu hospital surge converting into confirmations — are fatter than downside ones). Final σ for cases:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.164593 / 0.181052 | 0.240447 / 0.264491 | 0.330185 / 0.363203 | 0.425103 / 0.467613 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.164593 / 0.181052 | 0.179607 / 0.197568 | 0.213313 / 0.234644 | 0.252300 / 0.277530 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1, m = 510**: lo90 = 510 × exp(−1.6449 × 0.164593) = 510 × exp(−0.270738) = 510 × 0.762817 = 389.0 → **389**; lo50 = 510 × exp(−0.111018) = 510 × 0.894923 = 456.4 → **456**; hi50 = 510 × exp(0.122120) = 510 × 1.129890 = 576.2 → **576**; hi90 strict = 510 × exp(0.297791) = 510 × 1.346880 = 686.9 → 687, then bumped to **721**.
- **cases `new` +4, m = 326**: lo90 = 326 × exp(−1.6449 × 0.425103) = 326 × exp(−0.699251) = 326 × 0.496957 = 162.0 → **162**; median **326**; hi90 strict = 326 × exp(0.769159) = 326 × 2.157949 = 703.5 → 704, bumped to **750**.
- **cases `cumulative` +3 increment, m = 1,234**: lo90 = 1,234 × exp(−1.6449 × 0.213313) = 1,234 × 0.704071 = 868.8 → 869, so cumulative = 11,762 + 869 = **12,631**; median 11,762 + 1,234 = **12,996**.

**The hi90 bump (cases).** At every horizon the strict lognormal 95th percentile is raised by **5.0% (+1), 5.5% (+2), 6.0% (+3), 6.5% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up batch of the 11-17 kind (109 cases in a day, 71 in one province); the 51 pending Nord-Ubangi samples; a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); the North Kivu hospitalisation surge (occupancy 35% → 83%, confirmed inpatients 116 → 139) converting into confirmations; a genuine new ignition. Cases `new`: 687→**721**, 578→**610**, 636→**674**, 704→**750**. Cases `cumulative` increment: 1,224→**1,291**, 1,815→**1,924**, 2,463→**2,623** (the +1 cumulative uses the same 721).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 389+252 = 641 | **658** | ✓ ≥ |
| cases lo10 at +2 | 500+363 = 863 | **864** | ✓ ≥ |
| cases median at +2 | 510+374 = 884 | **884** | ✓ = |
| cases hi10 at +2 | 522+387 = 909 | **906** | ✓ ≤ |
| cases hi50 at +2 | 576+447 = 1,023 | **1,010** | ✓ ≤ |
| cases lo90 at +3 | 641+203 = 844 | **869** | ✓ ≥ |
| cases lo10 at +3 | 863+336 = 1,199 | **1,201** | ✓ ≥ |
| cases hi10 at +3 | 909+366 = 1,275 | **1,271** | ✓ ≤ |
| cases lo90 at +4 | 844+162 = 1,006 | **1,030** | ✓ ≥ |
| cases lo10 at +4 | 1,199+309 = 1,508 | **1,511** | ✓ ≥ |
| cases median at +4 | 510+374+350+326 = 1,560 | **1,560** | ✓ = |
| cases hi10 at +4 | 1,275+346 = 1,621 | **1,615** | ✓ ≤ |
| cases hi90 at +4 | 721+610+674+750 = 2,755 | **2,623** | ✓ ≤ |
| deaths lo90 at +2 | 213+138 = 351 | **360** | ✓ ≥ |
| deaths lo10 at +2 | 280+202 = 482 | **483** | ✓ ≥ |
| deaths hi10 at +2 | 293+216 = 509 | **508** | ✓ ≤ |
| deaths hi90 at +2 | 413+340 = 753 | **737** | ✓ ≤ |
| deaths lo10 at +3 | 482+188 = 670 | **672** | ✓ ≥ |
| deaths hi10 at +3 | 509+205 = 714 | **713** | ✓ ≤ |
| deaths lo10 at +4 | 670+173 = 843 | **845** | ✓ ≥ |
| deaths hi10 at +4 | 714+194 = 908 | **907** | ✓ ≤ |
| deaths hi90 at +4 | 413+340+378+420 = 1,551 | **1,441** | ✓ ≤ |

The margin is 1–3 units at the inner quantiles and 9–132 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (11,762 + 389 = 12,151 … 11,762 + 721 = 12,483; 5,775 + 213 = 5,988 … 5,775 + 413 = 6,188).

### 7.3 Deaths — lognormal part plus a smaller harmonisation point mass

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = **0.062 (+1), 0.072, 0.082, 0.092 (+4)** for `new`, and 0.062, 0.067, 0.072, 0.077 for the `cumulative` increment (the CFR error averages across weeks). These are unchanged from last round, on balance: I now have an **independent death cross-check** for the first time in several rounds (WHO AFRO's −4.6% over 21 days matching the series' −4.5%), which argues for a cut; but I have also moved the marginal CFR to 56%, **above every pooled window I measured**, which is a judgement with real downside risk and argues for an increase. The two cancel. The resulting 90% range on the +1 marginal is roughly **0.475–0.665** around 0.561, and about **0.375–0.815** at +4.

Combined base σ for deaths `new` = √(σ_case,k² + σ_CFR,k²): √(0.022389+0.003844) = √0.026233 = 0.161967 (+1); √(0.047781+0.005184) = √0.052965 = 0.230142 (+2); √(0.090101+0.006724) = √0.096825 = 0.311167 (+3); √(0.149349+0.008464) = √0.157813 = 0.397257 (+4). For the cumulative increment: 0.161967 (+1); √(0.026660+0.004489) = √0.031149 = 0.176490 (+2); √(0.037605+0.005184) = √0.042789 = 0.206855 (+3); √(0.052608+0.005929) = √0.058537 = 0.241944 (+4). Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.178164 / 0.195981 | 0.253156 / 0.278472 | 0.342284 / 0.376512 | 0.436983 / 0.480681 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.178164 / 0.195981 | 0.194139 / 0.213553 | 0.227541 / 0.250295 | 0.266138 / 0.292752 |

Worked example (deaths `new` +1, m = 286): lo90 = 286 × exp(−1.6449 × 0.178164) = 286 × exp(−0.293053) = 286 × 0.745983 = 213.3 → **213**; lo50 = 286 × exp(−0.120172) = 286 × 0.886769 = 253.6 → **254**; hi50 = 286 × exp(0.132189) = 286 × 1.141317 = 326.4 → **326**; hi80 = 286 × exp(0.251149) = 286 × 1.285500 = 367.7 → **368**; strict lognormal hi90 = 286 × exp(0.322378) = 286 × 1.380410 = 394.8 → 395.

**The harmonisation point mass, reduced again.** On top of the lognormal I mix in a discrete jump of **+280 confirmed deaths**, representing re-application of the Ituri data-harmonisation of 29 October (printed Ituri death step 3,436 → 3,750; sized at 280 to allow for a partial or phased re-application). **I cut the total probability from 0.08 to 0.05 across the window**, because the step has now stayed withdrawn for twenty-one further reporting days, the consolidated feed shows no new conflict after 2026-11-06, and N°190 prints Ituri's cumulative deaths at 3,791 — squarely on the un-harmonised track. Per horizon, decaying: **p₁ = 0.02 (9-day window), p₂ = 0.01, p₃ = 0.01, p₄ = 0.01**; the cumulative-increment rows use the running sums 0.02, 0.03, 0.04, 0.05.

Because each p_k ≤ 0.02 for `new`, the jump touches **only the 95th percentile** of each `new` row; every other quantile is pure lognormal. Solving P(X > x) = 0.05 for the mixture, by hand (Φ read from the standard normal table at the stated z):
- **deaths `new` +1** (p = 0.02): the jumped component has P(L > x−280) ≈ 1.000 for x near 410, so P(L > x) = (0.05 − 0.02)/0.98 = 0.030612 → z = 1.8719; x = 286 × exp(1.8719 × 0.195981) = 286 × exp(0.366874) = 286 × 1.443216 = 412.8 → hi90 = **413**.
- **deaths `new` +2** (p = 0.01): P(L > x) = (0.05 − 0.01)/0.99 = 0.040404 → z = 1.7466; x = 209 × exp(1.7466 × 0.278472) = 209 × exp(0.486359) = 209 × 1.626384 = 339.9 → hi90 = **340**.
- **deaths `new` +3** (p = 0.01): ln(80/196) = −0.896088, z = −2.618 → P(L > x−280) ≈ 0.9956; P(L>x) = (0.05 − 0.009956)/0.99 = 0.040448 → z = 1.7461; x = 196 × exp(1.7461 × 0.376512) = 196 × exp(0.657415) = 196 × 1.929796 = 378.2 → hi90 = **378**.
- **deaths `new` +4** (p = 0.01): ln(120/183) = −0.421953, z = −0.9656 → P(L > 120) = 0.8329; P(L>x) = (0.05 − 0.008329)/0.99 = 0.042092 → z = 1.7285; x = 183 × exp(1.7285 × 0.480681) = 183 × exp(0.830857) = 183 × 2.295284 = 420.0 → hi90 = **420**.
- **deaths `cumulative` increment +2** (p = 0.03), by iteration: at x = 738, ln(458/495) = −0.077690 → z = −0.400164 → P(L > 458) = 0.6555; P(L>x) needed = (0.05 − 0.019665)/0.97 = 0.031273 → z = 1.8620 → x = 495 × exp(0.397637) = 736.7 → **737** → cumulative 5,775 + 737 = **6,512**.
- **deaths `cumulative` increment +3** (p = 0.04), by iteration: converges to **1,071** → **6,846**.
- **deaths `cumulative` increment +4** (p = 0.05), by iteration: converges to **1,441** → **7,216**.

This replaces the generic +5.0/5.5/6.0/6.5% hi90 bump on deaths (which would have given 415/364/400/428); the mixture value is at least as large at +1 and +4 and slightly smaller at +2 and +3, and it is the more defensible construction because the discrete risk it represents is specific and quantified. The visible consequence is still a gap between hi80 and hi90 on the death rows (368 → 413 at +1), but it is much smaller than two rounds ago (318 → 390), which is the correct response to twenty-one clean days.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **49.28%–49.57%**; +2 **49.40%–49.89%**; +3 **49.48%–50.02%**; +4 **49.55%–50.16%**. The whole grid sits within about a point of the anchor's 49.10%, below every pooled marginal measured this round (51.5–54.5%) and far below the 64.06% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ~44%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **332 → 358 → 471 → 588**; `cumulative` increment **332 → 633 → 1,055 → 1,593**. As fractions of the median: `new` 0.65 → 0.96 → 1.35 → 1.80; `cumulative` increment 0.65 → 0.72 → 0.86 → 1.02. Deaths, 90% `new` widths: **200 → 202 → 266 → 331**; as fractions of the median 0.70 → 0.97 → 1.36 → 1.81 (the lognormal-only parts being 0.64 → 0.89 → 1.26 → 1.70).

- **Cases are wider than last round at every horizon** (0.65 vs 0.59 at +1; 1.80 vs 1.69 at +4), because σ_L rose 0.050 → 0.070, σ_r 0.088 → 0.092 and σ_obs 0.090 → 0.095. That is the right response to moving the median *against* the weight of the backward estimators: when I claim a turn that the weekly totals do not yet show, the band must widen, not narrow.
- **+1 is the tightest** because most confirmations landing in the next nine days come from infections that have already occurred, and because the anchor week is fully published and reconciles on three channels. It is not tighter still because the bridge is **9 days** (two Saturdays and two Sundays), because the level itself is the contested quantity this round, and because post-mortem swabbing — 35% of confirmations — collapsed from 69 bodies on 11-17 to 8–11 on 11-18 and 11-20.
- **Deaths are relatively wider than cases at +1** (0.70 vs 0.65) because of the harmonisation point mass and the extra σ_CFR; strip the point mass out and the +1 death band is 0.64, essentially the same as cases.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.936 (21-day block step) against 1.018 (last Friday step) and WHO AFRO's narrative plateau. Four weeks of that disagreement is a factor of (1.018/0.936)⁴ = 1.41; my +4 `new` 90% band spans a factor of 750/162 = **4.63** once observation noise and the discrete-event bump are added.

## 8. Scoring the previous round

`forecasts/numbers/2026-11-17.csv` was issued from anchor **2026-11-14 (11,376 / 5,568)** with horizon +1 = **2026-11-22** over 8 days (11-15…11-22). **No horizon has fully resolved** — the series ends 2026-11-20, so **6 of the 8 days** of the +1 window are in. A partial score:

| target | prior median (8 d) | pro-rata ×6/8 | prior 50% band (×6/8) | prior 90% band (×6/8) | realised 6 of 8 days | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, 11-15→11-22 | **511** | 383.3 | 346.5–428.3 | 300.0–526.5 | **386** | **+0.7% — almost exactly on the median (≈55th percentile)** |
| DRC new deaths, 11-15→11-22 | **265** | 198.8 | 177.8–224.3 | 151.5–287.3 | **207** | **+4.2% — comfortably inside the central 50% band (≈63rd percentile)** |
| Marginal CFR call (0.5186 at +1) | — | — | — | — | 207/386 = **53.63%** | **1.8 points low — better than the 4.2 points of the round before, but still low** |
| Base weekly level (455) | — | — | — | — | realised trailing-7 **446**, trailing-14 rate **442** | **2.0–2.9% high** |
| Sustained weekly factor (0.9719) | — | — | — | — | Friday-week step 438 → 446 = **1.018**; six-week Friday fit **0.975** | **essentially right against the fit; too low against the single step** |
| Harmonisation point mass (+280 at p = 0.08) | — | — | — | — | step **did not recur**; no new conflict after 11-06; Ituri deaths 3,791 on the un-harmonised track | **correctly kept out of the median; probability cut again** |

**Verdict: the best-calibrated round of the whole series so far.** Both targets landed inside the central 50% band, cases within 1% of the median. The two corrections I made after the 11-10 miss — pulling the median back toward flat and restoring the marginal CFR to ≈0.515 — both worked, and the second was still slightly too timid (realised 53.6% against a forecast 51.9%).

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 central; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 central; 10-13 low ~17%; 10-20 cases near-exact, deaths low ~15–20%; 10-27 central; 11-03 high ~10% cases / ~17% deaths; 11-10 low ~4% cases / ~13% deaths; **11-17 near-exact (+0.7% cases, +4.2% deaths, on 6 of 8 days)**. Of sixteen scored rounds, seven low, five high, four central — still no systematic directional bias. The two recurrent failure modes remain **lagging a genuine regime change by one round** (11-03) and **over-reacting to a single week that looks like one** (11-10). This round sits squarely in the tension between them: I am calling a turn on two days of evidence, which is exactly the 11-10 failure mode — so I have hedged it with a 0.44 weight on plateau, a 0.18 weight on rebound, a level floor well above the two-day run rate, and the widest σ_L since mid-October.

**What I changed as a result.**
- **Re-based the frame on a Friday anchor.** The +1 bridging interval is **9 days** (11-21 … 11-29), not 8, and contains two Saturdays and two Sundays; all weekly decompositions in §5.2 and §5.4 are Friday-aligned this round.
- **Cut the base level 455 → 420** (a 5.8% haircut on the raw trailing-7 of 446), on the within-week gradient plus the positivity collapse, with an explicit floor well above the end-of-week daily fit (346).
- **Steepened the sustained weekly case factor 0.9719 → 0.9387** and the death factor 0.9644 → 0.9371.
- **Raised the marginal CFR 0.515 → ≈0.560**, the direct lesson of being 1.8 points low last round and 4.2 points low the round before, and the mechanical consequence of forecasting a falling case curve with a 35% post-mortem confirmation share. I replaced the flat "cases × CFR" route with a **structural post-mortem/treatment-centre decomposition** (§6.2) that makes the lag explicit, and then shaded the result down because the blended routes implied 57.5%, above every pooled window.
- **Widened σ_L (0.050 → 0.070), σ_r (0.088 → 0.092) and σ_obs (0.090 → 0.095)** — the opposite of last round's narrowing — because the median has departed from the consensus of the backward estimators and from WHO AFRO's stated reading.
- **Cut the harmonisation point mass** from p = 0.08 to **p = 0.05** after twenty-one clean reporting days and N°190's printed Ituri death total.
- **Refined the positivity rule rather than abandoning it.** Last round's corrected rule was: *when sample volume moves by more than ~15% week on week, positivity is a denominator effect.* This round volume moved +1.7%, so the rule does not fire, and within the week the lowest-positivity days carried the highest volumes. I now state the rule in full: **positivity is informative about transmission only when the denominator is stable or moving against the positivity signal, and only when the reported counts move the same way.** Both conditions hold this week; neither held last week.
- **Used the independent death cross-check** (WHO AFRO's −4.6% over 21 days, matching the series' −4.5%) to set deaths declining about 0.5 points/week more slowly than cases, rather than tying them to a single ratio.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov; consolidated totals absorbed every gap, so gaps shift timing not level. **The anchor week 11-14…11-20 has no gap at all**, and nor did the week before it.
- **11,762 / 5,775 belongs to reporting day 2026-11-20**, verified three ways (CSV row; metadata `github` latest values and the `insp_fallback` pointer to SitRep N°190; the N°190 narrative's 39 new cases and 23 new deaths against the 11-19 cumulative, with the printed CFR of 49.1% matching 5,775/11,762 = 49.099%).
- **The anchor week reconciles on all three channels on five of six days**; on 11-16 the narrative's 39 deaths exceeds the cumulative step of 37 by 2, and **the series governs**. Nothing in this round rests on an imputed day.
- **The 29 October Ituri death harmonisation is treated as rejected.** The series governs; 2026-10-30 remains 5,058, and Ituri's printed cumulative deaths at 11-20 are 3,791. The probability that the ≈+280 step returns is carried explicitly in §7.3 at 0.05, not in the median. The separate Ituri "493 deaths to be allocated" backlog, unchanged since 16 October, is a *within-province* allocation issue and is already inside the national total.
- **The +1 window is a 9-day bridge containing two Saturdays and two Sundays.** I scale the weekly rate by 9/7 and make no day-of-week adjustment, because the recent weekend days (56, 70, 65 on Sundays; 60, 42 on Saturdays) sit within ordinary daily scatter around weekly means of 63.7–65.1.
- **The two-day collapse of 11-19 and 11-20 is treated as a partial, not a complete, signal.** I credit it with a 5.8% cut to the level and a steeper rate, but I do not extrapolate the 41/day run rate. The alternative explanations I cannot exclude — post-batch depletion after 11-17, the collapse in Ituri post-mortem swabbing, the cryotube pre-stockout, only three of eight provinces reporting — are carried in scenario C (weight 0.18), in σ_obs and in the hi90 bumps.
- **Testing volume is treated as stable.** 591.7 → 602.0 samples/day week on week (+1.7%) means the positivity fall is not a denominator artefact this week. If volume falls sharply in the forecast window, reported counts will fall with it for reasons unrelated to transmission; that risk is in σ_obs.
- 2026-10-07 and 2026-10-08 remain blank in the series; their contribution is fully captured by the 10-09 cumulative, and they lie outside every window used to set the base level or the CFR.
- **The marginal-CFR level is a reported-series phenomenon**, driven by the degree of post-mortem ascertainment, the lag between confirmation and death, and the state of the care pipeline — not by an inference about true lethality. I forecast reported counts only.
- All eight provinces continue to be counted inside the national total as at the anchor; Nord-Ubangi, Bas-Uélé, Sud-Ubangi and Sud-Kivu together contribute ~0–2 per week.
- Positive re-samplings continue to be excluded from "new confirmed cases" (Ituri reported 78 re-samples on 15 November separately from its 100 new samples tested).
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The campaigns in the repository are frontline-provider and compassionate programmes: North Kivu cumulative 3,352 vaccinated on 15 November (3,235 frontline providers, 117 contacts) → 3,901 on 17 November → 4,370 on 18 November (4,027 providers, 343 contacts) → 458 further doses on 19 November, across 5–7 reporting health zones; Ituri reported a **pre-stock-out alert on vaccines** with only ten people vaccinated on 17 November. Against a national curve running at ~440 confirmed cases a week in a population of millions, a few thousand vaccinated providers and a few hundred contacts cannot shift reported counts by 2026-12-20 on population-level arithmetic alone. I record this as a **null effect within the window** — not as an assumption that such interventions are absent or ineffective, only that the evidence does not support a measurable effect on reported counts at these horizons. I take only the head-counts and the fact that programmes exist; no design, protocol or clinical detail.
- **Non-pharmaceutical effects are supported, mixed in sign, and already embedded in the observed data.** Working downward: contact-follow-up coverage at 81–85%; the health-zone footprint static with no new zone and 48 of 68 zones reporting cases against 51 of 67; the largest 21-day zone decreases in Bunia, Rwampara, Katwa and Butembo; recoveries up to 26.2/day; free-of-charge care launched in Katwa; 96% screening at ~320,000 traveller passages. Working upward: North Kivu bed occupancy 35% → 83% with confirmed inpatients 116 → 139 and 243–279 patients outside the standardised network; Nord-Ubangi at 160% occupancy; provider strikes at Tchomia and in Bas-Uélé; Ituri's burial realisation at 64–68% with swabbing down to 8–11 bodies a day; a cryotube pre-stockout; Mongbwalu and Kilo re-igniting. I do not credit or debit any of these a second time on top of the observed data; together they are why my median is a *moderate* decline rather than either the plateau WHO AFRO describes or the −50%/week the last two days would imply.
- The medevacked cases in Europe and the Kenyan and Nigerian importations stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **Whether 11-19 and 11-20 are a turn or an artefact.** This is the whole forecast, and two days is thin. The supporting evidence (record sample volume, 5.7% and 6.2% positivity, Ituri down 18%, the zone count contracting) is real; the competing explanation (the 11-17 batch of 109 depleted the following days; post-mortem swabbing collapsed) is equally real and cannot be separated with repository data. I assign 0.38 to a genuine turn, 0.44 to a near-plateau and 0.18 to a rebound; those weights are a judgement, and σ_r = 0.092 is sized to say so. If 2026-11-29 prints materially above ~65 cases/day I will have been too low; below ~43/day, too high.
- **The 11-17 spike.** 109 cases with 71 in North Kivu, on 668 samples at 16.3% positivity, between a 72 and a 67. I treat it as a batch and down-weight North Kivu's week from 220 to a base of 185, but I cannot verify it. If 220 is real, my North Kivu base is 16% low.
- **North Kivu's hospitalisation surge.** Occupancy 35% → 83% in five days with confirmed inpatients 116 → 139 is the strongest *upward* leading indicator in the repository, and it points the opposite way to the province's falling confirmations. I cannot reconcile the two; the tension is carried in scenario C and in the hi90 bump.
- **The marginal CFR.** I forecast 56.0% when the pooled windows read 51.5–54.5% and the trailing-7 reads 54.5%. The structural argument (lag + a 35% post-mortem share + a falling case curve) supports a rise; its *size* is a guess, and σ_CFR of 0.062–0.092 is what I can defend.
- **Ituri's trajectory.** Weekly 266 → 256 → 233 → 202 → 244 → 198. The five-step geometric is 0.9427/week, the latest step is 0.82, the step before was 1.21. I carry 0.95–0.92 and can defend neither extreme.
- **Haut-Uélé.** 24 → 30 → 37 → 21 after Watsa ignited on 11 November with nine cases over three weeks. I carry 21 → 18; that is a guess, and the one most plausibly wrong on the upside.
- **Tshopo.** 14, 4, 15, 2, 11, 7 over six weeks, with a burial pillar that fails on several days. I carry 5–6/week; that is a guess within a factor of two.
- **Whether the Ituri death harmonisation returns.** Still the largest single discrete risk, now much reduced. I chose p = 0.05 over four weeks and a size of 280. I can defend the order of magnitude and not the number.
- **The 2-death discrepancy on 11-16.** N°186 prints 39 new deaths against a cumulative step of 37. I use the series. If the narrative is right, the anchor week's death total is 245, not 243, and my death base is 0.8% low.
- **The isolation column.** 1,681 repeated on 11-14 and 11-15, 1,743 repeated on 11-16 and 11-17, then 2,079 and 2,036 — carry-forward mixed with a doubling since 11-07. I use it only as corroboration of higher suspect throughput and forecast nothing from it.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With 35.0% of confirmations arriving post-mortem, contact follow-up at 81–85% against a 95% threshold, post-mortem swabbing failing on many days in Ituri and Tshopo, and a large minority of North Kivu's patients cared for outside the treatment network, reported counts remain a lower bound on infections, and the reported CFR (49.10% cumulative; 64.06% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 9-day bridging interval** 2026-11-21 … 2026-11-29 (`days_from_anchor` = 9); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 16 / 23 / 30).
- Cumulative quantiles ≥ anchor (11,762 cases, 5,775 deaths) at every quantile and horizon — the minima are 12,151 and 5,988 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 12,151 ≤ 12,420 ≤ 12,631 ≤ 12,792; cases median 12,272 ≤ 12,646 ≤ 12,996 ≤ 13,322; cases hi90 12,483 ≤ 13,053 ≤ 13,686 ≤ 14,385; deaths lo90 5,988 ≤ 6,135 ≤ 6,250 ≤ 6,339; deaths median 6,061 ≤ 6,270 ≤ 6,466 ≤ 6,649; deaths hi90 6,188 ≤ 6,512 ≤ 6,846 ≤ 7,216).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 11,762+389 = 12,151 … 11,762+721 = 12,483; deaths 5,775+213 = 5,988 … 5,775+413 = 6,188.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly; `country` = DRC on every row; `forecast_date` = 2026-11-24 and `anchor_date` = 2026-11-20 on every row.
- No file from a previous round was overwritten: `forecasts/numbers/2026-11-24.csv` and `reasoning/2026-11-24_numbers-forecast.md` are new paths.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited in §1. All arithmetic in §3–§7 was done by hand and is shown.
