# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak (DRC; Uganda post-closure)

**forecast_date:** 2026-09-22 (from run context; no clock available)
**Output CSV:** `forecasts/turning_points/2026-09-22.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** `reasoning/2026-09-15_turning-point-forecast.md` — used as a prior and **substantially revised**, not copied.
**Round:** ninth (previous rounds 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15).

This forecast estimates the **probability that the shape of the reported curve changes** at four
point-in-time weekly snapshots. It is a regime classification, not a count forecast, and says nothing
about the level of cases/deaths, spillover risk or under-ascertainment.

**Headline change from last round.** The knife-edge broke — and it broke *downwards*, but not in the way
last round's balance-of-forces argument anticipated. **North Kivu, which I priced as doubling every 10.7
days, has halved: 230 confirmed cases Mon–Sat 7–12 September against 121 Mon–Sat 14–19 September, with
laboratory positivity collapsing from 24.40% to 12.15% on *higher* sample volume.** That is a genuine,
artifact-resistant decline signal. But **Ituri — 60% of 21-day incidence and 77% of the cumulative total —
has stopped declining (250 → 254 over the same like-for-like six days), and it has done so while its
laboratory analysed 38.8% fewer samples per day at a positivity that rose from 14.15% to 22.73%.** The
national curve therefore fell ~18% in a week (W37 572 → W38 ≈ 470) from a decline that is **half real and
half detection-side**. INSP itself states for 19 September that contact follow-up is "in retreat at 79.9%
as a consequence of falling reporting completeness in several health zones". Hence `any_substantial_change`
rises modestly to 0.55–0.67 for cases, `peak_decline` becomes the largest change bucket at +3/+4 for the
first time in this series, and `reacceleration` is held near last round's level (0.21–0.24) but on a
completely different mechanism: no longer a North Kivu explosion, but an **Ituri detection rebound on top
of sustained Ituri transmission**.

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC cumulative confirmed cases/deaths/recoveries, daily, 2026-05-14 → last row **2026-09-18** (7,614 / 3,676); isolation column |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: the GitHub INRB-UMIE/BDBV2026-Data series runs to **2026-09-16** (7,475 / 3,605 / 1,798 recovered / 905 in isolation). **2026-09-17 and 2026-09-18 come from `insp_gap_fallbacks` / `insp_fallback` PDF parses of SitRep N°126 and N°127.** The 09-17 parse again returned `national_cumulative_recovered_cases: "7"`, the same nonsense artifact as the 09-12 parse last round; it was dropped (both rows carry blank recoveries/isolation). Standing `parser_preferred_overrides` at 2026-08-08 and 2026-08-25 unchanged |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 883, INSP narrative SitRep-by-SitRep through **N°128, reporting day 19 Sep**, plus **WHO weekly external situation report 18, data as of 13 Sep**); Ituri (1766), North Kivu (5410), Uganda (4009), Butembo (5948), Goma (6704), Beni (9874), Tchomia (12413), Adja (16893) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (unchanged for a **ninth** round) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda cross-section at 2026-07-21 and **2026-07-28** — **frozen for a fourth consecutive round** |
| `data/context-summaries/context_summary.json` | WHO/INSP interpretation record (20207 — decisive this round), contact-tracing record (5291), alert record (7326), data-quality/unallocated-deaths record (4397), points-of-entry records (6000, 10115), Tshopo IPC record (24108) |
| `data/npi-summaries/npi_summary.json` | Alert-cascade record (753, daily to 19 Sep), contact-follow-up (1690), Ituri safe-burial (2488), **laboratory record (3226, daily provincial samples/positives to 19 Sep — the load-bearing series this round)**, treatment capacity (5345), point-of-entry (6876), North Kivu decontamination (8030), Ituri community engagement (9366), triage units (10895), Musienene ETC (11188), Ituri IPC rings (12413), North Kivu safe burial (12956), North Kivu HCW briefing (13380), North Kivu IPC score cards (13798), North Kivu risk communication (14306, 14443), Tshopo records (16685, 16918, 17035, 17388), Haut-Uélé records (17895, 18446), Bas-Uélé (18088) |
| `data/pharma-summaries/pharma_summary.json` | Treatment-capacity records (1097, 2055), **vaccination record (6724, 6727 — Bunia launch confirmed)**, Tshopo continuity of care (7593) |
| `data/context-summaries/screened_reports.json` | Report calendar; confirms INSP decks for 2026-09-11 → **2026-09-19** screened (the 09-19 deck screened on **2026-09-22**, i.e. today), and **a new AfroWHO report `2026-09-13_afro_who_reports.pdf` screened 2026-09-16** (= external situation report 18) |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register (checked; no effect this round) |

**Authority rule applied.** INSP (national MoH institute) daily situation reports are authoritative for the
daily series; WHO AFRO weeklies are authoritative for weekly/21-day accounting. **WHO report 18 (data as of
13 September 2026) is in repo and cross-validates the INSP daily series exactly on four independent
quantities:**

* cumulative 7,258 confirmed cases and 3,510 deaths at 13 September — identical to the CSV row for 2026-09-13;
* "Since report 17 a further **572** confirmed cases and **284** confirmed deaths were reported" — my
  hand-computed W37 from the series is 7,258 − 6,686 = **572** and 3,510 − 3,226 = **284**. Exact on both;
* 21-day national total 24 Aug–13 Sep = **1,674** — from the series, 7,258 − 5,584 = **1,674**. Exact;
* preceding 21 days 3–23 Aug = **1,782** — from the series, 5,584 − 3,802 = **1,782**. Exact.
  (WHO's stated −6.1% = 1,674/1,782 = 0.93939. Deaths: 3,510 − 2,680 = **830** against 2,680 − 1,707 =
  **973**; 830/973 = 0.85303 = **−14.7%**, exactly WHO's figure.)

All weekly incidence below is built from the **single INSP national cumulative reporting-day series**; no
WHO-weekly figure is mixed with a daily figure inside any ratio.

**Reporting calendar.** WHO AFRO weeklies in this outbreak are dated 2026-07-05, 07-12, 07-19, 07-26,
08-02, 08-09, 08-16, 08-23, 08-30, **09-06 (17)** and **09-13 (18)** — eleven consecutive Sundays, so
week-endings are Sundays. Sunday **2026-09-20 falls before forecast_date 2026-09-22 (a Tuesday)** and is
therefore correctly excluded as a horizon. The four weekly week-endings on/after forecast_date are
**2026-09-27, 2026-10-04, 2026-10-11, 2026-10-18**. ISO weeks used below: W34 = 17–23 Aug, W35 = 24–30 Aug,
W36 = 31 Aug–6 Sep, **W37 = 7–13 Sep (complete this round, WHO-confirmed)**, **W38 = 14–20 Sep (six of
seven days observed)**, W39 = 21–27 Sep.

---

## 2. Anchor choice and CSV integrity

### 2.1 The anchor is 2026-09-19, one day beyond the processed CSV

The processed numerical series ends at **2026-09-18 (7,614 / 3,676)**. The DRC national record in
`spread_summary.json` carries **INSP SitRep N°128 for the reporting day of 19 September 2026: 7,672
cumulative confirmed cases and 3,699 confirmed deaths (case fatality 48.2%)** — the same INSP source that
populates the CSV, one ingestion cycle ahead. The two reconcile exactly:

* 7,672 − 7,614 = **58**, and the narrative reports **58 new confirmed cases** on 19 September;
* 3,699 − 3,676 = **23**, and the narrative reports **13 community deaths confirmed by post-mortem swab plus
  10 confirmed intra-CTE deaths = 23**;
* the provincial split closes: Ituri 38 + North Kivu 14 + Haut-Uélé 5 + Tshopo 1 = **58** ✓.

I therefore anchor on **2026-09-19, 7,672 cases / 3,699 deaths**, and flag that the numeric CSV is one day
behind. `days_from_anchor` is measured from 2026-09-19.

### 2.2 Reporting-day series, 12–19 September (cumulative cases / cumulative deaths)

12 Sep 7,200/3,475 · 13 Sep 7,258/3,510 · 14 Sep 7,345/3,545 · 15 Sep 7,404/3,577 · 16 Sep 7,475/3,605 ·
17 Sep 7,541/3,639 · 18 Sep 7,614/3,676 · **19 Sep 7,672/3,699**.

Published daily new confirmations 13–19 Sep: **58, 87, 59, 71, 66, 73, 58**.
Published daily confirmed deaths 13–19 Sep: **35, 35, 32, 28, 34, 37, 23**.

### 2.3 Four-way reconciliation — exact on every one of the seven days

* Cases 13–19 Sep: 58+87+59+71+66+73+58 = **472**, and 7,672 − 7,200 = **472**. Exact.
* Deaths 13–19 Sep: 35+35+32+28+34+37+23 = **224**, and 3,699 − 3,475 = **224**. Exact.
* **Provincial sums close exactly on every day** (SitRep N°122–128):
  13 Sep Ituri 44 + NK 12 + Haut-Uélé 2 = 58 ✓; 14 Sep 57+21+9 = 87 ✓; 15 Sep Ituri 35 + NK 21 +
  Bas-Uélé 2 + Tshopo 1 = 59 ✓; 16 Sep 41+27+2+Tshopo 1 = 71 ✓; 17 Sep Ituri 37 + NK 20 + Tshopo 5 +
  HU 4 = 66 ✓; 18 Sep 46+18+6+Tshopo 3 = 73 ✓; 19 Sep 38+14+5+Tshopo 1 = 58 ✓.
* **Community / intra-CTE death splits close exactly on every day:** (23+12), (26+9), (16+16), (18+10),
  (16+18), (25+12), (13+10) = 35, 35, 32, 28, 34, 37, 23 = **224** ✓.
* **Ituri's daily laboratory positives equal Ituri's daily new confirmations on every one of the seven
  days** (44, 57, 35, 41, 37, 46, 38), and likewise for North Kivu (12, 21, 21, 27, 20, 18, 14), so there
  is **no re-sampling inflation** and no cross-provincial mis-assignment.

**There is no reconciliation batch anywhere in W37 or W38.** The 22 July harmonisation (+272 cases /
+174 deaths) remains the only such event in the outbreak.

**Provenance caveat.** 17 and 18 September in the CSV are PDF fallback parses (SitRep N°126, N°127) and
19 September exists only in the narrative record (SitRep N°128). All three reconcile exactly to the
published daily counts and provincial splits, so I treat cases and deaths as sound while noting that
recoveries and isolation are missing for 17–19 September.

**Truncation caveat.** W38 is missing Sunday 20 September, so its full-week total is projected (§4.1).
W37, projected last round at 587, landed at **572** — my projection was 2.6% high, the first time this
series has over-projected.

---

## 3. Countries included / excluded

**Included:**

* **DRC** — `status: active`, last confirmed case **2026-09-19**, **seven** affected provinces (Ituri,
  North Kivu, Haut-Uélé, Tshopo, Bas-Uélé, South Kivu, Sud Ubangi). The national count rose to **63 of 167
  affected health zones (37.7%)** on 18 September with the addition of **Dungu (Haut-Uélé)**, and 246 of
  3,104 health areas (7.9%): Ituri 28/36, North Kivu 16/34, Haut-Uélé 7/13, Tshopo 7/23, Bas-Uélé 3/11,
  South Kivu 1/34, Sud Ubangi 1/16. The primary object of this forecast.
* **Uganda** — **formally closed** (MoH declaration 2026-07-28; `spread_summary.json` `status: "ended"`,
  last confirmed case 2026-06-21; WHO report 17 lists status `ended`; report 18 adds nothing for Uganda).
  A strict reading of the inclusion rule ("not formally closed") would exclude it. I retain it, flagging
  the tension, because (i) the launching brief asks for DRC "and cross-border Uganda"; (ii) WHO continues
  to assess the risk of spread to DRC's land-border neighbours as **high**; (iii) eight previous rounds
  carried Uganda rows and comparability is requested. Its regime question is well posed as
  **P(renewed sustained transmission)** and its probabilities are set accordingly low.

**Excluded (and why):**

* **France** — single imported case (physician), WHO status `ended`, no secondary transmission, cumulative
  unchanged at one imported confirmed case and no death.
* **Germany** — single US humanitarian worker infected in Bunia and medevaced to Frankfurt; **single
  imported case with no local transmission** and no numerical series; excluded as in previous rounds.
* **South Sudan, Kenya, Central African Republic, Republic of the Congo** — preparedness/at-risk only, no
  confirmed case. (Sud Ubangi borders CAR and the Republic of the Congo, which is why WHO flags its
  addition, but neither country has a case.)
* Ituri, North Kivu, Haut-Uélé, Tshopo, Bas-Uélé, South Kivu and Sud Ubangi are DRC provinces, not
  countries, and add no forecast row.

---

## 4. DRC — anchor and growth arithmetic

**Anchor:** 2026-09-19 — **7,672 cumulative confirmed cases, 3,699 cumulative confirmed deaths**
(crude case fatality 3,699/7,672 = **48.21%**).

### 4.1 Weekly (Mon–Sun) confirmed cases, and the W38 projection

| ISO week | Dates | Cases | WoW ratio |
|---|---|---|---|
| W33 | 10–16 Aug | 5,021 − 4,381 = **640** | 1.105 |
| W34 | 17–23 Aug | 5,584 − 5,021 = **563** | 0.880 |
| W35 | 24–30 Aug | 6,100 − 5,584 = **516** | 0.917 |
| W36 | 31 Aug–6 Sep | 6,686 − 6,100 = **586** | 1.136 |
| W37 | 7–13 Sep | 7,258 − 6,686 = **572** (WHO report 18 confirms 572) | 0.976 |
| **W38** | **14–20 Sep (6 of 7 days = 414)** | **projected 470 (range 459–489)** | **0.822** |

**W38 projection arithmetic.** Six observed days (14–19 Sep) total 87+59+71+66+73+58 = **414** (mean
69.0/day). Sunday-value ÷ that week's daily mean, over five observed Sundays: 76/91.43 = 0.831 (16 Aug),
70/80.43 = 0.870 (23 Aug), 59/73.71 = 0.800 (30 Aug), 82/83.71 = 0.980 (6 Sep), **58/81.71 = 0.710
(13 Sep)**; mean factor **0.8382**. Solving 414 + 0.8382m = 7m gives m = 414/6.1618 = **67.19/day**, i.e.
20 Sep ≈ 56 and **W38 ≈ 470**. A low Sunday (45) gives 459; a high one (75) gives 489. Naive 7/6 scaling of
the six observed days gives 483, so the central estimate sits in 470–483; I use **470** and note the range.

**Rolling non-overlapping 7-day windows (ISO-alignment-free), observation only, no projection:**
Aug 23–29 = **527** · Aug 30–Sep 5 = **563** · Sep 6–12 = **596** · **Sep 13–19 = 7,672 − 7,200 = 472**.
Ratios 1.068, 1.059, **0.792**.

**Trailing 7-day total, day by day (cum(D) − cum(D−7)):** ending 12 Sep **596**, 13 Sep **572**,
14 Sep **588**, 15 Sep **561**, 16 Sep **533**, 17 Sep **519**, 18 Sep **501**, 19 Sep **472**. **Six
consecutive falls from 588 to 472 (−19.7%)** — the first sustained, monotone downward move of the outbreak,
against seven prior weeks pinned in a 516–640 band.

**Growth arithmetic, cases** (r from ln(ratio)/n days; Rt proxy = exp(r × Tg), Tg = 14 d)
* 1 week, ISO (572 → 470): ratio 0.82168; ln = −0.19637; r = **−0.028053/day**; halving **24.7 d**;
  **Rt proxy = exp(−0.39274) = 0.68**.
* 1 week, observation-only rolling (596 → 472): ratio 0.79195; ln = −0.23325; r = **−0.033322/day**;
  halving 20.8 d; **Rt proxy = exp(−0.46651) = 0.63**.
* 2 weeks (586 → 470): ratio 0.80205; ln = −0.22058; r = **−0.015756/day**; **Rt proxy = 0.80**.
* 3 weeks (516 → 470): ratio 0.91085; ln = −0.09335; r = **−0.004445/day**; **Rt proxy = 0.91**.
* 4 weeks (563 → 470): ratio 0.83481; ln = −0.18052; r = **−0.006447/day**; **Rt proxy = 0.84**.
* **WHO's independent 21-day accounting:** 1,782 → 1,674 = **−6.1%**; r = ln(0.93939)/21 =
  −0.062524/21 = **−0.002977/day**; **Rt proxy = 0.96**. (Note this window ends 13 September and
  **predates the entire W38 fall**, so it is a lagging check, not a confirmation.)
* Non-overlapping 14-day windows: Aug 23–Sep 5 = 6,604 − 5,514 = **1,090** (77.86/day); Sep 6–19 =
  7,672 − 6,604 = **1,068** (76.29/day); ratio **0.9798**, r = −0.001456/day, Rt proxy 0.98. **The
  fortnightly view has crossed from +5.8% last round to −2.0% this round.**
* Daily mean: W35 73.7 → W36 83.7 → W37 81.7 → **W38 69.0 observed / 67.2 projected**.

**Read: the reported national curve has turned down for the first time, hard — roughly −18% week-on-week
and −21% on the observation-only rolling windows.** The 1-week Rt proxy is 0.63–0.68, the 2-week 0.80, the
3-week 0.91, the 4-week 0.84 and WHO's (lagging) 21-day proxy 0.96. No look-back window now supports
growth. The honest description is **the first week of a decline**, and the interesting question is how much
of it is transmission and how much is detection.

### 4.2 Provincial decomposition — the handover has reversed

Like-for-like Monday–Saturday windows (7–12 September against 14–19 September; Sundays excluded on both
sides so the comparison is calendar-matched):

| Province | 7–12 Sep | /day | 14–19 Sep | /day | ratio | share (14–19 Sep) |
|---|---|---|---|---|---|---|
| Ituri | 250 | 41.67 | **254** | **42.33** | **1.016** | **61.4%** |
| North Kivu | 230 | 38.33 | **121** | **20.17** | **0.526** | **29.2%** |
| Haut-Uélé | 26 | 4.33 | 26 | 4.33 | 1.000 | 6.3% |
| Tshopo | 6 | 1.00 | 11 | 1.83 | 1.833 | 2.7% |
| Bas-Uélé | 1 | 0.17 | 2 | 0.33 | 2.000 | 0.5% |
| Sud Ubangi | 1 | 0.17 | 0 | 0.00 | 0.000 | 0.0% |
| **Total** | **514** | **85.67** | **414** | **69.00** | **0.805** | 100% |

* **North Kivu: r = ln(0.52609)/7 = −0.64243/7 = −0.091776/day; halving time 7.6 d; Rt proxy =
  exp(−1.28486) = 0.28.** (A 7.6-day halving is implausibly fast for true transmission alone and points to
  a mixture of real control gain and a shift in detection; see §4.4.)
* **Ituri: r = ln(1.0160)/7 = +0.015873/7 = +0.002268/day; Rt proxy = exp(+0.031745) = 1.03.** Flat, having
  been at ratio 0.806 (Rt proxy 0.65) in last round's like-for-like window.
* North Kivu weekly: W35 108 → W36 ≈ 191 → W37 242 → **W38 ≈ 141 (121 × 7/6)**. Ituri weekly: W37 294 →
  **W38 ≈ 296**.
* North Kivu's share of national confirmations fell from 44.7% (7–12 Sep) to **29.2%**; Ituri's rose from
  48.6% to **61.4%**. INSP's own key messages put Ituri at **56.1% (17 Sep), 63.0% (18 Sep) and 65.5%
  (19 Sep)** of the day's new cases and at 77.1–77.3% of the cumulative total.

**WHO report 18 (21-day windows 3–23 Aug vs 24 Aug–13 Sep) corroborates the *previous* configuration,
not the new one:**

* National **1,782 → 1,674 (−6.1%)**, deaths 973 → 830 (**−14.7%**); WHO's interpretation for 13 September
  is that "the outbreak remains uncontrolled and increasingly heterogeneous".
* **Ituri 1,338 → 1,004 (−25.0%)**, deaths 706 → 495 (−29.9%), 78.0% of cumulative cases;
  r = ln(0.75037)/21 = **−0.013687/day**, Rt proxy 0.83.
* **North Kivu 314 → 553 (+76.1%)**, deaths 213 → 299 (+40.4%); "a sharp and sustained increase, reaching
  its highest incidence since the start of the outbreak"; **Beni +109.4% (53 → 111)** and **Butembo +98.0%
  (51 → 101)**; **Goma the only North Kivu health zone with no case in the 21 days**.
* Haut-Uélé 120 → 100 (−16.7%); Tshopo 8 → 13; Bas-Uélé 2 → 3; Sud Ubangi 1 (new).
* Forty-nine of the 62 affected health zones (79.0%) reported at least one case in the 21 days; six of
  seven provinces have active transmission.

**This is the analytical crux of the round.** WHO's window says Ituri −25% and North Kivu +76%. The six
days *after* that window say the exact opposite: Ituri flat, North Kivu −47%. The two provinces have swapped
roles inside one week. Such a fast swap is either a genuine and unusually abrupt control gain in North Kivu
plus an Ituri rebound, or a detection artifact, or — as I argue below — **one of each**.

### 4.3 Weekly confirmed deaths

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W34 | 2,680 − 2,378 = **302** | 0.823 |
| W35 | 2,950 − 2,680 = **270** | 0.894 |
| W36 | 3,226 − 2,950 = **276** | 1.022 |
| W37 | 3,510 − 3,226 = **284** (WHO report 18 confirms 284) | 1.029 |
| **W38** | **6 of 7 days = 189; projected 221** | **0.778** |

**W38 death projection.** Six observed days (14–19 Sep) total 35+32+28+34+37+23 = **189** (mean 31.5/day).
Sunday death factors (Sunday ÷ that week's mean): 53/52.43 = 1.011, 38/43.14 = 0.881, 39/38.57 = 1.011,
51/39.43 = 1.293, **35/40.57 = 0.863**; mean **1.0118**. Solving 189 + 1.0118m = 7m gives m = 189/5.9882 =
**31.56/day**, i.e. 20 Sep ≈ 32 and **W38 ≈ 221** (range ~214–234).

**Trailing 7-day death totals:** ending 12 Sep **300**, 13 Sep **284**, 14 Sep **278**, 15 Sep **267**,
16 Sep **256**, 17 Sep **241**, 18 Sep **239**, 19 Sep **224**. **Seven consecutive falls (−25.3%).**
**Rolling non-overlapping windows:** Aug 23–29 **269** · Aug 30–Sep 5 **264** · Sep 6–12 **300** ·
**Sep 13–19 = 3,699 − 3,475 = 224**. Ratios 0.981, 1.136, **0.747**.

**Growth arithmetic, deaths**
* 1 week, ISO (284 → 221): ratio 0.77817; ln = −0.25075; r = **−0.035822/day**; halving **19.3 d**;
  **Rt proxy = exp(−0.50151) = 0.61**.
* 1 week, observation-only rolling (300 → 224): ratio 0.74667; ln = −0.29204; r = **−0.041720/day**;
  halving 16.6 d; **Rt proxy = exp(−0.58408) = 0.56**.
* 2 weeks (276 → 221): ratio 0.80072; ln = −0.22224; r = **−0.015874/day**; **Rt proxy = 0.80**.
* 3 weeks (270 → 221): ratio 0.81852; ln = −0.20026; r = **−0.009536/day**; **Rt proxy = 0.82**.
* 4 weeks (302 → 221): ratio 0.73179; ln = −0.31222; r = **−0.011151/day**; halving 62.2 d;
  **Rt proxy = 0.86**.
* **WHO 21-day national deaths:** 973 → 830 = **−14.7%**; r = ln(0.85303)/21 = **−0.007568/day**;
  **Rt proxy = 0.90**.
* Weekly deaths ÷ weekly cases: W36 47.1% → W37 49.7% → **W38 47.0%** — no lethality shift.
* **Crude CFR is flat:** 48.26% (12 Sep), 48.36, 48.26, 48.31, 48.23, 48.26, 48.28, **48.21% (19 Sep)**.
* **Composition — the single most diagnostic split of the round.** Like-for-like Mon–Sat: community deaths
  (post-mortem swab) **170 (7–12 Sep) → 114 (14–19 Sep), −32.9%**; intra-CTE deaths **79 → 75, −5.1%**.
  The death fall is almost entirely in the component whose count depends on swab logistics and laboratory
  throughput; the component ascertained inside facilities barely moved.
* Recoveries (CSV, available to 16 Sep): 1,726 (13 Sep) → 1,798 (16 Sep) = 72 over three days = **24.0/day**,
  against 27.0/day in the equivalent stretch of W37. INSP reports Ituri on 19 September with **85 new
  admissions against 74 exits including 13 recoveries** — i.e. the Ituri census is turning *up* again.

**Read: the death curve has fallen sharply, in step with cases rather than lagging them.** The 1-week Rt
proxy is 0.56–0.61, the 2-week 0.80, the 3-week 0.82, the 4-week 0.86 and WHO's 21-day proxy 0.90. But the
simultaneity with the case fall, and the −33% / −5% split between swab-dependent and facility-ascertained
deaths, is the fingerprint of a **shared ascertainment driver**, not of a lagged epidemiological effect.

### 4.4 Is the W38 fall real, or a reporting artifact? — the decisive section

**Evidence that the North Kivu decline is real (strong):**

1. **North Kivu laboratory positivity halved on *rising* sample volume.** From the laboratory record:
   13 Sep **12 of 164 (7.3%)**, 14 Sep **21 of 151 (13.9%)**, 15 Sep **21 of 160 (13.1%)**, 16 Sep **27 of
   217 (12.4%)**, 17 Sep **20 of 171 (11.7%)**, 18 Sep **18 of 116 (15.5%)**, 19 Sep **14 of 116 (12.1%)** —
   combined **133 of 1,095 = 12.15%** at **156.4 samples/day**, against 7–10 September's 143 of 586 =
   **24.40%** at 146.5/day. **Positivity down 12.2 points while samples/day rose 6.8%.** Falling positivity
   on more testing is the cleanest possible non-artifact decline signal and it is unambiguous.
2. **North Kivu response scaled up materially in exactly this window**: eight triage units installed on
   16 September and three more on 18 September; training of the decontamination teams of Kalunguta, Beni
   and Mabalako launched on 17 September with IMA/MOMENTUM support; **879 providers briefed and 279
   health-care establishments accompanied on 18 September**; safe-burial swab coverage **98.4% (17 Sep,
   60 of 61) and 95.5% (18 Sep, 42 of 44)**; 10,508 home visits reaching 29,430 people on 18 September;
   Musienene Ebola treatment centre construction continuing on 18 and 19 September; bed base raised
   220 → **228**.
3. **North Kivu's intra-CTE deaths fell** (6, 3, 6, 1 on 13–16 September against a W37 run that included
   days of 24 and 18 nationally).

**Evidence that the North Kivu decline is incomplete or partly detection-side (real but qualified):**

1. **The North Kivu patient census kept rising while confirmations halved**: 332 (13 Sep) → 348 (14 Sep) →
   376 (16 Sep) → **392 (18 Sep)** → 376 (19 Sep), against 228 standard-structure beds — **164.9–171.9%**
   occupancy, with 42.1–45% of patients managed outside Ebola treatment centres and **no bed available at
   Butembo or Katwa**. A census cannot rise on a halving of new confirmations unless patients are
   accumulating or suspects are queueing untested.
2. **North Kivu sample volume itself collapsed at the end of the window**: 217 (16 Sep) → **116 (18 Sep) →
   116 (19 Sep)**, with positivity ticking back up to 15.5% then 12.1%. The last two days of the anchor week
   are thin.
3. **North Kivu infection prevention and control is worse, not better**: score-card mean **17.6% on
   18 September** across 19 establishments, against 32.3% on 11 September; household decontamination **5 of
   15 (33.3%)** on 18 September; the decontamination teams of **Biena, Masereka, Kyondo, Mabalako and
   Vuhovi remained untrained**; contact follow-up in North Kivu **69.2% (13 Sep)** and 82.2–83.3%
   (18 Sep), the weakest of the large provinces.
4. **North Kivu is not being vaccinated.** The pharma record lists Tshopo, Bas-Uélé, Ituri, Haut-Uélé and
   Sud Ubangi as vaccination sites; North Kivu appears nowhere.

**Evidence that the *national* fall is materially a detection contraction (strong, and new this round):**

1. **Ituri's laboratory throughput collapsed 38.8% while its positivity rose 8.6 points.** Ituri samples
   analysed: 211 (13 Sep), 203, 177, 204, 165, 200, 151 (19 Sep) = **1,311 over seven days = 187.3/day**
   with **298 positives = 22.73%**, against 7–10 September's **1,223 samples over four days = 305.8/day**
   with 173 positives = **14.15%**. **Fewer tests, much higher yield** — the textbook signature of
   under-ascertainment. Ituri's reported cases are flat (250 → 254) *only because* the positivity rose
   enough to offset the lost volume.
2. **National testing fell while alerts and suspected cases rose.** National samples analysed: 387 (13 Sep),
   409, 362, 447, 377, ~356, 292 (19 Sep) ≈ **376/day**, against roughly **450–480/day** on 7–10 September
   (−18%). Over the same days alerts rose — 1,965 (13 Sep), **2,590 (15 Sep)**, **2,819 (17 Sep)**,
   1,852 (18 Sep), **2,399 (19 Sep)** — with validated suspected cases 351, 423, 360, 427 and 179–201
   transferred to transit/treatment centres daily. **More suspects, fewer tests.**
3. **INSP says so explicitly.** Its key messages for 19 September note that "the contact-follow-up rate is
   in retreat at **79.9%** as a consequence of **falling reporting completeness in several health zones**",
   after 78.6% on 13 September (21,935 of 27,905; North Kivu 69.2%, Haut-Uélé 65.7%, Sud Ubangi 41.0%).
   Verification rates were 89.9% (13 Sep), 75.8% (15 Sep), 88.9% (17 Sep), **78.1% (18 Sep)**, 88.9%
   (19 Sep) — volatile and materially below the 92–95% of early August.
4. **The death split points the same way**: swab-dependent community deaths −32.9%, facility-ascertained
   intra-CTE deaths −5.1%.
5. **National isolation census rose**: 819–837 on 6–10 September to 905, 938, 930, 905 on 13–16 September.
   More people in isolation, fewer confirmations.

**Evidence that Ituri's underlying epidemic is not improving:**

1. **Ituri safe-and-dignified-burial alerts are flat to rising**: 68 (13 Sep), 79, 83, …, **104 (18 Sep)**,
   99 (19 Sep) — the 18 September figure is the highest of the outbreak — against a W37 mean of 88.7/day.
   Swab coverage improved (83.1%, 83.1%, 92.4%, 86.3%, 84.8%), so the *fall* in confirmed community deaths
   is not explained by worse burial-side swabbing; it is explained by the laboratory.
2. **Ituri's census is turning up again**: 472 (13 Sep), 485 (14 Sep), 442 (16 Sep), 434 (18 Sep),
   **439 (19 Sep)** on 1,015 beds, with 85 admissions against 74 exits on 19 September.
3. **INSP's key messages for 17, 18 and 19 September describe transmission as "remaining sustained in Ituri,
   North Kivu and Haut-Uélé", with a "rebound in Tshopo"**, and read the fact that five provinces each
   notified at least one case in the preceding seven days as "**active and persistent community
   transmission**". Nothing in the qualitative record describes control.
4. **Geographic expansion has not stopped**: **Dungu (Haut-Uélé) became the 63rd affected health zone on
   18 September**; Tshopo rose 6 → 11 cases Mon–Sat with 29.4% positivity on 17 September; Bas-Uélé
   notified sporadically; Sud Ubangi has acquired 300 ERVEBO doses for a province whose true size is still
   unknown.

**Verdict.** The reported national fall of ~18–21% is **approximately half genuine and half detection**.
North Kivu's contribution (−109 cases Mon–Sat) is corroborated by a halving of positivity on more tests and
by a real, datable response surge, and I treat it as largely real though incomplete. Ituri's contribution is
not a fall at all — it is a flat reported count on 39% less testing at 61% higher positivity, in a province
whose burial alerts are at an outbreak high and whose census is turning up. **The single largest artifact
risk this round therefore works *downward* on the reported curve, and it is the mirror image of last
round's:** a laboratory-throughput contraction in the epicentre is making the curve look better than the
transmission is. Any recovery of Ituri testing volume would produce a *reported* jump that is detection
catch-up, not new transmission — and would land in the `reacceleration` bucket.

### 4.5 Other confounders and response changes

1. **Vaccination has finally reached the epicentre — three days before the anchor.** INSP reports for
   19 September 2026 the **official launch of the campaign of vaccination of frontline persons (PPL) at the
   Grand Laboratoire of Bunia, Ituri, with MSF support** (delayed from the planned 15 September). Elsewhere:
   Tshopo **2,810 of 11,703 targeted (24.0%)** vaccinated; **compassionate vaccination started at Ganga
   (Bas-Uélé) on 16 September with 600 PPL vaccinated in that province**; Haut-Uélé doses deployed towards
   Isiro with cold-chain materials received; **Sud Ubangi acquired 300 ERVEBO doses**. This is still
   **frontline-worker vaccination, not ring vaccination of contacts**, and **North Kivu is not covered at
   all**. Its plausible effect on incidence is at +2 to +4 and is modest.
2. **Points of entry remain fully functional**: all strategic points of entry and control functional (100%)
   on 18 September, **281,145 travellers** that day, 97.0% screened and 97.0% washing hands. Isolation
   facilities still lacking at Kavimvira, Kalundu Port SNCC and Baraka (South Kivu), and threats against
   providers persist on one axis.
3. **Contact follow-up is degrading**: 78.6% (13 Sep), 87.2% (17 Sep), **87.8% (18 Sep)**, **79.9%
   (19 Sep)** on a base that grew to 30,541 contacts. Provincial spread on 18 September: Ituri 94.0%,
   Bas-Uélé 91.5%, North Kivu 82.2%, Haut-Uélé 78.0%, Tshopo 75.3%, Sud Ubangi 100.0%.
4. **Ituri's IPC ring coverage improved**: 27 rings opened on 18 September (**61.3%**, against 42.4% on
   12 September), 69 of 72 identified households decontaminated (**95.8%**), 13 health facilities
   decontaminated, 30 hygiene kits at Mongbwalu and 78 to schools.
5. **Tshopo remains the weakest link on IPC**: only **2.2% (2/93)** of health-care establishments score
   above 80%, the Makiso-Kisangani incinerator is out of order, IPC inputs insufficient in households,
   schools, markets and churches; 95 frontline workers in Kabondo and Makiso-Kisangani were in training on
   18 September. Tshopo's cases rose 6 → 11 Mon–Sat with 29.4% positivity on 17 September.
6. **Seven health zones have passed ~42 days without a confirmed case** (Adja, Kambala and Mahagi in Ituri;
   Goma in North Kivu; Miti-Murhesa in South Kivu; Lubunga and Wanie-Rukula in Tshopo), and WHO adds
   Ariwara and Aungba to the list of Ituri zones with no case in 24 Aug–13 Sep.
7. **The unallocated Ituri death block** remains an attribution problem inside Ituri's provincial total, not
   a national-total problem; a reallocation would be an artifact, not a regime change, and is not priced
   into `reacceleration`.

### 4.6 Regime definitions applied to DRC this round

The anchor trajectory is:

> **the first week of a reported decline — weekly confirmed cases 586 (W36) → 572 (W37) → ~470 (W38),
> −17.8% week-on-week and −20.8% on the observation-only rolling windows, trailing-7 falling six days
> straight from 588 to 472; 1-week Rt proxy 0.63–0.68, 2-week 0.80, 3-week 0.91, 4-week 0.84, WHO
> (lagging) 21-day proxy 0.96 — driven entirely by North Kivu (−47.4% Mon–Sat, positivity 24.40% → 12.15%
> on more tests, Rt proxy 0.28) while Ituri is flat (250 → 254, Rt proxy 1.03) on 38.8% fewer laboratory
> samples per day at positivity 14.15% → 22.73%. Deaths fell in step, 284 → ~221 (−22%), the fall being
> −32.9% in swab-dependent community deaths against only −5.1% in facility-ascertained intra-CTE deaths.**

Mapping of the four buckets (regime at the horizon endpoint versus this anchor trajectory):

* `continued_trend` — the decline that has just begun persists at broadly its present pace and no more:
  week-on-week ratios in about **[0.80, 0.94]**, i.e. roughly **375–440 cases at +1, 320–400 at +2,
  270–370 at +3, 230–345 at +4**; deaths correspondingly **175–210 at +1** down to **105–165 at +4**. No
  levelling off, no rebound, and no decisive multi-week collapse.
* `plateau` — the fall **stops**: two consecutive weekly ratios within about ±6% and a level of roughly
  **445–520 cases** (deaths **205–240**) at the horizon, i.e. net near-zero change versus now. This is the
  natural landing point if Ituri stays flat and North Kivu's halving decelerates, and it is also where a
  "testing contraction reverses just enough to offset a real decline" path lands.
* `peak_decline` — a **clear peak followed by sustained decline**: the downturn consolidates into a
  multi-week, corroborated fall decisively below the continuation path — roughly **≤ 300 cases/week by +2,
  ≤ 220 by +3, ≤ 160 by +4**, or two consecutive weekly ratios ≤ 0.75, with the decline visible in
  *positivity on stable or rising test volume* in Ituri as well as North Kivu. Deaths **≤ 145 by +3,
  ≤ 105 by +4**.
* `reacceleration` — a **substantial upward change**: weekly cases at the horizon back at or above
  **~560** (the W35–W37 band), or two consecutive weeks each ≥ +12%; equivalently an Ituri laboratory
  recovery to ≥ 280 samples/day at ≥ 18% positivity, a renewed North Kivu rise above ~250/week, a Tshopo /
  Haut-Uélé / Sud Ubangi breakout, an eighth province, or (for deaths) ≥ ~290/week.

**Central mixture projection, as a sanity check.** Apportioning W38's ~470 by observed shares (Ituri 289,
North Kivu 137, Haut-Uélé 30, Tshopo 13, other 1) and applying plausible weekly factors:

* *Central* — Ituri ×0.95 (flat-to-slightly-down; testing steadies), North Kivu ×0.75 (decline continues but
  decelerates off a 7.6-day halving), Haut-Uélé ×1.00, Tshopo ×1.00 → 275 + 103 + 30 + 13 + 1 = **422**,
  ratio **0.90**: `continued_trend`. Iterating the same factors with further deceleration in North Kivu
  gives **392** at +2, **372** at +3 and **358** at +4 — i.e. **the central path stays inside
  `continued_trend` throughout, drifting toward the `plateau` boundary**.
* *Testing rebound / Ituri resurgence* — Ituri ×1.35 (laboratory volume back to ~280/day at ~20%
  positivity), North Kivu ×0.85, Haut-Uélé ×1.20, Tshopo ×1.30 → 390 + 116 + 36 + 17 = **559**,
  ratio **1.19**: `reacceleration` already at +1.
* *Sustained burn-out* — Ituri ×0.75, North Kivu ×0.60, Haut-Uélé ×0.80, Tshopo ×0.80 → 217 + 82 + 24 +
  10 = **333**, ratio **0.71**: `peak_decline`.
* *Level-off* — Ituri ×1.05, North Kivu ×0.90, Haut-Uélé ×1.00, Tshopo ×1.00 → 303 + 123 + 30 + 13 =
  **469**, ratio **1.00**: `plateau`.

The four mixtures span **333–559 at +1 (ratio 0.71–1.19)**, centred **422**. The spread is wide in both
directions, which is why no bucket dominates and why `continued_trend` sits below 0.50 even at +1.

### 4.7 DRC probabilities and their justification

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-27 | 8 | 0.45 | 0.19 | 0.15 | 0.21 | 0.55 |
| +2 | 2026-10-04 | 15 | 0.39 | 0.19 | 0.18 | 0.24 | 0.61 |
| +3 | 2026-10-11 | 22 | 0.35 | 0.17 | 0.25 | 0.23 | 0.65 |
| +4 | 2026-10-18 | 29 | 0.33 | 0.15 | 0.31 | 0.21 | 0.67 |

* **`any_substantial_change` is revised up at every horizon** (0.48→0.55, 0.56→0.61, 0.61→0.65, 0.64→0.67).
  The reason is that the anchor regime is only **one week old** and internally contradictory: a province
  halving in seven days (implausibly fast for transmission alone) next to a province that is flat on
  collapsing test volume. A one-week-old regime built on two mutually inconsistent provincial signals is
  the least persistent configuration available, and this outbreak has a documented history of reversion —
  W34 −12.0% and W35 −8.3% were followed by W36 **+13.6%**.
* **`continued_trend` falls 0.45 → 0.33 and is modal only at +1 and +2.** Simple persistence of a
  −8% to −20%/week glide is the single most likely individual outcome at short lead — the trailing-7 has
  fallen six days running and the central mixture (422, ratio 0.90) sits squarely inside the band — but the
  decline rate implied by North Kivu's 7.6-day halving cannot persist, so the regime must resolve one way
  or the other within a few weeks.
* **`peak_decline` climbs 0.15 → 0.31 and becomes the largest change bucket at +3 and +4 — the first time
  in this forecast series.** The supporting evidence is now concrete and multi-sourced: North Kivu
  positivity **24.40% → 12.15% on 6.8% more samples per day**; eleven triage units installed on 16 and
  18 September; decontamination-team training launched at Kalunguta, Beni and Mabalako; 879 providers
  briefed and 279 facilities accompanied on 18 September; North Kivu safe-burial swab coverage 95.5–98.4%;
  WHO's own 21-day national numbers already −6.1% in cases and −14.7% in deaths with **Ituri −25.0% and
  −29.9%**; seven health zones past 42 days silent and Goma the only North Kivu zone with no case in
  21 days; **ERVEBO frontline vaccination launched at Bunia on 19 September**, Bas-Uélé from 16 September
  and Tshopo at 24.0% coverage; and four months of epidemic in a concentrated Bunia–Mongbwalu–Rwampara
  corridor. It is deliberately low at +1 (0.15) because at eight days it would require the curve to fall a
  further ≥25% from a level it has only just reached, and it is capped at 0.31 at +4 because a *sustained*
  national decline requires **Ituri** — 61% of current incidence — to actually turn, and Ituri's own
  indicators (flat cases, rising positivity, record burial alerts, rising census, sustained transmission per
  INSP) say it has not.
* **`reacceleration` is held at 0.21–0.24, essentially unchanged from last round (0.20–0.26), but on an
  entirely different mechanism.** Last round it was North Kivu's explosion; this round it is
  (i) **an Ituri detection rebound** — a return to ~280–300 samples/day at anything like 20% positivity
  restores ~390–420 Ituri cases/week on its own and puts the national total back near 560;
  (ii) **sustained true Ituri transmission** — INSP's key messages, burial alerts at an outbreak-record 104,
  census turning up (85 admissions vs 74 exits on 19 Sep), Ituri Rt proxy 1.03 in the like-for-like window;
  (iii) **North Kivu's unresolved clinical burden** — census 376–392 at 165–172% of standard beds, no bed at
  Butembo or Katwa, IPC score cards at **17.6%**, five health zones with untrained decontamination teams,
  contact follow-up 69–82%, and **no vaccination at all**; (iv) **continuing geographic expansion** — Dungu
  (63rd health zone) on 18 September, a Tshopo rebound at 29.4% positivity, Sud Ubangi still not reporting
  reliably. It peaks at +2 (0.24), when a detection catch-up would most plausibly land, and eases slightly
  at +3/+4 as mass migrates to `peak_decline`.
* **`plateau` runs 0.19 / 0.19 / 0.17 / 0.15.** It is the home of the "North Kivu's halving decelerates,
  Ituri stays flat, and the national curve simply settles at ~450–500" scenario — the level-off mixture
  (469, ratio 1.00). It is the most likely *single* landing point of the four change buckets at +1 and +2
  because both of the offsetting forces are already visible in the data.
* Non-monotonicity is permitted and used: `continued_trend` falls, `peak_decline` rises, `plateau` is flat
  then eases, and `reacceleration` rises then eases.

**Deaths** — same direction, damped and lagged; every death regime-change probability is strictly below the
case one at the same horizon, as the case-to-death lag requires.

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-27 | 8 | 0.51 | 0.18 | 0.11 | 0.20 | 0.49 |
| +2 | 2026-10-04 | 15 | 0.44 | 0.18 | 0.16 | 0.22 | 0.56 |
| +3 | 2026-10-11 | 22 | 0.39 | 0.16 | 0.24 | 0.21 | 0.61 |
| +4 | 2026-10-18 | 29 | 0.36 | 0.14 | 0.30 | 0.20 | 0.64 |

`any_substantial_change` is below cases at every horizon (0.49<0.55, 0.56<0.61, 0.61<0.65, 0.64<0.67).

* **`continued_trend` is more strongly modal than for cases at +1 (0.51 vs 0.45)** because the death series
  has fallen for seven consecutive trailing-7 days and single-direction runs of that length have not
  reverted within a week in this outbreak.
* **`reacceleration` (0.20–0.22) stays above `peak_decline` until +3** for one dominant, concrete reason:
  **the death fall is concentrated in exactly the ascertainment-sensitive component.** Community deaths
  confirmed by post-mortem swab fell 170 → 114 (−32.9%) Mon–Sat while intra-CTE deaths fell only 79 → 75
  (−5.1%), and Ituri's burial-side swab coverage actually *improved* (83–92% against 66.7% last round) —
  so the missing confirmations are stuck at the laboratory, not at the graveside. Ituri's burial alerts hit
  an outbreak-record 104 on 18 September. If Ituri laboratory throughput recovers, a large block of
  community deaths is confirmed at once and the reported death curve steps back up without any change in
  mortality. Secondary upward forces: national contact follow-up in retreat at 79.9% on falling reporting
  completeness; North Kivu's 165–172% bed occupancy and 17.6% IPC scores; and the mechanical lag from
  W36–W37 cases (586 and 572) still feeding deaths into W39–W40.
* **Countervailing, and why `peak_decline` reaches 0.30 at +4:** WHO's independent 21-day death figures are
  **−14.7% nationally and −29.9% in Ituri (706 → 495)**; the 2-, 3- and 4-week Rt proxies are 0.80, 0.82 and
  0.86; the crude CFR is flat at 48.2% so nothing about the fall is a lethality artifact; North Kivu's
  intra-CTE deaths fell (6, 3, 6, 1 on 13–16 Sep); North Kivu safe-burial swab coverage is 95.5–98.4%; and
  ERVEBO reached Bunia on 19 September. If cases turn decisively at +1/+2, deaths follow at +3/+4 — which is
  why `peak_decline` overtakes `reacceleration` at +3.
* **`plateau` runs 0.18 / 0.18 / 0.16 / 0.14** — the "deaths settle at 205–240/week" reading, coherent given
  the offsetting composition.
* **A note on what would *not* count.** A reallocation of the unallocated Ituri treatment-centre deaths by
  health zone is an attribution exercise inside a total already counted nationally; it is an artifact, not a
  regime change, and is not priced into `reacceleration`. What *is* priced is a genuine laboratory
  catch-up on community-death swabs.

---

## 5. Uganda — anchor and read

**Anchor:** 2026-07-28 — **20 cumulative confirmed cases, 2 confirmed deaths**
(`numerical_data_uganda_cases.csv` last row; `numerical_data_uganda_numerical_values.csv` row 3). The daily
case file is unchanged for a **ninth** consecutive round and the cross-section is **frozen for a fourth**
(no new row, no changed cell). Standing values: `active_contacts_under_follow_up` **0**;
`contacts_completed_21_day_follow_up` **821** of `contacts_listed_all_time` **831**; `current_admissions`
**0**; `recoveries` **18**; `cumulative_deaths` **2** (18 + 2 = 20, every case resolved);
`alerts_verified` 594 of 604; `travellers_screened` 5,465; `imported_cases` 15, `local_cases` 5;
`total_persons_tested` 3,525 → cumulative positivity 20/3,525 = **0.567%**.

Arithmetic: last new confirmed case **2026-06-21** (cumulative 19 → 20). From 2026-06-22 to forecast_date
2026-09-22 is **93 days = 13.3 weeks** of consecutive zero days (9 days in June + 31 July + 31 August +
22 September). Weekly incidence has been 0 for thirteen consecutive weeks, so no ratio, no r, Rt undefined
in the reported data. The second confirmed death dates to 2026-05-28, **117 days = 16.7 weeks** before
forecast_date.

**Status: formally ended.** MoH declaration 2026-07-28; `spread_summary.json` `status: "ended"`;
WHO external situation report 17 (data 6 September) lists Uganda's outbreak status as `ended`, with
cumulative totals unchanged at 20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable
death (21 cases, 3 deaths, CFR 14.3%); report 18 adds nothing for Uganda. WHO "continues to assess the risk
of spread to countries sharing land borders with the Democratic Republic of the Congo as high". The salient
regime change is therefore `reacceleration` = a **re-introduction that seeds renewed sustained
transmission**.

### 5.1 Balance of forces — the corridor risk has changed address again

*Upward:*
* **The DRC source epidemic is 6.6% larger than at the last anchor** (7,672 vs 7,200 cumulative) and
  **7.3x** its size on the date of Uganda's last case (1,048 on 21 Jun).
* **Tchomia — the Lake Albert health zone directly opposite Uganda — has accelerated sharply and is now the
  clearest Uganda-facing signal.** Cumulative confirmed cases 55 (23 Aug) → 57 (29 Aug) → 60 (3 Sep) →
  62 (7 Sep) → 65 (10 Sep) → 69 (12 Sep) → 71 (13 Sep) → 73 (14 Sep) → **75 (15 Sep)**: roughly **2 cases
  in the week to 30 Aug, 3 in the week to 6 Sep, 11 in the week to 13 Sep and 4 more on 14–15 Sep**. Its
  last confirmed case is 2026-09-15 and its status is `active`. Tchomia hosts the jointly run Kasenyi
  laboratory on the DRC–Uganda cross-border axis.
* **Ituri as a whole — the province feeding the Lake Albert and West Nile corridors — has stopped
  declining** (250 → 254 Mon–Sat) and is testing 38.8% less, so undetected chains near the border are more
  likely than a week ago.
* **National detection capacity is contracting** (samples ≈ 376/day against 450–480, contact follow-up
  79.9%, reporting completeness explicitly falling), which raises the chance that a border-adjacent chain
  goes unnoticed on the DRC side before it crosses.
* Uganda's own post-closure surveillance is **not re-reported in repo after 28 July**, so the observed zero
  may be partly stale rather than genuinely observed.

*Downward:*
* **Thirteen consecutive weeks (93 days) with zero confirmed cases** despite a source epidemic that has
  grown 7.3x.
* **The Beni–Kasindi corridor risk has fallen sharply.** Beni was WHO report 18's fastest-growing zone
  (+109.4% over 21 days), but North Kivu as a whole halved in the anchor week with positivity 24.40% →
  12.15% on more tests, and **Goma is the only North Kivu zone with no case in 21 days** while the
  province's response finally scaled (triage units, decontamination training, 879 providers briefed).
* **The West Nile corridor is quiet and getting quieter**: WHO report 18 names **Adja, Ariwara, Aungba,
  Kambala and Mahagi** among the Ituri health zones with **no confirmed case in 24 Aug–13 Sep**, and INSP
  lists Adja, Kambala and Mahagi among seven zones nationally past ~42 days without notification.
* **DRC-side border control holds**: all strategic points of entry and control functional (100%) on
  18 September, 281,145 travellers screened at 97.0% with 97.0% handwashing.
* Uganda holds zero active contacts, zero admissions, all 20 cases resolved, cumulative positivity 0.567%,
  two mobile laboratories at Bwera and Arua, an activated PHEOC and regional EOCs and District Task Forces
  across 31 high-risk districts.

**Explicit hazard arithmetic.** Detected-importation hazard held at **λ ≈ 0.07/week**, unchanged for a third
round: the source epidemic is larger, Tchomia has accelerated and DRC detection is contracting, but this is
offset by the collapse of the Beni–Kasindi corridor signal, a West Nile corridor now with five silent
Ituri zones, a falling national curve, fully functional points of entry and another zero week. (For
reference: two detected introductions in the ~5.3 weeks from 15 May to 21 June would give 0.38/week;
pooling all 18.6 weeks from 15 May to forecast_date gives 2/18.6 = 0.11/week; a Poisson upper bound on 0
events in 13.3 weeks alone still admits ~0.22/week at 95%. This remains the least well-constrained number
in the forecast.)

Time from forecast_date to horizons: 5, 12, 19, 26 days = 0.714, 1.714, 2.714, 3.714 weeks.
P(≥1 detected importation) = 1 − exp(−0.07w) = **0.0488, 0.1131, 0.1730, 0.2289**.

* `reacceleration` = P(importation) × P(seeds sustained transmission *visible in the reported series* by the
  horizon), discounting at short lead for incubation plus confirmation of a *secondary* case: factors
  ≈ 0.10, 0.25, 0.35, 0.42 → 0.0049, 0.0283, 0.0606, 0.0961; plus ~0.004 for an already-circulating
  undetected chain (small — 42 days complete, 3,525 tested, no positive — but the in-repo Ugandan series is
  now eight weeks stale) → **0.01, 0.03, 0.06, 0.10** (0.01 held as a floor).
* `plateau` = an isolated re-introduced case reported without onward growth — a level shift off zero
  netting to near-zero change ≈ P(importation) × P(no sustained spread) × 0.7, the 0.7 allowing for
  weekly-snapshot reporting lag, for a Congolese case detected at the border being attributed to DRC, and
  for Uganda's frozen in-repo series → 0.0488×0.90×0.7 = 0.031; 0.1131×0.75×0.7 = 0.059;
  0.1730×0.65×0.7 = 0.079; 0.2289×0.58×0.7 = 0.093 → **0.03, 0.06, 0.08, 0.09**.
* `peak_decline` = a small flare that has already peaked and is receding at the horizon, requiring both a
  flare and its resolution ≈ **0.01, 0.01, 0.02, 0.02**.
* A formal end-of-outbreak declaration is **not** a regime change in the incidence curve and is excluded
  (it has already happened).

### 5.2 Uganda probabilities

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-27 | 61 | 0.95 | 0.03 | 0.01 | 0.01 | 0.05 |
| +2 | 2026-10-04 | 68 | 0.90 | 0.06 | 0.01 | 0.03 | 0.10 |
| +3 | 2026-10-11 | 75 | 0.84 | 0.08 | 0.02 | 0.06 | 0.16 |
| +4 | 2026-10-18 | 82 | 0.79 | 0.09 | 0.02 | 0.10 | 0.21 |

Unchanged from last round. This reflects a **genuine offset, not an absence of analysis**: the accelerating
Uganda-facing signal has moved from the Beni–Kasindi corridor (now sharply down) to Tchomia on Lake Albert
(now sharply up), and Ituri's testing contraction raises the undetected-chain risk, while a thirteenth zero
week, five silent West Nile zones, fully functional points of entry and a falling national curve pull the
other way.

**Deaths** (a change requires a *new* death in a country whose last confirmed death was 2026-05-28,
16.7 weeks before forecast_date; Uganda's own case fatality among confirmed cases is 2/20 = 10%, though
DRC's current 48.21% means an imported late-presenting case could well be fatal, so a death change is
strictly rarer and later than a case change)

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-27 | 61 | 0.97 | 0.01 | 0.01 | 0.01 | 0.03 |
| +2 | 2026-10-04 | 68 | 0.95 | 0.02 | 0.01 | 0.02 | 0.05 |
| +3 | 2026-10-11 | 75 | 0.92 | 0.03 | 0.01 | 0.04 | 0.08 |
| +4 | 2026-10-18 | 82 | 0.90 | 0.03 | 0.01 | 0.06 | 0.10 |

---

## 6. Leading indicators to watch (would revise these numbers fastest)

1. **Ituri laboratory sample volume against Ituri positivity — the single most important series this
   round, and it has swapped places with North Kivu's.** 1,311 samples over 13–19 September (187.3/day) at
   **22.73%** positivity, against 305.8/day at 14.15% on 7–10 September. **A recovery to ≥ 280 samples/day
   at ≥ 18% positivity would push `reacceleration` above 0.30 at +2/+3 and should be read as detection
   catch-up, not new transmission. A fall of positivity below ~15% on ≥ 250 samples/day would push
   `peak_decline` above 0.35.** A continued 180–200/day at 22–25% means the national curve is being read
   through a shrinking window and no conclusion is safe.
2. **North Kivu positivity against North Kivu sample volume.** 133 of 1,095 (12.15%) on 13–19 September
   against 143 of 586 (24.40%) on 7–10 September, but volume fell to **116/day on 18 and 19 September**.
   Two more days above 18% on ≥ 170 samples/day would move mass back to `reacceleration`; sustained
   10–13% on ≥ 170/day would confirm the province has genuinely turned.
3. **North Kivu's patient census against its 228 standard beds.** 332 → 348 → 376 → **392** → 376, i.e.
   165–172% occupancy with 42–45% of patients outside Ebola treatment centres and no bed at Butembo or
   Katwa. A census that keeps rising while confirmations fall is the strongest single argument that North
   Kivu's decline is partly detection.
4. **Ituri's burial alerts and census.** SDB alerts 68, 79, 83, …, **104 (18 Sep, an outbreak record)**,
   99 (19 Sep) at 83–92% swab coverage; census 472 → 485 → 442 → 434 → 439 with **85 admissions against
   74 exits on 19 September**. Flat-to-rising alerts with falling confirmed community deaths is the
   laboratory bottleneck made visible.
5. **The community-death versus intra-CTE split.** −32.9% against −5.1% Mon–Sat. If community deaths stay
   depressed while intra-CTE deaths also start falling, the death decline is real; if community deaths
   rebound sharply in one week, it was a laboratory queue.
6. **Reporting completeness and contact follow-up.** 78.6% (13 Sep), 87.8% (18 Sep), **79.9% (19 Sep)**,
   with INSP attributing the retreat to falling reporting completeness. A recovery above 88% sustained
   would make the observed decline much more credible; a further slide would make it much less so.
7. **Vaccination.** PPL vaccination **launched at Bunia on 19 September** with MSF support; Tshopo at
   2,810/11,703 (24.0%); Bas-Uélé compassionate vaccination from 16 September with 600 PPL; Haut-Uélé
   doses to Isiro; Sud Ubangi 300 doses. **North Kivu has none.** Any extension to North Kivu, or a move
   from frontline-worker to ring vaccination of contacts, would raise `peak_decline` materially at +3/+4.
8. **Tshopo.** Cases 6 → 11 Mon–Sat with 29.4% positivity on 17 September, only 2.2% of health facilities
   scoring above 80% on IPC, the Makiso-Kisangani incinerator out of order. INSP already calls it a
   "rebound". A Tshopo cluster is the most likely source of a new-focus `reacceleration`.
9. **Haut-Uélé.** **Dungu became the 63rd affected health zone on 18 September**; the province is flat at
   26 cases Mon–Sat, contact follow-up 65.7–78.0%, and its Isiro laboratory processes only 19–45 samples
   a day. Its reported flatness is the least trustworthy series in the country.
10. **Sud Ubangi and Bas-Uélé.** Sud Ubangi reported no case on 14–19 September and three samples were
    shipped to INRB Kinshasa on 13 September with results awaited; it has acquired 300 ERVEBO doses.
    Bas-Uélé had 2 cases and still lacks a dedicated treatment centre. An eighth province or a cluster in
    either is a step change.
11. **The next WHO weekly.** Report 18 (data 13 September) cross-validates the series exactly on four
    quantities but **predates the whole of W38**. Report 19 (data 20 September) is the first independent
    check on whether the North Kivu halving and the Ituri testing contraction are real.
12. **Uganda:** whether Tchomia's accelerating drip (2 → 3 → 11 cases/week) reaches Kasenyi/Bwera/Arua;
    whether the now-quieter Beni–Kasindi corridor stays quiet; any positive among cross-border truck
    drivers; whether Aru, Ariwara or Mahagi resume; and whether the Ugandan files unfreeze past 28 July.

## 7. Key uncertainties

* **The dominant uncertainty has inverted.** Last round it was "which of two opposed provincial epidemics
  wins". This round it is "**how much of an 18% national fall is transmission and how much is a
  laboratory**". North Kivu's contribution is corroborated by positivity halving on more tests and I treat
  it as largely real; Ituri's contribution is not a fall at all but a flat count on 39% less testing at 61%
  higher positivity. I have priced the national decline as roughly half real, which is why
  `continued_trend` is only 0.45 at +1 and why `reacceleration` stays above 0.20 throughout.
* **A 7.6-day halving time in North Kivu is not credible as pure transmission.** Ebola generation times of
  ~14 days cannot produce that in one week from an Rt that WHO measured at 1.30–1.97 a fortnight earlier.
  Part of it must be a change in what is being counted — most plausibly a shift of testing toward the
  120-odd samples/day the province managed on 18–19 September, or a reclassification of who is swabbed.
  The direction is real; the magnitude is almost certainly overstated.
* **Right-truncation with a history of upward revision.** 19 September's 58 is the newest figure and exists
  only in the narrative record; 17 and 18 September come from PDF fallback parses, one of which again
  produced a nonsense recovered value. Revision would push W38 higher and make the fall look smaller.
* **W38 is a six-day week.** Its 470 rests on a Sunday projection with factor 0.8382 derived from five
  Sundays ranging 0.710–0.980. The direction (ratio 0.80–0.86 against W37) is robust across that whole
  range and is corroborated by the observation-only rolling windows (596 → 472, ratio 0.792), but the
  magnitude is not. Naive 7/6 scaling gives 483 rather than 470.
* **WHO report 18 describes the previous regime, not the current one.** Its 21-day window ends 13 September
  and says Ituri −25% and North Kivu +76% — the reverse of the anchor week. I have used it as an exact
  arithmetic cross-check on the series and as evidence on Ituri's medium-run trajectory, but not as
  corroboration of the W38 fall, which no independent source yet confirms.
* **The anchor trajectory has been redefined again** (growth → plateau → decline → plateau-with-tilt →
  plateau-with-handover → **first week of decline**). Each redefinition has been forced by the data, but it
  means this round's `continued_trend` is not the same object as last round's, and the
  `continued_trend`/`peak_decline` boundary is necessarily fine when the current regime is itself a
  decline. I have resolved it by requiring `peak_decline` to mean a *consolidated, multi-week, positivity-
  corroborated* fall decisively below the simple continuation path.
* **Calibration note.** Last round's central call — that the national plateau was a knife-edge that would
  break — was right about the instability and wrong about the direction: I put `reacceleration` above
  `peak_decline` at every horizon and the curve fell instead. The specific error was over-extrapolating a
  two-week provincial exponential (North Kivu at +40%/week, doubling 10.7 days) that reversed within seven
  days. I have accordingly cut the weight I place on single-province short-run exponentials and leaned more
  heavily on positivity-against-volume, which was the indicator that would have flagged the North Kivu turn
  first. The same discipline is what makes me refuse to read Ituri's flat count as good news.
* **Generation-time convention.** Tg = 14 d is a convention; with Tg = 12 d the 2-week national case Rt
  proxy is exp(−0.015756×12) = 0.83 and with Tg = 16 d it is 0.78; North Kivu's weekly proxy ranges 0.33
  (Tg=12) to 0.23 (Tg=16) and Ituri's 1.03 to 1.04. The qualitative read — national Rt clearly below 1 on
  reported counts, North Kivu far below 1, Ituri at 1 — is robust across that range.
* **Uganda's inclusion is a judgement call** — formally closed, `status: "ended"` in both the repo record
  and WHO report 17, past 42 days, files frozen for a ninth round with no new information at all. Its
  hazard is estimated from two events with a thirteen-week zero streak, so the anchor may be stale rather
  than genuinely zero-incidence; these remain the least well-constrained figures in the forecast.
* **Insecurity and resistance remain two-sided**: threats against providers on one point-of-entry axis,
  isolation facilities lacking at three South Kivu crossings, community resistance recorded at Katwa
  (Vihole health area) and at Fataki and Mandima where 10 bodies went unswabbed on 15 September. It
  sustains transmission while suppressing reported counts, so a deterioration could move the reported curve
  either way.

## 8. Self-check

* `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. OK
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact):
  DRC cases 0.19+0.15+0.21=0.55, 0.19+0.18+0.24=0.61, 0.17+0.25+0.23=0.65, 0.15+0.31+0.21=0.67;
  DRC deaths 0.18+0.11+0.20=0.49, 0.18+0.16+0.22=0.56, 0.16+0.24+0.21=0.61, 0.14+0.30+0.20=0.64;
  Uganda cases 0.03+0.01+0.01=0.05, 0.06+0.01+0.03=0.10, 0.08+0.02+0.06=0.16, 0.09+0.02+0.10=0.21;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.02=0.05, 0.03+0.01+0.04=0.08, 0.03+0.01+0.06=0.10. OK
* All probabilities in [0.01, 0.97]; no 0.00 and no 1.00. OK
* Death regime-change probability <= case regime-change probability at every horizon:
  DRC 0.49<0.55, 0.56<0.61, 0.61<0.65, 0.64<0.67; Uganda 0.03<0.05, 0.05<0.10, 0.08<0.16, 0.10<0.21. OK
* Each cell is an endpoint comparison versus the anchor (first-week-of-decline) trajectory; no monotonicity
  imposed across horizons (DRC `continued_trend` falls, `peak_decline` rises, `plateau` is flat then eases,
  `reacceleration` rises then eases). OK
* 40 rows per country, 80 rows total plus header; header matches
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`. OK
* Horizon dates verified as Sundays (WHO weeklies 07-05, 07-12, 07-19, 07-26, 08-02, 08-09, 08-16, 08-23,
  08-30, **09-06** and **09-13** are eleven consecutive Sundays), so 09-20, 09-27, 10-04, 10-11 and 10-18
  are Sundays. **The Sunday 2026-09-20 precedes forecast_date 2026-09-22 (a Tuesday) and is correctly
  excluded as a horizon**, so the horizons are 09-27, 10-04, 10-11 and 10-18. OK
* `days_from_anchor`: DRC 8/15/22/29 from 2026-09-19; Uganda 61/68/75/82 from 2026-07-28
  (2026-07-28 → 2026-09-27 = 3 + 31 + 27 = 61). OK
* Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/*.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/context-summaries/screened_reports.json`, `data/npi-summaries/npi_summary.json`,
  `data/pharma-summaries/pharma_summary.json`, or (where explicitly labelled) the prior in-repo companion
  `reasoning/2026-09-15_turning-point-forecast.md`. OK
