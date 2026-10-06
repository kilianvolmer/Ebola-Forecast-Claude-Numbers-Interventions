# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-10-06

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
`reasoning/2026-09-29_all-forecast.md` and `forecasts/all/*/2026-09-29.csv` are treated as the mounted
previous forecast and are **scored** (§3.4), not copied.

**Headline this round — the decline has stopped, and the reversal is real rather than a testing
artifact.** Week 39 (21–27 Sep) closed at **383 confirmed cases / 192 confirmed deaths** against last
round's nowcast of 380 / 198 (+0.8% / −3.0% — the best nowcast of the series). Week 40 is then up
sharply: on matched **Monday–Friday** windows confirmed cases went **256 → 326 (+27.3%)** and confirmed
deaths **120 → 156 (+30.0%)**, nowcasting week 40 at **≈450 cases / ≈220 deaths**, i.e. **+17.5%** on
week 39. **The artifact test rules out a testing explanation.** Pooling Ituri and North Kivu — ~95% of
cases — over matched Monday–Thursday windows, samples analysed were **1 511 → 1 511 (exactly unchanged)**
while positives rose **192 → 243 (+26.6%)** and positivity **12.71% → 16.08%**; nationally over matched
Tuesday–Friday windows samples fell **1 701 → 1 577 (−7.3%)** while positives rose **216 → 271 (+25.5%)**
and positivity **12.70% → 17.18%**, reaching **20.4% on 2 October**. More positives on an
identical-to-smaller testing base is a real rise in incidence. **North Kivu is the engine**: Mon–Fri
**81 → 116 (+43.2%)**, a newly affected health zone (**Alimbongo**, 4 confirmed cases including 2 deaths,
taking the province to 17 of its 34 health zones), and on **2 October North Kivu notified 33 confirmed
cases against Ituri's 28 — the first day the epicentre was not the largest contributor**. Ituri is
oscillating around a shallow decline (Mon–Fri 151 → 188, but weekly 288 → 235 → ≈259, a three-week
geometric −4.1%/week). Central judgement: **a plateau, not a resumed decline and not an explosion** —
median weekly path **453 / 452 / 447 / 435** against the current 450, i.e. about **−0.8%/week**
(Rt proxy ≈ 1.02 → 0.94), with the dispersion widened on both sides because the series has now reversed
direction twice in three weeks.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-10-02**. Six new rows since last round: 09-27 **8 116 / 3 924** (rec. 2 088), 09-28 **8 171 / 3 954**, 09-29 **8 224 / 3 982**, 09-30 **8 300 / 4 018**, 10-01 **8 376 / 4 042**, 10-02 **8 442 / 4 080** (rec. 2 213). Both cumulative series strictly monotone throughout; **no repair needed**. Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** (**103 case-free days** at the anchor: 9 days of June + 31 July + 31 August + 30 September + 2 October) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, 0 current admissions, 0 active contacts, 831 listed / 821 completed, **15 imported + 5 local**, 3 525 persons tested, 5 465 travellers screened. Supplies the only data-anchored local:imported ratio in the spillover file |
| `data/spread-summaries/screened_reports.json` | Report inventory (l. 1370-1467): INSP dailies for data dates **09-23 … 10-01** (the 10-01 N°141 version screened **2026-10-05**); Africa CDC briefs for data dates **09-27, 09-29, 10-01 and 10-02**, all four screened **2026-10-06**; **the newest AfroWHO weekly is still the one with data of 2026-09-20, screened 2026-09-23** (l. 1333-1336) — so **weeks 39 and 40 are both unconsolidated by WHO**, a change from last round when only week 39 was. No report of any kind for data dates **10-03 / 10-04 / 10-05** |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 945-953, status **active**, **last confirmed case 2026-10-02**) carrying INSP SitReps **N°136–N°141** verbatim — the daily provincial case and death decompositions used in §2.1 checks 2–3; WHO external situation report 19 (data 20 September: 7 733 cases / 3 732 deaths) is still the newest WHO consolidation. **Uganda country record (l. 4349-4355, status `ended`, last confirmed case 2026-06-21)**; Kampala and Wakiso `ended`; France (15145, `ended`) and Germany (18434, medevac) excluded; **no record exists for any other neighbour country**. Province records: Ituri (1898, **10-02**, 6 370 cases / 2 933 deaths, CFR 46.0%), North Kivu (5832, **10-02**, 1 657 cases / 979 deaths, **CFR 59.1%**, **17 of 34 health zones affected after Alimbongo**), Haut-Uélé (16244, **10-02**), Tshopo (16770, **10-02**), Bas Uélé (19262, 09-26), Sud Ubangi (19865, 09-22), South Kivu (9008, `ended`, 05-29). Health zones on the Uganda-facing North Kivu axis, all active: **Beni (10-02)**, **Butembo (10-02)**, **Katwa (10-02)**, **Mabalako (10-02)**, **Kalunguta (10-02)**, **Musienene (10-02)**, **Lubero (10-02)**, **Kyondo (10-02)**, **Kayna (10-02)**, **Alimbongo (10-02, newly affected)**, **Oicha (10-01)**, **Mutwanga — the Kasindi–Bwera crossing zone — (10-01)**, **Masereka (10-01)**, Vuhovi (10-01), Biena (09-29), Manguredjipa (09-22), **Goma (`ended`, 05-25)**. Ituri: Mandima, Mongbwalu, Rwampara, Bunia, Nizi, Nyankunde, Bambu, Komanda, Lita, Nia-Nia all **10-02**; Mangala 10-01; Kilo and Mambasa 09-30; Lolwa 09-29; Fataki 09-25; Tchomia 09-23; Aru/Aungba/Ariwara/Boga `silent`; Mahagi/Adja/Kambala `ended`. Haut-Uélé: Wamba and Rungu **10-02**, Boma Mangbetu 10-01, Pawa 09-30, Isiro 09-28, **Dungu (09-18 — the zone bordering South Sudan, no further case in 14 days)**, Gombari `silent`. Tshopo: Makiso-Kisangani **10-02**, Mangobo 09-28, Kabondo 09-18, Bafwasende 09-12. Bas Uélé: Viadana 09-26, Ganga 09-11, Buta `silent`. Sud Ubangi: Bulu 09-22 |
| `data/context-summaries/context_summary.json` | Epidemic-trajectory record (l. 21255-21259: INSP key messages for **27 September – 2 October**, including INSP's explicit warning on 27 September that Ituri's 52.6% one-day fall came "**without sufficient evidence of a slowing of transmission**", the daily national sample positivity **18.1% / 14.5% / 16.2% / 16.0% / 16.8% / 20.4%**, Ituri's share of the day's new confirmations **65.5% → 60.4% → 56.6% → 64.5% → 42.4%**, the Tshopo lull and the four standing calls — North Kivu reception capacity, rapid transfer and isolation, Fluvial Corridor / **Sud Ubangi** preparedness, and **cross-border surveillance with South Sudan**); risk-assessment record (10912-10916: **WHO's rapid risk assessment as of 20 September 2026 — risk of further spread very high within DRC, high for neighbouring countries sharing land borders, low elsewhere** — unchanged and still the newest); readiness record (6609-6613: the **13 September recategorisation** — DRC 1A; Uganda, CAR, South Sudan, RoC, Burundi, Rwanda 1B; Angola, Ethiopia, Tanzania, Kenya, Zambia 2 — and **average readiness 58%, 90% of assessments submitted, all ten Priority 1 and 2 countries having completed and shared contingency plans**); health-worker record (618-622: cumulative infections **258 (27 and 29 Sep) → 270 (1 Oct)**, the indicator **not reported at all on 2 October**); Ituri vaccination record (32793-32797: **ERVEBO stock-out halting vaccination and the Ervebo/BDBV cross-immunity study in Ituri on 30 September**, 86 vaccinated that day for a cumulative 817, no Ituri vaccination figure on 1 or 2 October); surveillance-data-quality record (32825-32829: traveller components not reconciling on 27 September, the **active-health-zone count absent from reports N°136 and N°140** so Africa CDC carries forward **56 active health zones in six provinces** from N°138, the health-worker count absent from N°141, and Uganda's figures taken from a dashboard); cross-border/population-mobility record (3646-3650: Ituri's long and porous border with Uganda and South Sudan, frequent movements from Mongbwalu towards Uganda) |
| `data/npi-summaries/npi_summary.json` | **Provincial laboratory record (l. 3501)** — the decisive artifact-separation evidence of §3.2: daily samples analysed and positives, nationally and by province, 21 September – 2 October; alert record (823: daily alert volume, verification, validated suspects and transfers, through 2 Oct); contact-tracing record (1835: daily national and provincial follow-up through 2 Oct); Ituri safe-burial record (2693, through 2 Oct); North Kivu safe-burial record (13846, 2 Oct); isolation/case-management record (5720, through 2 Oct); Ituri ring/decontamination record (13243, through 2 Oct); North Kivu ring record (8615, through 2 Oct); community-engagement records (10021 Ituri, 15346 North Kivu, through 2 Oct); IPC records (14315, 14773, 17890, 18163); logistics record (6513, through 2 Oct); points-of-entry record (7391, through 2 Oct); treatment-centre construction record (11958: **the local security council validated construction of the Mabalako health-zone Ebola treatment centre at Mangina on 2 October**); Bas-Uélé/Tshopo constraint records (4597, 11620, 18300) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial record (4691: **515 participants across five treatment centres**, MBP134/remdesivir, **preliminary results expected in about 4–6 weeks, none reported**); EBO-PEP record (4943: obeldesivir post-exposure prophylaxis, no result); vaccine-development record (6037: **no licensed BDBV vaccine anywhere**; ChAdOx1 BDBV Phase 1 in the UK and mRNA-1469 Phase 1 in Canada from 4 August 2026; initial Oxford results were *expected* by end-September but the newest status is simply "**evaluation of BDBV-specific vaccine candidates continuing**" — no result reported); ERVEBO record (7550: licensed only for Zaire ebolavirus) |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-09-29.csv`, `reasoning/2026-09-29_all-forecast.md` | The mounted previous forecast: scored in §3.4 and §8 |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-10-06** (pipeline runtime contract). Information cutoff **2026-10-06T06:00Z**;
  the newest items at or before it are the Africa CDC brief with data of **2026-10-02** (screened
  2026-10-06) and INSP SitRep **N°141** (data 2026-10-02).
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread`: country record
  `status: ended`, last confirmed case **2026-06-21**, **103 case-free days** at the anchor, 0 active
  contacts. France (`ended`) and Germany (medevac) excluded; no other neighbour has a country record.
* `anchor_date` = **2026-10-02** — the latest date on or before the cutoff on which the DRC series
  reports cumulative confirmed cases or deaths. `anchor` = **8 442 cumulative confirmed cases** and
  **4 080 confirmed deaths**. Crude CFR 4 080/8 442 = **48.329%** (48.357% at 09-26, 48.261% at 09-20 —
  flat). Recoveries **2 213 (2 Oct)** ⇒ known-outcome CFR 4 080/(4 080+2 213) = 4 080/6 293 = **64.84%**.
  Provincial CFRs at 2 October: **Ituri 2 933/6 370 = 46.04%**, **North Kivu 979/1 657 = 59.08%**.
* The anchor is a **Friday**, so the `+1` leg spans **9 days** (10-03 → 10-11) and the other three legs
  7 days each: 9 + 7 + 7 + 7 = **30** ✓.
* Horizons = the first four Sundays strictly after 2026-10-06, `days_from_anchor` counted from 10-02:
  **+1 2026-10-11 (9 d), +2 2026-10-18 (16 d), +3 2026-10-25 (23 d), +4 2026-11-01 (30 d)**.
* `current_week_ending` = **2026-10-04**, the latest Sunday on or before the forecast date
  (09-27 Sun + 7 = 10-04 Sun; 10-05 Mon; **10-06 Tue** ✓). Its horizons `+k` = 10-04 + 7k =
  **10-11 / 10-18 / 10-25 / 11-01** = the same four dates as `horizon_date` ✓.
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.
  Kenya, Ethiopia, France, Germany and Italy are excluded: none has a land border with DRC.

### 2.1 Data-quality checks this round — five, all exact

1. **Monotonicity.** Cases 8 067 → 8 116 → 8 171 → 8 224 → 8 300 → 8 376 → 8 442; deaths
   3 901 → 3 924 → 3 954 → 3 982 → 4 018 → 4 042 → 4 080. Strictly increasing ✓
2. **Daily notified confirmations reconcile exactly** against INSP N°136–N°141
   (`spread_summary.json` l. 953): 09-27 Ituri 27 + NK 18 + Haut-Uélé 4 = **49**;
   09-28 36+12+5+ Tshopo 2 = **55**; 09-29 32+17+4 = **53**; 09-30 43+31+2 = **76**;
   10-01 49+23+3+1 = **76**; 10-02 Ituri 28 + **NK 33** + 3 + 2 = **66**.
   Σ(09-27…10-02) = 49+55+53+76+76+66 = **375** = 8 442 − 8 067 ✓.
   **Zero retrospective case additions — the sixth consecutive week with none.**
3. **Daily confirmed deaths reconcile exactly** (community post-mortem swab + intra-CTE):
   09-27 18+5 = **23**; 09-28 17+13 = **30**; 09-29 22+6 = **28**; 09-30 28+8 = **36**;
   10-01 19+5 = **24**; 10-02 22+16 = **38**. Σ = **179** = 4 080 − 3 901 ✓
4. **Laboratory positives equal notified confirmations, day by day**, for every day 27 September –
   2 October (`npi_summary.json` l. 3501): 270 samples/49 positives, 380/55, 328/53, 474/76, 452/76,
   323/66 — identical to the daily differences of the CSV. Provincial sums also close: on 2 October
   Ituri 171 samples/28 positives + North Kivu 116/33 + Haut-Uélé 20/3 + Tshopo 9/2 + Bas-Uélé 7/0 =
   **323 samples / 66 positives** ✓. This identity is what makes the positivity arithmetic of §3.2 a
   valid artifact test.
5. **No WHO consolidation this round.** The newest AfroWHO weekly still carries data of 20 September
   (7 733 / 3 732). **Weeks 39 and 40 are therefore both unconsolidated**, against one unconsolidated
   week last round — which is why the retrospective-backfill allowance is nudged up from +4 to
   **+5 cases/week** (§3.5) and why the upper tail of §3.7 carries a July-scale batch-revision scenario.
   Three further indicator gaps are noted and quarantined (`context_summary.json` l. 32829): the
   **active-health-zone count was absent from reports N°136 and N°140** (Africa CDC carries forward 56
   active zones in six provinces from N°138), the **health-worker infection count was absent from
   N°141**, and provincial traveller components did not reconcile on 27 September. None touches
   confirmed cases or deaths.

## 3. Numbers (`forecasts/all/numbers/2026-10-06.csv`)

### 3.1 Weekly (Sunday) series and the week-40 nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 08-16 | 33 | 5 021 | 2 378 | 640 | 367 | 0.573 |
| 08-23 | 34 | 5 584 | 2 680 | 563 | 302 | 0.536 |
| 08-30 | 35 | 6 100 | 2 950 | 516 | 270 | 0.523 |
| 09-06 | 36 | 6 686 | 3 226 | 586 | 276 | 0.471 |
| 09-13 | 37 | 7 258 | 3 510 | 572 | 284 | 0.497 |
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| **09-27** | **39** | **8 116** | **3 924** | **383** | **192** | **0.501** |
| **10-04** | **40** | (8 442 at 10-02) | (4 080 at 10-02) | **326 in 5 d ⇒ ≈450** | **156 in 5 d ⇒ ≈220** | **≈0.489** |

Daily new cases 09-27 … 10-02: **49, 55, 53, 76, 76, 66**. Daily new deaths: **23, 30, 28, 36, 24, 38**.

**Week-40 nowcast.** Five observed days (28 Sep – 2 Oct, Mon–Fri) give **326** cases at 65.2/day and
**156** deaths at 31.2/day; the missing days are **Saturday 10-03 and Sunday 10-04**. The
(Sat+Sun)/(Mon–Fri) case ratio over the six completed weeks 34–39 was 126/437 = 0.2883, 155/361 = 0.4294,
164/422 = 0.3886, 145/427 = 0.3396, 119/356 = 0.3343, **127/256 = 0.4961**; mean **0.37938** ⇒ weekend
≈ 0.37938 × 326 = **123.7**, week 40 ≈ **450**. Two cross-checks: the mean weekend *share of the week*
over the same six weeks is 0.2238, 0.3004, 0.2799, 0.2535, 0.2505, 0.3316, mean **0.27328** ⇒
326/0.72672 = **448.6**; and scaling the six-week mean absolute weekend (836/6 = 139.3) by week 40's
Mon–Fri level relative to the six-week mean Mon–Fri (326/376.5 = 0.866) gives 120.6 ⇒ **446.6**.
Adopted **450**. For deaths the six weekend ratios are 74/228 = 0.3246, 88/182 = 0.4835, 92/184 = 0.5000,
73/211 = 0.3460, 56/166 = 0.3373, **72/120 = 0.6000**; mean **0.43190** ⇒ weekend ≈ 67.4, week 40 ≈ 223;
the level-scaled absolute method gives 75.8 × (156/181.8) = 65.0 ⇒ **221**. Adopted **220**.

**Provincial decomposition.** Week 39 by province (from the daily splits of N°130–N°136):
Ituri 19+35+31+35+31+57+27 = **235**; North Kivu 13+11+31+17+9+17+18 = **116**;
Haut-Uélé 5+0+6+3+3+3+4 = **24**; Tshopo 3+0+1+1+0+1+0 = **6**; Sud Ubangi **2**. Total **383** ✓.
Week 40 Mon–Fri: Ituri 36+32+43+49+28 = **188**; North Kivu 12+17+31+23+33 = **116**;
Haut-Uélé 5+4+2+3+3 = **17**; Tshopo 2+0+0+1+2 = **5**. Total **326** ✓.
Allocating the 124-case weekend in Mon–Fri proportions (Ituri 57.7%, NK 35.6%, HU 5.2%, Tshopo 1.5%):

| Province | wk 38 | wk 39 | wk 40 (5 d) | wk 40 (7-d nowcast) | wk39→40 |
|---|---|---|---|---|---|
| Ituri | 288 | **235** | 188 | **259** | **+10.2%** |
| North Kivu | 144 | **116** | 116 | **160** | **+37.9%** |
| Haut-Uélé | 30 | **24** | 17 | **24** | 0% |
| Tshopo + Bas Uélé + Sud Ubangi | 13 | **8** | 5 | **7** | −12% |
| **Total** | **475** | **383** | **326** | **≈450** | **+17.5%** |

### 3.2 Artifact separation — the rise passes the test

**Matched Monday–Thursday windows** on the two provinces holding ~95% of cumulative cases
(`npi_summary.json` l. 3501; daily samples analysed / positives):

* **Week 39, 21–24 Sep**: Ituri 172+190+257+202 = **821 samples**, 19+35+31+35 = **120 positives**
  (**14.62%**). North Kivu 180+130+162+218 = **690 samples**, 13+11+31+17 = **72 positives** (**10.43%**).
* **Week 40, 28 Sep – 1 Oct**: Ituri 200+175+209+291 = **875 samples**, 36+32+43+49 = **160 positives**
  (**18.29%**). North Kivu 140+124+230+142 = **636 samples**, 12+17+31+23 = **83 positives** (**13.05%**).

Pooled: samples **1 511 → 1 511 (0.0%)**, positives **192 → 243 (+26.56%)**, positivity
**12.71% → 16.08% (+26.5%)**. Ituri alone tested **6.6% more** and found **33.3% more**, at a **25.1%
higher yield**; North Kivu tested **7.8% less** and found **15.3% more**, at a **25.1% higher yield**.
On matched **Tuesday–Friday** national windows, samples **1 701 → 1 577 (−7.29%)**, positives
**216 → 271 (+25.46%)**, positivity **12.70% → 17.18% (+35.3%)**, and daily national positivity across
27 September – 2 October ran **18.1%, 14.5%, 16.2%, 16.0%, 16.8%, 20.4%**.

**More confirmations on an identical-to-smaller sample base is the opposite of a measurement artifact.**
Last round's decision rested on the mirror-image finding (positives falling on a growing base); applying
the same test symmetrically, this round's rise is treated as **real**. Two qualifications are carried,
and they are the reason the median path is a plateau rather than an extrapolated +17.5%/week:
* **Case-finding effort also rose**, so part of the increase is better detection, not only more disease.
  Alert volume Mon–Fri went **10 678 (wk 39: 1 898+2 806+2 173+1 877+1 924) → 12 175 (wk 40: 2 621+1 971+
  2 688+2 402+2 493), +14.0%**; validated suspected cases per day rose **283 (27 Sep) → 334 → 425 →
  514 (1 Oct) → 405 (2 Oct)**; transfers of investigated suspects to transit/treatment centres rose to
  **115/283 = 40.6%, 218/334 = 65.3%, 255/514 = 49.6%, 207/405 = 51.1%**, against the **35.0%** WHO
  recorded for the week to 20 September. Finding a larger share of a given epidemic raises reported
  counts without raising transmission.
* **INSP itself warns against over-reading single days in either direction**: on 27 September it recorded
  Ituri's 52.6% one-day fall (27 confirmed against 57) and stated explicitly that it came "without
  sufficient evidence of a slowing of transmission".

### 3.3 Growth, doubling/halving time, Rt proxy

With W(0) = **450** (week-40 nowcast):
* 1-week: 450/383 = **1.17493** → r = ln(1.17493)/7 = 0.161200/7 = **+0.0230286/day**; doubling time
  0.6931/0.0230286 = **30.1 d**.
* 2-week (vs week 38's 475): (450/475)^(1/2) = (0.947368)^0.5 = **0.973328** → r = **−0.0038619**.
* 3-week (vs week 37's 572): (450/572)^(1/3) = (0.786713)^(1/3) = **0.923179** → r = **−0.0114190**.
* 4-week (vs week 36's 586): (450/586)^(1/4) = (0.767918)^(1/4) = **0.936140** → r = **−0.0094279**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.7778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = +0.0230286 → (1 + 0.124354)^2.7778 = exp(2.7778 × 0.117209) = exp(0.325580) = **1.38**
  * r = −0.0038619 → exp(2.7778 × (−0.021071)) = exp(−0.058531) = **0.94**
  * r = −0.0114190 → exp(2.7778 × (−0.063644)) = exp(−0.176788) = **0.84**
  * r = −0.0094279 → exp(2.7778 × (−0.052243)) = exp(−0.145118) = **0.86**
  **Rt proxy 0.84–1.38**; the one-week reading is above 1 for the first time since early September,
  against 0.59–0.84 (centred 0.69) last round. A two-week-block comparison smooths the oscillation:
  (wk 39 + wk 40)/(wk 37 + wk 38) = 833/1 047 = **0.79561** over two weeks ⇒ **0.89198/week (−10.8%)**,
  i.e. the four-week trend is still down even though the last week is sharply up.
* Deaths: 220/192 = **1.14583**; (220/222)^(1/2) = **0.99549**; (220/284)^(1/3) = **0.92042**;
  (220/276)^(1/4) = **0.94490**.

### 3.4 Scoring the mounted previous forecast (`forecasts/all/*/2026-09-29.csv`)

*Numbers.* The prior `+1` leg ran 2026-09-27 → 2026-10-04 (8 days) with case median **386** (50%
353–426; 90% 282–530) and death median **200** (50% 180–227; 90% 135–290); cumulative 8 453 and 4 101.
Realised: 09-27 (49) + 28 Sep – 2 Oct (326) + the 10-03/10-04 weekend nowcast (124) = **≈499 cases**;
deaths 23 + 156 + 64 = **≈243**; cumulative **≈8 566 / ≈4 143**.
* **Cases landed ~29% above the median, between hi80 (482) and hi90 (530) — about the 86th percentile.**
  Inside the 90% band, but only just.
* **Deaths landed ~22% above the median, between hi60 (236) and hi70 (248) — about the 68th percentile.**
* **The week-39 nowcast was excellent**: 380 cases / 198 deaths against realised **383 / 192**
  (+0.8% / −3.0%); the 09-27 Sunday was nowcast at 46 / 29 and realised **49 / 23**.
* **The miss was in the forward projection, and the direction flipped.** For three rounds the forward
  path was too *high*; this round it was too *low*. The prior carried North Kivu at ×0.84 (−16%) on the
  strength of a relieved bed constraint; North Kivu realised **+38%** and added a health zone. That one
  component explains 49 of the 113-case shortfall; Ituri (carried at −11%, realised +10%) explains 49
  more. **Lesson applied:** a single week's rate — in either direction — is a poor predictor in this
  series (week-on-week ratios 0.976, 0.830, 0.800, **1.175**). This round's median therefore sits close
  to the *two-week average level* rather than extrapolating the latest rate, and the regime
  probabilities (§4) are deliberately flatter across the four regimes.

*Turning points.* The prior gave case `reacceleration` **0.09** at +1, with the threshold at
1.10 × 380 = 418. Week 40 realised **≈450 > 418** — the outcome fell in the 0.09 bin, the prior's least
likely regime. `continued_trend` (0.51, band 304–357) was wrong. **Changed as a result:** the regime
bands are re-centred on the *current* near-flat trend, the `reacceleration` mass is raised roughly
threefold (0.24–0.35 for cases), and no regime now exceeds 0.29 at any horizon — an honest statement
that the dynamics are genuinely uncertain.

*Underreporting.* The prior raised case `reporting_rate` to **0.585** on the strength of falling
positivity on a growing testing base. That signal has reversed within a week (positivity 12.71% → 16.08%
on an identical base; validated suspects up 82% while samples analysed stayed at 270–474/day), so the
rate is moved **down to 0.565**; deaths **0.715 → 0.700** as the community share of confirmed deaths rose
from 64.1% to 69.2%.

*Late reporting.* The eventually-reported-cohort basis introduced last round is **kept** (the coherence
identity closes only on that denominator). Case `unreported_this_week` is unchanged at **0.700**; deaths
rise **0.160 → 0.200** on the higher community-death share and Ituri's weak burial coverage (§7).

*Spillover.* No neighbour recorded a confirmed BDBV case between 2026-09-29 and the cutoff — every
country record other than DRC is `ended` or medevac-only and the Uganda CSVs are unchanged — so all ten
prior `imported_case` series scored as non-events over the 7 days elapsed of a 29-day horizon,
consistent with prior probabilities of 0.081 (Uganda) to 0.003 at +1. The ordering is unfalsified; the
levels are re-based on the new border-province reads (§5), most sharply **upward for Uganda** because the
prior's reason for cutting Uganda (North Kivu cooling) has reversed.

### 3.5 Central path — component model

The `+1` leg is **9 days** = the unreported weekend 10-03/10-04 (nowcast **124**) + week 41 (5–11 Oct).
Legs `+2`..`+4` are weeks 42, 43, 44.

| Component | wk 38 | wk 39 | wk 40 (nc) | wk 41 | wk 42 | wk 43 | wk 44 |
|---|---|---|---|---|---|---|---|
| Ituri | 288 | 235 | **259** | 249 (×0.96) | 239 (×0.96) | 227 (×0.95) | 216 (×0.95) |
| North Kivu | 144 | 116 | **160** | 173 (×1.08) | 183 (×1.06) | 189 (×1.03) | 189 (×1.00) |
| Haut-Uélé | 30 | 24 | **24** | 24 | 23 | 23 | 22 |
| Tshopo + Bas Uélé + Sud Ubangi | 13 | 8 | **7** | 7 | 7 | 8 | 8 |
| **Total** | **475** | **383** | **≈450** | **453** | **452** | **447** | **435** |

Multiplier justification.
**Ituri ≈−4%/week.** The province's own three-week geometric trend from the daily file is
(259/294)^(1/3) = (0.880952)^(1/3) = **0.95864 ⇒ −4.1%/week** (week 37 was 294), and WHO's last
independent 21-day consolidation (to 20 September) gave **−25.8%**, i.e. (0.742)^(1/3) = 0.9053 ⇒
−9.5%/week. The single-week +10% is not extrapolated because Ituri's share of the day's confirmations
fell to **42.4% on 2 October** and its 2 October count (28) was its lowest since mid-September, while its
isolation census flattened (368 → 381 → 392 → 398 → 394 → **378**) at **37.2–39.2% bed occupancy of
1 015 beds**. Held back from a faster decline by the **ERVEBO stock-out that halted vaccination and the
cross-immunity study on 30 September and 1 October**, by safe-burial coverage of only **62–73%** with
**19 bodies unswabbed on 27 September**, and by ring opening still at **42–62%**.
**North Kivu ≈+5%/week, decelerating.** 144 → 116 → 160 with matched-window positivity
**10.43% → 13.05%** and **28.4% on 2 October**; **Alimbongo newly affected** (4 cases, 2 deaths) taking
the province to **17 of 34 health zones**; **33 confirmed cases on 2 October against Ituri's 28**; ring
opening down **30/36 (83%, 27 Sep) → 15/25 (60%, 2 Oct)**; community alerts **256/650 (39%) on 1 October**;
contact follow-up **71.4–78.5%**; provincial CFR **59.1%** against Ituri's 46.0%, the signature of late
detection; roughly **100 of its ~364 hospitalised patients (27%) outside standardized structures**.
Not carried at the observed +38% because capacity is being added against it — bed occupancy in
standardized structures is only **63–72%**, Matanda CTE and the ITAV CTE/laboratory were handed over on
21 September, **the Mabalako CTE at Mangina was validated by the local security council on 2 October**,
all 51 burial alerts were executed with all 51 bodies swabbed on 2 October, and community alert
notification recovered to **466/650 (71%)** on 2 October.
**Haut-Uélé flat.** 30 → 24 → 24; Wamba and Rungu notified on 2 October, Boma Mangbetu on 1 October,
but **Dungu has not notified since 18 September**. UNICEF delivered two vehicles and a decontamination
kit to Isiro (30 Sep) and IPC kits to the Boma Mangbetu, Pawa and Wamba referral hospitals (2 Oct).
**Tshopo + Bas Uélé + Sud Ubangi.** A small floor: INSP records a **lull in Tshopo relative to the
previous 72 hours** on 30 September, 1 and 2 October, yet Tshopo still notified 2 cases on 2 October;
Bas Uélé has notified nothing since 26 September with surveillance teams deployed to Ganga and Viadana
every day 28 September – 2 October, but its **chlorine stock is 25 kg and diesel is out of stock**;
Sud Ubangi has notified nothing since 22 September. 7, 7, 8, 8.

**Retrospective backfill allowance +5/week (cases), +2/week (deaths).** Weeks 35–40 recorded **exactly
zero** retrospective case additions (§2.1 check 2). The allowance is nudged up from last round's +4
because **two consecutive weeks are now unconsolidated by WHO** (check 5) and because the active-health-
zone and health-worker indicators were dropped from individual reports. A July-scale batch event (the
22 July reconciliation added 369 cases in one day) lives in the upper 90% leg only.

⇒ Adopted weekly medians: **453, 452, 447, 435**.
Ratios against the current 450: 453/450 = **1.007**, 452/450 = **1.004**, 447/450 = **0.993**,
435/450 = **0.967**. Week-on-week 1.007, 0.998, 0.989, 0.973 — mean ≈ **−0.8%/week**.
Implied Rt: ratio 1.007 ⇒ r = ln(1.007)/7 = 0.0069756/7 = +0.00099651 ⇒
Rt = (1 + 0.0053812)^2.7778 = exp(2.7778 × 0.0053668) = exp(0.014908) = **1.02**; ratio 0.973 ⇒
r = −0.0039101 ⇒ Rt = exp(2.7778 × (−0.0213406)) = exp(−0.059280) = **0.94**. Median Rt ≈ **1.02 → 0.94**.
Daily rates 64.7, 64.6, 63.9, 62.1 cases/day against the current 64.3/day.
Four-week total 1 787 against 4 × 450 = 1 800, i.e. **−0.7%**.

**+1 leg (9 days):** 124 (10-03/10-04 nowcast) + 453 (week 41) + 6 (backfill, 9/7 × 5) = **583**.
Cross-check: 9 days × 64.8 cases/day = 583 ✓.
**+2:** 452 + 5 = **457**. **+3:** 447 + 5 = **452**. **+4:** 435 + 5 = **440**.
Cumulative cases: 8 442 + 583 = **9 025**; + 457 = **9 482**; + 452 = **9 934**; + 440 = **10 374**.

### 3.6 Deaths (data-estimated death:case ratio, lagging cases)

Weekly deaths ÷ weekly new cases: 0.573 (wk 33), 0.536, 0.523, 0.471, 0.497, **0.467** (wk 38),
**0.501** (wk 39), **≈0.489** (wk 40 nowcast; 156/326 = 0.4785 on the five observed days).
Two-week mean (192+220)/(383+450) = 412/833 = **0.49460**; three-week (222+192+220)/(475+383+450) =
634/1 308 = **0.48471**. Cumulative CFR 48.360% (09-13) → 48.261% (09-20) → 48.357% (09-26) →
**48.329%** (10-02) — flat.

**Path adopted: 0.490, 0.492, 0.495, 0.498.** The ratio is set at the two-/three-week mean and allowed
to drift **up** by 0.008 over the window for one specific, measurable reason: the provincial mix is
shifting toward the province with the higher CFR. North Kivu's share of weekly cases rises from
160/450 = **35.6%** to 189/435 = **43.4%** on the component path, and its CFR is **59.1%** against
Ituri's **46.0%**, so the blended ratio gains 0.078 × (0.591 − 0.460) = **+0.0102** from mix alone,
partly offset by the lag of deaths behind a now-rising case curve, which mechanically *depresses* the
contemporaneous ratio (exactly what week 40's 0.489 against week 39's 0.501 shows).
*Upward pressure:* the **community share of confirmed deaths rose to 108/156 = 69.2%** in week 40 against
123/192 = 64.1% in week 39 and WHO's 61.3% in week 38 — more deaths outside facilities means later
presentation; **22 of the 38 deaths on 2 October** were community deaths; Ituri safe-burial coverage
**62–73%** with 19 bodies unswabbed on 27 September; the **408 unallocated Ituri treatment-centre deaths**
carried since 8 September with no refresh; **12 further health workers infected between 29 September and
1 October**; North Kivu's 71.4–78.5% contact follow-up.
*Downward pressure:* recoveries accelerating — 2 070 (26 Sep) → 2 088 → 2 105 → 2 121 → 2 162 → 2 182 →
**2 213 (2 Oct)**, i.e. **+143 in six days** against +131 in the preceding six; North Kivu burial coverage
**51/51 with all 51 swabbed** on 2 October; Ituri bed occupancy at 37% of 1 015 beds; transfers to
isolation improved to ~50% from 35%.

New deaths: **+1** = 64 (weekend nowcast) + 453 × 0.490 (= 222.0) + 3 (backfill) = **289**
(leg ratio 289/583 = 0.496, between week 40's 0.489 and week 41's 0.490 plus backfill, as the lag
implies). **+2** = 452 × 0.492 + 2 = 222.4 + 2 = **224**. **+3** = 447 × 0.495 + 2 = 221.3 + 2 = **223**.
**+4** = 435 × 0.498 + 2 = 216.6 + 2 = **219**.
Cumulative deaths **4 369, 4 593, 4 816, 5 035**; cumulative CFR 4 369/9 025 = **48.41%** →
4 593/9 482 = **48.44%** → 4 816/9 934 = **48.48%** → 5 035/10 374 = **48.53%** — a drift of +0.08 to
+0.20 points against the anchor's 48.329%, the arithmetic signature of the provincial mix shift rather
than of any ascertainment change (§6, §8.2).

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is built as M × exp(zσ) on the standard-normal z-ladder
(±0.126, ±0.253, ±0.385, ±0.524, ±0.674, ±0.842, ±1.036, ±1.282, ±1.645 for the 10%…90% intervals), with
a smaller σ on the upside than the downside in logs (so the bands are right-skewed in levels) and
explicit tail inflation at the 80% and 90% levels.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% leg 432–789 around 583, ×0.74 to ×1.35; σ_down = 0.135, σ_up = 0.115
  with tail inflation 1.25–1.35 down and 1.30–1.60 up): five of the seven days of week 40 are observed
  and reconcile to the unit against both the INSP provincial splits and the laboratory positives, so
  only 124 of the 583 is nowcast and one week is unobserved.
* **Width grows with horizon** (90% legs ×0.58–×1.66 at +2, ×0.51–×1.97 at +3, ×0.45–×2.31 at +4), and
  it is **wider on both sides than last round** at matching horizons because the series has reversed
  direction twice in three weeks (ratios 0.830, 0.800, 1.175) and because two consecutive weeks are now
  WHO-unconsolidated. Three identified mechanisms drive the tails rather than generic noise:
  (i) **North Kivu demonstrated a +43% Mon–Fri week and opened a new health zone**, and with ring opening
  at 60%, 27% of its patients outside standardized structures and a 59.1% CFR there is a live mechanism
  for that to compound; (ii) **a July-scale retrospective reconciliation** (369 cases in one day on
  22 July) is possible after two unconsolidated weeks and sits in the hi90 leg only; (iii) symmetrically,
  Ituri's established foci were declining at **−29.5% (Bunia), −45.3% (Rwampara), −48.6% (Nizi)** over
  WHO's last 21-day window, and bed, laboratory and burial capacity are all well below saturation in
  that province, so a renewed national decline of −15 to −20%/week is a genuine lower-tail path.
* **Death bands are wider than case bands at matching horizons** (+4 leg 93–557 around 219, ×0.42 to
  ×2.54, versus 199–1 018 around 440, ×0.45 to ×2.31) because the death channel carries a documented
  backlog — 408 unallocated Ituri treatment-centre deaths unrefreshed since 8 September, Ituri burial
  coverage of 62–73% with 19 bodies unswabbed on 27 September — on top of the case-side uncertainty it
  inherits through the death:case ratio.

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (9 d) | 432 | 532 | **583** | 630 | 789 |
| cases +2 | 266 | 390 | **457** | 523 | 761 |
| cases +3 | 229 | 369 | **452** | 537 | 892 |
| cases +4 | 199 | 346 | **440** | 539 | 1 018 |
| deaths +1 (9 d) | 199 | 259 | **289** | 319 | 425 |
| deaths +2 | 122 | 187 | **224** | 262 | 407 |
| deaths +3 | 105 | 179 | **223** | 270 | 477 |
| deaths +4 | 93 | 169 | **219** | 274 | 557 |

Worked cumulative example at +4 (cases): lo90 = 8 442 + (432+266+229+199) = 8 442 + 1 126 = **9 568**;
median = 8 442 + (583+457+452+440) = 8 442 + 1 932 = **10 374**; hi90 = 8 442 + (789+761+892+1 018) =
8 442 + 3 460 = **11 902**.

**Scenario anchoring of the 90% legs.** A sustained **−20%/week** from 450 gives weeks 41–44 of 360, 288,
230, 184 and a +4 leg of 189 — just below the lo90 of 199, i.e. about a 4th-percentile path. A sustained
**−15%/week** gives 383, 325, 276, 235 and a leg of 240, between lo80 (255) and lo70 (305), i.e. about
the 17th percentile. A sustained **+10%/week** gives 495, 545, 599, 659 and a leg of 664, about the 77th
percentile; **+20%/week** gives 540, 648, 778, 933 and a leg of 938, about the 88th. Implied sustained
weekly ratios read off the +4 leg: (194/450)^(1/4) = **0.810 (−19.0%/week)** at lo90 and
(1 013/450)^(1/4) = **1.225 (+22.5%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at +4:** lo90 4 599/9 568 = **48.07%**,
lo50 4 874/10 079 = **48.36%**, median **48.53%**, hi50 5 205/10 671 = **48.78%**,
hi90 5 946/11 902 = **49.96%** — all bracketing the observed 48.329%, inside the provincial envelope
(**46.0% Ituri – 59.1% North Kivu**) and far below the known-outcome CFR (**64.84%**). Implied weekly
death:case at matching +4 quantiles: 0.467 / 0.488 / 0.498 / 0.508 / 0.547 — inside or just above the
observed weekly range 0.467–0.573.

## 4. Turning points (`forecasts/all/turning_points/2026-10-06.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 586 → 572 → 475 → 383 → **≈450**;
three consecutive declines followed by a **+17.5%** rebound; week-on-week ratios **0.976, 0.830, 0.800,
1.175**; the one-week Rt proxy is **1.38** while the two-, three- and four-week proxies are **0.94, 0.84,
0.86** and the two-week-block rate is **−10.8%/week**; the rebound is corroborated by positivity
(12.71% → 16.08% pooled on an identical sample base) and localised in **North Kivu (+43% Mon–Fri, a new
health zone, 33 cases on 2 October against Ituri's 28)**, while Ituri oscillates around −4%/week.
*Deaths:* weekly confirmed deaths 276 → 284 → 222 → 192 → **≈220**; ratios **1.029, 0.782, 0.865, 1.146**;
noisier than cases; the last observed day printed **38 deaths, 22 of them community deaths**, and the
community share rose to **69.2%** of week-40 deaths. Deaths lag cases by the onset-to-death interval, so
the death curve is currently drawn from the *smaller* case cohorts of weeks 38–39, which mechanically
depresses the contemporaneous ratio (0.501 → 0.489).

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now
(W(0) = 450 cases, 220 deaths), not by the extreme touched; up-then-down paths are `plateau`.

* `continued_trend`: the present regime persists. The honest description of the present regime is the
  **shallow multi-week decline measured over three to four weeks** (−4.1%/week in Ituri, −6.4%/week
  nationally over four weeks, −10.8%/week on two-week blocks), i.e. a **sustained weekly ratio in
  [0.90, 0.99]**. Levels: cases +1 [405, 446], +2 [365, 441], +3 [328, 437], +4 [295, 432];
  deaths +1 [198, 218], +2 [178, 216], +3 [160, 214], +4 [144, 211].
* `plateau`: the decline is **arrested** — endpoint above the continued band but no higher than
  **1.10 × W(0)** (cases ≤ 495, deaths ≤ 242). Up-then-down and down-then-back-up paths land here.
* `reacceleration`: endpoint **> 1.10 × W(0)** and rising (cases > 495, deaths > 242).
* `peak_decline`: a decisive steepening into sustained extinction dynamics — endpoint **below** the
  continued band's floor, i.e. a sustained rate steeper than −10%/week (cases < 405 / 365 / 328 / 295;
  deaths < 198 / 178 / 160 / 144). The outbreak's own peak is behind it (WHO records the seven-day
  average peaking in mid-August), so this regime reads as *the post-peak decline resuming decisively*.

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles is converted
to a weekly rate by subtracting the components of the leg that are not week W(+k): for `+1`,
W(+1) = leg − 130 (the 124-case weekend nowcast plus the 6-case backfill); for `+2..+4`,
W(+k) = leg − 5 (backfill). The four regimes are then read off as the probability mass falling in each
level band, so **every path is classified, not just the median**. Worked examples (cases):

* **+1:** the W(+1) ladder (5th…95th) is 302, 340, 377, 390, 402, 413, 424, 433, 443, **453**, 461, 470,
  479, 489, 500, 512, 535, 576, 659. P(W < 405) interpolates between the 25th (402) and 30th (413)
  percentiles: 0.25 + (3/11) × 0.05 = **0.2636** → raw `peak_decline`. P(W ≤ 446) between the 45th (443)
  and 50th (453): 0.45 + (3/10) × 0.05 = **0.4650**, so raw `continued_trend` = 0.4650 − 0.2636 =
  **0.2014**. P(W ≤ 495) between the 70th (489) and 75th (500): 0.70 + (6/11) × 0.05 = **0.7273**, so raw
  `plateau` = **0.2623** and raw `reacceleration` = **0.2727**. Sum 1.0000 ✓.
* **+4:** ladder 194, 250, 300, 321, 341, 360, 379, 397, 416, **435**, 452, 470, 489, 510, 534, 561, 620,
  732, 1 013. P(W < 295) = 0.10 + (45/50) × 0.05 = **0.1450**; P(W ≤ 432) = 0.45 + (16/19) × 0.05 =
  **0.4921** ⇒ raw `continued_trend` **0.3471**; P(W ≤ 495) = 0.65 + (6/21) × 0.05 = **0.6643** ⇒ raw
  `plateau` **0.1722**, raw `reacceleration` **0.3357**. Sum 1.0000 ✓.

Two documented adjustments to the raw level-based reading:
1. **Shape correction (+2..+4).** A level-only rule mis-classifies paths that dip below the band and
   rebound into it, or that stall and then resume: by the specification these are `plateau`, not
   `continued_trend` or `peak_decline`. The share of in-band paths reaching the band via a mid-window
   reversal is taken as **0 / 8% / 14% / 20%** of the `continued_trend` mass and **0 / 5% / 8% / 10%** of
   the `peak_decline` mass at +1/+2/+3/+4 (growing with the number of intermediate weeks) and moved to
   `plateau`. At +4: 0.3471 × 0.20 = 0.0694 and 0.1450 × 0.10 = 0.0145 moved ⇒ ct 0.2777, pd 0.1305,
   pl 0.2561.
2. **Sustainment qualifier at +1.** A single steep week cannot establish "a peak then *sustained*
   decline", so 0.06 of the raw +1 `peak_decline` mass (0.2636 → 0.2036) is returned to
   `continued_trend`, and 0.03 of `reacceleration` (a one-week batch reads as a stall) is moved to
   `plateau`.

**DRC cases:** `continued_trend` **0.26 / 0.25 / 0.27 / 0.28**; `plateau` **0.29 / 0.25 / 0.24 / 0.30…**
— as written to the CSV: `plateau` **0.29 / 0.25 / 0.24 / 0.26**; `peak_decline`
**0.21 / 0.18 / 0.14 / 0.13**; `reacceleration` **0.24 / 0.32 / 0.35 / 0.33** (each set sums to 1.00;
`any_substantial_change` **0.74 / 0.75 / 0.73 / 0.72**).

**DRC deaths** are derived the same way from their own leg ladders (W(+1) = leg − 67 to strip the
weekend nowcast and backfill; leg − 2 thereafter). Worked example at +1: the ladder is 132, 156, 177,
185, 192, 198, 204, 210, 216, **222**, 227, 233, 239, 245, 252, 260, 275, 302, 358; P(W < 198) = **0.30**
exactly (198 is the 30th percentile), P(W ≤ 218) = 0.45 + (2/6) × 0.05 = **0.4667**, P(W ≤ 242) =
0.65 + (3/6) × 0.05 = **0.6750** ⇒ raw ct 0.1667, pl 0.2083, pd 0.3000, re 0.3250. The +1 sustainment
qualifier is applied harder for deaths (0.08 moved from `peak_decline` to `continued_trend`) because the
death series is the noisier of the two (ratios 1.029, 0.782, 0.865, 1.146), and at +2 a further 0.02 is
moved from `peak_decline` to `continued_trend` because deaths *lag* a plateauing case curve and
therefore cannot fall much faster than cases for long. Result: `continued_trend`
**0.25 / 0.25 / 0.25 / 0.26**; `plateau` **0.24 / 0.22 / 0.22 / 0.24**; `peak_decline`
**0.22 / 0.18 / 0.15 / 0.13**; `reacceleration` **0.29 / 0.35 / 0.38 / 0.37**;
`any_substantial_change` **0.75 / 0.75 / 0.75 / 0.74**.

All values are interior; the series are point-in-time and are **not** monotone (`peak_decline` falls,
`reacceleration` crests at +3), which the specification permits. Note that **no regime now exceeds 0.29
for cases or 0.38 for deaths** — the flattest distribution this forecast series has produced. That is the
deliberate consequence of §3.4: a series whose week-on-week ratio has gone 0.830, 0.800, 1.175 does not
support a confident regime call, and the prior round's 0.51 on `continued_trend` was falsified by
precisely that volatility. `any_substantial_change` is high (0.72–0.75) and roughly flat across horizons
because the median path itself already sits in the `plateau` band at +1 and +2 — the forecast's central
statement is that **the decline has stopped**, which is itself a substantial change from the regime that
held through weeks 37–39.

## 5. Spillover (`forecasts/all/spread/2026-10-06.csv`)

`source_countries = DRC`. Nine land-border neighbours + `ANY_NEIGHBOUR`. WHO's rapid risk assessment as
of **20 September 2026** remains the newest and is unchanged: risk of further spread **very high within
DRC**, **high for neighbouring countries sharing land borders**, low elsewhere in Africa and globally.
INSP repeats in its key messages for **27, 28, 29, 30 September and 1 and 2 October** both the call to
**pursue cross-border surveillance with South Sudan** and the call to **reinforce preparedness and
response in the Fluvial Corridor and the surrounding areas, notably Sud Ubangi**. The 13 September
priority categorisation stands: DRC **1A**; **Uganda, CAR, South Sudan, Republic of the Congo, Burundi,
Rwanda 1B**; **Angola, Ethiopia, Tanzania, Kenya, Zambia 2**, with an average readiness score of **58%**,
**90%** of readiness assessments submitted and **all ten Priority 1 and 2 countries (100%) having
completed and shared contingency plans**, up from nine a week earlier.

Terminal (+4, the 26 days from the 2026-10-06 cutoff to 2026-11-01) importation probabilities and their
in-repo drivers:

* **Uganda 0.300** (prior round 0.270) — **the largest upward move, and it reverses last round's cut.**
  *Precedent:* 20 confirmed cases, **15 imported, 5 local**, most recently a DRC–Uganda truck driver
  symptomatic 15 June. *Up:* the Uganda-facing province has gone from cooling to accelerating — North
  Kivu **116 → 160/week (+38%)** with matched-window positivity **10.43% → 13.05%** and **28.4% on
  2 October**; **every zone on the corridor notified on 1 or 2 October** — Beni, Butembo, Katwa,
  Mabalako, Kalunguta, Musienene, Lubero, Kyondo, Kayna, **Alimbongo (newly affected)** all 10-02, and
  **Oicha, Mutwanga (the Kasindi–Bwera crossing zone) and Masereka** 10-01; **17 of North Kivu's 34
  health zones are now affected**; traveller volumes at the points of entry ran **247 045 – 275 103 per
  day** at 97%+ screened. *Down:* Uganda is `ended` with **103 case-free days**, 0 active contacts,
  831/831 contacts completed and **3 525 persons tested for 20 cases (0.57% positivity)**; all strategic
  points of entry and control were **100% functional** in Ituri, North Kivu and Tshopo on every day
  27 September – 2 October; Priority 1B with a completed readiness assessment and contingency plan.
  *Base rate:* 0 events in the **14.714 weeks** since 21 June (103 days) ⇒ Jeffreys weekly hazard
  0.5/(14.714 + 0.5) = 0.5/15.214 = **0.032864** ⇒ over 26 d = 3.7143 weeks,
  1 − exp(3.7143 × ln 0.967136) = 1 − exp(−0.124123) = **0.1167**; lifted for the corridor's
  re-acceleration, the traveller volumes and the realised 15-import precedent, trimmed for the border
  posture ⇒ **0.300**. P(local | imported) = **0.40** (5 local followed 15 imports — the only
  data-anchored ratio in this file) ⇒ local **0.120**.
* **South Sudan 0.185** (prior 0.190) — essentially flat, with the drivers pulling in opposite
  directions. *Down:* **Dungu Health Zone, which borders South Sudan, has not notified a confirmed case
  since 18 September** — 14 days — and Haut-Uélé is flat at ≈24/week (24 → 24) rather than rising.
  *Up:* INSP repeats the South Sudan cross-border key message on **all six** of the most recent reporting
  days; Wamba and Rungu notified on 2 October and Boma Mangbetu on 1 October; the province's measurement
  remains weak (contact follow-up 82.7–84.9%, 807/976 and 882/1 039 contacts seen). *Offsets:* Priority
  1B; completed contingency plan; regional deployments to high-risk Member States commenced with South
  Sudan; UNICEF delivered two vehicles and a decontamination kit to Isiro on 30 September and IPC kits to
  the Boma Mangbetu, Pawa and Wamba referral hospitals on 2 October. Local ratio 0.37 ⇒ **0.068**.
* **Central African Republic 0.108** (prior 0.110). **Sud Ubangi — which borders CAR and RoC — has
  notified no confirmed case since 22 September**, and INSP records "Sud Ubangi notified no confirmed
  case in the previous 24 hours" on 28 and 30 September and 1 and 2 October; **Bas Uélé has notified
  nothing since 26 September**. Against that, INSP has escalated the Fluvial Corridor message to a daily
  standing call naming Sud Ubangi explicitly, and Bas Uélé's logistics are critical — **chlorine stock
  25 kg and diesel out of stock** on 30 September and 1 October, no standardized treatment centre and no
  ambulance. *Offsets:* Priority 1B; completed contingency plan; surveillance teams deployed to Ganga and
  Viadana every day 28 September – 2 October; IPC inputs from FHI 360 and UNICEF received; three of four
  Buta triage points functional on 1 October and **all three functional on 2 October**. Net ≈ unchanged.
  Local ratio 0.35 ⇒ **0.038**.
* **Republic of the Congo 0.090** (prior 0.088). The same Ubangi-river driver (Bulu health zone faces
  RoC) plus the **Kisangani river hub**: Makiso-Kisangani notified on **2 October**, Mangobo on
  28 September; INSP records a **lull in Tshopo relative to the previous 72 hours** on 30 September and
  1–2 October, yet the province still confirmed 2 cases on 2 October. Measurement and IPC gaps persist —
  the Zawadi health centre triage area was found **not effective** on 1 October and the Wandungu health
  centre (Kabondo) had **no triage area and poor waste management** on 2 October; the Makiso-Kisangani
  referral-hospital incinerator is broken and IPC inputs are insufficient. *Offsets:* Priority 1B;
  completed contingency plan; 173 and then 186 providers briefed at 100% coverage on 1–2 October; the
  integrated training of 150 private-sector frontline providers at Makiso-Kisangani **completed on
  2 October**; two rented vehicles received 1 October. Local ratio 0.32 ⇒ **0.029**.
* **Rwanda 0.082** (prior 0.072) — up. **Goma remains `ended`** (last case 25 May) and **South Kivu
  `ended`** (29 May), but North Kivu's growth is extending **southward along the RN2 axis**: **Kayna
  (10-02)**, **Alimbongo (10-02, newly affected, in Lubero territory)**, **Lubero (10-02)**, **Musienene
  (10-02)** and **Kalunguta (10-02)** are now the southernmost affected zones, and the province added a
  health zone this week. Priority 1B with a completed contingency plan. Local ratio 0.35 ⇒ **0.029**.
* **Burundi 0.042** (prior 0.038) — up marginally for the same southward-creep reason; adjacent South
  Kivu is still `ended` with no recent transmission, so the lift is small. Priority 1B, completed
  contingency plan. Local ratio 0.36 ⇒ **0.015**.
* **Tanzania 0.020, Zambia 0.013, Angola 0.010** (prior 0.019 / 0.013 / 0.010). No affected zone adjacent
  (South Kivu `ended`; Sud Ubangi and Bas Uélé are remote from all three and both are silent; Angola's
  DRC border provinces are unaffected); all three are Priority 2 with completed contingency plans.
  Local **0.006 / 0.004 / 0.003**.

**Drivers I could not assess** and have therefore carried only as a structural prior, flagged: the
*sensitivity of neighbour detection*, which sets the local:imported ratio at 0.30–0.37 for every
neighbour except Uganda (whose 0.40 is data-anchored at 5 local per 15 imports); the actual volume of
informal crossings on the Ubangi and the Dungu–South Sudan frontier (no in-repo data); and any
neighbour-side testing volumes other than Uganda's 3 525.

**Hazard accumulation.** The event window runs from the **information cutoff** (2026-10-06), so the
elapsed-day fractions at +1..+4 are 5/26 = 0.192, 12/26 = 0.462, 19/26 = 0.731, 1.000. Weights adopted:
**0.21 / 0.48 / 0.74 / 1.00**, shaded very slightly *forward* at +1 and +2 — the opposite shading to last
round, and for the same reason the numbers file has changed sign: border-province prevalence (North Kivu
in particular) is rising now and the median path flattens later, so slightly more of the hazard falls
early in the window.

**`ANY_NEIGHBOUR` = 1 − Π(1 − p_i)**, under an assumption of **approximate conditional independence**:
the nine hazards act on nine different frontiers, corridors and health-zone clusters, and the one common
driver — national prevalence and its border-province composition — is already embedded in each `p_i`, so
the residual dependence is weak and positive. Weak positive dependence would shade `ANY` marginally down;
the values are therefore read as a mild upper estimate within the stated bounds.
Imported **0.167 / 0.348 / 0.492 / 0.610** (Σp_i = 0.179 / 0.408 / 0.630 / 0.850; max p_i = 0.063 /
0.144 / 0.222 / 0.300); local **0.063 / 0.142 / 0.211 / 0.277** (Σp_i = 0.065 / 0.151 / 0.231 / 0.312;
max p_i = 0.025 / 0.058 / 0.089 / 0.120). Worked example at +4 imported:
Π(1−p_i) = 0.700 × 0.815 × 0.892 × 0.910 × 0.918 × 0.958 × 0.980 × 0.987 × 0.990 = **0.39004** ⇒ ANY =
**0.60996 → 0.610**, and 0.300 ≤ 0.610 ≤ 0.850 ✓. Every series is non-decreasing, `local ≤ imported` for
each neighbour and for the aggregate at every horizon, and all probabilities are interior (0.001–0.610).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-10-06.csv`)

Signals triangulated for DRC at **2026-10-02**:

1. **Observed-vs-plausible CFR.** Reported 4 080/8 442 = **48.329%**. Provincial spread runs **46.04%
   (Ituri** — the best-ascertained province by laboratory decentralisation and bed base, 1 015 beds at
   37.2% occupancy) to **59.08% (North Kivu**, 27% of patients outside standardized structures). Taking
   death ascertainment **0.700** and a true CFR of **40%**: true deaths = 4 080/0.700 = **5 828.6**; true
   cases = 5 828.6/0.40 = **14 571.4**; case reporting rate = 8 442/14 571.4 = **0.5793**. At a true CFR
   of 38%: 15 338.4 ⇒ **0.5504**. At 42%: 13 877.6 ⇒ **0.6083**. Central **0.55–0.61**, midpoint
   **0.58**.
2. **The decisive negative move: positivity rose sharply on a flat-to-shrinking testing base.** Matched
   Monday–Thursday windows pooled across Ituri and North Kivu: samples **1 511 → 1 511 (0.0%)**,
   positives **192 → 243 (+26.6%)**, positivity **12.71% → 16.08%**; national matched Tuesday–Friday
   windows: samples **−7.3%**, positives **+25.5%**, positivity **12.70% → 17.18%**, reaching **20.4% on
   2 October**. Rising positivity on a static denominator is the cleanest available evidence that the
   testing effort is not keeping pace with incidence, and it directly reverses the signal that drove last
   round's upgrade to 0.585.
3. **The suspect pipeline outran sampling.** Validated suspected cases per day rose **283 (27 Sep) → 334
   → 425 → 514 (1 Oct) → 405 (2 Oct)** while samples analysed stayed at **270–474/day**. The laboratory
   is not the constraint (26 active laboratories, >4 700 samples/day of capacity per WHO's 20 September
   report); sample *collection* is.
4. **Case-finding effort is intact and rising.** Alert volume **1 812 (27 Sep), 2 621, 1 971, 2 688,
   2 402, 2 493 (2 Oct)** — Mon–Fri up **14.0%** on week 39 — with verification at 96.9–99.9% on five of
   six days, and **investigation of validated suspects at 95.8–100%**.
5. **The isolation step improved.** Transfers of investigated suspects to transit or treatment centres
   ran **115/283 = 40.6% (27 Sep), 218/334 = 65.3% (29 Sep), 255/514 = 49.6% (1 Oct), 207/405 = 51.1%
   (2 Oct)**, against the **35.0%** WHO recorded for the week to 20 September — a real improvement in the
   step that last round identified as the cascade's critical weakness.
6. **Ring opening in the epicentre improved.** Ituri opened **23/37 (62%, 27 Sep), 14/33 (42%), 19/34
   (55%), 23/41 (56%), 18/29 (62%), 21/39 (53%, 2 Oct)** against 13/41 (31.7%) on 20 September. North
   Kivu moved the other way: **30/36 (83%, 27 Sep) → 15/25 (60%, 2 Oct)**.
7. **Contact follow-up is deteriorating on a rising workload**: 82.0% (28 Sep), 78.7%, 80.6%, 81.3%,
   **73.1% (2 Oct)**, on a workload that rose from 30 159 to **32 654** contacts; North Kivu ran
   **71.4–78.5%** and no province reached the 95% threshold on any day.
8. **Community-level reporting is thin and volatile.** North Kivu notified **256 of 650 expected
   community alerts (39.4%) on 1 October** and 466/650 (71.7%) on 2 October; Ituri's community-engagement
   feedback ran **58 of 90 (64%) on 1 October** and 244 of 256 (95%) on 2 October.
9. **Post-mortem confirmation is still a third of detection**: community deaths confirmed by post-mortem
   swab were **108 of the 326** week-40 Mon–Fri confirmations (**33.1%**), against 123 of 383 (32.1%) in
   week 39 — nearly one confirmation in three is still made only at death.
10. **Bodies still escape ascertainment in the epicentre.** Ituri safe-burial coverage ran **60/87
    (27 Sep, with 19 bodies not swabbed), 58/82 (70%), 60/82 (73%), 54/76 (71%), 57/92 (62%), 49/69 (71%)**
    — materially worse than the 86.5% national coverage WHO recorded for week 38. North Kivu is the
    counter-example: **51 of 51 burial alerts executed and all 51 bodies swabbed on 2 October**.
11. **Whole indicators dropped out.** Alert verification fell to **57.9% on 30 September**; the
    **active-health-zone count was absent from reports N°136 and N°140**; the **health-worker infection
    count was absent from N°141**; provincial traveller components did not reconcile on 27 September.
12. **Health-worker infections continue** — cumulative **258 (27 and 29 Sep) → 270 (1 Oct)**, twelve
    further Congolese health workers within two reporting days — evidence of continuing undetected
    exposure. **Vaccination of frontline personnel was interrupted**: an ERVEBO stock-out halted
    vaccination and the Ervebo/BDBV cross-immunity study in Ituri on **30 September**, and no Ituri
    vaccination figure appears for 1 or 2 October.

**Signals I could not assess:** no in-repo estimate of the fraction of infections that are
paucisymptomatic and never present; no serosurvey; no capture–recapture; no explicit onset-to-report
delay distribution (bearing on §7); and no denominator for suspected cases never tested, since the
suspected-case columns of the daily file are stale at 2026-08-04.

⇒ **DRC cases `reporting_rate` 0.565** (50% 0.460–0.652; 90% 0.358–0.765) ⇒ `underreporting_rate`
**0.435** (0.348–0.540; 0.235–0.642) and `underreporting_factor` **1.77** (1.53–2.17; 1.31–2.79).
A **deterioration** on last round's 0.585: signals 2, 3, 7, 8, 10 and 11 outweigh 4, 5 and 6, and the CFR
triangulation independently centres on 0.58. The median is set just below the CFR central because the
CFR route is insensitive to a simultaneous fall in case *and* death detection, whereas the sample-
collection bottleneck (signals 2–3) is a one-sided negative.

**DRC deaths `reporting_rate` 0.700** (0.620–0.775; 0.505–0.878) ⇒ **0.300** (0.225–0.380; 0.122–0.495)
and factor **1.43** (1.29–1.61; 1.14–1.98). A marginal deterioration on last round's 0.715: the community
share of confirmed deaths rose **61.3% (wk 38, WHO) → 64.1% (wk 39) → 69.2% (wk 40)** while Ituri's
safe-burial coverage ran only **62–73%** with 19 bodies unswabbed on 27 September and the **408
unallocated Ituri treatment-centre deaths remain unrefreshed since 8 September**. Held up by North Kivu's
**100% burial coverage with 100% swabbing** on 2 October and by the sheer volume of post-mortem
confirmations (108 in five days), which shows the community-death detection channel is working even as
its share grows.

Factor legs mirror correctly: 1/0.565 = **1.77** (median), 1/0.652 = **1.53** is the *lo50*,
1/0.460 = **2.17** the *hi50*, 1/0.765 = **1.31** the *lo90*, 1/0.358 = **2.79** the *hi90*; and for
deaths 1/0.700 = 1.43, 1/0.775 = 1.29, 1/0.620 = 1.61, 1/0.878 = 1.14, 1/0.505 = 1.98.

**Arithmetic closure.** Implied true CFR = (4 080/0.700)/(8 442/0.565) = 5 828.6/14 942.5 = **39.01%**
against the reported 48.329%; and 0.39007 × (0.700/0.565) = 0.39007 × 1.238938 = **0.48325** ≈ the
observed 0.48329 (rounding) — the reported CFR is exactly the true CFR times the death:case ascertainment
ratio. Last round the pair was 0.715/0.585 = 1.22222 with an implied true CFR of 39.57%; this round the
ascertainment ratio **widens to 1.23894** (case detection fell faster than death detection) and the
implied true CFR eases **39.6% → 39.0%**, which sits comfortably below the outbreak's reported provincial
range (46.0%–59.1%) and far below its 64.84% known-outcome CFR.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast). Had it applied, the "Uganda ≤ DRC"
constraint would have been **violated**: 3 525 persons tested for 20 confirmed cases (0.57% positivity)
with 831/831 contacts completed implies a reporting rate near 0.90, far above DRC's 0.565. Emitting no
Uganda row is the coherent choice, not an omission.

## 7. Late reporting for the 2026-10-04 cohort (`forecasts/all/future_underreporting/2026-10-06.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **28 September – 4 October 2026**, restricted to those that will *eventually* be reported
as confirmed. All three quantities are fractions **of that eventually-reported cohort** — which is what
makes the specification's coherence identity `reporting_rate × (1 − still_unreported_+k)` = share of the
cohort's *true* cases reported by `+k` arithmetically valid. This is the basis introduced last round and
it is retained unchanged.

**Right-truncation as seen on 2026-10-06.** Five of the cohort's seven days are covered by reports
(`screened_reports.json`: INSP dailies through data date **1 October** and the Africa CDC brief with data
of **2 October**, screened 2026-10-06); there is **no report of any kind for data dates 3, 4 or
5 October**. But the binding truncation for an **onset-dated** cohort is *not* the missing bulletin — INSP
publishes daily and the 3–4 October bulletins will exist, they are merely unscreened — it is the
**onset-to-confirmation delay**, because a case with onset on, say, 2 October is not confirmed until its
alert, verification, investigation, sampling and laboratory result have run.

**Delay evidence actually available in the repo (and what is missing).**
* *Fast upstream steps:* alert verification **96.9–99.9%** on five of six days and **investigation of
  validated suspects at 95.8–100%** within 24 hours of notification.
* *The slow step, now faster than last round:* transfers of investigated suspects to transit or treatment
  centres ran **40.6% / 65.3% / 49.6% / 51.1%** of investigated suspects (27 Sep, 29 Sep, 1 Oct, 2 Oct)
  against the **35.0%** of the week to 20 September — so roughly half, not two thirds, of investigated
  suspects are now not sampled in a centre on the day of investigation.
* *Laboratory turnaround is not the constraint:* 270–474 samples analysed per day against WHO's recorded
  capacity above 4 700/day across 26 laboratories, 16 of them near-point-of-care.
* *A third of confirmations are made at death:* **108 of 326 (33.1%)** week-40 Mon–Fri confirmations were
  community deaths confirmed by post-mortem swab, so for that third the onset-to-confirmation delay is
  essentially the onset-to-death interval.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curve below is therefore a structural construction
  anchored on the four bullets above and on general epidemiology of Ebola surveillance, and is flagged as
  the largest single judgement in this deliverable.

**Case delay curve adopted** (cumulative share of an onset cohort confirmed within *d* days of onset),
marginally faster than last round's because the isolation/transfer step improved from 35% to ~50%:
F(0)=0.025, F(1)=0.080, F(2)=0.165, F(3)=0.280, F(4)=0.400, F(5)=0.520, F(6)=0.620, F(13)=0.945,
F(20)=0.985, F(27)=0.993, F(34)=0.9975 (median ≈ 4.8 days). Averaging over the seven onset days of the
cohort (onset on day j has 7 − j days available at the week's end):
share confirmed by **2026-10-04** = (0.620+0.520+0.400+0.280+0.165+0.080+0.025)/7 = 2.090/7 = **0.2986 →
0.300** ⇒ `unreported_this_week` = **0.700**.
By the end of **+1** the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
gives 0.666, 0.713, 0.759, 0.806, 0.852, 0.899, 0.945, mean 5.640/7 = **0.806**. By **+2** (14–20 days)
the mean is 6.776/7 = **0.968**; by **+3** (21–27) 6.927/7 = **0.990**; by **+4** (28–34) 6.969/7 =
**0.9955**.
⇒ `still_unreported_fraction` **0.194 / 0.032 / 0.010 / 0.005** and `late_report_fraction`
**0.506 / 0.162 / 0.022 / 0.005**.
Identity on the median scenario: 0.506 + 0.162 + 0.022 + 0.005 + 0.005 = **0.700** ✓

**Death delay curve adopted.** Deaths are dated by date of death and split **≈31% facility / ≈69%
community** (week 40 Mon–Fri: 48 intra-CTE and 108 community of 156). A facility death is a death in an
already-confirmed patient and enters the same day's bulletin (F(0) ≈ 0.85); a community death requires a
post-mortem swab and a laboratory result, and Ituri's burial coverage is only **62–73%** with 19 bodies
unswabbed on 27 September (F(0) ≈ 0.22, F(1) ≈ 0.56, F(2) ≈ 0.79). Blending at 0.31/0.69:
F(0)=0.415, F(1)=0.675, F(2)=0.843, F(3)=0.913, F(4)=0.944, F(5)=0.960, F(6)=0.970 ⇒ same-week share =
5.720/7 = **0.817 → 0.800** after a trim for the **408 unallocated Ituri treatment-centre deaths** and the
resistance-driven swab failures ⇒ `unreported_this_week` = **0.200**. The cohort's cumulative reported
shares are then **0.800 (week end), 0.960 (+1), 0.983 (+2), 0.992 (+3), 0.996 (+4)**
⇒ `still_unreported_fraction` **0.040 / 0.017 / 0.008 / 0.004** and `late_report_fraction`
**0.160 / 0.023 / 0.009 / 0.004**. Identity: 0.160+0.023+0.009+0.004+0.004 = **0.200** ✓

**Why deaths are much less truncated than cases, and why the gap narrowed this round:** the death cohort
is indexed by an event that is itself the detection trigger for roughly two thirds of it and that occurs
inside a treatment centre for the other third, whereas the case cohort is indexed by an event (onset)
that precedes every step of the detection cascade. The gap narrowed — deaths moved from 0.160 to 0.200 —
because the **community share of confirmed deaths rose from 64.1% to 69.2%** and because Ituri's burial
coverage (62–73%) is materially worse than the national 86.5% that informed last round.

**Intervals.** Quantiles are built from 19 scenarios indexed by the delay-curve speed (median 3.5 days at
the fast end, 7.5 days at the slow end) with a second, orthogonal driver for tail shape (fast laboratory
catch-up versus a dragged backlog — the latter evidenced by the unrefreshed 408-death block and Bas
Uélé's 25 kg of chlorine and out-of-stock diesel, the former by the 4 700/day spare laboratory capacity
and the 95.8–100% investigation rates). Because the map from scenario to *incremental*
`late_report_fraction` is non-monotone (a slower curve both delays and flattens the arrivals), the
identities hold exactly on each scenario but only approximately at the quantile level, as the
specification allows. `still_unreported_fraction` is non-increasing in k **at every quantile level**
(e.g. cases hi90 0.345 ≥ 0.118 ≥ 0.052 ≥ 0.032; deaths lo90 0.013 ≥ 0.005 ≥ 0.002 ≥ 0.001) and never
exceeds `unreported_this_week` at the same level. All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive
   distribution** as the Numbers file: each of the 19 leg quantiles is converted to a weekly rate
   (subtracting 130 at +1 to strip the 10-03/10-04 weekend nowcast and the backfill; subtracting 5
   thereafter) and the mass in each level band is summed — every path is classified, not the median
   (§4 shows the +1 and +4 case arithmetic and the +1 death arithmetic in full). The median path's
   weekly ratios (1.007, 0.998, 0.989, 0.973; Rt ≈ 1.02 → 0.94) sit **above** the `continued_trend`
   ceiling at +1 and +2 and inside it only at +4 — which is precisely why `plateau` is modal at +1
   (0.29) and `reacceleration` carries 0.24–0.35, and why `any_substantial_change` is high and flat at
   0.72–0.75. **Changed from the prior round:** the continued band has been re-defined from
   [0.80, 0.94]/week to [0.90, 0.99]/week because the measured trend changed; `reacceleration` rose from
   0.09–0.12 to 0.24–0.35 because the prior's 0.09 bin is what actually occurred; and no regime exceeds
   0.29 for cases, which is the honest width given week-on-week ratios of 0.830, 0.800 and 1.175 in
   three weeks.
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   5 October – 1 November**, at the §6 pair (cases 0.565, deaths 0.700). The assumption is defensible but
   is the main caveat on the median: the mechanism that moved §6 this round is a *sample-collection*
   bottleneck (positives +26.6% on an identical 1 511-sample base, validated suspects up 82% on flat
   sampling), and if sampling capacity expands to meet the larger suspect pool, reported counts would
   rise *faster* than true incidence — a reason the upper half of the Numbers bands is held wide. The
   reported death-to-case relationship is kept consistent with the *different* ascertainment of the two
   metrics: the implied true CFR is **39.01%** and the reported CFR is exactly
   0.39007 × (0.700/0.565) = **48.33%**; the forecast cumulative CFR rises only to **48.53%** at +4,
   which requires the ascertainment ratio to drift from 1.2389 to 0.48533/0.39007 = **1.2442**, i.e.
   +0.4% — so essentially the whole CFR drift in the Numbers file is the **provincial mix shift** toward
   North Kivu's 59.1% CFR (§3.6), not any assumed ascertainment change. Because the case reporting rate
   **fell** (0.585 → 0.565) by more than the death rate (0.715 → 0.700), the death bands are held wider
   than the case bands at matching horizons (§3.7).
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
   never arrive (case `underreporting_rate` 0.435, deaths 0.300), §7 the delay among reports that do
   (case `unreported_this_week` 0.700 of the eventually-reported cohort, deaths 0.200). The implied share
   of the **cohort's true** cases reported by `+k` is `reporting_rate × (1 − still_unreported_+k)`:
   cases **0.170 (week end) → 0.455 (+1) → 0.547 (+2) → 0.559 (+3) → 0.562 (+4)**, converging on the
   permanent 0.565; deaths **0.560 → 0.672 → 0.688 → 0.694 → 0.697**, converging on 0.700. Both are
   plausible: roughly one in six of the week's true infections is laboratory-confirmed inside the week
   itself, rising to about 45% within a further week and 56% within a month, while **56% of the week's
   true deaths are confirmed within the week** because roughly two thirds of confirmed deaths are
   detected *at* death. `still_unreported_+4` is a small residual (0.005 cases, 0.004 deaths) and the
   permanent loss lives entirely in §6 — the two files do not overlap.
4. **Late reporting ↔ numbers.** The DRC series is indexed by **confirmation date**, so the
   onset-to-confirmation delay of §7 is already embedded in the observed weekly confirmations; §7's
   backfill therefore adds **nothing** to §3.1's counts beyond the explicit **+5/week** retrospective
   allowance (which covers additions to *already past* confirmation dates, and has been exactly zero for
   six consecutive weeks). The two files are kept consistent in two concrete ways. First, the
   **10-03/10-04 weekend** is handled once and only once: it is the missing portion of the §7 cohort
   *and* the first two days of the §3.1 `+1` leg, and it enters the +1 median explicitly as **124 cases /
   64 deaths**, with the leg's 90% band held wide rather than narrowed. Second, **the recent rebound is
   read through §7's lag**: with a median onset-to-confirmation delay of about five days, week 40's
   confirmations reflect onsets centred around **23–29 September**, so the +17.5% printed this week is
   evidence about late-September transmission and the *most recent* onsets — including whatever is
   driving Alimbongo and the North Kivu axis — are still largely unconfirmed. That is an independent
   reason the median path holds a plateau rather than reverting to the week-39 level.
5. **Spillover ↔ the rest.** Same anchor (2026-10-02), same horizons, same hotspot reads. The five
   deliverables agree on *where* the epidemic is going: **North Kivu accelerating along the Uganda-facing
   axis with a new health zone** (≈160/week, +38%, positivity 10.4% → 13.1% and 28.4% on 2 October,
   Alimbongo affected, 17 of 34 zones, CFR 59.1%, ring opening down to 60%), **Ituri oscillating around a
   shallow decline** (≈259/week, −4.1%/week over three weeks, 37% bed occupancy, burial coverage 62–73%,
   ERVEBO stock-out), **Haut-Uélé flat with Dungu silent for 14 days** (≈24/week), **Tshopo in a stated
   lull but still confirming** (2 cases on 2 October, triage failures at Zawadi and Wandungu) and
   **Bas Uélé / Sud Ubangi silent since 26 and 22 September** but under a daily INSP Fluvial-Corridor
   call. Those reads map one-to-one onto the spillover moves: **Uganda 0.270 → 0.300**, **Rwanda
   0.072 → 0.082** and **Burundi 0.038 → 0.042** (North Kivu's growth and its southward extension to
   Kayna/Alimbongo along the RN2), against **South Sudan 0.190 → 0.185** (Dungu silent, Haut-Uélé flat)
   and **CAR 0.110 → 0.108** (Sud Ubangi and Bas Uélé silent), with **RoC 0.088 → 0.090** on the
   Kisangani hub. The hazard weights are **front-loaded (0.21/0.48/0.74/1.00)** against linear
   (0.19/0.46/0.73/1.00), mirroring a median path in which border-province prevalence is highest early in
   the window.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a neighbour, so
   its re-introduction hazard is counted exactly once and the "Uganda ≤ DRC" reporting-rate constraint
   cannot be violated (§6).
7. **Shared frame propagated everywhere.** `forecast_date` **2026-10-06**, `anchor_date` **2026-10-02**,
   `days_from_anchor` **9 / 16 / 23 / 30** and `horizon_date` **2026-10-11 / 2026-10-18 / 2026-10-25 /
   2026-11-01** are byte-identical in `numbers`, `turning_points` and `spread`; `underreporting` carries
   the same `anchor_date` with no horizon; `future_underreporting` carries the same `anchor_date` plus
   `current_week_ending` **2026-10-04** and `horizon_week_ending` equal to the same four Sundays. The
   nowcast W(0) = **450 / 220** of §3.1 is used identically in §3.5 (path construction), §4 (regime
   thresholds 405–446, 495 etc.), §6 (post-mortem and community-death shares) and §7 (cohort arithmetic).
8. **Interventions assessed, not assumed — and no pharmaceutical effect is credited.** There is **no
   licensed BDBV vaccine**: ChAdOx1 BDBV is in Phase 1 in the United Kingdom and mRNA-1469 in Phase 1 in
   Canada (from 4 August 2026); initial Oxford results were *expected* by end-September but the newest
   in-repo status is simply that "evaluation of BDBV-specific vaccine candidates is continuing" — **no
   result is reported**, and there is no route to deployment inside a window ending 1 November. Licensed
   ERVEBO is licensed only for Zaire ebolavirus. The **compassionate ERVEBO vaccination of frontline
   personnel** is therefore not credited with any effect on the median path, the regime probabilities,
   the spillover dampening or the underreporting nowcast — and in any case **it was stocked out and
   suspended in Ituri on 30 September and 1 October**, which is carried as an upward pressure on the
   Ituri multiplier (§3.5). On therapeutics, the **PARTNERS** platform trial has enrolled **515
   participants** across five treatment centres (MBP134, remdesivir) with **preliminary results expected
   in about 4–6 weeks and none reported**, and **EBO-PEP** (obeldesivir post-exposure prophylaxis) has
   reported none either, so no mortality or transmission effect is credited; the death:case path
   (0.490 → 0.498) is set from the observed series and the provincial CFR mix, not from therapeutics.
   **The interventions the evidence does support within the window are non-pharmaceutical and are
   credited**: the improvement in the isolation/transfer step (35.0% → ~50%) and in Ituri ring opening
   (31.7% → 42–62%) enters §6 as partial support for ascertainment and §7 as a marginally faster delay
   curve; the bed and treatment-centre expansion in North Kivu (Matanda and ITAV handed over 21
   September, **the Mabalako CTE at Mangina validated 2 October**, occupancy 63–72%) and its **100%
   burial coverage with 100% swabbing on 2 October** are why North Kivu's multiplier decelerates from
   ×1.08 to ×1.00 rather than compounding at +38%; conversely the **deteriorating contact follow-up
   (73.1% on 2 October)**, **North Kivu ring opening falling to 60%**, the **39% community-alert
   notification on 1 October**, the **ERVEBO suspension**, **Bas Uélé's 25 kg of chlorine and
   out-of-stock diesel** and the **broken incinerator and triage failures in Tshopo** enter as the reason
   the plateau does not turn back down and as the upper tail of §3.7 and the `reacceleration` mass of §4.

## 9. Self-check

* **Row counts:** numbers **16** (2 metrics × 2 types × 4 horizons); turning_points **40** (2 × 5 × 4);
  spread **80** (10 entities × 2 events × 4 horizons); underreporting **6** (3 quantities × 2 metrics);
  future_underreporting **18** (9 per metric).
* **Headers** match the specification exactly in all five files, including the full 19-quantile ladder
  `lo90…hi90` in `numbers`, `underreporting` and `future_underreporting`.
* **Interval ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row in all
  three interval-bearing files.
* **Numbers:** cumulative = anchor + running Σ new (8 442 + 583 + 457 + 452 + 440 = **10 374** ✓;
  4 080 + 289 + 224 + 223 + 219 = **5 035** ✓); **`+1` cumulative = anchor + `+1` new at every quantile**
  (e.g. cases lo90 8 442 + 432 = 8 874 ✓, hi90 8 442 + 789 = 9 231 ✓; deaths lo90 4 080 + 199 = 4 279 ✓,
  hi90 4 080 + 425 = 4 505 ✓); every cumulative quantile ≥ the anchor and non-decreasing across horizons
  at all 19 levels (cases lo90 8 874 < 9 140 < 9 369 < 9 568; hi90 9 231 < 9 992 < 10 884 < 11 902;
  deaths lo90 4 279 < 4 401 < 4 506 < 4 599; hi90 4 505 < 4 912 < 5 389 < 5 946); all values non-negative
  integers; implied cumulative CFR 48.07–49.96% at matching quantile pairs, bracketing the observed
  48.329%.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight metric-horizon cells (cases 0.26+0.29+0.21+0.24; 0.25+0.25+0.18+0.32; 0.27+0.24+0.14+0.35;
  0.28+0.26+0.13+0.33; deaths 0.25+0.24+0.22+0.29; 0.25+0.22+0.18+0.35; 0.25+0.22+0.15+0.38;
  0.26+0.24+0.13+0.37); `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` exactly at all eight cells; each
  metric's regimes are read from its own series and its own leg ladder; no 0.00 or 1.00; the series are
  point-in-time and non-monotone.
* **Spillover:** all 20 series non-decreasing across +1..+4; `local ≤ imported` for every neighbour and
  for `ANY_NEIGHBOUR` at every horizon; `max p_i ≤ ANY ≤ Σ p_i` at all four horizons for both events
  (+4 imported 0.300 ≤ 0.610 ≤ 0.850; +4 local 0.120 ≤ 0.277 ≤ 0.312; +1 imported 0.063 ≤ 0.167 ≤ 0.179;
  +1 local 0.025 ≤ 0.063 ≤ 0.065); all probabilities interior (0.001–0.610); the neighbour set is exactly
  the nine mandated land-border countries plus `ANY_NEIGHBOUR`.
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile with the legs correctly **mirrored** (1/0.765 = 1.31 is the *lo90*
  of the case factor, 1/0.358 = 2.79 the *hi90*; 1/0.878 = 1.14 and 1/0.505 = 1.98 for deaths); rates to
  3 dp, factors to 2 dp; deaths ≥ cases on `reporting_rate` at every quantile, as the detection-at-death
  logic requires; Uganda emits no row and the reason is documented.
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly on the
  median scenario for both metrics (0.506+0.162+0.022+0.005+0.005 = 0.700;
  0.160+0.023+0.009+0.004+0.004 = 0.200); `still_unreported` non-increasing in k at every quantile level
  and ≤ `unreported_this_week` at the same level; all fractions in [0, 1] to 3 dp; the identities are
  exact on every scenario and approximate at the quantile level, as specified.
* **Every current-outbreak figure above traces to one of the files listed in §1**; the five reconciliation
  checks of §2.1 close to the unit; the three reporting gaps found (active-health-zone count absent from
  N°136/N°140, health-worker count absent from N°141, traveller components not reconciling on
  27 September) are identified, quarantined and not used in the case or death basis; no external or
  remembered outbreak numbers are used anywhere.
