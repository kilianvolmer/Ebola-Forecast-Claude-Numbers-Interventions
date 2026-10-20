# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-10-20** · information cutoff **everything committed in the repo at 2026-10-20** ·
`anchor_date` **2026-10-18** · `current_week_ending` **2026-10-18** (ISO week 42, Mon 12 Oct → Sun 18 Oct)
Companion CSV: `forecasts/future_underreporting/2026-10-20.csv` (**18 rows = DRC × 2 metrics × 9 quantities**,
full 19-column quantile header). First run for this date, so no `_v` suffix.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **12 October → 18 October 2026** *and will eventually be reported
as confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of
the four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the
permanent-undercount estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are
excluded from the denominator and estimated separately (the underreporting task).
`still_unreported_fraction` at `+4` is the bridge to that separate estimate.

**Prior.** No `prior_forecasts/` mount this session. The previous round's in-repo files —
`forecasts/future_underreporting/2026-10-13.csv` and `reasoning/2026-10-13_future-underreporting.md`
(cohort week 41, 5–11 Oct) — are treated as the mounted previous forecast and are explicitly scored in §6.0 and
revised, not copied.

**Five headline changes this round.**

1. **The anchor now lands exactly on the week-end, so the A/B publication blend disappears.** The series runs to
   **2026-10-18** (Sunday), which *is* `current_week_ending`: **all seven cohort days have had a reporting
   opportunity**, against six last round and five the round before. There is only one convention to evaluate, so the
   headline is directly comparable with last round's "B" column. **On that like-for-like basis the case headline is
   0.889 against 0.894 and the death headline 0.685 against 0.692 — essentially flat, marginally faster** (§4.2,
   §4.3). The level intervals narrow (cases 0.124 → 0.108 wide; deaths 0.240 → 0.205) purely because the ±0.017 /
   ±0.037 convention spread of last round no longer exists.
2. **My 3 October reconstruction was confirmed to the unit, and the repo backfilled the missing row.** Last round
   there was no CSV row for data day 3 October and I inferred from the stated-vs-cumulative arithmetic that the
   unpublished N°142 must have reported **8 544**. The refreshed series now carries
   `DRC,2026-10-03,8544,4114,…` — **exactly** the inferred value. This settles the largest interpretive risk of the
   last file (publication gap, not retrospective dump) and shows the repo pipeline does recover missing days (§6.0).
3. **The 8-week-old suspect-share convention is wrong, and the cohort week finally measures it.** INSP published
   confirmed/suspected splits of the isolation stock on five province-days in week 42: Ituri **255/382, 236/363,
   273/407, 241/380** and North Kivu **295/453, 303/464** — suspect shares **0.634–0.671**, mean **0.653**, against
   the standing convention of 0.60 (Ituri) and **0.82** (North Kivu). Using the measured shares, the lab/isolation
   residence time falls **1.40 → 1.15 d** (1.25 d on the old convention). I adopt **1.20 d**. This is the single
   largest methodological change of the round and it shortens the case onset→report median by 0.20 d (§3.4, §3.6).
4. **A clean, national-scale measurement of ~1-day operational catch-up.** Saturday 17 October reported **40**
   confirmed cases — the lowest daily count since mid-September — and Sunday 18 October reported **97**, the highest
   of the series. The pair averages **68.5** against a week mean of **69.6**: the Saturday deficit was recovered in
   full the next day. The same pattern ran at the week boundary (Sat 10 Oct 64, Sun 11 Oct 88). This is the only
   *direct* in-repo measurement of backfill at sub-weekly scale and it pins the fast side of the `+1` bar (§3.3).
5. **The alert pipeline re-grew a queue and the contact pillar lost ground, while testing scaled up.** Unverified
   alerts rose **90 → 571** over the week and investigation fell from **100% to 97.8%** (81 suspects uninvestigated),
   putting the implied pending-confirmation queue at **≈26 = 5.3% of the week's confirmations** (week 41: 0.6%).
   Contact follow-up fell **81.67% → 78.97%** on a workload up ~10%. Against that, sample volume rose **+9.2%** on
   matched Mon–Fri (409.6 → 447.2/day) with positivity essentially flat (+0.47 points), and the day's laboratory
   positives equalled the day's confirmations on **7 of 7** days. Net: `π_cases` **held at 0.74**, `π_deaths`
   **held at 0.86**, and the `+1`/`+2` speed bars **widened slightly**, reversing part of last round's narrowing.

Offsetting / standing: **no WHO weekly covers either week 41 or week 42** — external situation report 21 (data as of
4 October) is still the newest, so the independent cross-check is now two weeks stale; the transfer rate of
investigated suspects fell **49.7% → 46.9%** (33.6% on 17 October); South Kivu transmitted nothing on 13–16 October
and Sud-Ubangi was absent or "not available" on 12, 15 and 16 October; North Kivu now carries a standing **safe-burial
carry-over of ~40–50 alerts per day**; and the Ituri death-allocation block stands at **493** with **no
re-enumeration for 16 days**.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation, rows to **2026-10-18**. Cohort rows 2026-10-11 … 2026-10-18 used throughout §2–§3; weekly Sunday values back to 2026-07-26 re-verified row by row for §3.1. **The 2026-10-03 row now exists (8 544 / 4 114)**, where last round it was absent; the cases/deaths cells for **2026-10-07 and 2026-10-08 are still blank** (§2e) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror **refreshed this run** (`downloaded_this_run: true`, `used_local_cache: false` on cases / deaths / recovered / isolation), `latest_date = 2026-10-16`, `latest_value` **9415 / 4536 / 2522 / 916**. `insp_fallback` `date "2026-10-18"`, `report_number "157"`, values **9552 / 4602 / 2550 / 937** (the anchor). `insp_gap_fallbacks` supply 2026-10-15 (N°154, 9348/4510) and 2026-10-17 (N°156, 9455/4561), and **still carry the spurious `"4"` / `"2"` parser values for 2026-10-07 (N°146) and 2026-10-08 (N°147)**, which the combiner again correctly refused to write. **New `github_parser_conflicts` entry for 2026-10-11: GitHub 9 066 vs parser 9 065, GitHub retained** (§2e) |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession** for a second consecutive round |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 1033): day-by-day national narrative for SitReps **N°150 → N°157** (daily new cases with provincial split, daily confirmed deaths split community / treatment-centre, cumulative totals), the explicit note that N°150's summary gives **9,065** where **"the report's narrative and health-zone table giv[e] 9,066 confirmed cases"**, and **65 of 167 affected health zones**. Ituri record (line 2061): day-by-day 11–18 Oct with provincial cumulatives and the **493 treatment-centre deaths still "to be allocated"** (dated 2 October; no newer enumeration anywhere in the file). North Kivu record (line 6245): day-by-day 11–18 Oct. Health-zone records (lines 2794, 3587, 4410, 6888, 7596, 10222, 10475) used only as consistency checks. Greps for `external situation report 22`, `data as of 11 October 2026`, `data as of 18 October 2026`, `week ending 11/18 October`, `from 5 to 11 October`, `12 to 18 October` return **nothing** |
| `data/npi-summaries/npi_summary.json` | line 903 (**alert cascade 12–18 Oct**: alerts / verified / validated / investigated / transferred, with the named reporting provinces each day); 2000 (**contact follow-up 12–18 Oct with denominators**); 2938 (**Ituri safe-burial alerts / burials / bodies swabbed / swab failures 12–18 Oct**); 3826 (**national laboratory enumeration 12–18 Oct with per-province samples, positives and living/deceased splits**, and the **26 active laboratories with >4 700 samples/day** capacity statement dated 4 October); 6125 (**patients in isolation with provincial splits and confirmed/suspected breakdowns, 12–18 Oct**); 14821 (**North Kivu burial pillar 12–18 Oct, including the carry-over stock**); 16516 (North Kivu community alerts 72.2% → 86.5% of the 650 expected) |
| `data/context-summaries/context_summary.json` | 4652 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**, the most recent onset week shaded as potentially incomplete; WHO marking its most recent epi week incomplete; the **3 066 of 3 874 = 79.1%** onset-curve completeness at 3 August; WHO's quantification of the 839/470 retrospective week to 26 July; WHO's caution that trends must be read against **reporting delays and retrospective data reconciliation**); 5731 (**contact follow-up 16 and 18 Oct with provincial rates**, 95% threshold); 15365 (mortality pyramid 864 confirmed deaths); 22899 / 31480 / 33960 / 24936 / 26535 (**pillar reporting gaps 12–18 Oct**: South Kivu silent 13–16 Oct, Sud-Ubangi absent 12/15/16 Oct, Ituri community-engagement completeness 35.7%, Haut-Uélé partial, North Kivu ambulance data 50% complete); 25696 (**onset→death median 8 days**); 33320 (transfer the "principal weakness in the cascade"); 36250 (laboratory network as of 4 October) |
| `data/pharma-summaries/pharma_summary.json` | not required: the CSV isolation column is populated for every cohort day and reconciles with the provincial splits in `npi_summary.json` line 6125 (§3.4) |

**Safety boundary.** Only population-level surveillance aggregates were taken from these files: counts, coverage
rates, verification / investigation / transfer percentages, sample *volumes* and *positivity*, bed and isolation
stocks, burial-alert and carry-over counts. No laboratory, sampling, diagnostic, clinical-management, dosing or other
operational-protocol content was retrieved, restated or used, and none is reproduced here. Several of the source
records mix such material with the epidemiological aggregate (for example the laboratory-network and
infection-prevention paragraphs); in every case only the aggregate was used and the rest ignored.

---

## 2. Frame

**a) Calendar.** 2026-09-27 was established as a Sunday in earlier rounds (day-of-year arithmetic cross-checked
against the Uganda dashboard string "Tuesday, 28 July 2026"). 27 Sep + 21 = **18 Oct**, a Sunday; 18 Oct + 2 =
20 Oct, a Tuesday, exactly as the pipeline contract states. `current_week_ending` = the latest Sunday on or before
`forecast_date` = **2026-10-18**. ISO week 42 of 2026 runs Mon **2026-10-12** → Sun **2026-10-18**; that is the
cohort.

**b) Anchor — on the week-end for the first time in this series of rounds.** The processed CSV's last row with
cumulative confirmed cases or deaths is **2026-10-18** (**9 552 / 4 602**, INSP SitRep N°157 via the `insp_fallback`
block), and the DRC record's `last_confirmed_case_date` is `"18 October 2026"`. So
`anchor_date = 2026-10-18 = current_week_ending`: **seven of the seven cohort days have had a reporting
opportunity**. `anchor` = **9 552 cumulative confirmed cases** and **4 602 cumulative confirmed deaths**. Effective
publication gap anchor → `forecast_date` = **2 days**. Consequence: the 0.6 A / 0.4 B publication blend used in every
round since late September **collapses to a single convention**, because cut-off A (anchor) and cut-off B (week-end)
are the same date. This is isolated explicitly in §4.2/§4.3 and is the main reason the level intervals narrow.

**c) Reconstructed daily series for the cohort week** (SitReps N°150–N°157; every value cross-checked against the
CSV):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE |
|---|---|---|---|---|---|---|
| Sun 11 Oct | N°150 | 9 066 ✓CSV (report says 9 065, §2e) | 88 (Ituri 56, NK 28, HU 4) | 4 381 ✓CSV | 45 | 37 + 8 |
| **Mon 12 Oct** | N°151 | **9 144** ✓CSV | **79** (Ituri 40, NK 27, HU 8, Tshopo 4) | **4 410** ✓CSV | **29** | 18 + 11 |
| **Tue 13 Oct** | N°152 | **9 212** ✓CSV | **68** (Ituri 41, NK 25, HU 2) | **4 441** ✓CSV | **31** | 20 + 11 |
| **Wed 14 Oct** | N°153 | **9 277** ✓CSV | **65** (Ituri 31, NK 28, HU 5, Tshopo 1) | **4 478** ✓CSV | **37** | 22 + 15 |
| **Thu 15 Oct** | N°154 | **9 348** ✓CSV | **71** (Ituri 41, NK 22, Tshopo 7, HU 1) | **4 510** ✓CSV | **32** | 18 + 14 |
| **Fri 16 Oct** | N°155 | **9 415** ✓CSV | **67** (Ituri 44, NK 14, HU 7, Nord-Ubangi 2) | **4 536** ✓CSV | **26** | 18 + 8 |
| **Sat 17 Oct** | N°156 | **9 455** ✓CSV | **40** (Ituri 27, NK 9, HU 2, Tshopo 2) | **4 561** ✓CSV | **25** | 9 + 16 |
| **Sun 18 Oct** | N°157 | **9 552** ✓CSV | **97** (NK 48, Ituri 42, HU 7) | **4 602** ✓CSV | **41** | 30 + 11 |

Province sums check on every day: 40+27+8+4 = 79 ✓; 41+25+2 = 68 ✓; 31+28+5+1 = 65 ✓; 41+22+7+1 = 71 ✓;
44+14+7+2 = 67 ✓; 27+9+2+2 = 40 ✓; 48+42+7 = 97 ✓.
Death splits: 18+11 = 29 ✓; 20+11 = 31 ✓; 22+15 = 37 ✓; 18+14 = 32 ✓; 18+8 = 26 ✓; 9+16 = 25 ✓; 30+11 = 41 ✓.

Seven-day cohort totals: cases 9 552 − 9 066 = **486** against a stated daily sum of
79+68+65+71+67+40+97 = **487**; deaths 4 602 − 4 381 = **221** = 29+31+37+32+26+25+41 ✓ exactly.
The one-unit case gap is **entirely the 11 October base** (§2e): on the SitRep's own 9 065 the week closes exactly,
9 065 + 487 = 9 552 ✓.

Provincial cross-check over 12–18 Oct:
**Ituri** new cases 40+41+31+41+44+27+42 = **266**; cumulative 6 695 (11 Oct) → 6 960 (18 Oct) = +265, the same
one-unit gap. Ituri deaths (community + treatment-centre) 18+14+17+16+16+17+20 = **118**.
**North Kivu** new cases 27+25+28+22+14+9+48 = **173**; deaths 10+15+16+13+4+6+20 = **84**.
**Others** = 487 − 266 − 173 = **48** cases (Haut-Uélé 32, Tshopo 14, Nord-Ubangi 2 ✓) and
221 − 118 − 84 = **19** deaths.
Death shares used in §3.3 and §3.6: **Ituri 118/221 = 0.5339**, **North Kivu 84/221 = 0.3801**,
**others 19/221 = 0.0860**.
Nationally **65 of 167 affected health zones** (one more than last round).

**d) Country scope — DRC only, as specified.** Uganda remains ended; France, Germany and Kenya remain imported /
medevac only. None of this enters this CSV; cross-border risk is the spillover forecast's business.

**e) Repo-series integrity — one defect repaired, one new one, none touching the cohort's totals.**

*Repaired since last round: the 3 October gap.* Last round there was no CSV row and no `report_history` entry for
data day 3 October, and the report numbering jumped N°141 (2 Oct) → N°143 (4 Oct). I inferred from
`8 442 + x = y` and `y + 59 = 8 603` that the unpublished N°142 must have carried **8 544**. The refreshed GitHub
mirror now supplies `2026-10-03 → 8 544 / 4 114`:

    8 442 + 102 = 8 544  ✓ (exactly the value inferred last round)   ;   8 544 + 59 = 8 603 ✓ (N°143)
    deaths: 4 080 + 34 = 4 114 ✓ ; 4 114 + 34 = 4 148 ✓

The "publication gap, not retrospective dump" reading is therefore **confirmed**, and so is the twelve-week clean
revision record it rested on.

*New this round: a one-unit internal inconsistency at the week boundary.* `spread_summary.json` line 1033 states
that SitRep N°150 (11 October) reports **9,065 cumulative confirmed cases** while **"the report's narrative and
health-zone table giv[e] 9,066 confirmed cases"**. `github_parser_conflicts` records exactly this
(GitHub 9 066, parser 9 065, GitHub retained), and the CSV carries 9 066. Consequences: (i) 8 978 + 88 = 9 066
reconciles the 10→11 October step against GitHub but not against the report's own summary box; (ii) the cohort week's
stated daily sum (487) exceeds the CSV cumulative difference (486) by one. **This is a source-document inconsistency,
not a retrospective revision** — see §3.2.

*Unrepaired legacy defects:* the INSP parser still returns `4` cases and `2` deaths for 2026-10-07 and 2026-10-08, so
those two cells remain blank (they lie in week 41, not the cohort week, and the 9 October cumulative closes the
7–9 October window exactly: 59+58+69 = 186 = 8 914 − 8 728 ✓). The 2026-08-05 blank, the suspect columns ending
2026-08-04 / 2026-07-11, the mislabelled `national_suspected_cases_in_isolation` column and the
`insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25 are all unchanged.

**f) Horizons.** `+1` **2026-10-25**, `+2` **2026-11-01**, `+3` **2026-11-08**, `+4` **2026-11-15**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 18 Oct + 14 = 32 Oct − 31 = 1 Nov; + 21 = 8 Nov; + 28 = 15 Nov; all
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
| 2026-10-04 | 8 603 | 487 | 4 148 | 224 |
| 2026-10-11 | 9 066 | **463** (realised; projected 428 last round) | 4 381 | **233** (realised; projected 219) |
| **2026-10-18 (cohort)** | **9 552** | **486** (487 stated) | **4 602** | **221** |

**No projection is needed this round** — the cohort week is fully observed. (Last round one of seven days had to be
projected; the round before, two. The Sunday-ratio device that did the projecting failed badly both times and is
retired: see §6.0.)

Daily rates and growth readings:

    w/e 11 Oct : 463 / 7 = 66.14 cases/day ; 233 / 7 = 33.29 deaths/day
    w/e 18 Oct : 486 / 7 = 69.43 cases/day ; 221 / 7 = 31.57 deaths/day
    week-on-week : 486 / 463 = 1.0497 (cases) ; 221 / 233 = 0.9485 (deaths)
    21-day INSP arithmetic, mirroring WHO's published method
      cases  : 487 + 463 + 486 = 1 436 ; 586 + 572 + 475 = 1 430 ; 1 436/1 430 = 1.0042
               ⇒ +0.4% over 21 days ⇒ weekly equivalent 1.0042^(1/3) = 1.0014
      deaths : 224 + 233 + 221 =   678 ; 276 + 284 + 222 =   782 — but the matched preceding 21 days are
               weeks 37–39: 284 + 222 + 192 = 698 ; 678/698 = 0.9713 ⇒ −2.9% ⇒ weekly equivalent 0.9903

**The two metrics now bracket 1.0 in opposite directions** (cases 1.050 / 1.001 above; deaths 0.949 / 0.990 below).
That restores the standing justification for uniform within-week occurrence weights (§4.1), which had lapsed last
round.

Case-fatality context: cumulative CFR **4 602 / 9 552 = 48.18%** (10 Oct 48.30%, 4 Oct 48.22%) — flat.
Incremental weekly CFR **221 / 486 = 45.5%** (w/e 11 Oct 50.3%, w/e 4 Oct 46.0%).

**External corroboration has lapsed.** WHO AFRO external situation report **21 (data as of 4 October 2026)** remains
the newest WHO weekly in the repo; greps for "external situation report 22", "data as of 11 October 2026", "data as
of 18 October 2026", "week ending 11/18 October", "from 5 to 11 October" and "12 to 18 October" all return nothing.
Last round ESR 21 covered the immediately preceding cohort and reproduced INSP exactly at five checkable figures;
**now two consecutive cohort weeks sit outside any independent weekly check.** That is the main reason the speed
bars are widened (§4.4), undoing part of last round's narrowing.

### 3.2 Measured retrospective (backfill) magnitudes — effectively zero for the thirteenth consecutive week

Cases (stated new vs cumulative difference, day by day):

    12 Oct  9144 − 9066 =  78 ; stated 79  ⇒ −1   (traces to the 11 Oct base, §2e)
    13 Oct  9212 − 9144 =  68 ; stated 68  ⇒  0
    14 Oct  9277 − 9212 =  65 ; stated 65  ⇒  0
    15 Oct  9348 − 9277 =  71 ; stated 71  ⇒  0
    16 Oct  9415 − 9348 =  67 ; stated 67  ⇒  0
    17 Oct  9455 − 9415 =  40 ; stated 40  ⇒  0
    18 Oct  9552 − 9455 =  97 ; stated 97  ⇒  0
    -------------------------------------------------------------
    Σ stated 487 vs Σ cumulative 486 ; net −1 = −0.21% of the week

Deaths:

    12 Oct 4410 − 4381 = 29 ; stated 29 (18 + 11) ⇒ 0
    13 Oct 4441 − 4410 = 31 ; stated 31 (20 + 11) ⇒ 0
    14 Oct 4478 − 4441 = 37 ; stated 37 (22 + 15) ⇒ 0
    15 Oct 4510 − 4478 = 32 ; stated 32 (18 + 14) ⇒ 0
    16 Oct 4536 − 4510 = 26 ; stated 26 (18 +  8) ⇒ 0
    17 Oct 4561 − 4536 = 25 ; stated 25 ( 9 + 16) ⇒ 0
    18 Oct 4602 − 4561 = 41 ; stated 41 (30 + 11) ⇒ 0
    -------------------------------------------------------------
    Σ stated 221 = Σ cumulative 221 ; net retrospective 0 (0.00%)

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0 →
0 → 0 → 0 → **−1 (−0.21%)**. The single unit is attributable to a documented internal inconsistency in one report
(§2e), not to a reclassification, so I read this as a **thirteenth consecutive week with no case-side backlog dump**.
Death side: +15 (week 32) → +3 (w33) → 0 (w34–w42). Rows published in earlier rounds are unchanged
(2026-10-02 still 8 442 / 4 080; 2026-10-10 still 8 978 / 4 336).

A third, independent identity holds on **every one of the seven cohort days**: the day's national laboratory
positives equal the day's national new confirmations — 79, 68, 65, 71, 67, 40, 97 against stated 79, 68, 65, 71, 67,
40, 97 (`npi_summary.json` line 3826; the 16 October total adds Nord-Ubangi's 2 to the 65 enumerated across Ituri,
North Kivu and Haut-Uélé). The laboratory-to-report step therefore adds **no** measurable delay once a specimen has
been analysed; the binding constraint is upstream (§3.3).

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They
say nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives and never
revises; cases with onset in 12–18 October that are not yet confirmed simply appear in *later* weeks' notification
counts. That is precisely the recoverable delay estimated here, and it is why `unreported_this_week` is large while
measured retrospective revision is zero.

**The death *attribution* backlog: no new reading, now 16 days dark.** Ituri treatment-centre deaths "to be
allocated" by health zone ran 233 (22 Aug) → 280 → 285 → … → **408 (8 Sep)** … 24 days dark … → **493 (2 Oct)**
(`spread_summary.json` line 2061). The cohort week carries **no new enumeration**; a grep across the whole file
returns no figure newer than 493. As before, these deaths are **already in the national cumulative** — what is
pending is their *health-zone attribution* — so they do not inflate horizon-0 truncation of the national death count;
they are the structural reason the death CDF keeps a heavier far tail than the case CDF (§4.5).

### 3.3 Confounders: testing scaled up, the verification queue re-grew, the contact pillar lost ground

*Laboratory throughput and positivity — national, from `npi_summary.json` line 3826:*

| day | national samples | national positives | positivity |
|---|---|---|---|
| **12 Oct** | **419** | **79** | 18.9% |
| **13 Oct** | **394** | **68** | 17.3% |
| **14 Oct** | **506** | **65** | 12.8% |
| **15 Oct** | **462** | **71** | 15.4% |
| **16 Oct** | *(no national total published; provinces sum to **455**)* | **67** | ≈14.7% |
| **17 Oct** | **411** | **40** | 9.7% |
| **18 Oct** | **500** | **97** | 19.4% |

    cohort week (12–18 Oct, seven days; 16 Oct imputed at the sum of the named provinces,
      Ituri 155 + NK 239 + Haut-Uélé 28 + Tshopo 7 + Bas-Uélé 26 = 455, Nord-Ubangi not enumerated)
    Σ samples   = 419 + 394 + 506 + 462 + 455 + 411 + 500 = 3 147  ⇒ mean volume 449.57 / day
    Σ positives =  79 +  68 +  65 +  71 +  67 +  40 +  97 =   487  (= the week's confirmations exactly)
    positivity  = 487 / 3 147 = 15.475%

    matched Mon–Fri comparison
      week 42 (12–16 Oct) : 419+394+506+462+455 = 2 236 samples, 350 positives ⇒ 447.20/day at 15.653%
      week 41 ( 5– 9 Oct) : 311+523+393+390+431 = 2 048 samples, 311 positives ⇒ 409.60/day at 15.186%
    ⇒ volume      409.60 → 447.20 = **+9.18%**  (the largest week-on-week volume gain of the recent rounds)
       positivity 15.186% → 15.653% = **+0.47 points** (a 3.1% relative rise)
       positives/day 62.2 → 70.0   = **+12.5%**

**Reading.** Volume up 9.2% with positivity essentially flat is a genuine scale-up that is *keeping pace* with, but
not outrunning, incidence. It is neither the clean "broadening" signal of last round (volume up, yield down) nor the
"concentrating" signal of the round before (volume down, yield up). The sign of this indicator has flipped in each of
the last five rounds (0.74 → 0.72 → 0.74 → 0.73 → 0.74); the rule I set last round was to **damp rather than chase
it**, so `π_cases` is **held at 0.74** (§4.1).

**Capacity versus load.** The network stands at **26 active laboratories with a reported combined capacity of more
than 4 700 samples per day as of 4 October 2026** (`context_summary.json` line 36250). Against an actual 449.6/day
that is **9.6% utilisation**, so the nominal constraint is not binding. The *operational* comparison: validated
suspects arrive at **522.0/day** against **449.6** samples analysed per day, **+72.4/day of queue-forming pressure**
(week 41 +77.3/day) — slightly easier than last round, and the measured suspect stock duly fell (§3.4).

*Alert cascade — a queue re-formed* (`npi_summary.json` line 903; province lists from the same record):

| day | alerts | verified | validated | % of alerts | investigated | % | transferred | % | provinces |
|---|---|---|---|---|---|---|---|---|---|
| 12 Oct | 3 098 | 3 047 | 522 | 16.8 | 496 | 95.0 | 262 | 52.8 | 5 (Sud-Ubangi absent) |
| 13 Oct | 3 140 | 3 080 | 513 | 16.7 | 506 | 98.6 | 317 | 62.6 | 6 (South Kivu absent) |
| 14 Oct | 4 048 | 3 988 | 612 | 15.3 | 612 | 100.0 | 242 | 39.5 | 6 (South Kivu absent) |
| 15 Oct | 3 779 | 3 421 | 545 | 15.9 | 528 | 97.1 | 240 | 44.1 | 5 |
| 16 Oct | 3 320 | 3 289 | 530 | 16.1 | 513 | 96.8 | 271 | 51.1 | 5 (Sud-Ubangi "not available") |
| 17 Oct | 2 659 | 2 651 | 458 | 17.3 | 450 | 98.3 | 151 | 33.6 | 5 |
| 18 Oct | 3 244 | 3 241 | 474 | 14.6 | 468 | 98.7 | 232 | 49.6 | 6 |

    Σ alerts (12–18 Oct) 23 288 ; Σ verified 22 717 ⇒ verification = 22 717 / 23 288 = **97.55%**
        (week 41: 15 819 / 15 909 = 99.43% ; week 40 matched Mon–Fri: 89.95%)
    unverified stock = 23 288 − 22 717 = **571**  (week 41: 90)  ⇒ **+534%**, i.e. 81.6/day vs 15.0/day
    Σ validated 3 654 ⇒ **522.0 / day** (week 41 on reporting days 492.75 ⇒ **+5.9%**)
    validated-suspect rate among alerts = 3 654 / 23 288 = **15.69%**
    Σ investigated 3 573 ⇒ 3 573 / 3 654 = **97.78%** investigated (week 41: 100.0%) ;
        **81 validated suspects left uninvestigated** (26 in Ituri on 12 Oct, 7 on 13 Oct, 16 on 15 Oct,
        8 at Rwampara on 17 Oct, 6 in Ituri on 18 Oct, remainder unattributed)
    Σ transferred 1 715 ⇒ 1 715 / 3 654 = **46.93%**  (week 41: 49.67%) ⇒ **−2.7 points**

*Disagreement with the source, noted:* INSP's own stated verification percentages for 13 October (93.8%) and
15 October (92.9%) do not reproduce from its own counts (3 080/3 140 = 98.1%; 3 421/3 779 = 90.5%). I use the counts,
which are internally consistent with the weekly totals, and flag the discrepancy as uncertainty 10.

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification over the week             = 571 alerts
    validated-suspect rate among alerts            = 15.69%
    ⇒ suspects implicitly pending from alerts      ≈ 571 × 0.1569 = 89.6
    plus validated suspects not yet investigated   = 81
    ⇒ total suspects in the pipeline               ≈ 170.6  ( = 0.33 days of the 522.0/day inflow )
    positivity among tested suspects               ≈ 15.475% (§ above)
    ⇒ confirmations implicitly pending             ≈ 170.6 × 0.15475 = 26.4 ≈ **26**
                                                   = 26 / 487 = **5.3% of the week's confirmations**
                                                   (week 41 0.6% ; week 40 10.7% ; week 39 ≈2–3% ;
                                                    week 38 19.3% ; week 37 13.0%)

That is a mid-range queue — eight times last round's but half of week 40's — and it is the justification for
**widening** the `+1` and `+2` case bars modestly (§4.4), partially undoing last round's narrowing.

**The one-day catch-up, measured directly.** The national daily case count ran **40 on Saturday 17 October and 97 on
Sunday 18 October**:

    pair mean (17 + 18 Oct) / 2 = 137 / 2 = 68.5   against the week mean 487 / 7 = 69.57
    Saturday ratio to week mean 40 / 69.57 = 0.575 ; Sunday ratio 97 / 69.57 = 1.394
    the same pattern at the week boundary: Sat 10 Oct 64 (ratio 0.968 of week 41's 66.14),
      Sun 11 Oct 88 (ratio 1.330)
    deaths likewise: Sat 17 Oct 25 (only 9 community) then Sun 18 Oct 41 (30 community)

The deficit is recovered **within one day**, and the community-death component is what swings. This is the only
direct in-repo measurement of operational backfill at the sub-weekly scale and it supports a **fast `+1`**.

*Contact follow-up: deteriorating on a growing workload* (`npi_summary.json` line 2000; `context_summary.json`
line 5731):

| day | seen / to follow | rate | provinces |
|---|---|---|---|
| 12 Oct | 25 469 / 32 811 | 77.6% | 5 |
| 13 Oct | 26 870 / 32 864 | 81.8% | 6 |
| 14 Oct | 25 956 / 33 264 | 78.0% | 6 |
| 15 Oct | 27 976 / 35 306 | 79.2% | 5 |
| 16 Oct | 26 216 / 33 125 | 79.1% | 6 |
| 17 Oct | 28 144 / 35 162 | 80.0% | 6 |
| 18 Oct | 25 164 / 32 744 | 76.9% | 7 |

    Σ seen 185 795 / Σ to follow 235 276 = **78.97%**   (week 41: 81.67%) ⇒ **−2.7 points**
    mean workload 235 276 / 7 = **33 610.9 / day**      (week 41: 30 574.8) ⇒ **+9.9%**

The national threshold is 95%; INSP states it remained "far below the required 95% threshold" throughout, with Ituri
at 74.4% and North Kivu at 79.1% on the days those are broken out, and 1 727 North Kivu contacts never seen at all
(1 495 of them at Beni). Set against this, **seven provinces transmitted on 18 October** — the widest coverage of the
outbreak — which is a genuine, if late, broadening.

*Detection mix — deceased persons still a large share of positives* (`npi_summary.json` line 3826): the
deceased-person component of provincial positives runs Ituri 10, 10, 13, 10, 10, 5, 14 and North Kivu 7, 10, 10, 7,
4, 4, 16 across the week. Nationally, **135 of the week's 487 confirmations (27.7%) were community deaths found by
post-mortem swab**, down from 32.0% in week 41. Detection is still happening very late in the illness for roughly a
quarter of the cohort, but the weight has **shifted out of the longest pathway**, which mechanically shortens the
case delay distribution (§3.6).

*Post-mortem ascertainment: Ituri improved, North Kivu failure-free but queueing*
(`npi_summary.json` lines 2938 and 14821):

| day | Ituri burial alerts | burials | bodies swabbed | not swabbed |
|---|---|---|---|---|
| 12 Oct | 113 (incl. 5 carried over) | 80 (70.8%) | **76** of 102 | 26 |
| 13 Oct | 113 (incl. 15 carried over) | 79 (69.9%) | **88** of 96 | 8 (32 burials failed: resistance at Bambu, Nia-Nia, Tchomia, Mangala, Mandima) |
| 14 Oct | 94 (incl. 2 carried over) | 61 (64.9%) | **64** of 81 (79.0%) | 17 |
| 15 Oct | 102 (incl. 14 carried over) | 64 (62.7%) | **69** of 90 (76.7%) | 21 (24 burials failed) |
| 16 Oct | 99 (incl. 14 carried over) | 59 (59.6%) | **75** of 92 (81.5%) | 17 (18.5%) (31 burials failed) |
| 17 Oct | 89 | 74 (83.1%) | **65** of 79 (82.3%) | 14 (17.7%) |
| 18 Oct | 76 | 44 (57.9%) | **51** of 67 (76.1%) | 16 (23.9%) (21 burials failed) |

    Ituri swab coverage over the seven cohort days, same convention as prior rounds (swabbed / burial alerts)
        = (76 + 88 + 64 + 69 + 75 + 65 + 51) / (113 + 113 + 94 + 102 + 99 + 89 + 76)
        = 488 / 686 = **71.14%**   (week 41: 333 / 492 = 67.68%)  ⇒ **+3.5 points**

    North Kivu (line 14821): swabs essentially match the bodies actually buried and **no sampling failure at all
        was recorded on 17 or 18 October**, but a standing queue has appeared —
        alerts carried over to the following day: 41 (12 Oct), 50 pending (14 Oct), 45 (15 Oct), 44 (16 Oct),
        47 (17 Oct), 40 (18 Oct) ⇒ mean carried-over stock ≈ (41+50+45+44+47+40)/6 = **44.5**
        burials carried out ≈ (63 + 39 + 62 + 60 + 55 + 62)/6 = **56.8 / day**
        ⇒ Little's-law queueing in the burial pillar ≈ 44.5 / 56.8 = **0.78 d**
        Against the full expected-deaths denominator (new alerts + carry-over) NK coverage is only
        55/102 … 59/104 ≈ **0.54–0.57 per day**; against bodies actually buried it is ≈1.0.

**This is the key new death-side distinction.** The North Kivu carry-over delays post-mortem confirmation by about a
day on average, but it does **not** destroy it (families are "not ready for the burial", not refusing; no sampling
failures on the last two days). So it is handled as **delay** — a longer death→swab leg (§3.6) — and **not** as a cut
to `π_deaths`.

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (§2c)
        Ituri 118/221 = 0.5339 at 0.7114 ; North Kivu 84/221 = 0.3801 at ≈0.95 ; others 19/221 = 0.0860 at ≈0.60
        = 0.5339 × 0.7114 + 0.3801 × 0.95 + 0.0860 × 0.60
        = 0.37981 + 0.36110 + 0.05160 = **0.79251 → 0.793**
        (week 41: 0.781 ; week 40: 0.793 ; week 39: 0.768)

North Kivu is carried at **0.95** rather than last round's 0.97 because four sampling failures were recorded on
12 October (refusal of the body bag at Kyondo and Mutwanga) and because the carry-over creates some risk of loss;
the record would support a higher value on 17–18 October alone.

*Other standing constraints, all in-repo:* **South Kivu transmitted no data at all on 13, 14, 15 and 16 October**
and appears in neither the alert table nor the contact-follow-up list on those days; **Sud-Ubangi did not transmit on
12 October and is carried as "not available" on 16 October**; Ituri's community-engagement reporting completeness
stood at **35.7% (10 of 28 health zones)** on 13 October; only four of Haut-Uélé's seven affected health zones
transmitted infection-prevention data on 15 and 16 October, and the province transmitted no admission or
bed-occupancy data for 17 October; North Kivu's ambulance-data completeness was **50%** on 17 October and its
case-management data **71%** on 18 October; the point-of-entry indicator table still covers only five provinces;
transfer remains "the principal weakness in the cascade with only about half of investigated suspected cases
isolated and transferred". On the favourable side, North Kivu community alerts rose from **72.2% to 86.5%** of the
650 expected between 13 and 18 October.

### 3.4 Laboratory / isolation leg by Little's law — the convention replaced by measurement

Total patients in isolation, from the CSV, with the Ituri / North Kivu totals and **confirmed/suspected splits** from
`npi_summary.json` line 6125:

| day | national (CSV) | Ituri total | Ituri split | North Kivu total | NK split |
|---|---|---|---|---|---|
| 12 Oct | **899** | 382 | 127 conf + **255 susp** (0.6675) | — | — |
| 13 Oct | **903** | 363 | 127 conf + **236 susp** (0.6501) | — | — |
| 14 Oct | **924** | 407 | 134 conf + **273 susp** (0.6708) | — | — |
| 15 Oct | **916** | 384 | — | 453 | 158 conf + **295 susp** (0.6512) |
| 16 Oct | **916** | 380 | 139 conf + **241 susp** (0.6342) | — | — |
| 17 Oct | **925** | 393 | — | 464 | 161 conf + **303 susp** (0.6530) |
| 18 Oct | **937** | 429 | — | — | — |

    measured suspect share of the isolation stock, six province-day observations
      Ituri  : 0.6675, 0.6501, 0.6708, 0.6342   mean = 2.6226 / 4 = 0.6557
      NK     : 0.6512, 0.6530                   mean = 0.6521
      pooled : (0.6557 × 4 + 0.6521 × 2) / 6 = (2.6228 + 1.3042) / 6 = 3.9270 / 6 = **0.6545 → take 0.653**

    mean national isolation stock over the seven cohort days
      = (899 + 903 + 924 + 916 + 916 + 925 + 937) / 7 = 6 420 / 7 = **917.14**   (week 41: 962.83)
    suspect-only stock = 917.14 × 0.653 = **598.89**                             (week 41: 685.53)
    mean daily inflow (validated suspects) = 3 654 / 7 = **522.00 / day**        (week 41: 492.83)

    mean residence = 598.89 / 522.00 = **1.1473 d**

**The standing convention (Ituri 0.60, North Kivu 0.82) is now demonstrably wrong.** It dates from mid-August and was
flagged as uncertainty 6 last round, when North Kivu's own published split of 5 October gave 0.667 against the 0.82
being used. Six measurements in the cohort week put both provinces at **0.63–0.67**. Three readings bracket the leg:

    measured shares (0.653), validated-suspect denominator : 598.89 / 522.00 = **1.15 d**
    old convention (Ituri .60, NK .82, others .60)          : Ituri 391.1×.60 + NK ≈458.5×.82 + others ≈67.5×.60
                                                              = 234.7 + 376.0 + 40.5 = 651.2 ⇒ **1.25 d**
    measured shares, laboratory-throughput denominator      : 598.89 / 449.57 = **1.33 d**

Honest range **1.15–1.33 d**. I take **1.20 d**, leaning to the measured-share figure (it is this cohort week's own
data) but nudged up because only six of fourteen province-days carry splits and the throughput denominator is
longer. Prior rounds: 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → **1.20**.
**On a like-for-like convention the leg still shortened (1.40 → 1.25 d)**, because the inflow rose 5.9% while the
stock fell 5.0%; the rest of the move is the correction of the convention.

### 3.5 Right-truncation flags, explicit

- **No WHO weekly covers the cohort week or the week before it.** ESR 21 (data as of 4 October 2026) is the newest;
  greps for ESR 22 and for any "11 October" / "18 October" weekly return nothing. Week 42 rests on INSP dailies
  alone, and so now does week 41. This is the single largest change in the *evidential* position since last round and
  the main reason the speed bars are widened.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4652): national trends "should be
  interpreted cautiously given **reporting delays and retrospective data reconciliation**", and "where fatal
  infections are more consistently ascertained than non-fatal ones, a reduction in reported cases without a
  corresponding reduction in deaths … may reflect differences in case ascertainment, reporting delays or the lag
  between case detection and death rather than a true decline in transmission."
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete"; WHO likewise "marks the most recent
  epidemiological week in its curve as incomplete because of reporting delays" (line 4652).
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%**. Roughly **one confirmed case in five
  still never acquires an onset date**. The mortality pyramid stood at **864 of the confirmed deaths** — the
  structural reason death *attribution* drags behind death *confirmation*.
- **Onset→death median 8 days** (WHO, `context_summary.json` line 25696, still the newest such figure): "a median
  interval of eight days from symptom onset to death, with almost half of deaths occurring within the first week of
  illness."
- **Pillar-level reporting gaps inside the cohort week itself** (§3.3): South Kivu silent on four of seven days;
  Sud-Ubangi absent on two; Ituri's community-engagement completeness 35.7%; Haut-Uélé and North Kivu partial on
  several pillars. **Unlike last round, the epicentre's case and death line was present on all seven days** and
  Ituri appeared in the alert table on every day — the week-41 epicentre blackout did not recur.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the seven cohort days = 221 / 487 = 0.4538   (week 41: 233/463 = 0.5032)
    incremental CFR on full weeks : 53.6% (w/e 9 Aug) → 57.3% → 53.6% → 52.3% → 47.1% → 46.7% (w/e 20 Sep)
                                    → 50.1% → 46.0% (w/e 4 Oct) → 50.3% (w/e 11 Oct) → 45.5% (w/e 18 Oct)
    cumulative CFR : 48.22% (4 Oct) → 48.30% (10 Oct) → 48.18% (18 Oct) — flat

Community-death share of confirmed deaths, national, 12–18 October (§2c):

    community : 18 + 20 + 22 + 18 + 18 +  9 + 30 = 135
    total     : 29 + 31 + 37 + 32 + 26 + 25 + 41 = 221
    share     : 135 / 221 = 0.6109  ⇒ take **0.611**
    (week 41 0.638 ; prior rounds 0.641 → 0.621 → 0.603 → 0.683 → 0.68 → 0.62)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds):

    post-mortem-confirmed (community deaths)         : 135 / 487 = 0.27721   (week 41 0.32000)
    confirmed alive, then died in a treatment centre :  86 / 487 = 0.17659   (week 41 0.18133)
    confirmed alive and surviving                    : 266 / 487 = 0.54620   (week 41 0.49867)
                                                       (0.27721 + 0.17659 + 0.54620 = 1.00000 ✓)

**Weight moved decisively out of the longest (post-mortem) pathway**, by 0.043 — the largest single-week shift of the
recent rounds, and the second-largest driver of this round's shorter case median.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.18 d**, a *death-weighted provincial blend* (Ituri 118 deaths = 53.39%, North Kivu 84 = 38.01%,
  others 19 = 8.60%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d, so
  slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.7114 : 1.4 − 1.3746 × (0.7114 − 0.549) = 1.4 − 0.2233 = **1.1767 d**
      North Kivu                   : no longer floored at 0.90 d. Swabbing of bodies actually buried is
                                     effectively complete, but the burial pillar carries a standing queue of
                                     ≈44.5 alerts against ≈56.8 burials/day = **0.78 d of queueing** (§3.3),
                                     plus same-day handling ⇒ **1.15 d**
      others     , coverage ≈0.60  : 1.4 − 1.3746 × 0.051 = **1.3299 d**
      blend : 0.5339 × 1.1767 + 0.3801 × 1.15 + 0.0860 × 1.3299
            = 0.62826 + 0.43712 + 0.11437 = 1.17975  ⇒ take **1.18 d**   [week 41: 1.14 d]

  Note the direction: Ituri's own leg **shortened** (coverage +3.5 points) but the blend **lengthened**, because
  North Kivu's newly visible burial carry-over replaces an extrapolated 0.90 d floor with a measured ~1.15 d.
- **swab → national report = 1.20 d** (§3.4).
- **contact-derived detection share ≈ 0.23**, **cut one point from 0.24** after four rounds held. For the cut:
  contact follow-up **down 2.7 points to 78.97%** on a workload up 9.9%, far below the 95% threshold, with Ituri at
  74.4% and 1 727 North Kivu contacts never seen; investigation down from 100% to 97.8% with 81 suspects left
  uninvestigated; transfers down to 46.9%; South Kivu silent four days. Against the cut: validated arrivals +5.9%;
  seven provinces reporting on 18 October; North Kivu community alerts 72.2% → 86.5%; the day's lab positives
  equalling the day's confirmations 7/7. One point, not two — the same damping rule applied to `π_cases`.

Weighted mean occurrence(onset) → national-report for **cases** (every pathway embeds the lab leg, so all three
shorten by the 0.20 d of §3.4):

    0.27721 × 10.38 d  (community death: 8.0 onset→death + 1.18 to swab + 1.20 lab)   = 2.87744
  + 0.17659 ×  7.93 d  (late admission ≈ 6.73 d after onset, + 1.20 lab)              = 1.40036
  + 0.54620 ×  7.29875 d (0.23 × 3.93 contact-derived + 0.77 × 8.305 late presenter)  = 3.98658
  = **8.2644 days**       (week 41: 8.5646 d)

Decomposition of the −0.3002 d, each step computed by hand:

    (a) legs only, old weights : 0.320 × 10.38 + 0.18133 × 7.93 + 0.49867 × (0.24×3.93 + 0.76×8.305)
                               = 3.32160 + 1.43795 + 3.61784 = 8.37739   ⇒ −0.18721
                                 ( = −0.200 lab leg at weight 1, +0.0128 death→swab at weight 0.320 ✓)
    (b) new weights, contact share still 0.24 : 2.87744 + 1.40036 + 0.54620 × 7.2550 = 8.24050 ⇒ −0.13689
    (c) contact share 0.24 → 0.23            : 8.26437 − 8.24050                      ⇒ +0.02387
    total : −0.18721 − 0.13689 + 0.02387 = **−0.30023**  ✓  (8.5646 → 8.2644)

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~61% of them, and near-simultaneous
for the treatment-centre fraction:

    core mean = 0.611 × (1.18 swab + 1.20 lab + 1.0 provincial aggregation) + 0.389 × 1.80
              = 0.611 × 3.38 + 0.389 × 1.80 = 2.06518 + 0.70020 = **2.7654 d**   (week 41: 2.91 d)

That 2.77 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used in
the last seven rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 3.97 d**
(week 41: 4.11 d). The far tail stays heavy: the Ituri health-zone allocation block stands at **493 with zero
clearance and no re-enumeration for 16 days** (§3.2); Ituri burials failed on 21–32 bodies a day with named
resistance clusters at Bambu, Nia-Nia, Tchomia, Mangala and Mandima; North Kivu carries ~44 burial alerts over each
day; and the mortality pyramid stands at 864 deaths against 79.1% completeness for the onset curve.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**One publication convention this round.** `anchor_date` = `current_week_ending` = 2026-10-18, so the anchor-limited
and week-end cut-offs coincide: **18 Oct, 25 Oct, 1 Nov, 8 Nov, 15 Nov**. The 0.6 A / 0.4 B blend of the last three
rounds is not needed and is dropped. Days available (occurrence day → days to each cut-off):

| occurrence day | h = 0 | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Mon 12 Oct | 6 | 13 | 20 | 27 | 34 |
| Tue 13 Oct | 5 | 12 | 19 | 26 | 33 |
| Wed 14 Oct | 4 | 11 | 18 | 25 | 32 |
| Thu 15 Oct | 3 | 10 | 17 | 24 | 31 |
| Fri 16 Oct | 2 | 9 | 16 | 23 | 30 |
| Sat 17 Oct | 1 | 8 | 15 | 22 | 29 |
| Sun 18 Oct | 0 | 7 | 14 | 21 | 28 |

**Within-week occurrence weights — uniform, with the sensitivity stated.** The two growth readings bracket 1.0 again
(cases 1.0497 week-on-week and 1.0014 on the 21-day equivalent, both ≥ 1; deaths 0.9485 and 0.9903, both ≤ 1), so the
standing justification is restored. Both readings are in any case measured on *notification* dates, which already
embed the delay being estimated.

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

**Sensitivity, computed by hand.** Weighting the seven days by the observed +5.0% weekly case growth
(daily factor 1.0497^(1/7): ln 1.0497 = 0.048513, /7 = 0.006930, exp = 1.006954) gives, after normalising by
7.147735, w = (0.139905, 0.140878, 0.141858, 0.142844, 0.143837, 0.144837, 0.145845) for Mon…Sun. Then

    h = 0 completeness = .139905×.332 + .140878×.261 + .141858×.196 + .142844×.134
                       + .143837×.076 + .144837×.035 + .145845×.012
                       = .046448 + .036769 + .027804 + .019141 + .010932 + .005069 + .001750 = 0.147913

against 0.1494286 uniform, i.e. the case headline would rise 0.889 → **0.890**. The effect is ≈ **+0.001** — a tenth
of last round's and in the opposite direction, because growth has turned positive. Uniform weights stand.

**`π`.** `π_cases = 0.74` (**held**) and `π_deaths = 0.86` (**held**).

`π_cases` is held because the ascertainment arithmetic is genuinely mixed:

- For: **sample volume +9.2% (409.6 → 447.2/day)** on matched Mon–Fri with positivity essentially flat
  (+0.47 points) — a scale-up keeping pace; the day's lab positives equalling the day's confirmations on **7 of 7**
  days; **13 consecutive weeks with no case-side backlog dump** (§3.2); **the 3 October publication gap repaired
  retrospectively at exactly the inferred value**, showing the series recovers missing days; alert volume
  **+25.5%** (2 652 → 3 327/day); validated arrivals **+5.9%**; Ituri post-mortem swab coverage **+3.5 points to
  71.1%**; **seven provinces transmitting on 18 October**; North Kivu community alerts 72.2% → 86.5%; the laboratory
  at 9.6% of nominal capacity.
- Against: **contact follow-up down 2.7 points to 78.97%** on a workload up 9.9%, with Ituri at 74.4% and 1 727 North
  Kivu contacts never seen; **alert verification 99.43% → 97.55% with the unverified stock 90 → 571**; investigation
  **100% → 97.8%** (81 suspects uninvestigated); transfers **49.7% → 46.9%** (33.6% on 17 October), the "principal
  weakness in the cascade"; **South Kivu silent on four of seven days and Sud-Ubangi on two**; **no WHO weekly
  covering either of the last two cohort weeks**; the implied pending-confirmation queue back up to **5.3%** of the
  week's confirmations.

Net: **held at 0.74**. The sign of the testing indicator has now reversed in five consecutive rounds
(0.74 → 0.72 → 0.74 → 0.73 → 0.74 → 0.74), which is itself the reason to hold rather than chase (uncertainty 3).

`π_deaths` is **held at 0.86**, now supported rather than merely defended:

    Ituri 118 deaths (53.4%) at 71.14% coverage ; North Kivu 84 (38.0%) at ≈95% ; others 19 (8.6%) at ≈60%
    death-weighted national coverage = 0.5339×0.7114 + 0.3801×0.95 + 0.0860×0.60 = **0.793**
    (week 41: 0.781 ; week 40: 0.793 ; week 39: 0.768)

Coverage improved 1.2 points, and the North Kivu burial carry-over is treated as **delay, not loss** (§3.3), so it
enters the death→swab leg and not `π_deaths`.

Implied true CFR = 48.18% × 0.74 / 0.86 = **41.5%** (prior rounds 41.6%, 41.0%, 41.6%, 40.8%, 41.5%, 41.5%, 41.5%,
42.0%, 41.9%, 40.8%). INSP's own reading — high lethality "compatible with late detection of cases and
under-notification of less severe forms" — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.265 d, `π = 0.74`** (the prior round's CDF time-*compressed* by 8.2644/8.5646 = 0.96495,
i.e. `F_new(d) = F_old(1.03632 d)`, which preserves its shape; `F(9)` nudged from the compressed .548 to **.550** so
the median lands at 8.265; the far tail **held** at F(34) = **.971**):

    F(0)=.012 F(1)=.035 F(2)=.076 F(3)=.134 F(4)=.196 F(5)=.261 F(6)=.332 F(7)=.409 F(8)=.482 F(9)=.550
    F(10)=.606 F(11)=.657 F(12)=.700 F(13)=.736 F(14)=.768 F(15)=.796 F(16)=.819 F(17)=.840 F(18)=.858
    F(19)=.874 F(20)=.888 F(21)=.900 F(22)=.911 F(23)=.921 F(24)=.928 F(25)=.935 F(26)=.943 F(27)=.949
    F(28)=.954 F(29)=.959 F(30)=.963 F(31)=.967 F(32)=.969 F(33)=.970 F(34)=.971

(Worked examples of the compression: `F_new(4) = F_old(4.14528) = .187 + .14528 × (.249 − .187) = .196`;
`F_new(12) = F_old(12.43584) = .683 + .43584 × (.721 − .683) = .700`.
Median: 8 + (.500 − .482)/(.550 − .482) = 8 + .018/.068 = **8.265 d** ✓; peak increment .077 at d = 7.)
The far tail is **held** rather than raised despite a thirteenth clean week and the repaired 3 October row, because
no WHO weekly covers either of the last two cohort weeks and the alert pipeline re-grew a 571-alert queue.

**Death CDF (DRC), median 3.971 d, `π = 0.86`, far tail F(34) = .958** (prior CDF time-compressed by
3.97/4.104 = 0.96735, i.e. `F_new(d) = F_old(1.03375 d)`; `F(4)` nudged from the compressed .502 to **.503** so the
median lands at 3.971; the extreme tail d ≥ 30 lightly smoothed to keep the increments monotone; the far tail is
**held** at .958, because the Ituri allocation block stands at 493 with zero clearance and has gone un-enumerated for
16 days):

    F(0)=.043 F(1)=.147 F(2)=.277 F(3)=.398 F(4)=.503 F(5)=.569 F(6)=.624 F(7)=.670 F(8)=.708 F(9)=.740
    F(10)=.767 F(11)=.791 F(12)=.811 F(13)=.828 F(14)=.844 F(15)=.857 F(16)=.869 F(17)=.880 F(18)=.890
    F(19)=.898 F(20)=.906 F(21)=.913 F(22)=.919 F(23)=.925 F(24)=.930 F(25)=.934 F(26)=.938 F(27)=.942
    F(28)=.946 F(29)=.950 F(30)=.953 F(31)=.955 F(32)=.956 F(33)=.957 F(34)=.958

(Median: 3 + (.500 − .398)/(.503 − .398) = 3 + .102/.105 = **3.971 d** ✓; mode at d = 2, peak increment .130;
F(34) = .958 against .971 for cases — the deliberately heavier far tail forced by the allocation block, the Ituri
burial failures and the North Kivu carry-over.)

### 4.2 Worked arithmetic — DRC cases

Single convention, cut-offs 18 Oct, 25 Oct, 1 Nov, 8 Nov, 15 Nov; uniform weights 1/7:

    h=0 (d = 6,5,4,3,2,1,0) : .332+.261+.196+.134+.076+.035+.012 = 1.046 ⇒ 0.1494286
    +1  (d = 13…7)          : .736+.700+.657+.606+.550+.482+.409 = 4.140 ⇒ 0.5914286
    +2  (d = 20…14)         : .888+.874+.858+.840+.819+.796+.768 = 5.843 ⇒ 0.8347143
    +3  (d = 27…21)         : .949+.943+.935+.928+.921+.911+.900 = 6.487 ⇒ 0.9267143
    +4  (d = 34…28)         : .971+.970+.969+.967+.963+.959+.954 = 6.753 ⇒ 0.9647143

Multiply by `π = 0.74` to get cumulative completeness of the cohort:

    h=0 : 0.1494286 × .74 = 0.1105771  ⇒ unreported = 1 − 0.1106 = **0.889**
    +1  : 0.5914286 × .74 = 0.4376571
    +2  : 0.8347143 × .74 = 0.6176886
    +3  : 0.9267143 × .74 = 0.6857686
    +4  : 0.9647143 × .74 = 0.7138886

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.4376571 − 0.1105771 = 0.3270800 → **0.327**
    +2 : 0.6176886 − 0.4376571 = 0.1800315 → **0.180**
    +3 : 0.6857686 − 0.6176886 = 0.0680800 → **0.068**
    +4 : 0.7138886 − 0.6857686 = 0.0281200 → **0.028**
    Σ late = 0.603 ; residual at +4 = 0.889 − 0.603 = **0.286**
    (model value 1 − 0.7138886 = 0.2861 ✓)

    still_unreported : +1 0.889 − 0.327 = 0.562 ; +2 0.889 − 0.507 = 0.382 ;
                       +3 0.889 − 0.575 = 0.314 ; +4 0.889 − 0.603 = 0.286

Of the 0.286: `1 − π = 0.260` is the permanent component and ≈**0.026** is still in the pipeline beyond four weeks.

**Round-on-round comparison, like for like.** Last round the same (week-end) convention gave **0.894**; this round it
gives **0.889**. The 0.005 improvement is the net of a 0.30-day-shorter case median (which raises horizon-0
completeness from 0.1426 to 0.1494) at an unchanged `π`. The *blended* headline fell 0.915 → 0.889, but 0.021 of
that 0.026 is simply the anchor arriving on the week-end instead of one day short; **readers comparing rounds should
compare 0.894 → 0.889, not 0.915 → 0.889.**

### 4.3 Worked arithmetic — DRC deaths

    h=0 (d = 6,5,4,3,2,1,0) : .624+.569+.503+.398+.277+.147+.043 = 2.561 ⇒ 0.3658571
    +1  (d = 13…7)          : .828+.811+.791+.767+.740+.708+.670 = 5.315 ⇒ 0.7592857
    +2  (d = 20…14)         : .906+.898+.890+.880+.869+.857+.844 = 6.144 ⇒ 0.8777143
    +3  (d = 27…21)         : .942+.938+.934+.930+.925+.919+.913 = 6.501 ⇒ 0.9287143
    +4  (d = 34…28)         : .958+.957+.956+.955+.953+.950+.946 = 6.675 ⇒ 0.9535714

Multiply by `π = 0.86`:

    h=0 : 0.3658571 × .86 = 0.3146371  ⇒ unreported = 1 − 0.3146 = **0.685**
    +1  : 0.7592857 × .86 = 0.6529857
    +2  : 0.8777143 × .86 = 0.7548343
    +3  : 0.9287143 × .86 = 0.7986943
    +4  : 0.9535714 × .86 = 0.8200714

    late : +1 0.6529857 − 0.3146371 = 0.3383486 → **0.338**
           +2 0.7548343 − 0.6529857 = 0.1018486 → **0.102**
           +3 0.7986943 − 0.7548343 = 0.0438600 → **0.044**
           +4 0.8200714 − 0.7986943 = 0.0213771 → **0.021**
    Σ late = 0.505 ; residual at +4 = 0.685 − 0.505 = **0.180**
    (model value 1 − 0.8200714 = 0.1799 ✓)

    still_unreported : +1 0.685 − 0.338 = 0.347 ; +2 0.685 − 0.440 = 0.245 ;
                       +3 0.685 − 0.484 = 0.201 ; +4 0.685 − 0.505 = 0.180

Of the 0.180: 0.140 permanent (`1 − π`) + ≈**0.040** slow pipeline.
Like-for-like comparison: last round's week-end convention gave **0.692**; this round **0.685** —
**flat, marginally faster**, from a 0.13-day-shorter death median at unchanged `π`.

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by two things:

- a **level** `U` — the fraction of the cohort not reported by `current_week_ending`; and
- a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* that arrive in weeks +1…+4, with `Σc ≤ 1`.

Then, identically on every path,

    late_+k  = U · c_k                        and        still_+k = U · (1 − Σ_{j≤k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile, the four shares
are driven by one common speed factor plus bar-specific noise. Independence remains the honest reading: with the A/B
convention gone, the level is now driven by `π` and by the *location* of the delay distribution, whereas the speed is
driven by the *shape* of its right tail (alert verification, specimen transport, burial carry-over, security).
Assuming them comonotone would artificially narrow the late bars.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.367829, 0.202475, 0.076490, 0.031496) , Σ = 0.678290 , residual share s4 = 0.321710
             check 0.889 × (0.3678, 0.2025, 0.0765, 0.0315, 0.3217) = (0.327, 0.180, 0.068, 0.028, 0.286) ✓
    deaths : c = (0.493431, 0.148905, 0.064234, 0.030657) , Σ = 0.737227 , residual share s4 = 0.262773
             check 0.685 × (0.4934, 0.1489, 0.0642, 0.0307, 0.2628) = (0.338, 0.102, 0.044, 0.021, 0.180) ✓

Cumulative residual shares: cases s = (0.632171, 0.429696, 0.353206, 0.321710);
deaths s = (0.506569, 0.357664, 0.293430, 0.262773).

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.490, 0.225, 0.050, 0.020) , s = (0.510, 0.285, 0.235, 0.215)
           SLOW : c = (0.215, 0.180, 0.124, 0.064) , s = (0.785, 0.605, 0.481, 0.417)
    deaths FAST : c = (0.630, 0.155, 0.036, 0.016) , s = (0.370, 0.215, 0.179, 0.163)
           SLOW : c = (0.365, 0.140, 0.094, 0.054) , s = (0.635, 0.495, 0.401, 0.347)

The FAST case rests on: **the 17 → 18 October dip-and-rebound (40 then 97 cases, pair mean 68.5 against a week mean
of 69.6) — a full one-day recovery measured at national scale**, with the same pattern at the 10 → 11 October
boundary; the day's lab positives equalling the day's confirmations 7/7; the lab/isolation leg shortened to 1.20 d on
*measured* suspect shares; sample volume +9.2% with the laboratory at 9.6% of nominal capacity; Ituri swab coverage
+3.5 points; 13 weeks with no backlog dump; the 3 October gap repaired retrospectively at exactly the inferred value;
seven provinces reporting on 18 October. The SLOW case rests on: the unverified-alert stock at **571** and 81
suspects uninvestigated, implying ≈26 pending confirmations = **5.3% of the week**; transfers at 46.9% (33.6% on
17 October); contact follow-up at 78.97% against a 95% target on a workload up 9.9%; **South Kivu silent on four of
seven days and Sud-Ubangi on two**; the North Kivu burial carry-over of ~44 alerts/day; Ituri burial failures of
21–32 bodies a day with named resistance clusters; the Ituri allocation block at 493, un-enumerated for 16 days; and
**no WHO weekly covering either of the last two cohort weeks**.

Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.210, 0.500],
`c2` to [0.160, 0.300], `c3` to [0.045, 0.145], `c4` to [0.016, 0.070], `s1`…`s4` to [0.500, 0.800], [0.278, 0.620],
[0.228, 0.495], [0.208, 0.430]; death `c1` to [0.358, 0.640], `c2` to [0.102, 0.218], `c3` to [0.033, 0.100],
`c4` to [0.014, 0.052], `s1`…`s4` to [0.362, 0.648], [0.208, 0.505], [0.172, 0.410], [0.158, 0.355].

**Level ranges.** Cases `U` 90% CI **[0.830, 0.938]**; deaths `U` 90% CI **[0.585, 0.790]**. Both are **narrower than
last round** (0.108 against 0.124 for cases; 0.205 against 0.240 for deaths) and the narrowing is earned, not
assumed: last round's range had to span the A- and B-convention values (cases 0.928 / 0.894; deaths 0.767 / 0.692),
and **that spread no longer exists** because the anchor lands on the week-end. The residual spread is the genuine
input uncertainty, constructed by bracketing the two factors:

    cases  : π ∈ [0.68, 0.80] and horizon-0 completeness C0 ∈ [0.11, 0.20]
             (C0 = 0.20 corresponds to an onset→report median of ≈6.5 d, C0 = 0.11 to ≈11 d)
             fast/complete corner : 1 − 0.80 × 0.20 = 0.840 ; slow corner : 1 − 0.68 × 0.11 = 0.925
             widened to [0.830, 0.938] to stretch the lower tail towards the notification-date reading (below)
    deaths : π ∈ [0.80, 0.91] and C0 ∈ [0.30, 0.44] (death median 3.97 ± ≈1.2 d)
             corners : 1 − 0.91 × 0.44 = 0.600 and 1 − 0.80 × 0.30 = 0.760
             widened to [0.585, 0.790] for the attribution tail and the burial carry-over

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)`, this is done directly on the
log-ratios:

    L(U_cases)  : down ln(0.889/0.830) = ln(1.071084) = 0.068666 ;  up ln(0.938/0.889) = ln(1.055118) = 0.053646
    L(U_deaths) : down ln(0.685/0.585) = ln(1.170940) = 0.157808 ;  up ln(0.790/0.685) = ln(1.153285) = 0.142617
    lo90 = median · exp(−√(L_U,down² + L_c,down²))   hi90 = median · exp(+√(L_U,up² + L_c,up²))

Worked example, **case `late_+1`**: median 0.889 × 0.367829 = 0.3270.

    L_c,down = ln(0.367829/0.210) = ln(1.751567) = 0.560511
    L_c,up   = ln(0.500/0.367829) = ln(1.359328) = 0.306991
    L_down   = √(0.068666² + 0.560511²) = √(0.004715 + 0.314173) = √0.318888 = 0.564700
    L_up     = √(0.053646² + 0.306991²) = √(0.002878 + 0.094243) = √0.097121 = 0.311642
    lo90 = 0.3270 · e^(−0.564700) = 0.3270 × 0.568531 = **0.186**
    hi90 = 0.3270 · e^(+0.311642) = 0.3270 × 1.365664 = **0.447**

Worked example, **death `still_+2`**: median 0.685 × 0.357664 = 0.245.

    L_s,down = ln(0.357664/0.208) = ln(1.719538) = 0.542055 ; L_s,up = ln(0.505/0.357664) = ln(1.411943) = 0.344967
    L_down   = √(0.157808² + 0.542055²) = √(0.024903 + 0.293824) = √0.318727 = 0.564559
    L_up     = √(0.142617² + 0.344967²) = √(0.020340 + 0.119002) = √0.139342 = 0.373285
    lo90 = 0.245 × e^(−0.564559) = 0.245 × 0.568612 = **0.139**
    hi90 = 0.245 × e^(+0.373285) = 0.245 × 1.452505 = **0.356**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.830 | 0.889 | 0.938 |
| cases | late +1 / +2 / +3 / +4 | 0.186 / 0.141 / 0.040 / 0.014 | 0.327 / 0.180 / 0.068 / 0.028 | 0.447 / 0.268 / 0.129 / 0.062 |
| cases | still +1 / +2 / +3 / +4 | 0.440 / 0.246 / 0.202 / 0.184 | 0.562 / 0.382 / 0.314 / 0.286 | 0.715 / 0.553 / 0.442 / 0.384 |
| deaths | unreported_this_week | 0.585 | 0.685 | 0.790 |
| deaths | late +1 / +2 / +3 / +4 | 0.236 / 0.068 / 0.022 / 0.009 | 0.338 / 0.102 / 0.044 / 0.021 | 0.455 / 0.153 / 0.070 / 0.036 |
| deaths | still +1 / +2 / +3 / +4 | 0.239 / 0.139 / 0.115 / 0.106 | 0.347 / 0.245 / 0.201 / 0.180 | 0.461 / 0.356 / 0.289 / 0.251 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median − w_X · (median − lo90)      hi_X = median + w_X · (hi90 − median)

e.g. case `unreported_this_week`: median − lo90 = 0.059, hi90 − median = 0.049, so
lo50 = 0.889 − 0.4100 × 0.059 = 0.865 and hi50 = 0.889 + 0.4100 × 0.049 = 0.909; every other CSV cell is the same two
multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and approximately
for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the non-increasing-in-k and
`≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile levels (§7). Because each column
is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k (and likewise on the high side),
monotonicity in k at the two endpoints implies it at every intermediate level.

**What changed relative to last round's intervals.** The case headline narrows from a 90% CI of [0.838, 0.962] to
[0.830, 0.938] around a slightly lower median; the death headline from [0.608, 0.848] to [0.585, 0.790]. Both
narrowings are the removal of the A/B convention spread, not new confidence. Working the other way, the **speed**
bars are *widened*: case `late_+1` from [0.195, 0.459] to [0.186, 0.447] with a relatively wider lower tail, and
`late_+2` from [0.146, 0.276] to [0.141, 0.268]; death `late_+1` from [0.255, 0.493] to [0.236, 0.455]. The widening
is earned by three things: the pending-confirmation queue rose from 0.6% to **5.3%** of the week's confirmations;
investigation fell off 100% for the first time in three rounds; and **ESR 21 has not been superseded, so two
consecutive cohort weeks now sit outside any independent weekly check.**

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.685) than for cases (0.889) because for ~61% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.20-day laboratory leg) and for the other ~39% the
death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom
onset, ~8.3 days before it reaches the national count. But *relative to what is still missing*, death attribution
still drags longer: once the permanent floor is removed, **0.040 of the 0.180 death residual (22%)** is live pipeline
against **0.026 of the 0.286 case residual (9%)**, and the death CDF reaches only 0.958 at 34 days against 0.971 for
cases. The forcing evidence is the Ituri allocation block (**493 unallocated treatment-centre deaths, up from 408 on
8 September with zero clearance, now un-enumerated for 16 days**); the North Kivu burial carry-over (~44 alerts/day
against ~57 burials/day); Ituri burial failures of 21–32 bodies a day on 15, 16 and 18 October with named resistance
clusters; and a mortality pyramid of 864 deaths against 79.1% completeness for the onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.111, 0.327, 0.180, 0.068, 0.028, ≈0.026 beyond)`; `Σ q = 0.740 = π` ✓.
Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series, and
`Report_t = 487` (fully observed — no projected day this round).

    g = 1.0497 (INSP week-on-week, §3.1):
        g^−k = 0.952653, 0.907547, 0.864583, 0.823660, 0.784680
        Σ q_k g^−k = 0.111 + 0.311518 + 0.163358 + 0.058792 + 0.023062 + 0.020402 = 0.688132
        ⇒ N_cases ≈ 487 / 0.688132 = 708

    g = 1.0014 (INSP 21-day comparison, +0.4% ⇒ 1.0042^(1/3)):
        g^−k = 0.998602, 0.997206, 0.995812, 0.994420, 0.993030
        Σ q_k g^−k = 0.111 + 0.326543 + 0.179497 + 0.067715 + 0.027844 + 0.025819 = 0.738418
        ⇒ N_cases ≈ 487 / 0.738418 = 660

    geometric-mean g = √(1.0497 × 1.0014) = √1.050969 = 1.025168 :
        Σ q_k g^−k = 0.111 + 0.318972 + 0.171271 + 0.063114 + 0.025350 + 0.022962 = 0.712669
        ⇒ N_cases ≈ 487 / 0.712669 = 683

    ⇒ central **N_cases(12–18 Oct) ≈ 685**, plausible range **655–710**.

| DRC cases | fraction | ≈ count (N ≈ 685) |
|---|---|---|
| in this week's report | 0.111 | ~76 |
| late at +1 (w/e 25 Oct) | 0.327 | ~224 |
| late at +2 (w/e 1 Nov) | 0.180 | ~123 |
| late at +3 (w/e 8 Nov) | 0.068 | ~47 |
| late at +4 (w/e 15 Nov) | 0.028 | ~19 |
| **still missing after +4** | **0.286** | **~196** (~178 permanent + ~18 pipeline) |

Sum check: 76 + 224 + 123 + 47 + 19 + 196 = 685 ✓. Note the week's *report* carries 487 confirmations while only
~76 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is
the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.
The range (655–710) is tighter than last round's (460–510 on a smaller base) in relative terms because the two growth
signals now agree closely (1.050 vs 1.001) **and** because no day of the week had to be projected; this column
nevertheless remains the most fragile in the file.

**Deaths.** `q = (0.315, 0.338, 0.102, 0.044, 0.021, ≈0.040 beyond)`; `Σ q = 0.860 = π` ✓. `Report_t = 221`.

    g = 0.9485 (INSP week-on-week): g^−k = 1.054296, 1.111540, 1.171894, 1.235524, 1.302608
        Σ q_k g^−k = 0.315 + 0.356352 + 0.113377 + 0.051563 + 0.025946 + 0.052104 = 0.914342
        ⇒ N ≈ 221 / 0.914342 = 242
    g = 0.9903 (INSP deaths −2.9% over 21 days ⇒ 0.9713^(1/3)):
        Σ q_k g^−k = 0.315 + 0.341311 + 0.104008 + 0.045306 + 0.021835 + 0.041998 = 0.869458
        ⇒ N ≈ 221 / 0.869458 = 254
    geometric-mean g = √(0.9485 × 0.9903) = 0.969175 : Σ = 0.891255 ⇒ N ≈ 221 / 0.891255 = 248
    Cross-check via the ascertainment-corrected CFR: 41.5% applied to a cohort roughly one week earlier
    (week 41 re-solved with this round's q and g_geo for cases: 463 / 0.712669 ≈ 650) gives 0.415 × 650 ≈ 270.
    Take **N_deaths ≈ 250 (range 240–270)**, the deconvolution range nudged up towards the CFR cross-check.

Then on-time ~79; late +1 ~84, +2 ~26, +3 ~11, +4 ~5 (~126 late in total); still missing after +4 ~45
(~35 permanent + ~10 pipeline). Sum check: 79 + 84 + 26 + 11 + 5 + 45 = 250 ✓.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-10-13, cohort week 41) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| Week 41 notifications projected **≈428 cases / ≈219 deaths** from six observed days, using a Sunday/week-mean ratio of 0.859 (cases) and 0.988 (deaths) | realised **463 / 233** (errors **−7.6%** / **−6.0%**). Sunday 11 October actually reported **88 cases and 45 deaths** against a projected 52 / 31 — a Sunday ratio of **1.330**, not 0.859 | **The Sunday-ratio device is retired.** Week 42 confirms the reversal (Sat 17 Oct ratio 0.575, Sun 18 Oct 1.394): in October the Sunday report is a *catch-up* day, not a low day. No projection was needed this round, and the ±40% weekday oscillation is instead used as positive evidence of a **one-day** operational catch-up (§3.3) |
| "There is no report for data day 3 October; the arithmetic closes exactly if the unpublished N°142 reported **8 544**, i.e. a publication gap, not a retrospective dump" | the refreshed GitHub mirror now carries `2026-10-03 → **8 544 / 4 114**` — **the inferred value exactly**, and the deaths side splits the +68 evenly (+34, +34) | the "publication gap" reading is **confirmed**; the clean-revision record it supported is retained, and the case far tail stays at F(34) = .971. This was flagged last round as "the largest single interpretive risk in §3.2" and it resolved in favour of the published estimate |
| "Zero case-side retrospective revision", twelfth week | **thirteenth week**: all seven cohort days reconcile on deaths, and the single −1 on cases traces to a documented internal inconsistency in SitRep N°150 (summary 9,065 vs narrative/table 9,066) rather than to a reclassification | far tails held; the 9 065/9 066 conflict documented as a new repo defect (§2e) |
| Lab/isolation leg 1.40 d, with an explicit warning that the mid-August suspect shares were eight weeks old and that **North Kivu's own 5 October split implied 0.667, not 0.82** | **six measured splits in the cohort week put Ituri at 0.634–0.671 and North Kivu at 0.651–0.653** — the 0.82 convention is wrong by ~25% | leg recomputed on measured shares: **1.40 → 1.20 d** (1.25 d on the old convention, 1.33 d on a throughput denominator). This alone shortens the case median by 0.20 d and is the largest single change of the round |
| `π_cases` restored to 0.74 on volume **+4.6%** at positivity **−1.5 points** ("testing broadening") | **volume +9.2% at positivity +0.5 points** — a scale-up keeping pace rather than broadening; fifth consecutive sign change in the indicator | `π_cases` **held at 0.74**, applying the damping rule set last round rather than chasing |
| Alert queue collapsed to **90 unverified / ≈2 pending confirmations (0.6%)**; `+1`/`+2` case intervals **narrowed** on that basis | **the queue re-formed**: unverified **90 → 571**, investigation **100% → 97.8%** with 81 suspects uninvestigated, implied pending ≈**26 = 5.3%** of the week | `+1`/`+2` intervals **re-widened**, undoing part of last round's narrowing |
| "WHO ESR 21 restored the independent cross-check" — the main reason for narrowing last round | **ESR 21 has not been superseded.** Neither week 41 nor week 42 is covered by any WHO weekly | speed bars widened; this is now uncertainty 5 and it has worsened, not improved |
| North Kivu post-mortem coverage taken at **0.97** on "swabbing recorded no failure at all", with the death→swab leg floored at 0.90 d and flagged as extrapolated | the cohort week reveals a **standing carry-over of ~44 burial alerts/day against ~57 burials/day** — ≈0.78 d of queueing — alongside genuinely failure-free swabbing of the bodies actually buried | the floor is replaced by a **measured 1.15 d**; coverage cut only to 0.95. The carry-over is treated as **delay, not loss**, so the death→swab leg lengthens (1.14 → 1.18 d) while `π_deaths` is held |
| Ituri allocation block at **493**, assumed still growing, eight days dark | **still 493**, now **16 days** dark — the same pattern as the earlier 24-day blackout that ended at +85 | death far tail **held** at F(34) = .958 |
| Epicentre absent from the alert and contact pillars on two of six days — "the single most consequential unresolved item" | **it did not recur**: Ituri appeared in the alert table on all seven days and its case and death line was present throughout. The pillar gaps moved to South Kivu (silent 13–16 Oct) and Sud-Ubangi (12, 16 Oct), neither of which is material to case volume | the far tail is not raised on this account, but the gaps keep the SLOW scenario populated |
| Anchor one day short of the week-end; blended headlines 0.915 (cases) / 0.737 (deaths), B-column 0.894 / 0.692 | anchor **on** the week-end | the A/B blend is **dropped**; headlines 0.889 / 0.685, i.e. **−0.005 / −0.007 like-for-like**. Level intervals narrowed by the width of the vanished convention spread |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and never revises them, so the occurrence-week cohort's
fill-in is not visible in the repo at any lag. Everything scoreable above is a test of the *inputs* to the estimate
(revision behaviour, the inferred 3 October value, testing direction, queue size, swab coverage and carry-over, the
allocation block, the suspect-share convention), not of the estimate itself. That is uncertainty 1 and it dominates
all the others.

### 6.1–6.11 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is not revised (§3.2).
   If the cohort were defined by notification/detection date — what INSP actually tabulates day to day — horizon-0
   truncation would collapse to the aggregation leg alone (≈0.10–0.16 for both metrics). The lower 90% tails are
   deliberately stretched towards that reading (cases lo90 0.830, deaths lo90 0.585) but not all the way.
2. **The suspect-share correction is large and rests on six province-days.** Replacing the Ituri-0.60 / North
   Kivu-0.82 convention with the measured 0.653 moves the lab/isolation leg by 0.10 d on its own (1.25 → 1.15 d), and
   I then took 1.20 d. The six observations are all from Ituri and North Kivu (the two provinces holding ~90% of the
   week's cases), so the national extrapolation is reasonable; but they are six of a possible fourteen, and the
   throughput-denominator variant gives 1.33 d. The 0.18 d of residual uncertainty is worth about ±0.004 on the case
   headline and about ±0.18 d on the case median.
3. **`π_cases` is held on a mixed, five-times-reversed indicator.** Volume +9.2% with positivity +0.5 points is
   neither the broadening of last round nor the concentration of the round before. 0.74 rests on the seven-day
   laboratory enumeration, the 7/7 positives-equal-confirmations identity, 13 clean revision weeks and the repaired
   3 October row — set against contact follow-up at 78.97%, a 571-alert unverified stock, 81 uninvestigated suspects,
   a 46.9% transfer rate and two silent provinces. It sets most of the `+4` residual (0.260 of 0.286). **The `+4`
   residual is the bridge to the separately estimated permanent undercount and should be reconciled against it, not
   read as an independent estimate of it.** The implied true CFR of 41.5% remains very high even for Bundibugyo and
   is still a warning that `π_deaths / π_cases` may be too close to 1.
4. **The North Kivu burial carry-over is new and its interpretation is a judgment call.** I read it as *delay*
   (families "not ready", alerts explicitly carried to the following day, no sampling failures on 17–18 October) and
   put it in the death→swab leg. If instead a material share of those bodies is never swabbed, `π_deaths` is
   overstated and the death `+4` residual understated — worth roughly ±0.02 on the death headline and more on the
   residual. The repo does not publish how many carried-over alerts are ultimately resolved.
5. **No WHO weekly covers the cohort week or the week before it.** ESR 21 stops at 4 October. Two consecutive cohort
   weeks now rest on INSP dailies alone. This is a *worsening* of last round's position and is the main reason the
   speed bars widened rather than narrowed.
6. **The alert queue re-formed and its size is uncertain.** The 5.3% pending-confirmation figure combines an
   unverified-alert stock (571) with uninvestigated validated suspects (81) at the week's average validation rate and
   positivity; last round's figure used the unverified stock alone (0.6%). On the narrower, like-for-like definition
   this round would read 89.6 × 0.15475 / 487 = **2.8%**, still four times last round's. The wider definition is used
   because the two stocks are both genuinely upstream of confirmation, but the choice is worth about ±0.03 on the
   `+1` speed share.
7. **INSP's own percentages do not always reproduce from its counts.** Verification is stated as 93.8% on 13 October
   (counts give 98.1%) and 92.9% on 15 October (counts give 90.5%). I used the counts. Similarly, the deceased-person
   component of provincial lab positives sums to 138 across the week against 135 stated community deaths. These are
   small, but they indicate the reporting chain feeding the cohort week was itself imperfect.
8. **The death→swab leg depends on a provincial blend whose North Kivu term is now a queueing estimate.** 1.18 d
   weights Ituri's 1.1767 d (71.1% coverage, on the standing linear calibration) against a North Kivu 1.15 d derived
   from Little's law on the burial pillar (44.5 / 56.8 = 0.78 d of queueing plus same-day handling). Using last
   round's 0.90 d floor instead would shorten the blend to 1.08 d and the death median by ≈0.06 d.
9. **Two repo-integrity items.** (i) **SitRep N°150 is internally inconsistent by one case** (9,065 in the summary,
   9,066 in the narrative and health-zone table); the CSV carries 9,066, so the cohort week's stated daily sum (487)
   and cumulative difference (486) disagree by one. Nothing in the forecast turns on it. (ii) The INSP parser still
   returns `4`/`2` for 2026-10-07 and 2026-10-08, leaving those cells blank; they lie outside the cohort week and the
   9 October cumulative closes the window exactly.
10. **16 October's national sample total is imputed.** No national figure was published; I summed the named
    provinces (455) and Nord-Ubangi's samples are not enumerated even though it contributed two positives. The
    week's positivity (15.475%) and mean volume (449.6/day) are therefore very slightly overstated and understated
    respectively; the effect on `π_cases` is well inside the holding decision.
11. **Signals the permitted evidence does not let me assess.** There is no line-list with paired onset and report
    dates for the cohort week — the only onset-curve completeness figure in the repo is the 3 August reading
    (3 066 of 3 874 = 79.1%), eleven weeks stale, and the only individually documented onset→report lag is the
    11-day Buta index case from August. There is no published per-specimen turnaround time, and none is sought: that
    would fall outside the safety boundary. There is no way to observe an occurrence-week cohort filling in, because
    INSP does not revise. And the Ituri allocation block has not been re-enumerated for 16 days, so whether it is
    still growing is unknown.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4).
- **Cases:** Σ late = 0.327 + 0.180 + 0.068 + 0.028 = 0.603; 0.889 − 0.603 = 0.286 = `still_+4` ✓.
  `still` = 0.562 / 0.382 / 0.314 / 0.286 = 0.889 − cumulative late (0.327 / 0.507 / 0.575 / 0.603) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.338 + 0.102 + 0.044 + 0.021 = 0.505; 0.685 − 0.505 = 0.180 = `still_+4` ✓.
  `still` = 0.347 / 0.245 / 0.201 / 0.180 = 0.685 − cumulative late (0.338 / 0.440 / 0.484 / 0.505) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.715 against cases
  `unreported_this_week` hi90 0.938 ✓ and lo90 0.440 against 0.830 ✓; deaths `still_+1` hi90 0.461 against 0.790 ✓
  and lo90 0.239 against 0.585 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4).
- Horizon week-endings 2026-10-25 / 11-01 / 11-08 / 11-15 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays).
- `anchor_date` 2026-10-18 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**9 552 / 4 602**) ✓ — it is also `current_week_ending`, the latest Sunday on or before
  `forecast_date` 2026-10-20 ✓.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced delay
  distribution was used; no laboratory, sampling, diagnostic, clinical, dosing or other operational-protocol material
  was used or reproduced — only population-level surveillance aggregates (counts, coverage rates, verification,
  investigation and transfer percentages, turnaround-relevant sample volumes and positivity, isolation and
  burial-alert stocks).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
