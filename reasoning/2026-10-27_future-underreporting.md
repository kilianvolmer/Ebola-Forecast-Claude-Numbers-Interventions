# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-10-27** · information cutoff **everything committed in the repo at 2026-10-27** ·
`anchor_date` **2026-10-24** · `current_week_ending` **2026-10-25** (ISO week 43, Mon 19 Oct → Sun 25 Oct)
Companion CSV: `forecasts/future_underreporting/2026-10-27.csv` (**18 rows = DRC × 2 metrics × 9 quantities**,
full 19-column quantile header). First run for this date, so no `_v` suffix.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **19 October → 25 October 2026** *and will eventually be reported
as confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of
the four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the
permanent-undercount estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are
excluded from the denominator and estimated separately (the underreporting task).
`still_unreported_fraction` at `+4` is the bridge to that separate estimate.

**Prior.** No `prior_forecasts/` mount this session. The previous round's in-repo files —
`forecasts/future_underreporting/2026-10-20.csv` and `reasoning/2026-10-20_future-underreporting.md`
(cohort week 42, 12–18 Oct) — are treated as the mounted previous forecast and are explicitly scored in §6.0 and
revised, not copied.

**Six headline changes this round.**

1. **WHO external situation report 23 exists, and it reproduces INSP to the unit.** ESR 23, **data as of
   19 October 2026**, is in `spread_summary.json`. It gives "**572 confirmed cases and 265 confirmed deaths**
   reported since ESR 22, bringing cumulative national totals to **9 637 / 4 646**", and a 21-day comparison of
   **1 466 vs 1 328 cases (+10.4%)** and **692 vs 644 deaths (+7.5%)**. Every one of these five figures reconciles
   exactly against the processed CSV (§3.1). Last round's single biggest evidential weakness — two consecutive
   cohort weeks with no independent weekly check — is **repaired**, and it shows **no WHO/INSP divergence at all**
   over 12–19 October. This is the main reason the level intervals are not widened further.
2. **The anchor is one day short of the week-end again, so the A/B publication blend returns.** The series runs to
   **2026-10-24** (Saturday); `current_week_ending` is **2026-10-25** (Sunday). Six of seven cohort days have had a
   reporting opportunity. The 0.6 A / 0.4 B blend used in every round from late September until last round is
   reinstated (§4.1). Pure-B gives a case headline of **0.896** and pure-A **0.929**; the blend is **0.916**.
   **Readers comparing rounds should compare the B column: 0.889 → 0.896 (cases) and 0.685 → 0.692 (deaths).**
3. **The first material retrospective *downward* reconciliation in fourteen weeks: −10 cases and −1 death on
   21 October, traced to North Kivu.** SitRep N°160 states **71** new confirmed cases but its own cumulative moves
   9 704 → **9 765** (+61); North Kivu's provincial cumulative moves 2 146 → **2 163** (+17) against **27** stated
   new cases. The deficit is entirely North Kivu's (§3.2). This is a de-duplication/reclassification, not a backlog
   dump — it *removes* reports rather than adding them — but it ends the twelve-/thirteen-week clean run and is one
   reason the speed bars are widened.
4. **The verification pipeline broke down on 23 October and the investigation step degraded all week.** National
   alert verification fell to **84.2%** on 23 October, with **North Kivu counting 626 unverified alerts out of
   2 074, including 972 carried over from the previous day**. Over the six cohort days, **232** validated suspects
   were left uninvestigated (week 42: 81), investigation falling **97.78% → 92.57%**. The implied
   pending-confirmation queue is **≈50 = 11.9% of the week's confirmations** (week 42: 5.3%; week 41: 0.6%;
   week 40: 10.7%) — back to the worst level of the last six rounds (§3.3).
5. **The case mix swung hard toward the longest (post-mortem) detection pathway and the incremental CFR jumped
   11.7 points.** Matched Mon–Sat, cases rose **389 → 412 (+5.9%)** while deaths rose **180 → 239 (+32.8%)**;
   incremental CFR **46.3% → 58.0%**. The post-mortem share of the week's confirmations rose **0.277 → 0.341**
   (§3.6). Mechanically this **lengthens the case onset→report median from 8.26 d to 8.61 d** and is the single
   largest driver of this round's higher case headline.
6. **The post-mortem and laboratory/isolation legs both lengthened.** Ituri swab coverage fell **71.1% → 66.1%**
   (22–23 burial failures a day, named resistance clusters at Bambu, Mangala, Fataki, Mandima, Aru); the North Kivu
   burial carry-over grew from ≈44.5 to **≈48.7 alerts/day** against ≈56.0 burials/day, i.e. **0.87 d** of queueing
   (§3.3). The isolation stock rose **917 → 1 053 (+14.8%)** on a flat validated-suspect inflow, pushing the
   lab/isolation leg **1.20 → 1.27 d** (§3.4).

Offsetting / favourable: **testing genuinely broadened** — matched Mon–Sat sample volume **441.2 → 510.5/day
(+15.7%)** with positivity **14.73% → 13.78% (−0.96 points)**, the clearest broadening signal of the recent rounds,
with the network at **26 active laboratories and a reported combined capacity of more than 5 000 samples a day**
(WHO, 19 October) against 510/day actual, i.e. ~10% utilisation; **contact follow-up rose 78.97% → 84.61%**
(+5.6 points) on a slightly lower workload; **transfers rose 46.93% → 49.74%**; the day's national laboratory
positives equalled the day's national new confirmations on **6 of 6** days; **South Kivu is transmitting again**
after four silent days in week 42.

Net: `π_cases` cut **0.74 → 0.73**, `π_deaths` cut **0.86 → 0.85**, case median **8.26 → 8.61 d**, death median
**3.97 → 4.03 d**, and the `+1`/`+2` speed bars **widened** again.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation, rows to **2026-10-24** (last row `DRC,2026-10-24,9964,4841,2670,,,1008,` — verified). Cohort rows 2026-10-18 … 2026-10-24 used throughout §2–§3; Sunday week-ends re-verified row by row back to 2026-07-26 for §3.1 (2026-07-26 3262/1437; 08-02 3802/1707; 08-09 4381/2011; 08-16 5021/2378; 08-23 5584/2680; 08-30 6100/2950 all re-read this run). The cases/deaths cells for **2026-10-07 and 2026-10-08 are still blank** (§2e) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror **not refreshed this run** (`downloaded_this_run: false`, `used_local_cache: false`), `latest_date = 2026-10-21`, `latest_value` **9765 / 4727 / 2618 / 1091**. `insp_fallback` `date "2026-10-24"`, `report_number "163"`, values **9964 / 4841 / 2670 / 1008** (the anchor). **New `insp_gap_fallbacks` entries for 2026-10-20 (N°159), 2026-10-22 (N°161), 2026-10-23 (N°162) and 2026-10-24 (N°163)**; the 2026-10-23 entry carries `report_number "162"` against a `pdf_url` ending `..._163_23_10_2026.pdf` (§2e). The spurious `"4"` / `"2"` parser values for 2026-10-07 (N°146) and 2026-10-08 (N°147) persist and the combiner again correctly refused to write them. `github_parser_conflicts` unchanged (newest entry still 2026-10-11, GitHub 9 066 vs parser 9 065, GitHub retained) |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for a third consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 1033/1068): **WHO ESR 23, data as of 19 October 2026** (572 cases / 265 deaths since ESR 22; cumulative 9 637 / 4 646; 66 health zones in eight provinces after expansion into Wapinda, Nord-Ubangi; 50 of 66 zones with ≥1 case and 16 with none in 29 Sep – 19 Oct; 1 466 vs 1 328 cases +10.4%; 692 vs 644 deaths +7.5%), plus the day-by-day national narrative for SitReps **N°158 → N°163** (daily new cases with provincial split, daily confirmed deaths split community / treatment-centre, daily samples analysed and positivity, cumulative totals, and the new "66 of 178 health zones" denominator). Ituri record (line 2131): day-by-day 19–24 Oct with provincial cumulatives; the **493 treatment-centre deaths "still to be allocated"**. North Kivu record (line 6420): day-by-day 19–24 Oct with provincial cumulatives; ESR 23's NK 21-day comparison (460 → 564, +22.6%). Health-zone records (3692 Rwampara, 4545 Bunia, 5377 Nyankunde, 7088 Butembo, 7826 Katwa, 8014 Goma, 9150 Nizi, 9896/10299 Sud-Kivu/Miti-Murhesa, 10517 Aru, 10800 Oicha, 11814 Beni) used as consistency checks only |
| `data/npi-summaries/npi_summary.json` | line 938 (**alert cascade 19–24 Oct**: alerts / verified / validated / investigated / transferred / uninvestigated, with the named reporting provinces each day); 2070 (**contact follow-up 19–24 Oct with denominators**); 3043 (**Ituri safe-burial alerts / burials / bodies swabbed / swab failures / carry-over 19–24 Oct**); 3966 (**national laboratory enumeration 19–24 Oct with per-province samples and positives**, and the living/deceased split on 19 and 20 Oct); 6320 (**patients in isolation with provincial splits, 19–24 Oct**, incl. the Ituri confirmed/suspected split on 19 Oct); 15261 (**North Kivu burial pillar 19–24 Oct, including the carry-over stock**); 17031 (North Kivu community alerts 29.4% → 68.5% of the 650 expected); 19455 (security incidents affecting response teams) |
| `data/context-summaries/context_summary.json` | 4692 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**, the most recent onset week shaded as potentially incomplete; WHO marking its most recent epi week incomplete; the **3 066 of 3 874 = 79.1%** onset-curve completeness at 3 August — **still the newest such reading in the repo**; WHO's caution that trends must be read against **reporting delays and retrospective data reconciliation** and that fatal infections may be more consistently ascertained than non-fatal ones); 5806 (**contact follow-up 21–24 Oct with provincial rates**, 95% threshold); 8780 / 37494 (**laboratory network as of 19 October 2026: 26 active laboratories, reported combined capacity of more than 5 000 samples a day**, up from >4 700 on 4 October; Nord-Ubangi samples shipped out of province for analysis); 14161 (**bed/isolation occupancy 19–24 Oct with Ituri confirmed/suspected splits on 19 and 21 Oct**); 14795 (Ituri post-mortem sampling failures 21, 22 and 24 Oct); 15585 (**the Ituri health-zone table of 16 October 2026 carries 493 confirmed deaths "to be allocated"**); 26156 (**onset→death median 8 days**, still the newest such figure); 11225 / 12614 / 17594 / 19058 (pillar reporting gaps and ambulance/IPC completeness 19–24 Oct); 25922 (a confirmed case in Nigeria with onset 7 Oct and laboratory confirmation 20 Oct — **not used**, see §6.1 item 11) |
| `data/pharma-summaries/pharma_summary.json` | 1192 and 2395 only, and only for the **isolation / hospitalisation stock counts** of 19–24 Oct (Ituri 431 patients = 193 confirmed + 238 suspected on 19 Oct; national 1 029 on 19 Oct against a bed capacity of 1 539; Ituri 452 / 499 / 499 / 397 / 422 on 20–24 Oct), used to reconcile the CSV isolation column and to measure the suspect share in §3.4. The explicit "(reported 25 October 2026)" tag on the 24 October entry establishes the **D+1 publication convention** used in §4.1 |

**Safety boundary.** Only population-level surveillance aggregates were taken from these files: counts, coverage
rates, verification / investigation / transfer percentages, sample *volumes* and *positivity*, bed and isolation
stocks, burial-alert and carry-over counts, and nominal laboratory capacity. **No laboratory, sampling, diagnostic,
clinical-management, infection-prevention, dosing or other operational-protocol content was retrieved, restated or
used, and none is reproduced here.** Several source records mix such material with the epidemiological aggregate
(the laboratory-network, case-management, decontamination and logistics paragraphs in particular); in every case
only the aggregate was used and the rest ignored. Where a passage could not be separated cleanly, it was left out.

---

## 2. Frame

**a) Calendar.** 2026-10-18 was established as a Sunday in the previous rounds (day-of-year arithmetic
cross-checked against the Uganda dashboard string "Tuesday, 28 July 2026"). 18 Oct + 7 = **25 Oct**, a Sunday;
25 Oct + 2 = **27 Oct**, a Tuesday — exactly as the pipeline contract states. `current_week_ending` = the latest
Sunday on or before `forecast_date` = **2026-10-25**. ISO week 43 of 2026 runs Mon **2026-10-19** → Sun
**2026-10-25**; that is the cohort.

**b) Anchor — one day short of the week-end.** The processed CSV's last row with cumulative confirmed cases or
deaths is **2026-10-24** (**9 964 / 4 841**, INSP SitRep N°163 via the `insp_fallback` block, `post_url`
`insp.cd/sitrep-n163-mve-bdbv-24-10-2026/`). So `anchor_date = 2026-10-24`, `anchor` = **9 964 cumulative confirmed
cases** and **4 841 cumulative confirmed deaths**. Six of the seven cohort days have had a reporting opportunity;
**Sunday 25 October has not**. Effective publication gap anchor → `forecast_date` = **3 days**. Consequence: the
0.6 A / 0.4 B publication blend returns (§4.1).

**c) Reconstructed daily series for the cohort week** (SitReps N°158–N°163; every value cross-checked against the
CSV):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE | samples (pos) |
|---|---|---|---|---|---|---|---|
| Sun 18 Oct | N°157 | 9 552 ✓CSV | 97 | 4 602 ✓CSV | 41 | 30 + 11 | 500 (97) |
| **Mon 19 Oct** | N°158 | **9 637** ✓CSV | **85** (Ituri 43, NK 33, HU 6, Tshopo 2, N-Ubangi 1) | **4 646** ✓CSV | **44** | 29 + 15 | 514 (85) |
| **Tue 20 Oct** | N°159 | **9 704** ✓CSV | **67** (Ituri 37, NK 29, Tshopo 1) | **4 687** ✓CSV | **41** | 23 + 18 | 462 (67) |
| **Wed 21 Oct** | N°160 | **9 765** ✓CSV | **71** (Ituri 40, NK 27, HU 4) | **4 727** ✓CSV | **41** | 23 + 18 | 580 (71) |
| **Thu 22 Oct** | N°161 | **9 816** ✓CSV | **51** (Ituri 27, NK 20, HU 4) | **4 757** ✓CSV | **30** | 12 + 18 | 545 (51) |
| **Fri 23 Oct** | N°162 | **9 876** ✓CSV | **60** (NK 29, Ituri 28, HU 2, Tshopo 1) | **4 803** ✓CSV | **46** | 31 + 15 | 450 (60) |
| **Sat 24 Oct** | N°163 | **9 964** ✓CSV | **88** (Ituri 44, NK 39, HU 5) | **4 841** ✓CSV | **38** | 26 + 12 | 512 (88) |
| **Sun 25 Oct** | — | *(no report; outside the series)* | — | — | — | — | — |

Province sums check on every day: 43+33+6+2+1 = 85 ✓; 37+29+1 = 67 ✓; 40+27+4 = 71 ✓; 27+20+4 = 51 ✓;
29+28+2+1 = 60 ✓; 44+39+5 = 88 ✓.
Death splits: 29+15 = 44 ✓; 23+18 = 41 ✓; 23+18 = 41; 12+18 = 30 ✓; 31+15 = 46 ✓; 26+12 = 38 ✓.

Six-day cohort totals (19–24 Oct):
cases 9 964 − 9 552 = **412** against a stated daily sum of 85+67+71+51+60+88 = **422** ⇒ **−10**;
deaths 4 841 − 4 602 = **239** against 44+41+41+30+46+38 = **240** ⇒ **−1**.
Both discrepancies sit **entirely on 21 October** (§3.2).

Provincial cross-check over 19–24 Oct:
**Ituri** new cases 43+37+40+27+28+44 = **219**; cumulative 6 960 (18 Oct) → 7 003 → 7 040 → 7 080 → 7 107 (22 Oct)
closes exactly on every published step. Ituri deaths (community + treatment-centre)
25+29+27+18+22+17 = **138**; cumulative 3 242 → 3 271 → 3 298 → 3 316 all close exactly.
**North Kivu** new cases 33+29+27+20+29+39 = **177**; cumulative 2 117 → 2 146 → **2 163** (the −10) → 2 183.
NK deaths 15+8+12+11+21+20 = **87**; cumulative 1 191 → 1 199 → **1 210** (a further −1) → 1 221.
**Others** = 422 − 219 − 177 = **26** cases (Haut-Uélé 21, Tshopo 4, Nord-Ubangi 1 ✓) and
240 − 138 − 87 = **15** deaths.
Death shares used in §3.3 and §3.6: **Ituri 138/240 = 0.5750**, **North Kivu 87/240 = 0.3625**,
**others 15/240 = 0.0625** (sum 1.0000 ✓).
Nationally **66 of 178 affected health zones (37.1%)**: both numerator and **denominator changed**
(week 42: 65 of 167), so the ratio is not comparable across rounds.

**d) Country scope — DRC only, as specified.** Uganda remains ended; France, Germany, Kenya and now **Nigeria**
(a confirmed case in Abuja, laboratory-confirmed 20 October, in a traveller from Uganda) are imported / medevac
events only. None of this enters this CSV; cross-border risk is the spillover forecast's business.

**e) Repo-series integrity.**

*New this round: a genuine negative reconciliation.* SitRep N°160 (21 October) states **71** new confirmed cases and
**41** confirmed deaths, but its own cumulative totals (9 765 / 4 727, matching the CSV) imply **+61 / +40**:

    cases  : 9 704 + 71 = 9 775   vs published 9 765   ⇒ −10
    deaths : 4 687 + 41 = 4 728   vs published 4 727   ⇒  −1
    North Kivu : 2 146 + 27 = 2 173 vs published 2 163 ⇒ −10   ← the whole case deficit
    North Kivu deaths : 1 199 + 12 = 1 211 vs published 1 210 ⇒ −1

Ituri, Haut-Uélé and Tshopo all close exactly on 21 October, so the adjustment is **North Kivu's alone**. The repo
carries no explanatory note. Read as a de-duplication / reclassification during provincial harmonisation, which is
the same mechanism INSP documented for North Kivu on 26 and 27 July 2026 (`context_summary.json` line 4692: two
deaths removed in Katwa, then eleven deaths added). It is **downward**, so it does not create late reports; its
relevance is that the thirteen-week run of zero net revision has ended, which is evidence that the provincial
pipeline is less settled than it was (§3.2, §4.4).

*Unresolved items carried forward:* the GitHub mirror was **not refreshed this run** (`downloaded_this_run: false`),
so 22–24 October rest on the INSP fallback parser alone; the 2026-10-23 gap-fallback entry carries
`report_number "162"` against a PDF filename containing `163`; the INSP parser still returns `4` cases and `2`
deaths for 2026-10-07 and 2026-10-08, so those cells remain blank (they lie two weeks before the cohort and the
9 October cumulative closes the 7–9 October window exactly: 59+58+69 = 186 = 8 914 − 8 728 ✓); the 9 065/9 066
conflict at 11 October stands, and **WHO ESR 23 implicitly sides with 9 065** (§3.1); the 2026-08-05 blank, the
suspect columns ending 2026-08-04 / 2026-07-11, the mislabelled `national_suspected_cases_in_isolation` column and
the `insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25 are unchanged.

**f) Horizons.** `+1` **2026-11-01**, `+2` **2026-11-08**, `+3` **2026-11-15**, `+4` **2026-11-22**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 25 Oct + 7 = 32 Oct − 31 = 1 Nov; + 14 = 8 Nov; + 21 = 15 Nov;
+ 28 = 22 Nov; all Sundays).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments, and the restored WHO cross-check

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-07-26 | 3 262 | **839** (272 retrospective) | 1 437 | **470** (174 retrospective) |
| 2026-08-02 | 3 802 | 540 | 1 707 | 270 |
| 2026-08-09 | 4 381 | 579 | 2 011 | 304 |
| 2026-08-16 | 5 021 | 640 | 2 378 | 367 |
| 2026-08-23 | 5 584 | 563 | 2 680 | 302 |
| 2026-08-30 | 6 100 | 516 | 2 950 | 270 |
| 2026-09-06 | 6 686 | 586 | 3 226 | 276 |
| 2026-09-13 | 7 258 | 572 | 3 510 | 284 |
| 2026-09-20 | 7 733 | 475 | 3 732 | 222 |
| 2026-09-27 | 8 116 | 383 | 3 924 | 192 |
| 2026-10-04 | 8 603 | 487 | 4 148 | 224 |
| 2026-10-11 | 9 066 | 463 | 4 381 | 233 |
| 2026-10-18 | 9 552 | 486 | 4 602 | 221 |
| **2026-10-25 (cohort)** | **9 964 at 24 Oct** | **412 in 6 days** (422 stated) | **4 841 at 24 Oct** | **239 in 6 days** (240 stated) |

Matched Mon–Sat comparison (the only like-for-like window, since Sunday 25 October is unobserved):

    cases  : week 42 (12–17 Oct) 9 455 − 9 066 = 389   ;  week 43 (19–24 Oct) 9 964 − 9 552 = 412
             412 / 389 = 1.0591  ⇒ +5.9%
    deaths : week 42 4 561 − 4 381 = 180              ;  week 43 4 841 − 4 602 = 239
             239 / 180 = 1.3278  ⇒ +32.8%
    incremental CFR, Mon–Sat : 180/389 = 46.3%  →  239/412 = 58.0%   ⇒ +11.7 points
    cumulative CFR : 4 841 / 9 964 = 48.585%  (18 Oct 48.18% ; 10 Oct 48.30%)

**The independent cross-check is restored and agrees exactly.** WHO ESR 23 (data as of 19 October 2026):

    "572 confirmed cases and 265 confirmed deaths since ESR 22 ; cumulative 9 637 / 4 646"
       CSV : 9 637 − 9 065 = 572 ✓   and   4 646 − 4 381 = 265 ✓
       (the 9 065 base is SitRep N°150's summary-box figure; the CSV carries 9 066 from the narrative/health-zone
        table — WHO therefore sides with 9 065. Disagreement noted; it is one unit and nothing turns on it.)
       stated-daily cross-check : 487 (week 42) + 85 (19 Oct) = 572 ✓ exactly
    "1 466 confirmed cases during 29 Sep – 19 Oct vs 1 328 during 8 – 28 Sep (+10.4%)"
       CSV : 9 637 − 8 171 = 1 466 ✓   and   8 171 − 6 843 = 1 328 ✓
    "692 confirmed deaths vs 644 (+7.5%)"
       CSV : 4 646 − 3 954 = 692 ✓    and   3 954 − 3 310 = 644 ✓

Five of five checkable figures reproduce to the unit, with **no retrospective divergence** between WHO's and INSP's
accounting of 12–19 October. WHO's 21-day weekly equivalents:

    cases  : 1.1039^(1/3) :  ln 1.1039 = 0.098865 , /3 = 0.032955 , exp = 1.0335  ⇒ +3.35% / week
    deaths : 1.074534^(1/3): ln = 0.071887 , /3 = 0.023962 , exp = 1.0243        ⇒ +2.43% / week

**These matter.** The Mon–Sat death reading (+32.8%) is far above WHO's 21-day equivalent (+2.4%), so the death
surge in week 43 is mostly a short-horizon reporting fluctuation, not a sustained trebling of death incidence. That
is the justification for keeping uniform within-week occurrence weights (§4.1) and for damping the deaths
deconvolution in §5.

### 3.2 Measured retrospective (backfill) magnitudes — the clean run ends, downward

Cases (stated new vs cumulative difference, day by day):

    19 Oct  9637 − 9552 =  85 ; stated 85 ⇒   0
    20 Oct  9704 − 9637 =  67 ; stated 67 ⇒   0
    21 Oct  9765 − 9704 =  61 ; stated 71 ⇒ −10   ← North Kivu (§2e)
    22 Oct  9816 − 9765 =  51 ; stated 51 ⇒   0
    23 Oct  9876 − 9816 =  60 ; stated 60 ⇒   0
    24 Oct  9964 − 9876 =  88 ; stated 88 ⇒   0
    ---------------------------------------------------------
    Σ stated 422 vs Σ cumulative 412 ; net −10 = −2.37% of the six-day stated total

Deaths:

    19 Oct 4646 − 4602 = 44 ; stated 44 (29 + 15) ⇒  0
    20 Oct 4687 − 4646 = 41 ; stated 41 (23 + 18) ⇒  0
    21 Oct 4727 − 4687 = 40 ; stated 41 (23 + 18) ⇒ −1
    22 Oct 4757 − 4727 = 30 ; stated 30 (12 + 18) ⇒  0
    23 Oct 4803 − 4757 = 46 ; stated 46 (31 + 15) ⇒  0
    24 Oct 4841 − 4803 = 38 ; stated 38 (26 + 12) ⇒  0
    ---------------------------------------------------------
    Σ stated 240 vs Σ cumulative 239 ; net −1 = −0.42%

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0
→ 0 → 0 → 0 → −1 (−0.21%, a documented internal inconsistency) → **−10 (−2.37%, a real provincial reconciliation)**.
Death side: +15 (week 32) → +3 (w33) → 0 (w34–w42) → **−1 (w43)**.

**Sign matters.** A negative reconciliation *removes* reports; it is not a backlog dump and it does not add to the
late-report fractions. Its forecasting relevance is indirect: it shows the North Kivu pipeline is being actively
re-worked, which (together with the 23 October verification failure) argues for a **heavier, more uncertain right
tail**, not for a different median.

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is (now
approximately) stable. They say nothing about the **occurrence-date** cohort. INSP files each confirmation on the
day it arrives; cases with onset in 19–25 October that are not yet confirmed simply appear in *later* weeks'
notification counts. That is precisely the recoverable delay estimated here, and it is why `unreported_this_week`
is large while measured retrospective revision is near zero.

A third, independent identity holds on **every one of the six cohort days**: the day's national laboratory
positives equal the day's national new confirmations — 85, 67, 71, 51, 60, 88 against stated 85, 67, 71, 51, 60, 88
(`npi_summary.json` line 3966). The laboratory-to-report step therefore adds **no** measurable delay once a specimen
has been analysed; the binding constraints are upstream (§3.3) and, on 21 October, in provincial reconciliation.

**The death *attribution* backlog: still 493, now re-dated.** `context_summary.json` line 15585 states that **the
Ituri health-zone table of 16 October 2026 carries 493 confirmed deaths as "to be allocated"**, against 223 and 233
in late August and 408 on 8 September. The cohort week carries no newer enumeration; the block is **8 days dark**
as at the anchor. These deaths are **already in the national cumulative** — what is pending is their *health-zone
attribution* — so they do not inflate horizon-0 truncation of the national death count; they are the structural
reason the death CDF keeps a heavier far tail than the case CDF (§4.5).

### 3.3 Confounders: testing broadened, the verification pipeline broke, the contact pillar improved

*Laboratory throughput and positivity — national, from `spread_summary.json` line 1068 and `npi_summary.json`
line 3966:*

| day | national samples | national positives | positivity |
|---|---|---|---|
| **19 Oct** | **514** | **85** | 16.5% |
| **20 Oct** | **462** | **67** | 14.5% |
| **21 Oct** | **580** | **71** | 12.3% |
| **22 Oct** | **545** | **51** | 9.4% |
| **23 Oct** | **450** | **60** | 13.3% |
| **24 Oct** | **512** | **88** | 17.2% |

    cohort week (19–24 Oct, six observed days)
    Σ samples   = 514 + 462 + 580 + 545 + 450 + 512 = 3 063  ⇒ mean volume 510.50 / day
    Σ positives =  85 +  67 +  71 +  51 +  60 +  88 =   422  (= the six days' stated confirmations exactly)
    positivity  = 422 / 3 063 = 13.777%

    matched Mon–Sat comparison
      week 43 (19–24 Oct) : 3 063 samples, 422 positives ⇒ 510.50 / day at 13.777%
      week 42 (12–17 Oct) : 419+394+506+462+455+411 = 2 647 samples, 390 positives ⇒ 441.17 / day at 14.734%
    ⇒ volume      441.17 → 510.50 = **+15.72%**  (the largest week-on-week volume gain of the recent rounds)
       positivity 14.734% → 13.777% = **−0.96 points** (a 6.5% relative fall)
       positives/day 65.0 → 70.3 = +8.2%

**Reading.** Volume up 15.7% with positivity down ~1 point is the textbook **broadening** signature: the net is
being cast wider and catching proportionally fewer positives. That is the first unambiguous broadening signal in
three rounds and it argues *upward* for `π_cases`.

**Capacity versus load.** WHO reports for 19 October **26 active laboratories with a reported combined capacity of
more than 5 000 samples a day** (`context_summary.json` line 37494), up from >4 700 on 4 October. Against an actual
510.5/day that is **~10% utilisation**, so the nominal constraint is not binding. The *operational* comparison:
validated suspects arrive at **520.7/day** against **510.5** samples analysed per day, **+10.2/day of queue-forming
pressure** (week 42 +72.4/day) — much easier than last round on this measure, yet the isolation stock still rose
15% (§3.4), which points the bottleneck at investigation and transfer rather than at the bench.

*Alert cascade — the pipeline failed on 23 October* (`npi_summary.json` line 938):

| day | alerts | validated | % of alerts | investigated | % | transferred | % | uninvestigated | provinces |
|---|---|---|---|---|---|---|---|---|---|
| 19 Oct | 3 184 (100.0% verified) | 556 | 17.5 | 533 | 95.9 | 272 | 51.0 | 23 (20 NK, 3 Ituri) | 6 |
| 20 Oct | 3 856 (213 left unclassified: 210 N-Ubangi, 3 S-Ubangi) | 663 | 17.5 | 656 | 98.9 | 293 | 44.7 | 7 (Ituri) | 7 |
| 21 Oct | 3 210 (3 068 live + 142 deaths) | 481 | 15.0 | 469 | 97.5 | 255 | 54.4 | 12 (Ituri) | 5 |
| 22 Oct | 3 104 (2 989 live + 115 deaths) | 451 | 14.5 | 410 | 90.9 | 261 | 63.7 | 41 (26 NK, 8 HU, 7 Ituri) | 5 |
| **23 Oct** | **4 068, of which only 3 427 verified (84.2%); NK 626 unverified of 2 074, incl. 972 carried over** | 549 | 13.5 | 449 | 81.8 | 236 | 52.6 | **100 (85 NK, 12 Ituri, 3 other)** | 5 |
| 24 Oct | 3 023 (2 901 live + 122 deaths) | 424 | 14.0 | 375 | 88.4 | 237 | 55.9 | 49 (34 NK, 15 Ituri) | **4** |

    Σ alerts (19–24 Oct) = 3 184+3 856+3 210+3 104+4 068+3 023 = **20 445**
    Σ validated          =   556+  663+  481+  451+  549+  424 = **3 124**  ⇒ **520.67 / day**  (week 42: 522.00)
    validated-suspect rate among alerts = 3 124 / 20 445 = **15.28%**
    Σ investigated       =   533+  656+  469+  410+  449+  375 = **2 892**
       ⇒ 2 892 / 3 124 = **92.57%** investigated (week 42: 97.78%) ;
         uninvestigated = 3 124 − 2 892 = **232** = 23+7+12+41+100+49 ✓ exactly  (week 42: 81)
    Σ transferred        =   272+  293+  255+  261+  236+  237 = **1 554**
       ⇒ 1 554 / 3 124 = **49.74%**  (week 42: 46.93%) ⇒ **+2.8 points**
    unverified / unclassified stock = 213 (20 Oct) + 641 (23 Oct) = **854** over six days = 142.3 / day
       (week 42: 571 over seven days = 81.6 / day)   ⇒ **+74% per day**

*Disagreement with the source, noted:* on 20 October the stated alert total (3 856) exceeds the sum of its own
components (663 validated + 2 919 invalidated + 213 unclassified = 3 795) by 61, and INSP's own percentages
(17.5%, 76.9%) reproduce on 3 795, not 3 856. I use the counts and flag the discrepancy as uncertainty 7.

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification / classification over the week  = 854 alerts
    validated-suspect rate among alerts                  = 15.28%
    ⇒ suspects implicitly pending from alerts            ≈ 854 × 0.1528 = 130.5
    plus validated suspects not yet investigated         = 232
    ⇒ total suspects in the pipeline                     ≈ 362.5  ( = 0.70 days of the 520.7/day inflow )
    positivity among tested suspects                     ≈ 13.777% (§ above)
    ⇒ confirmations implicitly pending                   ≈ 362.5 × 0.13777 = 49.9 ≈ **50**
                                                         = 50 / 422 = **11.9% of the six days' confirmations**
                                                         (week 42 5.3% ; week 41 0.6% ; week 40 10.7% ;
                                                          week 39 ≈2–3% ; week 38 19.3% ; week 37 13.0%)

That is **the largest pending queue since week 38** and the principal reason the `+1` and `+2` bars are widened and
their lower tails stretched (§4.4).

**The one-to-two-day catch-up, measured directly.** The national daily case count ran **51 on Thursday 22 October
and 60 on Friday 23 October, then 88 on Saturday 24 October**:

    six-day mean = 422 / 6 = 70.33
    Thu 22 Oct ratio 51 / 70.33 = 0.725 ; Fri 23 Oct 60 / 70.33 = 0.853 ; Sat 24 Oct 88 / 70.33 = 1.251
    trough-to-peak pair (22 + 24 Oct) / 2 = 69.5 against the six-day mean 70.33 — recovered in full
    the same pattern in week 42 (Sat 17 Oct 40, Sun 18 Oct 97) and at the 10 → 11 October boundary
    deaths likewise: Thu 22 Oct 30 (only 12 community) then Fri 23 Oct 46 (31 community)

The deficit is recovered **within one to two days**, and the community-death component is what swings. This remains
the only direct in-repo measurement of operational backfill at sub-weekly scale, and it continues to support a
**fast `+1`** — but the recovery took two days this week rather than one, which is why the fast corner of the speed
scenario is slightly less extreme than last round's.

*Contact follow-up: improving on a slightly lighter workload* (`npi_summary.json` line 2070; `context_summary.json`
line 5806):

| day | seen / to follow | rate | provinces |
|---|---|---|---|
| 19 Oct | 24 679 / 31 725 | 77.8% | 7 |
| 20 Oct | 24 017 / 30 130 | 79.7% | 6 |
| 21 Oct | 28 615 / 33 736 | 84.8% | 6 |
| 22 Oct | 25 005 / 28 067 | 89.1% | 5 |
| 23 Oct | 32 023 / 36 218 | 88.4% | 5 |
| 24 Oct | 32 697 / 37 552 | 87.1% | — |

    Σ seen 167 036 / Σ to follow 197 428 = **84.61%**   (week 42: 78.97%) ⇒ **+5.6 points**
    mean workload 197 428 / 6 = **32 904.7 / day**      (week 42: 33 610.9) ⇒ **−2.1%**

The national threshold is 95%; INSP states the rate remained below it every day, with North Kivu the weakest
(82.4% on 24 October). The trajectory 77.8 → 79.7 → 84.8 → 89.1 → 88.4 → 87.1 is nonetheless a clear improvement
on week 42's flat 77–82% band.

*Detection mix — deceased persons a much larger share of positives* (§2c): nationally, **144 of the six days'
422 confirmations (34.1%) were community deaths found by post-mortem swab**, up from 27.7% in week 42 and 32.0% in
week 41. On the two days with a living/deceased split in the laboratory enumeration (19 and 20 October) the deceased
component is 15+11+2 = 28 and 15+7+1 = 23, against stated community deaths of 29 and 23 — consistent. Detection is
happening very late in the illness for a third of the cohort, and the weight has **moved into the longest pathway**,
which mechanically lengthens the case delay distribution (§3.6).

*Post-mortem ascertainment: Ituri deteriorated, North Kivu failure-free but queueing further*
(`npi_summary.json` lines 3043 and 15261):

| day | Ituri burial alerts | burials | bodies swabbed | not swabbed / failed |
|---|---|---|---|---|
| 19 Oct | 115 (incl. 6 carried over) | 85 (73.9%) | **86** of 104 (82.7%) | 18 (17.3%); 21 burials failed |
| 20 Oct | 86 (incl. 9 carried over) | 54 (62.8%) | **53** of 71 (74.6%) | 18 (25.4%); 22 failed; 10 carried over |
| 21 Oct | 87 | 51 (58.6%) | **50** of 70 (71.4%) | 20 (28.6%); 23 failed; 13 carried over |
| 22 Oct | 76 (incl. 13 carried over) | 47 (61.8%) | *(not published — imputed 47)* | 13 postponed |
| 23 Oct | 71 (incl. 11 carried over) | 47 (66.2%) | **47** | — |
| 24 Oct | 78 (incl. 8 carried over) | 56 (71.8%) | **56** | 22 of 78 (28.2%) not performed; resistance at Bambu, Mangala, Fataki, Mandima |

    Ituri swab coverage over the six cohort days, same convention as prior rounds (swabbed / burial alerts),
    with 22 October imputed at that day's burials (47), the pattern on the five published days
    (85→86, 54→53, 51→50, 47→47, 56→56 — swabs track burials to within one or two)
        = (86 + 53 + 50 + 47 + 47 + 56) / (115 + 86 + 87 + 76 + 71 + 78)
        = 339 / 513 = **66.08%**   (week 42: 488 / 686 = 71.14%)  ⇒ **−5.1 points**

    North Kivu (line 15261):
        alerts received  : 53, 67, 76, 61, 64, 61  ⇒ Σ 382
        burials carried out : 48, 53, 64, 61, 57, 53 ⇒ Σ 336 ⇒ **56.0 / day**
        bodies swabbed   : 52, 66, 64, 59, 60, 61  ⇒ Σ 362  (swabs ≥ burials on every day)
        only TWO swab failures all week (one at Vuhovi on 19 Oct, one at Musienene on 20 Oct)
        alerts carried over to the following day: 44 (19 Oct), 57 (20 Oct), 45 (21 Oct) ⇒ mean **48.67**
        ⇒ Little's-law queueing in the burial pillar ≈ 48.67 / 56.0 = **0.869 d**   (week 42: 0.78 d)
        coverage against alerts received = 362 / 382 = 0.948 ⇒ carried at **0.95** (unchanged)

**As last round, the North Kivu carry-over is treated as delay, not loss** (alerts are explicitly carried to the
following day, swabs exceed burials, and only two failures were recorded all week), so it enters the death→swab leg
and not `π_deaths`. Ituri's fall, by contrast, is partly loss: 22 of 78 burial alerts were **not performed at all**
on 24 October because of community resistance.

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (§2c)
        Ituri 138/240 = 0.5750 at 0.661 ; North Kivu 87/240 = 0.3625 at 0.95 ; others 15/240 = 0.0625 at 0.60
        = 0.5750 × 0.661 + 0.3625 × 0.95 + 0.0625 × 0.60
        = 0.380075 + 0.344375 + 0.037500 = **0.76195 → 0.762**
        (week 42: 0.793 ; week 41: 0.781 ; week 40: 0.793 ; week 39: 0.768)

A 3.1-point fall. This is the arithmetic that drives the one-point cut to `π_deaths` (§4.1).

*Security and other standing constraints, all in-repo:* INSP records an **attack on response teams at PK 15 on the
Buta road and a burning incident** (23 October), a decontamination team that **narrowly escaped an assault at
Musienene** (22 October), **persistent insecurity in 17 health areas of Mambasa and Mandima (Ituri)**, continuing
threats against teams at **Bafwasende (Tshopo)** and reluctance at **Rungu (Haut-Uélé)** (`npi_summary.json`
line 19455). Only **four provinces transmitted alert data on 24 October**. **Nord-Ubangi has no in-province
laboratory** — 12 samples were in transit to Gbadolite on 24 October — and no treatment or isolation structure,
so its confirmations depend on out-of-province analysis. North Kivu community alerts ran **29.4% → 68.5%** of the
650 expected across the week, below week 42's 86.5% endpoint. Ituri's ambulance-movement reporting stood at 17/33
and 16/33 on 19–20 October. On the favourable side, **South Kivu transmitted again** (traveller and alert data on
21, 23 and 24 October) after four silent days in week 42, and **seven provinces transmitted contact data on
19 October**.

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation, from the CSV, with the Ituri / North Kivu totals and the measured confirmed/suspected
splits from `npi_summary.json` line 6320 and `context_summary.json` line 14161:

| day | national (CSV) | Ituri total | Ituri split | North Kivu total |
|---|---|---|---|---|
| 19 Oct | **1 029** | 431 | 193 conf + **238 susp** (0.5522) | 509 |
| 20 Oct | **1 041** | 452 | — | 488 |
| 21 Oct | **1 091** | 499 | 178 conf + **321 susp** (0.6433) | — |
| 22 Oct | **1 130** | 499 | — | 477 |
| 23 Oct | **1 018** | 397 | — | 447 |
| 24 Oct | **1 008** | 422 | — | 495 |

    suspect share of the isolation stock
      this week's own measurements : 0.5522, 0.6433 ⇒ mean 0.5978  (only two province-days)
      week 42's six measurements   : 0.6675, 0.6501, 0.6708, 0.6342 (Ituri) ; 0.6512, 0.6530 (NK)
      pooled over the eight province-days
        = (0.6675+0.6501+0.6708+0.6342+0.6512+0.6530+0.5522+0.6433) / 8 = 5.1223 / 8 = **0.6403 → take 0.640**

    mean national isolation stock over the six observed cohort days
      = (1 029 + 1 041 + 1 091 + 1 130 + 1 018 + 1 008) / 6 = 6 317 / 6 = **1 052.83**   (week 42: 917.14)
    suspect-only stock = 1 052.83 × 0.640 = **673.81**                                    (week 42: 598.89)
    mean daily inflow (validated suspects) = 3 124 / 6 = **520.67 / day**                 (week 42: 522.00)

    mean residence = 673.81 / 520.67 = **1.2941 d**

Three readings bracket the leg:

    pooled shares (0.640), validated-suspect denominator : 673.81 / 520.67 = **1.29 d**
    this week's own shares (0.5978), same denominator    : 629.38 / 520.67 = **1.21 d**
    pooled shares, laboratory-throughput denominator     : 673.81 / 510.50 = **1.32 d**
    like-for-like with last round's 0.653 share          : 687.50 / 520.67 = **1.32 d**

Honest range **1.21–1.32 d**. I take **1.27 d**, leaning to the pooled figure but nudged down because this week's
own two observations are lower. Prior rounds: 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 →
1.40 → 1.20 → **1.27**. **On the identical convention the leg lengthened 1.15 → 1.32 d**, because the isolation
stock rose 14.8% while the validated-suspect inflow was flat (−0.25%). The chosen 1.27 d splits that against this
week's lower measured suspect share.

### 3.5 Right-truncation flags, explicit

- **`anchor_date` is one day short of `current_week_ending`.** The repo's series stops at 24 October; Sunday
  25 October has had no reporting opportunity at all in the data available. INSP publishes on D+1 (the repo tags
  the 24 October data day as "reported 25 October 2026", `pharma_summary.json` line 2395), so the report *published*
  on the week-end carries data only through Saturday. That ambiguity is handled by the 0.6 A / 0.4 B blend (§4.1)
  and is the single largest arithmetic difference from last round (+0.020 on the case headline, +0.045 on deaths).
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4692): national trends "should be
  interpreted cautiously given **reporting delays and retrospective data reconciliation**", and "where fatal
  infections are more consistently ascertained than non-fatal ones, a reduction in reported cases without a
  corresponding reduction in deaths … may reflect differences in case ascertainment, reporting delays or the lag
  between case detection and death rather than a true decline in transmission." **This round the data show the
  mirror image of that warning** — deaths up 32.8% Mon–Sat on cases up 5.9% — which is exactly the pattern WHO says
  should be read as an ascertainment/delay signal rather than a pure transmission signal.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete"; WHO likewise "marks the most recent
  epidemiological week in its curve as incomplete because of reporting delays" (line 4692).
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%**. Roughly **one confirmed case in five
  still never acquires an onset date**. (The newest WHO demographic denominator in the repo, 4 807 cases with age
  and sex, is dated 23 August and is not an onset-curve figure.)
- **Onset→death median 8 days** (WHO, `context_summary.json` line 26156, still the newest such figure): "a median
  interval of eight days from symptom onset to death, with almost half of deaths occurring within the first week of
  illness."
- **Pillar-level reporting gaps inside the cohort week itself** (§3.3): only four provinces transmitted alert data
  on 24 October and five on 21–23 October; 213 alerts (210 in Nord-Ubangi) were left unclassified on 20 October;
  North Kivu left 626 of 2 074 alerts unverified on 23 October with 972 carried over; Ituri did not publish a swab
  count on 22 October; Nord-Ubangi's samples must leave the province for analysis.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the six observed cohort days = 240 / 422 = 0.5687  (week 42: 221/487 = 0.4538)
    incremental CFR on full weeks : 53.6% (w/e 9 Aug) → 57.3% → 53.6% → 52.3% → 47.1% → 46.7% (w/e 20 Sep)
                                    → 50.1% → 46.0% (w/e 4 Oct) → 50.3% → 45.5% (w/e 18 Oct) → **~57% (Mon–Sat)**
    cumulative CFR : 48.22% (4 Oct) → 48.18% (18 Oct) → 48.585% (24 Oct) — rising for the first time in a month

Community-death share of confirmed deaths, national, 19–24 October (§2c):

    community : 29 + 23 + 23 + 12 + 31 + 26 = 144
    total     : 44 + 41 + 41 + 30 + 46 + 38 = 240
    share     : 144 / 240 = 0.6000  ⇒ take **0.600**
    (week 42 0.611 ; week 41 0.638 ; prior rounds 0.641 → 0.621 → 0.603 → 0.683 → 0.68 → 0.62)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds):

    post-mortem-confirmed (community deaths)         : 144 / 422 = 0.34123   (week 42 0.27721)
    confirmed alive, then died in a treatment centre :  96 / 422 = 0.22749   (week 42 0.17659)
    confirmed alive and surviving                    : 182 / 422 = 0.43128   (week 42 0.54620)
                                                       (0.34123 + 0.22749 + 0.43128 = 1.00000 ✓)

**Weight moved decisively INTO the longest (post-mortem) pathway**, by +0.064 — the largest single-week shift in
either direction of the recent rounds, and the dominant driver of this round's longer case median.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.249 d**, a *death-weighted provincial blend* (Ituri 138 deaths = 57.50%, North Kivu 87 =
  36.25%, others 15 = 6.25%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d,
  so slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.661  : 1.4 − 1.3746 × (0.661 − 0.549) = 1.4 − 0.15396 = **1.2460 d**  (w42 1.1767)
      North Kivu                   : burial-pillar queue ≈ 48.67 alerts against ≈56.0 burials/day
                                     = **0.869 d of queueing**, plus the same 0.37 d of same-day handling used
                                     last round ⇒ **1.24 d**                                        (w42 1.15)
      others     , coverage ≈0.60  : 1.4 − 1.3746 × 0.051 = **1.3299 d**
      blend : 0.5750 × 1.2460 + 0.3625 × 1.24 + 0.0625 × 1.3299
            = 0.716450 + 0.449500 + 0.083119 = 1.249069  ⇒ take **1.249 d**   [week 42: 1.18 d]

- **swab → national report = 1.27 d** (§3.4).
- **contact-derived detection share ≈ 0.22**, **cut one point from 0.23**. For the cut: investigation of validated
  suspects down 97.78% → 92.57% with **232 uninvestigated**; the 23 October verification failure (84.2%, NK 626
  unverified with 972 carried over); the post-mortem share of confirmations up 27.7% → 34.1%, i.e. detection moving
  *away* from the live/contact route; North Kivu community alerts only 68.5% of the 650 expected; security incidents
  against response teams. Against the cut: contact follow-up up 5.6 points to 84.61%; transfers up to 49.74%; seven
  provinces reporting contacts on 19 October. One point, not two — the same damping rule applied to `π`.

Weighted mean occurrence(onset) → national-report for **cases** (every pathway embeds the lab leg, so all three
lengthen by the 0.07 d of §3.4):

    0.34123 × 10.519 d (community death: 8.0 onset→death + 1.249 to swab + 1.27 lab) = 3.589398
  + 0.22749 ×  8.000 d (late admission ≈ 6.73 d after onset, + 1.27 lab)             = 1.819920
  + 0.43128 ×  7.4125 d (0.22 × 4.00 contact-derived + 0.78 × 8.375 late presenter)  = 3.196863
  = **8.606181 days**       (week 42: 8.2644 d)

Decomposition of the +0.3418 d, each step computed by hand:

    (a) legs only, old weights (.27721/.17659/.54620) and old contact share 0.24 :
        0.27721 × 10.519 + 0.17659 × 8.000 + 0.54620 × (0.24×4.00 + 0.76×8.375)
      = 2.915972 + 1.412720 + 0.54620 × 7.325 = 2.915972 + 1.412720 + 4.000915 = 8.329607  ⇒ **+0.065207**
        ( = +0.070 lab leg at weight 1, +0.069 death→swab at weight 0.277, −0.074 nothing else ✓ )
    (b) new weights, contact share still 0.24 :
        3.589398 + 1.819920 + 0.43128 × 7.325 = 3.589398 + 1.819920 + 3.159126 = 8.568444 ⇒ **+0.238837**
    (c) contact share 0.24 → 0.22 : 8.606181 − 8.568444                                   ⇒ **+0.037737**
    total : +0.065207 + 0.238837 + 0.037737 = **+0.341781**  ✓  (8.2644 + 0.3418 = 8.6062 ✓)

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~60% of them, and
near-simultaneous for the treatment-centre fraction:

    core mean = 0.600 × (1.249 swab + 1.27 lab + 1.0 provincial aggregation) + 0.400 × 1.80
              = 0.600 × 3.519 + 0.400 × 1.80 = 2.11140 + 0.72000 = **2.8314 d**   (week 42: 2.7654 d)

That 2.83 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used
in the last eight rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.031 d**
(week 42: 3.971 d). The far tail stays heavy: the Ituri health-zone allocation block stands at **493 with zero
clearance** (16 October reading, 8 days dark at the anchor); Ituri burials failed on 21–23 bodies a day with named
resistance clusters at Bambu, Mangala, Fataki, Mandima and Aru; North Kivu carries ~49 burial alerts over each day;
and the mortality pyramid rests on a 79.1%-complete onset curve.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative
completeness of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 A / 0.4 B.** `anchor_date` (24 Oct) is one day short of
`current_week_ending` (25 Oct), so the blend used in every round from late September until last round returns.

- **Convention A (anchor-limited, weight 0.6).** Cut-offs **24 Oct, 31 Oct, 7 Nov, 14 Nov, 21 Nov**. This is what
  the repo can actually show, and it matches INSP's D+1 publication rule (the report published on Sunday 25 October
  carries the Saturday 24 October data day — `pharma_summary.json` line 2395 tags it explicitly as "24 October 2026
  (reported 25 October 2026)"). Sunday 25 October has **−1** days available, so it contributes `F = 0` at h = 0.
- **Convention B (week-end, weight 0.4).** Cut-offs **25 Oct, 1 Nov, 8 Nov, 15 Nov, 22 Nov** — the literal reading
  of the spec's "reported by `current_week_ending`".

Weight 0.6 on A because it is the operationally correct reading of what a reader can see at the week-end; 0.4 on B
because the spec defines the horizon on the calendar week-end. Days available (occurrence day → days to each
cut-off):

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 19 Oct | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 20 Oct | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 21 Oct | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 22 Oct | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 23 Oct | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 24 Oct | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 25 Oct | −1 (F=0) | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

**Within-week occurrence weights — uniform, with the sensitivity stated.** Both Mon–Sat growth readings exceed 1.0
this round (cases 1.0591, deaths 1.3278), which on its face argues for growth-weighted days. But (i) both are
measured on *notification* dates, which already embed the delay being estimated, and (ii) WHO's 21-day equivalents
for the same series are far milder — **+3.35%/week for cases and +2.43%/week for deaths** (§3.1) — so the Mon–Sat
death reading is a short-horizon fluctuation, not a sustained trend.

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

**Sensitivity, computed by hand (convention B, horizon 0).** Weighting the seven days by the observed Mon–Sat
growth:

    cases, daily factor 1.0591^(1/7) : ln 1.0591 = 0.057420, /7 = 0.008203, exp = 1.008237
      normalised w = (0.139366, 0.140514, 0.141672, 0.142839, 0.144016, 0.145202, 0.146398)  (Mon…Sun)
      Σ w F = .139366×.315 + .140514×.248 + .141672×.186 + .142839×.127 + .144016×.073
             + .145202×.034 + .146398×.012
            = .043900 + .034847 + .026351 + .018141 + .010513 + .004937 + .001757 = 0.140446
      against 0.142143 uniform ⇒ ×π 0.73 ⇒ the case headline would rise by only **+0.001**

    deaths, daily factor 1.3278^(1/7) : ln 1.3278 = 0.283557, /7 = 0.040508, exp = 1.041340
      normalised w = (0.126097, 0.131311, 0.136739, 0.142390, 0.148276, 0.154405, 0.160784)
      Σ w F = .126097×.619 + .131311×.564 + .136739×.498 + .142390×.393 + .148276×.273
             + .154405×.145 + .160784×.043
            = .078054 + .074059 + .068096 + .055959 + .040479 + .022389 + .006914 = 0.345950
      against 0.362143 uniform ⇒ ×π 0.85 ⇒ the death headline would rise by **+0.014**

Uniform weights stand; the +0.014 death sensitivity is absorbed into the upper half of the death level interval
(§4.4).

**`π`.** `π_cases = 0.73` (**cut one point**) and `π_deaths = 0.85` (**cut one point**).

`π_cases` 0.74 → 0.73. The ascertainment arithmetic is genuinely two-sided:

- For a *rise*: **sample volume +15.7% (441.2 → 510.5/day) on matched Mon–Sat with positivity DOWN 0.96 points** —
  the clearest broadening signal in several rounds; the laboratory network at **26 labs and >5 000 samples/day of
  reported capacity** against ~10% utilisation; the day's lab positives equalling the day's confirmations on **6 of
  6** days; **contact follow-up +5.6 points to 84.61%**; transfers **46.9% → 49.7%**; **South Kivu reporting again**;
  and above all **WHO ESR 23, which reproduces INSP exactly at five checkable figures**.
- For a *fall*: **incremental CFR up 11.7 points to ~58% Mon–Sat** — fatal infections are being ascertained far more
  consistently than non-fatal ones, which is precisely the pattern WHO warns about; the **post-mortem share of
  confirmations up 27.7% → 34.1%**; **investigation of validated suspects down to 92.57% with 232 uninvestigated**;
  the **23 October verification failure** (84.2%; NK 626 unverified of 2 074 with 972 carried over); the implied
  pending-confirmation queue back to **11.9%** of the week's confirmations; **Ituri post-mortem swab coverage down
  5.1 points** with 22 of 78 burial alerts unperformed on 24 October; **security incidents** against response teams
  in four provinces; **only four provinces transmitting alert data on 24 October**; **Nord-Ubangi with no
  in-province laboratory**.

Net: the testing-broadening signal is real but it is a signal about *volume*, whereas the CFR jump is a signal about
*who* is being found. The latter bears directly on `π_cases` relative to `π_deaths`. **One point off: 0.73.** The
damping rule stands — a one-point move, not two, because the sign of the testing indicator has now reversed in six
consecutive rounds (0.74 → 0.72 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73).

`π_deaths` 0.86 → 0.85, on the measured coverage arithmetic:

    Ituri 138 deaths (57.5%) at 66.1% coverage ; North Kivu 87 (36.25%) at ≈95% ; others 15 (6.25%) at ≈60%
    death-weighted national coverage = 0.5750×0.661 + 0.3625×0.95 + 0.0625×0.60 = **0.762**
    (week 42: 0.793 ; week 41: 0.781 ; week 40: 0.793 ; week 39: 0.768)

Coverage fell 3.1 points, driven entirely by Ituri, where a material fraction of burial alerts was **not performed
at all** (22 of 78 on 24 October) rather than merely delayed. The North Kivu carry-over remains **delay, not loss**
(§3.3) and so enters the death→swab leg, not `π_deaths`.

Implied true CFR = 48.585% × 0.73 / 0.85 = **41.7%** (prior rounds 41.5%, 41.6%, 41.0%, 41.6%, 40.8%, 41.5%, 41.5%,
41.5%, 42.0%, 41.9%, 40.8%) — stable, which is the main reason both cuts are one point each rather than asymmetric.
INSP's own reading — high lethality "compatible with late detection of cases and under-notification of less severe
forms" — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.606 d, `π = 0.73`.** The prior round's CDF time-*dilated* by 8.606181/8.2644 = 1.04136,
i.e. `F_new(d) = F_old(0.960286 d)`, which preserves its shape; `F(8)` nudged from the dilated .459 to **.460** so
the median lands at 8.606; the far tail trimmed from the mechanical .970 to **F(34) = .967** (see below):

    F(0)=.012 F(1)=.034 F(2)=.073 F(3)=.127 F(4)=.186 F(5)=.248 F(6)=.315 F(7)=.388 F(8)=.460 F(9)=.526
    F(10)=.584 F(11)=.635 F(12)=.680 F(13)=.717 F(14)=.750 F(15)=.779 F(16)=.804 F(17)=.826 F(18)=.845
    F(19)=.862 F(20)=.877 F(21)=.890 F(22)=.901 F(23)=.912 F(24)=.921 F(25)=.928 F(26)=.935 F(27)=.942
    F(28)=.948 F(29)=.952 F(30)=.956 F(31)=.959 F(32)=.962 F(33)=.965 F(34)=.967

(Worked examples of the dilation: `F_new(4) = F_old(3.841144) = .134 + .841144 × (.196 − .134) = .186`;
`F_new(12) = F_old(11.523432) = .657 + .523432 × (.700 − .657) = .680`.
Median: 8 + (.500 − .460)/(.526 − .460) = 8 + .040/.066 = **8.606 d** ✓; peak increment .073 at d = 7.)
The far tail is **cut 0.004** (from last round's .971) rather than held, because of the 23 October verification
failure with 972 North Kivu alerts carried over, the 232 uninvestigated suspects, the first negative provincial
reconciliation in fourteen weeks, and the named security incidents at PK 15 (Buta road), Musienene, Mambasa/Mandima
and Bafwasende. The taper from d = 28 is .948, .952, .956, .959, .962, .965, .967 (increments .004, .004, .003,
.003, .003, .002 — monotone decreasing ✓).

**Death CDF (DRC), median 4.030 d, `π = 0.85`, far tail F(34) = .955.** Prior CDF time-dilated by
4.0314/3.971 = 1.015210, i.e. `F_new(d) = F_old(0.985018 d)`; `F(4)` nudged from the dilated .497 to **.498** so the
median lands at 4.030; the extreme tail d ≥ 29 trimmed from the mechanical .948/.952/.954/.956/.957/.957:

    F(0)=.043 F(1)=.145 F(2)=.273 F(3)=.393 F(4)=.498 F(5)=.564 F(6)=.619 F(7)=.665 F(8)=.703 F(9)=.736
    F(10)=.763 F(11)=.787 F(12)=.807 F(13)=.825 F(14)=.841 F(15)=.854 F(16)=.866 F(17)=.877 F(18)=.887
    F(19)=.896 F(20)=.904 F(21)=.911 F(22)=.917 F(23)=.923 F(24)=.928 F(25)=.933 F(26)=.936 F(27)=.940
    F(28)=.944 F(29)=.948 F(30)=.950 F(31)=.952 F(32)=.953 F(33)=.954 F(34)=.955

(Median: 4 + (.500 − .498)/(.564 − .498) = 4 + .002/.066 = **4.030 d** ✓; mode at d = 2, peak increment .128;
F(34) = .955 against .967 for cases — the deliberately heavier far tail forced by the 493-death Ituri allocation
block, the Ituri burial failures and the growing North Kivu carry-over.)

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7. **Convention B** (cut-offs 25 Oct, 1 Nov, 8 Nov, 15 Nov, 22 Nov):

    h=0 (d = 6,5,4,3,2,1,0) : .315+.248+.186+.127+.073+.034+.012 = 0.995 ⇒ 0.1421429
    +1  (d = 13…7)          : .717+.680+.635+.584+.526+.460+.388 = 3.990 ⇒ 0.5700000
    +2  (d = 20…14)         : .877+.862+.845+.826+.804+.779+.750 = 5.743 ⇒ 0.8204286
    +3  (d = 27…21)         : .942+.935+.928+.921+.912+.901+.890 = 6.429 ⇒ 0.9184286
    +4  (d = 34…28)         : .967+.965+.962+.959+.956+.952+.948 = 6.709 ⇒ 0.9584286

**Convention A** (cut-offs 24 Oct, 31 Oct, 7 Nov, 14 Nov, 21 Nov; Sunday 25 Oct contributes 0 at h = 0):

    h=0 (d = 5,4,3,2,1,0,−1) : .248+.186+.127+.073+.034+.012+0 = 0.680 ⇒ 0.0971429
    +1  (d = 12…6)           : .680+.635+.584+.526+.460+.388+.315 = 3.588 ⇒ 0.5125714
    +2  (d = 19…13)          : .862+.845+.826+.804+.779+.750+.717 = 5.583 ⇒ 0.7975714
    +3  (d = 26…20)          : .935+.928+.921+.912+.901+.890+.877 = 6.364 ⇒ 0.9091429
    +4  (d = 33…27)          : .965+.962+.959+.956+.952+.948+.942 = 6.684 ⇒ 0.9548571

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 × 0.0971429 + 0.4 × 0.1421429 = 0.0582857 + 0.0568571 = 0.1151429
    +1  : 0.6 × 0.5125714 + 0.4 × 0.5700000 = 0.3075429 + 0.2280000 = 0.5355429
    +2  : 0.6 × 0.7975714 + 0.4 × 0.8204286 = 0.4785429 + 0.3281714 = 0.8067143
    +3  : 0.6 × 0.9091429 + 0.4 × 0.9184286 = 0.5454857 + 0.3673714 = 0.9128571
    +4  : 0.6 × 0.9548571 + 0.4 × 0.9584286 = 0.5729143 + 0.3833714 = 0.9562857

Multiply by `π = 0.73` to get cumulative completeness of the cohort:

    h=0 : 0.1151429 × .73 = 0.0840543  ⇒ unreported = 1 − 0.08405 = **0.916**
    +1  : 0.5355429 × .73 = 0.3909463
    +2  : 0.8067143 × .73 = 0.5889014
    +3  : 0.9128571 × .73 = 0.6663857
    +4  : 0.9562857 × .73 = 0.6980886

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3909463 − 0.0840543 = 0.3068920 → **0.307**
    +2 : 0.5889014 − 0.3909463 = 0.1979551 → **0.198**
    +3 : 0.6663857 − 0.5889014 = 0.0774843 → **0.077**
    +4 : 0.6980886 − 0.6663857 = 0.0317029 → **0.032**
    Σ late = 0.6140343 = 0.614 ; residual at +4 = 0.91595 − 0.61403 = **0.302**
    (model value 1 − 0.6980886 = 0.3019114 ✓)

    still_unreported : +1 0.916 − 0.307 = 0.609 ; +2 0.916 − 0.505 = 0.411 ;
                       +3 0.916 − 0.582 = 0.334 ; +4 0.916 − 0.614 = 0.302

Of the 0.302: `1 − π = 0.270` is the permanent component and ≈**0.032** is still in the pipeline beyond four weeks.

**Round-on-round comparison, like for like.** Last round (anchor on the week-end) the single convention gave
**0.889**; the same week-end convention this round gives **1 − 0.1421429 × 0.73 = 0.896**. The +0.007 is the net of
a 0.34-day-longer case median (which cuts horizon-0 completeness from 0.1494 to 0.1421) and the one-point `π` cut.
The *blended* headline is 0.916; **0.020 of the 0.027 gap to last round is simply the anchor arriving one day short
of the week-end. Readers comparing rounds should compare 0.889 → 0.896, not 0.889 → 0.916.**

### 4.3 Worked arithmetic — DRC deaths

**Convention B:**

    h=0 (d = 6…0)   : .619+.564+.498+.393+.273+.145+.043 = 2.535 ⇒ 0.3621429
    +1  (d = 13…7)  : .825+.807+.787+.763+.736+.703+.665 = 5.286 ⇒ 0.7551429
    +2  (d = 20…14) : .904+.896+.887+.877+.866+.854+.841 = 6.125 ⇒ 0.8750000
    +3  (d = 27…21) : .940+.936+.933+.928+.923+.917+.911 = 6.488 ⇒ 0.9268571
    +4  (d = 34…28) : .955+.954+.953+.952+.950+.948+.944 = 6.656 ⇒ 0.9508571

**Convention A:**

    h=0 (d = 5,4,3,2,1,0,−1) : .564+.498+.393+.273+.145+.043+0 = 1.916 ⇒ 0.2737143
    +1  (d = 12…6)           : .807+.787+.763+.736+.703+.665+.619 = 5.080 ⇒ 0.7257143
    +2  (d = 19…13)          : .896+.887+.877+.866+.854+.841+.825 = 6.046 ⇒ 0.8637143
    +3  (d = 26…20)          : .936+.933+.928+.923+.917+.911+.904 = 6.452 ⇒ 0.9217143
    +4  (d = 33…27)          : .954+.953+.952+.950+.948+.944+.940 = 6.641 ⇒ 0.9487143

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 × 0.2737143 + 0.4 × 0.3621429 = 0.1642286 + 0.1448571 = 0.3090857
    +1  : 0.6 × 0.7257143 + 0.4 × 0.7551429 = 0.4354286 + 0.3020571 = 0.7374857
    +2  : 0.6 × 0.8637143 + 0.4 × 0.8750000 = 0.5182286 + 0.3500000 = 0.8682286
    +3  : 0.6 × 0.9217143 + 0.4 × 0.9268571 = 0.5530286 + 0.3707429 = 0.9237714
    +4  : 0.6 × 0.9487143 + 0.4 × 0.9508571 = 0.5692286 + 0.3803429 = 0.9495714

Multiply by `π = 0.85`:

    h=0 : 0.3090857 × .85 = 0.2627228  ⇒ unreported = 1 − 0.26272 = **0.737**
    +1  : 0.7374857 × .85 = 0.6268628
    +2  : 0.8682286 × .85 = 0.7379943
    +3  : 0.9237714 × .85 = 0.7852057
    +4  : 0.9495714 × .85 = 0.8071357

    late : +1 0.6268628 − 0.2627228 = 0.3641400 → **0.364**
           +2 0.7379943 − 0.6268628 = 0.1111315 → **0.111**
           +3 0.7852057 − 0.7379943 = 0.0472114 → **0.047**
           +4 0.8071357 − 0.7852057 = 0.0219300 → **0.022**
    Σ late = 0.5444129 = 0.544 ; residual at +4 = 0.73728 − 0.54441 = **0.193**
    (model value 1 − 0.8071357 = 0.1928643 ✓)

    still_unreported : +1 0.737 − 0.364 = 0.373 ; +2 0.737 − 0.475 = 0.262 ;
                       +3 0.737 − 0.522 = 0.215 ; +4 0.737 − 0.544 = 0.193

Of the 0.193: 0.150 permanent (`1 − π`) + ≈**0.043** slow pipeline.
Like-for-like: last round's week-end convention gave **0.685**; this round's week-end convention gives
**1 − 0.3621429 × 0.85 = 0.692** — **+0.007**, from a 0.06-day-longer death median and the one-point `π` cut. The
blended 0.737 is 0.045 above the pure-B figure purely because the anchor is a day short.

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by two things:

- a **level** `U` — the fraction of the cohort not reported by `current_week_ending`; and
- a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* that arrive in weeks +1…+4, with `Σc ≤ 1`.

Then, identically on every path,

    late_+k  = U · c_k                        and        still_+k = U · (1 − Σ_{j≤k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile, the four shares
are driven by one common speed factor plus bar-specific noise. Independence remains the honest reading: the level is
driven by `π`, by the *location* of the delay distribution and (this round) by the publication convention, whereas
the speed is driven by the *shape* of the right tail (alert verification, investigation, burial carry-over,
provincial reconciliation, security). Assuming them comonotone would artificially narrow the late bars.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.335053, 0.216119, 0.084594, 0.034612) , Σ = 0.670378 , residual share s4 = 0.329622
             check 0.91595 × (0.3351, 0.2161, 0.0846, 0.0346, 0.3296) = (0.307, 0.198, 0.077, 0.032, 0.302) ✓
    deaths : c = (0.493899, 0.150732, 0.064036, 0.029745) , Σ = 0.738412 , residual share s4 = 0.261588
             check 0.73728 × (0.4939, 0.1507, 0.0640, 0.0297, 0.2616) = (0.364, 0.111, 0.047, 0.022, 0.193) ✓

Cumulative residual shares: cases s = (0.664947, 0.448828, 0.364234, 0.329622);
deaths s = (0.506101, 0.355369, 0.291333, 0.261588).

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.455, 0.235, 0.055, 0.022) , s = (0.545, 0.310, 0.255, 0.233)
           SLOW : c = (0.190, 0.185, 0.130, 0.070) , s = (0.810, 0.625, 0.495, 0.425)
    deaths FAST : c = (0.620, 0.160, 0.038, 0.017) , s = (0.380, 0.220, 0.182, 0.165)
           SLOW : c = (0.355, 0.142, 0.096, 0.056) , s = (0.645, 0.503, 0.407, 0.351)

The FAST case rests on: **WHO ESR 23 reproducing INSP to the unit at five checkable figures**, i.e. the pipeline is
externally verified again; the 22 → 24 October dip-and-rebound (51 then 88 cases, trough/peak pair mean 69.5 against
a six-day mean of 70.33) — a full recovery inside two days at national scale; the day's lab positives equalling the
day's confirmations 6/6; sample volume **+15.7% with positivity down 0.96 points** and the laboratory network at
~10% of a >5 000/day nominal capacity; contact follow-up **+5.6 points to 84.61%**; transfers up to 49.74%;
South Kivu transmitting again. The SLOW case rests on: the **23 October verification failure** (84.2%; NK 626
unverified of 2 074 with **972 carried over**); **232 uninvestigated validated suspects**, implying ≈50 pending
confirmations = **11.9% of the week**; the **−10 case / −1 death North Kivu reconciliation on 21 October**, ending
fourteen clean weeks; Ituri post-mortem swab coverage down 5.1 points with 22 of 78 alerts unperformed on
24 October; the North Kivu burial carry-over at ≈49 alerts/day; **named security incidents against response teams**
at PK 15 (Buta road), Musienene, Mambasa/Mandima and Bafwasende; only **four provinces transmitting alert data on
24 October**; the Ituri allocation block at 493, un-enumerated for 8 days; Nord-Ubangi with no in-province
laboratory.

Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.185, 0.470],
`c2` to [0.172, 0.325], `c3` to [0.050, 0.160], `c4` to [0.018, 0.078], `s1`…`s4` to [0.530, 0.820], [0.300, 0.640],
[0.248, 0.510], [0.226, 0.442]; death `c1` to [0.348, 0.632], `c2` to [0.098, 0.222], `c3` to [0.032, 0.102],
`c4` to [0.013, 0.054], `s1`…`s4` to [0.372, 0.655], [0.212, 0.512], [0.175, 0.415], [0.160, 0.360].

**Level ranges.** Cases `U` 90% CI **[0.850, 0.955]**; deaths `U` 90% CI **[0.620, 0.830]**. Both are **wider than
last round** (0.105 against 0.108 for cases — essentially unchanged; 0.210 against 0.205 for deaths), because the
A/B convention spread has reappeared and must sit inside the interval:

    pure-A / pure-B corners : cases  1 − 0.73 × 0.0971429 = 0.929  and  1 − 0.73 × 0.1421429 = 0.896
                              deaths 1 − 0.85 × 0.2737143 = 0.767  and  1 − 0.85 × 0.3621429 = 0.692
    cases  : π ∈ [0.66, 0.80] and blended horizon-0 completeness C0 ∈ [0.085, 0.175]
             (C0 = 0.175 corresponds to an onset→report median of ≈6.8 d, C0 = 0.085 to ≈11.5 d)
             fast/complete corner : 1 − 0.80 × 0.175 = 0.860 ; slow corner : 1 − 0.66 × 0.085 = 0.944
             widened to [0.850, 0.955] to contain both convention corners and to stretch the lower tail
             towards the notification-date reading (below)
    deaths : π ∈ [0.78, 0.91] and C0 ∈ [0.235, 0.405] (death median 4.03 ± ≈1.3 d)
             corners : 1 − 0.91 × 0.405 = 0.631 and 1 − 0.78 × 0.235 = 0.817
             widened to [0.620, 0.830] for the attribution tail, the burial carry-over and the +0.014
             growth-weighting sensitivity of §4.1

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)`, this is done directly on the
log-ratios:

    L(U_cases)  : down ln(0.916/0.850) = ln(1.077647) = 0.074784 ;  up ln(0.955/0.916) = ln(1.042576) = 0.041697
    L(U_deaths) : down ln(0.737/0.620) = ln(1.188710) = 0.172881 ;  up ln(0.830/0.737) = ln(1.126187) = 0.118827
    lo90 = median · exp(−√(L_U,down² + L_x,down²))   hi90 = median · exp(+√(L_U,up² + L_x,up²))

Worked example, **case `late_+1`**: median 0.91595 × 0.335053 = 0.30689.

    L_c,down = ln(0.335053/0.185) = ln(1.811097) = 0.593933
    L_c,up   = ln(0.470/0.335053) = ln(1.402763) = 0.338444
    L_down   = √(0.074784² + 0.593933²) = √(0.005593 + 0.352757) = √0.358350 = 0.598623
    L_up     = √(0.041697² + 0.338444²) = √(0.001739 + 0.114544) = √0.116283 = 0.341003
    lo90 = 0.30689 · e^(−0.598623) = 0.30689 × 0.549568 = **0.169**
    hi90 = 0.30689 · e^(+0.341003) = 0.30689 × 1.406363 = **0.432**

Worked example, **death `still_+2`**: median 0.73728 × 0.355369 = 0.262006.

    L_s,down = ln(0.355369/0.212) = ln(1.676269) = 0.516571 ; L_s,up = ln(0.512/0.355369) = ln(1.440754) = 0.365167
    L_down   = √(0.172881² + 0.516571²) = √(0.029888 + 0.266846) = √0.296734 = 0.544733
    L_up     = √(0.118827² + 0.365167²) = √(0.014120 + 0.133347) = √0.147467 = 0.384015
    lo90 = 0.262006 × e^(−0.544733) = 0.262006 × 0.579997 = **0.152**
    hi90 = 0.262006 × e^(+0.384015) = 0.262006 × 1.468168 = **0.385**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.850 | 0.916 | 0.955 |
| cases | late +1 / +2 / +3 / +4 | 0.169 / 0.156 / 0.046 / 0.016 | 0.307 / 0.198 / 0.077 / 0.032 | 0.432 / 0.299 / 0.147 / 0.072 |
| cases | still +1 / +2 / +3 / +4 | 0.480 / 0.273 / 0.226 / 0.205 | 0.609 / 0.411 / 0.334 / 0.302 | 0.754 / 0.588 / 0.468 / 0.406 |
| deaths | unreported_this_week | 0.620 | 0.737 | 0.830 |
| deaths | late +1 / +2 / +3 / +4 | 0.246 / 0.070 / 0.023 / 0.009 | 0.364 / 0.111 / 0.047 / 0.022 | 0.479 / 0.167 / 0.076 / 0.040 |
| deaths | still +1 / +2 / +3 / +4 | 0.262 / 0.152 / 0.125 / 0.115 | 0.373 / 0.262 / 0.215 / 0.193 | 0.496 / 0.385 / 0.312 / 0.271 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median − w_X · (median − lo90)      hi_X = median + w_X · (hi90 − median)

e.g. case `unreported_this_week`: median − lo90 = 0.066, hi90 − median = 0.039, so
lo50 = 0.916 − 0.4100 × 0.066 = 0.889 and hi50 = 0.916 + 0.4100 × 0.039 = 0.932; every other CSV cell is the same
two multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and
approximately for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the
non-increasing-in-k and `≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile levels
(§7). Because each column is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k (and likewise on
the high side), monotonicity in k at the two endpoints implies it at every intermediate level.

**What changed relative to last round's intervals.** The case headline moves from a 90% CI of [0.830, 0.938] around
0.889 to [0.850, 0.955] around 0.916; the death headline from [0.585, 0.790] around 0.685 to [0.620, 0.830] around
0.737. Most of the level shift is the returning A/B convention spread, not new information. The **speed** bars are
*widened* on both sides: case `late_+1` from [0.186, 0.447] to [0.169, 0.432] with a markedly longer lower tail, and
`late_+2` from [0.141, 0.268] to [0.156, 0.299]; death `late_+1` from [0.236, 0.455] to [0.246, 0.479]. The widening
is earned by three things: the pending-confirmation queue more than doubled, to **11.9%** of the week's
confirmations; **investigation fell to 92.6%** with 232 suspects left uninvestigated; and the **first material
retrospective reconciliation in fourteen weeks**, which shows the provincial pipeline being actively re-worked.
Working the other way, the restoration of the WHO cross-check is what keeps the intervals from widening further.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.737) than for cases (0.916) because for ~60% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.27-day laboratory leg) and for the other ~40%
the death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is
symptom onset, ~8.6 days before it reaches the national count. But *relative to what is still missing*, death
attribution still drags longer: once the permanent floor is removed, **0.043 of the 0.193 death residual (22%)** is
live pipeline against **0.032 of the 0.302 case residual (11%)**, and the death CDF reaches only 0.955 at 34 days
against 0.967 for cases. The forcing evidence is the Ituri allocation block (**493 unallocated treatment-centre
deaths at 16 October, up from 408 on 8 September, with zero clearance and now 8 days dark**); the growing North Kivu
burial carry-over (≈48.7 alerts/day against ≈56.0 burials/day); Ituri burial failures of 21–23 bodies a day with
named resistance clusters at Bambu, Mangala, Fataki, Mandima and Aru; and a mortality picture resting on a
79.1%-complete onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

Sunday 25 October is unobserved, so the week's *report* total must be projected. The Sunday-ratio device was retired
last round as a predictor of levels, but the recent Sunday-to-Mon–Sat-mean ratios are consistent and used here only
to scale a context figure:

    Sun 11 Oct 88 against a Mon–Sat mean of 375/6 = 62.5 ⇒ ratio 1.408
    Sun 18 Oct 97 against a Mon–Sat mean of 390/6 = 65.0 ⇒ ratio 1.492   ⇒ mean ≈ 1.45
    week 43 Mon–Sat mean = 422/6 = 70.33  ⇒ Sun 25 Oct ≈ 1.45 × 70.33 ≈ 102  ⇒ week ≈ **520 cases**
    deaths : Sun 11 Oct 45 / (188/6 = 31.3) = 1.437 ; Sun 18 Oct 41 / (180/6 = 30.0) = 1.367 ⇒ mean ≈ 1.40
             week 43 Mon–Sat mean = 239/6 = 39.83 ⇒ Sun ≈ 56 ⇒ week ≈ **295 deaths**

**Cases.** Weekly absolute delay PMF `q = (0.084, 0.307, 0.198, 0.077, 0.032, ≈0.032 beyond)`; `Σ q = 0.730 = π` ✓.
Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series.

    g = 1.0591 (INSP Mon–Sat): g^−k = 0.944287, 0.891678, 0.841999, 0.795089, 0.750793
        Σ q_k g^−k = 0.0841 + 0.289802 + 0.176552 + 0.065255 + 0.025204 + 0.023875 = 0.664788
        ⇒ N_cases ≈ 520 / 0.664788 = 782
    g = 1.0335 (WHO ESR 23 21-day equivalent, +10.4% over 21 days):
        g^−k = 0.967586, 0.936223, 0.905880, 0.876518, 0.848105
        Σ q_k g^−k = 0.0841 + 0.296952 + 0.185372 + 0.070206 + 0.027786 + 0.026970 = 0.691386
        ⇒ N_cases ≈ 520 / 0.691386 = 752
    geometric-mean g = √(1.0591 × 1.0335) = 1.0462 : Σ ≈ 0.678 ⇒ N_cases ≈ 767

    ⇒ central **N_cases(19–25 Oct) ≈ 760**, plausible range **730–790**.

| DRC cases | fraction | ≈ count (N ≈ 760) |
|---|---|---|
| in this week's report | 0.084 | ~64 |
| late at +1 (w/e 1 Nov) | 0.307 | ~233 |
| late at +2 (w/e 8 Nov) | 0.198 | ~150 |
| late at +3 (w/e 15 Nov) | 0.077 | ~59 |
| late at +4 (w/e 22 Nov) | 0.032 | ~24 |
| **still missing after +4** | **0.302** | **~230** (~205 permanent + ~24 pipeline) |

Sum check: 64 + 233 + 150 + 59 + 24 + 230 = 760 ✓. Note the week's *report* carries ~520 confirmations while only
~64 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is
the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.263, 0.364, 0.111, 0.047, 0.022, ≈0.043 beyond)`; `Σ q = 0.850 = π` ✓. `Report_t ≈ 295`.

    g = 1.3278 (INSP Mon–Sat — almost certainly an over-reading, §3.1):
        g^−k = 0.753125, 0.567197, 0.427170, 0.321713, 0.242291
        Σ q_k g^−k = 0.2627 + 0.274213 + 0.063016 + 0.020162 + 0.007046 + 0.010419 = 0.637856
        ⇒ N ≈ 295 / 0.637856 = 462
    g = 1.0243 (WHO ESR 23 21-day equivalent, +7.5% over 21 days):
        g^−k = 0.976277, 0.953117, 0.930503, 0.908424, 0.886868
        Σ q_k g^−k = 0.2627 + 0.355463 + 0.105891 + 0.043920 + 0.019894 + 0.038135 = 0.826003
        ⇒ N ≈ 295 / 0.826003 = 357
    geometric-mean g = √(1.3278 × 1.0243) = 1.166218 : Σ = 0.718123 ⇒ N ≈ 295 / 0.718123 = 411
    Cross-check via the ascertainment-corrected CFR: 41.7% applied to a cohort roughly one week earlier
    (week 42 re-solved with this round's q and g_geo for cases: 486 / 0.696 ≈ 698) gives 0.417 × 698 ≈ 291.
    Take **N_deaths ≈ 370 (range 300–430)**, the deconvolution range pulled down towards the CFR cross-check.

Then on-time ~97; late +1 ~135, +2 ~41, +3 ~17, +4 ~8 (~201 late in total); still missing after +4 ~71
(~56 permanent + ~15 pipeline). Sum check: 97 + 135 + 41 + 17 + 8 + 71 = 369 ≈ 370 ✓. **This column is by far the
most fragile in the file this round**, because the two death-growth readings disagree by a factor of 13 in their
excess over 1 (+32.8% vs +2.4% per week) and because the Sunday projection is itself an extrapolation.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-10-20, cohort week 42) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "**No WHO weekly covers the cohort week or the week before it**; ESR 21 (data as of 4 October) is the newest. Two consecutive cohort weeks sit outside any independent weekly check" — the explicit main reason the speed bars were widened | **ESR 23 exists, data as of 19 October**, and it reproduces INSP **exactly** at five checkable figures: 572 cases and 265 deaths since ESR 22; cumulative 9 637 / 4 646; 1 466 vs 1 328 cases; 692 vs 644 deaths. **Zero retrospective divergence** between WHO and INSP over 12–19 October | uncertainty 5 is **resolved favourably**. It is the single reason the level intervals were not widened further, and it tempers the `π_cases` cut to one point |
| "Thirteenth consecutive week with no case-side backlog dump; the single −1 traces to a documented internal inconsistency, not a reclassification" | **the clean run ended**: 21 October carries **−10 cases and −1 death**, traced entirely to **North Kivu** (provincial cumulative 2 146 → 2 163 against 27 stated new cases). This is a genuine provincial reconciliation, not an arithmetic slip | far tails **cut** (cases .971 → .967, deaths .958 → .955); the `+1`/`+2` bars widened; the sign of the revision (downward) is noted so it is **not** read as a backlog dump |
| "The alert queue re-formed: 571 unverified, 81 uninvestigated, implied pending ≈26 = **5.3%** of the week"; `+1`/`+2` widened on that basis | **it got substantially worse**: 854 unverified/unclassified over six days (142/day vs 82/day), **232 uninvestigated**, implied pending ≈50 = **11.9%** of the week; the 23 October national verification rate fell to **84.2%** with **972 North Kivu alerts carried over** | `+1`/`+2` widened **again**, with the slow corner of the speed scenario pushed further out (case `c1` slow 0.215 → 0.190) |
| "`π_cases` held at 0.74 on volume +9.2% at positivity +0.5 points — a scale-up keeping pace, not broadening; damp rather than chase" | **volume +15.7% at positivity −0.96 points** — this time a genuine *broadening*. But simultaneously the **incremental CFR jumped 11.7 points to ~58%** and the post-mortem share of confirmations rose 27.7% → 34.1% | `π_cases` **cut one point to 0.73**: the broadening is about volume, the CFR jump is about *who* is found, and the latter bears directly on non-fatal ascertainment. One point, not two (the damping rule) |
| "`π_deaths` held at 0.86, supported by death-weighted post-mortem coverage of **0.793**" | coverage fell to **0.762**, driven by Ituri (71.1% → 66.1%, with **22 of 78 burial alerts unperformed on 24 October** because of community resistance — loss, not delay) | `π_deaths` **cut one point to 0.85**; implied true CFR 41.5% → 41.7%, still inside the stable 40.8–42.0% band of all prior rounds |
| "North Kivu burial carry-over ≈44.5 alerts/day against ≈56.8 burials/day = **0.78 d** of queueing; treated as delay, not loss" | the carry-over **grew** to ≈48.67/day against ≈56.0 burials/day = **0.869 d**, while swabs again exceeded burials (362 vs 336) with only **two** failures all week | the reading is **confirmed and retained**: still delay, not loss. The NK death→swab leg lengthens 1.15 → 1.24 d; NK coverage held at 0.95 |
| "Lab/isolation leg 1.20 d on measured suspect shares (pooled 0.653 from six province-days)" | only **two** province-day splits were published this week (Ituri 0.5522 on 19 Oct, 0.6433 on 21 Oct), and the **isolation stock rose 14.8%** (917 → 1 053) on a flat validated-suspect inflow | shares **pooled across eight province-days (0.640)**; leg recomputed to **1.27 d** (1.32 d on last round's share, 1.21 d on this week's own). The direction reversed: the leg lengthened |
| "Ituri allocation block at 493, 16 days dark" | still **493**, now re-dated by `context_summary.json` to the **Ituri health-zone table of 16 October 2026** — so 8 days dark at the anchor, with the same zero clearance | death far tail **cut** 0.958 → 0.955 rather than held, because the block is now joined by the growing NK carry-over and by named security incidents |
| "Anchor **on** the week-end for the first time; the A/B blend is dropped; level intervals narrow by the width of the vanished convention spread" | **the anchor is one day short again** (24 Oct vs week-end 25 Oct) | the **0.6 A / 0.4 B blend is reinstated**; level intervals re-widened by roughly the convention spread (cases 0.033, deaths 0.075). The like-for-like comparison is on the B column: **0.889 → 0.896** and **0.685 → 0.692** |
| "The Sunday report is a catch-up day, not a low day (Sat 17 Oct 40 → Sun 18 Oct 97)" | the within-week oscillation recurred but shifted to **Thu 22 Oct 51 → Sat 24 Oct 88**, with the pair mean 69.5 against a six-day mean of 70.33 — a full recovery, but over **two** days rather than one | the fast corner of the speed scenario is slightly **less** extreme than last round's (case `c1` fast 0.490 → 0.455) |
| "Pillar gaps moved to South Kivu (silent 13–16 Oct) and Sud-Ubangi" | **South Kivu transmitted again** (21, 23, 24 Oct). The gaps moved to **Nord-Ubangi** (210 alerts unclassified on 20 Oct, no in-province laboratory, no isolation structure) and to the number of reporting provinces (only **four** on 24 October) | the far tail is not raised on the South Kivu account; the Nord-Ubangi laboratory dependency is added to the SLOW scenario |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and essentially never revises them, so the occurrence-week
cohort's fill-in is not visible in the repo at any lag. Everything scoreable above is a test of the *inputs* to the
estimate (revision behaviour, testing direction, queue size, swab coverage and carry-over, the allocation block, the
suspect-share convention, the external cross-check), not of the estimate itself. That is uncertainty 1 and it
dominates all the others.

### 6.1 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is essentially not
   revised (§3.2). If the cohort were defined by notification/detection date — what INSP actually tabulates day to
   day — horizon-0 truncation would collapse to the aggregation leg alone (≈0.10–0.16 for both metrics). The lower
   90% tails are deliberately stretched towards that reading (cases lo90 0.850, deaths lo90 0.620) but not all the
   way.
2. **The publication-convention blend is a judgment call worth ±0.017 (cases) and ±0.038 (deaths) on the headline.**
   Pure-A gives 0.929 / 0.767 and pure-B gives 0.896 / 0.692. The 0.6/0.4 split is carried over from earlier rounds
   for comparability; the repo's own "(reported 25 October 2026)" tag on the 24 October data day supports A, the
   spec's wording supports B. Both corners are inside the 90% intervals.
3. **The incremental-CFR jump is the single most consequential new signal and its interpretation is uncertain.**
   Mon–Sat deaths +32.8% on cases +5.9% could be (i) genuinely worse non-fatal ascertainment, (ii) the ~8-day
   onset→death lag catching up with the week-41/42 case plateau, or (iii) a reporting fluctuation. WHO's own 21-day
   figures (+10.4% cases, +7.5% deaths) say it is mostly (iii) with some of (ii). I treated it as mainly a mix
   effect — raising the post-mortem pathway weight by 0.064 and cutting `π_cases` by one point — but if it is pure
   fluctuation, the case median is ~0.24 d too long and the case headline ~0.004 too high.
4. **The suspect share rests on only two province-days this week.** Pooling with week 42's six gives 0.640; this
   week's own two give 0.5978; last round's convention gives 0.653. The spread moves the lab/isolation leg between
   1.21 and 1.32 d, worth about ±0.05 d on the case median and about ±0.002 on the case headline. The Ituri reading
   of 0.5522 on 19 October is the lowest measured all outbreak and may reflect a transient admission surge rather
   than a changed mix.
5. **`π_cases` is cut on two signals pointing in opposite directions.** Testing broadened clearly (+15.7% volume,
   −0.96 points positivity) while the detection mix tilted hard toward fatal cases. 0.73 sets most of the `+4`
   residual (0.270 of 0.302). **The `+4` residual is the bridge to the separately estimated permanent undercount and
   should be reconciled against it, not read as an independent estimate of it.** The implied true CFR of 41.7%
   remains very high even for Bundibugyo and is still a warning that `π_deaths / π_cases` may be too close to 1.
6. **The 21 October −10 reconciliation is unexplained in the repo.** I read it as a North Kivu de-duplication during
   provincial harmonisation, by analogy with the documented 26–27 July North Kivu harmonisations in the same series.
   If instead it is a parsing or transcription error in the fallback pipeline (the GitHub mirror was not refreshed
   this run, and 22–24 October rest on the INSP fallback alone), then the clean-revision record is intact and the
   far tails were cut unnecessarily — worth about 0.003 on each `+4` residual.
7. **INSP's own counts do not always reconcile.** On 20 October the stated alert total (3 856) exceeds the sum of
   its components (3 795) by 61, and its own percentages reproduce on 3 795. The 23 October gap-fallback entry
   carries report number 162 against a PDF named 163. The 21 October national death statement (41) exceeds the
   cumulative step (40). Each is small, but together they indicate the reporting chain feeding this cohort week was
   itself imperfect, which is part of why the speed bars are wide.
8. **The Ituri swab count for 22 October is imputed.** No figure was published; I used that day's burials (47),
   justified by the five published days on which swabs track burials to within one or two (85→86, 54→53, 51→50,
   47→47, 56→56). If the true value were as low as 35, Ituri coverage would fall to 63.7% and the case median would
   lengthen by a further ≈0.01 d — immaterial. If it were as high as 60, coverage rises to 68.6%.
9. **The death→swab leg's North Kivu term is a queueing estimate, not a measurement.** 1.249 d weights Ituri's
   1.2460 d (66.1% coverage, on the standing linear calibration) against a North Kivu 1.24 d derived from Little's
   law on the burial pillar (48.67/56.0 = 0.869 d of queueing plus 0.37 d of same-day handling). Using last round's
   1.15 d instead would shorten the blend to 1.216 d and the death median by ≈0.02 d.
10. **The implied-count column is the most fragile part of the file**, for two compounding reasons: Sunday
    25 October is projected from a two-observation Sunday ratio, and the two death-growth readings (+32.8% Mon–Sat
    vs +2.4% WHO 21-day equivalent) disagree enough to move `N_deaths` between 357 and 462. The fractions in the CSV
    do **not** depend on this column.
11. **Signals the permitted evidence does not let me assess.** There is no line-list with paired onset and report
    dates for the cohort week — the only onset-curve completeness figure in the repo is the 3 August reading
    (3 066 of 3 874 = 79.1%), twelve weeks stale. There is no published per-specimen turnaround time, and none is
    sought: that would fall outside the safety boundary. There is no way to observe an occurrence-week cohort
    filling in, because INSP does not revise by occurrence date. The repo does contain one individually documented
    onset→confirmation interval this round — a case confirmed in Nigeria on 20 October with onset on 7 October —
    but it is **another country's surveillance system** and is deliberately **not** used to calibrate the DRC delay.
    Whether the Ituri allocation block is still growing is unknown (8 days dark), and the repo does not publish how
    many carried-over North Kivu burial alerts are ultimately resolved.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4).
- **Cases:** Σ late = 0.307 + 0.198 + 0.077 + 0.032 = 0.614; 0.916 − 0.614 = 0.302 = `still_+4` ✓.
  `still` = 0.609 / 0.411 / 0.334 / 0.302 = 0.916 − cumulative late (0.307 / 0.505 / 0.582 / 0.614) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.364 + 0.111 + 0.047 + 0.022 = 0.544; 0.737 − 0.544 = 0.193 = `still_+4` ✓.
  `still` = 0.373 / 0.262 / 0.215 / 0.193 = 0.737 − cumulative late (0.364 / 0.475 / 0.522 / 0.544) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.754 against cases
  `unreported_this_week` hi90 0.955 ✓ and lo90 0.480 against 0.850 ✓; deaths `still_+1` hi90 0.496 against 0.830 ✓
  and lo90 0.262 against 0.620 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4).
- Horizon week-endings 2026-11-01 / 11-08 / 11-15 / 11-22 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays);
  `horizon_week_ending` for horizon 0 is `current_week_ending` 2026-10-25 ✓.
- `anchor_date` 2026-10-24 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**9 964 / 4 841**, SitRep N°163) ✓; `current_week_ending` 2026-10-25 is the latest
  Sunday on or before `forecast_date` 2026-10-27 ✓, and the week extends one day past the anchor ✓.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/npi-summaries/npi_summary.json` or `data/pharma-summaries/pharma_summary.json`, with line references in §1
  and §3. No remembered or externally sourced delay distribution was used; no laboratory, sampling, diagnostic,
  clinical, infection-prevention, dosing or other operational-protocol material was used or reproduced — only
  population-level surveillance aggregates (counts, coverage rates, verification, investigation and transfer
  percentages, sample volumes and positivity, isolation, bed and burial-alert stocks, and nominal laboratory
  capacity).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
