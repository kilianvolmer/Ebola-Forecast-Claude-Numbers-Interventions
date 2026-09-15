# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak

`forecast_date` **2026-09-15** · `anchor_date` **2026-09-12** · `current_week_ending` **2026-09-13** (epi week 37, Mon 7 Sep → Sun 13 Sep)
Companion CSV: `forecasts/future_underreporting/2026-09-15.csv` (**18 rows = 1 country × 2 metrics × 9 quantities**)

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (deaths) that truly
occurred in **7 → 13 September 2026**, what fraction was **not** in that week's report, and how much of it arrives as
**late reports** in the four following weekly reports. It is **not** a four-week incidence forecast and it is **not**
the permanent-undercount estimate. The `still_unreported_fraction` at `+4` is the bridge: the residual still missing
after four weeks of backfill, which hands over to the separately-estimated permanent undercount.
"Unreported this week" ≠ "never reported".

**Priors.** `reasoning/2026-09-08_future-underreporting.md` (cohort week 36, 31 Aug – 6 Sep) and behind it the
2026-09-01, 2026-08-25, 2026-08-18, 2026-08-11, 2026-08-04 and 2026-07-28 files are used as priors and explicitly
revised below (§6/§7), not copied.

**Three headline changes this round.**

1. **WHO's weekly external situation report 17 (data as of 6 September 2026) is in the repo, and it reconciles
   *exactly* with INSP.** WHO 17 records 6 686 confirmed cases and 3 226 confirmed deaths at 6 September — the same
   figures the INSP daily series carries — and its two 21-day case windows reproduce the INSP Mon–Sun weekly
   increments to the case (1 665 = 563 + 516 + 586; 1 759 = 540 + 579 + 640, §3.1). For the first time in this series
   there is an independent, more authoritative aggregation of an entire past six-week block, and it shows **no
   retrospective revision of the report-date series at all** (§3.2). The same holds for the alert denominator
   (§3.3). This tightens the case-side `+3`/`+4` tail.
2. **Alert verification collapsed.** Week 36 mean verification 90.14% → **week 37 81.74%**, with **64.9% on
   8 September**, the worst day in the series; **2 144 alerts went unverified in six days against 1 215 in week 36
   (+76%)**. That is an accruing within-week verification backlog and it is the main upward pressure on the `+1`
   bar and on the width of the `+1`/`+2` intervals (§3.3).
3. **A seventh province and a measured laboratory-backlog dump.** Sud Ubangi (Bulu health zone) was confirmed on
   10 September, ~1 000 km from the epicentre, and on the same day Haut-Uélé ran **236 samples against a normal
   ~20/day** at 2.5% positivity — a ≈10.8-day provincial laboratory backlog cleared in a single day (§3.3). Both are
   direct in-repo evidence on the shape of the delay's tail.

Like-for-like (convention-B) the headline is **flat for cases (0.896 → 0.896)** and slightly **better for deaths
(0.705 → 0.695)**.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / confirmed deaths / recovered / patients in isolation, 2026-05-14 → **2026-09-12**; rows 2026-09-06 … 2026-09-12 are the cohort-week series used in §3 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series (`INRB-UMIE/BDBV2026-Data`) `latest_date = 2026-09-10` on four columns, `latest_value` **7022** (cases) / **3398** (deaths) / **1671** (recovered) / **837** (isolation), all `downloaded_this_run: false` / `used_local_cache: false`; `insp_fallback` for **2026-09-12** = SitRep **N°121** (`https://insp.cd/sitrep-n121-mvebdb-12-09-2026/`, pdf `SitRep_MVEBDB_121_12_09_2026.pdf`, `report_number 121`, `downloaded_report: false`) carrying cases **7200**, deaths **3475** and a junk `recovered` value of **"7"** (correctly dropped by the pipeline — the CSV cell is blank); a second `insp_gap_fallback` for **2026-09-11** = SitRep **N°120**, cases **7113**, deaths **3437**, `recovered`/`isolation` among `missing_columns`. `insp_parser_preferred_overrides` still fix 2026-08-08 and 2026-08-25 |
| `data/processed/outdated_INSP_reports.csv` | three rows only; last supersession **2026-07-28T00:26Z** (a 19 May report). **No INSP report of the cohort week has been superseded or republished** — the delay measured below is not a republication artefact |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_updated_relative = "Updated 49 days ago"` (was 42), cumulative frozen at 20 cases, `latest_total_persons_tested = 3525` unchanged for a **third** week; `case_series_end 2026-07-28` |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 835 ff.): `last_confirmed_case_date "2026-09-12"`, `status "active"`; day-by-day narrative for SitReps **N°116 → N°121** (7 → 12 Sep) and **WHO weekly external situation report 17 (data as of 6 September 2026 — new this round)**. Ituri record line 1686 ff. (SitRep-by-SitRep provincial cumulatives), North Kivu record line 5165 ff., Mongbwalu line 2294 ff. Uganda country record line 3809 ff. (`status "ended"`, `last_confirmed_case_date "2026-06-21"`); France line 13340 ff.; Germany line 16048 ff. |
| `data/context-summaries/context_summary.json` | line 4337 (revisions / harmonisation / internal inconsistencies, incl. the Ituri death-allocation block through **8 Sep** and WHO 17's caution on the −5.3% / −9.9% 21-day changes), 5181 (alert table + contact follow-up), 12338 (isolation & bed occupancy), 13652 (curve / pyramid completeness at 27 Jul), 17393 + **26869** (alert-volume volatility, the 8 September verification collapse, WHO's week-36 alert aggregate), 17601 + 25125 (burial resistance), 2139 (Ituri ring opening, IPC stockouts), 24513 (Tshopo refusals / "Ebola business" rumours), 26911 (South Kivu points of entry), 9996 (WHO epidemic-curve onset completeness), 5840 / 14659 (points of entry, strikes, insecurity) |
| `data/npi-summaries/npi_summary.json` | **line 3066 — national laboratory enumeration for 7–10 September with per-province samples and positives**, plus WHO's "19 operational laboratories and testing units"; line 713 (alert performance 7–12 Sep with verified / validated / transferred); line 1610 (contact-follow-up rates **with denominators** 7–12 Sep); line 2368 (Ituri death alerts / safe burials / swabs 7–12 Sep); line 12466 (North Kivu burial pillar 7–12 Sep); line 5130 (patients in isolation 11–12 Sep with provincial split and bed occupancy); line 7700 + 11953 (ring opening, Ituri and North Kivu); line 16000, 10490, 5823, 6586 (laboratory staffing, triage, IPC inputs, traveller volumes) |
| `data/pharma-summaries/pharma_summary.json` | checked for an independent isolation/bed series for the cohort week; none newer than the npi/context blocks above, so no independent delay quantity was taken from it |

**WHO's newest weekly is report 17, data as of 6 September 2026** (`spread_summary.json` line 843). A grep for
"situation report 1[89]" and for "data as of 13 September 2026" across `data/` returns nothing. So the cohort
**week 37 again has no WHO weekly** and rests on INSP dailies N°116–N°121; but — unlike every prior round — the
*preceding* week is now covered by a WHO weekly that can be reconciled against INSP (§3.2). **INSP is treated as
authoritative wherever the two touch; on 6 September they do not disagree at all.**

---

## 2. Frame

**a) Calendar.** 2026-01-01 = Thursday. Day-of-year of 2026-09-15 = (31+28+31+30+31+30+31+31) + 15 = 243 + 15 = 258;
(258 − 1) mod 7 = 257 mod 7 = 257 − 252 = 5; Thursday + 5 = **Tuesday**. Cross-checks: 2026-09-13 → day 256,
255 mod 7 = 3 → **Sunday**; 2026-09-12 → day 255, 254 mod 7 = 2 → **Saturday**; 2026-09-07 → day 250,
249 mod 7 = 4 → **Monday**. Independently anchored by the Uganda dashboard string `"Tuesday, 28 July 2026"` (day 209,
208 mod 7 = 5 → Tuesday ✓). ISO week 1 of 2026 begins Mon 2025-12-29; week 37 begins 2025-12-29 + 36×7 = +252 d =
**2026-09-07** and ends **2026-09-13**. So the most recent Mon–Sun reporting week — the cohort — is **week 37,
Mon 7 Sep → Sun 13 Sep**, and `forecast_date` 2026-09-15 is the Tuesday after it.

**b) Anchor — one day short again.** The newest data point held is **SitRep N°121 for the reporting day of
12 September 2026**. `spread_summary.json` line 843: *"N°121 for the reporting day of 12 September 2026 records 87 new
confirmed cases nationally, including 28 community deaths confirmed by post-mortem swab, together with 10 confirmed
intra-CTE deaths, bringing the national cumulative total to 7,200 confirmed cases and 3,475 confirmed deaths (case
fatality 48.3%). The new cases were notified in Ituri (44), North Kivu (37), Haut-Uélé (3) and Tshopo (3)…"* So
`anchor_date = 2026-09-12 = current_week_ending − 1 d`: **six of the seven cohort days have had a reporting
opportunity**. The 13 September report (N°122) is not in the repo. Effective publication gap from anchor to
`forecast_date` = **3 days**, the same as last round. Because the anchor is again one day short, the **0.6 A / 0.4 B
publication-convention blend is again in force** (§4.1) — exactly as last round, so the two rounds *are*
like-for-like on the blended figure this time.

**c) Reconstructed daily series for the cohort week** (SitReps N°116–N°121 via `spread_summary.json` line 843, each
value cross-checked against the CSV):

| date | SitRep | cum cases | new cases | cum deaths | new deaths | of which community |
|---|---|---|---|---|---|---|
| Sun 6 Sep | N°115 | 6 686 ✓CSV (= WHO 17) | 82 | 3 226 ✓CSV (= WHO 17) | 51 | — |
| Mon 7 Sep | N°116 | 6 757 ✓CSV | 71 (Ituri 41, NK 27, HU 3) | 3 267 ✓CSV | 41 (31 + 10) | 31 |
| Tue 8 Sep | N°117 | 6 843 ✓CSV | 86 (Ituri 55, NK 27, HU 2, Tshopo 2) | 3 310 ✓CSV | 43 (19 + 24) | 19 |
| Wed 9 Sep | N°118 | 6 942 ✓CSV | 99 (Ituri 47, NK 46, HU 6) | 3 349 ✓CSV | 39 (29 + 10) | 29 |
| Thu 10 Sep | N°119 | 7 022 ✓CSV | 80 (Ituri 30, NK 43, HU 6, **Sud Ubangi 1**) | 3 398 ✓CSV | 49 (31 + 18) | 31 |
| Fri 11 Sep | N°120 | 7 113 ✓CSV | 91 (NK 50, Ituri 33, HU 6, Tshopo 1, BU 1) | 3 437 ✓CSV | 39 (32 + 7) | 32 |
| **Sat 12 Sep** | **N°121** | **7 200 ✓CSV** | **87** (Ituri 44, NK 37, HU 3, Tshopo 3) | **3 475 ✓CSV** | **38 (28 + 10)** | **28** |
| Sun 13 Sep | *(not held)* | — | — | — | — | — |

Provincial cross-check: Ituri 41+55+47+30+33+44 = **250**; North Kivu 27+27+46+43+50+37 = **230**; Haut-Uélé
3+2+6+6+6+3 = **26**; Tshopo 0+2+0+0+1+3 = **6**; Bas-Uélé **1**; Sud Ubangi **1**. Sum
250+230+26+6+1+1 = **514** = the six-day national increment (7 200 − 6 686 = 514 ✓). Health zones: **62 of 167
(37.1%)** from 10 September, the denominator having grown from 151 because Sud Ubangi entered — **one** new health
zone in the cohort week (Bulu), as in week 36.

**d) Affected countries — DRC only; Uganda excluded again.**

- **DRC — included, active.** SitRep N°121 (12 Sep): 7 200 confirmed cases, 3 475 confirmed deaths, CFR 48.3%, 62 of
  167 health zones in **seven** provinces. `spread_summary.json` lines 840–841: `last_confirmed_case_date
  "2026-09-12"`, `status "active"`.
- **Uganda — EXCLUDED (no active transmission).** `spread_summary.json` lines 3814–3815: `status "ended"`,
  `last_confirmed_case_date "2026-06-21"`. **WHO external situation report 17 (data as of 6 September 2026)** — the
  newest and most authoritative statement in the repo — *"lists Uganda's outbreak status as ended, with no new
  confirmed case and no new confirmed death in the last seven days and cumulative totals unchanged at 20 confirmed
  cases and 2 confirmed deaths plus 1 probable case and 1 probable death (21 cases, 3 deaths, case fatality 14.3%)."*
  The MoH declared the outbreak over on 28 July; the dashboard is now **49 days stale**
  (`numerical_data_uganda_metadata.json`), `latest_total_persons_tested` unchanged at 3 525 for a third week, and the
  case series shows 0 new cases on every day since 22 June. Uganda's true cohort for 7–13 Sep is ≈ 0 cases and
  ≈ 0 deaths, so there is no occurrence cohort whose completeness can be assessed; a conditional profile is kept in
  §7 and deliberately **not** in the CSV. *(The task framing's parenthetical says "currently DRC and Uganda"; the
  repo evidence — WHO 17 and the Uganda MoH — says Uganda ended. Data discipline decides it. The exclusion is a
  status judgement, reversible the moment a re-introduction is confirmed.)*
- **Also excluded:** France (single imported case, `spread_summary.json` line 13340 ff., outbreak over under WHO's
  42-day norm) and **Germany** (line 16048 ff.: a single medevaced US humanitarian worker flown to Frankfurt
  University Hospital, `first_case_date` and `last_confirmed_case_date` both `null`, *"no local transmission
  reported"*, and absent from WHO's country summary table) — imported / medevac-only.

**e) Repo-series integrity.** Every cohort row reconciles exactly with the INSP narrative on the two confirmed-series
columns:

| CSV date | CSV cases / deaths / recovered / isolation | narrative | status |
|---|---|---|---|
| 2026-09-06 | 6686 / 3226 / 1563 / 819 | **WHO 17**: 6 686 / 3 226 | clean ✓ |
| 2026-09-07 | 6757 / 3267 / 1590 / 813 | N°116: 6 757 / 3 267 | clean ✓ |
| 2026-09-08 | 6843 / 3310 / 1611 / 833 | N°117: 6 843 / 3 310 | clean ✓ |
| 2026-09-09 | 6942 / 3349 / 1647 / 823 | N°118: 6 942 / 3 349 | clean ✓ |
| 2026-09-10 | 7022 / 3398 / 1671 / 837 | N°119: 7 022 / 3 398 | clean ✓ (= GitHub `latest_value` on all four columns) |
| 2026-09-11 | 7113 / 3437 / — / — | N°120: 7 113 / 3 437 | clean ✓ on cases/deaths; recovered + isolation missing (fallback `missing_columns`) |
| 2026-09-12 | 7200 / 3475 / — / — | N°121: 7 200 / 3 475 | clean ✓ on cases/deaths; the fallback's `recovered = "7"` is junk and was correctly dropped |

No column shift, no repair needed, second consecutive clean round on cases and deaths. The *loss* this round is the
`recovered` and `isolation` columns for 11–12 September; both are recovered from the narrative in §3.4 (855 and 923
patients in isolation) so the Little's-law calculation is not broken. Legacy defects unchanged: row 2026-08-05 still
blank on cases/deaths/recovered; rows 2026-08-06/-07 and -12/-13/-14 still lack `recovered`; the suspect columns end
at 2026-08-04 (270) and 2026-07-11 (91); the column label `national_suspected_cases_in_isolation` remains wrong — it
is *total patients in isolation* (re-verified in §3.4). All `insp_gap_fallbacks` still carry
`downloaded_report: false`, and this round **both** GitHub flags are false (`downloaded_this_run: false`,
`used_local_cache: false`), so the provenance chain is the parsed GitHub series plus the narrative summaries.

**f) Horizons.** `+1` **2026-09-20**, `+2` **2026-09-27**, `+3` **2026-10-04**, `+4` **2026-10-11**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 13 Sep + 21 d = 34 − 30 = 4 Oct ✓, + 28 d = 41 − 30 = 11 Oct ✓; all
Sundays).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments (cumulative differences at Sunday week-ends)

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-07-26 | 3 262 | **839** (272 retrospective) | 1 437 | **470** (174 retrospective) |
| 2026-08-02 | 3 802 | 540 | 1 707 | 270 |
| 2026-08-09 | 4 381 | 579 | 2 011 | 304 |
| 2026-08-16 | 5 021 | 640 | 2 378 | 367 |
| 2026-08-23 | 5 584 | 563 | 2 680 | 302 |
| 2026-08-30 | 6 100 | 516 | 2 950 | 270 |
| 2026-09-06 | 6 686 | **586** (realised) | 3 226 | **276** (realised) |
| **2026-09-13 (cohort)** | 7 200 @ 12 Sep | **514 in 6 observed days ⇒ ≈ 588 projected** | 3 475 @ 12 Sep | **249 in 6 observed days ⇒ ≈ 294 projected** |

Arithmetic: 7 200 − 6 686 = **514** cases and 3 475 − 3 226 = **249** deaths over the six days 7–12 September.

**The prior round's Sunday projection can now be scored.** It projected ≈ 570 cases and ≈ 258 deaths for w/e 6 Sep
from 504 cases and 225 deaths in six days; the realised week was **586 / 276**, i.e. errors of **−2.7%** and
**−6.5%** (it *under*-predicted, against +2.1% / +2.0% over-prediction two rounds earlier). The measured Sunday
6 September was **82 cases and 51 deaths**, well above the two prior Sundays.

Projection of the unobserved Sunday 13 September, using all three measured Sunday-to-week-mean ratios:

    Sun 23 Aug : 70 / (563/7 = 80.43) = 0.870 ;  38 / (302/7 = 43.14) = 0.881
    Sun 30 Aug : 59 / (516/7 = 73.71) = 0.800 ;  39 / (270/7 = 38.57) = 1.011
    Sun  6 Sep : 82 / (586/7 = 83.71) = 0.980 ;  51 / (276/7 = 39.43) = 1.293
    mean Sunday factor : cases (0.870+0.800+0.980)/3 = 0.8833 ; deaths (0.881+1.011+1.293)/3 = 1.0617

    cases  : S = 0.8833 × (514 + S)/7  ⇒ 7S = 454.02 + 0.8833S ⇒ 6.1167S = 454.02 ⇒ S = 74.2
             ⇒ week 37 ≈ 514 + 74 = 588
    deaths : S = 1.0617 × (249 + S)/7  ⇒ 7S = 264.36 + 1.0617S ⇒ 5.9383S = 264.36 ⇒ S = 44.5
             ⇒ week 37 ≈ 249 + 45 = 294

Central values carried forward: **≈ 588 cases, ≈ 294 deaths** (ranges ≈ 575–600 and ≈ 285–310).

Daily rates and ratios:

    w/e  6 Sep : 586 / 7 = 83.71 cases/day ; 276 / 7 = 39.43 deaths/day
    w/e 13 Sep : 514 / 6 = 85.67 cases/day ; 249 / 6 = 41.50 deaths/day
    week-on-week (projected/realised) : 588 / 586 = 1.0034 (cases) ; 294 / 276 = 1.0652 (deaths)
    like-for-like six-day windows     : 514 / 504 = 1.0198 (cases) ; 249 / 225 = 1.1067 (deaths)
        (31 Aug–5 Sep: 6 604 − 6 100 = 504 cases ; 3 175 − 2 950 = 225 deaths)

**Cases have flattened (+0.3% to +2.0% week-on-week) while deaths have turned up sharply (+6.5% to +10.7%)** — the
mirror image of last round. WHO 17 points the other way on both:

    WHO 17, 21 days 17 Aug – 6 Sep : 1 665 confirmed cases vs 1 759 in the preceding 21 days = −5.3%
                                     confirmed deaths −9.9% over the same comparison
    weekly equivalents : 0.947^(1/3) = 0.9820 (cases) ; 0.901^(1/3) = 0.9659 (deaths)

and WHO attaches the standing right-truncation warning to both (§3.5). The INSP and WHO readings again bracket the
growth rate and are carried as such in §4.1 (uniform occurrence weights) and §5 (implied counts).

### 3.2 Measured retrospective (backfill) magnitudes — zero inside the cohort week, **and now zero over the whole preceding six weeks on WHO's independent aggregation**

Cases, day by day (stated new vs cumulative difference):

    7 Sep   6757 − 6686 = 71 ; stated 71  ⇒ 0
    8 Sep   6843 − 6757 = 86 ; stated 86  ⇒ 0
    9 Sep   6942 − 6843 = 99 ; stated 99  ⇒ 0
    10 Sep  7022 − 6942 = 80 ; stated 80  ⇒ 0
    11 Sep  7113 − 7022 = 91 ; stated 91  ⇒ 0
    12 Sep  7200 − 7113 = 87 ; stated 87  ⇒ 0
    ------------------------------------------------------
    Σ stated 514 = Σ cumulative 514 ; net retrospective 0 (0.00%)

Deaths, day by day (stated = community post-mortem + treatment-centre):

    7 Sep   3267 − 3226 = 41 ; stated 41 (31 + 10) ⇒ 0
    8 Sep   3310 − 3267 = 43 ; stated 43 (19 + 24) ⇒ 0
    9 Sep   3349 − 3310 = 39 ; stated 39 (29 + 10) ⇒ 0
    10 Sep  3398 − 3349 = 49 ; stated 49 (31 + 18) ⇒ 0
    11 Sep  3437 − 3398 = 39 ; stated 39 (32 +  7) ⇒ 0
    12 Sep  3475 − 3437 = 38 ; stated 38 (28 + 10) ⇒ 0
    ------------------------------------------------------
    Σ stated 249 = Σ cumulative 249 ; net retrospective 0 (0.00%)

Provincial corroboration (independent of the national line): **Ituri** 5 365 → 5 615 cases = +250 = stated
41+55+47+30+33+44 ✓ and 2 426 → 2 559 deaths = **+133**; **North Kivu** 1 039 → 1 269 cases = +230 = stated
27+27+46+43+50+37 ✓ and 681 → 786 deaths = +105 = stated 16+12+16+21+28+12 ✓. (Ituri's 6 September cumulatives are
recovered as 5 406 − 41 = 5 365 and 2 450 − 24 = 2 426; North Kivu's as 1 066 − 27 = 1 039 and 697 − 16 = 681.)
North Kivu now supplies **105 / 249 = 42.2%** of the national deaths against Ituri's **133 / 249 = 53.4%**, at a
provincial CFR of 786/1 269 = **61.9%** against Ituri's 2 559/5 615 = 45.6%.

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → w/e 2 Aug **−4** → w/e 9 Aug **0**
→ w/e 16 Aug **+1** → w/e 23 Aug **+2** → w/e 30 Aug **0** → w/e 6 Sep **0** → w/e 13 Sep **0**. **Eight consecutive
weeks with no case-side dump.** Death side: **+15** (week 32) → **+3** (w33) → **0** (w34, w35, w36, w37). A grep of
`spread_summary.json` and `context_summary.json` for "harmonis|retrospectiv|reconciliation|data correction" returns
no cohort-week event; the newest such items remain the 19 August Tshopo harmonisation (14 → 15) and the 22 August
Haut-Uélé reconciliation case. `outdated_INSP_reports.csv` shows no report of the cohort week superseded.

**The new and decisive corroboration: WHO report 17 reproduces INSP's past increments exactly.**

    WHO 17, most recent 21 days   (17 Aug – 6 Sep) : 1 665   INSP weeks 34+35+36 : 563 + 516 + 586 = 1 665 ✓
    WHO 17, preceding 21 days     (27 Jul – 16 Aug): 1 759   INSP weeks 31+32+33 : 540 + 579 + 640 = 1 759 ✓
    WHO 17 cumulative at 6 Sep    : 6 686 cases / 3 226 deaths = INSP N°115 exactly ✓
    WHO 17 states it is 586 cases and 276 deaths above report 16 (data as of 30 Aug) ⇒ report 16 carried
        6 100 / 2 950 = INSP N°108 exactly ✓

So an independent, more authoritative aggregation made **nine days after** the 27 July – 16 August block closed
reproduces the contemporaneous INSP weekly increments **to the case, on six consecutive weeks**. On matching dates
WHO and INSP do not disagree, so no source arbitration is needed this round. **The report-date series is not being
retrospectively revised at all**, which is why the case CDF's far tail is left at F(34) = 0.970 and why the `+3`/`+4`
case bars stay small.

*Caveat, and it is the central structural point of this whole exercise:* what WHO's identity proves is that the
**notification-date** series is stable. It says nothing about the **occurrence-date** cohort. INSP files each
confirmation on the day it arrives and never revises; the cases that occurred (had onset) in 7–13 September and have
not yet been confirmed will simply appear in *later* weeks' notification counts. That is precisely the recoverable
delay estimated here, and it is why `unreported_this_week` is large while measured retrospective revision is zero.

**The death *attribution* backlog remains completely stalled.** Ituri treatment-centre deaths *"to be allocated"* by
health zone (`context_summary.json` line 4337):

    22 Aug 233 → 25 Aug 280 → 29 Aug 314 → 31 Aug 339 → 3 Sep 354 → 4 Sep 361 → 5 Sep 366
         → 7 Sep 387 → 8 Sep 408

The chain is again an exact identity against Ituri's own intra-CTE deaths of the day:

    366 (5 Sep) + 12 (6 Sep) = 378 ; 378 + 9 (7 Sep) = 387 ✓ ; 387 + 21 (8 Sep) = 408 ✓

⇒ **not one of the 366 previously unallocated deaths was cleared, and 100% of the new Ituri intra-CTE deaths joined
the block.** WHO corroborates the stock independently (*"250 cumulative deaths that had not yet been assigned to a
health zone as of 23 August 2026"*, consistent with INSP's 233 on 22 August). These deaths **are already in the
national cumulative** — what is pending is their *health-zone attribution* — so they do not inflate horizon-0
truncation of the national death count; they are direct in-repo evidence that the **attribution** leg for deaths has
stopped resolving, which is why the death CDF keeps a heavier far tail than the case CDF.

### 3.3 Confounders: laboratory capacity and swab coverage clearly better; alert verification clearly worse

*Laboratory throughput and positivity — four enumerated national days* (`npi_summary.json` line 3066):

| day | Ituri | North Kivu | Haut-Uélé | Bas-Uélé | Tshopo | S. Kivu | Sud Ubangi | national |
|---|---|---|---|---|---|---|---|---|
| 7 Sep | 279 / 41 (14.7%) | 174 / 27 (15.5%) | 19 / 3 (15.8%) | 3 / 0 | 6 / 0 | — | — | **481 / 71 = 14.76%** |
| 8 Sep | 338 / 55 (16.3%) | 137 / 27 (19.7%) | 3 / 2 (66.7%) | 2 / 0 | 27 / 2 (7.4%) | — | — | **507 / 86 = 16.96%** |
| 9 Sep | 312 / 47 (15.1%) | 139 / 46 (33.1%) | 21 / 6 (28.6%) | 11 / 0 | 5 / 0 | 8 / 0 | — | **496 / 99 = 19.96%** |
| 10 Sep | 294 / 30 (10.2%) | 136 / 43 (31.6%) | **236 / 6 (2.5%)** | 3 / 0 | 3 / 0 | — | 1 / 1 | **673 / 80 = 11.89%** |

    Σ samples  = 481 + 507 + 496 + 673 = 2 157   ⇒ mean volume 539.25 / day
    Σ positives=  71 +  86 +  99 +  80 =   336
    week-37 positivity (4 days) = 336 / 2 157 = 15.578%  →  15.58%

    comparator : week 36 — six enumerated days, 2 891 samples / 503 positives, 481.8 / day, 17.40%
    ⇒ volume +11.9% ; positivity −1.82 points

**The 10 September Haut-Uélé line is a measured laboratory-backlog dump.** Haut-Uélé's daily volume in the previous
ten enumerated days ran 3–37 samples (week 36: 18, 26, 21, 37, 37, 8 — mean 24.5; week 37: 19, 3, 21). On
10 September it ran **236**:

    excess ≈ 236 − 20 (typical) = 216 samples ≈ 216 / 20 = 10.8 normal Haut-Uélé days, cleared in ONE day
    yield  : 6 positives at 2.5% positivity, against ~3 expected from a normal 20-sample day
             ⇒ ≈ 3–5 late confirmations = 0.6–1.0% of the week's 514 national confirmations

Excluding that dump the week's arithmetic is flat rather than expanding: 2 157 − 216 = 1 941 over four days =
**485.3 samples/day** (vs 481.8) at **336 / 1 941 = 17.31%** positivity (vs 17.40%). So the headline "+11.9% volume,
positivity down 1.8 points" is almost entirely one province discharging accumulated samples — which is itself the
cleanest in-repo measurement of how a provincial laboratory backlog clears (**~11 days of samples in a single batch**,
low-yield) and is why the `+1`/`+2` bars are kept large and the `+3`/`+4` bars small.

**The laboratory-to-report step adds no delay.** The day's positives equal the day's national confirmations on all
four enumerated days (71, 86, 99, 80 against 71, 86, 99, 80). WHO 17 adds that diagnostic capacity *"continued to
expand through decentralized testing, with a network of **19 operational laboratories and testing units** and
additional laboratories being established in the Rwampara, Fataki, Bambu-Mine, Boga and Mambasa health zones of
Ituri, while in Haut-Uele a diagnostic platform had been installed at Isiro and seven RadiOne platforms had been
acquired … RadiOne platforms providing results in less than one hour"*; four refrigerators reached the Isiro and
Wamba laboratories on 7 September. **The delay sits upstream of the laboratory, in specimen collection and
transport** — exactly where the Fataki/Mandima swab failures of §3.3 below sit.

*Alert verification collapsed, reversing last round's recovery* (`npi_summary.json` line 713, `context_summary.json`
line 26869):

| day | alerts | verified | % | validated | transferred |
|---|---|---|---|---|---|
| 7 Sep | 1 508 | 1 240 | 82.2 | 329 (100% investigated) | 154 |
| 8 Sep | 2 140 | 1 389 | **64.9** | 408 (100%) | 229 |
| 9 Sep | 1 941 | 1 666 | 85.8 | 386 (100%) | 205 |
| 10 Sep | 2 254 | 1 846 | 81.9 | 429 (100%) | 192 |
| 11 Sep | 1 923 | 1 658 | 86.2 | 372 (100%) | 204 |
| 12 Sep | 1 978 | 1 801 | 91.1 | 445 (100%) | 197 |

    Σ alerts 11 744 ; Σ verified 9 600 ⇒ mean verification = 9 600 / 11 744 = 81.74%
        (week 36: 90.14% ; week 35: 86.53% ; week 34: 87.57%)       ⇒ −8.40 points
    unverified stock = 11 744 − 9 600 = 2 144   (week 36: 12 324 − 11 109 = 1 215)   ⇒ +76.5%
    Σ validated 2 369 ⇒ mean validated-suspect inflow = 394.83 / day (week 36: 377.50) ⇒ +4.6%
    Σ transferred 1 181 ⇒ 196.83 / day (week 36: 203.33)                               ⇒ −3.2%
    investigation of validated suspects = 100.0% on all six days (third consecutive week)

The repo says so in terms: on 8 September *"2 140 alerts … of which only 1 389 (64.9%) were verified, so **more than
a third of the day's alerts went unverified**, far below the 82–99% verification levels recorded on the preceding
days"* (line 26869).

**Sizing that backlog against the week's incidence** — this is what pins the `+1` bar:

    pending verification over the week            = 2 144 alerts
    validated-suspect rate among alerts           = 2 369 / 11 744 = 20.17%
    ⇒ suspects implicitly pending                 ≈ 2 144 × 0.2017 = 432   ≈ 432 / 394.83 = 1.10 days of inflow
    positivity among tested suspects              ≈ 15.6% (§ above)
    ⇒ confirmations implicitly pending            ≈ 432 × 0.156 = 67   = 67 / 514 = 13.1% of the week's confirmations

i.e. of the order of **one-eighth of a week's confirmations is sitting in an unverified-alert queue at the anchor**,
and it is a queue that historically drains in days: the 1 September contacts-to-follow hole refilled **99% within
3 days** and the 22 August one in 1–5 days (prior rounds). That is the empirical basis for a large `+1` bar
(0.312 for cases) rather than a long `+3`/`+4` drag.

**WHO's independent week-36 alert aggregate reconciles with INSP's dailies too**: *"WHO reports 13 730 alerts during
31 August – 6 September 2026, an average of 1 961 alerts per day, of which 12 268 (89.4%) were verified"*
(line 26869). INSP's own six days of week 36 gave 12 324 alerts and 11 109 verified, so WHO's Sunday 6 September
implies 13 730 − 12 324 = **1 406 alerts** and 12 268 − 11 109 = **1 159 verified (82.4%)** — a plausible low Sunday
(Sun 30 Aug was 1 628). **The alert denominator is not being retrospectively inflated either.**

*Contact follow-up above threshold on five of six days, and the contact base is growing* (`npi_summary.json`
line 1610, with denominators):

| day | rate | followed / to follow |
|---|---|---|
| 7 Sep | 88.3% | 21 359 / 24 719 |
| 8 Sep | 86.5% | 21 723 / 25 108 |
| 9 Sep | 84.4% | 19 945 / 23 630 |
| 10 Sep | 87.6% | 25 117 / 28 672 |
| 11 Sep | 87.5% | 23 416 / 26 763 |
| 12 Sep | **91.3%** | 24 476 / 26 816 |

    mean = (88.3+86.5+84.4+87.6+87.5+91.3)/6 = 525.6 / 6 = 87.60%   (week 36: 87.27% ; week 35: 84.03%)
    contacts-to-follow base 23 880 (5 Sep) → 26 816 (12 Sep) = +12.3%, with NO collapse this week
        (week 36 contained a −26.5% one-day hole on 1 September)
    91.3% on 12 September is the highest daily rate in the series; still below INSP's 95% target

*Post-mortem ascertainment improved markedly in Ituri, and North Kivu still swabs nearly everything*
(`npi_summary.json` lines 2368 and 12466):

| day | Ituri death alerts | safe burials | swabbed | North Kivu |
|---|---|---|---|---|
| 7 Sep | 92 | 79 (85.9%) | 67 | 51 alerts (22 carried over), 50 burials, **51/51 swabbed (100%)** |
| 8 Sep | 75 | 62 (82.7%) | 51 (82.3%) | — |
| 9 Sep | 96 (incl. 7 carried over) | 77 (80.2%) | 65 | 40 alerts (21 carried over), **40/40 (100%)** |
| 10 Sep | 95 (incl. 13 carried over) | 71 (74.7%) | 54 | 54 alerts (19 carried over) |
| 11 Sep | 82 | 66 (80.5%) | 56 | 48 alerts (24 carried over), 47 burials, **44 swabbed (4 failures, Kalunguta/Vuhovi)** |
| 12 Sep | 92 | 74 (80.4%) | 63 (9 failures, Fataki/Mandima) | 61 alerts (21 carried over), 56 burials, **59 swabbed (2 failures)** |

    Ituri swab coverage = Σ 356 / Σ 532 = 66.92%   (week 36: 338 / 577 = 58.58%)   ⇒ +8.34 points
    Ituri safe-burial coverage = 429 / 532 = 80.64%
    North Kivu swab coverage (four enumerated days) = (51+40+44+59) / (51+40+48+61) = 194 / 200 = 97.0%
    North Kivu carries 19–24 files over from the previous day EVERY day ⇒ a standing ~1-day death→swab lag there

    death-weighted national post-mortem coverage
        = 0.534 × 0.6692 (Ituri) + 0.422 × 0.970 (North Kivu) + 0.044 × 0.60 (others)
        = 0.3574 + 0.4093 + 0.0264 = 0.7931          (week 36: 0.751)   ⇒ +4.2 points

Bodies were still lost at **Fataki and Mandima for lack of inputs and of teams** on 7, 10 and 12 September (14 on
10 September, 9 on 12 September), and resistance to safe and dignified burials was reported at Bunia, Nizi, Nia-Nia
and Aru (8–9 Sep), Nyankunde, Nia-Nia, Mambasa and Rwampara (10 Sep) and Bambu, Komanda, Nizi, Mambasa and Rwampara
(12 Sep); two of five planned Haut-Uélé burials were blocked by resistance at Isiro on 8 September.

*Ring opening deteriorated in Ituri while improving in North Kivu* (`npi_summary.json` lines 7700, 11953;
`context_summary.json` line 2139):

    Ituri : 25/70 (35.7%) 7 Sep ; 15/59 (25.4%) 8 Sep ; 24/77 (31.2%) 9 Sep ;
            25/83 (30.1%) 10 Sep ; 26/71 (36.6%) 11 Sep ; 28/66 (42.4%) 12 Sep
    aggregate = 143 / 426 = 33.57%   (week 36 aggregate 103 / 258 = 39.92%)   ⇒ −6.4 points
    and the DENOMINATOR grew 258 → 426 (+65%) : more cases needing rings, capacity not following
    North Kivu : 47/54 (87%) on one day, 31/49 (63%) 11 Sep, 31/48 (64%) 12 Sep  (week 36: 33–50%)
    IPC input stockouts at Mandima (11 Sep) and Mandima + Nizi (12 Sep); lack of safe-burial inputs (12 Sep)

*Bed pressure is now a North Kivu emergency* (`npi_summary.json` line 5130): on 11 September **855** patients were in
isolation nationally with **North Kivu oversaturated at 139.0% (317 patients), 49% of them cared for outside Ebola
treatment centres**; on 12 September **923** patients with North Kivu at **150.0% (342 patients), again 49% outside
treatment centres and no bed available in the Butembo and Katwa treatment and transit centres**. Ituri ran
442/1 007 (43.9%) and 476/1 015 (46.9%). Week 36's comparable range was 102.7–118.6%.

*Other reporting gaps in the cohort week*: no alert data from **South Kivu or Sud Ubangi on 10 September**, none from
Sud Ubangi on 11 September, six of seven provinces on 12 September; South Kivu's point-of-entry constraints repeated
on 10, 11 and 12 September with provincial reporting completeness around 55%; in Ituri, points of entry narrowed to
five points of control on 10 September and to **the single Nzebi point of control on 12 September**, the Avakubi
crossing remaining out of service for insecurity; Tshopo carried 11 contacts refusing follow-up at Matete and
*"Ebola business"* rumours, with a refusal of specimen collection at Kumbakisaka lifted only through negotiation.

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation, from the CSV for 7–10 September and from `npi_summary.json` line 5130 for 11–12
September (the CSV cells are blank there, §2e):

| day | national | provincial split where published |
|---|---|---|
| 7 Sep | **813** (CSV) | — |
| 8 Sep | **833** (CSV) | — |
| 9 Sep | **823** (CSV) | — |
| 10 Sep | **837** (CSV = GitHub `latest_value`) | — |
| 11 Sep | **855** (narrative) | Ituri 442, NK 317, HU 65, Tshopo 9 ⇒ 833; residual 22 |
| 12 Sep | **923** (narrative) | Ituri 476, NK 342, HU 69 ⇒ 887; residual 36 |

Suspect-only stock, using the suspect shares measured in mid-August — Ituri **0.60**, North Kivu **0.82**,
Haut-Uélé **0.32**, Tshopo 0.60, residual (mostly South Kivu) ≈ **0.90**:

    11 Sep : 442×.60=265.2 + 317×.82=259.9 + 65×.32=20.8 + 9×.60=5.4 + 22×.90=19.8 = 571.1 ⇒ share 571.1/855 = 0.6679
    12 Sep : 476×.60=285.6 + 342×.82=280.4 + 69×.32=22.1 +           36×.80=28.8  = 616.9 ⇒ share 616.9/923 = 0.6684
    mean measured suspect share = 0.6682 ; applied to the four days without a published split:
        7 Sep 813×0.6682 = 543.2 ; 8 Sep 833×0.6682 = 556.6 ; 9 Sep 823×0.6682 = 549.9 ; 10 Sep 837×0.6682 = 559.3

    mean stock over the six cohort days = (543.2+556.6+549.9+559.3+571.1+616.9)/6 = 3 397.0 / 6 = 566.2
    mean daily inflow (validated suspects, §3.3)                                  = 394.83

    mean residence = 566.2 / 394.83 = 1.4341 d
    ⇒ take **1.44 d**       (prior rounds 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → **1.44**)

**The lab/isolation leg lengthened by 0.05 d**: the inflow rose 4.6% (377.5 → 394.8) but the stock rose 7.2%
(528.4 → 566.2), because North Kivu's isolation stock is jammed (139–150% occupancy, half its patients outside
treatment centres). Honest range **1.41–1.47 d**.

### 3.5 Right-truncation flags, explicit

- **WHO report 17 (data as of 6 September) restates the right-truncation warning for the current period**: the
  modest national decline over 17 August – 6 September against the preceding 21 days — *"cases down 5.3% and deaths
  down 9.9% — masks divergent provincial trajectories and should be interpreted cautiously given **reporting delays
  and retrospective data reconciliation**, and … provincial trends should not be interpreted as uniform across their
  constituent health zones"* (`context_summary.json` line 4337). That is WHO stating, on this outbreak, that reported
  declines are delay-contaminated — exactly the quantity being estimated here.
- **WHO 17 also documents churn in both directions**: 52 of 61 health zones (85.2%) reported at least one confirmed
  case during 17 Aug – 6 Sep, while **nine reported none** — Adja, Kambala and Mahagi (Ituri), Goma (North Kivu),
  Lubunga, Tshopo and Wanie-Rukula (Tshopo), Miti-Murhesa (South Kivu) and **Buta (Bas-Uélé)**, the zone whose
  unquantified excess-mortality investigation was flagged last round. Twenty-one-day transmission redistributed away
  from Ituri (1 356 → 1 108) towards North Kivu (293 → 432) and Haut-Uélé (100 → 114).
- **A seventh province entered the outbreak inside the cohort week.** N°119 (10 Sep) *"records the arrival of the
  outbreak in a seventh province, Sud Ubangi, through Bulu health zone"* — a single case, one sample, positive. WHO's
  standing judgement (14 June, unretracted) is that case identification in newly reporting health zones *"may reflect
  previously undetected transmission rather than recent introduction … transmission had likely been occurring in some
  of these areas for several weeks before the first cases were confirmed"*. Sud Ubangi reported no alert data at all
  on 10 and 11 September.
- INSP's standing footnote — *"the fluctuations of an epidemic curve showing sustained transmission … must be
  interpreted with caution because of **notification delays and the progressive consolidation of the data**"* — with
  the companion statements that *"the most recent period of the curve is explicitly flagged as potentially
  incomplete"* and the symptom-onset curve is *"again being shaded as potentially incomplete"* (line 4337).
- **INSP's own call for verification of the reporting period** stands unretracted from 31 August: faced with a
  +50.2% alert jump it *"states that this evolution requires a verification of the completeness and of the temporal
  scope of the reporting"*, Africa CDC *"describing the 50.2% spike in alerts as requiring urgent data-quality
  verification of reporting completeness and reporting-period scope"* (line 26869). No newer statement of this kind
  appears in the cohort week, but the 8 September verification collapse (64.9%) is the same phenomenon measured.
- **Onset-date completeness of the curve, unchanged and still the newest reading:** **2 567 / 3 360 = 76.4%** at
  27 July (line 13652) and **3 066 / 3 874 = 79.1%** at 3 August (line 4337). Roughly **one confirmed case in five
  still never acquires an onset date**. The mortality pyramid stood at **864 of the confirmed deaths (58.1% of the
  1 487 at 27 July)** — the structural reason death *attribution* drags behind death *confirmation*.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the six observed cohort days = 249 / 514 = 0.4844
    incremental CFR on full weeks : 57.3% (w/e 16 Aug) → 53.6% → 52.3% → 47.1% (w/e 6 Sep) → ≈50.0% (w/e 13 Sep)
    cumulative CFR : 48.08% (5 Sep) → 48.25% (3 226/6 686, 6 Sep) → 48.26% (3 475/7 200, 12 Sep) — flat, after
                     last round's first-ever fall

Community-death share of confirmed deaths, national, 7–12 September (§2c):

    community : 31 + 19 + 29 + 31 + 32 + 28 = 170
    total     : 41 + 43 + 39 + 49 + 39 + 38 = 249
    share     : 170 / 249 = 0.6827  ⇒ take **0.683**   (prior rounds 0.68 → 0.62 → 0.59 → 0.63 → 0.76)

The share fell 7.7 points, and — the mirror image of last round — **not because post-mortem ascertainment fell**
(it rose, §3.3) but because intra-CTE deaths jumped:

    community deaths / day (six-day windows) : week 36  171/6 = 28.5  →  week 37  170/6 = 28.3   (−0.6%)
    intra-CTE deaths / day                   : week 36   54/6 =  9.0  →  week 37   79/6 = 13.2   (+46.3%)
    recoveries / day                         : week 36 165/6 = 27.5   →  week 37 (4 observed days,
                                               1 671 − 1 563 = 108) 27.0   (−1.8%)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds):

    post-mortem-confirmed (community deaths)         : 170 / 514 = 0.3307   (prior round 0.3393)
    confirmed alive, then died in a treatment centre :  79 / 514 = 0.1537   (prior round 0.1071)
    confirmed alive and surviving                    : 265 / 514 = 0.5156   (prior round 0.5536)
                                                       (0.3307 + 0.1537 + 0.5156 = 1.0000 ✓)

Weight moved back out of the "survived" group into the "died in care" group — the reverse of last round, and it
*lengthens* the average case pathway slightly because in-facility deaths are late presenters.

Legs, all traceable in-repo:

- **onset → death: median 8 days** — WHO, still the newest such figure in the repo (`context_summary.json`
  line 22234): *"a median interval of eight days from symptom onset to death."*
- **death → swab ≈ 1.13 d**, a *death-weighted provincial blend* (Ituri 133 deaths = 53.4%, North Kivu 105 = 42.2%,
  others 11 = 4.4%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d, so
  slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.6692 : 1.4 − 1.3746×(0.6692 − 0.549) = 1.4 − 0.1652 = 1.235 d
      North Kivu , coverage 0.970  : 1.4 − 1.3746×(0.970 − 0.549)  = 1.4 − 0.5787 = 0.821 → floored at 0.90 d
                                     (outside the calibration range; a same-day-plus-transport floor, and the
                                      pillar's standing 19–24 carried-over files justify the floor rather than 0.82)
      others     , coverage ≈0.60  : 1.4 − 1.3746×0.051 = 1.330 d
      blend : 0.534×1.235 + 0.422×0.90 + 0.044×1.330 = 0.6595 + 0.3798 + 0.0585 = 1.098 d
      ⇒ take **1.13 d** (nudged up for the North Kivu extrapolation)   [prior round 1.20 d]

- **swab → national report = 1.44 d** (§3.4).
- **contact-derived detection share ≈ 0.24**, held unchanged. For: contact follow-up mean 87.60% (vs 87.27%) with a
  series-high 91.3% on 12 September, the contacts-to-follow base up 12.3% with no collapse, 100% investigation of
  validated suspects for a third week, validated inflow +4.6%, North Kivu ring opening up to 63–87% from 33–50%.
  Against: alert verification down 8.4 points to 81.74% with a 64.9% day, **Ituri ring opening down to 33.6%** on a
  denominator 65% larger, IPC stockouts at Mandima and Nizi, and Africa CDC's standing cumulative linkage estimate of
  15–20% with *"transmission largely occurring outside known contact chains."*

Weighted mean occurrence(onset) → national-report for **cases** (the contact-derived and late-presenter legs each
embed the lab leg, so both are lengthened by the +0.05 d of §3.4: 4.12 → 4.17 and 8.495 → 8.545):

    0.3307 × 10.57 d  (community death: 8.0 onset→death + 1.13 to swab + 1.44 lab)     = 3.4955
  + 0.1537 ×  8.17 d  (late admission ≈ 6.73 d after onset, + 1.44 lab)                = 1.2557
  + 0.5156 ×  7.50 d  (0.24 × 4.17 contact-derived + 0.76 × 8.545 late presenter)      = 3.8644
  = **8.62 days**       (prior round 8.59 d)

Decomposition of the +0.03 d: longer lab leg (+0.05 d at weight ≈1 ⇒ +0.050); mix shift of 0.047 of weight from the
7.50-day surviving pathway to the 8.17-day in-facility-death pathway (+0.047 × 0.67 ⇒ +0.031); shorter death→swab leg
(−0.07 × 0.331 ⇒ −0.023); slightly lighter post-mortem weight (−0.0086 at ≈2.0 d above the mean ⇒ −0.017). Net
≈ +0.041, and 8.59 + 0.04 = 8.63 ≈ 8.62 ✓.

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~68% of them, and near-simultaneous
for the treatment-centre fraction:

    core mean = 0.683 × (1.13 swab + 1.44 lab + 1.0 provincial aggregation) + 0.317 × 1.72
              = 0.683 × 3.57 + 0.317 × 1.72 = 2.4383 + 0.5452 = **2.98 d**   (prior round 3.14 d)

That 2.98 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used in
the last two rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.18 d** (prior round
4.34 d). The shortening is real — death-weighted swab coverage rose 0.751 → 0.793, Ituri's swab coverage rose 8.3
points, North Kivu swabs ~97%, and a larger share of deaths now occur inside treatment centres where they are known
at once. But the far tail stays heavy because a large minority of deaths still reach the national count days-to-weeks
late: **not one of the 366 unallocated Ituri treatment-centre deaths was cleared** while 42 more were added in three
days; bodies were left unswabbed at Fataki and Mandima for want of inputs on three cohort days; two Haut-Uélé burials
were blocked by resistance at Isiro; the mortality pyramid stands at 58.1% against 79.1% for the onset curve; and the
historical record contains 174 retrospective deaths in w/e 26 Jul, +15 late on 8 August, nine North Kivu deaths
*"attached retrospectively"* and 45 previously un-notified community deaths surfacing in a single Mongbwalu-area
record review.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 / 0.4 — in force, as last round.** The anchor (Sat 12 Sep) falls one day
short of the cohort week-end (Sun 13 Sep), so "this week's report" is ambiguous:

- **A — anchor-limited, weight 0.6** (what the repo actually holds): cut-offs **12, 19, 26 Sep, 3 Oct, 10 Oct**.
  Sunday 13 September has had *no* reporting opportunity at all, so `F(−1) = 0` for it.
- **B — week-end convention, weight 0.4** (the week's report deemed to close on Sunday 13 September, which INSP will
  publish on 14 September as N°122): cut-offs **13, 20, 27 Sep, 4 Oct, 11 Oct**.

Days available (occurrence day → days to each cut-off):

| occurrence day | A: h=0 | A:+1 | A:+2 | A:+3 | A:+4 | | B: h=0 | B:+1 | B:+2 | B:+3 | B:+4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 7 Sep | 5 | 12 | 19 | 26 | 33 | | 6 | 13 | 20 | 27 | 34 |
| Tue 8 Sep | 4 | 11 | 18 | 25 | 32 | | 5 | 12 | 19 | 26 | 33 |
| Wed 9 Sep | 3 | 10 | 17 | 24 | 31 | | 4 | 11 | 18 | 25 | 32 |
| Thu 10 Sep | 2 | 9 | 16 | 23 | 30 | | 3 | 10 | 17 | 24 | 31 |
| Fri 11 Sep | 1 | 8 | 15 | 22 | 29 | | 2 | 9 | 16 | 23 | 30 |
| Sat 12 Sep | 0 | 7 | 14 | 21 | 28 | | 1 | 8 | 15 | 22 | 29 |
| Sun 13 Sep | −1 | 6 | 13 | 20 | 27 | | 0 | 7 | 14 | 21 | 28 |

The `horizon_week_ending` recorded in the CSV is always `current_week_ending + 7k` (20, 27 Sep, 4, 11 Oct), i.e. the
convention-B calendar; convention A shifts the *evaluation* cut-off one day earlier within each of those weeks.

**Within-week occurrence weights — uniform again.** The growth signals point in opposite directions once more: the
INSP week-on-week case ratio is **1.0034** (like-for-like six-day, 1.0198) while WHO 17's 21-day comparison gives
**−5.3%**, i.e. a weekly 0.9820. Uniform weights are the neutral compromise and import no growth assumption:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

With uniform weights the weighted sum is just the arithmetic mean of the seven `F` values.

**`π`.** `π_cases = 0.74` (**held**) and `π_deaths = 0.86` (**up one point** from 0.85).

`π_cases` is held because the evidence is genuinely two-sided and roughly balanced:

- For: WHO 17's diagnostic network at **19 operational laboratories and testing units** with five more being built in
  Ituri and seven RadiOne platforms acquired for Haut-Uélé, results in under an hour; laboratory volume up 11.9%
  (485/day even net of the Haut-Uélé dump) with the day's positives equalling the day's confirmations on all four
  enumerated days; contact follow-up mean 87.60% with a series-high 91.3% and a contact base up 12.3% with no
  collapse; 100% investigation of validated suspects for a third week; validated inflow +4.6%; North Kivu ring
  opening up from 33–50% to 63–87%; **zero retrospective additions on both metrics on all six days (eighth
  consecutive week on cases)** and no cohort-week report superseded; and — new and strong — **WHO 17 reproducing
  INSP's six preceding weekly increments exactly**, which removes the "silent backlog accruing behind the aggregate"
  worry that has sat in every prior round's uncertainty list.
- Against: **alert verification down 8.4 points to 81.74% with a 64.9% day and a 76% larger unverified stock** (a
  queue of ≈67 implied confirmations, §3.3); **a seventh province (Sud Ubangi) confirmed on 10 September**, on
  WHO's own reading a marker of previously undetected transmission; **the Haut-Uélé 236-sample day**, which is proof
  that samples had been accumulating for ~11 days in at least one province; **Ituri ring opening down to 33.6% on a
  denominator 65% larger**, with IPC stockouts at Mandima and Nizi and bodies unswabbed at Fataki and Mandima;
  **North Kivu at 139–150% occupancy with 49% of patients outside treatment centres** and no beds at Butembo/Katwa;
  provinces silent on individual days (South Kivu and Sud Ubangi 10 Sep, Sud Ubangi 11 Sep); Ituri's points of entry
  narrowed to a single functioning point of control on 12 September; **nine health zones with no confirmed case in
  21 days including Buta and Mahagi**; and onset-date completeness still 79.1%.

`π_deaths` is raised one point on a single decisive piece of arithmetic — the **death-weighted post-mortem swab
coverage**, which rose on both legs:

    Ituri 133 deaths (53.4%) at 66.9% coverage ; North Kivu 105 (42.2%) at ≈97.0% ; others 11 (4.4%) at ≈60%
    death-weighted national coverage = 0.534×0.669 + 0.422×0.970 + 0.044×0.60 = 0.357 + 0.409 + 0.026 = 0.793
    (week 36: 0.751 ; week 35: ≈0.66)

reinforced by the shift of deaths into treatment centres (+46% intra-CTE/day), which are ascertained at once.

Implied true CFR = 48.26% × 0.74 / 0.86 = **41.5%** (prior rounds 40.8%, 41.5%, 42.0%, 41.9%). The series has been
flat for three rounds. INSP's own reading — high lethality *"compatible with late detection of cases and
under-notification of less severe forms"* — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.62 d, `π = 0.74`** (the prior round's CDF time-scaled by 8.62/8.59 = 1.00163, which
preserves its shape; the far tail is left at F(34) = 0.970, justified by WHO 17's exact reproduction of six prior
weeks, §3.2):
F(0)=.012 F(1)=.033 F(2)=.070 F(3)=.127 F(4)=.185 F(5)=.244 F(6)=.312 F(7)=.385 F(8)=.459 F(9)=.525 F(10)=.585
F(11)=.636 F(12)=.680 F(13)=.718 F(14)=.751 F(15)=.780 F(16)=.805 F(17)=.827 F(18)=.846 F(19)=.862 F(20)=.877
F(21)=.890 F(22)=.902 F(23)=.912 F(24)=.920 F(25)=.928 F(26)=.935 F(27)=.942 F(28)=.947 F(29)=.952 F(30)=.957
F(31)=.961 F(32)=.964 F(33)=.967 F(34)=.970.
(Median: 8 + (.500 − .459)/(.525 − .459) = 8 + .041/.066 = **8.621 d** ✓; unimodal density, mode at d = 8, peak
increment .074.)

**Death CDF (DRC), median 4.18 d, `π = 0.86`, far tail eased to F(34) = .960** (prior CDF time-scaled by
4.18/4.338 = 0.96358, i.e. *compressed*, with the last four points smoothed to land on .960):
F(0)=.043 F(1)=.140 F(2)=.264 F(3)=.382 F(4)=.488 F(5)=.555 F(6)=.611 F(7)=.657 F(8)=.695 F(9)=.728 F(10)=.755
F(11)=.779 F(12)=.800 F(13)=.818 F(14)=.833 F(15)=.847 F(16)=.860 F(17)=.872 F(18)=.882 F(19)=.891 F(20)=.898
F(21)=.906 F(22)=.912 F(23)=.918 F(24)=.924 F(25)=.930 F(26)=.934 F(27)=.938 F(28)=.942 F(29)=.946 F(30)=.949
F(31)=.952 F(32)=.955 F(33)=.958 F(34)=.960.
(Median: 4 + (.500 − .488)/(.555 − .488) = 4 + .012/.067 = **4.179 d** ✓; mode at d = 2, peak increment .124;
F(34) = .960 against .970 for cases — still the deliberately heavier far tail forced by the stalled health-zone
allocation, but eased from last round's .958 because death-weighted swab coverage rose 4.2 points.)

### 4.2 Worked arithmetic — DRC cases

Convention **A** (cut-offs 12, 19, 26 Sep, 3 Oct, 10 Oct; Sunday 13 Sep contributes F = 0 at h = 0):

    h=0 (d = 5,4,3,2,1,0,−1) : .244+.185+.127+.070+.033+.012+0     = 0.671 ⇒ 0.0958571
    +1  (d = 12…6)           : .680+.636+.585+.525+.459+.385+.312  = 3.582 ⇒ 0.5117143
    +2  (d = 19…13)          : .862+.846+.827+.805+.780+.751+.718  = 5.589 ⇒ 0.7984286
    +3  (d = 26…20)          : .935+.928+.920+.912+.902+.890+.877  = 6.364 ⇒ 0.9091429
    +4  (d = 33…27)          : .967+.964+.961+.957+.952+.947+.942  = 6.690 ⇒ 0.9557143

Convention **B** (cut-offs 13, 20, 27 Sep, 4 Oct, 11 Oct):

    h=0 (d = 6…0)            : .312+.244+.185+.127+.070+.033+.012  = 0.983 ⇒ 0.1404286
    +1  (d = 13…7)           : .718+.680+.636+.585+.525+.459+.385  = 3.988 ⇒ 0.5697143
    +2  (d = 20…14)          : .877+.862+.846+.827+.805+.780+.751  = 5.748 ⇒ 0.8211429
    +3  (d = 27…21)          : .942+.935+.928+.920+.912+.902+.890  = 6.429 ⇒ 0.9184286
    +4  (d = 34…28)          : .970+.967+.964+.961+.957+.952+.947  = 6.718 ⇒ 0.9597143

Blend 0.6 A + 0.4 B:

    h=0 : 0.6×0.0958571 + 0.4×0.1404286 = 0.0575143 + 0.0561714 = 0.1136857
    +1  : 0.6×0.5117143 + 0.4×0.5697143 = 0.3070286 + 0.2278857 = 0.5349143
    +2  : 0.6×0.7984286 + 0.4×0.8211429 = 0.4790571 + 0.3284571 = 0.8075143
    +3  : 0.6×0.9091429 + 0.4×0.9184286 = 0.5454857 + 0.3673714 = 0.9128571
    +4  : 0.6×0.9557143 + 0.4×0.9597143 = 0.5734286 + 0.3838857 = 0.9573143

Multiply by `π = 0.74` to get cumulative completeness of the cohort:

    h=0 : 0.1136857 × .74 = 0.0841274  ⇒ unreported = 1 − 0.0841 = **0.916**
    +1  : 0.5349143 × .74 = 0.3958366
    +2  : 0.8075143 × .74 = 0.5975606
    +3  : 0.9128571 × .74 = 0.6755143
    +4  : 0.9573143 × .74 = 0.7084126

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3958366 − 0.0841274 = 0.3117092 → **0.312**
    +2 : 0.5975606 − 0.3958366 = 0.2017240 → **0.202**
    +3 : 0.6755143 − 0.5975606 = 0.0779537 → **0.078**
    +4 : 0.7084126 − 0.6755143 = 0.0328983 → **0.033**
    Σ late = 0.625 ; residual at +4 = 0.916 − 0.625 = **0.291**
    (model value 1 − 0.7084126 = 0.2916; the CSV carries the coherent chain)

Of the 0.291: `1 − π = 0.260` is the permanent component and ≈**0.031** is still in the pipeline beyond four weeks.

**Convention decomposition of the headline.** On convention B alone the horizon-0 figure would be
1 − 0.74 × 0.1404286 = **0.896**, exactly last round's convention-B figure; on convention A alone it is
1 − 0.74 × 0.0958571 = **0.929**. Both rounds are on the same 0.6/0.4 blend, so the headline 0.916 → 0.916 is a
genuinely like-for-like comparison this time: **case-side reporting completeness of the newest cohort is unchanged
week on week.**

### 4.3 Worked arithmetic — DRC deaths

Convention **A**:

    h=0 (d = 5…0, −1) : .555+.488+.382+.264+.140+.043+0     = 1.872 ⇒ 0.2674286
    +1  (d = 12…6)    : .800+.779+.755+.728+.695+.657+.611  = 5.025 ⇒ 0.7178571
    +2  (d = 19…13)   : .891+.882+.872+.860+.847+.833+.818  = 6.003 ⇒ 0.8575714
    +3  (d = 26…20)   : .934+.930+.924+.918+.912+.906+.898  = 6.422 ⇒ 0.9174286
    +4  (d = 33…27)   : .958+.955+.952+.949+.946+.942+.938  = 6.640 ⇒ 0.9485714

Convention **B**:

    h=0 (d = 6…0)     : .611+.555+.488+.382+.264+.140+.043  = 2.483 ⇒ 0.3547143
    +1  (d = 13…7)    : .818+.800+.779+.755+.728+.695+.657  = 5.232 ⇒ 0.7474286
    +2  (d = 20…14)   : .898+.891+.882+.872+.860+.847+.833  = 6.083 ⇒ 0.8690000
    +3  (d = 27…21)   : .938+.934+.930+.924+.918+.912+.906  = 6.462 ⇒ 0.9231429
    +4  (d = 34…28)   : .960+.958+.955+.952+.949+.946+.942  = 6.662 ⇒ 0.9517143

Blend 0.6 A + 0.4 B, then × `π = 0.86`:

    h=0 : 0.6×0.2674286 + 0.4×0.3547143 = 0.3023429 → ×.86 = 0.2600149 ⇒ unreported = **0.740**
    +1  : 0.6×0.7178571 + 0.4×0.7474286 = 0.7296857 → ×.86 = 0.6275297
    +2  : 0.6×0.8575714 + 0.4×0.8690000 = 0.8621429 → ×.86 = 0.7414429
    +3  : 0.6×0.9174286 + 0.4×0.9231429 = 0.9197143 → ×.86 = 0.7909543
    +4  : 0.6×0.9485714 + 0.4×0.9517143 = 0.9498286 → ×.86 = 0.8168526

    late : +1 0.6275297 − 0.2600149 = 0.3675148 → **0.368**
           +2 0.7414429 − 0.6275297 = 0.1139132 → **0.114**
           +3 0.7909543 − 0.7414429 = 0.0495114 → **0.050**
           +4 0.8168526 − 0.7909543 = 0.0258983 → **0.026**
    Σ late = 0.558 ; residual at +4 = 0.740 − 0.558 = **0.182**
    (model value 1 − 0.8168526 = 0.1831; the CSV carries the coherent chain, 0.182)

Of the 0.182: 0.140 permanent (`1 − π`) + ≈**0.042** slow pipeline.
Convention decomposition: B alone gives 1 − 0.86 × 0.3547143 = **0.695** (last round's B-alone 0.705); A alone gives
1 − 0.86 × 0.2674286 = **0.770**. **Death-side completeness of the newest cohort improved by one point.**

### 4.4 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.740) than for cases (0.916) because for ~68% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.44-day lab leg) and for the other ~32% the death
occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom onset,
~8.6 days before it reaches the national count. But *relative to what is still missing*, death attribution still
drags longer: once the permanent floor is removed, **0.042 of the 0.182 death residual (23%)** is live pipeline
against **0.031 of the 0.291 case residual (11%)**, and the death CDF reaches only 0.960 at 34 days against 0.970 for
cases. The forcing evidence remains the exact arithmetic of §3.2 — **366 + 12 + 9 + 21 = 408 unallocated Ituri
treatment-centre deaths with zero clearance** — plus the Fataki/Mandima swab failures and a mortality pyramid 58.1%
complete against 79.1% for the onset curve. The gap narrowed slightly against last round (23% vs 23% of residual, but
F(34) eased .958 → .960) because death-weighted swab coverage rose from 0.751 to 0.793.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.084, 0.312, 0.202, 0.078, 0.033, ≈0.031 beyond)`; `Σ q = 0.740 = π` ✓,
with `1 − π = 0.260` never reported. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the
true series, and `Report_t ≈ 588` (§3.1, six observed days plus the projected Sunday).

    g = 1.0034 (INSP week-on-week, §3.1):
        Σ q_k g^−k = 0.084 + 0.312(0.99661) + 0.202(0.99324) + 0.078(0.98988) + 0.033(0.98653) + 0.031(0.98319)
                   = 0.084 + 0.31094 + 0.20063 + 0.07721 + 0.03256 + 0.03048 = 0.73582
        ⇒ N_cases ≈ 588 / 0.7358 = 799

    g = 0.9820 (WHO 17's −5.3% over 21 days ⇒ 0.947^(1/3)):
        Σ q_k g^−k = 0.084 + 0.312(1.01833) + 0.202(1.03700) + 0.078(1.05600) + 0.033(1.07536) + 0.031(1.09507)
                   = 0.084 + 0.31772 + 0.20947 + 0.08237 + 0.03549 + 0.03395 = 0.76300
        ⇒ N_cases ≈ 588 / 0.7630 = 771

    geometric-mean g = √(1.0034 × 0.9820) = 0.9926 :
        Σ q_k g^−k = 0.084 + 0.31433 + 0.20502 + 0.07976 + 0.03400 + 0.03217 = 0.74927
        ⇒ N_cases ≈ 588 / 0.7493 = 785

    ⇒ central **N_cases(7–13 Sep) ≈ 785**, plausible range **770–800** (much tighter than last round because the
      two growth signals have nearly converged: 1.0034 vs 0.9820, against 1.1047 vs 0.9896 last round)

| DRC cases | fraction | ≈ count (N ≈ 785) |
|---|---|---|
| in this week's report | 0.084 | ~66 |
| late at +1 (w/e 20 Sep) | 0.312 | ~245 |
| late at +2 (w/e 27 Sep) | 0.202 | ~159 |
| late at +3 (w/e 4 Oct) | 0.078 | ~61 |
| late at +4 (w/e 11 Oct) | 0.033 | ~26 |
| **still missing after +4** | **0.291** | **~228** (~204 permanent + ~24 pipeline) |

Sum check: 66 + 245 + 159 + 61 + 26 + 228 = 785 ✓. Note the week's *report* carried ~588 confirmations while only
~66 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is
the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.260, 0.368, 0.114, 0.050, 0.026, ≈0.042 beyond)`; `Σ q = 0.860 = π` ✓. `Report_t ≈ 294`.

    g = 1.0652 (week-on-week): Σ q_k g^−k = 0.260 + 0.34548 + 0.10047 + 0.04137 + 0.02020 + 0.03063 = 0.79814
        ⇒ N ≈ 294 / 0.7981 = 368
    g = 0.9659 (WHO 17's −9.9% over 21 days ⇒ 0.901^(1/3)):
        Σ q_k g^−k = 0.260 + 0.38101 + 0.12220 + 0.05549 + 0.02988 + 0.04997 = 0.89855
        ⇒ N ≈ 294 / 0.8986 = 327
    geometric-mean g = √(1.0652 × 0.9659) = 1.0143 : Σ = 0.84521 ⇒ N ≈ 294 / 0.8452 = 348
    Cross-check via the ascertainment-corrected CFR: 41.5% applied to a cohort roughly one week earlier
    (week 36 re-solved with this round's q and g_geo: 586 / 0.7493 ≈ 782) gives 0.415 × 782 ≈ 325.
    Take **N_deaths ≈ 340 (range 325–370)**.

Then on-time ~88; late +1 ~125, +2 ~39, +3 ~17, +4 ~9 (~190 late in total); still missing after +4 ~62
(~48 permanent + ~14 pipeline). Sum check: 88 + 125 + 39 + 17 + 9 + 62 = 340 ✓.

**Note against the prior round.** Last week's file gave a central `N_cases(31 Aug – 6 Sep) ≈ 825` (range 755–905)
from a projected 570 notifications. The week actually closed at **586** notifications, and re-solving it with this
round's `q` and `g_geo = 0.9926` gives 586 / 0.7493 ≈ **782** — so the prior central estimate was ≈5% high, almost
entirely because it blended in `g = 1.1047`, a growth rate the realised data did not sustain (586 → ≈588). None of
these count columns is a forecast; they are order-of-magnitude context only, and they remain highly sensitive to `g`.

---

## 6. Main uncertainties

1. **Occurrence-date convention remains the largest structural driver — and WHO 17 sharpens the point.** These
   fractions are for an *occurrence*-week cohort (symptom onset for cases, date of death for deaths). WHO 17 now
   proves that the *notification*-date series is not revised at all (§3.2). If the cohort were defined by
   notification/detection date — what INSP actually tabulates day to day — horizon-0 truncation would collapse to
   the aggregation leg alone (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched towards
   that reading (cases lo90 0.826, deaths lo90 0.607) but not all the way, because the published quantity is defined
   on occurrence.
2. **The A/B convention blend contributes ±0.017 to the case headline** (0.896 on B alone, 0.929 on A alone). Unlike
   last round it does *not* contaminate the round-on-round comparison, because both rounds sit on the same 0.6/0.4
   blend with a one-day-short anchor. The 0.6/0.4 weighting itself remains a judgement inherited from earlier rounds.
3. **The alert-verification collapse is the biggest live unknown.** 2 144 alerts went unverified in six days, a 76%
   larger queue than week 36, with 64.9% verified on 8 September. Sized at ≈67 implied confirmations (13% of the
   week's total, §3.3) it is a strong argument for the large `+1` bar — but if the queue drains *slowly* rather than
   in the 1–5 days measured for the two comparable contact-base holes, mass belongs in `+2`/`+3` instead. This is why
   the `+1` and `+2` case intervals are widened against last round (`+1` 90% CI 0.168–0.470, was 0.176–0.458).
4. **Eight quiet weeks for case-side harmonisation is a very long run — and now externally corroborated.** 22 July
   released 272 cases and 174 deaths at once; then −4, 0, +1, +2, 0, 0, 0. This round WHO's independent aggregation
   reproduced six of those weeks exactly, which is the strongest evidence yet that the 22 July integration really did
   discharge the case aggregation backlog. The residual worry is geographic: Bas-Uélé, Tshopo, South Kivu and now
   **Sud Ubangi** transmit intermittently or not at all on individual days, and a backlog accruing there would be
   invisible in a national aggregate that WHO also computes from the same national aggregate.
5. **`π` is inferred from testing/verification arithmetic, not from a capture–recapture study.** 0.74 / 0.86 rest on
   the four-day laboratory enumeration, WHO's 19-laboratory network, a death-weighted swab coverage of 0.793,
   contact follow-up at 87.6% with a 12.3% larger base, and zero measured revision — set against 81.7% alert
   verification, a seventh province, Ituri ring opening at 33.6%, 139–150% North Kivu occupancy and a one-day
   Haut-Uélé backlog dump of ~11 days' samples. They set most of the `+4` residual (0.260 of 0.291 for cases, 0.140
   of 0.182 for deaths). **The `+4` residual is the bridge to the separately estimated permanent undercount and
   should be reconciled against it, not read as an independent estimate of it.** The implied true CFR of 41.5% is
   still very high even for Bundibugyo and remains a warning that `π_deaths / π_cases` may be too close to 1.
6. **The death→swab leg depends on a provincial blend whose North Kivu term is extrapolated.** The 1.13 d used in
   §3.6 weights Ituri's 1.235 d (66.9% coverage, now *above* the 54.9–84% calibration range's midpoint) against a
   North Kivu value floored at 0.90 d, the linear fit having returned 0.82 d at 97% coverage — outside the range on
   which the slope was estimated. Using an Ituri-only convention would give 1.235 d, a case median of ≈8.65 d
   (≈+0.001 on horizon-0 case truncation) and a death median of ≈4.25 d (≈+0.006 on horizon-0 death truncation).
   Small, but the structural point is real and growing: 42% of the outbreak's deaths are now in a province whose
   burial teams swab ~97% of bodies and whose treatment centres are 150% full.
7. **Geographic heterogeneity is averaged away, and the centre of gravity keeps shifting.** North Kivu supplied
   **54.9% of the day's national cases on 11 September**, crossed 1 269 cumulative cases at a 61.9% provincial CFR,
   and ran at 139–150% occupancy with half its patients outside treatment centres; WHO 17 records its 21-day cases up
   from 293 to 432 while Ituri's fell from 1 356 to 1 108. Ituri has the shortest legs; North Kivu has the highest
   lethality and the worst capacity stress; Haut-Uélé has just cleared an ~11-day laboratory backlog; Bas-Uélé and
   Tshopo reported one case each all week against nine 21-day-silent zones including Buta; and **Sud Ubangi is a
   brand-new province with one case, one sample and no alert reporting on two of three days**. A national average
   understates the tail while this drift continues.
8. **The Ituri health-zone death-allocation leg has not merely stalled, it is accelerating its accumulation.**
   366 → 387 → 408 with zero clearance (§3.2), the jump on 8 September being 21 deaths in one day. This is
   *attribution*, already inside the national cumulative, so it does not enter horizon-0; but if allocation resumes
   with a bulk release it will appear as a large *provincial* revision, and the same machinery that is failing to
   allocate is the machinery that would surface previously un-notified deaths.
9. **Two cohort days lost their `recovered` and `isolation` columns.** 11 and 12 September come from `insp_fallback`
   / `insp_gap_fallback` records with `missing_columns`, and the 12 September fallback's `recovered = "7"` is junk
   (correctly dropped). The Little's-law calculation of §3.4 therefore uses narrative isolation stocks (855, 923)
   for those two days, and the recovery rate is computed on four days only. Both GitHub flags are
   `downloaded_this_run: false` *and* `used_local_cache: false`, and every INSP fallback still carries
   `downloaded_report: false`, so no underlying PDF was fetched: the chain rests on the parsed GitHub series plus the
   narrative summaries — cross-checked, this round, against WHO 17.
10. **Uganda's exclusion is a status judgement, not a completeness estimate**, and it contradicts the task framing's
    parenthetical "currently DRC and Uganda". With the outbreak formally over since 28 July, **WHO 17 (data as of
    6 September) listing its status as "ended"**, zero admissions, zero contacts, a dashboard 49 days stale and zero
    new cases on every day since 22 June, no occurrence cohort exists for 7–13 September to assess. §7 is ready to be
    promoted into the CSV the moment a re-introduction is confirmed.
11. **The lab/isolation leg (1.44 d) rests on interpolated stocks and mid-August suspect shares.** Provincial splits
    were published only on 11 and 12 September; the four earlier days were scaled by the measured share 0.6682; and
    the suspect shares (Ituri 0.60, NK 0.82, HU 0.32) were measured on 14–19 August — a concern that grows as North
    Kivu's weight in the stock grows and as **49% of its patients are cared for outside treatment centres**, a
    configuration the mid-August shares never described. The honest range is 1.41–1.47 d; reverting to last round's
    1.39 d would shorten the case median to ≈8.57 d and subtract ≈0.001 from horizon-0 case truncation.
12. **The Sunday projection.** 74 of the cohort week's ≈588 cases and 45 of its ≈294 deaths are projected, not
    observed, from three measured Sunday ratios (0.870, 0.800, 0.980 for cases; 0.881, 1.011, 1.293 for deaths) whose
    spread is wide, especially for deaths. This affects only §5's implied counts — the fractions in §4 are computed
    from the CDFs and `π` and are independent of it. The device under-predicted week 36 by 2.7% (cases) and 6.5%
    (deaths) and over-predicted week 34 by ≈2%, so it is roughly unbiased on cases and slightly low on deaths.

---

## 7. Uganda — conditional profile, deliberately NOT in the CSV

Recorded for continuity and for use only if a re-introduction is confirmed. Basis: one measured onset→report gap (the
21 June truck driver — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported 21 June ⇒ **6 days**,
`spread_summary.json` line 3816); index case detected only at death (admitted Kampala 11 May, died 15 May, confirmed
15–16 May); four operational laboratories including mobile units at Bwera (Kasese) and Arua City with *"a turnaround
time of under 24 hours"*; 3 525 persons tested for 20 cases (0.57% positivity). Offsetting these: outbreak declared
over 28 July, **WHO 17 (data as of 6 September) listing the status as ended** with the figures retained only as
historical totals, 0 contacts, 0 admissions, dashboard frozen at 2026-07-28 and now *"Updated 49 days ago"*, and no
Uganda-bearing source newer than WHO 17 — so the effective reporting gap for the cohort week is 7 days beyond the
week-end with nothing published. First detection of a re-introduction would likely again be at or after death.
`π_cases = 0.84`, `π_deaths = 0.88`, case median 7.4 d, death median 4.5 d, uniform within-week weights, **eight-day**
anchor shortfall:

| metric | h=0 | +1 | +2 | +3 | +4 | still @ +4 |
|---|---|---|---|---|---|---|
| cases (unreported / late) | 0.975 | 0.408 | 0.219 | 0.087 | 0.038 | 0.223 |
| deaths (unreported / late) | 0.926 | 0.495 | 0.151 | 0.061 | 0.031 | 0.188 |

Coherence: cases 0.408 + 0.219 + 0.087 + 0.038 = 0.752; 0.975 − 0.752 = 0.223 ✓.
Deaths 0.495 + 0.151 + 0.061 + 0.031 = 0.738; 0.926 − 0.738 = 0.188 ✓.
Implied late counts: **≈ 0 for both metrics**, because the cohort is ≈ 0.

No new Uganda datum this round: `latest_total_persons_tested` unchanged at 3 525 for a **third** week after the
+42.0% retrospective revision recorded three rounds ago — which remains useful cross-domain evidence that laboratory
aggregates backfill over a month or more even where transmission has stopped.

---

## 8. Self-check

- 18 rows; header matches the specified schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 or 1.000.
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 18 rows.
- Cases: Σ late = 0.312 + 0.202 + 0.078 + 0.033 = 0.625; 0.916 − 0.625 = 0.291 = `still_+4` ✓.
  `still` = 0.604 / 0.402 / 0.324 / 0.291 = 0.916 − cumulative late (0.312 / 0.514 / 0.592 / 0.625) ✓,
  non-increasing ✓.
- Deaths: Σ late = 0.368 + 0.114 + 0.050 + 0.026 = 0.558; 0.740 − 0.558 = 0.182 = `still_+4` ✓.
  `still` = 0.372 / 0.258 / 0.208 / 0.182 = 0.740 − cumulative late (0.368 / 0.482 / 0.532 / 0.558) ✓,
  non-increasing ✓.
- Horizon week-endings 2026-09-20 / 09-27 / 10-04 / 10-11 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays).
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/spread-summaries/spread_summary.json`,
  `data/context-summaries/context_summary.json` or `data/npi-summaries/npi_summary.json`, with line references in §1
  and §3. No remembered or externally sourced delay distribution was used.
