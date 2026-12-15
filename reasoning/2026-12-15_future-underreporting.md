# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-12-15** · information cutoff **2026-12-15T06:08Z** · `anchor_date` **2026-12-12** ·
`current_week_ending` **2026-12-13** (ISO week 51, Mon 7 Dec → Sun 13 Dec). Companion CSV:
`forecasts/future_underreporting/2026-12-15.csv` (**18 rows = DRC × 2 metrics × 9 quantities**, 19-column quantile
header). First run for this date, no `_v` suffix; no existing file was overwritten.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (by symptom
onset) and deaths (by date of death) that truly occurred in **7 December → 13 December 2026** *and will eventually
be reported as confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports**
in each of the four following weekly reports. It is **not** a four-week incidence forecast and **not** the
permanent-undercount estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are
excluded from the denominator and estimated separately (the underreporting task). `still_unreported_fraction` at
`+4` is the bridge to that separate estimate.

**Prior.** No `prior_forecasts/` mount this session. The previous round's in-repo files —
`forecasts/future_underreporting/2026-12-08.csv` and `reasoning/2026-12-08_future-underreporting.md` (cohort week
50, 30 November – 6 December) — are treated as the mounted previous forecast, scored in §6.0 and revised, not
copied.

**Five headline changes this round.**

1. **The zero alert-investigation queue broke.** For three consecutive weeks the national alert cascade showed
   100% verification and **zero** validated suspects left uninvestigated. This week it shows **335 uninvestigated
   validated-suspect-days over six days** (122 on 9 Dec, 69 on 10 Dec, 71 on 11 Dec, 73 on 12 Dec) and **88
   unverified alerts on 8 December** — the first non-100% verification day in four weeks. On the prior rounds'
   convention this is **≈11.4% of the week's confirmations implicitly pending**, against 0.0% in each of weeks 47,
   48 and 50 (§3.3). A new **+0.13-day investigation-queue leg** enters the delay model.
2. **The laboratory analysis queue, by contrast, largely cleared.** The named not-analysed stock in the two
   epicentre provinces fell **200 → 49 sample-days (−75.5%)**, i.e. from 0.376 to **0.100 days of throughput**
   (§3.3). The two moves nearly offset: the combined alert + laboratory/isolation leg goes **1.53 → 1.57 d**.
3. **Case-pathway mix swung back towards the fast pathway.** Community (post-mortem-confirmed) deaths were
   **121 of the week's 370 confirmations (32.70%)**, against **40.31%** last week — 7.6 points of weight moved
   *out* of the slowest pathway. That alone shortens the case delay and offsets the longer legs; the case median
   is essentially flat at **6.75 d** (6.70 d last round).
4. **Post-mortem ascertainment split: Ituri up again, North Kivu down.** Ituri swab coverage against burial alerts
   **56.6% → 72.2%** (31.2% two weeks ago); North Kivu **88.8% → 74.2%**, driven by a single collapsed day
   (**2 of 62 bodies swabbed on 8 December, with eight swab failures**). Death-weighted national post-mortem
   coverage still rises **0.710 → 0.770 (+6.0 points)**, so `π_deaths` is raised **0.86 → 0.87**. The implied true
   CFR falls to **41.91%**, back *inside* the historical 40.8–42.0% band for the first time in several rounds.
5. **Zero revision again — and this week it is mechanically verifiable.** `github_parser_conflicts` now carries an
   entry for **every day 6–12 December** in which the parser extracted the SitRep's *daily new* cell instead of the
   cumulative. Those parser values (**82, 48, 68, 81, 68, 53, 52** cases and **52, 32, 29, 50, 50, 30, 23** deaths)
   equal the day-on-day differences of the retained GitHub cumulative series **exactly, on all seven days and both
   metrics** — an independent machine check that stated-new = cumulative-difference, i.e. **zero retrospective
   revision** (§3.2).

**Net effect.** The case headline rises very slightly (0.903 → **0.906**; like-for-like week-end basis
0.890 → 0.893) and the death headline falls slightly (0.719 → **0.715**; week-end 0.696 → 0.693). The case
backfill is marginally faster at `+1` (`late_+1` 0.407 → 0.411) but the **uncertainty on the speed is re-shaped**:
the fast corner is pulled in and the slow corner pushed out, because the alert-investigation queue reappeared.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation. Rows re-read 2026-11-01 → **2026-12-12**; last row `DRC,2026-12-12,13210,6598,3721,,,1082,`. Cohort days 7–12 Dec all present; **2026-12-13 is absent**. The 2026-11-02 gap, the 2026-10-07 / 2026-10-08 blanks and the 2026-10-25 isolation blank persist. Isolation inside the cohort week: 1 013, 1 073, 1 082, 1 053, 1 083, 1 082 (§3.4) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror `latest_date` **2026-12-12** for cases, deaths, recovered and isolation, `latest_value` **13 210 / 6 598 / 3 721 / 1 082**. `insp_fallback` `date "2026-12-12"`, `report_number "212"`, `post_url` `insp.cd/sitrep-n212-mve-bdbv-12-12-2026/`, `values: {}` (all four grid indicators found). **Seven new `github_parser_conflicts` entries, 2026-12-06 → 2026-12-12**, all `github_retained`, in which the parser value is the day's *new* count — used as the zero-revision cross-check in §3.2. No new `insp_gap_fallbacks` (newest 2026-10-23). Suspect columns still end 2026-08-04 / 2026-07-11. The 2026-12-11 source file is named `SitRep_N211_11-12-2026_corrige_VF.pdf` ("corrigé"), noted in §2e |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for a tenth consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1328): day-by-day narrative for SitReps **N°206 → N°212** (6–12 Dec) — daily new confirmed cases with provincial split, confirmed deaths split community / treatment-centre, national cumulative totals, affected-health-zone counts (**69 of 178, 38.8%; 249 of 3 104 health areas, 8.0%** — repeated verbatim ahead of all seven reports), five of eight provinces notifying no new case on 11 and 12 Dec, and **19 health zones at ≥42 days without a confirmed case**. `report_history` (lines ~1305–1318) confirms **D+1 publication**: `2026-12-12_INSP_report.pdf` carries `date_report` **2026-12-13**, i.e. published before the cutoff; there is **no report with a 13 December data day**. Ituri record (line 2651): provincial cumulative **8 590 / 4 089** at 12 Dec, **8 452 / 4 014** at 6 Dec. North Kivu record (line 7890): **3 863 / 2 212** at 12 Dec, **3 642 / 2 073** at 6 Dec. Haut-Uélé record (line 22617): **608 / 252** at 12 Dec. The newest WHO/AfroWHO report in `report_history` is still dated **2026-11-15** — **no WHO report covers the cohort week**, for a third consecutive round |
| `data/npi-summaries/npi_summary.json` | line 1198 (**national alert cascade 7–12 Dec**: alerts, living/death split, verification, validation, invalidation, investigation, transfer, provinces transmitting); 2615 (**contact follow-up 7–12 Dec** with numerators, denominators and provincial rates); 3848 (**Ituri safe-and-dignified-burial alerts, burials, bodies swabbed, failures and postponements 7, 8, 9, 11, 12 Dec**); 5041 (**provincial laboratory enumeration 7–12 Dec**: samples received vs analysed, positivity, Tshopo's and Bas-Uele's backlogs); 7705 (**patients in isolation with provincial confirmed/suspected splits 7–12 Dec**); 10041 (point-of-entry/control traveller volumes, screening and report completeness); 11655, 17398 (ring activation and decontamination coverage); 18366 (**North Kivu burial pillar 7–12 Dec** incl. postponements and unsecured bodies); 23036 (**named strike / labour disruptions 7–9 Dec**); 24870 (Tshopo burial line); 26551 (Haut-Uele burial line); 8763, 13391, 19638, 20586, 22146, 22600, 23959, 24447, 25618, 27157, 27880 and others (logistics, IPC, community engagement, psychosocial — read, not used for any quantity) |
| `data/context-summaries/context_summary.json` | **48602 (WHO's onset→report delay: median 5 days, 90th percentile 14 days; weeks 44–46 incomplete — data as of 15 November 2026, unchanged and now four weeks stale)**; 4852 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**; WHO's warning on **retrospective data reconciliation (batch reporting)**; the **3 066 of 3 874 = 79.1%** onset-curve completeness at 3 August — **still the newest such reading**); 17035 (**the Ituri health-zone table still carrying 493 confirmed deaths "to be allocated", latest reading 20 November — no newer one**); 28998 (WHO's **median eight days from symptom onset to death, with almost half of deaths in the first week of illness**); 6256 (contact follow-up 10–12 Dec, corroborating line 2615); 7300 and 19379 (**Haut-Uele point-of-entry reporting completeness 23.5% on 9 Dec and 29.4% (five of 17 points) on 12 Dec**); 8796 (**Ituri alert cascade 10 Dec: 155 of 159 validated suspects investigated, four remaining uninvestigated**); 9620 (**analysis backlogs persisted in the smaller provinces**: Tshopo's single analysed sample, Bas-Uele's 22 carried-over and 36 in-transit samples, North Kivu's six pending on 12 Dec — used only as counts of samples pending); 13789 (**only 18 of Ituri's 38 ambulances operational on 9 December**); 17753 (burial pillar 11–12 Dec, corroborating line 18366) |
| `data/pharma-summaries/pharma_summary.json` | not used for any quantity; no clinical, dosing or vaccination content was read or used |

**Safety boundary.** Only population-level surveillance aggregates were taken: counts, coverage rates,
verification / investigation / transfer percentages, sample *volumes*, *positivity* and counts *received vs
analysed*, isolation and bed stocks, burial-alert, burial, postponement and swab-failure counts, contact-follow-up
denominators and rates, point-of-entry traveller volumes and reporting completeness, and WHO's published aggregate
delay percentiles. **No laboratory, sampling, diagnostic, clinical-management, infection-prevention, dosing,
vaccination or other operational-protocol content was retrieved, restated or used, and none is reproduced here.**
Several source records mix such material with the epidemiological aggregate (the laboratory, case-management, IPC,
decontamination and logistics paragraphs in particular); in every case only the aggregate was used and the rest
ignored. In particular, `context_summary.json` line 9620 mixes sample-handling and equipment description with the
counts of samples pending; **only the pending counts and the high-level statement that analysis backlogs persisted
in the smaller provinces were taken**, and the handling, storage, reagent and specimen-quality material was
skipped and is not reproduced. Where a passage could not be separated cleanly it was left out. No per-specimen
turnaround time was sought or used.

---

## 2. Frame

**a) Calendar.** The pipeline contract states that 2026-12-13 and 2026-12-20 are Sundays; checked by hand against
the previous round's established Sunday 2026-12-06 (6 Dec + 7 = 13 Dec ✓, +14 = 20 Dec ✓). `forecast_date`
2026-12-15 is the following Tuesday (13 Dec + 2 ✓). `current_week_ending` = the latest Sunday on or before
`forecast_date` = **2026-12-13**. The cohort is Mon **2026-12-07** → Sun **2026-12-13** (ISO week 51).

**b) Anchor — one day short, again.** The processed CSV's last row with cumulative confirmed cases or deaths is
**2026-12-12** (**13 210 / 6 598**, INSP SitRep N°212). So `anchor_date = 2026-12-12`, `anchor` = **13 210
cumulative confirmed cases** and **6 598 cumulative confirmed deaths**. The anchor gap to `current_week_ending` is
**1 day** (prior rounds: 0, 2, 1, 1, 1, 1 …). Publication is D+1, so the 12 December data point was published on
13 December, before the 2026-12-15T06:08Z cutoff; the 13 December data point would be published on 14 December but
is **not in the repo**. Effective publication gap anchor → `forecast_date` = **3 days**.

**c) Reconstructed daily series for the cohort week** (SitReps N°206–N°212; every value cross-checked against the
CSV; Sunday 6 December shown as the pivot day):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE |
|---|---|---|---|---|---|---|
| Sun 6 Dec | N°206 | 12 840 ✓CSV | 82 (NK 49, Ituri 32, HU 1) | 6 384 ✓CSV | 52 | 36 + 16 |
| **Mon 7 Dec** | N°207 | **12 888** ✓CSV | **48** (NK 36, Ituri 11, HU 1) | **6 416** ✓CSV | **32** | 15 + 17 |
| **Tue 8 Dec** | N°208 | **12 956** ✓CSV | **68** (NK 38, Ituri 28, HU 2) | **6 445** ✓CSV | **29** | 15 + 14 |
| **Wed 9 Dec** | N°209 | **13 037** ✓CSV | **81** (NK 41, Ituri 39, Tshopo 1) | **6 495** ✓CSV | **50** | 35 + 15 |
| **Thu 10 Dec** | N°210 | **13 105** ✓CSV | **68** (NK 42, Ituri 24, HU 2) | **6 545** ✓CSV | **50** | 27 + 23 |
| **Fri 11 Dec** | N°211 | **13 158** ✓CSV | **53** (NK 29, Ituri 22, HU 2) | **6 575** ✓CSV | **30** | 15 + 15 |
| **Sat 12 Dec** | N°212 | **13 210** ✓CSV | **52** (NK 35, Ituri 14, HU 3) | **6 598** ✓CSV | **23** | 14 + 9 |
| *Sun 13 Dec* | — | *unobserved* | *~64 (projected, §5)* | *unobserved* | *~32 (projected)* | — |

Province sums check on every observed cohort day: 36+11+1 = 48 ✓; 38+28+2 = 68 ✓; 41+39+1 = 81 ✓; 42+24+2 = 68 ✓;
29+22+2 = 53 ✓; 35+14+3 = 52 ✓.
Death splits: 15+17 = 32 ✓; 15+14 = 29 ✓; 35+15 = 50 ✓; 27+23 = 50 ✓; 15+15 = 30 ✓; 14+9 = 23 ✓.

Six-day cohort totals (7–12 Dec), from the cumulative series:
cases 13 210 − 12 840 = **370**; stated 48+68+81+68+53+52 = **370** ⇒ **revision 0**;
deaths 6 598 − 6 384 = **214**; stated 32+29+50+50+30+23 = **214** ⇒ **revision 0**.
**Both metrics clean on all six observed days** — a third consecutive zero-revision week on both.

Provincial cross-check (from `spread_summary.json`):
**Ituri** 8 452 / 4 014 (6 Dec) → **8 590 / 4 089** (12 Dec): cases 8 590 − 8 452 = **138** = 11+28+39+24+22+14 ✓;
deaths 4 089 − 4 014 = **75**.
**North Kivu** 3 642 / 2 073 (6 Dec) → **3 863 / 2 212** (12 Dec): cases 3 863 − 3 642 = **221** =
36+38+41+42+29+35 ✓; deaths 2 212 − 2 073 = **139**.
**Others** = 370 − 138 − 221 = **11** cases and 214 − 75 − 139 = **0** deaths. Every provincial chain closes.
(The zero is corroborated day by day: Ituri's stated daily deaths 9, 9, 20, 18, 15, 4 = 75 and the national
residual 23, 20, 30, 32, 15, 19 = 139 account for the whole national total, so Haut-Uélé, Tshopo and the five
other provinces confirmed **no** death in the cohort week.)

Death shares used in §3.3 and §4.1e: **Ituri 75/214 = 0.350467**, **North Kivu 139/214 = 0.649533**,
**others 0.000000** (sum 1.000000 ✓). Case shares: Ituri 138/370 = 0.372973, North Kivu 221/370 = 0.597297,
others 11/370 = 0.029730 — the two epicentre provinces carry **97.03%** of the week's confirmations and **100%**
of its confirmed deaths.

**d) Country scope — DRC only, as specified.** No non-DRC figure enters this CSV.

**e) Repo-series integrity — clean on both metrics, with a new parser artefact.**

- The narrative's cumulative totals equal the CSV on **all seven** days 6–12 December (12 840 / 6 384;
  12 888 / 6 416; 12 956 / 6 445; 13 037 / 6 495; 13 105 / 6 545; 13 158 / 6 575; 13 210 / 6 598).
- `github_parser_conflicts` carries a **new entry for each of 6–12 December** in which the parser extracted the
  day's *new* count rather than the cumulative; all were resolved `github_retained`. This is a parser/layout
  artefact, not a data conflict, and it is **used as evidence**, not as a warning: see §3.2.
- `outdated_INSP_reports.csv` unchanged; no new `insp_gap_fallbacks`.
- The 11 December source PDF is named `..._corrige_VF.pdf` ("corrected"), i.e. INSP itself reissued that day's
  report. The retained value (13 158 / 6 575) reconciles exactly with both neighbours and with the stated daily
  increments, so the correction left no residue in the series.
- **No new WHO external situation report.** The newest WHO/AfroWHO item in `report_history` is dated
  **2026-11-15**, so for a **third** consecutive round the cohort week has **no independent external
  corroboration**, and WHO's weekly pillar figures are now **four weeks stale**.

*Disagreements with the series, noted:*
1. **The alert cascade's published validation percentage for 8 December does not match its own counts.** INSP
   states 5 944 alerts, 5 856 verified (98.5% ✓), 566 validated "(6.4%)" and 5 290 invalidated (89% ✓). But
   566/5 944 = 9.52% and 566/5 856 = 9.67%; neither is 6.4%. The *counts* are internally consistent
   (566 + 5 290 = 5 856 = verified ✓), so the counts are used and the printed percentage is ignored.
2. **The provincial isolation enumeration does not sum to the national column** on 7, 10, 11 and 12 December
   (e.g. 7 Dec: North Kivu 616 + Ituri 321 + Haut-Uele 21 = 958 against 1 013). The column is corroborated **to the
   unit on 8 and 9 December** (1 073 and 1 082), so the column is used (§3.4). The epicentre-scaling cross-check
   gives 1 112 against the column's 1 064 — a **4.5% gap**, wider than last round's 0.37%; the sensitivity is
   stated in §3.4.
3. **Ituri's isolation split carries a 3-unit residual on 11 December** (113 + 203 = 316 against 319). Component
   figures are used and the residual noted.
4. **Ituri's burial carry-over does not always match the previous day's stated postponement** (8 Dec says "eight
   postponed from the previous day" against 7 Dec's stated 8 ✓; 9 Dec says 13 against 8 Dec's stated 14 ✗).
   One-unit mismatches; both readings used only through six-day sums.
5. **North Kivu's burial carry-over mismatches are larger** (9 Dec opens with "72 postponed from the previous day"
   against 8 Dec's stated 89; 10 Dec opens with "98 carried over" against 9 Dec's stated 76). The convention
   (postponed *to* vs carried *from*) is not stated consistently. Handled by pooling in §3.3.
6. **There is no Ituri burial line for 10 December** — the record jumps 9 → 11 December. Ituri burial coverage is
   therefore computed on **five** of six cohort days.
7. **Sunday 13 December is unobserved** and has to be projected (§5) for the context counts; the CSV fractions do
   not depend on that projection.

*Unresolved items carried forward:* the missing 2026-11-02 data day; the 2026-10-07 / 2026-10-08 blanks; the
9 065/9 066 conflict at 11 October; the 2026-08-05 blank; the 2026-10-27 isolation conflict (936 vs 36); the
suspect columns ending 2026-08-04 / 2026-07-11; the mislabelled `national_suspected_cases_in_isolation` column;
the `insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25; and the 30 October `5058` vs `5372` death
conflict.

**f) Horizons.** `+1` **2026-12-20**, `+2` **2026-12-27**, `+3` **2027-01-03**, `+4` **2027-01-10**
(= `current_week_ending` + 7 / 14 / 21 / 28 d). Day-of-week arithmetic by hand: 13 Dec + 7 = 20 Dec (Sunday,
confirmed by the contract); 20 Dec + 7 = 27 Dec; December has 31 days, so 27 Dec + 7 = 3 Jan 2027; 3 Jan + 7 =
10 Jan 2027. All four are Sundays and are the first four Sundays strictly after `forecast_date` 2026-12-15.

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments

| week ending | cases cum | Δ cases | deaths cum | Δ deaths | incremental CFR |
|---|---|---|---|---|---|
| 2026-11-08 | 10 990 | 458 | 5 354 | 228 | 49.78% |
| 2026-11-15 | 11 432 | 442 | 5 593 | 239 | 54.07% |
| 2026-11-22 | 11 886 | 454 | 5 832 | 239 | 52.64% |
| 2026-11-29 | 12 366 | 480 | 6 082 | 250 | 52.08% |
| **2026-12-06 (now complete)** | **12 840** | **474** | **6 384** | **302** | **63.71%** |
| **2026-12-13 (cohort, 6 of 7 days observed)** | **13 210 (Sat)** | **370 in 6 d** | **6 598 (Sat)** | **214 in 6 d** | **57.84%** |

    matched Mon-Sat : cases 370 / 392 = 0.943878 => -5.61% ; deaths 214 / 250 = 0.856000 => -14.40%
    matched Mon-Fri : cases 318 / 302 = 1.052980 => +5.30% ; deaths 191 / 207 = 0.922705 => -7.73%
    full-week projection (Sunday ratios, SS5) : cases ~434 , deaths ~246
      => week on week  cases 434/474 = 0.915612 (-8.44%) ; deaths 246/302 = 0.814570 (-18.54%)
    cumulative CFR : 6 598 / 13 210 = 49.947%   (6 Dec 49.720% ; 29 Nov 49.183%)

**The incremental CFR fell back towards its band.** It oscillated between 45% and 56% from September to November,
spiked to 63.71% in the (now complete) week ending 6 December, and is **57.84%** on the six observed cohort days
with a projected full-week ~58.1%. Deaths per day fell **−14.4%** on the matched Mon–Sat window while cases per day
fell only **−5.6%**. That is the arithmetic counterpart of §3.3's finding that the *post-mortem* detection share
dropped (40.31% → 32.70% of confirmations), i.e. last week's CFR spike was in large part a burst of community-death
ascertainment and is now partly unwinding.

**The 21-day and 14-day readings.**

    weeks 49-51 (23 Nov - 13 Dec)  : 13 274 - 11 886 = 1 388 cases ;  6 630 - 5 832 = 798 deaths
    weeks 46-48 ( 2 Nov - 22 Nov)  : 11 886 - 10 532 = 1 354 cases ;  5 832 - 5 126 = 706 deaths
    cases  : 1 388/1 354 = 1.025111 , ln = 0.0247996 , /3 = 0.0082665 , exp = 1.008301 => +0.83% / week
    deaths :   798/  706 = 1.130312 , ln = 0.1224875 , /3 = 0.0408292 , exp = 1.041674 => +4.17% / week

    weeks 50-51 (30 Nov - 13 Dec)  : 13 274 - 12 366 =   908 cases ;  6 630 - 6 082 = 548 deaths
    weeks 48-49 (16 Nov - 29 Nov)  : 12 366 - 11 432 =   934 cases ;  6 082 - 5 593 = 489 deaths
    cases  :   908/  934 = 0.972163 , ln = -0.028232 , /2 = -0.014116 , exp = 0.985983 => -1.40% / week
    deaths :   548/  489 = 1.120654 , ln =  0.113904 , /2 =  0.056952 , exp = 1.058605 => +5.86% / week

**For both metrics the readings now bracket zero** (cases −8.4% / −1.4% / +0.8%; deaths −18.5% / +5.9% / +4.2%).
Last round deaths were unambiguously rising, which biased uniform within-week weights; this round they are not, so
**uniform weights stand for both metrics** and the sensitivity (§4.1d) is **−0.002 (cases)** and **+0.003
(deaths)** in the two directions, i.e. genuinely two-sided.

**No geographic expansion, and contraction appearing.** The national count held at **69 of 178 health zones
(38.8%)** and **249 of 3 104 health areas (8.0%)** across eight provinces on every day of the cohort week — the
sentence is repeated verbatim ahead of SitReps N°206 through N°212. On 11 and 12 December **five of the eight
affected provinces notified no new case**, and INSP reports **19 health zones at ≥42 days without a new confirmed
case** with 5 more between 22 and 41 days.

### 3.2 Measured retrospective (backfill) magnitudes — zero on both metrics, mechanically verified

Cases (stated new vs cumulative difference, day by day):

      7 Dec  12888 - 12840 = 48 ; stated 48 => 0
      8 Dec  12956 - 12888 = 68 ; stated 68 => 0
      9 Dec  13037 - 12956 = 81 ; stated 81 => 0
     10 Dec  13105 - 13037 = 68 ; stated 68 => 0
     11 Dec  13158 - 13105 = 53 ; stated 53 => 0
     12 Dec  13210 - 13158 = 52 ; stated 52 => 0
     -----------------------------------------------------
     net revision over the six observed cohort days = 0

Deaths:

      7 Dec  6416 - 6384 = 32 ; stated 32 => 0
      8 Dec  6445 - 6416 = 29 ; stated 29 => 0
      9 Dec  6495 - 6445 = 50 ; stated 50 => 0
     10 Dec  6545 - 6495 = 50 ; stated 50 => 0
     11 Dec  6575 - 6545 = 30 ; stated 30 => 0
     12 Dec  6598 - 6575 = 23 ; stated 23 => 0
     -----------------------------------------------------
     net revision over the six observed cohort days = 0

**An independent machine check.** `DRC_numerical_data_daily_metadata.json` records, for every day 6–12 December, a
`github_parser_conflicts` entry in which the PDF parser returned the SitRep's *daily new* grid cell. Those values —
cases **82, 48, 68, 81, 68, 53, 52**; deaths **52, 32, 29, 50, 50, 30, 23** — equal the day-on-day differences of
the retained GitHub cumulative series on **all seven days and both metrics**. Two independent extractions of the
same PDFs (one reading the cumulative cell, one the new-cases cell) therefore agree exactly. This is the strongest
zero-revision evidence any round of this series has had, and it is **why the far tail is not widened on
notification-stability grounds** even though other signals deteriorated.

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 →
0 → 0 → 0 → 0 → −1 → −10 (w43) → +3 (w44) → 0 (w45) → 0 (w46) → 0 (w47) → 0 (w48) → 0 (w50) → **0 (w51)**.
Death side: +15 (w32) → +3 (w33) → 0 (w34–w42) → −1 (w43) → 0 (w44–w46) → −2 (w47) → 0 (w48) → 0 (w50) →
**0 (w51)**.

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They
say nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives; cases with
onset in 7–13 December that are not yet confirmed simply appear in *later* weeks' notification counts. That is
precisely the recoverable delay estimated here, and it is why `unreported_this_week` is large while measured
retrospective revision is 0.

**The death *attribution* block: 493, still no new reading.** `context_summary.json` line 17035 shows the **Ituri
health-zone table carrying 493 confirmed deaths as "to be allocated"**, the same figure as on 16 October,
12 November and 20 November. There is **no reading inside or after the cohort week** (now 22 days stale against the
anchor), so the block is carried forward unchanged as a tail risk, not as a driver.

### 3.3 Confounders: the lab queue cleared, the alert-investigation queue reappeared

*Alert cascade — the zero-queue run ends* (`npi_summary.json` line 1198):

| day | alerts | living + deaths | verified | validated | % of alerts | investigated | **uninvestigated** | transferred | provinces |
|---|---|---|---|---|---|---|---|---|---|
| **7 Dec** | 4 400 | 4 262 + 138 | **100%** | 499 | 11.3 | 499 | **0** | 262 | 7 |
| **8 Dec** | 5 944 | 5 765 + 179 | **5 856 (98.5%)** | 566 | 9.5 | 566 | **0** | 385 | 7 |
| **9 Dec** | 4 955 | 4 775 + 180 | **100%** | 566 | 11.4 | **444 (78.4%)** | **122** | 267 | 7 |
| **10 Dec** | 4 593 | 4 450 + 143 | **100%** | 439 | 9.6 | **370 (84.3%)** | **69** | 216 | 7 |
| **11 Dec** | 4 849 | 4 651 + 198 | **100%** | 510 | 10.5 | **439 (86.1%)** | **71** | 275 | 7 |
| **12 Dec** | 4 787 | 4 582 + 205 | **100%** | 447 | 9.3 | **374 (83.7%)** | **73** | 219 | 7 |

Internal checks: living + deaths = alerts on every day (4 262+138 = 4 400 ✓; 5 765+179 = 5 944 ✓;
4 775+180 = 4 955 ✓; 4 450+143 = 4 593 ✓; 4 651+198 = 4 849 ✓; 4 582+205 = 4 787 ✓);
validated + invalidated = alerts, except on 8 December where they sum to the *verified* count
(499+3 901 = 4 400 ✓; **566+5 290 = 5 856 = verified**; 566+4 389 = 4 955 ✓; 439+4 154 = 4 593 ✓;
510+4 339 = 4 849 ✓; 447+4 340 = 4 787 ✓).

    S alerts (7-12 Dec)  = 4 400+5 944+4 955+4 593+4 849+4 787 = **29 528** => 4 921.33 / day  (w50 5 193.50)
    S validated          =   499+  566+  566+  439+  510+  447 = ** 3 027** =>   504.50 / day  (w50   512.83)
    S investigated       =   499+  566+  444+  370+  439+  374 = ** 2 692** =>   448.67 / day
    S uninvestigated     = 3 027 - 2 692 = **335 suspect-days** ; unverified stock = **88** (8 Dec only)
    validated-suspect rate among alerts = 3 027 / 29 528 = **10.252%**  (w50 9.875%)
    investigation completion = 2 692 / 3 027 = **88.93%**   (w50, w48, w47: 100.00%)
    S transferred = 262+385+267+216+275+219 = **1 624** => 1 624 / 3 027 = **53.65%**  (w50 49.43%)

**Sizing the queue against the week's incidence — this is what pins the `+1` bar:**

    confirmation yield per validated suspect = 370 confirmations / 3 027 validated = 0.122233
    uninvestigated validated suspects (flow sum)  : 335 x 0.122233 = 40.95 confirmations
    unverified alerts (flow sum)                  :  88 x 0.102242 (validation rate) x 0.122233 = 1.10
    => confirmations implicitly pending (flow sum) = **42.05 = 11.36% of the week's 370 confirmations**
       (w50 0.0% ; w48 0.0% ; w47 0.0% ; w46 0.3% ; w45 3.0% ; w44 8.2% ; w43 11.9%)

    standing-stock reading at the week end : 73 uninvestigated on 12 Dec x 0.122233 = 8.92 = **2.41%**
    Little's law on the investigation step :
        mean uninvestigated stock 335 / 6 = 55.833 ; throughput 448.667 investigations / day
        => 55.833 / 448.667 = 0.12444 d
        plus unverified alerts: (88/6 = 14.667) x 0.102242 = 1.500 suspect-equivalents / 504.50 = 0.00297 d
        => **investigation-queue leg = 0.1274 d -> take 0.13 d**  (w50: 0.00 d)

The flow-sum reading (11.4%) and the standing-stock reading (2.4%) bracket the truth: a suspect uninvestigated on
day *d* is usually investigated on day *d+1*, so the flow sum over-counts a cumulative backlog while the week-end
stock under-counts the within-week drag. The **time-domain** reading (0.13 d) is the one that enters the model,
because the delay CDF is built in days; the 11.4% figure is reported for comparability with the prior rounds'
series and is what re-shapes the speed corners in §4.4. Corroboration at provincial level
(`context_summary.json` line 8796): on 10 December Ituri alone investigated 155 of 159 validated suspects, leaving
**four** — i.e. the national 69 that day is overwhelmingly North Kivu and the smaller provinces.

*Laboratory throughput and the analysis queue — a sharp improvement* (`npi_summary.json` line 5041):

| day | North Kivu received / analysed | Ituri received / analysed | Haut-Uele | other named |
|---|---|---|---|---|
| **7 Dec** | 181 / **181 (all)** | 189 / **189 (all, 17 health zones)** | 22 analysed | Tshopo 9 received; **Bas-Uele 32 received, 20 analysed, 22 carried over** |
| **8 Dec** | 290 / **290 (all)** | 270 / **270 (all)** | 21 processed | Bas-Uele 3 |
| **9 Dec** | 301 / **299 (2 pending)** | 244 / **244 (all)** | 17 processed, **3 of 13 laboratories reporting (23.1%)** | Tshopo 6; Bas-Uele 12 of 16 |
| **10 Dec** | 217 / **210 (7 pending)** | 206 / 206 | — | — |
| **11 Dec** | 293 / **259 (34 pending)** | 259 / **259 (all)** | — | **Bas-Uele 6 received, 0 analysed, 36 samples in transit** |
| **12 Dec** | 306 / **300 (6 pending)** | 241 / 241 | — | Bas-Uele 7 received and analysed |

    epicentre (North Kivu + Ituri) samples RECEIVED, six cohort days
      370 + 560 + 545 + 423 + 552 + 547 = **2 997** => 499.50 / day   (w50: 3 093 => 515.50, **-3.10%**)
    epicentre samples ANALYSED
      370 + 560 + 543 + 416 + 518 + 541 = **2 948** => 491.33 / day   (w50: 2 893 => 482.17, **+1.90%**)
    named not-analysed stock (received minus analysed)
      7 Dec 0 ; 8 Dec 0 ; 9 Dec 2 ; 10 Dec 7 ; 11 Dec 34 ; 12 Dec 6  => S = **49** over six days
      (w50 analogue: 200, of which 86 and 102 in North Kivu on 2-3 December)
      against mean epicentre throughput 491.33 / day => 49 / 491.33 = **0.0997 days of throughput**
      (w50: 200 / 531.50 = 0.376 d)   peak single-day stock 34 / 491.33 = 0.069 d (w50 0.192 d)

    epicentre positivity on the analysed denominator
      w51 : 359 epicentre confirmations / 2 948 analysed = **12.18%**
      w50 : 377 / 2 893                                  = **13.03%**
      => volume +1.90% at positivity -0.85 points, with fewer confirmations

**Reading.** Slightly more testing at lower positivity with fewer confirmations, for a second consecutive week:
the signature of a **stable testing effort against falling case incidence**, not of a narrowing net. The 75.5%
collapse of the named analysis queue is the round's main favourable case-side finding. **Against it:** Tshopo
collected and received **46 samples over 7–11 December of which one was analysed with a valid result**; Bas-Uele
carried 22 samples over on 7 December and **36 samples in transit with none analysed on 11 December**; and
Haut-Uele reported **3 of 13 laboratories (23.1%) on 9 December**. These three provinces carry **11 of the week's
370 cases and none of its deaths**, so they cannot move the headline much, but they are the reason the far tail is
cut (§4.1b, step 6).

*Contact follow-up — slightly better at a much lighter workload* (`npi_summary.json` line 2615):

| day | seen / to follow | rate | provinces | weakest |
|---|---|---|---|---|
| **7 Dec** | 25 659 / 31 581 | **81.2%** | 4 | North Kivu 76.8% |
| **8 Dec** | 24 647 / 30 215 | **81.6%** | 5 | Haut-Uele 77.2% |
| **9 Dec** | 25 394 / 30 309 | **83.8%** | 4 | Haut-Uele 79.7% |
| **10 Dec** | 24 700 / 30 877 | **80.0%** | 4 | Haut-Uele 63.9% |
| **11 Dec** | 26 019 / 31 420 | **82.8%** | 4 | Haut-Uele 73.9% |
| **12 Dec** | 25 712 / 31 353 | **82.0%** | 4 | Haut-Uele 75.4% |

    S seen 152 131 / S to follow 185 755 = **81.90%**   (w50 81.45%)  => +0.45 points
    mean workload 185 755 / 6 = **30 959.2 / day**      (w50 35 632.8) => **-13.1%**

A 13% lighter contact workload at a marginally better rate is consistent with falling incidence. INSP states the
rate remained below the national 95% threshold every day; the weakest province shifted from North Kivu to
Haut-Uele.

**Point-of-entry / control reporting — the epicentre holds, Haut-Uele collapses**
(`npi_summary.json` line 10041; `context_summary.json` lines 7300, 19379): Ituri registered **167 640 travellers
on 7 December at 96.8% report completeness (60 of 62 points) and 97% screened**, 159 671 on 8 December (93.5%
completeness), 155 123 on 9 December (96.0% screened), 167 697 on 10 December (95.1% completeness, 59 of 62),
166 781 on 11 December and 163 088 on 12 December (98% completeness); North Kivu 97 121 → 105 443 → 99 749 with
**97.3–98.1% screened** throughout. Against this, **Haut-Uele's point-of-entry report completeness was 23.5% on
9 December and 29.4% (five of 17 points) on 12 December**, with its traveller volume halving on 12 December in
line with the reporting collapse. On 7 December Ituri intercepted **three bodies (one secured)** and **two bodies
linked to an attack attributed to the ADF at Mandima (Belabela) were not swabbed**.

*Named security, labour and acceptance disruptions inside the cohort week*
(`npi_summary.json` line 23036; `context_summary.json` lines 7300, 13789): **strike movements of health personnel
continued to disrupt planned response actions, including in the treatment and isolation centres, on 7 and
8 December**, with **the strike of the providers of the Masereka transit centre (North Kivu) strongly affecting
activity on 8 December** and, on **9 December**, that strike plus **low provider motivation linked to the
follow-up of payments** continuing to affect the availability of care providers and the supply of inputs. Also:
the **refusal of investigation and of transfer of a febrile traveller at the Mangwene point of control (Haut-Uele)
on 11 December**; **only 18 of Ituri's 38 ambulances operational on 9 December**; and **Nord-Ubangi registering no
activity at all at its crossings**. These are multi-week drags, not one-week dips, and feed the SLOW corners
(§4.4). The Masereka strike was first named on **5 December** in the previous round, so it is now in its second
week.

*Detection mix — deceased persons a markedly smaller share of confirmations*: nationally, **121 of the week's 370
confirmations (32.70%) were community deaths found by post-mortem swab**, against 40.31% in week 50. The
community-death share **of confirmed deaths** was 121/214 = **0.565** (w50 0.632; w48 0.628).

*Post-mortem ascertainment — the two epicentre provinces diverge*
(`npi_summary.json` lines 3848 and 18366; corroborated by `context_summary.json` line 17753):

**Ituri** (burial data on five of six cohort days; **no line for 10 December**):

| day | alerts handled | burials | bodies swabbed | failures | postponed at end of day |
|---|---|---|---|---|---|
| **7 Dec** | 54 (incl. 7 carried over) | 39 (72.2%) | **35 of 42** | 7 (13%) | 8 |
| **8 Dec** | 84 (incl. 8 carried over) | 62 (74%) | **59 of 70** | 9 (11%) | 14 |
| **9 Dec** | 108 (incl. 13 carried over) | 62 (57.4%) | **79 of 91** | 16 (15%) | 27 |
| *10 Dec* | *not reported* | *—* | *—* | *—* | *23 (implied by 11 Dec)* |
| **11 Dec** | 83 (incl. 23 carried over) | 67 of 80 (83.8%) | **61 of 79** | 8 | — |
| **12 Dec** | 67 (incl. 8 carried over) | 50 (74.6%) | **52 of 58** | — | 8 |

    Ituri swab coverage, same convention as prior rounds (swabbed / alerts handled), five days with both
        = (35 + 59 + 79 + 61 + 52) / (54 + 84 + 108 + 83 + 67) = 286 / 396 = **72.22%**
        (week 50: 256/452 = 56.64% ; week 48: 31.16% ; week 47: 38.61%) => **+15.6 points**
    against burials carried out : 286 / (39+62+62+67+50) = 286 / 280 = **102.1%**  (week 50: 79.26%)
        (>100% because swabs include bodies from alerts that did not end in a completed burial)

**North Kivu** (line 18366; alerts and swabs on all six days):

| day | alerts received | carried over | burials | bodies swabbed | failures / postponed |
|---|---|---|---|---|---|
| **7 Dec** | 84 | 87 | 74→69 | **77** | no swab failure; **99 postponed** |
| **8 Dec** | 62 | — | 69 | **2** | **8 swab failures**; 89 postponed; 2 bodies at Musienene neither swabbed nor secured |
| **9 Dec** | 92 | 72 | 87 | **83** | no swab failure; 76 postponed |
| **10 Dec** | 75 | 98 | 62 | **57** | 5 swab failures; 89 postponed |
| **11 Dec** | 80 | — | 57 (71.3%) | **68** | — |
| **12 Dec** | 72 | 76 | 59 | **58** | 4 swab failures; **78 postponed**; securing of 3 bodies failed at Musienene and Kalunguta |

    coverage against alerts received, six days
        = (77 + 2 + 83 + 57 + 68 + 58) / (84 + 62 + 92 + 75 + 80 + 72) = 345 / 465 = **74.19%** (w50 88.82%)
    coverage against burials carried out : 345 / (69+69+87+62+57+59) = 345 / 403 = **85.61%** (w50 97.54%)
    excluding the anomalous 8 December : 343 / 403 = 85.11% against alerts
    postponement queue (Little's law)
      own week : stated postponed 99 + 89 + 76 + 89 + 76 + 78 = 427 over six days = 71.167 ... recomputed on the
                 six stated end-of-day stocks = 507/6 = **84.500 / day** (the 11 December stock is read from
                 12 December's "76 carried over")
        W = stock / burials per day  = 84.500 / 67.167 = 1.2581 d
        W = stock / arrivals per day = 84.500 / 77.500 = 1.0903 d          mean = **1.1742 d**
      pooled over four weeks (as in prior rounds, to avoid resting on one week)
        postponed S = 427 (w46-w50, 12 days) + 507 (w51, six days) = 934 over 18 days = 51.889 / day
        burials   S = 1 675 (24 days)        + 403 (six days)      = 2 078 over 30 days = 69.267 / day
        => 51.889 / 69.267 = **0.7491 d**
      chosen : 0.5 x 1.1742 + 0.5 x 0.7491 = 0.5871 + 0.3746 = **0.9617 d -> 0.96 d**  (w50: 0.50985 d)
      plus a deferred-swab allowance from the explicitly unsecured / not-swabbed bodies
           (2 on 8 Dec, 3 on 12 Dec) = 5 / 6 days = 0.833 / day against 67.167 burials/day = **0.0124 d**
      => NK death->swab queue = 0.9617 + 0.0124 = 0.9741 d, plus the 0.37 d of same-day handling used in
         prior rounds => **1.3424 d**   (week 50: 0.887 d)

**Reading.** *Eventual* post-mortem completeness improved again in Ituri and deteriorated in North Kivu; North
Kivu's *timeliness* deteriorated clearly, with a postponement stock sitting at 76–99 bodies **on every day of the
week** rather than only at the week end. The two effects are separated in §4.1: coverage drives `π_deaths`, timing
drives the CDF. Eventual-coverage settings, using the same 50/50 two-week damping rule as prior rounds:

    Ituri      : 0.5 x 0.7222 (this week) + 0.5 x 0.5664 (last week) = 0.6443  => take **0.64**  (w50: 0.44)
    North Kivu : the 8 December line (2 swabs against 69 burials, with eight swab failures) is implausible as a
                 true coverage and is given half weight: measured = (74.19 + 85.11)/2 = 79.65%
                 0.5 x 0.7965 + 0.5 x 0.8882 = 0.8424  => take **0.84**                        (w50: 0.88)
    others     : irrelevant this round - the group confirmed **zero** deaths in the cohort week

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (SS2c)
        = 0.350467 x 0.64 + 0.649533 x 0.84 + 0.000000
        = 0.224299 + 0.545608 = **0.769907 -> 0.770**
        (week 50: 0.710 ; w48: 0.672 ; w47: 0.699 ; w46: 0.687 ; w45: 0.751)

A rise of **6.0 points**, the second consecutive improvement and the highest reading since week 45. On the damped
mapping used in prior rounds (~6 points of coverage per 0.01 notch of `π_deaths`) that is exactly one notch, which
is why `π_deaths` is raised by exactly one notch (§4.1c).

**WHO's weekly burial-completion figures are now four weeks stale** (week 46: Ituri 679 of 718 requests, 94.6%;
North Kivu 489 of 555, 88.1%). With Ituri's own daily swab coverage now at 72.2% the gap has narrowed from 38 to
**22 points**, but it remains unresolved and un-updated, and is carried in the death interval width (§6.1 item 4).

### 3.4 Laboratory / isolation leg by Little's law

National column (CSV) and the provincial enumeration (`npi_summary.json` line 7705):

| day | national (CSV) | narrative national | North Kivu | NK susp share | Ituri | Ituri susp share |
|---|---|---|---|---|---|---|
| **7 Dec** | **1 013** | *(provincial only)* | 616 (170+446) | 446/616 = 0.724026 | 321 (112+209) | 209/321 = 0.651090 |
| **8 Dec** | **1 073** | **1 073** ✓ exact | 652 (184+468) | 468/652 = 0.717791 | 322 (112+210) | 210/322 = 0.652174 |
| **9 Dec** | **1 082** | **1 082** ✓ exact | 679 (194+485) | 485/679 = 0.714286 | 313 (113+200) | 200/313 = 0.638978 |
| **10 Dec** | **1 053** | *(provincial only)* | 685 (183+502) | 502/685 = 0.732847 | 292 (115+177) | 177/292 = 0.606164 |
| **11 Dec** | **1 083** | *(provincial only)* | 682 (172+510) | 510/682 = 0.747800 | 319 (113+203) | 203/319 = 0.636364 |
| **12 Dec** | **1 082** | *(provincial only)* | 673 (177+496) | 496/673 = 0.737003 | 323 (118+205) | 205/323 = 0.634675 |

    suspect share of the isolation stock - TWELVE province-day measurements inside the cohort week
      North Kivu (six) : 0.724026+0.717791+0.714286+0.732847+0.747800+0.737003 = 4.373753
      Ituri      (six) : 0.651090+0.652174+0.638978+0.606164+0.636364+0.634675 = 3.819445
      own-week share  = (4.373753 + 3.819445) / 12 = 8.193198 / 12 = **0.682767**
      pooled with week 50's twelve (S 8.321616) over 24 province-days
                      = (8.193198 + 8.321616) / 24 = 16.514814 / 24 = **0.688117**

    mean national isolation stock, six observed cohort days
      (1 013 + 1 073 + 1 082 + 1 053 + 1 083 + 1 082) / 6 = 6 386 / 6 = **1 064.333**   (w50 1 140.833, -6.70%)
      cross-check by scaling: epicentre (NK + Ituri) stock 937, 974, 992, 977, 1 001, 996 => mean 979.500
        against week 50's epicentre mean 1 004.667 => -2.505% ; 1 140.833 x 0.97495 = **1 112.26**
      the two methods now differ by **4.5%** (1 064.33 vs 1 112.26), against 0.37% last round. The column is used
      because it is corroborated TO THE UNIT by the narrative on 8 and 9 December; the sensitivity is below

    mean daily inflow (validated suspects, 7-12 Dec) = 3 027 / 6 = **504.500 / day** (w50 512.833) => -1.6%
    mean daily laboratory throughput, national estimate
      = epicentre 2 948/6 = 491.333 + Haut-Uele mean of its three stated days (22, 21, 17)/3 = 20.000
      = **511.333 / day**   (w50 national 531.500) => -3.8%

Four readings bracket the leg:

    own shares   (0.682767) : 1 064.333 x 0.682767 = 726.687 suspects
    pooled shares(0.688117) : 1 064.333 x 0.688117 = 732.382 suspects

    own shares,    validated-suspect denominator : 726.687 / 504.500 = **1.44041 d**
    pooled shares, validated-suspect denominator : 732.382 / 504.500 = **1.45170 d**
    own shares,    laboratory-throughput denom.  : 726.687 / 511.333 = **1.42121 d**
    pooled shares, laboratory-throughput denom.  : 732.382 / 511.333 = **1.43235 d**

    chosen value : 0.7 x mean(validated readings) + 0.3 x mean(laboratory readings)
                 = 0.7 x (1.44041 + 1.45170)/2 + 0.3 x (1.42121 + 1.43235)/2
                 = 0.7 x 1.446055 + 0.3 x 1.426780 = 1.012239 + 0.428034 = 1.440273  => take **1.44 d**

Prior rounds: 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → 1.20 → 1.27 → 1.31 →
1.35 → 1.50 → 1.59 → 1.78 → 1.53 → **1.44**. The leg shortens **−0.09 d**: the suspect stock fell 6.7% while the
validated inflow fell only 1.6%, i.e. the isolation queue is being worked off faster — consistent with the
analysis queue clearing (§3.3). **Sensitivity:** using the epicentre-scaled stock (1 112.26) instead of the column
gives 1.505 d, +0.065 d, worth about **+0.004** on the case headline and **+0.003** on the death headline.

    => combined alert-investigation + laboratory/isolation leg = 1.44 + 0.13 = **1.57 d**   (w50: 1.53 + 0 = 1.53)

### 3.5 Right-truncation flags, explicit

- **`anchor_date` is one day short of `current_week_ending`.** Six of seven cohort days are observed; the seventh
  (Sunday 13 December) has had a reporting opportunity by the week end but its report is not in the repo. This is
  why the two publication conventions are blended (§4.1a) and why the Sunday has to be projected for the context
  counts (§5).
- **No publication day is missing inside the observed part of the cohort week** — SitReps N°207 through N°212 all
  exist and all six days reconcile exactly with the series on both metrics, twice over (§3.2).
- **Pillar coverage inside the cohort week:** the alert cascade covers **six of six** observed days (seven
  provinces on all six); the provincial laboratory enumeration **six of six** for both epicentre provinces,
  **three of six** for Haut-Uele; contact follow-up **six of six**; the Ituri burial pillar **five of six**
  (**10 December missing**); the North Kivu burial pillar **six of six** with alerts and swabs on all six; the
  national isolation column **six of six** with narrative corroboration to the unit on two days and provincial
  enumeration on all six.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4852): national trends should be
  interpreted cautiously given reporting delays and retrospective data reconciliation, and increases may "reflect
  retrospective data reconciliation (batch reporting) and therefore do not necessarily represent new infections or
  deaths that occurred during the reporting period", with the most recent epidemiological week of its curve shaded
  as incomplete.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete".
- **The direct onset→report measurement, unchanged** (`context_summary.json` line 48602): WHO for 15 November 2026
  reports that line-list cases by week of symptom onset show **weeks 44 to 46 still incomplete because of the
  delay between symptom onset and reporting, whose median is five days and whose 90th percentile is 14 days**.
  Three weeks of the onset curve were still filling in at that vintage. The reading is now **four weeks stale**.
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%**. Roughly one confirmed case in five
  still never acquires an onset date. Now **nineteen weeks stale** — and it is the denominator of the selection
  correction in §4.1b, so its staleness is the main uncertainty on the case median.
- **Onset→death median 8 days** (WHO, `context_summary.json` line 28998, still the newest such figure).
- **No WHO report covers the cohort week**, for a third consecutive round.

### 3.6 Composition of the cohort week

    deaths / cases over the six observed cohort days = 214 / 370 = 0.5784
    incremental CFR on full weeks : 54.07% (15 Nov) -> 52.64% (22 Nov) -> 52.08% (29 Nov) -> 63.71% (6 Dec)
                                    -> **57.84% on the six observed days of w51**
    cumulative CFR : 49.183% (29 Nov) -> 49.720% (6 Dec) -> **49.947% (12 Dec)**

Community-death share of confirmed deaths, national, 7–12 December:

    community : 15 + 15 + 35 + 27 + 15 + 14 = 121
    total     : 32 + 29 + 50 + 50 + 30 + 23 = 214
    share     : 121 / 214 = **0.565421**     (w50 0.632 ; w48 0.628 ; w47 0.636)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds, on 370 cases /
214 deaths):

    post-mortem-confirmed (community deaths)         : 121 => 121 / 370 = 0.327027  (w50 0.403061)
    confirmed alive, then died in a treatment centre :  93 =>  93 / 370 = 0.251351  (w50 0.234694)
    confirmed alive and surviving                    : 156 => 156 / 370 = 0.421622  (w50 0.362245)
                                                       (0.327027 + 0.251351 + 0.421622 = 1.000000 ✓)

**7.6 points of weight moved OUT of the post-mortem pathway**, which is the slowest. On its own this *shortens*
the case delay and offsets the lengthening from §3.3 and §3.4. As in the previous round, the mix collapses to
**post-mortem 0.327027 / alive-detected 0.672973** (a case confirmed alive and later dying in a treatment centre
is reported at confirmation, i.e. through the alive-detection pathway).

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative
completeness of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**a) Publication convention — the blend, unchanged weight.** Because `anchor_date` (12 Dec) is one day short of
`current_week_ending` (13 Dec), the two conventions differ:

- **(A) anchor-limited**, cut-offs 12 Dec, 19 Dec, 26 Dec, 2 Jan, 9 Jan — what a reader can verify at the cutoff;
- **(B) week-end**, cut-offs 13 Dec, 20 Dec, 27 Dec, 3 Jan, 10 Jan — what the specification defines.

The previous round changed the weight from 0.6 A / 0.4 B to **0.30 A / 0.70 B** and both pure readings were
printed. That weight is **kept unchanged** this round, for continuity and because the specification defines
horizon 0 strictly on `current_week_ending`. The choice is worth **+0.013 on the case headline and +0.022 on the
death headline** relative to pure B, and both pure readings are reported in §4.2/§4.3 so the effect is visible.

Days available (occurrence day → days to each cut-off):

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 7 Dec | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 8 Dec | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 9 Dec | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 10 Dec | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 11 Dec | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 12 Dec | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 13 Dec | (−1 ⇒ F = 0) | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

**b) The case delay distribution, rebuilt on this week's measured legs.** Same six-step method as the previous
round, re-run with this week's inputs.

*Step 1 — what WHO measured.* `context_summary.json` line 48602, data as of 15 November 2026: the delay between
symptom onset and reporting in the DHIS2 line list has **median 5 days and 90th percentile 14 days**, computed
only on cases that *have an onset date in the line list*.

*Step 2 — the selection in its denominator.* The newest in-repo reading of onset-date completeness is **3 066 of
3 874 = 79.1%** (3 August). The cases least likely to acquire an onset date are those found post-mortem in the
community; the alive-detected are nearly all dated. This week the mix is **0.672973 alive-detected / 0.327027
post-mortem** (§3.6). Since 0.672973 < 0.791, **at least 0.791 − 0.672973 = 0.118027 of the line list must be
post-mortem cases**, i.e. at least 0.118027/0.327027 = **36.09% of the post-mortem group**. The
*minimum-post-mortem* assumption makes the full-cohort delay longest, so it is adopted as the conservative choice:

    line-list composition : alive       0.672973 / 0.791 = 0.850788
                            post-mortem 0.118027 / 0.791 = 0.149212     (sum 1.000000 ✓)

Note this is a **bigger alive share than last round (0.754664)**, purely because the cohort week had fewer
community-death confirmations. It makes the implied alive pathway *slower*, which partly offsets the faster mix.

*Step 3 — the post-mortem pathway, built from this week's measured legs.*

    onset -> death : median 8 d, F_death(7) = 0.45 (WHO, SS3.5). Tabulated:
      F_death(d) for d = 0..14 : .000 .010 .035 .085 .160 .255 .355 .450 .505 .580 .645 .700 .748 .788 .822
                   d = 15..21 : .851 .876 .897 .914 .928 .940 .950
                   d = 22..28 : .958 .965 .971 .976 .980 .984 .987
                   d = 29..34 : .989 .991 .993 .994 .995 .996
      (check: median = 7 + (.500-.450)/(.505-.450) = 7.91 ~ 8 d  ✓)
    death -> swab  : 1.3187 d (SS4.1e)
    alert + lab/isolation : 1.57 d (SS3.4)
    => shift of 1.3187 + 1.57 = 2.8887 d , so F_P(d) = F_death(d - 2.8887)

*Step 4 — solve for the alive-detected pathway from WHO's two percentiles.*

    F_P(5)  = F_death(2.1113) = .035 + .1113 x .050 = **.0406**
    F_P(14) = F_death(11.1113) = .700 + .1113 x .048 = **.7053**
    median : 0.850788 x F_A(5) + 0.149212 x 0.0406 = 0.500
             0.149212 x 0.0406 = 0.006058
             => F_A(5) = (0.500 - 0.006058) / 0.850788 = 0.493942 / 0.850788 = **0.5806**
    p90    : 0.850788 x F_A(14) + 0.149212 x 0.7053 = 0.900
             0.149212 x 0.7053 = 0.105240
             => F_A(14) = (0.900 - 0.105240) / 0.850788 = 0.794760 / 0.850788 = **0.9341**

*Step 5 — the national aggregation leg.* WHO's "reporting" is entry into the line list, which precedes appearance
in INSP's national confirmed count. A **1.0-day provincial→national aggregation leg** is applied to the
alive-detected pathway (the post-mortem pathway already ends at the national report by construction). So
`F(d) = 0.672973 · F_A(d − 1) + 0.327027 · F_P(d)`, with

    F_A(d) for d = 0..9  : .008 .050 .135 .258 .418 .5806 .700 .778 .833 .870
            d = 10..14   : .897 .912 .922 .929 .9341
            d = 15..24   : .939 .9435 .9475 .951 .954 .9565 .9588 .9608 .9626 .9642
            d = 25..34   : .9656 .9669 .9681 .9692 .9702 .9711 .9719 .9726 .9733 .9739
    (median of F_A = 4 + (.500-.418)/(.5806-.418) = 4 + .082/.1626 = 4.504 d ; F_A(5) = .5806 ;
     F_A(14) = .9341  ✓ both targets)

*Step 6 — far-tail re-taper.* The raw mixture reaches F(34) = .9798. It is re-tapered from d = 16 by the factor
(.972 − .89086)/(.97978 − .89086) = .08114/.08892 = **0.912506** so that **F(34) = .972**, slightly below last
round's .975, on: WHO's explicit batch-reporting warning; INSP's "progressive consolidation"; **Tshopo's 46
samples received over 7–11 December with one analysed**; **Bas-Uele's 22 carried-over and 36 in-transit samples**;
**Haut-Uele's 3-of-13 laboratories and 23.5% / 29.4% point-of-entry reporting completeness**; and the named strike
and insecurity items of §3.3.

**Case CDF (DRC), median 6.75 d, `π = 0.73`, F(34) = .972:**

    F(0)=.000 F(1)=.005 F(2)=.034 F(3)=.091 F(4)=.178 F(5)=.295 F(6)=.421 F(7)=.527 F(8)=.611 F(9)=.680
    F(10)=.735 F(11)=.772 F(12)=.806 F(13)=.833 F(14)=.856 F(15)=.875 F(16)=.891 F(17)=.904 F(18)=.915
    F(19)=.924 F(20)=.932 F(21)=.939 F(22)=.944 F(23)=.949 F(24)=.953 F(25)=.956 F(26)=.959 F(27)=.962
    F(28)=.964 F(29)=.966 F(30)=.967 F(31)=.969 F(32)=.970 F(33)=.971 F(34)=.972

(Worked examples: `F(5) = .672973 × F_A(4) + .327027 × F_P(5) = .672973 × .418 + .327027 × .0406 = .281303 +
.013277 = .29458`; `F(10) = .672973 × .870 + .327027 × .4561 = .585487 + .149157 = .73464`;
`F(16) = .672973 × .939 + .327027 × .7918 = .631921 + .258941 = .89086`;
`F(24) = .89086 + .912506 × (.95878 − .89086) = .89086 + .061977 = .95284`. Median:
`6 + (.500 − .421)/(.527 − .421) = 6 + .079/.106 = **6.745 d**`. Increments rise .005, .029, .057, .087, .117 to
the mode .126 at d = 6, then fall .106, .084, .069, .055, .037, .034, .027, .023, .019, .016, .013, .011, .009,
.008, .007, .005, .005, .004, .003, .003, .003, .00188, .00177, .00142, .00108, .00104, .00099 — monotone
non-increasing ✓. The last few printed values are 3-dp roundings of .96382, .96570, .96747, .96889, .96997,
.97101, .97200, so apparent ±0.001 bumps in the printed table are rounding artefacts only.)

**Round-on-round:** the median moves **6.699 → 6.745 d**, i.e. essentially flat. Decomposition, by hand:

    (i) 7.6 points of weight moving OUT of the slow post-mortem pathway (0.4031 -> 0.3270)   : about -0.75 d
    (ii) the line list becoming more alive-heavy (0.7547 -> 0.8508), which forces a SLOWER
         implied alive pathway (F_A(5) 0.6457 -> 0.5806, median 4.17 -> 4.50 d)               : about +0.55 d
    (iii) the death->swab leg 1.1438 -> 1.3187 d, at weight 0.327                              : +0.06 d
    (iv) the alert+lab leg 1.53 -> 1.57 d, at weight 0.327 (post-mortem) and 0 (alive)         : +0.01 d
    (v)  the far tail cut .975 -> .972                                                          : +0.18 d on the mean,
                                                                                                 ~0 on the median
    net on the median : about +0.05 d   (6.745 - 6.699 = 0.046)  ✓

**c) `π`.** `π_cases = 0.73` (**held**, 14th consecutive round in the 0.72–0.74 band) and `π_deaths = 0.87`
(**raised from 0.86**).

`π_cases` held at 0.73:

- For a *rise*: epicentre sample volume analysed **+1.90%** with positivity **−0.85 points** and fewer
  confirmations; the named analysis queue **200 → 49 sample-days (−75.5%)**, from 0.376 to 0.100 days of
  throughput; **zero revision on both metrics on all six days, confirmed twice over by the parser/GitHub identity**
  (§3.2); contact follow-up **+0.45 points at a 13.1% lighter workload**; transfer rate **+4.2 points to 53.65%**;
  **seven provinces transmitting on all six days** (five of six last week); **no newly affected health zone**, five
  of eight provinces notifying no case on 11 and 12 December, and **19 health zones at ≥42 days**; the incremental
  CFR falling back from 63.7% to 57.8%.
- For a *fall*: **the alert-investigation queue reappeared** — 335 uninvestigated validated-suspect-days and 88
  unverified alerts, ≈**11.4% of the week's confirmations implicitly pending** against 0.0% for three weeks;
  **Tshopo's 46 samples with one analysed**; **Bas-Uele's 22 carried-over and 36 in-transit samples**;
  **Haut-Uele's 3 of 13 laboratories and 23.5% / 29.4% point-of-entry completeness**; the **named strike of the
  Masereka transit-centre providers on 7–9 December**, in its second week; **only 18 of Ituri's 38 ambulances
  operational on 9 December**; two bodies at Mandima not swabbed after an ADF-attributed attack; and **no WHO
  report covering the cohort week**.
- The judgement: the testing and revision evidence improved; the investigation and small-province evidence
  deteriorated by a comparable amount. They are treated as offsetting and the *timing* consequence is put into the
  CDF (the +0.13-day investigation leg) rather than into `π`. **Held at 0.73.** Sequence: 0.74 → 0.72 → 0.74 →
  0.73 → 0.74 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → 0.73 → 0.73 → **0.73**.

`π_deaths` raised to 0.87:

    up   : Ituri swab coverage **56.6% -> 72.2%**, a second consecutive sharp rise, with 35, 59, 79, 61 and 52
           bodies swabbed on five of six days and coverage against burials completed above 100%; death-weighted
           national post-mortem coverage **0.710 -> 0.770 (+6.0 points)**, the highest since week 45; zero
           death-side revision for a third week; seven provinces transmitting on all six days; North Kivu swabbing
           with **no swab failure on 7 and 9 December**
    down : North Kivu's coverage **88.8% -> 74.2%** against alerts (85.6% against burials completed); the
           **2-of-62 swab day of 8 December with eight swab failures**; a postponement stock at **76-99 bodies on
           every day of the week**; two bodies at Musienene neither swabbed nor secured on 8 December and three
           securing failures at Musienene and Kalunguta on 12 December; Tshopo's **13 burial alerts on 10 December
           with no body swabbed and no burial carried out** and 17 alerts on 11 December; the Ituri **493-death
           allocation block** with no reading after 20 November; no WHO burial-completion figure for the cohort
           week
    net  : a 6.0-point coverage rise is exactly one notch on the established mapping; the offsetting items concern
           *timing* (handled in the CDF, where the North Kivu death->swab leg lengthens 0.887 -> 1.3424 d) rather
           than *eventual completeness*. **Raised one notch to 0.87.**

Implied true CFR = 49.947% × 0.73 / 0.87 = 49.947% × 0.839080 = **41.91%** (prior rounds 42.13%, 42.24%, 42.74%,
42.53%, 42.44%, 42.44%, 40.8%, 41.9%, 42.0%, 41.5%, 41.5%, 41.5%, 40.8%, 41.6%, 41.0%, 41.6%, 41.5%, 41.7%).
This is **inside the historical band (40.8–42.0%)** for the first time in several rounds — the standing
`π_deaths/π_cases` warning is correspondingly relaxed, though not removed.

**d) Within-week occurrence weights — uniform, with the two-sided sensitivity stated.**

    w_d = 1/7 = 0.1428571 for each of the seven days ; S = 7 x 0.1428571 = 1.000000 ✓

*Cases, under the falling week-on-week reading* (daily factor 0.915612^(1/7):
ln 0.915612 = −0.0881655, /7 = −0.0125951, exp = 0.9874839):

    powers (Mon..Sun) 1, .9874839, .9751247, .9629204, .9508690, .9389685, .9272171 ; S = 6.7425836
    normalised w = (.1483109, .1464553, .1446224, .1428119, .1410235, .1392584, .1375151)
    blended F at h=0 per day (0.30 A + 0.70 B) = (.3832, .2599, .1519, .0739, .0253, .0035, .0000)
    S w F = .0568327+.0380637+.0219681+.0105538+.0035679+.0004874+0 = 0.1314736
    against 0.1282429 uniform => x pi 0.73 => the case headline would FALL by **0.002**

*Deaths, under the rising 14-day reading* (daily factor 1.058605^(1/7): ln 1.058605 = 0.0569510, /7 = 0.0081359,
exp = 1.0081691):

    normalised w = (.1393942, .1405329, .1416808, .1428381, .1440049, .1451813, .1463673)
    blended F at h=0 per day = (.5897, .5342, .4550, .3432, .2260, .1123, .0301)
    S w F = .0822003+.0750727+.0644648+.0490220+.0325451+.0163039+.0044057 = 0.3240145
    against 0.3272143 uniform => x pi 0.87 => the death headline would RISE by **0.003**

**This round the growth readings bracket zero for both metrics** (§3.1), so uniform weights are not biased in a
known direction for either, and the sensitivity is carried in the interval width rather than in the median. This
is a change from last round, where both death readings said rising.

**e) Death CDF.** For deaths the occurrence event (the death) *is* the ascertainment trigger for ~56.5% of them,
and near-simultaneous for the treatment-centre fraction:

    death -> swab = 1.3187 d, a death-weighted provincial blend (Ituri 0.350467, North Kivu 0.649533, others 0).
    Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% => 1.4 d ; ~84% => 1.0 d, so slope =
    (1.0 - 1.4)/(0.84 - 0.549) = **-1.374570 d per unit coverage**.
      Ituri      , coverage 0.64 : 1.4 - 1.374570 x (0.64 - 0.549) = 1.4 - 0.125086 = **1.274914 d** (w50 1.5498)
      North Kivu                 : pooled burial queue 0.9617 + deferred-swab allowance 0.0124
                                   + the same 0.37 d of same-day handling => **1.342400 d**          (w50 0.8867)
      others                     : zero weight this round (no confirmed death outside the two epicentre provinces)
      blend : 0.350467 x 1.274914 + 0.649533 x 1.342400 + 0
            = 0.446786 + 0.871933 = 1.318719  => take **1.3187 d**   [week 50: 1.1438 d]

    core mean = 0.565421 x (1.3187 swab + 1.57 alert+lab + 1.0 provincial aggregation) + 0.434579 x 1.80
              = 0.565421 x 3.8887 + 0.434579 x 1.80 = 2.198753 + 0.782242 = **2.980995 d**  (week 50: 2.984242)
    median = core mean + the +1.20 d offset used in the last fifteen rounds = **4.180995 d**  (w50 4.184242)

The dilation against last round is 4.180995/4.184242 = **0.999224**, i.e. a 0.08% change — below the resolution of
the tabulated CDF. **The previous round's death CDF is therefore carried forward unchanged from d = 0 to d = 20**,
and the tail from d = 21 is re-tapered by the factor (.943 − .897)/(.945 − .897) = .046/.048 = **0.958333** so that
**F(34) falls from .945 to .943**, on: the North Kivu postponement stock now standing at 76–99 *every day*; the
8 December swab collapse; Ituri's 7, 9, 16 and 8 swab failures; Tshopo's unworked burial alerts of 10–11 December;
and the unmoved Ituri 493-death allocation block.

**Death CDF (DRC), median 4.18 d, `π = 0.87`, F(34) = .943:**

    F(0)=.043 F(1)=.142 F(2)=.262 F(3)=.378 F(4)=.488 F(5)=.554 F(6)=.605 F(7)=.651 F(8)=.690 F(9)=.723
    F(10)=.752 F(11)=.776 F(12)=.797 F(13)=.815 F(14)=.831 F(15)=.845 F(16)=.858 F(17)=.870 F(18)=.880
    F(19)=.889 F(20)=.897 F(21)=.904 F(22)=.909 F(23)=.914 F(24)=.918 F(25)=.922 F(26)=.926 F(27)=.929
    F(28)=.932 F(29)=.934 F(30)=.936 F(31)=.938 F(32)=.940 F(33)=.942 F(34)=.943

(Worked examples of the re-taper: `F(22) = .897 + .958333 × (.910 − .897) = .897 + .012458 = .90946 → .909`;
`F(28) = .897 + .958333 × .036 = .897 + .034500 = .93150 → .932`;
`F(34) = .897 + .958333 × .048 = .897 + .046000 = .94300 → .943` ✓.
Median check: `4 + (.500 − .488)/(.554 − .488) = 4 + .012/.066 = **4.182 d**` against the 4.181-d target — a
0.001-d residual. Mode at d = 2, peak increment .120; increments after the mode .116, .110, .066, .051, .046,
.039, .033, .029, .024, .021, .018, .016, .014, .013, .012, .010, .009, .008, .007, .005, .005, .004, .004, .004,
.003, .003, .002, .002, .002, .002, .002, .001 — monotone non-increasing ✓, giving F(34) = **.943** against **.972**
for cases.)

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7, convention blend 0.30 A + 0.70 B:

    (A) h=0 (d = 5,4,3,2,1,0,-) : .295+.178+.091+.034+.005+.000+.000 = 0.603 => 0.0861429
        +1  (d = 12..6)         : .806+.772+.735+.680+.611+.527+.421 = 4.552 => 0.6502857
        +2  (d = 19..13)        : .924+.915+.904+.891+.875+.856+.833 = 6.198 => 0.8854286
        +3  (d = 26..20)        : .959+.956+.953+.949+.944+.939+.932 = 6.632 => 0.9474286
        +4  (d = 33..27)        : .971+.970+.969+.967+.966+.964+.962 = 6.769 => 0.9670000
    (B) h=0 (d = 6..0)          : .421+.295+.178+.091+.034+.005+.000 = 1.024 => 0.1462857
        +1  (d = 13..7)         : .833+.806+.772+.735+.680+.611+.527 = 4.964 => 0.7091429
        +2  (d = 20..14)        : .932+.924+.915+.904+.891+.875+.856 = 6.297 => 0.8995714
        +3  (d = 27..21)        : .962+.959+.956+.953+.949+.944+.939 = 6.662 => 0.9517143
        +4  (d = 34..28)        : .972+.971+.970+.969+.967+.966+.964 = 6.779 => 0.9684286

    blend 0.30 A + 0.70 B
      h=0 : 0.30 x .0861429 + 0.70 x .1462857 = .0258429 + .1024000 = **0.1282429**
      +1  : 0.30 x .6502857 + 0.70 x .7091429 = .1950857 + .4964000 = **0.6914857**
      +2  : 0.30 x .8854286 + 0.70 x .8995714 = .2656286 + .6297000 = **0.8953286**
      +3  : 0.30 x .9474286 + 0.70 x .9517143 = .2842286 + .6662000 = **0.9504286**
      +4  : 0.30 x .9670000 + 0.70 x .9684286 = .2901000 + .6779000 = **0.9680000**

Multiply by `π = 0.73` to get cumulative completeness of the cohort:

    h=0 : 0.1282429 x .73 = 0.0936173  => unreported = 1 - 0.0936173 = **0.906**
    +1  : 0.6914857 x .73 = 0.5047846
    +2  : 0.8953286 x .73 = 0.6535899
    +3  : 0.9504286 x .73 = 0.6938129
    +4  : 0.9680000 x .73 = 0.7066400

    still : +1 1 - 0.5047846 = 0.4952154 -> **0.495**   +2 1 - 0.6535899 = 0.3464101 -> **0.346**
            +3 1 - 0.6938129 = 0.3061871 -> **0.306**   +4 1 - 0.7066400 = 0.2933600 -> **0.293**
    late  : +1 0.9063827 - 0.4952154 = **0.411**   +2 0.4952154 - 0.3464101 = **0.149**
            +3 0.3464101 - 0.3061871 = **0.040**   +4 0.3061871 - 0.2933600 = **0.013**
    S late = 0.411 + 0.149 + 0.040 + 0.013 = **0.613** ; 0.906 - 0.613 = **0.293** = still_+4 ✓

Of the 0.293: `1 − π = 0.270` is the permanent component and ≈**0.023** is still in the pipeline beyond four weeks
(week 50: 0.021).

**Round-on-round, like for like.** Pure week-end (B) readings: last round **0.890**, this round
`1 − 0.1462857 × 0.73` = **0.893** ⇒ **+0.003**. Pure anchor-limited (A): **0.937** (last round 0.935). The printed
blend is **0.906** (last round 0.903). The headline moved almost not at all because the faster pathway mix and the
slower implied alive pathway nearly cancel over the 0–6-day window; the visible change is at `+1`
(`late_+1` 0.407 → 0.411) and in the **width and shape of the speed intervals** (§4.4).

### 4.3 Worked arithmetic — DRC deaths

    (A) h=0 (d = 5,4,3,2,1,0,-) : .554+.488+.378+.262+.142+.043+.000 = 1.867 => 0.2667143
        +1  (d = 12..6)         : .797+.776+.752+.723+.690+.651+.605 = 4.994 => 0.7134286
        +2  (d = 19..13)        : .889+.880+.870+.858+.845+.831+.815 = 5.988 => 0.8554286
        +3  (d = 26..20)        : .926+.922+.918+.914+.909+.904+.897 = 6.390 => 0.9128571
        +4  (d = 33..27)        : .942+.940+.938+.936+.934+.932+.929 = 6.551 => 0.9358571
    (B) h=0 (d = 6..0)          : .605+.554+.488+.378+.262+.142+.043 = 2.472 => 0.3531429
        +1  (d = 13..7)         : .815+.797+.776+.752+.723+.690+.651 = 5.204 => 0.7434286
        +2  (d = 20..14)        : .897+.889+.880+.870+.858+.845+.831 = 6.070 => 0.8671429
        +3  (d = 27..21)        : .929+.926+.922+.918+.914+.909+.904 = 6.422 => 0.9174286
        +4  (d = 34..28)        : .943+.942+.940+.938+.936+.934+.932 = 6.565 => 0.9378571

    blend 0.30 A + 0.70 B
      h=0 : .0800143 + .2472000 = **0.3272143**      +1 : .2140286 + .5204000 = **0.7344286**
      +2  : .2566286 + .6070000 = **0.8636286**      +3 : .2738571 + .6422000 = **0.9160571**
      +4  : .2807571 + .6565000 = **0.9372571**

Multiply by `π = 0.87`:

    h=0 : 0.3272143 x .87 = 0.2846764  => unreported = 1 - 0.2846764 = **0.715**
    +1  : 0.7344286 x .87 = 0.6389529
    +2  : 0.8636286 x .87 = 0.7513569
    +3  : 0.9160571 x .87 = 0.7969697
    +4  : 0.9372571 x .87 = 0.8154137

    still : +1 1 - 0.6389529 = 0.3610471 -> **0.361**   +2 1 - 0.7513569 = 0.2486431 -> **0.249**
            +3 1 - 0.7969697 = 0.2030303 -> **0.203**   +4 1 - 0.8154137 = 0.1845863 -> **0.185**
    late  : +1 0.7153236 - 0.3610471 = **0.354**   +2 0.3610471 - 0.2486431 = **0.112**
            +3 0.2486431 - 0.2030303 = **0.046**   +4 0.2030303 - 0.1845863 = **0.018**
    S late = 0.354 + 0.112 + 0.046 + 0.018 = **0.530** ; 0.715 - 0.530 = **0.185** = still_+4 ✓

Of the 0.185: 0.130 permanent (`1 − π`) + ≈**0.055** slow pipeline (week 50: 0.052). Like-for-like: pure week-end
gives `1 − 0.3531429 × 0.87` = **0.693** against last round's 0.696 ⇒ **−0.003**; pure anchor-limited gives
**0.768** (last round 0.771); the printed blend is **0.715** (last round 0.719). The small fall is entirely the
`π_deaths` raise; the CDF is unchanged except in the far tail.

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
harmonisation, strikes and insecurity). Assuming them comonotone would artificially narrow the late bars.

**Median profile** (the late bars divided by `U`):

    cases  : U = 0.9063827
             c = (0.453637, 0.164175, 0.044377, 0.014152) , S = 0.676341 , residual share s4 = 0.323659
             check 0.9063827 x (.453637,.164175,.044377,.014152,.323659) = (0.411,0.149,0.040,0.013,0.293) ✓
             cumulative residual shares s = (0.546363, 0.382188, 0.337811, 0.323659)
    deaths : U = 0.7153236
             c = (0.495268, 0.157138, 0.063765, 0.025784) , S = 0.741955 , residual share s4 = 0.258045
             check 0.7153236 x (.495268,.157138,.063765,.025784,.258045) = (0.354,0.112,0.046,0.018,0.185) ✓
             cumulative residual shares s = (0.504732, 0.347594, 0.283829, 0.258045)

**Fast / slow speed scenarios** (5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.565, 0.178, 0.034, 0.011) , s = (0.435, 0.257, 0.223, 0.212)
           SLOW : c = (0.295, 0.160, 0.070, 0.024) , s = (0.705, 0.545, 0.475, 0.451)
    deaths FAST : c = (0.620, 0.142, 0.046, 0.018) , s = (0.380, 0.238, 0.192, 0.174)
           SLOW : c = (0.360, 0.160, 0.088, 0.040) , s = (0.640, 0.480, 0.392, 0.352)

**The case FAST corner is pulled in this round and the SLOW corner pushed out** (last round FAST `c1` 0.590 and the
bar marginal 0.615; now 0.565 and 0.600). The reason is explicit: last round's FAST corner rested in large part on
"**zero unverified alerts and zero uninvestigated suspects on six of six days for a third consecutive week**". That
condition no longer holds — §3.3 measures 335 uninvestigated validated-suspect-days and 88 unverified alerts, and
on the prior rounds' convention ≈11.4% of the week's confirmations are implicitly pending, a level last seen in
week 43. What remains for the FAST corner is the laboratory side: the named analysis queue cleared from 200 to 49
sample-days, Ituri was "received and tested" on all six days, zero revision was confirmed twice over, and the
contact-follow-up workload fell 13%. The case SLOW corner rests on the investigation queue, **Tshopo's 46 samples
with one analysed**, **Bas-Uele's 22 carried-over and 36 in-transit samples**, **Haut-Uele's 3-of-13 laboratories
and collapsed point-of-entry reporting**, the **Masereka strike in its second week**, **18 of 38 Ituri ambulances**,
and the **absence of any WHO report covering the cohort week**.

The death corners are essentially unchanged in width: the SLOW corner rests on the **76–99-body North Kivu
postponement stock present on every day of the week**, the **2-of-62 swab day of 8 December**, Ituri's 7, 9, 16 and
8 swab failures, Tshopo's **13 burial alerts of 10 December with no swab and no burial**, and the **Ituri 493-death
allocation block** with no reading after 20 November. The FAST corner is supported by Ituri's coverage rising to
72.2% (above 100% against burials completed) and by North Kivu's two no-failure days.

Bar-specific marginals, widened a little beyond the pure speed factor:
case `c1` [0.285, 0.600], `c2` [0.135, 0.225], `c3` [0.027, 0.088], `c4` [0.008, 0.029];
case `s1`…`s4` [0.400, 0.715], [0.215, 0.580], [0.180, 0.512], [0.170, 0.487];
death `c1` [0.345, 0.655], `c2` [0.128, 0.203], `c3` [0.038, 0.100], `c4` [0.014, 0.046];
death `s1`…`s4` [0.355, 0.665], [0.220, 0.512], [0.178, 0.430], [0.162, 0.392].

**Level ranges.** The corners are derived by re-dilating each CDF to a faster and a slower median and recomputing
the blended `C0 = Σ w F` by hand:

    cases : median 6.745 +/- ~1.45 d
      at 5.3 d (dilate 0.785767, i.e. F_new(d) = F_old(1.272641 d))
          blended day values (.544138, .413573, .263136, .133035, .049429, .009035, 0)
          S = 1.412346 => C0 = 0.2017637
      at 8.2 d (dilate 1.215716, i.e. F_new(d) = F_old(0.822560 d))
          blended day values (.258565, .168714, .099573, .049574, .017830, .002879, 0)
          S = 0.597135 => C0 = 0.0853050
      pi in [0.66, 0.80]
      fast/complete corner : 1 - 0.80 x 0.2017637 = **0.8386** ; slow corner : 1 - 0.66 x 0.0853050 = **0.9437**
      widened to **[0.832, 0.957]** to carry the joint tails, the 0.044-wide spread between the two publication
      conventions (pure A 0.937, pure B 0.893), the two-sided growth-weighting sensitivity (+/-0.002), the
      isolation-column disagreement of SS3.4 (+0.004 on the epicentre-scaled reading), the loss of any external
      WHO cross-check for a third round, and the fact that the whole delay-shape rebuild rests on a single WHO
      reading now four weeks old

    deaths : median 4.18 +/- ~1.3 d
      at 2.9 d (dilate 0.693780) : blended day values (.695696, .639260, .567947, .465895, .313570, .149376,
                                   .030100) , S = 2.861844 => C0 = 0.4088349
      at 5.5 d (dilate 1.315789) : blended day values (.507272, .440920, .356024, .267456, .178552, .095668,
                                   .030100) , S = 1.875992 => C0 = 0.2679989
      pi in [0.79, 0.94]
      corners : 1 - 0.94 x 0.4088349 = **0.6157** and 1 - 0.79 x 0.2679989 = **0.7883**
      widened to **[0.602, 0.802]** for the still-unresolved 22-point gap between Ituri's daily swab coverage
      (72.2%) and WHO's last weekly completion figure for the same province (94.6%, week 46, now four weeks
      stale), the 493-death allocation block, the convention spread (pure A 0.768, pure B 0.693), the 8 December
      North Kivu swab anomaly, and the two-sided growth-weighting bracket

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors the log-spreads are
combined in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)` this is done directly
on the log-ratios:

    L(U_cases)  : down ln(0.906/0.832) = ln(1.0889423) = 0.0852068 ; up ln(0.957/0.906) = ln(1.0562914) = 0.0547640
    L(U_deaths) : down ln(0.715/0.602) = ln(1.1877076) = 0.1720251 ; up ln(0.802/0.715) = ln(1.1216783) = 0.1148261

    lo90 = median x exp(-sqrt(L_U,down^2 + L_x,down^2))   hi90 = median x exp(+sqrt(L_U,up^2 + L_x,up^2))

Worked example, **case `late_+1`**: median 0.411.

    L_c,down = ln(0.453637/0.285) = ln(1.591709) = 0.4648114
    L_c,up   = ln(0.600/0.453637) = ln(1.322648) = 0.2796362
    L_down   = sqrt(0.0852068^2 + 0.4648114^2) = sqrt(0.0072602 + 0.2160497) = sqrt(0.2233099) = 0.4725568
    L_up     = sqrt(0.0547640^2 + 0.2796362^2) = sqrt(0.0029991 + 0.0781963) = sqrt(0.0811954) = 0.2849481
    lo90 = 0.411 x e^(-0.4725568) = 0.411 x 0.623406 = **0.256**
    hi90 = 0.411 x e^(+0.2849481) = 0.411 x 1.329689 = **0.547**

Worked example, **death `still_+4`**: median 0.185.

    L_s,down = ln(0.258045/0.162) = ln(1.592870) = 0.4655410 ; L_s,up = ln(0.392/0.258045) = ln(1.519115) = 0.4181275
    L_down   = sqrt(0.1720251^2 + 0.4655410^2) = sqrt(0.0295926 + 0.2167284) = sqrt(0.2463210) = 0.4963074
    L_up     = sqrt(0.1148261^2 + 0.4181275^2) = sqrt(0.0131851 + 0.1748306) = sqrt(0.1880157) = 0.4336078
    lo90 = 0.185 x e^(-0.4963074) = 0.185 x 0.608774 = **0.113**
    hi90 = 0.185 x e^(+0.4336078) = 0.185 x 1.542813 = **0.285**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.832 | 0.906 | 0.957 |
| cases | late +1 / +2 / +3 / +4 | 0.256 / 0.120 / 0.024 / 0.007 | 0.411 / 0.149 / 0.040 / 0.013 | 0.547 / 0.205 / 0.079 / 0.027 |
| cases | still +1 / +2 / +3 / +4 | 0.358 / 0.193 / 0.162 / 0.153 | 0.495 / 0.346 / 0.306 / 0.293 | 0.651 / 0.527 / 0.465 / 0.442 |
| deaths | unreported_this_week | 0.602 | 0.715 | 0.802 |
| deaths | late +1 / +2 / +3 / +4 | 0.237 / 0.086 / 0.027 / 0.010 | 0.354 / 0.112 / 0.046 / 0.018 | 0.479 / 0.148 / 0.073 / 0.032 |
| deaths | still +1 / +2 / +3 / +4 | 0.244 / 0.153 / 0.123 / 0.113 | 0.361 / 0.249 / 0.203 / 0.185 | 0.487 / 0.373 / 0.312 / 0.285 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on
the standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median - w_X x (median - lo90)      hi_X = median + w_X x (hi90 - median)

e.g. case `unreported_this_week`: median − lo90 = 0.074, hi90 − median = 0.051, so
lo50 = 0.906 − 0.4100 × 0.074 = 0.876 and hi50 = 0.906 + 0.4100 × 0.051 = 0.927; every other CSV cell is the same
two multiplications, rounded half-up to three decimals. Quantiles do not add, so the identities hold exactly only
on the underlying paths and approximately for the medians (they hold exactly for the medians here by construction,
§4.2/§4.3); the non-increasing-in-k and `≤ unreported_this_week` conditions were checked cell by cell across all 19
quantile levels (§7). Because each column is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k
(and likewise on the high side), monotonicity at the two endpoints implies it at every intermediate level.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.715) than for cases (0.906) because for ~56.5% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.57-day alert/laboratory leg + a 1-day
aggregation leg) and for the other ~43.5% the death occurs inside a treatment centre and is known essentially at
once, whereas a case's occurrence date is symptom onset, ~6.7 days before it reaches the national count. But
*relative to what is still missing*, death attribution drags longer: once the permanent floor is removed,
**0.055 of the 0.185 death residual (30%)** is live pipeline against **0.023 of the 0.293 case residual (8%)**, and
the death CDF reaches only 0.943 at 34 days against 0.972 for cases. The forcing evidence this round is North
Kivu's 76–99-body postponement stock present on every day of the week, the 2-of-62 swab day of 8 December, Ituri's
four days of swab failures, Tshopo's unworked burial alerts, and the **493-death Ituri allocation block** with no
reading since 20 November.

---

## 5. Implied late counts (context only — NOT a count forecast)

Sunday 13 December is unobserved, so the week's report is projected from the realised Sunday-to-Mon–Fri-mean ratios
of the last three complete weeks (all computed from the CSV). **The window now includes Sunday 6 December, which
the previous round had to project and badly under-projected** (see §6.0):

    Sunday / Mon-Fri mean, cases  : 22 Nov 65/66.0 = 0.985 ; 29 Nov 48/73.6 = 0.652 ; 6 Dec 82/60.4 = 1.358
                                    mean = **0.998**   (last round's three-week mean was 0.832)
    Sunday / Mon-Fri mean, deaths : 22 Nov 22/36.4 = 0.604 ; 29 Nov 26/38.6 = 0.673 ; 6 Dec 52/41.4 = 1.256
                                    mean = **0.844**   (last round's was 0.660)
    week 51 Mon-Fri means : cases 318/5 = 63.6 ; deaths 191/5 = 38.2
    => Sunday 13 Dec ~ 0.998 x 63.6 = 63.5 ~ **64 cases** and 0.844 x 38.2 = 32.2 ~ **32 deaths**
    => week ending 13 Dec ~ **434 confirmed cases** and **246 confirmed deaths**

**Cases.** Weekly absolute delay PMF `q = (0.0936, 0.4112, 0.1488, 0.0402, 0.0128, ≈0.0234 beyond)`;
`Σ q = 0.730 = π` ✓. Deconvolution `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series:

    g = 0.915612 (INSP week on week): g^-k = 1, 1.092169, 1.192833, 1.302773, 1.422842, 1.553976
        S q_k g^-k = .09360 + .44910 + .17749 + .05237 + .01821 + .03636 = 0.82713 => N ~ 434/0.82713 = 525
    g = 1.008301 (21-day equivalent) : S q_k g^-k = 0.72183                        => N ~ 434/0.72183 = 601
    geometric-mean g = sqrt(0.915612 x 1.008301) = 0.960838 : S = 0.77165          => N ~ 434/0.77165 = 562

    => central **N_cases(7 - 13 Dec) ~ 560**, plausible range **525-600**.

| DRC cases | fraction | ≈ count (N ≈ 560) |
|---|---|---|
| in this week's report | 0.094 | ~52 |
| late at +1 (w/e 20 Dec) | 0.411 | ~230 |
| late at +2 (w/e 27 Dec) | 0.149 | ~83 |
| late at +3 (w/e 3 Jan) | 0.040 | ~23 |
| late at +4 (w/e 10 Jan) | 0.013 | ~7 |
| **still missing after +4** | **0.293** | **~164** (~151 permanent + ~13 pipeline) |

Sum check: 52 + 230 + 83 + 23 + 7 + 164 = 559 ≈ 560 ✓. The week's *report* carries ~434 confirmations while only
~52 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is
the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.2847, 0.3543, 0.1124, 0.0456, 0.0184, ≈0.0546 beyond)`; `Σ q = 0.870 = π` ✓.
`Report_t = 246`.

    g = 0.814570 (week on week)     : S q_k g^-k = 1.16746  => N ~ 246/1.16746 = 211
    g = 1.058605 (14-day equivalent): S q_k g^-k = 0.81385  => N ~ 246/0.81385 = 302
    geometric-mean g = 0.928605     : S = 0.95735           => N ~ 246/0.95735 = 257
    Cross-check via the ascertainment-corrected CFR: 41.91% applied to a cohort roughly one week earlier
    (week 50 re-solved with this round's q and g_geo for cases: 474/0.77165 ~ 614) gives 0.4191 x 614 ~ 257.
    The two independent routes agree to the unit. Take **N_deaths ~ 255 (range 210-305)**.

Then on-time ~73; late +1 ~90, +2 ~29, +3 ~12, +4 ~5 (~136 late in total); still missing after +4 ~47
(~33 permanent + ~14 pipeline). Sum check: 73 + 90 + 29 + 12 + 5 + 47 = 256 ≈ 255 ✓. The fractions in the CSV do
**not** depend on this column.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-12-08, cohort week 50) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "**Zero unverified alerts and zero uninvestigated suspects on all six days**, a third consecutive zero; confirmations implicitly pending **0.0%** of the week's 392" — used to push the case FAST corner (`c1` hi 0.490 → 0.615) | the run **ended**: 88 unverified alerts on 8 Dec and **335 uninvestigated validated-suspect-days** over 9–12 Dec; implicitly pending ≈**11.4%**, a level last seen in week 43 | a new **+0.13-day investigation-queue leg** enters the case and death CDFs; the case FAST corner is **pulled back** (`c1` 0.590 → 0.565, bar marginal 0.615 → 0.600) and the SLOW corner pushed out (0.320 → 0.295, marginal 0.300 → 0.285). This is the round's largest change to the *shape* |
| "The laboratory/isolation leg **shortens to 1.53 d**; the named analysis queue moved to North Kivu (86 and 102 unanalysed on 2–3 Dec) and cleared within the week" | the diagnosis is **confirmed**: the named not-analysed stock fell **200 → 49 sample-days**, the epicentre analysed +1.90% at −0.85 points positivity, and Ituri was "received and tested" on all six days | the leg shortens further to **1.44 d**; combined with the new investigation leg the total goes 1.53 → **1.57 d**, i.e. the improvement is cancelled by the new queue |
| "`π_deaths` **raised to 0.86**; Ituri's eventual coverage raised to **0.44** after 56.6% measured; North Kivu to **0.88** after 88.8%" | **Ituri went further, to 72.2%** — above the 0.44 setting, confirming the direction and again showing the 50/50 damping lags a fast-moving series; **North Kivu fell to 74.2%**, i.e. 0.88 was too high | Ituri raised to **0.64**, North Kivu cut to **0.84** (half-weighting the anomalous 8 December day); death-weighted coverage **0.710 → 0.770**; `π_deaths` **raised one notch to 0.87**. The implied true CFR falls to **41.91%**, back inside the historical band — the prior's uncertainty 6 is thereby **resolved in the prior's favour** |
| "North Kivu's **postponed-burial stock grew to 87** at the end of 5 December against ~28 a week earlier"; "(uncertainty 5) if the stock is in fact flat, the NK leg is ~0.72 d" | the stock was **76–99 on every single day** of the cohort week, with the carry-over explicitly named on four days. It is **not** a one-day artefact and **not** flat | the NK death→swab leg lengthens **0.887 → 1.342 d** and the blended leg **1.1438 → 1.3187 d**. Prior uncertainty 5 is **resolved against** the "definitional artefact" reading |
| "Zero revision on both metrics on all six days" | **zero again on all six**, and this time **mechanically confirmed**: the new `github_parser_conflicts` entries for 6–12 Dec contain the parser's *daily new* values, which equal the GitHub cumulative differences exactly on all seven days and both metrics | the far tail is **not** widened on notification-instability grounds; the case far tail is cut only to .972 (from .975), and on small-province evidence rather than on revision evidence |
| "The incremental CFR at **63.78%**, far outside its autumn band … two readings compete" (uncertainty 7) | the full week ending 6 Dec closed at **63.71%**; week 51 fell back to **57.84%**, and the community-death share of confirmations fell **40.31% → 32.70%** | the prior's reading (ii) — a *burst of fatal ascertainment*, not a collapse of case ascertainment — is **supported**, because the CFR fell back exactly as the post-mortem share fell back. `π_cases` is therefore held, not cut, and prior uncertainty 7 is largely retired |
| "The **5 December spike** (90 confirmations on 443 samples) is unexplained; either a genuine cluster or a release of results held earlier in the week" (uncertainty 3) | 6 December was also high (**82**) and 7 December low (**48**). Two consecutive high weekend days followed by a low Monday is the signature of a **weekend batch/catch-up pattern**, not of a one-day artefact | the "unexplained spike" item is **replaced** in the case SLOW corner by the investigation queue; the week-51 Saturday (52) is unremarkable, so no spike adjustment is needed this round |
| Projected Sunday 6 December at **~50 cases / ~27 deaths**, giving a week of ~442 / ~277 | the realised Sunday was **82 cases / 52 deaths**, and the week closed at **474 / 302** — the projection was **7.2% low on cases and 9.0% low on deaths** | the Sunday-ratio window now includes 6 December (ratio 1.358 cases / 1.256 deaths), raising the mean ratio **0.832 → 0.998** (cases) and **0.660 → 0.844** (deaths). The method self-corrects; the episode is recorded as evidence that the three-week Sunday ratio is itself noisy, and §5's ranges are kept wide |
| "`π_cases` **held at 0.73**; the process evidence improved on almost every leg but the CFR diagnostic deteriorated" | the CFR diagnostic improved; the process evidence split (laboratory up, investigation down) | **held at 0.73** again, now for a different reason: the two sides offset within the same round |
| "**WHO ESR 27** (15 November) is the newest; the cohort week has no independent cross-check" | **still 15 November**; now four weeks stale | both level intervals stay wide; no change |
| "The Ituri **493-death allocation block** is static at 16 October, 12 November and 20 November" | **no newer reading**; 20 November remains the latest, now 22 days stale | unchanged: retained as a tail risk feeding the death SLOW corner and the far-tail cut |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and — as WHO states explicitly — retrospective additions
enter only the cumulative totals, so the occurrence-week cohort's fill-in is not visible in the repo at any lag.
Everything scoreable above tests the *inputs* (revision behaviour, testing direction, queue sizes, swab coverage
and carry-over, the postponement-stock question, the CFR diagnostic, the Sunday ratios, the external cross-check),
not the estimate itself. This round is unusual in that **three** of the prior's named uncertainties (its 3, 5 and
7) got decisive evidence, and in each case the newer data resolved them — two in the prior's favour, one against.

### 6.1 Main uncertainties

1. **The investigation queue's meaning is ambiguous between a flow and a stock.** The daily lines state "X of Y
   validated alerts were investigated", which is a same-day completion rate. Summing the shortfalls over six days
   gives 335 suspect-days (≈11.4% of confirmations) if each day's shortfall is a fresh backlog; taking the week-end
   stock alone gives 73 (≈2.4%). The repo does not say whether the uninvestigated suspects of 9 December were
   investigated on 10 December or are still pending. The model uses the Little's-law time reading (0.13 d), which
   sits near the low end; if the backlog is genuinely cumulative the case `+1` bar is materially too fast and the
   headline ~0.01 too low. This is the round's largest judgment call and it drives the SLOW corner.
2. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*
   week cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is essentially
   not revised (§3.2) and was zero-revision on all twelve metric-days this round, twice confirmed. If the cohort
   were defined by notification date — what INSP actually tabulates — horizon-0 truncation would collapse to the
   aggregation leg alone (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched towards that
   reading (cases lo90 0.832, deaths lo90 0.602) but not all the way.
3. **The case-delay rebuild still rests on a single, now four-week-stale sentence.** WHO's median-5 / p90-14
   reading is for 15 November and is computed only on line-list cases with an onset date. The correction for the
   missing ~21% uses the **3 August** completeness figure (79.1%), now nineteen weeks old, and the *most
   conservative* feasible split of post-mortem cases into the line list (36.09% of them). This round the
   correction matters **more** than last round, because the cohort's alive-detected share (67.3%) is further below
   79.1%, which forces a line list that is 85.1% alive-detected and therefore a *slower* implied alive pathway
   (F_A(5) 0.6457 → 0.5806). If onset-dating has improved since August, the implied alive pathway is too slow and
   the headline ~0.01 too high.
4. **Ituri's swab coverage has now moved 31% → 57% → 72% in three weeks, and the contradicting source is four
   weeks stale.** INSP's daily lines give Ituri 35, 59, 79, 61 and 52 bodies swabbed against 54, 84, 108, 83 and 67
   alerts handled (five-day coverage 72.22%, and 102% against burials completed), with **no line at all for
   10 December**. WHO's last weekly table (week 46) gave Ituri completing 679 of 718 burial requests (94.6%).
   Ituri's eventual coverage could plausibly be anywhere between 0.55 and 0.85. At 0.80 the death-weighted
   coverage would be ~0.826 and the death headline ~0.705; at 0.55 it would be ~0.738 and the headline ~0.721 —
   i.e. about **±0.008** on the headline, and more on the `+3`/`+4` profile.
5. **North Kivu's 8 December swab line (2 bodies swabbed against 69 burials carried out, with eight swab failures)
   is almost certainly incomplete reporting rather than a true coverage.** It is given half weight, which puts NK's
   eventual coverage at 0.84. Taking the line at face value gives 0.82 and a death headline of ~0.718; excluding it
   entirely gives 0.87 and ~0.712. The repo gives no way to decide.
6. **No WHO report has covered the cohort week for three consecutive rounds.** There is no independent
   confirmation of the week's increments, and no week-49, -50 or -51 figures for alerts, contacts, burial
   completion or national sample volumes. In particular **no national samples-analysed figure is published for any
   cohort day**, so §3.3's throughput comparison is epicentre-only (plus three Haut-Uele days) and the national
   laboratory denominator in §3.4 is an estimate (511.3/day) rather than a reading.
7. **The isolation column and the provincial enumeration now disagree by 4.5%** (1 064 vs an epicentre-scaled
   1 112), against 0.37% last round. The column is used because it is exact on two days, but on the scaled reading
   the laboratory/isolation leg would be 1.505 d rather than 1.44 d, worth about +0.004 on the case headline.
8. **The Ituri burial line is missing for 10 December**, so Ituri's coverage rests on five days; and Ituri's and
   North Kivu's carry-over statements are internally inconsistent by 1 and by 17–22 bodies respectively (§2e items
   4–5), which is why the North Kivu queue is computed as a 50/50 blend of an own-week and a four-week pooled
   reading rather than from either alone.
9. **Named security, labour and acceptance disruptions affected the cohort week and have no stated resolution:**
   strike movements of health personnel disrupting treatment and isolation centres on 7 and 8 December; the
   Masereka transit-centre providers' strike, now in its second week, named again on 8 and 9 December together
   with low motivation linked to payment follow-up; the refusal of investigation and transfer of a febrile
   traveller at Mangwene (Haut-Uele) on 11 December; Haut-Uele's point-of-entry reporting at 23.5% and 29.4%;
   Nord-Ubangi registering no activity at its crossings; two bodies at Mandima left unswabbed after an
   ADF-attributed attack; and only 18 of Ituri's 38 ambulances operational on 9 December. Such disruptions produce
   multi-week drags rather than one-week dips.
10. **Signals the permitted evidence does not let me assess.** There is no line list with paired onset and report
    dates for the cohort week — only WHO's two summary percentiles for a vintage four weeks old, and the 3 August
    onset-completeness figure. There is no published aggregate turnaround time at specimen level, and none was
    sought. There is no way to observe an occurrence-week cohort filling in, because INSP does not revise by
    occurrence date. **Sunday 13 December is unobserved entirely.** There is no Ituri burial line for 10 December,
    no national samples-analysed figure for any cohort day, no Haut-Uele laboratory figure for 10–12 December, no
    newer reading of the Ituri 493-death allocation block, and no statement of how many of the 335 uninvestigated
    validated suspects, the 88 unverified alerts, the 49 unanalysed epicentre samples, Tshopo's 45 unanalysed
    samples or North Kivu's postponed bodies were subsequently worked and with what result. The `π` values
    themselves (0.73 and 0.87) are judgment settings carried forward through a damped update rule and are **not**
    measurable in this repository.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
  Column order and header text match `forecasts/future_underreporting/2026-12-08.csv`.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from
  a single median and a monotone weight ladder, §4.4). Ties after rounding, which satisfy `≤`: case `late_+4`
  lo10 = median = 0.013, lo20 = lo30 = 0.012, lo40 = lo50 = 0.011; death `late_+4` lo10 = lo20 = 0.017,
  lo40 = lo50 = 0.015.
- **Cases:** Σ late = 0.411 + 0.149 + 0.040 + 0.013 = 0.613; 0.906 − 0.613 = 0.293 = `still_+4` ✓.
  `still` = 0.495 / 0.346 / 0.306 / 0.293 = 0.906 − cumulative late (0.411 / 0.560 / 0.600 / 0.613) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.354 + 0.112 + 0.046 + 0.018 = 0.530; 0.715 − 0.530 = 0.185 = `still_+4` ✓.
  `still` = 0.361 / 0.249 / 0.203 / 0.185 = 0.715 − cumulative late (0.354 / 0.466 / 0.512 / 0.530) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.651 against cases
  `unreported_this_week` hi90 0.957 ✓ and lo90 0.358 against 0.832 ✓; deaths `still_+1` hi90 0.487 against 0.802 ✓
  and lo90 0.244 against 0.602 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4). Spot checks: cases `still` lo50 ladder
  0.439 / 0.283 / 0.247 / 0.236 ✓; hi80 ladder 0.617 / 0.487 / 0.430 / 0.409 ✓; deaths `still` lo50 ladder
  0.313 / 0.210 / 0.170 / 0.155 ✓; hi80 ladder 0.459 / 0.346 / 0.288 / 0.263 ✓.
- Horizon week-endings 2026-12-20 / 12-27 / 2027-01-03 / 2027-01-10 = `current_week_ending` + 7/14/21/28 d ✓ (all
  Sundays, and the first four Sundays strictly after `forecast_date` 2026-12-15 ✓); `horizon_week_ending` for
  horizon 0 is `current_week_ending` 2026-12-13 ✓. `horizon_week_ending` equals `horizon_date` at the same `+k` ✓.
- `anchor_date` 2026-12-12 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**13 210 / 6 598**, SitRep N°212, published 13 December) ✓; `current_week_ending`
  2026-12-13 is the latest Sunday on or before `forecast_date` 2026-12-15 ✓.
- No existing file was overwritten: `forecasts/future_underreporting/2026-12-15.csv` and
  `reasoning/2026-12-15_future-underreporting.md` are new; the 2026-12-08 and earlier rounds are untouched, and no
  other file in the repository was modified.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced
  delay distribution was used; no laboratory, sampling, diagnostic, clinical, infection-prevention, dosing,
  vaccination or other operational-protocol material was used or reproduced — only population-level surveillance
  aggregates (counts, coverage rates, verification, investigation and transfer percentages, sample volumes,
  positivity and received-vs-analysed counts, isolation and bed stocks, burial-alert, burial, postponement and
  swab-failure counts, contact-follow-up denominators and rates, point-of-entry traveller volumes and screening
  and report completeness, and WHO's published aggregate delay percentiles).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
