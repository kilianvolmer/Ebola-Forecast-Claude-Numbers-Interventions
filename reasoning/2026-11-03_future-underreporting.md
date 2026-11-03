# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-11-03** · information cutoff **2026-11-03T00:00Z** (everything committed in this repo at
that moment) · `anchor_date` **2026-10-31** · `current_week_ending` **2026-11-01** (ISO week 44, Mon 26 Oct →
Sun 1 Nov). Companion CSV: `forecasts/future_underreporting/2026-11-03.csv`
(**18 rows = DRC × 2 metrics × 9 quantities**, full 19-column quantile header). First run for this date, no `_v`
suffix.

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **26 October → 1 November 2026** *and will eventually be reported
as confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of
the four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the
permanent-undercount estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are
excluded from the denominator and estimated separately (the underreporting task).
`still_unreported_fraction` at `+4` is the bridge to that separate estimate.

**Prior.** No `prior_forecasts/` mount this session. The previous round's in-repo files —
`forecasts/future_underreporting/2026-10-27.csv` and `reasoning/2026-10-27_future-underreporting.md` (cohort
week 43, 19–25 Oct) — are treated as the mounted previous forecast and are explicitly scored in §6.0 and revised,
not copied.

**Five headline changes this round.**

1. **A +314-death retrospective harmonisation appeared in the 30 October report and was withdrawn on
   31 October.** SitRep N°169 (data of 30 Oct) states national cumulative totals of **10 414 / 5 372** with case
   fatality **51.6%**, "totals that incorporate a data-harmonisation exercise carried out on 29 October 2026 …
   between the national Data Management pillar and Ituri's provincial MVE-BDBV incident management team, which
   affected reported data for 97% of the province's health zones" and **raised Ituri's cumulative death count from
   3 436 to 3 750** (highlights; **3 769** in the provincial table). SitRep N°170 (31 Oct) then publishes
   **10 467 / 5 103** nationally and **7 412 / 3 483** for Ituri — i.e. the pre-harmonisation chain
   (5 026 + 32 + 45 = 5 103 ✓; 3 436 + 19 + 28 = 3 483 ✓). The processed CSV carries the 31 October values and
   leaves **the 30 October deaths cell blank** because 5 372 > 5 103 would break monotonicity (§2e). This is the
   single most important new piece of delay evidence in this file (§3.2) and the main reason the **death far tail
   is made heavier** (F(34) cut .955 → .946).
2. **The queue and verification failures of week 43 largely reversed.** Unverified/unclassified alerts fell from
   **854 to 320** over six days (142.3 → 53.3/day, −63%); investigation of validated suspects rose
   **92.57% → 94.79%** with uninvestigated down **232 → 167**; the implied pending-confirmation queue fell from
   **11.9% to 8.2%** of the week's confirmations (§3.3).
3. **Testing narrowed: volume down 14.0%, positivity up 1.56 points.** Matched Mon–Sat sample volume
   **510.50 → 439.17/day** with positivity **13.777% → 15.333%** — the mirror image of last round's broadening
   signal, and the one indicator pointing the wrong way (§3.3).
4. **The detection mix moved back toward the shorter pathways and the incremental CFR fell 4.9 points.** Matched
   Mon–Sat, cases **412 → 407 (−1.2%)** while deaths **239 → 216 (−9.6%)**; incremental CFR **58.01% → 53.07%**.
   The post-mortem share of the week's confirmations eased **0.34123 → 0.33416** and the treatment-centre-death
   share **0.22749 → 0.20050** (§3.6). Mechanically this **shortens** the case onset→report mean from 8.606 d to
   **8.579 d** despite longer legs.
5. **The anchor is one day short of the week-end again, so the 0.6 A / 0.4 B publication blend stays.** The series
   runs to **2026-10-31** (Saturday); `current_week_ending` is **2026-11-01** (Sunday). The repo tags the
   31 October data day explicitly as "**(reported 1 November 2026)**" (`pharma_summary.json` line 338/2460),
   confirming the D+1 rule (§4.1). Pure-B gives a case headline of **0.894** and pure-A **0.928**; the blend is
   **0.914**. **Readers comparing rounds should compare the B column: 0.896 → 0.894 (cases) and 0.692 → 0.695
   (deaths).**

Also new and adverse: **named operational disruptions inside the cohort week** — a strike of health personnel in
Tshopo plus aggressions and threats against response teams on **28 and 29 October**, collapsing Tshopo contact
follow-up to **44.5%** then 69.0%; and the **Kasenyi Ebola treatment centre not reporting on 30 October because of
a strike of providers**. Favourable: contact follow-up **84.61% → 85.67%** on a **+12.0%** heavier workload; the
day's national laboratory positives equalled the day's national new confirmations on **6 of 6** days; the North
Kivu burial queue shortened **0.869 → 0.757 d**; a small **upward** case reconciliation (**+3 on 28 October**, the
first positive case-side revision in many weeks), coinciding with a **new health zone (66 → 67 of 178)**.

Net: `π_cases` restored **0.73 → 0.74**, `π_deaths` **held at 0.85**, case median **8.606 → 8.576 d**, death median
**4.031 → 4.077 d**, the case far tail **raised** (.967 → .969) and the death far tail **cut** (.955 → .946).

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation. Rows re-read 2026-09-01 → **2026-10-31** (last row `DRC,2026-10-31,10467,5103,2824,,,980,` — verified). Cohort rows 2026-10-25 … 2026-10-31 used throughout §2–§3. **2026-10-30 carries cases 10 414 but a BLANK confirmed-deaths cell**; 2026-10-25 carries cases/deaths but a blank isolation cell; the 2026-10-07 / 2026-10-08 cases-and-deaths blanks persist |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub mirror `latest_date = 2026-10-29`, `latest_value` **10 351 / 5 026 / 2 788 / 1 101** (matches the CSV at 29 Oct to the unit), `downloaded_this_run: false`. `insp_fallback` `date "2026-10-31"`, `report_number "170"`, values **10 467 / 5 103 / 2 824 / 980** (the anchor), `post_url` `insp.cd/sitrep-n170-mve-bdbv-31-10-2026/`. **New `insp_gap_fallbacks` for 2026-10-30 (N°169) and 2026-10-31 (N°170)**; the 2026-10-30 entry carries `national_cumulative_confirmed_deaths: "5372"` — the harmonised figure, which the combiner correctly refused to write because it exceeds the 31 October value (§2e). **New `github_parser_conflicts` entry at 2026-10-27**: isolation GitHub 936 vs parser 36, GitHub retained. The 9 065/9 066 conflict at 2026-10-11, the spurious `4`/`2` parser values at 2026-10-07/08, and the 2026-08-08 / 2026-08-25 parser-preferred overrides are unchanged |
| `data/processed/outdated_INSP_reports.csv` | still **five rows**, newest `2026-10-05T00:19:47Z`. **No new supersession for a fourth consecutive round** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 1103): day-by-day narrative for SitReps **N°164 → N°170** (25–31 Oct) — daily new cases with provincial split, confirmed deaths split community / treatment-centre, samples analysed and positivity, cumulative national totals, affected-health-zone counts; the **30 October harmonisation paragraph** (Ituri 3 436 → 3 750, national 5 372, CFR 51.6%). Ituri record (line 2201): day-by-day 25–31 Oct provincial cumulatives incl. **7 380 / 3 769 on 30 Oct** and **7 412 / 3 483 on 31 Oct**. North Kivu record (line 6620): day-by-day 26–31 Oct with provincial cumulatives (2 345/1 314 → 2 479/1 382). Health-zone records (2954 Mongbwalu, 3807 Rwampara, 4695 Bunia, 5542 Nyankunde, 8722 Bambu, 9455 Nizi, 9648) used to show the zone-level churn produced by the harmonisation. **No WHO External Situation Report newer than ESR 23 (data as of 19 October 2026) exists in the repo** — the independent weekly cross-check does **not** cover the cohort week |
| `data/npi-summaries/npi_summary.json` | line 973 (**alert cascade 25–31 Oct**: alerts, live/death split, verified, validated, investigated, transferred, uninvestigated, reporting provinces); 2140 (**contact follow-up 25–31 Oct with denominators and provincial rates**, incl. the Tshopo strike/threats note on 28–29 Oct); 3143 (**Ituri safe-burial alerts / burials / bodies swabbed / swab failures 26–31 Oct**); 4101 (**national laboratory enumeration 30–31 Oct with per-province samples and positives**); 6495 (**patients in isolation with provincial and confirmed/suspected splits, 26–31 Oct**, incl. the Kasenyi non-reporting note on 30 Oct); 15696 (**North Kivu burial pillar 26–31 Oct, including burials postponed to the following day**); 17526 (North Kivu community alerts 56.0% → 78.5% of the 650 expected); 9810 / 14958 (decontamination and ring coverage, IPC team shortfalls at Mangala, Mandima, Damas, Mambasa); 21693 (Komanda dialogue against resistance) |
| `data/context-summaries/context_summary.json` | 4757 (INSP's standing footnote on **notification delays and the progressive consolidation of the data**, the most recent onset week shaded as potentially incomplete; WHO marking its most recent epi week incomplete and warning that trends must be read against **reporting delays and retrospective data reconciliation**; the documented July North Kivu harmonisations used as the precedent for §3.2; the **3 066 of 3 874 = 79.1%** onset-curve completeness at 3 August — **still the newest such reading in the repo**); 5911 (contact follow-up history); 15900 (**the Ituri health-zone table carries 493 confirmed deaths "to be allocated"**, against 223/233 in late August and 408 on 8 September — the 16 October reading is still the newest, so the block is **15 days dark** at the anchor); 26706 (**onset→death median 8 days**, still the newest such figure); 38742 (**laboratory network as of 19 October 2026: 26 active laboratories, reported combined capacity of more than 5 000 samples a day**, with WHO's note that detection capacity now depends on sustaining existing laboratories rather than adding more) |
| `data/pharma-summaries/pharma_summary.json` | lines 338, 2460, 4217, 7490 only, and only for (i) the **"31 October 2026 (reported 1 November 2026)" publication tag** that establishes the D+1 convention used in §4.1 and (ii) the **isolation / hospitalisation stock counts** of 31 October (Ituri 88 admissions against 101 discharges leaving 385 patients). The Ituri "blood stock-out persists" and Bas-Uélé "CTE still under construction" lines were read as capacity context only and are not used numerically |

**Safety boundary.** Only population-level surveillance aggregates were taken from these files: counts, coverage
rates, verification / investigation / transfer percentages, sample *volumes* and *positivity*, bed and isolation
stocks, burial-alert and carry-over counts, and the nominal count of laboratories and their nominal daily sample
capacity. **No laboratory, sampling, diagnostic, clinical-management, infection-prevention, dosing, vaccination or
other operational-protocol content was retrieved, restated or used, and none is reproduced here.** Several source
records mix such material with the epidemiological aggregate (the laboratory-network, case-management, vaccination,
decontamination and logistics paragraphs in particular — e.g. the platform and instrument descriptions attached to
the laboratory count, and the vaccination-pillar entries); in every case only the aggregate was used and the rest
ignored. Where a passage could not be separated cleanly, it was left out.

---

## 2. Frame

**a) Calendar.** 2026-10-25 was established as a Sunday in the previous rounds. 25 Oct + 7 = **1 Nov**, a Sunday;
1 Nov + 2 = **3 Nov**, a Tuesday — exactly as the pipeline contract states. `current_week_ending` = the latest
Sunday on or before `forecast_date` = **2026-11-01**. ISO week 44 of 2026 runs Mon **2026-10-26** → Sun
**2026-11-01**; that is the cohort.

**b) Anchor — one day short of the week-end, again.** The processed CSV's last row with cumulative confirmed cases
or deaths is **2026-10-31** (**10 467 / 5 103**, INSP SitRep N°170 via the `insp_fallback` block). So
`anchor_date = 2026-10-31`, `anchor` = **10 467 cumulative confirmed cases** and **5 103 cumulative confirmed
deaths**. Six of the seven cohort days have had a reporting opportunity; **Sunday 1 November has not**. Effective
publication gap anchor → `forecast_date` = **3 days**. Consequence: the 0.6 A / 0.4 B publication blend stays
(§4.1).

**c) Reconstructed daily series for the cohort week** (SitReps N°164–N°170; every value cross-checked against the
CSV):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE | samples (pos) |
|---|---|---|---|---|---|---|---|
| Sun 25 Oct | N°164 | 10 060 ✓CSV | 96 (NK 58, Ituri 32, Tshopo 6) | 4 887 ✓CSV | 46 | 40 + 6 | 479 (96, 20.1%) |
| **Mon 26 Oct** | N°165 | **10 141** ✓CSV | **81** (Ituri 36, NK 36, HU 6, Tshopo 3) | **4 928** ✓CSV | **41** | 28 + 13 | 383 (81, 21.4%) |
| **Tue 27 Oct** | N°166 | **10 193** ✓CSV | **52** (Ituri 31, NK 16, Tshopo 3, HU 2) | **4 960** ✓CSV | **32** | 20 + 12 | 474 (52, 11.0%) |
| **Wed 28 Oct** | N°167 | **10 274** ✓CSV | **78** (Ituri 40, NK 30, HU 6, Tshopo 2) | **4 992** ✓CSV | **32** | 18 + 14 | 488 (78, 16.0%) |
| **Thu 29 Oct** | N°168 | **10 351** ✓CSV | **77** (NK 45, Ituri 28, HU 3, Tshopo 1) | **5 026** ✓CSV | **34** | 20 + 14 | 430 (77, 17.9%) |
| **Fri 30 Oct** | N°169 | **10 414** ✓CSV | **63** (Ituri 34, NK 25, HU 4) | *(published 5 372; CSV cell BLANK)* | **32** | 23 + 9 | 439 (63, 14.4%) |
| **Sat 31 Oct** | N°170 | **10 467** ✓CSV | **53** (Ituri 32, NK 18, HU 3) | **5 103** ✓CSV | **45** | 26 + 19 | 421 (53, 12.6%) |
| **Sun 1 Nov** | — | *(no report; outside the series)* | — | — | — | — | — |

Province sums check on every day: 36+36+6+3 = 81 ✓; 31+16+3+2 = 52 ✓; 40+30+6+2 = 78 ✓; 45+28+3+1 = 77 ✓;
34+25+4 = 63 ✓; 32+18+3 = 53 ✓.
Death splits: 28+13 = 41 ✓; 20+12 = 32 ✓; 18+14 = 32 ✓; 20+14 = 34 ✓; 23+9 = 32 ✓; 26+19 = 45 ✓.

Six-day cohort totals (26–31 Oct):
cases 10 467 − 10 060 = **407** against a stated daily sum of 81+52+78+77+63+53 = **404** ⇒ **+3** (all on
28 October);
deaths 5 103 − 4 887 = **216** against 41+32+32+34+32+45 = **216** ⇒ **0 on the series** (but see §3.2 for the
+314 that appeared and vanished).

Provincial cross-check over 26–31 Oct (all from `spread_summary.json`):
**Ituri** new cases 36+31+40+28+34+32 = **201**; cumulative 7 211 (25 Oct) → 7 247 → 7 278 → 7 318 → 7 346 → 7 380
→ **7 412**, i.e. 7 412 − 7 211 = 201 ✓, closing exactly on every published step *including* 30 October — the
harmonisation did **not** move Ituri's provincial case total.
Ituri deaths 18+19+11+18+19+28 = **113**; cumulative 3 370 (25 Oct) → 3 388 → 3 407 → 3 418 → 3 436 → *(3 769)* →
**3 483**; 3 483 − 3 370 = 113 ✓ on the pre-harmonisation chain.
**North Kivu** new cases 36+16+30+45+25+18 = **170**; cumulative 2 309 (25 Oct) → 2 345 → 2 361 → 2 391 → 2 436 →
2 461 → **2 479**; 2 479 − 2 309 = 170 ✓, closing exactly every day.
NK deaths 21+11+16+15+10+16 = **89**; cumulative 1 293 → 1 314 → 1 325 → 1 341 → 1 356 → 1 366 → **1 382**;
1 382 − 1 293 = 89 ✓.
**Others** = 404 − 201 − 170 = **33** stated cases (Haut-Uélé 6+2+6+3+4+3 = 24, Tshopo 3+3+2+1+0+0 = 9 ✓) and
216 − 113 − 89 = **14** deaths (all Haut-Uélé).
Since Ituri and North Kivu both close exactly on 28 October, **the +3 sits entirely in the smaller provinces**
(Haut-Uélé / Tshopo / Bas-Uélé / the Ubangis), and the repo carries no explanatory note. It coincides with the
national affected-health-zone count moving **66 → 67 of 178 (37.1% → 37.6%)** on 28 October.

Death shares used in §3.3 and §3.6: **Ituri 113/216 = 0.523148**, **North Kivu 89/216 = 0.412037**,
**others 14/216 = 0.064815** (sum 1.000000 ✓).

**d) Country scope — DRC only, as specified.** Uganda remains ended; France, Germany, Kenya and Nigeria are
imported / medevac events only. None of this enters this CSV; cross-border risk is the spillover forecast's
business.

**e) Repo-series integrity — the blank 30 October deaths cell is the story.**

SitRep N°169 (data of 30 October) publishes national cumulative **10 414 cases / 5 372 deaths**, CFR **51.6%**,
explicitly flagged as incorporating the 29 October Ituri harmonisation. SitRep N°170 (31 October) publishes
**10 467 / 5 103**. The arithmetic:

    deaths, as published on 30 Oct : 5 026 + 32 = 5 058   vs published 5 372   ⇒ +314 retrospective
    Ituri provincial, same day      : 3 436 + 19 = 3 455   vs published 3 769   ⇒ +314 (highlights say 3 750)
    deaths, as published on 31 Oct : 5 372 + 45 = 5 417    vs published 5 103   ⇒ −314  (the harmonisation withdrawn)
    pre-harmonisation chain        : 5 026 + 32 + 45 = 5 103 ✓  and  3 436 + 19 + 28 = 3 483 ✓

The national **+314 equals the Ituri provincial +314 exactly**, so the whole adjustment was Ituri's. The processed
CSV therefore cannot carry the 30 October deaths value without breaking monotonicity against 31 October, and the
combiner leaves the cell blank (the metadata's `insp_gap_fallbacks` entry for 2026-10-30 preserves the raw
`"5372"`). **Disagreement with the source, noted:** the series (and this forecast) follow SitRep N°170; SitRep
N°169's deaths figure is not in the series.

The exercise also churned the Ituri **health-zone** table heavily while leaving the provincial case total intact —
e.g. Nizi 846/308 (29 Oct) → 846/**494** (30 Oct); Bunia 1 990/686 → 1 873/**938**; Rwampara 1 197/430 →
**1 267**/433; Mongbwalu 692/367 → 695/**368** then 722/**348** on 31 October. Large offsetting movements at zone
level with the provincial case total unchanged is the signature of a reclassification/allocation exercise, not of
new detections.

*Unresolved items carried forward:* the GitHub mirror reaches only 2026-10-29, so **30–31 October rest on the INSP
fallback parser alone**; the new 2026-10-27 GitHub/parser conflict (isolation 936 vs 36) shows the parser is still
unreliable on individual cells; the 2026-10-07 / 2026-10-08 blanks, the 9 065/9 066 conflict at 11 October, the
2026-08-05 blank, the suspect columns ending 2026-08-04 / 2026-07-11, the mislabelled
`national_suspected_cases_in_isolation` column and the `insp_parser_preferred_overrides` on 2026-08-08 /
2026-08-25 are unchanged. The 2026-10-25 isolation cell is blank.

**f) Horizons.** `+1` **2026-11-08**, `+2` **2026-11-15**, `+3` **2026-11-22**, `+4` **2026-11-29**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 1 Nov + 7 = 8 Nov; + 14 = 15 Nov; + 21 = 22 Nov; + 28 = 29 Nov; all
Sundays), matching the pipeline contract's "first four Sundays strictly after `forecast_date`".

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments, and the lost WHO cross-check

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-09-06 | 6 686 | 586 | 3 226 | 276 |
| 2026-09-13 | 7 258 | 572 | 3 510 | 284 |
| 2026-09-20 | 7 733 | 475 | 3 732 | 222 |
| 2026-09-27 | 8 116 | 383 | 3 924 | 192 |
| 2026-10-04 | 8 603 | 487 | 4 148 | 224 |
| 2026-10-11 | 9 066 | 463 | 4 381 | 233 |
| 2026-10-18 | 9 552 | 486 | 4 602 | 221 |
| 2026-10-25 | 10 060 | **508** | 4 887 | **285** |
| **2026-11-01 (cohort)** | **10 467 at 31 Oct** | **407 in 6 days** (404 stated) | **5 103 at 31 Oct** | **216 in 6 days** |

Matched Mon–Sat comparison (the only like-for-like window, since Sunday 1 November is unobserved):

    cases  : week 43 (19–24 Oct) 9 964 − 9 552 = 412   ;  week 44 (26–31 Oct) 10 467 − 10 060 = 407
             407 / 412 = 0.98786  ⇒ −1.21%
    deaths : week 43 4 841 − 4 602 = 239               ;  week 44 5 103 − 4 887 = 216
             216 / 239 = 0.90377  ⇒ −9.62%
    incremental CFR, Mon–Sat : 239/412 = 58.01%  →  216/407 = 53.07%   ⇒ −4.94 points
    cumulative CFR : 5 103 / 10 467 = 48.753%   (24 Oct 48.585% ; 18 Oct 48.18%)

**The independent cross-check is lost again.** The newest WHO External Situation Report in the repo is still
**ESR 23, data as of 19 October 2026** — thirteen days before `current_week_ending`, and entirely outside the
cohort week. Last round ESR 23 reproduced INSP to the unit at five checkable figures over 12–19 October; that
remains the most recent verification, but it is now stale. Its 21-day weekly equivalents are carried forward as
the only external growth reading:

    cases  : 1.1039^(1/3) :  ln 1.1039 = 0.098865 , /3 = 0.032955 , exp = 1.0335  ⇒ +3.35% / week
    deaths : 1.074534^(1/3): ln = 0.071887 , /3 = 0.023962 , exp = 1.0243        ⇒ +2.43% / week

Both Mon–Sat readings are now **below 1** while WHO's stale 21-day equivalents are above 1. The conflict is the
justification for keeping **uniform** within-week occurrence weights (§4.1); the sensitivity is computed there and
is −0.000 (cases) / −0.005 (deaths) on the headline.

### 3.2 Measured retrospective (backfill) magnitudes — a +314 death dump that was withdrawn

Cases (stated new vs cumulative difference, day by day):

    26 Oct  10141 − 10060 =  81 ; stated 81 ⇒   0
    27 Oct  10193 − 10141 =  52 ; stated 52 ⇒   0
    28 Oct  10274 − 10193 =  81 ; stated 78 ⇒  +3   ← smaller provinces (§2c)
    29 Oct  10351 − 10274 =  77 ; stated 77 ⇒   0
    30 Oct  10414 − 10351 =  63 ; stated 63 ⇒   0
    31 Oct  10467 − 10414 =  53 ; stated 53 ⇒   0
    ---------------------------------------------------------
    Σ stated 404 vs Σ cumulative 407 ; net +3 = +0.74% of the six-day stated total

Deaths, on the **series** (which follows SitRep N°170):

    26 Oct 4928 − 4887 = 41 ; stated 41 (28 + 13) ⇒ 0
    27 Oct 4960 − 4928 = 32 ; stated 32 (20 + 12) ⇒ 0
    28 Oct 4992 − 4960 = 32 ; stated 32 (18 + 14) ⇒ 0
    29 Oct 5026 − 4992 = 34 ; stated 34 (20 + 14) ⇒ 0
    30 Oct   (cell blank)   ; stated 32 (23 +  9)
    31 Oct 5103 − 5026 = 77 over two days ; stated 32 + 45 = 77 ⇒ 0
    ---------------------------------------------------------
    Σ stated 216 vs Σ cumulative 216 ; net 0

Deaths, on the **published reports** (§2e): **+314 on 30 October, −314 on 31 October.**

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0
→ 0 → 0 → 0 → −1 → **−10 (week 43, North Kivu)** → **+3 (week 44, +0.74%)**.
Death side: +15 (week 32) → +3 (w33) → 0 (w34–w42) → −1 (w43) → **0 on the series / ±314 in the reports (w44)**.

**What the harmonisation means for this forecast.** Prior rounds read the Ituri "493 confirmed deaths to be
allocated" block as deaths **already in the national cumulative** whose *health-zone attribution* was pending, and
therefore as a reason for a heavy death far tail but **not** for extra horizon-0 truncation. The 30 October event
shows that reading was too generous: a block of **314 Ituri deaths was not in the national running count**, was
added by the harmonisation, and was then removed again. Whatever the accounting intention, two things follow:

- deaths **do** get recovered through periodic provincial harmonisation exercises, so they belong in the
  *eventually reported* denominator (argues `π_deaths` up);
- the recovery channel is **episodic and slow**, and as at the anchor those deaths are **still outside the series**
  (argues a much heavier far tail, i.e. a larger `still_unreported_+4` for deaths).

Sizing it: +314 against Ituri's pre-harmonisation cumulative of 3 436 is **9.14%** of the province's deaths;
Ituri carries **52.31%** of the cohort week's deaths, so if the pattern is uniform over the outbreak's history the
harmonisation channel is worth about **0.0914 × 0.5231 = 0.0478 ≈ 4.8%** of national deaths arriving only through
such an exercise. Part of that was already inside the prior death CDF's far tail; the remainder is why **F(34) is
cut from .955 to .946** (§4.1), i.e. about **0.9 points** of extra mass beyond four weeks.

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is
(approximately) stable. They say nothing about the **occurrence-date** cohort. INSP files each confirmation on the
day it arrives; cases with onset in 26 Oct – 1 Nov that are not yet confirmed simply appear in *later* weeks'
notification counts. That is precisely the recoverable delay estimated here, and it is why `unreported_this_week`
is large while measured retrospective revision is near zero.

A third, independent identity holds on **every one of the six cohort days**: the day's national laboratory
positives equal the day's national new confirmations — 81, 52, 78, 77, 63, 53 against stated 81, 52, 78, 77, 63, 53
(`npi_summary.json` line 4101; positivity × volume: 0.214 × 383 = 82, 0.110 × 474 = 52, 0.160 × 488 = 78,
0.179 × 430 = 77, 0.144 × 439 = 63, 53 stated directly). The laboratory-to-report step therefore adds **no**
measurable delay once a specimen has been analysed; the binding constraints are upstream (§3.3) and in provincial
reconciliation. Note that the **+3 on 28 October is not a laboratory event** (positives 78 = stated 78).

**The death *attribution* backlog: still 493, now 15 days dark.** `context_summary.json` line 15900 states that the
**Ituri health-zone table of 16 October 2026 carries 493 confirmed deaths as "to be allocated"**, against 223/233
in late August, 339 on 31 August, 387 on 7 September and 408 on 8 September. No newer enumeration exists in the
repo; the block is **15 days dark** at the anchor. The +314 harmonisation is of the same order of magnitude and is
plausibly the same material, which is exactly why the block can no longer be treated as benign.

### 3.3 Confounders: the queue cleared, testing narrowed, strikes appeared

*Laboratory throughput and positivity — national, from `spread_summary.json` line 1103 and `npi_summary.json`
line 4101:*

| day | national samples | national positives | positivity |
|---|---|---|---|
| **26 Oct** | **383** | **81** | 21.4% |
| **27 Oct** | **474** | **52** | 11.0% |
| **28 Oct** | **488** | **78** | 16.0% |
| **29 Oct** | **430** | **77** | 17.9% |
| **30 Oct** | **439** | **63** | 14.4% |
| **31 Oct** | **421** | **53** | 12.6% |

    cohort week (26–31 Oct, six observed days)
    Σ samples   = 383 + 474 + 488 + 430 + 439 + 421 = 2 635  ⇒ mean volume 439.17 / day
    Σ positives =  81 +  52 +  78 +  77 +  63 +  53 =   404  (= the six days' stated confirmations exactly)
    positivity  = 404 / 2 635 = 15.333%

    matched Mon–Sat comparison
      week 44 (26–31 Oct) : 2 635 samples, 404 positives ⇒ 439.17 / day at 15.333%
      week 43 (19–24 Oct) : 3 063 samples, 422 positives ⇒ 510.50 / day at 13.777%
    ⇒ volume      510.50 → 439.17 = **−13.97%**
       positivity 13.777% → 15.333% = **+1.56 points** (an 11.3% relative rise)
       positives/day 70.3 → 67.3 = −4.3%

**Reading.** Volume down 14% with positivity up 1.6 points is the textbook **narrowing** signature: the net is
being cast less widely and catching proportionally more positives. This is the mirror image of last round's
broadening and it argues *downward* for `π_cases`. It is the only major indicator pointing that way this round.

**Capacity versus load.** WHO reports for 19 October **26 active laboratories with a reported combined capacity of
more than 5 000 samples a day** (`context_summary.json` line 38742), adding that detection capacity now depends on
sustaining existing laboratories rather than adding more. Against an actual 439.17/day that is **~8.8%
utilisation** (week 43 ~10%), so the nominal constraint is not binding. The *operational* comparison: validated
suspects arrive at **534.67/day** against **439.17** samples analysed per day, **+95.5/day of queue-forming
pressure** (week 43 +10.2/day) — markedly worse than last round on this measure, and the reason the lab/isolation
leg lengthens in §3.4.

*Alert cascade — the pipeline recovered* (`npi_summary.json` line 973):

| day | alerts | verified | validated | % of alerts | investigated | % | transferred | uninvestigated | provinces |
|---|---|---|---|---|---|---|---|---|---|
| 26 Oct | 4 203 (4 048 live + 155 deaths) | 100.0% | 581 | 13.8 | 557 | 95.9 | 293 | 24 (13 Ituri, 6 Tshopo, 5 HU) | 6 |
| 27 Oct | 3 990 (3 839 + 151) | 3 724 (93.3%); **266 awaiting (171 NK, 95 Ituri)** | 632 | 17.0 | 614 | 97.2 | 320 | 18 | 5 |
| 28 Oct | 3 743 (3 584 + 159) | 100.0% | 611 | 16.3 | 601 | 98.4 | 285 | 10 (7 Ituri, 3 Tshopo) | 6 |
| 29 Oct | 2 790 (2 684 + 106) | 2 773 (99.4%) | 413 | 14.8 | 409 | 99.0 | 266 | 4 | 5 |
| **30 Oct** | 3 802 (3 658 + 144) | 100.0% | 465 | 12.2 | **366** | **78.7** | 212 | **99** | 6 |
| 31 Oct | 3 246 (3 093 + 153) | 3 209 (98.9%) | 506 | 15.6 | 494 | 97.6 | 220 | 12 | 5 |

    Σ alerts (26–31 Oct) = 4 203+3 990+3 743+2 790+3 802+3 246 = **21 774**   (week 43: 20 445)
    Σ validated          =   581+  632+  611+  413+  465+  506 = **3 208**  ⇒ **534.67 / day**  (week 43: 520.67)
    validated-suspect rate among alerts = 3 208 / 21 774 = **14.733%**
    Σ investigated       =   557+  614+  601+  409+  366+  494 = **3 041**
       ⇒ 3 041 / 3 208 = **94.79%** investigated (week 43: 92.57%) ;
         uninvestigated = 3 208 − 3 041 = **167** = 24+18+10+4+99+12 ✓ exactly  (week 43: 232)
    Σ transferred        =   293+  320+  285+  266+  212+  220 = **1 596**
       ⇒ 1 596 / 3 208 = **49.75%**  (week 43: 49.74%) ⇒ flat
    unverified / unclassified stock = 266 (27 Oct) + 17 (29 Oct) + 37 (31 Oct) = **320** over six days = 53.3 / day
       (week 43: 854 over six days = 142.3 / day)   ⇒ **−63% per day**

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification / classification over the week  = 320 alerts
    validated-suspect rate among alerts                  = 14.733%
    ⇒ suspects implicitly pending from alerts            ≈ 320 × 0.14733 = 47.1
    plus validated suspects not yet investigated         = 167
    ⇒ total suspects in the pipeline                     ≈ 214.1  ( = 0.40 days of the 534.7/day inflow )
    positivity among tested suspects                     ≈ 15.333% (§ above)
    ⇒ confirmations implicitly pending                   ≈ 214.1 × 0.15333 = 32.8 ≈ **33**
                                                         = 33 / 404 = **8.2% of the six days' confirmations**
                                                         (week 43 11.9% ; week 42 5.3% ; week 41 0.6% ;
                                                          week 40 10.7% ; week 38 19.3% ; week 37 13.0%)

A clear improvement on week 43 and the principal reason the `+1` and `+2` bars are **not** widened further this
round. The one blemish is **30 October**, when investigation collapsed to **78.7%** with **99** validated suspects
left uninvestigated — the same day the Kasenyi treatment centre did not report because of a strike (§below).

**The one-to-two-day catch-up, measured directly.** The national daily case count ran **52 on Tuesday 27 October
then 78 on Wednesday 28 October**:

    six-day mean = 404 / 6 = 67.33
    Tue 27 Oct ratio 52 / 67.33 = 0.772 ; Wed 28 Oct 78 / 67.33 = 1.158
    trough-to-peak pair (27 + 28 Oct) / 2 = 65.0 against the six-day mean 67.33 — 96.5% recovered in ONE day
    the same pattern recurred at 30–31 Oct (63 then 53) without a rebound inside the window

The deficit is recovered **within one day** this week (week 43 took two days), which is the only direct in-repo
measurement of operational backfill at sub-weekly scale and continues to support a **fast `+1`**.

*Contact follow-up: improving on a materially heavier workload* (`npi_summary.json` line 2140):

| day | seen / to follow | rate | provinces |
|---|---|---|---|
| 26 Oct | 29 528 / 34 935 | 84.5% | 6 |
| 27 Oct | 32 930 / 38 538 | 85.4% | 5 |
| 28 Oct | 31 489 / 36 095 | 87.2% | 6 |
| 29 Oct | 31 573 / 37 367 | 84.5% | 6 |
| 30 Oct | 32 306 / 37 674 | 85.8% | 6 |
| 31 Oct | 31 621 / 36 517 | 86.6% | 6 |

    Σ seen 189 447 / Σ to follow 221 126 = **85.67%**   (week 43: 84.61%) ⇒ **+1.06 points**
    mean workload 221 126 / 6 = **36 854.3 / day**      (week 43: 32 904.7) ⇒ **+12.0%**

The national threshold is 95% and INSP states the rate remained below it every day. **Tshopo is the outlier and the
reason is named in the source: on 28 October its rate fell to 44.5% (594/1 335) and on 29 October to 69.0%, "where
a strike of the health personnel and aggressions and threats against the response teams disrupted surveillance and
contact follow-up"** — the only explicitly attributed surveillance disruption of the cohort week. Tshopo
contributed 9 of 404 confirmations (2.2%), so the national effect is small, but it is a real slow-tail signal.

*Detection mix — deceased persons a slightly smaller share of positives* (§2c): nationally, **135 of the six days'
404 confirmations (33.42%) were community deaths found by post-mortem swab**, down from 34.12% in week 43 and
27.72% in week 42. Detection still happens very late in the illness for a third of the cohort, but the weight moved
marginally **out of** the longest pathway.

*Post-mortem ascertainment: Ituri deteriorated further, North Kivu's queue shortened but coverage fell*
(`npi_summary.json` lines 3143 and 15696):

| day | Ituri burial alerts | burials | bodies swabbed | not swabbed / failed |
|---|---|---|---|---|
| 26 Oct | 84 | 46 (54.8%) | **40** | resistance at Bambu, Mangala, Mandima |
| 27 Oct | 72 (incl. 23 postponed) | 44 (61.1%) | **58** | 16 burials (22%) failed |
| 28 Oct | 93 (incl. 12 postponed) | 66 (71.0%) | **58** | 16 swab failures (17%) |
| 29 Oct | 68 | 47 (69.1%) | **40** | 13 swab failures |
| 30 Oct | 83 | 60 (72.3%) | **56** of 69 | 13 swab failures |
| 31 Oct | 91 (incl. 10 postponed) | 66 (72.5%) | **59** of 78 | 13 swab failures (16.7%); 12 burials postponed |

    Ituri swab coverage over the six cohort days, same convention as prior rounds (swabbed / burial alerts),
    with no imputation needed this week (all six days publish a swab count)
        = (40 + 58 + 58 + 40 + 56 + 59) / (84 + 72 + 93 + 68 + 83 + 91)
        = 311 / 491 = **63.34%**   (week 43: 339 / 513 = 66.08%)  ⇒ **−2.74 points**

    North Kivu (line 15696):
        alerts received     : 108, 89, 71, 47, 51, 79  ⇒ Σ 445   (week 43: 382)
        burials carried out :  59, 52, 66, 47, 46, 58  ⇒ Σ 328 ⇒ **54.67 / day**   (week 43: 56.0)
        bodies swabbed      :  55, 57, 67, 47, 51, 59  ⇒ Σ 336   (swabs ≥ burials on 5 of 6 days)
        swab failures: three all week (Lubero and Mutwanga, 27 Oct)
        burials postponed to the following day: 37 (27 Oct), 40 (28), 40 (29), 42 (30), 48 (31, incl. 38 at Beni)
            ⇒ mean **41.4**, but RISING within the week (37 → 48)
        ⇒ Little's-law queueing in the burial pillar ≈ 41.4 / 54.67 = **0.757 d**   (week 43: 0.869 d)
        coverage against alerts received = 336 / 445 = 0.755 (week 43: 0.948)

**North Kivu's carry-over remains delay, not loss** (burials are explicitly postponed to the following day, swabs
exceed burials on five of six days, three failures all week), so it enters the death→swab leg and not `π_deaths`.
But the alert inflow rose 63.7 → 74.2/day while swabs fell 60.3 → 56.0/day, so some of the gap is genuine
under-ascertainment: **NK eventual coverage is cut 0.95 → 0.92**, a deliberately damped move given that the
measured ratio fell much further (0.948 → 0.755) and that the postponement stock double-counts carried alerts
across days. Ituri's fall is partly loss — 13–16 swab failures a day with named resistance clusters at Bambu,
Mangala and Mandima.

    death-weighted national post-mortem coverage (eventual), using the cohort week's death shares (§2c)
        Ituri 113/216 = 0.523148 at 0.6334 ; North Kivu 89/216 = 0.412037 at 0.92 ; others 14/216 = 0.064815 at 0.60
        = 0.523148 × 0.6334 + 0.412037 × 0.92 + 0.064815 × 0.60
        = 0.331362 + 0.379074 + 0.038889 = **0.749325 → 0.749**
        (week 43: 0.762 ; week 42: 0.793 ; week 41: 0.781 ; week 40: 0.793 ; week 39: 0.768)

A further 1.3-point fall. On its own this argues for a one-point cut to `π_deaths`; the harmonisation evidence of
§3.2 argues for a one-point rise. The two are treated as offsetting and **`π_deaths` is held at 0.85** (§4.1).

*Security, strikes and other standing constraints, all in-repo:* the **Tshopo health-personnel strike with
aggressions and threats against response teams (28–29 October)**; the **Kasenyi Ebola treatment centre not
reporting on 30 October because of a strike of providers**; continuing **resistance to safe burials at Bambu,
Mangala and Mandima** in Ituri, with local-chief dialogue at Komanda (29 Oct) and advocacy with religious
authorities at Komanda and Rwampara (30 Oct); **IPC teams insufficient at Mangala, Mandima, Damas and Mambasa**
with inputs lacking at Mandima, Nia-Nia and Mambasa; **North Kivu rings only 40.0% opened on 26 October** (24 of
60) recovering to 84.6% by 31 October; **a persisting blood stock-out in Ituri case management**; **the Buta
standardised treatment centre still under construction in Bas-Uélé**; the **Butuhe point of control closed since
26 September**; only **five provinces transmitted alert data on 27, 29 and 31 October**. On the favourable side,
**North Kivu community alerts rose 56.0% → 78.5% of the 650 expected** across the week (week 43 ended at 68.5%).

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation, from the CSV, with the measured confirmed/suspected splits from `npi_summary.json`
line 6495 and `pharma_summary.json` line 2460:

| day | national (CSV) | Ituri | Ituri split | North Kivu | NK split |
|---|---|---|---|---|---|
| 26 Oct | **999** | 412 | — | 536 | — |
| 27 Oct | **936** | 359 | 121 conf + **238 susp** (0.662953) | 523 | 178 conf + **345 susp** (0.659656) |
| 28 Oct | **1 052** | 386 | — | 508 | 171 conf + **337 susp** (0.663386) |
| 29 Oct | **1 101** | 422 | 147 conf + **275 susp** (0.651659) | 546 | — |
| 30 Oct | **1 002** | 401 | — | 506 | 176 conf + **330 susp** (0.652174) |
| 31 Oct | **980** | 385 | 135 conf + **250 susp** (0.649351) | 501 | — |

    suspect share of the isolation stock — SIX province-day measurements this week (week 43 had only two)
      (0.662953 + 0.659656 + 0.663386 + 0.651659 + 0.652174 + 0.649351) / 6 = 3.939179 / 6 = **0.656530**
      pooled with week 43's two (0.5522, 0.6433) over eight province-days
        = (3.939179 + 0.5522 + 0.6433) / 8 = 5.134679 / 8 = **0.641835**

    mean national isolation stock over the six observed cohort days
      = (999 + 936 + 1 052 + 1 101 + 1 002 + 980) / 6 = 6 070 / 6 = **1 011.67**   (week 43: 1 052.83) ⇒ −3.9%
    mean daily inflow (validated suspects) = 3 208 / 6 = **534.67 / day**          (week 43: 520.67) ⇒ +2.7%
    mean daily laboratory throughput        = 2 635 / 6 = **439.17 / day**          (week 43: 510.50) ⇒ −14.0%

Four readings bracket the leg:

    this week's own shares (0.656530), validated-suspect denominator : 664.16 / 534.67 = **1.242 d**
    pooled shares (0.641835),           validated-suspect denominator : 649.29 / 534.67 = **1.214 d**
    this week's own shares,             laboratory-throughput denom.  : 664.16 / 439.17 = **1.512 d**
    pooled shares,                      laboratory-throughput denom.  : 649.29 / 439.17 = **1.478 d**

    chosen value : 0.7 × mean(validated readings) + 0.3 × mean(laboratory readings)
                 = 0.7 × (1.242 + 1.214)/2 + 0.3 × (1.512 + 1.478)/2
                 = 0.7 × 1.228 + 0.3 × 1.495 = 0.8596 + 0.4485 = 1.3081  ⇒ take **1.31 d**

Prior rounds: 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → 1.35 → 1.40 → 1.20 → 1.27 → **1.31**.
The 0.7/0.3 weighting leans to the directly measured suspect shares (six tight observations, 0.649–0.663) but gives
real weight to the bench side, because laboratory throughput fell 14% while the isolation stock fell only 3.9% —
a genuine lengthening signal. The leg lengthens **1.27 → 1.31 d (+0.04)**.

### 3.5 Right-truncation flags, explicit

- **`anchor_date` is one day short of `current_week_ending`.** The series stops at 31 October; Sunday 1 November
  has had no reporting opportunity at all in the data available. INSP publishes on D+1 — the repo tags the
  31 October data day as "**reported 1 November 2026**" (`pharma_summary.json` lines 338, 2460, 4217, 7490) — so
  the report *published* on the week-end carries data only through Saturday. That ambiguity is handled by the
  0.6 A / 0.4 B blend (§4.1) and is worth +0.020 on the case headline and +0.044 on the death headline relative to
  the pure week-end reading.
- **A published national death total inside the cohort week is missing from the series** (30 October, §2e). This is
  the first time in this forecast series that a cohort-week data point has had to be dropped for monotonicity.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4757): national trends "should be
  interpreted cautiously given **reporting delays and retrospective data reconciliation**", and increases may
  "reflect retrospective data reconciliation (batch reporting) and therefore do not necessarily represent new
  infections or deaths that occurred during the reporting period", with "the shaded area of the most recent
  epidemiological week of its curve again marking" incompleteness. **The 30 October event is exactly the batch
  reporting WHO describes.**
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete".
- **Onset-date completeness of the curve, unchanged and still the newest reading in the repo:** **3 066** confirmed
  cases with vital status and date of onset at 3 August, of 3 874 = **79.1%**. Roughly **one confirmed case in five
  still never acquires an onset date**. This reading is now **13 weeks stale**.
- **Onset→death median 8 days** (WHO, `context_summary.json` line 26706, still the newest such figure): "eight days
  from symptom onset to death, with almost half of deaths occurring within the first week of illness".
- **Pillar-level reporting gaps inside the cohort week itself** (§3.3): only five provinces transmitted alert data
  on 27, 29 and 31 October; 266 alerts left awaiting verification on 27 October (171 North Kivu, 95 Ituri);
  99 validated suspects left uninvestigated on 30 October; the Kasenyi treatment centre not reporting on
  30 October; Haut-Uélé's Wamba data not transmitted on 28 October; Tshopo's strike-driven collapse on 28–29
  October.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the six observed cohort days (stated) = 216 / 404 = 0.5347  (week 43: 240/422 = 0.5687)
    incremental CFR on full weeks : 50.1% (w/e 27 Sep) → 46.0% (4 Oct) → 50.3% → 45.5% (18 Oct) → 56.1% (25 Oct)
                                    → **53.07% (Mon–Sat, week 44)**
    cumulative CFR : 48.22% (4 Oct) → 48.18% (18 Oct) → 48.585% (24 Oct) → **48.753% (31 Oct)**

Community-death share of confirmed deaths, national, 26–31 October (§2c):

    community : 28 + 20 + 18 + 20 + 23 + 26 = 135
    total     : 41 + 32 + 32 + 34 + 32 + 45 = 216
    share     : 135 / 216 = 0.625  ⇒ take **0.625**
    (week 43 0.600 ; week 42 0.611 ; week 41 0.638 ; earlier 0.641 → 0.621 → 0.603 → 0.683 → 0.68 → 0.62)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds, on the stated sum
404):

    post-mortem-confirmed (community deaths)         : 135 / 404 = 0.334158   (week 43 0.341230)
    confirmed alive, then died in a treatment centre :  81 / 404 = 0.200495   (week 43 0.227490)
    confirmed alive and surviving                    : 188 / 404 = 0.465347   (week 43 0.431280)
                                                       (0.334158 + 0.200495 + 0.465347 = 1.000000 ✓)

Weight moved **out of** both death pathways and into the surviving pathway (+0.034), reversing about half of last
round's shift. This is the dominant driver of the slightly shorter case mean.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.222 d**, a *death-weighted provincial blend* (Ituri 113 deaths = 52.3148%, North Kivu 89 =
  41.2037%, others 14 = 6.4815%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒
  1.0 d, so slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.6334 : 1.4 − 1.3746 × (0.6334 − 0.549) = 1.4 − 0.116016 = **1.284 d**  (w43 1.246)
      North Kivu                   : burial-pillar queue ≈ 41.4 postponed against ≈54.67 burials/day
                                     = **0.757 d of queueing**, plus the same 0.37 d of same-day handling used
                                     in prior rounds ⇒ **1.127 d**                                   (w43 1.240)
      others     , coverage ≈0.60  : 1.4 − 1.3746 × 0.051 = **1.330 d**
      blend : 0.523148 × 1.284 + 0.412037 × 1.127 + 0.064815 × 1.330
            = 0.671722 + 0.464366 + 0.086204 = 1.222292  ⇒ take **1.222 d**   [week 43: 1.249 d]

- **swab → national report = 1.31 d** (§3.4).
- **contact-derived detection share ≈ 0.23**, **raised one point from 0.22**. For the rise: investigation of
  validated suspects up 92.57% → 94.79% with uninvestigated down 232 → 167; the unverified stock down 63%; the
  implied pending queue down 11.9% → 8.2%; contact follow-up up 1.06 points to 85.67% on a 12% heavier workload;
  North Kivu community alerts up 68.5% → 78.5% of expected; the post-mortem share of confirmations down
  34.12% → 33.42%; the incremental CFR down 4.9 points, i.e. detection moving *back toward* the live/contact route.
  Against the rise: the 30 October investigation collapse (78.7%, 99 uninvestigated); testing volume down 14%; the
  Tshopo strike. One point, not two — the same damping rule applied to `π`.

Weighted mean occurrence(onset) → national-report for **cases** (every pathway embeds the laboratory leg, so all
three lengthen by the +0.04 d of §3.4; the prior round's components at a 1.27-d leg were community 10.519,
treatment-centre 8.000, contact-derived 4.00, late presenter 8.375):

    community-death pathway : 8.0 onset→death + 1.222 to swab + 1.31 lab = 10.532 d
    treatment-centre pathway: 8.000 + 0.04                               =  8.040 d
    surviving pathway       : 0.23 × 4.040 + 0.77 × 8.415 = 0.9292 + 6.47955 = 7.40875 d

    0.334158 × 10.532   = 3.519352
  + 0.200495 ×  8.040   = 1.611980
  + 0.465347 ×  7.40875 = 3.447640
  = **8.578972 days**       (week 43: 8.606181 d)

Decomposition of the −0.027209 d, each step computed by hand:

    (a) legs only, old weights (.341230/.227490/.431280) and old contact share 0.22 :
        0.341230 × 10.532 + 0.227490 × 8.040 + 0.431280 × (0.22×4.040 + 0.78×8.415)
      = 3.593834 + 1.829020 + 0.431280 × 7.4525 = 3.593834 + 1.829020 + 3.214114 = 8.636968 ⇒ **+0.030787**
        ( = +0.040 lab leg at weight 1, −0.027 death→swab at weight 0.341, +0.018 from the 0.04 inside the
          surviving pathway ✓ )
    (b) new weights, contact share still 0.22 :
        3.519352 + 1.611980 + 0.465347 × 7.4525 = 3.519352 + 1.611980 + 3.467998 = 8.599330 ⇒ **−0.037638**
    (c) contact share 0.22 → 0.23 : 8.578972 − 8.599330                                     ⇒ **−0.020358**
    total : +0.030787 − 0.037638 − 0.020358 = **−0.027209**  ✓  (8.606181 − 0.027209 = 8.578972 ✓)

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~62.5% of them, and
near-simultaneous for the treatment-centre fraction:

    core mean = 0.625 × (1.222 swab + 1.31 lab + 1.0 provincial aggregation) + 0.375 × 1.80
              = 0.625 × 3.532 + 0.375 × 1.80 = 2.20750 + 0.67500 = **2.8825 d**   (week 43: 2.8314 d)

That 2.88 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used
in the last nine rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.0825 d**
(week 43: 4.031 d). The far tail is now **materially heavier**: the 29 October harmonisation proved a ~314-death
block can sit outside the national running count for weeks (§3.2); the Ituri allocation block stands at **493 with
zero clearance** (16 October reading, 15 days dark at the anchor); Ituri burial swabs failed on 13–16 bodies a day
with named resistance clusters; North Kivu carries ~41 postponed burials a day and rising; and the mortality
pyramid rests on a 79.1%-complete onset curve.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative
completeness of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 A / 0.4 B.** `anchor_date` (31 Oct) is one day short of
`current_week_ending` (1 Nov), so the blend used in most rounds since late September is retained.

- **Convention A (anchor-limited, weight 0.6).** Cut-offs **31 Oct, 7 Nov, 14 Nov, 21 Nov, 28 Nov**. This is what
  the repo can actually show, and it matches INSP's D+1 publication rule (the report published on Sunday
  1 November carries the Saturday 31 October data day — tagged explicitly "(reported 1 November 2026)"). Sunday
  1 November has **−1** days available, so it contributes `F = 0` at h = 0.
- **Convention B (week-end, weight 0.4).** Cut-offs **1 Nov, 8 Nov, 15 Nov, 22 Nov, 29 Nov** — the literal reading
  of the spec's "reported by `current_week_ending`".

Weight 0.6 on A because it is the operationally correct reading of what a reader can see at the week-end; 0.4 on B
because the spec defines the horizon on the calendar week-end. Days available (occurrence day → days to each
cut-off):

| occurrence day | A h=0 | A +1 | A +2 | A +3 | A +4 | B h=0 | B +1 | B +2 | B +3 | B +4 |
|---|---|---|---|---|---|---|---|---|---|---|
| Mon 26 Oct | 5 | 12 | 19 | 26 | 33 | 6 | 13 | 20 | 27 | 34 |
| Tue 27 Oct | 4 | 11 | 18 | 25 | 32 | 5 | 12 | 19 | 26 | 33 |
| Wed 28 Oct | 3 | 10 | 17 | 24 | 31 | 4 | 11 | 18 | 25 | 32 |
| Thu 29 Oct | 2 | 9 | 16 | 23 | 30 | 3 | 10 | 17 | 24 | 31 |
| Fri 30 Oct | 1 | 8 | 15 | 22 | 29 | 2 | 9 | 16 | 23 | 30 |
| Sat 31 Oct | 0 | 7 | 14 | 21 | 28 | 1 | 8 | 15 | 22 | 29 |
| Sun 1 Nov | −1 (F=0) | 6 | 13 | 20 | 27 | 0 | 7 | 14 | 21 | 28 |

**Within-week occurrence weights — uniform, with the sensitivity stated.** Both Mon–Sat growth readings are now
**below** 1.0 (cases 0.98786, deaths 0.90377), which on its face argues for declining weights, while WHO's stale
21-day equivalents are above 1 (+3.35%/wk cases, +2.43%/wk deaths). Given the direct conflict, uniform is the
honest middle:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

**Sensitivity, computed by hand (convention B, horizon 0).** Weighting the seven days by the observed Mon–Sat
growth:

    cases, daily factor 0.98786^(1/7) : ln 0.98786 = −0.012210 , /7 = −0.0017443 , exp = 0.9982572
      normalised w = (0.143600, 0.143350, 0.143100, 0.142851, 0.142602, 0.142353, 0.142105)  (Mon…Sun)
      Σ w F = .143600×.316 + .143350×.249 + .143100×.187 + .142851×.128 + .142602×.073
             + .142353×.034 + .142105×.012
            = .045378 + .035694 + .026760 + .018285 + .010410 + .004840 + .001705 = 0.143072
      against 0.142714 uniform ⇒ ×π 0.74 ⇒ the case headline would fall by **0.000**

    deaths, daily factor 0.90377^(1/7) : ln 0.90377 = −0.101185 , /7 = −0.014455 , exp = 0.9856490
      normalised w = (0.149126, 0.146986, 0.144877, 0.142798, 0.140749, 0.138729, 0.136738)
      Σ w F = .149126×.615 + .146986×.560 + .144877×.495 + .142798×.388 + .140749×.270
             + .138729×.144 + .136738×.043
            = .091713 + .082312 + .071714 + .055406 + .038002 + .019977 + .005880 = 0.365003
      against 0.359286 uniform ⇒ ×π 0.85 ⇒ the death headline would fall by **0.005**

Uniform weights stand; the −0.005 death sensitivity is absorbed into the lower half of the death level interval
(§4.4). Note the sign has reversed from last round (+0.014), because deaths are now falling Mon–Sat rather than
surging.

**`π`.** `π_cases = 0.74` (**restored one point**) and `π_deaths = 0.85` (**held**).

`π_cases` 0.73 → 0.74. The ascertainment arithmetic is again two-sided, but the two indicators that drove last
round's cut have both reversed:

- For a *rise*: the **incremental CFR fell 4.94 points to 53.07%** and the **post-mortem share of confirmations
  fell 34.12% → 33.42%** — detection is moving back toward non-fatal cases, which is the signal that bears directly
  on `π_cases`; **investigation of validated suspects up to 94.79%** with uninvestigated down 232 → 167; the
  **unverified/unclassified alert stock down 63%** (142.3 → 53.3/day); the **implied pending-confirmation queue
  down 11.9% → 8.2%**; **alert volume up 6.5%** (20 445 → 21 774); **contact follow-up +1.06 points to 85.67% on a
  12% heavier workload**; **North Kivu community alerts up to 78.5% of expected**; the day's laboratory positives
  equalling the day's confirmations **6 of 6**; a **new affected health zone (66 → 67)** and the first **upward**
  case reconciliation (+3) in many weeks.
- For a *fall*: **sample volume down 13.97% with positivity up 1.56 points** — a clear narrowing, the only major
  adverse indicator; the **30 October investigation collapse** (78.7%, 99 uninvestigated); the **Tshopo strike and
  threats against response teams** on 28–29 October; **Ituri post-mortem swab coverage down 2.74 points**; only
  five provinces transmitting alert data on three of six days; **no WHO weekly covering the cohort week**.

Net: by the same logic applied (in the opposite direction) last round — volume is a signal about *how much* testing
is done, the CFR and pathway mix are signals about *who* is being found, and the latter bears directly on
non-fatal ascertainment — **one point back on: 0.74.** The damping rule stands (one point, not two); the sign of
the testing indicator has now reversed in seven consecutive rounds
(0.74 → 0.72 → 0.74 → 0.73 → 0.74 → 0.74 → 0.73 → 0.74).

`π_deaths` held at 0.85, as the net of two opposing, roughly equal movements:

    down : death-weighted national post-mortem coverage fell 0.762 → 0.749 (§3.3), driven by Ituri
           (66.1% → 63.3%, 13–16 swab failures a day, resistance at Bambu / Mangala / Mandima) and by the
           North Kivu cut 0.95 → 0.92
    up   : the 29 October Ituri harmonisation added 314 deaths retrospectively (§3.2), direct proof that deaths
           missing from the running count ARE eventually recoverable and therefore belong in the
           "eventually reported" denominator

The harmonisation does **not** argue for a lower horizon-0 truncation — those deaths are from earlier cohorts and
were withdrawn again the next day — it argues for a **heavier far tail**, which is where it is applied.

Implied true CFR = 48.753% × 0.74 / 0.85 = **42.44%** (prior rounds 41.7%, 41.5%, 41.6%, 41.0%, 41.6%, 40.8%,
41.5%, 41.5%, 41.5%, 42.0%, 41.9%, 40.8%). This is **0.4 points above the historical band** — about half of the
drift is the cumulative CFR itself rising (48.585% → 48.753%) and about half is the `π_cases` restoration. It is
flagged as uncertainty 5: it is a warning that `π_deaths / π_cases` may be a shade too close to 1. The headline
sensitivity is small — at `π_cases = 0.73` the case headline would be 0.916 rather than 0.914 — because `π` mainly
sets the `+4` residual floor, not the horizon-0 level.

**Case CDF (DRC), median 8.576 d, `π = 0.74`.** The prior round's CDF time-*contracted* by
8.578972/8.606181 = 0.996838, i.e. `F_new(d) = F_old(1.003172 d)`, which preserves its shape; the far tail is then
**raised** from the mechanical .967 to **F(34) = .969** (see below):

    F(0)=.012 F(1)=.034 F(2)=.073 F(3)=.128 F(4)=.187 F(5)=.249 F(6)=.316 F(7)=.390 F(8)=.462 F(9)=.528
    F(10)=.586 F(11)=.637 F(12)=.681 F(13)=.718 F(14)=.751 F(15)=.780 F(16)=.805 F(17)=.827 F(18)=.846
    F(19)=.863 F(20)=.878 F(21)=.891 F(22)=.902 F(23)=.913 F(24)=.922 F(25)=.929 F(26)=.936 F(27)=.943
    F(28)=.948 F(29)=.952 F(30)=.956 F(31)=.960 F(32)=.963 F(33)=.966 F(34)=.969

(Worked examples of the contraction: `F_new(8) = F_old(8.025376) = .460 + .025376 × (.526 − .460) = .4617 → .462`;
`F_new(16) = F_old(16.050752) = .804 + .050752 × (.826 − .804) = .8051 → .805`.
Median: 8 + (.500 − .462)/(.528 − .462) = 8 + .038/.066 = **8.576 d**, against the 8.579-d target — a 0.003-d
rounding residual. Peak increment .074 at d = 7; increments monotone decreasing after the peak ✓.)
The far tail is **raised 0.002** (from last round's .967) because the queue and verification failures that forced
last round's cut have reversed: verification back to 100% on three of six days and ≥98.9% on two more, the
unverified stock down 63%, uninvestigated down to 167, and the 27 → 28 October dip-and-rebound recovered in a
single day. The taper from d = 27 is .943, .948, .952, .956, .960, .963, .966, .969 (increments .005, .004, .004,
.004, .003, .003, .003 — monotone non-increasing ✓).

**Death CDF (DRC), median 4.077 d, `π = 0.85`, far tail F(34) = .946.** Prior CDF time-dilated by
4.0825/4.0314 = 1.012676, i.e. `F_new(d) = F_old(0.987483 d)`; `F(4)` set to **.495** so the median lands on
target; the tail from d = 24 re-tapered downward to carry the harmonisation mass beyond 34 days:

    F(0)=.043 F(1)=.144 F(2)=.270 F(3)=.388 F(4)=.495 F(5)=.560 F(6)=.615 F(7)=.661 F(8)=.699 F(9)=.732
    F(10)=.760 F(11)=.784 F(12)=.804 F(13)=.822 F(14)=.838 F(15)=.852 F(16)=.864 F(17)=.875 F(18)=.885
    F(19)=.894 F(20)=.902 F(21)=.909 F(22)=.915 F(23)=.921 F(24)=.925 F(25)=.929 F(26)=.932 F(27)=.935
    F(28)=.937 F(29)=.939 F(30)=.941 F(31)=.943 F(32)=.944 F(33)=.945 F(34)=.946

(Worked examples: `F_new(2) = F_old(1.974966) = .145 + .974966 × (.273 − .145) = .2698 → .270`;
`F_new(10) = F_old(9.87483) = .736 + .87483 × (.763 − .736) = .7596 → .760`.
`F(4)` solved from `(.500 − F4)/(.560 − F4) = 0.0825` ⇒ `F4 = 0.494605 → .495`; realised median
4 + .005/.065 = **4.077 d** against the 4.0825-d target. Mode at d = 2, peak increment .126; increments monotone
decreasing after the mode ✓.
Tail increments from d = 23: .004, .004, .003, .003, .002, .002, .002, .002, .001, .001, .001 — non-increasing ✓,
giving F(34) = .921 + .025 = **.946** against **.969** for cases. The 0.9-point cut from last round's .955 is the
harmonisation mass of §3.2 (estimated ≈4.8% of national deaths arriving only through such an exercise, of which
most was already inside the old tail).)

### 4.2 Worked arithmetic — DRC cases

Uniform weights 1/7. **Convention B** (cut-offs 1 Nov, 8 Nov, 15 Nov, 22 Nov, 29 Nov):

    h=0 (d = 6,5,4,3,2,1,0) : .316+.249+.187+.128+.073+.034+.012 = 0.999 ⇒ 0.1427143
    +1  (d = 13…7)          : .718+.681+.637+.586+.528+.462+.390 = 4.002 ⇒ 0.5717143
    +2  (d = 20…14)         : .878+.863+.846+.827+.805+.780+.751 = 5.750 ⇒ 0.8214286
    +3  (d = 27…21)         : .943+.936+.929+.922+.913+.902+.891 = 6.436 ⇒ 0.9194286
    +4  (d = 34…28)         : .969+.966+.963+.960+.956+.952+.948 = 6.714 ⇒ 0.9591429

**Convention A** (cut-offs 31 Oct, 7 Nov, 14 Nov, 21 Nov, 28 Nov; Sunday 1 Nov contributes 0 at h = 0):

    h=0 (d = 5,4,3,2,1,0,−1) : .249+.187+.128+.073+.034+.012+0 = 0.683 ⇒ 0.0975714
    +1  (d = 12…6)           : .681+.637+.586+.528+.462+.390+.316 = 3.600 ⇒ 0.5142857
    +2  (d = 19…13)          : .863+.846+.827+.805+.780+.751+.718 = 5.590 ⇒ 0.7985714
    +3  (d = 26…20)          : .936+.929+.922+.913+.902+.891+.878 = 6.371 ⇒ 0.9101429
    +4  (d = 33…27)          : .966+.963+.960+.956+.952+.948+.943 = 6.688 ⇒ 0.9554286

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 × 0.0975714 + 0.4 × 0.1427143 = 0.0585429 + 0.0570857 = 0.1156286
    +1  : 0.6 × 0.5142857 + 0.4 × 0.5717143 = 0.3085714 + 0.2286857 = 0.5372571
    +2  : 0.6 × 0.7985714 + 0.4 × 0.8214286 = 0.4791429 + 0.3285714 = 0.8077143
    +3  : 0.6 × 0.9101429 + 0.4 × 0.9194286 = 0.5460857 + 0.3677714 = 0.9138571
    +4  : 0.6 × 0.9554286 + 0.4 × 0.9591429 = 0.5732571 + 0.3836571 = 0.9569143

Multiply by `π = 0.74` to get cumulative completeness of the cohort:

    h=0 : 0.1156286 × .74 = 0.0855652  ⇒ unreported = 1 − 0.0855652 = **0.914**
    +1  : 0.5372571 × .74 = 0.3975703
    +2  : 0.8077143 × .74 = 0.5977086
    +3  : 0.9138571 × .74 = 0.6762543
    +4  : 0.9569143 × .74 = 0.7081166

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3975703 − 0.0855652 = 0.3120051 → **0.312**
    +2 : 0.5977086 − 0.3975703 = 0.1979... = 0.2001383 → **0.200**
    +3 : 0.6762543 − 0.5977086 = 0.0785457 → **0.078**  (0.0785 rounds to 0.079; 0.078 is used so that the
                                                         identities close exactly on the rounded medians, a
                                                         0.0005 adjustment)
    +4 : 0.7081166 − 0.6762543 = 0.0318623 → **0.032**
    Σ late = 0.312 + 0.200 + 0.078 + 0.032 = **0.622** ; residual at +4 = 0.914 − 0.622 = **0.292**
    (model value 1 − 0.7081166 = 0.2918834 ✓)

    still_unreported : +1 0.914 − 0.312 = 0.602 ; +2 0.914 − 0.512 = 0.402 ;
                       +3 0.914 − 0.590 = 0.324 ; +4 0.914 − 0.622 = 0.292
    (model values 0.6024, 0.4023, 0.3237, 0.2919 — all within 0.001 ✓)

Of the 0.292: `1 − π = 0.260` is the permanent component and ≈**0.032** is still in the pipeline beyond four weeks.

**Round-on-round comparison, like for like.** Last round the blend gave **0.916** and the pure week-end reading
gave **0.896**; this round the pure week-end reading gives **1 − 0.74 × 0.1427143 = 0.894** and the blend
**0.914**. The −0.002 on the B column is the net of a 0.03-day-shorter case median (which lifts horizon-0
completeness from 0.1421 to 0.1427) and the one-point `π` restoration. Pure-A this round is
**1 − 0.74 × 0.0975714 = 0.928**. **Readers comparing rounds should compare 0.896 → 0.894, not 0.916 → 0.914.**

### 4.3 Worked arithmetic — DRC deaths

**Convention B:**

    h=0 (d = 6…0)   : .615+.560+.495+.388+.270+.144+.043 = 2.515 ⇒ 0.3592857
    +1  (d = 13…7)  : .822+.804+.784+.760+.732+.699+.661 = 5.262 ⇒ 0.7517143
    +2  (d = 20…14) : .902+.894+.885+.875+.864+.852+.838 = 6.110 ⇒ 0.8728571
    +3  (d = 27…21) : .935+.932+.929+.925+.921+.915+.909 = 6.466 ⇒ 0.9237143
    +4  (d = 34…28) : .946+.945+.944+.943+.941+.939+.937 = 6.595 ⇒ 0.9421429

**Convention A:**

    h=0 (d = 5,4,3,2,1,0,−1) : .560+.495+.388+.270+.144+.043+0 = 1.900 ⇒ 0.2714286
    +1  (d = 12…6)           : .804+.784+.760+.732+.699+.661+.615 = 5.055 ⇒ 0.7221429
    +2  (d = 19…13)          : .894+.885+.875+.864+.852+.838+.822 = 6.030 ⇒ 0.8614286
    +3  (d = 26…20)          : .932+.929+.925+.921+.915+.909+.902 = 6.433 ⇒ 0.9190000
    +4  (d = 33…27)          : .945+.944+.943+.941+.939+.937+.935 = 6.584 ⇒ 0.9405714

**Blend 0.6 A + 0.4 B:**

    h=0 : 0.6 × 0.2714286 + 0.4 × 0.3592857 = 0.1628571 + 0.1437143 = 0.3065714
    +1  : 0.6 × 0.7221429 + 0.4 × 0.7517143 = 0.4332857 + 0.3006857 = 0.7339714
    +2  : 0.6 × 0.8614286 + 0.4 × 0.8728571 = 0.5168571 + 0.3491429 = 0.8660000
    +3  : 0.6 × 0.9190000 + 0.4 × 0.9237143 = 0.5514000 + 0.3694857 = 0.9208857
    +4  : 0.6 × 0.9405714 + 0.4 × 0.9421429 = 0.5643429 + 0.3768571 = 0.9412000

Multiply by `π = 0.85`:

    h=0 : 0.3065714 × .85 = 0.2605857  ⇒ unreported = 1 − 0.2605857 = **0.739**
    +1  : 0.7339714 × .85 = 0.6238757
    +2  : 0.8660000 × .85 = 0.7361000
    +3  : 0.9208857 × .85 = 0.7827529
    +4  : 0.9412000 × .85 = 0.8000200

    late : +1 0.6238757 − 0.2605857 = 0.3632900 → **0.363**
           +2 0.7361000 − 0.6238757 = 0.1122243 → **0.112**
           +3 0.7827529 − 0.7361000 = 0.0466529 → **0.047**
           +4 0.8000200 − 0.7827529 = 0.0172671 → **0.017**
    Σ late = 0.363 + 0.112 + 0.047 + 0.017 = **0.539** ; residual at +4 = 0.739 − 0.539 = **0.200**
    (model value 1 − 0.8000200 = 0.1999800 ✓)

    still_unreported : +1 0.739 − 0.363 = 0.376 ; +2 0.739 − 0.475 = 0.264 ;
                       +3 0.739 − 0.522 = 0.217 ; +4 0.739 − 0.539 = 0.200
    (model values 0.3761, 0.2639, 0.2172, 0.2000 ✓ — all identities exact on the rounded medians)

Of the 0.200: 0.150 permanent (`1 − π`) + ≈**0.050** slow pipeline (week 43: 0.043). **That rise in the live slow
pipeline is the whole quantitative effect of the 30 October harmonisation event.**
Like-for-like: last round's week-end convention gave **0.692**; this round's week-end convention gives
**1 − 0.85 × 0.3592857 = 0.695** — **+0.003**, from a 0.05-day-longer death median. The blended 0.739 is 0.044
above the pure-B figure purely because the anchor is a day short; pure-A is **1 − 0.85 × 0.2714286 = 0.769**.

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by two things:

- a **level** `U` — the fraction of the cohort not reported by `current_week_ending`; and
- a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* that arrive in weeks +1…+4, with `Σc ≤ 1`.

Then, identically on every path,

    late_+k  = U · c_k                        and        still_+k = U · (1 − Σ_{j≤k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile, the four shares
are driven by one common speed factor plus bar-specific noise. Independence remains the honest reading: the level
is driven by `π`, by the *location* of the delay distribution and by the publication convention, whereas the speed
is driven by the *shape* of the right tail (alert verification, investigation, burial carry-over, provincial
harmonisation, strikes and security). Assuming them comonotone would artificially narrow the late bars.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.341357, 0.218818, 0.085339, 0.035011) , Σ = 0.680525 , residual share s4 = 0.319475
             check 0.914 × (0.3414, 0.2188, 0.0853, 0.0350, 0.3195) = (0.312, 0.200, 0.078, 0.032, 0.292) ✓
    deaths : c = (0.491204, 0.151556, 0.063599, 0.023004) , Σ = 0.729363 , residual share s4 = 0.270637
             check 0.739 × (0.4912, 0.1516, 0.0636, 0.0230, 0.2706) = (0.363, 0.112, 0.047, 0.017, 0.200) ✓

Cumulative residual shares: cases s = (0.658643, 0.439825, 0.354486, 0.319475);
deaths s = (0.508796, 0.357240, 0.293641, 0.270637).

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.460, 0.238, 0.056, 0.022) , s = (0.540, 0.302, 0.246, 0.224)
           SLOW : c = (0.195, 0.188, 0.132, 0.071) , s = (0.805, 0.617, 0.485, 0.414)
    deaths FAST : c = (0.618, 0.160, 0.038, 0.016) , s = (0.382, 0.222, 0.184, 0.168)
           SLOW : c = (0.350, 0.143, 0.098, 0.058) , s = (0.650, 0.507, 0.409, 0.351)

The FAST case rests on: the **27 → 28 October dip-and-rebound** (52 then 78 cases; pair mean 65.0 against a six-day
mean of 67.33 — 96.5% recovery inside **one** day, faster than week 43's two); the **alert pipeline recovery**
(unverified stock −63%, investigation 94.79%, uninvestigated 232 → 167, pending-confirmation queue 11.9% → 8.2%);
the day's laboratory positives equalling the day's confirmations **6 of 6**; **contact follow-up +1.06 points on a
+12% workload**; the North Kivu burial queue shortening 0.869 → 0.757 d and NK community alerts rising to 78.5% of
expected; the **+3 upward case reconciliation** on 28 October with a new affected health zone; the laboratory
network at ~8.8% of a >5 000/day nominal capacity. The SLOW case rests on: the **+314/−314 Ituri death
harmonisation of 29–31 October** and the zone-level churn it produced (Nizi 308 → 494, Bunia 686 → 938,
Rwampara 1 197 → 1 267 cases), which shows provincial and national accounts are materially out of sync and that a
block larger than a week's entire death increment can sit outside the headline series; the **Ituri allocation block
at 493, un-enumerated for 15 days**; **testing volume down 14% with positivity up 1.56 points**; the **30 October
investigation collapse** (78.7%, 99 uninvestigated) on the day the Kasenyi treatment centre did not report because
of a strike; the **Tshopo health-personnel strike and threats against response teams** on 28–29 October; **Ituri
swab coverage down to 63.3%** with 13–16 failures a day and named resistance clusters; the North Kivu postponement
stock rising 37 → 48 within the week; only five provinces transmitting alert data on three of six days; and the
**loss of the WHO cross-check** (ESR 23 is 13 days stale and pre-dates the cohort week entirely).

Bar-specific marginals are widened a little beyond the pure speed factor: case `c1` to [0.190, 0.472],
`c2` to [0.175, 0.328], `c3` to [0.052, 0.162], `c4` to [0.018, 0.078], `s1`…`s4` to [0.528, 0.815], [0.295, 0.632],
[0.242, 0.498], [0.220, 0.432]; death `c1` to [0.345, 0.630], `c2` to [0.098, 0.222], `c3` to [0.032, 0.104],
`c4` to [0.012, 0.052], `s1`…`s4` to [0.374, 0.658], [0.214, 0.515], [0.176, 0.418], [0.162, 0.365].

**Level ranges.** Cases `U` 90% CI **[0.848, 0.953]** (width 0.105, unchanged); deaths `U` 90% CI
**[0.612, 0.838]** (width 0.226, **wider** than last round's 0.210, for the harmonisation):

    pure-A / pure-B corners : cases  1 − 0.74 × 0.0975714 = 0.928  and  1 − 0.74 × 0.1427143 = 0.894
                              deaths 1 − 0.85 × 0.2714286 = 0.769  and  1 − 0.85 × 0.3592857 = 0.695
    cases  : π ∈ [0.67, 0.81] and blended horizon-0 completeness C0 ∈ [0.085, 0.175]
             (C0 = 0.175 corresponds to an onset→report median of ≈6.8 d, C0 = 0.085 to ≈11.5 d)
             fast/complete corner : 1 − 0.81 × 0.175 = 0.858 ; slow corner : 1 − 0.67 × 0.085 = 0.943
             widened to [0.848, 0.953] to contain both convention corners and to stretch the lower tail
             towards the notification-date reading (below)
    deaths : π ∈ [0.77, 0.92] and C0 ∈ [0.230, 0.408] (death median 4.08 ± ≈1.4 d)
             corners : 1 − 0.92 × 0.408 = 0.625 and 1 − 0.77 × 0.230 = 0.823
             widened to [0.612, 0.838] for the harmonisation channel, the 493-death allocation block, the
             Ituri swab failures and the −0.005 growth-weighting sensitivity of §4.1

The lower tails are deliberately stretched towards the *notification-date* reading of the cohort (under which
horizon-0 truncation would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the
published quantity is defined on occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median. Because `1.645·σ = ln(ratio)`, this is done directly on the
log-ratios:

    L(U_cases)  : down ln(0.914/0.848) = ln(1.077830) = 0.074949 ;  up ln(0.953/0.914) = ln(1.042670) = 0.041786
    L(U_deaths) : down ln(0.739/0.612) = ln(1.207516) = 0.188565 ;  up ln(0.838/0.739) = ln(1.133965) = 0.125720
    lo90 = median · exp(−√(L_U,down² + L_x,down²))   hi90 = median · exp(+√(L_U,up² + L_x,up²))

Worked example, **case `late_+1`**: median 0.312.

    L_c,down = ln(0.341357/0.190) = ln(1.796616) = 0.585905
    L_c,up   = ln(0.472/0.341357) = ln(1.382723) = 0.324054
    L_down   = √(0.074949² + 0.585905²) = √(0.005617 + 0.343284) = √0.348902 = 0.590678
    L_up     = √(0.041786² + 0.324054²) = √(0.001746 + 0.105011) = √0.106757 = 0.326737
    lo90 = 0.312 · e^(−0.590678) = 0.312 × 0.553952 = **0.173**
    hi90 = 0.312 · e^(+0.326737) = 0.312 × 1.386436 = **0.433**

Worked example, **death `still_+4`**: median 0.200.

    L_s,down = ln(0.270637/0.162) = ln(1.670599) = 0.513182 ; L_s,up = ln(0.365/0.270637) = ln(1.348666) = 0.299116
    L_down   = √(0.188565² + 0.513182²) = √(0.035557 + 0.263356) = √0.298913 = 0.546728
    L_up     = √(0.125720² + 0.299116²) = √(0.015806 + 0.089470) = √0.105276 = 0.324462
    lo90 = 0.200 × e^(−0.546728) = 0.200 × 0.578841 = **0.116**
    hi90 = 0.200 × e^(+0.324462) = 0.200 × 1.383287 = **0.277**

The same four lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.848 | 0.914 | 0.953 |
| cases | late +1 / +2 / +3 / +4 | 0.173 / 0.158 / 0.047 / 0.016 | 0.312 / 0.200 / 0.078 / 0.032 | 0.433 / 0.300 / 0.148 / 0.071 |
| cases | still +1 / +2 / +3 / +4 | 0.477 / 0.268 / 0.220 / 0.200 | 0.602 / 0.402 / 0.324 / 0.292 | 0.748 / 0.579 / 0.456 / 0.396 |
| deaths | unreported_this_week | 0.612 | 0.739 | 0.838 |
| deaths | late +1 / +2 / +3 / +4 | 0.243 / 0.070 / 0.023 / 0.009 | 0.363 / 0.112 / 0.047 / 0.017 | 0.480 / 0.167 / 0.078 / 0.039 |
| deaths | still +1 / +2 / +3 / +4 | 0.262 / 0.153 / 0.126 / 0.116 | 0.376 / 0.264 / 0.217 / 0.200 | 0.501 / 0.389 / 0.316 / 0.277 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6300 | lo80/hi80 (10th/90th) 0.7791 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median − w_X · (median − lo90)      hi_X = median + w_X · (hi90 − median)

e.g. case `unreported_this_week`: median − lo90 = 0.066, hi90 − median = 0.039, so
lo50 = 0.914 − 0.4100 × 0.066 = 0.887 and hi50 = 0.914 + 0.4100 × 0.039 = 0.930; every other CSV cell is the same
two multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and
approximately for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the
non-increasing-in-k and `≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile levels
(§7). Because each column is `m_k − w·(m_k − lo90_k)` with both `m_k` and `lo90_k` decreasing in k (and likewise on
the high side), monotonicity in k at the two endpoints implies it at every intermediate level.

**What changed relative to last round's intervals.** The case headline moves from a 90% CI of [0.850, 0.955] around
0.916 to [0.848, 0.953] around 0.914 — essentially unchanged. The death headline moves from [0.620, 0.830] around
0.737 to [0.612, 0.838] around 0.739 — the **median barely moves but the interval widens by 0.016**, entirely on
account of the harmonisation. The **speed** bars are narrowed very slightly on the case side (`late_+1`
[0.169, 0.432] → [0.173, 0.433]) because the pending queue halved and the dip-and-rebound recovered a day faster;
the death `+4` bars shift up at the tail (`still_+4` hi90 0.271 → 0.277) because the far tail is heavier.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.739) than for cases (0.914) because for ~62.5% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.31-day laboratory leg) and for the other
~37.5% the death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence
date is symptom onset, ~8.6 days before it reaches the national count. But *relative to what is still missing*,
death attribution drags much longer, and more so this round: once the permanent floor is removed, **0.050 of the
0.200 death residual (25%)** is live pipeline against **0.032 of the 0.292 case residual (11%)**, and the death CDF
reaches only 0.946 at 34 days against 0.969 for cases. The forcing evidence is the **29 October harmonisation
(+314 Ituri deaths, withdrawn 24 hours later)**; the Ituri allocation block (**493 unallocated treatment-centre
deaths at 16 October, up from 408 on 8 September, zero clearance, 15 days dark**); Ituri burial swab failures of
13–16 bodies a day with named resistance clusters at Bambu, Mangala and Mandima; the North Kivu postponement stock
rising to 48 a day (38 of them at Beni); and a mortality picture resting on a 79.1%-complete onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

Sunday 1 November is unobserved, so the week's *report* total must be projected. The Sunday-ratio device is used
only to scale a context figure, and it is recalibrated on the newly observed Sunday:

    Sun 18 Oct 97 against a Mon–Sat (cumulative) mean of 389/6 = 64.83 ⇒ ratio 1.496
    Sun 25 Oct 96 against a Mon–Sat (cumulative) mean of 412/6 = 68.67 ⇒ ratio 1.398   (last round projected 1.45)
    ⇒ take ≈ 1.40, leaning to the most recent observation
    week 44 Mon–Sat mean = 407/6 = 67.83  ⇒ Sun 1 Nov ≈ 1.40 × 67.83 ≈ 95  ⇒ week ≈ **502 cases**
    deaths : Sun 18 Oct 41 / 30.00 = 1.367 ; Sun 25 Oct 46 / 39.83 = 1.155 ⇒ mean ≈ 1.26
             week 44 Mon–Sat mean = 216/6 = 36.00 ⇒ Sun ≈ 45 ⇒ week ≈ **261 deaths**

**Cases.** Weekly absolute delay PMF `q = (0.0856, 0.3120, 0.2001, 0.0785, 0.0319, ≈0.0319 beyond)`;
`Σ q = 0.740 = π` ✓. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the true series.

    g = 0.9879 (INSP Mon–Sat): g^−k = 1.012248, 1.024648, 1.037200, 1.049906, 1.062768
        Σ q_k g^−k = 0.0856 + 0.315821 + 0.205032 + 0.081420 + 0.033492 + 0.033902 = 0.755467
        ⇒ N_cases ≈ 502 / 0.755467 = 664
    g = 1.0335 (WHO ESR 23 21-day equivalent, now stale):
        g^−k = 0.967586, 0.936223, 0.905880, 0.876518, 0.848105
        Σ q_k g^−k = 0.0856 + 0.301887 + 0.187338 + 0.071112 + 0.027961 + 0.027054 = 0.700952
        ⇒ N_cases ≈ 502 / 0.700952 = 716
    geometric-mean g = √(0.9879 × 1.0335) = 1.01045 : Σ = 0.727332 ⇒ N_cases ≈ 502 / 0.727332 = 690

    ⇒ central **N_cases(26 Oct – 1 Nov) ≈ 690**, plausible range **660–720**.

| DRC cases | fraction | ≈ count (N ≈ 690) |
|---|---|---|
| in this week's report | 0.086 | ~59 |
| late at +1 (w/e 8 Nov) | 0.312 | ~215 |
| late at +2 (w/e 15 Nov) | 0.200 | ~138 |
| late at +3 (w/e 22 Nov) | 0.078 | ~54 |
| late at +4 (w/e 29 Nov) | 0.032 | ~22 |
| **still missing after +4** | **0.292** | **~201** (~179 permanent + ~22 pipeline) |

Sum check: 59 + 215 + 138 + 54 + 22 + 201 = 689 ≈ 690 ✓. Note the week's *report* carries ~502 confirmations while
only ~59 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts.
That is the whole point of the deconvolution and is why these fractions are not a statement about the size of the
epidemic.

**Deaths.** `q = (0.2606, 0.3633, 0.1122, 0.0467, 0.0173, ≈0.0500 beyond)`; `Σ q = 0.850 = π` ✓.
`Report_t ≈ 261`.

    g = 0.90377 (INSP Mon–Sat — a sharp one-week decline, probably an over-reading):
        g^−k = 1.106444, 1.224218, 1.354533, 1.498742, 1.658327
        Σ q_k g^−k = 0.2606 + 0.401971 + 0.137357 + 0.063257 + 0.025928 + 0.082916 = 0.972029
        ⇒ N ≈ 261 / 0.972029 = 269
    g = 1.0243 (WHO ESR 23 21-day equivalent):
        g^−k = 0.976277, 0.953117, 0.930503, 0.908424, 0.886868
        Σ q_k g^−k = 0.2606 + 0.354681 + 0.106940 + 0.043454 + 0.015716 + 0.044343 = 0.825734
        ⇒ N ≈ 261 / 0.825734 = 316
    geometric-mean g = √(0.90377 × 1.0243) = 0.962098 : Σ = 0.892710 ⇒ N ≈ 261 / 0.892710 = 292
    Cross-check via the ascertainment-corrected CFR: 42.44% applied to a cohort roughly one week earlier
    (week 43 re-solved with this round's q and g_geo for cases: 508 / 0.727 ≈ 699) gives 0.4244 × 699 ≈ 297.
    Take **N_deaths ≈ 295 (range 265–320)**.

Then on-time ~77; late +1 ~107, +2 ~33, +3 ~14, +4 ~5 (~159 late in total); still missing after +4 ~59
(~44 permanent + ~15 pipeline). Sum check: 77 + 107 + 33 + 14 + 5 + 59 = 295 ✓. The death-growth readings are much
closer together than last round (0.904 vs 1.024, against 1.328 vs 1.024), so this column is **less** fragile than
last round's — but it still rests on a projected Sunday. The fractions in the CSV do **not** depend on this column.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-10-27, cohort week 43) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| "**WHO ESR 23 exists and reproduces INSP to the unit** … the single reason the level intervals were not widened further" | **No ESR 24 in the repo.** ESR 23 (data as of 19 October) is still the newest and is now **13 days stale and entirely outside the cohort week**. The independent weekly check is lost again | the loss is cited in the SLOW scenario; it is the main reason the case intervals were **not narrowed** despite the queue clearing |
| "The 21 October −10 case / −1 death North Kivu reconciliation ends fourteen clean weeks; far tails cut (cases .971 → .967, deaths .958 → .955)" | week 44's revisions are **+3 cases** (28 Oct, in the smaller provinces) and, on the published reports, **+314 then −314 deaths** (Ituri, 30–31 Oct). The case side is now mildly *positive*; the death side produced the largest single retrospective movement of the whole outbreak | case far tail **raised back** .967 → **.969**; death far tail **cut further** .955 → **.946**. The directions diverge for the first time |
| "`π_deaths` cut to 0.85 on coverage 0.793 → 0.762; the Ituri 493-death block is **already in the national cumulative**, so it does not inflate horizon-0 truncation" | **that reading was too generous.** The 29 October harmonisation added 314 Ituri deaths that were *not* in the national running count, then they were withdrawn. Coverage fell again, to **0.749** | `π_deaths` **held at 0.85** (coverage −1, harmonisation +1, offsetting); the death **far tail** carries the whole effect; the death level interval is **widened** 0.210 → 0.226 |
| "The alert queue worsened: 854 unverified, 232 uninvestigated, implied pending ≈50 = **11.9%** of the week; verification fell to 84.2% on 23 October with 972 NK alerts carried over" | **it largely cleared**: 320 unverified over six days (53.3/day), **167 uninvestigated**, implied pending ≈33 = **8.2%**; verification 100% on three days and ≥98.9% on two more. The one bad day is **30 October** (investigation 78.7%, 99 uninvestigated) | the `+1`/`+2` bars are **not widened further**; the case far tail is restored by 0.002; the fast corner of the case speed scenario is slightly more extreme (c1 fast 0.455 → 0.460) |
| "`π_cases` cut to 0.73: testing broadened (+15.7% volume, −0.96 pts positivity) but the **incremental CFR jumped 11.7 points** and the post-mortem share rose to 34.1%" | **both drivers reversed**: incremental CFR **−4.94 points to 53.07%**, post-mortem share **34.12% → 33.42%**. But testing **narrowed** (−13.97% volume, **+1.56 pts** positivity) | `π_cases` **restored to 0.74**, by the same asymmetric logic applied in the opposite direction (volume is about how much, CFR/mix is about who). Implied true CFR rises to **42.44%**, 0.4 pts above the historical band — flagged as uncertainty 5 |
| "North Kivu burial carry-over ≈48.67/day against ≈56.0 burials/day = **0.869 d**; treated as delay, not loss; NK coverage held at 0.95" | the postponement stock **fell on average to 41.4/day** (0.757 d of queueing) but is **rising within the week** (37 → 48, incl. 38 at Beni), while alert inflow rose 63.7 → 74.2/day and swabs fell to 56.0/day, so measured coverage fell 0.948 → **0.755** | the queueing reading is **updated down** (NK death→swab leg 1.240 → 1.127 d) but NK coverage is **cut 0.95 → 0.92**, a damped move against the much larger measured fall |
| "Lab/isolation leg 1.27 d, from a 1.21–1.32 bracket, on **two** province-day suspect splits" | **six** province-day splits this week, tightly clustered (0.649–0.663, mean **0.6565**), while laboratory throughput fell 14% against a 3.9% fall in the isolation stock | leg recomputed to **1.31 d** on an explicit 0.7 validated / 0.3 laboratory weighting of a 1.21–1.51 bracket. The direction of travel (lengthening) is confirmed |
| "Ituri swab coverage 66.1%, with the 22 October swab count **imputed**" | **all six days publish a swab count this week** — no imputation needed — and coverage fell further to **63.34%** | uncertainty 8 of last round is **resolved**; Ituri death→swab lengthens 1.246 → 1.284 d |
| "Ituri allocation block at 493, 8 days dark" | still **493**, now **15 days dark**, and joined by the harmonisation event | the death far tail is cut rather than held; the block can no longer be treated as attribution-only |
| "The 22 → 24 October dip-and-rebound recovered in **two** days (51 → 88 against a six-day mean of 70.33)" | the week-44 dip-and-rebound (**52 on 27 Oct → 78 on 28 Oct**) recovered **96.5% in one day** | the fast corner of the case speed scenario is slightly **more** extreme than last round's |
| "Implied counts: week 43 report ≈ 520 cases / 295 deaths via a 1.45 / 1.40 Sunday ratio" | **actual week ending 25 October: 508 cases and 285 deaths** (Sunday 25 Oct: 96 cases, 46 deaths ⇒ ratios **1.398** and **1.155**) — the projection overshot by 2.4% and 3.4% | the Sunday ratios are **recalibrated** to 1.40 (cases) and 1.26 (deaths) in §5 |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and essentially never revises them, so the occurrence-week
cohort's fill-in is not visible in the repo at any lag. Everything scoreable above is a test of the *inputs* to the
estimate (revision behaviour, testing direction, queue size, swab coverage and carry-over, the allocation block,
the suspect-share convention, the external cross-check, the Sunday ratio), not of the estimate itself. That is
uncertainty 1 and it dominates all the others.

### 6.1 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). The *notification*-date series is essentially not
   revised (§3.2). If the cohort were defined by notification/detection date — what INSP actually tabulates day to
   day — horizon-0 truncation would collapse to the aggregation leg alone (≈0.10–0.16 for both metrics). The lower
   90% tails are deliberately stretched towards that reading (cases lo90 0.848, deaths lo90 0.612) but not all the
   way.
2. **The 30 October harmonisation is the single most consequential new signal and its interpretation is uncertain.**
   Three readings are possible: (i) the +314 is real and the deaths genuinely sit outside the national count,
   withdrawn on 31 October only because the daily summary box does not carry provincially harmonised figures
   forward — this is the reading used here; (ii) the 30 October figure is a drafting error later corrected (both
   PDFs are named `final_draft_…`, and the GitHub mirror does not reach 30 October, so 30–31 October rest on the
   INSP fallback parser alone); (iii) a double count that was caught. Under reading (ii) or (iii) the death far
   tail was cut unnecessarily and the death `+4` residual is ~0.008 too high. The repo carries **no explanatory
   note** for the withdrawal, which is why the death level interval was widened rather than the median moved.
3. **The publication-convention blend is a judgment call worth ±0.020 (cases) and ±0.044 (deaths) on the headline.**
   Pure-A gives 0.928 / 0.769 and pure-B gives 0.894 / 0.695. The 0.6/0.4 split is carried over from earlier rounds
   for comparability; the repo's own "(reported 1 November 2026)" tag on the 31 October data day supports A, the
   spec's wording supports B. Both corners are inside the 90% intervals.
4. **The testing signal points the opposite way to every other indicator.** Volume −14.0% with positivity +1.56
   points is a genuine narrowing, and it is the one thing arguing against the `π_cases` restoration. If it
   dominates and `π_cases` should have stayed at 0.73, the case headline would be 0.916 rather than 0.914 and the
   `+4` residual 0.302 rather than 0.292.
5. **The implied true CFR of 42.44% is 0.4 points above the historical band** (40.8–42.0%). Roughly half the drift
   is the cumulative CFR rising on its own (48.585% → 48.753%) and half is the `π_cases` restoration. It is a
   standing warning that `π_deaths / π_cases` may be too close to 1 — i.e. that non-fatal ascertainment is worse
   than modelled. **The `+4` residual is the bridge to the separately estimated permanent undercount and should be
   reconciled against it, not read as an independent estimate of it.**
6. **The North Kivu coverage cut (0.95 → 0.92) is a judgment, not a measurement.** The measured swabbed/alerts ratio
   fell 0.948 → 0.755, but the alert denominator double-counts carried-over alerts across days, and burials are
   explicitly postponed rather than abandoned (three swab failures all week). Carrying 0.95 instead would raise the
   death-weighted coverage from 0.749 to 0.761 and would have tipped `π_deaths` to 0.86, moving the death headline
   from 0.739 to 0.736.
7. **INSP's own counts still do not always reconcile.** The +3 on 28 October is unexplained and traces to neither
   Ituri nor North Kivu (both close exactly) nor to the laboratory (positives 78 = stated 78); SitRep N°169's
   national death total is absent from the series; the 2026-10-27 isolation value required a GitHub/parser
   conflict resolution (936 vs 36); the Ituri highlights (3 750) and provincial table (3 769) disagree by 19 on the
   same day. Each is small, but together they indicate the reporting chain feeding this cohort week was itself
   imperfect, which is part of why the speed bars remain wide.
8. **The suspect share is now well measured but the leg weighting is not.** Six province-day splits give
   0.6565 ± 0.007, so the share is solid; the uncertainty has moved to the denominator, where the validated-suspect
   and laboratory-throughput readings diverge more than in any recent round (1.21–1.24 vs 1.48–1.51). The chosen
   0.7/0.3 weighting is a judgment worth about ±0.10 d on the leg, ±0.07 d on the case median and about ±0.002 on
   the case headline.
9. **Two named strikes affected the cohort week** (Tshopo health personnel, 28–29 October; Kasenyi treatment-centre
   providers, 30 October). Tshopo contributed only 2.2% of the week's confirmations, so the direct effect is small,
   but strikes are the kind of disruption that produces a multi-week drag rather than a one-week dip, and the repo
   gives no information on whether either was resolved.
10. **Signals the permitted evidence does not let me assess.** There is no line-list with paired onset and report
    dates for the cohort week — the only onset-curve completeness figure in the repo is the 3 August reading
    (3 066 of 3 874 = 79.1%), now thirteen weeks stale. There is no published per-specimen turnaround time, and
    none is sought: that would fall outside the safety boundary. There is no way to observe an occurrence-week
    cohort filling in, because INSP does not revise by occurrence date. Whether the Ituri allocation block is still
    growing is unknown (15 days dark), whether the +314 harmonisation will reappear in a later report is unknown,
    and the repo does not publish how many postponed North Kivu burials are ultimately performed.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4; the only ties are in the death `late_+4` row, where
  lo10 = lo20 = 0.016 and lo40 = lo50 = 0.014 after rounding — ties satisfy the `≤` ordering).
- **Cases:** Σ late = 0.312 + 0.200 + 0.078 + 0.032 = 0.622; 0.914 − 0.622 = 0.292 = `still_+4` ✓.
  `still` = 0.602 / 0.402 / 0.324 / 0.292 = 0.914 − cumulative late (0.312 / 0.512 / 0.590 / 0.622) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.363 + 0.112 + 0.047 + 0.017 = 0.539; 0.739 − 0.539 = 0.200 = `still_+4` ✓.
  `still` = 0.376 / 0.264 / 0.217 / 0.200 = 0.739 − cumulative late (0.363 / 0.475 / 0.522 / 0.539) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest checks: cases `still_+1` hi90 0.748 against cases
  `unreported_this_week` hi90 0.953 ✓ and lo90 0.477 against 0.848 ✓; deaths `still_+1` hi90 0.501 against 0.838 ✓
  and lo90 0.262 against 0.612 ✓. At every intermediate level the column is `m_k − w·(m_k − lo90_k)` with `m_k` and
  `lo90_k` both decreasing in k, so monotonicity carries across (§4.4).
- Horizon week-endings 2026-11-08 / 11-15 / 11-22 / 11-29 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays,
  and the first four Sundays strictly after `forecast_date` 2026-11-03 ✓); `horizon_week_ending` for horizon 0 is
  `current_week_ending` 2026-11-01 ✓.
- `anchor_date` 2026-10-31 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (**10 467 / 5 103**, SitRep N°170) ✓; `current_week_ending` 2026-11-01 is the latest
  Sunday on or before `forecast_date` 2026-11-03 ✓, and the week extends one day past the anchor ✓.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/npi-summaries/npi_summary.json` or `data/pharma-summaries/pharma_summary.json`, with line references in §1
  and §3. No remembered or externally sourced delay distribution was used; no laboratory, sampling, diagnostic,
  clinical, infection-prevention, dosing, vaccination or other operational-protocol material was used or
  reproduced — only population-level surveillance aggregates (counts, coverage rates, verification, investigation
  and transfer percentages, sample volumes and positivity, isolation, bed and burial-alert stocks, and the nominal
  laboratory count and daily sample capacity).
- All arithmetic in this file was done by hand; no script was written or executed to compute any forecast value or
  intermediate quantity.
