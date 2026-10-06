# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak, DR Congo

**forecast_date:** 2026-10-06 (pipeline runtime contract; a Tuesday)
**Information cutoff:** 2026-10-06T06:00Z — nothing published after this time is used.
**Output CSV:** `forecasts/turning_points/2026-10-06.csv` (40 rows = 1 country × 2 metrics × 5 events × 4 horizons)
**Scope:** **DRC only.** Other countries enter this pipeline only through the separate spillover forecast.
**Mounted prior (in-repo, not copied):** `reasoning/2026-09-29_turning-point-forecast.md` and
`forecasts/turning_points/2026-09-29.csv`.
**Round:** eleventh (previous rounds 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29).

This forecast estimates the **probability that the shape of the curve of new reported confirmed cases (and,
separately, new confirmed deaths) changes** at four point-in-time weekly snapshots. It is a regime
classification, not a count forecast; the weekly counts below are scaffolding for the regime bands, not
predictions to be read off.

> **Headline change from last round — the decline has reversed.** Last round I called an established,
> laboratory-corroborated, two-week, broad-based decline and cut `reacceleration` to 0.15 for cases at +1.
> **The curve bottomed in the week I wrote that and has risen every day since.** The trailing 7-day case total
> fell to **375 on 25 September**, the lowest since mid-August, and has since run
> **395 → 383 → 398 → 404 → 410 → 430 → 453 (2 October)**; the trailing 7-day death total fell to **176 on
> 25 September** and has since run **202 → 192 → 195 → 203 → 219 → 209 → 228**. Monday–Friday like-for-like,
> confirmations rose **256 → 326 (+27.3%)** while **samples analysed fell 6.1%**, so national positivity rose
> **12.28% → 16.66%**. Fewer tests, more positives, in **both** epicentres: that is the artifact-resistant
> signature of a genuine rise, the mirror image of the signature I used last round to call the decline real.
> **North Kivu is the engine** (Mon–Fri 81 → 116, ×1.432, positivity 9.82% → 15.43%, 28.4% on 2 October), it
> out-notified Ituri for the first time on 2 October (33 v 28), and it added the outbreak's **64th affected
> health zone (Alimbongo)** that day. Accordingly `continued_trend` for cases falls from 0.47 to **0.39** at
> +1, `reacceleration` rises from 0.15 to **0.21**, and `plateau` is held at a flat **0.30** across all four
> horizons to price this outbreak's demonstrated habit of mean-reverting into a 400–600/week band.

---

## 1. Sources actually read this round

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC national cumulative confirmed cases / deaths / recoveries / patients in isolation, daily, 2026-05-14 → **last row 2026-10-02 (8,442 / 4,080 / 2,213 / 846)**. Every weekly and daily arithmetic quantity below is built from this single series. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. The GitHub INRB-UMIE/BDBV2026-Data cache was **downloaded this run and runs to 2026-10-02 (cases 8,442, deaths 4,080, recovered 2,213, isolation 846)**; the `insp_fallback` block for 2026-10-01 carries no values (GitHub already covered the day). Standing `parser_preferred_overrides` at 2026-08-08 and 2026-08-25 unchanged. |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register. **New entry 2026-10-05: `2026-10-01_INSP_report.pdf` (N°140) superseded by `2026-10-01_n141_INSP_report.pdf`.** Checked against the narrative — no effect on the series (§2.3). |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 953, INSP SitRep-by-SitRep through **N°141, reporting day 2 October**), Ituri (1906), Mongbwalu (2619), Rwampara (3347), Bunia (4095), Nyankunde (4907), North Kivu (5840), Butembo (6428), Katwa (7066), Bambu (7652), Nizi (8275), Kilo (8458), Oicha (9780), Beni (10654), Komanda (11541), Lita (12049), Mangala (12512), Mambasa (12925), Masereka (13712), Nia-Nia (14253), Musienene (14942), **Mandima (15401)**, Mangobo (17385), **Africa CDC situation report No. 132 for 2 October (19975)**. |
| `data/npi-summaries/npi_summary.json` | **Laboratory record (3501) — the load-bearing series this round**: daily national and provincial samples analysed and positives, 21 September → 2 October. Alert cascade (823), contact follow-up (1835), Ituri safe burial (2693), treatment/isolation capacity (4597), patient census and admissions/exits (5720), logistics/IPC inputs (6513). |
| `data/context-summaries/context_summary.json` | Front-line-provider infection record (622), treatment/transit infrastructure (1715), Ituri IPC-kit record (2324), contact-follow-up record (5521), points of entry (6320, 10012), alert record (7656), **laboratory-positivity interpretation record (8335)**, IPC-transport record (8744), North Kivu IPC kits (9414), **case-management/bed record (13281)**, **INSP key-messages interpretation record (21259)**. |
| `data/context-summaries/screened_reports.json` | Report calendar. INSP decks through reporting day **2026-10-01/02** (N°141 screened 2026-10-05); Africa CDC briefs for reporting days to **2026-10-02** (screened 2026-10-06). **Latest AfroWHO file is `2026-09-20_afro_who_reports.pdf` — there is no WHO external situation report 20 in the repository**, so this round has no new independent weekly cross-check (§2.4). |
| `data/pharma-summaries/pharma_summary.json` | Continuity of care (298), case-management census and admissions/exits (2245), Bas-Uélé treatment-centre record (6749), **vaccination record (7213, 7216)**, North Kivu community-reluctance record (7431). |
| `reasoning/2026-09-29_turning-point-forecast.md`, `forecasts/turning_points/2026-09-29.csv` | The mounted prior; used for calibration (§6) and as the source of the 21–26 September provincial daily splits and the W35–W39 day-of-week factors, each of which I re-verified this round against the laboratory record and the series. |

**Authority rule.** INSP daily situation reports are authoritative for the daily series; WHO AFRO weeklies are
authoritative for weekly and 21-day accounting. No WHO-weekly figure is mixed with a daily figure inside any
ratio. This round the newest WHO weekly (report 19, data as of 20 September) predates the turn entirely and is
used only as historical context.

**Safety boundary.** Only population-level surveillance counts, testing *volumes and positivity rates*,
bed and patient census totals, burial-alert and swab *counts*, and high-level intervention status (a treatment
centre opened; a vaccination campaign started or not yet started; a stock-out occurred) are used. No
laboratory, clinical, diagnostic, sample-handling, treatment, dosing or experimental-design detail is
retrieved, restated or inferred, and none is needed for the forecast. Where a source mixes such material with
epidemiological findings, only the high-level finding is used.

---

## 2. Anchor, reconciliation and data integrity

### 2.1 Anchor

The latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths
is the last row of `DRC_numerical_data_daily.csv`:

> **anchor_date = 2026-10-02; anchor = 8,442 cumulative confirmed cases and 4,080 cumulative confirmed
> deaths** (crude case fatality 4,080/8,442 = **48.33%**).

The qualitative record contains no later reporting day: INSP SitRep N°141 is *for* the reporting day of
2 October and agrees with the CSV exactly (8,376 + 66 = 8,442 cases; 4,042 + 38 = 4,080 deaths), and Africa
CDC's situation report No. 132 is also for 2 October. **The anchor is four days behind forecast_date** — 3, 4
and 5 October are unobserved in this repository, a longer blind window than in recent rounds (§9).

**Horizons** (first four Sundays strictly after forecast_date 2026-10-06, a Tuesday; the anchor 2 October is a
Friday and 28 September a Monday, consistent with the Sunday week-endings used throughout this series):

| horizon | horizon_date | days_from_anchor (from 2026-10-02) | ISO week ending |
|---|---|---|---|
| +1 | 2026-10-11 | **9** | W41, 5–11 Oct |
| +2 | 2026-10-18 | **16** | W42, 12–18 Oct |
| +3 | 2026-10-25 | **23** | W43, 19–25 Oct |
| +4 | 2026-11-01 | 2 Oct → 31 Oct = 29 d, + 1 = **30** | W44, 26 Oct – 1 Nov |

### 2.2 Six-way reconciliation — exact on every one of the last six days

Reporting-day series 26 September – 2 October (cumulative cases / cumulative deaths), from the CSV:
26 Sep 8,067/3,901 · 27 Sep 8,116/3,924 · 28 Sep 8,171/3,954 · 29 Sep 8,224/3,982 · 30 Sep 8,300/4,018 ·
1 Oct 8,376/4,042 · **2 Oct 8,442/4,080**.

Published daily new confirmations 27 Sep – 2 Oct (SitRep N°136–141): **49, 55, 53, 76, 76, 66**.
Published daily confirmed deaths 27 Sep – 2 Oct: **23, 30, 28, 36, 24, 38**.

* Cases: 49+55+53+76+76+66 = **375**, and 8,442 − 8,067 = **375**. Exact.
* Deaths: 23+30+28+36+24+38 = **179**, and 4,080 − 3,901 = **179**. Exact.
* **Provincial sums close on every day:** 27 Sep Ituri 27 + NK 18 + Haut-Uélé 4 = 49 ✓; 28 Sep 36+12+5+Tshopo 2 = 55 ✓;
  29 Sep 32+17+4 = 53 ✓; 30 Sep 43+31+2 = 76 ✓; 1 Oct 49+23+3+Tshopo 1 = 76 ✓; 2 Oct NK 33 + Ituri 28 + Haut-Uélé 3 + Tshopo 2 = **66** ✓.
* **Community / intra-CTE death splits close on every day:** (18+5), (17+13), (22+6), (28+8), (19+5), (22+16)
  = 23, 30, 28, 36, 24, 38 = **179** ✓.
* **Each province's daily laboratory positives equal its daily new confirmations on every day** (§3.4):
  Ituri 36/32/43/49/28 and North Kivu 12/17/31/23/33 on 28 Sep – 2 Oct are simultaneously the provinces'
  positives and their notified confirmations, so positivity here is a clean case-finding yield, not a
  re-sampling artifact.
* **Provincial cumulative totals advance consistently:** Ituri 6,218 (28 Sep) → 6,250 → 6,293 → 6,342 (1 Oct);
  North Kivu 1,553 → 1,570 → 1,601 → 1,624 → **1,657 (2 Oct)**. Differences equal the daily provincial counts.

**There is no reconciliation batch anywhere in W39 or in the observed part of W40.** The 22 July harmonisation
(+272 cases / +174 deaths) remains the only such event in the outbreak.

### 2.3 Two integrity checks that *passed* this round

1. **The superseded 1 October report changed nothing.** `outdated_INSP_reports.csv` records that N°140
   (report_date 2026-10-01) was replaced on 2026-10-05 by `2026-10-01_n141_INSP_report.pdf`. The file-naming
   is one day out of step with the narrative (N°141 is *for* the 2 October reporting day), but the values are
   unambiguous: the narrative's 76 new cases for 1 October give 8,300 + 76 = **8,376**, the CSV's 1 October
   value, and the narrative's 66 new cases for 2 October give 8,376 + 66 = **8,442**, the CSV's 2 October
   value. Date assignment is therefore correct and the supersession is housekeeping.
2. **Last round's parser mis-assignment has not recurred.** On 23–25 September the CSV's
   `national_suspected_cases_in_isolation` had been filled with that day's *samples analysed*. For the new
   rows the column matches the narrative census exactly: CSV 869 (1 Oct) and 846 (2 Oct) against INSP's
   "DR Congo had 869 patients in isolation/CTE" on 1 October and "846" on 2 October. I therefore use the
   isolation column again from 28 September onward, and I continue to disregard it for 23–25 September.

### 2.4 What is *missing* this round

There is **no WHO external situation report 20** in the repository (latest AfroWHO file: 2026-09-20). Last
round WHO report 19 cross-validated the series exactly on four independent quantities. This round the only
independent corroboration is Africa CDC's situation report No. 132 (2 October), which confirms Alimbongo as
the single newly affected health zone of the day and the national count of **64** affected health zones. The
absence of a weekly cross-check is a real, if modest, loss of confidence in the W40 reading and is priced into
the uncertainty bands (§9).

---

## 3. Growth read — new confirmed cases

### 3.1 Weekly (Mon–Sun) confirmed cases and the W40 projection

| ISO week | Dates | Cases (from cumulative series) | WoW ratio |
|---|---|---|---|
| W35 | 24–30 Aug | 6,100 − 5,584 = **516** | 0.917 |
| W36 | 31 Aug – 6 Sep | 6,686 − 6,100 = **586** | 1.136 |
| W37 | 7–13 Sep | 7,258 − 6,686 = **572** | 0.976 |
| W38 | 14–20 Sep | 7,733 − 7,258 = **475** | 0.830 |
| W39 | 21–27 Sep | 8,116 − 7,733 = **383** | **0.806** |
| **W40** | **28 Sep – 4 Oct (5 of 7 days = 326)** | **projected 455 (range 445–490)** | **1.188** |

**W40 projection arithmetic.** Five observed days (28 Sep – 2 Oct, Mon–Fri) total 55+53+76+76+66 = **326**
(mean 65.20/day). Day-of-week factors (day value ÷ that week's daily mean) over the last five complete weeks:

* Saturdays: 96/(516/7 = 73.71) = 1.303 (29 Aug); 82/83.71 = 0.980 (5 Sep); 87/81.71 = 1.065 (12 Sep);
  58/67.86 = 0.855 (19 Sep); 78/(383/7 = 54.71) = 1.426 (26 Sep). Sum 5.629, **mean f_Sat = 1.126**.
* Sundays: 59/73.71 = 0.800; 82/83.71 = 0.980; 58/81.71 = 0.710; 61/67.86 = 0.899; 49/54.71 = 0.896.
  Sum 4.285, **mean f_Sun = 0.857**.

Factors sum to 7 across a week by construction, so the five weekdays carry 7 − (1.126 + 0.857) = **5.017**.
With weekly mean m: 5.017 m = 326 → m = **64.98/day**; Saturday 3 Oct ≈ 1.126 × 64.98 = **73**, Sunday 4 Oct
≈ 0.857 × 64.98 = **56**; **T = 7m = 455**. Naive 7/5 scaling gives 326 × 1.4 = **456**. Observed recent
weekend pairs (Sat+Sun) were 164, 145, 119, 127, so W40 lands in **445–490** on any plausible weekend; the
*direction* is robust, the magnitude is not. I use **455**.

**Rolling non-overlapping 7-day windows (ISO-alignment-free, observation only):**
Sep 6–12 = 7,200 − 6,604 = **596** · Sep 13–19 = 7,672 − 7,200 = **472** · Sep 20–26 = 8,067 − 7,672 = **395**.
Ratios 0.792, 0.837. The six days 27 Sep – 2 Oct give **375** (62.5/day) against 56.4/day for 20–26 Sep.

**Trailing 7-day total, day by day (cum(D) − cum(D−7)):** 25 Sep **375** (the trough), 26 Sep **395**,
27 Sep **383**, 28 Sep **398**, 29 Sep **404**, 30 Sep **410**, 1 Oct **430**, **2 Oct 453**. Five consecutive
daily rises. From 383 (27 Sep) to 453 (2 Oct), r = ln(1.1828)/5 = 0.167900/5 = **+0.033580/day**, a weekly
ratio of exp(0.235060) = **1.265** and a doubling time of 0.693147/0.033580 = **20.6 days**. From the trough
375 (25 Sep) to 453 (2 Oct), r = ln(1.2080)/7 = 0.188964/7 = +0.026995/day, weekly ratio **1.208**.

**The cleanest calendar-matched comparison** (Monday–Friday both sides, no projected days at all):
21–25 Sep = 40+47+70+56+43 = **256**; 28 Sep – 2 Oct = **326**. Ratio **1.273**, +27.3%.

### 3.2 Growth rates and Rt proxies, cases

r = ln(ratio)/n days; **Rt proxy = exp(r × Tg) with Tg = 14 days**. Tg = 14 d is the convention used in every
round of this series for Bundibugyo-virus Ebola disease; it is a modelling convention, not a measurement, and
the sensitivity is given in §9.

| Window | Ratio | ln(ratio) | r (/day) | doubling / halving | **Rt proxy** |
|---|---|---|---|---|---|
| 1 week, ISO (383 → 455) | 1.18799 | +0.172272 | **+0.024610** | doubling 28.2 d | **1.41** |
| 1 week, Mon–Fri matched (256 → 326) | 1.27344 | +0.241690 | +0.034527 | doubling 20.1 d | **1.62** |
| Trailing-7, 5-day slope (383 → 453) | 1.18277 | +0.167900 | +0.033580 | doubling 20.6 d | **1.60** |
| 2 weeks (475 → 455) | 0.95789 | −0.043011 | −0.003072 | halving 225.6 d | **0.96** |
| 3 weeks (572 → 455) | 0.79545 | −0.228841 | −0.010897 | halving 63.6 d | **0.86** |
| 4 weeks (586 → 455) | 0.77645 | −0.253021 | −0.009036 | halving 76.7 d | **0.88** |
| 14-day non-overlapping (1,092 → 828) | 0.75824 | −0.276755 | −0.019768 | halving 35.1 d | **0.76** |

(14-day windows, both fully observed: 5–18 Sep = 7,614 − 6,522 = **1,092**; 19 Sep – 2 Oct = 8,442 − 7,614 =
**828**.)

**Read: this is a V-shaped reversal.** The one-week view is decisively above 1 (Rt proxy 1.41–1.62); the
two-week view sits almost exactly at 1 (0.96); the three- and four-week views are still below 1 (0.86–0.88).
In plain terms, the reported curve fell hard for two weeks and has now rebounded to roughly its mid-September
level — W40's ~455 is still below W38's 475 and well below the outbreak's weekly maximum (596 on the rolling
windows, 586 on the ISO weeks). **The anchor regime is renewed growth of roughly +19% per week, five to seven
days old, on top of a fortnight that is net flat.**

### 3.3 Provincial decomposition — North Kivu is now the engine

Like-for-like Monday–Friday windows (21–25 Sep against 28 Sep – 2 Oct; weekends excluded on both sides so the
comparison is calendar-matched):

| Province | 21–25 Sep | /day | 28 Sep–2 Oct | /day | ratio | r (/day) | Rt proxy | share (28 Sep–2 Oct) |
|---|---|---|---|---|---|---|---|---|
| Ituri | 151 | 30.2 | **188** | **37.6** | **1.245** | +0.031305 | **1.55** | **57.7%** |
| North Kivu | 81 | 16.2 | **116** | **23.2** | **1.432** | +0.051306 | **2.05** | **35.6%** |
| Haut-Uélé | 17 | 3.4 | 17 | 3.4 | 1.000 | 0 | 1.00 | 5.2% |
| Tshopo | 4 | 0.8 | 5 | 1.0 | 1.250 | — | — | 1.5% |
| Bas-Uélé | 2 | 0.4 | 0 | 0.0 | 0 | — | — | 0.0% |
| Sud Ubangi | 1 | 0.2 | 0 | 0.0 | 0 | — | — | 0.0% |
| **Total** | **256** | **51.2** | **326** | **65.2** | **1.273** | +0.034527 | **1.62** | 100% |

(Provincial splits for 21–25 September are the SitRep N°130–134 figures carried in the mounted prior and
re-verified here against that period's provincial laboratory positives; for 28 September – 2 October they are
read from this round's spread and laboratory records and sum exactly to the national totals.)

**North Kivu's doubling time on this window is ln2/0.051306 = 13.5 days.** On 2 October it notified **33
cases against Ituri's 28 — the first day of the outbreak on which it out-notified the epicentre** — spread
across ten health zones (Beni 9, Katwa 8, Alimbongo 4, Mabalako 3, Butembo 2, Kalunguta 2, Kayna 2, Kyondo 1,
Lubero 1, Musienene 1). **Alimbongo is the outbreak's 64th affected health zone** (independently confirmed by
Africa CDC report No. 132), taking North Kivu to **17 of its 34 health zones (50.0%)** and the country to
**64 of 167 (38.3%) across seven provinces**; it is the first new zone since Dungu on 18 September. North
Kivu's provincial case fatality is **59.3%**, far above the national 48.3%, which is itself a marker of
under-ascertainment of living cases there.

Within Ituri the rise is concentrated in Bunia (9, 14, 11, 15 on 28 Sep – 1 Oct), Rwampara (3, 1, 5, 9, 7),
Mangala (4, 1, 6, 5), Nia-Nia (2, 3, 7, …, 4) and **Mandima**, whose cluster has *not* dissolved: after
25 cases on 26 September it recorded **2, 11, 6, 1, 14, 4** on 27 Sep – 2 Oct, i.e. **36 cases in the five
Mon–Fri days (19.1% of Ituri's)** against a pre-26-September baseline of 1–5 a day, cumulative 156 cases and
79 deaths.

### 3.4 The decisive test — testing volume against positivity (the mirror of last round)

Daily samples analysed and positives, from the INSP laboratory record, Monday–Friday like-for-like:

| | 21–25 Sep | 28 Sep – 2 Oct | change |
|---|---|---|---|
| National samples analysed | 384, 328, 453, 446, 474 = **2,085** (417.0/day) | 380, 328, 474, 452, 323 = **1,957** (391.4/day) | **−6.1% per day** |
| National positives | **256** | **326** | **+27.3%** |
| **National positivity** | **12.28%** | **16.66%** | **+4.38 points** |
| Ituri samples | 172, 190, 257, 202, 315 = **1,136** (227.2/day) | 200, 175, 209, 291, 171 = **1,046** (209.2/day) | **−7.9% per day** |
| Ituri positives | **151** | **188** | **+24.5%** |
| **Ituri positivity** | **13.29%** | **17.97%** | **+4.68 points** |
| North Kivu samples | 180, 130, 162, 218, 135 = **825** (165.0/day) | 140, 124, 230, 142, 116 = **752** (150.4/day) | **−8.8% per day** |
| North Kivu positives | **81** | **116** | **+43.2%** |
| **North Kivu positivity** | **9.82%** | **15.43%** | **+5.61 points** |

(The 21 September national figure of 384 is the prior round's extraction; this round's laboratory record
itemises Ituri 172, North Kivu 180, Haut-Uélé 27 and Tshopo 4 for that day, summing to 383, so the one-unit
difference is immaterial to every ratio above.)

**This is the exact inverse of last round's signature and it is the single most important fact in this
forecast.** A week ago both epicentres were testing *more* at *lower* yield while confirmations fell — I read
that, correctly, as a real decline. They are now testing *less* at *higher* yield while confirmations rise.
A rise in confirmations on a contracting testing base cannot be manufactured by detection effort; if anything
the detection window has narrowed, so the reported rise is more likely to understate than to overstate the
underlying change. North Kivu's positivity has now run **24.40% (7–10 Sep) → 13.00% (14–19 Sep) → 9.82%
(21–25 Sep) → 15.43% (28 Sep – 2 Oct), reaching 28.4% on 2 October alone**; Ituri's **23.09% → 15.43% (Mon–Sat
21–26 Sep) → 17.97%**.

**The residual qualification, which now works downward rather than upward.** National throughput at 391/day is
6% below the previous week and well below the 474 and 452 recorded on 30 September and 1 October. If
throughput simply returned to ~420/day at the current 16.7% yield, the reported total would rise a further
~7% with no change in transmission at all. The *reported* curve therefore has room to rise for detection
reasons on top of the genuine rise — which is one reason `reacceleration` is 0.21 and not lower.

### 3.5 Corroborating non-laboratory indicators

*Supporting a genuine, continuing rise:*
* **Patient census has stopped falling and turned up.** Ituri 368 (27 Sep) → 381 → 392 → 398 (30 Sep) → 394 →
  **378 (2 Oct)** against 439 → 380 over the previous week; North Kivu 366 (28 Sep) → 365 → 360 → 383 (1 Oct)
  → **364 (2 Oct)** against 376 → 328 over the previous week. National patients in isolation/ETC **869 (1 Oct)
  and 846 (2 Oct)** against 773 on 26 September. Admissions have matched or exceeded exits on most days
  (Ituri 93/80, 83/72, 90/80, 100/108, 74/90; North Kivu 69/48, 68/68, 76/71, 71/57, 79/98).
* **More contacts, worse follow-up.** Contacts under follow-up rose 31,034 (26 Sep) → 30,159 → 30,751 →
  32,363 → 31,092 → **32,654 (2 Oct)**, while the seen rate ran 75.9% → 82.0% → 78.7% → 80.6% → 81.3% →
  **73.1%**, never once reaching the 95.0% threshold. **North Kivu fell to 60.2% on 2 October** (and 71.4–80.1%
  on the preceding days); Ituri 82.9%. A growing contact list followed up at 60–83% is the surveillance
  configuration in which chains are missed.
* **A 64th health zone (Alimbongo, North Kivu) on 2 October**, after nine days with none, with North Kivu now
  at 50.0% of its health zones affected.
* **A third of new confirmations are now people already dead.** Community deaths confirmed by post-mortem swab
  among the day's new confirmed cases: 18/49, 17/55, 22/53, 28/76, 19/76, 22/66 = **128 of 375 (34.1%)** for
  27 Sep – 2 Oct, against 71 of 256 (27.7%) for 21–25 September. Detection is shifting later in the course of
  infection, which is what happens when transmission outruns case-finding.
* **Health-worker infections continue**: 12 further Congolese health workers recorded infected within two
  reporting days to 1 October (the indicator was not reported at all on 2 October).
* **Ascertainment of deaths is being rationed, not expanded.** Ituri burial alerts 87, 82, 82, 76, 92, 69 on
  27 Sep – 2 Oct with **19, 19, 15, …, 27 and 10 bodies left unswabbed** for want of inputs and teams, mostly
  at Mandima, plus refusals at Bambu; **no household, health establishment or school in Ituri received an
  infection-prevention or hygiene kit at all on 1 or 2 October**; only 7 of 30 identified households were
  decontaminated in North Kivu on 2 October; transport for Ituri's IPC and burial teams in Kilo, Nia-Nia,
  Mandima, Damas and Fataki is listed as insufficient.

*Supporting a stall or a renewed fall:*
* **The fortnight is flat, not rising.** The two-week Rt proxy is 0.96 and the 14-day non-overlapping ratio is
  0.76. W40's ~455 is still below W38's 475. Nothing in the record yet establishes a *new high*.
* **Case-management capacity has expanded and is no longer the binding constraint it was.** Ituri occupancy
  37.2–39.2% of 1,015 beds; North Kivu 63.0–72.3% on its expanded bed base after the Matanda (Katwa) opening
  of 21 September, with 261–271 of its patients in standards-compliant structures; 93.6% of Ituri's patients
  receiving full care on 2 October. The Buta (Bas-Uélé) treatment-centre works and the Kongakonga and
  Bafwasende structures in Tshopo continue.
* **Alert investigation is near-complete**: 100% of validated suspected cases investigated within 24 hours on
  27 Sep, 29 Sep, 1 Oct and 2 Oct (99.0% on 28 Sep, 95.8% on 30 Sep), on alert volumes of 1,812–2,688/day.
* **The periphery is quiet**: Bas-Uélé and Sud Ubangi notified no confirmed case in the five observed days of
  W40, INSP records "a lull in Tshopo relative to the previous 72 hours", and Haut-Uélé is exactly flat
  (17 → 17).
* **Recoveries continue**: 2,070 (26 Sep) → **2,213 (2 Oct)**, 143 in six days.

### 3.6 Intervention effects the evidence supports inside the forecast window

* **Case management / beds (supports a ceiling on the rise, already acting).** The North Kivu bed expansion
  and the Matanda opening are datable to 21–25 September and have held provincial occupancy at 63–72% through
  a 43% rise in its confirmations. Effect plausible from +1 onward, but it reduces onward transmission from
  *admitted* patients only, and 69% of deaths are occurring in the community.
* **Laboratory throughput (two-sided, acting now).** National capacity fell 6.1%/day week-on-week; any
  recovery mechanically lifts the reported curve (§3.4).
* **Vaccination (negligible inside the window).** Front-line-provider and compassionate vaccination only:
  **Ituri cumulative 817 persons as of 30 September, with a temporary ERVEBO stock-out halting the activity in
  the province that day**; Bas-Uélé **1,147 of a 13,202 target (8.7%)** by 2 October with the activity newly
  started at Aketi (1 Oct) and Viadana (2 Oct); Tshopo and Haut-Uélé continuing; **North Kivu — the province
  driving the rebound — had still not started**, with 36,070 front-line workers identified and cold-chain
  equipment arriving. Against a weekly incidence of ~455 confirmed cases and contact lists of 32,654, this
  cannot bend the national curve by +4. I credit it with a small downward contribution in Ituri and the small
  provinces at +3/+4 and **none in North Kivu**.
* **Therapeutics/prophylaxis trials.** A trial exists and was enrolling as of the last WHO weekly. Crude
  cumulative case fatality is flat (48.36% on 26 September, 48.33% on 2 October), so no population-level
  effect is detectable and I price none. No methodological or clinical detail is used.
* **Community engagement, IPC and burials.** Net negative this fortnight: zero kits supplied in Ituri on 1–2
  October, 10–27 bodies unswabbed per day, transport shortfalls in five Ituri zones, 7 of 30 households
  decontaminated in North Kivu, continuing refusals at Bambu and Katwa. This both sustains transmission and
  suppresses its measurement, which is a large part of why `plateau` carries 0.30 throughout.

---

## 4. Growth read — new confirmed deaths

### 4.1 Weekly confirmed deaths and the W40 projection

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W35 | 2,950 − 2,680 = **270** | 0.894 |
| W36 | 3,226 − 2,950 = **276** | 1.022 |
| W37 | 3,510 − 3,226 = **284** | 1.029 |
| W38 | 3,732 − 3,510 = **222** | 0.782 |
| W39 | 3,924 − 3,732 = **192** | 0.865 |
| **W40** | **28 Sep – 4 Oct (5 of 7 days = 156)** | **projected 222 (range 212–248)** | **1.156** |

**W40 death projection.** Five observed days (28 Sep – 2 Oct) total 30+28+36+24+38 = **156** (mean 31.20/day).
Saturday factors over the last five complete weeks: 49/(270/7 = 38.57) = 1.270; 41/39.43 = 1.040;
38/40.57 = 0.937; 23/31.71 = 0.725; 49/(192/7 = 27.43) = 1.787 — sum 5.759, **mean 1.152**. Sunday factors:
39/38.57 = 1.011; 51/39.43 = 1.293; 35/40.57 = 0.863; 33/31.71 = 1.041; 23/27.43 = 0.839 — sum 5.047,
**mean 1.009**. Weekdays carry 7 − 2.161 = 4.839, so m = 156/4.839 = **32.24/day** and **T = 226**. Median
factors (1.040, 1.011) give T = 221; naive 7/5 scaling gives 218. Observed recent weekend death pairs were
92, 73, 56, 72, so W40 lands in **212–248**. I use **222**.

**Rolling non-overlapping 7-day death windows:** Sep 6–12 = **300** · Sep 13–19 = **224** · Sep 20–26 = **202**.
**Trailing 7-day death totals:** 25 Sep **176** (trough), 26 Sep **202**, 27 Sep **192**, 28 Sep **195**,
29 Sep **203**, 30 Sep **219**, 1 Oct **209**, **2 Oct 228**. From 192 (27 Sep) to 228 (2 Oct),
r = ln(1.1875)/5 = 0.171851/5 = **+0.034370/day**, weekly ratio exp(0.240591) = **1.272**, doubling 20.2 days.
Monday–Friday matched: 21–25 Sep = 27+20+20+34+19 = **120**; 28 Sep – 2 Oct = **156**; ratio **1.300**.

### 4.2 Growth rates and Rt proxies, deaths

| Window | Ratio | ln(ratio) | r (/day) | doubling / halving | **Rt proxy** |
|---|---|---|---|---|---|
| 1 week, ISO (192 → 222) | 1.15625 | +0.145182 | **+0.020740** | doubling 33.4 d | **1.34** |
| 1 week, Mon–Fri matched (120 → 156) | 1.30000 | +0.262364 | +0.037481 | doubling 18.5 d | **1.69** |
| Trailing-7, 5-day slope (192 → 228) | 1.18750 | +0.171851 | +0.034370 | doubling 20.2 d | **1.62** |
| 2 weeks (222 → 222) | 1.00000 | 0.000000 | 0.000000 | — | **1.00** |
| 3 weeks (284 → 222) | 0.78169 | −0.246296 | −0.011728 | halving 59.1 d | **0.85** |
| 4 weeks (276 → 222) | 0.80435 | −0.217724 | −0.007776 | halving 89.1 d | **0.90** |

### 4.3 Composition, lethality and lag

* **The entire rise is in community deaths.** Monday–Friday like-for-like, deaths confirmed post-mortem in the
  community went **71 → 108 (+52.1%)** while deaths inside treatment centres went **49 → 48 (−2.0%)**.
  **69.2% of W40's confirmed deaths so far are community deaths.** Facility mortality is flat; mortality
  outside care is rising. That is what an epidemic escaping its case-finding system looks like — and it is
  also the component most hostage to burial-swab capacity, which is failing on 10–27 bodies a day.
* **Weekly deaths ÷ weekly cases:** W38 222/475 = 46.7%; W39 192/383 = 50.1%; W40 222/455 = **48.8%**.
* **Crude cumulative case fatality is flat:** 48.36% (26 Sep) → **48.33% (2 Oct)**. Nothing in the death rise
  is a lethality shift.
* **Case-to-death lag assumed: effectively contemporaneous to one week.** Justified from this series rather
  than from literature: the death curve turned up in the *same* week as the case curve (both trailing-7 series
  bottomed on 25 September and have risen together since), and with ~69% of deaths ascertained post-mortem a
  community death and its confirmation are frequently the same event. Practically, deaths(t) ≈ 0.49 × cases(t)
  fits W40 (0.488) better than deaths(t) ≈ 0.48 × cases(t−1 week) (which predicts 184 against ~222). The
  implication is that the death curve inherits the case rebound immediately: if cases continue at ×1.19, W41
  deaths ≈ 0.49 × 541 ≈ **265**; if cases plateau at ~455, W41 deaths ≈ **223**.

**Read: the death curve has reversed in lockstep with the case curve, slightly more slowly (+15.6% v +18.8%
week-on-week), entirely through post-mortem community ascertainment, with facility deaths flat and crude case
fatality unchanged.** One-week Rt proxy 1.34–1.69, two-week exactly 1.00, three- and four-week 0.85–0.90.

---

## 5. Regime definitions applied this round

The anchor trajectory against which every horizon is judged is:

> **a V-shaped reversal into renewed growth, five to seven days old.** Weekly confirmed cases 586 (W36) → 572
> (W37) → 475 (W38) → 383 (W39) → **~455 (W40, 5 of 7 days observed)**, i.e. −19.4% then +18.8%; trailing-7
> up on five consecutive days from a trough of 375 (25 Sep) to 453 (2 Oct); Monday–Friday matched +27.3%;
> 1-week Rt proxy **1.41–1.62**, 2-week **0.96**, 3-week 0.86, 4-week 0.88; **North Kivu ×1.432 (Rt proxy 2.05,
> doubling 13.5 d, 35.6% of incidence, 10 zones in one day, a 64th national health zone at Alimbongo) and
> Ituri ×1.245 (Rt proxy 1.55, 57.7% of incidence, Mandima still running ~7/day)**; corroborated by national
> testing volume **down 6.1%/day** at positivity **up 4.38 points**, by a patient census that has stopped
> falling, by contact lists growing to 32,654 at 73.1% follow-up (North Kivu 60.2%), and by 34.1% of new
> confirmations being people already dead. **Deaths: 284 (W37) → 222 (W38) → 192 (W39) → ~222 (W40), +15.6%,
> the rise entirely in community deaths (+52.1%) with facility deaths flat.**

Bands (net change at the horizon endpoint versus this anchor; the classifying quantity is the **weekly ratio
at the horizon week**; paths that rise then fall back, or fall then rebound, net to `plateau`):

* **`continued_trend`** — the present renewed growth persists at broadly its present pace and no more: weekly
  ratio at the horizon week in about **[1.08, 1.35]**. Indicative case levels on the central ×1.19 path:
  **+1 ≈ 490–615 (central 541), +2 ≈ 530–830 (central 644), +3 ≈ 575–1,120 (central 766), +4 ≈ 620–1,510
  (central 911)**; deaths on the central ×1.156 path **+1 ≈ 240–300 (central 257), +2 ≈ 265–400 (central 297),
  +3 ≈ 290–540 (central 343), +4 ≈ 315–730 (central 397)**.
* **`plateau`** — the rise **stops**: weekly ratio within about **±8% of 1.0** and a level within ~±10% of the
  current one, i.e. **cases ~410–520** (deaths ~200–245) at the horizon. Net near-zero change versus now. This
  is where "North Kivu's expansion is offset by Ituri's long-run decline", "the rebound is a one-week
  oscillation inside a 400–600 band", and "the response caps the rise without reversing it" all land.
* **`peak_decline`** — a clear peak (W40 or W41) followed by a **consolidated, sustained** decline decisively
  below the continuation path: at least two consecutive weekly ratios **≤ 0.88** and a level **≥ 25% below**
  the simple continuation path — indicatively **cases ≤ ~390 at +2, ≤ ~330 at +3, ≤ ~290 at +4**; deaths
  **≤ ~190 at +2, ≤ ~165 at +3, ≤ ~145 at +4** — with the fall visible in *positivity on stable or rising
  volume* in Ituri and North Kivu together.
* **`reacceleration`** — a substantial *further* upward change relative to a curve that is already growing:
  weekly ratio at the horizon week **≥ 1.35**, or two consecutive weeks each **≥ 1.25**. Concrete mechanisms
  priced: North Kivu continuing at its current 13.5-day doubling through the Beni–Butembo–Katwa–Mabalako
  corridor and adding zones beyond Alimbongo; the Mandima chain extending into neighbouring Ituri zones; a
  national laboratory-throughput recovery from 391 to ~450/day at the current 16.7% yield (worth roughly +7%
  on the reported total as pure detection catch-up); a burial-swab backlog being cleared; a Tshopo, Bas-Uélé,
  Sud Ubangi or urban (Goma, Kisangani) breakout; or an eighth province.

**What would *not* count.** Re-attribution of deaths between health zones inside an unchanged national total is
an artifact, not a regime change. Nor is the one-day file supersession of §2.3.

### 5.1 Central mixture projection (sanity check on the bands)

Apportioning W40 ≈ 455 by observed 28 Sep – 2 Oct shares — Ituri 263, North Kivu 162, Haut-Uélé 24, Tshopo 6 —
and applying weekly factors to get W41:

* *Central (A)* — Ituri ×1.15, North Kivu ×1.30, Haut-Uélé ×1.00, Tshopo ×1.00 → 302 + 211 + 24 + 6 = **543**,
  ratio **1.19**: `continued_trend`. Iterating the same ×1.19 gives **646** at +2, **769** at +3 and **915**
  at +4.
* *Stall (B)* — Ituri ×0.95, North Kivu ×1.10, others ×1.00 → 250 + 178 + 30 = **458**, ratio **1.01**:
  `plateau`.
* *Peak and decline (C)* — Ituri ×0.80, North Kivu ×0.85, Haut-Uélé ×0.85, Tshopo ×0.85 → 210 + 138 + 20 + 5 =
  **373**, ratio **0.82**: `peak_decline`.
* *Sharper acceleration (D)* — Ituri ×1.30, North Kivu ×1.60, Haut-Uélé ×1.20, Tshopo ×1.20 → 342 + 259 + 29 +
  7 = **637**, ratio **1.40**: `reacceleration`.

The four mixtures span **373–637 at +1**, centred **543**.

### 5.2 How the four scenarios become probabilities

Each scenario is blended with weekly reporting noise. The log weekly-ratio standard deviation estimated from
the last eight observed ratios (1.105, 0.880, 0.917, 1.136, 0.976, 0.830, 0.806, 1.188) is
**sd ≈ 0.15** (sum of squared deviations 0.15432 over 7 degrees of freedom → 0.0220 → 0.148). Using the band
cut-points in log space (peak_decline below −0.128; plateau −0.128 to 0.077; continued 0.077 to 0.300;
reacceleration above 0.300) and a normal draw around each scenario's central log-ratio gives the mapping:

| Scenario (central weekly ratio) | → continued | → plateau | → peak_decline | → reaccel |
|---|---|---|---|---|
| A, growth persists (1.19) | 0.540 | 0.244 | 0.020 | 0.197 |
| B, stall (1.00) | 0.281 | 0.548 | 0.148 | 0.023 |
| C, peak and decline (0.80) | 0.023 | 0.278 | 0.700 | 0.001 |
| D, sharper acceleration (1.45) | 0.291 | 0.024 | 0.001 | 0.684 |

(`peak_decline` is trimmed by ~25% in scenarios B and C and the mass moved to `plateau`, because the regime
requires a *clear peak followed by sustained decline*, not a single low week.)

Scenario weights by horizon, from the balance of forces in §3.5–3.6 and §4.3:

| Horizon | A | B | C | D | rationale |
|---|---|---|---|---|---|
| +1 (9 d) | 0.45 | 0.29 | 0.09 | 0.17 | five days of unbroken rise, both epicentres, positivity up on falling volume; C is small because a clear peak cannot be established nine days after a turn |
| +2 (16 d) | 0.30 | 0.30 | 0.20 | 0.20 | drift uncertainty dominates; the response has bent this curve twice before within a fortnight |
| +3 (23 d) | 0.26 | 0.29 | 0.26 | 0.19 | continuation to ~766/week would exceed the outbreak's all-time weekly maximum; capacity, bed base and front-line vaccination begin to bite |
| +4 (30 d) | 0.23 | 0.28 | 0.31 | 0.18 | four weeks of unbroken 19%/week growth is historically unprecedented for this outbreak; C overtakes A |

Products for cases:

| Horizon | continued | plateau | peak_decline | reaccel | sum |
|---|---|---|---|---|---|
| +1 | 0.45(0.540)+0.29(0.281)+0.09(0.023)+0.17(0.291) = **0.376** | 0.45(0.244)+0.29(0.548)+0.09(0.278)+0.17(0.024) = **0.298** | 0.45(0.020)+0.29(0.148)+0.09(0.700)+0.17(0.001) = **0.115** | 0.45(0.197)+0.29(0.023)+0.09(0.001)+0.17(0.684) = **0.212** | 1.001 |
| +2 | **0.309** | **0.298** | **0.191** | **0.203** | 1.001 |
| +3 | **0.283** | **0.299** | **0.230** | **0.188** | 1.000 |
| +4 | **0.262** | **0.300** | **0.263** | **0.175** | 1.000 |

**One documented adjustment at +1:** 0.015 is moved from `peak_decline` to `continued_trend`, because a "clear
peak followed by sustained decline" cannot be *established* by 11 October when the curve turned up on
26 September and the anchor is 2 October. Rounded to two decimals under the coherence constraints this gives
the CSV values of §7.1.

For deaths the same machinery is used with the death drift (log 1.156 = 0.145) and death noise
(sd ≈ 0.14, from ratios 0.823, 0.894, 1.022, 1.029, 0.782, 0.865, 1.156), giving the mapping
A 0.538/0.295/0.025/0.143, B 0.278/0.561/0.142/0.019, C 0.019/0.276/0.705/0.000,
D 0.289/0.021/0.000/0.690, and weights (A, B, C, D) of (0.54, 0.29, 0.07, 0.10) at +1, (0.40, 0.29, 0.17,
0.14) at +2, (0.33, 0.28, 0.25, 0.14) at +3 and (0.29, 0.27, 0.30, 0.14) at +4 — more weight on A at +1 than
for cases, because the death series inherits the case rebound contemporaneously (§4.3), and less weight on D
throughout, because the community component (69% of deaths) is capped by burial-swab capacity that is already
failing on 10–27 bodies a day. **One documented adjustment: +0.03 is moved from `plateau` to `reacceleration`
at every horizon** to price the swab-backlog-clearing step, which produces a jump in the reported death curve
with no change in mortality and which the lognormal noise model does not represent.

---

## 6. Calibration against the mounted previous forecast

`forecasts/turning_points/2026-09-29.csv` anchored on 2026-09-26 (8,067 / 3,901) with horizons +1 2026-10-04,
+2 2026-10-11, +3 2026-10-18, +4 2026-10-25. **+1 (2026-10-04, week W40) is all but resolved**: five of its
seven days are observed and the weekend cannot plausibly change the verdict.

* **The point projections were again accurate.** Last round projected **W39 = 380** (range 369–395) against an
  actual **383** — 0.8% low — and **W39 deaths = 198** against an actual **192** — 3.1% high. The
  day-of-week-factor method continues to work and I have kept it.
* **The +1 regime call was wrong, and wrong in the direction of the tail I had just cut.** Last round's
  `continued_trend` band for cases at +1 was "weekly ratio in about [0.78, 0.92], i.e. roughly 296–350
  cases"; `plateau` was ~345–420; `reacceleration` was "≥10% above the current ~380", i.e. ≥418. Observed
  W40 ≈ **455 (445–490 on any weekend)** — **`reacceleration` realised**, the bucket I had just cut from 0.21
  to **0.15**. For deaths the `continued_trend` band was 155–186 and `reacceleration` ≥ ~220; observed W40 ≈
  **222 (212–248)** — again at or above the `reacceleration` threshold, priced at **0.16**.
* **Why I got it wrong.** I treated one week of *falling positivity on rising volume in both epicentres* as
  sufficient evidence that the decline was structural, and I cut `reacceleration` on that basis even though
  the list of live upside mechanisms was long and unresolved: a fresh 25-case Mandima cluster, contact
  follow-up at 74.7%, 9–25 bodies a day unswabbed, North Kivu with no bed at Butembo or Katwa and no
  vaccination started, Beni +130.6% over WHO's 21 days. **Three of the four upside triggers I myself listed
  then fired within the week**: North Kivu positivity went the wrong way (my indicator #3 asked for two weeks
  below 10%; it went to 15.4% and then 28.4%), a 64th health zone appeared (#9, Alimbongo), and contact
  follow-up slid below the level I flagged (#4, 73.1%). The one mechanism I had weighted most heavily — an
  Ituri laboratory-throughput catch-up producing a *reported* jump (#1) — **did not** happen: Ituri tested
  7.9% *less*. So the realised rise is substantive, not a detection artifact.
* **Changes made as a result:**
  1. **The anchor regime is re-defined from "established decline" to "renewed growth".** Every band in §5 is
     rebuilt around a rising curve; `continued_trend` now means continued *growth*.
  2. **`continued_trend` cut below 0.40 at every horizon** (0.47 → **0.39** for cases at +1; 0.51 → **0.40**
     for deaths). The current regime is a five-day-old upswing — the least persistent kind of anchor this
     series has ever had.
  3. **`reacceleration` raised** for cases from 0.15/0.17/0.18/0.17 to **0.21/0.20/0.19/0.18**, and for deaths
     from 0.16/0.17/0.17/0.16 to **0.18/0.19/0.18/0.17**, with a named mechanism for each (§5).
  4. **`plateau` raised to a flat 0.30 for cases (0.29–0.32 for deaths) at every horizon.** This is the
     deliberate structural lesson of being whipsawed three rounds running: the single most reliable feature of
     this series is *mean reversion into a 400–600 cases/week band*, not the direction of the latest week.
     Holding `plateau` constant across horizons, rather than letting it decay, is the explicit hedge.
  5. **Methodological.** I will no longer let one week of positivity-against-volume movement push a change
     bucket below ~0.20 while several named upside (or downside) mechanisms remain unresolved. Positivity
     against volume remains the best *diagnostic of whether a move is real*; it is a poor *predictor of
     persistence*. Both of the last two rounds confirm the first half and refute the second.
  6. **Standing data checks retained and extended**: the auxiliary isolation column is now re-validated against
     the narrative census each round (§2.3, it passes for 1–2 October), and the superseded-report register is
     reconciled against the daily narrative (§2.3).

---

## 7. Probabilities and their justification

### 7.1 Cases

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | **any** |
|---|---|---|---|---|---|---|---|
| +1 | 2026-10-11 | 9 | **0.39** | 0.30 | 0.10 | 0.21 | **0.61** |
| +2 | 2026-10-18 | 16 | **0.31** | 0.30 | 0.19 | 0.20 | **0.69** |
| +3 | 2026-10-25 | 23 | **0.28** | 0.30 | 0.23 | 0.19 | **0.72** |
| +4 | 2026-11-01 | 30 | **0.26** | 0.30 | 0.26 | 0.18 | **0.74** |

* **`continued_trend` is modal at +1 (0.39) and decays to 0.26 by +4.** Simple persistence of the present
  +19%/week glide is the single most likely individual outcome one week out: the trailing-7 has risen on five
  consecutive days, the rise is present in both epicentres at ratios 1.245 and 1.432, and it is corroborated
  by positivity rising 4.38 points on a *contracting* testing base. It is nonetheless well below the 0.47 of
  the last two rounds, because a five-day-old upswing is a far weaker anchor than a two-week-old trend, and
  because continuation to +4 (~911 cases/week) would be half again the outbreak's all-time weekly maximum.
* **`plateau` is held flat at 0.30 and is the modal bucket at +3 and +4.** This is the home of the
  mean-reversion hypothesis: the weekly series has oscillated 475 → 383 → 455 in three weeks, the **two-week
  Rt proxy is 0.96** and the 14-day non-overlapping ratio 0.76, so at a fortnight's range the curve is simply
  flat. It is also where the two genuine offsetting forces sit — North Kivu's 13.5-day doubling against
  Ituri's much longer-run decline (WHO's last independent 21-day accounting had Ituri at −25.8%), and a
  response that keeps adding beds and laboratories while kits, transport and burial swabbing fail.
* **`reacceleration` runs 0.21 / 0.20 / 0.19 / 0.18 — raised from last round and justified by four named
  mechanisms.** (i) **North Kivu**: ×1.432 Mon–Fri, positivity 9.82% → 15.43% with 28.4% on the last day,
  10 health zones in a single day, its 17th zone (Alimbongo) newly affected, contact follow-up **60.2%**,
  reporting completeness down to 81.0%, case fatality 59.3% and **no front-line vaccination started**.
  (ii) **Mandima and the Ituri periphery**: 36 cases in five days from a zone that ran 1–5/day a fortnight ago,
  with 10–27 bodies a day unswabbed there for want of inputs and teams. (iii) **A laboratory-throughput
  recovery** from 391 to ~450/day at 16.7% yield — worth ~+7% on the reported total as pure detection
  catch-up. (iv) **New foci**: Tshopo (where confirmed cases have left a treatment centre without
  authorisation), Bas-Uélé (still no standards-compliant centre and no ambulance), Sud Ubangi, or an urban
  breakout. It eases only slightly with horizon because these mechanisms do not expire.
* **`peak_decline` climbs 0.10 → 0.26 and ties `continued_trend` at +4.** It is deliberately low at +1: a
  *clear peak followed by sustained decline* cannot be established nine days after the curve turned up, and
  the last five observed days all went the other way. It rises because the capacity picture genuinely improved
  (Ituri at 37–39% occupancy on 1,015 beds; North Kivu holding 63–72% through a 43% case rise; the Buta,
  Kongakonga and Bafwasende structures advancing), because front-line vaccination is spreading through Ituri,
  Tshopo, Bas-Uélé, Haut-Uélé and Sud Ubangi, because the three- and four-week Rt proxies are still 0.86–0.88,
  and because this response has twice bent this curve inside a month.
* Non-monotonicity is permitted and used: `continued_trend` falls, `peak_decline` rises, `plateau` is flat,
  `reacceleration` eases slightly.

### 7.2 Deaths

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | **any** |
|---|---|---|---|---|---|---|---|
| +1 | 2026-10-11 | 9 | **0.40** | 0.32 | 0.10 | 0.18 | **0.60** |
| +2 | 2026-10-18 | 16 | **0.34** | 0.30 | 0.17 | 0.19 | **0.66** |
| +3 | 2026-10-25 | 23 | **0.30** | 0.30 | 0.22 | 0.18 | **0.70** |
| +4 | 2026-11-01 | 30 | **0.28** | 0.29 | 0.26 | 0.17 | **0.72** |

`any_substantial_change` is below the case value at every horizon (0.60 < 0.61, 0.66 < 0.69, 0.70 < 0.72,
0.72 < 0.74).

* **`continued_trend` is slightly more strongly modal than for cases at +1 (0.40 v 0.39).** The death series
  now moves contemporaneously with cases (§4.3), so a case curve that has already risen to ~455 mechanically
  carries W41 deaths toward 220–265 — inside the band. Its own drift (+15.6%) sits mid-band rather than at the
  edge.
* **`plateau` 0.32 / 0.30 / 0.30 / 0.29** — the "deaths settle at roughly 200–245 a week" reading. It is
  slightly higher than for cases at +1 because the death two-week Rt proxy is *exactly* 1.00 and because the
  31% facility component is flat and stable, damping both tails.
* **`reacceleration` 0.18 / 0.19 / 0.18 / 0.17, and above `peak_decline` until +3.** The composition argument
  is the whole of it: **69.2% of W40's confirmed deaths are community deaths ascertained post-mortem**, that
  component rose **52.1%** week-on-week while facility deaths were flat, Ituri is failing to swab 10–27 bodies
  a day at Mandima and elsewhere, no hygiene or IPC kit at all was supplied in Ituri on 1–2 October, and burial
  teams in five Ituri zones lack transport. A backlog of unswabbed community deaths that is later cleared
  produces a step in the reported death curve with no change in mortality — exactly the shape of 26 September
  (49 deaths) and of 2 October (38 deaths, 16 of them in treatment centres, the highest facility count of the
  week).
* **`peak_decline` 0.10 → 0.26.** Supported by flat facility deaths (−2.0%), flat crude case fatality
  (48.36% → 48.33%, so nothing in the rise is a lethality artifact), the three- and four-week Rt proxies of
  0.85–0.90, North Kivu's standards-compliant share of hospitalised patients rising to 261–271 of 364, and
  recoveries continuing at ~24/day. Held at 0.10 at +1 for the same reason as for cases.

---

## 8. Leading indicators to watch (would revise these numbers fastest)

1. **The 3–4 October weekend, and whether the trailing-7 keeps rising past 453.** W40 rests on two projected
   days. A weekend pair below ~110 would put W40 at ~436 and weaken the whole re-acceleration read; a pair
   above ~160 would put it near 490 and push `reacceleration` above 0.25 at +1.
2. **North Kivu positivity against volume — now the single most informative pair.** 15.43% on 150.4
   samples/day (28 Sep – 2 Oct), with **28.4% on 2 October alone**, against 9.82% on 165.0/day the week
   before. **Two more weeks above 15% on ≥150 samples/day would push `reacceleration` above 0.25 at +2/+3; a
   fall back below 10% on ≥160/day would move mass decisively to `peak_decline`.**
3. **North Kivu's geographic front.** Alimbongo is the 64th zone and the province is now at 17 of 34. A 65th
   or 66th zone — especially Goma, Lubero or anything on the Butembo–Beni axis — would raise `reacceleration`.
4. **Contact follow-up, and especially North Kivu's 60.2%.** National 73.1% on 32,654 contacts. A recovery
   sustained above 85% would make a `peak_decline` credible; a slide below 65% nationally would mean the curve
   is being read through a narrowing window and would raise both `plateau` and `reacceleration`.
5. **Ituri laboratory throughput.** 209.2 samples/day at 17.97% yield, against 227.2 at 13.29% the week before
   and 305.8 at 14.15% on 7–10 September. A return toward 300/day at ~18% would add roughly +80 cases/week as
   detection catch-up and should be read as such, not as new transmission.
6. **Mandima.** 36 cases in the five Mon–Fri days (11, 6, 1, 14, 4), cumulative 156 cases and 79 deaths, with
   10–27 bodies a day going unswabbed there. Three more days above ~10 would consolidate `reacceleration`;
   a fall to ≤2/day for a week would confirm a closed chain being mopped up.
7. **The community versus facility death split.** +52.1% against −2.0%, 69.2% community. A further surge in
   community deaths on *flat* burial alerts (87, 82, 82, 76, 92, 69) would be a swab backlog clearing, not a
   mortality change; a rise in burial alerts themselves would be the opposite.
8. **Patient census and admissions-versus-exits.** Ituri 378 and North Kivu 364 on 2 October, both having
   stopped falling. A census that resumes falling while confirmations keep rising would be the first sign the
   reported rise is detection-side.
9. **Vaccination reaching North Kivu, and the Ituri stock-out.** Ituri's front-line activity was *halted* by a
   temporary ERVEBO stock-out on 30 September at a cumulative 817 persons; North Kivu, the province driving
   the rebound, had still not started (36,070 identified). A start in North Kivu, resolution of the Ituri
   stock-out, or any move from front-line-worker to ring vaccination of contacts anywhere would raise
   `peak_decline` at +3/+4.
10. **Front-line-provider infections.** 12 further infected within two reporting days to 1 October, and the
    indicator not reported at all on 2 October. Sustained nosocomial transmission is a classic driver of
    second waves in this setting.
11. **WHO external situation report 20 (and 21).** Absent from the repository this round. The first WHO weekly
    covering 21 September onward will be the first fully independent confirmation (or refutation) of both W39's
    trough and W40's rebound, and of the 21-day provincial picture.

---

## 9. Key uncertainties

* **The anchor is four days stale.** The series ends 2 October and forecast_date is 6 October; 3, 4 and 5
  October are unobserved here. With a curve that has just turned, a three-day blind window is material: the
  regime could have changed again before the first horizon is even approached. `days_from_anchor` of 9/16/23/30
  is one day longer than in recent rounds for the same reason.
* **W40 rests on two projected weekend days.** 326 of 455 is observed. The projection method has been accurate
  three rounds running (W38 within 1.1%, W39 within 0.8%), and the *direction* is robust across every
  plausible weekend (445–490, ratio 1.16–1.28), but the magnitude is not.
* **Was W39's trough artificially low?** If 21–25 September was depressed by reporting rather than epidemiology,
  part of W40's rise is mechanical rebound. The test runs against that reading: W39 analysed **more** samples
  per day (417.0) than W40 (391.4), so the detection window was *wider* in the trough week. I therefore treat
  the rebound as predominantly genuine, but I cannot exclude a component of catch-up, and it is one reason
  `plateau` carries 0.30 rather than less.
* **No independent weekly cross-check this round.** Last round the series was validated exactly against four
  WHO quantities. There is no WHO report 20 in the repository; only Africa CDC's 2 October brief corroborates,
  and only on the health-zone count.
* **The death metric remains the more fragile of the two.** With 69.2% of confirmed deaths ascertained by
  post-mortem swab, 10–27 bodies a day going unswabbed, zero IPC/hygiene kits supplied in Ituri on 1–2 October
  and burial-team transport short in five zones, the death curve can step in either direction for purely
  operational reasons.
* **Repeated whipsaw.** The anchor regime has now been redefined five times in eleven rounds (growth →
  plateau → decline → plateau-with-handover → decline → **renewed growth**). Each redefinition was forced by
  the data, and each time the previous round's modal call was being contradicted within a week. The flat 0.30
  `plateau` weight is the explicit hedge against doing this again; so is capping `continued_trend` below 0.40
  even where the five-day momentum looks compelling.
* **Generation-time convention.** Tg = 14 d. With Tg = 12 d the one-week case Rt proxy is exp(0.024610 × 12) =
  **1.34**; with Tg = 16 d it is **1.48**. North Kivu's weekly proxy ranges 1.85 (Tg = 12) to 2.27 (Tg = 16),
  Ituri's 1.46 to 1.65. The qualitative read — national Rt clearly above 1 on the most recent week's reported
  counts, North Kivu far above it — is robust across that range, as is the two-week proxy sitting at ~1.
* **The `continued_trend` / `reacceleration` boundary is fine when the current regime is itself growth.**
  I have resolved it, as the mirror of the last three rounds' `continued_trend` / `peak_decline` boundary, by
  requiring `reacceleration` to mean a weekly ratio ≥ 1.35 at the horizon week or two consecutive weeks
  ≥ 1.25 — a *further* steepening, not merely continued growth.
* **Insecurity, resistance and resourcing remain two-sided.** Refusals of burial swabs at Bambu and Katwa,
  confirmed cases leaving a treatment centre without authorisation in Mangobo (Tshopo), a validated
  point-of-control alert untransferred at Mankoko 2 (Mambasa), zero kit supply in Ituri, 7 of 30 households
  decontaminated in North Kivu. These sustain transmission while suppressing reported counts, so a
  deterioration can move the reported curve either way.

---

## 10. Self-check

* `continued_trend + any_substantial_change = 1` at all 8 (metric, horizon) cells:
  cases 0.39+0.61, 0.31+0.69, 0.28+0.72, 0.26+0.74; deaths 0.40+0.60, 0.34+0.66, 0.30+0.70, 0.28+0.72. **OK**
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 8 cells (exact):
  cases 0.30+0.10+0.21 = 0.61, 0.30+0.19+0.20 = 0.69, 0.30+0.23+0.19 = 0.72, 0.30+0.26+0.18 = 0.74;
  deaths 0.32+0.10+0.18 = 0.60, 0.30+0.17+0.19 = 0.66, 0.30+0.22+0.18 = 0.70, 0.29+0.26+0.17 = 0.72. **OK**
* All probabilities in [0.10, 0.74]; none outside [0, 1]; no 0.00 and no 1.00. **OK**
* Every regime is read as the **net change in new cases (or new deaths) at the endpoint versus now**, with the
  weekly ratio at the horizon week as the classifying quantity; no monotonicity forced across horizons
  (`continued_trend` falls, `peak_decline` rises, `plateau` is flat, `reacceleration` eases slightly). **OK**
* Death `any_substantial_change` below case `any_substantial_change` at every horizon
  (0.60<0.61, 0.66<0.69, 0.70<0.72, 0.72<0.74). **OK**
* **40 rows** plus header; header exactly
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`;
  `country` = `DRC` on every row; `metric` ∈ {cases, deaths}; `event` ∈ the five permitted values. **OK**
* Horizon dates are the first four Sundays strictly after forecast_date 2026-10-06 (a Tuesday): 2026-10-11,
  2026-10-18, 2026-10-25, 2026-11-01, matching the runtime contract. **OK**
* `days_from_anchor` measured from 2026-10-02: 9, 16, 23, 30 (2 Oct → 31 Oct = 29 days, +1 = 30 to 1 Nov).
  **OK**
* Every current-outbreak figure traces to a file read this round:
  `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`, `data/spread-summaries/spread_summary.json`,
  `data/npi-summaries/npi_summary.json`, `data/context-summaries/context_summary.json`,
  `data/context-summaries/screened_reports.json`, `data/pharma-summaries/pharma_summary.json`, or (explicitly
  labelled where used, namely the 21–25 September provincial daily splits and the W35–W39 day-of-week factors,
  both re-verified against this round's reads) the mounted prior
  `reasoning/2026-09-29_turning-point-forecast.md`. All arithmetic above is done by hand and shown; no script
  was written or run. **OK**
