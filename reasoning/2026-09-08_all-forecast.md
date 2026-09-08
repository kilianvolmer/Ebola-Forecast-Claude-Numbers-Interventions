# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-09-08

One coherent pass covering reported case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting. Repository data only; no
internet, no code execution; every figure below traces to a file listed in §1 and every parameter is
derived by hand with the arithmetic shown. The companion `reasoning/2026-09-01_all-forecast.md` was
read as a prior and is **scored** against the realised data (§3.4), not copied.

**Headline change this round — the decline has stalled and reversed, and the reversal is geographic.**
Week 36 (31 Aug – 6 Sep) is running at **84.0 confirmed cases/day** over its six reported days
(504 cases, 31 Aug – 5 Sep) against week 35's **73.7/day** (516 in seven days), a **+14.0%** rise in
the daily rate and a nowcast weekly total of **≈572** against 516. The rise is **not** a testing
artifact: on matched six-day windows in the two provinces that carry 94% of the epidemic, sample
volume **fell 2.9%** (2 775 → 2 694) while positives rose **18.2%** (401 → 474) and pooled positivity
rose **14.4% → 17.6%**. The whole of the rise is **North Kivu**: 108 → **186** cases/week (+72%),
positivity **9.3% → 18.1%** on **16.9% fewer** samples, isolation over-saturated at **102.7–118.6%**
all week, a **16th** health zone affected (Kayna, 4 Sep), and a provincial case-fatality of **65.9%**.
Ituri is flat (361 → **352**, positivity 17.8% → 17.3%) and Haut-Uélé fell (41 → **31**). The Rt proxy
now **straddles 1 (0.92–1.24)** against 0.79–0.92 last round. WHO's newly available consolidation
(data 23 August) says exactly this: the outbreak "continues to evolve into a more complex and
geographically dispersed phase, in which modest reductions in some established hotspots are being
offset by intensification and emergence of transmission elsewhere", and the 3.1% 21-day decline it
measured "does not yet provide clear evidence of declining transmission". Last round's central
judgement — *an established, moderate decline* — is therefore **downgraded to a high plateau with a
rotating geography**, and the median path is flat-to-cresting rather than declining.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-09-05**. **All previously column-shifted rows are now repaired upstream** — 08-23 5 584/2 680/1 215, 08-25 5 713/2 744/1 269, 08-27 5 863/2 824/1 318, 08-29 6 041/2 911/1 366, 08-30 6 100/2 950/**1 383** — matching exactly the hand repairs of last round's §2.1, so **no repair is needed this round**. New rows: 08-31 **6 186 / 3 007 / 1 409** (isolation 830), 09-01 **6 250 / 3 039 / 1 439** (869), 09-02 **6 342 / 3 072 / 1 475** (770), 09-03 **6 436 / 3 095 / 1 495** (738), 09-04 **6 522 / 3 134 / 1 516** (817), 09-05 **6 604 / 3 175 / 1 548** (851). All three cumulative series strictly monotone throughout ✓ |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. All four GitHub confirmed-series files `downloaded_this_run: true`, `latest_date 2026-09-05`, `latest_value` **6 604 cases / 3 175 deaths / 1 548 recoveries / 851 isolation**. `insp_fallback` for **2026-09-05** = INSP SitRep **N°114** (`sitrep-n114-mvebdb-06-09-2026`, `SitRep_MVEBDB_114_05_09_2026.pdf`) with `values: {}` and `grid_indicators_found` = the four confirmed indicators, i.e. the row is GitHub-sourced and needed no substitution. **No new `insp_gap_fallbacks` for any date after 08-29** — the six new rows are clean. Suspected-case columns are stale (`latest_date 2026-08-04`) and are not used |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 795-803, status **active**, last confirmed case **2026-09-05**) carrying the verbatim INSP N°109–N°114 daily narrative used throughout; **Uganda country record (l. 3604-3610, status `ended`, last confirmed case 2026-06-21)**; province records Ituri (1598-1606, 09-05), North Kivu (4912-4920, 09-05), Haut-Uélé (13474-13482, 09-05), Tshopo (13900-13906, 09-02), Bas Uélé (15761-15767, **08-30**), South Kivu (7583-7589, `ended`, 05-29); health-zone records including the **new** zone **Kayna (16075-16083, North Kivu, first case 4 Sep, a living case)** and the Uganda- and Rwanda-facing corridor: **Mutwanga (15942-15948, 08-31)**, **Beni (8956-8962, 09-05)**, **Mabalako (15839-15845, 09-05)**, Butembo (5375-5381, 09-05), Katwa (5893-5899, 09-05), Kyondo (8578-8584, 09-05), Masereka (11479-11485, 09-05), Musienene (12479-12485, 09-04), Kalunguta (15336-15342, 09-03), Vuhovi (15566-15572, 09-04), Oicha (8262-8268, 09-02), Lubero (15519-15525, 09-05), Biena (16011-16017, 09-05), Goma (6056-6062, **`ended`, 05-25**); and the West-Nile/Lake-Albert set **Aru (8129-8135, 08-28)**, **Tchomia (11228-11234, 09-03)**, Ariwara (14150-14156, 08-17), Mahagi (14514-14520, **`silent`**, 07-27), Logo (10592-10598, 09-04), Aungba (9282-9288, 08-20); Haut-Uélé zones Isiro (15058-15064, 09-05), Pawa (14662-14668, 09-04), Wamba (13051-13057, 09-03), Rungu (15212-15218, 09-02), Gombari (15609-15615, 08-20); Bas Uélé zones Ganga (15974-15980, 08-30), Buta (15793-15799, 08-12), Viadana (15910-15916, 08-18); Tshopo zones Makiso-Kisangani (14247-14253, 09-02), Kabondo (15451-15457, 09-02), Mangobo (14401-14407, 09-01), Bafwasende (15652-15658, 08-27) |
| `data/spread-summaries/screened_reports.json` | Report inventory (l. 1085-1227): INSP dailies through data date **2026-09-05** (N°114, screened 2026-09-08); Africa CDC briefs through **2026-09-04** (screened 09-08); **a new AfroWHO weekly with data of 2026-08-23, screened 2026-09-05** — the first WHO consolidation since data of 16 August, so week 34 is now consolidated but **weeks 35 and 36 are not**. **No report of any kind for data date 2026-09-06**, which is what makes week 36 right-truncated (§7) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → **2026-07-28**, flat at **20 since 2026-06-21**. **No new rows this round** (76 consecutive zero days by the anchor date) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, **0 current admissions, 0 active contacts under follow-up**, 831 listed / 821 completed, 15 imported + 5 local, **3 525 persons tested**, 5 465 travellers screened |
| `data/context-summaries/context_summary.json` | Laboratory/diagnostic-capacity record (l. 7525, daily provincial samples and positives through **5 Sep**, plus WHO's 23 Aug network figures); alert & contact-follow-up record (5021, national and provincial daily rates and denominators through **5 Sep**); data-provisionality / harmonisation record (4232, unallocated-death series through **5 Sep**, WHO's 23 Aug caution on the 3.1% 21-day decline); isolation/bed record (11948, through **5 Sep**); points-of-entry records (5625 functionality/completeness, 14810 traveller volumes, 9563 refusals, 21057 security, all through **5 Sep**); safe-burial / post-mortem-swab records (12472, 13630, through **5 Sep**); infection-prevention / ring-opening records (1087 Ituri, 15944 North Kivu, through **5 Sep**); epidemic-trajectory / risk-assessment record (18954, WHO's 23 Aug "more complex and geographically dispersed phase" judgement and INSP's key messages through 5 Sep); community-death-share record (21503, through **5 Sep**); regional-readiness record (5898, WHO 23 Aug, nine repeat readiness assessments); Uganda re-introduction-risk record (5821, WHO 23 Aug); health-worker-infection record (532, 155 infections / 45 deaths); security record (3548); isolation-refusal/escape record (9020); provincial reporting-gap records (19282 South Kivu, 22102 Haut-Uélé, 23586/23698 Tshopo, 24950); referral/ambulance record (10771); psychosocial-coverage record (20683) |
| `data/npi-summaries/npi_summary.json` | Alert record (l. 673, daily national alert counts and verification through **5 Sep**); contact-tracing record (1520, daily national/provincial follow-up and denominators through **5 Sep**); **provincial laboratory record (2906, daily Ituri / North Kivu / Haut-Uélé / Bas Uélé / Tshopo samples analysed and positives, with living/deceased split, through 5 Sep)** — the key artifact-separation evidence; safe-burial record (2238, through 5 Sep); isolation/saturation record (3932, 4895, through 5 Sep); points-of-entry record (6271, through 5 Sep); logistics/supply record (5548) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial record (l. 4186): **MBP134 + remdesivir therapeutics** trial, last reported enrolment **60 participants on 5 August** (40 CTE CME, 20 CTE Elikya); EBO-PEP with 22 participants (19 product/placebo, 3 remdesivir); INSP reports **no vaccination data at all** under its research/innovation/vaccination pillar and none appears for any September date; bed-capacity records (1017, 1870) giving the daily provincial census 2–5 Sep; ETC-saturation records (2974 CME, 4305 Kigonze, 4761 Bambu, 4963 Nizi, 3881 Matanda works) |
| `forecasts/all/*/2026-09-01.csv`, `reasoning/2026-09-01_all-forecast.md` | Prior round: schema, row structure, and calibration scoring in §3.4 |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-09-08** (run context; no clock available). A **Tuesday** (2026-08-30 is a
  Sunday per last round's verified frame; +7 = 09-06 Sun, 09-07 Mon, **09-08 Tue** ✓).
* **Affected set = {DRC} only.** Uganda has no active or ongoing transmission and no
  contained-but-not-closed chain: country record `status: ended`, last confirmed case **2026-06-21**,
  outbreak declared over by the Ministry of Health on 28 July 2026, **0 active contacts under
  follow-up** and 831 of 831 identified contacts having completed 21-day follow-up, and WHO's newest
  available assessment (data **23 August**) records **38 consecutive days without a new confirmed
  case**. The Uganda CSVs have received **no new row since 28 July** (cumulative flat at 20 for
  **76 days** by the anchor date). Uganda's risk is therefore carried in exactly one place —
  `spread`, as the **highest-probability neighbour** (§5) — so its re-introduction hazard is counted
  once, not twice. France (`ended`, imported responder, l. 12680) and Germany (medevacked aid worker,
  l. 15233) stay excluded as medevac-only. If a Ugandan re-introduction is confirmed later, Uganda
  moves into the affected set and out of the neighbour set in the same pass.
* `anchor_date` = **2026-09-05**; DRC anchor **6 604 cumulative confirmed cases, 3 175 confirmed
  deaths** (crude CFR 3 175/6 604 = **48.077%**, INSP's stated 48.1% ✓), **61 of 151 health zones
  (40.4%)** across six provinces (Ituri 28/36, North Kivu **16/34**, Haut-Uélé 6/13, Tshopo 7/23,
  South Kivu 1/34, Bas Uélé 3/11). Provincial cumulatives at the anchor: **Ituri 5 326 / 2 398
  (45.03%)**, **North Kivu 1 000 / 659 (65.90%)**, **Haut-Uélé 249 / 105 (42.17%)**. Recoveries
  1 548 ⇒ known-outcome CFR 3 175/(3 175 + 1 548) = 3 175/4 723 = **67.2%**.
* **The anchor is a Saturday**, so the `+1` leg spans **8 days** (09-06 → 09-13) and the remaining
  three legs 7 days each: 8 + 7 + 7 + 7 = **29** ✓. This is the same construction as the 2026-08-25
  round.
* Reporting week ends **Sunday**, re-verified: the AfroWHO weekly series runs 05-24, 05-31, 06-07,
  06-14, 06-21, 06-28, 07-05, 07-12, 07-19, 07-26, 08-02, 08-16, **08-23** (all Sundays, 7 days
  apart), and 2026-08-30 / 09-06 continue the sequence.
* Horizons = the next four Sunday week-endings **on/after** 2026-09-08, `days_from_anchor` counted
  from 09-05: **+1 2026-09-13 (8 d), +2 2026-09-20 (15 d), +3 2026-09-27 (22 d), +4 2026-10-04
  (29 d)**. `+0` = `anchor_date`, so cumulative = anchor + running sum of the "new" legs. 2026-09-06
  is a Sunday **before** the forecast date and therefore is not a horizon; its (unreported) day sits
  **inside the +1 leg**, which is the single most important structural fact of this round (§3.5, §7).
* `current_week_ending` = **2026-09-06** (epidemiological week 36, 31 Aug – 6 Sep) — the most recent
  completed reporting week. It is covered by INSP **N°109 (31 Aug) through N°114 (5 Sep)**, i.e.
  **six of seven days**; **there is no report of any kind for data date 6 September** in
  `screened_reports.json`, so the cohort is right-truncated by exactly one day. That truncation is
  the single largest driver of the rise in `unreported_this_week` (§7).
* Neighbour set (10) = the mandated 9 + Uganda (Uganda re-enters because the affected set is DRC
  alone): **Uganda, South Sudan, Central African Republic, Rwanda, Burundi, Republic of the Congo,
  Kenya, Tanzania, Zambia, Angola**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data quality this round — nothing to repair

Last round required four hand repairs of column-shifted rows. This round the upstream series has been
corrected and extended cleanly, and three independent checks confirm it:

1. **Monotonicity.** Cases 6 100 → 6 186 → 6 250 → 6 342 → 6 436 → 6 522 → 6 604; deaths 2 950 →
   3 007 → 3 039 → 3 072 → 3 095 → 3 134 → 3 175; recoveries 1 383 → 1 409 → 1 439 → 1 475 → 1 495 →
   1 516 → 1 548. All strictly increasing ✓
2. **Daily notified confirmations reconcile exactly.** From INSP N°109–N°114 via
   `spread_summary.json`: **86, 64, 92, 94, 86, 82 = 504** = 6 604 − 6 100 ✓ — i.e. **zero
   retrospective case additions** in the six days (the second consecutive week with none).
3. **Daily confirmed deaths reconcile exactly.** Community deaths confirmed by post-mortem swab +
   intra-CTE deaths: (43+14), (25+7), (24+9), (17+6), (30+9), (32+9) = **57, 32, 33, 23, 39, 41 =
   225** = 3 175 − 2 950 ✓ — again **zero retrospective death additions**.
4. **Published CFR pins the pair.** 3 175/6 604 = **48.077%** = INSP's stated 48.1% for 3, 4 and
   5 September ✓ (and 3 007/6 186 = 48.61% = its stated 48.6% for 31 August ✓).

## 3. Numbers (`forecasts/all/numbers/2026-09-08.csv`)

### 3.1 Weekly (Sunday) series

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 07-26 | 30 | 3 262 | 1 437 | 839 (clean 567) | 470 (clean 296) | 0.522 |
| 08-02 | 31 | 3 802 | 1 707 | 540 | 270 | 0.500 |
| 08-09 | 32 | 4 381 | 2 011 | 579 | 304 | 0.525 |
| 08-16 | 33 | 5 021 | 2 378 | 640 | 367 | 0.573 |
| 08-23 | 34 | 5 584 | 2 680 | 563 | 302 | 0.536 |
| 08-30 | 35 | 6 100 | 2 950 | **516** | **270** | **0.523** |
| **09-06** | **36** | (6 604 at 09-05) | (3 175 at 09-05) | **504 in 6 d ⇒ ≈572** | **225 in 6 d ⇒ ≈261** | **≈0.456** |

**Week 36 nowcast.** Six observed days give 504 cases at **84.0/day** and 225 deaths at 37.5/day.
The missing day is a **Sunday**, and Sundays in this outbreak run below the Mon–Sat average: Sunday
new cases were 76 (08-16), 70 (08-23), 59 (08-30) against Mon–Sat totals of 564, 493, 457, i.e.
Sunday/Mon–Sat ratios 0.1348, 0.1420, 0.1291, mean **0.1353** ⇒ 09-06 ≈ 0.1353 × 504 = **68 cases**
and week 36 ≈ **572**. For deaths the same ratios are 53/314 = 0.1688, 38/264 = 0.1439,
39/231 = 0.1688, mean **0.1605** ⇒ 09-06 ≈ 36 deaths and week 36 ≈ **261**.
Cross-check: 504/(1 − 0.119) = 572.1, where 0.119 is the mean Sunday share of the week (76/640,
70/563, 59/516 = 0.119, 0.124, 0.114) ✓.

**Provincial decomposition of the two most recent weeks** (from the daily province splits in
N°102–N°114 and the provincial cumulative series):

| Province | wk 34 | wk 35 | wk 36 (6 d) | wk 36 (7-d nowcast) | wk35→36 |
|---|---|---|---|---|---|
| Ituri | 398 | 361 | **310** (49+39+60+60+53+49) | 352 | **−2.5%** |
| North Kivu | 121 | 108 | **164** (32+20+25+25+31+31) | 186 | **+72.2%** |
| Haut-Uélé | 41 | 41 | **27** (5+4+5+9+2+2) | 31 | **−24.4%** |
| Tshopo | 1 | 4 | **3** (1 on 09-01, 2 on 09-02) | 3 | −25% |
| Bas Uélé | 1 | 2 | **0** | 0 | −100% |
| **Total** | **563** | **516** | **504** | **572** | **+10.9%** |

Components sum to 310 + 164 + 27 + 3 + 0 = **504** ✓ exactly, and the provincial cumulative
differences confirm each: Ituri 5 326 − 5 016 = **310**, North Kivu 1 000 − 836 = **164**, Haut-Uélé
249 − 222 = **27** ✓. Deaths likewise: Ituri 2 398 − 2 274 = **124**, North Kivu 659 − 566 = **93**,
Haut-Uélé 105 − 97 = **8**, total **225** ✓.

### 3.2 Artifact separation — the rise is not a testing artifact

**The decisive evidence is again the provincial laboratory series** (`npi_summary.json` l. 2906),
which gives samples analysed and positives for every province every day. Matched **six-day** windows
for the two provinces that hold 6 326 of the 6 604 cumulative cases (**95.8%**):

* **Week 35, 25–30 Aug** (from last round's arithmetic, re-verified): Ituri 231+152+292+358+342+311 =
  **1 686 samples**, 34+52+43+66+61+44 = **300 positives** (**17.79%**). North Kivu
  178+185+185+185+157+199 = **1 089 samples**, 18+22+13+12+28+8 = **101 positives** (**9.28%**).
  Pooled **2 775 samples, 401 positives = 14.45%**.
* **Week 36, 31 Aug – 5 Sep**: Ituri 255+347+267+287+341+292 = **1 789 samples**,
  49+39+60+60+53+49 = **310 positives** (**17.33%**). North Kivu 224+110+110+176+189+96 =
  **905 samples**, 32+20+25+25+31+31 = **164 positives** (**18.12%**). Pooled **2 694 samples,
  474 positives = 17.59%**.

So **testing volume fell 2.9%** (2 775 → 2 694) while **positivity rose 21.7%** (14.45% → 17.59%) and
confirmations rose **18.2%**. Counts = volume × positivity; with volume *falling*, the whole of the
rise — and more — is carried by positivity, which is a transmission-intensity signal, not a
measurement one. **North Kivu is the extreme case: 16.9% fewer samples (1 089 → 905) at a 95% higher
yield (9.28% → 18.12%)**, culminating in **96 samples at 32.3% positivity on 5 September** — a
province testing less and finding twice as much, which is under-ascertainment, not over-counting.
Ituri is the mirror image and is genuinely flat: **6.1% more samples at a 2.6% lower yield**.
Every daily positive count matches the day's notified confirmations exactly (Ituri 49 positives = its
49 cases on 5 Sep; North Kivu 31 = 31), so the two series are the same object measured two ways.
Diagnostic capacity is not the binding constraint: WHO (data 23 Aug) records **22 active laboratories,
42 RadiOne point-of-care PCR and nine RT-PCR platforms, capacity exceeding 3 036 samples/day**
against the ~450–500/day actually used, with new capacity at Buta, **Butembo** and Durba.

**Second corroboration — the surveillance funnel expanded, not contracted.** National alerts 1 705
(1 Sep), 2 610 (2), 1 792 (3, five provinces), 2 144 (4), 1 628 (5), with verification 95.7 / 99.0 /
84.4 / 91.2 / 84.1% and **100% of validated suspected cases investigated on every single day**.
Contacts under follow-up: 18 784 (1 Sep) → 20 711 (2) → 24 497 (3) → 25 500 (4) → 23 880 (5) —
denominators materially *larger* than week 35's 21 959–28 372 mid-range, with national follow-up
89.0 / 86.5 / 88.5 / 86.0 / 85.7%, above the 85% threshold every day. Point-of-entry throughput
266 459 (1 Sep) → 252 527 → 255 169 → 267 016 → 258 604 (5 Sep) at 97.8–98.2% screening. A rising
count on an expanding surveillance base at rising positivity is a real increase.

**The prevalence proxies agree.** National isolation census 814 (08-30), 830, 869, 770, 738, 817,
**851** (09-05) — the top of week 35's 619–896 range. Ituri's census fell mid-week then rose to
**510 of 978 beds (52.1%)** on 5 September after **100 admissions against 85 exits**; North Kivu ran
**105.5%, 118.6%, 102.7%, 107.7%, 115.0%** of its 220 beds, with **54 admissions against 38 exits**
on 5 September and patients placed in non-dedicated facilities.

**Countervailing (why the median is a plateau and not a growth path).**
* **The aggregate has been flat for six weeks**: 540, 579, 640, 563, 516, **572** — mean 568, no
  trend. Geometric mean of the six week-on-week ratios (0.952, 1.072, 1.105, 0.880, 0.916, 1.109) =
  exp((−0.0492+0.0695+0.0998−0.1278−0.0877+0.1034)/6) = exp(0.00133) = **1.0013/week**, i.e. exactly
  flat. Every single-week move in this outbreak has so far mean-reverted.
* **Ituri, still 80.6% of cumulative cases, is easing** (−9.3% then −2.5%), holds **454–544 spare
  beds**, runs 89.8–91.1% contact follow-up, and found **223 of its 310 week-36 confirmations alive
  (71.9%)** — a detection profile consistent with a controlled, declining focus.
* **Haut-Uélé fell 24%** (41 → 31) and its census fell to 65 of 128 beds.
* **Bas Uélé recorded no confirmed case at all** in week 36 (province last confirmed 30 August; its
  1, 4, 8, 5 and 3 daily samples all returned negative).
* **North Kivu's own surge has documented brakes**: new laboratory capacity at Butembo, joint
  WHO/WFP/UNICEF/case-management visits to the Katwa, Beni and Matanda centres (1–2 Sep),
  construction under way at Matanda, ground prospected for a new Musienene treatment centre, IPC
  inputs delivered to Beni, and 8 491–10 163 contacts under follow-up at 83.3–90.1%.
* **Kayna, the 61st zone, was found as a *living* case with no confirmed death** — the first newly
  affected zone in three weeks not discovered through an unexplained community death.

**Countervailing the other way (why the median is not a decline).**
* **North Kivu's control indicators are failing**: rings opened 10 of 30 (33.3%, 1 Sep), 19 of 38
  (50.0%, 2 Sep), 10 of 30 (33.3%, 5 Sep); households decontaminated 6 of 21 (28.6%), 14 of 35
  (40.0%), 6 of 21 (28.6%); six facility IPC assessments returning a **mean score of 29%**; isolation
  over-saturated every day; **CFR 65.9%** and **only 82 of 164 (50.0%)** week-36 confirmations found
  alive — i.e. detection is still happening at or after death in half of cases.
* **Ituri's ring opening has collapsed**: 42.2% (1 Sep), 32.7% (2 Sep), 20 rings around 27 cases
  (3 Sep), **12 of 41 expected (29.0%, "very incomplete" in INSP's own words, 4 Sep)**, **18 of 60
  (30.0%, 5 Sep)** — 70% of case clusters have no ring opened at all, in the epicentre.
* **Community trust is deteriorating measurably**: **2 581 refusals of screening and 2 998 refusals
  of handwashing in Ituri on 5 September**, INSP stating explicitly they are driven by rumours that
  the water is poisoned and the thermoflash devices harmful; **42 bodies left unswabbed on
  1 September and 30 on 5 September** for community resistance (Nyankunde, Rwampara, Nia-Nia,
  Tchomia, Mangala, Mandima, Fataki); 17–21 refusals of isolation at the treatment centre every day;
  two suspected cases escaped at Mangala; **a confirmed case escaped in Haut-Uélé, was found at Nduka
  in the Isiro health zone and categorically refused to return**.
* **Border and point-of-entry detection has all but failed**: on 5 September only **31.8% of
  strategic points of entry and control were functional** — **9.1% in Ituri (1 of 11)** and 55.0% in
  Haut-Uélé, where five (Doko, Dusu, Apodo, Aungba, Gossamu) transmitted nothing for want of
  remuneration; up to **eight Ituri points of control on strike** on 2–3 September; 252 527–267 016
  travellers a day yielding only **6–10 alerts nationally**.
* **Whole provinces still fail to report**: South Kivu transmitted nothing at all for 1 and
  3 September (all alert indicators 'not available'); Wamba health zone did not report on
  2 September; Bas Uélé did not report the point-of-entry indicator at all on 4 September.
* **Health-care-associated transmission**: WHO (data 23 Aug) records **155 confirmed infections and
  45 deaths among health workers**.
* **WHO's newest assessment is explicitly non-declining** (data 23 Aug): the 3.1% 21-day fall
  "should be interpreted cautiously … does not yet provide clear evidence of declining transmission",
  and the outbreak is in "a more complex and geographically dispersed phase, in which modest
  reductions in some established hotspots are being offset by intensification and emergence of
  transmission elsewhere."

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **572** (week 36 nowcast):
* 1-week: 572/516 = **1.10853/week** → r = ln(1.10853)/7 = 0.103023/7 = **+0.014718/day**; doubling
  time 0.6931/0.014718 = **47.1 d**.
* 2-week (against week 34's 563): (572/563)^(1/2) = (1.015986)^0.5 = **1.00797/week** →
  r = ln(1.00797)/7 = 0.0079385/7 = **+0.0011341/day**.
* 3-week (against week 33's 640): (572/640)^(1/3) = (0.89375)^(1/3) = **0.963254/week** →
  r = ln(0.963254)/7 = (−0.037438)/7 = **−0.0053483/day**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ shape
  k = (15/9)² = 2.7778, scale θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = +0.014718 → (1 + 0.079477)^2.7778 = exp(2.7778 × 0.0764646) = exp(0.212401) = **1.24**
  * r = +0.0011341 → (1 + 0.0061241)^2.7778 = exp(0.0169595) = **1.02**
  * r = −0.0053483 → (1 − 0.0288808)^2.7778 = exp(−0.0814066) = **0.92**
  **Rt proxy 0.92–1.24 — straddling 1** against 0.79–0.92 last round (all below 1) and 0.78–1.04 two
  rounds ago. On the reported series the decline is over; the regime is a plateau with the one-week
  window pointing up.

### 3.4 Scoring the prior round

`forecasts/all/numbers/2026-09-01.csv` gave, for the 30 Aug → 06 Sep leg (+1): cases new median
**495** (50% 431–569, 90% 332–693) and cumulative median **6 595** (50% 6 541–6 654; 90%
6 446–6 773); deaths new **261** (50% 219–308; 90% 162–381) and cumulative **3 211** (50%
3 174–3 250; 90% 3 117–3 321).

Realised (week-36 nowcast): cases new **≈572**, cumulative **≈6 672**; deaths new **≈261**,
cumulative **≈3 211**.

* **Cases landed above the median and just above the hi50** (572 vs hi50 569; cumulative 6 672 vs
  hi50 6 654), inside the 90% band — an error of **+15.6%** on the weekly leg and **+1.2%** on the
  cumulative. On the six *observed* days alone the cumulative 6 604 sits inside the 50% band.
* **Deaths landed exactly on the median** (261 vs 261; 3 211 vs 3 211) — a **0.0%** error.

That breaks a three-round streak of realised weekly legs landing *below* the median, and it does so
asymmetrically: the death model was right and the case model was 16% low. Two consequences are
carried into this round: (i) the growth term is raised from "−4 to −8%/week" to "flat-to-cresting";
(ii) the **weekly death:case ratio is cut** from 0.520–0.528 to 0.470–0.478, because the miss was
entirely on the case side, i.e. more cases are now being found per death.

### 3.5 Central path — component model

The `+1` leg is **8 days** = the unreported Sunday 2026-09-06 (nowcast **68** cases) + week 37
(09-07 → 09-13). Legs `+2`..`+4` are weeks 38, 39, 40.

| Component | wk35 | wk36 (nc) | wk37 | wk38 | wk39 | wk40 |
|---|---|---|---|---|---|---|
| Ituri | 361 | **352** | 345 (×0.98) | 337 (×0.977) | 327 (×0.970) | 318 (×0.972) |
| North Kivu | 108 | **186** | 205 (×1.10) | 210 (×1.02) | 208 (×0.99) | 200 (×0.96) |
| Haut-Uélé | 41 | **31** | 31 (×1.00) | 29 (×0.94) | 28 (×0.97) | 29 |
| Tshopo + Bas Uélé | 6 | **3** | 4 | 4 | 5 | 5 |
| **Total** | **516** | **572** | **585** | **580** | **568** | **552** |

Multiplier justification.
**Ituri easing 2–3%/week.** Confirmations −2.5% on the week, positivity 17.8% → 17.3% on 6% more
samples, **71.9% of confirmations found alive**, 89.8–91.1% contact follow-up, 468 spare beds at the
anchor, and Bunia's zone CFR down to 31.2%. But **ring opening at 29–30%**, 2 581 screening refusals,
30 bodies unswabbed on 5 September, **366 unallocated treatment-centre deaths**, the CME saturated for
confirmed cases and Nizi/Lita/Mambasa/Mandima/Logo saturated for suspected cases, extension works at
Nizi and Bambu delayed, two ambulances out of order and a census rising again to 510 — so the decline
is capped at a very gentle slope, not extrapolated at the two-week rate.
**North Kivu growing then cresting.** +72% on the week with positivity **9.3% → 18.1% on 17% fewer
samples**; 16 of 34 zones after Kayna; the whole Beni–Butembo–Katwa–Lubero–Masereka–Musienene–
Kalunguta–Vuhovi–Oicha–Mabalako–Kyondo–Biena corridor notifying to 4–5 September; isolation
102.7–118.6% with patients in non-dedicated facilities; rings 33–50%; household decontamination
28.6–40%; IPC facility score 29%; **CFR 65.9%** and 50% of confirmations dead at detection — the
classic signature of a focus still ahead of its response. Held at ×1.10 for one more week (well below
the observed ×1.72, because a 72% weekly step has never repeated in this outbreak and the response is
visibly scaling: Butembo laboratory capacity, Matanda works, the prospective Musienene centre,
partner visits, 10 163 contacts under follow-up), then flat, then easing.
**Haut-Uélé flat after the fall.** 41 → 31 with 6 of 13 zones, Isiro and Pawa still active; but
contact follow-up **70.1–92.1%** (falling to 70.1% on 5 Sep), point-of-entry functionality 55.0% with
five crossings transmitting nothing, and **a confirmed case escaped and refusing to return at Nduka**.
The level is real *and* under-measured, so no further decline is assumed until +2.
**Tshopo + Bas Uélé.** 3 in week 36 (Tshopo only; Bas Uélé zero). Held at a small floor of 4–5/week:
Tshopo has community resistance blocking the ring around its 20th case, no standard treatment centre
at Bafwasende, 7 of 20 points of control and no safe blood; and **Bas Uélé's Buta health zone is
under preliminary investigation for "the increasing number of deaths recorded … both in health-care
establishments and in the community" (3 September)** — an unexplained-mortality signal whose samples
have so far all been negative, so it enters the median only as a small floor and the upper 90% leg.

**Retrospective backfill allowance +4/week (cases).** Weeks 35 and 36 both recorded **exactly zero**
retrospective case additions (against +2 in week 34, +3 in the ten days to 22 August, and the July
episodes of +272 and +77). The observed trickle is therefore ≈0/week; the allowance is nevertheless
set at +4 to carry expected catch-up from South Kivu's two no-data days, Wamba's unreported day,
Bas Uélé's unreported point-of-entry day, and — most importantly — the **two unconsolidated weeks**
(35 and 36) now that WHO consolidation has resumed at data of 23 August. The residual possibility of
a July-scale batch event is carried in the upper 90% leg, not in the median.

⇒ Adopted weekly medians (7-day equivalents): **585, 580, 568, 552**.
Weekly-equivalent ratios against the current 572: 585/572 = **1.023**, 580/572 = **1.014**,
568/572 = **0.993**, 552/572 = **0.965** — a +2%, +1%, −1% and −4% net path.
Implied Rt (inverting the proxy: weekly ratio 1.023 ⇒ r = ln(1.023)/7 = 0.003248 ⇒
Rt = (1 + 0.017539)^2.7778 = **1.049**; ratio 0.965 ⇒ r = −0.005094 ⇒ Rt = **0.925**): the median is
Rt ≈ 1.05 → 1.03 → 0.99 → 0.93, i.e. **a crest inside the window**.
Daily-rate check: 83.6, 82.9, 81.1, 78.9 cases/day against the current 84.0/day.

**+1 leg (8 days):** 68 (09-06) + 585 (week 37) + 5 (backfill, 1.14 weeks) = 658 → **655**.
**+2:** 580 + 4 = 584 → **585**. **+3:** 568 + 4 = 572 → **570**. **+4:** 552 + 4 = 556 → **555**.
Cross-check +1: 8 days × 82 cases/day = 656 ✓.

Cumulative cases: 6 604 + 655 = **7 259**; + 585 = **7 844**; + 570 = **8 414**; + 555 = **8 969**.

### 3.6 Deaths (data-estimated CFR, lagging cases)

Weekly deaths ÷ weekly new cases: 0.500 (wk31), 0.525 (32), 0.573 (33), 0.536 (34), **0.523** (35),
**0.456** (36 nowcast; 225/504 = 0.446 on the six observed days) — a fourth consecutive fall and the
sharpest.
Cumulative CFR: 45.9% (08-09) → 47.4% (08-16) → 48.0% (08-23) → **48.36%** (08-30) → **48.08%**
(09-05); weekly increments +1.5, +1.4, +0.6, +0.4, **−0.28** points — the first *fall* of the
outbreak, because the weekly ratio (0.456) has dropped below the cumulative CFR (0.481) and now drags
it down instead of up.
Provincial spread at the anchor: **Ituri 45.03%**, **North Kivu 65.90%**, **Haut-Uélé 42.17%** — a
24-point gap that INSP reads (key messages 2, 3, 4 September) as North Kivu displaying "the highest
lethality of the six affected provinces".
Week-36 provincial ratios: **Ituri 124/310 = 0.400**, **North Kivu 93/164 = 0.567**, **Haut-Uélé
8/27 = 0.296**.

**Path adopted: 0.470, 0.475, 0.478, 0.478** — a partial rebound from 0.456, well below week 35's
0.523.
*Downward pressure (why not back to 0.52):* Ituri now finds **71.9%** of its confirmations alive
(223 of 310) against North Kivu's 50.0%, and Ituri is 60% of the epidemic; Ituri's 978-bed system
runs at 44–52% with 100 admissions/day and 21 recoveries on 5 September alone; national recoveries
rose 1 383 → 1 548 (+165) in six days, faster than in any prior week; Haut-Uélé's ratio is 0.296.
*Upward pressure (why not stay at 0.456):* the **onset-to-death lag** means week 36's case surge
converts to deaths in weeks 37–38; **North Kivu's share of national cases rises from 32.5% to ≈36%**
and it carries a 0.567 ratio (mix arithmetic: 0.578 × 0.41 + 0.367 × 0.56 + 0.05 × 0.28 = 0.457 at
+1, before the lag term); post-mortem swab coverage in Ituri is erratic and worsening (65 swabs with
**42 failures** on 1 Sep; 56 of 104 death alerts on 5 Sep with **30 bodies refused**); safe-burial
output ran short of alerts every day (77/126, 72/91, 62/83, 59/80, 71/104); the **unallocated Ituri
treatment-centre death block grew 329 → 345 → 354 → 361 → 366** in six days.

New deaths: 655 × 0.470 = **308**; 585 × 0.475 = **278**; 570 × 0.478 = **272**;
555 × 0.478 = **265**.
Cumulative **3 483, 3 761, 4 033, 4 298**; cumulative CFR 3 483/7 259 = **47.98%** →
3 761/7 844 = **47.95%** → 4 033/8 414 = **47.93%** → 4 298/8 969 = **47.92%** — increments **−0.10,
−0.03, −0.02, −0.01** points, i.e. essentially flat at ~48%, a decelerating continuation of the
observed +0.6/+0.4/**−0.28**. §6's ascertainment pair reproduces the same number independently.

### 3.7 Intervals

Bands are placed on the cumulative **increment**, so every cumulative quantile is ≥ the anchor and
monotone in horizon. Relative to last round they are **wider at every horizon**, for three reasons
that are all specific to this round: (i) **W(0) is itself a nowcast** — one of seven days of week 36
is unreported and its value is modelled, not observed; (ii) **the regime has just flipped and the Rt
proxy straddles 1** (0.92–1.24), so the sign of the four-week move is genuinely uncertain; (iii)
**North Kivu is simultaneously surging and under-tested** (96 samples at 32.3% positivity), which
opens upside (real growth plus catch-up testing) and downside (a one-week notification burst) at the
same time.

Increment multipliers — cases 90%: [0.70, 1.34], [0.61, 1.50], [0.53, 1.63], [0.46, 1.76];
50%: [0.88, 1.13], [0.83, 1.19], [0.79, 1.24], [0.75, 1.30].
Worked example at +4, where the median case increment is **2 365**:
lo90 = 6 604 + 0.46 × 2 365 = 6 604 + 1 088 = **7 692**; lo50 = 6 604 + 0.75 × 2 365 = **8 378**;
hi50 = 6 604 + 1.30 × 2 365 = **9 679**; hi90 = 6 604 + 1.76 × 2 365 = **10 766**.

Weekly-new legs compound week-on-week ratio uncertainty (observed clean ratios 1.224, 1.069, 1.357,
1.233, 0.952, 1.072, 1.105, 0.880, 0.916, **1.109**, plus the reported-basis extremes 1.82 and 0.64
produced by the July backfill): +4 weekly new cases **233–944**, i.e. sustained weekly ratios from
(233/572)^(1/4) = **0.799** to (944/572)^(1/4) = **1.133** — so both a burn-out to 41% of the current
level and a North-Kivu-driven rebound to 1.65× it sit inside the 90% band.
Death bands are **widened relative to cases** (90% at +4: [0.39, 1.88] against [0.46, 1.76]; 50%:
[0.71, 1.34] against [0.75, 1.30]) for the documented death-side backlog — **366** unallocated Ituri
treatment-centre deaths growing at ~6/day, post-mortem swab coverage of Ituri death alerts running
52–65 swabs against 80–126 alerts with 42 then 30 refusals, and safe-burial output short of alerts
every day of the week.
Implied cumulative CFR at matching quantile pairs: **+1** 47.8 / 47.9 / 48.0 / 48.1 / 48.3%;
**+4** lo90 3 613/7 692 = **47.0%**, lo50 47.4%, median 47.9%, hi50 48.4%, hi90 5 286/10 766 =
**49.1%** — in band at every horizon, bracketing the observed 48.08% and comfortably inside the
outbreak's provincial envelope (42.2–65.9%) and its known-outcome CFR (67.2%).
Implied weekly death:case at matching +4 quantiles: 0.42 / 0.45 / 0.48 / 0.50 / 0.51 — inside the
observed range of 0.456–0.573 apart from the extreme lower leg, which corresponds to the scenario in
which Ituri's living-case detection (71.9%) spreads to North Kivu.

## 4. Turning points (`forecasts/all/turning_points/2026-09-08.csv`)

**The current regime is a high plateau with a rotating geography** — Ituri easing 2–3%/week, North
Kivu growing, Haut-Uélé fallen, aggregate flat for six weeks (540, 579, 640, 563, 516, 572; geometric
mean weekly ratio **1.0013**). The four regimes are classified against the *net* change at the
endpoint of +k relative to now, W(0) = **572**, and by path shape:

* `continued_trend`: the present regime — **a high plateau near 550–590/week in which Ituri's decline
  and North Kivu's growth roughly offset** — is still running at the endpoint: W(+k) within about
  ±10% of the current level (**[515, 629]**) *and* reached by a monotone-ish continuation of the
  present mixed dynamic (which is what the median path 585/580/568/552 describes).
* `reacceleration`: **W(+k) > 1.12 × 572 = 641** and rising at the endpoint — the North-Kivu-driven
  scenario in which the surge carries the national curve to a new high.
* `peak_decline`: **W(+k) < 0.85 × 572 = 486** with ≥2 consecutive faster-declining weeks at the
  endpoint — week 36 turns out to have been a blip and the weeks 33–35 decline resumes and steepens.
* `plateau`: net near-zero change reached by a **changed** dynamic — a path that moves materially
  away (beyond ±12%) and comes back, netting flat (the spec's "up-then-down → plateau"), or one in
  which both components genuinely stabilise (North Kivu's surge halts *and* Ituri stops declining).
  This is distinguished from `continued_trend` by path shape, not by endpoint, which is what keeps
  the four regimes mutually exclusive when the current regime is itself flat.

**Current regime read.** Rt proxy **0.92–1.24**, one-week window at 1.24; weekly new cases
640 → 563 → 516 → **572**; pooled positivity 14.4% → **17.6%** on 2.9% *fewer* samples; North Kivu
+72% with positivity 9.3% → 18.1%; Ituri −2.5%; Haut-Uélé −24%; a 61st health zone; isolation census
at the top of its range and North Kivu at 115% of capacity. Against that: six flat weeks, Ituri's
71.9% living-case detection and 468 spare beds, Bas Uélé silent, and a visibly scaling North Kivu
response. So `continued_trend` is **modal at every horizon** but decays with distance;
`reacceleration` is now the **largest change regime at +1 and +2** (the mechanism is documented and
running); `peak_decline` overtakes it at +4; and `plateau` carries the hump-and-return mass.

**Artifact vs real turn.** The rise is **not** treated as a reporting artifact: all six available days
are present and reconcile exactly with the daily notified confirmations (504 = 6 604 − 6 100), there
were **zero** retrospective additions, sample volume *fell* while positives rose, and diagnostic
capacity (3 036/day) is six times the volume used. The one unreported day (6 September) is a Sunday
that sits **inside the +1 leg** and is carried explicitly in that leg's median (68) and in its width.
The 366 unallocated deaths, the two South Kivu no-data days and Wamba's missing day are
database/reporting events and do **not** raise `reacceleration`.

**Quantitative tie to §3.7** — probabilities read off the weekly-new quantile legs (the +1 leg
normalised to 7 days by ×7/8: lo90 389, lo50 504, median 573, hi50 654, hi90 780), then discounted
for the "sustained" / "rising at the endpoint" qualifiers:
* P(W(+1) > 641): legs (0.50, 573), (0.75, 654) ⇒ 0.50 − (68/81) × 0.25 = **0.290** → discounted to
  **0.20** (a rebound already in train needs less discount than reversing a trend, but one week
  cannot establish "rising at the endpoint") ✓
* P(W(+2) > 641): legs (0.50, 585), (0.75, 714) ⇒ 0.50 − (56/129) × 0.25 = **0.392** → **0.22** ✓
* P(W(+3) > 641): legs (0.50, 570), (0.75, 730) ⇒ 0.50 − (71/160) × 0.25 = **0.389** → **0.22** ✓
* P(W(+4) > 641): legs (0.50, 555), (0.75, 738) ⇒ 0.50 − (86/183) × 0.25 = **0.383** → **0.21**
  (eased at +4 because the North Kivu response is scaling) ✓
* P(W(+1) < 486): legs (0.05, 389), (0.25, 504) ⇒ 0.25 − (18/115) × 0.20 = **0.219** → discounted
  hard to **0.11**: one week cannot establish a *new, steeper* sustained regime ✓
* P(W(+2) < 486): legs (0.25, 468), (0.50, 585) ⇒ 0.25 + (18/117) × 0.25 = **0.289** → **0.17** ✓
* P(W(+3) < 486): legs (0.25, 422), (0.50, 570) ⇒ 0.25 + (64/148) × 0.25 = **0.358** → **0.23** ✓
* P(W(+4) < 486): legs (0.25, 383), (0.50, 555) ⇒ 0.25 + (103/172) × 0.25 = **0.400** → **0.27** ✓
* `plateau` takes the hump-and-return mass, **0.14 / 0.15 / 0.16 / 0.17**, rising with horizon because
  more time allows a material excursion and return, and modest in level because a genuine arrival at
  stability requires both North Kivu's surge to halt and Ituri to stop declining.

**DRC cases:** continued_trend **0.55 / 0.46 / 0.39 / 0.35**; plateau **0.14 / 0.15 / 0.16 / 0.17**;
peak_decline **0.11 / 0.17 / 0.23 / 0.27**; reacceleration **0.20 / 0.22 / 0.22 / 0.21**
(each set sums to 1.00; any_substantial_change **0.45 / 0.54 / 0.61 / 0.65**).
Against last round (0.48 / 0.58 / 0.63 / 0.66) `any_substantial_change` is marginally *lower*,
because `continued_trend` is now a wide, robust attractor — a plateau — rather than a specific slope;
but the **composition** has shifted sharply: `reacceleration` rose 0.13 → **0.20** at +1 and
`peak_decline` fell 0.30 → **0.27** at +4.

**DRC deaths** lag cases (onset-to-death interval, plus the demonstrated retrospective death
harmonisation and the 366 unallocated treatment-centre deaths), so every death
`any_substantial_change` is set strictly below the case value at the same horizon:
**0.41 / 0.49 / 0.56 / 0.60** versus 0.45 / 0.54 / 0.61 / 0.65. Allocation: continued_trend
**0.59 / 0.51 / 0.44 / 0.40**; plateau **0.13 / 0.14 / 0.15 / 0.16**; peak_decline
**0.10 / 0.15 / 0.21 / 0.25**; reacceleration **0.18 / 0.20 / 0.20 / 0.19**. All values interior; the
series are point-in-time and are not required to be monotone (continued_trend falls, plateau and
peak_decline rise, reacceleration crests at +2/+3).

**Uganda has no rows.** With the outbreak `ended`, the last case on 21 June, zero contacts under
follow-up and 76 case-free days at the anchor, there is no regime to change; its re-introduction
hazard lives entirely in §5.

## 5. Spillover (`forecasts/all/spread/2026-09-08.csv`)

`source_countries = DRC`. Ten neighbours + `ANY_NEIGHBOUR`. Terminal (+4, 29 days) importation
probabilities and their drivers, all in-repo:

* **Uganda 0.325** (prior round 0.300). *Realized precedent:* 20 confirmed cases, **15 imported**,
  most recently a DRC–Uganda truck driver symptomatic 15 June, entering 19 June, isolated 20 June.
  WHO (data 23 Aug) states Uganda had **38 consecutive days without a new confirmed case**, that all
  identified contacts completed follow-up with no further cases, but that "the continued high level
  of transmission in neighbouring eastern Democratic Republic of the Congo means the risk of
  cross-border reintroduction remains". *Up this round, decisively:* the **North Kivu corridor that
  faces Uganda is the one that is surging** — **Mutwanga (the Kasindi–Bwera crossing) active to
  31 August**, **Beni and Mabalako active to 5 September**, plus Butembo, Katwa, Kyondo, Oicha,
  Masereka, Musienene, Kalunguta, Vuhovi, Lubero, Biena and the new Kayna — with the province up
  **+72%** at **18.1% positivity** on 17% fewer samples, isolation at **115.0%** and 16 of 34 zones;
  **Tchomia (Lake Albert / Kasenyi) active to 3 September**; the epidemic is larger (6 604 vs 6 100);
  and border detection has all but failed — **only 1 of 11 (9.1%)** of Ituri's strategic points of
  entry functioned without interruption on every day of the week, with up to eight Ituri points of
  control on strike, against traveller volumes of **252 527–267 016 a day** at 97.8–98.2% screening
  yielding only **6–10 alerts nationally per day**, and **2 581 screening refusals in Ituri on
  5 September** driven by poisoning rumours. *Down this round:* Aru silent since 28 August, Ariwara
  since 17 August, Mahagi `silent` since 27 July; Uganda's controls remain hardened (**3 525 persons
  tested for 20 cases = 0.57% positivity**, 831/831 contacts completed, 0 under follow-up, mobile
  laboratories at Kasese/Bwera and Arua, the joint Kasenyi cross-border laboratory) and **Uganda is
  now among the nine high-priority countries with a completed *repeat* readiness assessment**
  (newly added, WHO 23 Aug).
  *Base rate:* 0 events in the **10.86 weeks** since 21 June (76 days) ⇒ Jeffreys posterior weekly
  hazard 0.5/(10.86 + 0.5) = **0.0440** ⇒ over 29 d = 4.143 weeks, 1 − 0.9560^4.143 = 1 − 0.8299 =
  **0.170**; lifted for the North Kivu surge on the Kasindi axis, the larger epidemic and the 9.1%
  point-of-entry functionality, trimmed for Ugandan preparedness and the silent West Nile zones ⇒
  **0.325**.
  P(local | imported) = **0.40** (5 local infections followed 15 imports, against full contact
  completion) ⇒ local **0.130**.
* **South Sudan 0.170** (prior 0.175). Haut-Uélé borders it and **fell 24% this week** (41 → 31),
  which is the reason for the trim. But its measurement and control remain the worst in the country:
  contact follow-up **70.1–92.1%**, falling to **70.1% on 5 September** with 1 884 contacts to
  follow; point-of-entry functionality **55.0%** with **five points (Doko, Dusu, Apodo, Aungba,
  Gossamu) transmitting no data for want of remuneration**; only 8 of 128 Haut-Uélé beds free of a
  53-patient confirmed load; **a confirmed case escaped from the treatment centre, was found at Nduka
  in the Isiro health zone and categorically refused to return** (3–5 September); Isiro active to
  5 September and Pawa to 4 September; Wamba's contact data unreported on 2 September.
  *Offsets:* Priority 1B; completed repeat readiness assessment; ongoing regional deployment.
  Local **0.063**.
* **Central African Republic 0.086** (prior 0.085). Bas Uélé borders CAR and recorded **no confirmed
  case at all in week 36** (province last confirmed 30 August; its 1, 4, 8, 5 and 3 daily samples all
  negative) — which would argue for a trim. Held roughly flat instead because **the Buta health zone
  is under preliminary investigation for "the increasing number of deaths recorded … both in
  health-care establishments and in the community" (3 September)**, the province still has **neither
  a standards-compliant Ebola treatment centre or transit centre nor an ambulance** (2 September),
  its contact follow-up ran **61.7–70.4%** with INSP attributing the shortfall to "insufficient teams
  dedicated to these activities", it failed to report the point-of-entry indicator at all on
  4 September, and "insufficient teams dedicated to surveillance activities" persisted on
  5 September. *Offsets:* completed repeat readiness assessment; ongoing regional deployment; host of
  the 14–15 August Bangui multi-country cross-border framework meeting. Local **0.032**.
* **Rwanda 0.082** (prior 0.072) — the largest proportional rise. Borders North Kivu, whose
  confirmations rose **+72%** with positivity **9.3% → 18.1%**, which now has **16 of 34 zones**, is
  over-saturated at 102.7–118.6% with patients in non-dedicated facilities, opens only 33–50% of its
  rings and decontaminates only 28.6–40% of identified households, and whose **Lubero and the newly
  affected Kayna sit on the RN2 axis toward Goma**. Against that, the Rwanda-adjacent **Goma health
  zone remains `ended`** (last case 25 May), South Kivu remains `ended`, and Rwanda has completed a
  repeat readiness assessment. Local **0.030**.
* **Burundi 0.046** (prior 0.042). Adjacent South Kivu is `ended` (last case 29 May) but its
  **suspected-case load in isolation rose from 8 (1 Sep) to 16 (4 Sep) to 17 of 25 beds (68.0%,
  5 Sep)** while the province **transmitted no alert data at all on 1 and 3 September** and its
  point-of-entry reporting completeness stayed at **55.5%**; North Kivu's surge marginally raises the
  Bukavu-bound axis. Regional deployment ongoing in Burundi; Priority 1B; **Burundi is not among the
  nine countries with a completed repeat readiness assessment**. Local **0.017**.
* **Republic of the Congo 0.042** (prior 0.040). The Tshopo/Kisangani riverine-urban hub notified
  3 cases in week 36 (Makiso-Kisangani and Kabondo active to 2 September, Mangobo to 1 September) in
  7 of 23 health zones, with **community resistance blocking the opening of the ring around the
  province's 20th confirmed case on 3 and 4 September**, no standards-compliant treatment centre at
  Bafwasende, **only 7 of 20 planned points of control activated (35%)**, unavailability of safe
  blood on 2–4 September, and contact follow-up 59.8–73.9%. *Offsets:* repeat readiness assessment;
  Bangui attendance; IPC inputs received from INSP on 3 September. Local **0.016**.
* **Kenya 0.031** (prior 0.029). No DRC land border; exposure via the Mombasa–Kampala corridor and
  air travel, and Uganda is case-free. Moves with the national epidemic (now flat-to-up) and with
  Uganda's own importation risk (up). Kenya completed a repeat readiness assessment and had
  designated isolation units assessed with SOPs finalised. Local **0.011**.
* **Tanzania 0.022, Zambia 0.014, Angola 0.011** (prior 0.021 / 0.013 / 0.011). No affected zone
  adjacent (South Kivu `ended`); all three are among the **nine** high-priority countries with
  completed repeat readiness assessments (Angola, CAR, South Sudan, Tanzania, Kenya, Republic of the
  Congo, Rwanda, **Uganda**, Zambia — WHO, data 23 Aug, with regional coverage at 66%, 31 of 47
  Member States). Local **0.008 / 0.005 / 0.004**.

Hazards are accumulated with weights **0.26 / 0.50 / 0.75 / 1.00** — days elapsed from the anchor
(8/15/22/29 → 0.276/0.517/0.759/1.000) shaded very slightly *backward* at +1 and +2, the mirror image
of last round's forward shading, because the border-adjacent component is now **rising rather than
peaking**: North Kivu's prevalence will be higher later in the window than it is now, so a marginally
larger share of the four-week hazard falls late.

`ANY_NEIGHBOUR = 1 − Π(1 − pᵢ)`: imported **0.199 / 0.354 / 0.491 / 0.603**
(Σpᵢ = 0.216 / 0.416 / 0.625 / 0.829; max pᵢ = 0.085 / 0.163 / 0.244 / 0.325 — the bound
max ≤ ANY ≤ Σ holds at every horizon); local **0.079 / 0.150 / 0.217 / 0.280**
(Σpᵢ = 0.081 / 0.160 / 0.238 / 0.316; max pᵢ = 0.034 / 0.065 / 0.098 / 0.130).
Worked example at +4 imported: Π(1−pᵢ) = 0.675 × 0.830 × 0.914 × 0.918 × 0.954 × 0.958 × 0.969 ×
0.978 × 0.986 × 0.989 = 0.39703 ⇒ ANY = **0.60297 → 0.603**. Every series is non-decreasing,
local ≤ imported for each neighbour and for the aggregate, and all probabilities are interior
(minimum 0.001, maximum 0.603). Readiness-based dampening is **evidence-based** (Priority 1A/1B/2
tiers; 31 of 47 Member States with updated assessments, 66%; nine named repeat assessments; named
regional deployments in Burundi, CAR, DRC and South Sudan; the 14–15 August Bangui multi-country
framework; the joint WHO–Africa CDC Continental Incident Management Support Team in Kampala operating
the June–November 2026 Joint Continental Preparedness and Response Plan). The assumed *sensitivity of
neighbour detection*, which sets the local:imported ratio at **0.40 for Uganda and ≈0.37 elsewhere**,
is flagged as a **structural prior**; only Uganda's ratio is data-anchored (5 local infections
followed 15 imports).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-09-08.csv`)

Signals triangulated for DRC at **2026-09-05**:

1. **Observed-vs-plausible CFR.** Reported 3 175/6 604 = **48.08%**. The provincial spread runs
   **42.17% (Haut-Uélé)** and **45.03% (Ituri — the best-ascertained province**: most decentralised
   laboratories, 978 beds at 44–52% occupancy, contact follow-up 89.8–91.1%, **71.9%** of
   confirmations found alive) to **65.90% (North Kivu**, where only **50.0%** are found alive).
   Taking a true CFR ≈ **40%** and death ascertainment **0.69**: true deaths = 3 175/0.69 = **4 601**;
   true cases = 4 601/0.40 = **11 503**; case reporting rate = 6 604/11 503 = **0.574**.
   At 0.66 / 38%: 4 811 / 12 660 ⇒ **0.522**. At 0.72 / 42%: 4 410 / 10 500 ⇒ **0.629**.
   Central ≈ **0.52–0.63**, midpoint **0.57**.
2. **Ring opening — the newly binding gap.** The mechanism by which contacts around a confirmed case
   are enumerated has collapsed in both major provinces. **Ituri: 42.2% (1 Sep), 32.7% (2 Sep),
   20 rings around 27 cases (3 Sep), 12 of 41 expected — described by INSP itself as "very
   incomplete" — (4 Sep), 18 of 60 (30.0%, 5 Sep)**. **North Kivu: 10 of 30 (33.3%), 19 of 38
   (50.0%), 10 of 30 (33.3%)**, with household decontamination at **28.6–40.0%** and six facility IPC
   assessments returning a **mean score of 29%**. Roughly **70% of case clusters have no ring
   opened**, so the published contact-follow-up rate is computed on a denominator that is itself a
   fraction of the true one.
3. **Case-side ascertainment nonetheless improved on several axes.** Contact denominators expanded to
   **18 784 → 25 500** with follow-up 85.7–89.0% (Ituri 89.8–91.1%); **100% of validated suspected
   cases investigated on every day**; alerts 1 628–2 610/day at 84.1–99.0% verification; diagnostic
   capacity **>3 036 samples/day across 22 laboratories** against ~450–500/day used, with new capacity
   at Buta, Butembo and Durba; **the 61st health zone (Kayna) was found as a living case**, the first
   new zone in three weeks not found at death.
4. **But North Kivu — a third of the epidemic — is visibly under-tested.** Its samples fell
   **1 089 → 905 (−16.9%)** while positives rose **101 → 164 (+62%)**, taking positivity to
   **18.12%** and, on 5 September, to **32.3% on just 96 samples**. A 32% test positivity in a
   province with 65.9% case fatality and isolation at 115% of capacity is a definition of missed
   cases.
5. **A third of confirmations are still made post mortem, and the death side deteriorated.**
   **171 of week 36's 504 new confirmed cases (33.9%)** were community deaths confirmed by
   post-mortem swab (33.1% in week 35), and the **community share of confirmed deaths rose 63.3% →
   171/225 = 76.0%** (INSP: 75.4% on 31 Aug, 78.1% on 1 Sep, 78.0% on 5 Sep; WHO's figure for the
   week to 23 Aug was 56.6%). Ituri swabbed **65 bodies with 42 failures** on 1 September and
   **56 of 104 death alerts** on 5 September, with **42 and then 30 bodies left unswabbed for
   community resistance**; safe-burial output fell short of death alerts every day (77/126, 72/91,
   62/83, 59/80, 71/104).
6. **Measured backlog, still growing.** Confirmed Ituri treatment-centre deaths still "to be
   allocated" by health zone: 329 (30 Aug) → **345 (31 Aug) → 354 (3 Sep) → 361 (4 Sep) → 366
   (5 Sep)**, i.e. **+37 in six days** (a slower accrual than the +123/10 days to 30 August, but
   still monotone upward).
7. **Access, refusal and security.** **2 581 refusals of screening and 2 998 refusals of handwashing
   in Ituri on 5 September**, explicitly attributed by INSP to rumours that the water is poisoned and
   the thermoflash devices harmful, plus 228 screening refusals in Haut-Uélé; 17–21 refusals of
   isolation at Ituri treatment centres every day; **two suspected cases escaped at Mangala** and **a
   confirmed case escaped in Haut-Uélé and refused to return**; up to **eight Ituri points of control
   on strike** for want of payment; only **31.8% of strategic points of entry functional nationally**
   (9.1% Ituri, 55.0% Haut-Uélé); Mandima "deprived of infection-prevention activities altogether for
   want of inputs" (5 Sep); two Ituri ambulances out of order.
8. **Whole provinces and zones still do not report.** South Kivu transmitted **nothing at all** for
   1 and 3 September (all alert indicators 'not available'); Wamba health zone unreported 2 September;
   Bas Uélé did not report the point-of-entry indicator on 4 September; Haut-Uélé appears in none of
   the 1 September report's IPC, risk-communication, mental-health or logistics sections.
9. **Health-care-associated transmission.** WHO (data 23 Aug): **155 confirmed infections and
   45 deaths among health workers** — a reservoir of transmission whose contacts are, by the ring
   arithmetic of signal 2, largely unenumerated.

⇒ **DRC cases reporting_rate 0.565** (50% 0.480–0.650; 90% 0.355–0.770) ⇒ underreporting_rate
**0.435** (0.350–0.520; 0.230–0.645) and factor **1.77** (1.54–2.08; 1.30–2.82).
A **marginal deterioration** from last round's 0.570: signal 3 (wider contact denominators, 100%
investigation, capacity six times demand, a living index case in Kayna) argues for improvement, but is
outweighed by signal 2 (ring opening at 29–33%, which is new and severe) and signal 4 (North Kivu
testing less and finding twice as much). The CFR triangulation central is unchanged at ≈0.57 and the
median sits just below it.

**DRC deaths reporting_rate 0.690** (0.605–0.765; 0.475–0.860) ⇒ **0.310** (0.235–0.395;
0.140–0.525) and factor **1.45** (1.31–1.65; 1.16–2.11).
A further deterioration on last round's 0.700, driven squarely by signal 5: the community share of
confirmed deaths rose **63.3% → 76.0%**, 42 and then 30 bodies were left unswabbed, and swab coverage
of Ituri death alerts ran 52–65 against 80–126 alerts.

Factor legs mirror correctly: 1/0.565 = 1.77 (median), 1/0.650 = **1.54** is the *lo50*,
1/0.480 = **2.08** the *hi50*, 1/0.770 = **1.30** the *lo90*, 1/0.355 = **2.82** the *hi90*; and for
deaths 1/0.690 = 1.45, 1/0.765 = 1.31, 1/0.605 = 1.65, 1/0.860 = 1.16, 1/0.475 = 2.11.

**Arithmetic closure.** Implied true CFR = (3 175/0.690)/(6 604/0.565) = 4 601/11 689 = **39.4%**
against the reported 48.08%; and 0.3937 × (0.690/0.565) = 0.3937 × 1.2212 = **0.4808** — the reported
CFR is exactly the true CFR times the death:case ascertainment ratio. Last round that ratio was
0.700/0.570 = **1.2281**, giving 0.4836 = the then-observed 48.36%. **The ratio fell 1.2281 → 1.2212
(−0.56%), which is precisely why the reported cumulative CFR fell 48.36% → 48.08% (−0.58%)** — the
case side improved slightly relative to the death side. That same stable ~1.221 ratio is what makes
§3.6's reported-CFR path flat at ~47.9–48.0% rather than rising as last round's did.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast), so the "Uganda ≤ DRC"
constraint is vacuous. Had it applied it would have been **violated**: Uganda tested **3 525 persons
for 20 confirmed cases (0.57% positivity)**, completed **831/831** contact follow-ups and holds 0
contacts under follow-up, implying a reporting rate ≈ **0.90** — far *above* DRC's 0.565. Emitting no
Uganda row is therefore the coherent choice, not an omission.

## 7. Late reporting for the 2026-09-06 cohort (`forecasts/all/future_underreporting/2026-09-08.csv`)

Right-truncation for epidemiological week 36 (31 Aug – 6 Sep) as seen on 8 September: **six of seven
days are present** — INSP N°109 (31 Aug) through **N°114 (5 Sep**, screened 2026-09-08) — and
**2026-09-06 is entirely absent**: `screened_reports.json` contains no report of any source for that
data date, the newest INSP report being N°114 (published 6 September, data 5 September) and the newest
Africa CDC brief covering 4 September. What is outstanding:

* **One wholly missing day, and it is a Sunday.** Sundays have run **11.4–12.4%** of the week's cases
  (mean **11.9%**) and **12.6–14.4%** of its deaths (mean **13.8%**) — so day coverage alone accounts
  for a visible share of **0.881** for cases and **0.862** for deaths.
* **Same-day laboratory truncation.** Each INSP report is a snapshot of the reporting day; results
  pending at publication attach later. The mechanism is visible in the daily re-sample accounting in
  the laboratory series and in WHO's standing finding of gaps in specimen transport and the timely
  return of results; INSP's ranked challenge on proximity laboratories (Rwampara, Fataki, Bambu-mine,
  Boga, Mambasa) is still open.
* **Provincial non-transmission inside the week.** **South Kivu transmitted nothing at all for
  1 and 3 September**; **Wamba health zone's contact data were not reported for 2 September**; Bas
  Uélé did not report the point-of-entry indicator for 4 September; five Haut-Uélé points of entry
  transmitted no data on 5 September; Haut-Uélé is absent from four whole pillars of the 1 September
  report.
* **No WHO weekly consolidation for weeks 35 or 36.** The newest AfroWHO weekly carries data of
  **23 August** (screened 5 September). WHO consolidations have previously reallocated cases (77 on
  5 July) and quantified batch reporting (**272 cases and 174 deaths** in the week to 26 July), so two
  unconsolidated weeks remain a live source of upward revision.
* **Explicitly pending items:** **366 Ituri treatment-centre deaths still "to be allocated"** by
  health zone on 5 September (345 on 31 Aug, 354 on 3 Sep, 361 on 4 Sep); **42 bodies unswabbed on
  1 September and 30 on 5 September**; safe-burial output short of death alerts every day; Ituri's
  striking points of control and 9.1% functionality; Bas Uélé's 70.4% contact follow-up.
* **The demonstrated habit of retrospective additions is heavier on deaths** (+9 attached
  retrospectively on 2 Aug, +22 on 6 Aug, +15 on 8 Aug; 366 unallocated now) **than on cases**
  (+1 Makiso 15 Aug, +1 Tshopo 19 Aug, +1 Haut-Uélé 22 Aug, **0 in week 35 and 0 in week 36's six
  reported days**).

⇒ visible share of the week's *eventual reported* total ≈ **0.84 for cases** (0.881 day coverage,
trimmed for same-day laboratory truncation on 4–5 September, South Kivu's two no-data days, Wamba's
missing day and the absent WHO consolidation) and ≈ **0.78 for deaths** (0.862 day coverage, trimmed
harder for the heavier retrospective death tail, the 366 unallocated treatment-centre deaths and the
42-then-30 unswabbed bodies).

**Cases.** Eventual reported share of truth = 0.565 (§6) ⇒ visible now = 0.84 × 0.565 = **0.475** ⇒
`unreported_this_week` = **0.525**. Recoverable within four weeks = 0.565 − 0.475 = **0.090**,
arriving strongly front-loaded because the dominant component is a single missing report day that the
next INSP bulletin fills mechanically: **0.058 / 0.019 / 0.008 / 0.004** (Σ = 0.089).
Residual **0.467 / 0.448 / 0.440 / 0.436**, against the permanent 0.435 of §6 — the 0.001 gap is
backfill expected after +4.
Identity: 0.058 + 0.019 + 0.008 + 0.004 + 0.436 = **0.525** ✓

**Deaths.** Eventual reported share = 0.690 ⇒ visible now = 0.78 × 0.690 = **0.538** ⇒
`unreported_this_week` = **0.462**. Recoverable = 0.690 − 0.538 = **0.152**, of which 0.151 within
four weeks: **0.088 / 0.036 / 0.017 / 0.010**; residual **0.374 / 0.338 / 0.321 / 0.311** against the
permanent 0.310 ✓
Identity: 0.088 + 0.036 + 0.017 + 0.010 + 0.311 = **0.462** ✓

`still_unreported_fraction` legs are built by subtracting the same cumulative median backfill path
(cases 0.058/0.077/0.085/0.089; deaths 0.088/0.124/0.141/0.151) from each leg of
`unreported_this_week`, so every leg is non-increasing and the ordering lo90 ≤ lo50 ≤ median ≤ hi50 ≤
hi90 is preserved at every horizon; all fractions lie in [0, 1] and the bands are wide (cases
`unreported_this_week` 90% **0.365–0.700**; deaths **0.305–0.645**).

The **rise** from last round's 0.487 to 0.525 for cases and 0.412 to 0.462 for deaths is **almost
entirely the day-coverage arithmetic**: last round's week had all seven days reported (visible share
0.90 cases / 0.84 deaths), this round's is missing one (0.84 / 0.78). It is *not* the same thing as
the permanent undercount, which moved only slightly (0.430 → 0.435 for cases, 0.300 → 0.310 for
deaths).

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The medians are flat-to-cresting (weekly-equivalent ratios
   **1.023, 1.014, 0.993, 0.965** against the current 572, i.e. Rt ≈ 1.05 → 0.93), so
   `continued_trend` — defined as *this high plateau with a rotating geography persisting* — is
   **modal at every horizon** (0.55/0.46/0.39/0.35); `reacceleration` is the **largest change regime
   at +1 and +2** (0.20, 0.22), matching a median that still rises for two legs and a documented
   mechanism (North Kivu +72% at 18.1% positivity, 16 of 34 zones, isolation at 115%);
   `peak_decline` overtakes it only at +4 (0.27), matching a median that has turned down by then; and
   `plateau` (0.14–0.17) carries the hump-and-return mass. The link is quantitative: `reacceleration`
   was read off the weekly-new upper legs (P(W(+2) > 641) ≈ 0.392, discounted to 0.22) and
   `peak_decline` off the lower legs (P(W(+4) < 486) ≈ 0.400, discounted to 0.27).
   **Changed:** the first draft carried last round's declining path forward (Ituri ×0.93/week,
   North Kivu flat) and gave `reacceleration` 0.13 at +1. Both were revised once the provincial
   laboratory series was assembled and showed **positivity up 21.7% on 2.9% fewer samples**, and
   North Kivu's up **95% on 17% fewer** — i.e. the rise is not a testing artifact. Conversely, the
   revised draft's first component build (599, 613, 606, 582, extrapolating North Kivu at ×1.18) was
   **cut to 585, 580, 568, 552** once the six-week aggregate ratio was computed (geometric mean
   **1.0013/week** — exactly flat) and North Kivu's scaling response documented (Butembo laboratory
   capacity, Matanda works, prospective Musienene centre, 10 163 contacts under follow-up). The two
   adjustments pull in opposite directions and both are recorded.
2. **Numbers ↔ underreporting.** The case reporting rate deteriorated marginally (0.570 → 0.565) and
   its 90% band widened on the low side (0.355–0.770, factor 1.30–2.82), which is why the +2..+4
   cumulative bands are **wider than last round's** and right-skewed (+4 cases **7 692–10 766**). The
   **death** reporting rate fell further (0.700 → 0.690) on the community-death share and the
   unswabbed bodies, which is exactly why the **death** cumulative multipliers are wider than the
   case ones ([0.39, 1.88] vs [0.46, 1.76] at +4). The forecast CFR path (flat at 47.9–48.0%
   cumulative, weekly ratio 0.470–0.478) is the direct reported-CFR consequence of the 0.565 case /
   0.690 death pair, whose implied true CFR is 39.4%: 0.3937 × (0.690/0.565) = **0.4808** = the
   observed 48.08% exactly. A *rising* CFR path — last round's — would now contradict the pair,
   because the ascertainment ratio fell from 1.2281 to 1.2212.
3. **Late reporting ↔ underreporting.** `still_unreported_+4` (cases **0.436**, deaths **0.311**)
   sits just above the permanent `underreporting_rate` (0.435, 0.310) — same order and ≥, as
   instructed. The recoverable backfill (0.090 cases, 0.152 deaths) is counted once, as delay, never
   as permanent undercount; the residual is constructed to converge on §6 by design. The rise from
   last round's 0.487/0.412 is day-coverage arithmetic (visible share 0.90 → 0.84 for cases,
   0.84 → 0.78 for deaths), **not** a claim of a large new permanent undercount, which moved only
   0.430 → 0.435 and 0.300 → 0.310. The two deliverables therefore tell one story: *the delay problem
   got worse this week because one report day is missing; the permanent-undercount problem got
   slightly worse too, on ring opening and community deaths.*
4. **Late reporting ↔ numbers.** The missing day is **2026-09-06**, which lies **inside the +1 leg**
   (09-06 → 09-13), not before the anchor. It is therefore handled explicitly and once: the +1 median
   is built as **68 (the nowcast 09-06 value) + 585 (week 37) + 5 (backfill) = 655** over 8 days, and
   the +1 90% multiplier is held at the wide **[0.70, 1.34]** rather than narrowed, because
   `unreported_this_week` is high (0.525 against 0.487). W(0) = 572 is itself a nowcast for the same
   reason, and that is the second justification for widening every interval relative to last round.
   Symmetrically, the week-36 **rise** is read cautiously: the median assumes only +2%, not the
   observed +10.9%.
5. **Spillover ↔ the rest.** Same affected set, same anchor, same hotspot reads. The five
   deliverables agree on *where* the epidemic is going: **North Kivu up sharply and expanding**
   (186/week, +72%, positivity 9.3% → 18.1% on 17% fewer tests, 16 of 34 zones after Kayna, isolation
   102.7–118.6%), **Ituri flat and easing** (352/week, −2.5%, 71.9% of confirmations alive, 468 spare
   beds, but ring opening at 29–30%), **Haut-Uélé down but unmeasured** (31/week, 55% point-of-entry
   functionality, an escaped confirmed case), **Bas Uélé silent on confirmations but investigating an
   unexplained death cluster at Buta**, and **Tshopo small and blocked** (ring around its 20th case
   not opened). So Uganda is lifted 0.300 → **0.325** (the surging corridor is the Uganda-facing one:
   Mutwanga on the Kasindi crossing, Beni, Mabalako, plus Tchomia on Lake Albert, against 9.1%
   point-of-entry functionality); Rwanda 0.072 → **0.082** on North Kivu, tempered by Goma's `ended`
   status; Burundi 0.042 → **0.046** on South Kivu's rising suspected-case load and its two no-data
   days; South Sudan trimmed 0.175 → **0.170** because Haut-Uélé fell 24%; CAR held 0.085 →
   **0.086** (no confirmed case in Bas Uélé, but the Buta investigation and no compliant treatment
   centre); RoC 0.040 → **0.042**; Kenya 0.029 → **0.031** with Uganda's own risk. The hazard weights
   were flipped from front-loaded (0.27/0.52/0.77/1.00) to marginally **back-loaded
   (0.26/0.50/0.75/1.00)** for exactly the reason the numbers file no longer declines:
   border-province prevalence will be higher later in the window than it is now.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a
   neighbour, so its re-introduction risk is counted exactly once and the "Uganda ≤ DRC" reporting
   constraint cannot be violated (§6).
7. **Anchor, dates and the 8-day first leg propagated everywhere.** `anchor_date` = 2026-09-05 and
   `days_from_anchor` = **8/15/22/29** appear identically in `numbers`, `turning_points` and
   `spread`; `underreporting` and `future_underreporting` carry the same `anchor_date` without
   horizons; `horizon_date` = 2026-09-13 / 2026-09-20 / 2026-09-27 / **2026-10-04** is identical in
   all three files that carry it, and `horizon_week_ending` in `future_underreporting` uses the same
   four Sundays; `current_week_ending` = **2026-09-06**, which is *not* the anchor date this round and
   is *not* a horizon — it is the truncated cohort whose missing day sits inside the +1 leg. The
   nowcast W(0) = 572 / 261 of §3.1 is used identically in §3.5 (path construction), §4 (regime
   thresholds 641 and 486), §6 (community-death and living-case shares) and §7 (truncation
   arithmetic).
8. **No pharmaceutical effect anywhere.** The PARTNERS platform trial is a **therapeutics** trial
   (MBP134, remdesivir) whose last reported enrolment is **60 participants on 5 August** — 0.9% of
   the 6 604 cumulative cases; EBO-PEP was following 22 participants (19 on product or placebo, three
   on remdesivir). There is no licensed BDBV vaccine and INSP reports **no vaccination data at all**
   under its "research, innovation and vaccination" pillar on any September date. Nothing in the
   median path, the regime probabilities, the spillover dampening or the underreporting nowcast is
   attributed to a product; the plateau is attributed to non-pharmaceutical response performance
   (Ituri's 89.8–91.1% contact follow-up, its 468 spare beds and 71.9% living-case detection) and the
   North Kivu surge to non-pharmaceutical failure (rings at 33%, household decontamination at 28.6%,
   IPC facility score 29%, isolation at 115%).

## 9. Self-check

* **Row counts:** numbers **16** (16/country, one country); turning_points **40** (40/country);
  spread **88** (8 × 10 neighbours + 8 `ANY_NEIGHBOUR`); underreporting **6** (6/country);
  future_underreporting **18** (18/country).
* **Headers** byte-identical to the prior round's for all five targets.
* **Interval ordering** lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 verified in all four interval-bearing
  files, at every row.
* **Numbers:** cumulative = anchor + running Σ new (6 604 + 655 + 585 + 570 + 555 = **8 969** ✓;
  3 175 + 308 + 278 + 272 + 265 = **4 298** ✓); every cumulative quantile ≥ the anchor 6 604 / 3 175
  and monotone in horizon at all five quantile levels (cases lo90 7 063 < 7 360 < 7 563 < 7 692;
  lo50 7 180 < 7 633 < 8 034 < 8 378; hi50 7 344 < 8 080 < 8 848 < 9 679; hi90 7 482 < 8 464 <
  9 554 < 10 766; deaths lo90 3 375 < 3 497 < 3 570 < 3 613; hi90 3 612 < 4 101 < 4 668 < 5 286);
  all values non-negative integers; implied cumulative CFR **47.0–49.1%** at matching quantile pairs,
  bracketing the observed 48.08% and inside the outbreak's 42.2–65.9% provincial envelope; no median
  near zero, and the +4 weekly-new lower 90% legs (233 cases, 98 deaths) are non-zero.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight country-metric-horizon cells (0.55+0.14+0.11+0.20 = 1.00; 0.46+0.15+0.17+0.22 = 1.00;
  0.39+0.16+0.23+0.22 = 1.00; 0.35+0.17+0.27+0.21 = 1.00; 0.59+0.13+0.10+0.18 = 1.00;
  0.51+0.14+0.15+0.20 = 1.00; 0.44+0.15+0.21+0.20 = 1.00; 0.40+0.16+0.25+0.19 = 1.00);
  `any_substantial_change` = 1 − `continued_trend` exactly at all eight cells; death change **<** case
  change at every horizon (0.41<0.45, 0.49<0.54, 0.56<0.61, 0.60<0.65); no 0.00 or 1.00; the series
  are point-in-time and non-monotone (continued_trend falls, plateau and peak_decline rise,
  reacceleration crests at +2/+3).
* **Spillover:** non-decreasing across +1..+4 for all 22 series; local ≤ imported for every neighbour
  and for `ANY_NEIGHBOUR` at every horizon; `max pᵢ ≤ ANY ≤ Σ pᵢ` at all four horizons for both
  events (+4 imported 0.325 ≤ 0.603 ≤ 0.829; +4 local 0.130 ≤ 0.280 ≤ 0.316; +1 imported
  0.085 ≤ 0.199 ≤ 0.216; +1 local 0.034 ≤ 0.079 ≤ 0.081); all probabilities interior (0.001–0.603).
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile, with the legs correctly **mirrored** (1/0.770 = 1.30 is the
  *lo90* of the case factor, 1/0.355 = 2.82 the *hi90*; 1/0.860 = 1.16 and 1/0.475 = 2.11 for
  deaths); rates to 3 dp, factors to 2 dp; deaths ≥ cases on reporting_rate as required by the
  detection-at-death logic; Uganda emits no row and the reason is documented (its rate would be
  ≈0.90, above DRC's).
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly for
  both metrics (0.058+0.019+0.008+0.004+0.436 = 0.525; 0.088+0.036+0.017+0.010+0.311 = 0.462);
  `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} `late_report_+j` at every quantile;
  `still_unreported` non-increasing in every leg (cases 0.467 ≥ 0.448 ≥ 0.440 ≥ 0.436; deaths
  0.374 ≥ 0.338 ≥ 0.321 ≥ 0.311); all fractions in [0, 1]; `still_unreported_+4` ≥ the permanent
  `underreporting_rate` of §6 for both metrics.
* **Shared-frame columns identical across every CSV that carries them:** forecast_date **2026-09-08**,
  anchor_date **2026-09-05**, days_from_anchor **8 / 15 / 22 / 29**, horizon_date **2026-09-13 /
  2026-09-20 / 2026-09-27 / 2026-10-04**, current_week_ending **2026-09-06**.
* **Every figure above traces to one of the files listed in §1**; no repair of the daily file was
  needed this round and the three reconciliation checks of §2.1 (monotonicity, daily-notification sum,
  published CFR) all close exactly; no external or remembered numbers are used anywhere.
