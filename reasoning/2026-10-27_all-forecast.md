# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-10-27

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
`forecasts/all/*/2026-10-20.csv` and `reasoning/2026-10-20_all-forecast.md` are the previous round and
are **scored** (§3.4), not copied.

**Headline this round — the case curve is flat for a fourth week while deaths have stepped up sharply, and
the epidemic's centre of gravity has moved from Ituri to North Kivu.** Weeks 40–43 close at **487 / 463 /
486 / ~484 confirmed cases**: four weeks inside a 5% band. But confirmed deaths jump **224 / 233 / 221 /
~281** — a **+27%** week. The first AfroWHO consolidation since 4 October (external situation report 23,
data of **19 October**) independently validates the series (its cumulative 9 637 / 4 646 matches the daily
file exactly at 19 October) and reads the same way: **1 466 confirmed cases in 29 September – 19 October
against 1 328 in the preceding 21 days (+10.4%)** and **692 deaths against 644 (+7.5%)**, "indicating
renewed intensification of transmission", with incidence rising in **31 health zones and falling in 21**.
The composition is the story: **North Kivu +22.6%** over the 21-day comparison (Mabalako +113.6%,
Oicha +64.7%, Beni +22.8%) against **Ituri +3.7%**, and on matched Monday–Saturday windows North Kivu's
laboratory positives rose **125 → 177 (+41.6%) with positivity rising 11.73% → 12.90%**, while Ituri's
fell **224 → 219 (−2.2%) with positivity falling 17.82% → 14.69% (−17.6%)**. The adopted median case path
is therefore a shallow **rise of about +2.4%/week** (Rt ≈ 1.05) — a deliberate reversal of last round's
−1.6%/week — built component-wise from a declining Ituri and a decelerating-but-still-growing North Kivu.
The death path is set on a **death:case ratio of 0.550 falling to 0.526**, well above the 0.455–0.503 band
of weeks 38–42, because the week-43 step up is visible in **both** channels (community deaths 135 → ~168,
facility deaths 86 → ~112) and is corroborated by WHO (deaths +23.8% in Ituri, +26.3% in North Kivu).
On spillover the decisive change is **Aru health zone**, on the Uganda West Nile and South Sudan frontier,
going from **12 cumulative cases on 18 October to 23 on 24 October** — Uganda's +4 importation probability
rises **0.300 → 0.345** and South Sudan's **0.195 → 0.215**.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-10-24**. New rows since last round: 10-19 **9 637 / 4 646**, 10-20 **9 704 / 4 687**, 10-21 **9 765 / 4 727**, 10-22 **9 816 / 4 757**, 10-23 **9 876 / 4 803**, 10-24 **9 964 / 4 841** (recoveries 2 670, suspects in isolation 1 008). Six consecutive complete days, both cumulative series strictly monotone. Suspected-case columns stale since 2026-08-04, not used. This verifies the runtime contract's quoted last row exactly |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** ⇒ **125 case-free days** at the anchor (9 d of June + 31 Jul + 31 Aug + 30 Sep + 24 Oct) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots (2026-07-21, 2026-07-28): 20 confirmed, 2 deaths, **15 imported + 5 local**, 831/831 contacts completed, 0 active, **3 525 persons tested**. The only data-anchored local:imported ratio in the spillover file |
| `data/spread-summaries/screened_reports.json` (l. 1537-1582) | Report inventory: INSP dailies for data dates **10-19 and 10-20 (screened 10-22), 10-21 and 10-22 (10-25), 10-23 (10-26), 10-24 (screened 10-27)**; and — new this round — **AfroWHO with data of 2026-10-19, screened 2026-10-22**, the first WHO consolidation since data date 4 October. The gap flagged as a caveat last round is closed |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 1068): daily national narrative for every reporting day 10-19…10-24 with **sitrep N°158–163**, per-province case splits, community/facility death splits and daily sample counts; status **active**, last confirmed case **2026-10-24**; **66 of 178 health zones (37.1%)** and 246 of 3 104 health areas across **eight** provinces (Ituri 28/36, Nord-Kivu 17/34, Haut-Uélé 7/13, Tshopo 7/23, **Bas-Uélé 4/11 revised upward from 3/11 on 24 October**, Sud-Kivu 1/34, Sud-Ubangi 1/16, Nord-Ubangi 1/11); Ituri **72.0%** of cumulative cases and 50.0% of the day's confirmations on 24 October, Nord-Kivu 44.3% of new cases with a CFR of **56.1%**. **AfroWHO external situation report 23 (data 19 October)**: 9 637 / 4 646 cumulative; **1 466 cases in 29 Sep – 19 Oct vs 1 328 in 8–28 Sep (+10.4%)**, **692 deaths vs 644 (+7.5%)**; **50 of 66 zones (75.8%) notified in the last 21 days**, incidence up in 31 and down in 21; Ituri 757 → 785 (+3.7%, 53.5% of national) with deaths 302 → 374 (+23.8%) and the largest absolute rises at **Mandima (87 → 216, +148.3%)** and **Mambasa (12 → 45, +275.0%)**; North Kivu 460 → 564 (+22.6%, 38.5% of national) with deaths 213 → 269 (+26.3%) and **Mabalako 22 → 47 (+113.6%), Oicha 17 → 28 (+64.7%), Beni 158 → 194 (+22.8%)**; Goma the only North Kivu zone silent 21 days; Sud-Kivu and Sud-Ubangi no transmission. Province records: **Ituri (l. 2131) last case 10-24, 7 040 cases / 3 271 deaths at 20 October (CFR 46.5%)**, **North Kivu (l. 6420) 10-24**, **Haut-Uélé (l. 18134) 10-24**, **Tshopo (l. 18735) 10-23**, **Bas-Uélé (l. 21617) still 10-09**, **Sud-Ubangi (l. 22431) `silent` since 09-22**, **Nord-Ubangi (l. 22681) `active`, now 3 confirmed cases / 1 death, last case 10-19, 1 of 11 zones**, South Kivu `ended` (05-29). **Uganda (l. 4799) `ended`, last case 2026-06-21**; **Kenya (l. 22580) `active`, single imported case 2026-10-03**; France `ended`; Germany medevac. **No record exists for any other neighbour.** Border health zones: **Aru (Ituri; Uganda West Nile and South Sudan) last case 10-24, cumulative 12 (18 Oct) → 13 → 15 → 17 → 20 → 23 (24 Oct), 6 deaths**; **Tchomia (Lake Albert) 10-23, reactivated**; **Mutwanga (Kasindi–Bwera) 10-24**; Logo 10-05, Adja 10-06, Mahagi `ended`, Ariwara `silent`; **Dungu (South-Sudan-facing, Haut-Uélé) still `silent` at 2026-09-18**; Wapinda (Nord-Ubangi) 10-19 |
| `data/npi-summaries/npi_summary.json` | **Provincial laboratory record (l. 3966)** — daily national and provincial samples analysed and positives for **19–24 October**: 514/85, 462/67, 580/71, 545/51, 450/60, 512/88, with the full provincial split; on 24 October **12 samples were being shipped to the Gbadolite laboratory (10 from Wapinda, one from Yakoma and one from Bosobolo)**. **Alert record (l. 938)** — daily alerts, verification, validation, investigation and transfers 19–24 October, including **North Kivu's 626 unverified alerts of 2 074 on 23 October with 972 carried over from the previous day**. Points-of-entry record (l. 8191) |
| `data/context-summaries/context_summary.json` | Contact-follow-up record (l. 5806: **79.7% (20 Oct), 84.8% (21), 89.1% (22), 88.4% (23), 87.1% (24)**, never at the 95% threshold; North Kivu lowest 82.4–83.0%, Ituri 92.2–93.8%, Bas-Uélé 97.7–99.5%; contacts under follow-up 33 736 → 36 218 → 37 552); mortality record (l. 26156: community share of confirmed deaths **65.9% on 19 October, 56.1% on 20 October**; **WHO — weekly confirmed deaths fell 5.2% between 5–11 and 12–18 October, community deaths 157 → 135 (−14.0%) and facility deaths 76 → 86 (+13.2%), community share 67.4% → 61.1%**); WHO trend record (l. 22901: **"renewed intensification of transmission"**, national daily incidence rebounding in early October with a modest upward 7-day moving average, +10.4% cases and +7.5% deaths on the 21-day comparison, deaths **+23.8% Ituri, +26.3% North Kivu, +8.6% Haut-Uélé, +42.9% Tshopo**, Haut-Uélé cases −1.2%); WHO event description (l. 3988: **escalating insecurity, population displacement and restricted humanitarian access**, "increasing the risk of undetected transmission"); risk assessment (l. 11586: **very high within DRC, high for land-border neighbours, low elsewhere**; corridors — internally Butembo–Beni–Goma, Bunia–Komanda–Mambasa–Nia-Nia–Kisangani, Bunia–Mongbwalu–Wamba–Isiro; internationally **Ariwara–Aru–Mahagi to Uganda's West Nile and onward to Eastern Equatoria State**, Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert), Beni–Kasindi); readiness record (l. 7003: **18 October — DRC and Kenya Priority 1A; Uganda, CAR, South Sudan, Republic of the Congo, Burundi and Rwanda Priority 1B; Angola, Ethiopia, Tanzania and Zambia Priority 2**); burial records (l. 14795: Ituri **51 of 87 alerts performed (58.6%) and 50 of 70 bodies swabbed on 21 October, 20 (28.6%) unswabbed with 23 burial failures and 13 postponements; 47 of 76 (61.8%) on 22 October; 56 of 78 (71.8%) with 56 bodies swabbed on 24 October**, failures attributed to resistance at Bambu, Mangala, Fataki and Mandima; l. 30824: North Kivu **53 of 61 alerts performed and 61 bodies swabbed on 24 October but 50 burials carried over for want of family agreement**; l. 30356 and 32434: Haut-Uélé burials blocked by resistance at Boma Mangbetu and Legu on 22 October; l. 29324: Tshopo — five of six alerts not carried out on 19 October and nine bodies unswabbed on 20 October for want of families); bed-capacity record (l. 14161: **national occupancy 66.9% at 19 October, 1 539 beds for 1 029 active cases**, near-saturation of North Kivu suspect beds); overflow record (l. 28529: **137 of North Kivu's 468 patients (29.3%) on 21 October and 138 of 477 (28.9%) on 22 October cared for outside treatment and transit centres**); health-worker record (l. 692: **301 health-worker cases and 48 health-worker deaths at 19 October**, up from 270 at 1 October); IPC record (l. 19058: **North Kivu facility IPC scores 36.3%–49.4% against an 80% standard over 12–19 October**, ring activation 37.5–78.9%); points-of-entry records (l. 17594: **317 301 travellers on 23 October and 313 576 on 24 October across six provinces, 98% screened**; l. 11225: **969 of 3 247 travellers (30%) refused screening at Pluto, Mongbwalu, on 23 October and 921 of 2 354 (39%) at Nzebi on 24 October**; l. 37273: Avakubi point of control non-functional for insecurity on 21–24 October; l. 33869 and 38209: **no isolation facility at Kavimvira, Kalundu Port SNCC or Baraka (South Kivu), reporting completeness 55.6–56% — the lowest nationally — and on 20 October three lifeless bodies repatriated from Burundi and from Kinshasa were notified at Kavimvira (Uvira) and none was swabbed**); community-engagement records (l. 20390, 21402: Ituri resolving only **six of 17 incidents (35.3%) within 48 hours on 24 October** and only **12 of 28 health zones (42.9%) reporting on 23 October**); hospitalisation-refusal record (l. 30514: four confirmed cases refusing hospitalisation at Bafwasende and Tshopo on 23 October) |
| `data/pharma-summaries/pharma_summary.json` | Case-management record (l. 2395: Ituri **bed occupancy 42.5% (19 Oct) → 43% → 48% → 49.2% → 38% (24 Oct)**, hospitalised 431 → 452 → 499 → 499 → 397, **critically ill 57 → 57 → 64**, admissions 83–151/day against 81–104 exits); ERVEBO records (l. 4997, 5314, 7459, 7927: **Ituri front-line provider vaccination put on hold around 19–20 October pending validation of the research committee, then resumed at Bunia and Mongbwalu**, cumulative **1 502 (22 Oct) → 1 613 (23 Oct)**; **North Kivu/Beni 472 → 600 of a 7 105 target (8.4%), all 600 doses received now administered**); trial records (l. 4997, 5314, 8634, 9800: **PARTNERS, EBO-PEP and Oracle continuing through 23 October with no result reported; a TUMAINI clinical-trial launch planned for 23 October**) |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-10-20.csv`, `reasoning/2026-10-20_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries and
forecasting method are used. Where repository sources describe vaccination, therapeutic trials, laboratory
work or burial operations, only the high-level public-health fact (that an activity continued, its coverage
count, or whether an outcome was reported) is taken; no laboratory, diagnostic, sample-handling, clinical,
dosing or protocol detail is retrieved, restated, reconstructed or inferred anywhere in this file.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-10-27** (pipeline runtime contract, a Tuesday). Information cutoff = everything
  committed in the repository at that date; the newest item is the INSP daily for data date **24 October**,
  screened **27 October**.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya is `active` with one imported case but has no land border with DRC and
  therefore emits no row**; it enters only as evidence (§5).
* `anchor_date` = **2026-10-24** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases or deaths. `anchor` = **9 964 cumulative confirmed cases** and **4 841
  confirmed deaths**. This verifies the runtime contract's stated row exactly.
  Crude CFR 4 841/9 964 = **48.585%** (48.178% at 10-18 — **rising**, +0.407 points in six days).
  Recoveries **2 670** ⇒ known-outcome CFR 4 841/(4 841 + 2 670) = 4 841/7 511 = **64.452%**.
  Provincial CFR: **Ituri 3 271/7 040 = 46.46%** (20 October), **Nord-Kivu 56.1%** (24 October).
* **Day-of-week arithmetic, verified independently.** 2026-10-25 is a Sunday ⇒ 10-26 Monday, **10-27
  Tuesday** ✓. First four Sundays strictly after 2026-10-27: **2026-11-01, 2026-11-08, 2026-11-15,
  2026-11-22** ✓. `days_from_anchor` from 2026-10-24: October has 31 days, so 10-24 → 10-31 is 7 days and
  10-24 → 11-01 is **8**; then **15, 22, 29**.
* `current_week_ending` = **2026-10-25**, the latest Sunday on or before the forecast date. Its horizons
  `+k` = 10-25 + 7k = **11-01 / 11-08 / 11-15 / 11-22** = the same four dates as `horizon_date` ✓.
* **The anchor is a Saturday**, so the `+1` leg is a **bridging interval of 8 days**: the single remaining
  day of week 43 (**Sunday 25 October**, unobserved) plus the whole of week 44 (26 October – 1 November).
  `+2`, `+3`, `+4` are clean 7-day weeks (45, 46, 47). 8 + 7 + 7 + 7 = **29** ✓
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.
  **Kenya**, Ethiopia, France and Germany are excluded: none has a land border with DRC.

### 2.1 Data-quality checks this round — five, four exact and one discrepancy found

1. **Monotonicity.** Cases 9 552 → 9 637 → 9 704 → 9 765 → 9 816 → 9 876 → 9 964; deaths 4 602 → 4 646 →
   4 687 → 4 727 → 4 757 → 4 803 → 4 841. Strictly increasing every day ✓
2. **Every daily increment reconciles against the laboratory record** (`npi_summary.json` l. 3966) **and
   the INSP sitrep narrative** (`spread_summary.json` l. 1068) **on five of six days**:
   10-19 514 samples / **85** positives → 9 637 − 9 552 = **85** ✓; 10-20 462/**67** → **67** ✓;
   10-21 580/**71** → 9 765 − 9 704 = **61** ✗ (see check 5); 10-22 545/**51** → **51** ✓;
   10-23 450/**60** → **60** ✓; 10-24 512/**88** → **88** ✓.
3. **Provincial closure.** Week-43 provincial positives 19–24 October: Ituri 43+37+40+27+28+44 = **219**;
   North Kivu 33+29+27+20+29+39 = **177**; Haut-Uélé 6+0+4+4+2+5 = **21**; Tshopo 2+1+0+0+1+0 = **4**;
   Nord-Ubangi **1**; Bas-Uélé **0**. Sum **422**, against the series' 9 964 − 9 552 = **412** — the same
   10-case gap as check 2, and no other.
4. **Deaths reconcile the same way.** Sitrep confirmed deaths of the day 19–24 October: 44, 41, **41**, 30,
   46, 38 = **240**, against the series' 44, 41, **40**, 30, 46, 38 = **239** (4 841 − 4 602). One death of
   difference, on the same day as the ten cases.
5. **A retrospective *downward* correction of 10 cases and 1 death on 21 October.** INSP's sitrep N°160
   reports **71** new confirmed cases (Ituri 40, Nord-Kivu 27, Haut-Uélé 4) and 41 confirmed deaths for
   21 October, while its own cumulative advances by only **61 cases and 40 deaths**. The most parsimonious
   reading is a de-duplication or reclassification applied the same day. This is the **first non-zero
   retrospective adjustment in eleven weeks, and it is negative** — which is why the retrospective-backfill
   allowance is cut from last round's +2 cases / +1 death per week to **net zero**, with corrections of
   both signs carried in the tails (§3.7).
6. **External validation restored.** AfroWHO external situation report 23 (data **19 October**) gives
   cumulative **9 637 confirmed cases and 4 646 confirmed deaths**, matching the daily file's 19 October row
   **exactly**. The caveat carried as extra upper-tail weight last round (no WHO consolidation since
   4 October) is therefore **released**; weeks 41–43 now have an independent cross-check. WHO's 21-day
   aggregates use a different vintage (1 328 for 8–28 September against the file's 8 171 − 6 757 = 1 414),
   so only its **relative** comparisons are used.

## 3. Numbers (`forecasts/all/numbers/2026-10-27.csv`)

### 3.1 Weekly (Sunday) series — W(0) needs a one-day nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 09-06 | 36 | 6 686 | 3 226 | 586 | 276 | 0.471 |
| 09-13 | 37 | 7 258 | 3 510 | 572 | 284 | 0.497 |
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| 09-27 | 39 | 8 116 | 3 924 | 383 | 192 | 0.501 |
| 10-04 | 40 | 8 603 | 4 148 | 487 | 224 | 0.460 |
| 10-11 | 41 | 9 066 | 4 381 | 463 | 233 | 0.503 |
| 10-18 | 42 | 9 552 | 4 602 | 486 | 221 | 0.455 |
| **10-25** | **43** | **~10 036** | **~4 883** | **~484** | **~281** | **0.581** |

Observed days of week 43 (19–24 October, six of seven): cases **85, 67, 61, 51, 60, 88 = 412**; deaths
**44, 41, 40, 30, 46, 38 = 239**.

**The Sunday nowcast (25 October), the only unobserved quantity in W(0).** Observed Monday–Saturday means
are **412/6 = 68.67 cases/day** and **239/6 = 39.83 deaths/day**. The Sunday-to-own-week-Mon–Sat-mean ratio
over the last six weeks is **0.677 (09-13), 0.884 (09-20), 0.880 (09-27), 0.827 (10-04), 1.408 (10-11),
1.496 (10-18)** for cases — mean **1.029**, median **0.882** — and **0.817 (09-27), 1.074 (10-04),
1.436 (10-11), 1.367 (10-18)** for deaths, mean **1.17**. The distribution is bimodal: three low Sundays
to late September, then two of the highest days of the outbreak. Last round's lesson was that a
*low* Sunday ratio (0.84) failed badly, so the heuristic is used only as a weak central pull: a common
ratio of **≈1.05** is applied to both metrics, giving **Sunday 25 October ≈ 72 cases and 42 deaths**.
⇒ **W(0) = 412 + 72 = 484 cases and 239 + 42 = 281 deaths**; nowcast cumulative at 25 October
**10 036 / 4 883**. The Sunday is **12.5% of the case leg and 13.2% of the death leg** at `+1`, so its
error is bounded: a Sunday anywhere in 55–95 cases moves W(0) only between 467 and 507.

**Provincial decomposition (7-day, series basis).** The 10-case correction of 21 October is apportioned
pro rata (Ituri −5, North Kivu −4, Haut-Uélé −1) and the Sunday 72 is allocated by the week's provincial
shares (Ituri 51.9% → 37, North Kivu 41.9% → 30, Haut-Uélé 5.0% → 4, others 1.2% → 1):

| Province | wk 41 | wk 42 | wk 43 | wk43/wk42 |
|---|---|---|---|---|
| Ituri | 245 | 265 | **251** | 0.947 |
| North Kivu | 182 | 173 | **203** | 1.173 |
| Haut-Uélé | 24 | 32 | **24** | 0.750 |
| Tshopo | 9 | 14 | **5** | 0.357 |
| Bas-Uélé + Sud-Ubangi + Nord-Ubangi | 3 | 2 | **1** | 0.500 |
| **Total** | **463** | **486** | **484** | **0.996** |

### 3.2 Artifact separation — national flat is Ituri down and North Kivu up

Week 43 has six observed days, so the comparison is on **matched Monday–Saturday windows** (12–17 October
against 19–24 October), using the laboratory record.

* **National:** samples analysed **2 647 → 3 063 (+15.72%)**; positives **389 → 422 (+8.48%)**;
  positivity **14.70% → 13.78% (−6.26%)**.
  (wk42 Mon–Sat = 419+394+506+462+455+411 = 2 647; wk43 = 514+462+580+545+450+512 = 3 063.)
* **Ituri:** samples 227+196+244+270+155+165 = **1 257** → 278+227+272+232+225+257 = **1 491 (+18.62%)**;
  positives **224 → 219 (−2.23%)**; positivity **17.82% → 14.69% (−17.6%)**. A **genuine per-test
  decline** in the province that is still 53.5% of national cases.
* **North Kivu:** samples 141+157+216+128+239+185 = **1 066** → 199+209+278+278+179+229 = **1 372
  (+28.71%)**; positives **125 → 177 (+41.6%)**; positivity **11.73% → 12.90% (+10.0%)**. A **genuine
  per-test increase** on a much larger base — growth, not detection.
* **Haut-Uélé:** samples **161 → 91**; positives **25 → 21**; small and noisy; WHO's 21-day read is −1.2%.
* **Pooled Ituri + North Kivu** (94% of national): samples **2 323 → 2 863 (+23.2%)**; positives
  **349 → 396 (+13.5%)**; positivity **15.02% → 13.83% (−7.9%)**.

**Reading.** The national headline is flat and the national per-test signal is mildly down, but the two
components are moving in opposite directions and the growing one has the worse response indicators. Two
asymmetries are carried into the tails:
* **The alert and sampling pipelines have re-synchronised.** Samples analysed 19–24 October (3 063) against
  validated suspected cases (556+663+481+451+549+424 = **3 124**) is a ratio of **0.98**, against week 42's
  **0.82**. The sampling shortfall that depressed confirmations in week 42 has cleared; the backlog it
  created will print in weeks 44–45 **at unchanged incidence** (upper tail).
* **Symmetrically, reporting coverage is degrading.** The number of provinces transmitting alert data fell
  **6 (19 Oct) → 7 (20) → 5 (21) → 5 (22) → 5 (23) → 4 (24)**; North Kivu left **626 of 2 074 alerts
  unverified on 23 October with 972 carried over**; Ituri's community-engagement reporting covered only
  **12 of 28 health zones (42.9%)**. A reporting failure depresses a weekly leg mechanically (lower tail).

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **484** cases:
* 1-week: 484/486 = **0.995885** → r = ln(0.995885)/7 = −0.0041235/7 = **−0.000589071/day**.
* 2-week (vs wk41's 463): (484/463)^(1/2) = **1.022426** → r = 0.0221784/7 = **+0.00316835/day**.
* 3-week (vs wk40's 487): (484/487)^(1/3) = **0.997942** → r = **−0.000294238/day**.
* 4-week (vs wk39's 383): (484/383)^(1/4) = **1.060260** → r = **+0.00835913/day**; doubling 83 d.
* 5-week (vs wk38's 475): (484/475)^(1/5) = **1.003761** → r = **+0.000536280/day**.
* 6-week (vs wk37's 572): (484/572)^(1/6) = **0.972542** → r = **−0.00397748/day**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = −0.000589071 → exp(2.77778 × ln 0.99681902) = exp(−0.008850) = **0.99**
  * r = +0.00316835 → exp(2.77778 × ln 1.01710909) = exp(+0.047123) = **1.05**
  * r = −0.000294238 → exp(−0.004417) = **1.00**
  * r = +0.00835913 → exp(2.77778 × ln 1.04513930) = exp(+0.122640) = **1.13**
  * r = +0.000536280 → exp(+0.008033) = **1.01**
  * r = −0.00397748 → exp(2.77778 × ln 0.97852161) = exp(−0.060311) = **0.94**
  **Rt proxy 0.94–1.13, centred ≈ 1.02** (last round 0.93–1.18, centred 1.02 — the envelope has narrowed
  but not moved).
* Log-linear fits by hand (ln W regressed on week index, slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²):
  * **Three weeks (wk41–43)**: Σ = **+0.044358**, Σ(x−x̄)² = 2 ⇒ slope **+0.022179**/week ⇒ ratio
    **1.02243 (+2.24%/week)**; fitted current level **487**.
  * **Four weeks (wk40–43)**: Σ = **+0.0149725**, Σ(x−x̄)² = 5 ⇒ slope **+0.0029945**/week ⇒
    **1.00300 (+0.30%/week)**; fitted current **483**.
  * **Six weeks (wk38–43)**: Σ = **+0.3789175**, Σ(x−x̄)² = 17.5 ⇒ slope **+0.0216524**/week ⇒
    **1.02189 (+2.19%/week)**; fitted current **486**.
  * **Eight weeks (wk36–43)**: Σ = **−0.994916**, Σ(x−x̄)² = 42 ⇒ slope **−0.0236885**/week ⇒
    **0.97659 (−2.34%/week)**.
  The honest summary: **the last four weeks are flat at ≈480/week**; three of the four fits are mildly
  positive and only the eight-week fit (which still contains the much higher August–September levels) is
  negative. **The curve has stopped declining.**
* Deaths: 281/221 = **1.271493**; (281/233)^(1/2) = **1.098185**; (281/224)^(1/3) = **1.078499**;
  (281/192)^(1/4) = **1.099891**; (281/222)^(1/5) = **1.048264**; (281/284)^(1/6) = **0.998232**.
  Log-linear slopes: three-week **+0.0936585** (**+9.8%/week**, fitted current 268); four-week
  **+0.0627252** (**+6.5%**, fitted 262); six-week **+0.0468510** (**+4.8%**, fitted 256); eight-week
  **−0.0098708** (−1.0%). **Deaths are rising on every window shorter than two months.**

### 3.4 Scoring the previous round (`forecasts/all/*/2026-10-20.csv`)

The prior `+1` leg ran 2026-10-19 → 2026-10-25 (7 days) with case median **481** (50% 429–536; 90%
345–720) and death median **230** (50% 203–258; 90% 161–350); cumulative **10 033 / 4 832**.
Realised (observed six days plus the §3.1 nowcast): cases **484**, cumulative **10 036**; deaths **281**,
cumulative **4 883**.

* **Cases: an excellent call.** 484 against a median of 481 is **+0.6%**, essentially the **51st
  percentile**. The three corrective decisions taken last round — eliminating the Sunday-nowcast error by
  anchoring on a Sunday, re-centring the median off an observed rather than a nowcast W(0), and softening
  the decline from −2% to −1.6%/week — all paid off. The one residual error was directional: the realised
  week was **flat (0.996)**, not −1.6%, so the median was ~1.6% low.
* **Deaths: a miss, in the same direction for the third consecutive round.** 281 landed between **hi60
  (265) and hi70 (283)** — about the **84th percentile**, **+22%** above the median. The prior round's
  deaths landed at ~the 76th percentile and the round before that higher still.
* **Diagnosis of the death miss.** The prior set the death:case ratio at **0.478** — the two- and four-week
  mean — with a +0.002/week drift, arguing that the lag effect and a provincial mix shift away from North
  Kivu would roughly cancel. Both legs of that argument failed. The realised ratio was **0.581**; and the
  mix moved **toward** North Kivu (173/486 = 35.6% → 203/484 = 41.9%), not away. More importantly, the rise
  was **not** a mix effect at all: **Ituri's own incremental death:case ratio jumped 118/265 = 0.445 to
  138/219 = 0.630**, while North Kivu's barely moved (0.486 → 87/177 = 0.492).
* **Lessons applied this round.** (a) The death:case ratio is set at **0.550 decaying to 0.526**, far above
  any recent mean, and the **upside σ for deaths is set wider than the downside** at every horizon — the
  first time this series has used an upward-skewed death band. (b) The case median is moved from a shallow
  decline to a **shallow rise**, because the flat realisation plus WHO's 21-day +10.4% plus North Kivu's
  per-test acceleration are three independent signals pointing the same way. (c) The Sunday-ratio heuristic
  is reinstated only as a weak central pull with an explicitly bounded contribution (§3.1), since the
  anchor is a Saturday and one day must be nowcast. (d) The retrospective-backfill allowance is cut to
  **zero** after the first negative correction in eleven weeks (§2.1 check 5).

*Turning points.* Realised W(+1) for cases — week 43 at **484** — fell inside the prior's `plateau` band
[481.1, 510.3], which carried **p = 0.25**, its second-lowest regime at +1. Realised deaths at **281**
exceeded the prior's `reacceleration` threshold (232.1) decisively; the prior gave `reacceleration`
**p = 0.30**, its **modal** death regime at +1, so that call was right for the right reason (the ratio was
at the bottom of its range and had to revert). The case bands were correctly centred but too narrow around
the exact flat point. **Changed:** the regime bands are re-anchored on a flat-to-rising current trend
(§4), and the sustainment qualifier now moves mass between **adjacent** bands rather than skipping one.

*Underreporting.* The prior held the case rate at **0.585** on offsetting signals, flagging the
samples-to-validated-suspects ratio (0.82) as the binding negative. That ratio has **recovered to 0.98**,
contact follow-up has risen from 77.6–81.8% to **87–89%**, and the transfer rate from ~50% to **~55%** —
all three of the prior's named negatives resolved favourably. The case rate is therefore raised to
**0.600**. Deaths move 0.720 → **0.725** on North Kivu's complete post-mortem swabbing against Ituri's
worsened unswabbed share.

*Late reporting.* The prior's case `unreported_this_week` was **0.700**; the delay curve is modestly
accelerated this round (median 4.8 → 4.5 days) on the same pipeline recovery, giving **0.681**. Deaths move
0.180 → **0.182** (slightly worse) because Ituri's unswabbed share rose to 28.6% and three provinces
recorded blocked post-mortem sampling.

*Spillover.* **No neighbour recorded a confirmed case in the seven days to the cutoff** — no new country
record exists in `spread_summary.json`, Uganda remains `ended` at 2026-06-21 — so all nine neighbour series
scored as non-events, consistent with prior `+1` probabilities of 0.060 (Uganda) down to 0.002. The prior's
central judgement, that spillover weight was moving from the eastern to the northern frontier, is **partly
reversed this round**: the Nord-Ubangi/CAR read held and strengthened slightly, but **Aru's cluster nearly
doubled in six days**, which is a far larger eastern signal than anything on the Ubangi. Uganda is
therefore raised **0.300 → 0.345** and South Sudan **0.195 → 0.215**.

### 3.5 Central path — component model

Legs: `+1` = **Sunday 25 October + week 44** (8 days); `+2` = week 45; `+3` = week 46; `+4` = week 47.

| Component | wk 42 | wk 43 | wk 44 | wk 45 | wk 46 | wk 47 |
|---|---|---|---|---|---|---|
| Ituri | 265 | **251** | 245 (×0.975) | 239 (×0.975) | 233 (×0.975) | 227 (×0.974) |
| North Kivu | 173 | **203** | 223 (×1.10) | 241 (×1.08) | 256 (×1.06) | 266 (×1.04) |
| Haut-Uélé | 32 | **24** | 25 | 25 | 26 | 26 |
| Tshopo + Bas-Uélé + Ubangis | 16 | **6** | 9 | 11 | 12 | 13 |
| **Total** | **486** | **484** | **502** | **516** | **527** | **532** |

Multiplier justification.
**Ituri ≈−2.5%/week.** The one component with an unambiguous per-test decline: **positivity 17.82% →
14.69% (−17.6%) on an 18.6% larger sample base**, positives −2.2%, a second consecutive week down in
level (265 → 251), and WHO recording only **+3.7%** over the 21-day comparison with its relative
contribution "declining" and **seven of its zones silent for 21 days**. Held from falling faster by:
**Mandima +148.3% and Mambasa +275.0%**, the two largest absolute rises in the country; **Aru 12 → 23 in
six days**; bed occupancy climbing 42.5% → 49.2% with **critically ill 57 → 64** and admissions running
83–151/day against 81–104 exits; **28.6% of bodies unswabbed on 21 October** with burials performed on
58.6–71.8% of alerts and resistance at Bambu, Mangala, Fataki and Mandima; **30% and 39% screening-refusal
rates** at two points of control; only 12 of 28 zones reporting community data; the Avakubi point of
control non-functional for insecurity.
**North Kivu +10% decaying to +4%.** The anchor is **not** the single-week +17.3% but WHO's smoothed
21-day comparison: 460 → 564 is (564/460)^(1/3) = **1.0703, i.e. +7.0%/week**. The adopted path starts
slightly above that (the most recent week accelerated and its positivity *rose* 11.73% → 12.90%) and decays
toward +4%, because growth in a province whose response is being scaled cannot persist at +17% for a month.
Up: **Mabalako +113.6%, Oicha +64.7%, Beni +22.8%**; **29% of patients cared for outside treatment and
transit centres** on 21–22 October; **626 of 2 074 alerts unverified on 23 October with 972 carried over**;
the lowest contact follow-up in the country (**82.4%**); facility **IPC scores 36.3–49.4%** against an 80%
standard; a CFR of **56.1%**. Down: **all 61 bodies swabbed on 24 October**; front-line vaccination at Beni
reaching **600 of a 7 105 target**; Goma `ended` and silent 21 days.
**Haut-Uélé flat at ~25.** Fell 32 → 24 and WHO records **−1.2%** over 21 days; Wamba, Pawa and Isiro
remain active to 24 October, and two burials were blocked by resistance on 22 October, so it is held flat
rather than extrapolated down.
**Tshopo + Bas-Uélé + Ubangis rising 6 → 13.** Tshopo collapsed from 14 to 5 but WHO records "renewed
upward activity" with its **deaths +42.9%**, and four confirmed cases were refusing hospitalisation at
Bafwasende and Tshopo on 23 October; **Bas-Uélé's affected-zone count was revised upward 3/11 → 4/11 on
24 October** despite a last confirmed case of 09 October; **Nord-Ubangi now has 3 cases** and on
24 October samples were being shipped to Gbadolite from **three** of its zones (Wapinda, Yakoma, Bosobolo),
i.e. investigation has extended beyond the index zone. This is the only component with a clearly rising
multiplier, as last round.

**Retrospective backfill allowance: zero** (§2.1 check 5) — the first observed correction in eleven weeks
was **negative**, so a positive allowance is no longer defensible as a central assumption. Corrections of
both signs, including a July-scale reconciliation (22 July added 369 cases in one day), live in the tails.

⇒ Adopted weekly medians **502 / 516 / 527 / 532**. Ratios against W(0) = 484: 1.03719, 1.06612, 1.08884,
1.09917; week-on-week **1.03719, 1.02789, 1.02132, 1.00949**; mean (532/484)^(1/4) = **1.02392, i.e.
+2.39%/week**. Implied r = ln(1.02392)/7 = 0.0236380/7 = **+0.00337686/day** ⇒
Rt = exp(2.77778 × ln(1.01823504)) = exp(0.0501965) = **1.05**.
**Median Rt ≈ 1.05 at every horizon** — above the centre of the §3.3 envelope (1.02) but inside it. The one
deliberate judgement is to read the national flat as *Ituri decaying under North Kivu's growth*, so that
the national rate converges upward on North Kivu's as its share rises (41.9% at W(0) → 50.0% at +4).

**Legs.** `+1` = 72 (Sunday) + 502 = **574**; `+2` = **516**; `+3` = **527**; `+4` = **532**.
Cumulative cases: 9 964 + 574 = **10 538**; + 516 = **11 054**; + 527 = **11 581**; + 532 = **12 113**.
Daily rates 71.8, 73.7, 75.3, 76.0 cases/day against the current 68.7/day.
Four-week-equivalent total 2 077 against 4 × 484 = 1 936, i.e. **+7.3%**.

### 3.6 Deaths (data-estimated death:case ratio)

Weekly deaths ÷ weekly new cases: 0.471 (wk36), 0.497, **0.467** (wk38), **0.501** (wk39), **0.460**
(wk40), **0.503** (wk41), **0.455** (wk42), **0.581** (wk43). The last value breaks a four-week alternating
band decisively. Two-week mean (221+281)/(486+484) = 502/970 = **0.51753**; three-week 735/1 433 =
**0.51291**; four-week 959/1 920 = **0.49948**. Cumulative CFR **48.178% (10-18) → 48.585% (10-24)**.

**The step up is real, not a reporting batch.** Both channels rose: community deaths (post-mortem swab)
**135 in week 42 → 144 in six days of week 43 (≈168 at seven days, +24%)**; deaths inside treatment centres
**86 → 96 in six days (≈112, +30%)**. The community **share is stable at ≈60%** (144/240), so this is not a
post-mortem catch-up. WHO's independent 21-day comparison agrees: deaths **+23.8% in Ituri, +26.3% in
North Kivu, +42.9% in Tshopo**, which WHO reads as "a worsening mortality burden alongside rising national
incidence". The provincial decomposition locates it: **Ituri's incremental ratio 0.445 → 0.630**, North
Kivu's 0.486 → **0.492**. Ituri's own indicators corroborate — **critically ill 57 → 64**, hospitalised
peaking at 499, occupancy 42.5% → 49.2%, 28.6% of bodies unswabbed, **301 health-worker cases at
19 October** against 270 at 1 October.

**Path adopted: 0.550, 0.540, 0.532, 0.526.** Reasoning: start below the realised 0.581 (one week is one
observation and the four-week mean is 0.499, so partial mean reversion is the right central call) but far
above any recent mean, and decay slowly because (i) deaths lag a *rising* case curve, which supports the
contemporaneous ratio rather than depressing it, and (ii) the mix is moving **toward** North Kivu, whose
incremental ratio (0.492) is **below** Ituri's (0.630) — a genuine **−0.012 mix drag** over the window
(North Kivu 41.9% → 50.0% of cases) that explains most of the −0.024 total decay.

New deaths: `+1` = 42 (Sunday) + 502 × 0.550 = 42 + 276.1 = **318**; `+2` = 516 × 0.540 = 278.6 = **279**;
`+3` = 527 × 0.532 = 280.4 = **280**; `+4` = 532 × 0.526 = 279.8 = **280**.
Cumulative deaths **5 159, 5 438, 5 718, 5 998**; cumulative CFR 5 159/10 538 = **48.956%** →
5 438/11 054 = **49.195%** → 5 718/11 581 = **49.374%** → 5 998/12 113 = **49.517%** — a rise of
**+0.93 points** against the anchor's 48.585%, i.e. **+0.22 points/week**, decelerating from the
**+0.47 points/week** just observed. In weekly level terms the death path is 276, 279, 280, 280 against
W(0) = 281 — essentially flat at the new, higher plateau.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with asymmetric σ in logs and explicit tail inflation at the 80% and 90% levels.

**σ is calibrated to the measured weekly volatility of this series.** The seven observed week-on-week log
ratios (wk36→43) are −0.024180, −0.185726, −0.215395, +0.240232, −0.050545, +0.048486, −0.004123; mean
**−0.0273216**, Σ(deviations²) = **0.1388847**, sample sd = √(0.1388847/6) = **0.1521**. For deaths the
same calculation on +0.028573, −0.246204, −0.145182, +0.154151, +0.039394, −0.052872, +0.240195 gives mean
**+0.0025793**, Σ(deviations²) = **0.1682676**, sd = √(0.1682676/6) = **0.1675**. **Death volatility now
exceeds case volatility (0.168 vs 0.152), reversing last round**, which is why death σ is set above case σ
at every horizon on measured rather than assumed grounds.

**Adopted σ** — cases 0.155/0.150 (down/up) at `+1`, 0.235/0.220 at `+2`, 0.295/0.275 at `+3`,
0.340/0.315 at `+4`; deaths **0.180/0.185**, **0.255/0.270**, **0.310/0.330**, **0.350/0.375**. The death
asymmetry is **inverted relative to cases — σ_up > σ_down** — on the scoring evidence of §3.4 (three
consecutive upside misses) and the mechanism of §3.6 (a fresh high with Ituri's critically-ill count
rising and 29% of North Kivu's patients outside treatment centres).

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% leg 423–794 around 574, ×0.74 to ×1.38). It is an **8-day bridging leg**
  containing one nowcast day (12.5% of the leg) and one unobserved week; σ_down of 0.155 is therefore just
  above the one-week measured sd of 0.152, carrying the nowcast variance plus trend uncertainty.
* σ grows to 0.235/0.220 at `+2`, 0.295/0.275 at `+3` and 0.340/0.315 at `+4` — close to the √k
  accumulation of a random walk in logs (0.155 × √2 = 0.219, × √3 = 0.268, × √4 = 0.310), inflated for
  trend uncertainty (the direction itself flipped sign between rounds) and then damped for mean reversion.
* Five identified mechanisms drive the tails rather than generic noise:
  (i) **the sampling backlog that cleared** — samples analysed moved from 0.82× to 0.98× validated
  suspects, so week-42's unsampled suspects print in weeks 44–45 at unchanged incidence (upper tail);
  (ii) **North Kivu compounding** — positivity rising on a 29% larger base, 972 alerts carried over,
  82.4% contact follow-up, 29% of patients outside centres, IPC at 36–49% (upper tail);
  (iii) **reporting coverage degrading** — four of eight provinces transmitting on 24 October, Ituri at
  12 of 28 zones reporting, Avakubi non-functional (lower tail, and a mechanical one);
  (iv) **Ituri's per-test decline accelerating** — if its positivity keeps falling 17%/week on a flat
  sample base, the national total falls ~8%/week regardless of North Kivu (lower tail);
  (v) **retrospective corrections of either sign** — the 21 October −10 and the 22 July +369 bracket the
  observed range (both tails; this is why the central allowance is zero).
* **The upper tail is inflated more than the lower at every horizon** (hi80 ×1.03→1.06, hi90 ×1.08→1.15
  for cases; ×1.05→1.08 and ×1.13→1.20 for deaths) because mechanisms (i) and (ii) are *measured* and
  currently active, while (iii) and (iv) are contingent.

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (8 d) | 423 | 517 | **574** | 635 | 794 |
| cases +2 | 316 | 440 | **516** | 598 | 823 |
| cases +3 | 285 | 432 | **527** | 634 | 936 |
| cases +4 | 261 | 423 | **532** | 658 | 1 027 |
| deaths +1 (8 d) | 225 | 282 | **318** | 360 | 487 |
| deaths +2 | 165 | 235 | **279** | 335 | 505 |
| deaths +3 | 148 | 227 | **280** | 350 | 569 |
| deaths +4 | 135 | 221 | **280** | 361 | 623 |

Worked cumulative example at `+4` (cases): lo90 = 9 964 + (423+316+285+261) = 9 964 + 1 285 = **11 249**;
median = 9 964 + (574+516+527+532) = 9 964 + 2 149 = **12 113**; hi90 = 9 964 + (794+823+936+1 027) =
9 964 + 3 580 = **13 544**.

**Scenario anchoring of the 90% legs.** A sustained **−10%/week** from 484 gives week 44 = 436 and a `+1`
leg of 72 + 436 = **508**, between lo60 (504) and lo50 (517) — about the 42nd percentile; over four weeks
it gives 484 → 436 → 392 → 353 → 318 and a `+4` leg of **318**, between lo90 (261) and lo80 (323), about
the 19th percentile. A continuation of **North Kivu's own +17.3%/week applied nationally** gives week 47 =
484 × 1.173⁴ = **916**, between hi80 (845) and hi90 (1 027) — about the 88th percentile. Implied sustained
weekly ratios read off the `+4` leg: (261/484)^(1/4) = **0.858 (−14.2%/week)** at lo90 and
(1 027/484)^(1/4) = **1.209 (+20.9%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 5 514/11 249 = **49.02%**,
lo50 5 806/11 776 = **49.30%**, median **49.52%**, hi50 6 247/12 489 = **50.02%**,
hi90 7 025/13 544 = **51.87%** — all above the observed 48.585%, as the median path requires, all below
North Kivu's provincial 56.1% and far below the known-outcome CFR of **64.45%**.

## 4. Turning points (`forecasts/all/turning_points/2026-10-27.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 572 → 475 → 383 → 487 → 463 →
486 → **484**; week-on-week ratios **0.830, 0.806, 1.272, 0.951, 1.050, 0.996**; Rt proxies **0.99** (1 wk),
**1.05** (2 wk), **1.00** (3 wk), **1.13** (4 wk), **1.01** (5 wk), **0.94** (6 wk); log-linear fits
**+2.24%/week (3 wk), +0.30% (4 wk), +2.19% (6 wk), −2.34% (8 wk)**. The per-test test (§3.2) puts the
*real* matched-window change at **−7.9% pooled over Ituri and North Kivu** on a 23% larger sample base,
but with the two provinces opposed: Ituri −17.6% per test, North Kivu **+10.0%** per test. WHO
independently reports **+10.4% nationally over 21 days** with incidence **up in 31 health zones and down in
21**, and "a modest upward trend" in the 7-day moving average. **The current regime is a flat-to-slightly-
rising plateau with the growth concentrated in North Kivu.** *Deaths:* weekly confirmed deaths 284 → 222 →
192 → 224 → 233 → 221 → **281**; ratios **0.782, 0.865, 1.167, 1.040, 0.948, 1.271**; measured weekly
log-sd **0.168** against cases' **0.152**; log-linear fits **+9.8% (3 wk), +6.5% (4 wk), +4.8% (6 wk),
−1.0% (8 wk)**. The rise is in both the community channel (135 → ≈168) and the facility channel
(86 → ≈112), and WHO records deaths up 23.8% in Ituri and 26.3% in North Kivu on the 21-day comparison.
**The current regime for deaths is a sustained rise with a sharp step in the most recent week.**

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **484**
cases, **281** deaths), not by the extreme touched; up-then-down paths are `plateau`. Because the present
case regime is near-flat, the four regimes are separated by **sustained weekly ratios ρ** so that each is a
genuine statement about the trend rather than about one week's noise. **`continued_trend` sits above 1.00
this round** — the opposite side of unity from last round — because the measured current trend is slightly
upward (three of four fits positive; median path 1.024):

*Cases.*
* `continued_trend`: the present slight-upward drift persists, **ρ ∈ [1.00, 1.05)**. Brackets the 1-week
  ratio (0.996, at the boundary), the 3-week fit (1.0224), the 4-week fit (1.0030), the 6-week fit (1.0219)
  and the median path (1.0239).
* `plateau`: the drift is **arrested**, endpoint net flat to marginally down, **ρ ∈ [0.95, 1.00)**.
  Up-then-down and down-then-back-up paths land here.
* `reacceleration`: **ρ ≥ 1.05** — sustained growth faster than +5%/week, i.e. North Kivu's pace spreading.
* `peak_decline`: **ρ < 0.95** — a sustained decline steeper than −5%/week, the August peak's contraction
  resuming decisively.
* Level thresholds: `+1` 459.8 / 484.0 / 508.2; `+2` 436.8 / 484.0 / 533.6; `+3` 414.9 / 484.0 / 560.3;
  `+4` 394.2 / 484.0 / 588.3 (= 484 × 0.95^k, 484, 484 × 1.05^k).

*Deaths.* Same construction, with the upper band widened to **1.06** to reflect the metric's higher
measured volatility (sd 0.168) and its steeper measured drift (+4.8% to +9.8%/week):
`peak_decline` ρ < 0.95; `plateau` ρ ∈ [0.95, 1.00); `continued_trend` ρ ∈ [1.00, 1.06);
`reacceleration` ρ ≥ 1.06. Level thresholds: `+1` 266.95 / 281.0 / 297.86; `+2` 253.60 / 281.0 / 315.73;
`+3` 240.92 / 281.0 / 334.68; `+4` 228.88 / 281.0 / 354.76.

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles is converted to
a **weekly rate** W(+k) and the mass in each level band is summed, so **every path is classified**. At
`+2..+4` the legs are already weekly rates and the backfill allowance is zero, so W(+k) = leg(+k). At `+1`
the leg is an 8-day bridge, so it is converted **proportionally**: W(+1) = leg(+1) × (1 − 72/574) =
leg × **0.8746** for cases and leg × (1 − 42/318) = leg × **0.8679** for deaths. The proportional
conversion (rather than subtracting a fixed 72/42) is coherent with the multiplicative model and is the
one approximation in this step.

Case W ladders (5th…95th percentile):
* +1: 370, 404, 428, 441, 452, 463, 473, 483, 492, **502**, 512, 521, 532, 543, 555, 569, 587, 627, 694
* +2: 316, 367, 404, 423, 440, 456, 471, 486, 501, **516**, 530, 546, 562, 579, 598, 621, 648, 711, 823
* +3: 285, 343, 388, 411, 432, 451, 470, 489, 508, **527**, 546, 565, 586, 609, 634, 664, 701, 788, 936
* +4: 261, 323, 374, 400, 423, 445, 467, 488, 510, **532**, 553, 576, 601, 628, 658, 693, 737, 845, 1 027

Worked arithmetic (cases):
* **+1:** P(W < 459.8) interpolates between the 25th (452) and 30th (463): 0.25 + (7.8/11) × 0.05 =
  **0.2855**. P(W < 484.0) between the 40th (483) and 45th (492): 0.40 + (1/9) × 0.05 = **0.4056**.
  P(W ≤ 508.2) between the 50th (502) and 55th (512): 0.50 + (6.2/10) × 0.05 = **0.5310**.
  Raw: `peak_decline` **0.2855**, `plateau` **0.1201**, `continued_trend` **0.1254**, `reacceleration`
  **0.4690**; sum 1.0000 ✓
* **+2:** P(W < 436.8) = 0.20 + (13.8/17) × 0.05 = **0.2406**; P(W < 484.0) = 0.30 + (13/15) × 0.05 =
  **0.3433**; P(W ≤ 533.6) = 0.55 + (3.6/16) × 0.05 = **0.5613** ⇒ pd **0.2406**, pl **0.1027**,
  ct **0.2179**, re **0.4388** ✓
* **+3:** P(W < 414.9) = 0.20 + (3.9/21) × 0.05 = **0.2093**; P(W < 484.0) = 0.30 + (14/19) × 0.05 =
  **0.3368**; P(W ≤ 560.3) = 0.55 + (14.3/19) × 0.05 = **0.5876** ⇒ pd **0.2093**, pl **0.1276**,
  ct **0.2508**, re **0.4124** ✓
* **+4:** P(W < 394.2) = 0.15 + (20.2/26) × 0.05 = **0.1888**; P(W < 484.0) = 0.30 + (17/21) × 0.05 =
  **0.3405**; P(W ≤ 588.3) = 0.60 + (12.3/25) × 0.05 = **0.6246** ⇒ pd **0.1888**, pl **0.1516**,
  ct **0.2841**, re **0.3754** ✓

Two documented adjustments to the raw level-based reading:
1. **Sustainment qualifier at `+1`.** A single week cannot establish a *sustained* rebound or a peak then
   *sustained* decline, and week 42's 97-case Sunday and week 43's 88-case Saturday show how much one day
   moves a weekly total. **Changed from last round:** mass is now moved between **adjacent** bands on the ρ
   ordering (peak_decline < plateau < continued_trend < reacceleration) rather than skipping one, which is
   the more defensible direction. **0.135** of the raw `reacceleration` mass goes to `continued_trend` and
   **0.105** of `peak_decline` to `plateau`: re 0.4690 → **0.3340**, ct 0.1254 → **0.2604**,
   pd 0.2855 → **0.1805**, pl 0.1201 → **0.2251**.
2. **Shape correction (`+2..+4`).** A level-only rule mis-classifies paths that dip below the band and
   rebound, or that overshoot and fall back — by the specification these end as `plateau`. The share of
   endpoint-in-band paths that arrive via a mid-window reversal grows with the number of intermediate
   weeks: **8% / 14% / 20%** of `continued_trend`, **5% / 8% / 10%** of `peak_decline` and
   **8% / 12% / 16%** of `reacceleration` at `+2`/`+3`/`+4` are moved to `plateau`.
   At `+4` (cases): 0.2841 × 0.20 = 0.0568, 0.1888 × 0.10 = 0.0189 and 0.3754 × 0.16 = 0.0601 moved ⇒
   ct **0.2273**, pd **0.1699**, re **0.3153**, pl **0.2874**.

**DRC cases:** `continued_trend` **0.26 / 0.20 / 0.22 / 0.23**; `plateau` **0.23 / 0.17 / 0.23 / 0.29**;
`peak_decline` **0.18 / 0.23 / 0.19 / 0.17**; `reacceleration` **0.33 / 0.40 / 0.36 / 0.31**
(each set sums to 1.00; `any_substantial_change` **0.74 / 0.80 / 0.78 / 0.77**).

Death W ladders (leg × 0.8679 at `+1`; leg itself at `+2..+4`):
* +1: 195, 214, 229, 237, 245, 251, 258, 264, 270, **276**, 283, 289, 296, 304, 312, 323, 334, 367, 423
* +2: 165, 193, 214, 225, 235, 244, 253, 262, 270, **279**, 289, 299, 310, 321, 335, 350, 369, 418, 505
* +3: 148, 179, 203, 216, 227, 238, 248, 259, 269, **280**, 292, 304, 318, 333, 350, 370, 394, 457, 569
* +4: 135, 168, 195, 209, 221, 233, 245, 256, 268, **280**, 293, 308, 323, 341, 361, 384, 413, 489, 623

Worked arithmetic (deaths, `+1`): P(W < 266.95) = 0.40 + (2.95/6) × 0.05 = **0.4246**;
P(W < 281.0) = 0.50 + (5/7) × 0.05 = **0.5357**; P(W ≤ 297.86) = 0.65 + (1.86/8) × 0.05 = **0.6616**
⇒ raw pd **0.4246**, pl **0.1111**, ct **0.1259**, re **0.3384**. The very high raw `peak_decline` is an
artifact of W(0) = 281 being a one-week spike while the median W(+1) = 276 is a small pull-back — and a
pull-back from a spike is precisely the specification's **up-then-down ⇒ plateau** case. The sustainment
qualifier is therefore applied asymmetrically and strongly: **0.200** is moved from `peak_decline` to
`plateau` and **0.120** from `reacceleration` to `continued_trend` ⇒ pd **0.2246**, pl **0.3111**,
ct **0.2459**, re **0.2184**.
At `+2` the raws are P(W < 253.60) = 0.35 + (0.6/9) × 0.05 = **0.3533**, P(W < 281.0) = 0.50 + (2/10) ×
0.05 = **0.5100**, P(W ≤ 315.73) = 0.65 + (5.73/11) × 0.05 = **0.6760** ⇒ pd 0.3533, pl 0.1567, ct 0.1660,
re 0.3240; the `+2` shape correction (8%/5%/8%) is applied **plus a further 0.07 from `peak_decline` to
`plateau`**, because the left tail at that horizon is fed specifically by the spike-reversion mechanism,
which is an up-then-down path. At `+3` the raws are 0.3146 / 0.1896 / 0.2008 / 0.2951 and at `+4`
0.2828 / 0.2210 / 0.2306 / 0.2656, to which the 14%/8%/12% and 20%/10%/16% shape corrections and further
spike-reversion moves of **0.05** and **0.03** from `peak_decline` to `plateau` are applied.

**DRC deaths:** `continued_trend` **0.25 / 0.15 / 0.17 / 0.18**; `plateau` **0.31 / 0.28 / 0.33 / 0.37**;
`peak_decline` **0.22 / 0.27 / 0.24 / 0.23**; `reacceleration` **0.22 / 0.30 / 0.26 / 0.22**;
`any_substantial_change` **0.75 / 0.85 / 0.83 / 0.82**.

All values are interior; the series are point-in-time and **not** monotone (case `continued_trend` dips at
`+2` and recovers; death `reacceleration` crests at `+2`), which the specification permits. **No regime
exceeds 0.40.** The substantive statement, and the reversal from last round: for **cases**
`reacceleration` is now the modal regime at every horizon (0.31–0.40), driven by North Kivu's measured
per-test acceleration and the cleared sampling backlog, where last round `plateau` was modal; for
**deaths** `plateau` is modal at every horizon (0.28–0.37) because W(0) is a fresh spike and the dominant
path is consolidation at the new level rather than a further step up.

## 5. Spillover (`forecasts/all/spread/2026-10-27.csv`)

`source_countries = DRC`. Nine land-border neighbours + `ANY_NEIGHBOUR`. **WHO's risk assessment is
unchanged**: risk of further spread **very high within DRC**, **high for neighbouring countries sharing a
land border**, low elsewhere, with WHO's 19 October event description adding that **escalating insecurity,
population displacement and restricted humanitarian access** threaten surveillance and are "increasing the
risk of undetected transmission". **Africa CDC's 18 October categorisation** stands: **DRC and Kenya
Priority 1A; Uganda, CAR, South Sudan, Republic of the Congo, Burundi and Rwanda Priority 1B; Angola,
Ethiopia, Tanzania and Zambia Priority 2.** WHO names the cross-border corridors explicitly: the
**Ariwara–Aru–Mahagi corridor linking the affected area with Uganda's West Nile region and onward to
Eastern Equatoria State in South Sudan**, with **Bunia–Nizi–Mahagi**, **Bunia–Tchomia (Lake Albert)** and
**Beni–Kasindi** as additional routes.

**The decisive new evidence is the Aru cluster.** Aru health zone — which abuts **both** Uganda's West Nile
and South Sudan — went from **12 cumulative confirmed cases on 18 October to 13, 15, 17, 20 and 23 on
19, 20, 21, 22 and 24 October**, i.e. **+11 in six days**, with **no new deaths** (its CFR falling 50.0% →
26.1%), which is the signature of an actively detected, still-expanding chain rather than a post-mortem
tail. In the same window **Tchomia (Lake Albert) reactivated** (last case 23 October, after 09-23) and
**Mutwanga — the Kasindi–Bwera crossing zone — notified on 24 October**, against a North Kivu rising
**+22.6%** over 21 days with **Beni +22.8%, Oicha +64.7%, Mabalako +113.6%**. Traveller volumes remain at
**313 576–317 301/day across six provinces at 98% screened**, but **screening refusals surged to 30% at
Pluto (Mongbwalu) on 23 October and 39% at Nzebi on 24 October**, and the **Avakubi point of control is
non-functional for insecurity**.

Terminal (`+4`, the 26 days from the 2026-10-27 cutoff to 2026-11-22) importation probabilities and their
in-repo drivers:

* **Uganda 0.345** (prior round 0.300) — the largest move, and upward. *Base rate:* 0 events in **125 days
  = 17.857 weeks** ⇒ Jeffreys weekly hazard 0.5/(17.857 + 0.5) = **0.027237** ⇒ over 26 d = 3.7143 weeks,
  1 − exp(3.7143 × ln(1 − 0.027237)) = 1 − exp(−0.102567) = **0.0975**.
  *Up:* the **Aru cluster nearly doubling in six days** on the West Nile frontier; **Mutwanga 10-24** and
  **Tchomia 10-23**; North Kivu's Uganda-facing zones all rising sharply; WHO naming the Ariwara–Aru–Mahagi
  and Beni–Kasindi corridors; 300 000+ daily crossings with surging screening refusals; **15 imports
  precedent**. *Down:* **125 case-free days**, 0 active contacts, 831/831 completed, **3 525 persons tested
  for 20 cases (0.57% positivity)**; Priority 1B with a completed readiness assessment and mobile
  laboratories at Bwera and Arua. Lifted **3.54-fold** over the base rate for corridor intensity and
  precedent, up from last round's 2.9-fold — the entire increase is the Aru cluster.
  P(local | imported) = **0.40** (5 local followed 15 imports — the only data-anchored ratio in this file)
  ⇒ local **0.138**.
* **South Sudan 0.215** (prior 0.195) — up. *Up:* **Aru abuts South Sudan as well as Uganda** and is the
  fastest-growing border zone in the country; WHO's corridor description runs Aru **"onward to Eastern
  Equatoria State"**; Haut-Uélé remains active to 24 October. *Down:* **Dungu — the Haut-Uélé zone
  bordering South Sudan — is still `silent` at 2026-09-18 (36 days)**; Haut-Uélé's own weekly positives
  fell 32 → 24 and WHO records it **−1.2%** over 21 days; Priority 1B with regional deployments. The Aru
  signal outweighs Dungu's silence, but only modestly. Local ratio 0.36 ⇒ **0.077**.
* **Central African Republic 0.175** (prior 0.165) — up slightly. *Up:* **Nord-Ubangi now has 3 confirmed
  cases** (last 19 October) and on **24 October samples were being shipped to the Gbadolite laboratory from
  three zones — 10 from Wapinda, one from Yakoma and one from Bosobolo** — i.e. investigation has extended
  beyond the index zone, and **Yakoma sits on the Ubangi facing CAR**; **Bas-Uélé's affected-zone count was
  revised upward 3/11 → 4/11 on 24 October**; Bas-Uélé's point-of-entry sensitisation is the lowest
  nationally (88–91%) with the national border-hygiene police non-functional there; INSP's standing
  Fluvial-Corridor key message. *Down:* Bas-Uélé's last confirmed case is still **2026-10-09** and it
  recorded **zero positives on every day of week 43**; Sud-Ubangi has notified nothing since 22 September
  and WHO records no transmission there; CAR is Priority 1B with a completed contingency plan.
  Local ratio 0.35 ⇒ **0.061**.
* **Republic of the Congo 0.100** (prior 0.110) — **down**, the only reduction. **Tshopo's weekly
  confirmations collapsed from 14 to 5** and its Tshopo health zone's last case is 19 October. Offsetting
  partially: WHO records "renewed upward activity" in Tshopo with its **deaths +42.9%** over 21 days, and
  four confirmed cases were refusing hospitalisation at Bafwasende and Tshopo on 23 October. Priority 1B
  with a completed contingency plan. Local ratio 0.32 ⇒ **0.032**.
* **Rwanda 0.090** (prior 0.085) — up marginally. North Kivu's rise is broad and its southern zones
  (Musienene, Lubero, Kayna) remain the approach route; a decontamination team narrowly escaped assault at
  Kitaviro (Musienene) on 22 October. Against that, **Goma is the only North Kivu zone with no case in the
  last 21 days** and remains `ended`, and South Kivu records no transmission. Priority 1B.
  Local ratio 0.35 ⇒ **0.032**.
* **Burundi 0.050** (prior 0.044) — up. South Kivu is still quiet (Miti-Murhesa, no transmission in 21
  days), but on **20 October three lifeless bodies repatriated from Burundi and from Kinshasa were notified
  at the Kavimvira point of entry at Uvira and none was swabbed** — 0.0% of bodies intercepted at the
  province's crossings that day — at a crossing with **no isolation facility** (as at Kalundu Port SNCC and
  Baraka), with South Kivu's point-of-entry reporting completeness **the lowest nationally at 55.6–56%**.
  That is a dated, bidirectional movement of corpses across the Burundi frontier with zero post-mortem
  testing: a real if low-probability conduit, and the only neighbour-specific *new* mechanism outside the
  east. Priority 1B. Local ratio 0.36 ⇒ **0.018**.
* **Tanzania 0.022** (prior 0.021), **Zambia 0.014**, **Angola 0.010** (both unchanged). No affected health
  zone adjacent to any of the three (South Kivu quiet; Bas-Uélé, Sud-Ubangi and Nord-Ubangi remote from all
  three; Angola's DRC-border provinces unaffected); all three Priority 2 with completed readiness
  assessments. Tanzania is nudged up only for the Lake Tanganyika/Uvira corpse-movement signal.
  Local **0.008 / 0.004 / 0.003**.

**Drivers I could not assess** and have therefore carried only as a structural prior, flagged: the
*sensitivity of neighbour detection*, which sets the local:imported ratio at 0.30–0.36 for every neighbour
except Uganda (whose 0.40 is data-anchored at 5 local per 15 imports); the actual volume of informal
crossings on the Aru–Arua, Ubangi and Dungu frontiers (no in-repo data); how Nord-Ubangi's cases reached
Wapinda (INSP does not say); the outcome of the Yakoma and Bosobolo investigations (results not in the
repository); neighbour-side testing volumes other than Uganda's 3 525; and the final disposition of the
Kenya case's traced contacts (119 remained under follow-up at 19 October, outcome not reported).

**Hazard accumulation.** The event window runs from the **information cutoff** (2026-10-27), so the
elapsed-day fractions at `+1..+4` are 5/26 = 0.192, 12/26 = 0.462, 19/26 = 0.731, 1.000. Weights adopted
for **all nine** neighbours: **0.20 / 0.47 / 0.74 / 1.00** for `imported_case` and **0.16 / 0.42 / 0.71 /
1.00** for `local_transmission` (the lag reflects that a local case requires an import plus a generation
interval). No neighbour is front-loaded: unlike last round there is **no dated exposure event** in the
repository on which to front-load a hazard.

**`ANY_NEIGHBOUR` = 1 − Π(1 − p_i)**, under an assumption of **approximate conditional independence**: the
nine hazards act on different frontiers, corridors and health-zone clusters, and the one common driver —
national prevalence and its border-province composition — is already embedded in each `p_i`, so the
residual dependence is weak and positive. Weak positive dependence would shade `ANY` marginally down, so
the values are a mild upper estimate within the stated bounds.
Imported **0.188 / 0.397 / 0.561 / 0.685** (Σp_i = 0.204 / 0.480 / 0.755 / 1.021; max p_i = 0.069 / 0.162 /
0.255 / 0.345); local **0.059 / 0.147 / 0.240 / 0.323** (Σp_i = 0.060 / 0.156 / 0.266 / 0.373; max p_i =
0.022 / 0.058 / 0.098 / 0.138). Worked example at `+4` imported:
Π(1−p_i) = 0.655 × 0.785 × 0.825 × 0.900 × 0.910 × 0.950 × 0.978 × 0.986 × 0.990 = **0.315081** ⇒ ANY =
**0.684919 → 0.685**, and 0.345 ≤ 0.685 ≤ min(1, 1.021) = 1.000 ✓. Every series is non-decreasing,
`local ≤ imported` for each neighbour and for the aggregate at every horizon, and all probabilities are
interior (0.001–0.685).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-10-27.csv`)

Signals triangulated for DRC at **2026-10-24**:

1. **Observed-vs-plausible CFR.** Reported 4 841/9 964 = **48.585%**. Provincial spread **46.46% (Ituri**,
   the best-ascertained province) to **56.1% (Nord-Kivu**, with 29% of its patients outside treatment and
   transit centres). Taking death ascertainment **0.725** and a true CFR of **40%**: true deaths =
   4 841/0.725 = **6 677.2**; true cases = 6 677.2/0.40 = **16 693.1**; case reporting rate =
   9 964/16 693.1 = **0.5968**. At a true CFR of 38%: 17 571.6 ⇒ **0.5671**. At 42%: 15 897.0 ⇒ **0.6268**.
   Central **0.567–0.627**, midpoint **0.597**.
2. **The sampling pipeline has caught up with the suspect pipeline — the key positive.** Samples analysed
   19–24 October (**3 063**) against validated suspected cases (556+663+481+451+549+424 = **3 124**) is
   **0.98**, against week 42's **0.82**. This is the exact mechanism that forced the early-October
   downgrade and the hold last round, and it has resolved.
3. **Testing volume up sharply** on a matched window: samples **2 647 → 3 063 (+15.7%)** with national
   positivity **14.70% → 13.78%**. Positive.
4. **Transfers of investigated suspects to transit or treatment centres improved:** **51.0% (19 Oct),
   44.7%, 54.4%, 63.7%, 52.6%, 63.2% (24 Oct)** — mean ≈ **55%**, against ≈50% last round and ≈46% before.
5. **Contact follow-up improved markedly:** **79.7% (20 Oct), 84.8%, 89.1%, 88.4%, 87.1% (24 Oct)** against
   77.6–81.8% last round, with contacts under follow-up rising **33 736 → 37 552**. Still below the 95%
   threshold; North Kivu lowest at **82.4%**, Ituri **92.2–93.8%**, Bas-Uélé 97.7–99.5%. Strongly positive.
6. **But investigation has deteriorated, and the deficit is in the growing province.** Investigation of
   validated suspects ran **95.9%, 98.9%, 97.5%, 90.9%, 81.8%, 88.4%**, with uninvestigated suspects
   **23, 7, 12, 41, 100 (85 in North Kivu), 49 (34 in North Kivu)**; and on **23 October North Kivu left
   626 of 2 074 alerts unverified, including 972 carried over from the previous day**. Negative.
7. **Reporting completeness fell.** Provinces transmitting alert data: **6, 7, 5, 5, 5, 4** over
   19–24 October; Ituri's community-engagement reporting covered **12 of 28 health zones (42.9%)** on
   23 October; South Kivu's point-of-entry completeness is **55.6%**. Negative.
8. **Post-mortem confirmation rose as a share of detection:** **144 of 422 week-43 confirmations (34.1%)**
   were community deaths confirmed by post-mortem swab, against **135 of 486 (27.8%)** in week 42. A rising
   death-first share means live-case detection is lagging. Negative for cases.
9. **Bodies still escape ascertainment, and worse than last round in Ituri.** Ituri: **20 of 70 bodies
   (28.6%) unswabbed on 21 October**, burials performed on **58.6% / 61.8% / 71.8%** of alerts on 21/22/24
   October with failures attributed to resistance at Bambu, Mangala, Fataki and Mandima — against 17.7–23.9%
   unswabbed last round. Haut-Uélé: two burials blocked by resistance (Boma Mangbetu, Legu) on 22 October.
   Tshopo: five of six alerts not carried out on 19 October and nine bodies unswabbed on 20 October for
   want of families. **North Kivu, by contrast, swabbed all 61 bodies on 24 October** while carrying 50
   burials forward for want of family agreement — its *detection* step is intact and only its *burial* step
   is backlogged. Net roughly neutral for deaths, with the composition shifting toward the complete-swabbing
   province.
10. **Infection prevention has gaps implying continuing undetected exposure.** North Kivu facility IPC
    scores **36.3%–49.4%** against an 80% standard over 12–19 October, daily ring activation 37.5–78.9%,
    household decontamination falling; **301 health-worker cases and 48 health-worker deaths at 19 October**
    against 270 at 1 October. Negative.
11. **Access is deteriorating.** WHO's 19 October event description: escalating insecurity, population
    displacement and restricted humanitarian access, "increasing the risk of undetected transmission".
    Negative, and not quantifiable from the repository.
12. **Border detection is leaking.** Screening refusals of **30% at Pluto (Mongbwalu)** and **39% at
    Nzebi**; the Avakubi point of control non-functional; South Kivu's crossings with no isolation facility
    and no post-mortem sampling. Negative.
13. **Geographic expansion is itself an ascertainment signal.** **66 of 178 health zones (37.1%)** across
    eight provinces, with **50 of 66 notifying in the last 21 days** and incidence rising in **31**;
    Nord-Ubangi at 3 cases with investigation now extending to Yakoma and Bosobolo. Negative.
14. **Pharmaceutical interventions take no ascertainment credit.** There is **no licensed BDBV vaccine**;
    ERVEBO is licensed for Zaire ebolavirus and is being used compassionately for front-line providers
    (**Ituri cumulative 1 613 at 23 October; North Kivu/Beni 600 of a 7 105 target (8.4%), all received
    doses administered**), and Ituri's programme was **put on hold around 19–20 October pending
    research-committee validation before resuming at Bunia and Mongbwalu**; **PARTNERS, EBO-PEP and Oracle
    continued through 23 October with no result reported** and a **TUMAINI clinical-trial launch was
    planned for 23 October**. None of this changes case or death detection within the window.

**Signals I could not assess:** no in-repo estimate of the fraction of infections that are paucisymptomatic
and never present; no serosurvey; no capture–recapture; no explicit onset-to-report delay distribution
(bearing on §7); and no denominator for suspected cases never tested, since the suspected-case columns of
the daily file are stale at 2026-08-04.

⇒ **DRC cases `reporting_rate` 0.600** (50% 0.519–0.676; 90% 0.392–0.788) ⇒ `underreporting_rate`
**0.400** (0.324–0.481; 0.212–0.608) and `underreporting_factor` **1.67** (1.48–1.93; 1.27–2.55).
**Raised from 0.585.** The three signals the previous two rounds named as binding negatives — the
samples-to-validated-suspects ratio (2), the transfer rate (4) and contact follow-up (5) — all resolved
favourably and are now *measured* improvements, while the negatives (6, 7, 10, 11, 13) are mostly
qualitative or concentrated in one province. The CFR triangulation independently centres on **0.597**, and
the median is set at **0.600**, essentially on it. The ladder is a logit-normal with logit(0.600) =
**0.405465** and σ = **0.49** (tightened from 0.50 because two of the three diagnostic pipeline signals are
now measured rather than inferred), with the 90% legs widened (0.401 → **0.392** and 0.771 → **0.788**) to
carry the unmeasurable signals above.

**DRC deaths `reporting_rate` 0.725** (0.662–0.780; 0.545–0.895) ⇒ **0.275** (0.220–0.338; 0.105–0.455)
and factor **1.38** (1.28–1.51; 1.12–1.83). A marginal improvement on last round's 0.720, and a close call:
**Ituri's unswabbed-body share worsened to 28.6%** and three provinces recorded blocked post-mortem
sampling, but **North Kivu swabbed all 61 of its bodies on 24 October** while taking **36% of the week's
confirmed deaths** (87 of 240), and WHO records the community share of confirmed deaths easing
**67.4% → 61.1%** between the weeks to 11 and 18 October. Ladder: logit(0.725) = **0.969401**, σ = **0.44**,
90% legs widened to **0.545 / 0.895**.

Factor legs mirror correctly: 1/0.600 = **1.67** (median), 1/0.676 = **1.48** is the *lo50*,
1/0.519 = **1.93** the *hi50*, 1/0.788 = **1.27** the *lo90*, 1/0.392 = **2.55** the *hi90*; and for
deaths 1/0.725 = 1.38, 1/0.780 = 1.28, 1/0.662 = 1.51, 1/0.895 = 1.12, 1/0.545 = 1.83.

**Arithmetic closure.** Implied true CFR = (4 841/0.725)/(9 964/0.600) = 6 677.24/16 606.67 = **40.208%**
against the reported 48.585%; and 0.40208 × (0.725/0.600) = 0.40208 × 1.208333 = **0.48585** = the observed
0.48585 exactly — the reported CFR is the true CFR times the death:case ascertainment ratio. Last round the
pair was 0.720/0.585 = 1.230769 with an implied true CFR of 39.145%; this round the ascertainment ratio
**narrows to 1.208333** (case detection improved faster than death detection) while the **reported CFR rose
0.407 points**, so the implied true CFR rises **39.1% → 40.2%**. That rise is a substantive statement, not
an artifact: it says the observed mortality step up of §3.6 is **not** explicable by changed ascertainment.
40.2% remains below the outbreak's reported provincial range (46.5%–56.1%) and far below its 64.45%
known-outcome CFR.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast). Had it applied, the "Uganda ≤ DRC"
constraint would have been **violated**: 3 525 persons tested for 20 confirmed cases (0.57% positivity)
with 831/831 contacts completed implies a reporting rate near 0.90, far above DRC's 0.600. Emitting no
Uganda row is the coherent choice, not an omission.

## 7. Late reporting for the 2026-10-25 cohort (`forecasts/all/future_underreporting/2026-10-27.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **19–25 October 2026**, restricted to those that will *eventually* be reported as confirmed.
All three quantities are fractions **of that eventually-reported cohort** — which is what makes the
specification's coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid. This
basis is retained unchanged from previous rounds.

**Right-truncation as seen on 2026-10-27.** INSP dailies cover data dates through **24 October** (screened
27 October), so **six of the cohort's seven days are bulletin-covered** and the seventh (Sunday
25 October) is not — one day worse than last round. The binding truncation for an onset-dated cohort
remains the **onset-to-confirmation delay**; the missing Sunday bulletin is carried as extra band width
rather than as a shift in the central estimate, because the quantity asked is what will have been reported
*by* 25 October, not what we can see at the cutoff.

**Delay evidence actually available in the repo (and what is missing).**
* *The slow step has improved:* transfers of investigated suspects to transit or treatment centres ran
  **51.0 / 44.7 / 54.4 / 63.7 / 52.6 / 63.2%** over 19–24 October, mean ≈ **55%** against ≈50% last round.
* *The sampling drag has cleared:* samples analysed are now **0.98×** validated suspected cases
  (3 063 against 3 124), against **0.82×** in week 42. Suspects validated but not sampled on the day are by
  construction confirmed later; that right-hand lengthening of the delay curve has largely gone.
* *But verification has backlogged in one province:* North Kivu left **626 of 2 074 alerts unverified on
  23 October with 972 carried over**, and investigation fell to **81.8%** that day.
* *And reporting coverage is thinner:* four of eight provinces transmitted alert data on 24 October.
* *Laboratory turnaround is not the constraint:* 450–580 samples analysed per day against recorded capacity
  above 4 700/day.
* *About a third of confirmations are made at death:* **144 of 422 (34.1%)** week-43 confirmations were
  community deaths confirmed post-mortem, up from 27.8%; for that share the onset-to-confirmation delay is
  essentially the onset-to-death interval.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curve below is a structural construction anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and is flagged as the largest single
  judgement in this deliverable.

**Case delay curve adopted** (cumulative share of an onset cohort confirmed within *d* days of onset),
**accelerated modestly from last round** on the transfer-rate and sampling-ratio recovery, net of the
verification backlog: F(0)=0.030, F(1)=0.092, F(2)=0.185, F(3)=0.305, F(4)=0.428, F(5)=0.548, F(6)=0.645,
F(13)=0.950, F(20)=0.986, F(27)=0.9935, F(34)=0.9978 (median ≈ **4.5 days**, against 4.8 last round).
Averaging over the seven onset days of the cohort (onset on day *j* has 7 − *j* days available at the
week's end):
share confirmed by **2026-10-25** = (0.645+0.548+0.428+0.305+0.185+0.092+0.030)/7 = 2.233/7 = **0.319**
⇒ `unreported_this_week` = **0.681**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.0435714/day) gives 0.688571, 0.732143, 0.775714, 0.819286, 0.862857, 0.906429, 0.950, mean
5.735/7 = **0.819**. By `+2` (14–20 days, step 0.0051429) the mean is 6.794/7 = **0.971**; by `+3`
(21–27 days, step 0.0010714) the mean is F(24) = **0.990**; by `+4` (28–34, step 0.00061429) it is
F(31) = **0.996**.
⇒ `still_unreported_fraction` **0.181 / 0.029 / 0.010 / 0.004** and `late_report_fraction`
**0.500 / 0.152 / 0.019 / 0.006**.
Identity on the median scenario: 0.500 + 0.152 + 0.019 + 0.006 + 0.004 = **0.681** ✓

**Death delay curve adopted.** Deaths are dated by date of death and split **40.0% facility / 60.0%
community** (week 43: 96 treatment-centre deaths and 144 community deaths of 240; WHO's week to 18 October
61.1% community). A facility death is a death in an already-confirmed patient and enters the same day's
bulletin (F(0) ≈ 0.86); a community death requires a post-mortem swab and a result (F(0) ≈ 0.26,
F(1) ≈ 0.60, F(2) ≈ 0.82). Blending at 0.40/0.60: F(0)=0.500, F(1)=0.732, F(2)=0.876, F(3)=0.927,
F(4)=0.952, F(5)=0.965, F(6)=0.973 ⇒ same-week share = 5.925/7 = **0.846**, trimmed to **0.818** for
Ituri's **28.6% unswabbed bodies and 58.6–71.8% burial coverage**, Haut-Uélé's two resistance-blocked
burials of 22 October, Tshopo's nine unswabbed bodies of 20 October and North Kivu's **50 burials carried
over on 24 October** ⇒ `unreported_this_week` = **0.182**.
The cohort's cumulative reported shares are then **0.818 (week end), 0.962 (+1), 0.982 (+2), 0.991 (+3),
0.995 (+4)** ⇒ `still_unreported_fraction` **0.038 / 0.018 / 0.009 / 0.005** and `late_report_fraction`
**0.144 / 0.020 / 0.009 / 0.004**.
Identity: 0.144 + 0.020 + 0.009 + 0.004 + 0.005 = **0.182** ✓

**Why deaths are much less truncated than cases, and why the gap widened very slightly:** the death cohort
is indexed by an event that is itself the detection trigger for three fifths of it and that occurs inside a
treatment centre for the other two fifths, whereas the case cohort is indexed by an event (onset) that
precedes every step of the detection cascade. The gap **widened** this round — cases improved 0.700 → 0.681
while deaths worsened 0.180 → 0.182 — because the case-side pipeline (transfers, sampling ratio) recovered
while the death-side post-mortem step deteriorated in three of the five reporting provinces.

**Intervals.** Quantiles are built from 19 scenarios indexed by the delay-curve speed (median 3.2 days at
the fast end, 7.0 days at the slow end) with a second, orthogonal driver for tail shape — fast laboratory
catch-up (evidenced by the **0.98** samples-to-suspects ratio and the >4 700/day spare laboratory capacity)
against a dragged backlog (evidenced by **North Kivu's 972 carried-over alerts and 81.8% investigation rate
on 23 October**, the fall to **four reporting provinces** on 24 October, Ituri's **28.6% unswabbed bodies**
and the missing 25 October bulletin). Because the map from scenario to *incremental* `late_report_fraction`
is non-monotone (a slower curve both delays and flattens the arrivals), the identities hold exactly on each
scenario but only approximately at the quantile level, as the specification allows.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
0.352 ≥ 0.148 ≥ 0.064 ≥ 0.030; cases median 0.181 ≥ 0.029 ≥ 0.010 ≥ 0.004; cases lo90
0.090 ≥ 0.005 ≥ 0.001 ≥ 0.000; deaths hi90 0.126 ≥ 0.086 ≥ 0.050 ≥ 0.030; deaths median
0.038 ≥ 0.018 ≥ 0.009 ≥ 0.005; deaths lo90 0.012 ≥ 0.004 ≥ 0.002 ≥ 0.001) and never exceeds
`unreported_this_week` at the same level. All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
   as the Numbers file: each of the 19 leg quantiles is converted to a weekly rate — at `+1` by the
   proportional bridge factor 0.8746 (cases) / 0.8679 (deaths), at `+2..+4` directly, the backfill
   allowance being zero — and the mass in each level band is summed, so every path is classified, not the
   median (§4 shows the full `+1…+4` case arithmetic and the `+1` and `+2` death arithmetic). The median
   path's weekly ratios (1.0372, 1.0279, 1.0213, 1.0095; Rt ≈ 1.05) sit **inside the `continued_trend` band
   [1.00, 1.05) at every horizon but close to its ceiling**, which is exactly why `reacceleration` carries
   the most mass for cases (0.31–0.40) while `continued_trend` stays at 0.20–0.26. **Changed from last
   round:** W(0) moves 486 → **484** with one nowcast day instead of none; the `continued_trend` band moves
   from [0.93, 0.99) to **[1.00, 1.05)** — across unity — because the measured trend changed sign; the
   sustainment qualifier now moves mass between **adjacent** ρ-bands; and the death-side spike-reversion
   moves (0.07/0.05/0.03 from `peak_decline` to `plateau` at `+2/+3/+4`) are new, justified by the
   specification's explicit "up-then-down ⇒ plateau" rule applied to a one-week spike.
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   25 October – 22 November**, at the §6 pair (cases 0.600, deaths 0.725). The assumption is stronger than
   last round's in one respect — the case-side pipeline indicators (sampling ratio 0.98, transfers 55%,
   contact follow-up 87–89%) have all stabilised at better levels rather than oscillating — and weaker in
   another: **reporting coverage is degrading** (four of eight provinces transmitting on 24 October), which
   is a mechanism for the *reported* series to fall without incidence falling. Both directions are carried
   in the bands: mechanism (i) of §3.7 (the cleared sampling backlog printing in weeks 44–45) is the upper
   tail, mechanism (iii) (reporting failure) the lower. The reported death-to-case relationship is kept
   consistent with the *different* ascertainment of the two metrics: the implied true CFR is **40.208%**
   and the reported CFR is exactly 0.40208 × (0.725/0.600) = **48.585%**; the forecast cumulative CFR at
   `+4` is **49.517%**, which would require the ascertainment ratio to drift from 1.208333 to
   0.49517/0.40208 = **1.231527**, i.e. **+1.9%** — and I explicitly do **not** attribute that to an
   ascertainment change. It is the arithmetic of a *flat* death level (276–280/week) sitting on top of a
   *rising* case level (502–532/week) while the cumulative stock still carries the higher historical CFR:
   the cumulative ratio rises because the recent weekly ratio (0.53) exceeds the cumulative one (0.486).
   The death bands are held wider than the case bands at every horizon and, for the first time in this
   series, **skewed upward** (σ_up > σ_down), reflecting the §3.4 scoring record rather than the level of
   detection.
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
   arrive (case `underreporting_rate` 0.400, deaths 0.275), §7 the delay among reports that do (case
   `unreported_this_week` 0.681 of the eventually-reported cohort, deaths 0.182). The implied share of the
   **cohort's true** cases reported by `+k` is `reporting_rate × (1 − still_unreported_+k)`:
   cases **0.191 (week end) → 0.491 (+1) → 0.583 (+2) → 0.594 (+3) → 0.598 (+4)**, converging on the
   permanent 0.600; deaths **0.593 → 0.697 → 0.712 → 0.718 → 0.721**, converging on 0.725. Both are
   plausible: roughly one in five of the week's true infections is laboratory-confirmed inside the week
   itself, rising to about 49% within a further week and 60% within a month, while **59% of the week's true
   deaths are confirmed within the week** because three fifths of confirmed deaths are detected *at* death
   and the facility fifths are same-day. `still_unreported_+4` is a small residual (0.004 cases, 0.005
   deaths) and the permanent loss lives entirely in §6 — the two files do not overlap.
4. **Late reporting ↔ numbers.** The DRC series is indexed by **confirmation date** — §2.1 check 2 shows
   five of six daily increments equal that day's laboratory positives exactly — so the onset-to-confirmation
   delay of §7 is already embedded in the observed weekly confirmations; §7's backfill adds **nothing** to
   §3.1's counts beyond the retrospective allowance, which is **zero** this round after the first observed
   correction in eleven weeks turned out to be **negative** (§2.1 check 5). Two concrete consistency points.
   First, **the one day of overlap is handled explicitly**: the §7 cohort (19–25 October) and the §3.1 `+1`
   leg (25 October – 1 November) share the single day **25 October**, which is the nowcast Sunday; it is
   counted once, in the `+1` leg, and the §7 cohort is indexed by *onset/death date* not confirmation date,
   so there is no double count of reports. Second, **the recent move is read through §7's lag**: with a
   median onset-to-confirmation delay of about 4.5 days, week 43's confirmations reflect onsets centred
   around **14–20 October**, so the flat case week and the +27% death week are evidence about mid-October
   transmission and mortality, and the most recent onsets — including whatever is behind the Aru cluster
   and the Yakoma/Bosobolo investigations — are still largely unconfirmed. That lag is an independent reason
   the median case path rises rather than extrapolating the flat headline, and an independent reason the
   death path is held at the new high rather than reverting to the 0.48 four-week ratio.
5. **Spillover ↔ the rest.** Same anchor (2026-10-24), same horizons, same hotspot reads. The five
   deliverables agree on *where* the epidemic is: **Ituri declining per test but deteriorating clinically**
   (≈251/week, positivity 17.82% → 14.69% on an 18.6% larger base, 28 of 36 zones, occupancy 42.5% → 49.2%
   with critically ill 57 → 64, 28.6% of bodies unswabbed, contact follow-up 92–94%, **Mandima +148.3% and
   Mambasa +275.0%**, **Aru 12 → 23 in six days**, **Tchomia reactivated**), **North Kivu accelerating and
   saturated** (≈203/week, positivity 11.73% → 12.90%, **+22.6% over 21 days**, Mabalako +113.6%, Oicha
   +64.7%, Beni +22.8%, **29% of patients outside centres**, **972 alerts carried over**, contact follow-up
   82.4%, IPC 36–49%, CFR 56.1%, **Mutwanga active 10-24**, Goma silent 21 days), **Haut-Uélé flat but
   resisted** (24/week, WHO −1.2%, burials blocked at Boma Mangbetu and Legu, **Dungu silent 36 days**),
   **Tshopo collapsing in cases but with deaths +42.9%** (5/week, four cases refusing hospitalisation),
   **Bas-Uélé quiet but revised up to 4/11 zones**, and **Nord-Ubangi at 3 cases with investigation
   extending to Yakoma and Bosobolo**. Those reads map one-to-one onto the spillover moves: **Uganda
   0.300 → 0.345** and **South Sudan 0.195 → 0.215** (the Aru cluster, which abuts both, plus Mutwanga and
   Tchomia and North Kivu's acceleration, against 125 Uganda case-free days and Dungu's 36-day silence),
   **CAR 0.165 → 0.175** (Nord-Ubangi's spread of investigation to the Ubangi-facing Yakoma, Bas-Uélé's
   upward zone revision), **RoC 0.110 → 0.100** (Tshopo's case collapse, the one reduction),
   **Rwanda 0.085 → 0.090** and **Burundi 0.044 → 0.050** (North Kivu's southward breadth; the unswabbed
   corpses repatriated from Burundi at Kavimvira), Tanzania/Zambia/Angola essentially unchanged. The net
   effect is a transfer of spillover weight **back from the northern/riverine frontier to the eastern one**
   — exactly what §3.5's component model does inside DRC, where North Kivu now carries the only clearly
   rising multiplier and Ituri's Uganda-facing zones are the exception to its decline.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a neighbour, so
   its re-introduction hazard is counted exactly once and the "Uganda ≤ DRC" reporting-rate constraint
   cannot be violated (§6). **Kenya, though `active` and Priority 1A, emits no row in any file** because it
   has no land border with DRC; it enters only as evidence about the Tshopo/Kisangani export route.
7. **Shared frame propagated everywhere.** `forecast_date` **2026-10-27**, `anchor_date` **2026-10-24**,
   `days_from_anchor` **8 / 15 / 22 / 29** and `horizon_date` **2026-11-01 / 2026-11-08 / 2026-11-15 /
   2026-11-22** are byte-identical in `numbers`, `turning_points` and `spread`; `underreporting` carries the
   same `anchor_date` with no horizon; `future_underreporting` carries the same `anchor_date` plus
   `current_week_ending` **2026-10-25** and `horizon_week_ending` equal to the same four Sundays. The
   nowcast W(0) = **484 / 281** of §3.1 is used identically in §3.5 (path construction), §4 (regime
   thresholds 459.8/484.0/508.2 and 266.95/281.0/297.86 etc.), §6 (post-mortem and community-death shares)
   and §7 (cohort arithmetic), and the Sunday component (72/42) is used identically in the `+1` leg and in
   the `+1` bridge factors.
8. **Interventions assessed, not assumed — and no pharmaceutical effect is credited.** There is **no
   licensed BDBV vaccine**; licensed ERVEBO is licensed only for Zaire ebolavirus and is being used
   compassionately for front-line providers. Coverage expanded again this round — **Ituri cumulative 1 613
   by 23 October**, **North Kivu/Beni 600 of a 7 105 provincial target (8.4%) with all received doses
   administered** — but the Ituri programme was **suspended around 19–20 October pending research-committee
   validation** before resuming at Bunia and Mongbwalu, so even the operational continuity is interrupted;
   it is **not credited** with any effect on the median path, the regime probabilities, the spillover
   dampening or the underreporting nowcast. On therapeutics, **PARTNERS, EBO-PEP and Oracle continued
   through 23 October with no result reported** and a **TUMAINI trial launch was planned for 23 October**,
   so no mortality or transmission effect is credited; the death:case path (0.550 → 0.526) is set entirely
   from the observed weekly series and the provincial incremental ratios. **The interventions the evidence
   does support within the window are non-pharmaceutical, and they are credited in both directions**: the
   measured recovery of case-finding (samples-to-suspects 0.82 → 0.98, transfers 50% → 55%, contact
   follow-up 79.7% → 87–89%) is why §6 **raises** the case reporting rate to 0.600 and why §7 accelerates
   the delay curve; North Kivu's **complete post-mortem swabbing** is why §6 nudges the death rate up
   despite Ituri's worsening; and conversely **North Kivu's 972 carried-over alerts, 82.4% contact
   follow-up, 29% out-of-centre patients and 36–49% IPC scores**, **Ituri's 28.6% unswabbed bodies and
   30–39% screening refusals**, the **fall to four reporting provinces**, the **non-functional Avakubi
   crossing** and WHO's **escalating insecurity and restricted access** are why the median case path turns
   positive, why they populate the upper tail of §3.7 and the `reacceleration` mass of §4, and why the
   death ratio is held at 0.53–0.55 rather than reverting to its 0.48 four-week mean.

## 9. Self-check

* **Row counts:** numbers **16** (2 metrics × 2 types × 4 horizons); turning_points **40** (2 × 5 × 4);
  spread **80** (10 entities × 2 events × 4 horizons); underreporting **6** (3 quantities × 2 metrics);
  future_underreporting **18** (9 per metric).
* **Headers** match the specification exactly in all five files, including the full 19-quantile ladder
  `lo90…hi90` in `numbers`, `underreporting` and `future_underreporting`.
* **Interval ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row in all
  three interval-bearing files.
* **Numbers:** cumulative = anchor + running Σ new (9 964 + 574 + 516 + 527 + 532 = **12 113** ✓;
  4 841 + 318 + 279 + 280 + 280 = **5 998** ✓); **`+1` cumulative = anchor + `+1` new at every quantile**
  (cases lo90 9 964 + 423 = 10 387 ✓, hi90 9 964 + 794 = 10 758 ✓; deaths lo90 4 841 + 225 = 5 066 ✓,
  hi90 4 841 + 487 = 5 328 ✓); every cumulative quantile ≥ the anchor and non-decreasing across horizons at
  all 19 levels (cases lo90 10 387 < 10 703 < 10 988 < 11 249; hi90 10 758 < 11 581 < 12 517 < 13 544;
  deaths lo90 5 066 < 5 231 < 5 379 < 5 514; hi90 5 328 < 5 833 < 6 402 < 7 025); all values non-negative
  integers; implied cumulative CFR 49.02–51.87% at matching quantile pairs at `+4`, all above the observed
  48.585% as the median path requires and all below North Kivu's 56.1%.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all eight
  metric-horizon cells (cases 0.26+0.23+0.18+0.33; 0.20+0.17+0.23+0.40; 0.22+0.23+0.19+0.36;
  0.23+0.29+0.17+0.31; deaths 0.25+0.31+0.22+0.22; 0.15+0.28+0.27+0.30; 0.17+0.33+0.24+0.26;
  0.18+0.37+0.23+0.22); `continued_trend + any_substantial_change = 1` and `any_substantial_change =
  plateau + peak_decline + reacceleration` exactly at all eight cells; each metric's regimes are read from
  its own series and its own leg ladder; no 0.00 or 1.00; the series are point-in-time and non-monotone.
* **Spillover:** all 20 series non-decreasing across `+1..+4`; `local ≤ imported` for every neighbour and
  for `ANY_NEIGHBOUR` at every horizon; `max p_i ≤ ANY ≤ min(1, Σ p_i)` at all four horizons for both
  events (+4 imported 0.345 ≤ 0.685 ≤ 1.000; +4 local 0.138 ≤ 0.323 ≤ 0.373; +1 imported
  0.069 ≤ 0.188 ≤ 0.204; +1 local 0.022 ≤ 0.059 ≤ 0.060); all probabilities interior (0.001–0.685); the
  neighbour set is exactly the nine mandated land-border countries plus `ANY_NEIGHBOUR`, with Kenya
  explicitly excluded and the reason documented.
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile with the legs correctly **mirrored** (1/0.788 = 1.27 is the *lo90* of
  the case factor, 1/0.392 = 2.55 the *hi90*; 1/0.895 = 1.12 and 1/0.545 = 1.83 for deaths); rates to 3 dp,
  factors to 2 dp; deaths ≥ cases on `reporting_rate` at every quantile, as the detection-at-death logic
  requires; Uganda emits no row and the reason is documented.
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly on the
  median scenario for both metrics (0.500+0.152+0.019+0.006+0.004 = 0.681;
  0.144+0.020+0.009+0.004+0.005 = 0.182); `still_unreported` non-increasing in *k* at every quantile level
  and ≤ `unreported_this_week` at the same level; all fractions in [0, 1] to 3 dp; the identities are exact
  on every scenario and approximate at the quantile level, as specified.
* **Every current-outbreak figure above traces to one of the files listed in §1**; the reconciliation checks
  of §2.1 close to the unit on five of six days and the sixth is identified, quantified (−10 cases,
  −1 death on 21 October) and used to change a model parameter (the backfill allowance); external
  validation is restored by the AfroWHO consolidation with data of 19 October, whose cumulative totals match
  the daily file exactly; no external or remembered outbreak numbers are used anywhere; and the safety
  boundary of §1 is observed throughout — only population-level surveillance quantities and published
  high-level epidemiological findings appear, with no operational biological, laboratory, diagnostic,
  clinical or protocol detail retrieved, restated or reconstructed.
