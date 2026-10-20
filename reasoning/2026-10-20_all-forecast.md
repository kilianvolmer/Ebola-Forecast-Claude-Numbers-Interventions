# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-10-20

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
`forecasts/all/*/2026-10-13.csv` and `reasoning/2026-10-13_all-forecast.md` are the previous round and
are **scored** (§3.4), not copied.

**Headline this round — the decline is over; the reported curve has been flat for three weeks and the
outbreak has reached an eighth province.** Weeks 40, 41 and 42 closed at **487 / 463 / 486 confirmed
cases** and **224 / 233 / 221 confirmed deaths**. Last round's median path assumed a shallow decline from
a week-41 nowcast of 428; the realised week 41 was **463** and week 42 **486**, so the prior's `+1` leg
landed at about the **85th percentile** for cases and the **76th** for deaths. The three-week log-linear
fit is **−0.1%/week** (fitted level 478), the six-week fit **−1.8%/week**, the four-week fit **+6.9%/week**;
Rt proxies now span **0.93–1.18 centred ≈1.02**, against 0.75–1.12 centred 0.90 last round. The one
mitigating read is the testing base: samples analysed rose **2 916 → 3 147 (+7.9%)** while positives rose
only **+5.0%**, so national positivity fell **15.88% → 15.44%** and pooled Ituri+North Kivu positivity
**16.52% → 15.80% (−4.4%)** — i.e. the week-on-week *rise* in reported cases is mostly testing volume,
and underlying incidence is flat to very slightly down. The adopted median path is therefore a **very
shallow decline of about −1.6%/week** (**479 / 471 / 463 / 455**, Rt ≈ 0.97), a deliberate step up from
last round's −2%/week off a much lower base. The second headline is **geography**: INSP sitrep N°155
declares **Nord-Ubangi newly affected on 16 October** (Wapinda health zone, 2 confirmed cases including
1 community death), the **eighth** affected province, taking the country to **66 of 178 health zones
(37.1%)** — a province on the Ubangi facing the **Central African Republic**, whose +4 importation
probability rises **0.120 → 0.165**. Uganda's falls **0.360 → 0.300** because the dated 2–3 October
Kampala/Entebbe transit exposure has now run out its incubation window without producing a case.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-10-18**. New rows since last round: 10-11 **9 066 / 4 381**, 10-12 **9 144 / 4 410**, 10-13 **9 212 / 4 441**, 10-14 **9 277 / 4 478**, 10-15 **9 348 / 4 510**, 10-16 **9 415 / 4 536**, 10-17 **9 455 / 4 561**, 10-18 **9 552 / 4 602** (recoveries 2 550, isolation 937). **Eight consecutive complete days — no gaps and no blank values this round**, the first such run since July. Both cumulative series strictly monotone. Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** ⇒ **119 case-free days** at the anchor (9 d of June + 31 Jul + 31 Aug + 30 Sep + 18 Oct) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots (2026-07-21, 2026-07-28): 20 confirmed, 2 deaths, **15 imported + 5 local**, 831/831 contacts completed, 0 active, **3 525 persons tested**. The only data-anchored local:imported ratio in the spillover file |
| `data/spread-summaries/screened_reports.json` (l. 1487-1546) | Report inventory: INSP dailies for data dates **10-07…10-10 (screened 10-12), 10-11 and 10-12 (screened 10-15), 10-13 (10-16), 10-14 (10-17), 10-15 (10-18), 10-16 (10-19), 10-17 and 10-18 (both screened 10-20)**. **The newest AfroWHO weekly is still the one with data of 2026-10-04 (screened 10-09)** — no new WHO consolidation this round, so WHO's 21-day comparison is stale by two weeks |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 1025-1033: **active**, last confirmed case **2026-10-18**, **66 of 178 affected health zones (37.1%)** and 246 of 3 104 health areas (7.9%) across **eight** provinces; Ituri **72.9%** of cumulative cases but North Kivu had the larger share of the day's confirmations on 18 October). Province records: **Ituri (l. 2053-2061, 10-18, 6 960 cases / 3 217 deaths, CFR 46.2%, 28 of 36 zones = 77.8%)**, **North Kivu (l. 6237-6245, 10-18, 2 084 / 1 176, CFR 56.4%, 17 of 34 zones = 50.0%)**, Haut-Uélé (10-18), Tshopo (10-17), Bas-Uélé (**10-09**), Sud-Ubangi (**09-22**), **Nord-Ubangi (l. 21838-21846, first and last case 2026-10-16, Wapinda health zone, 2 confirmed cases / 1 confirmed death, 1 of 11 zones, "the province was reached through Wapinda health zone, which borders Bas-Uélé Province"; the report does not state how the disease reached there)**, South Kivu (`ended`, 05-29). **Uganda `ended` (last case 2026-06-21)**; **Kenya `active` (single case, 2026-10-03)**; France `ended`, Germany medevac. **No record exists for any other neighbour.** Health zones on the Uganda/South-Sudan axis: **Aru (Ituri) 10-18, 12 cumulative cases / 6 deaths**, Mutwanga (Kasindi–Bwera) 10-14, Logo 10-05, Adja 10-06, Mahagi `ended`, Tchomia 09-23. North Kivu corridor: Beni, Butembo, Katwa, Oicha, Mabalako, Manguredjipa, Musienene, Biena, Vuhovi, Mangala all **10-18**; Lubero 10-16, Kyondo 10-16, Kayna 10-02; Goma `ended`. Haut-Uélé: Wamba 10-18, Pawa 10-18, Isiro 10-18, Boma Mangbetu 10-16, Rungu 10-11, **Dungu (South-Sudan-facing) still 2026-09-18**. Tshopo: Makiso-Kisangani 10-17, Kabondo 10-17, Mangobo 10-08, Bafwasende 10-15. Bas-Uélé: Ganga 10-09, Dakwa 10-08, Viadana 09-26 |
| `data/npi-summaries/npi_summary.json` | **Provincial laboratory record (l. 3826)** — daily samples analysed and positives, nationally and by province, through **18 October**: the artifact-separation evidence of §3.2 and the exact reconstruction of every daily increment (§2.1). **Alert record (l. 903)** — daily alerts, verification, validated suspects, investigation and transfers through 17 October; WHO's week to 4 October (17 005 alerts, 2 429/day, 52.4% of investigated suspects isolated). Bas-Uélé burial record (l. 22660) |
| `data/context-summaries/context_summary.json` | Contact-follow-up record (l. 5731: **81.0% (10 Oct), 79.5, 77.6, 81.8, 78.0, 79.2, 79.1, 80.0% (17 Oct)**, never above the 95% threshold; North Kivu lowest at 71.8%; Ituri 74.4–82.3%; **Bunia collapsed to 24.9% (906 of 3 635) on 16 October**); surveillance-gap record (l. 7981: Ituri's uninvestigated validated suspects **26 (12 Oct), 7 (13 Oct), 16 (15 Oct), 16 (16 Oct), 8 (17 Oct), 6 (18 Oct)**, the only such gap nationally, with the province's own alert/investigation/transfer counts); mortality record (l. 25696: **22 of the 37 confirmed deaths of 14 October (59.5%) were community deaths ascertained by post-mortem swab**; WHO's week to 4 October — weekly deaths rose 16.7% to 224, community deaths 123 → 150 (+22.0%), facility deaths 69 → 74, community share **64.1% → 67.0%**); burial record (l. 15908: **Ituri 11–18 October — 55 of 68 burials (80.9%), 80 of 113 (70.8%), 79 of 113 (69.9%), 61 of 94 (64.9%), 64 of 102 (62.7%), 59 of 99 (59.6%), 74 of 89 (83.1%), 44 of 76 (57.9%)**, with **21 of 90 (23.3%), 17 of 92 (18.5%), 14 of 79 (17.7%) and 16 of 67 (23.9%) bodies unswabbed** on 15–18 October; **North Kivu performed all 39 of its alerts on 13 October but only 62 of 107 (57.9%) on 15 October and 60 of 104 (57.7%) on 16 October with 44–47 burials carried over daily — yet 57, 59, 58 and 55 bodies swabbed "without sampling failure" on 15–18 October**); Ituri resistance record (l. 14575: 32 swabbing failures on 13 October attributed to resistance at Bambu, Nia-Nia, Tchomia, Mangala, Mandima; eight recorded resistances at Mandima on 11 October); isolation record (l. 13956: **Ituri 33.2% (11 Oct) → 36.0 → 34.0 → 40.0 → 37.0 → 37.0 → 38 → 41% (18 Oct) with critically ill rising 30 → 59**; **North Kivu 88.2% on 11 October and 97.0% on the confirmed side on 12 October**; Haut-Uélé 25–27%, Tshopo 36–58% with confirmed beds 92.9% full on 15 October); health-worker record (l. 672: **270 infected health workers at 1 October (266 DRC, 4 Uganda)**; two of North Kivu's 27 confirmations of 12 October were front-line workers; **15 of 26 North Kivu front-line workers assessed on 15 October (57.7%) classified at high exposure risk**; a front-line worker infected at Buta, another in Tshopo); points-of-entry records (l. 17339: **265 075–289 038 travellers/day on 13–18 October, 97.8–98.3% screened**; l. 10492: transfers refused at Ituri's crossings on 13, 17 and 18 October, only half of point-of-entry suspects transferred); IPC record (l. 2454: **no infection-prevention or hygiene kit supplied anywhere in Ituri on 13–14 October**, weak ECUMER coverage, no transport in Kilo, Nia-Nia, Mandima, Damas, Mambasa, Fataki); l. 9854 (no household kit on 17 or 18 October; consumable rupture at Ituri's points of control); ambulance record (l. 12444: Ituri reporting 12–18 of 33 ambulances, **Bas-Uélé still with no ambulance at all**); risk-assessment record (l. 11441: **WHO's assessment as of 4 October — risk of further spread very high within DRC, high for neighbouring countries sharing land borders, low elsewhere; outbreak "has now extended to Kenya, the fourth country affected after Uganda and France"; "remains uncontrolled despite expanded response capacity"**); readiness record (l. 6893: the **4 October** recategorisation — DRC and Kenya Priority 1A; Uganda, CAR, South Sudan, RoC, Burundi, Rwanda 1B; Angola, Ethiopia, Tanzania, Zambia Priority 2; ten of eleven high-priority countries with repeat readiness assessments, average **61% against 55%**); cross-border record (l. 22516, 35072: INSP's standing key message to **reinforce preparedness in the "Fluvial Corridor" and surrounding areas notably Sud-Ubangi** and to **pursue cross-border surveillance with South Sudan**) |
| `data/pharma-summaries/pharma_summary.json` | Case-management record (l. 2340: Ituri admissions/exits daily to 18 October — **104 new admissions against 68 exits on 18 October, 429 hospitalised, occupancy 41%**; Haut-Uélé 44 patients for 169 beds, 26.0%); blood-supply record (l. 4022: Ituri blood stock **16 bags (15 Oct) → risk of stock-out (16 Oct) → 6 bags, imminent stock-out (17 Oct) → 100 bags received from CNTS Kinshasa, stock 103 (18 Oct)**); PARTNERS record (l. 4861: trial **continuing** in Ituri through 18 October, **no result reported**); EBO-PEP record (l. 5148: **continuing**, no result); Tshopo therapeutics record (l. 6824: **45 confirmed cases having received experimental treatment (3 MBP134, 42 remdesivir) and 481 persons post-exposure prophylaxis as of 18 October**, no outcome reported); ERVEBO records (l. 7235-7238: **frontline vaccination officially launched in North Kivu at HGR Beni on 16 October**, provincial target **36 070** front-line providers in 15 health zones, **322 vaccinated in Beni by 18 October (4.5% of the Beni sub-target)**; l. 7668-7671: **Ituri cumulative 1 260 front-line providers vaccinated by 17 October** with 26 non-serious and 2 serious adverse events notified; **Haut-Uélé 589 (Isiro 470, Pawa 80, Wamba 39)**; **Bas-Uélé received 500 additional doses, cumulative 1 500 of a 13 202 target (11.4%)**, the earlier stock-out resolved); Bas-Uélé capacity record (l. 7109: **still no standards-compliant CTE (under construction at HGR Buta) and no ambulance** on every day 13–18 October) |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-10-13.csv`, `reasoning/2026-10-13_all-forecast.md` | The previous round: scored in §3.4 and §8 |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-10-20** (pipeline runtime contract, a Tuesday). Information cutoff = everything
  committed in the repository at that date; the newest items are the INSP dailies for data dates
  **17 and 18 October**, both screened **20 October**.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya is `active` with one imported case but has no land border with DRC and
  therefore emits no row**; it enters only as evidence (§5).
* `anchor_date` = **2026-10-18** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases or deaths. `anchor` = **9 552 cumulative confirmed cases** and
  **4 602 confirmed deaths**. This verifies the runtime contract's stated values exactly.
  Crude CFR 4 602/9 552 = **48.178%** (48.296% at 10-10 — easing slightly).
  Recoveries **2 550** ⇒ known-outcome CFR 4 602/(4 602 + 2 550) = 4 602/7 152 = **64.345%**.
  Provincial CFR at 18 October: **Ituri 3 217/6 960 = 46.22%**, **North Kivu 1 176/2 084 = 56.43%**.
* **The anchor is a Sunday**, so all four legs are clean 7-day weeks — there is no bridging fraction and,
  for the first time in this forecast series, **no nowcast component in W(0)**. 7 + 7 + 7 + 7 = **28** ✓
* Horizons = the first four Sundays strictly after 2026-10-20, `days_from_anchor` counted from 10-18:
  **+1 2026-10-25 (7 d), +2 2026-11-01 (14 d), +3 2026-11-08 (21 d), +4 2026-11-15 (28 d)**.
* `current_week_ending` = **2026-10-18**, the latest Sunday on or before the forecast date (10-18 Sun;
  10-19 Mon; **10-20 Tue** ✓) — **equal to `anchor_date` this round**. Its horizons `+k` = 10-18 + 7k =
  **10-25 / 11-01 / 11-08 / 11-15** = the same four dates as `horizon_date` ✓.
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.
  **Kenya**, Ethiopia, France and Germany are excluded: none has a land border with DRC.

### 2.1 Data-quality checks this round — four, all exact

1. **Monotonicity.** Cases 8 978 → 9 066 → 9 144 → 9 212 → 9 277 → 9 348 → 9 415 → 9 455 → 9 552; deaths
   4 336 → 4 381 → 4 410 → 4 441 → 4 478 → 4 510 → 4 536 → 4 561 → 4 602. Strictly increasing every day ✓
2. **Every daily increment reconciles against the laboratory record** (`npi_summary.json` l. 3826,
   national samples analysed / positives):
   10-11 423/**88** → 9 066 − 8 978 = **88** ✓; 10-12 419/**79** → 9 144 − 9 066 = **78** (one re-sample);
   10-13 394/**68** → **68** ✓; 10-14 506/**65** → **65** ✓; 10-15 462/**71** → **71** ✓;
   10-16 (no national line; Ituri 155/**44**, North Kivu 239/**14**, Haut-Uélé 28/**7** = 65, **plus the
   2 Nord-Ubangi cases of that day = 67**) → 9 415 − 9 348 = **67** ✓; 10-17 411/**40** → **40** ✓;
   10-18 500/**97** → 9 552 − 9 455 = **97** ✓.
   The Nord-Ubangi residual closes the one day that did not match on provincial sums alone — independent
   confirmation that the new province's two cases are inside the national series.
3. **Provincial closure.** Ituri 6 639 (10-10) → **6 960** (10-18) = +321 against laboratory positives
   56+40+41+31+41+44+27+42 = **322** (one re-sample); North Kivu 1 883 → **2 084** = +201 against
   28+27+25+28+22+14+9+48 = **201** ✓ exactly. Week-42 provincial sum
   265 (Ituri) + 173 (NK) + 32 (Haut-Uélé) + 14 (Tshopo) + 0 (Bas-Uélé) + 2 (Nord-Ubangi) = **486** ✓
   = 9 552 − 9 066.
4. **Zero retrospective case additions, for the ninth and tenth consecutive week.** Week 41
   (10-05…10-11) = 9 066 − 8 603 = **463** = 245+182+24+9+3 (Ituri/NK/Haut-Uélé/Tshopo/Bas-Uélé) ✓.
   Week 42 = **486** as above. The retrospective-backfill allowance is therefore cut from +4 to
   **+2 cases/week** and **+1 death/week** (§3.5).
   *Caveat recorded:* no new AfroWHO consolidation exists since data date 4 October, so there is **no
   independent external validation of weeks 41 and 42** — the only cross-check is the laboratory record,
   which is the same INSP source. This is carried as extra upper-tail weight on a future reconciliation.

## 3. Numbers (`forecasts/all/numbers/2026-10-20.csv`)

### 3.1 Weekly (Sunday) series — W(0) is fully observed

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 08-30 | 35 | 6 100 | 2 950 | 516 | 270 | 0.523 |
| 09-06 | 36 | 6 686 | 3 226 | 586 | 276 | 0.471 |
| 09-13 | 37 | 7 258 | 3 510 | 572 | 284 | 0.497 |
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| 09-27 | 39 | 8 116 | 3 924 | 383 | 192 | 0.501 |
| 10-04 | 40 | 8 603 | 4 148 | 487 | 224 | 0.460 |
| 10-11 | 41 | 9 066 | 4 381 | **463** | **233** | 0.503 |
| **10-18** | **42** | **9 552** | **4 602** | **486** | **221** | **0.455** |

Daily new cases 10-12…10-18: **78, 68, 65, 71, 67, 40, 97**. Daily new deaths: **29, 31, 37, 32, 26,
25, 41**. (The 10-11 Sunday, which last round had to nowcast at 53/31, was in fact **88/45**.)

**W(0) = 486 cases / 221 deaths, entirely observed.** No Sunday nowcast, no missing day, no blank value.

**Provincial decomposition** (laboratory positives, `npi_summary.json` l. 3826; cross-checked against the
provincial cumulative totals in `spread_summary.json`, §2.1 check 3):

| Province | wk 39 | wk 40 | wk 41 | wk 42 | wk42/wk41 |
|---|---|---|---|---|---|
| Ituri | 235 | 268 | 245 | **265** | 1.082 |
| North Kivu | 116 | 188 | 182 | **173** | 0.951 |
| Haut-Uélé | — | — | 24 | **32** | 1.333 |
| Tshopo | — | — | 9 | **14** | 1.556 |
| Bas-Uélé | — | — | 3 | **0** | 0 |
| Nord-Ubangi | — | — | 0 | **2** | new |
| **Total** | **383** | **487** | **463** | **486** | **1.050** |

### 3.2 Artifact separation — the week-42 rise is mostly testing volume

Both weeks are complete Monday-to-Sunday weeks, so no matched-window construction is needed.

* **National:** samples analysed **2 916 → 3 147 (+7.92%)**; positives **463 → 486 (+4.97%)**;
  positivity **15.88% → 15.44% (−2.77%)**.
  (wk41 = 311+523+393+390+431+445+423 = 2 916; wk42 = 419+394+506+462+455+411+500 = 3 147.)
* **Ituri:** samples **1 336 → 1 459 (+9.21%)**; positives **245 → 265 (+8.16%)**; positivity
  **18.34% → 18.16%** — essentially unchanged yield on a 9% larger base, i.e. Ituri's +8% week is
  **almost entirely sampling volume**, not demonstrated growth.
* **North Kivu:** samples **1 249 → 1 313 (+5.12%)**; positives **182 → 173 (−4.95%)**; positivity
  **14.57% → 13.18% (−9.5%)** — a genuine per-test decline, the second consecutive week.
* **Haut-Uélé:** samples **141 → 189 (+34%)**; positives **24 → 32 (+33%)**; positivity ~17% flat — real
  growth tracking a real increase in testing.
* **Pooled Ituri + North Kivu** (95% of national cases): samples **2 585 → 2 772 (+7.23%)**; positives
  **427 → 438 (+2.58%)**; positivity **16.52% → 15.80% (−4.4%)**.

**Reading.** On a 7% larger sample base the two main provinces found only 2.6% more cases. Underlying
incidence is **flat to about −4%/week**; the +5.0% printed nationally is the testing base growing faster
than the epidemic. Two asymmetries matter and are carried into the tails:
* **The alert pipeline has outgrown the sampling pipeline.** Validated suspected cases ran **522, 513,
  612, 545, 530** on 12–16 October against samples analysed **419, 394, 506, 462, 455** — a ratio of
  **2 236/2 722 = 0.82**, against week 41's **2 916/2 885 = 1.011**. Roughly one validated suspect in five
  is not being sampled on the day. If sampling catches up, reported counts rise without any change in
  incidence (upper tail).
* **Symmetrically, the testing surge cannot continue.** A reversion of samples to ~2 600/week at an
  unchanged yield would print ~400 cases/week with no change in transmission (lower tail).

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **486**:
* 1-week: 486/463 = **1.049676** → r = ln(1.049676)/7 = 0.0484856/7 = **+0.00692651/day**; doubling time
  0.6931/0.0069265 = **100.1 d**.
* 2-week (vs wk40's 487): (486/487)^(1/2) = **0.998973** → r = **−0.000146793/day**.
* 3-week (vs wk39's 383): (486/383)^(1/3) = **1.082622** → r = **+0.0113407/day**.
* 4-week (vs wk38's 475): (486/475)^(1/4) = **1.005740** → r = **+0.000817626/day**.
* 5-week (vs wk37's 572): (486/572)^(1/5) = **0.967939** → r = **−0.00465517/day**.
* 6-week (vs wk36's 586): (486/586)^(1/6) = **0.969296** → r = **−0.00445507/day**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = +0.00692651 → (1.0374032)^2.77778 = exp(2.77778 × 0.0367202) = exp(0.1020006) = **1.11**
  * r = −0.000146793 → exp(2.77778 × (−0.00079299)) = exp(−0.0022028) = **1.00**
  * r = +0.0113407 → exp(2.77778 × 0.0594377) = exp(0.1650) = **1.18**
  * r = +0.000817626 → exp(2.77778 × 0.00440546) = exp(0.0122374) = **1.01**
  * r = −0.00465517 → exp(2.77778 × (−0.0254589)) = exp(−0.0707192) = **0.93**
  * r = −0.00445507 → exp(2.77778 × (−0.0243513)) = exp(−0.0676425) = **0.93**
  **Rt proxy 0.93–1.18, centred ≈ 1.02** (last round: 0.75–1.12, centred 0.90).
* Log-linear fits by hand (ln W regressed on week index):
  * **Six weeks (wk37–wk42)**: Σ(x−x̄)(y−ȳ) = **−0.3255925**, Σ(x−x̄)² = 17.5 ⇒ slope **−0.0186053**/week
    ⇒ ratio **0.98156 (−1.8%/week)**; fitted current level **453**.
  * **Four weeks (wk39–wk42)**: Σ(x−x̄)(y−ȳ) = **+0.3319925**, Σ(x−x̄)² = 5 ⇒ slope **+0.0663985**/week
    ⇒ ratio **1.06865 (+6.9%/week)**; fitted current level **500**.
  * **Three weeks (wk40–wk42)**: Σ(x−x̄)(y−ȳ) = **−0.002055**, Σ(x−x̄)² = 2 ⇒ slope **−0.0010275**/week
    ⇒ ratio **0.99897 (−0.1%/week)**; fitted current level **478**.
  The honest summary: **the last three weeks are flat at ≈478/week**; the six-week trend is a −1.8%/week
  drift; the four-week fit is positive only because week 39 (383) was the trough.
* Deaths: 221/233 = **0.948498**; (221/224)^(1/2) = **0.993288**; (221/192)^(1/3) = **1.047950**;
  (221/222)^(1/4) = **0.998874**; (221/284)^(1/5) = **0.950980**; (221/276)^(1/6) = **0.963570**.
  Six-week log-linear slope **−0.0272806**/week (−2.7%/week, fitted current 213); four-week slope
  **+0.0461396**/week (+4.7%/week, fitted current 232). Deaths are flat too, by the same test.

### 3.4 Scoring the previous round (`forecasts/all/*/2026-10-13.csv`)

*Numbers — the worst leg of the series, and in one identifiable direction.* The prior `+1` leg ran
2026-10-11 → 2026-10-18 (8 days) with case median **481** (50% 432–530; 90% 351–757) and death median
**238** (50% 212–264; 90% 170–387); cumulative **9 459 / 4 574**.
Realised: cases 9 552 − 8 978 = **574** (cumulative **9 552**); deaths 4 602 − 4 336 = **266**
(cumulative **4 602**).
* **Cases landed between hi70 (570) and hi80 (626) — about the 85th percentile**, +19.3% above the median.
* **Deaths landed between hi50 (264) and hi60 (271) — about the 76th percentile**, +11.8% above.
* **The error decomposes cleanly into two parts, both in the same direction.**
  (i) *The Sunday nowcast.* The prior put 10-11 at **53 cases / 31 deaths** using a Sunday-to-weekday
  ratio of 0.8405; the realised value was **88 / 45**, the highest Sunday of the outbreak. That alone is
  **+35 cases / +14 deaths**, about 36% of the case miss.
  (ii) *The trend.* The prior assumed week 42 = 423 (−2% from a nowcast W(0) of 428); realised **486**.
  That is **+63 cases**, the other 64% of the miss. The prior's W(0) was itself 8% too low (428 vs the
  realised 463), so the two errors compounded.
* **Lessons applied this round.** (a) **W(0) is now fully observed**, so the nowcast error is structurally
  eliminated — the anchor is a Sunday and all seven days of week 42 are reported. (b) The median path is
  re-centred: the "shallow decline" is softened from −2%/week to **−1.6%/week** off a base that is
  **13.6% higher** (486 vs 428); in level terms the +4 median rises from 397 to **455**. (c) The
  Sunday-ratio heuristic is retired — it is no longer needed, and its failure is recorded. (d) The
  **lower tail is pulled in** at +1 relative to the symmetric log ladder, because three consecutive
  surprises have all been to the upside.

*Turning points.* Realised W(+1) — week 42 at **486** — exceeded the prior's `reacceleration` threshold
for cases (> 1.10 × 428 = 471), a regime it gave **p = 0.22** at +1, its *lowest* of the four. Deaths
realised **221** against bands continued [202, 217], plateau (217, 241]: **plateau**, p = 0.21, also near
its lowest. Both outcomes landed in the prior's thinnest regimes. The lesson is the same as for Numbers:
the regime bands were anchored on a W(0) that was 8% too low, which pushed probability mass downward.
This round the bands are anchored on an **observed** W(0), and `plateau` — not `peak_decline` — carries
the most mass at the longer horizons for both metrics.

*Underreporting.* The prior raised case `reporting_rate` to **0.585** on testing-volume recovery. Testing
volume has continued to rise (+7.9%) and alert volume has risen ~20%, so that signal held; but **samples
analysed have fallen back below validated suspects (0.82 against 1.01)** and contact follow-up has eased
(80.0–83.5% → 77.6–81.8%). The two offset: the case rate is **held at 0.585**. Deaths are nudged
**0.715 → 0.720** because Ituri's unswabbed-body share improved (20.8–32.3% → 17.7–23.9%) and North Kivu
recorded **no sampling failure** on any day 15–18 October even while its *burials* backlogged.

*Late reporting.* The eventually-reported-cohort basis is kept. Case `unreported_this_week` is
**unchanged at 0.700**: the transfer-to-centre step, the binding constraint, moved only from ~46% to
~50% (39.5–62.6% over 12–16 October), and the new sampling shortfall offsets it. Deaths improve
**0.185 → 0.180** on the lower community-death share (67.0% in WHO's week to 4 October → 59.5% on
14 October) and North Kivu's complete swabbing.

*Spillover.* **No neighbour recorded a confirmed case in the seven days to the cutoff**, so all nine
neighbour series scored as non-events, consistent with prior +1 probabilities of 0.108 (Uganda) down to
0.002. The prior's single largest judgement — front-loading Uganda's hazard because of the dated 2–3
October Kampala/Entebbe transit — **did not pay off**: the exposure is now 17 days old, the outside of a
21-day incubation window falls about 23–24 October, and no Ugandan case has appeared. **Changed as a
result:** Uganda's +4 probability is cut **0.360 → 0.300** and the front-loading is removed (weights back
to 0.20/0.47/0.74/1.00). Against that, **CAR rises 0.120 → 0.165** on the Nord-Ubangi activation and
**RoC 0.095 → 0.110** on Tshopo's acceleration — a net shift of spillover weight from the eastern to the
northern/riverine frontier.

### 3.5 Central path — component model

All four legs are clean 7-day weeks: `+1` = week 43 (19–25 Oct), `+2` = week 44, `+3` = week 45,
`+4` = week 46.

| Component | wk 41 | wk 42 | wk 43 | wk 44 | wk 45 | wk 46 |
|---|---|---|---|---|---|---|
| Ituri | 245 | **265** | 261 (×0.985) | 257 (×0.985) | 254 (×0.988) | 251 (×0.988) |
| North Kivu | 182 | **173** | 166 (×0.960) | 159 (×0.958) | 154 (×0.969) | 149 (×0.968) |
| Haut-Uélé | 24 | **32** | 34 | 35 | 35 | 35 |
| Tshopo | 9 | **14** | 13 | 13 | 12 | 12 |
| Bas-Uélé + Sud-Ubangi + Nord-Ubangi | 3 | **2** | 5 | 7 | 8 | 8 |
| **Total** | **463** | **486** | **479** | **471** | **463** | **455** |

Multiplier justification.
**Ituri ≈−1.3%/week.** Its reported week rose 8.2% but its **positivity was flat (18.34% → 18.16%) on a
9.2% larger sample base**, so no growth is demonstrated; its own three-week level (245, 265, mean with
week 40's 268 = 259) is flat. Holding it up: **28 of 36 health zones (77.8%)**; **bed occupancy rising
33.2% → 41% with critically ill 30 → 59 and 104 admissions against 68 exits on 18 October**; safe-burial
performance deteriorating (**57.9–83.1% of alerts performed, 17.7–23.9% of bodies unswabbed daily**);
**no infection-prevention or hygiene kit supplied anywhere in the province on 13, 14, 17 or 18 October**;
contact follow-up **74.4%** with **Bunia at 24.9%** on 16 October; 6–26 validated suspects left
uninvestigated every day; **Aru active again on 18 October**. Pulling it down: recoveries **2 356 →
2 550 (+194 in eight days, 24/day** against 20/day before); the blood stock-out of 15–17 October resolved
on 18 October (100 bags from CNTS Kinshasa); PARTNERS and EBO-PEP continuing daily; **1 260 front-line
providers vaccinated**.
**North Kivu ≈−3.7%/week.** The only province with an unambiguous per-test decline: positivity
**14.57% → 13.18% (−9.5%)** on a 5% larger base, two weeks running, with cases 188 → 182 → 173. Carried
down further because capacity is being added against it — the **Musienene CTE began taking patients on
16 October** and front-line vaccination launched at **HGR Beni on 16 October** (36 070 target). Held from
falling faster by **88.2% bed occupancy on 11 October and 97.0% on the confirmed side on 12 October**,
**burials performed on only 57.7–57.9% of alerts with 44–47 carried over daily**, a **CFR of 56.4%**
against Ituri's 46.2% (and **Beni at 67.6%**), the **lowest contact follow-up of any province (71.8%)**,
and **57.7% of front-line workers assessed at high exposure risk on 15 October**.
**Haut-Uélé flat-to-up at ~35.** The fastest-growing component (24 → 32, +33%) with samples +34% and 7 of
13 zones; Wamba, Pawa and Isiro all notified on 18 October. Held flat rather than extrapolated because
the province now has the standardised Isiro CTE, a Wamba laboratory, **589 front-line providers
vaccinated**, and only 26% bed occupancy — i.e. the growth is substantially newly-installed detection.
**Tshopo ~12–13.** Rose 9 → 14 with Makiso-Kisangani and Kabondo active to 17 October and **confirmed
beds 92.9% full on 15 October**, but it is small and its sample base shrank (75 → 69).
**Bas-Uélé + Sud-Ubangi + Nord-Ubangi rising 2 → 8.** Bas-Uélé recorded **zero positives in week 42**
(last case 10-09) but still has **no standards-compliant CTE and no ambulance** on every day 13–18
October; Sud-Ubangi has notified nothing since 22 September; and **Nord-Ubangi became the eighth affected
province on 16 October with 2 cases, one of them a community death** — a province with no prior
surveillance footprint, which is why this component is given the only clearly rising multiplier.

**Retrospective backfill allowance +2 cases/week, +1 death/week** — cut from +4/+2 because weeks 41 and
42 again recorded **exactly zero** retrospective additions (check 4) and every daily increment closes
against the laboratory record to the unit (check 2). A July-scale batch event (the 22 July reconciliation
added 369 cases in one day) lives in the hi90 leg only, and is given slightly more weight than last round
because **no independent WHO consolidation of weeks 41–42 exists**.

⇒ Adopted weekly medians: **479, 471, 463, 455**.
Ratios against the current 486: 479/486 = **0.98560**, 471/486 = **0.96914**, 463/486 = **0.95267**,
455/486 = **0.93621**. Week-on-week **0.98560, 0.98330, 0.98301, 0.98272** — mean
(455/486)^(1/4) = **0.983658, i.e. −1.63%/week**.
Implied Rt: ratio 0.98366 ⇒ r = ln(0.983658)/7 = −0.00235417 ⇒
Rt = exp(2.77778 × ln(1 − 0.01271252)) = exp(2.77778 × (−0.01279398)) = exp(−0.03553883) = **0.965**.
**Median Rt ≈ 0.97 at every horizon** — inside the 0.93–1.18 envelope of §3.3 but **below its centre
(1.02)**, which is the one deliberate judgement in the median path. It rests on the per-test evidence of
§3.2 (pooled positivity −4.4% on a 7% larger base) and on North Kivu's two-week per-test decline, not on
the headline weekly ratios.
Daily rates 68.4, 67.3, 66.1, 65.0 cases/day against the current 69.4/day.
Four-week total 1 868 against 4 × 486 = 1 944, i.e. **−3.9%**.

**Legs:** `+1` = 479 + 2 = **481**; `+2` = 471 + 2 = **473**; `+3` = 463 + 2 = **465**;
`+4` = 455 + 2 = **457**.
Cumulative cases: 9 552 + 481 = **10 033**; + 473 = **10 506**; + 465 = **10 971**; + 457 = **11 428**.

### 3.6 Deaths (data-estimated death:case ratio)

Weekly deaths ÷ weekly new cases: 0.471 (wk36), 0.497, **0.467** (wk38), **0.501** (wk39), **0.460**
(wk40), **0.503** (wk41), **0.455** (wk42). The ratio has alternated high–low–high–low for four weeks,
which reads as a reporting rhythm (post-mortem swab results clearing in batches) rather than a trend.
Two-week mean (233+221)/(463+486) = 454/949 = **0.47840**; three-week 678/1 436 = **0.47214**;
four-week 870/1 819 = **0.47828**.
Cumulative CFR 48.296% (10-10) → **48.178%** (10-18) — easing very slightly.

**Path adopted: 0.478, 0.480, 0.482, 0.484.** The level is the two-/four-week mean (both 0.478), with a
+0.002/week drift. The two mechanisms:
* *Up (lag):* deaths lag cases, so on a gently declining case curve the contemporaneous ratio drifts up;
  and week 42's 0.455 is the **bottom** of the four-week range, so mean-reversion alone lifts it.
* *Down (mix):* the **incremental** week-42 death:case ratio was **Ituri 118/265 = 0.445** against
  **North Kivu 84/173 = 0.486** and **the extension provinces 19/48 = 0.396** — the reverse of last
  round, and the opposite of the cumulative provincial CFRs (46.2% vs 56.4%). The component path shifts
  weight *away* from North Kivu (173/486 = 35.6% falling to 149/455 = 32.7%) and *toward* Ituri and the
  extension provinces (9.9% → 12.1%), both of which have lower incremental ratios, so the mix term is a
  **−0.004 drag** that offsets most of the lag-driven rise. The +0.002/week net drift is what remains.
*Other upward pressure:* community deaths remain the majority of confirmed mortality (**59.5% on
14 October**; **67.0% in WHO's week to 4 October**, up from 64.1%); Ituri leaves **17.7–23.9% of bodies
unswabbed every day**; North Kivu postpones **44–47 burials daily**; **270 health workers infected** at
1 October; **59 critically ill patients in Ituri on 18 October**, up from 30 on 13 October.
*Downward pressure:* recoveries **+194 in eight days**; North Kivu swabbing with **no sampling failure**
on 15–18 October; Ituri bed occupancy still only 41% of its base; Haut-Uélé at 26%.

New deaths: **+1** = 479 × 0.478 + 1 = 228.96 + 1 = **230**; **+2** = 471 × 0.480 + 1 = 226.08 + 1 =
**227**; **+3** = 463 × 0.482 + 1 = 223.17 + 1 = **224**; **+4** = 455 × 0.484 + 1 = 220.22 + 1 = **221**.
Cumulative deaths **4 832, 5 059, 5 283, 5 504**; cumulative CFR 4 832/10 033 = **48.161%** →
5 059/10 506 = **48.153%** → 5 283/10 971 = **48.154%** → 5 504/11 428 = **48.161%** — a drift of
**−0.02 points** against the anchor's 48.178%, i.e. essentially none, because the lag effect and the mix
effect now cancel almost exactly (§8.2).

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.126, ±0.253, ±0.385, ±0.524, ±0.674, ±0.842, ±1.036, ±1.282, ±1.645 for the 10%…90% intervals), with
a smaller σ on the upside than the downside in logs and explicit tail inflation at the 70%, 80% and 90%
levels.

**σ is calibrated to the measured weekly volatility of this series.** The six observed week-on-week log
ratios (wk36→42) are ln(0.976109) = −0.024180, ln(0.830420) = −0.185726, ln(0.806316) = −0.215395,
ln(1.271540) = +0.240232, ln(0.950719) = −0.050545, ln(1.049676) = +0.048486; mean **−0.031188**,
Σ(deviations²) = 0.1382546, sample sd = √(0.1382546/5) = **0.1663**. For deaths the same calculation
gives mean −0.0370115, Σ(deviations²) = 0.1023619, sd = √(0.1023619/5) = **0.1431**.

**Adopted σ** — cases 0.170/0.160 (down/up) at +1, 0.255/0.230 at +2, 0.315/0.285 at +3, 0.360/0.320 at
+4; deaths 0.185/0.170, 0.265/0.240, 0.325/0.295, 0.370/0.330. Death σ is set **above** case σ at every
horizon despite its lower measured sd, because the death channel carries a documented ascertainment
backlog (Ituri's daily unswabbed bodies, North Kivu's 44–47 postponed burials) on top of the case-side
uncertainty it inherits through the death:case ratio.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% leg 345–720 around 481, ×0.72 to ×1.50). Unlike every previous round it
  contains **no observed days and no nowcast**: it is exactly one unobserved week. σ_down of 0.170 is
  therefore slightly *above* the one-week measured sd of 0.166, reflecting trend uncertainty on top of
  process noise. σ grows to 0.255/0.230 at +2, 0.315/0.285 at +3 and 0.360/0.320 at +4 — close to the √k
  accumulation of a random walk in logs (0.170 × √2 = 0.240, × √3 = 0.294, × √4 = 0.340), inflated
  slightly because the trend itself is uncertain, then damped for mean reversion in the far tail.
* Four identified mechanisms drive the tails rather than generic noise:
  (i) **the sampling shortfall** — validated suspects are running at 1.22× samples analysed; a catch-up
  would print more cases at unchanged incidence (upper tail);
  (ii) **North Kivu at 88–97% bed occupancy, burials performed on only 58% of alerts, 71.8% contact
  follow-up and a 56.4% CFR**, plus **Bas-Uélé with no CTE and no ambulance** and **Nord-Ubangi newly
  affected with no response footprint** — live mechanisms for compounding (upper tail);
  (iii) symmetrically, **pooled positivity fell 4.4% on a 7% larger base** and North Kivu's per-test
  signal has fallen two weeks running; if the testing surge reverts to ~2 600 samples/week at an
  unchanged yield, reported counts fall ~15% with no change in incidence (lower tail);
  (iv) **reporting disruption** — Ituri transmitted no alert or contact data on two days in early October
  and a Bunia team strike cut ring opening in the same period; a repeat would depress a weekly leg
  mechanically (lower tail).
* **A July-scale retrospective reconciliation** sits in the hi90 leg only; its weight is slightly higher
  than last round because **no WHO consolidation of weeks 41–42 exists** to validate the series.
* **The lower tail is deliberately pulled in at `+1`** (multipliers ×0.98 at lo80 and ×0.95 at lo90 rather
  than ×0.95/×0.90 at the longer horizons): three consecutive rounds have surprised to the upside, and no
  single week in the whole outbreak has fallen more than 19.4%, so a 5th percentile at −29% is already at
  the edge of anything observed.

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 | 345 | 429 | **481** | 536 | 720 |
| cases +2 | 280 | 398 | **473** | 552 | 842 |
| cases +3 | 244 | 376 | **465** | 563 | 929 |
| cases +4 | 217 | 359 | **457** | 567 | 990 |
| deaths +1 | 161 | 203 | **230** | 258 | 350 |
| deaths +2 | 132 | 190 | **227** | 267 | 411 |
| deaths +3 | 115 | 180 | **224** | 273 | 455 |
| deaths +4 | 103 | 172 | **221** | 276 | 487 |

Worked cumulative example at +4 (cases): lo90 = 9 552 + (345+280+244+217) = 9 552 + 1 086 = **10 638**;
median = 9 552 + (481+473+465+457) = 9 552 + 1 876 = **11 428**; hi90 = 9 552 + (720+842+929+990) =
9 552 + 3 481 = **13 033**.

**Scenario anchoring of the 90% legs.** A sustained **−15%/week** from 486 gives week 43 = 413 and a +1
leg of **415**, between lo70 (403) and lo60 (417) — about the 20th percentile; over four weeks it gives
486 → 413 → 351 → 298 → 254 and a +4 leg of **256**, between lo80 (265) and lo90 (217), about the 8th
percentile. A repeat of week 40's **+27.2%** gives week 43 = 618 and a +1 leg of **620**, between hi70
(585) and hi80 (637) — about the 88th percentile. Implied sustained weekly ratios read off the +4 leg:
(215/486)^(1/4) = **0.816 (−18.4%/week)** at lo90 and (988/486)^(1/4) = **1.194 (+19.4%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at +4:** lo90 5 113/10 638 = **48.06%**,
lo50 5 347/11 114 = **48.11%**, median **48.16%**, hi50 5 676/11 770 = **48.22%**,
hi90 6 305/13 033 = **48.38%** — all bracketing the observed 48.178%, inside the provincial envelope
(**46.2% Ituri – 56.4% North Kivu**) and far below the known-outcome CFR (**64.35%**).

## 4. Turning points (`forecasts/all/turning_points/2026-10-20.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 586 → 572 → 475 → 383 → 487 →
463 → **486**; week-on-week ratios **0.976, 0.830, 0.806, 1.272, 0.951, 1.050**; Rt proxies **1.11**
(1 wk), **1.00** (2 wk), **1.18** (3 wk), **1.01** (4 wk), **0.93** (5 wk), **0.93** (6 wk); six-week
log-linear **−1.8%/week**, four-week **+6.9%/week**, **three-week −0.1%/week at a fitted level of 478**.
The per-test test (§3.2) puts the *real* week-on-week change at about **−2.6% pooled over Ituri and North
Kivu** on a 7.2% larger sample base, with Ituri's headline +8% almost entirely sampling volume and North
Kivu genuinely declining per test for a second week. **The current regime is a plateau with a slight
downward tilt.** *Deaths:* weekly confirmed deaths 276 → 284 → 222 → 192 → 224 → 233 → **221**; ratios
**1.029, 0.782, 0.865, 1.167, 1.040, 0.948**; measured weekly log-sd **0.143** against cases' **0.166**;
six-week log-linear −2.7%/week, four-week +4.7%/week — also a plateau. The death:case ratio has
alternated 0.501, 0.460, 0.503, 0.455 and sits at the **bottom** of that range now, which is why the
median death path rises slightly while the median case path falls slightly.

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now
(W(0) = **486** cases, **221** deaths — both fully observed), not by the extreme touched; up-then-down
paths are `plateau`. Because the present regime is itself near-flat, the four regimes are separated by
**sustained weekly ratios**, so that each is a genuine statement about the trend rather than about one
week's noise:

* `continued_trend`: the present regime — a **shallow net decline, sustained ρ ∈ [0.93, 0.99)** — persists.
  This band brackets every measured trend estimate except the week-39-anchored four-week fit: the
  six-week fit (0.9816), the five-week (0.9679), the pooled per-test change (≈0.974) and the three-week
  fit (0.9990, at the very top edge).
  Levels (cases): +1 [452.0, 481.1), +2 [420.3, 476.3), +3 [390.9, 471.6), +4 [363.6, 466.9).
  Levels (deaths): +1 [205.5, 218.8), +2 [191.1, 216.6), +3 [177.8, 214.4), +4 [165.3, 212.3).
* `plateau`: the shallow decline is **arrested** — endpoint net flat to modestly up, **ρ ∈ [0.99, 1.05]**.
  Up-then-down and down-then-back-up paths land here.
  Cases: +1 [481.1, 510.3], +2 [476.3, 535.8], +3 [471.6, 562.6], +4 [466.9, 590.7].
  Deaths: +1 [218.8, 232.1], +2 [216.6, 243.7], +3 [214.4, 255.8], +4 [212.3, 268.6].
* `reacceleration`: endpoint above the plateau ceiling — a **sustained rate faster than +5%/week**.
* `peak_decline`: endpoint below the continued band's floor — a **sustained decline steeper than
  −7%/week**, i.e. the post-peak contraction resuming decisively. (The outbreak's own peak is behind it:
  WHO records the seven-day average peaking in mid-August.)

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles is converted
to the weekly rate W(+k) by subtracting the backfill allowance (2 for cases, 1 for deaths), and the four
regimes are read off as the probability mass in each level band, so **every path is classified**.

Case W ladders (5th…95th percentile):
* +1: 343, 377, 401, 415, 427, 438, 449, 459, 469, **479**, 489, 499, 510, 521, 534, 548, 583, 635, 718
* +2: 278, 322, 354, 380, 396, 412, 427, 441, 456, **471**, 485, 499, 515, 532, 550, 572, 622, 697, 840
* +3: 242, 287, 323, 355, 374, 392, 410, 427, 445, **463**, 480, 498, 517, 538, 561, 589, 654, 748, 927
* +4: 215, 263, 303, 335, 357, 376, 396, 415, 435, **455**, 474, 494, 515, 538, 565, 596, 673, 783, 988

Worked arithmetic (cases):
* **+1:** P(W < 452.0) interpolates between the 35th (449) and 40th (459): 0.35 + (3/10) × 0.05 =
  **0.3650**. P(W < 481.1) between the 50th (479) and 55th (489): 0.50 + (2.14/10) × 0.05 = **0.5107**.
  P(W ≤ 510.3) between the 65th (510) and 70th (521): 0.65 + (0.3/11) × 0.05 = **0.6514**.
  Raw: `peak_decline` **0.3650**, `continued_trend` **0.1457**, `plateau` **0.1407**, `reacceleration`
  **0.3486**; sum 1.0000 ✓
* **+2:** P(W < 420.3) = 0.30 + (8.34/15) × 0.05 = **0.3278**; P(W < 476.3) = 0.50 + (5.33/14) × 0.05 =
  **0.5190**; P(W ≤ 535.8) = 0.70 + (3.82/18) × 0.05 = **0.7106** ⇒ raw pd **0.3278**, ct **0.1912**,
  pl **0.1916**, re **0.2894** ✓
* **+3:** P(W < 390.9) = 0.25 + (16.92/18) × 0.05 = **0.2970**; P(W < 471.6) = 0.50 + (8.57/17) × 0.05 =
  **0.5252**; P(W ≤ 562.6) = 0.75 + (1.61/28) × 0.05 = **0.7529** ⇒ raw pd **0.2970**, ct **0.2282**,
  pl **0.2277**, re **0.2471** ✓
* **+4:** P(W < 363.6) = 0.25 + (6.55/19) × 0.05 = **0.2672**; P(W < 466.9) = 0.50 + (11.85/19) × 0.05 =
  **0.5312**; P(W ≤ 590.7) = 0.75 + (25.74/31) × 0.05 = **0.7915** ⇒ raw pd **0.2672**, ct **0.2640**,
  pl **0.2603**, re **0.2085** ✓

Two documented adjustments to the raw level-based reading:
1. **Sustainment qualifier at +1.** A single week cannot establish "a peak then *sustained* decline" or a
   *sustained* rebound, and week 42's own 97-case Sunday shows how much one day moves a weekly total.
   **0.11** of the raw +1 `peak_decline` mass is returned to `continued_trend` and **0.11** of
   `reacceleration` to `plateau`: pd 0.3650 → 0.2550, ct 0.1457 → 0.2557, re 0.3486 → 0.2386,
   pl 0.1407 → 0.2507.
2. **Shape correction (+2..+4).** A level-only rule mis-classifies paths that dip below the band and
   rebound into it, or that stall and then resume: by the specification these are `plateau`. The share of
   in-band paths reaching the band via a mid-window reversal is taken as **8% / 14% / 20%** of the
   `continued_trend` mass and **5% / 8% / 10%** of the `peak_decline` mass at +2/+3/+4 (growing with the
   number of intermediate weeks) and moved to `plateau`. At +4 (cases): 0.2640 × 0.20 = 0.0528 and
   0.2672 × 0.10 = 0.0267 moved ⇒ ct 0.2112, pd 0.2405, pl 0.3398, re 0.2085.
   At +2 a further **0.05** is moved from `peak_decline` to `plateau`, because the left tail at that
   horizon is fed specifically by the *reporting-disruption* mechanism (iv) of §3.7, which produces a
   one-off dip that reverts rather than a sustained contraction.

**DRC cases:** `continued_trend` **0.26 / 0.18 / 0.20 / 0.21**; `plateau` **0.25 / 0.27 / 0.28 / 0.34**;
`peak_decline` **0.26 / 0.26 / 0.27 / 0.24**; `reacceleration` **0.23 / 0.29 / 0.25 / 0.21**
(each set sums to 1.00; `any_substantial_change` **0.74 / 0.82 / 0.80 / 0.79**).

Death W ladders (leg − 1):
* +1: 160, 177, 189, 196, 202, 208, 213, 218, 224, **229**, 234, 239, 245, 250, 257, 264, 282, 308, 349
* +2: 131, 153, 168, 181, 189, 197, 204, 211, 219, **226**, 233, 240, 248, 256, 266, 277, 302, 339, 410
* +3: 114, 136, 154, 169, 179, 188, 197, 205, 214, **223**, 231, 240, 250, 260, 272, 286, 318, 365, 454
* +4: 102, 126, 145, 161, 171, 181, 191, 200, 210, **220**, 229, 239, 250, 262, 275, 291, 329, 384, 486

Worked arithmetic (deaths, +1): P(W < 205.5) = 0.25 + (3.53/6) × 0.05 = **0.2794**;
P(W < 218.8) = 0.40 + (0.79/6) × 0.05 = **0.4066**; P(W ≤ 232.1) = 0.50 + (3.05/5) × 0.05 = **0.5305**
⇒ raw pd **0.2794**, ct **0.1272**, pl **0.1239**, re **0.4695**. The high raw `reacceleration` is the
mirror image of last round's high raw `peak_decline`: it is an artifact of the death:case ratio reverting
**upward** from week 42's 0.455 to the four-week mean 0.478, which mechanically puts the median W(+1) at
229, i.e. **+3.6% above W(0) = 221**, inside `plateau` and close to its ceiling. The sustainment qualifier
is therefore applied in the opposite direction: **0.17** is moved from `reacceleration` to `plateau` and
**0.09** from `peak_decline` to `continued_trend` ⇒ pd 0.1894, ct 0.2172, pl 0.2939, re 0.2995.
At +2 the raw figures are P(W < 191.1) = 0.25 + (2.14/8) × 0.05 = **0.2634**, P(W < 216.6) = 0.40 +
(5.60/8) × 0.05 = **0.4350**, P(W ≤ 243.7) = 0.60 + (3.65/8) × 0.05 = **0.6228** ⇒ pd 0.2634, ct 0.1716,
pl 0.1878, re 0.3772; after the +2 shape correction, a further **0.06** from `reacceleration` to
`plateau` (the alternating-ratio reporting rhythm reverts within two weeks) and **0.04** from
`peak_decline` to `continued_trend` (deaths lag a near-flat case curve and cannot fall much faster than
cases for long — the case-side `peak_decline` at +2 is only 0.26). At +3 the raws are 0.2438 / 0.2086 /
0.2268 / 0.3208 and at +4 0.2216 / 0.2399 / 0.2640 / 0.2745, to which the 14%/8% and 20%/10% shape
corrections and a 0.05 reacceleration→plateau move at +3 are applied.

**DRC deaths:** `continued_trend` **0.22 / 0.20 / 0.18 / 0.19**; `plateau` **0.29 / 0.27 / 0.33 / 0.34**;
`peak_decline` **0.19 / 0.21 / 0.22 / 0.20**; `reacceleration` **0.30 / 0.32 / 0.27 / 0.27**;
`any_substantial_change` **0.78 / 0.80 / 0.82 / 0.81**.

All values are interior; the series are point-in-time and **not** monotone (case `continued_trend` dips at
+2 and recovers; death `reacceleration` crests at +2), which the specification permits. **No regime
exceeds 0.34.** The substantive statement is the **mirror image of last round's**: because W(0) is now
observed rather than nowcast and the curve has been flat for three weeks, `plateau` — not `peak_decline`
— is the modal regime at the longer horizons for both metrics (0.34 at +4 for each), and the metric
asymmetry runs through the death:case ratio: for **cases** the second-ranked regime at +2 is
`reacceleration` (0.29, fed by Ituri's sampling-driven level and the unsampled suspect pipeline), while
for **deaths** `reacceleration` is modal at +1 and +2 (0.30, 0.32) purely because the ratio is at the
bottom of its observed range and must revert.

## 5. Spillover (`forecasts/all/spread/2026-10-20.csv`)

`source_countries = DRC`. Nine land-border neighbours + `ANY_NEIGHBOUR`. **WHO's rapid risk assessment as
of 4 October 2026** remains the newest and is unchanged: risk of further spread **very high within DRC**,
**high for neighbouring countries sharing land borders**, low elsewhere, with the outbreak having
"extended to Kenya, the fourth country affected after Uganda and France" and remaining "uncontrolled
despite expanded response capacity". Africa CDC's 4 October recategorisation also stands: **DRC and Kenya
Priority 1A; Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda 1B; Angola, Ethiopia,
Tanzania, Zambia Priority 2**; ten of eleven high-priority countries with repeat readiness assessments,
average **61% against 55%**.

**The decisive new evidence is a change of frontier, not of level.** Last round's single largest
judgement — front-loading Uganda because a confirmed case had spent 2–3 October in Kampala and Entebbe —
has now been tested: the maximum incubation window on that exposure closes about **23–24 October**, 17 of
its 21 days have elapsed, and **no Ugandan case has been confirmed** (Uganda `ended`, last case
2026-06-21, **119 case-free days**). Meanwhile the outbreak has opened a new front in the north:
**Nord-Ubangi was declared newly affected on 16 October** through **Wapinda health zone, which borders
Bas-Uélé** — two confirmed cases in men in their twenties, **one of them a community death**, in a
province with eleven health zones and no previous surveillance footprint, and INSP "does not state how
the disease reached there". That is the second Ubangi province to be touched (Sud-Ubangi since September)
and it sits on the river frontier with the **Central African Republic**, exactly the "Fluvial Corridor"
that INSP's key messages have flagged for preparedness since late September.

Terminal (+4, the 26 days from the 2026-10-20 cutoff to 2026-11-15) importation probabilities and their
in-repo drivers:

* **Uganda 0.300** (prior round 0.360) — the largest move, downward, and the only one driven by a dated
  non-event. *Base rate:* 0 events in **119 days = 17.0 weeks** ⇒ Jeffreys weekly hazard
  0.5/(17.0 + 0.5) = **0.028571** ⇒ over 26 d = 3.7143 weeks,
  1 − exp(3.7143 × ln(1 − 0.028571)) = 1 − exp(−0.107666) = **0.1021**.
  *Up:* every Uganda-facing North Kivu zone notified on **18 October** — Beni (18 cases that day),
  Vuhovi (15), Katwa (5), Kalunguta (3), Oicha (2), Biena, Butembo, Mabalako, Manguredjipa, Musienene —
  with **Mutwanga (the Kasindi–Bwera crossing zone) 10-14**; on the Ituri side **Aru notified on
  18 October** (12 cumulative cases, 6 deaths); traveller volumes **265 075–289 038/day at 97.8–98.3%
  screened**, with only half of Ituri's point-of-entry suspects transferred and refusals recorded at
  Biakato Mayi on both 17 and 18 October; **15 imports precedent**. *Down:* 119 case-free days, 0 active
  contacts, 831/831 completed, **3 525 persons tested for 20 cases (0.57% positivity)**; Priority 1B with
  a completed readiness assessment, task forces in all 31 high-risk districts and mobile laboratories at
  Bwera and Arua; **North Kivu's per-test signal has now declined two weeks running**; and the realised
  Kampala exposure produced nothing. Lifted ≈2.9-fold over the base rate for corridor intensity and
  precedent, down from last round's 3.3-fold. **Hazard no longer front-loaded.**
  P(local | imported) = **0.40** (5 local followed 15 imports — the only data-anchored ratio in this file)
  ⇒ local **0.120**.
* **Central African Republic 0.165** (prior 0.120) — the largest upward move. **Nord-Ubangi became the
  eighth affected province on 16 October**, reached through Wapinda on the Bas-Uélé border, detected via
  a community death — the signature of a chain that was already running undetected. Nord-Ubangi faces CAR
  across the Ubangi; Sud-Ubangi, the other riverine province, has notified nothing since **22 September**
  but has repeatedly failed to transmit data at all; Bas-Uélé recorded zero positives in week 42 (last
  case 10-09) but still has **no standards-compliant CTE and no ambulance** on every day 13–18 October,
  its suspects being held in non-standard transit centres. Against that: its ERVEBO stock has been
  replenished (**500 additional doses, cumulative 1 500 of a 13 202 target**) and CAR is Priority 1B with
  a completed contingency plan and regional technical deployments. Local ratio 0.35 ⇒ **0.058**.
* **South Sudan 0.195** (prior 0.195, unchanged). *Up:* **Haut-Uélé is the fastest-growing component of
  the epidemic** (24 → 32 cases/week, samples +34%, 7 of 13 zones, Wamba/Pawa/Isiro all notifying on
  18 October); **Aru (Ituri), which abuts South Sudan as well as Uganda, notified on 18 October**;
  INSP's key messages continue to call for cross-border surveillance with South Sudan. *Down:* **Dungu —
  the zone bordering South Sudan — has still not notified since 18 September (30 days)**; Haut-Uélé now
  has the standardised Isiro CTE, a Wamba laboratory, **589 front-line providers vaccinated** and only
  26% bed occupancy, so much of its growth is newly-installed detection; Bas-Uélé is quiet. The two sides
  cancel. Local ratio 0.36 ⇒ **0.070**.
* **Republic of the Congo 0.110** (prior 0.095) — up. **Tshopo has accelerated** (9 → 14 cases/week,
  Makiso-Kisangani and Kabondo both 10-17, **confirmed-case beds 92.9% full on 15 October**), and the
  Kisangani river hub is the one node in this outbreak demonstrated to export long distance (the Kenya
  case was symptomatic there 20 September – 1 October). The Nord-Ubangi activation also lifts the
  Ubangi-river hazard marginally, although Wapinda faces CAR rather than Likouala. *Offsets:* Priority
  1B with a completed contingency plan; Lubunga and Wanie-Rukula `ended`; Tshopo's sample base shrank.
  Local ratio 0.32 ⇒ **0.035**.
* **Rwanda 0.085** (prior 0.085, unchanged). **Goma remains `ended`** (25 May) and **South Kivu `ended`**
  (29 May), but North Kivu's southern frontier zones are all active — **Musienene, Manguredjipa and Biena
  18 October**, Lubero and Kyondo 10-16, Alimbongo 10-06, Kayna 10-02 — against a province whose per-test
  signal is now falling. Priority 1B, completed contingency plan. Local ratio 0.35 ⇒ **0.030**.
* **Burundi 0.044** (prior 0.044, unchanged). Adjacent South Kivu is still `ended` with no recent
  transmission; the only driver is North Kivu's southward creep. Priority 1B. Local ratio 0.36 ⇒
  **0.016**.
* **Tanzania 0.021, Zambia 0.014, Angola 0.010** (unchanged). No affected zone adjacent (South Kivu
  `ended`; Bas-Uélé, Sud-Ubangi and Nord-Ubangi are remote from all three; Angola's DRC-border provinces
  are unaffected); all three are Priority 2 with completed readiness assessments. Local
  **0.007 / 0.004 / 0.003**.

**Drivers I could not assess** and have therefore carried only as a structural prior, flagged: the
*sensitivity of neighbour detection*, which sets the local:imported ratio at 0.32–0.36 for every
neighbour except Uganda (whose 0.40 is data-anchored at 5 local per 15 imports); the actual volume of
informal crossings on the Ubangi and on the Dungu–South Sudan frontier (no in-repo data); how
Nord-Ubangi's two cases reached Wapinda (INSP explicitly does not say); neighbour-side testing volumes
other than Uganda's 3 525; and the final outcome of the 51 persons traced in Uganda and Kenya after the
2–3 October transit, which the repository does not report.

**Hazard accumulation.** The event window runs from the **information cutoff** (2026-10-20), so the
elapsed-day fractions at +1..+4 are 5/26 = 0.192, 12/26 = 0.462, 19/26 = 0.731, 1.000. Weights adopted
for **all nine** neighbours: **0.20 / 0.47 / 0.74 / 1.00** for `imported_case` and
**0.16 / 0.42 / 0.71 / 1.00** for `local_transmission` (the lag reflects that a local case requires an
import plus a generation interval). **Uganda's front-loading is removed** — the dated exposure that
justified it has expired.

**`ANY_NEIGHBOUR` = 1 − Π(1 − p_i)**, under an assumption of **approximate conditional independence**:
the nine hazards act on nine different frontiers, corridors and health-zone clusters, and the one common
driver — national prevalence and its border-province composition — is already embedded in each `p_i`, so
the residual dependence is weak and positive. Weak positive dependence would shade `ANY` marginally down;
the values are therefore a mild upper estimate within the stated bounds.
Imported **0.175 / 0.373 / 0.529 / 0.650** (Σp_i = 0.189 / 0.446 / 0.698 / 0.944; max p_i = 0.060 /
0.141 / 0.222 / 0.300); local **0.055 / 0.136 / 0.221 / 0.300** (Σp_i = 0.056 / 0.144 / 0.243 / 0.343;
max p_i = 0.019 / 0.050 / 0.085 / 0.120). Worked example at +4 imported:
Π(1−p_i) = 0.700 × 0.805 × 0.835 × 0.890 × 0.915 × 0.956 × 0.979 × 0.986 × 0.990 = **0.350062** ⇒ ANY =
**0.649938 → 0.650**, and 0.300 ≤ 0.650 ≤ 0.944 ✓. Every series is non-decreasing, `local ≤ imported` for
each neighbour and for the aggregate at every horizon, and all probabilities are interior (0.001–0.650).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-10-20.csv`)

Signals triangulated for DRC at **2026-10-18**:

1. **Observed-vs-plausible CFR.** Reported 4 602/9 552 = **48.178%**. Provincial spread **46.22% (Ituri**,
   the best-ascertained province by laboratory decentralisation and bed base, 41% occupancy) to **56.43%
   (North Kivu**, 88–97% occupancy). Taking death ascertainment **0.720** and a true CFR of **40%**: true
   deaths = 4 602/0.720 = **6 391.7**; true cases = 6 391.7/0.40 = **15 979.2**; case reporting rate =
   9 552/15 979.2 = **0.5978**. At a true CFR of 38%: 16 820.3 ⇒ **0.5679**. At 42%: 15 218.3 ⇒
   **0.6277**. Central **0.57–0.63**, midpoint **0.60**.
2. **Testing volume up again.** National samples analysed **2 916 → 3 147 (+7.9%)** with positivity
   **15.88% → 15.44%** and pooled Ituri+North Kivu positivity **16.52% → 15.80% (−4.4%)**. Positive.
3. **Case-finding effort up sharply.** Daily alerts rose from a week-41 total of **18 412** to **20 188
   over the first six days of week 42** (3 098, 3 283, 4 049, 3 779, 3 320, 2 659 on 12–17 October);
   validated suspected cases rose from ~412/day to **522, 513, 612, 545, 530** on 12–16 October;
   verification **92.9–98.5%**. Strongly positive.
4. **But sampling has fallen behind the suspect pipeline — the key negative.** Samples analysed on
   12–16 October were **419, 394, 506, 462, 455 = 2 236** against **2 722** validated suspects, a ratio of
   **0.82**, against week 41's **2 916/2 885 = 1.011**. Roughly one validated suspect in five is not
   sampled on the day of validation. This is precisely the signal that forced the early-October
   downgrade, and it has returned.
5. **Investigation is no longer universal.** 95.0–100% of validated suspects investigated, against 100%
   on almost every day last round; **6 to 26 of Ituri's validated suspects were left uninvestigated on
   every day 12–18 October**, the only such gap reported nationally.
6. **The isolation step is unchanged.** Transfers of investigated suspects to transit or treatment
   centres: **262/496 = 52.8% (12 Oct), 317/506 = 62.6% (13 Oct), 242/612 = 39.5% (14 Oct),
   240/528 = 44.1% (15 Oct), 271/513 = 51.1% (16 Oct)** — mean ≈ **50%**, the same ~50% band as every
   recent round (WHO's week to 4 October: 52.4%).
7. **Contact follow-up eased slightly.** **81.0% (10 Oct), 79.5, 77.6, 81.8, 78.0, 79.2, 79.1, 80.0%
   (17 Oct)** — mean ≈ **79.5%**, against 80.0–83.5% last round, and never within reach of the 95%
   threshold. North Kivu lowest at **71.8%**; Ituri **74.4%** on 14 October with **Bunia collapsing to
   24.9% (906 of 3 635)** on 16 October and Nia-Nia at 57.1%.
8. **Post-mortem confirmation remains about a quarter of detection.** Laboratory positives from deceased
   persons over 12–18 October: Ituri 72, North Kivu 58, Haut-Uélé 7 = **137 of 486 (28.2%)**, against
   ~32% last round — a modest improvement.
9. **Bodies still escape ascertainment in the epicentre, but less than last round.** Ituri's unswabbed
   share ran **23.3% (15 Oct), 18.5% (16 Oct), 17.7% (17 Oct), 23.9% (18 Oct)** against 20.8–32.3% last
   round, with burials performed on only **57.9–83.1%** of alerts and 32 swabbing failures on 13 October
   attributed to resistance at Bambu, Nia-Nia, Tchomia, Mangala and Mandima. **North Kivu swabbed 57, 59,
   58 and 55 bodies on 15–18 October "without sampling failure"** even while performing burials on only
   57.7–57.9% of alerts and carrying 44–47 forward each day — i.e. its *detection* step is intact and
   only its *burial* step is backlogged.
10. **Infection prevention has gaps that imply continuing undetected exposure.** **No household, health
    establishment or school in Ituri received an infection-prevention or hygiene kit on 13, 14, 17 or
    18 October**; a rupture of consumables was recorded at the province's points of control on 17 October;
    **270 health workers infected** at 1 October; **15 of 26 North Kivu front-line workers assessed on
    15 October (57.7%) classified at high exposure risk**; front-line infections recorded in North Kivu,
    Tshopo and at Buta in mid-October.
11. **Geographic expansion is itself an ascertainment signal.** **66 of 178 health zones (37.1%) across
    eight provinces**, with **Nord-Ubangi entering on 16 October via a community death** — a chain that
    was running before any surveillance existed to see it.
12. **Pharmaceutical interventions take no ascertainment credit.** There is **no licensed BDBV vaccine**;
    ERVEBO is licensed for Zaire ebolavirus and is being used compassionately for front-line providers
    (**Ituri 1 260, Haut-Uélé 589, Bas-Uélé 1 500, North Kivu 322 of a 36 070 target by 18 October**);
    PARTNERS and EBO-PEP continue with **no result reported**; Tshopo records **45 confirmed cases having
    received experimental treatment and 481 persons post-exposure prophylaxis**, with no outcome. None of
    this changes case or death detection within the window.

**Signals I could not assess:** no in-repo estimate of the fraction of infections that are
paucisymptomatic and never present; no serosurvey; no capture–recapture; no explicit onset-to-report
delay distribution (bearing on §7); and no denominator for suspected cases never tested, since the
suspected-case columns of the daily file are stale at 2026-08-04.

⇒ **DRC cases `reporting_rate` 0.585** (50% 0.502–0.664; 90% 0.375–0.778) ⇒ `underreporting_rate`
**0.415** (0.336–0.498; 0.222–0.625) and `underreporting_factor` **1.71** (1.51–1.99; 1.29–2.67).
**Held at last round's level.** Signals 2 and 3 are strongly positive and signals 8 and 9 mildly so;
signals 4, 5, 7 and 11 are negative, and signal 4 is the same mechanism that drove the previous
downgrade. They net out. The CFR triangulation centres on 0.60; the median is set just below it because
the CFR route is insensitive to a simultaneous move in case *and* death detection.
The ladder is a logit-normal with logit(0.585) = **0.343334** and σ = **0.50**, with the 90% legs widened
(0.382 → 0.375 and 0.762 → 0.778) to carry the unmeasurable signals above.

**DRC deaths `reporting_rate` 0.720** (0.657–0.776; 0.530–0.890) ⇒ **0.280** (0.224–0.343; 0.110–0.470)
and factor **1.39** (1.29–1.52; 1.12–1.89). A marginal improvement on last round's 0.715: Ituri's
unswabbed-body share fell to **17.7–23.9%** from 20.8–32.3%, **North Kivu recorded no sampling failure on
any of 15–18 October**, and the community share of confirmed deaths eased to **59.5% on 14 October** from
WHO's 67.0% in the week to 4 October. Held down by North Kivu's **44–47 burials carried over daily**, by
Bas-Uélé's "weak reporting of community death alerts" limiting safe burials on 17–18 October, and by the
newly affected Nord-Ubangi whose single death was found post-mortem. Ladder: logit(0.720) = **0.944462**,
σ = **0.44**, 90% legs widened to 0.530 / 0.890.

Factor legs mirror correctly: 1/0.585 = **1.71** (median), 1/0.664 = **1.51** is the *lo50*,
1/0.502 = **1.99** the *hi50*, 1/0.778 = **1.29** the *lo90*, 1/0.375 = **2.67** the *hi90*; and for
deaths 1/0.720 = 1.39, 1/0.776 = 1.29, 1/0.657 = 1.52, 1/0.890 = 1.12, 1/0.530 = 1.89.

**Arithmetic closure.** Implied true CFR = (4 602/0.720)/(9 552/0.585) = 6 391.7/16 328.2 = **39.145%**
against the reported 48.178%; and 0.39145 × (0.720/0.585) = 0.39145 × 1.230769 = **0.48178** = the
observed 0.48178 exactly — the reported CFR is the true CFR times the death:case ascertainment ratio.
Last round the pair was 0.715/0.585 = 1.222222 with an implied true CFR of 39.52%; this round the
ascertainment ratio **widens slightly to 1.230769** (death detection improved while case detection held)
and the implied true CFR eases **39.5% → 39.1%**, comfortably below the outbreak's reported provincial
range (46.2%–56.4%) and far below its 64.35% known-outcome CFR.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast). Had it applied, the
"Uganda ≤ DRC" constraint would have been **violated**: 3 525 persons tested for 20 confirmed cases
(0.57% positivity) with 831/831 contacts completed implies a reporting rate near 0.90, far above DRC's
0.585. Emitting no Uganda row is the coherent choice, not an omission.

## 7. Late reporting for the 2026-10-18 cohort (`forecasts/all/future_underreporting/2026-10-20.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **12–18 October 2026**, restricted to those that will *eventually* be reported as
confirmed. All three quantities are fractions **of that eventually-reported cohort** — which is what makes
the specification's coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid.
This is the basis used in every recent round and it is retained unchanged.

**Right-truncation as seen on 2026-10-20.** For the first time **all seven** of the cohort's days are
covered by a published and screened bulletin (`screened_reports.json`: INSP dailies for data dates 17 and
18 October, both screened 20 October). The binding truncation for an **onset-dated** cohort is therefore
entirely the **onset-to-confirmation delay**, not a missing bulletin.

**Delay evidence actually available in the repo (and what is missing).**
* *Fast upstream steps:* alert verification **92.9–98.5%** on 12–17 October; investigation of validated
  suspects **95.0–100%**.
* *The slow step, essentially unchanged:* transfers of investigated suspects to transit or treatment
  centres ran **52.8% / 62.6% / 39.5% / 44.1% / 51.1%** on 12–16 October (mean ≈ 50%, against ~46% last
  round), so about half of investigated suspects are still not sampled in a centre on the day of
  investigation.
* *A new drag:* **samples analysed are now only 0.82× validated suspected cases** (2 236 against 2 722
  over 12–16 October), against 1.01× in week 41. Suspects validated but not sampled on the day are, by
  construction, confirmed later — this lengthens the right-hand side of the delay curve and offsets the
  improvement in the transfer rate.
* *Laboratory turnaround is not the constraint:* 394–506 samples analysed per day against WHO's recorded
  capacity above 4 700/day across 26 laboratories.
* *About 28% of confirmations are made at death:* **137 of 486 (28.2%)** week-42 confirmations were from
  deceased persons, so for that share the onset-to-confirmation delay is essentially the onset-to-death
  interval.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curve below is a structural construction anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and is flagged as the largest
  single judgement in this deliverable.

**Case delay curve adopted** (cumulative share of an onset cohort confirmed within *d* days of onset),
**unchanged from last round because the two moves offset**: F(0)=0.025, F(1)=0.080, F(2)=0.165,
F(3)=0.280, F(4)=0.400, F(5)=0.520, F(6)=0.620, F(13)=0.945, F(20)=0.985, F(27)=0.993, F(34)=0.9975
(median ≈ 4.8 days). Averaging over the seven onset days of the cohort (onset on day j has 7 − j days
available at the week's end):
share confirmed by **2026-10-18** = (0.620+0.520+0.400+0.280+0.165+0.080+0.025)/7 = 2.090/7 = **0.2986 →
0.300** ⇒ `unreported_this_week` = **0.700**.
By the end of **+1** the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.0464286/day) gives 0.6664, 0.7129, 0.7593, 0.8057, 0.8521, 0.8986, 0.9450, mean 5.640/7 =
**0.806**. By **+2** (14–20 days, step 0.0057143) the mean is 6.775/7 = **0.968**; by **+3** (21–27, step
0.0011429) 6.927/7 = **0.990**; by **+4** (28–34, step 0.00064286) 6.969/7 = **0.996**.
⇒ `still_unreported_fraction` **0.194 / 0.032 / 0.010 / 0.004** and `late_report_fraction`
**0.506 / 0.162 / 0.022 / 0.006**.
Identity on the median scenario: 0.506 + 0.162 + 0.022 + 0.006 + 0.004 = **0.700** ✓

**Death delay curve adopted.** Deaths are dated by date of death and split **≈40% facility / ≈60%
community** (22 of 37 on 14 October = 59.5%; WHO's week to 4 October 67.0%). A facility death is a death
in an already-confirmed patient and enters the same day's bulletin (F(0) ≈ 0.85); a community death
requires a post-mortem swab and a result (F(0) ≈ 0.25, F(1) ≈ 0.59, F(2) ≈ 0.81). Blending at 0.40/0.60:
F(0)=0.490, F(1)=0.726, F(2)=0.874, F(3)=0.925, F(4)=0.951, F(5)=0.965, F(6)=0.9736 ⇒ same-week share =
5.9046/7 = **0.8435 → 0.820** after a trim for Ituri's 17.7–23.9% daily unswabbed bodies, North Kivu's
44–47 postponed burials and Bas-Uélé's weak community-death alerting ⇒ `unreported_this_week` = **0.180**.
The cohort's cumulative reported shares are then **0.820 (week end), 0.963 (+1), 0.983 (+2), 0.992 (+3),
0.996 (+4)** ⇒ `still_unreported_fraction` **0.037 / 0.017 / 0.008 / 0.004** and `late_report_fraction`
**0.143 / 0.020 / 0.009 / 0.004**.
Identity: 0.143 + 0.020 + 0.009 + 0.004 + 0.004 = **0.180** ✓

**Why deaths are much less truncated than cases, and why the gap narrowed slightly:** the death cohort is
indexed by an event that is itself the detection trigger for about three fifths of it and that occurs
inside a treatment centre for the other two fifths, whereas the case cohort is indexed by an event
(onset) that precedes every step of the detection cascade. The gap narrowed — deaths improved from 0.185
to 0.180 while cases were unchanged at 0.700 — because the community share of confirmed deaths fell and
North Kivu's swabbing stayed complete, while on the case side a better transfer rate (≈50% against ≈46%)
was cancelled by the new sampling shortfall (0.82× validated suspects).

**Intervals.** Quantiles are built from 19 scenarios indexed by the delay-curve speed (median 3.5 days at
the fast end, 7.5 days at the slow end) with a second, orthogonal driver for tail shape (fast laboratory
catch-up versus a dragged backlog — the latter evidenced by Ituri's daily burial refusals, the 0.82
samples-to-suspects ratio and Bas-Uélé's missing CTE and ambulance; the former by the >4 700/day spare
laboratory capacity and the 95–100% investigation rates). Because the map from scenario to *incremental*
`late_report_fraction` is non-monotone (a slower curve both delays and flattens the arrivals), the
identities hold exactly on each scenario but only approximately at the quantile level, as the
specification allows. `still_unreported_fraction` is non-increasing in k **at every quantile level**
(cases hi90 0.380 ≥ 0.160 ≥ 0.070 ≥ 0.032; cases median 0.194 ≥ 0.032 ≥ 0.010 ≥ 0.004; cases lo90
0.098 ≥ 0.006 ≥ 0.002 ≥ 0.001; deaths hi90 0.138 ≥ 0.092 ≥ 0.052 ≥ 0.030; deaths lo90 0.012 ≥ 0.004 ≥
0.002 ≥ 0.001) and never exceeds `unreported_this_week` at the same level. All fractions lie in [0, 1].
The case bands are slightly narrower than last round's because all seven of the cohort's days are
report-covered (against six last round).

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive
   distribution** as the Numbers file: each of the 19 leg quantiles is converted to a weekly rate
   (subtracting the backfill allowance — 2 for cases, 1 for deaths — at every horizon) and the mass in
   each level band is summed, so every path is classified, not the median (§4 shows the +1…+4 case
   arithmetic and the +1 and +2 death arithmetic in full). The median path's weekly ratios (0.98560,
   0.98330, 0.98301, 0.98272; Rt ≈ 0.97) sit **inside the `continued_trend` band at every horizon but
   close to its ceiling**, which is why `continued_trend` is never below 0.18 and never modal, while
   `plateau` is modal at the longer horizons. **Changed from last round:** W(0) moves 428 (nowcast) →
   **486 (observed)**; the continued band moves from [0.92, 0.99] to **[0.93, 0.99]** and the
   reacceleration threshold from a flat 1.10 × W(0) to a horizon-scaled 1.05^k, because the current
   regime is flat rather than declining; `peak_decline` falls for both metrics (cases 0.23–0.28 →
   0.24–0.27, deaths 0.26–0.35 → **0.19–0.22**) because the death:case ratio is now at the *bottom* of
   its range rather than the top, exactly reversing last round's dominant mechanism; and `plateau` rises
   to be the modal long-horizon regime for both metrics (0.34 at +4).
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   19 October – 15 November**, at the §6 pair (cases 0.585, deaths 0.720). The assumption is weaker than
   last round's in one respect and stronger in another: weaker because the *input* side of detection is
   moving fast (alerts +20%, validated suspects +31%, samples +7.9%) and those are not in balance
   (samples at 0.82× suspects), stronger because the two sides move in the same direction and the net
   reporting rate is held constant rather than re-estimated. The residual risk is explicitly two-sided and
   carried in the bands: if sampling catches up with the suspect pipeline, reported counts rise faster
   than true incidence (upper tail, mechanism (i) of §3.7); if the testing surge reverts, they fall
   (lower tail, mechanism (iii)). The reported death-to-case relationship is kept consistent with the
   *different* ascertainment of the two metrics: the implied true CFR is **39.145%** and the reported CFR
   is exactly 0.39145 × (0.720/0.585) = **48.178%**; the forecast cumulative CFR at +4 is **48.161%**,
   i.e. it *falls* by 0.017 points, which requires the ascertainment ratio to drift from 1.230769 to
   0.48161/0.39145 = **1.230335**, a change of −0.035% — so essentially the whole (negligible) CFR drift
   is the lag of deaths behind a gently declining case curve net of the provincial mix shift, not any
   assumed ascertainment change. Because the death reporting rate **rose** (0.715 → 0.720) while the case
   rate was held, the death bands are still held a little wider than the case bands at matching horizons
   (§3.7), reflecting the burial backlog rather than the level of detection.
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
   never arrive (case `underreporting_rate` 0.415, deaths 0.280), §7 the delay among reports that do
   (case `unreported_this_week` 0.700 of the eventually-reported cohort, deaths 0.180). The implied share
   of the **cohort's true** cases reported by `+k` is `reporting_rate × (1 − still_unreported_+k)`:
   cases **0.176 (week end) → 0.472 (+1) → 0.566 (+2) → 0.579 (+3) → 0.583 (+4)**, converging on the
   permanent 0.585; deaths **0.590 → 0.693 → 0.708 → 0.714 → 0.717**, converging on 0.720. Both are
   plausible: roughly one in six of the week's true infections is laboratory-confirmed inside the week
   itself, rising to about 47% within a further week and 58% within a month, while **59% of the week's
   true deaths are confirmed within the week** because about three fifths of confirmed deaths are
   detected *at* death. `still_unreported_+4` is a small residual (0.004 for both metrics) and the
   permanent loss lives entirely in §6 — the two files do not overlap.
4. **Late reporting ↔ numbers.** The DRC series is indexed by **confirmation date** — §2.1 check 2 shows
   every daily increment equals that day's laboratory positives — so the onset-to-confirmation delay of
   §7 is already embedded in the observed weekly confirmations; §7's backfill therefore adds **nothing**
   to §3.1's counts beyond the explicit **+2/week** retrospective allowance, which covers additions to
   *already past* confirmation dates and has been exactly zero for ten consecutive weeks. The two files
   are kept consistent in two concrete ways. First, **there is no double-counted day this round**: the
   anchor is a Sunday, `current_week_ending` equals `anchor_date`, so the §7 cohort (12–18 October) and
   the §3.1 `+1` leg (19–25 October) are disjoint by construction — the structural error that cost the
   previous round 36% of its case miss (the nowcast Sunday 10-11 at 53 against a realised 88) cannot
   recur. Second, **the recent move is read through §7's lag**: with a median onset-to-confirmation delay
   of about five days, week 42's confirmations reflect onsets centred around **7–13 October**, so the
   +5.0% printed this week is evidence about mid-October transmission, and the most recent onsets —
   including whatever produced the two Nord-Ubangi cases of 16 October — are still largely unconfirmed.
   That is an independent reason the median path holds a shallow decline rather than extrapolating either
   the +5.0% headline or the −4.4% per-test signal.
5. **Spillover ↔ the rest.** Same anchor (2026-10-18), same horizons, same hotspot reads. The five
   deliverables agree on *where* the epidemic is: **Ituri flat on a growing testing base** (≈265/week,
   positivity 18.34% → 18.16% on a 9.2% larger base, 28 of 36 zones, bed occupancy 33% → 41% with
   critically ill 30 → 59, burials on 58–83% of alerts with 18–24% of bodies unswabbed, no IPC kits
   supplied on four of the last six days, Bunia contact follow-up at 24.9%, **Aru active 10-18**),
   **North Kivu declining per test but saturated** (≈173/week, positivity 14.57% → 13.18%, **88–97% bed
   occupancy**, burials on 58% of alerts with 44–47 carried over daily but **no swabbing failure**,
   contact follow-up 71.8%, CFR 56.4% and Beni 67.6%, **Musienene CTE opened and front-line vaccination
   launched 16 October**, every Uganda-facing zone notifying 10-18), **Haut-Uélé the fastest-growing but
   newly equipped** (24 → 32/week, samples +34%, 7 of 13 zones, Isiro CTE and 589 providers vaccinated,
   **Dungu silent 30 days**), **Tshopo accelerating from a small base** (9 → 14/week, confirmed beds
   92.9% full), **Bas-Uélé quiet but unequipped** (0 cases in week 42, still no CTE and no ambulance) and
   **Nord-Ubangi newly affected** (2 cases on 16 October, one a community death, no response footprint).
   Those reads map one-to-one onto the spillover moves: **Uganda 0.360 → 0.300** (the dated Kampala
   exposure expired without an event, and the North Kivu corridor's per-test signal is falling),
   **CAR 0.120 → 0.165** (Nord-Ubangi on the Ubangi frontier, Bas-Uélé still unequipped),
   **RoC 0.095 → 0.110** (Tshopo/Kisangani accelerating, the demonstrated export hub),
   **South Sudan 0.195 unchanged** (Haut-Uélé's growth against Dungu's 30-day silence and the Isiro CTE),
   **Rwanda 0.085 and Burundi 0.044 unchanged** (North Kivu's southern zones against its per-test
   decline), Tanzania/Zambia/Angola unchanged. The net effect is a transfer of spillover weight **from
   the eastern frontier to the northern and riverine one**, which is exactly what §3.5's component model
   does inside DRC (North Kivu's multiplier is the lowest at ×0.96; the Bas-Uélé/Ubangi component is the
   only rising one).
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a neighbour, so
   its re-introduction hazard is counted exactly once and the "Uganda ≤ DRC" reporting-rate constraint
   cannot be violated (§6). **Kenya, though `active` and Priority 1A, emits no row in any file** because
   it has no land border with DRC; it enters only as evidence about the Tshopo export route.
7. **Shared frame propagated everywhere.** `forecast_date` **2026-10-20**, `anchor_date` **2026-10-18**,
   `days_from_anchor` **7 / 14 / 21 / 28** and `horizon_date` **2026-10-25 / 2026-11-01 / 2026-11-08 /
   2026-11-15** are byte-identical in `numbers`, `turning_points` and `spread`; `underreporting` carries
   the same `anchor_date` with no horizon; `future_underreporting` carries the same `anchor_date` plus
   `current_week_ending` **2026-10-18** (= `anchor_date`) and `horizon_week_ending` equal to the same four
   Sundays. The observed W(0) = **486 / 221** of §3.1 is used identically in §3.5 (path construction),
   §4 (regime thresholds 452.0/481.1/510.3 etc.), §6 (post-mortem and community-death shares) and §7
   (cohort arithmetic).
8. **Interventions assessed, not assumed — and no pharmaceutical effect is credited.** There is **no
   licensed BDBV vaccine**; licensed ERVEBO is licensed only for Zaire ebolavirus and WHO guidance states
   it should not be used programmatically for Bundibugyo virus disease. The **compassionate front-line
   ERVEBO vaccination** expanded materially this round — **launched in North Kivu at HGR Beni on
   16 October against a provincial target of 36 070 providers in 15 health zones, with 322 vaccinated by
   18 October (4.5% of the Beni sub-target)**, Ituri at **1 260**, Haut-Uélé at **589**, Bas-Uélé's
   stock-out resolved with **500 additional doses (1 500 vaccinated, 11.4% of target)** — but it is
   **not credited** with any effect on the median path, the regime probabilities, the spillover dampening
   or the underreporting nowcast: coverage is 0.9% of the North Kivu target, the product is not indicated
   for this virus, and two serious adverse events following immunisation have been notified in Ituri. On
   therapeutics, **PARTNERS and EBO-PEP continued every day through 18 October with no result reported**,
   and Tshopo records **45 confirmed cases treated (3 MBP134, 42 remdesivir) and 481 persons given
   post-exposure prophylaxis** with no outcome stated, so no mortality or transmission effect is
   credited; the death:case path (0.478 → 0.484) is set from the observed weekly series and the
   provincial incremental ratios. **The interventions the evidence does support within the window are
   non-pharmaceutical and are credited**: the expansion of case-finding (alerts +20%, validated suspects
   +31%, samples +7.9% at falling positivity) is why §6 holds the case reporting rate at 0.585 despite the
   sampling shortfall; North Kivu's **Musienene CTE opening (16 October)**, its **complete post-mortem
   swabbing**, Haut-Uélé's **Isiro CTE and Wamba laboratory** and Ituri's **blood resupply (18 October)**
   are why North Kivu carries the lowest multiplier (×0.96) and Haut-Uélé is held flat rather than
   extrapolated upward; conversely **Ituri's zero IPC-kit days (13, 14, 17, 18 October)**, its
   **17.7–23.9% unswabbed bodies and 58–83% burial coverage**, **North Kivu's 44–47 daily postponed
   burials, 71.8% contact follow-up and 88–97% bed occupancy**, **Bas-Uélé's missing CTE and ambulance**,
   the **collapsed point-of-entry transfers in Ituri** and **Nord-Ubangi's unexplained introduction** are
   why the decline is only −1.6%/week and why they populate the upper tail of §3.7 and the
   `reacceleration` mass of §4.

## 9. Self-check

* **Row counts:** numbers **16** (2 metrics × 2 types × 4 horizons); turning_points **40** (2 × 5 × 4);
  spread **80** (10 entities × 2 events × 4 horizons); underreporting **6** (3 quantities × 2 metrics);
  future_underreporting **18** (9 per metric).
* **Headers** match the specification exactly in all five files, including the full 19-quantile ladder
  `lo90…hi90` in `numbers`, `underreporting` and `future_underreporting`.
* **Interval ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row in all
  three interval-bearing files.
* **Numbers:** cumulative = anchor + running Σ new (9 552 + 481 + 473 + 465 + 457 = **11 428** ✓;
  4 602 + 230 + 227 + 224 + 221 = **5 504** ✓); **`+1` cumulative = anchor + `+1` new at every quantile**
  (cases lo90 9 552 + 345 = 9 897 ✓, hi90 9 552 + 720 = 10 272 ✓; deaths lo90 4 602 + 161 = 4 763 ✓,
  hi90 4 602 + 350 = 4 952 ✓); every cumulative quantile ≥ the anchor and non-decreasing across horizons
  at all 19 levels (cases lo90 9 897 < 10 177 < 10 421 < 10 638; hi90 10 272 < 11 114 < 12 043 < 13 033;
  deaths lo90 4 763 < 4 895 < 5 010 < 5 113; hi90 4 952 < 5 363 < 5 818 < 6 305); all values non-negative
  integers; implied cumulative CFR 48.06–48.38% at matching quantile pairs, bracketing the observed
  48.178%.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight metric-horizon cells (cases 0.26+0.25+0.26+0.23; 0.18+0.27+0.26+0.29; 0.20+0.28+0.27+0.25;
  0.21+0.34+0.24+0.21; deaths 0.22+0.29+0.19+0.30; 0.20+0.27+0.21+0.32; 0.18+0.33+0.22+0.27;
  0.19+0.34+0.20+0.27); `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` exactly at all eight cells; each
  metric's regimes are read from its own series and its own leg ladder; no 0.00 or 1.00; the series are
  point-in-time and non-monotone.
* **Spillover:** all 20 series non-decreasing across +1..+4; `local ≤ imported` for every neighbour and
  for `ANY_NEIGHBOUR` at every horizon; `max p_i ≤ ANY ≤ Σ p_i` at all four horizons for both events
  (+4 imported 0.300 ≤ 0.650 ≤ 0.944; +4 local 0.120 ≤ 0.300 ≤ 0.343; +1 imported 0.060 ≤ 0.175 ≤ 0.189;
  +1 local 0.019 ≤ 0.055 ≤ 0.056); all probabilities interior (0.001–0.650); the neighbour set is exactly
  the nine mandated land-border countries plus `ANY_NEIGHBOUR`, with Kenya explicitly excluded and the
  reason documented.
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile with the legs correctly **mirrored** (1/0.778 = 1.29 is the *lo90*
  of the case factor, 1/0.375 = 2.67 the *hi90*; 1/0.890 = 1.12 and 1/0.530 = 1.89 for deaths); rates to
  3 dp, factors to 2 dp; deaths ≥ cases on `reporting_rate` at every quantile, as the detection-at-death
  logic requires; Uganda emits no row and the reason is documented.
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly on the
  median scenario for both metrics (0.506+0.162+0.022+0.006+0.004 = 0.700;
  0.143+0.020+0.009+0.004+0.004 = 0.180); `still_unreported` non-increasing in k at every quantile level
  and ≤ `unreported_this_week` at the same level; all fractions in [0, 1] to 3 dp; the identities are
  exact on every scenario and approximate at the quantile level, as specified.
* **Every current-outbreak figure above traces to one of the files listed in §1**; the four reconciliation
  checks of §2.1 close to the unit, including the Nord-Ubangi residual that closes 16 October; the one
  gap found (no AfroWHO consolidation since data date 4 October, so weeks 41–42 have no external
  validation) is identified and carried as extra upper-tail weight rather than ignored; no external or
  remembered outbreak numbers are used anywhere.
