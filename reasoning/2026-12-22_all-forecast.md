# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-12-22

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**. Repository
data only; no internet, no code execution; every current-outbreak figure traces to a file listed in §1 and
every parameter is derived by hand with the arithmetic shown. `forecasts/all/*/2026-12-15.csv` and
`reasoning/2026-12-15_all-forecast.md` are the previous round and are **scored** (§3.4), not copied. There
is no `prior_forecasts/` mount this session; the previous round is read in-repo.

**Headline this round — the composition of the decline has deteriorated, the two provinces have split
apart, and a providers' strike ran through the middle of the cohort week.** National weekly confirmed
cases fell **474 → 438 → 418 (nowcast)** and deaths **302 → 251 → 238 (nowcast)**, so both metrics are now
declining on every window of four weeks or less. But the national average hides a **split**: **Ituri is
collapsing (187 → 153 → 137, four-week log-linear fit −10.43%/week)** while **North Kivu is flat to
rising (255 → 271 → 272 → 275, three-week fit +0.74%, four-week +2.33%)** and now carries **65.8% of
national weekly cases** at a provincial case fatality of **57.2%** against Ituri's 47.8%. Three dated
reversals of last round's positives: **North Kivu's new-sample positivity rebounded from 6.7% (12 Dec) to
7% / 19% / 11% / … / 18% / 14% (13–19 Dec)**; the **post-mortem share of confirmations rose 32.7% → 35.9%**
with **living-case confirmations falling 41.5 → 38.3 per day (−7.7%)**; and the **community share of
confirmed deaths rose 56.5% → 62.0%**. A **strike of the response providers ran to the evening of
17 December**, driving the national contact-follow-up rate from **82.0% to 73.5–74.4%** (week-51 mean
**75.6%** against 81.9%) on a denominator that shrank from ~31 000 to ~26 000, with **Beni at 43% and
1 846 contacts lost to follow-up for more than 72 hours**; the strike's lift was followed immediately by
the week's two largest prints (**73 cases on 18 December, +52.1% on the previous day, and 71 on
19 December**). Against that: **Ituri's measurement is excellent** (85–95% of bodies swabbed, same-day
laboratory turnaround with "none pending" on four days, point-of-entry completeness 95–98% on
155 000–178 000 travellers a day), **North Kivu's burial swabbing recovered** (78 bodies swabbed with no
failure on 16 December; no body left unswabbed on 18 December), **geographic extent is frozen for a fourth
week at 69 of 178 health zones (38.8%) and 249 of 3 104 health areas (8.0%)**, transfers of validated
suspects improved to **≈56%**, and a **Ministry of Health delegation arrived at Beni on 18–19 December**.
The **pharmaceutical channel weakened**: North Kivu's daily vaccination throughput fell from ~460/day to
**34–188/day** (cumulative 10 455 of 14 500 doses received by 17 December, 4 044 remaining) with no dose
left for compassionate use. The median case path is therefore set at **−1.59%/week (implied Rt ≈ 0.966)**
— shallower than the fitted centre because the mix is rotating towards the non-declining province — and
the median death path on a lagged death:case ratio of **0.550** at **−2.06%/week (Rt ≈ 0.956)**. On
spillover the eastern arc is **raised** for the first time this autumn: **Uganda 0.325 → 0.350**
(Mutwanga grew 217 → 262 cases and 92 → 118 deaths in a week on the Kasindi axis; **Ariwara reactivated on
19 December after 25 silent days** on the Aru–Ariwara–Mahagi corridor), **South Sudan 0.212 → 0.220**,
**Rwanda 0.070 → 0.074**; **CAR 0.185 → 0.178** and **RoC 0.057 → 0.055** are trimmed.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/suspects-in-isolation, 2026-05-14 → **2026-12-19** (line 212). New rows since last round: 12-13 **13 278 / 6 635**, 12-14 **13 346 / 6 678**, 12-15 **13 392 / 6 710**, 12-16 **13 445 / 6 741**, 12-17 **13 493 / 6 767**, 12-18 **13 566 / 6 800** (recoveries 3 815; suspects in isolation 1 036). **The 2026-12-19 row exists but its `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` fields are blank** (only recoveries 3 849 and suspects in isolation 909 are filled) — verified directly. Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Confirms `latest_date` **2026-12-18**, `latest_value` **13 566** cases / **6 800** deaths / **3 815** recoveries / **1 036** suspects in isolation. The `insp_fallback` block for **2026-12-19** (sitrep **N°219**, `insp.cd/sitrep-n219-mve-bdbv-19-12-2026/`) carries `national_cumulative_confirmed_cases` **"71"** and `..._deaths` **"43"**: these are **daily increments, not cumulatives**, which is why the combined file left them blank. The `github_parser_conflicts` block proves the pattern — on every December date the "parser_value" equals the day's increment (12-14 **68** = 13 346 − 13 278; 12-15 **46**; 12-16 **53**; 12-17 **48**; 12-18 **73**; deaths **43, 32, 31, 26, 33**), twelve-of-twelve agreement with the GitHub cumulative. **Used as the observed 19 December increment (71 cases / 43 deaths), flagged** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21** ⇒ **180 case-free days at the anchor, 184 at the cutoff** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots: 20 confirmed, 2 deaths, **15 imported + 5 local**, 831 contacts listed, 821 completing 21-day follow-up, 3 525 persons tested. The only data-anchored local:imported ratio available |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1355–1363, `last_confirmed_case_date` **2026-12-19**, `active`): sitreps **N°213–N°219** for reporting days 13–19 December with per-province splits (table in §3.1); **cumulative national total on 19 December 13,637 confirmed cases and 6,843 confirmed deaths (CFR 50.2%)**; geographic extent repeated as **69 of 178 health zones (38.8%) across eight provinces and 249 of 3,104 health areas (8.0%)** in every one of N°202–N°219. Province records: **Ituri** (l. 2713) `active` **12-19**, cumulative **8,723 / 4,170 (CFR 47.8%)**, 28 of 36 zones (77.8%); **North Kivu** (l. 8067) `active` **12-19**, **4,150 / 2,373 (CFR 57.2%)**, 18 of 34 zones; **Haut-Uélé** (l. 23149) `active` **12-18**; **Tshopo** (l. 23910) `active` **12-09**; **Bas Uélé** (l. 27659) **`ended`**, last case 10-09; **Nord Ubangi** (l. 29485) `silent`, last case **11-10**; **Sud Ubangi** (l. 29056) `ended` 09-22; **South Kivu** (l. 12268) `ended` 05-29. Border/watch zones: **Mutwanga** (l. 28622) `active` **12-19**, cumulative **262 / 118** (was 217 / 92 at 12-12); **Beni** (l. 14896) `active` **12-19**, 955 deaths at CFR 65.4%; **Katwa** (l. 9893) 12-19, 798 / 524 (65.7%); **Oicha** (l. 13472) 12-19, 263 / 120; **Musienene** (l. 20844) 12-19; **Kyondo** (l. 13973) 12-19; **Kalunguta**, **Vuhovi**, **Mabalako** all 12-19; **Watsa** (l. 29979) `active` **12-18**; **Isiro** (l. 25844) 12-12; **Wamba** (l. 22221) and **Pawa** (l. 25198) 12-14; **Ariwara** (second episode, l. 30063) **`active` 12-19 — 1 new confirmed case and 1 community death on 19 December, the zone's first since 24 November, cumulative 12 / 3**; **Mahagi** (l. 29710) 12-01 (18 days); **Aru** (l. 12924) 11-27 (22 days); **Kambala** (l. 30011) 11-27; **Kibirizi** (l. 30032) **first and last case 11-22, still no second case (27 days)**; **Tchomia** 10-29; **Drodro** 12-01; **Nia-Nia** 12-03; **Rimba** 12-02; **Lubero** 12-11; **Mangobo** 11-08; **Bafwasende** 11-12. Country records (**8 only, unchanged; no new country record appeared**): **Uganda** (l. 6099) **`ended` 2026-06-21**; **Kenya** (l. 29281) `silent` 10-19; **Nigeria** (l. 29600) `silent` 10-20; France `ended`; Germany, Switzerland, United Kingdom `active` medevac records |
| `data/npi-summaries/npi_summary.json` | **Alert record (l. 1233)** — 13 Dec **4 298** alerts (4 127 living, 171 deaths); 14 Dec **4 724** (4 606/118), 100% verified, **473 (10.0%) validated**, 358 investigated; 15 Dec **5 793** (5 633/160), **556 (9.6%)**, 434 investigated; 16 Dec **4 531** (4 365/166), **492 (10.9%)**, 478 investigated (97.2%), **277 transferred**; 17 Dec **5 533** (5 399/134), **459 (8.3%)**, 379 investigated (82.6%), **261 transferred**; 18 Dec **5 361** (5 216/145), **542 (10.1%)**, 436 investigated (80.4%), **299 transferred**; 19 Dec **5 172** (5 046/126), **447 (8.6%)**, 356 investigated (79.6%), **252 transferred**. **Contact record (l. 2685)** — 13 Dec **79.0% (25 399/32 169)**, 14 Dec **74.4% (21 460/28 842)**, 15 Dec **74.4% (23 713/31 873)**, 16 Dec **74.4% (23 009/30 910)**, 17 Dec **73.5% (18 410/25 055)**, 18 Dec **77.8% (20 669/26 575)**, 19 Dec **78.9% (20 494/25 986)**; the record states explicitly that a **strike of the response providers** depressed follow-up in several health zones and was **lifted in the evening of 17 December 2026**; **Beni progressed to 43% (2 586 of 5 945) but still concentrated 69% of the province's contacts not seen, including 1 846 lost to follow-up for more than 72 hours**. **Laboratory record (l. 5181)** — 13 Dec North Kivu 306 received / 300 analysed, **7% positivity on new samples (13/194)**, Ituri 199 received; 14 Dec NK 260/229, **19% (25/133)**; 15 Dec NK 274/273, **11% (19/166)**; 16 Dec NK 384/376; 17 Dec NK 275/277; 18 Dec NK 462/435, **18% new / 13% re-sample / 26% deaths**; 19 Dec NK 311/292, **14% (26/183)**, Ituri **231 received and tested**. **Burial record, Ituri (l. 3953)** — 13 Dec 75 alerts, 63 burials (84%), **68 of 73 swabbed**; 14 Dec 43 alerts, 38 burials (88%), **38 of 38 swabbed**; 15 Dec 82 alerts, 66 burials (80.5%), 62 of 68 swabbed; 16 Dec 80 alerts, 64 burials (80%), **69 of 73 swabbed**; 17 Dec 66 of 82 (80%), 68 of 76 swabbed; 18 Dec 56 of 75 (74.7%), 63 of 71 swabbed; 19 Dec 57 of 73 (78%), 62 of 68 swabbed. **Burial record, North Kivu (l. 18766)** — 15 Dec 63 new death alerts **plus 82 carried over**, 45 burials, **99 deferred**; 16 Dec 87 **plus 101 carried over**, **78 bodies swabbed with no failure**, 91 burials; 17 Dec 83 **plus 96**, 75 swabbed with two failures, 57 burials; 18 Dec 90 alerts, 78 burials, **no body left unswabbed**; 19 Dec 74 **plus 108 carried over**, 77 burials, 65 swabbed with two failures, **101 deferred**. **Hospitalisation (l. 7880)** — national 1 102 (13 Dec), 1 135 (15, 16), **1 143 (17)**, **1 036 (18)**, **909 (19)**; North Kivu beds 679 → 678 → 678 → 684 → **703 (17 Dec)** → 623 → **578 (19 Dec)** after 191 exits (171 non-case) on 18 Dec and 181 exits (139 non-case) on 19 Dec. **Ring/decontamination, North Kivu (l. 11930)** — 27 of 40 rings opened (13 Dec, 67.5%), 15 of 44 (34%), 29 of 71 (40.8%), **7 of 63 (11.1%, 16 Dec)**, 21 of 29 (72.4%, 17 Dec, "the strike having been lifted"), 37 of 45 (82%, 18 Dec). **IPC score, North Kivu (l. 20073, 21288)** — **46.2% across 10 assessments (17 Dec)**, rising again 18 Dec. **Points of entry (l. 10281)** — Ituri 144 426 (13 Dec, completeness 98.4%), 170 626 (14 Dec), **177 088 (15 Dec)**, 164 171 (16 Dec, 96.8%), 167 368 (17 Dec, 58 of 62), **177 645 (18 Dec, 98.4%)**, 154 774 (19 Dec, 95.2%), 96% screened throughout |
| `data/context-summaries/context_summary.json` | **Mortality record (l. 29428)** — community share of the day's confirmed deaths: **60.5% (14 Dec, 26 of 43)**, **59.4% (15 Dec, 19 of 32)**, **64.5% (16 Dec, 20 of 31)**, **53.8% (17 Dec, 14 of 26)**, **66.7% (18 Dec, 22 of 33)**, **65.1% (19 Dec, 28 of 43)**; Beni alone accounted for 36.4–42.9% of the day's community deaths on 17–18 December and Mutwanga for 15.0% on 16 December. **Daily-trend note (l. 25548)** — 18 December described as "**a sharp daily rebound concentrated in two provinces: new confirmed cases rose 52.1% from the previous day and confirmed deaths 26.9%**". **Lethality (l. 22386)** — 15 Dec North Kivu cumulative CFR **57.1%** against a national 50.1% and Ituri 47.8%, **Beni 65.4%**; 18 Dec **57.0% / 50.1% / 47.8%, Beni 65.7%**. **Contact record (l. 6326)** — provincial detail: 14 Dec North Kivu lowest at **70.2%**, Haut-Uélé 77.4%, Ituri 89.1%, Tshopo 93.6%; 16 Dec Haut-Uélé **79.1%**; 17 Dec no province at threshold; 19 Dec Tshopo 88.2%, Ituri 87.2%. **Laboratory (l. 9765)** — **Haut-Uélé analysed samples from only three of its 13 laboratories (23.1%) on 14, 15, 16 December**; Ituri "**received and tested … with none pending**" on 14, 16, 17 and 19 December; **Bas-Uélé received 59 samples on 17 December of which only 24 were analysed, 32 remained under analysis and three were declared non-compliant**. **Haut-Uélé provincial record (l. 30528)** — 14 Dec point-of-entry completeness **five of 17 (29%)**, laboratory reporting three of 13, contact follow-up 77.4%; **19 Dec point-of-entry completeness recovered to 13 of 17 (76%), laboratory reporting still three of 13, and a sample table that does not reconcile — 62 samples against 55 positives reported**. **Front-line infections (l. 792)** — 272 cumulative to 15 December, **297 from 16 December, the +25 arising entirely from a retrospective revision of Haut-Uélé (32 → 57)**. **Points of entry (l. 7385)** — 14 Dec North Kivu declared only 16 of 23 strategic sites (69.6%) with completeness 14 of 23 (60.9%), Haut-Uélé five of 17 (29%), Bas-Uélé 27 of 61 (44%); **19 Dec the Ituri point-of-entry pillar recorded its 78th positive case — a living person intercepted on 18 December at the Mudzi Bala control point (Nzere health area, Bunia health zone) and confirmed on 19 December**. **Corridor event (l. 10643)** — 16 Dec the FONER Mambasa control point detected a 20-year-old man travelling by bus **from Kisangani towards Butembo** with fever 38.4 °C, the alert being validated. **Refusals/resistance (l. 11792, 13994, 23393)** — a discharge without medical advice at Bambu (15 Dec), two at Mambasa (16 Dec), a **refusal of transfer to the treatment centre at Mongbwalu (19 Dec)**; **seven ambulance calls unanswered at Beni because of a 'ville morte' shutdown day (16 Dec)**; community-incident resolution within 48 hours **10 of 25 (40%) on 15 Dec and five of 31 (16%) on 19 Dec**. **Data management (l. 51317)** — **"The reconciliation was still under way on 17 December 2026": the harmonisation between the data-management pillar and the provinces of Ituri and Tshopo continues with a validation meeting still pending, and 493 Ituri deaths again remain unattributed to any health zone**. **Coordination (l. 8152)** — a **Ministry of Health delegation (the Secretary-General for Health, the Director-General of INSP and the Director-General of INRB) arrived at Beni on 18–19 December**. **Regional prioritisation (l. 7698)** — WHO's **18 October 2026** categorisation remains the newest (DRC and Kenya Priority 1A; Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B; Angola, Ethiopia, Tanzania, Zambia Priority 2). **WHO onset-curve note (l. 49903)** — still the report with **data as of 15 November**: confirmed cases by week of symptom onset peaked between late July and mid-August, stayed above 400/week until mid-September and **have declined gradually since, to 370 in week 43 and 306 in week 44**, with weeks 44–46 incomplete |
| `data/pharma-summaries/pharma_summary.json` | **North Kivu vaccination (l. 8662)** — persons vaccinated per day: **458 (12 Dec), 460 (13 Dec), 153 (14 Dec), 274 (15 Dec), 34 (16 Dec), 85 (17 Dec), 113 (18 Dec), 188 (19 Dec)**; **cumulative 10 455 persons in seven health zones by 17 December, including 998 high-risk contacts, out of 14 500 doses received, 4 044 remaining**; among the pillar's stated challenges, **no dose left for compassionate vaccination in North Kivu**. **Haut-Uélé (l. 9445)** — **8 162 of 8 687 pre-registered vaccinated (13 Dec)**, **8 476 of 9 001 pre-registered (14 Dec)**, with **1 624 doses of remaining stock** to manage and **525 pre-registered persons not yet vaccinated**. Case-management records are used **only** for the population-level facts that care activity continued and that bed counts changed; **no clinical, dosing, product-selection, trial-design or protocol content is taken from them, and no product or study is named** |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-12-15.csv`, `reasoning/2026-12-15_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Not re-read / not available this round (declared):** **no WHO weekly external situation report after the
one with data as of 15 November** exists in the repository — the newest onset-curve statement still ends at
"370 in week 43 and 306 in week 44" — so weeks 47–51 have **no independent WHO trend assessment and no WHO
weekly testing total**. **No national daily sample total is published**: the laboratory record is
per-province, so any national positivity figure would be a reconstruction and is used only directionally.
No regional prioritisation newer than 18 October. No neighbour-country surveillance series other than
Uganda's, which stops at 28 July. **No December entry in the Burundi corridor record** (the newest remains
3 November, a body repatriated through the Kavimvira crossing).

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries and
forecasting method are used. Where repository sources describe vaccination, observational studies, trials,
laboratory work, supportive care or burial operations, only the high-level public-health fact is taken
(that an activity continued, its coverage or dose-receipt count, a supply constraint's existence or relief,
or whether an outcome was reported). **No laboratory, diagnostic, sample-handling, sequencing, clinical,
dosing, product-selection, trial-design or protocol detail is retrieved, restated, reconstructed or
inferred anywhere in this file**, and no product or study is named; the repository passages that contain
such material are used only for the surveillance and programme-coverage context they also carry.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-12-22** (pipeline runtime contract, a Tuesday). Information cutoff =
  **2026-12-22T06:05Z**; the newest items used are INSP sitrep **N°219 for data date 19 December**
  (published 20 December) and the pharma record's entry reported 20 December.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya, Nigeria, France, Switzerland, the United Kingdom and Germany are `active` or
  `silent` but none has a land border with DRC, so none emits a row**; they enter only as evidence (§5).
* `anchor_date` = **2026-12-18** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases **or** deaths. `anchor` = **13 566 cumulative confirmed cases** and **6 800
  confirmed deaths** (verified directly from the file, line 211, and against the metadata's
  `latest_date`/`latest_value`). **The 2026-12-19 row of the series exists but carries blanks in both
  confirmed columns**, so it cannot be the anchor. **Disagreement with another in-repo source, declared:**
  the spread summary's DRC record states a cumulative national total of **13,637 confirmed cases and 6,843
  confirmed deaths** for 19 December, and the metadata's `insp_fallback` carries **71 / 43** as that day's
  grid values; 13 566 + 71 = 13 637 ✓ and 6 800 + 43 = 6 843 ✓, so the two sources agree with each other
  and the series simply omits the row because the parser returned increments rather than cumulatives. I
  keep the **series** as the anchor basis (as the specification requires) and use the **19 December
  increment of 71 cases / 43 deaths as observed data inside the `+1` leg**, flagged wherever it is used.
* Crude CFR at the anchor 6 800/13 566 = **50.125%** (49.947% at 12-12) — **up 0.178 points in six days**,
  against +0.315 points in the seven days before that, i.e. the CFR drift is still decelerating.
  Recoveries **3 815** ⇒ known-outcome CFR 6 800/(6 800 + 3 815) = 6 800/10 615 = **64.06%**; **2 951**
  confirmed cases have neither died nor recovered in the series.
* **Day-of-week arithmetic, verified independently.** 2026-11-01 was a Sunday ⇒ 11-08, 11-15, 11-22, 11-29,
  **12-06, 12-13, 12-20 and 12-27 are Sundays**, so the anchor 2026-12-18 is a **Friday** and 2026-12-22 is
  a **Tuesday** ✓. (Cross-check: 2026-01-01 was a Thursday; 2026-12-22 is day-of-year 356, i.e. 355 days
  after 1 January, 355 mod 7 = 5, Thursday + 5 = **Tuesday** ✓.) First four Sundays strictly after
  2026-12-22: **2026-12-27, 2027-01-03, 2027-01-10, 2027-01-17** ✓ (December has 31 days, so 12-27 + 7 =
  2027-01-03). `days_from_anchor` from 2026-12-18: **9, 16, 23, 30** (12-18 → 12-27 is 9 days; 12-18 →
  12-31 is 13 days, + 3 = 16) ✓.
* `current_week_ending` = **2026-12-20**, the latest Sunday on or before the forecast date. Its horizons
  `+k` = 12-20 + 7k = **12-27 / 2027-01-03 / 2027-01-10 / 2027-01-17** = the same four dates as
  `horizon_date` ✓
* **The anchor is a Friday, so `+1` is a 9-day bridging leg**: Saturday 19 December (**observed**: 71 cases,
  43 deaths), Sunday 20 December (**unobserved — one-day nowcast**), plus the whole of the week
  21–27 December. `+2` = 28 December – 3 January, `+3` = 4–10 January, `+4` = 11–17 January.
  9 + 7 + 7 + 7 = **30** ✓.
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data-quality checks this round

1. **Monotonicity.** Cases 13 210 → 13 278 → 13 346 → 13 392 → 13 445 → 13 493 → 13 566, strictly
   increasing on every reported day ✓. Deaths 6 598 → 6 635 → 6 678 → 6 710 → 6 741 → 6 767 → 6 800 ✓
2. **Daily increments vs the sitrep narrative — twelve of fourteen match exactly; two differ by one.**
   Cases: 13 Dec **68** implied by the series (13 278 − 13 210) against the narrative's **67** (**−1
   discrepancy**); 14 Dec **68** ✓; 15 Dec **46** ✓; 16 Dec **53** ✓; 17 Dec **48** ✓; 18 Dec **73** ✓;
   19 Dec **71** (narrative only). Deaths: 13 Dec **37** implied against the narrative's **36** (**−1**);
   then **43, 32, 31, 26, 33** ✓ and 19 Dec **43** (narrative only). The 13 December one-unit gap in both
   metrics is carried forward as noise; it moves the week-50 total by at most one in each metric and
   nothing in this file turns on it.
3. **Provincial closure for all seven days.** 13 Dec Ituri 15 + North Kivu 51 = 66 against the narrative's
   67 (1 elsewhere); 14 Dec 27 + 38 = 65 against 68 (**three provinces**, 3 elsewhere); 15 Dec 15 + 30 = 45
   against 46 (1); 16 Dec 17 + 36 = **53** ✓ (**two provinces**); 17 Dec 15 + 33 = **48** ✓ (two);
   18 Dec 19 + 53 = 72 against 73 (1); 19 Dec 25 + 46 = **71** ✓. Week-51 Mon–Sat: **Ituri 118, North Kivu
   236, elsewhere 5; sum 359** = (13 566 − 13 278) + 71 ✓
4. **Provincial cumulatives close to the national total.** Ituri 8 723 + North Kivu 4 150 = 12 873 against
   a national 13 637 on 19 December, residual **764** for Haut-Uélé + Tshopo + Bas-Uélé + the Ubangis +
   South Kivu; deaths 4 170 + 2 373 = 6 543 against 6 843, residual **300**. Week-on-week the provincial
   cumulatives close exactly: Ituri 8 590 → 8 723 = +133 = 15+27+15+17+15+19+25 ✓; North Kivu 3 863 →
   4 150 = +287 = 51+38+30+36+33+53+46 ✓
5. **One unobserved cohort day.** INSP dailies cover data dates through 19 December (N°219, published
   20 December); **2026-12-20 is not in any source**, so week 51 is six-sevenths observed and the
   late-reporting cohort week (14–20 December) has one entirely unobserved day — **the same structure as
   the last three rounds**, so the §7 week-0 band *scale* is carried over rather than re-inflated.
6. **The +314 Ituri death harmonisation is still withheld, now for 50 consecutive bulletins.** The anchor
   reconciles to the un-harmonised basis exactly: **6 598 at 12 December + 37+43+32+31+26+33 = 202 daily
   increments = 6 800** ✓, with no batch jump anywhere in the week. Separately, **493 Ituri confirmed
   deaths remain on a "to be allocated" line** — unchanged since 16 October, and *already inside* the
   national cumulative, so it is a zone-attribution backlog, not a withheld addition. The
   **Ituri/Tshopo harmonisation and reconciliation exercise is still explicitly under way with a validation
   meeting pending (17 December)**. All three drive the upward skew of the death bands (§3.7) and the §6
   death reporting rate; none is in the median.
7. **Geographic extent frozen for a fourth week.** **69 of 178 health zones (38.8%)** and **249 of 3 104
   health areas (8.0%)**, repeated identically in N°202–N°219. **Kibirizi still has no second case after
   22 November (27 days)**; **Mahagi 18 days**, **Aru and Kambala 22 days**. The one offsetting movement is
   **Ariwara, which produced a case on 19 December after 25 silent days**.
8. **A retrospective provincial revision landed inside the week.** Cumulative front-line infections jumped
   **272 → 297 on 16 December**, the entire +25 arising from **Haut-Uélé (32 → 57)** — direct evidence that
   the province's figures are being revised upward retrospectively while its laboratory reporting covers
   three of 13 zones.
9. **A named, dated surveillance shock.** The contact record states that a **strike of the response
   providers** depressed follow-up in several health zones and was **lifted in the evening of
   17 December 2026**. The national follow-up rate ran 82.0 → 79.0 → 74.4 → 74.4 → 74.4 → 73.5 → 77.8 →
   78.9%, and the two days after the lift produced the week's two largest case prints (73 and 71). This is
   treated as a **suppression-then-catch-up** pattern, roughly neutral on the week total and a genuine
   two-sided driver of the `+1` tails.

## 3. Numbers (`forecasts/all/numbers/2026-12-22.csv`)

### 3.1 Weekly (Sunday) series, with a one-day nowcast to close week 51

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
| 12-06 | 49 | 12 840 | 6 384 | 474 | 302 | 0.637 |
| 12-13 | 50 | **13 278** | **6 635** | **438** | **251** | 0.573 |
| **12-20** | **51** | *(13 696 est.)* | *(6 875 est.)* | **418 (nowcast)** | **238 (nowcast)** | **0.569** |

**Week 50 is now fully observed and realised at 438 / 251**, against last round's nowcast of 429 / 243 —
the Sunday 13 December print was **68 cases and 37 deaths**, again above the nowcast (59 / 29). That is the
third consecutive round in which the Sunday ratio exceeded the mean used, and it is corrected below.

**The week-51 nowcast, derived by hand.** Six of seven days are observed: **359 cases and 208 deaths** over
14–19 December (68+46+53+48+73+71 and 43+32+31+26+33+43). The missing day is Sunday 20 December. Sunday
ratios (Sunday print ÷ the same week's Mon–Sat daily mean), now with five observations: **cases**
11-15 56/(386/6 = 64.33) = **0.8705**; 11-22 65/(389/6 = 64.83) = **1.0026**; 11-29 48/(432/6 = 72.00) =
**0.6667**; 12-06 82/(392/6 = 65.333) = **1.2551**; **12-13 68/(370/6 = 61.667) = 1.1027**. Mean =
(0.8705 + 1.0026 + 0.6667 + 1.2551 + 1.1027)/5 = 4.8976/5 = **0.97952** (last round a four-Sunday mean of
0.9487). Week 51's Mon–Sat mean is 359/6 = **59.833**, so the Sunday nowcast is 59.833 × 0.97952 =
**58.61 ⇒ 59**, and **W(0) cases = 359 + 59 = 418**. For **deaths** the five Sundays give 25/35.667 =
**0.7009**, 22/36.167 = **0.6083**, 26/37.333 = **0.6964**, 52/41.667 = **1.2480**, **37/35.667 =
1.0374**, mean **0.8582**; week 51's Mon–Sat mean is 208/6 = **34.667**, so the nowcast is
34.667 × 0.8582 = **29.75 ⇒ 30**, and **W(0) deaths = 208 + 30 = 238**.

**Matched six-day comparisons (weeks 49–51 all have six Mon–Sat days reported):**

| Quantity (Mon–Sat) | wk 49 | wk 50 | wk 51 | wk50→51 |
|---|---|---|---|---|
| Confirmed cases | 392 | 370 | **359** | **−3.0%** |
| Confirmed deaths | 250 | 214 | **208** | **−2.8%** |
| Community post-mortem deaths | 158 | 121 | **129** | **+6.6%** |
| Living-case confirmations/day | 39.0 | 41.5 | **38.3** | **−7.7%** |
| Post-mortem share of confirmations | 40.3% | 32.7% | **35.9%** | **+3.2 pts** |
| Community share of confirmed deaths | 63.2% | 56.5% | **62.0%** | **+5.5 pts** |
| Alerts/day | 5 193.5 | 4 921.3 | **5 185.7** | **+5.4%** |
| Validated suspects/day | 512.8 | 504.5 | **494.8** | **−1.9%** |
| Validated suspects transferred | 52.7%\* | 53.7% | **≈56.1%**† | **+2.4 pts** |
| Contact follow-up (mean rate) | 81.5% | 81.9% | **75.6%** | **−6.3 pts** |
| Contacts under follow-up (denominator) | ~30 000 | ~31 000 | **~28 000, ending ~26 000** | falling |

\* single day. † from the four days with published transfers: 277/492, 261/459, 299/542, 252/447 =
1 089/1 940 = **56.1%**. Week-51 alert sum 4 724+5 793+4 531+5 533+5 361+5 172 = **31 114**; validated
473+556+492+459+542+447 = **2 969**; contact-rate mean (74.4+74.4+74.4+73.5+77.8+78.9)/6 = 453.4/6 =
**75.57%**.

**Provincial decomposition.** Week-51 totals are the six observed days plus the Sunday nowcast of 59
allocated in proportion to each province's Mon–Sat share (Ituri 118/359 = 32.9%, North Kivu 236/359 =
65.7%, elsewhere 1.4% ⇒ **19 / 39 / 1**):

| Province | wk 47 | wk 48 | wk 49 | wk 50 | wk 51 | wk51/wk50 | 4-week log-linear fit |
|---|---|---|---|---|---|---|---|
| Ituri | 199 | 185 | 187 | **153** | **137** | 0.895 | **−10.43%/wk** |
| North Kivu | 227 | 255 | 271 | **272** | **275** | 1.011 | **+2.33%/wk** (3-wk fit **+0.74%**) |
| Haut-Uélé + Tshopo + rest | 28 | 40 | 16 | **13** | **6** | 0.462 | suppressed (3 of 13 labs) |
| **Total** | **454** | **480** | **474** | **438** | **418** | **0.954** | **−4.82%/wk (4 wk)** |

Ituri four-week fit (185, 187, 153, 137): ln = 5.220356, 5.231109, 5.030438, 4.919981; x = −1.5, −0.5,
0.5, 1.5 with Σ(x−x̄)² = 5; Σx·y = −7.830534 − 2.615555 + 2.515219 + 7.379972 = **−0.550898**; /5 ⇒ slope
**−0.110180/wk**, exp = 0.895672 ⇒ **−10.43%/week**. Three-week fit (187, 153, 137):
(4.919981 − 5.231109)/2 = **−0.155564** ⇒ **−14.41%/week**.
North Kivu four-week fit (255, 271, 272, 275): ln = 5.541264, 5.602119, 5.605802, 5.616771;
Σx·y = −8.311896 − 2.801060 + 2.802901 + 8.425157 = **+0.115102**; /5 ⇒ **+0.023020/wk**, exp = 1.023287 ⇒
**+2.33%/week**. Three-week fit (271, 272, 275): (5.616771 − 5.602119)/2 = **+0.007326** ⇒ **+0.74%/week**.
**North Kivu now carries 275/418 = 65.8% of national weekly cases (62.1% in week 50).**

### 3.2 Artifact separation — the decline is real but its composition has worsened

* **Testing volume is up, not down.** North Kivu received 306, 260, 274, 384, 275, 462, 311 samples on
  13–19 December (mean **324/day**) against 181–306 in week 50; Ituri 199, —, 203, 228, 244, 266, 231. A
  fall in cases driven by *less* testing is ruled out.
* **But North Kivu's new-sample positivity rebounded.** **6.7% (12 Dec) → 7% (13) → 19% (14) → 11% (15) →
  … → 18% (18) → 14% (19)**. Last round's five-fold within-week collapse did **not** persist; the per-test
  signal in the province carrying 65.8% of national cases is **higher** than a week ago, which is the
  single most important negative of the round and the main reason North Kivu is extrapolated upward.
* **Composition deteriorated — the exact reversal of last round's decisive positive.** Community
  post-mortem confirmations rose **121 → 129 (+6.6%)**, the post-mortem share of confirmations rose
  **32.7% → 35.9%**, and **living-case confirmations fell 41.5 → 38.3 per day (−7.7%)**. The entire
  national fall of 11 cases sits in the *living* channel while the post-mortem channel grew. A system
  finding fewer of its cases alive and more at death is not getting in front of its epidemic.
* **The community share of confirmed deaths rose 56.5% → 62.0%.**
* **The strike is the clearest reporting artifact of the week.** Tue–Thu (15–17 December) printed 46, 53,
  48 cases (mean 49.0/day) while the strike was running; Fri–Sat (18–19 December), after it was lifted on
  Thursday evening, printed 73 and 71 (mean 72.0/day), with INSP itself describing 18 December as "a sharp
  daily rebound". The week total is treated as roughly unbiased (suppression then catch-up) with residual
  catch-up spilling into `+1` — carried in the **upper** `+1` tail, not the median.
* **Ituri's decline is not a detection loss.** Burial swabbing **68/73, 38/38, 62/68, 69/73, 68/76, 63/71,
  62/68** (85–100% of bodies presented), burial completion 74.7–88%, **same-day laboratory turnaround with
  "none pending" on four of six days**, point-of-entry completeness **95.2–98.4%** on **144 000–178 000
  travellers a day at 96% screened**, contact follow-up 87–93%. The province is measuring better than any
  other and still printing fewer cases and fewer deaths. This is the strongest evidence in the file.
* **North Kivu's burial swabbing recovered** — **78 bodies swabbed with no failure (16 Dec)**, **no body
  left unswabbed (18 Dec)**, 75 with two failures (17 Dec), 65 with two (19 Dec) — against two bodies with
  eight failures a week earlier. **But the deferred-alert backlog grew**: carried over **82 → 101 → 96 →
  108**, with **99 then 101 alerts deferred** on 15 and 19 December.
* **Contact follow-up collapsed** — week-51 mean **75.6%** against 81.9%, on a denominator falling from
  ~31 000 to **25 986**, with **North Kivu at 70.2% and Beni at 43%, 1 846 contacts lost to follow-up for
  more than 72 hours**. Both the rate *and* the denominator fell: this is loss of surveillance, not
  improvement by shrinkage.
* **The national patient load fell sharply at week's end** — 1 143 (17 Dec) → 1 036 → **909**, North Kivu
  703 → 623 → **578**, after **191 exits of which 171 non-case (18 Dec)** and **181 of which 139 non-case
  (19 Dec)**. This is a suspect-case clear-out following the strike's end rather than a transmission
  signal, and it is read as neutral.

**Intervention assessment (as the specification requires).** The evidence supports **no material
pharmaceutical effect inside the window, and a weaker one than last round**. North Kivu's daily
vaccination throughput fell from ~460/day (12–13 December) to **153, 274, 34, 85, 113, 188** (14–19
December) — a week total of **847 against 1 837 the week before (−54%)** — with the pillar reporting **no
dose left for compassionate vaccination** despite 4 044 doses remaining in provincial stock, i.e. an
operational rather than a supply constraint. Haut-Uélé advanced only **8 162 → 8 476** with **525
pre-registered persons still unvaccinated**. Ring opening in North Kivu was erratic (**67.5%, 34%, 40.8%,
11.1%, 72.4%, 82%**) and household decontamination poor (11.8–33.3%). On the non-pharmaceutical side the
week is two-sided: point-of-entry coverage in Ituri is at record levels and North Kivu's burial swabbing
recovered, while contact follow-up collapsed under the strike and community-incident resolution fell to
**five of 31 (16%)**. No intervention is assumed to produce a step change; the modest downward pressure
that remains is carried inside the **Ituri −8%/week** multiplier (where the measurement is good and the
decline is observed), **not** as a separate term.

### 3.3 Growth, doubling time, Rt proxy

With **W(0) = 418** cases (ln 418 = 6.035482; ln 438 = 6.082219; ln 474 = 6.161208; ln 480 = 6.173786;
ln 454 = 6.118098; ln 442 = 6.091310; ln 458 = 6.126869; ln 472 = 6.156979; ln 508 = 6.230481):
* 1-week: 418/438 = 0.954338 → ln = −0.046739 ⇒ **−4.67%/wk**, r = −0.0066770/day.
* 2-week: ln(418/474) = −0.125726, /2 = −0.062863 ⇒ **−6.09%/wk**.
* 3-week: ln(418/480) = −0.138304, /3 = −0.046101 ⇒ **−4.50%/wk**.
* 4-week: ln(418/454) = −0.082616, /4 = −0.020654 ⇒ **−2.04%/wk**.
* 5-week: ln(418/442) = −0.055829, /5 = −0.011166 ⇒ **−1.11%/wk**.
* 6-week: ln(418/458) = −0.091388, /6 = −0.015231 ⇒ **−1.51%/wk**.
* Log-linear fits (slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²): **3 wk (49–51)** −0.125726/2 = **−0.062863 (−6.09%)**;
  **4 wk (48–51)** −0.246950/5 = **−0.049390 (−4.82%)**; **5 wk (47–51)** −0.256799/10 = **−0.025680
  (−2.54%)**; **6 wk (46–51)** −0.199677/17.5 = **−0.011410 (−1.13%)**; **8 wk (44–51)** −0.404174/42 =
  **−0.0096232 (−0.96%)**. **Every window is negative**, ranging −0.96% to −6.09% per week with a centre of
  about **−3.1%** — steeper than last round's −0.17% to −5.46% (centre −1.8%).
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k): 1-wk r = −0.0066770 → exp(2.77778 × ln 0.9639442) = exp(−0.1019942) =
  **0.903**; 3-wk fit r = −0.0089804 → exp(−0.1380931) = **0.871**; 4-wk fit r = −0.0070557 →
  exp(−0.1078928) = **0.898**; 5-wk fit r = −0.0036686 → exp(−0.0555792) = **0.946**; 6-wk fit
  r = −0.0016300 → exp(−0.0245583) = **0.976**; 8-wk fit r = −0.0013747 → exp(−0.0206970) = **0.980**.
  **Rt proxy on the fitted windows 0.871–0.980, centred ≈ 0.93** (last round 0.884–0.996, centre 0.96).
  No meaningful doubling time exists at a negative rate.
* **Deaths** (ln 238 = 5.472270; ln 251 = 5.525453; ln 302 = 5.710427; ln 250 = 5.521461; ln 239 =
  5.476463; ln 228 = 5.429345): 1-week 238/251 = **0.9482 (−5.18%)**; 2-week **−11.23%/wk**; 3-week
  **−1.63%/wk**; 4-week **−0.10%/wk**; 6-week **+0.72%/wk**. Fits: **3 wk** −0.238157/2 = **−0.119079
  (−11.23%)**; **4 wk** −0.166274/5 = **−0.033255 (−3.27%)**; **5 wk** −0.004394/10 = **−0.0004394
  (−0.04%)**; **6 wk** +0.157485/17.5 = **+0.0089991 (+0.90%)**; **7 wk** +0.460719/28 = **+0.0164543
  (+1.66%)**. Rt proxies **0.765 (3 wk), 0.930 (4 wk), 0.999 (5 wk), 1.019 (6 wk), 1.036 (7 wk)** —
  envelope on fits **0.765–1.036, centred ≈ 0.94**. **The death metric has turned**: last round every
  window of four weeks or more was positive; now the 3- and 4-week windows are clearly negative, the
  5-week is flat, and only the 6–7-week windows — still dominated by the week-49 catch-up spike of 302 —
  remain positive. This is the single largest structural change from last round and it is carried into §4.
* Measured weekly log-sd over the last eight week-on-week ratios: **cases 0.0466** (mean −0.024375,
  Σ(dev²) = 0.0152214, /7, √) and **deaths 0.1231** (mean −0.022525, Σ(dev²) = 0.1061331, /7, √). Both
  fell (cases −16%, deaths −24%); death volatility is now **2.64×** case volatility, down from 2.93.

### 3.4 Scoring the previous round (`forecasts/all/*/2026-12-15.csv`)

The prior `+1` leg ran 2026-12-12 → 2026-12-20 (8 days) with case median **482** (cumulative 13 692;
50% 13 662–13 726; 90% 13 581–13 846) and death median **267** (cumulative 6 865; 50% 6 839–6 896;
90% 6 786–7 023). Seven of its eight days are now observed: realised **427 cases and 245 deaths** by
19 December (68 + 359; 37 + 208), and with this round's Sunday-20 nowcasts (59 / 30) an 8-day leg of about
**486 cases and 275 deaths**, i.e. cumulative **13 696 / 6 875**.

* **Cases: about 4 above the prior median, at roughly the 53rd percentile.** 486 sits between the prior's
  median (482) and hi10 (488): p = 0.50 + 0.05 × (486 − 482)/(488 − 482) = **0.533**. **A near-exact hit**,
  the second consecutive round at the centre.
* **Deaths: about 8 above the prior median, at roughly the 58th percentile.** 275 sits between hi10 (272)
  and hi20 (278): p = 0.55 + 0.05 × 3/6 = **0.575**. **Also a good hit.**
* **The components were wrong in three offsetting ways, and that is the real lesson.** The prior projected
  week 51 at **423** = Ituri 152 + North Kivu 253 + Haut-Uélé 15 + Tshopo 2 + rest 1; the week realised
  **≈418** = Ituri **137** + North Kivu **275** + rest **6**. So it (i) **under-predicted Ituri's decline**
  (it damped a measured −6.23% to −5.0% and the province fell **−10.4%** on its four-week fit and −14.5%
  on matched days); (ii) **under-predicted North Kivu**, which it set at −1%/week on the strength of a
  within-week positivity collapse that did not persist, while the province printed **+1.1%**; and (iii)
  **over-re-based Haut-Uélé and Tshopo again** (17 predicted against ~6 realised, after 28 against ~16 the
  round before). The total was right because the three errors cancelled.
* **Lessons applied:** (a) the Sunday nowcast ratio moves from a four-Sunday mean of 0.9487 to a
  **five-Sunday mean of 0.97952** (cases) and from 0.8134 to **0.8582** (deaths), because the one Sunday I
  had not seen was 1.1027 — three rounds running the realised Sunday has exceeded the mean used;
  (b) **Ituri is extrapolated at −8.0%/week**, much closer to its measured −10.4% than last round's damping
  of −6.23% to −5.0%; (c) **North Kivu is extrapolated at +1.0%/week**, not −1%, because the positivity
  collapse that justified the cut reversed within a week; (d) the Haut-Uélé/Tshopo/rest block is re-based
  only from **6 to 8**, the smallest re-basing of the autumn, after two consecutive overshoots.
* **Turning points, cases.** The prior's `+1` horizon was 2026-12-20 (week 51), realising ≈ **418**.
  Against the prior's thresholds (414.98 / 429.00 / 443.50 on W(0) = 429), 414.98 ≤ 418 < 429 ⇒
  **`continued_trend`**, to which the prior gave **0.14** — not its modal regime (it gave 0.42 to
  `peak_decline`, whose boundary 418 missed by 3.0 cases). A near-miss, and the first case-regime miss in
  two rounds.
* **Turning points, deaths.** Realised W(+1) ≈ **238**. Against the prior's thresholds
  (220.48 / 243.00 / 267.82 on W(0) = 243), 220.48 ≤ 238 < 243 ⇒ **`plateau`**, to which the prior gave
  **0.25** — its second-largest mass (it gave 0.30 to `peak_decline`). Also a near-miss. **Change made:**
  the death regime mapping is **rebuilt decline-centred** this round (§4), because the death metric's short
  windows have now turned negative and the growth-centred mapping no longer describes the data.
* **Underreporting.** No direct observation scores this deliverable, but the three indicators on which I
  *restored* a notch last round all reversed: the post-mortem share of confirmations rose back **32.7% →
  35.9%**, living confirmations fell **−7.7%**, and the contact rate and denominator both fell. The case
  rate is therefore cut back **0.578 → 0.568** and the death rate **0.718 → 0.712**.
* **Late reporting.** The prior sped the case curve to 4.70 days on a falling post-mortem share; that share
  has risen again and contact follow-up collapsed, so the curve is **slowed back to 4.95 days**
  (`unreported_this_week` 0.689 → **0.706**). The death cohort's facility share fell **43.5% → 38.0%**,
  which lengthens the blend, and North Kivu's deferred-alert backlog grew, so deaths worsen
  **0.184 → 0.190**.
* **Spillover.** **No neighbour recorded a confirmed case in the seven days to the cutoff**; Uganda remains
  `ended` at 2026-06-21 (180 case-free days at the anchor, 184 at the cutoff) and Kenya and Nigeria remain
  `silent`, so all nine neighbour series scored as non-events, consistent with prior `+1` probabilities of
  0.073 (Uganda) down to 0.001. This round the eastern arc is **raised** for the first time this autumn
  (§5), on Mutwanga's acceleration and Ariwara's reactivation.

### 3.5 Central path — component model

Legs: `+1` = **9 days** = Saturday 19 December (**observed 71**) + Sunday 20 December (**nowcast 59**) +
week 52 (21–27 December); `+2` = 28 December – 3 January; `+3` = 4–10 January; `+4` = 11–17 January.

| Component | wk 50 | wk 51 | wk 52 | wk 53 | wk 54 | wk 55 |
|---|---|---|---|---|---|---|
| Ituri | 153 | **137** | 126 (×0.92) | 116 | 107 | 98 |
| North Kivu | 272 | **275** | 278 (×1.01) | 281 | 284 | 287 |
| Haut-Uélé + Tshopo + rest | 13 | **6** | 8 | 8 | 7 | 7 |
| **Total** | **438** | **418** | **412** | **405** | **398** | **392** |

Multiplier justification.
**Ituri −8.0%/week, damped from a measured −10.43%.** 199 → 185 → 187 → **153 → 137**, the two lowest
weekly prints of the autumn, and the decline is accelerating (three-week fit −14.41%). It is **not** a
detection loss: burial swabbing covered **85–100% of bodies presented on every day of the week**, the
laboratory tested every sample received with none pending on four of six days, point-of-entry completeness
ran **95.2–98.4%** on up to **177 645 travellers in a day**, contact follow-up ran **87–93%** (the best in
the country), and the point-of-entry pillar still intercepted and confirmed its **78th positive case** on
18–19 December. Against extrapolating the full −10.4%: the province still has **28 of 36 zones affected
(77.8%)**, Bunia (8 cases on 19 Dec), Mambasa (7), Rwampara (5) and Mandima are all active to 19 December,
**493 of its deaths remain unattributed** and the **harmonisation exercise is still pending validation**,
and a four-week fit built on a two-week fall will over-extrapolate if the fall is partly the unwinding of
an earlier catch-up. Call **−8.0%/week** — closer to the fit than last round's damping, which was the
prior's largest component error.
**North Kivu +1.0%/week — the second sign reversal in two rounds (+1% → −1% → +1%), and deliberately
modest.** 227 → 255 → 271 → **272 → 275**. Four dated facts drive the switch back: (i) **new-sample
positivity rebounded from 6.7% to 7/19/11/…/18/14%** — the per-test signal in the province carrying 65.8%
of national cases is higher than a week ago; (ii) **Mutwanga grew from 217 to 262 cumulative cases and
from 92 to 118 deaths in seven days (+45/+26)** and is the fastest-growing zone in the country, with Beni
printing **17 cases on 19 December** and concentrating 36–43% of the day's community deaths; (iii) its
**three-week fit is +0.74% and its four-week fit +2.33%**, both positive; (iv) **contact follow-up
collapsed to 70.2% provincially and 43% at Beni with 1 846 contacts lost for more than 72 hours**, and
**vaccination throughput fell 54%**. Against a steeper rise: the patient load fell 703 → 578 at week's end
(mostly non-case discharges), burial swabbing recovered to no-failure days, IPC scores rose to 46.2%, a
Ministry of Health delegation arrived at Beni on 18–19 December, and the three-week fit is only +0.74%.
**+1.0%/week** sits between the three-week fit and the four-week fit and below the single-week +1.1%.
**Haut-Uélé + Tshopo + rest re-based to 8, not 6, and held near-flat.** The block printed **16 → 13 → 6**
under a *standing* constraint: **Haut-Uélé's laboratory reporting covers three of its 13 health zones
(23.1%) on every published day**, its **sample table does not reconcile on 19 December (62 samples against
55 positives)**, its point-of-entry completeness ran 29% on 14 December (recovering to 76% by 19
December), and a **+25 retrospective correction to its front-line-infection count landed on 16 December**.
Watsa is active to 12-18, Wamba and Pawa to 12-14, Isiro to 12-12; Tshopo has been quiet since 12-09 and
Bas-Uélé is `ended` but carried an analysis backlog (24 of 59 analysed on 17 December). The four-week mean
of the block is (40+16+13+6)/4 = **18.75**; last round's re-base to 17 overshot a realised 6 and the round
before's to 28 overshot a realised 16. The re-base is therefore cut to **+2 over the print (8)** — the
smallest of the autumn — and decayed to 7 by weeks 54–55.
**No separate backlog allowance at `+1`.** The Haut-Uélé/Tshopo re-basing (+2/week, down from +4 last round
and +11 the round before) *is* the suppression allowance and is carried in every week, because the cause is
a standing capacity constraint. The **strike catch-up** is a genuinely one-off `+1` effect, but it is
already partly realised inside the observed 19 December print of 71 (which is in the leg at face value),
so it is carried in the **`+1` upper tail** rather than in the median — see §3.7.

⇒ Adopted weekly medians **412 / 405 / 398 / 392**. Week-on-week **0.98565, 0.98301, 0.98272, 0.98492**;
mean (392/418)^(1/4): ln(0.937799) = −0.064214, /4 = **−0.0160535, i.e. −1.59%/week**. Implied r =
−0.0160535/7 = **−0.00229336/day** ⇒ Rt = exp(2.77778 × ln 0.98761586) = exp(−0.0346144) = **0.966**.
**Median Rt ≈ 0.97 at every horizon** — inside the §3.3 fitted envelope (0.871–0.980) but near its *upper*
end, i.e. **shallower than the backward fits**. That is deliberate and structural: the national decline of
the last two weeks is an **Ituri** decline, and Ituri's share of national cases falls from 32.8% (wk 51) to
25.0% (wk 55) while North Kivu's rises from 65.8% to 73.2%. A national curve that is the sum of a
−8%/week province and a +1%/week province **must** flatten as the mix rotates, whatever the backward fit
says. Carrying the four-week fit of −4.82% forward unchanged would implicitly assume North Kivu joins
Ituri's decline, which no dated indicator in the file supports.

**Legs.** `+1` = observed **71** + Sunday nowcast **59** + week 52 **412** = **542**; `+2` = **405**;
`+3` = **398**; `+4` = **392**. Cumulative cases: 13 566 + 542 = **14 108**; + 405 = **14 513**;
+ 398 = **14 911**; + 392 = **15 303**. Daily rates 60.2, 57.9, 56.9, 56.0 cases/day against the current
418/7 = 59.7/day. Four-week total 1 737 over 30 days = 57.9/day, i.e. **−3.0%** on the current rate.

### 3.6 Deaths (lagged death:case ratio)

Contemporaneous weekly ratios (deaths ÷ same-week new cases): 0.526 (wk47), 0.521, **0.637** (wk49),
**0.573** (wk50), **0.569** (wk51). **Lagged** ratios (deaths in week *t* ÷ cases in week *t−1*):
**0.5407 (wk47), 0.5507 (wk48), 0.6292 (wk49), 0.5295 (wk50), 0.5434 (wk51)**; five-term mean **0.5587**,
four-term mean (wk48–51) **0.5632**, last-two mean **0.5365**.

**Why 0.550.** Last round I set the lagged ratio at 0.555 and week 51 realised **0.5434** — a small
over-prediction (predicted 0.555 × 438 = 243 deaths against a realised 238), so the value comes down one
notch. Supporting a value **above** week 51's realised 0.5434: North Kivu now carries **65.8%** of weekly
cases at a provincial CFR of **57.2%** against Ituri's **47.8%**, a pure mix effect that must push the
forward ratio up as the mix rotates; **its deferred death-alert backlog grew from 82 to 108 carried-over
alerts with 99–101 deferred daily**, and those must eventually print; the **community share of confirmed
deaths rose 56.5% → 62.0%**; and the **+314**, the **493 unattributed Ituri deaths** and the **pending
harmonisation validation** all sit outside the median. Supporting a value **below** the four-term mean of
0.5632: Ituri's swabbing is excellent and its deaths are falling with its cases (11 on 19 December against
15 on 13 December); the cumulative-CFR drift keeps decelerating (+0.449 points in the six days to 12-05,
+0.315 in the seven to 12-12, **+0.178 in the six to 12-18**); and North Kivu's swabbing recovered, so the
backlog should drain rather than compound. **Adopted: a lagged ratio of 0.550 at every horizon**, between
the last-two mean (0.5365) and the four-term mean (0.5632).

`wk52` = 0.550 × 418 = 229.9 ⇒ **230**; `wk53` = 0.550 × 412 = 226.6 ⇒ **227**; `wk54` = 0.550 × 405 =
222.75 ⇒ **223**; `wk55` = 0.550 × 398 = 218.9 ⇒ **219**. The implied *contemporaneous* ratios are
230/412 = 0.558, 227/405 = 0.560, 223/398 = 0.560, 219/392 = 0.559 — all within one point of week 51's
realised 0.569 and week 50's 0.573, and slightly below them, which is the internal consistency check and
is consistent with a slowly recovering facility share.

**Legs.** `+1` = observed **43** + Sunday death nowcast **30** + week 52 **230** = **303**; `+2` = **227**;
`+3` = **223**; `+4` = **219**. Cumulative deaths **7 103, 7 330, 7 553, 7 772**; cumulative CFR
7 103/14 108 = **50.347%** → 7 330/14 513 = **50.506%** → 7 553/14 911 = **50.653%** → 7 772/15 303 =
**50.788%** — a rise of **+0.663 points** on the anchor's 50.125%, i.e. **+0.155 points/week**, *slower*
than the +0.178 points realised over the last six days, so the median already assumes continued
deceleration. In weekly level terms the death path is 230, 227, 223, 219 against W(0) = 238, i.e.
(219/238)^(1/4) = exp(−0.083199/4) = **0.979415, −2.06%/week**, Rt ≈ **0.956** — slightly steeper than the
case path's −1.59%, which is the mirror of last round (where deaths were set flatter than cases) and
follows from the lagged ratio being set below the four-term mean.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with explicit tail inflation at the 80% and 90% levels.

**The `+1` leg is built on its uncertain part only.** Of the 542-case median, **71 is already observed**
(19 December, from the metadata/spread summary) and carries no uncertainty; the uncertain part is
**U = 59 + 412 = 471** (one Sunday nowcast plus one forecast week — structurally identical to last round's
`+1`, which was also one nowcast day plus one forecast week). The ladder is therefore applied to U with
σ = **0.094 down / 0.100 up**, and the observed 71 is added back: leg(q) = 71 + U(q). The same construction
applies to deaths with the observed **43** and U = 30 + 230 = **260**, σ = **0.142/0.154**. This is a
genuine narrowing relative to a naive whole-leg ladder and it is the one place where this round's
`+1` interval is structurally tighter than last round's.

**σ calibration.** Measured weekly log-sd: cases **0.0466** (0.0554 last round, −16%), deaths **0.1231**
(0.1621, −24%). Adopted σ (down/up):
* **cases 0.094/0.100 on U (`+1`), 0.138/0.148 (`+2`), 0.176/0.191 (`+3`), 0.210/0.230 (`+4`)** — about 5%
  narrower than last round at `+2`–`+4`, i.e. less than the 16% fall in measured volatility, because a new
  and large *structural* uncertainty has appeared: the two main provinces are moving in opposite
  directions and the national path depends on a mix that could rotate either way;
* **deaths 0.142/0.154 on U (`+1`), 0.196/0.214 (`+2`), 0.241/0.265 (`+3`), 0.278/0.310 (`+4`)** — about 7%
  narrower than last round, tracking the fall in measured death volatility, and essentially a √k
  accumulation of the `+1` value (0.142 × √2 = 0.201 ≈ 0.196; × √3 = 0.246 ≈ 0.241; × √4 = 0.284 ≈ 0.278).
  The case ladder is *more* than √k (0.094 × √2 = 0.133 < 0.138; × √3 = 0.163 < 0.176; × √4 = 0.188 <
  0.210), inflated for the provincial-divergence risk and then damped for mean reversion.

Tail inflation beyond the lognormal: cases **×0.96/×1.04** at the 80% level and **×0.90/×1.12** at the
90%; deaths **×0.96/×1.07** and **×0.90/×1.22** — the death asymmetry carrying the withheld **+314**, the
**493 unattributed Ituri deaths** and the **pending Ituri/Tshopo harmonisation validation**, any of which
can land as a single-day batch inside the window.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% case leg 434–693 around 542, ×0.80 to ×1.28) and it is narrower than last
  round's in relative terms because **one of its nine days is already observed**. What remains is one
  unobserved Sunday — whose ratio has ranged 0.667 to 1.255 over five observations — plus one forecast
  week whose main uncertainty is how much of the **post-strike catch-up** has already been paid out in the
  73 and 71 prints of 18–19 December and how much still arrives in week 52. That is an explicitly
  **upward** risk and is why hi80/hi90 sit ×1.04/×1.12 above the lognormal.
* σ grows to 0.138 at `+2`, 0.176 at `+3` and 0.210 at `+4`, above a √k accumulation, because the
  **magnitude** of the national path is far less identified than its sign: the three-week fit says
  −6.09%/week and the eight-week fit −0.96%, a five-point spread, and the two provinces disagree by nine
  points a week.
* Six identified mechanisms drive the tails rather than generic noise:
  (i) **the Ituri/North Kivu divergence resolving either way** — if North Kivu joins Ituri's decline the
  `+4` week falls near 325 (the three-week-fit scenario, ≈ p0.16); if Ituri's fall stalls while North Kivu
  reverts to its four-week +2.33% the `+4` week reaches ≈ 407 (≈ p0.56) and at +5%/week ≈ 439 (≈ p0.69);
  (ii) **residual strike catch-up** — a strike suppresses a week and then prints in a batch; two of the
  batch days are already observed, the rest would land in `+1`–`+2` (upper tail);
  (iii) **the Haut-Uélé/Tshopo re-basing being wrong in either direction** — if their print of 6 is real
  the four-week total is about 8 lower; if their suppressed weeks print back once laboratory reporting
  recovers from three of 13 zones, `+1`–`+2` could be 20–40 higher;
  (iv) **North Kivu's deferred death-alert backlog (108 carried over, 101 deferred on 19 December)**
  draining in a batch (death upper tail);
  (v) **the withheld +314, the 493 unattributed deaths and the pending harmonisation validation**, any of
  which can re-enter the national cumulative on a single day (death upper tail only — the reason hi80/hi90
  are inflated ×1.07 and ×1.22 for deaths against ×1.04 and ×1.12 for cases);
  (vi) **the unobserved Sunday** — a five-observation ratio sample spanning 0.667–1.255 puts roughly ±20
  cases and ±10 deaths of pure nowcast uncertainty into the `+1` leg alone.

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (9 d) | 434 | 513 | **542** | 575 | 693 |
| cases +2 | 291 | 369 | **405** | 448 | 579 |
| cases +3 | 268 | 353 | **398** | 453 | 610 |
| cases +4 | 250 | 340 | **392** | 458 | 641 |
| deaths +1 (9 d) | 228 | 279 | **303** | 331 | 452 |
| deaths +2 | 148 | 199 | **227** | 262 | 394 |
| deaths +3 | 135 | 190 | **223** | 267 | 421 |
| deaths +4 | 125 | 182 | **219** | 270 | 445 |

Worked `+1` example (cases, lo90): U_lo90 = 471 × exp(−1.6449 × 0.094) = 471 × 0.856740 = 403.52, ×0.90
tail inflation = 363.17, + 71 observed = **434.17 ⇒ 434**; median = 71 + 471 = **542**; hi90 = 471 ×
exp(1.6449 × 0.100) = 471 × 1.178798 = 555.21, ×1.12 = 621.83, + 71 = **692.83 ⇒ 693**.
Worked cumulative example at `+4` (cases): lo90 = 13 566 + (434+291+268+250) = 13 566 + 1 243 = **14 809**;
median = 13 566 + (542+405+398+392) = 13 566 + 1 737 = **15 303**; hi90 = 13 566 + (693+579+610+641) =
13 566 + 2 523 = **16 089**.

**Scenario anchoring of the 90% legs.** **Sustaining the one-week fall of −4.67%/week** from 418 gives
398.5 / 380 / 362 / **345** at `+4`, between lo50 (340) and lo40 (351) — about the **27th percentile**.
**Sustaining the three-week fit of −6.09%/week** gives 392.5 / 368.6 / 346.1 / **325**, between lo70 (315)
and lo60 (328) — about the **16th percentile**. **Holding flat at 418** gives a `+4` leg of 418, between
hi20 (416) and hi30 (428) — about the **61st percentile**. **Ituri −8% with North Kivu reverting to its
four-week +2.33%** gives a wk-55 total of 98 + 302 + 7 = **407**, between hi10 (404) and hi20 (416) —
about the **56th percentile**. **North Kivu accelerating to +5%/week with Ituri at −8%** gives
98 + 334 + 7 = **439**, between hi30 (428) and hi40 (442) — about the **69th percentile**. Implied
sustained weekly ratios off the `+4` leg: (250/418)^(1/4) = **0.879 (−12.1%/week)** at lo90 and
(641/418)^(1/4) = **1.113 (+11.3%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 7 436/14 809 = **50.21%**,
lo50 7 650/15 141 = **50.52%**, median **50.79%**, hi50 7 930/15 500 = **51.16%**, hi90 8 512/16 089 =
**52.90%** — all above the observed 50.125%, as a forward ratio above the cumulative stock ratio requires,
and all far below the known-outcome CFR of **64.06%**.

## 4. Turning points (`forecasts/all/turning_points/2026-12-22.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 472 → 458 → 442 → 454 → 480 → 474
→ 438 → **418**; week-on-week ratios **0.970, 0.965, 1.027, 1.057, 0.988, 0.924, 0.954**; Rt proxies
**0.903** (1 wk), **0.871** (3-wk fit), **0.898** (4 wk), **0.946** (5 wk), **0.976** (6 wk), **0.980**
(8 wk); log-linear fits **−6.09% (3 wk), −4.82% (4 wk), −2.54% (5 wk), −1.13% (6 wk), −0.96% (8 wk)**.
Sample volumes rose (North Kivu mean 324/day against 181–306) while **North Kivu's new-sample positivity
rebounded from 6.7% to 14–19%**, and the post-mortem share of confirmations rose **32.7% → 35.9%** with
living-case confirmations **down 7.7%**. **The current case regime is a decline of roughly −3%/week; every
fitted window agrees on the sign for a second round, but the composition has worsened and the decline is
concentrated in one province.** *Deaths:* weekly confirmed deaths 239 → 228 → 239 → 239 → 250 → 302 → 251
→ **238**; ratios **0.954, 1.048, 1.000, 1.046, 1.208, 0.831, 0.948**; measured weekly log-sd **0.1231**
against cases' **0.0466** (ratio 2.64); fits **−11.23% (3 wk), −3.27% (4 wk), −0.04% (5 wk), +0.90%
(6 wk), +1.66% (7 wk)**; Rt proxies **0.765 / 0.930 / 0.999 / 1.019 / 1.036**. **The current death regime
has turned to a mild decline**: the 3- and 4-week windows are clearly negative, the 5-week is flat, and
only the 6–7-week windows, still carrying the week-49 catch-up spike of 302, remain positive.

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **418**
cases, **238** deaths), not by the extreme touched; up-then-down paths that end net-flat are `plateau`.
Bands are separated by **sustained weekly ratios ρ = (W(+k)/W(0))^(1/k)**, fixed in ρ across horizons. The
boundary between "still moving in the current direction" and "no longer moving in it" is placed at
**ρ = 1.000** for both metrics, and the outer boundary at **exp(±0.60 σ_w)** using the metric's own
measured weekly log-sd — the same rule as the last several rounds.

*Cases* (σ_w = 0.0466 ⇒ exp(±0.60 × 0.0466) = exp(±0.02796) = **0.972427 / 1.028355**). The current regime
is a **decline**, so:
* `continued_trend`: **ρ ∈ [0.972427, 1.000)** — the decline persists at 0 to −2.8%/week. Brackets the
  5-week fit (0.9746), the 6-week (0.9886), the 8-week (0.9904) and the median path (0.98407).
* `peak_decline`: **ρ < 0.972427** — the decline becomes a sustained fall steeper than −2.8%/week (where
  the 3-week fit, 0.9391, and the 4-week fit, 0.9518, sit).
* `plateau`: **ρ ∈ [1.000, 1.028355)** — the decline is arrested, endpoint net flat to marginally up.
* `reacceleration`: **ρ ≥ 1.028355** — renewed growth above +2.8%/week.
* Level thresholds (418 × 0.972427^k, 418, 418 × 1.028355^k): `+1` **406.48 / 418.00 / 429.85**;
  `+2` **395.27 / 418.00 / 442.04**; `+3` **384.37 / 418.00 / 454.58**; `+4` **373.77 / 418.00 / 467.47**.

*Deaths* (σ_w = 0.1231 ⇒ exp(±0.60 × 0.1231) = exp(±0.07386) = **0.928802 / 1.076657**). **The current
regime is now a decline too**, so the mapping is the *same orientation* as cases — **a change from last
round**, where deaths were growth-centred:
* `peak_decline`: **ρ < 0.928802**; `continued_trend`: **ρ ∈ [0.928802, 1.000)**; `plateau`:
  **ρ ∈ [1.000, 1.076657)**; `reacceleration`: **ρ ≥ 1.076657**.
* Level thresholds (238 × 0.928802^k, 238, 238 × 1.076657^k): `+1` **221.05 / 238.00 / 256.24**;
  `+2` **205.32 / 238.00 / 275.89**; `+3` **190.70 / 238.00 / 297.03**; `+4` **177.12 / 238.00 / 319.80**.
The death bands are 2.64× wider than the case bands in log terms, exactly as the measured volatilities
require, and 24% narrower than last round's.

**Derivation from the Numbers distribution (not from the median).** At `+2`, `+3` and `+4` each leg's 19
quantiles **is already a weekly rate**, so the mass below each level threshold is read off by linear
interpolation on the quantile ladder and **every path is classified**. At `+1` the leg is **9 days**, so
each quantile is converted to a weekly rate by the proportional factor **f₁ = 412/542 = 0.760148** for
cases and **f₁ = 230/303 = 0.759076** for deaths (the median leg's week-52 share). This is the one
approximation in the step — it assumes the observed Saturday plus the unobserved Sunday take the same
share of the leg on every path — and it is declared as such.

*Cases `+1`* (weekly-equivalent ladder 329.90, 358.79, 378.55, 384.63, 389.96, 394.52, 399.08, 403.64,
407.44, 412.00, 416.56, 421.12, 426.44, 431.00, 437.09, 443.17, 450.77, 477.37, 526.78 at p = 0.05…0.95):
P(W < 406.48) = 0.40 + 0.05 × (406.48 − 403.64)/(407.44 − 403.64) = 0.40 + 0.05 × 2.84/3.80 = **0.43737**;
P(W < 418.00) = 0.55 + 0.05 × 1.44/4.56 = **0.56579**;
P(W < 429.85) = 0.65 + 0.05 × 3.41/4.56 = **0.68739**.
⇒ peak_decline **0.43737**, continued_trend 0.56579 − 0.43737 = **0.12842**, plateau 0.68739 − 0.56579 =
**0.12160**, reacceleration 1 − 0.68739 = **0.31261**. Rounded to **0.44 / 0.13 / 0.12 / 0.31** (sum 1.00).
*Cases `+2`*: P(<395.27) = 0.40 + 0.05 × 4.27/7 = **0.43050**; P(<418) = 0.55 + 0.05 × 5/7 = **0.58571**;
P(<442.04) = 0.70 + 0.05 × 4.04/10 = **0.72020** ⇒ **0.43 / 0.16 / 0.13 / 0.28**.
*Cases `+3`*: P(<384.37) = 0.40 + 0.05 × 3.37/8 = **0.42106**; P(<418) = **0.60000** (418 is exactly the
hi20 quantile); P(<454.58) = 0.75 + 0.05 × 1.58/14 = **0.75564** ⇒ **0.42 / 0.18 / 0.16 / 0.24**.
*Cases `+4`*: P(<373.77) = 0.40 + 0.05 × 1.77/10 = **0.40885**; P(<418) = 0.60 + 0.05 × 2/12 = **0.60833**;
P(<467.47) = 0.75 + 0.05 × 9.48/18 = **0.77633** ⇒ **0.41 / 0.20 / 0.17 / 0.22**.
*Deaths `+1`* (weekly-equivalent ladder 173.07 … 343.10): P(<221.05) = 0.40 + 0.05 × 1.68/3.80 =
**0.42211**; P(<238) = 0.60 + 0.05 × 0.41/4.56 = **0.60450**; P(<256.24) = 0.75 + 0.05 × 4.99/6.08 =
**0.79104** ⇒ peak_decline **0.42**, continued_trend **0.18**, plateau **0.19**, reacceleration **0.21**.
*Deaths `+2`*: P(<205.32) = 0.30 + 0.05 × 0.32/5 = **0.30320**; P(<238) = 0.55 + 0.05 × 5/7 = **0.58571**;
P(<275.89) = 0.80 + 0.05 × 3.89/11 = **0.81768** ⇒ **0.30 / 0.28 / 0.23 / 0.19**.
*Deaths `+3`*: P(<190.70) = 0.25 + 0.05 × 0.70/7 = **0.25500**; P(<238) = **0.60000** (238 is exactly the
hi20 quantile); P(<297.03) = 0.85 + 0.05 × 4.03/42 = **0.85480** ⇒ **0.26 / 0.34 / 0.25 / 0.15**.
*Deaths `+4`*: P(<177.12) = 0.20 + 0.05 × 4.12/9 = **0.22289**; P(<238) = 0.60 + 0.05 × 1/10 = **0.60500**;
P(<319.80) = 0.85 + 0.05 × 17.80/47 = **0.86894** ⇒ **0.22 / 0.38 / 0.26 / 0.14**.

**Reading the result.** For **cases**, `peak_decline` is modal at every horizon (**0.44 → 0.43 → 0.42 →
0.41**, essentially flat) — the arithmetic of a declining median path (the `+1` weekly rate of 412 sits
below W(0) = 418) meeting a multiplicative band whose boundary compounds at only ±2.8%/week while σ grows
faster than the boundary widens, so `continued_trend` climbs **0.13 → 0.20**, `plateau` **0.12 → 0.17** and
`reacceleration` falls **0.31 → 0.22**. For **deaths** the picture is now the *same orientation* as cases
but with much wider bands: `continued_trend` — a continuing decline of 0 to −7.1%/week — rises **0.18 →
0.38** and becomes modal from `+3`, `peak_decline` falls **0.42 → 0.22**, `plateau` rises **0.19 → 0.26**
and `reacceleration` falls **0.21 → 0.14**. A *single* week below 221 is easy given a measured death
log-sd of 0.1231, which is why `peak_decline` is modal at `+1`; a four-week *sustained* decline of
−7.1%/week is hard when cases are only declining at −1.6%/week, which is why it falls away by `+4`.
**Taken together: for cases the mass is 0.56–0.61 on "flat or down" (continued_trend + peak_decline) at
every horizon; for deaths it rises 0.60 → 0.58 → 0.60 → 0.60.** Probabilities are point-in-time and need
not be monotone; for cases `peak_decline` drifts gently from 0.44 to 0.41, which is exactly the arithmetic
of a multiplicative threshold meeting a widening band around a shallowly declining median.

## 5. Spillover (`forecasts/all/spread/2026-12-22.csv`)

**Event windows.** Both events are defined as occurring **after the information cutoff (2026-12-22) and by
`horizon_date`**, so the exposure windows are **5 / 12 / 19 / 26 days = 0.714 / 1.714 / 2.714 / 3.714
weeks** — identical to last round (both the forecast date and the horizons moved by seven days). Each
neighbour is given a constant hazard λ of a first reported importation, with cumulative
P(+k) = 1 − exp(−λ × weeks), which is automatically non-decreasing.

**Evidence base at the anchor.**
* **No neighbour has reported a confirmed case since Uganda's last on 2026-06-21** — **180 case-free days**
  at the anchor and **184 at the cutoff**, with Uganda's outbreak declared over on 28 July 2026 and 821 of
  831 listed contacts having completed 21-day follow-up. **No new country record appeared in the
  repository this round**; the country set is still the same eight (DRC, Uganda, France, Germany, Kenya,
  Nigeria, Switzerland, United Kingdom).
* **Exportation precedent in this outbreak**: Uganda (15 imported + 5 local, May–June), France (medevac,
  ended 24 June), Kenya (Nairobi; last confirmed case 19 October, `silent`), Nigeria (1 imported, Abuja,
  20 October, `silent`), Switzerland, United Kingdom and Germany (medevacs). **None is a land importation
  into a neighbour since June**, and the two African importations have both now been quiet for nine weeks.
* **DRC trajectory near each border (from §3.1/§3.5).** *Uganda-facing:* **Mutwanga is the fastest-growing
  zone in the country** on the Kasindi axis — **217 → 262 cumulative cases and 92 → 118 deaths in seven
  days**, active to 12-19, and accounting for 15.0% of the day's community deaths on 16 December — while
  **Beni printed 17 cases on 19 December** at a cumulative CFR of 65.7% with **contact follow-up at 43%
  and 1 846 contacts lost for more than 72 hours**, and Kyondo, Katwa, Musienene, Oicha, Kalunguta, Vuhovi
  and Mabalako are all active to 12-19. On the Ituri side the picture is mixed: **Mahagi is 18 days quiet,
  Aru and Kambala 22 days, Tchomia 52 days**, and the province is declining at a measured −10.4%/week with
  point-of-entry completeness 95–98% — **but Ariwara produced a confirmed case and a confirmed community
  death on 19 December, its first since 24 November**, and Ariwara sits on the Aru–Ariwara–Mahagi corridor
  that the repository itself describes as running "towards Uganda's West Nile region and Eastern Equatoria
  State in South Sudan". A separate corridor event: a febrile traveller was intercepted on 16 December at
  the FONER Mambasa control point travelling **from Kisangani towards Butembo**, and the Ituri
  point-of-entry pillar confirmed its **78th positive case** (intercepted 18 December at Mudzi Bala,
  confirmed 19 December). *South-Sudan-facing:* **Watsa active to 12-18, Wamba and Pawa to 12-14, Isiro to
  12-12**, and **Ariwara reactivated**; crucially **the DRC-side signal remains measurably under-observed**
  — Haut-Uélé's laboratory reporting covers **three of 13 health zones (23.1%) on every published day**,
  its **sample table does not reconcile on 19 December (62 samples against 55 positives)**, its
  point-of-entry completeness was **five of 17 (29%) on 14 December** before recovering to 76%, and a **+25
  retrospective correction to its front-line-infection count landed on 16 December**. The province's
  printed share of 6 cases a week is therefore not the true hazard. *CAR-facing:* **Nord-Ubangi is 39 days
  without a confirmed case and `silent`**; **Bas-Uélé is `ended`** (last case 9 October) — but it is still
  receiving swabs with an **analysis backlog (59 received, 24 analysed, 32 pending, three non-compliant, 17
  December)** and covered only **27 of 61 notification sites (44%) on 14 December**. *Republic-of-the-
  Congo-facing:* **Sud-Ubangi `ended` and 88 days without a positive case**, still reporting travellers
  (32 200 on 14 December at 93.2% screened). *Rwanda-facing:* South Kivu `ended` since 29 May; **Kibirizi
  still has no second case after 22 November (27 days)**; but North Kivu as a whole has stopped declining.
  *Burundi-facing:* **no December movement event is recorded** — the newest entry in the repository's
  corridor record is still 3 November. *Tanzania-facing:* no affected province adjoins Tanzania and **no
  new interception is recorded** after the 24 November Makoro event. *Angola/Zambia:* no affected province
  within ~1 500 km.
* **Preparedness (WHO, 18 October, unchanged at the cutoff).** DRC and Kenya Priority 1A; **Uganda, CAR,
  South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B**; Angola, Ethiopia, Tanzania, Zambia
  Priority 2. Higher preparedness raises the probability that an importation is *detected and reported*
  while lowering the probability that it seeds local transmission; both effects are applied below.

**Adopted `+4` importation probabilities and the implied hazards** (λ from 1 − exp(−3.714λ) = P(+4)):
**Uganda 0.350** (λ = 0.1159889), **South Sudan 0.220** (0.0668986), **CAR 0.178** (0.0527785), **Rwanda
0.074** (0.0207011), **Republic of the Congo 0.055** (0.0152315), **Burundi 0.048** (0.0132444),
**Tanzania 0.018** (0.0048906), **Zambia 0.008** (0.0021626), **Angola 0.005** (0.0013496). Worked example
(Uganda): ln(0.650) = −0.4307829, /3.714 = −0.1159889 ⇒ `+1` = 1 − exp(−0.714 × 0.1159889) =
1 − exp(−0.0828161) = **0.079**; `+2` = 1 − exp(−0.1988050) = **0.180**; `+3` = 1 − exp(−0.3147939) =
**0.270**.
Changes from last round, with reasons: **Uganda 0.325 → 0.350** (+7.7%, the first increase of the autumn:
**Mutwanga grew +45 cases and +26 deaths in a week** on the Kasindi axis and is now the country's
fastest-growing zone; **Ariwara reactivated on 19 December** after 25 days, on the corridor the sources
themselves name as the Uganda/South Sudan route; **North Kivu stopped declining** and its new-sample
positivity rebounded; **Beni's contact follow-up collapsed to 43% with 1 846 contacts lost for more than
72 hours**, so undetected onward chains are more likely — partly offset by Ituri's steep decline, its
record point-of-entry coverage and Uganda's 184 case-free days);
**South Sudan 0.212 → 0.220** (+3.8%: Ariwara's reactivation and Watsa's continued activity, against a
Haut-Uélé laboratory apparatus that still reports three of 13 zones and now publishes a table that does
not reconcile, so the printed decline there remains a measurement artefact);
**CAR 0.185 → 0.178** (−3.8%: Nord-Ubangi now 39 days case-free and `silent`, Bas-Uélé `ended` for ten
weeks, the national path declining; held up by Bas-Uélé's analysis backlog and 44% site coverage);
**Rwanda 0.070 → 0.074** (+5.7%: North Kivu is no longer declining and its positivity rebounded, though
Kibirizi still produced no second case);
**RoC 0.057 → 0.055** (−3.5%: Sud-Ubangi now 88 days case-free and still reporting);
**Burundi 0.048 → 0.048** (**held**: no December corridor event and South Kivu `ended`, but no new
monitoring evidence in either direction);
**Tanzania 0.018**, **Zambia 0.008** and **Angola 0.005** (**held**: no new corridor evidence, and the
national path's mild decline does not justify a further token cut while the eastern arc is rising).
The net effect is the **first upward rotation of the eastern arc this autumn**, driven by North Kivu's
Kasindi-axis growth and by one dated reactivation (Ariwara) rather than by the national total.

**Local transmission.** Conditional on a reported importation, local transmission requires unprotected
pre-detection exposure *and* enough remaining time for a secondary case to be confirmed. Of the
importation events in this outbreak, two produced detected local transmission (Uganda 5 local cases of 20;
Kenya secondary cases among already-quarantined contacts), giving a base conditional probability ≈ 0.33 —
but only in the limit of unlimited time. A horizon-dependent fraction of the cumulative importation
probability is therefore applied: **f(+1) = 0.20, f(+2) = 0.26, f(+3) = 0.31, f(+4) = 0.35**, times a
country modifier for detection/response capacity: **CAR and South Sudan ×1.25**, **RoC ×1.15**,
**Burundi ×1.05**, **Uganda and Tanzania ×0.95**, **Angola and Zambia ×0.90**, **Rwanda ×0.80**
(unchanged — no new in-repo evidence on any neighbour's response capacity). Example (Uganda `+4`):
0.350 × 0.35 × 0.95 = **0.116**. Uganda keeps a modifier just below 1 despite its very strong contact
tracing because it is the only neighbour with a demonstrated local chain in this outbreak.

**`ANY_NEIGHBOUR` — dependence assumption.** The nine neighbour events share common drivers (the size and
geographic breadth of DRC transmission, regional movement intensity, and the common WHO readiness
programme), so they are **positively dependent** and independence overstates P(≥1). I therefore use
**ANY = max_i p_i + 0.70 × (P_independent − max_i p_i)**, a 30% shrinkage toward the maximum, which
satisfies the required bounds by construction. Worked example (imported, `+4`): Π(1 − p_i) = 0.650 × 0.780
× 0.822 × 0.926 × 0.945 × 0.952 × 0.982 × 0.992 × 0.995 = **0.336517**, so P_indep = **0.663483**;
max = 0.350; ANY = 0.350 + 0.70 × 0.313483 = **0.569**. Bounds: 0.350 ≤ 0.569 ≤ Σp_i = 0.956 ✓. The same
calculation gives **0.156 / 0.330 / 0.465 / 0.569** (imported) and **0.035 / 0.100 / 0.178 / 0.255**
(local).

**Drivers I could not assess:** no in-repo data on any neighbour's testing volume, alert rate or
laboratory capacity (Uganda's series stops at 28 July); no bilateral movement volumes for any border
except the DRC-side point-of-control totals quoted above; no repository statement on whether any neighbour
currently has suspected cases under investigation; **no outcome for the Tanzanian traveller intercepted at
Makoro on 24 November**; **no outcome for the febrile traveller intercepted at FONER Mambasa on
16 December** travelling Kisangani → Butembo; **no December entry at all in the Burundi corridor record**,
so Burundi's hazard rests on evidence seven weeks old; and no regional prioritisation newer than
18 October, so the readiness inputs are nine weeks old at the cutoff.

## 6. Underreporting (`forecasts/all/underreporting/2026-12-22.csv`) — nowcast at 2026-12-18

Share of **true** cases (by onset) and deaths (by date of death) up to the anchor that is **never**
reported as confirmed. Reports still pending belong to §7.

1. **Observed-vs-plausible CFR.** Reported 6 800/13 566 = **50.125%**. Taking death ascertainment **0.712**
   and a true CFR of **40%**: true deaths = 6 800/0.712 = **9 550.6**; true cases = 9 550.6/0.40 =
   **23 876.4**; case reporting rate = 13 566/23 876.4 = **0.5681**. At a true CFR of 38%: 25 133.0 ⇒
   **0.5398**; at 42%: 22 739.4 ⇒ **0.5966**. Central **0.540–0.597, midpoint 0.568**.
2. **The post-mortem share of confirmations rose back 32.7% → 35.9% — the decisive negative, and the exact
   reversal of last round's decisive positive.** Community post-mortem confirmations rose from **20.2 to
   21.5 per day (+6.6%)** while **living-case confirmations fell from 41.5 to 38.3 (−7.7%)**. A system
   finding fewer of its cases alive is capturing less of the living, infectious pool.
3. **North Kivu's new-sample positivity rebounded** from 6.7% (12 Dec) to **7% / 19% / 11% / … / 18% /
   14%** across 13–19 December, in the province carrying 65.8% of national cases, on *larger* sample
   volumes (mean 324/day). Rising positivity on a rising base is the signature of under-ascertainment.
   Strong negative.
4. **Contact follow-up collapsed** — week-51 mean **75.57%** (74.4/74.4/74.4/73.5/77.8/78.9) against 81.9%,
   **on a shrinking denominator** (32 169 → 28 842 → 31 873 → 30 910 → 25 055 → 26 575 → 25 986). **North
   Kivu lowest at 70.2% and Beni at 43%, with 1 846 contacts lost to follow-up for more than 72 hours and
   69% of the province's contacts not seen concentrated there.** Both rate and denominator fell — this is
   lost surveillance, not improvement by shrinkage. The largest single negative of the round.
5. **A named strike of the response providers ran to the evening of 17 December**, explicitly disrupting
   contact follow-up in several health zones. Negative while it ran; its lift is a positive for §7 (§7).
6. **The community share of confirmed deaths rose 56.5% → 62.0%**, with Beni alone accounting for
   36.4–42.9% of the day's community deaths on 17–18 December. Negative.
7. **Haut-Uélé's measurement apparatus remains broken** — laboratory reporting **three of 13 health zones
   (23.1%) on every published day**, point-of-entry completeness **five of 17 (29%) on 14 December**, and
   on 19 December a **sample table that does not reconcile (62 samples against 55 positives)**. A **+25
   retrospective correction to its front-line-infection count landed on 16 December**, direct evidence of
   upward revision. Negative, standing.
8. **Bas-Uélé's analysis backlog** — 59 samples received on 17 December, **24 analysed, 32 still under
   analysis, three declared non-compliant**; **27 of 61 notification sites covered (44%) on 14 December**.
   Negative.
9. **North Kivu's point-of-entry declaration was poor** — only **16 of 23 strategic sites declared (69.6%)
   with report completeness 14 of 23 (60.9%) on 14 December**. Negative.
10. **North Kivu's provincial case fatality is 57.0–57.2%** against a national 50.1% and an Ituri 47.8%,
    with **Beni at 65.7%**, and the province now carries **65.8%** of national weekly cases. A province
    detecting a large share of its cases at death shows a high CFR; this is as much an ascertainment
    signal as a severity one, and its weight in the national total has risen. Negative for case
    ascertainment.
11. **Community-incident resolution collapsed** — **10 of 25 within 48 hours (40%) on 15 December** and
    **five of 31 (16%) on 19 December**. Negative.
12. **Refusals and escapes are dated and broad** — a **refusal of transfer to the treatment centre at
    Mongbwalu (19 Dec)**, a **body not secured at Kalunguta after a refusal (14 Dec)**, discharges without
    medical advice at Bambu (15 Dec) and Mambasa (16 Dec), and **seven ambulance calls unanswered at Beni
    because of a 'ville morte' shutdown day (16 Dec)**. Negative.
13. **Investigation of validated alerts is still incomplete** — 358/473 (75.7%), 434/556 (78.1%), 478/492
    (97.2%), 379/459 (82.6%), 436/542 (80.4%), 356/447 (79.6%); mean **≈82.3%**, essentially unchanged.
    Negative (held).
14. **The +314 Ituri death correction remains outside the series**, 50 bulletins old; **493 Ituri deaths
    remain unattributed to a health zone**; and the **Ituri/Tshopo harmonisation and reconciliation
    exercise is still explicitly under way with a validation meeting pending (17 December)**. Direct
    evidence that the death channel leaks and that a correction is coming.
15. **But alert effort rose 5.4%** — 4 921.3 → **5 185.7/day**, with **100% verification on every single
    day of the week**. Positive.
16. **Transfers of validated suspects improved to ≈56.1%** (1 089 of 1 940 across the four days with
    published transfers) against 53.7%. A suspect in a transit centre is tested and confirmed. Positive.
17. **Ituri's detection apparatus is the best of the outbreak** — **85–100% of presented bodies swabbed on
    every day**, burial completion 74.7–88%, **laboratory "received and tested … with none pending" on
    four of six days**, point-of-entry completeness **95.2–98.4%** on **144 000–178 000 travellers a day
    at 96% screened**, contact follow-up 87–93%, and the pillar's **78th point-of-entry positive case
    confirmed on 19 December**. Strong positive in the province holding 64% of cumulative cases.
18. **North Kivu's burial swabbing recovered sharply** — **78 bodies swabbed with no failure (16 Dec)**,
    75 with two failures (17 Dec), **no body left unswabbed (18 Dec)**, 65 with two failures (19 Dec),
    against two bodies with eight failures a week earlier. Strong positive for death ascertainment.
19. **But North Kivu's deferred death-alert backlog grew** — carried over **82 → 101 → 96 → 108**, with
    **99 deferred on 15 December and 101 on 19 December**. Negative for *timeliness* more than for
    *completeness* (it belongs mostly to §7), but it keeps the death rate from being restored.
20. **Geographic extent frozen for a fourth week** at **69 of 178 health zones (38.8%)** and **249 of
    3 104 health areas (8.0%)**, with Kibirizi still producing no second case after 27 days. Positive.
21. **National high-level attention increased** — a **Ministry of Health delegation (Secretary-General,
    INSP Director-General, INRB Director-General) arrived at Beni on 18–19 December**. A forward positive,
    not yet measurable; it is not taken into the median.
22. **Pharmaceutical interventions take no ascertainment credit.** Vaccination reached **10 455 persons in
    North Kivu by 17 December (of 14 500 doses received, 4 044 remaining, 998 high-risk contacts)** and
    **8 476 in Haut-Uélé (of 9 001 pre-registered)**, but throughput **fell 54% week-on-week**. This
    affects **transmission** (§3.5), not case or death **detection**, within the window.
23. **The only independent onset-based read is nine weeks old** — WHO (data as of 15 November) records that
    confirmed cases by week of symptom onset peaked in late July–mid-August, stayed above 400/week until
    mid-September and have declined gradually since, **to 370 in week 43 and 306 in week 44**, with weeks
    44–46 incomplete. Consistent with the reported series having been flatter than the true onset curve.

**Signals I could not assess:** no in-repo estimate of the paucisymptomatic fraction; no serosurvey; no
capture–recapture; no explicit onset-to-report delay distribution (bearing on §7); no denominator for
suspected cases never tested, since the suspected-case columns of the daily file are stale at 2026-08-04;
**no national daily sample total**, so any per-test comparison rests on provincial lines; and **no WHO
weekly situation report after the one with data as of 15 November**, so there is no independent assessment
of national ascertainment for any of the five most recent weeks.

⇒ **DRC cases `reporting_rate` 0.568** (50% 0.481–0.651; 90% 0.353–0.761) ⇒ `underreporting_rate`
**0.432** (0.349–0.519; 0.239–0.647) and `underreporting_factor` **1.76** (1.54–2.08; 1.31–2.83).
**Cut one notch from 0.578**, giving back exactly what was restored last round, on signals 2, 3, 4, 5 and
6 — the post-mortem share back to 35.9% with living confirmations down 7.7%, North Kivu's positivity
rebound on a larger base, the contact-follow-up collapse on a shrinking denominator, the named strike, and
the community death share back to 62.0%. Held up by signals 15, 16, 17 and 20 (alerts up 5.4% at 100%
verification, transfers at 56.1%, Ituri's best-of-outbreak apparatus, extent frozen for a fourth week).
The CFR triangulation independently centres on **0.568** and the median is set exactly there, because this
round the leading indicators and the CFR triangulation point the same way. The ladder is a **logit-normal**
with logit(0.568) = ln(1.314815) = **0.273738** and **σ = 0.52** (unchanged — the *level* of ascertainment
is no better identified than last round); the 90% legs are widened by hand from the logit-normal's
0.359/0.756 to **0.353/0.761** to carry the unmeasurable signals (5, 11, 12).

**DRC deaths `reporting_rate` 0.712** (0.641–0.774; 0.523–0.851) ⇒ **0.288** (0.226–0.359; 0.149–0.477)
and factor **1.40** (1.29–1.56; 1.18–1.91). Ladder: logit(0.712) = ln(2.472222) = **0.905168**,
**σ = 0.48** (last round 0.49 — narrowed one notch because the metric's measured weekly log-sd fell
0.1621 → 0.1231, but no further because a harmonisation validation is still pending), 90% legs widened by
hand from 0.529/0.845 to **0.523/0.851**. Cut only a token notch from 0.718 — far less than cases —
because the death-side evidence is almost exactly balanced: **for**, North Kivu's swabbing recovery to
no-failure days and Ituri's 85–100% swabbing; **against**, North Kivu's deferred-alert backlog growing from
82 to 108, the community share of confirmed deaths up 5.5 points, Haut-Uélé's non-reconciling table and
retrospective +25 correction, and the **+314**, the **493 unattributed deaths** and the **pending
harmonisation**.

Factor legs mirror correctly: 1/0.568 = **1.76** (median), 1/0.651 = **1.54** is the *lo50*,
1/0.481 = **2.08** the *hi50*, 1/0.761 = **1.31** the *lo90*, 1/0.353 = **2.83** the *hi90*; and for
deaths 1/0.712 = 1.40, 1/0.774 = 1.29, 1/0.641 = 1.56, 1/0.851 = 1.18, 1/0.523 = 1.91.

**Arithmetic closure.** Implied true CFR = (6 800/0.712)/(13 566/0.568) = 9 550.56/23 883.80 =
**39.988%** against the reported 50.125%; and 0.39988 × (0.712/0.568) = 0.39988 × 1.253521 =
**0.501253** ≈ the observed 0.50125 ✓ — the reported CFR is the true CFR times the death:case
ascertainment ratio. Last round the pair was 0.718/0.578 = 1.242215 with an implied true CFR of 40.208%;
this round the ascertainment ratio **widens to 1.253521** (because case ascertainment was cut more than
death ascertainment) while the reported CFR rose 0.178 points, so the implied true CFR falls slightly to
**39.99%** — within **0.22 points** of last round and inside the **39.5–40.3%** band that has now held for
**eight consecutive rounds**.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast); had it applied, 3 525 persons
tested for 20 confirmed cases with 821 of 831 contacts completing follow-up would imply a reporting rate
near 0.90. **Kenya, Nigeria, Switzerland, the UK and Germany likewise emit no row** — none is a
land-border neighbour and none is the forecast country.

## 7. Late reporting for the 2026-12-20 cohort (`forecasts/all/future_underreporting/2026-12-22.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **14–20 December 2026**, restricted to those that will *eventually* be reported as
confirmed. All three quantities are fractions **of that eventually-reported cohort**, which is what makes
the coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid. Basis unchanged
from previous rounds.

**Right-truncation as seen on 2026-12-22.** The DRC series covers data dates through **18 December**; the
**19 December** figures are available only as increments (71 / 43) from the metadata's INSP fallback and
the spread summary's N°219 entry, which agree exactly. **20 December is entirely unobserved.** So the
cohort has **six of seven days observed** — **the same structure as the last three rounds** — and the
week-0 band *scale* is carried over unchanged rather than re-inflated.

**Delay evidence available (and what is missing).**
* *The composition effect reverses sign again, and it is the largest move:* **post-mortem confirmations
  rose from 32.7% to 35.9% of all confirmations** (121 of 370 → 129 of 359) while living-case
  confirmations fell 7.7%. For the post-mortem share the onset-to-confirmation delay is essentially the
  onset-to-death interval, which is longer than onset-to-care-seeking for the living, so a *larger*
  post-mortem share **lengthens** the case curve. **Slower.**
* *Contact follow-up collapsed:* week-51 mean **75.6%** against 81.9%, on a denominator falling to 25 986,
  with **Beni at 43% and 1 846 contacts lost for more than 72 hours**. A contact not seen is confirmed
  later, if at all. **Slower, and the largest single drag.**
* *A named strike ran to the evening of 17 December:* it suppressed mid-week detection, and the
  suppression-then-catch-up pattern is itself a batch channel. Part of the batch is already paid out (the
  73 and 71 prints of 18–19 December); the rest arrives inside `+1`. **Slower in week 0, faster in `+1`.**
* *Haut-Uélé's collection/analysis failure persists:* **three of 13 laboratories reporting on every
  published day**, and a **sample table that does not reconcile on 19 December**. Batchy arrivals in
  following weeks rather than permanent loss. **Slower and batchier (held).**
* *A new small backlog at Bas-Uélé:* 24 of 59 samples analysed, 32 pending (17 December). **Slower (new,
  small).**
* *But analytical throughput is up and turnaround is fast:* **Ituri "received and tested … with none
  pending" on 14, 16, 17 and 19 December**; North Kivu's pending tails are small (31 of 260, 8 of 384, 3 of
  277, 27 of 462, 19 of 311); alert volume rose 5.4% at **100% verification every day**; transfers of
  validated suspects improved to **≈56.1%**. **Faster.**
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository; and no national daily sample total is published. The delay
  curves below are structural constructions anchored on the bullets above and on general epidemiology of
  Ebola surveillance, and are flagged as the largest single judgement in this deliverable.

**Case delay curve adopted — slowed back to a median of 4.95 days** (last round 4.70, the round before
4.95): three slower channels (the post-mortem share back up, the contact-follow-up collapse, the strike)
against two faster ones (Ituri's same-day turnaround, transfers at 56.1%). The contact-tracing move is the
larger and better measured.
F(0)=0.026, F(1)=0.079, F(2)=0.162, F(3)=0.276, F(4)=0.396, F(5)=0.505, F(6)=0.611, F(13)=0.930,
F(20)=0.975, F(27)=0.990, F(34)=0.9955. Median check: 0.5 is crossed at 4 + (0.5 − 0.396)/(0.505 − 0.396)
= 4 + 0.104/0.109 = **4.95 days** ✓. Averaging over the seven onset days (onset on day *j* has 6 − *j*
days available at the week's end):
share confirmed by **2026-12-20** = (0.611+0.505+0.396+0.276+0.162+0.079+0.026)/7 = 2.055/7 = **0.294**
⇒ `unreported_this_week` = **0.706**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.319/7 = 0.0455714/day) gives 0.6566, 0.7021, 0.7477, 0.7933, 0.8389, 0.8844, 0.9300, mean
5.553/7 = **0.793**. By `+2` (14–20 days, step 0.0064286) the mean is F(17) = **0.956**; by `+3` (21–27,
step 0.0021429) it is F(24) = **0.984**; by `+4` (28–34, step 0.00078571) it is F(31) = **0.993**.
⇒ `still_unreported_fraction` **0.207 / 0.044 / 0.016 / 0.007** and `late_report_fraction`
**0.499 / 0.163 / 0.028 / 0.009**.
Identity on the median scenario: 0.499 + 0.163 + 0.028 + 0.009 + 0.007 = **0.706** ✓

**Death delay curve adopted — worsened, on a composition shift towards the slower channel.** Deaths are
dated by date of death and the cohort's six observed days split **38.0% facility / 62.0% community** (the
208 confirmed deaths of 14–19 December: 79 in treatment centres, 129 community post-mortem), against
43.5%/56.5% last round — a **5.5-point shift towards the slower channel**. A facility death is a death in
an already-confirmed patient and enters the same day's bulletin (facility F(0) ≈ 0.86, F(1) ≈ 0.95,
F(2) ≈ 0.975, F(3) ≈ 0.99, F(4) ≈ 0.995, F(5) ≈ 0.998, F(6) ≈ 1.00); a community death requires a
post-mortem swab and a result (community F(0) ≈ 0.25, F(1) ≈ 0.58, F(2) ≈ 0.80, F(3) ≈ 0.876,
F(4) ≈ 0.916, F(5) ≈ 0.941, F(6) ≈ 0.954 — the same two component curves as previous rounds, re-blended
at the new weights). Blending at 0.380/0.620: F(0)=0.4818, F(1)=0.7206, F(2)=0.8665, F(3)=0.91932,
F(4)=0.94602, F(5)=0.96266, F(6)=0.97148 ⇒ same-week share = 5.86638/7 = **0.838**, trimmed to **0.810**
for **North Kivu's deferred death-alert backlog growing from 82 to 108 carried-over alerts with 99–101
deferred daily**, **Haut-Uélé's non-reconciling sample table**, the **withheld +314**, the **493
unattributed Ituri deaths** and the **pending harmonisation validation** — partly offset by **North Kivu's
swabbing recovery (78 swabbed with no failure on 16 December; no body left unswabbed on 18 December)** and
**Ituri's 85–100% swabbing**
⇒ `unreported_this_week` = **0.190** (last round 0.184 — a deterioration, driven by the facility share
falling 5.5 points, partly offset by the swabbing recovery).
The residual decays with the same batchy shape as previous rounds, slowed slightly for the growing backlog
(residual ratios **0.315 / 0.165 / 0.092 / 0.048** of the week-0 residual against 0.310/0.160/0.088/0.046),
giving `still_unreported_fraction` **0.060 / 0.031 / 0.017 / 0.009** and `late_report_fraction`
**0.130 / 0.029 / 0.014 / 0.008**; cumulative reported shares **0.810, 0.940, 0.969, 0.983, 0.991**.
Identity: 0.130 + 0.029 + 0.014 + 0.008 + 0.009 = **0.190** ✓

**Why deaths are much less truncated than cases, and why both worsened this round:** the death cohort is
indexed by an event that is itself the detection trigger for most of it and that occurs inside a treatment
centre for the rest, whereas the case cohort is indexed by an event (onset) that precedes every step of the
detection cascade. Cases worsened **0.689 → 0.706** because the post-mortem share rose and contact
follow-up collapsed under the strike; deaths worsened **0.184 → 0.190** because the facility share fell
5.5 points and North Kivu's deferred-alert backlog grew, despite its swabbing recovery.

**Intervals.** Quantiles are built from 19 scenarios indexed by delay-curve speed (median **3.6 days** at
the fast end, **7.5 days** at the slow end) with a second, orthogonal driver for tail shape — fast
laboratory catch-up (evidenced by 100% verification on all six days, Ituri's same-day turnaround with none
pending, the strike's lift on 17 December and transfers at 56.1%) against a dragged batch backlog
(evidenced by Haut-Uélé's three of 13 laboratories and non-reconciling table, Bas-Uélé's 24-of-59 analysis
rate, the ≈82.3% investigation floor, North Kivu's 99–101 deferred death alerts a day, and the pending
Ituri/Tshopo harmonisation validation). The resulting deviation ladder has the same **shape** as last
round's scenario-derived ladder — the scenario structure, the two drivers and the observational truncation
(one unobserved cohort day) are all unchanged — **re-centred on the new medians by a multiplicative
transfer** `new_q = median_new × (old_q / median_old)`, with an **additional ×0.98/×1.01 at the 80% level
and ×0.98/×1.02 at the 90%** on the case `unreported_this_week` row (to carry the strike's two-sided
catch-up uncertainty) and an **additional ×0.99/×1.02 at 80% and ×0.97/×1.04 at 90%** on the death
`unreported_this_week` row (to carry the growing deferred-alert backlog). This
shape-transfer-with-rescaling is stated explicitly as the construction, and every required monotonicity
property is verified directly below rather than assumed. Because the map from scenario to *incremental*
`late_report_fraction` is non-monotone (a slower curve both delays and flattens the arrivals), the
identities hold exactly on each scenario but only approximately at the quantile level, as the
specification allows. Note that `late_report_+1` is **narrowly banded** (cases 0.413–0.606) because it is
hump-shaped in the scenario driver: a fast curve leaves less to arrive in `+1` because more already
arrived in week 0, and a slow curve leaves less because it has not yet arrived.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
0.420 ≥ 0.180 ≥ 0.076 ≥ 0.038; cases hi50 0.249 ≥ 0.068 ≥ 0.027 ≥ 0.011; cases median
0.207 ≥ 0.044 ≥ 0.016 ≥ 0.007; cases lo50 0.173 ≥ 0.034 ≥ 0.012 ≥ 0.004; cases lo90
0.102 ≥ 0.020 ≥ 0.007 ≥ 0.003; deaths hi90 0.192 ≥ 0.124 ≥ 0.077 ≥ 0.050; deaths hi50
0.081 ≥ 0.047 ≥ 0.028 ≥ 0.016; deaths median 0.060 ≥ 0.031 ≥ 0.017 ≥ 0.009; deaths lo50
0.049 ≥ 0.025 ≥ 0.014 ≥ 0.007; deaths lo90 0.024 ≥ 0.012 ≥ 0.006 ≥ 0.002) and never exceeds
`unreported_this_week` at the same level (the tightest case comparison is cases hi90 0.420 ≤ 0.834 and the
tightest overall is cases lo90 0.102 ≤ 0.578; for deaths hi90 0.192 ≤ 0.415). All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

**1. Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
as the Numbers file: at `+2`–`+4` each of the 19 leg quantiles **is** a weekly rate, and at `+1` each is
converted to a weekly rate by the single proportional factor f₁ (0.760148 for cases, 0.759076 for deaths)
before the mass below each level threshold is interpolated, so **every path is classified**, not the
median (§4 shows the full `+1…+4` arithmetic for both metrics). **Changed from last round:** W(0) moves
429 → **418** (cases) and 243 → **238** (deaths) — and note that last round's W(0) for week 50 was itself
a nowcast of 429 that realised at 438, so this round's W(0) again rests on six observed days plus a Sunday
nowcast, now calibrated on five Sundays rather than four. **The death band mapping is rebuilt
decline-centred** (peak_decline below 0.9288, continued_trend 0.9288–1.000, plateau 1.000–1.0767), because
the death metric's 3- and 4-week fits have turned clearly negative and its 5-week fit is flat; last round's
growth-centred mapping produced a near-miss (§3.4) and no longer describes the data. The case ρ-bands stay
decline-centred. Both metrics' half-widths come from one explicit rule applied to each metric's own
measured weekly log-sd (cases 0.0466, deaths 0.1231), and both bands narrowed because both measured
volatilities fell. The median case path's weekly ratios (0.98565, 0.98301, 0.98272, 0.98492; Rt ≈ 0.97)
sit **inside** `continued_trend` but close to its lower edge, which is why `peak_decline` is modal at
0.41–0.44 everywhere; the median death path's sustained ρ (0.966, 0.977, 0.978, 0.979) also sits inside
`continued_trend`, which is why `continued_trend` becomes modal for deaths from `+3`.

**2. Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
them only through *changes* in reporting over the window. **I assume ascertainment is stable from
20 December to 17 January**, at the §6 pair (cases **0.568**, deaths **0.712**). The assumption is
*weaker* than last round's and is stated as such: the strike was lifted on 17 December and contact
follow-up had already begun recovering (73.5% → 77.8% → 78.9%), and a Ministry of Health delegation
arrived at Beni on 18–19 December, so the most likely direction of drift is **upward** — which would make
the reported counts slightly higher than the median at a given true incidence. Against that, Beni still
has 1 846 contacts lost for more than 72 hours and Haut-Uélé still reports three of 13 laboratories. The
residual risk is two-sided and is carried in the bands, not in the median. Crucially, §6's **cut** to case
ascertainment and §3.5's **refusal to extrapolate the steep four-week fit** are the *same* observation
seen twice: a falling reported case count whose fall sits entirely in the *living* channel, with
post-mortem confirmations rising, means both that reported incidence fell and that detection of the living
worsened — so the true curve is falling **more slowly** than the reported one. That is why this round,
unlike last, the median is set *shallower* than the four-week fit rather than steeper.

The reported death-to-case relationship is kept consistent with the different ascertainment of the two
metrics. The implied true CFR is **39.988%** and the reported CFR is exactly
0.39988 × (0.712/0.568) = **50.13%**, matching the anchor. The forecast cumulative CFR at `+4` is
**50.79%**, which would require the ascertainment ratio to drift from 1.253521 to
0.50788/0.39988 = **1.2701**, i.e. **+1.3%** over four weeks (last round the equivalent drift was +1.5%).
I explicitly do **not** attribute that to an ascertainment change: it is the arithmetic of a forward
*lagged* death:case ratio of 0.550 sitting above the cumulative stock ratio of 0.501, which in turn is
driven by two measured facts — North Kivu's rise to **65.8%** of weekly cases at a provincial case
fatality of **57.2%** against Ituri's 47.8%, and North Kivu's deferred death-alert backlog, which must
eventually print. Death bands stay wider than case bands (σ 0.142 vs 0.094 at `+1`, 0.278 vs 0.210 at
`+4`, close to the measured 2.64× volatility ratio after damping) and **skewed upward** (hi80 ×1.07,
hi90 ×1.22 against ×1.04/×1.12 for cases), justified by three dated quantities: the withheld **+314**, the
**493 unattributed Ituri deaths**, and the **pending Ituri/Tshopo harmonisation validation**.

**3. Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
never arrive, §7 the delay among those that do. The implied share of the **cohort's true** cases reported
by `+k` is `reporting_rate × (1 − still_unreported_+k)`:

* cases 0.568 × (0.793, 0.956, 0.984, 0.993) = **0.450 / 0.543 / 0.559 / 0.564**, converging on the §6
  asymptote **0.568**;
* deaths 0.712 × (0.940, 0.969, 0.983, 0.991) = **0.669 / 0.690 / 0.700 / 0.706**, converging on
  **0.712**.

At the cohort week's end the cohort stands at 0.568 × 0.294 = **0.167** of true cases and
0.712 × 0.810 = **0.577** of true deaths already reported. All are plausible and nothing exceeds its
asymptote: the case figure at `+1` (0.450) is below the stock-wide rate of 0.568 because a one-week-old
cohort is still filling in, and the gap closes to 0.004 by `+4`. Both figures fell from last round
(0.468 → 0.450 at `+1` for cases; 0.677 → 0.669 for deaths), which is the joint consequence of cutting
both reporting rates *and* slowing both delay curves — the two deliverables moved in the same direction
because they are driven by the same evidence (the post-mortem share, the contact-follow-up collapse and
the strike).

**4. Late reporting ↔ numbers.** Late reports arriving inside the horizon intervals are part of the
reported counts in §3.1. §7's `late_report_fraction` of **0.499** says that roughly half of the
14–20 December cohort's eventual confirmations print inside the `+1` leg as ordinary backfill, which is
already the dominant part of that leg's 542. **As last round, no separate one-off backlog term is added at
`+1` for the standing capacity constraints.** Instead the same evidence that keeps the §7 case curve slow
— **Haut-Uélé's three of 13 laboratories and non-reconciling sample table**, **Bas-Uélé's 24-of-59
analysis rate**, and the **≈82.3% investigation floor** — is carried in §3.5 as the **Haut-Uélé/Tshopo/rest
re-basing (6 → 8, +2/week)**, applied in *every* week rather than only at `+1`, because the cause is a
standing capacity constraint rather than a one-off stock. The re-basing is **deliberately smaller than
last round's +4/week and the round before's +11/week**, because both overshot (§3.4). The two deliverables
therefore carry one assumption, not two.

The **strike** is treated differently and explicitly, because it *is* a one-off stock. It suppressed
15–17 December and was lifted on the evening of 17 December; the two days after the lift printed 73 and 71
against a Tue–Thu mean of 49.0, and **the 19 December print of 71 is already inside the `+1` leg at face
value**. The remaining catch-up is therefore carried as an **upward `+1` tail** (hi80 ×1.04, hi90 ×1.12
beyond the lognormal) rather than in the median, and §7's week-0 band is widened ×0.98/×1.02 at the 90%
level for the same reason. The recent fall (438 → 418) is read in light of §7 in both directions: because
the §7 case curve was **slowed**, *more* of week 51's fall than last round's is week-51 onsets that have
not yet printed — which is one reason the median `+1` weekly rate (412) is set only 1.4% below W(0) = 418
rather than on the −4.67% one-week path. But §3.2 also bounds how much of the fall can be truncation: a
truncation-driven dip would show *falling* positivity on a *shrinking* sample base, and instead **sample
volumes rose and North Kivu's new-sample positivity rebounded from 6.7% to 14–19%**, so the reported fall
is if anything an *under*statement of residual transmission in that province — which is exactly why North
Kivu is extrapolated at +1%/week.

**5. Spillover ↔ the rest.** The spillover file uses the **same anchor (2026-12-18)**, the same horizon
dates and the same hotspot read. The §3.5 component model feeds each neighbour directly:

* the **North Kivu +1%/week** component (up from −1% last round, on the positivity rebound from 6.7% to
  14–19%, the flat-to-positive three- and four-week fits, and Mutwanga's +45 cases/+26 deaths in a week)
  is the main reason **Uganda rises 0.325 → 0.350** — Mutwanga sits on the Kasindi axis and Beni's contact
  follow-up has collapsed to 43% — and the whole reason **Rwanda rises 0.070 → 0.074** despite Kibirizi
  still producing no second case after 27 days;
* the **Ituri −8%/week** component pulls the Uganda-facing hazard the other way, and the Ituri border
  zones mostly agree (**Mahagi quiet since 1 December, Aru and Kambala since 27 November, Tchomia since
  29 October**) with point-of-entry completeness at 95–98% on up to 177 645 travellers a day. The net
  Uganda increase of +7.7% is therefore smaller than the North Kivu signal alone would imply — the two
  provinces pull in opposite directions on the same border;
* **Ariwara's reactivation on 19 December** is the one piece of evidence that raises **two** neighbours at
  once, because the repository itself describes the Aru–Ariwara–Mahagi corridor as running towards both
  Uganda's West Nile region and South Sudan's Eastern Equatoria State. It is small in case terms (one
  case, one death, cumulative 12/3) but it converts a 25-day silence into an active zone on the single
  most-named cross-border route;
* the **Haut-Uélé re-based-to-8** component is again the clearest case of §3.5 and §5 sharing one
  judgement: the block's printed 6 is treated in §3.5 as *suppressed* because **three of 13 laboratories
  report**, the **19 December sample table does not reconcile (62 samples against 55 positives)**, and a
  **+25 retrospective correction landed on 16 December**; §5 draws the matching conclusion — the DRC-side
  signal on the South Sudan border is under-measured, so **South Sudan is raised (0.212 → 0.220)** even
  though its facing province's *reported* count fell again. Watsa (12-18), Wamba and Pawa (12-14) and
  Isiro (12-12) are all active;
* the **"rest ≈ 1–2"** component, with Nord-Ubangi 39 days case-free and `silent` and Bas-Uélé `ended` for
  ten weeks, argues for a cut to **CAR**, and the cut is taken (0.185 → **0.178**), held to 3.8% because
  Bas-Uélé still carries an analysis backlog (24 of 59 analysed) and only 44% site coverage — the same §6
  signal 8. **Sud-Ubangi's 88 case-free days** give **RoC 0.057 → 0.055**; the absence of any December
  movement event in the Burundi corridor record and the absence of any new interception after 24 November
  leave **Burundi 0.048** and **Tanzania 0.018** held; **Tshopo's small re-based level** (quiet since
  9 December) is interior and bears on no neighbour.

The §4 regime mass feeds the spillover level quantitatively as well as qualitatively. For **cases**,
`continued_trend` + `peak_decline` carries **0.57 / 0.59 / 0.60 / 0.61** across `+1`–`+4` — roughly
three-fifths of the mass on "flat or declining", essentially unchanged from last round's 0.56–0.64. That
mass is why **no neighbour is raised by more than 8%** even though the hottest zone in the country is
growing at +21% a week: the national trajectory is still declining, so the *country-level* exportation
pressure is not rising even where the *border-adjacent* pressure is. Conversely, the **death** metric's
regime mass is *not* used to move any hazard, because an importation event is triggered by an infectious
traveller, not by a death.

## 9. Self-check

* **Files written** (first run for this date; none overwrites a previous round):
  `forecasts/all/numbers/2026-12-22.csv` (**16** rows), `forecasts/all/turning_points/2026-12-22.csv`
  (**40**), `forecasts/all/spread/2026-12-22.csv` (**80**), `forecasts/all/underreporting/2026-12-22.csv`
  (**6**), `forecasts/all/future_underreporting/2026-12-22.csv` (**18**). Headers match the specification
  and the previous round's files exactly in all five.
* **Shared frame identical everywhere:** `forecast_date` 2026-12-22; `anchor_date` 2026-12-18;
  `days_from_anchor` 9 / 16 / 23 / 30; `horizon_date` 2026-12-27 / 2027-01-03 / 2027-01-10 / 2027-01-17;
  `current_week_ending` 2026-12-20 with `horizon_week_ending` = the same four dates; `country` = `DRC`;
  `source_countries` = `DRC`.
* **Numbers:** interval ladders ascending at every one of the 16 rows; cumulative ≥ anchor (minimum
  14 000 > 13 566 for cases; 7 028 > 6 800 for deaths) and non-decreasing across horizons at every
  quantile (e.g. cases lo90 14 000 ≤ 14 291 ≤ 14 559 ≤ 14 809; cases hi90 14 259 ≤ 14 838 ≤ 15 448 ≤
  16 089; deaths lo90 7 028 ≤ 7 176 ≤ 7 311 ≤ 7 436; deaths hi90 7 252 ≤ 7 646 ≤ 8 067 ≤ 8 512);
  `+1` cumulative = anchor + `+1` new at **every** quantile by construction (13 566 + 434 = 14 000 …
  13 566 + 693 = 14 259 for cases; 6 800 + 228 = 7 028 … 6 800 + 452 = 7 252 for deaths); all values are
  non-negative integers.
* **Turning points:** 40 rows. `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` at all eight metric × horizon cells
  — cases: 0.13 + 0.87, 0.16 + 0.84, 0.18 + 0.82, 0.20 + 0.80, with 0.12 + 0.44 + 0.31 = 0.87,
  0.13 + 0.43 + 0.28 = 0.84, 0.16 + 0.42 + 0.24 = 0.82, 0.17 + 0.41 + 0.22 = 0.80; deaths:
  0.18 + 0.82, 0.28 + 0.72, 0.34 + 0.66, 0.38 + 0.62, with 0.19 + 0.42 + 0.21 = 0.82,
  0.23 + 0.30 + 0.19 = 0.72, 0.25 + 0.26 + 0.15 = 0.66, 0.26 + 0.22 + 0.14 = 0.62. Regimes are defined on
  **new** cases and **new** deaths, never on the cumulative series; each metric uses its own series, its
  own W(0) and its own measured weekly volatility; probabilities are read from the Numbers distribution by
  interpolation over all 19 quantiles and are non-monotone where the arithmetic makes them so (cases
  `peak_decline` 0.44 → 0.41; deaths `peak_decline` 0.42 → 0.22 while `continued_trend` 0.18 → 0.38).
* **Spillover:** 80 rows (9 neighbours + `ANY_NEIGHBOUR`, each 2 events × 4 horizons). Non-decreasing
  across `+1`–`+4` for all 20 series; `local_transmission ≤ imported_case` everywhere (tightest: Uganda
  `+4` 0.116 ≤ 0.350; South Sudan `+4` 0.096 ≤ 0.220); `ANY_NEIGHBOUR` within
  `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` at all eight cells — imported `+1` 0.079 ≤ 0.156 ≤ 0.204,
  `+2` 0.180 ≤ 0.330 ≤ 0.471, `+3` 0.270 ≤ 0.465 ≤ 0.722, `+4` 0.350 ≤ 0.569 ≤ 0.956; local
  `+1` 0.015 ≤ 0.035 ≤ 0.044, `+2` 0.044 ≤ 0.100 ≤ 0.131, `+3` 0.080 ≤ 0.178 ≤ 0.242,
  `+4` 0.116 ≤ 0.255 ≤ 0.362. Probabilities to 3 decimal places.
* **Underreporting:** 6 rows, no horizon columns. `underreporting_rate` = 1 − `reporting_rate` and
  `underreporting_factor` = 1/`reporting_rate` with bounds swapped, verified at the median and at
  lo90/hi90 for both metrics (cases: 1 − 0.761 = 0.239 and 1/0.761 = 1.31 at lo90; 1 − 0.353 = 0.647 and
  1/0.353 = 2.83 at hi90; deaths: 1 − 0.851 = 0.149 and 1/0.851 = 1.18; 1 − 0.523 = 0.477 and
  1/0.523 = 1.91). All three ladders ascend; `reporting_rate` ∈ (0, 1]; rates to 3 dp, factor to 2 dp.
* **Late reporting:** 18 rows (9 per metric). Medians satisfy both identities (cases
  0.499 + 0.163 + 0.028 + 0.009 + 0.007 = 0.706; deaths 0.130 + 0.029 + 0.014 + 0.008 + 0.009 = 0.190);
  `still_unreported_fraction` is non-increasing in *k* at every quantile level and never exceeds
  `unreported_this_week` at the same level (verified level by level in §7); all fractions lie in [0, 1]
  and are given to 3 dp; `horizon` = 0 for `unreported_this_week` and `+1`–`+4` for the other two.
* **Step-4 relationships:** all five hold as documented in §8 items 1–5 above, with the one declared
  approximation being the proportional 9-day-to-weekly conversion at `+1` in the turning-point step
  (f₁ = 0.760148 cases, 0.759076 deaths), which assumes the observed Saturday plus the unobserved Sunday
  take the same share of the leg on every path.
* **Traceability:** every current-outbreak figure in this file traces to a repository file named in §1,
  with the single declared exception that the **19 December daily increments (71 cases / 43 deaths) come
  from the metadata's `insp_fallback` block and the spread summary's N°219 entry rather than from the
  processed series**, which leaves that row's confirmed columns blank; the two sources agree with each
  other and with the anchor arithmetic (13 566 + 71 = 13 637; 6 800 + 43 = 6 843). Every CSV value traces
  to the arithmetic shown in §3.5–§3.7 (Numbers), §4 (turning points), §5 (spillover), §6
  (underreporting) or §7 (late reporting).
* **Safety boundary:** only population-level surveillance quantities, published epidemiological summaries
  and forecasting method are used; no laboratory, diagnostic, sample-handling, sequencing, clinical,
  dosing, product-selection, trial-design or protocol detail appears anywhere in this forecast set, and no
  product or study is named.
