# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak

`forecast_date` **2026-09-08** · `anchor_date` **2026-09-05** · `current_week_ending` **2026-09-06** (epi week 36, Mon 31 Aug → Sun 6 Sep)
Companion CSV: `forecasts/future_underreporting/2026-09-08.csv` (**18 rows = 1 country × 2 metrics × 9 quantities**)

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (deaths) that truly
occurred in **31 August → 6 September 2026**, what fraction was **not** in that week's report, and how much of it
arrives as **late reports** in the four following weekly reports. It is **not** a four-week incidence forecast and it
is **not** the permanent-undercount estimate. The `still_unreported_fraction` at `+4` is the bridge: the residual
still missing after four weeks of backfill, which hands over to the separately-estimated permanent undercount.
"Unreported this week" ≠ "never reported".

**Priors.** `reasoning/2026-09-01_future-underreporting.md` (cohort week 35, 24–30 Aug) and behind it the 2026-08-25,
2026-08-18, 2026-08-11, 2026-08-04 and 2026-07-28 files are used as priors and explicitly revised below (§7), not
copied.

**Two headline changes this round.**

1. **The anchor is short again.** Last round the newest data point fell exactly on the cohort week-end and the A/B
   publication-convention blend was retired. This round the newest reporting day held is **Saturday 5 September**
   (SitRep N°114), one day short of the cohort week-end (Sunday 6 September). The **0.6 A + 0.4 B blend is therefore
   reinstated** (§4.1). Most of the rise in the headline case number (0.902 → **0.916**) is that repo artefact
   returning, *not* a deterioration: on the like-for-like convention-B grid the figure would be **0.896**, i.e. a
   small improvement on last round's 0.902.
2. **The repo series is clean and the laboratory week is fully enumerated for the first time.** All six cohort rows of
   `DRC_numerical_data_daily.csv` reconcile exactly with the INSP narrative — no column shifts, no missing
   cumulatives — and the *previous* week's four defective rows have been repaired retrospectively (§2e). And for the
   first time the repo carries a **complete six-day national laboratory enumeration with a living/deceased split**
   (`npi_summary.json` line 2906), which replaces the single-day derivation used in every prior round and lets the
   post-mortem-confirmation share be *measured* rather than inferred (§3.6).

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / confirmed deaths / recovered / patients in isolation, 2026-05-14 → **2026-09-05**; rows 2026-08-30 … 2026-09-05 are the cohort-week series used in §3 (all clean this round, §2e) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series (`INRB-UMIE/BDBV2026-Data`) `latest_date = 2026-09-05` on **four** columns, `latest_value` **6604** (cases) / **3175** (deaths) / **1548** (recovered) / **851** (isolation), all `downloaded_this_run: true`; `insp_fallback` for **2026-09-05** = SitRep **N°114** (`https://insp.cd/sitrep-n114-mvebdb-06-09-2026/`, pdf `SitRep_MVEBDB_114_05_09_2026.pdf`, `report_number 114`, `downloaded_report: false`) with `values: {}` — no fallback value was needed for the confirmed series, only the three suspect columns are missing; `insp_parser_preferred_overrides` for **2026-08-25** now fixes deaths at **2744** (the value the last two rounds argued for arithmetically) |
| `data/processed/outdated_INSP_reports.csv` | last supersession **2026-07-28T00:26Z** (a 19 May report); **no INSP report of the cohort week has been superseded or republished** — the delay measured below is not a republication artefact |
| `data/processed/uganda/numerical_data_uganda_metadata.json`, `…_cases.csv`, `…_numerical_values.csv` | `dashboard_as_of_date = 2026-07-28`, `dashboard_updated_relative = "Updated 42 days ago"` (was 35), cumulative frozen at 20 cases / 2 deaths / 18 recoveries, `latest_total_persons_tested = 3525` (unchanged for a second week); case series ends 2026-07-28 with 0 new cases on every day from 2026-06-22 |
| `data/spread-summaries/spread_summary.json` | DRC country record (lines 795–803): `last_confirmed_case_date "2026-09-05"`, `status "active"`; day-by-day narrative for SitReps **N°109 → N°114** (31 Aug → 5 Sep), **WHO weekly external situation report 15 (data as of 23 August 2026 — new this round)** and Africa CDC executive brief **No. 105** (reporting date 31 Aug); `report_history` lines 754–793 (`date_report 2026-09-06` for `2026-09-05_INSP_report.pdf` — the standing 1-day publication lag holds through the anchor). Provincial records: Ituri 1606, North Kivu 4920, Haut-Uélé 13482, Tshopo 13908, Bas-Uélé 15769. Uganda country record lines 3605–3612 (`status "ended"`, `last_confirmed_case_date "2026-06-21"`). France record line 12682–12688 |
| `data/context-summaries/context_summary.json` | line 4232 (revisions / harmonisation / internal inconsistencies through **5 Sep**, incl. the Ituri death-allocation block and WHO 15's caution on the −3.1% 21-day change), 5021 (alert table + contact follow-up through **5 Sep**), 7525 (laboratory throughput / positivity; WHO 15's capacity figures), 11948 (isolation & bed occupancy by province through **5 Sep**), 1087 (Ituri IPC, ring opening, decontamination through **5 Sep**), 13630 (safe burial / post-mortem swabbing through **5 Sep**), 12472 (post-mortem swab **refusals** through **5 Sep**), 5625 + 14188 (points of entry / strikes through **5 Sep**), 9020 (isolation refusals and escapes through **5 Sep**), 9563 (screening / handwashing refusals through **5 Sep**), 21503 (community-death share, **WHO median onset→death = 8 days**, late presentation), 13257 (curve / pyramid completeness at 27 Jul), **25566** (alert-volume volatility and INSP's own call for verification of reporting completeness and temporal scope, 31 Aug → 4 Sep), 15944 (North Kivu ring opening), 2059 (IPC input stockouts, Mandima 5 Sep), 9904 (risk of undetected spread at Buta / Tshopo), 14810 (traveller volumes), 16847 (provincial lethality) |
| `data/npi-summaries/npi_summary.json` | **line 2906 — the key new quantitative source: full national laboratory enumeration for 31 Aug → 5 Sep with a living/deceased split of every day's positives**; line 673 (alert performance 2–3 Sep, incl. 2 Sep verification and transfers); line 1520 (contact-follow-up rates *with denominators* 31 Aug → 4 Sep); line 796 (WHO surveillance activities to 23 Aug; the 3 Sep Bas-Uélé Buta death investigation); line 6271 (points of entry, 2 Sep) |
| `data/pharma-summaries/pharma_summary.json` | lines 1017 and 1870 (bed capacity, admissions / exits / recoveries by province for 3–5 Sep — used to cross-check the isolation stock of §3.4); 2974 / 3432 / 4761 / 4963 (site saturation and supply gaps). No independent delay quantity |

**WHO's newest weekly is now report 15, data as of 23 August 2026** (`spread_summary.json` line 803; the AFRO file
`2026-08-23_afro_who_reports.pdf` sits in `report_history`). A grep for "situation report 1[6-9]" and for "data as of
3X August 2026 / X September 2026" across `data/` returns nothing. So the cohort week 36 again has **no WHO weekly at
all** and rests entirely on INSP dailies N°109–N°114, cross-checked against the GitHub series in the metadata and
against Africa CDC's daily corroboration. Africa CDC's briefs for the data of 25–28 August were flagged last round as
carrying inconsistent report numbers and untraceable provenance (`context_summary.json` line 4232); its brief
**No. 105 for 31 August** now corroborates INSP's national and provincial figures cleanly, and its 2–4 September lab
totals agree with INSP's to the sample (§3.3). **INSP is treated as authoritative wherever the two touch.**

---

## 2. Frame

**a) Calendar.** 2026-01-01 = Thursday. Day-of-year of 2026-09-08 = (31+28+31+30+31+30+31+31) + 8 = 243 + 8 = 251;
(251 − 1) mod 7 = 250 mod 7 = 250 − 245 = 5; Thursday + 5 = **Tuesday**. Cross-checks: 2026-09-06 → day 249,
248 mod 7 = 3 → **Sunday**; 2026-09-05 → day 248, 247 mod 7 = 2 → **Saturday**; 2026-08-31 → day 243,
242 mod 7 = 4 → **Monday**. Independently anchored by the Uganda dashboard string `"Tuesday, 28 July 2026"` (day 209,
208 mod 7 = 5 → Tuesday ✓). ISO week 1 of 2026 begins Mon 2025-12-29; week 36 begins 2025-12-29 + 35×7 = +245 d =
**2026-08-31** and ends **2026-09-06**. So the most recent Mon–Sun reporting week — the cohort — is **week 36,
Mon 31 Aug → Sun 6 Sep**, and `forecast_date` 2026-09-08 is the Tuesday after it.

**b) Anchor — one day short again.** The newest data point held is **SitRep N°114 for the reporting day of
5 September 2026**, published 6 Sep (`report_history`: `date_report 2026-09-06` for `2026-09-05_INSP_report.pdf`).
`spread_summary.json` line 803: *"N°114 for the reporting day of 5 September 2026 records 82 new confirmed cases in
DRC (32 community deaths confirmed by post-mortem swab and 9 intra-CTE deaths, 41 deaths in the day), notified in
Ituri (49), North Kivu (31) and Haut-Uélé (2), with no new confirmation in Tshopo, South Kivu or Bas Uélé; the
national cumulative reaches 6,604 confirmed cases and 3,175 confirmed deaths (case fatality 48.1%)."* So
`anchor_date = 2026-09-05 = current_week_ending − 1 d`: **six of the seven cohort days have had a reporting
opportunity**. The 6 September report (which would be N°115, published 7 Sep) is not in the repo. The effective
publication gap from the anchor to `forecast_date` is **3 days**, one day worse than last round.

**c) Reconstructed daily series for the cohort week** (SitReps N°109–N°114 via `spread_summary.json` line 803, each
value cross-checked against the CSV and the GitHub series):

| date | SitRep | cum cases | new cases | cum deaths | new deaths | of which community |
|---|---|---|---|---|---|---|
| Sun 30 Aug | N°108 | 6 100 ✓CSV | 59 | 2 950 ✓CSV | 39 | 19 |
| Mon 31 Aug | N°109 | 6 186 ✓CSV | 86 (Ituri 49, NK 32, HU 5) | 3 007 ✓CSV | 57 (43 + 14) | 43 |
| Tue 1 Sep | N°110 | 6 250 ✓CSV | 64 (Ituri 39, NK 20, HU 4, Tshopo 1) | 3 039 ✓CSV | 32 (25 + 7) | 25 |
| Wed 2 Sep | N°111 | 6 342 ✓CSV | 92 (Ituri 60, NK 25, HU 5, Tshopo 2) | 3 072 ✓CSV | 33 (24 + 9) | 24 |
| Thu 3 Sep | N°112 | 6 436 ✓CSV | 94 (Ituri 60, NK 25, HU 9) | 3 095 ✓CSV | 23 (17 + 6) | 17 |
| Fri 4 Sep | N°113 | 6 522 ✓CSV | 86 (Ituri 53, NK 31, HU 2) | 3 134 ✓CSV | 39 (30 + 9) | 30 |
| **Sat 5 Sep** | **N°114** | **6 604 ✓CSV** | **82** (Ituri 49, NK 31, HU 2) | **3 175 ✓CSV** | **41 (32 + 9)** | **32** |
| Sun 6 Sep | *(not held)* | — | — | — | — | — |

Provincial cross-check: Ituri 49+39+60+60+53+49 = **310**; North Kivu 32+20+25+25+31+31 = **164**; Haut-Uélé
5+4+5+9+2+2 = **27**; Tshopo 0+1+2+0+0+0 = **3**. Sum 310+164+27+3 = **504** = the six-day national increment
(6 604 − 6 100 = 504 ✓). Health zones: **60 of 151 (30 Aug) → 61 of 151 (40.4%) from 4 September** after Kayna
(North Kivu) — **one** new health zone in the cohort week against three in week 35 — with 246 of 3 104 health areas
(7.9%): Ituri 28/36, North Kivu **16/34**, Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34, Bas-Uélé 3/11.

**d) Affected countries — DRC only; Uganda excluded again.**

- **DRC — included, active.** SitRep N°114 (5 Sep): 6 604 confirmed cases, 3 175 confirmed deaths, CFR 48.1%, 61 of
  151 health zones in six provinces. `spread_summary.json` lines 800–801: `last_confirmed_case_date "2026-09-05"`,
  `status "active"`.
- **Uganda — EXCLUDED (no active transmission).** `spread_summary.json` lines 3609–3610: `status "ended"`,
  `last_confirmed_case_date "2026-06-21"`. **WHO external situation report 15 (data as of 23 August 2026)** —
  the newest and most authoritative statement in the repo — *"reports that Uganda has recorded 38 consecutive days
  without a new confirmed Bundibugyo virus disease case since the last patient was discharged on 16 July 2026, that
  all identified contacts completed follow-up with no further cases detected, and that its outbreak status is
  controlled, with 20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death … retained as
  historical totals."* The MoH declared the outbreak over on 28 July; the dashboard is now **42 days stale**
  (`numerical_data_uganda_metadata.json`) with 0 admissions and 0 active contacts, and
  `numerical_data_uganda_cases.csv` shows 0 new cases on every day since 22 June. Uganda's true cohort for
  31 Aug – 6 Sep is ≈ 0 cases and ≈ 0 deaths, so there is no occurrence cohort whose completeness can be assessed; a
  conditional profile is kept in §7 and deliberately **not** in the CSV. *(The task framing's parenthetical says
  "currently DRC and Uganda"; the repo evidence — WHO and the Uganda MoH — says Uganda ended. Data discipline
  decides it. The exclusion is a status judgement, reversible the moment a re-introduction is confirmed.)*
- **Also excluded:** France (single imported case; WHO 15 states France *"has recorded no new confirmed Bundibugyo
  virus disease case for 50 consecutive days since the imported case was discharged on 4 July 2026 … the outbreak
  there is considered over under WHO's norm of 42 days"*, `spread_summary.json` line 12688) and the unnamed European
  country that received a medevaced aid worker on 12 July — imported / medevac-only, no local transmission.

**e) Repo-series integrity — clean for the first time, and retrospectively repaired.** Every cohort row reconciles
exactly with the INSP narrative on all four confirmed-series columns:

| CSV date | CSV cases / deaths / recovered / isolation | narrative (SitRep) | status |
|---|---|---|---|
| 2026-08-30 | 6100 / 2950 / 1383 / 814 | N°108: 6 100 / 2 950 | clean ✓ (**repaired** — last round this row carried 39 in *cases* and 6 100 in *recovered*) |
| 2026-08-31 | 6186 / 3007 / 1409 / 830 | N°109: 6 186 / 3 007 | clean ✓ |
| 2026-09-01 | 6250 / 3039 / 1439 / 869 | N°110: 6 250 / 3 039 | clean ✓ |
| 2026-09-02 | 6342 / 3072 / 1475 / 770 | N°111: 6 342 / 3 072 | clean ✓ |
| 2026-09-03 | 6436 / 3095 / 1495 / 738 | N°112: 6 436 / 3 095 | clean ✓ |
| 2026-09-04 | 6522 / 3134 / 1516 / 817 | N°113: 6 522 / 3 134 | clean ✓ |
| 2026-09-05 | 6604 / 3175 / 1548 / 851 | N°114: 6 604 / 3 175 | clean ✓ (= GitHub `latest_value` on all four columns) |

The four column-shifted rows of last round (2026-08-23, -27, -29, -30) now read 5584/2680, 5863/2824, 6041/2911 and
6100/2950 — exactly the values the prior file reconstructed from the narrative — and **2026-08-25 now carries 2 744
deaths**, the value the last two rounds argued for on three independent arithmetic checks, confirmed by
`insp_parser_preferred_overrides`. This is the first round in the series in which no repair is needed, and it removes
a source of noise from §3.2.

Defects that remain: row **2026-08-05** still blank on cases/deaths/recovered (its gap fallback carries junk:
cases "1", deaths "850", recovered "1"); rows **2026-08-06/-07** and **2026-08-12/-13/-14** still lack `recovered`
(their fallbacks mislabel the case cumulative as recovered — 4665 / 4727 / 4843 — and the pipeline correctly dropped
it); the suspect columns end at 2026-08-04 (`latest_date` 2026-08-04, value 270) and 2026-07-11 (suspected deaths,
91); the column label `national_suspected_cases_in_isolation` remains wrong — it is *total patients in isolation*,
re-verified exactly in §3.4. All 17 `insp_gap_fallbacks` and the `insp_fallback` still carry
`downloaded_report: false`.

**f) Horizons.** `+1` **2026-09-13**, `+2` **2026-09-20**, `+3` **2026-09-27**, `+4` **2026-10-04**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 6 Sep + 21 d = 27 Sep, + 28 d = 34 − 30 = 4 Oct ✓).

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
| 2026-08-30 | 6 100 | 516 | 2 950 | 270 |
| **2026-09-06 (cohort)** | 6 604 @ 5 Sep | **504 in 6 observed days ⇒ ≈ 570 projected** | 3 175 @ 5 Sep | **225 in 6 observed days ⇒ ≈ 258 projected** |

Arithmetic: 6 604 − 6 100 = **504** cases and 3 175 − 2 950 = **225** deaths over the six days 31 Aug – 5 Sep.

Projection of the unobserved Sunday, using the two measured Sunday-to-week-mean ratios:

    Sun 23 Aug : 70 cases / (563/7 = 80.43) = 0.870 ;  38 deaths / (302/7 = 43.14) = 0.881
    Sun 30 Aug : 59 cases / (516/7 = 73.71) = 0.800 ;  39 deaths / (270/7 = 38.57) = 1.011
    mean Sunday factor : cases 0.835 , deaths 0.946

    cases  : solve S = 0.835 × (504 + S)/7  ⇒ 7S = 420.84 + 0.835S ⇒ 6.165S = 420.84 ⇒ S = 68.3
             ⇒ week 36 ≈ 504 + 68 = 572
    deaths : solve S = 0.946 × (225 + S)/7  ⇒ 6.054S = 212.85 ⇒ S = 35.2
             ⇒ week 36 ≈ 225 + 35 = 260

**Calibration of the same device two rounds ago:** it projected ≈ 575 cases and ≈ 308 deaths for w/e 23 Aug from six
observed days; realised 563 and 302 — errors of **+2.1%** and **+2.0%** (it over-predicts). Deflating by 2%:
**≈ 560–572 cases** and **≈ 255–260 deaths**. Central values carried forward: **≈ 570 cases, ≈ 258 deaths**.

Daily rates and ratios:

    w/e 30 Aug : 516 / 7 = 73.71 cases/day ; 270 / 7 = 38.57 deaths/day
    w/e 6 Sep  : 504 / 6 = 84.00 cases/day ; 225 / 6 = 37.50 deaths/day
    week-on-week (projected/realised) : 570 / 516 = 1.1047 (cases) ; 258 / 270 = 0.9556 (deaths)
    like-for-like six-day windows     : 504 / 457 = 1.1028 (cases) ; 225 / 231 = 0.9740 (deaths)
        (24–29 Aug: 6 041 − 5 584 = 457 cases ; 2 911 − 2 680 = 231 deaths)

**The two-week case decline has reversed**: 640 → 563 → 516 → **≈ 570**, +10% week-on-week on both the projected and
the like-for-like six-day comparison, while deaths continue to ease (−2.6% to −4.4%). WHO's newest 21-day comparison
points the other way: report 15 (data to 23 Aug) records a **−3.1%** change in confirmed cases over 3–23 August
relative to the preceding 21 days, but *"cautions … that [it] should be interpreted cautiously, given the small
magnitude of the decline and the potential influence of reporting delays and retrospective data reconciliation, and
that it does not yet provide clear evidence of declining transmission"* (`context_summary.json` line 4232). Weekly
equivalent of WHO's figure: 0.969^(1/3) = **0.9896**. The two readings again bracket the growth rate and are carried
as such in §4.1 (uniform occurrence weights) and §5 (implied counts).

### 3.2 Measured retrospective (backfill) magnitudes *inside the cohort week* — exactly zero on both metrics

Cases, day by day (stated new vs cumulative difference):

    31 Aug  6186 − 6100 = 86 ; stated 86  ⇒ 0
    1 Sep   6250 − 6186 = 64 ; stated 64  ⇒ 0
    2 Sep   6342 − 6250 = 92 ; stated 92  ⇒ 0
    3 Sep   6436 − 6342 = 94 ; stated 94  ⇒ 0
    4 Sep   6522 − 6436 = 86 ; stated 86  ⇒ 0
    5 Sep   6604 − 6522 = 82 ; stated 82  ⇒ 0
    ------------------------------------------------------
    Σ stated 504 = Σ cumulative 504 ; net retrospective 0 (0.00%)

Deaths, day by day (stated = community post-mortem + treatment-centre):

    31 Aug  3007 − 2950 = 57 ; stated 57 (43 + 14) ⇒ 0
    1 Sep   3039 − 3007 = 32 ; stated 32 (25 +  7) ⇒ 0
    2 Sep   3072 − 3039 = 33 ; stated 33 (24 +  9) ⇒ 0
    3 Sep   3095 − 3072 = 23 ; stated 23 (17 +  6) ⇒ 0
    4 Sep   3134 − 3095 = 39 ; stated 39 (30 +  9) ⇒ 0
    5 Sep   3175 − 3134 = 41 ; stated 41 (32 +  9) ⇒ 0
    ------------------------------------------------------
    Σ stated 225 = Σ cumulative 225 ; net retrospective 0 (0.00%)

Provincial corroboration (independent of the national line): **Ituri** 5 016 → 5 326 cases = +310 = stated
49+39+60+60+53+49 ✓, and 2 274 → 2 398 deaths = +124 = 87 community (21+13+12+10+16+15) + 37 intra-CTE
(10+6+6+3+7+5) ✓. **North Kivu** 836 → 1 000 cases = +164 = stated 32+20+25+25+31+31 ✓, and 566 → 659 deaths = +93 =
82 community (21+12+11+7+14+17) + 11 intra-CTE (2+0+2+2+1+4) ✓. North Kivu crossed **1 000 cumulative cases** on
5 September at a provincial CFR of 659/1 000 = **65.9%**, against Ituri's 2 398/5 326 = 45.0%.

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → w/e 2 Aug **−4** → w/e 9 Aug **0**
→ w/e 16 Aug **+1** → w/e 23 Aug **+2** → w/e 30 Aug **0** → w/e 6 Sep **0**. **Seven consecutive weeks with no
case-side dump.** Death side: **+15** (8 Aug, week 32) → **+3** (w33) → **0** (w34) → **0** (w35) → **0** (w36). A
grep of `spread_summary.json` and `context_summary.json` for "harmonis|retrospectiv|reconciliation|data correction"
returns no cohort-week event: the newest such items remain the 19 Aug Tshopo harmonisation (14 → 15) and the 22 Aug
Haut-Uélé reconciliation case, both in week 34. And `outdated_INSP_reports.csv` shows no report of the cohort week
superseded. The reading of the last six rounds is confirmed again: **the case aggregation backlog was discharged in
the 22 July integration of the harmonised Ituri and North Kivu databases and has not visibly rebuilt.**

**The death *attribution* backlog, by contrast, is now completely stalled.** Ituri treatment-centre deaths *"to be
allocated"* by health zone (`context_summary.json` line 4232):

    22 Aug 233 → 25 Aug 280 → 29 Aug 314 → 30 Aug 329 → 31 Aug 339 → 1 Sep 345 → (2 Sep 351)
         → 3 Sep 354 → 4 Sep 361 → 5 Sep 366

The chain is an exact identity against Ituri's own intra-CTE deaths of the day:

    329 + 10 = 339 ✓ (31 Aug)   339 + 6 = 345 ✓ (1 Sep)   345 + 6 = 351 (2 Sep, not printed)
    351 + 3 = 354 ✓ (3 Sep)     354 + 7 = 361 ✓ (4 Sep)   361 + 5 = 366 ✓ (5 Sep)
    329 + 37 = 366  where 37 = 10+6+6+3+7+5 = Ituri's intra-CTE deaths of the cohort week

⇒ **not one of the 329 previously unallocated deaths was cleared during the cohort week, and 100% of the week's
Ituri intra-CTE deaths were added unallocated.** Accrual is 37/6 = **6.17/day** against 12.0/day in week 35 and
15.3/day in week 34 — the *inflow* has slowed (because intra-CTE deaths fell, §3.6) but the *clearance rate is
exactly zero*. WHO 15 corroborates the stock independently: *"interpretation of recent health-zone mortality patterns
in Ituri is further limited by 250 cumulative deaths that had not yet been assigned to a health zone as of 23 August
2026"* — consistent with INSP's 233 on 22 August.

Qualification, unchanged: these deaths **are already in the national cumulative** — what is pending is their
*health-zone attribution*. They therefore do not inflate horizon-0 truncation of the national death count; they are
direct in-repo evidence that the **attribution** leg for deaths has stopped resolving at all, which is why the death
CDF carries a heavier far tail than the case CDF and a heavier one than last round (§4.4).

**A second measured one-week refill, faster than the first.** The national contacts-to-follow base
(`npi_summary.json` line 1520, `context_summary.json` line 5021) collapsed on 1 September and refilled within three
days:

    31 Aug 25 560  →  1 Sep 18 784   (−6 776 , −26.51%)
    2 Sep  20 711   (+1 927  = 28.4% of the gap recovered)
    3 Sep  24 497   (+5 713  = 84.3% of the gap recovered)
    4 Sep  25 500   (+6 716  = 99.1% of the gap recovered)
    5 Sep  23 880

Last round's comparable episode (22 August, 23 492 → 17 127, −27.1%) refilled in **1–5 days**; this one refilled
**99% within 3 days**. Two independent measurements now bound the *pure aggregation / transmission* component of the
delay at **≤ 3–5 days**, and this is what pins most of the mass of the `+1` bar rather than the `+3`/`+4` tail.

### 3.3 Confounders: laboratory and alert performance clearly better; mortality ascertainment in Ituri clearly worse

*Laboratory throughput and positivity — a complete six-day national enumeration, new this round*
(`npi_summary.json` line 2906; Africa CDC corroborates 2–4 Sep sample-for-sample in the same block):

| day | Ituri | North Kivu | Haut-Uélé | Bas-Uélé | Tshopo | national |
|---|---|---|---|---|---|---|
| 31 Aug | 255 / 49 (19.2%) | 224 / 32 (14.2%) | 18 / 5 (27.7%) | 5 / 0 | 4 / 0 | **506 / 86 = 17.00%** |
| 1 Sep | 347 / 39 (11.2%) | 110 / 20 (18.1%) | 26 / 4 (15.3%) | 1 / 0 | — | **484 / 63 = 13.02%** |
| 2 Sep | 267 / 60 (22.5%) | 110 / 25 (22.7%) | 21 / 5 (23.8%) | 4 / 0 | 6 / 2 (33.3%) | **408 / 92 = 22.55%** |
| 3 Sep | 287 / 60 (20.9%) | 176 / 25 (14.2%) | 37 / 9 (24.3%) | 8 / 0 | 6 / 0 | **514 / 94 = 18.29%** |
| 4 Sep | 341 / 53 (15.5%) | 189 / 31 (16.4%) | 37 / 2 (5.4%) | 5 / 0 | 3 / 0 | **575 / 86 = 14.96%** |
| 5 Sep | 292 / 49 (16.8%) | 96 / 31 (32.3%) | 8 / 2 (25.0%) | 3 / 0 | 5 / 0 | **404 / 82 = 20.30%** |

    Σ samples  = 506 + 484 + 408 + 514 + 575 + 404 = 2 891   ⇒ mean volume 481.8 / day
    Σ positives=  86 +  63 +  92 +  94 +  86 +  82 =   503
    week-36 positivity = 503 / 2 891 = 17.399%  →  17.40%

    comparators : week 35 — one enumerated day only (25 Aug, 430 / 57 = 13.26%), week positivity *derived* 17.14%
                  week 34 — mean volume 441.3 , positivity 20.32%
                  week 33 — mean volume 424.25, positivity 21.6%
    ⇒ volume +9.2% on week 34 (+12.1% on the single week-35 day) ; positivity −2.92 points on week 34

Two things follow. First, **last round's derived 17.14% is vindicated**: the measured value is 17.40%, an error of
0.26 points, so the one-day-volume device used in earlier rounds was sound. Second, the positives reconcile exactly
with the confirmations: 86, 63(+1 Tshopo case not in the lab table), 92, 94, 86, 82 against the reported 86, 64, 92,
94, 86, 82 — i.e. **a day's positives are that day's national confirmations**, so the laboratory-to-report step is
same-day and the delay sits *upstream* of the laboratory, in specimen collection and transport.

*The living / deceased split of the positives — the key new measurement.* Line 2906 splits every day's positives:

    Ituri     deceased 21 + 13 + 12 + 10 + 16 + 15 =  87 ; living 28 + 26 + 48 + 50 + 37 + 34 = 223
    North Kivu deceased 21 + 12 + 11 +  7 + 14 + 17 =  82 ; living 11 +  8 + 14 + 18 + 17 + 14 =  82
    Haut-Uélé  deceased  1 +  1 +  0 +  0 +  0 +  0 =   2 ; living 25
    Tshopo                                            0 ; living 2
    ------------------------------------------------------------------------------------------------
    Σ deceased-at-confirmation = 87 + 82 + 2 = 171   Σ living-at-confirmation = 223 + 82 + 25 + 2 = 332
    171 + 332 = 503 ✓ ; and 171 = the week's stated community deaths (43+25+24+17+30+32) ✓ exactly

So of the week's 504 confirmations, **171 (33.93%) were confirmed post-mortem** and **332 (65.87%) were alive at
confirmation** — a *direct measurement* of the ascertainment-pathway mix that every prior round had to infer from the
community-death share. Living confirmations per day: 332/6 = **55.3** against week 35's implied (516 − 171)/7 =
**49.3**, i.e. **+12.2%**.

*Alert verification recovered sharply, reversing three weeks of decline* (`context_summary.json` line 5021,
`npi_summary.json` line 673; 2 Sep verification from Africa CDC's corroboration in the same block):

| day | alerts | verified | % | validated | % | investigated | transferred |
|---|---|---|---|---|---|---|---|
| 31 Aug | 2 445 | 2 056 | 84.1 | 454 | 18.6 | **100.0** | 246 |
| 1 Sep | 1 705 | 1 632 | 95.7 | 348 | 20.4 | **100.0** | 186 |
| 2 Sep | 2 610 | 2 585 | 99.0 | 433 | 16.6 | **100.0** | 240 |
| 3 Sep | 1 792 | 1 512 | 84.4 | 345 | 19.3 | **100.0** | 190 |
| 4 Sep | 2 144 | 1 955 | 91.2 | 399 | 18.6 | **100.0** | 222 |
| 5 Sep | 1 628 | 1 369 | 84.1 | 286 | 17.6 | **100.0** | 136 |

    Σ alerts 12 324 ; Σ verified 11 109 ⇒ mean verification = 11 109 / 12 324 = 90.14%
        (week 35: 86.53% ; week 34: 87.57% ; week 33: 91.94%)      ⇒ +3.61 points, first rise in four weeks
    Σ validated 2 265 ⇒ mean validated-suspect inflow = 2 265 / 6 = 377.50 / day
        (week 35: 357.86 ; week 34: 334.5)                         ⇒ +5.5%
    investigation of validated suspects = 100.0% on all six days   (second consecutive week)
    Σ transferred 1 220 ⇒ 203.33 / day (week 35: 193.4)            ⇒ +5.1%
    South Kivu transmitted nothing on 5 September; five of six provinces reported on 3 and 5 September

**But the alert flow is violently unstable, and INSP itself says so** (`context_summary.json` line 25566):
1 628 → 2 445 (**+50.2%**) → 1 705 (−30.3%) → 2 610 (**+53.1%**) → 1 792 (−31.3%) → 2 144 (+19.6%) → 1 628 (−24.1%).
INSP *"states that this evolution requires a verification of the completeness and of the temporal scope of the
reporting"*, and Africa CDC repeats the caution, *"describing the 50.2% spike in alerts as requiring urgent
data-quality verification of reporting completeness and reporting-period scope."* This is the single most explicit
in-repo statement that the reporting *period* attribution of the current week's data is uncertain, and it is why the
`+1`/`+2` intervals stay wide (§4.5).

*Contact follow-up above the operational threshold on every cohort day for the first time* (`npi_summary.json`
line 1520, with denominators):

| day | rate | followed / to follow | weakest provinces |
|---|---|---|---|
| 31 Aug | 88.0% | 22 499 / 25 560 | Bas-Uélé, Haut-Uélé |
| 1 Sep | 89.0% | 16 719 / 18 784 | Bas-Uélé 61.7 |
| 2 Sep | 86.5% | 17 910 / 20 711 | Tshopo 59.8, Bas-Uélé 67.0, Haut-Uélé 80.0, NK 84.9 |
| 3 Sep | 88.5% | 21 678 / 24 497 | Bas-Uélé 69.6, Tshopo 68.1 |
| 4 Sep | 85.9% | 21 909 / 25 500 | Haut-Uélé 72.1, Tshopo 73.9, NK 83.3 |
| 5 Sep | 85.7% | 20 459 / 23 880 | Haut-Uélé 70.1, Bas-Uélé 70.4, Tshopo 69.6, NK 83.5 |

    mean = (88.0 + 89.0 + 86.5 + 88.5 + 85.9 + 85.7) / 6 = 523.6 / 6 = 87.27%
    (week 35: 84.03% ; week 34: 84.05%)  ⇒ +3.24 points, and above the 85% threshold on 6 of 6 days
    (week 35 was below it on 4 of 7)     ⇒ still below INSP's 95% target
    Bas-Uélé improved from 48–63% (week 35) to 61.7–70.4%; North Kivu, the fastest-growing focus, sits at 83.3–90.1%

*Ring opening flat and low; decontamination teams short* (`context_summary.json` lines 1087, 15944, 2059):

    Ituri : 16/30 (53.3%) 31 Aug ; 19/45 (42.2%) 1 Sep ; 18/55 (32.7%) 2 Sep ;
            20/27 (74.1%) 3 Sep ; 12/41 (29.0%) 4 Sep ; 18/60 (30.0%) 5 Sep
    aggregate = 103 / 258 = 39.92%   (week 35 aggregate 67 / 170 = 39.41%)   ⇒ flat
    mean of daily rates = 261.3 / 6 = 43.55%   (week 35: 43.93%)             ⇒ flat
    household decontamination 92.9 / 97.4 / 93.0 / 92.7 / 97.2 / 90.9% — high and stable
    North Kivu : 10/30 (33.3%) and 19/38 (50.0%), but household decontamination only 28.6% and 40.0%
    Mandima was "deprived of infection-prevention activities altogether for want of inputs" on 5 September

*Post-mortem ascertainment in Ituri deteriorated badly, and refusals surged* (`context_summary.json` lines 13630,
12472):

| day | Ituri death alerts | swabbed | coverage | safe burials | bodies refused (resistance) |
|---|---|---|---|---|---|
| 31 Aug | 93 | 61 | 65.6% | 71 | 9 (+10 technical) |
| 1 Sep | 126 | 65 | 51.6% | 77 (61.1%) | **42** |
| 2 Sep | 91 | 56 | 61.5% | 72 | 11 |
| 3 Sep | 83 (incl. 10 carried over) | 48 | 57.8% | 62 | 8 |
| 4 Sep | 80 (incl. 6 carried over) | 52 | 65.0% | 59 | 7 |
| 5 Sep | 104 (incl. 7 carried over) | 56 | 53.8% | 71 | **30** |

    Ituri swab coverage = Σ 338 / Σ 577 = 58.58%   (week 35, same arithmetic on its two enumerated days:
                                                    (62 + 48) / (83 + 83) = 110 / 166 = 66.27%)  ⇒ −7.7 points
    bodies lost to community resistance = 9 + 42 + 11 + 8 + 7 + 30 = 107 in six days = 18.5% of Ituri's death alerts
                                          (week 35 documented only 9 on each of two days)
    a member of the Ituri decontamination and burial team was killed at Bambu and two others assaulted at Makabo

**North Kivu, however, swabs essentially every body**, and it now carries 41% of the national deaths: 45 of 46
(97.8%) on 3 September with the single failure caused by resistance at Mataba, **44 of 44 (100%) on 4 September with
no failure**, 51 bodies on 1 September and 64 on 2 September with no failure recorded (though 16–21 files were carried
over). This split is what saves the national death-ascertainment number (§3.6).

*Community resistance is the fastest-deteriorating signal* (lines 9020, 9563, 12472): **21 refusals of isolation** in
Ituri on 2, 3 and 4 September and 19 on 5 September (Rwampara, Bunia, Tchomia, Lolwa); two suspected cases escaped
from Mangala at night; a live alert validated at an Ituri point of control on 2 September was isolated but refused
transfer; and on 5 September INSP records **2 581 refusals of screening and 2 998 refusals of handwashing in Ituri**
plus 228 screening refusals in Haut-Uélé, *"motivated by rumours that the water is poisoned and that the
thermal-scanner (thermoflash) devices are harmful."*

*Points of entry: reporting completeness flat, functionality collapsing* (lines 5625, 14188):

    national point-of-entry reporting completeness : 79.13% (91/115) 1 Sep ; 82.8% (96/116) 2 Sep ;
                                                    86.3% 3 Sep ; 78.9% 4 Sep ; 84.6% 5 Sep
    mean over the five enumerated days = 411.73 / 5 = 82.35%   (week 35: 82.26%)  ⇒ flat
    but on 5 September only 31.8% of strategic points of entry and control were functional nationally —
        Ituri 9.1% (1 of 11), Haut-Uélé 55.0% — with up to eight Ituri points of control on strike for
        want of payment (2 Sep), Bas-Uélé transmitting no report at all on 3 and 4 September, Tshopo's
        activated points falling from 18 to 12 of 30, and five Haut-Uélé points transmitting nothing "for
        want of a connection"

*Bed pressure remains a North Kivu story* (line 11948, cross-checked against `pharma_summary.json` lines 1017/1870):
North Kivu occupancy 105.5% (1 Sep) → 118.6% → 102.7% → 107.7% → **115.0% (5 Sep, 253 patients for 220 beds)**,
against Ituri 44.4–57.7% (510 of 978 on 5 Sep); *"some patients consequently being cared for in non-dedicated
health-care facilities"* on 2 September. Ituri's Nizi, Mambasa, Mandima, Lita and Logo sites are saturated for
suspects and the Centre Médical Évangélique for confirmed cases. Recoveries accelerated: 1 383 → 1 548 = **+165 in
six days (27.5/day)** against week 35's +168 in seven days (24.0/day), **+14.6%**.

*A new, explicitly unquantified mortality signal*: on 3 September *"the laboratory and surveillance teams of Bas-Uele
were supported for the preliminary investigation of the increasing number of deaths recorded in the Buta health zone,
both in health-care establishments and in the community"* (`npi_summary.json` line 796), and the risk block
(`context_summary.json` line 9904) lists Buta and additional Tshopo health zones among the drivers of potential
onward spread. That is a candidate future backlog and is one reason the `+3`/`+4` tail is not cut further.

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation by province (`context_summary.json` line 11948, corroborated by `pharma_summary.json`
lines 1017 and 1870), reconciled against the CSV's `national_suspected_cases_in_isolation` column:

| day | Ituri | North Kivu | Haut-Uélé | Tshopo | South Kivu | Bas-Uélé | CSV national |
|---|---|---|---|---|---|---|---|
| 31 Aug | *(≈540 suspect-equiv., §below)* | | | | | | **830** |
| 1 Sep | 564 | 232 | 62 | 3 | 8 | 0 | **869** = 564+232+62+3+8 ✓ |
| 2 Sep | 434 | 261 | 56 | 7 | (11) | 1 | **770** = 758 + 12 ✓ |
| 3 Sep | 434 | 225 | 62 | 6 | (10) | 1 | **738** = 727 + 11 ✓ |
| 4 Sep | 495 | 237 | 62 | 7 | 16 | 0 | **817** = 495+237+62+7+16 ✓ (exact) |
| 5 Sep | 510 | 253 | 65 | 6 | 17 | 0 | **851** = 510+253+65+6+17 ✓ (exact) |

Three exact reconciliations (1, 4 and 5 Sep) again confirm the CSV column is *total patients in isolation*, not
"suspected cases in isolation" as labelled. (The Haut-Uélé value for 1 September is recovered as a residual:
869 − 564 − 232 − 3 − 8 = 62, matching its 3 and 4 September readings ✓.)

Suspect-only stock, using the suspect shares measured in the same block in mid-August — Ituri **0.60**,
North Kivu **0.82**, Haut-Uélé **0.32**, Tshopo 0.60, South Kivu **1.00**, Bas-Uélé 0.00:

    1 Sep : 564×.60=338.4 + 232×.82=190.2 + 62×.32=19.8 + 3×.60=1.8 + SK  8 = 558.3
    2 Sep : 434×.60=260.4 + 261×.82=214.0 + 56×.32=17.9 + 7×.60=4.2 + SK 11 = 507.5
    3 Sep : 434×.60=260.4 + 225×.82=184.5 + 62×.32=19.8 + 6×.60=3.6 + SK 10 = 478.3
    4 Sep : 495×.60=297.0 + 237×.82=194.3 + 62×.32=19.8 + 7×.60=4.2 + SK 16 = 531.4
    5 Sep : 510×.60=306.0 + 253×.82=207.5 + 65×.32=20.8 + 6×.60=3.6 + SK 17 = 554.9
    mean suspect share of the national total over these five days = 0.65044
    31 Aug (provincial split not published) : 830 × 0.65044 = 539.9

    mean stock over the six cohort days = (539.9+558.3+507.5+478.3+531.4+554.9)/6 = 3 170.3 / 6 = 528.4
    mean daily inflow (validated suspects, §3.3)                                  = 377.5

    mean residence = 528.4 / 377.5 = 1.3996 d   (excluding South Kivu: 516.4 / 377.5 = 1.368 d)
    ⇒ take **1.39 d**       (prior rounds 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → **1.39**)

**The lab/isolation leg shortened by 0.13 d**, its first fall in three weeks: the inflow rose 5.5% (357.9 → 377.5)
while the stock fell 4.6% (554.1 → 528.4). Honest range **1.37–1.40 d**.

### 3.5 Right-truncation flags, explicit

- INSP's standing footnote — *"the fluctuations of an epidemic curve showing sustained transmission … must be
  interpreted with caution because of **notification delays and the progressive consolidation of the data**"* — is
  quoted for every report through 4 August in `context_summary.json` line 4232, with the companion statements that
  *"the most recent period of the curve is explicitly flagged as potentially incomplete"* and that the symptom-onset
  curve is *"again being shaded as potentially incomplete."*
- **WHO report 15 (data as of 23 August, new this round) is an explicit right-truncation warning about the current
  period**: the −3.1% 21-day case change *"should be interpreted cautiously, given the small magnitude of the decline
  and the potential influence of reporting delays and retrospective data reconciliation"*, and *"where fatal
  infections are more consistently ascertained than non-fatal ones, a reduction in reported cases without a
  corresponding reduction in deaths — as in Bunia, where deaths rose 29.8% while reported cases fell 6.6% — may
  reflect differences in case ascertainment, reporting delays or the lag between case detection and death rather than
  a true decline in transmission."* That is WHO stating, on this outbreak, that reported case declines are delay-
  contaminated — exactly the quantity being estimated here.
- **INSP's own call for verification of the reporting period**: on 31 August, faced with a +50.2% alert jump, INSP
  *"states that this evolution requires a verification of the completeness and of the temporal scope of the
  reporting"* (line 25566).
- **Onset-date completeness of the curve, unchanged and still the newest reading:** **2 567 / 3 360 = 76.4%** at
  27 July (line 13257) and **3 066 / 3 874 = 79.1%** at 3 August (line 4232). Roughly **one confirmed case in five
  still never acquires an onset date**. The mortality pyramid stood at **864 of the confirmed deaths (58.1% of the
  1 487 at 27 July)** — the structural reason death *attribution* drags behind death *confirmation*.
- WHO, 14 June and unretracted: case identification in newly reporting health zones *"may reflect previously
  undetected transmission rather than recent introduction … transmission had likely been occurring in some of these
  areas for several weeks before the first cases were confirmed"*. WHO 15 adds that **six health zones were affected
  for the first time during 3–23 August** (Mutwanga, Gombari, Bafwasende, Tshopo, Buta, Viadana) while **ten
  previously affected zones reported no confirmed case in that period** — churn in both directions. Only **one** new
  zone entered inside the cohort week (Kayna, North Kivu, 4 Sep).
- Late presentation persists (line 21503): seven Ituri admissions *"arrived at an advanced stage of disease"* on the
  newest such reading, and WHO judges that *"the persistently high proportion of community deaths highlights
  continued challenges with early detection, referral and timely access to treatment."*

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the cohort week = 225 / 504 = 0.4464
    (w/e 30 Aug 270/516 = 0.5233 ; w/e 23 Aug 302/563 = 0.5364 ; w/e 16 Aug 367/640 = 0.5734)
    incremental CFR fell for a third week: 57.3% → 53.6% → 52.3% → 44.6%
    and the CUMULATIVE CFR FELL FOR THE FIRST TIME: 48.36% (2 950/6 100) → 48.08% (3 175/6 604)

Community-death share of confirmed deaths, national, 31 Aug – 5 Sep (§2c):

    community : 43 + 25 + 24 + 17 + 30 + 32 = 171
    total     : 57 + 32 + 33 + 23 + 39 + 41 = 225
    share     : 171 / 225 = 0.7600  ⇒ take **0.76**   (prior rounds 0.68 → 0.62 → 0.59 → 0.63)

The share jumped 12.7 points, but **not because post-mortem ascertainment grew relative to the epidemic** — it grew
because intra-CTE deaths collapsed:

    community deaths / day : week 35  171/7 = 24.4  →  week 36  171/6 = 28.5   (+16.7%)
    intra-CTE deaths / day : week 35   99/7 = 14.1  →  week 36   54/6 =  9.0   (−36.2%)
    recoveries      / day  : week 35  168/7 = 24.0  →  week 36  165/6 = 27.5   (+14.6%)

**Pathway mix as fractions of the week's CASES, measured directly from the laboratory living/deceased split (§3.3)
rather than inferred:**

    post-mortem-confirmed (community deaths)      : 171 / 504 = 0.3393   (prior round, inferred: 0.3314)
    confirmed alive, then died in a treatment centre :  54 / 504 = 0.1071   (prior round: 0.1919)
    confirmed alive and surviving                 : 279 / 504 = 0.5536   (prior round: 0.4767)
                                                    (0.3393 + 0.1071 + 0.5536 = 1.0000 ✓)

So the *post-mortem* pathway's weight is essentially unchanged (0.331 → 0.339); what changed is a large shift out of
the "died in care" group into the "survived" group. That is a case-management improvement, and it *shortens* the
average case pathway because in-facility deaths are late presenters.

Legs, all traceable in-repo:

- **onset → death: median 8 days** — WHO, still the newest such figure (`context_summary.json` line 21503): *"a
  median interval of eight days from symptom onset to death, with almost half of deaths occurring within the first
  week of illness."*
- **death → swab ≈ 1.20 d**, computed as a *death-weighted provincial blend* because the death mix moved decisively
  to North Kivu. Cohort-week deaths: Ituri 124 (55.1%), North Kivu 93 (41.3%), others 8 (3.6%). Calibration
  (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d, so
  slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.5858 : 1.4 − 1.3746×(0.5858 − 0.549) = 1.4 − 0.051 = 1.349 d
      North Kivu , coverage ≈0.985 : 1.4 − 1.3746×(0.985 − 0.549) = 0.801 d → floored at 0.90 d
                                     (outside the calibration range; a same-day-plus-transport floor)
      others     , coverage ≈0.60  : 1.4 − 1.3746×0.051 = 1.330 d
      blend : 0.551×1.349 + 0.413×0.90 + 0.036×1.330 = 0.7435 + 0.3717 + 0.0479 = 1.163 d
      ⇒ take **1.20 d** (nudged up for the North Kivu extrapolation and its 16–21 carried-over files)
      Ituri-only alternative, as used in prior rounds: **1.35 d** — carried in §6.

- **swab → national report = 1.39 d** (§3.4).
- **contact-derived detection share ≈ 0.24** — raised one point from 0.23 because national contact follow-up was
  above the 85% threshold on **all six** cohort days for the first time (mean 87.27% vs 84.03%), every validated
  suspect was investigated on all six days, the validated-suspect inflow rose 5.5% and transfers 5.1%, and Bas-Uélé
  climbed from 48–63% to 62–70%. Capped low because Ituri ring opening is flat at ~40%, North Kivu decontaminates
  only 29–40% of identified households, Haut-Uélé fell to 70–72% follow-up by 5 September, Tshopo to 60–74%, and
  Africa CDC's cumulative linkage estimate remains 15–20% with *"transmission largely occurring outside known contact
  chains."*

Weighted mean occurrence(onset) → national-report for **cases** (the 4.25 / 8.625-day contact-derived and
late-presenter legs of the prior round each embed the lab leg, so both are shortened by the 0.13 d of §3.4):

    0.3393 × 10.59 d  (community death: 8.0 onset→death + 1.20 to swab + 1.39 lab)      = 3.5922
  + 0.1071 ×  8.12 d  (late admission ≈ 6.73 d after onset, + 1.39 lab)                 = 0.8697
  + 0.5536 ×  7.45 d  (0.24 × 4.12 contact-derived + 0.76 × 8.495 late presenter)       = 4.1243
  = **8.59 days**       (prior round 8.78 d)

Decomposition of the −0.19 d: shorter lab leg (−0.13 d at weight ≈1 ⇒ −0.130); mix shift of 0.085 of weight from the
8.12-day in-facility-death pathway to the 7.45-day surviving-case pathway (−0.085 × 0.67 ⇒ −0.057); shorter
death→swab leg (−0.05 × 0.339 ⇒ −0.017); higher contact-derived share (0.01 × (4.12 − 8.495) × 0.554 ⇒ −0.024);
slightly heavier post-mortem weight (+0.008 at ~3 d above the mean ⇒ +0.024). Net ≈ −0.204, and 8.78 − 0.20 = 8.58 ✓.

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~76% of them, and near-simultaneous
for the treatment-centre fraction:

    core mean = 0.76 × (1.20 swab + 1.39 lab + 1.0 provincial aggregation) + 0.24 × 1.72
              = 0.76 × 3.59 + 0.24 × 1.72 = 2.7284 + 0.4128 = **3.14 d**   (prior round 3.06 d)

That 3.14 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset the
prior round used (its median 4.26 d against a core mean of 3.06 d, i.e. +1.20 d) places the distribution's median at
**≈ 4.34 d**, and its mean is much larger, because a large minority of deaths reach the national count days-to-weeks
late: **107 bodies could not be swabbed in Ituri for community resistance in six days** (18.5% of its death alerts),
Ituri's swab coverage fell to 58.6%, **not one of the 329 previously unallocated Ituri treatment-centre deaths was
cleared during the cohort week** while 37 more were added, the mortality pyramid stands at 58.1% against 79.1% for the
onset curve, Haut-Uélé's cumulative deaths were raised 30 → 34 retrospectively on 2 Aug, nine North Kivu deaths were
*"attached retrospectively"* on 2 Aug, 8 August's cumulative advanced +44 against 29 stated deaths (+15 late), 174 of
470 deaths in w/e 26 Jul were retrospective, and 45 previously un-notified community deaths surfaced in a *single*
Mongbwalu-area record review.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 / 0.4 — reinstated.** Because the anchor (Sat 5 Sep) falls one day short
of the cohort week-end (Sun 6 Sep), "this week's report" is ambiguous and the blend used in every round up to
2026-08-25 returns:

- **A — anchor-limited, weight 0.6** (what the repo actually holds): cut-offs **5, 12, 19, 26 Sep, 3 Oct**. Sunday
  6 September has had *no* reporting opportunity at all, so `F(−1) = 0` for it.
- **B — week-end convention, weight 0.4** (the week's report deemed to close on Sunday 6 September, which INSP will
  publish on 7 September as N°115): cut-offs **6, 13, 20, 27 Sep, 4 Oct**.

Days available (occurrence day → days to each cut-off):

| occurrence day | A: h=0 | A:+1 | A:+2 | A:+3 | A:+4 | | B: h=0 | B:+1 | B:+2 | B:+3 | B:+4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 31 Aug | 5 | 12 | 19 | 26 | 33 | | 6 | 13 | 20 | 27 | 34 |
| Tue 1 Sep | 4 | 11 | 18 | 25 | 32 | | 5 | 12 | 19 | 26 | 33 |
| Wed 2 Sep | 3 | 10 | 17 | 24 | 31 | | 4 | 11 | 18 | 25 | 32 |
| Thu 3 Sep | 2 | 9 | 16 | 23 | 30 | | 3 | 10 | 17 | 24 | 31 |
| Fri 4 Sep | 1 | 8 | 15 | 22 | 29 | | 2 | 9 | 16 | 23 | 30 |
| Sat 5 Sep | 0 | 7 | 14 | 21 | 28 | | 1 | 8 | 15 | 22 | 29 |
| Sun 6 Sep | −1 | 6 | 13 | 20 | 27 | | 0 | 7 | 14 | 21 | 28 |

The `horizon_week_ending` recorded in the CSV is always `current_week_ending + 7k` (13, 20, 27 Sep, 4 Oct), i.e. the
convention-B calendar; convention A shifts the *evaluation* cut-off one day earlier within each of those weeks.

**Within-week occurrence weights — uniform again.** The two growth signals point in opposite directions once more:
the INSP week-on-week case ratio is **1.1047** (like-for-like six-day, 1.1028) while WHO 15's 21-day comparison gives
**−3.1%**, i.e. a weekly 0.9896. Uniform weights are the neutral compromise and import no growth assumption:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

With uniform weights the weighted sum is just the arithmetic mean of the seven `F` values.

**`π`.** `π_cases = 0.74` (**up two points** from 0.72) and `π_deaths = 0.85` (**up two points** from 0.83). This is
the largest single-round move in the series, and it is deliberate: this is the first round with a complete six-day
national laboratory enumeration, so the detection evidence is measured rather than derived.

For the increase in `π_cases`:
- **the cumulative CFR fell for the first time in the outbreak**, 48.36% → 48.08%, and the incremental CFR fell
  52.3% → 44.6%: the marginal case being detected is increasingly a *living* one;
- **living confirmations rose 12.2%** per day (49.3 → 55.3), while post-mortem confirmations were flat at 171/week —
  detection is growing in the pathway that under-ascertainment suppresses;
- **laboratory volume +9.2%** on week 34 at **positivity −2.9 points** (17.40% measured on six days vs 20.32%), and
  the day's positives equal the day's confirmations on all six days, so the laboratory step adds no delay;
- **alert verification recovered +3.6 points to 90.14%**, reversing three consecutive weekly falls;
- **contact follow-up above the 85% threshold on all six days** (mean 87.27% vs 84.03%), with Bas-Uélé up from
  48–63% to 62–70%;
- investigation of validated suspects **100% on all six days** (second week), validated inflow **+5.5%**, transfers
  **+5.1%**;
- the **lab/isolation residence shortened** 1.52 → 1.39 d, and **recoveries rose 14.6%** per day;
- **zero retrospective additions on both metrics on all six days**, no cohort-week report superseded, and — for the
  first time — **no column repair needed anywhere in the cohort week**;
- the 1 September contacts-to-follow hole refilled **99% within 3 days**, faster than the 1–5 days measured a week
  earlier;
- only **one** new health zone (Kayna) entered, against three last week — less dilution into weak-reporting areas.

Against:
- **Ituri post-mortem swab coverage fell 66.3% → 58.6%** and **107 bodies were lost to community resistance in six
  days** (42 on 1 Sep, 30 on 5 Sep), with a burial-team member killed at Bambu;
- **2 581 screening refusals and 2 998 handwashing refusals in Ituri on 5 September**, driven by poisoning rumours;
  19–21 isolation refusals a day; escapes from Mangala;
- the **alert flow swung ±50%** day to day and **INSP itself demands "a verification of the completeness and of the
  temporal scope of the reporting"**;
- only **31.8% of strategic points of entry functional nationally on 5 September (Ituri 9.1%)**, with strikes for
  non-payment, Bas-Uélé transmitting nothing on 3–4 Sep and South Kivu nothing on 5 Sep;
- **North Kivu over-saturated all week** (102.7–118.6%), patients cared for in non-dedicated facilities, and its
  contact follow-up at 83.3–85.1% — the fastest-growing focus is the one under capacity stress;
- Ituri ring opening flat at ~40% with decontamination-team shortages and **Mandima with no IPC activity at all on
  5 September for want of inputs**;
- an unquantified excess-mortality signal under investigation at **Buta (Bas-Uélé)**;
- onset-date completeness still 79.1% (3 Aug) — one confirmed case in five never acquires an onset date.

For the increase in `π_deaths`, the decisive arithmetic is the **death-weighted** post-mortem swab coverage, which
rose even as Ituri's fell, because the death mix moved to a province that swabs everything:

    Ituri 124 deaths (55.1%) at 58.6% coverage ; North Kivu 93 (41.3%) at ≈98.5% ; others 8 (3.6%) at ≈60%
    death-weighted national coverage = 0.551×0.586 + 0.413×0.985 + 0.036×0.60 = 0.323 + 0.407 + 0.022 = 0.751
    (week 35, on the Ituri-dominated mix then prevailing: ≈0.66)

Implied true CFR = 48.08% × 0.74 / 0.85 = **41.9%** (prior rounds 40.8%, 41.5%, 42.0%). The series has stopped
rising, which is the first sign that the `π_deaths / π_cases` ratio is no longer being squeezed. INSP's own reading —
high lethality *"compatible with late detection of cases and under-notification of less severe forms"* — is why
`π_deaths > π_cases`.

**Case CDF (DRC), median 8.59 d, `π = 0.74`** (the prior round's CDF time-scaled by 8.59/8.78 = 0.97836, which
preserves its shape):
F(0)=.012 F(1)=.033 F(2)=.070 F(3)=.127 F(4)=.185 F(5)=.245 F(6)=.313 F(7)=.386 F(8)=.460 F(9)=.526 F(10)=.586
F(11)=.637 F(12)=.681 F(13)=.719 F(14)=.752 F(15)=.781 F(16)=.806 F(17)=.828 F(18)=.847 F(19)=.863 F(20)=.878
F(21)=.891 F(22)=.902 F(23)=.912 F(24)=.920 F(25)=.928 F(26)=.935 F(27)=.942 F(28)=.947 F(29)=.952 F(30)=.957
F(31)=.961 F(32)=.964 F(33)=.967 F(34)=.970.
(Median: 8 + (.500 − .460)/(.526 − .460) = 8 + .040/.066 = **8.606 d** ≈ 8.59 ✓; unimodal density, mode at d = 8,
peak increment .074.)

**Death CDF (DRC), median 4.34 d, `π = 0.85`, heavier far tail than last round** (prior CDF time-scaled by
4.34/4.26 = 1.01878, i.e. stretched, with F(4) set to .4775 to hit the median exactly):
F(0)=.043 F(1)=.136 F(2)=.255 F(3)=.370 F(4)=.4775 F(5)=.544 F(6)=.601 F(7)=.647 F(8)=.685 F(9)=.718 F(10)=.746
F(11)=.770 F(12)=.791 F(13)=.810 F(14)=.826 F(15)=.840 F(16)=.853 F(17)=.865 F(18)=.876 F(19)=.885 F(20)=.893
F(21)=.900 F(22)=.907 F(23)=.913 F(24)=.919 F(25)=.925 F(26)=.930 F(27)=.934 F(28)=.938 F(29)=.942 F(30)=.946
F(31)=.949 F(32)=.952 F(33)=.955 F(34)=.958.
(Median: 4 + (.500 − .4775)/(.544 − .4775) = 4 + .0225/.0665 = **4.338 d** ✓; F(34) = .958 against .970 for cases —
and against .960 for deaths last round, the deliberately *heavier* far tail forced by the stalled health-zone
allocation; mode at d = 2.)

### 4.2 Worked arithmetic — DRC cases

Convention **A** (cut-offs 5, 12, 19, 26 Sep, 3 Oct; Sunday 6 Sep contributes F = 0 at h = 0):

    h=0 (d = 5,4,3,2,1,0,−1) : .245+.185+.127+.070+.033+.012+0     = 0.672 ⇒ 0.0960000
    +1  (d = 12…6)           : .681+.637+.586+.526+.460+.386+.313  = 3.589 ⇒ 0.5127143
    +2  (d = 19…13)          : .863+.847+.828+.806+.781+.752+.719  = 5.596 ⇒ 0.7994286
    +3  (d = 26…20)          : .935+.928+.920+.912+.902+.891+.878  = 6.366 ⇒ 0.9094286
    +4  (d = 33…27)          : .967+.964+.961+.957+.952+.947+.942  = 6.690 ⇒ 0.9557143

Convention **B** (cut-offs 6, 13, 20, 27 Sep, 4 Oct):

    h=0 (d = 6…0)            : .313+.245+.185+.127+.070+.033+.012  = 0.985 ⇒ 0.1407143
    +1  (d = 13…7)           : .719+.681+.637+.586+.526+.460+.386  = 3.995 ⇒ 0.5707143
    +2  (d = 20…14)          : .878+.863+.847+.828+.806+.781+.752  = 5.755 ⇒ 0.8221429
    +3  (d = 27…21)          : .942+.935+.928+.920+.912+.902+.891  = 6.430 ⇒ 0.9185714
    +4  (d = 34…28)          : .970+.967+.964+.961+.957+.952+.947  = 6.718 ⇒ 0.9597143

Blend 0.6 A + 0.4 B:

    h=0 : 0.6×0.0960000 + 0.4×0.1407143 = 0.0576000 + 0.0562857 = 0.1138857
    +1  : 0.6×0.5127143 + 0.4×0.5707143 = 0.3076286 + 0.2282857 = 0.5359143
    +2  : 0.6×0.7994286 + 0.4×0.8221429 = 0.4796571 + 0.3288571 = 0.8085143
    +3  : 0.6×0.9094286 + 0.4×0.9185714 = 0.5456571 + 0.3674286 = 0.9130857
    +4  : 0.6×0.9557143 + 0.4×0.9597143 = 0.5734286 + 0.3838857 = 0.9573143

Multiply by `π = 0.74` to get cumulative completeness of the cohort:

    h=0 : 0.1138857 × .74 = 0.0842754  ⇒ unreported = 1 − 0.0843 = **0.916**
    +1  : 0.5359143 × .74 = 0.3965766
    +2  : 0.8085143 × .74 = 0.5983006
    +3  : 0.9130857 × .74 = 0.6756834
    +4  : 0.9573143 × .74 = 0.7084126

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3965766 − 0.0842754 = 0.3123012 → **0.312**
    +2 : 0.5983006 − 0.3965766 = 0.2017240 → **0.202**
    +3 : 0.6756834 − 0.5983006 = 0.0773828 → **0.077**
    +4 : 0.7084126 − 0.6756834 = 0.0327292 → **0.033**
    Σ late = 0.624 ; residual at +4 = 0.916 − 0.624 = **0.292**
    (model value 1 − 0.7084126 = 0.2916; the CSV carries the coherent chain)

Of the 0.292: `1 − π = 0.260` is the permanent component and ≈0.032 is still in the pipeline beyond four weeks.

**Convention decomposition of the headline.** On convention B alone the horizon-0 figure would be
1 − 0.74 × 0.1407143 = **0.896**, against last round's like-for-like 0.902; on convention A alone it is
1 − 0.74 × 0.0960000 = **0.929**. So of the +0.014 move in the headline (0.902 → 0.916), **−0.006 is a genuine
improvement in reporting completeness and +0.020 is the one-day anchor shortfall returning.**

### 4.3 Worked arithmetic — DRC deaths

Convention **A**:

    h=0 (d = 5…0, −1) : .544+.4775+.370+.255+.136+.043+0     = 1.8255 ⇒ 0.2607857
    +1  (d = 12…6)    : .791+.770+.746+.718+.685+.647+.601   = 4.958  ⇒ 0.7082857
    +2  (d = 19…13)   : .885+.876+.865+.853+.840+.826+.810   = 5.955  ⇒ 0.8507143
    +3  (d = 26…20)   : .930+.925+.919+.913+.907+.900+.893   = 6.387  ⇒ 0.9124286
    +4  (d = 33…27)   : .955+.952+.949+.946+.942+.938+.934   = 6.616  ⇒ 0.9451429

Convention **B**:

    h=0 (d = 6…0)     : .601+.544+.4775+.370+.255+.136+.043  = 2.4265 ⇒ 0.3466429
    +1  (d = 13…7)    : .810+.791+.770+.746+.718+.685+.647   = 5.167  ⇒ 0.7381429
    +2  (d = 20…14)   : .893+.885+.876+.865+.853+.840+.826   = 6.038  ⇒ 0.8625714
    +3  (d = 27…21)   : .934+.930+.925+.919+.913+.907+.900   = 6.428  ⇒ 0.9182857
    +4  (d = 34…28)   : .958+.955+.952+.949+.946+.942+.938   = 6.640  ⇒ 0.9485714

Blend 0.6 A + 0.4 B, then × `π = 0.85`:

    h=0 : 0.6×0.2607857 + 0.4×0.3466429 = 0.2951286 → ×.85 = 0.2508593 ⇒ unreported = **0.749**
    +1  : 0.6×0.7082857 + 0.4×0.7381429 = 0.7202286 → ×.85 = 0.6121943
    +2  : 0.6×0.8507143 + 0.4×0.8625714 = 0.8554571 → ×.85 = 0.7271386
    +3  : 0.6×0.9124286 + 0.4×0.9182857 = 0.9147714 → ×.85 = 0.7775557
    +4  : 0.6×0.9451429 + 0.4×0.9485714 = 0.9465143 → ×.85 = 0.8045372

    late : +1 0.6121943 − 0.2508593 = 0.3613350 → **0.361**
           +2 0.7271386 − 0.6121943 = 0.1149443 → **0.115**
           +3 0.7775557 − 0.7271386 = 0.0504171 → **0.050**
           +4 0.8045372 − 0.7775557 = 0.0269815 → **0.027**
    Σ late = 0.553 ; residual at +4 = 0.749 − 0.553 = **0.196**
    (model value 1 − 0.8045372 = 0.1955; the CSV carries the coherent chain, 0.196)

Of the 0.196: 0.150 permanent (`1 − π`) + ≈0.046 slow pipeline.
Convention decomposition: B alone would give 1 − 0.85 × 0.3466429 = **0.705** (last round's like-for-like 0.709);
A alone gives 1 − 0.85 × 0.2607857 = **0.778**.

### 4.4 Why the headline is smaller for deaths but the tail heavier — and heavier than last round

Horizon-0 truncation is much lower for deaths (0.749) than for cases (0.916) because for ~76% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.39-day lab leg) and for the other ~24% the death
occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom onset,
~8.6 days before it reaches the national count. But *relative to what is still missing*, death attribution drags
longer, and the gap widened this round: once the permanent floor is removed, **0.046 of the 0.196 death residual
(23%)** is live pipeline against **0.032 of the 0.292 case residual (11%)**; the death CDF reaches only 0.958 at
34 days against 0.970 for cases, and 0.958 is *below* last round's 0.960 while the case value rose from 0.968 to
0.970. The forcing evidence is the exact arithmetic of §3.2: **zero of the 329 unallocated Ituri treatment-centre
deaths was cleared in the cohort week and all 37 of the week's new intra-CTE deaths joined the block (329 + 37 =
366)**, on top of 107 bodies lost to resistance in six days, an Ituri swab coverage of 58.6%, and a mortality pyramid
58.1% complete against 79.1% for the onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.084, 0.312, 0.202, 0.077, 0.033, ≈0.032 beyond)`; `Σ q = 0.740 = π` ✓,
with `1 − π = 0.260` never reported. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the
true series, and `Report_t ≈ 570` (§3.1, six observed days plus the projected Sunday).

    g = 1.1047 (INSP week-on-week, §3.1):
        Σ q_k g^−k = 0.084 + 0.312(0.90678) + 0.202(0.82225) + 0.077(0.74561) + 0.033(0.67611) + 0.032(0.61309)
                   = 0.084 + 0.28292 + 0.16609 + 0.05741 + 0.02231 + 0.01962 = 0.63235
        ⇒ N_cases ≈ 570 / 0.632 = 902

    g = 0.9896 (WHO 15's −3.1% over 21 days ⇒ 0.969^(1/3)):
        Σ q_k g^−k = 0.084 + 0.312(1.01051) + 0.202(1.02113) + 0.077(1.03186) + 0.033(1.04270) + 0.032(1.05366)
                   = 0.084 + 0.31528 + 0.20627 + 0.07945 + 0.03441 + 0.03372 = 0.75313
        ⇒ N_cases ≈ 570 / 0.753 = 757

    geometric-mean g = √(1.1047 × 0.9896) = 1.0453 :
        Σ q_k g^−k = 0.084 + 0.29865 + 0.18508 + 0.06753 + 0.02770 + 0.02571 = 0.68867
        ⇒ N_cases ≈ 570 / 0.689 = 828

    ⇒ central **N_cases(31 Aug – 6 Sep) ≈ 825**, plausible range **755–905**

| DRC cases | fraction | ≈ count (N ≈ 825) |
|---|---|---|
| in this week's report | 0.084 | ~69 |
| late at +1 (w/e 13 Sep) | 0.312 | ~257 |
| late at +2 (w/e 20 Sep) | 0.202 | ~167 |
| late at +3 (w/e 27 Sep) | 0.077 | ~64 |
| late at +4 (w/e 4 Oct) | 0.033 | ~27 |
| **still missing after +4** | **0.292** | **~241** (~215 permanent + ~27 pipeline) |

Sum check: 69 + 257 + 167 + 64 + 27 + 241 = 825 ✓. Note the week's *report* carried ~570 confirmations while only
~69 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is the
whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.251, 0.361, 0.115, 0.050, 0.027, ≈0.046 beyond)`; `Σ q = 0.850 = π` ✓. `Report_t ≈ 258`.

    g = 0.9556 (week-on-week): Σ q_k g^−k = 0.251 + 0.37777 + 0.12593 + 0.05730 + 0.03238 + 0.05773 = 0.90211
        ⇒ N ≈ 258 / 0.902 = 286
    g = 1.0 (neutral; WHO 15 gives no separate national 21-day death change):
        Σ q_k g^−k = 0.850 ⇒ N ≈ 258 / 0.850 = 304
    Cross-check via the ascertainment-corrected CFR: 41.9% applied to a cohort roughly one week earlier
    (week 35 re-solved with this round's q and g: 516 / 0.689 ≈ 749) gives 0.419 × 749 ≈ 314.
    Take **N_deaths ≈ 300 (range 280–330)**.

Then on-time ~75; late +1 ~108, +2 ~35, +3 ~15, +4 ~8 (~166 late in total); still missing after +4 ~59
(~45 permanent + ~14 pipeline). Sum check: 75 + 108 + 35 + 15 + 8 + 59 = 300 ✓.

**Note against the prior round.** Last week's file gave a central `N_cases(24–30 Aug) ≈ 680` (range 610–745) from a
fully observed 516 notifications and `g` values of 0.9165 / 1.02. With this round's `q` and `g` the same week
re-solves to 516/0.632 ≈ 816 (g = 1.1047), 516/0.753 ≈ 685 (g = 0.9896) or 516/0.689 ≈ 749 (geometric mean) — the
prior 680 sits at the low end. The move is driven almost entirely by `g` turning positive again, not by the delay
PMF. None of these count columns is a forecast; they are order-of-magnitude context only, and they are highly
sensitive to `g`.

---

## 6. Main uncertainties

1. **The A/B convention blend is back, and it drives two thirds of the change in the headline.** Of the
   0.902 → 0.916 move in the case number, +0.020 is the anchor being one day short and −0.006 is genuine improvement
   (§4.2). Whether the repo holds the Sunday report is a pipeline-timing accident, not epidemiology: last round it
   did, this round it does not. Readers comparing rounds should compare the convention-B figures (0.902 → 0.896 for
   cases, 0.709 → 0.705 for deaths). The 0.6/0.4 weighting itself is a judgement inherited from the earlier rounds.
2. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). If the cohort were defined by *notification/detection*
   date — what INSP actually tabulates day to day — horizon-0 truncation would collapse to the aggregation leg alone
   (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched towards the notification-date
   reading (cases lo90 0.828, deaths lo90 0.618) but not all the way, because the published quantity is defined on
   occurrence.
3. **INSP itself says the reporting *period* of the current data needs verification.** The alert volume swung
   1 628 → 2 445 → 1 705 → 2 610 → 1 792 → 2 144 → 1 628 and INSP asked for *"a verification of the completeness and
   of the temporal scope of the reporting"* (line 25566). If part of the 31 August and 2 September spikes is in fact
   *earlier* days' alerts arriving late, then some of the cohort week's confirmations belong to earlier cohorts and
   horizon-0 truncation is *worse* than estimated. This is the main reason the `+1`/`+2` case intervals stay wide
   (`+1` 90% CI 0.176–0.458).
4. **Seven quiet weeks for case-side harmonisation is a long run.** 22 July released 272 cases and 174 deaths at
   once; then −4, 0, +1, +2, 0 and now 0. Either the case aggregation backlog really was discharged (the reading
   adopted) or a new one is accruing silently behind Bas-Uélé's 62–70% contact follow-up, Haut-Uélé's fall to 70%,
   Tshopo's 60–74%, the two cohort days on which only five of six provinces transmitted, Bas-Uélé's total silence on
   points of entry on 3–4 September, and the unquantified Buta mortality investigation.
5. **`π` is inferred from testing/verification arithmetic, not from a capture–recapture study**, and this round it
   moved two points on both metrics — the largest step in the series. 0.74 / 0.85 rest on the six-day laboratory
   enumeration (volume +9.2%, positivity −2.9 points), the first-ever fall in the cumulative CFR, +12.2% living
   confirmations, verification back to 90.1%, contact follow-up above threshold on 6 of 6 days, and a death-weighted
   swab coverage of 0.751, set against 107 bodies lost to resistance, 5 579 screening/handwashing refusals in Ituri
   on one day, 31.8% strategic point-of-entry functionality, and North Kivu's saturation. They set most of the `+4`
   residual (0.260 of 0.292 for cases, 0.150 of 0.196 for deaths). **The `+4` residual is the bridge to the
   separately estimated permanent undercount and should be reconciled against it, not read as an independent estimate
   of it.** The implied true CFR of 41.9% is still very high even for Bundibugyo and remains a warning that
   `π_deaths / π_cases` may be too close to 1 — though it has stopped rising, for the first time.
6. **The death→swab leg now depends on a provincial blend, and the North Kivu term is extrapolated.** The 1.20 d used
   in §3.6 comes from weighting Ituri's 1.35 d (58.6% coverage, inside the calibration range) against a North Kivu
   value floored at 0.90 d, the linear fit having returned 0.80 d at 98.5% coverage — well outside the 54.9–84%
   range on which the slope was estimated. Using the prior rounds' Ituri-only convention would give **1.35 d**, a
   case median of ≈8.65 d and ≈+0.003 on horizon-0 case truncation, and a death median of ≈4.45 d with ≈+0.008 on
   horizon-0 death truncation. Small, but the structural point is real: the outbreak's mortality is migrating to a
   province whose burial teams perform far better and whose treatment centres are far more saturated.
7. **Geographic heterogeneity is averaged away, and the centre of gravity is shifting.** North Kivu crossed 1 000
   cumulative cases on 5 September at a 65.9% provincial CFR, took the week's only new health zone (Kayna, 16/34),
   ran at 102.7–118.6% bed occupancy all week with patients in non-dedicated facilities, and now supplies 41% of the
   national deaths against Ituri's 55%. WHO 15 records North Kivu's 21-day cases up **32.5%** and deaths up **15.1%**
   while Ituri's cases fell 13.4%. Ituri has the shortest legs; North Kivu has the highest lethality and the worst
   capacity stress; Haut-Uélé (contact follow-up down to 70%, five points of entry with no connectivity) and
   Bas-Uélé (62–70% follow-up, no point-of-entry report on two days, an unquantified death cluster at Buta) carry a
   3–4-week-plus drag. A national average understates the tail while this drift continues.
8. **The Ituri health-zone death-allocation leg is not merely slow, it has stopped.** 329 + 37 = 366 with zero
   clearance (§3.2). This is *attribution*, already inside the national cumulative, so it does not enter horizon-0;
   but if allocation resumes with a bulk release it will appear as a large *provincial* revision, and the same
   machinery that is failing to allocate is the machinery that would surface previously un-notified deaths.
9. **The repo series is clean this round — which removes noise but also removes a cross-check.** In every prior round
   the column-shift repairs forced an independent reconciliation of each cohort day against the INSP narrative. This
   round the CSV, the GitHub series (`latest_date 2026-09-05` on all four confirmed columns) and the narrative agree
   everywhere, so there is nothing to arbitrate — but the `insp_fallback` still carries `downloaded_report: false`,
   so the underlying PDFs were never fetched, and the whole chain rests on the parsed GitHub series plus the
   narrative summaries. Africa CDC's 2–4 September laboratory totals agree with INSP's sample-for-sample, which is
   the strongest external corroboration available for the cohort week.
10. **Uganda's exclusion is a status judgement, not a completeness estimate**, and it contradicts the task framing's
    parenthetical "currently DRC and Uganda". With the outbreak formally over since 28 July, WHO 15 recording 38
    consecutive case-free days and a "controlled" status, zero admissions, zero contacts, a dashboard 42 days stale
    and zero new cases on every day since 22 June, no occurrence cohort exists for 31 Aug – 6 Sep to assess. §7 is
    ready to be promoted into the CSV the moment a re-introduction is confirmed.
11. **The lab/isolation leg (1.39 d) rests on interpolated stocks and mid-August suspect shares.** The 31 August
    provincial split was not published and was recovered as 830 × 0.65044; South Kivu's stock was interpolated on
    2 and 3 September; and the suspect shares (Ituri 0.60, NK 0.82, HU 0.32) were measured on 14–19 August, not
    inside the cohort week — a concern that grows as North Kivu's weight in the stock grows. Excluding South Kivu
    gives 1.37 d; the honest range is 1.37–1.40 d, and reverting to last round's 1.52 d would lengthen the case
    median from 8.59 to ≈8.72 d and add ≈+0.003 to horizon-0 case truncation.
12. **The Sunday projection.** 68 of the cohort week's ≈570 cases and 35 of its ≈258 deaths are projected, not
    observed, from two measured Sunday ratios (0.870, 0.800 for cases; 0.881, 1.011 for deaths). This affects only
    §5's implied counts — the fractions in §4 are computed from the CDFs and `π` and are independent of it — but it
    is why §5's ranges are wide and why the projected week-on-week ratio (1.1047) is quoted alongside the
    like-for-like six-day ratio (1.1028).

---

## 7. Uganda — conditional profile, deliberately NOT in the CSV

Recorded for continuity and for use only if a re-introduction is confirmed. Basis: one measured onset→report gap (the
21 June truck driver — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June ⇒ **6 days**,
`spread_summary.json` line 3611); index case detected only at death (admitted Kampala 11 May, died 15 May, confirmed
15–16 May); four operational laboratories including mobile units at Bwera (Kasese) and Arua City with *"a turnaround
time of under 24 hours"*; 3 525 persons tested for 20 cases (0.57% positivity). Offsetting these: outbreak declared
over 28 July, WHO 15 recording 38 consecutive case-free days and a "controlled" status with the figures *"retained as
historical totals"*, 0 contacts, 0 admissions, dashboard frozen at 2026-07-28 and now *"Updated 42 days ago"*, and no
Uganda-bearing source in the repo newer than WHO 15 (data 23 August) — so nothing at all has been published on Uganda
for the cohort week and the effective reporting gap is 14 days beyond the week-end. First detection of a
re-introduction would likely again be at or after death. `π_cases = 0.84`, `π_deaths = 0.88`, case median 7.4 d, death
median 4.5 d, uniform within-week weights, **eight-day** anchor shortfall:

| metric | h=0 | +1 | +2 | +3 | +4 | still @ +4 |
|---|---|---|---|---|---|---|
| cases (unreported / late) | 0.975 | 0.408 | 0.219 | 0.087 | 0.038 | 0.223 |
| deaths (unreported / late) | 0.926 | 0.495 | 0.151 | 0.061 | 0.031 | 0.188 |

Coherence: cases 0.408 + 0.219 + 0.087 + 0.038 = 0.752; 0.975 − 0.752 = 0.223 ✓.
Deaths 0.495 + 0.151 + 0.061 + 0.031 = 0.738; 0.926 − 0.738 = 0.188 ✓.
Implied late counts: **≈ 0 for both metrics**, because the cohort is ≈ 0.

No new Uganda datum this round: `latest_total_persons_tested` is unchanged at 3 525 for a second week after the
+42.0% retrospective revision recorded two rounds ago — which remains useful cross-domain evidence that laboratory
aggregates backfill over a month or more even where transmission has stopped.

---

## 8. Self-check

- 18 rows; header matches the specified schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 or 1.000.
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 18 rows.
- Cases: Σ late = 0.312 + 0.202 + 0.077 + 0.033 = 0.624; 0.916 − 0.624 = 0.292 = `still_+4` ✓.
  `still` = 0.604 / 0.402 / 0.325 / 0.292 = 0.916 − cumulative late (0.312 / 0.514 / 0.591 / 0.624) ✓,
  non-increasing ✓.
- Deaths: Σ late = 0.361 + 0.115 + 0.050 + 0.027 = 0.553; 0.749 − 0.553 = 0.196 = `still_+4` ✓.
  `still` = 0.388 / 0.273 / 0.223 / 0.196 = 0.749 − cumulative late (0.361 / 0.476 / 0.526 / 0.553) ✓,
  non-increasing ✓.
- Horizon week-endings 2026-09-13 / 09-20 / 09-27 / 10-04 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays).
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/*`, `data/spread-summaries/spread_summary.json`,
  `data/context-summaries/context_summary.json`, `data/npi-summaries/npi_summary.json` or
  `data/pharma-summaries/pharma_summary.json`, with line references in §1 and §3. No remembered or externally sourced
  delay distribution was used.
