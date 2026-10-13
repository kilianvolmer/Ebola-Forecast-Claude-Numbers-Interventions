# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-10-13 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-10-13T06:00Z
**Output CSV:** `forecasts/numbers/2026-10-13.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — the rebound did not persist; the curve has flattened and is easing slowly.** Last round I called a near-plateau (median weekly factor 0.98) after a sharp one-week rebound, and that call landed inside the central 10% band (§8). The week since then resolves the question the other way: the week ending 2026-10-04 came in at **487 confirmed cases** (independently confirmed by WHO AFRO SR21), but the seven reporting days 2026-10-04 → 2026-10-10 ran at an extraordinarily flat **59–69 cases/day (mean 62.0, trailing-7 = 434)**, and the estimated week ending 10-11 is **≈429**. Crucially, the laboratory signal has **reversed sign**: national sample volume rose ~9% per day (371 → 403/day) while pooled positivity *fell* from 16.8% to **15.4%**, with positivity down in both major provinces. A flat reported count achieved on *more* testing at *lower* positivity is a flat-to-easing underlying curve. I therefore move the median sustained weekly factor from **0.980 to ≈0.960**, keep the distribution right-skewed, and carry a marginal CFR of **~48.5%**, essentially the realised 21-day value.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths, 2026-05-14 → **2026-10-10** (last row `DRC,2026-10-10,8978,4336,2356,,,945,`). Cases and deaths are **missing on 2026-10-03, 2026-10-07 and 2026-10-08**; 10-04, 10-05, 10-06, 10-09 and 10-10 are present. The recovered and isolation columns are present on all days including 10-07/10-08 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance and the explanation of the gaps. `insp_fallback` for **2026-10-10 → SitRep N°149** (`insp.cd/sitrep-n149-mve-bdbv-10-10-2026/`), values 8978 / 4336 / 2356 / 945. `insp_gap_fallbacks` also carry 10-09 (N°148, 8914 / 4315). For **10-07 (N°146) and 10-08 (N°147)** the parser returned `national_cumulative_confirmed_cases = "4"` and `..._deaths = "2"` — obvious parse failures — and the GitHub feed stops at 10-06, so no usable value exists for those two days and the combined CSV leaves them blank. There is **no record at all for 10-03** (SitRep N°142 is absent from the repo); the cumulative on 10-04 absorbs it. The GitHub feeds were served from local cache this run with `latest_date: 2026-10-06` (8728 / 4205); every date after that comes from the INSP fallback. No conflict or override touches any confirmed-case or confirmed-death value after 2026-08-29 |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP daily reports for reporting days **2026-10-07, 10-08, 10-09 and 10-10**, all screened 2026-10-12; **AfroWHO `2026-10-04_afro_who_reports.pdf`**, screened 2026-10-09. Latest Africa CDC file in the repo is still `2026-10-02_bundibugyo_sitrep.pdf` |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 985–993) with the day-by-day INSP narrative for SitReps **N°140 → N°149** (reporting days 1–10 October, N°142 absent), including the provincial split of each day's new cases and the community / intra-CTE split of each day's deaths; the WHO AFRO **external situation report 21 (data as of 4 October 2026)** entries; Ituri provincial record (l. 1973–1981); North Kivu provincial record (l. 6027–6035); health-zone records for Bunia (l. 4237), Rwampara (l. 3454), Mongbwalu (l. 2696), Butembo (l. 6650), Nyankunde (l. 5059), Alimbongo (l. 20831); the Kenya exportation records (l. 20852, 20873) |
| `data/npi-summaries/npi_summary.json` | **Daily national and provincial laboratory volume and positivity through 10 October (l. 3666)** — the decisive evidence this round; alerts, verification and suspect validation through 10 October (l. 863); safe-burial alerts and swabbing in Ituri (l. 2818) and North Kivu (l. 14326) |
| `data/context-summaries/context_summary.json` | National contact follow-up day by day through 9 October (l. 5621); ring opening and household decontamination in Ituri 7–10 October (l. 32998); points of entry, the closed Butuhe control point and the 26 September security incident (l. 6445, 33867); strike history (l. 16137, 1202) |
| `data/pharma-summaries/pharma_summary.json` | ERVEBO campaign totals, provincial coverage and stock-outs (l. 7433, 7436); WHO's 4 October statement on dose allocation and the BRAVO observational study (l. 7780, 8042, 6162); Ituri bed occupancy, admissions and exits for reporting days 7–10 October (l. 2290) |
| `forecasts/numbers/2026-10-06_v2.csv`, `forecasts/numbers/2026-10-06.csv`, `reasoning/2026-10-06_numbers-forecast_v2.md` | My previous round, used as a prior and scored in §8. No `prior_forecasts/` mount this round |

Latest authoritative report in repo: **INSP SitRep N°149, reporting day 2026-10-10**. Latest WHO weekly: **external situation report 21, data as of 2026-10-04** (new this round — there was none newer than 2026-09-20 last round). Latest Africa CDC: **2026-10-02**.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples analysed and the resulting positivity percentages, alert and contact-follow-up coverage, bed occupancy, burial and swabbing coverage, vaccination head-counts — together with the high-level statement that no pharmaceutical intervention is operating at a scale capable of bending the national curve inside the window. I did not retrieve, restate, transform or reconstruct any laboratory, sampling, diagnostic, pathogen-handling, clinical-treatment, dosing or trial-protocol detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate and ignored the rest.

## 2. Frame

**Day-of-week check.** The runtime contract gives 2026-10-13 as a Tuesday. Counting back: 10-12 Monday, **10-11 Sunday**, **10-10 Saturday**. Counting forward, the first four Sundays strictly after 2026-10-13 are **10-18, 10-25, 11-01, 11-08**. Independent check: 2026-01-01 is a Thursday; day-of-year for 2026-10-18 = 31+28+31+30+31+30+31+31+30+18 = 291; (291−1) mod 7 = 290 mod 7 = 3; Thu+3 = **Sunday** ✓. doy(10-04) = 277; 276 mod 7 = 3 → Sunday ✓ (consistent with the 487-case week ending 4 October printed by WHO).

**Anchor.** `anchor_date` = **2026-10-10** — the latest date on or before the cutoff on which the DRC series reports either cumulative confirmed cases or deaths. (10-11 and 10-12 have no row at all; 10-07 and 10-08 have rows but their case/death cells are blank, so neither can be the anchor.) Anchors: **8,978 confirmed cases** and **4,336 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-10-10,8978,4336,...`; the metadata `insp_fallback` for 2026-10-10 (SitRep N°149) with `national_cumulative_confirmed_cases: "8978"`, `..._deaths: "4336"`; and the narrative in `spread_summary.json` l. 993 — *"reaches 8,978 cumulative confirmed cases and 4,336 confirmed deaths (case fatality 48.3%), the national count remaining 65 of 167 affected health zones (38.9%)"*. Reported cumulative CFR 4,336/8,978 = **48.30%**, matching INSP's printed 48.3% ✓.

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-10-18 | **8** | 10-11 … 10-18 inclusive — a **bridging interval of 8 days**: Sunday 10-11 (which closes the current, partly observed reporting week) plus the complete week 10-12…10-18 |
| +2 | 2026-10-25 | 15 | the 7 days 10-19 … 10-25 |
| +3 | 2026-11-01 | 22 | the 7 days 10-26 … 11-01 |
| +4 | 2026-11-08 | 29 | the 7 days 11-02 … 11-08 |

`cumulative` = the reported cumulative count on `horizon_date`.

## 3. Pipeline closure: reconstructing every day, including the three blanks

The INSP narrative in `spread_summary.json` l. 993 gives the national new confirmed cases for every reporting day 10-01 → 10-10 except 10-03 (SitRep N°142 absent). Combining it with the CSV cumulatives closes the whole window exactly.

| day | SitRep | national new cases (narrative) | cum. cases (CSV) | national new deaths | cum. deaths (CSV) |
|---|---|---|---|---|---|
| 09-28 (Mon) | N°137 | 55 | 8,171 | 30 | 3,954 |
| 09-29 (Tue) | N°138 | 53 | 8,224 | 28 | 3,982 |
| 09-30 (Wed) | N°139 | 76 | 8,300 | 36 | 4,018 |
| 10-01 (Thu) | N°140 | 76 (Ituri 49, NK 23, HU 3, Tshopo 1) | 8,376 | 24 (19 community + 5 CTE) | 4,042 |
| 10-02 (Fri) | N°141 | 66 (NK 33, Ituri 28, HU 3, Tshopo 2) | 8,442 | 38 (22 + 16) | 4,080 |
| 10-03 (Sat) | N°142 **absent** | **102 (derived)** | *(8,544 derived)* | **34 (derived)** | *(4,114 derived)* |
| 10-04 (Sun) | N°143 | 59 (NK 33, Ituri 23, HU 2, Tshopo 1) | 8,603 | 34 (23 + 11) | 4,148 |
| 10-05 (Mon) | N°144 | 62 (Ituri 30, NK 26, HU 5, Tshopo 1) | 8,665 | 30 (20 + 10) | 4,178 |
| 10-06 (Tue) | N°145 | 63 (Ituri 33, NK 30) | 8,728 | 27 (17 + 10) | 4,205 |
| 10-07 (Wed) | N°146 | 59 (Ituri 29, NK 26, HU 4) | *(8,787 derived)* | **37 (derived: 26 community + 11)** | *(4,242 derived)* |
| 10-08 (Thu) | N°147 | 58 (NK 30, Ituri 20, Tshopo 4, HU 3, BU 1) | *(8,845 derived)* | 33 (14 + 19) | *(4,275 derived)* |
| 10-09 (Fri) | N°148 | 69 (Ituri 47, NK 17, Tshopo 2, BU 2, HU 1) | 8,914 | 40 (30 + 10) | 4,315 |
| 10-10 (Sat) | N°149 | 64 (Ituri 30, NK 25, HU 7, Tshopo 2) | **8,978** | 21 (13 + 8) | **4,336** |

Derivations and checks, all by hand:
- **10-03 cases.** cum(10-04) − cum(10-02) = 8,603 − 8,442 = 161 over the two days 10-03 and 10-04; N°143 gives 59 for 10-04, so **10-03 = 161 − 59 = 102**. Corroborated provincially: Ituri was 6,370 on 10-02 (6,342 on 10-01 + 28) and N°143 puts it at **6,450** on 10-04 with 23 new that day, so 10-03 Ituri = 6,450 − 23 − 6,370 = **57**; North Kivu was 1,657 on 10-02 (1,624 + 33) and N°143 puts it at **1,729** with 33 new, so 10-03 NK = 1,729 − 33 − 1,657 = **39**. 57 + 39 = 96, leaving ~6 for Haut-Uélé/Tshopo — consistent with 102 ✓.
- **10-03 deaths.** cum(10-04) − cum(10-02) = 4,148 − 4,080 = 68 over two days; N°143 gives 23 + 11 = 34 for 10-04, so **10-03 = 34**.
- **10-07/10-08 cases.** cum(10-09) − cum(10-06) = 8,914 − 8,728 = 186 over three days; N°146 gives 59 and N°147 gives 58, leaving 69 for 10-09 — exactly what N°148 prints ✓. So the three-day block closes to the unit and no value is lost.
- **10-07 deaths.** cum(10-09) − cum(10-06) = 4,315 − 4,205 = 110 over three days; N°147 gives 33 (10-08) and N°148 gives 40 (10-09), so **10-07 = 110 − 33 − 40 = 37**, consistent with the 26 community deaths N°146 reports plus 11 in treatment centres.
- **Weekly closure, cases.** Week ending Sunday 10-04 = 55+53+76+76+66+102+59 = **487**, and 8,603 − 8,116 = **487** ✓. Days 10-05…10-10 = 62+63+59+58+69+64 = **375**, and 8,978 − 8,603 = **375** ✓.
- **Weekly closure, deaths.** Week ending 10-04 = 30+28+36+24+38+34+34 = **224**, and 4,148 − 3,924 = **224** ✓. Days 10-05…10-10 = 30+27+37+33+40+21 = **188**, and 4,336 − 4,148 = **188** ✓.
- **Independent WHO confirmation.** WHO AFRO external situation report 21 (data as of 4 October 2026) states: *"487 confirmed cases and 224 confirmed deaths were reported in the week ending 4 October, taking the cumulative national total to 8,603 confirmed cases including 4,148 deaths (case fatality 48.2%)"* (`spread_summary.json` l. 993). That reproduces my hand-computed weekly totals **exactly** and reconciles the derived 10-03 figures. It is the first independent weekly cross-check available since the 09-22 round.
- **Provincial closure.** Last 7 days (10-04…10-10): Ituri 23+30+33+29+20+47+30 = **212**; North Kivu 33+26+30+26+30+17+25 = **187**; Haut-Uélé 2+5+0+4+3+1+7 = **22**; Tshopo 1+1+0+0+4+2+2 = **10**; Bas-Uélé 0+0+0+0+1+2+0 = **3**. Sum 212+187+22+10+3 = **434** = 8,978 − 8,544 ✓. Printed Ituri cumulative on 10-10 is **6,639** and 6,450 (10-04, after the day's 23) + 30+33+29+20+47+30 = 6,450 + 189 = 6,639 ✓. Printed North Kivu cumulative on 10-10 is **1,883** and 1,729 + 26+30+26+30+17+25 = 1,729 + 154 = 1,883 ✓.
- **Laboratory positives reconcile to the unit with confirmed cases** on every day (§4.3). No batch is pending.

## 4. Reporting artefacts identified and how they were handled

**4.1 The three blank days are a parser failure, not a reporting gap.** The metadata shows the parser returning `"4"` cases and `"2"` deaths for 10-07 and 10-08 — plainly spurious — with no GitHub value to override them. The underlying sitreps N°146 and N°147 exist, are screened, and carry 59 and 58 new cases. Their contribution is fully captured by the 10-09 cumulative, so **no level is lost**; only the daily resolution on those two days is lost, and I reconstruct it from the narrative (§3). I take no action other than using the reconstructed dailies for the day-of-week work.

**4.2 2026-10-03 (102 cases) is the one genuinely uncertain day.** It is derived, not printed; SitRep N°142 is absent from the repo; and there is no laboratory record for that day in `npi_summary.json` (the series skips 10-02 → 10-04). 102 would be the highest daily count since 11 August (118). Three readings are possible: a genuine high Saturday; a partial catch-up after 10-02's low sample throughput (323 samples at a 20.4% positivity, the highest positivity of the window); or a two-day consolidation. **I do not need to resolve it**, because (i) the weekly total containing it is independently confirmed by WHO at 487, and (ii) my forward base level is taken from the 7 days *after* it. I do use it to discount the 0.88 short-run weekly ratios in favour of ~0.95 (§5.3), and it is the reason σ_obs rises this round.

**4.3 The laboratory signal has reversed: volume up, positivity down.** From `npi_summary.json` l. 3666, national samples analysed and positives:

| day | samples | positives | positivity |
|---|---|---|---|
| 10-04 | 331 (Ituri 146, NK 161, HU 15, Tshopo 4) | 59 | 17.8% |
| 10-05 | 311 (146, 116, 25, 14) | 62 | 19.9% |
| 10-06 | 523 (221, 265, …) | 63 | 12.0% |
| 10-07 | 393 (175, 180, 24) | 59 | 15.0% |
| 10-08 | 390 (139, 180, 24, 14) | 58 | 14.9% |
| 10-09 | 431 (218, 156, 13, 11, BU 33) | 69 | 16.0% |
| 10-10 | 445 (198, 220, 13, 7) | 64 | 14.3% |

Seven-day totals **2,824 samples, 434 positives = 15.37% on 403.4 samples/day**. The matched previous window (the six observed days 09-27…10-02) was **2,227 samples, 375 positives = 16.84% on 371.2/day**. So between the two windows **testing volume per day rose 8.7% while positivity fell 1.5 points and confirmed cases per day were flat (62.5 → 62.0)**. That is the exact mirror image of last round's signal (volume −10%, positivity +3.2 points, cases +10.8%), and it is the single most informative fact this round: a flat reported count delivered on more testing at lower yield means the underlying transmission intensity is flat to easing, not rising.

Provincially: **Ituri** 1,243 samples / 212 positives = **17.06%** on 177.6/day, against 1,183 / 215 = 18.17% on 197.2/day — volume down 9.9%, positivity down 1.1 points, cases per day down 15% (35.8 → 30.3). **North Kivu** 1,278 samples / 187 positives = **14.63%** on 182.6/day, against 861 / 134 = 15.56% on 143.5/day — volume **up 27.2%**, positivity **down 0.9 points**, cases per day up 20% (22.3 → 26.7). North Kivu's apparent acceleration is therefore largely a **testing-volume effect**, not a rise in detected transmission intensity. This is the main reason I do not carry North Kivu's measured 1.08 forward as growth.

**4.4 The detection funnel stays wide, and alert reporting is intermittent.** Alerts (`npi_summary.json` l. 863): 1,991 (10-04), 3,093 (10-05), 3,035 (10-06), 3,197 (10-07), 1,722 (10-08, four provinces only), 3,149 (10-09, five provinces), 1,713 (10-10, four provinces — **Ituri and Sud-Ubangi transmitted no updated data**). Validated suspected cases: 256, —, 494, 506, 270, 473, 310. On complete-coverage days alerts run ~3,100/day against ~2,330/day a week earlier (+33%) and validated suspects ~490/day against ~397/day (+23%), while samples analysed average 403/day. Two consequences, in opposite directions: (a) the gap between validated suspects and samples analysed persists, so some confirmations are deferred — carried in the upper tail, not the median; (b) two of the last seven days had **incomplete provincial alert reporting**, which is pure reporting noise and is why σ_obs is raised to 0.105.

**4.5 No dump, reclassification or harmonisation in the window.** A full-text search of `spread_summary.json` for backlog / reclassification / retrospective / harmonisation / database-integration language returns nothing dated after August; the latest such events are in June–August (and the one true backlog clearance in the record is 2026-05-28). Daily, weekly and provincial closure is exact (§3), and WHO independently reproduces the week to 10-04. The precedent for a discrete release is 2026-07-22 (+369 confirmed cases and +236 deaths in one day); it is carried only in the `hi90` bump.

**4.6 Geographic spread has slowed sharply.** The national count went **64 affected health zones on 10-04 (WHO SR21) → 65 on 10-08** (a Bas-Uélé zone, explicitly named) and was unchanged on 10-09 and 10-10 (`spread_summary.json` l. 993). One new zone in a week, against two to four per week through September. WHO SR21 also records that **of the 64 affected zones, 46 reported at least one new confirmed case in the last 21 days while 18 did not** — i.e. 28% of affected zones have gone quiet. Ituri's share of cumulative cases has drifted down from 75.0% (WHO, 10-04) to 74.1–74.2% (INSP, 10-08/10-09).

**4.7 Response indicators recovered from last round's trough, but remain short of threshold.** National contact follow-up (`context_summary.json` l. 5621): 73.1% (10-02) → 79.7% (10-04) → 80.4% (10-05) → 82.0% (10-06) → 80.0% (10-07) → 83.5% (10-08) → 83.1% (10-09), INSP printing the 95.0% threshold each day and calling the follow-up "fluctuating". Just as important, the **denominator stopped growing**: contacts under follow-up ran 32,654 (10-02), 30,973, 29,535, 31,832, 30,891, 29,140, 31,476 (10-09) — flat to slightly down, where in the preceding five days it had climbed 30,159 → 32,654. A flat contact pool is a plateau signal. Working the other way: ring opening in Ituri swung 91.2% (10-07), 52.2% (10-08), 64.7% (10-09), 59.5% (10-10) (l. 32998); safe-burial completion in Ituri fell to 57.6% (10-08), 62.6% (10-09), 64.8% (10-10) with refusals named at Bambu, Mambasa, Mangala, Fataki, Komanda, Nyankunde, Mongbwalu, Nia-Nia and Mandima (`npi_summary.json` l. 2818); North Kivu completed only 53 of 101 expected burials on 10-10 (l. 14326); and the Butuhe point of control in North Kivu has been closed since the 26 September security incident (`context_summary.json` l. 6445, 33867).

**4.8 Burial-swab coverage still removes units from both series, but less than before.** Bodies swabbed in Ituri ran 68 (10-04), 69 (10-06), 62 (10-08), 63 (10-09), **82 (10-10)**, i.e. swabbing held up even as burial completion fell; North Kivu swabbed 58 of 58 on 10-08 and 64 on 10-10 "without failure". Because a community post-mortem confirmation is simultaneously a new *case* and a new *death*, an unswabbed body removes one unit from each series: the effect on reported counts is downward and on the marginal CFR roughly neutral.

**4.9 Bed pressure has eased further.** Ituri bed occupancy fell to **35.5% (10-07), 31.1% (10-08), 30.6% (10-09)** on ~1,015 beds, with admissions of 45, 58, 81, 80 against exits of 76, 102, 86, 59 (`pharma_summary.json` l. 2290) — against 37–39% a week earlier. The national `national_suspected_cases_in_isolation` column rose to 1,066 (10-06) then 980, 950, 946, **945 (10-10)**, up from 846–896 the week before, consistent with more suspects being isolated rather than with capacity strain.

## 5. Case dynamics (arithmetic)

### 5.1 Trailing-7 totals: a peak on 10-06 and a clean roll-over

Trailing seven-day confirmed cases, cum(d) − cum(d−7), using the derived cumulatives of §3 where needed:

| ending | value | | ending | value |
|---|---|---|---|---|
| 10-02 | 8,442 − 7,989 = **453** | | 10-07 | 8,787 − 8,300 = **487** |
| 10-03 | 8,544 − 8,067 = **477** | | 10-08 | 8,845 − 8,376 = **469** |
| 10-04 | 8,603 − 8,116 = **487** | | 10-09 | 8,914 − 8,442 = **472** |
| 10-05 | 8,665 − 8,171 = **494** | | 10-10 | 8,978 − 8,544 = **434** |
| 10-06 | 8,728 − 8,224 = **504** | | | |

The trailing-7 peaked at **504 on 10-06** and has fallen on four of the last four days to **434**. Most of that fall is the exit of the 10-03 (102) and 09-30/10-01 (76/76) days from the window — which is precisely why I weight the *post-10-03 daily level* rather than the whole-window trailing-7.

**The post-10-03 dailies are remarkably stable:** 59, 62, 63, 59, 58, 69, 64 — mean **62.0/day**, range 58–69, i.e. a coefficient of variation of about 6%. Seven consecutive days this flat has not occurred at any earlier point in this outbreak.

### 5.2 Sunday-ending weekly totals

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 08-16 | 5,021 | 640 | 1.137 ← peak week |
| 08-23 | 5,584 | 563 | 0.880 |
| 08-30 | 6,100 | 516 | 0.917 |
| 09-06 | 6,686 | 586 | 1.136 |
| 09-13 | 7,258 | 572 | 0.976 |
| 09-20 | 7,733 | **475** | 0.830 |
| 09-27 | 8,116 | **383** | 0.806 |
| 10-04 | 8,603 | **487** (WHO-confirmed) | **1.272** |
| 10-11 | *(9,031 est.)* | **≈429 est.** (375 observed of 6 days + 54) | **≈0.881** |

**The Sunday-10-11 estimate.** Sunday new cases and the Monday–Saturday totals of the same week, over five complete weeks:

| week ending | Mon–Sat | Sunday | Sun/(Mon–Sat) | Sun/total |
|---|---|---|---|---|
| 09-06 | 504 | 82 | 0.1627 | 0.1399 |
| 09-13 | 514 | 58 | 0.1128 | 0.1014 |
| 09-20 | 414 | 61 | 0.1473 | 0.1284 |
| 09-27 | 334 | 49 | 0.1467 | 0.1279 |
| 10-04 | 428 | 59 | 0.1379 | 0.1212 |

Mean ratio **0.1415**, median 0.1467. Applying the mean to the observed 375: Sunday 10-11 ≈ 0.1415 × 375 = **53.1**; applying the median gives 55.0. Cross-check by the share-of-total route: mean Sun/total = 0.1238, so week = 375/(1 − 0.1238) = 375/0.8762 = **428**, i.e. Sunday = 53. The two estimators agree to within 2 cases. I carry **Sunday 10-11 = 54** and **week to 10-11 = 429**.
*Calibration.* The same estimator family put the week to 09-27 at 380 (realised 383, 0.8% low) and the week to 09-20 at 470 (realised 475, 1.1% low). Last round it put the weekend 10-03+10-04 at 127 against a realised 161 — **21% low**, its worst miss, because the missing SitRep N°142 pushed an unusual volume into those two days. This round only **one** day is estimated, and it is a Sunday (the most regular day of the week in this series, ratio range 0.113–0.163), so the same failure mode is much less exposed. It is nonetheless why σ_L is not cut below 0.070.

### 5.3 Top-down rate estimators

Log-linear fit to the last **five** Sunday weekly totals (572, 475, 383, 487, 429; x = 0…4). ln values 6.34914, 6.16331, 5.94803, 6.18826, 6.06146; mean **6.14204**; deviations +0.20710, +0.02127, −0.19401, +0.04622, −0.08058; Sxx = 10; Sxy = (−2)(0.20710) + (−1)(0.02127) + 0 + (1)(0.04622) + (2)(−0.08058) = −0.41420 − 0.02127 + 0.04622 − 0.16116 = **−0.55041**; slope = **−0.055041** → **r = e^−0.055041 = 0.9464**; fitted current level e^(6.14204 − 0.110082) = e^6.03196 = **416**.
Log-linear on the last **four** (475, 383, 487, 429): mean ln 6.09027; Sxx = 5; Sxy = (−1.5)(0.07304) + (−0.5)(−0.14224) + (0.5)(0.09799) + (1.5)(−0.02881) = −0.10956 + 0.07112 + 0.04900 − 0.04322 = **−0.03266**; slope **−0.006532** → **r = 0.9935**; fitted level e^6.08047 = **437**.
Log-linear on the last **three** (383, 487, 429): slope = (0.11789 − 0.00446)/2 = +0.056715 → **r = 1.0583**; fitted level e^6.12264 = **456**.
Geometric mean weekly ratio over the last **eight** weekly steps (640 → 429): ln(0.670313) = −0.40014, /8 = −0.05002 → **0.9512/week**.
Over the last **four** steps (572 → 429): ln(0.75) = −0.287682, /4 = −0.071921 → **0.9306/week**.
Matched-window ratios, free of any estimate: **Mon–Fri** 326 (09-28…10-02) → 311 (10-05…10-09) = **0.954**; **Mon–Sat** 428 (09-28…10-03) → 375 (10-05…10-10) = **0.876**; trailing-7 477 (09-27…10-03) → 434 (10-04…10-10) = **0.910**; Sunday-week 487 → 429 = **0.881**.

Residual scatter about the five-week log-linear: fitted ln at x = 0…4 are 6.25212, 6.19708, 6.14204, 6.08700, 6.03196; residuals +0.09702, −0.03377, −0.19401, +0.10126, +0.02950; Σ² = 0.009413 + 0.001140 + 0.037640 + 0.010254 + 0.000870 = **0.059317** on 3 df → s = **0.1406** in logs. That is up from 0.1145 last round — the 383 → 487 → 429 whipsaw is real reporting noise.

So the top-down estimators span **r ≈ 0.876 to 1.058**, with five of six below 1 and a centre of gravity near **0.95**. The entire spread between 0.876 and 0.954 is attributable to a single day: Saturday 10-03 at 102 versus Saturday 10-10 at 64.

### 5.4 Provincial decomposition — Ituri easing, North Kivu flat on more testing

| province | 7 d to 09-26 | 7 d 09-27…10-03 | **7 d 10-04…10-10** | ratio | samples/day (prev → now) | positivity (prev → now) |
|---|---|---|---|---|---|---|
| Ituri | 242 | 272 | **212** | **0.779** | 197.2 → 177.6 | 18.17% → 17.06% |
| North Kivu | 121 | 173 | **187** | **1.081** | 143.5 → 182.6 | 15.56% → 14.63% |
| Haut-Uélé | ~27 | 26 | **22** | 0.846 | — | — |
| Tshopo | ~5 | 6 | **10** | 1.667 | — | — |
| Bas-Uélé | 0 | 0 | **3** | — | — | — |
| **total** | **395** | **477** | **434** | **0.910** | 371.2 → 403.4 | 16.84% → 15.37% |

**Ituri is easing on every measure**: fewer cases, fewer samples, lower positivity, and its share of cumulative cases drifting down. Its worst day in the window (47 on 10-09) was dominated by 25 community post-mortem confirmations, i.e. deaths entering as cases, not a new chain. Bunia ran 10, 4, 7, 7, 1, 6, 8 over the seven days (1,812 cumulative on 10-10); Rwampara 2, 1, 3, —, 3, 7, 3 (1,131 on 10-10). No Ituri zone is flaring.
**North Kivu is the one province still adding cases, but not intensity**: +20% cases on +27% testing at *lower* positivity, 17 of 34 zones affected and **unchanged since Alimbongo was declared on 10-02** — no new North Kivu zone in eight days, where the previous week added one and widened from six to ten active zones. Butembo ran 5, 3, 3, 3, 4, 2, 2 (297 cumulative on 10-10), a flat, low-level pattern. Its provincial CFR remains the highest in the country (57.3% cumulative on 10-08).
**Elsewhere** is small and noisy: Haut-Uélé 22 (with a 53.8% positivity on 13 samples on 10-10 — a volume artefact, 7 of 13), Tshopo 10, Bas-Uélé 3 with one newly affected zone on 10-08.

### 5.5 Forward build and chosen central path

**Base level.** I take **L = 432/week**, the blend of the anchor trailing-7 (10-04…10-10 = **434**) and the estimated week ending 10-11 (**429**). Both are post-10-03, so neither is contaminated by the one derived day; they agree to 1%.

**Scenario mixture (top-down).** Three coherent stories about the *sustained* weekly factor from L = 432:

| scenario | weight | r path | W1, W2, W3, W4 |
|---|---|---|---|
| A. Decline resumes at roughly the five-week fitted rate (positivity falling on rising volume, Ituri easing, contact pool flat, bed occupancy down to 31%, only one new zone in a week, 18 of 64 zones silent for 21 days) | **0.35** | 0.90, 0.89, 0.88, 0.87 | 389, 346, 305, 265 |
| B. Plateau (the series has oscillated around ~450/week for six weeks; transmission is broad across 46 active zones; burial completion and ring opening are deteriorating; follow-up is still 12 points below threshold) | **0.45** | 1.00, 0.99, 0.98, 0.97 | 432, 428, 419, 407 |
| C. Renewed growth (North Kivu broadening southward, alerts and validated suspects at record levels against a lagging laboratory throughput, burial refusals rising, a closed point of control) | **0.20** | 1.08, 1.06, 1.04, 1.02 | 467, 495, 514, 525 |

Weighted means: W1 = 0.35(389) + 0.45(432) + 0.20(467) = 136.1 + 194.4 + 93.4 = **423.9**; W2 = 121.1 + 192.5 + 98.9 = **412.5**; W3 = 106.6 + 188.6 + 102.9 = **398.1**; W4 = 92.7 + 183.0 + 104.9 = **380.6**. For a right-skewed mixture the median sits a little below the mean: **≈418, 404, 388, 369**.

**Provincial build (bottom-up), from the 7 d to 10-10:**
- **Ituri** 212 at r = 0.95, 0.94, 0.93, 0.92 → **201, 189, 176, 162**. (Measured 0.779, but this province has reversed direction repeatedly; I damp hard toward a mild decline rather than extrapolate a −22% week.)
- **North Kivu** 187 at r = 1.00, 0.99, 0.97, 0.95 → **187, 185, 180, 171**. (Measured 1.081, but the whole increase is testing volume — positivity fell — and no new zone in eight days, so flat then easing.)
- **Haut-Uélé** 22 → **22, 22, 21, 21** (flat; it has run 17–28/week for six weeks).
- **Tshopo** 10 at r = 0.9 → **9, 8, 8, 7**.
- **Bas-Uélé** 3 → **3, 3, 3, 3**.
Build totals: 201+187+22+9+3 = **422**; 189+185+22+8+3 = **407**; 176+180+21+8+3 = **388**; 162+171+21+7+3 = **364**.

**Blend** (simple average of the two routes): (418+422)/2 = 420; (404+407)/2 = 405.5; (388+388)/2 = 388; (369+364)/2 = 366.5. I carry **W(10-18) = 420, W(10-25) = 405, W(11-01) = 388, W(11-08) = 367**.

Implied weekly ratios from L = 432: 420/432 = 1.000 × 0.972; then 405/420 = 0.964; 388/405 = 0.958; 367/388 = 0.946. Geometric mean (367/432)^(1/4): ln(0.849537) = −0.163049, /4 = −0.040762, e^−0.040762 = **0.960/week**. That sits between the five-week fit (0.946) and the four-week fit (0.994), and just above the eight-week geometric mean (0.951).

**Convert the first step to the 8-day +1 window:** Sunday 10-11 (**54**, §5.2) + week to 10-18 (**420**) = **474**.

**Median new cases: 474 (8 days), 405, 388, 367.**
**Median cumulative cases: 8,978 → 9,452 → 9,857 → 10,245 → 10,612.**

Cross-checks:
- Per-day: 474/8 = **59.3**; 405/7 = 57.9; 388/7 = 55.4; 367/7 = 52.4, against the anchor's **62.0/day**. The +1 window runs at 95.6% of the current rate and +4 at 84.5% of it.
- Total +4 increment 1,634 over 29 days = 56.3/day = **90.9%** of the anchor rate.
- Observed 8-day increments ending on the matching day of each week: 8,978 − 8,442 (10-02) = **536**; 8,442 − 7,946 (09-24) = 496; 8,067 − 7,614 (09-18) = 453. My 474 sits inside that range and 11.6% below the latest.
- Sanity bracket: all provinces flat at the current rate for four weeks → 4 × 434 + 54 = **1,790**; all provinces reverting to 0.88/week → 380 + 335 + 295 + 259 + 54 = **1,323**. My 1,634 sits between, nearer the flat end, which is where the stability of the last seven days puts it.

**Why 0.96 and not 0.88.** Four of the raw ratios (0.876, 0.881, 0.910, 0.954) say the week fell. But 0.876 and 0.881 rest entirely on the derived 10-03 value of 102, which is the least reliable number in the window (§4.2); the Mon–Fri ratio, which excludes it, is 0.954; and the post-10-03 dailies show no trend at all over seven days. A median of 0.96 is the honest reading of "flat dailies, falling positivity on rising volume, slowing geographic spread, but a base level that may itself have been inflated by one anomalous day."

**Why not a plateau or a rise.** The positivity evidence is the decisive asymmetry. Last round positivity rose 3.2 points on 10% less testing and I correctly refused to call a decline. This round it has fallen 1.5 points on 9% more testing, in both major provinces, while the contact-follow-up denominator stopped growing and only one new health zone was added. A sustained r ≥ 1 would require all of that to be noise. It is still well inside the band — a sustained 1.00 sits near my `hi50`–`hi60` at +4.

## 6. Deaths (arithmetic)

### 6.1 Weekly deaths and the marginal CFR

| week ending | cum. deaths | weekly new | ratio | marginal CFR (deaths ÷ cases of the same week) |
|---|---|---|---|---|
| 09-06 | 3,226 | 276 | 1.022 | 276/586 = 47.1% |
| 09-13 | 3,510 | 284 | 1.029 | 284/572 = 49.7% |
| 09-20 | 3,732 | 222 | 0.782 | 222/475 = 46.7% |
| 09-27 | 3,924 | 192 | 0.865 | 192/383 = 50.1% |
| 10-04 | 4,148 | **224** (WHO-confirmed) | 1.167 | 224/487 = **46.0%** |
| 10-11 | *(4,368 est.)* | **≈220 est.** (188 observed + 32) | ≈0.982 | 220/429 = **≈51.3%** |

Longer windows at the anchor, far more stable than any single week:
- trailing 7 days (10-04…10-10): 4,336 − 4,114 = **222** deaths on 434 cases = **51.2%**
- trailing 14 days (09-27…10-10): 4,336 − 3,924 = **412** on 862 = **47.8%**
- trailing 21 days (09-20…10-10): 4,336 − 3,732 = **604** on 1,245 = **48.5%**
- trailing 28 days (09-13…10-10): 4,336 − 3,510 = **826** on 1,720 = **48.0%**
- cumulative reported CFR at the anchor: 4,336/8,978 = **48.30%**
- six-week pooled: (276+284+222+192+224+220)/(586+572+475+383+487+429) = 1,418/2,932 = **48.36%**

The weekly marginal CFR has oscillated 46.0–51.3% since early September with **no trend** and a pooled mean of 48.4%. The oscillation is a timing effect: community post-mortem confirmations enter both series on the same day, while intra-CTE deaths lag their own confirmations, so weeks alternate.

**The Sunday-10-11 death estimate.** Sunday deaths and the Mon–Sat totals of the same week: 51/225 = 0.2267; 35/249 = 0.1406; 33/189 = 0.1746; 23/169 = 0.1361; 34/190 = 0.1789. Mean **0.1714**; × 188 = **32.2**. The CFR route would give 54 × 0.487 = 26, but Sundays in this series carry an unusually high marginal CFR (62%, 60%, 54%, 47%, 58% over the five weeks — mean 56%), because Sunday reporting is dominated by community post-mortem confirmations. I carry **31**, a mild compromise (31/54 = 57%, squarely in the Sunday range).

**Drivers, both directions.**
*Upward:* North Kivu's share of national cases rose from 36.3% (173/477) to **43.1%** (187/434), and its cumulative CFR (57.3%) is 11 points above Ituri's (46.3%); a 6.8-point mix shift adds about 0.068 × 0.110 = **+0.75 pt** to the national marginal, other things equal. Death-based ascertainment remains dominant (26 of 37 community on 10-07; 30 of 40 on 10-09; 13 of 21 on 10-10). Burial completion fell to 52.5–64.8% with named refusals.
*Downward:* bed pressure eased further (Ituri occupancy 30.6–35.5%, admissions ≈ exits); recoveries rose 2,213 → 2,356 over the eight days; Ituri's unswabbed bodies (23–32 per day on the worst days) remove deaths as well as cases from the numerator.
*Counter-evidence to the mix argument:* the **measured** 7-day provincial marginals were the reverse of the cumulative ones — North Kivu 83 deaths on 187 cases = 44.4%, Ituri 122 on 212 = 57.5% — which is why I let the mix shift move the national marginal by only a fraction of a point.

I take marginal CFRs of **0.487, 0.486, 0.485, 0.484** — essentially the realised 21-day value (48.5%), a hair above the 28-day (48.0%) to acknowledge the North Kivu mix shift, held well below the latest trailing-7 (51.2%) because single weeks of this ratio oscillate 46–51% around a stable ~48.4% mean, and drifting down by 0.1 pt per week for the easing bed pressure. This is essentially unchanged from last round's 0.488/0.486/0.484/0.483, which the realised data vindicated (§8).

450 is not used; the arithmetic is:
- 420 × 0.487 = 204.5 → 205; **+1 = 31 + 205 = 236** over 8 days.
- 405 × 0.486 = 196.8 → **197**
- 388 × 0.485 = 188.2 → **188**
- 367 × 0.484 = 177.6 → **178**

**Median new deaths: 236 (8 days), 197, 188, 178.**
**Median cumulative deaths: 4,336 → 4,572 → 4,769 → 4,957 → 5,135.**

Cross-checks:
- Per-day: 236/8 = **29.5**, against the anchor trailing-7 of 222/7 = **31.7/day** — 93% of the current death rate, slightly below the case ratio of 95.6%, as the marginal CFR drifts.
- Seven-day-equivalent death path: 236 × 7/8 = 207, then 197, 188, 178 — weekly ratios against the 220 estimated for the week to 10-11 of 0.939, 0.953, 0.953, 0.947, i.e. a death curve tracking the case curve at ~0.95/week, as it must when the marginal CFR is flat.
- Implied cumulative reported CFR: 4,572/9,452 = **48.37%**; 4,769/9,857 = **48.38%**; 4,957/10,245 = **48.38%**; 5,135/10,612 = **48.39%** — a shade above the anchor's 48.30%, as it must be while the marginal (~48.6%) slightly exceeds the cumulative. Every value sits inside the observed weekly marginal range (46.0–51.3% since September) and far below the resolved-outcome ratio 4,336/(4,336 + 2,356) = **64.8%** at the anchor.
- Total +4 death increment 799 on 1,634 cases = **48.9%**, consistent with the chosen marginals.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,&nbsp;&nbsp; k = 1…4

with m_k the medians of §5.5/§6.1 and three independent standard-normal shocks:
- **ξ, σ_L = 0.070** — uncertainty in the *current level* (432/week), shared identically by all four horizons. Lowered from 0.075 last round because (i) the anchor rests on seven consecutive fully-reconciled reporting days running at 58–69/day, (ii) WHO SR21 independently reproduces the week ending 10-04 (487 / 224) to the unit — the first external cross-check in three rounds, and (iii) only **one** day of the +1 window is estimated this time (Sunday 10-11) rather than two. Not lowered further, because 10-03 is derived rather than printed and two of the last seven days had incomplete provincial alert reporting.
- **ε, σ_r = 0.090** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. A 90% interval on r of 0.960 × exp(±1.645 × 0.090 × 1.10) = 0.960 × exp(±0.16286) = **[0.816, 1.130]**, which brackets every estimator in §5.3: the Mon–Sat ratio (0.876), the Sunday-week ratio (0.881), the trailing-7 ratio (0.910), the five-week fit (0.946), the Mon–Fri ratio (0.954), the four-week fit (0.994) and the three-week fit (1.058). Lowered slightly from 0.095 because the *direction* is less contested than a week ago — five of six estimators are below 1 and the laboratory signal now points the same way — but only slightly, because the weekly series whipsawed ±25% in the last two weeks.
- **η_k, σ_obs = 0.105** — independent week-to-week observation noise. **Raised** from 0.095, sized from the 0.1406 log residual scatter about the five-week trend (§5.3), of which part is trend curvature already captured by ε. The raise is earned: a missing sitrep (N°142), two parser-failed days, and two days on which provinces did not transmit alert data all occurred inside the last fortnight.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. At the model σ the correlation between the +1 and +4 log-increments is about (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.004900 + 0.032400)/(0.15500 × 0.38148) = 0.037300/0.059129 ≈ **0.63**, rising to ~0.93 between +3 and +4. In words: a path that is high at +1 is very likely high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window** — a week that comes in high does not make the following week more likely to come in low. That is a deliberately band-widening choice, since the historical lag-1 autocorrelation of weekly log-ratios is mildly negative, but eight steps cannot support modelling it.

Per-horizon log-sd for `new`, σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = 0.004900 + 0.011025 = 0.015925 and σ_r² = 0.008100:
- k=1: √(0.015925 + 0.008100) = √0.024025 = **0.15500**
- k=2: √(0.015925 + 0.032400) = √0.048325 = **0.21983**
- k=3: √(0.015925 + 0.072900) = √0.088825 = **0.29803**
- k=4: √(0.015925 + 0.129600) = √0.145525 = **0.38148**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs²):
- +2 (m = 474, 405; Σ = 879; w = 0.53925, 0.46075): Σwk = 1.46075, (Σwk)² = 2.13379, Σw² = 0.50308 → √(0.004900 + 0.017284 + 0.005546) = √0.027730 = **0.16652**
- +3 (Σ = 1,267; w = 0.37411, 0.31965, 0.30624): Σwk = 1.93212, squared 3.73310, Σw² = 0.33592 → √(0.004900 + 0.030238 + 0.003704) = √0.038842 = **0.19708**
- +4 (Σ = 1,634; w = 0.29009, 0.24786, 0.23745, 0.22460): Σwk = 2.39657, squared 5.74356, Σw² = 0.25241 → √(0.004900 + 0.046523 + 0.002783) = √0.054206 = **0.23282**
- +1 is identical to `new`.

Every σ is then inflated by **1.10** for model misspecification, and σ_hi = 1.10 × σ_lo gives a **right-skewed** distribution (upside risks — a laboratory catch-up batch, a new ignition, a backlog release — are fatter than downside ones). Final σ:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.1705 / 0.1876 | 0.2418 / 0.2660 | 0.3278 / 0.3606 | 0.4196 / 0.4616 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.1705 / 0.1876 | 0.1832 / 0.2015 | 0.2168 / 0.2385 | 0.2561 / 0.2817 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked example (cases `new` +4, m = 367): lo90 = 367 × exp(−1.6449 × 0.41963) = 367 × exp(−0.690251) = 367 × 0.50145 = 184.0 → **184**; lo50 = 367 × exp(−0.6745 × 0.41963) = 367 × exp(−0.283041) = 367 × 0.75349 = 276.5 → **277**; hi50 = 367 × exp(0.6745 × 0.46159) = 367 × exp(0.311342) = 367 × 1.36523 = 501.0 → **501**; hi90 = 367 × exp(1.6449 × 0.46159) = 367 × exp(0.759269) = 367 × 2.13668 = 784.2, then bumped to **835** (below).

**The hi90 bump.** At every horizon the strict lognormal 95th percentile is raised by 5.0% (+1), 5.5% (+2), 6.0% (+3) and 6.5% (+4) to carry *discrete* upside events the lognormal cannot: a laboratory catch-up batch (still plausible — §4.4 shows ~490 validated suspects/day against ~403 samples analysed/day on complete-coverage days), a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day), a repeat of the 10-03 pattern in which a missing sitrep pushes two days into one, or a new ignition on the Butembo–Lubero axis. Cases `new`: 645→**678**, 627→**662**, 702→**744**, 784→**835**. Cases `cumulative` increment: 1,224→**1,292**, 1,876→**1,989**, 2,597→**2,766** (the +1 cumulative uses the same 678).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and every quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 358+272 = 630 | **650** | ✓ ≥ |
| cases lo10 at +2 | 464+393 = 857 | **859** | ✓ ≥ |
| cases hi10 at +2 | 485+419 = 904 | **902** | ✓ ≤ |
| cases median at +2 | 474+405 = 879 | **879** | ✓ = |
| cases lo10 at +3 | 464+393+372 = 1,229 | **1,233** | ✓ ≥ |
| cases hi10 at +3 | 485+419+406 = 1,310 | **1,306** | ✓ ≤ |
| cases lo90 at +4 | 358+272+226+184 = 1,040 | **1,072** | ✓ ≥ |
| cases lo10 at +4 | 464+393+372+348 = 1,577 | **1,582** | ✓ ≥ |
| cases median at +4 | 474+405+388+367 = 1,634 | **1,634** | ✓ = |
| cases hi50 at +4 | 538+485+495+501 = 2,019 | **1,976** | ✓ ≤ |
| cases hi90 at +4 | 678+662+744+835 = 2,919 | **2,766** | ✓ ≤ |
| deaths lo10 at +2 | 231+191 = 422 | **422** | ✓ ≥ (equality) |
| deaths lo10 at +4 | 231+191+180+169 = 771 | **772** | ✓ ≥ |
| deaths hi10 at +4 | 242+204+197+189 = 832 | **829** | ✓ ≤ |
| deaths hi90 at +4 | 344+329+369+414 = 1,456 | **1,387** | ✓ ≤ |

The margin is 1–5 units at the inner quantiles and 150–200 at the outer ones — exactly the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (8,978 + 358 = 9,336 … 8,978 + 678 = 9,656; 4,336 + 175 = 4,511 … 4,336 + 344 = 4,680).

### 7.3 Deaths

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = 0.060 (+1), 0.072, 0.084, 0.095 (+4) for `new`, and 0.060, 0.066, 0.072, 0.078 for the `cumulative` increment (the CFR error averages across weeks). That corresponds to a 90% range on the marginal CFR of about **0.44–0.54 at +1** widening to **0.41–0.57 at +4** — against an observed weekly range of 46.0–51.3% since September, measured provincial marginals of 57.5% (Ituri) and 44.4% (North Kivu) in the latest window, and North Kivu's 57.3% cumulative. Combined σ (before the 1.10 skew factor, which is applied to give σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.1828 / 0.2011 | 0.2545 / 0.2799 | 0.3406 / 0.3747 | 0.4324 / 0.4757 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.1828 / 0.2011 | 0.1970 / 0.2168 | 0.2308 / 0.2539 | 0.2701 / 0.2971 |

The hi90 bump for deaths uses the same per-horizon factors: 328→**344**, 312→**329**, 348→**369**, 389→**414** on `new`; 618→**653**, 943→**1,000**, 1,302→**1,387** on the cumulative increment.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **48.32%–48.47%**; +2 **48.29%–48.58%**; +3 **48.26%–48.66%**; +4 **48.24%–48.73%**. The whole grid sits within half a point of the anchor's 48.30%, inside the observed weekly marginal range, and well below the 64.8% resolved-outcome ratio. Mismatched corners (low deaths with high cases → 41.3%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **320 → 390 → 518 → 651**; `cumulative` **320 → 642 → 1,102 → 1,694**. As fractions of the median: `new` 0.68 → 0.96 → 1.34 → 1.77; `cumulative` increment 0.68 → 0.73 → 0.87 → 1.04. Deaths, 90% `new` widths: **169 → 199 → 262 → 327**.

- **+1 is the tightest**, both absolutely and relatively: the anchor is three days old, ten reporting days close exactly against the sitrep narratives (including the three blank days, reconstructed and checked), the laboratory positives reconcile to the unit with the confirmed cases in both major provinces (so no batch is pending), WHO independently reproduces the week ending 10-04, and most of the confirmations landing in the next eight days come from infections that have already occurred. It is **tighter than last round's +1** in relative terms (0.68 of the median against 0.67 — essentially the same, on an 8-day rather than a 9-day window, so tighter per day) because only one day of the window is estimated instead of two.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: the Mon–Sat ratio says 0.88, the five-week fit 0.946, the Mon–Fri ratio 0.954, the four-week fit 0.994, the three-week fit 1.058. Four weeks of the 0.88-vs-1.06 disagreement is a factor of (1.06/0.88)⁴ = 2.10; my +4 `new` 90% band spans a factor of 835/184 = 4.54 once observation noise and the discrete-event bump are added.
- **Slightly narrower than last round at the long horizons, in relative terms.** Last round's +4 `cumulative` 90% width was 2,011 on a median increment of 1,881 (ratio 1.07); this round it is 1,694 on 1,634 (ratio **1.04**). The small narrowing is earned by the return of an independent WHO weekly cross-check, by seven consecutive days at a near-constant daily level, and by a laboratory signal that now agrees with the direction of the median rather than contradicting it. It is only a small narrowing because σ_obs had to rise.

## 8. Scoring the previous round

`forecasts/numbers/2026-10-06_v2.csv` was issued from anchor **2026-10-02 (8,442 / 4,080)** with horizon +1 = **2026-10-11** over 9 days (10-03…10-11). The repo now runs to 10-10, so **eight of the nine days are realised**: cases **+536**, deaths **+256** (cumulative 8,978 / 4,336). Adding the Sunday-10-11 estimates of §5.2/§6.1 (54 cases, 31 deaths) gives an estimated realisation of **≈590 cases / ≈287 deaths**, cumulative **≈9,032 / ≈4,367**.

| target | prior median | prior 10% band | prior 50% band | prior 90% band | realised (8 d) | est. full 9 d | verdict |
|---|---|---|---|---|---|---|---|
| DRC new cases, 10-03→10-11 | **582** | 570–596 | 519–660 | 441–830 | **536** | **≈590** | **inside the central 10% band** |
| DRC cases cumulative 10-11 | **9,024** | 9,012–9,038 | 8,961–9,102 | 8,883–9,272 | 8,978 | **≈9,032** | **inside the central 10% band** |
| DRC new deaths, 10-03→10-11 | **288** | 282–295 | 255–329 | 214–419 | **256** | **≈287** | **inside the central 10% band** |
| DRC deaths cumulative 10-11 | **4,368** | 4,362–4,375 | 4,335–4,409 | 4,294–4,499 | 4,336 | **≈4,367** | **inside the central 10% band** |
| Marginal CFR call (0.488 at +1) | — | — | — | — | 256/536 = **47.8%** | 287/590 = **48.6%** | **within 0.1–1.0 pt** ✓ |
| Week to 10-04 (estimated at 453) | — | — | — | — | **487** (WHO-confirmed) | — | 7.0% low |
| Weekend 10-03+10-04 (estimated 127 cases / 66 deaths) | — | — | — | — | **161 / 68** | — | cases 21% low; deaths 3% low |

**The round was a bullseye on every one of the four scored targets** — all four point estimates fall inside the issued central 10% interval, the tightest band in the file. That is the best outcome of the eleven rounds so far, and it follows the worst (09-29, which failed low by ~22%).

**Diagnosis of what worked and what did not.**
1. **The structural change worked.** Replacing a single damped rate with an explicit weighted mixture over "rebound / plateau / resumed decline" produced a median (0.980/week) that was almost exactly right, even though no individual scenario was. I keep that construction unchanged.
2. **Taking the raw current level (453) rather than the fitted level (406) was right.** The fitted level would have put the +1 median near 530 and missed low again.
3. **The marginal CFR anchored on the 14- and 21-day realised ratios was right** (0.488 against a realised 47.8–48.6%). I keep that anchoring rule.
4. **The weekend day-of-week estimator failed.** It put 10-03+10-04 at 127 cases against a realised 161 — 21% low — because SitRep N°142 was never published and an unusual volume landed on those two days. The error was *offset* inside the +1 window by a lower-than-expected week 10-05…10-11, which is partly luck. The lesson is that the day-of-week estimator is unreliable precisely when a reporting day is missing.
5. **The week-to-10-04 estimate (453) was 7% low** for the same reason.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 inside the 50% band on every target; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; **10-06 inside the central 10% band on every target**.

**What I changed as a result.**
- **Kept** the scenario-mixture median construction, the raw-current-level rule, and the long-window CFR anchoring — all three were vindicated.
- **Re-weighted the scenarios** from (rebound 0.25 / plateau 0.45 / decline 0.30) to (**growth 0.20 / plateau 0.45 / decline 0.35**), moving the median weekly factor from 0.980 to **0.960**. The rebound did not persist: the estimated week to 10-11 (429) is 12% below the week to 10-04 (487), the positivity signal has reversed, and only one new health zone was added in the week.
- **Reduced the exposure to the day-of-week estimator**, which is the component that failed. The +1 window this round contains **one** estimated day (Sunday 10-11) instead of two, and it is the most regular day of the week; its contribution to the +1 median is 54 of 474 = 11%, against 127 of 582 = 22% last round.
- **Lowered σ_L from 0.075 to 0.070 and σ_r from 0.095 to 0.090**, because an independent WHO weekly cross-check has returned, the post-anchor dailies are exceptionally stable, and five of six rate estimators now agree on the sign.
- **Raised σ_obs from 0.095 to 0.105**, because the realised fortnight contained a missing sitrep, two parser-failed days and two days of incomplete provincial alert reporting — pure reporting noise that the previous σ_obs under-sized.
- **Added the laboratory-direction test as a formal input to the median** rather than only to the narrative: positivity change per unit of volume change now sets the sign of my deviation from the raw weekly ratio (§4.3, §5.5).

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul and now 3 Oct; consolidated totals absorbed every gap, so gaps shift timing not level. I assume that continues, and I assume the 10-07/10-08 parser failures are not repeated in a way that changes the level (they did not, since 10-09 closed exactly).
- **8,978 / 4,336 belongs to reporting day 2026-10-10**, verified three ways (CSV row; metadata `insp_fallback` for SitRep N°149; the N°149 narrative's 64 new cases and 21 new deaths against the 10-09 row).
- **The reporting week ending 2026-10-11 is 6/7 observed.** The Sunday estimate of 54 cases / 31 deaths rests on multipliers from five weeks spanning 0.113–0.163 (cases) and 0.136–0.227 (deaths). If Sunday 10-11 comes in at 40 or 70, the +1 median is wrong by ∓14 — comfortably inside the 10% band, which is 32 wide.
- **2026-10-03 = 102 cases / 34 deaths is derived, not printed.** It is corroborated provincially and by WHO's weekly total for the week ending 10-04, and it does not enter my forward base level (which starts at 10-04).
- All seven provinces continue to be counted inside the national total as they are at the anchor; South Kivu contributes nothing.
- Positive re-samplings continue to be excluded from "new confirmed cases".
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The ERVEBO campaign in the repository stands at **8,497 persons vaccinated across 15 health zones in five provinces (Bas-Uélé, Tshopo, Kinshasa, Ituri, Sud-Ubangi) as of 4 October 2026** (`pharma_summary.json` l. 7433, 7436) — concentrated in the *low-incidence* provinces, with **North Kivu, the source of 43% of current cases, not covered at all**. Vaccination in Ituri has been **suspended pending resupply** since 30 September, Bas-Uélé's provincial stock was **exhausted from 8 October** at 1,500 vaccinated of a 13,202 target, and Haut-Uélé's newly launched campaign had reached 399 persons by 10 October. WHO's 4 October statement records continuing evaluation of BDBV-specific candidates and a 2,000-dose observational study among healthcare workers in Bunia launched 20 September. On population-level arithmetic alone, a few thousand vaccinated workers concentrated outside the epicentre cannot shift a ~430-case/week national curve by 2026-11-08. I record this as a **null effect within the window** — not as an assumption that such interventions are absent or ineffective, only that the evidence does not support a measurable effect on reported counts at these horizons.
- **Non-pharmaceutical effects are supported and, on net, mildly favourable this round — and are already embedded in the observed data.** Contact follow-up recovered from 73.1% to ~83% with a contact pool that stopped growing; laboratory volume rose 9%; bed occupancy fell to 31%; geographic spread slowed to one new zone in a week; 18 of 64 affected zones reported no case in 21 days. Working the other way, and also already in the measured 434: ring opening swinging 52–91%, burial completion at 53–65% with named community refusals, a point of control closed since a fatal security incident, and follow-up still 12 points below the 95% threshold. I do not credit or debit any of these a second time on top of the observed data; together they are the reason my median declines gently rather than either resuming the September decline or plateauing.
- The medevacked case in Europe and the single Kenyan exportation stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **Whether the week ending 10-04 (487) or the week ending 10-11 (≈429) is the better description of the current level.** They differ by 12%, and the difference rests largely on one derived day. I split it by taking the post-10-03 base (432) but keeping the median factor at 0.96 rather than the 0.88 the raw weekly ratio implies.
- **The 10-03 value itself.** No sitrep, no laboratory record, no provincial narrative for that day exists in the repo; 102 is an arithmetic residual. It is the single largest unverified number in this analysis.
- **North Kivu's trajectory.** Its weekly path (242, 144, 116, 173, 187) has reversed direction three times in five weeks. Cases are up 20% but entirely on 27% more testing with lower positivity, and no new zone in eight days. I carry it flat then easing; anything from 0.85 to 1.25 is consistent with its own history.
- **Whether the laboratory signal is a true intensity signal or a composition change.** Positivity fell while volume rose, which normally means the tested population is less selected. If the extra samples are instead being drawn from the same high-yield pool, the inference weakens. I cannot separate the two from aggregate counts, and I did not attempt to.
- **The laboratory bottleneck.** ~490 validated suspected cases per day against ~403 samples analysed per day on complete-coverage days means some confirmations are being deferred. I cannot size the deferred volume, whether it will be released as a batch, or whether it is instead absorbed by clinical de-escalation. It sits in the upper tail only.
- **Incomplete provincial alert reporting on 10-08 and 10-10** (Ituri and Sud-Ubangi transmitted nothing on 10-10). I cannot tell whether the associated case counts were also affected; the daily case totals on those days (58 and 64) look normal, so I assume not, but this is an assumption.
- **The Sunday-10-11 estimate**, which carries 11% of the +1 median (§5.2).
- **Whether reported cases are now capped below true incidence.** Alerts +33%, validated suspects +23%, samples analysed +9%: the funnel is growing faster than throughput. I forecast the **reported** series, so I do not adjust the median for this; it is part of why the distribution is right-skewed.
- **Sub-national forecasts.** The provincial and health-zone decomposition builds the national path; no sub-national number is published. Haut-Uélé reports irregularly (0 cases on 10-06, 7 on 10-10 from 13 samples), and the boundary between "no case" and "no report" in Bas-Uélé, Tshopo and Sud-Ubangi is unresolved.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With a majority of confirmed deaths ascertained post-mortem in the community (26 of 37 on 10-07; 30 of 40 on 10-09), burial completion at 53–65%, contact follow-up at ~83% and ring opening at 52–91%, reported counts remain a lower bound on infections, and the reported CFR (48.30% cumulative; 64.8% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 8-day bridging interval** 2026-10-11 … 2026-10-18 (`days_from_anchor` = 8); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 15 / 22 / 29).
- Cumulative quantiles ≥ anchor (8,978 cases, 4,336 deaths) at every quantile and horizon — the minima are 9,336 and 4,511 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 9,336 ≤ 9,628 ≤ 9,865 ≤ 10,050; cases hi90 9,656 ≤ 10,270 ≤ 10,967 ≤ 11,744; deaths lo90 4,511 ≤ 4,649 ≤ 4,761 ≤ 4,848; deaths hi90 4,680 ≤ 4,989 ≤ 5,336 ≤ 5,723).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 8,978+358 = 9,336 … 8,978+678 = 9,656; deaths 4,336+175 = 4,511 … 4,336+344 = 4,680.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 rows; header matches the specification exactly; `country` = DRC on every row.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited with its line reference in §1. All arithmetic in §3–§7 was done by hand and is shown.
