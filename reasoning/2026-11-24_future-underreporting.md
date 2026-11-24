# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-11-24** · information cutoff **2026-11-24T00:00Z** · `anchor_date` **2026-11-20** ·
`current_week_ending` **2026-11-22** (ISO week 47, Mon 16 Nov → Sun 22 Nov). Companion CSV:
`forecasts/future_underreporting/2026-11-24.csv` (**18 rows = DRC × 2 metrics × 9 quantities**, full 19-column
quantile header). First run for this date, no `_v` suffix; no previous file was overwritten.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **16 → 22 November 2026** *and will eventually be reported as
confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of the
four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the permanent-undercount
estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are excluded from the
denominator and estimated separately (the underreporting task). `still_unreported_fraction` at `+4` is the bridge to
that separate estimate.

**Prior.** No `prior_forecasts/` mount. The previous round's in-repo files —
`forecasts/future_underreporting/2026-11-17.csv` and `reasoning/2026-11-17_future-underreporting.md` (cohort week 46,
9–15 November) — are treated as the mounted previous forecast and are explicitly scored in §6.0 and revised, not
copied. Every figure below was re-read from the files refreshed on 2026-11-24; nothing is carried forward on the
strength of an older reasoning file's quotation.

**Six headline changes this round.**

1. **The anchor is two days short of the week end, not one.** The series now runs to **Friday 2026-11-20**
   (SitRep N°190, 11 762 / 5 775) while `current_week_ending` is **Sunday 2026-11-22**. Saturday 21 and Sunday
   22 November have had **no reporting opportunity at all** in the data available, against one such day last round.
   On the unchanged 0.6 A / 0.4 B publication blend (§4.1) this alone moves the case headline **+0.035** and the death
   headline **+0.085** relative to the pure week-end reading. **Like for like the picture barely moved:** the pure
   week-end (convention B) case headline is **0.897 this round against 0.897 last round**, and the death headline
   **0.699 against 0.697**. Readers comparing rounds should compare the B column (§4.2, §4.3).
2. **The alert pipeline reached zero.** On all five observed cohort days **100% of alerts were verified, 100% of
   validated suspects were investigated and not one suspect was left uninvestigated** (week 46: 4; week 45: 13). The
   implied pending-confirmation queue falls **0.3% → 0.0%** of the week's confirmations — the first zero reading of
   the series.
3. **Testing broadened again and positivity collapsed at the end of the week.** Mean national sample volume
   **542.60 → 635.40 / day (+17.1%)** with positivity flat at **10.579% → 10.387%**, but the daily series within the
   cohort week runs **14.8% → 16.3% → 10.4% → 5.7% → 6.2%** — the two lowest positivity readings of the series at
   the two highest volumes. The day's laboratory positives equalled the day's national confirmations on **5 of 5**
   enumerated days.
4. **WHO corroborates the series to the unit, and quantifies retrospective addition.** **WHO External Situation
   Report 27 (data as of 15 November)** reports **11 432 / 5 593** cumulative and **442 cases / 239 deaths in
   epidemiological week 46 (9–15 November)** — exactly the series' week-46 increments. And `context_summary.json`
   records WHO's own explanation of its 21-day counts: "**retrospectively added cases enter the cumulative totals
   only**", with the measured gaps **1 372 vs 1 369** (weeks 44–46) and **1 457 vs 1 468** (weeks 41–43), i.e.
   **+0.22% and −0.75%** of a three-week block (§3.2). This is the first direct in-repo quantification of case-side
   retrospective magnitude.
5. **The death pathway swapped provinces.** **North Kivu recovered** (swab coverage against alerts
   **37.9% → 49.6%**, 53/75/59 bodies swabbed on three of five days, WHO weekly burial completion 88.1%) while
   **Ituri collapsed** (coverage **52.7% → 38.6%**, only **11, 10 and 8** bodies swabbed on 18, 19 and 20 November
   against 88, 74 and 87 alerts, 22 failures (23%) on 20 November, burial teams short at Damas/Mambasa/Gety, IPC
   inputs short at Mandima/Nyankunde/Mambasa, a strike at Tchomia). Because **North Kivu now carries 58.2% of the
   week's deaths and Ituri only 35.9%** (last round both were 47.7%), the death-weighted national post-mortem
   coverage **rises 0.687 → 0.699** even though the epicentre deteriorated.
6. **Consequences.** `π_cases` **0.73 → 0.74**; `π_deaths` **0.84 → 0.85** (restoring last round's explicitly damped
   cut, which the data have now partly vindicated as a two-day artefact); the laboratory/isolation leg lengthens
   **1.50 → 1.59 d**; the death→swab leg shortens **1.109 → 1.053 d** (North Kivu's weight); the case median
   **8.678 → 8.816 d**; the death median **4.047 → 4.172 d**; the case far tail **.968 → .966** (pure time-dilation),
   the death far tail **.947 → .945**. Headlines: cases **0.916 → 0.932**, deaths **0.741 → 0.784** — but see item 1:
   almost all of that is the two-day anchor gap.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation. Rows re-read 2026-10-01 → **2026-11-20**; last row `DRC,2026-11-20,11762,5775,3240,,,2036,`. **The 2026-11-15 row now exists** (11 432 / 5 593), closing week 46. There is still **no 2026-11-02 row**; the 2026-10-25 isolation blank and the 2026-10-07 / 2026-10-08 case-and-death blanks persist. The isolation column inside the cohort week is 1 743, 1 743 (a repeated value), 1 722, 2 079, 2 036 and is handled in §3.4 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror reaches **`latest_date` 2026-11-20** for cases, deaths, recovered and isolation, `latest_value` **11 762 / 5 775 / 3 240 / 2 036** — the whole cohort week rests on the mirror. `insp_fallback` `date "2026-11-20"`, `report_number "190"`, `post_url` `insp.cd/sitrep-n190-mve-bdbv-20-11-2026/`, `values: {}` (nothing extracted; nothing needed). **No new `github_parser_conflicts` entry after 2026-11-06** — a second consecutive conflict-free cohort week. No new `insp_gap_fallbacks` entry |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for a seventh consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1218): day-by-day narrative for SitReps **N°185 → N°190**, i.e. 15–20 November — daily new cases with provincial split, confirmed deaths split community / treatment-centre, cumulative national totals, affected-health-zone counts (**68 of 178, 38.2%**, unchanged all week; 248 of 3 104 health areas, 8.0%); the national sample/positivity line for 20 November; the **Africa CDC SitRep No. 177 paragraph (17 November)**; and the **WHO ESR 27 paragraph (data as of 15 November)**. Ituri record (line 2431): provincial cumulatives 7 881 / 3 725 (15 Nov) → **8 028 / 3 791** (20 Nov) plus ESR 27's Ituri week-46 share. North Kivu record (line 7265): 2 889 / 1 601 (15 Nov) → **3 055 / 1 708** (20 Nov) plus ESR 27's Nord-Kivu paragraph. Health-zone records (3234 Mongbwalu, 4192 Rwampara, 5190 Bunia, 6072 Nyankunde, 8033 Butembo, 8886 Katwa, 10330 Nizi) used only for the provincial reconciliation of §2c |
| `data/npi-summaries/npi_summary.json` | line 1088 (**alert cascade 15–20 Nov**: alerts, live/death split, verified, validated, invalidated, investigated, transferred, reporting provinces; plus **WHO's week-46 weekly alert totals**); 2395 (**contact follow-up 15–20 Nov with denominators and provincial rates**, plus WHO's week-46 weekly figures); 3523 (**Ituri safe-burial alerts / burials / bodies swabbed / failures / postponements 15–20 Nov**, plus **WHO's week-46 national and provincial burial completion**); 4606 (**national laboratory enumeration 15–20 Nov**, plus WHO's week-46 weekly sample totals and the national laboratory-capacity statement); 7160 (**patients in isolation with provincial confirmed/suspected splits 15–20 Nov**); 17161 (**North Kivu burial pillar 15–20 Nov** incl. postponements and unsecured bodies); 9301 (point-of-entry/control reporting completeness and intercepted bodies); 10810, 20273 (ring activation and decontamination coverage); 8133, 5742, 17725, 18378, 19216, 31399 (logistics, IPC, community engagement — read, not used for any quantity) |
| `data/context-summaries/context_summary.json` | 4807 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**; WHO's warning on **retrospective data reconciliation (batch reporting)** with the most recent epidemiological week shaded incomplete; the **3 066 of 3 874 = 79.1%** onset-curve completeness at 3 August — **still the newest such reading in the repo**; and **WHO's 15 November note that "retrospectively added cases enter the cumulative totals only", with the 1 372/1 369 and 1 457/1 468 gaps**); 6101 (**contact follow-up 15–20 Nov with provincial detail**); 9320 (**laboratory pending-sample blocks 15–20 Nov**); 15041 (**isolation / bed occupancy 15–20 Nov** with the Ituri 20 November split that does not reconcile with its own occupancy percentages); 15705, 17153 (**burial pillar 15–20 Nov, Ituri, North Kivu, Haut-Uélé and WHO's weekly completion table**); **16510 (the Ituri health-zone table of 20 November 2026 again carrying 493 confirmed deaths "to be allocated", the same figure as 16 October and 12 November)**; 35088 (**point-of-entry/control reporting completeness 15–20 Nov by province; Sud-Ubangi's figures published as a three-day cumulative; Ituri's community-engagement pillar at 29% of health zones**); 37546 (**transfer of investigated suspects 17–20 Nov with provincial detail**); 27973 (**community vs treatment-centre death split 15–16 Nov and WHO's week-46 shift**); 24368 (**WHO's 15 November statement on the national seven-day average**); 2599, 39079 (IPC team/input shortages and the Tchomia strike); 30568, 35785 (patients held outside the treatment and transit network); 33184, 40315 (security incidents affecting the burial and screening pillars); 732 (**the DHIS2 line-list extract of 17 November against the national report's unchanged figure**); 40794, 34529 (provincial laboratory positivity and a pre-stock-out alert on laboratory consumables) |
| `data/pharma-summaries/pharma_summary.json` | not used for any quantity this round beyond confirming that no publication-date tag contradicts the D+1 convention used in §4.1; no clinical, dosing or vaccination content was read or used |

**Safety boundary.** Only population-level surveillance aggregates were taken from these files: counts, coverage
rates, verification / investigation / transfer percentages, sample *volumes* and *positivity*, bed and isolation
stocks, burial-alert, burial, postponement and swab-failure counts, contact-follow-up denominators and rates, and
point-of-entry reporting completeness. **No laboratory, sampling, diagnostic, clinical-management,
infection-prevention, dosing, vaccination or other operational-protocol content was retrieved, restated or used, and
none is reproduced here.** Several source records mix such material with the epidemiological aggregate (the
laboratory, case-management, IPC, decontamination, vaccination and logistics paragraphs in particular); in every case
only the aggregate was used and the rest ignored — for example the laboratory record's platform and consumable
descriptions were skipped and only the national sample volume, positivity and the count of laboratories reporting
were taken. Where a passage could not be separated cleanly it was left out. No per-specimen turnaround time was
sought or used.

---

## 2. Frame

**a) Calendar.** 2026-11-01 was established as a Sunday in earlier rounds; 1 Nov + 21 = **22 Nov**, a Sunday.
22 Nov + 2 = **24 Nov**, a Tuesday — exactly as the pipeline contract states. `current_week_ending` = the latest
Sunday on or before `forecast_date` = **2026-11-22**. ISO week 47 of 2026 runs Mon **2026-11-16** → Sun
**2026-11-22**; that is the cohort.

**b) Anchor — two days short of the week end.** The processed CSV's last row with cumulative confirmed cases or
deaths is **2026-11-20** (**11 762 / 5 775**, INSP SitRep N°190, carried by the GitHub mirror). So
`anchor_date = 2026-11-20`, `anchor` = **11 762 cumulative confirmed cases** and **5 775 cumulative confirmed
deaths**. Five of the seven cohort days have had a reporting opportunity and all five took it; **Saturday 21 and
Sunday 22 November have not**. Effective publication gap anchor → `forecast_date` = **4 days** (prior rounds: 3).
The 0.6 A / 0.4 B publication blend is **retained unchanged** (§4.1) precisely so that the vintage change shows up
transparently rather than being smoothed away.

**c) Reconstructed daily series for the cohort week** (SitReps N°186–N°190; every value cross-checked against the
CSV; 15 November, SitRep N°185, shown as the pivot day):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE | samples (pos) |
|---|---|---|---|---|---|---|---|
| Sun 15 Nov | N°185 | 11 432 ✓CSV | 56 (Ituri 23, NK 29, HU 3, Tshopo 1) | 5 593 ✓CSV | 25 | 18 + 7 | 435 (56, 12.9%) |
| **Mon 16 Nov** | N°186 | **11 504** ✓CSV | **72** (Ituri 30, NK 36, HU 6) | **5 630** ✓CSV | stated **39** | 20 + 19 | 488 (72, 14.8%) |
| **Tue 17 Nov** | N°187 | **11 613** ✓CSV | **109** (NK 71, Ituri 35, HU 2, Tshopo 1) | **5 678** ✓CSV | **48** | 34 + 14 | 668 (109, 16.3%) |
| **Wed 18 Nov** | N°188 | **11 680** ✓CSV | **67** (Ituri 33, NK 28, HU 6) | **5 715** ✓CSV | **37** | 24 + 13 | 643 (67, 10.4%) |
| **Thu 19 Nov** | N°189 | **11 723** ✓CSV | **43** (Ituri 26, NK 16, HU 1) | **5 752** ✓CSV | **37** | 22 + 15 | 753 (43, 5.7%) |
| **Fri 20 Nov** | N°190 | **11 762** ✓CSV | **39** (Ituri 23, NK 15, HU 1) | **5 775** ✓CSV | **23** | 17 + 6 | 625 (39, 6.2%) |
| Sat 21 / Sun 22 Nov | — | *(no report; outside the series)* | — | — | — | — | — |

Province sums check on every cohort day: 30+36+6 = 72 ✓; 71+35+2+1 = 109 ✓; 33+28+6 = 67 ✓; 26+16+1 = 43 ✓;
23+15+1 = 39 ✓. Death splits: 20+19 = 39 ✓; 34+14 = 48 ✓; 24+13 = 37 ✓; 22+15 = 37 ✓; 17+6 = 23 ✓.

Five-day cohort totals (16–20 Nov), from the cumulative series:
cases 11 762 − 11 432 = **330**; stated 72+109+67+43+39 = **330** ⇒ **revision 0**;
deaths 5 775 − 5 593 = **182**; stated 39+48+37+37+23 = **184** ⇒ **revision −2**, entirely on 16 November
(5 593 + 39 = 5 632 against the CSV's 5 630). This is the **first non-zero death-side revision since week 43**, and
it is 2/184 = **1.09%** of the week's stated deaths.

Provincial cross-check over 16–20 Nov (all from `spread_summary.json`):
**Ituri** cumulative 7 881 / 3 725 (15 Nov) → 7 911 → 7 946 → 7 979 → 8 005 → **8 028 / 3 791**;
8 028 − 7 881 = **147** cases = 30+35+33+26+23 ✓; deaths 3 791 − 3 725 = **66** = 13+13+19+13+8 ✓.
**North Kivu** cumulative 2 889 / 1 601 (15 Nov) → 2 925 → 2 996 → 3 024 → 3 040 → **3 055 / 1 708**;
3 055 − 2 889 = **166** cases = 36+71+28+16+15 ✓; deaths 1 708 − 1 601 = **107** = 22+31+18+21+15 ✓.
**Others** = 330 − 147 − 166 = **17** cases (Haut-Uélé 6+2+6+1+1 = **16**, Tshopo **1**) ✓ and, on the stated basis,
184 − 66 − 107 = **11** deaths.
Every provincial chain closes exactly.

Death shares used in §3.3 and §3.6: **Ituri 66/184 = 0.358696**, **North Kivu 107/184 = 0.581522**,
**others 11/184 = 0.059783** (sum 1.000001, rounding ✓). Last round: 0.4766 / 0.4766 / 0.0467 — **North Kivu's
death share has risen 10.5 points and Ituri's has fallen 11.8 points**, which is the single most consequential
compositional fact of the round (§3.3).

**d) Country scope — DRC only, as specified.** No non-DRC figure enters this CSV; cross-border risk is the spillover
forecast's business.

**e) Repo-series integrity — clean on the case side, one small death revision.**

- The narrative's cumulative totals equal the CSV on **all five** cohort days and on 15 November.
- `github_parser_conflicts` has **no entry after 2026-11-06**, a second consecutive conflict-free cohort week.
- **WHO ESR 27 (data as of 15 November)** reports **11 432 confirmed cases and 5 593 confirmed deaths** — the series
  to the unit — and **442 cases / 239 deaths in epidemiological week 46 (9–15 November)**, which equals the series'
  week-46 increments exactly (11 432 − 10 990 = 442; 5 593 − 5 354 = 239). This is the **fourth consecutive
  independent confirmation** that the notification-date series is not being retrospectively revised, and it also pins
  WHO's epidemiological week to Mon–Sun, i.e. the same week boundary used here.
- **Africa CDC SitRep No. 177 (17 November)** independently reports **109 new confirmed cases (+51.4% on the previous
  day) and 48 confirmed deaths, 34 of them in the community**, matching INSP's N°187 exactly.

*Disagreements with the series, noted:*
1. **WHO's 21-day counts differ from the cumulative differences by +3 and −11** (1 369 vs 1 372 for weeks 44–46;
   1 468 vs 1 457 for weeks 41–43). Unlike last round this is **explained in-repo**: `context_summary.json` line 4807
   records WHO's own note that its weekly and three-week figures are **sums of the daily published counts**, and that
   "**retrospectively added cases enter the cumulative totals only, so the two series of the same period are not
   directly comparable**". The magnitudes are **+0.22%** and **−0.75%** of a three-week block. This is used in §3.2.
2. **The 16 November death revision of −2** (above).
3. **The Ituri isolation split of 20 November does not reconcile with its own occupancy percentages**: INSP publishes
   611 patients as "372 confirmed and 239 suspected" alongside 23% occupancy for confirmed beds and 46% for suspected
   beds. On every other day of the series Ituri's suspect share has run ~0.61–0.66; the published split is almost
   certainly transposed. §3.4 uses the transposed reading (239 confirmed / 372 suspected) and states the sensitivity.
4. **WHO's week-46 laboratory positives (444) exceed the series' week-46 confirmations (442) by 2**, the same order
   as the retrospective-addition effect in item 1.
5. **WHO's weekly burial-completion metric and INSP's daily swab counts contradict each other for Ituri**: WHO records
   Ituri completing **679 of 718 requests (94.6%)** in week 46 while INSP's daily lines for 18–20 November record
   **11, 10 and 8** bodies swabbed. Completion ≠ swab coverage, but the gap is 56 points and is carried in the death
   interval width (§6.1 item 3).

*Unresolved items carried forward:* the missing 2026-11-02 data day (never backfilled); the 2026-10-07 / 2026-10-08
blanks; the 9 065/9 066 conflict at 11 October; the 2026-08-05 blank; the 2026-10-27 isolation conflict (936 vs 36);
the suspect columns ending 2026-08-04 / 2026-07-11; the mislabelled `national_suspected_cases_in_isolation` column;
the `insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25; and the 30 October `5058` vs `5372` death conflict
(resolved `github_retained`, unchanged).

**f) Horizons.** `+1` **2026-11-29**, `+2` **2026-12-06**, `+3` **2026-12-13**, `+4` **2026-12-20**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 22 Nov + 7 = 29 Nov; + 14 = 6 Dec; + 21 = 13 Dec; + 28 = 20 Dec; all
Sundays, and the first four Sundays strictly after `forecast_date` 2026-11-24).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments, and the WHO cross-check

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-10-18 | 9 552 | 486 | 4 602 | 221 |
| 2026-10-25 | 10 060 | 508 | 4 887 | 285 |
| 2026-11-01 | 10 532 | 472 | 5 126 | 239 |
| 2026-11-08 | 10 990 | 458 | 5 354 | 228 |
| 2026-11-15 | **11 432** | **442** | **5 593** | **239** |
| **2026-11-22 (cohort)** | **11 762 at 20 Nov** | **330 in 5 days** | **5 775 at 20 Nov** | **182 in 5 days** |

Matched Mon–Fri comparison (the only like-for-like window, since 21–22 November are unobserved):

    cases  : week 46 (9-13 Nov) 11 316 - 10 990 = 326  ;  week 47 (16-20 Nov) 11 762 - 11 432 = 330
             330 / 326 = 1.012270  =>  +1.23%
    deaths : week 46 5 532 - 5 354 = 178              ;  week 47 5 775 - 5 593 = 182
             182 / 178 = 1.022472  =>  +2.25%
    incremental CFR, Mon-Fri : 178/326 = 54.60%  ->  182/330 = 55.15%   =>  +0.55 points
    cumulative CFR : 5 775 / 11 762 = 49.098%   (15 Nov 48.925% ; 14 Nov 48.945%)

**WHO's independent windows** (`spread_summary.json`, ESR 27, data as of 15 November): **1 369** confirmed cases in
weeks 44–46 (26 Oct – 15 Nov) against **1 468** in weeks 41–43 (5–25 Oct), **−6.7%**. Series analogue on the same
windows: 11 432 − 10 060 = **1 372** against 10 060 − 8 603 = **1 457**. Weekly equivalents:

    cases, WHO    : ln(1369/1468) = ln(0.932561) = -0.069820 , /3 = -0.023273 , exp = 0.976996  => -2.30% / week
    cases, series : ln(1372/1457) = ln(0.941661) = -0.060110 , /3 = -0.020037 , exp = 0.980163  => -1.98% / week
    deaths, series on the same windows : 5 593 - 4 887 = 706 ; 4 887 - 4 148 = 739
             706/739 = 0.955345 , ln = -0.045680 , /3 = -0.015227 , exp = 0.984889 => -1.51% / week

**The two readings now disagree in sign** (matched Mon–Fri: cases +1.2%, deaths +2.3%; 21-day: cases −2.3%, deaths
−1.5%). Uniform within-week occurrence weights are therefore a genuine compromise again, and the sensitivity is
computed in §4.1: **+0.0003 (cases)** and **+0.001 (deaths)** on the headline under the rising reading, and of the
same order with the opposite sign under the falling one.

Also from ESR 27: **48 of the 68 affected health zones (70.6%)** reported at least one new confirmed case in weeks
44–46 (21 Ituri, 14 Nord-Kivu, six Haut-Uélé, five Tshopo, two Nord-Ubangi) while 20 reported none; Ituri took
**227 of week 46's 442 cases (51.4%)** against 223 in week 45 and holds 68.9% of cumulative cases; Nord-Kivu took
**169 (38.2%)** against 202 in week 45, holds 25.3% of cumulative cases and a provincial case fatality of 55.4%. The
national count of affected health zones was **unchanged at 68 of 178 (38.2%) on every cohort day** — no new zone,
against one (Watsa) last round. `context_summary.json` line 24368 adds WHO's 15 November reading that the national
seven-day average has held between **61 and 76 confirmed cases a day since the beginning of October** and **62–65 in
week 46**, below the mid-August peak of 94 but **with no downward trend over six weeks**.

### 3.2 Measured retrospective (backfill) magnitudes — zero on cases, −2 on deaths, and now externally quantified

Cases (stated new vs cumulative difference, day by day):

     16 Nov  11504 - 11432 =  72 ; stated  72 => 0
     17 Nov  11613 - 11504 = 109 ; stated 109 => 0
     18 Nov  11680 - 11613 =  67 ; stated  67 => 0
     19 Nov  11723 - 11680 =  43 ; stated  43 => 0
     20 Nov  11762 - 11723 =  39 ; stated  39 => 0
     ---------------------------------------------------------
     net revision over the observed cohort week = 0

Deaths:

     16 Nov  5630 - 5593 = 37 ; stated 39 => -2
     17 Nov  5678 - 5630 = 48 ; stated 48 =>  0
     18 Nov  5715 - 5678 = 37 ; stated 37 =>  0
     19 Nov  5752 - 5715 = 37 ; stated 37 =>  0
     20 Nov  5775 - 5752 = 23 ; stated 23 =>  0
     ---------------------------------------------------------
     net revision over the observed cohort week = -2  (1.09% of the week's stated deaths)

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0 →
0 → 0 → 0 → −1 → −10 (w43) → +3 (w44) → 0 (w45) → 0 (w46) → **0 (w47)**.
Death side: +15 (w32) → +3 (w33) → 0 (w34–w42) → −1 (w43) → 0 (w44) → 0 (w45) → 0 (w46) → **−2 (w47)**.

**The new, external quantification.** `context_summary.json` line 4807 records WHO's 15 November note that its weekly
and three-week figures are **sums of the daily counts published in the national situation reports**, and that the
corresponding **cumulative** differences (1 372 and 1 457 cases) differ from them (1 369 and 1 468) "because
**retrospectively added cases enter the cumulative totals only**, so the two series of the same period are not
directly comparable". By hand:

    weeks 44-46 : cumulative 1 372 - daily sum 1 369 = +3   => +3/1 369 = +0.22%
    weeks 41-43 : cumulative 1 457 - daily sum 1 468 = -11  => -11/1 468 = -0.75%
    net over six weeks : 2 829 - 2 837 = -8  => -0.28%

So retrospective addition on the **notification-date** series runs at well under 1% of a three-week block in either
direction. That is the strongest evidence in the repo that the published series is not being materially rewritten —
and, correspondingly, that the delay estimated here is almost entirely an **occurrence-to-notification** gap rather
than a revision effect.

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They say
nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives; cases with onset in
16–22 November that are not yet confirmed simply appear in *later* weeks' notification counts. That is precisely the
recoverable delay estimated here, and it is why `unreported_this_week` is large while measured retrospective revision
is ~0.

A third, independent identity holds on **every one of the five cohort days with a laboratory enumeration**: the day's
national positives equal the day's national new confirmations — **72, 109, 67, 43, 39** against stated 72, 109, 67,
43, 39 (`npi_summary.json` line 4606). The laboratory-to-report step therefore adds **no** measurable delay once a
specimen has been analysed; the binding constraints are upstream (§3.3). A fourth, single-case datum points the same
way: `context_summary.json` line 7100 records that the body intercepted at the Mudzi Bala point of control on
**18 November** had its post-mortem swab return positive on **19 November** — a one-day interception-to-result lag.

**The death *attribution* block: 493, static for 35 days.** `context_summary.json` line 16510 states that the **Ituri
health-zone table of 20 November 2026 again carries 493 confirmed deaths as "to be allocated"** — deaths that occurred
in the province's treatment centres and are still awaiting classification by health zone — "the same figure as on
16 October and 12 November 2026". The block is therefore **not growing** (223/233 in late August → 339 → 387 → 408 →
493 at 16 October → 493 at 12 November → **493 at 20 November**) but has had **zero clearance in 35 days**. It is an
*attribution-by-health-zone* backlog inside an already-counted national total and is retained as a tail risk, not as
a driver.

A second, smaller consolidation-lag datum is new this round: `context_summary.json` line 732 records that WHO's
**DHIS2 line-list extract of 17 November** carries **396 confirmed cases and 59 deaths among health and frontline
workers** while the national situation report carries **158 unchanged** on a different definition. Definitions differ,
so this is not a clean revision measurement, but it is direct evidence that the line list and the published national
indicator move at different speeds.

### 3.3 Confounders: testing broadened again, the alert queue hit zero, the death pathway swapped provinces

*Laboratory throughput and positivity — national, from `npi_summary.json` line 4606 (all five observed cohort days
carry a national enumeration; 21 and 22 November do not):*

| day | national samples | national positives | positivity |
|---|---|---|---|
| (15 Nov) | 435 | 56 | 12.9% |
| **16 Nov** | **488** | **72** | 14.8% |
| **17 Nov** | **668** | **109** | 16.3% |
| **18 Nov** | **643** | **67** | 10.4% |
| **19 Nov** | **753** | **43** | **5.7%** |
| **20 Nov** | **625** | **39** | **6.2%** |

    cohort week (16-20 Nov, five enumerated days)
    S samples   = 488 + 668 + 643 + 753 + 625 = 3 177  => mean volume 635.40 / day
    S positives =  72 + 109 +  67 +  43 +  39 =   330  (= those five days' stated confirmations exactly)
    positivity  = 330 / 3 177 = 10.387%

    matched comparison, week 46's five enumerated days (9, 12, 13, 14, 15 Nov)
      samples   = 557 + 602 + 485 + 634 + 435 = 2 713  => 542.60 / day
      positives =  52 +  57 +  62 +  60 +  56 =   287  => 10.579%
    => volume      542.60 -> 635.40 = **+17.10%**
       positivity  10.579% -> 10.387% = **-0.19 points** (essentially flat)
       positives/day 57.4 -> 66.0 = +15.0%

    WHO's weekly cross-check: 3 975 samples and 444 positives (11.2%) in week 46 against
      3 627 samples and 449 positives (12.4%) in week 45 => +9.6% volume, -1.2 points positivity

**Reading.** Volume up 17% at flat positivity is a broadening signature; the *within-week* path is the stronger
signal — positivity fell from 16.3% on 17 November to **5.7% and 6.2%** on 19 and 20 November at the two highest
volumes of the series. Two cautions: the national enumeration covers five of seven days, and the provincial
breakdowns explicitly include re-samples and samples from deaths (19 November: North Kivu "2.7% positivity on new
samples, 0% on follow-up controls and 6.7% on deaths"), which inflate volume and deflate positivity. The same
convention applied in week 46, so the *direction* is sound.

**Named laboratory backlog — small in the epicentre, real in the periphery** (`context_summary.json` line 9320,
`npi_summary.json` line 4606):
**51 Nord-Ubangi samples pending or awaiting re-collection on 15 November** (the province's own laboratory having
started analyses), falling to **8 analyses in progress on 16 November**; **1 of North Kivu's 165 samples received
still being analysed on 16 November**; **all 15 of Ituri's laboratories operational on 20 November, 320 samples
tested and none left in progress**; and in Bas-Uélé a persistent non-conformity problem (3 of 14 analysed samples
invalid on 15 November, 7 of 19 non-conforming with 2 under analysis on 20 November). WHO's week-46 note adds that
the Yakoma laboratory was still not operational on 14 November and that **118 samples were pending in North Kivu**.
Against ~635.40 samples a day nationally, 118 is **0.19 days of throughput** and 51 is **0.08 days** — small, but the
periphery's queue is no longer negligible, and INSP described laboratory throughput as "a binding constraint in the
newly affected provinces" on 19 November, with a pre-stock-out alert on laboratory consumables in one province.

*Alert cascade — the pipeline reached zero* (`npi_summary.json` line 1088; **no entry exists for 21 or 22 November**,
so five of the seven cohort days are observed):

| day | alerts | live + deaths | verified | validated | % of alerts | investigated | transferred | uninvestigated | provinces |
|---|---|---|---|---|---|---|---|---|---|
| (15 Nov) | 2 755 | 2 626 + 129 | **100%** | 368 | 13.4 | 368 | 162 | 0 | 6 |
| **16 Nov** | 4 232 | 4 073 + 159 | **100%** | 529 | 12.5 | 529 | 263 | **0** | 6 |
| **17 Nov** | 4 258 | 4 133 + 125 | **100%** | 444 | 10.4 | 444 | 245 | **0** | 6 |
| **18 Nov** | 4 495 | 4 332 + 163 | **100%** | 527 | 11.7 | 527 | 271 | **0** | 7 |
| **19 Nov** | 4 565 | 4 437 + 128 | **100%** | 518 | 11.3 | 518 | 283 | **0** | 6 |
| **20 Nov** | 4 604 | 4 410 + 194 | **100%** | 573 | 12.4 | 573 | 292 | **0** | 6 |

Internal checks: live + deaths = alerts on every day (4 073+159 = 4 232 ✓; 4 133+125 = 4 258 ✓; 4 332+163 = 4 495 ✓;
4 437+128 = 4 565 ✓; 4 410+194 = 4 604 ✓); validated + invalidated = alerts (529+3 703 = 4 232 ✓;
527+3 968 = 4 495 ✓; 573+4 031 = 4 604 ✓).

    S alerts (16-20 Nov)  = 4 232 + 4 258 + 4 495 + 4 565 + 4 604 = **22 154** => 4 430.80 / day
                            (WHO week 46: 26 919 over seven days = 3 846 / day) => **+15.2%**
    S validated           =   529 +   444 +   527 +   518 +   573 = **2 591**  => **518.20 / day** (w46: 488.60)
    validated-suspect rate among alerts = 2 591 / 22 154 = **11.695%**  (WHO week 46: 12.6%)
    S investigated        = 2 591 => **100.00%** investigated ; **uninvestigated = 0** (w46: 4 ; w45: 13)
    S transferred         =   263 +   245 +   271 +   283 +   292 = **1 354**
       => 1 354 / 2 591 = **52.26%**  (w46: 50.43%) => +1.8 points
    unverified stock = 0 over five days  (w46: 25 ; w45: 323 over four days)

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification / classification over the five days   = 0 alerts
    plus validated suspects not yet investigated               = 0
    => total suspects in the pipeline                          = 0
    => confirmations implicitly pending                        = **0**
                                                               = **0.0% of the week's confirmations**
                                                               (w46 0.3% ; w45 3.0% ; w44 8.2% ; w43 11.9% ;
                                                                w42 5.3% ; w41 0.6% ; w40 10.7% ; w38 19.3%)

**The first zero reading of the series.** Three cautions keep the speed bars from being narrowed on it: only five of
seven cohort days are observed; only six of the eight affected provinces transmitted alert data on four of those five
days; and `context_summary.json` line 28963 records a province carrying **all of its alert indicators as zero on
20 November** with only ten of its 14 points of control reporting. A zero queue among six reporting provinces is not
a zero queue nationally.

*Contact follow-up: a small retreat on a lighter workload* (`npi_summary.json` line 2395, `context_summary.json`
line 6101):

| day | seen / to follow | rate | provinces | lowest provinces |
|---|---|---|---|---|
| (15 Nov) | 30 243 / 35 559 | 85.1% | 5 | NK 76.7%, Tshopo 82.3%, HU 86.0%, Ituri 93.1% |
| **16 Nov** | 29 015 / 35 570 | **81.6%** | 5 | **Tshopo 75.3%**, NK 77.9%, HU 81.4%, Ituri 85.7% |
| **17 Nov** | 27 278 / 33 019 | **82.6%** | 5 | **Tshopo 73.1%**, NK 79.0%, Ituri 85.8% |
| **18 Nov** | 25 756 / 32 524 | **79.2%** | 6 | **NK 70.7%** (15 663), Tshopo 79.8%, Ituri 86.6% (14 145) |
| **19 Nov** | 25 501 / 29 891 | **85.3%** | 6 | **HU 77.4%**, NK 80.1%, Tshopo 84.1%, Ituri 91.9% |
| **20 Nov** | 28 945 / 35 643 | **81.2%** | 5 | **HU 78.2%**, NK 78.6%, Ituri 83.8%, Tshopo 87.1% |

    S seen 136 495 / S to follow 166 647 = **81.91%**   (WHO week 46: 82.9%) => **-0.99 points**
    mean workload 166 647 / 5 = **33 329.4 / day**      (WHO week 46: 34 521) => **-3.45%**

The national threshold is 95% and INSP states the rate remained below it every day. North Kivu sat between 70.7% and
80.1% on every cohort day; **Sud-Ubangi transmitted contact data on only one of five days** and **Bas-Uélé carries no
contact at all**. Treated as mildly adverse.

**Point-of-entry / control reporting completeness** (`context_summary.json` lines 35088, 7100, `npi_summary.json`
line 9301): **84.8% (123 of 145 sites) on 15 November** and **89.3% (134 of 150) on 16 November**, with Sud-Ubangi's
figures published as a **three-day cumulative** and Nord-Ubangi as "not applicable"; on **19 November** Tshopo 100%
(18/18), Ituri 95% (59/62), Bas-Uélé 91% (20/22), North Kivu 90% (19/21), Haut-Uélé 71% (10/14), South Kivu 56%
(5/9); on **20 November** Tshopo 100%, Ituri 98% (61/62), North Kivu 90% (20/22), Bas-Uélé 82%, Sud-Ubangi 80%
(4/5), Haut-Uélé 71%, South Kivu 56%. The two provinces carrying **94.8% of the cohort's cases** report from 90–98%
of their sites; the periphery does not. Separately, **Ituri's community-engagement pillar reported from only eight of
its 28 health zones (29%) on 17 November** and **ten of 28 (36%) on 20 November**.

*Detection mix — deceased persons a larger share of confirmations* (§2c): nationally, **117 of the week's 330
confirmations (35.45%) were community deaths found by post-mortem swab**, against 32.12% in week 46 and 30.93% in
week 45. The community-death share **of confirmed deaths** rose **0.579 → 0.636**. WHO's week-46 reading points the
other way one week earlier (community share 65.4% → 59.4%, "the lowest weekly share since 17–23 August"), so the
cohort week reverses that improvement.

*Post-mortem ascertainment: North Kivu up, Ituri down* (`npi_summary.json` lines 3523, 17161; `context_summary.json`
lines 15705, 17153):

**Ituri** (burial data exist for all five cohort days):

| day | alerts received | burials (%) | bodies swabbed | failures / postponements |
|---|---|---|---|---|
| (15 Nov) | 88 (incl. 12 carried over) | 71 (80.7%) | 64 of 85 (75.3%) | 21 failures (24.7%), 14 postponed |
| **16 Nov** | 122 (incl. 21 carried over) | 92 (75%) | **85** of 107 | 15 failures (12%), 14 postponed |
| **17 Nov** | 103 (88 new + 15 carried) | 66 (64%) | **69** of 94 | 12 failures (12%), 25 postponed (teams short at Mandima 7/25, Bunia 8/15) |
| **18 Nov** | 88 | 71 | **11** | burial teams short at Damas, Mambasa, Gety; IPC inputs short at Mandima, Nyankunde, Mambasa; strike at Tchomia |
| **19 Nov** | 74 | 49 | **10** | 14 postponed |
| **20 Nov** | 87 (incl. 10 carried over) | 59 of 87 (68%); 56 of 78 planned | **8** | **22 failures (23%)**, 14 postponed |

    Ituri swab coverage, same convention as prior rounds (swabbed / alerts received), all five days
        = (85 + 69 + 11 + 10 + 8) / (122 + 103 + 88 + 74 + 87) = 183 / 474 = **38.61%**
        (week 46: 234/444 = 52.70%)  => **-14.1 points**
    first two days alone : 154/225 = 68.4% ; last three days alone : 29/249 = 11.6%
    against burials carried out : 183 / (92+66+71+49+59) = 183/337 = **54.30%**

**North Kivu** (line 17161; all five cohort days):

| day | alerts received | burials | bodies swabbed | notes |
|---|---|---|---|---|
| (15 Nov) | 77 | 55 (71.4%) | **47** | 17 postponed |
| **16 Nov** | 78 (64 new + 14 carried) | 57 (73.1%) | **53** | 3 failures, 21 postponed |
| **17 Nov** | 95 (83 new + 12 carried) | 77 (81.1%) | **75** | 3 failures, 19 postponed, 2 unsecured bodies (Kyondo, Kalunguta) |
| **18 Nov** | 84 | 72 | **5** | 22 postponed; a positive body seized from the burial team at Musienene; security west of Kalunguta and on the Mabalako–Aloya axis |
| **19 Nov** | 67 | 59 | **2** | 19 postponed |
| **20 Nov** | 67 | 64 | **59** | 3 unsecured after failures (Kalunguta 2, Musienene 1), 2 neither secured nor swabbed (Mutwanga, Vuhovi) |

    coverage against alerts received, all five days
        = (53 + 75 + 5 + 2 + 59) / (78 + 95 + 84 + 67 + 67) = 194 / 391 = **49.62%**   (week 46: 110/290 = 37.93%)
    coverage against burials carried out
        = 194 / (57 + 77 + 72 + 59 + 64) = 194 / 329 = **58.97%**                      (week 46: 234/384 = 60.94%)
    postponement queue (Little's law), pooled over two weeks to avoid resting on one observation:
        postponed S = 29+16+15+20 (w46, four days) + 21+19+22+19 (w47, four days) = 161 over eight days
                    = 20.125 / day
        burials   S = 384 (w46, six days) + 329 (w47, five days) = 713 over eleven days = 64.818 / day
        queue ~ 20.125 / 64.818 = **0.3105 d**   (week 46 pooled reading: 0.3224 d)
        plus a deferred-swab allowance from the explicitly unsecured / not-swabbed bodies
             (2 on 17 Nov, 5 on 20 Nov) = 7 / 2 days = 3.5 / day against 64.818 burials/day = **0.054 d**
        => NK death->swab queue = 0.3105 + 0.054 = 0.3645 d, plus the 0.37 d of same-day handling used in prior
          rounds => **0.73 d**   (week 46: 0.76 d)

**Reading.** The provinces swapped roles. North Kivu's coverage against alerts recovered 11.7 points and its
postponement queue is stable; its two bad days (5 and 2 swabs) look like the same kind of partial-enumeration or
transient failure as last week's 4 and 7, since the province swabbed 53, 75 and 59 on the other three. Ituri's
collapse, by contrast, has **named mechanisms attached on the same days** — burial teams short at Damas, Mambasa and
Gety, IPC inputs short at Mandima, Nyankunde and Mambasa, a strike at Tchomia, 22 failures (23%) on 20 November —
which argues it is real, but also transient. Eventual-coverage settings, deliberately damped:

    Ituri      : 0.5 x 0.3861 (this week) + 0.5 x 0.5270 (last week) = 0.4566  => take **0.46** (w46: 0.527)
    North Kivu : held at **0.86** - not restored to 0.90 despite the recovery, because of the 5 and 2 swab days,
                 the three unsecured bodies of 20 November and the body seized at Musienene
    others     : **0.57** (w46: 0.55) - Tshopo's weekly completion nearly doubled (34.7% -> 62.2%) while
                 Bas-Uele completed none of its six requests; the group carries only 6.0% of the week's deaths

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (§2c)
        Ituri 66/184 = 0.358696 at 0.46 ; North Kivu 107/184 = 0.581522 at 0.86 ; others 11/184 = 0.059783 at 0.57
        = 0.358696 x 0.46 + 0.581522 x 0.86 + 0.059783 x 0.57
        = 0.165000 + 0.500109 + 0.034076 = **0.699185 -> 0.699**
        (week 46: 0.687 ; w45: 0.751 ; w44: 0.749 ; w43: 0.762 ; w42: 0.793)

A rise of **1.2 points**, produced almost entirely by the shift of death weight from the deteriorating province to
the recovering one. This is why `π_deaths` is restored to 0.85 while the death far tail is still cut slightly (§4.1).

**WHO's weekly burial-completion figures for week 46** (9–15 November, `npi_summary.json` line 3523,
`context_summary.json` line 17153) give a much more favourable picture on a different metric: **1 226 of 1 356
requests nationally (90.4%)** against 1 247 of 1 379 (90.4%) in week 45, with **refusals falling 151 → 52**;
**Ituri 679 of 718 (94.6%)**, **North Kivu 489 of 555 (88.1%**, down from 93.5%**)**, **Haut-Uélé 35 of 40 (87.5%)**,
**Tshopo 23 of 37 (62.2%**, up from 34.7%**)** and **none of Bas-Uélé's six requests completed**. Completion is not
swab coverage, but the 56-point gap with Ituri's daily swab lines is carried as uncertainty (§6.1 item 3).

*Security, strikes and other standing constraints, all in-repo:* a **strike at Tchomia (Ituri)** on 15, 17, 18 and
20 November; **IPC teams insufficient at Mangala and Mandima with inputs lacking at Mandima, Nyankunde and Mambasa**
on 15–20 November; **North Kivu ring activation** 14 of 22 (16 Nov), 12 of 22 (17 Nov), 12 of 32 = 37.5% (18 Nov),
55 of 59 = 93.2% (19 Nov), with household decontamination at 26.9%, 12.5%, 36.4% and 31.3%; **Ituri rings 23 of 28
(16 Nov) but 25 of 46 = 54.3% (20 Nov)**; **security blockages on the Mabalako–Aloya axis and west of Kalunguta**
(17 and 18 November); the **Butuhe point of control in North Kivu still closed since the security incident of
26 September**; **a positive body seized from the safe-burial team at Musienene** (18 November); **no suspected case
detected at the crossings of North Kivu, South Kivu, Tshopo, Haut-Uélé or Bas-Uélé was transferred on 19 November
(0% everywhere)** and **no intercepted body was swabbed or secured in North Kivu that day**, while a 14-year-old's
body was intercepted at Apinaka (Ituri) **with no swab taken**; **243 patients (five confirmed, 238 suspected) cared
for in ordinary health establishments outside the treatment and transit network in North Kivu on 19 November**, and
**48 suspected patients held in ordinary establishments** in another province.

### 3.4 Laboratory / isolation leg by Little's law

The national isolation column is **better corroborated than last round but still not usable raw**. Values and the
same source's provincial enumeration (`npi_summary.json` line 7160, `context_summary.json` line 15041):

| day | national (CSV) | Ituri | Ituri split | North Kivu | NK split | reconciles? |
|---|---|---|---|---|---|---|
| **16 Nov** | **1 743** | 394 (37%: 49% susp, 24% conf) | — | 521 | 108 conf + **413 susp** (0.792706) | not testable |
| **17 Nov** | **1 743** (repeat) | 397 (37%) | — | 577 (72%) | — | doubtful (repeated value) |
| **18 Nov** | **1 722** | 607 | — | 638 (82.7%) | — | not testable |
| **19 Nov** | **2 079** | 415 (39%: 54% susp, 24% conf) | — | 604 | 139 conf + **465 susp** (0.769868) | **exact** ("2 079 patients in isolation nationally") |
| **20 Nov** | **2 036** | 611 | 372/239 as published; **239 conf + 372 susp** on the transposed reading (0.608838) | 599 | 152 conf + **447 susp** (0.746244) | **exact** ("2 036 patients in isolation nationally") |

The national column is reproduced **to the unit by the narrative on 19 and 20 November**, which is better than last
round. But it cannot be reconciled with the provincial enumeration: on 19 November Ituri held 415 patients and North
Kivu 361 inside its centres (604 hospitalised less 243 outside), i.e. 776 against a national 2 079. The column is
therefore measuring a broader population than the provincial lines, and the **ratio** needed for Little's law is
estimated from the provincial stock instead.

    suspect share of the isolation stock - FOUR province-day measurements inside the cohort week
      (0.792706 + 0.769868 + 0.746244 + 0.608838) / 4 = 2.917656 / 4 = **0.729414**
      pooled with week 46's eight (S 5.689799) over twelve province-days
        = (5.689799 + 2.917656) / 12 = 8.607455 / 12 = **0.717288**

    mean national isolation stock - estimated by scaling, because the CSV column cannot be used raw
      Ituri + North Kivu stock, five cohort days : 394+521 = 915 ; 397+577 = 974 ; 607+638 = 1 245 ;
        415+604 = 1 019 ; 611+599 = 1 210  => mean 5 363 / 5 = **1 072.6**
      week 46's complete days (10 Nov 980, 12 Nov 953) => 966.5  => 1 072.6 / 966.5 = **+10.98%**
      week 46's national estimate was 1 087, so 1 087 x 1.1098 = **1 206.3 => take 1 206**

    mean daily inflow (validated suspects, 16-20 Nov) = 2 591 / 5 = **518.20 / day** (w46: 488.60) => +6.1%
    mean daily laboratory throughput (16-20 Nov)      = 3 177 / 5 = **635.40 / day** (w46: 569.50) => +11.6%

Four readings bracket the leg:

    this week's own shares (0.729414) : 1 206 x 0.729414 = 879.67 suspects
    pooled shares          (0.717288) : 1 206 x 0.717288 = 865.05 suspects

    own shares,    validated-suspect denominator : 879.67 / 518.20 = **1.6975 d**
    pooled shares, validated-suspect denominator : 865.05 / 518.20 = **1.6693 d**
    own shares,    laboratory-throughput denom.  : 879.67 / 635.40 = **1.3844 d**
    pooled shares, laboratory-throughput denom.  : 865.05 / 635.40 = **1.3614 d**

    chosen value : 0.7 x mean(validated readings) + 0.3 x mean(laboratory readings)
                 = 0.7 x (1.6975 + 1.6693)/2 + 0.3 x (1.3844 + 1.3614)/2
                 = 0.7 x 1.68340 + 0.3 x 1.37290 = 1.178380 + 0.411870 = 1.590250  => take **1.59 d**

Prior rounds: 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → 1.20 → 1.27 → 1.31 →
1.35 → 1.50 → **1.59**. The leg lengthens **+0.09 d**: the epicentre isolation stock rose 11.0% while the
validated-suspect inflow rose only 6.1% and laboratory throughput 11.6%, and the suspect share rose 0.711 → 0.729.
**Sensitivities:** using the raw CSV five-day mean (1 864.6) with the same shares would give **2.48 d**; scaling the
Ituri+North Kivu stock by the two provinces' 94.8% share of the week's cases (1 131.5) would give **≈1.49 d**. The
chosen 1.59 d sits near the lower end of that band and is flagged as uncertainty 4.

### 3.5 Right-truncation flags, explicit

- **`anchor_date` is two days short of `current_week_ending`** — the largest such gap of this forecast series. The
  series stops at Friday 20 November; **Saturday 21 and Sunday 22 November have had no reporting opportunity at all**
  in the data available. That is worth **+0.035** on the case headline and **+0.085** on the death headline relative
  to the pure week-end reading (§4.2, §4.3), and it is the dominant reason both headlines rose round on round.
- **No publication day is missing inside the observed window** — SitReps N°186 through N°190 all exist and all five
  observed cohort days reconcile exactly with the series on the case side.
- **Pillar coverage inside the cohort week:** the alert cascade covers **five of seven** days (nothing for 21 or
  22 November) with six of eight provinces transmitting on four of them; the national laboratory enumeration
  **five of seven**; the isolation splits **four province-days across three days**; contact follow-up **five of
  seven**; the Ituri burial pillar **five of seven**; the North Kivu burial pillar **five of seven**.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4807): national trends should be
  interpreted cautiously given reporting delays and retrospective data reconciliation, and increases may "reflect
  retrospective data reconciliation (batch reporting) and therefore do not necessarily represent new infections or
  deaths that occurred during the reporting period", with the shaded area of the most recent epidemiological week of
  its curve again marking the data as incomplete.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete".
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%**. Roughly **one confirmed case in five
  still never acquires an onset date**. This reading is now **sixteen weeks stale**.
- **Onset→death median 8 days** (WHO, `context_summary.json`, still the newest such figure): "a median interval of
  eight days from symptom onset to death, with almost half of deaths occurring within the first week of illness".
- **Explicit batch reporting inside the cohort week:** `context_summary.json` line 35088 records that **Sud-Ubangi's
  point-of-entry figures for 15–16 November were published as a three-day cumulative** and Nord-Ubangi's as "not
  available"; one province carried **all alert indicators as zero on 20 November**.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases over the five observed cohort days (series) = 182 / 330 = 0.5515  (stated basis 184/330 = 0.5576)
    incremental CFR on full weeks : 50.64% (1 Nov) -> 49.78% (8 Nov) -> 54.07% (15 Nov)
                                    -> **55.15% (Mon-Fri, week 47)**
    cumulative CFR : 48.753% (31 Oct) -> 48.746% (7 Nov) -> 48.925% (15 Nov) -> **49.098% (20 Nov)**

The incremental CFR has oscillated between 45% and 56% all autumn, so 55.15% is at the top of its range but the
*change* is only +0.55 points on the matched comparison, against +4.67 last round. The adverse case-ascertainment
trend has stopped moving.

Community-death share of confirmed deaths, national, 16–20 November (§2c):

    community : 20 + 34 + 24 + 22 + 17 = 117
    total     : 39 + 48 + 37 + 37 + 23 = 184
    share     : 117 / 184 = 0.635870  => take **0.636**
    (week 46 0.579 ; w45 0.610 ; w44 0.625 ; w43 0.600 ; w42 0.611 ; w41 0.638)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds, on the five-day totals
330 cases / 184 stated deaths):

    post-mortem-confirmed (community deaths)         : 117 => 117 / 330 = 0.354545  (w46 0.321244)
    confirmed alive, then died in a treatment centre : 184 - 117 =  67 =>  67 / 330 = 0.203030  (w46 0.233161)
    confirmed alive and surviving                    : 330 - 184 = 146 => 146 / 330 = 0.442424  (w46 0.445596)
                                                       (0.354545 + 0.203030 + 0.442424 = 0.999999 ✓)

Weight moved **into** the post-mortem pathway (+0.033) and **out of** the treatment-centre pathway (−0.030); the
surviving share is essentially flat (−0.003). Since the post-mortem pathway is the longest, this lengthens the case
mean.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.053 d**, a *death-weighted provincial blend* (Ituri 66 deaths = 35.8696%, North Kivu 107 =
  58.1522%, others 11 = 5.9783%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒
  1.0 d, so slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.374570 d per unit coverage**.

      Ituri      , coverage 0.46 : 1.4 + 1.374570 x (0.549 - 0.46) = 1.4 + 0.122337 = **1.5223 d**  (w46 1.430)
      North Kivu                 : pooled burial queue 0.3105 d + deferred-swab allowance 0.054 d + the same
                                   0.37 d of same-day handling used in prior rounds  => **0.73 d**   (w46 0.76)
      others     , coverage 0.57 : 1.4 - 1.374570 x 0.021 = **1.3711 d**                             (w46 1.399)
      blend : 0.358696 x 1.5223 + 0.581522 x 0.73 + 0.059783 x 1.3711
            = 0.546043 + 0.424511 + 0.081966 = 1.052520  => take **1.053 d**   [week 46: 1.109 d]

  The leg **shortens** even though the epicentre deteriorated, because 58% of the week's deaths now sit in the fast
  province.

- **swab → national report = 1.59 d** (§3.4).
- **contact-derived detection share ≈ 0.23**, **held for a third round**. For a rise: verification and investigation
  both at 100% on five of five days, zero uninvestigated suspects, transfer up 1.8 points to 52.26%. For a fall:
  contact follow-up down 0.99 points on a 3.45% lighter workload, North Kivu at 70.7–80.1% every day, Sud-Ubangi
  transmitting on one of five days, Bas-Uélé carrying no contacts at all. Offsetting ⇒ **held at 0.23**.

Weighted mean occurrence(onset) → national-report for **cases** (every pathway embeds the laboratory leg, so all
three move with the +0.09 d of §3.4):

    post-mortem pathway     : 8.0 onset->death + 1.053 to swab + 1.59 lab = 10.643 d
    treatment-centre pathway: 8.000 + 0.08                                =  8.080 d
    surviving pathway       : 0.23 x (2.73 + 1.59) + 0.77 x (7.105 + 1.59)
                            = 0.23 x 4.320 + 0.77 x 8.695 = 0.993600 + 6.695150 = 7.688750 d

    0.354545 x 10.643   = 3.773422
  + 0.203030 x  8.080   = 1.640482
  + 0.442424 x  7.68875 = 3.401688
  = **8.815592 days**       (week 46: 8.677992 d)

Decomposition of the +0.137600 d, each step computed by hand:

    (a) new legs, OLD weights (.321244/.233161/.445596) and contact share 0.23 :
        0.321244 x (10.643 - 10.609) + 0.233161 x 0 + 0.445596 x (7.68875 - 7.59875)
      = 0.010922 + 0 + 0.040104 = **+0.051026**   => 8.677992 + 0.051026 = 8.729018
        ( = +0.090 lab leg at weight 1, -0.056 death->swab at weight 0.321 )
    (b) new weights, contact share unchanged : 8.815592 - 8.729018 = **+0.086574**
    total : +0.051026 + 0.086574 = **+0.137600**  ✓  (8.677992 + 0.137600 = 8.815592 ✓)

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~63.6% of them, and
near-simultaneous for the treatment-centre fraction:

    core mean = 0.636 x (1.053 swab + 1.59 lab + 1.0 provincial aggregation) + 0.364 x 1.80
              = 0.636 x 3.643 + 0.364 x 1.80 = 2.316948 + 0.655200 = **2.972148 d**   (week 46: 2.847411)

A rise of **+0.125 d**: the 0.09-d longer laboratory leg, the 0.056-d shorter death→swab leg and — dominating both —
the community share rising 0.579 → 0.636, which shifts weight onto the longer branch. Applying the same offset used
in the last twelve rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.1721 d**
(week 46: 4.0474).

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 A / 0.4 B — weights deliberately unchanged.** `anchor_date` (20 Nov) is
*two* days short of `current_week_ending` (22 Nov), against one day short in the last several rounds. The blend used
since late September is retained so that the change of data vintage shows up in the headline rather than being
absorbed by a tuned weight; the pure-A and pure-B corners are reported alongside, and §4.2/§4.3 give the like-for-like
B comparison.

- **Convention A (anchor-limited, weight 0.6).** Cut-offs **20 Nov, 27 Nov, 4 Dec, 11 Dec, 18 Dec**. This is what the
  repo can actually show. Saturday 21 November has **−1** days available and Sunday 22 November **−2**, so both
  contribute `F = 0` at h = 0.
- **Convention B (week-end, weight 0.4).** Cut-offs **22 Nov, 29 Nov, 6 Dec, 13 Dec, 20 Dec** — the literal reading of
  the spec's "reported by `current_week_ending`".

Days available (occurrence day → days to each cut-off):

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 16 Nov | 4 | 11 | 18 | 25 | 32 | 6 | 13 | 20 | 27 | 34 |
| Tue 17 Nov | 3 | 10 | 17 | 24 | 31 | 5 | 12 | 19 | 26 | 33 |
| Wed 18 Nov | 2 | 9 | 16 | 23 | 30 | 4 | 11 | 18 | 25 | 32 |
| Thu 19 Nov | 1 | 8 | 15 | 22 | 29 | 3 | 10 | 17 | 24 | 31 |
| Fri 20 Nov | 0 | 7 | 14 | 21 | 28 | 2 | 9 | 16 | 23 | 30 |
| Sat 21 Nov | −1 (F=0) | 6 | 13 | 20 | 27 | 1 | 8 | 15 | 22 | 29 |
| Sun 22 Nov | −2 (F=0) | 5 | 12 | 19 | 26 | 0 | 7 | 14 | 21 | 28 |

**Within-week occurrence weights — uniform, with the sensitivity stated.** The two growth readings now disagree in
sign for each metric (§3.1), so uniform is a genuine compromise:

    w_d = 1/7 = 0.1428571 for each of the seven days ; S = 7 x 0.1428571 = 1.000000 ✓

**Sensitivity, computed by hand (convention B, horizon 0), under the *rising* Mon–Fri reading.**

    cases, daily factor 1.012270^(1/7) : ln 1.012270 = 0.012195 , /7 = 0.001742 , exp = 1.001744
      normalised w (Mon...Sun) = (0.1421119, 0.1423597, 0.1426079, 0.1428566, 0.1431057, 0.1433552, 0.1436051)
      S w F = .1421119x.306 + .1423597x.241 + .1426079x.181 + .1428566x.124 + .1431057x.072
             + .1433552x.034 + .1436051x.012
            = .0434862 + .0343087 + .0258120 + .0177142 + .0103036 + .0048741 + .0017233 = 0.1382221
      against 0.1385714 uniform => x pi 0.74 => the case headline would RISE by **0.0003** (negligible)

    deaths, daily factor 1.022472^(1/7) : ln 1.022472 = 0.022223 , /7 = 0.003175 , exp = 1.003180
      normalised w = (0.1414999, 0.1419499, 0.1424013, 0.1428541, 0.1433084, 0.1437641, 0.1442212)
      S w F = .1414999x.607 + .1419499x.553 + .1424013x.489 + .1428541x.379 + .1433084x.263
             + .1437641x.142 + .1442212x.043
            = .0858904 + .0784983 + .0696342 + .0541417 + .0376901 + .0204145 + .0062015 = 0.3524707
      against 0.3537143 uniform => x pi 0.85 => the death headline would RISE by **0.001**

Under the *falling* 21-day reading the signs reverse at the same order of magnitude. Uniform weights stand; both
sensitivities are absorbed into the level intervals (§4.4).

**`π`.** `π_cases = 0.74` (**raised from 0.73**) and `π_deaths = 0.85` (**raised from 0.84**).

`π_cases` raised to 0.74:

- For a *rise*: **zero unverified alerts and zero uninvestigated suspects on all five observed days** — the first
  such week of the series — with the implied pending-confirmation queue at **0.0%**; **sample volume +17.10%** with
  positivity flat and falling to **5.7% and 6.2%** on the last two days; **the day's laboratory positives equalling
  the day's confirmations 5 of 5**; **all 15 Ituri laboratories operational with no sample left in progress on
  20 November**; **transfer rate +1.8 points to 52.26%**; **WHO ESR 27 reproducing the series at 15 November to the
  unit, including the week-46 increments 442 / 239**; and WHO's own quantification that retrospective addition runs
  at **+0.22% / −0.75%** of a three-week block.
- For a *fall*: **contact follow-up −0.99 points on a 3.45% lighter workload**, with North Kivu at 70.7–80.1% every
  day, **Sud-Ubangi transmitting contact data on one of five days** and **Bas-Uélé carrying no contacts at all**;
  the **cumulative CFR drifting up to 49.098%** with the incremental CFR at 55.15%; **Ituri's community-engagement
  pillar reporting from 29–36% of its health zones**; peripheral point-of-entry completeness (**South Kivu 56%,
  Haut-Uélé 71%**); **one province carrying all alert indicators as zero on 20 November**; and **Bas-Uélé's sample
  non-conformity at 21.4–36.8%**.

The judgement: last round `π_cases` was cut from 0.74 on an adverse CFR-and-mix move of **+4.67 points**. That move
has stopped (**+0.55 points**), the surviving-case share is flat (0.4456 → 0.4424), and the queue and testing
evidence reached their best readings of the series. The cut is therefore released. Sequence of `π_cases`:
0.74 → 0.72 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → **0.74**.

`π_deaths` raised to 0.85:

    up   : death-weighted national post-mortem coverage **0.687 -> 0.699**; North Kivu's coverage against alerts
           **37.9% -> 49.6%** with 53, 75 and 59 bodies swabbed on three of five days; WHO's week-46 national burial
           completion **90.4%** with refusals falling **151 -> 52** and Tshopo nearly doubling (34.7% -> 62.2%);
           and last round's cut was explicitly flagged as possibly resting on two partial-enumeration days, which
           the recovery now supports
    down : Ituri's daily swab coverage **52.7% -> 38.6%** with 11, 10 and 8 bodies swabbed on three consecutive days
           and 22 failures (23%) on 20 November; the community-death share of confirmed deaths rising
           **0.579 -> 0.636**, i.e. more mortality depending on the post-mortem pathway; Bas-Uele completing none of
           six burial requests; three bodies left unsecured and two neither secured nor swabbed in North Kivu on
           20 November; a positive body seized from the burial team at Musienene; the Ituri **493-death allocation
           block static for 35 days**
    net  : a one-notch restoration, consistent with the damped mapping used in prior rounds (last round a 6.4-point
           coverage fall bought one notch; a 1.2-point rise buys the notch back only because last round's cut was
           itself flagged as provisional)

Implied true CFR = 49.098% × 0.74 / 0.85 = **42.74%** (prior rounds 41.7%, 41.5%, 41.6%, 41.0%, 41.6%, 40.8%, 41.5%,
41.5%, 41.5%, 42.0%, 41.9%, 40.8%, 42.44%, 42.44%, 42.53%). Still **~0.7 points above the historical band
(40.8–42.0%)**, and the 0.21-point drift from last round is entirely the cumulative CFR's own rise (48.945% →
49.098%) rather than a change in `π_deaths/π_cases`. Raising only `π_cases` would have put it at 43.25%; that is the
reason both were moved together. Flagged as uncertainty 5.

**Case CDF (DRC), median 8.816 d, `π = 0.74`.** The prior round's CDF time-*dilated* by
8.815592/8.677992 = 1.015856, i.e. `F_new(d) = F_old(0.984392 d)`, which preserves its shape; the far tail is the
natural result of the dilation, **F(34) = .966**:

    F(0)=.012 F(1)=.034 F(2)=.072 F(3)=.124 F(4)=.181 F(5)=.241 F(6)=.306 F(7)=.376 F(8)=.447 F(9)=.512
    F(10)=.570 F(11)=.621 F(12)=.667 F(13)=.705 F(14)=.739 F(15)=.768 F(16)=.794 F(17)=.816 F(18)=.836
    F(19)=.854 F(20)=.870 F(21)=.884 F(22)=.895 F(23)=.906 F(24)=.916 F(25)=.924 F(26)=.931 F(27)=.938
    F(28)=.944 F(29)=.949 F(30)=.953 F(31)=.957 F(32)=.960 F(33)=.963 F(34)=.966

(Worked examples of the dilation: `F_new(6) = F_old(5.906352) = .246 + 0.906352 × (.312 − .246) = .3058 → .306`;
`F_new(14) = F_old(13.781488) = .713 + 0.781488 × (.746 − .713) = .7388 → .739`;
`F_new(24) = F_old(23.625408) = .910 + 0.625408 × (.919 − .910) = .9156 → .916`.
Median: 8 + (.500 − .447)/(.512 − .447) = 8 + .053/.065 = **8.815 d**, against the 8.8156-d target — a 0.0006-d
rounding residual. Peak increment .071 at d = 8; increments before the peak .012, .022, .038, .052, .057, .060, .065,
.070, .071 are increasing and after it .065, .058, .051, .046, .038, .034, .029, .026, .022, .020, .018, .016, .014,
.011, .011, .010, .008, .007, .007, .006, .005, .004, .004, .003, .003, .003 — monotone non-increasing ✓.)
The far tail is **not further adjusted**: the zero queue, 100% verification and investigation, the 5-of-5
laboratory identity and the WHO cross-check argue for raising it, while the peripheral gaps (South Kivu 56%,
Haut-Uélé 71%, Sud-Ubangi's three-day cumulative, one province's all-zero alert table, Nord-Ubangi's 51 pending
samples, Bas-Uélé's non-conformity) argue for cutting it; they are treated as offsetting.

**Death CDF (DRC), median 4.172 d, `π = 0.85`, far tail F(34) = .945 (cut from .947).** The prior round's CDF
dilated by 4.172148/4.046 = 1.031177, i.e. `F_new(d) = F_old(0.969768 d)`, with `F(4)` and `F(5)` set to .489 and
.553 so that the realised median hits the target exactly at three decimals, and the tail from d = 26 re-tapered:

    F(0)=.043 F(1)=.142 F(2)=.263 F(3)=.379 F(4)=.489 F(5)=.553 F(6)=.607 F(7)=.653 F(8)=.692 F(9)=.725
    F(10)=.753 F(11)=.777 F(12)=.798 F(13)=.816 F(14)=.832 F(15)=.847 F(16)=.859 F(17)=.870 F(18)=.881
    F(19)=.890 F(20)=.898 F(21)=.904 F(22)=.910 F(23)=.915 F(24)=.919 F(25)=.923 F(26)=.927 F(27)=.930
    F(28)=.933 F(29)=.936 F(30)=.938 F(31)=.940 F(32)=.942 F(33)=.944 F(34)=.945

(Worked examples: `F_new(2) = F_old(1.939536) = .145 + 0.939536 × (.271 − .145) = .2634 → .263`;
`F_new(10) = F_old(9.697680) = .734 + 0.697680 × (.761 − .734) = .7528 → .753`;
`F_new(20) = F_old(19.395360) = .895 + 0.395360 × (.902 − .895) = .8978 → .898`.
Median check: 4 + (.500 − .489)/(.553 − .489) = 4 + .011/.064 = **4.172 d** — exact at three decimals. Tail re-taper
from F(25) = .923 to F(34) = .945: nine increments .004, .003, .003, .003, .002, .002, .002, .002, .001 summing to
.022 ✓ and each ≤ the d = 25 increment of .004 ✓. Mode at d = 2, peak increment .121; increments after the mode
.116, .110, .064, .054, .046, .039, .033, .028, .024, .021, .018, .016, .015, .012, .011, .011, .009, .008, .006,
.006, .005, .004, .004, .004, .003, .003, .003, .002, .002, .002, .002, .001 — monotone non-increasing ✓, giving
F(34) = **.945** against **.966** for cases.)
The 0.2-point tail cut is the recoverable-delay counterpart of Ituri's swabbing collapse: bodies buried without a
swab are mostly permanent loss (that is `π_deaths`), but the explicitly unsecured and not-swabbed bodies, the
21/19/22/19-a-day postponement stock, the body seized at Musienene, the unswabbed interceptions at Apinaka and in
North Kivu, and the 493-death allocation block static for 35 days put extra mass beyond 34 days. It is **not** cut
further because North Kivu recovered and WHO's weekly burial completion stands at 90.4% with refusals down
two-thirds.

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7. **Convention B** (cut-offs 22 Nov, 29 Nov, 6 Dec, 13 Dec, 20 Dec):

    h=0 (d = 6,5,4,3,2,1,0) : .306+.241+.181+.124+.072+.034+.012 = 0.970 => 0.1385714
    +1  (d = 13...7)        : .705+.667+.621+.570+.512+.447+.376 = 3.898 => 0.5568571
    +2  (d = 20...14)       : .870+.854+.836+.816+.794+.768+.739 = 5.677 => 0.8110000
    +3  (d = 27...21)       : .938+.931+.924+.916+.906+.895+.884 = 6.394 => 0.9134286
    +4  (d = 34...28)       : .966+.963+.960+.957+.953+.949+.944 = 6.692 => 0.9560000

**Convention A** (cut-offs 20 Nov, 27 Nov, 4 Dec, 11 Dec, 18 Dec; 21 and 22 Nov contribute 0 at h = 0):

    h=0 (d = 4,3,2,1,0,-1,-2) : .181+.124+.072+.034+.012+0+0 = 0.423 => 0.0604286
    +1  (d = 11...5)          : .621+.570+.512+.447+.376+.306+.241 = 3.073 => 0.4390000
    +2  (d = 18...12)         : .836+.816+.794+.768+.739+.705+.667 = 5.325 => 0.7607143
    +3  (d = 25...19)         : .924+.916+.906+.895+.884+.870+.854 = 6.249 => 0.8927143
    +4  (d = 32...26)         : .960+.957+.953+.949+.944+.938+.931 = 6.632 => 0.9474286

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 x 0.0604286 + 0.4 x 0.1385714 = 0.0362572 + 0.0554286 = 0.0916858
    +1  : 0.6 x 0.4390000 + 0.4 x 0.5568571 = 0.2634000 + 0.2227428 = 0.4861428
    +2  : 0.6 x 0.7607143 + 0.4 x 0.8110000 = 0.4564286 + 0.3244000 = 0.7808286
    +3  : 0.6 x 0.8927143 + 0.4 x 0.9134286 = 0.5356286 + 0.3653714 = 0.9010000
    +4  : 0.6 x 0.9474286 + 0.4 x 0.9560000 = 0.5684572 + 0.3824000 = 0.9508572

Multiply by `π = 0.74` to get cumulative completeness of the cohort:

    h=0 : 0.0916858 x .74 = 0.0678475  => unreported = 1 - 0.0678475 = **0.932**
    +1  : 0.4861428 x .74 = 0.3597457
    +2  : 0.7808286 x .74 = 0.5778132
    +3  : 0.9010000 x .74 = 0.6667400
    +4  : 0.9508572 x .74 = 0.7036343

Cumulative still-unreported and the incremental late bars (the latter taken as successive differences of the
**rounded** still-series so that the identities close exactly on the medians):

    still : +1 1 - 0.3597457 = 0.6402543 -> **0.640**   +2 1 - 0.5778132 = 0.4221868 -> **0.422**
            +3 1 - 0.6667400 = 0.3332600 -> **0.333**   +4 1 - 0.7036343 = 0.2963657 -> **0.296**
    late  : +1 0.932 - 0.640 = **0.292**  (model 0.2919)   +2 0.640 - 0.422 = **0.218**  (model 0.2181)
            +3 0.422 - 0.333 = **0.089**  (model 0.0889)   +4 0.333 - 0.296 = **0.037**  (model 0.0369)
    S late = 0.292 + 0.218 + 0.089 + 0.037 = **0.636** ; 0.932 - 0.636 = **0.296** = still_+4 ✓

Of the 0.296: `1 − π = 0.260` is the permanent component and ≈**0.036** is still in the pipeline beyond four weeks
(week 46: 0.032).

**Round-on-round comparison, like for like.** Last round the blend gave **0.916** and the pure week-end reading
**0.897**; this round the pure week-end reading gives **1 − 0.74 × 0.1385714 = 0.897** and the blend **0.932**.
Pure-A this round is **1 − 0.74 × 0.0604286 = 0.955**. **Readers comparing rounds should compare the B column:
0.897 → 0.897, i.e. unchanged.** The whole of the +0.016 in the headline is the anchor moving from one day short to
two days short, partly offset by the higher `π_cases`.

### 4.3 Worked arithmetic — DRC deaths

**Convention B:**

    h=0 (d = 6...0)   : .607+.553+.489+.379+.263+.142+.043 = 2.476 => 0.3537143
    +1  (d = 13...7)  : .816+.798+.777+.753+.725+.692+.653 = 5.214 => 0.7448571
    +2  (d = 20...14) : .898+.890+.881+.870+.859+.847+.832 = 6.077 => 0.8681429
    +3  (d = 27...21) : .930+.927+.923+.919+.915+.910+.904 = 6.428 => 0.9182857
    +4  (d = 34...28) : .945+.944+.942+.940+.938+.936+.933 = 6.578 => 0.9397143

**Convention A:**

    h=0 (d = 4,3,2,1,0,-1,-2) : .489+.379+.263+.142+.043+0+0 = 1.316 => 0.1880000
    +1  (d = 11...5)          : .777+.753+.725+.692+.653+.607+.553 = 4.760 => 0.6800000
    +2  (d = 18...12)         : .881+.870+.859+.847+.832+.816+.798 = 5.903 => 0.8432857
    +3  (d = 25...19)         : .923+.919+.915+.910+.904+.898+.890 = 6.359 => 0.9084286
    +4  (d = 32...26)         : .942+.940+.938+.936+.933+.930+.927 = 6.546 => 0.9351429

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 x 0.1880000 + 0.4 x 0.3537143 = 0.1128000 + 0.1414857 = 0.2542857
    +1  : 0.6 x 0.6800000 + 0.4 x 0.7448571 = 0.4080000 + 0.2979428 = 0.7059428
    +2  : 0.6 x 0.8432857 + 0.4 x 0.8681429 = 0.5059714 + 0.3472572 = 0.8532286
    +3  : 0.6 x 0.9084286 + 0.4 x 0.9182857 = 0.5450572 + 0.3673143 = 0.9123715
    +4  : 0.6 x 0.9351429 + 0.4 x 0.9397143 = 0.5610857 + 0.3758857 = 0.9369714

Multiply by `π = 0.85`:

    h=0 : 0.2542857 x .85 = 0.2161428  => unreported = 1 - 0.2161428 = **0.784**
    +1  : 0.7059428 x .85 = 0.6000514
    +2  : 0.8532286 x .85 = 0.7252443
    +3  : 0.9123715 x .85 = 0.7755158
    +4  : 0.9369714 x .85 = 0.7964257

    still : +1 1 - 0.6000514 = 0.3999486 -> **0.400**   +2 1 - 0.7252443 = 0.2747557 -> **0.275**
            +3 1 - 0.7755158 = 0.2244842 -> **0.224**   +4 1 - 0.7964257 = 0.2035743 -> **0.204**
    late  : +1 0.784 - 0.400 = **0.384**  (model 0.3839)   +2 0.400 - 0.275 = **0.125**  (model 0.1252)
            +3 0.275 - 0.224 = **0.051**  (model 0.0503)   +4 0.224 - 0.204 = **0.020**  (model 0.0209)
    S late = 0.384 + 0.125 + 0.051 + 0.020 = **0.580** ; 0.784 - 0.580 = **0.204** = still_+4 ✓

Of the 0.204: 0.150 permanent (`1 − π`) + ≈**0.054** slow pipeline (week 46: 0.051). That live slow pipeline grew
again — the quantitative trace of Ituri's swabbing collapse and of the postponement and unsecured-body stock.
Like-for-like: last round's week-end convention gave **0.697**; this round's gives
**1 − 0.85 × 0.3537143 = 0.699** — **+0.002**. The blended 0.784 is 0.085 above the pure-B figure purely because the
anchor is two days short; pure-A is **1 − 0.85 × 0.1880000 = 0.840**.

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by two things:

- a **level** `U` — the fraction of the cohort not reported by `current_week_ending`; and
- a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* that arrive in weeks +1…+4, with `Σc ≤ 1`.

Then, identically on every path,

    late_+k  = U · c_k                        and        still_+k = U · (1 - S_{j<=k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile, the four shares
are driven by one common speed factor plus bar-specific noise. Independence remains the honest reading: the level is
driven by `π`, by the *location* of the delay distribution and by the publication convention, whereas the speed is
driven by the *shape* of the right tail (alert verification, investigation, burial carry-over, provincial
harmonisation, strikes and insecurity). Assuming them comonotone would artificially narrow the late bars.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.313305, 0.233906, 0.095494, 0.039700) , S = 0.682405 , residual share s4 = 0.317595
             check 0.932 x (0.3133, 0.2339, 0.0955, 0.0397, 0.3176) = (0.292, 0.218, 0.089, 0.037, 0.296) ✓
    deaths : c = (0.489796, 0.159439, 0.065051, 0.025510) , S = 0.739796 , residual share s4 = 0.260204
             check 0.784 x (0.4898, 0.1594, 0.0651, 0.0255, 0.2602) = (0.384, 0.125, 0.051, 0.020, 0.204) ✓

Cumulative residual shares: cases s = (0.686695, 0.452789, 0.357295, 0.317595);
deaths s = (0.510204, 0.350765, 0.285714, 0.260204).

Note that the case `c1` fell (0.3319 → 0.3133) even though the pipeline cleared: with a two-day-short anchor the
`+1` window under convention A covers delays of 5–11 days rather than 6–12, i.e. an *earlier* slice of the CDF, so
proportionally less of the cohort can arrive in the first catch-up week.

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.450, 0.250, 0.058, 0.022) , s = (0.550, 0.300, 0.242, 0.220)
           SLOW : c = (0.195, 0.200, 0.135, 0.070) , s = (0.805, 0.605, 0.470, 0.400)
    deaths FAST : c = (0.620, 0.150, 0.040, 0.018) , s = (0.380, 0.230, 0.190, 0.172)
           SLOW : c = (0.350, 0.150, 0.100, 0.058) , s = (0.650, 0.500, 0.400, 0.342)

The case FAST corner is set just below last round's extreme in absolute terms but at the same ratio to a lower
median, on: **zero unverified alerts and zero uninvestigated suspects on five of five days**; the
**pending-confirmation queue at 0.0%**, the lowest of the series; the day's laboratory positives equalling the day's
confirmations **5 of 5**; **Ituri's 15 laboratories with nothing left in process on 20 November**; **testing volume
+17.1% with end-of-week positivity at 5.7–6.2%**; **point-of-entry completeness 90–98% in the two epicentre
provinces**; and **WHO ESR 27 reproducing the series at 15 November**. The case SLOW corner is still real because of
the peripheral gaps (South Kivu 56%, Haut-Uélé 71%, Sud-Ubangi's **three-day cumulative**, Nord-Ubangi "not
applicable", one province's all-zero alert table on 20 November), Bas-Uélé's sample non-conformity, and the fact that
only five of seven cohort days are observed with six of eight provinces transmitting.

The death corners are held close to last round's: the SLOW corner stays extreme on **Ituri's 11/10/8 swab days
against 88/74/87 alerts and its 22 failures (23%) on 20 November**, the **21/19/22/19-a-day postponement stock in
North Kivu**, the **three unsecured and two neither-secured-nor-swabbed bodies of 20 November**, the **positive body
seized at Musienene**, **Bas-Uélé's zero of six completed burial requests**, the **unswabbed interceptions at
Apinaka and in North Kivu on 19 November**, and the **Ituri 493-death allocation block, static for 35 days**. The
FAST corner is supported by North Kivu's recovery (53/75/59 swabs on three days), WHO's **90.4% weekly completion
with refusals down 151 → 52**, and Tshopo's completion nearly doubling.

Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.185, 0.462], `c2` to
[0.188, 0.330], `c3` to [0.054, 0.165], `c4` to [0.019, 0.078], `s1`…`s4` to [0.538, 0.812], [0.292, 0.618],
[0.234, 0.482], [0.214, 0.412]; death `c1` to [0.342, 0.634], `c2` to [0.112, 0.225], `c3` to [0.036, 0.112], `c4` to
[0.016, 0.058], `s1`…`s4` to [0.368, 0.662], [0.222, 0.512], [0.182, 0.410], [0.166, 0.352].

**Level ranges.** Cases `U` 90% CI **[0.872, 0.966]** (width 0.094, narrower than last round's 0.102 because the
two-day-short anchor mechanically compresses the upside); deaths `U` 90% CI **[0.668, 0.880]** (width 0.212, close to
last round's 0.218):

    pure-A / pure-B corners : cases  1 - 0.74 x 0.0604286 = 0.955  and  1 - 0.74 x 0.1385714 = 0.897
                              deaths 1 - 0.85 x 0.1880000 = 0.840  and  1 - 0.85 x 0.3537143 = 0.699
    cases  : pi in [0.67, 0.81] and blended horizon-0 completeness C0 in [0.060, 0.125]
             (C0 = 0.125 corresponds to an onset->report median of ~7.0 d, C0 = 0.060 to ~11.8 d)
             fast/complete corner : 1 - 0.81 x 0.125 = 0.899 ; slow corner : 1 - 0.67 x 0.060 = 0.960
             widened to [0.872, 0.966] to contain the pure-B convention corner (0.897) with room below and to
             stretch the lower tail towards the notification-date reading
    deaths : pi in [0.77, 0.92] and C0 in [0.175, 0.345] (death median 4.17 +/- ~1.4 d)
             corners : 1 - 0.92 x 0.345 = 0.683 and 1 - 0.77 x 0.175 = 0.865
             widened to [0.668, 0.880] for the 56-point contradiction between Ituri's daily swab coverage (38.6%)
             and WHO's weekly completion for the same province (94.6%), the 493-death allocation block, the
             unreliable national isolation column, and the growth-weighting sensitivity of SS4.1

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence and because two of the seven cohort days have had no reporting
opportunity at all on any convention. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)`, this is done directly on the
log-ratios:

    L(U_cases)  : down ln(0.932/0.872) = ln(1.068807) = 0.066543 ;  up ln(0.966/0.932) = ln(1.036481) = 0.035832
    L(U_deaths) : down ln(0.784/0.668) = ln(1.173653) = 0.160121 ;  up ln(0.880/0.784) = ln(1.122449) = 0.115513

    lo90 = median x exp(-sqrt(L_U,down^2 + L_x,down^2))   hi90 = median x exp(+sqrt(L_U,up^2 + L_x,up^2))

Worked example, **case `late_+1`**: median 0.292.

    L_c,down = ln(0.313305/0.185) = ln(1.693541) = 0.526822
    L_c,up   = ln(0.462/0.313305) = ln(1.474596) = 0.388385
    L_down   = sqrt(0.066543^2 + 0.526822^2) = sqrt(0.004428 + 0.277541) = sqrt(0.281969) = 0.531008
    L_up     = sqrt(0.035832^2 + 0.388385^2) = sqrt(0.001284 + 0.150843) = sqrt(0.152127) = 0.390034
    lo90 = 0.292 x e^(-0.531008) = 0.292 x 0.588020 = **0.172**
    hi90 = 0.292 x e^(+0.390034) = 0.292 x 1.477031 = **0.431**

Worked example, **death `still_+4`**: median 0.204.

    L_s,down = ln(0.260204/0.166) = ln(1.567494) = 0.449478 ; L_s,up = ln(0.352/0.260204) = ln(1.352733) = 0.302127
    L_down   = sqrt(0.160121^2 + 0.449478^2) = sqrt(0.025639 + 0.202031) = sqrt(0.227670) = 0.477147
    L_up     = sqrt(0.115513^2 + 0.302127^2) = sqrt(0.013343 + 0.091281) = sqrt(0.104624) = 0.323456
    lo90 = 0.204 x e^(-0.477147) = 0.204 x 0.620551 = **0.127**
    hi90 = 0.204 x e^(+0.323456) = 0.204 x 1.381995 = **0.282**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.872 | 0.932 | 0.966 |
| cases | late +1 / +2 / +3 / +4 | 0.172 / 0.173 / 0.050 / 0.018 | 0.292 / 0.218 / 0.089 / 0.037 | 0.431 / 0.308 / 0.154 / 0.073 |
| cases | still +1 / +2 / +3 / +4 | 0.497 / 0.271 / 0.217 / 0.198 | 0.640 / 0.422 / 0.333 / 0.296 | 0.760 / 0.577 / 0.450 / 0.385 |
| deaths | unreported_this_week | 0.668 | 0.784 | 0.880 |
| deaths | late +1 / +2 / +3 / +4 | 0.259 / 0.085 / 0.028 / 0.012 | 0.384 / 0.125 / 0.051 / 0.020 | 0.509 / 0.180 / 0.089 / 0.046 |
| deaths | still +1 / +2 / +3 / +4 | 0.278 / 0.169 / 0.139 / 0.127 | 0.400 / 0.275 / 0.224 / 0.204 | 0.532 / 0.408 / 0.327 / 0.282 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median - w_X x (median - lo90)      hi_X = median + w_X x (hi90 - median)

e.g. case `unreported_this_week`: median − lo90 = 0.060, hi90 − median = 0.034, so
lo50 = 0.932 − 0.4100 × 0.060 = 0.907 and hi50 = 0.932 + 0.4100 × 0.034 = 0.946; every other CSV cell is the same two
multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and approximately
for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the non-increasing-in-k and
`≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile levels (§7). Because each column
is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k (and likewise on the high side),
monotonicity in k at the two endpoints implies it at every intermediate level.

**What changed relative to last round's intervals.** The case headline moves from [0.852, 0.954] around 0.916 to
[0.872, 0.966] around 0.932 — the shift and the narrowing are both the two-day-short anchor. The death headline moves
from [0.618, 0.836] around 0.741 to [0.668, 0.880] around 0.784, at a very similar width. The case `+1` bar widens
slightly at the top ([0.175, 0.442] → [0.172, 0.431] around a lower median) and the case `+2` bar rises sharply
(median 0.198 → 0.218), because under a two-day-short anchor more of the cohort's catch-up necessarily lands in the
second week.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.784) than for cases (0.932) because for ~63.6% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.59-day laboratory leg) and for the other ~36.4%
the death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is
symptom onset, ~8.8 days before it reaches the national count. But *relative to what is still missing*, death
attribution drags longer: once the permanent floor is removed, **0.054 of the 0.204 death residual (26%)** is live
pipeline against **0.036 of the 0.296 case residual (12%)**, and the death CDF reaches only 0.945 at 34 days against
0.966 for cases. The forcing evidence this round is Ituri's three consecutive days of 11, 10 and 8 swabs against 88,
74 and 87 alerts; the 22 failures (23%) of 20 November; the postponement and unsecured-body stock in North Kivu; the
bodies intercepted and not swabbed at Apinaka and in North Kivu; the **493-death Ituri allocation block, static for
35 days**; and a mortality picture still resting on a 79.1%-complete onset curve from 3 August.

---

## 5. Implied late counts (context only — NOT a count forecast)

Saturday 21 and Sunday 22 November are unobserved, so the week's *report* total must be projected on two ratios
rather than one. Both are recalibrated on the four most recent complete weeks.

    Saturday ratio (Sat count / that week's Mon-Fri mean), cases :
        14 Nov 60 / 65.20 = 0.920 ; 7 Nov 42 / 69.20 = 0.607 ; 31 Oct 53 / 70.80 = 0.749 ;
        24 Oct 88 / 64.80 = 1.358  => four-reading mean 0.909, last two 0.764  => take **0.86**
    Sunday ratio (Sun count / that week's Mon-Fri mean), cases :
        15 Nov 56 / 65.20 = 0.859 ; 8 Nov 70 / 69.20 = 1.012 ; 1 Nov 65 / 70.80 = 0.918 ;
        25 Oct 96 / 64.80 = 1.481  => mean 1.068, last two 0.936  => take **0.93**
    week 47 Mon-Fri mean = 330/5 = 66.00  => Sat 21 ~ 57, Sun 22 ~ 61  => week ~ **448 cases**

    deaths : Saturday 36/35.60 = 1.011 ; 21/35.20 = 0.597 ; 45/34.20 = 1.316 ; 38/40.20 = 0.945
             => mean 0.967, last two 0.804  => take **0.90**
             Sunday   25/35.60 = 0.702 ; 31/35.20 = 0.881 ; 23/34.20 = 0.673 ; 46/40.20 = 1.144
             => mean 0.850, last two 0.792  => take **0.82**
    week 47 Mon-Fri mean = 182/5 = 36.40  => Sat ~ 33, Sun ~ 30  => week ~ **245 deaths**

**Cases.** Weekly absolute delay PMF `q = (0.0678, 0.2919, 0.2181, 0.0889, 0.0369, ≈0.0364 beyond)`; `Σ q = 0.740 = π`
✓. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series.

    g = 1.012270 (INSP Mon-Fri): g^-k = 1, 0.987879, 0.975909, 0.964086, 0.952410, 0.940877
        S q_k g^-k = 0.0678 + 0.288361 + 0.212846 + 0.085707 + 0.035144 + 0.034248 = 0.724106
        => N_cases ~ 448 / 0.724106 = 619
    g = 0.976996 (WHO ESR 27 21-day equivalent):
        g^-k = 1, 1.023541, 1.047636, 1.072299, 1.097542, 1.123379
        S q_k g^-k = 0.0678 + 0.298772 + 0.228489 + 0.095327 + 0.040499 + 0.040891 = 0.771778
        => N_cases ~ 448 / 0.771778 = 581
    geometric-mean g = sqrt(1.012270 x 0.976996) = 0.994477 : S = 0.747388 => N_cases ~ 448 / 0.747388 = 599

    => central **N_cases(16 - 22 Nov) ~ 600**, plausible range **580-620**.

| DRC cases | fraction | ≈ count (N ≈ 600) |
|---|---|---|
| in this week's report | 0.068 | ~41 |
| late at +1 (w/e 29 Nov) | 0.292 | ~175 |
| late at +2 (w/e 6 Dec) | 0.218 | ~131 |
| late at +3 (w/e 13 Dec) | 0.089 | ~53 |
| late at +4 (w/e 20 Dec) | 0.037 | ~22 |
| **still missing after +4** | **0.296** | **~178** (~156 permanent + ~22 pipeline) |

Sum check: 41 + 175 + 131 + 53 + 22 + 178 = 600 ✓. Note the week's *report* carries ~448 confirmations while only
~41 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is
the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.2161, 0.3839, 0.1252, 0.0503, 0.0209, ≈0.0536 beyond)`; `Σ q = 0.850 = π` ✓. `Report_t ≈ 245`.

    g = 1.022472 (INSP Mon-Fri): g^-k = 1, 0.978022, 0.956527, 0.935506, 0.914948, 0.894843
        S q_k g^-k = 0.2161 + 0.375464 + 0.119757 + 0.047056 + 0.019122 + 0.047964 = 0.825463
        => N ~ 245 / 0.825463 = 297
    g = 0.984889 (series analogue on WHO's 21-day windows, SS3.1):
        g^-k = 1, 1.015346, 1.030928, 1.046749, 1.062814, 1.079126
        S q_k g^-k = 0.2161 + 0.389791 + 0.129072 + 0.052651 + 0.022213 + 0.057841 = 0.867668
        => N ~ 245 / 0.867668 = 282
    geometric-mean g = sqrt(1.022472 x 0.984889) = 1.003452 : S = 0.846100 => N ~ 245 / 0.846100 = 290
    Cross-check via the ascertainment-corrected CFR: 42.74% applied to a cohort roughly one week earlier
    (week 46 re-solved with this round's q and g_geo for cases: 442 / 0.747388 ~ 591) gives 0.4274 x 591 ~ 253.
    Take **N_deaths ~ 275 (range 250-300)** and treat the 253-vs-290 spread as real.

Then on-time ~59; late +1 ~106, +2 ~34, +3 ~14, +4 ~6 (~160 late in total); still missing after +4 ~56 (~41 permanent
+ ~15 pipeline). Sum check: 59 + 106 + 34 + 14 + 6 + 56 = 275 ✓. The fractions in the CSV do **not** depend on this
column.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-11-17, cohort week 46) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "Sunday 15 November is unobserved; the week-46 report is projected at **≈455 cases / 248 deaths** using Sunday ratios of 1.08 / 0.95" | **Actual Sunday 15 November: 56 cases and 25 deaths**; week ending 15 November = **442 cases and 239 deaths**, confirmed independently by **WHO ESR 27**. Projection errors **+2.9%** and **+3.8%**, against +0.9% / +0.9% the round before. Realised Sunday ratios **0.859** and **0.702** against the 1.08 / 0.95 assumed | the Sunday ratio is cut to **0.93 / 0.82** and a **Saturday ratio (0.86 / 0.90)** is introduced for the first time, because this round two week-end days must be projected rather than one (§5) |
| "Net revision over the cohort week = 0 on both metrics; the notification series is essentially never revised" | **Confirmed on the case side for a fourth consecutive week** and **externally quantified**: WHO states that "retrospectively added cases enter the cumulative totals only", with gaps of **+3 (weeks 44–46)** and **−11 (weeks 41–43)**, i.e. +0.22% / −0.75%. On the death side the cohort week carries the **first non-zero revision since week 43 (−2 on 16 November, 1.09%)** | the zero-revision finding is now quantified rather than merely asserted; it is cited in the case FAST corner and is why the case far tail is **not cut**. The −2 death revision is too small to move any dial and is recorded as a flag |
| "`π_cases` **cut 0.74 → 0.73** because the incremental CFR rose 4.67 points and the surviving-case share fell 0.492 → 0.446; 'if the CFR falls back the cut should be released'" | the CFR move **stopped**: incremental CFR +0.55 points on the matched Mon–Fri comparison, surviving-case share flat at **0.4424**; meanwhile the pending-confirmation queue reached **0.0%**, uninvestigated suspects **0**, unverified alerts **0**, testing volume **+17.1%** with end-of-week positivity at **5.7–6.2%** | `π_cases` **raised back to 0.74**, exactly on the condition last round set out. To keep the implied-CFR diagnostic from drifting to 43.25%, `π_deaths` was raised in step (below) |
| "`π_deaths` cut 0.85 → 0.84 on a swabbing collapse that **rests on two extreme North Kivu days (4 of 71 and 7 of 72)**; if those are partial enumerations, `π_deaths` should have stayed at 0.85" | **North Kivu recovered**: 53, 75 and 59 bodies swabbed on three of five cohort days, coverage against alerts **37.9% → 49.6%**, WHO's weekly completion **88.1%** with national refusals falling **151 → 52**. **Ituri collapsed instead** (52.7% → 38.6%), but it now carries only **35.9%** of the week's deaths against North Kivu's **58.2%**, so death-weighted coverage **rose 0.687 → 0.699** | `π_deaths` **restored to 0.85**, exactly on the condition last round set out; Ituri's eventual coverage cut **0.527 → 0.46**, North Kivu **held at 0.86** (not restored to 0.90), others **0.55 → 0.57**; the death far tail still cut **.947 → .945** for Ituri |
| "The Ituri 493-death allocation block is static at 16 October and 12 November — a tail risk, not a driver" | **still 493 on 20 November**, i.e. **35 days with zero clearance** | unchanged: retained as a tail risk feeding the death SLOW corner and the far-tail cut, not as a driver |
| "The alert pipeline is the cleanest it has been: verification 100% on three of five days, 25 unverified, 4 uninvestigated, queue 3.0% → 0.3%" | **it reached zero**: **100% verification on five of five days, 0 unverified, 0 uninvestigated, queue 0.0%** | the case FAST corner is held near its extreme; the far tail is still **not** raised, because only six of eight provinces transmitted on four of the five days and one province published an all-zero alert table on 20 November |
| "Lab/isolation leg 1.50 d on a reconciled stock of 1 087, with the raw CSV column unusable" | the column is now **reproduced to the unit by the narrative on 19 and 20 November (2 079, 2 036)** but still **cannot be reconciled with the provincial enumeration** (Ituri 415 + North Kivu 361 in centres = 776 against a national 2 079 on 19 November); the epicentre stock rose **+11.0%** | leg recomputed to **1.59 d** by scaling last round's 1 087 by the measured epicentre growth; the raw-column alternative (**2.48 d**) and the case-share-scaled alternative (**≈1.49 d**) are stated as uncertainty 4 |
| "Contact follow-up recovered to 82.59% but on a 7.3% lighter workload; detection share held at 0.23" | **81.91%, down 0.99 points**, on a **3.45% lighter** workload; North Kivu 70.7–80.1% every day; **Sud-Ubangi transmitted on one of five days** and **Bas-Uélé carries no contacts at all** | treated as mildly adverse; the contact-derived detection share is **held at 0.23** for a third round |
| "Watsa (Haut-Uélé) was newly affected, taking the count to 68 of 178 (38.2%)" | **no new health zone on any cohort day**; the count stayed at **68 of 178 (38.2%)** and 248 of 3 104 health areas (8.0%) all week | the geographic-expansion argument in the case SLOW corner is weakened slightly, which is part of why the case `c1` SLOW corner is not pushed lower |
| "The anchor is one day short of the week end; the 0.6 A / 0.4 B blend is worth +0.019 (cases) and +0.044 (deaths)" | **the anchor is now two days short** (series to Friday 20 November, week ending Sunday 22 November) | the blend weights are **deliberately unchanged**; the convention premium grows to **+0.035 (cases)** and **+0.085 (deaths)**, and the like-for-like B column is reported prominently (0.897 → 0.897 for cases, 0.697 → 0.699 for deaths) |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes counts
by *notification* date, never by occurrence date, and — as WHO now states explicitly — retrospective additions enter
only the cumulative totals, so the occurrence-week cohort's fill-in is not visible in the repo at any lag. Everything
scoreable above is a test of the *inputs* to the estimate (revision behaviour, testing direction, queue size, swab
coverage and carry-over, the allocation block, the suspect-share convention, the external cross-check, the week-end
ratios), not of the estimate itself. That is uncertainty 1 and it dominates all the others.

### 6.1 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is essentially not
   revised (§3.2) and is now externally confirmed unrevised at three consecutive WHO reports and quantified at
   ±0.75% of a three-week block. If the cohort were defined by notification/detection date — what INSP actually
   tabulates day to day — horizon-0 truncation would collapse to the aggregation leg alone (≈0.10–0.16 for both
   metrics). The lower 90% tails are deliberately stretched towards that reading (cases lo90 0.872, deaths lo90
   0.668) but not all the way.
2. **The two-day anchor gap is a data-vintage artefact and it dominates the round-on-round move.** The headline rose
   0.916 → 0.932 (cases) and 0.741 → 0.784 (deaths) almost entirely because Saturday 21 and Sunday 22 November are
   absent from the refresh, not because anything epidemiological changed: the like-for-like week-end readings are
   0.897 → 0.897 and 0.697 → 0.699. If the pipeline's convention is the literal week-end one, the pure-B figures are
   the right comparison; if it is the anchor-limited one, pure-A (0.955 and 0.840) is. The blend is the honest
   middle and the blend weights were deliberately **not** retuned.
3. **Ituri's swab collapse is the round's biggest judgment call, and two sources contradict each other by 56
   points.** INSP's daily lines give Ituri 11, 10 and 8 bodies swabbed on 18, 19 and 20 November against 88, 74 and
   87 alerts (five-day coverage 38.61%); WHO's week-46 weekly table gives Ituri completing **679 of 718 burial
   requests (94.6%)**. Completion is not swab coverage, but the gap is large enough that Ituri's eventual coverage
   could plausibly be anywhere between 0.39 and 0.60. The chosen 0.46 is the midpoint of this week's and last week's
   measurements; at 0.53 the death-weighted coverage would be ~0.72, `π_deaths` would arguably be 0.86 and the death
   headline ~0.775; at 0.39 it would be ~0.67 and the headline ~0.792.
4. **The national isolation column still cannot be used raw, and the laboratory leg depends on it.** The CSV values
   (1 743, 1 743, 1 722, 2 079, 2 036) are now reproduced to the unit by the narrative on two days but cannot be
   reconciled with the provincial enumeration on any day; the 16–17 November repeat of 1 743 looks like a
   carry-forward; and Ituri's published 20 November split (372 confirmed / 239 suspected) contradicts its own
   occupancy percentages and was transposed for §3.4. The leg was computed by scaling (1.59 d); the raw-column
   alternative gives **2.48 d** (case median ≈9.5 d, case headline ≈0.936) and the case-share-scaled alternative
   **≈1.49 d** (case median ≈8.7 d). This is worth about ±0.004 on the case headline.
5. **The implied true CFR of 42.74% is ~0.7 points above the historical band** (40.8–42.0%) and has drifted 0.21
   points because the cumulative CFR itself rose 48.945% → 49.098%. Raising `π_cases` alone would have put it at
   43.25%; both `π` were raised together to hold the ratio. It remains a standing warning that `π_deaths / π_cases`
   may be too close to 1 — i.e. that non-fatal ascertainment is worse than modelled. **The `+4` residual is the
   bridge to the separately estimated permanent undercount and should be reconciled against it, not read as an
   independent estimate of it.**
6. **The zero alert queue is measured on six of eight provinces.** Verification and investigation were 100% on all
   five observed days, but only six of the eight affected provinces transmitted alert data on four of them, one
   province published **all alert indicators as zero on 20 November** with ten of its 14 control points reporting,
   and Sud-Ubangi's point-of-entry figures for 15–16 November were published as a **three-day cumulative**. A zero
   queue among the reporting provinces is not a zero queue nationally, which is why the case far tail was not raised
   and the SLOW corner was not softened further.
7. **Source-level discrepancies inside the cohort week.** The 16 November death count differs by 2 between the
   narrative and the cumulative; WHO's week-46 positives (444) exceed the series' confirmations (442); WHO's 21-day
   counts differ from the cumulative differences by +3 and −11 (explained, but still a difference); Ituri's
   20 November isolation split contradicts its own occupancy percentages; and the isolation column repeats 1 743 on
   two consecutive days. Each is small, but together they show the reporting chain feeding this cohort week was
   imperfect in its *pillar* data even though its *case counts* were clean.
8. **North Kivu's recovery and Ituri's collapse may both be reporting artefacts of the same kind.** Both provinces
   produced two or three days of implausibly low swab counts inside a week of otherwise normal ones (North Kivu 5
   and 2; Ituri 11, 10 and 8). If these are partial enumerations rather than real failures in both provinces, the
   death-weighted coverage is nearer 0.78 than 0.699, `π_deaths` should be ~0.87 and the death headline ~0.768 with a
   lighter `+3`/`+4` profile. The repo does not let the two readings be separated.
9. **Named security, labour and acceptance disruptions affected the cohort week and have no stated resolution.** A
   strike at Tchomia (Ituri) on four of the cohort days; burial-team shortages at Damas, Mambasa and Gety; IPC input
   stock-outs at Mandima, Nyankunde and Mambasa; security blockages west of Kalunguta and on the Mabalako–Aloya axis;
   a positive body seized from the burial team at Musienene; the Butuhe control point closed for almost eight weeks;
   Bas-Uélé holding no diesel at all on 20 November. Such disruptions produce multi-week drags rather than one-week
   dips.
10. **Signals the permitted evidence does not let me assess.** There is no line-list with paired onset and report
    dates for the cohort week — the only onset-curve completeness figure in the repo is the 3 August reading
    (3 066 of 3 874 = 79.1%), now sixteen weeks stale, and the one new line-list datum (the DHIS2 health-worker
    extract of 17 November) uses a different case definition from the published national figure and so cannot be
    turned into a delay measurement. There is no published aggregate turnaround time, and none was sought. There is
    no way to observe an occurrence-week cohort filling in, because INSP does not revise by occurrence date. There is
    no alert-cascade, laboratory, contact, isolation or burial enumeration for 21 or 22 November; no isolation split
    for Ituri on 16–19 November or for North Kivu on 17–18 November; and the repo does not publish how many
    postponed or unsecured bodies are ultimately swabbed. Whether the Ituri 493-block will ever be allocated is
    unknown.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4; the only ties are in the death `late_+4` row, where
  lo20 = lo10 = 0.019 and lo50 = lo40 = 0.017 after rounding — ties satisfy the `≤` ordering).
- **Cases:** Σ late = 0.292 + 0.218 + 0.089 + 0.037 = 0.636; 0.932 − 0.636 = 0.296 = `still_+4` ✓.
  `still` = 0.640 / 0.422 / 0.333 / 0.296 = 0.932 − cumulative late (0.292 / 0.510 / 0.599 / 0.636) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.384 + 0.125 + 0.051 + 0.020 = 0.580; 0.784 − 0.580 = 0.204 = `still_+4` ✓.
  `still` = 0.400 / 0.275 / 0.224 / 0.204 = 0.784 − cumulative late (0.384 / 0.509 / 0.560 / 0.580) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.760 against cases
  `unreported_this_week` hi90 0.966 ✓ and lo90 0.497 against 0.872 ✓; deaths `still_+1` hi90 0.532 against 0.880 ✓
  and lo90 0.278 against 0.668 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4).
- Horizon week-endings 2026-11-29 / 12-06 / 12-13 / 12-20 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays, and
  the first four Sundays strictly after `forecast_date` 2026-11-24 ✓); `horizon_week_ending` for horizon 0 is
  `current_week_ending` 2026-11-22 ✓.
- `anchor_date` 2026-11-20 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**11 762 / 5 775**, SitRep N°190) ✓; `current_week_ending` 2026-11-22 is the latest
  Sunday on or before `forecast_date` 2026-11-24 ✓, and the week extends two days past the anchor ✓.
- No existing file was overwritten: `forecasts/future_underreporting/2026-11-24.csv` and
  `reasoning/2026-11-24_future-underreporting.md` are new; the 2026-11-17 and earlier rounds are untouched.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced
  delay distribution was used; no laboratory, sampling, diagnostic, clinical, infection-prevention, dosing,
  vaccination or other operational-protocol material was used or reproduced — only population-level surveillance
  aggregates (counts, coverage rates, verification, investigation and transfer percentages, sample volumes and
  positivity, isolation, bed, burial-alert, burial, postponement and swab-failure stocks, contact-follow-up
  denominators and rates, and point-of-entry reporting completeness).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
