# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-11-10** · information cutoff **2026-11-10T00:00Z** · `anchor_date` **2026-11-07** ·
`current_week_ending` **2026-11-08** (ISO week 45, Mon 2 Nov → Sun 8 Nov). Companion CSV:
`forecasts/future_underreporting/2026-11-10.csv` (**18 rows = DRC × 2 metrics × 9 quantities**, full 19-column
quantile header). First run for this date, no `_v` suffix.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **2 → 8 November 2026** *and will eventually be reported as
confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of the
four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the permanent-undercount
estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are excluded from the
denominator and estimated separately (the underreporting task). `still_unreported_fraction` at `+4` is the bridge to
that separate estimate.

**Prior.** No `prior_forecasts/` mount. The previous round's in-repo files —
`forecasts/future_underreporting/2026-11-03.csv` and `reasoning/2026-11-03_future-underreporting.md` (cohort week 44,
26 Oct – 1 Nov) — are treated as the mounted previous forecast and are explicitly scored in §6.0 and revised, not
copied. All figures below were re-read from the files refreshed on 2026-11-10; nothing is carried over on the strength
of an older reasoning file's quotation.

**Six headline changes this round.**

1. **The +314 Ituri death "harmonisation" that dominated last round has been resolved against the forecast's
   working assumption.** The refreshed processed CSV now carries **2026-11-07 ... 5 058** at 30 October
   (`DRC,2026-10-30,10414,5058,2803,,,1002,`), i.e. the pre-harmonisation chain 5 026 + 32 = 5 058, and the metadata
   records an explicit `github_parser_conflicts` entry at **2026-10-30**: `national_cumulative_confirmed_deaths`
   GitHub **5058** vs parser **5372**, `resolution: github_retained`. WHO's **External Situation Report 24 (data as of
   1 November)** independently reports **10 532 confirmed cases and 5 126 confirmed deaths**, exactly the series'
   1 November values — the pre-harmonisation chain. Nine consecutive data days (31 Oct → 7 Nov) have run on that
   chain. Africa CDC's continental brief of 1 November *did* carry the revision (Ituri 3 436 → 3 750, national CFR
   51.6%), so a source-level disagreement persists, but INSP's own series and WHO both reject it. **Consequence: the
   death far tail is restored from F(34) = .946 to .953** (§4.1) and the death level interval is narrowed back from a
   width of 0.226 to 0.213.
2. **The independent WHO cross-check is back, and it reproduces INSP to the unit at three separate points.**
   ESR 24: cumulative **10 532 / 5 126** at 1 November (= series ✓); **1 466 confirmed cases notified 12 Oct – 1 Nov
   against 1 333 in the preceding 21 days (+10.0%)** — the series gives 10 532 − 9 066 = **1 466** ✓ and
   9 066 − 7 733 = **1 333** ✓; and for the alert pillar **3 550 validated suspects of which 3 378 (95.2%)
   investigated and 1 793 (53.1%) transferred within 24 h over 26 Oct – 1 Nov** — INSP's own daily sums give
   3 208 + 342 = **3 550** ✓, 3 041 + 337 = **3 378** ✓, 1 596 + 197 = **1 793** ✓. This is the strongest external
   validation of the notification series in several rounds.
3. **A whole data day is missing from inside the cohort week — Monday 2 November — and it was recovered in one
   day.** There is no SitRep for the reporting day of 2 November (the narrative runs N°171 → 1 Nov, **N°173 → 3 Nov**;
   `pharma_summary.json` carries publication tags "(reported 2 November)" and "(reported 4 November)" but **no
   "(reported 3 November)"**), no 2026-11-02 row in the processed CSV and no `insp_gap_fallbacks` entry for it. The
   3 November cumulative absorbed both days: **10 668 − 10 532 = 136 cases** against 62 stated for 3 November ⇒
   **74 cases implicitly from 2 November**, and **5 198 − 5 126 = 72 deaths** against 34 stated ⇒ **38 deaths**. A
   publication gap of ~19% of the week's cases and deaths, fully closed at the next report (§3.2). This is the most
   direct in-repo measurement of operational catch-up speed this round and it supports a **fast `+1`**.
4. **Testing broadened again and the detection mix moved further out of the longest pathway.** Matched comparison:
   mean sample volume **439.17 → 460.00 / day (+4.74%)** with positivity **15.333% → 13.652% (−1.68 points)**;
   incremental CFR **53.07% → 50.77% (−2.30 points)**; the post-mortem share of the week's confirmations
   **0.33416 → 0.30928**. The alert pipeline improved sharply: validated suspects investigated **94.79% → 99.38%**,
   uninvestigated **167 → 13**, transfer rate **49.75% → 60.78%** (97.4% on 6 November), implied pending-confirmation
   queue **8.2% → 3.0%** of the week's confirmations.
5. **Against all of that, contact follow-up fell materially and insecurity stopped response activity inside the
   cohort week.** Follow-up **85.67% → 81.35%** on an essentially flat workload, with **75.4% nationally on
   6 November (−7.2 points in a day)**, **Tshopo 52.0%** "where the data of Bafwasende were not available because
   response activities had been stopped for insecurity", **North Kivu 73.4%**, and the Tshopo health-worker strike and
   attacks on response teams explicitly described as *continuing* at 1 November. Alert verification also collapsed on
   **6 November (92.3%, 321 unverified)**. Because the ascertainment indicators are genuinely two-sided,
   **`π_cases` is HELD at 0.74** rather than raised; the unambiguous improvements are *speed* signals and are put into
   the delay **shape** instead.
6. **Pillar data are thinner than usual.** `npi_summary.json` contains **no DRC entry later than 6 November**, so only
   **four** of the cohort's seven days (3, 4, 5, 6 Nov) have alert/contact/laboratory-enumeration data and only
   **three** (3, 4, 5 Nov) have burial-pillar data. Combined with the missing 2 November day, five of the cohort's
   seven days are only partially observed. This is an explicit reason the speed bars are **not** narrowed despite the
   queue clearing.

Net: `π_cases` **held at 0.74**, `π_deaths` **held at 0.85**; case median **8.576 → 8.523 d**, death median
**4.077 → 4.046 d**; case far tail **held at F(34) = .969**, death far tail **restored .946 → .953**. The blended case
headline is **0.914** (unchanged in value, differently composed: pure-B 0.894 → **0.893**) and the death headline
**0.739 → 0.738** (pure-B 0.695 → **0.693**).

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation. Rows re-read 2026-10-01 → **2026-11-07**; last row `DRC,2026-11-07,10920,5323,2940,,,1010,`. **The 2026-10-30 deaths cell, blank last round, now carries 5 058** (§2e). **There is no 2026-11-02 row at all** (§3.2). The 2026-10-25 isolation blank and the 2026-10-07 / 2026-10-08 case-and-death blanks persist |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror now reaches **`latest_date` 2026-11-06**, `latest_value` **10 878 / 5 302 / 2 919 / 1 016**, `downloaded_this_run: true`. `insp_fallback` `date "2026-11-07"`, `report_number "177"`, values **10 920 / 5 323 / 2 940 / 1 010** (the anchor), `post_url` `insp.cd/sitrep-n177-mve-bdbv-07-11-2026/`, pdf `SitRep_MVE_RDC_N177_07-11-2026_final_corrige.pdf`. **New `github_parser_conflicts` entries: 2026-10-30** (deaths GitHub 5 058 vs parser 5 372, GitHub retained — the harmonisation resolution) and **2026-11-06** (cases GitHub 10 878 vs parser 10 879; recovered 2 919 vs 2 935; GitHub retained). **No `insp_gap_fallbacks` entry for 2026-11-02** |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for a fifth consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1138): day-by-day narrative for SitReps **N°170 → N°177**, i.e. 31 Oct, 1 Nov, **3–7 Nov** (no 2 Nov entry) — daily new cases with provincial split, confirmed deaths split community / treatment-centre, samples analysed and positivity, cumulative national totals, affected-health-zone counts (unchanged at **67 of 178, 37.6%**, all week); **the WHO ESR 24 paragraph (data as of 1 November)**. Ituri record (line 2271): provincial cumulatives 7 412 (31 Oct) → **7 614 / 3 594** (7 Nov). North Kivu record (line 6800): 2 479 (31 Oct) → 2 518 / **1 395** (1 Nov) → **2 697 / 1 478** (7 Nov), plus ESR 24's NK 21-day comparison. Haut-Uélé (19377), Nord-Ubangi (24466) and health-zone records (3034 Mongbwalu, 3917 Rwampara, 4835 Bunia, 5687, 7523, 8316, 9705, 11435, 12524 Beni) used for the provincial reconciliation of §2c |
| `data/npi-summaries/npi_summary.json` | line 1003 (**alert cascade 1, 3, 4, 5, 6 Nov**: alerts, live/death split, verified, validated, investigated, transferred, uninvestigated, reporting provinces; plus WHO's 26 Oct – 1 Nov weekly aggregate); 2200 (**contact follow-up 1, 3, 4, 5, 6 Nov with denominators and provincial rates**, incl. the Tshopo strike/insecurity notes and the Bafwasende stoppage); 3228 (**Ituri safe-burial alerts / burials / bodies swabbed / swab failures 1, 3, 4, 5 Nov**); 4216 (**national laboratory enumeration 1, 3, 4, 5, 6 Nov with per-province samples and positives**, incl. the Beni/Butembo received-vs-analysed gaps); 6640 (**patients in isolation with provincial confirmed/suspected splits 1, 3, 4, 5, 6 Nov**); 16016 (**North Kivu burial pillar 1, 3, 4, 5 Nov incl. burials postponed to the following day**); 10020, 21539, 22820, 24974, 28392 (ring/decontamination coverage, Tshopo's unswabbed bodies, Bas-Uélé's providers' strike, NK burial escorts). **No DRC entry later than 6 November exists in this file** |
| `data/context-summaries/context_summary.json` | 4767 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**, the most recent onset week shaded as potentially incomplete; WHO shading its most recent epi week and warning that increases may "reflect retrospective data reconciliation (batch reporting)"; the July North Kivu harmonisation precedents; the **3 066 of 3 874 = 79.1%** onset-curve completeness at 3 August — **still the newest such reading in the repo**); 5951 (contact-tracing history and WHO's 26 Oct – 1 Nov workload/performance aggregate); 16110 (**the Ituri health-zone table of 16 October carries 493 confirmed deaths "to be allocated"** — still the newest reading, now **22 days dark** at the anchor); 27136 (**onset→death median 8 days**, still the newest such figure); 29727, 36093 (alert-pipeline and IPC weekly aggregates incl. the 6 November transfer jump to 97.4%); 39703 (**laboratory network as of 19 October 2026: 26 active laboratories, reported combined capacity of more than 5 000 samples a day**, with WHO's note that detection capacity now depends on sustaining existing laboratories rather than adding more); 41630 (**the 29 October harmonisation and Africa CDC's adoption of it in its 1 November brief**) |
| `data/pharma-summaries/pharma_summary.json` | lines 343, 2505, 7270, 7821, 8374 only, and only for (i) the **"7 November 2026 (reported 8 November 2026)" publication tag**, which establishes the D+1 convention used in §4.1, together with the **absence of any "(reported 3 November 2026)" tag** that confirms the missing 2 November data day, and (ii) the **isolation / hospitalisation stock counts** of 7 November (Ituri 79 admissions against 71 discharges, 130 confirmed + 228 suspected remaining) |

**Safety boundary.** Only population-level surveillance aggregates were taken from these files: counts, coverage
rates, verification / investigation / transfer percentages, sample *volumes* and *positivity*, bed and isolation
stocks, burial-alert and carry-over counts, and the nominal count of laboratories and their nominal daily sample
capacity. **No laboratory, sampling, diagnostic, clinical-management, infection-prevention, dosing, vaccination or
other operational-protocol content was retrieved, restated or used, and none is reproduced here.** Several source
records mix such material with the epidemiological aggregate (the laboratory-network, case-management, vaccination,
decontamination and logistics paragraphs in particular — e.g. the platform and instrument descriptions attached to
the laboratory count, the equipment notes in the 1 November laboratory paragraph, and the vaccination-pillar
entries); in every case only the aggregate was used and the rest ignored. Where a passage could not be separated
cleanly it was left out. No per-specimen turnaround time was sought.

---

## 2. Frame

**a) Calendar.** 2026-11-01 was established as a Sunday last round. 1 Nov + 7 = **8 Nov**, a Sunday; 8 Nov + 2 =
**10 Nov**, a Tuesday — exactly as the pipeline contract states. `current_week_ending` = the latest Sunday on or
before `forecast_date` = **2026-11-08**. ISO week 45 of 2026 runs Mon **2026-11-02** → Sun **2026-11-08**; that is the
cohort.

**b) Anchor — one day short of the week-end, again.** The processed CSV's last row with cumulative confirmed cases or
deaths is **2026-11-07** (**10 920 / 5 323**, INSP SitRep N°177 via the `insp_fallback` block). So
`anchor_date = 2026-11-07`, `anchor` = **10 920 cumulative confirmed cases** and **5 323 cumulative confirmed
deaths**. Six of the seven cohort days have had a reporting opportunity; **Sunday 8 November has not** (and
Monday 2 November had one that was not taken, §3.2). Effective publication gap anchor → `forecast_date` = **3 days**,
the same as last round. Consequence: the 0.6 A / 0.4 B publication blend stays (§4.1).

**c) Reconstructed daily series for the cohort week** (SitReps N°171–N°177; every value cross-checked against the
CSV):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE | samples (pos) |
|---|---|---|---|---|---|---|---|
| Sun 1 Nov | N°171 | 10 532 ✓CSV | 65 (NK 39, Ituri 19, HU 7) | 5 126 ✓CSV | 23 | 20 + 3 | 464 (65, 14.0%) |
| **Mon 2 Nov** | **— no report —** | *(no CSV row)* | **74 implied** (Ituri 31, NK 39, others 4) | *(no CSV row)* | **38 implied** | n/a | n/a |
| **Tue 3 Nov** | N°173 | **10 668** ✓CSV | **62** (NK 36, Ituri 23, HU 3) | **5 198** ✓CSV | **34** | 18 + 16 | 441 (62, 14.1%) |
| **Wed 4 Nov** | N°174 | **10 741** ✓CSV | **73** (NK 36, Ituri 30, HU 6, Tshopo 1) | **5 230** ✓CSV | **32** | 23 + 9 | 526 (73, 13.8%) |
| **Thu 5 Nov** | N°175 | **10 803** ✓CSV | **62** (NK 32, Ituri 28, HU 1, Tshopo 1) | **5 267** ✓CSV | **37** | 22 + 15 | 454 (62, 13.7%) |
| **Fri 6 Nov** | N°176 | **10 878** ✓CSV (narrative 10 879) | **76** (Ituri 47, NK 24, HU 4, N-Ubangi 1) | **5 302** ✓CSV | **35** | 22 + 13 | 456 (76, 16.7%) |
| **Sat 7 Nov** | N°177 | **10 920** ✓CSV | **41** (Ituri 24, NK 12, HU 5) | **5 323** ✓CSV | **21** | 12 + 9 | 423 (41, 9.7%) |
| **Sun 8 Nov** | — | *(no report; outside the series)* | — | — | — | — | — |

Province sums check on every reported day: 36+23+3 = 62 ✓; 36+30+6+1 = 73 ✓; 32+28+1+1 = 62 ✓; 47+24+4+1 = 76 ✓;
24+12+5 = 41 ✓. Death splits: 18+16 = 34 ✓; 23+9 = 32 ✓; 22+15 = 37 ✓; 22+13 = 35 ✓; 12+9 = 21 ✓.

Six-day cohort totals (2–7 Nov), from the cumulative series:
cases 10 920 − 10 532 = **388**; stated 3–7 Nov = 62+73+62+76+41 = **314** ⇒ **74 on the unreported 2 November day**;
deaths 5 323 − 5 126 = **197**; stated 3–7 Nov = 34+32+37+35+21 = **159** ⇒ **38 on 2 November**.

Provincial cross-check over 2–7 Nov (all from `spread_summary.json`):
**Ituri** cumulative 7 431 (1 Nov) → 7 485 → 7 515 → 7 543 → 7 590 → **7 614**; 7 614 − 7 431 = **183** cases, against
stated 3–7 Nov 23+30+28+47+24 = 152 ⇒ **31 on 2 November**. Ituri deaths 3 492 → **3 594** = **102**.
**North Kivu** cumulative 2 518 / 1 395 (1 Nov) → 2 593 → 2 629 → 2 661 → 2 685 → **2 697 / 1 478**;
2 697 − 2 518 = **179** cases, against stated 36+36+32+24+12 = 140 ⇒ **39 on 2 November**. NK deaths
1 478 − 1 395 = **83**.
**Others** = 388 − 183 − 179 = **26** cases (Haut-Uélé 3+6+1+4+5 = 19, Tshopo 0+1+1+0+0 = 2, Nord-Ubangi 1, plus
**4 on 2 November**) and 197 − 102 − 83 = **12** deaths. Every provincial chain closes exactly.

Death shares used in §3.3 and §3.6: **Ituri 102/197 = 0.517766**, **North Kivu 83/197 = 0.421320**,
**others 12/197 = 0.060914** (sum 1.000000 ✓). Last round: 0.5231 / 0.4120 / 0.0648 — essentially unchanged.

**d) Country scope — DRC only, as specified.** Uganda remains ended; France, Kenya, Nigeria and now the United
Kingdom (a medical evacuation by private jet from Bunia airport of a confirmed frontline-worker case from Butembo,
reported 5–6 November) are imported / medevac events only. None of this enters this CSV; cross-border risk is the
spillover forecast's business.

**e) Repo-series integrity — last round's +314 is gone, and a new ±1 conflict appeared.**

The 30 October cell that was blank last round now reads **5 058**, which is exactly the pre-harmonisation chain
(5 026 + 32). The metadata's `github_parser_conflicts` entry for 2026-10-30 records GitHub **5058** against parser
**5372** with `github_retained`. Arithmetic, as now carried by the series:

    30 Oct : 5 026 + 32 = 5 058 ✓ (series)        [SitRep N°169 as parsed published 5 372 ⇒ +314, rejected]
    31 Oct : 5 058 + 45 = 5 103 ✓ (series)
     1 Nov : 5 103 + 23 = 5 126 ✓ (series)  — and WHO ESR 24 independently reports 5 126 at 1 November
    Ituri  : 3 436 + 19 + 28 + 9 = 3 492 at 1 November ✓ (pre-harmonisation chain, unbroken)

**Disagreement with the series, noted:** Africa CDC's continental brief of **1 November 2026** carries the
harmonisation forward (Ituri 3 436 → 3 750, national case fatality 51.6%) and states that the mortality series
published before the revision cannot be compared with those published after it. INSP's own running series and WHO's
ESR 24 do not. This forecast follows the series (and WHO), and treats the residual possibility that ~314 Ituri deaths
genuinely sit outside the national count as a **tail risk**, not as the central case — the reverse of last round's
weighting (§6.0, §6.1 item 2).

A new, trivial conflict at **2026-11-06**: cases GitHub **10 878** vs parser **10 879** (GitHub retained), recovered
2 919 vs 2 935. On the series this produces −1 at 6 November (10 878 − 10 803 = 75 against a stated 76) and +1 at
7 November (10 920 − 10 878 = 42 against a stated 41); the pair nets to zero and is the whole of the week's case-side
"revision".

*Unresolved items carried forward:* the GitHub mirror reaches only 2026-11-06, so **7 November rests on the INSP
fallback parser alone**; the 2026-11-02 data day is absent from every source in the repo; the 2026-10-07 / 2026-10-08
blanks, the 9 065/9 066 conflict at 11 October, the 2026-08-05 blank, the 2026-10-27 isolation conflict (936 vs 36),
the suspect columns ending 2026-08-04 / 2026-07-11, the mislabelled `national_suspected_cases_in_isolation` column and
the `insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25 are unchanged. The 7 November Ituri isolation line is
internally inconsistent ("363 patients (130 confirmed and 228 suspected)", 130 + 228 = 358).

**f) Horizons.** `+1` **2026-11-15**, `+2` **2026-11-22**, `+3` **2026-11-29**, `+4` **2026-12-06**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 8 Nov + 7 = 15 Nov; + 14 = 22 Nov; + 21 = 29 Nov; + 28 = 6 Dec; all
Sundays), matching the pipeline contract's "first four Sundays strictly after `forecast_date` 2026-11-10".

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments, and the restored WHO cross-check

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-09-27 | 8 116 | 383 | 3 924 | 192 |
| 2026-10-04 | 8 603 | 487 | 4 148 | 224 |
| 2026-10-11 | 9 066 | 463 | 4 381 | 233 |
| 2026-10-18 | 9 552 | 486 | 4 602 | 221 |
| 2026-10-25 | 10 060 | 508 | 4 887 | 285 |
| 2026-11-01 | **10 532** | **472** | **5 126** | **239** |
| **2026-11-08 (cohort)** | **10 920 at 7 Nov** | **388 in 6 days** (314 stated over 5) | **5 323 at 7 Nov** | **197 in 6 days** (159 stated over 5) |

Matched Mon–Sat comparison (the only like-for-like window, since Sunday 8 November is unobserved):

    cases  : week 44 (26–31 Oct) 10 467 − 10 060 = 407  ;  week 45 (2–7 Nov) 10 920 − 10 532 = 388
             388 / 407 = 0.953317  ⇒ −4.67%
    deaths : week 44 5 103 − 4 887 = 216                ;  week 45 5 323 − 5 126 = 197
             197 / 216 = 0.912037  ⇒ −8.80%
    incremental CFR, Mon–Sat : 216/407 = 53.07%  →  197/388 = 50.77%   ⇒ −2.30 points
    cumulative CFR : 5 323 / 10 920 = 48.746%   (31 Oct 48.753% ; 24 Oct 48.585%)

**The independent cross-check is back.** `spread_summary.json` carries **WHO External Situation Report 24, data as of
1 November 2026**, which reports cumulative **10 532 / 5 126** (= the series to the unit), 67 affected health zones of
which 45 (67.2%) reported a confirmed case in the most recent 21 days, and **1 466 confirmed cases notified
12 October – 1 November against 1 333 in the preceding 21 days (+10.0%)**. Both 21-day figures reproduce the series
exactly (10 532 − 9 066 = 1 466; 9 066 − 7 733 = 1 333), which pins WHO's windows and confirms that **no retrospective
revision of the notification series occurred between 20 September and 1 November**. Its weekly equivalents:

    cases  : 1.10^(1/3)       : ln 1.09977 = 0.095085 , /3 = 0.031695 , exp = 1.032203  ⇒ +3.22% / week
    deaths : series analogue on the same windows — 12 Oct – 1 Nov 5 126 − 4 381 = 745 ;
             21 Sep – 11 Oct 4 381 − 3 732 = 649 ; 745/649 = 1.147920 over 21 days
             ln 1.147920 = 0.137945 , /3 = 0.045982 , exp = 1.047055                    ⇒ +4.71% / week

Both Mon–Sat readings are below 1 while both 21-day equivalents are above 1. The conflict is the justification for
keeping **uniform** within-week occurrence weights (§4.1); the sensitivity is computed there and is −0.001 (cases) /
−0.004 (deaths) on the headline.

### 3.2 Measured retrospective (backfill) magnitudes — a missing publication day, closed in one day

Cases (stated new vs cumulative difference, day by day):

     2 Nov  (no report)                ; implied 74
     3 Nov  10668 − 10532 = 136 over two days ; stated 62  ⇒ 74 on 2 Nov, 0 revision
     4 Nov  10741 − 10668 =  73 ; stated 73 ⇒   0
     5 Nov  10803 − 10741 =  62 ; stated 62 ⇒   0
     6 Nov  10878 − 10803 =  75 ; stated 76 ⇒  −1   ← the GitHub/parser 10 878 vs 10 879 conflict (§2e)
     7 Nov  10920 − 10878 =  42 ; stated 41 ⇒  +1   ← the same conflict, reversed
    ---------------------------------------------------------
    net revision over the cohort week = 0 (the ±1 pair cancels)

Deaths:

     3 Nov  5198 − 5126 = 72 over two days ; stated 34 ⇒ 38 on 2 Nov, 0 revision
     4 Nov  5230 − 5198 = 32 ; stated 32 ⇒ 0
     5 Nov  5267 − 5230 = 37 ; stated 37 ⇒ 0
     6 Nov  5302 − 5267 = 35 ; stated 35 ⇒ 0
     7 Nov  5323 − 5302 = 21 ; stated 21 ⇒ 0
    ---------------------------------------------------------
    net revision over the cohort week = 0

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0 →
0 → 0 → 0 → −1 → −10 (w43) → +3 (w44) → **0 (w45)**.
Death side: +15 (w32) → +3 (w33) → 0 (w34–w42) → −1 (w43) → 0 on the series (w44) → **0 (w45)**, with the ±314
published-report excursion of 30–31 October now **removed from the series by the combiner** (§2e).

**The 2 November publication gap, sized.** 74 cases and 38 deaths — **19.1%** and **19.3%** of the week's six-day
totals — had no same-day report and appeared in full in the next day's cumulative. Three readings follow:

- the publication chain **can skip a day**, which is pure horizon-0 truncation risk for any cohort day late in the
  week (argues the SLOW corner is real);
- the skipped content was recovered **in one day, in full** (argues a **fast `+1`**, and is the main reason the FAST
  speed corner is made slightly more extreme than last round's);
- it is a *notification-date* event and says nothing directly about occurrence-date fill-in (the standing caveat
  below).

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is (approximately)
stable. They say nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives;
cases with onset in 2–8 November that are not yet confirmed simply appear in *later* weeks' notification counts. That
is precisely the recoverable delay estimated here, and it is why `unreported_this_week` is large while measured
retrospective revision is zero.

A third, independent identity holds on **every one of the five reported cohort days**: the day's national laboratory
positives equal the day's national new confirmations — 62, 73, 62, 76, 41 against stated 62, 73, 62, 76, 41
(`npi_summary.json` line 4216). The laboratory-to-report step therefore adds **no** measurable delay once a specimen
has been analysed; the binding constraints are upstream (§3.3) and in provincial reconciliation.

**The death *attribution* backlog: still 493, now 22 days dark.** `context_summary.json` line 16110 states that the
**Ituri health-zone table of 16 October 2026 carries 493 confirmed deaths as "to be allocated"**, against 223/233 in
late August, 339 on 31 August, 387 on 7 September and 408 on 8 September. No newer enumeration exists in the repo; the
block is **22 days dark** at the anchor. It remains the single largest unquantified death-side tail risk, and it is why
the death far tail is restored only to **.953** and not to the pre-harmonisation **.955**.

### 3.3 Confounders: testing broadened, the queue cleared, contact follow-up fell

*Laboratory throughput and positivity — national, from `spread_summary.json` line 1138 and `npi_summary.json`
line 4216:*

| day | national samples | national positives | positivity |
|---|---|---|---|
| 1 Nov | 464 | 65 | 14.0% |
| **2 Nov** | **— no report —** | — | — |
| **3 Nov** | **441** | **62** | 14.1% |
| **4 Nov** | **526** | **73** | 13.8% |
| **5 Nov** | **454** | **62** | 13.7% |
| **6 Nov** | **456** | **76** | 16.7% |
| **7 Nov** | **423** | **41** | 9.7% |

    cohort week (3–7 Nov, five reported days)
    Σ samples   = 441 + 526 + 454 + 456 + 423 = 2 300  ⇒ mean volume 460.00 / day
    Σ positives =  62 +  73 +  62 +  76 +  41 =   314  (= the five days' stated confirmations exactly)
    positivity  = 314 / 2 300 = 13.652%

    matched comparison
      week 45 (3–7 Nov)   : 2 300 samples, 314 positives ⇒ 460.00 / day at 13.652%
      week 44 (26–31 Oct) : 2 635 samples, 404 positives ⇒ 439.17 / day at 15.333%
    ⇒ volume      439.17 → 460.00 = **+4.74%**
       positivity 15.333% → 13.652% = **−1.68 points** (an 11.0% relative fall)
       positives/day 67.3 → 62.8 = −6.7%

**Reading.** Volume up ~5% with positivity down 1.7 points is the textbook **broadening** signature: the net is being
cast more widely and catching proportionally fewer positives. It is the mirror image of last round and argues
*upward* for `π_cases`.

**Capacity versus load.** WHO reports for 19 October **26 active laboratories with a reported combined capacity of
more than 5 000 samples a day** (`context_summary.json` line 39703), adding that detection capacity now depends on
sustaining existing laboratories rather than adding more. Against an actual 460.00/day that is **~9.2%
utilisation** (week 44 ~8.8%), so the nominal constraint is not binding. The *operational* comparison: validated
suspects arrive at **526.67/day** against **460.00** samples analysed per day, **+66.7/day of queue-forming
pressure** — better than week 44's +95.5/day but still positive. Two explicit received-but-not-analysed gaps appear in
the cohort week: **232 of 279 samples received at Beni/Butembo analysed on 5 November (47 outstanding)** and
**298 of 302 on 6 November (4 outstanding)**.

*Alert cascade — the pipeline cleared further* (`npi_summary.json` line 1003):

| day | alerts | live + deaths | verified | validated | % of alerts | investigated | % | transferred | uninvestigated | provinces |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 Nov | 2 758 | 2 653 + 105 | 2 755 (99.9%) | 342 | 12.4 | 337 | 98.5 | 197 | 5 | 6 |
| **2 Nov** | **— no report —** | — | — | — | — | — | — | — | — | — |
| **3 Nov** | 3 898 | 3 707 + 191 | 100.0% | 502 | 12.9 | 502 | 100.0 | 227 | 0 | 5 |
| **4 Nov** | 3 972 | 3 809 + 163 | 100.0% | 539 | 13.6 | 539 | 100.0 | 280 | 0 | 5 |
| **5 Nov** | 3 885 | 3 715 + 170 | 3 883 (99.9%) | 559 | 14.4 | 546 | 97.7 | 280 | 13 | 6 |
| **6 Nov** | 4 176 | 4 012 + 164 | **3 855 (92.3%)** | 506 | 13.1 | 506 | 100.0 | **493** | 0 | 6 |
| **7 Nov** | **— not in `npi_summary.json`** | — | — | — | — | — | — | — | — | — |

    Σ alerts (3–6 Nov)  = 3 898 + 3 972 + 3 885 + 4 176 = **15 931** ⇒ 3 982.75 / day  (week 44: 3 629.0 / day)
    Σ validated         =   502 +   539 +   559 +   506 = **2 106**  ⇒ **526.50 / day** (week 44: 534.67)
    validated-suspect rate among alerts = 2 106 / 15 931 = **13.219%**  (week 44: 14.733%)
    Σ investigated      =   502 +   539 +   546 +   506 = **2 093**
       ⇒ 2 093 / 2 106 = **99.38%** investigated (week 44: 94.79%) ; uninvestigated = **13** (week 44: 167)
    Σ transferred       =   227 +   280 +   280 +   493 = **1 280**
       ⇒ 1 280 / 2 106 = **60.78%**  (week 44: 49.75%) ⇒ +11.0 points
    unverified / unclassified stock = 0 + 0 + 2 + 321 = **323** over four days = **80.75 / day**
       (week 44: 320 over six days = 53.3 / day)   ⇒ **+51% per day**, entirely the 6 November failure

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification / classification over the four days = 323 alerts
    validated-suspect rate among alerts                      = 13.219%
    ⇒ suspects implicitly pending from alerts                ≈ 323 × 0.13219 = 42.7
    plus validated suspects not yet investigated             = 13
    ⇒ total suspects in the pipeline                         ≈ 55.7  ( = 0.106 days of the 526.5/day inflow )
    positivity among tested suspects over the same four days = 273 / 1 877 = 14.545%
    ⇒ confirmations implicitly pending                       ≈ 55.7 × 0.14545 = 8.10 ≈ **8**
                                                             = 8 / 273 = **3.0% of those four days' confirmations**
                                                             (week 44 8.2% ; w43 11.9% ; w42 5.3% ; w41 0.6% ;
                                                              w40 10.7% ; w38 19.3% ; w37 13.0%)

The lowest reading since week 41 — and it would be near zero but for 6 November alone. WHO's own weekly aggregate for
the *preceding* week (26 Oct – 1 Nov) reproduces INSP exactly (3 550 validated, 3 378 = 95.2% investigated,
1 793 = 53.1% transferred within 24 h, against 54.9% the week before), so the pillar numbers are externally sound.

**The one-to-two-day catch-up, measured directly.** Two independent readings this week:

    (i) the missing 2 November report  : 74 cases and 38 deaths with no same-day publication, recovered IN FULL in
        the 3 November cumulative — a complete one-day recovery of ~19% of the week's totals
    (ii) the 6 → 7 November fall       : 76 then 41 (a 42.3% drop, flagged as such in SitRep N°177), with no
         rebound observable inside the window because 8 November is unreported
    five-day mean = 314 / 5 = 62.8 ; 7 Nov ratio 41 / 62.8 = 0.653 ; 6 Nov 76 / 62.8 = 1.210

Reading (i) is the strongest direct operational-backfill measurement available in the repo at sub-weekly scale and
continues to support a **fast `+1`**. Reading (ii) is a *right-hand* truncation of the observation window, not a
measured failure, and is part of why the level interval is not narrowed.

*Contact follow-up: a material deterioration* (`npi_summary.json` line 2200):

| day | seen / to follow | rate | note |
|---|---|---|---|
| 1 Nov | 30 362 / 36 126 | 84.0% | lowest Tshopo 66.6% (strike and attacks on response teams continuing), NK 79.0% (Beni 64.7%) |
| **2 Nov** | *(rate 84.4% quoted retrospectively in the 3 Nov report; denominators not published)* | 84.4% | — |
| **3 Nov** | 33 281 / 39 667 | 83.9% | five provinces reporting |
| **4 Nov** | 30 882 / 37 364 | 82.7% | five provinces |
| **5 Nov** | 31 419 / 38 054 | 82.6% | — |
| **6 Nov** | 24 930 / 33 053 | **75.4%** | **−7.2 points in a day**; Ituri 80.2%, HU 76.6%, NK 73.4%, **Tshopo 52.0% — Bafwasende data unavailable, response activities stopped for insecurity** |

    Σ seen 120 512 / Σ to follow 148 138 = **81.35%**   (week 44: 85.67%) ⇒ **−4.32 points**
    mean workload 148 138 / 4 = **37 034.5 / day**      (week 44: 36 854.3) ⇒ **+0.5%**

The national threshold is 95% and INSP states the rate remained below it every day. WHO's weekly aggregate for the
preceding week (26 Oct – 1 Nov) records an average workload of **36 750 contacts/day against 31 040 in 19–25 October
(+18.4%)** with performance improving only slightly from 84.3% to 85.4% — so the week-45 fall to 81.35% breaks a rising
trend. **This is the single adverse ascertainment indicator of the round and the reason `π_cases` is held rather than
raised** (§4.1).

*Detection mix — deceased persons a smaller share of positives* (§2c): nationally, **97 of the five reported days'
314 confirmations (30.89%) were community deaths found by post-mortem swab**, down from 33.42% in week 44 and 34.12%
in week 43. Detection still happens very late in the illness for roughly three in ten of the cohort, but the weight
continues to move **out of** the longest pathway.

*Post-mortem ascertainment: Ituri improved slightly, North Kivu's swab coverage slipped below its burial count*
(`npi_summary.json` lines 3228 and 16016; burial data exist for **three** cohort days only):

| day | Ituri burial alerts | burials | bodies swabbed | failures |
|---|---|---|---|---|
| 1 Nov | 73 (incl. 11 postponed) | 49 (67.1%) | **49** | 11 swab failures |
| **3 Nov** | 115 (incl. 6 postponed) | 83 (72.2%) | **75** | teams insufficient at Mangala, Mandima, Damas, Mambasa |
| **4 Nov** | 90 (incl. 16 postponed) | 53 (58.9%) | **49** | **22 swab failures** |
| **5 Nov** | 102 (incl. 15 postponed) | 69 (67.6%) | **75** of 84 | 16 swab failures |

    Ituri swab coverage over the three observed cohort days, same convention as prior rounds (swabbed / alerts)
        = (75 + 49 + 75) / (115 + 90 + 102) = 199 / 307 = **64.82%**   (week 44: 311/491 = 63.34%) ⇒ **+1.48 points**

    North Kivu (line 16016):
        alerts received     : 81 (3 Nov), 100 (4 Nov), — (5 Nov)
        burials carried out : 56, 71, 64  ⇒ Σ 191 ⇒ **63.67 / day**   (week 44: 54.67)
        bodies swabbed      : 53, 69, 61  ⇒ Σ 183  — **swabs < burials on all three days** (week 44: swabs ≥ burials
                              on five of six days)
        coverage against alerts received (3–4 Nov) = 122 / 181 = **67.4%**   (week 44: 336/445 = 75.5%)
        burials postponed to the following day: **23** (3 Nov), the only day published
        ⇒ Little's-law queueing, pooled over the two weeks to avoid resting on one observation:
             postponed Σ = 207 (w44, five days) + 23 (w45, one day) = 230 over six days = 38.33 / day
             burials   Σ = 328 (w44, six days) + 191 (w45, three days) = 519 over nine days = 57.67 / day
             queue ≈ 38.33 / 57.67 = **0.665 d**   (week 44 reading alone: 0.757 d)

**North Kivu's carry-over is still mostly delay, not loss** (burials explicitly postponed to the following day), but
swabs now fall short of burials on every observed day, so **NK eventual coverage is cut 0.92 → 0.90**, a damped move
against a measured coverage fall of 75.5% → 67.4%. Ituri's improvement is real but modest and sits alongside 11–22
swab failures a day and named insufficiency at Mangala, Mandima, Damas and Mambasa. In "others", Tshopo left **seven
bodies unswabbed on 3 November because the provincial decree was not applied** and Bas-Uélé completed **no** safe
burial on 3 November and failed two on 4 November under a providers' strike; the "others" coverage is nevertheless
**kept at 0.60** for comparability, because the group carries only 6.1% of the week's deaths (the alternative 0.58
moves the weighted coverage by 0.0012).

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (§2c)
        Ituri 102/197 = 0.517766 at 0.6482 ; North Kivu 83/197 = 0.421320 at 0.90 ; others 12/197 = 0.060914 at 0.60
        = 0.517766 × 0.6482 + 0.421320 × 0.90 + 0.060914 × 0.60
        = 0.335615 + 0.379188 + 0.036548 = **0.751351 → 0.751**
        (week 44: 0.749 ; w43: 0.762 ; w42: 0.793 ; w41: 0.781 ; w40: 0.793 ; w39: 0.768)

Essentially flat (+0.2 points). This is the main reason **`π_deaths` is held at 0.85**.

*Security, strikes and other standing constraints, all in-repo:* the **Tshopo health-personnel strike and attacks on
response teams, explicitly described as continuing at 1 November**, with Tshopo follow-up at 66.6% then 52.0%;
**Bafwasende (Tshopo) response activities stopped for insecurity on 6 November**; a **providers' strike in Bas-Uélé**
preventing safe burials on 3–4 November; **Tshopo's provincial decree not applied, leaving seven bodies unswabbed on
3 November**; continuing **IPC/burial-team insufficiency at Mangala, Mandima, Damas and Mambasa**; **North Kivu ring
activation incomplete** (17 of 20 on 6 November, with a significant gap at Beni; 9 of 15 and 9 of 16 on 3 and 5
November) and household decontamination at 36.8–61.9%; only **five provinces transmitting alert data on 3 and
4 November**. On the favourable side, the **transfer gap narrowed sharply on 6 November (493 of 506 validated suspects,
97.4%)** and **no new health zone was affected all week (67 of 178, 37.6%)**.

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation, from the CSV, with the measured confirmed/suspected splits from `npi_summary.json`
line 6640 and `pharma_summary.json` line 2505:

| day | national (CSV) | Ituri | Ituri split | North Kivu | NK split |
|---|---|---|---|---|---|
| 1 Nov | 961 | 355 | 130 conf + **225 susp** (0.633803) | 541 | 178 conf + **363 susp** (0.671017) |
| **2 Nov** | *(no row)* | — | — | — | — |
| **3 Nov** | **1 056** | — | — | 634 | 180 conf + **454 susp** (0.716088) |
| **4 Nov** | **1 026** | — | — | 595 | 197 conf + **398 susp** (0.668908) |
| **5 Nov** | **1 020** | 344 | 116 conf + **228 susp** (0.662791) | 578 | 192 conf + **386 susp** (0.667820) |
| **6 Nov** | **1 016** | 344 | 116 conf + **228 susp** (0.662791) | — | — |
| **7 Nov** | **1 010** | 358 | 130 conf + **228 susp** (0.636872) | — | — |

    suspect share of the isolation stock — SIX province-day measurements inside the cohort week
      (0.716088 + 0.668908 + 0.662791 + 0.667820 + 0.662791 + 0.636872) / 6 = 4.015270 / 6 = **0.669212**
      pooled with week 44's six (Σ 3.939179) over twelve province-days
        = (4.015270 + 3.939179) / 12 = 7.954449 / 12 = **0.662871**

    mean national isolation stock over the five observed cohort days
      = (1 056 + 1 026 + 1 020 + 1 016 + 1 010) / 5 = 5 128 / 5 = **1 025.60**   (week 44: 1 011.67) ⇒ +1.4%
    mean daily inflow (validated suspects, 3–6 Nov) = 2 106 / 4 = **526.50 / day** (week 44: 534.67) ⇒ −1.5%
    mean daily laboratory throughput (3–7 Nov)      = 2 300 / 5 = **460.00 / day** (week 44: 439.17) ⇒ +4.7%

Four readings bracket the leg:

    this week's own shares (0.669212) : 1 025.60 × 0.669212 = 686.34 suspects
    pooled shares          (0.662871) : 1 025.60 × 0.662871 = 679.84 suspects

    own shares,    validated-suspect denominator : 686.34 / 526.50 = **1.3036 d**
    pooled shares, validated-suspect denominator : 679.84 / 526.50 = **1.2912 d**
    own shares,    laboratory-throughput denom.  : 686.34 / 460.00 = **1.4921 d**
    pooled shares, laboratory-throughput denom.  : 679.84 / 460.00 = **1.4779 d**

    chosen value : 0.7 × mean(validated readings) + 0.3 × mean(laboratory readings)
                 = 0.7 × (1.3036 + 1.2912)/2 + 0.3 × (1.4921 + 1.4779)/2
                 = 0.7 × 1.29740 + 0.3 × 1.48500 = 0.908180 + 0.445500 = 1.353680  ⇒ take **1.35 d**

Prior rounds: 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → 1.20 → 1.27 → 1.31 →
**1.35**. The leg lengthens **1.31 → 1.35 d (+0.04)**: the isolation stock rose 1.4% and the suspect share rose
0.6565 → 0.6692 while the validated-suspect inflow fell 1.5%, so the measured stock-to-flow ratio genuinely
lengthened, even though laboratory throughput improved.

### 3.5 Right-truncation flags, explicit

- **`anchor_date` is one day short of `current_week_ending`.** The series stops at 7 November; Sunday 8 November has
  had no reporting opportunity at all in the data available. INSP publishes on D+1 — the repo tags the 7 November data
  day as "**reported 8 November 2026**" (`pharma_summary.json` lines 2505, 7270, 7821, 8374) — so the report
  *published* on the week-end carries data only through Saturday. That ambiguity is handled by the 0.6 A / 0.4 B blend
  (§4.1) and is worth **+0.021** on the case headline and **+0.045** on the death headline relative to the pure
  week-end reading.
- **A second cohort day, Monday 2 November, has no report at all** — the first time in this forecast series that a
  cohort week has lost a *publication day* rather than a value (§3.2). Its content (74 cases, 38 deaths) is visible
  only as a two-day jump in the 3 November cumulative.
- **Pillar data stop at 6 November**, so the alert cascade, contact follow-up, laboratory enumeration and isolation
  splits cover four of seven cohort days and the burial pillar only three.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4767): national trends "should be
  interpreted cautiously given reporting delays and retrospective data reconciliation", and increases may "reflect
  retrospective data reconciliation (batch reporting) and therefore do not necessarily represent new infections or
  deaths that occurred during the reporting period", with the shaded area of the most recent epidemiological week of
  its curve again marking the data as incomplete.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete".
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%**. Roughly **one confirmed case in five
  still never acquires an onset date**. This reading is now **fourteen weeks stale**.
- **Onset→death median 8 days** (WHO, `context_summary.json` line 27136, still the newest such figure): "a median
  interval of eight days from symptom onset to death, with almost half of deaths occurring within the first week of
  illness".
- **Pillar-level reporting gaps inside the cohort week itself** (§3.3): only five provinces transmitted alert data on
  3 and 4 November; 321 alerts left unverified on 6 November; 13 validated suspects uninvestigated on 5 November;
  Bafwasende's contact data unavailable on 6 November because response activities had been stopped for insecurity;
  47 samples received but not analysed at Beni/Butembo on 5 November.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases over the six cohort days (series) = 197 / 388 = 0.5077   (week 44: 216/407 = 0.5307)
    incremental CFR on full weeks : 50.3% → 45.5% (18 Oct) → 56.1% (25 Oct) → 47.0% (1 Nov, 239/472)
                                    → **50.77% (Mon–Sat, week 45)**
    cumulative CFR : 48.22% (4 Oct) → 48.18% (18 Oct) → 48.753% (31 Oct) → **48.746% (7 Nov)**

Community-death share of confirmed deaths, national, 3–7 November (§2c):

    community : 18 + 23 + 22 + 22 + 12 =  97
    total     : 34 + 32 + 37 + 35 + 21 = 159
    share     : 97 / 159 = 0.610063  ⇒ take **0.610**
    (the 38 deaths of the unreported 2 November day have no published split; applying 0.610 to them gives
     120 of 197 = 0.609 over the full six days — the same figure to three decimals)
    (week 44 0.625 ; w43 0.600 ; w42 0.611 ; w41 0.638 ; earlier 0.641 → 0.621 → 0.603 → 0.683 → 0.68 → 0.62)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds, on the six-day series
totals 388 cases / 197 deaths):

    post-mortem-confirmed (community deaths)         : 197 × 0.610 = 120 ⇒ 120 / 388 = 0.309278  (w44 0.334158)
    confirmed alive, then died in a treatment centre : 197 − 120  =  77 ⇒  77 / 388 = 0.198454  (w44 0.200495)
    confirmed alive and surviving                    : 388 − 197  = 191 ⇒ 191 / 388 = 0.492268  (w44 0.465347)
                                                       (0.309278 + 0.198454 + 0.492268 = 1.000000 ✓)

Weight moved further **out of** the post-mortem pathway and into the surviving pathway (+0.027), continuing last
round's shift. This is the dominant driver of the shorter case mean.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.174 d**, a *death-weighted provincial blend* (Ituri 102 deaths = 51.7766%, North Kivu 83 =
  42.1320%, others 12 = 6.0914%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒
  1.0 d, so slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.6482 : 1.4 − 1.3746 × (0.6482 − 0.549) = 1.4 − 0.136360 = **1.264 d**  (w44 1.284)
      North Kivu                   : pooled burial-pillar queue 0.665 d (§3.3) plus the same 0.37 d of same-day
                                     handling used in prior rounds ⇒ **1.035 → 1.04 d**               (w44 1.127)
      others     , coverage ≈0.60  : 1.4 − 1.3746 × 0.051 = **1.330 d**
      blend : 0.517766 × 1.264 + 0.421320 × 1.04 + 0.060914 × 1.330
            = 0.654456 + 0.438173 + 0.081016 = 1.173645  ⇒ take **1.174 d**   [week 44: 1.222 d]

- **swab → national report = 1.35 d** (§3.4).
- **contact-derived detection share ≈ 0.23**, **held**. For a rise: investigation of validated suspects
  94.79% → 99.38% with uninvestigated 167 → 13; transfer 49.75% → 60.78% (97.4% on 6 November); the implied pending
  queue 8.2% → 3.0%; testing broadened; the post-mortem share of confirmations 33.42% → 30.89%; the incremental CFR
  down 2.3 points. Against the rise: **contact follow-up 85.67% → 81.35%**, 75.4% on 6 November, Tshopo 52.0% with
  response activities stopped for insecurity at Bafwasende, North Kivu 73.4%; the 6 November verification failure
  (92.3%, 321 unverified); the missing 2 November day; pillar data ending at 6 November. Since the contact share is
  *precisely* the quantity contact follow-up measures, the two sides are treated as offsetting and the share is
  **held at 0.23**.

Weighted mean occurrence(onset) → national-report for **cases** (every pathway embeds the laboratory leg, so all
three move with the +0.04 d of §3.4; the prior round's components at a 1.31-d leg were community 10.532,
treatment-centre 8.040, contact-derived 4.040, late presenter 8.415):

    community-death pathway : 8.0 onset→death + 1.174 to swab + 1.35 lab = 10.524 d
    treatment-centre pathway: 8.000 + 0.08                               =  8.080 d
    surviving pathway       : 0.23 × 4.080 + 0.77 × 8.455 = 0.93840 + 6.51035 = 7.44875 d

    0.309278 × 10.524   = 3.254842
  + 0.198454 ×  8.080   = 1.603508
  + 0.492268 ×  7.44875 = 3.666782
  = **8.525132 days**       (week 44: 8.578972 d)

Decomposition of the −0.053840 d, each step computed by hand:

    (a) new legs, OLD weights (.334158/.200495/.465347) and contact share 0.23 :
        0.334158 × (10.524 − 10.532) + 0.200495 × (8.080 − 8.040) + 0.465347 × (7.44875 − 7.40875)
      = −0.002673 + 0.008020 + 0.018614 = **+0.023961**   ⇒ 8.578972 + 0.023961 = 8.602933
        ( = +0.040 lab leg at weight 1, −0.048 death→swab at weight 0.334 )
    (b) new weights, contact share unchanged : 8.525132 − 8.602933 = **−0.077801**
    total : +0.023961 − 0.077801 = **−0.053840**  ✓  (8.578972 − 0.053840 = 8.525132 ✓)

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~61.0% of them, and
near-simultaneous for the treatment-centre fraction:

    core mean = 0.610 × (1.174 swab + 1.35 lab + 1.0 provincial aggregation) + 0.390 × 1.80
              = 0.610 × 3.524 + 0.390 × 1.80 = 2.149640 + 0.702000 = **2.851640 d**   (week 44: 2.8825 d)

That 2.85 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used in
the last ten rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.0516 d** (week 44:
4.0825). The far tail remains heavier than the case tail — the Ituri allocation block stands at **493 with zero
clearance** (16 October reading, 22 days dark at the anchor); Ituri burial swabs failed on 11–22 bodies a day; North
Kivu swabbed fewer bodies than it buried on all three observed days; Africa CDC and INSP disagree by 314 deaths on the
Ituri total; and the mortality pyramid rests on a 79.1%-complete onset curve.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 A / 0.4 B.** `anchor_date` (7 Nov) is one day short of
`current_week_ending` (8 Nov), so the blend used in every round since late September is retained.

- **Convention A (anchor-limited, weight 0.6).** Cut-offs **7 Nov, 14 Nov, 21 Nov, 28 Nov, 5 Dec**. This is what the
  repo can actually show, and it matches INSP's D+1 publication rule (the report published on Sunday 8 November
  carries the Saturday 7 November data day — tagged explicitly "(reported 8 November 2026)"). Sunday 8 November has
  **−1** days available, so it contributes `F = 0` at h = 0.
- **Convention B (week-end, weight 0.4).** Cut-offs **8 Nov, 15 Nov, 22 Nov, 29 Nov, 6 Dec** — the literal reading of
  the spec's "reported by `current_week_ending`".

Days available (occurrence day → days to each cut-off):

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 2 Nov | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 3 Nov | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 4 Nov | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 5 Nov | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 6 Nov | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 7 Nov | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 8 Nov | −1 (F=0) | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

**Within-week occurrence weights — uniform, with the sensitivity stated.** Both Mon–Sat growth readings are **below**
1.0 (cases 0.953317, deaths 0.912037), which argues for declining weights, while the 21-day equivalents are above 1
(+3.22%/wk cases from WHO ESR 24, +4.71%/wk deaths from the series on WHO's windows). Given the direct conflict,
uniform is the honest middle:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

**Sensitivity, computed by hand (convention B, horizon 0).** Weighting the seven days by the observed Mon–Sat growth:

    cases, daily factor 0.953317^(1/7) : ln 0.953317 = −0.047808 , /7 = −0.0068297 , exp = 0.9931936
      normalised w = (0.145800, 0.144807, 0.143822, 0.142843, 0.141871, 0.140905, 0.139946)  (Mon…Sun)
      Σ w F = .145800×.319 + .144807×.251 + .143822×.189 + .142843×.129 + .141871×.074
             + .140905×.034 + .139946×.012
            = .046510 + .036347 + .027182 + .018427 + .010498 + .004791 + .001679 = 0.145434
      against 0.144000 uniform ⇒ ×π 0.74 ⇒ the case headline would fall by **0.001**

    deaths, daily factor 0.912037^(1/7) : ln 0.912037 = −0.092075 , /7 = −0.0131535 , exp = 0.9869326
      normalised w = (0.148555, 0.146614, 0.144698, 0.142807, 0.140941, 0.139099, 0.137281)
      Σ w F = .148555×.617 + .146614×.562 + .144698×.497 + .142807×.390 + .140941×.271
             + .139099×.145 + .137281×.043
            = .091658 + .082397 + .071915 + .055695 + .038195 + .020169 + .005903 = 0.365932
      against 0.360714 uniform ⇒ ×π 0.85 ⇒ the death headline would fall by **0.004**

Uniform weights stand; both sensitivities are absorbed into the lower half of the level intervals (§4.4).

**`π`.** `π_cases = 0.74` (**held**) and `π_deaths = 0.85` (**held**).

`π_cases` held at 0.74. The ascertainment arithmetic is two-sided and, unusually, the two sides are of comparable
size:

- For a *rise*: **sample volume up 4.74% with positivity down 1.68 points** — a clear broadening; the **incremental
  CFR down 2.30 points to 50.77%**; the **post-mortem share of confirmations 33.42% → 30.89%**; **investigation of
  validated suspects 94.79% → 99.38%** with uninvestigated 167 → 13; **transfer 49.75% → 60.78%**; the **implied
  pending-confirmation queue 8.2% → 3.0%**; **alert volume up 9.7%** (3 629 → 3 983/day); the day's laboratory
  positives equalling the day's confirmations **5 of 5**; and the restored **WHO cross-check reproducing INSP at three
  independent points**.
- For a *fall*: **contact follow-up down 4.32 points to 81.35%**, 75.4% on 6 November, with **Tshopo at 52.0% and
  Bafwasende's response activities stopped for insecurity**, North Kivu at 73.4% and the Tshopo strike/attacks
  described as continuing; the **6 November verification failure** (92.3%, 321 unverified); the **entirely missing
  2 November report**; pillar data ending at 6 November; Beni/Butembo receiving 47 more samples than it analysed on
  5 November.

The judgement: contact follow-up is the *direct* measure of whether living, non-fatal cases are found, and it
deteriorated materially on a flat workload with a named security cause. The improvements in verification,
investigation, transfer and queue size are **speed** signals, not **completeness** signals, and the right place for
them is the delay *shape*. So `π_cases` is **held at 0.74** and the queue evidence is spent on a faster `+1` corner
(§4.4) instead. A secondary check supports holding: at `π_cases = 0.75` the implied true CFR would be
48.746% × 0.75/0.85 = **43.01%**, a full point above the historical band, against **42.44%** at 0.74 — itself already
0.4 points above the band and flagged as uncertainty 5. Sequence of `π_cases`:
0.74 → 0.72 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → **0.74**.

`π_deaths` held at 0.85:

    flat : death-weighted national post-mortem coverage 0.749 → 0.751 (§3.3) — Ituri up 1.5 points, North Kivu cut
           0.92 → 0.90, others unchanged
    down : the 29 October harmonisation channel, which last round was the one argument for a HIGHER π_deaths
           ("deaths missing from the running count ARE recoverable"), is withdrawn — the series and WHO both reject
           the +314, so there is no demonstrated recovery channel to credit
    up   : no new argument

The withdrawal of the harmonisation argument and the flat coverage reading offset; `π_deaths` stays at **0.85**. The
same withdrawal **removes** the reason for last round's far-tail cut, which is restored below.

Implied true CFR = 48.746% × 0.74 / 0.85 = **42.44%** (prior rounds 41.7%, 41.5%, 41.6%, 41.0%, 41.6%, 40.8%, 41.5%,
41.5%, 41.5%, 42.0%, 41.9%, 40.8%, 42.44%). Unchanged from last round and still **0.4 points above the historical
band**; flagged as uncertainty 5.

**Case CDF (DRC), median 8.523 d, `π = 0.74`.** The prior round's CDF time-*contracted* by
8.525132/8.578972 = 0.9937241, i.e. `F_new(d) = F_old(1.0063155 d)`, which preserves its shape; `F(8)` is then set to
**.466** so the median lands on target; the far tail is **held** at `F(34) = .969`:

    F(0)=.012 F(1)=.034 F(2)=.074 F(3)=.129 F(4)=.189 F(5)=.251 F(6)=.319 F(7)=.393 F(8)=.466 F(9)=.531
    F(10)=.589 F(11)=.640 F(12)=.684 F(13)=.721 F(14)=.754 F(15)=.782 F(16)=.807 F(17)=.829 F(18)=.848
    F(19)=.865 F(20)=.880 F(21)=.892 F(22)=.904 F(23)=.914 F(24)=.923 F(25)=.930 F(26)=.937 F(27)=.944
    F(28)=.949 F(29)=.953 F(30)=.957 F(31)=.961 F(32)=.964 F(33)=.967 F(34)=.969

(Worked examples of the contraction: `F_new(6) = F_old(6.037893) = .316 + .037893 × (.390 − .316) = .3188 → .319`;
`F_new(14) = F_old(14.088417) = .751 + .088417 × (.780 − .751) = .7536 → .754`;
`F_new(20) = F_old(20.126310) = .878 + .126310 × (.891 − .878) = .8796 → .880`.
Median: 8 + (.500 − .466)/(.531 − .466) = 8 + .034/.065 = **8.523 d**, against the 8.525-d target — a 0.002-d
rounding residual. Peak increment .074 at d = 7; increments before the peak .022, .040, .055, .060, .062, .068, .074
are increasing and after it .073, .065, .058, .051, .044, .037, .033, .028, .025, .022, .019, .017, .015, .013, .012,
.010, .009, .007, .007, .007, .005, .004, .004, .004, .003, .003, .002 — monotone non-increasing ✓.)
The far tail is **held** at .969: the case-side revision on the series was exactly zero over the cohort week, the
pending queue fell to 3.0%, the laboratory positives matched the confirmations 5 of 5 and WHO reproduced the series —
but the missing 2 November report, the 6 November verification failure and the insecurity-driven surveillance
stoppage at Bafwasende argue the other way, so no further raise is taken.

**Death CDF (DRC), median 4.046 d, `π = 0.85`, far tail F(34) = .953 (restored from .946).** Prior CDF time-contracted
by 4.0516/4.077 = 0.9938680, i.e. `F_new(d) = F_old(1.0061698 d)`; the tail from d = 24 is re-tapered upward to carry
the withdrawn harmonisation mass back inside 34 days:

    F(0)=.043 F(1)=.145 F(2)=.271 F(3)=.390 F(4)=.497 F(5)=.562 F(6)=.617 F(7)=.663 F(8)=.701 F(9)=.734
    F(10)=.761 F(11)=.785 F(12)=.805 F(13)=.823 F(14)=.839 F(15)=.853 F(16)=.865 F(17)=.876 F(18)=.886
    F(19)=.895 F(20)=.903 F(21)=.910 F(22)=.916 F(23)=.922 F(24)=.926 F(25)=.930 F(26)=.934 F(27)=.937
    F(28)=.940 F(29)=.943 F(30)=.945 F(31)=.947 F(32)=.949 F(33)=.951 F(34)=.953

(Worked examples: `F_new(2) = F_old(2.012340) = .270 + .012340 × (.388 − .270) = .2715 → .271`;
`F_new(10) = F_old(10.061698) = .760 + .061698 × (.784 − .760) = .7615 → .761`;
`F_new(16) = F_old(16.098717) = .864 + .098717 × (.875 − .864) = .8651 → .865`.
Realised median 4 + (.500 − .497)/(.562 − .497) = 4 + .003/.065 = **4.046 d** against the 4.0516-d target — a 0.006-d
residual, the smallest achievable at three decimals here because `F(4)` straddles 0.5 so closely (`F(4) = .496` would
overshoot to 4.061). Mode at d = 2, peak increment .126; increments after the mode .119, .107, .065, .055, .046, .038,
.033, .027, .024, .020, .018, .016, .014, .012, .011, .010, .009, .008, .007, .006, .006, .004, .004, .004, .003,
.003, .003, .002, .002, .002, .002, .002 — non-increasing ✓,
giving F(34) = **.953** against **.969** for cases. The 0.7-point restoration from last round's .946 is the removal of
the harmonisation mass: the series now carries 5 058 at 30 October, Ituri has run nine days on the pre-harmonisation
chain and WHO ESR 24 independently confirms 5 126 at 1 November. It is **not** restored the whole way to the
pre-harmonisation .955 because Africa CDC still publishes the revised Ituri total, the 493-death allocation block is
22 days dark, and North Kivu swabbed fewer bodies than it buried on every observed day.)

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7. **Convention B** (cut-offs 8 Nov, 15 Nov, 22 Nov, 29 Nov, 6 Dec):

    h=0 (d = 6,5,4,3,2,1,0) : .319+.251+.189+.129+.074+.034+.012 = 1.008 ⇒ 0.1440000
    +1  (d = 13…7)          : .721+.684+.640+.589+.531+.466+.393 = 4.024 ⇒ 0.5748571
    +2  (d = 20…14)         : .880+.865+.848+.829+.807+.782+.754 = 5.765 ⇒ 0.8235714
    +3  (d = 27…21)         : .944+.937+.930+.923+.914+.904+.892 = 6.444 ⇒ 0.9205714
    +4  (d = 34…28)         : .969+.967+.964+.961+.957+.953+.949 = 6.720 ⇒ 0.9600000

**Convention A** (cut-offs 7 Nov, 14 Nov, 21 Nov, 28 Nov, 5 Dec; Sunday 8 Nov contributes 0 at h = 0):

    h=0 (d = 5,4,3,2,1,0,−1) : .251+.189+.129+.074+.034+.012+0 = 0.689 ⇒ 0.0984286
    +1  (d = 12…6)           : .684+.640+.589+.531+.466+.393+.319 = 3.622 ⇒ 0.5174286
    +2  (d = 19…13)          : .865+.848+.829+.807+.782+.754+.721 = 5.606 ⇒ 0.8008571
    +3  (d = 26…20)          : .937+.930+.923+.914+.904+.892+.880 = 6.380 ⇒ 0.9114286
    +4  (d = 33…27)          : .967+.964+.961+.957+.953+.949+.944 = 6.695 ⇒ 0.9564286

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 × 0.0984286 + 0.4 × 0.1440000 = 0.0590572 + 0.0576000 = 0.1166572
    +1  : 0.6 × 0.5174286 + 0.4 × 0.5748571 = 0.3104572 + 0.2299428 = 0.5404000
    +2  : 0.6 × 0.8008571 + 0.4 × 0.8235714 = 0.4805143 + 0.3294286 = 0.8099429
    +3  : 0.6 × 0.9114286 + 0.4 × 0.9205714 = 0.5468572 + 0.3682286 = 0.9150858
    +4  : 0.6 × 0.9564286 + 0.4 × 0.9600000 = 0.5738572 + 0.3840000 = 0.9578572

Multiply by `π = 0.74` to get cumulative completeness of the cohort:

    h=0 : 0.1166572 × .74 = 0.0863263  ⇒ unreported = 1 − 0.0863263 = **0.914**
    +1  : 0.5404000 × .74 = 0.3998960
    +2  : 0.8099429 × .74 = 0.5993577
    +3  : 0.9150858 × .74 = 0.6771635
    +4  : 0.9578572 × .74 = 0.7088143

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3998960 − 0.0863263 = 0.3135697 → **0.314**
    +2 : 0.5993577 − 0.3998960 = 0.1994617 → **0.199**
    +3 : 0.6771635 − 0.5993577 = 0.0778058 → **0.078**
    +4 : 0.7088143 − 0.6771635 = 0.0316508 → **0.032**
    Σ late = 0.314 + 0.199 + 0.078 + 0.032 = **0.623** ; residual at +4 = 0.914 − 0.623 = **0.291**
    (model value 1 − 0.7088143 = 0.2911857 ✓)

    still_unreported : +1 0.914 − 0.314 = 0.600 ; +2 0.914 − 0.513 = 0.401 ;
                       +3 0.914 − 0.591 = 0.323 ; +4 0.914 − 0.623 = 0.291
    (model values 0.6001, 0.4006, 0.3228, 0.2912 — all within 0.001 ✓)

Of the 0.291: `1 − π = 0.260` is the permanent component and ≈**0.031** is still in the pipeline beyond four weeks.

**Round-on-round comparison, like for like.** Last round the blend gave **0.914** and the pure week-end reading
**0.894**; this round the pure week-end reading gives **1 − 0.74 × 0.1440000 = 0.893** and the blend **0.914**.
Pure-A this round is **1 − 0.74 × 0.0984286 = 0.927**. **Readers comparing rounds should compare the B column:
0.894 → 0.893.** The −0.001 is the net of a 0.053-day-shorter case median (which lifts horizon-0 completeness from
0.1427 to 0.1440) at an unchanged `π`.

### 4.3 Worked arithmetic — DRC deaths

**Convention B:**

    h=0 (d = 6…0)   : .617+.562+.497+.390+.271+.145+.043 = 2.525 ⇒ 0.3607143
    +1  (d = 13…7)  : .823+.805+.785+.761+.734+.701+.663 = 5.272 ⇒ 0.7531429
    +2  (d = 20…14) : .903+.895+.886+.876+.865+.853+.839 = 6.117 ⇒ 0.8738571
    +3  (d = 27…21) : .937+.934+.930+.926+.922+.916+.910 = 6.475 ⇒ 0.9250000
    +4  (d = 34…28) : .953+.951+.949+.947+.945+.943+.940 = 6.628 ⇒ 0.9468571

**Convention A:**

    h=0 (d = 5,4,3,2,1,0,−1) : .562+.497+.390+.271+.145+.043+0 = 1.908 ⇒ 0.2725714
    +1  (d = 12…6)           : .805+.785+.761+.734+.701+.663+.617 = 5.066 ⇒ 0.7237143
    +2  (d = 19…13)          : .895+.886+.876+.865+.853+.839+.823 = 6.037 ⇒ 0.8624286
    +3  (d = 26…20)          : .934+.930+.926+.922+.916+.910+.903 = 6.441 ⇒ 0.9201429
    +4  (d = 33…27)          : .951+.949+.947+.945+.943+.940+.937 = 6.612 ⇒ 0.9445714

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 × 0.2725714 + 0.4 × 0.3607143 = 0.1635428 + 0.1442857 = 0.3078285
    +1  : 0.6 × 0.7237143 + 0.4 × 0.7531429 = 0.4342286 + 0.3012572 = 0.7354858
    +2  : 0.6 × 0.8624286 + 0.4 × 0.8738571 = 0.5174572 + 0.3495428 = 0.8670000
    +3  : 0.6 × 0.9201429 + 0.4 × 0.9250000 = 0.5520857 + 0.3700000 = 0.9220857
    +4  : 0.6 × 0.9445714 + 0.4 × 0.9468571 = 0.5667428 + 0.3787428 = 0.9454856

Multiply by `π = 0.85`:

    h=0 : 0.3078285 × .85 = 0.2616542  ⇒ unreported = 1 − 0.2616542 = **0.738**
    +1  : 0.7354858 × .85 = 0.6251629
    +2  : 0.8670000 × .85 = 0.7369500
    +3  : 0.9220857 × .85 = 0.7837728
    +4  : 0.9454856 × .85 = 0.8036628

    late : +1 0.6251629 − 0.2616542 = 0.3635087 → **0.363**  (0.3635 would round to 0.364; 0.363 is used so that the
                                                              identities close exactly on the rounded medians, a
                                                              0.0005 adjustment, the same device used last round on
                                                              the case +3 bar)
           +2 0.7369500 − 0.6251629 = 0.1117871 → **0.112**
           +3 0.7837728 − 0.7369500 = 0.0468228 → **0.047**
           +4 0.8036628 − 0.7837728 = 0.0198900 → **0.020**
    Σ late = 0.363 + 0.112 + 0.047 + 0.020 = **0.542** ; residual at +4 = 0.738 − 0.542 = **0.196**
    (model value 1 − 0.8036628 = 0.1963372 ✓)

    still_unreported : +1 0.738 − 0.363 = 0.375 ; +2 0.738 − 0.475 = 0.263 ;
                       +3 0.738 − 0.522 = 0.216 ; +4 0.738 − 0.542 = 0.196
    (model values 0.3748, 0.2631, 0.2162, 0.1963 ✓ — all identities exact on the rounded medians)

Of the 0.196: 0.150 permanent (`1 − π`) + ≈**0.046** slow pipeline (week 44: 0.050). **That fall in the live slow
pipeline is the whole quantitative effect of withdrawing the 30 October harmonisation.**
Like-for-like: last round's week-end convention gave **0.695**; this round's gives
**1 − 0.85 × 0.3607143 = 0.693** — **−0.002**, from a 0.03-day-shorter death median. The blended 0.738 is 0.045 above
the pure-B figure purely because the anchor is a day short; pure-A is **1 − 0.85 × 0.2725714 = 0.768**.

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by two things:

- a **level** `U` — the fraction of the cohort not reported by `current_week_ending`; and
- a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* that arrive in weeks +1…+4, with `Σc ≤ 1`.

Then, identically on every path,

    late_+k  = U · c_k                        and        still_+k = U · (1 − Σ_{j≤k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile, the four shares are
driven by one common speed factor plus bar-specific noise. Independence remains the honest reading: the level is
driven by `π`, by the *location* of the delay distribution and by the publication convention, whereas the speed is
driven by the *shape* of the right tail (alert verification, investigation, burial carry-over, provincial
harmonisation, strikes and insecurity). Assuming them comonotone would artificially narrow the late bars.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.343545, 0.217724, 0.085339, 0.035011) , Σ = 0.681619 , residual share s4 = 0.318381
             check 0.914 × (0.3435, 0.2177, 0.0853, 0.0350, 0.3184) = (0.314, 0.199, 0.078, 0.032, 0.291) ✓
    deaths : c = (0.491870, 0.151762, 0.063686, 0.027100) , Σ = 0.734418 , residual share s4 = 0.265582
             check 0.738 × (0.4919, 0.1518, 0.0637, 0.0271, 0.2656) = (0.363, 0.112, 0.047, 0.020, 0.196) ✓

Cumulative residual shares: cases s = (0.656455, 0.438731, 0.353392, 0.318381);
deaths s = (0.508130, 0.356368, 0.292682, 0.265582).

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.470, 0.235, 0.054, 0.021) , s = (0.530, 0.295, 0.241, 0.220)
           SLOW : c = (0.200, 0.188, 0.131, 0.070) , s = (0.800, 0.612, 0.481, 0.411)
    deaths FAST : c = (0.625, 0.158, 0.037, 0.016) , s = (0.375, 0.217, 0.180, 0.164)
           SLOW : c = (0.355, 0.144, 0.097, 0.057) , s = (0.645, 0.501, 0.404, 0.347)

The FAST case rests on: the **missing 2 November report recovered in full in one day** (74 cases and 38 deaths, ~19%
of the week's totals, §3.2) — a stronger and cleaner one-day-recovery measurement than last round's dip-and-rebound;
the **alert pipeline near-perfect** (investigation 99.38%, uninvestigated 13, verification 100% on two days and ≥99.9%
on a third, pending-confirmation queue 8.2% → 3.0%); the **transfer gap narrowing to 97.4% on 6 November**; the day's
laboratory positives equalling the day's confirmations **5 of 5**; **testing broadened** (+4.7% volume, −1.68 points
positivity); the laboratory network at ~9.2% of a >5 000/day nominal capacity; the North Kivu burial queue shortening;
Ituri swab coverage up 1.5 points; and the **restored WHO cross-check** reproducing INSP at three independent points.
The SLOW case rests on: the **2 November publication gap itself** (the chain can lose a whole day); the **6 November
verification failure** (92.3%, 321 unverified) and the simultaneous **collapse of contact follow-up to 75.4%** with
**Bafwasende's response activities stopped for insecurity** and Tshopo at 52.0%; **contact follow-up down 4.32 points
for the week**; the **Ituri allocation block at 493, un-enumerated for 22 days**; the live **Africa CDC / INSP
disagreement of 314 Ituri deaths**; **North Kivu swabbing fewer bodies than it buried on all three observed days** and
its coverage against alerts falling 75.5% → 67.4%; **Ituri swab failures of 11–22 bodies a day**; **47 samples received
but not analysed at Beni/Butembo on 5 November**; the Bas-Uélé providers' strike and Tshopo's unapplied burial decree;
only five provinces transmitting alert data on two of four days; and **pillar data ending at 6 November**, leaving
three of the seven cohort days unobserved on every operational indicator.

Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.196, 0.483], `c2` to
[0.175, 0.325], `c3` to [0.051, 0.160], `c4` to [0.017, 0.076], `s1`…`s4` to [0.522, 0.810], [0.291, 0.627],
[0.238, 0.494], [0.217, 0.428]; death `c1` to [0.350, 0.637], `c2` to [0.099, 0.221], `c3` to [0.031, 0.103], `c4` to
[0.014, 0.051], `s1`…`s4` to [0.371, 0.654], [0.212, 0.511], [0.174, 0.412], [0.159, 0.358].

**Level ranges.** Cases `U` 90% CI **[0.849, 0.952]** (width 0.103, marginally narrower than last round's 0.105);
deaths `U` 90% CI **[0.617, 0.830]** (width 0.213, **narrower** than last round's 0.226, because the harmonisation that
forced the widening has been withdrawn):

    pure-A / pure-B corners : cases  1 − 0.74 × 0.0984286 = 0.927  and  1 − 0.74 × 0.1440000 = 0.893
                              deaths 1 − 0.85 × 0.2725714 = 0.768  and  1 − 0.85 × 0.3607143 = 0.693
    cases  : π ∈ [0.67, 0.81] and blended horizon-0 completeness C0 ∈ [0.086, 0.176]
             (C0 = 0.176 corresponds to an onset→report median of ≈6.8 d, C0 = 0.086 to ≈11.4 d)
             fast/complete corner : 1 − 0.81 × 0.176 = 0.857 ; slow corner : 1 − 0.67 × 0.086 = 0.942
             widened to [0.849, 0.952] to contain both convention corners and to stretch the lower tail
             towards the notification-date reading (below)
    deaths : π ∈ [0.77, 0.92] and C0 ∈ [0.232, 0.408] (death median 4.05 ± ≈1.4 d)
             corners : 1 − 0.92 × 0.408 = 0.625 and 1 − 0.77 × 0.232 = 0.821
             widened to [0.617, 0.830] for the 493-death allocation block, the live Africa CDC / INSP disagreement,
             the North Kivu swab shortfall and the −0.004 growth-weighting sensitivity of §4.1

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)`, this is done directly on the
log-ratios:

    L(U_cases)  : down ln(0.914/0.849) = ln(1.076561) = 0.073771 ;  up ln(0.952/0.914) = ln(1.041576) = 0.040735
    L(U_deaths) : down ln(0.738/0.617) = ln(1.196110) = 0.179075 ;  up ln(0.830/0.738) = ln(1.124661) = 0.117482
    lo90 = median · exp(−√(L_U,down² + L_x,down²))   hi90 = median · exp(+√(L_U,up² + L_x,up²))

Worked example, **case `late_+1`**: median 0.314.

    L_c,down = ln(0.343545/0.196) = ln(1.752781) = 0.561203
    L_c,up   = ln(0.483/0.343545) = ln(1.405953) = 0.340715
    L_down   = √(0.073771² + 0.561203²) = √(0.005442 + 0.314949) = √0.320391 = 0.566031
    L_up     = √(0.040735² + 0.340715²) = √(0.001659 + 0.116087) = √0.117746 = 0.343142
    lo90 = 0.314 · e^(−0.566031) = 0.314 × 0.567775 = **0.178**
    hi90 = 0.314 · e^(+0.343142) = 0.314 × 1.409370 = **0.443**

Worked example, **death `still_+4`**: median 0.196.

    L_s,down = ln(0.265582/0.159) = ln(1.670327) = 0.513019 ; L_s,up = ln(0.358/0.265582) = ln(1.347983) = 0.298609
    L_down   = √(0.179075² + 0.513019²) = √(0.032068 + 0.263189) = √0.295257 = 0.543375
    L_up     = √(0.117482² + 0.298609²) = √(0.013802 + 0.089168) = √0.102970 = 0.320889
    lo90 = 0.196 × e^(−0.543375) = 0.196 × 0.580785 = **0.114**
    hi90 = 0.196 × e^(+0.320889) = 0.196 × 1.378352 = **0.270**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.849 | 0.914 | 0.952 |
| cases | late +1 / +2 / +3 / +4 | 0.178 / 0.158 / 0.046 / 0.015 | 0.314 / 0.199 / 0.078 / 0.032 | 0.443 / 0.298 / 0.146 / 0.070 |
| cases | still +1 / +2 / +3 / +4 | 0.472 / 0.264 / 0.216 / 0.197 | 0.600 / 0.401 / 0.323 / 0.291 | 0.743 / 0.574 / 0.453 / 0.392 |
| deaths | unreported_this_week | 0.617 | 0.738 | 0.830 |
| deaths | late +1 / +2 / +3 / +4 | 0.247 / 0.070 / 0.022 / 0.010 | 0.363 / 0.112 / 0.047 / 0.020 | 0.482 / 0.166 / 0.077 / 0.038 |
| deaths | still +1 / +2 / +3 / +4 | 0.261 / 0.152 / 0.125 / 0.114 | 0.375 / 0.263 / 0.216 / 0.196 | 0.495 / 0.384 / 0.310 / 0.270 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median − w_X · (median − lo90)      hi_X = median + w_X · (hi90 − median)

e.g. case `unreported_this_week`: median − lo90 = 0.065, hi90 − median = 0.038, so
lo50 = 0.914 − 0.4100 × 0.065 = 0.887 and hi50 = 0.914 + 0.4100 × 0.038 = 0.930; every other CSV cell is the same two
multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and approximately
for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the non-increasing-in-k and
`≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile levels (§7). Because each column
is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k (and likewise on the high side),
monotonicity in k at the two endpoints implies it at every intermediate level.

**What changed relative to last round's intervals.** The case headline moves from a 90% CI of [0.848, 0.953] around
0.914 to [0.849, 0.952] around 0.914 — essentially unchanged. The death headline moves from [0.612, 0.838] around
0.739 to [0.617, 0.830] around 0.738 — the median barely moves but the interval **narrows by 0.013**, entirely the
withdrawal of the harmonisation. The **speed** bars widen very slightly on the case `+1` ([0.173, 0.433] →
[0.178, 0.443]) because the one-day recovery evidence is stronger but the SLOW corner now has a named
insecurity-driven stoppage; the death `+4` bars shift down at the tail (`still_+4` hi90 0.277 → 0.270) because the far
tail is lighter.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.738) than for cases (0.914) because for ~61.0% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.35-day laboratory leg) and for the other ~39.0%
the death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is
symptom onset, ~8.5 days before it reaches the national count. But *relative to what is still missing*, death
attribution still drags longer: once the permanent floor is removed, **0.046 of the 0.196 death residual (23%)** is
live pipeline against **0.031 of the 0.291 case residual (11%)**, and the death CDF reaches only 0.953 at 34 days
against 0.969 for cases. The forcing evidence is now weaker than last round but not absent: the Ituri allocation block
(**493 unallocated treatment-centre deaths at 16 October, up from 408 on 8 September, zero clearance, 22 days dark**);
the live **Africa CDC / INSP disagreement of 314 Ituri deaths**; Ituri burial swab failures of 11–22 bodies a day with
named team insufficiency at Mangala, Mandima, Damas and Mambasa; North Kivu swabbing fewer bodies than it buried on
every observed day; Tshopo's seven unswabbed bodies and Bas-Uélé's strike-blocked burials; and a mortality picture
resting on a 79.1%-complete onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

Sunday 8 November is unobserved, so the week's *report* total must be projected. The Sunday-ratio device is used only
to scale a context figure, and it is recalibrated on the newly observed Sunday:

    Sun 18 Oct 97 against a Mon–Sat (cumulative) mean of 389/6 = 64.83 ⇒ ratio 1.496
    Sun 25 Oct 96 against a Mon–Sat mean of 412/6 = 68.67            ⇒ ratio 1.398
    Sun  1 Nov 65 against a Mon–Sat mean of 407/6 = 67.83            ⇒ ratio **0.958**  ← new, and far below
    three-reading mean = (1.496 + 1.398 + 0.958)/3 = 1.284 ; the Sunday ratio is clearly unstable, so take ≈ **1.15**,
    leaning towards the most recent observation without adopting it wholesale
    week 45 Mon–Sat mean = 388/6 = 64.67  ⇒ Sun 8 Nov ≈ 1.15 × 64.67 ≈ 74  ⇒ week ≈ **462 cases**
    deaths : Sun 18 Oct 41/30.00 = 1.367 ; Sun 25 Oct 46/39.83 = 1.155 ; Sun 1 Nov 23/36.00 = **0.639**
             mean 1.054 ⇒ take ≈ **1.00** ; week 45 Mon–Sat mean = 197/6 = 32.83 ⇒ Sun ≈ 33 ⇒ week ≈ **230 deaths**

**Cases.** Weekly absolute delay PMF `q = (0.0863, 0.3136, 0.1995, 0.0778, 0.0317, ≈0.0311 beyond)`; `Σ q = 0.740 = π`
✓. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series.

    g = 0.953317 (INSP Mon–Sat): g^−k = 1.048965, 1.100328, 1.154211, 1.210729, 1.270019
        Σ q_k g^−k = 0.0863 + 0.328956 + 0.219515 + 0.089798 + 0.038380 + 0.039498 = 0.802447
        ⇒ N_cases ≈ 462 / 0.802447 = 576
    g = 1.032203 (WHO ESR 24 21-day equivalent):
        g^−k = 0.968729, 0.938436, 0.908892, 0.880278, 0.852560
        Σ q_k g^−k = 0.0863 + 0.303793 + 0.187218 + 0.070712 + 0.027905 + 0.026515 = 0.702443
        ⇒ N_cases ≈ 462 / 0.702443 = 658
    geometric-mean g = √(0.953317 × 1.032203) = 0.992016 : Σ = 0.749947 ⇒ N_cases ≈ 462 / 0.749947 = 616

    ⇒ central **N_cases(2 – 8 Nov) ≈ 615**, plausible range **575–660**.

| DRC cases | fraction | ≈ count (N ≈ 615) |
|---|---|---|
| in this week's report | 0.086 | ~53 |
| late at +1 (w/e 15 Nov) | 0.314 | ~193 |
| late at +2 (w/e 22 Nov) | 0.199 | ~122 |
| late at +3 (w/e 29 Nov) | 0.078 | ~48 |
| late at +4 (w/e 6 Dec) | 0.032 | ~20 |
| **still missing after +4** | **0.291** | **~179** (~160 permanent + ~19 pipeline) |

Sum check: 53 + 193 + 122 + 48 + 20 + 179 = 615 ✓. Note the week's *report* carries ~462 confirmations while only
~53 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is the
whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.2617, 0.3635, 0.1118, 0.0468, 0.0199, ≈0.0463 beyond)`; `Σ q = 0.850 = π` ✓. `Report_t ≈ 230`.

    g = 0.912037 (INSP Mon–Sat): g^−k = 1.096446, 1.202194, 1.318140, 1.445267, 1.584698
        Σ q_k g^−k = 0.2617 + 0.398558 + 0.134405 + 0.061689 + 0.028761 + 0.073371 = 0.958484
        ⇒ N ≈ 230 / 0.958484 = 240
    g = 1.047055 (series analogue on WHO's 21-day windows, §3.1):
        g^−k = 0.955060, 0.912140, 0.871148, 0.831999, 0.794613
        Σ q_k g^−k = 0.2617 + 0.347164 + 0.101977 + 0.040770 + 0.016557 + 0.036791 = 0.804959
        ⇒ N ≈ 230 / 0.804959 = 286
    geometric-mean g = √(0.912037 × 1.047055) = 0.977218 : Σ = 0.874673 ⇒ N ≈ 230 / 0.874673 = 263
    Cross-check via the ascertainment-corrected CFR: 42.44% applied to a cohort roughly one week earlier
    (week 44 re-solved with this round's q and g_geo for cases: 472 / 0.749947 ≈ 629) gives 0.4244 × 629 ≈ 267.
    Take **N_deaths ≈ 264 (range 238–288)**.

Then on-time ~69; late +1 ~96, +2 ~30, +3 ~12, +4 ~5 (~143 late in total); still missing after +4 ~52 (~40 permanent +
~12 pipeline). Sum check: 69 + 96 + 30 + 12 + 5 + 52 = 264 ✓. The fractions in the CSV do **not** depend on this
column.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-11-03, cohort week 44) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "**A +314-death retrospective harmonisation appeared on 30 October and was withdrawn on 31 October** … deaths **do** get recovered through periodic provincial harmonisation, so they belong in the eventually-reported denominator, but the channel is episodic and slow ⇒ death far tail cut .955 → .946, death level interval widened 0.210 → 0.226" | **The reading was wrong, and the prior's own alternative reading (ii)/(iii) was right.** The refreshed series carries **5 058** at 30 October (= 5 026 + 32), the metadata records `github 5058` vs `parser 5372` with **`github_retained`**, Ituri has run nine consecutive days on the pre-harmonisation chain (3 483 → 3 594) and **WHO ESR 24 independently reports 5 126 at 1 November**. Only Africa CDC carried the revision forward | death far tail **restored .946 → .953**; death level interval **narrowed 0.226 → 0.213**; the "harmonisation recovers deaths" argument for a higher `π_deaths` is **withdrawn** (which is why `π_deaths` is still 0.85 despite coverage being flat) |
| "**No WHO External Situation Report newer than ESR 23** (data as of 19 October) exists in the repo — the independent weekly cross-check does not cover the cohort week; this is the main reason the case intervals were not narrowed" | **ESR 24 (data as of 1 November) is now in the repo** and reproduces INSP to the unit at three independent points: cumulative 10 532 / 5 126; 21-day increments 1 466 vs 1 333; alert cascade 3 550 / 3 378 / 1 793 | the restored cross-check is cited in the FAST scenario and allows a marginal narrowing of the case level interval (0.105 → 0.103); it is also the basis for using WHO's +3.22%/week growth in §3.1 and §5 |
| "`π_cases` restored to 0.74 because the CFR and pathway mix reversed, even though **testing narrowed** (−14.0% volume, +1.56 pts positivity)" | **testing reversed again and broadened** (+4.74% volume, −1.68 pts positivity) and the CFR/mix kept improving (incremental CFR −2.30 pts, post-mortem share 33.4% → 30.9%) — so for the first time in several rounds all the "who is found" and "how much testing" indicators point the same way | but **contact follow-up fell 4.32 points to 81.35%** with a named insecurity stoppage, so `π_cases` is **held at 0.74**, not raised to 0.75; the implied true CFR stays at 42.44% instead of drifting to 43.01% |
| "The queue and verification failures largely reversed: unverified 854 → 320, investigation 92.57% → 94.79%, implied pending 11.9% → 8.2%" | **further improvement**: investigation **99.38%**, uninvestigated **167 → 13**, transfer **49.75% → 60.78%** (97.4% on 6 Nov), implied pending **3.0%** — but verification failed badly on **6 November** (92.3%, 321 unverified) | the `+1` FAST corner is made more extreme (c1 0.460 → 0.470) and the SLOW corner slightly less extreme (0.195 → 0.200); the case far tail is **held** at .969 rather than raised again, because of 6 November and Bafwasende |
| "The 27 → 28 October dip-and-rebound recovered **96.5% in one day** — the only direct in-repo measurement of operational backfill" | a cleaner measurement replaced it: **the entire 2 November report is missing and its 74 cases / 38 deaths appeared in full in the 3 November cumulative** — a 100% one-day recovery of ~19% of the week's totals | the one-day-recovery evidence is **strengthened**; it is now the primary justification for the fast `+1` bar, and the publication gap itself is added to the SLOW scenario |
| "Contact follow-up **up 1.06 points to 85.67%** on a 12.0% heavier workload; Tshopo's strike affected only 2.2% of confirmations" | **down 4.32 points to 81.35%** on a flat workload; 75.4% nationally on 6 November; **Tshopo 52.0% with Bafwasende response activities stopped for insecurity**; North Kivu 73.4%; the Tshopo strike and attacks on response teams described as *continuing* at 1 November | this is the sole reason `π_cases` was not raised; it is also why the contact-derived detection share is **held at 0.23** rather than raised |
| "North Kivu coverage cut 0.95 → 0.92, a damped move; carry-over is delay, not loss (swabs ≥ burials on five of six days)" | **swabs < burials on all three observed days** (53/56, 69/71, 61/64) and coverage against alerts fell 75.5% → 67.4%, although the postponement stock published for 3 November (23) is lower than week 44's mean | NK coverage **cut again 0.92 → 0.90** (damped); the NK death→swab leg **shortened 1.127 → 1.04 d** on the pooled queue reading |
| "Ituri swab coverage down 2.74 points to 63.34%" | **up 1.48 points to 64.82%**, on three days only | Ituri death→swab leg **shortened 1.284 → 1.264 d** |
| "Lab/isolation leg 1.31 d from six province-day suspect splits (mean 0.6565)" | six more splits this week, mean **0.669212**; isolation stock up 1.4%, validated inflow down 1.5%, laboratory throughput up 4.7% | leg recomputed to **1.35 d** on the same 0.7 validated / 0.3 laboratory weighting; the lengthening direction is confirmed for a third round |
| "Ituri allocation block at 493, **15 days dark**" | still **493**, now **22 days dark** — no newer enumeration anywhere in the repo | kept as the principal death-tail risk and as the reason the tail is restored only to .953, not .955 |
| "Implied counts: week 44 report ≈ 502 cases / 261 deaths via a 1.40 / 1.26 Sunday ratio" | **actual week ending 1 November: 472 cases and 239 deaths** (Sunday 1 Nov: **65 cases, 23 deaths** ⇒ ratios **0.958** and **0.639**) — the projection overshot by **6.0%** and **8.4%**, worse than last round's 2.4% / 3.4% | the Sunday ratios are **recalibrated sharply down** to 1.15 (cases) and 1.00 (deaths) in §5, and the device is explicitly flagged as unstable |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes counts
by *notification* date, never by occurrence date, and essentially never revises them, so the occurrence-week cohort's
fill-in is not visible in the repo at any lag. Everything scoreable above is a test of the *inputs* to the estimate
(revision behaviour, testing direction, queue size, swab coverage and carry-over, the allocation block, the
suspect-share convention, the external cross-check, the Sunday ratio), not of the estimate itself. That is
uncertainty 1 and it dominates all the others.

### 6.1 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is essentially not
   revised (§3.2) and is now externally confirmed unrevised between 20 September and 1 November by WHO ESR 24. If the
   cohort were defined by notification/detection date — what INSP actually tabulates day to day — horizon-0 truncation
   would collapse to the aggregation leg alone (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately
   stretched towards that reading (cases lo90 0.849, deaths lo90 0.617) but not all the way.
2. **The 30 October harmonisation is resolved, but not to zero.** The series, the GitHub mirror and WHO all carry the
   pre-harmonisation chain, so the central reading is that the 5 372 was a draft/parse artefact. But **Africa CDC's
   1 November brief still publishes the revised Ituri total and explicitly warns that the pre- and post-revision
   mortality series are not comparable**, and the 493-death allocation block of the same order of magnitude has gone
   22 days without a fresh enumeration. If the harmonisation turns out to be real and merely not yet integrated, the
   death far tail is ~0.007 too light and the death `+4` residual ~0.004 too low. This is why the death level interval
   was narrowed only to 0.213, not back to the 0.210 of two rounds ago.
3. **The publication-convention blend is a judgment call worth ±0.021 (cases) and ±0.045 (deaths) on the headline.**
   Pure-A gives 0.927 / 0.768 and pure-B gives 0.893 / 0.693. The 0.6/0.4 split is carried over from earlier rounds
   for comparability; the repo's own "(reported 8 November 2026)" tag on the 7 November data day supports A, the
   spec's wording supports B. Both corners are inside the 90% intervals.
4. **The cohort week is the least-observed of the series.** Monday 2 November has no report at all; Sunday 8 November
   is beyond the anchor; `npi_summary.json` stops at 6 November, so the alert cascade, contact follow-up, laboratory
   enumeration and isolation splits rest on four days and the burial pillar on three, with the North Kivu
   postponed-burial stock published on a single day. Every operational ratio in §3.3–§3.4 therefore has a thinner
   denominator than usual; the speed bars were not narrowed for this reason even though the queue measurements
   improved.
5. **The implied true CFR of 42.44% is 0.4 points above the historical band** (40.8–42.0%). It is unchanged from last
   round because `π_cases` was held. It remains a standing warning that `π_deaths / π_cases` may be too close to 1 —
   i.e. that non-fatal ascertainment is worse than modelled. **The `+4` residual is the bridge to the separately
   estimated permanent undercount and should be reconciled against it, not read as an independent estimate of it.**
6. **The `π_cases` hold is a close call that could have gone either way.** Four of five ascertainment indicators
   improved and one deteriorated. Had `π_cases` been raised to 0.75, the case headline would be 0.912 rather than
   0.914, the case `+4` residual 0.281 rather than 0.291, and the implied true CFR 43.01%. The contact-follow-up fall
   and the CFR diagnostic are the two things holding it back; if follow-up recovers next round the restraint should be
   released.
7. **Source-level disagreements inside the cohort week.** The 6 November national case total is 10 878 (GitHub, in the
   series) against 10 879 (parser and narrative); WHO's weekly sample total for 26 Oct – 1 Nov is **2 885** against the
   INSP daily sum of **3 099**, even though the two agree exactly on **469 positives**; the provincial laboratory
   enumeration on 6 November sums to ~660 analysed samples against a national 456; the 7 November Ituri isolation line
   says "363 patients (130 confirmed and 228 suspected)" where 130 + 228 = 358. Each is small, but together they show
   the reporting chain feeding this cohort week was itself imperfect, which is part of why the speed bars remain wide.
8. **The North Kivu burial-queue reading rests on one published number.** Only 3 November publishes a
   postponed-to-the-following-day count (23). The 0.665-d queue used in §3.6 is a two-week pool; using the single
   week-45 observation alone (23/63.67 = 0.361 d) would shorten the NK death→swab leg to 0.73 d, the blended leg to
   1.04 d and the death median to ≈3.92 d, moving the death headline from 0.738 to about 0.729. Using last week's
   0.757 d alone would move it the other way by a similar amount.
9. **Named security and labour disruptions affected the cohort week and have no stated resolution.** The Tshopo
   health-worker strike and attacks on response teams were still being described as continuing at 1 November;
   Bafwasende's response activities were **stopped for insecurity** on 6 November; Bas-Uélé's providers' strike blocked
   safe burials on 3–4 November; Tshopo's burial decree was not applied on 3 November. Strikes and insecurity produce
   multi-week drags rather than one-week dips, and the repo gives no information on whether any of them was resolved.
10. **Signals the permitted evidence does not let me assess.** There is no line-list with paired onset and report dates
    for the cohort week — the only onset-curve completeness figure in the repo is the 3 August reading
    (3 066 of 3 874 = 79.1%), now fourteen weeks stale. There is no published aggregate turnaround time, and none was
    sought. There is no way to observe an occurrence-week cohort filling in, because INSP does not revise by occurrence
    date. Whether the Ituri allocation block is still growing is unknown (22 days dark); whether the +314 harmonisation
    will reappear in a later report is unknown; what happened on 2 November operationally is unknown beyond the
    cumulative jump; and the repo does not publish how many postponed North Kivu burials are ultimately performed.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4; the only tie is in the death `late_+4` row, where
  lo20 = lo30 = 0.018 after rounding — a tie satisfies the `≤` ordering).
- **Cases:** Σ late = 0.314 + 0.199 + 0.078 + 0.032 = 0.623; 0.914 − 0.623 = 0.291 = `still_+4` ✓.
  `still` = 0.600 / 0.401 / 0.323 / 0.291 = 0.914 − cumulative late (0.314 / 0.513 / 0.591 / 0.623) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.363 + 0.112 + 0.047 + 0.020 = 0.542; 0.738 − 0.542 = 0.196 = `still_+4` ✓.
  `still` = 0.375 / 0.263 / 0.216 / 0.196 = 0.738 − cumulative late (0.363 / 0.475 / 0.522 / 0.542) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.743 against cases
  `unreported_this_week` hi90 0.952 ✓ and lo90 0.472 against 0.849 ✓; deaths `still_+1` hi90 0.495 against 0.830 ✓ and
  lo90 0.261 against 0.617 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4).
- Horizon week-endings 2026-11-15 / 11-22 / 11-29 / 12-06 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays, and
  the first four Sundays strictly after `forecast_date` 2026-11-10 ✓); `horizon_week_ending` for horizon 0 is
  `current_week_ending` 2026-11-08 ✓.
- `anchor_date` 2026-11-07 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**10 920 / 5 323**, SitRep N°177) ✓; `current_week_ending` 2026-11-08 is the latest Sunday
  on or before `forecast_date` 2026-11-10 ✓, and the week extends one day past the anchor ✓.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/npi-summaries/npi_summary.json` or `data/pharma-summaries/pharma_summary.json`, with line references in §1 and
  §3. No remembered or externally sourced delay distribution was used; no laboratory, sampling, diagnostic, clinical,
  infection-prevention, dosing, vaccination or other operational-protocol material was used or reproduced — only
  population-level surveillance aggregates (counts, coverage rates, verification, investigation and transfer
  percentages, sample volumes and positivity, isolation, bed and burial-alert stocks, and the nominal laboratory count
  and daily sample capacity).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
