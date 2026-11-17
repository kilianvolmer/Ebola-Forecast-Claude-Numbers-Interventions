# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-11-17

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
`forecasts/all/*/2026-11-10.csv` and `reasoning/2026-11-10_all-forecast.md` are the previous round and are
**scored** (§3.4), not copied. There is no `prior_forecasts/` mount this session.

**Headline this round — the shallow decline held, and for the first time both detection effort and
detection quality improved while confirmations stayed flat.** Week 46 (9–15 November) closes at a nowcast
**452 confirmed cases and 251 confirmed deaths**, against week 45's 458/228 and week 44's 472/239 — a
fourth consecutive weekly fall in cases from week 43's 508. The detection indicators moved the right way
for a **second consecutive week** and more strongly than last week: national samples analysed per reported
day rose **485.7 → 569.5 (+17.3%)**, positivity fell **13.18% → 10.14% (−23.1%)**, the samples-to-
validated-suspects ratio moved from deficit into **surplus (0.891 → 1.270)**, alert verification returned
to **~100% on every reported day**, contact follow-up recovered **78.9% → 82.6%**, and the laboratory
network expanded **26 → 30 reporting laboratories**. More tests, much lower positivity, flat
confirmations, better sampling ratio — the decline is accepted as real and, if anything, the *true*
decline is steeper than the reported one. The Rt-proxy envelope is **0.92–1.02, centre ≈ 0.96**; median
weekly cases are set on a **−2.4%/week** path (448 / 429 / 420 / 410). Internally the epidemic is
re-sorting rather than simply shrinking: **North Kivu fell hard (194 → 164, −15.5%)** with frontline
Ervebo vaccination accelerating there (**2,266 on 5 Nov → 3,352 on 14 Nov** across five health zones),
while **Ituri edged up (229 → 239)**, **Haut-Uélé rose sharply (29 → 38)** with **Watsa newly affected on
11 November (68 of 178 health zones)** and **Tshopo doubled off a low base (5 → 10)**. The death:case
ratio jumped to 0.555 in week 46 (4-week mean 0.531), so the forward ratio is raised **0.510 → 0.525** and
cumulative CFR resumes rising (48.945% at the anchor → 49.44% at `+4`). On spillover the two decisive
updates are a *negative* for Uganda — **146 case-free days and the 60 contacts of the Kenyan index case
all completed 21-day follow-up without symptoms by 25 October** (0.330 → **0.300**) — and two *positives*
on the northern arc: **CAR 0.195 → 0.205** (Nord-Ubangi still the one expanding focus, with its Yakoma
laboratory **non-operational on 14 November and 51 samples blocked**) and **South Sudan 0.165 → 0.175**
(Watsa newly affected, Haut-Uélé rising).

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-11-14**. New rows since last round: 11-08 **10 990 / 5 354**, 11-09 **11 042 / 5 387**, 11-10 **11 114 / 5 433**, 11-11 **11 197 / 5 471**, 11-12 **11 254 / 5 505**, 11-13 **11 316 / 5 532**, 11-14 **11 376 / 5 568** (recoveries 3 083, suspects in isolation 1 681). Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** ⇒ **146 case-free days** at the anchor (9 d of June + 31 Jul + 31 Aug + 30 Sep + 31 Oct + 14 Nov) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots (2026-07-21, 2026-07-28): 20 confirmed, 2 deaths, **15 imported + 5 local**, 831/831 contacts completed, 0 active contacts, 3 525 persons tested. The only data-anchored local:imported ratio available |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1178): daily narrative through **sitrep N°184 for reporting day 14 November**, with per-province case and death splits for every day 8–14 November; **14 November: 60 new confirmed cases (Ituri 28, Nord-Kivu 25, Haut-Uélé 2, Tshopo 5), 36 confirmed deaths (14 community post-mortem, 22 in treatment centres), cumulative 11 376 / 5 568** — an exact match to the series. **11 November: Watsa (Haut-Uélé) newly affected, 68 of 178 health zones (38.2%) and 248 of 3 104 health areas (8.0%)**; **12 November: Kambala (Ituri) first confirmed case since 30 June 2026**. Location records: **DRC** `active` last case 11-14; **Ituri** (l. 2343) `active` 11-14; **Nord-Kivu** (l. 7027) `active` 11-14; **Haut-Uélé** (l. 20079) `active` 11-14; **Tshopo** (l. 20755) `active` 11-14; **Nord Ubangi** (l. 25458) `active` **last case 11-10**, **Wapinda** 11-10, **Yakoma** 11-06; **Bas Uélé** (l. 24069) `silent` since 10-09; **Sud Ubangi** (l. 25094) `silent` since 09-22; **South Kivu** (l. 10788) `ended` 05-29; **Watsa** (l. 25805) `active` 11-13; **Kambala** (l. 25826) `active` 11-12; **Mahagi** (l. 25658) `active` 11-04; **Mutwanga** (l. 24741) `active` 11-12; **Aru** (l. 11424) `active` but last case **10-25**; **Tchomia** (l. 16318) 10-29; **Dungu** (l. 25189) `ended` 09-18; **Ariwara** (l. 21040) `ended` 08-17; **Uganda** (l. 5274) `ended` **2026-06-21**; **Kenya** (l. 25284) `active`, last confirmed case **19 October**; **Nigeria** (l. 25563) `active`, single imported case **20 October**; **Switzerland** (l. 25737) medevac 26 October; **United Kingdom** (l. 25758) medevac from Bunia; **Germany** (l. 22779) `active`, `last_confirmed_case_date` **null** — a newly listed non-neighbour with no date or route described. **No record exists for any other neighbour** |
| `data/npi-summaries/npi_summary.json` | **Laboratory record (l. 4361)** — national samples analysed / positives: 3 Nov **441/62 (14.1%)**, 4 Nov **526/73 (13.8%)**, 5 Nov **454/62 (13.7%)**, 6 Nov **456/76 (16.7%)**, 7 Nov **423/41 (9.7%)**, 8 Nov **614/70 (11.4%)**, 9 Nov **557/52 (9.3%)**, 12 Nov **602/57 (9.5%)**, 13 Nov **485/62 (12.8%)**, 14 Nov **634/60 (9.5%)**; WHO **1–7 Nov 3 328 tested, 439 (13.2%) positive** against **26 Oct–1 Nov 2 885/469 (16.3%)**, and **30 laboratories reporting** (up from 26). Provincial notes: **all 15 Ituri laboratories functional on 12 and 14 November**; North Kivu 12% positivity on 153 new samples (14 Nov); **Nord-Ubangi: laboratory moved to Yakoma (12 Nov), 18 samples awaiting analysis on 12 and 13 Nov, and on 14 Nov "the Yakoma laboratory remained non-operational, blocking the analysis of 51 pending samples and preventing any sampling"**; Tshopo pre-stock-out of diesel and stock-out of buffer reagent (8 Nov). **Alert record (l. 1028)** — 10 Nov **4 157 alerts, 99.8% verified, 563 validated (13.6%), 306 transferred**; 11 Nov **4 429, 99.6%, 525 (11.9%), 267**; 12 Nov **2 390, 100%, 349 (14.6%), 210**; 13 Nov **4 384, 100%, 612 (14.0%), 277**; 14 Nov **4 108, 100%, 394 (9.6%), 172**; week-45 comparators 3 Nov **3 898/502**, 4 Nov **3 972/539**, 5 Nov **3 885/559**, 6 Nov **4 176/506 (92.3% verified)**; WHO 26 Oct–1 Nov **24 532 alerts, 3 505/day**. **Contact record (l. 2270)** — 9 Nov **33 900 under follow-up, 79.7% seen**; 10 Nov **36 863, 85.5%**; 11 Nov **38 645, 80.9%**; 12 Nov **36 990, 82.6%**; 13 Nov **33 828, 83.8%**; 14 Nov **25 864, 83.1%**; week-45 comparators 83.9 / 82.7 / 82.6 / 75.4 / **69.8** / 79.2% |
| `data/context-summaries/context_summary.json` | Regional prioritisation record (l. 7308): WHO recategorisation **as of 18 October 2026 — DRC and Kenya Priority 1A; Uganda, the Central African Republic, South Sudan, the Republic of the Congo, Burundi and Rwanda Priority 1B; Angola, Ethiopia, Tanzania and Zambia Priority 2**, with regional deployments in CAR, DRC, Kenya, South Sudan and Uganda and ten of eleven high-priority countries having completed repeat readiness assessments (average score 61%). **No newer recategorisation exists at the cutoff.** Uganda record (l. 7206): Africa CDC for **1 November 2026** — Uganda has reported no confirmed case or death since its outbreak was declared over on 28 July 2026, and **all 60 contacts listed around the Kenyan index case completed their 21-day follow-up without symptoms by 25 October 2026**. November records: **ADF activity at Mabalako on 8 November with 44 bodies counted and an attempted arson of the Beni treatment centre, and the Aloya massacres causing suspects and contacts to be lost to follow-up** (l. 43502); **a grenade found at the entrance of the Beni health-zone office on 7 November, burial and IPC teams requiring armed escort (2, 7, 11 and 13 November)** (l. 43485); **the Avakubi point of control (Nia-Nia axis) non-functional for insecurity on 6, 7, 9, 11, 12 and 13 November** (l. 43545); **the Mabitane health centre at Lolwa burnt down on 9 November** (l. 43562); **Mambasa: weak adherence to safe and dignified burials and to swabbing where cases are rising (9 November)** (l. 43579); **Tshopo rumours that "Ebola is a business", "Ebola does not exist", "Ebola is political", a call to set fire to the Bafwasende general referral hospital (8–9 November) and, on 11 November, that treatment-centre medicines are laced with the virus** (l. 43606); **travellers let through PK6 (Haut-Uélé) without screening under pressure from state services (8 November)** (l. 43651); **strikes over unpaid salaries in four provinces — September salaries unpaid in Ituri and Haut-Uélé, North Kivu three months in arrears — with three Ituri crossings and the Kasenyi treatment-centre providers on strike on 12–13 November and the four Viadana (Bas-Uélé) crossings resuming on 13 November** (l. 43387); **South Kivu point-of-entry completeness the lowest in the country at 56% (five of nine sites) with no isolation capacity at Kavimvira, Kalundu Port or Baraka, 9 512 and 8 608 travellers on 13 and 14 November** (l. 43684); **UNHCR notification on 12 November of the voluntary repatriation of 1 003 Congolese refugees (471 men, 532 women) from the Kishebere and Rusuma camps in Burundi into South Kivu** (l. 43897); **Ituri reception pressure at Nyankunde, Mambasa, Kilo, Lolwa, Mangala, Mandima and Biakato with provincial bed occupancy 36% (9 Nov) → 38% (11 Nov) → 40% (12 Nov) and 32–38 critical patients** (l. 43750); **national IPC gaps on 11–13 November: 16 of 20 priority establishments without a functional triage zone, 20 of 20 without fitted mattresses, 17 of 20 without a 72-hour water supply** (l. 43777); **North Kivu ring activation 2/17 (10 Nov), 2 rings (11 Nov), 12/31 (12 Nov), 7/21 (13 Nov), 8/30 (14 Nov) with household decontamination 16.7–42.9%** (l. 43846); **Nord-Ubangi IPC scorecards 22.5%, 16.1%, 19.4% and 37.9% and, on 14 November, poor communication networks, insufficient communication credit for contact follow-up and active case finding and a shortage of basic necessities at Wapinda** (l. 43809, l. 43958); **community obstacles resolved: Tely (Haut-Uélé) resistance broken 10 November (l. 43863), Mangothe (Beni) opposition to building a treatment centre settled 12 November (l. 43914)**; **a US$ 1.3 billion 180-day multisectoral response plan under implementation (7 November)** (l. 43723) |
| `data/pharma-summaries/pharma_summary.json` | North Kivu frontline-provider (PPL) Ervebo record (l. 8019, 8022): cumulative **2 266 (5 Nov, 4 health zones) → 2 599 (8 Nov, stock exhausted at 2 600 doses) → 2 795 (12 Nov, 3 600 doses received, 804 remaining) → 3 061 (13 Nov, 5 health zones: Beni, Mabalako, Oicha, Mutwanga, Kalunguta; 3 029 PPL + 32 contacts; 538 doses remaining) → 3 352 (14 Nov; 3 235 PPL + 117 contacts; 97% adults; 1 non-serious adverse event notified; 247 of 3 600 doses remaining and an urgent need expressed for 10 000 additional doses)**, against a Beni sub-target of 7 105 and a provincial target of 36 070 PPL in 15 health zones; 56.3% of those vaccinated had already received a previous dose |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-11-10.csv`, `reasoning/2026-11-10_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Not re-read this round (declared):** the burial-coverage and points-of-entry NPI records were not re-read,
so no updated safe-burial coverage percentage or national traveller total is cited; the point-of-entry
evidence used is the dated material in `context_summary.json` listed above.

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries and
forecasting method are used. Where repository sources describe vaccination, therapeutic trials, laboratory
work, supportive-care supply or burial operations, only the high-level public-health fact is taken (that an
activity continued, its coverage count, a supply constraint's existence, or whether an outcome was
reported). No laboratory, diagnostic, sample-handling, sequencing, clinical, dosing or protocol detail is
retrieved, restated, reconstructed or inferred anywhere in this file. Where a source mixes such material
with safe surveillance context, only the surveillance context is used.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-11-17** (pipeline runtime contract, a Tuesday). Information cutoff =
  **2026-11-17T00:00Z**; the newest items used are INSP sitrep **N°184 for data date 14 November** (screened
  2026-11-16) and the pharma record's 14 November entry.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya, Nigeria, France, Switzerland, the United Kingdom and Germany are `active` or
  newly reached but none has a land border with DRC, so none emits a row**; they enter only as evidence (§5).
* `anchor_date` = **2026-11-14** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases **or** deaths. `anchor` = **11 376 cumulative confirmed cases** and **5 568
  confirmed deaths**. Crude CFR 5 568/11 376 = **48.945%** (48.746% at 11-07, 48.753% at 10-31 — it has
  resumed rising, +0.199 points in the week after being flat the week before). Recoveries **3 083** ⇒
  known-outcome CFR 5 568/(5 568 + 3 083) = 5 568/8 651 = **64.363%**; **2 725** confirmed cases have
  neither died nor recovered in the series.
* **Day-of-week arithmetic, verified independently.** 2026-11-01 was a Sunday ⇒ 11-08 and 11-15 are Sundays
  ⇒ **2026-11-14 is a Saturday** and **2026-11-17 a Tuesday** ✓. (Cross-check: 2026-01-01 was a Thursday;
  2026-11-17 is day-of-year 321, so 320 days after 1 January, 320 mod 7 = 5, Thursday + 5 = **Tuesday** ✓.)
  First four Sundays strictly after 2026-11-17: **2026-11-22, 2026-11-29, 2026-12-06, 2026-12-13** ✓
  (2026-11-15 is *before* the forecast date and is excluded). `days_from_anchor` from 2026-11-14: November
  has 30 days, so 11-14 → 11-22 is **8**; then **15, 22**; and 11-14 → 12-13 = 16 + 13 = **29**.
* `current_week_ending` = **2026-11-15**, the latest Sunday on or before the forecast date. Its horizons
  `+k` = 11-15 + 7k = **11-22 / 11-29 / 12-06 / 12-13** = the same four dates as `horizon_date` ✓
* **The anchor is a Saturday**, so the `+1` leg is a **bridging interval of 8 days**: the single remaining
  day of ISO week 46 (**Sunday 15 November**, unobserved) plus the whole of week 47 (16–22 November).
  `+2`, `+3`, `+4` are clean 7-day weeks (48, 49, 50). 8 + 7 + 7 + 7 = **29** ✓
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data-quality checks this round — six, and this week all six are clean

1. **Monotonicity.** Cases 10 990 → 11 042 → 11 114 → 11 197 → 11 254 → 11 316 → 11 376, strictly
   increasing on every reported day ✓. Deaths 5 354 → 5 387 → 5 433 → 5 471 → 5 505 → 5 532 → 5 568 ✓
2. **Every daily increment reconciles exactly with the sitrep narrative** — the first round in which all
   six days match on both metrics. Cases: 9 Nov **52** = 11 042 − 10 990 ✓; 10 Nov **72** ✓; 11 Nov **83** ✓;
   12 Nov **57** ✓; 13 Nov **62** ✓; 14 Nov **60** ✓. Deaths: 9 Nov **33** (19 community + 14 CTE) ✓;
   10 Nov **46** (30 + 16) ✓; 11 Nov **38** (28 + 10) ✓; 12 Nov **34** (19 + 15) ✓; 13 Nov **27** (14 + 13) ✓;
   14 Nov **36** (14 + 22) ✓
3. **No missing bulletin inside the cohort week.** N°179–184 cover 9–14 November without a gap, unlike
   week 45 where 2 November had no bulletin (its 74 confirmations were carried into the 3 November
   cumulative). This materially reduces the right-truncation uncertainty in §7.
4. **Provincial closure for the observed part of week 46.** Ituri 30+44+37+25+40+28 = **204**; Nord-Kivu
   17+24+41+26+7+25 = **140**; Haut-Uélé 5+3+5+4+13+2 = **32**; Tshopo 0+0+0+2+2+5 = **9**; Nord-Ubangi
   **1**. Sum **386** = the series' 11 376 − 10 990 ✓
5. **The +314 Ituri harmonisation is still withheld, now for 15 consecutive bulletins.** INSP's 30 October
   bulletin carried national cumulative deaths of **5 372** — 5 058 un-harmonised + **314** from the
   29 October Ituri data-harmonisation exercise touching 97% of the province's health zones (Ituri 3 436 →
   3 750) — and the 31 October bulletin returned to **5 103**. The anchor reconciles to the un-harmonised
   basis exactly: 5 103 + 23 + 72 + 32 + 37 + 35 + 21 + 31 + 33 + 46 + 38 + 34 + 27 + 36 = **5 568** ✓.
   **A +314 confirmed-death correction is therefore known to exist, to have been computed, and still not to
   be in the series.** It drives the upward skew of the death bands (§3.7), the §6 death reporting rate and
   the §7 death backfill tail — but it is deliberately *not* in the median.
6. **Geographic extent.** 67 → **68 of 178 health zones (38.2%)** with Watsa (Haut-Uélé) on 11 November, and
   247 → **248 of 3 104 health areas (8.0%)**; Kambala (Ituri) reactivated on 12 November after a 4.5-month
   silence. Expansion has resumed, slowly.

## 3. Numbers (`forecasts/all/numbers/2026-11-17.csv`)

### 3.1 Weekly (Sunday) series — W(0) needs a one-day nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| 09-27 | 39 | 8 116 | 3 924 | 383 | 192 | 0.501 |
| 10-04 | 40 | 8 603 | 4 148 | 487 | 224 | 0.460 |
| 10-11 | 41 | 9 066 | 4 381 | 463 | 233 | 0.503 |
| 10-18 | 42 | 9 552 | 4 602 | 486 | 221 | 0.455 |
| 10-25 | 43 | 10 060 | 4 887 | 508 | 285 | 0.561 |
| 11-01 | 44 | 10 532 | 5 126 | 472 | 239 | 0.506 |
| 11-08 | 45 | 10 990 | 5 354 | **458** | **228** | 0.498 |
| **11-15** | **46** | **~11 442** | **~5 605** | **~452** | **~251** | **0.555** |

Observed days of week 46 (9–14 November, six of seven): cases **386** (= 11 376 − 10 990), deaths **214**
(= 5 568 − 5 354). Only Sunday 15 November is unobserved.

**The Sunday nowcast.** Observed Monday–Saturday means are **386/6 = 64.333 cases/day** and
**214/6 = 35.667 deaths/day**. The Sunday-to-own-week-Mon–Sat-mean ratio over the last eight Sundays is,
for cases, **0.884 (09-20), 0.880, 0.827, 1.408, 1.496, 1.398, 0.958, 1.082 (11-08)** — eight-week mean
**1.117**, median **1.020**; for deaths **1.048, 0.817, 1.074, 1.436, 1.367, 1.155, 0.639, 0.944** — mean
**1.060**, median **1.061**. The series is plainly bimodal rather than regime-shifted (last round's use of
the long-run median, 1.02, produced 66 against a realised 70, a 6% miss, which is the right order of
error). I adopt **1.03 for both metrics** — the case median nudged up by the two most recent observations
(0.958 and 1.082, mean 1.020) and the death median shaded down by the same two (0.639 and 0.944, both
below 1).
⇒ Sunday cases = 64.333 × 1.03 = 66.26 ≈ **66**; Sunday deaths = 35.667 × 1.03 = 36.74 ≈ **37**.
⇒ **W(0) = 386 + 66 = 452 cases and 214 + 37 = 251 deaths**; nowcast cumulative at 15 November
**11 442 / 5 605**. The Sunday is **14.6% of the case week and 14.7% of the death week**, so its error is
bounded: a Sunday anywhere in 45–90 cases moves W(0) only between 431 and 476.

**Provincial decomposition.** The 15 November Sunday (66 cases) is allocated by the observed 9–14 November
provincial shares (Ituri 204/386 = 52.85%, Nord-Kivu 36.27%, Haut-Uélé 8.29%, Tshopo 2.33%, Nord-Ubangi
0.26%): Ituri +35, Nord-Kivu +24, Haut-Uélé +5.5, Tshopo +1.5, Nord-Ubangi +0.2 (sum 66 ✓). Week 45 is
reconstructed the same way, the 2 November gap (74 cases) being allocated by the observed 3–8 November
shares (Ituri 192/384 = 50.0%, Nord-Kivu 42.45%, Haut-Uélé 6.25%, Tshopo 1.04%, Nord-Ubangi 0.26%):

| Province | wk 42 | wk 43 | wk 44 | wk 45 | wk 46 | wk46/wk45 |
|---|---|---|---|---|---|---|
| Ituri | 265 | 246 | 220 | **229** | **239** | 1.044 |
| Nord-Kivu | 173 | 231 | 209 | **194** | **164** | 0.845 |
| Haut-Uélé | 32 | 20 | 31 | **29** | **38** | 1.310 |
| Tshopo | 14 | 10 | 9 | **5** | **10** | 2.000 |
| Bas-Uélé + Ubangis | 2 | 1 | 3 | **1** | **1** | 1.000 |
| **Total** | **486** | **508** | **472** | **458** | **452** | **0.987** |

### 3.2 Artifact separation — a second consecutive week in which the artifact runs *for* the decline

Week 46 has four laboratory-reported days (9, 12, 13, 14 November; 10 and 11 November are absent from the
laboratory record), week 45 six (3–8 November), so the comparison is on **per-reported-day rates**.

* **National testing volume:** samples analysed **2 914/6 = 485.7/day → 2 278/4 = 569.5/day (+17.3%)**.
  (wk45 441+526+454+456+423+614 = 2 914; wk46 557+602+485+634 = 2 278.)
* **National positivity:** **384/2 914 = 13.18% → 231/2 278 = 10.14% (−23.1%)**. WHO corroborates on a
  clean weekly basis: **1–7 November 3 328 samples, 439 positive (13.2%)** against **26 October–1 November
  2 885/469 (16.3%)** — +15.4% volume, −19% positivity.
* **The sampling pipeline has moved from deficit into surplus:** samples ÷ validated suspected cases on the
  three days with both figures (12, 13, 14 November) is **1 721/1 355 = 1.270**, against week 45's
  **1 877/2 106 = 0.891** and week 43's 0.980. There is no longer a stock of deferred suspects being
  built up; the laboratory is now processing re-samples and post-mortem swabs on top of the day's flow.
* **Effort at the front of the cascade held and verification was repaired:** alerts **3 983/day (wk 45,
  four days) → 3 894/day (wk 46, five days, −2.2%)**, verification **99.8 / 99.6 / 100 / 100 / 100%**
  against 92.3% on 6 November, and all validated suspects investigated on every day. Validated suspects
  fell **526.5/day → 488.6/day (−7.2%)** — fewer people meeting the suspect definition on a larger alert
  base, i.e. a falling signal, not a falling effort.
* **Capacity expanded:** WHO counts **30 laboratories reporting as of 7 November** against 26 a week
  earlier; all 15 Ituri laboratories were functional on 12 and 14 November.
* **Contact follow-up recovered:** week-46 mean **82.6%** (79.7 / 85.5 / 80.9 / 82.6 / 83.8 / 83.1) against
  week-45's **78.9%** (83.9 / 82.7 / 82.6 / 75.4 / **69.8** / 79.2). Contacts under follow-up fell
  **36 656 → 34 348 (−6.3%)**, consistent with fewer new cases to ring.

**Reading.** Every detection component moves the same way, and the same way as last week: **more tests,
much lower positivity, flat confirmations, a sampling ratio in surplus, restored verification, recovering
contact follow-up.** That is the signature of incidence falling faster than detection. **The decline is
accepted as real, and the per-test move now implies the true decline is steeper than the reported one.**

Against it, eight measured or dated negatives are carried in the upper tail rather than the median:
(i) **ADF mass killings at Mabalako on 8 November with 44 bodies counted, an attempted arson of the Beni
treatment centre, and the Aloya massacres explicitly reported to have caused suspects and contacts to be
lost to follow-up**; (ii) **ring activation in North Kivu at 11.8–38.7% of identified rings and household
decontamination at 16.7–42.9% over 10–14 November**; (iii) the **Nord-Ubangi laboratory non-operational on
14 November with 51 samples blocked**; (iv) **generalised strikes over unpaid salaries in four provinces**
with three Ituri crossings and the Kasenyi treatment centre on strike; (v) the **Avakubi point of control
closed for insecurity throughout 6–13 November** and **PK6 letting travellers through without screening**;
(vi) **Tshopo denial and politicisation rumours** including a call to burn the Bafwasende hospital, and the
**Mabitane health centre at Lolwa burnt down on 9 November**; (vii) **weak adherence to safe burials and
swabbing at Mambasa precisely where cases are rising**; (viii) **national IPC gaps — 16 of 20 priority
establishments without a functional triage zone**.

And three dated positives are taken into the median: (a) **North Kivu frontline Ervebo vaccination
accelerating from 2 266 (5 Nov) to 3 352 (14 Nov) across five health zones**, now including 117 contacts;
(b) **community obstacles cleared at Tely (10 Nov) and Mangothe/Beni (12 Nov)**; (c) **the Viadana points
of control reopening on 13 November**.

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **452** cases (ln 452 = 6.113683; ln 458 = 6.126870; ln 472 = 6.156972; ln 508 = 6.230481;
ln 486 = 6.186209; ln 463 = 6.137727; ln 487 = 6.188265; ln 383 = 5.948035; ln 475 = 6.163315):
* 1-week: 452/458 = **0.986900** → r = ln(0.986900)/7 = −0.013186/7 = **−0.00188371/day**.
* 2-week: (452/472)^(1/2) → ln ratio −0.043289/2 = −0.021645/wk → r = **−0.00309207/day**.
* 3-week: (452/508)^(1/3) → −0.116798/3 = −0.038933/wk → r = **−0.00556186/day**.
* Log-linear fits (slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²): **3 wk (44–46)** −0.043289/2 = **−0.0216445
  (−2.14%/wk)**; **4 wk** −0.190248/5 = **−0.0380496 (−3.73%/wk)**; **5 wk** −0.248663/10 = **−0.0248663
  (−2.46%/wk)**; **6 wk** −0.185874/17.5 = **−0.0106214 (−1.06%/wk)**; **7 wk** −0.274697/28 =
  **−0.0098106 (−0.98%/wk)**; **8 wk** +0.477283/42 = **+0.0113639 (+1.14%/wk)**. The 8-week window is
  positive only because week 39 (383) sits anomalously low inside it.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  r = −0.00188371 → exp(2.77778 × ln 0.98982820) = exp(−0.028400) = **0.972**;
  3-wk fit r = −0.00309207 → exp(−0.046772) = **0.954**;
  4-wk r = −0.00543566 → exp(−0.082750) = **0.921**;
  5-wk r = −0.00355233 → exp(−0.053803) = **0.948**;
  6-wk r = −0.00151734 → exp(−0.022856) = **0.977**;
  7-wk r = −0.00140151 → exp(−0.021103) = **0.979**;
  8-wk r = +0.00162341 → exp(+0.024244) = **1.025**.
  **Rt proxy 0.92–1.02, centred ≈ 0.96** (last round 0.88–1.04, centred 0.96 — the same centre on a
  narrower envelope). At the 4-week fit the halving time is ln2/0.00543566 = **128 days**; at the 1-week
  ratio it is 368 days. The decline is shallow, not collapsing.
* Deaths (ln 251 = 5.525453; ln 228 = 5.429345; ln 239 = 5.476464; ln 285 = 5.652489; ln 221 = 5.398163;
  ln 233 = 5.451038; ln 224 = 5.411646; ln 222 = 5.402677; ln 192 = 5.257495): 1-week 251/228 =
  **1.100877**; 2-week (251/239)^(1/2) → +0.024495/wk; 3-week (251/285)^(1/3) → **−0.042345/wk**. Fits:
  **4 wk** −0.214114/5 = **−0.0428228 (−4.19%/wk)**; **5 wk** +0.031436/10 = **+0.0031436 (+0.31%)**;
  **7 wk** +0.376336/28 = **+0.0134406 (+1.35%)**. Rt proxies **1.22 (1 wk), 0.91 (3 wk), 0.91 (4 wk),
  1.01 (5 wk), 1.03 (7 wk)** — envelope **0.91–1.22, centred ≈ 1.00**. The death metric is far noisier:
  the one-week value of 1.22 is a single week's jump in the death:case ratio and is treated as
  reversion-prone (§3.6).

### 3.4 Scoring the previous round (`forecasts/all/*/2026-11-10.csv`)

The prior `+1` leg ran 2026-11-07 → 2026-11-15 (8 days) with case median **518** (cumulative 11 438;
50% 11 388–11 493; 90% 11 292–11 649) and death median **264** (cumulative 5 587; 50% 5 558–5 622;
90% 5 505–5 745). Realised = 11 376 at 11-14 plus this round's Sunday nowcast of 66 = **~11 442 cases**;
5 568 + 37 = **~5 605 deaths**; i.e. legs of **~522 cases and ~282 deaths** against 518 and 264.

* **Cases: right to within 1%.** 11 442 sits just above the prior's median (11 438), at roughly the
  **53rd percentile**. The three corrections made last round all worked: the Sunday ratio reverted to 1.02
  (realised 1.082, a 6% miss against the 33% miss of the round before), the component multipliers were set
  negative, and the backlog allowance was cut to +5. **Lesson retained:** keep the Sunday ratio near the
  eight-week median; keep the backlog allowance small and tied to a named, measured stock.
* **Deaths: too low by 6.4%.** 5 605 sits between the prior's hi20 (5 599, i.e. 264 × e^{0.2533×0.185} =
  276.7 → 5 600) and hi30 (5 607), i.e. at about the **64th percentile** — a good but slightly low call.
  The death:case ratio assumption (0.510) was the whole of the error: the realised ratio was 282/522 =
  **0.540** on the 8-day bridge and **0.555** for week 46. **Lesson applied:** the forward ratio is raised
  to **0.525** on the 2-week (0.526) and 4-week (0.531) means, not on the single latest week.
* **Turning points, cases.** Realised W(+1) = **452** (week 46). The prior's thresholds were 429.03 /
  454.00 / 469.89 on a W(0) of 454, so 452 lands in **`continued_trend`** (452/454 = 0.9956 ∈ [0.945, 1.00)).
  The prior gave `continued_trend` **0.15** — its second-lowest regime; its modal regime, `reacceleration`
  (0.40), did not occur, and nor did its second-ranked `peak_decline` (0.36). **Third consecutive round in
  which `reacceleration` was modal at `+1` and did not occur.**
* **Turning points, deaths.** Realised W(+1) = **251**; 251 ≥ 239.66 ⇒ **`reacceleration`**, to which the
  prior gave **0.42** — its modal regime, and correct.
* **Diagnosis.** The `+1` regime probabilities are a direct, checkable consequence of the Numbers
  distribution: with a `continued_trend` band only 5% wide in ρ and a measured weekly log-sd of 0.129–0.149,
  a one-week-ahead endpoint classification *must* put most of its mass outside `continued_trend`. That is a
  property of the specification (classification on the endpoint, not on the path), not an error, and it is
  retained. What I change is the **location**: the ρ-band half-widths are rescaled with the measured sd
  (0.1443 → 0.1293 for cases, a −10.4% fall), so last round's [0.945, 1.035) becomes **[0.950, 1.030)**.
* **Underreporting.** The prior raised the case rate to 0.595 on four favourable indicators. All four moved
  favourably again, and more strongly (sampling ratio 0.891 → 1.270, volume +17.3%, positivity −23.1%,
  verification restored to ~100%), so the rate is raised to **0.605** and σ is narrowed 0.50 → **0.48** —
  the first narrowing of the round, justified by two consecutive weeks moving the same way rather than the
  three consecutive reversals that justified holding σ wide.
* **Late reporting.** The prior accelerated the case curve to a 4.6-day median on the easing sampling drag;
  the drag has turned into a surplus, so the curve is accelerated a further notch to **4.45 days**, giving
  `unreported_this_week` **0.680 → 0.669**. Deaths move **0.185 → 0.175** on the falling community-death
  share (62.6% → 57.9%) and the gap-free bulletin week, partly offset by the still-withheld +314.
* **Spillover.** **No neighbour recorded a confirmed case in the seven days to the cutoff**; no new
  neighbour record exists in `spread_summary.json` and Uganda remains `ended` at 2026-06-21, so all nine
  neighbour series scored as non-events, consistent with prior `+1` probabilities of 0.074 (Uganda) down to
  0.002. Uganda is cut again (§5) on the closure of the Kenyan-index contact cohort; CAR and South Sudan
  are raised on the northern arc.

### 3.5 Central path — component model

Legs: `+1` = **Sunday 15 November + week 47** (8 days); `+2` = week 48; `+3` = week 49; `+4` = week 50.

| Component | wk 45 | wk 46 | wk 47 | wk 48 | wk 49 | wk 50 |
|---|---|---|---|---|---|---|
| Ituri | 229 | **239** | 237 (×0.99) | 234 (×0.99) | 232 (×0.99) | 230 (×0.99) |
| Nord-Kivu | 194 | **164** | 156 (×0.95) | 148 (×0.95) | 141 (×0.95) | 134 (×0.95) |
| Haut-Uélé | 29 | **38** | 36 | 35 | 35 | 34 |
| Tshopo | 5 | **10** | 9 | 9 | 9 | 9 |
| Bas-Uélé + Ubangis | 1 | **1** | 2 | 3 | 3 | 3 |
| **Subtotal** | **458** | **452** | **440** | **429** | **420** | **410** |
| Nord-Ubangi backlog allowance | — | — | **+8** | — | — | — |
| **Total** | **458** | **452** | **448** | **429** | **420** | **410** |

Multiplier justification.
**Ituri −1%/week.** The level has turned up (220 → 229 → 239) and the province now holds 52.9% of
confirmations. Mandima, Bunia, Nizi, Rwampara, Mambasa, Lita, Mangala, Fataki and Komanda all reported
inside the window, all 15 provincial laboratories are functional, and Kambala re-entered on 12 November
after 4.5 months — so transmission is not extinguished and the two-week uptick is real. But the province's
reception capacity is only 36–40% occupied, the national per-test signal is strongly down, and Avakubi's
closure and Mambasa's weak swabbing adherence argue that some of the uptick is detection catching up.
Call: essentially flat, a token −1%/week.
**Nord-Kivu −5%/week.** 231 → 209 → 194 → 164, three consecutive falls and −15.5% in the last week, with
Beni/Butembo positivity at 12% on new samples (14 November) and 4% (13 November). Frontline vaccination has
accelerated sharply and broadened from two to five health zones — **2 266 → 3 352 persons in nine days**,
now including 117 contacts — which plausibly damps facility and ring amplification. Held back from a
steeper decline by the **ADF massacres at Mabalako and Aloya that removed suspects and contacts from
follow-up**, by ring activation at only 26.7–38.7%, by persistent resistance and rumours at Beni and Katwa,
and by the **Ervebo stock standing at 247 of 3 600 doses on 14 November with an urgent request for 10 000
more** — i.e. the intervention effect could stall inside the window.
**Haut-Uélé re-based to 36, then −2%/week.** 20 → 31 → 29 → 38 is a genuine widening — **Watsa newly
affected on 11 November**, cases in Isiro, Wamba, Pawa, Boma Mangbetu, Rungu and Watsa, mining-square
sensitisation and new points of control being prepared with the Kibali Gold Mine at Aungba and Boh — but 38
is inflated by a single 13-cases-in-a-day print and sits above the 4-week mean of ~30. I re-base to 36 and
decay slowly. Counterweights: unpaid September salaries, PK6 passing travellers unscreened, fear-driven
attendance collapse at the Bachenze health centre.
**Tshopo flat at 9.** 9 → 5 → 10 is noise on a disrupted reporting base: a diesel and buffer-reagent
stock-out on 8 November, persistent invalid swabs, Bafwasende response suspended for insecurity, and
dominant denial rumours. Neither elimination nor escalation can be read; flat is the honest call.
**Bas-Uélé + Ubangis 1 → 2 → 3.** Bas-Uélé has reported no confirmed case for 36 days. Nord-Ubangi is
`active` to 10 November with Wapinda and Yakoma both affected, IPC scorecards of 16–38%, no communication
credit for contact follow-up — and **its laboratory was non-operational on 14 November with 51 samples
blocked and sampling stopped**. Those samples are a near-certain source of confirmations inside the window
once the laboratory is restored. The slowest-declining (indeed rising) component.

**Backlog allowance: +8 cases at `+1` only.** The only named, measured stock in the file is Nord-Ubangi's
**51 blocked samples (14 November)**. At the national positivity of ~10% that is ~5 confirmations, but
Nord-Ubangi samples come from a much more selected pool in an active focus, so I take a 15–20% yield ⇒
~8–10 cases and put **+8** into the `+1` leg. Nationally there is now **no deferral stock to add**, because
the samples-to-suspects ratio has moved into surplus (1.270) — which is why the allowance is smaller than a
naive reading of "backlog" would suggest and is attached to one province.

⇒ Adopted weekly medians **448 / 429 / 420 / 410**. Week-on-week **0.9912, 0.9576, 0.9790, 0.9762**; mean
(410/452)^(1/4): ln(0.907080) = −0.097522, /4 = −0.0243805, exp = **0.975914, i.e. −2.41%/week**. Implied
r = −0.0243805/7 = **−0.00348293/day** ⇒ Rt = exp(2.77778 × ln 0.98119218) = exp(−0.052742) = **0.949**.
**Median Rt ≈ 0.95 at every horizon** — inside the §3.3 envelope (0.92–1.02) and just below its centre,
reflecting that the per-test signal is stronger than the headline level.

**Legs.** `+1` = 66 (Sunday) + 448 = **514**; `+2` = **429**; `+3` = **420**; `+4` = **410**.
Cumulative cases: 11 376 + 514 = **11 890**; + 429 = **12 319**; + 420 = **12 739**; + 410 = **13 149**.
Daily rates 64.3, 61.3, 60.0, 58.6 cases/day against the current 452/7 = 64.6/day.
Four-week-equivalent total 1 773 over 29 days = 61.1/day, i.e. **−5.3%** on the current rate.

### 3.6 Deaths (data-estimated death:case ratio)

Weekly deaths ÷ weekly new cases: 0.467 (wk38), 0.501, 0.460, 0.503, 0.455, **0.561** (wk43), **0.506**
(wk44), **0.498** (wk45), **0.555** (wk46). Two-week mean (228+251)/(458+452) = 479/910 = **0.52637**;
four-week (285+239+228+251)/(508+472+458+452) = 1 003/1 890 = **0.53069**. Cumulative CFR **48.746%
(11-07) → 48.945% (11-14)**, i.e. it has **resumed rising** after one flat week.

**Why the ratio jumped this week.** The week-46 split is **124 community post-mortem + 90 treatment-centre
deaths = 214** (Monday–Saturday), so the treatment-centre share rose **37.4% → 42.1%** while the community
share fell **62.6% → 57.9%**. A treatment-centre death is a death among an *already-confirmed* patient and
therefore lags the case curve; with **2 725 confirmed cases neither dead nor recovered in the series** and
Ituri's bed occupancy rising 36% → 40% across 9–12 November with 32–38 critical patients, a rising
treatment-centre share mechanically lifts the contemporaneous ratio even while incidence falls.

**Path adopted: 0.525 at every horizon.** Just below the 2-week (0.526) and 4-week (0.531) realised means,
because the week-46 figure is partly a Sunday-nowcast artefact (37/66 = 0.561) and because one week's ratio
move is not a regime (the series has gone 0.455 → 0.561 → 0.506 → 0.498 → 0.555 in five weeks). Against a
lower figure: the lagging treatment-centre component argues for the ratio staying at or above the recent
mean while the case curve declines.
New deaths: `+1` = 37 (Sunday) + 448 × 0.525 = 37 + 235.2 = **272**; `+2` = 429 × 0.525 = 225.2 = **225**;
`+3` = 420 × 0.525 = 220.5 = **221**; `+4` = 410 × 0.525 = 215.3 = **215**. Cumulative deaths
**5 840, 6 065, 6 286, 6 501**; cumulative CFR 5 840/11 890 = **49.117%** → 6 065/12 319 = **49.233%** →
6 286/12 739 = **49.345%** → 6 501/13 149 = **49.441%** — a rise of **+0.496 points** on the anchor's
48.945%, i.e. **+0.124 points/week**, consistent with a forward weekly ratio (0.525) sitting above the
cumulative stock ratio (0.489). In weekly level terms the death path is 235, 225, 221, 215 against
W(0) = 251, i.e. (215/251)^(1/4) = exp(−0.154766/4) = **0.96205, −3.80%/week** — **steeper than the case
path's −2.41%**, which is a deliberate consequence of treating 0.555 as a high week that reverts to
0.525 rather than as a new level. The alternative (holding 0.555) would give a `+1` leg of 286, which sits
at about hi30 of the adopted death band, so the choice is explicitly inside the interval rather than
outside it.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with explicit tail inflation at the 80% and 90% levels.

**σ is calibrated to the measured weekly volatility of this series.** The eight observed week-on-week log
ratios (wk38→46) for cases are −0.215280, +0.240230, −0.050541, +0.048483, +0.044273, −0.073504,
−0.030103, −0.013186; mean **−0.0062035**, Σ(deviations²) = **0.11709608**, sample sd =
√(0.11709608/7) = **0.1293**. For deaths the same calculation on −0.145182, +0.154151, +0.039392,
−0.052879, +0.254325, −0.176026, −0.047120, +0.096097 gives mean **+0.0153448**, Σ(deviations²) =
**0.15442586**, sd = √(0.15442586/7) = **0.1485**. **Death volatility again exceeds case volatility
(0.149 vs 0.129, ratio 1.149)**, so death σ is set above case σ at every horizon on measured rather than
assumed grounds. Both fell from last round (0.1443 and 0.1696) as the week-37 outlier aged out and the two
newest ratios were small.

**Adopted σ** — cases **0.138/0.142** (down/up) at `+1`, **0.200/0.208** at `+2`, **0.248/0.262** at `+3`,
**0.288/0.308** at `+4`; deaths **0.162/0.172**, **0.230/0.248**, **0.280/0.305**, **0.322/0.352**. Tail
inflation beyond the lognormal: cases ×0.97/×1.03 at the 80% level and ×0.92/×1.10 at the 90% level;
deaths ×0.97/**×1.06** and ×0.92/**×1.18**, the asymmetry carrying the withheld **+314**.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% case leg 377–714 around 514, ×0.73 to ×1.39). It is an **8-day bridging
  leg** containing one nowcast day (12.8% of the leg) and one unobserved week; σ of 0.138 is just above the
  one-week measured sd of 0.1293, carrying the nowcast variance plus trend uncertainty.
* σ grows to 0.200 at `+2`, 0.248 at `+3` and 0.288 at `+4` — close to the √k accumulation of a random walk
  in logs (0.138 × √2 = 0.195, × √3 = 0.239, × √4 = 0.276), inflated for trend uncertainty and then damped
  for mean reversion. Widths are **narrower than last round** at every horizon because measured volatility
  fell (0.144 → 0.129 for cases, 0.170 → 0.149 for deaths) and because this week's data-quality checks were
  all clean — not because confidence in the direction has increased.
* Six identified mechanisms drive the tails rather than generic noise:
  (i) **the Nord-Ubangi batch** — 51 blocked samples that will print together when the laboratory is
  restored (upper tail; 8 cases are already in the median);
  (ii) **the ADF massacres at Mabalako and Aloya** that removed suspects and contacts from follow-up, and
  **ring activation at 26.7–38.7%** in North Kivu, which can generate unobserved chains that surface
  2–3 weeks out (upper tail, weighted to `+3`/`+4`);
  (iii) **the withheld +314 death harmonisation**, which can re-enter the national cumulative on any single
  day within the window (death upper tail only — the reason hi80/hi90 are inflated ×1.06 and ×1.18 for
  deaths against ×1.03 and ×1.10 for cases);
  (iv) **the strike-driven reporting failures** — three Ituri crossings, the Kasenyi treatment centre, the
  unpaid September salaries in Ituri and Haut-Uélé and three months' arrears in North Kivu — a mechanical
  reporting channel (lower tail);
  (v) **Tshopo's suspended Bafwasende response and denial rumours**, and the Avakubi closure, which can
  print as a batch (upper tail) or stay unreported (lower tail);
  (vi) **retrospective corrections of either sign** — the +314 (30 Oct, withdrawn), +3 (Yakoma, 28 Oct),
  −10 (21 Oct), +369 (22 Jul) bracket the observed case range (both tails).

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (8 d) | 377 | 468 | **514** | 566 | 714 |
| cases +2 | 284 | 375 | **429** | 494 | 664 |
| cases +3 | 257 | 355 | **420** | 501 | 711 |
| cases +4 | 235 | 338 | **410** | 505 | 748 |
| deaths +1 (8 d) | 192 | 244 | **272** | 305 | 426 |
| deaths +2 | 142 | 193 | **225** | 266 | 399 |
| deaths +3 | 128 | 183 | **221** | 271 | 431 |
| deaths +4 | 116 | 173 | **215** | 273 | 453 |

Worked cumulative example at `+4` (cases): lo90 = 11 376 + (377+284+257+235) = 11 376 + 1 153 = **12 529**;
median = 11 376 + (514+429+420+410) = 11 376 + 1 773 = **13 149**; hi90 = 11 376 + (714+664+711+748) =
11 376 + 2 837 = **14 213**.

**Scenario anchoring of the 90% legs.** A sustained **−10%/week** from 452 gives week 47 = 407 and a `+1`
leg of 66 + 407 = **473**, between lo50 (468) and lo40 (478) — about the **27th percentile**; over four
weeks it gives 452 → 407 → 366 → 329 → 296 and a `+4` leg of **296**, between lo80 (275) and lo70 (304) —
about the **16th percentile**. A return to **flat at 452** gives a `+4` leg of 452, between hi20 (443) and
hi30 (462) — about the **62nd percentile**. Implied sustained weekly ratios off the `+4` leg:
(235/452)^(1/4) = **0.849 (−15.1%/week)** at lo90 and (748/452)^(1/4) = **1.134 (+13.4%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 6 146/12 529 = **49.05%**,
lo50 6 361/12 912 = **49.26%**, median **49.44%**, hi50 6 683/13 442 = **49.72%**,
hi90 7 277/14 213 = **51.20%** — all at or above the observed 48.945%, as the median path requires, and all
far below the known-outcome CFR of **64.36%**.

## 4. Turning points (`forecasts/all/turning_points/2026-11-17.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 475 → 383 → 487 → 463 → 486 → 508
→ 472 → 458 → **452**; week-on-week ratios **0.806, 1.272, 0.951, 1.050, 1.045, 0.929, 0.970, 0.987**;
Rt proxies **0.97** (1 wk), **0.95** (3-wk fit), **0.92** (4 wk), **0.95** (5 wk), **0.98** (6 and 7 wk),
**1.03** (8 wk); log-linear fits **−2.14% (3 wk), −3.73% (4 wk), −2.46% (5 wk), −1.06% (6 wk), −0.98%
(7 wk), +1.14% (8 wk)**. The per-test test (§3.2) puts the *real* per-reported-day change at **−23.1%
positivity nationally on a 17.3% larger sample base**, with the samples-to-suspects ratio moving from 0.891
to 1.270. **The current regime is a shallow, genuine decline of about −2 to −2.5%/week, now corroborated by
two consecutive weeks of detection indicators moving the same way.** *Deaths:* weekly confirmed deaths
222 → 192 → 224 → 233 → 221 → 285 → 239 → 228 → **251**; ratios **0.865, 1.167, 1.040, 0.948, 1.290,
0.839, 0.954, 1.101**; measured weekly log-sd **0.149** against cases' **0.129**; fits **−4.19% (4 wk),
+0.31% (5 wk), +1.35% (7 wk)**. **The current regime for deaths is the same shallow decline interrupted by
a one-week jump in the death:case ratio (0.498 → 0.555)**, driven by a rising treatment-centre share
(37.4% → 42.1%) among a stock of 2 725 unresolved confirmed cases.

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **452**
cases, **251** deaths), not by the extreme touched; up-then-down paths that end net-flat are `plateau`.
Because the present regime is already a mild *decline*, the mapping is: a materially steeper sustained
decline is `peak_decline`; an arrest of the decline is `plateau`; renewed growth is `reacceleration`.
Bands are separated by **sustained weekly ratios ρ = (W(+k)/W(0))^(1/k)**, fixed in ρ across horizons, and
their half-widths are **rescaled with the measured weekly log-sd** (cases 0.1443 → 0.1293, a −10.4% fall,
so last round's ±5.5%/+3.5% becomes ±5.0%/+3.0%):

*Cases.*
* `continued_trend`: **ρ ∈ [0.950, 1.000)** — the present shallow decline persists. Brackets the 1-week
  ratio (0.9869), the 3-week fit (0.9786), the 5-week fit (0.9754), the 6- and 7-week fits (0.989, 0.990)
  and the median path (0.9759).
* `peak_decline`: **ρ < 0.950** — a sustained decline steeper than −5%/week (the 4-week fit, 0.9627, sits
  inside `continued_trend`; the 3-week fit at 0.9786 likewise).
* `plateau`: **ρ ∈ [1.000, 1.030)** — the decline is arrested, endpoint net flat to marginally up.
* `reacceleration`: **ρ ≥ 1.030** — renewed sustained growth above +3%/week.
* Level thresholds (452 × 0.950^k, 452, 452 × 1.030^k): `+1` **429.40 / 452.00 / 465.56**;
  `+2` **407.93 / 452.00 / 479.53**; `+3` **387.53 / 452.00 / 493.91**; `+4` **368.16 / 452.00 / 508.73**.

*Deaths.* Same construction with the bands widened by the ratio of measured sds (0.1485/0.1293 = 1.149):
`peak_decline` ρ < **0.943**; `continued_trend` **[0.943, 1.000)**; `plateau` **[1.000, 1.034)**;
`reacceleration` ρ ≥ **1.034**. Level thresholds: `+1` **236.69 / 251.00 / 259.53**;
`+2` **223.20 / 251.00 / 268.36**; `+3` **210.48 / 251.00 / 277.48**; `+4` **198.48 / 251.00 / 286.92**.

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles is converted to
a **weekly rate** W(+k) and the probability mass below each level threshold is read off by linear
interpolation on the quantile ladder, so **every path is classified**. At `+2..+4` the legs are already
weekly rates (the backlog allowance is part of the *reported* weekly rate, and the specification states
that the regimes are defined on the reported series, so reporting artifacts can change them). At `+1` the
8-day bridge is converted **proportionally**: W(+1) = leg × (1 − 66/514) = leg × **0.871595** for cases and
leg × (1 − 37/272) = leg × **0.863971** for deaths. The proportional conversion is coherent with the
multiplicative model and is the one approximation in this step.

*Cases `+1`* (ladder in weekly rates: 328.59, 364.33, 388.73, 399.19, 407.91, 416.62, 424.47, 432.31,
440.16, 448.00, 455.85, 464.56, 473.28, 482.86, 493.32, 504.65, 519.47, 553.46, 622.32 at p = 0.05…0.95):
P(W < 429.40) = 0.35 + 0.05 × (429.40 − 424.47)/(432.31 − 424.47) = 0.35 + 0.05 × 0.6288 = **0.3814**;
P(W < 452.00) = 0.50 + 0.05 × 4.00/7.85 = **0.5255**;
P(W < 465.56) = 0.60 + 0.05 × 1.00/8.72 = **0.6057**.
⇒ peak_decline **0.381**, continued_trend 0.5255 − 0.3814 = **0.144**, plateau 0.6057 − 0.5255 = **0.080**,
reacceleration 1 − 0.6057 = **0.394**. Rounded to **0.38 / 0.14 / 0.08 / 0.40** (sum 1.00).
*Cases `+2`*: P(<407.93) = 0.35 + 0.05 × 10.93/11 = **0.3997**; P(<452) = **0.600** (452 is exactly hi20);
P(<479.53) = 0.70 + 0.05 × 1.53/16 = **0.7048** ⇒ **0.40 / 0.20 / 0.10 / 0.30**.
*Cases `+3`*: P(<387.53) = 0.35 + 0.05 × 5.53/12 = **0.3730**; P(<452) = 0.60 + 0.05 × 3/16 = **0.6094**;
P(<493.91) = 0.70 + 0.05 × 11.91/19 = **0.7313** ⇒ **0.37 / 0.24 / 0.12 / 0.27**.
*Cases `+4`*: P(<368.16) = 0.35 + 0.05 × 1.16/14 = **0.3541**; P(<452) = 0.60 + 0.05 × 9/19 = **0.6237**;
P(<508.73) = 0.75 + 0.05 × 3.73/26 = **0.7572** ⇒ **0.35 / 0.27 / 0.13 / 0.25**.
*Deaths `+1`* (weekly rates = leg × 0.863971: 165.88 … 368.05): P(<236.69) = 0.50 + 0.05 × 1.69/5.18 =
**0.5163**; P(<251) = 0.60 + 0.05 × 5.63/6.05 = **0.6465**; P(<259.53) = 0.70 + 0.05 × 2.07/6.05 =
**0.7171** ⇒ **0.52 / 0.13 / 0.07 / 0.28**.
*Deaths `+2`*: P(<223.20) = 0.45 + 0.05 × 4.20/6 = **0.4850**; P(<251) = 0.65 + 0.05 × 3/8 = **0.6688**;
P(<268.36) = 0.75 + 0.05 × 2.36/11 = **0.7607** ⇒ **0.49 / 0.18 / 0.09 / 0.24**.
*Deaths `+3`*: P(<210.48) = 0.40 + 0.05 × 4.48/7 = **0.4320**; P(<251) = 0.65 + 0.05 × 2/10 = **0.6600**;
P(<277.48) = 0.75 + 0.05 × 6.48/15 = **0.7716** ⇒ **0.43 / 0.23 / 0.11 / 0.23**.
*Deaths `+4`*: P(<198.48) = 0.40 + 0.05 × 0.48/8 = **0.4030**; P(<251) = 0.65 + 0.05 × 5/13 = **0.6692**;
P(<286.92) = 0.75 + 0.05 × 13.92/16 = **0.7935** ⇒ **0.40 / 0.27 / 0.12 / 0.21**.

**Reading the result.** `continued_trend` rises monotonically with horizon (cases 0.14 → 0.27; deaths
0.13 → 0.27) because the ρ-bands widen in level terms faster than σ grows, so a multi-week average is a
better-identified object than a single week. For **cases**, `reacceleration` is modal at `+1` (0.40) purely
because one week of noise with log-sd 0.129 easily clears a +3% threshold when the median weekly rate (448)
sits only 0.9% below W(0); it falls to 0.25 by `+4`, where it would require a genuine sustained rebound.
`peak_decline` is the modal multi-week case regime (0.35–0.40). For **deaths**, the picture is the mirror
image: `peak_decline` is modal at every horizon (0.40–0.52) because W(0) = 251 is a locally high week and
the forward path (235 weekly equivalent at `+1`) sits 6.4% below it — a direct consequence of the §3.6
decision to treat the 0.555 death:case ratio as reverting to 0.525 rather than as a new level. Probabilities
are point-in-time and need not be monotone; for cases `peak_decline` peaks at `+2` (0.40) and then falls,
because a steepening decline is most likely to be visible soon and is harder to sustain at that rate for
four weeks.

## 5. Spillover (`forecasts/all/spread/2026-11-17.csv`)

**Event windows.** Both events are defined as occurring **after the information cutoff (2026-11-17) and by
`horizon_date`**, so the exposure windows are **5 / 12 / 19 / 26 days = 0.714 / 1.714 / 2.714 / 3.714
weeks**. Each neighbour is given a constant weekly hazard *h* of a first reported importation, with
cumulative P(+k) = 1 − (1 − h)^(weeks), which is automatically non-decreasing.

**Evidence base at the anchor.**
* **No neighbour has reported a confirmed case since Uganda's last on 2026-06-21** — **146 case-free days**,
  with Uganda's outbreak declared over on 28 July 2026 and 831/831 contacts completed.
* **Exportation precedent in this outbreak**: Uganda (15 imported + 5 local, May–June), France (medevac,
  ended 24 June), **Kenya (9 confirmed, 2 deaths, Nairobi; last confirmed case 19 October)**, **Nigeria
  (1 imported, Abuja, 20 October, no secondary transmission)**, Switzerland (medevac 26 October), **United
  Kingdom (medevac from Bunia, reported 5 November)** and, new this round, **Germany** (`active`, no date
  or route given). **Seven of the eight events were air events to non-neighbours or medevacs; none is a
  land importation into a neighbour since June.**
* **The Ugandan transit exposure is now definitively closed.** Africa CDC reports for 1 November that **all
  60 contacts listed around the Kenyan index case — points-of-entry staff, hotel staff and transport
  operators — completed their 21-day follow-up without symptoms by 25 October 2026**, and that Uganda has
  reported no confirmed case or death since 28 July. This is the single largest change from last round and
  it is a **downgrade**.
* **DRC trajectory near each border (from §3.1/§3.5).** Uganda-facing: **Mahagi active (last case
  4 November)**, **Mutwanga active (12 November)**, **Kambala reactivated (12 November)**, Tchomia
  (29 October), **Aru silent since 25 October (20 days)**, Ariwara `ended`; the Ituri path is flat (×0.99)
  and North Kivu's declining (×0.95). South-Sudan-facing: Aru (25 October) and **Dungu `ended`
  (18 September)**, but **Watsa (Haut-Uélé) newly affected on 11 November** and the Haut-Uélé component up
  29 → 38 — the northern Uélé axis is a widening front, with mining-related mobility (Kibali Gold Mine
  points of control at Aungba and Boh under preparation). CAR-facing: **Nord-Ubangi remains the one
  expanding focus in the country** (`active` to 10 November, Wapinda 10 November, Yakoma 6 November) and
  **its Yakoma laboratory was non-operational on 14 November with 51 samples blocked and sampling
  stopped**, so the DRC-side signal there is suppressed rather than absent; Bas-Uélé has reported nothing
  for 36 days. Republic-of-the-Congo-facing: **Sud-Ubangi silent since 22 September (53 days)**.
  Rwanda/Burundi/Tanzania-facing: **South Kivu `ended` since 29 May**; North Kivu's affected zones lie
  north and west of the Rwanda border — but **UNHCR notified on 12 November the voluntary repatriation of
  1 003 Congolese refugees from the Kishebere and Rusuma camps in Burundi into South Kivu**, an organised,
  dated, two-way DRC–Burundi corridor arriving through crossings with **no isolation capacity and the
  country's lowest point-of-entry reporting completeness (56%, five of nine sites)**. Angola/Zambia: no
  affected province within ~1 500 km.
* **Movement and control.** The **Avakubi point of control (Nia-Nia axis) was non-functional for insecurity
  on every reported day 6–13 November**; **PK6 in Haut-Uélé let travellers pass without screening under
  pressure from state services (8 November)**; **strikes and payment delays are listed as causes of the
  non-functionality of several points of entry and control nationally (11–13 November)**, with three Ituri
  crossings on strike and the four Viadana crossings resuming on 13 November; South Kivu passed 9 512 and
  8 608 travellers on 13 and 14 November at 56% reporting completeness with no isolation capacity.
* **Preparedness (WHO, 18 October, unchanged at the cutoff).** DRC and Kenya Priority 1A; **Uganda, CAR,
  South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B**; Angola, Ethiopia, Tanzania, Zambia
  Priority 2; regional technical deployments in **CAR, DRC, Kenya, South Sudan and Uganda**, including
  support visits to the cross-border areas where recent exportation occurred; ten of eleven high-priority
  countries have completed repeat readiness assessments (average 61%). Higher preparedness raises the
  probability that an importation is *detected and reported* while lowering the probability that it seeds
  local transmission; both effects are applied below.

**Adopted `+4` importation probabilities and the implied weekly hazards** (h from
1 − (1 − h)^3.714 = P(+4)): **Uganda 0.300** (h = 0.0916), **CAR 0.205** (0.0599), **South Sudan 0.175**
(0.0505), **Republic of the Congo 0.080** (0.0222), **Rwanda 0.072** (0.0199), **Burundi 0.042** (0.0115),
**Tanzania 0.016** (0.0043), **Zambia 0.010** (0.0027), **Angola 0.007** (0.0019). Worked example
(Uganda): ln(0.700)/3.714 = −0.356675/3.714 = −0.0960354 ⇒ `+1` = 1 − exp(0.714 × −0.0960354) =
1 − exp(−0.0685693) = **0.066**; `+2` = 1 − exp(−0.1646047) = **0.152**; `+3` = 1 − exp(−0.2606401) =
**0.229**. Changes from last round: **Uganda 0.330 → 0.300** (146 case-free days, the Kenyan-index contact
cohort closed clean, Aru silent 20 days, North Kivu declining); **CAR 0.195 → 0.205** (Nord-Ubangi still
expanding *and* its laboratory blocked, so the reported DRC-side signal understates the border-adjacent
hazard); **South Sudan 0.165 → 0.175** (Watsa newly affected, Haut-Uélé up 29 → 38, mining mobility);
**Burundi 0.040 → 0.042** (the 1 003-person organised repatriation corridor into unequipped South Kivu
crossings); **RoC 0.085 → 0.080**, **Rwanda 0.078 → 0.072**, **Tanzania 0.018 → 0.016**, **Zambia
0.011 → 0.010**, **Angola 0.008 → 0.007** (all tracking the −2.4%/week national decline). The net effect is
a **rotation from the eastern to the northern arc**: Uganda down ~9%, CAR and South Sudan up ~5–6%.

**Local transmission.** Conditional on a reported importation, local transmission requires unprotected
pre-detection exposure *and* enough remaining time for a secondary case to be confirmed. Of the importation
events in this outbreak, two produced detected local transmission (Uganda 5 local cases; Kenya 8 secondary
cases, all among already-quarantined contacts), giving a base conditional probability ≈ 0.33 — but only in
the limit of unlimited time. A horizon-dependent fraction of the cumulative importation probability is
therefore applied: **f(+1) = 0.20, f(+2) = 0.26, f(+3) = 0.31, f(+4) = 0.35**, times a country modifier for
detection/response capacity: **CAR and South Sudan ×1.25**, **RoC ×1.15**, **Burundi ×1.05**, **Uganda and
Tanzania ×0.95**, **Angola and Zambia ×0.90**, **Rwanda ×0.80**. Example (Uganda `+4`):
0.300 × 0.35 × 0.95 = **0.100**. Uganda keeps a modifier just below 1 despite its very strong contact
tracing because it is the only neighbour with a demonstrated local chain in this outbreak.

**`ANY_NEIGHBOUR` — dependence assumption.** The nine neighbour events share common drivers (the size and
geographic breadth of DRC transmission, regional movement intensity, and the common WHO readiness
programme), so they are **positively dependent** and independence overstates P(≥1). I therefore use
**ANY = max_i p_i + 0.70 × (P_independent − max_i p_i)**, a 30% shrinkage toward the maximum, which
satisfies the required bounds by construction. Worked example (imported, `+4`): Π(1 − p_i) = 0.700 × 0.795
× 0.825 × 0.920 × 0.928 × 0.958 × 0.984 × 0.990 × 0.993 = **0.363245**, so P_indep = **0.636755**;
max = 0.300; ANY = 0.300 + 0.70 × 0.336755 = **0.536**. Bounds: 0.300 ≤ 0.536 ≤ Σp_i = 0.907 ✓. The same
calculation gives **0.143 / 0.307 / 0.434 / 0.536** (imported) and **0.033 / 0.095 / 0.166 / 0.240**
(local).

**Drivers I could not assess:** no in-repo data on any neighbour's testing volume, alert rate or laboratory
capacity (Uganda's series stops at 28 July); no bilateral movement volumes for any border except the
DRC-side point-of-control totals quoted above; no repository statement on whether any neighbour currently
has suspected cases under investigation; and the Germany record carries no date, route or status detail, so
it informs only the general air-exportation channel and emits no row.

## 6. Underreporting (`forecasts/all/underreporting/2026-11-17.csv`) — nowcast at 2026-11-14

Share of **true** cases (by onset) and deaths (by date of death) up to the anchor that is **never** reported
as confirmed. Reports still pending belong to §7.

1. **Observed-vs-plausible CFR.** Reported 5 568/11 376 = **48.945%**. Taking death ascertainment **0.735**
   and a true CFR of **40%**: true deaths = 5 568/0.735 = **7 575.5**; true cases = 7 575.5/0.40 =
   **18 938.8**; case reporting rate = 11 376/18 938.8 = **0.6007**. At a true CFR of 38%: 19 935.5 ⇒
   **0.5706**; at 42%: 18 037.0 ⇒ **0.6307**. Central **0.571–0.631, midpoint 0.601**.
2. **The sampling pipeline has moved from deficit to surplus** — samples ÷ validated suspects
   **0.891 → 1.270**. The strongest positive in the file.
3. **Testing volume up and positivity down** — 485.7 → 569.5 samples/reported day (+17.3%), positivity
   13.18% → 10.14% (−23.1%); WHO's weekly cut corroborates (3 328 at 13.2% against 2 885 at 16.3%). Positive.
4. **Laboratory network expanded** — 26 → **30 reporting laboratories**; all 15 Ituri laboratories
   functional on 12 and 14 November. Positive.
5. **Alert verification restored** — 99.8 / 99.6 / 100 / 100 / 100% across 10–14 November against 92.3% on
   6 November, with all validated suspects investigated every day. Positive. Alert volume flat
   (3 894/day against 3 983/day).
6. **Contact follow-up recovered** — mean **82.6%** against 78.9%, having touched 69.8% on 7 November.
   Positive, but still far below the 95% operational target: about one contact in six is not reached daily.
7. **Transfer of investigated suspects to transit or treatment centres** 306+267+210+277+172 =
   **1 232/2 442 = 50.5%**, against 60.8% (49.2% excluding the anomalous 6 November). Unchanged in
   substance: about half of investigated suspects are still not isolated. Neutral-to-negative.
8. **A named, dated detection hole: Nord-Ubangi.** The Yakoma laboratory was **non-operational on
   14 November, blocking 51 pending samples and preventing any sampling**, after 18 samples awaited analysis
   on 12 and 13 November; the province also reports poor communication networks and insufficient
   communication credit for contact follow-up and active case finding. Negative, and bounded in size.
9. **ADF massacres at Mabalako (44 bodies counted, 8 November) and at Aloya, explicitly reported to have
   caused suspects and contacts to be lost to follow-up**, with an attempted arson of the Beni treatment
   centre. Negative, and the clearest single mechanism by which true cases never become confirmed cases.
10. **Ring activation in North Kivu at 11.8–38.7% and household decontamination at 16.7–42.9%** over
    10–14 November; unopened rings mean unlisted contacts. Negative.
11. **The +314 Ituri death correction remains outside the series**, 15 bulletins old — direct evidence that
    the routine death channel leaks.
12. **Community post-mortem share of confirmed deaths fell 62.6% → 57.9%**, i.e. a larger share of deaths
    now occurs among already-confirmed patients inside the system. Mildly positive: people are increasingly
    being found before they die.
13. **Geographic expansion resumed modestly** — Watsa newly affected (67 → 68 of 178 health zones, 247 → 248
    health areas) and Kambala reactivated. Mildly negative (new units start under-ascertained), small.
14. **Care-seeking and acceptance barriers** — a marked decline in attendance at the Bachenze health centre
    (Pawa) due to fear and rumours (9–10 November); Tshopo's dominant rumours that "Ebola does not exist" /
    "is a business" with a call to burn the Bafwasende hospital; Mambasa's weak adherence to safe burials
    and swabbing precisely where cases are rising. Negative.
15. **National IPC structural gaps** — 16 of 20 priority establishments without a functional triage zone,
    20 of 20 without fitted mattresses, 17 of 20 without a 72-hour water supply (11–13 November). Negative,
    mostly for transmission but also for detection of facility-acquired cases.
16. **Pharmaceutical interventions take no ascertainment credit.** There is **no licensed BDBV vaccine**;
    Ervebo is used under research/compassionate protocols (**3 352 persons vaccinated in North Kivu as of
    14 November, of whom 3 235 frontline providers and 117 contacts, with 247 of 3 600 doses remaining**).
    This affects transmission (§3.5), not case or death *detection*, within the window.

**Signals I could not assess:** no in-repo estimate of the paucisymptomatic fraction; no serosurvey; no
capture–recapture; no explicit onset-to-report delay distribution (bearing on §7); no denominator for
suspected cases never tested, since the suspected-case columns of the daily file are stale at 2026-08-04;
and no updated safe-burial coverage percentage, because the burial NPI record was not re-read this round.

⇒ **DRC cases `reporting_rate` 0.605** (50% 0.526–0.679; 90% 0.400–0.785) ⇒ `underreporting_rate`
**0.395** (0.321–0.474; 0.215–0.600) and `underreporting_factor` **1.65** (1.47–1.90; 1.27–2.50).
**Raised from 0.595** on signals 2–6 and 12, which are measured and which have now moved the same way for
two consecutive weeks, and against signals 7, 8, 9, 14 and 15, which are real but bear more on
*transmission* and on bounded local pockets than on national detection; the CFR triangulation independently
centres on **0.601** and the median is set just above it. The ladder is a **logit-normal** with
logit(0.605) = ln(1.531646) = **0.426344** and **σ = 0.48** (last round 0.50) — narrowed one notch, the
first narrowing in three rounds, because the indicators no longer reverse weekly; the 90% legs are widened
by hand from the logit-normal's 0.410/0.771 to **0.400/0.785** to carry the unmeasurable signals (8, 9, 14).

**DRC deaths `reporting_rate` 0.735** (0.673–0.789; 0.556–0.868) ⇒ **0.265** (0.211–0.327; 0.132–0.444)
and factor **1.36** (1.27–1.49; 1.15–1.80). Ladder: logit(0.735) = ln(2.773585) = **1.020127**,
**σ = 0.44**, 90% legs widened from 0.574/0.851 to **0.556/0.868**. Raised a half-notch from 0.720 on the
falling community-death share (more deaths occurring inside the system), the restored ~100% verification
and the recovered contact follow-up; held back from a full notch by the still-withheld **+314**, by the
**44 bodies counted at Mabalako outside any surveillance channel**, by Mambasa's weak swabbing adherence
and by Tshopo's hostility.

Factor legs mirror correctly: 1/0.605 = **1.65** (median), 1/0.679 = **1.47** is the *lo50*,
1/0.526 = **1.90** the *hi50*, 1/0.785 = **1.27** the *lo90*, 1/0.400 = **2.50** the *hi90*; and for deaths
1/0.735 = 1.36, 1/0.789 = 1.27, 1/0.673 = 1.49, 1/0.868 = 1.15, 1/0.556 = 1.80.

**Arithmetic closure.** Implied true CFR = (5 568/0.735)/(11 376/0.605) = 7 575.51/18 803.31 =
**40.288%** against the reported 48.945%; and 0.402882 × (0.735/0.605) = 0.402882 × 1.214876 =
**0.489451** = the observed 0.48945 ✓ — the reported CFR is the true CFR times the death:case ascertainment
ratio. Last round the pair was 0.720/0.595 = 1.210084 with an implied true CFR of 40.283%; this round the
ascertainment ratio **widens slightly to 1.214876** (death detection improved marginally faster than case
detection) while the reported CFR rose 0.199 points, so the implied true CFR is **essentially unchanged at
40.29%** — comfortably inside the 38–42% range used in triangulation step 1.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast); had it applied, 3 525 persons tested
for 20 confirmed cases with 831/831 contacts completed would imply a reporting rate near 0.90. **Kenya,
Nigeria, Switzerland, the UK and Germany likewise emit no row** — none is a land-border neighbour and none
is the forecast country.

## 7. Late reporting for the 2026-11-15 cohort (`forecasts/all/future_underreporting/2026-11-17.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **9–15 November 2026**, restricted to those that will *eventually* be reported as confirmed.
All three quantities are fractions **of that eventually-reported cohort**, which is what makes the
coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid. Basis unchanged from
previous rounds.

**Right-truncation as seen on 2026-11-17.** INSP dailies cover data dates through **14 November** (sitrep
N°184), and **no bulletin is missing inside the cohort week** (N°179–184 cover 9–14 November without a
gap), so **six of the cohort's seven days are covered** and only Sunday 15 November is not. This is one
day's less uncertainty than last round, where 2 November had no bulletin at all. The binding truncation for
an onset-dated cohort remains the **onset-to-confirmation delay**; the missing Sunday is carried as band
width, not as a shift in the centre.

**Delay evidence available (and what is missing).**
* *The sampling drag has turned into a surplus:* samples ÷ validated suspects **1.270** against 0.891.
  Suspects validated but not sampled within the day are by construction confirmed later; that right-hand
  lengthening has gone, and the laboratory is now also absorbing re-samples and post-mortem swabs.
* *Analytical throughput rose sharply* (569.5 against 485.7 samples/reported day) and the reporting network
  expanded **26 → 30 laboratories**, so the laboratory step is not the national constraint.
* *The front of the cascade is complete* — 99.8 / 99.6 / 100 / 100 / 100% verified and 100% of validated
  suspects investigated on every reported day.
* *A dated, localised batch channel is open on the case side* — **Nord-Ubangi's Yakoma laboratory
  non-operational on 14 November, blocking 51 pending samples and preventing sampling**, after 18 samples
  awaited analysis on 12 and 13 November. Those confirmations will arrive together.
* *A dragged, batchy backfill channel is still documented on the death side* — the **29 October Ituri
  harmonisation of 314 deaths, printed on 30 October and withdrawn on 31 October**, still outside the series
  15 bulletins later.
* *Reporting coverage is strike- and security-affected* — unpaid September salaries in Ituri and Haut-Uélé,
  three months' arrears in North Kivu, three Ituri crossings and the Kasenyi treatment centre on strike,
  Avakubi closed, Bafwasende response suspended, Tshopo reagent and diesel stock-outs with persistent
  invalid swabs.
* *About a third of confirmations are made at death:* **124 community post-mortem confirmations against 386
  case confirmations over 9–14 November (32.1%)**; for that share the onset-to-confirmation delay is
  essentially the onset-to-death interval.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curves below are structural constructions anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and are flagged as the largest single
  judgement in this deliverable.

**Case delay curve adopted** (cumulative share of an onset cohort confirmed within *d* days of onset),
**accelerated a further notch** on the sampling surplus, the throughput rise and the gap-free bulletin week:
F(0)=0.032, F(1)=0.098, F(2)=0.196, F(3)=0.322, F(4)=0.446, F(5)=0.564, F(6)=0.660, F(13)=0.952,
F(20)=0.985, F(27)=0.9935, F(34)=0.9970 (median ≈ **4.45 days**, against 4.6 last round). Averaging over the
seven onset days (onset on day *j* has 6 − *j* days available at the week's end):
share confirmed by **2026-11-15** = (0.660+0.564+0.446+0.322+0.196+0.098+0.032)/7 = 2.318/7 = **0.331**
⇒ `unreported_this_week` = **0.669**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.292/7 = 0.0417143/day) gives 0.701714, 0.743429, 0.785143, 0.826857, 0.868571, 0.910286, 0.952,
mean 5.788/7 = **0.827**. By `+2` (14–20 days, step 0.0047143) the mean is F(17) = **0.971**; by `+3`
(21–27, step 0.0012143) it is F(24) = **0.990**; by `+4` (28–34, step 0.0005) it is F(31) = **0.995**.
⇒ `still_unreported_fraction` **0.173 / 0.029 / 0.010 / 0.005** and `late_report_fraction`
**0.496 / 0.144 / 0.019 / 0.005**.
Identity on the median scenario: 0.496 + 0.144 + 0.019 + 0.005 + 0.005 = **0.669** ✓

**Death delay curve adopted.** Deaths are dated by date of death and split **42.1% facility / 57.9%
community** (the 214 confirmed deaths of 9–14 November: 90 in treatment centres, 124 community post-mortem).
A facility death is a death in an already-confirmed patient and enters the same day's bulletin
(F(0) ≈ 0.86); a community death requires a post-mortem swab and a result (F(0) ≈ 0.25, F(1) ≈ 0.58,
F(2) ≈ 0.80). Blending at 0.421/0.579: F(0)=0.5068, F(1)=0.7358, F(2)=0.8737, F(3)=0.9242, F(4)=0.9495,
F(5)=0.9652, F(6)=0.9736 ⇒ same-week share = 5.9287/7 = **0.847**, trimmed to **0.825** for **the withheld
+314**, the **44 Mabalako bodies outside the surveillance channel**, **Mambasa's weak swabbing adherence**
and **Tshopo's suspended Bafwasende response** ⇒ `unreported_this_week` = **0.175**.
The cohort's cumulative reported shares are then **0.825 (week end), 0.948 (+1), 0.974 (+2), 0.986 (+3),
0.993 (+4)** ⇒ `still_unreported_fraction` **0.052 / 0.026 / 0.014 / 0.007** and `late_report_fraction`
**0.123 / 0.026 / 0.012 / 0.007**.
Identity: 0.123 + 0.026 + 0.012 + 0.007 + 0.007 = **0.175** ✓

**Why deaths are much less truncated than cases, and why both improved again:** the death cohort is indexed
by an event that is itself the detection trigger for nearly three-fifths of it and that occurs inside a
treatment centre for the rest, whereas the case cohort is indexed by an event (onset) that precedes every
step of the detection cascade. Both improved this round — cases **0.680 → 0.669**, deaths **0.185 → 0.175**
— because the sampling drag has turned into a surplus and the cohort week contains no missing bulletin,
while the death-side reconciliation channel remains batchy and so is improved by less.

**Intervals.** Quantiles are built from 19 scenarios indexed by delay-curve speed (median **3.2 days** at
the fast end, **7.0 days** at the slow end) with a second, orthogonal driver for tail shape — fast
laboratory catch-up (evidenced by the 1.270 sampling ratio, 569.5 samples/day, the 26→30 laboratory
expansion and ~100% verification) against a dragged batch backlog (evidenced by the 51 blocked Nord-Ubangi
samples, the Tshopo reagent and diesel stock-outs, the strike-closed Ituri crossings, the suspended
Bafwasende response and the 314-death harmonisation printed and withdrawn within 24 hours). Because the map
from scenario to *incremental* `late_report_fraction` is non-monotone (a slower curve both delays and
flattens the arrivals), the identities hold exactly on each scenario but only approximately at the quantile
level, as the specification allows. Note that `late_report_+1` is **narrowly banded** (cases 0.412–0.600)
because it is hump-shaped in the scenario driver: a fast curve leaves less to arrive in `+1` because more
already arrived in week 0, and a slow curve leaves less because it has not yet arrived.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
0.372 ≥ 0.148 ≥ 0.064 ≥ 0.030; cases median 0.173 ≥ 0.029 ≥ 0.010 ≥ 0.005; cases lo90
0.072 ≥ 0.006 ≥ 0.002 ≥ 0.001; deaths hi90 0.158 ≥ 0.100 ≥ 0.062 ≥ 0.039; deaths median
0.052 ≥ 0.026 ≥ 0.014 ≥ 0.007; deaths lo90 0.018 ≥ 0.008 ≥ 0.004 ≥ 0.002) and never exceeds
`unreported_this_week` at the same level. All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
   as the Numbers file: each of the 19 leg quantiles is converted to a weekly rate — at `+1` by the
   proportional bridge factors **0.871595 (cases)** and **0.863971 (deaths)**, at `+2..+4` directly — and
   the mass below each level threshold is interpolated, so every path is classified, not the median (§4
   shows the full `+1…+4` arithmetic for both metrics). The median path's weekly ratios (0.9912, 0.9576,
   0.9790, 0.9762; Rt ≈ 0.95) sit **inside the `continued_trend` band [0.950, 1.000) at every horizon**,
   which is why `continued_trend` rises to 0.27 at `+4` for both metrics. **Changed from last round:**
   W(0) moves 454 → **452** (cases) and 230 → **251** (deaths); the ρ-band half-widths are **rescaled with
   the measured weekly log-sd** (cases 0.1443 → 0.1293 ⇒ [0.945, 1.035) → [0.950, 1.030)); and because the
   death:case ratio is treated as reverting from 0.555 to 0.525, `peak_decline` becomes the modal death
   regime at every horizon (0.40–0.52) where last round it was 0.29–0.34.
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   15 November – 13 December**, at the §6 pair (cases **0.605**, deaths **0.735**). That assumption is
   better supported than last round — the samples-to-suspects ratio has gone 0.98 → 0.82 → 0.89 → **1.27**
   over four weeks, i.e. it has stopped oscillating and is now clearly above 1 — but the instability of the
   preceding three weeks is still carried as *width*, not as drift: mechanism (i) of §3.7 (the Nord-Ubangi
   batch) is the upper tail, mechanisms (iv) and (v) (strike-driven failure or batch prints) populate both.
   Importantly, the §6 **upgrade** of case ascertainment and the §3 **decline** of the case path are not in
   tension: better detection applied to a falling true incidence is exactly what "more tests, much lower
   positivity, flat confirmations" means, and it implies the *true* decline is steeper than the reported
   one. The reported death-to-case relationship is kept consistent with the different ascertainment of the
   two metrics: the implied true CFR is **40.288%** and the reported CFR is exactly
   0.402882 × (0.735/0.605) = **48.945%**; the forecast cumulative CFR at `+4` is **49.441%**, which would
   require the ascertainment ratio to drift from 1.214876 to 0.49441/0.402882 = **1.2272**, i.e. **+1.0%** —
   and I explicitly do **not** attribute that to an ascertainment change. It is the arithmetic of a forward
   weekly death:case ratio of 0.525 sitting above the cumulative stock ratio of 0.489. Death bands stay
   wider and **skewed upward**, justified by the single dated quantity, the withheld **+314**.
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
   arrive, §7 the delay among those that do. The implied share of the **cohort's true** cases reported by
   `+k` is `reporting_rate × (1 − still_unreported_+k)` = 0.605 × (0.827, 0.971, 0.990, 0.995) =
   **0.500 / 0.587 / 0.599 / 0.602**, converging on the §6 asymptote **0.605**; for deaths
   0.735 × (0.948, 0.974, 0.986, 0.993) = **0.697 / 0.716 / 0.725 / 0.730**, converging on **0.735**. At the
   week's end the cohort stands at 0.605 × 0.331 = **0.200** of true cases and 0.735 × 0.825 = **0.606** of
   true deaths already reported. All are plausible: the case figure at `+1` (0.500) is below the stock-wide
   rate because a two-week-old cohort is still filling in, and nothing exceeds its asymptote.
4. **Late reporting ↔ numbers.** The late reports arriving inside the horizon intervals are part of the
   reported counts in §3.1. The two are kept consistent in a single quantity: the **+8 backlog allowance at
   `+1`** (§3.5) is the **51 blocked Nord-Ubangi samples** that §7 names as the one open batch channel on
   the case side, while §7's `late_report_fraction` of **0.496** says that roughly half of the week-46
   cohort's eventual confirmations print inside the `+1` leg as ordinary backfill — which is already the
   dominant part of that leg's 514 and is why only a small *extra*, province-specific allowance is added.
   Nationally there is **no deferral stock to add at all**, because the samples-to-suspects ratio is now
   **1.270**, in surplus. The recent flattening (508 → 472 → 458 → 452) is explicitly read in the light of
   §7: because the §7 curve **accelerated** rather than decelerated for a second consecutive round, the
   flattening cannot be attributed to a lengthening backfill, which is the central reason it is taken as a
   real decline in §3.2.
5. **Spillover ↔ the rest.** The spillover file uses the **same anchor (2026-11-14)** and the same hotspot
   read. The §3.5 component model feeds each neighbour directly: the **Ituri −1%/week and North Kivu
   −5%/week** paths, together with Aru's 20 silent days and the closure of the Kenyan-index contact cohort,
   are why **Uganda falls hardest (0.330 → 0.300)**; the **Haut-Uélé component's rise (29 → 38) with Watsa
   newly affected on 11 November** is why **South Sudan is raised (0.165 → 0.175)**; the **Bas-Uélé +
   Ubangis component, with Nord-Ubangi active to 10 November and its laboratory blocked, is the only one
   rising**, which is why **CAR is raised and sits second (0.195 → 0.205)**; **Tshopo's flat path** is
   interior and bears on no neighbour; and **South Kivu's `ended` status** is why Rwanda, Burundi and
   Tanzania stay low, with Burundi nudged up only on the dated 1 003-person repatriation corridor. The §4
   regime mass feeds the spillover tails qualitatively: with case `reacceleration` at 0.25–0.40 the hazards
   are not set at the level a monotonically declining epidemic would justify, which is why the eastern-arc
   neighbours are cut by only ~8–9% rather than by the ~20% a pure median-path extrapolation would give.

## 9. Self-check

* **Files written** (none overwrites a previous round):
  `forecasts/all/numbers/2026-11-17.csv` (**16** rows), `forecasts/all/turning_points/2026-11-17.csv`
  (**40**), `forecasts/all/spread/2026-11-17.csv` (**80**), `forecasts/all/underreporting/2026-11-17.csv`
  (**6**), `forecasts/all/future_underreporting/2026-11-17.csv` (**18**).
* **Shared frame identical everywhere:** `forecast_date` 2026-11-17; `anchor_date` 2026-11-14;
  `days_from_anchor` 8 / 15 / 22 / 29; `horizon_date` 2026-11-22 / 11-29 / 12-06 / 12-13;
  `current_week_ending` 2026-11-15 with `horizon_week_ending` = the same four dates.
* **Numbers:** interval ladders ascending at every row; cumulative ≥ anchor (min 11 753 > 11 376 for cases;
  5 760 > 5 568 for deaths) and non-decreasing across horizons at every quantile (e.g. cases lo90
  11 753 ≤ 12 037 ≤ 12 294 ≤ 12 529; hi90 12 090 ≤ 12 754 ≤ 13 465 ≤ 14 213); `+1` cumulative = anchor +
  `+1` new at **every** quantile by construction (11 376 + 377 = 11 753 … 11 376 + 714 = 12 090); all values
  non-negative integers.
* **Turning points:** `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` at all eight metric × horizon cells
  (cases: 0.14+0.86, 0.20+0.80, 0.24+0.76, 0.27+0.73 with 0.08+0.38+0.40 = 0.86, 0.10+0.40+0.30 = 0.80,
  0.12+0.37+0.27 = 0.76, 0.13+0.35+0.25 = 0.73; deaths: 0.13+0.87, 0.18+0.82, 0.23+0.77, 0.27+0.73 with
  0.07+0.52+0.28 = 0.87, 0.09+0.49+0.24 = 0.82, 0.11+0.43+0.23 = 0.77, 0.12+0.40+0.21 = 0.73). Regimes are
  defined on **new** cases and **new** deaths; each metric uses its own series; probabilities come from the
  Numbers distribution and are non-monotone where the arithmetic makes them so.
* **Spillover:** non-decreasing across `+1..+4` for all 20 series; `local_transmission ≤ imported_case`
  everywhere (tightest: Uganda `+4` 0.100 ≤ 0.300); `ANY_NEIGHBOUR` within bounds at all eight cells
  (imported `+4`: 0.300 ≤ 0.536 ≤ 0.907; local `+4`: 0.100 ≤ 0.240 ≤ 0.344).
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` with bounds swapped, verified at the median and at lo90/hi90 for both metrics.
* **Late reporting:** medians satisfy both identities (cases 0.496+0.144+0.019+0.005+0.005 = 0.669;
  deaths 0.123+0.026+0.012+0.007+0.007 = 0.175); `still_unreported` non-increasing in *k* at every quantile
  level and never above `unreported_this_week`; all fractions in [0, 1].
* **Traceability:** every current-outbreak figure in this file traces to a repository file named in §1, and
  every CSV value traces to the arithmetic shown in §3.5–§3.7 (Numbers), §4 (turning points), §5
  (spillover), §6 (underreporting) or §7 (late reporting).
