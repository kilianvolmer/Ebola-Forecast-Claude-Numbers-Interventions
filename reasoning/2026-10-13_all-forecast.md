# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-10-13

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
`forecasts/all/*/2026-10-06_v2.csv` and `reasoning/2026-10-06_all-forecast_v2.md` are the previous round
and are **scored** (§3.4), not copied.

**Headline this round — the rebound did not continue, but neither did it reverse into a clean decline;
and the outbreak has for the first time exported beyond its land neighbours.** Week 40 (28 Sep – 4 Oct)
closed at **487 confirmed cases / 224 confirmed deaths** against last round's nowcast of 450 / 220
(+8.2% / +1.8%). Week 41 (5–11 Oct) nowcasts at **≈428 cases / ≈219 deaths**, i.e. **−12.1% / −2.2%**
on week 40 — but the matched-window test says most of that is not a fall in incidence: pooling Ituri and
North Kivu over matched **Monday–Friday** windows, samples analysed went **1 798 → 1 796 (−0.1%, an
essentially identical base)** while positives fell only **304 → 288 (−5.3%)**; nationally samples rose
**1 957 → 2 048 (+4.6%)** while positives fell **326 → 311 (−4.6%)**, so national positivity fell
**16.66% → 15.19%**. The honest reading is a **real but shallow decline of about 5%/week**, with the
headline −12% inflated by one exceptional day (3 October, ≈102 confirmations, the week's peak) sitting
inside week 40. WHO's own consolidation agrees and warns against over-reading it: **1 345 confirmed cases
in the 21 days to 4 October against 1 674 in the preceding 21 days (−19.7%)**, with declines in Ituri
(−21.2%), North Kivu (−19.0%) and Haut-Uélé (−22.0%), **but both cases and deaths increased again during
the latest week and the seven-day moving average rose again in early October**, so WHO states the 21-day
decline "does not yet indicate sustained epidemic contraction". Central judgement: a **shallow decline of
about −2%/week on the reported series**, median weekly path **423 / 414 / 404 / 393** against the current
428 (Rt proxy ≈ 0.98 → 0.94), with wide two-sided dispersion because the week-on-week ratio has run
0.830, 0.806, **1.272**, 0.879 in four weeks. The second headline is **spillover**: a confirmed BDBV case
travelled Buta → Kisangani → Beni → **Kampala (2 Oct, overnight)** → Entebbe → **Nairobi (3 Oct)**,
making Kenya the fourth affected country; 28 contacts plus 23 flight passengers/crew are being traced
across DRC, **Uganda** and Kenya. Uganda's +4 importation probability rises **0.300 → 0.360** and its
hazard is front-loaded.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-10-10**. New rows since last round: 10-04 **8 603 / 4 148**, 10-05 **8 665 / 4 178**, 10-06 **8 728 / 4 205**, 10-07 (cases/deaths **blank**, rec. 2 292), 10-08 (blank, rec. 2 320), 10-09 **8 914 / 4 315**, 10-10 **8 978 / 4 336** (rec. 2 356). **No 10-03 row at all.** Both cumulative series strictly monotone on the dates reported; no repair needed. Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Per-date provenance. Confirms the 10-04 value is **INSP SitRep N°143** (`insp.cd/sitrep-n143-...-04-10-2026`), 10-05 N°144, 10-06 N°145 — i.e. the series is INSP-based and **N°142 (data 3 October) is simply absent**, which is why the 10-04 row carries two days of accumulation |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** ⇒ **111 case-free days** at the anchor (9 d of June + 31 Jul + 31 Aug + 30 Sep + 10 Oct) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots: 20 confirmed, 2 deaths, **15 imported + 5 local**, 831/831 contacts completed, 0 active. The only data-anchored local:imported ratio in the spillover file |
| `data/spread-summaries/screened_reports.json` | Report inventory (l. 1467-1506): INSP dailies for data dates **10-04 (screened 10-07), 10-05 (10-08), 10-06 (10-09), 10-07, 10-08, 10-09, 10-10 (all screened 10-12)**; **AfroWHO weekly with data of 2026-10-04, screened 2026-10-09** — a WHO consolidation of week 40, against none last round. **No report of any kind for data dates 10-03, 10-11 or 10-12** |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 985-993, **active**, last confirmed case **2026-10-10**, 8 603/4 148 at 4 October with **64 of 167 health zones (38.3%)**, rising to **65 of 167 (38.9%)** at 10-10 after **Dakwa (Bas-Uélé) was named the newly affected zone**; Ituri 74.2% of cumulative cases). Province records: **Ituri (l. 1973-1981, 10-10, 6 639 cases / 3 074 deaths, CFR 46.3%, 28 of 36 health zones = 77.8%)**, **North Kivu (l. 6027-6035, 10-10, 1 883 / 1 075, CFR 57.1%, 17 of 34 zones)**, Haut-Uélé (10-10), Tshopo (10-10), Bas Uélé (**10-09**), Sud Ubangi (09-22), South Kivu (`ended`, 05-29). **Kenya country record (l. 20844-20852, status `active`, first and last confirmed case 2026-10-03)** and Nairobi (l. 20865-20873): 1 confirmed case, 1 death; itinerary Buta → Kisangani (20 Sep, onset) → Beni (1 Oct) → **Kampala by road (2 Oct)** → Entebbe→Nairobi by air (3 Oct), confirmed 5 Oct at KEMRI, died the same day. **Uganda country record (l. 4499-4505, `ended`, last confirmed case 2026-06-21)**; France (`ended`) and Germany (medevac) excluded; **no record exists for any other neighbour**. Health zones, Uganda/South-Sudan-facing: **Aru (Ituri) 10-10 — first confirmation in 43 days, 9 cumulative cases**, **Adja (Ituri) 10-06**, **Logo (Ituri) 10-05**, Mahagi `ended`, Ariwara/Aungba/Boga `silent`, Tchomia 09-23. North Kivu corridor all active: Beni, Butembo, Katwa, Mabalako, Kalunguta, Musienene, Lubero, Manguredjipa, Oicha **10-10**, **Mutwanga (Kasindi–Bwera) 10-09**, Vuhovi 10-08, Masereka 10-07, Kyondo/Biena/Alimbongo 10-06, Kayna 10-02, Goma `ended`. Haut-Uélé: Wamba 10-10, Pawa 10-09, Boma Mangbetu 10-07, Isiro 09-28, **Dungu (South-Sudan-facing) 09-18**, Gombari `silent`. Tshopo: Makiso-Kisangani 10-10, Kabondo 10-09, Mangobo 10-08, **Bafwasende now `silent`**. Bas Uélé: **Dakwa 10-08 (newly affected)**, Ganga 10-09, Viadana 09-26, Buta `silent`. Ituri also: **Drodro now `silent`** |
| `data/context-summaries/context_summary.json` | Epidemic-trajectory record (l. 21826: WHO sitrep 21 with data of **4 October — 1 345 cases in the 21 days to 4 October against 1 674 (−19.7%), Ituri −21.2%, North Kivu −19.0%, Haut-Uélé −22.0%, deaths −23.1%, "both cases and deaths increased again during the latest week and the seven-day moving average rose again in early October", "does not yet indicate sustained epidemic contraction", transmission "increasingly heterogeneous"**; INSP key messages 4–10 October: active community transmission in Ituri, North Kivu and Haut-Uélé, sporadic notification in Tshopo, Ituri 74.8% then 74.6% of cumulative cases and **48.4% then 52.4% of the day's confirmations**, contact follow-up **80.0 / 83.5 / 83.1 / 81.0%** on 7–10 October); risk-assessment record (l. 11151: **WHO's rapid risk assessment as of 4 October 2026 — risk of further spread very high within DRC, high for neighbouring countries sharing land borders, low elsewhere — and the outbreak "has now extended to Kenya, the fourth country affected after Uganda and France"**, outbreak "remains uncontrolled despite expanded response capacity"); readiness record (l. 6743: **the 4 October recategorisation — DRC and Kenya both Priority 1A, Kenya promoted from Priority 2 after confirming an imported case; Uganda, CAR, South Sudan, RoC, Burundi, Rwanda remain 1B; Angola, Ethiopia, Tanzania, Zambia Priority 2**; ten of eleven high-priority countries have completed repeat readiness assessments, average score **61% against 55%**); population-mobility record (l. 34384-34387: the Kenya case's itinerary and **28 contacts listed plus 23 flight passengers and crew being traced**, exposures under investigation in DRC, Uganda and Kenya); health-worker record (l. 637: **WHO as of 4 October — 245 health-worker cases and 47 health-worker deaths**; the only new Tshopo admission on 7 October was a nurse who died within three hours; a doctor on 10 October); mortality/community-death record (l. 24891: **26 of 37 confirmed deaths on 7 October (70.3%), 14 of 33 on 8 October (42.4%), 30 of 40 on 9 October (75.0%), 13 of 21 on 10 October (61.9%)** were community deaths confirmed by post-mortem swab); contact-tracing record (l. 5621: 79.7% on 4 October; WHO's week to 4 October average **78.5%**, workload 30 906/day); isolation record (l. 13586: national occupancy **58.2% of 1 539 beds** at 4 October; **Ituri 36.7% → 35.5 / 31.1 / 30.6 / 35.5% on 7–10 October**; **North Kivu reached 84.2% on 7 October**); burial records (l. 15478, 14190: Ituri **88.3% (4 Oct), 61.5, 78.0, 73.6, 57.6, 62.6, 64.8% (10 Oct)** with **21–32% of alerts failing daily on refusals**; **North Kivu 100% of alerts acted on with no swabbing failure at all**); IPC record (l. 18203: North Kivu ring opening **65.8 / 48.0 / 56.5 / 72.2%** on 7–10 October, mean scorecard **31.6–37.8%**); Ituri ring record (l. 16137: **53.8% (21 of 39), attributed partly to a strike of the teams at Bunia**); community-engagement records (l. 20033: North Kivu **201 of 750 expected community alerts (26.8%) on 4 October**, 269/650 (41.4%) on 7 October, 396/650 on 10 October; l. 23836: **only 14 of Ituri's 28 affected health zones covered (50%)**, Mandima and Rimba — 47% of notified cases — uncovered); points-of-entry records (l. 16829: **234 857–268 489 travellers/day, 96.8–97.9% screened**; l. 6445: **point-of-entry transfer 0.0% on 9 October and 20.0% on 10 October**, refusals and no places at Mambasa); surveillance-gap record (l. 7796: **Ituri transmitted no updated alert or contact data for 8 and 10 October**, "so the national alert and contact-follow-up figures of those two days exclude the province holding about three-quarters of the cumulative confirmed cases") |
| `data/npi-summaries/npi_summary.json` | **Provincial laboratory record (l. 3666)** — the artifact-separation evidence of §3.2: daily samples analysed and positives, nationally and by province, through **10 October**; alert record (l. 863: daily alert volume, verification, validated suspects and transfers through 10 October; **17 005 alerts over 28 Sep – 4 Oct, 2 429/day, +14%**); contact-tracing record (l. 1920); Ituri burial record (l. 2818); plus the IPC, logistics, case-management and points-of-entry records cited above |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS record (l. 4781: **520 participants across five treatment centres as of 4 October**, trial continuing in Ituri on 6, 7, 9 and 10 October, **no result reported**); EBO-PEP record (l. 5058: **307 participants across Rwampara and CME Bunia, 230 randomised obeldesivir/placebo + 77 compassionate remdesivir**, no result); vaccine-development record (l. 6162: **no licensed BDBV vaccine**; Oxford ChAdOx1 BDBV and Moderna mRNA-1469 still Phase 1; newest status "evaluation of BDBV-specific vaccine candidates continuing" — **no result**); ERVEBO records (l. 7433, 7436, 7780, 8042: **8 497 people vaccinated across 15 health zones in five provinces as of 4 October**; vaccination of frontline personnel **launched in Mayogo, Haut-Uélé, on 8 October**, 399 of 858 pre-registered by 10 October; **Bas-Uélé provincial ERVEBO stock exhausted from 8 October**; WHO guidance still states ERVEBO **should not be used programmatically for BDBV**) |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-10-06_v2.csv`, `reasoning/2026-10-06_all-forecast_v2.md` | The previous round: scored in §3.4 and §8 |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-10-13** (pipeline runtime contract, a Tuesday). Information cutoff
  **2026-10-13T06:00Z**; the newest items at or before it are the INSP dailies for data dates
  **10 October** (screened 12 October) and the AfroWHO weekly with data of **4 October** (screened
  9 October).
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (country record `ended`,
  last confirmed case 2026-06-21). **Kenya is `active` with one imported case and one death, but has no
  land border with DRC and therefore emits no row** — it enters only as evidence (§5).
* `anchor_date` = **2026-10-10** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases or deaths. (10-11 and 10-12 have no row; 10-07 and 10-08 have rows but
  **blank** case/death values; 10-03 has no row at all.) `anchor` = **8 978 cumulative confirmed cases**
  and **4 336 confirmed deaths**.
  Crude CFR 4 336/8 978 = **48.296%** (48.329% at 10-02, 48.2% in WHO's 4 October consolidation — flat).
  Recoveries **2 356** ⇒ known-outcome CFR 4 336/(4 336+2 356) = 4 336/6 692 = **64.79%**.
  Provincial CFR at 10 October: **Ituri 3 074/6 639 = 46.30%**, **North Kivu 1 075/1 883 = 57.09%**.
* The anchor is a **Saturday**, so the `+1` leg spans **8 days** (10-11 → 10-18) and the other three legs
  7 days each: 8 + 7 + 7 + 7 = **29** ✓.
* Horizons = the first four Sundays strictly after 2026-10-13, `days_from_anchor` counted from 10-10:
  **+1 2026-10-18 (8 d), +2 2026-10-25 (15 d), +3 2026-11-01 (22 d), +4 2026-11-08 (29 d)**.
* `current_week_ending` = **2026-10-11**, the latest Sunday on or before the forecast date
  (10-11 Sun; 10-12 Mon; **10-13 Tue** ✓). Its horizons `+k` = 10-11 + 7k =
  **10-18 / 10-25 / 11-01 / 11-08** = the same four dates as `horizon_date` ✓.
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.
  **Kenya**, Ethiopia, France, Germany and Italy are excluded: none has a land border with DRC.

### 2.1 Data-quality checks this round — five, all exact

1. **Monotonicity.** Cases 8 442 → 8 603 → 8 665 → 8 728 → 8 914 → 8 978; deaths
   4 080 → 4 148 → 4 178 → 4 205 → 4 315 → 4 336. Strictly increasing on every reported date ✓
2. **The three missing values are reconstructed exactly from the laboratory record, not guessed.**
   `npi_summary.json` l. 3666 gives daily national samples analysed / positives:
   10-04 331/**59**, 10-05 311/**62**, 10-06 523/**63**, 10-07 393/**59**, 10-08 390/**58**,
   10-09 431/**69**, 10-10 445/**64**.
   * 10-05: 8 665 − 8 603 = **62** = the day's positives ✓
   * 10-06: 8 728 − 8 665 = **63** ✓
   * 10-07 + 10-08 + 10-09: 8 914 − 8 728 = **186** = 59 + 58 + 69 = **186** ✓
   * 10-10: 8 978 − 8 914 = **64** ✓
   * 10-03 + 10-04: 8 603 − 8 442 = **161**; 10-04's own positives are 59, so **10-03 ≈ 102** — the
     highest single day of the outbreak since July. **Cross-checked provincially:** Ituri 6 370 (10-02)
     → 6 639 (10-10) = +269, of which its 10-04…10-10 positives are 23+30+33+29+20+47+30 = 212 ⇒
     10-03 Ituri = **57**; North Kivu 1 657 → 1 883 = +226, positives 33+26+30+26+30+17+25 = 187 ⇒
     10-03 North Kivu = **39**; 57 + 39 = 96, leaving ~6 for Haut-Uélé/Tshopo/Bas-Uélé — **102 ✓**.
     The residual closes to the unit, so 3 October was a genuine high day, not a reconciliation batch.
3. **Daily confirmed deaths reconcile exactly.** `context_summary.json` l. 24891 states the confirmed
   deaths of 7, 8, 9 and 10 October as **37, 33, 40, 21**: 37+33+40 = **110** = 4 315 − 4 205 ✓ and
   21 = 4 336 − 4 315 ✓.
4. **Zero retrospective case additions, for the seventh and eighth consecutive week.** Week 40:
   55+53+76+76+66+102+59 = **487** = 8 603 − 8 116 ✓. Week 41 (6 observed days):
   62+63+59+58+69+64 = **375** = 8 978 − 8 603 ✓.
5. **WHO has now consolidated week 40 and it matches the series exactly.** AfroWHO sitrep 21 (data
   4 October) gives **8 603 cases / 4 148 deaths** — identical to the CSV — and **1 345 confirmed cases in
   the 21 days to 4 October against 1 674 in the preceding 21 days**; from the CSV, weeks 38+39+40 =
   475+383+487 = **1 345** ✓ and weeks 35+36+37 = 516+586+572 = **1 674** ✓. This is the strongest
   external validation of the series in several rounds and is why the retrospective-backfill allowance is
   cut from +5 to **+4 cases/week** (§3.5).
   Two reporting gaps are identified and quarantined: **Ituri transmitted no alert or contact data on
   8 and 10 October**, and **no INSP report exists for data date 3 October**. Neither touches confirmed
   cases or deaths — the laboratory record covers Ituri on both 8 and 10 October (139/20 and 198/30) and
   closes against the national totals.

## 3. Numbers (`forecasts/all/numbers/2026-10-13.csv`)

### 3.1 Weekly (Sunday) series and the week-41 nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 08-23 | 34 | 5 584 | 2 680 | 563 | 302 | 0.536 |
| 08-30 | 35 | 6 100 | 2 950 | 516 | 270 | 0.523 |
| 09-06 | 36 | 6 686 | 3 226 | 586 | 276 | 0.471 |
| 09-13 | 37 | 7 258 | 3 510 | 572 | 284 | 0.497 |
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| 09-27 | 39 | 8 116 | 3 924 | 383 | 192 | 0.501 |
| **10-04** | **40** | **8 603** | **4 148** | **487** | **224** | **0.460** |
| **10-11** | **41** | (8 978 at 10-10) | (4 336 at 10-10) | **375 in 6 d ⇒ ≈428** | **188 in 6 d ⇒ ≈219** | **≈0.512** |

Daily new cases 10-05 … 10-10: **62, 63, 59, 58, 69, 64** (remarkably flat). Daily new deaths:
**30, 27, 37, 33, 40, 21**.

**Week-41 nowcast — only Sunday 11 October is missing.** Six observed days give **375** cases at
62.5/day and **188** deaths at 31.3/day. Sunday's historical ratio to the same week's Monday–Saturday
*daily mean* over the six completed weeks 34–39 is 70/82.2 = 0.852, 59/76.2 = 0.774, 82/84.0 = 0.976,
58/85.7 = 0.677, 61/69.0 = 0.884, 49/55.7 = 0.880; mean **0.8405** ⇒ Sunday ≈ 0.8405 × 62.5 = **52.5**
⇒ week 41 ≈ **428**. Cross-check on Sunday's *share of the week* over the same six weeks (0.1243,
0.1143, 0.1399, 0.1014, 0.1284, 0.1279; mean **0.1227**): 375/0.8773 = **427.5** ✓. Adopted **428**
(Sunday **53**). For deaths the six Sunday-to-daily-mean ratios are 38/44.0 = 0.864, 39/38.5 = 1.013,
51/37.5 = 1.360, 35/41.5 = 0.843, 33/31.5 = 1.048, 23/28.2 = 0.816; mean **0.9907** ⇒ Sunday ≈ 31.0
⇒ week 41 ≈ **219**; the share method (mean 0.1411) gives 188/0.8589 = **218.9** ✓. Adopted **219**
(Sunday **31**).

**Provincial decomposition** (daily positives from `npi_summary.json` l. 3666; 3 October from check 2):

| Province | wk 38 | wk 39 | wk 40 | wk 41 (6 d) | wk 41 (7-d nowcast) |
|---|---|---|---|---|---|
| Ituri | 288 | 235 | **268** (36+32+43+49+28+57+23) | 189 (30+33+29+20+47+30) | **216** |
| North Kivu | 144 | 116 | **188** (12+17+31+23+33+39+33) | 154 (26+30+26+30+17+25) | **176** |
| Haut-Uélé + Tshopo + Bas Uélé + Sud Ubangi | 43 | 32 | **31** | 32 | **36** |
| **Total** | **475** | **383** | **487** | **375** | **428** |

(The Sunday 53 is allocated in Monday–Saturday proportions: Ituri 0.8405 × 31.5 = 26.5, North Kivu
0.8405 × 25.7 = 21.6, others 0.8405 × 5.3 = 4.5.) Ituri wk39→40 **+14.0%**, wk40→41 **−19.4%**;
North Kivu wk39→40 **+62.1%**, wk40→41 **−6.4%**.

### 3.2 Artifact separation — the week-41 fall is real but much smaller than the headline

**Matched Monday–Friday windows** (`npi_summary.json` l. 3666; samples analysed / positives):

* **Week 40, 28 Sep – 2 Oct**: Ituri 200+175+209+291+171 = **1 046 samples**, 36+32+43+49+28 =
  **188 positives** (**17.97%**). North Kivu 140+124+230+142+116 = **752**, 12+17+31+23+33 = **116**
  (**15.43%**). National 380+328+474+452+323 = **1 957**, 55+53+76+76+66 = **326** (**16.66%**).
* **Week 41, 5–9 Oct**: Ituri 146+221+175+139+218 = **899 samples**, 30+33+29+20+47 = **159 positives**
  (**17.69%**). North Kivu 116+265+180+180+156 = **897**, 26+30+26+30+17 = **129** (**14.38%**).
  National 311+523+393+390+431 = **2 048**, 62+63+59+58+69 = **311** (**15.19%**).

Pooled over the two provinces holding ~95% of cases: samples **1 798 → 1 796 (−0.11%)**, positives
**304 → 288 (−5.26%)**, positivity **16.91% → 16.04%**. Nationally: samples **+4.65%**, positives
**−4.60%**, positivity **−8.82%**.

**Reading.** On an essentially identical sample base the two main provinces found **5% fewer** cases, not
12% fewer. The headline −12.1% is inflated by the exceptional **3 October (≈102 confirmations)** falling
inside week 40 and by a genuine composition effect, not by a collapse in testing. Two asymmetries matter:
* **Ituri tested 14.1% less and found 15.4% less, at an essentially unchanged yield (17.97% → 17.69%).**
  Ituri's −19.4% week is therefore **substantially a sampling-volume effect**, not demonstrated
  epidemiological decline — this is the single most important caveat on the lower tail of this forecast.
* **North Kivu tested 19.3% more and found 11.2% more, at a 6.8% lower yield.** North Kivu's level is
  still historically high but its *per-test* signal has turned down for the first time since August.

### 3.3 Growth, doubling/halving time, Rt proxy

With W(0) = **428** (week-41 nowcast):
* 1-week: 428/487 = **0.87885** → r = ln(0.87885)/7 = −0.129117/7 = **−0.0184453/day**; halving time
  0.6931/0.0184453 = **37.6 d**.
* 2-week (vs week 39's 383): (428/383)^(1/2) = **1.057119** → r = **+0.0079348**.
* 3-week (vs week 38's 475): (428/475)^(1/3) = **0.965823** → r = **−0.0049683**.
* 4-week (vs week 37's 572): (428/572)^(1/4) = **0.930063** → r = **−0.0103604**.
* 5-week (vs week 36's 586): (428/586)^(1/5) = **0.939110** → r = **−0.0089771**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.7778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = −0.0184453 → (1 − 0.0996046)^2.7778 = exp(2.7778 × (−0.1048867)) = exp(−0.291352) = **0.75**
  * r = +0.0079348 → exp(2.7778 × 0.0419560) = exp(0.116544) = **1.12**
  * r = −0.0049683 → exp(2.7778 × (−0.0271968)) = exp(−0.075547) = **0.93**
  * r = −0.0103604 → exp(2.7778 × (−0.0575478)) = exp(−0.159852) = **0.85**
  * r = −0.0089771 → exp(2.7778 × (−0.0496954)) = exp(−0.138043) = **0.87**
  **Rt proxy 0.75–1.12, centred ≈ 0.90.** Two-week-block comparison: (wk40+wk41)/(wk38+wk39) =
  915/858 = **1.06643** over two weeks ⇒ **1.03268/week (+3.3%)** — i.e. the two most recent weeks
  together are *above* the two before them even though the last week is down.
* Log-linear fits by hand (ln W regressed on week index):
  * **Six weeks (wk36–wk41)**: Σ(x−x̄)(y−ȳ) = **−1.13441**, Σ(x−x̄)² = 17.5 ⇒ slope **−0.064823**/week
    ⇒ ratio **0.93723 (−6.3%/week)**; fitted current level **411**.
  * **Four weeks (wk38–wk41)**: Σ(x−x̄)(y−ȳ) = **−0.03618**, Σ(x−x̄)² = 5 ⇒ slope **−0.007236**/week
    ⇒ ratio **0.99279 (−0.7%/week)**; fitted current level **436**.
  The two fits bracket the honest answer: the trend over a month and a half is clearly down; over the
  last month it is essentially flat.
* Deaths: 219/224 = **0.97768**; (219/192)^(1/2) = **1.06810**; (219/222)^(1/3) = **0.99548**;
  (219/284)^(1/4) = **0.93709**; (219/276)^(1/5) = **0.95483**.

### 3.4 Scoring the previous round (`forecasts/all/*/2026-10-06_v2.csv`)

*Numbers — the best round of the series.* The prior `+1` leg ran 2026-10-03 → 2026-10-11 (9 days) with
case median **583** (50% 532–630; 90% 432–789) and death median **289** (50% 259–319; 90% 199–425);
cumulative **9 025 / 4 369**.
Realised: cases 10-03…10-10 = 8 978 − 8 442 = 536, plus the 10-11 Sunday nowcast 53 ⇒ **≈589**
(cumulative **≈9 031**); deaths 4 336 − 4 080 = 256, plus 31 ⇒ **≈287** (cumulative **≈4 367**).
* **Cases landed +1.0% above the median — about the 52nd percentile.**
* **Deaths landed −0.7% below the median — about the 49th percentile.**
* The week-40 nowcast was the weaker part: 450 / 220 against realised **487 / 224** (**−7.6% / −1.8%**).
  The miss was the 3 October day (≈102), which no weekend rule could have anticipated: the prior's
  (Sat+Sun) allowance was 124 against a realised 161.
* **Lesson applied:** the component model and the leg construction are kept; the *weekend/missing-day*
  allowance is given more weight in the upper tail (a single catch-up day can add 40 cases), and the
  median path is again anchored on a smoothed two-to-four-week level rather than on the latest ratio.

*Turning points.* The prior's case bands were built on W(0) = 450 with `continued_trend` = [405, 446] at
+1 (p = 0.26) and `plateau` = (446, 495] (p = 0.29). Realised W(+1) — week 41 at **428** — fell **inside
the `continued_trend` band**, the prior's joint-modal regime at that horizon. Deaths realised **219**
against a `continued_trend` band of [198, 218] and a `plateau` band of (218, 242] — **just inside
`plateau`**, p = 0.24, the prior's second-ranked regime. Both outcomes landed in regimes the prior
assigned ≥ 0.24, so the deliberately flat distribution adopted last round was vindicated; it is kept
flat this round (no regime above 0.35).

*Underreporting.* The prior cut case `reporting_rate` to **0.565** on the strength of positivity rising
on a flat sample base and validated suspects outrunning sampling. **Both signals have reversed within the
week**: positivity fell 16.91% → 16.04% on an identical pooled base, national sampling rose 4.6%, and
samples analysed per day (311–523) now match or exceed validated suspects per day (256–506). The rate is
moved back **up to 0.585**; deaths **0.700 → 0.715** as the community share of confirmed deaths eased
from 69.2% to **63.8%** and North Kivu recorded **no swabbing failure at all**.

*Late reporting.* The eventually-reported-cohort basis is **kept**. Case `unreported_this_week` is
unchanged at **0.700** (the transfer-to-centre step, the binding constraint, is unchanged at 42–52%);
deaths improve **0.200 → 0.185** on the lower community-death share and North Kivu's complete swabbing.

*Spillover.* **The prior's ordering was confirmed in the sharpest possible way and its level was too
low.** No *neighbour* recorded a confirmed case in the seven days to the cutoff, so all nine neighbour
series scored as non-events, consistent with prior probabilities of 0.108 (Uganda) to 0.002 at +1. But
the outbreak did export — to **Kenya**, via a case that **spent 2–3 October in Kampala and Entebbe**.
The prior reasoning had flagged exactly this corridor (Beni → Kasindi/Bwera → Uganda) and had Uganda as
the modal neighbour; the realised event shows the corridor is live and that an infectious traveller
reached Uganda's capital. **Changed as a result:** Uganda's +4 importation probability rises
**0.300 → 0.360** and its hazard is **front-loaded** (0.30/0.60/0.83/1.00 rather than 0.20/0.47/0.74/1.00)
because the Kampala exposure is dated 2–3 October, so a Ugandan secondary case would most plausibly be
detected by ~24 October.

### 3.5 Central path — component model

The `+1` leg is **8 days** = the unreported Sunday 10-11 (nowcast **53**) + week 42 (12–18 Oct).
Legs `+2`..`+4` are weeks 43, 44, 45.

| Component | wk 39 | wk 40 | wk 41 (nc) | wk 42 | wk 43 | wk 44 | wk 45 |
|---|---|---|---|---|---|---|---|
| Ituri | 235 | 268 | **216** | 205 (×0.955) | 195 (×0.95) | 185 (×0.95) | 176 (×0.95) |
| North Kivu | 116 | 188 | **176** | 181 (×1.03) | 183 (×1.01) | 183 (×1.00) | 181 (×0.99) |
| Haut-Uélé + Tshopo + Bas Uélé + Sud Ubangi | 32 | 31 | **36** | 37 | 36 | 36 | 36 |
| **Total** | **383** | **487** | **≈428** | **423** | **414** | **404** | **393** |

Multiplier justification.
**Ituri ≈−5%/week.** The province's own four-week log-linear slope from the daily file is
Σ(x−x̄)(y−ȳ)/Σ(x−x̄)² = −0.365820/5 = **−0.073164 ⇒ −7.1%/week**, fitted current level **224**;
WHO's independent 21-day consolidation to 4 October gives **−21.2%**, i.e. (0.788)^(1/3) = 0.9240 ⇒
−7.6%/week. The multiplier is held **shallower than both** (−5%) for one measured reason: Ituri's matched
Mon–Fri positivity was **flat (17.97% → 17.69%) on a 14.1% smaller sample base**, so part of its
week-41 fall is reduced sampling rather than reduced transmission. Also holding it up: **Aru notified its
first case in 43 days on 10 October**, **Adja (10-06) and Logo (10-05) are active again** in the Mahagi
border belt, taking Ituri to **28 of 36 health zones (77.8%)**; safe-burial coverage ran only
**57.6–88.3%** with **21–32% of alerts failing daily on refusals**; ring opening was **53.8% (21 of 39)
with a strike of the teams at Bunia**; community engagement covers **only 14 of its 28 affected zones**,
with **Mandima and Rimba — 47% of notified cases — uncovered**; and the province transmitted no alert or
contact data on 8 and 10 October. Pulling it down: bed occupancy fell to **30.6–35.5% of 1 015 beds**,
recoveries continue (2 235 at 10-04 → 2 356 at 10-10, **+121 in six days**), and both the PARTNERS and
EBO-PEP trials continued every day.
**North Kivu ≈flat, decelerating from growth.** 116 → 188 → 176 with matched Mon–Fri positivity
**15.43% → 14.38%** on a **19.3% larger** sample base — growth that is increasingly *detection*, not only
transmission. Carried up at first (×1.03) because the province **reached 84.2% bed occupancy on
7 October** (saturation suppresses nothing but signals pressure), its ring opening ran **48.0–72.2%** with
mean IPC scorecards of only **31.6–37.8%** and no decontamination kits delivered, community-alert
notification was **26.8% on 4 October**, and its CFR is **57.1%** against Ituri's **46.3%** — the
signature of late detection. Flattened thereafter because capacity is being added against it: the Katwa
CTE enlargement was **completed on 5 October**, Matanda/ITAV and the Mabalako CTE are in place, and the
province acts on **100% of burial alerts with no swabbing failure at all**.
**Haut-Uélé + Tshopo + Bas-Uélé + Sud Ubangi ≈flat at 36.** Haut-Uélé is the most active of the four
(7 confirmations on 10 October alone; Wamba 10-10, Pawa 10-09) but has just received its **standardised
Isiro CTE (handed over 8 October)** and launched **frontline vaccination on 8 October**; Bas-Uélé has
**reactivated** (Dakwa newly affected 10-08, Ganga 10-09) but still has **no standards-compliant
treatment centre and no ambulance** and its **ERVEBO stock was exhausted from 8 October**; Tshopo is
sporadic (Makiso-Kisangani 10-10, Bafwasende now silent); Sud Ubangi has notified nothing since
22 September.

**Retrospective backfill allowance +4/week (cases), +2/week (deaths)** — cut from +5 because weeks 40
and 41 again recorded **exactly zero** retrospective additions (check 4) and because WHO has now
consolidated week 40 at figures **identical** to the series (check 5). A July-scale batch event (the
22 July reconciliation added 369 cases in one day) lives in the upper 90% leg only.

⇒ Adopted weekly medians: **423, 414, 404, 393**.
Ratios against the current 428: 423/428 = **0.9883**, 414/428 = **0.9673**, 404/428 = **0.9439**,
393/428 = **0.9182**. Week-on-week **0.9883, 0.9787, 0.9758, 0.9754** — mean
(393/428)^(1/4) = **0.98138, i.e. −1.9%/week**.
Implied Rt: ratio 0.9883 ⇒ r = ln(0.9883)/7 = −0.0016811 ⇒ Rt = exp(2.7778 × ln(1 − 0.0090782)) =
exp(2.7778 × (−0.0091196)) = exp(−0.0253322) = **0.975**; ratio 0.9754 ⇒ r = −0.0035604 ⇒
Rt = exp(2.7778 × ln(0.9807738)) = exp(2.7778 × (−0.0194132)) = exp(−0.0539255) = **0.948**.
**Median Rt ≈ 0.98 → 0.95** — inside the 0.75–1.12 envelope measured in §3.3 and close to its centre.
Daily rates 60.4, 59.1, 57.7, 56.1 cases/day against the current 61.1/day.
Four-week total 1 634 against 4 × 428 = 1 712, i.e. **−4.6%**.

**+1 leg (8 days):** 53 (Sunday 10-11 nowcast) + 423 (week 42) + 5 (backfill, 8/7 × 4) = **481**.
Cross-check: 8 days × 60.1 cases/day = 481 ✓.
**+2:** 414 + 4 = **418**. **+3:** 404 + 4 = **408**. **+4:** 393 + 4 = **397**.
Cumulative cases: 8 978 + 481 = **9 459**; + 418 = **9 877**; + 408 = **10 285**; + 397 = **10 682**.

### 3.6 Deaths (data-estimated death:case ratio)

Weekly deaths ÷ weekly new cases: 0.471 (wk36), 0.497, **0.467** (wk38), **0.501** (wk39),
**0.460** (wk40), **≈0.512** (wk41 nowcast; 188/375 = 0.5013 on the six observed days).
Two-week mean (224+219)/(487+428) = 443/915 = **0.48415**; three-week 635/1 298 = **0.48921**;
four-week (222+192+224+219)/(475+383+487+428) = 857/1 773 = **0.48337**.
Cumulative CFR 48.261% (09-20) → 48.329% (10-02) → **48.296%** (10-10) — flat.

**Path adopted: 0.485, 0.487, 0.488, 0.490.** The ratio is set at the two-/four-week mean with a very
slight upward drift, and the two mechanisms that set it now pull in *opposite* directions to last round:
* *Up:* deaths lag cases, so on a gently declining case curve the contemporaneous ratio drifts up — which
  is exactly what week 41's 0.512 (against week 40's 0.460) shows, the death cohort being drawn from
  week 40's larger 487.
* *Down (new this round):* the provincial mix no longer raises the ratio. Over 3–10 October the
  **incremental** death:case ratio was **Ituri 141/269 = 0.524** against **North Kivu 96/226 = 0.425** —
  the reverse of the cumulative provincial CFRs (46.3% vs 57.1%), because North Kivu is now detecting
  proportionally more living cases (its matched-window positives were 20 living / 5 deaths on 10 October)
  while Ituri's confirmations are increasingly made at death (**25 of 47 Ituri positives on 9 October were
  from deaths**). Since the component path shifts weight *toward* North Kivu (176/428 = 41.1% rising to
  181/393 = 46.1%), the mix term is now a **−0.005 drag**, offsetting most of the lag-driven rise.
*Other upward pressure:* the community share of confirmed deaths remains high and volatile — 70.3%
(7 Oct), 42.4%, 75.0%, 61.9% (10 Oct), **63.8% over the week**; Ituri burial coverage 57.6–88.3% with
21–32% failing on refusals; **245 health-worker cases and 47 health-worker deaths** at 4 October; the only
new Tshopo admission on 7 October was a nurse who died within three hours.
*Downward pressure:* recoveries 2 235 → 2 356 (**+121 in six days**); North Kivu burial coverage 100% with
no swabbing failure; Ituri bed occupancy at 31–36% of 1 015 beds; national occupancy 58.2% of 1 539 beds.

New deaths: **+1** = 31 (Sunday nowcast) + 423 × 0.485 (= 205.2) + 2 (backfill) = **238**
(leg ratio 238/481 = 0.495, above week 42's 0.485 because the Sunday itself carries 31/53 = 0.585, in
line with the historical Sunday death:case ratios 0.469–0.661). **+2** = 414 × 0.487 + 2 = 201.6 + 2 =
**204**. **+3** = 404 × 0.488 + 2 = 197.2 + 2 = **199**. **+4** = 393 × 0.490 + 2 = 192.6 + 2 = **195**.
Cumulative deaths **4 574, 4 778, 4 977, 5 172**; cumulative CFR 4 574/9 459 = **48.36%** →
4 778/9 877 = **48.37%** → 4 977/10 285 = **48.39%** → 5 172/10 682 = **48.42%** — a drift of only
+0.06 to +0.12 points against the anchor's 48.296%, the smallest CFR drift this forecast has carried,
because the lag effect and the mix effect now nearly cancel (§8.2).

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.126, ±0.253, ±0.385, ±0.524, ±0.674, ±0.842, ±1.036, ±1.282, ±1.645 for the 10%…90% intervals), with
a smaller σ on the upside than the downside in logs and explicit tail inflation at the 70%, 80% and 90%
levels.

**σ is calibrated to the measured weekly volatility of this series, not assumed.** The five observed
week-on-week log-ratios are ln(0.97610) = −0.0242, ln(0.83042) = −0.1860, ln(0.80632) = −0.2152,
ln(1.27154) = +0.2405, ln(0.87885) = −0.1288; mean **−0.06274**, Σ(deviations²) = 0.136240, sample
sd = √(0.136240/4) = **0.1846**. The `+1` leg contains a near-known Sunday (53 of 481), so its relative
sd is damped to (423/481) × 0.1846 ≈ **0.162**; adopted σ_down = **0.160**, σ_up = **0.145**. For deaths
the same calculation gives sd = √(0.096177/4) = **0.1551**, slightly *lower* than cases; death σ is
nevertheless set a little **above** the case σ at every horizon (0.175/0.155 at +1) because the death
channel carries a documented ascertainment backlog — 21–32% of Ituri burial alerts failing every day
7–10 October, the unrefreshed block of unallocated Ituri treatment-centre deaths — on top of the
case-side uncertainty it inherits through the death:case ratio.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% leg 351–757 around 481, ×0.73 to ×1.57): six of the seven days of
  week 41 are observed and reconcile **to the unit** against the laboratory positives (check 2), so only
  one day is nowcast and exactly one week is unobserved. σ grows to 0.255/0.225 at +2, 0.315/0.280 at +3
  and 0.355/0.305 at +4 — close to the √k accumulation of a random walk in logs, damped for mean
  reversion.
* Three identified mechanisms drive the tails rather than generic noise:
  (i) **Ituri's week-41 fall may be a sampling artifact** — it tested 14.1% less at an unchanged yield —
  so a rebound to 260–270/week is a live upper path, as is a repeat of the 3 October catch-up day
  (≈102 confirmations, +40 above a normal Saturday);
  (ii) **North Kivu is at 84.2% bed occupancy with 48% ring opening and 33% IPC scorecards**, and
  Bas-Uélé has reactivated with no treatment centre and no ambulance and an exhausted vaccine stock —
  live mechanisms for compounding in the upper tail;
  (iii) symmetrically, WHO's 21-day consolidation shows **−21.2% in Ituri, −19.0% in North Kivu and
  −22.0% in Haut-Uélé**, bed occupancy in the epicentre is only 31–36%, and recoveries are running at
  +20/day, so a renewed national decline of −15 to −20%/week is a genuine lower-tail path.
* **A July-scale retrospective reconciliation** sits in the hi90 leg only; its prior is low because WHO
  has just consolidated week 40 at figures identical to the series.

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (8 d) | 351 | 432 | **481** | 530 | 757 |
| cases +2 | 256 | 352 | **418** | 486 | 787 |
| cases +3 | 224 | 330 | **408** | 493 | 880 |
| cases +4 | 198 | 310 | **397** | 494 | 962 |
| deaths +1 (8 d) | 170 | 212 | **238** | 264 | 387 |
| deaths +2 | 122 | 170 | **204** | 240 | 397 |
| deaths +3 | 106 | 159 | **199** | 243 | 443 |
| deaths +4 | 95 | 151 | **195** | 245 | 488 |

Worked cumulative example at +4 (cases): lo90 = 8 978 + (351+256+224+198) = 8 978 + 1 029 = **10 007**;
median = 8 978 + (481+418+408+397) = 8 978 + 1 704 = **10 682**; hi90 = 8 978 + (757+787+880+962) =
8 978 + 3 386 = **12 364**.

**Scenario anchoring of the 90% legs.** A sustained **−20%/week** from 428 gives week 42 = 342 and a +1
leg of 53 + 342 = **395**, between lo80 (384) and lo70 (408) — about the 24th percentile; it gives weeks
42–45 of 342, 274, 219, 175 and a +4 leg of **179**, just below lo90 (198), about the 4th percentile.
A repeat of week 40's **+27.2%** gives week 42 = 544 and a +1 leg of **597**, between hi70 (570) and
hi80 (626) — about the 76th percentile. Implied sustained weekly ratios read off the +4 leg:
(194/428)^(1/4) = **0.816 (−18.4%/week)** at lo90 and (958/428)^(1/4) = **1.222 (+22.2%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at +4:** lo90 4 829/10 007 = **48.26%**,
lo50 5 028/10 402 = **48.34%**, median **48.42%**, hi50 5 328/10 981 = **48.52%**,
hi90 6 051/12 364 = **48.94%** — all bracketing the observed 48.296%, inside the provincial envelope
(**46.3% Ituri – 57.1% North Kivu**) and far below the known-outcome CFR (**64.79%**).

## 4. Turning points (`forecasts/all/turning_points/2026-10-13.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 586 → 572 → 475 → 383 → **487** →
**≈428**; week-on-week ratios **0.976, 0.830, 0.806, 1.272, 0.879**; Rt proxies **0.75** (1 wk), **1.12**
(2 wk), **0.93** (3 wk), **0.85** (4 wk), **0.87** (5 wk); six-week log-linear **−6.3%/week**, four-week
log-linear **−0.7%/week**; the two-week-block rate is **+3.3%/week**. The matched-window test
(§3.2) puts the *real* week-on-week change at about **−5%** on an identical sample base, with Ituri's
headline −19.4% substantially a sampling-volume effect and North Kivu's level sustained on a 19% larger
testing base at falling yield. *Deaths:* weekly confirmed deaths 276 → 284 → 222 → 192 → **224** →
**≈219**; ratios **1.029, 0.782, 0.865, 1.167, 0.978**; measured weekly log-sd **0.155** against cases'
**0.185**. The death series is currently drawn from week 40's larger case cohort, which is why its ratio
to cases rose to 0.512 while cases fell.

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now
(W(0) = 428 cases, 219 deaths), not by the extreme touched; up-then-down paths are `plateau`.

* `continued_trend`: the present regime persists. The honest description of the present regime is a
  **shallow decline measured over three to six weeks** (−6.3%/week on six weeks, −0.7% on four,
  −3.4%/week geometric on three, ≈−5%/week on the matched-window test), i.e. a **sustained weekly ratio
  in [0.92, 0.99]**. Levels (cases): +1 [394, 424], +2 [362, 420], +3 [333, 415], +4 [307, 411];
  (deaths): +1 [202, 217], +2 [185, 215], +3 [171, 212], +4 [157, 210].
* `plateau`: the decline is **arrested** — endpoint above the continued band but no higher than
  **1.10 × W(0)** (cases ≤ 471, deaths ≤ 241). Up-then-down and down-then-back-up paths land here.
* `reacceleration`: endpoint **> 1.10 × W(0)** (cases > 471, deaths > 241).
* `peak_decline`: a decisive steepening into sustained extinction dynamics — endpoint **below** the
  continued band's floor, i.e. a sustained rate steeper than −8%/week. The outbreak's own peak is behind
  it (WHO records the seven-day average peaking in mid-August at >90/day), so this regime reads as *the
  post-peak decline resuming decisively*.

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles is converted
to the weekly rate W(+k) by subtracting the parts of the leg that are not week W(+k): at `+1`,
W(+1) = leg − 58 (the 53-case Sunday nowcast plus the 5-case backfill); at `+2..+4`, W(+k) = leg − 4
(backfill). The four regimes are then read off as the probability mass in each level band, so **every
path is classified, not just the median**. Worked examples (cases):

* **+1:** the W(+1) ladder (5th…95th) is 293, 326, 350, 362, 374, 384, 394, 404, 413, **423**, 432, 441,
  451, 461, 472, 486, 512, 568, 699. P(W < 394) = **0.350** exactly (394 is the 35th percentile).
  P(W ≤ 424) interpolates between the 50th (423) and 55th (432): 0.50 + (1/9) × 0.05 = **0.5056**, so raw
  `continued_trend` = 0.5056 − 0.350 = **0.1556**. P(W ≤ 471) between the 70th (461) and 75th (472):
  0.70 + (10/11) × 0.05 = **0.7455**, so raw `plateau` = **0.2399** and raw `reacceleration` =
  **0.2545**. Sum 1.0000 ✓.
* **+4:** ladder 194, 235, 268, 288, 306, 324, 341, 358, 375, **393**, 410, 427, 446, 467, 490, 518, 577,
  688, 958. P(W < 307) = 0.25 + (1/18) × 0.05 = **0.2528**; P(W ≤ 411) = 0.55 + (1/17) × 0.05 =
  **0.5529** ⇒ raw `continued_trend` **0.3001**; P(W ≤ 471) = 0.70 + (4/23) × 0.05 = **0.7087** ⇒ raw
  `plateau` **0.1558**, raw `reacceleration` **0.2913**. Sum 1.0000 ✓.

Two documented adjustments to the raw level-based reading:
1. **Shape correction (+2..+4).** A level-only rule mis-classifies paths that dip below the band and
   rebound into it, or that stall and then resume: by the specification these are `plateau`. The share of
   in-band paths reaching the band via a mid-window reversal is taken as **0 / 8% / 14% / 20%** of the
   `continued_trend` mass and **0 / 5% / 8% / 10%** of the `peak_decline` mass at +1/+2/+3/+4 (growing
   with the number of intermediate weeks) and moved to `plateau`. At +4 (cases): 0.3001 × 0.20 = 0.0600
   and 0.2528 × 0.10 = 0.0253 moved ⇒ ct 0.2401, pd 0.2275, pl 0.2411, re 0.2913.
2. **Sustainment qualifier at +1.** A single steep week cannot establish "a peak then *sustained*
   decline", so **0.09** of the raw +1 `peak_decline` mass (0.350 → 0.260) is returned to
   `continued_trend` (0.1556 → 0.2456), and **0.03** of `reacceleration` is moved to `plateau` (a
   one-week catch-up day like 3 October reads as a stall, not a regime change).

**DRC cases:** `continued_trend` **0.25 / 0.21 / 0.23 / 0.24**; `plateau` **0.27 / 0.22 / 0.23 / 0.24**;
`peak_decline` **0.26 / 0.28 / 0.25 / 0.23**; `reacceleration` **0.22 / 0.29 / 0.29 / 0.29**
(each set sums to 1.00; `any_substantial_change` **0.75 / 0.79 / 0.77 / 0.76**).

**DRC deaths** are derived the same way from their own leg ladders (W(+1) = leg − 33 to strip the Sunday
nowcast and backfill; leg − 2 thereafter). Worked example at +1: the ladder is 137, 153, 166, 172, 179,
184, 189, 195, 200, **205**, 210, 215, 220, 225, 231, 238, 253, 283, 354; P(W < 202) = 0.45 +
(2/5) × 0.05 = **0.47**, P(W ≤ 217) = 0.60 + (2/5) × 0.05 = **0.62**, P(W ≤ 241) = 0.80 + (3/15) × 0.05 =
**0.81** ⇒ raw ct 0.15, pl 0.19, pd 0.47, re 0.19. The high raw `peak_decline` is an artifact of the
death:case ratio reverting from week 41's 0.512 to 0.485, which mechanically pushes week 42's median to
205 near the band floor; **0.12** is therefore moved from `peak_decline` to `continued_trend` and
**0.02** from `reacceleration` to `plateau` at +1, and a further **0.03** (at +2) and **0.02** (at +3) are
moved from `peak_decline` to `continued_trend` because deaths lag a near-flat case curve and cannot fall
much faster than cases for long (the case-side `peak_decline` is only 0.28 and 0.25 at those horizons).
The +2..+4 shape correction is then applied as for cases. Result: `continued_trend`
**0.27 / 0.24 / 0.24 / 0.24**; `plateau` **0.21 / 0.20 / 0.22 / 0.24**; `peak_decline`
**0.35 / 0.32 / 0.29 / 0.26**; `reacceleration` **0.17 / 0.24 / 0.25 / 0.26**;
`any_substantial_change` **0.73 / 0.76 / 0.76 / 0.76**.

All values are interior; the series are point-in-time and **not** monotone (case `continued_trend` dips
at +2 and recovers; case `peak_decline` crests at +2), which the specification permits. **No regime
exceeds 0.35 for deaths or 0.29 for cases** — the distribution is deliberately flat, and last round's
outcome (week 41 at 428, inside the prior's `continued_trend` band; deaths at 219, inside its `plateau`
band) justifies keeping it so. The metric-specific asymmetry is the main substantive statement: for
**cases** the modal regime at +2..+4 is `reacceleration` (0.29), because the median path sits only
1–2 points below the plateau line and the upper tail is fed by Ituri's sampling-driven dip and North
Kivu's saturated capacity; for **deaths** the modal regime at every horizon is `peak_decline`
(0.35 → 0.26), because the death:case ratio is at the top of its observed range (0.512 against a
four-week mean of 0.483) and its reversion alone produces a sustained fall faster than −8%/week.

## 5. Spillover (`forecasts/all/spread/2026-10-13.csv`)

`source_countries = DRC`. Nine land-border neighbours + `ANY_NEIGHBOUR`. **WHO's rapid risk assessment as
of 4 October 2026** is the newest and is unchanged in level: risk of further spread **very high within
DRC**, **high for neighbouring countries sharing land borders**, low elsewhere — but it now adds that
**the outbreak has extended to Kenya, the fourth country affected after Uganda and France**, which
"further underscores the regional and international dimensions of the outbreak", and that the outbreak
"remains uncontrolled despite expanded response capacity". Africa CDC's **4 October** recategorisation:
**DRC and Kenya both Priority 1A** (Kenya promoted from Priority 2 after confirming an imported case);
**Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda remain 1B**; **Angola, Ethiopia,
Tanzania, Zambia Priority 2**; ten of the eleven high-priority countries have completed repeat readiness
assessments, **average score 61% against 55% previously**.

**The decisive new evidence is the Kenya export, because of how it travelled.** The case — a 40-year-old
Kenyan resident of DRC — went **Buta (Bas-Uélé) → Kisangani (Tshopo, arriving 20 September, where onset
was noted) → Beni (North Kivu, 1 October, overnight) → Kampala by road (2 October, overnight) → Entebbe
→ Nairobi (3 October)**, was confirmed on 5 October and died the same day. **28 contacts (family and
health-care workers) are listed and a further 23 flight passengers and crew are being traced, with
investigations running in DRC, Uganda and Kenya.** This is a *realised* exposure inside Uganda, dated
2–3 October, by an infectious traveller who used precisely the corridor the previous rounds had flagged.

Terminal (+4, the 26 days from the 2026-10-13 cutoff to 2026-11-08) importation probabilities and their
in-repo drivers:

* **Uganda 0.360** (prior round 0.300) — the largest move, and the only one driven by a dated event.
  *Precedent:* 20 confirmed cases, **15 imported, 5 local**; plus the 2–3 October Kampala/Entebbe transit
  above. *Up:* every Uganda-facing North Kivu zone notified in October — **Beni, Butembo, Katwa, Mabalako,
  Kalunguta, Musienene, Lubero, Manguredjipa, Oicha all 10-10**, **Mutwanga (the Kasindi–Bwera crossing
  zone) 10-09**, Vuhovi 10-08, Masereka 10-07, Kyondo/Biena/Alimbongo 10-06 — with the province at
  **176–188 cases/week**, **84.2% bed occupancy on 7 October**, ring opening 48–72% and IPC scorecards
  31.6–37.8%; on the Ituri side **Aru notified its first case in 43 days on 10 October** and **Adja
  (10-06)** and **Logo (10-05)** are active again in the Mahagi/Lake Albert border belt; traveller volumes
  ran **234 857–268 489 per day** at 96.8–97.9% screened, with **1.4–2.4% refusing screening** and
  point-of-entry transfer of validated alerts at **0.0% on 9 October and 20.0% on 10 October** (refusals
  and no places at Mambasa). *Down:* Uganda is `ended` with **111 case-free days**, 0 active contacts,
  831/831 completed and **2 242 persons tested for 20 cases (0.89% positivity)**; Priority 1B with a
  completed readiness assessment and contingency plan, task forces activated in all 31 high-risk
  districts and mobile laboratories at Bwera and Arua. *Base rate:* 0 events in **15.857 weeks** ⇒
  Jeffreys weekly hazard 0.5/(15.857 + 0.5) = **0.030568** ⇒ over 26 d = 3.7143 weeks,
  1 − exp(3.7143 × ln 0.969432) = 1 − exp(−0.115311) = **0.1089**; lifted roughly 3.3-fold for the
  realised Kampala exposure with 51 persons under trace, the corridor's intensity and the 15-import
  precedent, trimmed for the border posture ⇒ **0.360**. P(local | imported) = **0.40** (5 local followed
  15 imports — the only data-anchored ratio in this file) ⇒ local **0.144**.
* **South Sudan 0.195** (prior 0.185) — up slightly. *Up:* **Aru (Ituri), which abuts South Sudan as well
  as Uganda, reactivated on 10 October after 43 days**; Haut-Uélé is the most active of the extension
  provinces (Wamba 10-10, Pawa 10-09, Boma Mangbetu 10-07; **7 confirmations on 10 October alone**);
  **Bas-Uélé reactivated with Dakwa newly affected (10-08) and Ganga (10-09)** and the Kenya export
  originated in **Buta (Bas-Uélé)**, demonstrating that the northern provinces generate long-distance
  travellers; Haut-Uélé's measurement is weak (only three of its seven health zones transmitted IPC data
  on 9 October; Boma Mangbetu and Pawa reporting weak). *Down:* **Dungu — the zone bordering South Sudan
  — has not notified since 18 September (22 days)**; the **standardised Isiro treatment centre was
  officially handed over by WHO on 8 October** and **frontline vaccination launched in Mayogo on
  8 October** (399 of 858 pre-registered by 10 October); Priority 1B, completed contingency plan,
  regional deployments. Local ratio 0.36 ⇒ **0.070**.
* **Central African Republic 0.120** (prior 0.108) — up. **Bas-Uélé has reactivated**: Dakwa was the only
  newly affected health zone nationally in the period (10-08), Ganga notified 10-09, and the province's
  last confirmed case moved from 26 September to **9 October**. Bas-Uélé still has **no
  standards-compliant treatment centre and no ambulance** on each of 7–10 October, its suspected cases
  being admitted to the non-standard transit centres of Bondo, Viadana, Buta, Dakwa, Ganga, Poko, Titule,
  Likati and Aketi, and its **ERVEBO stock was exhausted from 8 October**. Against that, Sud Ubangi
  (facing CAR and RoC on the Ubangi) has notified nothing since **22 September** and transmitted no data
  at all on several October days. Priority 1B, completed contingency plan. Local ratio 0.35 ⇒ **0.042**.
* **Republic of the Congo 0.095** (prior 0.090) — marginally up. The Ubangi driver is weaker (Bulu silent
  since 22 September) but **the Kisangani river hub is active and demonstrably exports**: Makiso-Kisangani
  notified **10-10**, Kabondo 10-09, Mangobo 10-08, and **the Kenya case was symptomatic in Kisangani from
  20 September to 1 October** — the clearest in-repo demonstration that the Tshopo hub feeds long-distance
  movement. Tshopo's ambulance services remain a stated constraint. *Offsets:* Priority 1B, completed
  contingency plan, Bafwasende now `silent`, Lubunga and Wanie-Rukula `ended`. Local ratio 0.32 ⇒
  **0.030**.
* **Rwanda 0.085** (prior 0.082) — marginally up. **Goma remains `ended`** (25 May) and **South Kivu
  `ended`** (29 May), but North Kivu's southern frontier zones are all active — **Lubero and
  Manguredjipa and Musienene 10-10**, Alimbongo and Biena 10-06, Kayna 10-02 — and the province is at
  17 of 34 zones with saturated beds. Priority 1B, completed contingency plan. Local ratio 0.35 ⇒
  **0.030**.
* **Burundi 0.044** (prior 0.042) — marginally up for the same southward-creep reason; adjacent South
  Kivu is still `ended` with no recent transmission, so the lift is small. Priority 1B, completed
  contingency plan. Local ratio 0.36 ⇒ **0.016**.
* **Tanzania 0.021, Zambia 0.014, Angola 0.010** (prior 0.020 / 0.013 / 0.010). No affected zone adjacent
  (South Kivu `ended`; Bas-Uélé and Sud Ubangi are remote from all three; Angola's DRC border provinces
  are unaffected); all three are Priority 2 with completed readiness assessments. Local
  **0.007 / 0.004 / 0.003**.

**Drivers I could not assess** and have therefore carried only as a structural prior, flagged: the
*sensitivity of neighbour detection*, which sets the local:imported ratio at 0.30–0.36 for every
neighbour except Uganda (whose 0.40 is data-anchored at 5 local per 15 imports); the actual volume of
informal crossings on the Ubangi and on the Dungu–South Sudan frontier (no in-repo data); neighbour-side
testing volumes other than Uganda's 2 242; and the outcome of the 51 persons under trace in Uganda and
Kenya, which is pending at the cutoff.

**Hazard accumulation.** The event window runs from the **information cutoff** (2026-10-13), so the
elapsed-day fractions at +1..+4 are 5/26 = 0.192, 12/26 = 0.462, 19/26 = 0.731, 1.000. Weights adopted
for the eight neighbours without a dated exposure: **0.20 / 0.47 / 0.74 / 1.00** for `imported_case` and
**0.16 / 0.42 / 0.71 / 1.00** for `local_transmission` (the lag reflects that a local case requires an
import plus a generation interval). **Uganda is front-loaded**: the Kampala/Entebbe exposure is dated
2–3 October, so with an incubation period running to about three weeks a Ugandan secondary case would
most plausibly be detected by ~24 October — weights **0.30 / 0.60 / 0.83 / 1.00** for `imported_case` and
**0.22 / 0.52 / 0.80 / 1.00** for `local_transmission`.

**`ANY_NEIGHBOUR` = 1 − Π(1 − p_i)**, under an assumption of **approximate conditional independence**:
the nine hazards act on nine different frontiers, corridors and health-zone clusters, and the one common
driver — national prevalence and its border-province composition — is already embedded in each `p_i`, so
the residual dependence is weak and positive. Weak positive dependence would shade `ANY` marginally down;
the values are therefore a mild upper estimate within the stated bounds.
Imported **0.208 / 0.410 / 0.554 / 0.657** (Σp_i = 0.225 / 0.492 / 0.731 / 0.944; max p_i = 0.108 /
0.216 / 0.299 / 0.360); local **0.064 / 0.152 / 0.235 / 0.304** (Σp_i = 0.066 / 0.161 / 0.258 / 0.346;
max p_i = 0.032 / 0.075 / 0.115 / 0.144). Worked example at +4 imported:
Π(1−p_i) = 0.990 × 0.956 × 0.880 × 0.905 × 0.915 × 0.805 × 0.979 × 0.640 × 0.986 = **0.34299** ⇒ ANY =
**0.65701 → 0.657**, and 0.360 ≤ 0.657 ≤ 0.944 ✓. Every series is non-decreasing, `local ≤ imported` for
each neighbour and for the aggregate at every horizon, and all probabilities are interior (0.001–0.657).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-10-13.csv`)

Signals triangulated for DRC at **2026-10-10**:

1. **Observed-vs-plausible CFR.** Reported 4 336/8 978 = **48.296%**. Provincial spread **46.30% (Ituri**,
   the best-ascertained province by laboratory decentralisation and bed base, 1 015 beds at 31–36%
   occupancy) to **57.09% (North Kivu**, 84.2% occupancy on 7 October). Taking death ascertainment
   **0.715** and a true CFR of **40%**: true deaths = 4 336/0.715 = **6 064.3**; true cases =
   6 064.3/0.40 = **15 160.8**; case reporting rate = 8 978/15 160.8 = **0.5922**. At a true CFR of 38%:
   15 958.7 ⇒ **0.5626**. At 42%: 14 438.8 ⇒ **0.6218**. Central **0.56–0.62**, midpoint **0.59**.
2. **The decisive positive move: positivity fell while testing rose.** Pooled matched Monday–Friday over
   Ituri and North Kivu: samples **1 798 → 1 796 (−0.1%)**, positives **304 → 288 (−5.3%)**, positivity
   **16.91% → 16.04%**; nationally samples **1 957 → 2 048 (+4.6%)**, positives **326 → 311 (−4.6%)**,
   positivity **16.66% → 15.19% (−8.8%)**. This directly reverses the signal that drove last round's
   downgrade to 0.565.
3. **Sampling has caught up with the suspect pipeline.** Validated suspected cases per day ran **256
   (4 Oct), 498, 494, 506, 270, 473, 310 (10 Oct, Ituri absent)** while samples analysed ran
   **331, 311, 523, 393, 390, 431, 445** — i.e. samples now match or exceed validated suspects on most
   days, against last round's 270–474 samples versus 283–514 suspects. The sample-*collection* bottleneck
   has eased.
4. **Case-finding effort is intact and high.** **17 005 alerts over 28 September – 4 October, 2 429/day,
   +14%**; verification **97.1–100%** on every day 4–10 October; **100% of validated suspected cases
   investigated** on 4, 5, 6, 7, 8 and 10 October.
5. **The isolation step is stable, not improving.** Transfers of investigated suspects to transit or
   treatment centres: **112/256 = 43.8% (4 Oct), 256/494 = 51.8% (6 Oct), 114/270 = 42.2% (8 Oct),
   143/310 = 46.1% (10 Oct)** — the same ~50% band as last round.
6. **Contact follow-up improved.** **79.7% (4 Oct), 82.0, 80.0, 83.5, 83.1, 81.0% (10 Oct)** against
   73.1–82.0% last round; WHO's week-to-4-October average **78.5%** on a workload of **30 906/day**. Still
   no province reaches the 95% threshold, and North Kivu was the weakest every day.
7. **Ring opening and IPC remain weak.** Ituri opened only **21 of 39 rings (53.8%)**, which INSP
   attributes partly to **a strike of the teams at Bunia**. North Kivu ran **65.8 / 48.0 / 56.5 / 72.2%**
   on 7–10 October with mean IPC scorecards of **31.6 / 33.0 / 33.2 / 37.8%**, household decontamination
   of 23–35% and **no kits delivered at all**.
8. **Community-level reporting is thin.** North Kivu notified **201 of 750 expected community alerts
   (26.8%) on 4 October**, 269/650 (41.4%) on 7 October and 396/650 on 10 October; in Ituri **only 14 of
   28 affected health zones are covered (50%)** and INSP records for 10 October that **Mandima and Rimba
   together account for 47% of the notified cases left uncovered**.
9. **Post-mortem confirmation is still about a third of detection**: roughly **120 of the 375** week-41
   confirmations (**32.0%**) were community deaths confirmed by post-mortem swab.
10. **Bodies still escape ascertainment in the epicentre, but less than last round.** Ituri safe-burial
    coverage ran **88.3% (4 Oct), 61.5, 78.0, 73.6, 57.6, 62.6, 64.8% (10 Oct)** — mean ≈ 69% — with
    **22 of 106 alerts failing on 7 October (20.8%), 32 of 99 on 8 October (32.3%), 26 of 91 on 9 October
    (28.6%) and 23 of 108 on 10 October (21.3%)**, all on refusals at Bambu, Mambasa, Mangala, Fataki,
    Mandima, Komanda, Nyankunde, Mongbwalu and Nia-Nia. **North Kivu is the counter-example: all alerts
    acted on and no swabbing failure at all.**
11. **Whole pillars dropped out.** **Ituri transmitted no updated alert or contact data for 8 and
    10 October**, so the national alert and contact figures of those days exclude the province holding
    about three-quarters of cumulative cases; Sud Ubangi was likewise absent; **point-of-entry transfer of
    validated alerts was 0.0% on 9 October and 20.0% on 10 October**.
12. **Health-worker infections continue** — **245 health-worker cases and 47 deaths** at 4 October; three
    of North Kivu's confirmed cases on 9 October were frontline personnel (10.0%) and **14 of 77 staff
    assessed on 10 October (18.2%) were classified as high-risk exposed** — evidence of continuing
    undetected exposure. **Compassionate ERVEBO vaccination expanded** (8 497 vaccinated across 15 health
    zones in five provinces at 4 October; Haut-Uélé launched 8 October), but **Bas-Uélé's stock was
    exhausted from 8 October**, and WHO guidance still states ERVEBO should not be used programmatically
    for BDBV, so no ascertainment credit is taken.

**Signals I could not assess:** no in-repo estimate of the fraction of infections that are
paucisymptomatic and never present; no serosurvey; no capture–recapture; no explicit onset-to-report
delay distribution (bearing on §7); and no denominator for suspected cases never tested, since the
suspected-case columns of the daily file are stale at 2026-08-04.

⇒ **DRC cases `reporting_rate` 0.585** (50% 0.480–0.672; 90% 0.375–0.782) ⇒ `underreporting_rate`
**0.415** (0.328–0.520; 0.218–0.625) and `underreporting_factor` **1.71** (1.49–2.08; 1.28–2.67).
An **improvement** on last round's 0.565: signals 2, 3, 4 and 6 are positive and directly reverse the two
that drove the downgrade, while 7, 8, 10 and 11 remain negative; the CFR triangulation independently
centres on 0.59. The median is set just below the CFR central because the CFR route is insensitive to a
simultaneous move in case *and* death detection.

**DRC deaths `reporting_rate` 0.715** (0.635–0.788; 0.520–0.888) ⇒ **0.285** (0.212–0.365; 0.112–0.480)
and factor **1.40** (1.27–1.57; 1.13–1.92). A marginal improvement on last round's 0.700: the community
share of confirmed deaths eased **69.2% (wk 40 Mon–Fri) → 63.8% (wk 41)**, North Kivu acts on 100% of
burial alerts with **no swabbing failure at all**, and Ituri's coverage peaked at 88.3% on 4 October.
Held down by the 21–32% of Ituri burial alerts failing on refusals on every one of 7–10 October, by the
unrefreshed block of unallocated Ituri treatment-centre deaths, and by Ituri's absent reporting on 8 and
10 October.

Factor legs mirror correctly: 1/0.585 = **1.71** (median), 1/0.672 = **1.49** is the *lo50*,
1/0.480 = **2.08** the *hi50*, 1/0.782 = **1.28** the *lo90*, 1/0.375 = **2.67** the *hi90*; and for
deaths 1/0.715 = 1.40, 1/0.788 = 1.27, 1/0.635 = 1.57, 1/0.888 = 1.13, 1/0.520 = 1.92.

**Arithmetic closure.** Implied true CFR = (4 336/0.715)/(8 978/0.585) = 6 064.3/15 346.2 = **39.52%**
against the reported 48.296%; and 0.39517 × (0.715/0.585) = 0.39517 × 1.222222 = **0.48299** ≈ the
observed 0.48296 (rounding) — the reported CFR is exactly the true CFR times the death:case ascertainment
ratio. Last round the pair was 0.700/0.565 = 1.23894 with an implied true CFR of 39.01%; this round the
ascertainment ratio **narrows to 1.22222** (case detection recovered faster than death detection) and the
implied true CFR eases **39.0% → 39.5%**, comfortably below the outbreak's reported provincial range
(46.3%–57.1%) and far below its 64.79% known-outcome CFR.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast). Had it applied, the "Uganda ≤ DRC"
constraint would have been **violated**: 2 242 persons tested for 20 confirmed cases (0.89% positivity)
with 831/831 contacts completed implies a reporting rate near 0.90, far above DRC's 0.585. Emitting no
Uganda row is the coherent choice, not an omission.

## 7. Late reporting for the 2026-10-11 cohort (`forecasts/all/future_underreporting/2026-10-13.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **5–11 October 2026**, restricted to those that will *eventually* be reported as confirmed.
All three quantities are fractions **of that eventually-reported cohort** — which is what makes the
specification's coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid.
This is the basis used in the last three rounds and it is retained unchanged.

**Right-truncation as seen on 2026-10-13.** Six of the cohort's seven days are covered by reports
(`screened_reports.json`: INSP dailies through data date **10 October**, screened 12 October); there is
**no report of any kind for data dates 11 or 12 October**. But the binding truncation for an
**onset-dated** cohort is not the missing bulletin — INSP publishes daily and the 11–12 October bulletins
will exist, they are merely unscreened — it is the **onset-to-confirmation delay**, because a case with
onset on, say, 9 October is not confirmed until its alert, verification, investigation, sampling and
laboratory result have run.

**Delay evidence actually available in the repo (and what is missing).**
* *Fast upstream steps:* alert verification **97.1–100%** on every day 4–10 October and **100% of
  validated suspected cases investigated** on 4, 5, 6, 7, 8 and 10 October.
* *The slow step, unchanged from last round:* transfers of investigated suspects to transit or treatment
  centres ran **43.8% / 51.8% / 42.2% / 46.1%** (4, 6, 8, 10 October), so roughly half of investigated
  suspects are still not sampled in a centre on the day of investigation.
* *A new drag at the margins:* **point-of-entry transfer of validated alerts was 0.0% on 9 October and
  20.0% on 10 October**, with two validated live alerts refused admission at Mambasa for lack of places
  on both days; Ituri transmitted no alert or contact data on 8 and 10 October.
* *Laboratory turnaround is not the constraint:* 311–523 samples analysed per day against WHO's recorded
  capacity above 4 700/day across 26 laboratories, 16 of them near-point-of-care.
* *About a third of confirmations are made at death:* roughly **120 of 375 (32.0%)** of week-41
  confirmations were community deaths confirmed by post-mortem swab, so for that third the
  onset-to-confirmation delay is essentially the onset-to-death interval.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curve below is a structural construction anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and is flagged as the largest
  single judgement in this deliverable.

**Case delay curve adopted** (cumulative share of an onset cohort confirmed within *d* days of onset),
**unchanged from last round because the binding transfer step is unchanged**:
F(0)=0.025, F(1)=0.080, F(2)=0.165, F(3)=0.280, F(4)=0.400, F(5)=0.520, F(6)=0.620, F(13)=0.945,
F(20)=0.985, F(27)=0.993, F(34)=0.9975 (median ≈ 4.8 days). Averaging over the seven onset days of the
cohort (onset on day j has 7 − j days available at the week's end):
share confirmed by **2026-10-11** = (0.620+0.520+0.400+0.280+0.165+0.080+0.025)/7 = 2.090/7 = **0.2986 →
0.300** ⇒ `unreported_this_week` = **0.700**.
By the end of **+1** the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.046429/day) gives 0.6664, 0.7129, 0.7593, 0.8057, 0.8521, 0.8986, 0.9450, mean 5.640/7 =
**0.806**. By **+2** (14–20 days, step 0.0057143) the mean is 6.775/7 = **0.968**; by **+3** (21–27, step
0.0011429) 6.927/7 = **0.990**; by **+4** (28–34, step 0.00064286) 6.969/7 = **0.996**.
⇒ `still_unreported_fraction` **0.194 / 0.032 / 0.010 / 0.004** and `late_report_fraction`
**0.506 / 0.162 / 0.022 / 0.006**.
Identity on the median scenario: 0.506 + 0.162 + 0.022 + 0.006 + 0.004 = **0.700** ✓

**Death delay curve adopted.** Deaths are dated by date of death and split **≈36.2% facility / ≈63.8%
community** (week 41: ~120 of 188 community). A facility death is a death in an already-confirmed patient
and enters the same day's bulletin (F(0) ≈ 0.85); a community death requires a post-mortem swab and a
result, and Ituri's burial coverage averages ~69% with 21–32% of alerts failing daily while North Kivu
swabs 100% without failure (F(0) ≈ 0.25, F(1) ≈ 0.59, F(2) ≈ 0.81). Blending at 0.362/0.638:
F(0)=0.4672, F(1)=0.7131, F(2)=0.8643, F(3)=0.9176, F(4)=0.9460, F(5)=0.9625, F(6)=0.9716 ⇒ same-week
share = 5.8422/7 = **0.8346 → 0.815** after a trim for the daily Ituri refusal failures and for the two
days on which Ituri transmitted nothing ⇒ `unreported_this_week` = **0.185**.
The cohort's cumulative reported shares are then **0.815 (week end), 0.962 (+1), 0.982 (+2), 0.991 (+3),
0.996 (+4)** ⇒ `still_unreported_fraction` **0.038 / 0.018 / 0.009 / 0.004** and `late_report_fraction`
**0.147 / 0.020 / 0.009 / 0.005**. Identity: 0.147+0.020+0.009+0.005+0.004 = **0.185** ✓

**Why deaths are much less truncated than cases, and why the gap widened again this round:** the death
cohort is indexed by an event that is itself the detection trigger for roughly two thirds of it and that
occurs inside a treatment centre for the other third, whereas the case cohort is indexed by an event
(onset) that precedes every step of the detection cascade. The gap widened — deaths improved from 0.200
to 0.185 while cases were unchanged at 0.700 — because the **community share of confirmed deaths fell
from 69.2% to 63.8%** and because **North Kivu recorded no swabbing failure at all**, while the case-side
bottleneck (the ~46% transfer rate) did not move.

**Intervals.** Quantiles are built from 19 scenarios indexed by the delay-curve speed (median 3.5 days at
the fast end, 7.5 days at the slow end) with a second, orthogonal driver for tail shape (fast laboratory
catch-up versus a dragged backlog — the latter evidenced by the daily Ituri burial refusals, the collapsed
point-of-entry transfers and Bas-Uélé's missing treatment centre and ambulance, the former by the
>4 700/day spare laboratory capacity and the 100% investigation rates). Because the map from scenario to
*incremental* `late_report_fraction` is non-monotone (a slower curve both delays and flattens the
arrivals), the identities hold exactly on each scenario but only approximately at the quantile level, as
the specification allows. `still_unreported_fraction` is non-increasing in k **at every quantile level**
(e.g. cases hi90 0.344 ≥ 0.117 ≥ 0.052 ≥ 0.031; deaths hi90 0.142 ≥ 0.078 ≥ 0.047 ≥ 0.032; cases lo90
0.101 ≥ 0.011 ≥ 0.003 ≥ 0.001) and never exceeds `unreported_this_week` at the same level. All fractions
lie in [0, 1]. The case bands are marginally narrower than last round's because six of the cohort's seven
days are report-covered (against five last round).

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive
   distribution** as the Numbers file: each of the 19 leg quantiles is converted to a weekly rate
   (subtracting 58 at +1 to strip the 10-11 Sunday nowcast and the backfill; subtracting 4 thereafter)
   and the mass in each level band is summed — every path is classified, not the median (§4 shows the +1
   and +4 case arithmetic and the +1 death arithmetic in full). The median path's weekly ratios (0.9883,
   0.9787, 0.9758, 0.9754; Rt ≈ 0.98 → 0.95) sit **inside the `continued_trend` band at every horizon**,
   which is why `continued_trend` is never below 0.21 — yet it is never modal either, because the band is
   narrow (a 7-point window in weekly ratio) against a measured weekly log-sd of 0.185. **Changed from
   last round:** W(0) moves 450 → **428** and the continued band from [0.90, 0.99] to **[0.92, 0.99]**
   because the measured trend steepened slightly (six-week fit −6.3%/week); `reacceleration` falls from
   0.24–0.35 to 0.22–0.29 for cases and from 0.29–0.38 to 0.17–0.26 for deaths, because the rebound did
   not continue; and `peak_decline` rises (cases 0.13–0.21 → 0.23–0.28; deaths 0.13–0.22 → 0.26–0.35)
   because the death:case ratio is now at the top of its range and must revert.
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   12 October – 8 November**, at the §6 pair (cases 0.585, deaths 0.715). The assumption is better
   supported than last round's: the mechanism that moved §6 this round is a *testing-volume* recovery
   (national samples +4.6% at falling positivity, samples now matching validated suspects), and testing
   volume is the quantity most likely to persist over four weeks. The residual risk is two-sided and is
   carried in the bands: if Ituri's 14% sampling cut persists, reported counts fall faster than true
   incidence (lower tail); if sampling recovers to week-40 levels, they rise (upper tail). The reported
   death-to-case relationship is kept consistent with the *different* ascertainment of the two metrics:
   the implied true CFR is **39.52%** and the reported CFR is exactly 0.39517 × (0.715/0.585) =
   **48.30%**; the forecast cumulative CFR rises only to **48.42%** at +4, which requires the
   ascertainment ratio to drift from 1.22222 to 0.48419/0.39517 = **1.22527**, i.e. +0.25% — so
   essentially the whole (very small) CFR drift is the lag of deaths behind a gently declining case
   curve, not any assumed ascertainment change. Because the case reporting rate **rose** (0.565 → 0.585)
   by slightly more than the death rate (0.700 → 0.715), the death bands are still held a little wider
   than the case bands at matching horizons (§3.7).
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
   never arrive (case `underreporting_rate` 0.415, deaths 0.285), §7 the delay among reports that do
   (case `unreported_this_week` 0.700 of the eventually-reported cohort, deaths 0.185). The implied share
   of the **cohort's true** cases reported by `+k` is `reporting_rate × (1 − still_unreported_+k)`:
   cases **0.176 (week end) → 0.472 (+1) → 0.566 (+2) → 0.579 (+3) → 0.583 (+4)**, converging on the
   permanent 0.585; deaths **0.583 → 0.688 → 0.702 → 0.709 → 0.712**, converging on 0.715. Both are
   plausible: roughly one in six of the week's true infections is laboratory-confirmed inside the week
   itself, rising to about 47% within a further week and 58% within a month, while **58% of the week's
   true deaths are confirmed within the week** because roughly two thirds of confirmed deaths are
   detected *at* death. `still_unreported_+4` is a small residual (0.004 for both metrics) and the
   permanent loss lives entirely in §6 — the two files do not overlap.
4. **Late reporting ↔ numbers.** The DRC series is indexed by **confirmation date**, so the
   onset-to-confirmation delay of §7 is already embedded in the observed weekly confirmations; §7's
   backfill therefore adds **nothing** to §3.1's counts beyond the explicit **+4/week** retrospective
   allowance (which covers additions to *already past* confirmation dates, and has been exactly zero for
   eight consecutive weeks — confirmed this round by WHO's independent consolidation of week 40 at
   figures identical to the series). The two files are kept consistent in two concrete ways. First, the
   **10-11 Sunday** is handled once and only once: it is the missing portion of the §7 cohort *and* the
   first day of the §3.1 `+1` leg, and it enters the +1 median explicitly as **53 cases / 31 deaths**.
   Second, **the recent dip is read through §7's lag**: with a median onset-to-confirmation delay of about
   five days, week 41's confirmations reflect onsets centred around **30 September – 6 October**, so the
   −12% printed this week is evidence about early-October transmission, and the most recent onsets —
   including whatever is driving the Aru, Adja, Logo and Dakwa reactivations — are still largely
   unconfirmed. That is an independent reason the median path holds a shallow decline rather than
   extrapolating −12%/week.
5. **Spillover ↔ the rest.** Same anchor (2026-10-10), same horizons, same hotspot reads. The five
   deliverables agree on *where* the epidemic is: **North Kivu at a high plateau along the Uganda-facing
   axis** (≈176/week, matched positivity 15.43% → 14.38% on a 19% larger base, **84.2% bed occupancy on
   7 October**, ring opening 48–72%, IPC scorecards 31.6–37.8%, community alerts 26.8–41.4%, CFR 57.1%,
   every corridor zone notifying in October including **Mutwanga 10-09**), **Ituri falling on the
   reported series but with flat positivity on a 14% smaller sample base** (≈216/week, −21.2% on WHO's
   21-day window, bed occupancy 31–36%, burial coverage ~69% with 21–32% of alerts failing, a Bunia team
   strike, and **Aru / Adja / Logo reactivating in the border belt**), **Haut-Uélé active but newly
   equipped** (Isiro CTE handed over 8 October, vaccination launched 8 October, **Dungu silent 22 days**),
   **Tshopo sporadic but a demonstrated export hub** (Makiso-Kisangani 10-10; the Kenya case symptomatic
   in Kisangani 20 Sep – 1 Oct) and **Bas-Uélé reactivated with no treatment centre, no ambulance and an
   exhausted vaccine stock** (Dakwa newly affected 10-08). Those reads map one-to-one onto the spillover
   moves: **Uganda 0.300 → 0.360** with a front-loaded hazard (the dated Kampala/Entebbe transit),
   **South Sudan 0.185 → 0.195** (Aru reactivation and Haut-Uélé/Bas-Uélé activity against Dungu's
   silence and the Isiro CTE), **CAR 0.108 → 0.120** (Bas-Uélé reactivation against Sud Ubangi's
   silence), **RoC 0.090 → 0.095** (the Kisangani hub, now demonstrated), **Rwanda 0.082 → 0.085** and
   **Burundi 0.042 → 0.044** (North Kivu's southern zones), Tanzania/Zambia/Angola essentially unchanged.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a neighbour, so
   its re-introduction hazard is counted exactly once and the "Uganda ≤ DRC" reporting-rate constraint
   cannot be violated (§6). **Kenya, though newly `active` and promoted to Priority 1A, emits no row in
   any file** because it has no land border with DRC; it enters only as evidence raising Uganda's and
   Tshopo-linked probabilities.
7. **Shared frame propagated everywhere.** `forecast_date` **2026-10-13**, `anchor_date` **2026-10-10**,
   `days_from_anchor` **8 / 15 / 22 / 29** and `horizon_date` **2026-10-18 / 2026-10-25 / 2026-11-01 /
   2026-11-08** are byte-identical in `numbers`, `turning_points` and `spread`; `underreporting` carries
   the same `anchor_date` with no horizon; `future_underreporting` carries the same `anchor_date` plus
   `current_week_ending` **2026-10-11** and `horizon_week_ending` equal to the same four Sundays. The
   nowcast W(0) = **428 / 219** of §3.1 is used identically in §3.5 (path construction), §4 (regime
   thresholds 394–424, 471 etc.), §6 (post-mortem and community-death shares) and §7 (cohort arithmetic).
8. **Interventions assessed, not assumed — and no pharmaceutical effect is credited.** There is **no
   licensed BDBV vaccine**: Oxford's ChAdOx1 BDBV and Moderna's mRNA-1469 remain in Phase 1 and the newest
   in-repo status is simply that "evaluation of BDBV-specific vaccine candidates is continuing" — **no
   result is reported**, and there is no route to deployment inside a window ending 8 November. Licensed
   ERVEBO is licensed only for Zaire ebolavirus and **WHO guidance still states it should not be used
   programmatically for Bundibugyo virus disease**. The **compassionate ERVEBO vaccination** — 8 497
   vaccinated across 15 health zones in five provinces at 4 October, launched in Haut-Uélé's Mayogo health
   area on 8 October (399 of 858 pre-registered by 10 October) — is therefore **not credited** with any
   effect on the median path, the regime probabilities, the spillover dampening or the underreporting
   nowcast; and **Bas-Uélé's provincial stock was exhausted from 8 October**, which is carried as an
   upward pressure on that province's component (§3.5) and on the CAR probability (§5). On therapeutics,
   **PARTNERS** has enrolled **520 participants** across five treatment centres (MBP134, remdesivir) and
   **EBO-PEP 307** (230 randomised obeldesivir/placebo, 77 compassionate remdesivir), with **no result
   reported for either**, so no mortality or transmission effect is credited; the death:case path
   (0.485 → 0.490) is set from the observed series and the provincial incremental ratios, not from
   therapeutics. **The interventions the evidence does support within the window are non-pharmaceutical
   and are credited**: the recovery of testing volume (national samples +4.6% at falling positivity) and
   of contact follow-up (73–82% → 80–83.5%) enter §6 as the reason the case reporting rate is raised to
   0.585; North Kivu's completed **Katwa CTE enlargement (5 October)**, its **100% burial coverage with no
   swabbing failure** and the **Isiro standardised CTE handover (8 October)** are why North Kivu's
   multiplier flattens from ×1.03 to ×0.99 and Haut-Uélé is held flat rather than rising; conversely the
   **Bunia team strike cutting Ituri ring opening to 53.8%**, the **21–32% daily burial-alert failures on
   refusals**, **North Kivu's 48% ring opening and 33% IPC scorecards with no kits delivered**, the
   **26.8% community-alert notification**, **Bas-Uélé's missing treatment centre, missing ambulance and
   exhausted vaccine stock** and the **collapsed point-of-entry transfers (0.0% on 9 October)** enter as
   the reason the decline is shallow and as the upper tail of §3.7 and the `reacceleration` mass of §4.

## 9. Self-check

* **Row counts:** numbers **16** (2 metrics × 2 types × 4 horizons); turning_points **40** (2 × 5 × 4);
  spread **80** (10 entities × 2 events × 4 horizons); underreporting **6** (3 quantities × 2 metrics);
  future_underreporting **18** (9 per metric).
* **Headers** match the specification exactly in all five files, including the full 19-quantile ladder
  `lo90…hi90` in `numbers`, `underreporting` and `future_underreporting`.
* **Interval ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row in all
  three interval-bearing files.
* **Numbers:** cumulative = anchor + running Σ new (8 978 + 481 + 418 + 408 + 397 = **10 682** ✓;
  4 336 + 238 + 204 + 199 + 195 = **5 172** ✓); **`+1` cumulative = anchor + `+1` new at every quantile**
  (cases lo90 8 978 + 351 = 9 329 ✓, hi90 8 978 + 757 = 9 735 ✓; deaths lo90 4 336 + 170 = 4 506 ✓,
  hi90 4 336 + 387 = 4 723 ✓); every cumulative quantile ≥ the anchor and non-decreasing across horizons
  at all 19 levels (cases lo90 9 329 < 9 585 < 9 809 < 10 007; hi90 9 735 < 10 522 < 11 402 < 12 364;
  deaths lo90 4 506 < 4 628 < 4 734 < 4 829; hi90 4 723 < 5 120 < 5 563 < 6 051); all values non-negative
  integers; implied cumulative CFR 48.26–48.94% at matching quantile pairs, bracketing the observed
  48.296%.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight metric-horizon cells (cases 0.25+0.27+0.26+0.22; 0.21+0.22+0.28+0.29; 0.23+0.23+0.25+0.29;
  0.24+0.24+0.23+0.29; deaths 0.27+0.21+0.35+0.17; 0.24+0.20+0.32+0.24; 0.24+0.22+0.29+0.25;
  0.24+0.24+0.26+0.26); `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` exactly at all eight cells; each
  metric's regimes are read from its own series and its own leg ladder; no 0.00 or 1.00; the series are
  point-in-time and non-monotone.
* **Spillover:** all 20 series non-decreasing across +1..+4; `local ≤ imported` for every neighbour and
  for `ANY_NEIGHBOUR` at every horizon; `max p_i ≤ ANY ≤ Σ p_i` at all four horizons for both events
  (+4 imported 0.360 ≤ 0.657 ≤ 0.944; +4 local 0.144 ≤ 0.304 ≤ 0.346; +1 imported 0.108 ≤ 0.208 ≤ 0.225;
  +1 local 0.032 ≤ 0.064 ≤ 0.066); all probabilities interior (0.001–0.657); the neighbour set is exactly
  the nine mandated land-border countries plus `ANY_NEIGHBOUR`, with Kenya explicitly excluded and the
  reason documented.
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile with the legs correctly **mirrored** (1/0.782 = 1.28 is the *lo90*
  of the case factor, 1/0.375 = 2.67 the *hi90*; 1/0.888 = 1.13 and 1/0.520 = 1.92 for deaths); rates to
  3 dp, factors to 2 dp; deaths ≥ cases on `reporting_rate` at every quantile, as the detection-at-death
  logic requires; Uganda emits no row and the reason is documented.
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly on the
  median scenario for both metrics (0.506+0.162+0.022+0.006+0.004 = 0.700;
  0.147+0.020+0.009+0.005+0.004 = 0.185); `still_unreported` non-increasing in k at every quantile level
  and ≤ `unreported_this_week` at the same level; all fractions in [0, 1] to 3 dp; the identities are
  exact on every scenario and approximate at the quantile level, as specified.
* **Every current-outbreak figure above traces to one of the files listed in §1**; the five reconciliation
  checks of §2.1 close to the unit, including the hand reconstruction of the three missing daily values
  from the laboratory record and its independent provincial cross-check; the reporting gaps found (no
  INSP report for 3 October; Ituri's absent alert and contact data on 8 and 10 October; Sud Ubangi absent)
  are identified, quarantined and not used in the case or death basis; no external or remembered outbreak
  numbers are used anywhere.
