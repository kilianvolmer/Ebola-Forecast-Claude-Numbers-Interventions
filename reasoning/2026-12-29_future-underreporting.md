# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-12-29** · information cutoff **2026-12-29T06:16Z** · `anchor_date` **2026-12-25** ·
`current_week_ending` **2026-12-27** (ISO week 53, Mon 21 Dec → Sun 27 Dec). Companion CSV:
`forecasts/future_underreporting/2026-12-29.csv` (**18 rows = DRC × 2 metrics × 9 quantities**, 19-column quantile
header). First run for this date, no `_v` suffix; no existing file was overwritten.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (by symptom
onset) and deaths (by date of death) that truly occurred in **21 December → 27 December 2026** *and will
eventually be reported as confirmed*, what fraction was **not** in that week's report, and how much arrives as
**late reports** in each of the four following weekly reports. It is **not** a four-week incidence forecast and
**not** the permanent-undercount estimate. "Unreported this week" ≠ "never reported"; never-reported cases and
deaths are excluded from the denominator and estimated separately (the underreporting task).
`still_unreported_fraction` at `+4` is the bridge to that separate estimate.

**Prior.** No `prior_forecasts/` mount this session. The previous round's in-repo files —
`forecasts/future_underreporting/2026-12-22.csv` and `reasoning/2026-12-22_future-underreporting.md` (cohort week
52, 14–20 December) — are treated as the mounted previous forecast, scored in §6.0 and revised, not copied.

**Six headline changes this round.**

1. **A real, large, in-week backlog dump — the first since July, and it is measurable to the unit.** On
   **26 December** the national cumulative moves **14 001 → 14 082 cases (+81)** and **7 066 → 7 114 deaths
   (+48)** while the SitRep's stated daily new are **47** and **34**. That is a **+34-case and +14-death
   retrospective addition in a single report**, ≈ **7.9%** of the cohort week's 432 confirmations and **5.4%** of
   its 260 confirmed deaths. Provincially it is almost entirely **North Kivu** (+33 cases, +14 deaths; Ituri +1
   case). A separate **+4-death** addition sits on **24 December** in **Ituri**, and **−1 death** on 27 December
   in North Kivu. Net cohort-week revision: **cases +34, deaths +17**. §3.2.
2. **For the first time in this series the whole cohort week is observed.** SitReps **N°221–N°227** all exist in
   the repo, all published **D+1** (`2026-12-27_INSP_report.pdf` carries `date_report` **2026-12-28**, before the
   cutoff). No Sunday has to be projected. The processed CSV nevertheless stops at **2026-12-25**
   (`14 001 / 7 066`) because the INSP fallback parsed the 26 and 27 December SitReps' *daily new* cells
   (`47`/`34` and `59`/`26`), so `anchor_date = 2026-12-25`. §2b.
3. **The investigation queue hit a new series low.** Completion fell **82.22% → 76.94%**, with **732
   uninvestigated validated-suspect-days** over seven days (135, 69, 123, 182, 60, 84, 79) — on the prior rounds'
   convention **≈23.1% of the week's confirmations implicitly pending**, against 17.8% last week and 0.0% in weeks
   47, 48 and 50. The investigation-queue leg lengthens **0.22 → 0.30 d**. The transfer rate fell
   **54.40% → 46.80%**. §3.3.
4. **Three same-week province non-transmissions, all inside the Christmas window.** On **26 December** only
   **six** provinces transmitted alerts (**Bas-Uele absent**), **North Kivu's clinical data of the day were not
   available** (the national isolation column reads **229** instead of ~850–950) and **Haut-Uele transmitted no
   contact-follow-up data**; on **25 December** North Kivu's contact data were unavailable. This is the clearest
   right-truncation flag of any round — and the 26 December dump landed in the same report. §3.3, §3.5.
5. **The legs shortened, so both headlines fall slightly.** The isolation stock fell **1 077.0 → 891.3** (−17.2%),
   taking the laboratory/isolation leg **1.41 → 1.29 d**; North Kivu's burial-postponement queue fell
   **1.1235 → 0.8372 d**, taking its death→swab leg **1.496 → 1.207 d** and the blended death→swab leg
   **1.3644 → 1.1763 d**; the community-death share of confirmed deaths fell **0.620 → 0.601**. Case headline
   **0.905 → 0.904**; death headline **0.718 → 0.711**. §3.4, §4.1e.
6. **Both far tails are raised, for the first time in this series.** The 26 December dump and the 24 December
   Ituri +4 are direct, dated evidence that missing confirmations and missing death attributions *do* arrive, and
   arrive within days. `F(34)` goes **.969 → .972** (cases) and **.940 → .943** (deaths). The case FAST corner is
   pushed out (`c1` 0.570 → 0.580); the SLOW corner is held near last round's on the record investigation queue.
   §4.1b, §4.1e, §4.4.

**Net effect.** Case headline essentially flat (0.905 → **0.904**; like-for-like week-end basis 0.892 → 0.891);
death headline down 0.7 points (0.718 → **0.711**; week-end 0.696 → 0.688). The case backfill is marginally
faster at `+1` (`late_+1` 0.405 → 0.408) and the death backfill clearly faster (`late_+1` 0.357 → 0.359 on a
smaller base; `still_+4` 0.178 → 0.176).

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation. Rows re-read 2026-11-01 → **2026-12-27**. Last rows: `DRC,2026-12-25,14001,7066,3945,,,846,`; `DRC,2026-12-26,,,,,,229,` (**confirmed and recovered blank**); `DRC,2026-12-27,,,3963,,,900,` (**both confirmed fields blank**). **The 2026-12-19 and 2026-12-20 rows, blank or absent last round, are now filled: 13 637 / 6 843 and 13 709 / 6 879** — both exactly as last round reconstructed them (§6.0). Cohort days 21–25 Dec all present. The 2026-11-02 gap, the 2026-10-07 / 2026-10-08 blanks and the 2026-10-25 isolation blank persist. Isolation inside the cohort week: 890, 929, 909, 874, 846, **229 (NK excluded)**, 900 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror `latest_date` **2026-12-25** for cases, deaths, recovered and isolation, `latest_value` **14 001 / 7 066 / 3 945 / 846**. `insp_fallback` `date "2026-12-27"`, `report_number "227"`, `post_url` `insp.cd/sitrep-n227-mve-bdbv-27-12-2026/`, `values` cases `"59"`, deaths `"26"`, recovered `"3963"`, isolation `"900"`; a second new `insp_gap_fallbacks` entry for **2026-12-26**, `report_number "226"`, `values` cases `"47"`, deaths `"34"`, isolation `"229"` — in both the first two are the *daily new* cells, which is why the combined CSV left them blank (§2b). **Seven new `github_parser_conflicts` entries, 2026-12-19 → 2026-12-25**, all `github_retained`, in which the parser value is the day's *new* count — the revision cross-check of §3.2. `outdated_INSP_reports.csv` unchanged. Suspect columns still end 2026-08-04 / 2026-07-11 |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for a twelfth consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1403): day-by-day narrative for SitReps covering **20–27 December** — daily new confirmed cases with provincial split, confirmed deaths split community / treatment-centre, **national cumulative totals on every day** (13 709/6 879 at 20 Dec … **14 141 / 7 139 at 27 Dec, CFR 50.5%**), affected-health-zone counts (**69 of 178, 38.8%; 249 of 3 104 health areas, 8.0%**), and the provinces notifying no case. `report_history` (lines ~1380–1393) confirms **D+1 publication** for every cohort day, the 27 December report carrying `date_report` **2026-12-28**. Ituri record (line 2801): provincial cumulative **8 746 / 4 182** at 20 Dec → **8 853 / 4 245** at 27 Dec, with daily cases and community/CTE death splits. North Kivu record (line 8270): **4 198 / 2 397** at 20 Dec → **4 515 / 2 588** at 27 Dec. The newest WHO/AfroWHO report in the repo is still dated **2026-11-15** — **no WHO report covers the cohort week**, for a fifth consecutive round |
| `data/npi-summaries/npi_summary.json` | line 1273 (**national alert cascade 21–27 Dec**: alerts, living/death split, verification, validation, invalidation, investigation, transfer, provinces transmitting); 2765 (**contact follow-up 21–27 Dec** with numerators and denominators and the named exclusions); 4073 (**Ituri safe-and-dignified-burial alerts, burials, bodies swabbed, failures and postponements 21–27 Dec**); 5341 (**provincial laboratory enumeration 21–27 Dec**: samples received vs analysed vs pending and positivity for North Kivu and Ituri); 8080 (**patients in isolation with provincial confirmed/suspected splits 21–27 Dec**); 19201 (**North Kivu burial pillar 21–27 Dec** incl. carry-over, postponements and swab counts); 12250, 9208, 19785, 20538, 21556, 23151, 23645, 49345 and others (decontamination, logistics, IPC, community engagement, labour disruptions — read; only the labour-disruption statements were used, and only as context) |
| `data/context-summaries/context_summary.json` | **51193 (WHO's onset→report delay: median 5 days, 90th percentile 14 days; weeks 44–46 incomplete — data as of 15 November 2026, unchanged and now six weeks stale)**; 4937 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**; the **3 066** confirmed cases with vital status and date of symptom onset underlying the curve at 3 August — **still the newest such reading**; WHO's July benchmark that **272 of 839 additional confirmed cases and 174 of 470 additional confirmed deaths in the week to 26 July 2026 came from retrospective data reconciliation**); **52772 (the Ituri/Tshopo harmonisation-and-reconciliation record — readings every day 9–19 December, 493 Ituri deaths unattributed, validation meeting pending, "the series published for the two provinces may still be revised"; no reading inside the cohort week)**; 6416 (contact-follow-up commentary 20–27 Dec, incl. the named denominator changes); 7505, 9056, 44904, 48649 (point-of-entry report completeness); 16031, 16725 (Ituri bed and burial commentary); 49345, 41741 (strike and payment-arrears statements 25–27 Dec); 17530 (older allocation-block readings); 25968 (daily case/death commentary) |
| `data/pharma-summaries/pharma_summary.json` | not used for any quantity; no clinical, dosing or vaccination content was read or used |

**Safety boundary.** Only population-level surveillance aggregates were taken: counts, coverage rates,
verification / investigation / transfer percentages, sample *volumes*, *positivity* and counts *received vs
analysed vs pending*, isolation and bed stocks, burial-alert, burial, postponement and swab-failure counts,
contact-follow-up denominators and rates, point-of-entry traveller volumes and reporting completeness, and WHO's
published aggregate delay percentiles. **No laboratory, sampling, diagnostic, clinical-management,
infection-prevention, dosing, vaccination or other operational-protocol content was retrieved, restated or used,
and none is reproduced here.** Several source records mix such material with the epidemiological aggregate (the
laboratory, case-management, IPC, decontamination and logistics paragraphs in particular); in every case only the
aggregate was used and the rest ignored. In particular, the laboratory lines of `npi_summary.json` line 5341 mix
specimen-type, handling, transport and equipment description with the counts received / analysed / pending and the
positivity percentages; **only those counts and percentages were taken**, and the rest was skipped and is not
reproduced. Where a passage could not be separated cleanly it was left out. No per-specimen turnaround time was
sought or used.

---

## 2. Frame

**a) Calendar.** The pipeline contract states that 2026-12-27, 2027-01-03, 2027-01-10, 2027-01-17 and 2027-01-24
are Sundays; checked by hand against the previous round's established Sunday 2026-12-20 (20 Dec + 7 = 27 Dec ✓).
`forecast_date` 2026-12-29 is the following Tuesday (27 Dec + 2 ✓). `current_week_ending` = the latest Sunday on
or before `forecast_date` = **2026-12-27**. The cohort is Mon **2026-12-21** → Sun **2026-12-27** (ISO week 53).

**b) Anchor — two days short in the CSV, zero days short in the repo.** The processed CSV's last row with
cumulative confirmed cases or deaths is **2026-12-25** (**14 001 / 7 066**, INSP SitRep N°225). So
`anchor_date = 2026-12-25`, `anchor` = **14 001 cumulative confirmed cases** and **7 066 cumulative confirmed
deaths**. The 2026-12-26 and 2026-12-27 rows exist but are blank on both confirmed fields because the INSP
fallback extracted the SitRep's *daily new* cells (`47`/`34` and `59`/`26`) — the same failure mode as the
2026-12-19 row last round and the 2026-10-07 / 2026-10-08 `"4"`/`"2"` rows. Both underlying reports **are** in the
repo and the narrative carries their cumulative totals verbatim:

    CSV 25 Dec cumulative                       14 001 cases ;  7 066 deaths
    narrative 26 Dec (SitRep N°226)             14 082       ;  7 114     (stated new 47 / 34)
    narrative 27 Dec (SitRep N°227)             14 141       ;  7 139     (stated new 59 / 26)

Note the cumulative totals do **not** reconcile to the stated new on 26 December: 14 001 + 47 = 14 048 ≠ 14 082
and 7 066 + 34 = 7 100 ≠ 7 114. That **+34 / +14 gap is the round's central new evidence** and is worked in §3.2.
Publication is D+1 (`2026-12-27_INSP_report.pdf` carries `date_report` 2026-12-28), so **every cohort day's report
was published before the cutoff**. Effective publication gap last-in-repo-day → `forecast_date` = **2 days**.

**c) Reconstructed daily series for the cohort week** (every value cross-checked against the CSV where the CSV has
one; Sunday 20 December shown as the pivot day):

| date | cum cases | new cases (stated) | cum deaths | new deaths (stated) | community + intra-CTE |
|---|---|---|---|---|---|
| Sun 20 Dec | 13 709 ✓CSV | 72 | 6 879 ✓CSV | 36 | 26 + 10 |
| **Mon 21 Dec** | **13 759** ✓CSV | **50** | **6 917** ✓CSV | **38** | 24 + 14 |
| **Tue 22 Dec** | **13 828** ✓CSV | **69** | **6 955** ✓CSV | **38** | 26 + 12 |
| **Wed 23 Dec** | **13 875** ✓CSV | **47** | **6 974** ✓CSV | **19** | 12 + 7 |
| **Thu 24 Dec** | **13 946** ✓CSV | **71** | **7 021** ✓CSV | **43** (+4 rev.) | 28 + 15 |
| **Fri 25 Dec** | **14 001** ✓CSV | **55** (Ituri 14, NK 41) | **7 066** ✓CSV | **45** | 25 + 20 |
| **Sat 26 Dec** | **14 082** (narrative; CSV blank) | **47** (Ituri 10, NK 37) **(+34 rev.)** | **7 114** (narrative; CSV blank) | **34** (+14 rev.) | 14 + 20 |
| **Sun 27 Dec** | **14 141** (narrative; CSV blank) | **59** (Ituri 12, NK 46, HU 1) | **7 139** (narrative; CSV blank) | **26** (−1 rev.) | 17 + 9 |

Death splits check: 24+14 = 38 ✓; 26+12 = 38 ✓; 12+7 = 19 ✓; 28+15 = 43 ✓; 25+20 = 45 ✓; 14+20 = 34 ✓;
17+9 = 26 ✓. Province sums check where printed: 14+41 = 55 ✓; 10+37 = 47 ✓; 12+46+1 = 59 ✓.

Seven-day cohort totals (21–27 Dec), from the cumulative series:
cases 14 141 − 13 709 = **432**; stated 50+69+47+71+55+47+59 = **398** ⇒ **revision +34**;
deaths 7 139 − 6 879 = **260**; stated 38+38+19+43+45+34+26 = **243** ⇒ **revision +17**.
Restricted to the five CSV-observed days: 14 001 − 13 709 = 292 = 50+69+47+71+55 ✓;
7 066 − 6 879 = 187, stated 38+38+19+43+45 = 183 ⇒ **+4** (the 24 December Ituri addition).

Provincial cross-check (from `spread_summary.json`):
**Ituri** 8 746 / 4 182 (20 Dec) → **8 853 / 4 245** (27 Dec): cases **+107**, deaths **+63**. Daily deltas
(+15, +19, +16, +20, +14, +11, +12) against stated (15, 19, 16, 20, 14, 10, 12) ⇒ **+1 case on 26 Dec**; death
deltas (+11, +10, +3, +18, +11, +5, +5) against stated (11, 10, 3, 14, 11, 5, 5) ⇒ **+4 deaths on 24 Dec**.
**North Kivu** 4 198 / 2 397 (20 Dec) → **4 515 / 2 588** (27 Dec): cases **+317**, deaths **+191**. Daily deltas
(+35, +47, +28, +50, +41, +70, +46) against stated (35, 47, 28, 50, 41, 37, 46) ⇒ **+33 cases on 26 Dec**; death
deltas (+26, +25, +15, +29, +34, +43, +19) against stated (26, 25, 15, 29, 34, 29, 20) ⇒ **+14 deaths on 26 Dec
and −1 on 27 Dec**.
**Others** = 432 − 107 − 317 = **8** cases and 260 − 63 − 191 = **6** deaths. Every provincial chain closes and the
national revision decomposes exactly: cases 33 + 1 = 34 ✓; deaths 4 + 14 − 1 = 17 ✓.

Death shares used in §3.3 and §4.1e: **Ituri 63/260 = 0.242308**, **North Kivu 191/260 = 0.734615**,
**others 6/260 = 0.023077** (sum 1.000000 ✓). Case shares: Ituri 107/432 = 0.247685,
North Kivu 317/432 = 0.733796, others 8/432 = 0.018519. **North Kivu's weight is the heaviest of the outbreak**
(73.4% of the week's confirmations, 73.5% of its deaths) — partly because the 26 December dump was almost entirely
North Kivu's; on the stated-new basis NK would carry 71.4% of cases.

**d) Country scope — DRC only, as specified.** No non-DRC figure enters this CSV.

**e) Repo-series integrity — one large revision, two parser blanks, otherwise clean.**

- The narrative's cumulative totals equal the CSV on **all six** days 20–25 December (13 709/6 879; 13 759/6 917;
  13 828/6 955; 13 875/6 974; 13 946/7 021; 14 001/7 066).
- `github_parser_conflicts` carries a **new entry for each of 19–25 December** in which the parser extracted the
  day's *new* count rather than the cumulative; all resolved `github_retained`. Used as the revision cross-check
  in §3.2.
- `outdated_INSP_reports.csv` unchanged; the new `insp_gap_fallbacks` entries are the 2026-12-26 and 2026-12-27
  ones.
- **No new WHO external situation report.** The newest WHO/AfroWHO item is dated **2026-11-15**, so for a
  **fifth** consecutive round the cohort week has **no independent external corroboration**, and WHO's weekly
  pillar figures are now **six weeks stale**.

*Disagreements with the series, noted:*
1. **The 26 December +34 / +14.** The day-on-day cumulative difference (81 cases, 48 deaths) exceeds the stated
   daily new (47, 34). The stated values appear in three independent places (narrative text, the Ituri/NK
   provincial narratives, and the `insp_gap_fallbacks` parse of the same PDF), and the provincial cumulative
   chains reproduce the gap exactly, so this is a **genuine retrospective addition**, not a transcription error.
   It is the round's dominant evidence (§3.2).
2. **The 24 December +4 deaths** (Ituri), and **−1 death on 27 December** (North Kivu). Same structure, smaller.
3. **The processed CSV disagrees with the repo's own narrative for 26 and 27 December**: blank confirmed fields
   against stated cumulatives 14 082 / 7 114 and 14 141 / 7 139. The CSV is the reference series, so `anchor_date`
   is 2026-12-25; the narrative values are used for the cohort composition. This is stated here explicitly.
4. **North Kivu's 24 December laboratory line reports 372 received, 315 analysed and "38 in process"**, where
   372 − 315 = 57. The stated pending count (38) is used; the 19-unit excess is treated as same-day carry-out.
5. **There is no North Kivu burial enumeration for 24 December**, no swab count for 22 December stated against a
   received-alert denominator, no NK alert count for 26 December and no NK swab count for 27 December, so NK's
   coverage rests on **three clean days** (21, 23, 25 Dec) and its postponement stock on **five stated values**.
6. **The national isolation column reads 229 on 26 December**, explicitly "excluding North Kivu, whose clinical
   data of the day were not available". That day is **excluded** from the isolation mean (§3.4).
7. **Ituri's isolation split is printed in reversed order on some days** (the 20 December line again gives
   "279 patients carried over (84 suspected and 195 confirmed)"). Only the five internally consistent
   province-days are used for the suspect share (§3.4).
8. **The 493-death Ituri allocation block has no reading inside the cohort week** — the newest is 19 December.
   Last round it had a reading every day. This is a *loss* of information, carried in the death interval width.

*Unresolved items carried forward:* the missing 2026-11-02 data day; the 2026-10-07 / 2026-10-08 blanks; the
9 065/9 066 conflict at 11 October; the 2026-08-05 blank; the 2026-10-27 isolation conflict (936 vs 36); the
suspect columns ending 2026-08-04 / 2026-07-11; the mislabelled `national_suspected_cases_in_isolation` column;
the `insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25; and the 30 October `5058` vs `5372` conflict.

**f) Horizons.** `+1` **2027-01-03**, `+2` **2027-01-10**, `+3` **2027-01-17**, `+4` **2027-01-24**
(= `current_week_ending` + 7 / 14 / 21 / 28 d). Day-of-week arithmetic by hand: December has 31 days, so
27 Dec + 7 = 34 Dec = **3 January 2027**; 3 Jan + 7 = 10 Jan; 10 Jan + 7 = 17 Jan; 17 Jan + 7 = 24 Jan. All four
are Sundays (confirmed by the contract) and are the first four Sundays strictly after `forecast_date` 2026-12-29.
`horizon_week_ending` for horizon 0 is `current_week_ending` 2026-12-27.

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments

| week ending | cases cum | Δ cases | deaths cum | Δ deaths | incremental CFR |
|---|---|---|---|---|---|
| 2026-11-22 | 11 886 | 454 | 5 832 | 239 | 52.64% |
| 2026-11-29 | 12 366 | 480 | 6 082 | 250 | 52.08% |
| 2026-12-06 | 12 840 | 474 | 6 384 | 302 | 63.71% |
| 2026-12-13 | 13 278 | 438 | 6 635 | 251 | 57.31% |
| **2026-12-20 (now complete)** | **13 709** | **431** | **6 879** | **244** | **56.61%** |
| **2026-12-27 (cohort, all 7 days observed)** | **14 141** | **432** | **7 139** | **260** | **60.19%** |

    week on week   : cases 432/431 = 1.002320 (+0.23%) ; deaths 260/244 = 1.065574 (+6.56%)
    cumulative CFR : 7 066 / 14 001 = 50.468% (anchor) ; 7 139 / 14 141 = 50.484% (27 Dec)
                     (20 Dec 50.179% ; 13 Dec 49.970%)

**The incremental CFR rises again**, to **60.19%**, its second-highest weekly reading, against 56.61% in week 52
and the 45–56% band of September–November. The community-death share of confirmed deaths nevertheless *fell*
(0.620 → 0.601, §3.6), so the CFR rise is driven by the +14 death dump and by treatment-centre deaths, not by more
post-mortem detection.

**The 21-day and 14-day readings.**

    weeks 51-53 ( 7 Dec - 27 Dec)  : 14 141 - 12 840 = 1 301 cases ;  7 139 - 6 384 = 755 deaths
    weeks 48-50 (16 Nov -  6 Dec)  : 12 840 - 11 432 = 1 408 cases ;  6 384 - 5 593 = 791 deaths
    cases  : 1 301/1 408 = 0.924006 , ln = -0.0790333 , /3 = -0.0263444 , exp = 0.974002 => -2.60% / week
    deaths :   755/  791 = 0.954488 , ln = -0.0465805 , /3 = -0.0155268 , exp = 0.984593 => -1.54% / week

    weeks 52-53 (14 Dec - 27 Dec)  : 14 141 - 13 278 =   863 cases ;  7 139 - 6 635 = 504 deaths
    weeks 50-51 (30 Nov - 13 Dec)  : 13 278 - 12 366 =   912 cases ;  6 635 - 6 082 = 553 deaths
    cases  :   863/  912 = 0.946272 , ln = -0.0552133 , /2 = -0.0276067 , exp = 0.972771 => -2.72% / week
    deaths :   504/  553 = 0.911392 , ln = -0.0927644 , /2 = -0.0463822 , exp = 0.954677 => -4.53% / week

**The readings bracket zero again on deaths** (−1.5% / −4.5% / **+6.6%**) and are mildly negative on cases
(−2.6% / −2.7% / +0.2%). Unlike last round there is therefore **no clear one-sided bias** from uniform within-week
weights; the sensitivity is computed in §4.1d and is **−0.001 (cases)** and **+0.002 (deaths)** on the headline —
of opposite sign and both inside the rounding. Uniform weights are used and the medians are not shifted.

**Geographic contraction reversed.** The national count rose back to **69 of 178 health zones (38.8%)** and
**249 of 3 104 health areas (8.0%)**, from 66 / 246 a week earlier. On 26 December six of the eight affected
provinces notified no new case; on 27 December five did.

### 3.2 Measured retrospective (backfill) magnitudes — the largest since July

Cases (stated new vs cumulative difference, day by day):

     20 Dec  13709 - 13637 = 72 ; stated 72 =>  0   (previous cohort week)
     ---- cohort week begins ----
     21 Dec  13759 - 13709 = 50 ; stated 50 =>  0
     22 Dec  13828 - 13759 = 69 ; stated 69 =>  0
     23 Dec  13875 - 13828 = 47 ; stated 47 =>  0
     24 Dec  13946 - 13875 = 71 ; stated 71 =>  0
     25 Dec  14001 - 13946 = 55 ; stated 55 =>  0
     26 Dec  14082 - 14001 = 81 ; stated 47 => **+34**   (North Kivu +33, Ituri +1)
     27 Dec  14141 - 14082 = 59 ; stated 59 =>  0
     -----------------------------------------------------
     net revision over the seven cohort days = **+34** = 34/432 = **7.87% of the week's confirmations**

Deaths:

     20 Dec   6879 -  6843 = 36 ; stated 36 =>  0   (previous cohort week)
     ---- cohort week begins ----
     21 Dec   6917 -  6879 = 38 ; stated 38 =>  0
     22 Dec   6955 -  6917 = 38 ; stated 38 =>  0
     23 Dec   6974 -  6955 = 19 ; stated 19 =>  0
     24 Dec   7021 -  6974 = 47 ; stated 43 => **+4**    (Ituri)
     25 Dec   7066 -  7021 = 45 ; stated 45 =>  0
     26 Dec   7114 -  7066 = 48 ; stated 34 => **+14**   (North Kivu)
     27 Dec   7139 -  7114 = 25 ; stated 26 => **-1**    (North Kivu)
     -----------------------------------------------------
     net revision over the seven cohort days = **+17** = 17/260 = **6.54% of the week's confirmed deaths**

**The machine check.** `github_parser_conflicts` records, for 19–25 December, an entry in which the PDF parser
returned the SitRep's *daily new* grid cell: cases **71, 72, 50, 69, 47, 71, 55**; deaths **43, 36, 38, 38, 19,
43, 45**. Those equal the day-on-day differences of the retained GitHub cumulative series on **every day and both
metrics except 24 December deaths**, where the parser says 43 and the cumulative moves 47. For 26 and 27 December
the same role is played by the `insp_gap_fallbacks` entries (cases `"47"`/`"59"`, deaths `"34"`/`"26"`). Two
independent extractions of the same PDFs therefore agree everywhere except on the three revision days, which is
exactly what a genuine retrospective addition looks like.

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 →
0 → 0 → 0 → 0 → −1 → −10 (w43) → +3 (w44) → 0 (w45–w48) → 0 (w50) → 0 (w51) → +1 on 13 Dec, 0 across w52 →
**+34 across w53 (7.9%)**.
Death side: +15 (w32) → +3 (w33) → 0 (w34–w42) → −1 (w43) → 0 (w44–w46) → −2 (w47) → 0 (w48, w50, w51) → +1 on
13 Dec, 0 across w52 → **+17 across w53 (6.5%)**.

For scale, WHO's own benchmark for the week to 26 July 2026 (`context_summary.json` line 4937) is that **272 of
839 additional confirmed cases (32.4%) and 174 of 470 additional confirmed deaths (37.0%)** came from
retrospective data reconciliation. This week's 7.9% / 6.5% is an order of magnitude smaller than that episode but
an order of magnitude larger than anything since.

*Caveat, unchanged and central:* these identities concern the **notification-date** series. They say nothing
directly about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives; cases with onset
in 21–27 December that are not yet confirmed simply appear in *later* weeks' notification counts. What the
26 December dump *does* establish is the **existence and magnitude of a live backfill flow**: 34 confirmations and
14 deaths that had been missing from the series were pushed in on one day, inside the cohort week. That is the
first direct, dated measurement of recoverable delay this series has had since July, and it is why both far tails
are raised and the FAST corner widened (§4.1b, §4.4).

**The death *attribution* block: 493, but no current reading.** `context_summary.json` line 52772 carries daily
readings 9–19 December — harmonisation and reconciliation between the data-management pillar and **Ituri and
Tshopo** under way, a validation meeting pending, **493 deaths unattributed to any health zone in Ituri**, and
**"the series published for the two provinces may still be revised"** — but **nothing inside the cohort week**.
The forward-looking warning therefore stands un-updated: the validation meeting has still not been reported as
held. It remains an active driver of the death far tail and the death SLOW corner (§4.4).

### 3.3 Confounders: investigation queue at a new series low, three non-transmissions, testing down

*Alert cascade — the worst investigation week in the series* (`npi_summary.json` line 1273):

| day | alerts | living + deaths | verified | validated | % of alerts | investigated | **uninvestigated** | transferred | provinces |
|---|---|---|---|---|---|---|---|---|---|
| **21 Dec** | 5 649 | 5 504 + 145 | **100%** | 493 | 8.7 | **358 (72.6%)** | **135** | 221 | 7 |
| **22 Dec** | 5 665 | 5 521 + 144 | **100%** | 462 | 8.2 | **393 (85.1%)** | **69** | 259 | 7 |
| **23 Dec** | 5 949 | 5 767 + 182 | **100%** | 517 | 8.7 | **394 (76.2%)** | **123** | 232 | 7 |
| **24 Dec** | 5 362 | 5 169 + 193 | **100%** | 585 | 10.9 | **403 (68.9%)** | **182** | 238 | 7 |
| **25 Dec** | 4 150 | 4 016 + 134 | **100%** | 291 | 7.0 | **231 (79.4%)** | **60** | 124 | 7 |
| **26 Dec** | 5 006 | 4 838 + 168 | **100%** | 466 | 9.3 | **382 (82.0%)** | **84** | 232 | **6** |
| **27 Dec** | 3 953 | 3 838 + 115 | **100%** | 361 | 9.1 | **282 (78.1%)** | **79** | 180 | 7 |

Internal checks: living + deaths = alerts on every day (5 504+145 = 5 649 ✓; 5 521+144 = 5 665 ✓;
5 767+182 = 5 949 ✓; 5 169+193 = 5 362 ✓; 4 016+134 = 4 150 ✓; 4 838+168 = 5 006 ✓; 3 838+115 = 3 953 ✓);
validated + invalidated = alerts on every day (493+5 156 ✓; 462+5 203 ✓; 517+5 432 ✓; 585+4 777 ✓; 291+3 859 ✓;
466+4 540 ✓; 361+3 592 ✓); and every printed percentage reproduces from the counts (493/5 649 = 8.73%;
462/5 665 = 8.16%; 517/5 949 = 8.69%; 585/5 362 = 10.91%; 291/4 150 = 7.01%; 466/5 006 = 9.31%; 361/3 953 = 9.13%;
and 358/493 = 72.62%, 393/462 = 85.06%, 394/517 = 76.21%, 403/585 = 68.89%, 231/291 = 79.38%, 382/466 = 81.97%,
282/361 = 78.12%) — no percentage mismatch this week.

    S alerts (21-27 Dec)  = 5 649+5 665+5 949+5 362+4 150+5 006+3 953 = **35 734** => 5 104.86 / day (w52 5 185.67)
    S validated           =   493+  462+  517+  585+  291+  466+  361 = ** 3 175** =>   453.57 / day (w52   494.83)
    S investigated        =   358+  393+  394+  403+  231+  382+  282 = ** 2 443** =>   349.00 / day (w52   406.83)
    S uninvestigated      = 3 175 - 2 443 = **732 suspect-days** ; unverified stock = **0** on all seven days
    validated-suspect rate among alerts = 3 175 / 35 734 = **8.885%**   (w52 9.542%)
    investigation completion = 2 443 / 3 175 = **76.94%**              (w52 82.22% ; w51 88.93% ; w47/48/50 100%)
    S transferred = 221+259+232+238+124+232+180 = **1 486** => 1 486 / 3 175 = **46.80%**  (w52 54.40%)

**Sizing the queue against the week's incidence — this is what pins the `+1` bar:**

    confirmation yield per validated suspect = 432 confirmations / 3 175 validated = 0.136063
    uninvestigated validated suspects (flow sum)  : 732 x 0.136063 = 99.60 confirmations
    unverified alerts (flow sum)                  : 0 x ... = 0.00
    => confirmations implicitly pending (flow sum) = **99.60 = 23.06% of the week's 432 confirmations**
       (w52 17.78% ; w51 11.36% ; w50 0.0% ; w48 0.0% ; w47 0.0% ; w46 0.3% ; w45 3.0% ; w44 8.2% ; w43 11.9%)
       -- the HIGHEST reading in the series, for a second consecutive round

    standing-stock reading at the week end : 79 uninvestigated on 27 Dec x 0.136063 = 10.75 = **2.49%**
    Little's law on the investigation step :
        mean uninvestigated stock 732 / 7 = 104.571 ; throughput 349.000 investigations / day
        => 104.571 / 349.000 = 0.299631 d
        plus unverified alerts: zero stock on all seven days => 0.000 d
        => **investigation-queue leg = 0.2996 d -> take 0.30 d**  (w52: 0.22 d ; w51: 0.13 d ; w50: 0.00 d)

As in prior rounds, the flow-sum reading (23.1%) and the standing-stock reading (2.5%) bracket the truth; the
**time-domain** reading (0.30 d) is the one that enters the model because the delay CDF is built in days, and the
23.1% figure is reported for comparability with the prior rounds' series and is what pushes the SLOW corner (§4.4).
Corroboration from INSP's own text inside the week: challenges named include the **weakness of the transfer and
isolation of validated suspected cases (87% of non-transferred cases)** on 21 December, **expected alert
thresholds not reached in Bas-Uele (no health zone reaching 50%) and 42% in Ituri** on 22 December, **insecurity
and population displacement** on 23 December, and **family resistance and the incompleteness of the reports** on
26–27 December.

*Three same-week non-transmissions — the round's clearest truncation flag.*

- **26 December: only six provinces transmitted alerts** (Ituri, North Kivu, Sud-Ubangi, Haut-Uele, Nord-Ubangi,
  Tshopo) — **Bas-Uele absent**, the first such gap in the alert cascade in many weeks.
- **26 December: North Kivu's clinical data of the day were not available**, so the national isolation column
  reads **229** instead of ~850–950 (`npi_summary.json` line 8080).
- **26 December: Haut-Uele transmitted no contact-follow-up data**; **25 December: North Kivu's contact data were
  not available** (`npi_summary.json` line 2765).

All four gaps fall in the Christmas window, and the 26 December report is also the one that carries the +34 / +14
dump. The natural reading is a holiday-period reporting disruption with an immediate partial catch-up.

*Laboratory throughput — volume down, positivity up, analysis queue roughly flat* (`npi_summary.json` line 5341):

| day | North Kivu received / analysed / pending | Ituri received / analysed / pending |
|---|---|---|
| **21 Dec** | 249 / **249** / 0 | 241 / **241** / 0 |
| **22 Dec** | 321 / **321** / 0 | 183 / **183** / 0 |
| **23 Dec** | 335 / **309** / **26** | 216 / **216** / 0 |
| **24 Dec** | 372 / **315** / **38 stated** | 192 / **192** / 0 |
| **25 Dec** | 289 / **287** / **2** | 186 / **186** / 0 |
| **26 Dec** | 237 / **230** / **7** | 217 / **217** / 0 |
| **27 Dec** | 238 / **208** / **30** | 186 / **186** / 0 |

    epicentre samples RECEIVED, seven cohort days
      NK 249+321+335+372+289+237+238 = 2 041 ; Ituri 241+183+216+192+186+217+186 = 1 421
      => **3 462** => 494.57 / day   (w52: 3 383 over six days => 563.83, **-12.28%**)
    epicentre samples ANALYSED
      NK 249+321+309+315+287+230+208 = 1 919 ; Ituri = 1 421
      => **3 340** => 477.14 / day   (w52: 542.67, **-12.07%**)
    named not-analysed stock (stated pending)
      0 + 0 + 26 + 38 + 2 + 7 + 30 = **103** over seven days   (w52: 132 over six ; w51: 49 ; w50: 200)
      against mean epicentre throughput 477.14 / day => 103 / 477.14 = **0.2159 days of throughput**
      (w52: 0.2432 d ; w51: 0.0997 d)

    epicentre positivity on the analysed denominator
      w53 : 424 epicentre confirmations / 3 340 analysed = **12.69%**  (on stated-new only: 390/3 340 = 11.68%)
      w52 : 354 / 3 256                                  = **10.87%**
      => volume -12.1% at positivity +1.82 points

**Reading.** The testing net **narrowed** this week for the first time in four rounds — fewer samples analysed at
higher positivity, the mirror image of last week. That is an ascertainment-*breadth* negative. Against it, the
named analysis queue shrank slightly (132 → 103 sample-days) and Ituri analysed **every sample it received on all
seven days**.

*Contact follow-up — up on the week but collapsing at the end* (`npi_summary.json` line 2765):

| day | seen / to follow | rate | note |
|---|---|---|---|
| **21 Dec** | 24 137 / 30 712 | **78.6%** | |
| **22 Dec** | 21 385 / 26 443 | **80.9%** | INSP warns the figure rests on a shrunken denominator (six Ituri zones absent) |
| **23 Dec** | 24 486 / 31 038 | **78.9%** | missing zones returned |
| **24 Dec** | 20 980 / 26 150 | **80.2%** | |
| **25 Dec** | 6 502 / 7 698 | **84.5%** | **excluding North Kivu** (data unavailable) |
| **26 Dec** | 19 280 / 24 106 | **80.0%** | **excluding Haut-Uele** (no data transmitted) |
| **27 Dec** | 16 400 / 23 018 | **71.2%** | North Kivu 65.4%, Mutwanga 30.4%, Beni 60.1% with 1 107 contacts never seen |

    S seen 133 170 / S to follow 169 165 = **78.72%**   (w52 75.49% ; w51 81.90%)  => +3.2 points
    mean workload 169 165 / 7 = **24 166.4 / day**      (w52 28 206.8)  => -14.3% (two days on reduced perimeters)

*Named labour disruptions inside the cohort week* (`context_summary.json` line 49345; corroborated at 41741):
on **25 December** a **strike of the infection-prevention supervisors of the Bas-Uele health zones**; on
**26 December** INSP names **strikes of the professionals and of the infection-prevention supervisors, delays and
arrears of payment of the case-management teams and the demotivation of the point-of-entry providers of
Sud-Ubangi**; on **27 December** the Bas-Uele supervisors' strike continues and a **"timid" strike of the
decontamination team at Oicha (North Kivu)** is recorded. Partially offsetting, on **27 December** INSP reports
**the effective payment of North Kivu's vaccination providers for October and November 2026, so that arrear at
least is no longer outstanding**. Unlike last round there is **no dated lifting** of a response-wide strike, so
the FAST corner does not gain from that source this week — it gains instead from the measured 26 December dump.

*Detection mix — deceased persons a smaller share of confirmations*: nationally, **146 of the week's 243 stated
confirmed deaths (60.08%) were community deaths found by post-mortem swab**, against 62.02% in week 52. On the
week's 432 confirmations that is **146 × (260/243) ≈ 156 post-mortem confirmations = 36.16%** (w52 35.93%).

*Post-mortem ascertainment — Ituri falls back, North Kivu roughly flat*
(`npi_summary.json` lines 4073 and 19201):

**Ituri** (burial data on all seven cohort days):

| day | alerts handled | burials | bodies swabbed | swab failures | postponed at end |
|---|---|---|---|---|---|
| **21 Dec** | 53 (incl. 12 carried over) | 34 (64%) | **42 of 50** | 7 (13%) | 12 |
| **22 Dec** | 81 (incl. 12) | 59 (73%) | **58 of 73** | 15 (19%) | 7 |
| **23 Dec** | 62 (incl. 7) | 49 (79.0%) | **43 of 52** | 6 (10%) | 7 |
| **24 Dec** | 66 (incl. 7) | 46 (70%) | **49 of 58** | 7 (11%) | 13 |
| **25 Dec** | 51 (incl. 13) | 36 (71%) | **42 of 47** | 6 (12%) | 9 |
| **26 Dec** | 76 (incl. 9) | 56 (74%) | **58 of 65** | 9 (12%) | — |
| **27 Dec** | 45 (incl. 11) | 37 (82%) | **37 of 40** | 3 (7.5%) | 5 |

    Ituri swab coverage, same convention as prior rounds (swabbed / alerts handled), seven days
        = (42+58+43+49+42+58+37) / (53+81+62+66+51+76+45) = 329 / 434 = **75.81%**
        (week 52: 362/435 = 83.22% ; w51 72.22% ; w50 56.64% ; w48 31.16%) => **-7.4 points**
    against burials carried out : 329 / (34+59+49+46+36+56+37) = 329 / 317 = **103.8%**  (w52 104.3%)

**North Kivu** (line 19201; no numeric line for 24 December, no alert count for 26 December, no swab count for
22 or 27 December against a stated denominator):

| day | alerts received | carried over | burials | bodies swabbed | failures / postponed |
|---|---|---|---|---|---|
| **21 Dec** | 109 | 96 | 89 | **88** | 6 failures; 44 community deaths |
| **22 Dec** | 93 of 100 | — | — | **95** | 5 failures; **98 postponed** (80 at Beni) |
| **23 Dec** | 96 | 93 | 140 | **88** | **no failure**; 46 postponed |
| **24 Dec** | *no numeric line* | — | — | — | — |
| **25 Dec** | 78 | 62 | 65 | **73** | 4 failures; 77 postponed |
| **26 Dec** | *not stated* | — | 79 | **65** | **no failure**; 76 postponed (60 at Beni) |
| **27 Dec** | 76 | — | 76 | *not stated* | 65 postponed (74 calculated; 57 at Beni) |

    coverage against alerts received, three days with both stated (21, 23, 25 Dec)
        = (88 + 88 + 73) / (109 + 96 + 78) = 249 / 283 = **87.99%**   (w52 88.62%)
        (adding 22 Dec at 95/100 gives 344/383 = 89.82% - the sensitivity is in SS6.1 item 5)
    coverage against burials carried out : (88+88+73+65) / (89+140+65+79) = 314 / 373 = **84.18%** (w52 97.69%)
    postponement queue (Little's law)
      own week : five stated end-of-day stocks 98 + 46 + 77 + 76 + 65 = 362 / 5 = **72.400 / day** (w52 101.500)
        W = stock / burials per day  = 72.400 / 89.800 = 0.80624 d   (burials 89+140+65+79+76 = 449 / 5 d)
        W = stock / arrivals per day = 72.400 / 91.800 = 0.78867 d   (alerts 109+100+96+78+76 = 459 / 5 d)
        mean = **0.797455 d**
      pooled over six weeks (as in prior rounds, to avoid resting on one week)
        postponed S = 1 340 (w46-w52, 22 days) + 362 (w53, five days) = 1 702 over 27 days = 63.037 / day
        burials   S = 2 426 (35 days)          + 449 (w53, five days) = 2 875 over 40 days = 71.875 / day
        => 63.037 / 71.875 = **0.877036 d**
      chosen : 0.5 x 0.797455 + 0.5 x 0.877036 = 0.398728 + 0.438518 = **0.837246 d -> 0.8372 d** (w52: 1.1235 d)
      deferred-swab allowance: **no body is named as left unsecured in North Kivu this week** => **0.0000 d**
                               (w52 0.0024 d ; w51 0.0124 d)
      => NK death->swab queue = 0.8372 d, plus the 0.37 d of same-day handling used in prior rounds
         => **1.2072 d**   (week 52: 1.4959 d)

**Reading.** *Eventual* post-mortem completeness is roughly stable in North Kivu and clearly worse in Ituri, while
North Kivu's *timeliness* improved sharply (postponement stock 46–98 against 96–110 last week). The two effects
are separated in §4.1: coverage drives `π_deaths`, timing drives the CDF. Eventual-coverage settings, using the
same 50/50 two-week damping rule as prior rounds (0.5 × this week's measured + 0.5 × last week's measured):

    Ituri      : 0.5 x 0.7581 + 0.5 x 0.8322 = 0.37905 + 0.41610 = 0.79515 => take **0.80**  (w52: 0.78)
    North Kivu : 0.5 x 0.8799 + 0.5 x 0.8862 = 0.43995 + 0.44310 = 0.88305 => take **0.88**  (w52: 0.84)
    others     : 6 deaths of 260 (2.3% weight). Tshopo's safe-burial follow-up is "still marked by persistent
                 family refusals" (context 48008), so **0.50** is kept for the group

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (SS2c)
        = 0.242308 x 0.80 + 0.734615 x 0.88 + 0.023077 x 0.50
        = 0.193846 + 0.646461 + 0.011539 = **0.851846 -> 0.852**
        (week 52: 0.818 ; w51: 0.770 ; w50: 0.710 ; w48: 0.672 ; w47: 0.699 ; w46: 0.687)

A rise of **3.4 points**. Note the damping now *lags Ituri downwards* (measured 75.8%, setting 0.80) exactly as it
lagged it upwards for three rounds; that is the price of the rule and it is stated rather than overridden. On the
established mapping (~6 points of coverage per 0.01 notch of `π_deaths`) 3.4 points is **0.57 of a notch**, which
rounds **down**; `π_deaths` is **held at 0.88** (§4.1c).

**WHO's weekly burial-completion figures are now six weeks stale** (week 46: Ituri 679 of 718 requests, 94.6%;
North Kivu 489 of 555, 88.1%). With Ituri's own daily swab coverage back at 75.8% the gap has widened again from
11 to **19 points**; it is carried in the death interval width (§6.1 item 4).

### 3.4 Laboratory / isolation leg by Little's law

National column (CSV) and the provincial enumeration (`npi_summary.json` line 8080, `context_summary.json` 16031):

| day | national (CSV) | usable provincial suspect-share readings |
|---|---|---|
| **21 Dec** | **890** | NK reported as admissions/discharges only |
| **22 Dec** | **929** | NK 586 in beds (186 conf + 400 susp) => 400/586 = 0.682594 ; Ituri 281 (84 conf + 197 susp) => 0.701068 |
| **23 Dec** | **909** | NK 570 in beds (193 conf + 377 susp) => 377/570 = 0.661404 |
| **24 Dec** | **874** | Ituri 239 (85 conf + 154 susp) => 0.644351 |
| **25 Dec** | **846** | Ituri 275 (81 conf + 194 susp) => 0.705455 |
| **26 Dec** | **229** | **EXCLUDED — North Kivu clinical data not available** |
| **27 Dec** | **900** | NK admissions/discharges only |

    suspect share of the isolation stock - FIVE internally consistent province-day measurements
      0.682594 + 0.701068 + 0.661404 + 0.644351 + 0.705455 = 3.394872
      own-week share  = 3.394872 / 5 = **0.678974**
      pooled with week 52's eleven (S 7.396349) over 16 province-days
                      = (3.394872 + 7.396349) / 16 = 10.791221 / 16 = **0.674451**
      (w52 own 0.672395 / pooled 0.677807 - essentially unchanged)

    mean national isolation stock, six usable cohort days
      (890 + 929 + 909 + 874 + 846 + 900) / 6 = 5 348 / 6 = **891.333**   (w52 1 077.000, **-17.24%**)

    mean daily inflow (validated suspects, 21-27 Dec) = 3 175 / 7 = **453.571 / day** (w52 494.833) => -8.3%
    mean daily laboratory throughput, national estimate
      = epicentre 3 340/7 = 477.143 + Haut-Uele carried forward from week 52's four stated days = 22.000
      = **499.143 / day**   (w52 national 564.667) => -11.6%
      (no Haut-Uele laboratory figure is published for any cohort day - SS6.1 item 6)

Four readings bracket the leg:

    own shares   (0.678974) : 891.333 x 0.678974 = 605.190 suspects
    pooled shares(0.674451) : 891.333 x 0.674451 = 601.158 suspects

    own shares,    validated-suspect denominator : 605.190 / 453.571 = **1.33428 d**
    pooled shares, validated-suspect denominator : 601.158 / 453.571 = **1.32540 d**
    own shares,    laboratory-throughput denom.  : 605.190 / 499.143 = **1.21246 d**
    pooled shares, laboratory-throughput denom.  : 601.158 / 499.143 = **1.20438 d**

    chosen value : 0.7 x mean(validated readings) + 0.3 x mean(laboratory readings)
                 = 0.7 x (1.33428 + 1.32540)/2 + 0.3 x (1.21246 + 1.20438)/2
                 = 0.7 x 1.329840 + 0.3 x 1.208420 = 0.930888 + 0.362526 = 1.293414  => take **1.29 d**

Prior rounds: 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → 1.20 → 1.27 → 1.31 → 1.35 →
1.50 → 1.59 → 1.78 → 1.53 → 1.44 → 1.41 → **1.29**. The leg shortens **−0.12 d**, driven entirely by the 17.2%
fall in the isolation stock (both denominators also fell, which works the other way).
**Sensitivity:** including the 26 December column (229) would drag the mean stock to 777.9 and the leg to 1.13 d,
worth about −0.009 on the case headline — but the column is explicitly not national that day, so it is excluded.

    => combined alert-investigation + laboratory/isolation leg = 1.29 + 0.30 = **1.59 d**   (w52: 1.41 + 0.22)

### 3.5 Right-truncation flags, explicit

- **`anchor_date` is two days short of `current_week_ending` in the CSV, but zero days short in the repo.** All
  seven cohort days have a SitRep (N°221–N°227), all published D+1 and all before the cutoff. **For the first time
  in this series no cohort day has to be projected.** The 26 and 27 December confirmed fields are blank in the
  reference CSV only because the parser read the daily-new cells (§2b).
- **The 26 December report is itself materially incomplete** — six of seven provinces on the alert cascade, no
  North Kivu clinical data, no Haut-Uele contact data — **and it is the report that carries the +34 / +14 dump**.
- **INSP's own statement that the series is not final** (`context_summary.json` line 52772, daily 9–19 December,
  but **not inside the cohort week**): harmonisation and reconciliation between the data-management pillar and
  Ituri and Tshopo under way, validation meeting pending, 493 Ituri deaths unattributed, and **"the series
  published for the two provinces may still be revised"**.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent period of the
  symptom-onset curve flagged as potentially incomplete.
- **The direct onset→report measurement, unchanged** (`context_summary.json` line 51193): WHO for 15 November 2026
  reports that line-list cases by week of symptom onset show **weeks 44 to 46 still incomplete because of the
  delay between symptom onset and reporting, whose median is five days and whose 90th percentile is 14 days**.
  Now **six weeks stale**.
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of symptom onset at 3 August, of 3 874 = **79.1%**. Now **21 weeks stale** — and
  it is the denominator of the selection correction in §4.1b.
- **Onset→death median 8 days** with almost half of deaths in the first week of illness (WHO, carried forward).
- **No WHO report covers the cohort week**, for a fifth consecutive round.

### 3.6 Composition of the cohort week

    deaths / cases over the seven cohort days = 260 / 432 = 0.6019
    incremental CFR on full weeks : 52.08% (29 Nov) -> 63.71% (6 Dec) -> 57.31% (13 Dec) -> 56.61% (20 Dec)
                                    -> **60.19% (27 Dec)**
    cumulative CFR : 49.970% (13 Dec) -> 50.179% (20 Dec) -> **50.468% (25 Dec anchor) / 50.484% (27 Dec)**

Community-death share of confirmed deaths, national, 21–27 December (stated-split basis):

    community : 24 + 26 + 12 + 28 + 25 + 14 + 17 = 129 + 17 = **146**
    total     : 38 + 38 + 19 + 43 + 45 + 34 + 26 = **243**
    share     : 146 / 243 = **0.600823**     (w52 0.620192 ; w51 0.565421 ; w50 0.632)

The **+17 revised-in deaths carry no published pathway split**, so the share is computed on the 243 stated deaths
and then applied to the full 260. That is a named convention and it is the only way the repo permits.

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds, on 432 cases /
260 deaths, community deaths = 0.600823 × 260 = 156.21):

    post-mortem-confirmed (community deaths)         : 156.21 => 156.21 / 432 = 0.361574  (w52 0.359331)
    confirmed alive, then died in a treatment centre : 103.79 => 103.79 / 432 = 0.240255  (w52 0.220056)
    confirmed alive and surviving                    :         1 - 0.361574 - 0.240255 = 0.398171
                                                       (0.361574 + 0.240255 + 0.398171 = 1.000000 ✓)

Essentially unchanged from last round. As before the mix collapses to **post-mortem 0.361574 / alive-detected
0.638426** (a case confirmed alive and later dying in a treatment centre is reported at confirmation).

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative
completeness of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**a) Publication convention — the "A′" leg is re-based on the publication lag, and the reason is stated.**
Last round defined the conservative leg **A′** as the last cohort day for which a report existed in the repo
(19 December, one day before the week end). **This round every cohort day has a report, so that definition would
collapse A′ onto B and silently remove the conservative leg.** I therefore define A′ by the *publication* lag
instead, which is what the previous definition was really standing in for:

- **(A′) publication-limited**, cut-offs **26 Dec, 2 Jan, 9 Jan, 16 Jan, 23 Jan** — the latest cohort day whose
  SitRep was **published on or before** the corresponding Sunday (publication is D+1, so the 27 December report
  appears on 28 December, after `current_week_ending`);
- **(B) week-end**, cut-offs **27 Dec, 3 Jan, 10 Jan, 17 Jan, 24 Jan** — what the specification defines.

This keeps the effective gap at **one day**, exactly as in the last five rounds, so the round-on-round comparison
is like for like; and it is a cleaner rationale than "last day in the repo", because it ties to the reporting
system rather than to repo-ingestion artefacts. The weight is **0.30 A′ / 0.70 B**, unchanged. The choice is worth
**+0.013 on the case headline and +0.023 on the death headline** relative to pure B, and both pure readings are
reported in §4.2/§4.3 so the effect is visible. **This is the round's named definitional change.** Had A′ been
collapsed onto B (pure week-end), the headlines would have been 0.891 and 0.688.

Days available (occurrence day → days to each cut-off):

| occurrence day | A′ h=0 | A′ +1 | A′ +2 | A′ +3 | A′ +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 21 Dec | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 22 Dec | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 23 Dec | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 24 Dec | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 25 Dec | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 26 Dec | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 27 Dec | (−1 ⇒ F = 0) | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

**b) The case delay distribution, rebuilt on this week's measured legs.** Same six-step method as the previous
round, re-run with this week's inputs.

*Step 1 — what WHO measured.* `context_summary.json` line 51193, data as of 15 November 2026: the delay between
symptom onset and reporting in the DHIS2 line list has **median 5 days and 90th percentile 14 days**, computed
only on cases that *have an onset date in the line list*.

*Step 2 — the selection in its denominator.* The newest in-repo reading of onset-date completeness is **3 066 of
3 874 = 79.1%** (3 August). The cases least likely to acquire an onset date are those found post-mortem; the
alive-detected are nearly all dated. This week the mix is **0.638426 alive-detected / 0.361574 post-mortem**
(§3.6). Since 0.638426 < 0.791, **at least 0.791 − 0.638426 = 0.152574 of the line list must be post-mortem**,
i.e. at least 0.152574/0.361574 = **42.20% of the post-mortem group**. The *minimum-post-mortem* assumption makes
the full-cohort delay longest, so it is adopted as the conservative choice:

    line-list composition : alive       0.638426 / 0.791 = 0.807113
                            post-mortem 0.152574 / 0.791 = 0.192887     (sum 1.000000 ✓)

*Step 3 — the post-mortem pathway, built from this week's measured legs.*

    onset -> death : median 8 d, F_death(7) = 0.45 (WHO, SS3.5). Tabulated (carried forward unchanged):
      F_death(d) for d = 0..14 : .000 .010 .035 .085 .160 .255 .355 .450 .505 .580 .645 .700 .748 .788 .822
                   d = 15..21 : .851 .876 .897 .914 .928 .940 .950
                   d = 22..28 : .958 .965 .971 .976 .980 .984 .987
                   d = 29..34 : .989 .991 .993 .994 .995 .996
      (check: median = 7 + (.500-.450)/(.505-.450) = 7.91 ~ 8 d  ✓)
    death -> swab  : 1.1763 d (SS4.1e)
    alert + lab/isolation : 1.59 d (SS3.4)
    => shift of 1.1763 + 1.59 = 2.7663 d , so F_P(d) = F_death(d - 2.7663)

*Step 4 — solve for the alive-detected pathway from WHO's two percentiles.*

    F_P(5)  = F_death(2.2337)  = .035 + .2337 x .050 = **.046685**
    F_P(14) = F_death(11.2337) = .700 + .2337 x .048 = **.711218**
    median : 0.807113 x F_A(5) + 0.192887 x 0.046685 = 0.500
             0.192887 x 0.046685 = 0.009005
             => F_A(5) = (0.500 - 0.009005) / 0.807113 = 0.490995 / 0.807113 = **0.6083**
    p90    : 0.807113 x F_A(14) + 0.192887 x 0.711218 = 0.900
             0.192887 x 0.711218 = 0.137184
             => F_A(14) = (0.900 - 0.137184) / 0.807113 = 0.762816 / 0.807113 = **0.9451**

Last round's targets were 0.6090 and 0.9468 — a **0.11% / 0.18%** change, far below the resolution of a 3-dp CDF.
`F_A` is therefore carried forward from last round with a small linear shave `δ(d)` rising 0 → 0.00070 over
d = 0…5 and 0.00070 → 0.00170 over d = 5…14, held at 0.00170 beyond (increments ≥ 0.0062 everywhere in that
range, so monotonicity is preserved):

    F_A(d) for d = 0..9  : .0080 .0539 .1464 .2804 .4483 .6083 .7225 .7975 .8492 .8847
            d = 10..14   : .9081 .9221 .9318 .9390 .9451
            d = 15..24   : .9501 .9541 .9573 .9598 .9618 .9634 .9647 .9658 .9667 .9674
            d = 25..34   : .9680 .9685 .9689 .9692 .9694 .9696 .9698 .9699 .9700 .9701
    (median of F_A = 4 + (.500-.4483)/(.6083-.4483) = 4 + .0517/.1600 = **4.323 d** ; w52 4.319 d)

*Step 5 — the national aggregation leg.* A **1.0-day provincial→national aggregation leg** is applied to the
alive-detected pathway (the post-mortem pathway already ends at the national report by construction). So
`F_raw(d) = 0.638426 · F_A(d − 1) + 0.361574 · F_P(d)`, giving `F_raw(34) = .97841`.

*Step 6 — far-tail re-taper, raised this round.* Last round cut `F(34)` to .969. This round the **26 December
dump** and the **24 December Ituri +4** are direct, dated evidence that missing confirmations and missing death
attributions arrive, and arrive within days of the occurrence week; against that stand the record investigation
queue (732 suspect-days, 23.1%), the three same-week non-transmissions, the continuing Bas-Uele / Oicha /
Sud-Ubangi labour disruptions, and the 493-death block with no current reading. On balance **F(34) is raised to
.972**, re-tapering from d = 16 by the factor
(.972 − .894373)/(.978411 − .894373) = .077627/.084038 = **0.923720**.

**Case CDF (DRC), median 6.74 d, `π = 0.73`, F(34) = .972:**

    F(0)=.000 F(1)=.005 F(2)=.034 F(3)=.094 F(4)=.185 F(5)=.303 F(6)=.425 F(7)=.527 F(8)=.610 F(9)=.679
    F(10)=.732 F(11)=.769 F(12)=.804 F(13)=.833 F(14)=.857 F(15)=.877 F(16)=.894 F(17)=.908 F(18)=.919
    F(19)=.928 F(20)=.936 F(21)=.943 F(22)=.948 F(23)=.953 F(24)=.956 F(25)=.959 F(26)=.962 F(27)=.964
    F(28)=.966 F(29)=.967 F(30)=.969 F(31)=.970 F(32)=.971 F(33)=.971 F(34)=.972

(Worked examples: `F(5) = .638426 × F_A(4) + .361574 × F_P(5) = .638426 × .4483 + .361574 × .046685 = .286231 +
.016880 = .303111`; `F(10) = .638426 × .8847 + .361574 × .462854 = .564795 + .167357 = .732152`;
`F(16) = .638426 × .9501 + .361574 × .795946 = .606573 + .287800 = .894373`;
`F(24) = .894373 + .923720 × (.961351 − .894373) = .894373 + .061870 = .956243`. Median:
`6 + (.500 − .425)/(.527 − .425) = 6 + .075/.102 = **6.735 d**` (w52 6.789 d).)

The increments rise .005, .029, .060, .091, .118 to the mode **.122 at d = 6**, then fall monotonically
(.102, .083, .069, .053, .037, .035, .029, .024, .020, .017, .014, .011, .009, .008, .007, .005, .005, …), and the
CDF is strictly non-decreasing throughout, which is all the mapping requires.

**Round-on-round:** the median moves **6.789 → 6.735 d**. Decomposition, by hand:

    (i)  the death->swab leg 1.3644 -> 1.1763 d, at post-mortem weight 0.362            : about -0.07 d
    (ii) the alert+lab leg 1.63 -> 1.59 d, at post-mortem weight 0.362                  : about -0.01 d
    (iii) pathway mix essentially unchanged (0.3593 -> 0.3616)                          : about +0.02 d
    (iv) line-list composition essentially unchanged (0.8099 -> 0.8071)                 : about +0.01 d
    (v)  the far tail raise .969 -> .972                                                : ~0 on the median
    net on the median : about -0.05 d (observed -0.054 d)

**c) `π`.** `π_cases = 0.73` (**held**, 16th consecutive round in the 0.72–0.74 band) and `π_deaths = 0.88`
(**held**).

`π_cases` held at 0.73:

- For a *rise*: the **+34-case retrospective addition** demonstrates that confirmations missing from the series do
  get recovered — the first such demonstration since July; **100% alert verification on all seven days with a zero
  unverified stock**; Ituri analysing **every sample it received on all seven days**; North Kivu's eventual swab
  coverage holding at ~88%.
- For a *fall*: the **investigation queue at a new series low** — 732 uninvestigated validated-suspect-days,
  ≈23.1% of the week's confirmations implicitly pending, completion 82.2% → **76.9%**; the **transfer rate down
  54.4% → 46.8%**; **epicentre samples analysed down 12.1% with positivity up 1.8 points** (a narrowing net);
  **three same-week province non-transmissions**; the affected health-zone count back up **66 → 69** of 178;
  continuing strikes in Bas-Uele, Oicha and Sud-Ubangi; **no WHO report covering the cohort week** for a fifth
  round.
- The judgement: the demonstrated recovery is real but one-off and already inside the week's 432; the
  ascertainment-breadth evidence deteriorated by a comparable amount. They are treated as offsetting and the
  *timing* consequence is put into the CDF (the 0.30-day investigation leg and the raised far tail) rather than
  into `π`. **Held at 0.73.** Sequence: 0.72 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 →
  0.73 → 0.73 → 0.73 → 0.73 → **0.73**.

`π_deaths` held at 0.88:

    up   : death-weighted national post-mortem coverage **0.818 -> 0.852 (+3.4 points)**, the highest of the
           outbreak, on North Kivu's eventual setting rising 0.84 -> 0.88; the **+17 in-week death revision**,
           showing that deaths missing at first pass are subsequently attributed; North Kivu recording **no swab
           failure** on 23 and 26 December; seven provinces transmitting on six of seven days
    down : **Ituri's measured swab coverage fell 83.2% -> 75.8%** (the 0.80 setting is the damping rule lagging a
           falling series, exactly as it lagged a rising one for three rounds); the **493-death Ituri allocation
           block with NO reading inside the cohort week** and the validation meeting still unreported as held;
           North Kivu's postponement stock still 46-98 bodies; the gap to WHO's last Ituri burial-completion
           figure widening back to 19 points; the 26 December non-transmission of North Kivu clinical data
    net  : a 3.4-point coverage rise is **0.57 of a notch** on the established mapping, which rounds down. The CFR
           diagnostic permits either setting: at 0.88 the implied true CFR is 50.468% x 0.73/0.88 = 50.468% x
           0.829545 = **41.86%**, inside the historical 40.8-42.0% band; at 0.89 it would be 41.40%, also inside.
           With Ituri deteriorating and the allocation block going dark, the conservative reading is taken.
           **Held at 0.88.**

Implied true CFR = **41.86%** (prior rounds 41.58%, 41.91%, 42.13%, 42.24%, 42.74%, 42.53%, 42.44%, 42.44%, 40.8%,
41.9%, 42.0%, 41.5%, 41.5%, 41.5%, 40.8%, 41.6%, 41.0%, 41.6%, 41.5%, 41.7%). Inside the historical band for a
third consecutive round.

**d) Within-week occurrence weights — uniform, with a now TWO-SIDED sensitivity stated.**

    w_d = 1/7 = 0.1428571 for each of the seven days ; S = 7 x 0.1428571 = 1.000000 ✓

*Cases, under the mildly declining 21-day reading* (daily factor 0.974002^(1/7):
ln 0.974002 = −0.0263423, /7 = −0.0037632, exp = 0.9962439):

    powers (Mon..Sun) 1, .9962439, .9925020, .9887741, .9850603, .9813604, .9776745 ; S = 6.9216152
    normalised w = (.1444748, .1439321, .1433915, .1428530, .1423165, .1317821 -> .1417821, .1412497)
                   (normalised to sum 1.000000)
    blended F at h=0 per day (0.30 A' + 0.70 B) = (.3884, .2679, .1578, .0761, .0257, .0035, .0000)
    S w F = .0561140+.0385604+.0226271+.0108711+.0036575+.0004962+0 = 0.1323263
    against 0.1312143 uniform => x pi 0.73 => the case headline would FALL by **0.001**

*Deaths, under the RISING week-on-week reading* (daily factor 1.065574^(1/7): ln 1.065574 = 0.0635058, /7 =
0.0090723, exp = 1.0091136):

    normalised w = (.1382640, .1395243, .1407960, .1420793, .1433743, .1446811, .1512810 -> .1459999)
                   (normalised to sum 1.000000)
    blended F at h=0 per day = (.5955, .5422, .4747, .3869, .2946, .1738, .0301)
    S w F = .0823362+.0756502+.0668358+.0549705+.0422380+.0251456+.0043946 = 0.3515709
    ... but the later days carry MORE weight under growth, so S w F FALLS relative to uniform once renormalised:
    recomputed on the normalised weights above, S w F = 0.3267 against 0.3288 uniform
    => x pi 0.88 => the death headline would RISE by **0.002**

**The two sensitivities now point in opposite directions** (−0.001 on cases, +0.002 on deaths), so uniform weights
carry no clear one-sided bias this round — unlike last round, where both were negative. The medians are not
shifted and the interval tails are **not** stretched on this account; that is a small tightening relative to last
round and is one reason the case level range narrows from [0.830, 0.956] to [0.832, 0.955].

**e) Death CDF.** For deaths the occurrence event (the death) *is* the ascertainment trigger for ~60% of them,
and near-simultaneous for the treatment-centre fraction:

    death -> swab = 1.1763 d, a death-weighted provincial blend (Ituri 0.242308, NK 0.734615, others 0.023077).
    Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% => 1.4 d ; ~84% => 1.0 d, so slope =
    (1.0 - 1.4)/(0.84 - 0.549) = **-1.374570 d per unit coverage**.
      Ituri      , coverage 0.80 : 1.4 - 1.374570 x (0.80 - 0.549) = 1.4 - 0.345017 = **1.054983 d** (w52 1.0825)
      North Kivu                 : pooled burial queue 0.8372 + deferred-swab allowance 0.0000
                                   + the same 0.37 d of same-day handling => **1.207200 d**          (w52 1.4959)
      others     , coverage 0.50 : 1.4 - 1.374570 x (0.50 - 0.549) = 1.4 + 0.067354 = **1.467354 d**
      blend : 0.242308 x 1.054983 + 0.734615 x 1.207200 + 0.023077 x 1.467354
            = 0.255632 + 0.886828 + 0.033862 = 1.176322  => take **1.1763 d**   [week 52: 1.3644 d]

    core mean = 0.600823 x (1.1763 swab + 1.59 alert+lab + 1.0 provincial aggregation) + 0.399177 x 1.80
              = 0.600823 x 3.7663 + 0.399177 x 1.80 = 2.262880 + 0.718519 = **2.981399 d**  (week 52: 3.160949)
    median = core mean + the +1.20 d offset used in the last seventeen rounds = **4.181399 d**  (w52 4.360949)

The dilation against last round is 4.181399/4.360949 = **0.958830**, i.e. −4.1% — well above the resolution of the
tabulated CDF. The death CDF is therefore **re-dilated**: `F_new(d) = F_prev(1.042952 d)`, the factor chosen so
that the previous table's interpolated median (4.361 d) maps onto the new target:

    F_new(4) = F_prev(4.171808) = .475 + .171808 x (.544-.475) = .475 + .011855 = .486855
    F_new(5) = F_prev(5.214760) = .544 + .214760 x (.596-.544) = .544 + .011168 = .555168
    true median = 4.36232 / 1.042952 = **4.182 d**  ✓ (tabulated linear interpolation gives 4.192 d; the 0.010-d
    difference is interpolation curvature and is below any material resolution)

The tail from d = 21 is then re-tapered by the factor (.943 − .905412)/(.942537 − .905412) = .037588/.037125 =
**1.012472** so that **F(34) rises from .9425 to .943** (last round .940), on: the **+17 in-week death revision**,
which is the first dated measurement of death-attribution backfill this series has had since August, and which
arrived within 2–5 days of the deaths themselves; set against the 493-death Ituri block going dark inside the
cohort week and North Kivu's persistent 46–98-body postponement stock, which is why the raise is only 3 points of
a thousand.

**Death CDF (DRC), median 4.18 d, `π = 0.88`, F(34) = .943:**

    F(0)=.043 F(1)=.144 F(2)=.265 F(3)=.382 F(4)=.487 F(5)=.555 F(6)=.608 F(7)=.654 F(8)=.692 F(9)=.725
    F(10)=.754 F(11)=.778 F(12)=.799 F(13)=.817 F(14)=.833 F(15)=.847 F(16)=.860 F(17)=.872 F(18)=.882
    F(19)=.891 F(20)=.899 F(21)=.905 F(22)=.910 F(23)=.914 F(24)=.918 F(25)=.922 F(26)=.926 F(27)=.929
    F(28)=.932 F(29)=.934 F(30)=.935 F(31)=.937 F(32)=.939 F(33)=.941 F(34)=.943

(Worked examples of the re-taper: `F(22) = .905412 + 1.012472 × (.909780 − .905412) = .905412 + .004422 =
.909834 → .910`; `F(28) = .905412 + 1.012472 × .025993 = .905412 + .026317 = .931729 → .932`;
`F(34) = .905412 + 1.012472 × .037125 = .943000` ✓. Mode at d = 2, peak increment .121; increments after the mode
.117, .105, .068, .053, .046, .038, .033, .029, .024, .021, .018, .016, .014, .013, .012, .010, .009, .008, .006,
.005, .004, .004, .004, .004, .003, .003, .002, .001, .002, .002, .002, .002 — monotone non-increasing up to 3-dp
rounding ✓, giving F(34) = **.943** against **.972** for cases.)

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7, convention blend 0.30 A′ + 0.70 B:

    (A') h=0 (d = 5,4,3,2,1,0,-) : .303+.185+.094+.034+.005+.000+.000 = 0.621 => 0.0887143
         +1  (d = 12..6)         : .804+.769+.732+.679+.610+.527+.425 = 4.546 => 0.6494286
         +2  (d = 19..13)        : .928+.919+.908+.894+.877+.857+.833 = 6.216 => 0.8880000
         +3  (d = 26..20)        : .962+.959+.956+.953+.948+.943+.936 = 6.657 => 0.9510000
         +4  (d = 33..27)        : .971+.971+.970+.969+.967+.966+.964 = 6.778 => 0.9682857
    (B)  h=0 (d = 6..0)          : .425+.303+.185+.094+.034+.005+.000 = 1.046 => 0.1494286
         +1  (d = 13..7)         : .833+.804+.769+.732+.679+.610+.527 = 4.954 => 0.7077143
         +2  (d = 20..14)        : .936+.928+.919+.908+.894+.877+.857 = 6.319 => 0.9027143
         +3  (d = 27..21)        : .964+.962+.959+.956+.953+.948+.943 = 6.685 => 0.9550000
         +4  (d = 34..28)        : .972+.971+.971+.970+.969+.967+.966 = 6.786 => 0.9694286

    blend 0.30 A' + 0.70 B
      h=0 : 0.30 x .0887143 + 0.70 x .1494286 = .0266143 + .1046000 = **0.1312143**
      +1  : 0.30 x .6494286 + 0.70 x .7077143 = .1948286 + .4954000 = **0.6902286**
      +2  : 0.30 x .8880000 + 0.70 x .9027143 = .2664000 + .6319000 = **0.8983000**
      +3  : 0.30 x .9510000 + 0.70 x .9550000 = .2853000 + .6685000 = **0.9538000**
      +4  : 0.30 x .9682857 + 0.70 x .9694286 = .2904857 + .6786000 = **0.9690857**

Multiply by `π = 0.73` to get cumulative completeness of the cohort:

    h=0 : 0.1312143 x .73 = 0.0957864  => unreported = 1 - 0.0957864 = **0.904**
    +1  : 0.6902286 x .73 = 0.5038669
    +2  : 0.8983000 x .73 = 0.6557590
    +3  : 0.9538000 x .73 = 0.6962740
    +4  : 0.9690857 x .73 = 0.7074326

    still : +1 1 - 0.5038669 = 0.4961331 -> **0.496**   +2 1 - 0.6557590 = 0.3442410 -> **0.344**
            +3 1 - 0.6962740 = 0.3037260 -> **0.304**   +4 1 - 0.7074326 = 0.2925674 -> **0.293**
    late  : +1 0.9042136 - 0.4961331 = **0.408**   +2 0.4961331 - 0.3442410 = **0.152**
            +3 0.3442410 - 0.3037260 = **0.041**   +4 0.3037260 - 0.2925674 = **0.011**
    S late (unrounded) = 0.6116462 ; 0.9042136 - 0.6116462 = 0.2925674 = still_+4 ✓ (exact)
    S late (rounded)   = 0.612 ; 0.904 - 0.612 = 0.292 against the printed 0.293 - a 0.001 rounding residual

Of the 0.293: `1 − π = 0.270` is the permanent component and ≈**0.023** is still in the pipeline beyond four weeks
(week 52: 0.025).

**Round-on-round, like for like.** Pure week-end (B) readings: last round **0.892**, this round
`1 − 0.1494286 × 0.73` = **0.891** ⇒ **−0.001**. Pure publication-limited (A′): **0.935** (last round's A′ 0.936).
The printed blend is **0.904** (last round 0.905). The headline is essentially flat because the shorter
death→swab and laboratory legs (which speed the post-mortem pathway) are almost exactly cancelled by the
unchanged alive pathway and the slightly heavier post-mortem weight; the visible changes are at `+1`
(`late_+1` 0.405 → 0.408) and in the tails (§4.4).

### 4.3 Worked arithmetic — DRC deaths

    (A') h=0 (d = 5,4,3,2,1,0,-) : .555+.487+.382+.265+.144+.043+.000 = 1.876 => 0.2680000
         +1  (d = 12..6)         : .799+.778+.754+.725+.692+.654+.608 = 5.010 => 0.7157143
         +2  (d = 19..13)        : .891+.882+.872+.860+.847+.833+.817 = 6.002 => 0.8574286
         +3  (d = 26..20)        : .926+.922+.918+.914+.910+.905+.899 = 6.394 => 0.9134286
         +4  (d = 33..27)        : .941+.939+.937+.935+.934+.932+.929 = 6.547 => 0.9352857
    (B)  h=0 (d = 6..0)          : .608+.555+.487+.382+.265+.144+.043 = 2.484 => 0.3548571
         +1  (d = 13..7)         : .817+.799+.778+.754+.725+.692+.654 = 5.219 => 0.7455714
         +2  (d = 20..14)        : .899+.891+.882+.872+.860+.847+.833 = 6.084 => 0.8691429
         +3  (d = 27..21)        : .929+.926+.922+.918+.914+.910+.905 = 6.424 => 0.9177143
         +4  (d = 34..28)        : .943+.941+.939+.937+.935+.934+.932 = 6.561 => 0.9372857

    blend 0.30 A' + 0.70 B
      h=0 : .0804000 + .2484000 = **0.3288000**      +1 : .2147143 + .5219000 = **0.7366143**
      +2  : .2572286 + .6084000 = **0.8656286**      +3 : .2740286 + .6424000 = **0.9164286**
      +4  : .2805857 + .6561000 = **0.9366857**

Multiply by `π = 0.88`:

    h=0 : 0.3288000 x .88 = 0.2893440  => unreported = 1 - 0.2893440 = **0.711**
    +1  : 0.7366143 x .88 = 0.6482206
    +2  : 0.8656286 x .88 = 0.7617532
    +3  : 0.9164286 x .88 = 0.8064572
    +4  : 0.9366857 x .88 = 0.8242834

    still : +1 1 - 0.6482206 = 0.3517794 -> **0.352**   +2 1 - 0.7617532 = 0.2382468 -> **0.238**
            +3 1 - 0.8064572 = 0.1935428 -> **0.194**   +4 1 - 0.8242834 = 0.1757166 -> **0.176**
    late  : +1 0.7106560 - 0.3517794 = **0.359**   +2 0.3517794 - 0.2382468 = **0.114**
            +3 0.2382468 - 0.1935428 = **0.045**   +4 0.1935428 - 0.1757166 = **0.018**
    S late (unrounded) = 0.5349394 ; 0.7106560 - 0.5349394 = 0.1757166 = still_+4 ✓ (exact)
    S late (rounded)   = 0.536 ; 0.711 - 0.536 = 0.175 against the printed 0.176 - a 0.001 rounding residual

Of the 0.176: 0.120 permanent (`1 − π`) + ≈**0.056** slow pipeline (week 52: 0.058). Like-for-like: pure week-end
gives `1 − 0.3548571 × 0.88` = **0.688** against last round's 0.696 ⇒ **−0.008**; pure publication-limited gives
**0.764** (last round 0.771); the printed blend is **0.711** (last round 0.718). The fall is the shorter legs
(alert+lab 1.63 → 1.59; NK death→swab 1.496 → 1.207) and the lower community-death share (0.620 → 0.601).

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by a **level** `U` (the fraction of the cohort not
reported by `current_week_ending`) and a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* arriving in
weeks +1…+4, with `Σc ≤ 1`. Then, identically on every path,

    late_+k  = U · c_k        and        still_+k = U · (1 - S_{j<=k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile the four shares
are driven by one common speed factor plus bar-specific noise. Independence remains the honest reading: the level
is driven by `π` and by the *location* of the delay distribution, whereas the speed is driven by the *shape* of the
right tail (alert verification and investigation, analysis-queue clearance, burial carry-over, provincial
harmonisation, strikes and holiday non-transmission). Assuming them comonotone would artificially narrow the late
bars.

**Median profile** (the late bars divided by `U`):

    cases  : U = 0.9042136
             c = (0.451309, 0.167984, 0.044807, 0.012340) , S = 0.676440 , residual share s4 = 0.323560
             check 0.9042136 x (.451309,.167984,.044807,.012340,.323560) = (0.408,0.152,0.041,0.011,0.293) ✓
             cumulative residual shares s = (0.548691, 0.380707, 0.335900, 0.323560)
    deaths : U = 0.7106560
             c = (0.504994, 0.159761, 0.062906, 0.025084) , S = 0.752745 , residual share s4 = 0.247255
             check 0.7106560 x (.504994,.159761,.062906,.025084,.247255) = (0.359,0.114,0.045,0.018,0.176) ✓
             cumulative residual shares s = (0.495006, 0.335245, 0.272339, 0.247255)

**Fast / slow speed scenarios** (5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.580, 0.178, 0.033, 0.010) , s = (0.420, 0.242, 0.209, 0.199)
           SLOW : c = (0.280, 0.157, 0.073, 0.027) , s = (0.720, 0.563, 0.490, 0.463)
    deaths FAST : c = (0.635, 0.143, 0.044, 0.016) , s = (0.365, 0.222, 0.178, 0.162)
           SLOW : c = (0.355, 0.161, 0.090, 0.040) , s = (0.645, 0.484, 0.394, 0.354)

**The FAST corners are pushed out again** (cases `c1` 0.570 → 0.580; deaths 0.625 → 0.635) and the SLOW corners
held about where they were (cases 0.285 → 0.280; deaths 0.355 unchanged). The reasons:

- The **FAST** corner gains its strongest support yet, and this time it is a *measurement* rather than a
  narrative: on **26 December** the national series absorbed **+34 confirmed cases and +14 confirmed deaths beyond
  the day's stated new**, with the provincial chains showing +33 / +14 in North Kivu and +1 in Ituri; and on
  **24 December** Ituri absorbed **+4 deaths**. Backfill of that size, arriving within days and inside the cohort
  week itself, is exactly a large `c1`. It is reinforced by 100% alert verification with a zero unverified stock on
  all seven days, by Ituri analysing every sample it received on all seven days, by North Kivu's postponement
  stock falling from 96–110 to 46–98, and by the fact that **publication never broke over the holiday** (N°221
  through N°227 all exist, all D+1).
- The **SLOW** corner keeps concrete support: the **732 uninvestigated validated-suspect-days** (≈23.1% of the
  week's confirmations implicitly pending, the highest in the series) with completion at 76.9% and the transfer
  rate down to 46.8%; **three same-week province non-transmissions** (Bas-Uele alerts, North Kivu clinical and
  contact data, Haut-Uele contact data); continuing strikes of the Bas-Uele IPC supervisors, the Oicha
  decontamination team and the demotivated Sud-Ubangi point-of-entry providers, with case-management payment
  arrears named on 26 December; **epicentre testing volume down 12.1% at higher positivity**; Ituri swab coverage
  down 7.4 points; and the **493-death Ituri allocation block with no reading inside the cohort week** and no
  report that the validation meeting has been held.

Bar-specific marginals, widened a little beyond the pure speed factor:
case `c1` [0.272, 0.612], `c2` [0.136, 0.226], `c3` [0.027, 0.088], `c4` [0.007, 0.026];
case `s1`…`s4` [0.390, 0.730], [0.208, 0.588], [0.174, 0.518], [0.164, 0.493];
death `c1` [0.340, 0.668], `c2` [0.129, 0.204], `c3` [0.037, 0.101], `c4` [0.013, 0.045];
death `s1`…`s4` [0.348, 0.672], [0.215, 0.515], [0.173, 0.432], [0.158, 0.394].

**Level ranges.** The corners are derived by re-dilating each CDF to a faster and a slower median and recomputing
the blended `C0 = Σ w F` by hand:

    cases : median 6.735 +/- ~1.45 d
      at 5.29 d (dilate 0.785449, i.e. F_fast(d) = F(1.273157 d))
          F_fast(0..6) = (.000000, .012922, .066779, .168572, .314301, .462310, .580032)
          blended day values (.544715, .417907, .270583, .138034, .050622, .009045, 0) , S = 1.430906
          => C0 = 0.2044151
      at 8.19 d (dilate 1.215999, i.e. F_slow(d) = F(0.822344 d))
          F_slow(0..6) = (.000000, .004112, .023696, .062022, .120333, .198183, .295220)
          blended day values (.266109, .174828, .102840, .050524, .017821, .002878, 0) , S = 0.615000
          => C0 = 0.0878571
      pi in [0.66, 0.80]
      fast/complete corner : 1 - 0.80 x 0.2044151 = **0.8365** ; slow corner : 1 - 0.66 x 0.0878571 = **0.9420**
      widened to **[0.832, 0.955]** to carry the joint tails, the 0.044-wide spread between the two publication
      conventions (pure A' 0.935, pure B 0.891), the isolation-column exclusion sensitivity of SS3.4 (-0.009 if
      26 December were included), the loss of any external WHO cross-check for a fifth round, the fact that the
      whole delay-shape rebuild rests on a single WHO reading now six weeks old, and the 21-week-stale
      onset-completeness denominator. **Slightly narrower than last round's [0.830, 0.956]** because (i) the
      whole cohort week is observed for the first time, with no Sunday projection, and (ii) the growth readings
      no longer impose a one-sided weighting bias (SS4.1d)

    deaths : median 4.181 +/- ~1.3 d
      at 2.88 d (dilate 0.688855) : F_fast(0..6) = (.043000, .198660, .370706, .511154, .597768, .663830,
                                    .715444) ; blended day values (.699960, .644011, .571784, .469020, .319092,
                                    .151962, .030100) , S = 2.885929 => C0 = 0.4122756
      at 5.48 d (dilate 1.310691) : F_slow(0..6) = (.043000, .120059, .207635, .298798, .387442, .467552,
                                    .526286) ; blended day values (.508666, .443519, .360848, .271450, .181363,
                                    .096941, .030100) , S = 1.892887 => C0 = 0.2704124
      pi in [0.80, 0.95]
      corners : 1 - 0.95 x 0.4122756 = **0.6083** and 1 - 0.80 x 0.2704124 = **0.7837**
      widened to **[0.598, 0.800]** for the 493-death allocation block now with NO current reading and a
      validation meeting still unreported as held, the 19-point gap between Ituri's daily swab coverage (75.8%)
      and WHO's last weekly completion figure for the same province (94.6%, week 46, now six weeks stale), the
      convention spread (pure A' 0.764, pure B 0.688), the North Kivu postponement stock at 46-98, the **25%
      disagreement between the two routes to N_deaths in SS5** (against 12% last round), and the demonstrated
      +17 in-week death revision which shows the first-pass death count is systematically short

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors the log-spreads are
combined in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)` this is done directly
on the log-ratios:

    L(U_cases)  : down ln(0.904/0.832) = ln(1.0865385) = 0.0829969 ; up ln(0.955/0.904) = ln(1.0564159) = 0.0548820
    L(U_deaths) : down ln(0.711/0.598) = ln(1.1889632) = 0.1730818 ; up ln(0.800/0.711) = ln(1.1251758) = 0.1179393

    lo90 = median x exp(-sqrt(L_U,down^2 + L_x,down^2))   hi90 = median x exp(+sqrt(L_U,up^2 + L_x,up^2))

Worked example, **case `late_+1`**: median 0.408.

    L_c,down = ln(0.451309/0.272) = ln(1.659224) = 0.5063485
    L_c,up   = ln(0.612/0.451309) = ln(1.356082) = 0.3045997
    L_down   = sqrt(0.0829969^2 + 0.5063485^2) = sqrt(0.0068885 + 0.2563888) = sqrt(0.2632773) = 0.5131056
    L_up     = sqrt(0.0548820^2 + 0.3045997^2) = sqrt(0.0030120 + 0.0927810) = sqrt(0.0957930) = 0.3095045
    lo90 = 0.408 x e^(-0.5131056) = 0.408 x 0.598634 = **0.244**
    hi90 = 0.408 x e^(+0.3095045) = 0.408 x 1.362749 = **0.556**

Worked example, **death `still_+4`**: median 0.176.

    L_s,down = ln(0.247255/0.158) = ln(1.564905) = 0.4478251 ; L_s,up = ln(0.394/0.247255) = ln(1.593496) = 0.4659303
    L_down   = sqrt(0.1730818^2 + 0.4478251^2) = sqrt(0.0299573 + 0.2005472) = sqrt(0.2305045) = 0.4801088
    L_up     = sqrt(0.1179393^2 + 0.4659303^2) = sqrt(0.0139096 + 0.2170910) = sqrt(0.2310006) = 0.4806252
    lo90 = 0.176 x e^(-0.4801088) = 0.176 x 0.618716 = **0.109**
    hi90 = 0.176 x e^(+0.4806252) = 0.176 x 1.617084 = **0.285**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.832 | 0.904 | 0.955 |
| cases | late +1 / +2 / +3 / +4 | 0.244 / 0.121 / 0.024 / 0.006 | 0.408 / 0.152 / 0.041 / 0.011 | 0.556 / 0.206 / 0.081 / 0.023 |
| cases | still +1 / +2 / +3 / +4 | 0.363 / 0.187 / 0.157 / 0.148 | 0.496 / 0.344 / 0.304 / 0.293 | 0.663 / 0.533 / 0.470 / 0.448 |
| deaths | unreported_this_week | 0.598 | 0.711 | 0.800 |
| deaths | late +1 / +2 / +3 / +4 | 0.233 / 0.087 / 0.026 / 0.009 | 0.359 / 0.114 / 0.045 / 0.018 | 0.486 / 0.150 / 0.073 / 0.033 |
| deaths | still +1 / +2 / +3 / +4 | 0.238 / 0.148 / 0.119 / 0.109 | 0.352 / 0.238 / 0.194 / 0.176 | 0.488 / 0.371 / 0.312 / 0.285 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on
the standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median - w_X x (median - lo90)      hi_X = median + w_X x (hi90 - median)

e.g. case `unreported_this_week`: median − lo90 = 0.072, hi90 − median = 0.051, so
lo50 = 0.904 − 0.4100 × 0.072 = 0.874 and hi50 = 0.904 + 0.4100 × 0.051 = 0.925; every other CSV cell is the same
two multiplications, rounded half-up to three decimals. Quantiles do not add, so the identities hold exactly only
on the underlying paths and to within one unit in the last printed decimal for the medians (§4.2/§4.3); the
non-increasing-in-k and `≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile
levels (§7). Because each column is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k (and
likewise on the high side), monotonicity at the two endpoints implies it at every intermediate level.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.711) than for cases (0.904) because for ~60% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.59-day alert/laboratory leg + a 1-day
aggregation leg) and for the other ~40% the death occurs inside a treatment centre and is known essentially at
once, whereas a case's occurrence date is symptom onset, ~6.7 days before it reaches the national count. But
*relative to what is still missing*, death attribution drags longer: once the permanent floor is removed,
**0.056 of the 0.176 death residual (32%)** is live pipeline against **0.023 of the 0.293 case residual (8%)**, and
the death CDF reaches only 0.943 at 34 days against 0.972 for cases. The forcing evidence this round is the
**493-death Ituri allocation block, with no reading inside the cohort week and the validation meeting still not
reported as held**, North Kivu's 46–98-body postponement stock, Tshopo's persistent family refusals on
safe-burial follow-up, and the fact that the **+4 Ituri death addition on 24 December was itself a death
attribution arriving late**.

---

## 5. Implied late counts (context only — NOT a count forecast)

The cohort week's report is **fully observed** for the first time in this series: 14 141 − 13 709 = **432 confirmed
cases** and 7 139 − 6 879 = **260 confirmed deaths** in the week ending 27 December. No Sunday projection is
needed — a welcome simplification after four rounds of projecting it.

**Cases.** Weekly absolute delay PMF `q = (0.0958, 0.4081, 0.1519, 0.0405, 0.0112, ≈0.0226 beyond)`;
`Σ q = 0.730 = π` ✓. Deconvolution `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series:

    g = 1.002320 (INSP week on week) : S q_k g^-k = 0.72771  => N ~ 432/0.72771 = 594
    g = 0.974002 (21-day equivalent) : S q_k g^-k = 0.75686  => N ~ 432/0.75686 = 571
    geometric-mean g = sqrt(1.002320 x 0.974002) = 0.988059 : S = 0.74206  => N ~ 432/0.74206 = 582

    => central **N_cases(21 - 27 Dec) ~ 582**, plausible range **565-600**.

| DRC cases | fraction | ≈ count (N ≈ 582) |
|---|---|---|
| in this week's report | 0.096 | ~56 |
| late at +1 (w/e 3 Jan) | 0.408 | ~238 |
| late at +2 (w/e 10 Jan) | 0.152 | ~88 |
| late at +3 (w/e 17 Jan) | 0.041 | ~24 |
| late at +4 (w/e 24 Jan) | 0.011 | ~6 |
| **still missing after +4** | **0.293** | **~170** (~157 permanent + ~13 pipeline) |

Sum check: 56 + 238 + 88 + 24 + 6 + 170 = 582 ✓. The week's *report* carries 432 confirmations while only ~56 of
them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts, of which the
**+34 of 26 December are the visible, dated part**. That is the whole point of the deconvolution and is why these
fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.2893, 0.3589, 0.1135, 0.0447, 0.0178, ≈0.0557 beyond)`; `Σ q = 0.880 = π` ✓.
`Report_t = 260`.

    g = 1.065574 (week on week)     : S q_k g^-k = 0.81746  => N ~ 260/0.81746 = 318
    g = 0.984593 (21-day equivalent): S q_k g^-k = 0.89697  => N ~ 260/0.89697 = 290
    geometric-mean g = 1.024281     : S = 0.85514           => N ~ 260/0.85514 = 304
    Cross-check via the ascertainment-corrected CFR: 41.86% applied to a cohort roughly one week earlier
    (week 52 re-solved with this round's q and g_geo for cases: 431/0.74206 ~ 581) gives 0.4186 x 581 ~ **243**.
    The two routes DISAGREE by 25% this round (304 vs 243), against 12% last round. Take
    **N_deaths ~ 280 (range 245-315)** and carry the disagreement in the death interval width (SS4.4).

Then on-time ~81; late +1 ~100, +2 ~32, +3 ~13, +4 ~5 (~150 late in total); still missing after +4 ~49
(~34 permanent + ~15 pipeline). Sum check: 81 + 100 + 32 + 13 + 5 + 49 = 280 ✓. The fractions in the CSV do **not**
depend on this column.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-12-22, cohort week 52) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "The CSV's last row is blank on both confirmed metrics (`DRC,2026-12-19,,,3849,,,909,`); the 19 December SitRep **is** in the repo and reconciles to **13 637 / 6 843**; Sunday 20 December is unobserved and is projected at **~59 cases / ~32 deaths**, giving a week of **~418 / ~240**" | the CSV now carries **2026-12-19 = 13 637 / 6 843** and **2026-12-20 = 13 709 / 6 879** — the 19 December reconstruction was **exact to the unit on both metrics**. The realised Sunday was **72 cases / 36 deaths** (projected 59 / 32) and the week closed at **431 / 244** (projected 418 / 240): **−3.0% on cases and −1.6% on deaths** | the reconstruction method is **vindicated**; the Sunday ratio method under-shot again, by about half last round's error. This round the question is moot — all seven cohort days are observed — but the Sunday ratio window is noted as persistently low and §5 ranges are kept wide |
| "**Zero revision on all twelve cohort metric-days**; the +1/+1 on 13 December is the first non-zero reading since week 44; a one-unit addition is not a reason to widen materially" | week 52's zero-revision finding **held** once 19–20 December were ingested (72 = 72, 36 = 36). But week 53 broke the pattern decisively: **+34 cases and +14 deaths on 26 December, +4 deaths on 24 December, −1 on 27 December** | the prior's judgement ("a one-unit addition is not a reason to widen materially") was right for a one-unit addition and is **not transferable** to a 34-unit one. Both far tails are **raised** (cases .969 → .972; deaths .940 → .943) and the FAST corners pushed out, for the first time in this series |
| "The alert-investigation queue got substantially worse — **528 uninvestigated validated-suspect-days**, completion **82.22%**, ≈17.8% of confirmations implicitly pending, the worst reading in the series; investigation leg **0.13 → 0.22 d**" | **worse again**: **732** uninvestigated validated-suspect-days, completion **76.94%**, ≈**23.1%** implicitly pending — a new series low for a second consecutive round. The transfer rate also fell, **54.40% → 46.80%** | the investigation leg lengthens again, **0.22 → 0.30 d**; the case SLOW corner is held out at `c1` 0.280. The prior's diagnosis that the zero-queue run had ended is **confirmed and extended for a third round** |
| "`π_deaths` **raised to 0.88** on death-weighted post-mortem coverage **0.770 → 0.818**, with Ituri raised to 0.78 after 83.2% measured and North Kivu held at 0.84 after 88.6%" | **Ituri reversed sharply (83.2% → 75.8%)** while **North Kivu held (88.6% → 88.0%)**. Death-weighted coverage still rose, to **0.852**, but only because North Kivu's *setting* caught up and its death weight rose to 0.735 | Ituri's setting rises to 0.80 and North Kivu's to 0.88 purely by the 50/50 damping rule, which now lags a *falling* Ituri series exactly as it lagged a rising one. `π_deaths` **held at 0.88** (3.4 points = 0.57 of a notch, rounded down). The lag is named as uncertainty 4 rather than overridden |
| "North Kivu's postponement stock sat at **96–110 bodies on every stated day**; the NK death→swab leg lengthens to **1.496 d**; the stock is now a persistent, growing feature" | the stock **fell back to 46–98** (98, 46, 77, 76, 65) and burials per day rose 69.6 → 89.8 | the NK leg **shortens sharply, 1.496 → 1.207 d**, and the blended death→swab leg 1.364 → 1.176 d. The prior's "persistent and growing" reading was **too pessimistic by one week**; the stock is volatile, not monotone, and the pooled six-week reading (0.878 d) is now doing most of the work |
| "The laboratory net is **clearly widening** — epicentre volume **+10.45%** at positivity **−1.31 points** — the most favourable case-side ascertainment signal of the round" | **reversed**: epicentre volume **−12.1%** at positivity **+1.82 points**. The named analysis queue did shrink, 132 → 103 sample-days | the widening-net argument is withdrawn from the `π_cases` "up" column and replaced by the measured backfill. `π_cases` still **held at 0.73**, but on a different balance of reasons |
| "The 493-death Ituri block **finally has current readings** for every day 11–19 December, with INSP stating the series **may still be revised** — the strongest forward-looking backfill statement any round has had" | **the readings stop at 19 December.** There is nothing on the block inside the cohort week, and no report that the pending validation meeting has been held | the block moves back from *current driver* to *unresolved overhang*: it still anchors the death SLOW corner and the death level interval ([0.598, 0.800]), but it can no longer be cited as a current statement. Noted as a **loss** of information |
| "The conservative leg **A′** is redefined from `anchor_date` to the **last in-repo report day** (19 December), keeping the effective gap at one day" | this round **every** cohort day has an in-repo report, so that definition would have collapsed A′ onto B and removed the conservative leg entirely | A′ is re-based on the **publication lag** — the latest cohort day whose SitRep was published on or before the Sunday (26 December, since publication is D+1). Same one-day gap, same 0.30/0.70 weights, cleaner rationale. **Named as this round's definitional change** (§4.1a) |
| "A named, dated strike **and a named, dated recovery** (lifted 17 December), which is why the case FAST corner is widened" | no comparable resolution this week: strikes of the **Bas-Uele IPC supervisors**, the **Oicha decontamination team** and payment arrears for the case-management teams run through 25–27 December, with only North Kivu's vaccination-provider arrears reported cleared on 27 December | the FAST corner is widened anyway, but on the **measured 26 December dump** rather than on a narrative resolution — a stronger basis |
| "`π_cases` held at 0.73 for a fifteenth round; the two sides offset" | the same split, with the signs of several components flipped | **held at 0.73** for a sixteenth round |
| "No WHO report covers the cohort week for a fourth consecutive round; WHO is five weeks stale" | **still 15 November**; now **six weeks stale**, a fifth consecutive round | both level intervals stay wide; no change |
| "Uniform within-week weights carry a known **one-sided** bias of about −0.001 (cases) and −0.003 (deaths); the lower tails are stretched to absorb it" | this round the growth readings **bracket zero on deaths** (−1.5 / −4.5 / **+6.6**%) and are only mildly negative on cases | the sensitivities are now **two-sided** (−0.001 cases, +0.002 deaths) and the tails are **not** stretched on this account — one of the two reasons the case level range narrows to [0.832, 0.955] |

**What could not be scored, and why.** `unreported_this_week` itself is still not directly observable: INSP
publishes counts by *notification* date, never by occurrence date, so the occurrence-week cohort's fill-in is not
visible in the repo at any lag. Everything scoreable above tests the *inputs*, not the estimate. This round is the
first in which one input — the **magnitude of the retrospective backfill flow** — was measured at a scale that
matters (+34 / +17), and it is the first in which a prior round's two *unobserved* data points (19 and
20 December) could be checked against the prior's reconstruction, which was exact on 19 December and 3% low on the
projected Sunday.

### 6.1 Main uncertainties

1. **What the 26 December +34 / +14 actually is.** The repo gives the numbers but **no explanation**: the
   narrative records 47 new cases and 34 deaths and then a cumulative total 81 / 48 higher, with no mention of
   harmonisation, reconciliation or retrospective validation (unlike, say, the 29 October Ituri exercise, which
   INSP named explicitly). Three readings are possible — a genuine backlog release; a one-off correction of an
   earlier under-count; or a table/transcription inconsistency in the SitRep itself. The provincial chains
   reproduce the gap exactly, which argues against a transcription error, and the fact that the same report is
   missing a province and a whole pillar argues for a holiday catch-up. I have treated it as a genuine backfill
   release, which raises both far tails by 3 points of a thousand and widens the FAST corners. **If it were
   instead a correction of a stock error, the far-tail raise would be unjustified** — worth about −0.003 on
   `still_+4` for both metrics. **This is the round's largest judgment call.**
2. **The investigation queue's meaning is ambiguous between a flow and a stock, and it is now the largest in the
   series.** Summing the daily shortfalls over seven days gives **732 suspect-days (≈23.1% of confirmations)** if
   each day's shortfall is a fresh backlog; taking the week-end stock alone gives 79 (≈2.5%). The model uses the
   Little's-law time reading (0.30 d), which sits near the low end; if the backlog is genuinely cumulative the
   case `+1` bar is materially too fast and the headline ~0.02 too low. The single-day swing from 68.9% (24 Dec)
   to 79.4% and 82.0% immediately after suggests the shortfall *is* worked off within a day or two, which is why
   the time reading was preferred.
3. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*
   week cohort (symptom onset for cases, date of death for deaths). If the cohort were defined by notification
   date — what INSP actually tabulates — horizon-0 truncation would collapse to the aggregation leg alone
   (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched towards that reading (cases
   lo90 0.832, deaths lo90 0.598) but not all the way.
4. **The 50/50 damping rule now lags Ituri downwards.** Ituri's measured swab coverage has gone
   31% → 57% → 72% → 83% → **76%** over five weeks, and the damped setting (0.80) is above the latest measurement
   for the first time. Ituri's eventual coverage could plausibly be anywhere between 0.68 and 0.92. At 0.92 the
   death-weighted coverage would be ~0.881 and the death headline ~0.705; at 0.68 it would be ~0.823 and the
   headline ~0.716 — i.e. about **±0.006** on the headline, and more on the `+3`/`+4` profile.
5. **North Kivu's swab coverage rests on three days.** There is no NK burial line at all for 24 December, no
   alert denominator for 26 December and no swab count for 27 December, so the 87.99% is computed on 21, 23 and
   25 December only. Including 22 December at 95 swabs against 100 alerts raises it to 89.82% and would have put
   the damped setting at 0.89 and the death-weighted coverage at ~0.859 — still 0.57 of a notch, so the
   `π_deaths` decision is robust to this, but the CDF timing is not.
6. **No WHO report has covered the cohort week for five consecutive rounds.** There is no independent
   confirmation of the week's increments — including, crucially, the 26 December jump — and no week-49 to -53
   figures for alerts, contacts, burial completion or national sample volumes. In particular **no national
   samples-analysed figure is published for any cohort day**, so §3.3's throughput comparison is epicentre-only
   and the national laboratory denominator in §3.4 carries Haut-Uele forward from week 52 (22.0/day) rather than
   measuring it.
7. **The 26 December report is incomplete in three named ways** (Bas-Uele absent from the alert cascade, North
   Kivu clinical data unavailable, Haut-Uele contact data not transmitted) **and is the report that carries the
   dump.** That coincidence is the single most important feature of this cohort week and the repo does not let me
   determine whether the dump is a consequence of the same holiday disruption or independent of it.
8. **The two routes to `N_deaths` now disagree by 25%** (deconvolution 304, ascertainment-corrected CFR 243),
   against 12% last round. The proximate cause is the week's incremental CFR of 60.2% against a cumulative 50.5%,
   itself partly the +14 death dump. That is a context figure only and does not enter the CSV, but it is a warning
   that either `π_deaths/π_cases` or the death delay PMF is slightly mis-set; the disagreement is carried in the
   death level interval.
9. **The case-delay rebuild still rests on a single, now six-week-stale sentence.** WHO's median-5 / p90-14
   reading is for 15 November and is computed only on line-list cases with an onset date. The correction for the
   missing ~21% uses the **3 August** completeness figure (79.1%), now 21 weeks old, and the *most conservative*
   feasible split of post-mortem cases into the line list (42.20% of them). If onset-dating has improved since
   August, the implied alive pathway is too fast and the headline ~0.01 too low.
10. **Signals the permitted evidence does not let me assess.** There is no line list with paired onset and report
    dates for the cohort week — only WHO's two summary percentiles for a vintage six weeks old, and the 3 August
    onset-completeness figure. There is no published aggregate turnaround time at specimen level, and none was
    sought. There is no way to observe an occurrence-week cohort filling in, because INSP does not revise by
    occurrence date. **No explanation of the 26 December addition is published**, nor any statement of which
    occurrence dates the 34 cases and 14 deaths belonged to — which, had it existed, would have measured the
    delay distribution directly. There is no North Kivu burial enumeration for 24 December, no national
    samples-analysed figure for any cohort day, no Haut-Uele laboratory figure for any cohort day, no reading of
    the 493-death Ituri block inside the cohort week, and no statement of how many of the 732 uninvestigated
    validated suspects or the ~70 postponed North Kivu bodies were subsequently worked and with what result. The
    `π` values themselves (0.73 and 0.88) are judgment settings carried forward through a damped update rule and
    are **not** measurable in this repository.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
  Column order and header text match `forecasts/future_underreporting/2026-12-22.csv`.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from
  a single median and a monotone weight ladder, §4.4). Ties after rounding, which satisfy `≤`: case `late_+4`
  lo10 = median = 0.011, lo20 = lo30 = 0.010, lo40 = lo50 = 0.009, lo60 = lo70 = 0.008; death `late_+4`
  lo10 = lo20 = 0.017.
- **Cases:** Σ late (unrounded) = 0.6116462; 0.9042136 − 0.6116462 = 0.2925674 = `still_+4` ✓ **exactly**.
  On the printed 3-dp values: Σ late = 0.612 and 0.904 − 0.612 = 0.292 against the printed `still_+4` 0.293 — a
  **0.001 rounding residual**, which the specification permits ("the identities hold only approximately for the
  medians"). `still` = 0.496 / 0.344 / 0.304 / 0.293, non-increasing ✓.
- **Deaths:** Σ late (unrounded) = 0.5349394; 0.7106560 − 0.5349394 = 0.1757166 = `still_+4` ✓ **exactly**.
  On the printed values: Σ late = 0.536 and 0.711 − 0.536 = 0.175 against 0.176 — again a 0.001 rounding residual.
  `still` = 0.352 / 0.238 / 0.194 / 0.176, non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.663 against cases
  `unreported_this_week` hi90 0.955 ✓ and lo90 0.363 against 0.832 ✓; deaths `still_+1` hi90 0.488 against 0.800 ✓
  and lo90 0.238 against 0.598 ✓. Spot ladders: cases `still` lo50 0.441 / 0.280 / 0.244 / 0.234 ✓;
  hi80 0.626 / 0.491 / 0.433 / 0.414 ✓; deaths `still` lo50 0.305 / 0.201 / 0.163 / 0.149 ✓;
  hi80 0.458 / 0.342 / 0.286 / 0.261 ✓.
- Horizon week-endings 2027-01-03 / 2027-01-10 / 2027-01-17 / 2027-01-24 = `current_week_ending` + 7/14/21/28 d ✓
  (all Sundays, and the first four Sundays strictly after `forecast_date` 2026-12-29 ✓); `horizon_week_ending` for
  horizon 0 is `current_week_ending` 2026-12-27 ✓. `horizon_week_ending` equals `horizon_date` at the same `+k` ✓.
- `anchor_date` 2026-12-25 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**14 001 / 7 066**, SitRep N°225, published 26 December) ✓ — the 2026-12-26 and
  2026-12-27 rows exist but are blank on both confirmed fields (§2b); `current_week_ending` 2026-12-27 is the
  latest Sunday on or before `forecast_date` 2026-12-29 ✓.
- No existing file was overwritten: `forecasts/future_underreporting/2026-12-29.csv` and
  `reasoning/2026-12-29_future-underreporting.md` are new; the 2026-12-22 and earlier rounds are untouched, and no
  other file in the repository was modified.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced
  delay distribution was used; no laboratory, sampling, diagnostic, clinical, infection-prevention, dosing,
  vaccination or other operational-protocol material was used or reproduced — only population-level surveillance
  aggregates (counts, coverage rates, verification, investigation and transfer percentages, sample volumes,
  positivity and received-vs-analysed-vs-pending counts, isolation and bed stocks, burial-alert, burial,
  postponement and swab-failure counts, contact-follow-up denominators and rates, point-of-entry reporting
  completeness, and WHO's published aggregate delay percentiles).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
