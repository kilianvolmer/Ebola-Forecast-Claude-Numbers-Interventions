# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak (DRC; Uganda post-closure)

**forecast_date:** 2026-09-08 (from run context; no clock available)
**Output CSV:** `forecasts/turning_points/2026-09-08.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** `reasoning/2026-09-01_turning-point-forecast.md` — used as a prior and **substantially revised**, not copied.
**Round:** seventh (previous rounds 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01).

This forecast estimates the **probability that the shape of the reported curve changes** at four
point-in-time weekly snapshots. It is a regime classification, not a count forecast, and says nothing
about the level of cases/deaths, spillover risk or under-ascertainment.

**Headline change from last round: last round's "established two-week decline" did not persist.** The
case curve bottomed on the seven days ending 30 August (516) and has risen every day since to 563–577 on
a trailing-7-day basis. The anchor trajectory is therefore redefined again — from *decline* to *a
six-week high plateau with a fresh upward tilt* — and the driver has changed identity: Ituri is flat,
**North Kivu has re-accelerated by 77% week-on-week with laboratory positivity nearly doubling.**

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC cumulative confirmed cases/deaths/recoveries, daily, 2026-05-14 → last row **2026-09-05**; isolation column. **No column shifts this round** — the four rows repaired by hand last round (23, 25, 27, 29, 30 Aug) now carry exactly the values that repair produced |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: the four load-bearing GitHub series (INRB-UMIE/BDBV2026-Data) all `latest_date` **2026-09-05** with `latest_value` 6604 / 3175 / 1548 / 851; `insp_fallback` for 2026-09-05 has `values: {}` (SitRep N°114, 05-09-2026) so **all four columns came from the GitHub series, not from a PDF fallback**; 08-25 carried as a `parser_preferred_override` at 5,713/**2,744** — the value I derived by hand last round |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (unchanged for a **seventh** round) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda cross-section at 2026-07-21 and **2026-07-28** — **fully frozen for a second consecutive round** (no new row, no changed cell) |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register (checked; no effect this round) |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 803, INSP narrative SitRep-by-SitRep through **N°114, data 5 Sep**, plus **WHO weekly external situation report 15, data 23 Aug**); Ituri (1606), North Kivu (4920), Uganda (3604-3612), Tchomia (11228-11236), Aru (8129-8134), Ariwara (14150-14155), Mahagi (14514-14519), Bunia (3352-3360), Mongbwalu (2174), Rwampara (2757), Katwa (5901), Butembo (5383), Haut-Uélé (13482), Nizi (6885), France (12688) |
| `data/context-summaries/context_summary.json` | Data-quality record (4228-4232), contact-tracing record (5021), point-of-entry record (5625), Ituri IPC record (1087), laboratory record (7525), treatment-capacity record (11948), safe-burial record (13630), isolation-refusal/absconding record (9020), strike record (14188), screening-refusal record (9563), risk-assessment record (9904), HCW record (532), security record (3548, 25610), WHO interpretation record (18954), health-zone record (20349), Haut-Uélé (22102, 23362), Bas-Uélé (24610), Tshopo (23046, 24142), South Kivu (19282), Uganda preparedness (5821) |
| `data/npi-summaries/npi_summary.json` | Alert-cascade record (673, daily to 5 Sep), safe-burial records (2238 Ituri, 11916 North Kivu), **laboratory record (2906, Ituri daily to 5 Sep plus Africa CDC national breakdowns 2–4 Sep)**, treatment-capacity records (3932, 4895), IPC ring record (11438), WHO capacity note (3932) |
| `data/pharma-summaries/pharma_summary.json` | **Vaccination record (6199, decisive and revised down in effect this round)**, treatment-capacity record (1870), supply pipeline (2233), PARTNERS (4186), EBO-PEP (4418), ChAdOx1 BDBV (5436), vaccination-challenges record (6533) |
| `data/context-summaries/screened_reports.json` | Report calendar; confirms INSP decks for 2026-08-31 → 2026-09-05 screened, Africa CDC briefs to 2026-09-04, and **a new AfroWHO report `2026-08-23_afro_who_reports.pdf` screened on 2026-09-05** |

**Authority rule applied.** INSP (national MoH institute) daily situation reports are authoritative for the
daily series; WHO AFRO weeklies are authoritative for weekly/21-day accounting. **WHO is much less stale
this round**: report 15, data as of 2026-08-23, is now in repo and it **cross-validates the repaired INSP
series exactly** — "5,584 cumulative confirmed cases and 2,680 confirmed deaths (563 new confirmed cases
and 302 new confirmed deaths since report 14)". My hand-computed W34 from the INSP daily series is
5,584 − 5,021 = **563** cases and 2,680 − 2,378 = **302** deaths. Exact agreement on both metrics. This
independently vindicates last round's manual repair of the 23 August row (5,584 / 2,680) and confirms the
series is sound through 23 August. Africa CDC executive briefs are corroboration only. All weekly
incidence below is built from the **single INSP national cumulative reporting-day series**; no WHO-weekly
figure is mixed with a daily figure inside any ratio.

**Reporting calendar.** WHO AFRO weeklies in this outbreak are dated 2026-07-05, 07-12, 07-19, 07-26,
08-02, 08-16 and **08-23** — all Sundays; week-endings are Sundays. The anchor 2026-09-05 is a **Saturday**
(2026-08-30 was the Sunday anchor last round, so 08-31 Mon … 09-05 Sat, 09-06 Sun). forecast_date
2026-09-08 is a Tuesday, so **the Sunday 2026-09-06 falls before forecast_date and is correctly excluded**;
the four weekly week-endings on/after forecast_date are **2026-09-13, 2026-09-20, 2026-09-27, 2026-10-04**.
ISO weeks used below: W31 = 27 Jul–2 Aug, W32 = 3–9 Aug, W33 = 10–16 Aug, W34 = 17–23 Aug, W35 = 24–30 Aug,
**W36 = 31 Aug–6 Sep (six of seven days observed)**, W37 = 7–13 Sep.

---

## 2. CSV integrity — clean for the first time in five rounds

The GitHub series is complete for all four load-bearing columns through **2026-09-05**. The
`insp_fallback` block for 2026-09-05 returns `values: {}`, i.e. no PDF fallback was needed for any of
cases, deaths, recoveries or isolation. **No column shift, no transposition, no repair was required this
round** — a first since 8 August. The previously shifted rows (23, 27, 29, 30 Aug) now carry the values my
hand repair produced, and 25 August carries 2,744 deaths (the narrative-consistent value I substituted for
the grid's 2,755), registered explicitly as a `parser_preferred_override`.

### 2.1 Reporting-day series, 30 August – 5 September (cumulative cases / cumulative deaths)

30 Aug 6,100/2,950 · 31 Aug 6,186/3,007 · 1 Sep 6,250/3,039 · 2 Sep 6,342/3,072 · 3 Sep 6,436/3,095 ·
4 Sep 6,522/3,134 · **5 Sep 6,604/3,175**.

Published daily new confirmations 31 Aug–5 Sep: **86, 64, 92, 94, 86, 82**.
Published daily confirmed deaths 31 Aug–5 Sep: **57, 32, 33, 23, 39, 41**.

### 2.2 W36 is backfill-clean — an exact four-way reconciliation

* Cases: 86+64+92+94+86+82 = **504**, and 6,604 − 6,100 = **504**. Exact.
* Deaths: 57+32+33+23+39+41 = **225**, and 3,175 − 2,950 = **225**. Exact.
* Provincial sums close exactly on every day (SitRep N°109–114): Ituri 49+39+60+60+53+49 = **310**;
  North Kivu 32+20+25+25+31+31 = **164**; Haut-Uélé 5+4+5+9+2+2 = **27**; Tshopo 0+1+2+0+0+0 = **3**;
  Bas Uélé 0; total 310+164+27+3 = **504**. ✓
* Community/intra-CTE death splits close exactly: (43+14), (25+7), (24+9), (17+6), (30+9), (32+9) =
  57, 32, 33, 23, 39, 41 = **225**. ✓
* **Ituri's daily laboratory positives equal Ituri's daily new confirmations on all six days** (49/49,
  39/39, 60/60, 60/60, 53/53, 49/49), so there is **no re-sampling inflation** — the confound that INSP
  itself flagged on 1 and 2 August (18 and 11 positive re-samplings inflating that day's positives above
  the day's new confirmations). None is reported for any September day.

**There is no reconciliation batch anywhere in W35 or W36.** The 22 July harmonisation (+272 cases /
+174 deaths, WHO weekly 11) remains the only such event. The data-quality record's only live complaint for
early September is the growing block of Ituri treatment-centre deaths **not yet allocated to a health
zone** — 329 (30 Aug) → 339 (31 Aug) → 345 (1 Sep) → 354 (3 Sep) → 361 (4 Sep) → **366 (5 Sep)** — which is
an *attribution* problem, not a national-total problem, but is a standing step-up risk for the death series.

**The one truncation caveat:** W36 is missing Sunday 6 September, so its full-week total must be projected
(§4.1). Nothing else in the window is incomplete.

---

## 3. Countries included / excluded

**Included:**

* **DRC** — `status: active`, last confirmed case **2026-09-05**, six affected provinces (Ituri, North
  Kivu, Haut-Uélé, Tshopo, South Kivu, Bas Uélé). Geographic expansion **resumed** after the late-August
  pause: 60 of 151 health zones on each of 27 Aug – 3 Sep, then **Kayna (North Kivu) on 4 September, the
  country's only newly affected health zone of the day**, taking North Kivu to 16 of 34 and the national
  count to **61 of 151**. The primary object of this forecast.
* **Uganda** — **formally closed** (MoH declaration 2026-07-28; `spread_summary.json`
  `status: "ended"`, last confirmed case 2026-06-21). WHO report 15 (data 23 Aug) records **38 consecutive
  days without a case** and calls the status *controlled*. A strict reading of the inclusion rule ("not
  formally closed") would exclude it. I retain it, flagging the tension, because (i) the launching brief
  asks for DRC "and cross-border Uganda"; (ii) WHO's Rapid Risk Assessment of 20 August still rates the
  risk of further spread **high** for neighbouring countries sharing a land border with DRC, Uganda among
  them, and report 15 states the cross-border reintroduction risk remains; (iii) six previous rounds
  carried Uganda rows and comparability is requested. Its regime question is well posed as
  **P(renewed sustained transmission)** and its probabilities are set accordingly low.

**Excluded (and why):**

* **France** — single imported case (physician), `status: "ended"`; WHO report 15 records **50
  consecutive days** with no case since discharge on 4 July and declares it over under the 42-day norm.
  No secondary transmission.
* **Germany** — single US humanitarian worker infected in Bunia and medevaced to Frankfurt; record still
  carries `status: "active"` only because no onset/confirmation date is recorded. **Single imported case
  with no local transmission** and no numerical series; excluded under the inclusion rule, as in the
  previous two rounds.
* **South Sudan, Kenya, Central African Republic** — preparedness/at-risk only, no confirmed case.
* Bas Uélé, Tshopo, Ituri etc. are DRC provinces, not countries, and add no forecast row.

---

## 4. DRC — anchor and growth arithmetic

**Anchor:** 2026-09-05 — **6,604 cumulative confirmed cases, 3,175 cumulative confirmed deaths**
(crude case fatality 3,175/6,604 = **48.08%**).

### 4.1 Weekly (Mon–Sun) confirmed cases, and the W36 projection

| ISO week | Dates | Cases | WoW ratio |
|---|---|---|---|
| W31 | 27 Jul–2 Aug | 3,802 − 3,262 = **540** | 0.952 |
| W32 | 3–9 Aug | 4,381 − 3,802 = **579** | 1.072 |
| W33 | 10–16 Aug | 5,021 − 4,381 = **640** | 1.105 |
| W34 | 17–23 Aug | 5,584 − 5,021 = **563** (WHO report 15 confirms 563) | 0.880 |
| W35 | 24–30 Aug | 6,100 − 5,584 = **516** | 0.917 |
| **W36** | **31 Aug–6 Sep (6 of 7 days = 504)** | **projected 574 (range 559–599)** | **1.112** |

**W36 projection arithmetic.** Six observed days total 504 (mean 84.0/day). Sunday is systematically the
week's weakest day in this series; Sunday-value ÷ that week's daily mean gives 54/77.14 = 0.700 (2 Aug),
87/82.71 = 1.052 (9 Aug), 76/91.43 = 0.831 (16 Aug), 70/80.43 = 0.870 (23 Aug), 59/73.71 = 0.800 (30 Aug),
mean factor **0.851**. Solving 504 + 0.851m = 7m gives m = 6 Sep expectation 81.96/day, i.e. 6 Sep ≈ 70 and
**W36 ≈ 574**. A low Sunday (55) gives 559; a high one (95) gives 599. Every value in that range exceeds
W35's 516.

**Rolling non-overlapping 7-day windows (ISO-alignment-free), observation only, no projection:**
Aug 9–15 = 4,945 − 4,294 = **651** · Aug 16–22 = 5,514 − 4,945 = **569** · Aug 23–29 = 6,041 − 5,514 =
**527** · **Aug 30–Sep 5 = 6,604 − 6,041 = 563**. Ratios 0.874, 0.926, **1.068**.

**Trailing 7-day total, day by day (cum(D) − cum(D−7)):** ending 29 Aug **527**, 30 Aug **516**,
31 Aug **530**, 1 Sep **537**, 2 Sep **548**, 3 Sep **573**, 4 Sep **577**, 5 Sep **563**. The series
**bottomed at 516 on 30 August — the exact anchor date of last round's forecast — and rose on six of the
next seven days, peaking 11.8% above the trough.** The turn is visible in the observed data without any
projection.

**Growth arithmetic, cases** (r from ln(ratio)/n days; Rt proxy = exp(r × Tg), Tg = 14 d)
* 1 week (516 → 574): ratio 1.11240; ln = +0.10653; r = **+0.015219/day**; doubling 0.6931/0.015219 =
  **45.5 d**; **Rt proxy = exp(+0.21307) = 1.24**.
* 1 week, observation-only (527 → 563): ratio 1.06831; ln = +0.066077; r = **+0.009440/day**; doubling
  **73.4 d**; **Rt proxy = exp(+0.13216) = 1.14**.
* 2 weeks (563 → 574): ratio 1.01954; r = **+0.001382/day**; **Rt proxy = 1.02**.
* 3 weeks (640 → 574): ratio 0.89688; ln = −0.10883; r = **−0.005182/day**; **Rt proxy = 0.93**.
* 4 weeks (579 → 574): ratio 0.99136; r = **−0.000310/day**; **Rt proxy = 1.00**.
* 14-day comparison: Aug 10–23 = 1,203 over 14 d = **85.9/day**; Aug 24–Sep 5 = 1,020 over 13 d =
  **78.5/day** (−8.6%). **On a fortnightly view incidence is still below the preceding fortnight.**
* Daily mean: W33 91.4 → W34 80.4 → W35 73.7 → **W36 84.0 observed / 82.0 projected** (−12.0%, −8.3%,
  **+14.0%**).

**Read: the two-week decline has been arrested and reversed. Incidence is back inside — not above — the
515–640/week band this outbreak has occupied for six consecutive weeks.** The 1-week Rt proxy is 1.14–1.24,
but the 2-, 3- and 4-week proxies are 1.02, 0.93 and 1.00. The honest description of the *current* regime
is therefore **not** "renewed epidemic growth" and **not** "decline"; it is **a high, oscillating plateau
at roughly 550–600 cases/week with a fresh upward tilt of +7 to +12% in the last week**. A +12% week is
well inside this series' own noise (W32→W33 +10.5%, W33→W34 −12.0%, W30→W31 −4.8%).

### 4.2 Provincial decomposition — the driver has changed identity

Daily means, W35 (7 observed days) versus W36 (6 observed days):

| Province | W35 total | W35 /day | W36 (6 d) | W36 /day | ratio | W36 share |
|---|---|---|---|---|---|---|
| Ituri | 361 | 51.57 | **310** | **51.67** | **1.002** | 61.5% |
| North Kivu | 108 | 15.43 | **164** | **27.33** | **1.771** | **32.5%** |
| Haut-Uélé | 41 | 5.86 | 27 | 4.50 | 0.768 | 5.4% |
| Tshopo | 4 | 0.571 | 3 | 0.500 | 0.875 | 0.6% |
| Bas Uélé | 2 | 0.286 | 0 | 0.000 | 0.000 | 0.0% |
| **Total** | **516** | **73.71** | **504** | **84.00** | **1.140** | 100% |

**This is the analytical crux of the round, and it again reverses last round's crux.** Last round every
major province was flat or falling and I wrote that "the periphery breakout that dominated the 16 August
WHO analysis did not materialise". It has now materialised — in the province I explicitly named as the
biggest short-horizon uncertainty. **Ituri, holding 61.5% of W36 cases, is exactly flat (51.57 → 51.67
cases/day). North Kivu has risen 77.1% week-on-week and its share of national incidence has jumped from
20.9% to 32.5%**, reaching 36.0% of the day's national cases on 4 September. Haut-Uélé, flat for two
weeks, fell 23%.

WHO report 15's independent 21-day accounting (13 Jul–2 Aug versus 3–23 Aug) had already signposted this
exact composition shift, a fortnight before it showed in the national total:

* National: cases **−3.1%** — which WHO explicitly cautions "does not yet provide clear evidence of
  declining transmission", citing the small magnitude and the potential influence of reporting delays and
  retrospective reconciliation. *That caution has been vindicated.*
* Ituri: cases **−13.4%**, deaths −8.8%; share of new cases 84.0% → 75.1%.
* **North Kivu: cases +32.5%, deaths +15.1%; share 12.9% → 17.6%, deaths 18.7% → 21.9%.**
* **Haut-Uélé: cases +122.2%, deaths +85.2%** — the sharpest relative growth of any province.
* Ituri's decline was concentrated in a burnt-out founding focus: **Mongbwalu 223 → 50 cases**
  (−77.6%), Nizi 292 → 210, Lita 96 → 56, with Bunia 411 → 384 and Rwampara 271 → 258 barely moving; and
  it was **offset** by Bambu 33 → 63, Mangala 55 → 92, Nia-Nia 69 → 89.
* WHO's own situation interpretation of 23 August: the outbreak "continues to evolve into a more complex
  and geographically dispersed phase, in which **modest reductions in some established hotspots are being
  offset by intensification and emergence of transmission elsewhere**."

That sentence is a precise description of what W36 delivered.

### 4.3 Weekly confirmed deaths

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W31 | 1,707 − 1,437 = **270** | 0.912 |
| W32 | 2,011 − 1,707 = **304** | 1.126 |
| W33 | 2,378 − 2,011 = **367** | 1.207 |
| W34 | 2,680 − 2,378 = **302** (WHO report 15 confirms 302) | 0.823 |
| W35 | 2,950 − 2,680 = **270** | 0.894 |
| **W36** | **6 of 7 days = 225; projected 266** | **0.985** |

**W36 death projection.** Six observed days total 225 (mean 37.5/day). Sunday death factors
(Sunday ÷ weekly mean): 50/38.57 = 1.296, 51/43.43 = 1.174, 53/52.43 = 1.011, 38/43.14 = 0.881,
39/38.57 = 1.011; mean **1.075**. Solving 225 + 1.075m = 7m gives m = 37.97, i.e. 6 Sep ≈ 41 and
**W36 ≈ 266** (range ~248–290).

**Trailing 7-day death totals:** ending 29 Aug **269**, 30 Aug **270**, 31 Aug **292**, 1 Sep **295**,
2 Sep **286**, 3 Sep **271**, 4 Sep **272**, 5 Sep **264**. A flat band 264–295, mean 277 — no trend either
way. **Rolling non-overlapping windows:** Aug 9–15 **365** · Aug 16–22 **317** · Aug 23–29 **269** ·
Aug 30–Sep 5 **264**. Ratios 0.868, 0.849, **0.981**.

**Growth arithmetic, deaths**
* 1 week (270 → 266): ratio 0.98519; ln = −0.014925; r = **−0.002132/day**; **Rt proxy = 0.97**.
* 2 weeks (302 → 266): ratio 0.88080; ln = −0.126902; r = **−0.009064/day**; halving **76.5 d**;
  **Rt proxy = 0.88**.
* 3 weeks (367 → 266): ratio 0.72480; r = **−0.015327/day**; **Rt proxy = 0.81**.
* 4 weeks (304 → 266): ratio 0.87500; r = **−0.004769/day**; **Rt proxy = 0.94**.
* Daily mean: W33 52.4 → W34 43.1 → W35 38.6 → **W36 37.5 observed / 38.0 projected**.
* **Crude CFR turned down for the first time in the outbreak**: 48.36% (30 Aug) → 48.61% (31 Aug) →
  **48.62% (1 Sep, peak)** → 48.44% (2 Sep) → 48.09% (3 Sep) → 48.05% (4 Sep) → **48.08% (5 Sep)**. That is
  **−0.55 points in four days**, against +0.45 points in the preceding eight and +0.89 in the seven before
  that.
* Weekly deaths ÷ weekly cases: W33 57.3% → W34 53.6% → W35 52.3% → **W36 46.3%**.
* **Intra-CTE deaths roughly halved**: W35 270 − 171 = **99** in seven days; W36 14+7+9+6+9+9 = **54** in
  six days (63 pro-rated). Meanwhile **community deaths confirmed by post-mortem swab held at 171** in six
  days against 171 in seven.
* Recoveries accelerated: 1,383 (30 Aug) → **1,548 (5 Sep)** = 165 over six days = **27.5/day**, against
  W35's 1,383 − 1,215 = 168 over seven days = 24.0/day.

**Read: the death curve has flattened out of its two-week decline into a plateau at roughly 265/week.**
The 1-week Rt proxy is 0.97, the 2-week 0.88, the 3-week 0.81 and the 4-week 0.94 — i.e. the *decline* is
now confined to the 2–3-week look-back and has stopped in the last week. Compositionally the flat total
conceals two opposing moves: **intra-CTE deaths halved** (a genuine clinical-outcome gain, corroborated by
rising recoveries and the first CFR decline of the outbreak) while **community deaths held constant, so
the community share rose from 63.3% to 76.0%**.

### 4.4 Is the W36 case rise real, or a reporting artifact? (the central question)

Last round the question was whether a *fall* was real; I judged it "substantially real" and it did not
persist. This round the question is inverted, and the answer is **more clearly yes** than last round's was.

**Evidence that the rise is real transmission:**

1. **North Kivu laboratory positivity nearly doubled on fewer samples.** From the Africa CDC national
   laboratory breakdowns in the NPI record: 2 Sep **25 of 110 (22.7%)**, 3 Sep **25 of 176 (14.2%)**,
   4 Sep **31 of 189 (16.4%)** — combined **81 of 475 = 17.05%** at 158.3 samples/day, against 25–30
   August's **101 of 1,089 = 9.27%** at 181.5 samples/day. **Positivity +7.8 points on 13% fewer samples
   per day.** This is the single cleanest non-artifact indicator in the dataset and it is unambiguous.
   (For reference the NK trajectory is now 13.53% → 9.27% → 17.05%.)
2. **Yield per validated suspected case rose on a flat funnel.** Validated suspects 31 Aug–5 Sep: 454,
   348, 433, 345, 399, 286 = 2,265, mean **377.5/day** against W35's mean **374.5/day** (+0.8%, i.e. flat).
   Confirmations rose from 73.7 to 84.0/day. Yield per validated suspect therefore rose from
   73.7/374.5 = **19.68%** to 84.0/377.5 = **22.25%** (+13% relative). Last round the same ratio was
   *falling*, which was my strongest argument that the decline was real; the indicator has now reversed
   sign and I read it the same way in reverse.
3. **Alerts rose only 8.6%, less than confirmations rose.** Alerts 31 Aug–5 Sep: 2,445, 1,705, 2,610,
   1,792, 2,144, 1,628 = 12,324, mean **2,054/day**, against W35's mean **1,891/day**. Confirmations per
   alert rose 3.90% → **4.09%**. Alert volume alone cannot explain a 14% rise in confirmations.
4. **Geographic expansion resumed.** **Kayna (North Kivu) became newly affected on 4 September**, ending
   the seven-day pause at 60 health zones and taking the count to 61 of 151 (North Kivu 16 of 34).
5. **North Kivu's clinical burden stayed at or near record over-saturation for six consecutive days**:
   283/220 beds = **128.6% (31 Aug)**, 232/220 = 105.5% (1 Sep), 261/220 = 118.6% (2 Sep), 225/220 =
   102.7% (3 Sep), 237/220 = 107.7% (4 Sep), 253/220 = **115.0% (5 Sep)** — mean census 248.5 against
   ~223 in W35, with INSP noting on 2 September that "some patients are consequently being cared for in
   non-dedicated health-care facilities" and 54 admissions against 38 exits on 5 September. Last round I
   weighted the laboratory read over the bed census and treated the census as an accumulating stock. **The
   bed census was right and I was wrong**; this round both indicators agree and both point up.
6. **Urban Bunia is active again**: 31 confirmed cases on 2 September alone (cumulative 1,413 → 1,444),
   86 over six days. WHO report 15 had already flagged Bunia as the zone where "deaths rose 29.8% while
   reported cases fell 6.6%", i.e. suspected under-ascertainment of living cases — which is exactly the
   gap a testing catch-up would close.
7. **Control deteriorated sharply in Ituri across the same window**, which is a *cause*, not an artifact:
   * **IPC ring coverage collapsed** — 16/30 = 53.3% (31 Aug), 19/45 = 42.2% (1 Sep), 18/55 = 32.7%
     (2 Sep), 20 rings around 27 cases (3 Sep), **12/41 = 29.3% (4 Sep)**, **18/60 = 30.0% (5 Sep)** —
     against a W35 run of 39.0/62.0/51.9/87.9/73.3/47%. The *denominator* doubled from 30 to 60 identified
     rings while coverage halved.
   * **The unpaid-provider strike widened sharply**: four Ituri points of control on strike on 1 September
     (Nzebi, Pont Ituri, Makoko 2, Foner Mambasa), **eight on 2 September** (adding Frigo, Galay,
     Mabakese, Bey), leaving **only 1 of Ituri's 11 strategic crossings (9.09%) functional on 2, 3 and
     4 September**.
   * **Community trust broke down at scale on 5 September**: INSP records **2,581 refusals of screening
     and 2,998 refusals of handwashing in Ituri**, explicitly attributed to rumours that the water is
     poisoned and that the thermal scanner is harmful, plus 228 screening refusals in Haut-Uélé.
   * **Mandima was deprived of infection-prevention activities altogether for want of inputs** (5 Sep),
     and Ituri could distribute only 15 household IPC kits that day.
   * **Isolation refusals and absconding persisted**: 20, 20, 17, 21, 21, 21, 19 refusals of isolation per
     day 30 Aug–5 Sep, with two escapes at Rwampara and Nizi on 31 August (one of a detainee left without
     guard) and two suspected cases escaping at Mangala on 1 September.
8. **No batch, no re-sampling, no testing surge.** §2.2: the daily sums reconcile exactly to the
   cumulative differences on both metrics; provincial sums close exactly; Ituri's lab positives equal
   Ituri's new confirmations every day; no reconciliation note appears for any September day in the
   data-quality record; Ituri sample volume rose only 6.1% (281 → 298/day) and North Kivu's fell 13%.

**Evidence that part of the rise is fragile or artefactual:**

1. **Ituri — 61.5% of the epidemic — is genuinely flat, not rising.** 51.57 → 51.67 cases/day; positivity
   19.83% (17–22 Aug) → 17.79% (25–30 Aug) → **17.33% (31 Aug–5 Sep: 310 positives of 1,789 samples)**, a
   slow easing that has flattened rather than reversed. Ituri's bed census also fell (W35 mean 529.6 →
   W36 mean 496, 44.4–57.7% of 978 beds). **The national rise rests entirely on one province holding a
   third of the epidemic.**
2. **The rise does not break the band.** W36's 574 is below W33's 640 and equal to W32's 579. The 14-day
   comparison is still −8.6%. A single +12% week in a series whose recent weeks ran 540, 579, 640, 563,
   516 is inside its own noise, and this series has reverted before (W31's 540 was 4.8% below W30's 567,
   then went 579 → 640).
3. **Sunday 6 September is unobserved.** W36's 574 is a projection from six days and a five-week Sunday
   factor of 0.851. If 6 September comes in very low the ratio falls toward 1.08; it cannot fall below
   ~1.08 on any plausible Sunday value, so the *direction* is robust even though the magnitude is not.
4. **Right-truncation with a documented history of upward revision.** 5 September's 82 is the newest and
   most revision-prone figure; past late days have been revised up (Makiso-Kisangani +1 on 15 Aug, Tshopo
   +1 on 19 Aug, Haut-Uélé +1 on 22 Aug). Here revision would push W36 *higher*, reinforcing the rise.
5. **Haut-Uélé fell 23% but is the least trustworthy series.** WHO report 15 puts it at +122.2% over
   21 days and confirms **no standardised Ebola treatment centre operational across its six affected
   health zones**; its contact follow-up averaged 64% over the week to 23 August and stood at 80.0%
   (471 of 589) on 2 September; four points of control were not reporting and point-of-entry completeness
   was 64%. A 23% weekly fall from such a base is as likely to be non-reporting as control.
6. **The mixture is unstable in both directions**, which is the real reason no regime commands a majority
   (§4.6).

**Verdict.** The W36 rise is **real, localised and compositional, not artefactual**: North Kivu positivity
nearly doubled on fewer samples, yield per validated suspect rose on a flat funnel, a new health zone was
reached, bed over-saturation persisted at 103–129% for six days, and Ituri's control indicators
deteriorated markedly. But it is **a return to the middle of a six-week band, not a breakout above it**.
The honest regime read is **"a high, oscillating plateau of roughly 550–600 cases/week that has just
tilted up by 7–12%, driven by a 77%/week North Kivu surge offsetting a flat Ituri, with the death curve
one lag behind and flat at ~265/week."**

### 4.5 Other confounders that could move the reported curve without a transmission change

1. **Ituri's post-mortem swab coverage is poor and volatile, and death alerts are rising.** Ituri's
   safe-burial pillar 31 Aug–5 Sep: 93 alerts/61 swabbed (65.6%, 10 failures, 9 bodies unswabbable);
   **126 alerts/65 swabbed (51.6%, 42 failures, 42 bodies unswabbable for community resistance — a sharp
   rise from nine on each of 30 and 31 August)**; 91/56 (61.5%, 11 unswabbable); 83/48 (57.8%, 9
   unswabbable); 80/52 (65.0%, 7 unswabbable); **104/56 (53.8%, 30 unswabbable)**. Totals: **577 death
   alerts (96.2/day, up from ~89/day in W35), 338 swabbed (58.6%) and 108 bodies unswabbed for community
   resistance in six days.** Because a majority of confirmed deaths are post-mortem swabs, this
   mechanically suppresses confirmed deaths, and a swab catch-up would step the series straight up. This
   is the strongest single argument that the *flat* death curve understates true mortality.
2. **North Kivu's swab coverage, by contrast, is near-perfect** — 45 of 46 (97.8%) on 3 September, 44 of
   44 (100%) on 4 September, 43 of 43 (100%) on 5 September, with security accompaniment at Katwa. So
   North Kivu's rising deaths are being captured while Ituri's are not: the *provincial* death mix is
   biased toward the province with better ascertainment, which flatters the national flatness.
3. **The unallocated-death block keeps growing**: 329 (30 Aug) → 366 (5 Sep) Ituri treatment-centre deaths
   "to be allocated" by health zone, and WHO report 15 separately notes 250 cumulative deaths unassigned
   as of 23 August and warns that this limits interpretation of health-zone mortality. A reconciliation
   batch is a standing step-up risk in the death series.
4. **Points of entry are structurally broken in the epicentre and got worse**: only 1 of Ituri's 11
   strategic crossings functional on 2, 3 and 4 September; eight of its points of control on strike on
   2 September; national point-of-entry reporting completeness 83.7% (30 Aug) → 76.3% (31 Aug) → 79.1%
   (1 Sep) → 82% (2 Sep); Haut-Uélé at 64% with four points not reporting; Bas-Uélé at 55%.
5. **South Kivu stopped reporting entirely for 3 September** (INSP marking all alert indicators "not
   available"), and its isolation census rose from 8 patients (31 Aug, 1 Sep) to 16 (4 Sep) and 17 (5 Sep)
   of 25 beds despite no confirmed case since 29 May — a quiet watch item.
6. **Insecurity and access remain two-sided.** WHO report 15 records volatile conditions in eastern DRC
   with armed clashes, attacks on health services and displacement, and notes that **AFC/M23 has announced
   restrictions on movement to and from Ebola-affected government-controlled areas** whose operational
   implications are still being assessed. Two Ituri ambulances were out of order on 5 September; referral
   and patient transport remain constrained. These sustain transmission while suppressing reported counts.
7. **Vaccination scaled up 13-fold but is now out of doses and still absent from the epicentre.**
   Cumulative ERVEBO vaccinations rose from ~142 (27 Aug) to **1,834 by 3 September (1,375 in Tshopo, 459
   in Bas-Uélé)**, then to 486 and finally **500 in Bas-Uélé on 5 September, at which point INSP reports
   the residual stock is zero** (484 of 500 encoded in DHIS2, 104 minor AEFIs, no serious event). Against a
   national supply of **2,000 doses**, the campaign is essentially exhausted. It remains confined to
   **Tshopo and Bas-Uélé, which produced 3 of W36's 504 cases (0.6%)**; Ituri and North Kivu — 94% of the
   epidemic — still have **no vaccination at all**, and Haut-Uélé's advanced-strategy teams reported no
   mobility on 3 September. **This is a downward revision to the `peak_decline` case relative to last
   round**, when I raised it on the prospect of extension to the epicentre. There is still no ring
   vaccination anywhere; PARTNERS (MBP134/remdesivir) and EBO-PEP (obeldesivir PEP) remain trials, and the
   Oxford ChAdOx1 BDBV Phase I is a 50-adult safety study.
8. **Genuine capacity gains do exist and cut the other way.** WHO report 15: consolidated treatment and
   transit facilities rose from **33 to 49** and bed capacity from **1,184 to 1,308 active beds**, national
   occupancy 64.7%. Contact follow-up is now consistently above the 85% threshold — 88.0% (31 Aug), 89.0%
   (1 Sep), 86.5% (2 Sep), 88.5% (3 Sep), 85.9% (4 Sep), 85.7% (5 Sep), mean **87.3%** against W35's 84.0%
   — on a contact base averaging 23,155 (25,560, 18,784, 20,711, 24,497, 25,500, 23,880). Ground was being
   levelled for a Mangala treatment centre and prospected for a Musienene centre in North Kivu.
9. **Health-worker transmission remains substantial**: WHO report 15 records **155 confirmed infections
   and 45 deaths among health workers**, underscoring persistent health-care-associated transmission.

### 4.6 Regime definitions applied to DRC this round (revised again, deliberately)

The anchor trajectory is redefined for the third consecutive round, because the observed state has changed
again. It is now:

> **a high, oscillating plateau in the 515–640 cases/week band (six consecutive weeks: 540, 579, 640, 563,
> 516, ~574) that has just tilted up by 7–12% off its 30-August trough, 1-week case Rt proxy 1.14–1.24 but
> 2-/3-/4-week proxies 1.02 / 0.93 / 1.00; driven by North Kivu +77%/week (positivity 9.3% → 17.1%)
> against a flat Ituri (51.6 → 51.7 cases/day, positivity 17.8% → 17.3%). Deaths flat at ~265/week
> (W34 302 → W35 270 → W36 ~266), 1-week Rt proxy 0.97, 2-week 0.88.**

Because the current regime is a *plateau with an upward tilt*, the mapping of the four buckets shifts:

* `continued_trend` — the band holds and the mild upward tilt continues or fades into oscillation: weekly
  incidence at the horizon roughly **520–660 cases** with a week-on-week ratio in about [0.95, 1.15], no
  marked acceleration, no clear peak-and-decline, and no *established* two-week flat. Deaths **240–300**.
* `plateau` — the tilt is **arrested and the curve goes genuinely flat**: weekly ratio ~0.95–1.05 for two
  consecutive weeks *and* the level within about ±6% of the anchor week (cases ~545–615; deaths ~250–280).
  Net near-zero change versus now, and a substantial change relative to a tilting anchor.
* `peak_decline` — a **clear peak followed by sustained decline**: weekly ratio ≤ ~0.85 for two consecutive
  weeks, or a level at the horizon ≲ **470 cases / ≲ 215 deaths** per week (≥ −20% on the anchor week) and
  still falling. Requires the North Kivu surge to break *and* Ituri to resume declining.
* `reacceleration` — a **substantial upward change**: weekly cases at the horizon above ~**700** (≥ +20% on
  the anchor week and a new outbreak record, above W33's 640), or two consecutive weeks each ≥ +12%;
  equivalently North Kivu reaching ≥ 250/week sustained, a Bunia/urban or Haut-Uélé breakout, a seventh
  province, or (for deaths) a swab catch-up or reconciliation batch above ~330/week.

**Central mixture projection for W37, as a sanity check.** Apportioning W36's projected 574 by observed
shares (Ituri 353, North Kivu 187, Haut-Uélé 31, other 3) and applying plausible factors:

* *Central* — Ituri ×0.98 (flat; positivity 17.3%, but rings at 29–30% and 8 of 11 points of control on
  strike), North Kivu ×1.35 (surging, but a 77% doubling cannot persist on a 220-bed base at 115%),
  Haut-Uélé ×1.15 (no treatment centre; WHO +122%/21 d), other ×1.5 → 346 + 252 + 36 + 5 = **639**,
  ratio **1.11**: `continued_trend` at its upper edge.
* *Control-gain* — Ituri ×0.88, North Kivu ×1.00, Haut-Uélé ×0.90 → 311 + 187 + 28 + 3 = **529**, ratio
  **0.92**: `continued_trend` shading into `plateau`.
* *Breakout* — Ituri ×1.10, North Kivu ×1.60, Haut-Uélé ×1.40 → 388 + 299 + 43 + 5 = **735**, ratio
  **1.28**: `reacceleration`.
* *Turn* — Ituri ×0.80, North Kivu ×0.80, Haut-Uélé ×0.80 → 282 + 150 + 25 + 2 = **459**, ratio **0.80**:
  `peak_decline`.

The three most plausible mixtures span **529–735 (ratio 0.92–1.28)** — wider and centred higher than last
round's 420–564 (0.81–1.09). That width is why `continued_trend` stays modal but sheds mass quickly, why
`reacceleration` is raised from 0.13–0.14 to 0.17–0.19, and why `peak_decline` is held to a modest 0.12
at +1.

### 4.7 DRC probabilities and their justification

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-13 | 8 | 0.55 | 0.16 | 0.12 | 0.17 | 0.45 |
| +2 | 2026-09-20 | 15 | 0.47 | 0.17 | 0.17 | 0.19 | 0.53 |
| +3 | 2026-09-27 | 22 | 0.42 | 0.17 | 0.22 | 0.19 | 0.58 |
| +4 | 2026-10-04 | 29 | 0.38 | 0.17 | 0.27 | 0.18 | 0.62 |

* **`any_substantial_change` is revised *down* slightly at every horizon** (0.48→0.45, 0.55→0.53,
  0.60→0.58, 0.64→0.62). The reason is not complacency but a change in what the anchor *is*. Last round I
  defined the anchor as a fresh two-week decline and the salient question was whether it would persist; it
  did not. Defined instead as the six-week 515–640 band that has now survived a dip and a rebound, the
  anchor has demonstrated genuine mean-reverting persistence: five of the last five week-on-week ratios
  (0.952, 1.072, 1.105, 0.880, 0.917, 1.112) sit inside ±13% and none has broken the band. "No substantial
  change" is the modal outcome precisely because this curve keeps oscillating without breaking out.
* **`continued_trend` decays 0.55 → 0.38** because the composition is unstable in both directions. A
  province growing 77%/week cannot hold that rate for a month without breaking the band upward; a
  bed base of 220 saturated at 115% cannot absorb it either. Equally, Ituri's 61.5% weight is flat with
  easing positivity and a burnt-out founding focus (Mongbwalu −77.6% over 21 days), so a downward break is
  live. Holding *exactly* this shape for four weeks is the single most likely outcome but not a probable
  one at long lead.
* **`reacceleration` is raised to 0.17–0.19 from last round's 0.13–0.14** and now exceeds `plateau` and
  (at +1/+2) `peak_decline`. The justification is entirely concrete: North Kivu +77.1% week-on-week with
  positivity 9.27% → 17.05% on 13% fewer samples/day; NK share of national incidence 20.9% → 32.5% and
  36.0% of the day's cases on 4 September; **Kayna newly affected on 4 September**, ending the expansion
  pause; six consecutive days at 102.7–128.6% bed occupancy with 54 admissions against 38 exits; Katwa 41
  cases and Butembo 30 cases in five days at CFRs of 65.4% and 69.6%; WHO report 15's independent +32.5%
  for NK and **+122.2% for Haut-Uélé** over 21 days; Bunia's 31-case day; and, on the response side, Ituri
  IPC rings at 29–30% with the ring denominator doubled to 60, eight of eleven points of control on
  strike, Mandima without IPC inputs and 2,581 screening refusals driven by poisoned-water rumours. It
  stops at 0.19 rather than going higher because a national week above 700 has never happened, Ituri would
  have to stop being flat, and the 14-day comparison is still −8.6%.
* **`peak_decline` climbs 0.12 → 0.27 but is deliberately low at +1.** At 8 days it would require the
  curve to fall ≥20% in one week from a level it has just risen to, which nothing in the data supports —
  hence 0.12, below last round's 0.15. By +4 the supporting mechanisms are real: Ituri's founding foci
  burning out (Mongbwalu 223 → 50, Nizi 292 → 210, Lita 96 → 56), treatment facilities 33 → 49 and beds
  1,184 → 1,308, contact follow-up now consistently 86–89% against 82–86% in the week to 23 August, Ituri
  positivity easing to 17.3% on a 6% larger denominator, Ituri's census down to 44–58% of 978 beds, the
  first CFR decline of the outbreak, intra-CTE deaths halved, recoveries up 15%, and the natural history of
  a 16-week-old epidemic. It is capped at 0.27 (down from 0.33) because **the vaccination lever has weakened,
  not strengthened**: the 2,000-dose ERVEBO supply is exhausted, Bas-Uélé's residual stock is zero, and
  Ituri and North Kivu still have none.
* **`plateau` is flat at 0.16–0.17.** It is the home of the "North Kivu's surge is absorbed by Ituri's
  decline and the national curve simply goes flat at ~570" scenario — close to the control-gain mixture
  (529, ratio 0.92). It does not rise with horizon because a genuinely flat reading only survives if
  neither side wins, which gets less likely with time.
* Non-monotonicity is permitted and used: `continued_trend` falls, `peak_decline` rises, `plateau` is flat
  and `reacceleration` rises then eases at +4 as mass migrates to `peak_decline`.

**Deaths** — same direction, damped and lagged; every death regime-change probability is strictly below the
case one at the same horizon, as the case-to-death lag requires.

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-13 | 8 | 0.60 | 0.13 | 0.11 | 0.16 | 0.40 |
| +2 | 2026-09-20 | 15 | 0.52 | 0.15 | 0.14 | 0.19 | 0.48 |
| +3 | 2026-09-27 | 22 | 0.45 | 0.16 | 0.20 | 0.19 | 0.55 |
| +4 | 2026-10-04 | 29 | 0.41 | 0.17 | 0.25 | 0.17 | 0.59 |

* **`continued_trend` is more strongly modal than for cases at +1 (0.60 vs 0.55)** because the death curve
  is the flattest object in the dataset — trailing 7-day totals of 269, 270, 292, 295, 286, 271, 272, 264
  over eight consecutive endings, a band of ±6% around 277 — and a flat series' one-week persistence base
  rate is high. `any_substantial_change` is below cases at every horizon (0.40<0.45, 0.48<0.53, 0.55<0.58,
  0.59<0.62).
* **The distribution of the change mass differs from cases: `reacceleration` (0.16–0.19) outranks
  `peak_decline` until +3.** Three death-specific forces push up. (i) **The lag.** Cases rose 14% in daily
  mean in W36; deaths follow by 1–3 weeks, so W37–W39 deaths mechanically inherit that rise whatever
  transmission does now. (ii) **The lethality mix is shifting toward the deadliest province.** North Kivu's
  provincial CFR is **65.9%** (659 of 1,000 on 5 September), the highest of any province, against Ituri's
  ~45%; NK's share of national incidence jumped 20.9% → 32.5%, so the same national case count now
  generates more deaths. Katwa is at 65.4% and Butembo at 69.6%. (iii) **Ascertainment suppression is
  reversible upward.** The community-death share rose from 63.3% to **76.0%**; Ituri swabbed only 58.6% of
  577 death alerts in six days with **108 bodies unswabbed for community resistance** (42 on 1 September,
  30 on 5 September), and 366 Ituri treatment-centre deaths await allocation. A swab catch-up or a
  reconciliation batch steps the series straight up.
* **Countervailing, and why `peak_decline` still climbs to 0.25:** intra-CTE deaths roughly halved (99 in
  W35 → 54 in six days of W36); recoveries rose from 24.0 to 27.5/day; weekly deaths ÷ weekly cases fell
  52.3% → 46.3%; **the crude CFR turned down for the first time in the outbreak**, from a 48.62% peak on
  1 September to 48.08% on 5 September; treatment beds rose 1,184 → 1,308 and facilities 33 → 49; North
  Kivu's own CFR is easing from its 71.4% peak; and the 2- and 3-week death Rt proxies remain 0.88 and
  0.81. If cases turn at +1/+2, deaths follow at +3/+4 — which is why `peak_decline` overtakes
  `reacceleration` from +3.
* **`plateau` rises gently 0.13 → 0.17** because "deaths simply stay at 260–280 while cases move" is
  precisely the current state, and it becomes a more distinctive reading the longer it lasts.

---

## 5. Uganda — anchor and read

**Anchor:** 2026-07-28 — **20 cumulative confirmed cases, 2 confirmed deaths**
(`numerical_data_uganda_cases.csv` last row; `numerical_data_uganda_numerical_values.csv` row 3). The daily
case file is unchanged for a **seventh** consecutive round and the cross-section is **fully frozen for a
second** (no new row, no changed cell). Standing values: `active_contacts_under_follow_up` **0**;
`contacts_completed_21_day_follow_up` **821** of `contacts_listed_all_time` **831**; `current_admissions`
**0**; `recoveries` **18**; `cumulative_deaths` **2** (18 + 2 = 20, every case resolved);
`alerts_verified` 594 of 604; `travellers_screened` 5,465; `imported_cases` 15, `local_cases` 5;
`total_persons_tested` 3,525 → cumulative positivity 20/3,525 = **0.567%**.

Arithmetic: last new confirmed case **2026-06-21** (cumulative 19 → 20). From 2026-06-22 to the anchor
there are **37 consecutive zero days**; to forecast_date 2026-09-08, **79 days = 11.3 weeks**. Weekly
incidence has been 0 for eleven consecutive weeks, so no ratio, no r, Rt undefined/0 in the reported data.
The second confirmed death dates to 2026-05-28, **103 days = 14.7 weeks** before forecast_date.

**Status: formally ended** (MoH declaration 2026-07-28; `spread_summary.json` `status: "ended"`). WHO
report 15 (data 23 Aug) records **38 consecutive days without a new confirmed case** since the last patient
was discharged on 16 July, all contacts having completed follow-up with no further cases, and classifies
the status *controlled*, with 20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable
death (21 cases, 3 deaths, CFR 14.3%) retained as historical totals. The salient regime change is therefore
`reacceleration` = a **re-introduction that seeds renewed sustained transmission**.

### 5.1 Balance of forces — a small upward revision this round

*Upward:*
* **The DRC source epidemic has stopped declining and is rising again** (W35 516 → W36 ~574). This
  reverses the single largest downward argument of last round.
* **North Kivu is now the accelerating province** (+77.1%/week; positivity 9.27% → 17.05%; **Kayna newly
  affected 4 September**; 16 of 34 health zones; CFR 65.9%). North Kivu feeds the **Beni–Kasindi** corridor
  into western Uganda (Bwera/Kasese), one of the routes WHO named explicitly in report 11 alongside
  Ariwara–Aru–Mahagi, Bunia–Nizi–Mahagi and Bunia–Tchomia (Lake Albert).
* **Tchomia has resumed confirming** — last confirmed case now **2026-09-03** (2 cases on 2 Sep, 1 on
  3 Sep; cumulative 57 → 60 cases, 25 deaths), the Lake Albert health zone directly opposite Uganda and
  host of the jointly run Kasenyi laboratory. Its drip is up from 2 in W35 to 3 in W36.
* The DRC source epidemic is **8.3% larger** than at the last anchor (6,604 vs 6,100 cumulative) and
  **6.3x** its size on the date of Uganda's last case (1,048 on 21 Jun).
* **WHO's Rapid Risk Assessment of 20 August** maintains the risk of further spread as **very high** within
  DRC and **high** for neighbouring countries sharing a land border with it, Uganda among them; report 15
  states the cross-border reintroduction risk remains because of continued high transmission in eastern DRC.
* **DRC-side border-network continuity degraded sharply**: only **1 of 11 Ituri strategic crossings
  (9.09%)** functional on 2, 3 and 4 September; **eight of Ituri's points of control on strike on
  2 September** for non-payment; four Haut-Uélé points of control not reporting; national point-of-entry
  reporting completeness 76–84%; and on 5 September **2,581 refusals of screening in Ituri** plus 228 in
  Haut-Uélé, driven by poisoned-water rumours.
* **Traveller volumes remain enormous**: 255,169 movements on 3 September (Ituri 128,085) at ~98%
  screening; WHO report 15 records 247,670–318,703 travellers screened per day in the week to 23 August at
  97.5–98.6% coverage with 28 alerts detected 17–22 August.
* **Absconding continues in the epicentre**: two escapes at Rwampara and Nizi (31 Aug), two suspected cases
  escaping at Mangala (1 Sep), and 17–21 refusals of isolation per day — mobile undetected infections.
* Uganda's own post-closure surveillance is **not re-reported in repo after 28 July**, so the observed zero
  may be partly stale rather than genuinely observed.

*Downward:*
* **Eleven consecutive weeks with zero importations** despite a source epidemic that has grown 6.3x.
* **The two West Nile corridor zones nearest Uganda are quiet and unchanged for a third round**: Ariwara's
  last confirmed case is still **2026-08-17** (19 days before the anchor) and Mahagi's still
  **2026-07-27** (40 days). **Aru is also unchanged at 2026-08-28** — no new Aru case in the eight days to
  the anchor, so last round's one genuinely new upward signal has not extended.
* **WHO report 15 names Mahagi, Adja, Boga and Kambala (all Ituri) among ten previously affected health
  zones that reported no confirmed case during the 21 days to 23 August** — the Uganda-border zones
  specifically are among the quiet ones.
* **Ituri, the province adjacent to Uganda, is flat-to-easing** (51.57 → 51.67 cases/day; positivity
  19.83% → 17.79% → 17.33%), and its census fell on a fixed 978-bed base.
* The **42-day clock is complete**, the MoH has declared the outbreak over, and Uganda holds zero active
  contacts, zero admissions, all 20 cases resolved, cumulative positivity 0.567%, two mobile laboratories
  at Bwera and Arua, a finalised national response plan and rapid risk assessment, activated PHEOC and
  regional EOCs (Fort Portal, Arua, Yumbe, KCCA, Kabale, Hoima) and activated National and District Task
  Forces across 31 high-risk districts, with 26 districts classified very high risk and 18 high risk.

**Explicit hazard arithmetic.** Detected-importation hazard set at **λ ≈ 0.07/week**, up from last round's
0.06: the source epidemic re-accelerating, the Beni–Kasindi-feeding province surging, Tchomia resuming and
DRC border control collapsing pull up; the eleven-week zero streak, quiet Mahagi/Ariwara/Aru and a flat
Ituri pull down. (For reference: two detected introductions in the ~5.3 weeks from 15 May to 21 June would
give 0.38/week; pooling all 16.6 weeks from 15 May to forecast_date gives 2/16.6 = 0.12/week; a Poisson
upper bound on 0 events in 11.3 weeks alone still admits ~0.27/week. This remains the least
well-constrained number in the forecast.)

Time from forecast_date to horizons: 5, 12, 19, 26 days = 0.714, 1.714, 2.714, 3.714 weeks.
P(≥1 detected importation) = 1 − exp(−0.07w) = **0.049, 0.113, 0.173, 0.229**.

* `reacceleration` = P(importation) × P(seeds sustained transmission *visible in the reported series* by the
  horizon), discounting at short lead for incubation plus confirmation of a *secondary* case: factors
  ≈ 0.10, 0.25, 0.35, 0.42 → 0.005, 0.028, 0.061, 0.096; plus ~0.004 for an already-circulating undetected
  chain (small — 42 days complete, 3,525 tests, no positive — but the in-repo Ugandan series is six weeks
  stale) → **0.01, 0.03, 0.07, 0.10** (0.01 held as a floor).
* `plateau` = an isolated re-introduced case reported without onward growth — a level shift off zero
  netting to near-zero change ≈ P(importation) × P(no sustained spread) × 0.7, the 0.7 allowing for
  weekly-snapshot reporting lag, for a Congolese case detected at the border being attributed to DRC, and
  for Uganda's frozen in-repo series → 0.049×0.90×0.7 = 0.031; 0.113×0.75×0.7 = 0.059;
  0.173×0.65×0.7 = 0.079; 0.229×0.58×0.7 = 0.093 → **0.03, 0.06, 0.08, 0.09**.
* `peak_decline` = a small flare that has already peaked and is receding at the horizon, requiring both a
  flare and its resolution ≈ **0.01, 0.01, 0.02, 0.02**.
* A formal end-of-outbreak declaration is **not** a regime change in the incidence curve and is excluded
  (it has already happened).

### 5.2 Uganda probabilities

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-13 | 47 | 0.95 | 0.03 | 0.01 | 0.01 | 0.05 |
| +2 | 2026-09-20 | 54 | 0.90 | 0.06 | 0.01 | 0.03 | 0.10 |
| +3 | 2026-09-27 | 61 | 0.83 | 0.08 | 0.02 | 0.07 | 0.17 |
| +4 | 2026-10-04 | 68 | 0.79 | 0.09 | 0.02 | 0.10 | 0.21 |

Held at 0.05 at +1 (the zero streak has extended by another week) and **raised at the long end
(0.19 → 0.21 at +4)**, reversing last round's trim, because the DRC source epidemic is rising again, North
Kivu (Beni–Kasindi) is the accelerating province, Tchomia has resumed confirming and only 1 of Ituri's 11
strategic crossings is functional with eight points of control on strike — partly offset by quiet
Aru/Ariwara/Mahagi and a flat Ituri.

**Deaths** (a change requires a *new* death in a country whose last confirmed death was 2026-05-28, 14.7
weeks before forecast_date; Uganda's own case fatality among confirmed cases is 2/20 = 10%, though DRC's
current 48.1% — and North Kivu's 65.9% — means an imported late-presenting case could well be fatal, so a
death change is strictly rarer and later than a case change)

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-09-13 | 47 | 0.97 | 0.01 | 0.01 | 0.01 | 0.03 |
| +2 | 2026-09-20 | 54 | 0.95 | 0.02 | 0.01 | 0.02 | 0.05 |
| +3 | 2026-09-27 | 61 | 0.92 | 0.03 | 0.01 | 0.04 | 0.08 |
| +4 | 2026-10-04 | 68 | 0.90 | 0.03 | 0.01 | 0.06 | 0.10 |

---

## 6. Leading indicators to watch (would revise these numbers fastest)

1. **North Kivu positivity against North Kivu sample volume — now the single most important series.**
   81 positives of 475 samples (17.05%) on 2–4 September against 101 of 1,089 (9.27%) on 25–30 August.
   Two more days above ~20% on ≥150 samples/day would push `reacceleration` above 0.25 at +1/+2; a return
   below ~10% would move that mass to `plateau`.
2. **Whether North Kivu weekly confirmations break 250.** NK ran 108 in W35 and ~191 pro-rated in W36.
   Two consecutive weeks ≥250 would take the national total out of the six-week band and make
   `reacceleration` modal at +2/+3.
3. **Whether Ituri stays flat.** 51.57 → 51.67 cases/day; positivity 19.83% → 17.79% → 17.33% on 281 → 298
   samples/day. Ituri holds 61.5% of the epidemic: it is the arithmetic difference between `plateau` and
   `reacceleration`. Two weeks below ~14% positivity on ≥300 samples/day would raise `peak_decline` above
   0.30 even with North Kivu surging.
4. **Ituri IPC ring coverage and the ring denominator.** Coverage collapsed to 29.3% (4 Sep) and 30.0%
   (5 Sep) while the identified-ring denominator doubled from 30 to 60. A return above ~70% sustained
   would be the first durable control gain of the outbreak; continued coverage near 30% on a rising
   denominator is the clearest mechanical driver of further spread.
5. **The Ituri strike and the points of control.** Four points on strike (1 Sep) → eight (2 Sep), with
   only 1 of 11 strategic crossings functional. Resolution would matter both for transmission and for
   cross-border risk; further widening is a step-change risk.
6. **Community-death share and Ituri swab coverage.** 76.0% of W36 deaths were community deaths (up from
   63.3%); Ituri swabbed 338 of 577 death alerts (58.6%) with **108 bodies unswabbed for community
   resistance** in six days. A sustained fall in the community share below ~45% would be the classic
   precursor of a genuine mortality turn; continued swab failure means the flat death curve understates
   true mortality and a catch-up would step it up.
7. **The unallocated Ituri death block.** 329 (30 Aug) → 366 (5 Sep), with WHO separately noting 250
   unassigned as of 23 August. A reconciliation batch would move the death series without any transmission
   change and should be read as an artifact, not a regime change.
8. **Whether 4–5 September are revised up.** 82 on 5 September is the newest and most revision-prone
   figure. Upward revision would push W36 above 574 and reinforce the rise.
9. **Geographic expansion.** 61 of 151 health zones after **Kayna (North Kivu, 4 Sep)** ended a seven-day
   pause. A seventh province, or a resumption of ~1 new zone/day, would be a step change.
10. **Community trust in Ituri.** 2,581 refusals of screening and 2,998 of handwashing on 5 September,
    driven by poisoned-water and thermal-scanner rumours, plus 17–21 isolation refusals/day and escapes at
    Rwampara, Nizi and Mangala. Deterioration sustains transmission while suppressing detection.
11. **Vaccination — now a *negative* watch item.** 1,834+ vaccinated with ERVEBO by 3 September against a
    2,000-dose national supply, Bas-Uélé's residual stock **zero** on 5 September, all of it in Tshopo and
    Bas-Uélé (0.6% of W36 cases), none in Ituri or North Kivu, and Haut-Uélé's teams immobile. **Arrival of
    new doses, or any extension to Ituri or North Kivu, or a move from frontline-worker to ring
    vaccination, would raise `peak_decline` materially at +3/+4**; continued exhaustion holds it down.
12. **A new WHO weekly.** Report 15 (data 23 Aug) is in repo and cross-validates the series exactly, but it
    is 13 days behind the anchor and **predates the entire North Kivu surge**. Reports 16 (data 30 Aug) and
    17 (data 6 Sep) are the best available independent cross-check on W35 and W36 and their absence is the
    main remaining evidential gap.
13. **South Kivu.** No confirmed case since 29 May, but its isolation census rose 8 → 16 → 17 of 25 beds
    (31 Aug–5 Sep) and it transmitted nothing at all for 3 September. A seventh-province or a South Kivu
    resumption would be a step change.
14. **Uganda:** whether Tchomia's drip continues and reaches Kasenyi/Bwera/Arua; whether the Beni–Kasindi
    corridor produces a Ugandan alert; any positive among cross-border truck drivers; whether Aru, Ariwara
    or Mahagi resume; whether the Ugandan files unfreeze past 28 July; and the operational effect of the
    AFC/M23 movement restrictions.

## 7. Key uncertainties

* **The largest uncertainty is whether North Kivu's 77%/week surge continues, stalls or is a catch-up
  burst.** The evidence for a real surge is strong (positivity 9.27% → 17.05% on 13% fewer samples/day,
  a new health zone, six days at 102.7–128.6% bed occupancy, 54 admissions against 38 exits, WHO's
  independent +32.5% over 21 days). Against that, a 220-bed base cannot absorb much more, and Katwa and
  Butembo have been active since June, so some of the rise may be a testing and isolation catch-up on a
  pre-existing stock. **Last round I weighted the laboratory read over the bed census in North Kivu and
  called it an accumulating stock; that was wrong, and the census was the better leading indicator.** I
  have moved accordingly, but not all the way — the national curve has not left its band.
* **The anchor trajectory has been redefined for the third consecutive round** (growth → plateau → decline
  → plateau-with-tilt). The redefinition is forced by the data, but it means this round's
  `continued_trend` is not the same object as last round's. Carrying forward last round's "established
  decline" definition would have classified W36 as `reacceleration` outright; defining the anchor as the
  six-week oscillating band instead puts a +11% rebound week inside `continued_trend`. **This is the single
  most consequential judgement in the forecast and readers should weight it explicitly.**
* **Calibration lesson recorded.** Last round's modal call was that a two-week 8–12%/week decline would
  persist, with `peak_decline` overtaking `plateau` from +2. The decline did not persist: the trailing
  7-day total bottomed on the anchor date itself and rose 11.8% over the next five days. The falling-yield
  and falling-positivity indicators that justified the call were real but described a *composition* that
  was already shifting; I under-weighted the province-level mixture instability that WHO's 16 and 23 August
  reports had both flagged. This round I have raised `reacceleration` and lowered the confidence attached
  to any single-direction read.
* **W36 is a six-day week.** Its full-week total (574) rests on a Sunday projection with a factor of 0.851
  derived from five prior Sundays whose individual factors ranged 0.700–1.052. The *direction* of the
  W35→W36 ratio is robust across that whole range (1.08–1.17) and is independently visible in the
  observation-only rolling windows (527 → 563), but the magnitude is not.
* **Ituri's death ascertainment is deteriorating while North Kivu's is near-perfect.** 58.6% swab coverage
  and 108 unswabbed bodies in Ituri against 97.8–100% coverage in North Kivu means the national confirmed-
  death series is progressively better at capturing the growing province than the large one. The flat
  death curve is therefore more likely to understate than overstate true mortality — which is why
  `reacceleration` outranks `peak_decline` for deaths until +3.
* **Vaccination has gone from a rising to a falling lever.** Last round I raised `peak_decline` at +3/+4 on
  the prospect of ERVEBO reaching the epicentre. Instead the 2,000-dose supply has been consumed in the two
  provinces holding 0.6% of cases and Bas-Uélé's stock is zero. I have reduced `peak_decline` at +4 from
  0.33 to 0.27 partly for this reason.
* **Generation-time convention.** Tg = 14 d is a convention; with Tg = 12 d the 1-week case Rt proxy is
  exp(0.015219×12) = 1.20 and with Tg = 16 d it is 1.28. The qualitative read (1-week Rt clearly above 1,
  3-to-4-week Rt at or just below 1) is robust across that range.
* **CSV integrity is good this round but the series has a history.** No repair was needed and every
  reconciliation closes exactly, which is the strongest data-quality position in five rounds. But four of
  the previous eight rows required hand repair, and the standing internal-inconsistency record (the
  25 August deck repeating the previous day's totals; Africa CDC briefs 25–28 August carrying inconsistent
  report numbers and untraceable source citations) means confidence should not be extrapolated forward.
* **Uganda's inclusion is a judgement call** — formally closed, `status: "ended"`, past 42 days, WHO
  calling it *controlled*, and its files frozen for a seventh round with no new information at all. Its
  hazard is estimated from two events with an eleven-week zero streak, so the anchor may be stale rather
  than genuinely zero-incidence; these remain the least well-constrained figures in the forecast.
* **Insecurity remains two-sided**: AFC/M23 movement restrictions on Ebola-affected government-controlled
  areas whose operational implications WHO is still assessing, armed clashes and attacks on health
  services, two Ituri ambulances out of order, refusals of burial and sampling, and the Bundji cemetery
  road. It sustains transmission while suppressing reported counts, so a deterioration could move the
  reported curve either way.

## 8. Self-check

* `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. OK
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact):
  DRC cases 0.16+0.12+0.17=0.45, 0.17+0.17+0.19=0.53, 0.17+0.22+0.19=0.58, 0.17+0.27+0.18=0.62;
  DRC deaths 0.13+0.11+0.16=0.40, 0.15+0.14+0.19=0.48, 0.16+0.20+0.19=0.55, 0.17+0.25+0.17=0.59;
  Uganda cases 0.03+0.01+0.01=0.05, 0.06+0.01+0.03=0.10, 0.08+0.02+0.07=0.17, 0.09+0.02+0.10=0.21;
  Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.02=0.05, 0.03+0.01+0.04=0.08, 0.03+0.01+0.06=0.10. OK
* All probabilities in [0.01, 0.97]; no 0.00 and no 1.00. OK
* Death regime-change probability <= case regime-change probability at every horizon:
  DRC 0.40<0.45, 0.48<0.53, 0.55<0.58, 0.59<0.62; Uganda 0.03<0.05, 0.05<0.10, 0.08<0.17, 0.10<0.21. OK
* Each cell is an endpoint comparison versus the anchor (plateau-with-upward-tilt) trajectory; no
  monotonicity imposed across horizons (DRC `continued_trend` falls, `peak_decline` rises, `plateau` is
  flat-to-rising and `reacceleration` rises then eases). OK
* 40 rows per country, 80 rows total plus header; header matches
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`. OK
* Horizon dates verified as Sundays (WHO weeklies 07-05, 07-12, 07-19, 07-26, 08-02, 08-16, **08-23** are
  all Sundays; 2026-08-30 was last round's Sunday anchor, so 09-06 is a Sunday and 2026-09-05 is a
  Saturday). All four horizons fall on/after forecast_date 2026-09-08 (a Tuesday); **the Sunday 2026-09-06
  precedes forecast_date and is correctly excluded as a horizon**, so the horizons are 09-13, 09-20, 09-27
  and 10-04. OK
* `days_from_anchor`: DRC 8/15/22/29 from 2026-09-05; Uganda 47/54/61/68 from 2026-07-28
  (2026-07-28 → 2026-09-13 = 3 + 31 + 13 = 47). OK
* Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/*.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/context-summaries/screened_reports.json`, `data/npi-summaries/npi_summary.json`,
  `data/pharma-summaries/pharma_summary.json`, or (where explicitly labelled) the prior in-repo companion
  `reasoning/2026-09-01_turning-point-forecast.md`. OK
