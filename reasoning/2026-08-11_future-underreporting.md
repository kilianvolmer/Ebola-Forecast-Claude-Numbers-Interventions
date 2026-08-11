# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak

`forecast_date` **2026-08-11** · `anchor_date` **2026-08-07** · `current_week_ending` **2026-08-09** (epi week 32, Mon 3 Aug → Sun 9 Aug)
Companion CSV: `forecasts/future_underreporting/2026-08-11.csv` (**18 rows = 1 country × 2 metrics × 9 quantities**)

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (deaths) that truly
occurred in **3 → 9 August 2026**, what fraction was **not** in that week's report, and how much of it arrives as
**late reports** in the four following weekly reports. It is **not** a four-week incidence forecast and it is **not**
the permanent-undercount estimate. The `still_unreported_fraction` at `+4` is the bridge: the residual still missing
after four weeks of backfill, which hands over to the separately-estimated permanent undercount. "Unreported this
week" ≠ "never reported".

**Priors.** `reasoning/2026-08-04_future-underreporting.md` (cohort week 27 Jul – 2 Aug) and
`reasoning/2026-07-28_future-underreporting.md` (cohort week 20–26 Jul) are used as priors and explicitly revised
below (§7), not copied.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / confirmed deaths / recovered / daily-validated suspects / patients in isolation / contacts seen, 2026-05-14 → last usable row **4 209 / 1 916** (see §2b for its date) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date = 2026-08-08`, `latest_value = 4209` (cases) / `1916` (deaths) / `828` (recovered) / `595` (in isolation); `insp_fallback` for **2026-08-07** = SitRep **N°085** (`SITREP_MVEBDB_085_070826_TK-2.pdf`) with **`values: {}`** — the 7 Aug PDF was *not* parsed; gap-fallbacks for 2026-08-05 (SitRep N°083, only contacts-seen 14 673 recovered) and 2026-08-06 (SitRep N°084, values 5/53/3/4/2 — not cumulative counts, unusable) |
| `data/processed/outdated_INSP_reports.csv` | last supersession 2026-07-28T00:26Z (a 19 May report); **no INSP report after 2 Aug has been superseded** |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `…_numerical_values.csv`, `…_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_updated_relative = "Updated 10 days ago"`, cumulative frozen at 20 cases / 2 deaths / 18 recoveries, **0 current admissions, 0 active contacts**; the 21 Jul and 28 Jul snapshot rows are byte-identical |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 623): daily new-case / new-death narrative for SitReps N°081–N°085 (3–7 Aug), WHO weekly external sitrep **12** (data as of 2 Aug), Africa CDC briefs No. 79–82 (4–7 Aug); Uganda country record (line 2829–2837): `status: "ended"`, `last_confirmed_case_date: "2026-06-21"`, briefs to 7 Aug |
| `data/context-summaries/context_summary.json` | line 3707 (revisions / harmonisation / internal inconsistencies, through 6 Aug), 4246 (contact follow-up through 7 Aug), 4615 (points of entry through 7 Aug), 5726 (alert management through 7 Aug), 6260 (laboratory throughput / backlog / positivity through 7 Aug), 9046 (referral means, "low reporting completeness" 6 Aug), 9983 (isolation stock split through 7 Aug), 10366 (post-mortem sampling refusals, swab counts through 7 Aug), 11131 (DHIS2 tracker denominators), 15840 (weekly curve / week-31 statements through 4 Aug), 17896 (community-death share, **WHO median onset→death = 8 days**), 17925 (contact-derived detection), 3084 (Mongbwalu retrospective record review), 19454 (7 Aug assault at the Mukulia point of control) |
| `data/npi-summaries/npi_summary.json`, `data/pharma-summaries/pharma_summary.json` | screened; contact-listing/follow-up and lab-decentralisation series cross-checked, no additional independent delay quantity |

---

## 2. Frame

**a) Calendar.** 2026-01-01 = Thursday. Day-of-year of 2026-08-11 = 212 + 11 = 223; (223 − 1) mod 7 = 222 mod 7 = 5;
Thursday + 5 = **Tuesday**. Cross-check: 2026-08-09 → day 221, (221−1) mod 7 = 3 → **Sunday**; 2026-08-07 → day 219,
(219−1) mod 7 = 1 → **Friday**. Independently: the Uganda dashboard string `"Tuesday, 28 July 2026"` (day 209,
(209−1) mod 7 = 5 → Tuesday ✓). ISO week 1 of 2026 begins Mon 2025-12-29; week 32 begins 2025-12-29 + 217 d =
**2026-08-03** and ends **2026-08-09**. So the most recent Mon–Sun reporting week — the cohort — is **week 32,
Mon 3 Aug → Sun 9 Aug**, and `forecast_date` 2026-08-11 is the Tuesday after it. (INSP's own curve caption on 30 Jul –
4 Aug reads "sustained transmission over **weeks 26 to 31**", `context_summary.json` lines 3707 / 15840; week 32 is
the week that follows.)

**b) Anchor — and a one-day mis-dating in the repo series that has to be reconciled.**
`DRC_numerical_data_daily.csv` carries `2026-08-08 → 4 209 cases / 1 916 deaths / 828 recovered / 595 in isolation`,
and the metadata gives `latest_date = 2026-08-08`. But the authoritative narrative sources say these are the **7 August**
figures:

- `spread_summary.json` line 623: *"INSP's situation report **N°085 for the reporting day of 7 August 2026** records
  **4 209 cumulative confirmed cases and 1 916 confirmed deaths** (case fatality 45.5%), with 89 new confirmed cases
  and 29 deaths … in Ituri (73), North Kivu (12) and Haut-Uélé (4)."*
- Same line: *"Africa CDC's executive situation brief **No. 82, for the reporting date of 7 August 2026**, reports
  **4 209** cumulative confirmed cases, **1 916** confirmed deaths … and **828 recoveries**."*
- The metadata's own `insp_fallback` block is for **date 2026-08-07**, report number **85**, pdf
  `SITREP_MVEBDB_085_070826` — i.e. the pipeline knew 7 Aug was the missing day and failed to parse it, while the
  GitHub series carried the same report under its **publication** date (`report_history`: `date_report 2026-08-08`
  for `2026-08-07_INSP_report.pdf`, the standing 1-day publication lag).
- Corroborated arithmetically: 4 053 (5 Aug) + 67 (6 Aug) + 89 (7 Aug) = **4 209**, and 1 850 + 37 + 29 = **1 916**.
- Corroborated by a second column: the CSV's `national_suspected_cases_in_isolation` = **595** on that row, and
  `context_summary.json` line 9983 gives *"595 patients for 860 beds (69.2%) **on 7 August**"*.

Per the data-discipline rule (WHO / national MoH over aggregators or pipeline labels) the newest **data** point is
**2026-08-07**, so `anchor_date = 2026-08-07`. **Consequence: the anchor is two days short of the cohort week-end.**
Sat 8 Aug and Sun 9 Aug have had *zero* reporting opportunity in anything we hold. That is the single largest driver
of this week's horizon-0 number and the main structural difference from the 2026-08-04 round, whose anchor coincided
with the week-end.

**c) Reconstructed daily series for the cohort week** (INSP SitReps N°081–N°085 via `spread_summary.json` line 623,
cross-checked against `DRC_numerical_data_daily.csv` where the CSV has usable rows):

| date | SitRep | cum cases | new cases | cum deaths | new deaths | community deaths |
|---|---|---|---|---|---|---|
| Sun 2 Aug | N°080 | 3 802 ✓CSV | 58 | 1 707 ✓CSV | 37 | — |
| Mon 3 Aug | N°081 | 3 874 ✓CSV | 72 | 1 751 ✓CSV | 44 | 30 of 44 (66.7%; analysis says 28/44) |
| Tue 4 Aug | N°082 | 3 973 ✓CSV | 99 | 1 801 ✓CSV | 52 stated, **+50** cumulative (−2 NK correction) | 37 of 52 (71.2%) |
| Wed 5 Aug | N°083 | 4 053 | 80 | 1 850 (1 851 in the provincial table) | 49 | 33 of 49 (67.3%) |
| Thu 6 Aug | N°084 | 4 120 | 67 | 1 887 | **+37** (cover says 15, key messages say 42) | n.r. |
| Fri 7 Aug | N°085 | **4 209** | 89 | **1 916** | 29 ("21 new and 8 in treatment centres") | 21 of 29 |
| Sat 8 – Sun 9 Aug | — | *no data* | — | *no data* | — | — |

**d) Affected countries — DRC only; Uganda excluded again.**

- **DRC — included, active.** SitRep N°085 (7 Aug): 4 209 confirmed cases, 1 916 confirmed deaths, CFR 45.5%,
  **53 of 140 health zones** in five provinces after Gombari (Haut-Uélé) and Bafwasende (Tshopo) — both on the Nia-Nia
  axis — became affected on 5 August, which INSP calls *"a geographic diffusion after several days of stability"*.
  `spread_summary.json`: `status: "active"`, `last_confirmed_case_date: "2026-08-07"`.
- **Uganda — EXCLUDED (no active transmission).** `spread_summary.json` line 2835: `status: "ended"`,
  `last_confirmed_case_date: "2026-06-21"`. Africa CDC briefs No. 79–82 (4, 5, 6, 7 Aug) each repeat that the MoH
  declared the outbreak over on 28 July and that Uganda's figures are *"retained only as historical continental
  totals and are not included in DRC operational indicators"*. WHO weekly sitrep 12 (data as of 2 Aug) records the
  **full 42 days elapsed** since the last confirmed case, 0 contacts under monitoring. The MoH dashboard is now
  **10 days stale** (`dashboard_updated_relative`) with 0 admissions and 0 active contacts. Uganda's true cohort for
  3–9 Aug is ≈ 0 cases and ≈ 0 deaths, so there is no occurrence cohort whose completeness can be assessed; a
  conditional profile is kept in §7 and deliberately **not** in the CSV.
- **Also excluded:** France (single imported case) and the unnamed European country that received a medevaced aid
  worker on 12 July — imported / medevac-only, no local transmission, no country record.

**e) Column-label corrections carried forward** (unchanged from the prior round, re-verified this run):
`national_suspected_cases_under_investigation` is **contacts seen in 24 h** (14 300 on 3 Aug, 13 393 on 4 Aug,
14 673 on 5 Aug match `context_summary.json` line 4246 exactly);
`national_cumulative_suspected_cases` is a **daily** validated-suspect count (301 on 3 Aug, 270 on 4 Aug match the
key-indicator values at line 3707, which INSP itself reports as diverging from its own alert table's 289 and 267);
`national_suspected_cases_in_isolation` is **total** patients in isolation (717 on 3 Aug = 471 Ituri + 196 NK + 31 HU
+ 16 SK + 3 Tshopo, line 9983).
*New this run:* the CSV now carries **14 050** contacts-seen for 2 Aug where the INSP narrative for the same day gives
**14 466** (79.2% of 18 276, line 4246) — a −416 discrepancy on an already-published daily value in a re-downloaded
series. Not used in the estimates, but it is direct evidence that even published daily values move after the fact.

**f) Horizons.** `+1` 2026-08-16, `+2` 2026-08-23, `+3` 2026-08-30, `+4` 2026-09-06 (= `current_week_ending` + 7/14/21/28 d).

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
| 2026-07-26 | 3 262 | **839** (272 retrospective) | 1 437 | **470** (174 retrospective) |
| 2026-08-02 | 3 802 | 540 | 1 707 | 270 |
| **2026-08-09 (cohort)** | **4 209 at 7 Aug** | **407 in 5 of 7 days** | **1 916 at 7 Aug** | **209 in 5 of 7 days** |

WHO weekly sitrep 12 (data as of 2 Aug) independently confirms the previous week: *"an additional **540** confirmed
cases and **270** confirmed deaths were reported, increases of **16.6%** and **18.8%**"* — 3 802/3 262 = 1.1656 ✓,
1 707/1 437 = 1.1879 ✓ — and attributes the lower proportional rise to *"the absence of the large retrospective data
reconciliation that had inflated the previous week's rise"*.

Daily rates:

    w/e 2 Aug : 540 / 7 = 77.1 cases/day ; 270 / 7 = 38.6 deaths/day
    3–7 Aug   : 407 / 5 = 81.4 cases/day ; 209 / 5 = 41.8 deaths/day
    ratios    : 81.4 / 77.1 = 1.056 (cases) ; 41.8 / 38.6 = 1.083 (deaths)

Projected to a full week at the same daily rate: **≈ 570 cases and ≈ 293 deaths** notified for w/e 9 Aug (against 540
and 270). So the notification stream is growing again modestly after last week's flat reading — but note that the two
missing days (8–9 Aug) are exactly the days at highest risk of a weekend reporting dip, so the projection is soft.

### 3.2 Measured retrospective (backfill) magnitudes *inside the cohort week* — a second consecutive quiet week for cases

    stated new cases 3–7 Aug : 72 + 99 + 80 + 67 + 89 = 407  =  cumulative Δ 407   ⇒ net retrospective  0
    stated new deaths 3–7 Aug: 44 + 52 + 49 + 37 + 29 = 211  vs cumulative Δ 209   ⇒ net retrospective −2

The only explicit revision inside the week is **downward**: on 4 August *"the national death cumulative advances by
only 50 because the North Kivu provincial total published the previous day exceeded the sum of its health zones by two
units, an error corrected in this edition"* (`spread_summary.json` line 623).

**Contrast with the two previous weeks:** 272/839 = 32.4% of cases and 174/470 = 37.0% of deaths were retrospective in
w/e 26 Jul; w/e 2 Aug carried +24 explicitly retrospective deaths (11 on 27 Jul, 13 on 2 Aug, of which nine North Kivu
deaths *"attached retrospectively"*) and −4 cases. **Interpretation carried forward and slightly strengthened: the
case-side aggregation backlog was discharged in the 22 July integration of the harmonised Ituri and North Kivu
databases and has not visibly rebuilt in the two weeks since; the death-side backlog is being discharged in small
dribbles rather than dumps.**

**A directly measured aggregation lag, closed this week.** The Tshopo case confirmed on **29 July** at Wanie-Rukula was
*"not integrated into the cumulative totals pending harmonisation with the provincial health division"* on 30, 31 July
and 1 August (`context_summary.json` line 3707). WHO's sitrep 12 (data as of **2 August**) records *"Kabondo and
Wanie-Rukula in Tshopo Province and Lubero in North Kivu Province becoming the latest affected health zones"* — i.e.
the known-but-uncounted case was absorbed in **≈ 4 days** from confirmation. That is an in-repo measurement of the
aggregation leg for a *known* case: days, not weeks. It is the main reason the case CDF's far tail stays thin.

**What is still visibly pending at the anchor** (feeding `+1`/`+2`, not the far tail): Ituri's 17 long-standing
unallocated confirmed cases; North Kivu's alert-reporting completeness of only **25 of its 34 health zones (73.5%)**
on 2 Aug; only **13 of Ituri's 32 health zones (40.6%)** reporting burials on 3 Aug and **15 of 32 (46.8%)** on 4 Aug;
Tshopo transmitting **no alert data at all** on 4 and 7 Aug and no laboratory result on 3 and 4 Aug; Haut-Uélé
presenting **no alert table** on 5 Aug.

### 3.3 Confounders that cut both ways: throughput up, alert investigation down

*Laboratory throughput rose while positivity stayed flat* (`context_summary.json` line 6260):

| day | Ituri samples / positives | North Kivu | national |
|---|---|---|---|
| 2 Aug | 210 / 53 (25.2%) | 132 analysed, 18 positive (13.6%), 5 pending | — |
| 3 Aug | 275 / 64 (23.3%) | 106 analysed, 14 positive (13.2%), 1 pending | — |
| 4 Aug | 251 received, 247 tested / 91 (36.8%) | 98 / 10 | — |
| 5 Aug | 297 received (178 suspects, 73 swabs, 46 re-samples) / 70 | 134 / 11 | — |
| 6 Aug | 202 / 42 (20.8%) | — | **360 analysed / 67 confirmations** |
| 7 Aug | — | — | **326 analysed / 89 confirmations, 27.3% positivity** |

Mean Ituri positivity 3–6 Aug ≈ (23.3 + 36.8 + 23.6 + 20.8)/4 = **26.1%**, against 25.3% for 30 Jul – 2 Aug: flat, on
markedly larger volumes (247–297 vs 210–241). Pending-analysis stocks are near zero. INSP's research pillar
*"began drafting a protocol specifically on the delay in returning laboratory results"* (4 Aug) — the delay is
recognised but the *measured* lab leg is short.

*Against that, alert investigation deteriorated in the epicentre* (line 5726): Ituri investigated **61.9%** of its 556
alerts on 3 Aug (Lita validating 5.6% of its 36), **49.0%** of 569 on 4 Aug, 76.9% of 458 on 5 Aug; national 82.3%,
then 71.2% (narrative) / 65.6% (table), then 90.3%. On **6 Aug** INSP's surveillance section claims 93.8% verification
while its own challenge cites *"an alert-investigation rate of 27.8% compromising early detection"*; on **7 Aug**
1 318 alerts were recorded in the four provinces that reported (Tshopo nothing), 443 (33.6%) validated as suspected
cases, of which **only 305 (68.8%) investigated**, INSP *"again describing surveillance performance as weak"* and
Africa CDC listing the 68.8% among the day's key risks. Contact follow-up improved (75.3% on 4 Aug → 77.7% → 83.7% →
83.4% on 7 Aug) but INSP quietly restated its operational threshold as **85%** on 7 Aug, down from 95%.

Net: the laboratory leg is short and getting shorter; the *detection* leg upstream of it is not improving, and the
geography is drifting towards the provinces with the worst legs (Haut-Uélé took **13 of the 67** confirmations on
6 Aug, 19.4%, with **one of 13 planned laboratories operational**, contact follow-up 50.1% and 26.3% of its points of
entry activated).

### 3.4 Laboratory leg by Little's law

Suspect-only stock (line 9983) and daily validated-suspect flow (line 5726):

    suspect stock : 3 Aug 169 (Ituri) + 169 (NK) = 338 ; 4 Aug 183 + 160 = 343 ; 5 Aug 197 + 173 = 370
                    plus ~20–35 in Haut-Uélé / South Kivu / Tshopo   ⇒ mean ≈ 375
    daily inflow  : 289 (3 Aug), 267 (4 Aug), 282 (5 Aug)            ⇒ mean 279.3
    mean residence = 375 / 279.3 = **1.34 days**   (prior round 1.45 d)

### 3.5 Right-truncation flags, explicit

- WHO sitrep 12 (2 Aug) *"again shades the most recent epidemiological week of its curve as incomplete because of
  reporting delays"* (line 3707).
- INSP repeats in **every** report on the data of 30 Jul, 31 Jul, 1, 2, 3 and 4 Aug that *"the fluctuations of an
  epidemic curve showing sustained transmission over weeks 26 to 31 must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**"*, and on 3 Aug adds that the curve rests on
  only **3 066 confirmed cases with vital status and date of symptom onset** and the pyramids on 3 415 with age and
  sex, *"while the most recent period of the curve is explicitly flagged as potentially incomplete"*.
- Onset-date completeness at 3 Aug: **3 066 / 3 874 = 79.1%** (27 Jul: 2 567/3 360 = 76.4%); age-and-sex 3 415/3 874 =
  88.2% (84.4%). Improving, but roughly a fifth of confirmed cases still never acquire an onset date. The mortality
  pyramid was **864 of the confirmed deaths (58.1% of the 1 487 at 27 July)** — the last published figure — and is the
  structural reason death *attribution* drags after death *confirmation*.
- INSP's **first-ranked challenge** on every day 3–7 Aug remains *"community resistance to safe and dignified burials
  and to post-mortem sampling, and insecurity targeting the teams"*, with the stated impact of **delayed confirmation,
  under-estimation of cases** and continuation of transmission chains around deaths (line 10366). Ituri performed 55
  post-mortem swabs against 78 death alerts on 3 Aug (70.5%) and 63 against 83 on 4 Aug (75.9%); burials failed at
  Bambu, Nyankunde, Rwampara, Tchomia and Kalunguta on 6 Aug and six failed in Ituri on 7 Aug.
- Security: on 7 Aug providers and security personnel at the Mukulia point of control (North Kivu) were *"assaulted by
  provincial deputies"* and the Vulindi equipment removed (line 19454).

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the cohort week = 209 / 407 = 0.514   (prior week 246/540 = 0.456)

Community-death share of confirmed deaths, national, from post-mortem swab counts (line 17896 and `spread_summary.json`
line 623): 30/44 (3 Aug), 37/52 (4 Aug), 33/49 (5 Aug), 21/29 (7 Aug) = **121/174 = 69.5%**. Take **0.68** (prior round
0.55 — the share has risen back).

    community deaths, ascertained post-mortem : 0.514 × 0.68 = 0.349
    in-facility deaths                        : 0.514 × 0.32 = 0.164
    living confirmed cases                    :                0.486

**A measured onset→death interval is now in the repo.** WHO, 2 August (line 17896): *"recent analyses indicate a
**median interval of eight days from symptom onset to death**, with almost half of deaths occurring within the first
week of illness"*. That replaces the ~9-day assumption of the prior rounds.

Weighted mean occurrence(onset)→national-report for **cases**:

    0.349 × 10.3 d  (community death: 8 d onset→death + ~1 d to swab + 1.34 d lab)
  + 0.164 ×  8.0 d  (late admission, then confirmation)
  + 0.486 ×  6.9 d  (0.35 × 4 d contact-derived + 0.65 × 8.5 d late presenter)
  = 3.595 + 1.312 + 3.353 = **8.26 days**  ⇒ median ≈ 8.3 d (prior round 8.4 d)

The 0.35 contact-derived weight is generous: WHO put contact-derived detection at 32.4% (5 July), INSP found **0 of 27**
new Ituri confirmations on 12 July among listed contacts, and Africa CDC records 15–20% cumulative linkage with
*"transmission largely occurring outside known contact chains"* (line 17925).

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~68% of them (post-mortem swab, then
a 1.34-day lab leg) and confirmation is near-simultaneous for the in-facility fraction, so the median is much shorter:
**≈ 4.3 d**. The tail remains heavier than for cases — the mortality pyramid is 58.1% complete, Haut-Uélé's cumulative
deaths were raised retrospectively from 30 to 34 on 2 Aug, North Kivu's provincial death totals diverged from their own
health-zone sums on 3 and 4 Aug, the 6 Aug report gives three mutually inconsistent death increments (15 / 42 / +37),
and 45 previously un-notified community deaths surfaced in a *single* Mongbwalu-area record review (line 3084).

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that are
*ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness of the
cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, carried explicitly.** Because the anchor (Fri 7 Aug) is two days short of the cohort
week-end (Sun 9 Aug), "this week's report" is ambiguous. Convention **A** uses the data actually in hand (cut-offs
7 Aug, then +7 d: 14, 21, 28 Aug, 4 Sep); convention **B** uses the report that will carry the full cohort week
(cut-offs 9, 16, 23, 30 Aug, 6 Sep). Days available:

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 3 Aug | 4 | 11 | 18 | 25 | 32 | 6 | 13 | 20 | 27 | 34 |
| Tue 4 Aug | 3 | 10 | 17 | 24 | 31 | 5 | 12 | 19 | 26 | 33 |
| Wed 5 Aug | 2 | 9 | 16 | 23 | 30 | 4 | 11 | 18 | 25 | 32 |
| Thu 6 Aug | 1 | 8 | 15 | 22 | 29 | 3 | 10 | 17 | 24 | 31 |
| Fri 7 Aug | 0 | 7 | 14 | 21 | 28 | 2 | 9 | 16 | 23 | 30 |
| Sat 8 Aug | −1 → 0 | 6 | 13 | 20 | 27 | 1 | 8 | 15 | 22 | 29 |
| Sun 9 Aug | −2 → 0 | 5 | 12 | 19 | 26 | 0 | 7 | 14 | 21 | 28 |

The published numbers are the linear blend **0.6 A + 0.4 B**, weighted towards the information actually held (the same
device, and roughly the same weighting, as the 2026-07-28 round, which blended a 1-day-short anchor with the full-week
convention). Blending is linear, so every coherence identity survives it.

**Within-week occurrence weights.** Notifications grew 1.056 week-on-week (§3.1) and two new health zones were reached
on 5 Aug, so occurrences are taken as mildly growing: `w_d ∝ 1.015^i` (≈1.11/week; same as the prior round).
Σ 1.015^i, i = 0…6 = 7.322994, giving

    w = 0.13656, 0.13861, 0.14068, 0.14279, 0.14493, 0.14711, 0.14932   (Σ = 1.00000)

**`π`.** `π_cases = 0.71`, `π_deaths = 0.82` (prior round 0.72 / 0.82). `π_deaths` held: North Kivu swabbed and secured
all bodies notified on 1–2 Aug, community swab counts are up, and the death-side signal is stable. `π_cases` nudged
down one point because the reported CFR keeps creeping (44.9% on 2 Aug → 45.1 → 45.3 → 45.7 → 45.8 → **45.5% on 7
Aug**) while alert investigation in the epicentre fell to 49.0–61.9% on 3–4 Aug and only 68.8% of validated suspects
were investigated on 7 Aug, and the epidemic's centre of gravity shifted towards Haut-Uélé (19.4% of the day's
confirmations on 6 Aug) with one of 13 laboratories operational. Implied true CFR = 45.5% × 0.71/0.82 = **39.4%** —
identical to the prior round's, which is the point of the revision: the CFR drift is read as an ascertainment effect,
not a severity effect. INSP's own reading — high lethality *"compatible with late detection of cases and
under-notification of less severe forms"* — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.3 d:**
F(0)=.013 F(1)=.037 F(2)=.078 F(3)=.140 F(4)=.200 F(5)=.262 F(6)=.332 F(7)=.407 F(8)=.482 F(9)=.545 F(10)=.602
F(11)=.651 F(12)=.693 F(13)=.729 F(14)=.760 F(15)=.787 F(16)=.810 F(17)=.830 F(18)=.848 F(19)=.863 F(20)=.877
F(21)=.889 F(22)=.900 F(23)=.909 F(24)=.917 F(25)=.924 F(26)=.931 F(27)=.937 F(28)=.943 F(29)=.948 F(30)=.953
F(31)=.957 F(32)=.961 F(33)=.964 F(34)=.967.
(Median: 8 + (.500−.482)/(.545−.482) = 8 + 0.286 = **8.29 d** ✓)

**Death CDF (DRC), median 4.3 d, heavier tail:**
F(0)=.042 F(1)=.135 F(2)=.255 F(3)=.372 F(4)=.478 F(5)=.548 F(6)=.605 F(7)=.651 F(8)=.689 F(9)=.721 F(10)=.748
F(11)=.771 F(12)=.791 F(13)=.809 F(14)=.825 F(15)=.839 F(16)=.851 F(17)=.862 F(18)=.872 F(19)=.881 F(20)=.889
F(21)=.896 F(22)=.903 F(23)=.909 F(24)=.915 F(25)=.920 F(26)=.925 F(27)=.930 F(28)=.935 F(29)=.939 F(30)=.943
F(31)=.947 F(32)=.950 F(33)=.954 F(34)=.957.
(Median: 4 + (.500−.478)/(.548−.478) = 4 + 0.314 = **4.31 d** ✓)

### 4.2 Worked arithmetic — DRC cases

Convention A, horizon 0 (`F` at 4,3,2,1,0,0,0 = .200, .140, .078, .037, .013, 0, 0):

    0.13656(.200)=0.027312   0.13861(.140)=0.019405   0.14068(.078)=0.010973
    0.14279(.037)=0.005283   0.14493(.013)=0.001884   0.14711(0)=0   0.14932(0)=0
    Σ_A0 = 0.064858

Convention B, horizon 0 (`F` at 6,5,4,3,2,1,0 = .332, .262, .200, .140, .078, .037, .013):

    0.045338 + 0.036316 + 0.028136 + 0.019991 + 0.011305 + 0.005443 + 0.001941 = Σ_B0 = 0.148469

Remaining weighted sums (same method, values in §4.1):

    A: Σ_A1 = 0.464778   Σ_A2 = 0.778045   Σ_A3 = 0.896397   Σ_A4 = 0.946845
    B: Σ_B1 = 0.583818   Σ_B2 = 0.823848   Σ_B3 = 0.914815   Σ_B4 = 0.955904

Blend 0.6A + 0.4B, then × π = 0.71:

    h=0 : 0.6(0.064858) + 0.4(0.148469) = 0.098303  × .71 = 0.069795  ⇒ unreported = **0.930**
    +1  : 0.6(0.464778) + 0.4(0.583818) = 0.512394  × .71 = 0.363800
    +2  : 0.6(0.778045) + 0.4(0.823848) = 0.796366  × .71 = 0.565420
    +3  : 0.6(0.896397) + 0.4(0.914815) = 0.903764  × .71 = 0.641672
    +4  : 0.6(0.946845) + 0.4(0.955904) = 0.950469  × .71 = 0.674833

Incremental late-report fractions (successive differences of cumulative completeness):
**+1 0.294, +2 0.202, +3 0.076, +4 0.033** (Σ = 0.605). Residual at +4 = 0.930 − 0.605 = **0.325**
(= 1 − 0.6748 ✓), of which `1 − π = 0.290` is the permanent component and ~0.035 is still in the pipeline beyond four
weeks.

*Bracket, for transparency:* convention A alone gives horizon-0 unreported **0.954**; convention B alone gives
**0.895**. The 50% and 90% intervals below span and exceed that bracket.

### 4.3 Worked arithmetic — DRC deaths

    Σ_A0 = 0.178076   Σ_A1 = 0.673959   Σ_A2 = 0.834773   Σ_A3 = 0.901470   Σ_A4 = 0.938180
    Σ_B0 = 0.342029   Σ_B1 = 0.738429   Σ_B2 = 0.859225   Σ_B3 = 0.913666   Σ_B4 = 0.946210

Blend 0.6A + 0.4B, × π = 0.82:

    h=0 : 0.243657 × .82 = 0.199799  ⇒ unreported = **0.800**
    +1  : 0.699747 × .82 = 0.573793
    +2  : 0.844554 × .82 = 0.692534
    +3  : 0.906348 × .82 = 0.743205
    +4  : 0.941392 × .82 = 0.771941

Late: **+1 0.374, +2 0.119, +3 0.051, +4 0.029** (Σ = 0.573). Residual at +4 = 0.800 − 0.573 = **0.227**
(model value 1 − 0.7719 = 0.228; the 0.001 difference is rounding, and the CSV carries the internally coherent chain).
Of the 0.227: 0.180 permanent + ~0.047 slow pipeline.
*Bracket:* convention A alone 0.854, convention B alone 0.720.

### 4.4 Why the headline is *smaller* for deaths but the tail *heavier*

Horizon-0 truncation is much lower for deaths (0.800) than for cases (0.930) because for ~68% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.34-day lab leg), whereas a case's occurrence date is
symptom onset, ~8.3 days before it reaches the national count — and this week two of the seven cohort days are entirely
unobserved, which penalises the long-lag metric (cases) far more than the short-lag one (deaths). But *relative to what
is still missing*, death attribution drags longer: once the permanent floor is removed, 0.047 of the 0.227 death
residual (21%) is live pipeline against 0.035 of the 0.325 case residual (11%); the death CDF only reaches 0.957 at
34 days against 0.967 for cases. That asymmetry is what the in-repo measurements show — the mortality pyramid is 58.1%
complete against 79.1% for the onset curve, Haut-Uélé's cumulative deaths were revised retrospectively on 2 Aug, and
the 6 Aug report cannot even reconcile its own death increment (15 vs 42 vs +37).

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.070, 0.294, 0.202, 0.076, 0.033, ~0.035 beyond)`; recent weekly growth of
the notification stream `g = 81.4/77.1 = 1.056`. The fraction of a cohort's eventual reports landing inside its own
reporting week is

    Σ q_k g^−k = 0.070 + 0.294/1.056 + 0.202/1.115 + 0.076/1.178 + 0.033/1.243 + 0.035/1.313
               = 0.070 + 0.2774 + 0.1798 + 0.0638 + 0.0261 + 0.0262 = 0.6433

    N_cases(3–9 Aug) ≈ 570 / 0.643 ≈ **886**   (at g = 1.00 → 803 ; at g = 1.14 → 996)
    ⇒ central **≈ 880**, plausible range 800–1 000

| DRC cases | fraction | ≈ count (N ≈ 880) |
|---|---|---|
| in this week's report | 0.070 | ~62 |
| late at +1 (w/e 16 Aug) | 0.294 | ~259 |
| late at +2 (w/e 23 Aug) | 0.202 | ~178 |
| late at +3 (w/e 30 Aug) | 0.076 | ~67 |
| late at +4 (w/e 6 Sep) | 0.033 | ~29 |
| **still missing after +4** | **0.325** | **~286** (~255 permanent + ~31 pipeline) |

**Deaths.** Direct convolution with `q = (0.200, 0.374, 0.119, 0.051, 0.029, ~0.047)` and `g = 41.8/38.6 = 1.083`:
`Σ q_k g^−k = 0.200 + 0.3454 + 0.1015 + 0.0402 + 0.0211 + 0.0316 = 0.7398`, and `N_deaths ≈ 293/0.740 ≈ 396`.
Cross-check via the ascertainment-corrected CFR: 39.4% applied to a cohort ~one week earlier (≈ 830) gives ~327.
Take **N_deaths ≈ 360 (range 320–410)**. Then on-time ~72; late +1 ~135, +2 ~43, +3 ~18, +4 ~10 (~206 late in total);
still missing after +4 ~82 (~65 permanent + ~17 pipeline).

**Note against the prior round.** Last week's file implied N_cases(27 Jul – 2 Aug) ≈ 850 and N_deaths ≈ 365. The
present ≈ 880 / ≈ 360 for 3–9 Aug is consistent with a modestly growing epidemic; none of these count columns is a
forecast.

---

## 6. Main uncertainties

1. **The two-day anchor shortfall is this week's dominant driver and is a repo artefact, not an epidemiological fact.**
   The GitHub series labels SitRep N°085 (data of 7 Aug) as `2026-08-08`, and the 7 Aug fallback in the metadata is
   empty (§2b). If the pipeline had also captured 8 and 9 Aug, horizon-0 unreported for cases would be ≈0.895 rather
   than 0.930 (deaths ≈0.720 rather than 0.800). The whole 0.895–0.954 (cases) / 0.720–0.854 (deaths) bracket sits
   inside the published 90% intervals, and the *late* fractions are much less sensitive to it than the headline.
2. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). If the cohort were defined by *notification/detection*
   date — what INSP actually tabulates day to day — horizon-0 truncation would collapse to the aggregation leg plus the
   two unobserved days (≈0.30–0.35 for cases, ≈0.30–0.35 for deaths). The lower 90% tails are deliberately stretched
   towards that reading (cases lo90 0.845, deaths lo90 0.665) but not all the way, because the published quantity is
   defined on occurrence.
3. **Harmonisation is lumpy and this is now the second quiet week in a row.** 22 July released 272 cases and 174 deaths
   at once; 27 Jul – 2 Aug released +24 deaths and −4 cases; 3–7 Aug released 0 cases and −2 deaths. Either the case
   aggregation backlog really was discharged (the reading adopted, supported by the ~4-day absorption of the
   Wanie-Rukula case, §3.2) or a new one is accruing silently behind Tshopo's non-reporting (4 and 7 Aug), Haut-Uélé's
   missing alert table (5 Aug), North Kivu's 73.5% health-zone completeness and Ituri's 40.6–46.8% burial reporting.
   Hence the wide `+1`/`+2` case intervals (`+1` 90% CI 0.165–0.430).
4. **The 8–9 August weekend is unobserved and weekends are exactly when reporting dips.** The projection of 407 → ~570
   cases and 209 → ~293 deaths for the full week assumes the 3–7 Aug daily rate holds; if the weekend is thin, the true
   cohort is smaller and horizon-0 completeness marginally higher.
5. **`π` is inherited, not derived here.** 0.71 / 0.82 rest on the CFR-drift argument plus the qualitative gap
   indicators (contact linkage 15–32%; 55.4% of confirmed deaths outside designated treatment facilities per WHO on
   2 Aug; onset dates for 79.1% of cases and a mortality pyramid for 58.1% of deaths). They set most of the `+4`
   residual (0.290 of 0.325 for cases, 0.180 of 0.227 for deaths). **The `+4` residual is the bridge to the separately
   estimated permanent undercount and should be reconciled against it, not read as an independent estimate of it.**
6. **Geographic heterogeneity is averaged away and the centre of gravity keeps moving.** Ituri fell to 62.7% of the
   day's confirmations on 6 Aug while Haut-Uélé took 19.4%, and two new health zones (Gombari, Bafwasende) were reached
   on 5 Aug on the Nia-Nia axis. Ituri and North Kivu have short lab legs; Haut-Uélé (1 of 13 planned laboratories,
   contact follow-up 50.1%, 26.3% of points of entry, no alert ever notified at its points of entry) and Tshopo
   (transmitting nothing on 4 and 7 Aug) carry a 3–4-week-plus drag. A national average understates the tail if that
   drift continues.
7. **Data-quality drift in the repo series.** The 2026-08-08 row is really 7 Aug (§2b); the 2026-08-06 row holds
   non-cumulative values (5/53/3/4/2) and is unusable; 2026-08-05 has only contacts-seen; three columns remain
   mislabelled (§2e); the re-downloaded contacts-seen value for 2 Aug (14 050) disagrees with the INSP narrative
   (14 466); the 6 Aug report gives three different death increments and the 5 Aug report two different cumulative
   death totals (1 850 / 1 851). Weekly increments from cumulative differences inherit all of it.
8. **Uganda's exclusion is a status judgement, not a completeness estimate.** With the outbreak formally over since
   28 July, the full 42 days elapsed (WHO, 2 Aug), zero admissions, zero contacts and a dashboard 10 days stale, no
   occurrence cohort exists for 3–9 Aug to assess.

---

## 7. Uganda — conditional profile, deliberately NOT in the CSV

Recorded for continuity and for use only if a re-introduction is confirmed. Basis unchanged: one measured onset→report
gap (the 21 June truck driver — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June ⇒
**6 days**); index case detected only at death (admitted Kampala 11 May, died 15 May, confirmed 15–16 May); four
operational laboratories including mobile units at Bwera (Kasese) and Arua City with *"a turnaround time of under
24 hours"*; 2 482 persons tested for 20 cases (0.8% positivity). Offsetting these: outbreak declared over, 0 contacts,
0 admissions, dashboard frozen at 2026-07-28 and *"Updated 10 days ago"*, so first detection of a re-introduction would
likely again be at or after death. Effective cut-off taken as 7 August via the Africa CDC continental briefs (which
would carry any new Ugandan case), uniform within-week weights, `π_cases = 0.84`, `π_deaths = 0.88`, case median 7.4 d,
death median 4.5 d, and the same two-day anchor shortfall as DRC:

| metric | h=0 | +1 | +2 | +3 | +4 | still @ +4 |
|---|---|---|---|---|---|---|
| cases (unreported / late) | 0.918 | 0.355 | 0.198 | 0.083 | 0.038 | 0.244 |
| deaths (unreported / late) | 0.828 | 0.418 | 0.135 | 0.056 | 0.029 | 0.190 |

Implied late counts: **≈ 0 for both metrics**, because the cohort is ≈ 0.

---

## 8. Self-check

- 18 rows; header matches the specified schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 or 1.000.
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 18 rows.
- Cases: Σ late = 0.294 + 0.202 + 0.076 + 0.033 = 0.605; 0.930 − 0.605 = 0.325 = `still_+4` ✓.
  `still` = 0.636 / 0.434 / 0.358 / 0.325 = 0.930 − cumulative late (0.294 / 0.496 / 0.572 / 0.605) ✓, non-increasing ✓.
- Deaths: Σ late = 0.374 + 0.119 + 0.051 + 0.029 = 0.573; 0.800 − 0.573 = 0.227 = `still_+4` ✓.
  `still` = 0.426 / 0.307 / 0.256 / 0.227 = 0.800 − cumulative late (0.374 / 0.493 / 0.544 / 0.573) ✓, non-increasing ✓.
- Horizon week-endings 2026-08-16 / 23 / 30 and 2026-09-06 = `current_week_ending` + 7/14/21/28 d ✓.
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/*`, `data/spread-summaries/spread_summary.json` or
  `data/context-summaries/context_summary.json`, with line references in §1 and §3. No remembered or externally
  sourced delay distribution was used.
