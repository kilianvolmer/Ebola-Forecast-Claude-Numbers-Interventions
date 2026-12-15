# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-12-15

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**. Repository
data only; no internet, no code execution; every current-outbreak figure traces to a file listed in §1 and
every parameter is derived by hand with the arithmetic shown. `forecasts/all/*/2026-12-08.csv` and
`reasoning/2026-12-08_all-forecast.md` are the previous round and are **scored** (§3.4), not copied. There
is no `prior_forecasts/` mount this session; the previous round is read in-repo.

**Headline this round — the two metrics have converged back onto a single, mild decline, and the fall in
cases is now in the *right* channel.** On the six matched Monday–Saturday days, confirmed cases fell
**392 → 370 (−5.6%)** and confirmed deaths fell **250 → 214 (−14.4%)**; but unlike last round the
composition **improved**: post-mortem community confirmations fell **158 → 121 (−23.4%)**, so the
post-mortem share of confirmations dropped **40.3% → 32.7%** and **living-case confirmations actually rose
39.0 → 41.5 per day (+6.4%)**. The single cleanest leading indicator in the file is North Kivu's
**new-sample positivity, which fell monotonically through the week — 23.7% (7 Dec), 15% (8 Dec), 11%
(9 Dec), 15% (10 Dec), 9.5% (11 Dec), 6.7% (12 Dec)**. Internally, **Ituri resumed its decline
(199 → 185 → 187 → 160, four-week fit −6.23%/week)** and **North Kivu turned over (227 → 255 → 271 → 256)**
with its three-week fit at **+0.20%, i.e. flat**. The **pharmaceutical channel changed sign**: the
stock-out of early December was resolved and vaccination resumed at scale — North Kivu's cumulative went
**7 499 (7 Dec) → 9 336 (12 Dec)** out of **10 500 doses received**, with contacts recorded rising
**1 057 → 1 277** (high-risk **438 → 684**), and Haut-Uélé's went **6 099 → 8 162** out of **10 100 doses
received** (94.0% of pre-registered). **Geographic extent is frozen for a third week at 69 of 178 health
zones (38.8%) and 249 of 3 104 health areas (8.0%)**. Against that: **North Kivu's beds are saturating**
(patient load **613 → 652 → 679 → 685**, overall occupancy **63% → 80%**, **suspect beds 98% (268 of
273)**), **its burial swabbing deteriorated** (only **two bodies swabbed with eight failures on 8
December**; **76–99 death alerts postponed on every single day of the week**), **Tshopo's death channel is
effectively non-functional** (1 swab from 17 burial alerts on 11 December; 3 from 12 on 12 December; no
complete burial on either day), **Haut-Uélé's measurement apparatus is still broken** (laboratory
reporting **3 of 13 health zones** on 8 and 10 December; point-of-entry completeness **23.5%** on 9
December; contact follow-up **63.9%**), **health-worker strike movements are now named as a standing
coordination challenge on five consecutive days**, and **a data harmonisation and reconciliation exercise
with Ituri and Tshopo is explicitly under way with a validation meeting pending**. The median case path is
therefore set at **−2.17%/week (implied Rt ≈ 0.954)** and the median death path on a **lagged death:case
ratio of 0.555** (just below the four-term mean of 0.5585) at **−2.12%/week** — for the first time this
autumn the two metrics are set on the *same* mild decline. On spillover the whole eastern arc is trimmed:
**Uganda 0.340 → 0.325** (Mahagi 11 days quiet, Aru 15, Ariwara 18, Kambala 15, Ituri declining at
−6.2%/week, Uganda 177 days case-free), **South Sudan 0.215 → 0.212** (Watsa still active and growing,
27 → 31 cases, but Haut-Uélé's measurement failure is the only thing holding it up), **CAR 0.190 →
0.185**, **Rwanda 0.072 → 0.070**.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/suspects-in-isolation, 2026-05-14 → **2026-12-12** (line 205). New rows since last round: 12-06 **12 840 / 6 384**, 12-07 **12 888 / 6 416**, 12-08 **12 956 / 6 445**, 12-09 **13 037 / 6 495**, 12-10 **13 105 / 6 545**, 12-11 **13 158 / 6 575**, 12-12 **13 210 / 6 598** (recoveries 3 721; suspects in isolation 1 082). **There is no 2026-12-13 row**, so the Sunday that closes ISO week 50 is unobserved at the cutoff. Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Confirms `latest_date` **2026-12-12**, `latest_value` **13 210** cases / **6 598** deaths / **3 721** recoveries / **1 082** suspects in isolation, source sitrep **N°212** (`insp.cd/sitrep-n212-mve-bdbv-12-12-2026/`). The `github_parser_conflicts` block independently confirms every daily *increment* 12-06 → 12-12 as the parser value (82, 48, 68, 81, 68, 53, 52 cases; 52, 32, 29, 50, 50, 30, 23 deaths) against the GitHub cumulative — twelve-of-twelve agreement on both metrics, seven days running |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21** ⇒ **174 case-free days at the anchor, 177 at the cutoff** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots: 20 confirmed, 2 deaths, **15 imported + 5 local**, 831 contacts listed, 821 completing 21-day follow-up, 3 525 persons tested. The only data-anchored local:imported ratio available |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1320–1328, `last_confirmed_case_date` **2026-12-12**, `active`): sitreps **N°206–N°212** for reporting days 6–12 December with per-province splits (table in §3.1); geographic extent repeated as **69 of 178 health zones (38.8%) and 249 of 3 104 health areas (8.0%)** in every one of N°202–N°212, with "no new health zone affected" each day. Province records: **Ituri** (l. 2643) `active` **12-12**, cumulative **8 590 cases / 4 089 deaths (CFR 47.6%)**, 28 of 36 zones; **North Kivu** (l. 7882) `active` **12-12**, **3 863 / 2 212 (CFR 57.3%)**, 18 of 34 zones; **Haut-Uélé** (l. 22609) `active` **12-12**, **608 / 252 (CFR 41.4%)**, 8 of 13 zones; **Tshopo** (l. 23360) `active` **12-09**; **Nord Ubangi** (l. 28770) **`silent`**, last case **11-10**; **Bas Uélé** (l. 27039) `silent` since **10-09**; **Sud Ubangi** (l. 28356) `ended` 09-22; **South Kivu** (l. 11998) `ended` 05-29. Border/watch zones: **Mutwanga** (l. 27937) `active` **12-12**, cumulative **217 cases / 92 deaths** (was 192/72 at 12-05); **Watsa** (l. 29244) `active` **12-12**, **31 / 7** (was 27/6); **Isiro** (l. 25289) `active` **12-12**, **131 / 62**; **Wamba** (l. 21701) `active` **12-11**; **Pawa** (l. 24643) `active` **12-07**; **Mahagi** (second episode, l. 28995) `active`, last case **12-01** (unchanged — 11 days); **Aru** (l. 12654) `active` **11-27**; **Kambala** (l. 29276) `active` **11-27**; **Ariwara** (l. 29323) `active`, first/last **11-23 / 11-24**; **Kibirizi** (l. 29297) `active`, first/last **11-22 — still no second case**; **Kyondo** (l. 13653) `active` **12-10**; **Tchomia** (l. 18248) `active` 10-29; **Drodro** (l. 29142) `active` 12-01; **Dungu** (l. 28476) `ended` 09-18. Country records (8 only, unchanged): **Uganda** (l. 5949) **`ended` 2026-06-21**; **Kenya** (l. 28581) `silent` 10-19; **Nigeria** (l. 28885) `silent` 10-20; France `ended`; Germany, Switzerland, United Kingdom `active` medevac records. **No record exists for any other neighbour and no new country record appeared** |
| `data/npi-summaries/npi_summary.json` | **Alert record (l. 1198)** — 6 Dec **4 249 alerts (4 098 living, 151 deaths), 100% verified, 361 (8.5%) validated, 150 of 361 transferred**; 7 Dec **4 400 (4 262/138), 100%, 499 (11.3%), 262 transferred**; 8 Dec **5 944 (5 765/179), 5 856 verified (98.5%), 566, 385 transferred**; 9 Dec **4 955 (4 775/180), 100%, 566 (11.4%), 444 investigated (78.4%), 267 transferred**; 10 Dec **4 593 (4 450/143), 100%, 439 (9.6%), 84.3% investigated, 216 transferred**; 11 Dec **4 849 (4 651/198), 100%, 510 (10.5%), 439 investigated (86.1%), 275 transferred**; 12 Dec **4 787 (4 582/205), 100%, 447 (9.3%), 374 investigated (83.7%), 219 transferred**. **Laboratory record (l. 5041)** — per province: North Kivu received/analysed **181 (7 Dec), 290 (8 Dec), 301/299 (9 Dec), 217/210 (10 Dec), 293/259 (11 Dec), 306/300 (12 Dec)** with new-sample positivity **23.7%, 15%, 11%, 15%, 9.5%, 6.7%**; Ituri **189, 270, 244, 206, 259, 241**; Haut-Uélé **22, 21, 17, 18** with **three of 13 laboratories reporting (23.1%)** on 8 and 10 December; Tshopo tiny (6–12 samples/day) with **two of 13 swabs carried out and 10 of 28 suspected cases sampled**. **Burial record, North Kivu (l. 18366)** — 7 Dec **84 new death alerts + 87 carried over, 69 burials, 77 swabbed, no failure, 99 postponed**; 8 Dec **62 alerts, 69 burials, only two bodies swabbed with eight swab failures, 89 postponed, two bodies at Musienene neither swabbed nor secured**; 9 Dec **92 + 72, 87 burials, 83 swabbed, 76 postponed**; 10 Dec **75 + 98, 62 burials, 57 swabbed (five failures), 89 postponed**; 11 Dec **57 burials of 80 alerts (71.3%), 68 swabbed**; 12 Dec **72 + 76, 59 burials, 58 swabbed (four failures), 78 postponed, securing of three bodies failed at Musienene and Kalunguta**. **Burial record, Ituri (l. 3848)** — 7 Dec **54 alerts (7 carried), 39 burials (72.2%), 35 of 42 swabbed (7 failures)**; 8 Dec **84 alerts (8 carried), 62 burials (74%), 59 of 70 swabbed (9 failures)**; 9 Dec **108 alerts (13 carried), 62 burials (57.4%), 79 of 91 swabbed (16 failures), 27 postponed**; 11 Dec **83 alerts (23 carried), 67 of 80 burials (83.8%), 61 of 79 swabbed, 8 failures**; 12 Dec 67 alerts. **Hospitalisation (l. 7705)** — 8 Dec **1 073 patients nationally; North Kivu 652 (184 confirmed + 468 suspected, 76% occupancy)** after 179 admissions/143 discharges, **Ituri 322**; 9 Dec **1 082; North Kivu 679 (194+485, 80%)**, Ituri 313. **Ring/decontamination, North Kivu (l. 11655)** — 35 of 49 rings (7 Dec), 22 of 36 (8 Dec), 37 of 49 (9 Dec), 31 of 43 (10 Dec), 31 of 36 (11 Dec), **30 of 52 (57.7%) (12 Dec)**. **IPC/WASH (l. 19638)** — North Kivu mean score **34.9% (8 Dec), 32.5% (9 Dec, none of 21 establishments above 80%, only four with a one-way triage circuit)**. **Front-line infections (l. 22146)** — two North Kivu providers infected 10 Dec (Beni, Butembo), one more at Katwa 12 Dec |
| `data/context-summaries/context_summary.json` | **Contact record (l. 6256, 41349)** — 7 Dec **81.2% (25 659/31 581)**, 8 Dec **81.6% (24 647/30 215)**, 9 Dec **83.8% (25 394/30 309)**, 10 Dec **80.0% (24 700/30 877)**, 11 Dec **82.8% (26 019/31 420)**, 12 Dec **82.0%**; North Kivu and Haut-Uélé consistently weakest (**63.9% in Haut-Uélé on 10 Dec**); **Ituri's figures were published unchanged on both 8 and 9 December**, a carry-forward flagged by the source itself. **Mortality record (l. 28998)** — community share of the day's confirmed deaths: **51.7% (8 Dec), 70.0% (9 Dec), 54.0% (10 Dec), 50.0% (11 Dec)**. **Lethality (l. 22061)** — **9 Dec: North Kivu cumulative CFR 57.1% against a national 49.8% and an Ituri 47.5%, Beni at 65.5%**. **Laboratory (l. 42800)** — the per-province positivity series above; **Haut-Uélé reporting three of 13 health zones**. **Points of entry (l. 19379, 36443)** — Ituri **159 671 (8 Dec, 98.0% screened)**, 155 123 (9 Dec), **167 697 (10 Dec)**, **166 781 (11 Dec, 96.0% screened, 99.5% sensitised)**; North Kivu 97 121–105 443 at 97.3–98.1%; completeness Ituri **93.5% → 95.1% → 98.4%**, Tshopo **100% (10 Dec)**, **Haut-Uélé collapsed to 23.5% (four of 17) on 9 December**. **Provincial failures** — **Tshopo (l. 42052, 46053)**: family refusals limited post-mortem swabbing to **two of 13 bodies** and sampling to **10 of 28 suspected cases** (9 Dec); **17 burial alerts, all community deaths, for a single swab and no complete burial (11 Dec)**; **12 alerts for three swabs and again no complete burial (12 Dec)**; **eight refusals of isolation (11 Dec) widening to 18 (12 Dec)**; a body at the **PK15 Banalia control point could not be intercepted because taxi drivers refused to collaborate (12 Dec)**. **Bas-Uélé (l. 37170, 40239, 43437)**: a **positive patient escaped from Viadana (8 Dec)**; the **Buta general referral hospital triage non-functional** with bed occupancy displayed as **00%**; **three safe-burial alerts with no burial and no swab (7 Dec)**; **22 of 61 notification sites covered (36%) with no strategic point of entry activated (10 Dec)**; **a febrile 46-year-old traveller intercepted at the PK2 Poko control point en route Amadi → Isiro (9 Dec)**; **the pay administration commission sequestered at the Ganga health-zone office (12 Dec)**. **South Kivu (l. 25621)** — **absent from the provincial alert and contact-follow-up tables altogether on 8 and 9 December, with no point-of-entry, bed-occupancy or community-engagement figures published, so "its epidemiological picture remains unmonitored"**. **Strikes/payment (l. 47190)** — **8 Dec: strike movements of health personnel named among coordination challenges, including the strike of the providers of the Masereka transit centre (North Kivu) and weak provider motivation in Sud-Ubangi**; 9 Dec the same; **10 Dec: social tensions and strikes, psychosocial pillar members still awaiting bonuses**; 11 Dec the same; **12 Dec: "the impact of the health professionals' strike movements on the functioning of the health areas and of the health facilities"**. **Resistance (l. 37681)** — refusals of control, transfer and of the securing and sampling of bodies, and acts of hostility towards teams (10 Dec); refusals of isolation and of sampling on the dead aggravated by insecurity (11 Dec). **Data management (l. 49761)** — **11 and 12 Dec: the harmonisation and reconciliation of data between the data-management pillar and the provinces of Ituri and Tshopo is under way and a harmonisation meeting with stakeholders will be held for validation, while 493 Ituri confirmed deaths remain carried on a separate "to be allocated" line**; (l. 17035) that 493 figure is **unchanged since 16 October**. **Burundi corridor (l. 44643, 31939)** — newest entry remains **26 November**; **no December entry**. **Regional prioritisation (l. 7613)** — WHO's **18 October 2026** categorisation remains the newest (DRC and Kenya Priority 1A; Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B; Angola, Ethiopia, Tanzania, Zambia Priority 2). **WHO onset-curve note (l. 48602)** — **data as of 15 November: confirmed cases by week of symptom onset peaked between late July and mid-August, stayed above 400/week until mid-September and have declined gradually since** |
| `data/pharma-summaries/pharma_summary.json` | **North Kivu vaccination (l. 8547)** — cumulative **7 499 (7 Dec)**; **3 000 doses available in the province (7 Dec, logistics line)**; **232 vaccinated 8 Dec → 7 731**; **288 on 9 Dec → 8 019**; **346 on 10 Dec → 8 365**; **513 on 11 Dec → 8 878, stock 1 621 doses**; **458 on 12 Dec → 9 336 out of 10 500 doses received**; contacts recorded **1 057 → 1 277**, high-risk contacts **438 → 684**. **Haut-Uélé (l. 9295)** — **6 099 of 6 100 doses used with no remaining dose (7 Dec)** before a new stock arrived at Durba; **6 559 of 10 100 received (9 Dec, 3 541 remaining)**; **7 263 (11 Dec, 2 836 remaining)**; **8 162 (12 Dec, 94.0% of 8 687 pre-registered, 1 938 remaining)**. **Tshopo** cumulative **16 663 (9 Dec)**. **Ituri** daily vaccination continuing at Bunia (16 persons) and Rwampara (11 Dec). Case-management records are used **only** for the population-level facts that care activity continued and that bed counts changed; **no clinical, dosing, product-selection or trial-design content is taken from them** |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-12-08.csv`, `reasoning/2026-12-08_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Not re-read / not available this round (declared):** **no WHO weekly external situation report after
number 27 (data as of 15 November)** exists in the repository — I searched for "report 28", "report 29",
"data as of 22 November", "data as of 29 November", "data as of 6 December" and "data as of 13 December"
and found none — so weeks 47–50 have **no independent WHO trend assessment and no WHO weekly testing
total**. **No national daily sample total is published this round**: the laboratory record switched to
per-province lines, so §3.2's weekly sample figure is a **reconstruction** (North Kivu + Ituri + Haut-Uélé
+ Tshopo) and is flagged as approximate wherever used. No regional prioritisation newer than 18 October.
No neighbour-country surveillance series other than Uganda's, which stops at 28 July.

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries
and forecasting method are used. Where repository sources describe vaccination, observational studies or
trials, laboratory work, supportive care or burial operations, only the high-level public-health fact is
taken (that an activity continued, its coverage or dose-receipt count, a supply constraint's existence or
relief, or whether an outcome was reported). **No laboratory, diagnostic, sample-handling, sequencing,
clinical, dosing, product-selection, trial-design or protocol detail is retrieved, restated, reconstructed
or inferred anywhere in this file**, and the repository passages that contain such material (the
case-management and vaccination-study records) are used only for the surveillance and programme-coverage
context they also carry. Where a source mixes such material with safe surveillance context, only the
surveillance context is used.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-12-15** (pipeline runtime contract, a Tuesday). Information cutoff =
  **2026-12-15T06:08Z**; the newest items used are INSP sitrep **N°212 for data date 12 December**
  (published 13 December) and the pharma record's entry reported 13 December.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya, Nigeria, France, Switzerland, the United Kingdom and Germany are `active` or
  `silent` but none has a land border with DRC, so none emits a row**; they enter only as evidence (§5).
* `anchor_date` = **2026-12-12** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases **or** deaths. `anchor` = **13 210 cumulative confirmed cases** and **6 598
  confirmed deaths** (verified directly from the file, line 205, and against the metadata). Crude CFR
  6 598/13 210 = **49.947%** (49.632% at 12-05) — **up 0.315 points in the seven days since the last
  anchor**, against +0.449 points in the six days before that, i.e. the CFR drift is decelerating.
  Recoveries **3 721** ⇒ known-outcome CFR 6 598/(6 598 + 3 721) = 6 598/10 319 = **63.94%**; **2 891**
  confirmed cases have neither died nor recovered in the series.
* **Day-of-week arithmetic, verified independently.** 2026-11-01 was a Sunday ⇒ 11-08, 11-15, 11-22, 11-29
  and **12-06 and 12-13 are Sundays**, so the anchor 2026-12-12 is a **Saturday** and 2026-12-15 is a
  **Tuesday** ✓. (Cross-check: 2026-01-01 was a Thursday; 2026-12-15 is day-of-year 349, i.e. 348 days
  after 1 January, 348 mod 7 = 5, Thursday + 5 = **Tuesday** ✓.) First four Sundays strictly after
  2026-12-15: **2026-12-20, 2026-12-27, 2027-01-03, 2027-01-10** ✓ (December has 31 days, so
  12-27 + 7 = 2027-01-03, + 7 = 2027-01-10). `days_from_anchor` from 2026-12-12: **8, 15, 22, 29**
  (12-12 → 12-20 is 8 days; 12-12 → 12-31 is 19 days, + 10 = 29) ✓.
* `current_week_ending` = **2026-12-13**, the latest Sunday on or before the forecast date. Its horizons
  `+k` = 12-13 + 7k = **12-20 / 12-27 / 2027-01-03 / 2027-01-10** = the same four dates as `horizon_date` ✓
* **The anchor is a Saturday, so `+1` is an 8-day bridging leg**: 2026-12-13 (the unobserved Sunday that
  closes ISO week 50) plus the whole of ISO week 51 (12-14 → 12-20). `+2` = week 52, `+3` = 28 December –
  3 January, `+4` = 4–10 January. 8 + 7 + 7 + 7 = **29** ✓. Structurally identical to last round, which
  calibrated well (§3.4).
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data-quality checks this round

1. **Monotonicity.** Cases 12 758 → 12 840 → 12 888 → 12 956 → 13 037 → 13 105 → 13 158 → 13 210, strictly
   increasing on every reported day ✓. Deaths 6 332 → 6 384 → 6 416 → 6 445 → 6 495 → 6 545 → 6 575 →
   6 598 ✓
2. **Daily increments vs the sitrep narrative — fourteen of fourteen match exactly, for the third
   consecutive round.** Cases: 6 Dec **82** (= 12 840 − 12 758) ✓; 7 Dec **48** ✓; 8 Dec **68** ✓; 9 Dec
   **81** ✓; 10 Dec **68** ✓; 11 Dec **53** ✓; 12 Dec **52** ✓. Deaths: **52, 32, 29, 50, 50, 30, 23** ✓
   against the narrative's community + treatment-centre splits (36+16, 15+17, 15+14, 35+15, 27+23, 15+15,
   14+9). The metadata's `github_parser_conflicts` block independently carries the same seven pairs as
   parser values. **No disagreement at all.** The single 2-death gap of 16 November is carried forward
   unchanged as noise.
3. **Provincial closure for all seven days.** 6 Dec Ituri 32 + Nord-Kivu 49 + Haut-Uélé 1 = **82** ✓;
   7 Dec 11+36+1 = **48** ✓; 8 Dec 28+38+2 = **68** ✓; 9 Dec 39+41+Tshopo 1 = **81** ✓; 10 Dec 24+42+2 =
   **68** ✓; 11 Dec 22+29+2 = **53** ✓; 12 Dec 14+35+3 = **52** ✓. Week-50 Mon–Sat: Ituri **138**,
   Nord-Kivu **221**, Haut-Uélé **10**, Tshopo **1**; sum **370** = 13 210 − 12 840 ✓
4. **Provincial cumulatives close to the national total.** Ituri 8 590 + North Kivu 3 863 + Haut-Uélé 608
   = 13 061 against a national 13 210, residual **149** for Tshopo + Bas-Uélé + the Ubangis + South Kivu;
   deaths 4 089 + 2 212 + 252 = 6 553 against 6 598, residual **45**. Zone counts close exactly:
   Ituri 28/36 + North Kivu 18/34 + Haut-Uélé 8/13 + Tshopo 7/23 + Bas-Uélé 4/11 + Sud-Kivu 1/34 +
   Sud-Ubangi 1/16 + Nord-Ubangi 2/11 = **69 of 178** ✓
5. **One unobserved cohort day.** INSP dailies cover data dates through 12 December (N°212, published
   13 December); **2026-12-13 is not in the series**, so week 50 is six-sevenths observed and the
   late-reporting cohort week (7–13 December) has one entirely unobserved day — **the same structure as
   last round**, so the §7 week-0 bands are not re-scaled.
6. **The +314 Ituri death harmonisation is still withheld, now for 43 consecutive bulletins.** The anchor
   reconciles to the un-harmonised basis exactly: **5 103 at 31 October + 1 495 daily increments to
   12 December = 6 598** ✓. Separately, **493 Ituri confirmed deaths remain on a "to be allocated" line**
   — unchanged since 16 October, and *already inside* the national cumulative, so it is a zone-attribution
   backlog, not a withheld addition. The **new** item is that an **Ituri/Tshopo harmonisation and
   reconciliation exercise is explicitly under way with a validation meeting pending (11–12 December)**,
   which raises the probability that a batch revision lands inside the forecast window. All three drive
   the upward skew of the death bands (§3.7) and the §6 death reporting rate; none is in the median.
7. **Geographic extent frozen for a third week.** **69 of 178 health zones (38.8%)** and **249 of 3 104
   health areas (8.0%)**; N°202–212 each state that no new health zone was affected. **Kibirizi still has
   no second case after 22 November** and **Ariwara none after 24 November**. Nord-Ubangi is 32 days
   case-free, Bas-Uélé 64 days silent, Sud-Ubangi 81 days case-free.
8. **Three standing provincial measurement failures, re-based rather than taken at face value.**
   **Haut-Uélé: laboratory reporting covers three of 13 health zones (23.0–23.1%) on 8 and 10 December**,
   point-of-entry completeness collapsed to **23.5%** on 9 December and contact follow-up to **63.9%** on
   10 December, with only **5% of the day's alerts community-sourced against 67% from active case finding
   (12 December)**. **Tshopo: two of 13 post-mortem swabs and 10 of 28 validated suspects sampled
   (9 December); one swab from 17 burial alerts with no complete burial (11 December); three from 12
   (12 December); refusals of isolation eight then 18.** **South Kivu is absent from the alert and contact
   tables entirely and is explicitly described as unmonitored.** All three are carried in §3.5.
9. **One carry-forward flag.** Ituri's contact figures (7 831 listed, 7 243 seen, 92.5%) were published
   identically on 8 and 9 December before being refreshed on 10 December — the source itself notes the
   epicentre's contribution "appears to have been carried forward". No case or death figure is affected.

## 3. Numbers (`forecasts/all/numbers/2026-12-15.csv`)

### 3.1 Weekly (Sunday) series, with a one-day nowcast to close week 50

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 10-11 | 41 | 9 066 | 4 381 | 463 | 233 | 0.503 |
| 10-18 | 42 | 9 552 | 4 602 | 486 | 221 | 0.455 |
| 10-25 | 43 | 10 060 | 4 887 | 508 | 285 | 0.561 |
| 11-01 | 44 | 10 532 | 5 126 | 472 | 239 | 0.506 |
| 11-08 | 45 | 10 990 | 5 354 | 458 | 228 | 0.498 |
| 11-15 | 46 | 11 432 | 5 593 | 442 | 239 | 0.541 |
| 11-22 | 47 | 11 886 | 5 832 | 454 | 239 | 0.526 |
| 11-29 | 48 | 12 366 | 6 082 | 480 | 250 | 0.521 |
| 12-06 | 49 | 12 840 | 6 384 | **474** | **302** | 0.637 |
| **12-13** | **50** | *(13 269 est.)* | *(6 627 est.)* | **429 (nowcast)** | **243 (nowcast)** | **0.566** |

**Week 49 is now fully observed and realised at 474 / 302**, against last round's nowcast of 447 / 278 —
the Sunday 6 December print was **82 cases and 52 deaths**, far above the nowcast of 55 / 28. That is the
single most useful calibration lesson of the round and it is applied directly below.

**The week-50 nowcast, derived by hand.** Six of seven days are observed: **370 cases and 214 deaths**
over 7–12 December. The missing day is Sunday 13 December. Sunday ratios (Sunday print ÷ the same week's
Mon–Sat daily mean), now with four observations rather than three: **cases** 11-15 56/(386/6 = 64.33) =
**0.8705**; 11-22 65/(389/6 = 64.83) = **1.0026**; 11-29 48/(432/6 = 72.00) = **0.6667**; **12-06
82/(392/6 = 65.333) = 1.2551**. Mean = (0.8705 + 1.0026 + 0.6667 + 1.2551)/4 = 3.7949/4 = **0.9487**
(last round I used a three-Sunday mean of 0.8466 and under-shot by 27 cases). Week 50's Mon–Sat mean is
370/6 = **61.667**, so the Sunday nowcast is 61.667 × 0.9487 = **58.5 ⇒ 59**, and **W(0) cases = 370 + 59
= 429**. For **deaths** the four Sundays give 25/35.667 = **0.7009**, 22/36.167 = **0.6083**,
26/37.333 = **0.6964**, 52/41.667 = **1.2480**, mean **0.8134**; week 50's Mon–Sat mean is 214/6 =
**35.667**, so the nowcast is 35.667 × 0.8134 = **29.0 ⇒ 29**, and **W(0) deaths = 214 + 29 = 243**.

**Matched six-day comparisons (weeks 48–50 all have six Mon–Sat days reported):**

| Quantity (Mon–Sat) | wk 48 | wk 49 | wk 50 | wk49→50 |
|---|---|---|---|---|
| Confirmed cases | 432 | 392 | **370** | **−5.6%** |
| Confirmed deaths | 224 | 250 | **214** | **−14.4%** |
| Community post-mortem deaths | 157\* | 158 | **121** | **−23.4%** |
| Living-case confirmations/day | 46.1\* | 39.0 | **41.5** | **+6.4%** |
| Post-mortem share of confirmations | 32.7%\* | 40.3% | **32.7%** | **−7.6 pts** |
| Alerts/day | 4 245.8 | 5 193.5 | **4 921.3** | **−5.2%** |
| Validated suspects/day | 467.8 | 512.8 | **504.5** | **−1.6%** |
| Validated suspects transferred | — | 52.7%† | **53.7%** | **+1.0 pt** |
| Samples analysed (reconstructed) | 3 250 | 3 189 | **≈3 104** | **≈−2.7%** |
| Positivity (reconstructed) | 13.29% | 12.29% | **≈11.92%** | **−3.0% rel.** |

\* full-week week-48 figures. † single day (1 December). Week-50 alert sum: 4 400+5 944+4 955+4 593+
4 849+4 787 = **29 528**; validated: 499+566+566+439+510+447 = **3 027**; transferred: 262+385+267+216+
275+219 = **1 624** (53.7%). Week-50 samples reconstructed from the provincial lines: 7 Dec 181+189+22 ≈
**398**; 8 Dec 290+270+21 ≈ **600**; 9 Dec 299+244+17 ≈ **566**; 10 Dec 210+206+18 ≈ **440**;
11 Dec 259+259+~20 ≈ **540**; 12 Dec 300+241+~20 ≈ **560**; total ≈ **3 104**, mean ≈ **517/day**. This is
flagged as approximate because no national total is published.

**Provincial decomposition.** Week-50 totals are the six observed days plus the Sunday nowcast of 59
allocated in proportion to each province's Mon–Sat share (Ituri 138/370 = 37.3%, Nord-Kivu 221/370 =
59.7%, Haut-Uélé 2.7%, Tshopo 0.3% ⇒ 22 / 35 / 2 / 0):

| Province | wk 46 | wk 47 | wk 48 | wk 49 | wk 50 | wk50/wk49 | 4-week log-linear fit |
|---|---|---|---|---|---|---|---|
| Ituri | 227 | 199 | 185 | 187 | **160** | 0.856 | **−6.23%/wk** |
| Nord-Kivu | 169 | 227 | 255 | 271 | **256** | 0.945 | +4.31%/wk (3-wk fit **+0.20%**) |
| Haut-Uélé | 35 | 27 | 30 | 15 | **12** | 0.800 | suppressed (3 of 13 labs) |
| Tshopo | 10 | 1 | 10 | 1 | **1** | — | suppressed (2 of 13 swabs) |
| Bas-Uélé + Ubangis | 1 | 0 | 0 | 0 | **0** | — | — |
| **Total** | **442** | **454** | **480** | **474** | **429** | **0.905** | **−1.81%/wk (4 wk)** |

Ituri fit arithmetic (199, 185, 187, 160): ln = 5.293305, 5.220356, 5.231109, 5.075174; ȳ = 5.204986;
Σ(x−x̄)(y−ȳ) = (−1.5)(0.088319) + (−0.5)(0.015370) + (0.5)(0.026123) + (1.5)(−0.129812) = **−0.321820**;
/5 ⇒ slope **−0.0643640/wk**, exp = 0.937664 ⇒ **−6.23%/week**.
Nord-Kivu 4-week fit (227, 255, 271, 256): ln = 5.424950, 5.541263, 5.602119, 5.545177; ȳ = 5.528377;
Σ(x−x̄)(y−ȳ) = (−1.5)(−0.103427) + (−0.5)(0.012886) + (0.5)(0.073742) + (1.5)(0.016800) = **+0.210769**;
/5 ⇒ **+0.0421537/wk**, exp = 1.043055 ⇒ **+4.31%/week** — but that fit is dominated by the week-47 value
of 227. The **three-week fit (255, 271, 256)** gives Σx·dev = 0.021590 − 0.017676 = 0.003914, /2 =
**+0.001957/wk = +0.20%**, i.e. **flat**, and the two most recent weeks are 271 → 256 (**−5.5%**).
**North Kivu has turned over.** It now carries **256/429 = 59.7%** of national weekly cases (57.2% in
week 49).

### 3.2 Artifact separation — the case fall is real and, for the first time, in the right channel

* **Testing volume roughly flat.** Reconstructed samples **3 189 → ≈3 104 (−2.7%)** with positivity
  **12.29% → ≈11.92%**. A fall driven by *less* testing would show flat or rising positivity on a
  shrinking base; positivity fell on a near-flat base.
* **North Kivu's new-sample positivity fell monotonically through the week** — **23.7% → 15% → 11% → 15%
  → 9.5% → 6.7%** over 7–12 December. This is the cleanest leading indicator in the whole file: it is
  per-test, it is in the province carrying 59.7% of national cases, and it is a five-fold decline in five
  days on sample volumes of 93–194 new samples a day.
* **Composition improved sharply — the reversal of last round's decisive negative.** Community post-mortem
  confirmations fell **158 → 121 (−23.4%)**, the post-mortem share of confirmations fell **40.3% →
  32.7%**, and **living-case confirmations rose 39.0 → 41.5 per day (+6.4%)**. The entire fall in reported
  cases sits in the post-mortem channel. A system finding *more* of its cases alive, with fewer corpses
  testing positive, is a system in front of its epidemic, not behind it.
* **The community share of confirmed deaths fell 63.2% → 56.5%** (158/250 → 121/214).
* **Ituri's burial swabbing improved dramatically**: **35 of 42 (83%) on 7 Dec, 59 of 70 (84%) on 8 Dec,
  79 of 91 (87%) on 9 Dec, 61 of 79 (77%) on 11 Dec**, against last week's 14 of 60 and 11 of 47 with 19
  failures. Ituri's deaths nonetheless fell (to **4 on 12 December**), so Ituri's death decline is *not* a
  swabbing artefact — it is the strongest single argument that the province's epidemic is genuinely
  receding.
* **The sampling surplus is still at the floor** — reconstructed samples ÷ validated suspects ≈ **1.025**
  against 1.036, 1.165, 1.253, 1.270. No recovery. Primarily a *delay* channel (§7).
* **A new investigation gap opened** — of the validated alerts, only **444 of 566 (78.4%) were
  investigated on 9 December**, 84.3% on 10 December, 86.1% on 11 December, 83.7% on 12 December. Last
  round all validated suspects were investigated. Transfers nonetheless improved slightly to **53.7%**.
* **Contact follow-up stabilised** — week-50 Mon–Sat mean **81.9%** (81.2/81.6/83.8/80.0/82.8/82.0)
  against 81.47%, and critically the **denominator recovered from the week-49 collapse**: 28 319 (5 Dec)
  → **31 581 / 30 215 / 30 309 / 30 877 / 31 420**. Last round's improvement-by-shrinkage artefact is gone.

Eight measured or dated **negatives** carried in the median or the upper tail:
(i) **North Kivu's beds are saturating** — patient load **613 (5 Dec) → 652 → 679 → 685 (10 Dec)**,
overall occupancy **63% → 76% → 80%**, and **suspect beds at 98% (268 of 273)**. A province whose
isolation capacity is full is not a province that has stopped transmitting;
(ii) **North Kivu's burial swabbing deteriorated and a backlog accumulated** — **two bodies swabbed with
eight failures on 8 December**; 57–62 burials against 75–80 alerts in the back half of the week; **76, 78,
89, 89 and 99 death alerts postponed on successive days**; two bodies at Musienene neither swabbed nor
secured (8 Dec) and three securing failures at Musienene and Kalunguta (12 Dec);
(iii) **Tshopo's death channel is effectively non-functional** — one swab from 17 burial alerts with no
complete burial (11 Dec), three from 12 with none (12 Dec), two of 13 post-mortem swabs and 10 of 28
suspects sampled (9 Dec), isolation refusals eight then 18;
(iv) **Haut-Uélé's measurement apparatus is still broken** — three of 13 laboratories reporting on 8 and
10 December, point-of-entry completeness **23.5%** on 9 December, contact follow-up **63.9%**, only 5% of
alerts community-sourced, one body taken away before burial (11 Dec);
(v) **health-worker strike movements are now a standing condition** — named on 8, 9, 10, 11 and 12
December, including the Masereka transit-centre strike, unpaid psychosocial-pillar bonuses, the
sequestration of the pay commission at Ganga (12 Dec), and explicitly "the impact of the health
professionals' strike movements on the functioning of the health areas and of the health facilities";
(vi) **the Ituri/Tshopo data harmonisation is under way with a validation meeting pending** (11–12 Dec),
with **493 Ituri deaths still unattributed** and the **+314** still outside the series;
(vii) **community resistance is dated and broad** — refusals of control, transfer and of the securing and
sampling of bodies (10 Dec), refusals of isolation and of post-mortem sampling aggravated by insecurity
(11 Dec), a body at PK15 Banalia that could not be intercepted because taxi drivers refused (12 Dec);
(viii) **IPC is weak and workers are being infected** — North Kivu's IPC/WASH scorecard at **32.5–44.5%**
with none of 21 establishments above 80%, and **three front-line infections** (Beni and Butembo on 10 Dec,
Katwa on 12 Dec).

Six dated **positives** taken into the median as damping:
(a) **North Kivu's new-sample positivity collapsed from 23.7% to 6.7% across the week**;
(b) **the post-mortem share of confirmations fell back to 32.7% with living confirmations up 6.4%**;
(c) **Ituri's burial swabbing rose to 77–87%** while its case and death counts still fell;
(d) **geographic extent frozen** at 69/178 zones and 249/3 104 areas for a third week;
(e) **the vaccination channel reopened at scale** — North Kivu **7 499 → 9 336** in six days out of
**10 500 doses received**, contacts recorded **1 057 → 1 277** with high-risk contacts **438 → 684**;
Haut-Uélé **6 099 → 8 162** out of **10 100 doses received** (94.0% coverage of pre-registered). This is
the first dated, measured, population-level intervention effect available to the window this autumn;
(f) **point-of-entry coverage at record levels** — Ituri completeness **93.5% → 95.1% → 98.4%** on
**166 781 travellers at 96% screened (11 Dec)**; Tshopo **100%** (10 Dec); North Kivu 91.3%.

**Intervention assessment (as the specification requires).** The evidence supports a *modest* downward
pharmaceutical effect inside the window, concentrated at `+2`–`+4`: ring and front-line vaccination
resumed on 8 December after a two-province stock-out, and in five reporting days North Kivu vaccinated
1 837 people (of whom contacts recorded rose by 220 and high-risk contacts by 246) and Haut-Uélé 2 063.
Most doses go to front-line providers rather than contacts, so the direct transmission-blocking share is
limited, and the effect cannot act before roughly 1–2 weeks; it is therefore carried as part of the
North Kivu **−1%/week** and Haut-Uélé **mild decay** multipliers below, not as a separate term. The
non-pharmaceutical side is two-sided: ring opening (57.7–86%), decontamination and point-of-entry coverage
are solid, while burial throughput in North Kivu and Tshopo, contact follow-up in Haut-Uélé and the
strike movements are degrading. No intervention is assumed to produce a step change.

### 3.3 Growth, doubling time, Rt proxy

With **W(0) = 429** cases (ln 429 = 6.061451; ln 474 = 6.161207; ln 480 = 6.173786; ln 454 = 6.118097;
ln 442 = 6.091310; ln 458 = 6.126870; ln 472 = 6.156979; ln 508 = 6.230481; ln 486 = 6.186209;
ln 463 = 6.137727):
* 1-week: 429/474 = 0.905063 → ln = −0.099747 → r = **−0.01424957/day**.
* 2-week: ln(429/480) = −0.112335, /2 = −0.0561675/wk → r = **−0.00802393/day**.
* 3-week: ln(429/454) = −0.056646, /3 = −0.018882/wk.
* 4-week: ln(429/442) = −0.029859, /4 = −0.00746475/wk.
* 5-week: ln(429/458) = −0.065419, /5 = −0.0130838/wk.
* Log-linear fits (slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²): **3 wk (48–50)** −0.112335/2 = **−0.0561675
  (−5.46%/wk)**; **4 wk (47–50)** −0.091259/5 = **−0.0182518 (−1.81%)**; **5 wk (46–50)** −0.016608/10 =
  **−0.0016608 (−0.17%)**; **6 wk (45–50)** −0.030857/17.5 = **−0.00176326 (−0.18%)**; **8 wk (43–50)**
  −0.497266/42 = **−0.01184 (−1.18%)**. **Every window is now negative**, ranging −0.17% to −5.46% per
  week with a centre of about **−1.8%**. Last round the windows straddled zero (−1.3% to +0.9%); the sign
  ambiguity has resolved **downward**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  1-wk r = −0.01424957 → exp(2.77778 × ln 0.92305232) = exp(−0.222370) = **0.801**;
  3-wk fit r = −0.00802393 → exp(2.77778 × ln 0.95667078) = exp(−0.123022) = **0.884**;
  4-wk fit r = −0.00260740 → exp(−0.039389) = **0.961**;
  5-wk fit r = −0.00023726 → exp(−0.003561) = **0.996**;
  6-wk fit r = −0.00025189 → exp(−0.003781) = **0.996**;
  8-wk fit r = −0.00169143 → exp(−0.025488) = **0.975**.
  **Rt proxy on the fitted windows 0.884–0.996, centred ≈ 0.96** (last round 0.974–1.019, centre 0.995 —
  the whole envelope has shifted down by about 0.035 and widened at the bottom), with a single-week point
  of **0.801**. No meaningful doubling time exists at a negative rate.
* **Deaths** (ln 243 = 5.4930614; ln 302 = 5.7104265; ln 250 = 5.521461; ln 239 = 5.476464; ln 228 =
  5.429346): 1-week 243/302 = **0.8046 (−21.7%)**; 2-week (243/250)^(1/2) → **−1.41%/wk**; 3-week
  (243/239)^(1/3) → **+0.55%/wk**; 5-week (243/228)^(1/5) → **+1.28%/wk**. Fits: **3 wk** −0.0283996/2 =
  **−0.0141998 (−1.41%)**; **4 wk** 0.11937886/5 = **+0.02387577 (+2.42%)**; **5 wk** 0.2671573/10 =
  **+0.02671573 (+2.71%)**; **6 wk** 0.532729/17.5 = **+0.0304417 (+3.09%)**; **7 wk** 0.6569502/28 =
  **+0.02346251 (+2.37%)**. Rt proxies **0.601 (1 wk), 0.970 (3 wk), 1.052 (4 wk), 1.058 (5 wk), 1.051
  (7 wk)** — envelope on fits **0.970–1.058, centred ≈ 1.02**. **Every window of four weeks or more is
  still positive; only the three-week window has turned.** The week-49 spike to 302 dominates the longer
  fits, which is why the median path (§3.6) sits below all of them.
* Measured weekly log-sd over the last eight week-on-week ratios: **cases 0.0554** (mean −0.015595,
  Σ(dev²) = 0.021516, /7, √) and **deaths 0.1621** (mean +0.011862, Σ(dev²) = 0.183962, /7, √). Death
  volatility is now **2.93×** case volatility, up from 2.33 — the 302/243 pair widened it sharply.

### 3.4 Scoring the previous round (`forecasts/all/*/2026-12-08.csv`)

The prior `+1` leg ran 2026-12-05 → 2026-12-13 (8 days) with case median **508** (cumulative 13 266;
50% 13 234–13 301; 90% 13 149–13 429) and death median **292** (cumulative 6 624; 50% 6 599–6 653;
90% 6 544–6 773). Seven of its eight days are now observed: realised **452 cases and 266 deaths** by
12 December (13 210 / 6 598), and with this round's Sunday-13 nowcasts (59 / 29) an 8-day leg of about
**511 cases and 295 deaths**, i.e. cumulative **13 269 / 6 627**.

* **Cases: about 3 above the prior median, at roughly the 51st percentile.** 13 269 sits just above the
  prior's median of 13 266 and well inside lo10/hi10 (13 260 / 13 272). **A near-exact hit**, and a large
  improvement on the previous round's p0.15.
* **Deaths: about 3 above the prior median, at roughly the 52nd percentile.** 6 627 against a prior median
  of 6 624, inside hi10 (6 629). **Also a near-exact hit**, against p0.73 the round before.
* **But the components were wrong in offsetting ways, and that is the real lesson.** The prior re-based
  **Haut-Uélé from 16 up to 24/week** and the province printed **12** (−12); it re-based **Tshopo from 1
  to 4** and the province printed **1** (−3); it extrapolated **North Kivu at +1%/week off a week-49
  estimate of 253** when week 49 actually realised **271** and week 50 **256** (+3 on the level but from a
  wrong base); and it extrapolated **Ituri at −5% off a week-49 estimate of 177** when week 49 realised
  **187** (+8). The total was right because the re-basing overshoot and the week-49 nowcast undershoot
  cancelled. **Lessons applied:** (i) the Sunday nowcast ratio moves from a three-Sunday mean of 0.8466 to
  a four-Sunday mean of **0.9487** (cases) and **0.8134** (deaths), because the one Sunday I had not seen
  was 1.255; (ii) the Haut-Uélé re-basing is cut from "four-week-mean-ish" to **15** (print 12, four-week
  mean 21) and Tshopo from 4 to **2** (print 1, four-week mean 3.25) — the overshoot was the single
  largest component error; (iii) North Kivu is extrapolated at **−1%/week**, not +1%, on its own
  three-week flat fit plus the positivity collapse.
* **Turning points, cases.** The prior's `+1` horizon was 2026-12-13 (week 50), realising ≈ **429**.
  Against the prior's thresholds (432.70 / 447.00 / 461.75 on W(0) = 447), 429 < 432.70 ⇒
  **`peak_decline`**, to which the prior gave **0.32** — its modal regime. **The prior's case regime call
  was right**, for the first time in three rounds. (Its `reacceleration` mass of 0.42 did not occur.)
* **Turning points, deaths.** Realised W(+1) ≈ **243**. Against the prior's thresholds
  (257.71 / 278.00 / 299.96 on W(0) = 278), 243 < 257.71 ⇒ **`peak_decline`**, to which the prior gave
  **0.43** — its modal mass. **The prior's death regime call was also right.** Both metrics' modal regimes
  were correct, which is why §4's method is retained unchanged in structure this round.
* **Underreporting.** No direct observation scores this deliverable, but the indicator on which I cut last
  round reversed: the post-mortem share of confirmations fell 40.3% → **32.7%**, living confirmations rose
  **+6.4%**, the contact denominator recovered from 28 319 to ~31 000, and transfers improved to 53.7%.
  The case rate is therefore restored one notch **0.570 → 0.578** and the death rate **0.715 → 0.718**.
* **Late reporting.** The prior slowed the case curve to 4.95 days on a rising post-mortem share; that
  share has now fallen back, so the curve is **sped up to 4.70 days** (`unreported_this_week` 0.702 →
  **0.689**). The death curve's facility share rose 36.8% → **43.5%**, which shortens it, but North Kivu's
  postponed-alert backlog (76–99/day) and Tshopo's non-functional burial channel drag the tail, so deaths
  improve only slightly, **0.192 → 0.184**, with the slow tail inflated.
* **Spillover.** **No neighbour recorded a confirmed case in the seven days to the cutoff**; Uganda remains
  `ended` at 2026-06-21 (174 case-free days at the anchor, 177 at the cutoff) and Kenya and Nigeria remain
  `silent`, so all nine neighbour series scored as non-events, consistent with prior `+1` probabilities of
  0.077 (Uganda) down to 0.001. This round the whole eastern arc is trimmed (§5).

### 3.5 Central path — component model

Legs: `+1` = **8 days** (Sunday 13 December + ISO week 51, 14–20 December); `+2` = week 52;
`+3` = 28 December – 3 January; `+4` = 4–10 January.

| Component | wk 49 | wk 50 | wk 51 | wk 52 | wk 53 | wk 54 |
|---|---|---|---|---|---|---|
| Ituri | 187 | **160** | 152 (×0.95) | 144 | 137 | 130 |
| Nord-Kivu | 271 | **256** | 253 (×0.99) | 251 | 248 | 246 |
| Haut-Uélé | 15 | **12** | 15 | 15 | 14 | 14 |
| Tshopo | 1 | **1** | 2 | 2 | 2 | 2 |
| Bas-Uélé + Ubangis | 0 | **0** | 1 | 1 | 1 | 1 |
| **Total** | **474** | **429** | **423** | **413** | **402** | **393** |

Multiplier justification.
**Ituri −5.0%/week, damped from a measured −6.23%.** 227 → 199 → 185 → 187 → **160**, the lowest weekly
print since at least week 41. The decline is real and, crucially, is **not** a detection loss: the
province's burial swabbing *improved* from 23–30% to **77–87%**, its point-of-entry completeness rose to
**98.4%**, its contact follow-up runs **91.7–93.0%**, and it still printed fewer cases and far fewer
deaths (4 on 12 December). Against extrapolating the full −6.2%: its **new-sample positivity is still high
and volatile** (11.5%, 15.6%, 26.1%, 24.1%, 12.9%, 12.7% over the week) — a province returning 24% on new
samples is not finished; its **contact figures were carried forward unchanged on 8–9 December**; **493 of
its deaths remain unattributed**; and the **harmonisation exercise with the data-management pillar is
explicitly under way**. Call **−5.0%/week**.
**Nord-Kivu −1.0%/week — the single biggest change from last round (+1% → −1%).** 169 → 227 → 255 → 271 →
**256**. Three dated facts drive the switch: (i) **new-sample positivity fell monotonically 23.7% → 15% →
11% → 15% → 9.5% → 6.7% across the week** — a five-fold per-test decline in the province carrying 59.7%
of national cases; (ii) its **three-week fit is +0.20%, i.e. flat**, and the two most recent weeks are
271 → 256 (−5.5%), so the stale four-week fit of +4.31% is an artefact of the week-47 trough; (iii) the
**vaccination channel reopened** — cumulative **7 499 → 9 336** in six days out of **10 500 doses
received**, with contacts recorded **1 057 → 1 277** and high-risk contacts **438 → 684**. Against a
steeper decline: the province's **patient load rose 613 → 685 and occupancy 63% → 80% with suspect beds at
98%**; **Mutwanga grew 192 → 217 cumulative cases and 72 → 92 deaths** and is still the hottest zone in
the country; **burial swabbing deteriorated** with 76–99 alerts postponed daily; **three front-line
infections**; **IPC scores 32.5–44.5%**; **a transit-centre strike at Masereka**. −1.0%/week is well above
the single-week −5.5% and modestly below the three-week flat fit — the honest middle.
**Haut-Uélé re-based to 15, not 12, and held near-flat.** The province printed **15 then 12** in two
consecutive weeks under the *same* standing constraint (three of 13 laboratories reporting on 8 and
10 December; point-of-entry completeness 23.5%; contact follow-up 63.9%). Its four-week mean is
(27+30+15+12)/4 = **21**. Last round I re-based a print of 16 up to 24 and the province printed 12 — the
re-basing overshot by a factor of two, so this round the re-base is deliberately **modest: 15**, above the
print and well below the mean. Watsa (12-12), Isiro (12-12), Wamba (12-11) and Pawa (12-07) are all
active and the province now counts **8 of 13 zones**; against that, its vaccination coverage reached
**94.0%** on 10 100 doses received, so a mild decay to 14 by weeks 53–54.
**Tshopo re-based to 2, not 1.** The province printed 1 in each of the last two weeks while sampling
**10 of 28 validated suspects and 2 of 13 bodies (9 December)**, taking **one swab from 17 burial alerts
(11 December)** and **three from 12 (12 December)** with no complete burial on either day, and recording
**eight then 18 refusals of isolation**. Four-week mean 3.25; last round's re-base to 4 overshot. A level
of **2** is the honest call.
**Bas-Uélé + Ubangis 1.** Bas-Uélé is **64 days silent** but had a **positive patient escape from Viadana
(8 December)**, a **non-functional triage at Buta**, **three burial alerts with no burial and no swab
(7 December)**, **36% site coverage with no strategic point of entry activated**, a **febrile traveller
intercepted at PK2 Poko (9 December)** and the **pay commission sequestered at Ganga (12 December)**;
Nord-Ubangi is 32 days case-free and `silent`; Sud-Ubangi 81 days case-free. A small, non-zero level.
**No separate backlog allowance at `+1`.** As last round, the Haut-Uélé/Tshopo re-basing (+3 and +1 per
week relative to the week-50 print, **+4/week in total, down from +11 last round**) *is* the suppression
allowance and is carried in every week, because the cause is a standing capacity constraint. Adding a
one-off `+1` term would double-count.

⇒ Adopted weekly medians **423 / 413 / 402 / 393**. Week-on-week **0.98601, 0.97636, 0.97337, 0.97761**;
mean (393/429)^(1/4): ln(0.916084) = −0.087653, /4 = **−0.02191325, i.e. −2.17%/week**. Implied r =
−0.02191325/7 = **−0.00313046/day** ⇒ Rt = exp(2.77778 × ln 0.98309552) = exp(−0.047359) = **0.954**.
**Median Rt ≈ 0.95 at every horizon** — inside the §3.3 fitted envelope (0.884–0.996), slightly below its
centre (0.96), well above the single-week reading (0.801) and marginally steeper than the four-week and
eight-week fits because the vaccination resumption and the North Kivu positivity collapse are forward
signals the backward fits cannot see.

**Legs.** `+1` = Sunday nowcast **59** + week 51 **423** = **482**; `+2` = **413**; `+3` = **402**;
`+4` = **393**. Cumulative cases: 13 210 + 482 = **13 692**; + 413 = **14 105**; + 402 = **14 507**;
+ 393 = **14 900**. Daily rates 60.3, 59.0, 57.4, 56.1 cases/day against the current 370/6 = 61.7/day.
Four-week total 1 690 over 29 days = 58.3/day, i.e. **−5.5%** on the current rate.

### 3.6 Deaths (lagged death:case ratio)

Contemporaneous weekly ratios (deaths ÷ same-week new cases): 0.541 (wk46), 0.526, 0.521, **0.637**
(wk49), **0.566** (wk50). **Lagged** ratios (deaths in week *t* ÷ cases in week *t−1*): **0.541 (wk47),
0.551 (wk48), 0.629 (wk49), 0.513 (wk50)**; four-term mean **0.5585**.

**Why 0.555, and why not 0.59.** Last round I switched to the lagged ratio and set it at **0.59** on the
monotone rise 0.522 → 0.541 → 0.551 → 0.579; week 50 realised **0.513**, so 0.59 would have over-predicted
had the components not offset. The week-49 value of 0.629 is best read as a **catch-up spike** — it
coincided with the largest Sunday print of the series (52 deaths on 6 December) and with Ituri's burial
swabbing recovering from 23% to 83% — and week 50's 0.513 as **depressed by North Kivu's swab backlog**
(76–99 alerts postponed every day; two bodies swabbed with eight failures on 8 December). The honest
forward value sits between them and just below the four-term mean. Supporting a value **above** week 50's
0.513: North Kivu carries **59.7%** of weekly cases at a provincial CFR of **57.3%** against Ituri's
47.6%, a pure mix effect; its postponed death alerts must eventually print (§7); Tshopo's death channel is
non-functional and will backfill; the **+314** and the pending **Ituri/Tshopo harmonisation** sit outside
the median. Supporting a value **below** the 0.629 spike: the community share of confirmed deaths fell
**63.2% → 56.5%**, Ituri's swabbing is now good and its deaths still fell, patients are being discharged
(11 recoveries celebrated on 12 December), and the cumulative-CFR drift is decelerating (+0.449 points in
six days to 12-05, **+0.315 points in seven days to 12-12**).

**Path adopted: a lagged ratio of 0.555 at every horizon.**
`wk51` = 0.555 × 429 = 238.1 ⇒ **238**; `wk52` = 0.555 × 423 = 234.8 ⇒ **235**; `wk53` = 0.555 × 413 =
229.2 ⇒ **229**; `wk54` = 0.555 × 402 = 223.1 ⇒ **223**. The implied *contemporaneous* ratios are
238/423 = 0.563, 235/413 = 0.569, 229/402 = 0.570, 223/393 = 0.567 — all within half a point of week 50's
realised 0.566, which is the internal consistency check.

**Legs.** `+1` = Sunday death nowcast **29** + week 51 **238** = **267**; `+2` = **235**; `+3` = **229**;
`+4` = **223**. Cumulative deaths **6 865, 7 100, 7 329, 7 552**; cumulative CFR 6 865/13 692 =
**50.138%** → 7 100/14 105 = **50.337%** → 7 329/14 507 = **50.521%** → 7 552/14 900 = **50.685%** — a rise
of **+0.738 points** on the anchor's 49.947%, i.e. **+0.18 points/week**, *slower* than the +0.315 points
realised over the last seven days, so the median already assumes continued deceleration. In weekly level
terms the death path is 238, 235, 229, 223 against W(0) = 243, i.e. (223/243)^(1/4) = exp(−0.085897/4) =
**0.97876, −2.12%/week** — **essentially identical to the case path's −2.17%**. For the first time this
autumn the two metrics are set on the same trajectory; last round they were near mirror images.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with explicit tail inflation at the 80% and 90% levels.

**σ calibration.** Measured weekly log-sd: cases **0.0554** (0.0543 last round — essentially unchanged),
deaths **0.1621** (0.1267 last round — **+28%**). Adopted σ (down/up):
* **cases 0.095/0.100 (`+1`), 0.145/0.155 (`+2`), 0.185/0.200 (`+3`), 0.220/0.240 (`+4`)** — **unchanged
  from last round**, because the measured volatility barely moved and last round's `+1` interval realised
  at p ≈ 0.51, i.e. dead centre, which is the best available evidence that the width is right;
* **deaths 0.150/0.162, 0.210/0.228, 0.258/0.282, 0.298/0.330** — **widened from 0.130/0.140 …
  0.268/0.298**, tracking the +28% rise in measured death volatility. The ladder is essentially a √k
  accumulation of the `+1` value (0.150 × √2 = 0.212 ≈ 0.210; × √3 = 0.260 ≈ 0.258; × √4 = 0.300 ≈ 0.298)
  with a small upward asymmetry.

Tail inflation beyond the lognormal: cases **×0.96/×1.04** at the 80% level and **×0.90/×1.12** at the
90%; deaths **×0.96/×1.07** and **×0.90/×1.22** — the death asymmetry carrying the withheld **+314**, the
**493 unattributed Ituri deaths** and the **pending Ituri/Tshopo harmonisation validation**, any of which
can land as a single-day batch inside the window.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% case leg 371–636 around 482, ×0.77 to ×1.32). It is an **8-day leg
  containing an unobserved Sunday** whose ratio has ranged 0.667 to 1.255 over four observations, and
  **+4 of its 482 is a judgemental re-basing** of two provinces whose measurement apparatus is broken.
  σ = 0.095 is **1.71× the measured one-week sd of 0.0554**; that inflation is deliberate.
* σ grows to 0.145 at `+2`, 0.185 at `+3` and 0.220 at `+4` — above the √k accumulation of a random walk
  in logs (0.095 × √2 = 0.134, × √3 = 0.165, × √4 = 0.190), inflated for trend uncertainty and then damped
  for mean reversion. The widths are unchanged from last round at every case horizon even though the
  *direction* is now much better identified (every window negative, against a sign flip last round),
  because the *magnitude* is not: the three-week fit says −5.5%/week and the five- and six-week fits say
  −0.2%, a 5-point spread.
* Six identified mechanisms drive the tails rather than generic noise:
  (i) **the Haut-Uélé/Tshopo re-basing being wrong in either direction** — if their prints of 12 and 1
  were real, the four-week total is about 16 lower (lower tail); if their suppressed weeks print back as a
  batch once the laboratories and burial teams recover, `+1`–`+2` could be 20–40 higher (upper tail);
  (ii) **North Kivu's bed saturation resolving upward rather than downward** — suspect beds at 98% with
  the patient load up 613 → 685 is consistent with an unmeasured pool; if the province returns to its
  stale +4.3%/week it reaches 304 by week 54 and the national total 455, above hi50 (462) at `+4`
  (upper tail, weighted to `+3`/`+4`);
  (iii) **the vaccination resumption biting harder than assumed** — 1 837 vaccinated in North Kivu and
  2 063 in Haut-Uélé in six days, with high-risk contacts up 438 → 684, could compound beyond −1%/week
  (lower tail at `+3`/`+4`);
  (iv) **the withheld +314, the 493 unattributed deaths and the pending harmonisation validation**, any of
  which can re-enter the national cumulative on a single day (death upper tail only — the reason hi80/hi90
  are inflated ×1.07 and ×1.22 for deaths against ×1.04 and ×1.12 for cases);
  (v) **strike movements and security interference** — now named on five consecutive days and explicitly
  affecting the functioning of health areas and facilities; a strike suppresses a week and then prints in
  a batch (both tails);
  (vi) **the unobserved Sunday** — a four-observation ratio sample spanning 0.667–1.255 puts roughly ±20
  cases and ±10 deaths of pure nowcast uncertainty into the `+1` leg alone.

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (8 d) | 371 | 452 | **482** | 516 | 636 |
| cases +2 | 293 | 375 | **413** | 459 | 597 |
| cases +3 | 267 | 355 | **402** | 460 | 626 |
| cases +4 | 246 | 339 | **393** | 462 | 653 |
| deaths +1 (8 d) | 188 | 241 | **267** | 298 | 425 |
| deaths +2 | 150 | 204 | **235** | 274 | 417 |
| deaths +3 | 135 | 192 | **229** | 277 | 444 |
| deaths +4 | 123 | 182 | **223** | 279 | 468 |

Worked cumulative example at `+4` (cases): lo90 = 13 210 + (371+293+267+246) = 13 210 + 1 177 = **14 387**;
median = 13 210 + (482+413+402+393) = 13 210 + 1 690 = **14 900**; hi90 = 13 210 + (636+597+626+653) =
13 210 + 2 512 = **15 722**.

**Scenario anchoring of the 90% legs.** **Sustaining the week-50 one-week fall of −9.5%/week** from 429
gives 388 / 351 / 318 / 288 and a `+4` weekly leg of **288**, between lo80 (285) and lo70 (313) — about
the **11th percentile**, the right weight for a scenario resting on a single week. **Holding flat at 429**
gives a `+4` leg of 429, between hi30 (431) and hi20 (418) — about the **64th percentile**. **Sustaining
the three-week fit of −5.46%/week** gives 406 / 383 / 362 / 342 and a `+4` leg of **342**, between lo40
(350) and lo50 (339) — about the **27th percentile**. **North Kivu resuming its stale +4.31% with Ituri at
−5%** gives a week-54 national total near 455, between hi40 (446) and hi50 (462) — about the **73rd
percentile**. Implied sustained weekly ratios off the `+4` leg: (246/429)^(1/4) = **0.869 (−13.1%/week)**
at lo90 and (653/429)^(1/4) = **1.112 (+11.2%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 7 194/14 387 = **50.00%**,
lo50 7 417/14 731 = **50.35%**, median **50.69%**, hi50 7 726/15 107 = **51.14%**, hi90 8 352/15 722 =
**53.12%** — all above the observed 49.947%, as a forward ratio above the cumulative stock ratio requires,
and all far below the known-outcome CFR of **63.94%**.

## 4. Turning points (`forecasts/all/turning_points/2026-12-15.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 463 → 486 → 508 → 472 → 458 → 442
→ 454 → 480 → 474 → **429**; week-on-week ratios **1.050, 1.045, 0.929, 0.970, 0.965, 1.027, 1.057, 0.988,
0.905**; Rt proxies **0.801** (1 wk), **0.884** (3-wk fit), **0.961** (4 wk), **0.996** (5 wk), **0.996**
(6 wk), **0.975** (8 wk); log-linear fits **−5.46% (3 wk), −1.81% (4 wk), −0.17% (5 wk), −0.18% (6 wk),
−1.18% (8 wk)**. The per-test test (§3.2) puts reconstructed national positivity at **≈11.92% against
12.29%** on a 2.7% smaller sample base, and North Kivu's **new-sample positivity fell 23.7% → 6.7% within
the week**; the post-mortem share of confirmations fell **40.3% → 32.7%** with living-case confirmations
**up 6.4%**. **The current case regime is a decline of roughly −1.8%/week, and for the first time every
fitted window agrees on the sign.** *Deaths:* weekly confirmed deaths 233 → 221 → 285 → 239 → 228 → 239 →
239 → 250 → 302 → **243**; ratios **0.948, 1.290, 0.839, 0.954, 1.000, 1.046, 1.208, 0.805**; measured
weekly log-sd **0.1621** against cases' **0.0554** (ratio 2.93); fits **−1.41% (3 wk), +2.42% (4 wk),
+2.71% (5 wk), +3.09% (6 wk), +2.37% (7 wk)**; Rt proxies **0.601 / 0.970 / 1.052 / 1.058 / 1.051**.
**The current death regime is still mild growth of about +2.4%/week on every window of four weeks or
more; only the three-week window, dominated by the unwinding of the week-49 spike of 302, has turned.**

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **429**
cases, **243** deaths), not by the extreme touched; up-then-down paths that end net-flat are `plateau`.
Bands are separated by **sustained weekly ratios ρ = (W(+k)/W(0))^(1/k)**, fixed in ρ across horizons. The
boundary between "still moving in the current direction" and "no longer moving in it" is placed at
**ρ = 1.000** for both metrics, and the outer boundary at **exp(±0.60 σ_w)** using the metric's own
measured weekly log-sd — the same rule as last round, whose modal calls were correct for both metrics.

*Cases* (σ_w = 0.0554 ⇒ exp(±0.60 × 0.0554) = exp(±0.03324) = **0.96731 / 1.03380**; no fitted window is
positive, so the symmetric bound binds on both sides). The current regime is a **decline**, so:
* `continued_trend`: **ρ ∈ [0.96731, 1.000)** — the decline persists at 0 to −3.3%/week. Brackets the
  4-week fit (0.9819), the 5-week (0.9983), the 6-week (0.9982), the 8-week (0.9882) and the median path
  (0.97833).
* `peak_decline`: **ρ < 0.96731** — the decline becomes a sustained fall steeper than −3.3%/week (this is
  where the 3-week fit, 0.9454, sits).
* `plateau`: **ρ ∈ [1.000, 1.03380)** — the decline is arrested, endpoint net flat to marginally up.
* `reacceleration`: **ρ ≥ 1.03380** — renewed growth above +3.4%/week.
* Level thresholds (429 × 0.96731^k, 429, 429 × 1.03380^k): `+1` **414.98 / 429.00 / 443.50`;
  `+2` **401.41 / 429.00 / 458.49**; `+3` **388.29 / 429.00 / 473.98**; `+4` **375.60 / 429.00 / 489.98**.

*Deaths* (σ_w = 0.1621 ⇒ exp(±0.60 × 0.1621) = exp(±0.09726) = **0.90732 / 1.10215**; the fastest
short-window growth fit is +3.09% ⇒ 1.0309 < 1.10215, so the symmetric bound binds). The current regime is
**growth**, so the mapping is the mirror image:
* `peak_decline`: **ρ < 0.90732**; `plateau`: **ρ ∈ [0.90732, 1.000)**; `continued_trend`:
  **ρ ∈ [1.000, 1.10215)**; `reacceleration`: **ρ ≥ 1.10215**.
* Level thresholds (243 × 0.90732^k, 243, 243 × 1.10215^k): `+1` **220.48 / 243.00 / 267.82**;
  `+2` **200.04 / 243.00 / 295.18**; `+3` **181.50 / 243.00 / 325.33**; `+4` **164.69 / 243.00 / 358.56**.
The death bands are 2.93× wider than the case bands in log terms, exactly as the measured volatilities
require, and 29% wider than last round's.

**Derivation from the Numbers distribution (not from the median).** At `+2`, `+3` and `+4` each leg's 19
quantiles **is already a weekly rate**, so the mass below each level threshold is read off by linear
interpolation on the quantile ladder and **every path is classified**. At `+1` the leg is **8 days**, so
each quantile is converted to a weekly rate by the proportional factor **f₁ = 423/482 = 0.877593** for
cases and **f₁ = 238/267 = 0.891386** for deaths (the median leg's week-51 share). This is the one
approximation in the step — it assumes the Sunday share of the 8-day leg is the same on every path — and
it is declared as such.

*Cases `+1`* (weekly-equivalent ladder 325.59, 359.81, 383.51, 390.53, 396.67, 402.82, 408.08, 413.35,
417.73, 423.00, 428.27, 433.53, 439.67, 445.82, 452.84, 459.86, 469.51, 500.23, 558.15 at p = 0.05…0.95):
P(W < 414.98) = 0.40 + 0.05 × (414.98 − 413.35)/(417.73 − 413.35) = 0.40 + 0.05 × 1.63/4.38 = **0.41861**;
P(W < 429.00) = 0.55 + 0.05 × 0.73/5.26 = **0.55694**;
P(W < 443.50) = 0.65 + 0.05 × 3.83/6.15 = **0.68114**.
⇒ peak_decline **0.41861**, continued_trend 0.55694 − 0.41861 = **0.13833**, plateau 0.68114 − 0.55694 =
**0.12420**, reacceleration 1 − 0.68114 = **0.31886**. Rounded to **0.42 / 0.14 / 0.12 / 0.32** (sum 1.00).
*Cases `+2`*: P(<401.41) = 0.40 + 0.05 × 3.41/8 = **0.42131**; P(<429) = 0.55 + 0.05 × 8/9 = **0.59444**;
P(<458.49) = 0.70 + 0.05 × 10.49/11 = **0.74768** ⇒ **0.42 / 0.17 / 0.15 / 0.26**.
*Cases `+3`*: P(<388.29) = 0.40 + 0.05 × 4.29/9 = **0.42383**; P(<429) = 0.60 + 0.05 × 6/11 = **0.62727**;
P(<473.98) = 0.75 + 0.05 × 13.98/16 = **0.79369** ⇒ **0.42 / 0.20 / 0.17 / 0.21**.
*Cases `+4`*: P(<375.60) = 0.40 + 0.05 × 3.60/10 = **0.41800**; P(<429) = 0.60 + 0.05 × 11/13 =
**0.64231**; P(<489.98) = 0.80 + 0.05 × 8.98/23 = **0.81952** ⇒ **0.42 / 0.22 / 0.18 / 0.18**.
*Deaths `+1`* (weekly-equivalent ladder 167.58 … 378.84): P(<220.48) = 0.30 + 0.05 × 0.31/4.46 =
**0.30348**; P(<243) = 0.55 + 0.05 × 0.54/5.35 = **0.55505**; P(<267.82) = 0.75 + 0.05 × 2.19/7.13 =
**0.76536** ⇒ peak_decline **0.30**, plateau **0.25**, continued_trend **0.21**, reacceleration **0.24**.
*Deaths `+2`*: P(<200.04) = 0.20 + 0.05 × 3.04/7 = **0.22171**; P(<243) = 0.55 + 0.05 × 1/7 = **0.55714**;
P(<295.18) = 0.80 + 0.05 × 10.18/13 = **0.83915** ⇒ **0.22 / 0.34 / 0.28 / 0.16** (plateau rounded up from
0.3354 to close the sum).
*Deaths `+3`*: P(<181.50) = 0.15 + 0.05 × 6.5/9 = **0.18611**; P(<243) = 0.55 + 0.05 × 6/9 = **0.58333**;
P(<325.33) = 0.85 + 0.05 × 18.33/45 = **0.87037** ⇒ **0.19 / 0.39 / 0.29 / 0.13** (plateau rounded down
from 0.3972).
*Deaths `+4`*: P(<164.69) = 0.15 + 0.05 × 0.69/10 = **0.15345**; P(<243) = 0.60 + 0.05 × 1/11 =
**0.60455**; P(<358.56) = 0.85 + 0.05 × 44.56/50 = **0.89456** ⇒ **0.15 / 0.45 / 0.29 / 0.11**.

**Reading the result.** For **cases**, `peak_decline` is pinned at **0.42 at every horizon** — the highest
it has been this autumn, and now the modal regime at all four horizons. That is the arithmetic of a
declining median path meeting a multiplicative band: the median weekly rate at `+1` (423) sits **below**
W(0) = 429, so more than 40% of the mass is already below the −3.3%/week boundary at every horizon, while
the band widens in level terms (±3.4%/week compounds to ±14.3% over four weeks) faster than σ grows, so
`continued_trend` climbs **0.14 → 0.22**, `plateau` **0.12 → 0.18** and `reacceleration` falls **0.32 →
0.18**. **For deaths the picture is close to the mirror image of the case picture but shifted:**
`plateau` rises **0.25 → 0.45** and is modal from `+2`, `peak_decline` falls **0.30 → 0.15**, and
`continued_trend` — continued growth of 0 to +10.2%/week — holds **0.21 → 0.29**. A four-week *sustained*
decline of −9.3%/week in deaths is hard when cases are only declining at −2.2%/week, whereas a *single*
week below 220.5 is easy given a measured death log-sd of 0.1621.
**Taken together: for cases the mass is 0.56–0.64 on "flat or down" (continued_trend + peak_decline) at
every horizon; for deaths it is 0.55–0.60 on "flat or down" (plateau + peak_decline).** Probabilities are
point-in-time and need not be monotone; for cases `peak_decline` is flat at 0.42 throughout, which is
exactly the arithmetic of a multiplicative threshold meeting a widening band around a declining median.

## 5. Spillover (`forecasts/all/spread/2026-12-15.csv`)

**Event windows.** Both events are defined as occurring **after the information cutoff (2026-12-15) and by
`horizon_date`**, so the exposure windows are **5 / 12 / 19 / 26 days = 0.714 / 1.714 / 2.714 / 3.714
weeks** — identical to last round. Each neighbour is given a constant hazard λ of a first reported
importation, with cumulative P(+k) = 1 − exp(−λ × weeks), which is automatically non-decreasing.

**Evidence base at the anchor.**
* **No neighbour has reported a confirmed case since Uganda's last on 2026-06-21** — **174 case-free days**
  at the anchor and **177 at the cutoff**, with Uganda's outbreak declared over on 28 July 2026 and
  821 of 831 listed contacts having completed 21-day follow-up. **No new country record appeared in the
  repository this round**; the country set is still the same eight (DRC, Uganda, France, Germany, Kenya,
  Nigeria, Switzerland, United Kingdom).
* **Exportation precedent in this outbreak**: Uganda (15 imported + 5 local, May–June), France (medevac,
  ended 24 June), Kenya (Nairobi; last confirmed case 19 October, `silent`), Nigeria (1 imported, Abuja,
  20 October, `silent`), Switzerland, United Kingdom and Germany (medevacs). **None is a land importation
  into a neighbour since June**, and the two African importations have both now been quiet for eight weeks.
* **DRC trajectory near each border (from §3.1/§3.5).** *Uganda-facing:* **Mutwanga remains the hottest
  zone in the country** on the Kasindi axis, growing **192 → 217 cumulative cases and 72 → 92 deaths** in
  a week and active to 12-12, and **Kyondo** advanced to 12-10; but **every Ituri border zone has gone
  quiet** — **Mahagi 1 December (11 days, unchanged from last round), Aru 27 November (15 days), Kambala
  27 November (15 days), Ariwara 24 November (18 days), Tchomia 29 October** — and the feeding provinces
  are both declining (Ituri measured −6.23%/week; North Kivu three-week fit flat and new-sample positivity
  down from 23.7% to 6.7%). Point-of-entry coverage on this border is at its best of the outbreak:
  **Ituri completeness 98.4% (61 of 62 points) on 11 December**, **166 781 travellers at 96% screened**.
  *South-Sudan-facing:* **Watsa active to 12-12 and growing (27 → 31 cumulative cases), Isiro to 12-12
  (131 cases), Wamba to 12-11, Pawa to 12-07**, and Haut-Uélé now counts **8 of 13 zones**; crucially
  **the DRC-side signal there remains measurably under-observed** — laboratory reporting covers **three of
  13 health zones (8 and 10 December)**, point-of-entry completeness **collapsed to 23.5% (four of 17) on
  9 December**, contact follow-up ran **63.9%**, **one body was taken away before burial (11 December)**,
  and only **5% of the day's alerts came from the community against 67% from active case finding
  (12 December)**. The province's printed 12 cases is therefore not the true hazard.
  *CAR-facing:* **Nord-Ubangi is 32 days without a confirmed case and `silent`**; Bas-Uélé is **64 days
  silent** — but inside the window it recorded a **positive patient escaping from Viadana (8 December)**,
  a **non-functional triage at the Buta general referral hospital** with bed occupancy displayed as
  **00%**, **three safe-burial alerts with no burial and no swab (7 December)**, **22 of 61 notification
  sites covered (36%) with no strategic point of entry activated (10 December)**, a **febrile traveller
  intercepted at PK2 Poko en route Amadi → Isiro (9 December)**, the **sequestration of the pay commission
  at Ganga (12 December)**, and dense settings named at the **Mboti and Mbororo refugee camps** and the
  **Bondo mining squares**. *Republic-of-the-Congo-facing:* **Sud-Ubangi `ended` and 81 days without a
  positive case**, still reporting (home visits, 3 802–15 768 travellers, 80% point-of-entry
  completeness), with weak provider motivation over bonuses. *Rwanda-facing:* South Kivu `ended` since
  29 May; **Kibirizi still has no second case after 22 November (20 days)**; North Kivu has stopped
  growing. *Burundi-facing:* **no December movement event is recorded** — the newest entry in the
  repository's Burundi corridor record is still 26 November — but **South Kivu is now absent from the
  provincial alert and contact-follow-up tables altogether and is explicitly described as unmonitored
  (8–9 December)**, and its point-of-entry completeness has historically been the country's lowest.
  *Tanzania-facing:* no affected province adjoins Tanzania and **no new interception is recorded** after
  the 24 November Makoro event. *Angola/Zambia:* no affected province within ~1 500 km.
* **Preparedness (WHO, 18 October, unchanged at the cutoff).** DRC and Kenya Priority 1A; **Uganda, CAR,
  South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B**; Angola, Ethiopia, Tanzania, Zambia
  Priority 2. Higher preparedness raises the probability that an importation is *detected and reported*
  while lowering the probability that it seeds local transmission; both effects are applied below.

**Adopted `+4` importation probabilities and the implied hazards** (λ from 1 − exp(−3.714λ) = P(+4)):
**Uganda 0.325** (λ = 0.105828), **South Sudan 0.212** (0.064147), **CAR 0.185** (0.055080), **Rwanda
0.070** (0.019540), **Republic of the Congo 0.057** (0.015801), **Burundi 0.048** (0.013245), **Tanzania
0.018** (0.004891), **Zambia 0.008** (0.002163), **Angola 0.005** (0.001350). Worked example (Uganda):
ln(0.675) = −0.393043, /3.714 = −0.1058275 ⇒ `+1` = 1 − exp(−0.714 × 0.1058275) = 1 − exp(−0.075560) =
**0.073**; `+2` = 1 − exp(−0.181388) = **0.166**; `+3` = 1 − exp(−0.287216) = **0.250**.
Changes from last round, with reasons: **Uganda 0.340 → 0.325** (−4%: all four Ituri border zones are now
11–18 days quiet, Ituri is declining at a measured −6.2%/week, North Kivu's new-sample positivity
collapsed within the week, Ituri's point-of-entry completeness reached 98.4%, and Uganda is 177 days
case-free — partly offset by Mutwanga growing to 217 cases and 92 deaths on the Kasindi axis);
**South Sudan 0.215 → 0.212** (−1.4%, the smallest trim in the set: Watsa is active *and growing* and
Isiro and Wamba are active to 12-11/12-12, while Haut-Uélé's laboratory, point-of-entry and
contact-tracing apparatus is all demonstrably broken, so the printed decline there is a measurement
artefact and the true hazard exceeds the reported one);
**CAR 0.190 → 0.185** (−3%: Nord-Ubangi is now 32 days case-free and `silent` and Bas-Uélé 64 days silent
with the national path declining, but six dated detection gaps inside the window keep the trim small);
**Rwanda 0.072 → 0.070** (−3%: Kibirizi still produced no second case and North Kivu turned over);
**RoC 0.060 → 0.057** (−5%: Sud-Ubangi 81 days case-free and reporting);
**Burundi 0.048 → 0.048** (**held**: no December movement event would argue for a trim, but South Kivu is
now entirely unmonitored, which is a genuine small upward factor on the *undetected*-importation pathway;
the two cancel);
**Tanzania 0.020 → 0.018**, **Zambia 0.009 → 0.008** and **Angola 0.006 → 0.005** (token decay with a
declining national path and no new corridor evidence).
The net effect is a **uniform trim of the eastern arc** — the first round this autumn in which no
neighbour is raised — with the **relative** weight rotating marginally further towards the northern
(South Sudan) axis, driven entirely by where the measurement has failed rather than by where cases are.

**Local transmission.** Conditional on a reported importation, local transmission requires unprotected
pre-detection exposure *and* enough remaining time for a secondary case to be confirmed. Of the
importation events in this outbreak, two produced detected local transmission (Uganda 5 local cases of 20;
Kenya secondary cases among already-quarantined contacts), giving a base conditional probability ≈ 0.33 —
but only in the limit of unlimited time. A horizon-dependent fraction of the cumulative importation
probability is therefore applied: **f(+1) = 0.20, f(+2) = 0.26, f(+3) = 0.31, f(+4) = 0.35**, times a
country modifier for detection/response capacity: **CAR and South Sudan ×1.25**, **RoC ×1.15**,
**Burundi ×1.05**, **Uganda and Tanzania ×0.95**, **Angola and Zambia ×0.90**, **Rwanda ×0.80**
(unchanged — no new in-repo evidence on any neighbour's response capacity). Example (Uganda `+4`):
0.325 × 0.35 × 0.95 = **0.108**. Uganda keeps a modifier just below 1 despite its very strong contact
tracing because it is the only neighbour with a demonstrated local chain in this outbreak.

**`ANY_NEIGHBOUR` — dependence assumption.** The nine neighbour events share common drivers (the size and
geographic breadth of DRC transmission, regional movement intensity, and the common WHO readiness
programme), so they are **positively dependent** and independence overstates P(≥1). I therefore use
**ANY = max_i p_i + 0.70 × (P_independent − max_i p_i)**, a 30% shrinkage toward the maximum, which
satisfies the required bounds by construction. Worked example (imported, `+4`): Π(1 − p_i) = 0.675 × 0.788
× 0.815 × 0.930 × 0.943 × 0.952 × 0.982 × 0.992 × 0.995 = **0.350805**, so P_indep = **0.649195**;
max = 0.325; ANY = 0.325 + 0.70 × 0.324195 = **0.552**. Bounds: 0.325 ≤ 0.552 ≤ Σp_i = 0.928 ✓. The same
calculation gives **0.150 / 0.318 / 0.450 / 0.552** (imported) and **0.034 / 0.098 / 0.173 / 0.248**
(local).

**Drivers I could not assess:** no in-repo data on any neighbour's testing volume, alert rate or
laboratory capacity (Uganda's series stops at 28 July); no bilateral movement volumes for any border
except the DRC-side point-of-control totals quoted above; no repository statement on whether any neighbour
currently has suspected cases under investigation; **no outcome for the Tanzanian traveller intercepted at
Makoro on 24 November**, which is why it stays weighted as corridor evidence rather than as a near-miss
importation; **no outcome for the febrile traveller intercepted at PK2 Poko on 9 December** heading
towards Isiro; **no swab result for the body that could not be intercepted at PK15 Banalia on 12 December
because taxi drivers refused to collaborate**; and no regional prioritisation newer than 18 October, so
the readiness inputs are eight weeks old at the cutoff.

## 6. Underreporting (`forecasts/all/underreporting/2026-12-15.csv`) — nowcast at 2026-12-12

Share of **true** cases (by onset) and deaths (by date of death) up to the anchor that is **never**
reported as confirmed. Reports still pending belong to §7.

1. **Observed-vs-plausible CFR.** Reported 6 598/13 210 = **49.947%**. Taking death ascertainment **0.718**
   and a true CFR of **40%**: true deaths = 6 598/0.718 = **9 189.4**; true cases = 9 189.4/0.40 =
   **22 973.5**; case reporting rate = 13 210/22 973.5 = **0.5750**. At a true CFR of 38%: 24 182.6 ⇒
   **0.5463**; at 42%: 21 879.5 ⇒ **0.6037**. Central **0.546–0.604, midpoint 0.575**.
2. **The post-mortem share of confirmations fell back 40.3% → 32.7% — the decisive positive, and the exact
   reversal of last round's decisive negative.** Community post-mortem confirmations fell from **26.3 to
   20.2 per day (−23.4%)** while **living-case confirmations rose from 39.0 to 41.5 (+6.4%)**. A system
   finding more of its cases alive is capturing more of the living, infectious pool.
3. **North Kivu's new-sample positivity fell monotonically 23.7% → 15% → 11% → 15% → 9.5% → 6.7%** in the
   province carrying 59.7% of national cases. On its own this is consistent with genuinely falling
   incidence rather than lost detection. Strong positive.
4. **Transfers of validated suspects improved** to **53.7% (1 624 of 3 027)** across the week, with 68% on
   8 December, against a single-day 52.7% last round. Positive, though still barely half.
5. **The contact denominator recovered and the rate held** — 28 319 (5 Dec) → **31 581 / 30 215 / 30 309 /
   30 877 / 31 420**, with a Mon–Sat mean rate of **81.9%** against 81.47%. Last round's
   improvement-by-shrinkage artefact is gone. Positive.
6. **Geographic extent frozen** at **69 of 178 health zones (38.8%)** and **249 of 3 104 health areas
   (8.0%)** for a third week, with Kibirizi and Ariwara still producing no second case. Positive.
7. **Point-of-entry detection at record coverage** — Ituri completeness **93.5% → 95.1% → 98.4%** on
   **166 781 travellers at 96% screened (11 December)**; Tshopo **100%** (10 December); North Kivu 91.3%.
   Positive.
8. **Ituri's burial swabbing improved sharply** — **35 of 42 (83%), 59 of 70 (84%), 79 of 91 (87%), 61 of
   79 (77%)** against last week's 14 of 60 and 11 of 47 with 19 failures. Strong positive for death
   ascertainment in the province holding 65% of cumulative cases.
9. **But North Kivu's burial swabbing deteriorated and a backlog accumulated** — **only two bodies swabbed
   with eight swab failures on 8 December**; 57–62 burials against 75–80 alerts in the back half of the
   week; **76, 78, 89, 89 and 99 death alerts postponed on successive days**; two bodies at Musienene
   neither swabbed nor secured; three securing failures on 12 December. Negative for death ascertainment
   in the province generating most current deaths.
10. **Tshopo's death channel is effectively non-functional** — **one swab from 17 burial alerts with no
    complete burial (11 December)**, **three from 12 with none (12 December)**, **two of 13 post-mortem
    swabs and 10 of 28 validated suspects sampled (9 December)**, and refusals of isolation **eight then
    18**. Negative.
11. **Haut-Uélé's measurement apparatus remains broken** — laboratory reporting **three of 13 health zones
    (8 and 10 December)**, point-of-entry completeness **23.5% (9 December)**, contact follow-up
    **63.9%**, **one body taken away before burial (11 December)**, and **only 5% of the day's alerts
    community-sourced against 67% from active case finding (12 December)**. Negative, standing.
12. **Alert effort fell** — 5 193.5 → **4 921.3/day (−5.2%)** with validated suspects 512.8 → 504.5
    (−1.6%) and verification slipping to **98.5% on 8 December**, the first non-100% day in weeks.
    Negative.
13. **A new investigation gap opened** — only **444 of 566 validated alerts (78.4%) investigated on
    9 December**, 84.3% / 86.1% / 83.7% on 10–12 December, where last round all validated suspects were
    investigated. Negative.
14. **The sampling surplus is still at the floor** — reconstructed samples ÷ validated suspects ≈ **1.025**
    against 1.036, 1.165, 1.253, 1.270. Mostly a delay channel (§7), but the margin for absorbing a surge
    has not returned. Negative.
15. **Health-worker strike movements are now a standing condition** — named on 8, 9, 10, 11 and 12
    December, including the **Masereka transit-centre strike**, unpaid psychosocial-pillar bonuses, the
    **sequestration of the pay commission at Ganga (12 December)**, and explicitly **"the impact of the
    health professionals' strike movements on the functioning of the health areas and of the health
    facilities" (12 December)**. An escalation from last round's single demonstration. Negative.
16. **South Kivu is unmonitored** — absent from the provincial alert and contact-follow-up tables entirely
    on 8 and 9 December, with no point-of-entry, bed-occupancy or community-engagement figures published,
    the source stating that "its epidemiological picture remains unmonitored". A whole province out of the
    denominator. Negative.
17. **Community resistance is dated and broad** — refusals of control, transfer and of the securing and
    sampling of bodies (10 December); refusals of isolation and of post-mortem sampling aggravated by
    insecurity (11 December); family refusals limiting Tshopo's swabbing; a body at **PK15 Banalia that
    could not be intercepted because taxi drivers refused to collaborate (12 December)**. Negative.
18. **North Kivu's cumulative case fatality is 57.1–57.3%** against a national 49.8–49.9% and an Ituri
    47.5–47.6%, with Beni at 65.5%, and the province now carries **59.7%** of national weekly cases.
    A province detecting a large share of its cases at death shows a high CFR; this is as much an
    ascertainment signal as a severity one. Negative for case ascertainment.
19. **North Kivu's suspect beds are at 98% occupancy (268 of 273)** with the patient load up 613 → 685.
    A province that cannot isolate new suspects cannot test them promptly either. Negative, new.
20. **IPC is weak and workers are being infected** — scorecard **32.5–44.5%**, none of 21 establishments
    above 80%, only four with a one-way triage circuit, and **three front-line infections** (Beni and
    Butembo 10 December, Katwa 12 December). Negative.
21. **The +314 Ituri death correction remains outside the series**, 43 bulletins old; **493 Ituri deaths
    remain unattributed to a health zone** (unchanged since 16 October); and **an Ituri/Tshopo
    harmonisation and reconciliation exercise is explicitly under way with a validation meeting pending
    (11–12 December)**. Direct evidence that the death channel leaks and that a correction is coming.
22. **Pharmaceutical interventions take no ascertainment credit.** Vaccination reached **9 336 persons in
    North Kivu (12 December, out of 10 500 doses received, 1 277 contacts of whom 684 high-risk)** and
    **8 162 in Haut-Uélé (94.0% of pre-registered, out of 10 100 doses received)**. This affects
    **transmission** (§3.5), not case or death **detection**, within the window.
23. **The only independent onset-based read is eight weeks old** — WHO (data as of 15 November) records
    that confirmed cases by week of symptom onset peaked in late July–mid-August, stayed above 400/week
    until mid-September and **have declined gradually since**. Consistent with the reported series having
    been flatter than the true onset curve, i.e. with ascertainment improving slowly over the autumn.

**Signals I could not assess:** no in-repo estimate of the paucisymptomatic fraction; no serosurvey; no
capture–recapture; no explicit onset-to-report delay distribution (bearing on §7); no denominator for
suspected cases never tested, since the suspected-case columns of the daily file are stale at 2026-08-04;
**no national daily sample total this round**, so the per-test comparison rests on a reconstruction from
provincial lines; and **no WHO weekly situation report after number 27 (15 November)**, so there is no
independent assessment of national ascertainment for any of the four most recent weeks.

⇒ **DRC cases `reporting_rate` 0.578** (50% 0.491–0.660; 90% 0.362–0.768) ⇒ `underreporting_rate`
**0.422** (0.340–0.509; 0.232–0.638) and `underreporting_factor` **1.73** (1.52–2.04; 1.30–2.76).
**Restored one notch from 0.570** on signals 2, 3, 4, 5, 6 and 7 — the post-mortem share of confirmations
back to 32.7% with living confirmations up 6.4%, North Kivu's new-sample positivity down from 23.7% to
6.7%, transfers at 53.7%, the contact denominator recovered, extent frozen for a third week and
point-of-entry completeness at 98.4%. Held down by signals 10–20, which are measured and unfavourable
(Tshopo's and Haut-Uélé's broken apparatus, alerts down 5.2%, a new 78–86% investigation gap, the
sampling surplus still at 1.025, strike movements now standing, South Kivu unmonitored, North Kivu's 57%
provincial CFR and 98% suspect-bed occupancy). The CFR triangulation independently centres on **0.575**
and the median is set marginally above it, because the composition reversal is a *leading* indicator that
the CFR triangulation cannot see. The ladder is a **logit-normal** with logit(0.578) = ln(1.369668) =
**0.314569** and **σ = 0.52** (unchanged — the *level* of ascertainment is no better identified than last
round, only its direction of travel); the 90% legs are widened by hand from the logit-normal's
0.368/0.763 to **0.362/0.768** to carry the unmeasurable signals (15, 16, 17).

**DRC deaths `reporting_rate` 0.718** (0.647–0.780; 0.527–0.856) ⇒ **0.282** (0.220–0.353; 0.144–0.473)
and factor **1.39** (1.28–1.55; 1.17–1.90). Ladder: logit(0.718) = ln(2.546099) = **0.934558**,
**σ = 0.49** (last round 0.47 — widened two notches because the metric's measured weekly log-sd rose
0.1267 → 0.1621 and because a harmonisation validation is now explicitly pending), 90% legs widened by
hand from 0.532/0.851 to **0.527/0.856**. Restored only a token notch from 0.715 — far less than cases —
because the death-side evidence is almost exactly balanced: **for**, Ituri's swabbing improvement from
23% to 77–87% in the province holding 65% of cumulative cases, and the community share of confirmed
deaths falling 63.2% → 56.5%; **against**, North Kivu's swab collapse on 8 December and its 76–99
postponed alerts a day in the province generating 59.7% of current cases, Tshopo's non-functional burial
channel, Haut-Uélé's lost body, Bas-Uélé's unserved burial alerts, and the **+314**, the **493
unattributed deaths** and the **pending harmonisation**.

Factor legs mirror correctly: 1/0.578 = **1.73** (median), 1/0.660 = **1.52** is the *lo50*,
1/0.491 = **2.04** the *hi50*, 1/0.768 = **1.30** the *lo90*, 1/0.362 = **2.76** the *hi90*; and for
deaths 1/0.718 = 1.39, 1/0.780 = 1.28, 1/0.647 = 1.55, 1/0.856 = 1.17, 1/0.527 = 1.90.

**Arithmetic closure.** Implied true CFR = (6 598/0.718)/(13 210/0.578) = 9 189.4/22 854.7 =
**40.208%** against the reported 49.947%; and 0.40208 × (0.718/0.578) = 0.40208 × 1.242215 =
**0.499471** ≈ the observed 0.49947 ✓ — the reported CFR is the true CFR times the death:case
ascertainment ratio. Last round the pair was 0.715/0.570 = 1.254386 with an implied true CFR of 39.566%;
this round the ascertainment ratio **narrows to 1.242215** (because case ascertainment was restored more
than death ascertainment) while the reported CFR rose 0.315 points, so the implied true CFR rises to
**40.21%** — within **0.65 points** of last round and inside the **39.5–40.3%** band that has now held for
seven consecutive rounds.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast); had it applied, 3 525 persons
tested for 20 confirmed cases with 821 of 831 contacts completing follow-up would imply a reporting rate
near 0.90. **Kenya, Nigeria, Switzerland, the UK and Germany likewise emit no row** — none is a
land-border neighbour and none is the forecast country.

## 7. Late reporting for the 2026-12-13 cohort (`forecasts/all/future_underreporting/2026-12-15.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **7–13 December 2026**, restricted to those that will *eventually* be reported as
confirmed. All three quantities are fractions **of that eventually-reported cohort**, which is what makes
the coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid. Basis unchanged
from previous rounds.

**Right-truncation as seen on 2026-12-15.** INSP dailies cover data dates through **12 December** (sitrep
N°212, published 13 December), and N°207–212 cover **six of the cohort's seven days without a gap**;
**13 December is entirely unobserved**. **This is the same structure as last round** (which also had one
unobserved cohort day), so the week-0 band *scale* is carried over unchanged rather than re-inflated.

**Delay evidence available (and what is missing).**
* *The composition effect reverses sign again, and it is the largest move:* **post-mortem confirmations
  fell from 40.3% to 32.7% of all confirmations** (158 of 392 → 121 of 370) while living-case
  confirmations rose 6.4%. For the post-mortem share the onset-to-confirmation delay is essentially the
  onset-to-death interval, which is longer than onset-to-care-seeking for the living, so a *smaller*
  post-mortem share **shortens** the case curve. Last round the share rose and lengthened it. **Faster.**
* *Transfers improved:* **53.7% of validated suspects (1 624 of 3 027) transferred to a transit or
  treatment centre**, with 68% on 8 December, against a single-day 52.7%. A suspect in a transit centre is
  sampled and confirmed sooner than one left in the community. **Marginally faster.**
* *The sampling surplus is still gone:* reconstructed samples ÷ validated suspects ≈ **1.025** against
  1.036, 1.165, 1.253, 1.270. Suspects validated but not sampled within the day are still accumulating.
  **Slower (held).**
* *A new investigation gap:* only **444 of 566 validated alerts (78.4%) were investigated on 9 December**,
  84.3% / 86.1% / 83.7% on 10–12 December, against full investigation last round. An uninvestigated
  validated alert is by construction confirmed later, if at all. **Slower, new.**
* *Two provincial collection/analysis failures persist:* **Haut-Uélé reporting three of 13 laboratories on
  8 and 10 December**; **Tshopo sampling 10 of 28 validated suspects and two of 13 bodies on 9 December**,
  with eight then 18 refusals of isolation. Both produce batchy arrivals in following weeks rather than
  permanent loss. **Slower and batchier (held).**
* *Analytical throughput roughly flat:* ≈**517 samples per reported day against 531.5 (−2.7%)**, with
  small pending tails (seven pending in North Kivu on 10 December, 34 of 293 unanalysed on 11 December,
  six on 12 December). **Neutral to marginally slower.**
* *A dragged, batchy backfill channel is now explicit on the death side:* **North Kivu postponed 99, 89,
  76, 89 and 78 death alerts on successive days** and **swabbed only two bodies with eight failures on
  8 December**; **Ituri carried 8, 14, 27 and 23 alerts over**; **Tshopo took one swab from 17 alerts
  (11 December) and three from 12 (12 December) with no complete burial on either day**; and the
  **Ituri/Tshopo data harmonisation with the data-management pillar is under way with a validation meeting
  pending**, alongside the still-withheld **+314**.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository; and no national daily sample total is published this round, so
  the surplus ratio is a reconstruction. The delay curves below are structural constructions anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and are flagged as the largest
  single judgement in this deliverable.

**Case delay curve adopted — sped up to a median of 4.70 days** (last round 4.95): two faster channels
(the post-mortem share back to 32.7%, transfers at 53.7%) against three slower ones (the surplus still at
1.025, the new 78–86% investigation gap, the two standing provincial failures). The composition move is
the larger and better measured.
F(0)=0.029, F(1)=0.088, F(2)=0.178, F(3)=0.298, F(4)=0.418, F(5)=0.535, F(6)=0.634, F(13)=0.940,
F(20)=0.980, F(27)=0.992, F(34)=0.9965. Median check: 0.5 is crossed at 4 + (0.5 − 0.418)/(0.535 − 0.418)
= 4 + 0.082/0.117 = **4.70 days** ✓. Averaging over the seven onset days (onset on day *j* has 6 − *j*
days available at the week's end):
share confirmed by **2026-12-13** = (0.634+0.535+0.418+0.298+0.178+0.088+0.029)/7 = 2.180/7 = **0.311**
⇒ `unreported_this_week` = **0.689**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.306/7 = 0.0437143/day) gives 0.6777, 0.7214, 0.7651, 0.8089, 0.8526, 0.8963, 0.9400, mean
5.6620/7 = **0.809**. By `+2` (14–20 days, step 0.0057143) the mean is F(17) = **0.963**; by `+3` (21–27,
step 0.0017143) it is F(24) = **0.987**; by `+4` (28–34, step 0.00064286) it is F(31) = **0.995**.
⇒ `still_unreported_fraction` **0.191 / 0.037 / 0.013 / 0.005** and `late_report_fraction`
**0.498 / 0.154 / 0.024 / 0.008**.
Identity on the median scenario: 0.498 + 0.154 + 0.024 + 0.008 + 0.005 = **0.689** ✓

**Death delay curve adopted — slightly improved, with a fatter slow tail.** Deaths are dated by date of
death and the cohort's six observed days split **43.5% facility / 56.5% community** (the 214 confirmed
deaths of 7–12 December: 93 in treatment centres, 121 community post-mortem), against 36.8%/63.2% last
round — a **6.7-point shift towards the faster channel**. A facility death is a death in an
already-confirmed patient and enters the same day's bulletin (facility F(0) ≈ 0.86, F(1) ≈ 0.95,
F(2) ≈ 0.975, F(3) ≈ 0.99, F(4) ≈ 0.995, F(5) ≈ 0.998, F(6) ≈ 1.00); a community death requires a
post-mortem swab and a result (community F(0) ≈ 0.25, F(1) ≈ 0.58, F(2) ≈ 0.80, F(3) ≈ 0.876,
F(4) ≈ 0.916, F(5) ≈ 0.941, F(6) ≈ 0.954 — the same two component curves as previous rounds, re-blended
at the new weights). Blending at 0.435/0.565: F(0)=0.51535, F(1)=0.74095, F(2)=0.876125, F(3)=0.925590,
F(4)=0.950365, F(5)=0.965795, F(6)=0.974010 ⇒ same-week share = 5.948185/7 = **0.850**, trimmed to
**0.816** for **North Kivu's swab collapse on 8 December (two bodies, eight failures) and its 76–99
postponed death alerts every day**, **Tshopo's one swab from 17 alerts and three from 12 with no complete
burial**, **Haut-Uélé's body taken away before burial (11 December)**, **Bas-Uélé's three unserved burial
alerts (7 December)**, the **withheld +314**, the **493 unattributed Ituri deaths** and the **pending
harmonisation validation** — partly offset by **Ituri's swabbing at 77–87%**
⇒ `unreported_this_week` = **0.184** (last round 0.192 — an improvement, driven by the facility share
rising 6.7 points, partly given back by North Kivu's backlog).
The residual decays with the same batchy shape as previous rounds, slowed slightly for that backlog
(residual ratios **0.310 / 0.160 / 0.088 / 0.046** of the week-0 residual against 0.300/0.152/0.082/0.042),
giving `still_unreported_fraction` **0.057 / 0.029 / 0.016 / 0.008** and `late_report_fraction`
**0.127 / 0.028 / 0.013 / 0.008**; cumulative reported shares **0.816, 0.943, 0.971, 0.984, 0.992**.
Identity: 0.127 + 0.028 + 0.013 + 0.008 + 0.008 = **0.184** ✓

**Why deaths are much less truncated than cases, and why they moved in opposite directions this round:**
the death cohort is indexed by an event that is itself the detection trigger for most of it and that
occurs inside a treatment centre for the rest, whereas the case cohort is indexed by an event (onset) that
precedes every step of the detection cascade. Cases improved **0.702 → 0.689** because the post-mortem
share fell back and transfers rose; deaths improved **0.192 → 0.184** because the facility share rose
6.7 points, but by less than the raw blend implies, because North Kivu's postponed-alert backlog and
Tshopo's non-functional burial channel are new drags on exactly the community component.

**Intervals.** Quantiles are built from 19 scenarios indexed by delay-curve speed (median **3.5 days** at
the fast end, **7.2 days** at the slow end) with a second, orthogonal driver for tail shape — fast
laboratory catch-up (evidenced by 100% verification on five of six days, record point-of-entry coverage,
and Ituri's recovered swabbing) against a dragged batch backlog (evidenced by the ≈1.025
samples-to-suspects ratio, Haut-Uélé's three of 13 laboratories, Tshopo's 10 of 28 sampled suspects, the
78.4% investigation floor, North Kivu's 76–99 postponed death alerts a day, and the pending Ituri/Tshopo
harmonisation validation). The resulting deviation ladder has the same **shape** as last round's
scenario-derived ladder — the scenario structure and the two drivers are unchanged, and the observational
truncation is identical (one unobserved cohort day in both rounds) — **re-centred on the new medians by a
multiplicative transfer** `new_q = median_new × (old_q / median_old)`, with an additional **×1.06 at the
80% level and ×1.10 at the 90% level applied to the two death "still unreported / unreported this week"
rows only**, to carry the new North Kivu backlog and the pending harmonisation. This
shape-transfer-with-rescaling is stated explicitly as the construction, and every required monotonicity
property is verified directly below rather than assumed. Because the map from scenario to *incremental*
`late_report_fraction` is non-monotone (a slower curve both delays and flattens the arrivals), the
identities hold exactly on each scenario but only approximately at the quantile level, as the
specification allows. Note that `late_report_+1` is **narrowly banded** (cases 0.412–0.605) because it is
hump-shaped in the scenario driver: a fast curve leaves less to arrive in `+1` because more already
arrived in week 0, and a slow curve leaves less because it has not yet arrived.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
0.388 ≥ 0.151 ≥ 0.062 ≥ 0.027; cases hi50 0.230 ≥ 0.057 ≥ 0.022 ≥ 0.008; cases median
0.191 ≥ 0.037 ≥ 0.013 ≥ 0.005; cases lo50 0.160 ≥ 0.029 ≥ 0.010 ≥ 0.003; cases lo90
0.094 ≥ 0.017 ≥ 0.006 ≥ 0.002; deaths hi90 0.182 ≥ 0.116 ≥ 0.072 ≥ 0.044; deaths hi50
0.077 ≥ 0.044 ≥ 0.026 ≥ 0.014; deaths median 0.057 ≥ 0.029 ≥ 0.016 ≥ 0.008; deaths lo50
0.047 ≥ 0.023 ≥ 0.013 ≥ 0.006; deaths lo90 0.023 ≥ 0.011 ≥ 0.006 ≥ 0.002) and never exceeds
`unreported_this_week` at the same level (the tightest case comparison is cases hi90 0.388 ≤ 0.798 and the
tightest overall is cases lo90 0.094 ≤ 0.576; for deaths hi90 0.182 ≤ 0.386). All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

**1. Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
as the Numbers file: at `+2`–`+4` each of the 19 leg quantiles **is** a weekly rate, and at `+1` each is
converted to a weekly rate by the single proportional factor f₁ (0.877593 for cases, 0.891386 for deaths)
before the mass below each level threshold is interpolated, so **every path is classified**, not the
median (§4 shows the full `+1…+4` arithmetic for both metrics). **Changed from last round:** W(0) moves
447 → **429** (cases) and 278 → **243** (deaths) — and note that last round's W(0) for week 49 was itself
a nowcast of 447 that realised at 474, so this round's W(0) rests on six observed days plus a nowcast
calibrated on four Sundays rather than three. The case ρ-bands stay decline-centred
(`continued_trend` = [0.96731, 1.000), `plateau` = [1.000, 1.03380)) and the death ρ-bands stay
growth-centred ([1.000, 1.10215)), because the case metric is the one declining on every window and the
death metric is still growing on every window of four weeks or more. Both metrics' half-widths come from
one explicit rule applied to each metric's own measured weekly log-sd (cases 0.0554, deaths 0.1621), and
the death band widened 29% because the measured death volatility did. The median case path's weekly ratios
(0.98601, 0.97636, 0.97337, 0.97761; Rt ≈ 0.95) sit **inside** `continued_trend` but close to its lower
edge, which is why `peak_decline` is modal at 0.42 everywhere; the median death path's sustained ρ
(0.979, 0.983, 0.981, 0.979) sits **inside** `plateau`, which is why `plateau` is modal for deaths from
`+2`. The prior round's modal regime was correct for **both** metrics (§3.4), so the construction is
retained unchanged in structure.

**2. Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
them only through *changes* in reporting over the window. **I assume ascertainment is stable from
13 December to 10 January**, at the §6 pair (cases **0.578**, deaths **0.718**). The assumption is
*stronger* than last round's and is stated as such: last round I flagged case ascertainment as more likely
drifting down than up, and the evidence that drove that flag has reversed — the post-mortem share of
confirmations is back to 32.7%, living confirmations rose 6.4%, transfers rose to 53.7% and the contact
denominator recovered. The residual risk is now two-sided rather than one-sided: Tshopo, Haut-Uélé and the
strike movements could still pull detection down, while the vaccination resumption and record
point-of-entry coverage could pull it up. Crucially, §6's **restoration** of case ascertainment and §3.5's
**willingness to carry a −2.17%/week decline** are the *same* observation seen twice: a falling reported
case count whose entire fall sits in the post-mortem channel, with living detection rising, means both
that reported incidence fell and that detection of the living improved — so the true curve is falling at
least as fast as the reported one. That is why this round, unlike last, the median is set *steeper* than
the four-week fit rather than shallower than the one-week fall.

The reported death-to-case relationship is kept consistent with the different ascertainment of the two
metrics. The implied true CFR is **40.208%** and the reported CFR is exactly
0.40208 × (0.718/0.578) = **49.95%**, matching the anchor. The forecast cumulative CFR at `+4` is
**50.69%**, which would require the ascertainment ratio to drift from 1.242215 to
0.50685/0.40208 = **1.2606**, i.e. **+1.5%** over four weeks (last round the equivalent drift was +2.4%).
I explicitly do **not** attribute that to an ascertainment change: it is the arithmetic of a forward
*lagged* death:case ratio of 0.555 sitting above the cumulative stock ratio of 0.499, which in turn is
driven by two measured facts — North Kivu's rise to **59.7%** of weekly cases at a provincial case
fatality of **57.3%** against Ituri's 47.6%, and North Kivu's postponed death-alert backlog, which must
eventually print. Death bands stay wider than case bands (σ 0.150 vs 0.095 at `+1`, 0.298 vs 0.220 at
`+4`, close to the measured 2.93× volatility ratio after damping) and **skewed upward** (hi80 ×1.07,
hi90 ×1.22 against ×1.04/×1.12 for cases), justified by three dated quantities: the withheld **+314**, the
**493 unattributed Ituri deaths**, and the **pending Ituri/Tshopo harmonisation validation**.

**3. Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
never arrive, §7 the delay among those that do. The implied share of the **cohort's true** cases reported
by `+k` is `reporting_rate × (1 − still_unreported_+k)`:

* cases 0.578 × (0.809, 0.963, 0.987, 0.995) = **0.468 / 0.557 / 0.571 / 0.575**, converging on the §6
  asymptote **0.578**;
* deaths 0.718 × (0.943, 0.971, 0.984, 0.992) = **0.677 / 0.697 / 0.707 / 0.712**, converging on
  **0.718**.

At the cohort week's end the cohort stands at 0.578 × 0.311 = **0.180** of true cases and
0.718 × 0.816 = **0.586** of true deaths already reported. All are plausible and nothing exceeds its
asymptote: the case figure at `+1` (0.468) is below the stock-wide rate of 0.578 because a one-week-old
cohort is still filling in, and the gap closes to 0.003 by `+4`. Both figures rose from last round
(0.456 → 0.468 at `+1` for cases; 0.674 → 0.677 for deaths), which is the joint consequence of restoring
both reporting rates *and* speeding both delay curves — the two deliverables moved in the same direction
because they are driven by the same evidence (the post-mortem share, the transfer rate and Ituri's
swabbing).

**4. Late reporting ↔ numbers.** Late reports arriving inside the horizon intervals are part of the
reported counts in §3.1. §7's `late_report_fraction` of **0.498** says that roughly half of the
7–13 December cohort's eventual confirmations print inside the `+1` leg as ordinary backfill, which is
already the dominant part of that leg's 482. **As last round, no separate one-off backlog term is added at
`+1`.** Instead the same evidence that keeps the §7 case curve slow in part — the samples-to-suspects
ratio at ≈**1.025**, **three of Haut-Uélé's 13 laboratories reporting on 8 and 10 December**, **Tshopo
sampling 10 of 28 validated suspects on 9 December**, and the **78.4% investigation floor** — is carried
in §3.5 as the **Haut-Uélé and Tshopo re-basings (12 → 15 and 1 → 2, +4/week)**, applied in *every* week
rather than only at `+1`, because the cause is a standing capacity constraint rather than a one-off stock.
The re-basing is **deliberately smaller than last round's +11/week**, because last round's re-base of
Haut-Uélé from 16 to 24 overshot by a factor of two against a realised 12 (§3.4). The two deliverables
therefore carry one assumption, not two.

The recent fall (474 → 429) is read in light of §7 in both directions. Because the §7 case curve was
**sped up**, *less* of week 50's fall than last round's is week-50 onsets that have not yet printed —
which is one reason the median `+1` weekly rate (423) is set only 1.4% below W(0) = 429 rather than on the
−9.5% one-week path. But §3.2 also bounds how much of the fall can be truncation: a truncation-driven dip
would show a rising ratio of samples to confirmations with validated suspects queueing and positivity
flat, and instead **North Kivu's new-sample positivity fell five-fold within the week** while sample
volume was near-flat, so most of the fall is real. The §7 death side runs the other way: **North Kivu
postponed 76–99 death alerts every single day of the cohort week**, so the death leg at `+1` carries an
explicit backfill expectation (the 0.555 lagged ratio sits above week 50's realised 0.513 partly for
exactly this reason).

**5. Spillover ↔ the rest.** The spillover file uses the **same anchor (2026-12-12)**, the same horizon
dates and the same hotspot read. The §3.5 component model feeds each neighbour directly:

* the **Nord-Kivu −1%/week** component (down from +1% last round, on the within-week positivity collapse
  23.7% → 6.7% and the flat three-week fit) is why **Rwanda falls 0.072 → 0.070** — Kibirizi, the zone
  that extended the province southward, still has no second case after 22 November — and is half the
  reason **Uganda is trimmed 0.340 → 0.325** despite Mutwanga remaining the country's hottest zone
  (217 cumulative cases, 92 deaths) on the Kasindi axis;
* the **Ituri −5%/week** component (measured −6.23%) pulls the Uganda-facing hazard down further, and this
  round *every* Ituri border zone agrees: **Mahagi quiet since 1 December, Ariwara since 24 November, Aru
  and Kambala since 27 November, Tchomia since 29 October**. Last round Mahagi's advance to 1 December was
  the one offset holding Uganda up; it has not advanced since, which is why Uganda is trimmed four times
  as hard this round as last;
* the **Haut-Uélé re-based-to-15** component is again the clearest case of §3.5 and §5 sharing one
  judgement: the province's printed 12 is treated in §3.5 as *suppressed* because **three of its 13
  laboratories report**, its **point-of-entry completeness collapsed to 23.5%**, its **contact follow-up
  ran 63.9%** and **only 5% of its alerts come from the community**, and §5 draws the matching conclusion
  — the DRC-side signal on the South Sudan border is under-measured, so **South Sudan receives the
  smallest trim in the set (0.215 → 0.212)** even though its facing province's *reported* count fell
  again. Watsa (12-12, growing 27 → 31 cases), Isiro (12-12) and Wamba (12-11) are all active;
* the **Bas-Uélé + Ubangis ≈ 1** component, with Nord-Ubangi 32 days case-free and `silent` and Bas-Uélé
  64 days silent, would on its own argue for a larger cut to **CAR**; the cut is held to 3%
  (0.190 → 0.185) because the same province recorded six dated detection gaps inside the window (the
  **Viadana escape**, the **non-functional Buta triage with 00% occupancy displayed**, **three burial
  alerts with no burial and no swab**, **36% site coverage with no strategic point of entry**, the
  **PK2 Poko febrile interception**, and the **Ganga pay-commission sequestration**) — the same §6 signals
  15 and 17;
* **Sud-Ubangi's 81 case-free days** give **RoC 0.060 → 0.057**; the absence of any December movement
  event in the Burundi corridor record would give **Burundi** a trim, but **South Kivu's complete absence
  from the alert and contact tables** is a real upward factor on an undetected-importation pathway, so
  Burundi is **held at 0.048**; the absence of any new interception after 24 November gives **Tanzania
  0.020 → 0.018**; **Tshopo's small re-based level** is interior and bears on no neighbour.

The §4 regime mass feeds the spillover level quantitatively as well as qualitatively. For **cases**,
`continued_trend` + `peak_decline` carries **0.56 / 0.59 / 0.62 / 0.64** across `+1`–`+4` — i.e. roughly
three-fifths of the mass on "flat or declining", rising with horizon, against 0.36–0.44 on growth. That is
a clear strengthening of last round's 0.45–0.54 and is why **every neighbour is trimmed or held and none
is raised** — the first such round this autumn. Conversely, the **death** metric's regime mass (0.55–0.60
on flat-or-down) is *not* used to move any hazard, because an importation event is triggered by an
infectious traveller, not by a death.

## 9. Self-check

* **Files written** (first run for this date; none overwrites a previous round):
  `forecasts/all/numbers/2026-12-15.csv` (**16** rows), `forecasts/all/turning_points/2026-12-15.csv`
  (**40**), `forecasts/all/spread/2026-12-15.csv` (**80**), `forecasts/all/underreporting/2026-12-15.csv`
  (**6**), `forecasts/all/future_underreporting/2026-12-15.csv` (**18**). Headers match the specification
  and the previous round's files exactly in all five.
* **Shared frame identical everywhere:** `forecast_date` 2026-12-15; `anchor_date` 2026-12-12;
  `days_from_anchor` 8 / 15 / 22 / 29; `horizon_date` 2026-12-20 / 2026-12-27 / 2027-01-03 / 2027-01-10;
  `current_week_ending` 2026-12-13 with `horizon_week_ending` = the same four dates; `country` = `DRC`;
  `source_countries` = `DRC`.
* **Numbers:** interval ladders ascending at every one of the 16 rows; cumulative ≥ anchor (minimum
  13 581 > 13 210 for cases; 6 786 > 6 598 for deaths) and non-decreasing across horizons at every
  quantile (e.g. cases lo90 13 581 ≤ 13 874 ≤ 14 141 ≤ 14 387; cases hi90 13 846 ≤ 14 443 ≤ 15 069 ≤
  15 722; deaths lo90 6 786 ≤ 6 936 ≤ 7 071 ≤ 7 194; deaths hi90 7 023 ≤ 7 440 ≤ 7 884 ≤ 8 352);
  `+1` cumulative = anchor + `+1` new at **every** quantile by construction (13 210 + 371 = 13 581 …
  13 210 + 636 = 13 846 for cases; 6 598 + 188 = 6 786 … 6 598 + 425 = 7 023 for deaths); all values are
  non-negative integers.
* **Turning points:** 40 rows. `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` at all eight metric × horizon cells
  — cases: 0.14 + 0.86, 0.17 + 0.83, 0.20 + 0.80, 0.22 + 0.78, with 0.12 + 0.42 + 0.32 = 0.86,
  0.15 + 0.42 + 0.26 = 0.83, 0.17 + 0.42 + 0.21 = 0.80, 0.18 + 0.42 + 0.18 = 0.78; deaths:
  0.21 + 0.79, 0.28 + 0.72, 0.29 + 0.71, 0.29 + 0.71, with 0.25 + 0.30 + 0.24 = 0.79,
  0.34 + 0.22 + 0.16 = 0.72, 0.39 + 0.19 + 0.13 = 0.71, 0.45 + 0.15 + 0.11 = 0.71. Regimes are defined on
  **new** cases and **new** deaths, never on the cumulative series; each metric uses its own series, its
  own W(0) and its own measured weekly volatility; probabilities are read from the Numbers distribution by
  interpolation over all 19 quantiles and are non-monotone where the arithmetic makes them so (cases
  `peak_decline` flat at 0.42 throughout; deaths `continued_trend` 0.21 → 0.28 → 0.29 → 0.29).
* **Spillover:** 80 rows (9 neighbours + `ANY_NEIGHBOUR`, each 2 events × 4 horizons). Non-decreasing
  across `+1`–`+4` for all 20 series; `local_transmission ≤ imported_case` everywhere (tightest: Uganda
  `+4` 0.108 ≤ 0.325; South Sudan `+4` 0.093 ≤ 0.212); `ANY_NEIGHBOUR` within
  `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` at all eight cells — imported `+1` 0.073 ≤ 0.150 ≤ 0.197,
  `+2` 0.166 ≤ 0.318 ≤ 0.456, `+3` 0.250 ≤ 0.450 ≤ 0.701, `+4` 0.325 ≤ 0.552 ≤ 0.928; local
  `+1` 0.014 ≤ 0.034 ≤ 0.043, `+2` 0.041 ≤ 0.098 ≤ 0.128, `+3` 0.074 ≤ 0.173 ≤ 0.236,
  `+4` 0.108 ≤ 0.248 ≤ 0.354. Probabilities to 3 decimal places.
* **Underreporting:** 6 rows, no horizon columns. `underreporting_rate` = 1 − `reporting_rate` and
  `underreporting_factor` = 1/`reporting_rate` with bounds swapped, verified at the median and at
  lo90/hi90 for both metrics (cases: 1 − 0.768 = 0.232 and 1/0.768 = 1.30 at lo90; 1 − 0.362 = 0.638 and
  1/0.362 = 2.76 at hi90; deaths: 1 − 0.856 = 0.144 and 1/0.856 = 1.17; 1 − 0.527 = 0.473 and
  1/0.527 = 1.90). All three ladders ascend; `reporting_rate` ∈ (0, 1]; rates to 3 dp, factor to 2 dp.
* **Late reporting:** 18 rows (9 per metric). Medians satisfy both identities (cases
  0.498 + 0.154 + 0.024 + 0.008 + 0.005 = 0.689; deaths 0.127 + 0.028 + 0.013 + 0.008 + 0.008 = 0.184);
  `still_unreported_fraction` is non-increasing in *k* at every quantile level and never exceeds
  `unreported_this_week` at the same level (verified level by level in §7); all fractions lie in [0, 1]
  and are given to 3 dp; `horizon` = 0 for `unreported_this_week` and `+1`–`+4` for the other two.
* **Step-4 relationships:** all five hold as documented in §8 items 1–5 above, with the one declared
  approximation being the proportional 8-day-to-weekly conversion at `+1` in the turning-point step
  (f₁ = 0.877593 cases, 0.891386 deaths), which assumes the unobserved Sunday takes the same share of the
  leg on every path.
* **Traceability:** every current-outbreak figure in this file traces to a repository file named in §1,
  with the single declared exception of the week-50 national sample total, which is a **reconstruction**
  from the per-province laboratory lines (no national total is published this round) and is used only for
  a directional positivity comparison; and every CSV value traces to the arithmetic shown in §3.5–§3.7
  (Numbers), §4 (turning points), §5 (spillover), §6 (underreporting) or §7 (late reporting).
* **Safety boundary:** only population-level surveillance quantities, published epidemiological summaries
  and forecasting method are used; no laboratory, diagnostic, sample-handling, sequencing, clinical,
  dosing, product-selection, trial-design or protocol detail appears anywhere in this forecast set.
