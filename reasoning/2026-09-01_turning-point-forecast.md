# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak (DRC; Uganda post-closure)

**forecast_date:** 2026-09-01 (from run context; no clock available)
**Output CSV:** `forecasts/turning_points/2026-09-01.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** `reasoning/2026-08-25_turning-point-forecast.md` — used as a prior and explicitly revised, not copied.
**Round:** sixth (previous rounds 2026-07-28, 08-04, 08-11, 08-18, 08-25).

This forecast estimates the **probability that the shape of the reported curve changes** at four
point-in-time weekly snapshots. It is a regime classification, not a count forecast, and says nothing
about the level of cases/deaths, spillover risk or under-ascertainment.

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC cumulative confirmed cases/deaths/recoveries, daily, 2026-05-14 → last row labelled **2026-08-30**; isolation column |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data GitHub series, clean to **2026-08-28** = 5,945/2,862/1,327; INSP fallback for 08-23, 08-27, 08-29, 08-30) and the per-day fallback register that diagnoses this round's column shifts |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (unchanged for a sixth round) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda cross-section at 2026-07-21 and **2026-07-28** — **fully frozen this round** (no new row, no changed cell) |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register (checked; no effect this round) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 755-763, INSP narrative quoted SitRep-by-SitRep through **N°108, data 30 Aug**), Uganda (3429-3437), France (12095), Germany (14483), Tchomia (10723-10731), Aru (7784-7789), Ariwara (13480-13485), Mahagi (13824-13829) |
| `data/context-summaries/context_summary.json` | Data-quality record (4097), alert/contact-tracing record (4821), point-of-entry record (5365), Ituri IPC record (1022), laboratory record (7210), treatment-capacity record (11453), safe-burial/community record (11947), strike record (13608), risk assessment (9509), Tshopo/Haut-Uélé/Bas-Uélé provincial records (21985/21111/23305) |
| `data/npi-summaries/npi_summary.json` | Alert-management record (618), contact-follow-up record (1400), safe-burial record (2063), **laboratory throughput record (2676, daily to 30 Aug — richer than the context file, which stops at 25 Aug)**, treatment-capacity records (3652, 4555) |
| `data/pharma-summaries/pharma_summary.json` | **Vaccination record (5814-5823, new and decisive for the qualitative read)**, treatment-capacity records (992, 1780), PARTNERS/EBO-PEP records (4056, 4273) |
| `data/context-summaries/screened_reports.json` | Report calendar; confirms 2026-08-29 and 2026-08-30 INSP decks screened on 2026-09-01 and **no WHO weekly newer than report 14 (data 16 Aug)** |

**Authority rule applied.** INSP (national MoH institute) daily situation reports are authoritative; WHO
AFRO weeklies are authoritative but **stale this round** (newest is report 14, data as of 2026-08-16 — no
report 15 appears in `screened_reports.json`); Africa CDC executive briefs are corroboration only. All
weekly incidence below is built from the **single INSP national cumulative reporting-day series**. No
WHO-weekly figure is mixed with a daily figure inside any ratio. WHO's cross-validation of that series
(report 14: 1,759 cases / 941 deaths over 27 Jul–16 Aug, reproduced exactly by the repaired series) was
established last round and is unchanged; it still anchors the series' credibility, but the two most
recent weeks rest on INSP alone.

**Reporting calendar.** WHO AFRO weeklies in this outbreak are dated 2026-07-05, 07-12, 07-19, 07-26,
08-02 and 08-16 — all Sundays; week-endings are Sundays. 2026-08-30 is a Sunday and is the anchor date;
forecast_date 2026-09-01 is a Tuesday, so the four weekly week-endings on/after forecast_date are
**2026-09-06, 2026-09-13, 2026-09-20, 2026-09-27**. ISO weeks used below: W31 = 27 Jul–2 Aug,
W32 = 3–9 Aug, W33 = 10–16 Aug, W34 = 17–23 Aug, **W35 = 24–30 Aug**.

---

## 2. CSV repair: how the shifted rows were handled this round

The GitHub-sourced series is clean and complete through **2026-08-28** (metadata `latest_date`
2026-08-28, cases 5,945, deaths 2,862, recovered 1,327). Four rows come from the INSP PDF fallback and
are column-shifted, exactly as in previous rounds. All are repaired against the **monotone cumulative
series** and against the INSP narrative reproduced verbatim in `spread_summary.json` (which quotes each
SitRep by number, its daily new-case count and its community/intra-CTE death split).

| CSV row | CSV cells (cases / deaths / recovered) | Diagnosis | Value used |
|---|---|---|---|
| 2026-08-23 | **2,680** / blank / 1,215 | 2,680 sits in the cases column but continues the **death** series (2,642 + 38 = the 16 community + 22 intra-CTE deaths of SitRep N°101). The 23 Aug case total is absent | narrative N°101: **5,584 / 2,680**; recoveries 1,215 genuine |
| 2026-08-27 | **2,824** / blank / 1,318 | Same transposition: 2,786 + 38 (23 community + 15 intra-CTE, N°105) = 2,824 | narrative N°105: **5,863 / 2,824** (69 new cases = Ituri 43 + NK 13 + HU 11 + Tshopo 2) |
| 2026-08-29 | **2,911** / blank / 1,366 | 2,862 + 49 (41 community + 8 intra-CTE, N°107) = 2,911 | narrative N°107: **6,041 / 2,911** (96 new = Ituri 61 + NK 28 + HU 7) |
| 2026-08-30 | **39** / blank / **6,100** | 6,100 is in the recovered column but is impossible as recoveries (1,366 the day before) and continues the **case** series; 39 is the day's **new deaths** (19 community + 20 intra-CTE, N°108), giving 2,911 + 39 = 2,950 | narrative N°108: **6,100 / 2,950**, CFR 48.4% |
| 2026-08-25 | 5,713 / **2,755** / 1,269 | The grid's death cell conflicts with the narrative. INSP N°103 reports 57 new cases (34+18+5) and 29 new deaths (11 community + 18 intra-CTE): 2,715 + 29 = **2,744**, and 2,744 + 42 (N°104's 35+7) = 2,786 on 26 Aug, which reconciles exactly. 2,755 reconciles with neither neighbour | **2,744** used; the ±11 discrepancy is interior to W35 and does not touch any weekly total (week endpoints are 23 and 30 Aug). The data-quality record independently flags the 25 Aug deck as internally inconsistent (key messages repeat the previous day's 5,656/2,715) |

### 2.1 Repaired reporting-day series, 22–30 August (cumulative cases / cumulative deaths)

22 Aug 5,514/2,642 · 23 Aug 5,584/2,680 · 24 Aug 5,656/2,715 · 25 Aug 5,713/2,744 · 26 Aug 5,794/2,786 ·
27 Aug 5,863/2,824 · 28 Aug 5,945/2,862 · 29 Aug 6,041/2,911 · **30 Aug 6,100/2,950**.

Published daily new confirmations 24–30 Aug: **72, 57, 81, 69, 82, 96, 59**. Published daily confirmed
deaths 24–30 Aug: **35, 29, 42, 38, 38, 49, 39**.

### 2.2 W35 is backfill-clean — an unusually strong reconciliation

* Cases: 72+57+81+69+82+96+59 = **516**, and 6,100 − 5,584 = **516**. Exact.
* Deaths: 35+29+42+38+38+49+39 = **270**, and 2,950 − 2,680 = **270**. Exact.
* Provincial sums also close exactly: Ituri 61+34+52+43+66+61+44 = **361**; North Kivu 7+18+22+13+12+28+8
  = **108**; Haut-Uélé 3+5+5+11+4+7+6 = **41**; Tshopo 0+0+2+2+0+0+0 = **4**; Bas Uélé 1+0+0+0+0+0+1 =
  **2**; total 516. ✓
* W34 for comparison: daily sum 84+103+81+85+83+55+70 = 561 against a cumulative difference of
  5,584 − 5,021 = **563** — the +2 being the two documented single-case reconciliations (Tshopo 19 Aug,
  Haut-Uélé 22 Aug). Deaths: 42+56+40+41+49+36+38 = **302** = 2,680 − 2,378. ✓

**There is no reconciliation batch anywhere in W34 or W35.** The 22 July harmonisation (+272 cases /
+174 deaths, WHO weekly 11) still sets the W30 baseline and nothing else. The W34→W35 comparison that
carries this round's entire weight is therefore free of the backfill confound that ruined earlier
comparisons — and, unlike last round, **W35 is a complete seven-day week requiring no projection.**

---

## 3. Countries included / excluded

**Included:**

* **DRC** — `status: active`, last confirmed case **2026-08-30**, six affected provinces (Ituri, North
  Kivu, Haut-Uélé, Tshopo, South Kivu, Bas Uélé) and **60 of 151 health zones (39.7%)**, 246 of 3,104
  health areas. Three new health zones early in W35 (**Ganga**, Bas Uélé, 24 Aug; **Biena** and
  **Manguredjipa**, North Kivu, 26 Aug), then **no new health zone on 27, 28, 29 or 30 August** — the
  first four-day pause in geographic expansion of the outbreak. The primary object of this forecast.
* **Uganda** — **formally closed** (MoH declaration 2026-07-28; `spread_summary.json` gives
  `status: "ended"`, last confirmed case 2026-06-21; WHO weekly 12 records the full 42 days elapsed).
  A strict reading of the inclusion rule ("not formally closed") would exclude it. I retain it, flagging
  the tension, because (i) the launching brief asks for DRC "and cross-border Uganda"; (ii) WHO (16 Aug)
  still assesses cross-border spread risk as elevated; and (iii) five previous rounds carried Uganda rows
  and comparability is requested. Its regime question is well posed as **P(renewed sustained
  transmission)** and its probabilities are set accordingly low.

**Excluded (and why):**

* **France** — single imported case (physician, confirmed 2026-06-24), `status: "ended"`, no secondary
  transmission.
* **Germany** — single US humanitarian worker infected in Bunia and medevaced to Frankfurt University
  Hospital's high-level isolation unit; record still carries `status: "active"` only because no
  onset/confirmation date is recorded (`first_case_date` and `last_confirmed_case_date` both `null`).
  This is a **single imported case with no local transmission** and no numerical series; excluded under
  the inclusion rule, as last round.
* **South Sudan, Kenya** — preparedness/at-risk only, no confirmed case.
* Bas Uélé, Tshopo, Ituri etc. are DRC provinces, not countries, and add no forecast row.

---

## 4. DRC — anchor and growth arithmetic

**Anchor:** 2026-08-30 — **6,100 cumulative confirmed cases, 2,950 cumulative confirmed deaths**
(crude case fatality 2,950/6,100 = **48.36%**).

### 4.1 Weekly (Mon–Sun) confirmed cases

| ISO week | Dates | Cases | WoW ratio |
|---|---|---|---|
| W30 | 20–26 Jul | 2,990 − 2,423 = **567** (backfill-adjusted) | 1.233 |
| W31 | 27 Jul–2 Aug | 3,802 − 3,262 = **540** | 0.952 |
| W32 | 3–9 Aug | 4,381 − 3,802 = **579** | 1.072 |
| W33 | 10–16 Aug | 5,021 − 4,381 = **640** | 1.105 |
| W34 | 17–23 Aug | 5,584 − 5,021 = **563** | **0.880** |
| **W35** | **24–30 Aug (complete)** | **6,100 − 5,584 = 516** | **0.917** |

*Last round's W34 central projection was 580 (range 559–601) from six observed days; the completed week
came in at **563**, inside the range and below the central estimate. The prior round's modal
`continued_trend` call for the 2026-08-30 horizon (weekly ratio 0.88–1.05, band 480–660) verified:
W35 = 516, ratio 0.917.*

**Rolling non-overlapping 7-day windows (ISO-alignment-free):**
Aug 9–15 = 4,945 − 4,294 = **651** · Aug 16–22 = 5,514 − 4,945 = **569** · Aug 23–29 = 6,041 − 5,514 =
**527**. Ratios 569/651 = **0.874**, 527/569 = **0.926**. The rolling and ISO reads agree.

**Growth arithmetic, cases** (r from ln(ratio)/n days; Rt proxy = exp(r × Tg), Tg = 14 d)
* 1 week (563 → 516): ratio 0.9165; ln = −0.08718; r = **−0.01245/day**; halving 0.6931/0.01245 =
  **55.7 d**; **Rt proxy = exp(−0.17435) = 0.84**.
* 2 weeks (640 → 516): ratio 0.80625; ln = −0.21536; r = **−0.01538/day**; halving **45.1 d**;
  **Rt proxy = 0.81**.
* 3 weeks (579 → 516): ratio 0.89119; ln = −0.11520; r = **−0.00549/day**; **Rt proxy = 0.93**.
* 4 weeks (540 → 516): ratio 0.95556; ln = −0.04546; r = **−0.00162/day**; **Rt proxy = 0.98**.
* Daily mean: W33 640/7 = **91.4/day** → W34 563/7 = **80.4/day** → W35 516/7 = **73.7/day**
  (−12.0% then −8.3%).

**Read: the curve is now in an established, two-week-old decline of roughly 8–12% per week.** This is a
genuine regime change from the five-week 540–640 shelf, and it is the second consecutive week of decline
in both metrics — a first for this outbreak. The 1- and 2-week Rt proxies are 0.84 and 0.81; the 3- and
4-week proxies (0.93, 0.98) are still close to 1, so on a monthly view the epidemic is only just off
flat. **The decline is real but shallow**: at 0.9/week it takes seven weeks to halve.

### 4.2 Provincial decomposition — the mixture has resolved downward

| Province | W33 | W34 | W35 | W34/W33 | W35/W34 |
|---|---|---|---|---|---|
| Ituri | 496 | 398 | **361** | 0.802 | **0.907** |
| North Kivu | 112 | 121 | **108** | 1.080 | **0.893** |
| Haut-Uélé | 28 | 41 | **41** | 1.464 | **1.000** |
| Tshopo | 4 | 0 | 4 | — | — |
| Bas Uélé | 1 | 1 | 2 | — | — |
| **Total** | **641** | **561** | **516** | 0.875 | **0.920** |

**This is the analytical crux of the round, and it reverses last round's crux.** Last round the flat
national curve was a *mixture* — a declining 84%-weight Ituri plus a periphery compounding at +72% to
+156% per 21 days (WHO, 16 Aug) — and that instability was the reason `continued_trend` decayed fast and
`reacceleration` held 0.14–0.16. In W35 **every major province is flat or falling**: Ituri −9.3%,
North Kivu −10.7% (its first fall), Haut-Uélé exactly flat. The periphery breakout that dominated the
16 August WHO analysis did not materialise into W35. Geographic expansion also stopped after 26 August
(60 health zones on each of 27, 28, 29, 30 Aug).

### 4.3 Weekly confirmed deaths

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W31 | 1,707 − 1,437 = **270** | 0.912 |
| W32 | 2,011 − 1,707 = **304** | 1.126 |
| W33 | 2,378 − 2,011 = **367** | 1.207 |
| W34 | 2,680 − 2,378 = **302** | **0.823** |
| **W35** | **2,950 − 2,680 = 270** | **0.894** |

**Rolling 7-day death windows:** Aug 9–15 = **365**; Aug 16–22 = **317**; Aug 23–29 = **269**.
Ratios 0.868, 0.849.

**Growth arithmetic, deaths**
* 1 week (302 → 270): ratio 0.89404; ln = −0.11201; r = **−0.01600/day**; halving **43.3 d**;
  **Rt proxy = exp(−0.22401) = 0.80**.
* 2 weeks (367 → 270): ratio 0.73569; ln = −0.30694; r = **−0.02192/day**; halving **31.6 d**;
  **Rt proxy = 0.74**.
* 3 weeks (304 → 270): ratio 0.88816; r = **−0.00565/day**; **Rt proxy = 0.92**.
* 4 weeks (270 → 270): ratio 1.000; r = **0.00000/day**; **Rt proxy = 1.00**.
* Daily mean: W33 52.4/day → W34 43.1/day → W35 **38.6/day**.
* Crude CFR among confirmed cases: 47.91% (22 Aug) → 48.0% (24, 25) → 48.1% (26, 28) → 48.2% (29) →
  **48.36% (30 Aug)**. **+0.45 points in eight days**, against +0.89 in the preceding seven and +1.5 in
  the eight before that — the CFR is still rising but the rise is decelerating sharply.
* Weekly deaths as a share of weekly cases: W33 57.3% → W34 53.6% → W35 **52.3%**.

**Read: deaths are declining in step with cases, at 0.80–0.89 per week (1–2-week Rt proxy 0.74–0.80),
but the 4-week proxy is exactly 1.00** — W35's 270 deaths equal W31's 270 exactly. So the mortality
curve, like the case curve, is a fresh two-week decline sitting on a month-long flat.

### 4.4 Is the two-week decline real, or a reporting artifact? (the central question)

Last round I judged the W34 fall "partly real, partly a 22-August completeness artifact". W35 settles
much of that question, and it settles it in favour of *real*.

**Evidence that it is real — considerably stronger than last round:**

1. **The surveillance funnel widened while confirmations fell.** Alerts recorded: 1,800 (24 Aug),
   ≈2,027 (26 Aug, 1,678 = 82.8% verified), 2,033 (27 Aug), ≈2,026 (28 Aug, 1,639 = 80.9% verified),
   1,830 (29 Aug), 1,628 (30 Aug) — a 24–30 August range of 1,628–2,033 against 1,164–1,904 across
   17–23 August (22 Aug 1,164 and 23 Aug 1,539 read directly; 17–21 Aug from the prior round's reading of
   the same records). Validated suspected cases: 311, 390, 431, 400, 395, 320 on 24–29 August, a mean of
   **374.5/day**, against a W34 mean of **326.7/day** (17–22 Aug mean 335 from last round plus 23 Aug's
   277), i.e. **+14.6%**. **More alerts, more validated suspects, fewer confirmations** — a falling yield
   that testing effort cannot fake.
2. **Laboratory positivity fell in both major provinces, and in North Kivu it fell on a much larger
   denominator.** From the NPI-summary laboratory record (daily to 30 August):
   * *Ituri* — 17–22 Aug: 287, 307, 265, 344, 389, 173 samples for 52, 82, 56, 63, 62, 35 positives =
     **350/1,765 = 19.83%**. 25–30 Aug: 231, 152, 292, 358, 342, 311 samples for 34, 52, 43, 66, 61, 44
     positives = **300/1,686 = 17.79%**. Positives/day 58.3 → **50.0 (−14.3%)** on essentially unchanged
     throughput (294 → 281 samples/day, −4.5%).
   * *North Kivu* — 17–22 Aug: 192, 101, 127, 117, 114, 140 samples for 26, 12, 18, 17, 18, 16 positives
     = **107/791 = 13.53%**. 25–30 Aug: 178, 185, 185, 185, 157, 199 samples for 18, 22, 13, 12, 28, 8
     positives = **101/1,089 = 9.27%**. **Positivity fell 4.3 points on 37.7% more samples per day
     (131.8 → 181.5).** This is the cleanest non-artifact indicator available in the dataset, and it is
     precisely the province whose bed census looks alarming (§4.5).
3. **The contact base grew and follow-up held.** Contacts to follow: 24,106 (24 Aug), 21,959, 26,850,
   28,372, 25,015, 22,463, **24,330 (30 Aug)** — a 24–29 August mean of **24,794** against a 17–22 August
   mean of **21,619**, i.e. **+14.7%**. Follow-up rates 80.9, 84.6, 82.3, 87.3, 84.4, 82.4, **86.3%**
   (mean 84.0%), so the absolute number of contacts actually followed rose from roughly 18,200/day to
   **20,800/day**. A shrinking epidemic normally shows a contact base that stops growing; here it grew
   because case-finding improved, which makes the confirmation fall harder to attribute to effort.
4. **Ituri IPC ring coverage transformed.** Rings opened: 23 of 59 (39.0%) on 24 Aug, 31 of 50 (62.0%)
   on 26 Aug, 27 of 52 (51.9%) on 27 Aug, 29 of 33 (87.9%) on 28 Aug, 33 of 45 (73.3%) on 29 Aug, 18 of
   41 (47%) on 30 Aug — against **14 of 57 (24.6%) on 22 August** and 12.3–32.7% through mid-August.
   Household decontamination 77.5%, 95.6%, 87.2%, 67.0%, 81.3%, 78.3% against 47.1–62.7% in W34. The
   *denominator* also fell (59 → 41 identified rings), which is itself consistent with fewer new cases.
5. **Geographic expansion stopped.** 57 health zones (23 Aug) → 58 (24 Aug, Ganga) → 60 (26 Aug, Biena
   and Manguredjipa) → **60 on 27, 28, 29 and 30 August**. Four consecutive days with no new health zone
   is unprecedented in this outbreak.
6. **Ituri's treatment-centre census fell on a fixed bed base**: 522, 488, 549, 522, 552, 550, **524**
   patients for 978 beds (53.4% → 53.6%, dipping to 49.9%), against a mid-August base of 1,184 beds at
   63.4% occupancy. Falling occupancy on a fixed base is a genuine prevalence signal.
7. **The CFR climb decelerated** (+0.45 points/8 d against +0.89/7 d) and weekly deaths/weekly cases fell
   to 52.3%.
8. **The first Ebola vaccination of the outbreak began** (§4.6, item 7) — a qualitative regime change in
   the response even if its epidemiological weight inside the window is negligible.
9. **No W35 analogue of the 22 August collapse.** On 22 August INSP itself documented eight Ituri health
   zones failing to transmit contact data, the Ituri contact denominator halving from 13,629 to 6,940 and
   alerts falling 30–39%. Nothing of that kind recurs in W35: every day 24–30 August has alert, contact,
   laboratory and bed data, and point-of-entry report completeness ran 80.8–89.5%.

**Evidence that part of it is still artifact, or fragile:**

1. **Swab coverage of Ituri death alerts is falling.** Ituri's safe-burial pillar: 87 death alerts / 65
   bodies swabbed (74.7%) on 26 Aug; 98 alerts (5 postponed) / 66 swabbed (67.3%) on 27 Aug; **83 alerts
   / 48 swabbed with 9 technical failures (57.8%) on 30 Aug**, with **nine bodies unswabbable for
   community resistance**. Since a majority of confirmed deaths are post-mortem community swabs, a
   falling swab rate mechanically lowers confirmed deaths. **This is the strongest single argument that
   the death decline is partly a swabbing decline, and it is why the death metric keeps meaningful
   `reacceleration` mass** (a swab catch-up would step the series straight back up).
2. **The community-death share rose, not fell.** Community deaths confirmed by swab: 18, 11, 35, 23, 24,
   41, 19 on 24–30 August = **171 of 270 = 63.3%**, against W34's 171 of 302 = **56.6%** (155 of 264 over
   17–22 Aug plus 16 on 23 Aug). Late detection is getting *worse*, not better. A sustained fall below
   ~45% is the standard precursor of a genuine mortality turn and it has not happened.
3. **The isolation census kept rising**: national suspected cases in isolation 808 (22 Aug), 792 (24),
   770 (25), 843 (26), **896 (28)** — the highest of the outbreak in this column. A shrinking epidemic
   usually empties its isolation wards.
4. **North Kivu's clinical burden is at a record.** Bed occupancy 86.4% (24 Aug, 178/206), 94.2% (25),
   103.9% (26, 214/206), 105.5% (27, 232/220), 107.3% (28, 236/220) and **128.2% on 30 August (282
   patients for 220 beds) — the highest over-saturation recorded**, with suspected-case beds also
   exceeded (175 for 142 on 26 Aug) and admissions ramping 32 → 53 → 69 → 89 over 24–27 August. Read
   naively this is re-acceleration. Read against the laboratory data (positivity 13.5% → 9.3% on +38%
   samples) it is far more likely an accumulating *stock* of long-staying patients plus a testing and
   isolation scale-up. I weight the laboratory read more heavily but keep the tension live.
5. **Right-truncation with a documented history of upward revision.** Late days have been revised up
   repeatedly (Makiso-Kisangani +1 on 15 Aug, Tshopo +1 on 19 Aug, Haut-Uélé +1 on 22 Aug). 30 August's
   59 cases is the last day of the anchor week and the most likely to move.
6. **Precedent: a dip has reverted before.** W31 (540) was 4.8% below W30 (567) and the curve then went
   579 → 640. This time the fall is two weeks deep and corroborated by positivity, which the W31 dip was
   not — but the base rate for premature "peak" calls in this outbreak is not zero.
7. **Ituri's health-zone-level mortality picture is incomplete and worsening**: confirmed CTE deaths
   still "to be allocated" rose from **314 (29 Aug) to 329 (30 Aug)**, and Africa CDC (27–28 Aug) is
   calling for discordant/"unventilated" data to be reconciled quickly. A reconciliation batch is a
   standing step-up risk in the death series.

**Verdict.** The two-week decline is **substantially real**. The single strongest discriminator — falling
positivity on a rising or level denominator, in both provinces holding 91% of the epidemic — points the
same way as falling yield per alert, falling yield per validated suspect, a falling Ituri census on a
fixed bed base and a halt to geographic expansion. The honest regime read is **"an established but
shallow decline of roughly 8–12%/week, two weeks old, not yet a steep post-peak collapse, with the death
series more artifact-exposed than the case series."**

### 4.5 Other confounders that could move the reported curve without a transmission change

1. **Control failures persist where positivity is highest.** Haut-Uélé returned 11 positives on 11
   samples (100%) on 27 Aug, 7 of 31 (22.6%) on 29 Aug, 5 of 18 (27.8%) on 25 Aug; it has **no
   standards-compliant treatment centre at Isiro or Wamba**; its contact follow-up ran 57.4% (29 Aug) to
   68.5% (30 Aug); and **six of its points of control (Dusu, Apodo, PK10 route Poko, Gossamu, Salisa,
   Aungba) were not reporting on 30 August**, with report completeness at 36%. Where a quarter to all of
   samples are positive, most infections are being missed and detected counts can step up sharply.
2. **Bas Uélé** has no standards-compliant treatment centre and no case-management partner, contact
   follow-up of 62.6–63.3%, point-of-entry completeness of 45–55%, and a **stock-out of hydro-alcoholic
   gel, single-use gowns, handwashing devices and reusable aprons reported on 30 August**.
3. **Points of entry are structurally broken in the epicentre**: **only 1 of Ituri's 11 strategic
   crossings (9.09%) functions without interruption**, unchanged on every day 26–30 August, with Avakubi
   non-functional for security reasons and Pont Ituri not reporting on 30 August.
4. **Insecurity and refusals are two-sided.** Nine bodies unswabbed in Ituri on 30 August; a refusal of
   safe and dignified burial at Elake (Lolwa) on 28 August; refusals of sampling at Nia-Nia and swabbing
   at Alimasi; a body released by security before swabbing at Magambe (Haut-Uélé); the Bundji cemetery
   road (Beni) impassable on 29 and 30 August; assaults on response teams at Isiro and Pawa. These
   sustain transmission while suppressing reported counts, so a deterioration can move the reported curve
   either way.
5. **The unpaid-provider strike wound down but left gaps**: five Haut-Uélé points of control deprived of
   reporting on 26 August, three then four on 27–28 August; the 29 August report **no longer attributes
   any interruption to the strike**, but six points were still not reporting on 30 August.
6. **Persistent internal inconsistencies** in the decks — the 25 August report's key messages repeating
   the previous day's totals is this round's example, and it is exactly the kind of error that produced
   the ±11 death discrepancy in §2.
7. **Vaccination has begun but is epidemiologically trivial inside this window.** INSP launched a
   **compassionate ERVEBO vaccination process on 19 August** with **2,000 doses in the country**,
   prioritised to **Makiso-Kisangani, Kabondo, Mangobo (Tshopo) and Buta (Bas Uélé)**. Twenty frontline
   workers were vaccinated at Buta on 26 August and **122 at HGR Makiso-Kisangani on 27 August** (official
   launch by the Minister of Health), with teams briefed and campaign logistics continuing on 29–30
   August. That is **~142 people, all frontline workers, in the two provinces that together produced 6 of
   W35's 516 cases (1.2%)**. Ituri and North Kivu — 91% of the epidemic — have no vaccination. It is the
   first genuine curve-bending tool of the outbreak and it raises `peak_decline` modestly at +3/+4 on the
   chance of extension to the epicentre, but it cannot bend the national curve within four weeks at this
   scale.
8. **Still no ring vaccination in the epicentre**; PARTNERS (MBP134/remdesivir) and EBO-PEP
   (obeldesivir PEP) remain therapeutic/prophylactic trials only.

### 4.6 Regime definitions applied to DRC this round (revised again, deliberately)

The anchor trajectory must be redefined for the second consecutive round, because the observed state has
changed again. It is now:

> **an established two-week decline of roughly 8–12% per week (W33 640 → W34 563 → W35 516 cases;
> W33 367 → W34 302 → W35 270 deaths), 1-week Rt proxy 0.84 (cases) / 0.80 (deaths), 2-week 0.81 / 0.74,
> but 4-week proxies of 0.98 / 1.00 — i.e. a shallow decline sitting on a month-long flat.**

Because the current regime is *decline*, the mapping of the four buckets shifts:

* `continued_trend` — the same shallow decline persists: weekly incidence at the horizon is roughly
  0.85–1.00 of the immediately preceding week and broadly on the −8 to −12%/week path (cases: W36
  ≈ 440–520, and by +4 ≈ 330–450; deaths: W36 ≈ 230–275). Absorbs one flat week that does not establish
  a new level.
* `plateau` — the decline is **arrested**: incidence at the horizon is within about ±5% of W35 (cases
  ~490–545/week; deaths ~255–285/week) and flat for two consecutive weeks, so the epidemic has levelled
  off at the current level rather than continuing down. Net near-zero change versus now, and a
  substantial change relative to the declining anchor.
* `peak_decline` — the decline **markedly steepens into an unambiguous post-peak collapse**: weekly ratio
  ≤ ~0.75 sustained (cases W36 ≲ 390; deaths W36 ≲ 205), or by +4 an incidence ≲ 250 cases / ≲ 130
  deaths per week, i.e. materially faster than the current path's 0.9⁴ ≈ 0.66 → ~340 cases.
* `reacceleration` — the decline **reverses**: incidence at the horizon above ~580 cases / ~305 deaths per
  week (back above the W34 level, ≥ +12% on W35), or two consecutive rising weeks; a Haut-Uélé or
  Bas-Uélé breakout, a seventh province, a large reconciliation batch, or a swab/allocation catch-up
  stepping the death series up.

**Central mixture projection for W36, as a sanity check.** Apportioning by W35 provincial shares
(Ituri 361, NK 108, HU 41, other 6) and applying plausible factors — Ituri ×0.90 (two consecutive falls,
positivity 19.8% → 17.8%, rings at 47–88%), NK ×0.90 (positivity 13.5% → 9.3% on +38% samples), HU ×1.05
(flat but 22–100% positivity, no treatment centre), other ×1.5 — gives 325 + 97 + 43 + 9 = **474**, ratio
**0.92**: `continued_trend`. A control-gain variant (Ituri ×0.80, NK ×0.80, HU ×0.90) gives
289 + 86 + 37 + 8 = **420**, ratio 0.81: on the boundary of `peak_decline`. A stall/periphery variant
(Ituri ×1.00, NK ×1.10, HU ×1.30, plus a ~25-case catch-up) gives 361 + 119 + 53 + 31 = **564**, ratio
1.09: `plateau` shading into `reacceleration`. The three plausible mixtures span 0.81–1.09, tighter and
lower than last round's 0.90–1.12 — which is why `continued_trend` stays modal and `peak_decline` now
outruns `plateau` from +2 onward.

### 4.7 DRC probabilities and their justification

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-06 | 7 | 0.52 | 0.20 | 0.15 | 0.13 | 0.48 |
| +2 | 2026-09-13 | 14 | 0.45 | 0.20 | 0.21 | 0.14 | 0.55 |
| +3 | 2026-09-20 | 21 | 0.40 | 0.19 | 0.27 | 0.14 | 0.60 |
| +4 | 2026-09-27 | 28 | 0.36 | 0.18 | 0.33 | 0.13 | 0.64 |

* **`continued_trend` rises at +1 (0.48 → 0.52) and `any_substantial_change` falls (0.52 → 0.48)** versus
  last round, for the first time in this forecast series. The reason is that the *anchor itself* is now
  the change: last round the regime question was "will the shelf break?" and it broke; this round the
  question is "will the new decline persist?", and a decline corroborated by falling positivity in both
  major provinces, falling yield per alert, a halt to geographic expansion and a falling epicentre census
  has a high one-week persistence base rate. Seven days is a short lead.
* **`continued_trend` decays 0.52 → 0.36** because a −10%/week decline is shallow and unstable in both
  directions: with Haut-Uélé flat at 22–100% positivity and no treatment centre, Bas-Uélé stocked out,
  9.1% of Ituri's strategic crossings functional and 63.3% of deaths still found post-mortem, this curve
  has as much chance of stalling or steepening as of holding exactly its current slope for a month.
* **`peak_decline` climbs 0.15 → 0.33 and overtakes `plateau` from +2 onward.** At +1 it requires the
  decline to *steepen* to ≲390/week in a single week, which nothing in the data yet demands — hence a
  modest 0.15. By +4 the supporting mechanisms are concrete: Ituri ring coverage transformed from 24.6%
  to 47–88%, contact follow-up above 85% on 27 and 30 August on a 15% larger base, North Kivu positivity
  at 9.3% on 38% more samples, Ituri's founding foci burning out (WHO 16 Aug: Mongbwalu −61.5%, Nizi
  −34.8%), a fixed 978-bed Ituri base at 53.6% occupancy, the possible extension of ERVEBO beyond Tshopo
  and Bas Uélé, and the natural history of a 15-week-old epidemic. It stays a minority at 0.33 because
  the decline is only 8–12%/week and no week in this outbreak has yet fallen by more than 12%.
* **`plateau` is essentially flat at 0.18–0.20** and is now the *second* change regime rather than the
  first. It is the home of the "decline stalls at ~500/week" scenario, which is exactly what the central
  mixture (474, ratio 0.92) shades toward if Haut-Uélé and Bas Uélé compensate for Ituri. It does not
  rise with horizon because a levelling read only survives if neither side wins, which gets less likely
  with time.
* **`reacceleration` eases to 0.13–0.14 from last round's 0.14–0.16.** The reduction is small but
  deliberate: the periphery breakout that justified the higher figure (WHO's North Kivu +72.4% and
  Haut-Uélé +156.4% per 21 days) did not materialise — North Kivu fell 121 → 108 with positivity down
  4.3 points on 38% more samples, and Haut-Uélé was exactly flat. What keeps it well above zero is
  North Kivu's record 128.2% bed over-saturation and admissions ramp, Haut-Uélé's 100%-positivity days on
  11-sample denominators with no treatment centre, Bas-Uélé's stock-outs, the live reconciliation pipeline
  (329 unallocated Ituri CTE deaths) and the near-certainty of some upward revision of 29–30 August.
* Non-monotonicity is permitted and used: `continued_trend` falls, `peak_decline` rises, `plateau` is
  flat-to-slightly-falling and `reacceleration` rises then falls.

**Deaths** — same direction, damped and lagged; every death regime-change probability is strictly below
the case one at the same horizon.

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-06 | 7 | 0.58 | 0.17 | 0.13 | 0.12 | 0.42 |
| +2 | 2026-09-13 | 14 | 0.51 | 0.18 | 0.18 | 0.13 | 0.49 |
| +3 | 2026-09-20 | 21 | 0.45 | 0.18 | 0.24 | 0.13 | 0.55 |
| +4 | 2026-09-27 | 28 | 0.41 | 0.17 | 0.30 | 0.12 | 0.59 |

* **`continued_trend` is more strongly modal than for cases at +1 (0.58 vs 0.52)** because the death
  series has fallen for two weeks with 1- and 2-week Rt proxies of 0.80 and 0.74 — a slightly cleaner
  short-run decline than cases — and because deaths lag cases by 1–3 weeks, so the case declines of W34
  and W35 mechanically support further death declines in W36–W37 whatever transmission does now.
* **`any_substantial_change` is revised down at +1 (0.44 → 0.42) and slightly down at +4 (0.63 → 0.59)**,
  and stays below cases at every horizon (0.42<0.48, 0.49<0.55, 0.55<0.60, 0.59<0.64), as the
  case-to-death lag requires.
* **Two death-specific facts hold `peak_decline` below the case value and keep `reacceleration` from
  falling further:** (i) the **community-death share rose to 63.3%** from 56.6% — most confirmed deaths
  are still found at the graveside, and a confirmed-death series dominated by post-mortem swabs cannot
  turn cleanly while late detection worsens; (ii) **Ituri's swab coverage of death alerts fell from
  74.7% (26 Aug) to 57.8% (30 Aug)** with nine bodies unswabbable for community resistance, so part of
  the death decline may be a swabbing decline that a catch-up would reverse. Against these, the CFR climb
  decelerated to +0.45 points/8 d and weekly deaths/cases fell to 52.3%.
* **`peak_decline` climbs 0.13 → 0.30**, one notch behind cases at every horizon, reflecting the lag: if
  the case decline steepens at +1/+2, deaths follow at +2/+4. Support: Ituri's 978-bed base at 53.6%
  occupancy, two treatment centres added earlier in August, North Kivu's provincial case fatality easing
  from its 71.4% peak, and the decelerating CFR climb.
* **`plateau` (0.17–0.18)** carries the scenario in which the case curve stalls and deaths level at
  ~260–285/week.
* **`reacceleration` (0.12–0.13)** rests on the demonstrably step-prone death series: 329 unallocated
  Ituri CTE deaths awaiting reconciliation, recurrent provincial death harmonisations in both directions
  (North Kivu +11 on 27 July), a majority of deaths detected post-mortem so that improved swab coverage
  alone steps the series up, and Haut-Uélé/Bas-Uélé having no treatment centre at all, so deaths there
  are found post-mortem or not at all. It is below the case value at every horizon.

---

## 5. Uganda — anchor and read

**Anchor:** 2026-07-28 — **20 cumulative confirmed cases, 2 confirmed deaths**
(`numerical_data_uganda_cases.csv` last row; `numerical_data_uganda_numerical_values.csv` row 3). The
daily case file is unchanged for a **sixth** consecutive round, and this round the cross-section is
**fully frozen** — unlike last round (when `total_persons_tested` moved 2,482 → 3,525), no cell in either
Uganda file changed and no new row was added. Standing values: `active_contacts_under_follow_up` **0**;
`contacts_completed_21_day_follow_up` **821** of `contacts_listed_all_time` **831**; `current_admissions`
**0**; `recoveries` **18**; `cumulative_deaths` **2** (18 + 2 = 20, every case resolved);
`alerts_verified` 594 of 604; `travellers_screened` 5,465; `imported_cases` 15, `local_cases` 5;
`total_persons_tested` 3,525 → cumulative positivity 20/3,525 = **0.567%**.

Arithmetic: last new confirmed case **2026-06-21** (cumulative 19 → 20). From 2026-06-22 to the anchor
there are **37 consecutive zero days**; to forecast_date 2026-09-01, **72 days = 10.3 weeks**. Weekly
incidence has been 0 for ten consecutive weeks, so no ratio, no r, Rt undefined/0 in the reported data.
The second confirmed death dates to 2026-05-28, **13.6 weeks** before forecast_date.

**Status: formally ended** (MoH declaration 2026-07-28; `spread_summary.json` `status: "ended"`; WHO
weekly 12 records the full 42 days elapsed). The salient regime change is therefore `reacceleration` = a
**re-introduction that seeds renewed sustained transmission**.

### 5.1 Balance of forces — a small downward revision this round

*Upward:*
* **Aru has resumed confirming.** `spread_summary.json` gives Aru's last confirmed case as **2026-08-28**
  (it was 2026-08-09 at the last anchor) — Aru sits on the West Nile corridor towards Uganda and
  South Sudan. This is the round's one genuinely new upward signal.
* **Tchomia remains active** (last confirmed case **2026-08-29**, cumulative 57 cases / 25 deaths) — the
  Lake Albert health zone directly opposite Uganda, host of the jointly run Kasenyi laboratory.
* The DRC source epidemic is **10.6% larger** than at the last anchor (6,100 vs 5,514 cumulative) and
  **5.8x** its size on the date of Uganda's last case (1,048 on 21 Jun).
* WHO (16 Aug, still the newest assessment in repo) puts the risk of further geographic spread within DRC
  as **very high** and cross-border spread as **elevated**.
* **Traveller volumes remain enormous**: 261,402 movements through DRC points of entry and control on
  26 August (Ituri 149,443, North Kivu 87,183) and 261,780 on 27 August, at 98.0% screening.
* **DRC-side border-network continuity is degraded**: only **1 of 11 Ituri strategic crossings (9.09%)**
  functioning without interruption on every day 26–30 August; Avakubi non-functional for security
  reasons; six Haut-Uélé points of control not reporting on 30 August; national point-of-entry report
  completeness 80.8–89.5%.
* Uganda's own post-closure surveillance is **not re-reported in repo after 28 July**, so the anchor may
  be stale rather than genuinely observed-zero.

*Downward:*
* **Ten consecutive weeks with zero importations** despite a source epidemic that has nearly sextupled.
* **The DRC source epidemic is now declining for two consecutive weeks**, and **Ituri — the province
  adjacent to Uganda — is declining fastest in absolute terms** (496 → 398 → 361), with positivity down
  from 19.8% to 17.8%.
* **Tchomia's daily drip has slowed**: its confirmed cases fell from about 5 in W34 (18, 20, 21, 22,
  23 Aug) to **2 in W35** (27 and 29 Aug). Last round the accelerating Tchomia drip was the main reason
  Uganda's long-horizon probabilities were raised; that driver has weakened.
* **Ariwara's last confirmed case is still 2026-08-17** and **Mahagi's still 2026-07-27** — 15 and 36 days
  before the anchor, both unchanged for a second round.
* The **42-day clock is complete** on WHO's own accounting and the MoH has declared the outbreak over;
  zero active contacts, zero admissions, all 20 cases resolved, cumulative positivity 0.567%.

**Explicit hazard arithmetic.** Detected-importation hazard set at **λ ≈ 0.06/week**, slightly below last
round's 0.07: the declining source epidemic, the declining Uganda-adjacent province and the slowing
Tchomia drip pull down; Aru's resumption, the larger cumulative source and the broken Ituri crossings pull
up. (For reference, two detected introductions in the ~5.3 weeks from 15 May to 21 June would give
0.38/week and pooling all 15.6 weeks gives 0.128/week; the recent regime is clearly different, and a
Poisson upper bound on 0 events in 10.3 weeks alone still admits ~0.29/week, so this remains the least
well-constrained number in the forecast.)

Time from forecast_date to horizons: 0.714, 1.714, 2.714, 3.714 weeks.
P(≥1 detected importation) = 1 − exp(−0.06w) = **0.042, 0.098, 0.150, 0.200**.

* `reacceleration` = P(importation) × P(seeds sustained transmission *visible in the reported series* by
  the horizon), discounting at short lead for incubation plus confirmation of a *secondary* case: factors
  ≈ 0.10, 0.25, 0.35, 0.42 → 0.004, 0.024, 0.053, 0.084; plus ~0.004 for an already-circulating
  undetected chain (small — 42 days complete, 3,525 tests, no positive) → **0.01, 0.03, 0.06, 0.09**
  (0.01 held as a floor).
* `plateau` = an isolated re-introduced case reported without onward growth — a level shift off zero
  netting to near-zero change ≈ P(importation) × P(no sustained spread) × 0.7, the 0.7 allowing for
  weekly-snapshot reporting lag, for a Congolese case detected at the border being attributed to DRC, and
  for Uganda's frozen in-repo series → 0.042×0.90×0.7 = 0.026; 0.098×0.75×0.7 = 0.051;
  0.150×0.65×0.7 = 0.068; 0.200×0.58×0.7 = 0.081 → **0.03, 0.05, 0.07, 0.08**.
* `peak_decline` = a small flare that has already peaked and is receding at the horizon, requiring both a
  flare and its resolution ≈ **0.01, 0.01, 0.02, 0.02**.
* A formal end-of-outbreak declaration is **not** a regime change in the incidence curve and is excluded
  (it has already happened).

### 5.2 Uganda probabilities

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-06 | 40 | 0.95 | 0.03 | 0.01 | 0.01 | 0.05 |
| +2 | 2026-09-13 | 47 | 0.91 | 0.05 | 0.01 | 0.03 | 0.09 |
| +3 | 2026-09-20 | 54 | 0.85 | 0.07 | 0.02 | 0.06 | 0.15 |
| +4 | 2026-09-27 | 61 | 0.81 | 0.08 | 0.02 | 0.09 | 0.19 |

Held at 0.05 at +1 (the zero streak has extended by another week) and trimmed at the long end
(0.21 → 0.19 at +4) because the DRC source epidemic is now declining, Ituri is declining and Tchomia's
drip has slowed — partly offset by Aru's resumption on 28 August.

**Deaths** (a change requires a *new* death in a country whose last confirmed death was 2026-05-28,
13.6 weeks before forecast_date; Uganda's own case fatality among confirmed cases is 2/20 = 10%, though
DRC's current 48.4% means an imported late-presenting case could well be fatal — so a death change is
strictly rarer and later than a case change)

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-06 | 40 | 0.97 | 0.01 | 0.01 | 0.01 | 0.03 |
| +2 | 2026-09-13 | 47 | 0.95 | 0.02 | 0.01 | 0.02 | 0.05 |
| +3 | 2026-09-20 | 54 | 0.93 | 0.03 | 0.01 | 0.03 | 0.07 |
| +4 | 2026-09-27 | 61 | 0.91 | 0.03 | 0.01 | 0.05 | 0.09 |

---

## 6. Leading indicators to watch (would revise these numbers fastest)

1. **Ituri positivity against Ituri sample volume.** 300 positives of 1,686 samples (17.8%) on 25–30
   August against 350 of 1,765 (19.8%) on 17–22 August. Two more days below ~14% on ≥300 samples/day
   would push `peak_decline` above 0.25 at +1; a return above ~25% would kill the peak hypothesis.
2. **North Kivu: laboratory versus bed census, which currently disagree.** Positivity 9.3% on 1,089
   samples (25–30 Aug) against 13.5% on 791 (17–22 Aug) — declining; but bed occupancy 128.2% (282
   patients for 220 beds) on 30 August, the highest recorded, with admissions ramping 32 → 89/day. Which
   of these two leads is the single biggest short-horizon uncertainty. Two more weeks of NK confirmations
   ≥130 would push `reacceleration` above 0.20.
3. **Community-death share and Ituri swab coverage.** 63.3% of W35 deaths were community deaths (up from
   56.6%), and swab coverage of Ituri death alerts fell 74.7% → 67.3% → 57.8% (26, 27, 30 Aug) with nine
   bodies unswabbable on 30 August. A sustained fall in the community share below ~45% would be the
   classic precursor of a genuine mortality turn; continued swab failure means the death decline is
   partly artefactual and a catch-up would step it back up.
4. **Whether 29–30 August are revised up.** 96 cases on 29 August was the highest daily count since
   18 August; 59 on 30 August the lowest of the week. Late days in this series have a documented history
   of upward revision.
5. **Haut-Uélé.** Flat at 41 cases/week for two weeks, but 11 of 11 samples positive on 27 August, 7 of
   31 (22.6%) on 29 August, no standards-compliant treatment centre at Isiro or Wamba, contact follow-up
   57.4–68.5%, six points of control not reporting on 30 August. Two consecutive weeks above ~60 cases
   would push `reacceleration` above 0.20.
6. **Ituri IPC ring coverage.** 39.0% → 62.0% → 51.9% → 87.9% → 73.3% → 47% on 24–30 August, against
   24.6% on 22 August. A *sustained* level above ~70% would be the first durable control gain of the
   outbreak and would justify `peak_decline` above 0.35 at +3/+4.
7. **Geographic expansion.** 60 of 151 health zones, unchanged on 27, 28, 29 and 30 August after Ganga
   (24 Aug), Biena and Manguredjipa (26 Aug). A seventh province, or resumption of ~1 new zone/day, would
   be a step change.
8. **Vaccination scale-up.** 2,000 ERVEBO doses in country; ~142 frontline workers vaccinated in Tshopo
   and Bas Uélé, provinces holding 1.2% of W35 cases. **Extension of ERVEBO to Ituri or North Kivu, or a
   move from frontline-worker to ring vaccination, would be the first genuine curve-bender** and would
   raise `peak_decline` materially at +3/+4.
9. **Isolation census versus bed base.** National suspected cases in isolation rose 808 → 896 (22 → 28
   Aug) while Ituri's census fell to 524 of 978 beds. Falling census on a fixed base is the cleanest
   non-artifact evidence of a real turn; a rising national isolation count is the opposite.
10. **Contact base and follow-up.** 24,330 contacts at 86.3% on 30 August, on a base 14.7% larger than in
    W34. Sustained ≥85% on a *shrinking* base would confirm a real turn; the base is currently growing.
11. **A new WHO weekly.** Report 14 (data 16 Aug) is now two weeks stale and predates both declining
    weeks; its independent 21-day provincial accounting is the best available cross-check and its absence
    is a real gap this round.
12. **Uganda:** whether Aru's and Tchomia's drips continue and reach Kasenyi/Bwera/Arua; any positive
    among cross-border truck drivers; whether Mahagi and Ariwara resume; whether the Ugandan files unfreeze
    past 28 July.

## 7. Key uncertainties

* **The largest uncertainty is whether the decline is transmission or detection.** The case for
  transmission is strong (positivity down in both major provinces, alerts and validated suspects up ~15%,
  contact base up ~15%, Ituri census down on a fixed bed base, geographic expansion halted). The case for
  detection is not empty: the community-death share rose to 63.3%, Ituri's swab coverage of death alerts
  fell to 57.8%, nine bodies were unswabbable on 30 August, and only 9.1% of Ituri's strategic crossings
  function. I resolve it toward transmission for cases and hold it more open for deaths, which is why the
  death probabilities sit further from a clean turn than the case ones.
* **North Kivu's two indicators contradict each other** (positivity 9.3% on 38% more samples versus record
  128.2% bed over-saturation and an admissions ramp). I weight the laboratory read, treating the census as
  an accumulating stock plus an isolation scale-up, but a wrong call here would flip `reacceleration` from
  0.13 to something nearer 0.25 at +1/+2.
* **The anchor trajectory has been redefined for the second consecutive round** (growth → plateau →
  decline). Redefinition is forced by the data, but it means the bucket boundaries have moved, so this
  round's `continued_trend` is not the same object as last round's. Carrying forward last round's
  "high plateau" definition would have classified W35 as `peak_decline`; defining the anchor as the
  observed decline instead puts a further −10% week in `continued_trend`.
* **WHO's weekly series is two weeks stale.** The last independent cross-validation of the INSP daily
  series is report 14 (data 16 Aug), which predates both declining weeks. Both W34 and W35 rest on INSP
  alone (with Africa CDC corroboration through 28 August).
* **CSV integrity.** Four of the last eight rows required repair, including one (30 Aug) where the case
  total sat in the recovered column and the day's new deaths sat in the case column, and one (25 Aug)
  where the grid's death value contradicts the narrative by 11. Every number in §4 depends on that repair.
  The compensating comfort is that the repaired W34 and W35 reconcile **exactly** against both the daily
  new-case counts and the provincial breakdowns, with no reconciliation batch in either week.
* **Generation-time convention.** Tg = 14 d is a convention; with Tg = 12 d the 1-week case Rt proxy is
  exp(−0.01245×12) = 0.86 and with Tg = 16 d it is 0.82. The qualitative read (1-to-2-week Rt clearly
  below 1, 4-week Rt at 1) is robust across that range.
* **Right-truncation.** The 30 August total is the newest and most revision-prone figure in the series;
  an upward revision of 10–20 cases would lift the W35 ratio from 0.917 to ~0.95 and would move mass from
  `continued_trend` toward `plateau`.
* **Uganda's inclusion is a judgement call** — formally closed, `status: "ended"`, past 42 days, and its
  files frozen for a sixth round with *no* new information at all this time. Its hazard is estimated from
  two events with a ten-week zero streak, so the anchor may be stale rather than genuinely zero-incidence;
  these remain the least well-constrained figures in the forecast.
* **Insecurity remains two-sided**: refusals, assaults at Isiro and Pawa, an impassable cemetery road at
  Beni, Avakubi closed for security. It sustains transmission while suppressing reported counts, so a
  deterioration could move the reported curve either way.

## 8. Self-check

* `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. OK
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact). OK
* All probabilities in [0.01, 0.97]; no 0.00 and no 1.00. OK
* Death regime-change probability <= case regime-change probability at every horizon:
  DRC 0.42<0.48, 0.49<0.55, 0.55<0.60, 0.59<0.64; Uganda 0.03<0.05, 0.05<0.09, 0.07<0.15, 0.09<0.19. OK
* Each cell is an endpoint comparison versus the anchor (declining) trajectory; no monotonicity imposed
  across horizons (DRC `continued_trend` falls, `peak_decline` rises, `plateau` is flat-to-falling and
  `reacceleration` rises then falls). OK
* 40 rows per country, 80 rows total plus header; header matches
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`. OK
* Horizon dates verified as Sundays (WHO weeklies 07-05, 07-12, 07-19, 07-26, 08-02, 08-16 are all
  Sundays; anchor 2026-08-30 is a Sunday; +7/+14/+21/+28 gives 09-06, 09-13, 09-20, 09-27) and all fall
  on/after forecast_date 2026-09-01 (a Tuesday); the Sunday 2026-08-30 precedes forecast_date and is
  correctly excluded as a horizon. OK
* `days_from_anchor`: DRC 7/14/21/28 from 2026-08-30; Uganda 40/47/54/61 from 2026-07-28. OK
* Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/*.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/context-summaries/screened_reports.json`, `data/npi-summaries/npi_summary.json`,
  `data/pharma-summaries/pharma_summary.json`, or (where explicitly labelled) the prior in-repo companion
  `reasoning/2026-08-25_turning-point-forecast.md`. OK
