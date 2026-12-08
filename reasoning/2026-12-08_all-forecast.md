# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-12-08

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**. Repository
data only; no internet, no code execution; every current-outbreak figure traces to a file listed in §1 and
every parameter is derived by hand with the arithmetic shown. `forecasts/all/*/2026-12-01.csv` and
`reasoning/2026-12-01_all-forecast.md` are the previous round and are **scored** (§3.4), not copied. There
is no `prior_forecasts/` mount this session.

**Headline this round — the two metrics have split apart. Cases fell back; deaths kept rising; and the
fall in cases is concentrated entirely in the living-case channel.** On the six matched Monday–Saturday
days, confirmed cases fell **432 → 392 (−9.3%)** while confirmed deaths rose **224 → 250 (+11.6%)**. The
artifact test is clean and cuts *against* a pure detection explanation of the case fall: national sample
volume was **flat (3 250 → 3 189, −1.9%)**, alerts rose **+22.3%** (4 246 → 5 194/day) with 100%
verification every day, validated suspects rose **+9.6%** (467.8 → 512.8/day), and positivity **fell**
13.29% → 12.29%. More effort, the same testing, fewer positives per test — a real fall in confirmations.
But the **composition** of those confirmations deteriorated sharply: post-mortem community confirmations
rose from **157 of 480 (32.7%)** in week 48 to **158 of 392 (40.3%)** in the six days of week 49, so
living-case confirmations per day fell **46.1 → 39.0 (−15.4%)** while post-mortem confirmations per day
rose **22.4 → 26.3 (+17.3%)**. A system finding a larger share of its cases only at death, with deaths
rising, is not a system watching transmission collapse. Internally the rotation has **stopped**: Ituri
keeps falling (**199 → 185 → 177**, four-week fit **−7.87%/week**) but **North Kivu has plateaued
(227 → 255 → 253**, week-on-week **0.992**) after a month of double-digit growth, with its patient load
falling **718 → 613** and bed occupancy **74% → 63%**. Haut-Uélé printed only **16** against a four-week
mean of 27 on a week in which **only 3 of its 13 laboratories were functional (3 December)**, and Tshopo
printed **1** on a week in which it **sampled 2 of 19 validated suspects (4 December)** — both are
re-based upward rather than taken at face value. Geographic extent is **frozen at 69 of 178 health zones
(38.8%) and 249 of 3 104 health areas (8.0%)** for a second week. The response side worsened in two dated
ways that are new: **vaccine stock ran out** (North Kivu down to **four doses on 3 December** at a
cumulative 7 495, Haut-Uélé's stock at **zero by 5 December** at 6 099) and the **workforce is unpaid**
(a demonstration over non-payment paralysed the Beni health-zone central office on 30 November; September
and October bonuses still unpaid on 5 December, INSP recording "general demotivation"), alongside named
security incidents. The median case path is therefore set to **drift down at about −0.6%/week
(implied Rt ≈ 0.99)**, and the median death path is set on the **rising lagged death:case ratio**
(0.522 → 0.541 → 0.551 → 0.579) at **0.59**, which eases deaths from the week-49 peak but keeps them far
above the autumn level. On spillover the eastern arc is held or trimmed with one exception: **South Sudan
rises (0.205 → 0.215)** because Watsa, Isiro and Wamba are all active to 4–5 December *while Haut-Uélé's
laboratory capacity collapsed*, so the DRC-side signal there is under-measured; **Uganda is trimmed
0.345 → 0.340** (Mahagi advanced to 1 December, but Ariwara has gone quiet, North Kivu has stopped
growing and Uganda is 170 days case-free at the cutoff); **Rwanda is cut 0.080 → 0.072** because Kibirizi
produced no second case and North Kivu stopped growing.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/suspects-in-isolation, 2026-05-14 → **2026-12-05** (line 198). New rows since last round: 11-30 **12 426 / 6 122**, 12-01 **12 484 / 6 162**, 12-02 **12 550 / 6 209**, 12-03 **12 617 / 6 258**, 12-04 **12 668 / 6 289**, 12-05 **12 758 / 6 332** (recoveries 3 596; suspects in isolation 1 019). **There is no 2026-12-06 row**, so the Sunday that closes week 49 is unobserved at the cutoff. Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** ⇒ **167 case-free days at the anchor**, 170 at the cutoff |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots (2026-07-21, 2026-07-28): 20 confirmed, 2 deaths, **15 imported + 5 local**, 831 contacts listed and 821 completing 21-day follow-up, 3 525 persons tested. The only data-anchored local:imported ratio available |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1285–1293, `last_confirmed_case_date` **2026-12-05**, `active`): sitreps **N°200–N°205** for reporting days 30 November – 5 December with per-province splits (table in §3.1). Province records: **Ituri** (l. 2573) `active` 12-05; **North Kivu** (l. 7682) `active` 12-05; **Haut-Uélé** (l. 22024) `active` 12-05; **Tshopo** (l. 22750) `active` 12-05; **Nord Ubangi** (l. 28010) `active`, last case **11-10**; **Bas Uélé** (l. 26339) **`silent` since 10-09**; **Sud Ubangi** (l. 27601) **`ended` 09-22**; **South Kivu** (l. 11708) `ended` 05-29. Border-adjacent / watch zones: **Mahagi** (second episode, l. 28235) `active`, last confirmed case **2026-12-01** (was 11-04 last round); **Aru** (l. 12364) `active` **11-27**, unchanged; **Ariwara** (l. 28548) `active`, first and last case **11-23 / 11-24**, no further case; **Kambala** (l. 28501) `active` 11-27; **Tchomia** (l. 17798) `active` 10-29; **Mutwanga** (l. 27187) `active` **12-05**, cumulative **192 confirmed cases and 72 confirmed deaths**, with **10 new cases on 5 December**; **Watsa** (l. 28469) `active` **12-05**, cumulative 27 cases and 6 deaths; **Isiro** (l. 24664) `active` **12-05**; **Wamba** (l. 21146) `active` **12-04**; **Kibirizi** (l. 28522) `active`, first and last case **11-22 — no second case**; **Dungu** (l. 27721) `ended` 09-18. Country records: **Uganda** (l. 5784) **`ended` 2026-06-21**; **Kenya** (l. 27826) `silent`, last case 19 October; **Nigeria** (l. 28125) `silent`, 20 October; France `ended`; Switzerland, United Kingdom, Germany `active` medevac records. **No record exists for any other neighbour and no new country record appeared**; the country set is unchanged. Geographic extent: no string "70 of 178" exists anywhere in the file, and N°200–205 all repeat **69 of 178 health zones (38.8%) / 249 of 3 104 health areas (8.0%)** |
| `data/npi-summaries/npi_summary.json` | **Laboratory record (l. 4906)** — national samples analysed / positives: 30 Nov **514/60 (12.4%)**, 1 Dec **543/58 (10.7%)**, 2 Dec **567/66 (11.6%)**, 3 Dec **491/67 (13.6%)**, 4 Dec **631/51 (8.1%)**, 5 Dec **443/90 (20.3%)**. **Alert record (l. 1163)** — 30 Nov **5 323 alerts (5 163 living, 160 deaths) in six provinces, 100% verified, 557 (10.5%) validated**; 1 Dec **5 347 (5 188/159) in seven provinces, 531 (9.9%)**; 2 Dec **5 728 (5 558/170), 540 (9.4%)**; 3 Dec **4 487 (4 308/179), 449 (10%)**; 4 Dec **5 651 (5 481/170), 567 (10%)**; 5 Dec **4 625 (4 471/154), 433 (9.4%)**. **Contact record (l. 2545)** — follow-up 30 Nov **81.3% (31 204/38 367)**, 1 Dec **81.2% (32 065/39 496)**, 2 Dec **80.3% (31 048/38 677)**, 3 Dec **82.6% (30 741/37 217)**, 4 Dec **82.4% (26 141/31 721)**, 5 Dec **81.0% (22 933/28 319)**. **Hospitalisation (l. 7535)** — North Kivu **682 (30 Nov) → 718 (1 Dec, 174 confirmed + 543 suspected, 74% occupancy) → 698 (2 Dec) → 675 (3 Dec, 69%) → 629 (4 Dec) → 613 (5 Dec, 63%)**; Ituri 363 (30 Nov), 303 (3 Dec), 312 (5 Dec). **Safe burials** — Ituri (l. 3748): 85 alerts with 60 burials (71%) and 65 of 75 swabs (30 Nov); **43 of 60 (72%) with only 14 bodies secured and swabbed (1 Dec)**; 74 of 92 (80%) with 11 swab failures (2 Dec); **47 of 76 eligible burials with 11 bodies swabbed and 19 failures (23%) (3 Dec)**; 54 of 63 (86%) with 47 swabbed (4 Dec); 45 of 70 (64%) (5 Dec). North Kivu (l. 17991): 77 alerts → 74 burials, 69 swabbed (30 Nov); 68 alerts → 66 burials, **58 swabbed, one body neither swabbed nor secured after community resistance** (1 Dec); 80 alerts → 78 burials, **75 swabbed** (2 Dec); 74 burials for 80 alerts (92.5%) (3 Dec); **88 alerts plus 86 postponed from the previous day, 80 burials with two swab failures (5 Dec)**. **Points of entry (l. 9806)** — Ituri **164 151 travellers, 97% screened (30 Nov)**, **161 536 (1 Dec, 96%)**, 151 059 (2 Dec, 95%), **157 652 (5 Dec, 96.4%)**; **seven bodies intercepted at Ituri's control points on 3 December, notably at Ariwara/Ombayi and Mandima/Bela**; the pillar's most recent positive case remains its **75th**, notified 24 November and confirmed 25 November. **Ring/decontamination (l. 11390)** — North Kivu rings opened 27 of 39 (30 Nov), 14 of 25 (1 Dec), 15 of 23 (2 Dec), 44 of 54 (3 Dec), 30 of 38 (4 Dec), **32 of 44 (5 Dec) with "important gaps in the Katwa, Beni, Oicha, Mabalako and Mutwanga health zones"**. **Workforce/security (l. 22551)** — **30 November: a demonstration over non-payment of response workers paralysed the services of the central office of the Beni health zone** |
| `data/context-summaries/context_summary.json` | **Contact record (l. 6181, 40518)** — the daily rates above (week-49 Mon–Sat mean **81.47%**, lowest North Kivu 78.1% on 1 Dec) but the listed denominator collapsed **39 496 (1 Dec) → 38 677 → 37 217 → 31 721 → 28 319 (5 Dec), −28% in four days**, "the fall being concentrated in Ituri, whose listed contacts dropped from **17 568 to 6 756 (−62%)** while its follow-up rate rose from **84.4% to 93.3%**". **Laboratory record (l. 41924, 42636)** — the positivity series above; **5 December: Ituri alone returned 26.9% positivity on 108 new samples**; samples from deaths and re-samples test positive far more often than new samples from living suspects (**North Kivu 28% on deaths and 19% on re-samples**); **3 December: only three of Haut-Uélé's 13 laboratories were functional**; 1 December: a project to install three further laboratories in Ituri (Fataki, Bambu-Mine, Mangala). **Mortality record (l. 28463)** — community share of the day's confirmed deaths: **25 of 40 (62.5%) on 1 Dec, 27 of 47 (57.4%) on 2 Dec, 30 of 49 (61.2%) on 3 Dec, 20 of 31 (64.5%) on 4 Dec, 30 of 43 (69.8%) on 5 Dec**. **Suspect-transfer record (l. 38386)** — **280 of 531 validated suspects (52.7%) transferred to a transit or treatment centre on 1 December**. **Provincial failures (l. 45087)** — **Tshopo, 4 December: only two of the province's 19 validated suspected cases were sampled (11%) and no post-mortem swab was taken for the death alerts notified**; 5 December: two burials and two swabs out of 13 death alerts. **(l. 48077)** — **Bas-Uélé, 4 December: the single death alert (Koteli health zone) gave rise to no safe and dignified burial and to no swab**. **(l. 39478)** — **Bas-Uélé, 3 December: of the day's 23 exits from isolation, 18 were unauthorised departures after clinical improvement at Bondo and Dakwa**. **Lethality record (l. 21686)** — North Kivu's cumulative case fatality **56.6%, 56.8%, 57.0%, 56.9%, 56.8%** over 1–5 December against a **national 49.4–49.6%** and an **Ituri 47.3–47.4%**, INSP stating explicitly in each report that the province is an outlier. **Security/workforce (l. 37169, 40203, 43174, 46119, 48138, 48248, 48287)** — **1 Dec: attempted sabotage of the Ngongolio health centre by armed individuals, brought under control**; **1 Dec: flight of the population of the Mambunga and Vube health areas (Rungu health zone) after an incursion by armed men**; **1–2 Dec: armed incursion in the Sasa chiefdom (Ango health zone, Bas-Uélé)**; **3 Dec: the seven intercepted bodies were linked to contexts of insecurity (presumed ADF/NALU attacks) and were moved or transferred without immediate swabbing**; **4–5 Dec: persistent security threats targeting health providers, notably in the Butembo area**; **5 Dec: arbitrary arrest of two treating physicians in the Lubunga health zone**; **5 Dec: access sometimes restricted or refused to investigation teams by certain security services**; **4–5 Dec: delays in paying the September and October bonuses of front-line providers causing a general demotivation**. **Burundi corridor record (l. 46938)** — newest entry remains **26 November** (UNHCR-notified repatriation of 1 008 Congolese refugees from the Chishebere and Busuma camps, among 7 186 travellers at South Kivu's points of entry); **no December entry**. **Regional prioritisation (l. 7513)** — WHO's **18 October 2026** categorisation remains the newest (DRC and Kenya Priority 1A; Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B; Angola, Ethiopia, Tanzania, Zambia Priority 2) |
| `data/pharma-summaries/pharma_summary.json` | North Kivu vaccination (l. 8447, 9872): cumulative **6 976 (1 Dec, 3 788 men + 3 188 women, of whom 954 contacts)**, 310 vaccinated on 2 Dec, 209 on 3 Dec, cumulative **7 495 (3 Dec)**; **213 doses remaining on 2 December and only four doses remaining on 3 December** (`data/context-summaries/context_summary.json` l. 43936). Haut-Uélé (l. 9160): **5 946 of 6 100 doses used (87% coverage, 1 Dec) → 5 996 (2 Dec) → 6 099 of 7 011 pre-registered across nine vaccinating health zones (4–6 Dec)**, with **a single dose left on 2 December and the stock at zero by 5 December**, a new supply on 4 December allowing vaccination to resume (**80 people vaccinated on 5 December**) (`context_summary.json` l. 48319). Ituri vaccination continuing. Case-management records (l. 2720, 4547, 7720, 12773) are used **only** for the population-level facts that care activity continued and that bed counts changed; **no clinical, dosing, product or trial-design content is taken from them** |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-12-01.csv`, `reasoning/2026-12-01_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Not re-read / not available this round (declared):** **no WHO weekly external situation report after
number 27 (data as of 15 November)** exists in the repository — I searched for "report 28", "report 29",
"data as of 22 November", "data as of 29 November" and "data as of 6 December" and found none — so weeks
47, 48 and 49 have **no independent WHO trend assessment and no WHO weekly testing total**; the per-test
comparison rests entirely on INSP daily laboratory lines. No regional prioritisation newer than
18 October. No neighbour-country surveillance series other than Uganda's, which stops at 28 July.

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries
and forecasting method are used. Where repository sources describe vaccination, observational studies or
trials, laboratory work, supportive care or burial operations, only the high-level public-health fact is
taken (that an activity continued, its coverage count, a supply constraint's existence or relief, or
whether an outcome was reported). **No laboratory, diagnostic, sample-handling, sequencing, clinical,
dosing, product-selection, trial-design or protocol detail is retrieved, restated, reconstructed or
inferred anywhere in this file**, and the repository passages that contain such material (the
case-management records) are used only for the surveillance context they also carry. Where a source mixes
such material with safe surveillance context, only the surveillance context is used.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-12-08** (pipeline runtime contract, a Tuesday). Information cutoff =
  **2026-12-08T00:00Z**; the newest items used are INSP sitrep **N°205 for data date 5 December**
  (published 6 December) and the pharma record's entry reported 6 December.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya, Nigeria, France, Switzerland, the United Kingdom and Germany are `active` or
  `silent` but none has a land border with DRC, so none emits a row**; they enter only as evidence (§5).
* `anchor_date` = **2026-12-05** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases **or** deaths. `anchor` = **12 758 cumulative confirmed cases** and **6 332
  confirmed deaths** (verified directly from the file, line 198). Crude CFR 6 332/12 758 = **49.632%**
  (49.183% at 11-29, 49.099% at 11-20) — **up 0.449 points in the six days since the last anchor**,
  against +0.084 points in the nine days before that. Recoveries **3 596** ⇒ known-outcome CFR
  6 332/(6 332 + 3 596) = 6 332/9 928 = **63.78%**; **2 830** confirmed cases have neither died nor
  recovered in the series.
* **Day-of-week arithmetic, verified independently.** 2026-11-01 was a Sunday ⇒ 11-08, 11-15, 11-22 and
  11-29 are Sundays, so **2026-12-06 is a Sunday** and the anchor 2026-12-05 is a **Saturday**;
  2026-12-08 is therefore a **Tuesday** ✓. (Cross-check: 2026-01-01 was a Thursday; 2026-12-08 is
  day-of-year 342, i.e. 341 days after 1 January, 341 mod 7 = 5, Thursday + 5 = **Tuesday** ✓.) First four
  Sundays strictly after 2026-12-08: **2026-12-13, 2026-12-20, 2026-12-27, 2027-01-03** ✓ (December has
  31 days, so 12-27 + 7 = 2027-01-03). `days_from_anchor` from 2026-12-05: **8, 15, 22, 29** (12-05 → 12-13
  is 8 days; 12-05 → 12-31 is 26 days, + 3 = 29) ✓.
* `current_week_ending` = **2026-12-06**, the latest Sunday on or before the forecast date. Its horizons
  `+k` = 12-06 + 7k = **12-13 / 12-20 / 12-27 / 2027-01-03** = the same four dates as `horizon_date` ✓
* **The anchor is a Saturday, so `+1` is an 8-day bridging leg**: 2026-12-06 (the unobserved Sunday that
  closes ISO week 49) plus the whole of ISO week 50 (12-07 → 12-13). `+2` = week 51, `+3` = week 52,
  `+4` = 28 December – 3 January. 8 + 7 + 7 + 7 = **29** ✓. Last round had no bridge at all; this round
  the bridge is one day, the smallest possible non-zero one, and it is handled explicitly in §3.5 (a
  one-day Sunday nowcast) and §4 (a proportional weekly conversion at `+1`).
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data-quality checks this round

1. **Monotonicity.** Cases 12 366 → 12 426 → 12 484 → 12 550 → 12 617 → 12 668 → 12 758, strictly
   increasing on every reported day ✓. Deaths 6 082 → 6 122 → 6 162 → 6 209 → 6 258 → 6 289 → 6 332 ✓
2. **Daily increments vs the sitrep narrative — twelve of twelve match exactly.** Cases: 30 Nov **60**
   (= 12 426 − 12 366) ✓; 1 Dec **58** ✓; 2 Dec **66** ✓; 3 Dec **67** ✓; 4 Dec **51** ✓; 5 Dec **90** ✓.
   Deaths: **40, 40, 47, 49, 31, 43** ✓ against the narrative's community + treatment-centre splits
   (26+14, 25+15, 27+20, 30+19, 20+11, 30+13). **No disagreement at all, for the second consecutive
   round.** The single 2-death gap of 16 November is carried forward unchanged as noise.
3. **Provincial closure for the six observed days of week 49.** Ituri 28+27+21+21+15+43 = **155**;
   Nord-Kivu 30+30+42+45+33+42 = **222**; Haut-Uélé 2+1+3+1+3+4 = **14**; Tshopo 0+0+0+0+0+1 = **1**.
   Sum **392** = 12 758 − 12 366 ✓
4. **The weekly positive count equals the weekly confirmed case count exactly, again.** Laboratory
   positives 60+58+66+67+51+90 = **392** = the six-day case increment ✓ — the two series are the same
   object counted twice, which is what makes the per-test comparison in §3.2 valid.
5. **One unobserved cohort day.** INSP dailies cover data dates through 5 December (N°205, published
   6 December); **2026-12-06 is not in the series**, so week 49 is six-sevenths observed and the late-
   reporting cohort week (30 November – 6 December) has one entirely unobserved day. This re-widens the
   §7 week-0 bands relative to last round (which had a fully observed cohort week).
6. **The +314 Ituri harmonisation is still withheld, now for 36 consecutive bulletins.** The anchor
   reconciles to the un-harmonised basis exactly: **5 103 at 31 October + 1 229 daily increments to
   5 December = 6 332** ✓. It drives the upward skew of the death bands (§3.7), the §6 death reporting
   rate and the §7 death backfill tail — but it is deliberately *not* in the median.
7. **Geographic extent frozen for a second week.** **69 of 178 health zones (38.8%)** and **249 of 3 104
   health areas (8.0%)**; N°200–205 each state that no new health zone was affected. **Kibirizi produced
   no second case after 22 November** and **Ariwara none after 24 November**. Nord-Ubangi is 25 days
   case-free, Bas-Uélé 57 days silent, Sud-Ubangi 74 days case-free.
8. **Two named provincial collection/analysis failures inside the window, which are re-based rather than
   taken at face value.** **Only 3 of Haut-Uélé's 13 laboratories were functional on 3 December** (the
   province printed 16 cases against a four-week mean of 27), and **Tshopo sampled only 2 of its 19
   validated suspects on 4 December and took no post-mortem swab** (the province printed 1). Both
   re-basings are carried in §3.5 in *every* week, because the cause is a standing capacity constraint,
   not a one-off stock.

## 3. Numbers (`forecasts/all/numbers/2026-12-08.csv`)

### 3.1 Weekly (Sunday) series, with a one-day nowcast to close week 49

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
| **12-06** | **49** | *(12 811 est.)* | *(6 360 est.)* | **447 (nowcast)** | **278 (nowcast)** | **0.622** |

**The week-49 nowcast, derived by hand.** Six of seven days are observed: **392 cases and 250 deaths**
over 30 November – 5 December. The missing day is the Sunday, 6 December. Sunday prints run well below the
preceding Monday–Saturday daily mean. The last three Sundays give, for **cases**: 11-15 **56** against a
Mon–Sat mean of 386/6 = 64.33 ⇒ ratio **0.8705**; 11-22 **65** against 389/6 = 64.83 ⇒ **1.0026**; 11-29
**48** against 432/6 = 72.00 ⇒ **0.6667**. Mean ratio = (0.8705 + 1.0026 + 0.6667)/3 = 2.5398/3 =
**0.8466**. Week 49's Mon–Sat mean is 392/6 = **65.333**, so the Sunday nowcast is 65.333 × 0.8466 =
**55.3 ⇒ 55**, and **W(0) cases = 392 + 55 = 447**. For **deaths** the same three Sundays give 25/(214/6 =
35.667) = **0.7009**, 22/(217/6 = 36.167) = **0.6083**, 26/(224/6 = 37.333) = **0.6964**, mean **0.6685**;
week 49's Mon–Sat mean is 250/6 = **41.667**, so the nowcast is 41.667 × 0.6685 = **27.9 ⇒ 28**, and
**W(0) deaths = 250 + 28 = 278**.

**Matched six-day comparisons (the clean test, because weeks 47–49 all have six Mon–Sat days reported):**

| Quantity (Mon–Sat) | wk 47 | wk 48 | wk 49 | wk48→49 |
|---|---|---|---|---|
| Confirmed cases | 389 | 432 | **392** | **−9.3%** |
| Confirmed deaths | 217 | 224 | **250** | **+11.6%** |
| Samples analysed | 3 929 | 3 250 | **3 189** | **−1.9%** |
| Positivity | 9.90% | 13.29% | **12.29%** | **−7.5% rel.** |
| Alerts/day | — | 4 245.8 | **5 193.5** | **+22.3%** |
| Validated suspects/day | — | 467.8 | **512.8** | **+9.6%** |
| Samples ÷ validated | — | 1.158 | **1.036** | **−10.5%** |
| Post-mortem share of confirmations | 34.6%* | 32.7%* | **40.3%** | **+7.6 pts** |

\* full-week figures (157 of 454 and 157 of 480). Week-49 alerts: 5 323+5 347+5 728+4 487+5 651+4 625 =
**31 161**; week-48 Mon–Sat: 4 739+3 629+4 844+5 004+4 879+2 380 = **25 475**. Week-49 validated:
557+531+540+449+567+433 = **3 077**; week-48 Mon–Sat: 562+446+489+518+529+263 = **2 807**. Week-49
samples: 514+543+567+491+631+443 = **3 189**; week-48 Mon–Sat: 505+514+369+750+566+546 = **3 250**.

**Provincial decomposition.** Week-49 totals are the six observed days plus the Sunday nowcast allocated
in proportion to each province's Mon–Sat share (Ituri 39.5%, Nord-Kivu 56.6%, Haut-Uélé 3.6%,
Tshopo 0.3% ⇒ 22 / 31 / 2 / 0):

| Province | wk 46 | wk 47 | wk 48 | wk 49 | wk49/wk48 | 4-week log-linear fit |
|---|---|---|---|---|---|---|
| Ituri | 227 | 199 | 185 | **177** | 0.957 | **−7.87%/wk** |
| Nord-Kivu | 169 | 227 | 255 | **253** | **0.992** | +14.19%/wk (stale) |
| Haut-Uélé | 35 | 27 | 30 | **16** | 0.533 | suppressed (3 of 13 labs) |
| Tshopo | 10 | 1 | 10 | **1** | — | suppressed (2 of 19 sampled) |
| Bas-Uélé + Ubangis | 1 | 0 | 0 | **0** | — | — |
| **Total** | **442** | **454** | **480** | **447** | **0.931** | **+0.90%/wk (4 wk)** |

Ituri fit arithmetic (227, 199, 185, 177): ln = 5.424950, 5.293305, 5.220356, 5.176150; ȳ = 5.278690;
Σ(x−x̄)(y−ȳ) = (−1.5)(0.146260) + (−0.5)(0.014615) + (0.5)(−0.058334) + (1.5)(−0.102540) = **−0.409675**;
/5 ⇒ slope **−0.0819350/wk**, exp = 0.921343 ⇒ **−7.87%/week**.
Nord-Kivu fit (169, 227, 255, 253): ln = 5.129899, 5.424950, 5.541263, 5.533389; ȳ = 5.407375;
Σ(x−x̄)(y−ȳ) = (−1.5)(−0.277476) + (−0.5)(0.017575) + (0.5)(0.133888) + (1.5)(0.126014) = **+0.663392**;
/5 ⇒ **+0.1326783/wk**, exp = 1.141886 ⇒ **+14.19%/week** — but this fit is dominated by the week-46
trough of 169, and the **two most recent weeks are 255 → 253, a ratio of 0.992**. The province has
plateaued. North Kivu now carries **253/447 = 56.6%** of national weekly cases, against 53.1% in week 48.

### 3.2 Artifact separation — the case fall is real, but its composition is bad news

* **Testing volume was flat and effort rose.** Samples **3 250 → 3 189 (−1.9%)** on matched days; alerts
  **+22.3%** with **100% verification on all six days**; validated suspects **+9.6%**. A reported fall
  driven by *less* testing would show flat or rising positivity on a shrinking base — the opposite of
  what happened.
* **Positivity fell** **13.29% → 12.29% (−7.5% relative)**. Fewer positives per test on the same volume
  with more alerts is the signature of genuinely falling confirmations, not of lost testing.
* **But the composition deteriorated sharply.** Community post-mortem confirmations were **158 of the
  392** week-49 confirmations (**40.3%**) against **157 of 480 (32.7%)** in week 48. Per day:
  post-mortem **22.4 → 26.3 (+17.3%)**; **living-case confirmations 46.1 → 39.0 (−15.4%)**. The entire
  fall in reported cases, and more, sits in the living-case channel.
* **The sampling surplus has gone.** Samples ÷ validated suspects **1.270 → 1.253 → 1.165 → 1.036**, a
  fourth consecutive fall. Validated suspects grew 9.6% while sample volume was flat, so for the first
  time there is essentially no cushion between validation and sampling. That is primarily a *delay*
  channel (§7) and secondarily, if it persists, a loss channel (§6).
* **Only about half of validated suspects are transferred.** **280 of 531 (52.7%) on 1 December** went to
  a transit or treatment centre. The rest wait in the community for a result.
* **Contact follow-up improved as a rate and collapsed as a denominator.** Week-49 Mon–Sat mean
  **81.47%** (81.3/81.2/80.3/82.6/82.4/81.0) against ~79.1% in week 48; but the listed contact total fell
  **39 496 → 28 319 (−28%) in four days**, concentrated in Ituri (**17 568 → 6 756, −62%**) whose rate
  rose from 84.4% to 93.3% on the shrunken list. A rate that improves because the list loses 62% of its
  names is not evidence of better exposure capture.
* **Two provinces lost their measurement apparatus inside the window.** **Only 3 of Haut-Uélé's 13
  laboratories were functional on 3 December**; **Tshopo sampled 2 of 19 validated suspects on
  4 December and took no post-mortem swab**. Both provinces' prints are therefore treated as suppressed
  and re-based upward in §3.5.
* **Deaths tell the other half of the story.** Mon–Sat deaths **217 → 224 → 250**; the cumulative CFR rose
  **0.449 points in six days** (49.183% → 49.632%) against +0.084 points in the nine days before. North
  Kivu's cumulative provincial case fatality is **56.6–57.0%** against a national 49.4–49.6% and an Ituri
  47.3–47.4%, and the province's share of national weekly cases rose to **56.6%** — so the national ratio
  is partly a mix effect and partly a province that detects a large share of its cases at death.

Seven measured or dated **negatives** carried in the median or the upper tail:
(i) **the post-mortem share of confirmations at 40.3%** with living confirmations down 15.4%;
(ii) **the sampling surplus gone (1.036)** with validated suspects up 9.6%;
(iii) **47.3% of validated suspects not transferred** on 1 December;
(iv) **vaccine stock-outs in two provinces** — North Kivu down to **four doses on 3 December** (cumulative
7 495), Haut-Uélé **zero by 5 December** (6 099 vaccinated, 87% of 7 011 pre-registered) — the first time
this year the vaccination channel has been supply-limited in two provinces at once;
(v) **an unpaid, demotivated workforce** — a demonstration over non-payment **paralysed the Beni
health-zone central office on 30 November**, and September and October bonuses were still unpaid on
5 December with INSP recording "general demotivation";
(vi) **security interference inside the window** — attempted sabotage of the Ngongolio health centre
(1 Dec), population flight from Mambunga and Vube (Rungu) after an armed incursion (1 Dec), an armed
incursion in Sasa chiefdom, Ango (1–2 Dec), **seven bodies intercepted at Ituri's control points on
3 December linked to presumed ADF/NALU attacks and moved without immediate swabbing**, threats against
providers around Butembo (4–5 Dec), the **arrest of two treating physicians in Lubunga (5 Dec)**, and
access refused to investigation teams by some security services (5 Dec);
(vii) **Ituri's burial swabbing deteriorated** — 14 of 60 burials swabbed (1 Dec), 11 bodies swabbed of 47
eligible burials with **19 failures (23%)** (3 Dec), 45 of 70 burials (5 Dec).

Five dated **positives** taken into the median as damping:
(a) **North Kivu's epidemic stopped growing** — weekly cases 255 → 253, patient load **718 → 613**, bed
occupancy **74% → 63%**, with 10 of its health zones affected and no new one;
(b) **geographic extent frozen** at 69/178 zones and 249/3 104 areas for a second week, with Kibirizi and
Ariwara each producing no second case;
(c) **front-of-cascade effort up sharply** — alerts +22.3%, validated suspects +9.6%, 100% verification
every day, seven provinces reporting on five of six days;
(d) **North Kivu's burial swabbing is strong** — 69 of 74 burials swabbed (30 Nov), 58 of 66 (1 Dec),
**75 of 78 (2 Dec)**, 74 burials for 80 alerts (3 Dec), **80 burials with two swab failures (5 Dec)**;
(e) **logistics improved** — **100 motorcycles and five ambulances delivered on 2 December** through the
central Government/World Bank, and record point-of-entry volumes in Ituri (**164 151 travellers at 97%
screened on 30 November**, 157 652 at 96.4% on 5 December).

### 3.3 Growth, doubling time, Rt proxy

With **W(0) = 447** cases (ln 447 = 6.102559; ln 480 = 6.173786; ln 454 = 6.118097; ln 442 = 6.091310;
ln 458 = 6.126870; ln 472 = 6.156979; ln 508 = 6.230481; ln 486 = 6.186209):
* 1-week: 447/480 = 0.931250 → ln = −0.071233 → r = **−0.01017614/day**.
* 2-week: (447/454)^(1/2) → −0.015539/2 = −0.0077695/wk → r = **−0.00110993/day**.
* 3-week: (447/442)^(1/3) → +0.011249/3 = +0.00374967/wk → r = **+0.00053567/day**.
* 4-week: (447/458)^(1/4) → −0.024311/4 = −0.00607775/wk → r = **−0.00086825/day**.
* 5-week: (447/472)^(1/5) → −0.054427/5 = −0.0108854/wk → r = **−0.00155506/day**.
* Log-linear fits (slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²): **3 wk (47–49)** −0.015538/2 = **−0.0077690
  (−0.77%/wk)**; **4 wk (46–49)** +0.044718/5 = **+0.0089436 (+0.90%)**; **5 wk** +0.033854/10 =
  **+0.0033854 (+0.34%)**; **6 wk** −0.0522825/17.5 = **−0.0029876 (−0.30%)**; **8 wk** −0.5106155/42 =
  **−0.0121575 (−1.21%)**. **Every window now sits between −1.3% and +0.9% per week** — the sign no longer
  flips meaningfully with window length, because the week-48 bulge and the week-49 fall offset. This is a
  **plateau with a shallow downward tilt**, not a turn in either direction.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  1-wk r = −0.01017614 → exp(2.77778 × ln 0.94504956) = exp(−0.157022) = **0.855**;
  3-wk fit r = −0.00110986 → exp(−0.016698) = **0.983**;
  4-wk fit r = +0.00127766 → exp(+0.019099) = **1.019**;
  5-wk r = +0.00048363 → exp(+0.007245) = **1.007**;
  6-wk r = −0.00042680 → exp(−0.006409) = **0.994**;
  8-wk r = −0.00173679 → exp(−0.026175) = **0.974**.
  **Rt proxy on the fitted windows 0.974–1.019, centred ≈ 0.995** (last round 0.97–1.12, centre 1.035 —
  the whole envelope has shifted down by about 0.04 and narrowed sharply), with a single-week point of
  **0.855** reflecting the week-49 fall. No meaningful doubling time exists at a rate this close to zero.
* **Deaths** (ln 278 = 5.627621; ln 250 = 5.521461; ln 239 = 5.476464; ln 228 = 5.429346; ln 221 =
  5.398163): 1-week 278/250 = **1.1120 (+11.2%)**; 2-week (278/239)^(1/2) → **+7.85%/wk**; 3-week
  (278/239)^(1/3) → **+5.17%/wk**; 4-week (278/228)^(1/4) → **+5.08%/wk**; 7-week (278/221)^(1/7) →
  **+3.33%/wk**. Fits: **3 wk** 0.151157/2 = **+0.0755785 (+7.85%)**; **4 wk** 0.2492341/5 =
  **+0.0498468 (+5.11%)**; **5 wk** 0.441547/10 = **+0.0441547 (+4.51%)**; **7 wk** 0.062508/28 =
  **+0.0022324 (+0.22%)**. Rt proxies **1.244 (1 wk), 1.170 (3 wk), 1.111 (4 wk), 1.098 (5 wk), 1.005
  (7 wk)** — envelope **1.00–1.24, centred ≈ 1.11**. **Every window is positive and the short windows are
  strongly positive.** For the first time this autumn the two metrics' short-window fits **disagree in
  sign** (cases −0.77%/wk at 3 weeks, deaths +7.85%/wk), which is the central fact of this round and the
  reason the two turning-point blocks in §4 are near mirror images.
* Measured weekly log-sd over the last eight week-on-week ratios: **cases 0.0543** (mean −0.0044,
  Σ(dev²) = 0.0206224, /7, √) and **deaths 0.1267** (mean +0.0221, Σ(dev²) = 0.1122997, /7, √). Death
  volatility is **2.33×** case volatility, essentially unchanged from last round's 2.40.

### 3.4 Scoring the previous round (`forecasts/all/*/2026-12-01.csv`)

The prior `+1` leg ran 2026-11-29 → 2026-12-06 (7 days) with case median **493** (cumulative 12 859;
50% 12 830–12 892; 90% 12 749–13 012) and death median **256** (cumulative 6 338; 50% 6 317–6 362;
90% 6 270–6 466). The horizon date itself is unobserved, but six of its seven days are: realised **392
cases and 250 deaths** by 5 December, i.e. cumulative **12 758 / 6 332**, and with this round's one-day
nowcasts (55 / 28) a week-49 close of about **447 cases and 278 deaths** (cumulative **12 813 / 6 360**).

* **Cases: about 46 below the prior median, at roughly the 16th percentile.** 12 813 sits between the
  prior's lo80 (12 788, p = 0.10) and lo70 (12 815, p = 0.15), i.e. ≈ **p0.15**. The prior put the median
  on a **+1.9%/week rising path (493)** and the week realised ≈ **447, −6.9%**. Two identifiable
  components: (i) the prior extrapolated North Kivu at **+7%/week** off 255 to 273, and the province
  realised **253 — flat**; that single call is worth about 20 cases; (ii) the prior added a **+8 backlog
  allowance** for 44 pending Ituri samples, and in the event Haut-Uélé (3 of 13 laboratories) and Tshopo
  (2 of 19 suspects sampled) *lost* about 20 cases of print between them. **Lesson applied:** North Kivu
  is now extrapolated at **+1%/week**, not +7%, because its own two most recent weeks are flat and its
  patient load is falling; and the Haut-Uélé/Tshopo suppression is re-based **in every week**, not treated
  as a one-off stock.
* **Deaths: about 22 above the prior median, at roughly the 73rd percentile.** 6 360 sits between the
  prior's hi40 (6 357) and hi50 (6 362), i.e. ≈ **p0.73**. The prior cut the forward death:case ratio to
  **0.520** on the realised week-47/48 values; the week realised a contemporaneous ratio of **0.622** and
  a lagged ratio (deaths ÷ previous week's cases) of **0.579**. **Lesson applied:** the forward ratio is
  switched from contemporaneous to **lagged** and raised to **0.59**, on the four-term monotone rise
  0.522 → 0.541 → 0.551 → 0.579 and on North Kivu's share and provincial lethality.
* **Turning points, cases.** The prior's `+1` horizon was 2026-12-06 (week 49), which realises ≈ **447**.
  Against the prior's thresholds (465.60 / 480.00 / 501.60 on W(0) = 480), 447 < 465.60 ⇒
  **`peak_decline`**, to which the prior gave **0.26** — its second-largest mass. Its modal regime,
  `reacceleration` (0.43), did not occur. **For the second consecutive round the modal case regime was
  wrong, and in the opposite direction each time** — which is itself evidence that single-week regime
  calls on this series are close to uninformative, and is why §4 this round spreads the mass more evenly
  and leans on the measured σ_w rather than on the median path.
* **Turning points, deaths.** Realised W(+1) ≈ **278**. Against the prior's thresholds (232.25 / 250.00 /
  269.00), 278 ≥ 269.00 ⇒ **`reacceleration`**, to which the prior gave **0.36** — its modal mass. **The
  prior's death call was right.** The death bands' width (2.4× the case bands, on measured volatility) is
  retained unchanged in method.
* **Underreporting.** No direct observation scores this deliverable, but the indicator set moved
  decisively on the composition axis: the post-mortem share of confirmations rose 32.7% → 40.3%, the
  sampling surplus fell to 1.036, and only 52.7% of validated suspects were transferred. The case rate is
  cut **0.585 → 0.570**; the death rate **0.725 → 0.715** (Ituri's swabbing deteriorated, North Kivu's
  improved).
* **Late reporting.** The prior slowed the case curve to a 4.65-day median. Three further slowing channels
  are now dated (surplus gone, two provincial collection failures, 47% of suspects untransferred) and the
  *composition* effect reverses sign (a larger post-mortem share lengthens the case curve), so the curve
  is slowed again to **4.95 days** (`unreported_this_week` 0.681 → **0.702**). The death curve worsens
  **0.182 → 0.192** on Ituri's swabbing. Week-0 bands are **widened ~12%** because one cohort day is
  unobserved, against none last round.
* **Spillover.** **No neighbour recorded a confirmed case in the six days to the cutoff**; Uganda remains
  `ended` at 2026-06-21 (167 case-free days at the anchor, 170 at the cutoff) and Kenya and Nigeria remain
  `silent`, so all nine neighbour series scored as non-events, consistent with prior `+1` probabilities of
  0.078 (Uganda) down to 0.001. This round South Sudan and CAR are raised and Uganda, Rwanda, RoC,
  Burundi, Tanzania, Zambia and Angola are trimmed (§5).

### 3.5 Central path — component model

Legs: `+1` = **8 days** (Sunday 6 December + ISO week 50, 7–13 December); `+2` = week 51; `+3` = week 52;
`+4` = 28 December – 3 January.

| Component | wk 48 | wk 49 | wk 50 | wk 51 | wk 52 | wk 53 |
|---|---|---|---|---|---|---|
| Ituri | 185 | **177** | 168 (×0.95) | 160 | 152 | 144 |
| Nord-Kivu | 255 | **253** | 256 (×1.01) | 258 | 261 | 264 |
| Haut-Uélé | 30 | **16** | 24 | 24 | 23 | 23 |
| Tshopo | 10 | **1** | 4 | 4 | 4 | 4 |
| Bas-Uélé + Ubangis | 0 | **0** | 1 | 1 | 1 | 1 |
| **Total** | **480** | **447** | **453** | **447** | **441** | **436** |

Multiplier justification.
**Ituri −5.0%/week, damped from a measured −7.87%.** 227 → 199 → 185 → 177 on a four-week fit of
−7.87%/week, five consecutive weekly falls. The decline is real — the province's bed occupancy fell to
**29% on 5 December** with 370 patients on 1 December, and its treatment load is well below North Kivu's.
But three dated facts argue against extrapolating the full −7.9%: its **listed contacts collapsed from
17 568 to 6 756 (−62%)**, so its apparent 93.3% follow-up rate is being achieved on a far smaller
exposure net; its **burial swabbing deteriorated** (14 of 60 burials swabbed on 1 December, 11 of 47
eligible with 19 failures on 3 December); and its **new-sample positivity reached 26.9% on 108 samples on
5 December**, which is not what a province whose transmission is collapsing looks like. Call:
**−5.0%/week**.
**Nord-Kivu +1.0%/week — the single biggest change from last round.** 169 → 227 → 255 → **253**. Last
round I extrapolated this province at +7%/week off 255 and it realised 253; **the plateau, not the growth,
was the signal**. Four dated, population-level facts support a flat-to-marginal path: the patient load
fell **718 → 613** and bed occupancy **74% → 63%** across the week; **burial swabbing is strong and
improving** (75 of 78 bodies swabbed on 2 December, 80 burials with two swab failures on 5 December);
cumulative vaccination reached **7 495 persons** including **954 contacts**; and **no new health zone was
affected** (Kibirizi produced no second case). Against those: the province carries **56.6%** of national
weekly cases with a provincial case fatality of **56.8%**; **Mutwanga is still the hottest zone in the
country** (192 cumulative cases, 10 new on 5 December); **ring opening is incomplete with "important gaps
in the Katwa, Beni, Oicha, Mabalako and Mutwanga health zones" (5 December)**; **the vaccine stock fell to
four doses on 3 December**; and **the Beni health-zone central office was paralysed by a pay dispute on
30 November** with threats against providers around Butembo on 4–5 December. +1%/week is marginally above
the province's own realised 0.992 and far below its stale four-week fit — the honest middle given that the
one-off supply and workforce shocks are not yet reflected in case counts.
**Haut-Uélé re-based to 24, not 16.** The province printed 16 in a week in which **only 3 of its 13
laboratories were functional on 3 December**. Its four-week mean is (35+27+30+16)/4 = **27**; **Watsa
(12-05, with two community deaths confirmed that day), Isiro (12-05) and Wamba (12-04) are all active**;
but its vaccination stock hit **zero by 5 December**. Re-base to 24 — above the suppressed print, below
the mean — and carry it in every week, because the laboratory constraint is standing, not a one-off stock.
**Tshopo re-based to 4, not 1.** The province printed 1 in a week in which it **sampled 2 of its 19
validated suspects on 4 December and took no post-mortem swab**; on 5 December it took two swabs from
13 death alerts. Its four-week mean is (10+1+10+1)/4 = **5.5**. A level of 4 is the honest call.
**Bas-Uélé + Ubangis 1.** Bas-Uélé is **57 days silent** but had **18 unauthorised departures from
isolation at Bondo and Dakwa on 3 December**, an **unswabbed death alert at Koteli on 4 December**, and an
**armed incursion in Ango health zone on 1–2 December**; Nord-Ubangi is 25 days case-free; Sud-Ubangi is
74 days case-free and back in the alert table. A small, non-zero level.

**No additional backlog allowance at `+1`.** Unlike last round, the Haut-Uélé/Tshopo re-basing (+8 and +3
per week relative to the week-49 print, **+11/week in total**) *is* the suppression allowance, and it is
carried in every week. Adding a further one-off backlog term on top would double-count the same evidence.

⇒ Adopted weekly medians **453 / 447 / 441 / 436**. Week-on-week **1.0134, 0.9868, 0.9866, 0.9887**; mean
(436/447)^(1/4): ln(0.975391) = −0.024916, /4 = **−0.0062290, i.e. −0.62%/week**. Implied r =
−0.0062290/7 = **−0.00088986/day** ⇒ Rt = exp(2.77778 × ln 0.99519) = exp(−0.013393) = **0.987**.
**Median Rt ≈ 0.99 at every horizon** — inside the §3.3 fitted envelope (0.974–1.019) and just below its
centre (0.995), and deliberately **well above** the single-week reading (0.855), because one week is not
a trend and because the composition evidence (post-mortem share up, living confirmations down) argues the
reported fall overstates the true one.

**Legs.** `+1` = Sunday nowcast **55** + week 50 **453** = **508**; `+2` = **447**; `+3` = **441**;
`+4` = **436**. Cumulative cases: 12 758 + 508 = **13 266**; + 447 = **13 713**; + 441 = **14 154**;
+ 436 = **14 590**. Daily rates 63.5, 63.9, 63.0, 62.3 cases/day against the current 392/6 = 65.3/day.
Four-week total 1 832 over 29 days = 63.2/day, i.e. **−3.2%** on the current rate.

### 3.6 Deaths (lagged death:case ratio)

Contemporaneous weekly ratios (deaths ÷ same-week new cases): 0.498 (wk45), 0.541, 0.526, 0.521, **0.622**
(wk49). **Lagged** ratios (deaths in week *t* ÷ cases in week *t−1*): **0.522 (wk46), 0.541 (wk47), 0.551
(wk48), 0.579 (wk49)** — a monotone four-term rise.

**Why the lagged ratio is rising, and why I switched to it.** Deaths lag cases by roughly a week, so when
the case curve is turning the contemporaneous ratio is mechanically unstable: week 49's 0.622 is inflated
because its deaths were generated by week 48's larger case cohort. The lagged ratio removes that
distortion and still rises, which means something real is happening: (i) **North Kivu's share rose to
56.6%** with a cumulative provincial case fatality of **56.8%** against Ituri's 47.3% — a pure mix effect
worth roughly +0.5 points of national CFR per 5 points of share shift; (ii) **a larger share of cases is
being confirmed only at death** (post-mortem share 32.7% → 40.3%), which raises reported deaths per
reported case without any change in true severity; (iii) the community share of confirmed deaths rose
through the week (62.5% → 57.4% → 61.2% → 64.5% → **69.8%** on 5 December). Against the rise:
**North Kivu's burial swabbing is excellent**, so its death channel cannot easily get *more* complete,
and the national patient load is falling.

**Path adopted: a lagged ratio of 0.585–0.59, applied as 0.59 at every horizon.** Just above the realised
week-49 lagged value (0.579) and far above last round's 0.520, which under-predicted.
`wk50` = 0.59 × 447 = 263.7 ⇒ **264**; `wk51` = 0.59 × 453 = 267.3 ⇒ **267**; `wk52` = 0.59 × 447 = 263.7
⇒ **264**; `wk53` = 0.59 × 441 = 260.2 ⇒ **260**. The implied *contemporaneous* ratios are 264/453 =
0.583, 267/447 = 0.597, 264/441 = 0.599, 260/436 = 0.596 — all below week 49's 0.622 (the turning-curve
distortion unwinds) and all far above the autumn 0.52.

**Legs.** `+1` = Sunday death nowcast **28** + week 50 **264** = **292**; `+2` = **267**; `+3` = **264**;
`+4` = **260**. Cumulative deaths **6 624, 6 891, 7 155, 7 415**; cumulative CFR 6 624/13 266 =
**49.932%** → 6 891/13 713 = **50.252%** → 7 155/14 154 = **50.551%** → 7 415/14 590 = **50.823%** — a
rise of **+1.19 points** on the anchor's 49.632%, i.e. **+0.30 points/week**. That is *slower* than the
+0.52 points/week realised over the last six days, so the median already assumes the CFR acceleration
decelerates; it is *faster* than last round's +0.097 points/week, which under-predicted. In weekly level
terms the death path is 264, 267, 264, 260 against W(0) = 278, i.e. (260/278)^(1/4) = exp(−0.066918/4) =
**0.98337, −1.66%/week** — a mild net easing from a one-week peak, against the case path's −0.62%.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with explicit tail inflation at the 80% and 90% levels.

**σ is calibrated against the measured weekly volatility (cases 0.0543, deaths 0.1267; §3.3) and then
deliberately inflated.** Adopted σ — cases **0.095/0.100** (down/up) at `+1`, **0.145/0.155** at `+2`,
**0.185/0.200** at `+3`, **0.220/0.240** at `+4`; deaths **0.130/0.140**, **0.185/0.200**, **0.230/0.252**,
**0.268/0.298**. Tail inflation beyond the lognormal: cases **×0.96/×1.04** at the 80% level and
**×0.90/×1.12** at the 90% level; deaths **×0.96/×1.06** and **×0.90/×1.20**, the asymmetry carrying the
withheld **+314**.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% case leg 391–671 around 508, ×0.77 to ×1.32), but it is **wider than last
  round's `+1`** (σ 0.090 → 0.095) even though measured volatility fell slightly, because this round's
  `+1` is an **8-day leg containing an unobserved Sunday** rather than a clean 7-day week, and because
  **+11 of its 508 is a judgemental re-basing** of two provinces whose measurement apparatus failed.
  σ = 0.095 is **1.75× the measured one-week sd of 0.0543**; that inflation is deliberate and carries
  three live questions: whether North Kivu stays flat or resumes growth, whether Haut-Uélé and Tshopo
  print back their suppressed weeks all at once, and whether the Sunday nowcast ratio (0.8466, from a
  three-Sunday sample ranging 0.667 to 1.003) is right.
* σ grows to 0.145 at `+2`, 0.185 at `+3` and 0.220 at `+4` — above the √k accumulation of a random walk
  in logs (0.095 × √2 = 0.134, × √3 = 0.165, × √4 = 0.190), inflated for trend uncertainty and then damped
  for mean reversion. The widths are **slightly wider than last round at every horizon** despite a flatter
  central path, because the *direction* is now less identified than at any point this autumn: the 3-week
  case fit says −0.77%/week, the 4-week says +0.90%, and the death metric disagrees in sign with both.
* Six identified mechanisms drive the tails rather than generic noise:
  (i) **the Haut-Uélé/Tshopo re-basing being wrong in either direction** — if their prints of 16 and 1
  were real, the four-week total is about 44 lower (lower tail); if their suppressed weeks print back as a
  batch, `+1` alone could be 20–30 higher (upper tail, weighted to `+1`/`+2`);
  (ii) **North Kivu resuming its measured +14.2%/week** rather than the assumed +1% — at +14.2% the
  province reaches 428 by week 53 and the national total 600, above hi60 (534) and near hi80 (617) at
  `+4` (upper tail, weighted to `+3`/`+4`);
  (iii) **the vaccine stock-outs and the unpaid workforce biting with a 2–3 week lag** — both were dated
  inside the window and neither can yet have affected case counts (upper tail at `+3`/`+4`);
  (iv) **the withheld +314 death harmonisation**, which can re-enter the national cumulative on any single
  day within the window (death upper tail only — the reason hi80/hi90 are inflated ×1.06 and ×1.20 for
  deaths against ×1.04 and ×1.12 for cases);
  (v) **further surveillance blackouts or batch prints** — North Kivu printed nothing on 28 November and
  Haut-Uélé reported on only 6 of 7 provinces on 30 November; a blackout suppresses a week and then prints
  in a batch (both tails);
  (vi) **security interference** — four dated incidents in the window, plus access refused to
  investigation teams (lower tail, with batch prints on release in the upper).

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (8 d) | 391 | 476 | **508** | 543 | 671 |
| cases +2 | 317 | 405 | **447** | 496 | 646 |
| cases +3 | 293 | 389 | **441** | 505 | 686 |
| cases +4 | 273 | 376 | **436** | 513 | 725 |
| deaths +1 (8 d) | 212 | 267 | **292** | 321 | 441 |
| deaths +2 | 177 | 236 | **267** | 306 | 445 |
| deaths +3 | 163 | 226 | **264** | 313 | 480 |
| deaths +4 | 151 | 217 | **260** | 318 | 509 |

Worked cumulative example at `+4` (cases): lo90 = 12 758 + (391+317+293+273) = 12 758 + 1 274 = **14 032**;
median = 12 758 + (508+447+441+436) = 12 758 + 1 832 = **14 590**; hi90 = 12 758 + (671+646+686+725) =
12 758 + 2 728 = **15 486**.

**Scenario anchoring of the 90% legs.** **Sustaining the week-49 one-week fall of −6.9%/week** from 447
gives 416 / 387 / 361 / 336 and a `+4` weekly leg of **336**, between lo70 (347) and lo80 (316) — about
the **12th percentile**, the right weight for a scenario that only one data point supports. **Holding flat
at 447** gives a `+4` leg of 447, between hi10 (449) and the median (436) — about the **54th percentile**.
**Returning to the three-week-fit growth of the death metric applied to cases (+5%/week)** gives
469 / 493 / 517 / 543 and a `+4` leg of **543**, between hi70 (559) and hi60 (534) — about the **83rd
percentile**. **Resuming North Kivu's measured +14.2% with Ituri at −5%** gives a week-53 national total
near 600, between hi70 (559) and hi80 (617) — about the **88th percentile**. Implied sustained weekly
ratios off the `+4` leg: (273/447)^(1/4) = **0.883 (−11.7%/week)** at lo90 and (725/447)^(1/4) =
**1.127 (+12.7%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 7 035/14 032 = **50.14%**,
lo50 7 278/14 404 = **50.53%**, median **50.82%**, hi50 7 590/14 815 = **51.23%**, hi90 8 207/15 486 =
**53.00%** — all above the observed 49.632%, as a forward ratio above the cumulative stock ratio requires,
and all far below the known-outcome CFR of **63.78%**.

## 4. Turning points (`forecasts/all/turning_points/2026-12-08.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 463 → 486 → 508 → 472 → 458 → 442
→ 454 → 480 → **447**; week-on-week ratios **1.050, 1.045, 0.929, 0.970, 0.965, 1.027, 1.057, 0.931**;
Rt proxies **0.855** (1 wk), **0.983** (3-wk fit), **1.019** (4 wk), **1.007** (5 wk), **0.994** (6 wk),
**0.974** (8 wk); log-linear fits **−0.77% (3 wk), +0.90% (4 wk), +0.34% (5 wk), −0.30% (6 wk), −1.21%
(8 wk)**. The per-test test (§3.2) puts national positivity at **12.29% against 13.29% a week earlier, on
a 1.9% smaller sample base and 22% more alerts** — so the fall is not a testing artefact, but **40.3% of
the week's confirmations were post-mortem against 32.7%**, so living-case detection fell 15.4%. **The
current case regime is a plateau with a shallow downward tilt, roughly −1%/week, and it has been that for
six weeks under every window longer than three.** *Deaths:* weekly confirmed deaths 233 → 221 → 285 → 239
→ 228 → 239 → 239 → 250 → **278**; ratios **0.948, 1.290, 0.839, 0.954, 1.000, 1.046, 1.112**; measured
weekly log-sd **0.1267** against cases' **0.0543** (ratio 2.33); fits **+7.85% (3 wk), +5.11% (4 wk),
+4.51% (5 wk), +0.22% (7 wk)**; Rt proxies **1.244 / 1.170 / 1.111 / 1.098 / 1.005**. **The current death
regime is unambiguous growth of roughly +5%/week, and it is the fourth consecutive weekly rise.**

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **447**
cases, **278** deaths), not by the extreme touched; up-then-down paths that end net-flat are `plateau`.
Bands are separated by **sustained weekly ratios ρ = (W(+k)/W(0))^(1/k)**, fixed in ρ across horizons.
Half-widths follow one rule applied to both metrics: the boundary offsets are **exp(±0.60 σ_w)** using the
metric's own measured weekly log-sd, with the growth-side boundary widened to the metric's fastest
short-window growth fit if that is larger, so that "the current regime persists" includes the fastest
credible reading of the current regime.

*Cases* (σ_w = 0.0543 ⇒ exp(±0.60 × 0.0543) = exp(±0.03258) = **0.968 / 1.033**; fastest short-window
growth fit +0.90% < 1.033, so the symmetric bound binds). The current regime is a **shallow decline**, so
the near-zero band is split at ρ = 1.000 and the sub-band containing the current rate is `continued_trend`:
* `continued_trend`: **ρ ∈ [0.968, 1.000)** — the shallow decline persists. Brackets the 8-week fit
  (0.9879), the 6-week (0.9970), the 3-week (0.9923) and the median path (0.9938).
* `peak_decline`: **ρ < 0.968** — the drift becomes a sustained decline steeper than −3.2%/week.
* `plateau`: **ρ ∈ [1.000, 1.033)** — the decline is arrested, endpoint net flat to marginally up.
* `reacceleration`: **ρ ≥ 1.033** — renewed growth above +3.3%/week.
* Level thresholds (447 × 0.968^k, 447, 447 × 1.033^k): `+1` **432.70 / 447.00 / 461.75**;
  `+2` **418.85 / 447.00 / 476.99**; `+3` **405.45 / 447.00 / 492.73**; `+4` **392.47 / 447.00 / 508.99**.

*Deaths* (σ_w = 0.1267 ⇒ exp(±0.60 × 0.1267) = exp(±0.07602) = **0.927 / 1.079**; fastest short-window
growth fit +7.85% ⇒ 1.0785 < 1.079, so the symmetric bound binds). The current regime is **growth**, so
the mapping is the mirror image of the case one:
* `peak_decline`: **ρ < 0.927**; `plateau`: **ρ ∈ [0.927, 1.000)**; `continued_trend`:
  **ρ ∈ [1.000, 1.079)**; `reacceleration`: **ρ ≥ 1.079**.
* Level thresholds (278 × 0.927^k, 278, 278 × 1.079^k): `+1` **257.71 / 278.00 / 299.96**;
  `+2` **238.89 / 278.00 / 323.66**; `+3` **221.45 / 278.00 / 349.23**; `+4` **205.29 / 278.00 / 376.82**.
The death bands are 2.33× wider than the case bands in log terms, exactly as the measured volatilities
require.

**Derivation from the Numbers distribution (not from the median).** At `+2`, `+3` and `+4` each leg's 19
quantiles **is already a weekly rate**, so the mass below each level threshold is read off by linear
interpolation on the quantile ladder and **every path is classified**. At `+1` the leg is **8 days**, so
each quantile is converted to a weekly rate by the proportional factor **f₁ = 453/508 = 0.891732** for
cases and **f₁ = 264/292 = 0.904110** for deaths (the median leg's week-50 share). This is the one
approximation in the step — it assumes the Sunday share of the 8-day leg is the same on every path — and
it is declared as such; it is much smaller than last round's two-day weekend bridge (factors 0.791/0.785
in the round before) because only one of eight days is being removed.

*Cases `+1`* (weekly-equivalent ladder 348.67, 385.23, 410.20, 418.22, 424.46, 430.71, 436.95, 442.30,
447.65, 453.00, 458.35, 464.59, 470.83, 477.08, 484.21, 493.13, 502.05, 535.93, 598.35 at p = 0.05…0.95):
P(W < 432.70) = 0.30 + 0.05 × (432.70 − 430.71)/(436.95 − 430.71) = 0.30 + 0.05 × 1.99/6.24 = **0.3159**;
P(W < 447.00) = 0.40 + 0.05 × 4.70/5.35 = **0.4439**;
P(W < 461.75) = 0.55 + 0.05 × 3.40/6.24 = **0.5772**.
⇒ peak_decline **0.3159**, continued_trend 0.4439 − 0.3159 = **0.1280**, plateau 0.5772 − 0.4439 =
**0.1333**, reacceleration 1 − 0.5772 = **0.4228**. Rounded to **0.32 / 0.13 / 0.13 / 0.42** (sum 1.00).
*Cases `+2`*: P(<418.85) = 0.30 + 0.05 × 4.85/9 = **0.3269**; P(<447) = **0.5000** (447 is the median
exactly); P(<476.99) = 0.65 + 0.05 × 1.99/10 = **0.6600** ⇒ **0.33 / 0.17 / 0.16 / 0.34**.
*Cases `+3`*: P(<405.45) = 0.30 + 0.05 × 5.45/11 = **0.3248**; P(<447) = 0.50 + 0.05 × 6/11 = **0.5273**;
P(<492.73) = 0.70 + 0.05 × 2.73/15 = **0.7091** ⇒ **0.32 / 0.20 / 0.18 / 0.30**.
*Cases `+4`*: P(<392.47) = 0.30 + 0.05 × 4.47/13 = **0.3172**; P(<447) = 0.50 + 0.05 × 11/13 = **0.5423**;
P(<508.99) = 0.70 + 0.05 × 14.99/19 = **0.7394** ⇒ **0.32 / 0.22 / 0.20 / 0.26** (the continued_trend cell
is rounded down from 0.2251 so the four cells sum to exactly 1.00).
*Deaths `+1`* (weekly-equivalent ladder 191.67 … 398.71): P(<257.71) = 0.40 + 0.05 × 1.85/3.62 =
**0.4256**; P(<278) = 0.60 + 0.05 × 4.05/4.52 = **0.6448**; P(<299.96) = 0.80 + 0.05 × 2.51/8.14 =
**0.8154** ⇒ peak_decline **0.43**, plateau **0.22**, continued_trend **0.17**, reacceleration **0.18**.
*Deaths `+2`*: P(<238.89) = 0.25 + 0.05 × 2.89/6 = **0.2741**; P(<278) = 0.55 + 0.05 × 4/7 = **0.5786**;
P(<323.66) = 0.80 + 0.05 × 7.66/12 = **0.8319** ⇒ **0.27 / 0.31 / 0.25 / 0.17** (plateau rounded up from
0.3045 to close the sum).
*Deaths `+3`*: P(<221.45) = 0.20 + 0.05 × 3.45/8 = **0.2216**; P(<278) = 0.55 + 0.05 × 6/9 = **0.5833**;
P(<349.23) = 0.85 + 0.05 × 6.23/44 = **0.8571** ⇒ **0.22 / 0.36 / 0.28 / 0.14**.
*Deaths `+4`*: P(<205.29) = 0.15 + 0.05 × 8.29/11 = **0.1877**; P(<278) = 0.55 + 0.05 × 8/10 = **0.5900**;
P(<376.82) = 0.85 + 0.05 × 22.82/50 = **0.8728** ⇒ **0.19 / 0.40 / 0.28 / 0.13**.

**Reading the result.** For **cases**, `peak_decline` is essentially flat at **0.32–0.33** across all four
horizons and `reacceleration` falls from **0.42** at `+1` to **0.26** at `+4`, while `continued_trend`
climbs **0.13 → 0.22** and `plateau` **0.13 → 0.20**. The high outer-regime mass at `+1` is arithmetic,
not judgement: the bands are only ±3.3% wide while the adopted one-week σ is 9.5%, so a single week has
most of its mass outside a ±3.3% window, and because the median week-50 rate (453) sits **above** W(0) =
447 — the Haut-Uélé/Tshopo re-basing is worth +11 — more of that outer mass falls on the upside. As the
horizon lengthens the bands widen in level terms (±3.3%/week compounds to ±13.9% over four weeks) faster
than σ grows, so the inner regimes gain and `reacceleration` loses. **For deaths the picture is the near
mirror image**: `plateau` rises **0.22 → 0.40** and `peak_decline` falls **0.43 → 0.19**, because a
four-week sustained decline of −7.3%/week in deaths is very hard when cases are only drifting down at
−0.6%/week, whereas a *single* week below 257.7 is easy given a measured death log-sd of 0.1267.
`continued_trend` for deaths — continued growth of 0 to +7.9%/week — holds **0.17 → 0.28**: the model's
median death path eases from a one-week peak, so continued growth is a real but minority outcome.
**Taken together: for cases the mass is 0.49–0.58 on "flat or down" (continued_trend + peak_decline) at
every horizon; for deaths it is 0.59–0.65 on "flat or down" (plateau + peak_decline).** Probabilities are
point-in-time and need not be monotone; for cases `peak_decline` is flat at 0.32 throughout, which is the
arithmetic of a multiplicative threshold meeting a widening band.

## 5. Spillover (`forecasts/all/spread/2026-12-08.csv`)

**Event windows.** Both events are defined as occurring **after the information cutoff (2026-12-08) and by
`horizon_date`**, so the exposure windows are **5 / 12 / 19 / 26 days = 0.714 / 1.714 / 2.714 / 3.714
weeks** — identical to last round. Each neighbour is given a constant hazard λ of a first reported
importation, with cumulative P(+k) = 1 − exp(−λ × weeks), which is automatically non-decreasing.

**Evidence base at the anchor.**
* **No neighbour has reported a confirmed case since Uganda's last on 2026-06-21** — **167 case-free days**
  at the anchor and **170 at the cutoff**, with Uganda's outbreak declared over on 28 July 2026 and
  821 of 831 listed contacts having completed 21-day follow-up. **No new country record appeared in the
  repository this round.**
* **Exportation precedent in this outbreak**: Uganda (15 imported + 5 local, May–June), France (medevac,
  ended 24 June), Kenya (Nairobi; last confirmed case 19 October, `silent`), Nigeria (1 imported, Abuja,
  20 October, `silent`), Switzerland, United Kingdom and Germany (medevacs). **None is a land importation
  into a neighbour since June**, and the two African importations have both gone quiet for seven weeks.
* **DRC trajectory near each border (from §3.1/§3.5).** *Uganda-facing:* **Mahagi's second episode
  advanced to 1 December** (it was 4 November last round) — the one genuinely new Uganda-facing signal, in
  a health zone that WHO and Africa CDC have repeatedly named with Aru and Ariwara as the corridor linking
  the affected area to Uganda's West Nile region; **Mutwanga remains the country's hottest zone** (192
  cumulative cases, **10 new on 5 December**, active to 12-05) on the Kasindi axis; but **Ariwara has gone
  quiet since 24 November**, **Aru since 27 November**, **Kambala since 27 November**, Tchomia since
  29 October, and the component that feeds these zones has stopped growing (North Kivu 255 → 253) while
  the national path now declines. *South-Sudan-facing:* **Watsa active to 5 December with two community
  deaths confirmed that day, Isiro to 5 December, Wamba to 4 December**, plus Aru and Ariwara on the
  northern axis — and crucially **only 3 of Haut-Uélé's 13 laboratories were functional on 3 December**
  and the province printed 16 cases against a four-week mean of 27, so **the DRC-side signal on this
  border is measurably under-observed**: the reported fall there is a measurement artefact, which raises
  the true hazard relative to the reported one. *CAR-facing:* **Nord-Ubangi is 25 days without a confirmed
  case**; Bas-Uélé is **57 days silent** — but inside the window it recorded **18 unauthorised departures
  from isolation at Bondo and Dakwa (3 December)**, **a death alert at Koteli with no burial and no swab
  (4 December)** and **an armed incursion in Ango health zone (1–2 December)**: three dated detection gaps
  on the CAR border. *Republic-of-the-Congo-facing:* **Sud-Ubangi `ended` and 74 days without a positive
  case**, and back in the seven-province alert table on 1 December. *Rwanda-facing:* South Kivu remains
  `ended` since 29 May and **Kibirizi produced no second case after 22 November**, while North Kivu
  stopped growing — the Rwanda-facing argument that justified last round's increase has not been
  sustained. *Burundi-facing:* **no December movement event is recorded**; the newest entry in the
  repository's Burundi corridor record is still the 1 008-person repatriation of 26 November, through
  South Kivu crossings whose point-of-entry reporting completeness is the country's lowest (**56%**).
  *Tanzania-facing:* no affected province adjoins Tanzania and **no new interception is recorded** after
  the 24 November Makoro event. *Angola/Zambia:* no affected province within ~1 500 km.
* **Movement and control.** Record traveller volumes with high screening: **164 151 in Ituri on
  30 November (97% screened)**, 161 536 on 1 December (96%), 157 652 on 5 December (96.4%). The Ituri
  pillar's most recent positive case is still its **75th** (notified 24 November). Against this: **seven
  bodies were intercepted at Ituri's points of control on 3 December, notably at Ariwara/Ombayi and
  Mandima/Bela, linked to presumed ADF/NALU attacks and moved or transferred without immediate swabbing**;
  one body was secured at a morgue on 4 December with the swab still to be taken; and on 5 December
  **access was sometimes restricted or refused to investigation teams by certain security services**.
* **Preparedness (WHO, 18 October, unchanged at the cutoff).** DRC and Kenya Priority 1A; **Uganda, CAR,
  South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B**; Angola, Ethiopia, Tanzania, Zambia
  Priority 2. Higher preparedness raises the probability that an importation is *detected and reported*
  while lowering the probability that it seeds local transmission; both effects are applied below.

**Adopted `+4` importation probabilities and the implied hazards** (λ from 1 − exp(−3.714λ) = P(+4)):
**Uganda 0.340** (λ = 0.111878), **South Sudan 0.215** (0.065180), **CAR 0.190** (0.056737), **Rwanda
0.072** (0.020117), **Republic of the Congo 0.060** (0.016660), **Burundi 0.048** (0.013243), **Tanzania
0.020** (0.005440), **Zambia 0.009** (0.002434), **Angola 0.006** (0.001620). Worked example (Uganda):
ln(0.660) = −0.415515, /3.714 = −0.1118780 ⇒ `+1` = 1 − exp(−0.714 × 0.1118780) = 1 − exp(−0.0798809) =
**0.077**; `+2` = 1 − exp(−0.1917589) = **0.174**; `+3` = 1 − exp(−0.3036369) = **0.262**.
Changes from last round: **South Sudan 0.205 → 0.215** (+5%: Watsa, Isiro and Wamba all active to
4–5 December *while only 3 of Haut-Uélé's 13 laboratories worked on 3 December*, so the border province's
reported decline is a measurement artefact and the true hazard is higher than the printed one);
**CAR 0.185 → 0.190** (+3%: Nord-Ubangi and Bas-Uélé remain quiet, but 18 unauthorised departures from
isolation at Bondo and Dakwa, an unswabbed death alert at Koteli and an armed incursion in Ango are three
dated detection gaps on that border inside six days); **Uganda 0.345 → 0.340** (−1%: Mahagi advanced to
1 December and Mutwanga is still the hottest zone in the country, but Ariwara and Aru have both gone
quiet, North Kivu has stopped growing, the national path now declines and Uganda is 170 days case-free);
**Rwanda 0.080 → 0.072** (−10%: Kibirizi produced no second case and North Kivu's growth stopped — last
round's increase is reversed); **RoC 0.065 → 0.060** (−8%: Sud-Ubangi 74 days case-free and reporting);
**Burundi 0.050 → 0.048** (−4%: no December movement event recorded); **Tanzania 0.022 → 0.020** (−9%: no
new interception after 24 November); **Zambia 0.010 → 0.009** and **Angola 0.007 → 0.006** (token decay
with a flat-to-declining national path). The net effect is a **rotation within the eastern arc from the
Uganda/Rwanda axis towards the northern (South Sudan/CAR) axis**, driven less by where cases are than by
where the measurement has failed.

**Local transmission.** Conditional on a reported importation, local transmission requires unprotected
pre-detection exposure *and* enough remaining time for a secondary case to be confirmed. Of the
importation events in this outbreak, two produced detected local transmission (Uganda 5 local cases of 20;
Kenya secondary cases among already-quarantined contacts), giving a base conditional probability ≈ 0.33 —
but only in the limit of unlimited time. A horizon-dependent fraction of the cumulative importation
probability is therefore applied: **f(+1) = 0.20, f(+2) = 0.26, f(+3) = 0.31, f(+4) = 0.35**, times a
country modifier for detection/response capacity: **CAR and South Sudan ×1.25**, **RoC ×1.15**,
**Burundi ×1.05**, **Uganda and Tanzania ×0.95**, **Angola and Zambia ×0.90**, **Rwanda ×0.80**. Example
(Uganda `+4`): 0.340 × 0.35 × 0.95 = **0.113**. Uganda keeps a modifier just below 1 despite its very
strong contact tracing because it is the only neighbour with a demonstrated local chain in this outbreak.

**`ANY_NEIGHBOUR` — dependence assumption.** The nine neighbour events share common drivers (the size and
geographic breadth of DRC transmission, regional movement intensity, and the common WHO readiness
programme), so they are **positively dependent** and independence overstates P(≥1). I therefore use
**ANY = max_i p_i + 0.70 × (P_independent − max_i p_i)**, a 30% shrinkage toward the maximum, which
satisfies the required bounds by construction. Worked example (imported, `+4`): Π(1 − p_i) = 0.660 × 0.785
× 0.810 × 0.928 × 0.940 × 0.952 × 0.980 × 0.991 × 0.994 = **0.3363516**, so P_indep = **0.6636484**;
max = 0.340; ANY = 0.340 + 0.70 × 0.3236484 = **0.567**. Bounds: 0.340 ≤ 0.567 ≤ Σp_i = 0.960 ✓. The same
calculation gives **0.155 / 0.329 / 0.463 / 0.567** (imported) and **0.035 / 0.101 / 0.177 / 0.255**
(local).

**Drivers I could not assess:** no in-repo data on any neighbour's testing volume, alert rate or
laboratory capacity (Uganda's series stops at 28 July); no bilateral movement volumes for any border
except the DRC-side point-of-control totals quoted above; no repository statement on whether any neighbour
currently has suspected cases under investigation; **no outcome for the Tanzanian traveller intercepted at
Makoro on 24 November**, which is why it stays weighted as corridor evidence rather than as a near-miss
importation; **no swab result for any of the seven bodies intercepted at Ituri's control points on
3 December**, two of which were at a named Uganda-border crossing (Ariwara/Ombayi); and no regional
prioritisation newer than 18 October, so the readiness inputs are seven weeks old at the cutoff.

## 6. Underreporting (`forecasts/all/underreporting/2026-12-08.csv`) — nowcast at 2026-12-05

Share of **true** cases (by onset) and deaths (by date of death) up to the anchor that is **never**
reported as confirmed. Reports still pending belong to §7.

1. **Observed-vs-plausible CFR.** Reported 6 332/12 758 = **49.632%**. Taking death ascertainment **0.715**
   and a true CFR of **40%**: true deaths = 6 332/0.715 = **8 855.9**; true cases = 8 855.9/0.40 =
   **22 139.9**; case reporting rate = 12 758/22 139.9 = **0.5763**. At a true CFR of 38%: 23 305.1 ⇒
   **0.5474**; at 42%: 21 085.6 ⇒ **0.6051**. Central **0.547–0.605, midpoint 0.576**.
2. **The post-mortem share of confirmations jumped 32.7% → 40.3% — the decisive negative.** Living-case
   confirmations fell from **46.1 to 39.0 per day (−15.4%)** while post-mortem confirmations rose from
   **22.4 to 26.3 (+17.3%)**. A surveillance system in which two of every five confirmations are made on a
   corpse is not capturing the living, infectious pool.
3. **The sampling surplus has gone** — samples ÷ validated suspects **1.270 → 1.253 → 1.165 → 1.036**,
   with validated suspects up 9.6% and sample volume flat. A fourth consecutive fall. Mostly a delay
   channel (§7), but at 1.0 the margin for absorbing a surge has disappeared. Negative.
4. **Only 52.7% of validated suspects were transferred** to a transit or treatment centre on 1 December
   (280 of 531). Nearly half of validated suspects remain in the community while awaiting a result.
   Negative, and a new indicator this round.
5. **Alert effort rose sharply with perfect verification** — 4 245.8 → **5 193.5/day (+22.3%)**, **100%
   verification on every one of the six days**, seven provinces reporting on five of six days. Positive,
   and the strongest favourable signal of the round.
6. **Validated suspects rose 9.6%** (467.8 → 512.8/day) at a validation rate of 9.4–10.5%. Positive.
7. **Positivity fell on flat volume** — 13.29% → 12.29% on 3 189 samples against 3 250. On its own this is
   consistent with genuinely falling incidence rather than lost detection. Positive.
8. **Contact follow-up rate rose to 81.47%** from ~79.1%, with North Kivu's weakest day at 78.1% against
   67.8–73.9% all of last week. Positive on the rate.
9. **But the contact denominator collapsed** — **39 496 → 28 319 (−28%) in four days**, concentrated in
   **Ituri (17 568 → 6 756, −62%)** whose rate rose 84.4% → 93.3% on the shrunken list. The improvement in
   (8) is largely an artefact of (9). Net negative.
10. **Two named provincial collection/analysis failures** — **only 3 of Haut-Uélé's 13 laboratories
    functional (3 December)** and **Tshopo sampling 2 of 19 validated suspects with no post-mortem swab
    (4 December)**. Negative.
11. **Unauthorised departures from isolation** — **18 of 23 exits in Bas-Uélé on 3 December** were
    unauthorised departures after clinical improvement at Bondo and Dakwa. Suspects leaving before testing
    are cases that are never tested. Negative.
12. **North Kivu's burial swabbing is strong** — 69 of 74 burials swabbed (30 Nov), 58 of 66 (1 Dec),
    **75 of 78 (2 Dec)**, 74 burials for 80 alerts (3 Dec), **80 burials with two swab failures (5 Dec)**.
    Positive for death ascertainment in the province carrying 56.6% of cases.
13. **Ituri's burial swabbing deteriorated** — **14 of 60 burials secured and swabbed (1 Dec)**, **11
    bodies swabbed of 47 eligible burials with 19 failures, 23% (3 Dec)**, 45 of 70 burials (5 Dec), with
    a better day on 4 December (54 of 63 burials, 47 swabbed). Negative for death ascertainment.
14. **Seven bodies intercepted at Ituri's control points on 3 December were moved or transferred without
    immediate swabbing**, and one body secured at a morgue on 4 December still awaited its swab. A dated,
    named gap at precisely the places where cross-border movement is screened. Negative.
15. **A Bas-Uélé death alert at Koteli (4 December) produced no burial and no swab**, and Tshopo took no
    post-mortem swab that day. Negative.
16. **Geographic extent frozen** at **69 of 178 health zones (38.8%)** and **249 of 3 104 health areas
    (8.0%)** for a second week, with Kibirizi and Ariwara each producing no second case. No newly affected
    units are entering the denominator under-ascertained. Positive, reversing last round's negative.
17. **Point-of-entry detection at record volume** — **164 151 travellers in Ituri at 97% screened
    (30 November)**, 157 652 at 96.4% (5 December). But **no new positive point-of-entry case since the
    75th** (notified 24 November), and access was refused to investigation teams by some security services
    on 5 December. Net mildly positive.
18. **North Kivu's cumulative case fatality is 56.6–57.0%** against a national 49.4–49.6% and an Ituri
    47.3–47.4%, with INSP flagging the province explicitly in each daily report. A province detecting a
    large share of its cases at death will show a high CFR; this is as much an ascertainment signal as a
    severity one, and the province now carries 56.6% of national weekly cases. Negative for case
    ascertainment.
19. **A demotivated, partly unpaid workforce and four dated security incidents** — the Beni central office
    paralysed by a pay demonstration (30 Nov), September/October bonuses unpaid with "general
    demotivation" (5 Dec), attempted sabotage at Ngongolio (1 Dec), population flight from Mambunga and
    Vube (1 Dec), an armed incursion in Ango (1–2 Dec), the arrest of two treating physicians in Lubunga
    (5 Dec). Detection capacity is being degraded at the source. Negative, and new.
20. **The +314 Ituri death correction remains outside the series**, 36 bulletins old (check 6) — direct
    evidence that the routine death channel leaks.
21. **Pharmaceutical interventions take no ascertainment credit.** Vaccination reached **7 495 persons in
    North Kivu (3 December, including 954 contacts)** and **6 099 in Haut-Uélé (87% of 7 011
    pre-registered)**, but **stock ran down to four doses in North Kivu on 3 December and to zero in
    Haut-Uélé by 5 December** before a resupply. This affects **transmission** (§3.5), not case or death
    **detection**, within the window.

**Signals I could not assess:** no in-repo estimate of the paucisymptomatic fraction; no serosurvey; no
capture–recapture; no explicit onset-to-report delay distribution (bearing on §7); no denominator for
suspected cases never tested, since the suspected-case columns of the daily file are stale at 2026-08-04;
no WHO weekly testing total for weeks 47–49, so the per-test comparison rests on INSP daily laboratory
lines only; and **no WHO weekly situation report after number 27 (15 November)**, so there is no
independent assessment of national ascertainment for any of the three most recent weeks.

⇒ **DRC cases `reporting_rate` 0.570** (50% 0.483–0.653; 90% 0.354–0.762) ⇒ `underreporting_rate`
**0.430** (0.347–0.517; 0.238–0.646) and `underreporting_factor` **1.75** (1.53–2.07; 1.31–2.82).
**Cut from 0.585** on signals 2, 3, 4, 9, 10, 11, 18 and 19 — the post-mortem share of confirmations at
40.3% with living confirmations down 15.4%, the sampling surplus gone, 47% of validated suspects not
transferred, a contact list down 28% in four days, two provinces losing their collection/analysis
apparatus, 18 unauthorised departures from isolation, North Kivu's 57% provincial CFR, and a demotivated
workforce under security pressure. Held up by signals 5, 6, 7, 16 and 17, which are measured and
favourable (alerts +22.3% at 100% verification, validated suspects +9.6%, positivity down on flat volume,
extent frozen, record screened traveller volumes). The CFR triangulation independently centres on
**0.576** and the median is set just below it. The ladder is a **logit-normal** with
logit(0.570) = ln(1.325581) = **0.281852** and **σ = 0.52** (unchanged — the level of ascertainment is no
better identified than last round); the 90% legs are widened by hand from the logit-normal's 0.360/0.757
to **0.354/0.762** to carry the unmeasurable signals (9, 11, 14, 19).

**DRC deaths `reporting_rate` 0.715** (0.646–0.775; 0.531–0.852) ⇒ **0.285** (0.225–0.354; 0.148–0.469)
and factor **1.40** (1.29–1.55; 1.17–1.88). Ladder: logit(0.715) = ln(2.508772) = **0.919789**,
**σ = 0.47** (last round 0.46 — widened one notch because the metric's measured weekly volatility rose to
0.1267 and the death signal now diverges in sign from the case signal), 90% legs widened by hand from
0.537/0.845 to **0.531/0.852**. Cut only one notch from 0.725 — far less than cases — because the
death-side evidence is genuinely two-sided: **against**, Ituri's swabbing deterioration (14 of 60 burials
swabbed on 1 December; 11 of 47 eligible with 23% failures on 3 December), the seven unswabbed intercepted
bodies of 3 December, the unswabbed Koteli alert and Tshopo's zero post-mortem swabs on 4 December, and
the still-withheld **+314**; **for**, North Kivu's excellent and improving swabbing (75 of 78 bodies on
2 December; 80 burials with two failures on 5 December) in the province that now carries 56.6% of cases,
and the fact that the post-mortem channel produced **40.3% of all confirmations** — it is demonstrably
working.

Factor legs mirror correctly: 1/0.570 = **1.75** (median), 1/0.653 = **1.53** is the *lo50*,
1/0.483 = **2.07** the *hi50*, 1/0.762 = **1.31** the *lo90*, 1/0.354 = **2.82** the *hi90*; and for
deaths 1/0.715 = 1.40, 1/0.775 = 1.29, 1/0.646 = 1.55, 1/0.852 = 1.17, 1/0.531 = 1.88.

**Arithmetic closure.** Implied true CFR = (6 332/0.715)/(12 758/0.570) = 8 855.9/22 382.5 =
**39.566%** against the reported 49.632%; and 0.39566 × (0.715/0.570) = 0.39566 × 1.254386 =
**0.496305** ≈ the observed 0.49632 ✓ — the reported CFR is the true CFR times the death:case
ascertainment ratio. Last round the pair was 0.725/0.585 = 1.239316 with an implied true CFR of 39.686%;
this round the ascertainment ratio **widens to 1.254386** (because case ascertainment was again cut more
than death ascertainment) while the reported CFR rose 0.449 points, so the implied true CFR falls only to
**39.57%** — within **0.12 points** of last round and within 0.8 points of the figure that has now held
for six consecutive rounds.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast); had it applied, 3 525 persons
tested for 20 confirmed cases with 821 of 831 contacts completing follow-up would imply a reporting rate
near 0.90. **Kenya, Nigeria, Switzerland, the UK and Germany likewise emit no row** — none is a
land-border neighbour and none is the forecast country.

## 7. Late reporting for the 2026-12-06 cohort (`forecasts/all/future_underreporting/2026-12-08.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **30 November – 6 December 2026**, restricted to those that will *eventually* be reported as
confirmed. All three quantities are fractions **of that eventually-reported cohort**, which is what makes
the coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid. Basis unchanged
from previous rounds.

**Right-truncation as seen on 2026-12-08.** INSP dailies cover data dates through **5 December** (sitrep
N°205, published 6 December), and N°200–205 cover **six of the cohort's seven days without a gap**;
**6 December is entirely unobserved**. Last round all seven cohort days were observed. The binding
truncation for an onset-dated cohort remains the **onset-to-confirmation delay**, but the *observational*
component of the uncertainty is larger than last round, which is carried as **bands ~12% wider at week 0**
(deviation ladder scaled ×1.12 on last round's), not as a shift in the centre.

**Delay evidence available (and what is missing).**
* *The sampling surplus has gone:* samples ÷ validated suspects **1.036** against 1.165, 1.253 and 1.270.
  Validated suspects rose 9.6% while sample volume was flat, so suspects validated but not sampled within
  the day — by construction confirmed later — are now accumulating for the first time. **Slower.**
* *Only 52.7% of validated suspects were transferred* to a transit or treatment centre on 1 December
  (280 of 531). A suspect left in the community is sampled and confirmed later than one in a transit
  centre. **Slower.**
* *Two dated provincial collection/analysis failures:* **3 of Haut-Uélé's 13 laboratories functional on
  3 December**; **Tshopo sampled 2 of 19 validated suspects on 4 December** and took two swabs from
  13 death alerts on 5 December, "although all 14 samples requested that day for living and deceased
  suspects were collected". Both produce batchy arrivals in the following weeks rather than permanent
  loss. **Slower and batchier.**
* *The front of the cascade is complete and faster:* alerts **+22.3%**, **100% verification on every one
  of the six reported days**, all validated suspects investigated, seven provinces reporting on five of
  six days. **Faster.**
* *Analytical throughput was flat:* **531.5 samples per reported day against 541.7 (−1.9%)**, with a
  project dated 1 December to install three further laboratories in Ituri (Fataki, Bambu-Mine, Mangala) —
  a forward improvement, not one that acts inside this window. **Neutral.**
* *The composition effect reverses sign from last round:* **more confirmations are now made at death —
  158 community post-mortem confirmations against 392 case confirmations over 30 November – 5 December
  (40.3%)**, up from 32.7%. For that share the onset-to-confirmation delay is essentially the
  onset-to-death interval, which is **longer** than onset-to-care-seeking for the living, so a larger
  post-mortem share **lengthens** the case curve. Last round the share fell and shortened it. **Slower.**
* *A dragged, batchy backfill channel is still documented on the death side* — the **29 October Ituri
  harmonisation of 314 deaths, printed 30 October and withdrawn 31 October**, still outside the series
  36 bulletins later.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curves below are structural constructions anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and are flagged as the largest
  single judgement in this deliverable.

**Case delay curve adopted — slowed to a median of 4.95 days** (last round 4.65): four slowing channels
(the surplus gone, 47% of suspects untransferred, two provincial collection failures, and a post-mortem
share that is now 40.3%) against one speeding channel (alerts/verification at the front).
F(0)=0.026, F(1)=0.080, F(2)=0.165, F(3)=0.281, F(4)=0.400, F(5)=0.518, F(6)=0.618, F(13)=0.936,
F(20)=0.978, F(27)=0.991, F(34)=0.996. Averaging over the seven onset days (onset on day *j* has 6 − *j*
days available at the week's end):
share confirmed by **2026-12-06** = (0.618+0.518+0.400+0.281+0.165+0.080+0.026)/7 = 2.088/7 = **0.298**
⇒ `unreported_this_week` = **0.702**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.318/7 = 0.0454286/day) gives 0.6634, 0.7089, 0.7543, 0.7997, 0.8451, 0.8906, 0.9360, mean
5.5980/7 = **0.800**. By `+2` (14–20 days, step 0.006) the mean is F(17) = **0.960**; by `+3` (21–27, step
0.0018571) it is F(24) = **0.985**; by `+4` (28–34, step 0.00071429) it is F(31) = **0.994**.
⇒ `still_unreported_fraction` **0.200 / 0.040 / 0.015 / 0.006** and `late_report_fraction`
**0.502 / 0.160 / 0.025 / 0.009**.
Identity on the median scenario: 0.502 + 0.160 + 0.025 + 0.009 + 0.006 = **0.702** ✓

**Death delay curve adopted — worsened this round.** Deaths are dated by date of death and the cohort's
six observed days split **36.8% facility / 63.2% community** (the 250 confirmed deaths of 30 November –
5 December: 92 in treatment centres, 158 community post-mortem), against 37.2%/62.8% last round. A
facility death is a death in an already-confirmed patient and enters the same day's bulletin (facility
F(0) ≈ 0.86, F(1) ≈ 0.95, F(2) ≈ 0.975, F(3) ≈ 0.99, F(4) ≈ 0.995, F(5) ≈ 0.998, F(6) ≈ 1.00); a community
death requires a post-mortem swab and a result (community F(0) ≈ 0.25, F(1) ≈ 0.58, F(2) ≈ 0.80,
F(3) ≈ 0.876, F(4) ≈ 0.916, F(5) ≈ 0.941, F(6) ≈ 0.954 — the same two component curves as previous rounds,
re-blended at the new weights). Blending at 0.368/0.632: F(0)=0.47448, F(1)=0.71616, F(2)=0.86440,
F(3)=0.917952, F(4)=0.945072, F(5)=0.961976, F(6)=0.970928 ⇒ same-week share = 5.850968/7 = **0.836**,
trimmed to **0.808** for **Ituri's swabbing deterioration** (14 of 60 burials swabbed on 1 December; 11 of
47 eligible with 19 failures on 3 December; 45 of 70 on 5 December), the **seven unswabbed bodies
intercepted at Ituri's control points on 3 December**, the **unswabbed Koteli death alert and Tshopo's
zero post-mortem swabs on 4 December**, **Haut-Uélé's 3-of-13 laboratories**, and the **withheld +314**
⇒ `unreported_this_week` = **0.192** (last round 0.182 — a deterioration, driven by Ituri's swabbing and
by one cohort day being unobserved, partly offset by North Kivu's excellent swabbing).
The residual decays with the same batchy shape as previous rounds, slightly slowed (residual ratios
**0.300 / 0.152 / 0.082 / 0.042** of the week-0 residual against 0.297/0.149/0.080/0.040), giving
`still_unreported_fraction` **0.058 / 0.029 / 0.016 / 0.008** and `late_report_fraction`
**0.134 / 0.029 / 0.013 / 0.008**; cumulative reported shares **0.808, 0.942, 0.971, 0.984, 0.992**.
Identity: 0.134 + 0.029 + 0.013 + 0.008 + 0.008 = **0.192** ✓

**Why deaths are much less truncated than cases, and why both worsened this round:** the death cohort is
indexed by an event that is itself the detection trigger for nearly two-thirds of it and that occurs
inside a treatment centre for the rest, whereas the case cohort is indexed by an event (onset) that
precedes every step of the detection cascade. Cases moved **0.681 → 0.702** because the sampling surplus
disappeared, half the validated suspects were not transferred, two provinces lost their collection
apparatus, and a larger post-mortem share mechanically lengthens the curve; deaths moved **0.182 → 0.192**
because Ituri's swabbing deteriorated and one cohort day is unobserved.

**Intervals.** Quantiles are built from 19 scenarios indexed by delay-curve speed (median **3.6 days** at
the fast end, **7.6 days** at the slow end) with a second, orthogonal driver for tail shape — fast
laboratory catch-up (evidenced by 100% verification on all six days, alerts +22.3%, and the dated project
to install three further Ituri laboratories) against a dragged batch backlog (evidenced by the 1.036
samples-to-suspects ratio, Haut-Uélé's 3 of 13 laboratories, Tshopo's 2 of 19 sampled suspects, the 47% of
validated suspects not transferred, and the 314-death harmonisation printed and withdrawn within
24 hours). The resulting deviation ladder has the same **shape** as last round's scenario-derived ladder —
the scenario structure and the two drivers are unchanged — **re-centred on the new medians and scaled
×1.12 at every level** because one of the seven cohort days is unobserved against none last round; this
shape-transfer-with-rescaling is stated explicitly as the construction, and every required monotonicity
property is verified directly below rather than assumed. Because the map from scenario to *incremental*
`late_report_fraction` is non-monotone (a slower curve both delays and flattens the arrivals), the
identities hold exactly on each scenario but only approximately at the quantile level, as the
specification allows. Note that `late_report_+1` is **narrowly banded** (cases 0.415–0.610) because it is
hump-shaped in the scenario driver: a fast curve leaves less to arrive in `+1` because more already
arrived in week 0, and a slow curve leaves less because it has not yet arrived.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
0.406 ≥ 0.163 ≥ 0.071 ≥ 0.032; cases hi50 0.241 ≥ 0.062 ≥ 0.025 ≥ 0.010; cases median
0.200 ≥ 0.040 ≥ 0.015 ≥ 0.006; cases lo50 0.168 ≥ 0.031 ≥ 0.012 ≥ 0.004; cases lo90
0.098 ≥ 0.018 ≥ 0.007 ≥ 0.003; deaths hi90 0.168 ≥ 0.105 ≥ 0.065 ≥ 0.040; deaths hi50
0.078 ≥ 0.044 ≥ 0.026 ≥ 0.014; deaths median 0.058 ≥ 0.029 ≥ 0.016 ≥ 0.008; deaths lo50
0.048 ≥ 0.023 ≥ 0.013 ≥ 0.006; deaths lo90 0.023 ≥ 0.011 ≥ 0.006 ≥ 0.002) and never exceeds
`unreported_this_week` at the same level (the tightest case comparison is cases hi90 0.406 ≤ 0.813 and the
tightest overall is cases lo90 0.098 ≤ 0.587; for deaths hi90 0.168 ≤ 0.366). All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
   as the Numbers file: at `+2`–`+4` each of the 19 leg quantiles **is** a weekly rate, and at `+1` each
   is converted to a weekly rate by the single proportional factor f₁ (0.891732 for cases, 0.904110 for
   deaths) before the mass below each level threshold is interpolated, so **every path is classified**,
   not the median (§4 shows the full `+1…+4` arithmetic for both metrics). **Changed from last round:**
   W(0) moves 480 → **447** (cases) and 250 → **278** (deaths); the case ρ-bands are **re-centred on a
   shallow decline** (`continued_trend` becomes [0.968, 1.000) and `plateau` [1.000, 1.033) — the mirror
   image of last round's growth-centred split), while the death ρ-bands stay growth-centred
   ([1.000, 1.079)) because the death metric is the one that is growing. Both metrics' half-widths come
   from one explicit rule applied to each metric's own measured weekly log-sd (cases 0.0543, deaths
   0.1267). The median case path's weekly ratios (1.0134, 0.9868, 0.9866, 0.9887; Rt ≈ 0.99) straddle the
   `continued_trend`/`plateau` boundary, which is why those two regimes end up close in mass at every
   horizon; the median death path's ratios (0.950, 0.980, 0.985, 0.983 as sustained ρ) sit inside
   `plateau`, which is why `plateau` is modal for deaths at `+2`–`+4`.
**2. Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
them only through *changes* in reporting over the window. **I assume ascertainment is stable from
6 December to 3 January**, at the §6 pair (cases **0.570**, deaths **0.715**). The assumption is weaker
than usual and is stated as such: the samples-to-validated-suspects ratio has now fallen four weeks
running (1.270 → 1.253 → 1.165 → 1.036) and the post-mortem share of confirmations jumped 32.7% → 40.3%,
so case ascertainment is more likely drifting **down** than up — which would mean the reported counts
overstate the true decline, and is one reason the case bands are not narrowed despite a flatter central
path. Crucially, the §6 **downgrade** of case ascertainment and the §3.5 **refusal to extrapolate the
week-49 fall** are the *same* observation seen twice: a falling reported case count whose entire decline
sits in the living-case channel means both that reported incidence fell and that detection of the living
lost ground, so the true curve is flatter than the reported one.

The reported death-to-case relationship is kept consistent with the different ascertainment of the two
metrics. The implied true CFR is **39.566%** and the reported CFR is exactly
0.39566 × (0.715/0.570) = **49.63%**, matching the anchor. The forecast cumulative CFR at `+4` is
**50.82%**, which would require the ascertainment ratio to drift from 1.254386 to
0.50823/0.39566 = **1.2845**, i.e. **+2.4%** over four weeks. I explicitly do **not** attribute that to an
ascertainment change: it is the arithmetic of a forward *lagged* death:case ratio of 0.59 sitting well
above the cumulative stock ratio of 0.496, which in turn is driven by two measured, documented facts —
North Kivu's rise to **56.6%** of weekly cases at a provincial case fatality of **56.8%** against Ituri's
47.3%, and a post-mortem share of confirmations of **40.3%**. Death bands stay wider than case bands
(σ 0.130 vs 0.095 at `+1`, 0.268 vs 0.220 at `+4`, matching the measured 2.33× volatility ratio) and
**skewed upward** (hi80 ×1.06, hi90 ×1.20 against ×1.04/×1.12 for cases), justified by the single dated
quantity, the withheld **+314**.

**3. Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
never arrive, §7 the delay among those that do. The implied share of the **cohort's true** cases reported
by `+k` is `reporting_rate × (1 − still_unreported_+k)`:

* cases 0.570 × (0.800, 0.960, 0.985, 0.994) = **0.456 / 0.547 / 0.562 / 0.567**, converging on the §6
  asymptote **0.570**;
* deaths 0.715 × (0.942, 0.971, 0.984, 0.992) = **0.674 / 0.694 / 0.704 / 0.709**, converging on
  **0.715**.

At the cohort week's end the cohort stands at 0.570 × 0.298 = **0.170** of true cases and
0.715 × 0.808 = **0.578** of true deaths already reported. All are plausible and nothing exceeds its
asymptote: the case figure at `+1` (0.456) is below the stock-wide rate of 0.570 because a one-week-old
cohort is still filling in, and the gap closes to 0.003 by `+4`. Both numbers fell slightly from last
round (0.477 → 0.456 at `+1` for cases; 0.686 → 0.674 for deaths), which is the joint consequence of
cutting both reporting rates and slowing both delay curves — the two deliverables moved in the same
direction because they are driven by the same evidence (the sampling surplus, the untransferred suspects,
the two provincial collection failures and Ituri's swabbing).

**4. Late reporting ↔ numbers.** Late reports arriving inside the horizon intervals are part of the
reported counts in §3.1. §7's `late_report_fraction` of **0.502** says that roughly half of the
30 November – 6 December cohort's eventual confirmations print inside the `+1` leg as ordinary backfill,
which is already the dominant part of that leg's 508. **This round, unlike last, no separate one-off
backlog term is added at `+1`.** Instead the same evidence that slows the §7 case curve from 4.65 to
4.95 days — the samples-to-suspects ratio at **1.036**, **3 of Haut-Uélé's 13 laboratories functional on
3 December**, **Tshopo sampling 2 of 19 validated suspects on 4 December**, and **47.3% of validated
suspects not transferred on 1 December** — is carried in §3.5 as the **Haut-Uélé and Tshopo re-basings
(16 → 24 and 1 → 4, +11/week)**, applied in *every* week rather than only at `+1`, because the cause is a
standing capacity constraint rather than a one-off stock. The two deliverables therefore carry one
assumption, not two: §7 says this cohort is more truncated than last week's, and §3.5 says the
corresponding catch-up prints steadily across weeks 50–53 rather than in a single burst. Adding a
`+1`-only allowance on top of the re-basing would double-count the same evidence, which is exactly the
error that contributed to last round's `+1` overshoot.

The recent dip (480 → 447) is read in light of §7 in both directions. Because the §7 case curve was
**slowed**, part of week 49's apparent fall is week-49 onsets that have not yet printed and will land in
week 50 — which is one reason the median `+1` weekly rate (453) is set **above** W(0) = 447 rather than
on the −6.9% one-week path. But §3.2 bounds how much of the dip can be truncation: a truncation-driven
dip would show a *rising* ratio of samples to confirmations with validated suspects queueing, and the
sample count was flat while positivity fell, so most of the fall is real.

**5. Spillover ↔ the rest.** The spillover file uses the **same anchor (2026-12-05)**, the same horizon
dates and the same hotspot read. The §3.5 component model feeds each neighbour directly:

* the **Nord-Kivu +1%/week** component (down from +7% last round) is why **Rwanda falls 0.080 → 0.072**
  — Kibirizi, the zone that extended the province southward, produced no second case after 22 November —
  and is half the reason **Uganda is trimmed 0.345 → 0.340** despite Mutwanga remaining the country's
  hottest zone (192 cumulative cases, 10 new on 5 December) on the Kasindi axis;
* the **Ituri −5%/week** component pulls the Uganda-facing hazard down further, and this round its border
  zones largely agree: **Ariwara silent since 24 November, Aru since 27 November, Kambala since
  27 November**. The one offset is **Mahagi, whose second episode advanced to 1 December**, which is why
  Uganda is trimmed by only 1% rather than cut sharply;
* the **Haut-Uélé re-based-to-24** component is the single clearest case of §3.5 and §5 sharing one
  judgement: the province's printed 16 is treated in §3.5 as *suppressed* because **only 3 of its 13
  laboratories were functional on 3 December**, and §5 draws the matching spillover conclusion — the
  DRC-side signal on the South Sudan border is under-measured, so **South Sudan rises 0.205 → 0.215** even
  though its facing province's *reported* count fell. Watsa (12-05, with two community deaths confirmed
  that day), Isiro (12-05) and Wamba (12-04) are all active;
* the **Bas-Uélé + Ubangis ≈ 1** component, with Nord-Ubangi 25 days case-free and Bas-Uélé 57 days
  silent, would on its own argue for cutting **CAR**; it is instead raised **0.185 → 0.190** because the
  same province recorded three dated detection gaps inside six days (**18 unauthorised departures from
  isolation at Bondo and Dakwa on 3 December**, **an unswabbed death alert at Koteli on 4 December**, and
  **an armed incursion in Ango health zone on 1–2 December**) — the same §6 signals 11, 15 and 19;
* **Sud-Ubangi's 74 case-free days** give **RoC 0.065 → 0.060**; the absence of any December movement
  event in the Burundi corridor record gives **Burundi 0.050 → 0.048**; the absence of any new
  interception after 24 November gives **Tanzania 0.022 → 0.020**; **Tshopo's small re-based level** is
  interior and bears on no neighbour.

The §4 regime mass feeds the spillover level quantitatively as well as qualitatively. For **cases**,
`continued_trend` + `peak_decline` carries **0.45 / 0.50 / 0.52 / 0.54** across `+1`–`+4` — i.e. slightly
more than half the mass on "flat or declining" at every horizon, against 0.36–0.48 on growth. That is the
first round since September in which the balance tips to the downside, and it is why the eastern arc is
**held or trimmed** rather than raised, reversing last round's across-the-board increases. The exceptions
(South Sudan, CAR) are raised on **measurement failure**, not on transmission: both borders face provinces
whose detection apparatus demonstrably broke inside the window, and §6's cut to the case reporting rate
(0.585 → 0.570) is the same judgement expressed as a nowcast. Conversely, the **death** metric's regime
mass (0.59–0.65 on flat-or-down) is *not* used to raise any hazard, because an importation event is
triggered by an infectious traveller, not by a death.

## 9. Self-check

* **Files written** (first run for this date; none overwrites a previous round):
  `forecasts/all/numbers/2026-12-08.csv` (**16** rows), `forecasts/all/turning_points/2026-12-08.csv`
  (**40**), `forecasts/all/spread/2026-12-08.csv` (**80**), `forecasts/all/underreporting/2026-12-08.csv`
  (**6**), `forecasts/all/future_underreporting/2026-12-08.csv` (**18**). Headers match the specification
  exactly in all five.
* **Shared frame identical everywhere:** `forecast_date` 2026-12-08; `anchor_date` 2026-12-05;
  `days_from_anchor` 8 / 15 / 22 / 29; `horizon_date` 2026-12-13 / 2026-12-20 / 2026-12-27 / 2027-01-03;
  `current_week_ending` 2026-12-06 with `horizon_week_ending` = the same four dates; `country` = `DRC`;
  `source_countries` = `DRC`.
* **Numbers:** interval ladders ascending at every one of the 16 rows; cumulative ≥ anchor (minimum
  13 149 > 12 758 for cases; 6 544 > 6 332 for deaths) and non-decreasing across horizons at every
  quantile (e.g. cases lo90 13 149 ≤ 13 466 ≤ 13 759 ≤ 14 032; cases hi90 13 429 ≤ 14 075 ≤ 14 761 ≤
  15 486; deaths lo90 6 544 ≤ 6 721 ≤ 6 884 ≤ 7 035; deaths hi90 6 773 ≤ 7 218 ≤ 7 698 ≤ 8 207);
  `+1` cumulative = anchor + `+1` new at **every** quantile by construction (12 758 + 391 = 13 149 …
  12 758 + 671 = 13 429 for cases; 6 332 + 212 = 6 544 … 6 332 + 441 = 6 773 for deaths); all values are
  non-negative integers.
* **Turning points:** 40 rows. `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` at all eight metric × horizon cells
  — cases: 0.13 + 0.87, 0.17 + 0.83, 0.20 + 0.80, 0.22 + 0.78, with 0.13 + 0.32 + 0.42 = 0.87,
  0.16 + 0.33 + 0.34 = 0.83, 0.18 + 0.32 + 0.30 = 0.80, 0.20 + 0.32 + 0.26 = 0.78; deaths:
  0.17 + 0.83, 0.25 + 0.75, 0.28 + 0.72, 0.28 + 0.72, with 0.22 + 0.43 + 0.18 = 0.83,
  0.31 + 0.27 + 0.17 = 0.75, 0.36 + 0.22 + 0.14 = 0.72, 0.40 + 0.19 + 0.13 = 0.72. Regimes are defined on
  **new** cases and **new** deaths, never on the cumulative series; each metric uses its own series, its
  own W(0) and its own measured weekly volatility; probabilities are read from the Numbers distribution by
  interpolation over all 19 quantiles and are non-monotone where the arithmetic makes them so (cases
  `peak_decline` 0.32 → 0.33 → 0.32 → 0.32; deaths `continued_trend` 0.17 → 0.25 → 0.28 → 0.28).
* **Spillover:** 80 rows (9 neighbours + `ANY_NEIGHBOUR`, each 2 events × 4 horizons). Non-decreasing
  across `+1`–`+4` for all 20 series; `local_transmission ≤ imported_case` everywhere (tightest: Uganda
  `+4` 0.113 ≤ 0.340; CAR `+4` 0.083 ≤ 0.190); `ANY_NEIGHBOUR` within
  `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` at all eight cells — imported `+1` 0.077 ≤ 0.155 ≤ 0.204,
  `+2` 0.174 ≤ 0.329 ≤ 0.473, `+3` 0.262 ≤ 0.463 ≤ 0.725, `+4` 0.340 ≤ 0.567 ≤ 0.960; local
  `+1` 0.015 ≤ 0.035 ≤ 0.044, `+2` 0.043 ≤ 0.101 ≤ 0.132, `+3` 0.077 ≤ 0.177 ≤ 0.242,
  `+4` 0.113 ≤ 0.255 ≤ 0.364. Probabilities to 3 decimal places.
* **Underreporting:** 6 rows, no horizon columns. `underreporting_rate` = 1 − `reporting_rate` and
  `underreporting_factor` = 1/`reporting_rate` with bounds swapped, verified at the median and at
  lo90/hi90 for both metrics (cases: 1 − 0.762 = 0.238 and 1/0.762 = 1.31 at lo90; 1 − 0.354 = 0.646 and
  1/0.354 = 2.82 at hi90; deaths: 1 − 0.852 = 0.148 and 1/0.852 = 1.17; 1 − 0.531 = 0.469 and
  1/0.531 = 1.88). All three ladders ascend; `reporting_rate` ∈ (0, 1]; rates to 3 dp, factor to 2 dp.
* **Late reporting:** 18 rows (9 per metric). Medians satisfy both identities (cases
  0.502 + 0.160 + 0.025 + 0.009 + 0.006 = 0.702; deaths 0.134 + 0.029 + 0.013 + 0.008 + 0.008 = 0.192);
  `still_unreported_fraction` is non-increasing in *k* at every quantile level and never exceeds
  `unreported_this_week` at the same level (verified level by level in §7); all fractions lie in [0, 1]
  and are given to 3 dp; `horizon` = 0 for `unreported_this_week` and `+1`–`+4` for the other two.
* **Step-4 relationships:** all five hold as documented in §8 items 1–5 above, with the one declared
  approximation being the proportional 8-day-to-weekly conversion at `+1` in the turning-point step
  (f₁ = 0.891732 cases, 0.904110 deaths), which assumes the unobserved Sunday takes the same share of the
  leg on every path.
* **Traceability:** every current-outbreak figure in the main file traces to a repository file named in
  its §1, and every CSV value traces to the arithmetic shown in §3.5–§3.7 (Numbers), §4 (turning points),
  §5 (spillover), §6 (underreporting) or §7 (late reporting).
* **Safety boundary:** only population-level surveillance quantities, published epidemiological summaries
  and forecasting method are used; no laboratory, diagnostic, sample-handling, sequencing, clinical,
  dosing, product-selection, trial-design or protocol detail appears anywhere in this forecast set.
