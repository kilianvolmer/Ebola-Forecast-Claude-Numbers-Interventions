# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-10-06** · information cutoff **2026-10-06T06:00Z** · `anchor_date` **2026-10-02** ·
`current_week_ending` **2026-10-04** (epi week 40, Mon 28 Sep → Sun 4 Oct)
Companion CSV: `forecasts/future_underreporting/2026-10-06.csv` (**18 rows = DRC × 2 metrics × 9 quantities**,
full 19-column quantile header).

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **28 September → 4 October 2026** *and will eventually be reported
as confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of
the four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the
permanent-undercount estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are
excluded from the denominator and are estimated separately (the underreporting task).
`still_unreported_fraction` at `+4` is the bridge to that separate estimate.

**Prior.** `reasoning/2026-09-29_future-underreporting.md` and `forecasts/future_underreporting/2026-09-29.csv`
(cohort week 39, 21–27 Sep), treated as the mounted previous forecast, explicitly scored in §6.0 and revised, not
copied. There is no `prior_forecasts/` mount this run.

**Five headline changes this round.**

1. **The anchor is two days short of the week-end, not one.** The series ends at **2026-10-02** (Friday); Saturday
   3 October and Sunday 4 October have had no reporting opportunity at all. Every previous round of this series had a
   one-day shortfall. On the same 0.6 A / 0.4 B publication blend this mechanically raises the headline. **On the
   like-for-like week-end convention (B) the case headline is 0.895 against 0.898 last round and the death headline
   0.694 against 0.696 — essentially flat.** The blended move (cases 0.917 → 0.931, deaths 0.741 → 0.780) is almost
   entirely the extra missing day (§4.2, §4.3).
2. **Notifications reversed and rose sharply.** Week 39 closed at **383 cases / 192 deaths** (−19.4% / −13.5% on
   week 38). The five observed days of week 40 carry **326 cases / 156 deaths**, projecting to **≈455 / ≈225**, i.e.
   **+18.8% / +17.2%** week on week; on matched Mon–Fri windows the rise is **+27.3% / +30.0%** (§3.1).
3. **The testing signal reversed sign again.** Matched Mon–Fri: sample volume **417.0 → 391.4 per day (−6.1%)** while
   positivity rose **12.28% → 16.66% (+4.38 points)** and positives per day rose 27.3% (§3.3). Rising yield on falling
   volume is the signature of ascertainment *not keeping pace*. Last round the same arithmetic ran the other way and
   `π_cases` was restored to 0.74; it is cut to **0.73**, a single point rather than two, precisely because the signal
   has now flipped in three consecutive weeks and should not be chased.
4. **Alert verification collapsed for one day and recovered within two.** On **30 September 2,688 alerts were raised
   and only 1,556 (57.9%) verified — the lowest share of the series — leaving 1,132 unverified**; on 1 and 2 October
   verification was 99.6% and 99.9% (`context_summary.json` line 30364). The week's unverified stock is **1,224**
   against 243 in the matched window of week 39, sizing the implied pending-confirmation pipeline at
   **≈35 = 10.7% of the week's confirmations** (was ≈2%). This is why the `+1` and `+2` bars are **widened** again
   after last round's narrowing.
5. **The Ituri death-allocation block reappeared, and it grew.** Dark since 8 September (408), it is published again
   for **2 October at 493 confirmed treatment-centre deaths still to be allocated by health zone**
   (`spread_summary.json` line 1906) — **+85 in 24 days with zero clearance**. Last round held the death far tail
   heavy on exactly that assumption; the assumption was right, so the tail is held at F(34) = .958.

Offsetting these: validated suspects rose 17.7% with investigation at ~99% (100% on three of five cohort days) and
transfers up 23.7%; the death-weighted post-mortem swab coverage improved **0.768 → 0.793**; no new health zone
(63 of 167); and retrospective revision is **zero for the eleventh consecutive week**.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation, rows to **2026-10-02**. Cohort rows 2026-09-27 … 2026-10-02 used throughout §2–§3; weekly Sunday values back to 2026-07-26 for §3.1 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series (`INRB-UMIE/BDBV2026-Data`) `latest_date = 2026-10-02`, `latest_value` **8442** / **4080** / **2213** / **846**, `downloaded_this_run: true`, `used_local_cache: false` on all seven files (last round both were the other way). `insp_fallback` labelled `date 2026-10-01`, `report_number "141"`, post `https://insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`, pdf `SitRep_MVEBDB_141_02_10_2026.pdf`, **`values: {}` empty although `grid_indicators_found` lists cases and deaths** (§2e). `insp_parser_preferred_overrides` still fix 2026-08-08 and 2026-08-25 |
| `data/processed/outdated_INSP_reports.csv` | **now five rows — a new one dated `2026-10-05T00:19:47Z`: `2026-10-01_INSP_report.pdf` (report 140) superseded by `2026-10-01_n141_INSP_report.pdf`**. Second supersession of a *recent* report in two weeks (after N°131 on 26 September) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 953): `last_confirmed_case_date "2026-10-02"`, `status "active"`, day-by-day narrative for SitReps **N°136 → N°141** (27 Sep → 2 Oct). Ituri province record line 1906 (cumulatives 27 Sep → 2 Oct and the **493 unallocated deaths**), North Kivu line 5840, health-zone records (Mongbwalu 2619, Rwampara 3347, Bunia 4095, Butembo 6428, Katwa 7066, Beni 10654, Komanda 11541, Nia-Nia 14253). A grep for `external situation report 2[0-9]` across `data/` returns **nothing** |
| `data/context-summaries/context_summary.json` | line 4522 (revisions / harmonisation / internal inconsistencies, incl. the Ituri allocation chain to 8 Sep, onset-curve completeness 3 066/3 874 = 79.1%, WHO's standing caution on reporting delays and retrospective reconciliation); 16459 (point-of-entry traffic and screening 30 Sep – 2 Oct); 16776 (Ituri case-management, 2 Oct); 17763 (North Kivu IPC rings / decontamination / **43 of 45 burial alerts swabbed on 30 Sep**, IPC reporting promptness 37–75%); 18142 (**death-based ascertainment: 122/425, 128/514, 115/405 of validated suspects were deaths on 30 Sep, 1 Oct, 2 Oct**); 18781 (provincial case fatality); 19557 (community refusals 1–2 Oct); 24223 (**onset→death median 8 days**); **30364 (alert-flow volatility; the 30 September verification collapse and its two-day recovery)**; 32825 (**new national data-quality record starting 2026-09-27: indicators intermittently omitted from N°136, N°140, N°141**) |
| `data/npi-summaries/npi_summary.json` | line 823 (**alert cascade 27 Sep – 2 Oct**: alerts / verified / validated / investigated / transferred); 1835 (contact follow-up 26 Sep – 2 Oct with denominators); 2693 (**Ituri burial alerts / burials / swabs 27 Sep – 2 Oct**); 3501 (**national laboratory enumeration to 2 Oct with per-province samples and positives**); 5720 (**patients in isolation with provincial split, 28 Sep – 2 Oct**); 8615 (ring opening, North Kivu); 13846 (**North Kivu burial pillar 27 Sep – 2 Oct**); 14315, 15346, 22060 (facility follow-up, community engagement, PSEAH — context only) |
| `data/pharma-summaries/pharma_summary.json` | not required this round: the CSV isolation column is clean for every cohort day and reconciles with the provincial splits in `npi_summary.json` line 5720 (§3.4) |

**No WHO weekly covers the cohort.** The newest is **external situation report 19, data as of 20 September 2026**;
greps for "external situation report 2x", "situation report 20", "data as of 27 September 2026" and
"data as of 4 October" across `data/` return nothing. So weeks 39 **and** 40 now rest on INSP dailies alone, and the
independent weekly cross-check that validated the last three rounds is **not available this round** — carried as
uncertainty 5. **INSP is treated as authoritative throughout.**

---

## 2. Frame

**a) Calendar.** 2026-09-27 was established as a Sunday in the previous rounds (day-of-year arithmetic, cross-checked
against the Uganda dashboard string "Tuesday, 28 July 2026"). Hence **2026-10-04 is a Sunday** and 2026-10-06 a
Tuesday. `current_week_ending` = the latest Sunday on or before `forecast_date` = **2026-10-04**. ISO week 40 of 2026
runs Mon **2026-09-28** → Sun **2026-10-04**; that is the cohort. The pipeline contract's "first four Sundays strictly
after 2026-10-06 are 2026-10-11, 10-18, 10-25, 11-01" matches `current_week_ending + 7k` exactly
(4 Oct + 7 = 11 Oct ✓; +14 = 18 Oct ✓; +21 = 25 Oct ✓; +28 = 32 Oct − 31 = **1 Nov** ✓).

**b) Anchor — two days short this time.** The processed CSV ends at **2026-10-02** (SitRep N°141) and the DRC
record's `last_confirmed_case_date` is `"2026-10-02"`. Reports for 3 and 4 October are not in the repo. So
`anchor_date = 2026-10-02 = current_week_ending − 2 d`: **five of the seven cohort days have had a reporting
opportunity**, against six in each of the last four rounds. `anchor` = **8,442 cumulative confirmed cases** and
**4,080 cumulative confirmed deaths**. Effective publication gap anchor → `forecast_date` = **4 days** (was 3).
This is the single most important framing change of the round and is isolated explicitly in §4.2/§4.3.

**c) Reconstructed daily series for the cohort week** (SitReps N°136–N°141 via `spread_summary.json` line 953, every
value cross-checked against the CSV):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE | isolation |
|---|---|---|---|---|---|---|---|
| Sun 27 Sep | N°136 | 8 116 ✓CSV | 49 (Ituri 27, NK 18, HU 4) | 3 924 ✓CSV | 23 | 18 + 5 | 817 ✓CSV |
| **Mon 28 Sep** | N°137 | **8 171** ✓CSV | **55** (Ituri 36, NK 12, HU 5, Tshopo 2) | **3 954** ✓CSV | **30** | 17 + 13 | 759 ✓CSV |
| **Tue 29 Sep** | N°138 | **8 224** ✓CSV | **53** (Ituri 32, NK 17, HU 4) | **3 982** ✓CSV | **28** | 22 + 6 | 851 ✓CSV |
| **Wed 30 Sep** | N°139 | **8 300** ✓CSV | **76** (Ituri 43, NK 31, HU 2) | **4 018** ✓CSV | **36** | 28 + 8 | 842 ✓CSV |
| **Thu 1 Oct** | N°140 | **8 376** ✓CSV | **76** (Ituri 49, NK 23, HU 3, Tshopo 1) | **4 042** ✓CSV | **24** | 19 + 5 | 869 ✓CSV |
| **Fri 2 Oct** | N°141 | **8 442** ✓CSV | **66** (NK 33, Ituri 28, HU 3, Tshopo 2) | **4 080** ✓CSV | **38** | 22 + 16 | 846 ✓CSV |
| Sat 3 Oct | *(not held)* | — | — | — | — | — | — |
| Sun 4 Oct | *(not held)* | — | — | — | — | — | — |

Province sums per day: 36+12+5+2 = 55 ✓; 32+17+4 = 53 ✓; 43+31+2 = 76 ✓; 49+23+3+1 = 76 ✓; 33+28+3+2 = 66 ✓.
Death splits per day: 17+13 = 30 ✓; 22+6 = 28 ✓; 28+8 = 36 ✓; 19+5 = 24 ✓; 22+16 = 38 ✓.

Five-day cohort totals: cases 8 442 − 8 116 = **326** (= 55+53+76+76+66 ✓); deaths 4 080 − 3 924 = **156**
(= 30+28+36+24+38 ✓).

Provincial cross-check over 28 Sep – 2 Oct, using the province records:
**Ituri** 6 182 → 6 370 = **+188** cases (36+32+43+49+28 = 188 ✓) and 2 848 → 2 933 = **+85** deaths
(20+17+17+16+15 = 85 ✓);
**North Kivu** 1 541 → 1 657 = **+116** cases (12+17+31+23+33 = 116 ✓) and 914 → 979 = **+65** deaths;
**others** 326 − 188 − 116 = **22** cases (7+4+2+4+5 = 22 ✓) and 156 − 85 − 65 = **6** deaths.
Ituri still holds 28 of its 36 health zones (77.8%) and North Kivu 16 of 34 (47.1%); nationally **63 of 167 affected
health zones (37.7%) in seven provinces — unchanged all week**, i.e. no new health zone entered.

**d) Country scope — DRC only, as specified.** Uganda remains `status "ended"`; France and Germany remain imported /
medevac-only. None enters this CSV; cross-border risk is the spillover forecast's business.

**e) Repo-series integrity — two defects repaired, two new ones found, none touching the cohort's cases or deaths.**

*Repaired since last round (both were flagged in `reasoning/2026-09-29_…`):*
(i) the isolation column for **23–25 September** no longer carries laboratory sample counts (453 / 446 / 474); it now
reads **893 / 848 / 828**, exactly the narrative stocks the last round had to substitute by hand, and 26 September is
filled at 773; (ii) **row 2026-09-16 has its deaths value back (3605)**.

*New this round:*
(iii) the `insp_fallback` block carries **`"values": {}`** for `date "2026-10-01"` while `grid_indicators_found`
lists `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` — a parser that found the grid
but returned nothing; and its date label is **off by one**, since `report_number "141"` is, in both
`spread_summary.json` line 953 and `context_summary.json` line 32825, the report for the **2 October** data day
(the PDF is `SitRep_MVEBDB_141_02_10_2026.pdf`). The CSV itself is right: 2026-10-01 = 8376/4042 = N°140's figures and
2026-10-02 = 8442/4080 = N°141's. Nothing moves; it is a labelling defect.
(iv) `outdated_INSP_reports.csv` records **SitRep N°140 (1 October) being superseded on 5 October by N°141** — the
second republication of a recent report in two weeks. Because N°141 is in fact the *next day's* report, this looks
like a file-naming collision rather than a data revision, but it is carried as uncertainty 9.
Legacy defects unchanged (2026-08-05 blank, suspect columns ending 2026-08-04 / 2026-07-11, the mislabelled
`national_suspected_cases_in_isolation` column).

Separately, `context_summary.json` line 32825 records that **the count of active health zones was omitted from N°136
and N°140** (Africa CDC carries forward the 56 of N°138) and **the cumulative infected-health-worker count was
omitted from N°141** — intermittent indicator omission in the source reports themselves.

**f) Horizons.** `+1` **2026-10-11**, `+2` **2026-10-18**, `+3` **2026-10-25**, `+4` **2026-11-01**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; all Sundays, identical to the contract's list).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments (cumulative differences at Sunday week-ends)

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
| 2026-09-27 | 8 116 | **383** (realised) | 3 924 | **192** (realised) |
| **2026-10-04 (cohort)** | 8 442 @ 2 Oct | **326 in 5 observed days ⇒ ≈ 455 projected** | 4 080 @ 2 Oct | **156 in 5 observed days ⇒ ≈ 225 projected** |

**Scoring last round's week-end projection.** It projected ≈ 380 cases and ≈ 198 deaths for w/e 27 Sep from 334 cases
and 169 deaths in six days; the realised week was **383 / 192**, errors of **−0.8%** and **+3.1%**. The measured
Sunday 27 September was **49 cases and 23 deaths** against the 46 / 29 projected. Running error record of the device:
−2.7%/−6.5%, +2.8%/+3.5%, −1.1%/−0.5%, −0.8%/+3.1% — roughly unbiased.

**Projecting the two unobserved days (Sat 3 Oct, Sun 4 Oct).** Two day-factors are now needed. Using the measured
Saturday- and Sunday-to-week-mean ratios of the completed weeks:

    Sundays (value / week-mean)
      23 Aug 70/80.43 = 0.8703 ; 30 Aug 59/73.71 = 0.8004 ; 6 Sep 82/83.71 = 0.9796 ;
      13 Sep 58/81.71 = 0.7098 ; 20 Sep 61/67.86 = 0.8989 ; 27 Sep 49/54.71 = 0.8956
      mean b_cases = 5.1546/6 = 0.8591
      deaths: 0.8809, 1.0112, 1.2934, 0.8627, 1.0407, 0.8386  ⇒ mean b_deaths = 5.9275/6 = 0.9879

    Saturdays (value / week-mean)
      29 Aug 96/73.71 = 1.3023 ; 5 Sep 82/83.71 = 0.9795 ; 12 Sep 87/81.71 = 1.0647 ;
      19 Sep 58/67.86 = 0.8547 ; 26 Sep 78/54.71 = 1.4256
      mean a_cases = 5.6268/5 = 1.1254
      deaths: 1.2704, 1.0398, 0.9366, 0.7252, 1.7863 ⇒ mean a_deaths = 5.7583/5 = 1.1517

    With M = week total / 7 and Sat + Sun = (a + b)·M :  7M = (5-day total) + (a+b)M
      cases  : M = 326 / (7 − 1.1254 − 0.8591) = 326 / 5.0155 = 65.00 ⇒ week ≈ 7 × 65.00 = 455
               (Sat ≈ 73, Sun ≈ 56; 73 + 56 = 129 = 455 − 326 ✓)
      deaths : M = 156 / (7 − 1.1517 − 0.9879) = 156 / 4.8604 = 32.10 ⇒ week ≈ 7 × 32.10 = 225
               (Sat ≈ 37, Sun ≈ 32; 37 + 32 = 69 = 225 − 156 ✓)

Central values carried forward: **≈ 455 cases, ≈ 225 deaths** (ranges ≈ 430–480 and ≈ 210–240).

Daily rates and ratios:

    w/e 27 Sep : 383 / 7 = 54.71 cases/day ; 192 / 7 = 27.43 deaths/day
    w/e  4 Oct : 326 / 5 = 65.20 cases/day ; 156 / 5 = 31.20 deaths/day
    week-on-week (projected/realised) : 455 / 383 = 1.1880 (cases) ; 225 / 192 = 1.1719 (deaths)
    like-for-like Mon–Fri windows    : 326 / 256 = 1.2734 (cases) ; 156 / 120 = 1.3000 (deaths)

**Notified cases rose 18.8–27.3% and notified deaths 17.2–30.0% week on week** after a 19% fall the week before.
Without a WHO weekly the only available slower-moving comparator is INSP's own 21-day arithmetic:

    cases  : weeks 38+39+40 = 475 + 383 + 455 = 1 313 ; weeks 35+36+37 = 516 + 586 + 572 = 1 674
             1 313 / 1 674 = 0.7843 ⇒ −21.6% over 21 days ⇒ weekly equivalent 0.7843^(1/3) = 0.9218
    deaths : 222 + 192 + 225 = 639 ; 270 + 276 + 284 = 830 ; 639 / 830 = 0.7699 ⇒ weekly 0.9165

The two readings (1.188 vs 0.922 for cases) again **bracket 1.0**, which is the standing justification for uniform
within-week occurrence weights (§4.1).

### 3.2 Measured retrospective (backfill) magnitudes — zero for the eleventh consecutive week

Cases, day by day (stated new vs cumulative difference):

    27 Sep  8116 − 8067 = 49 ; stated 49 ⇒ 0
    28 Sep  8171 − 8116 = 55 ; stated 55 ⇒ 0
    29 Sep  8224 − 8171 = 53 ; stated 53 ⇒ 0
    30 Sep  8300 − 8224 = 76 ; stated 76 ⇒ 0
     1 Oct  8376 − 8300 = 76 ; stated 76 ⇒ 0
     2 Oct  8442 − 8376 = 66 ; stated 66 ⇒ 0
    ---------------------------------------------------------
    Σ stated (28 Sep – 2 Oct) 326 = Σ cumulative 326 ; net retrospective 0 (0.00%)

Deaths, day by day (stated = community post-mortem + treatment-centre):

    27 Sep  3924 − 3901 = 23 ; stated 23 (18 +  5) ⇒ 0
    28 Sep  3954 − 3924 = 30 ; stated 30 (17 + 13) ⇒ 0
    29 Sep  3982 − 3954 = 28 ; stated 28 (22 +  6) ⇒ 0
    30 Sep  4018 − 3982 = 36 ; stated 36 (28 +  8) ⇒ 0
     1 Oct  4042 − 4018 = 24 ; stated 24 (19 +  5) ⇒ 0
     2 Oct  4080 − 4042 = 38 ; stated 38 (22 + 16) ⇒ 0
    ---------------------------------------------------------
    Σ stated (28 Sep – 2 Oct) 156 = Σ cumulative 156 ; net retrospective 0 (0.00%)

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0
→ 0 → **0**. **Eleven consecutive weeks with no case-side dump.** Death side: +15 (week 32) → +3 (w33) → 0 (w34–w40).

A third, independent identity holds on every cohort day: **the day's national laboratory positives equal the day's
national new confirmations** — 55, 53, 76, 76, 66 against stated 55, 53, 76, 76, 66 (and 49 = 49 on 27 September)
(`npi_summary.json` line 3501). The laboratory-to-report step therefore adds **no** measurable delay once a specimen
has been analysed; the binding constraint is upstream (§3.3).

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They
say nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives and never
revises; cases with onset in 28 September – 4 October that are not yet confirmed will simply appear in *later* weeks'
notification counts. That is precisely the recoverable delay estimated here, and it is why `unreported_this_week` is
large while measured retrospective revision is zero.

**The death *attribution* backlog: the series reappeared, and it has grown.** Ituri treatment-centre deaths "to be
allocated" by health zone ran (`context_summary.json` line 4522)

    22 Aug 233 → 25 Aug 280 → 29 Aug 314 → 31 Aug 339 → 3 Sep 354 → 4 Sep 361 → 5 Sep 366
         → 7 Sep 387 → 8 Sep 408   … (18 days dark at the last round) …   → **2 Oct 493**
         (`spread_summary.json` line 1906, with the same report's Ituri cumulative 2 933 deaths ✓ §2c)

**+85 deaths in 24 days with zero clearance (+20.8%).** These deaths are **already in the national cumulative** —
what is pending is their *health-zone attribution* — so they do not inflate horizon-0 truncation of the national
death count; they are the structural reason the death CDF keeps a heavier far tail than the case CDF (§4.4).

### 3.3 Confounders: testing contracted while yield rose; verification failed for one day; contact follow-up flat

*Laboratory throughput and positivity — national, from `npi_summary.json` line 3501:*

| day | Ituri | North Kivu | Haut-Uélé | Tshopo | Bas-Uélé | national samples | national positives |
|---|---|---|---|---|---|---|---|
| 27 Sep | 137 / 27 (19.7%) | 109 / 18 (16.5%) | 21 / 4 (19.0%) | 1 / 0 | 2 / 0 | **270** | **49** |
| 28 Sep | 200 / 36 (18.0%) | 140 / 12 (8.6%) | 20 / 5 (20.0%) | 10 / 2 (25.0%) | 10 / 0 | **380** | **55** |
| 29 Sep | 175 / 32 (18.3%) | 124 / 17 (13.7%) | 21 / 4 (19.0%) | 6 / 0 | 2 / 0 | **328** | **53** |
| 30 Sep | 209 / 43 (20.6%) | 230 / 31 (13.5%) | 18 / 2 (11.1%) | 10 / 0 | 7 / 0 | **474** | **76** |
| 1 Oct | 291 / 49 (16.8%) | 142 / 23 (16.2%) | 8 / 3 (37.5%) | 11 / 1 (9.1%) | (18 sent, pending) | **452** | **76** |
| 2 Oct | 171 / 28 (16.4%) | 116 / 33 (28.4%) | 20 / 3 (15.0%) | 9 / 2 (22.2%) | 7 / 0 | **323** | **66** |

    cohort week (28 Sep – 2 Oct, five days)
    Σ samples   = 380 + 328 + 474 + 452 + 323 = 1 957   ⇒ mean volume 391.40 / day
    Σ positives =  55 +  53 +  76 +  76 +  66 =   326
    positivity  = 326 / 1 957 = 16.658%  →  16.66%

    comparator : week 39, matched Mon–Fri (21–25 Sep) — 384+328+453+446+474 = 2 085 samples,
                 40+47+70+56+43 = 256 positives ⇒ 417.00 / day at 256 / 2 085 = 12.28%

    ⇒ volume        417.00 → 391.40 = **−6.1%**
       positivity    12.28% → 16.66% = **+4.38 points** (a 35.7% relative rise)
       positives/day  51.2  →  65.2  = **+27.3%**

**This reverses last week's confounder for the second time in three weeks.** Volume fell while yield per sample rose:
the marginal test is now being spent on a higher-prior suspect, i.e. testing is *concentrating* rather than
broadening, and the week's 27% rise in confirmations is being achieved on fewer tests. Under WHO's standard reading,
rising positivity signals testing that is not keeping pace with transmission, so ascertainment of the *true* cohort is
more likely to have slipped than improved. That is the arithmetic behind cutting `π_cases` 0.74 → **0.73** (§4.1) —
one point, not two, because the volume fall is a sixth of the one that triggered the 2026-09-22 cut, and because the
sign of this indicator has now flipped three weeks running.

**Capacity versus load.** WHO 19 (the newest such statement, data as of 20 September) keeps the network at **26
active laboratories with a reported combined capacity of more than 4 700 samples per day**
(`npi_summary.json` line 3501). Against an actual 391.4/day that is **8.3% utilisation**, so the nominal constraint is
not binding. But the *operational* comparison has flipped: validated suspects now arrive at **419.6/day** against
**391.4** samples analysed per day, i.e. **+28.2/day of queue-forming pressure**, where last week throughput exceeded
arrivals (417.8 vs 408.0). This is the one argument in the round for a slower, not faster, `+1` catch-up, and it is
why the `+1` interval is widened on both sides rather than shifted.

*Alert cascade — one catastrophic day inside an otherwise improving week* (`npi_summary.json` line 823;
`context_summary.json` line 30364):

| day | alerts | verified | % | validated | % of verified | investigated | transferred |
|---|---|---|---|---|---|---|---|
| 27 Sep | 1 812 | 1 779 | 98.2 | 283 | 15.9 | 283 (100%) | 115 |
| 28 Sep | 2 621 | 2 539 | 96.9 | 420 | 16.5 | 416 (99.0%) | 241 |
| 29 Sep | 1 971 | 1 971 | **100.0** | 334 | 16.9 | 334 (100%) | 218 |
| **30 Sep** | 2 688 | **1 556** | **57.9** | 425 | 27.3 | 407 (95.8%) | 213 |
| 1 Oct | 2 402 | 2 393 | 99.6 | 514 | 21.5 | 514 (100%) | 255 |
| 2 Oct | 2 493 | 2 492 | 99.9 | 405 | 16.3 | 405 (100%) | 207 |

    Σ alerts (28 Sep – 2 Oct) 12 175 ; Σ verified 10 951 ⇒ mean verification = 10 951 / 12 175 = **89.95%**
        (week 39 matched Mon–Fri: 10 435 / 10 678 = 97.72% ; week 38 seven days, WHO 19: 84.79%)
    unverified stock = 12 175 − 10 951 = **1 224**  (week 39 Mon–Fri: 243)  ⇒ **×5.0**
        of which **1 132 (92.5%) fell on 30 September alone**
    Σ validated 2 098 ⇒ **419.60 / day**  (week 39 Mon–Fri 1 782 ⇒ 356.40 / day) ⇒ **+17.7%**
    Σ investigated 2 076 ⇒ 98.95% of validated investigated
    Σ transferred 1 134 ⇒ 226.80 / day  (week 39 Mon–Fri 917 ⇒ 183.40 / day) ⇒ **+23.7%**

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification over the week             = 1 224 alerts
    validated-suspect rate among alerts            = 2 098 / 12 175 = 17.23%
    ⇒ suspects implicitly pending                  ≈ 1 224 × 0.1723 = 210.9 ≈ 211 / 419.6 = 0.50 days of inflow
    positivity among tested suspects               ≈ 16.66% (§ above)
    ⇒ confirmations implicitly pending             ≈ 210.9 × 0.1666 = 35.1 ≈ **35**
                                                   = 35 / 326 = **10.7% of the week's confirmations**
                                                   (week 39 ≈ 2–3% ; week 38 19.3% ; week 37 13.0%)

INSP's own data-quality record states that verification **"collapsed and then recovered within two days"** and that
the indicator swung "from one extreme to the other in a single day" (`context_summary.json` line 30364). Historically
these queues drain in 1–5 days. So the central expectation is that the 30 September block is cleared inside week `+1`
— which is why the `+1` **median** is not moved — but it is genuinely unknown whether those 1,132 alerts were
verified late or simply never verified, so the `+1` and `+2` **intervals are widened** (§4.4). That widening exactly
undoes last round's narrowing.

*Contact follow-up: flat, still below the national threshold on average* (`npi_summary.json` line 1835):

| day | seen / to follow | rate |
|---|---|---|
| 28 Sep | 24 717 / 30 159 | 82.0% |
| 29 Sep | 24 206 / 30 751 | 78.7% |
| 30 Sep | 26 089 / 32 363 | 80.6% |
| 1 Oct | 25 277 / 31 092 | 81.3% |
| 2 Oct | 23 876 / 32 654 | **73.1%** |

    mean rate = (82.0+78.7+80.6+81.3+73.1)/5 = 395.7 / 5 = **79.14%**   (week 39: 79.65% ; week 38: 86.53%)
    mean base = (30 159+30 751+32 363+31 092+32 654)/5 = 157 019 / 5 = 31 403.8  (week 39: 31 215.5, +0.6%)

Two of five cohort days fall below the 80% threshold (against four of six last week), so the *level* is unchanged and
the *frequency* of breaches is a little better; neither is enough to move `π_cases` upward.

*Detection mix — a quarter of validated suspects are already dead* (`context_summary.json` line 18142):

    30 Sep : 122 of 425 validated suspects (28.7%) were validated among deaths
     1 Oct : 128 of 514 (24.9%)
     2 Oct : 115 of 405 (28.4%)
    and 28 of 36, 19 of 24 and 22 of 38 of those days' confirmed deaths were community deaths found by post-mortem
    swab rather than deaths inside treatment centres.

Roughly **one validated suspect in four is a corpse**. This is direct evidence that detection is still happening very
late in the illness for a large share of the cohort, and it is the datum that keeps the case delay distribution long
(§3.6) despite the shorter laboratory leg.

*Ring opening, decontamination and refusals* (`npi_summary.json` line 8615; `context_summary.json` lines 17763,
19557): North Kivu opened 15 of 21 expected rings (71.4%) on 30 September, 16 of 18 (88.9%) on 1 October and 15 of 25
(60.0%) on 2 October, while household decontamination ran **18.5% → 41.7% → 23.3%**, INSP attributing the shortfall to
community resistance combined with a lack of teams and mobility, and noting that **no decontaminated household
received a kit**; a refusal of decontamination was recorded at Katwa on 2 October. Infection-prevention reporting
promptness and completeness ran **37–75%** across the week.

*Point-of-entry traffic stayed very high and screening near-complete* (`context_summary.json` line 16459):
264 294 travellers on 30 September (97.7% screened), 275 103 on 1 October (97.9%) and 268 489 on 2 October (97.0%),
with **Haut-Uélé, Bas-Uélé, South Kivu and Sud Ubangi transmitting no point-of-entry report on any of the three
days** — a standing geographic hole in the surveillance denominator.

*Post-mortem ascertainment: Ituri down, North Kivu near-complete, composition shifting*
(`npi_summary.json` lines 2693 and 13846; `context_summary.json` line 17763):

| day | Ituri alerts | Ituri burials | Ituri swabbed | not swabbed | North Kivu |
|---|---|---|---|---|---|
| 28 Sep | 82 (incl. 8 carried over) | 58 (70.7%) | **58** | 19 | 56 alerts, 38 burials |
| 29 Sep | 82 (incl. 5 carried over) | 60 (73.2%) | **55** | 15 (Mandima: inputs, teams, refusals) | 47 alerts, 61 burials, **45 swabbed** |
| 30 Sep | 76 (incl. 5 carried over) | 54 (71.1%) | **55** | — | 45 alerts, 33 burials, **43 swabbed (95.6%)** |
| 1 Oct | 92 (incl. 4 carried over) | 57 (62.0%) | **63** | 27 | *(not published)* |
| 2 Oct | 69 (incl. 8 carried over) | 49 (71.0%) | **38** | 10; resistance at Bambu, Rwampara, Ma… | 51 alerts, 51 burials (100%), **51 swabbed** |

    Ituri swab coverage (five days) = (58+55+55+63+38) / (82+82+76+92+69) = 269 / 401 = **67.08%**
        (week 39: 257 / 365 = 70.41%)   ⇒ **−3.3 points**, with 71 bodies left unswabbed over the four published days
    North Kivu swab coverage (three published days) = (45+43+51) / (47+45+51) = 139 / 143 = **97.20%**
        ⇒ take 0.97   (week 39: 98.04%)

    death-weighted national post-mortem coverage, using the cohort week's death shares (§2c)
        Ituri 85/156 = 0.5449 ; North Kivu 65/156 = 0.4167 ; others 6/156 = 0.0385
        = 0.5449 × 0.6708 + 0.4167 × 0.97 + 0.0385 × 0.60
        = 0.36552 + 0.40420 + 0.02310 = 0.79282  →  **0.793**   (week 39: 0.768 ; week 38: 0.762 ; week 37: 0.793)

**The improvement is compositional, not operational.** North Kivu's share of the week's confirmed deaths rose from
26.0% to 41.7% and North Kivu swabs essentially every body, whereas Ituri's own coverage *fell*. That is why
`π_deaths` is **held at 0.86** rather than raised (§4.1).

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation, from the CSV (now clean for every cohort day) with the provincial split from
`npi_summary.json` line 5720:

| day | national (CSV) | Ituri | North Kivu | Tshopo | Bas-Uélé | Haut-Uélé (residual) |
|---|---|---|---|---|---|---|
| 28 Sep | **759** | 381 | 366 | 9 | 3 | 0 (381+366+9+3 = 759 ✓) |
| 29 Sep | **851** | 392 | 365 | 13 | 11 | 70 |
| 30 Sep | **842** | 398 | 360 | 4 | 11 | 69 |
| 1 Oct | **869** | 394 | 383 | 12 | ≈11 | ≈69 |
| 2 Oct | **846** | 378 | 364 | 14 | 16 | 74 |

Suspect-only stock, using the suspect shares measured in mid-August and carried since (Ituri **0.60**, North Kivu
**0.82**, Haut-Uélé **0.32**, Tshopo 0.60, Bas-Uélé **0.90**):

    28 Sep : 381×.60=228.6 + 366×.82=300.1 + 9×.60=5.4 + 3×.90=2.7 + 0        = 536.8
    29 Sep : 392×.60=235.2 + 365×.82=299.3 + 13×.60=7.8 + 11×.90=9.9 + 70×.32=22.4 = 574.6
    30 Sep : 398×.60=238.8 + 360×.82=295.2 + 4×.60=2.4 + 11×.90=9.9 + 69×.32=22.1  = 568.4
     1 Oct : 394×.60=236.4 + 383×.82=314.1 + 12×.60=7.2 + 11×.90=9.9 + 69×.32=22.1 = 589.7
     2 Oct : 378×.60=226.8 + 364×.82=298.5 + 14×.60=8.4 + 16×.90=14.4 + 74×.32=23.7 = 571.8

    mean suspect stock over the five cohort days = 2 841.3 / 5 = 568.26
    mean daily inflow (validated suspects, §3.3)                = 419.60

    mean residence = 568.26 / 419.60 = 1.3542 d  ⇒ take **1.35 d**
        (prior rounds 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → **1.35**)

**The lab/isolation leg shortened by 0.25 d**, and for a transparent reason: the *inflow* rose 17.7%
(356.4 → 419.6 validated suspects/day) while the suspect *stock* was flat (571.4 → 568.3). Two alternative service
rates bracket it: using laboratory throughput (391.4/day) instead of validated-suspect arrivals gives
568.26 / 391.40 = **1.45 d**; using North Kivu's own published confirmed/suspect split of 26 September (0.704 rather
than the 0.82 convention) throughout gives a mean stock of 525.60 and **1.25 d**. Honest range **1.25–1.45 d**; I keep
**1.35 d**, the value the standing convention produces, and flag the alternatives in §6.6. This is the largest single
input change of the round and it shortens the case median by about a quarter of a day.

North Kivu bed pressure eased: 249–271 of its ~360–383 patients were in standards-compliant structures (63.0–72.3%
occupancy), i.e. **roughly 29–32% of the province's patients are still cared for outside the dedicated structures**;
Ituri ran 37.2–39.2% of its 1 015 beds throughout (`npi_summary.json` line 5720).

### 3.5 Right-truncation flags, explicit

- **No WHO weekly covers the cohort or the week before it.** The newest is external situation report 19 (data as of
  20 September 2026). The independent weekly reconciliation that validated the last three rounds' "zero revision"
  inference is therefore **not available** for weeks 39 and 40.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4522, carried since WHO 17): national
  trends "should be interpreted cautiously given **reporting delays and retrospective data reconciliation**", and
  "where fatal infections are more consistently ascertained than non-fatal ones, a reduction in reported cases
  without a corresponding reduction in deaths … may reflect differences in case ascertainment, reporting delays or
  the lag between case detection and death rather than a true decline in transmission."
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete" (line 4522).
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%** (line 4522; the 27 July reading was
  2 567/3 360 = 76.4%). Roughly **one confirmed case in five still never acquires an onset date**. The mortality
  pyramid stood at **864 of the confirmed deaths (58.1% of the 1 487 at 27 July)** — the structural reason death
  *attribution* drags behind death *confirmation*.
- **Onset→death median 8 days** (WHO, `context_summary.json` line 24223, still the newest such figure in the repo):
  "a median interval of eight days from symptom onset to death, with almost half of deaths occurring within the
  first week of illness."
- **Indicator omission in the source reports** (`context_summary.json` line 32825): the active-health-zone count was
  absent from N°136 (27 Sep) and N°140 (1 Oct); the infected-health-worker cumulative was absent from N°141 (2 Oct);
  the 27 September traveller components do not reconcile with that report's own global total.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the five observed cohort days = 156 / 326 = 0.4785   (week 39 seven days 192/383 = 0.5013)
    incremental CFR on full weeks : 53.6% (w/e 9 Aug) → 57.3% → 53.6% → 52.3% → 47.1% → 46.7% (w/e 20 Sep)
                                    → 50.1% (w/e 27 Sep) → ≈49.5% (w/e 4 Oct, 225/455)
    cumulative CFR : 48.36% (26 Sep) → 48.35% (27 Sep, 3 924/8 116) → 48.33% (2 Oct, 4 080/8 442) — flat

Community-death share of confirmed deaths, national, 28 Sep – 2 Oct (§2c):

    community : 17 + 22 + 28 + 19 + 22 = 108
    total     : 30 + 28 + 36 + 24 + 38 = 156
    share     : 108 / 156 = 0.6923  ⇒ take **0.692**   (week 39 full seven days 123/192 = 0.641; prior rounds
                0.621 → 0.603 → 0.683 → 0.68 → 0.62)

The share rose 5.1 points *and* death-weighted post-mortem coverage rose 2.5 points (§3.3), so the rise is more
likely real than a coverage artefact; it is corroborated independently by the detection-mix figures of §3.3
(≈25–29% of validated suspects are deaths).

    community deaths / day (matched Mon–Fri) : week 39  71/5 = 14.2  →  week 40  108/5 = 21.6   (+52.1%)
    intra-CTE deaths / day                   : week 39  49/5 =  9.8  →  week 40   48/5 =  9.6   (−2.0%)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds):

    post-mortem-confirmed (community deaths)         : 108 / 326 = 0.3313   (prior round 0.3144)
    confirmed alive, then died in a treatment centre :  48 / 326 = 0.1472   (prior round 0.1916)
    confirmed alive and surviving                    : 170 / 326 = 0.5215   (prior round 0.4940)
                                                       (0.3313 + 0.1472 + 0.5215 = 1.0000 ✓)

Weight moved further into the longest (post-mortem) pathway and out of the intra-CTE pathway.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.13 d**, a *death-weighted provincial blend* (Ituri 85 deaths = 54.49%, North Kivu 65 = 41.67%,
  others 6 = 3.85%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d, so
  slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.6708 : 1.4 − 1.3746×(0.6708 − 0.549) = 1.4 − 0.1674 = 1.233 d
      North Kivu , coverage 0.972  : 1.4 − 1.3746×(0.972 − 0.549)  = 1.4 − 0.5815 = 0.819 → floored at 0.90 d
                                     (outside the calibration range; a same-day-plus-transport floor)
      others     , coverage ≈0.60  : 1.4 − 1.3746×0.051 = 1.330 d
      blend : 0.5449×1.233 + 0.4167×0.90 + 0.0385×1.330 = 0.6719 + 0.3750 + 0.0512 = 1.098 d
      ⇒ take **1.13 d** (nudged up 0.03 for the North Kivu extrapolation, as in prior rounds)  [prior round 1.15 d]

- **swab → national report = 1.35 d** (§3.4).
- **contact-derived detection share ≈ 0.24**, **held unchanged for the third round**. For: validated suspects +17.7%
  with investigation at ~99% (100% on three of five days) and transfers +23.7%; verification at 99.6% and 99.9% on the
  two days after the 30 September failure; the laboratory at 8.3% of nominal capacity. Against: the 30 September
  verification collapse itself; contact follow-up at 79.14% with 73.1% on 2 October; **a quarter of validated suspects
  being deaths**; North Kivu community alerts at 39–43% of the 650 expected on three of the five days; four provinces
  transmitting no point-of-entry report at all; Africa CDC's standing cumulative linkage estimate of 15–20% with
  "transmission largely occurring outside known contact chains". The two sides remain close enough that holding is the
  honest call.

Weighted mean occurrence(onset) → national-report for **cases** (the contact-derived and late-presenter legs each
embed the lab leg, so both shorten by the −0.25 d of §3.4: 4.33 → 4.08 and 8.705 → 8.455):

    0.3313 × 10.48 d  (community death: 8.0 onset→death + 1.13 to swab + 1.35 lab)     = 3.4720
  + 0.1472 ×  8.08 d  (late admission ≈ 6.73 d after onset, + 1.35 lab)                = 1.1894
  + 0.5215 ×  7.405 d (0.24 × 4.08 contact-derived + 0.76 × 8.455 late presenter)      = 3.8617
  = **8.52 days**       (prior round 8.76 d)

Decomposition of the −0.24 d: shorter lab leg (−0.25 d at weight ≈1 ⇒ −0.250); shorter death→swab leg
(−0.02 × 0.331 ⇒ −0.007); **post-mortem weight up 0.0169 at ≈2.0 d above the mean ⇒ +0.034**; intra-CTE weight down
0.0444 in favour of the (shorter) surviving pathway ⇒ ≈ −0.030. Sum ≈ −0.25; the exact weighted sum above is 8.5231.

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~69% of them, and near-simultaneous
for the treatment-centre fraction:

    core mean = 0.692 × (1.13 swab + 1.35 lab + 1.0 provincial aggregation) + 0.308 × 1.80
              = 0.692 × 3.48 + 0.308 × 1.80 = 2.4082 + 0.5544 = **2.96 d**   (prior round 3.01 d)

That 2.96 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used in
the last five rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.16 d** (prior round
4.21 d). The far tail stays heavy: the Ituri health-zone allocation block has grown to **493** with zero clearance
(§3.2); 71 Ituri bodies went unswabbed over four published days with Mandima named repeatedly for want of inputs and
teams and resistance at Bambu and Rwampara; the mortality pyramid stands at 58.1% against 79.1% for the onset curve;
and the historical record contains 174 retrospective deaths in w/e 26 Jul, +15 late on 8 August and nine North Kivu
deaths "attached retrospectively".

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 / 0.4 — unchanged in weighting, but now spanning two days.** The anchor
(Fri 2 Oct) falls **two** days short of the cohort week-end (Sun 4 Oct), so "this week's report" is ambiguous:

- **A — anchor-limited, weight 0.6** (what the repo actually holds): cut-offs **2 Oct, 9, 16, 23, 30 Oct**.
  Saturday 3 October and Sunday 4 October have had *no* reporting opportunity, so `F(−1) = F(−2) = 0` for them.
- **B — week-end convention, weight 0.4** (the week's report deemed to close on Sunday 4 October, published on
  5 October as N°144): cut-offs **4 Oct, 11, 18, 25 Oct, 1 Nov**.

Days available (occurrence day → days to each cut-off):

| occurrence day | A: h=0 | A:+1 | A:+2 | A:+3 | A:+4 | | B: h=0 | B:+1 | B:+2 | B:+3 | B:+4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 28 Sep | 4 | 11 | 18 | 25 | 32 | | 6 | 13 | 20 | 27 | 34 |
| Tue 29 Sep | 3 | 10 | 17 | 24 | 31 | | 5 | 12 | 19 | 26 | 33 |
| Wed 30 Sep | 2 | 9 | 16 | 23 | 30 | | 4 | 11 | 18 | 25 | 32 |
| Thu 1 Oct | 1 | 8 | 15 | 22 | 29 | | 3 | 10 | 17 | 24 | 31 |
| Fri 2 Oct | 0 | 7 | 14 | 21 | 28 | | 2 | 9 | 16 | 23 | 30 |
| Sat 3 Oct | −1 | 6 | 13 | 20 | 27 | | 1 | 8 | 15 | 22 | 29 |
| Sun 4 Oct | −2 | 5 | 12 | 19 | 26 | | 0 | 7 | 14 | 21 | 28 |

The `horizon_week_ending` recorded in the CSV is always `current_week_ending + 7k` (11, 18, 25 Oct, 1 Nov), i.e. the
convention-B calendar; convention A shifts the *evaluation* cut-off two days earlier within each of those weeks.

**Within-week occurrence weights — uniform again.** The INSP week-on-week case ratio is **1.1880** (like-for-like
five-day, 1.2734) while INSP's own 21-day comparison gives a weekly equivalent of **0.9218**. The two bracket 1.0, so
uniform weights remain the neutral compromise and import no growth assumption:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

With uniform weights the weighted sum is just the arithmetic mean of the seven `F` values. (Sensitivity: weighting by
the observed +18.8% weekly growth would move ~0.03 of mass from the earliest to the latest cohort days and raise
horizon-0 truncation by roughly 0.004 — see §6.3.)

**`π`.** `π_cases = 0.73` (**down one point**) and `π_deaths = 0.86` (**held**).

`π_cases` is cut because the ascertainment arithmetic turned adverse:

- Against: **sample volume −6.1% (417.0 → 391.4/day) with positivity up 12.28% → 16.66%** — testing concentrating,
  not broadening (§3.3); **validated-suspect arrivals (419.6/day) now exceed samples analysed (391.4/day)**, a
  queue-forming condition; **alert verification 97.7% → 90.0% with the unverified stock up ×5 to 1 224**, sizing the
  implied pending queue at **10.7% of the week's confirmations** (was ≈2%); **Ituri post-mortem swab coverage
  70.4% → 67.1% with 71 bodies unswabbed**; contact follow-up flat at 79.14% and 73.1% on 2 October; **≈25–29% of
  validated suspects are already dead**; four provinces filing no point-of-entry report; no WHO weekly to corroborate
  the week.
- For: validated suspects **+17.7%**, investigation ~99% (100% on three of five days), transfers **+23.7%**;
  verification back to 99.6% / 99.9% within two days of the collapse; the day's laboratory positives equalling the
  day's national confirmations on all five cohort days; zero retrospective additions on both metrics on all six
  published days (eleventh consecutive week on cases); **no new health zone** (63 of 167, unchanged all week);
  laboratory at 8.3% of nominal capacity.

Net: **0.73**, i.e. one point, not the two points cut on 2026-09-22 for a far larger volume fall. The sign of this
indicator has now reversed in three consecutive rounds (0.74 → 0.72 → 0.74 → 0.73), which is itself evidence that it
should be damped rather than chased (uncertainty 3).

`π_deaths` is **held at 0.86** despite the death-weighted post-mortem coverage improving:

    Ituri 85 deaths (54.5%) at 67.08% coverage ; North Kivu 65 (41.7%) at ≈97.2% ; others 6 (3.8%) at ≈60%
    death-weighted national coverage = 0.5449×0.6708 + 0.4167×0.97 + 0.0385×0.60 = 0.793
    (week 39: 0.768 ; week 38: 0.762 ; week 37: 0.793)

The gain is **compositional** — North Kivu's share of the week's deaths rose from 26.0% to 41.7% and North Kivu swabs
essentially every body — while Ituri's own coverage *fell* 3.3 points and 71 bodies went unswabbed. Raising `π_deaths`
on a province-mix shift would be reading a denominator change as an ascertainment improvement.

Implied true CFR = 48.33% × 0.73 / 0.86 = **41.0%** (prior rounds 41.6%, 40.8%, 41.5%, 41.5%, 41.5%, 42.0%, 41.9%,
40.8%). INSP's own reading — high lethality "compatible with late detection of cases and under-notification of less
severe forms" — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.52 d, `π = 0.73`** (the prior round's CDF time-*compressed* by 8.52/8.769 = 0.97161, i.e.
`F_new(d) = F_old(1.02921 d)`, which preserves its shape; F(8) nudged +.001 to land the median exactly; the far tail
set to F(34) = **.971**, two thousandths above last round's .969 purely because compressing the distribution moves a
sliver of mass inside 34 days — there is no WHO weekly this round with which to measure cascade backfill):
F(0)=.012 F(1)=.034 F(2)=.072 F(3)=.129 F(4)=.188 F(5)=.250 F(6)=.318 F(7)=.392 F(8)=.466 F(9)=.531 F(10)=.590
F(11)=.641 F(12)=.685 F(13)=.723 F(14)=.755 F(15)=.784 F(16)=.809 F(17)=.830 F(18)=.849 F(19)=.865 F(20)=.880
F(21)=.893 F(22)=.904 F(23)=.914 F(24)=.923 F(25)=.930 F(26)=.937 F(27)=.944 F(28)=.950 F(29)=.955 F(30)=.960
F(31)=.964 F(32)=.967 F(33)=.969 F(34)=.971.
(Median: 8 + (.500 − .466)/(.531 − .466) = 8 + .034/.065 = **8.523 d** ✓; peak increment .074 at d = 7 and d = 8.)

**Death CDF (DRC), median 4.16 d, `π = 0.86`, far tail F(34) = .958** (prior CDF time-compressed by 4.16/4.209 =
0.98836, i.e. `F_new(d) = F_old(1.01178 d)`; the far tail is **held** at .958 rather than lifted, because the Ituri
allocation block is now *known* to have grown 408 → 493 with zero clearance):
F(0)=.043 F(1)=.141 F(2)=.266 F(3)=.383 F(4)=.489 F(5)=.556 F(6)=.611 F(7)=.657 F(8)=.695 F(9)=.729 F(10)=.756
F(11)=.780 F(12)=.801 F(13)=.818 F(14)=.834 F(15)=.848 F(16)=.861 F(17)=.872 F(18)=.882 F(19)=.892 F(20)=.899
F(21)=.906 F(22)=.913 F(23)=.919 F(24)=.925 F(25)=.930 F(26)=.934 F(27)=.938 F(28)=.942 F(29)=.946 F(30)=.949
F(31)=.952 F(32)=.955 F(33)=.957 F(34)=.958.
(Median: 4 + (.500 − .489)/(.556 − .489) = 4 + .011/.067 = **4.164 d** ✓; mode at d = 2, peak increment .125;
F(34) = .958 against .971 for cases — the deliberately heavier far tail forced by the allocation block and the
swab-failure clusters.)

### 4.2 Worked arithmetic — DRC cases

Convention **A** (cut-offs 2, 9, 16, 23, 30 Oct; Saturday 3 and Sunday 4 October contribute F = 0 at h = 0):

    h=0 (d = 4,3,2,1,0,−1,−2) : .188+.129+.072+.034+.012+0+0        = 0.435 ⇒ 0.0621429
    +1  (d = 11…5)            : .641+.590+.531+.466+.392+.318+.250  = 3.188 ⇒ 0.4554286
    +2  (d = 18…12)           : .849+.830+.809+.784+.755+.723+.685  = 5.435 ⇒ 0.7764286
    +3  (d = 25…19)           : .930+.923+.914+.904+.893+.880+.865  = 6.309 ⇒ 0.9012857
    +4  (d = 32…26)           : .967+.964+.960+.955+.950+.944+.937  = 6.677 ⇒ 0.9538571

Convention **B** (cut-offs 4, 11, 18, 25 Oct, 1 Nov):

    h=0 (d = 6…0)             : .318+.250+.188+.129+.072+.034+.012  = 1.003 ⇒ 0.1432857
    +1  (d = 13…7)            : .723+.685+.641+.590+.531+.466+.392  = 4.028 ⇒ 0.5754286
    +2  (d = 20…14)           : .880+.865+.849+.830+.809+.784+.755  = 5.772 ⇒ 0.8245714
    +3  (d = 27…21)           : .944+.937+.930+.923+.914+.904+.893  = 6.445 ⇒ 0.9207143
    +4  (d = 34…28)           : .971+.969+.967+.964+.960+.955+.950  = 6.736 ⇒ 0.9622857

Blend 0.6 A + 0.4 B:

    h=0 : 0.6×0.0621429 + 0.4×0.1432857 = 0.0372857 + 0.0573143 = 0.0946000
    +1  : 0.6×0.4554286 + 0.4×0.5754286 = 0.2732571 + 0.2301714 = 0.5034286
    +2  : 0.6×0.7764286 + 0.4×0.8245714 = 0.4658571 + 0.3298286 = 0.7956857
    +3  : 0.6×0.9012857 + 0.4×0.9207143 = 0.5407714 + 0.3682857 = 0.9090571
    +4  : 0.6×0.9538571 + 0.4×0.9622857 = 0.5723143 + 0.3849143 = 0.9572286

Multiply by `π = 0.73` to get cumulative completeness of the cohort:

    h=0 : 0.0946000 × .73 = 0.0690580  ⇒ unreported = 1 − 0.0691 = **0.931**
    +1  : 0.5034286 × .73 = 0.3675029
    +2  : 0.7956857 × .73 = 0.5808506
    +3  : 0.9090571 × .73 = 0.6636117
    +4  : 0.9572286 × .73 = 0.6987769

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3675029 − 0.0690580 = 0.2984449 → **0.298**
    +2 : 0.5808506 − 0.3675029 = 0.2133477 → **0.213**
    +3 : 0.6636117 − 0.5808506 = 0.0827611 → **0.083**
    +4 : 0.6987769 − 0.6636117 = 0.0351652 → **0.035**
    Σ late = 0.629 ; residual at +4 = 0.931 − 0.629 = **0.302**
    (model value 1 − 0.6987769 = 0.3012 ✓; the CSV carries the coherent chain, 0.302)

    still_unreported : +1 0.931 − 0.298 = 0.633 ; +2 0.931 − 0.511 = 0.420 ;
                       +3 0.931 − 0.594 = 0.337 ; +4 0.931 − 0.629 = 0.302

Of the 0.302: `1 − π = 0.270` is the permanent component and ≈**0.032** is still in the pipeline beyond four weeks.

**Convention decomposition of the headline — the key number of this round.** On convention B alone the horizon-0
figure would be 1 − 0.73 × 0.1432857 = **0.895**; on convention A alone, 1 − 0.73 × 0.0621429 = **0.955**. Last round
those two values were 0.898 (B) and 0.930 (A). **On the like-for-like week-end convention the case headline fell
0.898 → 0.895**, i.e. completeness improved very slightly; the blended headline rose 0.917 → 0.931 **because the
anchor is two days short rather than one**, which costs convention A alone 0.025. Any reader comparing rounds should
compare the B column, not the blend.

### 4.3 Worked arithmetic — DRC deaths

Convention **A**:

    h=0 (d = 4…0, −1, −2) : .489+.383+.266+.141+.043+0+0    = 1.322 ⇒ 0.1888571
    +1  (d = 11…5)        : .780+.756+.729+.695+.657+.611+.556 = 4.784 ⇒ 0.6834286
    +2  (d = 18…12)       : .882+.872+.861+.848+.834+.818+.801 = 5.916 ⇒ 0.8451429
    +3  (d = 25…19)       : .930+.925+.919+.913+.906+.899+.892 = 6.384 ⇒ 0.9120000
    +4  (d = 32…26)       : .955+.952+.949+.946+.942+.938+.934 = 6.616 ⇒ 0.9451429

Convention **B**:

    h=0 (d = 6…0)         : .611+.556+.489+.383+.266+.141+.043 = 2.489 ⇒ 0.3555714
    +1  (d = 13…7)        : .818+.801+.780+.756+.729+.695+.657 = 5.236 ⇒ 0.7480000
    +2  (d = 20…14)       : .899+.892+.882+.872+.861+.848+.834 = 6.088 ⇒ 0.8697143
    +3  (d = 27…21)       : .938+.934+.930+.925+.919+.913+.906 = 6.465 ⇒ 0.9235714
    +4  (d = 34…28)       : .958+.957+.955+.952+.949+.946+.942 = 6.659 ⇒ 0.9512857

Blend 0.6 A + 0.4 B, then × `π = 0.86`:

    h=0 : 0.6×0.1888571 + 0.4×0.3555714 = 0.2555429 → ×.86 = 0.2197669 ⇒ unreported = **0.780**
    +1  : 0.6×0.6834286 + 0.4×0.7480000 = 0.7092571 → ×.86 = 0.6099611
    +2  : 0.6×0.8451429 + 0.4×0.8697143 = 0.8549714 → ×.86 = 0.7352754
    +3  : 0.6×0.9120000 + 0.4×0.9235714 = 0.9166286 → ×.86 = 0.7883006
    +4  : 0.6×0.9451429 + 0.4×0.9512857 = 0.9476000 → ×.86 = 0.8149360

    late : +1 0.6099611 − 0.2197669 = 0.3901942 → **0.390**
           +2 0.7352754 − 0.6099611 = 0.1253143 → **0.125**
           +3 0.7883006 − 0.7352754 = 0.0530252 → **0.053**
           +4 0.8149360 − 0.7883006 = 0.0266354 → **0.027**
    Σ late = 0.595 ; residual at +4 = 0.780 − 0.595 = **0.185**
    (model value 1 − 0.8149360 = 0.1851 ✓)

    still_unreported : +1 0.780 − 0.390 = 0.390 ; +2 0.780 − 0.515 = 0.265 ;
                       +3 0.780 − 0.568 = 0.212 ; +4 0.780 − 0.595 = 0.185

Of the 0.185: 0.140 permanent (`1 − π`) + ≈**0.045** slow pipeline.
Convention decomposition: B alone gives 1 − 0.86 × 0.3555714 = **0.694** (last round 0.696); A alone gives
1 − 0.86 × 0.1888571 = **0.838** (last round 0.771). **Death-side completeness of the newest cohort is flat week on
week on the like-for-like convention**; the blended rise 0.741 → 0.780 is the extra missing day.

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by two things:

- a **level** `U` — the fraction of the cohort not reported by `current_week_ending`; and
- a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* that arrive in weeks +1…+4, with `Σc ≤ 1`.

Then, identically on every path,

    late_+k  = U · c_k                        and        still_+k = U · (1 − Σ_{j≤k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile, the four shares
are driven by one common speed factor plus bar-specific noise. Independence is the honest reading: the level is
driven mainly by the occurrence-vs-notification convention, by the A/B publication convention and by `π`, whereas
the speed is driven by the pipeline (alert verification, specimen transport, swab coverage, security). Assuming them
comonotone instead would artificially *narrow* the late bars, because level and share variation would cancel.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.3201, 0.2288, 0.0892, 0.0376) , Σ = 0.6757 , residual share s4 = 0.3243
             check 0.931 × (0.3201, 0.2288, 0.0892, 0.0376, 0.3243) = (0.298, 0.213, 0.083, 0.035, 0.302) ✓
    deaths : c = (0.5000, 0.1603, 0.0679, 0.0346) , Σ = 0.7628 , residual share s4 = 0.2372
             check 0.780 × (0.5000, 0.1603, 0.0679, 0.0346, 0.2372) = (0.390, 0.125, 0.053, 0.027, 0.185) ✓

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.480, 0.235, 0.052, 0.021) , s = (0.520, 0.285, 0.233, 0.212)
           SLOW : c = (0.200, 0.180, 0.132, 0.070) , s = (0.800, 0.620, 0.488, 0.418)
    deaths FAST : c = (0.625, 0.165, 0.040, 0.018) , s = (0.375, 0.210, 0.170, 0.152)
           SLOW : c = (0.360, 0.145, 0.100, 0.058) , s = (0.640, 0.495, 0.395, 0.337)

The FAST case rests on: the laboratory at 8.3% of nominal capacity; verification recovering to 99.6% and 99.9% within
two days of the 30 September collapse (`context_summary.json` line 30364), and the historical 1–5-day refill of
comparable queues; validated-suspect investigation at ~99% and transfers +23.7%; the day's positives equalling the
day's confirmations on every cohort day; eleven weeks with no retrospective revision. The SLOW case rests on: the
1,132 unverified alerts of 30 September possibly never being verified at all (≈10.7% of a week's confirmations);
validated-suspect arrivals now exceeding samples analysed by 7%; Ituri swab coverage at 67.1% with 71 bodies
unswabbed; the Ituri allocation block at 493 and growing; contact follow-up at 79.14%; community refusals at Katwa,
Bambu and Rwampara and transport/team shortages named at Mandima; and **no WHO weekly with which to check any of it**.
Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.190, 0.485],
`c2` to [0.155, 0.315], `c3` to [0.048, 0.162], `c4` to [0.017, 0.080]; death `c1` to [0.350, 0.640],
`c2` to [0.105, 0.235], `c3` to [0.036, 0.110], `c4` to [0.016, 0.058].

**Level ranges.** Cases `U` 90% CI **[0.845, 0.973]**; deaths `U` 90% CI **[0.650, 0.885]**. Both are **wider than
last round** ([0.828, 0.965] and [0.610, 0.853] around lower medians) and both comfortably contain their own pure
A- and B-convention values (cases 0.955 / 0.895; deaths 0.838 / 0.694), which is the main thing they have to do this
round. The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median: with `σ = ln(ratio)/1.645`,

    σ(U_cases)  : down ln(0.931/0.845)/1.645 = 0.096923/1.645 = 0.05892 ;
                  up   ln(0.973/0.931)/1.645 = 0.044125/1.645 = 0.02682
    σ(U_deaths) : down ln(0.780/0.650)/1.645 = 0.182322/1.645 = 0.11083 ;
                  up   ln(0.885/0.780)/1.645 = 0.126294/1.645 = 0.07678

Worked example, **case `late_+1`**: median 0.931 × 0.3201 = 0.2980.

    σ_down(c1)   = ln(0.3201/0.190)/1.645  = ln(1.684737)/1.645 = 0.521610/1.645 = 0.31709
    σ_up(c1)     = ln(0.485/0.3201)/1.645  = ln(1.515151)/1.645 = 0.415515/1.645 = 0.25259
    σ_down(late) = √(0.05892² + 0.31709²)  = √(0.003472 + 0.100546) = √0.104018 = 0.32252
    σ_up(late)   = √(0.02682² + 0.25259²)  = √(0.000719 + 0.063802) = √0.064521 = 0.25401
    lo90 = 0.2980 · e^(−1.645 × 0.32252) = 0.2980 · e^(−0.53054) = 0.2980 × 0.58828 = **0.175**
    hi90 = 0.2980 · e^(+1.645 × 0.25401) = 0.2980 · e^(+0.41785) = 0.2980 × 1.51870 = **0.453**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.845 | 0.931 | 0.973 |
| cases | late +1 / +2 / +3 / +4 | 0.175 / 0.143 / 0.044 / 0.016 | 0.298 / 0.213 / 0.083 / 0.035 | 0.453 / 0.294 / 0.151 / 0.075 |
| cases | still +1 / +2 / +3 / +4 | 0.476 / 0.263 / 0.215 / 0.195 | 0.633 / 0.420 / 0.337 / 0.302 | 0.749 / 0.579 / 0.456 / 0.391 |
| deaths | unreported_this_week | 0.650 | 0.780 | 0.885 |
| deaths | late +1 / +2 / +3 / +4 | 0.261 / 0.079 / 0.027 / 0.012 | 0.390 / 0.125 / 0.053 / 0.027 | 0.515 / 0.187 / 0.087 / 0.046 |
| deaths | still +1 / +2 / +3 / +4 | 0.277 / 0.158 / 0.128 / 0.114 | 0.390 / 0.265 / 0.212 / 0.185 | 0.515 / 0.394 / 0.315 / 0.269 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6298 | lo80/hi80 (10th/90th) 0.7793 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median − w_X · (median − lo90)      hi_X = median + w_X · (hi90 − median)

e.g. case `unreported_this_week`: median − lo90 = 0.086, hi90 − median = 0.042, so
lo50 = 0.931 − 0.4100×0.086 = 0.896 and hi50 = 0.931 + 0.4100×0.042 = 0.948; every other CSV cell is the same two
multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and approximately
for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the non-increasing-in-k and
`≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile levels (§7).

**What changed relative to last round's intervals.** Case `late_+1` widens from 90% CI [0.186, 0.446] to
[0.175, 0.453] and `late_+2` from [0.134, 0.276] to [0.143, 0.294]; the case headline widens from [0.828, 0.965] to
[0.845, 0.973] and the death headline from [0.610, 0.853] to [0.650, 0.885]. The widening is earned by three things:
the 30 September verification collapse is an *unresolved* pending item (unlike last round's resolved 17 September
anomaly), the unverified-alert queue rose from ≈2% to 10.7% of a week's confirmations, and **there is no WHO weekly
covering either the cohort or the week before it**, so the external cross-check that justified last round's narrowing
has lapsed.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.780) than for cases (0.931) because for ~69% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.35-day laboratory leg) and for the other ~31% the
death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom
onset, ~8.5 days before it reaches the national count. But *relative to what is still missing*, death attribution
still drags longer: once the permanent floor is removed, **0.045 of the 0.185 death residual (24%)** is live pipeline
against **0.032 of the 0.302 case residual (11%)**, and the death CDF reaches only 0.958 at 34 days against 0.971 for
cases. The forcing evidence is now direct rather than inferred: the Ituri allocation block, dark for 24 days, has
reappeared at **493 unallocated treatment-centre deaths, up from 408 on 8 September with zero clearance**; 71 Ituri
bodies went unswabbed over four published days; and the mortality pyramid is 58.1% complete against 79.1% for the
onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.069, 0.298, 0.213, 0.083, 0.035, ≈0.032 beyond)`; `Σ q = 0.730 = π` ✓.
Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series, and
`Report_t ≈ 455` (§3.1, five observed days plus the two projected days).

    g = 1.1880 (INSP week-on-week, §3.1):
        Σ q_k g^−k = 0.069 + 0.298(0.84175) + 0.213(0.70855) + 0.083(0.59639) + 0.035(0.50199) + 0.032(0.42255)
                   = 0.069 + 0.25084 + 0.15092 + 0.04950 + 0.01757 + 0.01352 = 0.55135
        ⇒ N_cases ≈ 455 / 0.55135 = 825

    g = 0.9218 (INSP 21-day comparison, −21.6% ⇒ 0.7843^(1/3)):
        Σ q_k g^−k = 0.069 + 0.298(1.08483) + 0.213(1.17687) + 0.083(1.27669) + 0.035(1.38499) + 0.032(1.50248)
                   = 0.069 + 0.32328 + 0.25067 + 0.10597 + 0.04847 + 0.04808 = 0.84547
        ⇒ N_cases ≈ 455 / 0.84547 = 538

    geometric-mean g = √(1.1880 × 0.9218) = 1.04637 :
        Σ q_k g^−k = 0.069 + 0.28480 + 0.19454 + 0.07245 + 0.02920 + 0.02551 = 0.67549
        ⇒ N_cases ≈ 455 / 0.67549 = 674

    ⇒ central **N_cases(28 Sep – 4 Oct) ≈ 675**, plausible range **540–825**.

| DRC cases | fraction | ≈ count (N ≈ 675) |
|---|---|---|
| in this week's report | 0.069 | ~47 |
| late at +1 (w/e 11 Oct) | 0.298 | ~201 |
| late at +2 (w/e 18 Oct) | 0.213 | ~144 |
| late at +3 (w/e 25 Oct) | 0.083 | ~56 |
| late at +4 (w/e 1 Nov) | 0.035 | ~24 |
| **still missing after +4** | **0.302** | **~204** (~182 permanent + ~22 pipeline) |

Sum check: 47 + 201 + 144 + 56 + 24 + 204 = 676 ≈ 675 ✓. Note the week's *report* carries ~455 confirmations while
only ~47 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That
is the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.
**The range is much wider than last round's** because the two growth signals have diverged sharply (1.188 vs 0.922,
against 0.800 vs 0.983 last round); this column is the most fragile in the file.

**Deaths.** `q = (0.220, 0.390, 0.125, 0.053, 0.027, ≈0.045 beyond)`; `Σ q = 0.860 = π` ✓. `Report_t ≈ 225`.

    g = 1.1719 (INSP week-on-week): Σ q_k g^−k = 0.220 + 0.33276 + 0.09100 + 0.03292 + 0.01431 + 0.02035 = 0.71135
        ⇒ N ≈ 225 / 0.71135 = 316
    g = 0.9165 (INSP deaths −23.0% over 21 days ⇒ 0.7699^(1/3)):
        Σ q_k g^−k = 0.220 + 0.42552 + 0.14881 + 0.06884 + 0.03826 + 0.06958 = 0.97102
        ⇒ N ≈ 225 / 0.97102 = 232
    geometric-mean g = √(1.1719 × 0.9165) = 1.03641 : Σ = 0.82131 ⇒ N ≈ 225 / 0.82131 = 274
    Cross-check via the ascertainment-corrected CFR: 41.0% applied to a cohort roughly one week earlier
    (week 39 re-solved with this round's q and g_geo: 383 / 0.67549 ≈ 567) gives 0.410 × 567 ≈ 232.
    Take **N_deaths ≈ 260 (range 230–315)**.

Then on-time ~57; late +1 ~101, +2 ~33, +3 ~14, +4 ~7 (~155 late in total); still missing after +4 ~48
(~36 permanent + ~12 pipeline). Sum check: 57 + 101 + 33 + 14 + 7 + 48 = 260 ✓.

**Note against the prior round.** Last week's file gave a central `N_cases(21–27 Sep) ≈ 415` (range 340–500) from a
projected 380 notifications. The week actually closed at **383** notifications (projection 0.8% low), and re-solving
it with this round's `q` and `g_geo = 1.04637` gives 383 / 0.67549 ≈ **567** — so the prior central was ≈27% low,
a much worse score than the ≈4% of the round before, and the whole of the deterioration is the growth term flipping
sign. None of these count columns is a forecast; they are order-of-magnitude context only.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the mounted previous forecast (2026-09-29, cohort week 39) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| Week 39 notifications projected ≈ 380 cases / ≈ 198 deaths | realised **383 / 192** (errors −0.8% / +3.1%) | day-factor device retained; a Saturday factor added because the anchor is now two days short |
| "Zero case-side retrospective revision", tenth week | **confirmed an eleventh week**: all six published days reconcile exactly on both metrics, and the day's lab positives equal the day's confirmations on every day | case far tail kept high (F(34) = .971 after compression) |
| `π_cases` restored to 0.74 on sample volume **+11.6%** at falling positivity ("ascertainment broadening") | **the signal reversed**: volume **−6.1%** at positivity **+4.4 points** | `π_cases` cut to **0.73** — one point only, because this indicator has now flipped three rounds running |
| The unverified-alert queue "collapsed" to 3.3% of a week's confirmations; `+1`/`+2` case intervals **narrowed** on that basis | **the queue rebounded to 10.7%**, on a single catastrophic day (30 Sep, 57.9% verification, 1 132 alerts unverified) | `+1`/`+2` intervals **widened back** (90% CI 0.186–0.446 → 0.175–0.453) |
| `π_deaths` raised to 0.86 on death-weighted swab coverage 0.762 → 0.768 | coverage rose further to **0.793**, but only because deaths shifted to North Kivu; Ituri's own coverage **fell** 70.4% → 67.1% | `π_deaths` **held** at 0.86 rather than raised |
| Ituri allocation block last enumerated at 408 on 8 September; death far tail kept heavy "on the assumption the block is still growing" | **the assumption was right**: the block reappears at **493 on 2 October**, +85 with zero clearance | death far tail **held** at F(34) = .958 |
| Lab/isolation leg 1.60 d, flagged as "the input most likely to be revised next round" | validated-suspect inflow +17.7% against a flat stock ⇒ **1.35 d** | case median 8.76 → **8.52 d**; death median 4.21 → **4.16 d** |
| Three repo defects (isolation column 23–25 Sep, 16 Sep deaths lost, N°131 republished) | **two repaired** (isolation 893/848/828 now correct; 16 Sep deaths 3605 restored); **two new** (empty `values` in the 1 Oct fallback with an off-by-one date label; N°140 superseded by N°141) | documented in §2e |
| WHO weekly reconciliation used as a key validity check in each of the last three rounds | **no WHO weekly covers weeks 39 or 40** | intervals widened; uncertainty 5 promoted |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and never revises them, so the occurrence-week cohort's
fill-in is not visible in the repo at any lag. Everything scoreable above is a test of the *inputs* to the estimate
(revision behaviour, testing direction, queue size, swab coverage, the allocation block), not of the estimate itself.
That is uncertainty 1 and it dominates all the others.

### 6.1–6.11 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is not revised (§3.2).
   If the cohort were defined by notification/detection date — what INSP actually tabulates day to day — horizon-0
   truncation would collapse to the aggregation leg alone (≈0.10–0.16 for both metrics). The lower 90% tails are
   deliberately stretched towards that reading (cases lo90 0.845, deaths lo90 0.650) but not all the way.
2. **The two-day anchor shortfall dominates the round-on-round move and is a pure artefact of what the repo holds.**
   The A/B blend contributes ±0.030 to the case headline (0.895 on B alone, 0.955 on A alone) and ±0.072 to the death
   headline (0.694 / 0.838) — roughly double last round's spread, because A is now evaluated two days earlier. **The
   like-for-like comparison is the B column: 0.898 → 0.895 for cases and 0.696 → 0.694 for deaths, i.e. flat.** If
   the pipeline's data mount had reached 4 October this file's headlines would read ≈0.895 and ≈0.694.
3. **Within-week weights.** Uniform weights are used, justified by the two growth signals bracketing 1.0
   (1.188 vs 0.922). But the cohort week is the first in six to be *growing* on the week-on-week measure; weighting
   the seven days by the observed +18.8% weekly growth (daily factor 1.188^(1/7) = 1.0249) would move about 0.03 of
   mass from the earliest to the latest cohort days and raise horizon-0 truncation by ≈0.004 for cases. This is
   small but one-sided, so the headline is, if anything, marginally conservative.
4. **The 30 September verification collapse is the single most consequential unresolved item.** 1 132 alerts
   (≈35 implied confirmations, 10.7% of the week) were left unverified on one day and verification was back to 99.6%
   the next. Two readings are consistent with the record: the block was worked off late (in which case the `+1` bar is
   understated) or it was simply abandoned (in which case `π_cases` is overstated and the `+4` residual understated).
   I have split the difference — one point off `π_cases`, no change to the `+1` median, wider `+1`/`+2` intervals.
   This judgement moves the case headline by roughly ±0.01 and the `+1` bar by ±0.03.
5. **No WHO weekly covers the cohort or its predecessor.** Rounds 2026-09-15 → 2026-09-29 could check INSP against an
   independent weekly on cumulative totals, weekly increments, the 21-day trend and the whole alert cascade. Weeks 39
   and 40 have no such check. Everything in §3 is INSP-internal. That is the main reason the intervals are wider this
   round, and it is the biggest single reason to distrust the arithmetic above if WHO 20 turns out to disagree.
6. **The lab/isolation leg moved a lot (1.60 → 1.35 d) and remains the least stable input.** The mid-August suspect
   shares (Ituri 0.60, North Kivu 0.82, Haut-Uélé 0.32) are now seven weeks old; using North Kivu's own published
   split of 26 September (0.704) throughout gives **1.25 d**, and using laboratory throughput rather than
   validated-suspect arrivals as the service rate gives **1.45 d**. Honest range **1.25–1.45 d**; the 0.10 d of
   uncertainty is worth about ±0.002 on the case headline but about ±0.1 d on the case median. The direction of the
   change is well evidenced (inflow +17.7% against a flat stock); the exact magnitude is not.
7. **`π` is inferred from testing/verification arithmetic, not from a capture–recapture study.** 0.73 / 0.86 rest on
   the five-day laboratory enumeration, a death-weighted swab coverage of 0.793, 90.0% alert verification with a
   1 224-alert unverified stock, and zero measured revision — set against contact follow-up at 79.14%, Ituri swab
   coverage at 67.1%, and a quarter of validated suspects being deaths. They set most of the `+4` residual
   (0.270 of 0.302 for cases, 0.140 of 0.185 for deaths). **The `+4` residual is the bridge to the separately
   estimated permanent undercount and should be reconciled against it, not read as an independent estimate of it.**
   The implied true CFR of 41.0% remains very high even for Bundibugyo and is still a warning that
   `π_deaths / π_cases` may be too close to 1.
8. **The death→swab leg depends on a provincial blend whose North Kivu term is extrapolated, and North Kivu now
   carries 42% of the deaths.** The 1.13 d used in §3.6 weights Ituri's 1.233 d (67.1% coverage) against a North Kivu
   value floored at 0.90 d, the linear fit having returned 0.82 d at 97.2% coverage — outside the range on which the
   slope was estimated. Because North Kivu's death weight nearly doubled this week, the floor matters more than in
   any previous round: removing it (using 0.82 d) would shorten the blend to 1.10 d and the death median by ≈0.02 d.
9. **Two new repo-integrity defects, one of them a labelling contradiction.** The `insp_fallback` for `2026-10-01`
   carries an **empty `values` object** while claiming to have found the cases and deaths indicators, and labels
   report **N°141** as the 1 October data day, whereas both `spread_summary.json` (line 953) and
   `context_summary.json` (line 32825) place N°141 on **2 October** and N°140 on 1 October. The CSV follows the
   narrative and is correct. `outdated_INSP_reports.csv` additionally records N°140 being superseded by N°141 on
   5 October, which on this reading is a file-naming collision rather than a data revision — but it is the second such
   event in two weeks, and it weakens (slightly) the "INSP never revises" inference of §3.2.
10. **Source reports are intermittently omitting indicators** (`context_summary.json` line 32825): the active
    health-zone count was missing from N°136 and N°140, the infected-health-worker cumulative from N°141, and the
    27 September traveller components do not reconcile with that report's own total. None of these is a case or death
    count, but they indicate that the reporting chain feeding the cohort week was itself degraded.
11. **The two-day projection.** 129 of the cohort week's ≈455 cases and 69 of its ≈225 deaths are projected, not
    observed, from five Saturday ratios and six Sunday ratios whose spread is wide (Saturday cases 0.855–1.426;
    Sunday deaths 0.839–1.293). This affects only §5's implied counts — the fractions in §4 are computed from the
    CDFs and `π` and are independent of it — but it is twice the projection burden of any previous round.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4).
- **Cases:** Σ late = 0.298 + 0.213 + 0.083 + 0.035 = 0.629; 0.931 − 0.629 = 0.302 = `still_+4` ✓.
  `still` = 0.633 / 0.420 / 0.337 / 0.302 = 0.931 − cumulative late (0.298 / 0.511 / 0.594 / 0.629) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.390 + 0.125 + 0.053 + 0.027 = 0.595; 0.780 − 0.595 = 0.185 = `still_+4` ✓.
  `still` = 0.390 / 0.265 / 0.212 / 0.185 = 0.780 − cumulative late (0.390 / 0.515 / 0.568 / 0.595) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest cases: cases `still_+1` hi90 0.749 against cases
  `unreported_this_week` hi90 0.973 ✓; deaths `still_+1` hi90 0.515 against 0.885 ✓; cases `still_+1` lo90 0.476
  against 0.845 ✓.
- Horizon week-endings 2026-10-11 / 10-18 / 10-25 / 11-01 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays,
  matching the pipeline contract's list of the first four Sundays strictly after `forecast_date`).
- `anchor_date` 2026-10-02 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (8 442 / 4 080) ✓. `current_week_ending` 2026-10-04 is the latest Sunday on or before
  `forecast_date` 2026-10-06 ✓.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced delay
  distribution was used; no laboratory, clinical or other operational-protocol material was used or reproduced —
  only population-level surveillance aggregates (counts, coverage rates, turnaround-relevant volumes).
