# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-11-17** · information cutoff **2026-11-17T00:00Z** · `anchor_date` **2026-11-14** ·
`current_week_ending` **2026-11-15** (ISO week 46, Mon 9 Nov → Sun 15 Nov). Companion CSV:
`forecasts/future_underreporting/2026-11-17.csv` (**18 rows = DRC × 2 metrics × 9 quantities**, full 19-column
quantile header). First run for this date, no `_v` suffix; no previous file was overwritten.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **9 → 15 November 2026** *and will eventually be reported as
confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of the
four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the permanent-undercount
estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are excluded from the
denominator and estimated separately (the underreporting task). `still_unreported_fraction` at `+4` is the bridge to
that separate estimate.

**Prior.** No `prior_forecasts/` mount. The previous round's in-repo files —
`forecasts/future_underreporting/2026-11-10.csv` and `reasoning/2026-11-10_future-underreporting.md` (cohort week 45,
2–8 November) — are treated as the mounted previous forecast and are explicitly scored in §6.0 and revised, not
copied. Every figure below was re-read from the files refreshed on 2026-11-17; nothing is carried forward on the
strength of an older reasoning file's quotation.

**Six headline changes this round.**

1. **The cohort week is the cleanest-published week of the series on the case side, and the dirtiest on the death
   side.** All seven SitReps N°178–N°184 exist (no missing publication day, unlike week 45's absent 2 November), the
   narrative reproduces the series' cumulative totals **to the unit on all six observed cohort days**, and
   **WHO External Situation Report 25 (data as of 7 November)** independently reports **10 920 / 5 323** and
   **+388 cases / +197 deaths since ESR 24** — exactly the series' week-45 Mon–Sat increments (§3.1). Net
   notification-date revision over the cohort week = **0**. Against that, the **post-mortem ascertainment pillar
   deteriorated sharply** (§3.3): death-weighted national post-mortem coverage **0.751 → 0.687**.
2. **Testing broadened hard.** Mean national sample volume **460.00 → 569.50 / day (+23.8%)** with positivity
   **13.652% → 10.141% (−3.51 points)**; the day's laboratory positives equalled the day's national confirmations on
   **4 of 4** observed days; the only named laboratory backlog in the whole week is **18 Yakoma (Nord-Ubangi) samples
   pending on 12–14 November** and **3 of North Kivu's 309 samples still in process on 12 November**.
3. **The alert pipeline is the cleanest it has been.** Verification **100% on three of five observed days** with only
   **25 unverified alerts in total** (week 45: 323 over four days); **4 validated suspects uninvestigated** over five
   days (99.84% investigated); the implied pending-confirmation queue falls **3.0% → 0.3% of the week's
   confirmations**, the lowest reading of the series.
4. **Against all of that, the death pathway broke in three provinces.** North Kivu swabbed **4 of 71** bodies buried on
   9 November and **7 of 72** handled on 11 November; its swab coverage against alerts received fell
   **67.4% → 37.9%**. Ituri's burial swab failures ran at **18–20% a day (23 failures on each of 13 and 14 November)**
   and its swab coverage fell **64.8% → ~52.7%**. Tshopo carried out **no burial and swabbed no body on 9 and
   11 November** (provincial decree not executed), and Bas-Uélé performed **no safe burial on 12 November** for lack of
   community acceptance. WHO's weekly figures for the preceding week already showed Tshopo completion falling
   **96.8% → 55.3%**.
5. **Consequences.** `π_cases` **0.74 → 0.73**; `π_deaths` **0.85 → 0.84**; the laboratory/isolation leg lengthens
   **1.35 → 1.50 d**; the death→swab leg shortens **1.174 → 1.109 d** (the bodies that *are* swabbed are swabbed
   promptly; the ones that are not are mostly loss, not delay); the case median **8.525 → 8.678 d**; the death median
   **4.046 → 4.047 d** (flat); the case far tail **.969 → .968** (pure time-dilation), the death far tail
   **.953 → .947** (an explicit cut). Headlines: cases **0.914 → 0.916**, deaths **0.738 → 0.741**.
6. **The Ituri allocation block has finally been re-enumerated and is STATIC.** `context_summary.json` records that
   the **Ituri health-zone table of 12 November 2026 again carries 493 confirmed deaths "to be allocated"**, the same
   figure as on 16 October — "nearly a month later about 13% of the province's confirmed deaths still cannot be
   attributed to a health zone". It is therefore **not growing** (which removes last round's "hidden accumulating
   block" worry) but has had **zero clearance in 27 days**. It is an *attribution-by-health-zone* backlog inside an
   already-counted national total, and it is retained only as a tail risk, not as a driver.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation. Rows re-read 2026-09-01 → **2026-11-14**; last row `DRC,2026-11-14,11376,5568,3083,,,1681,`. **The 2026-11-08 row now exists** (10 990 / 5 354), closing week 45. **There is still no 2026-11-02 row** and no gap-fallback for it. The 2026-10-25 isolation blank and the 2026-10-07 / 2026-10-08 case-and-death blanks persist. The isolation column is wildly unstable inside the cohort week (651 → 981 → 1 676 → 1 538 → 1 055 → 1 681) and is handled in §3.4 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror now reaches **`latest_date` 2026-11-14** for cases, deaths, recovered and isolation, `latest_value` **11 376 / 5 568 / 3 083 / 1 681** — i.e. **the whole cohort week rests on the mirror, not on the fallback parser**, the reverse of last round. `insp_fallback` `date "2026-11-14"`, `report_number "184"`, `post_url` `insp.cd/sitrep-n184-mve-bdbv-14-11-2026/`, but `values: {}` (nothing extracted; nothing needed). **No new `github_parser_conflicts` entry after 2026-11-06** — the cohort week is conflict-free. No `insp_gap_fallbacks` entry for 2026-11-02 |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for a sixth consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1178): day-by-day narrative for SitReps **N°178 → N°184**, i.e. 8–14 November — daily new cases with provincial split, confirmed deaths split community / treatment-centre, cumulative national totals, Ituri/Nord-Kivu shares, affected-health-zone counts (**67 of 178, 37.6% → 68 of 178, 38.2% on 11 November, Watsa in Haut-Uélé**); and the **WHO ESR 25 paragraph (data as of 7 November)**. Ituri record (line 2351): provincial cumulatives 7 654 / 3 613 (8 Nov) → **7 858 / 3 715** (14 Nov) plus ESR 25's Ituri 21-day comparison. North Kivu record (line 7035): 2 720 / 1 488 (8 Nov) → **2 860 / 1 590** (14 Nov) plus ESR 25's statement that the epicentre "continues to shift towards Nord-Kivu". Health-zone records (3139 Mongbwalu, 4062 Rwampara, 5020 Bunia, 5882 Nyankunde, 7773 Butembo, 8601 Katwa) used only for the provincial reconciliation of §2c |
| `data/npi-summaries/npi_summary.json` | line 1028 (**alert cascade 10, 11, 12, 13, 14 Nov**: alerts, live/death split, verified, validated, invalidated, investigated, transferred, reporting provinces); 2270 (**contact follow-up 9–14 Nov with denominators and provincial rates**); 3338 (**Ituri safe-burial alerts / burials / bodies swabbed / failures / postponements 8–14 Nov**, plus WHO's 30 Oct – 5 Nov weekly completion); 4361 (**national laboratory enumeration 9, 12, 13, 14 Nov with per-province samples and positives**); 6845 (**patients in isolation with provincial confirmed/suspected splits 9, 10, 11, 12 Nov**); 16496 (**North Kivu burial pillar 9–14 Nov incl. postponements and bodies secured-but-not-swabbed**, plus WHO's weekly completion); 22214 (**Tshopo burial pillar 9 and 11 Nov — zero burials, zero swabs**); 28374 (Bas-Uélé, no burial on 12 Nov); 10350, 13830, 15693, 19286, 23600 (ring/decontamination coverage, IPC, Ituri community alerts, Haut-Uélé burials) |
| `data/context-summaries/context_summary.json` | 4777 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**, the most recent onset week shaded as potentially incomplete; WHO's warning that increases may "reflect **retrospective data reconciliation (batch reporting)** and therefore do not necessarily represent new infections or deaths that occurred during the reporting period", with the most recent epidemiological week shaded incomplete; the **3 066 of 3 874 = 79.1%** onset-curve completeness at 3 August — **still the newest such reading in the repo**); 6011 (**contact follow-up 8–14 Nov with provincial detail**); 7000 (**surveillance-site reporting completeness 11–14 Nov by province** — new this round); 9180 (**the Yakoma pending-sample block, 12–14 Nov**); 11740, 13194 (points of control, ambulances); 14831 (**isolation stocks 10–14 Nov, including the explicit note that Ituri's published occupancy figures "do not reconcile with each other"**); 15485 (Ituri burial pillar 13–14 Nov); **16285 (the Ituri health-zone table of 12 November 2026 again carrying 493 confirmed deaths "to be allocated", the same figure as 16 October)**; 2574 (IPC team/input shortages 10–11 Nov) |
| `data/pharma-summaries/pharma_summary.json` | not used for any quantity this round beyond confirming that no publication-date tag contradicts the D+1 convention used in §4.1; no clinical, dosing or vaccination content was read or used |

**Safety boundary.** Only population-level surveillance aggregates were taken from these files: counts, coverage
rates, verification / investigation / transfer percentages, sample *volumes* and *positivity*, bed and isolation
stocks, burial-alert, burial, postponement and swab-failure counts, contact-follow-up denominators and rates, and
surveillance-site reporting completeness. **No laboratory, sampling, diagnostic, clinical-management,
infection-prevention, dosing, vaccination or other operational-protocol content was retrieved, restated or used, and
none is reproduced here.** Several source records mix such material with the epidemiological aggregate (the
laboratory, case-management, IPC, decontamination, vaccination and logistics paragraphs in particular); in every case
only the aggregate was used and the rest ignored. Where a passage could not be separated cleanly it was left out. No
per-specimen turnaround time was sought or used.

---

## 2. Frame

**a) Calendar.** 2026-11-01 was established as a Sunday in earlier rounds; 1 Nov + 7 = 8 Nov (Sunday, last round's
`current_week_ending`) and 8 Nov + 7 = **15 Nov**, a Sunday. 15 Nov + 2 = **17 Nov**, a Tuesday — exactly as the
pipeline contract states. `current_week_ending` = the latest Sunday on or before `forecast_date` = **2026-11-15**.
ISO week 46 of 2026 runs Mon **2026-11-09** → Sun **2026-11-15**; that is the cohort.

**b) Anchor — one day short of the week-end, again.** The processed CSV's last row with cumulative confirmed cases or
deaths is **2026-11-14** (**11 376 / 5 568**, INSP SitRep N°184, and this time carried by the GitHub mirror itself).
So `anchor_date = 2026-11-14`, `anchor` = **11 376 cumulative confirmed cases** and **5 568 cumulative confirmed
deaths**. Six of the seven cohort days have had a reporting opportunity and all six took it; **Sunday 15 November has
not**. Effective publication gap anchor → `forecast_date` = **3 days**, the same as the last two rounds. Consequence:
the 0.6 A / 0.4 B publication blend stays (§4.1).

**c) Reconstructed daily series for the cohort week** (SitReps N°179–N°184; every value cross-checked against the
CSV):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE | samples (pos) |
|---|---|---|---|---|---|---|---|
| Sun 8 Nov | N°178 | 10 990 ✓CSV | 70 (Ituri 40, NK 23, HU 5, Tshopo 2) | 5 354 ✓CSV | 31 | 22 + 9 | — |
| **Mon 9 Nov** | N°179 | **11 042** ✓CSV | **52** (Ituri 30, NK 17, HU 5) | **5 387** ✓CSV | **33** | 19 + 14 | 557 (52, 9.3%) |
| **Tue 10 Nov** | N°180 | **11 114** ✓CSV | **72** (Ituri 44, NK 24, HU 3, N-Ubangi 1) | **5 433** ✓CSV | **46** | 30 + 16 | — |
| **Wed 11 Nov** | N°181 | **11 197** ✓CSV | **83** (Ituri 37, NK 41, HU 5) | **5 471** ✓CSV | **38** | 28 + 10 | — |
| **Thu 12 Nov** | N°182 | **11 254** ✓CSV | **57** (Ituri 25, NK 26, HU 4, Tshopo 2) | **5 505** ✓CSV | **34** | 19 + 15 | 602 (57, 9.5%) |
| **Fri 13 Nov** | N°183 | **11 316** ✓CSV | **62** (Ituri 40, NK 7, HU 13, Tshopo 2) | **5 532** ✓CSV | **27** | 14 + 13 | 485 (62, 12.8%) |
| **Sat 14 Nov** | N°184 | **11 376** ✓CSV | **60** (Ituri 28, NK 25, HU 2, Tshopo 5) | **5 568** ✓CSV | **36** | 14 + 22 | 634 (60, 9.5%) |
| **Sun 15 Nov** | — | *(no report; outside the series)* | — | — | — | — | — |

Province sums check on every cohort day: 30+17+5 = 52 ✓; 44+24+3+1 = 72 ✓; 37+41+5 = 83 ✓; 25+26+4+2 = 57 ✓;
40+7+13+2 = 62 ✓; 28+25+2+5 = 60 ✓. Death splits: 19+14 = 33 ✓; 30+16 = 46 ✓; 28+10 = 38 ✓; 19+15 = 34 ✓;
14+13 = 27 ✓; 14+22 = 36 ✓.

Six-day cohort totals (9–14 Nov), from the cumulative series:
cases 11 376 − 10 990 = **386**; stated 52+72+83+57+62+60 = **386** ⇒ **revision 0**;
deaths 5 568 − 5 354 = **214**; stated 33+46+38+34+27+36 = **214** ⇒ **revision 0**.

Provincial cross-check over 9–14 Nov (all from `spread_summary.json`):
**Ituri** cumulative 7 654 / 3 613 (8 Nov) → 7 684 → 7 728 → 7 765 → 7 790 → 7 830 → **7 858 / 3 715**;
7 858 − 7 654 = **204** cases = 30+44+37+25+40+28 ✓; deaths 3 715 − 3 613 = **102**.
**North Kivu** cumulative 2 720 / 1 488 (8 Nov) → **2 860 / 1 590** (14 Nov);
2 860 − 2 720 = **140** cases = 17+24+41+26+7+25 ✓; deaths 1 590 − 1 488 = **102** = 17+18+24+16+11+16 ✓.
**Others** = 386 − 204 − 140 = **42** cases (Haut-Uélé 5+3+5+4+13+2 = 19 … corrected: 5+3+5+4+13+2 = **32**,
Tshopo 0+0+0+2+2+5 = **9**, Nord-Ubangi **1**; 32+9+1 = 42 ✓) and 214 − 102 − 102 = **10** deaths.
Every provincial chain closes exactly.

Death shares used in §3.3 and §3.6: **Ituri 102/214 = 0.476636**, **North Kivu 102/214 = 0.476636**,
**others 10/214 = 0.046729** (sum 1.000001, rounding ✓). Last round: 0.5178 / 0.4213 / 0.0609 — **North Kivu's death
share has risen by 5.5 points and now equals Ituri's**, which matters because North Kivu is where the swabbing
pillar failed (§3.3).

**d) Country scope — DRC only, as specified.** No non-DRC figure enters this CSV; cross-border risk is the spillover
forecast's business.

**e) Repo-series integrity — the quietest week of the series.**

- The narrative's cumulative totals equal the CSV on **all six** cohort days and on 8 November.
- `github_parser_conflicts` has **no entry after 2026-11-06**; the ±1 pair that was the whole of week 45's "revision"
  has no successor.
- The GitHub mirror itself reaches 2026-11-14, so **no cohort day rests on the fallback parser**.
- **WHO ESR 25 (data as of 7 November)** reports **10 920 confirmed cases and 5 323 confirmed deaths** — the series to
  the unit — and **+388 cases / +197 deaths since ESR 24**, which equals the series' 2–7 November increments exactly
  (10 920 − 10 532 = 388; 5 323 − 5 126 = 197). This is the third consecutive independent confirmation that the
  **notification-date** series is not being retrospectively revised.

*Disagreements with the series, noted:*
1. **WHO ESR 25's 21-day count is internally inconsistent by 7 cases.** It reports "1 472 confirmed cases in
   18 October – 7 November against 1 388 in the preceding 21 days (+5.5%)". The series gives
   cum(17 Oct) − cum(26 Sep) = 9 455 − 8 067 = **1 388 ✓ exactly**, which pins WHO's window convention; on the same
   convention the recent window is cum(7 Nov) − cum(17 Oct) = 10 920 − 9 455 = **1 465**, not 1 472. And
   1 465/1 388 = **+5.55%**, which is WHO's own stated +5.5%, whereas 1 472/1 388 = +6.05%. So **WHO's percentage
   reproduces the series and WHO's count does not**; the 7-case gap is treated as a transcription artefact, not as
   evidence of revision. It is nevertheless carried as a ±0.5% ambiguity in the far tail (§4.1).
2. **The national isolation column does not reconcile with the same source's provincial enumeration** on at least
   11, 12 and 14 November (§3.4). This is the only materially dirty column in the cohort week.
3. The **Ituri burial line of 13 November** states "13 safe and dignified burial alerts were received (with 16
   postponements) and 67 burials were carried out (59%)" — 67/13 is impossible and the stated 59% implies ~113
   alerts. The day is **excluded** from the Ituri swab-coverage denominator (§3.3) and the alternative readings are
   given there.

*Unresolved items carried forward:* the missing 2026-11-02 data day (never backfilled); the 2026-10-07 / 2026-10-08
blanks; the 9 065/9 066 conflict at 11 October; the 2026-08-05 blank; the 2026-10-27 isolation conflict (936 vs 36);
the suspect columns ending 2026-08-04 / 2026-07-11; the mislabelled `national_suspected_cases_in_isolation` column;
the `insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25; and the 30 October `5058` vs `5372` death conflict
(resolved `github_retained`, unchanged).

**f) Horizons.** `+1` **2026-11-22**, `+2` **2026-11-29**, `+3` **2026-12-06**, `+4` **2026-12-13**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 15 Nov + 7 = 22 Nov; + 14 = 29 Nov; + 21 = 6 Dec; + 28 = 13 Dec; all
Sundays, and the first four Sundays strictly after `forecast_date` 2026-11-17).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments, and the WHO cross-check

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-10-04 | 8 603 | 487 | 4 148 | 224 |
| 2026-10-11 | 9 066 | 463 | 4 381 | 233 |
| 2026-10-18 | 9 552 | 486 | 4 602 | 221 |
| 2026-10-25 | 10 060 | 508 | 4 887 | 285 |
| 2026-11-01 | 10 532 | 472 | 5 126 | 239 |
| 2026-11-08 | **10 990** | **458** | **5 354** | **228** |
| **2026-11-15 (cohort)** | **11 376 at 14 Nov** | **386 in 6 days** | **5 568 at 14 Nov** | **214 in 6 days** |

Matched Mon–Sat comparison (the only like-for-like window, since Sunday 15 November is unobserved):

    cases  : week 45 (2–7 Nov) 10 920 − 10 532 = 388  ;  week 46 (9–14 Nov) 11 376 − 10 990 = 386
             386 / 388 = 0.994845  ⇒ −0.52%
    deaths : week 45 5 323 − 5 126 = 197             ;  week 46 5 568 − 5 354 = 214
             214 / 197 = 1.086294  ⇒ +8.63%
    incremental CFR, Mon–Sat : 197/388 = 50.77%  →  214/386 = 55.44%   ⇒ +4.67 points
    cumulative CFR : 5 568 / 11 376 = 48.945%   (7 Nov 48.746% ; 31 Oct 48.753%)

**WHO's independent windows** (`spread_summary.json`, ESR 25, data as of 7 November): 1 472 (stated) / **1 465
(series)** confirmed cases in 18 Oct – 7 Nov against **1 388** in 27 Sep – 17 Oct, **+5.5%**. Weekly equivalents:

    cases  : 1.0555^(1/3) : ln 1.0555 = 0.054022 , /3 = 0.018007 , exp = 1.018170  ⇒ +1.82% / week
    deaths : series analogue on the same windows — 18 Oct – 7 Nov 5 323 − 4 561 = 762 ;
             27 Sep – 17 Oct 4 561 − 3 901 = 660 ; 762/660 = 1.154545 over 21 days
             ln 1.154545 = 0.143698 , /3 = 0.047899 , exp = 1.049064               ⇒ +4.91% / week

Unlike last round, the two readings now **agree in sign** for both metrics (cases roughly flat to mildly rising,
deaths clearly rising). Uniform within-week occurrence weights are still used, and the sensitivity is computed in
§4.1: **−0.0001 (cases)** and **+0.004 (deaths)** on the headline.

Also from ESR 25: **51 of the 67 affected health zones (76.1%) in five provinces reported at least one new confirmed
case in 18 Oct – 7 Nov** (25 Ituri, 15 Nord-Kivu, 5 Haut-Uélé, 4 Tshopo, 2 Nord-Ubangi), 16 reported none; Ituri's
21-day total fell **763 → 696 (−8.8%)** while its confirmed deaths rose **363 → 397 (+9.4%)**; and WHO describes the
epicentre as "continuing to shift towards Nord-Kivu", which now holds 24.7% of cumulative confirmed cases at a case
fatality of 54.8% and supplied 46.1% of the cases reported since ESR 24.

### 3.2 Measured retrospective (backfill) magnitudes — zero, on a complete publication chain

Cases (stated new vs cumulative difference, day by day):

     9 Nov  11042 − 10990 = 52 ; stated 52 ⇒ 0
    10 Nov  11114 − 11042 = 72 ; stated 72 ⇒ 0
    11 Nov  11197 − 11114 = 83 ; stated 83 ⇒ 0
    12 Nov  11254 − 11197 = 57 ; stated 57 ⇒ 0
    13 Nov  11316 − 11254 = 62 ; stated 62 ⇒ 0
    14 Nov  11376 − 11316 = 60 ; stated 60 ⇒ 0
    ---------------------------------------------------------
    net revision over the cohort week = 0

Deaths:

     9 Nov  5387 − 5354 = 33 ; stated 33 ⇒ 0
    10 Nov  5433 − 5387 = 46 ; stated 46 ⇒ 0
    11 Nov  5471 − 5433 = 38 ; stated 38 ⇒ 0
    12 Nov  5505 − 5471 = 34 ; stated 34 ⇒ 0
    13 Nov  5532 − 5505 = 27 ; stated 27 ⇒ 0
    14 Nov  5568 − 5532 = 36 ; stated 36 ⇒ 0
    ---------------------------------------------------------
    net revision over the cohort week = 0

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0 →
0 → 0 → 0 → −1 → −10 (w43) → +3 (w44) → 0 (w45) → **0 (w46)**.
Death side: +15 (w32) → +3 (w33) → 0 (w34–w42) → −1 (w43) → 0 (w44) → 0 (w45) → **0 (w46)**.

Week 45's missing 2 November publication day has **not** been given its own row retrospectively — the content stayed
folded into the 3 November cumulative. So the one observed publication-gap event of this forecast series was
recovered **in the next day's cumulative and never unwound**, which is exactly the behaviour assumed when it was used
to support a fast `+1` last round.

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They say
nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives; cases with onset in
9–15 November that are not yet confirmed simply appear in *later* weeks' notification counts. That is precisely the
recoverable delay estimated here, and it is why `unreported_this_week` is large while measured retrospective revision
is zero.

A third, independent identity holds on **every one of the four cohort days with a laboratory enumeration**: the day's
national positives equal the day's national new confirmations — **52, 57, 62, 60** against stated 52, 57, 62, 60
(`npi_summary.json` line 4361). The laboratory-to-report step therefore adds **no** measurable delay once a specimen
has been analysed; the binding constraints are upstream (§3.3).

**The death *attribution* block: 493, now freshly enumerated and static.** `context_summary.json` line 16285 states
that the **Ituri health-zone table of 12 November 2026 again carries 493 confirmed deaths as "to be allocated"**, the
same figure as on 16 October, so that "nearly a month later about 13% of the province's confirmed deaths still cannot
be attributed to a health zone". Two readings follow, and they point in opposite directions:

- the block is **not growing** (223/233 in late August → 339 → 387 → 408 → 493 at 16 October → **493 at 12
  November**), so the mechanism that was inflating it has stopped — this *reduces* the death far-tail risk relative
  to last round's "22 days dark, possibly still growing" reading;
- the block has had **zero clearance in 27 days**, and these are deaths already inside the national cumulative that
  the system has not been able to attribute — the clearest in-repo evidence that *death* records move through the
  provincial consolidation step far more slowly than case records.

Net: the block is kept as a tail risk, not as the driver of the death far-tail cut; the cut in §4.1 is driven by the
swabbing collapse instead.

### 3.3 Confounders: testing broadened sharply, the alert queue cleared, post-mortem ascertainment collapsed

*Laboratory throughput and positivity — national, from `npi_summary.json` line 4361 (four of the seven cohort days
carry a national enumeration; 10, 11 and 15 November do not):*

| day | national samples | national positives | positivity |
|---|---|---|---|
| **9 Nov** | **557** | **52** | 9.3% |
| 10 Nov | — no enumeration — | — | — |
| 11 Nov | — no enumeration — | — | — |
| **12 Nov** | **602** | **57** | 9.5% |
| **13 Nov** | **485** | **62** | 12.8% |
| **14 Nov** | **634** | **60** | 9.5% |

    cohort week (9, 12, 13, 14 Nov — four enumerated days)
    Σ samples   = 557 + 602 + 485 + 634 = 2 278  ⇒ mean volume 569.50 / day
    Σ positives =  52 +  57 +  62 +  60 =   231  (= those four days' stated confirmations exactly)
    positivity  = 231 / 2 278 = 10.141%

    matched comparison
      week 46 (4 days)  : 2 278 samples, 231 positives ⇒ 569.50 / day at 10.141%
      week 45 (5 days)  : 2 300 samples, 314 positives ⇒ 460.00 / day at 13.652%
    ⇒ volume      460.00 → 569.50 = **+23.80%**
       positivity 13.652% → 10.141% = **−3.51 points** (a 25.7% relative fall)
       positives/day 62.8 → 57.8 = −8.0%

**Reading.** Volume up ~24% with positivity down 3.5 points is a strong **broadening** signature: the net is being
cast much more widely and catching proportionally far fewer positives. It is the single strongest argument this round
for a *higher* `π_cases`. Two cautions: the national enumeration covers only four of seven days, and the provincial
breakdowns explicitly include re-samples (9 November: North Kivu "131 new samples, 65 re-samples and 54 samples from
deaths"; 13 November: "78 new, 35 control re-samples and 37 deaths"), which inflate the volume and deflate the
positivity. The same convention applied in week 45, so the *direction* of the comparison is sound even if the level
is not a pure incident-sample rate.

**Named laboratory backlog, the smallest of the series.** `context_summary.json` line 9180: **18 samples from Yakoma
(Nord-Ubangi) pending analysis on 12 November and still pending on 13 November**, with the provincial RadiOne
laboratory being moved to Yakoma, and the Yakoma laboratory reported **non-functional on 14 November**; and **3 of
North Kivu's 309 samples of 12 November still being processed**. Against ~569.50 samples a day nationally that is
**~0.5% of a single day's throughput held up for three days** — materially smaller than week 45's 47 unanalysed
Beni/Butembo samples.

*Alert cascade — the pipeline is the cleanest of the series* (`npi_summary.json` line 1028; **no entry exists for
7, 8, 9 or 15 November**, so five of the seven cohort days are observed):

| day | alerts | live + deaths | verified | validated | % of alerts | investigated | transferred | uninvestigated | provinces |
|---|---|---|---|---|---|---|---|---|---|
| 9 Nov | — not in `npi_summary.json` | — | — | — | — | — | — | — | — |
| **10 Nov** | 4 157 | 4 007 + 150 | 4 148 (99.8%) | 563 | 13.6 | 562 | 306 | 1 | 7 |
| **11 Nov** | 4 429 | 4 267 + 162 | 4 413 (99.6%) | 525 | 11.9 | 522 | 267 | 3 | 6 |
| **12 Nov** | **2 390** | 2 314 + 76 | **100%** | 349 | 14.6 | 349 | 210 | 0 | 6 |
| **13 Nov** | 4 384 | 4 217 + 167 | **100%** | 612 | 14.0 | 612 | 277 | 0 | 7 |
| **14 Nov** | 4 108 | 3 980 + 128 | **100%** | 394 | 9.6 | 394 | 172 | 0 | 6 |

Internal checks: validated + invalidated = verified on every day (563+3 585 = 4 148 ✓; 525+3 888 = 4 413 ✓;
349+2 041 = 2 390 ✓; 612+3 772 = 4 384 ✓; 394+3 714 = 4 108 ✓).

    Σ alerts (10–14 Nov)  = 4 157 + 4 429 + 2 390 + 4 384 + 4 108 = **19 468** ⇒ 3 893.60 / day  (week 45: 3 982.75)
    Σ validated           =   563 +   525 +   349 +   612 +   394 = **2 443**  ⇒ **488.60 / day** (week 45: 526.50)
    validated-suspect rate among alerts = 2 443 / 19 468 = **12.549%**  (week 45: 13.219%)
    Σ investigated        =   562 +   522 +   349 +   612 +   394 = **2 439**
       ⇒ 2 439 / 2 443 = **99.84%** investigated (week 45: 99.38%) ; uninvestigated = **4** (week 45: 13)
    Σ transferred         =   306 +   267 +   210 +   277 +   172 = **1 232**
       ⇒ 1 232 / 2 443 = **50.43%**  (week 45: 60.78%) ⇒ −10.4 points
    unverified stock = 9 + 16 + 0 + 0 + 0 = **25** over five days = **5.0 / day**
       (week 45: 323 over four days = 80.75 / day)  ⇒ **−94%**

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification / classification over the five days   = 25 alerts
    validated-suspect rate among alerts                        = 12.549%
    ⇒ suspects implicitly pending from alerts                  ≈ 25 × 0.12549 = 3.14
    plus validated suspects not yet investigated               = 4
    ⇒ total suspects in the pipeline                           ≈ 7.14  ( = 0.015 days of the 488.6/day inflow )
    positivity among validated suspects over the same five days = 334 / 2 443 = 13.672%
       (334 = the five days' confirmations 72 + 83 + 57 + 62 + 60)
    ⇒ confirmations implicitly pending                         ≈ 7.14 × 0.13672 = 0.98 ≈ **1**
                                                               = 1 / 334 = **0.3% of those five days' confirmations**
                                                               (w45 3.0% ; w44 8.2% ; w43 11.9% ; w42 5.3% ;
                                                                w41 0.6% ; w40 10.7% ; w38 19.3% ; w37 13.0%)

**The lowest reading of the entire series.** Two cautions keep the speed bars from being narrowed on it: the
12 November alert volume (2 390) is **40% below** the week's other days and looks like a reporting dip rather than a
real fall, and only five of seven cohort days are observed with five to seven provinces transmitting.

*Contact follow-up: a partial recovery on a lighter workload* (`npi_summary.json` line 2270, `context_summary.json`
line 6011):

| day | seen / to follow | rate | provinces | lowest province |
|---|---|---|---|---|
| (8 Nov) | — / — | 79.2% | — | Tshopo 49.8%, NK 76.6% |
| **9 Nov** | 27 012 / 33 900 | **79.7%** | 6 | **Tshopo 56.1%**, NK 76.9%, Ituri 85.0% |
| **10 Nov** | 31 528 / 36 863 | **85.5%** | 6 | NK 79.1%, Tshopo 87.6%, Ituri 92.9% |
| **11 Nov** | 31 255 / 38 645 | **80.9%** | 5 | **NK 77.9%**, Ituri 83.5%; Sud-Ubangi transmitted nothing |
| **12 Nov** | 30 557 / 36 990 | **82.6%** | 5 | **NK 77.8%**, Ituri 88.6%; Sud-Ubangi nothing |
| **13 Nov** | 28 356 / 33 828 | **83.8%** | 6 | **Tshopo 77.6%**, NK 80.4%, Ituri 88.9% |
| **14 Nov** | 21 492 / 25 864 | **83.1%** | 5 | **Ituri 80.4%**, NK 82.8%; Sud-Ubangi nothing |

    Σ seen 170 200 / Σ to follow 206 090 = **82.59%**   (week 45: 81.35%) ⇒ **+1.24 points**
    mean workload 206 090 / 6 = **34 348.3 / day**      (week 45: 37 034.5) ⇒ **−7.3%**

The national threshold is 95% and INSP states the rate remained below it every day. The rate recovered modestly but
**the workload fell 7.3%** — fewer contacts under follow-up per unit of incidence is itself an adverse ascertainment
signal, and **Sud-Ubangi transmitted no contact data on three of six days**. This is treated as roughly neutral.

**Surveillance-site reporting completeness — a new, direct truncation measure** (`context_summary.json` line 7000,
11–14 November): **Ituri 92% → 94% → 94% → 95% (58 of 62 sites)**, **North Kivu 95% (20 of 21)**, **Tshopo 100%
(18 of 18)**, **Haut-Uélé 92% → 85%**, **Bas-Uélé 64% → 82% → 72%**, **South Kivu 56% (five of nine)**, **Sud-Ubangi
60% or nothing**, **Nord-Ubangi carrying "not available"** on several days. The two provinces carrying 89% of the
cohort's cases are reporting from 92–95% of their sites; the periphery is not. This is the first time this forecast
series has had a direct site-completeness reading for the cohort week, and it is one reason the case far tail is not
cut despite the peripheral gaps.

*Detection mix — deceased persons a smaller share of confirmations* (§2c): nationally, **124 of the week's 386
confirmations (32.12%) were community deaths found by post-mortem swab**, against 30.93% in week 45 and 33.42% in
week 44. The community-death share **of confirmed deaths** fell **0.610 → 0.579** while the intra-CTE share rose —
consistent with the swabbing failures below.

*Post-mortem ascertainment: the worst week of the series* (`npi_summary.json` lines 3338, 16496, 22214, 28374):

**Ituri** (burial data exist for all six cohort days):

| day | alerts received | burials (%) | bodies swabbed | failures / postponements |
|---|---|---|---|---|
| (8 Nov) | 77 | 64 (83%) | 59 of 68 | 4 failures, 9 postponements |
| **9 Nov** | 125 | 82 (66%) | **78** of 108 | **23 failures (18%)**, 20 postponements; Bunia 28 alerts → 14 burials, 13 postponed |
| **10 Nov** | 102 | 75 (74%) | **16** | — |
| **11 Nov** | 79 | 61 (77%) | **58** | 9 failures, 14 postponements |
| **12 Nov** | 65 (incl. 9 carried over) | 41 (63%) | **38** | 8 failures (12%), 14 postponements |
| **13 Nov** | *13 stated (59% implies ~113)* | 67 (59%) | **23** | **23 failures (20%)** |
| **14 Nov** | 73 (incl. carried over) | 55 (59%) | **44** | **23 failures/refusals (20%)** |

    Ituri swab coverage, same convention as prior rounds (swabbed / alerts), EXCLUDING the internally
    inconsistent 13 November line (§2e item 3):
        = (78 + 16 + 58 + 38 + 44) / (125 + 102 + 79 + 65 + 73) = 234 / 444 = **52.70%**
        (week 45: 199/307 = 63.34→64.82%)  ⇒ **−12.1 points**
    alternatives: including 13 November as published (257/457 = 56.24%) or on the implied ~113 alerts
        (257/557 = 46.14%) — both are worse than week 45; 52.70% is the central choice and the
        46–56% spread is carried into the uncertainty (§6.1 item 6)

**North Kivu** (line 16496):

| day | alerts received | burials | bodies swabbed | notes |
|---|---|---|---|---|
| **9 Nov** | 79 | 71 | **4** | — |
| **10 Nov** | — | 77 | **67** | — |
| **11 Nov** | 84 | 66 (72 bodies handled) | **7** | swabbing failures, **29 postponements** |
| **12 Nov** | — | 64 | **57** | 7 swabbing failures, 16 alerts postponed |
| **13 Nov** | 68 | 53 (55 bodies handled) | **~49** | 6 bodies not swabbed but **secured** at Mabalako, Vuhovi, Manguredjipa; 15 postponed |
| **14 Nov** | 59 | 53 (9 community, 42 health-facility, 2 ETC/transit) | **50** | 2 bodies not swabbed but secured; 20 postponed |

    coverage against alerts received, days with an alert count (9, 11, 13, 14 Nov)
        = (4 + 7 + 49 + 50) / (79 + 84 + 68 + 59) = 110 / 290 = **37.93%**   (week 45: 122/181 = 67.4%)
    coverage against burials carried out (all six days)
        = (4 + 67 + 7 + 57 + 49 + 50) / (71 + 77 + 66 + 64 + 53 + 53) = 234 / 384 = **60.94%**
          (week 45: 183/191 = 95.8%)
    postponement queue (Little's law), pooled over two weeks to avoid resting on one observation:
        postponed Σ = 23 (w45, one published day) + 29 + 16 + 15 + 20 (w46, four days) = 103 over five days
                    = 20.60 / day
        burials   Σ = 191 (w45, three days) + 384 (w46, six days) = 575 over nine days = 63.89 / day
        queue ≈ 20.60 / 63.89 = **0.3224 d**   (week 45 pooled reading: 0.665 d)
        plus a deferred-swab allowance from the explicitly "secured but not swabbed" bodies
             (6 on 13 Nov, 2 on 14 Nov) = 8 / 2 days = 4.0 / day against 63.89 burials/day = **0.063 d**
        ⇒ NK death→swab queue = 0.3224 + 0.063 = 0.385 d, plus the 0.37 d of same-day handling used in prior
          rounds ⇒ **0.755 → 0.76 d**   (week 45: 1.04 d)

**Reading, and why it cuts two different dials.** The bodies that *are* swabbed in North Kivu are now swabbed
promptly — the postponement queue halved — so the death→swab **leg shortens**. But a large and growing share of
bodies is **not swabbed at all**: 4 of 71 on 9 November and 7 of 72 on 11 November, with coverage against alerts
collapsing 67.4% → 37.9%. Those deaths are mostly *loss*, not delay, and belong in `π_deaths`, with a smaller
delay-flavoured residue (the "secured but not swabbed" bodies) in the tail. North Kivu's eventual post-mortem
coverage is therefore cut **0.90 → 0.86**, a strongly damped move against measured falls of 29.5 points (alerts
basis) and 34.9 points (burials basis); the damping reflects that two of six days drive the whole collapse and that
the 4 and 7 readings may be partial enumerations.

**Others.** **Tshopo carried out no safe burial and swabbed no body on 9 November (10 alerts, 10 failures attributed
to the non-execution of the provincial decree, 10 postponements) and again on 11 November (7 alerts, 7 failures, no
body swabbed, 3 postponed)**; the province did begin training three mobile burial teams (46 providers) on 10 and
12 November. **Bas-Uélé recorded three community death alerts on 12 November, carried out three swabs but no safe
burial, for lack of community acceptance.** Haut-Uélé on 11 November carried out four of six burials and swabbed two
bodies. "Others" eventual coverage is therefore cut **0.60 → 0.55**; the group carries only 4.7% of the week's
deaths, so the effect on the blend is 0.0023.

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (§2c)
        Ituri 102/214 = 0.476636 at 0.527 ; North Kivu 102/214 = 0.476636 at 0.86 ; others 10/214 = 0.046729 at 0.55
        = 0.476636 × 0.527 + 0.476636 × 0.86 + 0.046729 × 0.55
        = 0.251187 + 0.409907 + 0.025701 = **0.686795 → 0.687**
        (week 45: 0.751 ; w44: 0.749 ; w43: 0.762 ; w42: 0.793 ; w41: 0.781 ; w40: 0.793 ; w39: 0.768)

A fall of **6.4 points, the largest single-week fall of the series**. This is the main reason `π_deaths` is cut
0.85 → 0.84 and the death far tail is cut .953 → .947 (§4.1).

**WHO's weekly burial-completion figures for the week before the cohort** (30 Oct – 5 Nov, `npi_summary.json` lines
3338, 16496, 22214) give the same picture one week earlier and also show the workload rising: **Ituri 625 of 679
requests (92.0%)**, requests up from 575; **North Kivu 460 of 566 (81.3%)**, requests up from 453; **Tshopo 42 of 76
(55.3%)**, down from 96.8% in 26 Oct – 1 Nov, with community resistance, delayed family consent and health-worker
strikes named as causes.

*Security, strikes and other standing constraints, all in-repo:* **Tshopo's provincial burial decree still not
executed** (9 and 11 November, zero burials); a **strike affecting Tchomia (Ituri) on 10 November**; **IPC teams
insufficient at Mangala and Mandima with inputs lacking at Mandima and Mambasa on 10 and 11 November**; **North Kivu
ring activation very low** (2 of 17 = 11.8% on 10 November, 2 on 11 November, 12 of 31 = 38.7% on 12 November, 7 of
21 = 33.3% on 13 November, 8 of 30 = 26.7% on 14 November) with household decontamination at 16.7–42.9% and "a
notable deficit … in the direct provision of kits"; **Ituri rings 46 of 54 on 10 November but 31 of 51 on
14 November**; **one newly affected health zone (Watsa, Haut-Uélé) on 11 November**, taking the national count to
**68 of 178 (38.2%)** and 248 of 3 104 health areas (8.0%) — the first new zone in several weeks; **Ituri's
risk-communication reporting completeness 29% (eight of 28 health zones) on 8 November**.

### 3.4 Laboratory / isolation leg by Little's law

The national isolation column is **the dirtiest column of the cohort week**. Values and the same source's provincial
enumeration (`npi_summary.json` line 6845, `context_summary.json` line 14831):

| day | national (CSV) | Ituri | Ituri split | North Kivu | NK split | reconciles? |
|---|---|---|---|---|---|---|
| **9 Nov** | **651** | 364 | 124 conf + **240 susp** (0.659341) | — | — | doubtful (Ituri alone is 364) |
| **10 Nov** | **981** | 376 | 128 conf + **248 susp** (0.659574) | 604 | 132 conf + **472 susp** (0.781457) | **yes** (376 + 604 = 980) |
| **11 Nov** | **1 676** | occupancy 38% only | — | 540 | 127 conf + **413 susp** (0.764815) | **no** |
| **12 Nov** | **1 538** | 413 | 145 conf + **268 susp** (0.648910) | 540 | 127 conf + **413 susp** (0.764815) | **no** (413+540+99+10 = 1 062) |
| **13 Nov** | **1 055** | 419 | 146 conf + **273 susp** (0.651551) | ETC occupancy only | — | plausible |
| **14 Nov** | **1 681** | — | — | 482 | 116 conf + **366 susp** (0.759336) | **no** |

INSP itself flags the problem: `context_summary.json` line 14831 records that on 10 November Ituri "published an
overall occupancy of 7% alongside 50% for its suspect beds and 24% for its confirmed beds, **figures that do not
reconcile with each other**", and on 13 November that North Kivu's treatment-centre occupancy "does not correspond"
to the reported patient count.

    suspect share of the isolation stock — EIGHT province-day measurements inside the cohort week
      (0.659341 + 0.659574 + 0.781457 + 0.764815 + 0.648910 + 0.764815 + 0.651551 + 0.759336) / 8
      = 5.689799 / 8 = **0.711225**
      pooled with week 45's six (Σ 4.015270) over fourteen province-days
        = (5.689799 + 4.015270) / 14 = 9.705069 / 14 = **0.693219**

    mean national isolation stock — two independent estimates, because the CSV column cannot be used raw
      (i)  the four days not contradicted by the same source's provincial enumeration (9, 10, 13, 14 Nov)
           = (651 + 981 + 1 055 + 1 681) / 4 = 4 368 / 4 = **1 092.0**
      (ii) scaling the well-measured Ituri + North Kivu stock: complete days 10 Nov 376 + 604 = 980 and
           12 Nov 413 + 540 = 953 ⇒ mean 966.5, against week 45's complete days (1 Nov 896, 5 Nov 922) ⇒ 909,
           i.e. +6.3%; week 45's national mean was 1 025.60, so 1 025.60 × 1.0633 = **1 090.5**
      the two agree to 0.2%; take **1 087** (their rounded mean)

    mean daily inflow (validated suspects, 10–14 Nov) = 2 443 / 5 = **488.60 / day** (week 45: 526.50) ⇒ −7.2%
    mean daily laboratory throughput (9, 12, 13, 14 Nov) = 2 278 / 4 = **569.50 / day** (week 45: 460.00) ⇒ +23.8%

Four readings bracket the leg:

    this week's own shares (0.711225) : 1 087 × 0.711225 = 773.10 suspects
    pooled shares          (0.693219) : 1 087 × 0.693219 = 753.53 suspects

    own shares,    validated-suspect denominator : 773.10 / 488.60 = **1.5823 d**
    pooled shares, validated-suspect denominator : 753.53 / 488.60 = **1.5422 d**
    own shares,    laboratory-throughput denom.  : 773.10 / 569.50 = **1.3575 d**
    pooled shares, laboratory-throughput denom.  : 753.53 / 569.50 = **1.3231 d**

    chosen value : 0.7 × mean(validated readings) + 0.3 × mean(laboratory readings)
                 = 0.7 × (1.5823 + 1.5422)/2 + 0.3 × (1.3575 + 1.3231)/2
                 = 0.7 × 1.56225 + 0.3 × 1.34030 = 1.093575 + 0.402090 = 1.495665  ⇒ take **1.50 d**

Prior rounds: 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → 1.20 → 1.27 → 1.31 →
1.35 → **1.50**. The leg lengthens **1.35 → 1.50 d (+0.15)**: the isolation stock rose ~6%, the suspect share rose
0.669 → 0.711, and the validated-suspect inflow fell 7.2%, so the measured stock-to-flow ratio genuinely lengthened
even though laboratory throughput rose 24%. **Sensitivity:** using all six CSV days raw (mean 1 263.67) would give
**1.74 d**; using a two-week pooled stock (1 155.45) would give **1.59 d**. The chosen 1.50 d is the most conservative
of the three and is flagged as uncertainty 4.

### 3.5 Right-truncation flags, explicit

- **`anchor_date` is one day short of `current_week_ending`.** The series stops at 14 November; Sunday 15 November has
  had no reporting opportunity at all in the data available. INSP publishes on D+1, so the report *published* on the
  week-end carries data only through Saturday. That ambiguity is handled by the 0.6 A / 0.4 B blend (§4.1) and is
  worth **+0.019** on the case headline and **+0.044** on the death headline relative to the pure week-end reading.
- **Unlike week 45, no publication day is missing** — SitReps N°178 through N°184 all exist and all six observed
  cohort days reconcile exactly with the series.
- **Pillar coverage is uneven inside the cohort week:** the alert cascade covers **five of seven** days (nothing for
  9 or 15 November), the national laboratory enumeration **four of seven** (nothing for 10, 11 or 15 November), the
  isolation splits **eight province-days across five days**, contact follow-up **six of seven**, the Ituri burial
  pillar **six of seven** (one of them internally inconsistent) and the North Kivu burial pillar **six of seven**
  (two of them with alert counts missing).
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4777): national trends should be
  interpreted cautiously given reporting delays and retrospective data reconciliation, and increases may "reflect
  retrospective data reconciliation (batch reporting) and therefore do not necessarily represent new infections or
  deaths that occurred during the reporting period", with the shaded area of the most recent epidemiological week of
  its curve again marking the data as incomplete.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete".
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%**. Roughly **one confirmed case in five
  still never acquires an onset date**. This reading is now **fifteen weeks stale**.
- **Onset→death median 8 days** (WHO, `context_summary.json`, still the newest such figure): "a median interval of
  eight days from symptom onset to death, with almost half of deaths occurring within the first week of illness".
- **Pillar-level reporting gaps inside the cohort week itself** (§3.3): Sud-Ubangi transmitted no contact data on
  three of six days; South Kivu reported from 56% of its sites and Bas-Uélé from 64–82%; Nord-Ubangi's completeness
  was published as "not available" on several days; the 12 November alert total (2 390) is 40% below the week's other
  days; the Yakoma laboratory was non-functional on 14 November.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases over the six cohort days (series) = 214 / 386 = 0.5544   (week 45: 197/388 = 0.5077)
    incremental CFR on full weeks : 50.32% (11 Oct) → 45.47% (18 Oct) → 56.10% (25 Oct) → 50.64% (1 Nov)
                                    → 49.78% (8 Nov) → **55.44% (Mon–Sat, week 46)**
    cumulative CFR : 48.22% (4 Oct) → 48.18% (18 Oct) → 48.753% (31 Oct) → 48.746% (7 Nov) → **48.945% (14 Nov)**

The incremental CFR oscillates between 45% and 56% week to week, so the +4.67-point jump is at the top of its range
but not outside it; this tempers (without removing) the adverse read on case ascertainment.

Community-death share of confirmed deaths, national, 9–14 November (§2c):

    community : 19 + 30 + 28 + 19 + 14 + 14 = 124
    total     : 33 + 46 + 38 + 34 + 27 + 36 = 214
    share     : 124 / 214 = 0.579439  ⇒ take **0.579**
    (week 45 0.610 ; w44 0.625 ; w43 0.600 ; w42 0.611 ; w41 0.638 ; earlier 0.641 → 0.621 → 0.603 → 0.683)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds, on the six-day series
totals 386 cases / 214 deaths):

    post-mortem-confirmed (community deaths)         : 124 ⇒ 124 / 386 = 0.321244  (w45 0.309278)
    confirmed alive, then died in a treatment centre : 214 − 124 =  90 ⇒  90 / 386 = 0.233161  (w45 0.198454)
    confirmed alive and surviving                    : 386 − 214 = 172 ⇒ 172 / 386 = 0.445596  (w45 0.492268)
                                                       (0.321244 + 0.233161 + 0.445596 = 1.000001 ✓)

Weight moved **out of** the surviving pathway (−0.047) and into both fatal pathways — the reverse of last round. This
is the dominant driver of the **longer** case mean this week.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.109 d**, a *death-weighted provincial blend* (Ituri 102 deaths = 47.6636%, North Kivu 102 =
  47.6636%, others 10 = 4.6729%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒
  1.0 d, so slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.527 : 1.4 − 1.3746 × (0.527 − 0.549) = 1.4 + 0.030241 = **1.430 d**  (w45 1.264)
      North Kivu                  : pooled burial queue 0.3224 d + deferred-swab allowance 0.063 d + the same
                                    0.37 d of same-day handling used in prior rounds  ⇒ **0.755 → 0.76 d** (w45 1.04)
      others     , coverage 0.55  : 1.4 − 1.3746 × 0.001 = **1.399 d**                              (w45 1.330)
      blend : 0.476636 × 1.430 + 0.476636 × 0.76 + 0.046729 × 1.399
            = 0.681589 + 0.362243 + 0.065374 = 1.109206  ⇒ take **1.109 d**   [week 45: 1.174 d]

- **swab → national report = 1.50 d** (§3.4).
- **contact-derived detection share ≈ 0.23**, **held**. For a rise: contact follow-up +1.24 points, verification
  restored to 100% on three days, investigation 99.84%, transfer still reaching half of validated suspects. For a
  fall: the contact workload fell 7.3% on flat incidence, the transfer rate fell 10.4 points, North Kivu's follow-up
  sat at 77.8–82.8% all week and Sud-Ubangi transmitted nothing on three days. Offsetting ⇒ **held at 0.23**.

Weighted mean occurrence(onset) → national-report for **cases** (every pathway embeds the laboratory leg, so all
three move with the +0.15 d of §3.4; the prior round's components at a 1.35-d leg were community 10.524,
treatment-centre 8.080, contact-derived 4.080, late presenter 8.455):

    community-death pathway : 8.0 onset→death + 1.109 to swab + 1.50 lab = 10.609 d
    treatment-centre pathway: 8.000 + 0.08                               =  8.080 d
    surviving pathway       : 0.23 × (2.73 + 1.50) + 0.77 × (7.105 + 1.50)
                            = 0.23 × 4.230 + 0.77 × 8.605 = 0.972900 + 6.625850 = 7.598750 d

    0.321244 × 10.609   = 3.408078
  + 0.233161 ×  8.080   = 1.883941
  + 0.445596 ×  7.59875 = 3.385973
  = **8.677992 days**       (week 45: 8.525132 d)

Decomposition of the +0.152860 d, each step computed by hand:

    (a) new legs, OLD weights (.309278/.198454/.492268) and contact share 0.23 :
        0.309278 × (10.609 − 10.524) + 0.198454 × (8.080 − 8.080) + 0.492268 × (7.59875 − 7.44875)
      = 0.026289 + 0 + 0.073840 = **+0.100129**   ⇒ 8.525132 + 0.100129 = 8.625261
        ( = +0.150 lab leg at weight 1, −0.065 death→swab at weight 0.309 )
    (b) new weights, contact share unchanged : 8.677992 − 8.625261 = **+0.052731**
    total : +0.100129 + 0.052731 = **+0.152860**  ✓  (8.525132 + 0.152860 = 8.677992 ✓)

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~57.9% of them, and
near-simultaneous for the treatment-centre fraction:

    core mean = 0.579 × (1.109 swab + 1.50 lab + 1.0 provincial aggregation) + 0.421 × 1.80
              = 0.579 × 3.609 + 0.421 × 1.80 = 2.089611 + 0.757800 = **2.847411 d**   (week 45: 2.851640)

Essentially flat (−0.004 d): the 0.15-d longer laboratory leg is almost exactly cancelled by the 0.065-d shorter
death→swab leg and by the community share falling 0.610 → 0.579. Applying the same offset used in the last eleven
rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.0474 d** (week 45: 4.0516). The far
tail is **cut** (§4.1) because the swabbing collapse removes mass from the recoverable distribution's right-hand side
as well as from `π`.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 A / 0.4 B.** `anchor_date` (14 Nov) is one day short of
`current_week_ending` (15 Nov), so the blend used in every round since late September is retained.

- **Convention A (anchor-limited, weight 0.6).** Cut-offs **14 Nov, 21 Nov, 28 Nov, 5 Dec, 12 Dec**. This is what the
  repo can actually show, and it matches INSP's D+1 publication rule. Sunday 15 November has **−1** days available,
  so it contributes `F = 0` at h = 0.
- **Convention B (week-end, weight 0.4).** Cut-offs **15 Nov, 22 Nov, 29 Nov, 6 Dec, 13 Dec** — the literal reading of
  the spec's "reported by `current_week_ending`".

Days available (occurrence day → days to each cut-off):

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 9 Nov | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 10 Nov | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 11 Nov | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 12 Nov | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 13 Nov | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 14 Nov | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 15 Nov | −1 (F=0) | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

**Within-week occurrence weights — uniform, with the sensitivity stated.** This round, unlike last, the two growth
readings agree in sign for each metric (cases −0.52% Mon–Sat vs +1.82%/wk from WHO's 21-day windows; deaths +8.63%
Mon–Sat vs +4.91%/wk), so uniform is a mild rather than a forced compromise:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

**Sensitivity, computed by hand (convention B, horizon 0).**

    cases, daily factor 0.994845^(1/7) : ln 0.994845 = −0.005168 , /7 = −0.000738 , exp = 0.999262
      normalised w = (0.143172, 0.143066, 0.142961, 0.142855, 0.142750, 0.142645, 0.142539)  (Mon…Sun)
      Σ w F = .143172×.312 + .143066×.246 + .142961×.185 + .142855×.126 + .142750×.073
             + .142645×.034 + .142539×.012
            = .044670 + .035194 + .026448 + .017999 + .010421 + .004850 + .001710 = 0.141292
      against 0.141143 uniform ⇒ ×π 0.73 ⇒ the case headline would fall by **0.0001** (negligible)

    deaths, daily factor 1.086294^(1/7) : ln 1.086294 = 0.082777 , /7 = 0.011825 , exp = 1.011895
      normalised w = (0.137839, 0.139478, 0.141137, 0.142816, 0.144514, 0.146233, 0.147973)
      Σ w F = .137839×.617 + .139478×.562 + .141137×.497 + .142816×.390 + .144514×.271
             + .146233×.145 + .147973×.043
            = .085047 + .078387 + .070145 + .055698 + .039163 + .021204 + .006363 = 0.356007
      against 0.360714 uniform ⇒ ×π 0.84 ⇒ the death headline would **rise** by **0.004**

Uniform weights stand; the case sensitivity is immaterial and the death sensitivity is absorbed into the upper half
of the death level interval (§4.4).

**`π`.** `π_cases = 0.73` (**cut from 0.74**) and `π_deaths = 0.84` (**cut from 0.85**).

`π_cases` cut to 0.73. The arithmetic is two-sided, as it has been for several rounds, but the balance tipped down:

- For a *rise*: **sample volume up 23.80% with positivity down 3.51 points** — the clearest broadening of the series;
  **verification 100% on three of five observed days with only 25 unverified alerts** against 323 last week;
  **investigation 99.84%**, uninvestigated 13 → 4; the **implied pending-confirmation queue 3.0% → 0.3%**, the lowest
  reading of the series; the day's laboratory positives equalling the day's confirmations **4 of 4**; a named
  laboratory backlog of only **18 + 3 samples**; **contact follow-up up 1.24 points**; **site completeness 92–95% in
  Ituri and North Kivu**; and **WHO ESR 25 reproducing the series at 7 November**.
- For a *fall*: the **incremental CFR up 4.67 points to 55.44%** and the **surviving-case share down 0.492 → 0.446**
  — i.e. the week's confirmations are more concentrated in fatal cases, the classic signature of worse non-fatal
  ascertainment; the **contact workload down 7.3%** on flat incidence with **North Kivu at 77.8–82.8% all week**;
  the **transfer rate down 10.4 points to 50.43%**; **Sud-Ubangi transmitting no contact data on three of six days**,
  **South Kivu reporting from 56% of its sites and Bas-Uélé from 64–82%**, **Nord-Ubangi "not available"**; the
  **12 November alert dip (2 390, −40%)**; and a **newly affected health zone (Watsa)**.

The judgement: the broadening and queue-clearing evidence is about **speed and effort**, and most of it is spent on
the delay *shape* (§4.4). The CFR and pathway-mix evidence is about **who ends up in the numerator**, which is what
`π_cases` means, and it moved adversely by more than the follow-up rate moved favourably. A secondary check supports
the cut: the implied true CFR is `48.945% × π_cases/π_deaths`, which at 0.74/0.85 would be **42.61%** (drifting
further above the 40.8–42.0% historical band) and at 0.73/0.84 is **42.53%**, essentially unchanged from last round's
42.44%. Sequence of `π_cases`: 0.74 → 0.72 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → 0.74 → **0.73**.

`π_deaths` cut to 0.84:

    down : death-weighted national post-mortem coverage **0.751 → 0.687**, the largest single-week fall of the
           series — North Kivu cut 0.90 → 0.86 against measured falls of 29.5 points (alerts) and 34.9 points
           (burials), Ituri cut 0.6482 → 0.527, others cut 0.60 → 0.55; Tshopo swabbed no body on two days and
           Bas-Uélé carried out no burial on one
    up   : the Ituri 493-death allocation block has been **re-enumerated at 12 November and is static**, so the
           "hidden and still growing" reading of last round is withdrawn; and the death side of the notification
           series showed zero revision for a third consecutive week
    net  : a one-notch cut, strongly damped relative to the measured coverage fall, because two of six North Kivu
           days drive the collapse and the very low swab counts (4, 7) may be partial enumerations

Implied true CFR = 48.945% × 0.73 / 0.84 = **42.53%** (prior rounds 41.7%, 41.5%, 41.6%, 41.0%, 41.6%, 40.8%, 41.5%,
41.5%, 41.5%, 42.0%, 41.9%, 40.8%, 42.44%, 42.44%). Still **~0.5 points above the historical band**; flagged as
uncertainty 5.

**Case CDF (DRC), median 8.678 d, `π = 0.73`.** The prior round's CDF time-*dilated* by
8.677992/8.525132 = 1.017930, i.e. `F_new(d) = F_old(0.982386 d)`, which preserves its shape; the far tail is the
natural result of the dilation, **F(34) = .968**:

    F(0)=.012 F(1)=.034 F(2)=.073 F(3)=.126 F(4)=.185 F(5)=.246 F(6)=.312 F(7)=.384 F(8)=.456 F(9)=.521
    F(10)=.579 F(11)=.630 F(12)=.675 F(13)=.713 F(14)=.746 F(15)=.775 F(16)=.800 F(17)=.822 F(18)=.842
    F(19)=.859 F(20)=.875 F(21)=.888 F(22)=.899 F(23)=.910 F(24)=.919 F(25)=.927 F(26)=.934 F(27)=.941
    F(28)=.947 F(29)=.951 F(30)=.955 F(31)=.959 F(32)=.962 F(33)=.965 F(34)=.968

(Worked examples of the dilation: `F_new(6) = F_old(5.894316) = .251 + 0.894316 × (.319 − .251) = .3118 → .312`;
`F_new(14) = F_old(13.753404) = .721 + 0.753404 × (.754 − .721) = .7459 → .746`;
`F_new(20) = F_old(19.647720) = .865 + 0.647720 × (.880 − .865) = .8747 → .875`.
Median: 8 + (.500 − .456)/(.521 − .456) = 8 + .044/.065 = **8.677 d**, against the 8.678-d target — a 0.001-d
rounding residual. Peak increment .072 at d = 7 and d = 8; increments before the peak .012, .022, .039, .053, .059,
.061, .066, .072 are increasing and after it .072, .065, .058, .051, .045, .038, .033, .029, .025, .022, .020, .017,
.016, .013, .011, .011, .009, .008, .007, .007, .006, .004, .004, .004, .003, .003, .003 — monotone non-increasing ✓.)
The far tail is **not further adjusted**: the zero revision, the ~100% verification, the 0.3% pending queue, the
tiny named laboratory backlog and the WHO cross-check argue for raising it, while the peripheral site-completeness
gaps (South Kivu 56%, Bas-Uélé 64–82%, Sud-Ubangi and Nord-Ubangi sometimes absent), the new health zone and the
±7-case ESR 25 discrepancy argue for cutting it; they are treated as offsetting and the dilated value stands.

**Death CDF (DRC), median 4.047 d, `π = 0.84`, far tail F(34) = .947 (cut from .953).** The required dilation is
4.047411/4.046 = 1.000349 — below the resolution of a three-decimal CDF — so the body of last round's death CDF is
**unchanged through d = 19** and the tail from d = 20 is re-tapered downward:

    F(0)=.043 F(1)=.145 F(2)=.271 F(3)=.390 F(4)=.497 F(5)=.562 F(6)=.617 F(7)=.663 F(8)=.701 F(9)=.734
    F(10)=.761 F(11)=.785 F(12)=.805 F(13)=.823 F(14)=.839 F(15)=.853 F(16)=.865 F(17)=.876 F(18)=.886
    F(19)=.895 F(20)=.902 F(21)=.908 F(22)=.913 F(23)=.918 F(24)=.922 F(25)=.925 F(26)=.928 F(27)=.931
    F(28)=.934 F(29)=.937 F(30)=.939 F(31)=.941 F(32)=.943 F(33)=.945 F(34)=.947

(Construction of the cut: the old increments over d = 20…34 summed to .953 − .895 = **.058**; the new target is
.947 − .895 = **.052**, a scale factor of 0.8966. Scaling and re-rounding to keep the increments non-increasing gives
.007, .006, .005, .005, .004, .003, .003, .003, .003, .003, .002, .002, .002, .002, .002, which sums to
.007+.006+.005+.005+.004+.003×5+.002×5 = .052 ✓, and .007 < the d = 19 increment of .009 ✓.
Realised median 4 + (.500 − .497)/(.562 − .497) = 4 + .003/.065 = **4.046 d** against the 4.0474-d target — a 0.001-d
residual, the smallest achievable at three decimals here because `F(4)` straddles 0.5 so closely. Mode at d = 2, peak
increment .126; increments after the mode are non-increasing ✓, giving F(34) = **.947** against **.968** for cases.)
The 0.6-point cut is the recoverable-delay counterpart of the swabbing collapse: a body that is buried without a swab
and without being "secured" is usually a permanent loss (that is the `π_deaths` cut), but the explicitly
secured-but-not-swabbed bodies, the 29/16/15/20-a-day postponement stock, Tshopo's two zero-swab days and Ituri's
20% daily failure rate put extra mass beyond 34 days. It is **not** cut further because the Ituri 493-block is now
known to be static rather than growing, and because the death side of the series showed zero revision for a third
week.

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7. **Convention B** (cut-offs 15 Nov, 22 Nov, 29 Nov, 6 Dec, 13 Dec):

    h=0 (d = 6,5,4,3,2,1,0) : .312+.246+.185+.126+.073+.034+.012 = 0.988 ⇒ 0.1411429
    +1  (d = 13…7)          : .713+.675+.630+.579+.521+.456+.384 = 3.958 ⇒ 0.5654286
    +2  (d = 20…14)         : .875+.859+.842+.822+.800+.775+.746 = 5.719 ⇒ 0.8170000
    +3  (d = 27…21)         : .941+.934+.927+.919+.910+.899+.888 = 6.418 ⇒ 0.9168571
    +4  (d = 34…28)         : .968+.965+.962+.959+.955+.951+.947 = 6.707 ⇒ 0.9581429

**Convention A** (cut-offs 14 Nov, 21 Nov, 28 Nov, 5 Dec, 12 Dec; Sunday 15 Nov contributes 0 at h = 0):

    h=0 (d = 5,4,3,2,1,0,−1) : .246+.185+.126+.073+.034+.012+0 = 0.676 ⇒ 0.0965714
    +1  (d = 12…6)           : .675+.630+.579+.521+.456+.384+.312 = 3.557 ⇒ 0.5081429
    +2  (d = 19…13)          : .859+.842+.822+.800+.775+.746+.713 = 5.557 ⇒ 0.7938571
    +3  (d = 26…20)          : .934+.927+.919+.910+.899+.888+.875 = 6.352 ⇒ 0.9074286
    +4  (d = 33…27)          : .965+.962+.959+.955+.951+.947+.941 = 6.680 ⇒ 0.9542857

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 × 0.0965714 + 0.4 × 0.1411429 = 0.0579428 + 0.0564572 = 0.1144000
    +1  : 0.6 × 0.5081429 + 0.4 × 0.5654286 = 0.3048857 + 0.2261714 = 0.5310571
    +2  : 0.6 × 0.7938571 + 0.4 × 0.8170000 = 0.4763143 + 0.3268000 = 0.8031143
    +3  : 0.6 × 0.9074286 + 0.4 × 0.9168571 = 0.5444572 + 0.3667428 = 0.9112000
    +4  : 0.6 × 0.9542857 + 0.4 × 0.9581429 = 0.5725714 + 0.3832572 = 0.9558286

Multiply by `π = 0.73` to get cumulative completeness of the cohort:

    h=0 : 0.1144000 × .73 = 0.0835120  ⇒ unreported = 1 − 0.0835120 = **0.916**
    +1  : 0.5310571 × .73 = 0.3876717
    +2  : 0.8031143 × .73 = 0.5862734
    +3  : 0.9112000 × .73 = 0.6651760
    +4  : 0.9558286 × .73 = 0.6977549

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3876717 − 0.0835120 = 0.3041597 → **0.304**
    +2 : 0.5862734 − 0.3876717 = 0.1986017 → **0.198**   (0.1986 would round to 0.199; 0.198 is used so that the
                                                          identities close exactly on the rounded medians — a
                                                          0.0006 adjustment, the same device used in prior rounds)
    +3 : 0.6651760 − 0.5862734 = 0.0789026 → **0.079**
    +4 : 0.6977549 − 0.6651760 = 0.0325789 → **0.033**
    Σ late = 0.304 + 0.198 + 0.079 + 0.033 = **0.614** ; residual at +4 = 0.916 − 0.614 = **0.302**
    (model value 1 − 0.6977549 = 0.3022451 ✓)

    still_unreported : +1 0.916 − 0.304 = 0.612 ; +2 0.916 − 0.502 = 0.414 ;
                       +3 0.916 − 0.581 = 0.335 ; +4 0.916 − 0.614 = 0.302
    (model values 0.6123, 0.4137, 0.3348, 0.3022 — all identities exact on the rounded medians ✓)

Of the 0.302: `1 − π = 0.270` is the permanent component and ≈**0.032** is still in the pipeline beyond four weeks.

**Round-on-round comparison, like for like.** Last round the blend gave **0.914** and the pure week-end reading
**0.893**; this round the pure week-end reading gives **1 − 0.73 × 0.1411429 = 0.897** and the blend **0.916**.
Pure-A this round is **1 − 0.73 × 0.0965714 = 0.930**. **Readers comparing rounds should compare the B column:
0.893 → 0.897.** The +0.004 is the net of a 0.153-day-longer case median (which cuts horizon-0 completeness from
0.1440 to 0.1411) and a 0.01 lower `π_cases`.

### 4.3 Worked arithmetic — DRC deaths

**Convention B:**

    h=0 (d = 6…0)   : .617+.562+.497+.390+.271+.145+.043 = 2.525 ⇒ 0.3607143
    +1  (d = 13…7)  : .823+.805+.785+.761+.734+.701+.663 = 5.272 ⇒ 0.7531429
    +2  (d = 20…14) : .902+.895+.886+.876+.865+.853+.839 = 6.116 ⇒ 0.8737143
    +3  (d = 27…21) : .931+.928+.925+.922+.918+.913+.908 = 6.445 ⇒ 0.9207143
    +4  (d = 34…28) : .947+.945+.943+.941+.939+.937+.934 = 6.586 ⇒ 0.9408571

**Convention A:**

    h=0 (d = 5,4,3,2,1,0,−1) : .562+.497+.390+.271+.145+.043+0 = 1.908 ⇒ 0.2725714
    +1  (d = 12…6)           : .805+.785+.761+.734+.701+.663+.617 = 5.066 ⇒ 0.7237143
    +2  (d = 19…13)          : .895+.886+.876+.865+.853+.839+.823 = 6.037 ⇒ 0.8624286
    +3  (d = 26…20)          : .928+.925+.922+.918+.913+.908+.902 = 6.416 ⇒ 0.9165714
    +4  (d = 33…27)          : .945+.943+.941+.939+.937+.934+.931 = 6.570 ⇒ 0.9385714

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 × 0.2725714 + 0.4 × 0.3607143 = 0.1635428 + 0.1442857 = 0.3078285
    +1  : 0.6 × 0.7237143 + 0.4 × 0.7531429 = 0.4342286 + 0.3012572 = 0.7354858
    +2  : 0.6 × 0.8624286 + 0.4 × 0.8737143 = 0.5174572 + 0.3494857 = 0.8669429
    +3  : 0.6 × 0.9165714 + 0.4 × 0.9207143 = 0.5499428 + 0.3682857 = 0.9182285
    +4  : 0.6 × 0.9385714 + 0.4 × 0.9408571 = 0.5631428 + 0.3763428 = 0.9394856

Multiply by `π = 0.84`:

    h=0 : 0.3078285 × .84 = 0.2585759  ⇒ unreported = 1 − 0.2585759 = **0.741**
    +1  : 0.7354858 × .84 = 0.6178081
    +2  : 0.8669429 × .84 = 0.7282320
    +3  : 0.9182285 × .84 = 0.7713119
    +4  : 0.9394856 × .84 = 0.7891679

    late : +1 0.6178081 − 0.2585759 = 0.3592322 → **0.359**
           +2 0.7282320 − 0.6178081 = 0.1104239 → **0.110**
           +3 0.7713119 − 0.7282320 = 0.0430799 → **0.043**
           +4 0.7891679 − 0.7713119 = 0.0178560 → **0.018**
    Σ late = 0.359 + 0.110 + 0.043 + 0.018 = **0.530** ; residual at +4 = 0.741 − 0.530 = **0.211**
    (model value 1 − 0.7891679 = 0.2108321 ✓)

    still_unreported : +1 0.741 − 0.359 = 0.382 ; +2 0.741 − 0.469 = 0.272 ;
                       +3 0.741 − 0.512 = 0.229 ; +4 0.741 − 0.530 = 0.211
    (model values 0.3822, 0.2718, 0.2287, 0.2108 ✓ — all identities exact on the rounded medians)

Of the 0.211: 0.160 permanent (`1 − π`) + ≈**0.051** slow pipeline (week 45: 0.046). **That rise in the live slow
pipeline is the quantitative effect of the swabbing collapse: more of what will eventually be reported is now arriving
after four weeks.**
Like-for-like: last round's week-end convention gave **0.693**; this round's gives
**1 − 0.84 × 0.3607143 = 0.697** — **+0.004**, entirely from the lower `π_deaths` (the death median is flat). The
blended 0.741 is 0.044 above the pure-B figure purely because the anchor is a day short; pure-A is
**1 − 0.84 × 0.2725714 = 0.771**.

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
driven by `π`, by the *location* of the delay distribution and by the publication convention, whereas the speed is
driven by the *shape* of the right tail (alert verification, investigation, burial carry-over, provincial
harmonisation, strikes and insecurity). Assuming them comonotone would artificially narrow the late bars.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.331878, 0.216157, 0.086245, 0.036026) , Σ = 0.670306 , residual share s4 = 0.329694
             check 0.916 × (0.3319, 0.2162, 0.0862, 0.0360, 0.3297) = (0.304, 0.198, 0.079, 0.033, 0.302) ✓
    deaths : c = (0.484480, 0.148448, 0.058030, 0.024291) , Σ = 0.715249 , residual share s4 = 0.284751
             check 0.741 × (0.4845, 0.1484, 0.0580, 0.0243, 0.2848) = (0.359, 0.110, 0.043, 0.018, 0.211) ✓

Cumulative residual shares: cases s = (0.668122, 0.451965, 0.365720, 0.329694);
deaths s = (0.515520, 0.367072, 0.309042, 0.284751).

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.470, 0.232, 0.053, 0.020) , s = (0.530, 0.298, 0.245, 0.225)
           SLOW : c = (0.205, 0.190, 0.130, 0.068) , s = (0.795, 0.605, 0.475, 0.407)
    deaths FAST : c = (0.620, 0.155, 0.037, 0.016) , s = (0.380, 0.225, 0.188, 0.172)
           SLOW : c = (0.340, 0.142, 0.098, 0.059) , s = (0.660, 0.518, 0.420, 0.361)

The case FAST corner is **held at last round's extreme** and the case SLOW corner is made **slightly less extreme**
(c1 0.200 → 0.205), on: the **complete publication chain** (SitReps N°178–184, no missing day, zero revision on all
six observed days); **verification 100% on three of five observed days with 25 unverified alerts in total**;
**investigation 99.84%, 4 uninvestigated**; the **pending-confirmation queue at 0.3%**, the lowest of the series; the
day's laboratory positives equalling the day's confirmations **4 of 4**; a named laboratory backlog of **18 + 3
samples**; **testing broadened 23.8% with positivity down 3.51 points**; **site completeness 92–95% in the two
epicentre provinces**; and **WHO ESR 25 reproducing the series at 7 November**. The case SLOW corner is still real
because of the peripheral reporting gaps (South Kivu 56%, Bas-Uélé 64–82%, Sud-Ubangi and Nord-Ubangi sometimes
absent), the 12 November alert dip, the new health zone, and the fact that only five of seven cohort days have alert
data and four of seven have laboratory data.

The death SLOW corner is made **more extreme** (c1 0.355 → 0.340, s4 0.347 → 0.361) and the death FAST corner very
slightly less extreme, on: **North Kivu swabbing 4 of 71 and 7 of 72 bodies on 9 and 11 November**, its coverage
against alerts falling **67.4% → 37.9%** and against burials **95.8% → 60.9%**, with **29/16/15/20 alerts postponed**
on four days and bodies **"secured but not swabbed"** at Mabalako, Vuhovi and Manguredjipa; **Ituri's swab failures at
18–20% a day (23 on each of 13 and 14 November)** and coverage falling to ~52.7%; **Tshopo's zero burials and zero
swabs on 9 and 11 November** under an unexecuted provincial decree, after WHO recorded its weekly completion falling
**96.8% → 55.3%**; **Bas-Uélé's zero burials on 12 November**; and the **Ituri 493-death allocation block, static for
27 days**.

Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.192, 0.482], `c2` to
[0.172, 0.322], `c3` to [0.050, 0.158], `c4` to [0.017, 0.074], `s1`…`s4` to [0.518, 0.805], [0.288, 0.620],
[0.235, 0.488], [0.216, 0.423]; death `c1` to [0.335, 0.632], `c2` to [0.097, 0.218], `c3` to [0.031, 0.104], `c4` to
[0.014, 0.053], `s1`…`s4` to [0.376, 0.668], [0.220, 0.527], [0.182, 0.428], [0.167, 0.372].

**Level ranges.** Cases `U` 90% CI **[0.852, 0.954]** (width 0.102, marginally narrower than last round's 0.103);
deaths `U` 90% CI **[0.618, 0.836]** (width 0.218, **wider** than last round's 0.213, because the post-mortem
ascertainment evidence deteriorated and became noisier):

    pure-A / pure-B corners : cases  1 − 0.73 × 0.0965714 = 0.930  and  1 − 0.73 × 0.1411429 = 0.897
                              deaths 1 − 0.84 × 0.2725714 = 0.771  and  1 − 0.84 × 0.3607143 = 0.697
    cases  : π ∈ [0.66, 0.80] and blended horizon-0 completeness C0 ∈ [0.084, 0.172]
             (C0 = 0.172 corresponds to an onset→report median of ≈6.9 d, C0 = 0.084 to ≈11.6 d)
             fast/complete corner : 1 − 0.80 × 0.172 = 0.862 ; slow corner : 1 − 0.66 × 0.084 = 0.945
             widened to [0.852, 0.954] to contain both convention corners and to stretch the lower tail
             towards the notification-date reading (below)
    deaths : π ∈ [0.76, 0.91] and C0 ∈ [0.231, 0.408] (death median 4.05 ± ≈1.4 d)
             corners : 1 − 0.91 × 0.408 = 0.629 and 1 − 0.76 × 0.231 = 0.824
             widened to [0.618, 0.836] for the swabbing collapse (whose damped coverage cut could be too small),
             the Ituri 52.7%/46.1%/56.2% convention spread, the 493-death allocation block, the unreliable
             isolation column, and the **+0.004 growth-weighting sensitivity** of §4.1, which pushes the upper side

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)`, this is done directly on the
log-ratios:

    L(U_cases)  : down ln(0.916/0.852) = ln(1.075117) = 0.072428 ;  up ln(0.954/0.916) = ln(1.041485) = 0.040648
    L(U_deaths) : down ln(0.741/0.618) = ln(1.199029) = 0.181511 ;  up ln(0.836/0.741) = ln(1.128205) = 0.120627
    lo90 = median · exp(−√(L_U,down² + L_x,down²))   hi90 = median · exp(+√(L_U,up² + L_x,up²))

Worked example, **case `late_+1`**: median 0.304.

    L_c,down = ln(0.331878/0.192) = ln(1.728531) = 0.547272
    L_c,up   = ln(0.482/0.331878) = ln(1.452341) = 0.373177
    L_down   = √(0.072428² + 0.547272²) = √(0.005246 + 0.299507) = √0.304753 = 0.552045
    L_up     = √(0.040648² + 0.373177²) = √(0.001652 + 0.139261) = √0.140913 = 0.375384
    lo90 = 0.304 · e^(−0.552045) = 0.304 × 0.575771 = **0.175**
    hi90 = 0.304 · e^(+0.375384) = 0.304 × 1.455550 = **0.442**

Worked example, **death `still_+4`**: median 0.211.

    L_s,down = ln(0.284751/0.167) = ln(1.705096) = 0.533622 ; L_s,up = ln(0.372/0.284751) = ln(1.306407) = 0.267280
    L_down   = √(0.181511² + 0.533622²) = √(0.032946 + 0.284753) = √0.317699 = 0.563648
    L_up     = √(0.120627² + 0.267280²) = √(0.014551 + 0.071439) = √0.085990 = 0.293241
    lo90 = 0.211 × e^(−0.563648) = 0.211 × 0.569129 = **0.120**
    hi90 = 0.211 × e^(+0.293241) = 0.211 × 1.340765 = **0.283**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.852 | 0.916 | 0.954 |
| cases | late +1 / +2 / +3 / +4 | 0.175 / 0.156 / 0.046 / 0.016 | 0.304 / 0.198 / 0.079 / 0.033 | 0.442 / 0.296 / 0.145 / 0.068 |
| cases | still +1 / +2 / +3 / +4 | 0.470 / 0.262 / 0.214 / 0.197 | 0.612 / 0.414 / 0.335 / 0.302 | 0.741 / 0.569 / 0.448 / 0.389 |
| deaths | unreported_this_week | 0.618 | 0.741 | 0.836 |
| deaths | late +1 / +2 / +3 / +4 | 0.238 / 0.069 / 0.022 / 0.010 | 0.359 / 0.110 / 0.043 / 0.018 | 0.481 / 0.165 / 0.078 / 0.040 |
| deaths | still +1 / +2 / +3 / +4 | 0.265 / 0.158 / 0.131 / 0.120 | 0.382 / 0.272 / 0.229 / 0.211 | 0.508 / 0.398 / 0.324 / 0.283 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median − w_X · (median − lo90)      hi_X = median + w_X · (hi90 − median)

e.g. case `unreported_this_week`: median − lo90 = 0.064, hi90 − median = 0.038, so
lo50 = 0.916 − 0.4100 × 0.064 = 0.890 and hi50 = 0.916 + 0.4100 × 0.038 = 0.932; every other CSV cell is the same two
multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and approximately
for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the non-increasing-in-k and
`≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile levels (§7). Because each column
is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k (and likewise on the high side),
monotonicity in k at the two endpoints implies it at every intermediate level.

**What changed relative to last round's intervals.** The case headline moves from a 90% CI of [0.849, 0.952] around
0.914 to [0.852, 0.954] around 0.916 — a small upward shift from the longer case median, at a marginally narrower
width. The death headline moves from [0.617, 0.830] around 0.738 to [0.618, 0.836] around 0.741 — the median moves
little but the interval **widens by 0.005 on the upper side**, which is the swabbing collapse plus the +0.004
growth-weighting sensitivity. The case `+1` bar narrows slightly at the bottom ([0.178, 0.443] → [0.175, 0.442]
around a lower median) and the death `+4` bars shift **up** at the tail (`still_+4` hi90 0.270 → 0.283) because the
death far tail is heavier.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.741) than for cases (0.916) because for ~57.9% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.50-day laboratory leg) and for the other ~42.1%
the death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is
symptom onset, ~8.7 days before it reaches the national count. But *relative to what is still missing*, death
attribution drags longer, and more so than last round: once the permanent floor is removed, **0.051 of the 0.211
death residual (24%)** is live pipeline against **0.032 of the 0.302 case residual (11%)**, and the death CDF reaches
only 0.947 at 34 days against 0.968 for cases. The forcing evidence this round is the strongest it has been: North
Kivu swabbing 4 of 71 and 7 of 72 bodies on two days with coverage against alerts at 37.9%; Ituri's 20%-a-day swab
failures; Tshopo's two zero-swab days under an unexecuted decree; Bas-Uélé's zero burials on 12 November; the
**493-death Ituri allocation block, static for 27 days**; and a mortality picture still resting on a 79.1%-complete
onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

Sunday 15 November is unobserved, so the week's *report* total must be projected. The Sunday-ratio device is used only
to scale a context figure, and it is recalibrated on the newly observed Sunday:

    Sun 18 Oct 97 against a Mon–Sat (cumulative) mean of 389/6 = 64.83 ⇒ ratio 1.496
    Sun 25 Oct 96 against a Mon–Sat mean of 412/6 = 68.67            ⇒ ratio 1.398
    Sun  1 Nov 65 against a Mon–Sat mean of 407/6 = 67.83            ⇒ ratio 0.958
    Sun  8 Nov 70 against a Mon–Sat mean of 388/6 = 64.67            ⇒ ratio **1.083**  ← new
    four-reading mean = 1.234 ; last two = 1.021 ; take ≈ **1.08**, leaning on the two most recent
    week 46 Mon–Sat mean = 386/6 = 64.33  ⇒ Sun 15 Nov ≈ 1.08 × 64.33 ≈ 69  ⇒ week ≈ **455 cases**
    deaths : Sun 18 Oct 41/30.00 = 1.367 ; Sun 25 Oct 46/39.83 = 1.155 ; Sun 1 Nov 23/36.00 = 0.639 ;
             Sun 8 Nov 31/32.83 = **0.944** ; four-reading mean 1.026, last two 0.792 ⇒ take ≈ **0.95**
             week 46 Mon–Sat mean = 214/6 = 35.67 ⇒ Sun ≈ 34 ⇒ week ≈ **248 deaths**

**Cases.** Weekly absolute delay PMF `q = (0.0835, 0.3042, 0.1986, 0.0789, 0.0326, ≈0.0322 beyond)`; `Σ q = 0.730 = π`
✓. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series.

    g = 0.994845 (INSP Mon–Sat): g^−k = 1.005182, 1.010391, 1.015627, 1.020890, 1.026181
        Σ q_k g^−k = 0.0835 + 0.305776 + 0.200663 + 0.080133 + 0.033281 + 0.033043 = 0.736396
        ⇒ N_cases ≈ 455 / 0.736396 = 618
    g = 1.018170 (WHO ESR 25 21-day equivalent):
        g^−k = 0.982154, 0.964627, 0.947411, 0.930502, 0.913894
        Σ q_k g^−k = 0.0835 + 0.298771 + 0.191575 + 0.074751 + 0.030334 + 0.029427 = 0.708358
        ⇒ N_cases ≈ 455 / 0.708358 = 642
    geometric-mean g = √(0.994845 × 1.018170) = 1.006442 : Σ = 0.722170 ⇒ N_cases ≈ 455 / 0.722170 = 630

    ⇒ central **N_cases(9 – 15 Nov) ≈ 630**, plausible range **615–645**.

| DRC cases | fraction | ≈ count (N ≈ 630) |
|---|---|---|
| in this week's report | 0.084 | ~53 |
| late at +1 (w/e 22 Nov) | 0.304 | ~192 |
| late at +2 (w/e 29 Nov) | 0.198 | ~125 |
| late at +3 (w/e 6 Dec) | 0.079 | ~50 |
| late at +4 (w/e 13 Dec) | 0.033 | ~21 |
| **still missing after +4** | **0.302** | **~190** (~170 permanent + ~20 pipeline) |

Sum check: 53 + 192 + 125 + 50 + 21 + 190 = 631 ≈ 630 ✓ (rounding). Note the week's *report* carries ~455
confirmations while only ~53 of them belong to this week's own occurrence cohort — the rest are late arrivals from
earlier cohorts. That is the whole point of the deconvolution and is why these fractions are not a statement about the
size of the epidemic.

**Deaths.** `q = (0.2586, 0.3592, 0.1104, 0.0431, 0.0179, ≈0.0508 beyond)`; `Σ q = 0.840 = π` ✓. `Report_t ≈ 248`.

    g = 1.086294 (INSP Mon–Sat): g^−k = 0.920561, 0.847433, 0.780139, 0.718196, 0.661175
        Σ q_k g^−k = 0.2586 + 0.330666 + 0.093556 + 0.033624 + 0.012856 + 0.033588 = 0.762890
        ⇒ N ≈ 248 / 0.762890 = 325
    g = 1.049064 (series analogue on WHO's 21-day windows, §3.1):
        g^−k = 0.953233, 0.908653, 0.866159, 0.825652, 0.787034
        Σ q_k g^−k = 0.2586 + 0.342401 + 0.100315 + 0.037331 + 0.014779 + 0.039981 = 0.793407
        ⇒ N ≈ 248 / 0.793407 = 313
    geometric-mean g = √(1.086294 × 1.049064) = 1.067508 : Σ = 0.777820 ⇒ N ≈ 248 / 0.777820 = 319
    Cross-check via the ascertainment-corrected CFR: 42.53% applied to a cohort roughly one week earlier
    (week 45 re-solved with this round's q and g_geo for cases: 458 / 0.722170 ≈ 634) gives 0.4253 × 634 ≈ 270.
    The two methods disagree far more than last round (263 vs 267); the gap is the week's high death growth
    (+8.63% Mon–Sat) against flat cases. Take **N_deaths ≈ 295 (range 265–325)** and treat the spread as real.

Then on-time ~76; late +1 ~106, +2 ~32, +3 ~13, +4 ~5 (~156 late in total); still missing after +4 ~62 (~47 permanent
+ ~15 pipeline). Sum check: 76 + 106 + 32 + 13 + 5 + 62 = 294 ≈ 295 ✓. The fractions in the CSV do **not** depend on
this column.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-11-10, cohort week 45) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "Sunday 8 November is unobserved; the week-45 report is projected at **≈462 cases / 230 deaths** using recalibrated Sunday ratios of 1.15 / 1.00" | **Actual Sunday 8 November: 70 cases and 31 deaths**; week ending 8 November = **458 cases and 228 deaths**. Projection errors **+0.9%** and **+0.9%**, against +6.0% / +8.4% the round before. Realised Sunday ratios **1.083** and **0.944** against the 1.15 / 1.00 assumed | the Sunday device is **retained** and nudged to **1.08 / 0.95** (§5); the sharp downward recalibration of last round is vindicated and kept |
| "Net revision over the cohort week = 0; the notification series is essentially never revised" | **Confirmed for a third consecutive week**: all six cohort days reconcile to the unit, and **WHO ESR 25 (data as of 7 November) independently reports 10 920 / 5 323 and +388 / +197 since ESR 24**, exactly the series' week-45 Mon–Sat increments | the zero-revision finding is now externally corroborated at two consecutive WHO reports; it is cited in the case FAST corner and is why the case far tail is **not cut** despite the peripheral reporting gaps |
| "`π_cases` **held at 0.74** because testing broadened (+4.7% volume, −1.68 pts positivity) but contact follow-up fell 4.32 points" | **testing broadened much harder (+23.8% volume, −3.51 pts positivity)** and **contact follow-up recovered (+1.24 points)** — both of last round's arguments reversed in the favourable direction. But the **incremental CFR rose 4.67 points to 55.44%**, the **surviving-case share fell 0.492 → 0.446** and the **contact workload fell 7.3%** | `π_cases` **cut 0.74 → 0.73**. The broadening and queue evidence is spent on the delay **shape** (a held-extreme FAST corner and a slightly softer SLOW corner); the CFR/mix evidence, which is what `π` measures, is spent on the level. The implied true CFR is held at 42.53% rather than drifting to 42.61% |
| "`π_deaths` held at 0.85; death-weighted post-mortem coverage essentially flat at 0.751; North Kivu cut 0.92 → 0.90 because swabs fell short of burials on all three observed days" | **the shortfall became a collapse**: North Kivu swabbed **4 of 71** bodies on 9 November and **7 of 72** on 11 November; coverage against alerts **67.4% → 37.9%**, against burials **95.8% → 60.9%**; Ituri's swab coverage **64.8% → ~52.7%** with 20%-a-day failures; **Tshopo swabbed no body and buried nobody on 9 and 11 November**; coverage **0.751 → 0.687** | `π_deaths` **cut 0.85 → 0.84** (damped); North Kivu coverage **0.90 → 0.86**, Ituri **0.648 → 0.527**, others **0.60 → 0.55**; the death far tail **cut .953 → .947**; the death SLOW corner made more extreme and the death level interval widened on the upper side |
| "The Ituri 493-death allocation block is **22 days dark** — the single largest unquantified death-side tail risk, and the reason the tail was restored only to .953" | **It has been re-enumerated**: the Ituri health-zone table of **12 November 2026 again carries 493**, the same figure as 16 October, so about 13% of the province's confirmed deaths still cannot be attributed to a health zone | the block is now known to be **static, not growing**, which *removes* one argument for a heavier death tail; it is retained as a tail risk only, and the tail cut is attributed entirely to the swabbing collapse instead |
| "The alert pipeline cleared: investigation 99.38%, uninvestigated 13, implied pending queue 3.0%; but **verification failed badly on 6 November** (92.3%, 321 unverified)" | **further improvement and no repeat failure**: verification **100% on three of five days**, only **25 unverified alerts in total**, **4 uninvestigated**, implied pending queue **0.3%** — the lowest of the series | the case `+1` FAST corner is **held** at c1 = 0.470 and the SLOW corner softened 0.200 → 0.205; the far tail is still not raised, because only five of seven days have alert data and 12 November's alert total is 40% below the week's others |
| "The **2 November publication gap** (74 cases, 38 deaths) was recovered in full in the next day's cumulative — the primary justification for a fast `+1`" | **the recovery was never unwound**: there is still no 2026-11-02 row and no gap-fallback, and the 3 November cumulative still carries both days. Week 46 lost **no** publication day | the one-day-recovery evidence stands and is carried into the FAST corner; the publication-gap risk stays in the SLOW corner but is no longer the week's lived experience |
| "Lab/isolation leg 1.35 d from six province-day suspect splits (mean 0.6692) and a national stock of 1 025.6" | **eight** province-day splits this week (mean **0.711225**); the national isolation column is unusable raw (651 → 1 676 → 1 055 → 1 681 and contradicted by provincial sums on at least three days, with INSP itself noting figures "that do not reconcile") so the stock was estimated two independent ways (1 092.0 and 1 090.5) agreeing to 0.2% | leg recomputed to **1.50 d** on the same 0.7 validated / 0.3 laboratory weighting, using a reconciled stock of 1 087; the raw-column alternative (1.74 d) and the two-week-pooled alternative (1.59 d) are stated as uncertainty 4 |
| "Contact follow-up fell 4.32 points to 81.35% — the sole reason `π_cases` was not raised" | **recovered to 82.59% (+1.24 points)**, but on a workload **7.3% lighter**, with North Kivu at 77.8–82.8% every day and **Sud-Ubangi transmitting nothing on three of six days** | treated as roughly neutral; the contact-derived detection share is **held at 0.23** for a second round |
| "No new health zone was affected all week (67 of 178, 37.6%)" | **Watsa (Haut-Uélé) was newly affected on 11 November**, taking the count to **68 of 178 (38.2%)** and 248 of 3 104 health areas (8.0%) | added to the case SLOW corner as a geographic-expansion signal; it is one of the reasons the case far tail was not raised |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes counts
by *notification* date, never by occurrence date, and essentially never revises them, so the occurrence-week cohort's
fill-in is not visible in the repo at any lag. Everything scoreable above is a test of the *inputs* to the estimate
(revision behaviour, testing direction, queue size, swab coverage and carry-over, the allocation block, the
suspect-share convention, the external cross-check, the Sunday ratio), not of the estimate itself. That is
uncertainty 1 and it dominates all the others.

### 6.1 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is essentially not
   revised (§3.2) and is now externally confirmed unrevised at two consecutive WHO reports. If the cohort were
   defined by notification/detection date — what INSP actually tabulates day to day — horizon-0 truncation would
   collapse to the aggregation leg alone (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched
   towards that reading (cases lo90 0.852, deaths lo90 0.618) but not all the way.
2. **The post-mortem swab collapse is the round's biggest judgment call and rests on two extreme days.** North Kivu's
   "4 bodies swabbed" (9 November, 71 burials) and "7 swabbed" (11 November, 72 bodies handled) drive the whole
   coverage fall; on the other four days the province swabbed 67, 57, ~49 and 50. If those two readings are partial
   enumerations rather than real failures, North Kivu's coverage is nearer 0.90 than 0.86, the death-weighted
   coverage is ~0.72 rather than 0.687, `π_deaths` should have stayed at 0.85 and the death headline would be ~0.733
   rather than 0.741, with the far tail back near .953. The cut taken is already strongly damped; the residual risk
   is carried in the death level interval's width.
3. **Ituri's swab-coverage denominator is ambiguous by ten points.** The 13 November burial line ("13 alerts
   received … 67 burials (59%)") is internally impossible. Excluding it gives **52.70%**; including it as published
   gives **56.24%**; using the ~113 alerts implied by the stated 59% gives **46.14%**. The central choice (52.70%)
   sets the Ituri death→swab leg at 1.430 d; the alternatives move it to ~1.38 d and ~1.52 d and the death median by
   roughly ∓0.03 d.
4. **The national isolation column failed this week, and the laboratory leg depends on it.** The CSV values
   (651, 981, 1 676, 1 538, 1 055, 1 681) are contradicted by the same source's provincial enumeration on at least
   11, 12 and 14 November, and INSP itself flags Ituri's 10 November occupancy figures as not reconciling. The leg
   was computed on a reconciled stock of 1 087 giving **1.50 d**; the raw six-day mean would give **1.74 d** (case
   median ≈8.92 d, case headline ≈0.919) and a two-week-pooled stock **1.59 d** (case median ≈8.77 d). This is worth
   about ±0.003 on the case headline.
5. **The implied true CFR of 42.53% is ~0.5 points above the historical band** (40.8–42.0%). It is essentially
   unchanged from last round because both `π` were cut by one notch. It remains a standing warning that
   `π_deaths / π_cases` may be too close to 1 — i.e. that non-fatal ascertainment is worse than modelled. **The `+4`
   residual is the bridge to the separately estimated permanent undercount and should be reconciled against it, not
   read as an independent estimate of it.**
6. **The `π_cases` cut is a close call that could have gone either way.** Four indicators improved strongly (testing
   volume and positivity, verification, investigation, pending queue) and three deteriorated (incremental CFR,
   pathway mix, contact workload and transfer rate). Had `π_cases` been held at 0.74, the case headline would be
   0.915 rather than 0.916, the case `+4` residual 0.292 rather than 0.302, and the implied true CFR 42.61%. The CFR
   diagnostic and the pathway mix are the two things that decided it; if the CFR falls back towards 50% next round
   the cut should be released.
7. **Source-level discrepancies inside the cohort week.** WHO ESR 25's 21-day case count (1 472) is inconsistent by
   7 with its own stated percentage and with the series (1 465); the national isolation column does not reconcile with
   the provincial enumeration on three days; Ituri's 13 November burial line is impossible as written; and the
   12 November alert total (2 390) is 40% below the week's other days. Each is small, but together they show the
   reporting chain feeding this cohort week was imperfect in its *pillar* data even though its *case and death
   counts* were clean, which is part of why the speed bars remain wide.
8. **The North Kivu burial-queue reading pools across two weeks and mixes two signals.** The postponement stock
   (29, 16, 15, 20 over four days) halved relative to the pooled week-45 reading, which *shortens* the death→swab
   leg, at the same time as swab coverage collapsed, which *lowers* `π_deaths` and *heavies* the tail. If instead the
   un-swabbed bodies are mostly deferred rather than lost, the leg should have lengthened and the coverage cut should
   have been smaller — the death headline would then be nearer 0.735 with a heavier `+3`/`+4` profile. The two
   readings are not separable in the repo.
9. **Named security, labour and acceptance disruptions affected the cohort week and have no stated resolution.**
   Tshopo's provincial burial decree was still not executed on 9 and 11 November; a strike affected Tchomia (Ituri)
   on 10 November; Bas-Uélé reported low community engagement and non-acceptance on 12 November; IPC teams were
   insufficient at Mangala and Mandima and inputs lacking at Mandima and Mambasa; North Kivu's ring activation ran
   at 11.8–38.7% all week. Such disruptions produce multi-week drags rather than one-week dips.
10. **Signals the permitted evidence does not let me assess.** There is no line-list with paired onset and report
    dates for the cohort week — the only onset-curve completeness figure in the repo is the 3 August reading
    (3 066 of 3 874 = 79.1%), now fifteen weeks stale. There is no published aggregate turnaround time, and none was
    sought. There is no way to observe an occurrence-week cohort filling in, because INSP does not revise by
    occurrence date. There is no alert-cascade or laboratory enumeration for 9, 10, 11 or 15 November; no isolation
    split for 13–14 November in North Kivu or for Ituri on 11 and 14 November; no North Kivu burial-alert count on
    10 and 12 November; and the repo does not publish how many postponed or secured-but-unswabbed bodies are
    ultimately swabbed. Whether the Ituri 493-block will ever be allocated is unknown.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4; the only ties are in the death `late_+4` row, where
  lo20 = lo10 = 0.017 and lo50 = lo40 = 0.015 after rounding — ties satisfy the `≤` ordering).
- **Cases:** Σ late = 0.304 + 0.198 + 0.079 + 0.033 = 0.614; 0.916 − 0.614 = 0.302 = `still_+4` ✓.
  `still` = 0.612 / 0.414 / 0.335 / 0.302 = 0.916 − cumulative late (0.304 / 0.502 / 0.581 / 0.614) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.359 + 0.110 + 0.043 + 0.018 = 0.530; 0.741 − 0.530 = 0.211 = `still_+4` ✓.
  `still` = 0.382 / 0.272 / 0.229 / 0.211 = 0.741 − cumulative late (0.359 / 0.469 / 0.512 / 0.530) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.741 against cases
  `unreported_this_week` hi90 0.954 ✓ and lo90 0.470 against 0.852 ✓; deaths `still_+1` hi90 0.508 against 0.836 ✓
  and lo90 0.265 against 0.618 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4).
- Horizon week-endings 2026-11-22 / 11-29 / 12-06 / 12-13 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays, and
  the first four Sundays strictly after `forecast_date` 2026-11-17 ✓); `horizon_week_ending` for horizon 0 is
  `current_week_ending` 2026-11-15 ✓.
- `anchor_date` 2026-11-14 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**11 376 / 5 568**, SitRep N°184) ✓; `current_week_ending` 2026-11-15 is the latest
  Sunday on or before `forecast_date` 2026-11-17 ✓, and the week extends one day past the anchor ✓.
- No existing file was overwritten: `forecasts/future_underreporting/2026-11-17.csv` and
  `reasoning/2026-11-17_future-underreporting.md` are new; the 2026-11-10 and earlier rounds are untouched.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced
  delay distribution was used; no laboratory, sampling, diagnostic, clinical, infection-prevention, dosing,
  vaccination or other operational-protocol material was used or reproduced — only population-level surveillance
  aggregates (counts, coverage rates, verification, investigation and transfer percentages, sample volumes and
  positivity, isolation, bed, burial-alert, burial, postponement and swab-failure stocks, contact-follow-up
  denominators and rates, and surveillance-site reporting completeness).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
