# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-12-01

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file listed
in §1 and every parameter is derived by hand with the arithmetic shown. `forecasts/all/*/2026-11-24.csv`
and `reasoning/2026-11-24_all-forecast.md` are the previous round and are **scored** (§3.4), not copied.
There is no `prior_forecasts/` mount this session.

**Headline this round — the decline is over; the epidemic has turned up, and it is a North Kivu epidemic
now.** Week 48 (23–29 November) closes **fully observed** at **480 confirmed cases and 250 confirmed
deaths**, after week 47's realised **454/239** — two consecutive weekly rises (**+2.7%**, then **+5.7%**)
and the highest weekly case count since week 43. Last round's nowcast for week 47 (445) was 9 cases low and
its headline was that the decline had *stalled*; the stall has now become a rise. The artifact test is
unusually clean and points the same way: **national laboratory volume fell 13.4%** (4 239 → 3 669 samples,
605.6 → 524.1 per day) while **positivity rose 22% relative, 10.71% → 13.08%**. Fewer tests, more
positives — the rise cannot be a testing artefact. Internally the rotation flagged last round has
completed: **Ituri fell again, 199 → 185** (four-week log-linear fit **−7.43%/week**) while **North Kivu
rose 227 → 255** (four-week fit **+11.80%/week**) and now carries **53.1%** of national weekly cases, and
**North Kivu's positivity on new samples jumped from 2.7–4% a week ago to 12–22%** — the province is now
finding infection among living suspects, not only at death. Geographic extent resumed expansion:
**69 of 178 health zones (38.8%)** and **249 of 3 104 health areas (8.0%)** after **Kibirizi (North Kivu)
was newly affected on 22 November** and **Ariwara (Ituri, a named cross-border risk zone) reactivated on
23 November** after 98 silent days. Detection effort is flat to down — alerts 4 095 → 4 138/day (+1.1%),
validated suspects **483.4 → 449.9/day (−6.9%)**, contact follow-up **~81% → 79.1%** with North Kivu at
**67.8–73.9%** all week — and **North Kivu transmitted no alert data at all on 28 November**. Against this,
the one large, dated, favourable change is **vaccination scale-up across four provinces** (North Kivu
4 828 → **6 800**, with a fresh **2 000-dose supply**; Ituri **4 819** by 22 November against 10 persons on
17 November; Haut-Uélé **5 474**, 86% coverage; Tshopo **15 964**, 106.7% coverage), which is taken into the
median as damping, not as decline. The Rt-proxy envelope moves to **0.97–1.12, centre ≈ 1.035** (last round
0.93–1.02, centre 0.965); median weekly cases are set on a **+1.9%/week** path (485 / 494 / 504 / 518, with
a +8 backlog allowance at `+1`), implied **Rt ≈ 1.04**. On spillover the eastern arc rises further —
**Uganda 0.305 → 0.345** on Ariwara's reactivation plus Aru active to 27 November and Mutwanga to
29 November in a *growing* province; **South Sudan 0.190 → 0.205** on Watsa/Wamba active to 28 November and
a **symptomatic Tanzanian traveller intercepted at the Makoro point of control (Ramba/Dungu) on
24 November**; **Rwanda 0.070 → 0.080** because Kibirizi extends North Kivu transmission southward; and
**CAR 0.195 → 0.185** and **RoC 0.072 → 0.065** as the north-western provinces stay quiet.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/suspects-in-isolation, 2026-05-14 → **2026-11-29**. New rows since last round: 11-21 **11 821 / 5 810**, 11-22 **11 886 / 5 832**, 11-23 **11 955 / 5 867**, 11-24 **12 021 / 5 904**, 11-25 **12 089 / 5 943**, 11-26 **12 176 / 5 978**, 11-27 **12 254 / 6 025**, 11-28 **12 318 / 6 056**, 11-29 **12 366 / 6 082** (recoveries 3 421; suspects in isolation 1 194). Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** ⇒ **161 case-free days at the anchor**, 163 at the cutoff |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots (2026-07-21, 2026-07-28): 20 confirmed, 2 deaths, **15 imported + 5 local**, 831 contacts listed and 821 completing 21-day follow-up, 3 525 persons tested. The only data-anchored local:imported ratio available |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1255–1261, `last_confirmed_case_date` **2026-11-29**, `active`; report history runs to a 2026-11-30 INSP file for data date 29 November): sitreps **N°191–N°199** for reporting days 21–29 November with per-province splits (table in §3.1). Health-zone/province records: **Ituri** (l. 2513) `active` 11-29; **North Kivu** (l. 7507) `active` 11-29; **Haut-Uélé** (l. 21529) `active` 11-28; **Tshopo** (l. 22250) `active` 11-29; **Nord Ubangi** (l. 27400) `active`, last case **11-10**; **Bas Uélé** (l. 25779) **`silent` since 10-09**; **Sud Ubangi** (l. 26991) **`ended` 09-22**; **South Kivu** (l. 11473) `ended` 05-29. Border-adjacent zones: **Aru** (l. 12129) `active` **2026-11-27**; **Ariwara** (l. 27903) **`active`, first case 2026-11-23, last 2026-11-24 — reactivated after its previous episode ended 17 August**; **Mahagi** (l. 27620) `active` 11-04; **Tchomia** (l. 17423) `active` 10-29; **Kambala** (l. 27856) `active` 11-27; **Mutwanga** (l. 26582) `active` **11-29**; **Watsa** (l. 27824) `active` **11-28**; **Wamba** (l. 20681) `active` **11-28**; **Isiro** (l. 24139) `active` 11-19; **Dungu** (l. 27111) `ended` 09-18; **Kibirizi (North Kivu)** (l. 27877) **`active`, first and last case 2026-11-22 — the newly affected 69th health zone**; Beni/Oicha/Butembo/Kyondo/Masereka/Kalunguta `active` to 11-29, Katwa/Musienene 11-28, Vuhovi 11-27, Lubero 11-26. Geographic extent **69 of 178 health zones (38.8%) and 249 of 3 104 health areas (8.0%)**. Country records: **Uganda** (l. 5639) **`ended` 2026-06-21**; **Kenya** (l. 27216) `silent`, last case 19 October; **Nigeria** (l. 27515) `silent`, 20 October; **France** `ended`; **Switzerland** (l. 27709), **United Kingdom** (l. 27730), **Germany** (l. 24379) `active` medevac records. **No record exists for any other neighbour**; the country set is unchanged from last round |
| `data/npi-summaries/npi_summary.json` | **Laboratory record (l. 4786)** — national samples analysed / positives: 21 Nov **752/59 (7.8%)**, 22 Nov **310/65 (17.1%)**, 23 Nov **505/69 (13.6%)**, 24 Nov **514/66 (12.4%)**, 25 Nov **369/68 (13.5%)**, 26 Nov **750/87 (10.9%)**, 27 Nov **566/78 (12.1%)**, 28 Nov **546/64 (11.7%)**, 29 Nov **419/48 (11.4%)**. Provincial detail: North Kivu new-sample positivity **12% (22 Nov), 13% (24), 14% (25), 14% (26), 14.3% (27), 22% (28), 13% (29)** with re-samples 15–45% and death samples 24–34%; Ituri new-sample positivity **9.4% (23), 19.6% (24), 18.1% (26), 17.9% (28), 15.1% (29)**; **Ituri laboratories 14 of 15 functional on 24 Nov (Nizi disrupted), 13 of 15 on 25 Nov (Nizi and Lita suspended for insecurity), 15 of 15 (100%) on 28 Nov**; **65 Ituri samples under analysis on 27 Nov and 44 pending on 29 Nov (193 received, 149 tested)**; Haut-Uélé **56 samples spread over three laboratories covering 23% of its health zones (28 Nov)**. **Alert record (l. 1133)** — 21 Nov **2 931 alerts, 100% verified, 360 validated (12.3%)**; 22 Nov **3 580 / 433 (12.1%)**; 23 Nov **4 739 / 562 (11.9%)**; 24 Nov **3 629 / 446 (12.3%)**; 25 Nov **4 844 / 489 (10.1%)**; 26 Nov **5 004 / 518 (10.4%)**; 27 Nov **4 879 / 529 (10.8%)**; 28 Nov **2 380 / 263 (11.1%) in only SIX provinces — North Kivu transmitted no alert data**; 29 Nov **3 492 / 342 (9.8%)** in seven provinces. **Contact record (l. 2485)** — follow-up 23 Nov **77.6%**, 24 Nov **85.1%**, 25 Nov **82.1%**, 26 Nov **79.2%**, 27 Nov **77.6%**, 28 Nov **74.4%**, 29 Nov **77.8%** (22 Nov 75.7%). **Hospitalisation (l. 7385)** — national isolation **1 092 (24 Nov)** and **1 160 (27 Nov)**, matching the series column; North Kivu **601 patients at 72.4% occupancy (24 Nov) with 225 patients (5 confirmed + 220 suspected) outside the treatment and transit network**, **607 at 67.6% (27 Nov)**, **681 (28 Nov)**, **699 (29 Nov, 185 confirmed + 514 suspected, 30 critical)**; Ituri **369 (28 Nov) and 367 (29 Nov) at 34% bed occupancy**; Haut-Uélé 74 (28 Nov, 41%) and 53 (29 Nov, 43%); Bas-Uélé **51 then 47 suspected patients in isolation with no confirmed case**. **Safe burials (l. 3658 Ituri, l. 17661 North Kivu, l. 23810 Tshopo)** — Ituri 56 of 78 burials with 51 of 73 swabs (21 Nov), 51 of 83 with 42 swabbed and 11 securing failures (23 Nov), 48 of 74 with 9 bodies swabbed and 17 securing failures (25 Nov), **62 of 76 with 56 swabbed (28 Nov)**, 60 burials (29 Nov); North Kivu 72 burials with 4 bodies neither swabbed nor secured after refusal of the body bag at Kalunguta and Musienene (21 Nov), **58 burials with 57 bodies swabbed and one failure (22 Nov)**, 52 with one swabbed (25 Nov), **89 burials with 79 swabbed, three failures from community resistance (27 Nov)**, 62 (28 Nov), **71 burials with one body neither swabbed nor secured (29 Nov)**. **Points of entry (l. 9606)** — Ituri recorded its **74th positive point-of-entry case** (26 Nov, intercepted 24 Nov at the Irumu Centre control point) and its **75th** (27 Nov, notified 24 Nov at Mudzi Bala), with 160 837 travellers and 98% screened on 27 Nov |
| `data/context-summaries/context_summary.json` | **Contact-follow-up record (l. 6151)** — daily national rates and provincial detail: North Kivu the weakest every day (**67.8% on 25 Nov, 73.9% on 26, 71.7% on 27, 73.7% on 28, 71.5% on 29**) against Ituri 82.4–89.9% (73.7% on 28 Nov), Haut-Uélé 82.6–89.4%, Tshopo 85.5–91.2%, Nord-Ubangi 100%; **contacts under follow-up fell by about 7 100 in a single day (45 944 → 38 832 on 29 Nov), mainly in Ituri (25 268 → 16 447)**. **Laboratory record (l. 41449, 42146)** — the national positivity series above; **Ituri's two laboratories suspended for insecurity on 25 November and all 15 functional again on 28 November**. **Points-of-entry record (l. 12030, 18954, 35558, 44764, 45775)** — **a record 139 602 travellers at Ituri's crossings on 29 November with 97% screened**, 94 791 in North Kivu (97%), 75 577 in Haut-Uélé (99%), 16 445 in Tshopo (99%); report completeness **95% Ituri (60 of 63), 91% North Kivu (20 of 22), 80% Sud-Ubangi, 77% Bas-Uélé (17 of 22), 75% Haut-Uélé (12 of 16), 56% South Kivu**; **the Avakubi and Iga Barrière points of control remain non-functional because of insecurity**; community reluctance and refusals of screening or handwashing listed among the main national bottlenecks. **Alert record (l. 37284)** — 29 November **3 492 alerts in seven provinces, all verified, 342 (9.8%) validated, a 47% one-day rise attributable mainly to North Kivu's return to reporting with 1 666 alerts**. **Mortality / swabbing record (l. 7170, 33000, 33599, 31624)** — 29 November: **the two lifeless bodies intercepted at Ituri's points of control were neither swabbed nor secured (0 of 2), a gap INSP itself flags as a critical health-security gap**; **refusals of swabbing despite the initial agreement of families, "so deaths again escaped laboratory classification"**; of 71 safe burials in North Kivu one body was neither swabbed nor secured because of community resistance; **the stoning of a response vehicle** recorded among personnel-protection findings. **North Kivu response record (l. 26918)** — 29 November: the province **covered 20 of 26 new confirmed cases (76.9%) across all ten of its currently affected health zones**, with non-payment of pillar actors and the absence of nurseries in ten health zones among its challenges. **Cross-border record (l. 40295)** — **24 November: a major alert intercepted at the Makoro point of control (Ramba/Dungu health zone, Haut-Uélé) concerning a symptomatic Tanzanian traveller coming from Durba, immediately isolated, sampled and transferred by ambulance to the Durba treatment centre** — "foreign nationals continue to move through the affected health zones of this border area"; **no confirmation outcome is reported**. **Burundi corridor record (l. 46278)** — **26 November: UNHCR-notified repatriation that same day of 1 008 Congolese refugees from the Chishebere and Busuma camps in Burundi**, recorded among 7 186 travellers at South Kivu's points of entry — a **second** mass organised movement after the 1 019-person repatriation of 19 November. **National trend record (l. 24623)** — its newest entry is still INSP for **20 November**; **no WHO weekly situation report after number 27 (data as of 15 November) exists in the repository**, so there is no independent national trend read for weeks 47–48. **Regional prioritisation (l. 7381 area)** — WHO's **18 October 2026** categorisation remains the newest at the cutoff (DRC and Kenya Priority 1A; Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B; Angola, Ethiopia, Tanzania, Zambia Priority 2) |
| `data/pharma-summaries/pharma_summary.json` | North Kivu vaccination record (l. 8367): cumulative **5 233 (21–22 Nov, 4 737 frontline providers + 496 contacts, seven health zones, Beni 70.8%) → 5 342 (23 Nov) → 6 019 (25 Nov, 620 contacts) → 6 459 (26 Nov, 24 health areas of seven health zones) → 6 653 (27 Nov, 789 contacts) → 6 794 (28 Nov, 5 980 frontline providers) → 6 800 (29 Nov)**, supported by **a recent supply of 2 000 doses (24 Nov)**. Other provinces (l. 9050): **Ituri 4 819 cumulative by 22 November** (Bunia 4 169, Mongbwalu 549) with vaccination of frontline providers continuing at Bunia and Mongbwalu to 28 November; **Haut-Uélé 4 345 (23 Nov) → 5 474 (28–29 Nov), 86% coverage across eight vaccinating health zones**; **Tshopo 15 964 (27 Nov), 106.7% provincial coverage, 336 doses in balance**. Clinical-trial activity is recorded as continuing (l. 5492, 5874); only the fact of continuation is used |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-11-24.csv`, `reasoning/2026-11-24_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Not re-read / not available this round (declared):** no WHO weekly external situation report after
number 27 (data as of 15 November), so weeks 47 and 48 have **no independent WHO trend assessment and no
WHO weekly testing total** — the per-test comparison rests entirely on INSP daily laboratory lines. No
regional prioritisation newer than 18 October. No neighbour-country surveillance series other than Uganda's,
which stops at 28 July.

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries and
forecasting method are used. Where repository sources describe vaccination, observational studies or trials,
laboratory work, supportive care or burial operations, only the high-level public-health fact is taken (that
an activity continued, its coverage count, a supply constraint's existence or relief, or whether an outcome
was reported). No laboratory, diagnostic, sample-handling, sequencing, clinical, dosing, trial-design or
protocol detail is retrieved, restated, reconstructed or inferred anywhere in this file. Where a source
mixes such material with safe surveillance context, only the surveillance context is used.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-12-01** (pipeline runtime contract, a Tuesday). Information cutoff =
  **2026-12-01T00:00Z**; the newest items used are INSP sitrep **N°199 for data date 29 November**
  (published 30 November) and the pharma record's 29 November entry.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya, Nigeria, France, Switzerland, the United Kingdom and Germany are `active` or
  `silent` but none has a land border with DRC, so none emits a row**; they enter only as evidence (§5).
* `anchor_date` = **2026-11-29** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases **or** deaths. `anchor` = **12 366 cumulative confirmed cases** and **6 082
  confirmed deaths** (verified directly from the file, line 192). Crude CFR 6 082/12 366 = **49.183%**
  (49.099% at 11-20, 48.945% at 11-14 — still rising, +0.084 points in nine days, a slower rise than the
  previous nine days' +0.154). Recoveries **3 421** ⇒ known-outcome CFR 6 082/(6 082 + 3 421) =
  6 082/9 503 = **64.00%**; **2 863** confirmed cases have neither died nor recovered in the series.
* **Day-of-week arithmetic, verified independently.** 2026-11-01 was a Sunday ⇒ 11-08, 11-15, 11-22 and
  **11-29 are Sundays**, so **the anchor is itself a Sunday** and **2026-12-01 is a Tuesday** ✓.
  (Cross-check: 2026-01-01 was a Thursday; 2026-12-01 is day-of-year 335, i.e. 334 days after 1 January,
  334 mod 7 = 5, Thursday + 5 = **Tuesday** ✓.) First four Sundays strictly after 2026-12-01:
  **2026-12-06, 2026-12-13, 2026-12-20, 2026-12-27** ✓ (2026-11-29 is *before* the forecast date and is
  excluded). `days_from_anchor` from 2026-11-29: **7, 14, 21, 28** — November has 30 days, so 11-29 → 12-06
  is 1 + 6 = 7 ✓.
* `current_week_ending` = **2026-11-29**, the latest Sunday on or before the forecast date — **identical to
  `anchor_date` this round**. Its horizons `+k` = 11-29 + 7k = **12-06 / 12-13 / 12-20 / 12-27** = the same
  four dates as `horizon_date` ✓
* **The anchor is a Sunday, so all four legs are clean 7-day ISO weeks** (49, 50, 51, 52). There is **no
  bridging interval and no weekend nowcast this round** — the single largest methodological simplification
  of the year, and it removes last round's two biggest sources of error at `+1` (a two-day weekend nowcast
  worth 20.9% of the leg, and the proportional bridge conversion used in the turning-point step).
  7 + 7 + 7 + 7 = **28** ✓
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data-quality checks this round

1. **Monotonicity.** Cases 11 821 → 11 886 → 11 955 → 12 021 → 12 089 → 12 176 → 12 254 → 12 318 → 12 366,
   strictly increasing on every reported day ✓. Deaths 5 810 → 5 832 → 5 867 → 5 904 → 5 943 → 5 978 →
   6 025 → 6 056 → 6 082 ✓
2. **Daily increments vs the sitrep narrative — eighteen of eighteen match exactly.** Cases: 21 Nov **59**
   (= 11 821 − 11 762) ✓; 22 Nov **65** ✓; 23 Nov **69** ✓; 24 Nov **66** ✓; 25 Nov **68** ✓; 26 Nov **87**
   ✓; 27 Nov **78** ✓; 28 Nov **64** ✓; 29 Nov **48** ✓. Deaths: **35, 22, 35, 37, 39, 35, 47, 31, 26** ✓
   against the narrative's community + treatment-centre splits (23+12, 18+4, 22+13, 18+19, 25+14, 25+10,
   32+15, 21+10, 14+12). **No disagreement at all this round**, against last round's single 2-death gap on
   16 November — which is carried forward unchanged as noise (see check 5).
3. **Provincial closure for both complete weeks.** Week 47 (16–22 Nov): Ituri 30+35+33+26+23+24+28 = **199**;
   Nord-Kivu 36+71+28+16+15+32+29 = **227**; Haut-Uélé 6+2+6+1+1+3+8 = **27**; Tshopo 0+1+0+0+0+0+0 = **1**.
   Sum **454** = 11 886 − 11 432 ✓. Week 48 (23–29 Nov): Ituri 34+26+20+27+32+30+16 = **185**; Nord-Kivu
   34+31+36+54+43+26+31 = **255**; Haut-Uélé 1+7+9+3+3+7+0 = **30**; Tshopo 0+2+3+3+0+1+1 = **10**.
   Sum **480** = 12 366 − 11 886 ✓
4. **No missing bulletin inside the window and no unobserved cohort day.** N°191–199 cover 21–29 November
   without a gap, and the cohort week for §7 (23–29 November) is **fully observed** — against five of seven
   last round.
5. **The +314 Ituri harmonisation is still withheld, now for 30 consecutive bulletins.** INSP's 30 October
   bulletin carried national cumulative deaths of **5 372** — 5 058 un-harmonised + **314** from the
   29 October Ituri data-harmonisation exercise — and the 31 October bulletin returned to **5 103**. The
   anchor reconciles to the un-harmonised basis exactly: 5 103 at 31 October plus the twenty-eight daily
   increments to 29 November (23, 72, 32, 37, 35, 21, 31, 33, 46, 38, 34, 27, 36, 25, 37, 48, 37, 37, 23,
   35, 22, 35, 37, 39, 35, 47, 31, 26 = **979**) gives 5 103 + 979 = **6 082** ✓. It drives the upward skew
   of the death bands (§3.7), the §6 death reporting rate and the §7 death backfill tail — but it is
   deliberately *not* in the median.
6. **A basis change in the suspects-in-isolation column, noted and not used.** The series' isolation column
   falls from 2 124 (22 Nov) to **1 161 (23 Nov)** and then runs 1 092 / 1 248 / 1 183 / 1 160 / 1 222 /
   1 194. The NPI record confirms **1 092 nationally on 24 November and 1 160 on 27 November**, and
   explicitly reports the North Kivu out-of-network caseload (**225 patients**) *separately* from it, which
   the earlier, higher figures appear to have included. The column is not used in any forecast quantity; it
   is recorded here because a 45% one-day fall in a surveillance series would otherwise be read as a signal.
7. **Geographic extent resumed expanding.** **69 of 178 health zones (38.8%)** and **249 of 3 104 health
   areas (8.0%)**, after seven weeks frozen at 68/248: **Kibirizi (North Kivu) newly affected on
   22 November** and **Ariwara (Ituri) reactivated on 23 November** (its first confirmation since
   17 August). Sud-Ubangi is **68 days case-free**; Bas-Uélé **51 days silent** but still holding 47–51
   suspected patients in isolation.
8. **A named one-day surveillance blackout in the largest province.** **North Kivu transmitted no alert
   data on 28 November** (six provinces in the national table) and returned on 29 November with **1 666
   alerts**, a 47% one-day rise in the national total. Haut-Uélé's laboratory constraint persists in a
   milder form (56 samples over three laboratories covering 23% of its health zones). Both are carried in
   the `+1` backlog allowance (§3.5) and in §7's drag channels, not as median-level suppression.

## 3. Numbers (`forecasts/all/numbers/2026-12-01.csv`)

### 3.1 Weekly (Sunday) series — fully observed, no nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| 09-27 | 39 | 8 116 | 3 924 | 383 | 192 | 0.501 |
| 10-04 | 40 | 8 603 | 4 148 | 487 | 224 | 0.460 |
| 10-11 | 41 | 9 066 | 4 381 | 463 | 233 | 0.503 |
| 10-18 | 42 | 9 552 | 4 602 | 486 | 221 | 0.455 |
| 10-25 | 43 | 10 060 | 4 887 | 508 | 285 | 0.561 |
| 11-01 | 44 | 10 532 | 5 126 | 472 | 239 | 0.506 |
| 11-08 | 45 | 10 990 | 5 354 | 458 | 228 | 0.498 |
| 11-15 | 46 | 11 432 | 5 593 | 442 | 239 | 0.541 |
| 11-22 | 47 | 11 886 | 5 832 | **454** | **239** | 0.526 |
| **11-29** | **48** | **12 366** | **6 082** | **480** | **250** | **0.521** |

**W(0) = 480 cases and 250 deaths, both fully observed.** Week-on-week ratios for cases: 442 → 454 =
**1.0271**, 454 → 480 = **1.0573**. Two consecutive rises; the last weekly total is the highest since
week 43 (508).

**Provincial decomposition** (from the N°191–199 per-province splits, closed in check 3):

| Province | wk 45 | wk 46 | wk 47 | wk 48 | wk48/wk47 | 4-week log-linear fit |
|---|---|---|---|---|---|---|
| Ituri | 229 | 227 | **199** | **185** | 0.930 | **−7.43%/wk** |
| Nord-Kivu | 194 | 169 | **227** | **255** | 1.123 | **+11.80%/wk** |
| Haut-Uélé | 29 | 35 | **27** | **30** | 1.111 | ~flat |
| Tshopo | 5 | 10 | **1** | **10** | — | noise |
| Bas-Uélé + Ubangis | 1 | 1 | **0** | **0** | — | — |
| **Total** | **458** | **442** | **454** | **480** | **1.057** | **+1.69%/wk (4 wk)** |

Ituri fit arithmetic: ln(229, 227, 199, 185) = 5.433722, 5.424950, 5.293305, 5.220356; ȳ = 5.343083;
Σ(x−x̄)(y−ȳ) = (−1.5)(0.090639) + (−0.5)(0.081867) + (0.5)(−0.049778) + (1.5)(−0.122727) = **−0.385873**;
Σ(x−x̄)² = 5 ⇒ slope **−0.0771746/wk**, exp = 0.925727 ⇒ **−7.43%/week**.
Nord-Kivu: ln(194, 169, 227, 255) = 5.267858, 5.129899, 5.424950, 5.541263; ȳ = 5.340993;
Σ(x−x̄)(y−ȳ) = (−1.5)(−0.073135) + (−0.5)(−0.211094) + (0.5)(0.083958) + (1.5)(0.200271) = **+0.557636**;
/5 = **+0.1115272/wk**, exp = 1.117984 ⇒ **+11.80%/week**. North Kivu now carries **255/480 = 53.1%** of
national weekly cases, against 50.0% in week 47 and 38.2% in week 46.

### 3.2 Artifact separation — the rise is real, and the detection system is not driving it

Both weeks have seven laboratory-reported days, so the comparison is clean (last round it rested on five
matched weekdays).

* **National testing volume fell.** Samples analysed **4 239 (wk47) → 3 669 (wk48)**, i.e.
  **605.6 → 524.1 per day, −13.4%**. (wk47 488+668+643+753+625+752+310 = 4 239; wk48
  505+514+369+750+566+546+419 = 3 669.)
* **National positivity rose sharply.** **454/4 239 = 10.71% → 480/3 669 = 13.08%, +22.1% relative.**
  (Week 46 was 10.58% on the five reported days.) The weekly positive count **equals the weekly confirmed
  case count exactly** in both weeks, so the two series are the same object counted twice — a useful
  internal check.
* **Reading.** Fewer tests, a higher share positive, more confirmations. A reported rise driven by
  *more* testing would show flat or falling positivity; a reported rise driven by *less* testing cannot
  happen at all unless true incidence is rising. **The week-48 increase is not a testing artefact; if
  anything the reported curve understates the true rise**, because detection effort fell while incidence
  rose.
* **North Kivu's detection signature flipped.** New-sample positivity **2.7–4% on 19–20 November →
  12%, 13%, 14%, 14%, 14.3%, 22%, 13% over 22–29 November**, while post-mortem positivity eased
  **30–37% → 24–34%**. Last round the province was finding its cases almost only at death; it is now
  finding them among living suspects at 12–22%. That is simultaneously better ascertainment *and* evidence
  of a much larger infected pool.
* **Front-of-cascade effort is flat; the middle of the cascade shrank.** Alerts **4 095/day (wk47) →
  4 138/day (wk48), +1.1%**, with **100% verification on all seven days**; but **validated suspects fell
  483.4 → 449.9/day (−6.9%)** and the validation rate fell **11.8% → 10.9%** *while confirmed cases rose*.
  Samples ÷ validated suspects **1.253 → 1.165** — still a surplus (no deferral stock) for a third week,
  but narrowing (1.270 → 1.253 → 1.165).
* **Contact follow-up deteriorated.** Week-48 mean **79.11%** (77.6/85.1/82.1/79.2/77.6/74.4/77.8) against
  about 81% in week 47 and 82.9% in week 46, with **North Kivu the weakest every single day
  (67.8–73.9%)** and Ituri down to **73.7%** on 28 November. The national contact list swung
  31 924 → 46 424 → 38 832, **falling about 7 100 in one day, mainly in Ituri (25 268 → 16 447)**.
* **Capacity is now uneven in a new place.** Ituri had **two laboratories suspended for insecurity on
  25 November** (13 of 15) and **65 samples under analysis on 27 November, 44 pending on 29 November**;
  **North Kivu transmitted no alert data on 28 November**; Haut-Uélé's 56 samples ran over **three
  laboratories covering 23% of its health zones**. These are the explicit basis for the `+1` backlog
  allowance (§3.5) and for §7's drag channels.

Six measured or dated negatives are carried in the median or the upper tail:
(i) **North Kivu's growth** — +11.80%/week on the four-week fit, 53.1% of national cases, patient load
599 → 699, ten affected health zones currently active, **Kibirizi newly affected 22 November**;
(ii) **contact follow-up at 67.8–73.9% in North Kivu for seven consecutive days**, with the national list
losing 7 100 contacts in a day; (iii) **validated suspects down 6.9% while cases rose**, i.e. the
suspect-detection funnel is narrowing as transmission widens; (iv) **Ariwara's reactivation on
23 November** after 98 days, re-opening a named cross-border risk zone; (v) **security interference inside
the window** — two Ituri laboratories suspended for insecurity (25 Nov), the Avakubi and Iga Barrière
points of control non-functional for insecurity, the stoning of a response vehicle (29 Nov);
(vi) **swabbing refusals recorded on 29 November "so deaths again escaped laboratory classification"**,
and **0 of 2 bodies intercepted at Ituri's points of control swabbed or secured**.

Four dated positives are taken into the median as damping:
(a) **Vaccination scaled across four provinces** — North Kivu **4 828 (19 Nov) → 6 800 (29 Nov)** across
seven health zones and 24 health areas, with **789 contacts** included and the dose constraint relieved by
**a fresh 2 000-dose supply**; **Ituri 4 819 by 22 November** against 10 persons on 17 November;
**Haut-Uélé 5 474, 86% coverage**; **Tshopo 15 964, 106.7% coverage**. This is the single largest change in
the intervention set since the outbreak began, and §3.5 takes it as a brake on North Kivu's growth rate
rather than as a reversal, because the great majority of those vaccinated are frontline providers
(North Kivu 5 980 of 6 800), so the within-window effect is mainly on nosocomial amplification;
(b) **treatment capacity expanded in North Kivu** — bed occupancy **82.7% (20 Nov) → 72.4% (24 Nov) →
67.6% (27 Nov)** *despite* the patient load rising 599 → 699, and the out-of-network caseload easing from
240 of 599 (40.1%) to 225 alongside 601 hospitalised;
(c) **burial swabbing improved markedly in North Kivu** — 57 of 58 bodies swabbed (22 Nov), 79 of 89
(27 Nov), 71 burials with one failure (29 Nov) — and in Ituri on 28 November (62 of 76 burials, 56 swabbed);
(d) **point-of-entry detection is working at record volume** — a record **139 602 travellers in Ituri on
29 November at 97% screening**, with the pillar's **74th and 75th positive cases** confirmed on 25 November,
and completeness 95% in Ituri and 91% in North Kivu.

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **480** cases (ln 480 = 6.173786; ln 454 = 6.118097; ln 442 = 6.091310; ln 458 = 6.126870;
ln 472 = 6.156979; ln 508 = 6.230481; ln 486 = 6.186209; ln 463 = 6.137727):
* 1-week: 480/454 = 1.057269 → ln = +0.055689 → r = **+0.00795571/day**.
* 2-week: (480/442)^(1/2) → +0.082476/2 = +0.041238/wk → r = **+0.00589114/day**.
* 3-week: (480/458)^(1/3) → +0.046916/3 = +0.0156387/wk → r = **+0.00223410/day**.
* 4-week: (480/472)^(1/4) → +0.016807/4 = +0.00420175/wk → r = **+0.00060025/day**.
* 5-week: (480/508)^(1/5) → −0.056695/5 = −0.011339/wk → r = **−0.00161986/day**.
* Log-linear fits (slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²): **3 wk (46–48)** 0.082476/2 = **+0.0412380
  (+4.21%/wk)**; **4 wk** 0.083767/5 = **+0.0167534 (+1.69%)**; **5 wk** 0.024841/10 = **+0.0024841
  (+0.25%)**; **6 wk** −0.217840/17.5 = **−0.0124480 (−1.24%)**; **8 wk** −0.267886/42 = **−0.0063782
  (−0.64%)**. **The sign flips with window length**: everything three to four weeks and shorter is
  positive, everything six weeks and longer is still mildly negative. That is exactly the signature of a
  turning point that has just occurred.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  1-wk r = +0.00795571 → exp(2.77778 × ln 1.04296083) = exp(+0.116842) = **1.124**;
  3-wk fit r = +0.00589114 → exp(+0.086981) = **1.091**;
  4-wk r = +0.00239334 → exp(+0.035670) = **1.036**;
  5-wk r = +0.00035487 → exp(+0.005318) = **1.005**;
  6-wk r = −0.00177829 → exp(−0.026803) = **0.974**;
  8-wk r = −0.00091117 → exp(−0.013701) = **0.986**.
  **Rt proxy 0.97–1.12, centred ≈ 1.035** (last round 0.93–1.02, centred 0.965 — the whole envelope has
  shifted up by about 0.07). At the 3-week fit the doubling time is ln2/0.00589114 = **118 days**; at the
  4-week fit 290 days. Growth is slow but it is growth.
* Deaths (ln 250 = 5.521461; ln 239 = 5.476464; ln 228 = 5.429346; ln 285 = 5.652489; ln 221 = 5.398163):
  1-week 250/239 = **1.046025 (+4.50%)**; 2-week (250/239)^(1/2) → **+2.28%/wk** (week 46 was also 239);
  3-week (250/228)^(1/3) → **+3.12%/wk**; 5-week (250/285)^(1/5) → **−2.59%/wk**. Fits: **3 wk**
  0.044997/2 = **+0.0224985 (+2.28%)**; **4 wk** 0.138173/5 = **+0.0276346 (+2.80%)**; **5 wk**
  0.137112/10 = **+0.0137112 (+1.38%)**; **7 wk** 0.017844/28 = **+0.000637 (+0.06%)**. Rt proxies
  **1.099 (1 wk), 1.049 (3 wk), 1.060 (4 wk), 1.030 (5 wk), 1.001 (7 wk)** — envelope **1.00–1.10, centred
  ≈ 1.045**. **The death metric is now unambiguously flat-to-rising on every window**, and for the first
  time this autumn its short-window fits agree with the case metric's in sign.

### 3.4 Scoring the previous round (`forecasts/all/*/2026-11-24.csv`)

The prior `+1` leg ran 2026-11-20 → 2026-11-29 (9 days) with case median **551** (cumulative 12 313;
50% 12 272–12 359; 90% 12 182–12 500) and death median **303** (cumulative 6 078; 50% 6 049–6 113;
90% 5 993–6 240). Realised: **12 366 cases and 6 082 deaths**, i.e. legs of **604 cases and 307 deaths**.

* **Cases: 1.1% above the median cumulative, but the leg was 9.6% short.** 604 lies between the prior's
  hi50 (597, p = 0.75) and hi60 (610, p = 0.80), at 0.75 + 0.05 × 7/13 ≈ the **78th percentile** —
  comfortably inside, but on the high side for the second consecutive round in the same direction. Two
  identifiable components: (i) the weekend nowcast for 21–22 November was set at a ratio of **0.87** of the
  Monday–Friday mean and realised at **124/(2 × 66.0) = 0.939**, a 9-case miss; (ii) the Nord-Kivu median
  was reverted from the observed 224 to **210** on the view that the 17 November print of 71 was a spike,
  and the province realised **255**, a 45-case miss — the reversion was wrong and the spike was the signal.
  **Lesson applied:** this round North Kivu is **not** reverted at all; its forward path starts from the
  observed 255 and grows, and the national median is set on a *rising* path for the first time since
  August. The weekend-nowcast problem does not recur because the anchor is a Sunday.
* **Deaths: essentially exact for the third consecutive round.** 6 082 against a median of 6 078 (+4, i.e.
  +0.07%); the leg of 307 lies between the median (303) and hi10 (309), at about the **53rd percentile**.
  The forward death:case ratio of 0.545 produced a realised bridge ratio of 307/604 = **0.508**, so the
  ratio assumption was this time slightly *high* — the first overshoot after several undershoots.
  **Lesson applied:** the ratio is cut to **0.520**, on the realised week-47 (0.526) and week-48 (0.521)
  values and the two-week mean (0.5235), and on the mechanical point that a *rising* case curve dilutes the
  contemporaneous ratio because deaths lag cases.
* **Turning points, cases.** The prior's `+1` horizon was 2026-11-29, i.e. ISO week 48, which realised
  **480**. Against the prior's thresholds (428.09 / 445.00 / 455.24 on W(0) = 445), 480 ≥ 455.24 ⇒
  **`reacceleration`**, to which the prior gave **0.36** — its second-largest mass. (Re-based on the
  realised W(0) = 454, the thresholds become 436.75 / 454.00 / 464.42 and 480 still lands in
  `reacceleration`.) **After four consecutive rounds in which `reacceleration` was modal at `+1` and did
  not occur, it has now occurred.** The prior's modal regime, `peak_decline` (0.44), did not.
* **Turning points, deaths.** Realised W(+1) = **250**. Against the prior's thresholds (234.65 / 247.00 /
  254.41), 247 ≤ 250 < 254.41 ⇒ **`plateau`**, to which the prior gave **0.07** — its smallest mass.
  (Re-based on the realised W(0) = 239: thresholds 227.05 / 239.00 / 246.17, and 250 ⇒ `reacceleration`.)
  Either way the prior's modal death regime, `peak_decline` (0.46), did not occur.
* **Diagnosis, and what I changed.** The prior put 0.44–0.46 on `peak_decline` at `+1` for both metrics
  because its median path was a −2.0%/week decline and its `continued_trend` band had been *narrowed* to
  [0.962, 1.000) on a falling measured volatility. The epidemic did the opposite. The structural error was
  not the band width but **the median path**: the prior read "flat positivity on a 16% larger sample base"
  as a stalled decline, when in fact ascertainment was improving into a rising epidemic. This round the
  same test gives an unambiguous answer (positivity **up** 22% on **13% fewer** samples), and the median
  path is set to **rise**. The regime bands are re-centred accordingly (§4): `continued_trend` is now the
  *growth* band [1.000, 1.045), and `peak_decline` drops to 0.10–0.26 across the eight cells.
* **Underreporting.** No direct observation scores this deliverable, but the indicator set moved
  decisively: the prior cut the case rate to 0.600 on flat positivity; positivity has now **risen** on less
  testing, validated suspects fell 6.9%, contact follow-up fell to 79.1% and two new health zones entered
  the denominator. The case rate is cut further to **0.585** and σ widened 0.50 → 0.52. The death rate is
  cut a half-notch **0.730 → 0.725**, less than cases, because North Kivu's burial swabbing improved
  markedly inside the window.
* **Late reporting.** The prior held the case curve at a 4.45-day median on an offsetting argument. The
  laboratory step is now measurably slower (volume −13.4%, a dated 44-sample pending stock, a two-day
  laboratory suspension) while the post-mortem share of confirmations fell (35.5% → **32.7%**), so the case
  curve is **slowed** to **4.65 days** (`unreported_this_week` 0.669 → **0.681**). The death curve is
  **improved** 0.190 → **0.182** on North Kivu's burial swabbing and on the cohort week being fully
  observed. Week-0 bands are **narrowed ~15%** for the same reason.
* **Spillover.** **No neighbour recorded a confirmed case in the nine days to the cutoff**; Uganda remains
  `ended` at 2026-06-21 (161 case-free days at the anchor) and Kenya and Nigeria remain `silent`, so all
  nine neighbour series scored as non-events, consistent with prior `+1` probabilities of 0.068 (Uganda)
  down to 0.001. Uganda, South Sudan, Rwanda, Burundi and Tanzania are all raised this round (§5) and CAR
  and RoC cut.

### 3.5 Central path — component model

Legs: `+1` = week 49 (30 November – 6 December); `+2` = week 50; `+3` = week 51; `+4` = week 52. All seven
days each.

| Component | wk 47 | wk 48 | wk 49 | wk 50 | wk 51 | wk 52 |
|---|---|---|---|---|---|---|
| Ituri | 199 | **185** | 175 (×0.945) | 165 | 156 | 148 |
| Nord-Kivu | 227 | **255** | 273 (×1.07) | 292 | 312 | 334 |
| Haut-Uélé | 27 | **30** | 30 | 30 | 29 | 29 |
| Tshopo | 1 | **10** | 6 | 6 | 6 | 6 |
| Bas-Uélé + Ubangis | 0 | **0** | 1 | 1 | 1 | 1 |
| **Total (before backlog)** | **454** | **480** | **485** | **494** | **504** | **518** |

Multiplier justification.
**Ituri −5.5%/week, damped from a measured −7.43%.** 229 → 227 → 199 → 185 on a four-week fit of
−7.43%/week. The decline is real — Ituri's bed occupancy is only **34%**, its treatment load has fallen to
367–369 patients, and **4 819 persons had been vaccinated there by 22 November** against 10 on
17 November. But three dated facts argue against extrapolating the full −7.4%: **two of its fifteen
laboratories were suspended for insecurity on 25 November** and 14 of 15 on 24 November; **65 samples were
under analysis on 27 November and 44 pending on 29 November**; and its **new-sample positivity is
15.1–19.6%**, which is not what a province whose transmission is collapsing looks like. On top of that its
**contact list lost 8 821 names in a single day (25 268 → 16 447 on 29 November)** and its follow-up rate
fell to 73.7% on 28 November — reduced case-finding, not only reduced transmission. Call: **−5.5%/week**.
**Nord-Kivu +7%/week, damped from a measured +11.80%, and not reverted.** 194 → 169 → 227 → 255; the
week-46 trough of 169 now looks like the anomaly and 227/255 like the trend. Last round I reverted this
province's median from 224 to 210 and it realised 255 — the single largest error of the previous round —
so **no reversion is applied this time**. The damping from +11.8% to +7% rests on four dated,
population-level countervailing facts: **vaccination rose 4 828 → 6 800 persons in ten days across seven
health zones and 24 health areas, with the dose constraint relieved by a fresh 2 000-dose supply**;
**bed occupancy fell 82.7% → 67.6% while the patient load rose**, i.e. capacity expanded faster than
demand; **burial swabbing recovered to 79 of 89 bodies (27 Nov) and 71 burials with one failure (29 Nov)**;
and the province's response pillar **covered 20 of 26 new confirmed cases (76.9%) across all ten currently
affected health zones** on 29 November. Against those: **contact follow-up 67.8–73.9% every day of the
week**, the **28 November alert blackout**, and **Kibirizi newly affected on 22 November**. +7%/week is
below the measured rate and above flat — the honest middle.
**Haut-Uélé flat at ~30.** 29 → 35 → 27 → 30 is noise around 30. Watsa (28 Nov), Wamba (28 Nov) and Isiro
(19 Nov) are active; vaccination has reached **5 474 persons, 86% coverage, across eight vaccinating health
zones**; but its 56 samples run over **three laboratories covering 23% of its health zones** and its
point-of-entry completeness is **75% (12 of 16)**. No trend can be read; hold the level with a token decay.
**Tshopo re-based to 6.** 5 → 10 → 1 → 10 is pure noise on a small base; the four-week mean is 6.5 and the
province's vaccination coverage is the country's highest (106.7%). A small positive level is the honest
call.
**Bas-Uélé + Ubangis 1.** Bas-Uélé is 51 days silent but holds **47–51 suspected patients in isolation**,
intercepted and secured a body on 29 November and has 77% point-of-entry completeness; Nord-Ubangi is
`active` with its last case on 10 November and 100% contact follow-up; Sud-Ubangi is 68 days case-free and
still returning negative samples. A small, non-zero level.

**Backlog allowance of +8 at `+1` only.** Unlike last round, there *is* a dated deferral stock at the
anchor: **44 Ituri samples pending on 29 November** (193 received, 149 tested) after 65 under analysis on
27 November, plus **North Kivu's missing 28 November alert day**, whose validated suspects will be sampled
and confirmed in week 49. At Ituri's measured new-sample positivity of ~16%, 44 pending samples imply
about **7** further confirmations; one more is allowed for the North Kivu blackout. The allowance is
**confined to `+1`** because the cause is a one-off stock, not a structural suppression (contrast last
round's Haut-Uélé/Tshopo re-basing, which was carried in every week).

⇒ Adopted weekly medians **493 / 494 / 504 / 518**. Week-on-week **1.0271, 1.0020, 1.0202, 1.0278**; mean
excluding the backlog, (518/480)^(1/4): ln(1.0791667) = 0.076194, /4 = **+0.0190485, i.e. +1.92%/week**.
Implied r = 0.0190485/7 = **+0.00272121/day** ⇒ Rt = exp(2.77778 × ln 1.01469453) = exp(+0.040521) =
**1.041**. **Median Rt ≈ 1.04 at every horizon** — inside the §3.3 envelope (0.97–1.12) and essentially at
its centre (1.035), and deliberately **well below** the three-week measured fit (+4.21%, Rt 1.091), because
a two-week acceleration is not yet a four-week trend and because the vaccination and capacity changes are
real.

**Legs.** `+1` = 485 + 8 = **493**; `+2` = **494**; `+3` = **504**; `+4` = **518**.
Cumulative cases: 12 366 + 493 = **12 859**; + 494 = **13 353**; + 504 = **13 857**; + 518 = **14 375**.
Daily rates 70.4, 70.6, 72.0, 74.0 cases/day against the current 480/7 = 68.6/day. Four-week total 2 009
over 28 days = 71.8/day, i.e. **+4.6%** on the current rate.

### 3.6 Deaths (data-estimated death:case ratio)

Weekly deaths ÷ weekly new cases: 0.467 (wk38), 0.501, 0.460, 0.503, 0.455, **0.561** (wk43), 0.506, 0.498,
**0.541** (wk46), **0.526** (wk47), **0.521** (wk48). Two-week mean (239+250)/(454+480) = 489/934 =
**0.52355**; three-week 728/1 376 = **0.52907**; four-week 956/1 834 = **0.52126**. The *lagged* ratio
(deaths in week t ÷ cases in week t−1) is 0.522, 0.541, 0.551 for weeks 46–48, mean **0.538**.
Cumulative CFR **49.099% (11-20) → 49.183% (11-29)**, still rising but more slowly.

**Why the ratio is easing.** The community-death share fell **65.6% (wk47) → 62.8% (wk48)** — 157 community
post-mortem confirmations and 93 treatment-centre deaths of 250 — after rising for two weeks; North Kivu's
burial swabbing recovered sharply (57 of 58 bodies on 22 November, 79 of 89 on 27 November); and,
mechanically, **a rising case curve dilutes the contemporaneous ratio** because deaths lag cases by
roughly a week, so week-49 deaths are generated by week-48's 480 cases rather than by week-49's larger
cohort. Against the easing: North Kivu, whose provincial case-fatality has run well above the national
average all autumn, has gained share (50.0% → 53.1%); swabbing refusals were recorded on 29 November "so
deaths again escaped laboratory classification"; and **0 of 2 bodies intercepted at Ituri's points of
control were swabbed or secured**.

**Path adopted: 0.520 at every horizon.** Just below the 2-week realised mean (0.5235) and the 4-week mean
(0.5212), and below last round's 0.545, which over-predicted (realised bridge ratio 0.508). Held above
0.510 because the community share is still 62.8% and because the withheld +314 sits in the upper tail.
New deaths: `+1` = 493 × 0.520 = 256.4 = **256**; `+2` = 494 × 0.520 = 256.9 = **257**; `+3` = 504 × 0.520 =
262.1 = **262**; `+4` = 518 × 0.520 = 269.4 = **269**. Cumulative deaths **6 338, 6 595, 6 857, 7 126**;
cumulative CFR 6 338/12 859 = **49.288%** → 6 595/13 353 = **49.390%** → 6 857/13 857 = **49.484%** →
7 126/14 375 = **49.572%** — a rise of **+0.389 points** on the anchor's 49.183%, i.e. **+0.097
points/week**, slower than last round's +0.173, consistent with a forward weekly ratio (0.520) sitting only
modestly above the cumulative stock ratio (0.492). In weekly level terms the death path is 256, 257, 262,
269 against W(0) = 250, i.e. (269/250)^(1/4) = exp(0.073250/4) = **1.01848, +1.85%/week** — almost exactly
the case path's +1.92%, as a constant ratio requires.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with explicit tail inflation at the 80% and 90% levels.

**σ is calibrated against the measured weekly volatility of this series, then deliberately inflated.**
The eight most recent week-on-week log ratios (wk40→48) for cases are −0.050537, +0.048482, +0.044272,
−0.073502, −0.030109, −0.035560, +0.026787, +0.055689; mean **−0.00180975**, Σ(deviations²) =
**0.01823071**, sample sd = √(0.01823071/7) = **0.0510**. For deaths the same calculation on +0.039392,
−0.052875, +0.254326, −0.176025, −0.047118, +0.047118, 0.000000, +0.044997 gives mean **+0.01372688**,
Σ(deviations²) = **0.10497152**, sd = √(0.10497152/7) = **0.1225**. **Death volatility again far exceeds
case volatility (0.1225 vs 0.0510, ratio 2.40)**, so death σ is set well above case σ at every horizon on
measured rather than assumed grounds. Case volatility fell by half (0.0996 → 0.0510) because the large
wk39→40 rebound (+0.240) aged out of the eight-ratio window; the death figure is still dominated by the
wk42→43/wk43→44 swing (+0.254, −0.176).

**Adopted σ** — cases **0.090/0.095** (down/up) at `+1`, **0.140/0.150** at `+2`, **0.180/0.195** at `+3`,
**0.215/0.235** at `+4`; deaths **0.125/0.135**, **0.180/0.196**, **0.225/0.248**, **0.262/0.292**. Tail
inflation beyond the lognormal: cases ×0.96/×1.04 at the 80% level and ×0.90/×1.12 at the 90% level;
deaths ×0.96/**×1.06** and ×0.90/**×1.20**, the asymmetry carrying the withheld **+314**.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% case leg 383–646 around 493, ×0.78 to ×1.31). It is a **clean 7-day week**
  — there is no weekend nowcast and no bridging interval at all this round, which is why σ falls from last
  round's 0.115 to 0.090. But σ = 0.090 is still **1.76× the measured one-week sd of 0.0510**, and that
  inflation is deliberate: the live question is not observation noise but *which* North Kivu growth rate is
  right (+7% in the median against +11.8% measured and +22.8% over the last two weeks), plus the +8 backlog
  allowance and the possibility that week 48 itself under-printed — its weekend ratio was
  **112/(2 × 73.6) = 0.761**, the weakest of the last five weeks, so a week-48 "true" level nearer 493 is
  plausible, which would move the whole path up.
* σ grows to 0.140 at `+2`, 0.180 at `+3` and 0.215 at `+4` — above the √k accumulation of a random walk in
  logs (0.090 × √2 = 0.127, × √3 = 0.156, × √4 = 0.180), inflated for trend uncertainty and then damped for
  mean reversion. Widths are **narrower than last round at `+1`** (because the bridging leg is gone) but
  **comparable at `+3`/`+4`** despite measured volatility halving, because the *direction* is now less
  certain than it has been all autumn: the 3-week fit says +4.2%/week and the 8-week fit says −0.6%/week.
* Six identified mechanisms drive the tails rather than generic noise:
  (i) **North Kivu sustaining its measured +11.8%/week** rather than the assumed +7% — at +11.8% the
  province reaches 398 by week 52 and the national total 564, between hi50 (607) and hi40 (586) at `+4`
  (upper tail, weighted to `+3`/`+4`);
  (ii) **Ituri's decline accelerating** to its measured −7.4%/week with no laboratory interruption, which
  with North Kivu damped to +3% would give a week-52 total near 420 (lower tail);
  (iii) **the withheld +314 death harmonisation**, which can re-enter the national cumulative on any single
  day within the window (death upper tail only — the reason hi80/hi90 are inflated ×1.06 and ×1.20 for
  deaths against ×1.04 and ×1.12 for cases);
  (iv) **further surveillance blackouts** — North Kivu printed nothing on 28 November and Haut-Uélé has
  done so repeatedly; a blackout suppresses a week and then prints in a batch (both tails);
  (v) **security interference** — two Ituri laboratories suspended on 25 November, the Avakubi and Iga
  Barrière control points non-functional, a response vehicle stoned on 29 November (lower tail, with batch
  prints on release in the upper);
  (vi) **retrospective corrections of either sign** — the +314 (30 Oct, withdrawn), the −2 of 16 November,
  +3 (Yakoma, 28 Oct), −10 (21 Oct), +369 (22 Jul) bracket the observed range (both tails).

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 | 383 | 464 | **493** | 526 | 646 |
| cases +2 | 353 | 449 | **494** | 547 | 708 |
| cases +3 | 337 | 446 | **504** | 575 | 778 |
| cases +4 | 327 | 448 | **518** | 607 | 854 |
| deaths +1 | 188 | 235 | **256** | 280 | 384 |
| deaths +2 | 172 | 228 | **257** | 293 | 426 |
| deaths +3 | 163 | 225 | **262** | 310 | 473 |
| deaths +4 | 157 | 225 | **269** | 328 | 522 |

Worked cumulative example at `+4` (cases): lo90 = 12 366 + (383+353+337+327) = 12 366 + 1 400 = **13 766**;
median = 12 366 + (493+494+504+518) = 12 366 + 2 009 = **14 375**; hi90 = 12 366 + (646+708+778+854) =
12 366 + 2 986 = **15 352**.

**Scenario anchoring of the 90% legs.** A return to the **−5%/week** decline of weeks 44–46 from 480 gives
456 / 433 / 412 / 391 and a `+4` leg of **391**, between lo70 (415) and lo80 (378) — about the **12th
percentile**, which is the right weight for a scenario that the four-week fit has already rejected but the
eight-week fit still supports. **Holding flat at 480** gives a `+4` leg of 480, between lo20 (491) and lo30
(477) — about the **38th percentile**. **Sustaining the measured 3-week fit of +4.21%/week** gives
500 / 521 / 543 / 566 and a `+4` leg of **566**, between hi40 (586) and hi30 (567) — about the **65th
percentile**. **Sustaining the two-week realised North Kivu rate (+22.8%) with Ituri flat** would give a
week-52 national total near 700, just below hi80 (728) — about the **88th percentile**. Implied sustained
weekly ratios off the `+4` leg: (327/480)^(1/4) = **0.909 (−9.1%/week)** at lo90 and (854/480)^(1/4) =
**1.153 (+15.3%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 6 762/13 766 = **49.12%**,
lo50 6 995/14 173 = **49.35%**, median **49.57%**, hi50 7 293/14 621 = **49.88%**,
hi90 7 887/15 352 = **51.37%** — all within 0.07 points of or above the observed 49.183% (the lo90 pairing
sits 0.06 points below it, which is a property of pairing quantiles across two separately banded metrics
rather than of any path), and all far below the known-outcome CFR of **64.00%**.

## 4. Turning points (`forecasts/all/turning_points/2026-12-01.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 475 → 383 → 487 → 463 → 486 → 508 →
472 → 458 → 442 → 454 → **480**; week-on-week ratios **0.806, 1.272, 0.951, 1.050, 1.045, 0.929, 0.970,
0.965, 1.027, 1.057**; Rt proxies **1.124** (1 wk), **1.091** (3-wk fit), **1.036** (4 wk), **1.005**
(5 wk), **0.974** (6 wk), **0.986** (8 wk); log-linear fits **+4.21% (3 wk), +1.69% (4 wk), +0.25% (5 wk),
−1.24% (6 wk), −0.64% (8 wk)**. The per-test test (§3.2) puts national positivity at **13.08% against
10.71% a week earlier, on a 13.4% smaller sample base** — the opposite of a detection artefact — and the
epicentre has rotated completely: **Ituri −7.43%/week, North Kivu +11.80%/week and now 53.1% of national
cases**. **The current regime is mild growth of roughly +1.5% to +4%/week, having crossed over from a
shallow decline during weeks 47–48.** *Deaths:* weekly confirmed deaths 222 → 192 → 224 → 233 → 221 → 285 →
239 → 228 → 239 → 239 → **250**; ratios **0.865, 1.167, 1.040, 0.948, 1.290, 0.839, 0.954, 1.000, 1.046**;
measured weekly log-sd **0.1225** against cases' **0.0510** (ratio 2.40); fits **+2.28% (3 wk), +2.80%
(4 wk), +1.38% (5 wk), +0.06% (7 wk)**. **The death regime is the same crossover, slightly lagged and far
noisier: every short window is positive, and for the first time this autumn the death and case metrics
agree in sign on their 3- and 4-week fits.**

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **480**
cases, **250** deaths), not by the extreme touched; up-then-down paths that end net-flat are `plateau`.
Because the present regime is a mild *rise* for both metrics, the mapping is the mirror image of last
round's: continued mild growth is `continued_trend`; growth materially faster than now is
`reacceleration`; an arrest of the rise is `plateau`; a sustained net decline is `peak_decline`.
Bands are separated by **sustained weekly ratios ρ = (W(+k)/W(0))^(1/k)**, fixed in ρ across horizons.
Half-widths follow one rule applied to both metrics: the **lower** boundary (plateau ÷ peak_decline) is a
noise threshold at **exp(−0.60 σ_w)** using the metric's own measured weekly log-sd, and the **upper**
boundary (continued_trend ÷ reacceleration) is **max(exp(+0.60 σ_w), the metric's fastest short-window
growth fit rounded up)**, so that "the current regime persists" includes the fastest credible reading of
the current regime.

*Cases* (σ_w = 0.0510 ⇒ exp(±0.0306) = 0.970 / 1.031; fastest short-window fit +4.21% ⇒ 1.045):
* `peak_decline`: **ρ < 0.970** — a sustained decline steeper than −3.0%/week.
* `plateau`: **ρ ∈ [0.970, 1.000)** — the rise is arrested, endpoint net flat to marginally down.
* `continued_trend`: **ρ ∈ [1.000, 1.045)** — the present mild growth persists. Brackets the 3-week fit
  (1.0421), the 4-week fit (1.0169), the 5-week fit (1.0025) and the median path (1.0192).
* `reacceleration`: **ρ ≥ 1.045** — growth above +4.5%/week, i.e. faster than the fastest current reading.
* Level thresholds (480 × 0.970^k, 480, 480 × 1.045^k): `+1` **465.60 / 480.00 / 501.60`;
  `+2` **451.63 / 480.00 / 524.17**; `+3` **438.08 / 480.00 / 547.76**; `+4` **424.94 / 480.00 / 572.41**.

*Deaths* (σ_w = 0.1225 ⇒ exp(±0.0735) = 0.929 / 1.076; fastest short-window fit +2.80% < 1.076, so the
symmetric bound binds): `peak_decline` ρ < **0.929**; `plateau` **[0.929, 1.000)**; `continued_trend`
**[1.000, 1.076)**; `reacceleration` ρ ≥ **1.076**. Level thresholds: `+1` **232.25 / 250.00 / 269.00**;
`+2` **215.76 / 250.00 / 289.44**; `+3` **200.44 / 250.00 / 311.44**; `+4` **186.21 / 250.00 / 335.11**.
The death bands are 2.4× wider than the case bands in log terms, exactly as the measured volatilities
require; the consequence is that more of the death mass lands in `continued_trend` and `plateau` and much
less in the two extreme regimes.

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles **is already a
weekly rate** — the anchor is a Sunday, so every leg is a clean 7-day week and **no bridge conversion is
needed at `+1` this round** (last round required a proportional factor of 0.791 for cases and 0.785 for
deaths, which was the single approximation in the step; it is gone). The probability mass below each level
threshold is read off by linear interpolation on the quantile ladder, so **every path is classified**. The
`+1` backlog allowance of +8 is part of the *reported* week-49 rate and is therefore inside the
classification, as the specification requires (regimes are defined on the reported series, so reporting
artifacts can change them).

*Cases `+1`* (ladder 383, 422, 449, 457, 464, 470, 476, 482, 487, 493, 499, 505, 511, 518, 526, 534, 544,
579, 646 at p = 0.05…0.95):
P(W < 465.60) = 0.25 + 0.05 × (465.60 − 464)/(470 − 464) = 0.25 + 0.05 × 0.2667 = **0.2633**;
P(W < 480.00) = 0.35 + 0.05 × 4/6 = **0.3833**;
P(W < 501.60) = 0.55 + 0.05 × 2.60/6 = **0.5717**.
⇒ peak_decline **0.2633**, plateau 0.3833 − 0.2633 = **0.1200**, continued_trend 0.5717 − 0.3833 =
**0.1884**, reacceleration 1 − 0.5717 = **0.4283**. Rounded to **0.26 / 0.12 / 0.19 / 0.43** (sum 1.00).
*Cases `+2`*: P(<451.63) = 0.25 + 0.05 × 2.63/10 = **0.2632**; P(<480) = 0.40 + 0.05 × 3/8 = **0.4188**;
P(<524.17) = 0.65 + 0.05 × 1.17/11 = **0.6553** ⇒ **0.26 / 0.16 / 0.24 / 0.34**.
*Cases `+3`*: P(<438.08) = 0.20 + 0.05 × 5.08/13 = **0.2195**; P(<480) = 0.35 + 0.05 × 10/12 = **0.3917**;
P(<547.76) = 0.65 + 0.05 × 4.76/15 = **0.6659** ⇒ **0.22 / 0.17 / 0.27 / 0.34**.
*Cases `+4`*: P(<424.94) = 0.15 + 0.05 × 9.94/17 = **0.1792**; P(<480) = 0.35 + 0.05 × 3/14 = **0.3607**;
P(<572.41) = 0.65 + 0.05 × 5.41/19 = **0.6642** ⇒ **0.18 / 0.18 / 0.30 / 0.34**.
*Deaths `+1`* (ladder 188 … 384): P(<232.25) = 0.20 + 0.05 × 2.25/5 = **0.2225**; P(<250) = 0.40 + 0.05 ×
2/4 = **0.4250**; P(<269) = 0.60 + 0.05 × 4/5 = **0.6400** ⇒ **0.22 / 0.20 / 0.22 / 0.36**.
*Deaths `+2`*: P(<215.76) = 0.15 + 0.05 × 2.76/8 = **0.1673**; P(<250) = 0.40 + 0.05 × 4/5 = **0.4400**;
P(<289.44) = 0.70 + 0.05 × 4.44/8 = **0.7278** ⇒ **0.17 / 0.27 / 0.29 / 0.27**.
*Deaths `+3`*: P(<200.44) = 0.10 + 0.05 × 11.44/19 = **0.1301**; P(<250) = 0.40 + 0.05 × 3/8 = **0.4188**;
P(<311.44) = 0.75 + 0.05 × 1.44/13 = **0.7555** ⇒ **0.13 / 0.29 / 0.34 / 0.24**.
*Deaths `+4`*: P(<186.21) = 0.10 + 0.05 × 1.21/20 = **0.1030**; P(<250) = 0.35 + 0.05 × 7/9 = **0.3889**;
P(<335.11) = 0.75 + 0.05 × 7.11/16 = **0.7722** ⇒ **0.10 / 0.29 / 0.38 / 0.23**.

**Reading the result.** `continued_trend` rises monotonically with horizon for both metrics (cases
0.19 → 0.30; deaths 0.22 → 0.38) because the ρ-bands widen in level terms faster than σ grows, so a
multi-week average rate is a better-identified object than a single week. For **cases**, `reacceleration`
is modal at every horizon (0.34–0.43) — the mirror image of last round, where `peak_decline` was modal
throughout — and it is highest at `+1` (0.43) because a single week needs only to exceed 501.6 to clear a
+4.5% threshold when the median is already 493, whereas sustaining +4.5% for four weeks requires the
North Kivu surge to persist at close to its measured rate. `peak_decline` falls from 0.26 at `+1` to 0.18
at `+4`: a one-week dip below 465.6 is easy (week 48's own weekend printed at 0.761 of the weekday rate),
a four-week sustained decline of −3%/week is not, given a measured Ituri fall of −7.4% would have to
outweigh a measured North Kivu rise of +11.8% on a base where North Kivu is now the larger component. For
**deaths** the two "upward change" regimes together carry 0.56, 0.56, 0.58, 0.61 but the mass is far more
evenly spread, because the death ρ-bands are 2.4× wider — `peak_decline` collapses from 0.22 at `+1` to
0.10 at `+4` (a four-week sustained −7.1%/week in deaths is close to impossible with cases rising) while
`continued_trend` climbs to 0.38. Probabilities are point-in-time and need not be monotone; for cases
`reacceleration` dips from 0.43 at `+1` to 0.34 and then stays flat, which is the arithmetic of a
multiplicative threshold meeting a widening band.

## 5. Spillover (`forecasts/all/spread/2026-12-01.csv`)

**Event windows.** Both events are defined as occurring **after the information cutoff (2026-12-01) and by
`horizon_date`**, so the exposure windows are **5 / 12 / 19 / 26 days = 0.714 / 1.714 / 2.714 / 3.714
weeks**. Each neighbour is given a constant hazard λ of a first reported importation, with
cumulative P(+k) = 1 − exp(−λ × weeks), which is automatically non-decreasing.

**Evidence base at the anchor.**
* **No neighbour has reported a confirmed case since Uganda's last on 2026-06-21** — **161 case-free days**
  at the anchor and **163 at the cutoff**, with Uganda's outbreak declared over on 28 July 2026 and
  821 of 831 listed contacts having completed 21-day follow-up.
* **Exportation precedent in this outbreak**: Uganda (15 imported + 5 local, May–June), France (medevac,
  ended 24 June), Kenya (Nairobi; last confirmed case 19 October, `silent`), Nigeria (1 imported, Abuja,
  20 October, `silent`), Switzerland (medevac 26 October), United Kingdom (medevac from Bunia) and Germany
  (medevac from Bunia). **Seven of the eight events were air events to non-neighbours or medevacs; none is
  a land importation into a neighbour since June**, and the two African importations have both gone quiet.
  The country set in the repository is **unchanged** from last round.
* **DRC trajectory near each border (from §3.1/§3.5).** *Uganda-facing:* the decisive change is
  **Ariwara's reactivation on 23 November** — its first confirmation since 17 August, in a health zone that
  Africa CDC and WHO have repeatedly named, with Aru and Mahagi, as requiring sustained cross-border
  readiness; **Aru is active to 27 November** (it was 17 November last round); **Mutwanga active to
  29 November** inside the *growing* North Kivu component; Mahagi (4 November), Tchomia (29 October),
  Kambala (27 November). Unlike last round, the Uganda-facing axis sits inside a province (North Kivu)
  whose median path *rises* and a province (Ituri) whose border zones are reactivating even as its interior
  declines. *South-Sudan-facing:* **Watsa active to 28 November, Wamba to 28 November, Isiro 19 November**,
  plus Aru and Ariwara on the northern axis; Haut-Uélé's laboratory capacity is still constrained
  (**56 samples over three laboratories covering 23% of its health zones**) and its point-of-entry
  completeness is only **75% (12 of 16)**; and on **24 November a symptomatic Tanzanian traveller coming
  from Durba was intercepted at the Makoro point of control (Ramba/Dungu health zone), isolated, sampled
  and transferred**, with INSP noting that "foreign nationals continue to move through the affected health
  zones of this border area" — **no confirmation outcome is reported in the repository**, so it is treated
  as evidence of a live transit corridor, not as a case. *CAR-facing:* **Nord-Ubangi is 19 days without a
  confirmed case** (last 10 November) with **100% contact follow-up** every day of week 48; Bas-Uélé is
  **51 days silent**, holds 47–51 suspected patients in isolation, **intercepted and secured one body on
  29 November** and has 77% point-of-entry completeness. *Republic-of-the-Congo-facing:* **Sud-Ubangi
  `ended` and 68 days without a positive case**, still returning negative samples and at 80% point-of-entry
  completeness. *Rwanda-facing:* South Kivu remains `ended` since 29 May, **but Kibirizi (North Kivu)
  became the 69th affected health zone on 22 November**, extending the province's affected area southward
  within the one component of the national model that is growing. *Burundi-facing:* a **second mass
  organised movement — 1 008 Congolese refugees repatriated from the Chishebere and Busuma camps on
  26 November**, after 1 019 on 19 November, through South Kivu crossings whose point-of-entry reporting
  completeness is the country's lowest (**56%**). *Tanzania-facing:* no affected province adjoins Tanzania,
  but the Makoro interception is a dated instance of a Tanzanian national inside an affected border zone.
  *Angola/Zambia:* no affected province within ~1 500 km.
* **Movement and control.** Record traveller volumes with high screening: **139 602 in Ituri on
  29 November (97% screened, a figure the report itself calls a record)**, 94 791 in North Kivu (97%),
  75 577 in Haut-Uélé (99%), 16 445 in Tshopo (99%); report completeness 95% Ituri, 91% North Kivu, 80%
  Sud-Ubangi, 77% Bas-Uélé, 75% Haut-Uélé, **56% South Kivu**. The Ituri pillar confirmed its **74th and
  75th positive cases** on 25 November. Against this: **the Avakubi and Iga Barrière points of control
  remain non-functional because of insecurity**, and refusals of screening or handwashing fed by persistent
  rumours are listed first among the pillar's national bottlenecks.
* **Preparedness (WHO, 18 October, unchanged at the cutoff).** DRC and Kenya Priority 1A; **Uganda, CAR,
  South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B**; Angola, Ethiopia, Tanzania, Zambia
  Priority 2. Higher preparedness raises the probability that an importation is *detected and reported*
  while lowering the probability that it seeds local transmission; both effects are applied below.

**Adopted `+4` importation probabilities and the implied hazards** (λ from 1 − exp(−3.714λ) = P(+4)):
**Uganda 0.345** (λ = 0.11393), **South Sudan 0.205** (0.06178), **CAR 0.185** (0.05509), **Rwanda 0.080**
(0.02245), **Republic of the Congo 0.065** (0.01810), **Burundi 0.050** (0.01381), **Tanzania 0.022**
(0.00599), **Zambia 0.010** (0.00271), **Angola 0.007** (0.00189). Worked example (Uganda):
ln(0.655) = −0.423120, /3.714 = −0.1139257 ⇒ `+1` = 1 − exp(−0.714 × 0.1139257) = 1 − exp(−0.0813429) =
**0.078**; `+2` = 1 − exp(−0.1952687) = **0.177**; `+3` = 1 − exp(−0.3091944) = **0.266**.
Changes from last round: **Uganda 0.305 → 0.345** (+13%: Ariwara reactivated 23 November, Aru advanced
17 → 27 November, Mutwanga active to 29 November inside a growing province, and the national median path
now *rises* instead of falling — offset by 163 case-free days and Uganda's demonstrated contact-tracing
closure); **South Sudan 0.190 → 0.205** (+8%: Watsa and Wamba active to 28 November, Ariwara and Aru on the
northern axis, a documented third-country transit interception at Makoro on 24 November, and Haut-Uélé's
laboratory and point-of-control coverage still partial so the DRC-side signal understates the hazard);
**Rwanda 0.070 → 0.080** (+14%: Kibirizi newly affected on 22 November extends North Kivu transmission
southward, and North Kivu is the component the model raises — this is the first Rwanda increase of the
autumn); **Burundi 0.045 → 0.050** (+11%: a *second* mass repatriation, 1 008 persons on 26 November,
through crossings reporting at 56% completeness); **Tanzania 0.016 → 0.022** (+38% off a tiny base: the
Makoro interception is the first dated, repository-recorded instance of a Tanzanian national inside an
affected DRC border zone); **CAR 0.195 → 0.185** (−5%: Nord-Ubangi 19 days case-free with 100% contact
follow-up, Bas-Uélé 51 days silent and now securing intercepted bodies); **RoC 0.072 → 0.065** (−10%:
Sud-Ubangi 68 days case-free); **Zambia 0.010** and **Angola 0.007** unchanged. The net effect is a
**further rotation into the eastern and north-eastern arc, now extended southward to Rwanda**.

**Local transmission.** Conditional on a reported importation, local transmission requires unprotected
pre-detection exposure *and* enough remaining time for a secondary case to be confirmed. Of the importation
events in this outbreak, two produced detected local transmission (Uganda 5 local cases of 20; Kenya
secondary cases among already-quarantined contacts), giving a base conditional probability ≈ 0.33 — but
only in the limit of unlimited time. A horizon-dependent fraction of the cumulative importation probability
is therefore applied: **f(+1) = 0.20, f(+2) = 0.26, f(+3) = 0.31, f(+4) = 0.35**, times a country modifier
for detection/response capacity: **CAR and South Sudan ×1.25**, **RoC ×1.15**, **Burundi ×1.05**,
**Uganda and Tanzania ×0.95**, **Angola and Zambia ×0.90**, **Rwanda ×0.80**. Example (Uganda `+4`):
0.345 × 0.35 × 0.95 = **0.115**. Uganda keeps a modifier just below 1 despite its very strong contact
tracing because it is the only neighbour with a demonstrated local chain in this outbreak.

**`ANY_NEIGHBOUR` — dependence assumption.** The nine neighbour events share common drivers (the size and
geographic breadth of DRC transmission, regional movement intensity, and the common WHO readiness
programme), so they are **positively dependent** and independence overstates P(≥1). I therefore use
**ANY = max_i p_i + 0.70 × (P_independent − max_i p_i)**, a 30% shrinkage toward the maximum, which
satisfies the required bounds by construction. Worked example (imported, `+4`): Π(1 − p_i) = 0.655 × 0.795
× 0.815 × 0.920 × 0.935 × 0.950 × 0.978 × 0.990 × 0.993 = **0.333436**, so P_indep = **0.666564**;
max = 0.345; ANY = 0.345 + 0.70 × 0.321564 = **0.570**. Bounds: 0.345 ≤ 0.570 ≤ Σp_i = 0.969 ✓. The same
calculation gives **0.157 / 0.331 / 0.466 / 0.570** (imported) and **0.035 / 0.102 / 0.179 / 0.256**
(local).

**Drivers I could not assess:** no in-repo data on any neighbour's testing volume, alert rate or laboratory
capacity (Uganda's series stops at 28 July); no bilateral movement volumes for any border except the
DRC-side point-of-control totals quoted above; no repository statement on whether any neighbour currently
has suspected cases under investigation; **no outcome for the Tanzanian traveller intercepted at Makoro on
24 November**, which is why it is weighted as corridor evidence rather than as a near-miss importation;
and no regional prioritisation newer than 18 October, so the readiness inputs are six weeks old at the
cutoff.

## 6. Underreporting (`forecasts/all/underreporting/2026-12-01.csv`) — nowcast at 2026-11-29

Share of **true** cases (by onset) and deaths (by date of death) up to the anchor that is **never** reported
as confirmed. Reports still pending belong to §7.

1. **Observed-vs-plausible CFR.** Reported 6 082/12 366 = **49.183%**. Taking death ascertainment **0.725**
   and a true CFR of **40%**: true deaths = 6 082/0.725 = **8 389.0**; true cases = 8 389.0/0.40 =
   **20 972.4**; case reporting rate = 12 366/20 972.4 = **0.5896**. At a true CFR of 38%: 22 076.3 ⇒
   **0.5602**; at 42%: 19 973.8 ⇒ **0.6191**. Central **0.560–0.619, midpoint 0.5896**.
2. **Positivity rose on a smaller sample base — the decisive negative.** **10.71% → 13.08% (+22.1%
   relative) on 13.4% fewer samples** (4 239 → 3 669; 605.6 → 524.1 per reported day). Last round the same
   test was flat; the round before, −23%. A system testing less and finding proportionally more is losing
   ground on the infected pool.
3. **Validated suspects fell 6.9%** (483.4 → 449.9/day) and the validation rate fell **11.8% → 10.9%**
   *while confirmed cases rose 5.7%*. The suspect-detection funnel narrowed as transmission widened.
   Negative.
4. **Alert effort flat with perfect verification** — 4 095 → 4 138/day (+1.1%), **100% verification on
   every one of the seven days**, all validated suspects investigated. Neutral-to-positive.
5. **Sampling pipeline still in surplus but narrowing for a third week** — samples ÷ validated suspects
   **1.270 → 1.253 → 1.165**. No deferral stock is being built nationally, so no structural suppression;
   but the margin is thinning. Mildly positive, weakening.
6. **Contact follow-up fell to 79.11%** (week-48 mean) from about 81% in week 47 and 82.9% in week 46, with
   **North Kivu the weakest on all seven days (67.8–73.9%)** and Ituri at 73.7% on 28 November. Negative.
7. **Contact lists are unstable** — nationally 31 924 → 46 424 → 38 832 across the week, with a **one-day
   fall of about 7 100, mainly in Ituri (25 268 → 16 447)**. A list that loses a third of its names in a
   day is not tracking exposure reliably. Negative.
8. **North Kivu transmitted no alert data on 28 November** and returned on 29 November with **1 666
   alerts**, a 47% one-day rise in the national total. A named, dated, one-day blind spot in the province
   that now carries 53.1% of cases. Negative, bounded.
9. **But North Kivu's living-case pipeline started working** — new-sample positivity **2.7–4% → 12–22%**
   while post-mortem positivity eased **30–37% → 24–34%**. The province is no longer detecting only at
   death. Positive for the *direction* of ascertainment; simultaneously a signal that the undetected pool
   there is large. Net: mildly positive.
10. **Community-death share fell 65.6% → 62.8%** (157 of 250 confirmed deaths; 14 of 26 on 29 November
    alone). Mildly positive after two negative weeks.
11. **North Kivu burial swabbing improved markedly** — 57 of 58 bodies swabbed (22 Nov), 79 of 89 (27 Nov),
    71 burials with one failure (29 Nov) — against four bodies neither swabbed nor secured on 21 November.
    Positive for death ascertainment.
12. **But named swabbing failures persist, and INSP itself flags one as critical** — on **29 November the
    two lifeless bodies intercepted at Ituri's points of control were neither swabbed nor secured (0 of 2),
    "a critical health-security gap to be investigated"**, and the same day's report records **refusals of
    swabbing despite the initial agreement of families, "so deaths again escaped laboratory
    classification"**. Ituri's own burial record is volatile (51 of 83 with 42 swabbed on 23 November,
    48 of 74 with 9 swabbed on 25 November, 62 of 76 with 56 swabbed on 28 November). Negative.
13. **Laboratory capacity interrupted and recovered** — **Nizi and Lita suspended for insecurity on
    25 November** (13 of 15 Ituri laboratories), 14 of 15 on 24 November, **15 of 15 on 28 November**; but
    **65 samples under analysis on 27 November and 44 pending on 29 November**. Haut-Uélé's 56 samples ran
    over **three laboratories covering 23% of its health zones**. Mixed; the pending stock is a *delay*
    (§7), not a permanent loss.
14. **Geographic extent expanded again** — **69 of 178 health zones (38.8%)** and **249 of 3 104 health
    areas (8.0%)**, with **Kibirizi newly affected (22 Nov)** and **Ariwara reactivated (23 Nov)** after
    98 days. Newly affected units start under-ascertained. Negative, reversing last round's "frozen
    extent" positive.
15. **Point-of-entry detection is working at record volume** — a **record 139 602 travellers in Ituri on
    29 November with 97% screened**, the pillar's **74th and 75th positive cases** confirmed on
    25 November, completeness 95% Ituri and 91% North Kivu. Against it: **Avakubi and Iga Barrière
    non-functional for insecurity**, 56% completeness in South Kivu, and refusals fed by rumours listed
    first among national bottlenecks. Net positive.
16. **Out-of-network care eased** — **225 North Kivu patients (5 confirmed + 220 suspected) outside the
    treatment and transit network on 24 November**, alongside 601 hospitalised, against **240 of 599
    (40.1%)** on 20 November, and bed occupancy fell 82.7% → 67.6% as capacity expanded. Positive.
17. **The +314 Ituri death correction remains outside the series**, 30 bulletins old (check 5) — direct
    evidence that the routine death channel leaks.
18. **Pharmaceutical interventions take no ascertainment credit.** Vaccination expanded very substantially
    (North Kivu **6 800**, Ituri **4 819**, Haut-Uélé **5 474** at 86% coverage, Tshopo **15 964** at
    106.7% coverage, with a fresh 2 000-dose supply) and trial activity continues. This affects
    **transmission** (§3.5), not case or death **detection**, within the window.

**Signals I could not assess:** no in-repo estimate of the paucisymptomatic fraction; no serosurvey; no
capture–recapture; no explicit onset-to-report delay distribution (bearing on §7); no denominator for
suspected cases never tested, since the suspected-case columns of the daily file are stale at 2026-08-04;
no WHO weekly testing total for weeks 47–48, so the per-test comparison rests on INSP daily laboratory
lines only; and no WHO weekly situation report after number 27 (15 November), so there is no independent
assessment of national ascertainment for either of the two most recent weeks.

⇒ **DRC cases `reporting_rate` 0.585** (50% 0.498–0.667; 90% 0.368–0.772) ⇒ `underreporting_rate`
**0.415** (0.333–0.502; 0.228–0.632) and `underreporting_factor` **1.71** (1.50–2.01; 1.30–2.72).
**Cut from 0.600** on signals 2, 3, 6, 7, 8 and 14 — positivity up on less testing, validated suspects
down while cases rose, contact follow-up at 79.1% with North Kivu at 67.8–73.9%, a one-day alert blackout
in the largest province, and two health zones newly entering the denominator. Held up by signals 4, 5, 9,
15 and 16, which are measured and favourable. The CFR triangulation independently centres on **0.5896**
and the median is set just below it. The ladder is a **logit-normal** with logit(0.585) = ln(1.409639) =
**0.343334** and **σ = 0.52** (last round 0.50) — **widened one notch**, because a regime change makes the
*level* of ascertainment less well identified than in a stable phase; the 90% legs are widened by hand from
the logit-normal's 0.375/0.768 to **0.368/0.772** to carry the unmeasurable signals (7, 8, 12, 14).

**DRC deaths `reporting_rate` 0.725** (0.659–0.782; 0.545–0.860) ⇒ **0.275** (0.218–0.341; 0.140–0.455)
and factor **1.38** (1.28–1.52; 1.16–1.83). Ladder: logit(0.725) = ln(2.636364) = **0.969401**,
**σ = 0.46** (last round 0.45), 90% legs widened from 0.553/0.849 to **0.545/0.860**. Cut only a
half-notch from 0.730 — far less than cases — because the death-side evidence is genuinely two-sided this
round: **against**, the 0-of-2 unswabbed intercepted bodies that INSP calls a critical gap, the recorded
swabbing refusals "so deaths again escaped laboratory classification", Ituri's 9-of-74 swab day
(25 November) and the still-withheld **+314**; **for**, North Kivu's recovery to 57 of 58 and 79 of 89
bodies swabbed, the community-death share falling 65.6% → 62.8%, and post-mortem confirmation remaining a
functioning channel at 24–34% positivity.

Factor legs mirror correctly: 1/0.585 = **1.71** (median), 1/0.667 = **1.50** is the *lo50*,
1/0.498 = **2.01** the *hi50*, 1/0.772 = **1.30** the *lo90*, 1/0.368 = **2.72** the *hi90*; and for deaths
1/0.725 = 1.38, 1/0.782 = 1.28, 1/0.659 = 1.52, 1/0.860 = 1.16, 1/0.545 = 1.83.

**Arithmetic closure.** Implied true CFR = (6 082/0.725)/(12 366/0.585) = 8 389.0/21 138.5 =
**39.686%** against the reported 49.183%; and 0.39686 × (0.725/0.585) = 0.39686 × 1.239316 =
**0.491825** = the observed 0.49183 ✓ — the reported CFR is the true CFR times the death:case ascertainment
ratio. Last round the pair was 0.730/0.600 = 1.216667 with an implied true CFR of 40.355%; this round the
ascertainment ratio **widens to 1.239316** (because case ascertainment was cut more than death
ascertainment) while the reported CFR rose only 0.084 points, so the implied true CFR falls to **39.69%** —
still inside the 38–42% range used in triangulation step 1 and within 0.7 points of the figure that has
held for five consecutive rounds.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast); had it applied, 3 525 persons tested
for 20 confirmed cases with 821 of 831 contacts completing follow-up would imply a reporting rate near
0.90. **Kenya, Nigeria, Switzerland, the UK and Germany likewise emit no row** — none is a land-border
neighbour and none is the forecast country.

## 7. Late reporting for the 2026-11-29 cohort (`forecasts/all/future_underreporting/2026-12-01.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **23–29 November 2026**, restricted to those that will *eventually* be reported as confirmed.
All three quantities are fractions **of that eventually-reported cohort**, which is what makes the
coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid. Basis unchanged from
previous rounds.

**Right-truncation as seen on 2026-12-01.** INSP dailies cover data dates through **29 November** (sitrep
N°199, published 30 November), and N°193–199 cover **all seven days of the cohort week without a gap** —
the first fully observed cohort week since the anchor stopped falling on a Sunday. Last round two of seven
days were entirely unobserved and a weekend at that. The binding truncation for an onset-dated cohort
remains the **onset-to-confirmation delay**, but the *observational* component of the uncertainty is
materially smaller, which is carried as **narrower bands** (≈15% at week 0), not as a shift in the centre.

**Delay evidence available (and what is missing).**
* *The sampling surplus persists but narrows for a third week:* samples ÷ validated suspects **1.165**
  against 1.253 and 1.270. Suspects validated but not sampled within the day are by construction confirmed
  later; that drag is still absent nationally, but the cushion is thinner.
* *Analytical throughput fell:* **524.1 against 605.6 samples per reported day (−13.4%)**, and unlike last
  round there is a **dated pending stock**: **65 Ituri samples under analysis on 27 November** and
  **44 pending on 29 November** (193 received, 149 tested), plus three under analysis in North Kivu on
  27 November. Slower.
* *A dated, resolved laboratory interruption:* **Nizi and Lita suspended for insecurity on 25 November**
  (13 of 15 Ituri laboratories), 14 of 15 on 24 November, **all 15 functional on 28 November**. A short
  suspension produces batchy arrivals in the following week rather than permanent loss.
* *A dated, resolved reporting interruption:* **North Kivu transmitted no alert data on 28 November** and
  returned on 29 November with 1 666 alerts, lifting national alerts 47% in a day. The suspects validated
  from that backlog are confirmed in week 49.
* *The front of the cascade is complete:* **100% verification on every one of the seven reported days** and
  all validated suspects investigated.
* *A persistent provincial drag channel:* **Haut-Uélé's 56 samples spread over three laboratories covering
  23% of its health zones** (28 November), with only 12 of 16 points of control reporting.
* *A dragged, batchy backfill channel is still documented on the death side* — the **29 October Ituri
  harmonisation of 314 deaths, printed 30 October and withdrawn 31 October**, still outside the series
  30 bulletins later.
* *Slightly fewer confirmations are now made at death:* **157 community post-mortem confirmations against
  480 case confirmations over 23–29 November (32.7%)**, down from 35.5% last round. For that share the
  onset-to-confirmation delay is essentially the onset-to-death interval, so a smaller share *shortens* the
  case curve, partially offsetting the slower laboratory step.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curves below are structural constructions anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and are flagged as the largest single
  judgement in this deliverable.

**Case delay curve adopted — slowed to a median of 4.65 days** (last round 4.45): the laboratory step is
measurably slower (volume −13.4%, a 44-sample pending stock at the anchor, a two-day laboratory suspension,
a one-day provincial reporting blackout) and that outweighs the smaller post-mortem share of confirmations
(35.5% → 32.7%).
F(0)=0.030, F(1)=0.092, F(2)=0.185, F(3)=0.306, F(4)=0.428, F(5)=0.546, F(6)=0.644, F(13)=0.945,
F(20)=0.982, F(27)=0.9925, F(34)=0.9965. Averaging over the seven onset days (onset on day *j* has 6 − *j*
days available at the week's end):
share confirmed by **2026-11-29** = (0.644+0.546+0.428+0.306+0.185+0.092+0.030)/7 = 2.231/7 = **0.319**
⇒ `unreported_this_week` = **0.681**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.301/7 = 0.043/day) gives 0.687, 0.730, 0.773, 0.816, 0.859, 0.902, 0.945, mean 5.712/7 = **0.816**.
By `+2` (14–20 days, step 0.0052857) the mean is F(17) = **0.966**; by `+3` (21–27, step 0.0015) it is
F(24) = **0.988**; by `+4` (28–34, step 0.00057143) it is F(31) = **0.995**.
⇒ `still_unreported_fraction` **0.184 / 0.034 / 0.012 / 0.005** and `late_report_fraction`
**0.497 / 0.150 / 0.022 / 0.007**.
Identity on the median scenario: 0.497 + 0.150 + 0.022 + 0.007 + 0.005 = **0.681** ✓

**Death delay curve adopted — improved this round.** Deaths are dated by date of death and the cohort's
seven observed days split **37.2% facility / 62.8% community** (the 250 confirmed deaths of
23–29 November: 93 in treatment centres, 157 community post-mortem), against 35.7%/64.3% last round. A
facility death is a death in an already-confirmed patient and enters the same day's bulletin (facility
F(0) ≈ 0.86, F(1) ≈ 0.95, F(2) ≈ 0.975, F(3) ≈ 0.99, F(4) ≈ 0.995, F(5) ≈ 0.998, F(6) ≈ 1.00); a community
death requires a post-mortem swab and a result (community F(0) ≈ 0.25, F(1) ≈ 0.58, F(2) ≈ 0.80,
F(3) ≈ 0.876, F(4) ≈ 0.916, F(5) ≈ 0.941, F(6) ≈ 0.954 — the same two component curves as previous rounds,
re-blended at the new weights). Blending at 0.372/0.628: F(0)=0.4769, F(1)=0.7176, F(2)=0.8651,
F(3)=0.9184, F(4)=0.9454, F(5)=0.9622, F(6)=0.9711 ⇒ same-week share = 5.856780/7 = **0.8367**, trimmed to
**0.818** for the **withheld +314**, the **0-of-2 unswabbed bodies intercepted at Ituri's points of
control on 29 November**, the **recorded swabbing refusals of 29 November**, and **Haut-Uélé's
three-laboratory constraint** ⇒ `unreported_this_week` = **0.182** (last round 0.190 — an improvement,
driven by North Kivu's burial-swabbing recovery and by the cohort week being fully observed).
The residual decays with the same batchy shape as previous rounds (residual ratios 0.297 / 0.149 / 0.080 /
0.040 of the week-0 residual), giving `still_unreported_fraction` **0.054 / 0.027 / 0.015 / 0.007** and
`late_report_fraction` **0.128 / 0.027 / 0.012 / 0.008**; cumulative reported shares **0.818, 0.946, 0.973,
0.985, 0.993**.
Identity: 0.128 + 0.027 + 0.012 + 0.008 + 0.007 = **0.182** ✓

**Why deaths are much less truncated than cases, and why they improved while cases slowed:** the death
cohort is indexed by an event that is itself the detection trigger for nearly two-thirds of it and that
occurs inside a treatment centre for the rest, whereas the case cohort is indexed by an event (onset) that
precedes every step of the detection cascade. Deaths moved **0.190 → 0.182** because the community share of
the cohort fell by 1.5 points and because North Kivu's swabbing recovered inside the cohort week; cases
moved **0.669 → 0.681** because the laboratory step slowed and left a measurable pending stock at the
anchor.

**Intervals.** Quantiles are built from 19 scenarios indexed by delay-curve speed (median **3.4 days** at
the fast end, **7.2 days** at the slow end) with a second, orthogonal driver for tail shape — fast
laboratory catch-up (evidenced by the 1.165 sampling ratio, 100% verification on all seven days, and all 15
Ituri laboratories functional again on 28 November) against a dragged batch backlog (evidenced by the 44
pending Ituri samples, the two-day Nizi/Lita suspension, North Kivu's 28 November alert blackout,
Haut-Uélé's three laboratories, and the 314-death harmonisation printed and withdrawn within 24 hours).
**Bands at the week-0 level are ~15% narrower than last round** (deviation ladder scaled ×0.85) because
**all seven of the cohort's days are observed**, against five of seven last round. Because the map from
scenario to *incremental* `late_report_fraction` is non-monotone (a slower curve both delays and flattens
the arrivals), the identities hold exactly on each scenario but only approximately at the quantile level,
as the specification allows. Note that `late_report_+1` is **narrowly banded** (cases 0.419–0.593) because
it is hump-shaped in the scenario driver: a fast curve leaves less to arrive in `+1` because more already
arrived in week 0, and a slow curve leaves less because it has not yet arrived.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
0.368 ≥ 0.144 ≥ 0.062 ≥ 0.028; cases median 0.184 ≥ 0.034 ≥ 0.012 ≥ 0.005; cases lo90
0.093 ≥ 0.014 ≥ 0.005 ≥ 0.002; deaths hi90 0.152 ≥ 0.095 ≥ 0.059 ≥ 0.036; deaths median
0.054 ≥ 0.027 ≥ 0.015 ≥ 0.007; deaths lo90 0.023 ≥ 0.011 ≥ 0.006 ≥ 0.002) and never exceeds
`unreported_this_week` at the same level. All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
   as the Numbers file: each of the 19 leg quantiles **is** a weekly rate (every leg is a clean 7-day week
   because the anchor is a Sunday), and the mass below each level threshold is interpolated, so every path
   is classified, not the median (§4 shows the full `+1…+4` arithmetic for both metrics). **Changed from
   last round:** the proportional bridge conversion at `+1` (factors 0.791 and 0.785) is **gone** — the one
   approximation in the step has been eliminated by the calendar. W(0) moves 445 → **480** (cases) and
   247 → **250** (deaths); the ρ-bands are **re-centred on growth** (`continued_trend` becomes
   [1.000, 1.045) for cases and [1.000, 1.076) for deaths) and their half-widths are set by one explicit
   rule — lower boundary at exp(−0.60 σ_w), upper boundary at max(exp(+0.60 σ_w), fastest short-window
   growth fit) — applied to each metric's own measured weekly log-sd (cases 0.0510, deaths 0.1225). The
   median path's weekly ratios (1.0271, 1.0020, 1.0202, 1.0278; Rt ≈ 1.04) sit **inside the
   `continued_trend` band at every horizon**, which is why `continued_trend` climbs to 0.30 (cases) and
   0.38 (deaths) at `+4`; `reacceleration` is modal for cases at every horizon because the band's upper
   edge (+4.5%/week) is only just above the measured three-week fit (+4.21%).
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   30 November – 27 December**, at the §6 pair (cases **0.585**, deaths **0.725**). The assumption is
   weaker than usual and is stated as such: the samples-to-suspects ratio has fallen three weeks running
   (1.270 → 1.253 → 1.165) and positivity has risen (10.58 → 10.71 → 13.08%), so ascertainment is more
   likely drifting *down* than up — which would mean the reported counts understate the true rise, and is
   one reason the case bands are not narrowed in proportion to the halved measured volatility. Crucially,
   the §6 **downgrade** of case ascertainment and the §3 **upgrade** of the case path are the *same*
   observation seen twice: rising positivity on a shrinking sample base means both that incidence is rising
   and that detection is losing ground. The reported death-to-case relationship is kept consistent with the
   different ascertainment of the two metrics: the implied true CFR is **39.686%** and the reported CFR is
   exactly 0.39686 × (0.725/0.585) = **49.183%**; the forecast cumulative CFR at `+4` is **49.572%**, which
   would require the ascertainment ratio to drift from 1.239316 to 0.49572/0.39686 = **1.2491**, i.e.
   **+0.8%** — and I explicitly do **not** attribute that to an ascertainment change. It is the arithmetic
   of a forward weekly death:case ratio of 0.520 sitting above the cumulative stock ratio of 0.492. Death
   bands stay wider and **skewed upward**, justified by the single dated quantity, the withheld **+314**.
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
   arrive, §7 the delay among those that do. The implied share of the **cohort's true** cases reported by
   `+k` is `reporting_rate × (1 − still_unreported_+k)` = 0.585 × (0.816, 0.966, 0.988, 0.995) =
   **0.477 / 0.565 / 0.578 / 0.582**, converging on the §6 asymptote **0.585**; for deaths
   0.725 × (0.946, 0.973, 0.985, 0.993) = **0.686 / 0.705 / 0.714 / 0.720**, converging on **0.725**. At
   the week's end the cohort stands at 0.585 × 0.319 = **0.187** of true cases and 0.725 × 0.818 =
   **0.593** of true deaths already reported. All are plausible: the case figure at `+1` (0.477) is below
   the stock-wide rate because a one-week-old cohort is still filling in, and nothing exceeds its asymptote.
4. **Late reporting ↔ numbers.** The late reports arriving inside the horizon intervals are part of the
   reported counts in §3.1. §7's `late_report_fraction` of **0.497** says that roughly half of the week-48
   cohort's eventual confirmations print inside the `+1` leg as ordinary backfill, which is already the
   dominant part of that leg's 493. **This round, unlike last, an explicit extra backlog allowance of +8 is
   added at `+1`** — and it is the *same* evidence that slows the §7 case curve from 4.45 to 4.65 days:
   the **44 Ituri samples pending on 29 November**, the **two-day Nizi/Lita suspension** and **North Kivu's
   28 November alert blackout**. The two deliverables carry one assumption, not two: §7 says the week-48
   cohort is more truncated than last week's, and §3.5 says the resulting catch-up prints inside week 49.
   The allowance is confined to `+1` because the cause is a one-off stock (contrast last round's structural
   Haut-Uélé/Tshopo re-basing, which was carried in every week and is **not** repeated — Haut-Uélé printed
   30 in week 48, close to its four-week mean, so no suppression allowance is warranted). The recent rise
   (442 → 454 → 480) is read in light of §7: because the §7 case curve was **slowed**, part of week 48's
   print could in principle be week-47 backfill — but §3.2 rules that out, because a backfill-driven rise
   would show *more* samples, and samples fell 13.4%.
5. **Spillover ↔ the rest.** The spillover file uses the **same anchor (2026-11-29)** and the same hotspot
   read. The §3.5 component model feeds each neighbour directly: the **Nord-Kivu +7%/week** component is
   why **Uganda** (Mutwanga active to 29 November) and, for the first time, **Rwanda** (Kibirizi newly
   affected on 22 November, extending the province southward) both rise; the **Ituri −5.5%/week**
   component would pull the Uganda-facing hazard down, but its *border* zones are moving the other way —
   **Ariwara reactivated 23 November, Aru active to 27 November, Kambala to 27 November** — which is why
   Uganda nets the largest increase of the round (+13%); the **Haut-Uélé flat-at-30** component, with
   Watsa and Wamba active to 28 November and a documented third-country transit interception at Makoro on
   24 November, is why **South Sudan** rises (+8%); the **Bas-Uélé + Ubangis ≈1** component, with
   Nord-Ubangi 19 days case-free at 100% contact follow-up and Bas-Uélé 51 days silent and now securing
   intercepted bodies, is why **CAR falls** (−5%) and **RoC falls** (−10%, Sud-Ubangi 68 days case-free);
   **Tshopo's small re-based level** is interior and bears on no neighbour. The §4 regime mass feeds the
   spillover tails quantitatively as well as qualitatively: with case `reacceleration` at 0.34–0.43 and
   `continued_trend` at 0.19–0.30 — i.e. **0.53–0.64 of the mass on growth at every horizon** — the
   hazards are raised across the eastern arc rather than held, which is the single clearest difference from
   the last four rounds, in each of which a declining median path argued for flat or falling hazards.

## 9. Self-check

* **Files written** (none overwrites a previous round):
  `forecasts/all/numbers/2026-12-01.csv` (**16** rows), `forecasts/all/turning_points/2026-12-01.csv`
  (**40**), `forecasts/all/spread/2026-12-01.csv` (**80**), `forecasts/all/underreporting/2026-12-01.csv`
  (**6**), `forecasts/all/future_underreporting/2026-12-01.csv` (**18**).
* **Shared frame identical everywhere:** `forecast_date` 2026-12-01; `anchor_date` 2026-11-29;
  `days_from_anchor` 7 / 14 / 21 / 28; `horizon_date` 2026-12-06 / 12-13 / 12-20 / 12-27;
  `current_week_ending` 2026-11-29 with `horizon_week_ending` = the same four dates.
* **Numbers:** interval ladders ascending at every row; cumulative ≥ anchor (min 12 749 > 12 366 for cases;
  6 270 > 6 082 for deaths) and non-decreasing across horizons at every quantile (e.g. cases lo90
  12 749 ≤ 13 102 ≤ 13 439 ≤ 13 766; hi90 13 012 ≤ 13 720 ≤ 14 498 ≤ 15 352; deaths lo90
  6 270 ≤ 6 442 ≤ 6 605 ≤ 6 762; hi90 6 466 ≤ 6 892 ≤ 7 365 ≤ 7 887); `+1` cumulative = anchor + `+1` new
  at **every** quantile by construction (12 366 + 383 = 12 749 … 12 366 + 646 = 13 012); all values
  non-negative integers.
* **Turning points:** `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` at all eight metric × horizon cells
  (cases: 0.19+0.81, 0.24+0.76, 0.27+0.73, 0.30+0.70 with 0.12+0.26+0.43 = 0.81, 0.16+0.26+0.34 = 0.76,
  0.17+0.22+0.34 = 0.73, 0.18+0.18+0.34 = 0.70; deaths: 0.22+0.78, 0.29+0.71, 0.34+0.66, 0.38+0.62 with
  0.20+0.22+0.36 = 0.78, 0.27+0.17+0.27 = 0.71, 0.29+0.13+0.24 = 0.66, 0.29+0.10+0.23 = 0.62). Regimes are
  defined on **new** cases and **new** deaths; each metric uses its own series and its own measured
  volatility; probabilities come from the Numbers distribution and are non-monotone where the arithmetic
  makes them so (cases `reacceleration` 0.43 → 0.34 → 0.34 → 0.34).
* **Spillover:** non-decreasing across `+1..+4` for all 20 series; `local_transmission ≤ imported_case`
  everywhere (tightest: Uganda `+4` 0.115 ≤ 0.345); `ANY_NEIGHBOUR` within bounds at all eight cells
  (imported `+4`: 0.345 ≤ 0.570 ≤ 0.969; local `+4`: 0.115 ≤ 0.256 ≤ 0.364; imported `+1`:
  0.078 ≤ 0.157 ≤ 0.206; local `+1`: 0.015 ≤ 0.035 ≤ 0.045).
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` with bounds swapped, verified at the median and at lo90/hi90 for both metrics
  (cases 1 − 0.772 = 0.228 and 1/0.772 = 1.30; deaths 1 − 0.860 = 0.140 and 1/0.860 = 1.16).
* **Late reporting:** medians satisfy both identities (cases 0.497+0.150+0.022+0.007+0.005 = 0.681;
  deaths 0.128+0.027+0.012+0.008+0.007 = 0.182); `still_unreported` non-increasing in *k* at every quantile
  level and never above `unreported_this_week`; all fractions in [0, 1].
* **Traceability:** every current-outbreak figure in this file traces to a repository file named in §1, and
  every CSV value traces to the arithmetic shown in §3.5–§3.7 (Numbers), §4 (turning points), §5
  (spillover), §6 (underreporting) or §7 (late reporting).
