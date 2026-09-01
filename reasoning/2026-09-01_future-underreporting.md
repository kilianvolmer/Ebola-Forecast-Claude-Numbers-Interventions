# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak

`forecast_date` **2026-09-01** · `anchor_date` **2026-08-30** · `current_week_ending` **2026-08-30** (epi week 35, Mon 24 Aug → Sun 30 Aug)
Companion CSV: `forecasts/future_underreporting/2026-09-01.csv` (**18 rows = 1 country × 2 metrics × 9 quantities**)

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (deaths) that truly
occurred in **24 → 30 August 2026**, what fraction was **not** in that week's report, and how much of it arrives as
**late reports** in the four following weekly reports. It is **not** a four-week incidence forecast and it is **not**
the permanent-undercount estimate. The `still_unreported_fraction` at `+4` is the bridge: the residual still missing
after four weeks of backfill, which hands over to the separately-estimated permanent undercount. "Unreported this
week" ≠ "never reported".

**Priors.** `reasoning/2026-08-25_future-underreporting.md` (cohort week 34, 17–23 Aug), and behind it the 2026-08-18,
2026-08-11, 2026-08-04 and 2026-07-28 files, are used as priors and explicitly revised below (§7), not copied.

**Headline change this round: the anchor is no longer short.** For the first time in the series, the newest data point
(SitRep N°108, reporting day **30 August**) falls exactly on the cohort week-end (Sunday 30 August). All seven cohort
days are observed. The A/B publication-convention blend used in every prior round is therefore retired for this run
(§4.1), and most of the drop in the headline case number (0.923 → 0.902) is that repo artefact disappearing, not an
epidemiological improvement.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / confirmed deaths / recovered / patients in isolation, 2026-05-14 → **2026-08-30**; rows 2026-08-22 … 2026-08-30 are the cohort-week series used in §3, after the column repairs of §2e |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date = 2026-08-28`, `latest_value` **5945** (cases) / **2862** (deaths) / **1327** (recovered) / **896** (isolation); `insp_fallback` for **2026-08-30** = SitRep **N°108** (`https://insp.cd/sitrep-n108-mvebdb-30-08-2026/`, `report_number 108`, `downloaded_report: false`) carrying only `cases: "39"` and `recovered: "6100"` — both mislabelled (§2e); `insp_gap_fallbacks` for **2026-08-23** (N°101), **2026-08-27** (N°105), **2026-08-29** (N°107) and **2026-08-30** (N°108), each `downloaded_report: false` and each mislabelling at least one column |
| `data/processed/outdated_INSP_reports.csv` | last supersession **2026-07-28T00:26Z** (a 19 May report); **no INSP report of the cohort week has been superseded or republished** — the delay measured below is not a republication artefact |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `…_numerical_values.csv`, `…_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_updated_relative = "Updated 35 days ago"`, cumulative frozen at 20 cases / 2 deaths / 18 recoveries, **0 current admissions, 0 active contacts**; case series ends 2026-07-28 with 0 new cases on every day from 2026-06-22. `total_persons_tested` now stable at **3 525** for the 28 July row (it was revised up from 2 482 last round; no further movement this week) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 763): day-by-day narrative for SitReps **N°101 → N°108** (23 → 30 Aug), WHO weekly external situation report 14 (data as of 16 August 2026) and Africa CDC brief No. 91 (data of 16 Aug); `report_history` lines 699–753 (`date_report 2026-08-31` for `2026-08-30_INSP_report.pdf` — the standing 1-day publication lag holds through the anchor); `last_confirmed_case_date 2026-08-30`, `status "active"`. Provincial records at lines 1526 (Ituri), 4705 (North Kivu), 12837 (Haut-Uélé), 13243 (Tshopo). Uganda country record (lines 3430–3435): `status "ended"`, `last_confirmed_case_date "2026-06-21"` |
| `data/context-summaries/context_summary.json` | line 4097 (revisions / harmonisation / internal inconsistencies, through **30 Aug**, incl. the Ituri death-allocation backlog and the SitRep N°103 internal contradiction), 4821 (alert table + contact follow-up through **30 Aug**), 7210 (laboratory throughput / positivity, newest fully enumerated day **25 Aug**), 11453 (isolation & bed occupancy by province through **30 Aug**), 1022 (Ituri IPC, ring opening and death-alert swabbing through **30 Aug**), 11947 (safe burial / post-mortem swabbing through **30 Aug**), 5365 (points of entry / body swabbing through **30 Aug**), 8660 (isolation refusals through **30 Aug**), 22549 (Haut-Uélé refusals/escapes through 30 Aug), 20557 (community-death share, **WHO median onset→death = 8 days**, late presentation — newest entry 20 Aug), 12732 (curve/pyramid completeness at 27 Jul), 22265 / 23731 (Haut-Uélé and Bas-Uélé case management through 30 Aug) |
| `data/npi-summaries/npi_summary.json` | lines 618, 731 (active case finding + retrospective documentary review of cases and deaths; newest restatement **16 August 2026**) — qualitative only, no new delay quantity |
| `data/pharma-summaries/pharma_summary.json` | screened; no independent delay quantity newer than the context file, nothing used numerically |

**WHO's newest weekly remains report 14, data as of 16 August 2026.** A grep for "situation report 1[5-9]" and for
"data as of 2X August 2026" across `data/` returns **nothing**. So the cohort week 35 has **no WHO weekly at all** and
rests entirely on INSP dailies N°102–N°108 (with N°101 fixing the 23 Aug boundary), cross-checked against the GitHub
series in the metadata. Africa CDC has briefs for the data of **25–28 August**, but `context_summary.json` line 4097
records that they "carry inconsistent report numbers (No. 99, No. 104, No. 101 and No. 102) and cite as their source
the Democratic Republic of the Congo situation reports No. 103, No. 104, No. 104 and No. 106 respectively, so the
provenance of the daily figures they publish cannot be traced reliably" — the aggregator is therefore used only
qualitatively, and INSP is treated as authoritative wherever the two touch.

---

## 2. Frame

**a) Calendar.** 2026-01-01 = Thursday. Day-of-year of 2026-09-01 = (31+28+31+30+31+30+31+31) + 1 = 243 + 1 = 244;
(244 − 1) mod 7 = 243 mod 7 = 243 − 238 = 5; Thursday + 5 = **Tuesday**. Cross-checks: 2026-08-30 → day 242,
241 mod 7 = 3 → **Sunday**; 2026-08-24 → day 236, 235 mod 7 = 4 → **Monday**; 2026-08-23 → day 235, 234 mod 7 = 3 →
**Sunday**. Independently anchored by the Uganda dashboard string `"Tuesday, 28 July 2026"` (day 209, 208 mod 7 = 5 →
Tuesday ✓). ISO week 1 of 2026 begins Mon 2025-12-29; week 35 begins 2025-12-29 + 34×7 = +238 d = **2026-08-24** and
ends **2026-08-30**. So the most recent Mon–Sun reporting week — the cohort — is **week 35, Mon 24 Aug → Sun 30 Aug**,
and `forecast_date` 2026-09-01 is the Tuesday after it.

**b) Anchor — complete for the first time.** The newest data point held is **SitRep N°108 for the reporting day of
30 August 2026**, published 31 Aug (`report_history`: `date_report 2026-08-31` for `2026-08-30_INSP_report.pdf`).
`spread_summary.json` line 763: *"N°108 for the reporting day of 30 August 2026 records 59 new confirmed cases in DRC
(19 community deaths confirmed by swab and 20 intra-CTE deaths), notified in Ituri (44), North Kivu (8), Haut-Uélé (6)
and Bas Uélé (1), with no new confirmation in Tshopo or South Kivu; the national cumulative reaches 6,100 confirmed
cases and 2,950 confirmed deaths (case fatality 48.4%)."* So `anchor_date = 2026-08-30 = current_week_ending`: **all
seven cohort days have had a reporting opportunity**, against six of seven in each of the last four rounds.

**c) Reconstructed daily series for the cohort week** (SitReps N°101–N°108 via `spread_summary.json` line 763,
cross-checked against the CSV and, for 24–26 and 28 Aug, against the GitHub series in the metadata):

| date | SitRep | cum cases | new cases | cum deaths | new deaths | community deaths |
|---|---|---|---|---|---|---|
| Sun 23 Aug | N°101 | 5 584 | 70 (Ituri 48, NK 14, HU 8) | 2 680 ✓CSV | 38 | 16 of 38 (42.1%) |
| Mon 24 Aug | N°102 | 5 656 ✓CSV | 72 (Ituri 61, NK 7, HU 3, BU 1; **Ganga, Bas-Uélé, new HZ**) | 2 715 ✓CSV | 35 | 18 of 35 (51.4%) |
| Tue 25 Aug | N°103 | 5 713 ✓CSV | 57 (Ituri 34, NK 18, HU 5) | **2 744** (CSV says 2 755 — §2e) | 29 | 11 of 29 (37.9%) |
| Wed 26 Aug | N°104 | 5 794 ✓CSV | 81 (Ituri 52, NK 22, HU 5, Tshopo 2; **Biena + Manguredjipa, NK, new HZs**) | 2 786 ✓CSV | 42 | 35 of 42 (83.3%) |
| Thu 27 Aug | N°105 | 5 863 | 69 (Ituri 43, NK 13, HU 11, Tshopo 2) | 2 824 | 38 | 23 of 38 (60.5%) |
| Fri 28 Aug | N°106 | 5 945 ✓CSV | 82 (Ituri 66, NK 12, HU 4) | 2 862 ✓CSV | 38 | 24 of 38 (63.2%) |
| Sat 29 Aug | N°107 | 6 041 | 96 (Ituri 61, NK 28, HU 7) | 2 911 | 49 | 41 of 49 (83.7%) |
| **Sun 30 Aug** | **N°108** | **6 100** | **59** (Ituri 44, NK 8, HU 6, BU 1) | **2 950** | **39** | 19 of 39 (48.7%) |

The GitHub metadata's `latest_date 2026-08-28` with `latest_value` 5945 / 2862 / 1327 / 896 confirms the 28 Aug row
exactly on four columns. Health zones: 57 (23 Aug) → 58 (Ganga, 24 Aug) → **60 of 151 (39.7%)** from 26 Aug, with
246 of 3 104 health areas (7.9%) across six provinces — Ituri 28/36, North Kivu **15/34** (13 a week ago),
Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34, Bas-Uélé **3/11**.

**d) Affected countries — DRC only; Uganda excluded again.**

- **DRC — included, active.** SitRep N°108 (30 Aug): 6 100 confirmed cases, 2 950 confirmed deaths, CFR 48.4%,
  60 of 151 health zones in six provinces. `spread_summary.json` line 760–761: `last_confirmed_case_date "2026-08-30"`,
  `status "active"`.
- **Uganda — EXCLUDED (no active transmission).** `spread_summary.json` lines 3434–3435: `status "ended"`,
  `last_confirmed_case_date "2026-06-21"`. The MoH declared the outbreak over on 28 July; WHO sitrep 12 (2 Aug)
  records the full 42 days elapsed; the MoH dashboard is now **35 days stale**
  (`numerical_data_uganda_metadata.json`: `"dashboard_updated_relative": "Updated 35 days ago"`) with 0 admissions and
  0 active contacts, and `numerical_data_uganda_cases.csv` shows 0 new cases on every day since 22 June. Uganda's true
  cohort for 24–30 Aug is ≈ 0 cases and ≈ 0 deaths, so there is no occurrence cohort whose completeness can be
  assessed; a conditional profile is kept in §7 and deliberately **not** in the CSV. *(Note: the task framing says
  "currently DRC and Uganda"; the repo evidence — WHO and the Uganda MoH — says Uganda ended. Data discipline decides
  it. The exclusion is a status judgement, reversible the moment a re-introduction is confirmed.)*
- **Also excluded:** France (single imported case; WHO report 14 records "no new confirmed … case for 43 consecutive
  days since the imported case was discharged on 4 July 2026", `spread_summary.json` line 12103) and the unnamed
  European country that received a medevaced aid worker on 12 July — imported / medevac-only, no local transmission.

**e) Column repairs and repo defects, re-verified this run.** Four of the nine rows 22–30 Aug are column-shifted, and
one of those is doubly wrong. Every repair is against the INSP narrative of `spread_summary.json` line 763
(authoritative over pipeline labels):

| CSV date | CSV cases / deaths / recovered as written | narrative (SitRep) | repair |
|---|---|---|---|
| 2026-08-22 | 5514 / 2642 / 1200 | N°0100: 5 514 / 2 642 | clean ✓ (repaired since last round) |
| 2026-08-23 | **2680** / *(blank)* / 1215 | N°101: **5 584** / 2 680 | **deaths sit in the *cases* column**; case cumulative 5 584 absent from CSV |
| 2026-08-24 | 5656 / 2715 / 1245 | N°102: 5 656 / 2 715 | clean ✓ |
| 2026-08-25 | 5713 / **2755** / 1269 | N°103: 5 713 / **2 744** | cases ✓; **deaths value contradicted** — see below |
| 2026-08-26 | 5794 / 2786 / 1293 | N°104: 5 794 / 2 786 | clean ✓ |
| 2026-08-27 | **2824** / *(blank)* / 1318 | N°105: **5 863** / 2 824 | **deaths in the *cases* column**; case cumulative absent |
| 2026-08-28 | 5945 / 2862 / 1327 | N°106: 5 945 / 2 862 | clean ✓ (= GitHub `latest_value`) |
| 2026-08-29 | **2911** / *(blank)* / 1366 | N°107: **6 041** / 2 911 | **deaths in the *cases* column**; case cumulative absent |
| 2026-08-30 | **39** / *(blank)* / **6100** | N°108: **6 100** / **2 950** | **the day's 39 deaths (19 community + 20 CTE) sit in the *cases* column and the case cumulative 6 100 in the *recovered* column**; the death cumulative 2 950 is absent from the CSV altogether |

Arithmetic checks that validate each repair against the surrounding monotone cumulative series:
`5 584 + 72 = 5 656` ✓, `6 041 + 59 = 6 100` ✓ (N°108's 59 stated), `2 911 + 39 = 2 950` ✓ (19 + 20 = 39 ✓);
`5 794 + 69 = 5 863` ✓ and `2 786 + 38 = 2 824` ✓; the *deaths* reading of the 08-23/-27/-29 values is forced, because
a case cumulative cannot fall from 5 514 to 2 680 in a monotone series.

**The 25 August deaths value.** The CSV carries 2 755; the narrative carries 2 744. Three independent checks favour
2 744: (i) N°103's own stated daily deaths, 11 community + 18 CTE = 29, and 2 715 + 29 = **2 744** ✓; (ii) the next
day's stated 42 deaths, 2 744 + 42 = **2 786** = N°104's cumulative ✓ (2 755 + 42 = 2 797 ✗); (iii) N°103's stated CFR
of 48.0%, and 2 744 / 5 713 = **48.03%** ✓ (2 755 / 5 713 = 48.22% → would print 48.2%). `context_summary.json`
line 4097 independently flags this report: *"The report on the data of 25 August 2026 is internally inconsistent: its
key messages give a national cumulative total of 5 656 confirmed cases and 2 715 deaths against the 5 713 confirmed
cases and 2 744 deaths carried in the same report's summary and provincial tables, the province of Haut-Uele is marked
'not available' on every indicator of the alert table."* **2 744 is adopted.** Note the 25 Aug row's key-message block
literally repeats the *previous day's* national totals — a one-day publication lag inside a single report, which is
itself a small piece of delay evidence.

Defects carried forward: rows **2026-08-12/-13/-14** still carry the confirmed-death cumulative (2 184 / 2 214 /
2 272) in the *recovered* column with unidentifiable numbers (634 / 749 / 777) in the *deaths* column; **2026-08-21**
still has cases and deaths swapped (2 606 in cases, 5 458 in recovered); **2026-08-16** and **2026-08-18** still lack
deaths; row **2026-08-08** still holds the 7 August data; row **2026-08-06** still holds non-cumulative junk. The
column labels `national_cumulative_suspected_cases`, `national_suspected_cases_under_investigation` and
`national_suspected_cases_in_isolation` remain wrong (the last is *total patients in isolation*, verified again in
§3.4). **All arithmetic below uses the narrative-reconciled series of §2c.**

**f) Horizons.** `+1` **2026-09-06**, `+2` **2026-09-13**, `+3` **2026-09-20**, `+4` **2026-09-27**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 30 Aug + 7 d = 37 − 31 = 6 Sep ✓).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments (cumulative differences at Sunday week-ends)

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-07-19 | 2 423 | 460 | 967 | 248 |
| 2026-07-26 | 3 262 | **839** (272 retrospective) | 1 437 | **470** (174 retrospective) |
| 2026-08-02 | 3 802 | 540 | 1 707 | 270 |
| 2026-08-09 | 4 381 | 579 | 2 011 | 304 |
| 2026-08-16 | 5 021 | 640 | 2 378 | 367 |
| 2026-08-23 | 5 584 | 563 | 2 680 | 302 |
| **2026-08-30 (cohort)** | **6 100** | **516 (full 7 days)** | **2 950** | **270 (full 7 days)** |

Arithmetic: 6 100 − 5 584 = **516** cases and 2 950 − 2 680 = **270** deaths over the seven days 24–30 Aug.

Daily rates and ratios:

    w/e 23 Aug : 563 / 7 = 80.43 cases/day ; 302 / 7 = 43.14 deaths/day
    w/e 30 Aug : 516 / 7 = 73.71 cases/day ; 270 / 7 = 38.57 deaths/day
    week-on-week ratios : 516 / 563 = 0.9165 (cases) ; 270 / 302 = 0.8940 (deaths)
    two-week ratios     : 516 / 640 = 0.8063 (cases) ; 270 / 367 = 0.7357 (deaths)

**Calibration of the prior round.** It projected ≈ 575 cases and ≈ 308 deaths for w/e 23 Aug from the six observed
days; realised 563 and 302 — errors of **−2.1%** and **−1.9%**. The one-day extrapolation device was reliable; it is
not needed this round.

Notifications have now declined for two consecutive weeks (640 → 563 → 516). WHO's newest 21-day comparison
(report 14, data to 16 Aug: cases **+7.4%**, deaths **+2.7%**) points the other way, but is two weeks stale. Both
readings are carried in §4.1 (uniform occurrence weights) and §5 (implied counts, where the two `g` values bracket the
deconvolution).

### 3.2 Measured retrospective (backfill) magnitudes *inside the cohort week* — exactly zero on both metrics

Cases, day by day (stated new vs cumulative difference):

    24 Aug  5656 − 5584 = 72 ; stated 72  ⇒ 0
    25 Aug  5713 − 5656 = 57 ; stated 57  ⇒ 0
    26 Aug  5794 − 5713 = 81 ; stated 81  ⇒ 0
    27 Aug  5863 − 5794 = 69 ; stated 69  ⇒ 0
    28 Aug  5945 − 5863 = 82 ; stated 82  ⇒ 0
    29 Aug  6041 − 5945 = 96 ; stated 96  ⇒ 0
    30 Aug  6100 − 6041 = 59 ; stated 59  ⇒ 0
    ------------------------------------------------------
    Σ stated 516 = Σ cumulative 516 ; net retrospective 0 (0.00%)

Deaths, day by day (stated = community + treatment-centre):

    24 Aug  2715 − 2680 = 35 ; stated 35 (18 + 17) ⇒ 0
    25 Aug  2744 − 2715 = 29 ; stated 29 (11 + 18) ⇒ 0
    26 Aug  2786 − 2744 = 42 ; stated 42 (35 +  7) ⇒ 0
    27 Aug  2824 − 2786 = 38 ; stated 38 (23 + 15) ⇒ 0
    28 Aug  2862 − 2824 = 38 ; stated 38 (24 + 14) ⇒ 0
    29 Aug  2911 − 2862 = 49 ; stated 49 (41 +  8) ⇒ 0
    30 Aug  2950 − 2911 = 39 ; stated 39 (19 + 20) ⇒ 0
    ------------------------------------------------------
    Σ stated 270 = Σ cumulative 270 ; net retrospective 0 (0.00%)

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → w/e 2 Aug **−4** → w/e 9 Aug **0**
→ w/e 16 Aug **+1** → w/e 23 Aug **+2** → w/e 30 Aug **0**. Six weeks with no case-side dump. Death-side: **+15**
(8 Aug, week 32) → **+3** (w33) → **0** (w34) → **0** (w35). A grep of `spread_summary.json` for
"harmonis|retrospectiv|reconciliation|data correction" returns no cohort-week event: the newest such items are the
19 Aug Tshopo harmonisation (14 → 15) and the 22 Aug Haut-Uélé reconciliation case, both in week 34. And
`outdated_INSP_reports.csv` shows no report of the cohort week superseded. The reading of the last five rounds is
confirmed again: **the case aggregation backlog was discharged in the 22 July integration of the harmonised Ituri and
North Kivu databases and has not visibly rebuilt.**

**But the death *attribution* backlog keeps growing** (`context_summary.json` line 4097). Ituri treatment-centre
deaths still *"to be allocated"* by health zone:

    12 Aug 84 → 13 Aug 98 → 15 Aug 130 → 19 Aug 187 → 20 Aug 206 → 21 Aug 223 → 22 Aug 233
         → 25 Aug 280 → 29 Aug 314 → 30 Aug 329

    22 → 30 Aug : +96 over 8 days = 12.0 / day   (week 34: 15.3 / day)
    25 → 30 Aug : +49 over 5 days =  9.8 / day
    Ituri holds 79.0% of cumulative confirmed deaths (WHO 14, 16 Aug), so the cohort's 38.57 national deaths/day
    imply ≈ 0.790 × 38.57 = 30.5 Ituri deaths/day ⇒ accrual = 12.0 / 30.5 = 39% of Ituri's daily deaths
    (week 34: 15.3 / 34.8 = 44%)

Qualification, unchanged: these deaths **are already in the national cumulative** — what is pending is their
*health-zone attribution*. They therefore do not inflate horizon-0 truncation of the national death count; they are
direct in-repo evidence that the **attribution** leg for deaths keeps lengthening, which is why the death CDF carries
a heavier far tail than the case CDF (§4.4). The accrual rate eased slightly (44% → 39%) but the stock grew 41%.

**A measured one-week refill.** Last round's anchor day (22 Aug) saw eight Ituri health zones fail to transmit
contact-follow-up data, cutting the national contacts-to-follow base from 23 492 to **17 127** in a day (−27.1%). The
base then reads **22 015** (23 Aug), **24 106** (24 Aug), 21 959, 26 850, **28 372** (27 Aug), 25 015, 22 463, 24 330
(`context_summary.json` line 4821). The reporting hole refilled — and overshot — within **1 to 5 days**. This is the
single cleanest in-repo measurement of how fast the *pure aggregation / transmission* component of the delay resolves,
and it is what pins most of the mass of the `+1` bar rather than the `+3`/`+4` tail.

### 3.3 Confounders: investigation and ring opening much better; verification and community resistance worse

*Laboratory throughput and positivity* (`context_summary.json` line 7210). Only **one** cohort day is fully
enumerated (25 August, the newest lab datum in the repo):

| day | Ituri | North Kivu | Haut-Uélé | Bas-Uélé | national |
|---|---|---|---|---|---|
| 25 Aug | 231 samples / 34 pos (14.7%) | 178 / 18 (10.1%) | 18 / 5 (27.8%) | 3 / 0 | **430 / 57 = 13.26%** |

    week-34 comparator (18–20 Aug, fully enumerated) : mean volume 441.3 , positivity 20.32%
    week-33 comparator (8–11 Aug)                    : mean volume 424.25, positivity 21.6%
    ⇒ 25 Aug volume −2.6% vs week 34 ; positivity −7.1 points

Because a single day's positivity is confounded by that day's own confirmations (25 Aug was the week's second-lowest
at 57), a week-level cross-check is safer: holding volume at the one measured value of 430/day gives an implied
week-35 positivity of **516 / (7 × 430) = 516 / 3 010 = 17.14%** against week 34's 20.32%, i.e. **≈ −3.2 points at
roughly unchanged volume**. That is a genuine but modest continued detection improvement — much smaller than the
+30% volume / −5.7 points step of two rounds ago, and it rests on one measured volume day. Provincial positivity
remains inverted: Haut-Uélé 27.8% on 18 samples, i.e. the newest foci still test only the tip of their pool.

*Alert verification down again; investigation of validated suspects now perfect* (`context_summary.json` line 4821):

| day | alerts | verified | % | validated | % | investigated | % | transferred |
|---|---|---|---|---|---|---|---|---|
| 24 Aug | 1 800 | 1 663 | 92.4 | 311 | 18.7 | 311 | **100.0** | 175 |
| 25 Aug | 2 371 | 2 174 | 91.7 | 390 | 17.9 | 390 | **100.0** | 204 |
| 26 Aug | 2 026 | 1 678 | 82.8 | 431 | 25.7 | 431 | **100.0** | 200 |
| 27 Aug | 2 033 | 1 755 | 86.3 | 400 | 22.8 | 400 | **100.0** | 213 |
| 28 Aug | 2 025 | 1 639 | 80.9 | 395 | 24.1 | 395 | **100.0** | 248 |
| 29 Aug | 1 830 | 1 416 | **77.4** | 320 | 22.6 | 320 | **100.0** | 181 |
| 30 Aug | 1 628 | 1 541 | 94.7 | 258 | 15.9 | 258 | **100.0** | 133 |

    Σ alerts 13 713 ; Σ verified 11 866 ⇒ mean verification = 11 866 / 13 713 = 86.53%
        (week 34: 87.57% ; week 33: 91.94%)                      ⇒ −1.0 point, third weekly fall
    Σ validated 2 505 ⇒ mean validated-suspect inflow = 2 505 / 7 = 357.86 / day
        (week 34: 334.5 ; week 33: 342.6)                        ⇒ +7.0%
    investigation of validated suspects = 100.0% on all seven days
        (week 34 mean 89.28% ; week 33 88.88%)                   ⇒ +10.7 points
    Σ transferred 1 354 ⇒ 193.4 / day (week 34: 1 029 / 6 = 171.5) ⇒ +12.8%
    five of the six affected provinces transmitted on 25, 26, 29 and 30 August; six on 27 August

*Contact follow-up flat nationally, still broken at the periphery* (line 4821): 80.9% (24 Aug), 84.6 (25), 82.3 (26),
**87.3** (27, above threshold), 84.4 (28), 82.4 (29), **86.3** (30).

    mean = (80.9 + 84.6 + 82.3 + 87.3 + 84.4 + 82.4 + 86.3) / 7 = 588.2 / 7 = 84.03%
    (week 34: 84.05% ; week 33: 83.5%) — flat, below the 85% operational threshold on 4 of 7 days,
    far below INSP's 95% target

Provincial weak links across the week: **Bas-Uélé 56.8 / 48.2 / 56.2 / 60.4 / 62.6 / 63.3%** and
**Haut-Uélé 64.3 / n.a. (no data) / 61.0 / 84.0 / 57.4 / 68.5%**, INSP attributing this to Bas-Uélé and Haut-Uélé and
to *"an insufficiency of the dedicated teams"*.

*Ring opening improved sharply* (line 1022): Ituri opened **18 of 79 identified rings (22.8%)** on 23 August,
**31 of 50 (62.0%)** on 26 August and **18 of 41 (47.0%)** on 30 August.

    mean over reported days = (22.8 + 62.0 + 47.0) / 3 = 131.8 / 3 = 43.93%
    (week 34: 21.0% ; week 33: 18.0%)  ⇒ roughly a doubling

Household decontamination 82.9% (23 Aug), 95.6% (26 Aug), 78.3% (30 Aug). This is the largest favourable move of the
week and is why the contact-derived detection share is raised in §3.6.

*Post-mortem ascertainment: better than the 20 August nadir, still poor, and resistance is rising*
(`context_summary.json` lines 11947 and 1022). Ituri's safe-burial pillar: **83 death alerts on 23 August** (14
carried over), **62 swabbed (74.7%)**, 16 not swabbed, 70 safe burials; **83 death alerts on 30 August**, **48
swabbed (57.8%)** with **nine technical swab failures**, plus **nine bodies that could not be swabbed at all because
of community resistance**, 62 safe burials. Comparator: 45 of 82 (54.9%) on 20 August; 76–92% on 8–11 August.

    cohort-window swab coverage ≈ (74.7 + 57.8) / 2 = 66.25%   (week 34 reading: 54.9%)

*Community resistance and refusals worsened at the anchor* (lines 8660, 22549, 11947, 23094): **20 refusals of
isolation** listed in Ituri on **30 August**; a refusal of safe and dignified burial at Lolwa (28 Aug); a refusal of
sampling by three persons deprived of liberty and three escapes at Isiro (29 Aug); Haut-Uélé had mapped **10 of its 24
health areas as areas of resistance** (30 Aug), with a body snatched from the Pawa treatment centre and intercepted by
police; all Beni morgues had to be secured after the Ngalika morgue was stoned and a body removed (24 Aug).

*Points of entry improved but Ituri's crossings collapsed* (line 5365): national reporting completeness **80.1%**
(109/136) on 24 Aug, **81.9%** (95/116) on 25 Aug, **84.8%** (106/125) on 28 Aug, **80.8%** (101/125) on 29 Aug and
**83.7%** on 30 Aug — a clear gain on week 34's 42–55% in the weakest provinces. But Ituri had **only 1 of its 11
strategic crossings (9.09%) functioning without interruption** on both 28 and 29 August, and of three bodies
intercepted at points of control only one (33.3%) was swabbed on one cohort day, while on another the single body
intercepted at Magambe (Isiro) was *"released by the security before it could be swabbed"* (0%).

*Bed pressure is now the North Kivu story* (line 11453): occupancy 86.4% (24 Aug) → 94.2 → 103.9 → 105.5 → 107.3 →
**128.2% on 30 August (282 patients for 220 beds), the highest recorded**, against Ituri 53.6% (524 for 978). North
Kivu also took two of the week's three new health zones (Biena, Manguredjipa) and lifted its affected-zone count from
13 to 15. Saturation in the province with the second-longest legs is a forward-looking risk to admission, isolation
and hence confirmation timing.

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation by province (line 11453), reconciled against the CSV's
`national_suspected_cases_in_isolation` column:

| day | Ituri | North Kivu | Haut-Uélé | Tshopo | Bas-Uélé | South Kivu | CSV national |
|---|---|---|---|---|---|---|---|
| 24 Aug | 522 | 178 | 81 | 10 | 1 | — | **792** = 522+178+81+10+1 ✓ |
| 25 Aug | 488 | 194 | 79 | 8 | 1 | — | **770** = 488+194+79+8+1 ✓ |
| 26 Aug | 549 | 214 | 68 | 11 | 1 | — | **843** = 549+214+68+11+1 ✓ |
| 27 Aug | 522 | 232 | (≈69) | (≈11) | 1 | 26 | *(blank)* |
| 28 Aug | 552 | 236 | 70 | 11 | 1 | (26) | **896** = 870 + 26 ✓ |
| 29 Aug | 550 | (≈259) | 44 | 10 | 1 | 15 | *(blank)* |
| 30 Aug | 524 | 282 | (≈44) | 7 | 1 | (15) | *(blank)* |

The three exact reconciliations (24, 25, 26 Aug) confirm the CSV column is *total patients in isolation*, not
"suspected cases in isolation" as labelled. Values in brackets are linear interpolations across a day the summary did
not enumerate.

Suspect-only stock, using the suspect shares measured in the same block in mid-August — Ituri **0.60**, North Kivu
**0.82**, Haut-Uélé **0.32**, Tshopo 0.60, South Kivu **1.00** (all its patients are suspects), Bas-Uélé 0.00 (its one
patient is a confirmed case at Ganga):

    24 Aug : 522×.60=313.2 + 178×.82=146.0 + 81×.32=25.9 + 10×.60= 6.0 + SK 26      = 517.1
    25 Aug : 488×.60=292.8 + 194×.82=159.1 + 79×.32=25.3 +  8×.60= 4.8 + SK 26      = 508.0
    26 Aug : 549×.60=329.4 + 214×.82=175.5 + 68×.32=21.8 + 11×.60= 6.6 + SK 26      = 559.3
    27 Aug : 522×.60=313.2 + 232×.82=190.2 + 69×.32=22.1 + 11×.60= 6.6 + SK 26      = 558.1
    28 Aug : 552×.60=331.2 + 236×.82=193.5 + 70×.32=22.4 + 11×.60= 6.6 + SK 26      = 579.7
    29 Aug : 550×.60=330.0 + 259×.82=212.4 + 44×.32=14.1 + 10×.60= 6.0 + SK 15      = 577.5
    30 Aug : 524×.60=314.4 + 282×.82=231.2 + 44×.32=14.1 +  7×.60= 4.2 + SK 15      = 578.9
    mean stock = 3 878.6 / 7 = 554.09      (excluding South Kivu: 3 718.6 / 7 = 531.23)

    mean daily inflow (validated suspects, §3.3) = 357.86

    mean residence = 554.09 / 357.86 = 1.548 d   (excluding South Kivu: 531.23 / 357.86 = 1.484 d)
    ⇒ take **1.52 d**          (prior rounds 1.45 → 1.34 → 1.24 → 1.47 → **1.52**)

**The lab/isolation leg lengthened for a second week**, by ≈0.05 d. The inflow rose (334.5 → 357.9) but the stock rose
faster (504 → 554), driven almost entirely by North Kivu (146 → 231 suspect-equivalents as its occupancy went from
86.4% to 128.2%). The exclusion-of-South-Kivu variant (1.48 d) is carried as the lower bound because South Kivu
analyses 94% of its samples within a day of collection, so its 15–26 suspects are prolonged clinical isolation rather
than lab backlog. Honest range **1.48–1.55 d**.

### 3.5 Right-truncation flags, explicit

- INSP's standing footnote — *"the fluctuations of an epidemic curve showing sustained transmission … must be
  interpreted with caution because of **notification delays and the progressive consolidation of the data**"* — is
  quoted for every report through 4 August in `context_summary.json` line 4097, with the companion statement that
  *"the most recent period of the curve is explicitly flagged as potentially incomplete"* (data of 3 August), and the
  matching statement that *"the most recent week of its symptom-onset curve [is] again being shaded as potentially
  incomplete"*.
- WHO sitrep 12 (2 Aug) *"again shades the most recent epidemiological week of its curve as incomplete because of
  reporting delays"* (line 4097). WHO 14 (16 Aug) is the newest weekly held and is not recorded as re-issuing the
  shading, but restates the underlying causes — *"operational gaps … in specimen transport, the timely return of
  results, laboratory reporting and data integration"* (line 7210).
- **Onset-date completeness of the curve, unchanged and still the newest reading:** **2 567 / 3 360 = 76.4%** at
  27 July (line 12732) and **3 066 / 3 874 = 79.1%** at 3 August (line 4097). Roughly **one confirmed case in five
  still never acquires an onset date**. The mortality pyramid stood at **864 of the confirmed deaths (58.1% of the
  1 487 at 27 July)** — the structural reason death *attribution* drags behind death *confirmation*.
- WHO, 14 June and unretracted: case identification in newly reporting health zones *"may reflect previously
  undetected transmission rather than recent introduction … transmission had likely been occurring in some of these
  areas for several weeks before the first cases were confirmed"*. **Three** more health zones became affected inside
  the cohort week (Ganga in Bas-Uélé on 24 Aug; Biena and Manguredjipa in North Kivu on 26 Aug).
- The 25 August SitRep's key-message block repeats the 24 August national totals against its own tables (§2e) — a
  documented one-day internal publication lag inside a single report.
- Late presentation persists: 7 of Ituri's new admissions arrived at an advanced stage of disease on 16 August (line
  20557), the newest such reading.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the cohort week = 270 / 516 = 0.5233
    (w/e 23 Aug 302/563 = 0.5364 ; w/e 16 Aug 367/640 = 0.5734 ; w/e 9 Aug 0.525)
    incremental CFR fell for a second week, 57.3% → 53.6% → 52.3%, while the cumulative CFR rose 47.9% → 48.4%
    (2 950 / 6 100 = 48.36% ✓ ; 2 680 / 5 584 = 47.99% ✓)

Community-death share of confirmed deaths, national, 24–30 August (§2c):

    community : 18 + 11 + 35 + 23 + 24 + 41 + 19 = 171
    total     : 35 + 29 + 42 + 38 + 38 + 49 + 39 = 270
    share     : 171 / 270 = 0.6333  ⇒ take **0.63**   (prior rounds 0.68 → 0.62 → 0.59)

The share **rose**, driven by two days on which post-mortem ascertainment dominated (26 Aug: 35 of 42 = 83.3%;
29 Aug: 41 of 49 = 83.7%, against only 8 intra-CTE deaths). Read together with the 100% investigation rate and the
doubled ring opening, that surge is more plausibly *mortality surveillance catching up* than a deterioration —
but it does shift the death mix onto the slower ascertainment pathway.

    community deaths, ascertained post-mortem : 0.5233 × 0.63 = 0.3314
    in-facility / treatment-centre deaths     : 0.5233 × 0.37 = 0.1919
    living confirmed cases                    :                 0.4767   (= 1 − 0.5233)

Legs, all traceable in-repo:

- **onset → death: median 8 days** — WHO, 2 August (`context_summary.json` line 20557), still the newest such figure:
  *"a median interval of eight days from symptom onset to death, with almost half of deaths occurring within the first
  week of illness"*.
- **death → swab ≈ 1.25 d** — down from 1.4 d. Anchoring points: 54.9% same-day swab coverage of Ituri death alerts
  on 20 Aug ⇒ 1.4 d (prior round); ~84% coverage in early August ⇒ 1.0 d. Linear in coverage:
  slope = (1.0 − 1.4) / (0.84 − 0.549) = −1.374 per unit; at the cohort-window coverage of 0.6625,
  1.4 − 1.374 × (0.6625 − 0.549) = 1.4 − 0.156 = **1.244 → 1.25 d**.
- **swab → national report = 1.52 d** (§3.4).
- **contact-derived detection share ≈ 0.23** — raised from 0.20 because ring opening in Ituri roughly doubled
  (21.0% → 43.9%), every validated suspect was investigated on all seven days (89.3% → 100%), the validated-suspect
  inflow rose 7.0% and transfers 12.8%; capped low because national contact follow-up is flat at 84.03%, Bas-Uélé runs
  48–63%, Haut-Uélé 57–84% (and reported nothing at all on 25 Aug), and Africa CDC's cumulative linkage estimate is
  15–20% with *"transmission largely occurring outside known contact chains"*.

Weighted mean occurrence(onset) → national-report for **cases**:

    0.3314 × 10.77 d  (community death: 8.0 onset→death + 1.25 to swab + 1.52 lab)   = 3.5692
  + 0.1919 ×  8.25 d  (late admission ≈ 6.73 d after onset, + 1.52 lab)               = 1.5832
  + 0.4767 ×  7.62 d  (0.23 × 4.25 contact-derived + 0.77 × 8.625 late presenter)     = 3.6320
  = **8.78 days**       (prior round 8.81 d)

Decomposition of the −0.03 d: shorter death→swab leg (−0.15 d × 0.3314 ≈ −0.050); higher contact-derived share
(0.03 × (4.25 − 8.625) × 0.4767 ≈ −0.063); longer lab leg (+0.05 d, weight ≈1 ⇒ +0.050); heavier community-death
weight in the mix (0.3159 → 0.3314, ≈ +0.033). Net ≈ −0.030.

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~63% of them, and near-simultaneous
for the treatment-centre fraction:

    core mean = 0.63 × (1.25 swab + 1.52 lab + 1.0 provincial aggregation) + 0.37 × 1.85
              = 0.63 × 3.77 + 0.37 × 1.85 = 2.3751 + 0.6845 = **3.06 d**

That 3.06 d is the mean of the *modal, fast* pathway, not of the whole distribution. The distribution's median is
placed at **≈ 4.26 d** (prior round 4.30 d — the shorter swab leg pulls it down, the heavier community weight and
longer lab leg push back) and its mean is much larger, because a large minority of deaths reach the national count
days-to-weeks late: 48 of 83 Ituri death alerts were swabbed on the anchor day with nine technical failures and nine
bodies lost to resistance; the mortality pyramid stands at 58.1% against 79.1% for the onset curve; the Ituri
health-zone allocation backlog grew 233 → 329 inside the cohort week; Haut-Uélé's cumulative deaths were raised
30 → 34 retrospectively on 2 Aug; nine North Kivu deaths were *"attached retrospectively"* on 2 Aug; 8 August's
cumulative advanced +44 against 29 stated deaths (+15 late); 174 of 470 deaths in w/e 26 Jul were retrospective; and
45 previously un-notified community deaths surfaced in a *single* Mongbwalu-area record review.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that are
*ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness of the
cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**One convention, not two.** Because the anchor (Sun 30 Aug) coincides exactly with the cohort week-end, "this week's
report" is unambiguous and the 0.6 A + 0.4 B blend of the last four rounds is dropped. Cut-offs are 30 Aug, then
+7 d: 6, 13, 20 and 27 September. Days available:

| occurrence day | h = 0 | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Mon 24 Aug | 6 | 13 | 20 | 27 | 34 |
| Tue 25 Aug | 5 | 12 | 19 | 26 | 33 |
| Wed 26 Aug | 4 | 11 | 18 | 25 | 32 |
| Thu 27 Aug | 3 | 10 | 17 | 24 | 31 |
| Fri 28 Aug | 2 |  9 | 16 | 23 | 30 |
| Sat 29 Aug | 1 |  8 | 15 | 22 | 29 |
| Sun 30 Aug | 0 |  7 | 14 | 21 | 28 |

This is exactly the prior round's "convention B" grid. For comparability: last round's convention-B-only horizon-0
figures were 0.905 (cases) and 0.714 (deaths); this round's like-for-like values are 0.902 and 0.709. **Almost the
whole move in the headline from 0.923 to 0.902 is the disappearance of the one-day anchor shortfall, not a change in
the epidemiology.**

**Within-week occurrence weights — uniform again.** The two growth signals still point opposite ways: the
week-on-week notification ratios are 0.9165 (cases) and 0.8940 (deaths) — a second week of decline — while WHO's
21-day comparison to 16 August gives +7.4% / +2.7%. Uniform weights are the neutral compromise and import no growth
assumption:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

With uniform weights the weighted sum is just the arithmetic mean of the seven `F` values.

**`π`.** `π_cases = 0.72` (**up** one point from 0.71) and `π_deaths = 0.83` (**up** one point from 0.82).

For the increase:
- **investigation of validated suspects reached 100% on all seven days** (week 34 mean 89.28%), the largest single
  procedural gain of the outbreak so far in this indicator;
- the validated-suspect inflow rose **+7.0%** (334.5 → 357.9/day) and transfers to transit/treatment centres **+12.8%**
  (171.5 → 193.4/day);
- **ring opening in Ituri roughly doubled**, 21.0% → 43.9% mean (22.8 / 62.0 / 47.0% on 23, 26, 30 Aug), with
  household decontamination at 78–96%;
- implied test positivity fell ≈**3.2 points** at roughly flat volume (20.32% → ≈17.14%);
- point-of-entry national reporting completeness recovered to a **~82% mean** (80.1 / 81.9 / 84.8 / 80.8 / 83.7%)
  from 42–55% in the weakest provinces a week earlier;
- **post-mortem swab coverage of Ituri death alerts recovered** from the 54.9% nadir (20 Aug) to 74.7% (23 Aug) and
  57.8% (30 Aug) — the specific reason `π_deaths` rises;
- **zero retrospective additions on both metrics for all seven days**, and no cohort-week report superseded — the
  notification stream is internally consistent;
- the contacts-to-follow base refilled from 17 127 to 22 015–28 372 within 1–5 days of the 22 August transmission hole.

Against:
- alert **verification** fell a third consecutive week, 91.94% → 87.57% → **86.53%**, with 80.9% (28 Aug) and
  **77.4%** (29 Aug), and five of six provinces transmitting on four of the seven days;
- the reported CFR crept on almost every day: 47.9% (22 Aug) → 48.0 → 48.0 → 48.0 → 48.1 → 48.2 → 48.1 → 48.2 →
  **48.4%** (30 Aug);
- the **community-death share rose** 58.7% → **63.3%**, shifting deaths onto the slower ascertainment pathway;
- **community resistance worsened at the anchor**: 20 refusals of isolation in Ituri (30 Aug), nine bodies unswabbed
  for resistance plus nine technical swab failures (30 Aug), a burial refusal at Lolwa (28 Aug), three escapes and
  three sampling refusals at Isiro (29 Aug), 10 of Haut-Uélé's 24 health areas mapped as resistance areas, and all
  Beni morgues placed under guard after the Ngalika morgue was stoned;
- **three new health zones**, all in the two weakest-reporting provinces (Bas-Uélé, North Kivu), and North Kivu at
  **128.2% bed occupancy** on the anchor day;
- Ituri with **1 of 11 strategic crossings (9.09%)** functioning without interruption;
- contact follow-up flat at 84.03%, below the 85% threshold on four of seven days, with Bas-Uélé at 48–63%.

Implied true CFR = 48.36% × 0.72 / 0.83 = **42.0%** (prior rounds 40.8%, 41.5%). The further rise tracks the reported
CFR creep and is flagged in §6.5 as a warning that `π_deaths / π_cases` may still be too close to 1. INSP's own
reading — high lethality *"compatible with late detection of cases and under-notification of less severe forms"* —
is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.78 d, `π = 0.72`:**
F(0)=.012 F(1)=.032 F(2)=.068 F(3)=.123 F(4)=.180 F(5)=.238 F(6)=.303 F(7)=.375 F(8)=.4485 F(9)=.5145 F(10)=.574
F(11)=.626 F(12)=.671 F(13)=.709 F(14)=.743 F(15)=.772 F(16)=.798 F(17)=.820 F(18)=.840 F(19)=.857 F(20)=.872
F(21)=.885 F(22)=.897 F(23)=.907 F(24)=.916 F(25)=.924 F(26)=.931 F(27)=.938 F(28)=.944 F(29)=.949 F(30)=.954
F(31)=.958 F(32)=.962 F(33)=.965 F(34)=.968.
(Median: 8 + (.500 − .4485)/(.5145 − .4485) = 8 + .0515/.0660 = **8.780 d** ✓; unimodal density, mode at d = 8,
peak increment .0735.)

**Death CDF (DRC), median 4.26 d, `π = 0.83`, heavier far tail:**
F(0)=.043 F(1)=.138 F(2)=.259 F(3)=.377 F(4)=.4823 F(5)=.5503 F(6)=.607 F(7)=.653 F(8)=.691 F(9)=.723 F(10)=.751
F(11)=.775 F(12)=.796 F(13)=.814 F(14)=.830 F(15)=.844 F(16)=.857 F(17)=.869 F(18)=.879 F(19)=.888 F(20)=.896
F(21)=.903 F(22)=.910 F(23)=.916 F(24)=.922 F(25)=.927 F(26)=.932 F(27)=.936 F(28)=.940 F(29)=.944 F(30)=.948
F(31)=.951 F(32)=.954 F(33)=.957 F(34)=.960.
(Median: 4 + (.500 − .4823)/(.5503 − .4823) = 4 + .0177/.0680 = **4.260 d** ✓; F(34) = .960 against .968 for cases —
the deliberately heavier far tail; mode at d = 2.)

### 4.2 Worked arithmetic — DRC cases

Horizon 0 (`F` at d = 6, 5, 4, 3, 2, 1, 0):

    .303 + .238 + .180 + .123 + .068 + .032 + .012 = 0.956   ⇒ mean = 0.956 / 7 = 0.1365714

Remaining horizons (same method):

    +1 (d = 13…7)  : .709+.671+.626+.574+.5145+.4485+.375 = 3.918 ⇒ 0.5597143
    +2 (d = 20…14) : .872+.857+.840+.820+.798+.772+.743   = 5.702 ⇒ 0.8145714
    +3 (d = 27…21) : .938+.931+.924+.916+.907+.897+.885   = 6.398 ⇒ 0.9140000
    +4 (d = 34…28) : .968+.965+.962+.958+.954+.949+.944   = 6.700 ⇒ 0.9571429

Multiply by `π = 0.72` to get cumulative completeness of the cohort:

    h=0 : 0.1365714 × .72 = 0.0983314  ⇒ unreported = 1 − 0.0983 = **0.902**
    +1  : 0.5597143 × .72 = 0.4029943
    +2  : 0.8145714 × .72 = 0.5864914
    +3  : 0.9140000 × .72 = 0.6580800
    +4  : 0.9571429 × .72 = 0.6891429

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.4029943 − 0.0983314 = 0.3046629 → **0.305**
    +2 : 0.5864914 − 0.4029943 = 0.1834971 → **0.183**
    +3 : 0.6580800 − 0.5864914 = 0.0715886 → **0.072**
    +4 : 0.6891429 − 0.6580800 = 0.0310629 → **0.031**
    Σ late = 0.591 ; residual at +4 = 0.902 − 0.591 = **0.311**
    (model value 1 − 0.6891429 = 0.3109; the 0.0001 gap is rounding, and the CSV carries the coherent chain)

Of the 0.311: `1 − π = 0.280` is the permanent component and ≈0.031 is still in the pipeline beyond four weeks.

### 4.3 Worked arithmetic — DRC deaths

    h=0 (d = 6…0)  : .607+.5503+.4823+.377+.259+.138+.043 = 2.4566 ⇒ 0.3509429
    +1  (d = 13…7) : .814+.796+.775+.751+.723+.691+.653   = 5.203  ⇒ 0.7432857
    +2  (d = 20…14): .896+.888+.879+.869+.857+.844+.830   = 6.063  ⇒ 0.8661429
    +3  (d = 27…21): .936+.932+.927+.922+.916+.910+.903   = 6.446  ⇒ 0.9208571
    +4  (d = 34…28): .960+.957+.954+.951+.948+.944+.940   = 6.654  ⇒ 0.9505714

Multiply by `π = 0.83`:

    h=0 : 0.3509429 × .83 = 0.2912826  ⇒ unreported = 1 − 0.2913 = **0.709**
    +1  : 0.7432857 × .83 = 0.6169271
    +2  : 0.8661429 × .83 = 0.7188986
    +3  : 0.9208571 × .83 = 0.7643114
    +4  : 0.9505714 × .83 = 0.7889743

    late : +1 0.6169271 − 0.2912826 = 0.3256445 → **0.326**
           +2 0.7188986 − 0.6169271 = 0.1019715 → **0.102**
           +3 0.7643114 − 0.7188986 = 0.0454128 → **0.045**
           +4 0.7889743 − 0.7643114 = 0.0246629 → **0.025**
    Σ late = 0.498 ; residual at +4 = 0.709 − 0.498 = **0.211**
    (model value 1 − 0.7889743 = 0.2110 ✓)

Of the 0.211: 0.170 permanent (`1 − π`) + ≈0.041 slow pipeline.

### 4.4 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.709) than for cases (0.902) because for ~63% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.52-day lab leg) and for the other ~37% the death
occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom onset,
~8.8 days before it reaches the national count. But *relative to what is still missing*, death attribution drags
longer: once the permanent floor is removed, 0.041 of the 0.211 death residual (**19%**) is live pipeline against
0.031 of the 0.311 case residual (**10%**); the death CDF only reaches 0.960 at 34 days against 0.968 for cases. That
asymmetry is what the in-repo measurements show — the Ituri treatment-centre deaths awaiting health-zone allocation
grew **233 → 280 → 314 → 329** across 22–30 August (+96, ≈39% of Ituri's daily confirmed deaths), only 48 of 83 death
alerts were swabbed on the anchor day (with nine technical failures and nine resistance refusals), the mortality
pyramid is 58.1% complete against 79.1% for the onset curve, and 45 previously un-notified community deaths surfaced
in a single Mongbwalu-area record review.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.098, 0.305, 0.183, 0.072, 0.031, ≈0.031 beyond)`; `Σ q = 0.720 = π` ✓,
with `1 − π = 0.280` never reported. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the
true series. The cohort week is fully observed, so `Report_t = 516` exactly — no projection is needed this round.

    g = 0.9165 (week-on-week notification ratio, §3.1):
        Σ q_k g^−k = 0.098 + 0.305(1.09111) + 0.183(1.19052) + 0.072(1.29898) + 0.031(1.41732) + 0.031(1.54646)
                   = 0.098 + 0.33279 + 0.21787 + 0.09353 + 0.04394 + 0.04794 = 0.83406
        ⇒ N_cases ≈ 516 / 0.834 = 619

    g = 1.02 (WHO 14's +7.4% over 21 days ⇒ 1.074^(1/3) = 1.0241; rounded down as it is two weeks stale):
        Σ q_k g^−k = 0.098 + 0.305(0.98039) + 0.183(0.96117) + 0.072(0.94232) + 0.031(0.92385) + 0.031(0.90573)
                   = 0.098 + 0.29902 + 0.17589 + 0.06785 + 0.02864 + 0.02808 = 0.69748
        ⇒ N_cases ≈ 516 / 0.697 = 740

    ⇒ central **N_cases(24–30 Aug) ≈ 680**, plausible range **610–745**

| DRC cases | fraction | ≈ count (N ≈ 680) |
|---|---|---|
| in this week's report | 0.098 | ~67 |
| late at +1 (w/e 6 Sep) | 0.305 | ~207 |
| late at +2 (w/e 13 Sep) | 0.183 | ~124 |
| late at +3 (w/e 20 Sep) | 0.072 | ~49 |
| late at +4 (w/e 27 Sep) | 0.031 | ~21 |
| **still missing after +4** | **0.311** | **~212** (~190 permanent + ~21 pipeline) |

Sum check: 67 + 207 + 124 + 49 + 21 + 212 = 680 ✓. Note the week's *report* carried 516 confirmations while only ~67
of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is the
whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.291, 0.326, 0.102, 0.045, 0.025, ≈0.041 beyond)`; `Σ q = 0.830 = π` ✓. `Report_t = 270`.

    g = 0.8940 (week-on-week): Σ q_k g^−k = 0.291 + 0.36465 + 0.12762 + 0.06298 + 0.03914 + 0.07180 = 0.95719
        ⇒ N ≈ 270 / 0.957 = 282
    g = 1.0089 (WHO's +2.7% over 21 days): Σ q_k g^−k = 0.291 + 0.32312 + 0.10021 + 0.04382 + 0.02413 + 0.03922
        = 0.82150 ⇒ N ≈ 270 / 0.8215 = 329
    Cross-check via the ascertainment-corrected CFR: 42.0% applied to a cohort roughly one week earlier
    (week 34, N ≈ 563 / 0.697 ≈ 808) gives ~339; applied at g = 0.9165 (N ≈ 675) gives ~284.
    Take **N_deaths ≈ 305 (range 280–330)**.

Then on-time ~89; late +1 ~99, +2 ~31, +3 ~14, +4 ~8 (~152 late in total); still missing after +4 ~64
(~52 permanent + ~12 pipeline). Sum check: 89 + 99 + 31 + 14 + 8 + 64 = 305 ✓.

**Note against the prior round.** Last week's file gave a central `N_cases(17–23 Aug) ≈ 750` (range 530–840) from a
*projected* 575 notifications. With the realised 563 and this round's `g` values the same week re-solves to
563/0.834 ≈ 675 (g = 0.9165) or 563/0.697 ≈ 808 (g = 1.02), central ≈ 740 — the prior 750 sits inside. None of these
count columns is a forecast; they are order-of-magnitude context only, and they are highly sensitive to `g`.

---

## 6. Main uncertainties

1. **The anchor is complete, so the largest artefact of prior rounds is gone — but that also removes a cushion.**
   Every earlier round blended a one-day-short convention A with a complete convention B and could point to the
   bracket between them. This round there is a single grid. The residual publication uncertainty is instead whether
   INSP's 30 August report is itself a *stable* reading; the 25 August report's key-message block repeated the
   24 August totals (§2e), so a one-day internal lag inside a published report is documented in this very week.
2. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). If the cohort were defined by *notification/detection*
   date — what INSP actually tabulates day to day — horizon-0 truncation would collapse to the aggregation leg alone
   (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched towards the notification-date reading
   (cases lo90 0.818, deaths lo90 0.582) but not all the way, because the published quantity is defined on occurrence.
3. **Harmonisation is lumpy and this is now the sixth quiet week in a row for cases.** 22 July released 272 cases and
   174 deaths at once; then −4, 0, +1, +2 and now **0**. Either the case aggregation backlog really was discharged
   (the reading adopted) or a new one is accruing silently behind Bas-Uélé's 48–63% contact follow-up, Haut-Uélé's
   57–84% (with no data at all transmitted on 25 August), the four cohort days on which only five of six provinces
   transmitted, and Ituri's 9.09% functioning strategic crossings. Hence the wide `+1`/`+2` case intervals
   (`+1` 90% CI 0.172–0.448).
4. **The lab evidence for this week is a single day.** 25 August is the only fully enumerated laboratory day in the
   repo for the cohort week (430 samples, 57 positives, 13.26%). The week-level positivity of ≈17.1% is *derived* by
   holding that day's volume constant across seven days. If true volume rose, positivity fell further and `π_cases`
   is understated; if volume fell, the opposite. This is the weakest quantitative input in §4.1's `π`.
5. **`π` is inferred from testing/verification arithmetic, not from a capture–recapture study.** 0.72 / 0.83 rest on
   the 100% investigation rate, the doubled ring opening, the +7.0% validated-suspect inflow, the recovered
   post-mortem swab coverage and the ≈3.2-point positivity fall, set against the third consecutive fall in alert
   verification, the CFR creep to 48.4%, the rising community-death share and the surge in isolation/burial refusals.
   They set most of the `+4` residual (0.280 of 0.311 for cases, 0.170 of 0.211 for deaths). **The `+4` residual is
   the bridge to the separately estimated permanent undercount and should be reconciled against it, not read as an
   independent estimate of it.** The implied true CFR of 42.0% is very high even for Bundibugyo and is itself a
   warning that `π_deaths / π_cases` may be too close to 1.
6. **Geographic heterogeneity is averaged away and the drift is still against us.** Three new health zones entered in
   the cohort week — Ganga (Bas-Uélé) and Biena and Manguredjipa (North Kivu) — lifting North Kivu from 13/34 to 15/34
   and Bas-Uélé to 3/11. North Kivu hit **128.2% bed occupancy** on the anchor day (282 patients for 220 beds), its
   highest recorded, while Ituri sat at 53.6%. Ituri has the shortest legs; Haut-Uélé (positivity 27.8% on 18 samples,
   contact follow-up 57–84%, no alert data at all on 25 August, 10 of 24 health areas mapped as resistance areas) and
   Bas-Uélé (contact follow-up 48–63%) carry a 3–4-week-plus drag. A national average understates the tail while this
   drift continues.
7. **Community resistance is the fastest-moving adverse signal and is not in the `π` arithmetic explicitly.** Twenty
   refusals of isolation in Ituri on the anchor day, nine bodies unswabbed for resistance the same day, a body
   snatched from the Pawa treatment centre, three escapes at Isiro, morgues stoned in Beni. If this persists it will
   depress `π` faster than the procedural gains raise it, and it acts on *both* metrics.
8. **Data-quality drift in the repo series persists.** Four of the nine rows 22–30 Aug are column-shifted; the case
   cumulative is missing from the CSV for 23, 27, 29 and 30 August; the death cumulative is missing for the anchor day;
   the 30 August row carries the *day's death count* (39) in the cases column and the case cumulative (6 100) in the
   recovered column; and the 25 August death value (2 755) is contradicted by three independent arithmetic checks in
   favour of 2 744. The metadata's fallbacks repeat every mislabelling and all carry `downloaded_report: false`.
   Africa CDC's briefs for the data of 25–28 August carry inconsistent report numbers and untraceable provenance
   (line 4097) and were therefore used only qualitatively. Every figure above was reconciled against the INSP / WHO
   narrative (§2c, §2e).
9. **Uganda's exclusion is a status judgement, not a completeness estimate**, and it contradicts the task framing's
   parenthetical "currently DRC and Uganda". With the outbreak formally over since 28 July, zero admissions, zero
   contacts, a dashboard 35 days stale and zero new cases on every day since 22 June, no occurrence cohort exists for
   24–30 Aug to assess. §7 is ready to be promoted into the CSV the moment a re-introduction is confirmed.
10. **The lab leg (1.52 d) rests on interpolated provincial stocks and mid-August suspect shares.** Two of the seven
    cohort days required interpolation of a province's patient count, and the suspect shares (Ituri 0.60, NK 0.82,
    HU 0.32) were measured on 14–19 August, not inside the cohort week. Excluding South Kivu gives 1.48 d; the honest
    range is 1.48–1.55 d, and using 1.24 d instead would shorten the case median from 8.78 to ≈8.50 d and cut
    horizon-0 case truncation by ≈0.005.

---

## 7. Uganda — conditional profile, deliberately NOT in the CSV

Recorded for continuity and for use only if a re-introduction is confirmed. Basis: one measured onset→report gap (the
21 June truck driver — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June ⇒ **6 days**,
`spread_summary.json`); index case detected only at death (admitted Kampala 11 May, died 15 May, confirmed 15–16 May);
four operational laboratories including mobile units at Bwera (Kasese) and Arua City with *"a turnaround time of under
24 hours"*; 3 525 persons tested for 20 cases (0.57% positivity). Offsetting these: outbreak declared over, 0 contacts,
0 admissions, dashboard frozen at 2026-07-28 and now *"Updated 35 days ago"*, and no Uganda-bearing source in the repo
newer than Africa CDC brief No. 83 (8 August) — so nothing at all has been published on Uganda for the cohort week and
the effective reporting gap is 21 days beyond the week-end. First detection of a re-introduction would likely again be
at or after death. `π_cases = 0.84`, `π_deaths = 0.88`, case median 7.4 d, death median 4.5 d, uniform within-week
weights, **seven-day** anchor shortfall (one week worse than last round):

| metric | h=0 | +1 | +2 | +3 | +4 | still @ +4 |
|---|---|---|---|---|---|---|
| cases (unreported / late) | 0.972 | 0.412 | 0.220 | 0.088 | 0.038 | 0.214 |
| deaths (unreported / late) | 0.921 | 0.499 | 0.152 | 0.061 | 0.031 | 0.178 |

Coherence: cases 0.412 + 0.220 + 0.088 + 0.038 = 0.758; 0.972 − 0.758 = 0.214 ✓.
Deaths 0.499 + 0.152 + 0.061 + 0.031 = 0.743; 0.921 − 0.743 = 0.178 ✓.
Implied late counts: **≈ 0 for both metrics**, because the cohort is ≈ 0.

No new Uganda datum this round: `total_persons_tested` for the frozen 28 July snapshot is unchanged at 3 525 after
last round's +42.0% retrospective revision — which remains useful cross-domain evidence that lab aggregates backfill
over a month or more even where transmission has stopped.

---

## 8. Self-check

- 18 rows; header matches the specified schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 or 1.000.
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 18 rows.
- Cases: Σ late = 0.305 + 0.183 + 0.072 + 0.031 = 0.591; 0.902 − 0.591 = 0.311 = `still_+4` ✓.
  `still` = 0.597 / 0.414 / 0.342 / 0.311 = 0.902 − cumulative late (0.305 / 0.488 / 0.560 / 0.591) ✓, non-increasing ✓.
- Deaths: Σ late = 0.326 + 0.102 + 0.045 + 0.025 = 0.498; 0.709 − 0.498 = 0.211 = `still_+4` ✓.
  `still` = 0.383 / 0.281 / 0.236 / 0.211 = 0.709 − cumulative late (0.326 / 0.428 / 0.473 / 0.498) ✓, non-increasing ✓.
- Horizon week-endings 2026-09-06 / 09-13 / 09-20 / 09-27 = `current_week_ending` + 7/14/21/28 d ✓.
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/*`, `data/spread-summaries/spread_summary.json`,
  `data/context-summaries/context_summary.json` or `data/npi-summaries/npi_summary.json`, with line references in §1
  and §3. No remembered or externally sourced delay distribution was used.
