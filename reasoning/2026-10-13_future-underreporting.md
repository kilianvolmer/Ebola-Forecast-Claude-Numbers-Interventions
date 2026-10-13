# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-10-13** · information cutoff **2026-10-13T06:00Z** · `anchor_date` **2026-10-10** ·
`current_week_ending` **2026-10-11** (ISO week 41, Mon 5 Oct → Sun 11 Oct)
Companion CSV: `forecasts/future_underreporting/2026-10-13.csv` (**18 rows = DRC × 2 metrics × 9 quantities**,
full 19-column quantile header). First run for this date, so no `_v` suffix.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **5 October → 11 October 2026** *and will eventually be reported as
confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of the
four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the permanent-undercount
estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are excluded from the denominator
and are estimated separately (the underreporting task). `still_unreported_fraction` at `+4` is the bridge to that
separate estimate.

**Prior.** No `prior_forecasts/` mount this round. The previous round's in-repo files —
`forecasts/future_underreporting/2026-10-06_v2.csv` and `reasoning/2026-10-06_future-underreporting_v2.md`
(cohort week 40, 28 Sep – 4 Oct) — are treated as the mounted previous forecast and are explicitly scored in §6.0 and
revised, not copied.

**Five headline changes this round.**

1. **The anchor is one day short of the week-end, not two.** The series now runs to **2026-10-10** (Saturday); only
   Sunday 11 October has had no reporting opportunity. On the 0.6 A / 0.4 B publication blend this mechanically
   *lowers* the headline. **On the like-for-like week-end convention (B) the case headline is 0.894 against 0.895 last
   round and the death headline 0.692 against 0.694 — flat.** The blended move (cases 0.931 → 0.915, deaths
   0.780 → 0.737) is almost entirely the recovered day (§4.2, §4.3).
2. **A WHO weekly covering the previous cohort reappeared, and it reproduces INSP exactly.** WHO AFRO external
   situation report **21 (data as of 4 October 2026)** reports **487 confirmed cases and 224 confirmed deaths in the
   week ending 4 October**, cumulative **8 603 / 4 148**, and **1 345 cases in the 21 days to 4 October against 1 674
   in the preceding 21 days (−19.7%)** (`spread_summary.json` line 993; `context_summary.json` line 21826). Every one
   of those five numbers is identical to the arithmetic of `DRC_numerical_data_daily.csv`. The independent weekly
   cross-check that lapsed last round is **restored**, and it validates the notified series rather than contradicting
   it (§3.1).
3. **The alert-verification queue collapsed to essentially nothing.** Over the six observed cohort days
   **15 909 alerts were raised and 15 819 verified (99.43%)**, leaving an unverified stock of **90** — against
   **1 224** in week 40. The implied pending-confirmation pipeline falls from ≈35 (10.7% of the week's confirmations)
   to **≈2 (0.6%)**, the lowest of the series (§3.3). This is the main reason the `+1` and `+2` case bars are
   **re-narrowed** after last round's widening.
4. **The epicentre dropped out of the alert and contact pillars on two of the cohort days.** Ituri — ~75% of
   cumulative cases — **transmitted no alert or contact-follow-up data for 8 October and none for 10 October**, and
   Sud-Ubangi none for 8, 9 and 10 October (`context_summary.json` lines 7796, 30230, 32420). Ituri's *case and death*
   line survived on both days, but the surveillance denominators of those days exclude the province. This is the one
   argument of the round for keeping the far tail and the level interval wide.
5. **Testing reversed sign again, in the favourable direction.** Matched Mon–Fri: sample volume
   **391.4 → 409.6 per day (+4.6%)** while positivity fell **16.66% → 15.19% (−1.47 points)** (§3.3). Rising volume on
   falling yield is the signature of ascertainment *broadening*. `π_cases` is restored to **0.74**, one point, not
   two — this indicator has now flipped sign in four consecutive rounds and must be damped, not chased.

Offsetting these: the suspect stock grew 18% against an inflow up 17%, so the lab/isolation residence time lengthened
**1.35 → 1.40 d**; only **49.7%** of investigated suspects were transferred to a transit or treatment centre (WHO
calls referral "the principal weakness of the alert-management cascade"); Ituri post-mortem swab coverage was flat at
**67.7%** with swab failures of 20.8–32.3% on 7–10 October; the Ituri death-allocation block (**493** at 2 October)
has **not been re-enumerated for eight days**; and retrospective revision is **zero for the twelfth consecutive week**.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation, rows to **2026-10-10**. Cohort rows 2026-10-04 … 2026-10-10 used throughout §2–§3; weekly Sunday values back to 2026-07-26 verified row by row for §3.1 (3 262/1 437, 3 802/1 707, 4 381/2 011, 5 021/2 378, 5 584/2 680, 6 100/2 950, 6 686/3 226, 7 258/3 510, 7 733/3 732, 8 116/3 924, 8 603/4 148). **No row exists for 2026-10-03; the cases/deaths cells for 2026-10-07 and 2026-10-08 are blank** (§2e) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date = 2026-10-06`, `latest_value` **8728 / 4205 / 2269 / 1066**, with `downloaded_this_run: false` and `used_local_cache: true` on **all seven files** — GitHub was *not* refreshed this run. `insp_fallback` `date "2026-10-10"`, `report_number "149"`, values **8978 / 4336 / 2356 / 945** (the anchor). `insp_gap_fallbacks` supply 2026-10-09 (**8914 / 4315**, N°148) and carry **`"national_cumulative_confirmed_cases": "4"`, `"…deaths": "2"` for both 2026-10-07 (N°146) and 2026-10-08 (N°147)** — a parser failure that the combiner correctly refused to write (§2e). `github_parser_conflicts` show the same spurious `4` / `2` parser values on 2026-10-01, 10-04, 10-05 and 10-06, overridden by GitHub |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z` (N°140 superseded by the N°141 file). **No new supersession this round**, after two in the preceding fortnight |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 993): `last_confirmed_case_date "2026-10-10"`, `status "active"`, day-by-day narrative for SitReps **N°140 → N°149**, and the **WHO AFRO external situation report 21 (data as of 4 October 2026)** paragraph (487 / 224, 8 603 / 4 148, 64 affected health zones, 46 of 64 active in 21 days). Ituri record line 1981 (day-by-day 5–10 Oct; the **493** unallocated treatment-centre deaths, still dated 2 October). North Kivu record line 6035 (day-by-day 5–10 Oct with provincial cumulatives). `report_history` lines 931–983 (INSP reports for data days 30 Sep → 10 Oct, **with no entry for data day 3 October**) |
| `data/context-summaries/context_summary.json` | 5621 (contact follow-up 5–10 Oct with denominators; WHO's weekly review of 28 Sep – 4 Oct); 7796 / 30230 / 32420 (**Ituri and Sud-Ubangi absent from the alert / contact tables on 8 and 10 October**); 13586 (bed occupancy 7–10 Oct, Ituri 360 patients on 7 Oct); 14190 (**Ituri post-mortem swab failures 7–10 Oct**); 15478 (safe-burial coverage 7–10 Oct; **"in North Kivu … swabbing recorded no failure at all"**); 21826 (**WHO's 21-day assessment to 4 October**); 24891 (daily community-death shares 7–10 Oct; **onset→death median 8 days**); 27044 (North Kivu patients outside standards-compliant structures); 31404 / 31845 (alert volumes and transfer rates 7–10 Oct); 34060 (**national sample positivity 7–10 Oct**); 34242 (national data-quality record — indicator omission in N°136, N°140, N°141); 34269 (Avakubi and Zunguluka points of control non-functional for insecurity); 34410 (**26 active laboratories, >4 700 samples/day capacity, as of 4 October 2026**) |
| `data/npi-summaries/npi_summary.json` | line 863 (**alert cascade 5–10 Oct**: alerts / verified / validated / investigated / transferred); 1920 (contact follow-up 5 Oct); 2818 (**Ituri burial alerts / burials / swabs 4–10 Oct**); 3666 (**national laboratory enumeration 4–10 Oct with per-province samples, positives and living/deceased splits**); 5925 (**patients in isolation with provincial split, 4–10 Oct**); 14326 (North Kivu burial pillar to 5 Oct) |
| `data/pharma-summaries/pharma_summary.json` | not required this round: the CSV isolation column is populated for every cohort day and reconciles with the provincial splits in `npi_summary.json` line 5925 (§3.4) |

**Safety boundary.** Only population-level surveillance aggregates were taken from these files: counts, coverage
rates, verification and transfer percentages, sample *volumes* and *positivity*, bed and isolation stocks. No
laboratory, sampling, diagnostic, clinical-management, dosing or other operational-protocol content was retrieved,
restated or used, and none is reproduced here. Where a source record mixes such material with the epidemiological
aggregate, only the aggregate was used.

---

## 2. Frame

**a) Calendar.** 2026-09-27 was established as a Sunday in earlier rounds (day-of-year arithmetic cross-checked
against the Uganda dashboard string "Tuesday, 28 July 2026"); 27 Sep + 7 = **4 Oct**, + 14 = **11 Oct**, both Sundays,
and 11 Oct + 2 = 13 Oct, a Tuesday, exactly as the pipeline contract states. `current_week_ending` = the latest Sunday
on or before `forecast_date` = **2026-10-11**. ISO week 41 of 2026 runs Mon **2026-10-05** → Sun **2026-10-11**; that
is the cohort.

**b) Anchor — one day short this time.** The processed CSV's last row with cumulative confirmed cases or deaths is
**2026-10-10** (8 978 / 4 336, INSP SitRep N°149 via the `insp_fallback` block), and the DRC record's
`last_confirmed_case_date` is `"2026-10-10"`. So `anchor_date = 2026-10-10 = current_week_ending − 1 d`: **six of the
seven cohort days have had a reporting opportunity**, against five last round. `anchor` = **8 978 cumulative confirmed
cases** and **4 336 cumulative confirmed deaths**. Effective publication gap anchor → `forecast_date` = **3 days**
(was 4). This is the single largest framing change of the round and is isolated explicitly in §4.2/§4.3.

**c) Reconstructed daily series for the cohort week** (SitReps N°143–N°149, every value cross-checked against the
CSV where the CSV carries it):

| date | SitRep | cum cases | new cases | cum deaths | new deaths | community + intra-CTE | isolation |
|---|---|---|---|---|---|---|---|
| Sun 4 Oct | N°143 | 8 603 ✓CSV | 59 stated (cum +161 over 3–4 Oct) | 4 148 ✓CSV | 23 community stated (cum +68 over 3–4 Oct) | — | 896 ✓CSV |
| **Mon 5 Oct** | N°144 | **8 665** ✓CSV | **62** (Ituri 30, NK 26, …) | **4 178** ✓CSV | **30** | 20 + 10 | 890 ✓CSV |
| **Tue 6 Oct** | N°145 | **8 728** ✓CSV | **63** (Ituri 33, NK 30) | **4 205** ✓CSV | **27** | 17 + 10 | 1 066 ✓CSV |
| **Wed 7 Oct** | N°146 | *(CSV blank)* | **59** (Ituri 29, NK 26, …) | *(CSV blank)* | **37** | 26 + 11 | 980 ✓CSV |
| **Thu 8 Oct** | N°147 | *(CSV blank)* | **58** (NK 30, Ituri 20, …) | *(CSV blank)* | **33** | 14 + 19 | 950 ✓CSV |
| **Fri 9 Oct** | N°148 | **8 914** ✓CSV | **69** (Ituri 47, NK 17, …) | **4 315** ✓CSV | **40** | 30 + 10 | 946 ✓CSV |
| **Sat 10 Oct** | N°149 | **8 978** ✓CSV | **64** (Ituri 30, NK 25, HU 7, Tshopo 2) | **4 336** ✓CSV | **21** | 13 + 8 | 945 ✓CSV |
| Sun 11 Oct | *(not held)* | — | — | — | — | — | — |

Province sum check, 10 Oct: 30 + 25 + 7 + 2 = 64 ✓.
Death splits per day: 20+10 = 30 ✓; 17+10 = 27 ✓; 26+11 = 37 ✓; 14+19 = 33 ✓; 30+10 = 40 ✓; 13+8 = 21 ✓
(community shares from `context_summary.json` line 24891: 26/37 = 70.3%, 14/33 = 42.4%, 30/40 = 75.0%,
13/21 = 61.9%).

Six-day cohort totals: cases 8 978 − 8 603 = **375** (= 62+63+59+58+69+64 ✓); deaths 4 336 − 4 148 = **188**
(= 30+27+37+33+40+21 ✓).

Provincial cross-check over 5 Oct – 10 Oct:
**North Kivu** 1 729 → 1 883 = **+154** cases (26+30+26+30+17+25 = 154 ✓) and 1 015 → 1 075 = **+60**… the published
daily death counts give 8+8+15+18+11+10 = **70**, which reconciles with the province record's own cumulative chain
(1 021 → 1 036 → 1 054 → 1 065 → 1 075 = +15, +18, +11, +10 on 7–10 Oct ✓).
**Ituri** daily new cases 30+33+29+20+47+30 = **189**; daily deaths (community + treatment-centre)
21+18+18+11+29+9 = **106**.
**Others** = 375 − 154 − 189 = **32** cases and 188 − 70 − 106 = **12** deaths.
Death shares used in §3.3 and §3.6: Ituri **106/188 = 0.5638**, North Kivu **70/188 = 0.3723**, others
**12/188 = 0.0638**.
Nationally **64 of 167 affected health zones** after Alimbongo (North Kivu) entered, with **46 of 64 reporting a case
in the last 21 days and 18 not** (WHO ESR 21).

**d) Country scope — DRC only, as specified.** Uganda remains ended; France and Germany remain imported / medevac
only; **Kenya has become a fourth affected country through a single imported case notified on 3 October**
(`spread_summary.json` line 20873). None of this enters this CSV; cross-border risk is the spillover forecast's
business.

**e) Repo-series integrity — one defect repaired, two new ones, none touching the cohort's totals.**

*The 3 October publication gap (not a revision).* There is **no CSV row and no `report_history` entry for data day
3 October**, and the report numbering jumps N°141 (2 Oct) → N°143 (4 Oct). The 4 October report states **59** new
confirmed cases while the cumulative rises **8 442 → 8 603 = +161** over the two days. The arithmetic closes exactly
if the unpublished N°142 reported **8 544**, i.e. **102** new cases on 3 October:

    8 442 + 102 = 8 544  (implied 3 Oct)   ;   8 544 + 59 = 8 603 ✓ (N°143, 4 Oct)

102 on a Saturday is high but inside the observed Saturday range (ratio to week mean 102 / 69.57 = **1.47** against an
observed 0.855–1.426 over five previous Saturdays). I therefore read this as an **ingestion / publication gap, not a
retrospective dump** — and it is the whole reason last round's two-day projection fell 6.6% short (§6.0).

*New this round.* (i) The INSP parser returns **`4` cases and `2` deaths** for every October data day it touches
(2026-10-01, 10-04, 10-05, 10-06, 10-07, 10-08 in `github_parser_conflicts` / `insp_gap_fallbacks`). Where GitHub had
a value it was overridden; for **7 and 8 October it did not**, so those two cells are **blank in the CSV** — correctly,
since `4` and `2` are non-monotone nonsense. The cohort's six-day totals are unaffected because 9 October's cumulative
(8 914 / 4 315) closes the 7–9 October window exactly against the three stated daily counts (59+58+69 = 186 =
8 914 − 8 728 ✓; 37+33+40 = 110 = 4 315 − 4 205 ✓). (ii) The GitHub mirror was **not refreshed this run**
(`downloaded_this_run: false`, `used_local_cache: true` on all seven files) and stops at 6 October, so 7–10 October
rest on the INSP fallback alone.

*Repaired since last round:* the `insp_fallback` block now carries a populated `values` object with the correct date
label (10 October = N°149, pdf `SitRep_MVEBDB_149_10_10_2026.pdf`), where last round it was empty and off by one.
Legacy defects unchanged (2026-08-05 blank, suspect columns ending 2026-08-04 / 2026-07-11, the mislabelled
`national_suspected_cases_in_isolation` column, `insp_parser_preferred_overrides` on 2026-08-08 and 2026-08-25).

**f) Horizons.** `+1` **2026-10-18**, `+2` **2026-10-25**, `+3` **2026-11-01**, `+4` **2026-11-08**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 11 Oct + 21 = 32 Oct − 31 = 1 Nov; + 28 = 39 Oct − 31 = 8 Nov; all
Sundays).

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
| 2026-09-27 | 8 116 | 383 | 3 924 | 192 |
| 2026-10-04 | 8 603 | **487** (realised) | 4 148 | **224** (realised) |
| **2026-10-11 (cohort)** | 8 978 @ 10 Oct | **375 in 6 observed days ⇒ ≈ 428 projected** | 4 336 @ 10 Oct | **188 in 6 observed days ⇒ ≈ 219 projected** |

**Independent confirmation of week 40.** WHO AFRO external situation report 21 (data as of 4 October 2026) states
"**487 confirmed cases and 224 confirmed deaths were reported in the week ending 4 October, taking the cumulative
national total to 8,603 confirmed cases including 4,148 deaths**" and "**1 345 confirmed cases were reported during
the 21 days to 4 October against 1 674 during the preceding 21 days (−19.7%)**". Both match the CSV exactly:

    weeks 38+39+40 = 475 + 383 + 487 = 1 345 ✓     weeks 35+36+37 = 516 + 586 + 572 = 1 674 ✓

**There is no disagreement between WHO and the `data/processed/` series this round, at any of five checkable
figures.** That is the strongest external corroboration the series has had, and it is the main reason the intervals
are narrowed (not the medians moved).

**Projecting the one unobserved day (Sun 11 Oct).** Sunday-to-week-mean ratios of the completed weeks, each verified
against the CSV:

    cases  : 23 Aug 70/80.43 = 0.8703 ; 30 Aug 59/73.71 = 0.8004 ; 6 Sep 82/83.71 = 0.9796 ;
             13 Sep 58/81.71 = 0.7098 ; 20 Sep 61/67.86 = 0.8989 ; 27 Sep 49/54.71 = 0.8956
             mean b_cases = 5.1546 / 6 = 0.8591
    deaths : 38/43.14 = 0.8809 ; 39/38.57 = 1.0112 ; 51/39.43 = 1.2934 ; 35/40.57 = 0.8627 ;
             33/31.71 = 1.0407 ; 23/27.43 = 0.8386
             mean b_deaths = 5.9275 / 6 = 0.9879
    (week 40 contributes no Sunday ratio: 3 and 4 October are inseparable in the series, §2e)

    With M = week total / 7 and Sunday = b·M :  7M = (6-day total) + b·M
      cases  : M = 375 / (7 − 0.8591) = 375 / 6.1409 = 61.065 ⇒ week ≈ 7 × 61.065 = 427.5 → **428**
               (Sunday ≈ 0.8591 × 61.065 = 52.5 ; 375 + 52 = 427 ✓)
      deaths : M = 188 / (7 − 0.9879) = 188 / 6.0121 = 31.271 ⇒ week ≈ 7 × 31.271 = 218.9 → **219**
               (Sunday ≈ 0.9879 × 31.271 = 30.9 ; 188 + 31 = 219 ✓)

Central values carried forward: **≈ 428 cases, ≈ 219 deaths** (ranges ≈ 415–445 and ≈ 210–230). Only **one** day of
seven is projected, against two last round.

Daily rates and ratios:

    w/e  4 Oct : 487 / 7 = 69.57 cases/day ; 224 / 7 = 32.00 deaths/day
    w/e 11 Oct : 375 / 6 = 62.50 cases/day ; 188 / 6 = 31.33 deaths/day
    week-on-week (projected/realised) : 428 / 487 = 0.8789 (cases) ; 219 / 224 = 0.9777 (deaths)
    like-for-like Mon–Fri windows     : 311 / 326 = 0.9540 (cases) ; 167 / 156 = 1.0705 (deaths)
    21-day INSP arithmetic, mirroring WHO's method
      cases  : 383 + 487 + 428 = 1 298 ; 586 + 572 + 475 = 1 633 ; 1 298/1 633 = 0.7949
               ⇒ −20.5% over 21 days ⇒ weekly equivalent 0.7949^(1/3) = 0.9263
      deaths : 192 + 224 + 219 =   635 ; 276 + 284 + 222 =   782 ;   635/782 = 0.8120
               ⇒ weekly equivalent 0.9329

**Both signals now point the same way and both are below 1.0** (cases 0.879 / 0.926; deaths 0.978 / 0.933), where last
round they bracketed 1.0. This is the first round in which uniform within-week weights are *not* justified by
bracketing; the justification used instead is in §4.1, with the sensitivity quantified (≈ −0.003 on the case headline).

### 3.2 Measured retrospective (backfill) magnitudes — zero for the twelfth consecutive week

Cases (stated new vs cumulative difference; 7 and 8 October are tested jointly because the CSV cells are blank, §2e):

     5 Oct  8665 − 8603 = 62 ; stated 62                 ⇒ 0
     6 Oct  8728 − 8665 = 63 ; stated 63                 ⇒ 0
    7–9 Oct 8914 − 8728 = 186 ; stated 59 + 58 + 69 = 186 ⇒ 0
    10 Oct  8978 − 8914 = 64 ; stated 64                 ⇒ 0
    ---------------------------------------------------------
    Σ stated (5–10 Oct) 375 = Σ cumulative 375 ; net retrospective 0 (0.00%)

Deaths (stated = community post-mortem + treatment-centre):

     5 Oct  4178 − 4148 = 30 ; stated 30 (20 + 10)        ⇒ 0
     6 Oct  4205 − 4178 = 27 ; stated 27 (17 + 10)        ⇒ 0
    7–9 Oct 4315 − 4205 = 110 ; stated 37 + 33 + 40 = 110 ⇒ 0
    10 Oct  4336 − 4315 = 21 ; stated 21 (13 +  8)        ⇒ 0
    ---------------------------------------------------------
    Σ stated (5–10 Oct) 188 = Σ cumulative 188 ; net retrospective 0 (0.00%)

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0 →
0 → 0 → **0**. **Twelve consecutive weeks with no case-side dump.** Death side: +15 (week 32) → +3 (w33) → 0
(w34–w41). Rows published in earlier rounds are also unchanged: 2026-10-02 still reads 8 442 / 4 080, exactly as last
round read it.

A third, independent identity holds on **every one of the six cohort days**: the day's national laboratory positives
equal the day's national new confirmations — 62, 63, 59, 58, 69, 64 against stated 62, 63, 59, 58, 69, 64
(`npi_summary.json` line 3666). The laboratory-to-report step therefore adds **no** measurable delay once a specimen
has been analysed; the binding constraint is upstream (§3.3).

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They say
nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives and never revises;
cases with onset in 5–11 October that are not yet confirmed will simply appear in *later* weeks' notification counts.
That is precisely the recoverable delay estimated here, and it is why `unreported_this_week` is large while measured
retrospective revision is zero.

**The death *attribution* backlog: no new reading.** Ituri treatment-centre deaths "to be allocated" by health zone
ran 233 (22 Aug) → 280 → 314 → 339 → 354 → 361 → 366 → 387 → **408 (8 Sep)** … 24 days dark …
→ **493 (2 Oct)** (`spread_summary.json` line 1981), i.e. **+85 in 24 days with zero clearance**. The cohort week
carries **no new enumeration** — it has been dark for eight days. Last round the same situation was resolved against
the "still growing" assumption, so that assumption is retained. These deaths are **already in the national
cumulative** — what is pending is their *health-zone attribution* — so they do not inflate horizon-0 truncation of the
national death count; they are the structural reason the death CDF keeps a heavier far tail than the case CDF (§4.4).

### 3.3 Confounders: testing broadened, the verification queue emptied, the epicentre's pillars lapsed twice

*Laboratory throughput and positivity — national, from `npi_summary.json` line 3666 and `context_summary.json` line 34060:*

| day | national samples | national positives | positivity |
|---|---|---|---|
| 4 Oct | 331 | 59 | 17.8% |
| **5 Oct** | **311** | **62** | **19.9%** |
| **6 Oct** | **523** | **63** | **12.0%** |
| **7 Oct** | **393** | **59** | **15.0%** |
| **8 Oct** | **390** | **58** | **14.9%** |
| **9 Oct** | **431** | **69** | **16.0%** |
| **10 Oct** | **445** | **64** | **14.3%** |

    cohort week (5–10 Oct, six days)
    Σ samples   = 311 + 523 + 393 + 390 + 431 + 445 = 2 493  ⇒ mean volume 415.50 / day
    Σ positives =  62 +  63 +  59 +  58 +  69 +  64 =   375  (= the week's confirmations exactly)
    positivity  = 375 / 2 493 = 15.042%

    matched Mon–Fri comparison
      week 41 (5–9 Oct)  : 311+523+393+390+431 = 2 048 samples, 311 positives ⇒ 409.60/day at 15.186%
      week 40 (28 Sep–2 Oct): 380+328+474+452+323 = 1 957 samples, 326 positives ⇒ 391.40/day at 16.658%
    ⇒ volume       391.40 → 409.60 = **+4.65%**
       positivity   16.66% → 15.19% = **−1.47 points** (a 8.8% relative fall)
       positives/day  65.2 →  62.2  = **−4.6%**

**This reverses last week's confounder for the third time in four weeks.** Volume rose while yield per sample fell:
the marginal test is now being spent on a lower-prior suspect, i.e. testing is *broadening* rather than concentrating.
Under WHO's standard reading, falling positivity on rising volume signals ascertainment keeping pace. That is the
arithmetic behind restoring `π_cases` 0.73 → **0.74** (§4.1) — one point, not two, because the sign of this indicator
has now flipped in four consecutive rounds (0.74 → 0.72 → 0.74 → 0.73 → 0.74).

**Capacity versus load.** The network stands at **26 active laboratories with a reported combined capacity of more
than 4 700 samples per day as of 4 October 2026** (`context_summary.json` line 34410). Against an actual 415.5/day
that is **8.8% utilisation**, so the nominal constraint is not binding. The *operational* comparison is less
comfortable: validated suspects arrive at **≈492.8/day** (Ituri-imputed, below) against **415.5** samples analysed per
day, **+77/day of queue-forming pressure** (last week +28.2/day), and the measured suspect stock duly grew 18%
(§3.4). This is the one argument of the round for a slower, not faster, `+1` catch-up, and it is why the `+1` median
is **not** moved even though the verification queue emptied.

*Alert cascade — verification essentially perfect, but the epicentre missing twice*
(`npi_summary.json` line 863; `context_summary.json` lines 31404, 31845, 7796, 30230, 32420):

| day | alerts | verified | % | validated | % of alerts | investigated | transferred | note |
|---|---|---|---|---|---|---|---|---|
| 5 Oct | 3 093 | 3 093 | **100.0** | 498 | 16.1 | 498 (100%) | 268 (53.8%) | |
| 6 Oct | 3 035 | 3 035 | **100.0** | 494 | 16.3 | 494 (100%) | 256 (51.8%) | six provinces |
| 7 Oct | 3 197 | 3 197 | **100.0** | 506 | 15.8 | 506 (100%) | 267 (52.8%) | six provinces |
| **8 Oct** | 1 722 | 1 722 | **100.0** | 270 | 15.6 | 270 (100%) | 114 (42.2%) | **Ituri and Sud-Ubangi absent** |
| 9 Oct | 3 149 | 3 059 | 97.1 | 473 | 15.5 | 473 (100%) | 219 (46.3%) | five provinces |
| **10 Oct** | 1 713 | 1 713 | **100.0** | 310 | 18.5 | 310 (100%) | 143 (46.1%) | **Ituri and Sud-Ubangi absent** |

    Σ alerts (5–10 Oct) 15 909 ; Σ verified 15 819 ⇒ mean verification = 15 819 / 15 909 = **99.43%**
        (week 40 matched Mon–Fri: 10 951 / 12 175 = 89.95% ; week 39 matched: 97.72%)
    unverified stock = 15 909 − 15 819 = **90**  (week 40 Mon–Fri: 1 224)  ⇒ **−92.6%**
        all 90 fell on 9 October
    Σ validated 2 551 ⇒ 425.17 / day on all six days; on the four days the epicentre reported,
        (498 + 494 + 506 + 473)/4 = **492.75 / day** against week 40's 419.60 ⇒ **+17.4%**
    Σ investigated 2 551 ⇒ **100.0% of validated investigated on every single day**
    Σ transferred 1 267 ⇒ 1 267 / 2 551 = **49.67%**  (week 40: 1 134 / 2 098 = 54.05%) ⇒ **−4.4 points**

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification over the week             = 90 alerts
    validated-suspect rate among alerts            = 2 551 / 15 909 = 16.035%
    ⇒ suspects implicitly pending                  ≈ 90 × 0.16035 = 14.4 / 492.8 = 0.03 days of inflow
    positivity among tested suspects               ≈ 15.04% (§ above)
    ⇒ confirmations implicitly pending             ≈ 14.4 × 0.1504 = 2.2 ≈ **2**
                                                   = 2 / 375 = **0.6% of the week's confirmations**
                                                   (week 40 10.7% ; week 39 ≈2–3% ; week 38 19.3% ; week 37 13.0%)

That is the **smallest pending-confirmation queue of the whole series**, and it is the justification for re-narrowing
the `+1` and `+2` case bars (§4.4), undoing last round's widening.

**Against that, the epicentre's pillar reporting failed twice.** `context_summary.json` records that **"Ituri
transmitted no alert data at all for 8 October 2026 and neither Ituri nor Sud-Ubangi transmitted updated alert or
contact-follow-up data for 10 October 2026, so the national alert and contact-follow-up figures of those two days
exclude the province holding about three-quarters"** of cumulative cases (lines 7796, 30230), with Sud-Ubangi also
absent on 9 October (line 32420). The 100% verification of 8 and 10 October is therefore computed on a base from which
~41% of the normal validated-suspect inflow is missing. Ituri's *case and death* line did survive on both days (20
cases on 8 Oct, 30 on 10 Oct), and the one-day dip was recovered the next day:

    Ituri daily new cases 5–10 Oct : 30, 33, 29, **20**, **47**, 30  (mean 31.5)
       8–9 Oct pair = 67 against 2 × 31.5 = 63 ⇒ the 8 October deficit was more than recovered within one day
    Ituri daily deaths    5–10 Oct : 21, 18, 18, **11**, **29**,  9

This dip-then-rebound is the only *direct* in-repo measurement of operational backfill at the sub-weekly scale this
round, and it points to a **~1-day** provincial catch-up — consistent with a fast `+1`.

*Contact follow-up: improved but still far below target* (`npi_summary.json` line 1920; `context_summary.json` line 5621):

| day | seen / to follow | rate |
|---|---|---|
| 5 Oct | 23 741 / 29 535 | 80.4% |
| 6 Oct | 26 105 / 31 832 | 82.0% |
| 7 Oct | 24 717 / 30 891 | 80.0% |
| 8 Oct | 24 337 / 29 140 | 83.5% |
| 9 Oct | 26 170 / 31 476 | 83.1% |
| 10 Oct | 15 672 / 19 346 | 81.0% (Ituri and Sud-Ubangi absent) |

    mean rate = (80.4+82.0+80.0+83.5+83.1+81.0)/6 = 490.0 / 6 = **81.67%**   (week 40: 79.14%) ⇒ **+2.5 points**
    mean base over the five full days = 152 874 / 5 = 30 574.8  (week 40: 31 403.8, −2.6%)

WHO's weekly review for 28 September – 4 October independently puts the workload at 30 906 contacts/day (−0.9% on the
prior week) and performance at 78.5%, "so approximately one contact in five went unreached each day"
(`context_summary.json` line 5621). The national threshold is 95%; **no province reached it on 7 October**, and North
Kivu ran 76–79% throughout.

*Detection mix — deceased persons still a large share of positives* (`npi_summary.json` line 3666): of Ituri's
positives, 15 of 30 (5 Oct), 10 of 33 (6 Oct), 14 of 29 (7 Oct), 25 of 47 (9 Oct) and 6 of 30 (10 Oct) came from
deceased persons; of North Kivu's, 7 of 30 (6 Oct) and 5 of 25 (10 Oct). Nationally, **120 of the week's 375
confirmations (32.0%) were community deaths found by post-mortem swab**. This is direct evidence that detection is
still happening very late in the illness for roughly a third of the cohort, and it is the datum that keeps the case
delay distribution long (§3.6) despite the short laboratory leg.

*Post-mortem ascertainment: Ituri flat with heavy refusal losses, North Kivu failure-free*
(`npi_summary.json` line 2818; `context_summary.json` lines 14190, 15478):

| day | Ituri burial alerts | burials | swabbed | swab failures |
|---|---|---|---|---|
| 4 Oct | 94 (incl. 10 carried over) | 83 (88.3%) | 68 | — |
| 5 Oct | 96 (incl. 6 carried over) | 59 (61.5%) | **65** | 29 |
| 6 Oct | 100 (incl. 8 carried over) | 78 (78.0%) | **69** | — |
| 7 Oct | 106 (incl. 8 carried over) | 78 (73.6%) | **74** | 22 (20.8%) |
| 8 Oct | 99 (incl. 8 carried over) | 57 (57.6%) | **62** | 32 (32.3%) — refusals at Bambu, Mambasa, Mangala, Fataki, Mandima |
| 9 Oct | 91 (incl. 10 carried over) | 57 (62.6%) | **63** | 26 (28.6%) — resistance at Komanda, Nyankunde, Mongbwalu, Nia-Nia, Fataki, Mandima |
| 10 Oct | 108 (incl. 8 carried over) | 70 (64.8%) | *(not published)* | 23 (21.3%) — resistance at Bambu, Mangala, Mandima |

    Ituri swab coverage over the five published cohort days
        = (65 + 69 + 74 + 62 + 63) / (96 + 100 + 106 + 99 + 91) = 333 / 492 = **67.68%**
        (week 40: 269 / 401 = 67.08%)  ⇒ **+0.6 points — flat**
    North Kivu: INSP/WHO record 44 and 45 bodies swabbed against 44 and 45 alerts on 4 and 5 October, and
        `context_summary.json` line 15478 states that over 7–10 October "in North Kivu … swabbing recorded no
        failure at all" ⇒ take **0.97** (the same conservative value as prior rounds; the record would support 0.98)

    death-weighted national post-mortem coverage, using the cohort week's death shares (§2c)
        Ituri 106/188 = 0.5638 ; North Kivu 70/188 = 0.3723 ; others 12/188 = 0.0638
        = 0.5638 × 0.6768 + 0.3723 × 0.97 + 0.0638 × 0.60
        = 0.38157 + 0.36113 + 0.03828 = **0.78098 → 0.781**
        (week 40: 0.793 ; week 39: 0.768 ; week 38: 0.762)

**The small deterioration is compositional, not operational.** Ituri's own coverage was flat but its share of the
week's confirmed deaths rose 54.5% → 56.4% while North Kivu's fell 41.7% → 37.2%, and North Kivu swabs essentially
every body. That is why `π_deaths` is **held at 0.86** rather than cut (§4.1).

*Other standing constraints, all in-repo:* only 49.7% of investigated suspects transferred, which WHO calls "the
principal weakness of the alert-management cascade" (line 31845); North Kivu community alerts at 40–41% of the 650
expected (line 20033); only 10–11 of North Kivu's 28 health zones transmitting their community-engagement report on
8–10 October (line 20412); the Avakubi and Zunguluka points of control of Ituri non-functional for insecurity on 9 and
10 October (line 34269); the national point-of-entry table still covering only Ituri, North Kivu and Tshopo (line
25675); Haut-Uélé's case-management data listed as internally inconsistent on each of 7–10 October (line 25675).

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation, from the CSV, with the provincial split from `npi_summary.json` line 5925 and
`context_summary.json` lines 13586 / 27044:

| day | national (CSV) | Ituri | North Kivu | others (residual) |
|---|---|---|---|---|
| 5 Oct | **890** | 366 | 417 | 107 (Tshopo 18, Bas-Uélé 29, Haut-Uélé 60) |
| 6 Oct | **1 066** | *(not published; pro-rated 415)* | *(pro-rated 506)* | *(145)* |
| 7 Oct | **980** | 360 | 471 | 149 |
| 8 Oct | **950** | 316 | 523 | 111 |
| 9 Oct | **946** | 316 | 523 | 107 |
| 10 Oct | **945** | 336 | 501 | 108 |

(6 October is pro-rated at the mean of the 5 and 7 October provincial shares: Ituri (0.4112 + 0.3673)/2 = 0.3893,
North Kivu (0.4685 + 0.4806)/2 = 0.4746.)

Suspect-only stock, using the standing suspect shares (Ituri **0.60**, North Kivu **0.82**, others blended **0.60**):

     5 Oct : 366×.60 = 219.6 + 417×.82 = 341.9 + 107×.60 =  64.2 = 625.7
     6 Oct : 415×.60 = 249.0 + 506×.82 = 414.9 + 145×.60 =  87.0 = 750.9
     7 Oct : 360×.60 = 216.0 + 471×.82 = 386.2 + 149×.60 =  89.4 = 691.6
     8 Oct : 316×.60 = 189.6 + 523×.82 = 428.9 + 111×.60 =  66.6 = 685.1
     9 Oct : 316×.60 = 189.6 + 523×.82 = 428.9 + 107×.60 =  64.2 = 682.7
    10 Oct : 336×.60 = 201.6 + 501×.82 = 410.8 + 108×.60 =  64.8 = 677.2

    mean suspect stock over the six cohort days = 4 113.2 / 6 = **685.53**   (week 40: 568.26 ⇒ **+20.6%**)
    mean daily inflow (validated suspects), with Ituri imputed on 8 and 10 October at its
      average contribution on reporting days (492.75 − 290.0 = 202.75/day):
      8 Oct ≈ 270 + 203 = 473 ; 10 Oct ≈ 310 + 203 = 513
      Σ ≈ 498 + 494 + 506 + 473 + 473 + 513 = 2 957 ⇒ **492.83 / day**

    mean residence = 685.53 / 492.83 = 1.3910 d  ⇒ take **1.40 d**
        (prior rounds 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → **1.40**)

**The lab/isolation leg lengthened by 0.05 d**, and for a transparent reason: the suspect *stock* rose 20.6% while
the *inflow* rose only 17.4%. Two alternatives bracket it: using laboratory throughput (415.5/day) as the service rate
gives 685.53 / 415.50 = **1.65 d**; using North Kivu's own published confirmed/suspect split of 5 October
(417 patients = 139 confirmed + 278 suspected, i.e. 0.667 rather than the 0.82 convention) throughout gives a mean
stock of 610.53 and **1.24 d**. Honest range **1.24–1.65 d**; I keep **1.40 d**, the value the standing convention
produces, and flag the alternatives in §6.6. (The 6 October national figure of 1 066 is an outlier; excluding it the
mean stock is 672.5 and the residence 1.36 d, so the result does not hinge on the pro-rating.)

North Kivu ran at 84–95% bed occupancy with **148–156 patients (31–33%) cared for in establishments that are not
treatment or transit centres** on each of 7–10 October, while Ituri used only 30.6–35.5% of its 1 015 beds
(`context_summary.json` lines 13586, 27044).

### 3.5 Right-truncation flags, explicit

- **A WHO weekly now covers the previous cohort week** (external situation report 21, data as of 4 October 2026) and
  agrees with INSP on all five checkable figures (§3.1). **No WHO weekly covers the cohort week itself**; greps for
  "data as of 11 October 2026" and "external situation report 22" across `data/` return nothing. So week 41 still
  rests on INSP dailies alone, but week 40 — the immediately preceding anchor week — is now externally validated.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4582, carried since WHO 17): national
  trends "should be interpreted cautiously given **reporting delays and retrospective data reconciliation**", and
  "where fatal infections are more consistently ascertained than non-fatal ones, a reduction in reported cases without
  a corresponding reduction in deaths … may reflect differences in case ascertainment, reporting delays or the lag
  between case detection and death rather than a true decline in transmission."
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete" (line 4582). WHO likewise "marks the most recent
  epidemiological week in its curve as incomplete because of reporting delays".
- **WHO reads the latest week as a rebound, not a continuation of the decline**: "both cases and deaths increased
  again during the latest week and the seven-day moving average rose again in early October after declining through
  the second half of September" (line 21826).
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%** (line 4582). Roughly **one confirmed
  case in five still never acquires an onset date**. The mortality pyramid stood at **864 of the confirmed deaths
  (58.1% of the 1 487 at 27 July)** — the structural reason death *attribution* drags behind death *confirmation*.
- **Onset→death median 8 days** (WHO, `context_summary.json` line 24891, still the newest such figure in the repo):
  "a median interval of eight days from symptom onset to death, with almost half of deaths occurring within the first
  week of illness."
- **An individually documented onset→report lag** survives in the repo as a sanity check on the scale: the Buta
  (Bas-Uélé) index case had an **estimated onset of 1 August and was confirmed among the national confirmations of
  12 August** — an 11-day gap for a community death in a newly affected province (`spread_summary.json` line 20087).
- **Pillar-level reporting gaps in the cohort week itself**: Ituri absent from the alert table on 8 and 10 October;
  Sud-Ubangi absent on 8, 9 and 10 October; Mutwanga (North Kivu, 956 contacts) and Makiso-Kisangani (Tshopo)
  transmitting no follow-up report on 7 October; only 10–11 of North Kivu's 28 health zones reporting community
  engagement on 8–10 October.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the six observed cohort days = 188 / 375 = 0.5013   (week 40 full seven days 224/487 = 0.4600)
    incremental CFR on full weeks : 53.6% (w/e 9 Aug) → 57.3% → 53.6% → 52.3% → 47.1% → 46.7% (w/e 20 Sep)
                                    → 50.1% (w/e 27 Sep) → 46.0% (w/e 4 Oct) → ≈51.2% (w/e 11 Oct, 219/428)
    cumulative CFR : 48.33% (2 Oct) → 48.22% (4 Oct, 4 148/8 603) → 48.30% (10 Oct, 4 336/8 978) — flat

Community-death share of confirmed deaths, national, 5–10 October (§2c):

    community : 20 + 17 + 26 + 14 + 30 + 13 = 120
    total     : 30 + 27 + 37 + 33 + 40 + 21 = 188
    share     : 120 / 188 = 0.6383  ⇒ take **0.638**
    (week 40 matched Mon–Fri 108/156 = 0.692 ; prior rounds 0.641 → 0.621 → 0.603 → 0.683 → 0.68 → 0.62)

    community deaths / day (matched Mon–Fri) : week 40  108/5 = 21.6  →  week 41  107/5 = 21.4   (−0.9%)
    intra-CTE deaths / day                   : week 40   48/5 =  9.6  →  week 41   60/5 = 12.0   (+25.0%)

The community share fell 5.4 points while death-weighted post-mortem coverage fell only 1.2 points (§3.3), so most of
the shift is a real move of mortality inside the treatment centres — which, mechanically, **shortens** the death delay
distribution.

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds):

    post-mortem-confirmed (community deaths)         : 120 / 375 = 0.32000   (prior round 0.3313)
    confirmed alive, then died in a treatment centre :  68 / 375 = 0.18133   (prior round 0.1472)
    confirmed alive and surviving                    : 187 / 375 = 0.49867   (prior round 0.5215)
                                                       (0.32000 + 0.18133 + 0.49867 = 1.00000 ✓)

Weight moved out of the longest (post-mortem) pathway and into the intra-CTE pathway.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.14 d**, a *death-weighted provincial blend* (Ituri 106 deaths = 56.38%, North Kivu 70 = 37.23%,
  others 12 = 6.38%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d, so
  slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.6768 : 1.4 − 1.3746×(0.6768 − 0.549) = 1.4 − 0.1757 = 1.2243 d
      North Kivu , coverage 0.970  : 1.4 − 1.3746×(0.970 − 0.549)  = 1.4 − 0.5787 = 0.8213 → floored at 0.90 d
                                     (outside the calibration range; a same-day-plus-transport floor)
      others     , coverage ≈0.60  : 1.4 − 1.3746×0.051 = 1.3299 d
      blend : 0.5638×1.2243 + 0.3723×0.90 + 0.0638×1.3299 = 0.6903 + 0.3351 + 0.0848 = 1.1102 d
      ⇒ take **1.14 d** (nudged up 0.03 for the North Kivu extrapolation, as in prior rounds)  [prior round 1.13 d]

- **swab → national report = 1.40 d** (§3.4).
- **contact-derived detection share ≈ 0.24**, **held unchanged for the fourth round**. For: verification 99.43% with
  the unverified stock down 92.6%; **100% of validated suspects investigated on every one of the six days**; validated
  arrivals +17.4%; contact follow-up up 2.5 points; the laboratory at 8.8% of nominal capacity; the day's positives
  equalling the day's confirmations on all six days. Against: transfers down to 49.7% ("the principal weakness of the
  alert-management cascade"); **Ituri absent from the alert and contact tables on two of the six days**; North Kivu
  contact follow-up 76–79% and its community alerts at 40–41% of expectation; 18 of the 64 affected health zones with
  no case in 21 days; four provinces filing no point-of-entry report; Africa CDC's standing cumulative linkage
  estimate of 15–20% with "transmission largely occurring outside known contact chains". The two sides remain close
  enough that holding is the honest call.

Weighted mean occurrence(onset) → national-report for **cases** (the contact-derived and late-presenter legs each
embed the lab leg, so both lengthen by the +0.05 d of §3.4: 4.08 → 4.13 and 8.455 → 8.505):

    0.32000 × 10.54 d  (community death: 8.0 onset→death + 1.14 to swab + 1.40 lab)   = 3.37280
  + 0.18133 ×  8.13 d  (late admission ≈ 6.73 d after onset, + 1.40 lab)              = 1.47421
  + 0.49867 ×  7.455 d (0.24 × 4.13 contact-derived + 0.76 × 8.505 late presenter)    = 3.71759
  = **8.56 days**       (prior round 8.52 d)

Decomposition of the +0.04 d: longer lab leg (+0.05 d at weight ≈1 ⇒ +0.050); longer death→swab leg
(+0.01 × 0.320 ⇒ +0.003); **post-mortem weight down 0.0113 at ≈2.0 d above the mean ⇒ −0.023**; intra-CTE weight up
0.0341 in place of the (shorter) surviving pathway, +0.675 d apart ⇒ +0.023. Sum ≈ +0.053; the exact weighted sum
above is 8.5646, i.e. +0.042 on the prior 8.5231.

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~64% of them, and near-simultaneous
for the treatment-centre fraction:

    core mean = 0.638 × (1.14 swab + 1.40 lab + 1.0 provincial aggregation) + 0.362 × 1.80
              = 0.638 × 3.54 + 0.362 × 1.80 = 2.2596 + 0.6511 = **2.91 d**   (prior round 2.96 d)

That 2.91 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used in
the last six rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.11 d** (prior round
4.16 d). The far tail stays heavy: the Ituri health-zone allocation block stands at **493 with zero clearance** and
has not been re-enumerated for eight days (§3.2); swab failures ran 20.8–32.3% of Ituri's safe-burial alerts on
7–10 October with resistance named at Bambu, Mambasa, Mangala, Fataki, Mandima, Komanda, Nyankunde, Mongbwalu and
Nia-Nia; the mortality pyramid stands at 58.1% against 79.1% for the onset curve; and the historical record contains
174 retrospective deaths in w/e 26 Jul, +15 late on 8 August and nine North Kivu deaths "attached retrospectively".

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 / 0.4 — unchanged in weighting, now spanning one day.** The anchor
(Sat 10 Oct) falls **one** day short of the cohort week-end (Sun 11 Oct), so "this week's report" is ambiguous:

- **A — anchor-limited, weight 0.6** (what the repo actually holds): cut-offs **10 Oct, 17, 24, 31 Oct, 7 Nov**.
  Sunday 11 October has had *no* reporting opportunity, so `F(−1) = 0` for it.
- **B — week-end convention, weight 0.4** (the week's report deemed to close on Sunday 11 October, published on
  12 October as N°151): cut-offs **11 Oct, 18, 25 Oct, 1 Nov, 8 Nov**.

Days available (occurrence day → days to each cut-off):

| occurrence day | A: h=0 | A:+1 | A:+2 | A:+3 | A:+4 | | B: h=0 | B:+1 | B:+2 | B:+3 | B:+4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 5 Oct | 5 | 12 | 19 | 26 | 33 | | 6 | 13 | 20 | 27 | 34 |
| Tue 6 Oct | 4 | 11 | 18 | 25 | 32 | | 5 | 12 | 19 | 26 | 33 |
| Wed 7 Oct | 3 | 10 | 17 | 24 | 31 | | 4 | 11 | 18 | 25 | 32 |
| Thu 8 Oct | 2 | 9 | 16 | 23 | 30 | | 3 | 10 | 17 | 24 | 31 |
| Fri 9 Oct | 1 | 8 | 15 | 22 | 29 | | 2 | 9 | 16 | 23 | 30 |
| Sat 10 Oct | 0 | 7 | 14 | 21 | 28 | | 1 | 8 | 15 | 22 | 29 |
| Sun 11 Oct | −1 | 6 | 13 | 20 | 27 | | 0 | 7 | 14 | 21 | 28 |

The `horizon_week_ending` recorded in the CSV is always `current_week_ending + 7k` (18, 25 Oct, 1, 8 Nov), i.e. the
convention-B calendar; convention A shifts the *evaluation* cut-off one day earlier within each of those weeks.

**Within-week occurrence weights — uniform, with the sensitivity stated.** For the first time both growth readings sit
below 1.0 (week-on-week 0.8789, 21-day weekly equivalent 0.9263), so the "signals bracket 1.0" justification of prior
rounds has lapsed. I keep uniform weights anyway, for three reasons: (i) both readings are measured on *notification*
dates, which already embed the delay being estimated, so they are not a clean statement about occurrence-date trend;
(ii) on matched Mon–Fri windows the two metrics disagree in sign (cases −4.6%, deaths +7.1%); (iii) WHO explicitly
reads the latest week as a **rebound** ("both cases and deaths increased again during the latest week and the
seven-day moving average rose again in early October", §3.5). So:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

**Sensitivity, computed by hand.** Weighting the seven days by the observed −12.1% weekly decline (daily factor
0.8789^(1/7) = 0.98174) gives w = (0.15088, 0.14813, 0.14542, 0.14276, 0.14015, 0.13759, 0.13508) for Mon…Sun and
raises horizon-0 completeness from 0.1154857 to 0.118915 on the blend, i.e. the case headline would fall
0.915 → **0.912**. The effect is ≈ **−0.003** and one-sided, so the published headline is, if anything, marginally
conservative.

**`π`.** `π_cases = 0.74` (**up one point**) and `π_deaths = 0.86` (**held**).

`π_cases` is restored because the ascertainment arithmetic turned favourable:

- For: **sample volume +4.6% (391.4 → 409.6/day) with positivity down 16.66% → 15.19%** — testing broadening, not
  concentrating (§3.3); **alert verification 90.0% → 99.43% with the unverified stock down 1 224 → 90**, cutting the
  implied pending queue from 10.7% to **0.6% of the week's confirmations**; **100% of validated suspects investigated
  on every one of the six days**; validated arrivals +17.4%; contact follow-up +2.5 points to 81.67%; **WHO external
  situation report 21 reproduces the INSP weekly increment, the cumulative totals and the 21-day ratio exactly**,
  restoring the independent check that lapsed last round; zero retrospective additions on both metrics on all six
  published days (twelfth consecutive week on cases); the day's lab positives equalling the day's confirmations 6/6;
  the laboratory at 8.8% of nominal capacity.
- Against: **Ituri, holding ~75% of cumulative cases, transmitted no alert or contact data on 8 and 10 October** and
  Sud-Ubangi none on 8–10 October; **transfers of investigated suspects fell to 49.7%**, which WHO names the principal
  weakness of the cascade; **validated arrivals (≈493/day) exceed samples analysed (415.5/day) by 19% and the suspect
  stock grew 20.6%**, lengthening the residence time 1.35 → 1.40 d; North Kivu contact follow-up 76–79% and community
  alerts at 40–41% of expectation; 18 of 64 affected health zones silent for 21 days; four provinces filing no
  point-of-entry report; two Ituri crossings closed for insecurity.

Net: **0.74**, i.e. one point. The sign of this indicator has now reversed in four consecutive rounds
(0.74 → 0.72 → 0.74 → 0.73 → 0.74), which is itself evidence that it should be damped rather than chased
(uncertainty 3).

`π_deaths` is **held at 0.86** despite the death-weighted post-mortem coverage slipping:

    Ituri 106 deaths (56.4%) at 67.68% coverage ; North Kivu 70 (37.2%) at ≈97% ; others 12 (6.4%) at ≈60%
    death-weighted national coverage = 0.5638×0.6768 + 0.3723×0.97 + 0.0638×0.60 = 0.781
    (week 40: 0.793 ; week 39: 0.768 ; week 38: 0.762)

The slip is **compositional** — Ituri's own coverage was flat at 67.7% and North Kivu recorded no swab failure at all;
the national number moved only because deaths shifted back towards Ituri. Cutting `π_deaths` on a province-mix shift
would be reading a denominator change as an ascertainment deterioration.

Implied true CFR = 48.30% × 0.74 / 0.86 = **41.6%** (prior rounds 41.0%, 41.6%, 40.8%, 41.5%, 41.5%, 41.5%, 42.0%,
41.9%, 40.8%). INSP's own reading — high lethality "compatible with late detection of cases and under-notification of
less severe forms" — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.56 d, `π = 0.74`** (the prior round's CDF time-*stretched* by 8.5646/8.5231 = 1.00433, i.e.
`F_new(d) = F_old(0.99569 d)`, which preserves its shape; `F(9)` set to .529 so the median lands at 8.561; the far
tail **held** at F(34) = **.971**):

    F(0)=.012 F(1)=.034 F(2)=.072 F(3)=.128 F(4)=.187 F(5)=.249 F(6)=.316 F(7)=.390 F(8)=.463 F(9)=.529
    F(10)=.587 F(11)=.639 F(12)=.683 F(13)=.721 F(14)=.753 F(15)=.782 F(16)=.807 F(17)=.828 F(18)=.848
    F(19)=.864 F(20)=.879 F(21)=.892 F(22)=.903 F(23)=.913 F(24)=.922 F(25)=.929 F(26)=.936 F(27)=.943
    F(28)=.949 F(29)=.954 F(30)=.959 F(31)=.963 F(32)=.967 F(33)=.969 F(34)=.971

(Median: 8 + (.500 − .463)/(.529 − .463) = 8 + .037/.066 = **8.561 d** ✓; peak increment .074 at d = 7.)
The far tail is held rather than raised despite a twelfth clean week and the restored WHO agreement, because the
epicentre's pillar reporting failed on two of the six cohort days and 18 of 64 affected health zones were silent for
21 days.

**Death CDF (DRC), median 4.11 d, `π = 0.86`, far tail F(34) = .958** (prior CDF time-compressed by
4.11/4.164 = 0.98703, i.e. `F_new(d) = F_old(1.01314 d)`; the far tail is **held** at .958, because the Ituri
allocation block stands at 493 with zero clearance and has gone un-enumerated for eight days):

    F(0)=.043 F(1)=.143 F(2)=.269 F(3)=.387 F(4)=.493 F(5)=.560 F(6)=.615 F(7)=.661 F(8)=.699 F(9)=.732
    F(10)=.759 F(11)=.783 F(12)=.804 F(13)=.821 F(14)=.837 F(15)=.851 F(16)=.863 F(17)=.874 F(18)=.884
    F(19)=.894 F(20)=.901 F(21)=.908 F(22)=.915 F(23)=.921 F(24)=.927 F(25)=.931 F(26)=.935 F(27)=.939
    F(28)=.943 F(29)=.947 F(30)=.950 F(31)=.953 F(32)=.956 F(33)=.957 F(34)=.958

(Median: 4 + (.500 − .493)/(.560 − .493) = 4 + .007/.067 = **4.104 d** ✓; mode at d = 2, peak increment .126;
F(34) = .958 against .971 for cases — the deliberately heavier far tail forced by the allocation block and the
swab-failure clusters.)

### 4.2 Worked arithmetic — DRC cases

Convention **A** (cut-offs 10, 17, 24, 31 Oct, 7 Nov; Sunday 11 October contributes F = 0 at h = 0):

    h=0 (d = 5,4,3,2,1,0,−1) : .249+.187+.128+.072+.034+.012+0  = 0.682 ⇒ 0.0974286
    +1  (d = 12…6)           : .683+.639+.587+.529+.463+.390+.316 = 3.607 ⇒ 0.5152857
    +2  (d = 19…13)          : .864+.848+.828+.807+.782+.753+.721 = 5.603 ⇒ 0.8004286
    +3  (d = 26…20)          : .936+.929+.922+.913+.903+.892+.879 = 6.374 ⇒ 0.9105714
    +4  (d = 33…27)          : .969+.967+.963+.959+.954+.949+.943 = 6.704 ⇒ 0.9577143

Convention **B** (cut-offs 11, 18, 25 Oct, 1 Nov, 8 Nov):

    h=0 (d = 6…0)            : .316+.249+.187+.128+.072+.034+.012 = 0.998 ⇒ 0.1425714
    +1  (d = 13…7)           : .721+.683+.639+.587+.529+.463+.390 = 4.012 ⇒ 0.5731429
    +2  (d = 20…14)          : .879+.864+.848+.828+.807+.782+.753 = 5.761 ⇒ 0.8230000
    +3  (d = 27…21)          : .943+.936+.929+.922+.913+.903+.892 = 6.438 ⇒ 0.9197143
    +4  (d = 34…28)          : .971+.969+.967+.963+.959+.954+.949 = 6.732 ⇒ 0.9617143

Blend 0.6 A + 0.4 B:

    h=0 : 0.6×0.0974286 + 0.4×0.1425714 = 0.0584571 + 0.0570286 = 0.1154857
    +1  : 0.6×0.5152857 + 0.4×0.5731429 = 0.3091714 + 0.2292571 = 0.5384286
    +2  : 0.6×0.8004286 + 0.4×0.8230000 = 0.4802571 + 0.3292000 = 0.8094571
    +3  : 0.6×0.9105714 + 0.4×0.9197143 = 0.5463429 + 0.3678857 = 0.9142286
    +4  : 0.6×0.9577143 + 0.4×0.9617143 = 0.5746286 + 0.3846857 = 0.9593143

Multiply by `π = 0.74` to get cumulative completeness of the cohort:

    h=0 : 0.1154857 × .74 = 0.0854594  ⇒ unreported = 1 − 0.0855 = **0.915**
    +1  : 0.5384286 × .74 = 0.3984372
    +2  : 0.8094571 × .74 = 0.5989983
    +3  : 0.9142286 × .74 = 0.6765292
    +4  : 0.9593143 × .74 = 0.7098926

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3984372 − 0.0854594 = 0.3129778 → **0.313**
    +2 : 0.5989983 − 0.3984372 = 0.2005611 → **0.201**
    +3 : 0.6765292 − 0.5989983 = 0.0775309 → **0.078**
    +4 : 0.7098926 − 0.6765292 = 0.0333634 → **0.033**
    Σ late = 0.625 ; residual at +4 = 0.915 − 0.625 = **0.290**
    (model value 1 − 0.7098926 = 0.2901 ✓; the CSV carries the coherent chain, 0.290)

    still_unreported : +1 0.915 − 0.313 = 0.602 ; +2 0.915 − 0.514 = 0.401 ;
                       +3 0.915 − 0.592 = 0.323 ; +4 0.915 − 0.625 = 0.290

Of the 0.290: `1 − π = 0.260` is the permanent component and ≈**0.030** is still in the pipeline beyond four weeks.

**Convention decomposition of the headline — the key number of this round.** On convention B alone the horizon-0
figure would be 1 − 0.74 × 0.1425714 = **0.894**; on convention A alone, 1 − 0.74 × 0.0974286 = **0.928**. Last round
those two values were 0.895 (B) and 0.955 (A). **On the like-for-like week-end convention the case headline is flat,
0.895 → 0.894**; the blended headline falls 0.931 → 0.915 **because the anchor is one day short rather than two**,
which is worth 0.027 to convention A alone. Any reader comparing rounds should compare the B column, not the blend.

### 4.3 Worked arithmetic — DRC deaths

Convention **A**:

    h=0 (d = 5,4,3,2,1,0,−1) : .560+.493+.387+.269+.143+.043+0  = 1.895 ⇒ 0.2707143
    +1  (d = 12…6)           : .804+.783+.759+.732+.699+.661+.615 = 5.053 ⇒ 0.7218571
    +2  (d = 19…13)          : .894+.884+.874+.863+.851+.837+.821 = 6.024 ⇒ 0.8605714
    +3  (d = 26…20)          : .935+.931+.927+.921+.915+.908+.901 = 6.438 ⇒ 0.9197143
    +4  (d = 33…27)          : .957+.956+.953+.950+.947+.943+.939 = 6.645 ⇒ 0.9492857

Convention **B**:

    h=0 (d = 6…0)            : .615+.560+.493+.387+.269+.143+.043 = 2.510 ⇒ 0.3585714
    +1  (d = 13…7)           : .821+.804+.783+.759+.732+.699+.661 = 5.259 ⇒ 0.7512857
    +2  (d = 20…14)          : .901+.894+.884+.874+.863+.851+.837 = 6.104 ⇒ 0.8720000
    +3  (d = 27…21)          : .939+.935+.931+.927+.921+.915+.908 = 6.476 ⇒ 0.9251429
    +4  (d = 34…28)          : .958+.957+.956+.953+.950+.947+.943 = 6.664 ⇒ 0.9520000

Blend 0.6 A + 0.4 B, then × `π = 0.86`:

    h=0 : 0.6×0.2707143 + 0.4×0.3585714 = 0.3058571 → ×.86 = 0.2630371 ⇒ unreported = **0.737**
    +1  : 0.6×0.7218571 + 0.4×0.7512857 = 0.7336286 → ×.86 = 0.6309206
    +2  : 0.6×0.8605714 + 0.4×0.8720000 = 0.8651429 → ×.86 = 0.7440229
    +3  : 0.6×0.9197143 + 0.4×0.9251429 = 0.9218857 → ×.86 = 0.7928217
    +4  : 0.6×0.9492857 + 0.4×0.9520000 = 0.9503714 → ×.86 = 0.8173194

    late : +1 0.6309206 − 0.2630371 = 0.3678835 → **0.368**
           +2 0.7440229 − 0.6309206 = 0.1131023 → **0.113**
           +3 0.7928217 − 0.7440229 = 0.0487988 → **0.049**
           +4 0.8173194 − 0.7928217 = 0.0244977 → **0.024**
    Σ late = 0.554 ; residual at +4 = 0.737 − 0.554 = **0.183**
    (model value 1 − 0.8173194 = 0.1827 ✓)

    still_unreported : +1 0.737 − 0.368 = 0.369 ; +2 0.737 − 0.481 = 0.256 ;
                       +3 0.737 − 0.530 = 0.207 ; +4 0.737 − 0.554 = 0.183

Of the 0.183: 0.140 permanent (`1 − π`) + ≈**0.043** slow pipeline.
Convention decomposition: B alone gives 1 − 0.86 × 0.3585714 = **0.692** (last round 0.694); A alone gives
1 − 0.86 × 0.2707143 = **0.767** (last round 0.838). **Death-side completeness of the newest cohort is flat week on
week on the like-for-like convention**; the blended fall 0.780 → 0.737 is the recovered day.

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by two things:

- a **level** `U` — the fraction of the cohort not reported by `current_week_ending`; and
- a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* that arrive in weeks +1…+4, with `Σc ≤ 1`.

Then, identically on every path,

    late_+k  = U · c_k                        and        still_+k = U · (1 − Σ_{j≤k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile, the four shares
are driven by one common speed factor plus bar-specific noise. Independence is the honest reading: the level is driven
mainly by the occurrence-vs-notification convention, by the A/B publication convention and by `π`, whereas the speed
is driven by the pipeline (alert verification, specimen transport, swab coverage, security). Assuming them comonotone
instead would artificially *narrow* the late bars, because level and share variation would cancel.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.342219, 0.219303, 0.084776, 0.036481) , Σ = 0.682779 , residual share s4 = 0.317221
             check 0.915 × (0.3422, 0.2193, 0.0848, 0.0365, 0.3172) = (0.313, 0.201, 0.078, 0.033, 0.290) ✓
    deaths : c = (0.499189, 0.153470, 0.066216, 0.033242) , Σ = 0.752117 , residual share s4 = 0.247883
             check 0.737 × (0.4992, 0.1535, 0.0662, 0.0332, 0.2479) = (0.368, 0.113, 0.049, 0.024, 0.183) ✓

Cumulative residual shares: cases s = (0.657781, 0.438478, 0.353702, 0.317221);
deaths s = (0.500811, 0.347341, 0.281125, 0.247883).

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.500, 0.230, 0.048, 0.019) , s = (0.500, 0.270, 0.222, 0.203)
           SLOW : c = (0.215, 0.178, 0.126, 0.067) , s = (0.785, 0.607, 0.481, 0.414)
    deaths FAST : c = (0.635, 0.158, 0.038, 0.017) , s = (0.365, 0.207, 0.169, 0.152)
           SLOW : c = (0.370, 0.142, 0.096, 0.055) , s = (0.630, 0.488, 0.392, 0.337)

The FAST case rests on: the unverified-alert queue at **90 alerts ⇒ ≈2 implied pending confirmations, 0.6% of the
week** — the lowest of the series; **100% of validated suspects investigated on every cohort day**; the day's lab
positives equalling the day's confirmations 6/6; **Ituri's 8 October reporting deficit fully recovered on 9 October**
(20 then 47 cases, against a 31.5 mean); the laboratory at 8.8% of nominal capacity; twelve weeks with no
retrospective revision; and WHO ESR 21 reproducing the previous week's totals exactly. The SLOW case rests on: the
epicentre's complete absence from the alert and contact tables on 8 and 10 October (and Sud-Ubangi's on 8–10 October);
validated arrivals exceeding samples analysed by 19% with the suspect stock up 20.6% and residence time lengthening
to 1.40 d; only 49.7% of investigated suspects transferred; Ituri swab failures of 20.8–32.3% with named resistance
clusters; the Ituri allocation block at 493, un-enumerated for eight days; contact follow-up at 81.7% against a 95%
target; two Ituri crossings closed for insecurity; and **no WHO weekly covering the cohort week itself**.

Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.215, 0.500],
`c2` to [0.162, 0.300], `c3` to [0.048, 0.150], `c4` to [0.017, 0.074], `s1`…`s4` to [0.495, 0.795], [0.265, 0.615],
[0.215, 0.490], [0.195, 0.425]; death `c1` to [0.365, 0.645], `c2` to [0.105, 0.222], `c3` to [0.035, 0.103],
`c4` to [0.015, 0.054], `s1`…`s4` to [0.358, 0.640], [0.200, 0.495], [0.165, 0.400], [0.148, 0.345].

**Level ranges.** Cases `U` 90% CI **[0.838, 0.962]**; deaths `U` 90% CI **[0.608, 0.848]**. Both are **narrower than
last round** in absolute width (0.124 against 0.128 for cases; 0.240 against 0.235 for deaths — the death width is
essentially unchanged in relative terms) and both comfortably contain their own pure A- and B-convention values (cases
0.928 / 0.894; deaths 0.767 / 0.692), which is the main thing they have to do. The lower tails are deliberately
stretched towards the *notification-date* reading of the cohort (under which horizon-0 truncation would collapse to
the aggregation leg alone, ≈0.10–0.16), but not all the way, because the published quantity is defined on occurrence.
The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)`, this is done directly on the
log-ratios:

    L(U_cases)  : down ln(0.915/0.838) = 0.087899 ;  up ln(0.962/0.915) = 0.050099
    L(U_deaths) : down ln(0.737/0.608) = 0.192424 ;  up ln(0.848/0.737) = 0.140293
    lo90 = median · exp(−√(L_U,down² + L_c,down²))   hi90 = median · exp(+√(L_U,up² + L_c,up²))

Worked example, **case `late_+1`**: median 0.915 × 0.342219 = 0.3130.

    L_c,down = ln(0.342219/0.215) = ln(1.591716) = 0.464808
    L_c,up   = ln(0.500/0.342219) = ln(1.461053) = 0.379158
    L_down   = √(0.087899² + 0.464808²) = √(0.0077262 + 0.2160464) = √0.2237726 = 0.473046
    L_up     = √(0.050099² + 0.379158²) = √(0.0025099 + 0.1437608) = √0.1462707 = 0.382454
    lo90 = 0.3130 · e^(−0.473046) = 0.3130 × 0.62310 = **0.195**
    hi90 = 0.3130 · e^(+0.382454) = 0.3130 × 1.46588 = **0.459**

Worked example, **death `still_+2`**: median 0.737 × 0.347341 = 0.256.

    L_s,down = ln(0.347341/0.200) = 0.552198 ; L_s,up = ln(0.495/0.347341) = 0.354261
    L_down   = √(0.192424² + 0.552198²) = √0.3419496 = 0.584765
    L_up     = √(0.140293² + 0.354261²) = √0.1451830 = 0.381028
    lo90 = 0.256 × e^(−0.584765) = 0.256 × 0.55724 = **0.143**
    hi90 = 0.256 × e^(+0.381028) = 0.256 × 1.46379 = **0.375**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.838 | 0.915 | 0.962 |
| cases | late +1 / +2 / +3 / +4 | 0.195 / 0.146 / 0.044 / 0.015 | 0.313 / 0.201 / 0.078 / 0.033 | 0.459 / 0.276 / 0.138 / 0.068 |
| cases | still +1 / +2 / +3 / +4 | 0.447 / 0.241 / 0.195 / 0.177 | 0.602 / 0.401 / 0.323 / 0.290 | 0.732 / 0.565 / 0.449 / 0.390 |
| deaths | unreported_this_week | 0.608 | 0.737 | 0.848 |
| deaths | late +1 / +2 / +3 / +4 | 0.255 / 0.074 / 0.025 / 0.011 | 0.368 / 0.113 / 0.049 / 0.024 | 0.493 / 0.168 / 0.078 / 0.041 |
| deaths | still +1 / +2 / +3 / +4 | 0.251 / 0.143 / 0.117 / 0.106 | 0.369 / 0.256 / 0.207 / 0.183 | 0.489 / 0.375 / 0.303 / 0.262 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median − w_X · (median − lo90)      hi_X = median + w_X · (hi90 − median)

e.g. case `unreported_this_week`: median − lo90 = 0.077, hi90 − median = 0.047, so
lo50 = 0.915 − 0.4100×0.077 = 0.883 and hi50 = 0.915 + 0.4100×0.047 = 0.934; every other CSV cell is the same two
multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and approximately
for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the non-increasing-in-k and
`≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile levels (§7). Because each column
is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k (and likewise on the high side), monotonicity
in k at the two endpoints implies it at every intermediate level.

**What changed relative to last round's intervals.** Case `late_+1` narrows from 90% CI [0.175, 0.453] to
[0.195, 0.459] (a 31% narrower lower tail relative to the median) and `late_+2` from [0.143, 0.294] to
[0.146, 0.276]; the case headline narrows from [0.845, 0.973] to [0.838, 0.962] around a lower median; the death
headline moves from [0.650, 0.885] to [0.608, 0.848], again around a lower median. The narrowing of the `+1`/`+2`
case bars is earned by three things: the 30 September verification collapse was **worked off** (the stock fell from
1 224 to 90 and verification ran at 100% on five of six cohort days), investigation reached 100% on every day, and
**WHO ESR 21 restored the independent weekly cross-check and agreed with INSP at every checkable figure**. The
narrowing is deliberately modest because Ituri's alert and contact pillars failed twice inside the cohort week.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.737) than for cases (0.915) because for ~64% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.40-day laboratory leg) and for the other ~36% the
death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom
onset, ~8.6 days before it reaches the national count. But *relative to what is still missing*, death attribution
still drags longer: once the permanent floor is removed, **0.043 of the 0.183 death residual (23%)** is live pipeline
against **0.030 of the 0.290 case residual (10%)**, and the death CDF reaches only 0.958 at 34 days against 0.971 for
cases. The forcing evidence is the Ituri allocation block (**493 unallocated treatment-centre deaths, up from 408 on
8 September with zero clearance, and un-enumerated for the whole cohort week**); Ituri swab failures of 20.8–32.3% on
7–10 October; and a mortality pyramid 58.1% complete against 79.1% for the onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.085, 0.313, 0.201, 0.078, 0.033, ≈0.030 beyond)`; `Σ q = 0.740 = π` ✓.
Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series, and
`Report_t ≈ 428` (§3.1, six observed days plus the projected Sunday).

    g = 0.8789 (INSP week-on-week, §3.1):
        g^−k = 1.137786, 1.294557, 1.472931, 1.675886, 1.906800
        Σ q_k g^−k = 0.085 + 0.356127 + 0.260206 + 0.114889 + 0.055304 + 0.057204 = 0.928730
        ⇒ N_cases ≈ 428 / 0.928730 = 461

    g = 0.9263 (INSP 21-day comparison, −20.5% ⇒ 0.7949^(1/3)):
        g^−k = 1.079585, 1.165503, 1.258252, 1.358386, 1.466501
        Σ q_k g^−k = 0.085 + 0.337910 + 0.234266 + 0.098144 + 0.044827 + 0.043995 = 0.844142
        ⇒ N_cases ≈ 428 / 0.844142 = 507

    geometric-mean g = √(0.8789 × 0.9263) = √0.814115 = 0.902283 :
        Σ q_k g^−k = 0.085 + 0.346899 + 0.246896 + 0.106187 + 0.049791 + 0.050167 = 0.884940
        ⇒ N_cases ≈ 428 / 0.884940 = 484

    ⇒ central **N_cases(5–11 Oct) ≈ 485**, plausible range **460–510**.

| DRC cases | fraction | ≈ count (N ≈ 485) |
|---|---|---|
| in this week's report | 0.085 | ~41 |
| late at +1 (w/e 18 Oct) | 0.313 | ~152 |
| late at +2 (w/e 25 Oct) | 0.201 | ~97 |
| late at +3 (w/e 1 Nov) | 0.078 | ~38 |
| late at +4 (w/e 8 Nov) | 0.033 | ~16 |
| **still missing after +4** | **0.290** | **~141** (~126 permanent + ~15 pipeline) |

Sum check: 41 + 152 + 97 + 38 + 16 + 141 = 485 ✓. Note the week's *report* carries ~428 confirmations while only ~41
of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is the
whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.
**The range is much tighter than last round's** (460–510 against 540–825) because the two growth signals now agree
(0.879 vs 0.926, against 1.188 vs 0.922 last round); this column remains the most fragile in the file.

**Deaths.** `q = (0.263, 0.368, 0.113, 0.049, 0.024, ≈0.043 beyond)`; `Σ q = 0.860 = π` ✓. `Report_t ≈ 219`.

    g = 0.9777 (INSP week-on-week): Σ q_k g^−k = 0.263 + 0.376394 + 0.118213 + 0.052430 + 0.026266 + 0.048132
        = 0.884435 ⇒ N ≈ 219 / 0.884435 = 248
    g = 0.9329 (INSP deaths −18.8% over 21 days ⇒ 0.8120^(1/3)):
        Σ q_k g^−k = 0.263 + 0.394469 + 0.129840 + 0.060352 + 0.031686 + 0.060855 = 0.940202
        ⇒ N ≈ 219 / 0.940202 = 233
    geometric-mean g = √(0.9777 × 0.9329) = 0.955038 : Σ = 0.911439 ⇒ N ≈ 219 / 0.911439 = 240
    Cross-check via the ascertainment-corrected CFR: 41.6% applied to a cohort roughly one week earlier
    (week 40 re-solved with this round's q and g_geo: 487 / 0.884940 ≈ 550) gives 0.416 × 550 ≈ 229.
    Take **N_deaths ≈ 240 (range 230–250)**.

Then on-time ~63; late +1 ~88, +2 ~27, +3 ~12, +4 ~6 (~133 late in total); still missing after +4 ~44
(~34 permanent + ~10 pipeline). Sum check: 63 + 88 + 27 + 12 + 6 + 44 = 240 ✓.

**Note against the prior round.** Last week's file gave a central `N_cases(28 Sep – 4 Oct) ≈ 675` (range 540–825) from
a projected 455 notifications. The week actually closed at **487** notifications (projection 6.6% low), and re-solving
it with this round's `q` and `g_geo = 0.902283` gives 487 / 0.884940 ≈ **550** — so the prior central was ≈23% high,
after being ≈27% low the round before. The whole of the swing is the growth term flipping sign again (g_geo 1.046 →
0.902). None of these count columns is a forecast; they are order-of-magnitude context only, and their instability is
exactly why they are kept out of the CSV.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-10-06 v2, cohort week 40) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| Week 40 notifications projected ≈ 455 cases / ≈ 225 deaths from five observed days | realised **487 / 224** (errors **−6.6%** / **+0.4%**) — and the case miss is explained: the repo has **no 3 October report**, so the two-day Sat+Sun projection of 129 faced an actual 161 | day-factor device retained; only **one** day is projected this round, and the 3 October gap is documented in §2e |
| "Zero case-side retrospective revision", eleventh week | **confirmed a twelfth week**: all six published cohort days reconcile exactly on both metrics, and the day's lab positives equal the day's confirmations on all six | case far tail kept at F(34) = .971 |
| `π_cases` cut to 0.73 on sample volume **−6.1%** at positivity **+4.4 points** ("testing concentrating") | **the signal reversed again**: volume **+4.6%** at positivity **−1.5 points** | `π_cases` restored to **0.74** — one point only, because this indicator has now flipped four rounds running |
| The 30 September verification collapse left **1 132 alerts unverified** and the queue at **10.7%** of a week's confirmations; `+1`/`+2` case intervals **widened** on that basis | **the queue was worked off**: unverified stock **1 224 → 90**, verification **90.0% → 99.43%**, investigation **100% on every day**, implied pending confirmations **≈2 = 0.6%** | `+1`/`+2` case intervals **re-narrowed** (90% CI 0.175–0.453 → 0.195–0.459; 0.143–0.294 → 0.146–0.276) |
| "No WHO weekly covers the cohort or the week before it" — carried as uncertainty 5 and the main reason for widening | **WHO external situation report 21 (data as of 4 October) appeared and matches INSP exactly** on the weekly increment (487/224), the cumulative (8 603/4 148) and the 21-day ratio (1 345/1 674) | the external cross-check is restored; it is the single largest reason the intervals are narrowed rather than the medians moved |
| `π_deaths` held at 0.86 with death-weighted swab coverage 0.793, the gain called "compositional" | coverage slipped to **0.781**, again compositionally (Ituri's share of deaths rose, its own coverage was flat, North Kivu recorded **no swab failure at all**) | `π_deaths` **held** at 0.86 rather than cut |
| Ituri allocation block at **493** on 2 October, far tail held heavy on the assumption it is still growing | **no new enumeration in the cohort week** — eight days dark, exactly as it was 24 days dark before reappearing at +85 | death far tail **held** at F(34) = .958 |
| Lab/isolation leg 1.35 d, flagged as "the input most likely to be revised next round" | suspect stock **+20.6%** against inflow **+17.4%** ⇒ **1.39 d** | case median 8.52 → **8.56 d**; death median 4.16 → **4.11 d** (the latter falls because the community-death share dropped 0.692 → 0.638) |
| Two repo defects (empty `values` with an off-by-one date label in the 1 Oct fallback; N°140 superseded by N°141) | the fallback block is **repaired** (10 Oct, N°149, populated, correctly labelled); **no new supersession**; but the parser now returns `4`/`2` for every October day and GitHub was not refreshed, leaving **7 and 8 October blank** | documented in §2e; the blanks do not affect the cohort totals, which close on the 9 October cumulative |
| Anchor two days short of the week-end; headline inflated by 0.025 (cases) and 0.072 (deaths) on convention A | anchor **one** day short | blended headlines fall 0.931 → 0.915 and 0.780 → 0.737, almost entirely mechanically; the like-for-like B column is flat (0.895 → 0.894; 0.694 → 0.692) |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes counts
by *notification* date, never by occurrence date, and never revises them, so the occurrence-week cohort's fill-in is
not visible in the repo at any lag. Everything scoreable above is a test of the *inputs* to the estimate (revision
behaviour, testing direction, queue size, swab coverage, the allocation block, the weekly total against WHO), not of
the estimate itself. That is uncertainty 1 and it dominates all the others.

### 6.1–6.11 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is not revised (§3.2).
   If the cohort were defined by notification/detection date — what INSP actually tabulates day to day — horizon-0
   truncation would collapse to the aggregation leg alone (≈0.10–0.16 for both metrics). The lower 90% tails are
   deliberately stretched towards that reading (cases lo90 0.838, deaths lo90 0.608) but not all the way.
2. **The one-day anchor shortfall dominates the round-on-round move and is a pure artefact of what the repo holds.**
   The A/B blend contributes ±0.017 to the case headline (0.894 on B alone, 0.928 on A alone) and ±0.037 to the death
   headline (0.692 / 0.767) — roughly half last round's spread, because A is now evaluated only one day earlier.
   **The like-for-like comparison is the B column: 0.895 → 0.894 for cases and 0.694 → 0.692 for deaths, i.e. flat.**
   If the pipeline's data mount had reached 11 October this file's headlines would read ≈0.894 and ≈0.692.
3. **Within-week weights, and a justification that has weakened.** Uniform weights are used, but for the first time
   both growth readings are below 1.0 (0.879 and 0.926 for cases) rather than bracketing it. The justification now
   rests on the readings being measured on notification dates, on the Mon–Fri comparison disagreeing in sign between
   metrics (cases −4.6%, deaths +7.1%), and on WHO explicitly calling the latest week a rebound. Imposing the −12.1%
   weekly decline would lower the case headline by **≈0.003** (worked in §4.1). Small, one-sided, and therefore the
   published headline is marginally conservative.
4. **The epicentre's two missing pillar-reporting days are the single most consequential unresolved item.** Ituri
   transmitted no alert or contact data for 8 October and none for 10 October, and Sud-Ubangi none for 8–10 October.
   Two readings are consistent with the record: the data existed and were simply not transmitted to the national table
   (in which case nothing is lost, since Ituri's case and death line did appear), or the province's detection activity
   genuinely lapsed (in which case `π_cases` is overstated and the `+1` bar understated). The one measurement that
   bears on it — Ituri's 8 October case deficit of ~11 being more than recovered on 9 October — favours the first
   reading, which is why the medians are unmoved and only the intervals carry the doubt. This judgement is worth
   roughly ±0.01 on the case headline.
5. **No WHO weekly covers the cohort week itself.** ESR 21 stops at 4 October. Week 41 therefore rests on INSP
   dailies alone, exactly as week 40 did when it was the cohort. The difference from last round is that the
   *preceding* week is now externally validated, which is why intervals narrow rather than widen; but the cohort week
   will not be independently checkable until ESR 22.
6. **The lab/isolation leg moved again (1.35 → 1.40 d) and remains the least stable input.** The mid-August suspect
   shares (Ituri 0.60, North Kivu 0.82) are now eight weeks old; using North Kivu's own published split of 5 October
   (417 = 139 confirmed + 278 suspected, i.e. 0.667) throughout gives **1.24 d**, and using laboratory throughput
   rather than validated-suspect arrivals as the service rate gives **1.65 d**. Honest range **1.24–1.65 d**; the
   0.20 d of uncertainty is worth about ±0.004 on the case headline but about ±0.2 d on the case median. The direction
   of the change is well evidenced (stock +20.6% against inflow +17.4%); the exact magnitude is not. The 6 October
   national isolation figure of 1 066 is an unexplained spike whose provincial split is not published; excluding it
   gives 1.36 d, so the result does not hinge on the pro-rating.
7. **`π` is inferred from testing/verification arithmetic, not from a capture–recapture study.** 0.74 / 0.86 rest on
   the six-day laboratory enumeration, a death-weighted swab coverage of 0.781, 99.43% alert verification with a
   90-alert unverified stock, 100% investigation, and zero measured revision — set against contact follow-up at
   81.67%, Ituri swab coverage at 67.7%, a 49.7% transfer rate, and the epicentre's two missing pillar days. They set
   most of the `+4` residual (0.260 of 0.290 for cases, 0.140 of 0.183 for deaths). **The `+4` residual is the bridge
   to the separately estimated permanent undercount and should be reconciled against it, not read as an independent
   estimate of it.** The implied true CFR of 41.6% remains very high even for Bundibugyo and is still a warning that
   `π_deaths / π_cases` may be too close to 1.
8. **The death→swab leg depends on a provincial blend whose North Kivu term is extrapolated.** The 1.14 d used in
   §3.6 weights Ituri's 1.2243 d (67.7% coverage) against a North Kivu value floored at 0.90 d, the linear fit having
   returned 0.82 d at 97% coverage — outside the range on which the slope was estimated. Removing the floor (using
   0.82 d) would shorten the blend to 1.11 d and the death median by ≈0.02 d. The repo's statement that North Kivu
   "recorded no failure at all" over 7–10 October would support 0.98 coverage rather than the 0.97 used, which would
   shorten it marginally further; I kept 0.97 for comparability with prior rounds.
9. **Two repo-integrity defects, one of them silent.** (i) The INSP parser returns `4` cases and `2` deaths for every
   October data day; where the (unrefreshed) GitHub mirror had a value it was overridden, but for **7 and 8 October it
   did not**, leaving blank cells. The cohort totals survive only because the 9 October cumulative closes the
   three-day window exactly. (ii) **There is no report at all for data day 3 October** and the numbering skips N°142,
   so the 4 October row silently carries two days. A reader who differenced the series naively would record a
   "+102 backlog dump" on 4 October; the stated-vs-cumulative reconciliation in §2e shows it is a publication gap.
   If instead it really were a retrospective dump, the "twelve clean weeks" claim would weaken and the case far tail
   should be lower — this is the largest single interpretive risk in §3.2.
10. **Source reports continue to omit indicators intermittently** (`context_summary.json` line 34242): the
    active-health-zone count was absent from N°136 and N°140, the infected-health-worker cumulative from N°141, and
    the 27 September traveller components do not reconcile with that report's own global total. North Kivu's
    community-engagement denominator was mis-entered on 8 October (line 24151). None of these is a case or death
    count, but they indicate that the reporting chain feeding the cohort week was itself degraded.
11. **The one-day projection.** 52 of the cohort week's ≈428 cases and 31 of its ≈219 deaths are projected, not
    observed, from six Sunday ratios whose spread is wide (cases 0.710–0.980; deaths 0.839–1.293). This affects only
    §5's implied counts — the fractions in §4 are computed from the CDFs and `π` and are independent of it — and the
    projection burden is half last round's.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4).
- **Cases:** Σ late = 0.313 + 0.201 + 0.078 + 0.033 = 0.625; 0.915 − 0.625 = 0.290 = `still_+4` ✓.
  `still` = 0.602 / 0.401 / 0.323 / 0.290 = 0.915 − cumulative late (0.313 / 0.514 / 0.592 / 0.625) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.368 + 0.113 + 0.049 + 0.024 = 0.554; 0.737 − 0.554 = 0.183 = `still_+4` ✓.
  `still` = 0.369 / 0.256 / 0.207 / 0.183 = 0.737 − cumulative late (0.368 / 0.481 / 0.530 / 0.554) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.732 against cases
  `unreported_this_week` hi90 0.962 ✓ and lo90 0.447 against 0.838 ✓; deaths `still_+1` hi90 0.489 against 0.848 ✓
  and lo90 0.251 against 0.608 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4).
- Horizon week-endings 2026-10-18 / 10-25 / 11-01 / 11-08 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays).
- `anchor_date` 2026-10-10 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (8 978 / 4 336) ✓ — 2026-10-11 and 2026-10-12 have no rows, and the 2026-10-07 /
  2026-10-08 rows carry no case or death value. `current_week_ending` 2026-10-11 is the latest Sunday on or before
  `forecast_date` 2026-10-13 ✓.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced delay
  distribution was used; no laboratory, sampling, diagnostic, clinical, dosing or other operational-protocol material
  was used or reproduced — only population-level surveillance aggregates (counts, coverage rates, verification and
  transfer percentages, turnaround-relevant sample volumes and positivity).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
