# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak (DRC; Uganda post-closure)

**forecast_date:** 2026-09-15 (from run context; no clock available)
**Output CSV:** `forecasts/turning_points/2026-09-15.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** `reasoning/2026-09-08_turning-point-forecast.md` — used as a prior and **revised**, not copied.
**Round:** eighth (previous rounds 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08).

This forecast estimates the **probability that the shape of the reported curve changes** at four
point-in-time weekly snapshots. It is a regime classification, not a count forecast, and says nothing
about the level of cases/deaths, spillover risk or under-ascertainment.

**Headline change from last round.** Last round's projection was right in direction and slightly
conservative in magnitude: I projected W36 at 574 and it landed at **586**. What is new is that the rise
then **stopped dead** — W37 is essentially identical to W36 — while the *composition* underneath it
completed a handover. **Ituri, the founding epicentre, is now clearly declining (−19% week-on-week,
WHO-corroborated at −18.3% over 21 days). North Kivu is growing at +40% week-on-week with laboratory
positivity at 31–33% and beds 150% over-saturated, and now supplies 45% of national incidence.** A
seventh province (Sud Ubangi) was reached on 10 September. The national curve is flat *only because two
opposite forces are currently equal*, which is the least stable configuration this outbreak has yet
presented — hence `reacceleration` is raised to 0.20–0.26 and is the largest single change bucket for
cases at every horizon.

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC cumulative confirmed cases/deaths/recoveries, daily, 2026-05-14 → last row **2026-09-12**; isolation column |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: the GitHub INRB-UMIE/BDBV2026-Data series run to **2026-09-10** (7,022 cases / 3,398 deaths / 1,671 recoveries / 837 in isolation). **2026-09-11 and 2026-09-12 come from `insp_gap_fallbacks` / `insp_fallback` PDF parses of SitRep N°120 and N°121** (7,113/3,437 and 7,200/3,475). The 09-12 fallback also returned `national_cumulative_recovered_cases: "7"`, an obvious parse artifact, which was dropped (both rows carry blank recoveries/isolation). Standing `parser_preferred_overrides` at 2026-08-08 and 2026-08-25 unchanged |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (unchanged for an **eighth** round) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda cross-section at 2026-07-21 and **2026-07-28** — **frozen for a third consecutive round** |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register (checked; no effect this round) |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 843, INSP narrative SitRep-by-SitRep through **N°121, data 12 Sep**, plus **WHO weekly external situation report 17, data 6 Sep**, and a backfilled report 13, data 9 Aug); Ituri (1686), North Kivu (5165), Uganda (3817), Bunia (3555), Mongbwalu (2294), Rwampara (2912), Katwa (6216), Butembo (5663), Beni (9409), Goma (6384), Tchomia (11816), Aru (8514), Ariwara (14915), Mahagi (15294), Haut-Uélé (14217), Tshopo (14673), South Kivu (7971), Komanda (10188), Lita (10614), Mangala (10997), Mandima (13526), Nizi (7260), Bambu (6742), France (13348) |
| `data/context-summaries/context_summary.json` | Ituri IPC record (1107), treatment-capacity records (1585, 12338), IPC-input stockout (2139), data-quality/unallocated-deaths record (4337), contact-tracing record (5181), point-of-entry record (5840), Uganda preparedness/risk record (6041), teams-and-mobility record (8129), community-behaviour records (9316, 17601), risk-assessment record (10209), transfer/ambulance record (11106), safe-burial record (14050), strike record (14659), food record (15588), North Kivu IPC record (16460), ascertainment-at-death record (16824), North Kivu lethality record (17393), North Kivu community-engagement record (18028), HCW-exposure record (18837), WHO-interpretation record (19595), South Kivu record (19943) |
| `data/npi-summaries/npi_summary.json` | Alert-cascade record (713, daily to 12 Sep), contact-follow-up (1610), Ituri safe-burial (2368), **laboratory record (3066, daily provincial samples/positives to 10 Sep)**, treatment capacity (4117, 5130), IPC supply (5823), point-of-entry (6586), Ituri decontamination (7700, 11953), North Kivu safe-burial (12466), North Kivu IPC assessment (13253), risk communication (8991, 13726) |
| `data/pharma-summaries/pharma_summary.json` | Treatment-capacity records (1047, 1955, 4704), Tshopo therapeutics (6011), **vaccination record (6456 — decisive and revised *up* this round)**, Bas-Uélé prophylaxis (6841) |
| `data/context-summaries/screened_reports.json` | Report calendar; confirms INSP decks for 2026-09-07 → **2026-09-12** screened (no deck for 2026-09-06), Africa CDC briefs to 2026-09-08, **a new AfroWHO report `2026-09-06_afro_who_reports.pdf` screened 2026-09-09** and a backfilled `2026-08-09_afro_who_reports.pdf` screened 2026-09-13 |

**Authority rule applied.** INSP (national MoH institute) daily situation reports are authoritative for the
daily series; WHO AFRO weeklies are authoritative for weekly/21-day accounting. **WHO report 17 (data as of
6 September 2026) is in repo and cross-validates the INSP daily series exactly on four independent
quantities:**

* cumulative cases 6,686 and deaths 3,226 at 6 September — identical to the CSV row for 2026-09-06;
* "586 confirmed cases and 276 confirmed deaths more than in report 16" — my hand-computed W36 from the
  INSP series is 6,686 − 6,100 = **586** and 3,226 − 2,950 = **276**. Exact on both;
* 21-day national total 17 Aug–6 Sep = **1,665** — from the series, 6,686 − 5,021 = **1,665**. Exact;
* preceding 21 days 27 Jul–16 Aug = **1,759** — from the series, 5,021 − 3,262 = **1,759**. Exact.

Africa CDC executive briefs are corroboration only. All weekly incidence below is built from the **single
INSP national cumulative reporting-day series**; no WHO-weekly figure is mixed with a daily figure inside
any ratio. The backfilled AFRO report 13 (data 9 August) predates everything of interest and is used only
for the historical Bunia–Rwampara–Mongbwalu–Nizi corridor characterisation.

**Reporting calendar.** WHO AFRO weeklies in this outbreak are dated 2026-07-05, 07-12, 07-19, 07-26,
08-02, **08-09 (report 13)**, 08-16 (14), 08-23 (15), 08-30 (16) and **09-06 (17)** — ten consecutive
Sundays, so week-endings are Sundays. The anchor 2026-09-12 is therefore a **Saturday**; 2026-09-13 is a
Sunday and falls **before** forecast_date 2026-09-15 (a Tuesday), so it is correctly excluded as a horizon.
The four weekly week-endings on/after forecast_date are **2026-09-20, 2026-09-27, 2026-10-04, 2026-10-11**.
ISO weeks used below: W33 = 10–16 Aug, W34 = 17–23 Aug, W35 = 24–30 Aug, W36 = 31 Aug–6 Sep (**complete
this round**), **W37 = 7–13 Sep (six of seven days observed)**, W38 = 14–20 Sep.

---

## 2. CSV integrity — clean, with one provenance caveat

### 2.1 Reporting-day series, 5–12 September (cumulative cases / cumulative deaths)

5 Sep 6,604/3,175 · 6 Sep 6,686/3,226 · 7 Sep 6,757/3,267 · 8 Sep 6,843/3,310 · 9 Sep 6,942/3,349 ·
10 Sep 7,022/3,398 · 11 Sep 7,113/3,437 · **12 Sep 7,200/3,475**.

Published daily new confirmations 6–12 Sep: **82, 71, 86, 99, 80, 91, 87**.
Published daily confirmed deaths 6–12 Sep: **51, 41, 43, 39, 49, 39, 38**.

### 2.2 W37 is backfill-clean — a four-way reconciliation, exact on every day

* Cases 7–12 Sep: 71+86+99+80+91+87 = **514**, and 7,200 − 6,686 = **514**. Exact.
* Deaths 7–12 Sep: 41+43+39+49+39+38 = **249**, and 3,475 − 3,226 = **249**. Exact.
* **Provincial sums close exactly on every one of the six days** (SitRep N°116–121):
  7 Sep Ituri 41 + North Kivu 27 + Haut-Uélé 3 = 71 ✓; 8 Sep 55+27+2+Tshopo 2 = 86 ✓;
  9 Sep 47+46+6 = 99 ✓; 10 Sep 30+43+6+**Sud Ubangi 1** = 80 ✓; 11 Sep Ituri 33 + NK 50 + HU 6 +
  Tshopo 1 + Bas Uélé 1 = 91 ✓; 12 Sep 44+37+3+Tshopo 3 = 87 ✓.
* **Community / intra-CTE death splits close exactly on every day:** (31+10), (19+24), (29+10), (31+18),
  (32+7), (28+10) = 41, 43, 39, 49, 39, 38 = **249** ✓.
* Ituri's daily laboratory positives equal Ituri's daily new confirmations on every day for which the
  laboratory record reports (41/41 on 7 Sep, 55/55 on 8 Sep, 47/47 on 9 Sep, 30/30 on 10 Sep), so there is
  **no re-sampling inflation**, the confound INSP itself flagged on 1–2 August.

**There is no reconciliation batch anywhere in W36 or W37.** The 22 July harmonisation (+272 cases /
+174 deaths) remains the only such event in the outbreak.

**Provenance caveat.** The last two anchor rows (11 and 12 September) did **not** come from the GitHub
series, which stops at 10 September; they were parsed from INSP SitRep PDFs N°120 and N°121 as
`insp_gap_fallbacks`. The 09-12 parse returned a nonsense recovered-cases value ("7") which was dropped.
The two load-bearing columns are nevertheless corroborated independently by the narrative daily counts
(91 and 87 new cases; 39 and 38 deaths) reconciling exactly to the cumulative differences, so I treat
cases and deaths at the anchor as sound while flagging that recoveries and isolation are missing for
both days.

**Truncation caveat.** W37 is missing Sunday 13 September, so its full-week total is projected (§4.1).
Nothing else in the window is incomplete. W36, projected last round, is now complete and confirmed by WHO.

---

## 3. Countries included / excluded

**Included:**

* **DRC** — `status: active`, last confirmed case **2026-09-12**, **seven** affected provinces (Ituri,
  North Kivu, Haut-Uélé, Tshopo, South Kivu, Bas-Uélé and, from 10 September, **Sud Ubangi**). The
  national count stands at **62 of 167 affected health zones (37.1%)** and **246 of 3,104 health areas
  (7.9%)** — note the *denominator* changed from 151 to 167 with the seventh province, so the count is not
  directly comparable with last round's "61 of 151". The primary object of this forecast.
* **Uganda** — **formally closed** (MoH declaration 2026-07-28; `spread_summary.json` `status: "ended"`,
  last confirmed case 2026-06-21). **WHO report 17 now lists Uganda's outbreak status as `ended`**, a
  hardening from report 15's `controlled`. A strict reading of the inclusion rule ("not formally closed")
  would exclude it. I retain it, flagging the tension, because (i) the launching brief asks for DRC "and
  cross-border Uganda"; (ii) WHO report 17 "continues to assess the risk of spread to countries sharing
  land borders with the Democratic Republic of the Congo as **high**"; (iii) seven previous rounds carried
  Uganda rows and comparability is requested. Its regime question is well posed as
  **P(renewed sustained transmission)** and its probabilities are set accordingly low.

**Excluded (and why):**

* **France** — single imported case (physician); WHO report 17 lists status `ended`, no new case or death
  in the last seven days, cumulative unchanged at one imported confirmed case and no death, 50+
  consecutive days since discharge on 4 July. No secondary transmission.
* **Germany** — single US humanitarian worker infected in Bunia and medevaced to Frankfurt; **single
  imported case with no local transmission** and no numerical series; excluded as in previous rounds.
* **South Sudan, Kenya, Central African Republic** — preparedness/at-risk only, no confirmed case.
* Sud Ubangi, Bas-Uélé, Tshopo, Ituri etc. are DRC provinces, not countries, and add no forecast row.

---

## 4. DRC — anchor and growth arithmetic

**Anchor:** 2026-09-12 — **7,200 cumulative confirmed cases, 3,475 cumulative confirmed deaths**
(crude case fatality 3,475/7,200 = **48.26%**).

### 4.1 Weekly (Mon–Sun) confirmed cases, and the W37 projection

| ISO week | Dates | Cases | WoW ratio |
|---|---|---|---|
| W31 | 27 Jul–2 Aug | 3,802 − 3,262 = **540** | 0.952 |
| W32 | 3–9 Aug | 4,381 − 3,802 = **579** | 1.072 |
| W33 | 10–16 Aug | 5,021 − 4,381 = **640** | 1.105 |
| W34 | 17–23 Aug | 5,584 − 5,021 = **563** | 0.880 |
| W35 | 24–30 Aug | 6,100 − 5,584 = **516** | 0.917 |
| W36 | 31 Aug–6 Sep | 6,686 − 6,100 = **586** (WHO report 17 confirms 586) | **1.136** |
| **W37** | **7–13 Sep (6 of 7 days = 514)** | **projected 587 (range 574–614)** | **1.002** |

**W37 projection arithmetic.** Six observed days total 514 (mean 85.67/day). Sunday-value ÷ that week's
daily mean, over six observed Sundays: 54/77.14 = 0.700 (2 Aug), 87/82.71 = 1.052 (9 Aug),
76/91.43 = 0.831 (16 Aug), 70/80.43 = 0.870 (23 Aug), 59/73.71 = 0.800 (30 Aug), **82/83.71 = 0.980
(6 Sep)**; mean factor **0.8722**. Solving 514 + 0.8722m = 7m gives m = 514/6.1278 = **83.88/day**, i.e.
13 Sep ≈ 73 and **W37 ≈ 587**. A low Sunday (60) gives 574; a high one (100) gives 614. Note the Sunday
factor has been rising (0.700 → 0.980), which is why the projection is slightly above the six-day mean
would suggest under last round's 0.851.

**Rolling non-overlapping 7-day windows (ISO-alignment-free), observation only, no projection:**
Aug 16–22 = **569** · Aug 23–29 = **527** · Aug 30–Sep 5 = **563** · **Sep 6–12 = 7,200 − 6,604 = 596**.
Ratios 0.926, 1.068, **1.059**.

**Trailing 7-day total, day by day (cum(D) − cum(D−7)):** ending 5 Sep **563**, 6 Sep **586**, 7 Sep
**571**, 8 Sep **593**, 9 Sep **600**, 10 Sep **586**, 11 Sep **591**, 12 Sep **596**. The last five
endings sit in a **586–600 band (mean 593.2, ±1.2%)** — the flattest five-day stretch of the outbreak, and
a step up of about 7% on the 516–577 band of the previous fortnight.

**Growth arithmetic, cases** (r from ln(ratio)/n days; Rt proxy = exp(r × Tg), Tg = 14 d)
* 1 week, ISO (586 → 587): ratio 1.00171; ln = +0.001706; r = **+0.000244/day**; **Rt proxy = 1.00**.
* 1 week, observation-only rolling (563 → 596): ratio 1.05861; ln = +0.056952; r = **+0.008136/day**;
  doubling 85.2 d; **Rt proxy = exp(+0.11390) = 1.12**.
* 2 weeks (516 → 587): ratio 1.13760; ln = +0.128924; r = **+0.009209/day**; doubling 75.3 d;
  **Rt proxy = 1.14**.
* 3 weeks (563 → 587): ratio 1.04263; ln = +0.041749; r = **+0.001988/day**; **Rt proxy = 1.03**.
* 4 weeks (640 → 587): ratio 0.91719; ln = −0.086447; r = **−0.004116/day**; **Rt proxy = 0.94**.
* **WHO's independent 21-day accounting:** 1,759 → 1,665 = **−5.3%**; r = ln(0.94656)/21 =
  −0.054915/21 = **−0.002615/day**; **Rt proxy = 0.96**.
* Non-overlapping 14-day windows: Aug 16–29 = 6,041 − 4,945 = **1,096** (78.29/day); Aug 30–Sep 12 =
  7,200 − 6,041 = **1,159** (82.79/day); ratio **1.0575**, r = +0.003993/day, Rt proxy 1.06. **The
  fortnightly view has crossed from −8.6% last round to +5.8% this round.**
* Daily mean: W34 80.4 → W35 73.7 → W36 83.7 → **W37 85.7 observed / 83.9 projected**.

**Read: the curve is at a high, flat level of roughly 590 confirmed cases/week, having stepped up 13.6%
in W36 and then held exactly still in W37.** The 1-week Rt proxy is 1.00–1.12, the 2-week 1.14, the
3-week 1.03, the 4-week 0.94, and WHO's 21-day proxy 0.96. No look-back window supports either "epidemic
growth" or "decline" at the national level. The honest description is **a plateau at a seven-week high**,
and the interesting question is entirely about what is underneath it.

### 4.2 Provincial decomposition — the handover has happened

Like-for-like six-day windows (31 Aug–5 Sep against 7–12 Sep; 6 September is excluded because no INSP deck
for that day was screened, so its provincial split is unavailable — the national figure of 82 comes from
the GitHub series and is confirmed by WHO report 17):

| Province | 31 Aug–5 Sep | /day | 7–12 Sep | /day | ratio | share (7–12 Sep) |
|---|---|---|---|---|---|---|
| Ituri | 310 | 51.67 | **250** | **41.67** | **0.806** | **48.6%** |
| North Kivu | 164 | 27.33 | **230** | **38.33** | **1.402** | **44.7%** |
| Haut-Uélé | 27 | 4.50 | 26 | 4.33 | 0.963 | 5.1% |
| Tshopo | 3 | 0.50 | 6 | 1.00 | 2.000 | 1.2% |
| Bas-Uélé | 0 | 0.00 | 1 | 0.17 | — | 0.2% |
| **Sud Ubangi** | 0 | 0.00 | **1** | 0.17 | **new** | 0.2% |
| **Total** | **504** | **84.00** | **514** | **85.67** | **1.020** | 100% |

* **Ituri: r = ln(0.8065)/7 = −0.21508/7 = −0.030726/day; halving time 22.6 d; Rt proxy = exp(−0.43016)
  = 0.65.**
* **North Kivu: r = ln(1.40244)/7 = +0.338245/7 = +0.048321/day; doubling time 14.3 d; Rt proxy =
  exp(+0.67649) = 1.97.**
* North Kivu weekly: W35 108 → W36 ≈ 191 (164 × 7/6) → W37 ≈ 268 (230 × 7/6). Two-week ratio 268/108 =
  **2.48**; r = ln(2.48)/14 = **+0.064878/day**; doubling **10.7 d**.
* North Kivu's share of the *day's* national confirmations: 38.0% (7 Sep) → 46.5% (9 Sep) → **53.8%
  (10 Sep)** → **54.9% (11 Sep)** → 42.5% (12 Sep). It exceeded Ituri on two of the six days.

**WHO report 17 confirms the handover independently over 21 days** (27 Jul–16 Aug vs 17 Aug–6 Sep):

* National **1,759 → 1,665 (−5.3%)**, described as "a modest decline that masks a redistribution of
  transmission away from Ituri towards North Kivu and Haut-Uélé".
* **Ituri 1,356 → 1,108 (−18.3%)**, deaths 671 → 548, share of new cases 77.1% → 66.5%;
  r = ln(0.81711)/21 = **−0.009619/day**, Rt proxy 0.87. The decline is *not* uniform: Mongbwalu is
  declining, but **Bunia, Nizi, Mangala, Bambu, Komanda, Lita and Mandima all show "renewed or increasing
  transmission"**.
* **North Kivu 293 → 432 (+47.4%)**, deaths 224 → 253 (+12.9%), share 16.7% → 25.9%;
  r = ln(1.47440)/21 = **+0.018473/day**, Rt proxy 1.30. WHO states the province **"reached its highest
  incidence since the start of the outbreak and has now surpassed 1,000 cumulative confirmed cases"**,
  with **strong resurgence in Katwa, Beni and Butembo**.
* **Haut-Uélé 100 → 114 (+14.0%)**, deaths 42 → 43 (+2.4%).
* Tshopo 8 cases / 2 deaths; Bas-Uélé 3; **Sud-Kivu no recent transmission**.
* Nine previously affected health zones reported no case in the 21 days: Adja, Kambala, **Mahagi**
  (Ituri), Goma (NK), Lubunga, Tshopo, Wanie-Rukula (Tshopo), Miti-Murhesa (Sud-Kivu), Buta (Bas-Uélé).

**This is the analytical crux of the round.** The national total is flat *because* a large declining
component (Ituri, 48.6% of incidence, Rt ≈ 0.65–0.87) is currently equal to a smaller but explosively
growing one (North Kivu, 44.7%, Rt ≈ 1.30–1.97). That is an inherently transient balance: on any
continuation of both trends, North Kivu overtakes Ituri within one to two weeks and the national curve
turns up.

### 4.3 Weekly confirmed deaths

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W33 | 2,378 − 2,011 = **367** | 1.207 |
| W34 | 2,680 − 2,378 = **302** | 0.823 |
| W35 | 2,950 − 2,680 = **270** | 0.894 |
| W36 | 3,226 − 2,950 = **276** (WHO report 17 confirms 276) | 1.022 |
| **W37** | **6 of 7 days = 249; projected 296** | **1.072** |

**W37 death projection.** Six observed days total 249 (mean 41.5/day). Sunday death factors
(Sunday ÷ that week's mean): 50/38.57 = 1.296, 51/43.43 = 1.174, 53/52.43 = 1.011, 38/43.14 = 0.881,
39/38.57 = 1.011, **51/39.43 = 1.293**; mean **1.1111**. Solving 249 + 1.1111m = 7m gives m = 249/5.8889 =
**42.28/day**, i.e. 13 Sep ≈ 47 and **W37 ≈ 296** (range ~287–304).

**Trailing 7-day death totals:** ending 5 Sep **264**, 6 Sep **276**, 7 Sep **260**, 8 Sep **271**,
9 Sep **277**, 10 Sep **303**, 11 Sep **303**, 12 Sep **300**. The series has **stepped up from a 260–277
band to 300–303 in the last three endings (+12%)**. **Rolling non-overlapping windows:** Aug 16–22 **317** ·
Aug 23–29 **269** · Aug 30–Sep 5 **264** · **Sep 6–12 = 3,475 − 3,175 = 300**. Ratios 0.849, 0.981,
**1.136**.

**Growth arithmetic, deaths**
* 1 week, ISO (276 → 296): ratio 1.07246; ln = +0.069948; r = **+0.009993/day**; doubling 69.4 d;
  **Rt proxy = 1.15**.
* 1 week, observation-only rolling (264 → 300): ratio 1.13636; ln = +0.127833; r = **+0.018262/day**;
  doubling 38.0 d; **Rt proxy = 1.29**.
* 2 weeks (270 → 296): ratio 1.09630; ln = +0.091938; r = **+0.006567/day**; **Rt proxy = 1.10**.
* 3 weeks (302 → 296): ratio 0.98013; r = **−0.000956/day**; **Rt proxy = 0.99**.
* 4 weeks (367 → 296): ratio 0.80654; ln = −0.215009; r = **−0.007679/day**; halving 90.3 d;
  **Rt proxy = 0.90**.
* **WHO 21-day national deaths** (from the same series, matching WHO's window): 2,378 − 1,437 = **941**
  (27 Jul–16 Aug) → 3,226 − 2,378 = **848** (17 Aug–6 Sep) = **−9.9%**; r = **−0.004953/day**;
  **Rt proxy = 0.93**.
* Weekly deaths ÷ weekly cases: W35 52.3% → W36 47.1% → **W37 50.4%**.
* **Crude CFR is flat, reversing last round's four-day dip:** 48.08% (5 Sep), 48.25, 48.35, 48.37, 48.24,
  48.39, 48.32, **48.26% (12 Sep)**.
* **Composition has inverted:** community deaths 7–12 Sep = 31+19+29+31+32+28 = **170** (68.3%) against
  171 in the six comparable days of W36 (76.0%) — flat in level; **intra-CTE deaths 10+24+10+18+7+10 =
  79 against 54, +46.3%**. The death rise is entirely an intra-facility rise.
* Recoveries: 1,563 (6 Sep) → 1,671 (10 Sep) = 108 over four days = **27.0/day**, against W36's
  1,563 − 1,383 = 180 over seven days = 25.7/day. Slightly up. (Recoveries are missing for 11–12 Sep.)

**Read: the death curve has broken upward out of its flat 260–280 band to ~300/week.** The 1-week Rt proxy
is 1.15–1.29, the 2-week 1.10, but the 3-week is 0.99, the 4-week 0.90 and WHO's independent 21-day proxy
is 0.93. So deaths are rising off a declining longer-run base — exactly the signature of a case rise
propagating through a 1–3-week lag, superimposed on a lethality-mix shift toward North Kivu.

### 4.4 Is the W37 picture real, or a reporting artifact?

**Evidence that the North Kivu surge is real transmission (strong):**

1. **North Kivu laboratory positivity has nearly tripled in two and a half weeks on falling sample
   volume.** From the laboratory record: 7 Sep **27 of 174 (15.5%)**, 8 Sep **27 of 137 (19.7%)**,
   9 Sep **46 of 139 (33.1%)**, 10 Sep **43 of 136 (31.6%)** — combined **143 of 586 = 24.40%** at 146.5
   samples/day, against 2–4 September's 81 of 475 (17.05%) at 158.3/day and 25–30 August's 101 of 1,089
   (9.27%) at 181.5/day. **Trajectory 9.27% → 17.05% → 24.40% while samples/day fell 19%.** This is the
   cleanest non-artifact indicator in the dataset and it is unambiguous.
2. **North Kivu's clinical system is failing in real time.** Bed census 254 (7 Sep) → 287 (8 Sep) → 291
   (9 Sep) → 311 (10 Sep) → 317 (11 Sep) → **342 (12 Sep)** on a fixed 220-bed base: occupancy 115.5% →
   130.5% → 132.2% → 141.4% → 139.0% → **150.0%**, a 34.6% rise in census in five days. **49% of North
   Kivu patients are cared for outside Ebola treatment centres**, there was **no bed at all available in
   the Butembo and Katwa transit/treatment centres on 12 September**, and three ambulance calls could not
   be honoured that day. A census cannot be inflated by a testing artifact.
3. **North Kivu's contact base grew 25% in six days** — 9,833 (7 Sep) → 10,600 → 11,381 → 11,823 →
   **12,310 (12 Sep)** — while Ituri's oscillated flat (13,289 → 14,920).
4. **WHO's independent 21-day accounting agrees**: +47.4%, highest provincial incidence of the outbreak,
   >1,000 cumulative cases, strong resurgence in Katwa, Beni and Butembo.
5. **Geographic expansion resumed at long range**: **Sud Ubangi became the seventh affected province on
   10 September via Bulu health zone**, with a related confirmed case traced through Kabondo (Tshopo),
   where a room of the REKAPI polyclinic was decontaminated "after the passage of the confirmed case
   coming from Sud Ubangi". Sud Ubangi is on the far north-western side of the country — this is a
   long-distance seeding event, not contiguous spread.
6. **North Kivu response coverage is deteriorating exactly where incidence is rising.** IPC ring opening
   91.2% (7 Sep) → 87.0% (9 Sep) → **63.3% (11 Sep)** → **64.6% (12 Sep)**; household decontamination
   collapsed to **10 of 66 (15.2%)** on 12 September; health-facility IPC assessment mean scores 50.8%
   (7 Sep), 42.5% (9 Sep), **32.3% (11 Sep)**; community alerts notified 210/450 (46.6%), 394/450 (87.5%),
   241/450 (53.5%), **174/450 (38.6%)**; only 1,010–1,043 of 4,750 targeted people engaged (21–22%); and
   INSP repeatedly notes decontamination teams **"still had to be activated, trained and motivated in the
   uncovered health zones of Katwa, Biena, Masereka, Kyondo"** — the growing zones. 38–42 of ~61–67
   assessed providers classified at high exposure risk on each of 9–11 September.

**Evidence that Ituri's decline is real (also strong):**

1. **Ituri positivity fell on rising sample volume**: 41/279 (14.7%) on 7 Sep, 55/338 (16.3%) on 8 Sep,
   47/312 (15.1%) on 9 Sep, 30/294 (10.2%) on 10 Sep — combined **173 of 1,223 = 14.15%** at 305.8
   samples/day, against W36's **310 of 1,789 = 17.33%** at 298.2/day. **Positivity −3.2 points on 2.5%
   more samples per day.**
2. **Ituri's census is flat on a growing bed base**: 473/978 (48.4%) on 7 Sep, 471/983, 457/989 (46.2%),
   435/1,005 (43.3%), 442/1,007 (43.9%), **476/1,015 (46.9%)** on 12 Sep — i.e. beds grew from 978 to
   1,015 while occupancy fell from 48.4% to 46.9%.
3. **Ituri death alerts fell**: 92, 75, 96, 95, 82, 92 over 7–12 Sep = 532 (88.7/day) against W36's
   96.2/day, with the "bodies unswabbable for community resistance" crisis (108 in six days last round)
   down to 14 (10 Sep) and nine failed swabs (12 Sep).
4. **WHO corroborates −18.3% over 21 days** with deaths 671 → 548 and share of new cases 77.1% → 66.5%.
5. **Ituri response indicators improved**: IPC ring opening 35.7% (7 Sep) → 25.4% (8 Sep) → 31.2% (9 Sep)
   → **36.6% (11 Sep)** → **42.4% (12 Sep)**, with 178 of 212 identified households decontaminated (84.0%)
   on 11 September and all 11 identified health facilities (100%); 60 household IPC kits distributed at
   Mongbwalu on 12 September.

**Evidence that part of the picture is fragile or artefactual:**

1. **North Kivu's reported case count is becoming testing-limited.** At ~140 samples/day and 31–33%
   positivity, the arithmetic ceiling on reported NK confirmations is roughly 45/day ≈ 320/week without
   laboratory scale-up. NK already reported 50 on 11 September. **So reported NK growth may flatten from
   capacity exhaustion even while true transmission accelerates** — an artifact that would *suppress* the
   reported curve and make a plateau look like control. (Four refrigerators were received for the Isiro
   and Wamba laboratories on 7 September; any NK laboratory expansion would release this cap and push
   reported counts up sharply.)
2. **Ituri's decline is not uniform and may be partly ascertainment.** WHO names **Bunia, Nizi, Mangala,
   Bambu, Komanda, Lita and Mandima** as showing "renewed or increasing transmission"; only Mongbwalu is
   clearly burning out. Meanwhile IPC inputs were out of stock at Mandima on 9–11 September and at Mandima
   and Nizi on 12 September, with safe-burial inputs also short on 12 September; decontamination teams were
   insufficient at Nizi, Mambasa, Mangala and Komanda and mobility lacking at Mambasa, Bambu, Mandima and
   Mangala; only 14 of 33 organised patient transfers were completed on 11 September (42.4%) and 17 of 33
   on 12 September (51.5%). A province short of teams, inputs and vehicles under-detects.
3. **Ituri's improving swab coverage inflates the reported death series.** Bodies swabbed rose from
   338 of 577 death alerts (58.6%) in six days of W36 to **291 of 436 (66.7%)** over the five W37 days with
   both figures. Part of the +12% step in trailing-7 deaths is therefore *better ascertainment*, not more
   mortality. Against that, post-mortem ascertainment at the crossings failed on 12 September — of five
   bodies intercepted at Ituri points of control (three at Kasenyi/Tchomia, two in Mahagi), **three passed
   with no swab document**, so only 40% in Ituri and 50% nationally were documented.
4. **W37 is a six-day week.** Its 587 rests on a Sunday projection with factor 0.8722 derived from six
   Sundays ranging 0.700–1.052. The direction (ratio 1.00–1.05 against W36) is robust across that whole
   range, and is corroborated by the observation-only rolling windows (563 → 596, ratio 1.059).
5. **Right-truncation with a history of upward revision.** 12 September's 87 is the newest and most
   revision-prone figure, and it came from a PDF fallback parse. Revision would push W37 higher.
6. **Sud Ubangi and South Kivu are not reporting alert data at all** (10 September: "no data reported from
   South Kivu or from the newly affected Sud Ubangi"; 11 September: "no data reported from Sud Ubangi"), so
   the seventh province's true size is unknown. South Kivu's isolation census stands at 16–17 of 25 beds
   (64–68%) despite no confirmed case since 29 May.

**Verdict.** Both halves of the national curve are **real and moving in opposite directions**; the flat
national total is an arithmetic coincidence of the two, not a stable regime. The one material artifact
risk is that reported North Kivu cases are throttled by a ~140-samples/day laboratory ceiling at 31–33%
positivity, which would make the next flat week look like control when it is really a detection cap.

### 4.5 Other confounders that could move the reported curve without a transmission change

1. **The unallocated Ituri death block keeps growing**: 366 (5 Sep) → **387 (7 Sep)** → **408 (8 Sep)**
   confirmed deaths carried as "to be allocated" among Ituri's treatment centres. As last round, this is an
   *attribution* problem within Ituri's provincial total, not a national-total problem, so it is **not** a
   national step-up risk — but it makes health-zone mortality uninterpretable and would be easy to
   misread as a regime change if reallocated.
2. **Vaccination has turned from a falling to a rising lever — the single biggest change on the response
   side.** Last round the 2,000-dose ERVEBO supply was exhausted with zero residual stock. Now:
   **2,006 persons vaccinated in Tshopo by 10 September and 2,153 by 11 September** of 11,703 TPL/PPL
   targeted (18.4%), with **2,500 then 3,000 doses deployed to the health zones**; and, decisively,
   **INSP reports on 12 September the completion of vaccinator and sensitiser training in Ituri, with
   frontline-worker (PPL) vaccination planned to start on 15 September 2026 at Bunia** — i.e. on
   forecast_date, the first vaccination anywhere in the epicentre. Buta (Bas-Uélé) remains suspended for
   ERVEBO stockout. This is still **frontline-worker vaccination, not ring vaccination of contacts**, and
   it starts in Ituri — the province that is already declining — not in North Kivu, where the epidemic is
   growing. Its plausible effect on incidence is at +3/+4 at the earliest and is modest.
3. **Points of entry have been restored — a sharp reversal of last round's collapse.** INSP records **all
   strategic points of entry and control functional (100%)** on 7, 9, 10, 11 and 12 September, against
   only 1 of Ituri's 11 strategic crossings last round. Reporting completeness rose 71.1% (7 Sep) → 84.6%
   → 88.0% → 86.3% → 88.9% → **90.6% (12 Sep)**. The unpaid-provider strike recurred but **narrowed from
   four points (7 Sep) to five (10 Sep) to three (11 Sep) to a single point of control, Nzebi, on
   12 September**. Traveller volumes remain enormous (180,107–270,138/day) at 97.6–98.5% screening, but
   yield only 1–7 alerts/day. Haut-Uélé remains weak (54.5% completeness, five crossings failing to report
   on 12 September for poor network) and South Kivu at 55.5%.
4. **Contact follow-up is mostly above threshold but volatile**: 88.3% (7 Sep), 86.5% (8 Sep), **84.4%
   (9 Sep, below threshold)**, 87.6% (10 Sep), 87.5% (11 Sep), 88.0% (12 Sep) on a contact base that grew
   from 24,719 to 26,816. Periphery remains weak: Haut-Uélé 67.7% → 70.7%, Bas-Uélé 70.4–83.4%, Tshopo
   69.5–83.5%.
5. **Ituri IPC input stockouts persisted**: activities not carried out at Mangala and Mandima on 7–8
   September for rupture of inputs; stockout at Mandima on 9–11 September, at Mandima and Nizi on
   12 September, with safe-burial inputs short and resistance at Bambu, Komanda, Nizi, Mambasa and
   Rwampara on 12 September; the community-engagement pillar had no internet connection and a broken
   printer on 11–12 September.
6. **Health-care-associated transmission remains substantial in North Kivu**: 42 of 67 providers assessed
   on 9 September and 38 of 61 on 10 and 11 September classified at high exposure risk, in Beni, Kyondo,
   Biena, Masereka and Butembo.
7. **North Kivu's lethality is the mechanism linking the case handover to the death curve**: provincial
   CFR 65.4% (7 Sep), 64.9% (8 Sep), 63.7% (9 Sep), 63.1% (10 Sep) against Ituri's 45.3–45.6% and the
   national 48.2–48.4%. INSP's key messages on every one of those days describe North Kivu as "presenting
   a worrying profile going well beyond its characteristic high lethality". Shifting ~12 points of national
   case share from a 45% to a 64% province adds roughly 2.3 points to the eventual national CFR at
   unchanged case counts.
8. **Capacity is being added, but behind the epidemic**: Ituri's bed base grew 978 → 1,015 in six days;
   Meteo (scored 90.3% on IPC) and Bafwasende treatment centres under construction in Tshopo; Bas-Uélé
   still has neither a treatment/transit centre nor an ambulance; Haut-Uélé's Isiro CTE still lacks space,
   water and permanent electricity; North Kivu's 220 beds are unchanged while its census went to 342.

### 4.6 Regime definitions applied to DRC this round

The anchor trajectory is:

> **a plateau at a seven-week high of ~586–596 confirmed cases/week (W35 516 → W36 586 → W37 ~587;
> trailing-7 pinned at 586–600 for five days), 1-week Rt proxy 1.00–1.12, 2-week 1.14, 3-week 1.03,
> 4-week 0.94, WHO 21-day proxy 0.96 — held flat only because Ituri (48.6% of incidence,
> −19.4%/week, Rt ≈ 0.65, WHO −18.3%/21 d, positivity 17.3% → 14.2%) is currently exactly offset by
> North Kivu (44.7%, +40.2%/week, Rt ≈ 1.97, WHO +47.4%/21 d, positivity 9.3% → 17.1% → 24.4%,
> beds 150% over-saturated). Deaths have stepped up out of their 260–280 band to ~296–300/week
> (1-week Rt proxy 1.15–1.29, 2-week 1.10, 3-week 0.99, 4-week 0.90), the rise being entirely
> intra-CTE (+46%) with community deaths flat.**

Mapping of the four buckets:

* `continued_trend` — the plateau-with-handover persists: weekly incidence at the horizon roughly
  **530–680 cases**, week-on-week ratios in about [0.92, 1.14], neither an established two-week decline nor
  a break above the outbreak record. Deaths **265–330**.
* `plateau` — a **distinctive, established levelling**: two consecutive weekly ratios within about ±5% and
  a level of **560–625 cases** (deaths **275–315**) at the horizon, *with the compositional divergence
  visibly resolved* (North Kivu growth ≤ ~+10%/week). Net near-zero change versus now. This bucket has more
  support than last round because W37 already delivered a flat week; it is distinguished from
  `continued_trend` by requiring the *driver* to stop, not just the total.
* `peak_decline` — a **clear peak followed by sustained decline**: weekly ratio ≤ ~0.88 for two consecutive
  weeks, or a level ≲ **490 cases / ≲ 250 deaths** per week and still falling. Requires North Kivu to break
  *and* Ituri to keep declining.
* `reacceleration` — a **substantial upward change**: weekly cases at the horizon above ~**700** (≥ +19% on
  the anchor week and a new outbreak record, above W33's 640), or two consecutive weeks each ≥ +12%;
  equivalently North Kivu sustained ≥ 350/week, a Sud Ubangi or Bas-Uélé breakout, an eighth province, or
  (for deaths) ≥ ~355/week.

**Central mixture projection, as a sanity check.** Apportioning W37's ~590 by observed shares (Ituri 288,
North Kivu 264, Haut-Uélé 30, other 9 – wait, 288+264+30+9 = 591) and applying plausible weekly factors:

* *Central* — Ituri ×0.87 (WHO-corroborated decline, but seven zones with renewed transmission),
  North Kivu ×1.28 (surging, but throttled by 140 samples/day and 220 beds), Haut-Uélé ×1.00, other ×1.3
  → 251 + 338 + 30 + 12 = **631**, ratio **1.07**: `continued_trend` at its upper edge. Iterating the same
  factors with mild deceleration in North Kivu gives **675** at +2, **724** at +3 and **771** at +4 — i.e.
  **the central path crosses into `reacceleration` between +2 and +3.**
* *Control-gain* — Ituri ×0.85, North Kivu ×1.00 (laboratory and bed ceilings bind), Haut-Uélé ×0.90
  → 245 + 264 + 27 + 10 = **546**, ratio **0.92**: `continued_trend` shading into `plateau`.
* *Breakout* — Ituri ×0.95, North Kivu ×1.50, Haut-Uélé ×1.20, other ×2 → 274 + 396 + 36 + 18 = **724**,
  ratio **1.23**: `reacceleration` already at +1.
* *Turn* — Ituri ×0.80, North Kivu ×0.80 → 230 + 211 + 27 + 9 = **477**, ratio **0.81**: `peak_decline`.

The four mixtures span **477–724 at +1 (ratio 0.81–1.23)**, centred **631**. That asymmetry — a central
path drifting up and a wide upper tail — is why `reacceleration` is the largest change bucket for cases at
every horizon this round.

### 4.7 DRC probabilities and their justification

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-20 | 8 | 0.52 | 0.17 | 0.11 | 0.20 | 0.48 |
| +2 | 2026-09-27 | 15 | 0.44 | 0.18 | 0.14 | 0.24 | 0.56 |
| +3 | 2026-10-04 | 22 | 0.39 | 0.16 | 0.19 | 0.26 | 0.61 |
| +4 | 2026-10-11 | 29 | 0.36 | 0.15 | 0.23 | 0.26 | 0.64 |

* **`any_substantial_change` is revised *up* at every horizon** (0.45→0.48, 0.53→0.56, 0.58→0.61,
  0.62→0.64). The reason is the instability of the mixture, not the level of the total. A flat national
  total built from Rt ≈ 0.65 and Rt ≈ 1.97 components of nearly equal size is a knife-edge; small changes
  in either force break it. Seven consecutive weeks inside a 516–640 band still argue for persistence,
  which is why `continued_trend` remains modal at +1 and +2.
* **`reacceleration` is raised to 0.20–0.26 from last round's 0.17–0.19 and is now the largest change
  bucket at every horizon.** The justification is concrete and multi-sourced: North Kivu +40.2%
  week-on-week and ×2.48 over two weeks (doubling 10.7 d); positivity 9.27% → 17.05% → **24.40%** on 19%
  fewer samples/day, reaching 33.1% on 9 September; census 254 → **342** on 220 beds (150.0%) with **no bed
  available at Butembo or Katwa** and 49% of patients outside ETCs; contact base +25% in six days; WHO's
  independent +47.4%/21 d and "highest incidence since the start of the outbreak"; strong resurgence named
  in **Katwa, Beni and Butembo**; NK ring coverage collapsed 91% → 64.6% with household decontamination at
  15.2% and community alerts at 38.6%; a **seventh province (Sud Ubangi) reached by long-range seeding on
  10 September**; and seven Ituri health zones (Bunia, Nizi, Mangala, Bambu, Komanda, Lita, Mandima) named
  by WHO as showing renewed or increasing transmission. It stops at 0.26 rather than going higher because
  a national week above 700 has never happened; because reported NK cases are capped near ~320/week by a
  ~140-samples/day laboratory ceiling at current positivity; and because Ituri, still 48.6% of incidence,
  is genuinely declining on WHO's own numbers.
* **`continued_trend` decays 0.52 → 0.36.** Holding *exactly* this configuration — two opposed
  Rt's of 0.65 and 1.97 in near-perfect balance — for four weeks is the single most likely outcome at +1
  but becomes progressively improbable. It is higher than the +4 figure would suggest at short lead
  because the trailing-7 has been pinned in a 586–600 band for five consecutive days.
* **`peak_decline` climbs 0.11 → 0.23 and is deliberately low at +1.** At 8 days it would require the curve
  to fall ≥12–20% in one week from a level it has just reached, with the growing province doubling every
  eleven days — hence 0.11, marginally below last round's 0.12. By +4 the supporting mechanisms are real:
  Ituri −18.3%/21 d with positivity 17.3% → 14.2% on more samples and a census falling on a growing bed
  base; Mongbwalu burning out; national WHO 21-day −5.3% and deaths −9.9%; points of entry back to 100%
  functional; contact follow-up 86–88%; Ituri IPC rings recovering 25.4% → 42.4%; Ituri bed base 978 →
  1,015; and — new this round — **ERVEBO reaching the epicentre, with frontline-worker vaccination starting
  at Bunia on 15 September and 3,000 doses deployed in Tshopo**. It is capped at 0.23 (below last round's
  0.27) because a national peak-and-sustained-decline now requires **North Kivu** to turn, and nothing in
  the North Kivu data — positivity, census, rings, alerts, contacts — is turning.
* **`plateau` runs 0.17 / 0.18 / 0.16 / 0.15.** It is the home of the "North Kivu's laboratory and bed
  ceilings bind, Ituri's decline continues, and the national curve is simply pinned at ~590" scenario —
  close to the control-gain mixture (546, ratio 0.92). It peaks at +2, when two consecutive flat weeks are
  most plausible given W37 has already delivered one, then eases because a genuinely flat reading only
  survives if neither side wins, which becomes less likely with time.
* Non-monotonicity is permitted and used: `continued_trend` falls, `peak_decline` rises, `plateau` rises
  then eases, and `reacceleration` rises then flattens at +4 as mass migrates to `peak_decline`.

**Deaths** — same direction, damped and lagged; every death regime-change probability is strictly below the
case one at the same horizon, as the case-to-death lag requires.

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-20 | 8 | 0.57 | 0.14 | 0.09 | 0.20 | 0.43 |
| +2 | 2026-09-27 | 15 | 0.49 | 0.16 | 0.13 | 0.22 | 0.51 |
| +3 | 2026-10-04 | 22 | 0.43 | 0.15 | 0.18 | 0.24 | 0.57 |
| +4 | 2026-10-11 | 29 | 0.39 | 0.14 | 0.23 | 0.24 | 0.61 |

`any_substantial_change` is below cases at every horizon (0.43<0.48, 0.51<0.56, 0.57<0.61, 0.61<0.64).

* **`continued_trend` is more strongly modal than for cases at +1 (0.57 vs 0.52)** because the death series
  has a shorter memory of direction change and a high one-week persistence base rate: it has just made one
  step (264–277 → 300–303) and single steps in this series have reverted before (W36's 276 followed W35's
  270 after W34's 302).
* **`reacceleration` (0.20–0.24) outranks `peak_decline` until +4.** Four death-specific forces push up.
  (i) **The lag.** Cases stepped up 13.6% in W36 and held; deaths follow by 1–3 weeks, so W38–W40 deaths
  mechanically inherit that step whatever transmission does now. (ii) **The lethality mix is shifting hard
  toward the deadliest province.** North Kivu's provincial CFR is 63.1–65.4% against Ituri's 45.3–45.6%
  and the national 48.2–48.4%, and NK's share of national incidence has gone 20.9% → 32.5% → **44.7%**,
  exceeding half the day's cases on 10 and 11 September. (iii) **North Kivu's clinical system is failing:**
  150.0% bed occupancy, no bed at Butembo or Katwa, 49% of patients outside ETCs, three unhonoured
  ambulance calls, facility IPC scores at 32.3%. Intra-CTE deaths are already +46.3% week-on-week.
  (iv) **Ascertainment suppression is reversing upward** — Ituri swab coverage 58.6% → 66.7%, so more
  community deaths are being confirmed.
* **Countervailing, and why `peak_decline` reaches 0.23 at +4:** WHO's independent 21-day death figures are
  **−9.9% nationally and −18.3% in Ituri (671 → 548)**; the 3- and 4-week Rt proxies are 0.99 and 0.90;
  community deaths are flat in level (171 → 170) and their share fell 76.0% → 68.3%; Ituri death alerts
  fell 96.2 → 88.7/day; recoveries rose to 27.0/day; Ituri's census is falling on a growing bed base; the
  crude CFR is flat at 48.26%; and vaccination has reached the epicentre. If cases turn at +1/+2, deaths
  follow at +3/+4 — which is why `peak_decline` catches `reacceleration` at +4.
* **`plateau` runs 0.14 / 0.16 / 0.15 / 0.14** — the "deaths settle at 290–310 while cases move" reading,
  which is a coherent and fairly likely landing point given the offsetting composition.
* **A note on what would *not* count.** A reallocation of the 408 unallocated Ituri treatment-centre deaths
  by health zone is an attribution exercise *inside* a total already counted nationally; it is an artifact,
  not a regime change, and I have not priced it into `reacceleration`. What *is* priced is a genuine
  swab-coverage catch-up on the bodies still passing unswabbed (three of five intercepted at Ituri points
  of control on 12 September).

---

## 5. Uganda — anchor and read

**Anchor:** 2026-07-28 — **20 cumulative confirmed cases, 2 confirmed deaths**
(`numerical_data_uganda_cases.csv` last row; `numerical_data_uganda_numerical_values.csv` row 3). The daily
case file is unchanged for an **eighth** consecutive round and the cross-section is **frozen for a third**
(no new row, no changed cell). Standing values: `active_contacts_under_follow_up` **0**;
`contacts_completed_21_day_follow_up` **821** of `contacts_listed_all_time` **831**; `current_admissions`
**0**; `recoveries` **18**; `cumulative_deaths` **2** (18 + 2 = 20, every case resolved);
`alerts_verified` 594 of 604; `travellers_screened` 5,465; `imported_cases` 15, `local_cases` 5;
`total_persons_tested` 3,525 → cumulative positivity 20/3,525 = **0.567%**.

Arithmetic: last new confirmed case **2026-06-21** (cumulative 19 → 20). From 2026-06-22 to forecast_date
2026-09-15 is **86 days = 12.3 weeks** of consecutive zero days (9 days in June + 31 July + 31 August +
15 September). Weekly incidence has been 0 for twelve consecutive weeks, so no ratio, no r, Rt undefined
in the reported data. The second confirmed death dates to 2026-05-28, **110 days = 15.7 weeks** before
forecast_date.

**Status: formally ended.** MoH declaration 2026-07-28; `spread_summary.json` `status: "ended"`; and
**WHO external situation report 17 (data 6 September) lists Uganda's outbreak status as `ended`**, with no
new confirmed case or death in the last seven days and cumulative totals unchanged at 20 confirmed cases
and 2 confirmed deaths plus 1 probable case and 1 probable death (21 cases, 3 deaths, CFR 14.3%). WHO
"continues to assess the risk of spread to countries sharing land borders with the Democratic Republic of
the Congo as high". The salient regime change is therefore `reacceleration` = a **re-introduction that
seeds renewed sustained transmission**.

### 5.1 Balance of forces — the corridor risk has changed address

*Upward:*
* **The DRC source epidemic is 9.0% larger than at the last anchor** (7,200 vs 6,604 cumulative) and
  **6.9x** its size on the date of Uganda's last case (1,048 on 21 Jun).
* **North Kivu is now the accelerating province, and North Kivu feeds the Beni–Kasindi corridor into
  western Uganda (Bwera/Kasese)** — one of the four routes WHO named explicitly (alongside
  Ariwara–Aru–Mahagi, Bunia–Nizi–Mahagi and Bunia–Tchomia/Lake Albert). **Beni itself is named by WHO
  report 17 among the zones in strong resurgence and its last confirmed case is 2026-09-12.** NK grew
  +40%/week, WHO +47.4%/21 d, positivity 24.4%.
* **Tchomia — the Lake Albert health zone directly opposite Uganda — has accelerated.** Cumulative
  confirmed cases 57 (30 Aug) → 60 (3 Sep) → 62 (7 Sep) → 65 (10 Sep) → **68 (11 Sep)**, last confirmed
  case **2026-09-12**: roughly **7 cases in the week to 12 September against 3 in W36 and 2 in W35**.
  Tchomia hosts the jointly run Kasenyi laboratory, and on 12 September **three of five bodies intercepted
  at Ituri points of control (three of them at Kasenyi, two in Mahagi) passed with no swab document.**
* **Long-range seeding is demonstrably possible**: Sud Ubangi became the seventh province on 10 September
  via a case traced through Kabondo (Tshopo), hundreds of kilometres from the epicentre.
* Traveller volumes at DRC points of entry remain enormous: 180,107–270,138 per day over 7–12 September.
* Uganda's own post-closure surveillance is **not re-reported in repo after 28 July**, so the observed zero
  may be partly stale rather than genuinely observed.

*Downward:*
* **Twelve consecutive weeks (86 days) with zero confirmed cases** despite a source epidemic that has
  grown 6.9x.
* **DRC-side border control has been restored**, reversing last round's single strongest upward argument:
  **all strategic points of entry and control functional (100%) on 7, 9, 10, 11 and 12 September** against
  1 of 11 last round; reporting completeness 71.1% → **90.6%**; screening 97.6–98.5%; handwashing
  97.4–99.1%; and the strike narrowed from eight points of control to **one (Nzebi) by 12 September**.
* **The West Nile corridor is quiet and getting quieter**: **Mahagi's last confirmed case remains
  2026-07-27 and its status is now `silent`** (47 days, past the 42-day norm); **Ariwara unchanged at
  2026-08-17** (26 days); **Aru unchanged at 2026-08-28** (15 days). WHO report 17 names Adja, Kambala and
  Mahagi among the nine health zones nationally with no confirmed case in the 21 days to 6 September.
* **Ituri as a whole is declining** (−18.3% over 21 days; positivity 17.3% → 14.2%).
* Uganda holds zero active contacts, zero admissions, all 20 cases resolved, cumulative positivity 0.567%,
  two mobile laboratories at Bwera and Arua, a finalised national response plan and rapid risk assessment,
  activated PHEOC and regional EOCs (Fort Portal, Arua, Yumbe, KCCA, Kabale, Hoima) and activated National
  and District Task Forces across 31 high-risk districts (26 very high risk, 18 high risk).

**Explicit hazard arithmetic.** Detected-importation hazard held at **λ ≈ 0.07/week**, unchanged from last
round: the source epidemic is larger and the two Uganda-facing corridors (Beni–Kasindi and Lake
Albert/Tchomia) are both now active, but this is offset by fully restored DRC-side screening, a quiet West
Nile corridor with Mahagi gone silent, a declining Ituri and another zero week. (For reference: two
detected introductions in the ~5.3 weeks from 15 May to 21 June would give 0.38/week; pooling all 17.6
weeks from 15 May to forecast_date gives 2/17.6 = 0.11/week; a Poisson upper bound on 0 events in 12.3
weeks alone still admits ~0.24/week at 95%. This remains the least well-constrained number in the
forecast.)

Time from forecast_date to horizons: 5, 12, 19, 26 days = 0.714, 1.714, 2.714, 3.714 weeks.
P(≥1 detected importation) = 1 − exp(−0.07w) = **0.0488, 0.1131, 0.1730, 0.2289**.

* `reacceleration` = P(importation) × P(seeds sustained transmission *visible in the reported series* by the
  horizon), discounting at short lead for incubation plus confirmation of a *secondary* case: factors
  ≈ 0.10, 0.25, 0.35, 0.42 → 0.0049, 0.0283, 0.0606, 0.0961; plus ~0.004 for an already-circulating
  undetected chain (small — 42 days complete, 3,525 tested, no positive — but the in-repo Ugandan series is
  seven weeks stale) → **0.01, 0.03, 0.06, 0.10** (0.01 held as a floor).
* `plateau` = an isolated re-introduced case reported without onward growth — a level shift off zero
  netting to near-zero change ≈ P(importation) × P(no sustained spread) × 0.7, the 0.7 allowing for
  weekly-snapshot reporting lag, for a Congolese case detected at the border being attributed to DRC, and
  for Uganda's frozen in-repo series → 0.0488×0.90×0.7 = 0.031; 0.1131×0.75×0.7 = 0.059;
  0.1730×0.65×0.7 = 0.079; 0.2289×0.58×0.7 = 0.093 → **0.03, 0.06, 0.08, 0.09**.
* `peak_decline` = a small flare that has already peaked and is receding at the horizon, requiring both a
  flare and its resolution ≈ **0.01, 0.01, 0.02, 0.02**.
* A formal end-of-outbreak declaration is **not** a regime change in the incidence curve and is excluded
  (it has already happened, and WHO has now hardened Uganda's status from `controlled` to `ended`).

### 5.2 Uganda probabilities

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-20 | 54 | 0.95 | 0.03 | 0.01 | 0.01 | 0.05 |
| +2 | 2026-09-27 | 61 | 0.90 | 0.06 | 0.01 | 0.03 | 0.10 |
| +3 | 2026-10-04 | 68 | 0.84 | 0.08 | 0.02 | 0.06 | 0.16 |
| +4 | 2026-10-11 | 75 | 0.79 | 0.09 | 0.02 | 0.10 | 0.21 |

Essentially unchanged from last round (0.05, 0.10, 0.17, 0.21 → 0.05, 0.10, 0.16, 0.21), reflecting a
genuine offset rather than an absence of news: the Beni–Kasindi corridor province is accelerating and
Tchomia has more than doubled its weekly drip, but DRC-side border screening has gone from 9% to 100%
functional, Mahagi is now formally silent and Ituri is declining.

**Deaths** (a change requires a *new* death in a country whose last confirmed death was 2026-05-28, 15.7
weeks before forecast_date; Uganda's own case fatality among confirmed cases is 2/20 = 10%, though DRC's
current 48.26% — and North Kivu's 63–65% — means an imported late-presenting case could well be fatal, so a
death change is strictly rarer and later than a case change)

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-20 | 54 | 0.97 | 0.01 | 0.01 | 0.01 | 0.03 |
| +2 | 2026-09-27 | 61 | 0.95 | 0.02 | 0.01 | 0.02 | 0.05 |
| +3 | 2026-10-04 | 68 | 0.92 | 0.03 | 0.01 | 0.04 | 0.08 |
| +4 | 2026-10-11 | 75 | 0.90 | 0.03 | 0.01 | 0.06 | 0.10 |

---

## 6. Leading indicators to watch (would revise these numbers fastest)

1. **North Kivu positivity against North Kivu sample volume — the single most important series.**
   143 of 586 (24.40%) on 7–10 September against 81 of 475 (17.05%) on 2–4 September and 101 of 1,089
   (9.27%) on 25–30 August, on falling volume. **Two more days above 30% on ≥150 samples/day would push
   `reacceleration` above 0.30 at +2/+3;** a fall below ~15% would move that mass to `plateau`.
2. **Whether the North Kivu laboratory scales up.** At ~140 samples/day and 31–33% positivity the reported
   NK ceiling is ~320 cases/week. Any laboratory expansion (four refrigerators went to Isiro and Wamba on
   7 September) would release that cap and could produce a *reported* jump that is really a detection
   catch-up, not new transmission. Conversely, a flat reported NK week on a flat sample count should be
   read as a ceiling, not as control.
3. **Whether North Kivu weekly confirmations break 350.** NK ran 108 in W35, ~191 in W36 and ~268 in W37.
   Two consecutive weeks ≥350 would take the national total out of its seven-week band and make
   `reacceleration` modal at +2/+3.
4. **North Kivu's bed census against its 220 beds.** 254 → 287 → 291 → 311 → 317 → **342 (150.0%)**, with
   no bed at Butembo or Katwa and 49% of patients outside treatment centres. New beds at Musienene or
   Mangala would both relieve mortality and raise detection; continued over-saturation at 150% is the
   clearest driver of both further spread and rising intra-CTE deaths.
5. **Whether Ituri's decline holds.** 51.67 → 41.67 cases/day; positivity 17.33% → 14.15% on 306
   samples/day; census 48.4% → 46.9% on a base growing 978 → 1,015. But WHO names **Bunia, Nizi, Mangala,
   Bambu, Komanda, Lita and Mandima** as renewed or increasing. Two more weeks below ~12% positivity on
   ≥300 samples/day would raise `peak_decline` above 0.30 even with North Kivu surging.
6. **Vaccination reaching the epicentre.** Frontline-worker (PPL) vaccination was to **start at Bunia on
   15 September 2026**, vaccinator training having ended on 12 September; Tshopo is at 2,153 of 11,703
   targeted with 3,000 doses deployed; Buta remains suspended for ERVEBO stockout. **Confirmation that
   Bunia actually started, an extension to North Kivu, or any move from frontline-worker to ring
   vaccination would raise `peak_decline` materially at +3/+4.**
7. **North Kivu ring coverage and community engagement.** Rings 91.2% → 64.6%; household decontamination
   15.2%; community alerts 38.6% of the 450 expected; 21% of targeted people engaged; teams still not
   activated at Katwa, Biena, Masereka, Kyondo. A recovery above ~85% sustained would be the first real
   control gain in the new epicentre.
8. **Ituri swab coverage and the community-death share.** Coverage 58.6% → 66.7%; community share 76.0% →
   68.3%; three of five bodies intercepted at Ituri points of control passed unswabbed on 12 September.
   Rising coverage inflates reported deaths without more mortality — read a death step against the swab
   denominator before calling it a regime change.
9. **Sud Ubangi and Bas-Uélé.** Sud Ubangi reported **no alert data at all** on 10 and 11 September, so its
   true size is unknown; Bas-Uélé still has neither a treatment/transit centre nor an ambulance. A cluster
   in either — or an eighth province — is a step change.
10. **The points-of-entry strike.** Narrowed to a single point (Nzebi) by 12 September after peaking at
    eight in early September. Re-widening would be both a transmission and a cross-border-detection risk.
11. **Haut-Uélé.** +14.0% over 21 days per WHO, contact follow-up 67.7–86.3% and 70.7% on 12 September,
    point-of-entry completeness 54.5% with five crossings failing to report, triage units at 26.7%. Its
    reported flatness (4.50 → 4.33/day) is the least trustworthy series in the country.
12. **South Kivu.** No confirmed case since 29 May and named by WHO as the only affected province without
    active transmission, yet its isolation census stands at 16–17 of 25 beds (64–68%) and it reported
    nothing at all for 10 September.
13. **The next WHO weekly.** Report 17 (data 6 September) cross-validates the series exactly on four
    quantities but is six days behind the anchor and **predates the whole of W37**. Report 18 (data
    13 September) is the best available independent check on the W37 plateau and the North Kivu surge.
14. **Uganda:** whether Tchomia's accelerating drip reaches Kasenyi/Bwera/Arua; whether the resurgent
    Beni–Kasindi corridor produces a Ugandan alert; any positive among cross-border truck drivers; whether
    Aru, Ariwara or Mahagi resume; and whether the Ugandan files unfreeze past 28 July.

## 7. Key uncertainties

* **The dominant uncertainty is no longer "is the national curve rising or falling" but "which of two
  opposed provincial epidemics wins".** Ituri (Rt proxy 0.65 weekly, 0.87 on WHO's 21 days) and North Kivu
  (Rt proxy 1.97 weekly, 1.30 on WHO's 21 days) are of nearly equal size. Almost any continuation gives a
  rising national curve within two to three weeks; almost any North Kivu break gives a falling one. The
  national plateau is a coincidence, and I have priced it as such.
* **North Kivu's reported growth may be capped by detection, not by transmission.** ~140 samples/day at
  31–33% positivity caps reported NK at roughly 320/week. This is the single largest artifact risk in the
  forecast and it works *downward* on the reported curve: a flat reported week would then be a testing
  ceiling, not control. Readers should weight this explicitly before interpreting a `plateau` outcome.
* **Ituri's decline could be partly under-detection.** IPC inputs out of stock at Mandima and Nizi,
  decontamination teams insufficient at four zones, mobility lacking at four more, only 42–52% of organised
  patient transfers completed, and seven of its health zones named by WHO as showing renewed or increasing
  transmission. The countervailing evidence — positivity falling on *more* samples, a census falling on a
  *growing* bed base, death alerts falling — is what makes me treat the decline as substantially real.
* **The anchor trajectory has been redefined again** (growth → plateau → decline → plateau-with-tilt →
  **plateau-with-handover**). Each redefinition has been forced by the data, but it means this round's
  `continued_trend` is not the same object as last round's, and the `plateau`/`continued_trend` boundary is
  necessarily fine when the current regime is itself flat. I have resolved it by requiring `plateau` to
  involve the *driver* (North Kivu growth) stopping, not merely the total holding still.
* **Calibration note.** Last round's central call — that the W36 rise was real, localised and compositional
  and that the curve would stay inside its band — was correct: W36 landed at 586 against a projection of
  574, and W37 held. The call that has needed revision is the *attribution*: I described North Kivu as the
  emerging driver at +77%/week and it has continued at +40%/week for a second week while Ituri turned down
  faster than expected. I have accordingly moved probability from `peak_decline` to `reacceleration`, and
  I note the risk of over-extrapolating a two-week exponential in a single province.
* **W37 is a six-day week.** Its 587 rests on a Sunday projection with factor 0.8722 from six Sundays
  ranging 0.700–1.052. The direction is robust (ratios 1.00–1.06 across the plausible range) and is
  corroborated by observation-only rolling windows, but the magnitude is not.
* **The anchor's last two rows come from PDF fallback parses**, one of which produced a nonsense recovered
  value. Cases and deaths reconcile exactly to the narrative daily counts on both days, so I treat them as
  sound, but the series has a history of column shifts and four hand repairs in the last eight weeks.
* **Generation-time convention.** Tg = 14 d is a convention; with Tg = 12 d the 2-week case Rt proxy is
  exp(0.009209×12) = 1.12 and with Tg = 16 d it is 1.16; the North Kivu weekly proxy ranges 1.78 (Tg=12) to
  2.17 (Tg=16) and Ituri's 0.69 to 0.61. The qualitative read — national Rt at or just above 1, North Kivu
  well above 1, Ituri well below 1 — is robust across that range.
* **Uganda's inclusion is a judgement call** — formally closed, `status: "ended"` in both the repo record
  and now in WHO report 17, past 42 days, files frozen for an eighth round with no new information at all.
  Its hazard is estimated from two events with a twelve-week zero streak, so the anchor may be stale rather
  than genuinely zero-incidence; these remain the least well-constrained figures in the forecast.
* **Insecurity remains two-sided**: the Avakubi crossing has been non-functional for security reasons
  throughout, armed clashes and displacement continue in eastern DRC, and resistance to safe burial and
  decontamination is reported at Bunia, Nizi, Nia-Nia, Aru, Bambu, Komanda, Mambasa and Rwampara. It
  sustains transmission while suppressing reported counts, so a deterioration could move the reported curve
  either way.

## 8. Self-check

* `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. OK
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact):
  DRC cases 0.17+0.11+0.20=0.48, 0.18+0.14+0.24=0.56, 0.16+0.19+0.26=0.61, 0.15+0.23+0.26=0.64;
  DRC deaths 0.14+0.09+0.20=0.43, 0.16+0.13+0.22=0.51, 0.15+0.18+0.24=0.57, 0.14+0.23+0.24=0.61;
  Uganda cases 0.03+0.01+0.01=0.05, 0.06+0.01+0.03=0.10, 0.08+0.02+0.06=0.16, 0.09+0.02+0.10=0.21;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.02=0.05, 0.03+0.01+0.04=0.08, 0.03+0.01+0.06=0.10. OK
* All probabilities in [0.01, 0.97]; no 0.00 and no 1.00. OK
* Death regime-change probability <= case regime-change probability at every horizon:
  DRC 0.43<0.48, 0.51<0.56, 0.57<0.61, 0.61<0.64; Uganda 0.03<0.05, 0.05<0.10, 0.08<0.16, 0.10<0.21. OK
* Each cell is an endpoint comparison versus the anchor (plateau-with-handover) trajectory; no
  monotonicity imposed across horizons (DRC `continued_trend` falls, `peak_decline` rises, `plateau` rises
  then eases, `reacceleration` rises then flattens). OK
* 40 rows per country, 80 rows total plus header; header matches
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`. OK
* Horizon dates verified as Sundays (WHO weeklies 07-05, 07-12, 07-19, 07-26, 08-02, **08-09**, 08-16,
  08-23, 08-30 and **09-06** are ten consecutive Sundays), so 09-13, 09-20, 09-27, 10-04 and 10-11 are
  Sundays and 2026-09-12 is a Saturday. **The Sunday 2026-09-13 precedes forecast_date 2026-09-15 (a
  Tuesday) and is correctly excluded as a horizon**, so the horizons are 09-20, 09-27, 10-04 and 10-11. OK
* `days_from_anchor`: DRC 8/15/22/29 from 2026-09-12; Uganda 54/61/68/75 from 2026-07-28
  (2026-07-28 → 2026-09-20 = 3 + 31 + 20 = 54). OK
* Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/*.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/context-summaries/screened_reports.json`, `data/npi-summaries/npi_summary.json`,
  `data/pharma-summaries/pharma_summary.json`, or (where explicitly labelled) the prior in-repo companion
  `reasoning/2026-09-08_turning-point-forecast.md`. OK
