# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak

`forecast_date` **2026-09-22** · `anchor_date` **2026-09-19** · `current_week_ending` **2026-09-20** (epi week 38, Mon 14 Sep → Sun 20 Sep)
Companion CSV: `forecasts/future_underreporting/2026-09-22.csv` (**18 rows = 1 country × 2 metrics × 9 quantities**)

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (deaths) that truly
occurred in **14 → 20 September 2026**, what fraction was **not** in that week's report, and how much of it arrives as
**late reports** in the four following weekly reports. It is **not** a four-week incidence forecast and it is **not**
the permanent-undercount estimate. The `still_unreported_fraction` at `+4` is the bridge: the residual still missing
after four weeks of backfill, which hands over to the separately-estimated permanent undercount.
"Unreported this week" ≠ "never reported".

**Priors.** `reasoning/2026-09-15_future-underreporting.md` (cohort week 37, 7–13 Sep) and behind it the 2026-09-08,
2026-09-01, 2026-08-25, 2026-08-18, 2026-08-11, 2026-08-04 and 2026-07-28 files are used as priors and explicitly
revised below (§6/§7), not copied.

**Four headline changes this round.**

1. **WHO's weekly external situation report 18 (data as of 13 September 2026) is in the repo and it reconciles with
   INSP to the first decimal on both metrics.** WHO 18's 21-day comparison (24 Aug – 13 Sep vs 3–23 Aug) gives
   **cases −6.1%** and **deaths −14.7%**; INSP's contemporaneous weekly increments give 1 674 / 1 782 = **−6.06%**
   and 830 / 973 = **−14.70%** (§3.2). WHO 18 also reproduces INSP's week-37 alert dailies exactly (13 709 alerts,
   11 366 verified). Independent corroboration of the notification-date series now spans **weeks 32 → 37 with zero
   retrospective revision**.
2. **The laboratory contracted while positivity rose — the single most important new signal.** National throughput
   fell from **465.6 samples/day** (week 37, excluding the one-off Haut-Uélé dump) to **374.5/day** (week 38,
   −19.6%) while positivity rose **16.92% → 18.42%** (§3.3). Falling volume with rising yield is the classic
   ascertainment-contraction signature, and it means the week's headline **−19.5% fall in confirmations is partly a
   testing artefact**. This is why `π_cases` is cut 0.74 → **0.72**.
3. **WHO measures, for the first time, a backfill magnitude inside the alert cascade.** WHO 18 gives **2 845**
   validated suspected cases for 7–13 September against INSP's daily sum of **2 720** — **+125 (+4.60%)** added at a
   one-week lag — and reports validated-suspect investigation falling from **100% → 95.6%** and isolation within 24 h
   of investigation from 53.2% → **50.4%**, "indicating gaps along the alert-management cascade" (§3.3).
4. **A one-day validated-suspect spike that the laboratory did not absorb.** On 17 September INSP recorded **1 329**
   validated suspected cases against ~408/day on the week's other days, while only **377 samples** were analysed that
   day (§3.3). Either a transcription error or a ~900-suspect queue validated but untested at the anchor. It is the
   main reason the `+1` and `+2` intervals are widened again.

Like-for-like (same 0.6/0.4 convention blend, same one-day anchor shortfall) the headline is **essentially flat for
cases (0.916 → 0.917)** and **exactly flat for deaths (0.740 → 0.740)**.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation, 2026-05-14 → **2026-09-18** (rows 104–121). Cohort rows 2026-09-13 … 2026-09-18 used in §3 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series (`INRB-UMIE/BDBV2026-Data`) `latest_date = 2026-09-16` on four columns, `latest_value` **7475** (cases) / **3605** (deaths) / **1798** (recovered) / **905** (isolation), all `downloaded_this_run: false` / `used_local_cache: false`; `insp_fallback` for **2026-09-18** = SitRep **N°127** (`https://insp.cd/sitrep-n127-mvebdb-18-09-2026/`, `report_number 127`, `downloaded_report: false`) carrying cases **7614** / deaths **3676** with five `missing_columns`; `insp_gap_fallbacks` for **2026-09-17** = N°126 (7541 / 3639, with a junk `recovered = "7"` correctly dropped) and **2026-09-14** = N°123 (7345 / 3545 / 1753 / 938). `insp_parser_preferred_overrides` still fix 2026-08-08 and 2026-08-25 |
| `data/processed/outdated_INSP_reports.csv` | three rows only; last supersession **2026-07-28T00:26Z** (a 19 May report). **No INSP report of the cohort week has been superseded or republished** — the delay measured below is not a republication artefact |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_updated_relative = "Updated 56 days ago"` (was 49), cumulative frozen at 20 cases, `latest_total_persons_tested = 3525` unchanged for a **fourth** week; `case_series_end 2026-07-28` |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 877 ff.): `last_confirmed_case_date "2026-09-19"`, `status "active"`; day-by-day narrative for SitReps **N°122 → N°128** (13 → 19 Sep) and **WHO weekly external situation report 18 (data as of 13 September 2026 — new this round)**. Ituri record line 1760 ff., North Kivu line 5404 ff., Mongbwalu 2408 ff., Rwampara 3066 ff., Bunia 3749 ff., Butembo 5942 ff., Beni 9874 ff., Nizi 7634 ff. Uganda country record line 4011 ff. (`status "ended"`, `last_confirmed_case_date "2026-06-21"`); Uganda narrative line 4017; France line 14057 ff.; Germany line 16975 ff.; Sud-Ubangi line 18167 ff. and Bulu HZ line 18210 ff. |
| `data/context-summaries/context_summary.json` | line 4397 (revisions / harmonisation / internal inconsistencies, incl. the Ituri death-allocation chain to 8 Sep and the onset-curve completeness figures), 557 (health-worker burden under WHO 18), 2199 + 16957 (ring opening, Ituri / North Kivu), 5291 (contact-tracing workload under WHO 18 and the 19 Sep provincial completeness split), 6000 (point-of-entry reporting completeness 13 Sep), 7970 (WHO 18 laboratory network and 13/19 Sep positivity), 8339 (decontamination and unswabbed bodies), 10466 (WHO 18 risk assessment), 12675 (bed occupancy), 13234 + 14442 (safe burials and swabs), 15081 (strikes / non-payment), 18143 (community-engagement reporting completeness), 20207 (**WHO 18's situation interpretation and the −6.1% / −14.7% 21-day change**), 20560 + 27290 + 28798 (provinces transmitting no alert data), 22926 (onset→death median 8 d), 28205 (South Kivu point-of-entry completeness) |
| `data/npi-summaries/npi_summary.json` | **line 3226 — national laboratory enumeration 13–19 September with per-province samples and positives, plus WHO 18's "26 active laboratories … more than 4 700 samples per day"**; line 753 (alert performance 13–19 Sep with verified / validated / transferred, plus WHO 18's week-37 alert aggregate); line 1690 (contact follow-up 14–19 Sep **with denominators**); line 2488 (Ituri death alerts / safe burials / swabs 14–19 Sep); line 12956 (North Kivu burial pillar 14–18 Sep); line 5345 (patients in isolation 14–18 Sep with provincial split); line 12413 (Ituri ring opening 14–19 Sep); line 17895 (Haut-Uélé rings/burials); line 19096 (Bas-Uélé rings); line 17035 (Tshopo burials); line 9366 + 14306 (community alerts, Ituri and North Kivu) |
| `data/pharma-summaries/pharma_summary.json` | line 1097 (national and provincial patients-in-isolation / bed occupancy for **17, 18 and 19 September**, recovering the days the CSV lost); lines 2055, 6504, 6724, 6727, 6790 (admissions/exits, vaccination launch 19 Sep) for context only |

**WHO's newest weekly is report 18, data as of 13 September 2026** (`spread_summary.json` line 883;
`context_summary.json` line 20207). A grep for "situation report 19" and for "data as of 20 September 2026" across
`data/` returns nothing. So the cohort **week 38 again has no WHO weekly** and rests on INSP dailies N°123–N°128; but
the *preceding* week (37 — last round's cohort) is now fully covered by a WHO weekly that can be reconciled against
INSP, and it agrees exactly (§3.2). **INSP is treated as authoritative wherever the two touch; on 13 September they
do not disagree at all.**

---

## 2. Frame

**a) Calendar.** 2026-01-01 = Thursday. Day-of-year of 2026-09-22 = (31+28+31+30+31+30+31+31) + 22 = 243 + 22 = 265;
(265 − 1) mod 7 = 264 mod 7 = 264 − 259 = 5; Thursday + 5 = **Tuesday**. Cross-checks: 2026-09-20 → day 263,
262 mod 7 = 3 → **Sunday**; 2026-09-19 → day 262, 261 mod 7 = 2 → **Saturday**; 2026-09-14 → day 257,
256 mod 7 = 4 → **Monday**. Independently anchored by the Uganda dashboard string `"Tuesday, 28 July 2026"` (day 209,
208 mod 7 = 5 → Tuesday ✓). ISO week 1 of 2026 begins Mon 2025-12-29; week 38 begins 2025-12-29 + 37×7 = +259 d =
**2026-09-14** and ends **2026-09-20**. So the most recent Mon–Sun reporting week — the cohort — is **week 38,
Mon 14 Sep → Sun 20 Sep**, and `forecast_date` 2026-09-22 is the Tuesday after it.

**b) Anchor — one day short again, but from the narrative, not the CSV.** The processed CSV stops at **2026-09-18**
(SitRep N°127). The `spread_summary.json` DRC record, however, carries **SitRep N°128 for the reporting day of
19 September 2026**: *"records 58 new confirmed cases nationally, including 13 community deaths confirmed by
post-mortem swab, together with 10 confirmed intra-CTE deaths, taking the cumulative national total to 7,672
confirmed cases and 3,699 confirmed deaths (case fatality 48.2%). The new cases were notified in Ituri (38), North
Kivu (14), Haut-Uélé (5) and Tshopo (1)"*, and `last_confirmed_case_date` is `"2026-09-19"`. Laboratory, alert,
contact, burial and isolation data for 19 September are likewise in the npi / pharma summaries. The newest data
actually used is therefore **19 September**, so `anchor_date = 2026-09-19 = current_week_ending − 1 d`: **six of the
seven cohort days have had a reporting opportunity**. The 20 September report (N°129) is not in the repo. Effective
publication gap from anchor to `forecast_date` = **3 days**, the same as the last two rounds. Because the anchor is
again exactly one day short, the **0.6 A / 0.4 B publication-convention blend is again in force** (§4.1) — so this
round and the last two *are* like-for-like on the blended figure.

**c) Reconstructed daily series for the cohort week** (SitReps N°122–N°128 via `spread_summary.json` line 883, each
value cross-checked against the CSV where the CSV has it):

| date | SitRep | cum cases | new cases | cum deaths | new deaths | community + intra-CTE |
|---|---|---|---|---|---|---|
| Sun 13 Sep | N°122 | 7 258 ✓CSV | 58 | 3 510 ✓CSV | 35 | 23 + 12 |
| Mon 14 Sep | N°123 | 7 345 ✓CSV | 87 (Ituri 57, NK 21, others 9) | 3 545 ✓CSV | 35 | 26 + 9 |
| Tue 15 Sep | N°124 | 7 404 ✓CSV | 59 (Ituri 35, NK 21, others 3) | 3 577 ✓CSV | 32 | 16 + 16 |
| Wed 16 Sep | N°125 | 7 475 ✓CSV | 71 (Ituri 41, NK 27, others 3) | 3 605 ✓CSV | 28 | 18 + 10 |
| Thu 17 Sep | N°126 | 7 541 ✓CSV | 66 (Ituri 37, NK 20, others 9) | 3 639 ✓CSV | 34 | 16 + 18 |
| Fri 18 Sep | N°127 | 7 614 ✓CSV | 73 (Ituri 46, NK 18, others 9) | 3 676 ✓CSV | 37 | 25 + 12 |
| **Sat 19 Sep** | **N°128** | **7 672** (narrative) | **58** (Ituri 38, NK 14, HU 5, Tshopo 1) | **3 699** (narrative) | **23** | **13 + 10** |
| Sun 20 Sep | *(not held)* | — | — | — | — | — |

Provincial cross-check over the six cohort days 14–19 Sep: **Ituri** 57+35+41+37+46+38 = **254** and its cumulative
5 659 → 5 913 = +254 ✓; **North Kivu** 21+21+27+20+18+14 = **121** and 1 281 → 1 402 = +121 ✓; other provinces
414 − 254 − 121 = **39**. National six-day increment 7 672 − 7 258 = **414** ✓. Deaths: Ituri
(17+4)+(8+10)+(11+9)+(7+12)+(17+10)+(9+6) = 21+18+20+19+27+15 = **120** and 2 583 → 2 703 = +120 ✓; North Kivu
11+13+7+9+6+7 = **53** and 797 → 850 = +53 ✓; others 189 − 120 − 53 = **16**; national 3 699 − 3 510 = **189** ✓.
Ituri now holds **28 of its 36 health zones (77.8%)** affected and North Kivu **16 of 34 (47.1%)**; nationally
**62 affected health zones** (WHO 18, `spread_summary.json` line 18210) — **no new health zone in the cohort week**,
the first such week in the series.

**d) Affected countries — DRC only; Uganda excluded again.**

- **DRC — included, active.** SitRep N°128 (19 Sep): 7 672 confirmed cases, 3 699 confirmed deaths, CFR 48.2%, seven
  provinces. `spread_summary.json` lines 880–881: `last_confirmed_case_date "2026-09-19"`, `status "active"`.
- **Uganda — EXCLUDED (no active transmission).** `spread_summary.json` lines 4014–4015: `status "ended"`,
  `last_confirmed_case_date "2026-06-21"`; line 4017 repeats *"Uganda's last confirmed case remains dated 21 June
  2026 and its episode remains ended"*, and the newest WHO statement on Uganda in the repo is report 17 (data as of
  6 September), which *"lists Uganda's outbreak status as ended, with no new confirmed case and no new confirmed
  death in the last seven days and cumulative totals unchanged at 20 confirmed cases and 2 confirmed deaths plus
  1 probable case and 1 probable death"*. WHO 18 adds nothing on Uganda. The MoH declared the outbreak over on
  28 July; the dashboard is now **56 days stale** (`numerical_data_uganda_metadata.json`),
  `latest_total_persons_tested` unchanged at 3 525 for a **fourth** week. Uganda's true cohort for 14–20 Sep is ≈ 0
  cases and ≈ 0 deaths, so there is no occurrence cohort whose completeness can be assessed; a conditional profile is
  kept in §7 and deliberately **not** in the CSV. *(The task framing's parenthetical says "currently DRC and
  Uganda"; the repo evidence — WHO and the Uganda MoH — says Uganda ended. Data discipline decides it. The exclusion
  is a status judgement, reversible the moment a re-introduction is confirmed.)*
- **Also excluded:** **France** (`spread_summary.json` line 14057 ff.: single imported case,
  `first_case_date = last_confirmed_case_date = "2026-06-24"`, `status "ended"`) and **Germany** (line 16975 ff.: a
  single medevaced US humanitarian worker flown to Frankfurt University Hospital, `first_case_date` and
  `last_confirmed_case_date` both `null`, *"International exportation through medical evacuation of an infected
  responder"* with no local transmission) — imported / medevac-only, excluded as the task specifies.

**e) Repo-series integrity.** Every cohort row reconciles exactly with the INSP narrative on the two confirmed-series
columns:

| CSV date | CSV cases / deaths / recovered / isolation | narrative | status |
|---|---|---|---|
| 2026-09-13 | 7258 / 3510 / 1726 / 905 | N°122: 7 258 / 3 510 | clean ✓ |
| 2026-09-14 | 7345 / 3545 / 1753 / 938 | N°123: 7 345 / 3 545 | clean ✓ (`insp_gap_fallback`) |
| 2026-09-15 | 7404 / 3577 / 1776 / 930 | N°124: 7 404 / 3 577 | clean ✓ |
| 2026-09-16 | 7475 / 3605 / 1798 / 905 | N°125: 7 475 / 3 605 | clean ✓ (= GitHub `latest_value` on all four columns) |
| 2026-09-17 | 7541 / 3639 / — / — | N°126: 7 541 / 3 639 | clean ✓ on cases/deaths; the fallback's `recovered = "7"` is junk and was correctly dropped |
| 2026-09-18 | 7614 / 3676 / — / — | N°127: 7 614 / 3 676 | clean ✓ on cases/deaths; five `missing_columns` |
| *2026-09-19* | *(no CSV row)* | N°128: 7 672 / 3 699 | recovered from narrative (§2b) |

No column shift, no repair needed, third consecutive clean round on cases and deaths. The *loss* this round is the
`recovered` and `isolation` columns for 17–18 September and the whole 19 September row; isolation is recovered from
`pharma_summary.json` line 1097 (905 / 909 / 886 nationally for 17 / 18 / 19 Sep) so the Little's-law calculation of
§3.4 is not broken. Legacy defects unchanged: row 2026-08-05 still blank on cases/deaths/recovered; rows 2026-08-06/-07
and -12/-13/-14 still lack `recovered`; the suspect columns end at 2026-08-04 (270) and 2026-07-11 (91); the column
label `national_suspected_cases_in_isolation` remains wrong — it is *total patients in isolation* (re-verified in
§3.4). All `insp_gap_fallbacks` still carry `downloaded_report: false`, and this round **both** GitHub flags are false
(`downloaded_this_run: false`, `used_local_cache: false`), so the provenance chain is the parsed GitHub series plus
the narrative summaries — cross-checked against WHO 18.

**f) Horizons.** `+1` **2026-09-27**, `+2` **2026-10-04**, `+3` **2026-10-11**, `+4` **2026-10-18**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 20 Sep + 14 d = 34 − 30 = 4 Oct ✓, + 21 d = 41 − 30 = 11 Oct ✓,
+ 28 d = 48 − 30 = 18 Oct ✓; all Sundays).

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
| 2026-09-06 | 6 686 | 586 | 3 226 | 276 |
| 2026-09-13 | 7 258 | **572** (realised) | 3 510 | **284** (realised) |
| **2026-09-20 (cohort)** | 7 672 @ 19 Sep | **414 in 6 observed days ⇒ ≈ 470 projected** | 3 699 @ 19 Sep | **189 in 6 observed days ⇒ ≈ 221 projected** |

Arithmetic: 7 672 − 7 258 = **414** cases and 3 699 − 3 510 = **189** deaths over the six days 14–19 September.

**The prior round's Sunday projection can now be scored.** It projected ≈ 588 cases and ≈ 294 deaths for w/e 13 Sep
from 514 cases and 249 deaths in six days; the realised week was **572 / 284**, i.e. errors of **+2.8%** and
**+3.5%** (it *over*-predicted, against −2.7% / −6.5% under-prediction the round before). The measured Sunday
13 September was **58 cases and 35 deaths**, the lowest Sunday since 30 August.

Projection of the unobserved Sunday 20 September, using all four measured Sunday-to-week-mean ratios:

    Sun 23 Aug : 70 / (563/7 = 80.43) = 0.870 ;  38 / (302/7 = 43.14) = 0.881
    Sun 30 Aug : 59 / (516/7 = 73.71) = 0.800 ;  39 / (270/7 = 38.57) = 1.011
    Sun  6 Sep : 82 / (586/7 = 83.71) = 0.980 ;  51 / (276/7 = 39.43) = 1.293
    Sun 13 Sep : 58 / (572/7 = 81.71) = 0.710 ;  35 / (284/7 = 40.57) = 0.863
    mean Sunday factor : cases (0.870+0.800+0.980+0.710)/4 = 3.360/4 = 0.8400
                         deaths (0.881+1.011+1.293+0.863)/4 = 4.048/4 = 1.0119

    cases  : S = 0.8400 × (414 + S)/7  ⇒ 7S = 347.76 + 0.8400S ⇒ 6.1600S = 347.76 ⇒ S = 56.5
             ⇒ week 38 ≈ 414 + 56 = 470
    deaths : S = 1.0119 × (189 + S)/7  ⇒ 7S = 191.25 + 1.0119S ⇒ 5.9881S = 191.25 ⇒ S = 31.9
             ⇒ week 38 ≈ 189 + 32 = 221

Central values carried forward: **≈ 470 cases, ≈ 221 deaths** (ranges ≈ 455–490 and ≈ 210–235).

Daily rates and ratios:

    w/e 13 Sep : 572 / 7 = 81.71 cases/day ; 284 / 7 = 40.57 deaths/day
    w/e 20 Sep : 414 / 6 = 69.00 cases/day ; 189 / 6 = 31.50 deaths/day
    week-on-week (projected/realised) : 470 / 572 = 0.8217 (cases) ; 221 / 284 = 0.7782 (deaths)
    like-for-like Mon–Sat windows    : 414 / 514 = 0.8054 (cases) ; 189 / 249 = 0.7590 (deaths)
        (7–12 Sep: 7 200 − 6 686 = 514 cases ; 3 475 − 3 226 = 249 deaths)

**Notified cases fell 17.8–19.5% and notified deaths 22.2–24.1% week on week.** WHO 18 sees a far gentler decline:

    WHO 18, 21 days 24 Aug – 13 Sep : cases −6.1% , deaths −14.7% vs 3–23 Aug
    weekly equivalents : 0.939^(1/3) = 0.9794 (cases) ; 0.853^(1/3) = 0.9484 (deaths)

and §3.3 shows the sample volume fell ~20% over the same interval, so a large part of the INSP week-on-week drop is
a *testing* effect rather than a transmission effect. The INSP and WHO readings again bracket the growth rate and are
carried as such in §4.1 (uniform occurrence weights) and §5 (implied counts).

### 3.2 Measured retrospective (backfill) magnitudes — zero inside the cohort week, and **WHO 18 reproduces INSP's six preceding weeks to the first decimal**

Cases, day by day (stated new vs cumulative difference):

    13 Sep  7258 − 7200 = 58 ; stated 58  ⇒ 0
    14 Sep  7345 − 7258 = 87 ; stated 87  ⇒ 0
    15 Sep  7404 − 7345 = 59 ; stated 59  ⇒ 0
    16 Sep  7475 − 7404 = 71 ; stated 71  ⇒ 0
    17 Sep  7541 − 7475 = 66 ; stated 66  ⇒ 0
    18 Sep  7614 − 7541 = 73 ; stated 73  ⇒ 0
    19 Sep  7672 − 7614 = 58 ; stated 58  ⇒ 0
    -------------------------------------------------------
    Σ stated (14–19 Sep) 414 = Σ cumulative 414 ; net retrospective 0 (0.00%)

Deaths, day by day (stated = community post-mortem + treatment-centre):

    13 Sep  3510 − 3475 = 35 ; stated 35 (23 + 12) ⇒ 0
    14 Sep  3545 − 3510 = 35 ; stated 35 (26 +  9) ⇒ 0
    15 Sep  3577 − 3545 = 32 ; stated 32 (16 + 16) ⇒ 0
    16 Sep  3605 − 3577 = 28 ; stated 28 (18 + 10) ⇒ 0
    17 Sep  3639 − 3605 = 34 ; stated 34 (16 + 18) ⇒ 0
    18 Sep  3676 − 3639 = 37 ; stated 37 (25 + 12) ⇒ 0
    19 Sep  3699 − 3676 = 23 ; stated 23 (13 + 10) ⇒ 0
    -------------------------------------------------------
    Σ stated (14–19 Sep) 189 = Σ cumulative 189 ; net retrospective 0 (0.00%)

Provincial corroboration is in §2c (Ituri +254 / +120, North Kivu +121 / +53, both exact against the stated dailies).

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → w/e 2 Aug **−4** → w/e 9 Aug **0**
→ w/e 16 Aug **+1** → w/e 23 Aug **+2** → w/e 30 Aug **0** → w/e 6 Sep **0** → w/e 13 Sep **0** → w/e 20 Sep **0**.
**Nine consecutive weeks with no case-side dump.** Death side: **+15** (week 32) → **+3** (w33) → **0** (w34–w38).
A grep of `spread_summary.json` and `context_summary.json` for "harmonis|retrospectiv|reconciliation|data correction"
returns no cohort-week event; the newest such items remain the 19 August Tshopo harmonisation (14 → 15) and the
22 August Haut-Uélé reconciliation case. `outdated_INSP_reports.csv` shows no report of the cohort week superseded.

**The new corroboration: WHO report 18 reproduces INSP's past increments to the first decimal.**

    WHO 18, 24 Aug – 13 Sep vs 3–23 Aug : cases −6.1%
        INSP weeks 35+36+37 = 516 + 586 + 572 = 1 674
        INSP weeks 33+34+35(prev block) — i.e. 3–23 Aug = 579 + 640 + 563 = 1 782
        1 674 / 1 782 − 1 = −6.06%   ✓ (WHO −6.1%)
    WHO 18, same windows, deaths −14.7%
        INSP 270 + 276 + 284 = 830 ; 304 + 367 + 302 = 973
        830 / 973 − 1 = −14.70%      ✓ (WHO −14.7%)
    WHO 18 alert aggregate, 7–13 Sep : 13 709 alerts, 11 366 verified (82.9%)
        INSP 7–12 Sep 11 744 alerts / 9 600 verified  +  13 Sep 1 965 / 1 766
        = 13 709 ✓ and 11 366 ✓ , 11 366 / 13 709 = 82.91% ✓
    WHO 17 cross-check (data as of 6 Sep) : 17 Aug – 6 Sep 1 665 = 563 + 516 + 586 ✓ — so week 36's 586
        is unrevised between the two WHO reports as well.

So an independent, more authoritative aggregation reproduces the contemporaneous INSP weekly increments on **six
consecutive weeks** and the alert dailies of the immediately preceding week **exactly**. **The report-date series is
not being retrospectively revised at all**, which is why the case CDF's far tail is held near F(34) = 0.969 and why
the `+3`/`+4` case bars stay small.

*Caveat, and it is the central structural point of this whole exercise:* what WHO's identity proves is that the
**notification-date** series is stable. It says nothing about the **occurrence-date** cohort. INSP files each
confirmation on the day it arrives and never revises; the cases that occurred (had onset) in 14–20 September and have
not yet been confirmed will simply appear in *later* weeks' notification counts. That is precisely the recoverable
delay estimated here, and it is why `unreported_this_week` is large while measured retrospective revision is zero.

**One quantity WHO *does* revise upward — the validated-suspect denominator.** WHO 18 reports **2 845** validated
suspected cases for 7–13 September, of which **2 720 (95.6%)** were investigated. INSP's own daily sum for the same
seven days is 2 369 (7–12 Sep) + 351 (13 Sep) = **2 720** — exactly WHO's *investigated* count. So WHO carries
**125 more validated suspects (+4.60%)** than INSP's contemporaneous dailies. This is the **first directly measured
backfill magnitude in the alert cascade in this series**: about **4.6% of a week's validated suspects are added at a
one-week lag**. Applied at the week's positivity (18.42%, §3.3) that is ≈ 23 late confirmations per week — small, but
it is a non-zero, in-repo, one-week-lagged backfill and it is part of what the `+1` bar represents.

**The death *attribution* backlog: the series has gone dark.** Ituri treatment-centre deaths *"to be allocated"* by
health zone (`context_summary.json` line 4397) ran

    22 Aug 233 → 25 Aug 280 → 29 Aug 314 → 31 Aug 339 → 3 Sep 354 → 4 Sep 361 → 5 Sep 366
         → 7 Sep 387 → 8 Sep 408

and **8 September is the newest enumeration in the repo**: a grep across `data/` for "to be allocated",
"unallocated", "awaiting classification" and "assigned to a health zone" returns nothing dated 9–19 September. WHO
corroborates the earlier stock independently (*"250 cumulative deaths that had not yet been assigned to a health zone
as of 23 August 2026"*). Because no clearance has been reported and the block grew by 42 in the last three days for
which it was published, the prudent reading is that it is still growing; but this round it is a **data gap, not a
measurement**, and it is listed as an uncertainty (§6.8). These deaths **are already in the national cumulative** —
what is pending is their *health-zone attribution* — so they do not inflate horizon-0 truncation of the national
death count; they are the structural reason the death CDF keeps a heavier far tail than the case CDF.

### 3.3 Confounders: the laboratory contracted while positivity rose; ring opening improved; the alert cascade degraded

*Laboratory throughput and positivity — seven enumerated national days* (`npi_summary.json` line 3226):

| day | Ituri | North Kivu | Haut-Uélé | Tshopo | Bas-Uélé | national samples | national positives |
|---|---|---|---|---|---|---|---|
| 13 Sep | 211 / 44 (20.9%) | 164 / 12 (7.3%) | 9 / 2 (22.2%) | 3 / 0 | — | **387** | **58** |
| 14 Sep | 203 / 57 (28.1%) | 151 / 21 (13.9%) | 45 / 9 (20.0%) | 5 / 0 | 5 / 0 | **409** | **87** |
| 15 Sep | 177 / 35 (19.8%) | 160 / 21 (13.1%) | 13 / 0 | 6 / 1 (16.7%) | 6 / 2 (33.3%) | **362** | **59** |
| 16 Sep | 204 / 41 (20.1%) | 217 / 27 (12.4%) | 16 / 2 (12.5%) | 7 / 1 (14.3%) | 3 / 0 | **447** | **71** |
| 17 Sep | 165 / 37 (22.4%) | 171 / 20 (11.7%) | 21 / 4 (19.0%) | 17 / 5 (29.4%) | 3 / 0 | **377** | **66** |
| 18 Sep | 200 / 46 (23.0%) | 116 / 18 (15.5%) | 34 / 6 (17.6%) | 6 / 3 (50.0%) | 4 / 0 | **360** | **73** |
| 19 Sep | 151 / 38 (25.2%) | 116 / 14 (12.1%) | 19 / 5 (26.3%) | 4 / 1 (25.0%) | 2 / 0 | **292** | **58** |

    cohort-week (14–19 Sep, six days)
    Σ samples   = 409 + 362 + 447 + 377 + 360 + 292 = 2 247   ⇒ mean volume 374.50 / day
    Σ positives =  87 +  59 +  71 +  66 +  73 +  58 =   414
    positivity  = 414 / 2 247 = 18.424%  →  18.42%

    comparator : week 37 — five enumerated days (7, 8, 9, 10, 13 Sep)
        Σ samples 481 + 507 + 496 + 673 + 387 = 2 544 ; Σ positives 71 + 86 + 99 + 80 + 58 = 394
        mean 508.80 / day at 394 / 2 544 = 15.49%
        excluding the one-off 216-sample Haut-Uélé backlog dump of 10 September (measured last round):
            2 328 / 5 = 465.60 / day at 394 / 2 328 = 16.92%

    ⇒ volume  465.60 → 374.50 = −19.6%
       positivity 16.92% → 18.42% = +1.50 points
       positives/day 78.8 → 69.0 = −12.4%

**This is the decisive new confounder.** Sample volume fell ~20% while yield per sample *rose*. Rising positivity on
a shrinking denominator is the standard signature of contracting ascertainment: the tests that were dropped were
disproportionately the low-prior ones, so the marginal true case is now less likely to be swabbed at all. It means the
week's −19.5% fall in confirmations overstates any real fall in incidence, and it is the arithmetic that forces
`π_cases` down from 0.74 to 0.72 (§4.1).

**The laboratory-to-report step still adds no delay.** The day's national positives equal the day's national
confirmations on **all six cohort days**: 87, 59, 71, 66, 73, 58 against stated new cases 87, 59, 71, 66, 73, 58.
WHO 18 adds that diagnostic capacity *"continued to expand and decentralise, from two laboratories at the onset of
the outbreak to **26 active laboratories** — ten primarily using open RT-PCR platforms and 16 primarily using RadiOne
near-point-of-care platforms — providing a reported combined testing capacity of **more than 4 700 samples a day**,
new capacity having been established in Butembo Health Zone with the activation of a Ugandan mobile laboratory"*
(`context_summary.json` line 7970; `npi_summary.json` line 3226). Nominal capacity is therefore
**4 700/day against an actual 374.5/day = 8.0% utilisation**. The binding constraint is unambiguously **upstream of
the laboratory** — in alert verification, specimen collection and transport — which is exactly where the Fataki /
Mandima swab failures and the alert-cascade gaps below sit. That configuration supports a **fast 1–2-week catch-up
once specimens do move** and argues against a long 3–4-week laboratory drag.

*Alert cascade: verification roughly flat, volume up, investigation slipping* (`npi_summary.json` line 753,
`context_summary.json` lines 28133, 27290, 20560, 28798):

| day | alerts | verified | % | validated | investigated | transferred |
|---|---|---|---|---|---|---|
| 14 Sep (Sud-Ubangi silent) | 2 022 | 1 568 | **77.5** | 413 (26.3%) | 408 (98.8%) | 207 |
| 15 Sep | 2 590 | 1 963 | **75.8** | 423 (21.5%) | 423 (100%) | — |
| 16 Sep (Sud-Ubangi silent) | 2 222 | 1 922 | 86.5 | 417 | 417 (100%) | 202 |
| 17 Sep | 2 819 | 2 507 | 88.9 | **1 329** | 1 329 (100%) | 201 |
| 18 Sep (South Kivu silent) | 1 852 | 1 447 | **78.1** | 360 | 360 (100%) | 183 |
| 19 Sep (Sud-Ubangi silent) | 2 399 | 2 132 | 88.9 | 427 | 417 (97.7%) | 179 |

    Σ alerts 13 904 ; Σ verified 11 539 ⇒ mean verification = 11 539 / 13 904 = 82.99%
        (week 37 six days 81.74% ; week 37 full seven days, WHO 18: 82.91% ; week 36: 90.14%)
    unverified stock = 13 904 − 11 539 = 2 365   (week 37 six days: 2 144)   ⇒ +10.3%
    alert volume 11 744 → 13 904 over matched six-day windows                ⇒ +18.4%
    Σ validated 3 369 ⇒ 561.50 / day ; excluding the 17 Sep outlier, 2 040 / 5 = 408.00 / day
        (week 37: 394.83)  ⇒ +3.3% on the outlier-excluded basis

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification over the week            = 2 365 alerts
    validated-suspect rate among alerts (ex-17 Sep) = 2 040 / 11 085 = 18.40%
    ⇒ suspects implicitly pending                 ≈ 2 365 × 0.1840 = 435  ≈ 435 / 408 = 1.07 days of inflow
    positivity among tested suspects              ≈ 18.42% (§ above)
    ⇒ confirmations implicitly pending            ≈ 435 × 0.1842 = 80   = 80 / 414 = 19.3% of the week's
                                                    confirmations   (week 37: 67 / 514 = 13.0%)

i.e. **roughly one-fifth of a week's confirmations is sitting in an unverified-alert queue at the anchor**, half again
as large a share as last week, and it is a queue that historically drains in days (the 1 September contacts-to-follow
hole refilled 99% within 3 days; the 22 August one in 1–5 days — prior rounds). That is the empirical basis for a
large `+1` bar (0.305 for cases) rather than a long `+3`/`+4` drag.

**The 17 September validated-suspect spike, and why it widens the intervals.** INSP records **1 329** validated
suspected cases on 17 September against 413 / 423 / 417 / 360 / 427 on the week's other five days — a
validated-to-verified ratio of 1 329 / 2 507 = **53.0%** against a typical 20–26% — while the laboratory analysed only
**377** samples that day and only **201** suspects were transferred, both entirely normal. Two readings:

    (a) transcription error in the INSP daily table (the alert, verified and transferred columns are all normal);
    (b) a genuine one-day catch-up of alert validation that the sampling/testing step did NOT absorb, leaving
        1 329 − 408 = 921 suspects validated but untested at the anchor
        ⇒ 921 × 0.1842 = 170 pending confirmations = 170 / 414 = 41% of the week's confirmations.

I do not resolve it. Reading (a) leaves the pending pipeline at ≈19% of the week; reading (b) puts it near 40%. The
central estimate uses (a) plus the 4.6% WHO cascade backfill of §3.2; reading (b) is carried in the upper half of the
`+1` and `+2` intervals, which are widened accordingly (case `+1` 90% CI 0.156–0.476, was 0.168–0.470).

**WHO 18 measures the cascade degrading, independently.** For 7–13 September it reports that *"2 720 of the 2 845
validated suspected cases (95.6%) were investigated, **down from 100%** in the preceding period, and that 1 370 of the
suspected cases investigated (**50.4%, down from 53.2%**) were isolated and transferred to treatment centres within
24 hours of investigation, indicating **gaps along the alert-management cascade**"* (`npi_summary.json` line 753). So
about half of investigated suspects take **more than 24 hours** to reach isolation — a directly measured, and
worsening, component of the delay between validation and confirmation.

*Contact follow-up: base up 24%, rate down, and the national indicator back at its threshold*
(`npi_summary.json` line 1690, with denominators; `context_summary.json` line 5291):

| day | seen / to follow | rate |
|---|---|---|
| 14 Sep | 31 389 / 35 158 | 89.3% |
| 15 Sep | 28 065 / 32 094 | 87.4% |
| 16 Sep | 26 181 / 29 873 | 87.6% |
| 17 Sep | 27 842 / 31 902 | 87.2% |
| 18 Sep | 26 803 / 30 541 | 87.8% |
| 19 Sep | 26 319 / 32 958 | **79.9%** |

    mean = (89.3+87.4+87.6+87.2+87.8+79.9)/6 = 519.2 / 6 = 86.53%   (week 37: 87.60% ; week 36: 87.27%)
    mean contacts-to-follow base = (35 158+32 094+29 873+31 902+30 541+32 958)/6 = 192 526 / 6 = 32 087.7
        against week 37's 155 708 / 6 = 25 951.3  ⇒  +23.6%
    WHO 18 corroborates the growth: "the contact-tracing workload increased to an average of 26 373 contacts
        requiring daily follow-up [7–13 Sep] against 24 312 during 31 August – 6 September, while average
        follow-up performance declined slightly"  (context_summary.json line 5291)
    19 September provincial split (context_summary.json line 5291): Sud Ubangi 100% (42/42),
        Bas-Uélé 91.5% (193/211), Tshopo 83.9% (271/323), North Kivu 81.4% (10 567/12 981),
        Ituri 79.2% (13 748/17 365), Haut-Uélé 73.6% (1 498/2 036)
        — sums to 26 319 / 32 958 = 79.9% ✓ — "so the national indicator dropped back to the 80% threshold
        after holding above it through mid-September"

*Ring opening improved sharply — the clearest positive of the week* (`npi_summary.json` lines 12413, 17895, 19096;
`context_summary.json` line 16957):

    Ituri : 21/57 (36.8%) 14 Sep ; 26/42 (61.9%) 15 Sep ; 29/41 (70.7%) 17 Sep ; 61.3% 18 Sep ; 62.0% 19 Sep
            against week 37's aggregate 143 / 426 = 33.57%   ⇒ roughly a doubling of the opening rate
    North Kivu : 29/44 (65.9%) 17 Sep ; 31/40 (77.5%) 18 Sep   (week 37: 63–87%)
    Haut-Uélé : 6/9 (66.7%) 15 Sep ; 12/12 (100%) 16 Sep ; 6/6 (100%) 18 Sep
    Bas-Uélé : 2/2 (100%) on 15, 16 and 19 Sep, but no household or health facility decontaminated on 19 Sep
               for lack of WASH kits

*Post-mortem ascertainment: Ituri up slightly, North Kivu near-complete, but the death weight moved back to Ituri*
(`npi_summary.json` lines 2488 and 12956; `context_summary.json` lines 13234, 14442):

| day | Ituri death alerts | burials | swabbed | North Kivu |
|---|---|---|---|---|
| 14 Sep | 79 | 61 (77.2%) | 54 of 65 (83.1%) | — |
| 15 Sep | 83 | 66 of 75 (88.0%) | 61 of 66 (92.4%); **10 bodies unswabbed at Fataki and Mandima** for lack of inputs and teams and family refusal | 58 alerts, 61 burials, **58 swabbed (100%)** |
| 16 Sep | *(not published)* | — | — | 56 alerts, 51 burials, **56 swabbed (100%)** |
| 17 Sep | *(not published)* | — | — | 61 alerts, 58 burials, **60 swabbed (98.4%)**; one failure at Katwa (community resistance, Vihole) |
| 18 Sep | 104 | 80 (76.9%) | 69 of 80 (86.3%) | 53 burials, **42 of 44 bodies swabbed (95.5%)** |
| 19 Sep | 99 (incl. 9 carried over) | 81 of 97 (82.0%) | 67 of 79; **12 (15.2%) not swabbed** | — |

    Ituri swab coverage (four published days) = (54+61+69+67) / (79+83+104+99) = 251 / 365 = 68.77%
        (week 37: 356 / 532 = 66.92%)   ⇒ +1.85 points
    North Kivu swab coverage (four published days) = (58+56+60+42) / (58+56+61+44) = 216 / 219 = 98.6%
        ⇒ take 0.98   (week 37: 97.0%)

    death-weighted national post-mortem coverage, using the cohort week's death shares (§2c)
        Ituri 120/189 = 0.635 ; North Kivu 53/189 = 0.280 ; others 16/189 = 0.085
        = 0.635 × 0.6877 + 0.280 × 0.98 + 0.085 × 0.60
        = 0.43669 + 0.27440 + 0.05100 = 0.76209  →  0.762     (week 37: 0.793)   ⇒ −3.1 points

The fall is *compositional*, not operational: both provinces improved, but the share of deaths occurring in Ituri
(68.8% coverage) rose from 53.4% to 63.5% while North Kivu's (98% coverage) fell from 42.2% to 28.0%.

*Other reporting gaps in the cohort week*: **Sud-Ubangi transmitted no alert data on 14, 16 and 19 September**, all
its alert indicators carried as "not available" (`context_summary.json` lines 27290, 28798), and its contact
follow-up stood at **41.0% on every one of the six days**; **South Kivu transmitted no alert data at all for
18 September**, being absent from that day's provincial alert table (line 20560), and its point-of-entry reporting
completeness was **stuck at 55.5–55.6%** through 18 September, "the largest completeness gap nationally" (line 28205);
national point-of-entry reporting completeness was **88.9% (104 of 117)** on 13 September with Haut-Uélé at 54.5% and
only 18 of Tshopo's 30 planned points of control activated, and INSP flagged "a weak encoding of alerts in the DHIS2
Tracker" (line 6000); Ituri's community-engagement pillar reported from only **8 of 28 health zones (29%) on
17 September** and 11 of 28 (39%) on 18 September (line 18143); INSP listed a strike of the Nizi decontamination teams
over non-payment on 14 September and "a demotivation of the response actors" on 16 September, and a continuing strike
at three Ituri points of control (Nzebi, Galay, Base Yedi) on 13 September (line 15081); nine bodies were left
unswabbed in Ituri on 13 September for want of decontamination teams and mobility (line 8339).

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation, from the CSV for 13–16 September and from `pharma_summary.json` line 1097 /
`npi_summary.json` line 5345 for 17–19 September (the CSV cells are blank there, §2e):

| day | national | provincial split |
|---|---|---|
| 14 Sep | **938** (CSV) | Ituri 485, NK 348, HU 76, Tshopo 6, SK 16, Bas-Uélé 7 ⇒ 938 ✓ |
| 15 Sep | **930** (CSV) | Ituri 461, NK 373, HU 63, Tshopo 6, SK 16, Bas-Uélé 11 ⇒ 930 ✓ |
| 16 Sep | **905** (CSV = GitHub `latest_value`) | Ituri 442, NK 376, HU 62, Tshopo 7, SK 13, Bas-Uélé 5 ⇒ 905 ✓ |
| 17 Sep | **≈926** (provincial sum + Bas-Uélé interpolated) | Ituri 430, NK 403, HU 61, Tshopo 12, SK 13 ⇒ 919, + Bas-Uélé ≈7 |
| 18 Sep | **909** (narrative) | Ituri 434, NK 392, HU 63, Tshopo 10, Bas-Uélé 10 ⇒ 909 ✓ |
| 19 Sep | **886** (narrative) | Ituri 439, NK 376, HU 60, Tshopo 11 ⇒ 886 ✓ |

Suspect-only stock, using the suspect shares measured in mid-August and carried since (Ituri **0.60**, North Kivu
**0.82**, Haut-Uélé **0.32**, Tshopo 0.60, South Kivu / Bas-Uélé ≈ **0.90**):

    14 Sep : 485×.60=291.0 + 348×.82=285.4 + 76×.32=24.3 + 6×.60=3.6 + 16×.90=14.4 + 7×.90=6.3   = 625.0  (66.63%)
    15 Sep : 461×.60=276.6 + 373×.82=305.9 + 63×.32=20.2 + 6×.60=3.6 + 16×.90=14.4 + 11×.90=9.9  = 630.6  (67.81%)
    16 Sep : 442×.60=265.2 + 376×.82=308.3 + 62×.32=19.8 + 7×.60=4.2 + 13×.90=11.7 + 5×.90=4.5   = 613.7  (67.81%)
    17 Sep : 430×.60=258.0 + 403×.82=330.5 + 61×.32=19.5 + 12×.60=7.2 + 13×.90=11.7 + 7×.90=6.3  = 633.2  (68.38%)
    18 Sep : 434×.60=260.4 + 392×.82=321.4 + 63×.32=20.2 + 10×.60=6.0 + 10×.90=9.0               = 617.0  (67.88%)
    19 Sep : 439×.60=263.4 + 376×.82=308.3 + 60×.32=19.2 + 11×.60=6.6                            = 597.5  (67.44%)

    mean suspect stock over the six cohort days = (625.0+630.6+613.7+633.2+617.0+597.5)/6 = 3 717.0 / 6 = 619.50
    mean daily inflow (validated suspects, 17 Sep outlier excluded, §3.3)                        = 408.00

    mean residence = 619.50 / 408.00 = 1.5184 d
    ⇒ take **1.52 d**       (prior rounds 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → **1.52**)

**The lab/isolation leg lengthened by 0.08 d**: the stock rose 9.4% (566.2 → 619.5) while the inflow rose only 3.3%
(394.8 → 408.0). Sanity check on the inflow: the laboratory analysed 374.5 samples/day against 408 validated
suspects/day — consistent within 8% (some suspects are not sampled, some samples are re-samples), which is itself the
reason the 561.5/day figure that includes 17 September is rejected as the service rate. Honest range **1.45–1.65 d**
(the upper end takes laboratory throughput, 619.5/374.5 = 1.65 d, as the effective service rate).

North Kivu's structural stress persists but eased: over-saturation at 145.6% on 14 September with no bed available in
the Butembo and Katwa treatment/transit centres, then 94.7%, 96.9%, 95.2%, 98.2% and 95.6% occupancy of the
228 standards-compliant beds on 15–19 September, with **42–46% of the province's patients cared for outside the
dedicated structures** (376 of 376 vs 218 standardised on 19 Sep) (`pharma_summary.json` line 1097;
`context_summary.json` line 12675). Ituri ran 42.4–47.8% of 1 015 beds throughout.

### 3.5 Right-truncation flags, explicit

- **WHO 18's own interpretation of the current period** (`context_summary.json` line 20207): *"the outbreak remains
  uncontrolled and increasingly heterogeneous: the modest national decline over the most recent 21 days (24 August –
  13 September 2026) against the preceding period — cases down 6.1% and deaths down 14.7% — masks a pronounced
  geographic redistribution of transmission, Ituri declining by 25.0% in cases and 29.9% in deaths and Haut-Uélé by
  16.7% in cases, while North Kivu intensifies rapidly, Tshopo shows renewed activity from a low baseline and the
  outbreak continues to expand geographically."* WHO 18's standing risk statement (line 10466) keeps the risk of
  further spread inside DRC "very high", citing *"sustained transmission, continued geographic expansion, high
  mortality, population mobility, insecurity"*.
- **WHO 18 documents health-zone churn in both directions.** Ituri's relative contribution "continues to decline"
  (78% of national cases); within Ituri, Rwampara fell from 258 to 106 cases (−58.9%) and Bunia from 384 to 285
  (−25.8%) between the consecutive 21-day periods, while Mongbwalu rose 50 → 61 (+22%); North Kivu shows
  "broad-based intensification" with Butembo 51 → 101 (+98%) and Beni 53 → 111 (+109%), **Goma the only North Kivu
  zone with no case in 21 days** and Miti-Murhesa the only such zone in South Kivu, where "no recent transmission is
  evident".
- **The seventh province is still barely reporting.** Sud-Ubangi (Bulu health zone, first confirmed 10 September) is
  named by WHO 18 as *"the latest affected health zone and the first in a seventh province, which borders the Central
  African Republic and the Republic of the Congo … continued geographic expansion that heightens concern about
  further spread towards international borders"* (`spread_summary.json` line 18210). It transmitted **no alert data on
  14, 16 or 19 September**, and three samples taken there on 15 September were still awaiting results at the anchor.
  WHO's standing judgement (14 June, unretracted) is that case identification in newly reporting health zones *"may
  reflect previously undetected transmission rather than recent introduction"*.
- INSP's standing footnote — *"the fluctuations of an epidemic curve showing sustained transmission … must be
  interpreted with caution because of **notification delays and the progressive consolidation of the data**"* — with
  the companion statements that *"the most recent period of the curve is explicitly flagged as potentially
  incomplete"* and the symptom-onset curve is *"again being shaded as potentially incomplete"* (line 4397).
- **Onset-date completeness of the curve, unchanged and still the newest reading:** **2 567 / 3 360 = 76.4%** at
  27 July and **3 066 / 3 874 = 79.1%** at 3 August (line 4397). Roughly **one confirmed case in five still never
  acquires an onset date**. The mortality pyramid stood at **864 of the confirmed deaths (58.1% of the 1 487 at
  27 July)** — the structural reason death *attribution* drags behind death *confirmation*.
- **Health-worker burden frozen.** WHO 18 *"records the same occupational burden as the previous week — 167 confirmed
  infections and 47 deaths among health-care workers"* (`context_summary.json` line 557), i.e. an entire sub-indicator
  unchanged across a week in which 572 cases were notified. Either genuinely no health-worker infection occurred, or
  that stratum is lagging — a small but direct illustration of within-report incompleteness.

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the six observed cohort days = 189 / 414 = 0.4565   (week 37 six days 0.4844)
    incremental CFR on full weeks : 53.6% (w/e 23 Aug) → 52.3% → 47.1% → 49.7% (w/e 13 Sep) → ≈47.0% (w/e 20 Sep)
    cumulative CFR : 48.26% (12 Sep) → 48.36% (3 510/7 258, 13 Sep) → 48.21% (3 699/7 672, 19 Sep) — easing

Community-death share of confirmed deaths, national, 14–19 September (§2c):

    community : 26 + 16 + 18 + 16 + 25 + 13 = 114
    total     : 35 + 32 + 28 + 34 + 37 + 23 = 189
    share     : 114 / 189 = 0.6032  ⇒ take **0.603**   (prior rounds 0.683 → 0.68 → 0.62 → 0.59 → 0.63 → 0.76)

The share fell 8.0 points — and unlike last round this happened while post-mortem ascertainment *also* fell
(death-weighted coverage 0.793 → 0.762, §3.3), so part of the shift may be community deaths being missed rather than
not occurring. That consideration is what stops `π_deaths` from rising:

    community deaths / day (six-day windows) : week 37  170/6 = 28.3  →  week 38  114/6 = 19.0   (−32.9%)
    intra-CTE deaths / day                   : week 37   79/6 = 13.2  →  week 38   75/6 = 12.5   (−5.3%)
    recoveries / day                         : week 37 (4 obs. days) 27.0 → week 38 (13→16 Sep,
                                               1 798 − 1 726 = 72 over 3 days) 24.0   (−11.1%)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds):

    post-mortem-confirmed (community deaths)         : 114 / 414 = 0.2754   (prior round 0.3307)
    confirmed alive, then died in a treatment centre :  75 / 414 = 0.1812   (prior round 0.1537)
    confirmed alive and surviving                    : 225 / 414 = 0.5435   (prior round 0.5156)
                                                       (0.2754 + 0.1812 + 0.5435 = 1.0001 ✓, rounding)

Weight moved out of the longest (post-mortem) pathway into both shorter ones, which *shortens* the average case
pathway even though both the laboratory and the death→swab legs lengthened.

Legs, all traceable in-repo:

- **onset → death: median 8 days** — WHO, still the newest such figure in the repo (`context_summary.json`
  line 22926): *"a median interval of eight days from symptom onset to death, with almost half of deaths occurring
  within the first week of illness."*
- **death → swab ≈ 1.16 d**, a *death-weighted provincial blend* (Ituri 120 deaths = 63.5%, North Kivu 53 = 28.0%,
  others 16 = 8.5%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d, so
  slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.6877 : 1.4 − 1.3746×(0.6877 − 0.549) = 1.4 − 0.1907 = 1.209 d
      North Kivu , coverage 0.980  : 1.4 − 1.3746×(0.980 − 0.549)  = 1.4 − 0.5925 = 0.808 → floored at 0.90 d
                                     (outside the calibration range; a same-day-plus-transport floor)
      others     , coverage ≈0.60  : 1.4 − 1.3746×0.051 = 1.330 d
      blend : 0.635×1.209 + 0.280×0.90 + 0.085×1.330 = 0.7677 + 0.2520 + 0.1131 = 1.133 d
      ⇒ take **1.16 d** (nudged up 0.03 for the North Kivu extrapolation, as last round)   [prior round 1.13 d]

- **swab → national report = 1.52 d** (§3.4).
- **contact-derived detection share ≈ 0.24**, **held unchanged**. For: Ituri ring opening roughly doubled (33.6% →
  ~58% mean), Haut-Uélé and Bas-Uélé at 100% on several days, the contacts-to-follow base up 23.6%, WHO 18's
  26-laboratory network. Against: contact follow-up mean down to 86.53% with **79.9% on 19 September** and the
  national indicator "back at the 80% threshold"; WHO 18 measuring validated-suspect investigation down from 100% to
  95.6% and 24-hour isolation down from 53.2% to 50.4%; Sud-Ubangi at 41.0% follow-up and silent on alerts on three
  days; and Africa CDC's standing cumulative linkage estimate of 15–20% with *"transmission largely occurring outside
  known contact chains."* The two sides are close enough that holding is the honest call.

Weighted mean occurrence(onset) → national-report for **cases** (the contact-derived and late-presenter legs each
embed the lab leg, so both lengthen by the +0.08 d of §3.4: 4.17 → 4.25 and 8.545 → 8.625):

    0.2754 × 10.68 d  (community death: 8.0 onset→death + 1.16 to swab + 1.52 lab)     = 2.9413
  + 0.1812 ×  8.25 d  (late admission ≈ 6.73 d after onset, + 1.52 lab)                = 1.4949
  + 0.5435 ×  7.575 d (0.24 × 4.25 contact-derived + 0.76 × 8.625 late presenter)      = 4.1170
  = **8.55 days**       (prior round 8.62 d)

Decomposition of the −0.07 d: longer lab leg (+0.08 d at weight ≈1 ⇒ +0.080); longer death→swab leg
(+0.03 × 0.275 ⇒ +0.008); **post-mortem weight down 0.0553 at ≈2.1 d above the mean ⇒ −0.116**; in-facility weight up
0.0275 at ≈−0.3 d relative to the surviving pathway ⇒ ≈ −0.008 net once the surviving weight also rises. Sum
≈ −0.036 … −0.07; the exact weighted sum above is 8.5532, so 8.62 − 0.07 = 8.55 ✓.

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~60% of them, and near-simultaneous
for the treatment-centre fraction:

    core mean = 0.603 × (1.16 swab + 1.52 lab + 1.0 provincial aggregation) + 0.397 × 1.72
              = 0.603 × 3.68 + 0.397 × 1.72 = 2.2190 + 0.6828 = **2.90 d**   (prior round 2.98 d)

That 2.90 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used in
the last three rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.10 d** (prior round
4.18 d). The shortening is driven entirely by the mix (community share 0.683 → 0.603; 40% of deaths now occur inside
treatment centres where they are known at once) and is partly offset by the longer swab and laboratory legs. The far
tail stays heavy: **death-weighted swab coverage fell 0.793 → 0.762**; 10 bodies were left unswabbed at Fataki and
Mandima on 15 September for want of inputs and teams and through family refusal, 11 of 80 in Ituri on 18 September and
12 of 79 (15.2%) on 19 September; the Ituri health-zone allocation block stood at 408 with zero clearance when it was
last published and has not been enumerated since; the mortality pyramid stands at 58.1% against 79.1% for the onset
curve; and the historical record contains 174 retrospective deaths in w/e 26 Jul, +15 late on 8 August, nine North
Kivu deaths *"attached retrospectively"* and 45 previously un-notified community deaths surfacing in a single
Mongbwalu-area record review.

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 / 0.4 — in force, as in the last two rounds.** The anchor (Sat 19 Sep)
falls one day short of the cohort week-end (Sun 20 Sep), so "this week's report" is ambiguous:

- **A — anchor-limited, weight 0.6** (what the repo actually holds): cut-offs **19, 26 Sep, 3, 10, 17 Oct**.
  Sunday 20 September has had *no* reporting opportunity at all, so `F(−1) = 0` for it.
- **B — week-end convention, weight 0.4** (the week's report deemed to close on Sunday 20 September, which INSP will
  publish on 21 September as N°129): cut-offs **20, 27 Sep, 4, 11, 18 Oct**.

Days available (occurrence day → days to each cut-off):

| occurrence day | A: h=0 | A:+1 | A:+2 | A:+3 | A:+4 | | B: h=0 | B:+1 | B:+2 | B:+3 | B:+4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 14 Sep | 5 | 12 | 19 | 26 | 33 | | 6 | 13 | 20 | 27 | 34 |
| Tue 15 Sep | 4 | 11 | 18 | 25 | 32 | | 5 | 12 | 19 | 26 | 33 |
| Wed 16 Sep | 3 | 10 | 17 | 24 | 31 | | 4 | 11 | 18 | 25 | 32 |
| Thu 17 Sep | 2 | 9 | 16 | 23 | 30 | | 3 | 10 | 17 | 24 | 31 |
| Fri 18 Sep | 1 | 8 | 15 | 22 | 29 | | 2 | 9 | 16 | 23 | 30 |
| Sat 19 Sep | 0 | 7 | 14 | 21 | 28 | | 1 | 8 | 15 | 22 | 29 |
| Sun 20 Sep | −1 | 6 | 13 | 20 | 27 | | 0 | 7 | 14 | 21 | 28 |

The `horizon_week_ending` recorded in the CSV is always `current_week_ending + 7k` (27 Sep, 4, 11, 18 Oct), i.e. the
convention-B calendar; convention A shifts the *evaluation* cut-off one day earlier within each of those weeks.

**Within-week occurrence weights — uniform again.** The INSP week-on-week case ratio is **0.8217** (like-for-like
six-day, 0.8054) while WHO 18's 21-day comparison gives a weekly equivalent of **0.9794**, and §3.3 shows a ~20% fall
in testing volume over the same interval that contaminates the INSP figure. Uniform weights are the neutral
compromise and import no growth assumption:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

With uniform weights the weighted sum is just the arithmetic mean of the seven `F` values.

**`π`.** `π_cases = 0.72` (**down two points** from 0.74) and `π_deaths = 0.85` (**down one point** from 0.86).

`π_cases` is cut because the testing arithmetic turned decisively negative and outweighs a strong set of positives:

- For: **WHO 18 reproducing INSP's 21-day case and death changes to the first decimal and its week-37 alert dailies
  exactly** (§3.2), which removes any "silent backlog accruing behind the aggregate" worry; **zero retrospective
  additions on both metrics on all seven days** (ninth consecutive week on cases) and no cohort-week report
  superseded; the diagnostic network expanded **19 → 26 active laboratories** with >4 700 samples/day nominal
  capacity and a Ugandan mobile laboratory activated at Butembo; the day's laboratory positives equalling the day's
  national confirmations on **all six** enumerated days; **Ituri ring opening roughly doubling** to ~58% and
  Haut-Uélé/Bas-Uélé reaching 100% on several days; the contacts-to-follow base up **23.6%**; and **no new health
  zone** entering the outbreak for the first time in the series.
- Against: **national sample volume −19.6% (465.6 → 374.5/day) with positivity up 16.92% → 18.42%** — ascertainment
  contracting, and actual throughput only **8.0% of the 4 700/day nominal capacity**, so the constraint is upstream
  and unrelieved by the new laboratories; the **unverified-alert stock up 10.3% to 2 365** with 75.8% and 77.5%
  verification days, sizing an implied queue of **≈80 confirmations = 19.3% of the week's total** (was 13.0%);
  **WHO 18 measuring validated-suspect investigation down 100% → 95.6% and 24-hour isolation down 53.2% → 50.4%,
  "indicating gaps along the alert-management cascade"**; the **unexplained 1 329 validated suspects on 17 September**
  against 377 samples analysed; contact follow-up down to 86.53% with **79.9% on 19 September**; **Sud-Ubangi silent
  on alerts on three of six days** and at 41.0% contact follow-up throughout; South Kivu silent on 18 September and
  its point-of-entry completeness stuck at 55.6%; Ituri's community-engagement pillar reporting from 8 of 28 health
  zones (29%) on 17 September; strikes over non-payment at Nizi and at three Ituri points of control; and onset-date
  completeness still 79.1%.

`π_deaths` is cut one point on the death-weighted post-mortem swab coverage, which fell compositionally:

    Ituri 120 deaths (63.5%) at 68.77% coverage ; North Kivu 53 (28.0%) at ≈98.0% ; others 16 (8.5%) at ≈60%
    death-weighted national coverage = 0.635×0.688 + 0.280×0.980 + 0.085×0.60 = 0.437 + 0.274 + 0.051 = 0.762
    (week 37: 0.793 ; week 36: 0.751)

reinforced by the 32.9% fall in community deaths per day at a time when post-mortem coverage was *also* falling —
which is at least as consistent with community deaths being missed as with fewer occurring — and offset only partly by
the higher intra-CTE share (0.397 vs 0.317), which is ascertained at once.

Implied true CFR = 48.21% × 0.72 / 0.85 = **40.8%** (prior rounds 41.5%, 41.5%, 41.5%, 42.0%, 41.9%, 40.8%). INSP's
own reading — high lethality *"compatible with late detection of cases and under-notification of less severe forms"* —
is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.55 d, `π = 0.72`** (the prior round's CDF time-scaled by 8.55/8.62 = 0.99188, which
preserves its shape; the far tail is set to F(34) = 0.969, a hair below last round's 0.970 to admit the 4.6% alert-
cascade backfill WHO 18 measured, §3.2):
F(0)=.012 F(1)=.033 F(2)=.071 F(3)=.128 F(4)=.187 F(5)=.247 F(6)=.316 F(7)=.389 F(8)=.464 F(9)=.529 F(10)=.589
F(11)=.640 F(12)=.684 F(13)=.722 F(14)=.754 F(15)=.783 F(16)=.808 F(17)=.830 F(18)=.848 F(19)=.864 F(20)=.879
F(21)=.892 F(22)=.904 F(23)=.913 F(24)=.922 F(25)=.929 F(26)=.936 F(27)=.943 F(28)=.948 F(29)=.953 F(30)=.957
F(31)=.960 F(32)=.963 F(33)=.966 F(34)=.969.
(Median: 8 + (.500 − .464)/(.529 − .464) = 8 + .036/.065 = **8.554 d** ✓; unimodal density, mode at d = 8, peak
increment .075.)

**Death CDF (DRC), median 4.10 d, `π = 0.85`, far tail held at F(34) = .960** (prior CDF time-scaled by
4.10/4.179 = 0.98110, i.e. *compressed*, with the last four points smoothed to land on .960):
F(0)=.043 F(1)=.142 F(2)=.269 F(3)=.388 F(4)=.493 F(5)=.560 F(6)=.616 F(7)=.662 F(8)=.700 F(9)=.733 F(10)=.760
F(11)=.783 F(12)=.804 F(13)=.822 F(14)=.837 F(15)=.851 F(16)=.864 F(17)=.875 F(18)=.885 F(19)=.894 F(20)=.901
F(21)=.908 F(22)=.914 F(23)=.921 F(24)=.927 F(25)=.932 F(26)=.936 F(27)=.940 F(28)=.944 F(29)=.947 F(30)=.950
F(31)=.953 F(32)=.956 F(33)=.958 F(34)=.960.
(Median: 4 + (.500 − .493)/(.560 − .493) = 4 + .007/.067 = **4.104 d** ✓; mode at d = 2, peak increment .127;
F(34) = .960 against .969 for cases — the deliberately heavier far tail forced by the stalled health-zone allocation
and the falling post-mortem coverage, held rather than eased because the allocation series has gone dark, §3.2.)

### 4.2 Worked arithmetic — DRC cases

Convention **A** (cut-offs 19, 26 Sep, 3, 10, 17 Oct; Sunday 20 Sep contributes F = 0 at h = 0):

    h=0 (d = 5,4,3,2,1,0,−1) : .247+.187+.128+.071+.033+.012+0     = 0.678 ⇒ 0.0968571
    +1  (d = 12…6)           : .684+.640+.589+.529+.464+.389+.316  = 3.611 ⇒ 0.5158571
    +2  (d = 19…13)          : .864+.848+.830+.808+.783+.754+.722  = 5.609 ⇒ 0.8012857
    +3  (d = 26…20)          : .936+.929+.922+.913+.904+.892+.879  = 6.375 ⇒ 0.9107143
    +4  (d = 33…27)          : .966+.963+.960+.957+.953+.948+.943  = 6.690 ⇒ 0.9557143

Convention **B** (cut-offs 20, 27 Sep, 4, 11, 18 Oct):

    h=0 (d = 6…0)            : .316+.247+.187+.128+.071+.033+.012  = 0.994 ⇒ 0.1420000
    +1  (d = 13…7)           : .722+.684+.640+.589+.529+.464+.389  = 4.017 ⇒ 0.5738571
    +2  (d = 20…14)          : .879+.864+.848+.830+.808+.783+.754  = 5.766 ⇒ 0.8237143
    +3  (d = 27…21)          : .943+.936+.929+.922+.913+.904+.892  = 6.439 ⇒ 0.9198571
    +4  (d = 34…28)          : .969+.966+.963+.960+.957+.953+.948  = 6.716 ⇒ 0.9594286

Blend 0.6 A + 0.4 B:

    h=0 : 0.6×0.0968571 + 0.4×0.1420000 = 0.0581143 + 0.0568000 = 0.1149143
    +1  : 0.6×0.5158571 + 0.4×0.5738571 = 0.3095143 + 0.2295429 = 0.5390572
    +2  : 0.6×0.8012857 + 0.4×0.8237143 = 0.4807714 + 0.3294857 = 0.8102571
    +3  : 0.6×0.9107143 + 0.4×0.9198571 = 0.5464286 + 0.3679429 = 0.9143715
    +4  : 0.6×0.9557143 + 0.4×0.9594286 = 0.5734286 + 0.3837714 = 0.9572000

Multiply by `π = 0.72` to get cumulative completeness of the cohort:

    h=0 : 0.1149143 × .72 = 0.0827383  ⇒ unreported = 1 − 0.0827 = **0.917**
    +1  : 0.5390572 × .72 = 0.3881212
    +2  : 0.8102571 × .72 = 0.5833851
    +3  : 0.9143715 × .72 = 0.6583475
    +4  : 0.9572000 × .72 = 0.6891840

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3881212 − 0.0827383 = 0.3053829 → **0.305**
    +2 : 0.5833851 − 0.3881212 = 0.1952639 → **0.195**
    +3 : 0.6583475 − 0.5833851 = 0.0749624 → **0.075**
    +4 : 0.6891840 − 0.6583475 = 0.0308365 → **0.031**
    Σ late = 0.606 ; residual at +4 = 0.917 − 0.606 = **0.311**
    (model value 1 − 0.6891840 = 0.3108; the CSV carries the coherent chain)

Of the 0.311: `1 − π = 0.280` is the permanent component and ≈**0.031** is still in the pipeline beyond four weeks.

**Convention decomposition of the headline.** On convention B alone the horizon-0 figure would be
1 − 0.72 × 0.1420000 = **0.898** (last round's convention-B figure 0.896); on convention A alone it is
1 − 0.72 × 0.0968571 = **0.930**. All three of the last rounds sit on the same 0.6/0.4 blend with a one-day-short
anchor, so the headline 0.916 → 0.917 is a genuinely like-for-like comparison: **case-side reporting completeness of
the newest cohort is essentially unchanged week on week**, the shorter case median (8.62 → 8.55 d, which would have
*improved* completeness) being cancelled by the two-point cut in `π`.

### 4.3 Worked arithmetic — DRC deaths

Convention **A**:

    h=0 (d = 5…0, −1) : .560+.493+.388+.269+.142+.043+0     = 1.895 ⇒ 0.2707143
    +1  (d = 12…6)    : .804+.783+.760+.733+.700+.662+.616  = 5.058 ⇒ 0.7225714
    +2  (d = 19…13)   : .894+.885+.875+.864+.851+.837+.822  = 6.028 ⇒ 0.8611429
    +3  (d = 26…20)   : .936+.932+.927+.921+.914+.908+.901  = 6.439 ⇒ 0.9198571
    +4  (d = 33…27)   : .958+.956+.953+.950+.947+.944+.940  = 6.648 ⇒ 0.9497143

Convention **B**:

    h=0 (d = 6…0)     : .616+.560+.493+.388+.269+.142+.043  = 2.511 ⇒ 0.3587143
    +1  (d = 13…7)    : .822+.804+.783+.760+.733+.700+.662  = 5.264 ⇒ 0.7520000
    +2  (d = 20…14)   : .901+.894+.885+.875+.864+.851+.837  = 6.107 ⇒ 0.8724286
    +3  (d = 27…21)   : .940+.936+.932+.927+.921+.914+.908  = 6.478 ⇒ 0.9254286
    +4  (d = 34…28)   : .960+.958+.956+.953+.950+.947+.944  = 6.668 ⇒ 0.9525714

Blend 0.6 A + 0.4 B, then × `π = 0.85`:

    h=0 : 0.6×0.2707143 + 0.4×0.3587143 = 0.3059143 → ×.85 = 0.2600272 ⇒ unreported = **0.740**
    +1  : 0.6×0.7225714 + 0.4×0.7520000 = 0.7343429 → ×.85 = 0.6241915
    +2  : 0.6×0.8611429 + 0.4×0.8724286 = 0.8656571 → ×.85 = 0.7358085
    +3  : 0.6×0.9198571 + 0.4×0.9254286 = 0.9220857 → ×.85 = 0.7837728
    +4  : 0.6×0.9497143 + 0.4×0.9525714 = 0.9508572 → ×.85 = 0.8082286

    late : +1 0.6241915 − 0.2600272 = 0.3641643 → **0.364**
           +2 0.7358085 − 0.6241915 = 0.1116170 → **0.112**
           +3 0.7837728 − 0.7358085 = 0.0479643 → **0.048**
           +4 0.8082286 − 0.7837728 = 0.0244558 → **0.024**
    Σ late = 0.548 ; residual at +4 = 0.740 − 0.548 = **0.192**
    (model value 1 − 0.8082286 = 0.1918; the CSV carries the coherent chain, 0.192)

Of the 0.192: 0.150 permanent (`1 − π`) + ≈**0.042** slow pipeline.
Convention decomposition: B alone gives 1 − 0.85 × 0.3587143 = **0.695** (last round's B-alone 0.695); A alone gives
1 − 0.85 × 0.2707143 = **0.770**. **Death-side completeness of the newest cohort is exactly flat week on week**, the
shorter death median (4.18 → 4.10 d) cancelling the one-point cut in `π_deaths`.

### 4.4 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.740) than for cases (0.917) because for ~60% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.52-day laboratory leg) and for the other ~40% the
death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom
onset, ~8.6 days before it reaches the national count. But *relative to what is still missing*, death attribution
still drags longer: once the permanent floor is removed, **0.042 of the 0.192 death residual (22%)** is live pipeline
against **0.031 of the 0.311 case residual (10%)**, and the death CDF reaches only 0.960 at 34 days against 0.969 for
cases. The forcing evidence is the last published state of the Ituri allocation block (**408 unallocated
treatment-centre deaths, zero clearance, +42 in three days**, with no enumeration since), the Fataki/Mandima swab
failures on 15 September and 12 unswabbed Ituri bodies (15.2%) on 19 September, the death-weighted swab coverage
falling 0.793 → 0.762, and a mortality pyramid 58.1% complete against 79.1% for the onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.083, 0.305, 0.195, 0.075, 0.031, ≈0.031 beyond)`; `Σ q = 0.720 = π` ✓,
with `1 − π = 0.280` never reported. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the
true series, and `Report_t ≈ 470` (§3.1, six observed days plus the projected Sunday).

    g = 0.8217 (INSP week-on-week, §3.1):
        Σ q_k g^−k = 0.083 + 0.305(1.21699) + 0.195(1.48107) + 0.075(1.80248) + 0.031(2.19360) + 0.031(2.66948)
                   = 0.083 + 0.37118 + 0.28881 + 0.13519 + 0.06800 + 0.08275 = 1.02893
        ⇒ N_cases ≈ 470 / 1.0289 = 457

    g = 0.9794 (WHO 18's −6.1% over 21 days ⇒ 0.939^(1/3)):
        Σ q_k g^−k = 0.083 + 0.305(1.02103) + 0.195(1.04251) + 0.075(1.06444) + 0.031(1.08683) + 0.031(1.10969)
                   = 0.083 + 0.31142 + 0.20329 + 0.07983 + 0.03369 + 0.03440 = 0.74563
        ⇒ N_cases ≈ 470 / 0.7456 = 630

    geometric-mean g = √(0.8217 × 0.9794) = 0.8970 :
        Σ q_k g^−k = 0.083 + 0.34001 + 0.24234 + 0.10390 + 0.04788 + 0.05337 = 0.87050
        ⇒ N_cases ≈ 470 / 0.8705 = 540

    ⇒ central **N_cases(14–20 Sep) ≈ 540**, plausible range **455–630** — much *wider* than last round, because the
      two growth signals have diverged sharply again (0.8217 vs 0.9794, against 1.0034 vs 0.9820 last round), and
      the divergence is itself the testing-contraction story of §3.3.

| DRC cases | fraction | ≈ count (N ≈ 540) |
|---|---|---|
| in this week's report | 0.083 | ~45 |
| late at +1 (w/e 27 Sep) | 0.305 | ~165 |
| late at +2 (w/e 4 Oct) | 0.195 | ~105 |
| late at +3 (w/e 11 Oct) | 0.075 | ~41 |
| late at +4 (w/e 18 Oct) | 0.031 | ~17 |
| **still missing after +4** | **0.311** | **~168** (~151 permanent + ~17 pipeline) |

Sum check: 45 + 165 + 105 + 41 + 17 + 168 = 541 ≈ 540 ✓. Note the week's *report* carried ~470 confirmations while
only ~45 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That
is the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.260, 0.364, 0.112, 0.048, 0.024, ≈0.042 beyond)`; `Σ q = 0.850 = π` ✓. `Report_t ≈ 221`.

    g = 0.7782 (INSP week-on-week): Σ q_k g^−k = 0.260 + 0.46775 + 0.18494 + 0.10185 + 0.06544 + 0.14717 = 1.22715
        ⇒ N ≈ 221 / 1.2271 = 180
    g = 0.9484 (WHO 18's −14.7% over 21 days ⇒ 0.853^(1/3)):
        Σ q_k g^−k = 0.260 + 0.38380 + 0.12452 + 0.05627 + 0.02967 + 0.05474 = 0.90900
        ⇒ N ≈ 221 / 0.9090 = 243
    geometric-mean g = √(0.7782 × 0.9484) = 0.8591 : Σ = 1.04498 ⇒ N ≈ 221 / 1.0450 = 211
    Cross-check via the ascertainment-corrected CFR: 40.8% applied to a cohort roughly one week earlier
    (week 37 re-solved with this round's q and g_geo: 572 / 0.8705 ≈ 657) gives 0.408 × 657 ≈ 268.
    Take **N_deaths ≈ 225 (range 180–270)**.

Then on-time ~59; late +1 ~82, +2 ~25, +3 ~11, +4 ~5 (~123 late in total); still missing after +4 ~43
(~34 permanent + ~9 pipeline). Sum check: 59 + 82 + 25 + 11 + 5 + 43 = 225 ✓.

**Note against the prior round.** Last week's file gave a central `N_cases(7–13 Sep) ≈ 785` (range 770–800) from a
projected 588 notifications. The week actually closed at **572** notifications (the Sunday projection was 2.8% high),
and re-solving it with this round's `q` and `g_geo = 0.8970` gives 572 / 0.8705 ≈ **657** — so the prior central
estimate was ≈19% high, almost entirely because it blended in growth rates near 1.0, which the realised data did not
sustain (572 → ≈470). None of these count columns is a forecast; they are order-of-magnitude context only, and they
remain highly sensitive to `g` — visibly more so this round than last.

---

## 6. Main uncertainties

1. **Occurrence-date convention remains the largest structural driver, and WHO 18 sharpens it further.** These
   fractions are for an *occurrence*-week cohort (symptom onset for cases, date of death for deaths). WHO 18 now
   proves, on a second independent week, that the *notification*-date series is not revised (§3.2). If the cohort
   were defined by notification/detection date — what INSP actually tabulates day to day — horizon-0 truncation would
   collapse to the aggregation leg alone (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched
   towards that reading (cases lo90 0.820, deaths lo90 0.601) but not all the way, because the published quantity is
   defined on occurrence.
2. **The A/B convention blend contributes ±0.016 to the case headline** (0.898 on B alone, 0.930 on A alone). It does
   *not* contaminate the round-on-round comparison, because all three recent rounds sit on the same 0.6/0.4 blend with
   a one-day-short anchor. The 0.6/0.4 weighting itself remains a judgement inherited from earlier rounds. Note also
   that this round's anchor rests on a **narrative-only** SitRep N°128: the processed CSV stops at 18 September, so if
   one insisted on a CSV-only anchor the shortfall would be two days and the case headline would rise to ≈0.930.
3. **The 17 September validated-suspect figure is the biggest live unknown.** 1 329 validated suspects against
   ~408/day on the week's other five days, with normal alert, verification, testing and transfer columns that day
   (§3.3). If it is a transcription error the pending pipeline is ≈80 confirmations (19% of the week); if it is real
   and untested it is ≈250 (≈60%), and much more mass belongs in `+1`/`+2`. This is why the `+1` and `+2` case
   intervals are widened again (`+1` 90% CI 0.156–0.476, was 0.168–0.470).
4. **The testing contraction could be either a supply effect or a demand effect, and they imply different `π`.** A
   ~20% fall in samples with positivity up 1.5 points is consistent with (a) fewer suspects being generated because
   transmission really fell — in which case `π` should not have been cut — or (b) the same suspects not being reached
   — in which case the cut of 0.74 → 0.72 may be too small. The evidence favours (b): alert *volume* rose 18.4% while
   verification stayed at 83%, contact follow-up fell, and WHO 18 measured the investigation and 24-hour-isolation
   rates falling. But 26 active laboratories at 8% utilisation is also consistent with (a) at the margin. This single
   judgement moves the case headline by roughly ±0.01 and the `+4` residual by ±0.02.
5. **Nine quiet weeks for case-side harmonisation is a very long run, and it is now externally corroborated twice.**
   22 July released 272 cases and 174 deaths at once; then −4, 0, +1, +2, 0, 0, 0, 0. WHO 17 and WHO 18 have between
   them reproduced weeks 31–37 exactly. The residual worry is geographic: Bas-Uélé, Tshopo, South Kivu and **Sud-
   Ubangi** transmit intermittently or not at all on individual days, and a backlog accruing there would be invisible
   in a national aggregate that WHO also computes from the same national aggregate.
6. **`π` is inferred from testing/verification arithmetic, not from a capture–recapture study.** 0.72 / 0.85 rest on
   the six-day laboratory enumeration, WHO 18's 26-laboratory network, a death-weighted swab coverage of 0.762,
   contact follow-up at 86.5% on a base 23.6% larger, and zero measured revision — set against a 19.6% fall in sample
   volume at rising positivity, 83.0% alert verification with a 2 365-alert unverified stock, and three provinces
   silent on alerts on individual days. They set most of the `+4` residual (0.280 of 0.311 for cases, 0.150 of 0.192
   for deaths). **The `+4` residual is the bridge to the separately estimated permanent undercount and should be
   reconciled against it, not read as an independent estimate of it.** The implied true CFR of 40.8% remains very
   high even for Bundibugyo and is still a warning that `π_deaths / π_cases` may be too close to 1.
7. **The death→swab leg depends on a provincial blend whose North Kivu term is extrapolated.** The 1.16 d used in
   §3.6 weights Ituri's 1.209 d (68.8% coverage) against a North Kivu value floored at 0.90 d, the linear fit having
   returned 0.81 d at 98% coverage — outside the range on which the slope was estimated. Using an Ituri-only
   convention would give 1.209 d, a case median of ≈8.56 d and a death median of ≈4.13 d — about +0.002 on horizon-0
   death truncation. Small, but the structural point is real: the outbreak's death weight is oscillating between a
   province whose burial teams swab ~69% of bodies and one that swabs ~98%.
8. **The Ituri health-zone death-allocation series has gone dark, and that is itself a risk.** The last published
   figure is **408 on 8 September**, up from 366 on 5 September with zero clearance; nothing dated 9–19 September
   appears anywhere in `data/`. I have held the death CDF's far tail at F(34) = .960 on the assumption that the block
   is still growing. If instead it was cleared in a bulk release during the cohort week, the death `+3`/`+4` bars are
   understated and a large *provincial* revision is pending; if it is merely unreported, the tail is right. Either
   way the same machinery that is failing to allocate is the machinery that would surface previously un-notified
   deaths.
9. **Three cohort days lost CSV columns and one lost its row entirely.** 17 and 18 September come from
   `insp_fallback` / `insp_gap_fallback` records with `missing_columns` (and the 17 September fallback's
   `recovered = "7"` is junk, correctly dropped), and **19 September has no CSV row at all** — its national
   cumulatives, laboratory, alert, contact, burial and isolation values are all taken from the narrative summaries.
   The Little's-law calculation of §3.4 therefore uses narrative isolation stocks for 17–19 September, with
   17 September's national total interpolated (≈926) from the provincial split plus a Bas-Uélé estimate. Both GitHub
   flags are `downloaded_this_run: false` *and* `used_local_cache: false`, and every INSP fallback still carries
   `downloaded_report: false`, so no underlying PDF was fetched.
10. **Uganda's exclusion is a status judgement, not a completeness estimate**, and it contradicts the task framing's
    parenthetical "currently DRC and Uganda". With the outbreak formally over since 28 July, WHO listing its status
    as "ended", zero admissions, zero contacts, a dashboard **56 days** stale and zero new cases on every day since
    22 June, no occurrence cohort exists for 14–20 September to assess. §7 is ready to be promoted into the CSV the
    moment a re-introduction is confirmed.
11. **The lab/isolation leg (1.52 d) rests on partly interpolated stocks, mid-August suspect shares and an
    outlier-excluded inflow.** Provincial splits are published for all six days, but the suspect shares (Ituri 0.60,
    NK 0.82, HU 0.32) were measured on 14–19 August — a concern that grows as 42–46% of North Kivu's patients are
    cared for outside the dedicated structures, a configuration the mid-August shares never described. The inflow
    excludes 17 September (§3.3); including it would give 619.5/561.5 = 1.10 d and shorten the case median to
    ≈8.25 d, cutting horizon-0 case truncation by ≈0.004. The honest range is **1.45–1.65 d**.
12. **The Sunday projection.** 56 of the cohort week's ≈470 cases and 32 of its ≈221 deaths are projected, not
    observed, from four measured Sunday ratios (0.870, 0.800, 0.980, 0.710 for cases; 0.881, 1.011, 1.293, 0.863 for
    deaths) whose spread is wide, especially for deaths. This affects only §5's implied counts — the fractions in §4
    are computed from the CDFs and `π` and are independent of it. The device over-predicted week 37 by 2.8% (cases)
    and 3.5% (deaths) and under-predicted week 36 by 2.7% / 6.5%, so it is roughly unbiased.

---

## 7. Uganda — conditional profile, deliberately NOT in the CSV

Recorded for continuity and for use only if a re-introduction is confirmed; **unchanged from last round, because no
new Uganda datum exists** — the only thing that moved is the staleness counter (49 → 56 days). Basis: one measured
onset→report gap (the 21 June truck driver — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported
21 June ⇒ **6 days**, `spread_summary.json` Uganda record); index case detected only at death (admitted Kampala
11 May, died 15 May, confirmed 15–16 May); four operational laboratories including mobile units at Bwera (Kasese) and
Arua City with *"a turnaround time of under 24 hours"* (`context_summary.json` line 6201); 3 525 persons tested for
20 cases (0.57% positivity). Offsetting these: outbreak declared over 28 July, WHO listing the status as ended with
the figures retained only as historical totals, 0 contacts, 0 admissions, dashboard frozen at 2026-07-28 and now
*"Updated 56 days ago"*, and no Uganda-bearing source newer than WHO 17 — so the effective reporting gap for the
cohort week is 7 days beyond the week-end with nothing published. First detection of a re-introduction would likely
again be at or after death. `π_cases = 0.84`, `π_deaths = 0.88`, case median 7.4 d, death median 4.5 d, uniform
within-week weights, **eight-day** anchor shortfall:

| metric | h=0 | +1 | +2 | +3 | +4 | still @ +4 |
|---|---|---|---|---|---|---|
| cases (unreported / late) | 0.975 | 0.408 | 0.219 | 0.087 | 0.038 | 0.223 |
| deaths (unreported / late) | 0.926 | 0.495 | 0.151 | 0.061 | 0.031 | 0.188 |

Coherence: cases 0.408 + 0.219 + 0.087 + 0.038 = 0.752; 0.975 − 0.752 = 0.223 ✓.
Deaths 0.495 + 0.151 + 0.061 + 0.031 = 0.738; 0.926 − 0.738 = 0.188 ✓.
Implied late counts: **≈ 0 for both metrics**, because the cohort is ≈ 0.

`latest_total_persons_tested` is unchanged at 3 525 for a **fourth** week after the +42.0% retrospective revision
recorded four rounds ago — which remains useful cross-domain evidence that laboratory aggregates backfill over a
month or more even where transmission has stopped.

---

## 8. Self-check

- 18 rows; header matches the specified schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 or 1.000.
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 18 rows.
- Cases: Σ late = 0.305 + 0.195 + 0.075 + 0.031 = 0.606; 0.917 − 0.606 = 0.311 = `still_+4` ✓.
  `still` = 0.612 / 0.417 / 0.342 / 0.311 = 0.917 − cumulative late (0.305 / 0.500 / 0.575 / 0.606) ✓,
  non-increasing ✓.
- Deaths: Σ late = 0.364 + 0.112 + 0.048 + 0.024 = 0.548; 0.740 − 0.548 = 0.192 = `still_+4` ✓.
  `still` = 0.376 / 0.264 / 0.216 / 0.192 = 0.740 − cumulative late (0.364 / 0.476 / 0.524 / 0.548) ✓,
  non-increasing ✓.
- Horizon week-endings 2026-09-27 / 10-04 / 10-11 / 10-18 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays).
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/spread-summaries/spread_summary.json`,
  `data/context-summaries/context_summary.json`, `data/npi-summaries/npi_summary.json` or
  `data/pharma-summaries/pharma_summary.json`, with line references in §1 and §3. No remembered or externally sourced
  delay distribution was used.
