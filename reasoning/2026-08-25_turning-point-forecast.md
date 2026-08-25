# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak (DRC; Uganda post-closure)

**forecast_date:** 2026-08-25 (from run context; no clock available)
**Output CSV:** `forecasts/turning_points/2026-08-25.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** `reasoning/2026-08-18_turning-point-forecast.md` — used as a prior and explicitly revised, not copied.
**Round:** fifth (previous rounds 2026-07-28, 2026-08-04, 2026-08-11, 2026-08-18).

This forecast estimates the **probability that the shape of the reported curve changes** at four
point-in-time weekly snapshots. It is a regime classification, not a count forecast, and says nothing
about the level of cases/deaths, spillover risk or under-ascertainment.

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC cumulative confirmed cases/deaths/recoveries, daily, 2026-05-14 → last row labelled **2026-08-22**; isolation and suspected-case columns |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data GitHub series, latest 2026-08-20; INSP fallback for 2026-08-22 = SitRep N°0100) and the per-day fallback register for 2026-08-05/06/12/13/14/16/18/21/22 — the register that lets me diagnose the column shifts |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register (no entries after 2026-07-28; no effect this round) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (unchanged for a fifth round) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda cross-section at **2026-07-21 and 2026-07-28** — the rows are **no longer identical**: `total_persons_tested` rose 2,482 → **3,525** |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 715-723, narrative through INSP SitRep N°0100 for 22 Aug and WHO weekly 14), Uganda country record (3234-3242), France (11436-11441), **Germany (13638-13645, new)**, Tchomia (10143-10151), Ariwara (12699), Mahagi (13033), Aru (7369); report_history showing the newest INSP deck (data 2026-08-22, screened 08-23), AfroWHO weekly (2026-08-16) and Africa CDC brief No. 91 (2026-08-16) |
| `data/context-summaries/context_summary.json` | Laboratory/positivity record (line 6925, data to **20 Aug**), alert-management record (6321, to **22 Aug**), contact-follow-up record (4631, to **22 Aug**), treatment-capacity record (1400, to **20 Aug**), risk-assessment record (17462, WHO 16 Aug + INSP 19–20 Aug) |
| `data/npi-summaries/npi_summary.json` | Decontamination record (6405, to **22 Aug**), Ituri IPC-ring record (10182, to **22 Aug**), IPC-supply record (4843, to **22 Aug**), point-of-entry screening record (5451, to **22 Aug**) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial record (3886, WHO 16 Aug: five study sites), EBO-PEP record (4093, WHO 16 Aug) |
| `data/context-summaries/screened_reports.json` | Report calendar |

**Authority rule applied.** INSP (national MoH institute) daily situation reports and WHO AFRO weekly
external situation reports are authoritative; Africa CDC executive briefs are corroboration only. All
weekly incidence below is built from the **single INSP national cumulative reporting-day series**; no
WHO-weekly figure is ever mixed with a daily figure inside one ratio. This round the two sources
**cross-validate exactly** (§2.2), which is the strongest reconciliation achieved in any round so far.

**Reporting calendar.** WHO AFRO weeklies in this outbreak are dated 2026-07-05, 07-12, 07-19, 07-26,
08-02 and (report 14) **data as of 2026-08-16** — all Sundays; week-endings are Sundays, as the
instruction states. 2026-08-23 is a Sunday but falls **before** forecast_date 2026-08-25 (a Tuesday), so
the four weekly week-endings on/after forecast_date are **2026-08-30, 2026-09-06, 2026-09-13,
2026-09-20**. ISO weeks used below: W29 = 13–19 Jul, W30 = 20–26 Jul, W31 = 27 Jul–2 Aug,
W32 = 3–9 Aug, W33 = 10–16 Aug, W34 = 17–23 Aug.

---

## 2. CSV repair: how the shifted/swapped rows were handled

The run brief flags 2026-08-06, 08-12..08-14, 08-18, 08-21 and 08-22 as suspect. All were repaired
against the **monotone cumulative series** and against the INSP narrative reproduced in
`spread_summary.json` (which quotes each SitRep by number). Nothing below uses a raw suspect cell.

| CSV row | CSV cells (cases / deaths / recovered) | Diagnosis | Value used |
|---|---|---|---|
| 2026-08-05 | all blank, only `under_investigation` = 14,673 | SitRep N°083 grid partially parsed; metadata lists every other column as missing | row skipped; 5 Aug cumulative 4,053/1,850 taken from narrative |
| 2026-08-06 | **5 / 53 / 3** | Not cumulative at all (4,053 on 5 Aug, 4,209 on 7 Aug). Metadata confirms these were the only "grid indicators found" for SitRep N°084; they are day-level fragments | row discarded; 6 Aug cumulative **4,120 / 1,887** from narrative (SitRep N°084) |
| 2026-08-08 (label) | 4,209 / 1,916 / 828 | This is the **7 August** reporting day (SitRep N°085, narrative and Africa CDC brief 82 both give 4,209/1,916/828 for 7 Aug). The true 8 August day (SitRep N°086) is **absent** from the CSV | label corrected to 7 Aug; 8 Aug **4,294 / 1,960 / 849** restored from narrative |
| 2026-08-12/13/14 | 4,665 / **634** / 2,184 ; 4,727 / **749** / 2,214 ; 4,843 / **777** / 2,272 | Deaths and recoveries **swapped**, and the value landing in the deaths column (634/749/777) is neither series. Narrative: N°090 = 4,665/**2,184**, N°091 = 4,727/**2,214**, N°092 = 4,843/**2,272**. Decisive check: recoveries were 918 on 11 Aug and 1,040 on 15 Aug, so 634/749/777 cannot be recoveries, while 2,184→2,214→2,272→2,325 is a clean monotone death series | deaths = 2,184 / 2,214 / 2,272; recoveries for these three days treated as missing |
| 2026-08-16 | 5,021 / blank / 1,061 | Deaths missing (metadata: only cases + recovered found in SitRep N°094) | deaths **2,378** from narrative and WHO weekly 14 |
| 2026-08-18 | 5,208 / blank / **2,476** | 2,476 is in the recovered column but sits exactly between deaths 2,420 (17 Aug) and 2,516 (19 Aug), whereas recoveries were 1,091 on 17 Aug. So 2,476 = **deaths**. Narrative N°096 confirms 5,208 / 2,476 | cases 5,208, deaths 2,476, recoveries missing |
| 2026-08-21 | **2,606** / blank / **5,458** | Columns transposed. 5,458 continues the case series (5,375 on 20 Aug, +83 = the 83 new cases N°099 reports); 2,606 continues the death series (2,557 → 2,606 = +49, the 49 deaths N°099 reports) | cases **5,458**, deaths **2,606** |
| 2026-08-22 | **2,642** / blank / 1,200 | 2,642 is in the cases column but continues the **death** series (2,606 + 36 = the 36 deaths N°0100 reports). Recoveries 1,200 is genuine. **The 22 August case total is simply absent from the CSV.** Narrative for SitRep N°0100: "the national cumulative total reaches **5,514** confirmed cases and **2,642** confirmed deaths (case fatality 47.9%)" | cases **5,514**, deaths **2,642**, recoveries 1,200 |

**Why this matters for the regime read.** Taken literally, the CSV's case column would show 5,375
(20 Aug) → 2,606 (21 Aug) → 2,642 (22 Aug), i.e. a catastrophic fake collapse, and its death column
would be blank for four of the last seven days. The repaired series is monotone in both metrics on every
single reporting day, and it is the series used throughout §3.

### 2.1 Repaired reporting-day series (cumulative cases / cumulative deaths)

19 Jul 2,423/967 · 20 Jul 2,473/999 · 21 Jul 2,536/1,033 · **22 Jul 2,905/1,269** · 23 Jul 2,973/1,309 ·
24 Jul 3,075/1,354 · 25 Jul 3,200/1,405 · 26 Jul 3,262/1,437 · 27 Jul 3,360/1,487 · (28–29 Jul no
report) · 30 Jul 3,605/1,587 · 31 Jul 3,674/1,621 · 1 Aug 3,748/1,657 · 2 Aug 3,802/1,707 ·
3 Aug 3,874/1,751 · 4 Aug 3,973/1,801 · 5 Aug 4,053/1,850 · 6 Aug 4,120/1,887 · 7 Aug 4,209/1,916 ·
8 Aug 4,294/1,960 · 9 Aug 4,381/2,011 · 10 Aug 4,449/2,061 · 11 Aug 4,566/2,128 · 12 Aug 4,665/2,184 ·
13 Aug 4,727/2,214 · 14 Aug 4,843/2,272 · 15 Aug 4,945/2,325 · 16 Aug 5,021/2,378 ·
17 Aug 5,105/2,420 · 18 Aug 5,208/2,476 · 19 Aug 5,290/2,516 · 20 Aug 5,375/2,557 ·
21 Aug 5,458/2,606 · **22 Aug 5,514/2,642**.

Published daily new confirmations, 16–22 Aug: **76, 84, 103, 81, 85, 83, 55**. Published daily confirmed
deaths, 16–22 Aug: **53, 42, 56, 40, 41, 49, 36**. Cumulative increments match the published daily
figures exactly except for two documented single-case reconciliations (Tshopo +1 on 19 Aug; Haut-Uélé
+1 on 22 Aug), both explicitly excluded by INSP from the day's "new" count.

### 2.2 WHO/INSP cross-validation (new this round, and it is exact)

WHO weekly external situation report 14 (data as of 16 Aug) states 1,759 confirmed cases and 941
confirmed deaths in the 21 days 27 Jul–16 Aug. From my repaired series:
5,021 − 3,262 = **1,759** ✓ and 2,378 − 1,437 = **941** ✓. WHO report 12 stated 540 cases / 270 deaths
for the week to 2 Aug; my W31 = 3,802 − 3,262 = **540** and 1,707 − 1,437 = **270** ✓. The INSP daily
series and the WHO weekly series are therefore the *same* series, which removes the authority conflict
that constrained earlier rounds.

Two WHO internal inconsistencies are noted and not used: (i) report 14's "564 confirmed cases and 314
confirmed deaths in the last 7 days" equals exactly 4,945 − 4,381 and 2,325 − 2,011, i.e. the **six-day
10–15 August window**, not the seven days to 16 August (which are 640 and 367); (ii) its "+7.4% cases,
+2.7% deaths versus the preceding 21 days" implies a preceding period of 1,638/916, whereas the raw
6–26 July cumulative difference is 1,554/857 (+13.2%/+9.8%) — the gap is the 22 July reconciliation
batch, which WHO removes and I remove too in the weekly table below.

### 2.3 Harmonisation adjustment (carried forward unchanged)

On 22 July cumulative cases jumped 2,536 → 2,905 (+369) and deaths 1,033 → 1,269 (+236) while INSP
notified only 97 cases and 62 deaths. Backfill = 369 − 97 = **272 cases**, 236 − 62 = **174 deaths**,
exactly WHO weekly 11's figures ("272 cases and 174 deaths … identified through retrospective data
reconciliation"). W30 is therefore computed on 3,262 − 272 = 2,990 and 1,437 − 174 = 1,263. **No
comparable batch is reported in W31, W32, W33 or W34** — the only reconciliations in the 17–22 August
decks are Tshopo +1 (19 Aug) and Haut-Uélé +1 (22 Aug). The W33→W34 comparison that carries this
round's weight is therefore clean of backfill.

---

## 3. Countries included / excluded

**Included:**

* **DRC** — `status: active`, last confirmed case **2026-08-22**, six affected provinces (Haut-Uélé,
  Ituri, North Kivu, South Kivu, Tshopo, Bas Uélé) and **57 of 151 health zones (37.7%)**, 246 of 3,104
  health areas (7.9%). Two new health zones inside the last five days of the anchor week: **Viadana
  (Bas Uélé, 18 Aug)** and **Mutwanga (North Kivu, 21 Aug)**. Ituri concentrates 83.6% of cumulative
  confirmed cases and 63.6% of the 22 August confirmations. The primary object of this forecast.
* **Uganda** — **formally closed** (MoH declaration 2026-07-28; WHO weekly 12 records Kampala's date of
  last case as 21 June 2026 with the full 42 days elapsed; `spread_summary.json` gives
  `status: "ended"`). A strict reading of the inclusion rule ("not formally closed") would exclude it.
  I retain it, flagging the tension, because (i) the launching brief asks for DRC "and cross-border
  Uganda"; (ii) the instruction's own parenthetical names DRC and Uganda; (iii) WHO (16 Aug) still
  assesses the risk of cross-border spread as elevated and reports screening reinforced "in the
  Democratic Republic of the Congo **and Uganda**"; and (iv) four previous rounds carried Uganda rows
  and comparability is requested. Its regime question is well posed as
  **P(renewed sustained transmission)** and its probabilities are set accordingly low.

**Excluded (and why):**

* **France** — single imported case (physician, confirmed 2026-06-24), `status: "ended"`, no secondary
  transmission.
* **Germany** — a **new country record this round** (`spread_summary.json` line 13638), created from WHO
  weekly report data as of 12 July: a single US humanitarian worker infected in Bunia and medevaced to
  the Frankfurt University Hospital high-level isolation unit. The record is flagged `active` only
  because no onset/confirmation/evacuation date is given and the case fell in the week before the
  report; WHO's own country summary table lists only DRC, Uganda and France. This is precisely a
  **single imported case with no local transmission**, there is no numerical series for it, and it is
  excluded under the inclusion rule. Noted explicitly because it is new since last round.
* **South Sudan, Kenya** — preparedness/at-risk only, no confirmed case.
* **Bas Uélé, Tshopo** are DRC provinces, not countries, and add no forecast row.

---

## 4. DRC — anchor and growth arithmetic

**Anchor:** 2026-08-22 — **5,514 cumulative confirmed cases, 2,642 cumulative confirmed deaths**
(crude case fatality 2,642/5,514 = **47.91%**), 1,200 recoveries.

### 4.1 Weekly (Mon–Sun) confirmed cases

| ISO week | Dates | Cases | WoW ratio |
|---|---|---|---|
| W29 | 13–19 Jul | 2,423 − 1,963 = **460** | 1.357 |
| W30 | 20–26 Jul | 2,990 − 2,423 = **567** (adj.) | 1.233 |
| W31 | 27 Jul–2 Aug | 3,802 − 3,262 = **540** | 0.952 |
| W32 | 3–9 Aug | 4,381 − 3,802 = **579** | 1.072 |
| W33 | 10–16 Aug | 5,021 − 4,381 = **640** | **1.105** |
| **W34** | **17–23 Aug (6 of 7 d obs.)** | **5,514 − 5,021 = 493 → ~580** | **~0.91** |

**Two independent projections of W34, and they bracket the answer.**

* *Mon–Sat matched.* W34 Mon–Sat = **493**. W33's Mon–Sat share of its full week was 564/640 =
  **88.125%**, so W34 projects to 493/0.88125 = **559**; ratio 559/640 = **0.874**.
* *Mon–Fri matched (excludes the suspect Saturday).* W34 Mon–Fri (17–21 Aug) = 84+103+81+85+83 =
  **436**; W33 Mon–Fri (10–14 Aug) = 68+118+100+62+116 = **464**; matched ratio 436/464 = **0.940**.
  W33's Mon–Fri share was 464/640 = **72.5%**, so W34 projects to 436/0.725 = **601**; ratio **0.939**.
* Central estimate **W34 ≈ 580 (range 559–601), ratio 0.91 (range 0.87–0.94).**

The gap between the two projections is entirely the 22 August figure of **55** cases — the lowest daily
count since 20 July — and §4.4 shows that 22 August is a demonstrably incomplete reporting day. The
central estimate deliberately sits between "take 22 August at face value" and "discard it".

**Rolling non-overlapping 7-day windows (independent of ISO alignment):**
Aug 2–8 = 4,294 − 3,748 = **546** · Aug 9–15 = 4,945 − 4,294 = **651** · Aug 16–22 = 5,514 − 4,945 =
**569**. Last ratio 569/651 = **0.874**.

**Growth arithmetic, cases**
* Last week, ISO (640 → 580): r = ln(0.90625)/7 = −0.09838/7 = **−0.01405/day**; halving
  0.6931/0.01405 = **49.3 d**; **Rt proxy (Tg = 14 d) = exp(−0.1968) = 0.82**.
* Last week, rolling (651 → 569): r = ln(0.87404)/7 = −0.13464/7 = **−0.01923/day**; halving **36.0 d**;
  **Rt proxy = exp(−0.2693) = 0.76**.
* Last 2 weeks (W32 579 → W34 580): r = ln(1.00173)/14 = **+0.00012/day**; **Rt proxy = 1.00**.
* Last 3 weeks (W31 540 → W34 580): r = ln(1.0741)/21 = 0.07149/21 = **+0.00340/day**;
  **Rt proxy = exp(0.0477) = 1.05**.
* Last 4 weeks (W30 567 → W34 580): r = ln(1.0229)/28 = 0.02264/28 = **+0.00081/day**;
  **Rt proxy = exp(0.0113) = 1.01**.
* Daily mean: W33 640/7 = **91.4/day**; W34 493/6 = **82.2/day** (−10.1%); Mon–Fri matched 92.8 →
  **87.2/day** (−6.0%).

**Read: the growth regime that dominated every previous round has ended, and the curve is now a
five-week high plateau with a fresh soft downturn.** Weekly incidence went 567 → 540 → 579 → 640 → ~580.
The 1-week Rt proxy is **0.76–0.82** (below 1 for the first time in this forecast series), but the
2-week proxy is **1.00**, the 3-week **1.05** and the 4-week **1.01** — i.e. over any window longer than
a week the epidemic is **flat**, not declining. Last round's modal call (`continued_trend` 0.52 on a
growth path) verified in direction for W33 (projected ~664, actual 640, −3.6%) but the growth then
stopped: **W34 is the first week-over-week fall of the outbreak that is not attributable to a preceding
backfill batch.**

### 4.2 Provincial decomposition — the plateau is a *mixture*, and this is the central fact

Provincial daily confirmations from the INSP narrative: 16 Aug Ituri 63, NK 11, HU 1, Tshopo 1 ·
17 Aug Ituri 52, NK 26, HU 6 · 18 Aug Ituri 82, NK 12, HU 8, Bas-Uélé 1 · 19 Aug Ituri 56, NK 18, HU 7 ·
20 Aug Ituri 63, NK 17, HU 5 · 21 Aug Ituri 62, NK 18, HU 3 · 22 Aug Ituri 35, NK 16, HU 4.

| Province | W33 Mon–Sat (10–15 Aug) | W34 Mon–Sat (17–22 Aug) | matched ratio |
|---|---|---|---|
| Ituri | 433 | **350** | **0.808 (−19.2%)** |
| North Kivu | 101 | **107** | **1.059 (+5.9%)** |
| Haut-Uélé | 27 | **33** | **1.222 (+22.2%)** |
| Tshopo | 3 | 0 | — |
| Bas Uélé | 1 | 1 | — |
| **Total** | **565** | **491** | **0.869** |

Internal consistency check: W33 full week Ituri 496 + NK 112 + HU 28 + Tshopo 4 + Bas-Uélé 1 = **641**
against the cumulative difference of 640 (the +1 Makiso footnote); W34 Ituri 350 + NK 107 + HU 33 +
Bas-Uélé 1 = **491** against 493 (the two single-case reconciliations). Both reconcile.

Excluding the suspect Saturday, Ituri Mon–Fri = 315 (63.0/day) against W33's 344 (68.8/day), ratio
**0.916 (−8.4%)**.

**WHO's independent 21-day analysis (16 Aug) says exactly the same thing at a different resolution:**
nationally cases +7.4% and deaths +2.7% versus the preceding 21 days, but **Ituri declined (cases
−4.8%, deaths −12.6%)** while **North Kivu rose +72.4% cases / +82.1% deaths** and **Haut-Uélé
+156.4% cases / +100.0% deaths**; at health-zone level Mongbwalu −61.5% and Nizi −34.8% against Bunia
+24.9%, Rwampara +31.5%, Katwa +71.6%, Wamba +281.8%, Fataki +246.7%, Beni +226.7%, Isiro +150.0%.
WHO calls this "a redistribution of transmission alongside continued geographic expansion" and
concludes the outbreak "has not yet entered a clear declining phase".

**This is the analytical crux of the round.** The flat national curve is not a single epidemic levelling
off; it is a **declining 84%-weight epicentre (Ituri) plus two fast-growing peripheral epidemics
(North Kivu, Haut-Uélé) plus a new one (Bas Uélé)**. Such a mixture can break either way: if Ituri
keeps falling and the periphery saturates on a small base, the national curve turns down; if the
periphery keeps compounding at +70% to +156%/21 days, it overtakes Ituri's decline. That is why
`peak_decline` and `reacceleration` both carry real mass and why `continued_trend` decays with horizon.

### 4.3 Weekly confirmed deaths

Cumulative confirmed deaths at week-ends: 12 Jul 719; 19 Jul 967; 26 Jul 1,437 raw → **1,263** adjusted
(−174); 2 Aug 1,707; 9 Aug 2,011; 16 Aug 2,378; 22 Aug (Sat) 2,642.

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W29 | 967 − 719 = **248** | 1.253 |
| W30 | 1,263 − 967 = **296** (adj.) | 1.194 |
| W31 | 1,707 − 1,437 = **270** | 0.912 |
| W32 | 2,011 − 1,707 = **304** | 1.126 |
| W33 | 2,378 − 2,011 = **367** | **1.207** |
| **W34** | **2,642 − 2,378 = 264 (6 d) → ~315** | **~0.86** |

* *Mon–Sat matched:* W34 = 264; W33 Mon–Sat share = 314/367 = 85.56% → W34 ≈ 264/0.8556 = **309**;
  ratio 0.841.
* *Mon–Fri matched:* W34 (17–21) = 42+56+40+41+49 = **228**; W33 (10–14) = 50+67+56+30+58 = **261**;
  ratio 0.874; W33 Mon–Fri share 261/367 = 71.1% → W34 ≈ 228/0.711 = **321**; ratio 0.874.
* Central **W34 deaths ≈ 315 (range 309–321), ratio 0.86 (range 0.84–0.87).**

**Rolling non-overlapping 7-day death windows:** Aug 2–8 = 1,960 − 1,657 = **303**; Aug 9–15 =
2,325 − 1,960 = **365**; Aug 16–22 = 2,642 − 2,325 = **317**. Last ratio 317/365 = **0.869**.

**Growth arithmetic, deaths**
* Last week, ISO (367 → 315): r = ln(0.8583)/7 = −0.15279/7 = **−0.02183/day**; halving **31.8 d**;
  **Rt proxy = exp(−0.3056) = 0.74**.
* Last week, rolling (365 → 317): r = ln(0.8685)/7 = −0.14098/7 = **−0.02014/day**;
  **Rt proxy = exp(−0.2820) = 0.75**.
* Last 2 weeks (304 → 315): r = ln(1.0362)/14 = **+0.00254/day**; **Rt proxy = 1.04**.
* Last 3 weeks (270 → 315): r = ln(1.1667)/21 = 0.15415/21 = **+0.00734/day**; **Rt proxy = 1.11**.
* Last 4 weeks (296 → 315): r = ln(1.0642)/28 = 0.06220/28 = **+0.00222/day**; **Rt proxy = 1.03**.
* Daily mean: W33 367/7 = **52.4/day**; W34 264/6 = **44.0/day** (−16.0%); Mon–Fri 52.2 → **45.6/day**
  (−12.6%).
* Crude CFR among confirmed cases: 47.02% (15 Aug) → 47.4% (16, 17 Aug) → 47.5% (18) → 47.6% (19, 20) →
  47.7% (21) → **47.91% (22 Aug)**. **+0.89 points in seven days**, against +1.5 points in the
  preceding eight — the CFR is still rising but the rise is decelerating.
* Weekly deaths as a share of weekly cases: W33 367/640 = 57.3%; W34 315/580 = 54.3%.

**Read: deaths turned down harder than cases in the last week (−14% vs −9%; 1-week Rt proxy 0.74–0.75
vs 0.76–0.82) but are also flat-to-slightly-up over 2–4 weeks (1.04 / 1.11 / 1.03).** Last round deaths
were the metric with the *cleanest growth* signal (Rt 1.45–1.54); that has reversed. Two cautions temper
the death read: the CFR is still climbing, and **58.7% of W34's confirmed deaths (155 of 264) were
community deaths confirmed by post-mortem swab**, against 57.9% in W33 — no improvement at all in
late detection, which is the standard precursor of a genuine mortality turn.

### 4.4 Is the W34 downturn real, or a reporting artifact? (the central question this round)

**Evidence that part of it is artifact — and 22 August specifically is not trustworthy:**

1. **22 August is a demonstrably incomplete reporting day.** INSP itself flags "an insufficient
   completeness in Ituri, where **eight health zones did not transmit their contact-follow-up data** and
   the province's contacts to follow fell from **13,629 to 6,940**", taking the national denominator
   from 23,492 to 17,127. Alert volume collapsed to **1,164** from 1,656 (21 Aug), 1,588 (20 Aug),
   1,904 (19 Aug) and 1,840 (18 Aug) — a 30–39% fall. Ituri reported only **35** cases (63.6% of the
   national total, against 74–83% on the other W34 days). Report completeness was also low in
   Haut-Uélé (5 of 11 point-of-entry sites), South Kivu (5 of 9) and Tshopo (17 of 22).
2. **No laboratory denominators exist in-repo for 21 or 22 August**, i.e. for the two lowest-count days.
   The whole positivity argument below stops on 20 August.
3. **Right-truncation with a documented history of upward revision:** the +1 Makiso-Kisangani case added
   retroactively (15 Aug), Tshopo +1 (19 Aug), Haut-Uélé +1 (22 Aug). Late days get revised up.
4. **The IPC "expected rings" denominator in Ituri fell from 171 (15 Aug) to 52–80 (20–22 Aug)** partly
   because a large carry-over backlog was cleared, not only because cases fell — so it is not
   independent evidence of a turn.
5. **Precedent: a one-week dip has already reverted once.** W31 (540) was 4.8% below W30 (567) and the
   curve then went 579 → 640. This dip is bigger (−9%) but is still one week.

**Evidence that the downturn is real — and it is now stronger than in any previous round:**

1. **Positivity fell while sample throughput rose.** National samples analysed: 400 (8 Aug), 405, 376,
   516 (11 Aug) — mean **424/day** — against ≈487 (17 Aug), 425 (18), 422 (19), 477 (20) — mean
   **453/day**, i.e. **+6.7%**. In the epicentre the contrast is sharper: Ituri analysed 287, 307, 265,
   344 samples on 17–20 August (**mean 301/day**) against 275, 247, 297, 202 on 3–6 August (**mean
   255/day**, +17.8%), while pooled Ituri positivity fell from **267/1,021 = 26.2%** to
   **253/1,203 = 21.0%** (−5.2 points). Falling positivity on a *rising* denominator is the single
   cleanest non-artifact indicator of falling incidence available in this dataset, and it is the mirror
   image of last round, when the rise came with flat positivity on a rising denominator.
2. **Alert volume did not fall over 17–21 August** (1,654, 1,840, 1,904, 1,588, 1,656; mean 1,728
   against 1,660 for 12–15 Aug) yet validated suspected cases fell to a 17–22 August mean of 335/day
   from 360/day and confirmations fell. The **yield per alert dropped**, which throughput cannot fake.
3. **The contact workload has stopped growing.** Contacts to be followed: 17,141 (8 Aug) → 24,383
   (15 Aug), i.e. +42% in a week; then 19,630 (16), 24,332 (17), 22,043 (18), 19,720 (19), 23,001 (20),
   23,492 (21) — a flat band. The exponential rise in the contact base has ended.
4. **WHO's own 21-day figures have Ituri declining** (cases −4.8%, deaths −12.6%) with the founding foci
   burning out (Mongbwalu −61.5%, Nizi −34.8%).
5. **Response performance improved at the margin.** National contact follow-up reached **85.5% on
   20 August** (Ituri 89.3%) — the 85% threshold met for the first time in weeks — against 82.2–85.3%
   through mid-August. Bed capacity rose to **1,184 active beds across 33 facilities at 63.4%
   occupancy** (WHO assessment of 12 Aug). Ituri ring coverage recovered from **21 of 171 (12.3%)** on
   15 August to 25.7–32.7% on 18–22 August.
6. **Deaths fell in step (−14%) with the CFR rise decelerating** (+0.89 points/7 d against +1.5/8 d).

**Verdict.** The W34 fall is **partly real and partly a 22-August completeness artifact**. My central
estimate of a **−9% week** (as against −13% taken literally and −6% excluding Saturday) encodes that
split. But the fall is one week deep, the 2-to-4-week Rt proxies are all ≈1.0, WHO explicitly says no
clear declining phase, and the mixture composition (§4.2) is actively hostile to a clean turn. The
honest regime read is **"high plateau with an incipient, not-yet-confirmed downturn"**.

### 4.5 Other confounders that could mimic a turn without a transmission change

1. **Geographic extent grew again during the anchor week**: Viadana (Bas Uélé) on 18 Aug and Mutwanga
   (North Kivu) on 21 Aug, taking the count to 57 of 151 health zones. A step in the reported series
   accompanies each new unit.
2. **Very high positivity in the newest foci means large hidden reservoirs**: Haut-Uélé returned 53.3%
   (8 of 15 samples, 18 Aug), 23.3% (19 Aug) and 31.2% (16 samples, 20 Aug); Bas-Uélé 50.0% (1 of 2,
   18 Aug). Where a third to a half of samples are positive, most infections are being missed, and
   detected counts can step up sharply the moment testing reaches those zones.
3. **Control in the epicentre is still failing.** Ituri opened only **14 of 57 rings (24.6%) on
   22 August** and 47 of 75 identified households were decontaminated on 21 August (62.7%), 24 of 51 on
   22 August (47.1%), the causes being "insufficient decontamination teams (Fataki, Mangala), lack of
   mobility (Komanda, Bambu), a stock-out of inputs at Mandima" and a Rwampara family that "chased the
   team with machetes". Nothing here would produce a durable decline.
4. **Industrial action and stock-outs persist.** Five to six Haut-Uélé points of control were on strike
   for non-payment on 21–22 August; stock-outs of inputs, PPE and water were reported at **all**
   activated Haut-Uélé points; only 5 of 18 North Kivu point-of-entry providers had been paid (19 Aug);
   PPE stock-outs were reported in North Kivu's treatment and transit centres (17 Aug); and only **1 of
   11 strategic Ituri points of entry/control (9.1%) functions without interruption**.
5. **Late detection is not improving.** Community deaths were 58.7% of W34's confirmed deaths against
   57.9% in W33. Chains are still being found at the graveside.
6. **Still no vaccine.** The newest pharma entries (WHO, 16 Aug) report the PARTNERS therapeutic trial
   enrolling across five sites and EBO-PEP expanding obeldesivir post-exposure prophylaxis, but no
   vaccination campaign anywhere in the record. The single most powerful curve-bending tool is absent.
7. **The isolation census was still rising into the anchor week**: national suspected cases in isolation
   730 (15 Aug) → 782 (17) → 837 (19) → 737 (20), against 570–716 on 10–11 August.
8. **Recoveries decelerated**, not accelerated: 1,040 (15 Aug) → 1,200 (22 Aug) = 22.9/day, against
   849 → 1,040 over 8–15 August = 27.3/day. A genuine peak usually shows the opposite.
9. **Persistent internal inconsistencies** in the decks (e.g. the 21 August contact-follow-up rate given
   as 84.4% in the table and 84.7% in the key-indicator box).

### 4.6 Regime definitions applied to DRC this round (revised from previous rounds — deliberately)

The four previous rounds defined the anchor trajectory as "the established growth path, Rt proxy
≈ 1.2–1.3, i.e. +10% to +25%/week". **That is no longer the observed state** and carrying it forward
would misclassify everything. The anchor trajectory is redefined from the data as:

> **a high plateau of ~540–640 confirmed cases/week held for five weeks (W30 567 adj, W31 540, W32 579,
> W33 640, W34 ~580), with a fresh one-week soft downturn of about −9% (1-week Rt proxy 0.76–0.82) that
> the 2-, 3- and 4-week proxies (1.00, 1.05, 1.01) do not yet corroborate.**

Hence:

* `continued_trend` — the same plateau-with-soft-drift persists: weekly incidence at the horizon is
  roughly 0.88–1.05 of the immediately preceding week and still inside a ~480–660 band, with neither a
  sustained multi-week decline established nor an upward break. This bucket absorbs both a flat week and
  another single soft-down week that does not compound.
* `plateau` — a *definite* levelling that changes the read: the incipient downturn is arrested and the
  curve is confirmed flat (two consecutive weeks within about ±4%), so the "possible peak" hypothesis is
  retired without a decline. Net near-zero change versus now.
* `peak_decline` — W33 confirmed as the peak with sustained decline: incidence at the horizon ≤ ~0.85 of
  W34 and falling for two or more consecutive weeks (at +1 that means W35 ≲ 500/week).
* `reacceleration` — a marked upward break above the shelf: ≥ ~700/week (≥ +20% on the ~580 level),
  e.g. a North Kivu/Haut-Uélé/Bas-Uélé breakout, a seventh province, a large reconciliation batch, or a
  catch-up dump correcting the 22 August shortfall.

**Central mixture projection for W35, as a sanity check on the split.** Apportioning the W34 central of
580 by W34 provincial shares gives Ituri ≈ 414, North Kivu ≈ 126, Haut-Uélé ≈ 39, other ≈ 1. Applying
plausible provincial factors — Ituri ×0.92 (WHO's −4.8%/21 d, Mongbwalu/Nizi burning out, but rings at
25%), North Kivu ×1.10 (WHO's +72.4%/21 d ≈ ×1.20/week decayed for base effects), Haut-Uélé ×1.20,
other ×2 — gives 381 + 139 + 47 + 2 = **569**, ratio **0.98**: a plateau. A control-gain variant
(Ituri ×0.85, NK ×1.00, HU ×1.05) gives 352 + 126 + 41 + 2 = **521**, ratio **0.90**: continued soft
drift, on the edge of decline. A periphery-breakout variant (Ituri ×0.95, NK ×1.30, HU ×1.50, plus a
22-August catch-up of ~30) gives 393 + 164 + 59 + 32 = **648**, ratio **1.12**: not yet
`reacceleration` by my ≥700 threshold but heading there. The three plausible mixtures span 0.90–1.12,
which is why `continued_trend` stays modal at +1 while `peak_decline` needs a further Ituri leg down.

### 4.7 DRC probabilities and their justification

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-30 | 8 | 0.48 | 0.18 | 0.19 | 0.15 | 0.52 |
| +2 | 2026-09-06 | 15 | 0.40 | 0.20 | 0.24 | 0.16 | 0.60 |
| +3 | 2026-09-13 | 22 | 0.35 | 0.20 | 0.30 | 0.15 | 0.65 |
| +4 | 2026-09-20 | 29 | 0.32 | 0.20 | 0.34 | 0.14 | 0.68 |

* **The round's headline revision is the reallocation of change-mass from `plateau` to `peak_decline`.**
  Last round `peak_decline` ran 0.06 → 0.20 and `plateau` 0.22 → 0.26; now `peak_decline` runs
  **0.19 → 0.34** and `plateau` sits flat at 0.18–0.20. The driver is data, not taste: W34 is the first
  clean week-over-week fall of the outbreak in both metrics; Ituri (84% of the epidemic) is declining on
  WHO's own 21-day accounting; and Ituri positivity fell 5.2 points on 17.8% more samples, which is the
  first time the epicentre's *rate* of positives per test has fallen materially while testing expanded.
* **`any_substantial_change` is revised UP at every horizon** (0.48 → 0.52 at +1; 0.62 → 0.68 at +4),
  because the curve has visibly started to move and the plateau's mixture composition is unstable.
* **`continued_trend` remains modal at +1 (0.48)** and decays to 0.32. Eight days is short, the 2-to-4
  week Rt proxies are all ≈1.0, WHO says no clear declining phase, the community-death share is
  unchanged at ~58%, ring coverage is 25%, and this curve has held a 540–640 shelf for five consecutive
  weeks — the base rate for "the shelf holds one more week" is high. It decays because a shelf produced
  by a declining epicentre plus a compounding periphery cannot persist for a month.
* **`plateau` is held flat at 0.18–0.20** and is *not* the leading change regime this round. It is the
  natural home of the 22-August-correction scenario (the dip proves partly artefactual and the curve
  flattens back at ~580–600) and of the central mixture projection (ratio 0.98). It does not rise with
  horizon because a levelling read only survives if neither side of the mixture wins, which becomes
  less likely as time passes.
* **`peak_decline` climbs 0.19 → 0.34.** At +1 it requires only a *second* consecutive materially lower
  week (W35 ≲ 500), which W34 has already half-delivered — hence a non-trivial 0.19 even at eight days,
  far above last round's 0.06. By +4 the supporting mechanisms are: Ituri's decline (Mongbwalu −61.5%,
  Nizi −34.8%), falling epicentre positivity on rising throughput, 1,184 beds at 63.4% occupancy,
  contact follow-up reaching 85.5%, a contact base that has stopped growing, and the natural history of
  a 14-week-old epidemic with this much accumulated response capacity. It stays a minority at 0.34
  because the periphery is growing at +72% to +156%/21 days and because no Ebola epidemic curve in this
  outbreak has yet fallen for two consecutive weeks.
* **`reacceleration` is held at 0.14–0.16**, essentially unchanged from last round despite the downturn,
  because the upward drivers are concrete, near-term and located precisely where surveillance is
  weakest: Haut-Uélé at 23–53% positivity with **no standard treatment centre in any of its six
  affected health zones**, all its points of entry stocked out and five to six on strike, contact
  follow-up 56.6–77.9%; North Kivu +72.4%/21 days with a 13th health zone (Mutwanga) added on
  21 August, rising positivity (13.5–15.0% on 17–20 Aug against 7.0–14.4% in early August), PPE
  stock-outs in its treatment centres and suspected-case beds at 100% occupancy; Bas Uélé with a
  second health zone (Viadana, 18 Aug) and contact follow-up of 18.6–59.5%; Ituri rings at 24.6%; and
  a live reconciliation pipeline plus an all-but-certain catch-up of the 22 August shortfall. It eases
  slightly at +4 as the response scales.
* Non-monotonicity is intentional and permitted: `continued_trend` falls monotonically,
  `peak_decline` rises, `plateau` is flat and `reacceleration` rises then falls.

**Deaths** — same direction, damped and lagged; every death regime-change probability is strictly below
the case one at the same horizon.

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-30 | 8 | 0.56 | 0.16 | 0.16 | 0.12 | 0.44 |
| +2 | 2026-09-06 | 15 | 0.47 | 0.18 | 0.21 | 0.14 | 0.53 |
| +3 | 2026-09-13 | 22 | 0.41 | 0.19 | 0.26 | 0.14 | 0.59 |
| +4 | 2026-09-20 | 29 | 0.37 | 0.19 | 0.31 | 0.13 | 0.63 |

* **`any_substantial_change` is revised up (0.38 → 0.44 at +1; 0.55 → 0.63 at +4)** but by less than for
  cases, and it stays below cases at every horizon, as the case-to-death lag requires.
* **`continued_trend` is more strongly modal than for cases at +1 (0.56)** because two death-specific
  facts argue against a confirmed mortality turn within eight days: the **CFR is still rising**
  (47.02% → 47.91% in seven days) and the **community-death share is unchanged at 58.7%** (155 of 264
  in W34 against 57.9% in W33). A confirmed-death series in which most deaths are still post-mortem
  community swabs cannot turn cleanly while late detection is unchanged.
* **`peak_decline` climbs 0.16 → 0.31**, placed one horizon behind cases by the 1–3-week lag: deaths
  already fell 14% in W34 (Rt proxy 0.74–0.75), so if the case decline is confirmed at +1/+2 the death
  decline is confirmed at +2/+4. Support: North Kivu's provincial case fatality easing from its 71.4%
  peak, 1,184 beds at 63.4% occupancy, two new treatment centres (Kasenyi, Mongbwalu) and the
  decelerating CFR climb.
* **`plateau` (0.16 → 0.19)** carries the scenario in which the case curve flattens back and deaths
  level off at ~310–330/week.
* **`reacceleration` (0.12–0.14)** rests on the demonstrably step-prone death series (recurrent
  provincial harmonisations in both directions), on Haut-Uélé's and Bas-Uélé's very high positivity with
  no treatment centre at all (deaths there will be found post-mortem), and on the fact that a majority
  of confirmed deaths are post-mortem community swabs, so improving swab coverage alone can step the
  series up. It is below the case value at every horizon.
* Death `any_change` < case `any_change` at every horizon: 0.44<0.52, 0.53<0.60, 0.59<0.65, 0.63<0.68.

---

## 5. Uganda — anchor and read

**Anchor:** 2026-07-28 — **20 cumulative confirmed cases, 2 confirmed deaths**
(`numerical_data_uganda_cases.csv` last row; `numerical_data_uganda_numerical_values.csv` row 3). The
daily case file is **unchanged for a fifth consecutive round**, but the cross-section is **not** fully
frozen this round: `total_persons_tested` rose **2,482 → 3,525** between the 21 July and 28 July rows,
i.e. **+1,043 tests in one week with no new case**, giving cumulative positivity 20/3,525 = **0.567%**
(down from 0.81%). Every other column is unchanged: `active_contacts_under_follow_up` **0**;
`contacts_completed_21_day_follow_up` **821** of `contacts_listed_all_time` **831**;
`current_admissions` **0**; `recoveries` **18**; `cumulative_deaths` **2** (18 + 2 = 20, every case
resolved); `alerts_verified` 594 of 604; `travellers_screened` 5,465; `imported_cases` 15,
`local_cases` 5.

Arithmetic: last new confirmed case **2026-06-21** (cumulative 19 → 20). From 2026-06-22 to the anchor
there are **37 consecutive zero days**; to forecast_date 2026-08-25, **65 days = 9.3 weeks**. Weekly
incidence has been 0 for nine consecutive weeks, so no ratio, no r, Rt undefined/0 in the reported data.
The second confirmed death dates to 2026-05-28, **12.6 weeks** before forecast_date.

**Status: formally ended** (MoH declaration 2026-07-28; `spread_summary.json` gives
`status: "ended"`; WHO weekly 12 records the full 42 days elapsed). The salient regime change is
therefore `reacceleration` = a **re-introduction that seeds renewed sustained transmission**.

### 5.1 Balance of forces — and a material upward revision this round

*Upward:*
* **The Uganda-facing DRC border health zones are all still active, and one of them is now confirming a
  case a day.** `spread_summary.json` gives last-confirmed-case dates of **Tchomia 2026-08-22**,
  **Ariwara 2026-08-17**, **Aru 2026-08-09**, **Mahagi 2026-07-27**, all `status: active`. **Tchomia**
  — the Lake Albert health zone directly opposite Uganda, host of the jointly run Kasenyi laboratory —
  recorded exactly **one new confirmed case on each of 16, 18, 20, 21 and 22 August**, taking it from 50
  to 54 cumulative cases. Last round I recorded that Mahagi/Aru/Ariwara/Tchomia did not appear in any
  Ituri daily breakdown for 12–15 August and used that to argue the front was moving *away* from the
  border. That is no longer true: **the Lake Albert corridor is producing a steady daily drip.** This is
  the main reason Uganda's long-horizon probabilities rise.
* The DRC source epidemic is **11.5% larger** than at the last anchor (5,514 vs 4,945 cumulative) and
  **5.3x** its size on the date of Uganda's last case (1,048 on 21 Jun).
* WHO (16 Aug) assesses the risk of further geographic spread within DRC as **very high** and the risk
  of cross-border spread as **elevated**, and reports screening reinforced at airports, high-risk
  border crossings, major ports and internal transit routes "in the Democratic Republic of the Congo
  and Uganda".
* **Traveller volumes remain enormous**: 318,703 movements through DRC points of entry and control on
  21 August (Ituri 149,149, North Kivu 85,122, South Kivu 84,432) and 246,466 on 22 August.
* **DRC-side border-network continuity is degraded by industrial action and stock-outs**: five to six
  Haut-Uélé points of control on strike for non-payment (21–22 Aug); stock-outs of inputs, PPE and water
  at all activated Haut-Uélé points; only 5 of 18 North Kivu providers paid (19 Aug); per-diem
  dissatisfaction in Ituri; **only 1 of 11 strategic Ituri points functioning without interruption
  (9.1%)**; 2,820 screening refusals in North Kivu on 22 August (3.0%).
* **Bodies are moving across the frontier.** A dead body intercepted at the PK6 Saplast barrier (Isiro,
  Haut-Uélé) on 17 August was swabbed and **tested positive**; bodies were intercepted on the Watsa road
  (Aru) on 18 August and at the Sans Plainte point of control (Ombayi, Ariwara) on 21 August; on
  4 August the body of a Sudanese national in transit from Ombayi (Ariwara) **to Uganda for burial** was
  notified and validated but **not swabbed**.
* Uganda's own history is repeated importation along trucking and care-seeking corridors (May index
  cluster via Hoima/Kampala; 19–21 June truck driver), and the May cluster shows an importation can seed
  real local transmission (5 local cases, 4 health-worker cases).
* Post-closure Ugandan surveillance intensity is not re-reported in-repo after 28 July; the status of
  the Bwera and Arua mobile laboratories is not restated, so the anchor may be stale rather than
  genuinely observed-zero.

*Downward:*
* **Nine consecutive weeks with zero importations** despite a source epidemic that has more than
  quintupled — the strongest available evidence that the current hazard is far below the early-outbreak
  rate.
* **Uganda kept testing and kept finding nothing**: +1,043 tests in the anchor week, cumulative
  positivity down to 0.567%; zero active contacts, zero admissions, all 20 cases resolved.
* The **42-day clock is complete on WHO's own accounting** and the MoH has declared the outbreak over.
* **DRC-side interception demonstrably works**: the Isiro body that tested positive was caught at a
  control point, and DRC-side point-of-entry activation was 98.1–100% in Ituri, North Kivu and South
  Kivu on 21–22 August with 97.6–98.6% screening rates.
* **The DRC national curve is flat-to-declining, and Ituri — the province adjacent to Uganda — is the
  one that is declining** (WHO: cases −4.8%, deaths −12.6% over 21 days). The fast-growing fronts
  (Haut-Uélé, Bas Uélé, Tshopo) are moving **north-westward, away from Uganda**, towards South Sudan and
  the Congo River.
* **Ariwara reported no confirmed case in the 21 days to 16 August** on WHO's own health-zone list.

**Explicit hazard arithmetic.** Detected-importation hazard set at **λ ≈ 0.07/week**, marginally above
last round's 0.065: the Tchomia daily drip, the strike-degraded DRC border network and the intercepted
positive body pull up; the nine-week zero streak, 1,043 additional negative Ugandan tests, and the
north-westward shift of the growth fronts pull down. (For reference, two detected introductions in the
~5.3 weeks from 15 May to 21 June would give 0.38/week, and pooling all 14.6 weeks gives 0.137/week; the
recent regime is clearly different, and a Poisson upper bound on 0 events in 9.3 weeks alone admits
~0.32/week, so this remains the least well-constrained number in the forecast.)

Time from forecast_date to horizons: 0.714, 1.714, 2.714, 3.714 weeks.
P(≥1 detected importation) = 1 − exp(−0.07w) = **0.049, 0.113, 0.173, 0.229**.

* `reacceleration` = P(importation) × P(seeds sustained transmission *visible in the reported series* by
  the horizon), discounting at short lead for incubation plus confirmation of a *secondary* case:
  factors ≈ 0.10, 0.25, 0.35, 0.42 → 0.005, 0.028, 0.061, 0.096; plus ~0.004 for an already-circulating
  undetected chain (small — 42 days complete and 3,525 tests with no positive) → **0.01, 0.03, 0.06,
  0.10** (rounded, with 0.01 held as a floor).
* `plateau` = an isolated re-introduced case reported without onward growth — a level shift off zero
  netting to near-zero change ≈ P(importation) × P(no sustained spread) × 0.7, the 0.7 allowing for
  weekly-snapshot reporting lag, for a Congolese case detected at the border being attributed to DRC,
  and for Uganda's frozen in-repo series → 0.049×0.90×0.7 = 0.031; 0.113×0.75×0.7 = 0.059;
  0.173×0.65×0.7 = 0.079; 0.229×0.58×0.7 = 0.093 → **0.03, 0.06, 0.08, 0.09**.
* `peak_decline` = a small flare that has already peaked and is receding at the horizon, requiring both
  a flare and its resolution ≈ **0.01, 0.01, 0.02, 0.02**.
* A formal end-of-outbreak declaration is **not** a regime change in the incidence curve and is
  excluded (it has already happened).

### 5.2 Uganda probabilities

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-30 | 33 | 0.95 | 0.03 | 0.01 | 0.01 | 0.05 |
| +2 | 2026-09-06 | 40 | 0.90 | 0.06 | 0.01 | 0.03 | 0.10 |
| +3 | 2026-09-13 | 47 | 0.84 | 0.08 | 0.02 | 0.06 | 0.16 |
| +4 | 2026-09-20 | 54 | 0.79 | 0.09 | 0.02 | 0.10 | 0.21 |

Unchanged at +1 (0.05) because the zero streak has extended by another week and 1,043 further tests
returned nothing, and raised at the long end (0.18 → 0.21 at +4) because the Lake Albert border zone
(Tchomia) has resumed a daily case drip and the DRC-side border network is degraded by unpaid-provider
strikes and stock-outs.

**Deaths** (a change requires a *new* death in a country whose last confirmed death was 2026-05-28,
12.6 weeks before forecast_date; Uganda's own case fatality among confirmed cases is 2/20 = 10%, though
the DRC's current 47.9% means an imported late-presenting case could well be fatal — so a death change
is strictly rarer and later than a case change)

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-30 | 33 | 0.97 | 0.01 | 0.01 | 0.01 | 0.03 |
| +2 | 2026-09-06 | 40 | 0.95 | 0.02 | 0.01 | 0.02 | 0.05 |
| +3 | 2026-09-13 | 47 | 0.92 | 0.03 | 0.01 | 0.04 | 0.08 |
| +4 | 2026-09-20 | 54 | 0.89 | 0.04 | 0.01 | 0.06 | 0.11 |

---

## 6. Leading indicators to watch (would revise these numbers fastest)

1. **Whether the 22 August figure is revised up.** 55 cases on a day when Ituri lost eight health zones'
   contact reporting and alerts fell to 1,164 from 1,656. If 22–23 August consolidate near 80/day, W34
   lands at ~600 and `peak_decline` should fall back below 0.15 at +1; if they stay near 55, W34 lands
   at ~560 and `peak_decline` deserves >0.25 at +1.
2. **Ituri positivity against Ituri sample volume.** The decisive discriminator: 253 positives of 1,203
   samples (21.0%) on 17–20 August against 267 of 1,021 (26.2%) on 3–6 August. Two more days below
   ~18% on ≥300 samples/day would be strong confirmation of a real epicentre decline; a return above
   ~28% would kill the peak hypothesis outright.
3. **Haut-Uélé.** +156.4% cases over 21 days on WHO's accounting; positivity 53.3% (18 Aug), 23.3%
   (19 Aug), 31.2% (20 Aug); **no standard treatment centre in any of its six affected health zones**;
   all points of entry stocked out and five to six on strike; contact follow-up 56.6–77.9%. This is now
   the single most important upward driver. Two consecutive weeks above ~60 cases would push
   `reacceleration` above 0.25.
4. **North Kivu.** +72.4% cases / +82.1% deaths over 21 days; Mutwanga added as a 13th health zone on
   21 August; positivity 13.5–15.0% on 17–20 August against 7.0–14.4% in early August; PPE stock-outs
   in its treatment and transit centres; suspected-case beds at 100% occupancy.
5. **Ituri IPC ring coverage.** 12.3% (15 Aug) → 4.6% (17 Aug) → 25.7% → 27.1% → 32.7% → 26.0% → 24.6%
   (22 Aug), with a decontamination-workers' strike, insufficient teams at Fataki/Mangala, no mobility
   at Komanda/Bambu and a stock-out at Mandima. A sustained recovery above ~50% would be the first
   genuine control gain of the outbreak; continued collapse means any decline is fragile.
6. **Community-death share of confirmed deaths.** 58.7% in W34 against 57.9% in W33 — flat. A sustained
   fall below ~45% is the standard precursor of a genuine peak, and its absence is the strongest single
   argument against `peak_decline` at the short horizons.
7. **Contact follow-up and the contact base.** 85.5% on 20 August (threshold met) on a base that has
   stopped growing (19,630–24,383 since 15 August after +42% in the preceding week). Sustained ≥85% on
   a shrinking base would be clean evidence of a real turn.
8. **New geographic units.** Viadana (Bas Uélé, 18 Aug) and Mutwanga (North Kivu, 21 Aug) took the count
   to 57 of 151 health zones. A seventh province, or Tshuapa, would be a step change in the reported
   series.
9. **Vaccination.** Still none: PARTNERS (therapeutics, five sites) and EBO-PEP (obeldesivir PEP) only.
   An actual ring-vaccination rollout inside the window would be the first genuine curve-bender and
   would raise `peak_decline` at +3/+4.
10. **Bed base versus census.** 1,184 active beds across 33 facilities at 63.4% occupancy (12 Aug) while
    the national isolation census rose 730 → 837 (15–19 Aug) then fell to 737 (20 Aug). Falling
    occupancy on a rising base is the cleanest non-artifact evidence of a real turn.
11. **Uganda:** whether Tchomia's daily drip continues and whether it reaches Kasenyi/Bwera/Arua; any
    positive among cross-border truck drivers; whether Mahagi, Aru and Ariwara resume reporting cases;
    whether the DRC-side point-of-entry strikes reach the Ituri border sites; and whether the Ugandan
    files unfreeze past 28 July.

## 7. Key uncertainties

* **The single largest uncertainty is whether 22 August is real.** It carries the whole difference
  between a −6% week (Mon–Fri matched) and a −13% week (Mon–Sat matched). INSP itself documents the
  incompleteness (eight Ituri health zones missing from contact reporting, Ituri contacts to follow
  halved from 13,629 to 6,940, alerts down 30–39%, Haut-Uélé/South Kivu/Tshopo point-of-entry
  completeness 5/11, 5/9, 17/22), and there are **no laboratory denominators at all for 21 or 22
  August**. My central W34 of 580 splits the difference; a reader who trusted 22 August fully would
  push `peak_decline` up by roughly 0.05 at every horizon, and one who discarded it would push
  `continued_trend` up by about the same.
* **The redefinition of the anchor trajectory (§4.6) is a judgement call.** Carrying forward the
  previous rounds' "+10 to +25%/week growth path" would have classified a flat W35 as `peak_decline`;
  defining the anchor as the observed plateau-with-soft-drift instead puts a flat W35 in
  `plateau`/`continued_trend`. The redefinition is forced by the data (2-, 3- and 4-week Rt proxies of
  1.00, 1.05, 1.01) but it is the reason `plateau` does not rise with horizon this round.
* **The mixture is unstable in both directions.** A declining 84%-weight Ituri plus a periphery growing
  at +72% to +156%/21 days is a knife-edge: my three plausible W35 mixtures span 0.90–1.12. WHO's own
  conclusion — "current interventions are not yet achieving sufficient speed, coverage or intensity to
  interrupt transmission" — is a caution against reading the plateau as control.
* **CSV integrity.** Seven of the last eleven rows required repair (§2), including a transposition that
  would have shown cases collapsing from 5,375 to 2,606 and a missing 22 August case total that had to
  be recovered from the SitRep N°0100 narrative (5,514). Every number in §4 depends on that repair.
  The compensating comfort is that the repaired series reproduces WHO report 14's 21-day totals
  (1,759 cases, 941 deaths) **exactly**.
* **W34 is a six-day observation.** The two projection methods give 559 and 601 for cases and 309 and
  321 for deaths; the qualitative read (1-week Rt <1, 2-to-4-week Rt ≈1) is unchanged across that range.
* **Generation-time convention.** Tg = 14 d is a convention; with Tg = 12 d the last-week case Rt proxy
  on the ISO comparison is exp(−0.01405×12) = 0.85 and with Tg = 16 d it is 0.80. The qualitative read
  (short-window Rt below 1, long-window Rt at 1) is robust across that range.
* **The 272-case / 174-death harmonisation** still sets the W30 baseline; it does not touch the
  W32→W33→W34 comparisons that carry this round's weight.
* **WHO's own internal inconsistencies** (§2.2): its "last 7 days" figure for report 14 is a six-day
  window, and its 21-day percentage changes imply a reconciliation-adjusted baseline different from the
  raw cumulative difference. I use the cumulative series consistently and flag both.
* **Uganda's inclusion is a judgement call** — formally closed, `status: "ended"`, and past 42 days, so
  a strict reading of the inclusion rule would exclude it. Its hazard is estimated from two events with
  a nine-week zero streak and its daily file has been frozen since 28 July, so the anchor may be stale
  rather than genuinely zero-incidence; these remain the least well-constrained figures in the forecast.
  The Tchomia drip is a genuine new upward signal but it is one case per day in a *Congolese* health
  zone, not a Ugandan case.
* **Insecurity remains two-sided**: refusals with machetes at Rwampara, no mobility at Komanda/Bambu,
  insecurity cited for undecontaminated villages. It sustains transmission while suppressing reported
  counts, so a deterioration could move the reported curve either way.

## 8. Self-check

* `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. OK
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact). OK
* All probabilities in [0.01, 0.97]; no 0.00 and no 1.00. OK
* Death regime-change probability <= case regime-change probability at every horizon:
  DRC 0.44<0.52, 0.53<0.60, 0.59<0.65, 0.63<0.68; Uganda 0.03<0.05, 0.05<0.10, 0.08<0.16, 0.11<0.21. OK
* Each cell is an endpoint comparison versus the anchor trajectory; no monotonicity imposed across
  horizons (DRC `continued_trend` falls while `peak_decline` rises, `plateau` is flat and
  `reacceleration` rises then falls). OK
* 40 rows per country, 80 rows total plus header; header matches
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`. OK
* Horizon dates verified as Sundays (WHO weekly 14 has data as of 2026-08-16, a Sunday; +14/+21/+28/+35
  gives 08-30, 09-06, 09-13, 09-20) and all fall on/after forecast_date 2026-08-25; the Sunday
  2026-08-23 precedes forecast_date and is correctly excluded. OK
* `days_from_anchor`: DRC 8/15/22/29 from 2026-08-22; Uganda 33/40/47/54 from 2026-07-28. OK
* Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/*.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/context-summaries/screened_reports.json`, `data/npi-summaries/npi_summary.json` or
  `data/pharma-summaries/pharma_summary.json`. OK
