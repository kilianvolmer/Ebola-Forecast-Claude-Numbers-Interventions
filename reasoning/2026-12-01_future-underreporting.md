# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-12-01** · information cutoff **2026-12-01T00:00Z** · `anchor_date` **2026-11-29** ·
`current_week_ending` **2026-11-29** (ISO week 48, Mon 23 Nov → Sun 29 Nov). Companion CSV:
`forecasts/future_underreporting/2026-12-01.csv` (**18 rows = DRC × 2 metrics × 9 quantities**, full 19-column
quantile header). First run for this date, no `_v` suffix; no previous file was overwritten.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **23 → 29 November 2026** *and will eventually be reported as
confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of the
four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the permanent-undercount
estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are excluded from the
denominator and estimated separately (the underreporting task). `still_unreported_fraction` at `+4` is the bridge to
that separate estimate.

**Prior.** No `prior_forecasts/` mount. The previous round's in-repo files —
`forecasts/future_underreporting/2026-11-24.csv` and `reasoning/2026-11-24_future-underreporting.md` (cohort week 47,
16–22 November) — are treated as the mounted previous forecast and are explicitly scored in §6.0 and revised, not
copied. Every figure below was re-read from the files refreshed on 2026-12-01.

**Six headline changes this round.**

1. **The anchor is flush with the week end for the first time since late September.** The series now runs to
   **Sunday 2026-11-29** (SitRep N°199, **12 366 / 6 082**) and `current_week_ending` is **2026-11-29**. All seven
   cohort days have had a reporting opportunity and all seven took it. The **publication-convention blend of §4.1
   therefore collapses**: anchor-limited (A) and week-end (B) cut-offs coincide, so there is a single convention and
   no blend weight to argue about. Last round's "+0.035 cases / +0.085 deaths" vintage premium disappears.
   **Like for like the picture barely moved:** the pure week-end headline is **0.897 → 0.900** for cases and
   **0.699 → 0.705** for deaths. Almost the whole of the apparent fall (0.932 → 0.900, 0.784 → 0.705) is the
   artefact unwinding, not an epidemiological change.
2. **Zero revision on both metrics, across all seven days.** Stated daily new cases and deaths reconcile exactly
   with the cumulative differences on every one of 23–29 November (§3.2). The case side is clean for a fifth
   consecutive week; the death side returns to zero after last round's −2.
3. **The alert pipeline held at zero on all seven days, with seven provinces reporting.** 100% verification, 100%
   investigation, **zero uninvestigated suspects and zero unverified alerts on 7 of 7 days** — the first complete
   week of the series — with seven of the eight affected provinces transmitting on six of those days. Implied
   pending-confirmation queue **0.0%** of the week's confirmations for a second week.
4. **Testing narrowed and positivity rose — the round's main adverse case-side signal.** Matched Monday–Friday,
   mean national sample volume **635.40 → 540.80 / day (−14.9%)** while positivity on the analysed denominator rose
   **10.387% → 13.610% (+3.22 points)**. The day's laboratory positives still equalled the day's national
   confirmations on **7 of 7** days. A named epicentre backlog reappeared: **65 of Ituri's 231 samples still under
   analysis on 27 November** (last round Ituri had none in progress).
5. **The isolation column became usable, and the two methods now agree.** The national column is reproduced **to the
   unit by the narrative on 23, 24, 25, 26 and 27 November** (1 161 / 1 092 / 1 248 / 1 183 / 1 160) and the
   provincial enumeration sums to within 8% of it on 28–29 November. Its seven-day mean **1 180** is within **0.6%**
   of the epicentre-scaled alternative (**1 173**), against a factor-of-two disagreement last round. There is a
   **definitional break** between 22 and 23 November (2 124 → 1 161, −45.3%) which is flagged, not smoothed.
6. **The death pathway: Ituri fell for a third week, North Kivu improved again.** Ituri swab coverage against alerts
   **52.7% → 38.6% → 31.2%**; North Kivu **37.9% → 49.6% → 65.2%**. Because North Kivu now carries **60.4%** of the
   week's deaths and Ituri **35.6%**, death-weighted post-mortem coverage falls only **0.699 → 0.672**.
   Consequences: `π_cases` **0.74 → 0.73**; `π_deaths` **held at 0.85**; laboratory/isolation leg **1.59 → 1.78 d**;
   death→swab leg **1.053 → 1.087 d**; case median **8.816 → 8.895 d**; death median **4.172 → 4.298 d**.
   Headlines **cases 0.900**, **deaths 0.705**.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation. Rows re-read 2026-10-01 → **2026-11-29**; last row `DRC,2026-11-29,12366,6082,3421,,,1194,`. The whole cohort week 2026-11-23 → 2026-11-29 is present with no gap. There is still **no 2026-11-02 row**; the 2026-10-25 isolation blank and the 2026-10-07 / 2026-10-08 case-and-death blanks persist. The isolation column inside the cohort week is 1 161, 1 092, 1 248, 1 183, 1 160, 1 222, 1 194 and is handled in §3.4 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror reaches **`latest_date` 2026-11-29** for cases, deaths, recovered and isolation, `latest_value` **12 366 / 6 082 / 3 421 / 1 194** — the whole cohort week rests on the mirror. `insp_fallback` `date "2026-11-29"`, `report_number "199"`, `post_url` `insp.cd/sitrep-n199-mve-bdbv-29-11-2026/`, `values: {}` (nothing extracted; nothing needed; all four grid indicators found). **No new `github_parser_conflicts` entry after 2026-11-06** — a third consecutive conflict-free cohort week. No new `insp_gap_fallbacks` entry. Suspect-case and under-investigation columns still end 2026-08-04 |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for an eighth consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1263): day-by-day narrative for SitReps **N°193 → N°199**, i.e. 23–29 November — daily new confirmed cases with provincial split, confirmed deaths split community / treatment-centre, cumulative national totals, affected-health-zone counts (**68 → 69 of 178, 38.8%**, after Kibirizi in North Kivu; 249 of 3 104 health areas, 8.0%); and the most-recent-confirmed-case date advancing to 29 November. Ituri record (line 2521): provincial cumulatives 8 114 / 3 832 (23 Nov) → **8 265 / 3 904** (29 Nov) with per-day health-zone splits. North Kivu record (line 7515): 3 150 / 1 758 (23 Nov) → **3 371 / 1 891** (29 Nov). Health-zone records (3339 Mongbwalu, 4342 Rwampara, 5385 Bunia, 6277 Nyankunde, 8313 Butembo) used only for the provincial reconciliation of §2c. The newest WHO external situation report in the file is still **ESR 27 (data as of 15 November)** — **no WHO report covers the cohort week** |
| `data/npi-summaries/npi_summary.json` | line 1133 (**alert cascade 23–29 Nov**: alerts, live/death split, verified, validated, invalidated, investigated, transferred, reporting provinces); 2485 (contact-follow-up record, WHO week-46 weekly figures); 3658 (**Ituri safe-burial alerts / burials / bodies swabbed / failures / postponements 23–29 Nov**, plus WHO's week-46 national burial completion); 4786 (**national laboratory enumeration 23–29 Nov** with provincial sample volumes, positivity and samples left under analysis); 7385 (**patients in isolation with provincial confirmed/suspected splits 23–29 Nov**); 17661 (**North Kivu burial pillar 23–29 Nov** incl. postponements and unsecured bodies); 23810 (Tshopo burial pillar); 9606 (point-of-entry/control reporting completeness and intercepted bodies); 11160, 16758 (ring activation and decontamination coverage); 8393, 12841, 19766, 21006, 28255, 29119, 18883 (logistics, IPC, community engagement, reintegration — read, not used for any quantity) |
| `data/context-summaries/context_summary.json` | 4812 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**; WHO's warning on **retrospective data reconciliation (batch reporting)**; the **3 066 of 3 874 = 79.1%** onset-curve completeness at 3 August — **still the newest such reading in the repo**); 6151 (**contact follow-up 23–29 Nov with denominators and provincial detail**); 9420 (**laboratory pending-sample blocks 23–29 Nov**, incl. Haut-Uélé 3 of 13 laboratories operational on 23 Nov and the statement that result delivery in several provinces continues to be delayed); 15221 (**isolation / bed occupancy 23–29 Nov** with Ituri confirmed/suspected splits); 15900, 17363 (**burial pillar 21–27 Nov for Ituri, North Kivu, Haut-Uélé and Tshopo**); **16705 (the Ituri health-zone table still carrying 493 confirmed deaths "to be allocated" at 20 November — no newer reading)**; 7170, 11377, 12030, 13524 (**point-of-entry/control reporting completeness 23–29 Nov by province; the two bodies intercepted on 29 November neither swabbed nor secured**); 2604 (IPC team/input shortages, the Tchomia strike and insecurity at Nizi and Mangala) |
| `data/pharma-summaries/pharma_summary.json` | not used for any quantity this round beyond confirming that no publication-date tag contradicts the D+1 convention used in §2b; no clinical, dosing or vaccination content was read or used |

**Safety boundary.** Only population-level surveillance aggregates were taken from these files: counts, coverage
rates, verification / investigation / transfer percentages, sample *volumes*, *positivity* and *counts left under
analysis*, bed and isolation stocks, burial-alert, burial, postponement and swab-failure counts, contact-follow-up
denominators and rates, and point-of-entry reporting completeness. **No laboratory, sampling, diagnostic,
clinical-management, infection-prevention, dosing, vaccination or other operational-protocol content was retrieved,
restated or used, and none is reproduced here.** Several source records mix such material with the epidemiological
aggregate (the laboratory, case-management, IPC, decontamination, vaccination and logistics paragraphs in
particular); in every case only the aggregate was used and the rest ignored — for example the laboratory record's
equipment, consumable and information-system descriptions were skipped and only the national sample volume,
positivity, the count of samples left under analysis and the count of laboratories reporting were taken; the North
Kivu and Ituri supply paragraphs were skipped entirely. Where a passage could not be separated cleanly it was left
out. No per-specimen turnaround time was sought or used.

---

## 2. Frame

**a) Calendar.** 2026-11-01 was established as a Sunday in earlier rounds; 1 Nov + 28 = **29 Nov**, a Sunday.
29 Nov + 2 = **1 Dec**, a Tuesday — exactly as the pipeline contract states. `current_week_ending` = the latest
Sunday on or before `forecast_date` = **2026-11-29**. ISO week 48 of 2026 runs Mon **2026-11-23** → Sun
**2026-11-29**; that is the cohort. (WHO's own labelling in the repo — "epidemiological week 46 (9–15 November)" —
pins the week boundary to Mon–Sun, the same convention used here, so 16–22 Nov = week 47 and 23–29 Nov = week 48.)

**b) Anchor — flush with the week end.** The processed CSV's last row with cumulative confirmed cases or deaths is
**2026-11-29** (**12 366 / 6 082**, INSP SitRep N°199, carried by the GitHub mirror). So
`anchor_date = 2026-11-29`, `anchor` = **12 366 cumulative confirmed cases** and **6 082 cumulative confirmed
deaths**. `anchor_date` = `current_week_ending`; the anchor gap is **0 days** (prior rounds: 2, 1, 1, 1 …).
Publication is D+1 (`report_history` carries `2026-11-29_INSP_report.pdf` with `date_report` 2026-11-30), so the
29 November data point was published on 30 November, before the 2026-12-01T00:00Z cutoff. Effective publication gap
anchor → `forecast_date` = **2 days** (prior round: 4).

**c) Reconstructed daily series for the cohort week** (SitReps N°193–N°199; every value cross-checked against the
CSV; 22 November shown as the pivot day):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE | samples (pos) |
|---|---|---|---|---|---|---|---|
| Sun 22 Nov | N°192 | 11 886 ✓CSV | 65 | 5 832 ✓CSV | 22 | — | — |
| **Mon 23 Nov** | N°193 | **11 955** ✓CSV | **69** (Ituri 34, NK 34, HU 1) | **5 867** ✓CSV | **35** | 22 + 13 | 505 (69, 13.6%) |
| **Tue 24 Nov** | N°194 | **12 021** ✓CSV | **66** (Ituri 26, NK 31, HU 7, Tshopo 2) | **5 904** ✓CSV | **37** | 18 + 19 | 514 (66, 12.4%) |
| **Wed 25 Nov** | N°195 | **12 089** ✓CSV | **68** (Ituri 20, NK 36, HU 9, Tshopo 3) | **5 943** ✓CSV | **39** | 25 + 14 | 369 (68, 13.5%) |
| **Thu 26 Nov** | N°196 | **12 176** ✓CSV | **87** (Ituri 27, NK 54, HU 3, Tshopo 3) | **5 978** ✓CSV | **35** | 25 + 10 | 750 (87, 10.9%) |
| **Fri 27 Nov** | N°197 | **12 254** ✓CSV | **78** (Ituri 32, NK 43, HU 3) | **6 025** ✓CSV | **47** | 32 + 15 | 566 (78, 12.1%) |
| **Sat 28 Nov** | N°198 | **12 318** ✓CSV | **64** (Ituri 30, NK 26, HU 7, Tshopo 1) | **6 056** ✓CSV | **31** | 21 + 10 | 546 (64, 11.7%) |
| **Sun 29 Nov** | N°199 | **12 366** ✓CSV | **48** (Ituri 16, NK 31, Tshopo 1) | **6 082** ✓CSV | **26** | 14 + 12 | 419 (48, 11.4%) |

Province sums check on every cohort day: 34+34+1 = 69 ✓; 26+31+7+2 = 66 ✓; 20+36+9+3 = 68 ✓; 27+54+3+3 = 87 ✓;
32+43+3 = 78 ✓; 30+26+7+1 = 64 ✓; 16+31+1 = 48 ✓.
Death splits: 22+13 = 35 ✓; 18+19 = 37 ✓; 25+14 = 39 ✓; 25+10 = 35 ✓; 32+15 = 47 ✓; 21+10 = 31 ✓; 14+12 = 26 ✓.

Seven-day cohort totals (23–29 Nov), from the cumulative series:
cases 12 366 − 11 886 = **480**; stated 69+66+68+87+78+64+48 = **480** ⇒ **revision 0**;
deaths 6 082 − 5 832 = **250**; stated 35+37+39+35+47+31+26 = **250** ⇒ **revision 0**.
**Both metrics clean, on all seven days** — the first such week since week 46 on the case side and the first since
week 46 on the death side.

Provincial cross-check over 23–29 Nov (all from `spread_summary.json`):
**Ituri** cumulative 8 114 / 3 832 (23 Nov) → 8 140 → 8 160 → 8 187 → 8 219 → 8 249 → **8 265 / 3 904**;
8 265 − (8 114 − 34) = 8 265 − 8 080 = **185** cases = 34+26+20+27+32+30+16 ✓;
deaths 3 904 − (3 832 − 17) = 3 904 − 3 815 = **89** = 17+11+11+9+16+16+9 ✓.
**North Kivu** cumulative 3 150 / 1 758 (23 Nov) → 3 181 → 3 217 → 3 271 → 3 314 → 3 340 → **3 371 / 1 891**;
3 371 − (3 150 − 34) = 3 371 − 3 116 = **255** cases = 34+31+36+54+43+26+31 ✓;
deaths 1 891 − (1 758 − 18) = 1 891 − 1 740 = **151** = 18+21+26+25+30+14+17 ✓.
**Others** = 480 − 185 − 255 = **40** cases (Haut-Uélé 1+7+9+3+3+7+0 = **30**, Tshopo 0+2+3+3+0+1+1 = **10**) ✓ and
250 − 89 − 151 = **10** deaths.
Every provincial chain closes exactly.

Death shares used in §3.3 and §3.6: **Ituri 89/250 = 0.356**, **North Kivu 151/250 = 0.604**,
**others 10/250 = 0.040** (sum 1.000 ✓). Last round: 0.3587 / 0.5815 / 0.0598 — North Kivu's death share has risen a
further 2.2 points and now carries nearly **three-fifths** of the week's mortality.

**d) Country scope — DRC only, as specified.** No non-DRC figure enters this CSV; cross-border risk is the spillover
forecast's business.

**e) Repo-series integrity — clean on both metrics.**

- The narrative's cumulative totals equal the CSV on **all seven** cohort days.
- `github_parser_conflicts` has **no entry after 2026-11-06**, a third consecutive conflict-free cohort week.
- `outdated_INSP_reports.csv` unchanged; no new `insp_gap_fallbacks`.
- **No new WHO external situation report.** ESR 27 (data as of 15 November) remains the newest in the repo, so for
  the first time in five rounds the cohort week has **no independent external corroboration**. The WHO weekly pillar
  figures available (week 46 alerts, contacts, burial completion, samples) are now **two weeks stale** and are used
  only as historical context, not as a cross-check on this cohort.

*Disagreements with the series, noted:*
1. **The national isolation column breaks definitionally between 22 and 23 November**: 2 124 → 1 161, a one-day fall
   of **45.3%** that is far larger than any plausible real emptying. The post-break values are reproduced to the unit
   by the narrative on five of seven days and reconcile with the provincial enumeration; the pre-break values did
   not. §3.4 uses the post-break values and the break itself is carried as uncertainty 4.
2. **Published national positivity does not equal positives ÷ samples on several days**: 25 November 68/369 = 18.4%
   against a stated 13.5%; 27 November 78/566 = 13.8% against a stated 12.1%; 26 November 87/750 = 11.6% against
   10.9%. The published rate evidently uses a broader denominator (new samples plus control re-samples plus samples
   from deaths). Both readings are reported in §3.3 and the *direction* is the same on either.
3. **Ituri's 28 November isolation split does not add up**: 135 confirmed + 236 suspected = 371 against a stated
   total of 369. §3.4 uses the component figures and notes the 2-unit residual.
4. **INSP's own 27 November context line flags Bas-Uélé's laboratory line as internally inconsistent.**

*Unresolved items carried forward:* the missing 2026-11-02 data day (never backfilled); the 2026-10-07 / 2026-10-08
blanks; the 9 065/9 066 conflict at 11 October; the 2026-08-05 blank; the 2026-10-27 isolation conflict (936 vs 36);
the suspect columns ending 2026-08-04 / 2026-07-11; the mislabelled `national_suspected_cases_in_isolation` column;
the `insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25; and the 30 October `5058` vs `5372` death conflict
(resolved `github_retained`, unchanged).

**f) Horizons.** `+1` **2026-12-06**, `+2` **2026-12-13**, `+3` **2026-12-20**, `+4` **2026-12-27**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 29 Nov + 7 = 6 Dec; + 14 = 13 Dec; + 21 = 20 Dec; + 28 = 27 Dec; all
Sundays, and the first four Sundays strictly after `forecast_date` 2026-12-01).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments

| week ending | cases cum | Δ cases | deaths cum | Δ deaths | incremental CFR |
|---|---|---|---|---|---|
| 2026-10-25 | 10 060 | 508 | 4 887 | 285 | 56.10% |
| 2026-11-01 | 10 532 | 472 | 5 126 | 239 | 50.64% |
| 2026-11-08 | 10 990 | 458 | 5 354 | 228 | 49.78% |
| 2026-11-15 | 11 432 | 442 | 5 593 | 239 | 54.07% |
| 2026-11-22 | 11 886 | 454 | 5 832 | 239 | 52.64% |
| **2026-11-29 (cohort)** | **12 366** | **480** | **6 082** | **250** | **52.08%** |

This is the **first round since late September in which the cohort week is complete**, so the full-week comparison is
itself like-for-like:

    cases  : 480 / 454 = 1.057269  =>  +5.73% week on week
    deaths : 250 / 239 = 1.046025  =>  +4.60% week on week
    matched Mon-Fri : cases 368 / 330 = 1.115152 (+11.52%) ; deaths 193 / 182 = 1.060440 (+6.04%)
    incremental CFR 52.64% -> 52.08%  =>  -0.56 points
    cumulative CFR  : 6 082 / 12 366 = 49.183%   (22 Nov 49.066% ; 20 Nov 49.098%)

**The 21-day reading still points the other way.** Three-week blocks from the series:

    weeks 46-48 (9 - 29 Nov)  : 12 366 - 10 990 = 1 376 cases ;  6 082 - 5 354 =  728 deaths
    weeks 43-45 (19 Oct - 8 Nov): 10 990 - 9 552 = 1 438 cases ;  5 354 - 4 602 =  752 deaths
    cases  : 1 376/1 438 = 0.956884 , ln = -0.044072 , /3 = -0.014691 , exp = 0.985416 => -1.46% / week
    deaths :   728/  752 = 0.968085 , ln = -0.032434 , /3 = -0.010811 , exp = 0.989247 => -1.08% / week

**The two readings disagree in sign for both metrics** (week on week +5.7% / +4.6%; 21-day −1.5% / −1.1%), exactly as
last round. Uniform within-week occurrence weights therefore remain a genuine compromise; the sensitivity is
computed in §4.1 and is **+0.001 (cases)** and **+0.002 (deaths)** on the headline under the rising reading, of the
same order with the opposite sign under the falling one.

**Geographic expansion resumed.** One newly affected health zone during the cohort week — **Kibirizi in North
Kivu** — taking the national count from **68 to 69 of 178 (38.8%)** across eight provinces, and health areas from
248 to **249 of 3 104 (8.0%)**. Last round there was no new zone at all.

### 3.2 Measured retrospective (backfill) magnitudes — zero on both metrics

Cases (stated new vs cumulative difference, day by day):

     23 Nov  11955 - 11886 = 69 ; stated 69 => 0
     24 Nov  12021 - 11955 = 66 ; stated 66 => 0
     25 Nov  12089 - 12021 = 68 ; stated 68 => 0
     26 Nov  12176 - 12089 = 87 ; stated 87 => 0
     27 Nov  12254 - 12176 = 78 ; stated 78 => 0
     28 Nov  12318 - 12254 = 64 ; stated 64 => 0
     29 Nov  12366 - 12318 = 48 ; stated 48 => 0
     ---------------------------------------------------------
     net revision over the cohort week = 0

Deaths:

     23 Nov  5867 - 5832 = 35 ; stated 35 => 0
     24 Nov  5904 - 5867 = 37 ; stated 37 => 0
     25 Nov  5943 - 5904 = 39 ; stated 39 => 0
     26 Nov  5978 - 5943 = 35 ; stated 35 => 0
     27 Nov  6025 - 5978 = 47 ; stated 47 => 0
     28 Nov  6056 - 6025 = 31 ; stated 31 => 0
     29 Nov  6082 - 6056 = 26 ; stated 26 => 0
     ---------------------------------------------------------
     net revision over the cohort week = 0

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0 →
0 → 0 → 0 → −1 → −10 (w43) → +3 (w44) → 0 (w45) → 0 (w46) → 0 (w47) → **0 (w48)**.
Death side: +15 (w32) → +3 (w33) → 0 (w34–w42) → −1 (w43) → 0 (w44–w46) → −2 (w47) → **0 (w48)**.

WHO's quantification recorded last round (`context_summary.json` line 4812) still stands as the only external sizing
of retrospective addition: its weekly and three-week figures are sums of the daily published counts, and
"retrospectively added cases enter the cumulative totals only", with measured gaps of **+3 over weeks 44–46
(+0.22%)** and **−11 over weeks 41–43 (−0.75%)**. No newer WHO figure exists in the repo, so that remains a
two-week-old reading, but nothing this round contradicts it.

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They
say nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives; cases with
onset in 23–29 November that are not yet confirmed simply appear in *later* weeks' notification counts. That is
precisely the recoverable delay estimated here, and it is why `unreported_this_week` is large while measured
retrospective revision is 0.

A third, independent identity holds on **every one of the seven cohort days**: the day's national laboratory
positives equal the day's national new confirmations — **69, 66, 68, 87, 78, 64, 48** against stated 69, 66, 68, 87,
78, 64, 48 (`npi_summary.json` line 4786). The laboratory-to-report step therefore adds **no** measurable delay once
a specimen has been analysed; the binding constraints are upstream and inside the laboratory queue (§3.3). Two
single-case data point the same way: the point-of-entry pillar's **74th positive**, intercepted alive on
**24 November** and confirmed on **25 November**, and its **75th**, notified on **24 November** and confirmed on
**25 November** — one-day interception-to-result lags in both cases.

**The death *attribution* block: 493, no new reading.** `context_summary.json` line 16705 still shows the **Ituri
health-zone table of 20 November 2026 carrying 493 confirmed deaths as "to be allocated"**, the same figure as on
16 October and 12 November. There is **no reading inside the cohort week**, so the block is carried forward
unchanged as a tail risk (zero clearance over at least 35 days), not as a driver.

### 3.3 Confounders: testing narrowed, the alert queue stayed at zero, the epicentre laboratory queue reappeared

*Laboratory throughput and positivity — national, from `npi_summary.json` line 4786 (**all seven cohort days** carry
a national enumeration, against five of seven last round):*

| day | national samples analysed | national positives | published positivity |
|---|---|---|---|
| **23 Nov** | 505 | 69 | 13.6% |
| **24 Nov** | 514 | 66 | 12.4% |
| **25 Nov** | 369 | 68 | 13.5% |
| **26 Nov** | 750 | 87 | 10.9% |
| **27 Nov** | 566 | 78 | 12.1% |
| **28 Nov** | 546 | 64 | 11.7% |
| **29 Nov** | 419 | 48 | 11.4% |

    cohort week (23-29 Nov, seven enumerated days)
    S samples   = 505 + 514 + 369 + 750 + 566 + 546 + 419 = 3 669  => mean volume 524.14 / day
    S positives =  69 +  66 +  68 +  87 +  78 +  64 +  48 =   480  (= the week's confirmations exactly)
    positivity on the analysed denominator = 480 / 3 669 = 13.082%
    mean published positivity = (13.6+12.4+13.5+10.9+12.1+11.7+11.4)/7 = 12.23%

    matched comparison, week 47's five enumerated days (16-20 Nov)
      samples   = 3 177  => 635.40 / day ; positives = 330 => 10.387%
    week 48's same five weekdays (23-27 Nov)
      samples   = 505 + 514 + 369 + 750 + 566 = 2 704 => 540.80 / day
      positives =  69 +  66 +  68 +  87 +  78 =   368 => 368 / 2 704 = 13.610%
    => volume      635.40 -> 540.80 = **-14.89%**
       positivity  10.387% -> 13.610% = **+3.22 points**
       positives/day 66.0 -> 73.6 = +11.5%

**Reading.** Volume down ~15% at sharply higher positivity is the classic signature of a *narrowing* testing effort —
fewer tests chasing more confirmations. It is the round's main adverse case-ascertainment signal and is the reason
`π_cases` is cut back (§4.1). Two cautions in the other direction: the provincial breakdowns explicitly include
control re-samples and samples from deaths, which inflate volume and deflate positivity, and the same convention
applied in week 47, so the *direction* is sound; and the whole week is now enumerated (7 of 7 days against 5 of 7),
which removes the partial-coverage noise that affected last round's comparison.

**Named laboratory backlog — back in the epicentre** (`context_summary.json` line 9420, `npi_summary.json` line
4786): **65 of the 231 samples received in Ituri still under analysis on 27 November** (28.1% of that day's
receipts) — against "all 15 Ituri laboratories operational with no sample left in progress" on 20 November;
**3 of North Kivu's 336 still in progress on 27 November**; **37 samples under analysis in Bas-Uélé on
25 November**; **21 still under analysis in Nord-Ubangi on 26 November**; **9 Nord-Ubangi samples still in transit to
the laboratory on 27 November**. Laboratory availability also moved: **only 3 of Haut-Uélé's 13 laboratories
operational on 23 November (23%)**; **13 of Ituri's 15 functional on 25 November (86.7%)**, recovering to **15 of 15
(100%) on 28 November**. INSP's own 23 November line states that **the delivery of results in several provinces
continues to be delayed** after the vehicle dedicated to that task was withdrawn.

    named pending stock ~ 65 + 3 + 37 + 21 + 9 = 135 samples
    against mean national throughput 524.14 / day  =>  0.258 days of throughput
    Ituri alone : 65 / 524.14 = 0.124 days
    (week 47 analogue: 118 + 51 = 169 against 635.40 = 0.266 days, but entirely in the periphery)

The *size* of the queue is similar to last round; what changed is its *location* — it has moved into the epicentre,
which is where the delay distribution's mass is. This is the quantitative basis for lengthening the
laboratory/isolation leg (§3.4).

*Alert cascade — zero for a second week, now on all seven days* (`npi_summary.json` line 1133):

| day | alerts | live + deaths | verified | validated | % of alerts | investigated | transferred | uninvestigated | provinces |
|---|---|---|---|---|---|---|---|---|---|
| **23 Nov** | 4 739 | 4 579 + 160 | **100%** | 562 | 11.9 | 562 | 242 | **0** | 7 |
| **24 Nov** | 3 629 | 3 464 + 165 | **100%** | 446 | 12.3 | 446 | 224 | **0** | 7 |
| **25 Nov** | 4 844 | 4 684 + 160 | **100%** | 489 | 10.1 | 489 | 278 | **0** | 7 |
| **26 Nov** | 5 004 | 4 827 + 177 | **100%** | 518 | 10.4 | 518 | 261 | **0** | 7 |
| **27 Nov** | 4 879 | 4 672 + 207 | **100%** | 529 | 10.8 | 529 | 249 | **0** | 7 |
| **28 Nov** | 2 380 | 2 272 + 108 | **100%** | 263 | 11.1 | 263 | 115 | **0** | **6 (no North Kivu)** |
| **29 Nov** | 3 492 | 3 436 + 56 | **100%** | 342 | 9.8 | 342 | 179 | **0** | 7 |

Internal checks: live + deaths = alerts on every day (4 579+160 = 4 739 ✓; 3 464+165 = 3 629 ✓; 4 684+160 = 4 844 ✓;
4 827+177 = 5 004 ✓; 4 672+207 = 4 879 ✓; 2 272+108 = 2 380 ✓; 3 436+56 = 3 492 ✓);
validated + invalidated = alerts (562+4 177 = 4 739 ✓; 446+3 183 = 3 629 ✓; 489+4 355 = 4 844 ✓;
518+4 486 = 5 004 ✓; 529+4 350 = 4 879 ✓; 263+2 117 = 2 380 ✓; 342+3 150 = 3 492 ✓).

    S alerts (23-29 Nov)  = 4 739+3 629+4 844+5 004+4 879+2 380+3 492 = **28 967** => 4 138.14 / day
    S validated           =   562+  446+  489+  518+  529+  263+  342 = **3 149**  => **449.86 / day**
    validated-suspect rate among alerts = 3 149 / 28 967 = **10.871%**  (w47 Mon-Fri 11.695%)
    S investigated        = 3 149 => **100.00%** investigated ; **uninvestigated = 0 on 7 of 7 days**
    S transferred         =   242+  224+  278+  261+  249+  115+  179 = **1 548**
       => 1 548 / 3 149 = **49.16%**  (w47 52.26%) => -3.1 points
    unverified stock = 0 over seven days
    matched Mon-Fri : alerts 23 095 => 4 619.0 / day (w47 4 430.80, +4.3%) ;
                      validated 2 544 => 508.8 / day (w47 518.20, -1.8%) ;
                      transferred 1 254 / 2 544 = 49.29% (w47 52.26%)

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification / classification over the seven days   = 0 alerts
    plus validated suspects not yet investigated                = 0
    => total suspects in the pipeline                           = 0
    => confirmations implicitly pending                         = **0**
                                                                = **0.0% of the week's 480 confirmations**
                                                                (w47 0.0% on 5 days ; w46 0.3% ; w45 3.0% ;
                                                                 w44 8.2% ; w43 11.9% ; w42 5.3% ; w40 10.7%)

**The first complete seven-day zero of the series, with seven of eight provinces transmitting on six of seven days.**
Two cautions keep the speed bars from being narrowed further: **North Kivu — the province carrying 53% of the week's
cases and 60% of its deaths — did not transmit alert data on 28 November** (that is why the 28 November alert count
is 2 380 against ~4 600 on other days), and one province is still absent from the cascade entirely.

*Contact follow-up: rate down on a markedly heavier workload* (`context_summary.json` line 6151):

| day | seen / to follow | rate | provinces |
|---|---|---|---|
| **23 Nov** | 24 760 / 31 924 | **77.56%** | — (Ituri lowest at ~75%) |
| **24 Nov** | 29 867 / 35 105 | **85.08%** | 5 |
| **25 Nov** | 38 131 / 46 424 | **82.14%** | 5 |
| **26 Nov** | 28 109 / 35 472 | **79.24%** | — (North Kivu weakest at ~73%) |
| **27 Nov** | 29 250 / 37 674 | **77.64%** | 6 |
| **28 Nov** | 34 199 / 45 944 | **74.43%** | 5 |
| **29 Nov** | 30 216 / 38 832 | **77.81%** | — |

    S seen 214 532 / S to follow 271 375 = **79.05%**  ; mean workload 271 375 / 7 = **38 767.9 / day**
    matched Mon-Fri : 150 117 / 186 599 = **80.45%** against w47's 81.91% => **-1.46 points**
                      workload 37 319.8 / day against w47's 33 329.4 => **+11.97%**

INSP states the rate remained below the national 95% threshold every day. The rate fell by less than 1.5 points
while the workload grew 12%, so this is treated as **broadly neutral** rather than adverse — the pillar absorbed a
much larger caseload at nearly the same efficiency.

**Point-of-entry / control reporting completeness** (`context_summary.json` lines 7170, 11377, 12030;
`npi_summary.json` line 9606): on **23 November** Ituri **97–98% (60–61 of 62 points)**, North Kivu **95% (21 of
22)**, Tshopo **100%**, Bas-Uélé **82% (18 of 22)**, Sud-Ubangi **80% (4 of 5)**, Haut-Uélé **57–71%**, South Kivu
**56% (5 of 9)**; on **29 November** Ituri screened **97% of 139 602 travellers**. The two provinces carrying
**91.7% of the cohort's cases** report from 95–98% of their sites; the periphery does not. Adverse events inside the
week: on **29 November the two lifeless bodies intercepted at one province's control points were neither swabbed nor
secured (0 of 2)**, which INSP itself flags as a critical gap to be investigated; on **23 and 24 November** the
pillar listed refusals of transfer and unavailability of ambulances among its notable challenges; several control
points remained non-functional for security reasons (Avakubi at Nia-Nia, Iga Barrière at Nizi).

*Detection mix — deceased persons a slightly smaller share of confirmations* (§2c): nationally,
**157 of the week's 480 confirmations (32.71%) were community deaths found by post-mortem swab**, against 35.45% in
week 47. The community-death share **of confirmed deaths** fell **0.636 → 0.628**.

*Post-mortem ascertainment: Ituri down a third time, North Kivu up a second time*
(`npi_summary.json` lines 3658, 17661; `context_summary.json` lines 15900, 17363):

**Ituri** (burial data exist for all seven cohort days; swab counts for five):

| day | alerts received | burials (%) | bodies swabbed | failures / postponements |
|---|---|---|---|---|
| **23 Nov** | 83 | 51 (61%) | **42** | 11 securing failures (13%) |
| **24 Nov** | 89 | 47 | *(not stated)* | — |
| **25 Nov** | 74 (incl. 28 postponed) | 48 (64.9%) | **9** | **17 securing failures (23%)** |
| **26 Nov** | 100 | 69 (69%) | **17** | 14 postponed |
| **27 Nov** | 81 | 59 (72%) | **5** | **18 failures (22%)**, 14 postponed |
| **28 Nov** | 76 | 62 (81.6%) | **56** | 14 postponed |
| **29 Nov** | 65 | 60 | *(not stated)* | — |

    Ituri swab coverage, same convention as prior rounds (swabbed / alerts received), five days with both
        = (42 + 9 + 17 + 5 + 56) / (83 + 74 + 100 + 81 + 76) = 129 / 414 = **31.16%**
        (week 47: 183/474 = 38.61% ; week 46: 234/444 = 52.70%)  => **-7.5 points, a third consecutive fall**
    against burials carried out : 129 / (51+48+69+59+62) = 129/289 = **44.64%**   (week 47: 54.30%)

**North Kivu** (line 17661; alerts for four days, swabs for four):

| day | alerts received | burials | bodies swabbed | notes |
|---|---|---|---|---|
| **23 Nov** | *(not stated)* | 75 | *(not stated)* | 3 bodies unsecured (Kalunguta, Musienene); 2 neither secured nor swabbed (Mutwanga, Vuhovi) |
| **24 Nov** | 89 | 82 | **77** | — |
| **25 Nov** | 77 | 52 | **1** | — |
| **26 Nov** | 94 | 92 | **92** (burials "with the taking of swabs") | logistical and security constraints at Oicha and Vuhovi |
| **27 Nov** | 94 + 28 postponed = **122** | 89 | **79** | 3 failures (community resistance / refusal at Musienene, Mutwanga, Kalunguta) |
| **28 Nov** | 71 | 62 | *(not stated)* | — |
| **29 Nov** | *(not stated)* | 71 | *(not stated)* | 1 body neither swabbed nor secured (community resistance) |

    coverage against alerts received, four days with both
        = (77 + 1 + 92 + 79) / (89 + 77 + 94 + 122) = 249 / 382 = **65.18%**   (week 47: 49.62%)
    coverage against burials carried out
        = 249 / (82 + 52 + 92 + 89) = 249 / 315 = **79.05%**                   (week 47: 58.97%)
    postponement queue (Little's law), pooled over three weeks to avoid resting on one observation:
        postponed S = 161 (w46+w47, eight days) + 28 (27 Nov) = 189 over nine days = 21.00 / day
        burials   S = 384 (w46, six days) + 329 (w47, five days) + 523 (w48, seven days) = 1 236 over 18 days
                    = 68.667 / day
        queue ~ 21.00 / 68.667 = **0.3058 d**   (week 47 pooled reading: 0.3105 d)
        plus a deferred-swab allowance from the explicitly unsecured / not-swabbed bodies
             (5 on 23 Nov, 3 on 27 Nov, 1 on 29 Nov) = 9 / 3 days = 3.0 / day against 68.667 burials/day = **0.0437 d**
        => NK death->swab queue = 0.3058 + 0.0437 = 0.3495 d, plus the 0.37 d of same-day handling used in prior
          rounds => **0.72 d**   (week 47: 0.73 d)

**Reading.** The divergence of the two epicentre provinces is now a three-week trend, not a one-week artefact.
Ituri's fall has **named mechanisms attached inside the week** — 17 securing failures (23%) on 25 November, 18
(22%) on 27 November, 28 alerts postponed on 25 November, IPC team and input shortages at Mandima, Nyankunde and
Mambasa, a strike at Tchomia and insecurity at Nizi and Mangala (`context_summary.json` line 2604) — and has now
persisted for three weeks, so it is treated as real. North Kivu's 25 November reading of **1 swab against 52
burials** is the same kind of single-day anomaly seen in each of the last two weeks (5 and 2; 4 and 7) and is not
allowed to drive the provincial setting, because the province swabbed 77, 92 and 79 on the other three enumerated
days. Eventual-coverage settings, using the same 50/50 two-week damping rule as last round:

    Ituri      : 0.5 x 0.3116 (this week) + 0.5 x 0.3861 (last week) = 0.34885  => take **0.35**  (w47: 0.46)
    North Kivu : raised one notch to **0.87** (w47: 0.86) - not further, because of the 25 November reading,
                 the three unsecured bodies of 23 November and the one of 29 November
    others     : **0.55** (w47: 0.57) - Tshopo swabbed only 4 of its 11 burials on 27 November and carried out
                 1 burial against 13 alerts on 23 November; the group carries only 4.0% of the week's deaths

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (§2c)
        Ituri 89/250 = 0.356 at 0.35 ; North Kivu 151/250 = 0.604 at 0.87 ; others 10/250 = 0.040 at 0.55
        = 0.356 x 0.35 + 0.604 x 0.87 + 0.040 x 0.55
        = 0.124600 + 0.525480 + 0.022000 = **0.672080 -> 0.672**
        (week 47: 0.699 ; w46: 0.687 ; w45: 0.751 ; w44: 0.749 ; w43: 0.762)

A fall of **2.7 points** — materially smaller than Ituri's own 7.5-point fall, because 60% of the week's deaths now
sit in the recovering province. On the damped mapping used in prior rounds (~6 points of coverage per 0.01 notch of
`π_deaths`) this is under half a notch, which is why `π_deaths` is **held at 0.85** rather than cut (§4.1).

**WHO's weekly burial-completion figures are now two weeks stale** (week 46: 1 226 of 1 356 requests nationally,
90.4%; Ituri 679 of 718, 94.6%; North Kivu 489 of 555, 88.1%). The 56-point contradiction between that Ituri figure
and INSP's daily swab lines is therefore **unresolved and un-updated**, and is carried in the death interval width
(§6.1 item 3).

### 3.4 Laboratory / isolation leg by Little's law

**The national isolation column became usable this round.** Values and the same source's provincial enumeration
(`npi_summary.json` line 7385, `context_summary.json` line 15221):

| day | national (CSV) | narrative national | North Kivu | NK split (susp share) | Ituri | Ituri split (susp share) |
|---|---|---|---|---|---|---|
| **23 Nov** | **1 161** | **1 161** ✓ exact | 579 | 155 + **424** (0.732297) | 347 | — |
| **24 Nov** | **1 092** | **1 092** ✓ exact | 601 | 148 + **453** (0.753743) | — | — |
| **25 Nov** | **1 248** | **1 248** ✓ exact | 679 | 152 + **527** (0.776141) | 395 | 138 + **257** (0.650633) |
| **26 Nov** | **1 183** | **1 183** ✓ exact | 625 | 159 + **466** (0.745600) | 386 | 129 + **257** (0.665803) |
| **27 Nov** | **1 160** | **1 160** ✓ exact | 607 | 159 + **448** (0.738056) | 386 | 136 + **250** (0.647668) |
| **28 Nov** | **1 222** | *(not stated)* | 681 | 167 + **514** (0.754773) | 369 | 135 + 236 = 371 (**0.636119**) |
| **29 Nov** | **1 194** | *(not stated)* | 699 | 185 + **514** (0.735336) | 367 | 138 + **229** (0.623978) |

Provincial sums against the column: 681 + 369 + 74 (Haut-Uélé) = 1 124 against 1 222 on 28 November (−8.0%);
699 + 367 + 53 = 1 119 against 1 194 on 29 November (−6.3%). Last round the same comparison was 776 against 2 079
(−63%). **The column is now internally consistent with the provincial enumeration and is used directly.**

    suspect share of the isolation stock - TWELVE province-day measurements inside the cohort week
      North Kivu (seven) : 0.732297+0.753743+0.776141+0.745600+0.738056+0.754773+0.735336 = 5.235946
      Ituri      (five)  : 0.650633+0.665803+0.647668+0.636119+0.623978 = 3.224201
      own-week share  = (5.235946 + 3.224201) / 12 = 8.460147 / 12 = **0.705012**
      pooled with week 47's four (S 2.917656) over sixteen province-days
                      = (8.460147 + 2.917656) / 16 = 11.377803 / 16 = **0.711113**

    mean national isolation stock, seven cohort days
      (1 161 + 1 092 + 1 248 + 1 183 + 1 160 + 1 222 + 1 194) / 7 = 8 260 / 7 = **1 180.0**
      cross-check by scaling, the method used last round: epicentre (NK + Ituri) stock on the three days with both
        26 Nov 625+386 = 1 011 ; 28 Nov 681+371 = 1 052 ; 29 Nov 699+367 = 1 066  => mean 1 043.0
        against week 47's epicentre mean 1 072.6 => -2.76% ; 1 206 x 0.9724 = **1 172.7**
      the two methods now agree to **0.6%** (1 180.0 vs 1 172.7); the column is used

    mean daily inflow (validated suspects, 23-29 Nov) = 3 149 / 7 = **449.86 / day** (w47: 518.20) => -13.2%
    mean daily laboratory throughput (23-29 Nov)      = 3 669 / 7 = **524.14 / day** (w47: 635.40) => -17.5%

Four readings bracket the leg:

    own shares   (0.705012) : 1 180.0 x 0.705012 = 831.91 suspects
    pooled shares(0.711113) : 1 180.0 x 0.711113 = 839.11 suspects

    own shares,    validated-suspect denominator : 831.91 / 449.86 = **1.8493 d**
    pooled shares, validated-suspect denominator : 839.11 / 449.86 = **1.8653 d**
    own shares,    laboratory-throughput denom.  : 831.91 / 524.14 = **1.5872 d**
    pooled shares, laboratory-throughput denom.  : 839.11 / 524.14 = **1.6009 d**

    chosen value : 0.7 x mean(validated readings) + 0.3 x mean(laboratory readings)
                 = 0.7 x (1.8493 + 1.8653)/2 + 0.3 x (1.5872 + 1.6009)/2
                 = 0.7 x 1.85730 + 0.3 x 1.59405 = 1.300110 + 0.478215 = 1.778325  => take **1.78 d**

Prior rounds: 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → 1.20 → 1.27 → 1.31 →
1.35 → 1.50 → 1.59 → **1.78**. The leg lengthens **+0.19 d**: the suspect stock fell only ~2–3% on a comparable
basis while the validated-suspect inflow fell 13.2% and laboratory throughput 17.5%, i.e. the queue is being worked
off more slowly. That is consistent with the reappearance of a named epicentre laboratory backlog (§3.3) and with
INSP's own statement that result delivery in several provinces is delayed. **Sensitivity:** using the
epicentre-scaled stock (1 172.7) instead of the column gives **1.768 d**, a difference of 0.01 d — worth under
0.001 on the case headline, against ±0.004 last round. Uncertainty 4 is correspondingly reduced.

### 3.5 Right-truncation flags, explicit

- **`anchor_date` equals `current_week_ending`.** All seven cohort days are observed; there is **no vintage gap at
  all** and the two publication conventions coincide. This is the cleanest frame of this forecast series, and it is
  why the headline is directly comparable with earlier rounds' *pure-B* column rather than their blends.
- **No publication day is missing inside the cohort week** — SitReps N°193 through N°199 all exist and all seven
  days reconcile exactly with the series on both metrics.
- **Pillar coverage inside the cohort week is the best of the series:** the alert cascade covers **seven of seven**
  days (seven provinces on six of them, six on 28 November); the national laboratory enumeration **seven of seven**;
  contact follow-up **seven of seven**; the Ituri burial pillar **seven of seven** (swab counts on five); the North
  Kivu burial pillar **seven of seven** (alerts on four, swabs on four); the national isolation column **seven of
  seven** with narrative corroboration on five.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4812): national trends should be
  interpreted cautiously given reporting delays and retrospective data reconciliation, and increases may "reflect
  retrospective data reconciliation (batch reporting) and therefore do not necessarily represent new infections or
  deaths that occurred during the reporting period", with the most recent epidemiological week of its curve shaded
  as incomplete.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete".
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%**. Roughly **one confirmed case in five
  still never acquires an onset date**. This reading is now **seventeen weeks stale**.
- **Onset→death median 8 days** (WHO, `context_summary.json`, still the newest such figure): "a median interval of
  eight days from symptom onset to death, with almost half of deaths occurring within the first week of illness".
- **One pillar day lost to non-transmission inside the cohort week:** North Kivu did not transmit alert-cascade data
  on 28 November.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases over the seven cohort days = 250 / 480 = 0.5208
    incremental CFR on full weeks : 49.78% (8 Nov) -> 54.07% (15 Nov) -> 52.64% (22 Nov) -> **52.08% (29 Nov)**
    cumulative CFR : 48.925% (15 Nov) -> 49.066% (22 Nov) -> **49.183% (29 Nov)**

The incremental CFR has oscillated between 45% and 56% all autumn; 52.08% is mid-range and **down 0.56 points** on
the week, a second consecutive fall. The adverse case-ascertainment trend of October has not resumed.

Community-death share of confirmed deaths, national, 23–29 November (§2c):

    community : 22 + 18 + 25 + 25 + 32 + 21 + 14 = 157
    total     : 35 + 37 + 39 + 35 + 47 + 31 + 26 = 250
    share     : 157 / 250 = **0.628**     (w47 0.636 ; w46 0.579 ; w45 0.610 ; w44 0.625)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds, on 480 cases /
250 deaths):

    post-mortem-confirmed (community deaths)         : 157 => 157 / 480 = 0.327083  (w47 0.354545)
    confirmed alive, then died in a treatment centre : 250 - 157 =  93 =>  93 / 480 = 0.193750  (w47 0.203030)
    confirmed alive and surviving                    : 480 - 250 = 230 => 230 / 480 = 0.479167  (w47 0.442424)
                                                       (0.327083 + 0.193750 + 0.479167 = 1.000000 ✓)

Weight moved **out of** the post-mortem pathway (−0.027) and **into** the surviving pathway (+0.037). Since the
post-mortem pathway is the longest and the surviving pathway the shortest, this *shortens* the case mean and partly
offsets the longer laboratory leg.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.087 d**, a *death-weighted provincial blend* (Ituri 0.356, North Kivu 0.604, others 0.040).
  Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d, so slope =
  (1.0 − 1.4)/(0.84 − 0.549) = **−1.374570 d per unit coverage**.

      Ituri      , coverage 0.35 : 1.4 + 1.374570 x (0.549 - 0.35) = 1.4 + 0.273539 = **1.5223 -> 1.6735 d**
                                   ( 1.374570 x 0.199 = 0.273539 ; 1.4 + 0.273539 = 1.673539 )
      North Kivu                 : pooled burial queue 0.3058 d + deferred-swab allowance 0.0437 d + the same
                                   0.37 d of same-day handling used in prior rounds  => **0.72 d**   (w47 0.73)
      others     , coverage 0.55 : 1.4 - 1.374570 x 0.001 = **1.3986 d**                             (w47 1.3711)
      blend : 0.356 x 1.673539 + 0.604 x 0.72 + 0.040 x 1.398625
            = 0.595780 + 0.434880 + 0.055945 = 1.086605  => take **1.0866 d**   [week 47: 1.053 d]

  The leg lengthens only **+0.034 d** despite Ituri's 7.5-point coverage fall, because North Kivu's weight rose.

- **swab → national report = 1.78 d** (§3.4).
- **contact-derived detection share ≈ 0.23**, **held for a fourth round.** For a rise: verification and investigation
  both at 100% on seven of seven days, zero uninvestigated suspects, the contact pillar absorbing a 12% heavier
  workload at a 1.5-point lower rate. For a fall: transfer rate down 3.1 points to 49.16%, North Kivu at ~73% on
  26 November and absent from the cascade on 28 November, Bas-Uélé still carrying no contacts. Offsetting ⇒
  **held at 0.23**.

Weighted mean occurrence(onset) → national-report for **cases** (every pathway embeds the laboratory leg, so all
three move with the +0.19 d of §3.4):

    post-mortem pathway     : 8.0 onset->death + 1.0866 to swab + 1.78 lab = 10.8666 d
    treatment-centre pathway: 8.000 + 0.08                                 =  8.0800 d
    surviving pathway       : 0.23 x (2.73 + 1.78) + 0.77 x (7.105 + 1.78)
                            = 0.23 x 4.51 + 0.77 x 8.885 = 1.037300 + 6.841450 = 7.878750 d

    0.327083 x 10.86660 = 3.554268
  + 0.193750 x  8.08000 = 1.565500
  + 0.479167 x  7.87875 = 3.775234
  = **8.895002 days**       (week 47: 8.815592 d)

Decomposition of the +0.079410 d, each step computed by hand:

    (a) new legs, OLD weights (.354545/.203030/.442424) and contact share 0.23 :
        0.354545 x (10.8666 - 10.643) + 0.203030 x 0 + 0.442424 x (7.87875 - 7.68875)
      = 0.354545 x 0.2236 + 0 + 0.442424 x 0.19000
      = 0.079276 + 0.084061 = **+0.163337**   => 8.815592 + 0.163337 = 8.978929
        ( = +0.19 lab leg at weight 1, +0.034 death->swab at weight 0.3545, -0.04 contact-leg interaction )
    (b) new weights, contact share unchanged : 8.895002 - 8.978929 = **-0.083927**
    total : +0.163337 - 0.083927 = **+0.079410**  ✓  (8.815592 + 0.079410 = 8.895002 ✓)

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~62.8% of them, and
near-simultaneous for the treatment-centre fraction:

    core mean = 0.628 x (1.0866 swab + 1.78 lab + 1.0 provincial aggregation) + 0.372 x 1.80
              = 0.628 x 3.8666 + 0.372 x 1.80 = 2.428225 + 0.669600 = **3.097825 d**   (week 47: 2.972148)

A rise of **+0.126 d**, driven almost entirely by the 0.19-d longer laboratory leg at weight 0.628, partly offset by
the community share falling 0.636 → 0.628. Applying the same offset used in the last thirteen rounds (median − core
mean = +1.20 d) places the distribution's median at **≈ 4.2978 d** (week 47: 4.1721).

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**One publication convention, not a blend.** Because `anchor_date` (29 Nov) **equals** `current_week_ending`
(29 Nov), the anchor-limited (A) and week-end (B) conventions used in previous rounds produce **identical** cut-offs
— 29 Nov, 6 Dec, 13 Dec, 20 Dec, 27 Dec — so the 0.6 A / 0.4 B blend collapses to a single calculation and there is
no blend weight to tune this round. Days available (occurrence day → days to each cut-off):

| occurrence day | h=0 | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Mon 23 Nov | 6 | 13 | 20 | 27 | 34 |
| Tue 24 Nov | 5 | 12 | 19 | 26 | 33 |
| Wed 25 Nov | 4 | 11 | 18 | 25 | 32 |
| Thu 26 Nov | 3 | 10 | 17 | 24 | 31 |
| Fri 27 Nov | 2 | 9 | 16 | 23 | 30 |
| Sat 28 Nov | 1 | 8 | 15 | 22 | 29 |
| Sun 29 Nov | 0 | 7 | 14 | 21 | 28 |

**Within-week occurrence weights — uniform, with the sensitivity stated.** The two growth readings again disagree in
sign for each metric (§3.1), so uniform is a genuine compromise:

    w_d = 1/7 = 0.1428571 for each of the seven days ; S = 7 x 0.1428571 = 1.000000 ✓

**Sensitivity, computed by hand (horizon 0), under the *rising* week-on-week reading.**

    cases, daily factor 1.057269^(1/7) : ln 1.057269 = 0.055689 , /7 = 0.0079556 , exp = 1.0079873
      powers (Mon..Sun) 1, 1.0079873, 1.0160384, 1.0241538, 1.0323340, 1.0405796, 1.0488910 ; S = 7.1699841
      normalised w = (.1394703, .1405845, .1417076, .1428393, .1439802, .1451302, .1462894)
      S w F = .1394703x.303 + .1405845x.238 + .1417076x.179 + .1428393x.123 + .1439802x.071
             + .1451302x.034 + .1462894x.012
            = .0422595 + .0334591 + .0253657 + .0175692 + .0102226 + .0049344 + .0017555 = 0.1355660
      against 0.1371429 uniform => x pi 0.73 => the case headline would RISE by **0.0012** (negligible)

    deaths, daily factor 1.046025^(1/7) : ln 1.046025 = 0.044997 , /7 = 0.0064281 , exp = 1.0064488
      normalised w = (.1401171, .1410207, .1419301, .1428454, .1437665, .1446936, .1456268)
      S w F = .1401171x.598 + .1410207x.547 + .1419301x.480 + .1428454x.369 + .1437665x.256
             + .1446936x.139 + .1456268x.043
            = .0837900 + .0771383 + .0681264 + .0527100 + .0368042 + .0201124 + .0062620 = 0.3449433
      against 0.3474286 uniform => x pi 0.85 => the death headline would RISE by **0.0021**

Under the *falling* 21-day reading the signs reverse at the same order of magnitude. Uniform weights stand; both
sensitivities are absorbed into the level intervals (§4.4).

**`π`.** `π_cases = 0.73` (**cut from 0.74**) and `π_deaths = 0.85` (**held**).

`π_cases` cut to 0.73:

- For a *rise*: **zero unverified alerts and zero uninvestigated suspects on all seven days** — the first complete
  week of the series — with the implied pending-confirmation queue at **0.0%**; **seven of eight provinces
  transmitting alert data on six of seven days**; **the day's laboratory positives equalling the day's confirmations
  7 of 7**; **zero net revision on both metrics on all seven days**; the national isolation column reproduced to the
  unit on five of seven days and reconciling with the provincial enumeration for the first time; the
  **surviving-case share rising 0.4424 → 0.4792** and the **incremental CFR falling 0.56 points**; point-of-entry
  completeness **95–98%** in the two provinces carrying 91.7% of the week's cases.
- For a *fall*: **national sample volume −14.9% on the matched Mon–Fri window with positivity +3.22 points**;
  **65 of Ituri's 231 samples still under analysis on 27 November** against none in progress a week earlier;
  **only 3 of Haut-Uélé's 13 laboratories operational on 23 November** and **2 of Ituri's 15 suspended on
  25 November**; INSP's own statement that **result delivery in several provinces continues to be delayed**;
  the **transfer rate falling 3.1 points to 49.16%**; **North Kivu absent from the alert cascade on 28 November**;
  **a newly affected health zone (Kibirizi), 68 → 69 of 178**; peripheral point-of-entry completeness (South Kivu
  **56%**, Haut-Uélé **57–71%**); **no WHO report covering the cohort week**, so no external cross-check.

The judgement: last round `π_cases` was raised to 0.74 explicitly on the queue-and-testing improvement, with the
stated condition that the raise rest on both. The queue evidence got *better*; the testing evidence **reversed**
(volume −14.9%, positivity +3.22 points), and a narrowing test effort bears more directly on *case* ascertainment
than a clean alert queue does. The raise is therefore released. Sequence of `π_cases`:
0.74 → 0.72 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → **0.73**.

`π_deaths` held at 0.85:

    down : Ituri's daily swab coverage **38.6% -> 31.2%**, a third consecutive fall, with 9, 17 and 5 bodies swabbed
           on three of five enumerated days, 17 securing failures (23%) on 25 November and 18 (22%) on 27 November;
           death-weighted national post-mortem coverage **0.699 -> 0.672**; three bodies left unsecured and two
           neither secured nor swabbed in North Kivu on 23 November and one more on 29 November; the two bodies
           intercepted at a province's control points on 29 November neither swabbed nor secured; the Ituri
           **493-death allocation block** with no newer reading; **no WHO burial-completion figure for the cohort
           week**
    up   : North Kivu's coverage against alerts **49.6% -> 65.2%** and against burials **59.0% -> 79.0%**, with 77,
           92 and 79 bodies swabbed on three of four enumerated days; North Kivu now carrying **60.4%** of the week's
           deaths, so the deteriorating province's weight fell to 35.6%; the community-death share of confirmed
           deaths **0.636 -> 0.628**, i.e. slightly less mortality depending on the post-mortem pathway; the alert
           cascade complete and at zero queue on all seven days; **zero death-side revision** after last round's -2
    net  : a 2.7-point coverage fall is **under half a notch** on the damped mapping used in prior rounds (last
           round a 6.4-point fall bought one notch), and the offsetting items are substantial. **Held at 0.85.**

Implied true CFR = 49.183% × 0.73 / 0.85 = **42.24%** (prior rounds 42.74%, 42.53%, 42.44%, 42.44%, 40.8%, 41.9%,
42.0%, 41.5%, 41.5%, 41.5%, 40.8%, 41.6%, 41.0%, 41.6%, 41.5%, 41.7%). This is **0.24 points above the historical
band (40.8–42.0%)** and **0.50 points closer to it than last round** — the first improvement in that diagnostic for
several rounds, and a secondary reason for preferring the 0.73/0.85 pair over 0.73/0.84 (which would have left it at
42.74%) or 0.74/0.85 (42.82%). Flagged as uncertainty 5.

**Case CDF (DRC), median 8.895 d, `π = 0.73`.** The prior round's CDF time-*dilated* by
8.895002/8.815592 = 1.009007, i.e. `F_new(d) = F_old(0.991073 d)`, which preserves its shape; the far tail is the
natural result of the dilation, **F(34) = .965**:

    F(0)=.012 F(1)=.034 F(2)=.071 F(3)=.123 F(4)=.179 F(5)=.238 F(6)=.303 F(7)=.372 F(8)=.442 F(9)=.507
    F(10)=.565 F(11)=.616 F(12)=.662 F(13)=.701 F(14)=.735 F(15)=.764 F(16)=.790 F(17)=.813 F(18)=.833
    F(19)=.851 F(20)=.867 F(21)=.881 F(22)=.893 F(23)=.904 F(24)=.914 F(25)=.922 F(26)=.929 F(27)=.936
    F(28)=.943 F(29)=.948 F(30)=.952 F(31)=.956 F(32)=.959 F(33)=.962 F(34)=.965

(Worked examples of the dilation: `F_new(6) = F_old(5.946438) = .241 + 0.946438 × (.306 − .241) = .3025 → .303`;
`F_new(14) = F_old(13.875022) = .705 + 0.875022 × (.739 − .705) = .7348 → .735`;
`F_new(24) = F_old(23.785752) = .906 + 0.785752 × (.916 − .906) = .9139 → .914`.
Median: 8 + (.500 − .442)/(.507 − .442) = 8 + .058/.065 = **8.892 d**, against the 8.8950-d target — a 0.0027-d
rounding residual. Peak increment .070 at d = 8; increments before the peak .012, .022, .037, .052, .056, .059,
.065, .069, .070 are increasing and after it .065, .058, .051, .046, .039, .034, .029, .026, .023, .020, .018, .016,
.014, .012, .011, .010, .008, .007, .007, .007, .005, .004, .004, .003, .003, .003 — monotone non-increasing ✓.)
The far tail is **not further adjusted**: the complete zero queue, the 7-of-7 laboratory identity, the 7-of-7 clean
revision check and the newly reconciled isolation column argue for raising it, while the epicentre laboratory
backlog, Haut-Uélé's 3-of-13 laboratory availability, the delayed result delivery, the peripheral point-of-entry
gaps and the loss of the external WHO cross-check argue for cutting it; they are treated as offsetting.

**Death CDF (DRC), median 4.298 d, `π = 0.85`, far tail F(34) = .944 (cut from .945).** The prior round's CDF
dilated by 4.297825/4.172148 = 1.030122, i.e. `F_new(d) = F_old(0.970757 d)`, with `F(4)` and `F(5)` set to .480 and
.547 so that the realised median hits the target to within 0.001 d, and the tail from d = 26 re-tapered:

    F(0)=.043 F(1)=.139 F(2)=.256 F(3)=.369 F(4)=.480 F(5)=.547 F(6)=.598 F(7)=.644 F(8)=.683 F(9)=.716
    F(10)=.745 F(11)=.769 F(12)=.791 F(13)=.809 F(14)=.825 F(15)=.840 F(16)=.853 F(17)=.865 F(18)=.875
    F(19)=.885 F(20)=.893 F(21)=.900 F(22)=.906 F(23)=.912 F(24)=.916 F(25)=.920 F(26)=.924 F(27)=.928
    F(28)=.931 F(29)=.934 F(30)=.936 F(31)=.938 F(32)=.940 F(33)=.942 F(34)=.944

(Worked examples: `F_new(2) = F_old(1.941514) = .142 + 0.941514 × (.263 − .142) = .2559 → .256`;
`F_new(10) = F_old(9.707570) = .725 + 0.707570 × (.753 − .725) = .7448 → .745`;
`F_new(20) = F_old(19.415140) = .890 + 0.415140 × (.898 − .890) = .8933 → .893`.
Median check: 4 + (.500 − .480)/(.547 − .480) = 4 + .020/.067 = **4.2985 d** against the 4.2978-d target — a
0.0007-d residual. Tail re-taper from F(25) = .920 to F(34) = .944: nine increments .004, .004, .003, .003, .002,
.002, .002, .002, .002 summing to .024 ✓ and each ≤ the d = 25 increment of .004 ✓. Mode at d = 2, peak increment
.117; increments after the mode .113, .111, .067, .051, .046, .039, .033, .029, .024, .022, .018, .016, .015, .013,
.012, .010, .010, .008, .007, .006, .006, .004, .004, .004, .004, .003, .003, .002, .002, .002, .002, .002 —
monotone non-increasing ✓, giving F(34) = **.944** against **.965** for cases.)
The 0.1-point tail cut is the recoverable-delay counterpart of Ituri's third consecutive swabbing fall: bodies buried
without a swab are mostly permanent loss (that is `π_deaths`), but the explicitly unsecured and not-swabbed bodies
(five on 23 November, three on 27 November, one on 29 November, two at the control points on 29 November), the
28-alert postponement stock of 25 and 27 November, and the 493-death allocation block put extra mass beyond 34 days.
It is **not** cut further because North Kivu — which now carries 60% of the week's deaths — improved on both
coverage metrics.

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7, single convention (cut-offs 29 Nov, 6 Dec, 13 Dec, 20 Dec, 27 Dec):

    h=0 (d = 6,5,4,3,2,1,0) : .303+.238+.179+.123+.071+.034+.012 = 0.960 => 0.1371429
    +1  (d = 13...7)        : .701+.662+.616+.565+.507+.442+.372 = 3.865 => 0.5521429
    +2  (d = 20...14)       : .867+.851+.833+.813+.790+.764+.735 = 5.653 => 0.8075714
    +3  (d = 27...21)       : .936+.929+.922+.914+.904+.893+.881 = 6.379 => 0.9112857
    +4  (d = 34...28)       : .965+.962+.959+.956+.952+.948+.943 = 6.685 => 0.9550000

Multiply by `π = 0.73` to get cumulative completeness of the cohort:

    h=0 : 0.1371429 x .73 = 0.1001143  => unreported = 1 - 0.1001143 = **0.900**
    +1  : 0.5521429 x .73 = 0.4030643
    +2  : 0.8075714 x .73 = 0.5895271
    +3  : 0.9112857 x .73 = 0.6652386
    +4  : 0.9550000 x .73 = 0.6971500

Cumulative still-unreported and the incremental late bars (the latter taken as successive differences of the
**rounded** still-series so that the identities close exactly on the medians):

    still : +1 1 - 0.4030643 = 0.5969357 -> **0.597**   +2 1 - 0.5895271 = 0.4104729 -> **0.410**
            +3 1 - 0.6652386 = 0.3347614 -> **0.335**   +4 1 - 0.6971500 = 0.3028500 -> **0.303**
    late  : +1 0.900 - 0.597 = **0.303**  (model 0.30295)   +2 0.597 - 0.410 = **0.187**  (model 0.18646)
            +3 0.410 - 0.335 = **0.075**  (model 0.07571)   +4 0.335 - 0.303 = **0.032**  (model 0.03191)
    S late = 0.303 + 0.187 + 0.075 + 0.032 = **0.597** ; 0.900 - 0.597 = **0.303** = still_+4 ✓

Of the 0.303: `1 − π = 0.270` is the permanent component and ≈**0.033** is still in the pipeline beyond four weeks
(week 47: 0.036).

**Round-on-round comparison, like for like.** Last round the blend gave **0.932** and the pure week-end reading
**0.897**; this round there is only one convention and it gives **0.900**. **The right comparison is 0.897 → 0.900,
i.e. +0.003.** The 0.032 fall in the printed headline is almost entirely the two-day vintage gap unwinding; the
genuine epidemiological move is the 0.003 net of a lower `π_cases` (−0.74 → 0.73, worth +0.014 on the headline) and
a slightly later CDF at horizon 0 (worth −0.011).

### 4.3 Worked arithmetic — DRC deaths

Same single convention:

    h=0 (d = 6...0)   : .598+.547+.480+.369+.256+.139+.043 = 2.432 => 0.3474286
    +1  (d = 13...7)  : .809+.791+.769+.745+.716+.683+.644 = 5.157 => 0.7367143
    +2  (d = 20...14) : .893+.885+.875+.865+.853+.840+.825 = 6.036 => 0.8622857
    +3  (d = 27...21) : .928+.924+.920+.916+.912+.906+.900 = 6.406 => 0.9151429
    +4  (d = 34...28) : .944+.942+.940+.938+.936+.934+.931 = 6.565 => 0.9378571

Multiply by `π = 0.85`:

    h=0 : 0.3474286 x .85 = 0.2953143  => unreported = 1 - 0.2953143 = **0.705**
    +1  : 0.7367143 x .85 = 0.6262072
    +2  : 0.8622857 x .85 = 0.7329428
    +3  : 0.9151429 x .85 = 0.7778715
    +4  : 0.9378571 x .85 = 0.7971785

    still : +1 1 - 0.6262072 = 0.3737928 -> **0.374**   +2 1 - 0.7329428 = 0.2670572 -> **0.267**
            +3 1 - 0.7778715 = 0.2221285 -> **0.222**   +4 1 - 0.7971785 = 0.2028215 -> **0.203**
    late  : +1 0.705 - 0.374 = **0.331**  (model 0.33089)   +2 0.374 - 0.267 = **0.107**  (model 0.10674)
            +3 0.267 - 0.222 = **0.045**  (model 0.04493)   +4 0.222 - 0.203 = **0.019**  (model 0.01931)
    S late = 0.331 + 0.107 + 0.045 + 0.019 = **0.502** ; 0.705 - 0.502 = **0.203** = still_+4 ✓

Of the 0.203: 0.150 permanent (`1 − π`) + ≈**0.053** slow pipeline (week 47: 0.054). Like-for-like: last round's
week-end convention gave **0.699**; this round's single convention gives **0.705** — **+0.006**, the net of an
unchanged `π_deaths` and a 0.126-d later death CDF.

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
driven by `π` and by the *location* of the delay distribution, whereas the speed is driven by the *shape* of the
right tail (alert verification, laboratory queue clearance, burial carry-over, provincial harmonisation, strikes and
insecurity). Assuming them comonotone would artificially narrow the late bars.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.336667, 0.207778, 0.083333, 0.035556) , S = 0.663334 , residual share s4 = 0.336666
             check 0.900 x (0.3367, 0.2078, 0.0833, 0.0356, 0.3367) = (0.303, 0.187, 0.075, 0.032, 0.303) ✓
    deaths : c = (0.469504, 0.151773, 0.063830, 0.026950) , S = 0.712057 , residual share s4 = 0.287943
             check 0.705 x (0.4695, 0.1518, 0.0638, 0.0270, 0.2879) = (0.331, 0.107, 0.045, 0.019, 0.203) ✓

Cumulative residual shares: cases s = (0.663333, 0.455555, 0.372222, 0.336666);
deaths s = (0.530496, 0.378723, 0.314893, 0.287943).

Note that the case `c1` **rose** (0.3133 → 0.3367) even though nothing accelerated: with a flush anchor the `+1`
window covers delays of 7–13 days rather than the 5–11 days a two-day-short anchor implied, i.e. a *later and
fatter* slice of the CDF, so proportionally more of the cohort can arrive in the first catch-up week.

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.470, 0.235, 0.055, 0.020) , s = (0.530, 0.295, 0.240, 0.220)
           SLOW : c = (0.215, 0.180, 0.120, 0.065) , s = (0.785, 0.605, 0.485, 0.420)
    deaths FAST : c = (0.600, 0.145, 0.042, 0.018) , s = (0.400, 0.255, 0.213, 0.195)
           SLOW : c = (0.340, 0.148, 0.098, 0.055) , s = (0.660, 0.512, 0.414, 0.359)

The case FAST corner is pushed slightly further than last round on: **zero unverified alerts and zero uninvestigated
suspects on seven of seven days** with seven provinces transmitting on six of them; the **pending-confirmation queue
at 0.0%** for a second week; the day's laboratory positives equalling the day's confirmations **7 of 7**; **zero
revision on both metrics on all seven days**; and the national isolation column reconciling with the provincial
enumeration for the first time. The case SLOW corner is real because of the **65-sample Ituri laboratory queue of
27 November**, Haut-Uélé's **3 of 13** operational laboratories, the explicit statement that **result delivery in
several provinces is delayed**, the **14.9% fall in sample volume with positivity up 3.22 points**, North Kivu's
**missing alert return on 28 November**, the **newly affected health zone**, the peripheral point-of-entry gaps
(South Kivu 56%, Haut-Uélé 57–71%) and the **absence of any WHO report covering the cohort week**.

The death corners are held close to last round's: the SLOW corner stays extreme on **Ituri's 9, 17 and 5 swab days
against 74, 100 and 81 alerts, its 17 and 18 securing failures (23% and 22%)**, the **28-alert postponement stocks**,
the **unsecured and not-swabbed bodies of 23, 27 and 29 November**, the **two intercepted bodies neither swabbed nor
secured on 29 November**, and the **Ituri 493-death allocation block with no newer reading**. The FAST corner is
supported by North Kivu's second consecutive improvement (77, 92 and 79 swabs on three of four enumerated days;
coverage against burials 79.0%) and by its rise to 60.4% of the week's deaths.

Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.205, 0.490], `c2` to
[0.168, 0.252], `c3` to [0.047, 0.148], `c4` to [0.017, 0.070], `s1`…`s4` to [0.516, 0.800], [0.282, 0.622],
[0.230, 0.500], [0.210, 0.435]; death `c1` to [0.325, 0.615], `c2` to [0.108, 0.212], `c3` to [0.035, 0.108], `c4` to
[0.015, 0.056], `s1`…`s4` to [0.388, 0.672], [0.243, 0.528], [0.199, 0.426], [0.185, 0.372].

**Level ranges.** Cases `U` 90% CI **[0.850, 0.950]** (width 0.100, essentially symmetric now that the anchor
artefact is gone, against last round's asymmetric [0.872, 0.966]); deaths `U` 90% CI **[0.590, 0.795]** (width
0.205, close to last round's 0.212). The corners are derived by re-dilating each CDF to a faster and a slower median
and recomputing `C0 = Σ w F` by hand:

    cases : median 8.895 +/- ~1.5 d
      at 7.4 d (dilate 0.830480) : S F over d=6..0 = .38673+.30342+.22717+.15691+.09182+.04155+.012 = 1.2196
                                   => C0 = 0.17423
      at 10.4 d (dilate 1.167073): S F = .24703+.19577+.14636+.10010+.06041+.03085+.012 = 0.79252
                                   => C0 = 0.11322
      pi in [0.66, 0.80]
      fast/complete corner : 1 - 0.80 x 0.174 = **0.861** ; slow corner : 1 - 0.66 x 0.113 = **0.925**
      widened to **[0.850, 0.950]** to carry the joint tails, the growth-weighting sensitivity and the loss of the
      external WHO cross-check, and to stretch the lower tail towards the notification-date reading

    deaths : median 4.298 +/- ~1.3 d
      at 3.0 d (dilate 0.695990) : S F = .7025+.6502+.5849+.5000+.3538+.1897+.043 = 3.0241 => C0 = 0.43202
      at 5.6 d (dilate 1.299186) : S F = .5219+.4614+.3767+.2899+.2015+.1169+.043 = 2.0113 => C0 = 0.28733
      pi in [0.77, 0.92]
      corners : 1 - 0.92 x 0.432 = **0.603** and 1 - 0.77 x 0.287 = **0.779**
      widened to **[0.590, 0.795]** for the unresolved 56-point contradiction between Ituri's daily swab coverage
      (31.2%) and WHO's last weekly completion figure for the same province (94.6%), the 493-death allocation block,
      the isolation column's definitional break, and the growth-weighting sensitivity of §4.1

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)`, this is done directly on the
log-ratios:

    L(U_cases)  : down ln(0.900/0.850) = ln(1.0588235) = 0.0571583 ;  up ln(0.950/0.900) = ln(1.0555556) = 0.0540672
    L(U_deaths) : down ln(0.705/0.590) = ln(1.1949153) = 0.1780754 ;  up ln(0.795/0.705) = ln(1.1276596) = 0.1201443

    lo90 = median x exp(-sqrt(L_U,down^2 + L_x,down^2))   hi90 = median x exp(+sqrt(L_U,up^2 + L_x,up^2))

Worked example, **case `late_+1`**: median 0.303.

    L_c,down = ln(0.336667/0.205) = ln(1.642278) = 0.496084
    L_c,up   = ln(0.490/0.336667) = ln(1.455446) = 0.375313
    L_down   = sqrt(0.0571583^2 + 0.496084^2) = sqrt(0.003267 + 0.246099) = sqrt(0.249366) = 0.499366
    L_up     = sqrt(0.0540672^2 + 0.375313^2) = sqrt(0.002923 + 0.140860) = sqrt(0.143783) = 0.379187
    lo90 = 0.303 x e^(-0.499366) = 0.303 x 0.606915 = **0.184**
    hi90 = 0.303 x e^(+0.379187) = 0.303 x 1.461096 = **0.443**

Worked example, **death `still_+4`**: median 0.203.

    L_s,down = ln(0.287943/0.185) = ln(1.556449) = 0.442407 ; L_s,up = ln(0.372/0.287943) = ln(1.291919) = 0.256127
    L_down   = sqrt(0.1780754^2 + 0.442407^2) = sqrt(0.031711 + 0.195724) = sqrt(0.227435) = 0.476903
    L_up     = sqrt(0.1201443^2 + 0.256127^2) = sqrt(0.014435 + 0.065601) = sqrt(0.080036) = 0.282906
    lo90 = 0.203 x e^(-0.476903) = 0.203 x 0.620702 = **0.126**
    hi90 = 0.203 x e^(+0.282906) = 0.203 x 1.326981 = **0.269**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.850 | 0.900 | 0.950 |
| cases | late +1 / +2 / +3 / +4 | 0.184 / 0.150 / 0.042 / 0.015 | 0.303 / 0.187 / 0.075 / 0.032 | 0.443 / 0.228 / 0.134 / 0.063 |
| cases | still +1 / +2 / +3 / +4 | 0.461 / 0.253 / 0.206 / 0.188 | 0.597 / 0.410 / 0.335 / 0.303 | 0.726 / 0.562 / 0.452 / 0.394 |
| deaths | unreported_this_week | 0.590 | 0.705 | 0.795 |
| deaths | late +1 / +2 / +3 / +4 | 0.220 / 0.073 / 0.024 / 0.010 | 0.331 / 0.107 / 0.045 / 0.019 | 0.445 / 0.153 / 0.077 / 0.040 |
| deaths | still +1 / +2 / +3 / +4 | 0.261 / 0.166 / 0.136 / 0.126 | 0.374 / 0.267 / 0.222 / 0.203 | 0.488 / 0.380 / 0.307 / 0.269 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median - w_X x (median - lo90)      hi_X = median + w_X x (hi90 - median)

e.g. case `unreported_this_week`: median − lo90 = 0.050, hi90 − median = 0.050, so
lo50 = 0.900 − 0.4100 × 0.050 = 0.880 and hi50 = 0.900 + 0.4100 × 0.050 = 0.921; every other CSV cell is the same two
multiplications, rounded half-up to three decimals. Quantiles do not add, so the identities hold exactly only on the
underlying paths and approximately for the medians (they hold exactly for the medians here by construction,
§4.2/§4.3); the non-increasing-in-k and `≤ unreported_this_week` conditions were checked cell by cell across all 19
quantile levels (§7). Because each column is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k
(and likewise on the high side), monotonicity in k at the two endpoints implies it at every intermediate level.

**What changed relative to last round's intervals.** The case headline moves from [0.872, 0.966] around 0.932 to
[0.850, 0.950] around 0.900 — the shift is the anchor artefact unwinding and the slightly wider, now near-symmetric
band reflects the new testing-contraction uncertainty and the loss of the external cross-check. The death headline
moves from [0.668, 0.880] around 0.784 to [0.590, 0.795] around 0.705, at a very similar width. The case `+1` bar
rises (median 0.292 → 0.303) and the case `+2` bar falls (0.218 → 0.187), both because a flush anchor puts a later,
fatter slice of the CDF into the first catch-up week.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.705) than for cases (0.900) because for ~62.8% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.78-day laboratory leg) and for the other ~37.2%
the death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is
symptom onset, ~8.9 days before it reaches the national count. But *relative to what is still missing*, death
attribution drags longer: once the permanent floor is removed, **0.053 of the 0.203 death residual (26%)** is live
pipeline against **0.033 of the 0.303 case residual (11%)**, and the death CDF reaches only 0.944 at 34 days against
0.965 for cases. The forcing evidence this round is Ituri's third consecutive weekly fall in swab coverage (31.2%)
with 17 and 18 securing failures on two days; the postponement and unsecured-body stock in North Kivu; the two
bodies intercepted and left neither swabbed nor secured on 29 November; the **493-death Ituri allocation block**;
and a mortality picture still resting on a 79.1%-complete onset curve from 3 August.

---

## 5. Implied late counts (context only — NOT a count forecast)

The cohort week is complete, so **no week-end projection is needed this round** — the week's report is the series'
own **480 confirmed cases and 250 confirmed deaths**. (Last round's Saturday and Sunday ratios are retired; their
realised values are recorded in §6.0 for the next time the anchor falls short.)

**Cases.** Weekly absolute delay PMF `q = (0.1001, 0.3030, 0.1865, 0.0757, 0.0319, ≈0.0328 beyond)`; `Σ q = 0.730 =
π` ✓. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series.

    g = 1.057269 (INSP week on week): g^-k = 1, 0.945836, 0.894606, 0.846142, 0.800313, 0.756964
        S q_k g^-k = 0.100100 + 0.286588 + 0.166844 + 0.064053 + 0.025530 + 0.024828 = 0.667943
        => N_cases ~ 480 / 0.667943 = 719
    g = 0.985416 (21-day equivalent, SS3.1): g^-k = 1, 1.014800, 1.029819, 1.045060, 1.060527, 1.076223
        S q_k g^-k = 0.100100 + 0.307484 + 0.192061 + 0.079111 + 0.033831 + 0.035300 = 0.747887
        => N_cases ~ 480 / 0.747887 = 642
    geometric-mean g = sqrt(1.057269 x 0.985416) = 1.020708 : S = 0.706136 => N_cases ~ 480 / 0.706136 = 680

    => central **N_cases(23 - 29 Nov) ~ 680**, plausible range **640-720**.

| DRC cases | fraction | ≈ count (N ≈ 680) |
|---|---|---|
| in this week's report | 0.100 | ~68 |
| late at +1 (w/e 6 Dec) | 0.303 | ~206 |
| late at +2 (w/e 13 Dec) | 0.187 | ~127 |
| late at +3 (w/e 20 Dec) | 0.075 | ~51 |
| late at +4 (w/e 27 Dec) | 0.032 | ~22 |
| **still missing after +4** | **0.303** | **~206** (~184 permanent + ~22 pipeline) |

Sum check: 68 + 206 + 127 + 51 + 22 + 206 = 680 ✓. Note the week's *report* carries 480 confirmations while only
~68 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is
the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.2953, 0.3309, 0.1067, 0.0449, 0.0193, ≈0.0529 beyond)`; `Σ q = 0.850 = π` ✓. `Report_t = 250`.

    g = 1.046025 (INSP week on week): g^-k = 1, 0.956003, 0.913942, 0.873733, 0.835292, 0.798542
        S q_k g^-k = 0.295300 + 0.316341 + 0.097517 + 0.039231 + 0.016121 + 0.042243 = 0.806753
        => N ~ 250 / 0.806753 = 310
    g = 0.989247 (21-day equivalent): g^-k = 1, 1.010870, 1.021857, 1.032963, 1.044190, 1.055539
        S q_k g^-k = 0.295300 + 0.334497 + 0.109032 + 0.046380 + 0.020153 + 0.055838 = 0.861200
        => N ~ 250 / 0.861200 = 290
    geometric-mean g = sqrt(1.046025 x 0.989247) = 1.017239 : S = 0.832953 => N ~ 250 / 0.832953 = 300
    Cross-check via the ascertainment-corrected CFR: 42.24% applied to a cohort roughly one week earlier
    (week 47 re-solved with this round's q and g_geo for cases: 454 / 0.706136 ~ 643) gives 0.4224 x 643 ~ 272.
    Take **N_deaths ~ 290 (range 270-310)** and treat the 272-vs-310 spread as real.

Then on-time ~86; late +1 ~96, +2 ~31, +3 ~13, +4 ~6 (~146 late in total); still missing after +4 ~59 (~44 permanent
+ ~15 pipeline). Sum check: 86 + 96 + 31 + 13 + 6 + 59 = 291 ≈ 290 (rounding). The fractions in the CSV do **not**
depend on this column.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-11-24, cohort week 47) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "Saturday 21 and Sunday 22 November are unobserved; the week-47 report is projected at **≈448 cases / 245 deaths** using Saturday ratios 0.86/0.90 and Sunday ratios 0.93/0.82" | **Actual Sat 21 Nov: 59 cases / 35 deaths; Sun 22 Nov: 65 cases / 22 deaths**; week ending 22 November = **454 cases and 239 deaths**. Projection errors **−1.32%** (cases) and **+2.51%** (deaths), against +2.9% / +3.8% the round before — the newly introduced Saturday ratio helped. Realised ratios: Sat cases **0.894** (assumed 0.86), Sun cases **0.985** (0.93), Sat deaths **0.962** (0.90), Sun deaths **0.604** (0.82) | the week-end ratios are **retired this round** because the anchor is flush and the week is complete; the realised values are recorded here for the next short-anchor round. The case Sunday ratio was clearly too low and the death Sunday ratio too high |
| "Net revision over the cohort week = 0 on cases, **−2 on deaths** (first non-zero death revision since week 43)" | **Zero on both metrics, on all seven days** of week 48. The −2 was a one-week blip, not a trend | the zero-revision finding is reinforced; it is cited in the case FAST corner and is why the case far tail is **not** cut |
| "`π_cases` **raised 0.73 → 0.74**, on the queue reaching zero *and* testing volume +17.1% at flat positivity" | the queue evidence improved further (zero on **7 of 7** days, seven provinces), but **the testing evidence reversed**: matched Mon–Fri volume **−14.9%** with positivity **+3.22 points**, and a **65-sample Ituri laboratory queue** reappeared where there had been none | `π_cases` **cut back to 0.73**. The raise was conditioned on both legs; one leg failed |
| "`π_deaths` **restored to 0.85**; Ituri's eventual coverage cut 0.527 → **0.46**, flagged as the round's biggest judgment call with a plausible range 0.39–0.60; North Kivu held at 0.86" | **Ituri fell again**, to 31.2% — below even the bottom of the stated range, so **0.46 was too high**; **North Kivu improved again**, to 65.2% against alerts and 79.0% against burials, so **0.86 was if anything too low** | Ituri cut to **0.35** on the same 50/50 damping rule; North Kivu raised one notch to **0.87**; others 0.57 → 0.55. Death-weighted coverage **0.699 → 0.672**; `π_deaths` **held at 0.85** because a 2.7-point fall is under half a notch on the established mapping and the offsetting items are large |
| "The national isolation column cannot be used raw (raw would give **2.48 d**); a scaled stock of **1 206** was used instead, worth ±0.004 on the case headline" | the column is now **reproduced to the unit by the narrative on five of seven days** and the provincial enumeration sums to within **8%** of it; the measured seven-day mean **1 180** is within **0.6%** of the epicentre-scaled alternative **1 172.7**. Last round's scaled estimate was, in retrospect, close to right in level | the leg is computed **from the column directly** (1.78 d); the sensitivity between the two methods collapses from ±0.004 to **<0.001** on the case headline. A **definitional break** between 22 and 23 November (2 124 → 1 161) is flagged as the reason the pre-break values were unusable |
| "The alert pipeline reached zero on **five of five observed days**, six of eight provinces; a zero queue among the reporting provinces is not a zero queue nationally" | **zero on seven of seven days**, with **seven** provinces transmitting on six of them — but **North Kivu, the largest contributor, did not transmit on 28 November** | the case FAST corner is pushed a little further (`c1` hi 0.462 → 0.490); the far tail is still **not** raised, for exactly the reason the prior stated |
| "The anchor is two days short; the blend premium is **+0.035 (cases) / +0.085 (deaths)**; readers should compare the pure-B column (0.897 / 0.699)" | the anchor is now **flush**, so A and B coincide and there is no blend | the prior's advice is followed: the like-for-like comparison is **0.897 → 0.900** (cases) and **0.699 → 0.705** (deaths). The printed headline falls 0.932 → 0.900 and 0.784 → 0.705 almost entirely because the artefact unwound |
| "No new health zone during week 47 (68 of 178, 38.2%); the geographic-expansion argument in the case SLOW corner is weakened" | **one new zone, Kibirizi (North Kivu)**, taking the count to **69 of 178 (38.8%)** and health areas to 249 of 3 104 | the geographic-expansion argument is **restored** to the case SLOW corner, which is one reason `c1` SLOW is held at 0.215 rather than raised |
| "**WHO ESR 27** reproduces the series at 15 November to the unit — a fourth consecutive independent confirmation" | **no new WHO external situation report is in the repo**; ESR 27 remains the newest and its weekly pillar figures (alerts, contacts, burial completion, samples) are now **two weeks stale** | the cohort week has **no independent external cross-check**. Both level intervals are widened slightly relative to a round with an ESR (cases 0.094 → 0.100 wide) |
| "The Ituri **493-death allocation block** is static at 16 October, 12 November and 20 November — a tail risk, not a driver" | **no newer reading exists**; 20 November remains the latest | unchanged: retained as a tail risk feeding the death SLOW corner and the far-tail cut |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and — as WHO states explicitly — retrospective additions
enter only the cumulative totals, so the occurrence-week cohort's fill-in is not visible in the repo at any lag.
Everything scoreable above is a test of the *inputs* to the estimate (revision behaviour, testing direction, queue
size, swab coverage and carry-over, the isolation-column convention, the week-end ratios, the external cross-check),
not of the estimate itself. That is uncertainty 1 and it dominates all the others.

### 6.1 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is essentially not
   revised (§3.2) and was zero-revision on all fourteen metric-days this round. If the cohort were defined by
   notification/detection date — what INSP actually tabulates day to day — horizon-0 truncation would collapse to
   the aggregation leg alone (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched towards
   that reading (cases lo90 0.850, deaths lo90 0.590) but not all the way.
2. **The round-on-round move is almost entirely a vintage artefact unwinding, and should be read that way.** The
   headline fell 0.932 → 0.900 (cases) and 0.784 → 0.705 (deaths), but the like-for-like week-end readings moved
   0.897 → 0.900 and 0.699 → 0.705. Any narrative that reads this as "reporting improved sharply" is wrong. The one
   genuine improvement is in the *frame*, not the epidemic: this is the first round in which the cohort week is
   fully observed, so the estimate rests on seven measured days rather than five.
3. **Ituri's third consecutive swab-coverage fall is the round's biggest judgment call, and the contradicting
   source is now stale.** INSP's daily lines give Ituri 42, 9, 17, 5 and 56 bodies swabbed against 83, 74, 100, 81
   and 76 alerts (five-day coverage 31.16%); WHO's last weekly table (week 46, two weeks old) gave Ituri completing
   679 of 718 burial requests (94.6%). Completion is not swab coverage, but the gap is 63 points and there is no
   newer WHO reading to adjudicate it. Ituri's eventual coverage could plausibly be anywhere between 0.28 and 0.50.
   At 0.45 the death-weighted coverage would be ~0.708, the death→swab leg ~1.038 d and the death headline ~0.701;
   at 0.28 coverage would be ~0.647, the leg ~1.158 d and the headline ~0.709 — i.e. about **±0.004** on the
   headline, but considerably more on the `+3`/`+4` profile.
4. **The isolation column's definitional break.** The column falls 2 124 → 1 161 between 22 and 23 November, a 45%
   one-day drop that cannot be real. The post-break values are corroborated to the unit on five of seven days and
   reconcile with the provincial enumeration, and the epicentre-scaled alternative agrees to 0.6%, so the leg
   (1.78 d) is well pinned *within* the new regime. But the break means the round-on-round change in the leg
   (1.59 → 1.78 d) partly reflects a change of measurement, not only of reality. Ituri's 28 November split also
   carries a 2-unit internal residual (135 + 236 = 371 against a stated 369).
5. **The implied true CFR of 42.24% is 0.24 points above the historical band** (40.8–42.0%) — the closest it has
   been for several rounds, and improved by 0.50 points because `π_cases` was cut while `π_deaths` was held. It
   remains a standing warning that `π_deaths / π_cases` may be too close to 1, i.e. that non-fatal ascertainment is
   worse than modelled. **The `+4` residual is the bridge to the separately estimated permanent undercount and
   should be reconciled against it, not read as an independent estimate of it.**
6. **The zero alert queue is still not a national measurement.** Verification and investigation were 100% on all
   seven days with zero uninvestigated suspects, but **North Kivu — 53% of the week's cases and 60% of its deaths —
   did not transmit alert data on 28 November**, and one of the eight affected provinces is absent from the cascade
   throughout. A zero queue among the reporting provinces is not a zero queue nationally, which is why the case far
   tail was not raised and the SLOW corner was not softened.
7. **The testing contraction could be a denominator artefact rather than a real narrowing.** The published positivity
   rates do not equal positives ÷ samples on at least three cohort days (25 Nov 18.4% vs 13.5%; 27 Nov 13.8% vs
   12.1%; 26 Nov 11.6% vs 10.9%), so the provincial lines evidently mix new samples, control re-samples and samples
   from deaths in ways that differ day to day. Both the analysed-denominator series (10.39% → 13.61%) and the
   published series (10.68% → 12.23% on matched days) point the same way, which is why the cut to `π_cases` is only
   one notch and not two.
8. **North Kivu's single-day swab anomalies recur every week.** One swab against 52 burials on 25 November follows
   5 and 2 in week 47 and 4 and 7 in week 46, always inside a week of otherwise normal counts. If these are partial
   enumerations, North Kivu's true coverage is nearer 0.81 than 0.65, death-weighted coverage nearer 0.77,
   `π_deaths` arguably 0.87 and the death headline ~0.698 with a lighter `+3`/`+4` profile. The repo does not let
   the two readings be separated.
9. **Named security, labour and acceptance disruptions affected the cohort week and have no stated resolution.** IPC
   team and input shortages at Mandima, Nyankunde and Mambasa; strike movements at Tchomia; insecurity at Nizi and
   Mangala; control points non-functional at Avakubi (Nia-Nia) and Iga Barrière (Nizi); refusals of transfer and
   unavailability of ambulances in Ituri on 23–24 November; community resistance and refusal of burial materials at
   Musienene, Mutwanga and Kalunguta on 27 November; logistical and security constraints at Oicha and Vuhovi on
   26 November; the withdrawal of the vehicle dedicated to result delivery. Such disruptions produce multi-week
   drags rather than one-week dips.
10. **Signals the permitted evidence does not let me assess.** There is no line list with paired onset and report
    dates for the cohort week — the only onset-curve completeness figure in the repo is the 3 August reading
    (3 066 of 3 874 = 79.1%), now seventeen weeks stale. There is no published aggregate turnaround time, and none
    was sought. There is no way to observe an occurrence-week cohort filling in, because INSP does not revise by
    occurrence date. **There is no WHO report covering the cohort week**, so no independent confirmation of the
    week's increments and no week-47 or week-48 figures for alerts, contacts, burial completion or sample volumes.
    There are no Ituri swab counts for 24 and 29 November, no North Kivu swab counts for 23, 28 and 29 November, no
    North Kivu burial-alert counts for 23 and 29 November, and no North Kivu alert-cascade return for 28 November.
    There is no newer reading of the Ituri 493-death allocation block. The repo does not publish how many postponed
    or unsecured bodies are ultimately swabbed, nor how many of the 65 Ituri samples pending on 27 November were
    subsequently positive.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4; the only tie is in the death `late_+4` row, where
  lo20 = lo10 = 0.018 after rounding — ties satisfy the `≤` ordering).
- **Cases:** Σ late = 0.303 + 0.187 + 0.075 + 0.032 = 0.597; 0.900 − 0.597 = 0.303 = `still_+4` ✓.
  `still` = 0.597 / 0.410 / 0.335 / 0.303 = 0.900 − cumulative late (0.303 / 0.490 / 0.565 / 0.597) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.331 + 0.107 + 0.045 + 0.019 = 0.502; 0.705 − 0.502 = 0.203 = `still_+4` ✓.
  `still` = 0.374 / 0.267 / 0.222 / 0.203 = 0.705 − cumulative late (0.331 / 0.438 / 0.483 / 0.502) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.726 against cases
  `unreported_this_week` hi90 0.950 ✓ and lo90 0.461 against 0.850 ✓; deaths `still_+1` hi90 0.488 against 0.795 ✓
  and lo90 0.261 against 0.590 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4).
- Horizon week-endings 2026-12-06 / 12-13 / 12-20 / 12-27 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays, and
  the first four Sundays strictly after `forecast_date` 2026-12-01 ✓); `horizon_week_ending` for horizon 0 is
  `current_week_ending` 2026-11-29 ✓.
- `anchor_date` 2026-11-29 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**12 366 / 6 082**, SitRep N°199) ✓; `current_week_ending` 2026-11-29 is the latest
  Sunday on or before `forecast_date` 2026-12-01 ✓, and the two coincide ✓.
- No existing file was overwritten: `forecasts/future_underreporting/2026-12-01.csv` and
  `reasoning/2026-12-01_future-underreporting.md` are new; the 2026-11-24 and earlier rounds are untouched.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced
  delay distribution was used; no laboratory, sampling, diagnostic, clinical, infection-prevention, dosing,
  vaccination or other operational-protocol material was used or reproduced — only population-level surveillance
  aggregates (counts, coverage rates, verification, investigation and transfer percentages, sample volumes,
  positivity and counts under analysis, isolation, bed, burial-alert, burial, postponement and swab-failure stocks,
  contact-follow-up denominators and rates, and point-of-entry reporting completeness).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
