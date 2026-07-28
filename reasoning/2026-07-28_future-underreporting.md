# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC + Uganda)

`forecast_date` **2026-07-28** · `anchor_date` **2026-07-25** · `current_week_ending` **2026-07-26**
Companion CSV: `forecasts/future_underreporting/2026-07-28.csv` (36 rows = 2 countries × 2 metrics × 9 quantities)

**Scope.** This is a nowcast of *recoverable* reporting delay for a single occurrence-week cohort: of the cases (deaths)
that truly occurred in the week 2026-07-20 → 2026-07-26, what fraction was **not** in that week's report, and how much
of that arrives as **late reports** in the four following weekly reports. It is **not** a four-week incidence forecast,
and it is **not** the permanent-undercount estimate. The `still_unreported_fraction` at `+4` is the bridge: the residual
still missing after four weeks of backfill, i.e. the part that hands over to the separately-estimated permanent
undercount. "Unreported this week" ≠ "never reported".

No prior `reasoning/*_future-underreporting.md` existed in the repo, so this run has no companion prior to update.

---

## 1. Sources actually read

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / confirmed deaths / recovered / daily-validated suspects / suspects in isolation / contacts seen, 2026-05-14 → 2026-07-25 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | `latest_date = 2026-07-25`, `latest_value = 3200` cases / `1405` deaths; INSP SitRep **N°72** dated 25-07-2026; gap-fallback records for 24, 21, 14, 12 July |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → 2026-07-21 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-21`, `dashboard_updated_relative = "Updated 7 days ago"`, cumulative 20 cases, 2 482 tested |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | 2026-07-21 snapshot: 20 cases, 2 deaths, 18 recoveries, **0 current admissions**, **0 active contacts under follow-up**, 15 imported / 5 local |
| `data/processed/outdated_INSP_reports.csv` | Pipeline ran 2026-07-28T00:26Z; no INSP report newer than 25 July superseded → 25 July is the true anchor |
| `data/context-summaries/context_summary.json` | lines 3187 (revisions/harmonisation), 5380 (lab backlog & turnaround), 7101 (onset-date completeness, incomplete-week shading), 12020 (post-mortem ascertainment), 12389 (North Kivu CFR / late diagnosis), 13208, 14864, 15591 (contact-derived detection), 15562 (community deaths), 15880 (Haut-Uele), 16221 (Tshopo), 3641 (contact follow-up), 10419/4480 (Uganda) |
| `data/spread-summaries/spread_summary.json` | line 508 (DRC country record incl. daily new-case/new-death numbers 20–25 July and the 22 July harmonisation note), lines 2374–2382 (Uganda country record, `status: "silent"`, `last_confirmed_case_date: 2026-06-21`) |
| `data/npi-summaries/npi_summary.json` | line 950 (contact listing/follow-up series, used to identify a column mislabel — see §2c) |
| `data/pharma-summaries/`, remaining npi records | screened; no additional delay-relevant quantity |

---

## 2. Frame, and three data-quality corrections made before using the numbers

**a) Calendar.** 2026-07-01 is a Wednesday (2026-01-01 = Thursday, +181 days = +6 weekdays), so 2026-07-25 = **Saturday**,
2026-07-26 = **Sunday**, 2026-07-28 = Tuesday. Confirmed independently by the Uganda dashboard string
`"Tuesday, 21 July 2026"`. WHO/INSP epi weeks end Sunday ⇒ the most recent reporting week is **Mon 2026-07-20 →
Sun 2026-07-26**, `current_week_ending = 2026-07-26`.

**b) Anchor and publication lag.** The newest in-repo INSP data point is 2026-07-25 (SitRep N°72). The
`report_history` in `context_summary.json` shows `date_report 2026-07-26` for `2026-07-25_INSP_report.pdf`, i.e. a
**1-day publication lag**. So "this week's report" for the cohort week 20–26 July carries notifications only through
**Sat 25 July** — one of the cohort's seven days (Sun 26 July) has had *zero* opportunity to be reported. That extra
day of truncation is carried explicitly in the horizon-0 arithmetic below. `anchor_date = 2026-07-25`.

**c) Two mislabelled columns in `DRC_numerical_data_daily.csv`** (found by cross-checking against the summaries; both
avoided in the estimates):
- `national_suspected_cases_under_investigation` is in fact **contacts seen in the previous 24 h**: 8 382 (13 Jul),
  10 195 (15 Jul), 9 886 (17 Jul), 10 517 (18 Jul), 9 623 (20 Jul), 10 765 (21 Jul), 11 459 (22 Jul), 11 351 (23 Jul),
  11 100 (24 Jul), 12 010 (25 Jul) — identical to the contact-follow-up numerators in `npi_summary.json` line 950.
- `national_cumulative_suspected_cases` becomes a **daily** count of suspects validated from ~28 May onward:
  322 / 306 / 318 / 315 / 274 / 340 on 20–25 July exactly match `context_summary.json` line 15562
  ("102 of 322 on 20 July … 107 of 340 on 25 July"). Before 28 May the same column was genuinely cumulative
  (1 077 → 906 revision on 28 May). Definitional drift; used only in the daily sense.

**d) Affected countries.** **DRC** — active, 48 of 140 health zones affected on 25 July, 47 in active transmission, five
provinces (Ituri, North Kivu, South Kivu, Haut-Uele, Tshopo). **Uganda** — included: 20 confirmed cases of which **5
locally acquired** (`numerical_data_uganda_numerical_values.csv`), so not a medevac-only country; but
`spread_summary.json` records `status: "silent"`, last confirmed case **2026-06-21**, and Africa CDC reports Uganda
entered the 42-day countdown on 16 July (day 11 on 26 July). **Excluded**: France (single imported case) and the
unnamed European country that received a medevaced aid worker on 12 July — imported/medevac-only, no local
transmission.

---

## 3. Truncation evidence, with the arithmetic

### 3.1 The 22 July harmonisation — a directly measured backfill magnitude

From `DRC_numerical_data_daily.csv`: cumulative confirmed cases 2 536 (21 Jul) → **2 905** (22 Jul) = **+369**;
confirmed deaths 1 033 → **1 269** = **+236**. From `spread_summary.json` line 508, INSP's own "last 24 h" counts for
22 July were **97 new cases and 62 new deaths**, and INSP footnotes that "the large increases in the cumulative figures
resulted mainly from the integration of the harmonised Ituri and North Kivu provincial databases and did not reflect
the notifications of the previous 24 hours alone" (also `context_summary.json` line 3187).

    cases  : 369 − 97 = 272 retrospective additions
    deaths : 236 − 62 = 174 retrospective additions

Interpreted as a revision of the 21 July vintage:

    cases  : 2 536 → 2 536 + 272 = 2 808   ⇒ upward revision 272/2 536 = 10.7%
                                            ⇒ the 21 Jul national count was 2 536/2 808 = 90.3% complete
    deaths : 1 033 → 1 033 + 174 = 1 207   ⇒ upward revision 174/1 033 = 16.8%
                                            ⇒ the 21 Jul national count was 1 033/1 207 = 85.6% complete

**This is the single most important number in this nowcast, and it is measured, not assumed:** the *national aggregate
was 9.7% short for cases and 14.4% short for deaths on cases already known to the provinces* — before counting anything
not yet detected at all. The ~1.5× ratio (14.4 / 9.7) is direct in-repo evidence that **death attribution backfills
more heavily than case confirmation**, consistent with INSP's standing footnote (from 25 May) that "deaths among
confirmed cases are underestimated because diagnostic confirmation is late".

Where the 272 went (`context_summary.json` line 3187): Mongbwalu 364→482 (+118), Nizi 224→308 (+84), Mangala 61→86
(+25), Lita 79→101 (+22), Tchomia 23→39 (+16), Nyankunde 99→114 (+15) — **+280 enumerated**, i.e. essentially all of
the +272 net, concentrated in Ituri hotspot zones. Zone-level CFR was reshaped (Bunia 33.5%→25.1%, Rwampara
32.2%→48.0%).

Scale against weekly incidence (cumulative differences at Sunday week-ends, WHO's 1 307 used for 28 June because no
INSP report exists for that day):

| week ending | cases | Δ | deaths | Δ |
|---|---|---|---|---|
| 2026-06-07 | 550 | — | 101 | — |
| 2026-06-14 | 808 | 258 | 192 | 91 |
| 2026-06-21 | 1 048 | 240 | 267 | 75 |
| 2026-06-28 | 1 307 (WHO) | 259 | 377 (WHO) | 110 |
| 2026-07-05 | 1 624 | 317 | 521 | 144 |
| 2026-07-12 | 1 963 | 339 | 719 | 198 |
| 2026-07-19 | 2 423 | 460 | 967 | 248 |
| 2026-07-25 (Sat, anchor) | 3 200 | 777 | 1 405 | 438 |

The 272-case dump equals **59% of the whole preceding week's reported increment** (272/460) and the 174-death dump
**70%** (174/248). Spread uniformly over the ~10 weeks of the outbreak the dump would add 10.7% to every week; skewed
towards the recent weeks (older vintages having been harmonised in the 16 June and ~5 July rounds — Africa CDC records
"one additional case and 25 deaths added as backlog data on 16 June", WHO records "77 previously unallocated confirmed
cases and ten deaths retrospectively reallocated" in the period to 5 July), the last three weeks
(317+339+460 = 1 116 cases = 44% of the cumulative) would absorb 60–70% of it ⇒ **+15 to +17%** on a 1–3-week-old week.
So the *aggregation* leg alone is worth **≈10–17%** of a recent week, and it is lumpy, not smooth.

De-lumping the current week: reports landing 20–25 July = 777 cases, of which 272 retrospective ⇒ **505 fresh
notifications in 6 days = 84/day**; deaths 438, of which 174 retrospective ⇒ **264 fresh = 44/day**. Adding an
84-case / 44-death estimate for Sun 26 July gives **≈589 fresh case notifications and ≈314 fresh death notifications
landing in the cohort week**, against 460 and 248 the week before (×1.28 and ×1.27).

### 3.2 The occurrence-to-report gap (the dominant leg for cases)

The cohort is defined by *occurrence*, so the delay that matters for cases is onset → appearance in the national count.
Built from in-repo composition data rather than any remembered distribution:

*Composition of confirmed cases in the anchor week* (fresh notifications, 20–25 July): deaths/cases = 264/505 = **52%**.
Community deaths confirmed by positive post-mortem swab (`context_summary.json` line 15562): 16/32 (20 Jul), 17/34
(21 Jul), 41/62 (22 Jul), 26/40 (23 Jul), 36/45 (24 Jul), 32/51 (25 Jul) = 168/264 = **64%** of confirmed deaths.
WHO's investigation of 430 confirmed deaths to 5 July: **397 (92.3%) occurred in the community or before admission**,
only 33 (7.7%) after admission. So of confirmed *cases*:

    community deaths, detected post-mortem : 0.52 × 0.64 ≈ 31%
    in-facility deaths                     : 0.52 × 0.36 ≈ 21%
    living confirmed cases                 :               48%

*Leg 1 — occurrence to swab.* Community-death cases are ascertained only at death: BDBV onset-to-death ~8–9 days, plus
0–2 days to the burial-team post-mortem swab. Living cases "either die within the community or present much too late at
health facilities" (INSP, 2 and 4 July); only **32.4%** of confirmed cases were ever detected through contact follow-up
(WHO, 5 July) and INSP's field data are worse — **none of the 27 new confirmed cases in Ituri on 12 July was a listed
contact (0%)**, cumulative contact-linkage 15–20%, repeated by Africa CDC on 14 July. Contact follow-up itself ran
72.1–83.7% in Ituri/North Kivu on 20–25 July, computed on only 8–10 reporting health zones. So the fast, contact-driven
detection route covers a small minority.

*Leg 2 — swab to classification, measured by Little's law.* Suspects in isolation (stock) on 20–25 July: 737, 738, 722,
766, 755, 773 → mean **748.5**. Suspects validated (daily flow): 322, 306, 318, 315, 274, 340 → mean **312.5**.
Mean residence = 748.5 / 312.5 = **2.4 days**. Consistent with the lab position: Ituri has reported no pending samples
since 2 June, WHO reported the North Kivu backlog "fully cleared" on 5, 12 and 19 July, 16 laboratories/testing units
operational plus INRB Kinshasa and INRB-Goma, and a new Kasenyi laboratory launched 23–24 July. The lab leg is now
**short**; the delay lives upstream in care-seeking/death-detection and downstream in aggregation.

*Leg 3 — aggregation.* §3.1: ≈10–17%, lumpy, days to weeks.

Weighted mean occurrence→national-report for cases:

    0.31 × 12 d  (community death: ~9 d onset→death + ~1 d swab + 2.4 d lab)
  + 0.21 ×  8.5 d (late admission then confirmation)
  + 0.48 ×  7.4 d (0.35 × 4.5 d contact-derived + 0.65 × 9 d late presenter)
  = 3.72 + 1.79 + 3.55 = 9.06 days   →  median ≈ 8–9 days, with a fat tail from Leg 3

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~64% of them, so the median is much
shorter — post-mortem swab + 2.4 d lab ⇒ **median ≈ 5–5.5 days** — but the tail is heavier: the 16.8% vs 10.7%
harmonisation revision, the 25 deaths added as backlog on 16 June, two deaths among previously confirmed North Kivu
cases added on 23 June, 10 deaths retrospectively reallocated to 5 July, 56 potential probable cases under validation
on 17 June, and deaths among absconded confirmed cases ("confirmed cases still in the community and cases of
absconding" footnoted from 9 June).

### 3.3 Corroborating flags that the latest week is materially incomplete

- WHO "marks the most recent epidemiological week in its curve as incomplete because of reporting delays"; the most
  recent weeks are "shaded as incomplete data for which discretion should be used" (7 June, 14 June curves).
- INSP repeats **in every report published 21–26 July 2026** that "recent fluctuations must be interpreted with caution
  because of notification delays and the progressive consolidation of the data".
- INSP, 7 June: a slight recent decline "could be linked to delay in updating laboratory data rather than to a real
  decrease in transmission".
- Africa CDC: "because of turnaround delays new cases and deaths do not reflect the date of reporting"; it attributed
  the surges of 78 (29 May) and 51 (30 May) confirmed cases to backlog clearance, not new transmission.
- Onset-date completeness has always been partial: 28/48 confirmed in Ituri (22 May), 181/321 (31 May), 481/550
  (7 June), 592/808 *with a date of report* (14 June).
- **Newly affected provinces are far worse.** Haut-Uele: 7 cases (12 Jul) → 14 (13 Jul) → carried forward unchanged on
  14 and 15 July because the provincial report never arrived → "under revision" 22 (17 Jul) → 16 (18 Jul) → **38 by 25
  July** (CFR 62.5%→52.6%); 24-h alert investigation 8.9% (4/45) on 24 July and 11.5% (6/52) on 25 July with ~40 alerts
  carried over daily; contact follow-up unavailable 20–23 July, then 72.1% and 64.8%. Tshopo: alert investigation
  collapsed to 27.3% (9/33) on 23 July and 18.2% (4/22) on 25 July with 18–28 alerts carried over.
- **Testing scale-up is a two-way confounder**: it accelerates catch-up *and* surfaces older cases. Ituri apparent
  positivity rose to its outbreak maximum in the anchor week — 37.2% (20 Jul), 34.8% (21 Jul), 33.0% (22 Jul), 32.9%
  (23 Jul), 36.3% (24 Jul), **51.3% (115/224) on 25 July** — which is itself a marker that testing is not keeping pace
  with transmission, i.e. sustained truncation rather than saturation.

### 3.4 Uganda

- Last confirmed case **21 June 2026**; 0 active contacts, 0 admissions, 18 recoveries on the 21 July snapshot; 42-day
  countdown began 16 July (day 11 on 26 July). The cohort of true cases in 20–26 July is therefore ≈ 0, and the
  fractions below are the *conditional* reporting-delay profile of the system, not a claim of hidden cases.
- One clean measured onset→report gap: the 21 June truck driver **developed symptoms 15 June, entered Uganda 19 June,
  was isolated 20 June, reported 21 June ⇒ 6 days onset→report**. Index case: admitted Kampala 11 May, died 15 May,
  confirmed 15–16 May. Case 2 was "treated for suspected malaria before her condition worsened" — misdiagnosis delay.
- Laboratory side is fast: four operational laboratories, mobile laboratories at Bwera and Arua **keeping turnaround
  under 24 h**, 2 482 persons tested for 20 cases (0.8% positivity) ⇒ broad, low-threshold testing.
- But the *publication* channel lags: `dashboard_as_of_date = 2026-07-21` with
  `dashboard_updated_relative = "Updated 7 days ago"` on a 2026-07-28 run ⇒ **the MoH dashboard has not been refreshed
  for any day of the cohort week**. Uganda's counts have also been revised (health workers 5→4 after reclassification;
  WHO 21 cases incl. 1 probable vs MoH/Africa CDC 20 confirmed; Africa CDC vs WHO contact-follow-up figures diverged by
  a factor of ~3 in May–June).
- Net: median onset→report ≈ 6 days plus a ~1–2 day publication lag ⇒ effective median **≈7 days**, with a much higher
  ever-reported probability than DRC (intensive investigation of any single introduction).

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric and country I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases
that are *ever* reported, and (ii) `π`, the probability a true case/death is *ever* reported. Cumulative completeness of
the cohort at a report cut-off is then `π × Σ_d w_d F(days available to that cut-off)`.

Days available from each occurrence day to each weekly cut-off (cut-offs: 25 Jul = anchor, then +7 d each):

| occurrence day | h=0 (25 Jul) | +1 (1 Aug) | +2 (8 Aug) | +3 (15 Aug) | +4 (22 Aug) |
|---|---|---|---|---|---|
| Mon 20 Jul | 5 | 12 | 19 | 26 | 33 |
| Tue 21 | 4 | 11 | 18 | 25 | 32 |
| Wed 22 | 3 | 10 | 17 | 24 | 31 |
| Thu 23 | 2 | 9 | 16 | 23 | 30 |
| Fri 24 | 1 | 8 | 15 | 22 | 29 |
| Sat 25 | 0 | 7 | 14 | 21 | 28 |
| Sun 26 | −1 → 0 | 6 | 13 | 20 | 27 |

Within-week occurrence weights `w_d`: DRC ∝ 1.03^i (daily equivalent of the ~1.23–1.28/week growth in §3.1) →
0.1310, 0.1349, 0.1390, 0.1432, 0.1475, 0.1519, 0.1565. Uganda uniform 1/7 (flat, near-zero incidence).

`π_cases(DRC) = 0.70`, `π_deaths(DRC) = 0.80`. Rationale: the reported crude CFR among confirmed cases is 43.9%
(1 405/3 200) and rising (32.1% on 5 Jul → 36.6% on 12 Jul → 39.9% on 19 Jul → 43.9% on 25 Jul), which Africa CDC
notes *understates* the true ratio in a growing epidemic; INSP writes on 13–14 July that the high lethality is
"compatible with late detection of cases and **under-notification of less severe forms**". So severe outcomes are better
ascertained than mild ones. `0.70/0.80` implies a true CFR of `43.9% × 0.70/0.80 = 38.4%`, a defensible BDBV figure for
a setting with 92.3% of deaths outside facilities. `π_cases(Uganda) = 0.85`, `π_deaths(Uganda) = 0.88` (0.8% test
positivity across 2 482 tests, <24 h turnaround, saturating investigation of any introduction).

Case CDF (DRC), median 9 d: F(0)=.01 F(1)=.03 F(2)=.07 F(3)=.12 F(4)=.17 F(5)=.22 F(6)=.29 F(7)=.36 F(8)=.43 F(9)=.50
F(10)=.56 F(11)=.61 F(12)=.65 F(13)=.69 F(14)=.72 F(15)=.75 F(16)=.78 F(17)=.805 F(18)=.825 F(19)=.84 F(20)=.855
F(21)=.87 F(22)=.883 F(23)=.895 F(24)=.905 F(25)=.913 F(26)=.92 F(27)=.927 F(28)=.935 F(30)=.945 F(31)=.949
F(32)=.952 F(33)=.955.

Death CDF (DRC), median 5.2 d, heavier tail: F(0)=.03 F(1)=.10 F(2)=.20 F(3)=.30 F(4)=.40 F(5)=.48 F(6)=.545 F(7)=.60
F(8)=.645 F(9)=.68 F(10)=.71 F(11)=.735 F(12)=.755 F(13)=.772 F(14)=.788 F(15)=.80 F(16)=.812 F(17)=.822 F(18)=.832
F(19)=.841 F(20)=.849 F(21)=.857 F(22)=.864 F(23)=.871 F(24)=.877 F(25)=.883 F(26)=.889 F(27)=.894 F(28)=.899
F(29)=.904 F(30)=.908 F(31)=.912 F(32)=.916 F(33)=.920.

### 4.2 Worked arithmetic — DRC cases

Horizon 0 (cut-off 25 July), `F` at 5,4,3,2,1,0,0 = .22, .17, .12, .07, .03, .01, .00:

    0.1310(.22)+0.1349(.17)+0.1390(.12)+0.1432(.07)+0.1475(.03)+0.1519(.01)+0.1565(0)
    = .02882+.02293+.01668+.01002+.00443+.00152+0 = 0.0844
    × π 0.70 = 0.0591  →  unreported_this_week = 1 − 0.059 = 0.941

Repeating with the 26 July cut-off (had the Sunday sitrep been in hand) gives 0.1249 × 0.70 = 0.0874 → 0.913. The two
publication conventions bracket the answer; **median taken as 0.930**.

    +1 (days 12..6):  .65,.61,.56,.50,.43,.36,.29  → weighted 0.4804 × .70 = 0.3363
    +2 (days 19..13): .84,.825,.805,.78,.75,.72,.69 → weighted 0.7729 × .70 = 0.5410
    +3 (days 26..20): .92,.913,.905,.895,.883,.87,.855 → weighted 0.8938 × .70 = 0.6257
    +4 (days 33..27): .955,.952,.949,.945,.940,.935,.927 → weighted 0.9465 × .70 = 0.6626

Incremental late-report fractions = successive differences of cumulative completeness:
**+1 0.277, +2 0.205, +3 0.085, +4 0.037** (Σ = 0.604). Residual at +4 = 0.930 − 0.604 = **0.326**, of which
1 − π = 0.300 is the permanent component and ~0.026 is still in the pipeline beyond four weeks.

### 4.3 Worked arithmetic — DRC deaths

    h=0 (days 5..0): .48,.40,.30,.20,.10,.03,.00 → weighted 0.2065 × .80 = 0.1652 → unreported 0.835
    +1 (days 12..6): .755,.735,.71,.68,.645,.60,.545 → 0.6657 × .80 = 0.5326
    +2 (days 19..13): .841,.832,.822,.812,.80,.788,.772 → 0.8115 × .80 = 0.6492
    +3 (days 26..20): .889,.883,.877,.871,.864,.857,.849 → 0.8727 × .80 = 0.6982
    +4 (days 33..27): .920,.916,.912,.908,.904,.899,.894 → 0.9107 × .80 = 0.7286

Late: **+1 0.367, +2 0.117, +3 0.049, +4 0.030** (Σ = 0.563). Residual at +4 = 0.835 − 0.563 = **0.272**
(0.200 permanent + ~0.072 slow pipeline).

**Direction of the case/death difference.** Against the same reference event, death *attribution* drags longer — that is
what the 16.8% vs 10.7% harmonisation revision measures, and it appears here as a heavier post-`+1` tail relative to
what remains (58% of what is still missing at `+1` is permanent for deaths vs 50% for cases; the death CDF only reaches
0.920 at 33 days vs 0.955 for cases). But the *headline* horizon-0 truncation is **smaller** for deaths (0.835 vs
0.930), because for 64% of confirmed deaths the death itself is the ascertainment event (post-mortem swab, then a
2.4-day laboratory leg), whereas a case's occurrence-date is symptom onset, ~9 days before it reaches the national
count. These two statements are not in conflict: deaths start closer to the cut-off and then crawl; cases start much
further away and then move faster.

### 4.4 Uganda (same machinery, uniform weights, `π` 0.85 / 0.88)

Case CDF median 7 d: F(0)=.02 F(1)=.06 F(2)=.13 F(3)=.22 F(4)=.31 F(5)=.40 F(6)=.46 F(7)=.52 F(8)=.58 F(9)=.63
F(10)=.68 F(11)=.72 F(12)=.755 F(13)=.785 F(14)=.81 F(15)=.83 F(16)=.848 F(17)=.863 F(18)=.876 F(19)=.888 F(20)=.898
F(21)=.907 F(22)=.915 F(23)=.922 F(24)=.929 F(25)=.935 F(26)=.940 F(27)=.945 F(28)=.950 F(29)=.954 F(30)=.958
F(31)=.961 F(32)=.964 F(33)=.967.

    h=0: (.40+.31+.22+.13+.06+.02+0)/7 = 1.14/7 = 0.16286 × .85 = 0.1384 → unreported 0.862
    +1: 4.345/7 = 0.6207 × .85 = 0.5276   → late +1 = 0.389
    +2: 5.900/7 = 0.8429 × .85 = 0.7164   → late +2 = 0.189
    +3: 6.446/7 = 0.9209 × .85 = 0.7827   → late +3 = 0.066
    +4: 6.699/7 = 0.9570 × .85 = 0.8134   → late +4 = 0.031     residual +4 = 0.187

Death CDF median 4 d, π 0.88: h=0 1.945/7 = 0.2779 × .88 = 0.2445 → unreported **0.756**; +1 5.375/7 = 0.7679 ×.88 =
0.6757; +2 6.353/7 = 0.9076 ×.88 = 0.7987; +3 6.687/7 = 0.9553 ×.88 = 0.8407; +4 6.837/7 = 0.9767 ×.88 = 0.8595.
Late **+1 0.431, +2 0.123, +3 0.042, +4 0.019**; residual **0.141**.

Uganda's intervals are deliberately much wider than DRC's: the cohort is ≈0, so nothing calibrates the estimate, a
single case would dominate it entirely, and the dashboard refresh cadence is uncertain.

---

## 5. Implied late counts (context only — NOT a count forecast)

Convolution check for DRC cases. With the weekly delay PMF `q = (0.070, 0.277, 0.205, 0.085, 0.037, ~0.030)` and weekly
growth `g = 1.23`, the fraction of a cohort's eventual reports that land inside the *reporting* week is
`Σ q_k g^−k = 0.070 + 0.277/1.23 + 0.205/1.513 + 0.085/1.861 + 0.037/2.289 + 0.030/2.815 = 0.503`. Restricting to the
*fresh* (non-harmonisation) stream, which is ~90% of the long-run flow, gives 0.453. With 589 fresh case notifications
landing in the cohort week: **N_cases(20–26 Jul) ≈ 589 / 0.453 ≈ 1 300** true cases (plausible range 1 150–1 450).

| DRC cases | fraction | ≈ count (N ≈ 1 300) |
|---|---|---|
| in this week's report | 0.070 | ~91 |
| late at +1 (w/e 2 Aug) | 0.277 | ~360 |
| late at +2 (w/e 9 Aug) | 0.205 | ~267 |
| late at +3 (w/e 16 Aug) | 0.085 | ~111 |
| late at +4 (w/e 23 Aug) | 0.037 | ~48 |
| **still missing after +4** | **0.326** | **~424** (~390 permanent + ~35 pipeline) |

For deaths I anchor the cohort on the ascertainment-corrected CFR rather than on the noisy weekly death increment:
`true CFR ≈ 43.9% × π_cases/π_deaths = 38.4%` applied to the previous week's case cohort
(`1 300/1.23 ≈ 1 060`) gives **N_deaths(20–26 Jul) ≈ 400–600, central ≈ 480**. Then: on-time ~79; late +1 ~176,
+2 ~56, +3 ~24, +4 ~14 (~270 late in total); still missing after +4 ~131. Both count columns are order-of-magnitude
only — the direct convolution on the death increment (314 fresh notifications / 0.519 = 605) sits at the top of that
range, and the disagreement is itself a caution.

**Uganda: implied late counts ≈ 0** for both metrics, because the cohort is ≈0 (no confirmed case since 21 June, no
contacts under follow-up, no admissions). The Uganda rows describe the *system's* delay profile should an introduction
occur, not hidden cases.

---

## 6. Main uncertainties

1. **Occurrence-date convention is the largest single driver.** These figures are for an *occurrence*-week (symptom-onset
   for cases, death-date for deaths) cohort. If instead the cohort were defined by *detection/notification* date — what
   INSP actually tabulates — the truncation would collapse to the aggregation leg alone (≈0.10–0.20 for cases,
   ≈0.15–0.25 for deaths, plus 1/7 for the missing Sunday). The lower tails of the 90% intervals are deliberately
   stretched towards that reading (cases lo90 0.855, deaths lo90 0.715).
2. **Harmonisation is lumpy, not smooth.** The 22 July event released 272 cases and 174 deaths at once, after weeks of
   nothing comparable. Whether the next dump lands at `+1`, `+3` or not at all inside the horizon is close to
   unforecastable; this is why the `+1` and `+2` intervals are wide (cases `+1` 90% CI 0.140–0.410).
3. **`π` is inherited, not derived here.** `π_cases = 0.70` / `π_deaths = 0.80` are read off the CFR-inflation argument
   and the qualitative gap indicators (only 15–32% of cases contact-linked; 92.3% of deaths outside facilities;
   Ituri positivity 51.3%). They set most of the `+4` residual (0.300 of 0.326 for cases, 0.200 of 0.272 for deaths).
   **The `+4` residual is the bridge to the separately-estimated permanent undercount and should be reconciled against
   it, not read as an independent estimate of it.**
4. **Geographic heterogeneity is averaged away.** Ituri and North Kivu are ~90% of the burden with a cleared lab backlog
   and 1–2-week catch-up; Haut-Uele (16→38 cases in a week, 8.9–11.5% alert investigation, ~40 alerts carried over
   daily, testing only started 21 July) and Tshopo (18.2% alert investigation) have a 3–4-week-plus drag. A national
   average understates the tail if the epidemic's centre of gravity keeps shifting to the new provinces.
5. **Testing scale-up cuts both ways.** 16 laboratories plus the new Kasenyi and Logo units shorten the lab leg
   (accelerating `+1`/`+2` catch-up) while simultaneously surfacing older, previously invisible cases (fattening `+3`
   and `+4`). Ituri positivity peaking at 51.3% on 25 July says capacity is still behind demand.
6. **Data-quality drift in the repo series** (§2c): two columns are mislabelled and one changed definition mid-series;
   there are missing report days (12, 26, 28 June; 2, 16 July); the 3 July sitrep's cumulative was 33 lower than the
   4 July one; the DRC's own reports contain internal inconsistencies (divergent alert totals on 29 June, 7 and 8 July;
   confirmed detainees in Ituri falling 112 → 58 on 10 July). Weekly increments computed from cumulative differences
   inherit all of this.
7. **Uganda is nearly information-free.** Zero incidence for five weeks and a dashboard seven days stale mean its
   profile rests on one measured onset→report gap (6 days, the 21 June truck driver) and on the laboratory turnaround
   claim (<24 h at Bwera/Arua). Treat the Uganda rows as a conditional prior on the reporting process.
