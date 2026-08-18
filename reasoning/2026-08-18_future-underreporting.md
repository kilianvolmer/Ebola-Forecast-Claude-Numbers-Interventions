# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak

`forecast_date` **2026-08-18** · `anchor_date` **2026-08-15** · `current_week_ending` **2026-08-16** (epi week 33, Mon 10 Aug → Sun 16 Aug)
Companion CSV: `forecasts/future_underreporting/2026-08-18.csv` (**18 rows = 1 country × 2 metrics × 9 quantities**)

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (deaths) that truly
occurred in **10 → 16 August 2026**, what fraction was **not** in that week's report, and how much of it arrives as
**late reports** in the four following weekly reports. It is **not** a four-week incidence forecast and it is **not**
the permanent-undercount estimate. The `still_unreported_fraction` at `+4` is the bridge: the residual still missing
after four weeks of backfill, which hands over to the separately-estimated permanent undercount. "Unreported this
week" ≠ "never reported".

**Priors.** `reasoning/2026-08-11_future-underreporting.md` (cohort week 32, 3–9 Aug), and behind it the 2026-08-04 and
2026-07-28 files, are used as priors and explicitly revised below (§7), not copied.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / confirmed deaths / recovered / daily-validated suspects / patients in isolation / contacts seen, 2026-05-14 → **2026-08-15 (4 945 / 2 325 / 1 040)**; rows 2026-08-09 … 2026-08-15 are the cohort-week series used in §3 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date = 2026-08-11`, `latest_value` 4566 (cases) / 2128 (deaths) / 918 (recovered) / 570 (isolation); `insp_fallback` for **2026-08-15** = SitRep **N°093** (`SitRep_MVEBDB_093_15_08_2026.pdf`, `report_number 93`) with values 4945 / 2325 / 1040; `insp_gap_fallbacks` for **2026-08-12** (N°090), **2026-08-13** (N°091) and **2026-08-14** (N°092), each with `downloaded_report: false` and each mislabelling deaths as recovered (§2e) |
| `data/processed/outdated_INSP_reports.csv` | last supersession **2026-07-28T00:26Z** (a 19 May report); **no INSP report of the cohort week has been superseded or republished** — the delay measured below is not a republication artefact |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `…_numerical_values.csv`, `…_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_updated_relative = "Updated 21 days ago"`, cumulative frozen at 20 cases / 2 deaths / 18 recoveries / 2 482 tested, **0 current admissions, 0 active contacts**; the 21 Jul and 28 Jul snapshot rows are byte-identical |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 678): daily new-case / new-death narrative for SitReps **N°086 → N°093** (8 → 15 Aug) and Africa CDC briefs No. 83–85; `report_history` lines 660–668 (`date_report 2026-08-16` for `2026-08-15_INSP_report.pdf` — the standing 1-day publication lag); `last_confirmed_case_date 2026-08-15`, `status "active"`. Uganda country record (lines 3049–3057): `status "ended"`, `last_confirmed_case_date "2026-06-21"` |
| `data/context-summaries/context_summary.json` | line 3847 (revisions / harmonisation / internal inconsistencies, through **15 Aug**), 4441 (contact follow-up through 15 Aug), 6031 (alert management through 15 Aug), 6600 (laboratory throughput / backlog / positivity through 11 Aug), 10508 (isolation & bed stock through 15 Aug), 10926 (post-mortem sampling / burials through 11 Aug), 11691 (unallocated cases, DHIS2-extract completeness), 15830 (detection lag in newly reporting zones), 16630 (weekly-trend statements through 14 Aug), 18822 (community-death share and **WHO median onset→death = 8 days**), 19275 (Haut-Uélé surveillance through 15 Aug), 3209 (Mongbwalu retrospective record review), 8541 (onset-date completeness of the curve) |
| `data/npi-summaries/npi_summary.json`, `data/pharma-summaries/pharma_summary.json` | screened (active case finding / retrospective record review line 631; vaccination lines) — no independent delay quantity newer than the context file, nothing used numerically |

No WHO weekly external situation report later than **No. 12 (data as of 2 August)** exists in the repo: the newest
`AfroWHO` entry in every `report_history` block of `spread_summary.json` is `date_report 2026-08-02`. So weeks 32 and
33 have **no independent WHO weekly increment**; the cohort week rests on INSP dailies cross-checked against Africa CDC.

---

## 2. Frame

**a) Calendar.** 2026-01-01 = Thursday. Day-of-year of 2026-08-18 = (31+28+31+30+31+30+31) + 18 = 212 + 18 = 230;
(230 − 1) mod 7 = 229 mod 7 = 5; Thursday + 5 = **Tuesday**. Cross-checks: 2026-08-16 → day 228, (228−1) mod 7 = 227 mod
7 = 3 → **Sunday**; 2026-08-15 → day 227, 226 mod 7 = 2 → **Saturday**. Independently anchored by the Uganda dashboard
string `"Tuesday, 28 July 2026"` (day 209, 208 mod 7 = 5 → Tuesday ✓). ISO week 1 of 2026 begins Mon 2025-12-29;
week 33 begins 2025-12-29 + 32×7 = +224 d = **2026-08-10** and ends **2026-08-16**. So the most recent Mon–Sun
reporting week — the cohort — is **week 33, Mon 10 Aug → Sun 16 Aug**, and `forecast_date` 2026-08-18 is the Tuesday
after it.

**b) Anchor — one day short this week, and the repo dating is now (mostly) right.**
The newest data point held is **SitRep N°093 for the reporting day of 15 August 2026** (`spread_summary.json` line 678:
*"INSP's situation report N°093 for the reporting day of 15 August 2026 records 101 new confirmed cases and 33 confirmed
community deaths … The country reaches 4 945 cumulative confirmed cases and 2 325 confirmed deaths (case fatality
47.0%)"*), published 16 Aug (`report_history`: `date_report 2026-08-16` for `2026-08-15_INSP_report.pdf`). The CSV row
`2026-08-15 → 4945 / 2325 / 1040` matches it exactly, and the metadata's `insp_fallback` is for date **2026-08-15**,
report **93**. So `anchor_date = 2026-08-15`.

**The cohort-week rows are correctly dated this run** — a change from the prior round. Verified row by row against the
narrative of `spread_summary.json` line 678:

| CSV date | CSV cases / deaths | narrative (SitRep) | match |
|---|---|---|---|
| 2026-08-09 | 4381 / 2011 | N°087, reporting day 9 Aug: 4 381 / 2 011 | ✓ |
| 2026-08-10 | 4449 / 2061 | N°088, 10 Aug: 4 449 / 2 061 | ✓ |
| 2026-08-11 | 4566 / 2128 | N°089, 11 Aug: 4 566 / 2 128 | ✓ |
| 2026-08-12 | 4665 / [2184 in the *recovered* column] | N°090, 12 Aug: 4 665 / 2 184 | ✓ after column repair |
| 2026-08-13 | 4727 / [2214 in the *recovered* column] | N°091, 13 Aug: 4 727 / 2 214 | ✓ after column repair |
| 2026-08-14 | 4843 / [2272 in the *recovered* column] | N°092, 14 Aug: 4 843 / 2 272 | ✓ after column repair |
| 2026-08-15 | 4945 / 2325 | N°093, 15 Aug: 4 945 / 2 325 | ✓ |

Independent second column: `national_suspected_cases_in_isolation` reads 704 (9 Aug), 716 (10 Aug), 570 (11 Aug), and
`context_summary.json` line 10508 gives *"nationally 722 patients were in isolation or in treatment centres on
8 August, **704 on 9 August, 716 on 10 August and 570 on 11 August**"* — an exact match on three consecutive days,
confirming both the dating and the column-label correction of §2e.

**Consequence: the anchor is one day short of the cohort week-end.** Sun 16 Aug (SitRep N°094, which would publish
17 Aug) has had *zero* reporting opportunity in anything we hold. That is one day, against **two** in the prior round —
mechanically the largest single reason horizon-0 truncation falls this week.

**c) Reconstructed daily series for the cohort week** (SitReps N°088–N°093 via `spread_summary.json` line 678 and
`context_summary.json` lines 18822 / 6031, cross-checked against the CSV):

| date | SitRep | cum cases | new cases | cum deaths | new deaths | community deaths |
|---|---|---|---|---|---|---|
| Sun 9 Aug | N°087 | 4 381 ✓CSV | 87 | 2 011 ✓CSV | 51 | 34 of 51 (66.7%) |
| Mon 10 Aug | N°088 | 4 449 ✓CSV | 68 (Ituri 53, NK 15; Haut-Uélé transmitted nothing) | 2 061 ✓CSV | 50 | 31 of 50 (62.0%) |
| Tue 11 Aug | N°089 | 4 566 ✓CSV | **118 — highest daily count of the outbreak** (Ituri 98, NK 18, HU 2) | 2 128 ✓CSV | 67 | 50 of 67 (74.6%) |
| Wed 12 Aug | N°090 | 4 665 ✓CSV | 100 (Ituri 67, NK 25, HU 6, Tshopo 1, **Bas-Uélé 1 — 6th province**) | 2 184 | 53 stated, **+56** cumulative | 28 of 53 (52.8%) |
| Thu 13 Aug | N°091 | 4 727 ✓CSV | 62 (Ituri 41, NK 16, HU 4, Tshopo 1) | 2 214 | 30 | 14 of 30 (46.7%) |
| Fri 14 Aug | N°092 | 4 843 ✓CSV | 116 (Ituri 85, NK 19, HU 12) | 2 272 | 58 | 38 of 58 (65.5%) |
| Sat 15 Aug | N°093 | **4 945** ✓CSV | 101 stated, **+102** cumulative (footnote: a Makiso-Kisangani case of 14 Aug omitted from N°092) | **2 325** | 53 (33 community + 20 CTE) | 33 of 53 (62.3%) |
| Sun 16 Aug | — | *no data* | — | *no data* | — | — |

**d) Affected countries — DRC only; Uganda excluded again.**

- **DRC — included, active.** SitRep N°093 (15 Aug): 4 945 confirmed cases, 2 325 confirmed deaths, CFR 47.0%,
  **55 of 151 health zones** across **six** provinces after **Bas-Uélé** (Buta health zone) became affected on 12 August
  and a further Tshopo health zone on 13 August. `spread_summary.json`: `status "active"`,
  `last_confirmed_case_date "2026-08-15"`.
- **Uganda — EXCLUDED (no active transmission).** `spread_summary.json` lines 3054–3055: `status "ended"`,
  `last_confirmed_case_date "2026-06-21"`. The MoH declared the outbreak over on 28 July; Africa CDC briefs No. 79–83
  (4–8 Aug) each state that Uganda's figures are *"retained only as historical continental totals and are not included
  in DRC operational indicators"*; WHO sitrep 12 (data as of 2 Aug) records the **full 42 days elapsed** since the last
  confirmed case with no contacts under monitoring. The MoH dashboard is now **21 days stale**
  (`dashboard_updated_relative = "Updated 21 days ago"`) with 0 admissions and 0 active contacts, and the two snapshot
  rows are identical. Uganda's true cohort for 10–16 Aug is ≈ 0 cases and ≈ 0 deaths, so there is no occurrence cohort
  whose completeness can be assessed; a conditional profile is kept in §7 and deliberately **not** in the CSV.
- **Also excluded:** France (single imported case; `spread_summary.json` line 10817 in the prior run's numbering) and
  the unnamed European country that received a medevaced aid worker on 12 July — imported / medevac-only, no local
  transmission.

**e) Column-label corrections and repo defects carried forward, re-verified this run.**
`national_suspected_cases_under_investigation` is **contacts seen in 24 h**; `national_cumulative_suspected_cases` is a
**daily** validated-suspect count; `national_suspected_cases_in_isolation` is **total** patients in isolation (proved
exactly above for 9–11 Aug). *New defects this run:* on rows **2026-08-12, -13 and -14** the value carried in
`national_cumulative_recovered_cases` (2 184 / 2 214 / 2 272) is in fact the **confirmed-death cumulative**, and the
value carried in `national_cumulative_confirmed_deaths` (634 / 749 / 777) matches **neither** series — recoveries were
918 on 11 Aug and 1 040 on 15 Aug, so 634–777 cannot be recoveries either. The metadata's `insp_gap_fallbacks` for
those three dates repeat the same mislabelling. Also unchanged: row **2026-08-08** carries 4 209 / 1 916 / 828 / 595,
which is the **7 August** data (SitRep N°085), while the **8 August** data (4 294 / 1 960 / 849 / 722, SitRep N°086 and
Africa CDC No. 83) is **absent from the CSV entirely**; row 2026-08-06 holds non-cumulative junk (5/53/3/4/2) and
2026-08-05 only contacts-seen. All arithmetic below therefore uses the narrative-reconciled series of §2c, per the
data-discipline rule (WHO / national MoH over pipeline labels).

**f) Horizons.** `+1` **2026-08-23**, `+2` **2026-08-30**, `+3` **2026-09-06**, `+4` **2026-09-13**
(= `current_week_ending` + 7 / 14 / 21 / 28 d).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments (cumulative differences at Sunday week-ends)

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-06-07 | 550 | — | 101 | — |
| 2026-06-14 | 808 | 258 | 192 | 91 |
| 2026-06-21 | 1 048 | 240 | 267 | 75 |
| 2026-06-28 | 1 307 (WHO) | 259 | 377 (WHO) | 110 |
| 2026-07-05 | 1 624 | 317 | 521 | 144 |
| 2026-07-12 | 1 963 | 339 | 719 | 198 |
| 2026-07-19 | 2 423 | 460 | 967 | 248 |
| 2026-07-26 | 3 262 | **839** (272 retrospective, WHO) | 1 437 | **470** (174 retrospective, WHO) |
| 2026-08-02 | 3 802 | 540 | 1 707 | 270 |
| 2026-08-09 | 4 381 | **579** | 2 011 | **304** |
| **2026-08-16 (cohort)** | **4 945 at 15 Aug** | **564 in 6 of 7 days** | **2 325 at 15 Aug** | **314 in 6 of 7 days** |

Arithmetic: 4 945 − 4 381 = **564** cases and 2 325 − 2 011 = **314** deaths accumulated over the six days 10–15 Aug.
Week 32 for comparison: 4 381 − 3 802 = **579** cases and 2 011 − 1 707 = **304** deaths over seven days.

Daily rates:

    w/e 9 Aug  : 579 / 7 = 82.71 cases/day ; 304 / 7 = 43.43 deaths/day
    10–15 Aug  : 564 / 6 = 94.00 cases/day ; 314 / 6 = 52.33 deaths/day
    ratios     : 94.00 / 82.71 = 1.1365 (cases) ; 52.33 / 43.43 = 1.2050 (deaths)

Projected to a full week at the same daily rate: **≈ 658 cases and ≈ 366 deaths** notified for w/e 16 Aug (against 579
and 304). The notification stream has re-accelerated after two flatter weeks — 11 August produced **118 confirmations,
the highest daily figure of the outbreak** — and two new geographic units were reached inside the week (Bas-Uélé on
12 Aug, a further Tshopo health zone on 13 Aug). Only **one** of the seven cohort days (Sun 16 Aug) is unobserved, so
this projection is far firmer than the prior round's two-day extrapolation.

### 3.2 Measured retrospective (backfill) magnitudes *inside the cohort week* — a fourth consecutive quiet week for cases

Cases, day by day (stated new vs cumulative difference):

    10 Aug  4449 − 4381 =  68 ; stated  68  ⇒  0
    11 Aug  4566 − 4449 = 117 ; stated 118  ⇒ −1
    12 Aug  4665 − 4566 =  99 ; stated 100  ⇒ −1
    13 Aug  4727 − 4665 =  62 ; stated  62  ⇒  0
    14 Aug  4843 − 4727 = 116 ; stated 116  ⇒  0
    15 Aug  4945 − 4843 = 102 ; stated 101  ⇒ +1  (explicit: the Makiso-Kisangani case of 14 Aug omitted from N°092)
    ------------------------------------------------------------------
    Σ stated 565 ; Σ cumulative 564 ; net retrospective −1  (gross additions +1 = 0.18% of 564)

Deaths, day by day:

    10 Aug  2061 − 2011 = 50 ; stated 50 (31 community + 19 CTE)  ⇒  0
    11 Aug  2128 − 2061 = 67 ; stated 67 (50 community + 17 CTE)  ⇒  0
    12 Aug  2184 − 2128 = 56 ; stated 53 (28 community + 25 CTE)  ⇒ +3
    13 Aug  2214 − 2184 = 30 ; stated 30 (14 community + 16 CTE)  ⇒  0
    14 Aug  2272 − 2214 = 58 ; stated 58 (38 community + 20 CTE)  ⇒  0
    15 Aug  2325 − 2272 = 53 ; stated 53 (33 community + 20 CTE)  ⇒  0
    ------------------------------------------------------------------
    Σ stated 311 ; Σ cumulative 314 ; net retrospective +3  (0.96% of 314)

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → w/e 2 Aug **−4** → w/e 9 Aug **0**
(stated 72+99+80+67+89+85+87 = 579 = cumulative Δ 579 exactly) → w/e 16 Aug **+1**. Four weeks now with no case-side
dump. The reading of the prior two rounds is confirmed a third time: **the case aggregation backlog was discharged in
the 22 July integration of the harmonised Ituri and North Kivu databases and has not visibly rebuilt.**

**Death-side backfill remains a dribble, but one measured example is larger.** In week 32, 8 August's cumulative
advanced **+44** (1 916 → 1 960) while both INSP N°086 and Africa CDC brief No. 83 state **29** new deaths for the day
— **+15 (34% of that day's increment) were earlier deaths attached late**. Week 33 shows only +3. Preceding weeks:
+24 explicitly retrospective deaths in w/e 2 Aug (of which nine North Kivu deaths *"attached retrospectively"*),
174 of 470 in w/e 26 Jul.

**A newly measured, and growing, death-attribution backlog** (`context_summary.json` line 3847): the report on the data
of **12 August** carries *"84 confirmed deaths that occurred in Ituri treatment centres as still 'to be allocated' by
health zone"*, **13 August** carries **98**, and **15 August** carries **130**.

    84 (12 Aug) → 98 (13 Aug) → 130 (15 Aug)  ⇒ +46 in three days

Important qualification: these deaths **are already in the national cumulative** — what is pending is their *health-zone
attribution*, not their national notification. So they do not inflate horizon-0 truncation of the national death count;
they are direct in-repo evidence that the **attribution** leg for deaths is lengthening, which is why the death CDF
keeps a heavier far tail than the case CDF (§4.4).

**What else is visibly pending at the anchor** (feeding `+1`/`+2` rather than the far tail): **Tshopo** transmitted no
alert data on 13, 14 or 15 August; **Bas-Uélé** — affected since 12 August — has produced no alert table at all (its
line is absent from the 12 August alert table even though the narrative claims six reporting provinces); **Haut-Uélé**
transmitted no consolidated contact data on 15 August because *"four of its health zones did not report"*; and the
coordination pillar had to record on 14 August *"the relaunch of the silent health zones of Damas and Kambala for the
regular transmission of their data"*. Against that, no INSP report of the cohort week has been superseded
(`outdated_INSP_reports.csv`), so nothing published inside the week has been silently rewritten.

### 3.3 Confounders that cut both ways: throughput sharply up, ring-opening collapsed

*Laboratory throughput rose ~40% while positivity fell ~5 points* (`context_summary.json` line 6600):

| day | national samples analysed | confirmations | positivity |
|---|---|---|---|
| 7 Aug | 326 | 89 | 27.3% |
| 8 Aug | 400 | 85 | 21.3% |
| 9 Aug | 405 | 87 | 21.5% |
| 10 Aug | 376 | 78 | 20.7% (Ituri's 63 positives include 10 re-samples) |
| 11 Aug | 516 | 118 | 22.9% (Ituri 119 positives including 21 re-samples; Tshopo no positive) |

    mean positivity 8–11 Aug = (21.3 + 21.5 + 20.7 + 22.9) / 4 = 21.6%
    against 27.3% on 7 Aug and ≈26.1% for Ituri 3–6 Aug (prior round)
    mean volume 8–11 Aug = (400 + 405 + 376 + 516) / 4 = 424.25  against 326 on 7 Aug  ⇒ +30%

Falling positivity on markedly rising volume is the strongest single quantitative signal in the repo that *detection*
is genuinely improving, not merely that more of the same pool is being tested. It both shortens the lab leg and
surfaces older infections — the classic two-sided confounder.

*Alert verification improved on the national aggregate but the contact-ring machinery collapsed* (line 6031):

| day | alerts recorded | verified | validated as suspect | of those, investigated | transferred |
|---|---|---|---|---|---|
| 12 Aug | 1 531 | 1 388 (90.7%) | 328 (23.6%) | 286 (87.2%) | 187 |
| 13 Aug | 1 679 (5 provinces) | 1 630 (97.1%) | 330 (20.2%) | 312 (94.5%) | 253 |
| 14 Aug | 1 699 (4 provinces) | 1 549 (91.2%) | 403 (26.0%) | 334 (82.9%) | 246 |
| 15 Aug | 1 730 | 1 575 (91.0%, 4 provinces) | 380 (24.1%) | 306 (80.5%) | 263 (85.9%) |

That is a clear improvement on the epicentre's 49.0–61.9% of 3–4 August and on the 68.8% of validated suspects
investigated on 7 August. But: **only 23 of Ituri's 115 rings could be opened on 14 August (20.0%) and 21 of 171 on
15 August (12.3%)**, INSP citing *"addresses that could not be found"*; INSP keeps *"the weak escalation of alerts and
the weak listing and follow-up of contacts around confirmed cases"* among its surveillance challenges on every day
8–15 August. Contact follow-up: 84.2% (12 Aug), 82.6% (13 Aug), 83.2% (14 Aug) and **85.3% on 15 Aug**
(20 791 of 24 383) — the first reading at or above INSP's restated 85% operational threshold, though still far from the
95% target, and the contact base jumped from 16 802 (14 Aug) to 24 383 (15 Aug), a 45% one-day rise that is itself a
listing artefact. Haut-Uélé remains the weakest link throughout: alerts 26 (12 Aug), **5** (13 Aug), 31 (14 Aug),
**7** (15 Aug); contact follow-up 69.7% / 69.7% / 61.6% / 61.8%; one of 13 planned laboratories operational; 10 of 38
points of entry activated (26.3%).

Net: the **laboratory and alert-verification legs are shorter and better covered than a week ago; the
contact-ring/detection leg upstream of them has deteriorated**, and the geography keeps spreading into the provinces
with the worst legs (Bas-Uélé, a sixth province, with no alert table at all).

### 3.4 Laboratory / isolation leg by Little's law

Suspect-only stock (line 10508) and daily validated-suspect flow (line 6031):

    suspect stock, 12 Aug : Ituri 259 + NK ≈148 (180 patients × the 82% suspect share measured 14–15 Aug)
                            + Haut-Uélé ≈21 (53 patients × the 39% suspect share of 14 Aug) + Tshopo ≈3   ≈ 431
    suspect stock, 13 Aug : Ituri 283 + NK ≈124 (151 × 0.82) + HU ≈22 + Tshopo ≈5                          ≈ 434
    suspect stock, 14 Aug : Ituri 297 + NK 134 + HU 24 + South Kivu 6                                      =  461
    suspect stock, 15 Aug : Ituri 312 + NK 142 + Tshopo 5 + South Kivu 7                                   =  466
    mean stock = (431 + 434 + 461 + 466) / 4 = 1 792 / 4 = 448.0

    daily inflow (validated suspects) : 328 (12 Aug), 330 (13), 403 (14), 380 (15)
    mean inflow = 1 441 / 4 = 360.25

    mean residence = 448.0 / 360.25 = **1.24 days**    (prior rounds 1.45 d, then 1.34 d)

The lab/isolation leg has now shortened for a third consecutive week. Pending-analysis stocks are near zero nationally;
the residual pockets are Haut-Uélé (1 of 13 laboratories) and Tshopo/Bas-Uélé (non-reporting).

### 3.5 Right-truncation flags, explicit

- INSP's standing footnote — *"the fluctuations of an epidemic curve showing sustained transmission … must be
  interpreted with caution because of **notification delays and the progressive consolidation of the data**"* — is
  quoted for every report through 4 August in `context_summary.json` line 3847 and its companion statement *"the most
  recent period of the curve is explicitly flagged as potentially incomplete"* for the data of 3 August.
- WHO sitrep 12 (2 Aug) *"again shades the most recent epidemiological week of its curve as incomplete because of
  reporting delays"* (line 3847). That is the newest WHO weekly in the repo, so the flag is not re-issued for week 33,
  but the mechanism is unchanged.
- Onset-date completeness of the curve, the two published readings: **2 567 / 3 360 = 76.4%** at 27 July (line 11691)
  and **3 066 / 3 874 = 79.1%** at 3 August (line 3847), with the age-and-sex pyramid at 3 415 / 3 874 = 88.2%. No
  newer figure is published, so roughly **one confirmed case in five still never acquires an onset date**. The
  mortality pyramid stood at **864 of the confirmed deaths (58.1% of the 1 487 at 27 July)** — the last published
  figure — and is the structural reason death *attribution* drags after death *confirmation*.
- INSP's **first-ranked challenge** through 11 August remains *"community resistance to safe and dignified burials and
  to post-mortem sampling, and insecurity targeting the teams"*, with the stated impact of **delayed confirmation,
  under-estimation of cases** (line 10926). Ituri's burial coverage of death alerts: 66 of 82 (80.5%) on 8 Aug, 76 of
  85 (89.4%) on 9 Aug with 10 burials postponed, 70 of 92 (76.1%) on 10 Aug, 59 of 64 (92.1%) on 11 Aug; on 10 and
  11 August *"insecurity together with a stockout of protective suits blocked 10 burials at Mangala"*.
- Late presentation persists at the anchor: *"seven of Ituri's 116 new admissions arrived in an advanced phase of
  illness"* on 15 August (line 18822).

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the cohort week = 314 / 564 = 0.5567   (w/e 9 Aug 304/579 = 0.525 ; w/e 2 Aug 270/540 = 0.500)

Community-death share of confirmed deaths, national, 10–15 August (line 18822):

    community : 31 + 50 + 28 + 14 + 38 + 33 = 194
    total     : 50 + 67 + 53 + 30 + 58 + 53 = 311
    share     : 194 / 311 = 0.6238  ⇒ take **0.62**   (prior round 0.68)

The fall is corroborated qualitatively: in North Kivu the death alerts of the week arose overwhelmingly *in health-care
facilities* — 37 of 49 (75.5%) on 12 Aug and 26 of 35 on 13 Aug — rather than in the community.

    community deaths, ascertained post-mortem : 0.5567 × 0.62 = 0.3452
    in-facility / treatment-centre deaths     : 0.5567 × 0.38 = 0.2115
    living confirmed cases                    :                 0.4433   (= 1 − 0.5567)

Legs, all traceable in-repo:

- **onset → death: median 8 days** — WHO, 2 August (line 18822): *"recent analyses indicate a median interval of eight
  days from symptom onset to death, with almost half of deaths occurring within the first week of illness"*.
- **death → swab ≈ 1 day** (burial/swab coverage of the previous day's death alerts, §3.5).
- **swab → national report = 1.24 days** (§3.4).
- **contact-derived detection share ≈ 0.22**: Africa CDC's cumulative linkage of 15–20% with *"transmission largely
  occurring outside known contact chains"*, and this week's ring collapse (21 of 171 rings opened, 15 Aug), set against
  contact follow-up recovering to 85.3%. The prior round's 0.35 is no longer defensible; 0.22 is.

Weighted mean occurrence(onset) → national-report for **cases**:

    0.3452 × 10.24 d  (community death: 8.0 onset→death + 1.0 to swab + 1.24 lab)  = 3.5349
  + 0.2115 ×  8.00 d  (late admission, then confirmation)                          = 1.6920
  + 0.4433 ×  7.51 d  (0.22 × 4.0 contact-derived + 0.78 × 8.5 late presenter)     = 3.3292
  = **8.56 days**       (prior round 8.26 d)

The slight lengthening is the net of a shorter lab leg (−0.10 d) against a heavier community-death weight in the case
mix and a lower contact-derived share (+0.40 d).

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~62% of them (swab ≈1 d + lab 1.24 d
≈ 2.24 d, plus ~1 d provincial aggregation) and is near-simultaneous for the treatment-centre fraction (~1.5 d), giving
a core mean of roughly 0.62 × 3.2 + 0.38 × 2.5 = **2.93 d** — but the *distribution* has a much heavier right tail than
that mean suggests, because a material minority of deaths reach the national count days-to-weeks late (the measured
+15 of 8 August, the +9 North Kivu deaths attached retrospectively on 2 Aug, Haut-Uélé's cumulative deaths raised 30→34
on 2 Aug, the 84→130 Ituri treatment-centre deaths awaiting allocation, the mortality pyramid at 58.1%, and 45
previously un-notified community deaths surfaced in a single Mongbwalu-area record review, line 3209). Median taken as
**≈ 4.1 d** (prior round 4.3 d — shortened by the shorter lab leg and the larger, faster treatment-centre share).

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that are
*ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness of the
cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, carried explicitly.** Because the anchor (Sat 15 Aug) is one day short of the cohort
week-end (Sun 16 Aug), "this week's report" is ambiguous. Convention **A** uses the data actually in hand (cut-offs
15 Aug, then +7 d: 22, 29 Aug, 5, 12 Sep); convention **B** uses the report that will carry the full cohort week
(cut-offs 16, 23, 30 Aug, 6, 13 Sep). Days available:

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 10 Aug | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 11 Aug | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 12 Aug | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 13 Aug | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 14 Aug | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 15 Aug | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 16 Aug | −1 → 0 | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

The published numbers are the linear blend **0.6 A + 0.4 B**, weighted towards the information actually held (the same
device and weighting as the 2026-08-11 and 2026-07-28 rounds). Blending is linear, so every coherence identity
survives it.

**Within-week occurrence weights.** Notifications grew 1.1365 week-on-week for cases and 1.2050 for deaths (§3.1), and
two new geographic units were reached inside the week, so occurrences are taken as growing somewhat faster than the
prior round's 1.015/day: `w_d ∝ 1.02^i` (≈1.15/week).

    Σ 1.02^i, i = 0…6 = 1 + 1.02 + 1.0404 + 1.061208 + 1.08243216 + 1.10408080 + 1.12616242 = 7.43428338
    w = 0.134512, 0.137202, 0.139946, 0.142745, 0.145600, 0.148512, 0.151482   (Σ = 1.000000)

**`π`.** `π_cases = 0.72`, `π_deaths = 0.83` (prior round 0.71 / 0.82). Both nudged up one point, on the single
strongest quantitative signal available: **national test volume up ~30% (326 → mean 424/day) with positivity down from
27.3% to a mean 21.6%** (§3.3), plus alert verification at 90.7–97.1%, validated-suspect investigation at 80.5–94.5%
(against 68.8% on 7 Aug), contact follow-up back above the 85% threshold on 15 Aug, and two silent health zones (Damas,
Kambala) relaunched for regular data transmission. Held back from a larger revision by the reported-CFR creep — 45.5%
(7 Aug) → 45.6 → 45.9 → 46.3 → 46.6 → 46.8 → 46.8 → 46.9 → **47.0% (15 Aug)** — by the ring-opening collapse (21 of
171), and by Haut-Uélé / Tshopo / Bas-Uélé non-reporting.

Implied true CFR = 47.0% × 0.72/0.83 = **40.8%** (prior round 45.5% × 0.71/0.82 = 39.4%). The 1.4-point rise is read as
**death-side lag catch-up, not a change in severity or a loss of case ascertainment**: deaths grew 1.2050 week-on-week
against cases 1.1365, i.e. the cumulative death total is closing on the cumulative case total exactly as a lagged
series does when incidence stops accelerating. INSP's own reading — high lethality *"compatible with late detection of
cases and under-notification of less severe forms"* — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.56 d:**
F(0)=.012 F(1)=.034 F(2)=.072 F(3)=.130 F(4)=.188 F(5)=.248 F(6)=.316 F(7)=.390 F(8)=.464 F(9)=.528 F(10)=.586
F(11)=.637 F(12)=.681 F(13)=.718 F(14)=.751 F(15)=.779 F(16)=.804 F(17)=.825 F(18)=.844 F(19)=.860 F(20)=.874
F(21)=.887 F(22)=.898 F(23)=.908 F(24)=.917 F(25)=.925 F(26)=.932 F(27)=.938 F(28)=.944 F(29)=.949 F(30)=.954
F(31)=.958 F(32)=.962 F(33)=.965 F(34)=.968.
(Median: 8 + (.500 − .464)/(.528 − .464) = 8 + 0.036/0.064 = **8.56 d** ✓)

**Death CDF (DRC), median 4.06 d, heavier far tail:**
F(0)=.048 F(1)=.148 F(2)=.272 F(3)=.392 F(4)=.496 F(5)=.566 F(6)=.622 F(7)=.667 F(8)=.704 F(9)=.735 F(10)=.762
F(11)=.785 F(12)=.805 F(13)=.822 F(14)=.837 F(15)=.851 F(16)=.863 F(17)=.874 F(18)=.884 F(19)=.892 F(20)=.900
F(21)=.907 F(22)=.913 F(23)=.919 F(24)=.925 F(25)=.930 F(26)=.935 F(27)=.939 F(28)=.943 F(29)=.947 F(30)=.951
F(31)=.954 F(32)=.957 F(33)=.960 F(34)=.963.
(Median: 4 + (.500 − .496)/(.566 − .496) = 4 + 0.004/0.070 = **4.06 d** ✓)

Convention: a day with negative time available at the cut-off contributes **0**, not `F(0)`.

### 4.2 Worked arithmetic — DRC cases

Convention A, horizon 0 (`F` at 5, 4, 3, 2, 1, 0, − = .248, .188, .130, .072, .034, .012, 0):

    0.134512(.248)=0.0333590   0.137202(.188)=0.0257940   0.139946(.130)=0.0181930
    0.142745(.072)=0.0102776   0.145600(.034)=0.0049504   0.148512(.012)=0.0017821   0.151482(0)=0
    Σ_A0 = 0.094356

Convention B, horizon 0 (`F` at 6, 5, 4, 3, 2, 1, 0 = .316, .248, .188, .130, .072, .034, .012):

    0.0425058 + 0.0340261 + 0.0263098 + 0.0185569 + 0.0104832 + 0.0050494 + 0.0018178 = Σ_B0 = 0.138749

Remaining weighted sums (same method, `F` values from §4.1):

    A: Σ_A1 = 0.509665   Σ_A2 = 0.795520   Σ_A3 = 0.905094   Σ_A4 = 0.952539
    B: Σ_B1 = 0.567643   Σ_B2 = 0.817932   Σ_B3 = 0.914325   Σ_B4 = 0.956704

Blend 0.6 A + 0.4 B, then × π = 0.72:

    h=0 : 0.6(0.094356) + 0.4(0.138749) = 0.112113  × .72 = 0.080722  ⇒ unreported = **0.919**
    +1  : 0.6(0.509665) + 0.4(0.567643) = 0.532856  × .72 = 0.383657
    +2  : 0.6(0.795520) + 0.4(0.817932) = 0.804485  × .72 = 0.579229
    +3  : 0.6(0.905094) + 0.4(0.914325) = 0.908786  × .72 = 0.654326
    +4  : 0.6(0.952539) + 0.4(0.956704) = 0.954205  × .72 = 0.687028

Incremental late-report fractions (successive differences of cumulative completeness):
**+1 0.303, +2 0.196, +3 0.075, +4 0.033** (Σ = 0.607). Residual at +4 = 0.919 − 0.607 = **0.312**
(model value 1 − 0.687028 = 0.313; the 0.001 gap is rounding, and the CSV carries the internally coherent chain), of
which `1 − π = 0.280` is the permanent component and ≈0.032 is still in the pipeline beyond four weeks.

*Bracket, for transparency:* convention A alone gives horizon-0 unreported 1 − 0.72(0.094356) = **0.932**; convention B
alone gives 1 − 0.72(0.138749) = **0.900**. The 50% and 90% intervals below span and exceed that 0.900–0.932 bracket.

### 4.3 Worked arithmetic — DRC deaths

    Σ_A0 = 0.266549   Σ_A1 = 0.723324   Σ_A2 = 0.859401   Σ_A3 = 0.917866   Σ_A4 = 0.949764
    Σ_B0 = 0.355546   Σ_B1 = 0.752253   Σ_B2 = 0.870643   Σ_B3 = 0.923772   Σ_B4 = 0.953310

Blend 0.6 A + 0.4 B, × π = 0.83:

    h=0 : 0.302148 × .83 = 0.250783  ⇒ unreported = **0.749**
    +1  : 0.734896 × .83 = 0.609963
    +2  : 0.863898 × .83 = 0.717035
    +3  : 0.920228 × .83 = 0.763790
    +4  : 0.951182 × .83 = 0.789481

Late: **+1 0.359, +2 0.107, +3 0.047, +4 0.026** (Σ = 0.539). Residual at +4 = 0.749 − 0.539 = **0.210**
(model value 1 − 0.789481 = 0.211; rounding, CSV carries the coherent chain). Of the 0.210: 0.170 permanent
(`1 − π`) + ≈0.040 slow pipeline.
*Bracket:* convention A alone 1 − 0.83(0.266549) = **0.779**; convention B alone 1 − 0.83(0.355546) = **0.705**.

### 4.4 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.749) than for cases (0.919) because for ~62% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.24-day lab leg) and for the other ~38% the death
occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom onset,
~8.6 days before it reaches the national count. But *relative to what is still missing*, death attribution drags
longer: once the permanent floor is removed, 0.040 of the 0.210 death residual (19%) is live pipeline against 0.032 of
the 0.312 case residual (10%); the death CDF only reaches 0.963 at 34 days against 0.968 for cases. That asymmetry is
what the in-repo measurements show — the mortality pyramid is 58.1% complete against 79.1% for the onset curve, the
Ituri treatment-centre deaths awaiting health-zone allocation grew 84 → 98 → 130 across 12–15 August, 8 August's death
increment (+44) exceeded the day's stated deaths (29) by **15**, and 45 previously un-notified community deaths
surfaced in a *single* Mongbwalu-area record review.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.081, 0.303, 0.196, 0.075, 0.033, ≈0.032 beyond)`; recent weekly growth of
the notification stream `g = 94.00/82.71 = 1.1365`. The fraction of a reporting week's notifications that belong to
that week's own cohort is

    Σ q_k g^−k = 0.081 + 0.303/1.1365 + 0.196/1.29163 + 0.075/1.46791 + 0.033/1.66768 + 0.032/1.89532
               = 0.081 + 0.26661 + 0.15175 + 0.05110 + 0.01979 + 0.01688 = 0.5871

    N_cases(10–16 Aug) ≈ 658 / 0.587 ≈ **1 121**    (at g = 1.00 → 658/0.720 = 914 ; at g = 1.25 → 658/0.511 = 1 287)
    ⇒ central **≈ 1 100**, plausible range 900–1 300

| DRC cases | fraction | ≈ count (N ≈ 1 100) |
|---|---|---|
| in this week's report | 0.081 | ~89 |
| late at +1 (w/e 23 Aug) | 0.303 | ~333 |
| late at +2 (w/e 30 Aug) | 0.196 | ~216 |
| late at +3 (w/e 6 Sep) | 0.075 | ~83 |
| late at +4 (w/e 13 Sep) | 0.033 | ~36 |
| **still missing after +4** | **0.312** | **~343** (~308 permanent + ~35 pipeline) |

**Deaths.** Direct convolution with `q = (0.251, 0.359, 0.107, 0.047, 0.026, ≈0.040)` and `g = 52.33/43.43 = 1.2050`:
`Σ q_k g^−k = 0.251 + 0.29795 + 0.07370 + 0.02687 + 0.01234 + 0.01575 = 0.6776`, and `N_deaths ≈ 366/0.678 ≈ 540`.
Cross-check via the ascertainment-corrected CFR: 40.8% applied to a cohort roughly one week earlier (w/e 9 Aug,
N ≈ 579/0.587 ≈ 986) gives ~402. The two routes disagree because `g = 1.2050` for deaths is itself partly lag
catch-up rather than true growth (§4.1). Take **N_deaths ≈ 450 (range 380–540)**. Then on-time ~113; late +1 ~162,
+2 ~48, +3 ~21, +4 ~12 (~243 late in total); still missing after +4 ~95 (~77 permanent + ~18 pipeline).

**Note against the prior round.** Last week's file implied N_cases(3–9 Aug) ≈ 880 and N_deaths ≈ 360; re-run with this
week's `g`, week 32 would imply ≈ 986 cases. The present ≈ 1 100 / ≈ 450 for 10–16 Aug is consistent with a
re-accelerating epidemic (118 confirmations on 11 Aug, a sixth province on 12 Aug). None of these count columns is a
forecast.

---

## 6. Main uncertainties

1. **The one-day anchor shortfall is a repo artefact, not an epidemiological fact — but it is smaller than last week's.**
   Sunday 16 August (SitRep N°094, publishing 17 Aug) is simply not in the repo. If it had been captured, horizon-0
   unreported for cases would be ≈0.900 rather than 0.919 (deaths ≈0.705 rather than 0.749). The whole 0.900–0.932
   (cases) / 0.705–0.779 (deaths) convention bracket sits inside the published 90% intervals, and the *late* fractions
   are far less sensitive to it than the headline. This is the single biggest reason both headlines fall week-on-week
   (cases 0.930 → 0.919, deaths 0.800 → 0.749): last round two of seven cohort days were unobserved, this round one.
2. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). If the cohort were defined by *notification/detection*
   date — what INSP actually tabulates day to day — horizon-0 truncation would collapse to the aggregation leg plus the
   one unobserved day (≈0.16–0.22 for cases, ≈0.16–0.22 for deaths). The lower 90% tails are deliberately stretched
   towards that reading (cases lo90 0.825, deaths lo90 0.615) but not all the way, because the published quantity is
   defined on occurrence.
3. **Harmonisation is lumpy and this is now the fourth quiet week in a row for cases.** 22 July released 272 cases and
   174 deaths at once; then −4 cases (w/e 2 Aug), 0 (w/e 9 Aug), +1 (w/e 16 Aug). Either the case aggregation backlog
   really was discharged (the reading adopted) or a new one is accruing silently behind Tshopo's non-reporting on 13, 14
   and 15 August, Bas-Uélé's complete absence from the alert tables since it became affected on 12 August, and
   Haut-Uélé's four non-reporting health zones on 15 August. Hence the wide `+1`/`+2` case intervals (`+1` 90% CI
   0.172–0.440).
4. **Sunday 16 August is unobserved and Sundays are not reliably low.** The projection of 564 → ~658 cases and 314 →
   ~366 deaths for the full week assumes the 10–15 Aug daily rate holds. The two Sundays we can see cut both ways —
   9 Aug produced 87 cases (above that week's mean of 82.7) while 2 Aug produced 58 (below 77.1) — so the sign of the
   error is genuinely unknown.
5. **`π` is inferred here from testing-scale-up arithmetic, not derived from a capture–recapture study.** 0.72 / 0.83
   rest on volume-up/positivity-down (§3.3), alert-verification and contact-follow-up recovery, set against the CFR
   creep to 47.0% and the ring-opening collapse. They set most of the `+4` residual (0.280 of 0.312 for cases, 0.170 of
   0.210 for deaths). **The `+4` residual is the bridge to the separately estimated permanent undercount and should be
   reconciled against it, not read as an independent estimate of it.**
6. **Geographic heterogeneity is averaged away and the footprint keeps widening.** Ituri still concentrates 84.8% of
   cumulative cases and 88.1% of the day's confirmations on 15 August, but the outbreak now spans **six** provinces and
   55 of 151 health zones after Bas-Uélé (12 Aug) and a further Tshopo zone (13 Aug). Ituri and North Kivu have short
   lab legs; Haut-Uélé (1 of 13 laboratories, contact follow-up 61.6–69.7%, 26.3% of points of entry, alerts down to 5
   and 7 on 13 and 15 Aug), Tshopo (nothing transmitted on 13–15 Aug) and Bas-Uélé (no alert table at all) carry a
   3–4-week-plus drag. A national average understates the tail if the drift continues.
7. **Data-quality drift in the repo series is worse this run, in a new place.** The 12, 13 and 14 August rows carry the
   confirmed-death cumulative in the *recovered* column and an unidentifiable number (634 / 749 / 777) in the *deaths*
   column, and the metadata's gap-fallbacks repeat the error; the 2026-08-08 row is really 7 August and the true
   8 August point (4 294 / 1 960) is missing from the CSV altogether; the 2026-08-06 row holds non-cumulative junk;
   three column labels remain wrong. Every figure used above was therefore reconciled against the INSP/Africa CDC
   narrative (§2c). Weekly increments taken from cumulative differences inherit all of this.
8. **Uganda's exclusion is a status judgement, not a completeness estimate.** With the outbreak formally over since
   28 July, the full 42 days elapsed (WHO, 2 Aug), zero admissions, zero contacts and a dashboard 21 days stale, no
   occurrence cohort exists for 10–16 Aug to assess.

---

## 7. Uganda — conditional profile, deliberately NOT in the CSV

Recorded for continuity and for use only if a re-introduction is confirmed. Basis unchanged: one measured onset→report
gap (the 21 June truck driver — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June ⇒
**6 days**, `spread_summary.json` line 3056); index case detected only at death (admitted Kampala 11 May, died 15 May,
confirmed 15–16 May); four operational laboratories including mobile units at Bwera (Kasese) and Arua City with *"a
turnaround time of under 24 hours"*; 2 482 persons tested for 20 cases (0.8% positivity). Offsetting these: outbreak
declared over, 0 contacts, 0 admissions, dashboard frozen at 2026-07-28 and now *"Updated 21 days ago"*, so first
detection of a re-introduction would likely again be at or after death. Effective cut-off taken as 8 August via the
Africa CDC continental briefs (No. 83 is the newest that carries Uganda), uniform within-week weights,
`π_cases = 0.84`, `π_deaths = 0.88`, case median 7.4 d, death median 4.5 d, and a **seven-day** anchor shortfall
(nothing has been published on Uganda for the cohort week at all):

| metric | h=0 | +1 | +2 | +3 | +4 | still @ +4 |
|---|---|---|---|---|---|---|
| cases (unreported / late) | 0.962 | 0.398 | 0.220 | 0.089 | 0.040 | 0.215 |
| deaths (unreported / late) | 0.905 | 0.481 | 0.152 | 0.062 | 0.032 | 0.178 |

Implied late counts: **≈ 0 for both metrics**, because the cohort is ≈ 0.

---

## 8. Self-check

- 18 rows; header matches the specified schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 or 1.000.
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 18 rows.
- Cases: Σ late = 0.303 + 0.196 + 0.075 + 0.033 = 0.607; 0.919 − 0.607 = 0.312 = `still_+4` ✓.
  `still` = 0.616 / 0.420 / 0.345 / 0.312 = 0.919 − cumulative late (0.303 / 0.499 / 0.574 / 0.607) ✓, non-increasing ✓.
- Deaths: Σ late = 0.359 + 0.107 + 0.047 + 0.026 = 0.539; 0.749 − 0.539 = 0.210 = `still_+4` ✓.
  `still` = 0.390 / 0.283 / 0.236 / 0.210 = 0.749 − cumulative late (0.359 / 0.466 / 0.513 / 0.539) ✓, non-increasing ✓.
- Horizon week-endings 2026-08-23 / 08-30 / 09-06 / 09-13 = `current_week_ending` + 7/14/21/28 d ✓.
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/*`, `data/spread-summaries/spread_summary.json` or
  `data/context-summaries/context_summary.json`, with line references in §1 and §3. No remembered or externally
  sourced delay distribution was used.
