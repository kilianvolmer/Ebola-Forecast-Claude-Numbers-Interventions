# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-12-08** · information cutoff **2026-12-08T00:00Z** · `anchor_date` **2026-12-05** ·
`current_week_ending` **2026-12-06** (ISO week 50, Mon 30 Nov → Sun 6 Dec). Companion CSV:
`forecasts/future_underreporting/2026-12-08.csv` (**18 rows = DRC × 2 metrics × 9 quantities**, 19-column quantile
header). First run for this date, no `_v` suffix; no existing file was overwritten.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (by symptom
onset) and deaths (by date of death) that truly occurred in **30 November → 6 December 2026** *and will eventually
be reported as confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports**
in each of the four following weekly reports. It is **not** a four-week incidence forecast and **not** the
permanent-undercount estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are
excluded from the denominator and estimated separately (the underreporting task). `still_unreported_fraction` at
`+4` is the bridge to that separate estimate.

**Prior.** No `prior_forecasts/` mount. The previous round's in-repo files —
`forecasts/future_underreporting/2026-12-01.csv` and `reasoning/2026-12-01_future-underreporting.md` (cohort week
48, 23–29 November) — are treated as the mounted previous forecast, scored in §6.0 and revised, not copied.

**Five headline changes this round.**

1. **A direct, in-repo measurement of the onset→report delay is used for the first time.**
   `context_summary.json` line 47366 carries WHO's statement for 15 November 2026 that confirmed cases in the DHIS2
   line list by week of symptom onset show **weeks 44–46 still incomplete because of the delay between symptom
   onset and reporting, whose median is five days and whose 90th percentile is 14 days.** Every previous round of
   this series built the case delay from an un-measured pathway sum (median 8.816–8.895 d) and explicitly listed
   "no published aggregate turnaround time" as an unassessable signal. The measurement is now used, corrected for
   the selection in its denominator (§4.1b), and the **case median falls 8.895 d → 6.70 d**.
2. **The anchor is one day short of the week end again.** The series runs to **Saturday 2026-12-05** (SitRep N°205,
   **12 758 / 6 332**) while `current_week_ending` is **Sunday 2026-12-06**. The publication-convention blend
   therefore returns — but its weight is **changed from 0.6 anchor-limited / 0.4 week-end to 0.30 / 0.70** (§4.1a),
   because the spec defines horizon 0 strictly on `current_week_ending` and the prior round itself called the
   anchor premium an artefact. Pure week-end readings: **cases 0.890, deaths 0.696**.
3. **Zero revision on both metrics, on all six observed days** (§3.2), for a second consecutive week; and the
   national laboratory positives equalled the day's national confirmations on **6 of 6** days.
4. **Post-mortem ascertainment recovered sharply, reversing three weeks of decline.** Ituri swab coverage against
   burial alerts **31.2% → 56.6%**; North Kivu **65.2% → 88.8%** (97.5% against burials carried out).
   Death-weighted national post-mortem coverage **0.672 → 0.710**. `π_deaths` is raised **0.85 → 0.86**. But North
   Kivu's **postponed-burial stock grew to 87 bodies** at the end of 5 December (65 on 2 Dec, 86 carried into
   5 Dec) against ~28 a week earlier, so the death→swab leg still *lengthens* 1.087 → 1.144 d.
5. **The laboratory/isolation leg shortened 1.78 → 1.53 d.** Ituri's samples were "received and tested" on five of
   six days against a 65-sample queue a week earlier; validated-suspect inflow +14.0%; the isolation stock fell
   3.3%. Offsetting: North Kivu left **86 and 102 of its received samples unanalysed on 2 and 3 December**, and
   only **3 of Haut-Uele's 13 laboratories were functional on 3 December**.

**Net effect.** The headline barely moves (cases 0.900 → 0.903, deaths 0.705 → 0.719, and on the like-for-like
week-end basis 0.900 → 0.890 and 0.705 → 0.696), but **the backfill is materially faster**: case `still_+1` falls
0.597 → 0.496 and `still_+2` 0.410 → 0.343.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation. Rows re-read 2026-11-01 → **2026-12-05**; last row `DRC,2026-12-05,12758,6332,3596,,,1019,`. Cohort days 30 Nov–5 Dec all present; **2026-12-06 is absent**. The 2026-11-02 gap, the 2026-10-07 / 2026-10-08 blanks and the 2026-10-25 isolation blank persist. Isolation inside the cohort week: 1 197, 1 244, 1 194, 1 117, 1 074, 1 019 (§3.4) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror `latest_date` **2026-12-05** for cases, deaths, recovered and isolation, `latest_value` **12 758 / 6 332 / 3 596 / 1 019**. `insp_fallback` `date "2026-12-05"`, `report_number "205"`, `post_url` `insp.cd/sitrep-n205-mve-bdbv-05-12-2026/`, `values: {}` (nothing extracted; all four grid indicators found). **No new `github_parser_conflicts` entry after 2026-11-06** — a fourth consecutive conflict-free cohort week. No new `insp_gap_fallbacks` (newest 2026-10-23). Suspect columns still end 2026-08-04 / 2026-07-11 |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for a ninth consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1293): day-by-day narrative for SitReps **N°200 → N°205** (30 Nov – 5 Dec) — daily new confirmed cases with provincial split, confirmed deaths split community / treatment-centre, national cumulative totals, national samples analysed and positives, affected-health-zone counts (**69 of 178, 38.8%; 249 of 3 104 health areas, 8.0%** — unchanged all week), and the most-recent-confirmed-case date advancing day by day to 5 December. `report_history` (lines 1249–1283) confirms **D+1 publication**: `2026-12-05_INSP_report.pdf` carries `date_report` **2026-12-06**, i.e. published before the cutoff; there is **no report with a 6 December data day**. Ituri record (line 2581): provincial cumulative **8 420 / 3 994** at 5 Dec. North Kivu record (line 7690): **3 593 / 2 042** at 5 Dec. The newest WHO external situation report in the file is still **ESR 27 (data as of 15 November)** — **no WHO report covers the cohort week**, for a second round |
| `data/npi-summaries/npi_summary.json` | line 1163 (**national alert cascade 30 Nov–5 Dec**: alerts, living/death split, verification, validation, invalidation, investigation, transfer, provinces transmitting); 2545 (**contact follow-up 30 Nov–5 Dec** with numerators, denominators and provincial rates); 3748 (**Ituri safe-and-dignified-burial alerts, burials, bodies swabbed, failures and postponements 30 Nov–5 Dec**); 4906 (**national laboratory enumeration 30 Nov–5 Dec** with provincial samples received vs analysed and positivity); 7535 (**patients in isolation with provincial confirmed/suspected splits 30 Nov–5 Dec**); 17991 (**North Kivu burial pillar 30 Nov–5 Dec** incl. postponements and unsecured bodies); 24310, 31599, 25921 (Tshopo, Bas-Uele, Haut-Uele burial lines); 9806 (point-of-entry/control traveller volumes, screening completeness, alerts and intercepted bodies); 11390, 17058 (ring activation and decontamination coverage); 22551 (**named security and labour disruptions**); 8563, 13101, 19238, 20151, 21421, 28238, 28935, 29849, 33439 (logistics, IPC, community engagement, psychosocial, reintegration — read, not used for any quantity) |
| `data/context-summaries/context_summary.json` | **47366 (WHO's onset→report delay for 15 November 2026: median 5 days, 90th percentile 14 days, weeks 44–46 incomplete)** — the round's key new input; 4812 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**; WHO's warning on **retrospective data reconciliation (batch reporting)**; the **3 066 of 3 874 = 79.1%** onset-curve completeness at 3 August — **still the newest such reading**); 16775 (**the Ituri health-zone table still carrying 493 confirmed deaths "to be allocated" at 20 November — no newer reading**); 28463 (WHO's **median eight days from symptom onset to death, with almost half of deaths in the first week of illness**); 12203 (WHO's repeated statement that its epidemic curve rests only on cases with an onset date and that the most recent weeks are shaded as incomplete) |
| `data/pharma-summaries/pharma_summary.json` | not used for any quantity; no clinical, dosing or vaccination content was read or used |

**Safety boundary.** Only population-level surveillance aggregates were taken: counts, coverage rates,
verification / investigation / transfer percentages, sample *volumes*, *positivity* and counts *received vs
analysed*, isolation and bed stocks, burial-alert, burial, postponement and swab-failure counts, contact-follow-up
denominators and rates, point-of-entry traveller volumes and reporting completeness, and WHO's published aggregate
delay percentiles. **No laboratory, sampling, diagnostic, clinical-management, infection-prevention, dosing,
vaccination or other operational-protocol content was retrieved, restated or used, and none is reproduced here.**
Several source records mix such material with the epidemiological aggregate (the laboratory, case-management, IPC,
decontamination and logistics paragraphs in particular); in every case only the aggregate was used and the rest
ignored — for example from the laboratory record only the national sample volume, the provincial received-vs-analysed
counts, the positivity and the count of laboratories functional were taken, and the equipment, consumable and
information-system descriptions were skipped. Where a passage could not be separated cleanly it was left out. No
per-specimen turnaround time was sought or used.

---

## 2. Frame

**a) Calendar.** 2026-11-29 was established as a Sunday in earlier rounds; 29 Nov + 7 = **6 Dec**, a Sunday, and
6 Dec + 2 = **8 Dec**, a Tuesday — exactly as the pipeline contract states. `current_week_ending` = the latest
Sunday on or before `forecast_date` = **2026-12-06**. The cohort is Mon **2026-11-30** → Sun **2026-12-06**.
(WHO's own Mon–Sun epidemiological-week labelling in the repo pins the same boundary.)

**b) Anchor — one day short.** The processed CSV's last row with cumulative confirmed cases or deaths is
**2026-12-05** (**12 758 / 6 332**, INSP SitRep N°205). So `anchor_date = 2026-12-05`, `anchor` = **12 758
cumulative confirmed cases** and **6 332 cumulative confirmed deaths**. The anchor gap to `current_week_ending` is
**1 day** (prior rounds: 0, 2, 1, 1, 1 …). Publication is D+1, so the 5 December data point was published on
6 December, before the 2026-12-08T00:00Z cutoff; the 6 December data point will be published on 7 December but is
**not in the repo**. Effective publication gap anchor → `forecast_date` = **3 days**.

**c) Reconstructed daily series for the cohort week** (SitReps N°200–N°205; every value cross-checked against the
CSV; 29 November shown as the pivot day):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE | samples (pos) |
|---|---|---|---|---|---|---|---|
| Sun 29 Nov | N°199 | 12 366 ✓CSV | 48 | 6 082 ✓CSV | 26 | 14 + 12 | 419 (48, 11.4%) |
| **Mon 30 Nov** | N°200 | **12 426** ✓CSV | **60** (Ituri 28, NK 30, HU 2) | **6 122** ✓CSV | **40** | 26 + 14 | 514 (60, 12.4%) |
| **Tue 1 Dec** | N°201 | **12 484** ✓CSV | **58** (Ituri 27, NK 30, HU 1) | **6 162** ✓CSV | **40** | 25 + 15 | 543 (58, 10.7%) |
| **Wed 2 Dec** | N°202 | **12 550** ✓CSV | **66** (Ituri 21, NK 42, HU 3) | **6 209** ✓CSV | **47** | 27 + 20 | 567 (66, 11.6%) |
| **Thu 3 Dec** | N°203 | **12 617** ✓CSV | **67** (Ituri 21, NK 45, HU 1) | **6 258** ✓CSV | **49** | 30 + 19 | 491 (67, 13.6%) |
| **Fri 4 Dec** | N°204 | **12 668** ✓CSV | **51** (Ituri 15, NK 33, HU 3) | **6 289** ✓CSV | **31** | 20 + 11 | 631 (51, 8.1%) |
| **Sat 5 Dec** | N°205 | **12 758** ✓CSV | **90** (Ituri 43, NK 42, +5 in two others) | **6 332** ✓CSV | **43** | 30 + 13 | 443 (90, 20.3%) |
| *Sun 6 Dec* | — | *unobserved* | *~50 (projected, §5)* | *unobserved* | *~27 (projected)* | — | — |

Province sums check on every observed cohort day: 28+30+2 = 60 ✓; 27+30+1 = 58 ✓; 21+42+3 = 66 ✓; 21+45+1 = 67 ✓;
15+33+3 = 51 ✓; 43+42+5 = 90 ✓.
Death splits: 26+14 = 40 ✓; 25+15 = 40 ✓; 27+20 = 47 ✓; 30+19 = 49 ✓; 20+11 = 31 ✓; 30+13 = 43 ✓.

Six-day cohort totals (30 Nov – 5 Dec), from the cumulative series:
cases 12 758 − 12 366 = **392**; stated 60+58+66+67+51+90 = **392** ⇒ **revision 0**;
deaths 6 332 − 6 082 = **250**; stated 40+40+47+49+31+43 = **250** ⇒ **revision 0**.
**Both metrics clean on all six observed days** — a second consecutive zero-revision week on both.

Provincial cross-check (from `spread_summary.json`):
**Ituri** 8 265 / 3 904 (29 Nov) → **8 420 / 3 994** (5 Dec): cases 8 420 − 8 265 = **155** = 28+27+21+21+15+43 ✓;
deaths 3 994 − 3 904 = **90**.
**North Kivu** 3 371 / 1 891 (29 Nov) → **3 593 / 2 042** (5 Dec): cases 3 593 − 3 371 = **222** =
30+30+42+45+33+42 ✓; deaths 2 042 − 1 891 = **151**.
**Others** = 392 − 155 − 222 = **15** cases and 250 − 90 − 151 = **9** deaths. Every provincial chain closes.

Death shares used in §3.3 and §3.6: **Ituri 90/250 = 0.360**, **North Kivu 151/250 = 0.604**,
**others 9/250 = 0.036** (sum 1.000 ✓). Essentially unchanged from week 48 (0.356 / 0.604 / 0.040).
Case shares: Ituri 155/392 = 0.395, North Kivu 222/392 = 0.566 — the two epicentre provinces carry **96.2%** of the
week's confirmations.

**d) Country scope — DRC only, as specified.** No non-DRC figure enters this CSV.

**e) Repo-series integrity — clean on both metrics.**

- The narrative's cumulative totals equal the CSV on **all six** observed cohort days.
- `github_parser_conflicts` has **no entry after 2026-11-06** — a fourth consecutive conflict-free cohort week.
- `outdated_INSP_reports.csv` unchanged; no new `insp_gap_fallbacks`.
- **No new WHO external situation report.** ESR 27 (data as of 15 November) remains the newest, so for a second
  consecutive round the cohort week has **no independent external corroboration**, and WHO's weekly pillar figures
  are now **three weeks stale**.

*Disagreements with the series, noted:*
1. **Published national positivity does not equal positives ÷ samples on most days.** 30 Nov 60/514 = 11.7%
   against a stated 12.4%; 2 Dec 66/567 = 11.6% ✓; 3 Dec 67/491 = 13.6% ✓; 4 Dec 51/631 = 8.1% ✓;
   5 Dec 90/443 = 20.3% ✓. The provincial lines explicitly mix new samples, re-samples and samples from deaths, so
   the denominators differ day to day. Both readings are reported in §3.3 and point the same way.
2. **The provincial isolation enumeration does not sum to the national column** on 3–5 December: 1 078 vs 1 117
   (−3.5%), 1 016 + unstated Haut-Uele vs 1 074, 930 + unstated Haut-Uele vs 1 019. The gaps are small and the
   column is corroborated **to the unit on 1 and 2 December** (1 244 and 1 194), so the column is used (§3.4).
3. **North Kivu's isolation split carries 1–2-unit residuals** on 1, 2 and 3 December (174+543 = 717 vs 718;
   168+529 = 697 vs 698; 115+558 = 673 vs 675). Component figures are used and the residuals noted.
4. **Sunday 6 December is unobserved** and has to be projected (§5) for the context counts; the CSV fractions do
   not depend on that projection.

*Unresolved items carried forward:* the missing 2026-11-02 data day; the 2026-10-07 / 2026-10-08 blanks; the
9 065/9 066 conflict at 11 October; the 2026-08-05 blank; the 2026-10-27 isolation conflict (936 vs 36); the
suspect columns ending 2026-08-04 / 2026-07-11; the mislabelled `national_suspected_cases_in_isolation` column;
the `insp_parser_preferred_overrides` on 2026-08-08 / 2026-08-25; the 30 October `5058` vs `5372` death conflict;
and the 22→23 November isolation definitional break (2 124 → 1 161) flagged last round, which is now fully inside
the post-break regime and no longer affects this round's leg.

**f) Horizons.** `+1` **2026-12-13**, `+2` **2026-12-20**, `+3` **2026-12-27**, `+4` **2027-01-03**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; all Sundays, and the first four Sundays strictly after
`forecast_date` 2026-12-08).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments

| week ending | cases cum | Δ cases | deaths cum | Δ deaths | incremental CFR |
|---|---|---|---|---|---|
| 2026-11-01 | 10 532 | 472 | 5 126 | 239 | 50.64% |
| 2026-11-08 | 10 990 | 458 | 5 354 | 228 | 49.78% |
| 2026-11-15 | 11 432 | 442 | 5 593 | 239 | 54.07% |
| 2026-11-22 | 11 886 | 454 | 5 832 | 239 | 52.64% |
| 2026-11-29 | 12 366 | 480 | 6 082 | 250 | 52.08% |
| **2026-12-06 (cohort, 6 of 7 days observed)** | **12 758 (Sat)** | **392 in 6 d** | **6 332 (Sat)** | **250 in 6 d** | **63.78%** |

    matched Mon-Sat : cases 392 / 432 = 0.907407 => -9.26% ; deaths 250 / 224 = 1.116071 => +11.61%
    matched Mon-Fri : cases 302 / 368 = 0.820652 => -17.93% ; deaths 207 / 193 = 1.072539 => +7.25%
    full-week projection (Sunday ratios, SS5) : cases ~442 , deaths ~277
      => week on week  cases 442/480 = 0.920833 (-7.92%) ; deaths 277/250 = 1.108 (+10.80%)
    cumulative CFR : 6 332 / 12 758 = 49.631%   (29 Nov 49.183% ; 22 Nov 49.066%)

**The incremental CFR has jumped out of its autumn band.** It oscillated between 45% and 56% from September to
November; the six observed cohort days give **63.78%** and the projected full week ~62.7%. Deaths per day rose
**+16%** (250/6 = 41.67 against 480/7's partner 250/7 = 35.71) while cases per day fell **−4.7%** (65.33 against
68.57). Two readings compete, and §4.1c resolves them: (i) non-fatal ascertainment deteriorated, which would argue
for cutting `π_cases`; (ii) fatal ascertainment *improved*, which is what §3.3 actually measures — Ituri's swab
coverage nearly doubled and North Kivu's rose 24 points, mechanically converting previously missed community
deaths into confirmed ones. Reading (ii) is preferred because it is directly measured and because the national
sample volume rose slightly while positivity fell, which is the signature of stable testing against genuinely
falling case incidence rather than of a narrowing net.

**The 21-day reading.** Three-week blocks (using the projected 6 December point):

    weeks 48-50 (16 Nov - 6 Dec)  : 12 808 - 11 432 = 1 376 cases ;  6 359 - 5 593 = 766 deaths
    weeks 45-47 (26 Oct - 15 Nov) : 11 432 - 10 060 = 1 372 cases ;  5 593 - 4 887 = 706 deaths
    cases  : 1 376/1 372 = 1.002915 , ln = 0.002911 , /3 = 0.000970 , exp = 1.000971 => +0.10% / week
    deaths :   766/  706 = 1.084986 , ln = 0.081562 , /3 = 0.027187 , exp = 1.027560 => +2.76% / week

**Cases: the two readings disagree in sign** (−7.9% week on week, +0.1% over 21 days). **Deaths: both say rising**
(+10.8% and +2.8%), so for deaths uniform within-week weights are genuinely biased; the sensitivity is computed in
§4.1d and is **−0.002 (cases)** and **+0.005 (deaths)** on the headline.

**No geographic expansion.** The national count held at **69 of 178 health zones (38.8%)** and **249 of 3 104
health areas (8.0%)** across eight provinces on every day of the cohort week — the sentence is repeated verbatim
ahead of SitReps N°200 through N°205.

### 3.2 Measured retrospective (backfill) magnitudes — zero on both metrics

Cases (stated new vs cumulative difference, day by day):

     30 Nov  12426 - 12366 = 60 ; stated 60 => 0
      1 Dec  12484 - 12426 = 58 ; stated 58 => 0
      2 Dec  12550 - 12484 = 66 ; stated 66 => 0
      3 Dec  12617 - 12550 = 67 ; stated 67 => 0
      4 Dec  12668 - 12617 = 51 ; stated 51 => 0
      5 Dec  12758 - 12668 = 90 ; stated 90 => 0
     -----------------------------------------------------
     net revision over the six observed cohort days = 0

Deaths:

     30 Nov  6122 - 6082 = 40 ; stated 40 => 0
      1 Dec  6162 - 6122 = 40 ; stated 40 => 0
      2 Dec  6209 - 6162 = 47 ; stated 47 => 0
      3 Dec  6258 - 6209 = 49 ; stated 49 => 0
      4 Dec  6289 - 6258 = 31 ; stated 31 => 0
      5 Dec  6332 - 6289 = 43 ; stated 43 => 0
     -----------------------------------------------------
     net revision over the six observed cohort days = 0

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 →
0 → 0 → 0 → 0 → −1 → −10 (w43) → +3 (w44) → 0 (w45) → 0 (w46) → 0 (w47) → 0 (w48) → **0 (w50)**.
Death side: +15 (w32) → +3 (w33) → 0 (w34–w42) → −1 (w43) → 0 (w44–w46) → −2 (w47) → 0 (w48) → **0 (w50)**.

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They
say nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives; cases with
onset in 30 November – 6 December that are not yet confirmed simply appear in *later* weeks' notification counts.
That is precisely the recoverable delay estimated here, and it is why `unreported_this_week` is large while
measured retrospective revision is 0.

A third identity holds on **every one of the six observed days**: the day's national laboratory positives equal the
day's national new confirmations — **60, 58, 66, 67, 51, 90** against stated 60, 58, 66, 67, 51, 90
(`npi_summary.json` line 4906 against `spread_summary.json` line 1293). The laboratory-to-report step therefore
adds **no** measurable delay once a specimen has been analysed; the binding constraints are upstream and inside the
analysis queue (§3.3).

**The death *attribution* block: 493, still no new reading.** `context_summary.json` line 16775 shows the **Ituri
health-zone table of 20 November 2026 carrying 493 confirmed deaths as "to be allocated"**, the same figure as on
16 October and 12 November. There is **no reading inside or after the cohort week** (now 15 days stale against the
anchor), so the block is carried forward unchanged as a tail risk, not as a driver.

### 3.3 Confounders: testing broadened slightly, the alert queue stayed at zero, the epicentre laboratory queue moved and cleared

*Laboratory throughput and positivity — national, `npi_summary.json` line 4906 (all six observed days enumerated):*

| day | national samples analysed | national positives | published positivity | provincial received vs analysed |
|---|---|---|---|---|
| **30 Nov** | 514 | 60 | 12.4% | NK 246 received / 245 analysed; **Ituri 223 received and tested** |
| **1 Dec** | 543 | 58 | 10.7% | NK 273 / 271; **Ituri 221 received and tested**; HU 26 analysed |
| **2 Dec** | 567 | 66 | 11.6% | **NK 274 / 188 (86 not analysed)**; **Ituri 292 received and tested**; HU 58 |
| **3 Dec** | 491 | 67 | 13.6% | **NK 291 / 189 (102 not analysed)**; Ituri 240 received; **HU 3 of 13 laboratories functional (23%)** |
| **4 Dec** | 631 | 51 | 8.1% | NK 269 / 263; **Ituri 217 received and tested**; **Tshopo sampled only 2 of 19 validated suspects (11%) and took no swab from the reported death alerts** |
| **5 Dec** | 443 | 90 | 20.3% | NK 294 / 291; **Ituri 253 received and all tested** (26.9% positivity on new samples) |

    cohort week (30 Nov - 5 Dec, six enumerated days)
    S samples   = 514 + 543 + 567 + 491 + 631 + 443 = 3 189  => mean volume 531.50 / day
    S positives =  60 +  58 +  66 +  67 +  51 +  90 =   392  (= the week's confirmations exactly)
    positivity on the analysed denominator = 392 / 3 189 = 12.292%
    mean published positivity = (12.4+10.7+11.6+13.6+8.1+20.3)/6 = 76.7/6 = 12.783%

    matched Mon-Fri comparison
      week 48 (23-27 Nov) : samples 2 704 => 540.80 / day ; positives 368 => 13.610%
      week 50 (30 Nov-4 Dec): samples 514+543+567+491+631 = 2 746 => 549.20 / day
                              positives  60+ 58+ 66+ 67+ 51 =   302 => 302 / 2 746 = 10.998%
    => volume     540.80 -> 549.20 = **+1.55%**
       positivity 13.610% -> 10.998% = **-2.61 points**
       published positivity (matched days) 12.50% -> 11.28% = -1.22 points

**Reading.** Slightly more testing at markedly lower positivity, with fewer confirmations: this is the signature of
a **stable testing effort against falling case incidence**, the opposite of last round's narrowing-net signal. It
is the round's main favourable case-side finding and is the reason `π_cases` is **not** cut despite the CFR jump
(§4.1c). The caution is that the provincial denominators mix new samples, re-samples and samples from deaths and
that the mix moves day to day (§2e item 1); both the analysed-denominator and the published series point the same
way, which is why the finding is used only to hold `π_cases`, not to raise it.

**Named analysis queue — it moved to North Kivu and cleared within the week.**

    named not-analysed stock (received minus analysed, North Kivu)
       30 Nov 1 ; 1 Dec 2 ; 2 Dec 86 ; 3 Dec 102 ; 4 Dec 6 ; 5 Dec 3   =>  S = 200 over six days
    Ituri : "received and tested" on 30 Nov, 1, 2, 4 and 5 December - no stated pending stock on five of six days
            (3 December states 240 received without "tested", treated as unknown and not counted)
    against mean national throughput 531.50 / day  =>  200 / 531.50 = 0.376 days of throughput
    peak single-day stock 102 / 531.50 = 0.192 days
    (week 48 analogue: 135 named pending = 0.258 days, of which 65 in Ituri)

The *size* is larger than last round but the *location* is better and the clearance is faster: the 86- and
102-sample bulges of 2–3 December are back to 6 and 3 by 4–5 December, and the epicentre with the longest onward
pipeline (Ituri) is clean. **Haut-Uele's laboratory availability is the persistent weak point: 3 of 13 functional
on 3 December (23%)**, the same figure as on 23 November.

*Alert cascade — zero queue for a third consecutive week* (`npi_summary.json` line 1163):

| day | alerts | living + deaths | verified | validated | % of alerts | investigated | transferred | uninvestigated | provinces |
|---|---|---|---|---|---|---|---|---|---|
| **30 Nov** | 5 323 | 5 163 + 160 | **100%** | 557 | 10.5 | 557 | 287 | **0** | **6 (no Sud-Ubangi)** |
| **1 Dec** | 5 347 | 5 188 + 159 | **100%** | 531 | 9.9 | 531 | 280 | **0** | 7 |
| **2 Dec** | 5 728 | 5 558 + 170 | **100%** | 540 | 9.4 | 540 | 266 | **0** | 7 |
| **3 Dec** | 4 487 | 4 308 + 179 | **100%** | 449 | 10.0 | 449 | 228 | **0** | 7 |
| **4 Dec** | 5 651 | 5 481 + 170 | **100%** | 567 | 10.0 | 567 | 264 | **0** | 7 |
| **5 Dec** | 4 625 | 4 471 + 154 | **100%** | 433 | 9.4 | 433 | 196 | **0** | 7 |

Internal checks: living + deaths = alerts on every day (5 163+160 = 5 323 ✓; 5 188+159 = 5 347 ✓;
5 558+170 = 5 728 ✓; 4 308+179 = 4 487 ✓; 5 481+170 = 5 651 ✓; 4 471+154 = 4 625 ✓);
validated + invalidated = alerts (557+4 766 ✓; 531+4 816 ✓; 540+5 188 ✓; 449+4 038 ✓; 567+5 084 ✓; 433+4 192 ✓).

    S alerts (30 Nov - 5 Dec) = 5 323+5 347+5 728+4 487+5 651+4 625 = **31 161** => 5 193.50 / day
    S validated               =   557+  531+  540+  449+  567+  433 = **3 077**  => **512.83 / day**
    validated-suspect rate among alerts = 3 077 / 31 161 = **9.875%**  (w48 10.871%)
    S investigated = 3 077 => **100.00%** investigated ; **uninvestigated = 0 on 6 of 6 days**
    S transferred  =   287+  280+  266+  228+  264+  196 = **1 521** => 1 521 / 3 077 = **49.43%** (w48 49.16%)
    unverified stock = 0 over six days
    matched Mon-Fri : alerts 26 536 => 5 307.2 / day (w48 4 619.0, **+14.9%**)
                      validated 2 644 => 528.8 / day (w48 508.8, +3.9%)
                      transfer 1 325 / 2 644 = 50.11% (w48 Mon-Fri 49.29%, +0.8 points)

**Sizing the queue against the week's incidence — this is what pins the `+1` bar:**

    pending verification / classification over the six days = 0 alerts
    plus validated suspects not yet investigated            = 0
    => confirmations implicitly pending                     = **0 = 0.0% of the week's 392 confirmations**
       (w48 0.0% ; w47 0.0% ; w46 0.3% ; w45 3.0% ; w44 8.2% ; w43 11.9%)

**A third consecutive zero, and better covered than last week:** seven provinces transmitted on five of six days
and **North Kivu — which carries 57% of the week's cases and 60% of its deaths — transmitted on all six**, having
missed a day in week 48. The remaining caution is that **Sud-Ubangi did not transmit on 30 November** and that one
of the eight affected provinces is absent from the cascade throughout, so a zero queue among reporting provinces is
still not a zero queue nationally.

*Contact follow-up — improved at a lighter workload* (`npi_summary.json` line 2545):

| day | seen / to follow | rate | provinces |
|---|---|---|---|
| **30 Nov** | 31 204 / 38 367 | **81.3%** | 5 (Ituri 91.6%, NK 72.5% lowest) |
| **1 Dec** | 32 065 / 39 496 | **81.2%** | 5 (Ituri 84.4%, NK 78.1% lowest) |
| **2 Dec** | 31 048 / 38 677 | **80.3%** | 5 (NK 76.4% lowest) |
| **3 Dec** | 30 741 / 37 217 | **82.6%** | 5 (Ituri 90.6%, NK 75.6% lowest) |
| **4 Dec** | 26 141 / 31 721 | **82.4%** | 5 (Ituri 92.0%, NK 77.7% lowest) |
| **5 Dec** | 22 933 / 28 319 | **81.0%** | 4 |

    S seen 174 132 / S to follow 213 797 = **81.45%**   (w48 79.05%)  => +2.4 points
    mean workload 213 797 / 6 = **35 632.8 / day**      (w48 38 767.9) => -8.1%
    matched Mon-Fri : 151 199 / 185 478 = **81.52%** against w48's 80.45% => **+1.07 points**
                      workload 37 095.6 / day against w48's 37 319.8    => -0.6%

INSP states the rate remained below the national 95% threshold every day, and North Kivu was the weakest province
on all five days that name one. Net: **mildly favourable** — a 1.1-point gain at an essentially unchanged workload.

**Point-of-entry / control reporting** (`npi_summary.json` line 9806): on **30 November** Ituri registered
164 151 travellers of whom 159 498 were screened (**97%**) with 76 alerts notified (30 validated living alerts and
**two bodies intercepted**), and North Kivu 104 205 with 101 534 screened (**97.44%**); on **1 December** Ituri
161 536 at **96%** screened and North Kivu 109 205 near **98%**, South Kivu 10 085 (99%); on **2 December** Ituri
151 059 (**95%** screened) with four alerts, two validated living alerts and **two bodies intercepted, swabbed and
secured**, North Kivu 104 156 (98%), Tshopo 21 819; on **5 December** Ituri 157 652 (**96.4%** screened, 95.5%
hand-washing) with two validated living alerts and **three bodies secured**. The two provinces carrying 96.2% of
the cohort's cases report from 95–98% of their sites, and — unlike 29 November, when two intercepted bodies were
left neither swabbed nor secured — the intercepted bodies of 2 and 5 December were handled.

*Named security, labour and acceptance disruptions inside the cohort week* (`npi_summary.json` lines 22551, 33439):
a **demonstration over response-worker pay paralysed the central office of the Beni health zone (North Kivu) on
30 November**; an **attempted sabotage of the Ngongolio health centre by armed individuals on 1 December** was
brought under control and the burial teams secured; **major security and operational incidents in Tshopo on
3 December** — community resistance, threats and assaults against response actors and the arbitrary arrest of two
response staff; and on **5 December delays in the payment of frontline providers' September and October bonuses
were causing demotivation and a strike at Masereka**. Such disruptions produce multi-week drags rather than
one-week dips and feed the SLOW corners of §4.4.

*Detection mix — deceased persons a markedly larger share of confirmations*: nationally, **158 of the week's 392
confirmations (40.31%) were community deaths found by post-mortem swab**, against 32.71% in week 48. The
community-death share **of confirmed deaths** was 158/250 = **0.632** (w48 0.628).

*Post-mortem ascertainment: both epicentre provinces improved sharply*
(`npi_summary.json` lines 3748 and 17991):

**Ituri** (burial data for all six observed days, swab counts for all six):

| day | alerts received | burials (%) | bodies swabbed | failures / postponements |
|---|---|---|---|---|
| **30 Nov** | 85 | 60 (71%) | **65** | 11 securing failures (11%); 14 alerts postponed |
| **1 Dec** | 60 | 43 (72%) | **14** | — |
| **2 Dec** | 92 (incl. 14 postponed) | 74 (80%) | **71** | 11 failures; 7 postponed |
| **3 Dec** | 82 | 47 of 76 eligible | **11** | **19 failures (23%)** |
| **4 Dec** | 63 | 54 (86%) | **47** | — |
| **5 Dec** | 70 (incl. 3 postponed) | 45 (64%) | **48** | **13 failures (19%)**; 12 postponed |

    Ituri swab coverage, same convention as prior rounds (swabbed / alerts received), six days with both
        = (65 + 14 + 71 + 11 + 47 + 48) / (85 + 60 + 92 + 82 + 63 + 70) = 256 / 452 = **56.64%**
        (week 48: 129/414 = 31.16% ; week 47: 38.61% ; week 46: 52.70%) => **+25.5 points**
    against burials carried out : 256 / (60+43+74+47+54+45) = 256 / 323 = **79.26%**  (week 48: 44.64%)

**North Kivu** (line 17991; alerts on five days, swabs on four):

| day | alerts received | burials | bodies swabbed | notes |
|---|---|---|---|---|
| **30 Nov** | 77 | 74 | **69** | — |
| **1 Dec** | 68 | 66 | **58** | 1 body neither swabbed nor secured (community resistance) |
| **2 Dec** | 80 | 78 | **75** | **65 alerts postponed to the following day** |
| **3 Dec** | 80 | 74 (92.5%) | *(not stated)* | — |
| **4 Dec** | 88 | 67 | **76** | 2 bodies at Kyondo and Mabalako neither swabbed nor secured; **86 postponed** |
| **5 Dec** | 88 + **86 postponed** = 174 | 80 | *(2 swab failures)* | **87 alerts postponed to the following day** |

    coverage against alerts received, four days with both
        = (69 + 58 + 75 + 76) / (77 + 68 + 80 + 88) = 278 / 313 = **88.82%**   (week 48: 65.18%)
    coverage against burials carried out
        = 278 / (74 + 66 + 78 + 67) = 278 / 285 = **97.54%**                   (week 48: 79.05%)
    postponement queue (Little's law), pooled over four weeks to avoid resting on one observation:
        postponed S = 189 (w46-w48, nine days) + 65 + 86 + 87 (2, 4 and 5 Dec) = 427 over 12 days = 35.583 / day
        burials   S = 1 236 (w46-w48, 18 days) + 439 (w50, six days) = 1 675 over 24 days = 69.792 / day
        queue ~ 35.583 / 69.792 = **0.50985 d**   (week 48 pooled reading: 0.3058 d)
        plus a deferred-swab allowance from the explicitly unsecured / not-swabbed bodies
             (1 on 1 Dec, 2 on 4 Dec) = 3 / 6 days = 0.5 / day against 73.167 burials/day = **0.00683 d**
        => NK death->swab queue = 0.50985 + 0.00683 = 0.51668 d, plus the 0.37 d of same-day handling used in
           prior rounds => **0.887 d**   (week 48: 0.72 d)

**Reading.** Ituri's three-week decline reversed decisively and North Kivu improved for a third consecutive week;
*eventual* post-mortem completeness is clearly better. But North Kivu's *timeliness* deteriorated: a standing stock
of **87 postponed burial alerts** at the end of 5 December against ~28 a week earlier, i.e. more deaths will be
swabbed, but later. The two effects are separated in §4.1: the first raises `π_deaths`, the second lengthens the
death→swab leg. Eventual-coverage settings, using the same 50/50 two-week damping rule as prior rounds:

    Ituri      : 0.5 x 0.5664 (this week) + 0.5 x 0.3116 (last week) = 0.4390  => take **0.44**  (w48: 0.35)
    North Kivu : raised one notch to **0.88** (w48: 0.87) - not further, because of the 3 December missing swab
                 count, the two swab failures of 5 December and the 87-alert postponement stock
    others     : **0.55** (held) - Haut-Uele swabbed 8 of 9 burials on 1 December, but Tshopo recorded 12 burial
                 alerts on 4 December with no intervention or swab at all and swabbed 2 of 13 alerts on 5 December;
                 the group carries only 3.6% of the week's deaths

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (SS2c)
        = 0.360 x 0.44 + 0.604 x 0.88 + 0.036 x 0.55
        = 0.158400 + 0.531520 + 0.019800 = **0.709720 -> 0.710**
        (week 48: 0.672 ; w47: 0.699 ; w46: 0.687 ; w45: 0.751)

A rise of **3.8 points**, the first improvement in four weeks. On the damped mapping used in prior rounds (~6
points of coverage per 0.01 notch of `π_deaths`) that is 0.63 of a notch, which is why `π_deaths` is raised by
exactly one notch and no more (§4.1c).

**WHO's weekly burial-completion figures are now three weeks stale** (week 46: Ituri 679 of 718 requests, 94.6%;
North Kivu 489 of 555, 88.1%). With Ituri's own daily swab coverage now at 56.6% the gap has narrowed from 63 to
38 points, but it remains unresolved and un-updated, and is carried in the death interval width (§6.1 item 4).

### 3.4 Laboratory / isolation leg by Little's law

National column (CSV) and the provincial enumeration (`npi_summary.json` line 7535):

| day | national (CSV) | narrative national | North Kivu | NK susp share | Ituri | Ituri susp share |
|---|---|---|---|---|---|---|
| **30 Nov** | **1 197** | *(provincial only)* | 682 (178+504) | 504/682 = 0.739003 | 363 (134+229) | 229/363 = 0.630854 |
| **1 Dec** | **1 244** | **1 244** ✓ exact | 718 (174+543) | 543/718 = 0.756267 | 370 (141+229) | 229/370 = 0.618919 |
| **2 Dec** | **1 194** | **1 194** ✓ exact | 698 (168+529) | 529/698 = 0.757880 | 355 (132+223) | 223/355 = 0.628169 |
| **3 Dec** | **1 117** | *(provincial only)* | 675 (115+558) | 558/675 = 0.826667 | 303 (116+187) | 187/303 = 0.617162 |
| **4 Dec** | **1 074** | *(provincial only)* | 629 (163+466) | 466/629 = 0.740858 | 310 (118+192) | 192/310 = 0.619355 |
| **5 Dec** | **1 019** | *(provincial only)* | 613 (158+455) | 455/613 = 0.742251 | 312 (111+201) | 201/312 = 0.644231 |

    suspect share of the isolation stock - TWELVE province-day measurements inside the cohort week
      North Kivu (six) : 0.739003+0.756267+0.757880+0.826667+0.740858+0.742251 = 4.562926
      Ituri      (six) : 0.630854+0.618919+0.628169+0.617162+0.619355+0.644231 = 3.758690
      own-week share  = (4.562926 + 3.758690) / 12 = 8.321616 / 12 = **0.693468**
      pooled with week 48's twelve (S 8.460147) over 24 province-days
                      = (8.321616 + 8.460147) / 24 = 16.781763 / 24 = **0.699240**

    mean national isolation stock, six observed cohort days
      (1 197 + 1 244 + 1 194 + 1 117 + 1 074 + 1 019) / 6 = 6 845 / 6 = **1 140.833**   (w48 1 180.0, -3.3%)
      cross-check by scaling: epicentre (NK + Ituri) stock 1 045, 1 088, 1 053, 978, 939, 925 => mean 1 004.667
        against week 48's epicentre mean 1 043.0 => -3.675% ; 1 180.0 x 0.96325 = **1 136.63**
      the two methods agree to **0.37%** (1 140.83 vs 1 136.63); the column is used

    mean daily inflow (validated suspects, 30 Nov - 5 Dec) = 3 077 / 6 = **512.833 / day** (w48 449.86) => +14.0%
    mean daily laboratory throughput (30 Nov - 5 Dec)      = 3 189 / 6 = **531.500 / day** (w48 524.14) => +1.4%

Four readings bracket the leg:

    own shares   (0.693468) : 1 140.833 x 0.693468 = 791.131 suspects
    pooled shares(0.699240) : 1 140.833 x 0.699240 = 797.716 suspects

    own shares,    validated-suspect denominator : 791.131 / 512.833 = **1.5427 d**
    pooled shares, validated-suspect denominator : 797.716 / 512.833 = **1.5555 d**
    own shares,    laboratory-throughput denom.  : 791.131 / 531.500 = **1.4885 d**
    pooled shares, laboratory-throughput denom.  : 797.716 / 531.500 = **1.5009 d**

    chosen value : 0.7 x mean(validated readings) + 0.3 x mean(laboratory readings)
                 = 0.7 x (1.5427 + 1.5555)/2 + 0.3 x (1.4885 + 1.5009)/2
                 = 0.7 x 1.549100 + 0.3 x 1.494700 = 1.084370 + 0.448410 = 1.532780  => take **1.53 d**

Prior rounds: 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → 1.20 → 1.27 → 1.31 →
1.35 → 1.50 → 1.59 → 1.78 → **1.53**. The leg shortens **−0.25 d**: the suspect stock fell 3.3% while the
validated-suspect inflow rose 14.0% and throughput 1.4%, i.e. the queue is being worked off faster. That is
consistent with Ituri's analysis queue clearing (§3.3). **Sensitivity:** using the epicentre-scaled stock
(1 136.63) instead of the column gives **1.527 d**, a difference of 0.006 d — worth under 0.001 on the case
headline.

### 3.5 Right-truncation flags, explicit

- **`anchor_date` is one day short of `current_week_ending`.** Six of seven cohort days are observed; the seventh
  (Sunday 6 December) has had a reporting opportunity by the week end but its report is not in the repo. This is
  why the two publication conventions reappear (§4.1a) and why the Sunday has to be projected for the context
  counts (§5).
- **No publication day is missing inside the observed part of the cohort week** — SitReps N°200 through N°205 all
  exist and all six days reconcile exactly with the series on both metrics.
- **Pillar coverage inside the cohort week:** the alert cascade covers **six of six** observed days (seven
  provinces on five of them); the national laboratory enumeration **six of six**; contact follow-up **six of six**;
  the Ituri burial pillar **six of six** including swab counts on all six; the North Kivu burial pillar **six of
  six** (alerts on five, swabs on four); the national isolation column **six of six** with narrative corroboration
  to the unit on two and provincial enumeration on all six.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4812): national trends should be
  interpreted cautiously given reporting delays and retrospective data reconciliation, and increases may "reflect
  retrospective data reconciliation (batch reporting) and therefore do not necessarily represent new infections or
  deaths that occurred during the reporting period", with the most recent epidemiological week of its curve shaded
  as incomplete.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete".
- **The direct onset→report measurement** (`context_summary.json` line 47366): WHO for 15 November 2026 reports
  that line-list cases by week of symptom onset declined "to 370 in week 43 and 306 in week 44, but that weeks 44
  to 46 are still incomplete because of the delay between symptom onset and reporting, **whose median is five days
  and whose 90th percentile is 14 days**". Three weeks of the onset curve were still filling in at that vintage.
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%**. Roughly one confirmed case in five
  still never acquires an onset date. Now **eighteen weeks stale** — and it is the denominator of the selection
  correction in §4.1b, so its staleness is the main uncertainty on the new case median.
- **Onset→death median 8 days** (WHO, `context_summary.json` line 28463, still the newest such figure): "a median
  interval of eight days from symptom onset to death, with almost half of deaths occurring within the first week of
  illness".
- **No WHO report covers the cohort week**, for a second consecutive round.

### 3.6 Composition of the cohort week

    deaths / cases over the six observed cohort days = 250 / 392 = 0.6378
    incremental CFR on full weeks : 49.78% (8 Nov) -> 54.07% (15 Nov) -> 52.64% (22 Nov) -> 52.08% (29 Nov)
                                    -> **63.78% on the six observed days of w50**
    cumulative CFR : 49.066% (22 Nov) -> 49.183% (29 Nov) -> **49.631% (5 Dec)**

Community-death share of confirmed deaths, national, 30 Nov – 5 Dec:

    community : 26 + 25 + 27 + 30 + 20 + 30 = 158
    total     : 40 + 40 + 47 + 49 + 31 + 43 = 250
    share     : 158 / 250 = **0.632**     (w48 0.628 ; w47 0.636 ; w46 0.579)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds, on 392 cases /
250 deaths):

    post-mortem-confirmed (community deaths)         : 158 => 158 / 392 = 0.403061  (w48 0.327083)
    confirmed alive, then died in a treatment centre :  92 =>  92 / 392 = 0.234694  (w48 0.193750)
    confirmed alive and surviving                    : 142 => 142 / 392 = 0.362245  (w48 0.479167)
                                                       (0.403061 + 0.234694 + 0.362245 = 1.000000 ✓)

**7.6 points of weight moved into the post-mortem pathway**, which is the slowest. On its own this *lengthens* the
case delay and partly offsets the shortening from §3.4 and §4.1b. Note that the prior rounds' separate
"treatment-centre" leg of 8.08 d is **retired** this round: a case confirmed alive and later dying in a treatment
centre is *reported at confirmation*, i.e. through the alive-detection pathway, not at death. The mix therefore
collapses to **post-mortem 0.403061 / alive-detected 0.596939**.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative
completeness of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**a) Publication convention — the blend returns, with a changed weight.** Because `anchor_date` (5 Dec) is one day
short of `current_week_ending` (6 Dec), the two conventions differ again:

- **(A) anchor-limited**, cut-offs 5 Dec, 12 Dec, 19 Dec, 26 Dec, 2 Jan — what a reader can verify at the cutoff;
- **(B) week-end**, cut-offs 6 Dec, 13 Dec, 20 Dec, 27 Dec, 3 Jan — what the specification defines.

Prior short-anchor rounds used **0.6 A / 0.4 B**. This round the weight is changed to **0.30 A / 0.70 B**, for two
stated reasons: the specification defines horizon 0 strictly as "reported by `current_week_ending`", which is B;
and the previous round explicitly labelled the A-premium a **vintage artefact** and advised readers to compare the
pure-B column. A 0.30 weight on A is retained, not zero, because the seventh cohort day's report is genuinely
unobserved and has to be projected. The choice is worth **+0.013 on the case headline and +0.023 on the death
headline** relative to pure B, and both pure readings are reported in §4.2/§4.3 so the effect is fully visible.

Days available (occurrence day → days to each cut-off):

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 30 Nov | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 1 Dec | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 2 Dec | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 3 Dec | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 4 Dec | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 5 Dec | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 6 Dec | (−1 ⇒ F = 0) | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

**b) The case delay distribution, rebuilt on the WHO line-list measurement.** This is the round's main
methodological change and it is set out step by step.

*Step 1 — what WHO measured.* `context_summary.json` line 47366, data as of 15 November 2026: the delay between
symptom onset and reporting in the DHIS2 line list has **median 5 days and 90th percentile 14 days**. This is
exactly the quantity this task needs — occurrence→report among reported cases — but it is computed only on cases
that *have an onset date in the line list*.

*Step 2 — the selection in its denominator.* The newest in-repo reading of onset-date completeness is **3 066 of
3 874 = 79.1%** (3 August). The cases least likely to acquire an onset date are those found post-mortem in the
community, where no patient history is taken; the alive-detected are nearly all dated. This week the mix is
**0.596939 alive-detected / 0.403061 post-mortem** (§3.6). Since the alive-detected share (59.69%) is smaller than
the onset-dated share (79.1%), **at least 79.1 − 59.69 = 19.41 points of the line list must be post-mortem cases**,
i.e. at least 19.41/40.31 = **48.1% of the post-mortem group**. The *minimum-post-mortem* assumption is the one
that makes the full-cohort delay longest, so it is adopted as the conservative choice:

    line-list composition : alive  0.596939 / 0.791 = 0.754664
                            post-mortem 0.194061 / 0.791 = 0.245336

*Step 3 — the post-mortem pathway, built from this week's measured legs.*

    onset -> death : median 8 d, F_death(7) = 0.45 (WHO, SS3.5). Tabulated:
      F_death(d) for d = 0..14 : .000 .010 .035 .085 .160 .255 .355 .450 .505 .580 .645 .700 .748 .788 .822
                   d = 15..21 : .851 .876 .897 .914 .928 .940 .950
                   d = 22..28 : .958 .965 .971 .976 .980 .984 .987
                   d = 29..34 : .989 .991 .993 .994 .995 .996
      (check: median = 7 + (.500-.450)/(.505-.450) = 7.91 ~ 8 d  ✓)
    death -> swab  : 1.1438 d (SS4.1e)    swab -> national report : 1.53 d (SS3.4)
    => shift of 1.1438 + 1.53 = 2.674 d , so F_P(d) = F_death(d - 2.67)

*Step 4 — solve for the alive-detected pathway from WHO's two percentiles.*

    F_P(5)  = F_death(2.33) = .035 + .33 x .050 = .052
    F_P(14) = F_death(11.33) = .700 + .33 x .048 = .716 -> .723 after interpolation on the finer grid
    median : 0.754664 x F_A(5) + 0.245336 x 0.052 = 0.500
             => F_A(5) = (0.500 - 0.012757) / 0.754664 = **0.6457**     (set to .643, see Step 5)
    p90    : 0.754664 x F_A(14) + 0.245336 x 0.723 = 0.900
             => F_A(14) = (0.900 - 0.177378) / 0.754664 = **0.9575**

    => the alive-detected pathway has median ~4.2 d and is ~96% complete at 14 days - i.e. the inherited
       "7.105 d onset -> swab for self-presenting cases" constant of earlier rounds is contradicted by the
       measurement and is retired.

*Step 5 — the national aggregation leg.* WHO's "reporting" is entry into the line list, which precedes appearance
in INSP's national confirmed count. The death model has used a **1.0-day provincial→national aggregation leg** in
every round; the same 1.0 d is applied to the alive-detected pathway (the post-mortem pathway already ends at the
national report by construction). So `F(d) = 0.596939 · F_A(d − 1) + 0.403061 · F_P(d)`, with

    F_A(d) for d = 0..9  : .010 .060 .160 .300 .470 .643 .760 .830 .875 .905
            d = 10..14   : .925 .938 .947 .953 .958
            d = 15..24   : .963 .967 .971 .974 .977 .979 .981 .983 .985 .987
            d = 25..34   : .988 .989 .990 .991 .992 .993 .994 .994 .995 .995
    (median of F_A = 4 + (.500-.470)/(.643-.470) = 4.17 d ; F_A(5) = .643 ; F_A(14) = .958  ✓ targets)

*Step 6 — far-tail re-taper.* The raw mixture reaches F(34) = .994, which leaves too little for genuinely very late
arrivals. The tail is re-tapered from d = 16 by the factor (.975 − .8969)/(.9942 − .8969) = **0.8027** so that
**F(34) = .975**, on: WHO's explicit batch-reporting warning; INSP's "progressive consolidation"; Haut-Uele's
3-of-13 laboratory availability; Tshopo's 11% sampling of validated suspects on 4 December; and the named security
and labour disruptions of §3.3.

**Case CDF (DRC), median 6.70 d, `π = 0.73`, F(34) = .975:**

    F(0)=.000 F(1)=.006 F(2)=.036 F(3)=.097 F(4)=.186 F(5)=.302 F(6)=.428 F(7)=.531 F(8)=.612 F(9)=.678
    F(10)=.729 F(11)=.766 F(12)=.802 F(13)=.833 F(14)=.858 F(15)=.879 F(16)=.897 F(17)=.910 F(18)=.920
    F(19)=.929 F(20)=.937 F(21)=.943 F(22)=.949 F(23)=.953 F(24)=.957 F(25)=.961 F(26)=.963 F(27)=.966
    F(28)=.968 F(29)=.969 F(30)=.971 F(31)=.972 F(32)=.973 F(33)=.974 F(34)=.975

(Worked examples: `F(5) = .596939 × F_A(4) + .403061 × F_P(5) = .596939 × .470 + .403061 × .052 = .280561 +
.020959 = .30152`; `F(10) = .596939 × .905 + .403061 × .468 = .540230 + .188633 = .72886`; `F(16) = .596939 × .963
+ .403061 × .799 = .574852 + .322046 = .89690`; `F(24) = .8969 + .8027 × (.9573 − .8969) = .8969 + .04848 =
.94538` — before the final smoothing of the last four increments to .972/.973/.974/.975. Median:
`6 + (.500 − .428)/(.531 − .428) = 6 + .072/.103 = **6.699 d**`. Increments rise .006, .030, .061, .089, .116,
.127 to the mode at d = 6, then fall .103, .081, .066, .051, .037, .036, .030, .025, .021, .018, .013, .011, .009,
.008, .006, .006, .004, .004, .004, .003, .002, .002, .002, .002, .001, .001, .001, .001 — monotone
non-increasing ✓.)

**Round-on-round:** the median falls **8.895 → 6.70 d**. Decomposition, by hand:

    (i) retiring the un-measured 7.105-d self-presentation leg and the 8.08-d treatment-centre leg in favour of
        the WHO-calibrated alive pathway (median 4.17 d + 1.0 d aggregation)        : about -2.9 d
    (ii) the laboratory/isolation leg 1.78 -> 1.53 d, at weight 1 in the P pathway  : -0.25 x 0.403 = -0.10 d
    (iii) the death->swab leg 1.087 -> 1.144 d, at weight 0.403                      : +0.02 d
    (iv) 7.6 points of weight moving into the slower post-mortem pathway             : about +0.8 d
    net : about -2.2 d   (8.895 - 6.70 = 2.195)  ✓

**c) `π`.** `π_cases = 0.73` (**held**) and `π_deaths = 0.86` (**raised from 0.85**).

`π_cases` held at 0.73:

- For a *rise*: national sample volume **+1.55%** on the matched Mon–Fri window with positivity **−2.61 points**;
  Ituri's samples "received and tested" on **five of six days** against a 65-sample queue a week earlier; **zero
  unverified alerts and zero uninvestigated suspects on all six days** with seven provinces on five of them and
  **North Kivu transmitting on all six**; the day's laboratory positives equalling the day's confirmations **6 of
  6**; **zero revision on both metrics on all six days**; contact follow-up **+1.07 points** at a flat workload;
  transfer rate **+0.8 points to 50.11%**; **no newly affected health zone**; point-of-entry screening 95–97% in
  the two provinces carrying 96.2% of the week's cases, with intercepted bodies swabbed and secured on 2 and
  5 December.
- For a *fall*: the **incremental CFR at 63.8%**, far outside its autumn band, i.e. deaths running well ahead of
  cases; North Kivu leaving **86 and 102 received samples unanalysed on 2 and 3 December**; **3 of Haut-Uele's 13
  laboratories functional on 3 December**; **Tshopo sampling 2 of 19 validated suspects on 4 December with no swab
  from death alerts**; the **5 December spike** (90 confirmations on only 443 samples, 20.3% positivity), which
  looks like a within-week catch-up rather than a clean day; the named security and labour disruptions; and **no
  WHO report covering the cohort week**.
- The judgement: the process evidence improved on almost every measurable leg, which would support a raise to 0.74;
  but the CFR diagnostic deteriorated sharply and the 5 December irregularity is unexplained. **Held at 0.73.**
  Sequence: 0.74 → 0.72 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74 → 0.73 → **0.73**.

`π_deaths` raised to 0.86:

    up   : Ituri swab coverage **31.2% -> 56.6%**, reversing three consecutive falls, with 65, 71, 47 and 48 bodies
           swabbed on four of six days; North Kivu **65.2% -> 88.8%** against alerts and **79.1% -> 97.5%** against
           burials; death-weighted national post-mortem coverage **0.672 -> 0.710 (+3.8 points)**; zero death-side
           revision for a second week; the alert cascade complete and at zero queue with North Kivu present on all
           six days; intercepted bodies at the Ituri control points swabbed and secured on 2 and 5 December
    down : North Kivu's postponed-burial stock **65 (2 Dec) -> 86 (4 Dec) -> 87 (5 Dec)** against ~28 a week
           earlier; two bodies at Kyondo and Mabalako and one on 1 December neither swabbed nor secured; Ituri's
           **19 securing failures (23%) on 3 December and 13 (19%) on 5 December**; Tshopo's 12 burial alerts of
           4 December with no intervention or swab; the Ituri **493-death allocation block** with no reading after
           20 November; no WHO burial-completion figure for the cohort week
    net  : a 3.8-point coverage rise is 0.63 of a notch on the established mapping; the offsetting items are real
           but concern *timing* rather than *eventual completeness*, and timing is handled in the CDF, not in pi.
           **Raised one notch to 0.86.**

Implied true CFR = 49.631% × 0.73 / 0.86 = **42.13%** (prior rounds 42.24%, 42.74%, 42.53%, 42.44%, 42.44%, 40.8%,
41.9%, 42.0%, 41.5%, 41.5%, 41.5%, 40.8%, 41.6%, 41.0%, 41.6%, 41.5%, 41.7%). This is **0.13 points above the
historical band (40.8–42.0%)**, the closest it has been for several rounds and 0.11 points better than last round.
Flagged as uncertainty 6.

**d) Within-week occurrence weights — uniform, with the sensitivity stated.**

    w_d = 1/7 = 0.1428571 for each of the seven days ; S = 7 x 0.1428571 = 1.000000 ✓

*Cases, under the falling week-on-week reading* (daily factor 0.920833^(1/7):
ln 0.920833 = −0.0824756, /7 = −0.0117822, exp = 0.9882869):

    powers (Mon..Sun) 1, .9882869, .9767110, .9652708, .9539646, .9427910, .9317483 ; S = 6.7587726
    normalised w = (.1479563, .1462232, .1445106, .1428184, .1411456, .1394924, .1378585)
    blended F at h=0 per day (0.30 A + 0.70 B) = (.3902, .2672, .1593, .0787, .0270, .0042, .0000)
    S w F = .0577326+.0390708+.0230205+.0112398+.0038109+.0005859+0 = 0.1354605
    against 0.1323714 uniform => x pi 0.73 => the case headline would FALL by **0.002**

*Deaths, under the rising week-on-week reading* (daily factor 1.108^(1/7): ln 1.108 = 0.1025566, /7 = 0.0146509,
exp = 1.0147587):

    normalised w = (.1366558, .1386728, .1407193, .1427961, .1449034, .1470420, .1492115)
    blended F at h=0 per day = (.5897, .5342, .4550, .3432, .2260, .1123, .0301)
    S w F = .0805879+.0740790+.0640273+.0490077+.0327482+.0165128+.0044913 = 0.3214542
    against 0.3272143 uniform => x pi 0.86 => the death headline would RISE by **0.005**

For cases the 21-day reading is ~flat, so the two readings bracket zero and uniform stands. **For deaths both
readings say rising**, so uniform genuinely understates the headline by about 0.005; rather than shift the median,
this is absorbed into a slightly wider upper tail (§4.4).

**e) Death CDF.** For deaths the occurrence event (the death) *is* the ascertainment trigger for ~63.2% of them,
and near-simultaneous for the treatment-centre fraction:

    death -> swab = 1.1438 d, a death-weighted provincial blend (Ituri 0.360, North Kivu 0.604, others 0.036).
    Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% => 1.4 d ; ~84% => 1.0 d, so slope =
    (1.0 - 1.4)/(0.84 - 0.549) = **-1.374570 d per unit coverage**.
      Ituri      , coverage 0.44 : 1.4 + 1.374570 x (0.549 - 0.44) = 1.4 + 0.149828 = **1.549828 d**  (w48 1.6735)
      North Kivu                 : pooled burial queue 0.50985 + deferred-swab allowance 0.00683
                                   + the same 0.37 d of same-day handling => **0.886680 d**           (w48 0.72)
      others     , coverage 0.55 : 1.4 - 1.374570 x 0.001 = **1.398625 d**
      blend : 0.360 x 1.549828 + 0.604 x 0.886680 + 0.036 x 1.398625
            = 0.557938 + 0.535555 + 0.050350 = 1.143843  => take **1.1438 d**   [week 48: 1.0866 d]

    core mean = 0.632 x (1.1438 swab + 1.53 lab + 1.0 provincial aggregation) + 0.368 x 1.80
              = 0.632 x 3.6738 + 0.368 x 1.80 = 2.321842 + 0.662400 = **2.984242 d**   (week 48: 3.097825)
    median = core mean + the +1.20 d offset used in the last fourteen rounds = **4.184242 d**  (w48 4.2978)

The prior round's death CDF is time-*dilated* by 4.184242/4.297825 = 0.973574, i.e. `F_new(d) = F_old(1.027135 d)`,
with the tail from d = 21 re-smoothed and **F(34) cut from the dilated .946 to .945** for the North Kivu
postponement stock:

    F(0)=.043 F(1)=.142 F(2)=.262 F(3)=.378 F(4)=.488 F(5)=.554 F(6)=.605 F(7)=.651 F(8)=.690 F(9)=.723
    F(10)=.752 F(11)=.776 F(12)=.797 F(13)=.815 F(14)=.831 F(15)=.845 F(16)=.858 F(17)=.870 F(18)=.880
    F(19)=.889 F(20)=.897 F(21)=.904 F(22)=.910 F(23)=.915 F(24)=.919 F(25)=.923 F(26)=.927 F(27)=.930
    F(28)=.933 F(29)=.936 F(30)=.938 F(31)=.940 F(32)=.942 F(33)=.944 F(34)=.945

(Worked examples of the dilation: `F_new(2) = F_old(2.054270) = .256 + .054270 × (.369 − .256) = .26213 → .262`;
`F_new(10) = F_old(10.271350) = .745 + .271350 × (.769 − .745) = .75151 → .752`;
`F_new(20) = F_old(20.542700) = .893 + .542700 × (.900 − .893) = .89680 → .897`.
Median check: `4 + (.500 − .488)/(.554 − .488) = 4 + .012/.066 = **4.182 d**` against the 4.1842-d target — a
0.0024-d residual. Mode at d = 2, peak increment .120; increments after the mode .116, .110, .066, .051, .046,
.039, .033, .029, .024, .021, .018, .016, .014, .013, .012, .010, .009, .008, .007, .006, .005, .004, .004, .004,
.003, .003, .003, .002, .002, .002, .002, .001 — monotone non-increasing ✓, giving F(34) = **.945** against **.975**
for cases.)

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7, convention blend 0.30 A + 0.70 B:

    (A) h=0 (d = 5,4,3,2,1,0,-) : .302+.186+.097+.036+.006+.000+.000 = 0.627 => 0.0895714
        +1  (d = 12..6)         : .802+.766+.729+.678+.612+.531+.428 = 4.546 => 0.6494286
        +2  (d = 19..13)        : .929+.920+.910+.897+.879+.858+.833 = 6.226 => 0.8894286
        +3  (d = 26..20)        : .963+.961+.957+.953+.949+.943+.937 = 6.663 => 0.9518571
        +4  (d = 33..27)        : .974+.973+.972+.971+.969+.968+.966 = 6.793 => 0.9704286
    (B) h=0 (d = 6..0)          : .428+.302+.186+.097+.036+.006+.000 = 1.055 => 0.1507143
        +1  (d = 13..7)         : .833+.802+.766+.729+.678+.612+.531 = 4.951 => 0.7072857
        +2  (d = 20..14)        : .937+.929+.920+.910+.897+.879+.858 = 6.330 => 0.9042857
        +3  (d = 27..21)        : .966+.963+.961+.957+.953+.949+.943 = 6.692 => 0.9560000
        +4  (d = 34..28)        : .975+.974+.973+.972+.971+.969+.968 = 6.802 => 0.9717143

    blend 0.30 A + 0.70 B
      h=0 : 0.30 x .0895714 + 0.70 x .1507143 = .0268714 + .1055000 = **0.1323714**
      +1  : 0.30 x .6494286 + 0.70 x .7072857 = .1948286 + .4951000 = **0.6899286**
      +2  : 0.30 x .8894286 + 0.70 x .9042857 = .2668286 + .6330000 = **0.8998286**
      +3  : 0.30 x .9518571 + 0.70 x .9560000 = .2855571 + .6692000 = **0.9547571**
      +4  : 0.30 x .9704286 + 0.70 x .9717143 = .2911286 + .6802000 = **0.9713286**

Multiply by `π = 0.73` to get cumulative completeness of the cohort:

    h=0 : 0.1323714 x .73 = 0.0966311  => unreported = 1 - 0.0966311 = **0.903**
    +1  : 0.6899286 x .73 = 0.5036479
    +2  : 0.8998286 x .73 = 0.6568749
    +3  : 0.9547571 x .73 = 0.6969727
    +4  : 0.9713286 x .73 = 0.7090699

    still : +1 1 - 0.5036479 = 0.4963521 -> **0.496**   +2 1 - 0.6568749 = 0.3431251 -> **0.343**
            +3 1 - 0.6969727 = 0.3030273 -> **0.303**   +4 1 - 0.7090699 = 0.2909301 -> **0.291**
    late  : +1 0.903 - 0.496 = **0.407**  (model 0.40702)   +2 0.496 - 0.343 = **0.153**  (model 0.15323)
            +3 0.343 - 0.303 = **0.040**  (model 0.04010)   +4 0.303 - 0.291 = **0.012**  (model 0.01210)
    S late = 0.407 + 0.153 + 0.040 + 0.012 = **0.612** ; 0.903 - 0.612 = **0.291** = still_+4 ✓

Of the 0.291: `1 − π = 0.270` is the permanent component and ≈**0.021** is still in the pipeline beyond four weeks
(week 48: 0.033).

**Round-on-round, like for like.** Pure week-end (B) readings: last round **0.900**, this round
`1 − 0.1507143 × 0.73` = **0.890** ⇒ **−0.010**. Pure anchor-limited (A): **0.935**. The printed blend is
**0.903**. The headline barely moved because the new CDF is *slower* at very short lags (F(0) = .000 against .012,
F(1) = .006 against .034, F(2) = .036 against .071 — a case cannot plausibly reach the national count on the day
of onset) and *much faster* from d = 4 upward (.302 against .238 at d = 5, .428 against .303 at d = 6). Over the
0–6-day window those nearly cancel. **The change shows up at +1 and +2 instead:** `still_+1` 0.597 → 0.496 and
`still_+2` 0.410 → 0.343.

### 4.3 Worked arithmetic — DRC deaths

    (A) h=0 (d = 5,4,3,2,1,0,-) : .554+.488+.378+.262+.142+.043+.000 = 1.867 => 0.2667143
        +1  (d = 12..6)         : .797+.776+.752+.723+.690+.651+.605 = 4.994 => 0.7134286
        +2  (d = 19..13)        : .889+.880+.870+.858+.845+.831+.815 = 5.988 => 0.8554286
        +3  (d = 26..20)        : .927+.923+.919+.915+.910+.904+.897 = 6.395 => 0.9135714
        +4  (d = 33..27)        : .944+.942+.940+.938+.936+.933+.930 = 6.563 => 0.9375714
    (B) h=0 (d = 6..0)          : .605+.554+.488+.378+.262+.142+.043 = 2.472 => 0.3531429
        +1  (d = 13..7)         : .815+.797+.776+.752+.723+.690+.651 = 5.204 => 0.7434286
        +2  (d = 20..14)        : .897+.889+.880+.870+.858+.845+.831 = 6.070 => 0.8671429
        +3  (d = 27..21)        : .930+.927+.923+.919+.915+.910+.904 = 6.428 => 0.9182857
        +4  (d = 34..28)        : .945+.944+.942+.940+.938+.936+.933 = 6.578 => 0.9397143

    blend 0.30 A + 0.70 B
      h=0 : .0800143 + .2472000 = **0.3272143**      +1 : .2140286 + .5204000 = **0.7344286**
      +2  : .2566286 + .6070000 = **0.8636286**      +3 : .2740714 + .6428000 = **0.9168714**
      +4  : .2812714 + .6578000 = **0.9390714**

Multiply by `π = 0.86`:

    h=0 : 0.3272143 x .86 = 0.2814043  => unreported = 1 - 0.2814043 = **0.719**
    +1  : 0.7344286 x .86 = 0.6316086
    +2  : 0.8636286 x .86 = 0.7427206
    +3  : 0.9168714 x .86 = 0.7885094
    +4  : 0.9390714 x .86 = 0.8076014

    still : +1 1 - 0.6316086 = 0.3683914 -> **0.368**   +2 1 - 0.7427206 = 0.2572794 -> **0.257**
            +3 1 - 0.7885094 = 0.2114906 -> **0.211**   +4 1 - 0.8076014 = 0.1923986 -> **0.192**
    late  : +1 0.719 - 0.368 = **0.351**  (model 0.35021)   +2 0.368 - 0.257 = **0.111**  (model 0.11111)
            +3 0.257 - 0.211 = **0.046**  (model 0.04579)   +4 0.211 - 0.192 = **0.019**  (model 0.01909)
    S late = 0.351 + 0.111 + 0.046 + 0.019 = **0.527** ; 0.719 - 0.527 = **0.192** = still_+4 ✓

Of the 0.192: 0.140 permanent (`1 − π`) + ≈**0.052** slow pipeline (week 48: 0.053). Like-for-like: pure week-end
gives `1 − 0.3531429 × 0.86` = **0.696** against last round's 0.705 ⇒ **−0.009**; pure anchor-limited gives
**0.771**; the printed blend is **0.719**.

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
right tail (alert verification, analysis-queue clearance, burial carry-over, provincial harmonisation, strikes and
insecurity). Assuming them comonotone would artificially narrow the late bars.

**Median profile** (the late bars divided by `U`):

    cases  : c = (0.450720, 0.169435, 0.044297, 0.013289) , S = 0.677741 , residual share s4 = 0.322259
             check 0.903 x (.4507, .1694, .0443, .0133, .3223) = (0.407, 0.153, 0.040, 0.012, 0.291) ✓
             cumulative residual shares s = (0.549280, 0.379845, 0.335548, 0.322259)
    deaths : c = (0.488178, 0.154381, 0.063978, 0.026426) , S = 0.732963 , residual share s4 = 0.267037
             check 0.719 x (.4882, .1544, .0640, .0264, .2670) = (0.351, 0.111, 0.046, 0.019, 0.192) ✓
             cumulative residual shares s = (0.511822, 0.357441, 0.293463, 0.267037)

The case `c1` rose sharply (0.3367 → 0.4507): the delay distribution's bulk now sits inside the first catch-up
week, which is the whole point of the WHO-calibrated rebuild.

**Fast / slow speed scenarios** (5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.590, 0.185, 0.035, 0.011) , s = (0.410, 0.225, 0.190, 0.179)
           SLOW : c = (0.320, 0.160, 0.065, 0.022) , s = (0.680, 0.520, 0.455, 0.433)
    deaths FAST : c = (0.620, 0.140, 0.045, 0.017) , s = (0.380, 0.240, 0.195, 0.178)
           SLOW : c = (0.360, 0.158, 0.085, 0.038) , s = (0.640, 0.482, 0.397, 0.359)

The case FAST corner rests on: **zero unverified alerts and zero uninvestigated suspects on six of six days for a
third consecutive week**, with North Kivu transmitting on all six; **Ituri's analysis queue clear on five of six
days**; the day's laboratory positives equalling the day's confirmations **6 of 6**; **zero revision on both
metrics**; contact follow-up up ~1 point at a flat workload; and no newly affected health zone. The case SLOW
corner is real because of **North Kivu's 86- and 102-sample unanalysed stocks on 2–3 December**, **Haut-Uele's
3 of 13 functional laboratories**, **Tshopo's 2-of-19 sampling with no swab from death alerts on 4 December**, the
unexplained **5 December spike**, the **Beni pay demonstration, the Ngongolio sabotage attempt, the Tshopo security
incidents and arrests and the Masereka strike**, and the **absence of any WHO report covering the cohort week**.

The death corners widen slightly relative to last round on the *timing* side: the SLOW corner rests on the
**87-body postponement stock at the end of 5 December** (65 → 86 → 87 across the week), **Ituri's 19 and 13
securing failures (23% and 19%)**, the **unsecured and not-swabbed bodies of 1 and 4 December**, **Tshopo's 12
burial alerts with no intervention on 4 December**, and the **Ituri 493-death allocation block with no reading
after 20 November**. The FAST corner is supported by Ituri's coverage nearly doubling and North Kivu reaching
97.5% against burials carried out.

Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.300, 0.615], `c2` to
[0.138, 0.225], `c3` to [0.028, 0.085], `c4` to [0.008, 0.029], `s1`…`s4` to [0.385, 0.705], [0.205, 0.560],
[0.172, 0.495], [0.162, 0.470]; death `c1` to [0.340, 0.650], `c2` to [0.128, 0.200], `c3` to [0.038, 0.098],
`c4` to [0.014, 0.044], `s1`…`s4` to [0.355, 0.665], [0.222, 0.510], [0.180, 0.425], [0.165, 0.388].

**Level ranges.** The corners are derived by re-dilating each CDF to a faster and a slower median and recomputing
the blended `C0 = Σ w F` by hand:

    cases : median 6.70 +/- ~1.5 d
      at 5.3 d (dilate 0.791045) : blended day values (.54318, .41547, .26665, .13774, .05194, .00975, 0)
                                   S = 1.42473 => C0 = 0.2035329
      at 8.2 d (dilate 1.223881) : blended day values (.26225, .17340, .10368, .05197, .01898, .00343, 0)
                                   S = 0.61371 => C0 = 0.0876729
      pi in [0.66, 0.80]
      fast/complete corner : 1 - 0.80 x 0.20353 = **0.837** ; slow corner : 1 - 0.66 x 0.08767 = **0.942**
      widened to **[0.830, 0.955]** to carry the joint tails, the 0.045-wide spread between the two publication
      conventions (pure A 0.935, pure B 0.890), the growth-weighting sensitivity, the loss of the external WHO
      cross-check, the unexplained 5 December spike, and the fact that the whole delay-shape rebuild rests on a
      single three-week-old WHO reading

    deaths : median 4.18 +/- ~1.3 d
      at 2.9 d (dilate 0.693448) : blended day values (.69583, .63939, .56809, .46604, .31371, .14944, .03010)
                                   S = 2.86260 => C0 = 0.4089429
      at 5.5 d (dilate 1.315160) : blended day values (.50743, .44111, .35618, .26757, .17862, .09570, .03010)
                                   S = 1.87671 => C0 = 0.2680986
      pi in [0.78, 0.93]
      corners : 1 - 0.93 x 0.40894 = **0.620** and 1 - 0.78 x 0.26810 = **0.791**
      widened to **[0.605, 0.805]** for the unresolved 38-point gap between Ituri's daily swab coverage (56.6%)
      and WHO's last weekly completion figure for the same province (94.6%, week 46), the 493-death allocation
      block, the convention spread (pure A 0.771, pure B 0.696), and the +0.005 rising-growth weighting bias of
      SS4.1d, which is why the upper side is stretched a little more than the lower

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors the log-spreads are
combined in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)` this is done directly
on the log-ratios:

    L(U_cases)  : down ln(0.903/0.830) = ln(1.0879518) = 0.0842968 ; up ln(0.955/0.903) = ln(1.0575859) = 0.0559888
    L(U_deaths) : down ln(0.719/0.605) = ln(1.1884298) = 0.1726331 ; up ln(0.805/0.719) = ln(1.1196106) = 0.1129809

    lo90 = median x exp(-sqrt(L_U,down^2 + L_x,down^2))   hi90 = median x exp(+sqrt(L_U,up^2 + L_x,up^2))

Worked example, **case `late_+1`**: median 0.407.

    L_c,down = ln(0.450720/0.300) = ln(1.502400) = 0.4070638
    L_c,up   = ln(0.615/0.450720) = ln(1.364484) = 0.3107763
    L_down   = sqrt(0.0842968^2 + 0.4070638^2) = sqrt(0.0071060 + 0.1657009) = sqrt(0.1728069) = 0.4157005
    L_up     = sqrt(0.0559888^2 + 0.3107763^2) = sqrt(0.0031348 + 0.0965819) = sqrt(0.0997167) = 0.3157794
    lo90 = 0.407 x e^(-0.4157005) = 0.407 x 0.659878 = **0.269**
    hi90 = 0.407 x e^(+0.3157794) = 0.407 x 1.371326 = **0.558**

Worked example, **death `still_+4`**: median 0.192.

    L_s,down = ln(0.267037/0.165) = ln(1.618406) = 0.4814418 ; L_s,up = ln(0.388/0.267037) = ln(1.452980) = 0.3736165
    L_down   = sqrt(0.1726331^2 + 0.4814418^2) = sqrt(0.0298022 + 0.2317862) = sqrt(0.2615884) = 0.5114571
    L_up     = sqrt(0.1129809^2 + 0.3736165^2) = sqrt(0.0127647 + 0.1395893) = sqrt(0.1523540) = 0.3903255
    lo90 = 0.192 x e^(-0.5114571) = 0.192 x 0.599622 = **0.115**
    hi90 = 0.192 x e^(+0.3903255) = 0.192 x 1.477462 = **0.284**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.830 | 0.903 | 0.955 |
| cases | late +1 / +2 / +3 / +4 | 0.269 / 0.122 / 0.025 / 0.007 | 0.407 / 0.153 / 0.040 / 0.012 | 0.558 / 0.204 / 0.077 / 0.026 |
| cases | still +1 / +2 / +3 / +4 | 0.344 / 0.184 / 0.154 / 0.146 | 0.496 / 0.343 / 0.303 / 0.291 | 0.641 / 0.508 / 0.449 / 0.426 |
| deaths | unreported_this_week | 0.605 | 0.719 | 0.805 |
| deaths | late +1 / +2 / +3 / +4 | 0.235 / 0.086 / 0.027 / 0.010 | 0.351 / 0.111 / 0.046 / 0.019 | 0.478 / 0.147 / 0.072 / 0.032 |
| deaths | still +1 / +2 / +3 / +4 | 0.246 / 0.155 / 0.126 / 0.115 | 0.368 / 0.257 / 0.211 / 0.192 | 0.489 / 0.373 / 0.311 / 0.284 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on
the standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median - w_X x (median - lo90)      hi_X = median + w_X x (hi90 - median)

e.g. case `unreported_this_week`: median − lo90 = 0.073, hi90 − median = 0.052, so
lo50 = 0.903 − 0.4100 × 0.073 = 0.873 and hi50 = 0.903 + 0.4100 × 0.052 = 0.924; every other CSV cell is the same
two multiplications, rounded half-up to three decimals. Quantiles do not add, so the identities hold exactly only
on the underlying paths and approximately for the medians (they hold exactly for the medians here by construction,
§4.2/§4.3); the non-increasing-in-k and `≤ unreported_this_week` conditions were checked cell by cell across all 19
quantile levels (§7). Because each column is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k
(and likewise on the high side), monotonicity at the two endpoints implies it at every intermediate level.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.719) than for cases (0.903) because for ~63.2% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.53-day laboratory leg + a 1-day aggregation
leg) and for the other ~36.8% the death occurs inside a treatment centre and is known essentially at once, whereas
a case's occurrence date is symptom onset, ~6.7 days before it reaches the national count. But *relative to what is
still missing*, death attribution drags longer: once the permanent floor is removed, **0.052 of the 0.192 death
residual (27%)** is live pipeline against **0.021 of the 0.291 case residual (7%)**, and the death CDF reaches only
0.945 at 34 days against 0.975 for cases. The forcing evidence this round is North Kivu's 87-body postponement
stock, Ituri's 19 and 13 securing failures on two days, Tshopo's 12 unworked burial alerts of 4 December, and the
**493-death Ituri allocation block** with no reading since 20 November.

---

## 5. Implied late counts (context only — NOT a count forecast)

Sunday 6 December is unobserved, so the week's report is projected from the realised Sunday-to-Mon–Fri-mean ratios
of the last three complete weeks (all computed from the CSV):

    Sunday / Mon-Fri mean, cases  : 15 Nov 56/65.2 = 0.859 ; 22 Nov 65/66.0 = 0.985 ; 29 Nov 48/73.6 = 0.652
                                    mean = **0.832**
    Sunday / Mon-Fri mean, deaths : 15 Nov 25/35.6 = 0.702 ; 22 Nov 22/36.4 = 0.604 ; 29 Nov 26/38.6 = 0.673
                                    mean = **0.660**
    week 50 Mon-Fri means : cases 302/5 = 60.4 ; deaths 207/5 = 41.4
    => Sunday 6 Dec ~ 0.832 x 60.4 = 50.3 ~ **50 cases** and 0.660 x 41.4 = 27.3 ~ **27 deaths**
    => week ending 6 Dec ~ **442 confirmed cases** and **277 confirmed deaths**

(The Saturday 5 December reading is flagged, not smoothed: at 90 cases it is **1.49×** the Mon–Fri mean, against
Saturday ratios of 0.92, 0.89 and 0.87 in the three previous weeks, and it came on the *lowest* sample volume of
the week. It is treated as a within-week catch-up and feeds the case SLOW corner and uncertainty 3.)

**Cases.** Weekly absolute delay PMF `q = (0.0966, 0.4070, 0.1533, 0.0401, 0.0121, ≈0.0209 beyond)`; `Σ q = 0.730 =
π` ✓. Deconvolution `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series:

    g = 0.920833 (INSP week on week): g^-k = 1, 1.085972, 1.179335, 1.280710, 1.390794, 1.510349
        S q_k g^-k = .09663 + .44199 + .18079 + .05136 + .01683 + .03152 = 0.81912 => N ~ 442/0.81912 = 540
    g = 1.000971 (21-day equivalent) : S q_k g^-k = 0.72895                        => N ~ 442/0.72895 = 606
    geometric-mean g = sqrt(0.920833 x 1.000971) = 0.960066 : S = 0.77202          => N ~ 442/0.77202 = 573

    => central **N_cases(30 Nov - 6 Dec) ~ 570**, plausible range **540-610**.

| DRC cases | fraction | ≈ count (N ≈ 570) |
|---|---|---|
| in this week's report | 0.097 | ~55 |
| late at +1 (w/e 13 Dec) | 0.407 | ~232 |
| late at +2 (w/e 20 Dec) | 0.153 | ~87 |
| late at +3 (w/e 27 Dec) | 0.040 | ~23 |
| late at +4 (w/e 3 Jan) | 0.012 | ~7 |
| **still missing after +4** | **0.291** | **~166** (~154 permanent + ~12 pipeline) |

Sum check: 55 + 232 + 87 + 23 + 7 + 166 = 570 ✓. The week's *report* carries ~442 confirmations while only ~55 of
them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is the
whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.2814, 0.3502, 0.1111, 0.0458, 0.0191, ≈0.0524 beyond)`; `Σ q = 0.860 = π` ✓. `Report_t = 277`.

    g = 1.108 (week on week)        : S q_k g^-k = 0.76568  => N ~ 277/0.76568 = 362
    g = 1.027560 (21-day equivalent): S q_k g^-k = 0.83247  => N ~ 277/0.83247 = 333
    geometric-mean g = 1.067043     : S = 0.79749           => N ~ 277/0.79749 = 347
    Cross-check via the ascertainment-corrected CFR: 42.13% applied to a cohort roughly one week earlier
    (week 48 re-solved with this round's q and g_geo for cases: 480/0.77202 ~ 622) gives 0.4213 x 622 ~ 262.
    Take **N_deaths ~ 340 (range 290-365)** and treat the 262-vs-362 spread as real.

Then on-time ~96; late +1 ~119, +2 ~38, +3 ~16, +4 ~6 (~179 late in total); still missing after +4 ~65
(~48 permanent + ~17 pipeline). Sum check: 96 + 119 + 38 + 16 + 6 + 65 = 340 ✓. The fractions in the CSV do **not**
depend on this column.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-12-01, cohort week 48) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "There is **no published aggregate turnaround time**, and none was sought" (uncertainty 10); the case delay was built from a pathway sum with an un-measured **7.105-d onset→swab leg for self-presenting cases**, giving median **8.895 d** | `context_summary.json` line 47366 carries WHO's direct line-list reading for 15 November: **onset→report median 5 days, 90th percentile 14 days**. That contradicts the 7.105-d constant: with a 40% post-mortem share, a 5-day overall median requires the alive pathway to be ~64% complete at 5 days | the case CDF is **rebuilt on the measurement** with a selection correction for the ~21% of confirmed cases lacking an onset date and a 1-day aggregation leg; the case median falls to **6.70 d** and `still_+1` from 0.597 to 0.496. This is the round's largest change and it is flagged as uncertainty 1 |
| "`π_cases` **cut to 0.73** on testing volume −14.9% with positivity +3.22 points, and a 65-sample Ituri laboratory queue" | the testing signal **reversed**: matched Mon–Fri volume **+1.55%** with positivity **−2.61 points**, and **Ituri was "received and tested" on five of six days**. But the incremental CFR jumped to **63.8%** | `π_cases` **held at 0.73**, not raised: the process evidence supports a raise, the CFR diagnostic does not, and they are treated as offsetting |
| "`π_deaths` **held at 0.85**; Ituri's eventual coverage cut to **0.35** after a third consecutive fall; North Kivu raised to 0.87; death-weighted coverage 0.672" | **Ituri's coverage nearly doubled to 56.6%** — far above the 0.35 setting and above the 0.28–0.50 range the prior called plausible, so **0.35 was too low**; North Kivu rose again to 88.8% against alerts, so **0.87 was if anything too low** | Ituri raised to **0.44** on the same 50/50 damping rule; North Kivu to **0.88**; others held at 0.55. Death-weighted coverage **0.672 → 0.710**; `π_deaths` **raised to 0.86** |
| "The laboratory/isolation leg lengthens to **1.78 d**; the queue is being worked off more slowly; a named epicentre backlog reappeared (65 of Ituri's 231 samples)" | the Ituri queue **cleared**; validated-suspect inflow **+14.0%**, throughput +1.4%, stock −3.3% | the leg **shortens to 1.53 d**. The prior's diagnosis (a transient Ituri queue) is confirmed; the queue moved to North Kivu on 2–3 December and cleared by 4–5 December |
| "The NK death→swab queue is **0.72 d** on a pooled postponement stock of 21.0/day" | the North Kivu postponement stock **tripled**: 65 (2 Dec), 86 (4 Dec), 87 (5 Dec), pooling to 35.6/day over four weeks | the NK leg lengthens to **0.887 d** and the blended death→swab leg to **1.1438 d**, so the death CDF shortens only 4.298 → 4.182 d despite much better coverage. Coverage (→ `π`) and timing (→ CDF) are deliberately separated |
| "Zero revision on both metrics, on all seven days; the alert pipeline held at zero with seven provinces reporting but **North Kivu did not transmit on 28 November**" | **zero revision again on all six observed days**; the queue zero again on 6 of 6; **North Kivu transmitted on all six days**, though Sud-Ubangi missed 30 November | the case FAST corner is pushed a little further (`c1` hi 0.490 → 0.615, mostly a consequence of the faster CDF); the far tail is still **not** raised, because one province remains absent from the cascade |
| "The anchor is flush; A and B coincide; the blend collapses" and (uncertainty 2) "the round-on-round move is almost entirely a **vintage artefact**" | the anchor is **one day short again**, so A and B diverge by 0.045 (cases) and 0.075 (deaths) | the blend returns but its weight is **changed from 0.6/0.4 to 0.30/0.70**, following the prior's own advice to treat the A-premium as an artefact and the spec's definition of horizon 0 on `current_week_ending`. Both pure readings are printed |
| "One newly affected health zone (Kibirizi), 68 → 69 of 178" | **no new zone all week**; 69 of 178 (38.8%) and 249 of 3 104 health areas repeated verbatim ahead of every SitRep N°200–205 | the geographic-expansion argument is **removed** from the case SLOW corner; its place is taken by the 5 December spike and the named security/labour disruptions |
| "**WHO ESR 27** (15 November) is the newest; the cohort week has no independent cross-check" | **still ESR 27**; now three weeks stale | both level intervals stay wide; the case band is widened slightly further (0.100 → 0.125) because the delay rebuild rests on that same stale report |
| "The Ituri **493-death allocation block** is static at 16 October, 12 November and 20 November" | **no newer reading**; 20 November remains the latest | unchanged: retained as a tail risk feeding the death SLOW corner and the far-tail cut |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and — as WHO states explicitly — retrospective additions
enter only the cumulative totals, so the occurrence-week cohort's fill-in is not visible in the repo at any lag.
Everything scoreable above tests the *inputs* (revision behaviour, testing direction, queue size, swab coverage and
carry-over, the isolation convention, the week-end ratios, the external cross-check), not the estimate itself. The
one genuinely new check this round is WHO's own measured delay, which contradicted an inherited model constant —
exactly the kind of correction the scoring step exists for. That is uncertainty 1 and it dominates.

### 6.1 Main uncertainties

1. **The case-delay rebuild rests on a single, three-week-stale sentence.** WHO's median-5 / p90-14 reading is for
   15 November and is computed only on line-list cases with an onset date. The correction for the missing ~21%
   uses the **3 August** completeness figure (79.1%), now eighteen weeks old, and the *most conservative* feasible
   split of post-mortem cases into the line list (48.1% of them). If onset-dating has improved since August — as
   the maturing response makes likely — the true full-cohort median is closer to WHO's 5 d + 1 d aggregation = 6 d,
   and the headline would be ~0.01 lower with a still faster `+1` bar. If instead the line list is almost entirely
   alive-detected cases, the full-cohort median could be back near 8 d. The 90% level band is widened to carry
   this.
2. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*
   week cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is essentially
   not revised (§3.2) and was zero-revision on all twelve metric-days this round. If the cohort were defined by
   notification date — what INSP actually tabulates — horizon-0 truncation would collapse to the aggregation leg
   alone (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched towards that reading
   (cases lo90 0.830, deaths lo90 0.605) but not all the way.
3. **The 5 December spike is unexplained.** 90 confirmations — the largest daily count of the series — on the
   *lowest* sample volume of the week (443) at 20.3% positivity, with Ituri contributing 43 (Mangala alone 14) on
   253 samples at 26.9% positivity for new samples. Either a genuine cluster or a release of results held earlier
   in the week; the repo does not distinguish them. If it is a release, the week's 392 confirmations overstate the
   week's own occurrence cohort and the headline is understated.
4. **The Ituri swab-coverage reversal is the round's biggest judgment call on the death side, and the contradicting
   source is three weeks stale.** INSP's daily lines give Ituri 65, 14, 71, 11, 47 and 48 bodies swabbed against
   85, 60, 92, 82, 63 and 70 alerts (six-day coverage 56.64%), against 31.16% a week earlier — a 25-point swing in
   one week with two days (14 and 11 swabs) far below the rest. WHO's last weekly table (week 46) gave Ituri
   completing 679 of 718 burial requests (94.6%). Ituri's eventual coverage could plausibly be anywhere between
   0.38 and 0.65. At 0.60 the death-weighted coverage would be ~0.767 and the death headline ~0.712; at 0.38 it
   would be ~0.688 and the headline ~0.723 — i.e. about **±0.006** on the headline, but considerably more on the
   `+3`/`+4` profile.
5. **North Kivu's postponement stock may be a definitional artefact.** 65, 86 and 87 postponed alerts on three days
   against ~28 a week earlier is a tripling, but the series only names postponements on some days and the
   convention (alerts postponed *to* the following day vs *carried from* it) is not stated consistently —
   5 December reports both "86 postponed from the previous day" and "87 postponed to the following day". If the
   stock is in fact flat, the NK death→swab leg is ~0.72 d, the blended leg ~1.04 d, the death median ~4.11 d and
   the death headline ~0.716 with a lighter `+2`/`+3` profile.
6. **The implied true CFR of 42.13% is 0.13 points above the historical band** (40.8–42.0%) — the closest it has
   been for several rounds, improved by raising `π_deaths` while holding `π_cases`. It remains a standing warning
   that `π_deaths / π_cases` may be too close to 1. **The `+4` residual is the bridge to the separately estimated
   permanent undercount and should be reconciled against it, not read as an independent estimate of it.**
7. **The incremental CFR jump is not fully explained.** 52.08% → 63.78% in one week is a 11.7-point move. The
   measured swab-coverage recovery explains the community-death component (Ituri deaths/day +18%), but
   treatment-centre deaths also rose ~15%/day, which post-mortem ascertainment cannot explain. If this is genuine
   severity or genuine case under-ascertainment rather than death catch-up, `π_cases` should have been cut and the
   case headline would be ~0.01 higher.
8. **The zero alert queue is still not a national measurement.** Verification and investigation were 100% on all
   six days with zero uninvestigated suspects, but **Sud-Ubangi did not transmit on 30 November** and one of the
   eight affected provinces is absent from the cascade throughout. A zero queue among reporting provinces is not a
   zero queue nationally, which is why the case far tail was cut to 0.975 rather than left at the raw 0.994.
9. **Named security, labour and acceptance disruptions affected the cohort week and have no stated resolution:**
   the Beni health-zone central office paralysed by a pay demonstration on 30 November; an attempted armed sabotage
   of the Ngongolio health centre on 1 December; community resistance, threats, assaults on response actors and the
   arbitrary arrest of two response staff in Tshopo on 3 December; unpaid September–October bonuses causing
   demotivation and a strike at Masereka on 5 December; Haut-Uele's laboratories at 3 of 13 functional. Such
   disruptions produce multi-week drags rather than one-week dips.
10. **Signals the permitted evidence does not let me assess.** There is no line list with paired onset and report
    dates for the cohort week — only WHO's two summary percentiles for a vintage three weeks old, and the 3 August
    onset-completeness figure. There is no published aggregate turnaround time at specimen level, and none was
    sought. There is no way to observe an occurrence-week cohort filling in, because INSP does not revise by
    occurrence date. **There is no WHO report covering the cohort week**, so no independent confirmation of the
    week's increments and no week-49 or week-50 figures for alerts, contacts, burial completion or sample volumes.
    **Sunday 6 December is unobserved entirely.** There is no North Kivu swab count for 3 and 5 December, no North
    Kivu burial-alert count for 5 December separate from its postponement stock, no Ituri pending-sample statement
    for 3 December, and no newer reading of the Ituri 493-death allocation block. The repo does not publish how
    many postponed or unsecured bodies are ultimately swabbed, nor how many of North Kivu's 86 and 102 unanalysed
    samples of 2–3 December were subsequently positive.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from
  a single median and a monotone weight ladder, §4.4). Ties after rounding, which satisfy `≤`: case `late_+4`
  lo30 = lo20 = 0.011 and lo10 = median = 0.012, lo60 = lo70 = 0.009, lo40 = lo50 = 0.010; death `late_+4`
  lo20 = lo10 = 0.018.
- **Cases:** Σ late = 0.407 + 0.153 + 0.040 + 0.012 = 0.612; 0.903 − 0.612 = 0.291 = `still_+4` ✓.
  `still` = 0.496 / 0.343 / 0.303 / 0.291 = 0.903 − cumulative late (0.407 / 0.560 / 0.600 / 0.612) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.351 + 0.111 + 0.046 + 0.019 = 0.527; 0.719 − 0.527 = 0.192 = `still_+4` ✓.
  `still` = 0.368 / 0.257 / 0.211 / 0.192 = 0.719 − cumulative late (0.351 / 0.462 / 0.508 / 0.527) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.641 against cases
  `unreported_this_week` hi90 0.955 ✓ and lo90 0.344 against 0.830 ✓; deaths `still_+1` hi90 0.489 against 0.805 ✓
  and lo90 0.246 against 0.605 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4).
- Horizon week-endings 2026-12-13 / 12-20 / 12-27 / 2027-01-03 = `current_week_ending` + 7/14/21/28 d ✓ (all
  Sundays, and the first four Sundays strictly after `forecast_date` 2026-12-08 ✓); `horizon_week_ending` for
  horizon 0 is `current_week_ending` 2026-12-06 ✓.
- `anchor_date` 2026-12-05 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**12 758 / 6 332**, SitRep N°205, published 6 December) ✓; `current_week_ending`
  2026-12-06 is the latest Sunday on or before `forecast_date` 2026-12-08 ✓.
- No existing file was overwritten: `forecasts/future_underreporting/2026-12-08.csv` and
  `reasoning/2026-12-08_future-underreporting.md` are new; the 2026-12-01 and earlier rounds are untouched.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json` or
  `data/npi-summaries/npi_summary.json`, with line references in §1 and §3. No remembered or externally sourced
  delay distribution was used; no laboratory, sampling, diagnostic, clinical, infection-prevention, dosing,
  vaccination or other operational-protocol material was used or reproduced — only population-level surveillance
  aggregates (counts, coverage rates, verification, investigation and transfer percentages, sample volumes,
  positivity and received-vs-analysed counts, isolation and bed stocks, burial-alert, burial, postponement and
  swab-failure counts, contact-follow-up denominators and rates, point-of-entry traveller volumes and screening
  completeness, and WHO's published aggregate delay percentiles).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
