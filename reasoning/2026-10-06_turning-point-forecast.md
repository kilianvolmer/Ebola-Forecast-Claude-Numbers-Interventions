# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak, DR Congo

**forecast_date:** 2026-10-06 (pipeline runtime contract; a Monday)
**Information cutoff:** 2026-10-06T06:00Z — nothing published after this time is used.
**Output CSV:** `forecasts/turning_points/2026-10-06.csv` (40 rows = 1 country × 2 metrics × 5 events × 4 horizons)
**Scope:** **DRC only.** Other countries enter the pipeline only through the separate spillover forecast.
**Previous round (in-repo, scored in §6):** `forecasts/turning_points/2026-09-29.csv`, `reasoning/2026-09-29_turning-point-forecast.md`.
**Round:** eleventh (previous: 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29).

This forecast estimates the **probability that the shape of the curve of new reported confirmed cases (and,
separately, new confirmed deaths) changes** at four point-in-time weekly snapshots. It is a regime
classification, not a count forecast; the weekly counts below are scaffolding for the regime bands, not
predictions to be read off.

> **Headline change from last round: the regime has flipped.** Last round I called an established, two-week,
> laboratory-corroborated decline and put only 0.15 on `reacceleration` at +1. The six reporting days since
> have reversed it. The trailing-7-day case total bottomed at **375 on 25 September** and has risen on every
> one of the last six days to **453 on 2 October (+20.8%)**; like-for-like Monday–Friday confirmations went
> **256 → 326 (+27.3%)**; deaths went **120 → 156 (+30.0%)**. Decisively, this happened on **fewer** samples
> (417.0 → 391.4 per day, −6.1%) at **much higher** positivity (12.28% → 16.66%, +4.38 points), in **both**
> epicentres at once (Ituri +24.5% on −7.9% volume; North Kivu +43.2% on −8.8% volume), with the **first new
> health zone since 18 September** (Alimbongo, North Kivu, 2 October) and with North Kivu **out-notifying
> Ituri for the first time** (33 vs 28 on 2 October). I therefore re-anchor on a **rising** curve, cut
> `peak_decline` hard at short lead, and raise `plateau` to the largest change bucket at +1.

---

## 1. Sources actually read this round

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC national cumulative confirmed cases / deaths / recoveries, daily, 2026-05-14 → **last row 2026-10-02 (8,442 / 4,080 / 2,213)**. Every weekly, rolling and trailing calculation below is built from this single series. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. The GitHub INRB-UMIE/BDBV2026-Data cache was **downloaded this run and runs to 2026-10-02 (8,442 / 4,080 / 2,213 recovered / 846 in isolation)**. Unlike last round, **the last six rows are not PDF fallback parses** — the only `insp_fallback` entry is a 2026-10-01 record with empty `values`, superseded by the GitHub series. Standing `parser_preferred_overrides` at 2026-08-08 and 2026-08-25 unchanged. |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 953, INSP SitRep-by-SitRep through **N°141, reporting day 2 Oct**); Ituri (1898), Mongbwalu (2611), Rwampara (3339), Bunia (4087), Nyankunde (4907), North Kivu (5840), Butembo (6428), Katwa (7066), Bambu (7652), **Mandima (15401)**. Daily provincial and health-zone splits, new-health-zone declarations. |
| `data/npi-summaries/npi_summary.json` | **Laboratory record (3501) — the load-bearing series this round**: daily national and provincial samples analysed and positives to 2 Oct. Alert cascade (823), contact follow-up (1835), Ituri safe burial (2693), case-management/infrastructure (4597), treatment/isolation census (5720), logistics (6513), points of entry (7391), North Kivu decontamination rings (8615), Ituri community engagement (10021), triage (11620), Ituri rings (13243), North Kivu burials (13846), North Kivu IPC (14315), North Kivu risk communication (15346), Tshopo (18713), Haut-Uélé (19276, 19934), MHPSS (20546), PSEA (21481). |
| `data/context-summaries/context_summary.json` | Treatment-infrastructure record (1715), Ituri IPC-kit record (2324), contact-follow-up interpretation (5521), points of entry (6320), case-management/bed record (13281), Ituri safe-burial/refusal record (13865), mobility/point-of-entry (16459), North Kivu IPC (17763), **death-based ascertainment record (18142)**, provincial case-fatality record (18781), community-refusal record (19557), community-feedback record (19911), **INSP key-messages record (21259)**, MHPSS (23213), North Kivu alerts (23513), Haut-Uélé (24967), **national laboratory-positivity record (32698)**, Ituri positivity history (8335). |
| `data/pharma-summaries/pharma_summary.json` | Tshopo continuity of care (298), admissions/exits census (2245), clinical-research record (4691, 4943), **North Kivu vaccination-preparation record (6863)**, Bas-Uélé case-management gap (6749), **vaccination-coverage record (7216)**, Tshopo logistics (7870, 8012), Bas-Uélé logistics (8378). |
| `data/context-summaries/screened_reports.json`, `data/spread-summaries/screened_reports.json` | Report calendar: INSP decks for reporting days through **2026-10-01** (screened 2026-10-03/05) and Africa CDC sitreps through **2026-10-02** (screened 2026-10-06, i.e. today). **The newest WHO AFRO external situation report in the repository is still `2026-09-20_afro_who_reports.pdf` (report 19)** — report 20 has not arrived, so there is no independent weekly cross-check of W39 or W40. Nothing later than the cutoff. |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register; checked, no effect this round. |
| `reasoning/2026-09-29_turning-point-forecast.md`, `forecasts/turning_points/2026-09-29.csv` | Prior round: scored in §6, and the source of the 21–26 September provincial case and laboratory splits quoted below (explicitly labelled where used). |

**Authority rule.** INSP daily situation reports are authoritative for the daily series; WHO AFRO weeklies are
authoritative for weekly and 21-day accounting. No WHO-weekly figure is mixed with a daily figure inside any
ratio. Because no WHO weekly newer than 20 September exists in the repository, all 21-day arithmetic in §3.2
is **my own hand computation on the INSP daily series**, labelled as such, not a quoted WHO figure.

**Safety boundary.** Only population-level surveillance counts, testing *volumes and positivity rates*,
bed/patient census totals, burial-alert and contact-follow-up percentages, and high-level intervention status
(a treatment centre opened; a vaccination campaign started, interrupted or not yet begun; a trial exists) are
used. No laboratory, sampling, diagnostic, clinical, treatment, dosing or experimental-design detail is
retrieved, restated or inferred, and none is needed for this forecast. Where a source mixes such material
with epidemiological findings, only the high-level population-level finding is used.

---

## 2. Anchor, reconciliation and data integrity

### 2.1 Anchor

The latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths
is the last row of `DRC_numerical_data_daily.csv`:

> **anchor_date = 2026-10-02; anchor = 8,442 cumulative confirmed cases and 4,080 cumulative confirmed
> deaths** (crude case fatality 4,080/8,442 = **48.33%**), with 2,213 recoveries and 846 patients in
> isolation/ETC.

The qualitative record's most recent INSP report (N°141, published 3 Oct) is *for* the reporting day of
2 October and agrees with the CSV exactly (8,442 / 4,080 / 2,213 / 846). There is no newer reporting day in
the repository.

**Horizons** (first four Sundays strictly after forecast_date 2026-10-06, a Monday):

| horizon | horizon_date | days_from_anchor (from 2026-10-02) | ISO week ending |
|---|---|---|---|
| +1 | 2026-10-11 | 11 − 2 = **9** | W41, 5–11 Oct |
| +2 | 2026-10-18 | 18 − 2 = **16** | W42, 12–18 Oct |
| +3 | 2026-10-25 | 25 − 2 = **23** | W43, 19–25 Oct |
| +4 | 2026-11-01 | (31 − 2) + 1 = **30** | W44, 26 Oct – 1 Nov |

Sunday week-endings are confirmed by the WHO weekly calendar (reports dated 09-06, 09-13, 09-20).

### 2.2 Reconciliation — exact on every one of the last six days

Reporting-day series 26 Sep – 2 Oct (cumulative cases / cumulative deaths), from the CSV:
26 Sep 8,067/3,901 · 27 Sep 8,116/3,924 · 28 Sep 8,171/3,954 · 29 Sep 8,224/3,982 · 30 Sep 8,300/4,018 ·
1 Oct 8,376/4,042 · **2 Oct 8,442/4,080**.

Published daily new confirmations 27 Sep – 2 Oct (SitRep N°136–141): **49, 55, 53, 76, 76, 66**.
Published daily confirmed deaths: **23, 30, 28, 36, 24, 38**.

* Cases: 49+55+53+76+76+66 = **375**, and 8,442 − 8,067 = **375**. Exact.
* Deaths: 23+30+28+36+24+38 = **179**, and 4,080 − 3,901 = **179**. Exact.
* **Provincial sums close on every day:** 27 Sep Ituri 27 + NK 18 + Haut-Uélé 4 = 49 ✓; 28 Sep 36+12+5+Tshopo 2 = 55 ✓;
  29 Sep 32+17+4 = 53 ✓; 30 Sep 43+31+2 = 76 ✓; 1 Oct 49+23+3+Tshopo 1 = 76 ✓; 2 Oct **NK 33 + Ituri 28 + Haut-Uélé 3 + Tshopo 2 = 66** ✓.
* **Community / intra-CTE death splits close on every day:** (18+5), (17+13), (22+6), (28+8), (19+5), (22+16)
  = 23, 30, 28, 36, 24, 38 = **179** ✓.
* **Each day's national laboratory positives equal that day's new confirmations** — 49, 55, 53, 76, 76, 66 —
  and so do the provincial positives (e.g. 2 Oct Ituri 28/28, North Kivu 33/33, Haut-Uélé 3/3, Tshopo 2/2).
  Positivity below is therefore a clean case-finding yield, not a re-sampling artifact.

**There is no reconciliation batch anywhere in W39 or W40.** The 22 July harmonisation (+272 cases / +174
deaths) remains the only such event in the outbreak.

### 2.3 Last round's parser mis-assignment has cleared

Last round I found that `national_suspected_cases_in_isolation` had been filled with that day's *sample*
counts on 23–25 September. **That defect is not present in the current rows.** The CSV reads 851 (29 Sep),
842 (30 Sep), **869 (1 Oct)** and **846 (2 Oct)**; the narrative census reports **869 patients in
isolation/ETC on 1 October** and **846 on 2 October**, an exact match. Provincial sums also close
(2 Oct: Ituri 378 + North Kivu 364 + Tshopo 14 + Bas-Uélé 16 + Haut-Uélé 74 = 846). The auxiliary columns are
usable again; I keep the check as a standing item.

### 2.4 Right-truncation

The current ISO week **W40 (28 Sep – 4 Oct) is five-sevenths observed** (28 Sep – 2 Oct). Its total is
projected in §3.1. The previous three rows come from the GitHub cache rather than from PDF fallback parses,
which is a modest improvement in provenance over last round.

---

## 3. Growth read — new confirmed cases

### 3.1 Weekly (Mon–Sun) confirmed cases, and the W40 projection

Daily new confirmed cases, by difference of the cumulative column:

| | Mon | Tue | Wed | Thu | Fri | Sat | Sun | **Total** |
|---|---|---|---|---|---|---|---|---|
| W36 (31 Aug–6 Sep) | 86 | 64 | 92 | 94 | 86 | 82 | 82 | **586** |
| W37 (7–13 Sep) | 71 | 86 | 99 | 80 | 91 | 87 | 58 | **572** |
| W38 (14–20 Sep) | 87 | 59 | 71 | 66 | 73 | 58 | 61 | **475** |
| W39 (21–27 Sep) | 40 | 47 | 70 | 56 | 43 | 78 | 49 | **383** |
| W40 (28 Sep–4 Oct) | 55 | 53 | 76 | 76 | 66 | — | — | **326 of 7 days** |

Checks against the cumulative column: 6,686−6,100 = 586 ✓; 7,258−6,686 = 572 ✓; 7,733−7,258 = 475 ✓;
8,116−7,733 = **383** ✓ (last round I *projected* 383 as 380 — see §6); 8,442−8,116 = **326** ✓.

**W40 projection.** Five observed days (Mon–Fri) total **326** (mean 65.20/day). Saturday and Sunday factors
= that day's count ÷ that week's daily mean, averaged over the seven complete weeks W33–W39:

* Saturday: 102/91.43 = 1.1156 (15 Aug); 56/80.43 = 0.6963; 96/73.71 = 1.3023; 82/83.71 = 0.9795;
  87/81.71 = 1.0647; 58/67.86 = 0.8547; **78/54.71 = 1.4256 (26 Sep)**. Sum 7.4388, mean **f_Sat = 1.0627**.
* Sunday: 76/91.43 = 0.8313; 70/80.43 = 0.8703; 59/73.71 = 0.8004; 82/83.71 = 0.9795; 58/81.71 = 0.7098;
  61/67.86 = 0.8990; **49/54.71 = 0.8956 (27 Sep)**. Sum 5.9858, mean **f_Sun = 0.8551**.

With T the week total and m = T/7, the five weekday days are 7m − (1.0627 + 0.8551)m = **5.0822 m = 326**, so
m = **64.15/day**, Saturday 3 Oct ≈ 68, Sunday 4 Oct ≈ 55, and **T = 7m = 449**. Naive 7/5 scaling gives
326 × 7/5 = **456**; the Mon–Fri share of the week has averaged 72.1% over W36–W38, which implies
326/0.721 = **452**. A low weekend (factors 0.696/0.710) gives **408**; a high weekend (1.426/0.980) gives
**497**. **I use 449 and carry the 408–497 range into the bands.**

**W40/W39 = 449/383 = 1.172 → +17.2% week-on-week**, the first weekly rise since W36.

**Rolling non-overlapping 7-day windows (observation only, no projection):**
12–18 Sep = 7,614 − 7,113 = **501** · 19–25 Sep = 7,989 − 7,614 = **375** · **26 Sep – 2 Oct = 8,442 − 7,989 = 453**.
Ratios **0.749** then **1.208 (+20.8%)**.

**Trailing 7-day total, day by day (cum(D) − cum(D−7)):** 18 Sep 501 · 19 Sep 472 · 20 Sep 475 · 21 Sep 428 ·
22 Sep 416 · 23 Sep 415 · 24 Sep 405 · **25 Sep 375 (trough)** · 26 Sep 395 · 27 Sep 383 · 28 Sep 398 ·
29 Sep 404 · 30 Sep 410 · 1 Oct 430 · **2 Oct 453**. **Six consecutive daily increases**, 375 → 453 in seven
days.

**Like-for-like Monday–Friday** (the cleanest day-of-week-matched comparison available):
W38 356 → W39 256 (**0.719**) → W40 326 (**1.273**). The reported curve made a V.

### 3.2 Growth rates and Rt proxies, cases

r = ln(ratio)/n days; **Rt proxy = exp(r × Tg) with Tg = 14 days**. Tg = 14 d is the modelling convention I
have used in every round of this series for Bundibugyo-virus Ebola disease; it is a convention, not a
measurement, and the sensitivity is given in §9.

| Window | Ratio | ln(ratio) | r (/day) | doubling/halving | **Rt proxy** |
|---|---|---|---|---|---|
| 1 week, ISO (383 → 449) | 1.17232 | +0.158937 | **+0.022705** | double 30.5 d | **1.37** |
| 1 week, rolling (375 → 453) | 1.20800 | +0.188932 | +0.026990 | double 25.7 d | **1.46** |
| 1 week, Mon–Fri (256 → 326) | 1.27344 | +0.241746 | +0.034535 | double 20.1 d | **1.62** |
| 2 weeks (475 → 449) | 0.94526 | −0.056297 | −0.004021 | halve 172 d | **0.95** |
| 3 weeks (572 → 449) | 0.78497 | −0.242191 | −0.011533 | halve 60.1 d | **0.85** |
| 4 weeks (586 → 449) | 0.76621 | −0.266383 | −0.009514 | halve 72.9 d | **0.88** |
| 14-day non-overlapping (1,092 → 828) | 0.75824 | −0.276837 | −0.019774 | halve 35.1 d | **0.76** |
| 21-day, own computation (1,655 → 1,329) | 0.80302 | −0.219395 | −0.010447 | halve 66.3 d | **0.86** |

(14-day windows: 5–18 Sep = 7,614 − 6,522 = **1,092**; 19 Sep – 2 Oct = 8,442 − 7,614 = **828**. 21-day
windows: 22 Aug – 11 Sep = 7,113 − 5,458 = **1,655**; 12 Sep – 2 Oct = 8,442 − 7,113 = **1,329**, i.e.
**−19.7%** — my own hand computation on the INSP series, *not* a WHO figure; no WHO weekly newer than
20 September exists in the repository.)

**Read: the reported national case curve has turned upward.** Every window of one week or shorter is now
clearly above 1 (Rt proxy 1.37–1.62); every window of two weeks or longer is still below 1 (0.76–0.95). That
is the signature of a **rebound out of a trough**, not of uninterrupted growth: the level (453/week on the
rolling window) is still 10% below the 501 of two weeks ago and 23% below the W36 peak of 586, but the
direction has reversed and the last six daily readings all point the same way.

### 3.3 Provincial decomposition — both epicentres turned, and North Kivu overtook Ituri

Like-for-like Monday–Friday windows (21–25 Sep against 28 Sep – 2 Oct; weekends excluded on both sides).
The 21–25 September provincial splits are from last round's reconciliation of SitRep N°130–134 and are
re-checked here against the laboratory record, which reports the same provincial positives.

| Province | 21–25 Sep | /day | 28 Sep – 2 Oct | /day | ratio | r (/day) | Rt proxy | share (28 Sep–2 Oct) |
|---|---|---|---|---|---|---|---|---|
| Ituri | 151 | 30.2 | **188** | **37.6** | **1.245** | +0.043897 | **1.85** | **57.7%** |
| North Kivu | 81 | 16.2 | **116** | **23.2** | **1.432** | +0.071488 | **2.72** | **35.6%** |
| Haut-Uélé | 17 | 3.4 | 17 | 3.4 | 1.000 | 0 | 1.00 | 5.2% |
| Tshopo | 4 | 0.8 | 5 | 1.0 | 1.250 | — | — | 1.5% |
| Bas-Uélé | 2 | 0.4 | 0 | 0.0 | 0 | — | — | 0.0% |
| Sud Ubangi | 1 | 0.2 | 0 | 0.0 | 0 | — | — | 0.0% |
| **Total** | **256** | **51.2** | **326** | **65.2** | **1.273** | +0.034535 | **1.62** | 100% |

Four structural facts follow.

1. **North Kivu out-notified Ituri on 2 October for the first time in the outbreak** — 33 against 28 — and
   INSP's key message for that day records Ituri contributing only **42.4% of the day's new confirmations**
   against **75.5% of cumulative** cases. Ituri's share of the day's cases ran 56.6% then 64.5% on
   30 September and 1 October, so the handover is recent and not yet stable.
2. **North Kivu's 2 October day was geographically broad**: Beni 9, Katwa 8, **Alimbongo 4**, Mabalako 3,
   Butembo/Kalunguta/Kayna 2 each, Kyondo/Lubero/Musienene 1 each — **ten health zones in one day**, with the
   Lubero-territory zones (Alimbongo, Kayna, Lubero, Musienene) representing a southward extension.
   **Alimbongo was declared newly affected on 2 October (4 confirmed cases including 2 deaths)** — the first
   new health zone since Dungu on 18 September — taking the national count from 63 to **64 of 167 affected
   health zones (38.3%)** across seven provinces (Ituri 28/36, North Kivu 17/34, Haut-Uélé 7/13, Tshopo 7/23,
   Bas-Uélé 3/11, South Kivu 1/34, Sud Ubangi 1/16); health areas unchanged at 246 of 3,104 (7.9%).
3. **Mandima (Ituri) is a sustained new focus, not a one-day discovery.** Cumulative confirmed cases there:
   93 (25 Sep) → 120 (27 Sep) → 131 (28 Sep) → 137 (29 Sep) → 138 (30 Sep) → 152 (1 Oct) → **156 (2 Oct)**,
   i.e. **63 cases in the seven days 26 Sep – 2 Oct (≈9/day)** against roughly 1–5/day through early
   September; confirmed deaths there rose **45 → 79 (+34)** over the same week. Last round I asked whether
   Mandima was "a closed chain being mopped up or the leading edge of a new focus"; a week of 9/day with 34
   deaths answers it in favour of the latter.
4. **The small provinces are not driving this.** Haut-Uélé is exactly flat (17 → 17), Tshopo is in what INSP
   explicitly calls a "lull", and Bas-Uélé, South Kivu and Sud Ubangi notified nothing. The rise is entirely
   Ituri + North Kivu.

### 3.4 The decisive test — testing volume against positivity (it now points *up*)

Daily national and provincial samples analysed and positives, from the INSP laboratory record (3501) and the
national positivity record (32698), Monday–Friday like-for-like:

| | 21–25 Sep | 28 Sep – 2 Oct | change |
|---|---|---|---|
| National samples analysed | 384, 328, 453, 446, 474 = **2,085** (417.0/day) | 380, 328, 474, 452, 323 = **1,957** (391.4/day) | **−6.1% per day** |
| National positives | **256** | **326** | **+27.3%** |
| **National positivity** | **12.28%** | **16.66%** | **+4.38 points** |
| Ituri samples | 172, 190, 257, 202, 315 = **1,136** (227.2/day) | 200, 175, 209, 291, 171 = **1,046** (209.2/day) | **−7.9% per day** |
| Ituri positives | **151** | **188** | +24.5% |
| **Ituri positivity** | **13.29%** | **17.97%** | **+4.68 points** |
| North Kivu samples | 180, 130, 162, 218, 135 = **825** (165.0/day) | 140, 124, 230, 142, 116 = **752** (150.4/day) | **−8.8% per day** |
| North Kivu positives | **81** | **116** | +43.2% |
| **North Kivu positivity** | **9.82%** | **15.43%** | **+5.61 points** |

Daily national positivity across the turn: 14.0% (22 Sep), 15.5%, 12.6%, **9.1% (25 Sep, the trough)**,
18.5%, 18.1%, 14.5%, 16.2%, 16.0%, 16.8%, **20.4% (2 Oct)**. North Kivu reached **28.4% on 2 October**
(33 of 116) — its highest of the period and nearly triple its 9.82% Mon–Fri average a week earlier.

**This is the exact mirror image of last round's finding, and it is the single most important input to this
forecast.** A week ago the system was testing *more* and finding *less*, which is the artifact-resistant
signature of a genuine decline. It is now testing *slightly less* and finding *much more*, in both
epicentres simultaneously. A rise in confirmations produced by a testing expansion would show falling or flat
positivity; this one shows positivity up 4.4 points nationally and 5.6 points in North Kivu on a shrinking
denominator. **The rise cannot be explained as a testing artifact; if anything the detection window has
narrowed while incidence rose.**

**The one qualification that pulls the other way** is that part of the W39 trough may itself have been a
detection dip rather than pure epidemiology: on 25 September Ituri ran its highest volume of the period
(315 samples) for only 31 positives (9.8%), which looks like a broad low-yield screening sweep, and the
national trough of 9.1% that day is the lowest reading of the whole period. If W39's 383 was an unusually
deep trough, then part of W40's +17% is reversion rather than growth — which is precisely why `plateau`
carries the largest change weight at +1 rather than `reacceleration`.

### 3.5 Corroborating non-laboratory indicators

*Supporting a genuine, continuing rise:*

* **Validated suspected cases per day are up.** 334 (29 Sep), 425 (30 Sep), **514 (1 Oct)**, 405 (2 Oct) from
  alert volumes of 1,971 / 2,688 / 2,402 / 2,493, against 300–449/day across W39. More validated suspects
  today means more confirmations in the coming days.
* **Death-based ascertainment is high and rising** — a hallmark of cases being found late. On 2 October
  **115 of the 405 validated suspected cases (28.4%) were validated among the dead**, and **22 of the day's
  38 confirmed deaths (57.9%) were community deaths detected post-mortem**; on 30 September 28 of 36 deaths
  and on 1 October 19 of 24 were community deaths.
* **Contact follow-up collapsed on the anchor day.** 78.7% (29 Sep) → 80.6% → 81.3% → **73.1% (2 Oct)** on
  32,654 contacts, with **North Kivu at 60.2% (8,793 of 14,595)** — by far the worst provincial reading of
  the outbreak in my records — against Ituri 82.9%, Haut-Uélé 87.0%, Tshopo 86.0%, Bas-Uélé 94.6%. The
  contact base is also growing (30,751 → 32,654 in four days; Ituri 14,363 → 15,275).
* **North Kivu's patient census rose**: 328 (26 Sep) → 365 (29 Sep) → 360 → **383 (1 Oct)** → 364 (2 Oct),
  with 21 patients in a critical state at Beni on both 1 and 2 October.
* **North Kivu's crude case fatality is 59.1%** (979 of 1,657), which INSP states explicitly is above the
  national 48.3% — a province whose cases are disproportionately found at or near death.
* **Response gaps are widening where the cases are.** Ituri on 1–2 October supplied **no infection-prevention
  or hygiene kit at all** to any household, health establishment or school; **10 bodies went unswabbed on
  2 October** for want of inputs and of teams at Mandima or because of family refusals, with resistance
  recorded at Bambu, Rwampara, Mangala, Fataki and Nizi; ring opening stood at **53.8%** with teams lacking
  at Komanda, Mangala and Mandima and **a strike of the Bunia teams**. North Kivu opened 15 of 25 rings
  (60.0%) and decontaminated **7 of 30 case households (23.3%)**, again with no kit supplied to any of them.
* **Mandima's psychosocial coverage is flagged as inadequate** by INSP on 30 September and 2 October, and
  Ituri's community-engagement reporting covers only **9 of 28 affected health zones (32.1%)**.

*Supporting a stall or a renewed turn down:*

* **Every window of two weeks or more is still below 1** (§3.2): 14-day ratio 0.758, own-computed 21-day
  ratio 0.803 (−19.7%), 4-week ratio 0.766. The epidemic is rebounding from, not breaking out of, a decline.
* **Ituri's census is drifting down**: 440 (25 Sep) → 380 (26 Sep) → 392 → 398 → 394 → **378 (2 Oct)** on
  ~1,016 beds, occupancy **37.2%**, with exits exceeding admissions on 2 October (74 admissions, 90 exits
  including 9 recoveries). Ituri's own 2 October notification (28) was its lowest since 27 September.
* **North Kivu's bed base kept expanding.** 271 of 364 patients in standards-compliant structures at
  **63.0% occupancy** on 2 October implies ~430 normed beds, against 354 on 26 September and 228 on
  19 September — the Matanda (Katwa) opening on 21 September is still being built on. Occupancy held at
  63.0% even as the census rose.
* **North Kivu's burial coverage improved**: on 2 October **all 51 safe-burial alerts received a safe and
  dignified burial (100%)**, against 43 of 45 swabbed on 30 September.
* **North Kivu's community alert notification jumped** from 39.8–42.6% of the expected 650 to **71.7% on
  2 October**, and Ituri ran 29,770 home visits reaching 106,322 people that day. *This cuts both ways:* it is
  a real control input, but it is also a **detection expansion that mechanically raises reported counts** —
  one of the reasons a one-week step up can be followed by a flat week.
* **The small provinces are quiet**: Tshopo in a declared "lull", Haut-Uélé flat, Bas-Uélé/Sud Ubangi/South
  Kivu notifying nothing. Three of the seven affected provinces contributed 0 cases in the last five days.
* **Recoveries keep accumulating**: 2,070 (26 Sep) → 2,162 (30 Sep) → **2,213 (2 Oct)**.

### 3.6 Intervention effects the evidence supports inside the forecast window

* **Case-management capacity (supports decline; already acting, strongest in North Kivu).** The normed bed
  base in North Kivu has roughly doubled in a fortnight (≈228 → ≈354 → ≈430) while occupancy held at 63.0%;
  Tshopo's Meteo centre is being extended to 30 beds and the Bafwasende centre and Kongakonga isolation site
  are under construction. Plausible downward contribution from +2 onward. **Against it:** Bas-Uélé still has
  neither a standards-compliant treatment centre nor an ambulance and holds 16 suspected patients in
  non-compliant transit centres (Poko 8, Bondo 5, Limba 2); Pawa and Wamba (Haut-Uélé) have no compliant
  centre; Ituri's reception capacity is again flagged as insufficient.
* **Laboratory throughput (neutral-to-upward on the reported curve).** National capacity is ~390–470
  samples/day and stable; this week it fell 6% while yield rose. No capacity-driven step is in prospect, so
  the laboratory is unlikely to *create* a regime change in either direction — which is what makes the
  positivity signal in §3.4 usable.
* **Vaccination (weaker this round than last).** This is **front-line-provider and compassionate vaccination,
  not ring vaccination of contacts**. Ituri reached a cumulative **817 people vaccinated** by 30 September but
  **a temporary ERVEBO stock-out then interrupted the activity**; Tshopo reached 4,953 (42.3% of target) with
  its stock **exhausted**; Bas-Uélé reached **1,147 (8.7% of a 13,202 target)** with non-operational
  ultra-cold-chain units, no validated micro-plan and no vaccination funds; **in North Kivu — now 35.6% of
  incidence — provider vaccination had still not started at the last report on it (26 September)**. I credit a
  small downward contribution in Ituri, Tshopo and Bas-Uélé at +3/+4 and **none in North Kivu**, i.e. less
  than I credited last round.
* **Therapeutics and trials.** The PARTNERS and EBO-PEP studies exist and Ituri reports receiving their
  results. At population level nothing in the reported curve or in crude case fatality (flat at 48.2–48.4%
  for three weeks, 48.33% at the anchor) is attributable to them inside this window, and I price no effect.
  No methodological or clinical detail is used or needed.
* **Community engagement and IPC (two-sided, and a genuine confounder).** Real scale-up (Ituri 29,770 home
  visits; North Kivu alert notification 39.8% → 71.7%) against total kit failure in Ituri on 1–2 October, 23.3%
  household decontamination in North Kivu with no kits, a Bunia team strike, team shortages at Mandima,
  Komanda and Mangala, and documented refusals at five Ituri zones and at Katwa. The net effect on the
  *reported* curve is ambiguous in sign, which is the main reason `plateau` is so heavily weighted.

---

## 4. Growth read — new confirmed deaths

### 4.1 Weekly confirmed deaths and the W40 projection

| | Mon | Tue | Wed | Thu | Fri | Sat | Sun | **Total** | WoW |
|---|---|---|---|---|---|---|---|---|---|
| W36 (31 Aug–6 Sep) | 57 | 32 | 33 | 23 | 39 | 41 | 51 | **276** | 1.022 |
| W37 (7–13 Sep) | 41 | 43 | 39 | 49 | 39 | 38 | 35 | **284** | 1.029 |
| W38 (14–20 Sep) | 35 | 32 | 28 | 34 | 37 | 23 | 33 | **222** | 0.782 |
| W39 (21–27 Sep) | 27 | 20 | 20 | 34 | 19 | 49 | 23 | **192** | **0.865** |
| W40 (28 Sep–4 Oct) | 30 | 28 | 36 | 24 | 38 | — | — | **156 of 7 days** | — |

Checks: 3,226−2,950 = 276 ✓; 3,510−3,226 = 284 ✓; 3,732−3,510 = 222 ✓; 3,924−3,732 = **192** ✓;
4,080−3,924 = **156** ✓.

**W40 death projection.** Saturday and Sunday death factors over W33–W39:
Sat 53/52.43 = 1.0109; 36/43.14 = 0.8344; 49/38.57 = 1.2704; 41/39.43 = 1.0399; 38/40.57 = 0.9366;
23/31.71 = 0.7252; **49/27.43 = 1.7865** → sum 7.6039, **f_Sat = 1.0863**.
Sun 53/52.43 = 1.0109; 38/43.14 = 0.8808; 39/38.57 = 1.0111; 51/39.43 = 1.2935; 35/40.57 = 0.8627;
33/31.71 = 1.0405; **23/27.43 = 0.8385** → sum 6.9380, **f_Sun = 0.9911**.
Mon–Fri weight = 7 − 1.0863 − 0.9911 = **4.9226**; m = 156/4.9226 = **31.69/day**; **T = 7m = 222**.
Naive 7/5 scaling gives 156 × 7/5 = **218**. I use **222** (range ~200–245).

**W40/W39 = 222/192 = 1.156 → +15.6%**, back to exactly the W38 level.

**Rolling non-overlapping 7-day death windows:** 12–18 Sep = 3,676 − 3,437 = **239** · 19–25 Sep =
3,852 − 3,676 = **176** · **26 Sep – 2 Oct = 4,080 − 3,852 = 228**. Ratios **0.736** then **1.295**.

**Trailing 7-day deaths:** 25 Sep 176 (trough) · 26 Sep 202 · 27 Sep 192 · 28 Sep 195 · 29 Sep 203 ·
30 Sep 219 · 1 Oct 209 · **2 Oct 228**.

**Like-for-like Monday–Friday:** W38 166 → W39 120 (**0.723**) → W40 156 (**1.300**). Same V as the cases.

### 4.2 Growth rates and Rt proxies, deaths

| Window | Ratio | ln(ratio) | r (/day) | **Rt proxy** |
|---|---|---|---|---|
| 1 week, ISO (192 → 222) | 1.15625 | +0.145182 | **+0.020740** | **1.34** |
| 1 week, rolling (176 → 228) | 1.29545 | +0.258859 | +0.036980 | **1.68** |
| 1 week, Mon–Fri (120 → 156) | 1.30000 | +0.262364 | +0.037481 | **1.69** |
| 2 weeks (222 → 222) | 1.00000 | 0 | 0 | **1.00** |
| 3 weeks (284 → 222) | 0.78169 | −0.246378 | −0.011732 | **0.85** |
| 4 weeks (276 → 222) | 0.80435 | −0.217625 | −0.007772 | **0.90** |
| 14-day non-overlapping (501 → 404) | 0.80639 | −0.215092 | −0.015364 | **0.81** |
| 21-day, own computation (831 → 643) | 0.77376 | −0.256412 | −0.012210 | **0.84** |

(14-day death windows: 5–18 Sep = 3,676 − 3,175 = **501**; 19 Sep – 2 Oct = 4,080 − 3,676 = **404**. 21-day:
22 Aug – 11 Sep = 3,437 − 2,606 = **831**; 12 Sep – 2 Oct = 4,080 − 3,437 = **643**, i.e. **−22.6%** — my own
hand computation on the INSP series.)

### 4.3 Composition, lethality and lag

* **The rise is almost entirely in community deaths.** Monday–Friday like-for-like, community deaths confirmed
  by post-mortem swab went **71 → 108 (+52.1%)** while intra-treatment-centre deaths went **49 → 48 (−2.0%)**.
  Community deaths are now **69.2%** of the week's confirmed deaths (108 of 156), up from 59.2% a week
  earlier. The swab-dependent component is doing all the work.
* **Weekly deaths ÷ weekly cases is stable**: W38 222/475 = 46.7%; W39 192/383 = 50.1%; W40 222/449 = **49.4%**.
  No lethality shift.
* **Crude cumulative case fatality is flat**: 48.36% (26 Sep) → 48.4% → 48.3% → **48.33% (2 Oct)**; Ituri
  46.1% → 46.0%; North Kivu 59.1%.
* **Case-to-death lag assumed: 0–7 days effective.** Justified from this series rather than from literature:
  the death curve turned down in the same week as the case curve (both W38) and has now turned up in the same
  week as the case curve (both W40), and deaths/cases has oscillated only 46.7–50.1% across the turn. In this
  outbreak a large share of deaths are *confirmed post-mortem at the same moment the case is first
  confirmed* (57.9% on 2 October), so a death and its case frequently enter both series on the same day. The
  practical implication is that deaths inherit the case trajectory almost immediately: a mechanical
  projection deaths(t) ≈ 0.49 × cases(t, blended with t−1 week) gives **W41 ≈ 0.49 × 465 ≈ 228**, i.e. a
  weekly ratio of about **1.03** — right on the plateau/continuation boundary, which is why those two buckets
  are close for deaths at +1.
* **The ascertainment risk is two-sided and large.** Ituri failed to swab **15 bodies on 29 September** and
  **10 on 2 October** for want of inputs and of teams at Mandima or because of refusals, and carried 8 alerts
  over from the previous day into 2 October. An accumulated backlog that is later cleared would step the
  reported death curve up with no change in mortality; a worsening of the shortage would step it down.

**Read: the death curve has turned up with the case curve, by +15.6% (ISO week) to +29.5% (rolling window),
driven entirely by post-mortem community ascertainment, while the two-week view is exactly flat (1.00) and
the three- and four-week views remain at 0.85–0.90.**

---

## 5. Regime definitions applied this round

The anchor trajectory against which every horizon is judged is:

> **a reversal: the reported national case curve bottomed in the last week of September and has rebounded.
> Weekly confirmed cases 586 (W36) → 572 (W37) → 475 (W38) → 383 (W39) → ~449 (W40 projected), i.e. −19.5%
> then +17.2%; rolling 7-day windows 501 → 375 → 453 (−25.1% then +20.8%); trailing-7 up on six consecutive
> days from a 375 trough; Mon–Fri like-for-like 356 → 256 → 326. One-week Rt proxy 1.37–1.62, two-week 0.95,
> three-week 0.85, four-week 0.88, 14-day 0.76. Both epicentres rose on falling sample volume and sharply
> rising positivity (national 12.28% → 16.66%; Ituri 13.29% → 17.97%; North Kivu 9.82% → 15.43%), North Kivu
> out-notified Ituri on 2 October, Alimbongo became the 64th affected health zone and Mandima ran ~9
> cases/day for a week. Deaths: 284 (W37) → 222 (W38) → 192 (W39) → ~222 (W40), +15.6%, 69% of them community
> deaths confirmed post-mortem.**

Bands, defined on the weekly ratio **R** of the horizon week against the current ~449 cases / ~222 deaths
(net change at the horizon endpoint; paths that rise then fall back, or fall then rebound, net to `plateau`):

* **`continued_trend`** — the present rise persists at broadly its present pace: **R ∈ [1.05, 1.35)**
  (r ≈ +0.007 to +0.043/day; Rt proxy 1.10–1.82). Indicative case levels **+1 ≈ 471–606**, and on a central
  +15%/week continuation **+2 ≈ 594, +3 ≈ 683, +4 ≈ 785**; deaths **+1 ≈ 233–300**. Note that a four-week
  continuation would take the weekly total past the outbreak's all-time weekly peak (~640 in 10–16 August),
  which is one reason this bucket decays quickly with horizon.
* **`plateau`** — the rebound **stops**: **R ∈ [0.92, 1.05)**, a level within roughly ±8% of now, i.e.
  **cases ~413–471** (deaths ~204–233) at the horizon. Net near-zero change. This is where "the step up was
  partly the North Kivu/Ituri detection expansion and partly reversion from an unusually deep W39 trough, and
  the level now flattens at 420–470/week" lands, and also where the long oscillating Ebola tail lands.
* **`peak_decline`** — a clear peak followed by a **consolidated, sustained** decline decisively below the
  current level: **R < 0.92** at the horizon *and* the curve falling rather than oscillating — indicatively
  two consecutive weekly ratios ≤ ~0.90, or a level ≥20% below ~449 (**≤ ~360 at +2, ≤ ~310 at +3, ≤ ~270 at
  +4**; deaths ≤ ~155 at +3, ≤ ~135 at +4) — with the decline visible in *positivity on stable or rising
  volume* in Ituri and North Kivu together, Mandima back below ~5/day, and the silent-health-zone count
  rising again.
* **`reacceleration`** — a substantial *further* upward change on top of the current rise: **R ≥ 1.35** at the
  horizon (Rt proxy ≥ ~1.82), or two consecutive weeks each ≥ +30%. Concrete mechanisms priced: a North Kivu
  breakout along the Beni–Butembo–Katwa–Lubero axis with contact follow-up at 60.2% and provider vaccination
  not started; Mandima expanding beyond ~15/day together with a clearing of its unswabbed-body backlog;
  further new health zones after Alimbongo (Lubero territory, Dungu on the South Sudan border, Bas-Uélé, Sud
  Ubangi); or an eighth province.

**What would *not* count.** Re-attribution of previously unallocated Ituri treatment-centre deaths across
health zones is an attribution exercise inside a total already counted nationally — an artifact, not a regime
change. Nor would a further mis-parse of the auxiliary columns (§2.3), which does not touch cases or deaths.

### 5.1 Central mixture projection (sanity check on the bands at +1)

Apportioning W40 ≈ 449 by the observed 28 Sep – 2 Oct provincial shares — Ituri 259, North Kivu 160,
Haut-Uélé 23, Tshopo 7 — and applying weekly factors:

* *(A) Rise continues* — Ituri ×1.15, North Kivu ×1.20, others ×1.0 → 298 + 192 + 23 + 7 = **520**,
  R = **1.16**: `continued_trend`.
* *(B) Rebound levels off* — Ituri ×0.95, North Kivu ×1.05, others ×1.0 → 246 + 168 + 23 + 7 = **444**,
  R = **0.99**: `plateau`.
* *(C) Turns over* — Ituri ×0.80, North Kivu ×0.80, Haut-Uélé ×0.85, Tshopo ×1.0 → 207 + 128 + 20 + 7 =
  **362**, R = **0.81**: `peak_decline`.
* *(D) Breakout* — Ituri ×1.35 (Mandima plus a swab backlog clearing), North Kivu ×1.55 (Beni–Lubero axis),
  Haut-Uélé ×1.10, Tshopo ×1.20 → 350 + 248 + 25 + 8 = **631**, R = **1.41**: `reacceleration`.

The four mixtures span **362–631 at +1**, centred near **520** under (A) and **444** under (B) — i.e. the
`continued_trend`/`plateau` boundary sits almost exactly between the two most plausible scenarios, which is
why those two buckets are nearly equal at +1.

### 5.2 How the probabilities are actually computed

I treat the horizon-week log-ratio x = ln R as Normal(μ, σ) and integrate over the band edges
ln 0.92 = −0.08338, ln 1.05 = +0.04879, ln 1.35 = +0.30010, then apply two named judgment adjustments.

**σ** comes from the observed week-to-week variability of this series. The last seven weekly case ratios are
0.880, 0.917, 1.136, 0.976, 0.830, 0.806, 1.172; their logs are −0.1278, −0.0866, +0.1275, −0.0243, −0.1863,
−0.2157, +0.1588, with mean **−0.0506** and sample sd **0.147**. (Deaths: ratios 0.823, 0.894, 1.022, 1.029,
0.782, 0.865, 1.156; log mean −0.0718, sd **0.140**.) I use σ = **0.17 / 0.21 / 0.25 / 0.28** for cases at
+1…+4 and **0.16 / 0.20 / 0.24 / 0.27** for deaths (slightly tighter at short lead because of the near-zero
case-to-death lag of §4.3), i.e. the one-week sd inflated roughly with the square root of the horizon.

**μ** is where the judgment sits. Two pulls:

* *Downward.* The lag-1 autocorrelation of the weekly case log-ratios is **−0.114** (sum of mean-deviation
  cross-products −0.01468, divided by 6 = −0.002447, divided by the variance 0.021531). In this series a big
  weekly move carries **no** information that the next week will move the same way; if anything it slightly
  reverses. A purely statistical predictor would shrink W41 all the way to R ≈ 0.93. The two-, three- and
  four-week windows are all still below 1.
* *Upward.* Epidemiology does have momentum over a generation interval (~14 d): the people infected during the
  late-September rise are confirmed in W41. Validated suspected cases are up, contacts under follow-up are up,
  follow-up quality is down, positivity is up on falling volume, a new health zone appeared on the anchor day,
  and Mandima is mid-cluster.

I split the difference and set **μ = +0.06, +0.03, 0.00, −0.03** for cases at +1…+4 and **+0.04, +0.02, 0.00,
−0.04** for deaths, i.e. modest further growth next week decaying to a flat-to-slightly-falling central
expectation by a month out.

**Adjustment 1 (`peak_decline` → `plateau`).** The Normal band puts everything below R = 0.92 into
`peak_decline`, but the regime definition requires a *clear peak followed by sustained decline*, and this
series oscillates: a single sub-0.92 week inside a 420–480 band is a plateau, not a peak. I move
**0.080 / 0.065 / 0.049 / 0.064** of probability (cases, +1…+4) and **0.090 / 0.073 / 0.054 / 0.076**
(deaths) out of `peak_decline` and into `plateau`, largest at +1 where one week cannot establish "sustained".

**Adjustment 2 (fat upside tail).** The Normal understates step changes, which this series has repeatedly
produced (the 22 July harmonisation; 26 September's 78 cases; 2 October's 66 on only 323 samples). I move
**0.061 / 0.051 / 0.045 / 0.051** of probability into `reacceleration` for cases — taken almost entirely from
`continued_trend` (0.057 / 0.045 / 0.048 / 0.050) with the small remainder from `plateau` — and
**0.068 / 0.059 / 0.054 / 0.066** into `reacceleration` for deaths, taken mostly from `plateau`
(0.062 / 0.037 / 0.030 / 0.039) and the rest from `continued_trend`, because for deaths the identified
step-change mechanism is the unswabbed-body backlog at Mandima, which competes with a flat level rather than
with growth.

Worked example, **cases at +1** (μ = 0.06, σ = 0.17):
z(ln 0.92) = (−0.08338 − 0.06)/0.17 = **−0.843** → Φ = 0.200;
z(ln 1.05) = (0.04879 − 0.06)/0.17 = **−0.066** → Φ = 0.474;
z(ln 1.35) = (0.30010 − 0.06)/0.17 = **+1.412** → Φ = 0.921.
Raw: `peak_decline` 0.200, `plateau` 0.274, `continued_trend` 0.447, `reacceleration` 0.079.
Adjustment 1 (−0.080 peak, +0.080 plateau) and Adjustment 2 (−0.057 continued, −0.004 plateau,
+0.061 reaccel) give **0.120 / 0.350 / 0.390 / 0.139**, rounded to **0.12 / 0.35 / 0.39 / 0.14**.

The same three z-scores and the same two adjustments produce every other cell. **The adjustment sizes above
are exactly the difference between the raw and final columns tabulated in §7**, so every CSV value can be
reconstructed from the raw integration plus the two stated moves, up to rounding to two decimals.

---

## 6. Scoring the previous forecast, and what I changed

`forecasts/turning_points/2026-09-29.csv` anchored on 2026-09-26 (8,067 / 3,901) with horizons +1 2026-10-04,
+2 2026-10-11, +3 2026-10-18, +4 2026-10-25. Its +1 falls two days beyond the current data, so it is not
formally resolved, but it is resolved in direction to within one projected weekend.

**What it got right.**

* **The point projection was excellent.** It projected W39 = **380** (range 369–395) against an actual
  **383** — 0.8% low. Its W39 death projection was **198** against an actual **192** — 3.1% high. The
  Sunday-factor method works and I have kept it (extended to a Saturday-and-Sunday factor this round because
  only five days of W40 are observed).
* **It named every mechanism that then fired.** Mandima ("three more days above ~15 cases would move mass
  decisively to `reacceleration`"), the 26 September spike, deteriorating contact follow-up, North Kivu's
  unresolved structure with Beni +130.6%, the Ituri swab failures, and new foci. The leading-indicator list
  was correct.

**What it got wrong, and why.**

* **It put the realised regime in its smallest or second-smallest bucket.** Its +1 `continued_trend` band for
  cases was "weekly ratio ≈ [0.78, 0.92], i.e. ~296–350"; `plateau` was ~345–420; `reacceleration` was
  "≥10% above 380, i.e. ≥418, with an upward trajectory". The realised W40 is ~**449** (range 408–497) with
  the trailing-7 rising on six consecutive days, which lands in **`reacceleration`** — the bucket it priced at
  **0.15**. For deaths its `reacceleration` threshold was ≥220 and the realised W40 is ~**222**, against a
  priced **0.16**. Its modal calls (`continued_trend` 0.47 and 0.51) will almost certainly be scored wrong.
* **The error was one of weighting, not of perception.** It gave scenario A ("decline continues") 0.50 on the
  grounds that the decline was "two weeks old, laboratory-corroborated and present in both epicentres", and
  explicitly treated the 26 September 78-case day and the five-day deceleration (trailing-7 375 → 395) as
  qualifications rather than as the signal. In this outbreak a two-week-old trend is *not* strong evidence:
  the weekly log-ratios have a lag-1 autocorrelation of **−0.11**.
* **It also mis-signed its principal artifact.** It identified an Ituri testing rebound to ~306 samples/day as
  the dominant upside artifact risk. Ituri's volume instead **fell** (227.2 → 209.2/day) and cases rose
  anyway — the opposite mechanism from the one it priced, and a stronger one.

**Changes made as a result.**

1. **Re-anchored on the rising curve.** `continued_trend` now means *continued growth*, not continued decline.
   This is the sixth redefinition of the anchor regime in eleven rounds and each has been forced by the data.
2. **Cut `continued_trend` sharply at every horizon** (cases 0.47/0.39/0.34/0.31 → **0.39/0.32/0.26/0.22**).
   The lesson of this round is that any fixed-rate regime in this series is fragile: `any_substantial_change`
   now runs 0.61 → 0.78 instead of 0.53 → 0.69.
3. **Raised `plateau` to the largest change bucket at +1** (cases 0.24 → **0.35**). The most likely single
   outcome at nine days is that a sharp one-week step partly reverts and the level flattens in the 420–470
   band — the shape this series has produced repeatedly.
4. **Rebased `peak_decline`.** Last round it meant "the existing decline steepens" (0.14 at +1 rising to 0.33
   at +4); this round it means "the curve must first stop rising and then fall ≥20% below today", a much
   harder event at short lead, so it starts lower (0.12 at +1) but ends higher (0.36 at +4) because every
   window of two weeks or more remains below 1.
5. **Adopted an explicit statistical scaffold (§5.2)** instead of free-hand scenario weights: an empirical
   weekly log-ratio sd (0.147 cases, 0.140 deaths), an empirical lag-1 autocorrelation (−0.11) that disciplines
   μ toward mean reversion, and two named adjustments whose sizes are reconcilable against §7 cell by cell.
   The previous rounds' scenario-weight tables were too easy to anchor on the most recent narrative.
6. **Kept, and vindicated, the rule that positivity-against-volume outranks short-run provincial
   exponentials.** It is the indicator that identified the turn this round, exactly as it identified the
   decline last round. Its diagnostic value is symmetric and it stays at the top of the watch list.
7. **Reduced the credit given to vaccination**, after the ERVEBO stock-out interrupted Ituri's programme and
   with North Kivu still not started.

---

## 7. Probabilities and their justification

### 7.1 Cases

| Horizon | date | days from anchor | raw band integration (cont/plat/peak/reacc) | **continued** | **plateau** | **peak_decline** | **reaccel** | **any** |
|---|---|---|---|---|---|---|---|---|
| +1 | 2026-10-11 | 9 | 0.447 / 0.274 / 0.200 / 0.079 | **0.39** | **0.35** | 0.12 | 0.14 | **0.61** |
| +2 | 2026-10-18 | 16 | 0.365 / 0.241 / 0.295 / 0.099 | **0.32** | 0.30 | 0.23 | 0.15 | **0.68** |
| +3 | 2026-10-25 | 23 | 0.308 / 0.208 / 0.369 / 0.115 | 0.26 | 0.26 | **0.32** | 0.16 | **0.74** |
| +4 | 2026-11-01 | 30 | 0.270 / 0.187 / 0.424 / 0.119 | 0.22 | 0.25 | **0.36** | 0.17 | **0.78** |

* **`continued_trend` is modal at +1 and +2 and decays to 0.22 by +4.** At nine days, simple persistence of a
  +5% to +35% weekly glide is the single most likely individual outcome: the trailing-7 has risen on six
  consecutive days, both epicentres are rising together, positivity is up 4.4 points on a shrinking
  denominator, validated suspected cases ran 334–514/day in the last four days, and Mandima has sustained
  ~9 cases/day for a week. It decays steeply because (i) the weekly log-ratios of this series have **negative**
  lag-1 autocorrelation, so a fixed-rate glide is not the default; and (ii) four weeks of +15% would put W44
  at ~785 cases, above the outbreak's all-time weekly peak of ~640, in a response with roughly double the
  North Kivu bed base it had a fortnight ago.
* **`plateau` is the largest change bucket at +1 (0.35) and stays at 0.25–0.30 throughout.** Three concrete
  reasons, all in the data: (i) **part of the step up is detection** — North Kivu's community-alert
  notification jumped from 39.8–42.6% to **71.7%** on the anchor day and Ituri ran 29,770 home visits, both of
  which raise reported counts once and then level; (ii) **part is reversion** — W39's trough rested on a
  9.1% national positivity day (25 Sep) that is the lowest of the period, on Ituri's highest-volume
  lowest-yield day, so some of W40's +17% is give-back; (iii) the **two-week ratio is 0.945 and the 14-day
  ratio 0.758**, so the medium-term pull is still gently downward against a sharp short-term push upward —
  the textbook recipe for a flat endpoint.
* **`peak_decline` climbs 0.12 → 0.36 and becomes the largest bucket at +3 and +4.** It is deliberately low at
  +1: at nine days the curve would have to stop rising *and* fall ≥20% below 449, having just risen on six
  consecutive days. It climbs because the medium-term arithmetic still points down (own-computed 21-day ratio
  **0.803**, −19.7%; 14-day 0.758; four-week 0.766), because Ituri's census is drifting down (440 → 378) with
  exits exceeding admissions and occupancy at 37.2%, because North Kivu's normed bed base roughly doubled in a
  fortnight (≈228 → ≈430) while occupancy held at 63.0% and its burial coverage reached 100% of alerts on
  2 October, and because three of the seven affected provinces contributed nothing in the last five days.
  It is capped at 0.36 because a consolidated national decline needs North Kivu — now 35.6% of incidence and
  rising — to turn while its contact follow-up is **60.2%**, its household decontamination 23.3% with no kits,
  and its provider vaccination not started.
* **`reacceleration` runs 0.14 / 0.15 / 0.16 / 0.17 — raised from last round and still modest, because the
  bar has moved.** The curve is already rising, so this bucket now requires R ≥ 1.35, i.e. roughly ≥606
  cases in a week. Four mechanisms are priced: (i) **North Kivu's Beni–Butembo–Katwa–Lubero axis** — ten zones
  notifying in a single day, Alimbongo newly affected, 28.4% positivity on 2 October, follow-up at 60.2%, 59.1%
  case fatality, no provider vaccination; (ii) **Mandima** — ~9 cases/day with 10–15 bodies a day going
  unswabbed, so a backlog that clears would step both curves up; (iii) **further new health zones** after
  Alimbongo, particularly in Lubero territory, at Dungu on the South Sudan border, or in Bas-Uélé (no
  ambulance, no compliant centre, patients held in non-compliant transit centres); (iv) **an eighth province**.
  It rises slightly with horizon because a breakout needs one to two generations (~14–28 days) to show in a
  weekly total.
* Non-monotonicity is permitted and used: `continued_trend` falls, `peak_decline` rises, `plateau` dips then
  recovers slightly (0.35 → 0.30 → 0.26 → 0.25), `reacceleration` rises gently.

### 7.2 Deaths

| Horizon | date | days from anchor | raw band integration (cont/plat/peak/reacc) | **continued** | **plateau** | **peak_decline** | **reaccel** | **any** |
|---|---|---|---|---|---|---|---|---|
| +1 | 2026-10-11 | 9 | 0.426 / 0.302 / 0.220 / 0.052 | **0.42** | **0.33** | 0.13 | 0.12 | **0.58** |
| +2 | 2026-10-18 | 16 | 0.362 / 0.255 / 0.303 / 0.081 | **0.34** | 0.29 | 0.23 | 0.14 | **0.66** |
| +3 | 2026-10-25 | 23 | 0.314 / 0.216 / 0.364 / 0.106 | 0.29 | 0.24 | **0.31** | 0.16 | **0.71** |
| +4 | 2026-11-01 | 30 | 0.267 / 0.193 / 0.436 / 0.104 | 0.24 | 0.23 | **0.36** | 0.17 | **0.76** |

`any_substantial_change` is below the case value at every horizon (0.58 < 0.61, 0.66 < 0.68, 0.71 < 0.74,
0.76 < 0.78).

* **`continued_trend` is more strongly modal than for cases at +1 (0.42 vs 0.39).** Not because the death
  curve is steadier — it is not — but because of the near-zero case-to-death lag of §4.3: W40's cases are
  already five-sevenths observed, and deaths(t) ≈ 0.49 × cases(t) pins W41 deaths near **228**, a ratio of
  about 1.03, which sits at the top of the plateau band and the bottom of the continuation band. The two
  buckets together carry 0.75 at +1, which is the honest statement.
* **`plateau` runs 0.33 / 0.29 / 0.24 / 0.23.** The deaths/cases ratio has been stable at 46.7–50.1% for three
  weeks and crude case fatality is flat at 48.3%, so the death curve is essentially a scaled copy of the case
  curve; everything said about a case plateau transfers.
* **`peak_decline` climbs 0.13 → 0.36, essentially in step with cases.** Supporting: intra-treatment-centre
  deaths were **flat** Monday–Friday (49 → 48) while community deaths rose 52%, so the facility-ascertained
  component — the one least exposed to swab logistics — shows no deterioration at all; the two-week ratio is
  exactly 1.00 and the three- and four-week ratios 0.85 and 0.90; my own 21-day computation gives −22.6%;
  North Kivu's normed bed expansion and its 100% burial coverage on 2 October should both reduce the
  community-death share over the coming weeks. Held low at +1 because the curve has just risen for a week.
* **`reacceleration` runs 0.12 / 0.14 / 0.16 / 0.17, below the case value at +1 and +2 and equal at +4.** The
  composition argument is the key one: **69.2% of W40's confirmed deaths are community deaths ascertained by
  post-mortem swab**, Ituri failed to swab 15 bodies on 29 September and 10 on 2 October for want of inputs
  and of teams at Mandima, 8 alerts were carried over into 2 October, and resistance is documented at Bambu,
  Rwampara, Mangala, Fataki, Nizi and Katwa. A backlog that is later cleared shows up as a step in the
  reported death curve with no change in mortality, and North Kivu's 59.1% case fatality means any growth
  there is disproportionately lethal (North Kivu supplied **21 of the 38 national deaths on 2 October**).
  It is held below the case value at short lead only because the near-zero lag makes the next week's deaths
  largely a function of cases already counted.

---

## 8. Leading indicators to watch (would revise these numbers fastest)

1. **National and provincial positivity against volume — still the single most informative pair, and now
   pointing up.** National 12.28% → **16.66%** on 417.0 → 391.4 samples/day; North Kivu 9.82% → **15.43%**
   (28.4% on 2 October alone); Ituri 13.29% → **17.97%**. **Two more weeks above 16% nationally on ≥380
   samples/day would push `continued_trend`/`reacceleration` up and `peak_decline` below 0.25 at +2/+3. A fall
   back below ~12% on stable volume would be the first credible sign of a genuine turn and would move mass
   from `continued_trend` to `plateau` and `peak_decline`.**
2. **North Kivu — now the pacing province.** 116 cases Mon–Fri (35.6% of national, and 33 vs Ituri's 28 on
   2 October), ten zones notifying in a day, Alimbongo newly affected, contact follow-up **60.2%**, household
   decontamination 23.3% with no kits, case fatality 59.1%, provider vaccination not started. **Three
   consecutive days above 30 cases, or a second new Lubero-territory zone, would move `reacceleration` above
   0.25. Follow-up recovering above 80% with positivity below 12% would be the strongest single argument for
   `peak_decline` at +3/+4.**
3. **Mandima health zone.** 63 cases and 34 deaths in the seven days to 2 October (~9/day), against 1–5/day
   in early September; cumulative 156 cases / 79 deaths. **A fall back to ≤5/day for a week would confirm a
   closed chain being mopped up and would shift mass to `plateau`; sustained ≥15/day would do the opposite.**
4. **Unswabbed bodies and safe-burial coverage in Ituri.** 82 alerts / 15 unswabbed (29 Sep), 76 alerts
   (30 Sep), 69 alerts / 49 burials (71.0%) / 38 swabbed / 10 unswabbed (2 Oct), with 8 carried over. **A
   sudden week of very high confirmed community deaths on flat burial alerts is a backlog clearing, not a
   mortality change, and should be read into `reacceleration` for deaths only.**
5. **Contact follow-up.** 78.7% → 80.6% → 81.3% → **73.1%** on 32,654 contacts, North Kivu 60.2%. A slide
   below 70% nationally would mean the curve is being read through a narrowing window and would raise both
   `plateau` and `reacceleration`; a sustained recovery above 85% would make any observed decline credible.
6. **Validated suspected cases and death-based ascertainment.** 334 / 425 / 514 / 405 per day, with **28.4% of
   2 October's validations occurring among the dead**. Falling validations with falling confirmations would be
   a genuine decline; falling validations with flat confirmations would be a detection contraction.
7. **Patient census and beds.** Ituri 378 at 37.2% occupancy and falling; North Kivu 364 with ~430 normed beds
   at 63.0%. A North Kivu census that keeps rising while its bed base stops expanding is the main mechanism by
   which `reacceleration` becomes self-reinforcing there.
8. **New health zones.** 64 of 167 (38.3%) after Alimbongo on 2 October, the first addition in 14 days. A 65th
   and 66th zone inside the window — particularly in Lubero territory, at Dungu on the South Sudan border, or
   in Bas-Uélé — would raise `reacceleration` at +2/+3.
9. **Vaccination reaching North Kivu, and the ERVEBO supply.** Provider vaccination **had still not started in
   North Kivu** at the last report on it (26 September); Ituri's was **temporarily interrupted by a stock-out**
   on 30 September/1 October and Tshopo's stock is exhausted. A North Kivu start, a restored supply, or any
   move from provider vaccination to ring vaccination of contacts would raise `peak_decline` at +3/+4.
10. **WHO external situation report 20 and later.** The newest WHO weekly in the repository is still report 19
    (data as of 20 September), which covers only the *first* week of the September decline and none of the
    rebound. The next WHO weekly will be the first independent confirmation — or contradiction — of both W39
    and W40 and could move these numbers materially.
11. **Ituri's own trajectory.** 28 cases on 2 October was Ituri's lowest since 27 September, and its census and
    occupancy are falling. If Ituri continues down while North Kivu rises, the national curve plateaus — which
    is precisely the configuration `plateau` is pricing at 0.35 at +1.

---

## 9. Key uncertainties

* **The dominant uncertainty has inverted for the second round running.** Last round the question was how much
  of a fall was a laboratory contraction (answer: very little). This round it is **how much of a rise is a
  detection expansion and how much is reversion from an unusually deep trough**. The positivity evidence says
  "not much" — yield rose on falling volume — but North Kivu's community-alert notification nearly doubled
  (39.8–42.6% → 71.7%) and Ituri tripled its home visits on the anchor day, both of which raise reported
  counts for a week without implying a sustained change in incidence. This is the main reason `plateau` is at
  0.35 rather than `continued_trend` at 0.50.
* **W40 rests on a projected weekend.** 449 comes from five observed days plus Saturday and Sunday factors of
  1.0627 and 0.8551 derived from seven weeks in which those factors ranged 0.696–1.426 and 0.710–0.980. The
  *direction* (R ≈ 1.17, and R = 1.208 on the projection-free rolling windows) is robust across that whole
  range; the magnitude is not. The 408–497 range spans "plateau" to "clear growth".
* **The series mean-reverts, and I may be over-reading one week again.** The lag-1 autocorrelation of weekly
  log-ratios is −0.11. A purely statistical forecaster would centre W41 on R ≈ 0.93 and would be at odds with
  almost everything in §3.5. I have centred on R ≈ 1.06, between the two, and widened σ to 0.17; if the
  statistical view is right, `plateau` and `peak_decline` will be under-weighted at +1.
* **Two consecutive regime flips in two weeks.** The anchor trajectory has now been redefined six times
  (growth → plateau → decline → plateau-with-handover → decline → **rebound**). Each redefinition has been
  forced by the data, but it means the `continued_trend` bucket is not the same object from round to round and
  the `continued_trend`/`plateau` boundary is necessarily fine when the current regime is only a week old.
  This is the main reason `any_substantial_change` starts at 0.61 rather than near 0.50.
* **The deaths metric remains the more fragile of the two.** With 69.2% of confirmed deaths ascertained by
  post-mortem swab, 10–15 bodies a day going unswabbed at Mandima, alerts carried over between days, and
  documented refusals at six health zones, the death curve can step in either direction for purely operational
  reasons. That is why its `reacceleration` (0.12–0.17) is not far below its case counterpart despite the
  near-zero lag making its central estimate relatively well pinned.
* **No independent weekly cross-check.** Last round WHO report 19 validated the series exactly on four
  quantities. No WHO weekly newer than 20 September exists in the repository, so W39 and W40 rest on the INSP
  dailies alone — which do reconcile exactly against daily counts, provincial splits, community/intra-CTE
  splits and provincial laboratory positives on all six days (§2.2), but are a single source.
* **Insecurity, resistance and resourcing remain two-sided.** A strike of the Bunia ring teams, zero IPC and
  hygiene kits supplied anywhere in Ituri on 1–2 October, team shortages at Mandima, Komanda and Mangala,
  refusals at Bambu, Rwampara, Mangala, Fataki, Nizi and Katwa, no ambulance and no compliant treatment centre
  in Bas-Uélé, and an ERVEBO stock-out. These sustain transmission while simultaneously suppressing reported
  counts, so a deterioration can move the reported curve either way — a further reason `plateau` carries
  0.23–0.35 throughout.
* **Generation-time convention.** Tg = 14 d. With Tg = 12 d the one-week national case Rt proxy
  (R = 1.172) is exp(+0.022705 × 12) = **1.31**; with Tg = 16 d it is **1.44**. The two-week proxy is 0.95
  across that range. The qualitative read — reported Rt clearly above 1 on the one-week view and just below 1
  on the two-week view, in both epicentres — is robust.
* **Compounding of the continuation band.** `continued_trend` is defined on the *rate*, not the level, so at
  +4 it describes a weekly total near 785 — above the outbreak's all-time weekly peak. Readers should not
  infer that the 0.22 assigned to `continued_trend` at +4 is a forecast of that level; it is the probability
  that the growth *regime* is still intact at that endpoint.

---

## 10. Self-check

* `continued_trend + any_substantial_change = 1` at all 8 (metric, horizon) cells:
  cases 0.39+0.61, 0.32+0.68, 0.26+0.74, 0.22+0.78; deaths 0.42+0.58, 0.34+0.66, 0.29+0.71, 0.24+0.76. **OK**
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 8 cells (exact):
  cases 0.35+0.12+0.14 = 0.61, 0.30+0.23+0.15 = 0.68, 0.26+0.32+0.16 = 0.74, 0.25+0.36+0.17 = 0.78;
  deaths 0.33+0.13+0.12 = 0.58, 0.29+0.23+0.14 = 0.66, 0.24+0.31+0.16 = 0.71, 0.23+0.36+0.17 = 0.76. **OK**
* All probabilities in [0.12, 0.78]; none outside [0, 1]; no 0.00 and no 1.00. **OK**
* Every regime is read as the **net change in new cases (or new deaths) at the endpoint versus now**; no
  monotonicity forced across horizons (`continued_trend` falls, `peak_decline` rises, `plateau` dips then
  recovers, `reacceleration` rises gently). **OK**
* Death `any_substantial_change` below case `any_substantial_change` at every horizon
  (0.58<0.61, 0.66<0.68, 0.71<0.74, 0.76<0.78), consistent with the near-zero case-to-death lag of §4.3. **OK**
* **40 rows** plus header; header exactly
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`;
  `country` = `DRC` on every row; `forecast_date` = 2026-10-06 and `anchor_date` = 2026-10-02 on every row. **OK**
* Horizon dates are the first four Sundays strictly after forecast_date 2026-10-06 (a Monday): 2026-10-11,
  2026-10-18, 2026-10-25, 2026-11-01, matching the runtime contract. **OK**
* `days_from_anchor` measured from 2026-10-02: 9, 16, 23, 30. **OK**
* Every CSV value is traceable: §7 tabulates the raw band integration and the final value side by side for all
  eight cells, §5.2 states μ, σ and the exact per-horizon size of each of the two adjustments (which equal the
  raw-to-final differences), and the worked example for cases at +1 is shown in full. **OK**
* Every current-outbreak figure traces to a file read this round: `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/spread-summaries/spread_summary.json`,
  `data/context-summaries/context_summary.json`, `data/context-summaries/screened_reports.json`,
  `data/spread-summaries/screened_reports.json`, `data/npi-summaries/npi_summary.json`,
  `data/pharma-summaries/pharma_summary.json`, or (explicitly labelled where used, namely the 21–25 September
  provincial case and laboratory splits) `reasoning/2026-09-29_turning-point-forecast.md`. All arithmetic
  above is done by hand and shown; no code was run. **OK**
* Safety boundary respected: only population-level surveillance counts, testing volumes and positivity rates,
  census totals and high-level intervention status are used; no laboratory, sampling, diagnostic, clinical,
  treatment, dosing or experimental-design detail is retrieved, restated or inferred. **OK**
