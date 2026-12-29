# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-12-29

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**. Repository
data only; no internet, no code execution; every current-outbreak figure traces to a file listed in §1 and
every parameter is derived by hand with the arithmetic shown. `forecasts/all/*/2026-12-22.csv` and
`reasoning/2026-12-22_all-forecast.md` are the previous round and are **scored** (§3.4), not copied. There
is no `prior_forecasts/` mount this session; the previous round is read in-repo.

**Headline this round — three structural changes.** (1) **The cohort week is fully observed for the first
time**: the daily series runs to **25 December** and INSP sitreps **N°226 and N°227** supply 26 and
27 December, so week 52 (21–27 December) needs **no Sunday nowcast** — the single largest recurring bias of
the last four rounds is removed. (2) **A dated retrospective batch landed on 26 December**: the national
cumulative moved **14 001 → 14 082** while the day's notified new cases were **47**, and deaths
**7 066 → 7 114** against **34** notified — an extra **+34 cases / +14 deaths**, of which **+33 / +14 is
North Kivu**. On the reported-cumulative basis week 52 is therefore **432 cases / 260 deaths** against week
51's **431 / 244**; on the notified basis it is **398 / 243**. (3) **Ebola was confirmed on the island of
Kisanga at Kisangani (Tshopo) after more than 30 community deaths, announced on 26 December, with no case
number communicated** and with the province's published figures recording **no new confirmed case that
day** — the largest identified block of unreported burden in the file, landing in a province whose burial
pillar took **no post-mortem swab at all on 26 December** (80 alerts carried over, 73 deferred). The two
provinces have now fully swapped roles: **Ituri is collapsing (187 → 153 → 141 → 107, four-week
log-linear fit −16.11%/week)** while **North Kivu is growing again (271 → 272 → 284 → 317, +5.27%/week on
the reported basis, +1.85% on the notified basis)** and carries **317/432 = 73.4%** of national weekly
cases at a provincial case fatality of **57.3%** against Ituri's **47.9%**. **Beni is the engine**:
+108 cases in week 51 and **+128 in week 52**, cumulative **1 609 / 1 052 (CFR 65.4%)**, with contact
follow-up at **60.1%** and **1 107 contacts never seen**, **57–80 burial alerts deferred a day**, and new-
sample positivity in the province rising to a week mean of **16.3% (173 of 1 062)** and **21% on
27 December** on *smaller* sample volumes. Against that, the one genuine intervention signal of the round:
**North Kivu's vaccination throughput tripled, from ~1 033 persons in week 51 to 3 540 in week 52**
(66.7% of the cumulative at Beni; 3 277 contacts reached), though **only 131 of the 14 500 doses received
remain** and the pillar reports a **rupture of financing and of supply**, with **Haut-Uélé's campaign
stopped for want of doses**. The median case path is set at **−3.09%/week (implied Rt ≈ 0.934)** —
slightly steeper than the backward fits, because the national curve is now the sum of a −12%/week province
at 25% weight and a flat province at 73% weight — and the median death path on a lagged death:case ratio
of **0.585** at **−2.81%/week (Rt ≈ 0.940)**. On spillover the eastern arc is raised again, modestly:
**Uganda 0.350 → 0.360** (Beni accelerating on the Kasindi axis, a point-of-control strike at
Beni/Oicha/Mabalako, intercepted bodies and refusals of sampling at Mahagi) and **South Sudan
0.220 → 0.232** (Haut-Uélé notified **one new confirmed case at Watsa on 27 December, a death explicitly
described as imported from Beni**).

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/suspects-in-isolation, 2026-05-14 → **2026-12-27** (line 220). New rows since last round: 12-19 **13 637 / 6 843**, 12-20 **13 709 / 6 879**, 12-21 **13 759 / 6 917**, 12-22 **13 828 / 6 955**, 12-23 **13 875 / 6 974**, 12-24 **13 946 / 7 021**, 12-25 **14 001 / 7 066** (recoveries 3 945; suspects in isolation 846). **The 2026-12-26 and 2026-12-27 rows exist but carry blanks in both confirmed columns** (12-26 has only suspects-in-isolation 229; 12-27 has recoveries 3 963 and suspects 900) — verified directly. Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Confirms `latest_date` **2026-12-25**, `latest_value` **14 001** cases / **7 066** deaths / **3 945** recoveries / **846** suspects in isolation. The `insp_fallback` / `insp_gap_fallbacks` blocks carry **2026-12-26** (sitrep **N°226**, `insp.cd/sitrep-n226-mve-bdbv-26-12-2026/`) with cases **"47"** / deaths **"34"**, and **2026-12-27** (sitrep **N°227**) with **"59" / "26"**: these are **daily increments, not cumulatives**, which is why the combined file left them blank. The `github_parser_conflicts` block proves the pattern on thirteen of fourteen December comparisons (12-19 parser 71 = 13 637 − 13 566; 12-20 **72**; 12-21 **50**; 12-22 **69**; 12-23 **47**; 12-25 **55**; deaths 12-19 **43**, 12-20 **36**, 12-21 **38**, 12-22 **38**, 12-23 **19**, 12-25 **45** — all exact). The single exception is **12-24 deaths: parser 43 against a GitHub increment of 47 (7 021 − 6 974), a −4 gap** flagged in §2.1 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21** ⇒ **187 case-free days at the anchor, 191 at the cutoff** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots: 20 confirmed, 2 deaths, **15 imported + 5 local**, 831 contacts listed, 821 completing 21-day follow-up, 3 525 persons tested. The only data-anchored local:imported ratio available |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1395–1403, `last_confirmed_case_date` **2026-12-27**, `active`): sitreps **N°220–N°227** for reporting days 20–27 December with per-province splits (table in §3.1); **cumulative national total 14 082 confirmed cases and 7 114 confirmed deaths on 26 December and 14 141 / 7 139 on 27 December (CFR 50.5%)**, in both cases "across eight affected provinces … and **69 of 178 affected health zones (38.8%), covering 249 of 3 104 health areas (8.0%)**". Province records: **Ituri** (l. 2793) `active` **12-27**, cumulative **8 853 / 4 245 (CFR 47.9%)**, 28 of 36 zones (77.8%); **North Kivu** (l. 8262) `active` **12-27**, **4 515 / 2 588 (CFR 57.3%)**, 18 of 34 zones (52.9%), **31.9% of the national total**; **Haut-Uélé** (l. 23704) `active` **12-27** — **one new confirmed case at Watsa (Moku health area), a patient who had died, explicitly described as imported from Beni, with 20 contacts identified**; **Tshopo** (l. 24495) `active` **12-24**, **125 / 41** and unchanged on 27 December; **Bas Uélé** (l. 28379) `ended` 10-09; **Nord Ubangi** (l. 30355) `ended`, last case **11-10**; **Sud Ubangi** (l. 29881) `ended` 09-22; **South Kivu** (l. 12558) `ended` 05-29. Zones: **Beni** (l. 15281) `active` 12-27, **1 609 / 1 052 (65.4%)** against **1 481 / 964** on 12-20 and **1 373 / 893** on 12-13; **Mutwanga** (l. 29402) 12-27, **303 / 145** against **270 / 123** on 12-20; **Bunia** (l. 5992) 12-27, 2 342 / 872; **Rwampara** (l. 4814) 12-27; **Katwa**, **Oicha**, **Kyondo**, **Kalunguta**, **Vuhovi**, **Butembo**, **Lubero**, **Mandima**, **Lita** all 12-27; **Mabalako** 12-26; **Mambasa** 12-26; **Nizi** 12-26; **Musienene** 12-25; **Mangala** 12-25; **Makiso-Kisangani** 12-24; **Mongbwalu** 12-24; **Kabondo** 12-22; **Komanda** 12-21; **Watsa** (l. 30864) **12-27**; **Isiro** 12-23; **Ariwara** (second episode, l. 30948) 12-19; **Nia-Nia** 12-20; **Kilo**, **Wamba**, **Pawa** 12-14; **Bambu** 12-13; **Rimba**, **Biena**, **Drodro** 12-02; **Mahagi** (l. 30580) **12-01**; **Aru** (l. 13214) 11-27; **Kambala** 11-27; **Kibirizi** (l. 30917) **11-22**; **Bafwasende** 11-12; **Wapinda** 11-10. Country records (**8 only, unchanged; no new country record appeared**): **Uganda** (l. 6254) **`ended` 2026-06-21**; **Kenya** (l. 30111) `silent` 10-19; **Nigeria** (l. 30470) `silent` 10-20; France `ended`; Germany, Switzerland, United Kingdom medevac records |
| `data/npi-summaries/npi_summary.json` | **Alert record (l. 1273)** — 21 Dec **5 649** alerts (5 504 living, 145 deaths), 100% verified, **493 (8.7%) validated**, 358 investigated (72.6%), **221 transferred**; 22 Dec **5 665** (5 521/144), **462 (8.2%)**, 393 (85.1%), **259**; 23 Dec **5 949** (5 767/182), **517 (8.7%)**, 394 (76.2%), **232**; 24 Dec **5 362** (5 169/193), **585 (10.9%)**, 403 (68.9%), **238**; 25 Dec **4 150** (4 016/134), **291 (7.0%)**, 231 (79.4%), **124**; 26 Dec **5 006** (4 838/168), **466 (9.3%)**, 382 (82.0%), **232**; 27 Dec **3 953** (3 838/115), **361 (9.1%)**, 282 investigated. **Contact record (l. 2765)** — 20 Dec **77.4% (21 343/27 561)**, 21 Dec **78.6% (24 137/30 712)**, 22 Dec **80.9% (21 385/26 443)**, 23 Dec **78.9% (24 486/31 038)**, 24 Dec **80.2% (20 980/26 150)**, 25 Dec **84.5% (6 502/7 698) excluding North Kivu**, 26 Dec **80.0% (19 280/24 106) excluding Haut-Uélé**, 27 Dec **71.2% (16 400/23 018)**. **Laboratory record (l. 5341)** — North Kivu new-sample positivity 20 Dec **28% (31/112)** on 236 received with none pending; 21 Dec **18% (20/112)** on 249/249; 22 Dec **16% (30/192)** on 321; 23 Dec **13% (25/190)** on 335 received / 309 analysed; 24 Dec **19.2% (34/177)** on 372/315; 25 Dec **13% (23/178)** on 289/287; 26 Dec **17% (16/96)** on 237/230; 27 Dec **21% (25/117)** on 238 received / 208 analysed (**30 in progress**), notably Beni 78 samples, Mabalako 53, Mutwanga 30, Vuhovi 18. Ituri 20 Dec **16.5% (18/109)** on 245; 21 Dec **8.6% (9/105)** on 241; 22 Dec **16.9% (15/89)** on 183; 23 Dec **13.0% (13/100)** on 216; 24 Dec **12.1% (11/91)** on 192; 25 Dec **11.9%** on 186; 26 Dec **9.5% (8/84)** on 217; 27 Dec **9.0% (7/78)** on 186. **Burial record, Ituri (l. 4073)** — 20 Dec 76 alerts, 56 burials (74%), **61 of 66 swabbed (8 failures)**, 12 deferred; 21 Dec 53 alerts, 34 burials (64%), **42 of 50 (7 failures)**, 12 deferred; 22 Dec 81 alerts, 59 (73%), **58 of 73 (15 failures)**; 23 Dec 62 alerts, 49 (79%), **43 of 52 (6)**; 24 Dec 66 alerts, 46 (70%), **49 of 58 (7)**, 13 deferred; 25 Dec 51 alerts, 36 (71%), **42 of 47 (6)**; 26 Dec 76 alerts, 56 (74%), **58 of 65 (9)**; 27 Dec 45 alerts, 37 (82%), **37 of 40 (3)**. **Burial record, North Kivu (l. 19201)** — 20 Dec 76 alerts, 74 burials, 63 swabbed, no failure; 21 Dec 89 burials, 88 swabbed (6 failures); 22 Dec 93 of 100 alerts, 95 swabbed, **98 deferred, 80 of them at Beni**; 23 Dec 96 received plus **93 carried over**, 140 burials, 88 swabbed with no failure, 46 deferred; 25 Dec 78 plus **62 carried over**, 65 burials, 73 swabbed (4 failures), **77 deferred**; 26 Dec 79 burials, 65 swabbed with no failure, **76 deferred, 60 at Beni**; 27 Dec 76 burials for 76 alerts, **65 deferrals (57 at Beni)**. **Ring/decontamination, North Kivu (l. 12250)** — 22 Dec 35 of 45 rings (77.8%), 17 of 40 households (42.5%); 23 Dec 39 of 56 (69.6%), 29 of 55 (52.7%); 24 Dec 13 of 22 (59.1%), 11 of 26 (42.3%); 27 Dec **26 of 75 rings (35%) and 12 of 59 households (20%)**. **IPC score, North Kivu (l. 20538)** — 49.1% (23 and 24 Dec), 60% mean on 21 Dec across eight assessments. **Points of entry, Ituri (l. 10561)** — 21 Dec **182 792** travellers, completeness **100% (62/62)**; 22 Dec 181 194, 100%; 23 Dec 162 492, 90.3%; 24 Dec 185 560, 98.4%; 25 Dec 185 560, 93.5%, with **interception of dead bodies and refusals of transfer or sampling at Nizi, Mongbwalu and Mahagi**; 26 Dec 149 958, 100%, with the same refusals **notably at Ngote and Mahagi**; 27 Dec **135 650, completeness 75.8% (47/62)**; 96% screened throughout |
| `data/context-summaries/context_summary.json` | **Tshopo / Kisangani (l. 54031)** — **"the salient point for Tshopo remains the confirmation of Ebola on the island of Kisanga at Kisangani, after more than 30 community deaths, announced on 26 December 2026 by the provincial Minister of Health without the number of cases being communicated, so the extent of the transmission detected on the island is not reflected in the province's published figures, which still record no new confirmed case that day"**. **Burial record (l. 18323)** — 24 Dec Tshopo **one safe burial of 16 alerts, two swabs, 18 failures, 69 deferred after 72 carried over**; 26 Dec Tshopo **80 alerts carried over, 10 received, no burial and no swab at all, 17 failures, 73 deferred**, INSP attributing the standstill to input ruptures, the water deficit and community refusals; 27 Dec **Bas-Uélé carried out no burial and took no swab against the background of its supervisors' strike**. **Contact record (l. 6416)** — 27 Dec national **71.2% (16 400/23 018)**, North Kivu **65.4% (11 362/17 369)**, **Mutwanga 30.4% (545/1 792)**, **Beni 60.1% (3 340/5 562) with 1 107 contacts never seen**, amid an influx of **1 137 new contacts** (340 Beni, 217 Mutwanga). **Perimeter note (l. 42949)** — contacts under follow-up move 7 698 → 24 106 → 23 018 as North Kivu and Haut-Uélé alternately drop out of the data. **Lethality (l. 22751)** — 20 Dec North Kivu **57.1%** against a national 50.2% and Ituri 47.8%, Beni 65.1% with **34.6% of the day's community deaths**; 21 Dec 57.2% / 50.3% / 47.9%, Beni **45.8%** of the day's community deaths; 24 Dec 57.2% / 50.3% / 47.9%, Beni **46.4%**, INSP judging the situation at Beni **particularly worrying** and calling for intensification in the priority hotspots. **Strikes (l. 41741, 47814, 49345)** — **strike of the points of control of North Kivu over bonuses unpaid for more than three months, named on 20 and 21 December and specified on 21 December as affecting the Beni, Oicha and Mabalako health zones**; **strike of the infection-prevention supervisors of the Bas-Uélé health zones on 23–27 December**; a **'timid' strike of the decontamination team at Oicha (27 Dec)**; payment arrears of **more than seven months** in North Kivu and **five months** for the Tshopo case-management teams. **Case management (l. 54014)** — 27 Dec North Kivu held **674 patients (205 confirmed, 469 suspected, 29 critical) with 454 of 562 beds occupied, suspected-case beds 249 of 273 (91%)**. **Ituri occupancy (l. 16031)** — 22–23% on 25–27 December, 209 patients on 27 Dec. **Ituri post-mortem cover (l. 48008)** — 27 Dec **46 of 64 community deaths buried safely (71.9%)**, INSP attributing weak swab and burial rates to family refusals. **Haut-Uélé (l. 31088)** — 27 Dec point-of-entry completeness **five of 17 (29%)** and **three of 13 laboratories reporting (23%)**, contact data transmitted at 79.2%, one new confirmed case (the Watsa death imported from Beni). **Rungu/Watsa follow-up (l. 52585)** — 27 Dec **Rungu 45.6% (83/182) with 99 contacts never seen**, Watsa 82.8%. **Bas-Uélé alerts (l. 52289)** — 27 Dec **no health zone of the province reaches 50% of the alerts expected of it**. **Sud-Ubangi (l. 54048)** — 27 Dec **three of seven points of control not functional, only 46.6% of points of entry and control activated**. **Front-line infections (l. 832)** — held at **297 on 26 and 27 December** (180 Ituri, 47 North Kivu, 57 Haut-Uélé, 12 Tshopo, 1 Bas-Uélé), unchanged for a ninth consecutive day. **Community incidents (l. 49810)** — 26 Dec **18 of 29 incidents unresolved**; 27 Dec **only three of 36 incidents and 24 of 42 infodemic items resolved within 48 hours**. **Transfers (l. 40507)** — 27 Dec **282 of 361 validated alerts investigated (78.1%) and 180 transferred**, INSP naming refusals of transfer or isolation, cases not isolated in Tshopo, escapes and lack of transport. **Data management (l. 52772)** — the Ituri/Tshopo harmonisation and the **493 Ituri deaths unattributed to any health zone** are last recorded on **17 December**; no newer entry. **Regional prioritisation (l. 7818)** — WHO's **18 October 2026** categorisation remains the newest (DRC and Kenya Priority 1A; Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B; Angola, Ethiopia, Tanzania, Zambia Priority 2). **WHO onset-curve and delay note (l. 51193)** — still the report with **data as of 15 November**: confirmed cases by week of symptom onset peaked between late July and mid-August, stayed above 400/week until mid-September and have declined gradually since, to 370 in week 43 and 306 in week 44, weeks 44–46 incomplete **"because of the delay between symptom onset and reporting, whose median is five days and whose 90th percentile is 14 days"** — the first explicit delay distribution available in the repository and the new anchor for §7 |
| `data/pharma-summaries/pharma_summary.json` | **North Kivu vaccination (l. 8787)** — cumulative persons vaccinated: **10 643 (19 Dec, 3 856 doses remaining)**, **10 829 (20 Dec, 186 on the day, 3 670 remaining)**, **11 990 (22 Dec, 612 on the day, 2 509 remaining)**, **12 694 (23 Dec, 704 on the day, 1 805 remaining)**, **no activity at all on 25 December, the pillar citing a rupture of financing and of supply**, **13 771 (26 Dec, 834 on the day in 7 health areas — 777 at Beni and 57 at Katwa — 728 doses remaining)**, **14 369 (27 Dec, 598 on the day in four Beni health areas, 246 of them high-risk contacts) out of 14 500 doses received**, cumulative split 11 092 front-line providers and **3 277 contacts**, with **66.7% of the cumulative at Beni**. **Haut-Uélé (l. 9610, context l. 53677)** — **10 077 persons vaccinated out of 10 100 doses received, none remaining, coverage 95% in 12 of 13 health zones, the campaign stopped**, restated on 19, 20, 26 and 27 December. Case-management and research records are used **only** for the population-level facts that activity continued, that throughput and dose stocks changed and that a supply/financing constraint exists; **no clinical, dosing, product-selection, trial-design, laboratory-method or protocol content is taken from them, and no product or study is named** |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-12-22.csv`, `reasoning/2026-12-22_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Not re-read / not available this round (declared):** **no WHO weekly external situation report after the
one with data as of 15 November** exists in the repository, so weeks 47–52 have **no independent WHO trend
assessment and no WHO weekly testing total**. **No national daily sample total is published** (the
laboratory record is per-province). No regional prioritisation newer than 18 October. No neighbour-country
surveillance series other than Uganda's, which stops at 28 July. **No December entry in the Burundi
corridor record.** **No case count for the Kisangani island cluster** — only the statement that more than
30 community deaths preceded confirmation. **No data-management entry after 17 December**, so the status of
the Ituri/Tshopo harmonisation and of the 493 unattributed Ituri deaths is ten days stale at the cutoff.

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries and
forecasting method are used. Where repository sources describe vaccination, observational studies, trials,
laboratory work, supportive care or burial operations, only the high-level public-health fact is taken
(that an activity continued or stopped, its coverage or dose-receipt count, a supply constraint's existence
or relief, or whether an outcome was reported). **No laboratory, diagnostic, sample-handling, sequencing,
clinical, dosing, product-selection, trial-design or protocol detail is retrieved, restated, reconstructed
or inferred anywhere in this file**, and no product or study is named; the repository passages that contain
such material are used only for the surveillance and programme-coverage context they also carry.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-12-29** (pipeline runtime contract, a Tuesday). Information cutoff =
  **2026-12-29T06:16Z**; the newest items used are INSP sitrep **N°227 for data date 27 December**
  (published 28 December) and the pharma record's entry reported 28 December.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya, Nigeria, France, Switzerland, the United Kingdom and Germany are `active` or
  `silent` but none has a land border with DRC, so none emits a row**; they enter only as evidence (§5).
* `anchor_date` = **2026-12-25** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases **or** deaths. `anchor` = **14 001 cumulative confirmed cases** and **7 066
  confirmed deaths** (verified directly from the file, line 218, and against the metadata's
  `latest_date`/`latest_value`). **The 2026-12-26 and 2026-12-27 rows of the series exist but carry blanks
  in both confirmed columns**, so neither can be the anchor.
* **Disagreement with other in-repo sources, declared and resolved.** For 26–27 December two readings
  exist. (a) The metadata's grid fallbacks give **47 / 34** (26 Dec) and **59 / 26** (27 Dec), which sum to
  14 001 + 106 = **14 107** cases and 7 066 + 60 = **7 126** deaths. (b) The spread summary's N°226 and
  N°227 entries state the **cumulative** national totals directly: **14 082 / 7 114** on 26 December and
  **14 141 / 7 139** on 27 December. The two disagree by **+34 cases / +13 deaths**, all of it arising on
  **26 December** (14 082 − 14 001 = 81 against 47 notified; 7 114 − 7 066 = 48 against 34 notified),
  while 27 December reconciles exactly for cases (14 141 − 14 082 = **59** = the notified figure) and to
  within one for deaths (25 against 26). The same gap appears in the North Kivu record
  (4 399 → 4 469 = +70 against 37 notified; 2 526 → 2 569 = +43 against 29) and as +1 in Ituri
  (8 830 → 8 841 = +11 against 10). **I take the cumulative reading (b)** because (i) the metadata itself
  marks `"preferred_source": "github"` on every December date and the GitHub cumulative has matched the
  sitrep cumulative on every date including 12-25 (14 001 ✓), (ii) the cumulative column is exactly what
  the CSVs forecast, and (iii) a cumulative that jumps above the day's notified count *is* the reported
  series behaving as it does. The implication — a **retrospective batch of +34 cases and +14 deaths,
  +33/+14 of it North Kivu, landing on 26 December** — is treated as a dated, observed reporting artifact
  and is carried explicitly through §3.2, §3.5, §6 and §7.
* Crude CFR at the anchor 7 066/14 001 = **50.468%** (50.125% at 12-18) — **up 0.343 points in seven days**,
  i.e. the CFR drift *accelerated* (it was +0.178 points over the previous six days). Recoveries **3 945**
  ⇒ known-outcome CFR 7 066/(7 066 + 3 945) = 7 066/11 011 = **64.17%**; **2 990** confirmed cases have
  neither died nor recovered in the series.
* **Day-of-week arithmetic, verified independently.** 2026-11-01 was a Sunday ⇒ 11-08, 11-15, 11-22, 11-29,
  **12-06, 12-13, 12-20 and 12-27 are Sundays**, so the anchor 2026-12-25 is a **Friday** and 2026-12-29 is
  a **Tuesday** ✓. (Cross-check: 2026-01-01 was a Thursday; 2026-12-29 is day-of-year 363, i.e. 362 days
  after 1 January, 362 mod 7 = 5, Thursday + 5 = **Tuesday** ✓.) **2026-12-27 is a Sunday but is not
  strictly after the forecast date, so it is not a horizon.** First four Sundays strictly after
  2026-12-29: **2027-01-03, 2027-01-10, 2027-01-17, 2027-01-24** ✓. `days_from_anchor` from 2026-12-25:
  12-25 → 12-31 is 6 days, + 3 = **9**; then **16, 23, 30** ✓.
* `current_week_ending` = **2026-12-27**, the latest Sunday on or before the forecast date. Its horizons
  `+k` = 12-27 + 7k = **2027-01-03 / 01-10 / 01-17 / 01-24** = the same four dates as `horizon_date` ✓
* **The anchor is a Friday, so `+1` is a 9-day bridging leg**: Saturday 26 December (**observed**) and
  Sunday 27 December (**observed**), together **+140 cases and +73 deaths** on the cumulative basis, plus
  the whole of week 53 (28 December – 3 January). `+2` = 4–10 January, `+3` = 11–17 January,
  `+4` = 18–24 January. 9 + 7 + 7 + 7 = **30** ✓. **This is the first round in which the `+1` leg contains
  no nowcast day at all**: its only uncertain component is one complete forecast week.
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data-quality checks this round

1. **Monotonicity.** Cases 13 566 → 13 637 → 13 709 → 13 759 → 13 828 → 13 875 → 13 946 → 14 001, strictly
   increasing on every reported day ✓. Deaths 6 800 → 6 843 → 6 879 → 6 917 → 6 955 → 6 974 → 7 021 →
   7 066 ✓
2. **Daily increments vs the sitrep narrative — thirteen of fourteen match exactly; one differs by four.**
   Cases 12-19 **71** ✓, 12-20 **72** ✓, 12-21 **50** ✓, 12-22 **69** ✓, 12-23 **47** ✓, 12-24 **71** ✓,
   12-25 **55** ✓. Deaths 12-19 **43** ✓, 12-20 **36** ✓, 12-21 **38** ✓, 12-22 **38** ✓, 12-23 **19** ✓,
   **12-24 series 47 against the narrative's 43 (−4 discrepancy)**, 12-25 **45** ✓. The 12-24 four-unit gap
   is carried forward as a small retrospective addition inside the series; it moves week 52 by four deaths
   and nothing in this file turns on it.
3. **A dated retrospective batch on 26 December**, +34 cases and +14 deaths above the day's notified
   figures, **+33/+14 of it North Kivu** (see §2 bullet 4). This is the single most consequential data
   feature of the round and is separated from transmission throughout.
4. **Provincial closure.** Week 52 (21–27 Dec), notified daily: Ituri 15+19+16+20+14+10+12 = **106**,
   North Kivu 35+47+28+50+41+37+46 = **284**, sum **390** against a notified national **398**, residual
   **8** (Tshopo 4 on 22 and 24 December, Haut-Uélé 1 at Watsa on 27 December, 3 elsewhere). On the
   cumulative basis Ituri 8 746 → 8 853 = **107**, North Kivu 4 198 → 4 515 = **317**, national
   13 709 → 14 141 = **432**, residual **8** ✓
5. **No unobserved cohort day.** INSP dailies cover every data date 21–27 December; week 52 is
   **seven-sevenths observed**, the first time in the series of rounds. The §7 week-0 band is narrowed
   accordingly.
6. **The withheld +314 Ituri death harmonisation and the 493 unattributed Ituri deaths**: the
   data-management record's newest entry is **17 December**, so there is **no December-22-to-27 statement
   either way**. The anchor reconciles to the un-harmonised basis exactly on the days where notified and
   series agree. Both items remain outside the median and inside the upper death tail.
7. **Geographic extent frozen for a sixth week.** **69 of 178 health zones (38.8%)** and **249 of 3 104
   health areas (8.0%)**, repeated identically in N°202–N°227. **Kibirizi still has no second case after
   22 November (35 days)**; **Mahagi 26 days**, **Aru and Kambala 30 days**, **Ariwara 8 days**.
8. **A named new transmission focus outside the extent count.** Ebola was confirmed on the island of
   Kisanga at Kisangani **after more than 30 community deaths**, announced 26 December, **with no case
   number communicated**, and Tshopo's published figures recorded **no new confirmed case that day**. The
   zone (Makiso-Kisangani) is already inside the 69, so the extent count does not move — but the burden is
   not in the series.
9. **Named, dated surveillance shocks.** A **strike of the points of control of North Kivu** over bonuses
   unpaid for more than three months (20–21 December, affecting **Beni, Oicha and Mabalako**); a **strike
   of the infection-prevention supervisors of Bas-Uélé** (23–27 December, during which the province carried
   out no complete safe burial and took no swab); a **'timid' strike of the decontamination team at
   Oicha** (27 December). Against these, **North Kivu's vaccination providers were paid their October and
   November arrears** (confirmed 26–27 December).

## 3. Numbers (`forecasts/all/numbers/2026-12-29.csv`)

### 3.1 Weekly (Sunday) series — week 52 fully observed

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 10-18 | 42 | 9 552 | 4 602 | 486 | 221 | 0.455 |
| 10-25 | 43 | 10 060 | 4 887 | 508 | 285 | 0.561 |
| 11-01 | 44 | 10 532 | 5 126 | 472 | 239 | 0.506 |
| 11-08 | 45 | 10 990 | 5 354 | 458 | 228 | 0.498 |
| 11-15 | 46 | 11 432 | 5 593 | 442 | 239 | 0.541 |
| 11-22 | 47 | 11 886 | 5 832 | 454 | 239 | 0.526 |
| 11-29 | 48 | 12 366 | 6 082 | 480 | 250 | 0.521 |
| 12-06 | 49 | 12 840 | 6 384 | 474 | 302 | 0.637 |
| 12-13 | 50 | 13 278 | 6 635 | 438 | 251 | 0.573 |
| 12-20 | 51 | **13 709** | **6 879** | **431** | **244** | 0.566 |
| **12-27** | **52** | **14 141** | **7 139** | **432** | **260** | **0.602** |

All differences are of the reported cumulative series (12-20 and 12-25 from the processed file, 12-27 from
the N°227 cumulative, §2). **On the notified-new basis week 52 is 398 cases and 243 deaths**; the gap of
**34 / 17** is the 26 December batch (+34/+14) plus the 12-24 series/narrative death gap (+4) less the
12-27 death gap (−1). Both readings are carried below.

**Week 51 is now fully observed and realised at 431 / 244**, against last round's nowcast of 418 / 238 —
the Sunday 20 December print was **72 cases and 36 deaths**, again above the nowcast (59 / 30). That is the
**fourth consecutive round** in which the realised Sunday exceeded the ratio-based nowcast; this round the
problem disappears because no Sunday needs nowcasting.

**Provincial decomposition** (cumulative basis, so the 26 December batch sits where it was booked):

| Province | wk 49 | wk 50 | wk 51 | wk 52 | wk52/wk51 | 4-week log-linear fit |
|---|---|---|---|---|---|---|
| Ituri | 187 | 153 | **141** | **107** | 0.759 | **−16.11%/wk** |
| North Kivu | 271 | 272 | **284** | **317** | 1.116 | **+5.27%/wk** (notified 284, +1.85%) |
| Haut-Uélé + Tshopo + rest | 16 | 13 | **6** | **8** | 1.333 | suppressed (3 of 13 labs; Tshopo standstill) |
| **Total** | **474** | **438** | **431** | **432** | **1.002** | **−2.90%/wk (4 wk)** |

Ituri four-week fit (187, 153, 141, 107): ln = 5.231109, 5.030438, 4.948760, 4.672829; x = −1.5, −0.5,
0.5, 1.5 with Σ(x−x̄)² = 5; Σx·y = −7.846664 − 2.515219 + 2.474380 + 7.009244 = **−0.878259**; /5 ⇒ slope
**−0.1756518/wk**, exp = 0.838917 ⇒ **−16.11%/week**. Three-week fit (153, 141, 107):
(4.672829 − 5.030438)/2 = **−0.178805** ⇒ **−16.38%/week**.
North Kivu four-week fit (271, 272, 284, 317): ln = 5.602119, 5.605802, 5.648974, 5.758902;
Σx·y = −8.403179 − 2.802901 + 2.824487 + 8.638353 = **+0.256760**; /5 ⇒ **+0.051352/wk**, exp = 1.052694 ⇒
**+5.27%/week**. On the notified series (271, 272, 284, 284) the same fit gives **+0.018374 ⇒ +1.85%/week**.
**North Kivu now carries 317/432 = 73.4% of national weekly cases (65.9% in week 51).**

### 3.2 Artifact separation — the decline is now an Ituri decline only

* **Testing volume fell modestly in both provinces.** North Kivu received 249, 321, 335, 372, 289, 237, 238
  = **2 041 samples (291.6/day)** against a week-51 mean of ~324; Ituri 241, 183, 216, 192, 186, 217, 186
  = **1 421 (203/day)** against ~228. A −10% fall in receipts.
* **But North Kivu's new-sample positivity rose on the smaller base.** Week 52 **173 positives of 1 062 new
  samples = 16.29%**, against a week-51 run of roughly 7 / 19 / 11 / … / 18 / 14% (≈13.8%), and reaching
  **21% (25 of 117) on 27 December** with 30 samples still in process. Rising positivity on a *shrinking*
  sample base in the province carrying 73.4% of national cases is the clearest single indicator that the
  reported North Kivu count understates transmission.
* **Ituri's positivity fell.** 16.5% (20 Dec) → 8.6 / 16.9 / 13.0 / 12.1 / 11.9 / 9.5 / **9.0%**, mean
  ≈11.6%, on 203 samples/day. Falling positivity on a modestly smaller base is a genuine decline.
* **Composition continued to deteriorate.** Community post-mortem confirmations were **146 of the 398
  notified confirmations (36.7%)** against **155 of 431 (36.0%)** in week 51, and **living-case
  confirmations fell from 39.4 to 36.0 per day (−8.6%)**. The whole of the notified national fall sits in
  the living channel.
* **But the community share of confirmed deaths improved.** 146 of 243 = **60.1%** against 155 of 244 =
  **63.5%** — a 3.4-point shift back towards facility deaths, which matters for §7.
* **Operational throughput weakened at the week's end.** Alerts 5 649, 5 665, 5 949, 5 362, 4 150, 5 006,
  **3 953** (mean **5 105/day**, −1.6% on week 51's ~5 186); validated suspects mean **453.6/day** (−8.3%);
  investigation of validated alerts **2 443 of 3 175 = 76.9%** against ≈82.3%; **transfers 1 486 of
  3 175 = 46.8%** against ≈56.1% — a 9.3-point fall and the largest operational deterioration of the week.
* **Contact follow-up improved on the week but collapsed on its last day.** Week mean excluding the partial
  25 December figure (78.6 + 80.9 + 78.9 + 80.2 + 80.0 + 71.2)/6 = **78.3%** against week 51's 75.8% —
  but **71.2% on 27 December**, with **North Kivu 65.4%, Mutwanga 30.4% and Beni 60.1% with 1 107 contacts
  never seen**, on an influx of 1 137 new contacts. The denominator is unstable because whole provinces
  drop in and out (25 December excludes North Kivu, 26 December excludes Haut-Uélé).
* **North Kivu's burial deferrals are a standing backlog at Beni.** 98 deferred on 22 December (80 at
  Beni), 46 on 23 December, 77 on 25 December, 76 on 26 December (60 at Beni), 65 on 27 December (57 at
  Beni). Swabbing itself was often complete (88 bodies with no failure on 23 December, 65 with no failure
  on 26 December) — the problem is throughput, not technique.
* **Ituri's post-mortem ascertainment degraded.** Swab coverage 92%, 84%, 79%, 83%, 84%, 89%, 89%, 92.5%
  across 20–27 December with **3 to 15 failures a day**, burial completion 64–82%, **46 of 64 community
  deaths buried safely (71.9%) on 27 December**, and **intercepted lifeless bodies and refusals of transfer
  or sampling at Nizi, Mongbwalu, Mahagi and Ngote**. Against that, point-of-entry completeness ran
  90–100% on five of seven days on 135 000–186 000 travellers a day at 96% screened, falling to 75.8% only
  on 27 December. Ituri's decline is therefore **mostly real but less cleanly measured than last round**,
  which is why it is damped to −12%/week rather than extrapolated at its fitted −16.1%.
* **North Kivu's isolation capacity is close to saturation** — 674 patients on 27 December with **454 of
  562 beds occupied and suspected-case beds at 249 of 273 (91%)**. Ituri by contrast is at 22% occupancy.
* **Holiday reporting.** 25 December produced the week's lowest alert count (4 150), no vaccination
  activity and a contact denominator of 7 698; 27 December produced the lowest alert count of all (3 953)
  and Ituri's lowest point-of-entry completeness (75.8%). **New Year's Day falls inside week 53**, so a
  similar one- or two-day dip and a subsequent catch-up are likely; they are treated as roughly offsetting
  between `+1` and `+2` and are carried in the bands, not the medians.

**Intervention assessment (as the specification requires).** This is the first round in which the evidence
supports a **material, dated pharmaceutical intensification** — and simultaneously a hard ceiling on it.
North Kivu's **cumulative persons vaccinated rose from 10 829 on 20 December to 14 369 on 27 December, i.e.
3 540 in the week against ~1 033 in week 51 (×3.4)**, with **777 of the 834 doses of 26 December and all
598 of 27 December given in Beni health areas**, **66.7% of the cumulative at Beni** and **3 277 contacts**
reached. The arrears of the province's vaccination providers for October and November were paid. Ring
vaccination concentrated on the one zone driving the epidemic is the single intervention with a plausible
effect inside this window, and its lag (roughly ten days to three weeks to incidence) places that effect in
**`+2` to `+4`**. But: **only 131 of the 14 500 doses received remain**, **25 December recorded no
vaccination activity at all because of a rupture of financing and of supply**, and **Haut-Uélé's campaign
has stopped with no dose remaining**. The effect is therefore entered as a **modest damping of North Kivu's
growth from `+2` onward (+1.9% → +1.0% → −1.0% → −2.0% per week on the notified component)**, not as a step
change, and the possibility that it does not materialise (no resupply) is carried in the upper tail. On the
non-pharmaceutical side the week is clearly negative: transfers of validated suspects fell to 46.8%,
investigation to 76.9%, ring opening in North Kivu to 35% and household decontamination to 20%,
community-incident resolution to three of 36, with three named strikes running.

### 3.3 Growth, doubling time, Rt proxy

With **W(0) = 432** cases (ln 432 = 6.068426; ln 431 = 6.066108; ln 438 = 6.082219; ln 474 = 6.161207;
ln 480 = 6.173786; ln 454 = 6.118097; ln 442 = 6.091310; ln 458 = 6.126869; ln 472 = 6.156979):
* 1-week: 432/431 = 1.002320 → **+0.23%/wk**.
* 2-week: ln(432/438)/2 = −0.013793/2 ⇒ **−0.69%/wk**.
* 3-week: ln(432/474)/3 = −0.092781/3 ⇒ **−3.05%/wk**.
* 4-week: ln(432/480)/4 = −0.105361/4 ⇒ **−2.60%/wk**.
* 5-week: ln(432/454)/5 = −0.049682/5 ⇒ **−0.99%/wk**.
* 6-week: ln(432/442)/6 = −0.022883/6 ⇒ **−0.38%/wk**.
* 8-week: ln(432/472)/8 = −0.088553/8 ⇒ **−1.11%/wk**.
* Log-linear fits (slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²): **3 wk (50–52)** −0.013793/2 = **−0.006897 (−0.69%)**;
  **4 wk (49–52)** −0.147228/5 = **−0.029446 (−2.90%)**; **5 wk (48–52)** −0.305819/10 = **−0.0305819
  (−3.01%)**; **6 wk (47–52)** −0.325189/17.5 = **−0.018582 (−1.84%)**; **8 wk (45–52)** −0.327662/42 =
  **−0.0078015 (−0.78%)**. **Every fitted window is still negative**, ranging −0.69% to −3.01% per week
  with a centre of about **−1.8%** — *shallower* than last round's −0.96% to −6.09% (centre −3.1%).
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k): 1-wk r = +0.00033143/day → exp(2.77778 × ln 1.00178971) = **1.005**;
  3-wk fit r = −0.00098529 → exp(2.77778 × ln 0.99467943) = **0.985**; 4-wk fit r = −0.00420657 →
  **0.938**; 5-wk fit r = −0.00436884 → **0.936**; 6-wk fit r = −0.00265457 → **0.961**; 8-wk fit
  r = −0.00111450 → **0.983**. **Rt proxy on the fitted windows 0.938–1.005, centred ≈ 0.96** (last round
  0.871–0.980, centre 0.93). No meaningful doubling time exists at a negative rate.
* **Deaths** (ln 260 = 5.560682; ln 244 = 5.497168; ln 251 = 5.525453; ln 302 = 5.710427; ln 250 =
  5.521461; ln 239 = 5.476464; ln 228 = 5.429346): 1-week 260/244 = **+6.55%**; 2-week **+1.78%/wk**;
  3-week **−4.87%/wk**; 4-week **+0.99%/wk**; 5-week **+1.70%/wk**; 7-week **+1.88%/wk**. Fits:
  **3 wk** +0.035229/2 = **+0.017615 (+1.78%)**; **4 wk** −0.238761/5 = **−0.047752 (−4.66%)**;
  **5 wk** −0.134817/10 = **−0.0134817 (−1.34%)**; **6 wk** +0.081618/17.5 = **+0.004664 (+0.47%)**;
  **7 wk** +0.298054/28 = **+0.010645 (+1.07%)**. Rt proxies **1.038 (3 wk), 0.901 (4 wk), 0.971 (5 wk),
  1.010 (6 wk), 1.023 (7 wk)** — envelope on fits **0.901–1.038, centred ≈ 0.99**. **The death metric has
  turned back to approximately flat**: the 4- and 5-week windows are negative, the 3-, 6- and 7-week
  windows positive, and the single most recent week is +6.55% — but that week carries the **+14 death
  batch**; on the notified basis week 52 is **243**, continuing 251 → 244 → 243, a **−1.61%/week**
  three-week fit.
* Measured weekly log-sd over the last eight week-on-week ratios: **cases 0.0408** (mean −0.011069,
  Σ(dev²) = 0.0116719, /7, √) and **deaths 0.1071** (mean +0.010527, Σ(dev²) = 0.0803354, /7, √). Both
  fell again (cases −12%, deaths −13%); death volatility is **2.62×** case volatility, essentially
  unchanged from 2.64.

### 3.4 Scoring the previous round (`forecasts/all/*/2026-12-22.csv`)

The prior `+1` leg ran 2026-12-18 → 2026-12-27 (9 days) with case median **542** (cumulative 14 108;
50% 14 079–14 141; 90% 14 000–14 259) and death median **303** (cumulative 7 103; 50% 7 079–7 131;
90% 7 028–7 252). **All nine days are now observed.** Realised: cases 14 141 − 13 566 = **575**; deaths
7 139 − 6 800 = **339**.

* **Cases: 575 is exactly the prior's `hi50` (575) — the 75th percentile.** Inside the 50% interval at its
  upper edge, and the prior's cumulative `hi50` of 14 141 matched the realised cumulative to the unit.
  A good but high-side outcome, after two rounds at the centre.
* **Deaths: 339 is exactly the prior's `hi60` (339) — the 80th percentile.** Also inside the band, also on
  the high side.
* **The components were wrong in two reinforcing ways this time, not three offsetting ones.** The prior
  projected week 52 at **412** = Ituri 126 + North Kivu 278 + rest 8; the week realised **432** = Ituri
  **107** + North Kivu **317** + rest **8**. So it (i) **under-predicted Ituri's decline for the third
  consecutive round** (it damped a measured −10.43% to −8.0% and the province fell −24.1% on the week and
  −16.1% on its four-week fit); (ii) **under-predicted North Kivu again** (+1.0%/week assumed against
  +11.6% realised on the reported basis, 0.0% notified) — and crucially carried **no backfill term at
  all**, so the 26 December batch was entirely outside the model; (iii) got the Haut-Uélé/Tshopo/rest block
  **exactly right** (8 predicted, 8 realised), vindicating last round's small +2 re-basing.
* **Lessons applied:** (a) **no Sunday nowcast is needed** this round, removing the bias that cost four
  rounds running; (b) **Ituri is extrapolated at −12.0%/week**, up from −8.0% and much closer to its
  measured −16.1%; (c) **North Kivu is modelled as notified trend plus an explicit, decaying backfill
  allowance (+20/+18/+15/+12 per week)** rather than being extrapolated off the batch-inflated 317 or
  off the notified 284 alone — the prior's structural omission; (d) the **lagged death:case ratio is raised
  0.550 → 0.585** after the prior's 0.550 under-predicted week 52's realised 0.6033; (e) the **upper death
  tail is widened** (hi90 ×1.24 against ×1.22) to carry the now-demonstrated batch channel; (f) the
  **rest block is re-based 8 → 13**, a larger step than last round's +2, but only because of the specific,
  dated Kisangani island cluster rather than a generic suppression argument.
* **Turning points, cases.** The prior's `+1` horizon was 2026-12-27 (week 52), realising **432**. Against
  the prior's thresholds (406.48 / 418.00 / 429.85 on W(0) = 418), 432 ≥ 429.85 ⇒ **`reacceleration`**, to
  which the prior gave **0.31** — its second-largest mass, against a modal `peak_decline` of 0.44. **A
  miss on the mode.**
* **Turning points, deaths.** Realised W(+1) = **260**. Against the prior's thresholds
  (221.05 / 238.00 / 256.24 on W(0) = 238), 260 ≥ 256.24 ⇒ **`reacceleration`**, to which the prior gave
  **0.21** — its *smallest* death mass. **A clear miss.** **Change made:** the median paths are set less
  steeply in level terms relative to W(0) than the prior's were (week 53 at 418 is −3.2% on W(0) = 432,
  against the prior's week 52 at 412 being −1.4% on 418 — but the prior's error was that its W(0) itself
  was a nowcast 14 too low), and the death bands are re-derived on the new measured σ_w of 0.1071. The
  band *rule* (exp(±0.60 σ_w)) is kept because the prior's miss traces to the **median being too low**
  (both metrics realised above the prior's median), not to the boundary placement.
* **Underreporting.** No direct observation scores this deliverable, but four of the signals on which the
  prior rested moved further against it: the transfer rate fell 56.1% → 46.8%, the investigation rate
  82.3% → 76.9%, North Kivu positivity rose again, and a wholly new block appeared (the Kisangani island
  cluster, >30 community deaths, no case number). The case rate is cut **0.568 → 0.555** and the death rate
  **0.712 → 0.700**.
* **Late reporting.** The prior stated that "no explicit onset-to-report delay distribution" existed in the
  repository. **It does**: WHO (data as of 15 November) gives a **median of five days and a 90th percentile
  of 14 days**. The case curve is re-anchored on it, which slows the median from 4.95 to **5.11 days** and
  raises `unreported_this_week` **0.706 → 0.717**. The death cohort's facility share recovered
  38.0% → **39.9%**, and the 26 December batch showed deferred reports clearing within two days, so deaths
  improve marginally **0.190 → 0.188**.
* **Spillover.** **No neighbour recorded a confirmed case in the seven days to the cutoff**; Uganda remains
  `ended` at 2026-06-21 (187 case-free days at the anchor, 191 at the cutoff) and Kenya and Nigeria remain
  `silent`, so all nine neighbour series scored as non-events, consistent with prior `+1` probabilities of
  0.079 (Uganda) down to 0.001. This round the eastern arc is **raised again** (§5).

### 3.5 Central path — component model

Legs: `+1` = **9 days** = 26 December (**observed**) + 27 December (**observed**), together **+140 cases /
+73 deaths**, plus week 53 (28 December – 3 January); `+2` = week 54 (4–10 January); `+3` = week 55
(11–17 January); `+4` = week 56 (18–24 January).

| Component | wk 51 | wk 52 | wk 53 | wk 54 | wk 55 | wk 56 |
|---|---|---|---|---|---|---|
| Ituri (×0.88/wk) | 141 | **107** | 94 | 83 | 73 | 64 |
| North Kivu — notified trend | 284 | **284** | 289 | 292 | 289 | 283 |
| North Kivu — backfill allowance | — | (+33 booked) | +22 | +20 | +20 | +21 |
| North Kivu total | 284 | **317** | 311 | 312 | 309 | 304 |
| Haut-Uélé + Tshopo + rest | 6 | **8** | 13 | 14 | 14 | 13 |
| **Total** | **431** | **432** | **418** | **409** | **396** | **381** |

Multiplier justification.
**Ituri −12.0%/week, damped from a measured −16.11%.** 187 → 153 → **141 → 107**, the lowest weekly prints
of the autumn, with the three-week fit at −16.38% and the single week at −24.1%. The province's positivity
fell from 16.5% to 9.0% across the week on only slightly fewer samples, its occupancy is 22%, and its
point-of-entry network reported at 90–100% on five of seven days on up to 185 560 travellers. Against
extrapolating the full −16.1%: **28 of 36 zones remain affected (77.8%)**, Bunia, Rwampara, Mandima,
Mambasa and Nizi are all active to 26–27 December, **post-mortem ascertainment degraded this week** (swab
failures 3–15/day, 46 of 64 community deaths buried safely, refusals and intercepted bodies at four named
sites), and a four-week fit built on a two-week collapse will over-extrapolate if part of the collapse is
the unwinding of an earlier catch-up. **−12.0%/week** sits between the damping that proved too
conservative three rounds running and the raw fit.
**North Kivu — notified trend plus a decaying backfill allowance, the structural change of this round.**
The reported 317 is **284 notified + 33 retrospective**. Extrapolating 317 forward would assume a batch of
the same size every week; extrapolating 284 would assume no further backfill at all. Neither is right:
Beni is **deferring 57–80 burial alerts a day**, 30 of 238 North Kivu samples were still in process on
27 December, and the Ituri/Tshopo harmonisation has not been reported closed. The notified component is
grown at the province's own notified four-week fit of **+1.85%/week** for week 53 (284 → 289) and then
damped for the Beni vaccination surge (+1.0%, −1.0%, −2.0%), while the backfill allowance decays
**+22 / +20 / +20 / +21** — flat rather than falling, because the deferral backlog at Beni is still
*accumulating*. Supporting the growth side: positivity **16.3% mean and 21% on 27 December on a 10%
smaller sample base**; **Beni +108 then +128 cases a week** at CFR 65.4% with follow-up at 60.1% and 1 107
contacts never seen; **beds 454 of 562 occupied, suspected-case beds at 91%**; a **point-of-control strike
at Beni, Oicha and Mabalako**; ring opening down to 35% and household decontamination to 20%. Supporting
the damping: **3 540 persons vaccinated in the week, 66.7% of the cumulative at Beni, 3 277 contacts
reached, arrears paid**; **Mutwanga slowed from +45 to +33 cases** and reported no new case on 25 December.
**Haut-Uélé + Tshopo + rest re-based 8 → 13 and held near-flat.** The block printed 16 → 13 → 6 → 8 under a
standing constraint — **Haut-Uélé reports three of 13 laboratories (23%) and five of 17 points of entry
(29%) on every published day**, **Bas-Uélé reaches 50% of expected alerts in no health zone and completed
no safe burial under its supervisors' strike**, **Tshopo carried out no burial and took no swab at all on
26 December with 73 alerts deferred**. The re-base is larger than last round's +2 for one specific,
dated reason: **Ebola was confirmed on the island of Kisanga at Kisangani on 26 December after more than
30 community deaths, with no case number communicated and no new Tshopo case in that day's figures**, and
INSP had already described a **"resumption of transmission" in Tshopo on 22 December** (3 community deaths
at Kabondo). Haut-Uélé also re-opened with the **Watsa death imported from Beni on 27 December**. Against a
larger re-base: last round's +2 was exactly right and the two rounds before that over-re-based badly, and
the capacity constraint itself caps how fast those deaths can be swabbed and confirmed. **+5 over the
print** is adopted; the larger island-cluster scenario sits in the upper tail (§3.7) and in §6.
**No separate one-off backlog term at `+1`.** The North Kivu backfill allowance and the rest-block
re-basing *are* the backlog allowances, and they are carried in every week because both causes are standing
(a growing deferral backlog and a standing laboratory-capacity constraint). The **holiday effect** on
week 53 (New Year's Day inside the week, and the demonstrated 25 and 27 December dips) is a genuine
one-off; it is read as a dip-then-catch-up that is roughly neutral across `+1` and `+2` and is carried in
the bands.

⇒ Adopted weekly medians **418 / 409 / 396 / 381**. Week-on-week **0.96759, 0.97847, 0.96822, 0.96212**;
mean (381/432)^(1/4): ln(0.881944) = −0.125618, /4 = **−0.0314045, i.e. −3.09%/week**. Implied r =
−0.0314045/7 = **−0.00448636/day** ⇒ Rt = exp(2.77778 × ln 0.97577566) = exp(−0.06811225) = **0.934**.
**Median Rt ≈ 0.93 at every horizon** — just below the §3.3 fitted envelope (0.938–1.005). That is
deliberate and structural, and it is the *mirror* of last round's reasoning: the national curve is now the
sum of a **−12%/week province at 24.8% weight** and a **flat-to-slightly-falling province at 73.4%**, and a
pure-mix calculation (Ituri −12%, North Kivu held at 317, rest at 8) gives 419 / 408 / 398 / 389, i.e.
**−2.59%/week**. My path is 0.5 points steeper than that only because the North Kivu component is stepped
back from the batch-inflated 317 to 311 and damped for the Beni vaccination surge from `+2`. Carrying the
8-week fit of −0.78% forward would implicitly assume Ituri stops falling, which no indicator supports.

**Legs.** `+1` = observed **140** + week 53 **418** = **558**; `+2` = **409**; `+3` = **396**;
`+4` = **381**. Cumulative cases: 14 001 + 558 = **14 559**; + 409 = **14 968**; + 396 = **15 364**;
+ 381 = **15 745**. Daily rates 62.0, 58.4, 56.6, 54.4 cases/day against the current 432/7 = 61.7/day;
four-week total **1 744 over 30 days = 58.1/day**, i.e. **−5.8%** on the current rate.

### 3.6 Deaths (lagged death:case ratio)

Contemporaneous weekly ratios (deaths ÷ same-week new cases): 0.637 (wk49), 0.573 (wk50), 0.566 (wk51),
**0.602** (wk52). **Lagged** ratios (deaths in week *t* ÷ cases in week *t−1*): **0.6292 (wk49), 0.5295
(wk50), 0.5571 (wk51), 0.6033 (wk52)**; four-term mean **0.5798**, last-two mean **0.5802**.

**Why 0.585.** Last round I set the lagged ratio at 0.550 and week 52 realised **0.6033** — a clear
under-prediction (predicted 0.550 × 431 = 237 deaths against a realised 260), so the value goes **up**, not
down. Supporting a value **above** the four-term mean of 0.5798: North Kivu now carries **73.4%** of weekly
cases at a provincial CFR of **57.3%** against Ituri's **47.9%**, and **Beni alone is at 65.4%** and
concentrating 35–46% of each day's community deaths — a pure mix effect that must push the forward ratio up
as the mix keeps rotating; **Beni's deferred death alerts (57–80 a day) must eventually print**; and the
**+14 death batch of 26 December, the withheld +314, the 493 unattributed Ituri deaths and the unclosed
harmonisation** all sit above the median. Supporting a value **below** week 52's realised 0.6033: the
0.6033 itself contains the +14 batch (without it the lagged ratio is 0.571); Ituri's deaths fell to
**5 a day on 26 and 27 December** against 11–14 earlier in the week; and the community share of confirmed
deaths improved 63.5% → 60.1%. **Adopted: a lagged ratio of 0.585 at every horizon**, just above the
four-term mean and below the last single observation.

`wk53` = 0.585 × 432 = 252.7 ⇒ **253**; `wk54` = 0.585 × 418 = 244.5 ⇒ **245**; `wk55` = 0.585 × 409 =
239.3 ⇒ **239**; `wk56` = 0.585 × 396 = 231.7 ⇒ **232**. The implied *contemporaneous* ratios are
253/418 = 0.605, 245/409 = 0.599, 239/396 = 0.604, 232/381 = 0.609 — all within one point of week 52's
realised 0.602, which is the internal consistency check.

**Legs.** `+1` = observed **73** + week 53 **253** = **326**; `+2` = **245**; `+3` = **239**; `+4` =
**232**. Cumulative deaths **7 392, 7 637, 7 876, 8 108**; cumulative CFR 7 392/14 559 = **50.773%** →
7 637/14 968 = **51.023%** → 7 876/15 364 = **51.263%** → 8 108/15 745 = **51.496%** — a rise of **+1.03
points** on the anchor's 50.468%, i.e. **+0.257 points/week**, *slower* than the +0.343 points realised in
the seven days to the anchor, so the median already assumes deceleration. In weekly level terms the death
path is 253, 245, 239, 232 against W(0) = 260, i.e. (232/260)^(1/4) = exp(−0.113931/4) = **0.971919,
−2.81%/week**, Rt ≈ **0.940** — slightly shallower than the case path's −3.09%, which follows from the
lagged ratio being set above the four-term mean.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with explicit tail inflation at the 80% and 90% levels.

**The `+1` leg is built on its uncertain part only, and this round that part is a single clean forecast
week.** Of the 558-case median, **140 is already observed** (26–27 December) and carries no uncertainty;
the uncertain part is **U = 418**. The ladder is applied to U with σ = **0.088 down / 0.096 up**, and the
observed 140 is added back: leg(q) = 140 + U(q). The same construction applies to deaths with the observed
**73** and U = **253**, σ = **0.134/0.148**. Because U is now exactly one forecast week with no nowcast
day, σ is set only modestly above the measured weekly log-sd (0.0408 cases, 0.1071 deaths), the excess
carrying model and mix uncertainty rather than observation uncertainty.

**σ calibration.** Adopted σ (down/up):
* **cases 0.088/0.096 on U (`+1`), 0.132/0.144 (`+2`), 0.170/0.186 (`+3`), 0.204/0.226 (`+4`)** — about 4%
  narrower than last round at `+2`–`+4`, less than the 12% fall in measured volatility, because the
  provincial-divergence risk is larger than ever (the two provinces now differ by about 14 points a week);
* **deaths 0.134/0.148 on U (`+1`), 0.186/0.206 (`+2`), 0.230/0.256 (`+3`), 0.266/0.300 (`+4`)** — about 5%
  narrower, tracking the measured fall, and essentially a √k accumulation of the `+1` value
  (0.134 × √2 = 0.190 ≈ 0.186; × √3 = 0.232 ≈ 0.230; × √4 = 0.268 ≈ 0.266). The case ladder is *more* than
  √k (0.088 × √2 = 0.124 < 0.132; × √3 = 0.152 < 0.170; × √4 = 0.176 < 0.204), inflated for the divergence
  and batch risk and then damped for mean reversion.

Tail inflation beyond the lognormal: cases **×0.96/×1.05** at the 80% level and **×0.90/×1.14** at the
90%; deaths **×0.96/×1.08** and **×0.90/×1.24**. The upward asymmetry is larger than last round on both
metrics because the batch channel is no longer hypothetical: **a +34 case / +14 death retrospective
addition is observed inside the anchor window**, and the Kisangani island cluster (>30 community deaths,
no case number) is an identified block that can print in one or two days.

**How the width changes across horizons, and why.**
* **`+1` is by some distance the narrowest of any round so far** (90% case leg 465–698 around 558,
  ×0.83 to ×1.25) because **two of its nine days are fully observed and none is nowcast**. What remains is
  one forecast week whose main identified risks are the New Year reporting dip and its catch-up (two-sided)
  and a further North Kivu batch (upward).
* σ grows to 0.132 at `+2`, 0.170 at `+3` and 0.204 at `+4`, above a √k accumulation, because the
  **magnitude** of the national path is far less identified than its sign: the three-week fit says −0.69%
  and the five-week fit −3.01%, and the two provinces disagree by about 14 points a week.
* Six identified mechanisms drive the tails rather than generic noise:
  (i) **the Ituri/North Kivu divergence resolving either way** — if North Kivu joins Ituri's decline at
  −5%/week the `+4` week falls near 311 (≈ p0.11); if Ituri's fall stalls at −5%/week while North Kivu
  reverts to its reported four-week +5.27% the `+4` week reaches ≈ 475 (≈ p0.84);
  (ii) **further retrospective batches** — one of +34/+14 is already observed on 26 December, Beni defers
  57–80 burial alerts a day, and 30 North Kivu samples were still in process at the cutoff (upper tail);
  (iii) **the Kisangani island cluster** — more than 30 community deaths with no case number, in a province
  whose burial pillar took no swab at all on 26 December; if even half are confirmed inside the window the
  rest block is 15–20 higher a week for two weeks (upper tail, and the main reason the rest block was
  re-based at all);
  (iv) **the holiday reporting dip and catch-up** — 25 and 27 December already printed the week's lowest
  alert counts, and New Year's Day falls inside week 53 (two-sided, concentrated in `+1`/`+2`);
  (v) **the Beni vaccination surge delivering more or less than assumed** — 3 540 persons in a week is a
  genuine ring intensification, but only 131 doses remain against a stated financing and supply rupture, so
  the damping applied from `+2` may be either too small or entirely absent (two-sided, widening with k);
  (vi) **the withheld +314, the 493 unattributed Ituri deaths and the unclosed harmonisation**, last
  reported on 17 December and therefore ten days stale (death upper tail only — the reason hi80/hi90 are
  inflated ×1.08 and ×1.24 for deaths against ×1.05 and ×1.14 for cases).

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (9 d) | 465 | 534 | **558** | 586 | 698 |
| cases +2 | 296 | 374 | **409** | 451 | 591 |
| cases +3 | 269 | 353 | **396** | 449 | 613 |
| cases +4 | 245 | 332 | **381** | 444 | 630 |
| deaths +1 (9 d) | 256 | 304 | **326** | 353 | 473 |
| deaths +2 | 162 | 216 | **245** | 282 | 426 |
| deaths +3 | 147 | 205 | **239** | 284 | 452 |
| deaths +4 | 135 | 194 | **232** | 284 | 471 |

Worked `+1` example (cases, lo90): U_lo90 = 418 × exp(−1.6449 × 0.088) = 418 × 0.865238 = 361.67,
×0.90 tail inflation = 325.50, + 140 observed = **465.50 ⇒ 465**; median = 418 + 140 = **558**; hi90 =
418 × exp(1.6449 × 0.096) = 418 × 1.171057 = 489.50, ×1.14 = 558.03, + 140 = **698.03 ⇒ 698**.
Worked cumulative example at `+4` (cases): lo90 = 14 001 + (465+296+269+245) = 14 001 + 1 275 = **15 276**;
median = 14 001 + (558+409+396+381) = 14 001 + 1 744 = **15 745**; hi90 = 14 001 + (698+591+613+630) =
14 001 + 2 532 = **16 533**.

**Scenario anchoring of the 90% legs.** **Sustaining the two-week fall of −0.69%/week** from 432 gives
429 / 426 / 423 / **420** at `+4`, between hi40 (429) and hi50 (444) — about the **71st percentile**.
**Sustaining the five-week fit of −3.01%/week** gives 419 / 406 / 394 / **382**, essentially the median
(**p0.50**). **Holding flat at 432** gives a `+4` leg of 432, between hi40 (429) and hi50 (444) — about the
**71st percentile**. **Ituri −12% with North Kivu reverting to its reported four-week +5.27%** gives a
wk-56 total of 64 + 371 + 13 = **448**, between hi50 (444) and hi60 (461) — about the **76th percentile**.
**Ituri −12% with North Kivu falling at −5%/week** gives 64 + 234 + 13 = **311**, between lo80 (282) and
lo70 (308) — about the **11th percentile**. Implied sustained weekly ratios off the `+4` leg:
(245/432)^(1/4) = **0.868 (−13.2%/week)** at lo90 and (630/432)^(1/4) = **1.099 (+9.9%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 7 766/15 276 = **50.84%**,
lo50 7 985/15 594 = **51.21%**, median **51.50%**, hi50 8 269/15 931 = **51.90%**, hi90 8 888/16 533 =
**53.76%** — all above the observed 50.47%, as a forward ratio above the cumulative stock ratio requires,
and all far below the known-outcome CFR of **64.17%**.

## 4. Turning points (`forecasts/all/turning_points/2026-12-29.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 472 → 458 → 442 → 454 → 480 → 474
→ 438 → 431 → **432**; week-on-week ratios **0.970, 0.965, 1.027, 1.057, 0.988, 0.924, 0.984, 1.002**;
Rt proxies **1.005** (1 wk), **0.985** (3-wk fit), **0.938** (4 wk), **0.936** (5 wk), **0.961** (6 wk),
**0.983** (8 wk); log-linear fits **−0.69% (3 wk), −2.90% (4 wk), −3.01% (5 wk), −1.84% (6 wk), −0.78%
(8 wk)**. Sample volumes fell about 10% in both provinces while **North Kivu's new-sample positivity rose
to 16.3% for the week and 21% on 27 December**, and the post-mortem share of confirmations rose
36.0% → 36.7% with living-case confirmations **down 8.6%**. **The current case regime is a shallow decline
of roughly −1.8%/week on the fits; every fitted window agrees on the sign for a third round, but the
decline is now entirely an Ituri decline and the national level was flat week-on-week.** *Deaths:* weekly
confirmed deaths 239 → 228 → 239 → 239 → 250 → 302 → 251 → 244 → **260**; ratios **0.954, 1.048, 1.000,
1.046, 1.208, 0.831, 0.972, 1.066**; measured weekly log-sd **0.1071** against cases' **0.0408** (ratio
2.62); fits **+1.78% (3 wk), −4.66% (4 wk), −1.34% (5 wk), +0.47% (6 wk), +1.07% (7 wk)**; Rt proxies
**1.038 / 0.901 / 0.971 / 1.010 / 1.023**. **The current death regime is a very shallow decline that is
hard to distinguish from a plateau**: the 4- and 5-week fits are negative, the 3-, 6- and 7-week fits
positive, and the +6.55% single week contains the **+14 death batch** — on the notified basis week 52 is
243, continuing 251 → 244 → 243, a −1.61%/week three-week fit. **I classify the current death regime as a
shallow decline** (so the mapping keeps the same orientation as cases), on four grounds: the notified
series declines, the 4- and 5-week fits are negative, deaths lag cases and cases are declining, and the
median death path is −2.81%/week. The ambiguity is declared and is the largest judgement call in this
section.

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **432**
cases, **260** deaths), not by the extreme touched; up-then-down paths that end net-flat are `plateau`.
Bands are separated by **sustained weekly ratios ρ = (W(+k)/W(0))^(1/k)**, fixed in ρ across horizons. The
boundary between "still moving in the current direction" and "no longer moving in it" is placed at
**ρ = 1.000** for both metrics, and the outer boundary at **exp(±0.60 σ_w)** using the metric's own
measured weekly log-sd — the same rule as the last several rounds, kept deliberately because last round's
miss (§3.4) traces to the median, not to the boundary.

*Cases* (σ_w = 0.0408 ⇒ exp(±0.60 × 0.0408) = exp(±0.02448) = **0.975817 / 1.024782**). The current regime
is a **decline**, so:
* `continued_trend`: **ρ ∈ [0.975817, 1.000)** — the decline persists at 0 to −2.4%/week. Brackets the
  3-week fit (0.9931), the 6-week (0.9816) and the 8-week (0.9922).
* `peak_decline`: **ρ < 0.975817** — the decline becomes a sustained fall steeper than −2.4%/week (where
  the 4-week fit, 0.9710, the 5-week fit, 0.9699, and the median path, 0.96909, sit).
* `plateau`: **ρ ∈ [1.000, 1.024782)** — the decline is arrested, endpoint net flat to marginally up.
* `reacceleration`: **ρ ≥ 1.024782** — renewed growth above +2.5%/week.
* Level thresholds (432 × 0.975817^k, 432, 432 × 1.024782^k): `+1` **421.55 / 432.00 / 442.71**;
  `+2` **411.36 / 432.00 / 453.68**; `+3` **401.41 / 432.00 / 464.92**; `+4` **391.70 / 432.00 / 476.44**.

*Deaths* (σ_w = 0.1071 ⇒ exp(±0.60 × 0.1071) = exp(±0.06426) = **0.937762 / 1.066369**), same orientation:
* `peak_decline`: **ρ < 0.937762**; `continued_trend`: **ρ ∈ [0.937762, 1.000)**; `plateau`:
  **ρ ∈ [1.000, 1.066369)**; `reacceleration`: **ρ ≥ 1.066369**.
* Level thresholds (260 × 0.937762^k, 260, 260 × 1.066369^k): `+1` **243.82 / 260.00 / 277.26**;
  `+2` **228.64 / 260.00 / 295.66**; `+3` **214.41 / 260.00 / 315.28**; `+4` **201.06 / 260.00 / 336.20**.
The death bands are 2.62× wider than the case bands in log terms, exactly as the measured volatilities
require, and 13% narrower than last round's.

**Derivation from the Numbers distribution (not from the median).** At `+2`, `+3` and `+4` each leg's 19
quantiles **is already a weekly rate**, so the mass below each level threshold is read off by linear
interpolation on the quantile ladder and **every path is classified**. At `+1` the leg is **9 days**, so
each quantile is converted to a weekly rate by the proportional factor **f₁ = 418/558 = 0.749104** for
cases and **f₁ = 253/326 = 0.776074** for deaths (the median leg's week-53 share). This is the one
approximation in the step — it assumes the two observed days take the same share of the leg on every path —
and it is declared as such. Note it is a *smaller* approximation than in previous rounds, because the two
days it scales are observed rather than nowcast.

*Cases `+1`* (weekly-equivalent ladder 348.33, 373.05, 391.03, 395.53, 400.02, 403.77, 407.51, 411.26,
414.25, 418.00, 421.75, 425.49, 429.99, 434.48, 438.98, 444.22, 450.96, 476.43, 522.87 at p = 0.05…0.95):
P(W < 421.55) = 0.50 + 0.05 × (421.55 − 418.00)/(421.75 − 418.00) = 0.50 + 0.05 × 3.55/3.75 = **0.54733**;
P(W < 432.00) = 0.65 + 0.05 × (432.00 − 429.99)/(434.48 − 429.99) = 0.65 + 0.05 × 2.01/4.49 = **0.67238**;
P(W < 442.71) = 0.75 + 0.05 × (442.71 − 438.98)/(444.22 − 438.98) = 0.75 + 0.05 × 3.73/5.24 = **0.78559**.
⇒ peak_decline **0.54733**, continued_trend 0.67238 − 0.54733 = **0.12505**, plateau 0.78559 − 0.67238 =
**0.11321**, reacceleration 1 − 0.78559 = **0.21441**. Rounded to **0.55 / 0.13 / 0.11 / 0.21** (sum 1.00).
*Cases `+2`*: P(<411.36) = 0.50 + 0.05 × 2.36/7 = **0.51686**; P(<432) = **0.65000** (432 is exactly the
hi30 quantile); P(<453.68) = 0.75 + 0.05 × 2.68/11 = **0.76218** ⇒ **0.52 / 0.13 / 0.11 / 0.24**.
*Cases `+3`*: P(<401.41) = 0.50 + 0.05 × 5.41/9 = **0.53006**; P(<432) = 0.65 + 0.05 × 7/12 = **0.67917**;
P(<464.92) = 0.80 + 0.05 × 1.92/17 = **0.80565** ⇒ **0.53 / 0.15 / 0.13 / 0.19**.
*Cases `+4`*: P(<391.70) = 0.50 + 0.05 × 10.70/11 = **0.54864**; P(<432) = 0.70 + 0.05 × 3/15 =
**0.71000**; P(<476.44) = 0.80 + 0.05 × 15.44/21 = **0.83676** ⇒ **0.55 / 0.16 / 0.13 / 0.16**.
*Deaths `+1`* (weekly-equivalent ladder 198.67 … 367.08): P(<243.82) = 0.35 + 0.05 × 0.91/3.88 =
**0.36173**; P(<260) = 0.55 + 0.05 × 3.12/3.88 = **0.59021**; P(<277.26) = 0.75 + 0.05 × 3.31/5.44 =
**0.78042** ⇒ peak_decline **0.36**, continued_trend **0.23**, plateau **0.19**, reacceleration **0.22**.
*Deaths `+2`*: P(<228.64) = 0.35 + 0.05 × 0.64/6 = **0.35533**; P(<260) = 0.60 + 0.05 × 2/7 = **0.61429**;
P(<295.66) = 0.80 + 0.05 × 4.66/12 = **0.81942** ⇒ **0.36 / 0.26 / 0.20 / 0.18**.
*Deaths `+3`*: P(<214.41) = 0.30 + 0.05 × 2.41/7 = **0.31721**; P(<260) = 0.60 + 0.05 × 5/9 = **0.62778**;
P(<315.28) = 0.85 + 0.05 × 3.28/46 = **0.85357** ⇒ **0.32 / 0.31 / 0.23 / 0.14**.
*Deaths `+4`*: P(<201.06) = 0.25 + 0.05 × 7.06/8 = **0.29413**; P(<260) = **0.65000** (260 is exactly the
hi30 quantile); P(<336.20) = 0.85 + 0.05 × 19.20/51 = **0.86882** ⇒ **0.29 / 0.36 / 0.22 / 0.13**.

**Reading the result.** For **cases**, `peak_decline` is modal at every horizon (**0.55 → 0.52 → 0.53 →
0.55**) — the arithmetic of a median path at −3.1%/week meeting a multiplicative boundary that compounds at
only −2.4%/week, so the median itself sits inside `peak_decline` at every k; `continued_trend` climbs
**0.13 → 0.16**, `plateau` **0.11 → 0.13** and `reacceleration` falls **0.21 → 0.16** as the band widens
faster than the boundary does. For **deaths** the orientation is the same but the bands are 2.6× wider:
`continued_trend` — a continuing decline of 0 to −6.2%/week — rises **0.23 → 0.36** and becomes modal from
`+4`, `peak_decline` falls **0.36 → 0.29**, `plateau` rises **0.19 → 0.22** and `reacceleration` falls
**0.22 → 0.13**. A *single* week below 244 is easy given a measured death log-sd of 0.1071, which is why
`peak_decline` is already 0.36 at `+1`; a four-week *sustained* decline of −6.2%/week is hard when cases
are declining at −3.1%/week, which is why it falls away by `+4`. **Taken together: for cases the mass is
0.65–0.71 on "flat or down" (continued_trend + peak_decline); for deaths it runs 0.59 → 0.62 → 0.63 →
0.65.** Probabilities are point-in-time and need not be monotone; for cases `peak_decline` dips to 0.52 at
`+2` and recovers to 0.55 at `+4`, which is exactly the arithmetic of a multiplicative threshold meeting a
widening band around a median whose own weekly ratio is not constant (0.968, 0.978, 0.968, 0.962).

## 5. Spillover (`forecasts/all/spread/2026-12-29.csv`)

**Event windows.** Both events are defined as occurring **after the information cutoff (2026-12-29) and by
`horizon_date`**, so the exposure windows are **5 / 12 / 19 / 26 days = 0.714 / 1.714 / 2.714 / 3.714
weeks** — identical to last round (both the forecast date and the horizons moved by seven days). Each
neighbour is given a constant hazard λ of a first reported importation, with cumulative
P(+k) = 1 − exp(−λ × weeks), which is automatically non-decreasing.

**Evidence base at the anchor.**
* **No neighbour has reported a confirmed case since Uganda's last on 2026-06-21** — **187 case-free days**
  at the anchor and **191 at the cutoff**, with Uganda's outbreak declared over on 28 July 2026 and 821 of
  831 listed contacts having completed 21-day follow-up. **No new country record appeared in the
  repository this round**; the country set is still the same eight.
* **Exportation precedent in this outbreak**: Uganda (15 imported + 5 local, May–June), France (medevac,
  ended 24 June), Kenya (Nairobi; last confirmed case 19 October, `silent`), Nigeria (1 imported, Abuja,
  20 October, `silent`), Switzerland, United Kingdom and Germany (medevacs). **None is a land importation
  into a neighbour since June**, and the two African importations have both now been quiet for ten weeks.
* **DRC trajectory near each border (from §3.1/§3.5).** *Uganda-facing:* **Beni is now the engine of the
  national epidemic** on the Beni–Kasindi axis — **+108 cases in week 51 and +128 in week 52**, cumulative
  **1 609 / 1 052 at CFR 65.4%**, concentrating 35–46% of each day's community deaths, with **contact
  follow-up at 60.1% and 1 107 contacts never seen**, **57–80 burial alerts deferred a day**, and **78 of
  the province's 238 samples on 27 December** coming from the zone. A **strike of the points of control of
  North Kivu over bonuses unpaid for more than three months explicitly affected Beni, Oicha and Mabalako**
  on 20–21 December — i.e. the road-screening network on the Uganda axis was degraded. **Mutwanga grew
  more slowly (+33 against +45) but its contact follow-up is 30.4%**. Katwa, Oicha, Kyondo, Kalunguta,
  Vuhovi, Butembo, Lubero and Mabalako are all active to 26–27 December. On the Ituri side the picture is
  mixed: **Mahagi is 26 days without a confirmed case, Aru and Kambala 30 days, Ariwara 8 days**, and the
  province is declining at −16%/week — **but the point-of-control teams recorded the interception of
  lifeless bodies together with refusals of transfer or of sampling at Mahagi on both 25 and 26 December**,
  which is precisely an unmeasured channel on the West Nile corridor, and Ituri's point-of-entry
  completeness fell to 75.8% on 27 December.
  *South-Sudan-facing:* **Haut-Uélé notified one new confirmed case on 27 December — a death at Watsa
  (Moku health area) explicitly described by INSP as imported from Beni, with 20 contacts identified.**
  This is the first dated DRC-internal export into the South-Sudan-facing province in weeks and it
  demonstrates that the Beni focus is seeding long-distance movement. The DRC-side signal there remains
  measurably under-observed — **three of 13 laboratories (23%) and five of 17 points of entry (29%)
  reporting on 27 December**, **Rungu contact follow-up 45.6% with 99 contacts never seen**, and the
  provincial vaccination campaign stopped for want of doses. Watsa is active to 12-27, Isiro to 12-23,
  Wamba and Pawa to 12-14.
  *CAR-facing:* **Nord-Ubangi is 47 days without a confirmed case and `ended`**; **Bas-Uélé is `ended`**
  (last case 9 October) — but its **infection-prevention supervisors have been on strike since
  23 December**, it **completed no safe burial and took no swab on 27 December**, and **no health zone of
  the province reaches 50% of the alerts expected of it**. The facing signal is therefore *less* observed
  than last round, which offsets the quiet.
  *Republic-of-the-Congo-facing:* **Sud-Ubangi `ended` and 96 days without a positive case**, but on
  27 December **three of its seven points of control were not functional and only 46.6% of its points of
  entry and control were activated**, with a single axis (Port Akula) carrying the traffic.
  *Rwanda-facing:* South Kivu `ended` since 29 May; **Kibirizi still has no second case after 22 November
  (35 days)**; but North Kivu as a whole is growing again and its positivity is rising.
  *Burundi-facing:* **no December movement event is recorded** — the newest entry in the repository's
  corridor record is still 3 November.
  *Tanzania-facing:* no affected province adjoins Tanzania and **no new interception is recorded** after
  the 24 November Makoro event. *Angola/Zambia:* no affected province within ~1 500 km.
  *A new, weakly relevant focus:* the **Kisangani island cluster** sits on the Congo River at the Tshopo
  provincial capital, a major river-transport hub. The river corridor runs downstream towards Mbandaka and
  ultimately towards the Republic of the Congo, and the Uele axis runs north towards CAR. The distances are
  large (~1 000 km) and no movement datum links them, so this supports only a **token uplift** to RoC and
  CAR, explicitly flagged as weak.
* **Preparedness (WHO, 18 October, unchanged at the cutoff).** DRC and Kenya Priority 1A; **Uganda, CAR,
  South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B**; Angola, Ethiopia, Tanzania, Zambia
  Priority 2. Higher preparedness raises the probability that an importation is *detected and reported*
  while lowering the probability that it seeds local transmission; both effects are applied below.

**Adopted `+4` importation probabilities and the implied hazards** (λ from 1 − exp(−3.714λ) = P(+4)):
**Uganda 0.360** (λ = 0.1201634), **South Sudan 0.232** (0.0710586), **CAR 0.182** (0.0540987), **Rwanda
0.078** (0.0218657), **Republic of the Congo 0.058** (0.0160859), **Burundi 0.049** (0.0135288),
**Tanzania 0.019** (0.0051649), **Zambia 0.008** (0.0021626), **Angola 0.005** (0.0013496). Worked example
(Uganda): ln(0.640) = −0.4462871, /3.714 = −0.1201634 ⇒ `+1` = 1 − exp(−0.714 × 0.1201634) =
1 − exp(−0.0857967) = **0.082**; `+2` = 1 − exp(−0.2059600) = **0.186**; `+3` = 1 − exp(−0.3261234) =
**0.278**.
Changes from last round, with reasons: **Uganda 0.350 → 0.360** (+2.9%: Beni is accelerating at +128 cases
a week on the Kasindi axis with follow-up at 60.1% and 1 107 contacts never seen, a point-of-control
strike hit Beni/Oicha/Mabalako, and lifeless bodies were intercepted with refusals of sampling at Mahagi on
two consecutive days — partly offset by Ituri's collapse at −16%/week, Mutwanga's slowdown, the
3 540-person vaccination push at Beni and Uganda's 191 case-free days; the increase is deliberately smaller
than last round's +7.7% because the two biggest new facts pull in opposite directions);
**South Sudan 0.220 → 0.232** (+5.5%, the largest proportional rise: the **Watsa death imported from Beni
on 27 December** is a dated, explicit long-distance export into the facing province, whose measurement
apparatus — three of 13 laboratories, five of 17 points of entry, Rungu follow-up at 45.6% — remains the
worst in the country, and whose vaccination campaign has stopped);
**CAR 0.178 → 0.182** (+2.2%: Nord-Ubangi now 47 days case-free, but Bas-Uélé's supervisors' strike removed
burial and swab ascertainment entirely on 27 December and no zone reaches 50% of expected alerts, so the
facing signal is less observed; plus a token term for the Kisangani river focus);
**Rwanda 0.074 → 0.078** (+5.4%: North Kivu is growing again at +5.3%/week on the reported basis with
positivity at 16–21%, though Kibirizi still produced no second case in 35 days);
**RoC 0.055 → 0.058** (+5.5%: Sud-Ubangi is 96 days case-free but only 46.6% of its points of entry are
activated and three of seven control points are non-functional; plus the token river term);
**Burundi 0.048 → 0.049** (+2.1%: no December corridor event and South Kivu `ended`, so only the regional
term from North Kivu's growth moves it);
**Tanzania 0.018 → 0.019** (+5.6%, a token move on North Kivu's growth; no new corridor evidence);
**Zambia 0.008** and **Angola 0.005** (**held**: no new evidence of any kind).
The net effect is a **second consecutive upward rotation of the eastern arc**, this time driven by Beni's
acceleration and by one dated long-distance export (Watsa) rather than by the national total, which is
still declining.

**Local transmission.** Conditional on a reported importation, local transmission requires unprotected
pre-detection exposure *and* enough remaining time for a secondary case to be confirmed. Of the
importation events in this outbreak, two produced detected local transmission (Uganda 5 local cases of 20;
Kenya secondary cases among already-quarantined contacts), giving a base conditional probability ≈ 0.33 —
but only in the limit of unlimited time. A horizon-dependent fraction of the cumulative importation
probability is therefore applied: **f(+1) = 0.20, f(+2) = 0.26, f(+3) = 0.31, f(+4) = 0.35**, times a
country modifier for detection/response capacity: **CAR and South Sudan ×1.25**, **RoC ×1.15**,
**Burundi ×1.05**, **Uganda and Tanzania ×0.95**, **Angola and Zambia ×0.90**, **Rwanda ×0.80**
(unchanged — no new in-repo evidence on any neighbour's response capacity). Example (Uganda `+4`):
0.360 × 0.35 × 0.95 = **0.120**. Uganda keeps a modifier just below 1 despite its very strong contact
tracing because it is the only neighbour with a demonstrated local chain in this outbreak.

**`ANY_NEIGHBOUR` — dependence assumption.** The nine neighbour events share common drivers (the size and
geographic breadth of DRC transmission, regional movement intensity, and the common WHO readiness
programme), so they are **positively dependent** and independence overstates P(≥1). I therefore use
**ANY = max_i p_i + 0.70 × (P_independent − max_i p_i)**, a 30% shrinkage toward the maximum, which
satisfies the required bounds by construction. Worked example (imported, `+4`): Π(1 − p_i) = 0.640 × 0.768
× 0.818 × 0.922 × 0.942 × 0.951 × 0.981 × 0.992 × 0.995 = **0.321558**, so P_indep = **0.678442**;
max = 0.360; ANY = 0.360 + 0.70 × 0.318442 = **0.583**. Bounds: 0.360 ≤ 0.583 ≤ Σp_i = 0.991 ✓. The same
calculation gives **0.162 / 0.342 / 0.478 / 0.583** (imported) and **0.036 / 0.105 / 0.184 / 0.264**
(local).

**Drivers I could not assess:** no in-repo data on any neighbour's testing volume, alert rate or
laboratory capacity (Uganda's series stops at 28 July); no bilateral movement volumes for any border
except the DRC-side point-of-control totals quoted above; no repository statement on whether any neighbour
currently has suspected cases under investigation; **no outcome for the Tanzanian traveller intercepted at
Makoro on 24 November**; **no outcome for the bodies intercepted and the sampling refused at Mahagi and
Ngote on 25–26 December**; **no case number for the Kisangani island cluster**, so its movement
implications cannot be sized; **no December entry at all in the Burundi corridor record**, so Burundi's
hazard rests on evidence eight weeks old; and no regional prioritisation newer than 18 October, so the
readiness inputs are ten weeks old at the cutoff.

## 6. Underreporting (`forecasts/all/underreporting/2026-12-29.csv`) — nowcast at 2026-12-25

Share of **true** cases (by onset) and deaths (by date of death) up to the anchor that is **never**
reported as confirmed. Reports still pending belong to §7.

1. **Observed-vs-plausible CFR.** Reported 7 066/14 001 = **50.468%**. Taking death ascertainment **0.700**
   and a true CFR of **40%**: true deaths = 7 066/0.700 = **10 094.3**; true cases = 10 094.3/0.40 =
   **25 235.7**; case reporting rate = 14 001/25 235.7 = **0.5548**. At a true CFR of 38%: 26 564.0 ⇒
   **0.5271**; at 42%: 24 034.0 ⇒ **0.5826**. Central **0.527–0.583, midpoint 0.555**.
2. **The Kisangani island cluster — the decisive new negative.** Ebola was confirmed on the island of
   Kisanga at Kisangani **after more than 30 community deaths**, announced 26 December by the provincial
   Minister of Health, **without the number of cases being communicated**, and the province's published
   figures **recorded no new confirmed case that day**. A cluster of that size that reached confirmation
   only through an accumulation of community deaths is direct, dated evidence that a substantial block of
   burden never entered the series. Strongest single negative of the round.
3. **Tshopo's post-mortem ascertainment stopped.** 24 December: **one safe burial of 16 alerts, two swabs,
   18 failures, 69 alerts deferred after 72 carried over**. 26 December: **80 carried over, 10 received,
   no burial and no swab at all, 17 failures, 73 deferred**, attributed to input ruptures, the water
   deficit and community refusals. Deaths are occurring in the province hosting the new cluster without
   any post-mortem confirmation pathway operating.
4. **Bas-Uélé likewise.** Under its supervisors' strike the province **completed no safe burial and took no
   swab on 27 December**, and **no health zone reaches 50% of the alerts expected of it**.
5. **Transfers of validated suspects collapsed to 46.8%** (1 486 of 3 175 across the week) from ≈56.1%, and
   **investigation of validated alerts fell to 76.9%** (2 443 of 3 175) from ≈82.3%. A validated suspect
   who is neither investigated nor transferred is frequently never tested. The largest operational
   negative.
6. **North Kivu's new-sample positivity rose to 16.3% for the week and 21% on 27 December on a 10% smaller
   sample base** (1 062 new samples against ~1 290 the week before), in the province carrying 73.4% of
   national cases. Rising positivity on a shrinking base is the signature of under-ascertainment.
7. **Living-case confirmations fell 39.4 → 36.0 per day (−8.6%)** while the post-mortem share of
   confirmations rose **36.0% → 36.7%**. A system finding fewer of its cases alive is capturing less of
   the living, infectious pool.
8. **Contact follow-up collapsed on the week's last day** — **71.2% nationally (16 400/23 018)** on
   27 December, with **North Kivu 65.4%, Mutwanga 30.4% and Beni 60.1% with 1 107 contacts never seen**,
   on an influx of 1 137 new contacts. The week mean (78.3% excluding the partial 25 December figure) is
   better than week 51's 75.8%, but the denominator is unstable: whole provinces drop in and out
   (7 698 → 24 106 → 23 018 between 25 and 27 December).
9. **Beni's deferred burial alerts** — 80 deferred on 22 December, 60 on 26 December, 57 on 27 December —
   a standing backlog in the zone producing a third of national deaths.
10. **Ituri's post-mortem ascertainment degraded** — swab coverage 79–92% with **3 to 15 failures a day**,
    burial completion 64–82%, **46 of 64 community deaths buried safely (71.9%)**, and **intercepted
    lifeless bodies with refusals of transfer or sampling at Nizi, Mongbwalu, Mahagi and Ngote**.
11. **Haut-Uélé's apparatus remains broken** — **three of 13 laboratories (23%)** and **five of 17 points
    of entry (29%)** reporting on 27 December; **Rungu contact follow-up 45.6% with 99 contacts never
    seen**.
12. **Sud-Ubangi's crossing network is mostly down** — three of seven control points non-functional, only
    **46.6% of points of entry activated**.
13. **Community-incident resolution collapsed** — 18 of 29 incidents unresolved on 26 December and only
    **three of 36 resolved within 48 hours on 27 December**.
14. **Three named strikes ran inside the week** — North Kivu's points of control (Beni, Oicha, Mabalako,
    over bonuses unpaid for more than three months), Bas-Uélé's infection-prevention supervisors, and the
    Oicha decontamination team — with payment arrears of more than seven months in North Kivu and five
    months for Tshopo case management.
15. **Alert effort fell** — 5 186 → **5 105/day** (−1.6%) and validated suspects 494.8 → **453.6/day**
    (−8.3%), with the week's two lowest alert counts on 25 and 27 December.
16. **The +34/+14 batch of 26 December** shows directly that the published cumulative understates at any
    moment. Most of that gap is *timing* and belongs to §7, but it also widens the uncertainty about how
    much never arrives.
17. **The 493 unattributed Ituri deaths and the Ituri/Tshopo harmonisation** have no entry after
    17 December, so their status is ten days stale; the withheld **+314** remains outside the series.
18. **But verification stayed at 100% on every day of the week** — the one unambiguous positive.
19. **Geographic extent frozen for a sixth week** at **69 of 178 health zones (38.8%)** and **249 of 3 104
    health areas (8.0%)**, with Kibirizi still producing no second case after 35 days. Positive, though
    weakened by the fact that the Kisangani cluster sits inside an already-counted zone.
20. **North Kivu's burial swabbing was technically complete on several days** — 88 bodies swabbed with no
    failure (23 Dec), 65 with no failure (26 Dec), 63 with no failure (20 Dec). The constraint is
    throughput, not technique. Positive for the deaths that are reached.
21. **Front-line infections held at 297 for a ninth consecutive day**, with no new retrospective provincial
    revision (last round's +25 Haut-Uélé correction has not repeated). Positive.
22. **Ituri's point-of-entry network reported at 90–100% on five of seven days** on 135 000–186 000
    travellers a day at 96% screened. Positive, weakened by the 75.8% reading on 27 December.
23. **Pharmaceutical interventions take no ascertainment credit.** The Beni vaccination surge (3 540
    persons in the week, 3 277 contacts cumulatively) affects **transmission** (§3.5), not case or death
    **detection**. The accompanying listing of 1 137 new North Kivu contacts marginally improves
    case-finding and is already inside signal 8.
24. **The only independent onset-based read is six weeks old** — WHO (data as of 15 November) records that
    confirmed cases by week of symptom onset peaked in late July–mid-August, stayed above 400/week until
    mid-September and have declined gradually since, to 370 in week 43 and 306 in week 44, with weeks 44–46
    incomplete. Consistent with the reported series having been flatter than the true onset curve.

**Signals I could not assess:** no in-repo estimate of the paucisymptomatic fraction; no serosurvey; no
capture–recapture; no denominator for suspected cases never tested, since the suspected-case columns of the
daily file are stale at 2026-08-04; **no national daily sample total**, so any per-test comparison rests on
provincial lines; **no case count for the Kisangani island cluster**, so its size can only be bounded by
the ">30 community deaths" statement; and **no WHO weekly situation report after the one with data as of
15 November**, so there is no independent assessment of national ascertainment for any of the six most
recent weeks.

⇒ **DRC cases `reporting_rate` 0.555** (50% 0.466–0.641; 90% 0.338–0.754) ⇒ `underreporting_rate`
**0.445** (0.359–0.534; 0.246–0.662) and `underreporting_factor` **1.80** (1.56–2.15; 1.33–2.96).
**Cut 0.013 from 0.568**, the largest single-round cut of the autumn, on signals 2, 3, 4, 5, 6 and 7 — the
Kisangani island cluster, the Tshopo and Bas-Uélé post-mortem standstills, the transfer rate's fall to
46.8% and the investigation rate's to 76.9%, North Kivu's positivity rise on a smaller base, and the 8.6%
fall in living confirmations. Held up by signals 18, 19, 21 and 22 (100% verification every day, extent
frozen for a sixth week, no new retrospective revision, Ituri's point-of-entry coverage). The CFR
triangulation independently centres on **0.555** and the median is set exactly there. The ladder is a
**logit-normal** with logit(0.555) = ln(1.247191) = **0.220893** and **σ = 0.53** (raised one notch from
0.52 — the Kisangani block is an unquantified addition, so the *level* is less well identified than last
round); the 90% legs are widened by hand from the logit-normal's 0.343/0.749 to **0.338/0.754** to carry
the unmeasurable signals (2, 13, 14).

**DRC deaths `reporting_rate` 0.700** (0.626–0.765; 0.504–0.845) ⇒ **0.300** (0.235–0.374; 0.155–0.496)
and factor **1.43** (1.31–1.60; 1.18–1.98). Ladder: logit(0.700) = ln(2.333333) = **0.847298**,
**σ = 0.49** (last round 0.48 — widened one notch because the Tshopo and Bas-Uélé post-mortem standstills
are an unquantified gap in exactly the channel this metric depends on), 90% legs widened by hand from
0.510/0.839 to **0.504/0.845**. Cut 0.012 from 0.712 — more than last round's token — because the death
channel took three specific, dated hits: **Tshopo took no post-mortem swab at all on 26 December while a
cluster of more than 30 community deaths was being announced**, **Bas-Uélé took none on 27 December**, and
**Ituri's post-mortem coverage fell to 72–92% with refusals and intercepted bodies at four named sites**.
Offset by North Kivu's no-failure swab days and 100% verification.

Factor legs mirror correctly: 1/0.555 = **1.80** (median), 1/0.641 = **1.56** is the *lo50*,
1/0.466 = **2.15** the *hi50*, 1/0.754 = **1.33** the *lo90*, 1/0.338 = **2.96** the *hi90*; and for
deaths 1/0.700 = 1.43, 1/0.765 = 1.31, 1/0.626 = 1.60, 1/0.845 = 1.18, 1/0.504 = 1.98.

**Arithmetic closure.** Implied true CFR = (7 066/0.700)/(14 001/0.555) = 10 094.286/25 227.027 =
**40.014%** against the reported 50.468%; and 0.40014 × (0.700/0.555) = 0.40014 × 1.261261 =
**0.504681** ≈ the observed 0.50468 ✓ — the reported CFR is the true CFR times the death:case
ascertainment ratio. Last round the pair was 0.712/0.568 = 1.253521 with an implied true CFR of 39.988%;
this round the ascertainment ratio **widens slightly to 1.261261** (case ascertainment cut marginally more
than death ascertainment) while the reported CFR rose 0.343 points, so the implied true CFR is
**40.01%** — within **0.03 points** of last round and inside the **39.5–40.3%** band that has now held for
**nine consecutive rounds**.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast); had it applied, 3 525 persons
tested for 20 confirmed cases with 821 of 831 contacts completing follow-up would imply a reporting rate
near 0.90. **Kenya, Nigeria, Switzerland, the UK and Germany likewise emit no row** — none is a
land-border neighbour and none is the forecast country.

## 7. Late reporting for the 2026-12-27 cohort (`forecasts/all/future_underreporting/2026-12-29.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **21–27 December 2026**, restricted to those that will *eventually* be reported as
confirmed. All three quantities are fractions **of that eventually-reported cohort**, which is what makes
the coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid.

**Right-truncation as seen on 2026-12-29.** The DRC series covers data dates through **25 December**; the
**26 and 27 December** figures are available as cumulative totals from the spread summary's N°226 and N°227
entries and as increments from the metadata. **All seven cohort days are therefore observed in reporting
terms — the first time in this series of rounds** (every previous round had at least one entirely
unobserved day). The week-0 band is narrowed by roughly 4% relative to last round's shape to reflect the
removal of that observational component; the remaining width is all delay-curve uncertainty.

**Delay evidence available (and what is missing).**
* ***New and decisive:*** WHO (data as of 15 November) states that the weeks at the end of its onset curve
  are incomplete **"because of the delay between symptom onset and reporting, whose median is five days
  and whose 90th percentile is 14 days"**. This is the **first explicit delay distribution in the
  repository** and it replaces the structural construction used in all previous rounds as the primary
  anchor. The case curve below is pinned to **F(14) = 0.900** and a median of about five days.
* *Slower channels now:* **transfers of validated suspects fell to 46.8%** and **investigation to 76.9%**;
  the **post-mortem share of confirmations rose 36.0% → 36.7%** while living confirmations fell 8.6% (for
  the post-mortem share the onset-to-confirmation delay is essentially the onset-to-death interval, which
  is longer); **Beni defers 57–80 burial alerts a day**; **30 of North Kivu's 238 samples were still in
  process on 27 December**; **Haut-Uélé still reports three of 13 laboratories**; **Tshopo took no swab at
  all on 26 December with 73 alerts deferred** and **Bas-Uélé none on 27 December**.
* *Faster channels:* **contact follow-up improved on the week mean (75.8% → 78.3%)**; **100% alert
  verification on every one of the seven days**; North Kivu analysed 208–315 of each day's receipts with
  small pending tails and Ituri tested every sample received on most days; and — the clearest new evidence
  — **the +34 case / +14 death batch of 26 December cleared within two days of the anchor**, showing that
  deferred reports do arrive quickly once the swab is taken.
* **I could not assess directly:** the WHO delay statement is six weeks old and national (no provincial
  split, no update); there is no onset-to-isolation distribution; no national daily sample total; and no
  line list by onset. The deviation of the adopted curve from WHO's measured median is the largest single
  judgement in this deliverable.

**Case delay curve adopted — median 5.11 days**, slightly slower than WHO's measured 5.0 because the cohort
week carries the transfer-rate fall to 46.8%, the investigation fall to 76.9% and a larger North Kivu
deferral backlog than in November; pinned to WHO's 90th percentile.
F(0)=0.024, F(1)=0.074, F(2)=0.154, F(3)=0.265, F(4)=0.383, F(5)=0.489, F(6)=0.592, **F(14)=0.900**,
F(21)=0.962, F(28)=0.985, F(35)=0.9935. Median check: 0.5 is crossed at 5 + (0.500 − 0.489)/(0.592 − 0.489)
= 5 + 0.011/0.103 = **5.11 days** ✓; 90th-percentile check: F(14) = 0.900 ✓ matches WHO exactly.
Averaging over the seven onset days (onset on day *j* has 6 − *j* days available at the week's end):
share confirmed by **2026-12-27** = (0.592+0.489+0.383+0.265+0.154+0.074+0.024)/7 = 1.981/7 = **0.283**
⇒ `unreported_this_week` = **0.717**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) = 0.592 and
F(14) = 0.900 (step 0.308/8 = 0.0385/day) gives 0.6305, 0.6690, 0.7075, 0.7460, 0.7845, 0.8230, 0.8615,
mean 5.2220/7 = **0.746**. By `+2` (14–20 days, step 0.0088571) the mean is F(17) = **0.927**; by `+3`
(21–27, step 0.0032857) it is F(24) = **0.972**; by `+4` (28–34, step 0.0012143) it is F(31) = **0.989**.
⇒ `still_unreported_fraction` **0.254 / 0.073 / 0.028 / 0.011** and `late_report_fraction`
**0.463 / 0.181 / 0.045 / 0.017**.
Identity on the median scenario: 0.463 + 0.181 + 0.045 + 0.017 + 0.011 = **0.717** ✓

**Death delay curve adopted — marginally improved on a composition shift back towards the faster channel.**
Deaths are dated by date of death and the cohort's seven days split **39.9% facility / 60.1% community**
(the 243 notified confirmed deaths of 21–27 December: 97 in treatment centres, 146 community post-mortem),
against 38.0%/62.0% last round — a **1.9-point shift towards the faster channel**. A facility death is a
death in an already-confirmed patient and enters the same day's bulletin (facility F(0) ≈ 0.86, F(1) ≈
0.95, F(2) ≈ 0.975, F(3) ≈ 0.99, F(4) ≈ 0.995, F(5) ≈ 0.998, F(6) ≈ 1.00); a community death requires a
post-mortem swab and a result (community F(0) ≈ 0.25, F(1) ≈ 0.58, F(2) ≈ 0.80, F(3) ≈ 0.876, F(4) ≈ 0.916,
F(5) ≈ 0.941, F(6) ≈ 0.954 — the same two component curves as previous rounds, re-blended at the new
weights). Blending at 0.399/0.601: F(0)=0.49339, F(1)=0.72763, F(2)=0.86983, F(3)=0.92149, F(4)=0.94752,
F(5)=0.96374, F(6)=0.97235 ⇒ same-week share = 5.895949/7 = **0.842**, trimmed to **0.812** for **Tshopo's
zero-swab day with 73 alerts deferred and 80 carried over**, **Bas-Uélé's zero-swab day under its
supervisors' strike**, **Beni's 57–80 daily deferrals**, **Ituri's 3–15 swab failures a day with refusals
at four named sites**, and the unclosed Ituri/Tshopo harmonisation — partly offset by **North Kivu's
no-failure swab days** and the **two-day clearance of the 26 December batch**
⇒ `unreported_this_week` = **0.188** (last round 0.190 — a marginal improvement, the facility share
recovering 1.9 points and the batch clearance offsetting the two provincial standstills).
The residual decays with the same batchy shape as previous rounds, restored to the pre-deterioration
profile because the 26 December batch demonstrated fast clearance (residual ratios
**0.310 / 0.160 / 0.088 / 0.046** of the week-0 residual), giving `still_unreported_fraction`
**0.058 / 0.030 / 0.017 / 0.009** and `late_report_fraction` **0.130 / 0.028 / 0.013 / 0.008**; cumulative
reported shares **0.812, 0.942, 0.970, 0.983, 0.991**.
Identity: 0.130 + 0.028 + 0.013 + 0.008 + 0.009 = **0.188** ✓

**Why deaths are much less truncated than cases, and why they moved in opposite directions this round:**
the death cohort is indexed by an event that is itself the detection trigger for most of it and that occurs
inside a treatment centre for the rest, whereas the case cohort is indexed by an event (onset) that
precedes every step of the detection cascade. Cases worsened **0.706 → 0.717** almost entirely because the
curve was re-anchored on WHO's measured median of five days (the previous rounds' structural curve was
faster at 4.95 days) and secondarily because transfers and investigation both fell; deaths improved
**0.190 → 0.188** because the facility share recovered and the batch channel demonstrably cleared in two
days.

**Intervals.** Quantiles are built from 19 scenarios indexed by delay-curve speed, with a second,
orthogonal driver for tail shape — fast laboratory catch-up (evidenced by 100% verification on all seven
days, small pending tails, Ituri's same-day turnaround and the two-day clearance of the 26 December batch)
against a dragged batch backlog (evidenced by Haut-Uélé's three of 13 laboratories, Tshopo's zero-swab day
with 73 deferrals, Bas-Uélé's strike, Beni's 57–80 daily deferrals, the 76.9% investigation floor, the
46.8% transfer floor and the unclosed Ituri/Tshopo harmonisation). **The scenarios are constructed
explicitly this round** rather than carried over as a shape.
* *Case scenarios.* The driver is the curve's median delay *d*, with the whole curve time-rescaled by
  *d*/5.11. **Fast end d = 3.8 days** (scale 1.3448): same-week share = mean of F(1.3448·j) for j = 0..6 =
  (0.024+0.1016+0.2305+0.3866+0.5281+0.6199+0.6716)/7 = 2.5624/7 = 0.3661 ⇒ `unreported` = **0.634**, and
  still_+1..+4 = **0.148 / 0.034 / 0.010 / 0.004**. **Slow end d = 7.7 days** (scale 0.6637): same-week
  share = (0.024+0.0572+0.1002+0.1533+0.2267+0.3026+0.3809)/7 = 1.2448/7 = 0.1778 ⇒ `unreported` =
  **0.822**, and still_+1..+4 = **0.403 / 0.205 / 0.083 / 0.044**. Each quantity is then interpolated
  linearly in *z* between the median and each end (slope = (median − fast)/1.6449 downward,
  (slow − median)/1.6449 upward), which is what produces every ladder in the CSV. Worked example
  (`unreported_this_week`, lo80): 0.717 − 1.2816 × (0.083/1.6449) = 0.717 − 1.2816 × 0.050459 = 0.717 −
  0.0647 = **0.652**.
* *Death scenarios.* Driver = the same-week share, with **fast 0.128** (a slightly better-than-untrimmed
  blend, justified by the observed two-day batch clearance) and **slow 0.288** (the Tshopo/Bas-Uélé
  standstill generalising and Beni's deferrals compounding), median 0.188; residual decay ratios
  **0.26/0.12/0.06/0.03** (fast), **0.310/0.160/0.088/0.046** (median), **0.40/0.24/0.15/0.09** (slow),
  giving still_+1..+4 of **0.033/0.015/0.008/0.004**, **0.058/0.030/0.017/0.009** and
  **0.115/0.069/0.043/0.026**, interpolated the same way.
* Because the map from scenario to *incremental* `late_report_fraction` is not monotone in the same
  direction at every horizon (a slower curve both delays and flattens arrivals, so at `+1` a slower curve
  gives a *smaller* increment while at `+3` it gives a larger one), the identities hold exactly on each
  scenario but only approximately at the quantile level, as the specification allows. That is why
  `late_report_+1` for cases is **narrowly banded (0.419–0.486)** while `late_report_+3` is wide
  (0.024–0.122).
* `still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
  0.403 ≥ 0.205 ≥ 0.083 ≥ 0.044; cases hi50 0.315 ≥ 0.127 ≥ 0.051 ≥ 0.025; cases median
  0.254 ≥ 0.073 ≥ 0.028 ≥ 0.011; cases lo50 0.211 ≥ 0.057 ≥ 0.021 ≥ 0.008; cases lo90
  0.148 ≥ 0.034 ≥ 0.010 ≥ 0.004; deaths hi90 0.115 ≥ 0.069 ≥ 0.043 ≥ 0.026; deaths hi50
  0.081 ≥ 0.046 ≥ 0.028 ≥ 0.016; deaths median 0.058 ≥ 0.030 ≥ 0.017 ≥ 0.009; deaths lo50
  0.048 ≥ 0.024 ≥ 0.013 ≥ 0.007; deaths lo90 0.033 ≥ 0.015 ≥ 0.008 ≥ 0.004) and never exceeds
  `unreported_this_week` at the same level (the tightest comparison is cases hi90 0.403 ≤ 0.822; for
  deaths hi90 0.115 ≤ 0.288). All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

**1. Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
as the Numbers file: at `+2`–`+4` each of the 19 leg quantiles **is** a weekly rate, and at `+1` each is
converted to a weekly rate by the single proportional factor f₁ (0.749104 for cases, 0.776074 for deaths)
before the mass below each level threshold is interpolated, so **every path is classified**, not the
median (§4 shows the full `+1…+4` arithmetic for both metrics). **Changed from last round:** W(0) moves
418 → **432** (cases) and 238 → **260** (deaths), and — crucially — **both are now fully observed rather
than six-sevenths observed plus a Sunday nowcast**, which removes the error that drove last round's regime
miss (the prior's W(0) of 418 was 14 too low, so its thresholds were all set too low and the realised 432
fell into `reacceleration`). The **band rule is unchanged** (exp(±0.60 σ_w) on each metric's own measured
weekly log-sd, now 0.0408 and 0.1071) and both bands narrowed with the measured volatilities. The **death
mapping stays decline-centred**, with the ambiguity declared in §4: the reported death series is flat-to-up
(+6.55% on the week) but that week contains the +14 batch, and the notified series continues to decline.
The median case path's weekly ratios (0.96759, 0.97847, 0.96822, 0.96212; Rt ≈ 0.93) sit **below**
`continued_trend`'s lower edge of 0.975817, which is why `peak_decline` is modal at 0.52–0.55 everywhere;
the median death path's sustained ρ (0.973, 0.971, 0.972, 0.972) sits **inside** `continued_trend`, which
is why `continued_trend` rises to become modal for deaths at `+4`.

**2. Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
them only through *changes* in reporting over the window. **I assume ascertainment is stable from
27 December to 24 January**, at the §6 pair (cases **0.555**, deaths **0.700**). The assumption is weaker
than usual and is stated as such in both directions: *downward*, three strikes were running at the cutoff,
transfers had fallen to 46.8%, Tshopo and Bas-Uélé had stopped taking post-mortem swabs, and only 131
vaccine doses remained against a stated financing rupture; *upward*, the Kisangani island cluster has now
been publicly announced and will attract response capacity, North Kivu's vaccination arrears were paid, and
1 137 new contacts were listed in the province in a single day. The residual risk is two-sided and is
carried in the bands, not the median. Crucially, §6's **cut** to case ascertainment and §3.5's **refusal to
extrapolate North Kivu off either 317 or 284 alone** are the *same* observation seen twice: a reported
count that jumps by a retrospective batch while positivity rises on a shrinking sample base means both
that reported incidence is lumpy and that detection of the living is worsening — so the true curve in North
Kivu is falling less (or rising more) than the notified one. That is why the North Kivu component carries
an explicit, non-decaying backfill allowance rather than being extrapolated.

The reported death-to-case relationship is kept consistent with the different ascertainment of the two
metrics. The implied true CFR is **40.014%** and the reported CFR is exactly
0.40014 × (0.700/0.555) = **50.47%**, matching the anchor. The forecast cumulative CFR at `+4` is
**51.50%**, which would require the ascertainment ratio to drift from 1.261261 to
0.51496/0.40014 = **1.2869**, i.e. **+2.0%** over four weeks (last round the equivalent drift was +1.3%).
I explicitly do **not** attribute that to an ascertainment change: it is the arithmetic of a forward
*lagged* death:case ratio of 0.585 sitting above the cumulative stock ratio of 0.505, which in turn is
driven by two measured facts — North Kivu's rise to **73.4%** of weekly cases at a provincial case fatality
of **57.3%** against Ituri's 47.9% (and Beni at 65.4%), and Beni's deferred death-alert backlog, which must
eventually print. Death bands stay wider than case bands (σ 0.134 vs 0.088 at `+1`, 0.266 vs 0.204 at
`+4`, close to the measured 2.62× volatility ratio after damping) and **skewed upward** (hi80 ×1.08,
hi90 ×1.24 against ×1.05/×1.14 for cases), justified by four dated quantities: the observed **+14 death
batch**, the **withheld +314**, the **493 unattributed Ituri deaths**, and the **unclosed Ituri/Tshopo
harmonisation**.

**3. Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
never arrive, §7 the delay among those that do. The implied share of the **cohort's true** cases reported
by `+k` is `reporting_rate × (1 − still_unreported_+k)`:

* cases 0.555 × (0.746, 0.927, 0.972, 0.989) = **0.414 / 0.515 / 0.539 / 0.549**, converging on the §6
  asymptote **0.555**;
* deaths 0.700 × (0.942, 0.970, 0.983, 0.991) = **0.659 / 0.679 / 0.688 / 0.694**, converging on
  **0.700**.

At the cohort week's end the cohort stands at 0.555 × 0.283 = **0.157** of true cases and
0.700 × 0.812 = **0.568** of true deaths already reported. All are plausible and nothing exceeds its
asymptote: the case figure at `+1` (0.414) is below the stock-wide rate of 0.555 because a one-week-old
cohort is still filling in, and the gap closes to 0.006 by `+4`. The case figures fell from last round
(0.450 → 0.414 at `+1`) for two independent reasons that happen to push the same way — the reporting rate
was cut and the delay curve was re-anchored on WHO's measured (slower) median. The death figures also fell
slightly (0.669 → 0.659), almost entirely from the reporting-rate cut, since the death delay curve
improved. **The Kisangani island cluster is deliberately split between the two deliverables**: the share of
its >30 community deaths that is eventually swabbed and confirmed belongs to §7's recoverable delay (and is
one reason the rest block is re-based to 13 in §3.5), while the share never confirmed is the single largest
contributor to §6's cut.

**4. Late reporting ↔ numbers.** Late reports arriving inside the horizon intervals are part of the
reported counts in §3.1. §7's `late_report_fraction` of **0.463** says that roughly 46% of the
21–27 December cohort's eventual confirmations print inside the `+1` leg as ordinary backfill, which is
already the dominant part of that leg's 558. **This round, unlike last, the backlog assumption is carried
explicitly in §3.5 as a line item**: North Kivu's **+22/+20/+20/+21 per week** and the rest block's
re-basing from 8 to 13. The two deliverables therefore carry one assumption, consistently: the same
evidence that keeps the §7 case curve slow — Beni's 57–80 daily deferrals, 30 samples in process,
Haut-Uélé's three of 13 laboratories, Tshopo's zero-swab day, the 76.9% investigation and 46.8% transfer
floors — is exactly what funds the §3.5 backfill allowance. The **26 December batch is treated as realised
backfill**: it is inside the anchor-to-`+1` observed segment (the 140 cases / 73 deaths) at face value, and
it is the empirical warrant for assuming further backfill of about two-thirds that size each week rather
than none. The **recent flatness (431 → 432) is read in light of §7 in both directions**: because the §7
case curve was *slowed* (to WHO's measured 5.11-day median), more of week 52's onsets than last round's
have not yet printed, which argues the true week-52 level is higher than 432 and supports setting week 53
only 3.2% below it. But §3.2 also bounds how much of the flatness can be truncation: a truncation-driven
plateau would show *falling* positivity, and instead **North Kivu's positivity rose to 16.3% for the week
and 21% on 27 December on a 10% smaller sample base**, so the reported flatness is if anything an
*under*statement of residual transmission in that province — which is exactly why North Kivu is given a
positive notified trend plus a standing backfill term.

**5. Spillover ↔ the rest.** The spillover file uses the **same anchor (2026-12-25)**, the same horizon
dates and the same hotspot read. The §3.5 component model feeds each neighbour directly:

* the **North Kivu component** (notified +1.85%/week plus a +22/week backfill allowance, on positivity of
  16.3–21%, Beni at +128 cases a week and beds 91% occupied for suspected cases) is the main reason
  **Uganda rises 0.350 → 0.360** — Beni sits on the Kasindi axis, its contact follow-up is 60.1% with
  1 107 contacts never seen, and the points of control at Beni, Oicha and Mabalako were on strike — and the
  whole reason **Rwanda rises 0.074 → 0.078** despite Kibirizi producing no second case in 35 days;
* the **Ituri −12%/week** component pulls the Uganda-facing hazard the other way, and the Ituri border
  zones mostly agree (**Mahagi quiet since 1 December, Aru and Kambala since 27 November**) with
  point-of-entry completeness at 90–100% on five of seven days — **but the same point-of-control record
  reports intercepted lifeless bodies and refusals of sampling at Mahagi on 25 and 26 December**, an
  unmeasured channel on the West Nile corridor. The net Uganda increase of +2.9% is therefore much smaller
  than the Beni signal alone would imply, and smaller than last round's +7.7%, because the two provinces
  now pull hard in opposite directions on the same border;
* the **Watsa case of 27 December**, a death explicitly described as **imported from Beni** into
  Haut-Uélé, is the piece of evidence that moves **South Sudan** most (0.220 → **0.232**): it shows the
  Beni focus seeding movement several hundred kilometres north-west into the province that faces South
  Sudan, and it lands in a province whose measurement apparatus (three of 13 laboratories, five of 17
  points of entry, Rungu follow-up at 45.6%) cannot be relied on to detect the next one. This is the same
  judgement that keeps the §3.5 rest block re-based above its print;
* the **rest-block re-basing to 13** is again where §3.5 and §5 share one judgement. Its two components
  split: **Tshopo's Kisangani island cluster** is interior and bears on no land neighbour directly, but
  argues for a token uplift to **RoC (0.055 → 0.058)** and **CAR (0.178 → 0.182)** through the river and
  Uele corridors, flagged as weak; while **Bas-Uélé's supervisors' strike** — no safe burial, no swab, no
  zone reaching 50% of expected alerts — is the reason CAR is raised rather than cut despite Nord-Ubangi
  being 47 days case-free. **Sud-Ubangi's 96 case-free days** would argue for cutting **RoC**, but **only
  46.6% of its points of entry are activated and three of seven control points are non-functional**, so
  the quiet cannot be trusted and RoC is nudged up instead;
* the absence of any December movement event in the Burundi corridor record and of any new interception
  after 24 November leave **Burundi** and **Tanzania** moved only by the regional term.

The §4 regime mass feeds the spillover level quantitatively as well as qualitatively. For **cases**,
`continued_trend` + `peak_decline` carries **0.68 / 0.65 / 0.68 / 0.71** across `+1`–`+4` — about
two-thirds to seven-tenths of the mass on "flat or declining", up from last round's 0.56–0.61. That rising
mass is why **no neighbour is raised by more than 5.6% this round** even though the hottest zone in the
country grew 18.5% week-on-week: the national trajectory is declining more convincingly than a week ago, so
*country-level* exportation pressure is not rising even where *border-adjacent* pressure is. Conversely,
the **death** metric's regime mass is *not* used to move any hazard, because an importation event is
triggered by an infectious traveller, not by a death.

## 9. Self-check

* **Files written** (first run for this date; none overwrites a previous round):
  `forecasts/all/numbers/2026-12-29.csv` (**16** rows), `forecasts/all/turning_points/2026-12-29.csv`
  (**40**), `forecasts/all/spread/2026-12-29.csv` (**80**), `forecasts/all/underreporting/2026-12-29.csv`
  (**6**), `forecasts/all/future_underreporting/2026-12-29.csv` (**18**). Headers match the specification
  and the previous round's files exactly in all five, as does row ordering.
* **Shared frame identical everywhere:** `forecast_date` 2026-12-29; `anchor_date` 2026-12-25;
  `days_from_anchor` 9 / 16 / 23 / 30; `horizon_date` 2027-01-03 / 2027-01-10 / 2027-01-17 / 2027-01-24;
  `current_week_ending` 2026-12-27 with `horizon_week_ending` = the same four dates; `country` = `DRC`;
  `source_countries` = `DRC`.
* **Numbers:** interval ladders ascending at every one of the 16 rows; cumulative ≥ anchor (minimum
  14 466 > 14 001 for cases; 7 322 > 7 066 for deaths) and non-decreasing across horizons at every
  quantile (e.g. cases lo90 14 466 ≤ 14 762 ≤ 15 031 ≤ 15 276; cases hi90 14 699 ≤ 15 290 ≤ 15 903 ≤
  16 533; deaths lo90 7 322 ≤ 7 484 ≤ 7 631 ≤ 7 766; deaths hi90 7 539 ≤ 7 965 ≤ 8 417 ≤ 8 888);
  `+1` cumulative = anchor + `+1` new at **every** quantile by construction (14 001 + 465 = 14 466 …
  14 001 + 698 = 14 699 for cases; 7 066 + 256 = 7 322 … 7 066 + 473 = 7 539 for deaths); all values are
  non-negative integers.
* **Turning points:** 40 rows. `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` at all eight metric × horizon cells
  — cases: 0.13 + 0.87, 0.13 + 0.87, 0.15 + 0.85, 0.16 + 0.84, with 0.11 + 0.55 + 0.21 = 0.87,
  0.11 + 0.52 + 0.24 = 0.87, 0.13 + 0.53 + 0.19 = 0.85, 0.13 + 0.55 + 0.16 = 0.84; deaths:
  0.23 + 0.77, 0.26 + 0.74, 0.31 + 0.69, 0.36 + 0.64, with 0.19 + 0.36 + 0.22 = 0.77,
  0.20 + 0.36 + 0.18 = 0.74, 0.23 + 0.32 + 0.14 = 0.69, 0.22 + 0.29 + 0.13 = 0.64. Regimes are defined on
  **new** cases and **new** deaths, never on the cumulative series; each metric uses its own series, its
  own W(0) and its own measured weekly volatility; probabilities are read from the Numbers distribution by
  interpolation over all 19 quantiles and are non-monotone where the arithmetic makes them so (cases
  `peak_decline` 0.55 → 0.52 → 0.53 → 0.55; deaths `continued_trend` 0.23 → 0.36).
* **Spillover:** 80 rows (9 neighbours + `ANY_NEIGHBOUR`, each 2 events × 4 horizons). Non-decreasing
  across `+1`–`+4` for all 20 series; `local_transmission ≤ imported_case` everywhere (tightest: Uganda
  `+4` 0.120 ≤ 0.360; South Sudan `+4` 0.102 ≤ 0.232); `ANY_NEIGHBOUR` within
  `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` at all eight cells — imported `+1` 0.082 ≤ 0.162 ≤ 0.212,
  `+2` 0.186 ≤ 0.342 ≤ 0.492, `+3` 0.278 ≤ 0.478 ≤ 0.751, `+4` 0.360 ≤ 0.583 ≤ 0.991; local
  `+1` 0.016 ≤ 0.036 ≤ 0.046, `+2` 0.046 ≤ 0.105 ≤ 0.137, `+3` 0.082 ≤ 0.184 ≤ 0.251,
  `+4` 0.120 ≤ 0.264 ≤ 0.376. Probabilities to 3 decimal places.
* **Underreporting:** 6 rows, no horizon columns. `underreporting_rate` = 1 − `reporting_rate` and
  `underreporting_factor` = 1/`reporting_rate` with bounds swapped, verified at the median and at
  lo90/hi90 for both metrics (cases: 1 − 0.754 = 0.246 and 1/0.754 = 1.33 at lo90; 1 − 0.338 = 0.662 and
  1/0.338 = 2.96 at hi90; deaths: 1 − 0.845 = 0.155 and 1/0.845 = 1.18; 1 − 0.504 = 0.496 and
  1/0.504 = 1.98). All three ladders ascend; `reporting_rate` ∈ (0, 1]; rates to 3 dp, factor to 2 dp.
* **Late reporting:** 18 rows (9 per metric). Medians satisfy both identities (cases
  0.463 + 0.181 + 0.045 + 0.017 + 0.011 = 0.717; deaths 0.130 + 0.028 + 0.013 + 0.008 + 0.009 = 0.188);
  `still_unreported_fraction` is non-increasing in *k* at every quantile level and never exceeds
  `unreported_this_week` at the same level (verified level by level in §7); all fractions lie in [0, 1]
  and are given to 3 dp; `horizon` = 0 for `unreported_this_week` and `+1`–`+4` for the other two.
* **Step-4 relationships:** all five hold as documented in §8 items 1–5 above, with the one declared
  approximation being the proportional 9-day-to-weekly conversion at `+1` in the turning-point step
  (f₁ = 0.749104 cases, 0.776074 deaths), which assumes the two observed days take the same share of the
  leg on every path.
* **Traceability:** every current-outbreak figure in this file traces to a repository file named in §1,
  with the single declared exception that the **26–27 December cumulative totals (14 082 / 7 114 and
  14 141 / 7 139) come from the spread summary's N°226 and N°227 entries rather than from the processed
  series**, whose rows for those two dates carry blanks in both confirmed columns; the disagreement with
  the metadata's grid increments (47/34 and 59/26) is set out and resolved in §2, and the implied
  +34/+14 batch is carried explicitly through §3.2, §3.5, §6 and §7. Every CSV value traces to the
  arithmetic shown in §3.5–§3.7 (Numbers), §4 (turning points), §5 (spillover), §6 (underreporting) or §7
  (late reporting).
* **Safety boundary:** only population-level surveillance quantities, published epidemiological summaries
  and forecasting method are used; no laboratory, diagnostic, sample-handling, sequencing, clinical,
  dosing, product-selection, trial-design or protocol detail appears anywhere in this forecast set, and no
  product or study is named.
