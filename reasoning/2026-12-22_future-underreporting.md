# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-12-22** · information cutoff **2026-12-22T06:05Z** · `anchor_date` **2026-12-18** ·
`current_week_ending` **2026-12-20** (ISO week 52, Mon 14 Dec → Sun 20 Dec). Companion CSV:
`forecasts/future_underreporting/2026-12-22.csv` (**18 rows = DRC × 2 metrics × 9 quantities**, 19-column quantile
header). First run for this date, no `_v` suffix; no existing file was overwritten.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (by symptom
onset) and deaths (by date of death) that truly occurred in **14 December → 20 December 2026** *and will eventually
be reported as confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports**
in each of the four following weekly reports. It is **not** a four-week incidence forecast and **not** the
permanent-undercount estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are
excluded from the denominator and estimated separately (the underreporting task). `still_unreported_fraction` at
`+4` is the bridge to that separate estimate.

**Prior.** No `prior_forecasts/` mount this session. The previous round's in-repo files —
`forecasts/future_underreporting/2026-12-15.csv` and `reasoning/2026-12-15_future-underreporting.md` (cohort week
51, 7–13 December) — are treated as the mounted previous forecast, scored in §6.0 and revised, not copied.

**Six headline changes this round.**

1. **The whole cohort week is now observable except the Sunday — but the CSV's last row is blank on both
   confirmed metrics.** `DRC_numerical_data_daily.csv` ends `DRC,2026-12-19,,,3849,,,909,`: recovered and isolation
   are present, cumulative confirmed cases and deaths are **blank**, because the INSP fallback parsed the SitRep's
   *daily new* cells (`"71"` cases, `"43"` deaths) rather than the cumulative. So `anchor_date = 2026-12-18`
   (13 566 / 6 800). The 19 December report itself **is** in the repo: `spread_summary.json` gives the day's
   cumulative total as **13 637 confirmed cases and 6 843 confirmed deaths**, and 13 566 + 71 = 13 637 ✓,
   6 800 + 43 = 6 843 ✓. §2b.
2. **The first non-zero retrospective revision in weeks — but it is +1 on each metric, on one day.** On
   13 December the cumulative series moves 13 210 → 13 278 (**+68**) while the stated daily new is **67**; deaths
   6 598 → 6 635 (**+37**) against a stated **36**. Both parser and GitHub extractions agree on the stated-new
   values, so this is a genuine **+1 / +1 retrospective addition** on the previous cohort's Sunday. On 14–19
   December the identity is exact again on all twelve metric-days. §3.2.
3. **The alert-investigation queue got substantially worse — the worst reading in the series.** Investigation
   completion fell **88.93% → 82.22%**, with **528 uninvestigated validated-suspect-days** over six days
   (115, 122, 14, 80, 106, 91) — on the prior rounds' convention **≈17.8% of the week's confirmations implicitly
   pending**, against 11.4% last week and 0.0% in weeks 47, 48 and 50. The investigation-queue leg nearly doubles,
   **0.13 → 0.22 d**. §3.3.
4. **A named, dated strike — and a named, dated recovery.** Providers engaged in the response in North Kivu struck
   over **more than three months of unpaid bonuses**, paralysing field activities, contact follow-up, IPC and
   safe-and-dignified-burial work at Beni on 14–17 December; INSP records the strike **lifted on the evening of
   17 December**, "followed by an improvement of contact follow-up in the province" (73.5% → 77.8% → 78.9%).
   **Seven points of control in Beni, Oicha and Mabalako remained on strike through 19 December.** This is the
   first round with an explicit disruption-and-resolution pair inside the cohort week, and it is why the case
   FAST corner is widened at the same time as the SLOW corner. §3.3.
5. **Post-mortem ascertainment improved sharply in both epicentre provinces.** Ituri swab coverage against burial
   alerts **72.2% → 83.2%**; North Kivu **74.2% → 88.6%** (97.7% against burials completed), with "no body left
   unswabbed" on 18 December and no swab failure on 16 December. Death-weighted national post-mortem coverage
   rises **0.770 → 0.818 (+4.8 points)**, so `π_deaths` is raised **0.87 → 0.88**. The implied true CFR falls to
   **41.58%**, comfortably inside the historical 40.8–42.0% band. §3.3, §4.1c.
6. **The 493-death Ituri allocation block finally has current readings — and INSP now says in terms that the
   published series may be revised.** `context_summary.json` carries a reading for **every day 11–19 December**:
   harmonisation and reconciliation between the data-management pillar and the provinces of Ituri and Tshopo is
   under way, a validation meeting is pending, 493 Ituri deaths remain unattributed to any health zone, and
   **"the series published for the two provinces may still be revised"**. Last round the newest reading was
   20 November. This is the strongest *forward-looking* backfill statement any round has had, and it drives the
   death far-tail cut and the death SLOW corner. §3.2, §4.1e.

**Net effect.** The case headline is essentially flat (0.906 → **0.905**; like-for-like week-end basis
0.893 → 0.892) and the death headline rises slightly (0.715 → **0.718**; week-end 0.693 → 0.696). The case
backfill is marginally slower at `+1` (`late_+1` 0.411 → 0.405) and the **speed interval is widened on both
sides** — the strike-and-recovery supports the fast corner, the record investigation queue the slow one.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation. Rows re-read 2026-11-01 → **2026-12-19**; last two rows `DRC,2026-12-18,13566,6800,3815,,,1036,` and `DRC,2026-12-19,,,3849,,,909,` (**both confirmed fields blank on the last row**). Cohort days 14–18 Dec all present; **2026-12-19 blank on both confirmed metrics and 2026-12-20 absent**. The 2026-11-02 gap, the 2026-10-07 / 2026-10-08 blanks and the 2026-10-25 isolation blank persist. Isolation inside the cohort week: 1 104, 1 135, 1 135, 1 143, 1 036, 909 (§3.4) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror `latest_date` **2026-12-18** for cases, deaths, recovered and isolation, `latest_value` **13 566 / 6 800 / 3 815 / 1 036**. `insp_fallback` `date "2026-12-19"`, `report_number "219"`, `post_url` `insp.cd/sitrep-n219-mve-bdbv-19-12-2026/`, `values` **cases `"71"`, deaths `"43"`, recovered `"3849"`, isolation `"909"`** — the first two are the *daily new* cells, which is why the combined CSV left them blank (§2b, §2e). **Six new `github_parser_conflicts` entries, 2026-12-13 → 2026-12-18**, all `github_retained`, in which the parser value is the day's *new* count — used as the revision cross-check in §3.2. No new `insp_gap_fallbacks` other than the 2026-12-19 one. Suspect columns still end 2026-08-04 / 2026-07-11 |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for an eleventh consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1363): day-by-day narrative for SitReps covering **13–19 December** — daily new confirmed cases with provincial split, confirmed deaths split community / treatment-centre, national cumulative totals (**13 637 / 6 843 at 19 Dec, CFR 50.2%**), affected-health-zone counts (**66 of 178, 37.1%**, rising to **67 of 178, 37.6%** when Nord-Ubangi goes 1/11 → 2/11; **246 of 3 104 health areas, 7.9%**), the six provinces notifying no case on 19 December, and the elapsed-time statements (**Sud-Ubangi 88 days, Bas-Uele 71 days, Nord-Ubangi 38 days since its last confirmed case tested negative**). `report_history` (lines ~1340–1353) confirms **D+1 publication**: `2026-12-19_INSP_report.pdf` carries `date_report` **2026-12-20**, i.e. published before the cutoff; there is **no report with a 20 December data day**. Ituri record (line 2721): provincial cumulative **8 723 / 4 170** at 19 Dec, **8 605 / 4 104** at 13 Dec, with daily cases and community/CTE death splits. North Kivu record (line 8075): **4 150 / 2 373** at 19 Dec, **3 914 / 2 233** at 13 Dec, with daily cases and death splits. The newest WHO/AfroWHO report in the repo is still dated **2026-11-15** — **no WHO report covers the cohort week**, for a fourth consecutive round |
| `data/npi-summaries/npi_summary.json` | line 1233 (**national alert cascade 14–19 Dec**: alerts, living/death split, verification, validation, invalidation, investigation, transfer, provinces transmitting, and INSP's statement on weak notification/validation in Tshopo and Bas-Uele); 2685 (**contact follow-up 14–19 Dec** with numerators and denominators); 3953 (**Ituri safe-and-dignified-burial alerts, burials, bodies swabbed and failures 14–19 Dec**); 5181 (**provincial laboratory enumeration 14–19 Dec**: samples received vs analysed vs pending, positivity, Haut-Uele's reporting coverage); 7880 (**patients in isolation with provincial confirmed/suspected splits 14–19 Dec**); 10281 (point-of-entry/control traveller volumes, screening and report completeness, Ituri and Haut-Uele); 18766 (**North Kivu burial pillar 14–19 Dec** incl. carry-over, postponements and unsecured bodies); 23561 (**named strike / labour disruptions 14–19 Dec, including the lifting on 17 December**); 25465 (Tshopo burial line); 8968, 13701, 20073, 21056, 28610, 29185, 32988 and others (logistics, IPC, community engagement, risk communication — read, not used for any quantity) |
| `data/context-summaries/context_summary.json` | **49903 (WHO's onset→report delay: median 5 days, 90th percentile 14 days; weeks 44–46 incomplete — data as of 15 November 2026, unchanged and now five weeks stale)**; 4887 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**; the **3 066** confirmed cases with vital status and date of symptom onset underlying the curve at 3 August — **still the newest such reading**; the most recent period of the curve **explicitly flagged as potentially incomplete**); **51317 (the Ituri/Tshopo harmonisation-and-reconciliation record with a reading for every day 11–19 December: 493 Ituri deaths still unattributed, validation meeting pending, "the series published for the two provinces may still be revised")**; 17255 (the older 16 Oct / 12 Nov / 20 Nov readings of the same 493 block); 29428 (WHO's **median eight days from symptom onset to death, with almost half of deaths in the first week of illness**); 12578 (older onset-date-completeness readings, not used for any quantity) |
| `data/pharma-summaries/pharma_summary.json` | not used for any quantity; no clinical, dosing or vaccination content was read or used |

**Safety boundary.** Only population-level surveillance aggregates were taken: counts, coverage rates,
verification / investigation / transfer percentages, sample *volumes*, *positivity* and counts *received vs
analysed vs pending*, isolation and bed stocks, burial-alert, burial, postponement and swab-failure counts,
contact-follow-up denominators and rates, point-of-entry traveller volumes and reporting completeness, and WHO's
published aggregate delay percentiles. **No laboratory, sampling, diagnostic, clinical-management,
infection-prevention, dosing, vaccination or other operational-protocol content was retrieved, restated or used,
and none is reproduced here.** Several source records mix such material with the epidemiological aggregate (the
laboratory, case-management, IPC, decontamination and logistics paragraphs in particular); in every case only the
aggregate was used and the rest ignored. In particular, the laboratory lines of `npi_summary.json` line 5181 mix
specimen-type and handling description with the counts received / analysed / pending and the positivity
percentages; **only those counts and percentages were taken**, and the specimen-type, handling, transport and
compliance material was skipped and is not reproduced. Where a passage could not be separated cleanly it was left
out. No per-specimen turnaround time was sought or used.

---

## 2. Frame

**a) Calendar.** The pipeline contract states that 2026-12-20 and 2026-12-27 are Sundays; checked by hand against
the previous round's established Sunday 2026-12-13 (13 Dec + 7 = 20 Dec ✓, +14 = 27 Dec ✓). `forecast_date`
2026-12-22 is the following Tuesday (20 Dec + 2 ✓). `current_week_ending` = the latest Sunday on or before
`forecast_date` = **2026-12-20** (the next Sunday, 27 Dec, is after the forecast date). The cohort is Mon
**2026-12-14** → Sun **2026-12-20** (ISO week 52).

**b) Anchor — two days short, for a parser reason, not a reporting reason.** The processed CSV's last row with
cumulative confirmed cases or deaths is **2026-12-18** (**13 566 / 6 800**, INSP SitRep N°218). So
`anchor_date = 2026-12-18`, `anchor` = **13 566 cumulative confirmed cases** and **6 800 cumulative confirmed
deaths**. The 2026-12-19 row exists but is blank on both confirmed fields, because the INSP fallback extracted the
SitRep's *daily new* cells (`71` / `43`) and the pipeline did not accept them as cumulative — the same failure
mode as the 2026-10-07 / 2026-10-08 `"4"` / `"2"` rows. The underlying report **is** in the repo and reconciles
exactly:

    CSV 18 Dec cumulative           13 566 cases ; 6 800 deaths
    + fallback "new" cells             + 71      ;   + 43
    = 13 637 / 6 843  =  the cumulative total stated verbatim in spread_summary.json for 19 December  ✓

The anchor gap to `current_week_ending` is therefore **2 days in the CSV but only 1 day in the repo**. Publication
is D+1 (`2026-12-19_INSP_report.pdf` carries `date_report` 2026-12-20), so the 19 December data point was
published on 20 December, before the cutoff; the 20 December data point would be published on 21 December but is
**not in the repo**. Effective publication gap last-in-repo-day → `forecast_date` = **3 days**.

**c) Reconstructed daily series for the cohort week** (every value cross-checked against the CSV where the CSV has
one; Sunday 13 December shown as the pivot day):

| date | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE |
|---|---|---|---|---|---|
| Sun 13 Dec | 13 278 ✓CSV | 67 (NK 51, Ituri 15, HU 1) | 6 635 ✓CSV | 36 | 29 + 7 |
| **Mon 14 Dec** | **13 346** ✓CSV | **68** (NK 38, Ituri 27, HU 3) | **6 678** ✓CSV | **43** | 26 + 17 |
| **Tue 15 Dec** | **13 392** ✓CSV | **46** (NK 30, Ituri 15, HU 1) | **6 710** ✓CSV | **32** | 19 + 13 |
| **Wed 16 Dec** | **13 445** ✓CSV | **53** (NK 36, Ituri 17) | **6 741** ✓CSV | **31** | 20 + 11 |
| **Thu 17 Dec** | **13 493** ✓CSV | **48** (NK 33, Ituri 15) | **6 767** ✓CSV | **26** | 14 + 12 |
| **Fri 18 Dec** | **13 566** ✓CSV | **73** (NK 53, Ituri 19, HU 1) | **6 800** ✓CSV | **33** | 22 + 11 |
| **Sat 19 Dec** | **13 637** (narrative; CSV blank) | **71** (NK 46, Ituri 25) | **6 843** (narrative; CSV blank) | **43** | 28 + 15 |
| *Sun 20 Dec* | *unobserved* | *~59 (projected, §5)* | *unobserved* | *~32 (projected)* | — |

Province sums check on every cohort day: 38+27+3 = 68 ✓; 30+15+1 = 46 ✓; 36+17 = 53 ✓; 33+15 = 48 ✓;
53+19+1 = 73 ✓; 46+25 = 71 ✓.
Death splits: 26+17 = 43 ✓; 19+13 = 32 ✓; 20+11 = 31 ✓; 14+12 = 26 ✓; 22+11 = 33 ✓; 28+15 = 43 ✓.

Six-day cohort totals (14–19 Dec), from the cumulative series:
cases 13 637 − 13 278 = **359**; stated 68+46+53+48+73+71 = **359** ⇒ **revision 0**;
deaths 6 843 − 6 635 = **208**; stated 43+32+31+26+33+43 = **208** ⇒ **revision 0**.
Restricted to the five CSV-observed days: 13 566 − 13 278 = 288 = 68+46+53+48+73 ✓;
6 800 − 6 635 = 165 = 43+32+31+26+33 ✓.

Provincial cross-check (from `spread_summary.json`):
**Ituri** 8 605 / 4 104 (13 Dec) → **8 723 / 4 170** (19 Dec): cases 118 = 27+15+17+15+19+25 ✓;
deaths 66 = 19+14+7+7+8+11 ✓.
**North Kivu** 3 914 / 2 233 (13 Dec) → **4 150 / 2 373** (19 Dec): cases 236 = 38+30+36+33+53+46 ✓;
deaths 140 = 23+17+24+19+25+32 ✓.
**Others** = 359 − 118 − 236 = **5** cases (Haut-Uele 3, 1, 1 on 14, 15, 18 Dec ✓) and
208 − 66 − 140 = **2** deaths (one on 14 Dec, one on 15 Dec, by daily residual). Every provincial chain closes.

Death shares used in §3.3 and §4.1e: **Ituri 66/208 = 0.317308**, **North Kivu 140/208 = 0.673077**,
**others 2/208 = 0.009615** (sum 1.000000 ✓). Case shares: Ituri 118/359 = 0.328691,
North Kivu 236/359 = 0.657382, others 5/359 = 0.013928 — the two epicentre provinces carry **98.61%** of the
week's confirmations and **99.04%** of its confirmed deaths.

**d) Country scope — DRC only, as specified.** No non-DRC figure enters this CSV.

**e) Repo-series integrity — one +1 revision, one parser blank, otherwise clean.**

- The narrative's cumulative totals equal the CSV on **all six** days 13–18 December (13 278 / 6 635;
  13 346 / 6 678; 13 392 / 6 710; 13 445 / 6 741; 13 493 / 6 767; 13 566 / 6 800), and the 19 December narrative
  total reconstructs exactly from the CSV plus the fallback's new-case cells (§2b).
- `github_parser_conflicts` carries a **new entry for each of 13–18 December** in which the parser extracted the
  day's *new* count rather than the cumulative; all resolved `github_retained`. Used as evidence in §3.2.
- `outdated_INSP_reports.csv` unchanged; the only new `insp_gap_fallbacks` entry is the 2026-12-19 one.
- **No new WHO external situation report.** The newest WHO/AfroWHO item is dated **2026-11-15**, so for a
  **fourth** consecutive round the cohort week has **no independent external corroboration**, and WHO's weekly
  pillar figures are now **five weeks stale**.

*Disagreements with the series, noted:*
1. **The 13 December +1 / +1.** The CSV's day-on-day difference (68 cases, 37 deaths) exceeds the stated daily new
   (67, 36) by one on each metric. Two independent extractions (parser `"67"` / `"36"`, GitHub cumulative 13 278 /
   6 635) agree on both numbers, so this is a real retrospective addition, not a transcription error. It falls in
   the *previous* cohort week, so it does not change this week's totals; it is used only as evidence in §3.2.
2. **The processed CSV disagrees with the repo's own narrative for 19 December**: blank confirmed fields against a
   stated cumulative 13 637 / 6 843. The CSV is the reference series, so `anchor_date` is 2026-12-18; but the
   narrative value is used for the cohort composition because it reconciles exactly (§2b). This is the round's
   most consequential data-handling judgment and it is stated here explicitly.
3. **The provincial isolation enumeration does not sum to the national column** on several days (e.g. 17 Dec:
   North Kivu 703 + Ituri 317 + Haut-Uele 23 = 1 043 against 1 143). The epicentre-scaling cross-check now gives
   1 056 against the column's 1 077 — a **2.0% gap**, narrower than last round's 4.5%. The column is used (§3.4);
   the sensitivity is stated there.
4. **Ituri's isolation split on 19 December is printed in reversed order** ("279 patients in beds (84 suspected
   and 195 confirmed cases)"), giving a suspect share of 0.301 against 0.68–0.71 on the other five days. Both
   readings are carried in §3.4 and the sensitivity stated.
5. **North Kivu's laboratory line for 17 December reports more analysed than received** (275 received, 277
   analysed, "three still under analysis"). The stated pending count (3) is used; the 2-unit excess is carry-over
   from the previous day.
6. **North Kivu's burial carry-over does not always match the previous day's stated postponement** (15 Dec
   postponed 99 against 16 Dec's "101 carried over"; 16 Dec postponed 96 against 17 Dec's "96 carried over" ✓
   exact). Handled by the 50/50 own-week / pooled blend in §3.3.
7. **There is no North Kivu burial enumeration for 14 December** (narrative only) and **no carry-over figure for
   18 December**, so the NK postponement stock rests on four stated end-of-day values and the swab coverage on
   four days.
8. **Sunday 20 December is unobserved** and has to be projected (§5) for the context counts; the CSV fractions do
   not depend on that projection.

*Unresolved items carried forward:* the missing 2026-11-02 data day; the 2026-10-07 / 2026-10-08 blanks; the
9 065/9 066 conflict at 11 October; the 2026-08-05 blank; the 2026-10-27 isolation conflict (936 vs 36); the
suspect columns ending 2026-08-04 / 2026-07-11; the mislabelled `national_suspected_cases_in_isolation` column;
the `insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25; and the 30 October `5058` vs `5372` death
conflict.

**f) Horizons.** `+1` **2026-12-27**, `+2` **2027-01-03**, `+3` **2027-01-10**, `+4` **2027-01-17**
(= `current_week_ending` + 7 / 14 / 21 / 28 d). Day-of-week arithmetic by hand: 20 Dec + 7 = 27 Dec (Sunday,
confirmed by the contract); December has 31 days, so 27 Dec + 7 = 34 Dec = **3 January 2027**; 3 Jan + 7 =
10 Jan; 10 Jan + 7 = 17 Jan. All four are Sundays and are the first four Sundays strictly after `forecast_date`
2026-12-22. `horizon_week_ending` for horizon 0 is `current_week_ending` 2026-12-20.

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments

| week ending | cases cum | Δ cases | deaths cum | Δ deaths | incremental CFR |
|---|---|---|---|---|---|
| 2026-11-15 | 11 432 | 442 | 5 593 | 239 | 54.07% |
| 2026-11-22 | 11 886 | 454 | 5 832 | 239 | 52.64% |
| 2026-11-29 | 12 366 | 480 | 6 082 | 250 | 52.08% |
| 2026-12-06 | 12 840 | 474 | 6 384 | 302 | 63.71% |
| **2026-12-13 (now complete)** | **13 278** | **438** | **6 635** | **251** | **57.31%** |
| **2026-12-20 (cohort, 6 of 7 days observed)** | **13 637 (Sat)** | **359 in 6 d** | **6 843 (Sat)** | **208 in 6 d** | **57.94%** |

    matched Mon-Sat : cases 359 / 370 = 0.970270 => -2.97% ; deaths 208 / 214 = 0.971963 => -2.80%
    matched Mon-Fri : cases 288 / 318 = 0.905660 => -9.43% ; deaths 165 / 191 = 0.863874 => -13.61%
    full-week projection (Sunday ratios, SS5) : cases ~418 , deaths ~240
      => week on week  cases 418/438 = 0.954338 (-4.57%) ; deaths 240/251 = 0.956175 (-4.38%)
    cumulative CFR : 6 800 / 13 566 = 50.125% (anchor) ; 6 843 / 13 637 = 50.180% (19 Dec)
                     (13 Dec 49.970% ; 6 Dec 49.720%)

**The incremental CFR is stable in its new, higher band.** 57.31% in the completed week 51 and **57.94%** on the
six observed cohort days, against the 45–56% band of September–November. The community-death share of
confirmations rose **32.70% → 35.93%**, which is the arithmetic counterpart (§3.6): more of the week's
confirmations are being found post-mortem again.

**The 21-day and 14-day readings.**

    weeks 50-52 (30 Nov - 20 Dec)  : 13 696 - 12 366 = 1 330 cases ;  6 875 - 6 082 = 793 deaths
    weeks 47-49 ( 9 Nov - 29 Nov)  : 12 366 - 10 990 = 1 376 cases ;  6 082 - 5 354 = 728 deaths
    cases  : 1 330/1 376 = 0.966570 , ln = -0.0340030 , /3 = -0.0113343 , exp = 0.988730 => -1.13% / week
    deaths :   793/  728 = 1.089286 , ln =  0.0855190 , /3 =  0.0285063 , exp = 1.028916 => +2.89% / week

    weeks 51-52 ( 7 Dec - 20 Dec)  : 13 696 - 12 840 =   856 cases ;  6 875 - 6 384 = 491 deaths
    weeks 49-50 (23 Nov -  6 Dec)  : 12 840 - 11 886 =   954 cases ;  6 384 - 5 832 = 552 deaths
    cases  :   856/  954 = 0.897275 , ln = -0.1083830 , /2 = -0.0541915 , exp = 0.947250 => -5.27% / week
    deaths :   491/  552 = 0.889493 , ln = -0.1170940 , /2 = -0.0585470 , exp = 0.943134 => -5.69% / week

    (the 20 December cumulative 13 696 / 6 875 is the projection of SS5 : 13 637 + 59 ; 6 843 + 32)

**For the first time in several rounds the readings no longer bracket zero for cases** (−4.6% / −5.3% / −1.1%, all
negative) and are two-of-three negative for deaths (−4.4% / −5.7% / +2.9%). Uniform within-week weights are
therefore mildly biased in a **known** direction; the sensitivity is computed in §4.1d and is **−0.001 (cases)**
and **−0.003 (deaths)** on the headline. It is carried in the lower interval tails, not in the median, which
preserves the convention of this series.

**Geographic contraction continues.** The national count fell to **66 of 178 health zones (37.1%)** and **246 of
3 104 health areas (7.9%)** across eight provinces — down from 69 / 249 a week earlier — rising to **67 of 178
(37.6%)** only when Nord-Ubangi moves 1/11 → 2/11 late in the week. On 19 December **six of the eight affected
provinces notified no new case**. INSP reports **Sud-Ubangi at 88 days and Bas-Uele at 71 days** since their last
confirmed case, and **Nord-Ubangi on its 38th day**, four short of the 42-day threshold.

### 3.2 Measured retrospective (backfill) magnitudes — zero inside the cohort, +1/+1 just before it

Cases (stated new vs cumulative difference, day by day):

     13 Dec  13278 - 13210 = 68 ; stated 67 => **+1**   (previous cohort week)
     ---- cohort week begins ----
     14 Dec  13346 - 13278 = 68 ; stated 68 => 0
     15 Dec  13392 - 13346 = 46 ; stated 46 => 0
     16 Dec  13445 - 13392 = 53 ; stated 53 => 0
     17 Dec  13493 - 13445 = 48 ; stated 48 => 0
     18 Dec  13566 - 13493 = 73 ; stated 73 => 0
     19 Dec  13637 - 13566 = 71 ; stated 71 => 0
     -----------------------------------------------------
     net revision over the six cohort days = 0

Deaths:

     13 Dec   6635 -  6598 = 37 ; stated 36 => **+1**   (previous cohort week)
     ---- cohort week begins ----
     14 Dec   6678 -  6635 = 43 ; stated 43 => 0
     15 Dec   6710 -  6678 = 32 ; stated 32 => 0
     16 Dec   6741 -  6710 = 31 ; stated 31 => 0
     17 Dec   6767 -  6741 = 26 ; stated 26 => 0
     18 Dec   6800 -  6767 = 33 ; stated 33 => 0
     19 Dec   6843 -  6800 = 43 ; stated 43 => 0
     -----------------------------------------------------
     net revision over the six cohort days = 0

**The machine check, again.** `github_parser_conflicts` records, for every day 13–18 December, an entry in which
the PDF parser returned the SitRep's *daily new* grid cell: cases **67, 68, 46, 53, 48, 73**; deaths **36, 43, 32,
31, 26, 33**. Those values equal the day-on-day differences of the retained GitHub cumulative series exactly on
**five of six days and both metrics**, and differ by exactly **+1 on 13 December on both metrics**. Two
independent extractions of the same PDFs therefore agree everywhere except on one day, where they disagree by the
smallest possible amount. That is a genuine late addition, and it is the first non-zero reading in the notification
series since week 44.

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 →
0 → 0 → 0 → 0 → −1 → −10 (w43) → +3 (w44) → 0 (w45) → 0 (w46) → 0 (w47) → 0 (w48) → 0 (w50) → 0 (w51 observed
part) → **+1 on 13 Dec, 0 across w52**.
Death side: +15 (w32) → +3 (w33) → 0 (w34–w42) → −1 (w43) → 0 (w44–w46) → −2 (w47) → 0 (w48) → 0 (w50) → 0 (w51
observed part) → **+1 on 13 Dec, 0 across w52**.

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They
say nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives; cases with
onset in 14–20 December that are not yet confirmed simply appear in *later* weeks' notification counts. That is
precisely the recoverable delay estimated here, and it is why `unreported_this_week` is large while measured
retrospective revision is ~0.

**The death *attribution* block: 493, now with current readings and an explicit revision warning.**
`context_summary.json` line 51317 carries a reading for **every day 11–19 December**: harmonisation and
reconciliation of the data between the data-management pillar and the provinces of **Ituri and Tshopo** is under
way, a harmonisation meeting with stakeholders is pending for validation, **493 deaths remain unattributed to any
health zone in Ituri**, and **"the series published for the two provinces may still be revised"**. On 18 and
19 December the block is explicitly confirmed unchanged. Last round the newest reading was 20 November; the block
is now a **current, forward-looking** statement that the published series is not final. It therefore moves from a
tail risk to an active driver of the death far tail (§4.1e) and the death SLOW corner (§4.4).

### 3.3 Confounders: investigation queue at a series high, strike with a dated resolution, testing up

*Alert cascade — the worst investigation week in the series* (`npi_summary.json` line 1233):

| day | alerts | living + deaths | verified | validated | % of alerts | investigated | **uninvestigated** | transferred | provinces |
|---|---|---|---|---|---|---|---|---|---|
| **14 Dec** | 4 724 | 4 606 + 118 | **100%** | 473 | 10.0 | **358 (75.7%)** | **115** | 242 | 7 |
| **15 Dec** | 5 793 | 5 633 + 160 | **100%** | 556 | 9.6 | **434 (78.1%)** | **122** | 284 | 7 |
| **16 Dec** | 4 531 | 4 365 + 166 | **100%** | 492 | 10.9 | **478 (97.2%)** | **14** | 277 | 7 |
| **17 Dec** | 5 533 | 5 399 + 134 | **100%** | 459 | 8.3 | **379 (82.6%)** | **80** | 261 | 7 |
| **18 Dec** | 5 361 | 5 216 + 145 | **100%** | 542 | 10.1 | **436 (80.4%)** | **106** | 299 | 7 |
| **19 Dec** | 5 172 | 5 046 + 126 | **100%** | 447 | 8.6 | **356 (79.6%)** | **91** | 252 | 7 |

Internal checks: living + deaths = alerts on every day (4 606+118 = 4 724 ✓; 5 633+160 = 5 793 ✓;
4 365+166 = 4 531 ✓; 5 399+134 = 5 533 ✓; 5 216+145 = 5 361 ✓; 5 046+126 = 5 172 ✓);
validated + invalidated = alerts on every day (473+4 251 ✓; 556+5 237 ✓; 492+4 039 ✓; 459+5 074 ✓; 542+4 819 ✓;
447+4 725 ✓); and every printed percentage reproduces from the counts (473/4 724 = 10.01%; 556/5 793 = 9.60%;
492/4 531 = 10.86%; 459/5 533 = 8.30%; 542/5 361 = 10.11%; 447/5 172 = 8.64%) — **no percentage mismatch this
week**, unlike last round's 8 December line.

    S alerts (14-19 Dec)  = 4 724+5 793+4 531+5 533+5 361+5 172 = **31 114** => 5 185.67 / day  (w51 4 921.33)
    S validated           =   473+  556+  492+  459+  542+  447 = ** 2 969** =>   494.83 / day  (w51   504.50)
    S investigated        =   358+  434+  478+  379+  436+  356 = ** 2 441** =>   406.83 / day  (w51   448.67)
    S uninvestigated      = 2 969 - 2 441 = **528 suspect-days** ; unverified stock = **0** (w51: 88)
    validated-suspect rate among alerts = 2 969 / 31 114 = **9.542%**   (w51 10.252%)
    investigation completion = 2 441 / 2 969 = **82.22%**              (w51 88.93% ; w50/w48/w47 100.00%)
    S transferred = 242+284+277+261+299+252 = **1 615** => 1 615 / 2 969 = **54.40%**  (w51 53.65%)

**Sizing the queue against the week's incidence — this is what pins the `+1` bar:**

    confirmation yield per validated suspect = 359 confirmations / 2 969 validated = 0.120916
    uninvestigated validated suspects (flow sum)  : 528 x 0.120916 = 63.84 confirmations
    unverified alerts (flow sum)                  : 0 x ... = 0.00
    => confirmations implicitly pending (flow sum) = **63.84 = 17.78% of the week's 359 confirmations**
       (w51 11.36% ; w50 0.0% ; w48 0.0% ; w47 0.0% ; w46 0.3% ; w45 3.0% ; w44 8.2% ; w43 11.9%)
       -- the HIGHEST reading in the series

    standing-stock reading at the week end : 91 uninvestigated on 19 Dec x 0.120916 = 11.00 = **3.06%**
    Little's law on the investigation step :
        mean uninvestigated stock 528 / 6 = 88.000 ; throughput 406.833 investigations / day
        => 88.000 / 406.833 = 0.216305 d
        plus unverified alerts: zero stock on all six days => 0.000 d
        => **investigation-queue leg = 0.2163 d -> take 0.22 d**  (w51: 0.13 d ; w50: 0.00 d)

As last round, the flow-sum reading (17.8%) and the standing-stock reading (3.1%) bracket the truth; the
**time-domain** reading (0.22 d) is the one that enters the model because the delay CDF is built in days, and the
17.8% figure is reported for comparability with the prior rounds' series and is what pushes the SLOW corner in
§4.4. Corroboration from INSP's own text on 17 and 18 December: **"the weak notification and validation of alerts
and resistance around the investigation of deaths remained challenges, notably in Tshopo where bodies were buried
without safe and dignified burial and in Bas-Uele where no health zone reached 50% of the expected alerts."**

*Laboratory throughput — more testing, lower positivity, but the analysis queue regrew* (`npi_summary.json`
line 5181):

| day | North Kivu received / analysed / pending | Ituri received / analysed / pending | other named |
|---|---|---|---|
| **14 Dec** | 260 / **229** / **31** | 245 / **245** / 0 | — |
| **15 Dec** | 274 / **273** / 1 | 203 / **160** / **43** | Haut-Uele 17 |
| **16 Dec** | 384 / **376** / 8 | 228 / **228** / 0 | Haut-Uele 27, **reporting 3 of 13 (23.1%)**; Monga 2 |
| **17 Dec** | 275 / **277** / **3 stated** | 244 / **244** / 0 | Haut-Uele 19; Nord-Ubangi 1 |
| **18 Dec** | 462 / **435** / **27** | 266 / **266** / 0 | Haut-Uele 25, **reporting 3 of 13 (23.1%)**; Nord-Ubangi 3 |
| **19 Dec** | 311 / **292** / **19** | 231 / **231** / 0 | — |

    epicentre (North Kivu + Ituri) samples RECEIVED, six cohort days
      NK 260+274+384+275+462+311 = 1 966 ; Ituri 245+203+228+244+266+231 = 1 417
      => **3 383** => 563.83 / day   (w51: 2 997 => 499.50, **+12.88%**)
    epicentre samples ANALYSED
      NK 229+273+376+277+435+292 = 1 882 ; Ituri 245+160+228+244+266+231 = 1 374
      => **3 256** => 542.67 / day   (w51: 2 948 => 491.33, **+10.45%**)
    named not-analysed stock (stated pending)
      14 Dec 31 ; 15 Dec 44 ; 16 Dec 8 ; 17 Dec 3 ; 18 Dec 27 ; 19 Dec 19  => S = **132** over six days
      (w51 analogue: 49 ; w50: 200)
      against mean epicentre throughput 542.67 / day => 132 / 542.67 = **0.2432 days of throughput**
      (w51: 0.0997 d ; w50: 0.376 d)   peak single-day stock 44 / 542.67 = 0.081 d

    epicentre positivity on the analysed denominator
      w52 : 354 epicentre confirmations / 3 256 analysed = **10.87%**
      w51 : 359 / 2 948                                  = **12.18%**
      => volume +10.45% at positivity -1.31 points, with fewer confirmations

**Reading.** A clearly **widening** testing net against falling incidence for a third consecutive week — the most
favourable case-side ascertainment signal of the round. **Against it:** the named analysis queue regrew from 49 to
**132 sample-days** (driven by North Kivu on 14, 18 and 19 December and by Ituri's single 43-sample day on
15 December), and Haut-Uele reported only **3 of 13 (23.1%)** of its laboratory/health-zone returns on two of the
days it reported at all.

*Contact follow-up — a clear deterioration, with a named cause and a named recovery* (`npi_summary.json`
line 2685):

| day | seen / to follow | rate |
|---|---|---|
| **14 Dec** | 21 460 / 28 842 | **74.4%** |
| **15 Dec** | 23 713 / 31 873 | **74.4%** |
| **16 Dec** | 23 009 / 30 910 | **74.4%** |
| **17 Dec** | 18 410 / 25 055 | **73.5%** (no province reaching the 95% threshold) |
| **18 Dec** | 20 669 / 26 575 | **77.8%** |
| **19 Dec** | 20 494 / 25 986 | **78.9%** |

    S seen 127 755 / S to follow 169 241 = **75.49%**   (w51 81.90%)  => **-6.4 points**
    mean workload 169 241 / 6 = **28 206.8 / day**      (w51 30 959.2) => **-8.9%**

*Named security, labour and acceptance disruptions inside the cohort week* (`npi_summary.json` line 23561;
corroborated at line 18766): **strikes of the providers engaged in the response, linked to delays and arrears in
the payment of bonuses (more than three months in several North Kivu health zones), paralysed some field
activities and affected contact follow-up on 15 December**; on **16 December** the IPC and safe-and-dignified-burial
activities of the Beni health zone were **paralysed by demonstrators demanding payment**, and **seven points of
control of the Beni, Oicha and Mabalako health zones had been on strike since 14 December**; on **17 December the
strike of the response providers was lifted in the evening** after a working session with the provincial
coordinator; on **18 December** INSP records that **"the lifting of the strike of the response providers in North
Kivu was followed by an improvement of contact follow-up in the province"**; on **19 December the seven points of
control remained on strike**. Also inside the week: **one body not secured at Kalunguta on 14 December following
the refusal of the body bag**; **Tshopo's risk-communication teams affected by strike and payment delays**; and
Tshopo's **17 December burial of a body whose removal was authorised only after 13 days**.

This is the first cohort week in this series with an explicit **disruption-and-resolution pair**. The measured
contact-follow-up series (74.4, 74.4, 74.4, 73.5 → 77.8, 78.9) matches the narrative day for day. Its consequence
for this forecast is specific: part of the week's shortfall is a **transient backlog with a known end date**,
which argues for a *faster* `+1` catch-up than the raw queue sizes suggest, while the still-striking points of
control argue for a slower tail. Both corners are therefore widened (§4.4).

*Detection mix — deceased persons a larger share of confirmations again*: nationally, **129 of the week's 359
confirmations (35.93%) were community deaths found by post-mortem swab**, against 32.70% in week 51. The
community-death share **of confirmed deaths** was 129/208 = **0.620** (w51 0.565; w50 0.632).

*Post-mortem ascertainment — both epicentre provinces improve sharply*
(`npi_summary.json` lines 3953 and 18766):

**Ituri** (burial data on all six cohort days):

| day | alerts handled | burials | bodies swabbed | swab failures |
|---|---|---|---|---|
| **14 Dec** | 43 (incl. 7 postponed) | 38 (88%) | **38 of 38** | 3 (7%) |
| **15 Dec** | 82 (incl. 2 carried over) | 66 (80.5%) | **62 of 68** | 9 (11%) |
| **16 Dec** | 80 (incl. 7 carried over) | 64 (80%) | **69 of 73** | 3 (4%) |
| **17 Dec** | 82 (incl. 13 carried over) | 66 (80%) | **68 of 76** | 3 (4%) |
| **18 Dec** | 75 (incl. 13 carried over) | 56 (74.7%) | **63 of 71** | 9 (12%) |
| **19 Dec** | 73 (incl. 10 carried over) | 57 (78%) | **62 of 68** | 9 |

    Ituri swab coverage, same convention as prior rounds (swabbed / alerts handled), six days
        = (38 + 62 + 69 + 68 + 63 + 62) / (43 + 82 + 80 + 82 + 75 + 73) = 362 / 435 = **83.22%**
        (week 51: 286/396 = 72.22% ; week 50: 56.64% ; week 48: 31.16%) => **+11.0 points**
    against burials carried out : 362 / (38+66+64+66+56+57) = 362 / 347 = **104.3%**  (week 51: 102.1%)

**North Kivu** (line 18766; no numeric line for 14 December, no carry-over figure for 18 December):

| day | alerts received | carried over | burials | bodies swabbed | failures / postponed |
|---|---|---|---|---|---|
| **14 Dec** | *narrative only* | — | — | — | one body **not secured** at Kalunguta (body-bag refusal); Beni activities disrupted by the strike |
| **15 Dec** | 63 | 82 | 45 | *not stated* | **99 postponed**; strike affecting activity |
| **16 Dec** | 87 | 101 | 91 | **78** | **no swab failure**; 96 postponed |
| **17 Dec** | 83 | 96 | 57 | **75** | 2 failures; **110 postponed** |
| **18 Dec** | 90 | — | 78 | **78** | **no body left unswabbed** |
| **19 Dec** | 74 | 108 | 77 | **65** | 2 failures; 101 postponed |

    coverage against alerts received, four days with both stated
        = (78 + 75 + 78 + 65) / (87 + 83 + 90 + 74) = 296 / 334 = **88.62%**  (w51 74.19%)
    coverage against burials carried out : 296 / (91+57+78+77) = 296 / 303 = **97.69%**  (w51 85.61%)
    postponement queue (Little's law)
      own week : four stated end-of-day stocks 99 + 96 + 110 + 101 = 406 / 4 = **101.500 / day** (w51 84.500)
        W = stock / burials per day  = 101.500 / 69.600 = 1.4583 d     (burials 45+91+57+78+77 = 348 / 5 d)
        W = stock / arrivals per day = 101.500 / 79.400 = 1.2784 d     (alerts 63+87+83+90+74 = 397 / 5 d)
        mean = **1.3684 d**
      pooled over five weeks (as in prior rounds, to avoid resting on one week)
        postponed S = 934 (w46-w51, 18 days) + 406 (w52, four days) = 1 340 over 22 days = 60.909 / day
        burials   S = 2 078 (30 days)        + 348 (w52, five days) = 2 426 over 35 days = 69.314 / day
        => 60.909 / 69.314 = **0.8787 d**
      chosen : 0.5 x 1.3684 + 0.5 x 0.8787 = 0.6842 + 0.4394 = **1.1236 d -> 1.1235 d**  (w51: 0.9617 d)
      plus a deferred-swab allowance from the explicitly unsecured body (1 on 14 Dec)
           = 1 / 6 days = 0.1667 / day against 69.600 burials/day = **0.0024 d**  (w51 0.0124 d)
      => NK death->swab queue = 1.1235 + 0.0024 = 1.1259 d, plus the 0.37 d of same-day handling used in
         prior rounds => **1.4959 d**   (week 51: 1.3424 d)

**Reading.** *Eventual* post-mortem completeness improved in both epicentre provinces — the first round in which
both moved the same way — while North Kivu's *timeliness* deteriorated again, with a postponement stock of
**96–110 bodies on every stated day** against 76–99 last week. The two effects are separated in §4.1: coverage
drives `π_deaths`, timing drives the CDF. Eventual-coverage settings, using the same 50/50 two-week damping rule
as prior rounds (0.5 × this week's measured + 0.5 × last week's measured):

    Ituri      : 0.5 x 0.8322 + 0.5 x 0.7222 = 0.4161 + 0.3611 = 0.7772  => take **0.78**  (w51: 0.64)
    North Kivu : 0.5 x 0.8862 + 0.5 x 0.7965 = 0.4431 + 0.3983 = 0.8414  => take **0.84**  (w51: 0.84)
    others     : 2 deaths of 208 (0.96% weight). Tshopo buried bodies without safe and dignified burial and
                 reports a scarcity of post-mortem samples, so set **0.50** for the group; the weight is too
                 small to matter (it moves the death-weighted coverage by 0.003)

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (SS2c)
        = 0.317308 x 0.78 + 0.673077 x 0.84 + 0.009615 x 0.50
        = 0.247500 + 0.565385 + 0.004808 = **0.817693 -> 0.818**
        (week 51: 0.770 ; w50: 0.710 ; w48: 0.672 ; w47: 0.699 ; w46: 0.687 ; w45: 0.751)

A rise of **4.8 points**, the third consecutive improvement and by some way the highest reading of the outbreak.
On the damped mapping used in prior rounds (~6 points of coverage per 0.01 notch of `π_deaths`) that is 0.8 of a
notch; it is rounded to one notch because the CFR diagnostic independently requires it (§4.1c).

**WHO's weekly burial-completion figures are now five weeks stale** (week 46: Ituri 679 of 718 requests, 94.6%;
North Kivu 489 of 555, 88.1%). With Ituri's own daily swab coverage now at 83.2% the gap has narrowed from 38 to
22 to **11 points**, the closest agreement yet, but it remains un-updated and is carried in the death interval
width (§6.1 item 4).

### 3.4 Laboratory / isolation leg by Little's law

National column (CSV) and the provincial enumeration (`npi_summary.json` line 7880):

| day | national (CSV) | North Kivu | NK susp share | Ituri | Ituri susp share |
|---|---|---|---|---|---|
| **14 Dec** | **1 104** | 678 (176+502) | 502/678 = 0.740413 | 311 (100+211) | 211/311 = 0.678457 |
| **15 Dec** | **1 135** | 684 (183+501) | 501/684 = 0.732456 | 325 (100+225) | 225/325 = 0.692308 |
| **16 Dec** | **1 135** | 684 (180+504) | 504/684 = 0.736842 | 315 (100+215) | 215/315 = 0.682540 |
| **17 Dec** | **1 143** | 703 (188+515) | 515/703 = 0.732575 | 317 ( 92+225) | 225/317 = 0.709779 |
| **18 Dec** | **1 036** | 623 (split not stated) | — | 335 ( 96+239) | 239/335 = 0.713433 |
| **19 Dec** | **909** | 578 (187+391) | 391/578 = 0.676471 | 279 (195+ 84) | 84/279 = 0.301075 |

    suspect share of the isolation stock - ELEVEN province-day measurements inside the cohort week
      North Kivu (five) : 0.740413+0.732456+0.736842+0.732575+0.676471 = 3.618757
      Ituri      (six)  : 0.678457+0.692308+0.682540+0.709779+0.713433+0.301075 = 3.777592
      own-week share  = (3.618757 + 3.777592) / 11 = 7.396349 / 11 = **0.672395**
      pooled with week 51's twelve (S 8.193198) over 23 province-days
                      = (7.396349 + 8.193198) / 23 = 15.589547 / 23 = **0.677807**
      (excluding the reversed-order Ituri 19 December line gives 7.095274 / 10 = 0.709527 - see SS2e item 4)

    mean national isolation stock, six observed cohort days
      (1 104 + 1 135 + 1 135 + 1 143 + 1 036 + 909) / 6 = 6 462 / 6 = **1 077.000**   (w51 1 064.333, +1.19%)
      cross-check by scaling: epicentre stock 989, 1 009, 999, 1 020, 958, 857 => mean 972.000
        against week 51's epicentre mean 979.500 => -0.766% ; 1 064.333 x 0.99234 = **1 056.18**
      the two methods differ by **2.0%** (1 077.00 vs 1 056.18), against 4.5% last round. The column is used
      (it is the reference series); the sensitivity is below

    mean daily inflow (validated suspects, 14-19 Dec) = 2 969 / 6 = **494.833 / day** (w51 504.833) => -1.9%
    mean daily laboratory throughput, national estimate
      = epicentre 3 256/6 = 542.667 + Haut-Uele mean of its four stated days (17, 27, 19, 25)/4 = 22.000
      = **564.667 / day**   (w51 national 511.333) => **+10.4%**

Four readings bracket the leg:

    own shares   (0.672395) : 1 077.000 x 0.672395 = 724.169 suspects
    pooled shares(0.677807) : 1 077.000 x 0.677807 = 730.000 suspects

    own shares,    validated-suspect denominator : 724.169 / 494.833 = **1.46346 d**
    pooled shares, validated-suspect denominator : 730.000 / 494.833 = **1.47524 d**
    own shares,    laboratory-throughput denom.  : 724.169 / 564.667 = **1.28247 d**
    pooled shares, laboratory-throughput denom.  : 730.000 / 564.667 = **1.29280 d**

    chosen value : 0.7 x mean(validated readings) + 0.3 x mean(laboratory readings)
                 = 0.7 x (1.46346 + 1.47524)/2 + 0.3 x (1.28247 + 1.29280)/2
                 = 0.7 x 1.469350 + 0.3 x 1.287635 = 1.028545 + 0.386291 = 1.414836  => take **1.41 d**

Prior rounds: 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → 1.20 → 1.27 → 1.31 → 1.35 →
1.50 → 1.59 → 1.78 → 1.53 → 1.44 → **1.41**. The leg shortens a further **−0.03 d**, driven entirely by the 10.4%
rise in the laboratory-throughput denominator; on the validated-suspect denominator alone it would have
*lengthened* to 1.47 d. **Sensitivities:** using the epicentre-scaled stock (1 056.18) instead of the column gives
1.388 d, −0.027 d, worth about −0.002 on the case headline; excluding the reversed Ituri 19 December line raises
the own share to 0.709527 and the leg to 1.48 d, +0.07 d, worth about +0.004 on the case headline and +0.003 on
the death headline.

    => combined alert-investigation + laboratory/isolation leg = 1.41 + 0.22 = **1.63 d**   (w51: 1.44 + 0.13)

### 3.5 Right-truncation flags, explicit

- **`anchor_date` is two days short of `current_week_ending` in the CSV, but only one day short in the repo.**
  Six of seven cohort days have a report in the repo; the seventh (Sunday 20 December) has had a reporting
  opportunity by the week end but its report is not in the repo. This is why the two publication conventions are
  blended (§4.1a) and why the Sunday has to be projected for the context counts (§5).
- **No publication day is missing inside the cohort week** — SitReps N°214 through N°219 all exist and all six
  days reconcile exactly with the series on both metrics (§3.2).
- **Pillar coverage inside the cohort week:** the alert cascade covers **six of six** days (seven provinces on all
  six, 100% verification on all six); the provincial laboratory enumeration **six of six** for both epicentre
  provinces, **four of six** for Haut-Uele; contact follow-up **six of six**; the Ituri burial pillar **six of
  six**; the North Kivu burial pillar **five of six** numerically (14 December narrative only) with swab counts on
  **four**; the national isolation column **six of six** with provincial enumeration on all six.
- **INSP's own statement that the series is not final** (`context_summary.json` line 51317, every day 11–19
  December): harmonisation and reconciliation between the data-management pillar and Ituri and Tshopo is under
  way, a validation meeting is pending, and **"the series published for the two provinces may still be revised"**.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent period of the
  symptom-onset curve "explicitly flagged as potentially incomplete".
- **The direct onset→report measurement, unchanged** (`context_summary.json` line 49903): WHO for 15 November 2026
  reports that line-list cases by week of symptom onset show **weeks 44 to 46 still incomplete because of the
  delay between symptom onset and reporting, whose median is five days and whose 90th percentile is 14 days**.
  The reading is now **five weeks stale**.
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of symptom onset at 3 August, of 3 874 = **79.1%**. Roughly one confirmed case
  in five still never acquires an onset date. Now **twenty weeks stale** — and it is the denominator of the
  selection correction in §4.1b, so its staleness is the main uncertainty on the case median.
- **Onset→death median 8 days** with almost half of deaths in the first week of illness (WHO,
  `context_summary.json` line 29428, still the newest such figure).
- **No WHO report covers the cohort week**, for a fourth consecutive round.

### 3.6 Composition of the cohort week

    deaths / cases over the six observed cohort days = 208 / 359 = 0.5794
    incremental CFR on full weeks : 52.64% (22 Nov) -> 52.08% (29 Nov) -> 63.71% (6 Dec) -> 57.31% (13 Dec)
                                    -> **57.94% on the six observed days of w52**
    cumulative CFR : 49.720% (6 Dec) -> 49.970% (13 Dec) -> **50.125% (18 Dec anchor) / 50.180% (19 Dec)**

Community-death share of confirmed deaths, national, 14–19 December:

    community : 26 + 19 + 20 + 14 + 22 + 28 = 129
    total     : 43 + 32 + 31 + 26 + 33 + 43 = 208
    share     : 129 / 208 = **0.620192**     (w51 0.565421 ; w50 0.632 ; w48 0.628)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds, on 359 cases /
208 deaths):

    post-mortem-confirmed (community deaths)         : 129 => 129 / 359 = 0.359331  (w51 0.327027)
    confirmed alive, then died in a treatment centre :  79 =>  79 / 359 = 0.220056  (w51 0.251351)
    confirmed alive and surviving                    : 151 => 151 / 359 = 0.420613  (w51 0.421622)
                                                       (0.359331 + 0.220056 + 0.420613 = 1.000000 ✓)

**3.2 points of weight moved BACK INTO the post-mortem pathway**, which is the slowest. On its own this
*lengthens* the case delay. As in prior rounds the mix collapses to **post-mortem 0.359331 / alive-detected
0.640669** (a case confirmed alive and later dying in a treatment centre is reported at confirmation, i.e. through
the alive-detection pathway).

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative
completeness of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**a) Publication convention — same 0.30 / 0.70 weight, but the "A" leg is redefined and the reason stated.**
The previous rounds defined the conservative leg **A** on `anchor_date`. This round `anchor_date` is 18 December
only because the processed CSV blanked the 19 December confirmed fields after the parser read the *daily new*
cells; the 19 December SitRep itself is in the repo, is published (D+1, 20 December, before the cutoff) and
reconciles to the unit (§2b). Keeping A on 18 December would mechanically raise the headline by an artefact of the
parser rather than by anything about reporting. I therefore define

- **(A′) verification-limited**, cut-offs **19 Dec, 26 Dec, 2 Jan, 9 Jan, 16 Jan** — the last cohort day for which
  a report exists in the repo;
- **(B) week-end**, cut-offs **20 Dec, 27 Dec, 3 Jan, 10 Jan, 17 Jan** — what the specification defines.

This keeps the effective gap at **one day**, exactly as in the last four rounds, so the round-on-round comparison
is like for like. The weight is **0.30 A′ / 0.70 B**, unchanged, for continuity and because the specification
defines horizon 0 strictly on `current_week_ending`. The choice is worth **+0.013 on the case headline and +0.022
on the death headline** relative to pure B, and both pure readings are reported in §4.2/§4.3 so the effect is
visible. **This is a named judgment change and the single biggest discretionary choice of the round.** Had A been
kept on `anchor_date` 18 December, the pure-A reading would have been 0.958 (cases) / 0.812 (deaths) and the
printed blends 0.912 and 0.731 — i.e. +0.007 and +0.013 — so the choice is material but not decisive.

Days available (occurrence day → days to each cut-off):

| occurrence day | A′ h=0 | A′ +1 | A′ +2 | A′ +3 | A′ +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 14 Dec | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 15 Dec | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 16 Dec | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 17 Dec | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 18 Dec | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 19 Dec | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 20 Dec | (−1 ⇒ F = 0) | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

**b) The case delay distribution, rebuilt on this week's measured legs.** Same six-step method as the previous
round, re-run with this week's inputs.

*Step 1 — what WHO measured.* `context_summary.json` line 49903, data as of 15 November 2026: the delay between
symptom onset and reporting in the DHIS2 line list has **median 5 days and 90th percentile 14 days**, computed
only on cases that *have an onset date in the line list*.

*Step 2 — the selection in its denominator.* The newest in-repo reading of onset-date completeness is **3 066 of
3 874 = 79.1%** (3 August). The cases least likely to acquire an onset date are those found post-mortem in the
community; the alive-detected are nearly all dated. This week the mix is **0.640669 alive-detected / 0.359331
post-mortem** (§3.6). Since 0.640669 < 0.791, **at least 0.791 − 0.640669 = 0.150331 of the line list must be
post-mortem cases**, i.e. at least 0.150331/0.359331 = **41.84% of the post-mortem group**. The
*minimum-post-mortem* assumption makes the full-cohort delay longest, so it is adopted as the conservative choice:

    line-list composition : alive       0.640669 / 0.791 = 0.809949
                            post-mortem 0.150331 / 0.791 = 0.190051     (sum 1.000000 ✓)

Note this is a **smaller alive share than last round (0.850788)**, purely because the cohort week had more
community-death confirmations. It makes the implied alive pathway *faster* — the reverse of last round, and the
reason the case median barely moves despite every leg lengthening.

*Step 3 — the post-mortem pathway, built from this week's measured legs.*

    onset -> death : median 8 d, F_death(7) = 0.45 (WHO, SS3.5). Tabulated (carried forward unchanged):
      F_death(d) for d = 0..14 : .000 .010 .035 .085 .160 .255 .355 .450 .505 .580 .645 .700 .748 .788 .822
                   d = 15..21 : .851 .876 .897 .914 .928 .940 .950
                   d = 22..28 : .958 .965 .971 .976 .980 .984 .987
                   d = 29..34 : .989 .991 .993 .994 .995 .996
      (check: median = 7 + (.500-.450)/(.505-.450) = 7.91 ~ 8 d  ✓)
    death -> swab  : 1.3644 d (SS4.1e)
    alert + lab/isolation : 1.63 d (SS3.4)
    => shift of 1.3644 + 1.63 = 2.9944 d , so F_P(d) = F_death(d - 2.9944)

*Step 4 — solve for the alive-detected pathway from WHO's two percentiles.*

    F_P(5)  = F_death(2.0056) = .035 + .0056 x .050 = **.03528**
    F_P(14) = F_death(11.0056) = .700 + .0056 x .048 = **.70027**
    median : 0.809949 x F_A(5) + 0.190051 x 0.03528 = 0.500
             0.190051 x 0.03528 = 0.006705
             => F_A(5) = (0.500 - 0.006705) / 0.809949 = 0.493295 / 0.809949 = **0.6090**
    p90    : 0.809949 x F_A(14) + 0.190051 x 0.70027 = 0.900
             0.190051 x 0.70027 = 0.133087
             => F_A(14) = (0.900 - 0.133087) / 0.809949 = 0.766913 / 0.809949 = **0.9468**

*Step 5 — the national aggregation leg.* WHO's "reporting" is entry into the line list, which precedes appearance
in INSP's national confirmed count. A **1.0-day provincial→national aggregation leg** is applied to the
alive-detected pathway (the post-mortem pathway already ends at the national report by construction). So
`F(d) = 0.640669 · F_A(d − 1) + 0.359331 · F_P(d)`.

`F_A` is built from last round's `F_A` by (i) compressing time by the factor **1.047572** (so that
`F_A,new(5) = F_A,old(5.23786) = .5806 + .23786 × .1194 = .6090` ✓, hitting the median target exactly) and
(ii) adding a tail lift that ramps linearly from 0 at d = 5 to **+0.009437** at d = 14 (so that
`F_A(14) = .937363 + .009437 = .9468` ✓, hitting the p90 target exactly), continuing beyond d = 14 with an
increment decay of ratio 0.80:

    F_A(d) for d = 0..9  : .0080 .0540 .1467 .2808 .4489 .6090 .7233 .7984 .8502 .8858
            d = 10..14   : .9093 .9235 .9333 .9406 .9468
            d = 15..24   : .9518 .9558 .9590 .9615 .9635 .9651 .9664 .9675 .9684 .9691
            d = 25..34   : .9697 .9702 .9706 .9709 .9711 .9713 .9715 .9716 .9717 .9718
    (median of F_A = 4 + (.500-.4489)/(.6090-.4489) = 4 + .0511/.1601 = **4.319 d** ; w51 4.504 d ; w50 4.17 d.
     Increments .0460 .0927 .1341 .1681 .1601 .1143 .0751 .0518 .0356 .0235 .0142 .0098 .0073 .0062 ... -
     rising to the mode at d = 4 then monotone non-increasing ✓)

*Step 6 — far-tail re-taper.* The raw mixture reaches F(34) = .97935. It is re-tapered from d = 16 by the factor
(.969 − .89301)/(.97935 − .89301) = .07599/.08634 = **0.880091** so that **F(34) = .969**, below last round's .972,
on: INSP's explicit daily statement that the Ituri and Tshopo series **may still be revised**; the record
**528 uninvestigated validated-suspect-days (≈17.8% of confirmations implicitly pending)**; the analysis queue
regrowing **49 → 132 sample-days**; **Bas-Uele where no health zone reached 50% of the expected alerts**;
**Tshopo where bodies were buried without safe and dignified burial**; **Haut-Uele's 3-of-13 (23.1%) laboratory
reporting and 23.5% / 29% point-of-entry completeness**; and the seven points of control still on strike on
19 December.

**Case CDF (DRC), median 6.79 d, `π = 0.73`, F(34) = .969:**

    F(0)=.000 F(1)=.005 F(2)=.035 F(3)=.094 F(4)=.184 F(5)=.300 F(6)=.421 F(7)=.521 F(8)=.603 F(9)=.672
    F(10)=.729 F(11)=.764 F(12)=.800 F(13)=.830 F(14)=.854 F(15)=.875 F(16)=.893 F(17)=.906 F(18)=.917
    F(19)=.926 F(20)=.934 F(21)=.940 F(22)=.945 F(23)=.950 F(24)=.954 F(25)=.956 F(26)=.959 F(27)=.961
    F(28)=.963 F(29)=.964 F(30)=.966 F(31)=.967 F(32)=.968 F(33)=.968 F(34)=.969

(Worked examples: `F(5) = .640669 × F_A(4) + .359331 × F_P(5) = .640669 × .4489 + .359331 × .03528 = .287596 +
.012684 = .300280`; `F(10) = .640669 × .8858 + .359331 × .4503 = .567505 + .161806 = .729311`;
`F(16) = .640669 × .9518 + .359331 × .7882 = .609789 + .283224 = .893013`;
`F(24) = .893013 + .880091 × (.961789 − .893013) = .893013 + .060528 = .953541`. Median:
`6 + (.500 − .421)/(.521 − .421) = 6 + .079/.100 = **6.789 d**`.)

**A note on the increment profile.** Unlike last round, the increments are **not** monotone throughout: they rise
.005, .030, .059, .090, .116 to a first mode **.121 at d = 6** (the alive-detected pathway), fall to .035 at
d = 11, rise marginally to **.036 at d = 12**, then fall monotonically. That bump is the second mode of the
post-mortem pathway (onset→death median 8 d plus a 2.99-day ascertainment shift ≈ day 11–12) becoming visible now
that the post-mortem weight is 0.359 rather than 0.327. It is a genuine feature of a two-pathway mixture with a
three-day-shifted second mode, not a tabulation error; the CDF itself is strictly increasing throughout, which is
all the mapping requires.

**Round-on-round:** the median moves **6.745 → 6.789 d**, i.e. essentially flat. Decomposition, by hand:

    (i)  3.2 points of weight moving INTO the slow post-mortem pathway (0.3270 -> 0.3593)   : about +0.32 d
    (ii) the line list becoming LESS alive-heavy (0.8508 -> 0.8099), which forces a FASTER
         implied alive pathway (F_A(5) 0.5806 -> 0.6090, median 4.50 -> 4.32 d)              : about -0.35 d
    (iii) the death->swab leg 1.3187 -> 1.3644 d, at weight 0.359                            : +0.02 d
    (iv) the alert+lab leg 1.57 -> 1.63 d, at weight 0.359 (post-mortem) and 0 (alive)       : +0.02 d
    (v)  the far tail cut .972 -> .969                                                        : ~0 on the median
    net on the median : about +0.01 d (observed +0.044 d, the residual being the tail rebuild)

**c) `π`.** `π_cases = 0.73` (**held**, 15th consecutive round in the 0.72–0.74 band) and `π_deaths = 0.88`
(**raised from 0.87**).

`π_cases` held at 0.73:

- For a *rise*: epicentre sample volume analysed **+10.45%** with positivity **−1.31 points** and fewer
  confirmations — the clearest testing scale-up of the autumn; **100% alert verification on all six days with a
  zero unverified stock** (against 88 unverified last week); **seven provinces transmitting on all six days**;
  Ituri swab coverage **72.2% → 83.2%** and North Kivu **74.2% → 88.6%**; the affected health-zone count falling
  **69 → 66** of 178 with **six of eight provinces notifying no case on 19 December**, Sud-Ubangi at 88 days,
  Bas-Uele at 71 and Nord-Ubangi at 38; the transfer rate up to **54.40%**; zero revision inside the cohort week.
- For a *fall*: the **investigation queue at a series high** — 528 uninvestigated validated-suspect-days, ≈17.8%
  of the week's confirmations implicitly pending, with completion down 88.9% → 82.2%; **contact follow-up down 6.4
  points to 75.5%**, below the national threshold on every day; the analysis queue regrowing **49 → 132
  sample-days**; INSP's own words that **weak notification and validation of alerts remained challenges, notably
  in Tshopo (bodies buried without safe and dignified burial) and in Bas-Uele (no health zone reaching 50% of the
  expected alerts)**; the **strike over more than three months of unpaid bonuses** paralysing field activities
  14–17 December with seven points of control still out on 19 December; and **no WHO report covering the cohort
  week**.
- The judgement: the ascertainment-breadth evidence (testing volume, swab coverage, verification) improved
  materially; the ascertainment-depth evidence (investigation, contact follow-up, small-province notification)
  deteriorated by a comparable amount. They are treated as offsetting and the *timing* consequence is put into the
  CDF (the 0.22-day investigation leg) rather than into `π`. **Held at 0.73.** Sequence: 0.72 → 0.74 → 0.73 →
  0.74 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → 0.73 → 0.73 → 0.73 → **0.73**.

`π_deaths` raised to 0.88:

    up   : Ituri swab coverage **72.2% -> 83.2%** on six of six days (104% against burials completed) and North
           Kivu **74.2% -> 88.6%** (97.7% against burials completed) - the first round in which both epicentre
           provinces improved together; **no body left unswabbed** in North Kivu on 18 December and no swab
           failure on 16 December; death-weighted national post-mortem coverage **0.770 -> 0.818 (+4.8 points)**,
           the highest of the outbreak; seven provinces transmitting on all six days
    down : North Kivu's postponement stock at **96-110 bodies on every stated day** (76-99 last week); the
           **493-death Ituri allocation block, now explicitly flagged every day as pending revision**; Tshopo's
           bodies buried without safe and dignified burial and its 13-day authorisation delay; one body not
           secured at Kalunguta after refusal of the body bag; the strike paralysing safe-and-dignified-burial and
           IPC activity at Beni on 16 December; no WHO burial-completion figure for the cohort week
    net  : a 4.8-point coverage rise is 0.8 of a notch on the established mapping. It is rounded UP to a full
           notch because the CFR diagnostic independently requires it: at pi_deaths 0.87 the implied true CFR
           would be 50.125% x 0.73/0.87 = **42.06%**, just outside the historical band, whereas at 0.88 it is
           50.125% x 0.73/0.88 = 50.125% x 0.829545 = **41.58%**, comfortably inside. The offsetting items concern
           *timing* (handled in the CDF, where the North Kivu death->swab leg lengthens 1.342 -> 1.496 d) rather
           than *eventual completeness*. **Raised one notch to 0.88.**

Implied true CFR = **41.58%** (prior rounds 41.91%, 42.13%, 42.24%, 42.74%, 42.53%, 42.44%, 42.44%, 40.8%, 41.9%,
42.0%, 41.5%, 41.5%, 41.5%, 40.8%, 41.6%, 41.0%, 41.6%, 41.5%, 41.7%). Inside the historical band (40.8–42.0%)
for a second consecutive round, and now near its centre.

**d) Within-week occurrence weights — uniform, with a now ONE-SIDED sensitivity stated.**

    w_d = 1/7 = 0.1428571 for each of the seven days ; S = 7 x 0.1428571 = 1.000000 ✓

*Cases, under the falling week-on-week reading* (daily factor 0.954338^(1/7):
ln 0.954338 = −0.0467374, /7 = −0.0066768, exp = 0.9933454):

    powers (Mon..Sun) 1, .9933454, .9867351, .9801687, .9736460, .9671666, .9607303 ; S = 6.8617921
    normalised w = (.1457258, .1447560, .1437926, .1428357, .1418852, .1409410, .1400030)
    blended F at h=0 per day (0.30 A' + 0.70 B) = (.3847, .2652, .1570, .0763, .0260, .0035, .0000)
    S w F = .0560608+.0383893+.0225754+.0108984+.0036890+.0004933+0 = 0.1321062
    against 0.1303857 uniform => x pi 0.73 => the case headline would FALL by **0.001**

*Deaths, under the falling 14-day reading* (daily factor 0.943134^(1/7): ln 0.943134 = −0.0585469, /7 =
−0.0083638, exp = 0.9916711):

    normalised w = (.1464600, .1452405, .1440309, .1428312, .1416413, .1404615, .1392913)
    blended F at h=0 per day = (.5804, .5233, .4429, .3341, .2202, .1102, .0301)
    S w F = .0850054+.0760044+.0637913+.0477199+.0311894+.0154789+.0041927 = 0.3233820
    against 0.3201714 uniform => x pi 0.88 => the death headline would FALL by **0.003**

**This round the growth readings no longer bracket zero** (§3.1), so uniform weights carry a known, one-sided
bias of about −0.001 (cases) and −0.003 (deaths). The medians are **not** shifted, for continuity with the
fourteen previous rounds of this series, but the lower interval tails are stretched to absorb it (§4.4). This is a
named judgment call; shifting the medians instead would give 0.904 and 0.715.

**e) Death CDF.** For deaths the occurrence event (the death) *is* the ascertainment trigger for ~62% of them,
and near-simultaneous for the treatment-centre fraction:

    death -> swab = 1.3644 d, a death-weighted provincial blend (Ituri 0.317308, NK 0.673077, others 0.009615).
    Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% => 1.4 d ; ~84% => 1.0 d, so slope =
    (1.0 - 1.4)/(0.84 - 0.549) = **-1.374570 d per unit coverage**.
      Ituri      , coverage 0.78 : 1.4 - 1.374570 x (0.78 - 0.549) = 1.4 - 0.317526 = **1.082474 d** (w51 1.2749)
      North Kivu                 : pooled burial queue 1.1235 + deferred-swab allowance 0.0024
                                   + the same 0.37 d of same-day handling => **1.495900 d**          (w51 1.3424)
      others     , coverage 0.50 : 1.4 - 1.374570 x (0.50 - 0.549) = 1.4 + 0.067354 = **1.467354 d**
      blend : 0.317308 x 1.082474 + 0.673077 x 1.495900 + 0.009615 x 1.467354
            = 0.343477 + 1.006856 + 0.014108 = 1.364441  => take **1.3644 d**   [week 51: 1.3187 d]

    core mean = 0.620192 x (1.3644 swab + 1.63 alert+lab + 1.0 provincial aggregation) + 0.379808 x 1.80
              = 0.620192 x 3.9944 + 0.379808 x 1.80 = 2.477295 + 0.683654 = **3.160949 d**  (week 51: 2.980995)
    median = core mean + the +1.20 d offset used in the last sixteen rounds = **4.360949 d**  (w51 4.180995)

The dilation against last round is 4.360949/4.180995 = **1.043041**, i.e. +4.3% — well above the resolution of the
tabulated CDF (last round's change was 0.08% and the table was carried forward unchanged). The death CDF is
therefore **re-dilated**: `F_new(d) = F_old(0.9705 d)`, the factor 0.9705 chosen so that the tabulated curve's
linearly-interpolated median hits the target:

    F_new(4) = F_old(3.882)  = .378 + .882 x (.475-.378) = .378 + .097020 = .475020
    F_new(5) = F_old(4.8525) = .488 + .8525 x (.554-.488) = .488 + .056265 = .544265
    median   = 4 + (.500 - .475020)/(.544265 - .475020) = 4 + .024980/.069245 = 4 + .3608 = **4.361 d**  ✓

The tail from d = 21 is then re-tapered by the factor (.940 − .8997)/(.9420 − .8997) = .0403/.0423 =
**0.952719** so that **F(34) falls from .943 to .940**, on: INSP's explicit daily statement that the Ituri and
Tshopo series **may still be revised** with 493 Ituri deaths unattributed (the first *current* reading of that
block in five weeks); the North Kivu postponement stock at 96–110 every stated day; Tshopo's bodies buried without
safe and dignified burial and its 13-day authorisation delay; and the strike's paralysis of burial activity at
Beni on 16 December.

**Death CDF (DRC), median 4.36 d, `π = 0.88`, F(34) = .940:**

    F(0)=.043 F(1)=.139 F(2)=.255 F(3)=.368 F(4)=.475 F(5)=.544 F(6)=.596 F(7)=.642 F(8)=.681 F(9)=.714
    F(10)=.743 F(11)=.768 F(12)=.790 F(13)=.808 F(14)=.824 F(15)=.839 F(16)=.852 F(17)=.864 F(18)=.875
    F(19)=.884 F(20)=.892 F(21)=.900 F(22)=.906 F(23)=.910 F(24)=.914 F(25)=.918 F(26)=.922 F(27)=.925
    F(28)=.928 F(29)=.931 F(30)=.933 F(31)=.934 F(32)=.936 F(33)=.938 F(34)=.940

(Worked examples of the re-taper: `F(22) = .8997 + .952719 × (.905755 − .899664) = .8997 + .005803 = .905503 →
.906`; `F(28) = .8997 + .952719 × .029858 = .8997 + .028446 = .928146 → .928`;
`F(34) = .8997 + .952719 × .042330 = .8997 + .040330 = .940030 → .940` ✓. Mode at d = 2, peak increment .116;
increments after the mode .113, .107, .069, .052, .046, .039, .033, .029, .025, .022, .018, .016, .015, .013,
.012, .011, .009, .008, .008, .006, .004, .004, .004, .004, .003, .003, .003, .002, .002, .002, .002, .002 —
monotone non-increasing up to 3-dp rounding ✓, giving F(34) = **.940** against **.969** for cases.)

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7, convention blend 0.30 A′ + 0.70 B:

    (A') h=0 (d = 5,4,3,2,1,0,-) : .300+.184+.094+.035+.005+.000+.000 = 0.618 => 0.0882857
         +1  (d = 12..6)         : .800+.764+.729+.672+.603+.521+.421 = 4.510 => 0.6442857
         +2  (d = 19..13)        : .926+.917+.906+.893+.875+.854+.830 = 6.201 => 0.8858571
         +3  (d = 26..20)        : .959+.956+.954+.950+.945+.940+.934 = 6.638 => 0.9482857
         +4  (d = 33..27)        : .968+.968+.967+.966+.964+.963+.961 = 6.757 => 0.9652857
    (B)  h=0 (d = 6..0)          : .421+.300+.184+.094+.035+.005+.000 = 1.039 => 0.1484286
         +1  (d = 13..7)         : .830+.800+.764+.729+.672+.603+.521 = 4.919 => 0.7027143
         +2  (d = 20..14)        : .934+.926+.917+.906+.893+.875+.854 = 6.305 => 0.9007143
         +3  (d = 27..21)        : .961+.959+.956+.954+.950+.945+.940 = 6.665 => 0.9521429
         +4  (d = 34..28)        : .969+.968+.968+.967+.966+.964+.963 = 6.765 => 0.9664286

    blend 0.30 A' + 0.70 B
      h=0 : 0.30 x .0882857 + 0.70 x .1484286 = .0264857 + .1039000 = **0.1303857**
      +1  : 0.30 x .6442857 + 0.70 x .7027143 = .1932857 + .4919000 = **0.6851857**
      +2  : 0.30 x .8858571 + 0.70 x .9007143 = .2657571 + .6305000 = **0.8962571**
      +3  : 0.30 x .9482857 + 0.70 x .9521429 = .2844857 + .6665000 = **0.9509857**
      +4  : 0.30 x .9652857 + 0.70 x .9664286 = .2895857 + .6765000 = **0.9660857**

Multiply by `π = 0.73` to get cumulative completeness of the cohort:

    h=0 : 0.1303857 x .73 = 0.0951816  => unreported = 1 - 0.0951816 = **0.905**
    +1  : 0.6851857 x .73 = 0.5001856
    +2  : 0.8962571 x .73 = 0.6542677
    +3  : 0.9509857 x .73 = 0.6942196
    +4  : 0.9660857 x .73 = 0.7052426

    still : +1 1 - 0.5001856 = 0.4998144 -> **0.500**   +2 1 - 0.6542677 = 0.3457323 -> **0.346**
            +3 1 - 0.6942196 = 0.3057804 -> **0.306**   +4 1 - 0.7052426 = 0.2947574 -> **0.295**
    late  : +1 0.9048184 - 0.4998144 = **0.405**   +2 0.4998144 - 0.3457323 = **0.154**
            +3 0.3457323 - 0.3057804 = **0.040**   +4 0.3057804 - 0.2947574 = **0.011**
    S late = 0.405 + 0.154 + 0.040 + 0.011 = **0.610** ; 0.905 - 0.610 = **0.295** = still_+4 ✓

Of the 0.295: `1 − π = 0.270` is the permanent component and ≈**0.025** is still in the pipeline beyond four weeks
(week 51: 0.023).

**Round-on-round, like for like.** Pure week-end (B) readings: last round **0.893**, this round
`1 − 0.1484286 × 0.73` = **0.892** ⇒ **−0.001**. Pure verification-limited (A′): **0.936** (last round's pure A
0.937). The printed blend is **0.905** (last round 0.906). The headline barely moves because the slower pathway mix
and legs are almost exactly cancelled by the faster implied alive pathway; the visible changes are at `+1`
(`late_+1` 0.411 → 0.405) and in the **width of the speed intervals** (§4.4).

### 4.3 Worked arithmetic — DRC deaths

    (A') h=0 (d = 5,4,3,2,1,0,-) : .544+.475+.368+.255+.139+.043+.000 = 1.824 => 0.2605714
         +1  (d = 12..6)         : .790+.768+.743+.714+.681+.642+.596 = 4.934 => 0.7048571
         +2  (d = 19..13)        : .884+.875+.864+.852+.839+.824+.808 = 5.946 => 0.8494286
         +3  (d = 26..20)        : .922+.918+.914+.910+.906+.900+.892 = 6.362 => 0.9088571
         +4  (d = 33..27)        : .938+.936+.934+.933+.931+.928+.925 = 6.525 => 0.9321429
    (B)  h=0 (d = 6..0)          : .596+.544+.475+.368+.255+.139+.043 = 2.420 => 0.3457143
         +1  (d = 13..7)         : .808+.790+.768+.743+.714+.681+.642 = 5.146 => 0.7351429
         +2  (d = 20..14)        : .892+.884+.875+.864+.852+.839+.824 = 6.030 => 0.8614286
         +3  (d = 27..21)        : .925+.922+.918+.914+.910+.906+.900 = 6.395 => 0.9135714
         +4  (d = 34..28)        : .940+.938+.936+.934+.933+.931+.928 = 6.540 => 0.9342857

    blend 0.30 A' + 0.70 B
      h=0 : .0781714 + .2420000 = **0.3201714**      +1 : .2114571 + .5146000 = **0.7260571**
      +2  : .2548286 + .6030000 = **0.8578286**      +3 : .2726571 + .6395000 = **0.9121571**
      +4  : .2796429 + .6540000 = **0.9336429**

Multiply by `π = 0.88`:

    h=0 : 0.3201714 x .88 = 0.2817508  => unreported = 1 - 0.2817508 = **0.718**
    +1  : 0.7260571 x .88 = 0.6389302
    +2  : 0.8578286 x .88 = 0.7548892
    +3  : 0.9121571 x .88 = 0.8026982
    +4  : 0.9336429 x .88 = 0.8216058

    still : +1 1 - 0.6389302 = 0.3610698 -> **0.361**   +2 1 - 0.7548892 = 0.2451108 -> **0.245**
            +3 1 - 0.8026982 = 0.1973018 -> **0.197**   +4 1 - 0.8216058 = 0.1783942 -> **0.178**
    late  : +1 0.7182492 - 0.3610698 = **0.357**   +2 0.3610698 - 0.2451108 = **0.116**
            +3 0.2451108 - 0.1973018 = **0.048**   +4 0.1973018 - 0.1783942 = **0.019**
    S late = 0.357 + 0.116 + 0.048 + 0.019 = **0.540** ; 0.718 - 0.540 = **0.178** = still_+4 ✓

Of the 0.178: 0.120 permanent (`1 − π`) + ≈**0.058** slow pipeline (week 51: 0.055). Like-for-like: pure week-end
gives `1 − 0.3457143 × 0.88` = **0.696** against last round's 0.693 ⇒ **+0.003**; pure verification-limited gives
**0.771** (last round's pure A 0.768); the printed blend is **0.718** (last round 0.715). The small rise is the
longer legs (alert+lab 1.57 → 1.63; NK death→swab 1.342 → 1.496) and the higher community-death share
(0.565 → 0.620) outweighing the `π_deaths` raise: at `π_deaths` = 0.87 the blend would have been 0.721.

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

    cases  : U = 0.9048184
             c = (0.447607, 0.170290, 0.044155, 0.012183) , S = 0.674235 , residual share s4 = 0.325765
             check 0.9048184 x (.447607,.170290,.044155,.012183,.325765) = (0.405,0.154,0.040,0.011,0.295) ✓
             cumulative residual shares s = (0.552393, 0.382103, 0.337948, 0.325765)
    deaths : U = 0.7182492
             c = (0.497290, 0.161446, 0.066564, 0.026324) , S = 0.751624 , residual share s4 = 0.248376
             check 0.7182492 x (.497290,.161446,.066564,.026324,.248376) = (0.357,0.116,0.048,0.019,0.178) ✓
             cumulative residual shares s = (0.502710, 0.341264, 0.274700, 0.248376)

**Fast / slow speed scenarios** (5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.570, 0.180, 0.034, 0.010) , s = (0.430, 0.250, 0.216, 0.206)
           SLOW : c = (0.285, 0.158, 0.072, 0.026) , s = (0.715, 0.557, 0.485, 0.459)
    deaths FAST : c = (0.625, 0.145, 0.046, 0.017) , s = (0.375, 0.230, 0.184, 0.167)
           SLOW : c = (0.355, 0.162, 0.092, 0.042) , s = (0.645, 0.483, 0.391, 0.349)

**Both case corners are pushed out this round** (last round FAST `c1` 0.565 and the bar marginal 0.600; SLOW 0.295
and 0.285 — now 0.570 / 0.605 and 0.285 / 0.275). The reasons are explicit and, unusually, pull in opposite
directions within the same week:

- The **FAST** corner gains a concrete, dated support it has never had: INSP records the North Kivu response
  providers' strike **lifted on the evening of 17 December**, and on 18 December that the lifting **"was followed
  by an improvement of contact follow-up in the province"** — the measured rate moves 73.5% → 77.8% → 78.9% over
  the next two days. A disruption with a known end date produces a backlog that is worked off quickly, which is
  exactly a large `c1`. It is reinforced by the **100% verification with a zero unverified stock on all six
  days**, the epicentre analysing **+10.45% more samples at 1.31 points lower positivity**, and Ituri analysing
  every sample it received on five of six days.
- The **SLOW** corner gains equally concrete support: the **528 uninvestigated validated-suspect-days** (≈17.8% of
  the week's confirmations implicitly pending, the highest in the series) with completion at 82.2%; the analysis
  queue regrowing **49 → 132 sample-days**; **seven points of control still on strike on 19 December** after six
  days; INSP's own words on weak notification and validation in **Tshopo** and **Bas-Uele**; Haut-Uele's
  **3-of-13 (23.1%)** laboratory reporting and **23.5% / 29%** point-of-entry completeness; the **+1 / +1
  retrospective addition on 13 December** showing late additions do happen; and the fact that **no WHO report
  covers the cohort week** for a fourth round.

The death corners are essentially unchanged in width, with the slow side very slightly extended: it rests on the
**96–110-body North Kivu postponement stock present on every stated day**, the **493-death Ituri allocation block
now explicitly flagged on every cohort day as pending a validation meeting with the series "may still be
revised"**, Tshopo's bodies buried without safe and dignified burial and its 13-day authorisation delay, and the
strike's paralysis of burial activity at Beni. The FAST corner is supported by Ituri's 83.2% and North Kivu's
88.6% coverage, by "no body left unswabbed" on 18 December and no swab failure on 16 December.

Bar-specific marginals, widened a little beyond the pure speed factor:
case `c1` [0.275, 0.605], `c2` [0.138, 0.228], `c3` [0.027, 0.090], `c4` [0.007, 0.026];
case `s1`…`s4` [0.395, 0.725], [0.212, 0.590], [0.178, 0.520], [0.168, 0.495];
death `c1` [0.340, 0.660], `c2` [0.130, 0.206], `c3` [0.038, 0.104], `c4` [0.013, 0.047];
death `s1`…`s4` [0.352, 0.670], [0.218, 0.518], [0.176, 0.435], [0.160, 0.396].

**Level ranges.** The corners are derived by re-dilating each CDF to a faster and a slower median and recomputing
the blended `C0 = Σ w F` by hand:

    cases : median 6.789 +/- ~1.45 d
      at 5.34 d (dilate 0.786567, i.e. F_new(d) = F_old(1.271346 d))
          F_fast(0..6) = (.000000, .013140, .067019, .167263, .310331, .456673, .572502)
          blended day values (.537753, .412770, .267411, .137190, .050855, .009198, 0)
          S = 1.415177 => C0 = 0.2021681
      at 8.24 d (dilate 1.213728, i.e. F_new(d) = F_old(0.823908 d))
          F_slow(0..6) = (.000000, .004120, .024434, .062832, .120607, .197867, .293440)
          blended day values (.264768, .174689, .103275, .051312, .018340, .002884, 0)
          S = 0.615268 => C0 = 0.0878954
      pi in [0.66, 0.80]
      fast/complete corner : 1 - 0.80 x 0.2021681 = **0.8383** ; slow corner : 1 - 0.66 x 0.0878954 = **0.9420**
      widened to **[0.830, 0.956]** to carry the joint tails, the 0.044-wide spread between the two publication
      conventions (pure A' 0.936, pure B 0.892), the now ONE-SIDED declining-incidence weighting sensitivity
      (-0.001), the isolation-column and Ituri-19-December sensitivities of SS3.4 (-0.002 / +0.004), the loss of
      any external WHO cross-check for a fourth round, the fact that the whole delay-shape rebuild rests on a
      single WHO reading now five weeks old, and the 20-week-stale onset-completeness denominator

    deaths : median 4.36 +/- ~1.3 d
      at 3.06 d (dilate 0.701835) : F_fast(0..6) = (.043000, .188281, .351013, .493941, .580366, .646843,
                                    .699117) ; blended day values (.683435, .626900, .554438, .451063, .302193,
                                    .144697, .030100) , S = 2.792826 => C0 = 0.3989751
      at 5.66 d (dilate 1.298165) : F_slow(0..6) = (.043000, .116951, .201714, .290138, .376696, .459120,
                                    .517912) ; blended day values (.500274, .434393, .350728, .263611, .176285,
                                    .094766, .030100) , S = 1.850157 => C0 = 0.2643081
      pi in [0.80, 0.95]
      corners : 1 - 0.95 x 0.3989751 = **0.6210** and 1 - 0.80 x 0.2643081 = **0.7886**
      widened to **[0.605, 0.805]** for the 493-death allocation block now explicitly flagged as pending revision
      on every cohort day, the remaining 11-point gap between Ituri's daily swab coverage (83.2%) and WHO's last
      weekly completion figure for the same province (94.6%, week 46, now five weeks stale), the convention spread
      (pure A' 0.771, pure B 0.696), the North Kivu postponement stock at 96-110, the one-sided weighting
      sensitivity (-0.003), and the 12% disagreement between the two routes to N_deaths in SS5

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors the log-spreads are
combined in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)` this is done directly
on the log-ratios:

    L(U_cases)  : down ln(0.905/0.830) = ln(1.0903614) = 0.0865092 ; up ln(0.956/0.905) = ln(1.0563536) = 0.0548231
    L(U_deaths) : down ln(0.718/0.605) = ln(1.1867769) = 0.1712412 ; up ln(0.805/0.718) = ln(1.1211699) = 0.1143728

    lo90 = median x exp(-sqrt(L_U,down^2 + L_x,down^2))   hi90 = median x exp(+sqrt(L_U,up^2 + L_x,up^2))

Worked example, **case `late_+1`**: median 0.405.

    L_c,down = ln(0.447607/0.275) = ln(1.627662) = 0.4871446
    L_c,up   = ln(0.605/0.447607) = ln(1.351631) = 0.3013120
    L_down   = sqrt(0.0865092^2 + 0.4871446^2) = sqrt(0.0074838 + 0.2373098) = sqrt(0.2447936) = 0.4947662
    L_up     = sqrt(0.0548231^2 + 0.3013120^2) = sqrt(0.0030056 + 0.0907888) = sqrt(0.0937944) = 0.3062750
    lo90 = 0.405 x e^(-0.4947662) = 0.405 x 0.609713 = **0.247**
    hi90 = 0.405 x e^(+0.3062750) = 0.405 x 1.358356 = **0.550**

Worked example, **death `still_+4`**: median 0.178.

    L_s,down = ln(0.248376/0.160) = ln(1.552350) = 0.4397699 ; L_s,up = ln(0.396/0.248376) = ln(1.594359) = 0.4664717
    L_down   = sqrt(0.1712412^2 + 0.4397699^2) = sqrt(0.0293236 + 0.1933976) = sqrt(0.2227212) = 0.4719334
    L_up     = sqrt(0.1143728^2 + 0.4664717^2) = sqrt(0.0130811 + 0.2175958) = sqrt(0.2306769) = 0.4802884
    lo90 = 0.178 x e^(-0.4719334) = 0.178 x 0.623795 = **0.111**
    hi90 = 0.178 x e^(+0.4802884) = 0.178 x 1.616541 = **0.288**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.830 | 0.905 | 0.956 |
| cases | late +1 / +2 / +3 / +4 | 0.247 / 0.123 / 0.024 / 0.006 | 0.405 / 0.154 / 0.040 / 0.011 | 0.550 / 0.207 / 0.082 / 0.024 |
| cases | still +1 / +2 / +3 / +4 | 0.354 / 0.191 / 0.160 / 0.151 | 0.500 / 0.346 / 0.306 / 0.295 | 0.660 / 0.536 / 0.472 / 0.450 |
| deaths | unreported_this_week | 0.605 | 0.718 | 0.805 |
| deaths | late +1 / +2 / +3 / +4 | 0.235 / 0.088 / 0.027 / 0.009 | 0.357 / 0.116 / 0.048 / 0.019 | 0.484 / 0.152 / 0.076 / 0.034 |
| deaths | still +1 / +2 / +3 / +4 | 0.243 / 0.152 / 0.122 / 0.111 | 0.361 / 0.245 / 0.197 / 0.178 | 0.492 / 0.378 / 0.316 / 0.288 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on
the standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median - w_X x (median - lo90)      hi_X = median + w_X x (hi90 - median)

e.g. case `unreported_this_week`: median − lo90 = 0.075, hi90 − median = 0.051, so
lo50 = 0.905 − 0.4100 × 0.075 = 0.874 and hi50 = 0.905 + 0.4100 × 0.051 = 0.926; every other CSV cell is the same
two multiplications, rounded half-up to three decimals. Quantiles do not add, so the identities hold exactly only
on the underlying paths and approximately for the medians (they hold exactly for the medians here by construction,
§4.2/§4.3); the non-increasing-in-k and `≤ unreported_this_week` conditions were checked cell by cell across all 19
quantile levels (§7). Because each column is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k
(and likewise on the high side), monotonicity at the two endpoints implies it at every intermediate level.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.718) than for cases (0.905) because for ~62% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.63-day alert/laboratory leg + a 1-day
aggregation leg) and for the other ~38% the death occurs inside a treatment centre and is known essentially at
once, whereas a case's occurrence date is symptom onset, ~6.8 days before it reaches the national count. But
*relative to what is still missing*, death attribution drags longer: once the permanent floor is removed,
**0.058 of the 0.178 death residual (33%)** is live pipeline against **0.025 of the 0.295 case residual (8%)**, and
the death CDF reaches only 0.940 at 34 days against 0.969 for cases. The forcing evidence this round is the
**493-death Ituri allocation block, now explicitly flagged on every day 11–19 December as pending a validation
meeting with the published series "may still be revised"**, North Kivu's 96–110-body postponement stock, Tshopo's
bodies buried without safe and dignified burial, and the strike's paralysis of burial activity at Beni.

---

## 5. Implied late counts (context only — NOT a count forecast)

Sunday 20 December is unobserved, so the week's report is projected from the realised Sunday-to-Mon–Fri-mean ratios
of the last three complete weeks (all computed from the CSV). **The window now includes Sunday 13 December, which
the previous round projected well** (see §6.0):

    Sunday / Mon-Fri mean, cases  : 29 Nov 48/73.6 = 0.652 ; 6 Dec 82/60.4 = 1.358 ; 13 Dec 68/63.6 = 1.069
                                    mean = **1.026**   (last round's three-week mean was 0.998)
    Sunday / Mon-Fri mean, deaths : 29 Nov 26/38.6 = 0.674 ; 6 Dec 52/41.4 = 1.256 ; 13 Dec 37/38.2 = 0.969
                                    mean = **0.966**   (last round's was 0.844)
    week 52 Mon-Fri means : cases 288/5 = 57.6 ; deaths 165/5 = 33.0
    => Sunday 20 Dec ~ 1.026 x 57.6 = 59.1 ~ **59 cases** and 0.966 x 33.0 = 31.9 ~ **32 deaths**
    => week ending 20 Dec ~ **418 confirmed cases** and **240 confirmed deaths**

**Cases.** Weekly absolute delay PMF `q = (0.0952, 0.4050, 0.1541, 0.0400, 0.0110, ≈0.0247 beyond)`;
`Σ q = 0.730 = π` ✓. Deconvolution `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series:

    g = 0.954338 (INSP week on week): g^-k = 1, 1.047847, 1.097983, 1.150518, 1.205570, 1.263249
        S q_k g^-k = .09520 + .42438 + .16922 + .04602 + .01326 + .03120 = 0.77928 => N ~ 418/0.77928 = 536
    g = 0.988730 (21-day equivalent) : S q_k g^-k = 0.74148                        => N ~ 418/0.74148 = 564
    geometric-mean g = sqrt(0.954338 x 0.988730) = 0.971382 : S = 0.76000          => N ~ 418/0.76000 = 550

    => central **N_cases(14 - 20 Dec) ~ 550**, plausible range **535-565**.

| DRC cases | fraction | ≈ count (N ≈ 550) |
|---|---|---|
| in this week's report | 0.095 | ~52 |
| late at +1 (w/e 27 Dec) | 0.405 | ~223 |
| late at +2 (w/e 3 Jan) | 0.154 | ~85 |
| late at +3 (w/e 10 Jan) | 0.040 | ~22 |
| late at +4 (w/e 17 Jan) | 0.011 | ~6 |
| **still missing after +4** | **0.295** | **~162** (~149 permanent + ~13 pipeline) |

Sum check: 52 + 223 + 85 + 22 + 6 + 162 = 550 ✓. The week's *report* carries ~418 confirmations while only ~52 of
them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is the
whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.2818, 0.3572, 0.1160, 0.0478, 0.0189, ≈0.0583 beyond)`; `Σ q = 0.880 = π` ✓.
`Report_t = 240`.

    g = 0.956175 (week on week)     : S q_k g^-k = 0.93248  => N ~ 240/0.93248 = 257
    g = 1.028916 (21-day equivalent): S q_k g^-k = 0.84984  => N ~ 240/0.84984 = 282
    geometric-mean g = 0.991877     : S = 0.88907           => N ~ 240/0.88907 = 270
    Cross-check via the ascertainment-corrected CFR: 41.58% applied to a cohort roughly one week earlier
    (week 51 re-solved with this round's q and g_geo for cases: 438/0.76000 ~ 576) gives 0.4158 x 576 ~ **240**.
    The two routes DISAGREE by 12% this round (270 vs 240), against perfect agreement last round. Take
    **N_deaths ~ 255 (range 235-285)** and carry the disagreement in the death interval width (SS4.4).

Then on-time ~72; late +1 ~91, +2 ~30, +3 ~12, +4 ~5 (~138 late in total); still missing after +4 ~45
(~31 permanent + ~15 pipeline). Sum check: 72 + 91 + 30 + 12 + 5 + 45 = 255 ✓. The fractions in the CSV do **not**
depend on this column.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-12-15, cohort week 51) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "**335 uninvestigated validated-suspect-days and 88 unverified alerts**; ≈11.4% of the week's confirmations implicitly pending, a level last seen in week 43; a new **+0.13-day investigation-queue leg**" | the queue got **worse, not better**: **528** uninvestigated validated-suspect-days over six days, completion **88.93% → 82.22%**, ≈**17.78%** implicitly pending — the **highest reading in the whole series**. But the *verification* side fully recovered: **zero** unverified alerts on all six days against 88 | the investigation leg nearly doubles, **0.13 → 0.22 d**; the case SLOW corner is pushed out again (`c1` 0.295 → 0.285, bar marginal 0.285 → 0.275). The prior's diagnosis — that the zero-queue run had genuinely ended — is **confirmed and extended** |
| "The laboratory analysis queue **largely cleared**, 200 → 49 sample-days (−75.5%), 0.376 → 0.100 days of throughput" | **partially reversed**: the named not-analysed stock regrew to **132 sample-days** (0.243 days of throughput), driven by North Kivu on 14, 18 and 19 December and Ituri's single 43-sample day on 15 December. But throughput itself rose **+10.45%** and positivity fell **1.31 points** | the lab/isolation leg still shortens (1.44 → **1.41 d**) because the throughput denominator rose 10.4%; the queue regrowth feeds the far-tail cut (.972 → .969) rather than the median. Net alert+lab leg **1.57 → 1.63 d** |
| "`π_deaths` **raised to 0.87**; Ituri's eventual coverage raised to **0.64** after 72.2% measured; North Kivu **cut to 0.84** after 74.2%, half-weighting the anomalous 8 December day" | **both provinces improved**: Ituri measured **83.2%** (above the 0.64 setting again — the 50/50 damping has now lagged a rising Ituri series for three consecutive rounds), North Kivu **88.6%** with "no body left unswabbed" on 18 December. The prior's decision to half-weight the 8 December anomaly is **vindicated**: North Kivu's true level was indeed near 0.88, not 0.74 | Ituri raised to **0.78**, North Kivu held at **0.84**; death-weighted coverage **0.770 → 0.818**; `π_deaths` **raised one notch to 0.88**. Implied true CFR **41.58%**, near the centre of the band |
| "North Kivu's **postponement stock sat at 76–99 bodies on every day of the week**; the NK death→swab leg lengthens to 1.342 d; prior uncertainty 5 resolved against the 'definitional artefact' reading" | the stock is **higher again, 96–110 on every stated day**, with the carry-over explicitly named on four days and **96 carried over on 17 December exactly matching 16 December's stated 96** | the NK leg lengthens further **1.342 → 1.496 d** and the blended death→swab leg **1.319 → 1.364 d**. The stock is now established as a persistent, growing feature, not a weekly artefact |
| "**Zero revision on both metrics on all six days**, mechanically confirmed by the parser/GitHub identity; the far tail is **not** widened on notification-instability grounds" | the identity held on **eleven of twelve** metric-days, and broke by **exactly +1 on each metric on 13 December** — the Sunday the prior round could not observe | the far tail is cut (cases .972 → .969; deaths .943 → .940), but on *queue and harmonisation* evidence, with the +1/+1 as a minor corroborating item. A one-unit addition on one day is not a reason to widen materially |
| "The Ituri **493-death allocation block** is static at 16 Oct, 12 Nov and 20 Nov, with **no reading inside or after the cohort week**; carried forward as a tail risk, not a driver" | there are now readings for **every day 11–19 December**, and they say more than the prior assumed: harmonisation and reconciliation between the data-management pillar and **Ituri and Tshopo** is under way, a validation meeting is pending, and **"the series published for the two provinces may still be revised"** | the block moves **from tail risk to active driver**: it is the stated reason for the death far-tail cut (.943 → .940), it anchors the death SLOW corner, and it widens the death level interval to [0.605, 0.805]. This is the round's most important new evidence |
| Projected Sunday 13 December at **~64 cases / ~32 deaths**, giving a week of ~434 / ~246 | the realised Sunday was **67 cases / 36 deaths** (stated new; 68 / 37 by cumulative difference) and the week closed at **438 / 251** — the projection was **0.9% low on cases and 2.0% low on deaths** | the method **self-corrected** after the previous round's 7–9% miss: including 6 December in the ratio window was the right fix. The window now rolls to 29 Nov / 6 Dec / 13 Dec, giving ratios **1.026** (cases) and **0.966** (deaths). §5's ranges are kept wide anyway |
| "`π_cases` **held at 0.73**; the testing and revision evidence improved, the investigation and small-province evidence deteriorated by a comparable amount" | the same split, more sharply: testing **+10.45%** at lower positivity and verification back to a zero unverified stock, against the worst investigation week of the outbreak and contact follow-up down **6.4 points** | **held at 0.73** for a fifteenth round, again because the two sides offset within the same round |
| "**No WHO report covers the cohort week** for a third consecutive round; WHO's figures are four weeks stale" | **still 15 November**; now **five weeks stale**, a fourth consecutive round | both level intervals stay wide; no change |
| "`anchor_date` is one day short of `current_week_ending`; convention blend 0.30 A / 0.70 B kept" | this round the CSV's anchor is **two** days short, but only because the parser read the 19 December SitRep's *daily new* cells; the report itself is in the repo and reconciles to the unit | the conservative leg is **redefined from `anchor_date` to the last in-repo report day (A′ = 19 December)**, keeping the effective gap at one day and the comparison like for like. Named in §4.1a as the round's biggest discretionary choice |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and — as WHO states explicitly — retrospective additions
enter only the cumulative totals, so the occurrence-week cohort's fill-in is not visible in the repo at any lag.
Everything scoreable above tests the *inputs* (revision behaviour, testing direction, queue sizes, swab coverage
and carry-over, the postponement-stock question, the CFR diagnostic, the Sunday ratios, the external cross-check,
the allocation block), not the estimate itself. This round is unusual in that the prior's **largest named
unknown — the 493-death block, with "no reading inside or after the cohort week" — acquired nine consecutive daily
readings**, and they turned out to carry an explicit forward-looking revision warning the prior had not had.

### 6.1 Main uncertainties

1. **The investigation queue's meaning is ambiguous between a flow and a stock, and it is now large enough to
   matter.** The daily lines state "X of Y validated alerts were investigated", a same-day completion rate.
   Summing the shortfalls over six days gives **528 suspect-days (≈17.8% of confirmations)** if each day's
   shortfall is a fresh backlog; taking the week-end stock alone gives 91 (≈3.1%). The repo does not say whether
   the 115 uninvestigated suspects of 14 December were investigated on 15 December or are still pending. The model
   uses the Little's-law time reading (0.22 d), which sits near the low end; if the backlog is genuinely
   cumulative the case `+1` bar is materially too fast and the headline ~0.015 too low. **This remains the round's
   largest judgment call** and it drives the SLOW corner. The one-day spike to 97.2% completion on 16 December
   (14 uninvestigated) suggests the shortfall *is* worked off within a day or two, which is why the time reading
   was preferred — but a single day is thin evidence.
2. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*
   week cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is essentially
   not revised (§3.2) and was zero-revision on all twelve cohort metric-days. If the cohort were defined by
   notification date — what INSP actually tabulates — horizon-0 truncation would collapse to the aggregation leg
   alone (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched towards that reading
   (cases lo90 0.830, deaths lo90 0.605) but not all the way.
3. **The case-delay rebuild still rests on a single, now five-week-stale sentence.** WHO's median-5 / p90-14
   reading is for 15 November and is computed only on line-list cases with an onset date. The correction for the
   missing ~21% uses the **3 August** completeness figure (79.1%), now twenty weeks old, and the *most
   conservative* feasible split of post-mortem cases into the line list (41.84% of them). This round the
   correction pulls the *other* way from last round: because the cohort's alive-detected share (64.1%) is further
   below 79.1%, the implied line list is only 81.0% alive-detected and the implied alive pathway is therefore
   *faster* (F_A(5) 0.5806 → 0.6090). If onset-dating has improved since August, the implied alive pathway is too
   fast and the headline ~0.01 too low.
4. **Ituri's swab coverage has now moved 31% → 57% → 72% → 83% in four weeks, and the 50/50 damping has lagged it
   every time.** INSP's daily lines give Ituri 38, 62, 69, 68, 63 and 62 bodies swabbed against 43, 82, 80, 82, 75
   and 73 alerts handled (six-day coverage 83.22%, 104% against burials completed). WHO's last weekly table
   (week 46) gave Ituri completing 679 of 718 burial requests (94.6%) — the gap is down to 11 points but the WHO
   figure is five weeks stale. Ituri's eventual coverage could plausibly be anywhere between 0.70 and 0.92. At
   0.92 the death-weighted coverage would be ~0.862 and the death headline ~0.710; at 0.70 it would be ~0.793 and
   the headline ~0.722 — i.e. about **±0.006** on the headline, and more on the `+3`/`+4` profile.
5. **North Kivu's swab coverage rests on four days.** There is no numeric NK burial line for 14 December and no
   swab count for 15 December, so the 88.62% is computed on 16–19 December only. The 15 December line records only
   45 burials against 145 alerts handled — the week's worst day, and the day the strike was named as paralysing
   activity. If 15 December's swab coverage was as poor as its burial completion, NK's measured coverage would be
   nearer 80% and the death-weighted coverage ~0.760, which would **not** have supported the `π_deaths` raise.
   The repo gives no way to decide.
6. **No WHO report has covered the cohort week for four consecutive rounds.** There is no independent
   confirmation of the week's increments, and no week-49 to -52 figures for alerts, contacts, burial completion or
   national sample volumes. In particular **no national samples-analysed figure is published for any cohort day**,
   so §3.3's throughput comparison is epicentre-only (plus four Haut-Uele days) and the national laboratory
   denominator in §3.4 is an estimate (564.7/day) rather than a reading.
7. **The 19 December Ituri isolation line is printed in reversed order** (84 suspected / 195 confirmed against a
   0.68–0.71 suspect share on the other five days). Taken at face value it drags the own-week suspect share from
   0.7095 to 0.6724 and the laboratory/isolation leg from 1.48 to 1.41 d, worth about **−0.004** on the case
   headline. The face-value reading is used because the repo offers no basis for overriding a printed figure, but
   it is the most likely single transcription error in this round's inputs.
8. **The two routes to `N_deaths` now disagree by 12%** (deconvolution 270, ascertainment-corrected CFR 240),
   against exact agreement last round. That is a context figure only and does not enter the CSV, but it is a
   warning that either `π_deaths/π_cases` or the death delay PMF is slightly mis-set; the disagreement is carried
   in the death level interval.
9. **Named security, labour and acceptance disruptions affected the cohort week, and only some of them have a
   stated resolution:** the strike of response providers over more than three months of unpaid bonuses, paralysing
   field activities, contact follow-up, IPC and safe-and-dignified-burial work at Beni on 14–17 December,
   **lifted on the evening of 17 December**; **seven points of control of Beni, Oicha and Mabalako on strike since
   14 December and still out on 19 December**; strike and payment delays affecting Tshopo's risk-communication
   teams; one body not secured at Kalunguta after refusal of the body bag; Haut-Uele's point-of-entry reporting at
   23.5% and 29%; Haut-Uele's laboratory returns at 3 of 13 health zones (23.1%). The resolved part argues for a
   fast `+1` catch-up; the unresolved part for a long drag. Both are in §4.4.
10. **Signals the permitted evidence does not let me assess.** There is no line list with paired onset and report
    dates for the cohort week — only WHO's two summary percentiles for a vintage five weeks old, and the 3 August
    onset-completeness figure. There is no published aggregate turnaround time at specimen level, and none was
    sought. There is no way to observe an occurrence-week cohort filling in, because INSP does not revise by
    occurrence date. **Sunday 20 December is unobserved entirely, and 19 December is blank in the reference CSV.**
    There is no North Kivu burial enumeration for 14 December and no swab count for 15 December, no national
    samples-analysed figure for any cohort day, no Haut-Uele laboratory figure for 14, 15, 17 or 19 December, and
    no statement of how many of the 528 uninvestigated validated suspects, the 132 unanalysed epicentre samples or
    the ~100 postponed North Kivu bodies were subsequently worked and with what result — nor of **when the
    pending Ituri/Tshopo harmonisation meeting will be held or what it will change**. The `π` values themselves
    (0.73 and 0.88) are judgment settings carried forward through a damped update rule and are **not** measurable
    in this repository.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
  Column order and header text match `forecasts/future_underreporting/2026-12-15.csv`.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from
  a single median and a monotone weight ladder, §4.4). Ties after rounding, which satisfy `≤`: case `late_+4`
  lo10 = median = 0.011, lo20 = lo30 = 0.010, lo40 = lo50 = 0.009, lo60 = lo70 = 0.008; death `late_+4`
  lo20 = lo30 = 0.017.
- **Cases:** Σ late = 0.405 + 0.154 + 0.040 + 0.011 = 0.610; 0.905 − 0.610 = 0.295 = `still_+4` ✓.
  `still` = 0.500 / 0.346 / 0.306 / 0.295 = 0.905 − cumulative late (0.405 / 0.559 / 0.599 / 0.610) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.357 + 0.116 + 0.048 + 0.019 = 0.540; 0.718 − 0.540 = 0.178 = `still_+4` ✓.
  `still` = 0.361 / 0.245 / 0.197 / 0.178 = 0.718 − cumulative late (0.357 / 0.473 / 0.521 / 0.540) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.660 against cases
  `unreported_this_week` hi90 0.956 ✓ and lo90 0.354 against 0.830 ✓; deaths `still_+1` hi90 0.492 against 0.805 ✓
  and lo90 0.243 against 0.605 ✓. Spot ladders: cases `still` lo50 0.440 / 0.282 / 0.246 / 0.236 ✓;
  hi80 0.625 / 0.494 / 0.435 / 0.416 ✓; deaths `still` lo50 0.313 / 0.207 / 0.166 / 0.151 ✓;
  hi80 0.463 / 0.349 / 0.290 / 0.264 ✓.
- Horizon week-endings 2026-12-27 / 2027-01-03 / 2027-01-10 / 2027-01-17 = `current_week_ending` + 7/14/21/28 d ✓
  (all Sundays, and the first four Sundays strictly after `forecast_date` 2026-12-22 ✓); `horizon_week_ending` for
  horizon 0 is `current_week_ending` 2026-12-20 ✓. `horizon_week_ending` equals `horizon_date` at the same `+k` ✓.
- `anchor_date` 2026-12-18 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**13 566 / 6 800**, SitRep N°218, published 19 December) ✓ — the 2026-12-19 row exists
  but is blank on both confirmed fields (§2b); `current_week_ending` 2026-12-20 is the latest Sunday on or before
  `forecast_date` 2026-12-22 ✓.
- No existing file was overwritten: `forecasts/future_underreporting/2026-12-22.csv` and
  `reasoning/2026-12-22_future-underreporting.md` are new; the 2026-12-15 and earlier rounds are untouched, and no
  other file in the repository was modified.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced
  delay distribution was used; no laboratory, sampling, diagnostic, clinical, infection-prevention, dosing,
  vaccination or other operational-protocol material was used or reproduced — only population-level surveillance
  aggregates (counts, coverage rates, verification, investigation and transfer percentages, sample volumes,
  positivity and received-vs-analysed-vs-pending counts, isolation and bed stocks, burial-alert, burial,
  postponement and swab-failure counts, contact-follow-up denominators and rates, point-of-entry traveller volumes
  and screening and report completeness, and WHO's published aggregate delay percentiles).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
