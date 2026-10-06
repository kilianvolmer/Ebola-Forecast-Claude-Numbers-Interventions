# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-10-06 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-10-06T06:00Z
**Output CSV:** `forecasts/numbers/2026-10-06.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — the trend has turned.** For three weeks this series declined at an almost constant ~0.81/week. In the week since my last round it has **re-accelerated**: the national trailing-7 confirmed-case count bottomed at **375 on 2026-09-25** and has risen every day since to **453 on 2026-10-02** (+20.8%), and on the matched Monday–Friday window the count went **256 → 326 (×1.273)**. The rise is **not** a testing artefact: national sample volume *fell* ~10% per day while pooled positivity *rose* from 13.8% to 16.8%, with positivity up in both major provinces. Alerts are up ~10% and validated suspected cases ~25%. It is also not a backlog dump — nothing in the repository records a reclassification, harmonisation or database integration in the window, and every daily total closes exactly against the INSP narrative. I therefore move the median weekly factor from last round's **0.896** to **≈0.98** — a near-plateau with a mild decline — and widen the rate uncertainty substantially (90% interval on the sustained weekly factor ≈ **[0.82, 1.20]**). Deaths are carried at a marginal CFR of **~48.5%**, essentially the 14- and 21-day realised values.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths, 2026-05-14 → **2026-10-02** (last row `DRC,2026-10-02,8442,4080,2213,,,846,`). Every day 2026-09-20 → 2026-10-02 is present for both cases and deaths. The `national_cumulative_recovered_cases` parse failures I flagged last round (70/56/43 on 09-23/24/25) have been **corrected upstream** — the column now reads 1966/2001/2033 and runs monotonically to 2,213 on 10-02 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. All seven GitHub column feeds were downloaded this run; cases and deaths both have `latest_date: 2026-10-02`, `latest_value` **8442** and **4080** respectively. `insp_fallback` for 2026-10-01 → SitRep **N°141** (`insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`), with only the suspected-case columns missing. No conflict or override touches any date after 2026-08-29 |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo: **INSP SitRep N°141** (file `2026-10-01_n141_INSP_report.pdf`, screened 2026-10-05) and daily INSP files through 2026-10-01; **Africa CDC through 2026-10-02** (screened 2026-10-06). The newest AfroWHO/WHO external situation report in the repo is still **data as of 2026-09-20 (SR19)** — there is no newer WHO weekly, so WHO's independent cross-check stops a fortnight before the anchor |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 953) with the daily narrative for SitReps **N°135 → N°141** (reporting days 26 September – 2 October), including the provincial split of each day's new cases and the community/intra-CTE split of each day's deaths; Ituri provincial record (l. 1906); North Kivu provincial record (l. 5840); health-zone records for Mandima (l. 15401), Bunia (l. 4095), Rwampara (l. 3347), Mongbwalu (l. 2619), Nyankunde (l. 4907), Butembo (l. 6428), Katwa (l. 7066), Bambu (l. 7652), Alimbongo (l. 19975), Mangobo (l. 17385) |
| `data/npi-summaries/npi_summary.json` | **Laboratory volume and positivity by province, day by day to 2 October (l. 3501)** — the decisive evidence this round; alerts, verification and suspect validation (l. 823); contact follow-up (l. 1835); ring opening and decontamination (l. 8615, 14773); isolation/bed occupancy (l. 11958); transit-centre construction (l. 22190) |
| `data/context-summaries/context_summary.json` | Contact follow-up by province through 2 October (l. 5521); safe burials and post-mortem swab coverage (l. 13865, 15118); ring opening and the Bunia strike (l. 15772); provincial case fatality (l. 18781); death-based ascertainment share (l. 18142); front-line provider infections (l. 622); Bas-Uélé and Haut-Uélé treatment-centre gaps (l. 1715); community resistance in North Kivu (l. 19557); INSP's own key messages for 30 September – 2 October (l. 21259); points of entry and traveller volumes (l. 16459) |
| `data/pharma-summaries/pharma_summary.json` | Bed occupancy and admissions/exits by province (l. 2245); ERVEBO vaccination totals and stock-outs (l. 7213, 7216); the WHO-sponsored therapeutic trial at a single treatment centre (l. 4691, 3379); Bas-Uélé treatment-centre and ambulance gap (l. 6749) |
| `reasoning/2026-09-29_numbers-forecast.md` + `forecasts/numbers/2026-09-29.csv` | My previous round, used as a prior and scored in §8 |

Latest authoritative report in repo: **INSP SitRep N°141, reporting day 2026-10-02**. Latest Africa CDC: **2026-10-02** (SitRep No. 132). Latest WHO weekly: **SR19, data as of 2026-09-20**.

**Safety boundary.** I used only population-level surveillance aggregates — counts, positivity percentages, alert and contact-follow-up coverage, bed occupancy, burial coverage — and the high-level statement that no pharmaceutical intervention is operating at a scale capable of bending the national curve inside the window. I did not retrieve, restate or reconstruct any laboratory, sampling, diagnostic, pathogen-handling, clinical-treatment, dosing or trial-protocol detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate and ignored the rest.

## 2. Frame

**Day-of-week check.** 2026-01-01 is a Thursday. Day-of-year for 2026-10-02 = 31+28+31+30+31+30+31+31+30+2 = 275; (275−1) mod 7 = 274 mod 7 = 1; Thu+1 = **Friday**. doy(10-06) = 279; 278 mod 7 = 5; Thu+5 = **Tuesday** ✓ (matches the runtime contract). doy(10-11) = 284; 283 mod 7 = 3 → **Sunday** ✓; 10-18, 10-25 and 11-01 follow at +7 ✓.

**Anchor.** `anchor_date` = **2026-10-02**, the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **8,442 confirmed cases** and **4,080 confirmed deaths**.

The CSV is one day ahead of the newest screened INSP PDF (N°141 covers reporting day 10-01, cases 8,376 / deaths 4,042), because the GitHub feed carries 10-02 directly; the spread summary's narrative for SitRep N°141 as recorded in the repo in fact describes **reporting day 2 October**, 66 new confirmed cases and cumulative **8,442 / 4,080**, so the two agree (`spread_summary.json` l. 953: *"8,442 confirmed cases and 4,080 confirmed deaths (case fatality 48.3%) with 2,213 people recovered; of 323 samples analysed, 66 were positive"*). Reported cumulative CFR 4,080/8,442 = **48.33%**, matching INSP's printed 48.3% ✓.

**Horizons.** The first four Sundays strictly after 2026-10-06:

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-10-11 | **9** | 10-03 … 10-11 inclusive — a **bridging interval of 9 days**: Saturday 10-03 and Sunday 10-04 (which close the current, partly observed reporting week) plus the complete week 10-05…10-11 |
| +2 | 2026-10-18 | 16 | the 7 days 10-12 … 10-18 |
| +3 | 2026-10-25 | 23 | the 7 days 10-19 … 10-25 |
| +4 | 2026-11-01 | 30 | the 7 days 10-26 … 11-01 |

`cumulative` = the reported cumulative count on `horizon_date`.

## 3. Pipeline closure and provincial reconciliation

Every day 2026-09-26 → 2026-10-02 is present in the CSV with a matching INSP narrative in `spread_summary.json` l. 953. Daily new cases and the provincial split:

| day | SitRep | cum. cases | new | Ituri | N. Kivu | H.-Uélé | Tshopo | cum. deaths | new (community + intra-CTE) |
|---|---|---|---|---|---|---|---|---|---|
| 09-26 (Sat) | N°135 | 8,067 | 78 | 57 | 17 | 3 | 0 | 3,901 | 49 (34+15) |
| 09-27 (Sun) | N°136 | 8,116 | 49 | 27 | 18 | 4 | 0 | 3,924 | 23 (18+5) |
| 09-28 (Mon) | N°137 | 8,171 | 55 | 36 | 12 | 5 | 2 | 3,954 | 30 (17+13) |
| 09-29 (Tue) | N°138 | 8,224 | 53 | 32 | 17 | 4 | 0 | 3,982 | 28 (22+6) |
| 09-30 (Wed) | N°139 | 8,300 | 76 | 43 | 31 | 2 | 0 | 4,018 | 36 (28+8) |
| 10-01 (Thu) | N°140 | 8,376 | 76 | 49 | 23 | 3 | 1 | 4,042 | 24 (19+5) |
| 10-02 (Fri) | N°141 | 8,442 | 66 | 28 | 33 | 3 | 2 | 4,080 | 38 (22+16) |

Checks:
- Every daily split sums to its national total: 09-27 27+18+4 = 49 ✓; 09-30 43+31+2 = 76 ✓; 10-02 33+28+3+2 = 66 ✓ (Bas-Uélé and Sud Ubangi notified nothing in the window).
- Every death split sums: 18+5 = 23 ✓; 17+13 = 30 ✓; 22+6 = 28 ✓; 28+8 = 36 ✓; 19+5 = 24 ✓; 22+16 = 38 ✓.
- Six-day totals 09-27…10-02: cases 49+55+53+76+76+66 = **375**, and 8,442 − 8,067 = **375** ✓ exact. Deaths 23+30+28+36+24+38 = **179**, and 4,080 − 3,901 = **179** ✓ exact.
- Provincial six-day totals: Ituri 27+36+32+43+49+28 = **215**; North Kivu 18+12+17+31+23+33 = **134**; Haut-Uélé 4+5+4+2+3+3 = **21**; Tshopo 0+2+0+0+1+2 = **5**. Sum 215+134+21+5 = **375** ✓.
- Against the printed provincial cumulatives: Ituri was 6,155 on 09-26 and INSP prints **6,342 on 10-01** (`spread_summary.json` l. 1906); 6,155 + (27+36+32+43+49) = 6,155 + 187 = **6,342** ✓, and +28 on 10-02 gives **6,370**. North Kivu was 1,523 on 09-26 and INSP prints **1,624 on 10-01** (l. 5840); 1,523 + (18+12+17+31+23) = 1,523 + 101 = **1,624** ✓, +33 gives **1,657**.
- **The laboratory positives reconcile to the unit with the confirmed cases.** From `npi_summary.json` l. 3501, provincial positives 09-27…10-02 are Ituri 27, 36, 32, 43, 49, 28 = **215** and North Kivu 18, 12, 17, 31, 23, 33 = **134** — identical to the case counts above. There is no laboratory batch waiting to land.

**No independent WHO cross-check this round.** The newest WHO external situation report in the repo is SR19 (data as of 2026-09-20), which I reconciled exactly last round. Africa CDC's SitRep No. 132 (reporting day 2 October) independently confirms **Alimbongo (North Kivu)** as the single newly affected health zone of the day, with 4 confirmed cases including 2 deaths, taking the DRC count to **64 affected health zones**, North Kivu to 17 of 34 (`spread_summary.json` l. 19975). INSP's own count on 10-01 is **63 of 167 (37.7%)** (l. 1906). The two counters use different denominators and I do not reconcile them.

## 4. Reporting artefacts identified and how they were handled

**4.1 The current reporting week is 5/7 observed.** 10-02 is a Friday, so the reporting week ending Sunday 2026-10-04 is observed for five of seven days (**326 cases, 156 deaths**, 09-28…10-02). I never compare that partial against a full week; it is compared only against the **matched Monday–Friday** window of previous weeks, and the two missing days are estimated with a day-of-week factor (§4.2).

**4.2 Weekend factor, estimated on four complete weeks.** Monday–Friday and Saturday+Sunday totals by Sunday-ending week:

| week ending | Mon–Fri | Sat+Sun | total | weekend/Mon–Fri |
|---|---|---|---|---|
| 09-06 | 422 | 164 (82+82) | 586 | 0.389 |
| 09-13 | 427 | 145 (87+58) | 572 | 0.340 |
| 09-20 | 356 | 119 (58+61) | 475 | 0.334 |
| 09-27 | 256 | 127 (78+49) | 383 | 0.496 |

Mean ratio **0.390**, median 0.365 → multiplier **1.390** (mean), 1.365 (median). Applying the mean to the observed 326: weekend 10-03 + 10-04 ≈ 0.390 × 326 = **127**, and the week ending 10-04 ≈ 326 + 127 = **453**.
*Cross-check by daily factors.* Mon–Fri mean this week = 326/5 = 65.2/day. Saturday/Mon-Fri-mean ratios across the four weeks: 82/84.4 = 0.971; 87/85.4 = 1.019; 58/71.2 = 0.815; 78/51.2 = 1.523 → mean 1.082, median 0.995. Sunday ratios: 82/84.4 = 0.972; 58/85.4 = 0.679; 61/71.2 = 0.857; 49/51.2 = 0.957 → mean 0.866. Taking Saturday ≈ 67 (between the mean and median estimators) and Sunday ≈ 56 gives weekend ≈ **123** and week ≈ **449**. The two estimators agree to 1%; I carry **weekend = 127, week to 10-04 = 453**, which also equals the anchor's trailing-7 exactly (§5.1) — a useful coincidence that makes the bridge arithmetic transparent.
For deaths the weekend/Mon–Fri ratios are 92/184 = 0.500; 73/211 = 0.346; 56/166 = 0.337; 72/120 = 0.600 → mean **0.446**, multiplier 1.446; median 1.42. Taking 1.43 on the observed 156 gives weekend deaths ≈ **66** and the week to 10-04 ≈ **222**.
*Calibration.* Last round the same family of estimators put the week to 09-27 at 380; it realised at **383** — 0.8% low. The round before, the week to 09-20 was estimated at 470 and realised 475 — 1.1% low. At the weekly level this estimator has now been within 3% four rounds running; its day-level spread is much wider (Sunday ratios 0.679–0.972), which is why the +1 band is not as tight as a fully-observed window would warrant.

**4.3 The rebound is NOT a testing artefact — positivity rose while volume fell.** From `npi_summary.json` l. 3501, national samples analysed and positives:

| day | samples | positives | positivity |
|---|---|---|---|
| 09-27 | 270 (Ituri 137, NK 109, HU 21, Tshopo 1, BU 2) | 49 | 18.1% |
| 09-28 | 380 (200, 140, 20, 10, 10) | 55 | 14.5% |
| 09-29 | 328 (175, 124, 21, 6, 2) | 53 | 16.2% |
| 09-30 | 474 (209, 230, 18, 10, 7) | 76 | 16.0% |
| 10-01 | 452 (291, 142, 8, 11) | 76 | 16.8% |
| 10-02 | 323 (171, 116, 20, 9; 7 shipped) | 66 | 20.4% |

Six-day totals **2,227 samples, 375 positives = 16.84% on 371.2 samples/day**. The previous full week (09-20…09-26) was **2,902 samples, 395 positives = 13.6% on 414.6/day**; the week before that (09-13…09-19) ~2,480 samples at ~19.0%. So between the last two windows **testing volume per day fell ~10% while positivity rose 3.2 points and confirmed cases per day rose 10.8% (56.4 → 62.5)**. A rise in reported cases achieved on *less* testing cannot be a testing-expansion artefact.
Provincially: **Ituri** 1,183 samples / 215 positives = **18.2%** on 197.2/day, against 1,464 / 242 = 16.5% on 209.1/day — volume down 5.7%, positivity up 1.7 points. **North Kivu** 861 samples / 134 positives = **15.6%** on 143.5/day, against 1,233 / 121 = 9.8% on 176.1/day — volume **down 18.5%**, positivity **up 5.8 points**. North Kivu is the clearer of the two signals and is unambiguously an increase in detected transmission.

**4.4 The detection funnel is widening, and a testing gap is opening.** Alerts (`npi_summary.json` l. 823): 1,812 (09-27), 2,621, 1,971, 2,688, 2,402, 2,493 (10-02) — mean **2,331/day**, against ~2,112/day the previous week (+10%). Validated suspected cases: 283, 420, 334, 425, 514, 405 — mean **397/day**, against ~318/day a week earlier (+25%). Investigation completeness stays at 95.8–100%. But samples analysed averaged only **371/day**. More suspects, more alerts and *fewer* samples analysed means reported confirmations are, at the margin, **rationed by laboratory throughput** — which both (a) mechanically inflates positivity and (b) creates a genuine possibility of a catch-up batch inside the window. I carry (b) in the upper tail, not in the median.

**4.5 No dump, reclassification or harmonisation in the window.** A full-text search of `spread_summary.json` for backlog / reclassification / retrospective / harmonisation / database-integration language returns nothing dated after August; the latest such events in the record are in June–August. Daily and provincial closure is exact (§3). The precedent for a discrete release is 2026-07-22 (+369 confirmed cases and +236 deaths in one day); it is carried only in the `hi90` bump.

**4.6 Response deterioration is documented and is an upside risk to future counts.** National contact follow-up fell to **73.1% on 10-02** (23,876 of 32,654 contacts), from 81.3% on 10-01, 80.6% on 09-30, 78.7% on 09-29 and 82.0% on 09-28 (`context_summary.json` l. 5521; `npi_summary.json` l. 1835) — INSP prints the 95.0% threshold each day. The *denominator* is growing fast (30,159 → 32,654 in five days), which is itself a transmission signal. Ring opening around confirmed cases in Ituri reached only **53.8% (21 of 39)** on 10-02, which INSP attributes to a want of teams at Komanda, Mangala and Mandima **and to a strike of the teams at Bunia** (`context_summary.json` l. 15772). Household decontamination ran at 23.3–41.7% in North Kivu with community refusals named as the cause (l. 17763, 19557), and four IPC scorecard assessments at Butembo returned a mean of **42%** (`npi_summary.json` l. 14773).

**4.7 Burial-swab coverage removes units from both series.** In Ituri on 10-02, 49 of 69 safe-burial alerts were acted on (**71.0%**) and **38 bodies swabbed**, INSP attributing the 10 unswabbed bodies to a want of inputs and teams at Mandima or to family refusals (`context_summary.json` l. 13865). North Kivu acted on all 51 of its alerts and swabbed 51 bodies; Haut-Uélé six of seven (l. 15118). Because a community post-mortem confirmation is simultaneously a new *case* and a new *death*, an unswabbed body removes one unit from each series: the effect on reported counts is downward and on the marginal CFR roughly neutral.

**4.8 The ancillary-column parse failures of last round have been fixed.** `national_cumulative_recovered_cases` now runs monotonically (1,951 on 09-22 → 2,070 on 09-26 → 2,213 on 10-02) and `national_suspected_cases_in_isolation` (773–893) no longer duplicates the samples-analysed figures. `national_cumulative_suspected_cases` has still been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11. None of these columns is forecast.

## 5. Case dynamics (arithmetic)

### 5.1 Trailing-7 totals show a clean, monotonic turn

Trailing seven-day confirmed cases, computed as cum(d) − cum(d−7):

| ending | value | | ending | value |
|---|---|---|---|---|
| 09-19 | 7,672 − 7,200 = **472** | | 09-26 | 8,067 − 7,672 = **395** |
| 09-20 | 7,733 − 7,258 = **475** | | 09-27 | 8,116 − 7,733 = **383** |
| 09-21 | 7,773 − 7,345 = **428** | | 09-28 | 8,171 − 7,773 = **398** |
| 09-22 | 7,820 − 7,404 = **416** | | 09-29 | 8,224 − 7,820 = **404** |
| 09-23 | 7,890 − 7,475 = **415** | | 09-30 | 8,300 − 7,890 = **410** |
| 09-24 | 7,946 − 7,541 = **405** | | 10-01 | 8,376 − 7,946 = **430** |
| 09-25 | 7,989 − 7,614 = **375** | | 10-02 | 8,442 − 7,989 = **453** |

The series bottomed at **375 on 09-25** and rose on six of the following seven days to **453**, a **+20.8%** move in a week. This is not one noisy day; it is a monotone climb across a full week, in a statistic that already averages out the day-of-week pattern.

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
| 10-04 | *(8,895 est.)* | **≈453 est.** (326 observed of 5 days + 127) | **≈1.183** |

The load-bearing comparison, free of the weekend estimate, is the **matched Monday–Friday window**: 09-14…09-18 = 356; 09-21…09-25 = **256**; 09-28…10-02 = **326**. Ratios **256/356 = 0.719** then **326/256 = 1.273**.

### 5.3 Top-down rate estimators

Log-linear fit to the last **five** weekly totals (586, 572, 475, 383, 453; x = 0…4). ln values 6.37332, 6.34914, 6.16332, 5.94803, 6.11590; mean 6.18994; Sxx = 10; Sxy = (−2)(0.18338) + (−1)(0.15920) + 0 + (1)(−0.24191) + (2)(−0.07404) = −0.36676 − 0.15920 − 0.24191 − 0.14808 = **−0.91595**; slope = **−0.091595** → **r = 0.9125**; fitted current level e^(6.18994 − 0.18319) = e^6.00675 = **406**.
Log-linear on the last **four** (572, 475, 383, 453; x = 0…3): slope **−0.09200** → **r = 0.9121**; fitted current level **406**.
Log-linear on the last **three** (475, 383, 453): slope −0.02482 → **r = 0.9755**; fitted current level **424**.
Two-week geometric from 475: (453/475)^(1/2) = **0.9766**. One-week: 453/383 = **1.183**.
Geometric mean weekly ratio over the last seven weekly steps: mean of the log-ratios = −0.0497 → **0.952/week**.
Residual scatter about the five-week log-linear: residuals −0.0003, +0.0676, −0.0262, −0.1494, +0.1083; Σ² = 0.03930 on 3 df → s = **0.1145** in logs. That is the week-to-week observation noise.

So the top-down estimators now span **r ≈ 0.91 to 1.18** — the direction of the trend is genuinely contested, where a week ago every estimator agreed on 0.80–0.92.

### 5.4 Provincial decomposition — a broad rebound, led by North Kivu

| province | wk 09-13 | wk 09-20 | wk 09-27 | 5 d to 09-25 | **5 d to 10-02** | matched ratio | wk to 10-04 est. | cum. 10-02 |
|---|---|---|---|---|---|---|---|---|
| Ituri | 294 | 288 | 235 | 151 | **188** | **1.245** | ≈261 | 6,370 |
| North Kivu | 242 | 144 | 116 | 81 | **116** | **1.432** | ≈161 | 1,657 |
| Haut-Uélé | 28 | 30 | 24 | 17 | **17** | 1.000 | ≈24 | — |
| Tshopo | 6 | 11 | 5 | 4 | **5** | 1.250 | ≈7 | — |
| Bas-Uélé | 1 | 2 | 3 | 2 | **0** | — | ≈0 | — |
| Sud Ubangi | 1 | 0 | 0 | 1 | **0** | — | ≈0 | — |
| **total** | **572** ✓ | **475** ✓ | **383** ✓ | **256** ✓ | **326** ✓ | **1.273** | **≈453** | **8,442** ✓ |

(The weekly estimates apply the uniform national weekend multiplier 1.390 of §4.2 to each province's observed Monday–Friday figure, so they sum to 453 by construction.)

**North Kivu is the engine.** Its weekly path is 203 → 242 → 144 → 116 → ≈161. The 10-02 day alone was spread across **ten health zones** — Beni (9), Katwa (8), Alimbongo (4), Mabalako (3), Butembo, Kalunguta and Kayna (2 each), Kyondo, Lubero and Musienene (1 each) (`spread_summary.json` l. 5840) — against six zones on 09-26. **Alimbongo** was declared newly affected that day with 4 confirmed cases including 2 deaths, taking the national count to 64 health zones (l. 19975) and the province to 17 of 34. Alimbongo, Kayna, Kyondo and Lubero are a southward extension along the Butembo–Lubero axis. Its laboratory positivity nearly doubled (9.8% → 15.6%) on 18.5% less testing. Working against it: community-engagement staff unpaid, a refusal of decontamination at Katwa, household decontamination at 23–42%, an IPC score of 42% at Butembo.

**Ituri is up but more slowly, and Mandima is no longer the story.** Mandima's cumulative confirmed cases (`spread_summary.json` l. 15401) run 93 (09-25), 118 (09-26), 120, 131, 137, 138, 152, **156 (10-02)** — i.e. **38 cases in the six days 09-27…10-02 (6.3/day)** against ~56 in the previous seven days (8.0/day). The flare I flagged last round has **flattened**, not exploded. Rest-of-Ituri is therefore 215 − 38 = **177 in six days (29.5/day)** against 242 − 56 = 186 in seven (26.6/day), i.e. **+11%**. Ituri's 10-02 cases came from Rwampara (7), Bunia (5), Mandima (4), Nia-Nia (4), Komanda (3) and five zones with one each — a broad, low-intensity distribution across 28 affected zones, with Nia-Nia and Komanda re-appearing.

**Elsewhere.** Haut-Uélé is flat at ~17 Mon–Fri. Tshopo is described by INSP on 10-02 as in *a lull compared with the previous 72 hours* (`spread_summary.json` l. 953), though two confirmed cases reportedly left the Mangobo treatment centre without authorisation (l. 17385) and 12 further Congolese health workers were recorded as infected within two reporting days to 10-01 (`context_summary.json` l. 622). Bas-Uélé and Sud Ubangi notified nothing in the window; Bas-Uélé still has neither a standards-compliant treatment centre nor an ambulance (l. 1715).

### 5.5 Forward build and chosen central path

**Scenario mixture (top-down).** I weight three coherent stories about the *sustained* weekly factor from the level 453:

| scenario | weight | r path | W1, W2, W3, W4 |
|---|---|---|---|
| A. Rebound persists (Re > 1 in N. Kivu, Ituri broadening, follow-up ~75%) | 0.25 | 1.12, 1.08, 1.04, 1.00 | 507, 548, 570, 570 |
| B. Plateau (the week to 09-27 was a dip, the week to 10-04 a correction; underlying level ≈450) | 0.45 | 1.00, 0.99, 0.98, 0.97 | 453, 448, 439, 426 |
| C. Decline resumes at the five-week fitted rate | 0.30 | 0.92, 0.90, 0.89, 0.88 | 417, 375, 334, 294 |

Weighted means: W1 = 0.25(507) + 0.45(453) + 0.30(417) = 126.8 + 203.9 + 125.1 = **455.8**; W2 = 137.0 + 201.6 + 112.5 = **451.1**; W3 = 142.5 + 197.6 + 100.2 = **440.3**; W4 = 142.5 + 191.7 + 88.2 = **422.4**. For a right-skewed mixture the median sits a little below the mean: **≈450, 441, 427, 410**.

**Provincial build (bottom-up).** Ituri 261 at r = 1.00, 0.97, 0.95, 0.93 → **261, 253, 240, 223** (the rest-of-province is growing at ~1.11 but Mandima is flattening and Ituri's four-week geometric is still below 1; I take flat then a gentle decline). North Kivu 161 at r = 1.08, 1.03, 0.99, 0.96 → **174, 179, 177, 170** (damped below its measured 1.43 — a single week of +43% in a province that fell 42% and then 19% in the two preceding weeks is not a sustained rate — but kept above 1 for a fortnight because the positivity signal, the newly affected zone and the southward spread all point the same way). Haut-Uélé 24 → **24, 23, 22, 21**. Tshopo 7 → **6, 6, 5, 5**. Bas-Uélé + Sud Ubangi → **2, 2, 2, 2**.
Build totals: 261+174+24+6+2 = **467**; 253+179+23+6+2 = **463**; 240+177+22+5+2 = **446**; 223+170+21+5+2 = **421**.

**Blend** (simple average of the two, then rounded to round numbers): (450+467)/2 = 458.5; (441+463)/2 = 452; (427+446)/2 = 436.5; (410+421)/2 = 415.5. I carry **455, 447, 434, 418**.

Implied weekly ratios from the 453 base: 455/453 = 1.004; 447/455 = 0.982; 434/447 = 0.971; 418/434 = 0.963. Geometric mean (418/453)^(1/4): ln(0.92274) = −0.08039, /4 = −0.02010, e^−0.02010 = **0.980/week**.

**Convert the first step to the 9-day +1 window:** weekend 10-03 + 10-04 (**127**, §4.2) + week to 10-11 (**455**) = **582**.

**Median new cases: 582 (9 days), 447, 434, 418.**
**Median cumulative: 8,442 → 9,024 → 9,471 → 9,905 → 10,323.**

Cross-checks:
- Per-day: 582/9 = **64.7**; 447/7 = 63.9; 434/7 = 62.0; 418/7 = 59.7, against the anchor trailing-7 of **64.7/day**. The +1 window runs at exactly the current rate and +4 at 92% of it.
- Total +4 increment 1,881 over 30 days = **62.7/day = 96.9%** of the anchor rate.
- Observed 9-day increments (ending on the matching day of each week): 8,442 − 7,820 (09-22) = 622; 8,116 − 7,541 (09-17) = 575; 7,989 − 7,404 (09-15) = 585. My 582 is squarely inside that recent range and 6% below the latest one.
- Sanity bracket: Ituri flat and North Kivu at its measured 1.43 for two more weeks would give a four-week total of ~2,250; both provinces reverting immediately to 0.90 would give ~1,420. My 1,881 sits between, slightly above the midpoint.

**Why a near-flat median, and why not the measured 1.18.** The turn is real — four instruments agree (trailing-7 up 20.8%; matched Mon–Fri up 27.3%; positivity up 3.2 points on 10% less testing; validated suspects up 25%) and there is no dump or harmonisation to explain it. But I do not adopt 1.18 as the median for three reasons: (i) this series has reversed every sharp weekly move it has made — 1.137 → 0.880, 0.917 → 1.136, 0.806 → 1.183 — and the mean log-ratio over seven steps is still −0.0497 (0.952/week); (ii) part of the week to 09-27 looks like a genuine dip (three days at 40/47/43), so some of the +27% is the unwinding of that dip rather than new growth; (iii) Mandima, which drove last week's upside case, has flattened, so the biggest named accelerant is spent. Conversely I do not keep a 0.90 median, because that would require treating a week of rising positivity on falling volume as noise.

**Why not a declining median after all.** The 0.91 five-week fit is now the *low* end of a contested range, and the response indicators that would have to tighten for it to hold — contact follow-up, ring opening, household decontamination — are all deteriorating, with a strike reported in the provincial capital of the epicentre. A declining median is still well inside the band: a sustained 0.90/week sits near my `lo60`–`lo70` at +4.

## 6. Deaths (arithmetic)

### 6.1 Weekly deaths and the marginal CFR

| week ending | cum. deaths | weekly new | ratio | marginal CFR (deaths ÷ cases of the same week) |
|---|---|---|---|---|
| 09-06 | 3,226 | 276 | 1.022 | 276/586 = 47.1% |
| 09-13 | 3,510 | 284 | 1.029 | 284/572 = 49.7% |
| 09-20 | 3,732 | **222** | 0.782 | 222/475 = **46.7%** |
| 09-27 | 3,924 | **192** | 0.865 | 192/383 = **50.1%** |
| 10-04 | *(4,302 est.)* | **≈222 est.** (156 observed + 66) | **≈1.156** | 222/453 = **≈49.0%** |

Longer windows at the anchor, which are far more stable than any single week:
- trailing 7 days: 4,080 − 3,852 = **228** deaths on 8,442 − 7,989 = 453 cases = **50.3%**
- trailing 14 days: 4,080 − 3,676 = **404** on 8,442 − 7,614 = 828 = **48.8%**
- trailing 21 days: 4,080 − 3,437 = **643** on 8,442 − 7,113 = 1,329 = **48.4%**
- cumulative reported CFR at the anchor: 4,080/8,442 = **48.33%**

Provincial marginal CFR over the six days 09-27…10-02, from the printed provincial cumulatives and case-fatality percentages: **Ituri** 46.0% × 6,370 = 2,930 deaths against 2,834 on 09-26 → **≈96 deaths on 215 cases = 44.7%**; **North Kivu** 59.1% × 1,657 = 979 against 906 → **≈73 on 134 = 54.5%**; the remainder ≈10 on 26 cases. 96 + 73 + 10 = 179 ✓ reconciles with the national six-day total.

**Drivers, both directions.**
*Upward:* North Kivu's share of national cases has risen from 30.6% (121/395) to 35.7% (134/375) and its marginal CFR is ~10 points above Ituri's, so the mix shift alone adds ~0.5 pt to the national marginal; death-based ascertainment remains dominant (28 of 36 confirmed deaths on 09-30, 19 of 24 on 10-01, 22 of 38 on 10-02 were community deaths confirmed post-mortem); Bas-Uélé still lacks a treatment centre and an ambulance; Haut-Uélé's Pawa and Wamba zones still have no standards-compliant treatment centre.
*Downward:* bed capacity is no longer binding — Ituri's occupancy ran **37.2–39.2%** through the window on ~1,000 beds, with 74–100 admissions against 72–108 exits daily, and national patients in isolation stayed 759–869 (`pharma_summary.json` l. 2245; CSV `national_suspected_cases_in_isolation`); recoveries rose from 2,070 (09-26) to 2,213 (10-02), 143 in six days; Ituri's 10 unswabbed bodies remove deaths as well as cases from the numerator.

I take marginal CFRs of **0.488, 0.486, 0.484, 0.483** — essentially the realised 14-day (48.8%) and 21-day (48.4%) values, with a very mild decline reflecting the easing of bed pressure, and held *below* the latest trailing-7 of 50.3% because single weeks of this ratio have oscillated 46.7–50.3% around a stable ~48.5% mean. This is a small downward revision from last round's 0.500/0.495/0.490/0.485, which the realised six-day 179/375 = **47.7%** and the realised week-to-09-27 of 50.1% jointly place a shade high.

Weekend deaths 10-03 + 10-04 = **66** (from the death-specific day-of-week multiplier, §4.2; the CFR route gives 127 × 0.49 = 62, so 66 is the slightly more conservative of the two).
455 × 0.488 = 222.0 → **222**; +1 = 66 + 222 = **288** over 9 days.
447 × 0.486 = 217.2 → **217**; 434 × 0.484 = 210.1 → **210**; 418 × 0.483 = 201.9 → **202**.

**Median new deaths: 288 (9 days), 217, 210, 202.**
**Median cumulative deaths: 4,080 → 4,368 → 4,585 → 4,795 → 4,997.**

Cross-checks:
- Per-day: 288/9 = **32.0**, against the anchor trailing-7 of 228/7 = **32.6/day**. The +1 window runs at 98% of the current death rate.
- Seven-day-equivalent death path: 288 × 7/9 = 224, then 217, 210, 202 — ratios against the 222 estimate for the week to 10-04 of 1.009, 0.969, 0.968, 0.962, i.e. a death curve tracking the case curve with a ~0.98/week average, as it should when the marginal CFR is flat.
- Implied cumulative reported CFR: 4,368/9,024 = **48.40%**; 4,585/9,471 = **48.41%**; 4,795/9,905 = **48.41%**; 4,997/10,323 = **48.41%** — a shade above the anchor's 48.33%, as it must be while the marginal rate (~48.5%) slightly exceeds the cumulative. Every value sits inside the observed weekly marginal range (46.7–50.3% since September) and far below the resolved-outcome ratio 4,080/(4,080 + 2,213) = **64.8%** at the anchor.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,&nbsp;&nbsp; k = 1…4

with m_k the medians of §5.5/§6.1 and three independent standard-normal shocks:
- **ξ, σ_L = 0.075** — uncertainty in the *current level* (453/week), shared identically by all four horizons. Raised from 0.06 last round because the level now rests on a week that moved 18%, and because the +1 window's first two days are estimated from a weekend factor whose observed multipliers span 1.334–1.496.
- **ε, σ_r = 0.095** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. A 90% interval on r of 0.98 × exp(±1.645 × 0.095) = **[0.838, 1.146]** before inflation, and **[0.82, 1.20]** after the 1.10 inflation — which brackets the five-week fit (0.9125), the three-week fit (0.9755), the plateau, and the measured 1.183. Raised from 0.08 because the *direction* of the trend is now contested, not just its magnitude.
- **η_k, σ_obs = 0.095** — independent week-to-week observation noise, sized from the 0.1145 log residual scatter about the five-week trend (§5.3), of which part is trend curvature already captured by ε.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. At the model σ the correlation between the +1 and +4 log-increments is about (σ_L² + 1×4×σ_r²)/(σ_1 σ_4) = (0.005625 + 0.03610)/(0.15387 × 0.39881) ≈ **0.68**, rising to ~0.94 between +3 and +4. In words: a path that is high at +1 is very likely high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window** — i.e. a week that comes in high does not make the following week more likely to come in low. That is a deliberately conservative (band-widening) choice, since the historical lag-1 autocorrelation of weekly log-ratios is mildly negative (−0.12 on seven steps), but seven steps cannot support modelling it.

Per-horizon log-sd for `new`, σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = 0.005625 + 0.009025 = 0.014650:
- k=1: √(0.014650 + 0.009025) = √0.023675 = **0.15387**
- k=2: √(0.014650 + 0.036100) = √0.050750 = **0.22528**
- k=3: √(0.014650 + 0.081225) = √0.095875 = **0.30964**
- k=4: √(0.014650 + 0.144400) = √0.159050 = **0.39881**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs²):
- +2 (m = 582, 447; Σ = 1,029; w = 0.5656, 0.4344): Σwk = 1.4344, Σw² = 0.50860 → √(0.005625 + 0.018569 + 0.004590) = **0.16966**
- +3 (Σ = 1,463; w = 0.3978, 0.3055, 0.2966): Σwk = 1.8986, Σw² = 0.33954 → √(0.005625 + 0.032532 + 0.003064) = **0.20303**
- +4 (Σ = 1,881; w = 0.3094, 0.2376, 0.2307, 0.2222): Σwk = 2.3655, Σw² = 0.25477 → √(0.005625 + 0.050500 + 0.002299) = **0.24171**
- +1 is identical to `new`.

Every σ is then inflated by **1.10** for model misspecification, and σ_hi = 1.10 × σ_lo gives a **right-skewed** distribution (upside risks — a laboratory catch-up batch, a second North Kivu axis igniting, a backlog release — are fatter than downside ones). Final σ:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.1693 / 0.1862 | 0.2478 / 0.2726 | 0.3406 / 0.3747 | 0.4387 / 0.4826 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.1693 / 0.1862 | 0.1866 / 0.2053 | 0.2233 / 0.2457 | 0.2659 / 0.2925 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked example (cases `new` +4, m = 418): lo90 = 418 × exp(−1.6449 × 0.4387) = 418 × exp(−0.72161) = 418 × 0.48597 = 203.1 → **203**; lo50 = 418 × exp(−0.6745 × 0.4387) = 418 × 0.74386 = 310.9 → **311**; hi50 = 418 × exp(0.6745 × 0.4826) = 418 × 1.38471 = 578.8 → **579**; hi90 = 418 × exp(1.6449 × 0.4826) = 418 × 2.21169 = 924.5, then bumped to **980** (below).

**The hi90 bump.** At every horizon the strict lognormal 95th percentile is raised by 5–6% to carry *discrete* upside events the lognormal cannot: a laboratory catch-up batch (explicitly plausible this round — §4.4 shows ~397 validated suspects/day against ~371 samples analysed/day), a backlog or database-integration release on the scale of 2026-07-22 (+369 cases and +236 deaths in a single day), or a second North Kivu axis igniting as Alimbongo just did. Cases `new`: 791→**830**, 700→**735**, 804→**852**, 924→**980**. Cases `cumulative` increment: 1,442→**1,514**, 2,191→**2,322**, 3,043→**3,226** (the +1 cumulative uses the same 830).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and every quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo10 at +2 | 570+433 = 1,003 | **1,005** | ✓ ≥ |
| cases hi10 at +2 | 596+463 = 1,059 | **1,056** | ✓ ≤ |
| cases lo10 at +3 | 570+433+416 = 1,419 | **1,422** | ✓ ≥ |
| cases hi10 at +3 | 596+463+455 = 1,514 | **1,509** | ✓ ≤ |
| cases lo90 at +4 | 441+297+248+203 = 1,189 | **1,215** | ✓ ≥ |
| cases lo10 at +4 | 570+433+416+396 = 1,815 | **1,819** | ✓ ≥ |
| cases median at +4 | 582+447+434+418 = 1,881 | **1,881** | ✓ = |
| cases hi50 at +4 | 660+537+559+579 = 2,335 | **2,291** | ✓ ≤ |
| cases hi90 at +4 | 830+735+852+980 = 3,397 | **3,226** | ✓ ≤ |
| deaths lo10 at +4 | 282+210+201+191 = 884 | **886** | ✓ ≥ |
| deaths hi10 at +4 | 295+225+220+215 = 955 | **953** | ✓ ≤ |
| deaths hi90 at +4 | 419+363+420+482 = 1,684 | **1,605** | ✓ ≤ |

The margin is ~2–4 units at the inner quantiles and 150–200 at the outer ones — exactly the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (8,442 + 441 = 8,883 … 8,442 + 830 = 9,272; 4,080 + 214 = 4,294 … 4,080 + 419 = 4,499).

### 7.3 Deaths

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = 0.060 (+1), 0.072, 0.084, 0.095 (+4) for `new`, and 0.060, 0.066, 0.072, 0.078 for the `cumulative` increment (the CFR error averages across weeks). That corresponds to a 90% range on the marginal CFR of about **0.44–0.54 at +1** widening to **0.41–0.57 at +4** — against an observed weekly range of 46.7–50.3% since September, provincial marginals of 44.7% (Ituri) and 54.5% (North Kivu) in the latest window, and North Kivu's 59.1% cumulative. Combined σ (before the 1.10 skew factor, which is applied to give σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.1796 / 0.1975 | 0.2581 / 0.2839 | 0.3508 / 0.3859 | 0.4489 / 0.4938 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.1796 / 0.1975 | 0.1980 / 0.2178 | 0.2347 / 0.2581 | 0.2771 / 0.3048 |

The hi90 bump for deaths: 399→**419**, 346→**363**, 396→**420**, 455→**482** on `new`; 723→**759**, 1,093→**1,159**, 1,514→**1,605** on the cumulative increment.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **48.33%–48.52%**; +2 **48.32%–48.60%**; +3 **48.29%–48.67%**; +4 **48.26%–48.72%**. The whole grid sits within half a point of the anchor's 48.33%, inside the observed weekly marginal range, and well below the 64.8% resolved-outcome ratio. Mismatched corners (low deaths with high cases → 39.9%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **389 → 438 → 604 → 777**; `cumulative` **389 → 757 → 1,309 → 2,011**. As fractions of the median: `new` 0.67 → 0.98 → 1.39 → 1.86; `cumulative` increment 0.67 → 0.74 → 0.89 → 1.07. Deaths, 90% `new` widths: **205 → 221 → 302 → 385**.

- **+1 is the tightest**, both absolutely and relatively: the anchor is four days old, seven consecutive reporting days close exactly against the sitrep narratives, the laboratory positives reconcile to the unit with the case counts in both major provinces (so no batch is pending), and most of the confirmations landing in the next nine days come from infections that have already occurred. It is nonetheless **not** as tight as a pure seven-day forecast, because the window is **9 days** and its first two days are estimated from a weekend factor whose historical multipliers span 1.334–1.496.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: the five- and four-week fits say 0.91, the three-week fit 0.98, the last week 1.18, and the provincial build with North Kivu still rising ~0.98. Four weeks of the 0.91-vs-1.18 disagreement is a factor of (1.18/0.91)⁴ = 2.83, and my +4 `new` 90% band spans a factor of 980/203 = 4.83 once observation noise and the discrete-event bump are added.
- **Wider than last round at every horizon.** Last round's +4 `cumulative` 90% width was 1,053 on a median increment of 1,222 (ratio 0.86); this round it is 2,011 on 1,881 (ratio **1.07**). The widening is deliberate and earned: a week ago four instruments agreed on the sign of the trend and the only question was its magnitude; today the sign itself is contested, the response indicators are deteriorating, a laboratory bottleneck is opening, and — unlike the last three rounds — there is **no WHO external situation report newer than 2026-09-20** to corroborate the INSP series independently.

## 8. Scoring the previous round

`forecasts/numbers/2026-09-29.csv` was issued from anchor **2026-09-26 (8,067 / 3,901)** with horizon +1 = **2026-10-04** over 8 days (09-27…10-04). The repo now runs to 10-02, so **six of the eight days are realised**: cases **+375**, deaths **+179** (cumulative 8,442 / 4,080). Adding the Saturday-10-03 and Sunday-10-04 estimates of §4.2 (127 cases, 66 deaths) gives an estimated realisation of **≈502 cases / ≈245 deaths**, cumulative ≈8,944 / ≈4,146.

| target | prior median | prior 50% | prior 90% | realised (6 d) | est. full 8 d | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, 09-26→10-04 | 391 | 353–438 | 305–540 | **375** | **≈502** | **outside 50%, inside 90%** (~88th percentile) |
| DRC cases cumulative 10-04 | 8,458 | 8,420–8,505 | 8,372–8,607 | 8,442 | **≈8,944** | **outside 90%** (above hi90 of 8,607) |
| DRC new deaths, 09-26→10-04 | 196 | 175–222 | 149–280 | **179** | **≈245** | **outside 50%, inside 90%** (~89th percentile) |
| DRC deaths cumulative 10-04 | 4,097 | 4,076–4,123 | 4,050–4,181 | 4,080 | **≈4,146** | **inside 90%, outside 50%** |
| Marginal CFR call (0.500 at +1) | — | — | — | 179/375 = **47.7%** | ≈0.488 | ~1–2 pp too high |
| Week to 09-27 (estimated at 380) | — | — | — | **383** | — | 0.8% low ✓ |
| Week to 10-04 (forecast 345) | — | — | — | — | **≈453** | **24% low** |

**The round failed low by ~22% on cases and ~20% on deaths** — the mirror image of the two rounds before it. The cumulative-case point will land above the issued `hi90` if the weekend estimate is anywhere near right, which is the single worst outcome of the ten rounds so far.

**Diagnosis.** One judgment dominated the error: I projected the decline to continue at ~0.90/week when it in fact reversed to ~1.18. The components:
1. I built the median around **Mandima continuing to flare** (I gave it 1.25 then a plateau) and the **rest of Ituri falling at 0.85**. Reality was the opposite within Ituri: Mandima **decelerated** (8.0 → 6.3 cases/day) while the rest of Ituri **rose 11%**. The sub-provincial story was right to tell but I attached it to the wrong unit.
2. I set **North Kivu at 0.88** after two measured weeks of 0.595 and 0.785, reasoning that its community-alert capture was poor and its corridor had a long transmission history. It came in at **1.43**. The *direction* of my damping was right (I was above its measured rate) but nowhere near far enough — I treated an already-damped 0.88 as cautious when the genuine upside was a rebound above 1.
3. More fundamentally, I treated a three-week-old decline corroborated by positivity as a *regime*, and sized σ_r at 0.08 so that a sustained r > 1.03 sat outside the 90% band. One week later the realised r was 1.18.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 inside the 50% band on every target; 09-15 high ~22%; 09-22 high ~17%; 09-29 **low ~22%**. Six of ten rounds have missed the 50% band, and every miss has been a failure to anticipate a change of direction, in whichever direction I was not already leaning.

**What I changed as a result.**
- The median weekly factor moves from **0.896 to 0.980** — a near-plateau — and is built as an explicit **weighted mixture of three directional scenarios** (§5.5) rather than as a single damped rate. This is the main structural change: the median is now a probability-weighted average over "rebound / plateau / resumed decline", not a point extrapolation.
- **σ_r rises from 0.08 to 0.095** and the inflation stays at 1.10, so the implied 90% interval on the sustained weekly factor is **[0.82, 1.20]** instead of last round's [0.79, 1.03] — it now contains both the five-week fitted rate and the latest measured rate, which last round's did not.
- I **stopped treating the previous week's winner as the forward driver.** Last round Mandima carried the flare risk; this round it has flattened, so I carry North Kivu's *zone count* (6 → 10 active zones, Alimbongo newly affected) rather than any single zone, and I damp its measured 1.43 to 1.08 instead of damping a measured rate across the sign boundary.
- I now take the **raw current weekly level (453)** rather than a fitted level, and note that the fitted level (406) is 10% *below* the raw — the opposite sign from the 09-22 round's error. Taking the raw level is what kept the +1 bridge honest this time.
- The **marginal CFR is lowered** from 0.500/0.495/0.490/0.485 to 0.488/0.486/0.484/0.483, anchored on the realised 14-day (48.8%) and 21-day (48.4%) ratios rather than on the most recent single week.
- I added an explicit **laboratory-bottleneck hazard** to the upper tail (§4.4): validated suspects now exceed samples analysed on a daily basis, which did not hold a week ago.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. The last seven reporting days (09-26 → 10-02) closed exactly, daily and provincially; I assume that continues.
- **8,442 / 4,080 belongs to reporting day 2026-10-02**, verified three ways: the CSV row, the GitHub feed metadata (`latest_date: 2026-10-02`, `latest_value` 8442 / 4080) and the N°141 narrative's 66 new cases and 38 new deaths against the 10-01 row.
- **The reporting week ending 2026-10-04 is 5/7 observed.** The weekend estimate of 127 cases / 66 deaths rests on multipliers estimated from four weeks spanning 1.334–1.496 (cases) and 1.337–1.600 (deaths). If the weekend comes in at 100 or 155, the +1 median is wrong by ∓27 — comfortably inside the 50% band, which is 141 wide.
- All seven provinces continue to be counted inside the national total as they are at the anchor. South Kivu contributes nothing and transmitted no alert data at all on 2026-10-02 (`context_summary.json` l. 21617).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The ERVEBO campaign in the repository is a front-line-worker and compassionate campaign standing at roughly **6,897 persons nationally** as of late September, concentrated in the *low-incidence* provinces — **4,628 in Tshopo (39.5% of its target)** and **~1,022 in Bas-Uélé (7.7% of a 13,202 target)** — with Ituri's MSF-supported campaign only reaching **817 cumulative by 30 September** and North Kivu, which supplies ~36% of current cases, not covered. A vaccine stock-out persisted in Tshopo and temporarily halted vaccination in Ituri on 30 September. The WHO-sponsored therapeutic trial launched on 2 July operates at a single treatment centre with enrolment in the single digits per report. On population-level arithmetic alone, a few thousand vaccinated workers concentrated outside the epicentre and a handful of trial participants cannot shift a ~450-case/week national curve by 2026-11-01. I record this as a **null effect within the window** — not as an assumption that such interventions are absent or ineffective, only that the evidence does not support a measurable effect on reported counts at these horizons.
- **Non-pharmaceutical effects are supported but currently negative on net, and already embedded in the observed rebound.** Bed capacity has been relieved (Ituri occupancy 37–39%, North Kivu 63%) and transit-centre construction continues at Buta and Musienene — these should, if anything, lower the marginal CFR, which is why I let it drift down. Working the other way, and also already in the measured 1.27: contact follow-up at **73.1%** against a 95% threshold, ring opening in Ituri at **53.8%** with a strike of the teams at Bunia, household decontamination at 23–42% in North Kivu with named community refusals, an IPC score of 42% at Butembo, and burial-swab coverage of 71% in Ituri. I do not credit or debit any of these a second time on top of the observed data; they are the reason my median does not revert to the previous decline.
- The medevacked case in Europe stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **Whether the turn is a regime change or a one-week correction of a dip.** This is the dominant uncertainty and I cannot resolve it from one week. The week to 09-27 contained three days at 40/47/43 that look low even for a declining curve, so part of the +27% matched-window move is the unwinding of that dip rather than new growth; but positivity up 3.2 points on 10% less testing is not explicable that way. I split the difference with a near-flat median and a 90% interval on the sustained rate of [0.82, 1.20].
- **North Kivu's trajectory.** Its weekly path (203, 242, 144, 116, ≈161) has reversed direction three times in five weeks. Its zone count went from 6 to 10 active in a week with Alimbongo newly affected and a southward extension toward Lubero, but its own laboratory volume fell 18.5%. I carry it at 1.08 then easing; anything from 0.85 to 1.35 is consistent with its own history.
- **The laboratory bottleneck.** ~397 validated suspected cases per day against ~371 samples analysed per day means some confirmations are being deferred. I cannot size the deferred volume, whether it will be released as a batch, or whether it is instead absorbed by clinical de-escalation. It sits in the upper tail only.
- **Whether reported cases are now capped below true incidence.** Alerts +10%, validated suspects +25%, samples analysed −10%: all three point to reported counts understating the underlying move. I forecast the **reported** series, so I do not adjust the median for this; it is part of why the distribution is right-skewed.
- **The weekend estimate for 10-03 and 10-04**, which carries directly into the +1 median (§4.2) and whose historical multiplier spans 1.33–1.50.
- **No independent weekly cross-check.** For three rounds a WHO external situation report reproduced my weekly provincial decomposition to the unit. The newest in the repo is still data as of 2026-09-20, so this round's decomposition rests on INSP daily reports plus an Africa CDC corroboration of the single newly affected health zone. If INSP's provincial allocation has drifted, nothing in the repo would currently reveal it.
- **Contact follow-up at 73.1% with a rising denominator.** I cannot convert this into either a case-count adjustment or a forward transmission adjustment; it widens the band in both directions and is not in the median.
- **The Bunia strike.** A labour action in the epicentre's provincial capital reducing ring opening to 53.8% could either suppress reported counts (fewer teams, fewer swabs) or raise future ones (less containment). Its sign on reported counts is ambiguous and it is not in the median.
- **Sub-national forecasts.** The provincial and health-zone decomposition builds the national path; no sub-national number is published. Haut-Uélé reports irregularly, Bas-Uélé and Sud Ubangi notified nothing in the window, and the boundary between "no case" and "no report" there is unresolved.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With a large majority of confirmed deaths ascertained post-mortem in the community (28 of 36 on 09-30; 19 of 24 on 10-01), burial-swab coverage at 71% in Ituri, contact follow-up at 73.1% and ring opening at 53.8%, reported counts remain a lower bound on infections, and the reported CFR (48.33% cumulative; 64.8% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 9-day bridging interval** 2026-10-03 … 2026-10-11 (`days_from_anchor` = 9); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 16 / 23 / 30).
- Cumulative quantiles ≥ anchor (8,442 cases, 4,080 deaths) at every quantile and horizon — the minima are 8,883 and 4,294 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column.
- **+1 cumulative = anchor + +1 new at every quantile**: cases 8,442+441 = 8,883 … 8,442+830 = 9,272; deaths 4,080+214 = 4,294 … 4,080+419 = 4,499.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 rows; header matches the specification exactly; `country` = DRC on every row.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited with its line reference in §1. All arithmetic in §3–§7 was done by hand and is shown.
