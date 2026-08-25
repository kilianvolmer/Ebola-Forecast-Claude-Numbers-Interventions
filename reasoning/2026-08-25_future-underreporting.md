# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak

`forecast_date` **2026-08-25** · `anchor_date` **2026-08-22** · `current_week_ending` **2026-08-23** (epi week 34, Mon 17 Aug → Sun 23 Aug)
Companion CSV: `forecasts/future_underreporting/2026-08-25.csv` (**18 rows = 1 country × 2 metrics × 9 quantities**)

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (deaths) that truly
occurred in **17 → 23 August 2026**, what fraction was **not** in that week's report, and how much of it arrives as
**late reports** in the four following weekly reports. It is **not** a four-week incidence forecast and it is **not**
the permanent-undercount estimate. The `still_unreported_fraction` at `+4` is the bridge: the residual still missing
after four weeks of backfill, which hands over to the separately-estimated permanent undercount. "Unreported this
week" ≠ "never reported".

**Priors.** `reasoning/2026-08-18_future-underreporting.md` (cohort week 33, 10–16 Aug), and behind it the 2026-08-11,
2026-08-04 and 2026-07-28 files, are used as priors and explicitly revised below (§7), not copied.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / confirmed deaths / recovered / daily-validated suspects / patients in isolation / contacts seen, 2026-05-14 → **2026-08-22**; rows 2026-08-15 … 2026-08-22 are the cohort-week series used in §3, after the column repairs of §2e |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date = 2026-08-20`, `latest_value` **5375** (cases) / **2557** (deaths) / **1167** (recovered) / **737** (isolation); `insp_fallback` for **2026-08-22** = SitRep **N°0100** (`https://insp.cd/sitrep-n0100-mvebdb-22-08-2026/`, `report_number 100`, `downloaded_report: false`) carrying only `cases: "2642"` and `recovered: "1200"`; `insp_gap_fallbacks` for **2026-08-16** (N°094), **2026-08-18** (N°096) and **2026-08-21** (N°099), each `downloaded_report: false` and each mislabelling one column (§2e) |
| `data/processed/outdated_INSP_reports.csv` | last supersession **2026-07-28T00:26Z** (a 19 May report); **no INSP report of the cohort week has been superseded or republished** — the delay measured below is not a republication artefact |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `…_numerical_values.csv`, `…_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_updated_relative = "Updated 28 days ago"`, cumulative frozen at 20 cases / 2 deaths / 18 recoveries, **0 current admissions, 0 active contacts**; case series ends 2026-07-28 with 0 new cases on every day from 2026-06-22. **New this run:** the 2026-07-28 snapshot row's `total_persons_tested` now reads **3 525** where the 2026-07-21 row still reads **2 482** (and where the prior round recorded 2 482 for both) — a **+1 043 (+42.0%)** retrospective revision to a five-week-old frozen data point (§3.6) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 723): day-by-day narrative for SitReps **N°094 → N°0100** (16 → 22 Aug), **WHO weekly external situation report 14 (data as of 16 August 2026)** and Africa CDC brief No. 91; `report_history` lines 694–713 (`date_report 2026-08-23` for `2026-08-22_INSP_report.pdf` — the standing 1-day publication lag holds through the anchor); `last_confirmed_case_date 2026-08-22`, `status "active"`. Uganda country record (lines 3234–3242): `status "ended"`, `last_confirmed_case_date "2026-06-21"`, newest Uganda-bearing source Africa CDC brief No. 83 (8 Aug) |
| `data/context-summaries/context_summary.json` | line 3987 (revisions / harmonisation / internal inconsistencies, through **20 Aug**), 4631 (contact follow-up and alert tables through **22 Aug**), 6321 (alert management through 20 Aug), 6925 (laboratory throughput / positivity through **20 Aug**), 11033 (isolation & bed stock through **22 Aug**), 952 (Ituri IPC, ring opening and death-alert swabbing through 20 Aug), 12277 (unallocated cases and Ituri deaths "to be allocated" through **22 Aug**), 16642 (detection lag in newly reporting zones), 17462 (weekly-trend / risk statements through 20 Aug incl. WHO 16 Aug), 19721 (community-death share, **WHO median onset→death = 8 days**, late presentation), 5095 (points of entry / body swabbing through 22 Aug) |
| `data/npi-summaries/npi_summary.json` | line 701 (active case finding + retrospective documentary review of cases and deaths, WHO restated 16 Aug) — qualitative only, no new delay quantity |
| `data/pharma-summaries/pharma_summary.json` | screened; no independent delay quantity newer than the context file, nothing used numerically |

**Newest WHO weekly is now report 14, data as of 16 August 2026** (`spread_summary.json` line 723). No report 13
(which would cover 9 Aug) exists anywhere in the repo — grep for "situation report 13" returns nothing. So week 33 has
a WHO weekly and the cohort week 34 does not; the cohort rests on INSP dailies N°095–N°0100 cross-checked against the
GitHub series and Africa CDC.

---

## 2. Frame

**a) Calendar.** 2026-01-01 = Thursday. Day-of-year of 2026-08-25 = (31+28+31+30+31+30+31) + 25 = 212 + 25 = 237;
(237 − 1) mod 7 = 236 mod 7 = 236 − 231 = 5; Thursday + 5 = **Tuesday**. Cross-checks: 2026-08-23 → day 235,
234 mod 7 = 3 → **Sunday**; 2026-08-22 → day 234, 233 mod 7 = 2 → **Saturday**; 2026-08-17 → day 229,
228 mod 7 = 4 → **Monday**. Independently anchored by the Uganda dashboard string `"Tuesday, 28 July 2026"`
(day 209, 208 mod 7 = 5 → Tuesday ✓). ISO week 1 of 2026 begins Mon 2025-12-29; week 34 begins
2025-12-29 + 33×7 = +231 d = **2026-08-17** and ends **2026-08-23**. So the most recent Mon–Sun reporting week — the
cohort — is **week 34, Mon 17 Aug → Sun 23 Aug**, and `forecast_date` 2026-08-25 is the Tuesday after it.

**b) Anchor — one day short again.** The newest data point held is **SitRep N°0100 for the reporting day of
22 August 2026**, published 23 Aug (`report_history`: `date_report 2026-08-23` for `2026-08-22_INSP_report.pdf`).
`spread_summary.json` line 723: *"INSP's situation report N°0100 for the reporting day of 22 August 2026 records
55 new confirmed cases nationally, including 23 community deaths confirmed by post-mortem swab and 13 confirmed deaths
inside treatment centres (36 confirmed deaths of the day) … One additional confirmed case was added to the Haut-Uélé
cumulative following data correction and reconciliation and is not counted among the day's 55 new confirmations, so the
national cumulative total reaches 5 514 confirmed cases and 2 642 confirmed deaths (case fatality 47.9%)"*. So
`anchor_date = 2026-08-22`, and **Sun 23 Aug (SitRep N°101, publishing 24 Aug) has had zero reporting opportunity in
anything we hold** — one of seven cohort days unobserved, the same shortfall as the prior round.

**c) Reconstructed daily series for the cohort week** (SitReps N°094–N°0100 via `spread_summary.json` line 723,
cross-checked against the CSV and, for 17–20 Aug, against the GitHub series in the metadata):

| date | SitRep | cum cases | new cases | cum deaths | new deaths | community deaths |
|---|---|---|---|---|---|---|
| Sun 16 Aug | N°094 | 5 021 ✓CSV | 76 (Ituri 63, NK 11, HU 1, Tshopo 1) | 2 378 (WHO 14) | 53 | 30 of 53 (56.6%) |
| Mon 17 Aug | N°095 | 5 105 ✓CSV | 84 (Ituri 52, NK 26, HU 6) | 2 420 ✓CSV | 42 | 29 of 42 (69.0%) |
| Tue 18 Aug | N°096 | 5 208 ✓CSV | 103 (Ituri 82, NK 12, HU 8, **Bas-Uélé 1 — Viadana, new HZ**) | 2 476 | 56 | 35 of 56 (62.5%) |
| Wed 19 Aug | N°097 | 5 290 ✓CSV | 81 stated, **+82** cumulative (Tshopo harmonisation 14→15, one retrospective case) | 2 516 ✓CSV | 40 | 23 of 40 (57.5%) |
| Thu 20 Aug | N°098 | 5 375 ✓CSV | 85 (Ituri 63, NK 17, HU 5) | 2 557 ✓CSV | 41 | 18 of 41 (43.9%) |
| Fri 21 Aug | N°099 | 5 458 | 83 (Ituri 62, NK 18, HU 3; **Mutwanga, NK, new HZ**) | 2 606 | 49 | 27 of 49 (55.1%) |
| Sat 22 Aug | N°0100 | **5 514** | 55 stated, **+56** cumulative (one Haut-Uélé case added after data correction) | **2 642** | 36 | 23 of 36 (63.9%) |
| Sun 23 Aug | — | *no data* | — | *no data* | — | — |

Independent second column: `national_suspected_cases_in_isolation` reads 730 (15 Aug), 782 (17 Aug), 837 (19 Aug),
737 (20 Aug) — no repo defect, and the case-management block (`context_summary.json` line 11033) gives provincial
patient totals for every day 17–22 Aug, used for Little's law in §3.4. The GitHub metadata's `latest_date 2026-08-20`
with `latest_value` 5375 / 2557 / 1167 / 737 confirms the 20 Aug row exactly on four columns.

**d) Affected countries — DRC only; Uganda excluded again.**

- **DRC — included, active.** SitRep N°0100 (22 Aug): 5 514 confirmed cases, 2 642 confirmed deaths, CFR 47.9%,
  **57 of 151 health zones** across **six** provinces (Ituri 28/36, North Kivu 13/34, Haut-Uélé 6/13, Tshopo 7/23,
  South Kivu 1/34, Bas-Uélé 2/11) after **Viadana** (Bas-Uélé) on 18 August and **Mutwanga** (North Kivu) on
  21 August. `spread_summary.json`: `status "active"`, `last_confirmed_case_date "2026-08-22"`.
- **Uganda — EXCLUDED (no active transmission).** `spread_summary.json` lines 3239–3240: `status "ended"`,
  `last_confirmed_case_date "2026-06-21"`. The MoH declared the outbreak over on 28 July; Africa CDC brief No. 83
  (8 Aug, the newest Uganda-bearing source in the repo) states Uganda's figures are *"retained only as historical
  continental totals … excluded from DRC operational indicators"*; WHO sitrep 12 (2 Aug) records the **full 42 days
  elapsed**. The MoH dashboard is **28 days stale** with 0 admissions and 0 active contacts, and
  `numerical_data_uganda_cases.csv` shows 0 new cases on every day since 22 June. Uganda's true cohort for
  17–23 Aug is ≈ 0 cases and ≈ 0 deaths, so there is no occurrence cohort whose completeness can be assessed; a
  conditional profile is kept in §7 and deliberately **not** in the CSV. *(Note: the task framing says "currently DRC
  and Uganda"; the repo evidence says Uganda ended. Data discipline — WHO / national MoH over the framing — decides
  it. The exclusion is a status judgement, reversible the moment a re-introduction is confirmed.)*
- **Also excluded:** France (single imported case) and the unnamed European country that received a medevaced aid
  worker on 12 July (`spread_summary.json` line 723, Africa CDC briefs of 14–17 July) — imported / medevac-only, no
  local transmission.

**e) Column repairs and repo defects, re-verified this run.** The DRC CSV's cohort-week rows are **worse than last
round**: five of the eight rows 15–22 Aug are column-shifted, and one is missing its headline column entirely. Every
repair is against the INSP narrative of `spread_summary.json` line 723 (authoritative over pipeline labels):

| CSV date | CSV cases / deaths / recovered as written | narrative (SitRep) | repair |
|---|---|---|---|
| 2026-08-15 | 4945 / 2325 / 1040 | N°093: 4 945 / 2 325 | clean ✓ |
| 2026-08-16 | 5021 / *(blank)* / 1061 | N°094 + WHO 14: 5 021 / **2 378** | cases ✓, recovered ✓, **deaths absent from CSV** — taken from narrative |
| 2026-08-17 | 5105 / 2420 / 1091 | N°095: 5 105 / 2 420 | clean ✓ |
| 2026-08-18 | 5208 / *(blank)* / **2476** | N°096: 5 208 / **2 476** | **deaths carried in the *recovered* column**; recovered absent |
| 2026-08-19 | 5290 / 2516 / 1152 | N°097: 5 290 / 2 516 | clean ✓ |
| 2026-08-20 | 5375 / 2557 / 1167 | N°098: 5 375 / 2 557 | clean ✓ (and = GitHub `latest_value`) |
| 2026-08-21 | **2606** / *(blank)* / **5458** | N°099: 5 458 / 2 606 | **cases and deaths swapped** — 5 458 sits in the *recovered* column, 2 606 in the *cases* column |
| 2026-08-22 | **2642** / *(blank)* / 1200 | N°0100: **5 514** / 2 642 | **deaths sit in the *cases* column**; the case cumulative 5 514 is **absent from the CSV altogether** and taken from the narrative |

Arithmetic checks that validate each repair against the surrounding monotone cumulative series:
`5458 + 56 = 5514` ✓ (N°0100's 55 stated + 1 reconciliation case) and `2606 + 36 = 2642` ✓ (N°0100's 36 deaths);
`5375 + 83 = 5458` ✓ and `2557 + 49 = 2606` ✓; `5208 − 5105 = 103` = N°096's stated 103 ✓; and the *deaths* reading of
the 08-22 value is forced, because the case cumulative cannot fall from 5 458 to 2 642 in a monotone series.
The metadata's `insp_fallback` / `insp_gap_fallbacks` for 16, 18, 21 and 22 Aug repeat the same mislabelling and each
carries `downloaded_report: false`.

Defects carried forward: rows **2026-08-12/-13/-14** still carry the confirmed-death cumulative (2 184 / 2 214 / 2 272)
in the *recovered* column with unidentifiable numbers (634 / 749 / 777) in the *deaths* column; row **2026-08-08**
still holds the **7 August** data (4 209 / 1 916), the true 8 Aug point (4 294 / 1 960) being absent; row
**2026-08-06** still holds non-cumulative junk (5 / 53 / 3 / 4 / 2) against the narrative's 4 120 / 1 887; and the
labels `national_suspected_cases_under_investigation` (= contacts seen in 24 h),
`national_cumulative_suspected_cases` (= a *daily* validated-suspect count) and
`national_suspected_cases_in_isolation` (= *total* patients in isolation) remain wrong. **All arithmetic below uses the
narrative-reconciled series of §2c.**

**f) Horizons.** `+1` **2026-08-30**, `+2` **2026-09-06**, `+3` **2026-09-13**, `+4` **2026-09-20**
(= `current_week_ending` + 7 / 14 / 21 / 28 d).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments (cumulative differences at Sunday week-ends)

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-07-19 | 2 423 | 460 | 967 | 248 |
| 2026-07-26 | 3 262 | **839** (272 retrospective, WHO 11) | 1 437 | **470** (174 retrospective, WHO 11) |
| 2026-08-02 | 3 802 | 540 | 1 707 | 270 |
| 2026-08-09 | 4 381 | 579 | 2 011 | 304 |
| 2026-08-16 | 5 021 | **640** | 2 378 | **367** |
| **2026-08-23 (cohort)** | **5 514 at 22 Aug** | **493 in 6 of 7 days** | **2 642 at 22 Aug** | **264 in 6 of 7 days** |

Arithmetic: 5 514 − 5 021 = **493** cases and 2 642 − 2 378 = **264** deaths over the six days 17–22 Aug.
Week 33 for comparison: 5 021 − 4 381 = **640** cases and 2 378 − 2 011 = **367** deaths over seven days.

Daily rates:

    w/e 16 Aug : 640 / 7 = 91.43 cases/day ; 367 / 7 = 52.43 deaths/day
    17–22 Aug  : 493 / 6 = 82.17 cases/day ; 264 / 6 = 44.00 deaths/day
    ratios     : 82.17 / 91.43 = 0.8988 (cases) ; 44.00 / 52.43 = 0.8392 (deaths)

Projected to a full week at the same daily rate: **≈ 575 cases and ≈ 308 deaths** notified for w/e 23 Aug (against 640
and 367). *Calibration of the prior round:* it projected ≈ 658 cases and ≈ 366 deaths for w/e 16 Aug from six days;
the realised full-week figures are 640 and 367 — errors of −2.7% and +0.3%. The one-day extrapolation is reliable.

The notification stream **decelerated** this week after re-accelerating last week. Against that, WHO's report 14
(16 Aug) compares the 21 days to 16 Aug with the preceding 21 days and finds cases **+7.4%** and deaths **+2.7%**
nationally, i.e. roughly flat-to-slightly-growing over three weeks — so the week-on-week ratio of 0.90 is not yet a
turning point. Both readings are carried in §4.1 (occurrence weights) and §5 (implied counts).

*A caution on WHO's own 7-day figure.* WHO 14 states *"564 confirmed cases and 314 confirmed deaths were notified in
the last 7 days"*. But 5 021 − 4 381 = **640** and 2 378 − 2 011 = **367**, and 564 / 314 equal **exactly**
4 945 − 4 381 and 2 325 − 2 011, i.e. the *six-day* increments to 15 Aug. WHO's own 21-day figures reconcile to the
unit (5 021 − 1 759 = 3 262 = the 26 Jul cumulative ✓; 2 378 − 941 = 1 437 ✓), so I read the "last 7 days" line as a
**window-labelling artefact**, not as evidence that 76 cases (11.9%) and 53 deaths (14.4%) of the week were
retrospectively reassigned to earlier weeks. The alternative reading is recorded as an upper bracket on
notification-week-vs-occurrence-week leakage (§6.2) and is *not* used in the arithmetic.

### 3.2 Measured retrospective (backfill) magnitudes *inside the cohort week* — a fifth consecutive quiet week for cases

Cases, day by day (stated new vs cumulative difference):

    17 Aug  5105 − 5021 =  84 ; stated  84  ⇒  0
    18 Aug  5208 − 5105 = 103 ; stated 103  ⇒  0
    19 Aug  5290 − 5208 =  82 ; stated  81  ⇒ +1  (explicit: Tshopo harmonisation, 14 → 15, one retrospective case)
    20 Aug  5375 − 5290 =  85 ; stated  85  ⇒  0
    21 Aug  5458 − 5375 =  83 ; stated  83  ⇒  0
    22 Aug  5514 − 5458 =  56 ; stated  55  ⇒ +1  (explicit: one Haut-Uélé case added after data correction)
    -------------------------------------------------------------------------------
    Σ stated 491 ; Σ cumulative 493 ; net retrospective +2  (0.41% of 493)

Deaths, day by day (stated = community + treatment-centre):

    17 Aug  2420 − 2378 = 42 ; stated 42 (29 community + 13 CTE)  ⇒ 0
    18 Aug  2476 − 2420 = 56 ; stated 56 (35 community + 21 CTE)  ⇒ 0
    19 Aug  2516 − 2476 = 40 ; stated 40 (23 community + 17 CTE)  ⇒ 0
    20 Aug  2557 − 2516 = 41 ; stated 41 (18 community + 23 CTE)  ⇒ 0
    21 Aug  2606 − 2557 = 49 ; stated 49 (27 community + 22 CTE)  ⇒ 0
    22 Aug  2642 − 2606 = 36 ; stated 36 (23 community + 13 CTE)  ⇒ 0
    -------------------------------------------------------------------------------
    Σ stated 264 = Σ cumulative 264 ; net retrospective 0 (0.00%)

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → w/e 2 Aug **−4** → w/e 9 Aug **0**
→ w/e 16 Aug **+1** → w/e 23 Aug **+2**. Five weeks with no case-side dump; both of this week's additions are
individually named and total two cases. The reading of the last four rounds is confirmed a fourth time: **the case
aggregation backlog was discharged in the 22 July integration of the harmonised Ituri and North Kivu databases and has
not visibly rebuilt.** Death-side: the national cumulative now tracks stated deaths *exactly* (0 net, against +3 in
week 33 and +15 on 8 August alone in week 32), so the national **notification** of deaths has stopped dribbling.

**But the death *attribution* backlog is exploding** (`context_summary.json` lines 3987 and 12277). Ituri
treatment-centre deaths still *"to be allocated"* by health zone:

    12 Aug  84 → 13 Aug  98 → 15 Aug 130 → 19 Aug 187 → 20 Aug 206 → 21 Aug 223 → 22 Aug 233

    15 → 22 Aug : +103 over 7 days = 14.7 / day
    19 → 22 Aug :  +46 over 3 days = 15.3 / day
    Ituri holds 79.0% of cumulative confirmed deaths (WHO 14, 16 Aug), so the cohort's ≈44.0 national deaths/day
    imply ≈ 0.790 × 44.0 = 34.8 Ituri deaths/day ⇒ backlog accrual = 15.3 / 34.8 = 44% of Ituri's daily deaths

Important qualification, unchanged: these deaths **are already in the national cumulative** — what is pending is their
*health-zone attribution*. So they do not inflate horizon-0 truncation of the national death count; they are direct
in-repo evidence that the **attribution** leg for deaths keeps lengthening, which is why the death CDF carries a
heavier far tail than the case CDF (§4.4).

**What else is visibly pending at the anchor** (feeding `+1`/`+2` rather than the far tail): on **22 August** *"eight
health zones did not transmit their contact-follow-up data and the province's contacts to follow fell from 13 629 to
6 940"* in Ituri, taking the national denominator from 23 492 to 17 127 — a one-day, purely reporting-driven **−49.1%**
in the epicentre's contact base and **−27.1%** nationally, at the anchor itself. Point-of-entry reporting completeness
on 22 August fell to **45%** in Haut-Uélé (5 of 11), **42.1%** in Bas-Uélé (8 of 19), **55.5%** in South Kivu and
**77.3%** in Tshopo, with only 36.0% of strategic points functional nationally (line 5095). Against that, no INSP
report of the cohort week has been superseded (`outdated_INSP_reports.csv`), so nothing published inside the week has
been silently rewritten.

### 3.3 Confounders: throughput still improving but only marginally; verification and post-mortem swabbing worse

*Laboratory throughput and positivity* (`context_summary.json` line 6925, plus WHO 14 for 16 Aug):

| day | national samples analysed | confirmations | positivity | provincial positivity |
|---|---|---|---|---|
| 16 Aug | 404 | 76 | **18.8%** | Ituri 25.4, NK 7.6, HU 12.5, Tshopo 25.0 |
| 17 Aug | ≥ 479 (Ituri 287 + NK 192) + HU | 84 | ≈ 17.5% | Ituri 18.1, NK 13.5 |
| 18 Aug | 425 (307 + 101 + 15 + 2) | 103 | **24.2%** | Ituri 26.7, NK 11.9, **HU 53.3**, **Bas-Uélé 50.0** |
| 19 Aug | 422 (265 + 127 + 30) | 81 | **19.2%** | Ituri 21.1, NK 15.0, HU 23.3 |
| 20 Aug | 477 (344 + 117 + 16) | 85 | **17.8%** | Ituri 18.3, NK 14.5, **HU 31.2** |

    mean volume,   fully enumerated days 18–20 Aug = (425 + 422 + 477) / 3 = 1 324 / 3 = 441.3
    mean positivity, same days                     = (103 + 81 + 85) / 1 324 = 269 / 1 324 = 20.32%
    week-33 comparator (8–11 Aug)                  = mean volume 424.25, mean positivity 21.6%
    ⇒ volume +4.0% ; positivity −1.3 points

Compare the prior round's step of **+30% volume / −5.7 points positivity**. The improvement continues but has
**decelerated sharply**: this is no longer a strong detection-improvement signal, it is a plateau. And the provincial
split is the opposite of reassuring: Haut-Uélé returns **53.3% positivity on 15 samples** (18 Aug) and **31.2% on 16**
(20 Aug), Bas-Uélé **50.0% on 2** — the newest foci are testing only the tip of their pool. WHO adds for 16 August
that *"operational gaps persisted in specimen transport, the timely return of results, laboratory reporting and data
integration"*.

*Alert verification deteriorated; investigation of what is validated held up* (lines 6321 and 4631):

| day | alerts recorded | verified | % | validated as suspect | % | investigated | % | transferred |
|---|---|---|---|---|---|---|---|---|
| 17 Aug | 1 654 | 1 239 | **74.9** | 394 | 31.8 | 291 | **73.9** | 105 |
| 18 Aug | 1 840 | 1 636 | 88.9 | 389 | 23.8 | 388 | 99.7 | 237 |
| 19 Aug | 1 904 | 1 752 | 92.0 | 366 | 23.8 | 327 | 89.3 | 185 |
| 20 Aug | 1 588 | 1 340 | 84.4 | 301 | 22.5 | 239 | 79.4 | 188 |
| 21 Aug | 1 656 | 1 488 | 89.9 | 345 | 23.2 | 345 | 100.0 | 191 |
| 22 Aug | 1 164 | 1 109 | 95.3 | 212 | 19.1 | 198 | 93.4 | 123 |

    mean verification   = 525.4 / 6 = 87.57%   (week 33, 12–16 Aug: 459.7 / 5 = 91.94%)  ⇒ −4.4 points
    mean investigation  = 535.7 / 6 = 89.28%   (week 33: 444.4 / 5 = 88.88%)             ⇒ +0.4 points
    mean validated-suspect inflow = 2 007 / 6 = 334.5 / day  (week 33: 342.6)

INSP calls 17 August's 73.9% *"the weakest investigation performance of the period"*, with 726 of the day's alerts in
Ituri alone.

*Contact follow-up flat, but the periphery is not covered* (line 4631): 84.1% (17 Aug), 84.0 (18), 82.9 (19),
**85.5** (20, reaching the threshold), 84.4 (21), 83.4 (22) — mean **84.05%** against week 33's 83.5% and INSP's
95% target. Provincial weak links across the week: **Bas-Uélé 18.6 / 18.7 / 59.5 / 59.5 / 51.3 / 53.4%** and
**Haut-Uélé 64.3 / 59.1 / 56.6 / 61.6 / 65.2 / 77.9%**, INSP attributing this to *"an insufficiency of response
teams"* and *"community resistance in places"*.

*Ring opening stayed near-collapse* (line 952): Ituri opened **7 of 152 expected rings (4.6%)** on 17 August — INSP
citing the decontamination workers' strike, insufficient teams, insecurity and *"addresses that could not be found"* —
then 19 of 74 (25.7%) on 18 August and 17 of 52 (32.7%) on 20 August; mean over the reported days **21.0%** against
week 33's 18.0% (23/115, 21/171, 21/97). A weak-but-marginally-better base.

*Post-mortem ascertainment deteriorated — the single worst signal of the week.* On 20 August Ituri swabbed
**45 of the 82 death alerts (54.9%) with 15 swab failures** (line 952), against burial/swab coverage of death alerts
of **80.5% / 89.4% / 76.1% / 92.1%** on 8–11 August. At the points of entry, 1 of 2 intercepted bodies was swabbed on
18 August (50%), 1 of 1 on each of 21 and 22 August (line 5095).

Net: **the lab and alert-investigation legs are roughly where they were; alert verification, post-mortem swabbing and
the geographic footprint are worse.** WHO's 16 August 21-day comparison quantifies the redistribution: Ituri
**−4.8% cases / −12.6% deaths**, North Kivu **+72.4% / +82.1%**, Haut-Uélé **+156.4% / +100.0%**, with health-zone
increases at Wamba (+281.8%), Fataki (+246.7%), Beni (+226.7%) and Isiro (+150.0%) — transmission is migrating from
the province with the shortest legs to the provinces with the longest.

### 3.4 Laboratory / isolation leg by Little's law

Suspect-only stock from the case-management block (line 11033), using suspect shares measured in the same block —
Ituri **0.60** (measured 312/548 = 56.9% on 15 Aug, 342/577 = 59.3% on 16 Aug, **298/470 = 63.4% on 17 Aug**), North
Kivu **0.82** (134/165 = 81.2%, 142/170 = 83.5%, 138/170 = 81.2% on 14–16 Aug), Haut-Uélé **0.32**
(**17/53 measured on 19 Aug**), Tshopo 0.60, South Kivu 1.00 (all its patients are suspected cases):

    17 Aug : Ituri 298 (measured) + NK 181×.82=148.4 + HU 49×.32=15.7 + Tshopo ≈3 + SK ≈20   = 485.1
    18 Aug : Ituri 447×.60=268.2 + NK 205×.82=168.1 + HU 53×.32=17.0 + Tshopo 3 + SK ≈20     = 476.3
    19 Aug : Ituri 551×.60=330.6 + NK 196×.82=160.7 + HU 17 (measured) + Tshopo 3 + SK 25    = 536.3
    20 Aug : Ituri 536×.60=321.6 + NK 169×.82=138.6 + HU ≈19.5 + Tshopo 3.6 + BU 1 + SK 25   = 509.3
    21 Aug : Ituri 521×.60=312.6 + NK 176×.82=144.3 + HU 69×.32=22.1 + Tshopo 3 + SK 27      = 509.0
    22 Aug : Ituri 528×.60=316.8 + NK 167×.82=136.9 + HU 72×.32=23.0 + Tshopo 2.4 + SK 29    = 508.1
    mean stock = 3 024.1 / 6 = 504.02      (excluding South Kivu: 479.69)

    mean daily inflow (validated suspects, §3.3) = 334.5

    mean residence = 504.02 / 334.5 = 1.507 d   (excluding South Kivu: 479.69 / 334.5 = 1.434 d)
    ⇒ take **1.47 d**          (prior rounds 1.45 d → 1.34 d → 1.24 d → **1.47 d**)

**The lab/isolation leg has lengthened for the first time in three weeks**, by ≈0.23 d. Both inputs moved the wrong
way: the validated-suspect inflow fell (342.6 → 334.5) while the suspect stock rose (448 → 504), driven partly by the
epicentre (Ituri's suspect share rose 56.9% → 63.4% across 15–17 Aug) and partly by real geographic widening —
South Kivu, with **66+ days and no confirmed case**, now holds 25–29 suspects in isolation, and Bas-Uélé's Limba
transit centre entered the table on 20 August. The exclusion-of-South-Kivu variant (1.43 d) is carried as the lower
bound because South Kivu analyses 94% of its samples within a day of collection, so its stock is prolonged clinical
isolation rather than lab backlog.

### 3.5 Right-truncation flags, explicit

- INSP's standing footnote — *"the fluctuations of an epidemic curve showing sustained transmission … must be
  interpreted with caution because of **notification delays and the progressive consolidation of the data**"* — is
  quoted for every report through 4 August in `context_summary.json` line 3987, together with the companion statement
  that *"the most recent period of the curve is explicitly flagged as potentially incomplete"* (data of 3 August).
- WHO sitrep 12 (2 Aug) *"again shades the most recent epidemiological week of its curve as incomplete because of
  reporting delays"* (line 3987). Report 14 (16 Aug) is not recorded as re-issuing the shading in the repo, but the
  mechanism is unchanged and WHO restates the underlying causes (*"operational gaps … in the timely return of
  results, laboratory reporting and data integration"*, line 6925).
- Onset-date completeness of the curve, the two published readings: **2 567 / 3 360 = 76.4%** at 27 July (line 12277)
  and **3 066 / 3 874 = 79.1%** at 3 August (line 3987). No newer figure, so roughly **one confirmed case in five
  still never acquires an onset date**. The mortality pyramid stood at **864 of the confirmed deaths (58.1% of the
  1 487 at 27 July)**, the last published figure — the structural reason death *attribution* drags after death
  *confirmation*.
- WHO, 14 June and unretracted (line 16642): case identification in newly reporting health zones *"may reflect
  previously undetected transmission rather than recent introduction … transmission had likely been occurring in some
  of these areas for several weeks before the first cases were confirmed"*. Two more health zones became affected
  inside the cohort week (Viadana 18 Aug, Mutwanga 21 Aug), both in the weakest-reporting provinces.
- Late presentation persists at the anchor: 7 of Ituri's 127 new admissions arrived at an advanced stage of disease on
  16 August, and 7 of 116 on 15 August (line 19721).

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the cohort week = 264 / 493 = 0.5355   (w/e 16 Aug 367/640 = 0.5734 ; w/e 9 Aug 0.525)
    incremental CFR therefore FELL, 57.3% → 53.6%, while the cumulative CFR rose 47.4% → 47.9%
    (2 642 / 5 514 = 47.91% ✓ ; 2 378 / 5 021 = 47.36% ✓)

Community-death share of confirmed deaths, national, 17–22 August (line 19721 + §2c):

    community : 29 + 35 + 23 + 18 + 27 + 23 = 155
    total     : 42 + 56 + 40 + 41 + 49 + 36 = 264
    share     : 155 / 264 = 0.5871  ⇒ take **0.59**   (prior rounds 0.68 → 0.62)

Corroborated by WHO 14 (16 Aug): *"over the previous six weeks an average of about 162 community deaths and 98
treatment-facility deaths were recorded each week, community deaths accounting for approximately 60% of all confirmed
deaths"* — 162 / 260 = 62.3%, consistent with a falling series now at 58.7%.

    community deaths, ascertained post-mortem : 0.5355 × 0.59 = 0.3159
    in-facility / treatment-centre deaths     : 0.5355 × 0.41 = 0.2196
    living confirmed cases                    :                 0.4645   (= 1 − 0.5355)

Legs, all traceable in-repo:

- **onset → death: median 8 days** — WHO, 2 August (line 19721), still the newest such figure: *"recent analyses
  indicate a median interval of eight days from symptom onset to death, with almost half of deaths occurring within
  the first week of illness"*.
- **death → swab ≈ 1.4 d** — up from ≈1.0 d, because only **45 of Ituri's 82 death alerts were swabbed on 20 August
  (54.9%), with 15 swab failures** (line 952), against 76–92% burial/swab coverage on 8–11 August.
- **swab → national report = 1.47 d** (§3.4).
- **contact-derived detection share ≈ 0.20** — Africa CDC's cumulative linkage of 15–20% with *"transmission largely
  occurring outside known contact chains"*, this week's ring opening of 4.6% / 25.7% / 32.7% (mean 21.0%), Bas-Uélé
  contact follow-up of 18.6–59.5% and Haut-Uélé's 56.6–77.9%, set against national follow-up steady at 84.05%. The
  prior round's 0.22 is trimmed to 0.20.

Weighted mean occurrence(onset) → national-report for **cases**:

    0.3159 × 10.87 d  (community death: 8.0 onset→death + 1.4 to swab + 1.47 lab)   = 3.4338
  + 0.2196 ×  8.20 d  (late admission, in-facility confirmation ≈ immediate)         = 1.8007
  + 0.4645 ×  7.70 d  (0.20 × 4.2 contact-derived + 0.80 × 8.575 late presenter)     = 3.5767
  = **8.81 days**       (prior round 8.56 d)

Decomposition of the +0.25 d: longer lab leg +0.23 d weighted ≈ +0.19; longer death→swab leg (+0.4 d × 0.3159)
≈ +0.13; lower contact-derived share ≈ +0.04; offset by a lighter community-death weight in the mix
(0.3452 → 0.3159) ≈ −0.11.

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~59% of them, and near-simultaneous
for the treatment-centre fraction:

    core mean = 0.59 × (1.4 swab + 1.47 lab + 1.0 provincial aggregation) + 0.41 × 1.80
              = 0.59 × 3.87 + 0.41 × 1.80 = 2.2833 + 0.7380 = 3.02 d

That 3.02 d is the mean of the *modal, fast* pathway, not of the whole distribution. The distribution's median is
placed at **≈ 4.3 d** (prior round 4.06 d) and its mean is much larger, because a large minority of deaths reach the
national count days-to-weeks late: 45% of Ituri's death alerts were *not* swabbed on the day (20 Aug), the mortality
pyramid stands at 58.1% against 79.1% for the onset curve, Haut-Uélé's cumulative deaths were raised 30 → 34
retrospectively on 2 Aug, nine North Kivu deaths were *"attached retrospectively"* on 2 Aug, 8 August's cumulative
advanced +44 against 29 stated deaths (+15 late), 174 of 470 deaths in w/e 26 Jul were retrospective, and 45
previously un-notified community deaths surfaced in a *single* Mongbwalu-area record review (line 3329).

*A cross-domain check on how long lab aggregates really take to settle:* Uganda's dashboard has been frozen at
2026-07-28 for four weeks, yet its `total_persons_tested` for that very date now reads **3 525** against **2 482** in
the 2026-07-21 row and in the prior round's read of the same 28 July row — a **+1 043 (+42.0%)** retrospective
revision to a five-week-old point in a *closed* outbreak
(`data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `…_metadata.json` `latest_total_persons_tested`).
Testing aggregates demonstrably backfill for a month or more even where transmission has stopped.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that are
*ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness of the
cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, carried explicitly.** Because the anchor (Sat 22 Aug) is one day short of the cohort
week-end (Sun 23 Aug), "this week's report" is ambiguous. Convention **A** uses the data actually in hand (cut-offs
22 Aug, then +7 d: 29 Aug, 5, 12, 19 Sep); convention **B** uses the report that will carry the full cohort week
(cut-offs 23, 30 Aug, 6, 13, 20 Sep). Days available:

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 17 Aug | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 18 Aug | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 19 Aug | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 20 Aug | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 21 Aug | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 22 Aug | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 23 Aug | −1 → 0 | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

The published numbers are the linear blend **0.6 A + 0.4 B**, weighted towards the information actually held (the same
device and weighting as the 2026-08-18, 2026-08-11 and 2026-07-28 rounds). Blending is linear, so every coherence
identity survives it. A day with negative time available contributes **0**, not `F(0)`.

**Within-week occurrence weights — uniform this round.** The two growth signals point opposite ways: the week-on-week
notification ratio is 0.8988 (cases) / 0.8392 (deaths) — decelerating — while WHO's 21-day comparison to 16 August
gives +7.4% cases / +2.7% deaths — marginally growing. Uniform weights are exactly the compromise, and unlike the
prior round's `1.02^i` they do not import a growth assumption the data no longer support:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

**`π`.** `π_cases = 0.71`, `π_deaths = 0.82` — both **down one point** from the prior round's 0.72 / 0.83, the first
downward revision in four rounds. Against:

- alert **verification** fell from a 91.94% mean to **87.57%**, with 74.9% on 17 August and that day's validated-suspect
  investigation at 73.9%, *"the weakest investigation performance of the period"*;
- the testing improvement flattened — **+4.0% volume, −1.3 points positivity** against **+30% / −5.7 points** a week
  earlier;
- **post-mortem swabbing collapsed**: 45 of 82 Ituri death alerts swabbed (54.9%) on 20 August with 15 swab failures,
  against 76–92% on 8–11 August — this is the specific reason `π_deaths` falls;
- ring opening bottomed at **4.6%** (17 Aug), mean 21.0%;
- the reported CFR crept on every single day: 47.0% (15 Aug) → 47.4 → 47.4 → 47.5 → 47.6 → 47.6 → 47.7 → **47.9%**
  (22 Aug);
- transmission **redistributed into the weakest-surveillance provinces** (WHO 14: Ituri −4.8% cases, North Kivu
  +72.4%, Haut-Uélé +156.4% over 21 days), where positivity runs 23–53% on 15–30 samples/day and contact follow-up
  18.6–77.9%;
- Ituri's own contact base halved on 22 August because eight health zones did not transmit.

For: national contact follow-up held at 84.05% and touched the 85% threshold on 20 August; validated-suspect
investigation held at 89.28%; two more previously silent health zones (Viadana, Mutwanga) entered the count.

Implied true CFR = 47.9% × 0.71 / 0.82 = **41.5%** (prior round 47.0% × 0.72/0.83 = 40.8%). The 0.7-point rise is read
as continued death-side lag catch-up now essentially complete: the *incremental* CFR fell from 57.3% to 53.6% and the
death cumulative matched stated deaths exactly (§3.2), while deaths decelerated faster than cases week-on-week
(0.8392 vs 0.8988). INSP's own reading — high lethality *"compatible with late detection of cases and
under-notification of less severe forms"* — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.81 d:**
F(0)=.011 F(1)=.031 F(2)=.066 F(3)=.121 F(4)=.177 F(5)=.235 F(6)=.300 F(7)=.372 F(8)=.4465 F(9)=.5125 F(10)=.572
F(11)=.624 F(12)=.669 F(13)=.707 F(14)=.741 F(15)=.770 F(16)=.796 F(17)=.818 F(18)=.838 F(19)=.855 F(20)=.870
F(21)=.883 F(22)=.895 F(23)=.905 F(24)=.914 F(25)=.922 F(26)=.929 F(27)=.936 F(28)=.942 F(29)=.947 F(30)=.952
F(31)=.956 F(32)=.960 F(33)=.963 F(34)=.966.
(Median: 8 + (.500 − .4465)/(.5125 − .4465) = 8 + .0535/.0660 = **8.811 d** ✓; unimodal density with mode at d = 8.)

**Death CDF (DRC), median 4.30 d, heavier far tail:**
F(0)=.042 F(1)=.136 F(2)=.256 F(3)=.374 F(4)=.4796 F(5)=.5476 F(6)=.604 F(7)=.650 F(8)=.688 F(9)=.720 F(10)=.748
F(11)=.772 F(12)=.793 F(13)=.811 F(14)=.827 F(15)=.841 F(16)=.854 F(17)=.866 F(18)=.876 F(19)=.885 F(20)=.893
F(21)=.900 F(22)=.907 F(23)=.913 F(24)=.919 F(25)=.924 F(26)=.929 F(27)=.933 F(28)=.937 F(29)=.941 F(30)=.945
F(31)=.948 F(32)=.951 F(33)=.954 F(34)=.957.
(Median: 4 + (.500 − .4796)/(.5476 − .4796) = 4 + .0204/.0680 = **4.300 d** ✓; F(34) = .957 against .966 for cases —
the deliberately heavier far tail.)

### 4.2 Worked arithmetic — DRC cases

With uniform weights the weighted sum is just the arithmetic mean of the seven `F` values.

Convention A, horizon 0 (`F` at 5, 4, 3, 2, 1, 0, − = .235, .177, .121, .066, .031, .011, 0):

    Σ F = .235 + .177 + .121 + .066 + .031 + .011 + 0 = 0.641   ⇒ Σ_A0 = 0.641 / 7 = 0.091571

Convention B, horizon 0 (`F` at 6, 5, 4, 3, 2, 1, 0 = .300, .235, .177, .121, .066, .031, .011):

    Σ F = 0.941   ⇒ Σ_B0 = 0.941 / 7 = 0.134429

Remaining weighted sums (same method):

    A +1 (d = 12…6)  : .669+.624+.572+.5125+.4465+.372+.300 = 3.496 ⇒ 0.499429
    B +1 (d = 13…7)  : .707+.669+.624+.572+.5125+.4465+.372 = 3.903 ⇒ 0.557571
    A +2 (d = 19…13) : .855+.838+.818+.796+.770+.741+.707   = 5.525 ⇒ 0.789286
    B +2 (d = 20…14) : .870+.855+.838+.818+.796+.770+.741   = 5.688 ⇒ 0.812571
    A +3 (d = 26…20) : .929+.922+.914+.905+.895+.883+.870   = 6.318 ⇒ 0.902571
    B +3 (d = 27…21) : .936+.929+.922+.914+.905+.895+.883   = 6.384 ⇒ 0.912000
    A +4 (d = 33…27) : .963+.960+.956+.952+.947+.942+.936   = 6.656 ⇒ 0.950857
    B +4 (d = 34…28) : .966+.963+.960+.956+.952+.947+.942   = 6.686 ⇒ 0.955143

Blend 0.6 A + 0.4 B, then × π = 0.71:

    h=0 : 0.6(0.091571) + 0.4(0.134429) = 0.108714  × .71 = 0.077187  ⇒ unreported = **0.923**
    +1  : 0.6(0.499429) + 0.4(0.557571) = 0.522686  × .71 = 0.371107
    +2  : 0.6(0.789286) + 0.4(0.812571) = 0.798600  × .71 = 0.567006
    +3  : 0.6(0.902571) + 0.4(0.912000) = 0.906343  × .71 = 0.643503
    +4  : 0.6(0.950857) + 0.4(0.955143) = 0.952571  × .71 = 0.676326

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.371107 − 0.077187 = 0.293920 → **0.294**
    +2 : 0.567006 − 0.371107 = 0.195899 → **0.196**
    +3 : 0.643503 − 0.567006 = 0.076497 → **0.076**
    +4 : 0.676326 − 0.643503 = 0.032823 → **0.033**
    Σ late = 0.599 ; residual at +4 = 0.923 − 0.599 = **0.324**
    (model value 1 − 0.676326 = 0.3237; the 0.0003 gap is rounding, and the CSV carries the internally coherent chain)

Of the 0.324: `1 − π = 0.290` is the permanent component and ≈0.034 is still in the pipeline beyond four weeks.

*Bracket, for transparency:* convention A alone gives horizon-0 unreported 1 − 0.71(0.091571) = **0.935**; convention B
alone gives 1 − 0.71(0.134429) = **0.905**. The 50% and 90% intervals span and exceed that 0.905–0.935 bracket.

### 4.3 Worked arithmetic — DRC deaths

    Σ_A0 = 1.8352 / 7 = 0.262171   (F at 5,4,3,2,1,0,− = .5476 .4796 .374 .256 .136 .042 0)
    Σ_B0 = 2.4392 / 7 = 0.348457   (F at 6…0 = .604 .5476 .4796 .374 .256 .136 .042)
    Σ_A1 = 4.975  / 7 = 0.710714   Σ_B1 = 5.182 / 7 = 0.740286
    Σ_A2 = 5.960  / 7 = 0.851429   Σ_B2 = 6.042 / 7 = 0.863143
    Σ_A3 = 6.385  / 7 = 0.912143   Σ_B3 = 6.425 / 7 = 0.917857
    Σ_A4 = 6.609  / 7 = 0.944143   Σ_B4 = 6.633 / 7 = 0.947571

Blend 0.6 A + 0.4 B, × π = 0.82:

    h=0 : 0.296685 × .82 = 0.243282  ⇒ unreported = **0.757**
    +1  : 0.722543 × .82 = 0.592485
    +2  : 0.856115 × .82 = 0.702014
    +3  : 0.914429 × .82 = 0.749832
    +4  : 0.945514 × .82 = 0.775322

    late : +1 0.592485 − 0.243282 = 0.349203 → **0.349**
           +2 0.702014 − 0.592485 = 0.109529 → **0.110**
           +3 0.749832 − 0.702014 = 0.047818 → **0.048**
           +4 0.775322 − 0.749832 = 0.025490 → **0.025**
    Σ late = 0.532 ; residual at +4 = 0.757 − 0.532 = **0.225**
    (model value 1 − 0.775322 = 0.2247; rounding, CSV carries the coherent chain)

Of the 0.225: 0.180 permanent (`1 − π`) + ≈0.045 slow pipeline.
*Bracket:* convention A alone 1 − 0.82(0.262171) = **0.785**; convention B alone 1 − 0.82(0.348457) = **0.714**.

### 4.4 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.757) than for cases (0.923) because for ~59% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.47-day lab leg) and for the other ~41% the death
occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom onset,
~8.8 days before it reaches the national count. But *relative to what is still missing*, death attribution drags
longer: once the permanent floor is removed, 0.045 of the 0.225 death residual (20%) is live pipeline against 0.034 of
the 0.324 case residual (10%); the death CDF only reaches 0.957 at 34 days against 0.966 for cases. That asymmetry is
what the in-repo measurements show — the Ituri treatment-centre deaths awaiting health-zone allocation grew
**84 → 98 → 130 → 187 → 206 → 223 → 233** across 12–22 August (+103 in the cohort week alone, ≈44% of Ituri's daily
confirmed deaths), only 45 of 82 death alerts were swabbed on 20 August, the mortality pyramid is 58.1% complete
against 79.1% for the onset curve, and 45 previously un-notified community deaths surfaced in a single Mongbwalu-area
record review.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.077, 0.294, 0.196, 0.076, 0.033, ≈0.034 beyond)`, with `1 − Σq = 0.290`
never reported. The fraction of a reporting week's notifications that belongs to that week's own cohort is
`q_0 / Σ_k q_k g^{−k}`, and `N_t = Report_t / Σ_k q_k g^{−k}`, where `g` is the weekly growth of the true series. This
round the two available `g` estimates straddle 1 and the deconvolution is correspondingly unstable:

    g = 0.8988 (week-on-week notification ratio, §3.1):
        Σ q_k g^−k = 0.077 + 0.294(1.11259) + 0.196(1.23786) + 0.076(1.37725) + 0.033(1.53232) + 0.034(1.70485)
                   = 0.077 + 0.32710 + 0.24262 + 0.10467 + 0.05057 + 0.05797 = 0.85993
        ⇒ N_cases ≈ 575 / 0.860 = 669

    g = 1.0241 (WHO 14's +7.4% over 21 days ⇒ 1.074^(1/3)); use 1.02:
        Σ q_k g^−k = 0.077 + 0.294(0.98039) + 0.196(0.96117) + 0.076(0.94232) + 0.033(0.92385) + 0.034(0.90573)
                   = 0.077 + 0.28824 + 0.18839 + 0.07162 + 0.03049 + 0.03080 = 0.68652
        ⇒ N_cases ≈ 575 / 0.687 = 837

    ⇒ central **N_cases(17–23 Aug) ≈ 750**, plausible range **530–840** (g = 0.80 gives 531)

Forward check on the g = 1.02 solution: with N = 837 and N_{t−k} = 837/1.02^k,
`0.077(837) + 0.294(820) + 0.196(804) + 0.076(788) + 0.033(773) + 0.034(757) = 574` ≈ the projected 575 ✓.

| DRC cases | fraction | ≈ count (N ≈ 750) |
|---|---|---|
| in this week's report | 0.077 | ~58 |
| late at +1 (w/e 30 Aug) | 0.294 | ~221 |
| late at +2 (w/e 6 Sep) | 0.196 | ~147 |
| late at +3 (w/e 13 Sep) | 0.076 | ~57 |
| late at +4 (w/e 20 Sep) | 0.033 | ~25 |
| **still missing after +4** | **0.324** | **~243** (~218 permanent + ~25 pipeline) |

**Deaths.** `q = (0.243, 0.349, 0.110, 0.048, 0.025, ≈0.045 beyond)`, `π = 0.82`.
With `g = 1.0089` (WHO's +2.7% over 21 days): `Σ q_k g^−k = 0.81091` ⇒ `N ≈ 308/0.811 = 380`.
With `g = 0.8392` (week-on-week): `Σ q_k g^−k = 1.05480` ⇒ `N ≈ 308/1.055 = 292`.
Cross-check via the ascertainment-corrected CFR: 41.5% applied to a cohort roughly one week earlier
(week 33, N ≈ 640/0.687 ≈ 932) gives ~387. Take **N_deaths ≈ 350 (range 290–390)**. Then on-time ~85; late +1 ~122,
+2 ~39, +3 ~17, +4 ~9 (~187 late in total); still missing after +4 ~79 (~63 permanent + ~16 pipeline).

**Note against the prior round.** Last week's file implied N_cases(10–16 Aug) ≈ 1 100 and N_deaths ≈ 450 using
`g = 1.1365 / 1.2050`. Re-solved with this week's flatter `g`, week 33 would imply ≈ 930 cases. The apparent drop from
≈1 100 to ≈750 is **mostly the sign flip in `g`**, not a claim about incidence: the deconvolution divides by
`Σ q_k g^{−k}`, which moves from 0.59 to 0.86 when `g` moves from 1.14 to 0.90. None of these count columns is a
forecast, and this round they should be read only as an order of magnitude.

---

## 6. Main uncertainties

1. **The one-day anchor shortfall is a repo artefact, not an epidemiological fact.** Sunday 23 August (SitRep N°101,
   publishing 24 Aug) is simply not in the repo. If it had been captured, horizon-0 unreported for cases would be
   ≈0.905 rather than 0.923 (deaths ≈0.714 rather than 0.757). The whole 0.905–0.935 (cases) / 0.714–0.785 (deaths)
   convention bracket sits inside the published 90% intervals, and the *late* fractions are far less sensitive to it
   than the headline.
2. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). If the cohort were defined by *notification/detection*
   date — what INSP actually tabulates day to day — horizon-0 truncation would collapse to the aggregation leg plus the
   one unobserved day (≈0.16–0.22 for both metrics). WHO 14's "last 7 days" discrepancy (§3.1) brackets the leakage
   between the two conventions at up to 11.9% of cases and 14.4% of deaths *if* read as reallocation rather than as a
   window-labelling artefact. The lower 90% tails are deliberately stretched towards the notification-date reading
   (cases lo90 0.832, deaths lo90 0.622) but not all the way, because the published quantity is defined on occurrence.
3. **Harmonisation is lumpy and this is now the fifth quiet week in a row for cases.** 22 July released 272 cases and
   174 deaths at once; then −4 (w/e 2 Aug), 0 (w/e 9 Aug), +1 (w/e 16 Aug), +2 (w/e 23 Aug). Either the case
   aggregation backlog really was discharged (the reading adopted) or a new one is accruing silently behind Bas-Uélé's
   18.6–59.5% contact follow-up, Haut-Uélé's 56.6–77.9%, the eight Ituri health zones that failed to transmit on
   22 August and the 42–45% point-of-entry reporting completeness in Bas-Uélé and Haut-Uélé. Hence the wide `+1`/`+2`
   case intervals (`+1` 90% CI 0.166–0.432).
4. **Sunday 23 August is unobserved and Sundays are not reliably low.** The projection of 493 → ~575 cases and
   264 → ~308 deaths assumes the 17–22 Aug daily rate holds. Sundays seen so far cut both ways — 16 Aug produced 76
   cases (below that week's mean of 91.4) while 9 Aug produced 87 (above 82.7) — so the sign of the error is unknown.
   Note also that 22 August's 55 cases is itself the lowest day of the week and may be partly that day's own
   truncation, which would make ~575 an under-projection.
5. **`π` is inferred from testing/verification arithmetic, not from a capture–recapture study.** 0.71 / 0.82 rest on
   the plateauing volume-up/positivity-down signal, the verification decline, the post-mortem-swab collapse, the CFR
   creep to 47.9% and the geographic redistribution into the weakest provinces. They set most of the `+4` residual
   (0.290 of 0.324 for cases, 0.180 of 0.225 for deaths). **The `+4` residual is the bridge to the separately
   estimated permanent undercount and should be reconciled against it, not read as an independent estimate of it.**
   The implied true CFR of 41.5% is very high even for Bundibugyo and is itself a warning that `π_deaths/π_cases` may
   be too close to 1.
6. **Geographic heterogeneity is averaged away and the drift is now against us.** Ituri still holds 83.6% of
   cumulative cases (22 Aug) and 79.0% of cumulative deaths, but WHO's 21-day comparison to 16 August shows Ituri
   *declining* (−4.8% cases, −12.6% deaths) while North Kivu (+72.4%/+82.1%) and Haut-Uélé (+156.4%/+100.0%) surge.
   Ituri and North Kivu have short lab legs; Haut-Uélé (positivity 23–53% on 15–30 samples/day, contact follow-up
   56.6–77.9%, six points of control on strike, 45% point-of-entry completeness on 22 Aug) and Bas-Uélé (contact
   follow-up 18.6–59.5%, 42.1% point-of-entry completeness, 50% positivity on 2 samples) carry a 3–4-week-plus drag.
   A national average understates the tail while this drift continues — this is the main reason `π` fell rather than
   rose despite the testing gain.
7. **Data-quality drift in the repo series is materially worse this run.** Five of the eight cohort-window rows are
   column-shifted (16, 18, 21, 22 Aug plus the carried-forward 12–14 Aug), and **the case cumulative for the anchor
   day 22 August is missing from the CSV altogether** — recovered only from the narrative (5 514). The metadata's
   fallbacks repeat every mislabelling and all carry `downloaded_report: false`. Every figure used above was
   reconciled against the INSP / WHO / Africa CDC narrative (§2c, §2e). Weekly increments taken from cumulative
   differences inherit all of this.
8. **Uganda's exclusion is a status judgement, not a completeness estimate**, and it contradicts the task framing's
   parenthetical "currently DRC and Uganda". With the outbreak formally over since 28 July, the full 42 days elapsed
   (WHO, 2 Aug), zero admissions, zero contacts, a dashboard 28 days stale and zero new cases on every day since
   22 June, no occurrence cohort exists for 17–23 Aug to assess. §7 is ready to be promoted into the CSV the moment a
   re-introduction is confirmed.
9. **The lab-leg reversal (1.24 → 1.47 d) may be partly compositional.** It rests on suspect shares estimated from
   three to four measured days per province and includes South Kivu's 25–29 long-stay suspects in a province with 66+
   days and no confirmed case. Excluding South Kivu gives 1.43 d; the honest range is 1.43–1.51 d, and using 1.24 d
   instead would shorten the case median from 8.81 to ≈8.58 d and cut horizon-0 case truncation by ≈0.004.

---

## 7. Uganda — conditional profile, deliberately NOT in the CSV

Recorded for continuity and for use only if a re-introduction is confirmed. Basis: one measured onset→report gap (the
21 June truck driver — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June ⇒ **6 days**,
`spread_summary.json` line 3241); index case detected only at death (admitted Kampala 11 May, died 15 May, confirmed
15–16 May); four operational laboratories including mobile units at Bwera (Kasese) and Arua City with *"a turnaround
time of under 24 hours"*; 3 525 persons tested for 20 cases (0.57% positivity). Offsetting these: outbreak declared
over, 0 contacts, 0 admissions, dashboard frozen at 2026-07-28 and now *"Updated 28 days ago"*, newest Uganda-bearing
source Africa CDC brief No. 83 (**8 August**) — so nothing at all has been published on Uganda for the cohort week and
the effective reporting gap is 14 days beyond the week-end. First detection of a re-introduction would likely again be
at or after death. `π_cases = 0.84`, `π_deaths = 0.88`, case median 7.4 d, death median 4.5 d, uniform within-week
weights, **seven-day** anchor shortfall:

| metric | h=0 | +1 | +2 | +3 | +4 | still @ +4 |
|---|---|---|---|---|---|---|
| cases (unreported / late) | 0.968 | 0.402 | 0.222 | 0.090 | 0.040 | 0.214 |
| deaths (unreported / late) | 0.914 | 0.487 | 0.154 | 0.063 | 0.032 | 0.178 |

Coherence: cases 0.402 + 0.222 + 0.090 + 0.040 = 0.754; 0.968 − 0.754 = 0.214 ✓.
Deaths 0.487 + 0.154 + 0.063 + 0.032 = 0.736; 0.914 − 0.736 = 0.178 ✓.
Implied late counts: **≈ 0 for both metrics**, because the cohort is ≈ 0.

The one genuinely new Uganda datum this round is the retrospective revision of the frozen 28 July snapshot's
`total_persons_tested` from 2 482 to **3 525** (+42.0%) — used in §3.6 as cross-domain evidence that lab aggregates
backfill over a month or more, not as a Uganda incidence signal.

---

## 8. Self-check

- 18 rows; header matches the specified schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 or 1.000.
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 18 rows.
- Cases: Σ late = 0.294 + 0.196 + 0.076 + 0.033 = 0.599; 0.923 − 0.599 = 0.324 = `still_+4` ✓.
  `still` = 0.629 / 0.433 / 0.357 / 0.324 = 0.923 − cumulative late (0.294 / 0.490 / 0.566 / 0.599) ✓, non-increasing ✓.
- Deaths: Σ late = 0.349 + 0.110 + 0.048 + 0.025 = 0.532; 0.757 − 0.532 = 0.225 = `still_+4` ✓.
  `still` = 0.408 / 0.298 / 0.250 / 0.225 = 0.757 − cumulative late (0.349 / 0.459 / 0.507 / 0.532) ✓, non-increasing ✓.
- Horizon week-endings 2026-08-30 / 09-06 / 09-13 / 09-20 = `current_week_ending` + 7/14/21/28 d ✓.
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/*`, `data/spread-summaries/spread_summary.json`,
  `data/context-summaries/context_summary.json` or `data/npi-summaries/npi_summary.json`, with line references in §1
  and §3. No remembered or externally sourced delay distribution was used.
