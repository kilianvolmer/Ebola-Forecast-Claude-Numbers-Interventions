# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-11-17 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-11-17T00:00Z — only material already committed in this repository at that moment
**Output CSV:** `forecasts/numbers/2026-11-17.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — the turn I called last round did not consolidate; the reported case curve has gone flat, and the one-week death dip has reversed.** Weekly confirmed cases moved 453 → **456** (+0.7%) in the Saturday week ending 2026-11-14, while weekly confirmed deaths rebounded 220 → **245** (+11.4%). The flat case count came on a **29% testing scale-up** (457.7 → 591.7 samples/day) with positivity down 3.1 points (14.1% → 11.0%) — so the positivity signal that persuaded me last round to move off plateau did *not* translate into falling reported counts. I therefore pull the median back from a ≈−5%/week decline to a **gentle ≈−2.8%/week drift**, re-level from 460 to **455/week**, and — critically — **restore the marginal CFR to ≈51.5%** from last round's 0.495, because the 48.6% week was a dip, not a regime change. Uncertainty narrows modestly (σ_r 0.095 → 0.088, σ_L 0.060 → 0.050) because every reporting day of the anchor week is published and reconciles exactly, and the rate estimators now span 0.951–1.021 instead of 0.901–1.032. The Ituri death-harmonisation point mass is cut again, 0.12 → **0.08**, after fifteen clean reporting days.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-11-14** (last row `DRC,2026-11-14,11376,5568,3083,,,1681,`). **Every day 11-08 … 11-14 has a row** — no gap this week, unlike 2026-11-02 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds all four live columns with `latest_date: 2026-11-14` (cases **11,376**, deaths **5,568**, recovered 3,083, isolation 1,681); the `insp_fallback` block names **SitRep N°184** (`insp.cd/sitrep-n184-mve-bdbv-14-11-2026/`) for 2026-11-14. `github_parser_conflicts` records **no new conflict after 2026-11-06**; the 2026-10-30 entry still shows github 5,058 retained over parser 5,372 (the withdrawn Ituri harmonisation) |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP daily reports for reporting days **2026-11-08, 11-09, 11-10, 11-11, 11-12, 11-13, 11-14** (screened 11-11 … 11-16), a **WHO AFRO** file dated 2026-11-07 (screened 11-11) and **Africa CDC** sitreps dated 2026-11-03 and 2026-11-04 (screened 11-11) |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1178) with the day-by-day INSP narrative for SitReps **N°178–N°184**, each day's provincial case split and community/intra-CTE death split, and the national cumulative at 11-14; **WHO AFRO external situation report 25, data as of 7 November 2026** (ll. 1178, 2351, 7035 and health-zone records); Ituri (l. 2351), North Kivu (l. 7035) and health-zone records Mongbwalu (3139), Rwampara (4062), Bunia (5020), Nyankunde (5882), Katwa (8601), Nizi (10015), Oicha (11805), Butembo (7773) |
| `data/npi-summaries/npi_summary.json` | **Daily national laboratory volume and positivity for 8, 9, 12, 13 and 14 November (l. 4361)**; daily alerts (l. 1028); national contact follow-up day by day 7–14 November (l. 2270); safe-and-dignified burials (ll. 3338, 16496, 22214, 23600); points-of-entry screening (l. 8901) |
| `data/context-summaries/context_summary.json` | **Laboratory volume and positivity for 10 and 11 November (l. 39938: 72/603 and 83/647)**; reporting incompleteness in mid-November (l. 34443); laboratory constraints at Yakoma and Kisangani (ll. 9180, 33944); Ituri laboratory decentralisation (l. 40570); North Kivu bed occupancy and out-of-network care (ll. 14831, 30053, 43233); the Ituri "to be allocated" death backlog (l. 16285); treatment-centre strikes at Kasenyi and Tchomia (l. 43429) |
| `data/pharma-summaries/pharma_summary.json` | ERVEBO campaign head-counts only: North Kivu 2,599 (8 Nov) → 2,795 (12 Nov) → **3,061 (13 Nov)**; Ituri 3,346 (9 Nov); Bas-Uélé 2,099 → 2,211 (ll. 8022, 8610). Head-counts and the bare fact that programmes continue — nothing else |
| `forecasts/numbers/2026-11-10.csv`, `reasoning/2026-11-10_numbers-forecast.md` | My previous round, used as a prior and scored in §8. **No `prior_forecasts/` mount this session**; the prior is in-repo |

Latest authoritative report in repo: **INSP SitRep N°184, reporting day 2026-11-14**. Latest independent cross-check: **WHO AFRO external situation report 25** (data as of 7 November 2026).

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples analysed and the resulting positivity percentages, alert and contact-follow-up head-counts and coverage rates, bed occupancy and patient counts, burial counts, vaccination head-counts — together with the high-level statement that no pharmaceutical intervention is operating at a scale capable of bending the national curve inside the window. Where `pharma_summary.json` mixes campaign head-counts with research-programme material, I took only the head-counts and the bare fact that programmes are ongoing. Where `npi_summary.json` and `context_summary.json` mention laboratories or clinical care, I took only the aggregate throughput, positivity and occupancy numbers and the fact that capacity was constrained. I did not retrieve, restate, transform or reconstruct any laboratory, sampling, diagnostic, pathogen-handling, clinical-treatment, dosing or study-design detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate and ignored the rest.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-October = 31+28+31+30+31+30+31+31+30+31 = **304**; to end-November = **334**.
- 2026-11-14 → day-of-year 304+14 = 318; (318−1) mod 7 = 317 mod 7; 7×45 = 315, so 317−315 = **2**; Thu+2 = **Saturday** ✓ (the anchor is again a Saturday).
- 2026-11-17 → day 321; 320 − 315 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).
- 2026-11-22 → day 326; 325 − 322 = 3 → **Sunday** ✓. 11-29 → day 333; 332 − 329 = 3 → Sunday ✓. 12-06 → day 340; 339 − 336 = 3 → Sunday ✓. 12-13 → day 347; 346 − 343 = 3 → **Sunday** ✓.

The first four Sundays strictly after 2026-11-17 are therefore **11-22, 11-29, 12-06, 12-13**.

**Anchor.** `anchor_date` = **2026-11-14** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **11,376 confirmed cases** and **5,568 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-11-14,11376,5568,3083,,,1681,`; the metadata `github` blocks (`latest_date 2026-11-14`, `latest_value` 11376 / 5568 / 3083 / 1681) plus the `insp_fallback` pointer to SitRep N°184; and the N°184 narrative in `spread_summary.json` l. 1178 — *"INSP's situation report N°184 for the reporting day of 14 November 2026 records 60 new confirmed cases and 36 confirmed deaths — 14 community deaths confirmed by post-mortem swab and 22 deaths in treatment centres — notified in four of the eight affected provinces: Ituri (28), Nord-Kivu (25), Haut-Uele (2) and Tshopo (5) … Cumulative national totals reach 11 376 confirmed cases and 5 568 confirmed deaths (case fatality 48.9%)."* Reported cumulative CFR 5,568/11,376 = **48.945%**, matching INSP's printed 48.9% ✓.

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-11-22 | **8** | 11-15 … 11-22 inclusive — a **bridging interval one day longer than a week** |
| +2 | 2026-11-29 | 15 | the 7 days 11-23 … 11-29 |
| +3 | 2026-12-06 | 22 | the 7 days 11-30 … 12-06 |
| +4 | 2026-12-13 | 29 | the 7 days 12-07 … 12-13 |

`cumulative` = the reported cumulative count on `horizon_date`.

**Consequence of the Saturday anchor.** The +1 window is 8 days: Sunday 11-15, the full Mon–Sat week, and Sunday 11-22 — i.e. it contains **two Sundays**. As in the last five rounds I apply **no day-of-week adjustment**: the two most recent Sundays printed 65 (11-01) and 70 (11-08) against weekly means of 64.7 and 65.1, so Sunday is now almost exactly an average day and an explicit weekday weight would add noise, not information. I take a day-of-week-balanced base, scale by 8/7, and absorb the extra day into σ_L.

## 3. Pipeline closure — a complete week, reconciling exactly three ways

The INSP narrative in `spread_summary.json` l. 1178 gives national new confirmed cases and deaths for **every** reporting day 11-08 → 11-14. Combined with the CSV cumulatives and the laboratory positives:

| day | SitRep | new cases (narrative, provincial split) | cum. cases (CSV) | implied daily | lab positives | new deaths (community + CTE) | cum. deaths (CSV) | implied daily |
|---|---|---|---|---|---|---|---|---|
| 11-07 (Sat) | N°177 | 41 | 10,920 | — | 41 | 21 (12+9) | 5,323 | — |
| 11-08 (Sun) | N°178 | 70 (Ituri 40, NK 23, HU 5, Tshopo 2) | 10,990 | **70** ✓ | 70 ✓ | 31 (22+9) | 5,354 | **31** ✓ |
| 11-09 (Mon) | N°179 | 52 (Ituri 30, NK 17, HU 5) | 11,042 | **52** ✓ | 52 ✓ | 33 (19+14) | 5,387 | **33** ✓ |
| 11-10 (Tue) | N°180 | 72 (Ituri 44, NK 24, HU 3, N-Ubangi 1) | 11,114 | **72** ✓ | 72 ✓ | 46 (30+16) | 5,433 | **46** ✓ |
| 11-11 (Wed) | N°181 | 83 (Ituri 37, NK 41, HU 5) | 11,197 | **83** ✓ | 83 ✓ | 38 (28+10) | 5,471 | **38** ✓ |
| 11-12 (Thu) | N°182 | 57 (Ituri 25, NK 26, HU 4, Tshopo 2) | 11,254 | **57** ✓ | 57 ✓ | 34 (19+15) | 5,505 | **34** ✓ |
| 11-13 (Fri) | N°183 | 62 (Ituri 40, NK 7, HU 13, Tshopo 2) | 11,316 | **62** ✓ | 62 ✓ | 27 (14+13) | 5,532 | **27** ✓ |
| 11-14 (Sat) | N°184 | 60 (Ituri 28, NK 25, HU 2, Tshopo 5) | 11,376 | **60** ✓ | 60 ✓ | 36 (14+22) | 5,568 | **36** ✓ |

Checks, all by hand:
- **Provincial splits sum to the national figure every day:** 40+23+5+2 = 70; 30+17+5 = 52; 44+24+3+1 = 72; 37+41+5 = 83; 25+26+4+2 = 57; 40+7+13+2 = 62; 28+25+2+5 = 60 ✓.
- **Seven-day case total (series):** 11,376 − 10,920 = **456**. Narrative sum: 70+52 = 122; +72 = 194; +83 = 277; +57 = 334; +62 = 396; +60 = **456** ✓.
- **Seven-day death total (series):** 5,568 − 5,323 = **245**. Narrative sum: 31+33 = 64; +46 = 110; +38 = 148; +34 = 182; +27 = 209; +36 = **245** ✓.
- **Laboratory cross-check.** The daily positives in `npi_summary.json` l. 4361 (70, 52, 57, 62, 60 for 11-08, 11-09, 11-12, 11-13, 11-14) and in `context_summary.json` l. 39938 (72 of 603 on 11-10; 83 of 647 on 11-11) equal the daily new confirmed cases exactly on **all seven days**; 70+52+72+83+57+62+60 = **456** ✓.
- **This is the cleanest reporting week since mid-October**: no missing day, no series/narrative offset, no conflict in `github_parser_conflicts` after 11-06. That is the main reason σ_L comes down this round.
- **Independent cross-check.** WHO AFRO external situation report 25 (data as of 7 November 2026) gives cumulative national totals of **10 920 confirmed cases including 5 323 confirmed deaths** — exactly the series' 11-07 values ✓ — and reports that *"nationally 1 472 confirmed cases were reported in that period [18 October – 7 November] against 1 388 in the preceding 21 days (+5.5%)"*. The series' own 21-day totals are 10,920 − 9,455 = **1,465** and 9,455 − 8,067 = **1,388** — the denominator matches exactly and the numerator differs by 7 (0.5%). Converting the series version: 1,465/1,388 = 1.055476; ln = 0.053994; /3 = 0.017998 → **1.0182/week**. This window ends at the anchor−7, so it does contain the flat week only partially; it is the main evidence for scenario C in §5.5.

## 4. Reporting artefacts identified and how they were handled

**4.1 A 29% testing scale-up — the dominant artefact this round.** National samples analysed and positives (`npi_summary.json` l. 4361 and `context_summary.json` l. 39938):

| day | samples | positives | positivity |
|---|---|---|---|
| 11-08 | 614 | 70 | 11.4% |
| 11-09 | 557 | 52 | 9.3% |
| 11-10 | 603 | 72 | 11.9% |
| 11-11 | 647 | 83 | 12.8% |
| 11-12 | 602 | 57 | 9.5% |
| 11-13 | 485 | 62 | 12.8% |
| 11-14 | 634 | 60 | 9.5% |

Seven-day totals by hand: samples 614+557 = 1,171; +603 = 1,774; +647 = 2,421; +602 = 3,023; +485 = 3,508; +634 = **4,142** → **591.7 samples/day**. Positives 70+52 = 122; +72 = 194; +83 = 277; +57 = 334; +62 = 396; +60 = **456** → 65.1/day; 456/4,142 = **11.01% positivity**.

Consecutive comparison blocks (earlier figures re-checked against `npi_summary.json`):
- **10-19…10-24:** 3,063 samples, 422 positives → 13.78%, **510.5/day**
- **10-25…10-31:** 3,114 samples, 500 positives → **16.06%**, **444.9/day**
- **11-01…11-07** (11-02 imputed at the week's mean volume): ≈3,204 samples, 453 positives → **≈14.1%**, **≈457.7/day**
- **11-08…11-14:** 4,142 samples, 456 positives → **11.0%**, **591.7/day**

**This is the decisive new evidence, and it cuts against last round's reading.** Throughput rose 29.3% (457.7 → 591.7/day) while positivity fell 3.1 points — yet reported confirmed cases were **flat** (453 → 456). Last round I promoted positivity to the primary trend discriminator and credited a −9.9% week to falling transmission because positivity fell on rising volume. That rule over-predicted: on 29% more tests the reported count did not fall at all. The honest reading now is that **the positivity fall this week is largely a denominator effect** — testing is expanding into a broader, lower-yield suspect pool (Ituri's 15 laboratories all functional, three further proximity laboratories planned for Fataki, Bambu-mine and Mangala, Piccolo equipment delivered to Isiro and Wamba, combined reported capacity above 5,000 samples/day; `context_summary.json` l. 40570) — and that **reported counts, which are what I forecast, are flat**. I therefore use positivity only as a mild downward tilt on the *underlying* rate, not as a reason to move the median sharply. Counterweight: capacity is still impaired at the periphery — the Yakoma laboratory (Nord-Ubangi) is non-operational with 51 samples pending and no sample taken in the province on 11-14, Kisangani has an Ebola-buffer-reagent stock-out, Bas-Uélé sent no sample to Isiro on 11-14, and 118 of North Kivu's 250 samples of 11-14 were still processing (`context_summary.json` ll. 9180, 33944, 34443). Those provinces together contribute under 4% of the week's cases, but the pending samples are a small upside carry-over into the +1 window.

**4.2 National totals cover only the laboratories and provinces that transmitted.** `context_summary.json` l. 34443: *"INSP's alert table covered seven of the eight affected provinces on 13 November 2026 but only six on 14 November 2026, the national sample totals of 485 and 634 covering only the laboratories that transmitted their data."* This is a chronic feature of the series, not new, and it is carried in σ_obs rather than in the median.

**4.3 The withdrawn Ituri harmonisation is now fifteen reporting days old and has not returned.** The 29 October exercise (97% of Ituri's health zones; printed Ituri death step 3,436 → 3,750) was reversed within 24 hours; the consolidated feed resolved 2026-10-30 to **5,058** (github retained over parser 5,372) and both the national and the Ituri provincial series have run fifteen further days cleanly on the un-harmonised track — Ituri's derived cumulative deaths are 3,594 (11-07) + 121 (this week's Ituri deaths, §5.4) = **3,715**, nowhere near the ≈3,995 the harmonised track would imply. The zone-level tables in `spread_summary.json` still carry the harmonisation note, and `context_summary.json` l. 16285 records that Ituri's health-zone table of 12 November *"again carries 493 confirmed deaths as 'to be allocated'… the same figure as on 16 October"* — a zone-allocation backlog that does **not** affect the national total. **I cut the probability of a ≈+280 death step inside the window from 0.12 to 0.08** (§7.3), keeping it non-zero because such reconciliations have recurred repeatedly in this outbreak (June DHIS2; 22 July provincial databases; the August North Kivu and Haut-Uélé death harmonisations).

**4.4 Isolation column jumped and is not a case signal.** `national_suspected_cases_in_isolation` moved 1,010 (11-07) → 966, 651, 981, **1,676**, 1,538, 1,055, **1,681**. A 60% step with 651 and 1,681 inside one week is a coverage/definition artefact, consistent with the testing scale-up pulling many more suspects into isolation. I use it only as corroboration that suspect throughput rose; I do not read it as a transmission signal.

**4.5 Alerts and contact workload are flat-to-easing.** Alerts (`npi_summary.json` l. 1028): 4,157 (11-10, seven provinces), 4,429 (11-11, six), 2,390 (11-12, six), 4,384 (11-13, seven), 4,108 (11-14, six) — against 3,898–4,176 the previous week. Contact follow-up (l. 2270): 38,453 of whom 30,444 seen (79%) on 11-08; 33,900/27,012 (79%) on 11-09; 36,863/31,528 (85%) on 11-10; 38,645/31,255 (80%) on 11-11; 36,990/30,557 (82%) on 11-12; 33,828/28,356 (83%) on 11-13; **25,864/21,492 (83%) on 11-14**. Week totals: pool 38,453+33,900 = 72,353; +36,863 = 109,216; +38,645 = 147,861; +36,990 = 184,851; +33,828 = 218,679; +25,864 = **244,543** → 34,935/day; seen 30,444+27,012 = 57,456; +31,528 = 88,984; +31,255 = 120,239; +30,557 = 150,796; +28,356 = 179,152; +21,492 = **200,644** → **82.0% coverage**. Against the previous week's six reported days (pool mean ≈34,243/day, coverage ranging 69.8–84.0%, mean ≈79.7%), the pool is flat (+2%) and coverage has **improved** about two points. The sharp drop in the pool on 11-14 (25,864) is the single most encouraging lagging indicator in the week; one day is not a trend.

**4.6 Geographic footprint — one new health zone.** **Watsa (Haut-Uélé)** was newly affected on 11 November, taking the national count to **68 of 178 health zones (38.2%)** across the same eight provinces, and health areas from 247 to **248 of 3,104 (8.0%)**; no further zone was added on 11-12, 11-13 or 11-14. WHO AFRO SR25 (data as of 7 November) reports 67 zones and 247 health areas with no new zone in its period, and that **51 of the 67 affected zones** reported at least one new confirmed case during 18 October – 7 November (25 in Ituri, 15 in Nord-Kivu, 5 in Haut-Uélé, 4 in Tshopo, 2 in Nord-Ubangi) while 16 reported none.

**4.7 Care-pipeline pressure easing in North Kivu, strikes persisting in Ituri.** North Kivu treatment-centre occupancy fell from 41% (277 of 434 beds, 13 Nov) to **35% (153 of 434, 14 Nov)**, with 482 patients hospitalised (116 confirmed, 366 suspected) — *"the saturation of early November has receded"* (`context_summary.json` ll. 14831, 43233) — but 31–41% of the province's patients are still cared for outside the standardised treatment network (l. 30053). In Ituri, provider strikes at the Kasenyi treatment centre and at Tchomia continued through 10–13 November (l. 43429). Recoveries moved 2,940 → 3,083 over the seven days = **20.4/day**, up from 16.6/day.

**4.8 Ascertainment tilt rose slightly.** Community post-mortem confirmations over the seven days: 22+19+30+28+19+14+14 = **146 of 456 = 32.0%**, against 117 of 379 = 30.9% the week before. Intra-CTE deaths 9+14+16+10+15+13+22 = **99 over 7 days = 14.1/day**, up from 10.8/day. Confirmations among the living (456 − 146)/7 = **44.3/day**, up from 43.7/day. So the retreat of the death-biased tilt that I extrapolated last round **stalled**, which is the mechanism behind the CFR re-levelling in §6.

## 5. Case dynamics (arithmetic)

### 5.1 Trailing-7 totals

Trailing seven-day confirmed cases, cum(d) − cum(d−7), for every day where both end-points are published (11-09 is skipped because 11-02 has no row):

| ending | value | | ending | value |
|---|---|---|---|---|
| 11-07 | 10,920 − 10,467 = **453** | | 11-11 | 11,197 − 10,741 = **456** |
| 11-08 | 10,990 − 10,532 = **458** | | 11-12 | 11,254 − 10,803 = **451** |
| 11-10 | 11,114 − 10,668 = **446** | | 11-13 | 11,316 − 10,878 = **438** |
| | | | 11-14 | 11,376 − 10,920 = **456** |

Mean of the six values after the anchor week opened (458, 446, 456, 451, 438, 456): 458+446 = 904; +456 = 1,360; +451 = 1,811; +438 = 2,249; +456 = **2,705**; /6 = **450.8**. The band is **438–458** — the tightest week-long run of trailing-7s in the series since mid-September. The curve is **flat**, not falling.

Daily counts, 11-08 → 11-14: 70, 52, 72, 83, 57, 62, 60. Mean of the last 7 = 456/7 = **65.14/day**; last 14 = 909/14 = **64.93/day**; last 21 = 1,412/21 = **67.24/day**; last 28 = 1,921/28 = **68.61/day**.

### 5.2 Saturday-aligned weekly totals (the anchor is a Saturday)

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 09-26 | 8,067 | 395 | — |
| 10-03 | 8,544 | 477 | 1.208 |
| 10-10 | 8,978 | 434 | 0.910 |
| 10-17 | 9,455 | 477 | 1.099 |
| 10-24 | 9,964 | 509 | 1.067 |
| 10-31 | 10,467 | 503 | 0.988 |
| 11-07 | 10,920 | 453 | 0.901 |
| 11-14 | **11,376** | **456** | **1.007** |

Three weeks of 503, 453, 456. The −9.9% week of 11-07 was followed by a flat week, exactly as the −9.0% week of 10-10 was followed by +9.9%. **That is now twice in six weeks that an apparent turn has failed to consolidate**, and it is the single most important fact driving this round's median.

### 5.3 Top-down rate estimators (all by hand)

**Log-linear fit to the six most recent Saturday weeks** (434, 477, 509, 503, 453, 456; x = 0…5). ln: 6.073045, 6.167517, 6.232448, 6.220590, 6.115892, 6.122493 (ln 456 = ln 453 + ln(1.0066225) = 6.115892 + 0.006601 = 6.122493). Sum = 36.931985, mean **6.155331**. x̄ = 2.5, Sxx = 2(6.25+2.25+0.25) = **17.5**.
Deviations: −0.082286, +0.012186, +0.077117, +0.065259, −0.039439, −0.032838 (sum ≈ 0 ✓).
Sxy = (−2.5)(−0.082286) + (−1.5)(0.012186) + (−0.5)(0.077117) + (0.5)(0.065259) + (1.5)(−0.039439) + (2.5)(−0.032838) = 0.205715 − 0.018279 − 0.038559 + 0.032630 − 0.059159 − 0.082095 = **0.040253**.
slope = 0.040253/17.5 = 0.0023002 → **r = e^0.0023002 = 1.0023/week**; intercept = 6.155331 − 2.5(0.0023002) = 6.149580; fitted level at x = 5 = e^(6.149580 + 0.011501) = e^6.161081 = **473.9**.
Residuals: −0.076535, +0.015637, +0.078268, +0.064109, −0.042889, −0.038588 (sum ≈ 0 ✓); Σ² = 0.005858+0.000244+0.006126+0.004110+0.001839+0.001489 = **0.019666** on 4 df → s = **0.0701** in logs (up from 0.0663 — the window now contains both the 11-07 dip and the 11-14 rebound).

**Saturday-week geometric means.** 395 → 456 over 7 steps: ln(1.154430) = 0.143602, /7 = 0.020515 → **1.0207/week**. 477 (10-03) → 456 over 6 steps: ln(0.955975) = −0.045012, /6 = −0.007502 → **0.9925**. 477 (10-17) → 456 over 4 steps: /4 = −0.011253 → **0.9888**. 509 → 456 over 3 steps: ln(0.895874) = −0.109958, /3 = −0.036653 → **0.9640**. 503 → 456 over 2 steps: ln(0.906561) = −0.098100, /2 = −0.049050 → **0.9521**. 453 → 456 over 1 step: **1.0066**.

**Day-of-week-balanced 14-day blocks** (each weekday exactly twice), as weekly rates: 986/2 = 493.0 (to 10-24); 1,012/2 = 506.0 (10-31); 956/2 = 478.0 (11-07); 909/2 = **454.5 (11-14)**. Last step 454.5/478.0 = **0.9508/week**; over 2 steps from 506.0: ln(454.5/506.0) = ln(0.898221) = −0.107342, /2 = −0.053671 → **0.9478**.

**21-day blocks**, weekly rates: 1,489/3 = 496.3 (to 10-31), 1,465/3 = 488.3 (11-07), 1,412/3 = **470.7 (11-14)**. Last step 470.7/488.3 = **0.9638/week**.

**28-day blocks**: 1,942/4 = 485.5 (to 11-07), 1,921/4 = **480.25 (11-14)**; step 480.25/485.5 = **0.9892/week**.

**Independent estimate.** WHO AFRO SR25: +5.5% over the 21 days to 7 November (series version 1,465/1,388 = +5.5%) → **1.0182/week**.

The estimators now span **r ≈ 0.951 to 1.021** — a 7.4% range against last round's 14.5%. The split by window persists but is much milder: windows ending at the anchor and short enough to exclude most of October sit at 0.951–0.964, while longer windows sit at 0.989–1.021. **Read together they say the curve is roughly flat with a slow downward drift as October's higher weeks roll out of the comparison** — not a turning point, and not renewed growth.

### 5.4 Provincial decomposition — the national flat line hides two offsetting moves

Provincial seven-day totals to 11-14, summed by hand from the daily narratives (§3):
- **Ituri** 40+30+44+37+25+40+28 = 40+30 = 70; +44 = 114; +37 = 151; +25 = 176; +40 = 216; +28 = **244**
- **North Kivu** 23+17+24+41+26+7+25 = 23+17 = 40; +24 = 64; +41 = 105; +26 = 131; +7 = 138; +25 = **163**
- **Haut-Uélé** 5+5+3+5+4+13+2 = **37**
- **Tshopo** 2+0+0+0+2+2+5 = **11**
- **Nord-Ubangi** 1 (11-10) = **1**
Check: 244 + 163 + 37 + 11 + 1 = **456** = the series' weekly total ✓ exactly.

| province | 7 d to 10-31 | 7 d to 11-07 | 7 d to 11-14 | weekly ratio | derived cumulative at 11-14 |
|---|---|---|---|---|---|
| Ituri | 233 | 202 | **244** | **1.208** | 7,614 + 244 = **7,858** |
| North Kivu | 228 | 218 | **163** | **0.748** | 2,697 + 163 = **2,860** |
| Haut-Uélé | 24 | 30 | **37** | 1.233 | — |
| Tshopo | 15 | 2 | **11** | 5.5 | — |
| Nord-Ubangi | 0 | 1 | **1** | 1.0 | — |
| **total** | **503** | **453** | **456** | **1.007** | 11,376 / 5,568 |

Consistency check on the derived provincial cumulatives: 7,858/11,376 = **69.07%**, and `spread_summary.json` l. 1178 prints *"Ituri remains the epicentre with 69.1% of cumulative confirmed cases"* at the end of the run ✓. 2,860/11,376 = 25.14%, against WHO AFRO SR25's 24.7% at 11-07 (2,697/10,920 = 24.70% ✓) — i.e. North Kivu's cumulative share is still rising even though its weekly count fell.

- **Ituri reversed its three-week decline** (266 → 256 → 233 → 202 → **244**, +20.8%). Over five weeks it is 266 → 244, i.e. (244/266)^(1/4) = e^(ln(0.917293)/4) = e^(−0.086326/4) = e^−0.021582 = **0.9787/week** — a slow, noisy easing, not a fall. Its 11-07 week of 202 now looks like the outlier.
- **North Kivu fell hard** (218 → 163, −25.2%), but the week contains an anomalous Friday: daily 23, 17, 24, 41, 26, **7**, 25. A single 7-case day between a 26 and a 25 is almost certainly a partial-reporting day, so I treat the "true" North Kivu week as ≈180 and do **not** extrapolate 0.748. Its own weekly history (121, 173, 187, 153, 173, 207, 228, 218, 163) swings ±25% routinely, and WHO AFRO SR25 still describes the epicentre as *continuing to shift towards Nord-Kivu* (24.7% of cumulative cases, provincial CFR 54%) — while simultaneously recording the country's largest 21-day decreases in Katwa (84 → 45) and Butembo (55 → 38).
- **Haut-Uélé keeps growing** (24 → 30 → 37) and added the week's only new health zone, Watsa.
- **Tshopo rebounded** 2 → 11, consistent with its oscillating history (14, 4, 15, 2, 11) and with its burial pillar failing almost completely (no body swabbed on several days; `npi_summary.json` l. 22214), which makes its count erratic rather than trended.
- **The remaining periphery is ~1/week.**

### 5.5 Forward build and chosen central path

**Base level L.** Candidates at the anchor: trailing-7 = 456; trailing-14 weekly rate = 454.5; trailing-21 = 470.7; trailing-28 = 480.25; mean of the six published trailing-7s = 450.8; six-week Saturday log-linear fitted = 473.9.

The trailing-14 (454.5) is the day-of-week-balanced estimator and is centred ~3.5 days before the anchor; at a near-flat r it needs essentially no centring correction (454.5 × 0.972^0.5 = 454.5 × 0.98590 = 448.1). The trailing-7 (456) is centred ~3 days before the anchor: 456 × 0.972^(3/7) = 456 × e^(−0.028402 × 0.428571) = 456 × e^−0.012172 = 456 × 0.987902 = 450.5. The six-week fit (474) is pulled up by October.

I carry **L = 455/week (65.0/day)** — essentially the level of the last two weeks, between the raw trailing-7 (456) and the centring-corrected trailing-14 (448), well below the fitted 474. The spread between the level estimators is now **1.2%** (450.8–456 on the short windows) against 6.6% last round, which is why σ_L falls.

**Scenario mixture (top-down).** Three coherent stories about the *sustained* weekly factor from L = 455:

| scenario | weight | r path | W1, W2, W3, W4 |
|---|---|---|---|
| A. Slow decline resumes (positivity 14.1% → 11.0% on 29% more tests; 14-day block step 0.951 and 21-day 0.964; North Kivu's week down 25% and its bed occupancy down to 35%; WHO AFRO's largest 21-day zone decreases are in Katwa, Butembo, Bunia and Rwampara; contact coverage up two points and the contact pool collapsing to 25,864 on 11-14; footprint adding one zone in ten days) | **0.40** | 0.95, 0.94, 0.93, 0.92 | 432, 406, 378, 348 |
| B. Plateau at ≈455 (two consecutive weeks at 453/456; trailing-7s pinned in 438–458 all week; six-week log-linear slope +0.2%/week; Ituri rebounded +20.8%; Haut-Uélé rising with a new health zone; Tshopo back to 11; testing capacity expanding, which mechanically sustains reported confirmations; the series has now failed to consolidate two apparent turns in six weeks) | **0.42** | 1.00, 0.99, 0.99, 0.98 | 455, 450, 446, 437 |
| C. Renewed growth (WHO AFRO's independent +5.5%/21 days to 7 November → 1.018/week; Ituri's rebound; 51 of 67 zones still reporting cases; the testing scale-up plus three further proximity laboratories could lift reported counts on their own; pending samples at Yakoma and in North Kivu could resurface; North Kivu's anomalous 7-case Friday is probably a deferral) | **0.18** | 1.04, 1.04, 1.03, 1.03 | 473, 492, 507, 522 |

Arithmetic of the scenario paths: A: 455×0.95 = 432.25; ×0.94 = 406.3; ×0.93 = 377.9; ×0.92 = 347.6. B: 455×1.00 = 455.0; ×0.99 = 450.5; ×0.99 = 446.0; ×0.98 = 437.0. C: 455×1.04 = 473.2; ×1.04 = 492.1; ×1.03 = 506.9; ×1.03 = 522.1.

Weighted means: W1 = 0.40(432.25)+0.42(455.0)+0.18(473.2) = 172.90+191.10+85.18 = **449.18**; W2 = 162.52+189.19+88.58 = **440.29**; W3 = 151.12+187.28+91.24 = **429.64**; W4 = 139.04+183.54+93.98 = **416.56**. For a right-skewed mixture the median sits below the mean, by about 1.5% at +1 widening to 2.6% at +4: 449.18×0.985 = 442.4; 440.29×0.982 = 432.4; 429.64×0.978 = 420.2; 416.56×0.974 = 405.7 → **≈442, 432, 420, 406**.

**Provincial build (bottom-up)**, from the exact weekly totals of §5.4:
- **Ituri** base **232** (midpoint of the centring-corrected trailing-14, (202+244)/2 = 223 → 221 at the anchor, and the raw latest week 244) at r = 0.98, 0.975, 0.97, 0.965 → 227.4, 221.7, 215.1, 207.6 → **227, 222, 215, 208** (measured 1.208 this week, 0.9787 over five weeks; I carry the five-week trend, not the week)
- **North Kivu** base **185** (between the raw 163, which contains the anomalous 7-case Friday, and the trailing-14 mean of 190.5) at r = 0.97, 0.96, 0.96, 0.95 → 179.5, 172.3, 165.4, 157.2 → **179, 172, 165, 157** (I do not extrapolate 0.748; its weekly history swings ±25%)
- **Haut-Uélé** 37 → **35, 34, 33, 32** (the only consistently growing province; I taper it mildly rather than extrapolate 1.233, because it is small, it just added a zone and its Isiro laboratory is receiving new equipment rather than losing it)
- **Tshopo** 11 → **8, 8, 7, 7** (last five weeks 14, 4, 15, 2, 11, mean 9.2; a low-but-non-trivial carry)
- **Nord-Ubangi + Bas-Uélé + Sud-Ubangi + Sud-Kivu together** → **2, 2, 2, 2**
Build totals: 227+179+35+8+2 = **451**; 222+172+34+8+2 = **438**; 215+165+33+7+2 = **422**; 208+157+32+7+2 = **406**.

**Blend** (simple average of the two routes): (442+451)/2 = 446.5 → **447**; (432+438)/2 = **435**; (420+422)/2 = **421**; (406+406)/2 = **406**.

Implied sustained weekly factors from L = 455: 447/455 = 0.982; 435/447 = 0.973; 421/435 = 0.968; 406/421 = 0.964. Geometric mean (406/455)^(1/4): ln(0.892308) = −0.113915, /4 = −0.028479, e^−0.028479 = **0.9719/week**. That sits between the 21-day block step (0.9638) and the 28-day block step (0.9892), above the 14-day step (0.9508) and below the six-week fit (1.0023) and WHO AFRO's 1.0182. **It is a gentle drift down of roughly −2.8%/week — about half the decline I carried last round.**

**Converting to the horizons.** The +1 interval is **8 days**, so `new` at +1 = 447 × 8/7 = 3,576/7 = 510.86 → **511**. Horizons +2…+4 are 7 days each and take the weekly values directly.

**Median new cases: +1 = 511 (8 days), +2 = 435, +3 = 421, +4 = 406.**
**Median cumulative cases: 11,376 → 11,887 → 12,322 → 12,743 → 13,149.**

Cross-checks:
- Per-day: 511/8 = **63.88/day** at +1, against the anchor trailing-7 of 65.14/day = **98.1%**. The +1 window is centred ~4.5 days after the anchor; a 0.9719/week decay over 4.5 days gives e^(−0.028496 × 4.5/7) = e^−0.018319 = 0.98185, and 65.14 × 0.98185 = **63.96/day** — the +1 median is a persistence-plus-trend forecast to within 0.1% ✓.
- Total +4 increment 511+435+421+406 = **1,773** over 29 days = **61.14/day = 93.9%** of the anchor daily rate.
- Observed 29-day increment ending 11-14 = 11,376 − 9,415 (10-16) = **1,961**; my forward 29 days is 1,773, i.e. **−9.6%**.
- Sanity bracket: four weeks flat at 455 ≈ 455 × 29/7 = 1,885 over 29 days; a sustained 0.95 gives 494 (8 d) + 411 + 390 + 371 = 1,666. My 1,773 sits between, closer to flat — i.e. the median is a *cautious* reading of a soft decline, which is what the failure of two previous turns argues for.

## 6. Deaths (arithmetic)

### 6.1 The marginal CFR dip of 11-07 has fully unwound

Trailing-7 confirmed deaths, cum(d) − cum(d−7) (11-09 skipped, 11-02 missing): 220 (11-07); 11-08 = 5,354 − 5,126 = 228; 11-10 = 5,433 − 5,198 = 235; 11-11 = 5,471 − 5,230 = 241; 11-12 = 5,505 − 5,267 = 238; 11-13 = 5,532 − 5,302 = 230; **11-14 = 5,568 − 5,323 = 245**. Mean of the six: 228+235 = 463; +241 = 704; +238 = 942; +230 = 1,172; +245 = **1,417**; /6 = **236.2**.

Saturday-aligned weekly deaths: 213 (to 10-03), 222 (10-10), 225 (10-17), 280 (10-24), 262 (10-31), 220 (11-07), **245 (11-14)**; ratios 1.042, 1.014, 1.244, 0.936, 0.840, **1.114**.

Pooled windows at the anchor, and the same windows at the previous anchor:

| window ending 2026-11-14 | deaths | cases | marginal CFR | same window ending 2026-11-07 |
|---|---|---|---|---|
| trailing 7 d | 5,568−5,323 = **245** | 456 | **53.73%** | 48.57% |
| trailing 14 d | 5,568−5,103 = **465** | 909 | **51.15%** | 50.42% |
| trailing 21 d | 5,568−4,841 = **727** | 1,412 | **51.49%** | 52.01% |
| trailing 28 d | 5,568−4,561 = **1,007** | 1,921 | **52.42%** | 50.82% |
| trailing 35 d | 5,568−4,336 = **1,232** | 2,398 | **51.38%** | 50.88% |
| cumulative | 5,568 | 11,376 | **48.94%** | 48.75% |

The pooled marginals now sit in a **2.6-point band, 51.2%–53.7%**, centred on **≈51.5%** — tighter than last round's 3.4-point band and about **2.5 points above** the centre I used last round. **The 48.57% reading of 11-07 was a one-week dip, not a regime change**, and the mechanism I attributed it to has stalled: the community post-mortem share rose 30.9% → 32.0% and intra-CTE deaths rose 10.8 → 14.1/day (§4.8). I treat 51.5% as the current regime.

Direction-of-bias note: with cases flat, a contemporaneous deaths/cases ratio is close to unbiased (during a decline it is biased upward, during growth downward). Flat cases are the cleanest condition for reading the marginal CFR, which is another reason to prefer this week's evidence over last week's.

**Population-level context from the repository**, used only as high-level context for a reported-count forecast: North Kivu's treatment-centre occupancy fell to 35% (153 of 434 beds) on 14 November with 482 patients hospitalised, and the early-November saturation has receded; but 31–41% of the province's patients are still managed outside the standardised treatment network, provider strikes continued at the Kasenyi treatment centre and at Tchomia in Ituri, Tshopo's burial pillar recorded days with no body swabbed at all, and an escaped case in Haut-Uélé was replaced into a non-compliant structure on 14 November. Recoveries rose 20.4/day against 16.6/day. Net: care capacity is easing while ascertainment of deaths stays death-biased — consistent with a marginal CFR that is flat-to-slightly-falling rather than dropping. No clinical, treatment or protocol detail is used or reconstructed.

### 6.2 Chosen death path

Two routes, reconciled rather than one trusted:
- **Level route.** Recent daily death rates: 245/7 = **35.00/day** (trailing-7), 465/14 = **33.21/day** (trailing-14), 181/5 = **36.20/day** for the last five days (11-10…11-14: 46+38+34+27+36 = 161… recomputed: 46+38 = 84; +34 = 118; +27 = 145; +36 = **181**; /5 = 36.2). I take a base of **34.0/day = 238/week** at the anchor (between trailing-7 and trailing-14, leaning to the newer) decaying at 0.965/week (cases 0.9719 plus a small CFR drift): +1 (8 d, centred 4.5 d after anchor) = 238 × (8/7) × 0.965^(4/7)… by hand, 238 × 1.142857 = 272.0; × e^(−0.035628 × 0.642857) = × e^−0.022904 = × 0.977356 = **265.8**; +2 = 238 × e^(−0.035628×1.5) = 238 × 0.947961 = **225.6**; +3 = 238 × e^(−0.089070) = 238 × 0.914781 = **217.7**; +4 = 238 × e^(−0.124698) = 238 × 0.882765 = **210.1**.
- **CFR route.** Forecast cases × a marginal CFR drifting gently down from the pooled centre: 511 × 0.515 = **263.2**; 435 × 0.512 = **222.7**; 421 × 0.509 = **214.3**; 406 × 0.506 = **205.4**.

Blend (simple average): (266+263)/2 = 264.5 → **265**; (226+223)/2 = 224.5 → **224**; (218+214)/2 = **216**; (210+205)/2 = 207.5 → **208**.

**Median new deaths: 265 (8 days), 224, 216, 208.**
**Median cumulative deaths: 5,568 → 5,833 → 6,057 → 6,273 → 6,481.**

Cross-checks:
- Implied marginal CFRs: 265/511 = **51.86%**; 224/435 = **51.49%**; 216/421 = **51.31%**; 208/406 = **51.23%** — all inside the pooled band 51.2–53.7%, at its lower edge, which is right because the cumulative CFR (48.94%) exerts a slow pull downward and the care pipeline is easing.
- Weekly-equivalent death rates: 265 × 7/8 = **231.9**, then 224, 216, 208. Against the realised trailing-7 (245) and trailing-14 (232.5) — the path starts at the trailing-14 level and declines gently.
- Implied sustained weekly death factor: (208/231.9)^(1/3) = e^(ln(0.896938)/3) = e^(−0.108752/3) = e^−0.036251 = **0.9644/week**, against 0.9719/week for cases — the marginal CFR falls about 0.8%/week relative, from 51.9% to 51.2% over four weeks.
- Implied cumulative reported CFR: 5,833/11,887 = **49.07%**; 6,057/12,322 = **49.16%**; 6,273/12,743 = **49.23%**; 6,481/13,149 = **49.29%** — drifting up ~0.09 points/week from the anchor's 48.94%, which is exactly what must happen when a 51.2–51.9% marginal sits on top of a 48.94% cumulative. Every value lies inside the observed range of pooled marginals since September and far below the resolved-outcome ratio 5,568/(5,568+3,083) = 5,568/8,651 = **64.36%** at the anchor.
- Total +4 death increment 265+224+216+208 = **913** on 1,773 cases = **51.50%** ✓ consistent with the chosen marginals.
- WHO AFRO SR25 publishes a 21-day **case** comparison but no death comparison, so there is again no independent death-rate estimator. That absence is why σ_CFR is reduced only slightly.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,&nbsp;&nbsp; k = 1…4

with m_k the medians of §5.5/§6.2 and three independent standard-normal shocks:

- **ξ, σ_L = 0.050** — uncertainty in the *current level* (455/week), shared identically by all four horizons. **Cut from 0.060**, because (i) **all seven reporting days of the anchor week are published**, (ii) the daily narrative case counts, the daily laboratory positives and the series' cumulative differences agree **exactly on every one of the seven days** (§3), (iii) the short-window level estimators now disagree by only 1.2% (450.8 / 454.5 / 456) against 6.6% last round, and (iv) the trailing-7 sat in a 438–458 band all week. Not cut further, because the +1 bridge is 8 days and because the national sample totals cover only the laboratories that transmitted.
- **ε, σ_r = 0.088** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. **Cut from 0.095** because the estimator spread narrowed from 0.901–1.032 to **0.951–1.021**, and because three of the four short-window estimators (0.951, 0.964, 0.989) now agree on "mild decline" rather than splitting cleanly by regime. Not cut further — indeed kept well above the 0.085 I used in the plateau rounds — because the Saturday-fit residual scatter rose to 0.0701, because Ituri (+20.8%) and North Kivu (−25.2%) moved in opposite directions by large amounts in the same week, and because a 29% testing scale-up is itself a source of rate uncertainty that has nothing to do with transmission. A 90% interval on r of 0.9719 × exp(±1.645 × 0.088 × 1.10) = 0.9719 × exp(±0.159258) = 0.9719 × [0.852773, 1.172643] = **[0.829, 1.140]**, which brackets every estimator in §5.3 with room on both sides: 0.951, 0.964, 0.989, 0.992, 0.999, 1.002, 1.007, 1.018, 1.021.
- **η_k, σ_obs = 0.090** — independent week-to-week observation noise. **Cut slightly from 0.095** because the week closed completely and reconciled three ways; held at 0.090 rather than lower because the national sample totals cover only the laboratories that transmitted, the alert table covered six of eight provinces on 11-14, the Yakoma laboratory is non-operational with 51 samples pending, Kisangani has a reagent stock-out, North Kivu had 118 of 250 samples still processing on 11-14, and daily case counts swung 52 → 83 inside the week.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. With σ_L² = 0.002500, σ_r² = 0.007744, σ_obs² = 0.008100, the correlation between the +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.002500 + 0.030976)/(0.135440 × 0.366748) = 0.033476/0.049667 ≈ **0.67**, rising to (0.002500 + 12×0.007744)/(0.283366 × 0.366748) = 0.095428/0.103913 ≈ **0.92** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window** — a week that comes in high does not make the next week more likely to come in low. That is a deliberately band-widening choice, and it remains the honest one: the open question is whether the flat level at ≈455 drifts down as the 14-day block step suggests or holds as the six-week fit and WHO AFRO suggest.

Per-horizon log-sd for `new` (cases), σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = **0.010600**:
- k=1: √(0.010600 + 0.007744) = √0.018344 = **0.135440**
- k=2: √(0.010600 + 0.030976) = √0.041576 = **0.203902**
- k=3: √(0.010600 + 0.069696) = √0.080296 = **0.283366**
- k=4: √(0.010600 + 0.123904) = √0.134504 = **0.366748**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs²):
- +2 (m = 511, 435; Σ = 946; w = 0.540169, 0.459831): Σwk = 1.459831, squared 2.131106; Σw² = 0.503228 → √(0.002500 + 0.016503 + 0.004076) = √0.023079 = **0.151918**
- +3 (Σ = 1,367; w = 0.373811, 0.318215, 0.307974): Σwk = 1.934163, squared 3.740986; Σw² = 0.335844 → √(0.002500 + 0.028970 + 0.002720) = √0.034190 = **0.184905**
- +4 (Σ = 1,773; w = 0.288212, 0.245347, 0.237450, 0.228991): Σwk = 2.407220, squared 5.794708; Σw² = 0.252080 → √(0.002500 + 0.044874 + 0.002042) = √0.049416 = **0.222297**
- +1 is identical to `new`.

Every σ is then inflated by **1.10** for model misspecification (σ_lo), and σ_hi = 1.10 × σ_lo gives a **right-skewed** distribution (upside risks — a laboratory catch-up batch, the pending Yakoma and North Kivu samples resurfacing, a consolidation release, a new ignition — are fatter than downside ones). Final σ for cases:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.148984 / 0.163882 | 0.224292 / 0.246721 | 0.311703 / 0.342873 | 0.403423 / 0.443765 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.148984 / 0.163882 | 0.167110 / 0.183821 | 0.203396 / 0.223735 | 0.244527 / 0.268980 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1, m = 511**: lo90 = 511 × exp(−1.6449 × 0.148984) = 511 × exp(−0.245068) = 511 × 0.782654 = 399.94 → **400**; lo50 = 511 × exp(−0.100490) = 511 × 0.904396 = 462.15 → **462**; hi50 = 511 × exp(0.110539) = 511 × 1.116879 = 570.73 → **571**; hi90 = 511 × exp(0.269570) = 511 × 1.309401 = 669.10 → 669, then bumped to **702**.
- **cases `new` +4, m = 406**: lo90 = 406 × exp(−1.6449 × 0.403423) = 406 × exp(−0.663590) = 406 × 0.514998 = 209.09 → **209**; median **406**; hi90 = 406 × exp(0.729948) = 406 × 2.074966 = 842.44 → 842, bumped to **897**.
- **cases `cumulative` +3 increment, m = 1,367**: lo90 = 1,367 × exp(−1.6449 × 0.203396) = 1,367 × 0.715655 = 978.30 → 978, so cumulative = 11,376 + 978 = **12,354**; median 11,376 + 1,367 = **12,743**.

**The hi90 bump (cases).** At every horizon the strict lognormal 95th percentile is raised by **5.0% (+1), 5.5% (+2), 6.0% (+3), 6.5% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up batch (51 samples pending at Yakoma, 118 of 250 still processing in North Kivu on 11-14); North Kivu's anomalous 7-case Friday resurfacing as a correction; a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); a genuine new ignition (Watsa was added on 11 November, and Nord-Ubangi printed again on 11-10). Cases `new`: 669→**702**, 653→**689**, 740→**784**, 842→**897**. Cases `cumulative` increment: 1,280→**1,350**, 1,975→**2,094**, 2,760→**2,939** (the +1 cumulative uses the same 702).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 400+301 = 701 | **719** | ✓ ≥ |
| cases lo10 at +2 | 502+423 = 925 | **926** | ✓ ≥ |
| cases median at +2 | 511+435 = 946 | **946** | ✓ = |
| cases hi10 at +2 | 522+449 = 971 | **968** | ✓ ≤ |
| cases hi50 at +2 | 571+514 = 1,085 | **1,071** | ✓ ≤ |
| cases lo90 at +3 | 400+301+252 = 953 | **978** | ✓ ≥ |
| cases lo10 at +3 | 502+423+405 = 1,330 | **1,332** | ✓ ≥ |
| cases hi10 at +3 | 522+449+440 = 1,411 | **1,406** | ✓ ≤ |
| cases lo90 at +4 | 953+209 = 1,162 | **1,186** | ✓ ≥ |
| cases lo10 at +4 | 1,330+386 = 1,716 | **1,719** | ✓ ≥ |
| cases median at +4 | 511+435+421+406 = 1,773 | **1,773** | ✓ = |
| cases hi10 at +4 | 1,411+429 = 1,840 | **1,834** | ✓ ≤ |
| cases hi90 at +4 | 702+689+784+897 = 3,072 | **2,939** | ✓ ≤ |
| deaths lo90 at +2 | 202+151 = 353 | **362** | ✓ ≥ |
| deaths lo10 at +2 | 260+217 = 477 | **478** | ✓ ≥ |
| deaths hi10 at +2 | 271+231 = 502 | **502** | ✓ ≤ |
| deaths hi90 at +2 | 383+366 = 749 | **740** | ✓ ≤ |
| deaths lo10 at +4 | 260+217+207+197 = 881 | **884** | ✓ ≥ |
| deaths hi10 at +4 | 271+231+226+220 = 948 | **946** | ✓ ≤ |
| deaths hi90 at +4 | 383+366+418+454 = 1,621 | **1,498** | ✓ ≤ |

The margin is 1–5 units at the inner quantiles and 9–180 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (11,376 + 400 = 11,776 … 11,376 + 702 = 12,078; 5,568 + 202 = 5,770 … 5,568 + 383 = 5,951).

### 7.3 Deaths — lognormal part plus a smaller harmonisation point mass

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = **0.062 (+1), 0.072, 0.082, 0.092 (+4)** for `new`, and 0.062, 0.067, 0.072, 0.077 for the `cumulative` increment (the CFR error averages across weeks). These are a shade below last round's 0.065/0.075/0.085/0.095: the pooled-window band narrowed from 3.4 to **2.6 points** and the week's death total reconciles exactly to the narrative, but there is still **no independent death-growth cross-check** (WHO AFRO SR25 publishes a 21-day case comparison only), so the cut is small. The resulting 90% range on the +1 marginal is roughly **0.466–0.573** around 0.519, and about **0.360–0.730** at +4.

Combined base σ for deaths `new` = √(σ_case,k² + σ_CFR,k²): √(0.018344+0.003844) = √0.022188 = 0.148956 (+1); √(0.041576+0.005184) = √0.046760 = 0.216240 (+2); √(0.080296+0.006724) = √0.087020 = 0.294992 (+3); √(0.134504+0.008464) = √0.142968 = 0.378111 (+4). For the cumulative increment: 0.148956 (+1); √(0.023079+0.004489) = √0.027568 = 0.166036 (+2); √(0.034190+0.005184) = √0.039374 = 0.198429 (+3); √(0.049416+0.005929) = √0.055345 = 0.235255 (+4). Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.163852 / 0.180237 | 0.237864 / 0.261650 | 0.324491 / 0.356940 | 0.415922 / 0.457514 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.163852 / 0.180237 | 0.182640 / 0.200904 | 0.218272 / 0.240099 | 0.258781 / 0.284659 |

Worked example (deaths `new` +1, m = 265): lo90 = 265 × exp(−1.6449 × 0.163852) = 265 × exp(−0.269520) = 265 × 0.763746 = 202.39 → **202**; lo50 = 265 × exp(−0.110519) = 265 × 0.895369 = 237.27 → **237**; hi50 = 265 × exp(0.121570) = 265 × 1.129268 = 299.26 → **299**; hi80 = 265 × exp(0.230992) = 265 × 1.259850 = 333.86 → **334**; strict lognormal hi90 = 265 × exp(0.296472) = 265 × 1.345108 = 356.45 → 356.

**The harmonisation point mass, reduced again.** On top of the lognormal I mix in a discrete jump of **+280 confirmed deaths**, representing re-application of the Ituri data-harmonisation of 29 October (printed Ituri death step 3,436 → 3,750; sized at 280 to allow for a partial or phased re-application). **I cut the total probability from 0.12 to 0.08 across the window**, because the step has now stayed withdrawn for fifteen further reporting days, the consolidated feed shows no new conflict after 2026-11-06, and Ituri's derived provincial cumulative at 11-14 (3,715 = 3,594 + 121) is squarely on the un-harmonised track. Per horizon, decaying: **p₁ = 0.03 (8-day window), p₂ = 0.02, p₃ = 0.02, p₄ = 0.01**; the cumulative-increment rows use the running sums 0.03, 0.05, 0.07, 0.08.

Because each p_k ≤ 0.03 for `new`, the jump touches **only the 95th percentile** of each `new` row; every other quantile is pure lognormal. Solving P(X > x) = 0.05 for the mixture, by hand (Φ read from the standard normal table at the stated z):
- **deaths `new` +1** (p = 0.03): at x = 383, ln(383/265) = 0.368303, z = 0.368303/0.180237 = 2.0434 → P(L>383) ≈ 0.0205; the jumped component has P(L > 383−280 = 103) ≈ 1.000. 0.97(0.0205) + 0.03(1.000) = 0.019885 + 0.030000 = **0.0499 ≈ 0.05** → hi90 = **383**.
- **deaths `new` +2** (p = 0.02): need P(L>x) = (0.05−0.02)/0.98 = 0.030612 → z = 1.8719; x = 224 × exp(1.8719 × 0.261650) = 224 × exp(0.489783) = 224 × 1.631948 = 365.56 → hi90 = **366** (P(L > 86) ≈ 1.000).
- **deaths `new` +3** (p = 0.02): at x = 418, ln(418/216) = 0.660215, z = 1.8497 → P ≈ 0.0322; ln(138/216) = −0.447988, z = −1.3806 → P(L>138) = 0.9163. 0.98(0.0322) + 0.02(0.9163) = 0.031536 + 0.018326 = **0.0499** → hi90 = **418**.
- **deaths `new` +4** (p = 0.01): at x = 454, ln(454/208) = 0.780552, z = 1.7061 → P ≈ 0.0440; ln(174/208) = −0.178470, z = −0.4291 → P(L>174) = 0.6661. 0.99(0.0440) + 0.01(0.6661) = 0.043550 + 0.006661 = **0.0502** → hi90 = **454**.
- **deaths `cumulative` increment +2** (p = 0.05): at x = 740, ln(740/489) = 0.414266, z = 2.0620 → P ≈ 0.0196; ln(460/489) = −0.061142, z = −0.3348 → P = 0.6311. 0.95(0.0196) + 0.05(0.6311) = 0.018630 + 0.031555 = **0.0502** → **740** → cumulative 5,568 + 740 = **6,308**.
- **deaths `cumulative` increment +3** (p = 0.07): between x = 1,092 (0.0513) and x = 1,098 (0.0490) → **1,095** → **6,663**.
- **deaths `cumulative` increment +4** (p = 0.08): between x = 1,495 (0.0509) and x = 1,500 (0.0497) → **1,498** → **7,066**.

This replaces the generic +5.0/5.5/6.0/6.5% hi90 bump on deaths (which would have given 374/363/412/470); the mixture value is at least as large at every horizon except a trivial 3-unit shortfall at +2 (366 vs 363 — the mixture is larger), so it subsumes the generic discrete-event risk. The visible consequence is still a gap between hi80 and hi90 on the death rows (334 → 383 at +1), but it is smaller than last round's 318 → 390, which is the correct response to fifteen clean days.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **49.00%–49.27%**; +2 **49.03%–49.57%**; +3 **49.05%–49.47%**; +4 **49.07%–49.36%**. The whole grid sits within half a point of the anchor's 48.94%, below every pooled marginal measured this round (51.2–53.7%) and far below the 64.36% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ~43%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **302 → 388 → 532 → 688**; `cumulative` increment **302 → 631 → 1,116 → 1,753**. As fractions of the median: `new` 0.59 → 0.89 → 1.26 → 1.69; `cumulative` increment 0.59 → 0.67 → 0.82 → 0.99. Deaths, 90% `new` widths: **181 → 215 → 291 → 349**; as fractions of the median 0.68 → 0.96 → 1.35 → 1.68 (the lognormal-only parts being 0.58 → 0.86 → 1.21 → 1.62).

- **Cases are narrower than last round at every horizon** (0.59 vs 0.64 at +1; 1.69 vs 1.86 at +4), because σ_L fell 0.060 → 0.050, σ_r 0.095 → 0.088 and σ_obs 0.095 → 0.090 on the back of a fully closed reporting week, a triple reconciliation of the daily counts, and a narrowed estimator spread. That is the right response to two weeks of a stable level: the median moves back toward flat *and* the band tightens.
- **+1 is the tightest** because all seven anchor-week days are published and reconcile exactly against both the narrative and the laboratory positives, and most confirmations landing in the next eight days come from infections that have already occurred. It is not tighter still because the bridge is 8 days and the national sample totals cover only the laboratories that transmitted.
- **Deaths are relatively wider than cases at +1** (0.68 vs 0.59) entirely because of the harmonisation point mass; strip it out and the +1 death band is 0.58, essentially the same as cases.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.951 (14-day block step) against 1.021 (seven-week Saturday geometric) and 1.018 (WHO AFRO's 21-day window). Four weeks of that disagreement is a factor of (1.021/0.951)⁴ = 1.33; my +4 `new` 90% band spans a factor of 897/209 = **4.29** once observation noise and the discrete-event bump are added.

## 8. Scoring the previous round

`forecasts/numbers/2026-11-10.csv` was issued from anchor **2026-11-07 (10,920 / 5,323)** with horizon +1 = **2026-11-15** over 8 days (11-08…11-15). **No horizon has fully resolved** — the series ends 2026-11-14, so 7 of the 8 days of the +1 window are in. A partial score:

| target | prior median (8 d) | pro-rata ×7/8 | prior 50% band (×7/8) | prior 90% band (×7/8) | realised 7 of 8 days | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, 11-08→11-15 | **501** | 438.4 | 392.9–494.4 | 336.0–616.9 | **456** | **+4.0% — comfortably inside the central 50% band (≈59th percentile)** |
| DRC new deaths, 11-08→11-15 | **248** | 217.0 | 192.5–247.6 | 161.9–341.3 | **245** | **+12.9% — just inside the central 50% band (≈73rd percentile)** |
| Marginal CFR call (0.495 at +1) | — | — | — | — | 245/456 = **53.73%** | **4.2 points low — the CFR dip reversed** |
| Base weekly level (460) | — | — | — | — | realised trailing-14 rate **454.5** | **1.2% high — essentially right** |
| Sustained weekly factor (0.9496) | — | — | — | — | realised Saturday-week factor 456/453 = **1.007** | **5.7% low — the decline did not consolidate** |
| Harmonisation point mass (+280 at p = 0.12) | — | — | — | — | step **did not recur**; no new conflict after 11-06 | **correctly kept out of the median; probability still a little high** |

**Verdict: the best-calibrated round since 2026-10-27 on cases, and a modest under-forecast on deaths.** Both targets fell inside the central 50% band. The level call was almost exact (460 against a realised 454.5). The two errors were **directional**: I assumed the −9.9% week would consolidate into a −5%/week decline, and it did not (realised +0.7%); and I cut the marginal CFR to 0.495 on one week of evidence, when the pooled windows were still saying 50.8–52.0%.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 central; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 central; 10-13 low ~17%; 10-20 cases near-exact, deaths low ~15–20%; 10-27 central; 11-03 high ~10% cases / ~17% deaths; **11-10 low ~4% cases / ~13% deaths**. Of fifteen scored rounds, seven low, five high, three central — still no systematic directional bias. The persistent failure mode is now clear and has two faces: **lagging a genuine regime change by one round** (11-03), and **over-reacting to a single week that looks like a regime change** (11-10). This round I weight the longer windows more heavily for exactly that reason.

**What I changed as a result.**
- **Pulled the median back toward flat.** The sustained weekly case factor goes 0.9496 → **0.9719**, and the death factor 0.9396 → **0.9644**. The central path is now a gentle drift, not a decline.
- **Re-levelled slightly down**: L 460 → **455** (trailing-7 456, trailing-14 weekly rate 454.5, mean of six trailing-7s 450.8).
- **Restored the marginal CFR** from 0.495 (decaying to 0.480) to **0.515 (decaying to 0.506)**, tracking the pooled trailing-14/21/28 readings (51.15%, 51.49%, 52.42%) rather than the single 48.57% week. This is the largest single correction of the round and the direct lesson of the deaths miss.
- **Narrowed σ_r (0.095 → 0.088), σ_obs (0.095 → 0.090) and σ_L (0.060 → 0.050)** on the back of a fully closed week with a triple reconciliation and a narrowed estimator spread.
- **Cut the harmonisation point mass** from p = 0.12 to **p = 0.08** after fifteen clean reporting days.
- **Demoted the laboratory-positivity ratio from primary trend discriminator to a tilt.** The rule I applied last round ("credit a change in counts to transmission when positivity moves against the direction of volume") produced a −5%/week median against a realised +0.7%. The corrected rule I now apply: **when sample volume moves by more than ~15% week on week, positivity is dominated by the denominator and is evidence about case-finding effort, not about transmission**; the reported count itself is then the better estimator of the reported count. Positivity is retained as a mild downward tilt inside scenario A.
- **Weighted the longer windows more.** Scenario weights move from 0.40/0.40/0.20 to **0.40/0.42/0.18**, and the chosen rate sits near the 21-day and 28-day block steps rather than near the latest single Saturday step.
- **Still no day-of-week estimator**, even with an 8-day bridge containing two Sundays.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov; consolidated totals absorbed every gap, so gaps shift timing not level. **The anchor week 11-08…11-14 has no gap at all.**
- **11,376 / 5,568 belongs to reporting day 2026-11-14**, verified three ways (CSV row; metadata `github` latest values and the `insp_fallback` pointer to SitRep N°184; the N°184 narrative's 60 new cases and 36 new deaths against the 11-13 cumulative, with the printed CFR of 48.9% matching 5,568/11,376 = 48.945%).
- **The anchor week reconciles exactly on all three channels** — cumulative differences, the INSP daily narrative, and the daily laboratory positives — on every one of the seven days. Nothing in this round rests on an imputed day.
- **The 29 October Ituri death harmonisation is treated as rejected.** The series governs; 2026-10-30 remains 5,058. The probability that the ≈+280 step returns is carried explicitly in §7.3 at 0.08, not in the median. The separate Ituri "493 deaths to be allocated" backlog is a *within-province* allocation issue and is already inside the national total.
- **The +1 window is an 8-day bridge containing two Sundays.** I scale the weekly rate by 8/7 and make no day-of-week adjustment, because the last two Sundays (65, 70) sit essentially on the weekly mean (64.7, 65.1).
- **The 29% testing scale-up is treated as a change in case-finding effort, not transmission.** I do not adjust the median upward for it (reported counts did not rise) nor downward for the positivity fall (reported counts did not fall); the resulting ambiguity sits in σ_r and σ_obs.
- 2026-10-07 and 2026-10-08 remain blank in the series; their contribution is fully captured by the 10-09 cumulative, and they lie outside every window used to set the base level or the CFR.
- **The marginal-CFR level is a reported-series phenomenon**, driven by the degree of post-mortem ascertainment and the state of the care pipeline, not by an inference about true lethality. I forecast reported counts only.
- All eight provinces continue to be counted inside the national total as at the anchor; Nord-Ubangi, Bas-Uélé, Sud-Ubangi and Sud-Kivu together contribute ~1–2 per week.
- Positive re-samplings continue to be excluded from "new confirmed cases".
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The campaigns in the repository are frontline-provider and compassionate programmes: North Kivu 2,599 vaccinated (8 Nov) → 2,795 (12 Nov) → **3,061 (13 Nov)** across five reporting health zones; Ituri 3,346 (9 Nov); Bas-Uélé 2,099 → 2,211 (`pharma_summary.json` ll. 8022, 8610). Against a national curve running at ~455 confirmed cases a week in a population of millions, a few thousand vaccinated providers cannot shift reported counts by 2026-12-13 on population-level arithmetic alone. I record this as a **null effect within the window** — not as an assumption that such interventions are absent or ineffective, only that the evidence does not support a measurable effect on reported counts at these horizons. I take only the head-counts and the fact that programmes exist; no design, protocol or clinical detail.
- **Non-pharmaceutical effects are supported, mixed in sign, and already embedded in the observed data.** Working downward: North Kivu treatment-centre occupancy down to 35% (153 of 434 beds) on 14 November with the early-November saturation receded; contact-follow-up coverage up to ~82% with the pool collapsing to 25,864 on 11-14; 96–99% screening at ~300,000 traveller passages; the health-zone count adding one zone in ten days; laboratory decentralisation across the principal affected provinces. Working upward: provider strikes at the Kasenyi treatment centre and at Tchomia; 31–41% of North Kivu's patients managed outside the standardised treatment network; Tshopo's burial pillar recording days with no body swabbed; the Yakoma laboratory non-operational and Kisangani short of reagent; an escaped case in Haut-Uélé replaced into a non-compliant structure. I do not credit or debit any of these a second time on top of the observed data; together they are why my median is a *mild* drift down rather than either the −5%/week of last round or the +1.8%/week of WHO AFRO's window.
- The medevacked cases in Europe and the Kenyan and Nigerian importations stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **Whether the level at ≈455 drifts down or holds.** This is the whole forecast. The 14-day block step says 0.951, the six-week log-linear fit says 1.002 and WHO AFRO's 21-day window says 1.018. I assign 0.40 to a slow decline, 0.42 to a plateau and 0.18 to renewed growth; those weights are a judgement, and σ_r = 0.088 is sized to say so. If 2026-11-22 prints materially above ~70 cases/day I will have been too low again; below ~57/day, too high.
- **Whether the testing scale-up continues.** Samples/day went 444.9 → 457.7 → 591.7 over three weeks, with three further proximity laboratories planned in Ituri. If throughput keeps rising at that pace, reported confirmations could hold up on a falling underlying curve — which is precisely the regime in which a reported-count forecast and a transmission forecast diverge. I cannot separate the two with repository data; I forecast only the reported count.
- **North Kivu's 7-case Friday.** A 7 between a 26 and a 25 is almost certainly partial reporting, but I cannot verify it: I treat the province's week as ≈180 rather than 163 and carry the difference in σ_obs. If 163 is real, my North Kivu base is 13% high.
- **Whether Ituri's rebound (202 → 244) is signal or correction.** The five-week trend is 0.979/week; the latest week is 1.208. I carry 0.98–0.965 and can defend neither 1.208 nor 0.867 (the week before).
- **Haut-Uélé.** Three consecutive rises (24 → 30 → 37) plus a new health zone (Watsa) — the only consistently growing province. I carry a mild taper to 32 by +4; that is a guess, and the one that would most plausibly be wrong on the upside.
- **Tshopo.** 14, 4, 15, 2, 11 over five weeks, with a burial pillar that failed on several days and absconded cases. I carry 7–8/week; that is a guess within a factor of two.
- **Whether the Ituri death harmonisation returns.** Still the largest single discrete risk, now much reduced. I chose p = 0.08 over four weeks and a size of 280. I can defend the order of magnitude and not the number.
- **No independent death-growth cross-check this round either.** WHO AFRO SR25 publishes a 21-day case comparison but not a death one, so the death path rests entirely on the INSP series. σ_CFR was cut only marginally for this reason.
- **The isolation column.** 651 on 11-09 and 1,681 on 11-14 in the same week is a coverage artefact I cannot resolve; I use it only as corroboration of higher suspect throughput and forecast nothing from it.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With 32.0% of confirmations arriving post-mortem, contact follow-up at 79–85% against a 95% threshold, and a third to two fifths of North Kivu's patients cared for outside the treatment network, reported counts remain a lower bound on infections, and the reported CFR (48.94% cumulative; 64.36% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 8-day bridging interval** 2026-11-15 … 2026-11-22 (`days_from_anchor` = 8); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 15 / 22 / 29).
- Cumulative quantiles ≥ anchor (11,376 cases, 5,568 deaths) at every quantile and horizon — the minima are 11,776 and 5,770 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 11,776 ≤ 12,095 ≤ 12,354 ≤ 12,562; cases median 11,887 ≤ 12,322 ≤ 12,743 ≤ 13,149; cases hi90 12,078 ≤ 12,726 ≤ 13,470 ≤ 14,315; deaths lo90 5,770 ≤ 5,930 ≤ 6,060 ≤ 6,164; deaths median 5,833 ≤ 6,057 ≤ 6,273 ≤ 6,481; deaths hi90 5,951 ≤ 6,308 ≤ 6,663 ≤ 7,066).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 11,376+400 = 11,776 … 11,376+702 = 12,078; deaths 5,568+202 = 5,770 … 5,568+383 = 5,951.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly; `country` = DRC on every row; `forecast_date` = 2026-11-17 and `anchor_date` = 2026-11-14 on every row.
- No file from a previous round was overwritten: `forecasts/numbers/2026-11-17.csv` and `reasoning/2026-11-17_numbers-forecast.md` are new paths.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited with its line reference in §1. All arithmetic in §3–§7 was done by hand and is shown.
