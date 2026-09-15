# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-09-15

One coherent pass covering reported case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting. Repository data only; no
internet, no code execution; every figure traces to a file listed in §1 and every parameter is derived
by hand with the arithmetic shown. `reasoning/2026-09-08_all-forecast.md` and `forecasts/all/*/2026-09-08.csv`
were read as a prior and are **scored** (§3.4), not copied.

**Headline this round — the national curve is flat, but the outbreak has completed a geographic
handover and has opened a new front 1 500 km away.** Week 36 closed at **586** confirmed cases (the
nowcast was 572, a −2.4% miss) and week 37 (7–13 Sep) nowcasts at **587** — two consecutive weeks at
the same level, with the Rt proxy now **0.95–1.14** (centred on 1.00) against 0.92–1.24 last round.
Underneath, the rotation accelerated: **Ituri fell 349 → ≈285 (−18.3%)** on *more* testing and lower
positivity (matched four-day windows: samples +5.8%, positivity 18.0% → 14.1%, confirmations −16.8%),
while **North Kivu rose 203 → ≈263 (+29.6%)** on *fewer* samples and a 48% higher yield (16.5% →
24.4%), taking it to **44.8% of the national weekly total** from 11.9% three weeks ago, with isolation
over-saturated at **150.0%** and 49% of its patients cared for outside treatment centres. WHO's newly
available consolidation (data **6 September**) says exactly this: nationally the seven-day average
"declined from its mid-August peak before rising again in early September"; Ituri "has declined
substantially from its mid-August peak but remains at a high level"; **North Kivu "is experiencing a
marked and sustained increase, reaching its highest incidence since the start of the outbreak"**; and
"transmission is shifting geographically rather than declining uniformly". On top of that, **a seventh
province (Sud Ubangi) was affected on 10 September** through Bulu health zone — a 23-year-old man who
had left South Kivu on 10 July, transited Kisangani, and was found only at death by post-mortem swab.
Central judgement: **a high plateau, cresting in weeks 38–39 as North Kivu peaks and then easing as
Ituri's decline carries the aggregate** — median path 607 / 610 / 593 / 563 against the current 587.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-09-12**. Nine new rows since last round: 09-06 **6 686 / 3 226 / 1 563** (isolation 819), 09-07 **6 757 / 3 267 / 1 590** (813), 09-08 **6 843 / 3 310 / 1 611** (833), 09-09 **6 942 / 3 349 / 1 647** (823), 09-10 **7 022 / 3 398 / 1 671** (837), 09-11 **7 113 / 3 437**, 09-12 **7 200 / 3 475**. The Sunday 2026-09-06 that was *missing* last round is now present at **82 cases / 51 deaths**. All three cumulative series strictly monotone throughout; **no repair needed**. Suspected-case columns stale (`latest_date 2026-08-04`), not used |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub confirmed-series `latest_date 2026-09-10`, `latest_value` **7 022 cases / 3 398 deaths / 1 671 recoveries / 837 isolation**. `insp_gap_fallbacks` supply **09-11** from INSP SitRep **N°120** (`SitRep_MVEBDB_120_11_09_2026.pdf`: 7 113 / 3 437) and **09-12** from **N°121** (`SitRep_MVEBDB_121_12_09_2026.pdf`: 7 200 / 3 475). N°121's `national_cumulative_recovered_cases: "7"` is an obvious parse artifact and is correctly carried as **blank** in the combined CSV for 09-11 and 09-12 — recoveries are therefore anchored at **1 671 (09-10)**, not 1 671→7 |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 836-843, status **active**, last confirmed case **2026-09-12**) carrying the verbatim INSP N°115–N°121 daily narrative; **Uganda country record (l. 3810-3815, status `ended`, last confirmed case 2026-06-21)**; France (13341, `ended`) and Germany (16049, medevac) excluded as medevac-only. Province records: Ituri (1679-1686, 09-12), North Kivu (5158-5165, 09-12), Haut-Uélé (14210-14217, 09-12), Tshopo (14666-14673, 09-12), Bas Uélé (16682-16687, 09-11), South Kivu (7964-7969, `ended`, 05-29) and **the new seventh province Sud Ubangi (17093-17099, first case 2026-09-10)**. Health-zone records incl. **Bulu (17118-17126, Sud Ubangi, 10 Sep)** and the Uganda/Rwanda-facing corridor: **Mutwanga (16897-16903, 09-12)**, **Beni (9401-9407, 09-12)**, Butembo (5655-5661, 09-12), Katwa (6208-6214, 09-12), **Mabalako (16774-16780, 09-11)**, Lubero (16379-16385, 09-11), Oicha (8657-8663, 09-10), Kayna (17066-17072, 09-04), **Goma (6376-6382, `ended`, 05-25)**; Lake Albert/West Nile: **Tchomia (11808-11814, 09-12)**, Aru (8514-8520, 08-28), Ariwara (14915-14921, 08-17), **Mahagi (15294-15300, `silent`, 07-27)**, Logo (11147-11153, 09-04), Aungba (9747-9753, 08-20); Haut-Uélé: Isiro (15868-15874, 09-11), Pawa (15457-15463, 09-11), Wamba (13746-13752, 09-10); Bas Uélé: **Ganga (16934-16940, 09-11)**, **Buta (16718-16724, `silent`, 08-12)**; Tshopo: Makiso-Kisangani (15012-15018, 09-02), Kabondo (16296-16302, 09-02) |
| `data/spread-summaries/screened_reports.json` | Report inventory (l. 1085-1282): INSP dailies through data date **2026-09-12** (N°121, screened 2026-09-15); Africa CDC briefs through **2026-09-08** (screened 09-15); **a new AfroWHO weekly with data of 2026-09-06, screened 2026-09-09** — so weeks 35 and 36 are now WHO-consolidated and only week 37 is not; plus a backfilled AfroWHO weekly with data of 2026-08-09 (screened 09-13). **No report of any kind for data date 2026-09-13**, which is what makes week 37 right-truncated (§7) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → **2026-07-28**, flat at **20 since 2026-06-21**. **No new row this round** (83 case-free days at the anchor) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, **0 current admissions, 0 active contacts under follow-up**, 831 listed / 821 completed, 15 imported + 5 local, **3 525 persons tested**, 5 465 travellers screened |
| `data/context-summaries/context_summary.json` | Epidemic-trajectory / risk-assessment record (l. 19595, WHO data 6 Sep: seven-day average, provincial trajectories, 21-day shares) and data-provisionality record (4337, WHO's **−5.3% cases / −9.9% deaths** 21-day comparison for 17 Aug – 6 Sep, and the **387 (7 Sep) → 408 (8 Sep)** unallocated Ituri treatment-centre deaths); contact-follow-up record (5181, daily national/provincial rates and denominators through 12 Sep); alert record (7151); points-of-entry records (5840 functionality/completeness/traveller volumes through 12 Sep, 14659 Ituri non-functional points, 22873 Haut-Uélé); safe-burial / post-mortem-swab records (14050, 16824, 12867); isolation/bed records (12338, 23919, 24253); IPC / ring-opening records (2139 Ituri, 16460 North Kivu); community-resistance record (17601); community-engagement record (18028); health-worker-infection record (542, **167 infections / 47 deaths**, WHO data 6 Sep); regional-readiness record (6128, **ten of 11 high-priority countries with repeat readiness assessments at 6 Sep, Burundi newly added; 31 of 47 Member States, 66%**); Uganda re-introduction record (6041); cross-border-risk record (3465); risk-assessment record (10209, WHO 6 Sep: **very high in DRC, high for land-border neighbours, low elsewhere**); provincial reporting-gap records (19943 South Kivu, 22873 Haut-Uélé, 23335 Bas Uélé, 24513 Tshopo); referral/ambulance record (11106); psychosocial record (21389); severity record (17393) |
| `data/npi-summaries/npi_summary.json` | **Provincial laboratory record (l. 3066, daily Ituri / North Kivu / Haut-Uélé / Bas-Uélé / Tshopo / Sud Ubangi samples analysed and positives through 10 September)** — the key artifact-separation evidence, plus WHO's **25 active laboratories, >3 180 samples/day, new capacity at Lita**; alert record (713, through 12 Sep); contact-tracing record (1610, through 12 Sep); safe-burial record (2368, through 12 Sep); isolation/saturation records (4117, 5130, through 12 Sep); points-of-entry record (6586, through 12 Sep); North Kivu ring/decontamination record (7700, through 12 Sep); triage record (10490); Ituri risk-communication record (8991) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial record (l. 4301): **MBP134 + remdesivir therapeutics**, **100 participants enrolled**, three sites operational, target 700–1 000, **no interim efficacy results reported to date**; EBO-PEP record (4543): obeldesivir post-exposure prophylaxis, **69 participants**, target 998, interim analysis at 50% recruitment. No licensed BDBV vaccine anywhere in the file |
| `forecasts/all/*/2026-09-08.csv`, `reasoning/2026-09-08_all-forecast.md` | Prior round: schema, row structure, and calibration scoring in §3.4 |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-09-15** (run context; no clock available). A **Tuesday**: 2026-08-30 is a
  Sunday on the verified frame, +7 = 09-06 Sun, +7 = **09-13 Sun**, 09-14 Mon, **09-15 Tue** ✓.
* **Affected set = {DRC} only.** Uganda has no active or ongoing transmission and no
  contained-but-not-closed chain: country record `status: ended`, last confirmed case **2026-06-21**,
  outbreak declared over by the Ministry of Health on 28 July 2026 (Africa CDC, data 2 August), **0
  active contacts under follow-up** and 831 of 831 identified contacts having completed 21-day
  follow-up, and the Uganda CSVs unchanged since 28 July (**83 case-free days at the anchor**).
  Uganda's risk is therefore carried in exactly one place — `spread`, as the **highest-probability
  neighbour** (§5). France (`ended`, imported responder) and Germany (medevacked aid worker) stay
  excluded as medevac-only. If a Ugandan re-introduction is confirmed later, Uganda moves into the
  affected set and out of the neighbour set in the same pass.
* `anchor_date` = **2026-09-12**; DRC anchor **7 200 cumulative confirmed cases, 3 475 confirmed
  deaths** (crude CFR 3 475/7 200 = **48.264%**, INSP's stated 48.3% ✓), **62 of 167 health zones
  (37.1%)** and 246 of 3 104 health areas (7.9%) across **seven** provinces (Ituri, North Kivu,
  Haut-Uélé, Tshopo, Bas-Uélé, South Kivu, **Sud Ubangi**). Provincial cumulatives at the anchor:
  **Ituri 5 615 / 2 559 (45.57%)**, **North Kivu 1 269 / 786 (61.94%)**, **Haut-Uélé 279 / 115
  (41.22%)**, **Tshopo 28 / 10 (35.71%)**, Sud Ubangi 1 / 1. Recoveries **1 671 (09-10)** ⇒
  known-outcome CFR 3 398/(3 398 + 1 671) = 3 398/5 069 = **67.0%** on matched dates.
* **The anchor is a Saturday**, so the `+1` leg spans **8 days** (09-13 → 09-20) and the remaining
  three legs 7 days each: 8 + 7 + 7 + 7 = **29** ✓. Identical construction to the 2026-09-08 and
  2026-08-25 rounds.
* Reporting week ends **Sunday**, re-verified: the AfroWHO weekly series runs 05-24, 05-31, 06-07,
  06-14, 06-21, 06-28, 07-05, 07-12, 07-19, 07-26, 08-02, 08-09, 08-16, 08-23, **09-06** — all
  Sundays.
* Horizons = the next four Sunday week-endings **on/after** 2026-09-15, `days_from_anchor` counted
  from 09-12: **+1 2026-09-20 (8 d), +2 2026-09-27 (15 d), +3 2026-10-04 (22 d), +4 2026-10-11
  (29 d)**. `+0` = `anchor_date`, so cumulative = anchor + running sum of the "new" legs. 2026-09-13
  is a Sunday **before** the forecast date and therefore is not a horizon; its (unreported) day sits
  **inside the +1 leg** — the same structural fact as last round (§3.5, §7).
* `current_week_ending` = **2026-09-13** (epidemiological week 37, 7–13 Sep) — the most recent
  completed reporting week. It is covered by INSP **N°116 (7 Sep) through N°121 (12 Sep)**, i.e.
  **six of seven days**; **there is no report of any kind for data date 13 September** in
  `screened_reports.json`, so the cohort is right-truncated by exactly one day (§7).
* Neighbour set (10) = the mandated 9 + Uganda (Uganda re-enters because the affected set is DRC
  alone): **Uganda, South Sudan, Central African Republic, Rwanda, Burundi, Republic of the Congo,
  Kenya, Tanzania, Zambia, Angola**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data quality this round — three reconciliation checks, all exact

1. **Monotonicity.** Cases 6 604 → 6 686 → 6 757 → 6 843 → 6 942 → 7 022 → 7 113 → 7 200; deaths
   3 175 → 3 226 → 3 267 → 3 310 → 3 349 → 3 398 → 3 437 → 3 475. Strictly increasing ✓
2. **Daily notified confirmations reconcile exactly.** From INSP N°116–N°121 via `spread_summary.json`:
   **71, 86, 99, 80, 91, 87 = 514** = 7 200 − 6 686 ✓ — i.e. **zero retrospective case additions**,
   the third consecutive week with none.
3. **Daily confirmed deaths reconcile exactly.** **41, 43, 39, 49, 39, 38 = 249** = 3 475 − 3 226 ✓ —
   again **zero retrospective death additions**.
4. **The WHO consolidation reproduces the INSP series exactly.** WHO (data 6 Sep) reports the 21 days
   17 Aug – 6 Sep against the preceding 21 days as **cases −5.3%, deaths −9.9%**. From the daily file:
   cases (6 686 − 5 021)/(5 021 − 3 262) = 1 665/1 759 = **0.9466 ⇒ −5.34%** ✓; deaths
   (3 226 − 2 378)/(2 378 − 1 437) = 848/941 = **0.9012 ⇒ −9.88%** ✓. **No batch revision at the most
   recent consolidation** — a materially new fact that lowers the assumed backfill channel (§7).
5. **Published CFR pins the pair.** 3 475/7 200 = **48.264%** = INSP's stated 48.3% for 11 and
   12 September ✓.

## 3. Numbers (`forecasts/all/numbers/2026-09-15.csv`)

### 3.1 Weekly (Sunday) series

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 07-26 | 30 | 3 262 | 1 437 | 839 | 470 | 0.560 |
| 08-02 | 31 | 3 802 | 1 707 | 540 | 270 | 0.500 |
| 08-09 | 32 | 4 381 | 2 011 | 579 | 304 | 0.525 |
| 08-16 | 33 | 5 021 | 2 378 | 640 | 367 | 0.573 |
| 08-23 | 34 | 5 584 | 2 680 | 563 | 302 | 0.536 |
| 08-30 | 35 | 6 100 | 2 950 | 516 | 270 | 0.523 |
| **09-06** | **36** | **6 686** | **3 226** | **586** | **276** | **0.471** |
| **09-13** | **37** | (7 200 at 09-12) | (3 475 at 09-12) | **514 in 6 d ⇒ ≈587** | **249 in 6 d ⇒ ≈292** | **≈0.497** |

**Week 37 nowcast.** Six observed days give 514 cases at **85.7/day** and 249 deaths at 41.5/day. The
missing day is a **Sunday**. Sunday/Mon–Sat case ratios: 76/564 = 0.1348 (08-16), 70/493 = 0.1420
(08-23), 59/457 = 0.1291 (08-30), **82/504 = 0.1627 (09-06)**; mean **0.14215** ⇒ 09-13 ≈ 0.14215 ×
514 = **73** and week 37 ≈ **587**. Cross-check on the Sunday *share of the week*: 76/640 = 0.1188,
70/563 = 0.1243, 59/516 = 0.1143, 82/586 = 0.1399, mean **0.12432** ⇒ 514/0.87568 = **586.9** ✓.
For deaths the Sunday/Mon–Sat ratios are 53/314 = 0.1688, 38/264 = 0.1439, 39/231 = 0.1688,
**51/225 = 0.2267**; mean **0.17705** ⇒ 09-13 ≈ **43** and week 37 ≈ **292**; the share method gives
249/0.85015 = 292.9 ✓. Weekly death:case = 292/587 = **0.497**.

**Provincial decomposition of the two most recent weeks** (from the daily province splits in
N°115–N°121 and the provincial cumulative series):

| Province | wk 35 | wk 36 | wk 37 (6 d) | wk 37 (7-d nowcast) | wk36→37 |
|---|---|---|---|---|---|
| Ituri | 361 | **349** | **250** (41+55+47+30+33+44) | 285 | **−18.3%** |
| North Kivu | 108 | **203** | **230** (27+27+46+43+50+37) | 263 | **+29.6%** |
| Haut-Uélé | 41 | **31** | **26** | 30 | −3.2% |
| Tshopo + Bas Uélé + Sud Ubangi | 6 | **3** | **8** | 9 | +200% |
| **Total** | **516** | **586** | **514** | **587** | **+0.2%** |

Components sum to 250 + 230 + 26 + 8 = **514** ✓ exactly. Provincial cumulative differences confirm
each: Ituri 5 615 − 5 365 = **250**, North Kivu 1 269 − 1 039 = **230**, Haut-Uélé 279 − 253 = **26**.
Week 36 likewise: Ituri 5 365 − 5 016 = **349**, North Kivu 1 039 − 836 = **203**, Haut-Uélé
253 − 222 = **31**, Tshopo 3, Bas Uélé 0 ⇒ **586** ✓. Deaths week 37 (6 d): Ituri 2 559 − 2 426 =
**133**, North Kivu 786 − 681 = **105**, Haut-Uélé 115 − 106 = **9**, others 2 ⇒ **249** ✓.
**North Kivu's share of the national weekly total: 11.9% (wk35) → 34.6% (wk36) → 44.8% (wk37).**

### 3.2 Artifact separation — the rotation is real, and both legs of it are real

**The decisive evidence is again the provincial laboratory series** (`npi_summary.json` l. 3066).
Matched **four-day** windows for the two provinces that hold 6 884 of the 7 200 cumulative cases
(**95.6%**) — four days because the record carries provincial sample counts through 10 September:

* **Week 36, 31 Aug – 3 Sep**: Ituri 255+347+267+287 = **1 156 samples**, 49+39+60+60 = **208
  positives** (**17.99%**). North Kivu 224+110+110+176 = **620 samples**, 32+20+25+25 = **102
  positives** (**16.45%**).
* **Week 37, 7–10 Sep**: Ituri 279+338+312+294 = **1 223 samples**, 41+55+47+30 = **173 positives**
  (**14.15%**). North Kivu 174+137+139+136 = **586 samples**, 27+27+46+43 = **143 positives**
  (**24.40%**).

So **Ituri tested 5.8% more and found 16.8% fewer, at a 21.3% lower yield** — the textbook signature
of a genuine decline, not a testing artifact. **North Kivu tested 5.5% less and found 40.2% more, at a
48.3% higher yield** — the textbook signature of genuine growth *plus* under-ascertainment. Pooled,
the two provinces are almost exactly flat: **1 776 → 1 809 samples (+1.9%), 310 → 316 positives
(+1.9%), positivity 17.45% → 17.47%** — which is precisely the flat national aggregate, produced by
two large offsetting moves. North Kivu's extremes: **33.1% positivity on 139 samples (9 Sep)** and
**31.6% on 136 (10 Sep)**. Every daily positive count matches the day's notified confirmations exactly
(Ituri 47 = its 47 cases on 9 Sep; North Kivu 43 = 43 on 10 Sep), so the two series are the same
object measured two ways. Diagnostic capacity is not binding: WHO (data 6 Sep) records **25 active
laboratories (nine open RT-PCR, 16 RadiOne near-point-of-care), capacity exceeding 3 180 samples/day**,
with new capacity at **Lita**, against ~450–500/day actually used.

**Second corroboration — the surveillance funnel expanded.** National alerts 1 923 (11 Sep) and 1 978
(12 Sep) with 86.2% verification and **100% of validated suspected cases investigated** (372 of 372 on
11 Sep, of which 204 transferred). Contacts under follow-up: 23 630 (9 Sep) → **Ituri 13 401 + North
Kivu 11 823 + Tshopo 256 + Bas-Uélé 132 + Haut-Uélé 1 151 ≈ 26 763 (11 Sep)** → **Ituri 14 920 + North
Kivu 12 310 + Bas-Uélé 181 + Tshopo 255 + Haut-Uélé 150 ≈ 27 816 (12 Sep)** — denominators materially
larger than week 36's 18 784–25 500, with national follow-up 84.4% (9 Sep), 87.6% (11 Sep), **88.0%
(12 Sep)**. Point-of-entry throughput 269 580 (11 Sep) and 260 928 (12 Sep) at 97.7–97.9% screening,
with **all strategic points functional (100%)** on both days against **31.8% on 5 September**.

**Third corroboration — prevalence proxies.** National census in isolation/ETCs **855 (11 Sep) → 923
(12 Sep)**, the highest of the outbreak. Ituri **442/1 007 (43.9%) → 476/1 015 (46.9%)** on an
*expanding* bed base (978 → 1 015). **North Kivu 115.0% (5 Sep) → 115.5% (7 Sep) → 130.5% (8 Sep) →
132.2% (9 Sep) → 139.0% (11 Sep) → 150.0% (12 Sep)**, with **49% of its patients cared for outside
Ebola treatment centres**, **no bed at all available in the Butembo and Katwa centres** on 12 Sep and
three ambulance calls unhonoured for want of beds.

**Countervailing (why the median crests rather than grows).**
* **The aggregate has been flat for seven weeks**: 540, 579, 640, 563, 516, 586, **587** — mean 573.
  Geometric mean of the six week-on-week ratios = (587/540)^(1/6) = exp(ln(1.08704)/6) =
  exp(0.083455/6) = exp(0.0139092) = **1.0140/week**, i.e. +1.4%/week over six weeks.
* **Ituri, still 78% of cumulative cases, is declining and the decline is measured**: −18.3% on the
  week, positivity 18.0% → 14.1% on 5.8% more samples, occupancy 46.9% of 1 015 beds, contact
  follow-up 88.7–89.2% on a denominator up 11% in two days.
* **North Kivu's control indicators improved sharply**: ring opening **47 of 54 (87.0%) on 9 Sep,
  28 of 30 (93.0%) on 10 Sep, 31 of 49 (63.3%) on 11 Sep, 31 of 48 (64.6%) on 12 Sep** against
  33.3–50.0% a week earlier; facility IPC mean scores **42.5% (9 Sep)** and **32.3% (11 Sep)** against
  29%; contact follow-up 85.9–87.6% on 11 823–12 310 contacts.
* **Haut-Uélé flat-to-down** (31 → 30), Bas Uélé notifying one case, Tshopo "sporadic".
* **Points of entry fully functional again** (100% of strategic points, 11–12 Sep).

**Countervailing the other way (why the median does not decline).**
* **North Kivu is at its highest-ever incidence** (WHO, data 6 Sep) with isolation at **150%** and
  49% of patients outside ETCs — a focus still ahead of its response; household decontamination
  collapsed to **10 of 66 (15.2%)** on 12 Sep, with decontamination teams still absent from Katwa,
  Biena, Masereka, Kyondo, Mabalako and Vuhovi.
* **Ituri's ring opening remains very low**: **24 of 77 (31.2%, 9 Sep), 25 of 83 (30.1%, 10 Sep),
  26 of 71 (36.6%, 11 Sep)** — roughly 70% of case clusters with no ring opened, in the epicentre.
* **Ituri community engagement is deteriorating fast**: community alerts notified **394/450 (87.5%)
  on 10 Sep → 241/450 (53.5%) on 11 Sep → 174/450 (38.6%) on 12 Sep**; only ~21% of targeted people
  engaged; resistances to safe burial at Bambu, Komanda, Nizi, Mambasa and Rwampara (12 Sep);
  IPC-input shortages at Mandima and Nizi; 14 bodies unswabbed at Fataki and Mandima (10 Sep) and
  nine swab failures (12 Sep).
* **A seventh province opened** (Sud Ubangi, 10 Sep) through a case that had travelled from South Kivu
  on 10 July and transited Kisangani — an entirely unobserved chain.
* **Health-care-associated transmission is still growing**: WHO (data 6 Sep) **167 confirmed
  infections and 47 deaths among health workers**, up from 155/45 at 23 August.
* **Whole provinces still fail to report**: South Kivu transmitted nothing at all for 10 September;
  **Sud Ubangi transmitted no alert data at all on 10 and 11 September**; Haut-Uélé's contact
  denominator collapsed from 1 151 to **150** on 12 September ("low completeness"); five Haut-Uélé
  crossings failed to report on 12 September.
* **WHO's newest assessment is explicitly non-declining**: "transmission is shifting geographically
  rather than declining uniformly"; the −5.3% / −9.9% 21-day move "should be interpreted cautiously
  given reporting delays and retrospective data reconciliation".

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **587** (week 37 nowcast):
* 1-week: 587/586 = **1.00171/week** → r = ln(1.00171)/7 = 0.0017085/7 = **+0.000244/day**; doubling
  time 0.6931/0.000244 = **2 841 d** (flat).
* 2-week (against week 35's 516): (587/516)^(1/2) = (1.137597)^0.5 = **1.066582/week** →
  r = ln(1.066582)/7 = 0.0644504/7 = **+0.0092072/day**.
* 3-week (against week 34's 563): (587/563)^(1/3) = (1.042629)^(1/3) = **1.014012/week** →
  r = ln(1.014012)/7 = 0.0139147/7 = **+0.0019878/day**.
* 4-week (against week 33's 640): (587/640)^(1/4) = (0.9171875)^(1/4) = **0.978622/week** →
  r = ln(0.978622)/7 = (−0.0216094)/7 = **−0.0030871/day**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ shape k = (15/9)² =
  2.7778, scale θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = +0.000244 → (1 + 0.0013176)^2.7778 = exp(2.7778 × 0.0013167) = exp(0.003657) = **1.00**
  * r = +0.0092072 → (1 + 0.0497189)^2.7778 = exp(2.7778 × 0.0485209) = exp(0.134781) = **1.14**
  * r = +0.0019878 → (1 + 0.0107341)^2.7778 = exp(0.029658) = **1.03**
  * r = −0.0030871 → (1 − 0.0166703)^2.7778 = exp(2.7778 × (−0.0168107)) = exp(−0.046697) = **0.95**
  **Rt proxy 0.95–1.14, centred on 1.00** against 0.92–1.24 last round. The plateau is confirmed and
  the uncertainty band has *narrowed* — the outbreak is reproducing itself almost exactly.

### 3.4 Scoring the prior round

`forecasts/all/numbers/2026-09-08.csv` gave, for the 05 Sep → 13 Sep (+1, 8 days) leg: cases new
median **655** (50% 576–747; 90% 445–891), cumulative **7 259** (7 180–7 344; 7 063–7 482); deaths new
**308** (262–360; 194–444), cumulative **3 483** (3 440–3 529; 3 375–3 612).

Realised (week-37 nowcast): cases new **669** (= 7 273 − 6 604), cumulative **≈7 273**; deaths new
**342** (= 3 518 − 3 175), cumulative **≈3 518**.

* **Cases landed 2.1% above the median and inside the 50% band** (669 vs median 655, hi50 747;
  cumulative 7 273 vs 7 259, hi50 7 344). The best case-side calibration of the last five rounds.
* **Deaths landed 11.0% above the median but still inside the 50% band** (342 vs 308, hi50 360;
  cumulative 3 518 vs 3 483, hi50 3 529).
* Week 36 itself: nowcast 572 cases / 261 deaths, realised **586 / 276** — the Sunday 09-06 came in at
  **82 cases / 51 deaths** against the modelled 68 / 36, i.e. Sundays are running *heavier* than the
  historical share assumed. That is folded back into §3.1 (Sunday share now 12.4% of cases / 15.0% of
  deaths, using all four observed Sundays).

Two consequences carried into this round: (i) the **death:case ratio is raised** from last round's
0.470–0.478 to **0.505–0.512**, because the miss was entirely on the death side (realised leg ratio
342/669 = **0.511** against the assumed 0.470); (ii) the Sunday nowcast multiplier is raised, which is
why W(0) = 587 rather than 583.

### 3.5 Central path — component model

The `+1` leg is **8 days** = the unreported Sunday 2026-09-13 (nowcast **73** cases) + week 38
(09-14 → 09-20). Legs `+2`..`+4` are weeks 39, 40, 41.

| Component | wk36 | wk37 (nc) | wk38 | wk39 | wk40 | wk41 |
|---|---|---|---|---|---|---|
| Ituri | 349 | **285** | 265 (×0.93) | 252 (×0.95) | 242 (×0.96) | 232 (×0.96) |
| North Kivu | 203 | **263** | 302 (×1.15) | 317 (×1.05) | 311 (×0.98) | 292 (×0.94) |
| Haut-Uélé | 31 | **30** | 30 (×1.00) | 30 | 29 | 28 |
| Tshopo + Bas Uélé + Sud Ubangi | 3 | **9** | 10 | 11 | 11 | 11 |
| **Total** | **586** | **587** | **607** | **610** | **593** | **563** |

Multiplier justification.
**Ituri declining ~5–7%/week.** The observed −18.3% is corroborated by the laboratory series (+5.8%
samples, −21.3% positivity), by falling occupancy on an expanding bed base (46.9% of 1 015), by
contact follow-up at 88.7–89.2% on a denominator up 11% in two days, and independently by WHO
("declined substantially from its mid-August peak"; "an overall 18.3% decline in cases occurred
alongside renewed or increasing transmission in several health zones"). It is *not* extrapolated at
−18%/week because: the prior three weekly moves were −9.3%, −3.3%, −18.3% (mean −10.6%, high
variance); ring opening is **30–37%**, so 70% of clusters are unenumerated and detection may be
falling with the count; community-alert notification collapsed from 87.5% to **38.6%** of expected in
two days; and WHO explicitly flags renewed transmission inside several Ituri health zones. Median
slope set at **−7%, −5%, −4%, −4%**.
**North Kivu growing then cresting.** +29.6% on the week after +88.2%, positivity **16.5% → 24.4% on
5.5% fewer samples**, 15–16 of 34 zones, isolation **150.0%** with 49% of patients outside ETCs and no
beds at Butembo or Katwa, and WHO's "marked and sustained increase, reaching its highest incidence
since the start of the outbreak". Held at **×1.15** for one more week (well below the observed ×1.30,
because the response visibly scaled this week: rings 63–93%, IPC facility scores 29% → 32–43%, contact
denominator 11 823 → 12 310, new laboratory capacity), then ×1.05, then easing. Implied provincial
peak in week 39 at ≈317/week.
**Haut-Uélé flat.** 41 → 31 → 30, six of 13 zones, Isiro and Pawa active to 11 Sep, Wamba to 10 Sep;
occupancy rising 40.3% → 51.5%; but contact follow-up collapsed to **70.7% on a denominator of 150**
and point-of-entry completeness is **54.5%** with five crossings silent — the level is real *and*
under-measured, so no decline is assumed until +3.
**Tshopo + Bas Uélé + Sud Ubangi.** 9 in week 37 against 3 in week 36: Tshopo notified 2 (8 Sep),
1 (11 Sep) and 3 (12 Sep, **Bafwasende 2 + Mangobo 1**) to reach 28 cases in 7 of 23 zones — and
Bafwasende has no standards-compliant treatment centre; Bas Uélé notified 1 (Ganga, 11 Sep); **Sud
Ubangi notified its first case (Bulu, 10 Sep)** with contact listing under way and no alert data
transmitted. A small rising floor of 10–11/week; a larger Sud Ubangi cluster sits in the upper 90%
leg, not in the median.

**Retrospective backfill allowance +4/week (cases).** Weeks 35, 36 and 37 all recorded **exactly zero**
retrospective case additions (§2.1 check 2), and — decisively — **the new WHO consolidation with data
of 6 September reproduced the INSP series exactly** (§2.1 check 4), so the batch-revision channel that
produced +272 in July is currently quiet. The allowance is nevertheless held at +4 to carry expected
catch-up from South Kivu's no-data day, Sud Ubangi's silence, Haut-Uélé's collapsed contact
denominator and the single unconsolidated week (37). A July-scale batch event lives in the upper 90%
leg only.

⇒ Adopted weekly medians (7-day equivalents): **607, 610, 593, 563**.
Weekly-equivalent ratios against the current 587: 607/587 = **1.034**, 610/587 = **1.039**,
593/587 = **1.010**, 563/587 = **0.959** — a +3%, +4%, +1% and −4% net path.
Implied Rt (inverting the proxy: ratio 1.034 ⇒ r = ln(1.034)/7 = 0.0047767 ⇒
Rt = (1 + 0.0257943)^2.7778 = **1.073**; ratio 0.959 ⇒ r = −0.0059806 ⇒
Rt = (1 − 0.0322953)^2.7778 = **0.913**): the median is Rt ≈ **1.07 → 1.08 → 1.02 → 0.91**, i.e. a
crest inside the window, driven by North Kivu peaking in week 39.
Daily-rate check: 86.7, 87.1, 84.7, 80.4 cases/day against the current 85.7/day.
Four-week total 2 373 against 4 × 587 = 2 348, i.e. **+1.1%** — a plateau with a shallow crest.

**+1 leg (8 days):** 73 (09-13) + 607 (week 38) + 5 (backfill, 1.14 weeks) = 685 → **685**.
**+2:** 610 + 4 = 614 → **614**. **+3:** 593 + 4 = 597 → **597**. **+4:** 563 + 4 = 567 → **567**.
Cross-check +1: 8 days × 85.6 cases/day = 685 ✓.

Cumulative cases: 7 200 + 685 = **7 885**; + 614 = **8 499**; + 597 = **9 096**; + 567 = **9 663**.

### 3.6 Deaths (data-estimated CFR, lagging cases)

Weekly deaths ÷ weekly new cases: 0.500 (wk31), 0.525 (32), 0.573 (33), 0.536 (34), 0.523 (35),
**0.471** (36), **0.497** (37 nowcast; 249/514 = 0.484 on the six observed days) — a rebound from the
week-36 trough, two-week mean (276+292)/(586+587) = 568/1 173 = **0.484**.
Cumulative CFR: 48.36% (08-30) → 48.25% (09-06) → **48.26%** (09-12); the fall of week 36 has stopped.
Provincial spread at the anchor: **Ituri 45.57%**, **North Kivu 61.94%**, **Haut-Uélé 41.22%**,
**Tshopo 35.71%**.
Week-37 provincial ratios (6 d): **Ituri 133/250 = 0.532**, **North Kivu 105/230 = 0.457**,
**Haut-Uélé 9/26 = 0.346** — a *reversal* of week 36 (Ituri 0.400, North Kivu 0.567) that is exactly
what the onset-to-death lag predicts: Ituri's week-36 cases are dying now while North Kivu's week-37
case surge has not yet converted.

**Path adopted: 0.505, 0.512, 0.510, 0.505.**
*Upward pressure:* North Kivu's +29.6% case week converts to deaths in weeks 38–39 at a province whose
cumulative lethality is **61.9%**; its isolation runs at **150%** with **49% of patients outside ETCs**,
no beds at Butembo or Katwa and ambulance calls refused; the unallocated Ituri treatment-centre death
block grew **366 (5 Sep) → 387 (7 Sep) → 408 (8 Sep)**, i.e. ~21/day against ~6/day in week 36;
**33.1%** of week-37 confirmations (170 of 514) were community deaths found by post-mortem swab; only
**40% (2 of 5)** of bodies intercepted at Ituri points of control and **50% (3 of 6)** nationally were
swabbed or secured on 12 September; 167 health-worker infections with 47 deaths.
*Downward pressure (why not back to 0.53):* the community share of confirmed deaths fell **76.0%
(wk36) → 170/249 = 68.3% (wk37)**; Ituri's swab coverage of death alerts improved to 65/96 (67.7%),
54/95 (56.8%), 56/82 (68.3%), 63/92 (68.5%) and safe-burial coverage to 74.7–80.5% (against 59–77 of
80–126 in week 36); Ituri's bed base grew 978 → 1 015 at only 46.9% occupancy; recoveries rose
1 548 → 1 671 (+123 in five days).
*Net:* 0.497 → 0.505, cresting at 0.512 as North Kivu's lagged deaths land, then easing to 0.505.

New deaths: 8-day +1 leg built two ways — (a) 685 × 0.505 = **346**; (b) component build 43 (the
09-13 Sunday nowcast) + 607 × 0.505 = 43 + 307 = **350**. Adopted **348** (implied leg ratio
348/685 = 0.508). Then 614 × 0.512 = **314**; 597 × 0.510 = **305**; 567 × 0.505 = **286**.

Cumulative **3 823, 4 137, 4 442, 4 728**; cumulative CFR 3 823/7 885 = **48.48%** →
4 137/8 499 = **48.68%** → 4 442/9 096 = **48.84%** → 4 728/9 663 = **48.93%** — increments **+0.22,
+0.20, +0.16, +0.09** points against the anchor's 48.26%, a gentle, decelerating rise driven entirely
by North Kivu's rising share of a mix whose provincial lethalities span 35.7–61.9%. §6's ascertainment
pair reproduces the anchor value exactly and the forward drift to the tenth of a point.

### 3.7 Intervals

Bands are placed on the cumulative **increment**, so every cumulative quantile is ≥ the anchor and
monotone in horizon. Relative to last round they are **essentially unchanged at +1/+2 and marginally
wider at +3/+4**, for three reasons specific to this round: (i) **W(0) is again a nowcast** — one of
seven days of week 37 is unreported and modelled; (ii) **the national total is now the difference of
two large, fast-moving components** (Ituri −18%, North Kivu +30%), so small errors in either leg
translate into large errors in the sum at longer horizons; (iii) **a seventh province opened** with a
single index case and no alert reporting, which is an open-ended upside tail. Offsetting (and the
reason the +1 band is not widened further): the WHO consolidation validated the previous two weeks
exactly, and all three internal reconciliations of §2.1 close to the unit.

Increment multipliers — cases 90%: [0.70, 1.34], [0.61, 1.50], [0.53, 1.64], [0.46, 1.77];
50%: [0.88, 1.13], [0.83, 1.19], [0.79, 1.24], [0.75, 1.30].
Worked example at +4, where the median cumulative case increment is **2 463**:
lo90 = 7 200 + 0.46 × 2 463 = 7 200 + 1 133 = **8 333**; lo50 = 7 200 + 0.75 × 2 463 = **9 047**;
hi50 = 7 200 + 1.30 × 2 463 = **10 402**; hi90 = 7 200 + 1.77 × 2 463 = **11 560**.

Weekly-new legs compound week-on-week ratio uncertainty (observed clean ratios 1.224, 1.069, 1.357,
1.233, 0.952, 1.072, 1.105, 0.880, 0.916, 1.136, **1.002**, plus the reported-basis extremes 1.82 and
0.64 produced by the July backfill): +4 weekly new cases **238–964**, i.e. sustained weekly ratios
from (238/587)^(1/4) = **0.799** to (964/587)^(1/4) = **1.132** — so both a burn-out to 41% of the
current level and a North-Kivu-driven rebound to 1.64× it sit inside the 90% band.
Death bands are **widened relative to cases** (90% at +4: [0.42, 1.84] against [0.46, 1.77]; 50%:
[0.71, 1.35] against [0.75, 1.30]) for the documented death-side backlog — **408** unallocated Ituri
treatment-centre deaths growing at ~21/day, only 40–50% of intercepted bodies swabbed, safe-burial
output short of alerts every day of the week, and North Kivu's lagged surge.
Implied cumulative CFR at matching quantile pairs: **+1** 48.3 / 48.4 / 48.5 / 48.6 / 48.7%;
**+4** lo90 4 001/8 333 = **48.0%**, lo50 48.3%, median 48.9%, hi50 49.7%, hi90 5 781/11 560 =
**50.0%** — in band at every horizon, bracketing the observed 48.26% and comfortably inside the
outbreak's provincial envelope (35.7–61.9%) and its known-outcome CFR (67.0%).
Implied weekly death:case at matching +4 quantiles: 0.458 / 0.483 / 0.504 / 0.516 / 0.534 — inside
the observed weekly range of 0.471–0.573 apart from the extreme lower leg, which corresponds to the
scenario in which Ituri's improving live-detection profile spreads to North Kivu.

## 4. Turning points (`forecasts/all/turning_points/2026-09-15.csv`)

**The current regime is a high plateau with a completed geographic handover** — Ituri declining
~18%/week, North Kivu growing ~30%/week, Haut-Uélé flat, the aggregate unchanged for two weeks
(586, 587) and flat for seven (geometric mean weekly ratio **1.0140**). Regimes are classified against
the *net* change at the endpoint of +k relative to now, W(0) = **587**, and by path shape:

* `continued_trend`: the present regime — **a high plateau near 530–645/week in which Ituri's decline
  and North Kivu's growth roughly offset** — still running at the endpoint: W(+k) within about ±10% of
  the current level (**[528, 646]**) *and* reached by a monotone-ish continuation of the present mixed
  dynamic (which is what the median path 607/610/593/563 describes).
* `reacceleration`: **W(+k) > 1.12 × 587 = 657** and rising at the endpoint — the scenario in which
  North Kivu's surge outruns Ituri's decline and carries the national curve to a new high.
* `peak_decline`: **W(+k) < 0.85 × 587 = 499** with ≥2 consecutive faster-declining weeks at the
  endpoint — North Kivu crests early and Ituri's −18%/week carries the aggregate down.
* `plateau`: net near-zero change reached by a **changed** dynamic — a path that moves materially away
  (beyond ±12%) and comes back, netting flat (the spec's "up-then-down → plateau"), or one in which
  both components genuinely stabilise. Distinguished from `continued_trend` by path shape, not by
  endpoint, which is what keeps the four regimes mutually exclusive when the current regime is itself
  flat.

**Current regime read.** Rt proxy **0.95–1.14**, centred on 1.00 and *narrower* than last round's
0.92–1.24; weekly new cases 563 → 516 → 586 → **587**; Ituri −18.3% on more testing and lower
positivity; North Kivu +29.6% at 24.4% positivity on fewer samples and 150% isolation saturation;
a seventh province; national isolation census at an outbreak high (923). Against that: seven flat
weeks, North Kivu's rings up to 63–93%, Ituri's expanding bed base at 47% occupancy, and points of
entry back to 100% functionality. So `continued_trend` is **modal at every horizon** but decays with
distance; `reacceleration` is the **largest change regime at +1 and +2** (the mechanism is documented
and running); `peak_decline` overtakes it at +4; `plateau` carries the hump-and-return mass.

**Artifact vs real turn.** Neither leg of the rotation is treated as a reporting artifact: all six
available days are present and reconcile exactly with the daily notified confirmations
(514 = 7 200 − 6 686), there were **zero** retrospective additions, the WHO consolidation reproduced
the series exactly, Ituri's fall came with *more* testing at *lower* yield and North Kivu's rise with
*fewer* tests at *higher* yield. The one unreported day (13 September) is a Sunday that sits **inside
the +1 leg** and is carried explicitly in that leg's median (73 cases) and in its width. The 408
unallocated deaths, South Kivu's no-data day, Sud Ubangi's alert silence and Haut-Uélé's collapsed
contact denominator are database/reporting events and do **not** raise `reacceleration`.

**Quantitative tie to §3.7** — probabilities read off the weekly-new quantile legs (the +1 leg
normalised to 7 days by ×7/8: lo90 407, lo50 527, median 599, hi50 683, hi90 816), then discounted for
the "sustained" / "rising at the endpoint" qualifiers:
* P(W(+1) > 657): legs (0.50, 599), (0.75, 683) ⇒ 0.50 − (58/84) × 0.25 = **0.327** → discounted to
  **0.22** (a rebound already in train needs less discount than reversing a trend, but one week cannot
  establish "rising at the endpoint") ✓
* P(W(+2) > 657): legs (0.50, 614), (0.75, 749) ⇒ 0.50 − (43/135) × 0.25 = **0.420** → **0.25** ✓
* P(W(+3) > 657): legs (0.50, 597), (0.75, 764) ⇒ 0.50 − (60/167) × 0.25 = **0.410** → **0.24** ✓
* P(W(+4) > 657): legs (0.50, 567), (0.75, 754) ⇒ 0.50 − (90/187) × 0.25 = **0.380** → **0.22** ✓
* P(W(+1) < 499): legs (0.05, 407), (0.25, 527) ⇒ 0.25 − (28/120) × 0.20 = **0.203** → discounted hard
  to **0.10**: one week cannot establish a new, steeper sustained regime ✓
* P(W(+2) < 499): legs (0.25, 491), (0.50, 614) ⇒ 0.25 + (8/123) × 0.25 = **0.266** → **0.16** ✓
* P(W(+3) < 499): legs (0.25, 442), (0.50, 597) ⇒ 0.25 + (57/155) × 0.25 = **0.342** → **0.22** ✓
* P(W(+4) < 499): legs (0.25, 391), (0.50, 567) ⇒ 0.25 + (108/176) × 0.25 = **0.403** → **0.27** ✓
* `plateau` takes the hump-and-return mass, **0.14 / 0.15 / 0.16 / 0.17**, rising with horizon because
  more time allows a material excursion and return, and modest in level because genuine arrival at
  stability requires both North Kivu's surge to halt *and* Ituri to stop declining.

**DRC cases:** continued_trend **0.54 / 0.44 / 0.38 / 0.34**; plateau **0.14 / 0.15 / 0.16 / 0.17**;
peak_decline **0.10 / 0.16 / 0.22 / 0.27**; reacceleration **0.22 / 0.25 / 0.24 / 0.22**
(each set sums to 1.00; any_substantial_change **0.46 / 0.56 / 0.62 / 0.66**).
Against last round (0.45 / 0.54 / 0.61 / 0.65) `any_substantial_change` is marginally *higher*, and
`reacceleration` rose 0.20 → **0.22** at +1 and 0.22 → **0.25** at +2: the median path now rises for
two legs and the North Kivu mechanism has been running for three consecutive weeks.

**DRC deaths** lag cases (onset-to-death interval, plus the 408 unallocated treatment-centre deaths
and the demonstrated retrospective death harmonisation), so every death `any_substantial_change` is
set strictly below the case value at the same horizon: **0.42 / 0.51 / 0.57 / 0.61** versus
0.46 / 0.56 / 0.62 / 0.66. Allocation: continued_trend **0.58 / 0.49 / 0.43 / 0.39**; plateau
**0.13 / 0.14 / 0.15 / 0.16**; peak_decline **0.09 / 0.14 / 0.20 / 0.25**; reacceleration
**0.20 / 0.23 / 0.22 / 0.20**. All values interior; the series are point-in-time and are not required
to be monotone (continued_trend falls, plateau and peak_decline rise, reacceleration crests at +2).

**Uganda has no rows.** With the outbreak `ended`, the last case on 21 June, zero contacts under
follow-up and 83 case-free days at the anchor, there is no regime to change; its re-introduction
hazard lives entirely in §5.

## 5. Spillover (`forecasts/all/spread/2026-09-15.csv`)

`source_countries = DRC`. Ten neighbours + `ANY_NEIGHBOUR`. WHO's rapid risk assessment as of
**6 September 2026** keeps the risk of further spread **very high within DRC and high for neighbouring
countries sharing land borders**, low elsewhere, citing "sustained transmission, continued geographic
expansion, high mortality, population mobility, insecurity and persistent response challenges", and
names **Uganda and South Sudan** as the corridors of "substantial risk" . Terminal (+4, 29 days)
importation probabilities and their drivers, all in-repo:

* **Uganda 0.330** (prior round 0.325). *Realized precedent:* 20 confirmed cases, **15 imported**,
  most recently a DRC–Uganda truck driver symptomatic 15 June. *Up this round:* **Mutwanga — the
  health zone containing the Kasindi–Bwera crossing — is now notifying to 12 September** (it was last
  active 31 August at the previous anchor), alongside **Beni (09-12), Butembo (09-12), Katwa (09-12),
  Mabalako (09-11), Lubero (09-11), Oicha (09-10)** and Kayna; North Kivu is at **its highest
  incidence of the outbreak** (263/week, 44.8% of the national total) with isolation at **150%** and
  49% of patients outside ETCs; **Tchomia (Kasenyi, Lake Albert) active to 12 September**, and on that
  day **five bodies were intercepted at Ituri points of control — three at Kasenyi and two in
  Mahagi — of which three passed with no swab document**, i.e. only 40% of intercepted bodies in the
  province were swabbed or secured; the epidemic is larger (7 200 vs 6 604). *Down this round,
  materially:* **all strategic points of entry were functional (100%) on 11 and 12 September** against
  **31.8% on 5 September**, with completeness 88.9–90.6% and 260 928–269 580 travellers/day at
  97.7–97.9% screened; Ituri's West Nile zones are quiet (Aru 28 Aug, Ariwara 17 Aug, Mahagi
  `silent` since 27 July, Aungba 20 Aug); Uganda's controls remain hardened (**3 525 persons tested
  for 20 cases = 0.57% positivity**, 831/831 contacts completed, 0 under follow-up, mobile
  laboratories at Bwera and Arua, the joint Kasenyi cross-border laboratory) and it holds a completed
  **repeat** readiness assessment.
  *Base rate:* 0 events in the **11.857 weeks** since 21 June (83 days) ⇒ Jeffreys posterior weekly
  hazard 0.5/(11.857 + 0.5) = 0.5/12.357 = **0.04046** ⇒ over 29 d = 4.143 weeks,
  1 − 0.95954^4.143 = 1 − exp(4.143 × ln 0.95954) = 1 − exp(−0.17114) = 1 − 0.84271 = **0.157**;
  lifted for the Kasindi-axis corridor now notifying daily, the unswabbed bodies at Kasenyi and
  Mahagi and the larger epidemic, trimmed hard for the restored point-of-entry network and Ugandan
  preparedness ⇒ **0.330** (a *small* net lift — the corridor got hotter but the border posture got
  much better).
  P(local | imported) = **0.40** (5 local infections followed 15 imports) ⇒ local **0.132**.
* **South Sudan 0.172** (prior 0.170). Haut-Uélé borders it and is flat (31 → 30) with six of 13 zones,
  Isiro and Pawa active to 11 September and Wamba to 10 September. Its measurement remains the worst
  in the country: contact follow-up **79.7% (9 Sep) → 76.1% (10 Sep) → 86.3% (11 Sep) → 70.7%
  (12 Sep, on a denominator that collapsed from 1 151 to 150 for "low completeness")**; point-of-entry
  reporting completeness **54.5%** with five crossings (Dusu, Apodo, Aungba, Gossamu, Doko) failing to
  report on 12 September for want of network; treatment centres at Pawa and Isiro lacking hygiene
  installations, space, water and electricity. WHO names South Sudan with Uganda as the two corridors
  of substantial risk. *Offsets:* completed repeat readiness assessment; ongoing regional deployment.
  Local **0.064**.
* **Central African Republic 0.098** (prior 0.086) — **lifted on the seventh province.** Bas Uélé
  borders CAR and **Ganga notified a case on 11 September** (Buta `silent` since 12 August), with the
  province still showing weak contact follow-up (**77.3% on 11 Sep, 83.4% on 12 Sep**), no compliant
  triage unit in any of its 20 hotspot facilities, and point-of-entry completeness of 55.5%. More
  importantly, **Sud Ubangi became the seventh affected province on 10 September**, and its
  north-western extremity faces CAR directly across the Ubangi. *Offsets:* completed repeat readiness
  assessment; ongoing regional deployment; host of the 14–15 August Bangui multi-country cross-border
  framework meeting. Local **0.036**.
* **Rwanda 0.090** (prior 0.082). Borders North Kivu, which is at its highest-ever incidence with
  15–16 of 34 zones, isolation at **150%**, household decontamination at **15.2%** and decontamination
  teams still absent from six health zones; **Lubero (11 Sep) and Kayna sit on the RN2 axis toward
  Goma**. Against that, the Rwanda-adjacent **Goma health zone remains `ended`** (last case 25 May),
  South Kivu remains `ended`, North Kivu's ring opening improved to 63–93%, and Rwanda holds a
  completed repeat readiness assessment. Local **0.033**.
* **Republic of the Congo 0.072** (prior 0.042) — **the largest proportional rise this round, and it
  is structural.** **Sud Ubangi is the RoC-facing province**: its first case, at **Bulu health zone on
  10 September**, was a 23-year-old man who had left South Kivu on 10 July and was found only at death
  by post-mortem swab, having **transited Kisangani** (a room of the REKAPI polyclinic in Kabondo,
  Tshopo, was decontaminated after his passage). Contact listing around him was still "under way" on
  11 September and **Sud Ubangi transmitted no alert data at all on 10 or 11 September**. In parallel
  the Tshopo/Kisangani riverine-urban hub is notifying again — **Bafwasende 2 and Mangobo 1 on
  12 September**, taking Tshopo to 28 cases in 7 of 23 zones — with 'Ebola business' rumours,
  11 contacts refusing follow-up at Matete (Mangobo), only 18 of 30 planned points of control
  activated, no safe blood and 1.1–2% of facilities compliant. The Congo River corridor from Kisangani
  and the Ubangi corridor from Gemena/Zongo both point at RoC. *Offsets:* repeat readiness assessment;
  Bangui attendance; IPC inputs packed for deployment in Tshopo on 11–12 September. Local **0.026**.
* **Burundi 0.046** (prior 0.046, held). Adjacent South Kivu is `ended` (last case 29 May) but its
  suspected-case load in isolation ran **18 of 25 beds (72.0%, 9 Sep), 16 (64.0%, 11 Sep), 17 (68.0%,
  12 Sep)** while the province **transmitted nothing at all for 10 September**; North Kivu's surge
  marginally raises the Bukavu-bound axis. Offsetting: **Burundi has now completed a repeat readiness
  assessment** (newly added in WHO's data-6-September list, alongside Angola, CAR, South Sudan,
  Tanzania, Kenya, RoC, Rwanda, Uganda and Zambia), and regional deployment continues there. The two
  moves cancel. Local **0.017**.
* **Kenya 0.032** (prior 0.031). No DRC land border; exposure via the Mombasa–Kampala corridor and air
  travel, and Uganda is case-free. Moves with the national epidemic (flat) and with Uganda's own
  importation risk (marginally up). Repeat readiness assessment completed; designated isolation units
  assessed with SOPs finalised. Local **0.011**.
* **Tanzania 0.023, Zambia 0.015, Angola 0.012** (prior 0.022 / 0.014 / 0.011). No affected zone
  adjacent (South Kivu `ended`; Sud Ubangi is far from all three); all three hold completed repeat
  readiness assessments. Local **0.008 / 0.005 / 0.004**.

Hazards are accumulated with weights **0.26 / 0.50 / 0.75 / 1.00** — days elapsed from the anchor
(8/15/22/29 → 0.276/0.517/0.759/1.000) shaded very slightly *backward* at +1 and +2, because the
border-adjacent component is still **rising rather than peaking**: North Kivu's prevalence and Sud
Ubangi's contact-listing exposure will be higher later in the window than they are now.

`ANY_NEIGHBOUR = 1 − Π(1 − pᵢ)`: imported **0.211 / 0.374 / 0.516 / 0.629**
(Σpᵢ = 0.231 / 0.446 / 0.669 / 0.890; max pᵢ = 0.086 / 0.165 / 0.248 / 0.330 — the bound
max ≤ ANY ≤ Σ holds at every horizon); local **0.084 / 0.159 / 0.229 / 0.295**
(Σpᵢ = 0.087 / 0.170 / 0.253 / 0.336; max pᵢ = 0.034 / 0.066 / 0.099 / 0.132).
Worked example at +4 imported: Π(1−pᵢ) = 0.670 × 0.828 × 0.902 × 0.910 × 0.928 × 0.954 × 0.968 ×
0.977 × 0.985 × 0.988 = 0.37103 ⇒ ANY = **0.62897 → 0.629**. Every series is non-decreasing,
local ≤ imported for each neighbour and for the aggregate, and all probabilities are interior
(minimum 0.001, maximum 0.629). Readiness-based dampening is **evidence-based** (Priority 1A/1B/2
tiers; **31 of 47 Member States with completed readiness assessments, 66%**; **ten of 11 high-priority
countries with completed repeat assessments at 6 September**; named regional deployments in Burundi,
CAR, DRC and South Sudan; the 14–15 August Bangui multi-country framework; the joint WHO–Africa CDC
Continental Incident Management Support Team in Kampala). The assumed *sensitivity of neighbour
detection*, which sets the local:imported ratio at **0.40 for Uganda and ≈0.36–0.37 elsewhere**, is
flagged as a **structural prior**; only Uganda's ratio is data-anchored (5 local infections followed
15 imports).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-09-15.csv`)

Signals triangulated for DRC at **2026-09-12**:

1. **Observed-vs-plausible CFR.** Reported 3 475/7 200 = **48.26%**. The provincial spread runs
   **35.71% (Tshopo)** and **41.22% (Haut-Uélé)** and **45.57% (Ituri — the best-ascertained
   province**: most decentralised laboratories, 1 015 beds at 46.9% occupancy, contact follow-up
   88.7–89.2% on 14 920 contacts, sample volume rising) to **61.94% (North Kivu**, isolation at 150%,
   49% of patients outside ETCs). Taking a true CFR ≈ **40%** and death ascertainment **0.70**: true
   deaths = 3 475/0.70 = **4 964**; true cases = 4 964/0.40 = **12 411**; case reporting rate =
   7 200/12 411 = **0.580**. At 0.67 / 38%: 5 187 / 13 650 ⇒ **0.527**. At 0.73 / 42%: 4 760 / 11 333
   ⇒ **0.635**. Central ≈ **0.53–0.64**, midpoint **0.58**.
2. **Case-side ascertainment improved on five measurable axes this week.** (a) Contact denominators
   expanded sharply: Ituri 13 401 → **14 920**, North Kivu 11 823 → **12 310**, national ≈23 630
   (9 Sep) → ≈27 816 (12 Sep), **+17.7%**, with national follow-up rising 84.4% → **88.0%**.
   (b) **North Kivu's ring opening — the mechanism by which contacts around a confirmed case are
   enumerated — jumped from 33.3–50.0% last week to 87.0% (9 Sep), 93.0% (10 Sep), 63.3% (11 Sep) and
   64.6% (12 Sep)** in the province that is now 45% of the epidemic. (c) **All strategic points of
   entry functional (100%)** on 11–12 September against 31.8% on 5 September, completeness 86–91%.
   (d) Diagnostic capacity expanded to **25 active laboratories, >3 180 samples/day**, with new
   capacity at **Lita**, and Ituri's own sample volume rose 5.8%. (e) **100% of validated suspected
   cases investigated** on every reported day (372 of 372 on 11 Sep).
3. **Death-side ascertainment also improved.** The community share of confirmed deaths fell
   **76.0% (wk36) → 170/249 = 68.3% (wk37)**; Ituri's swab coverage of death alerts ran 65/96 (67.7%),
   54/95 (56.8%), 56/82 (68.3%), **63/92 (68.5%)**, and safe-burial coverage 74.7–80.5%, both better
   than week 36's 52–65 swabs against 80–126 alerts with 42 then 30 bodies refused.
4. **But North Kivu — 45% of current incidence — remains visibly under-tested.** Its samples fell
   **620 → 586 (−5.5%)** on matched four-day windows while positives rose **102 → 143 (+40.2%)**,
   taking positivity to **24.40%** and, on 9–10 September, to **33.1% on 139 samples** and **31.6% on
   136**. A one-in-three positivity in a province with 61.9% case fatality and isolation at 150% of
   capacity is a definition of missed cases.
5. **Ituri's ring opening has not recovered**: **24 of 77 (31.2%), 25 of 83 (30.1%), 26 of 71
   (36.6%)** on 9–11 September — roughly 70% of case clusters with no ring opened, so the published
   contact-follow-up rate rests on a denominator that is itself a fraction of the true one.
6. **Community engagement in the epicentre is deteriorating fast**: community alerts notified in Ituri
   **394 of 450 expected (87.5%, 10 Sep) → 241 of 450 (53.5%, 11 Sep) → 174 of 450 (38.6%, 12 Sep)**,
   with only ~21% of targeted people engaged; family resistances to decontamination at Mambasa and to
   safe burial at Bambu, Komanda, Nizi, Mambasa and Rwampara; 19 refusals of isolation corroborated by
   WHO.
7. **A third of confirmations are still made post mortem.** **170 of week 37's 514 new confirmed cases
   (33.1%)** were community deaths confirmed by post-mortem swab (33.9% in week 36), and 103 of 329
   (31.3%) and 96 of 408 (23.5%) of national suspected-case validations on 7–8 September were made
   among deaths.
8. **Bodies are crossing control points unscreened.** On 12 September, of five bodies intercepted at
   Ituri points of control — three at **Kasenyi (Tchomia)** and two in **Mahagi** — three passed with
   no swab document: **40% swabbed or secured in Ituri, 50% (3 of 6) nationally**.
9. **Measured backlog, accelerating.** Confirmed Ituri treatment-centre deaths still "to be allocated"
   by health zone: 366 (5 Sep) → **387 (7 Sep) → 408 (8 Sep)**, i.e. **≈21/day** against ≈6/day in
   week 36.
10. **Whole provinces and zones still do not report.** South Kivu transmitted **nothing at all** for
    10 September; **Sud Ubangi transmitted no alert data at all on 10 and 11 September**; Haut-Uélé's
    contact denominator collapsed from 1 151 to **150** on 12 September; five Haut-Uélé crossings
    failed to report on 12 September; Bas-Uélé point-of-entry completeness 55.5%.
11. **The Sud Ubangi index case is the single clearest demonstration of missed chains**: a man who
    left South Kivu on **10 July** was confirmed only at death on **10 September**, ~1 500 km away,
    having transited Kisangani — an entirely unobserved travel and transmission history in a province
    with no alert reporting at all.
12. **Health-care-associated transmission is still growing**: WHO (data 6 Sep) **167 confirmed
    infections and 47 deaths among health workers**, up from 155/45 a fortnight earlier — a reservoir
    whose contacts are, by the ring arithmetic of signal 5, largely unenumerated.

⇒ **DRC cases reporting_rate 0.575** (50% 0.490–0.660; 90% 0.365–0.780) ⇒ underreporting_rate
**0.425** (0.340–0.510; 0.220–0.635) and factor **1.74** (1.52–2.04; 1.28–2.74).
A **marginal improvement** on last round's 0.565: signals 2 and 3 (contact denominators +17.7%, North
Kivu's ring opening 33% → 63–93%, points of entry 31.8% → 100%, 25 laboratories, 88.0% follow-up,
falling community-death share) outweigh signals 4–6 and 10–11 (North Kivu's 24.4% positivity on
falling volume, Ituri's 30–37% rings, collapsing community-alert notification, the seventh province's
silence). The CFR triangulation central is **0.58** and the median sits just below it.

**DRC deaths reporting_rate 0.700** (0.615–0.775; 0.485–0.870) ⇒ **0.300** (0.225–0.385;
0.130–0.515) and factor **1.43** (1.29–1.63; 1.15–2.06).
A marginal improvement on last round's 0.690, driven by signal 3 (community share 76.0% → 68.3%, swab
coverage 56.8–68.5%, safe burial 74.7–80.5%), held back by signals 8 and 9 (40–50% of intercepted
bodies swabbed; the unallocated block growing at 21/day).

Factor legs mirror correctly: 1/0.575 = 1.74 (median), 1/0.660 = **1.52** is the *lo50*,
1/0.490 = **2.04** the *hi50*, 1/0.780 = **1.28** the *lo90*, 1/0.365 = **2.74** the *hi90*; and for
deaths 1/0.700 = 1.43, 1/0.775 = 1.29, 1/0.615 = 1.63, 1/0.870 = 1.15, 1/0.485 = 2.06.

**Arithmetic closure.** Implied true CFR = (3 475/0.700)/(7 200/0.575) = 4 964.3/12 521.7 =
**39.65%** against the reported 48.264%; and 0.39646 × (0.700/0.575) = 0.39646 × 1.21739 =
**0.48264** — the reported CFR is exactly the true CFR times the death:case ascertainment ratio. Last
round the pair was 0.690/0.565 = 1.22124 with an implied true CFR of 39.37%; this round the
ascertainment ratio eases to **1.21739** while the reported CFR rises 48.08% → 48.26%, so the implied
true CFR rises **39.4% → 39.6%**. §3.6's forecast cumulative CFR of **48.93% at +4** requires the
ascertainment ratio to drift to 0.4893/0.3965 = **1.2340**, i.e. case ascertainment falling ~1.3%
relative to death ascertainment over four weeks — exactly the North Kivu mix effect of signal 4, and
the reason the forecast CFR path rises gently rather than staying flat.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast), so the "Uganda ≤ DRC"
constraint is vacuous. Had it applied it would have been **violated**: Uganda tested **3 525 persons
for 20 confirmed cases (0.57% positivity)**, completed **831/831** contact follow-ups and holds 0
contacts under follow-up, implying a reporting rate ≈ **0.90** — far *above* DRC's 0.575. Emitting no
Uganda row is therefore the coherent choice, not an omission.

## 7. Late reporting for the 2026-09-13 cohort (`forecasts/all/future_underreporting/2026-09-15.csv`)

Right-truncation for epidemiological week 37 (7–13 Sep) as seen on 15 September: **six of seven days
are present** — INSP N°116 (7 Sep) through **N°121 (12 Sep**, screened 2026-09-15) — and **2026-09-13
is entirely absent**: `screened_reports.json` contains no report of any source for that data date, the
newest INSP report being N°121 and the newest Africa CDC brief covering 8 September. What is
outstanding:

* **One wholly missing day, and it is a Sunday.** Sundays have run **11.4–14.0%** of the week's cases
  (mean over the four observed Sundays **12.4%**) and **12.6–18.5%** of its deaths (mean **15.0%**) —
  so day coverage alone accounts for a visible share of **0.876** for cases and **0.850** for deaths.
  Both are slightly *lower* than last round's 0.881/0.862 because the newly observed 6 September
  Sunday came in heavy (82 cases, 51 deaths).
* **Same-day laboratory truncation.** Each INSP report is a snapshot of the reporting day; results
  pending at publication attach later. WHO's standing finding of gaps in specimen transport and the
  timely return of results is unresolved, and INSP's ranked challenge on proximity laboratories
  (Rwampara, Fataki, Bambu-mine, Boga, Mambasa) is still open; only Lita has been added.
* **Provincial non-transmission inside the week.** **South Kivu transmitted nothing at all for
  10 September**; **Sud Ubangi transmitted no alert data at all on 10 and 11 September**;
  **Haut-Uélé's contact denominator collapsed from 1 151 to 150 on 12 September for "low
  completeness"**; five Haut-Uélé crossings failed to report on 12 September; Bas-Uélé's
  point-of-entry completeness stood at 55.5%.
* **No WHO weekly consolidation for week 37** — but, decisively, **there now is one for week 36**
  (AfroWHO weekly with data of **6 September**, screened 09-09), and **it reproduced the INSP series
  exactly** (§2.1 check 4: −5.3% cases and −9.9% deaths over 17 Aug – 6 Sep, matching 1 665/1 759 and
  848/941 computed from the daily file to the second decimal). The "two unconsolidated weeks" penalty
  that inflated last round's estimate is therefore **removed**, and the batch-revision channel that
  produced +272 cases in July is currently quiet.
* **Explicitly pending items:** **408 Ituri treatment-centre deaths still "to be allocated"** by
  health zone on 8 September (366 on 5 Sep, 387 on 7 Sep), accruing at ~21/day; **only 40% (2 of 5) of
  bodies intercepted at Ituri points of control and 50% (3 of 6) nationally swabbed or secured on
  12 September**; nine swab failures at Fataki and Mandima (12 Sep) and 14 bodies left unswabbed
  (10 Sep); safe-burial output short of death alerts every day (77/96, 71/95, 66/82, 74/92).
* **Retrospective additions remain ≈zero on the case side** (0 in weeks 35, 36 and 37; §2.1 checks 2–3
  close exactly) **and heavier on the death side** (the 408-death unallocated block).

⇒ visible share of the week's *eventual reported* total ≈ **0.85 for cases** (0.876 day coverage,
trimmed 3.0% for same-day laboratory truncation on 11–12 September, South Kivu's no-data day, Sud
Ubangi's silence and the absent week-37 consolidation — a *smaller* trim than last round's 4.7%,
because week 36 is now consolidated and the consolidation matched exactly) and ≈ **0.79 for deaths**
(0.850 day coverage, trimmed 7.1% — harder than the case side for the 408-death unallocated block
growing at 21/day, the unswabbed intercepted bodies and the heavier retrospective death tail).

**Cases.** Eventual reported share of truth = 0.575 (§6) ⇒ visible now = 0.85 × 0.575 = **0.489** ⇒
`unreported_this_week` = **0.511**. Recoverable within four weeks = 0.575 − 0.489 = **0.086**, arriving
strongly front-loaded because the dominant component is a single missing report day that the next INSP
bulletin fills mechanically: **0.056 / 0.018 / 0.008 / 0.003** (Σ = 0.085).
Residual **0.455 / 0.437 / 0.429 / 0.426**, against the permanent 0.425 of §6 — the 0.001 gap is
backfill expected after +4.
Identity: 0.056 + 0.018 + 0.008 + 0.003 + 0.426 = **0.511** ✓

**Deaths.** Eventual reported share = 0.700 ⇒ visible now = 0.79 × 0.700 = **0.553** ⇒
`unreported_this_week` = **0.447**. Recoverable = 0.700 − 0.553 = **0.147**, of which 0.146 within four
weeks: **0.085 / 0.035 / 0.017 / 0.009**; residual **0.362 / 0.327 / 0.310 / 0.301** against the
permanent 0.300 ✓
Identity: 0.085 + 0.035 + 0.017 + 0.009 + 0.301 = **0.447** ✓

`still_unreported_fraction` legs are built by subtracting the same cumulative median backfill path
(cases 0.056/0.074/0.082/0.085; deaths 0.085/0.120/0.137/0.146) from each leg of
`unreported_this_week`, so every leg is non-increasing and the ordering lo90 ≤ lo50 ≤ median ≤ hi50 ≤
hi90 is preserved at every horizon; all fractions lie in [0, 1] and the bands are wide (cases
`unreported_this_week` 90% **0.352–0.686**; deaths **0.291–0.630**).

The **fall** from last round's 0.525 to 0.511 for cases and 0.462 to 0.447 for deaths has two
components that partly offset: day coverage got slightly *worse* (0.881 → 0.876 cases, 0.862 → 0.850
deaths, because Sundays are running heavier than previously assumed), but the non-day trim halved
(4.7% → 3.0% for cases, 9.5% → 7.1% for deaths) because **week 36 is now WHO-consolidated and the
consolidation matched the INSP series exactly**, and the permanent reporting rates improved
(0.565 → 0.575, 0.690 → 0.700). Net: a modest fall in the recoverable delay.

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The medians are flat-to-cresting (weekly-equivalent ratios
   **1.034, 1.039, 1.010, 0.959** against the current 587, i.e. Rt ≈ 1.07 → 0.91), so
   `continued_trend` — defined as *this high plateau with a rotating geography persisting* — is
   **modal at every horizon** (0.54/0.44/0.38/0.34); `reacceleration` is the **largest change regime
   at +1 and +2** (0.22, 0.25), matching a median that still rises for two legs and a documented
   mechanism (North Kivu +29.6% at 24.4% positivity, 44.8% of national incidence, isolation at 150%);
   `peak_decline` overtakes it only at +4 (0.27), matching a median that has turned down by then; and
   `plateau` (0.14–0.17) carries the hump-and-return mass. The link is quantitative: `reacceleration`
   was read off the weekly-new upper legs (P(W(+2) > 657) ≈ 0.420, discounted to 0.25) and
   `peak_decline` off the lower legs (P(W(+4) < 499) ≈ 0.403, discounted to 0.27).
   **Changed:** the first component build extrapolated Ituri at −12%/week (the two-week geometric
   mean) and North Kivu at ×1.25, giving 578/565/547/524 — a *declining* path with
   `peak_decline` ≥ 0.20 at +2. Both legs were revised once (i) the matched-window laboratory
   arithmetic showed Ituri's decline is real but that its ring opening is only 30–37% and its
   community-alert notification collapsed to 38.6%, so a −12% slope over-claims detection stability;
   and (ii) North Kivu's isolation trajectory (115% → 150% in seven days, 49% of patients outside
   ETCs, no beds at Butembo or Katwa) showed a province still ahead of its response. The revised path
   crests instead of declining, and `reacceleration` was raised 0.20 → 0.22 at +1 accordingly.
2. **Numbers ↔ underreporting.** The case reporting rate improved marginally (0.565 → 0.575) and the
   death rate likewise (0.690 → 0.700), so the numbers bands are **not** widened at +1/+2 relative to
   last round; they are widened only at +3/+4, and for a different reason — the aggregate is now the
   difference of two large opposing provincial moves, plus a seventh province with an open-ended tail.
   The **death** bands remain wider than the case bands ([0.42, 1.84] vs [0.46, 1.77] at +4) because
   the death-side backlog is worse than the case-side one (408 unallocated deaths at 21/day; 40–50% of
   intercepted bodies swabbed). The forecast CFR path (48.48% → 48.93% cumulative, weekly ratio
   0.505–0.512) is the direct reported-CFR consequence of the 0.575 case / 0.700 death pair, whose
   implied true CFR is **39.65%**: 0.39646 × (0.700/0.575) = **0.48264** = the observed 48.264%
   exactly, and the +4 value requires the ascertainment ratio to drift only to 1.2340 — the North Kivu
   mix effect, documented in §6.
3. **Late reporting ↔ underreporting.** `still_unreported_+4` (cases **0.426**, deaths **0.301**) sits
   just above the permanent `underreporting_rate` (0.425, 0.300) — same order and ≥, as instructed.
   The recoverable backfill (0.086 cases, 0.147 deaths) is counted once, as delay, never as permanent
   undercount; the residual is constructed to converge on §6 by design. The *fall* from last round's
   0.525/0.462 is not a claim that the permanent undercount improved a lot — it moved only
   0.435 → 0.425 and 0.310 → 0.300 — but that **the delay channel narrowed when the WHO consolidation
   arrived and matched exactly**. The two deliverables therefore tell one story: *the batch-revision
   risk fell this week because a consolidation landed and validated the series; the permanent
   undercount improved slightly on contact denominators, rings and points of entry, and remains
   dominated by North Kivu's 24% test positivity.*
4. **Late reporting ↔ numbers.** The missing day is **2026-09-13**, which lies **inside the +1 leg**
   (09-13 → 09-20), not before the anchor. It is therefore handled explicitly and once: the +1 median
   is built as **73 (the nowcast 09-13 value) + 607 (week 38) + 5 (backfill) = 685** over 8 days, and
   the +1 90% multiplier is held at the wide **[0.70, 1.34]** rather than narrowed, because
   `unreported_this_week` remains high (0.511). W(0) = 587 is itself a nowcast for the same reason.
   Symmetrically, the week-37 **dip in Ituri** is read cautiously: the median assumes only −7% for
   week 38, not the observed −18.3%, precisely because one of Ituri's seven days is missing, its ring
   opening is 30–37% and its community-alert notification fell to 38.6% of expected — a decline
   measured on a surveillance base that is itself contracting in the community channel.
5. **Spillover ↔ the rest.** Same affected set, same anchor, same hotspot reads. The five deliverables
   agree on *where* the epidemic is going: **North Kivu at its highest-ever incidence and expanding
   along the Uganda-facing axis** (263/week, +29.6%, positivity 16.5% → 24.4% on fewer tests, 15–16 of
   34 zones, isolation 150%, Mutwanga on the Kasindi crossing notifying to 12 September), **Ituri
   declining but under-enumerated** (285/week, −18.3%, rings 30–37%, community alerts at 38.6% of
   expected), **Haut-Uélé flat and badly measured** (30/week, contact denominator collapsed to 150,
   point-of-entry completeness 54.5%), **Tshopo re-activating at Bafwasende and Mangobo**, and **a
   seventh province, Sud Ubangi, opened by an unobserved 1 500 km chain**. So Uganda is lifted
   0.325 → **0.330** (the surging corridor is the Uganda-facing one and bodies are crossing Kasenyi
   and Mahagi unswabbed, but points of entry returned to 100% functionality); **Republic of the Congo
   0.042 → 0.072** and **CAR 0.086 → 0.098** on Sud Ubangi and the re-activating Kisangani hub;
   Rwanda 0.082 → **0.090** on North Kivu, tempered by Goma's `ended` status; South Sudan 0.170 →
   **0.172**; Burundi held at **0.046** (South Kivu's rising suspected load offset by its new repeat
   readiness assessment); Kenya 0.031 → **0.032**. The hazard weights stay marginally **back-loaded
   (0.26/0.50/0.75/1.00)** for exactly the reason the numbers file crests rather than declines:
   border-province prevalence will be higher later in the window than it is now.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a neighbour,
   so its re-introduction risk is counted exactly once and the "Uganda ≤ DRC" reporting constraint
   cannot be violated (§6).
7. **Anchor, dates and the 8-day first leg propagated everywhere.** `anchor_date` = 2026-09-12 and
   `days_from_anchor` = **8/15/22/29** appear identically in `numbers`, `turning_points` and `spread`;
   `underreporting` and `future_underreporting` carry the same `anchor_date` without horizons;
   `horizon_date` = 2026-09-20 / 2026-09-27 / 2026-10-04 / **2026-10-11** is identical in all three
   files that carry it, and `horizon_week_ending` in `future_underreporting` uses the same four
   Sundays; `current_week_ending` = **2026-09-13**, which is *not* the anchor date and is *not* a
   horizon — it is the truncated cohort whose missing day sits inside the +1 leg. The nowcast
   W(0) = 587 / 292 of §3.1 is used identically in §3.5 (path construction), §4 (regime thresholds 657
   and 499), §6 (community-death and post-mortem shares) and §7 (truncation arithmetic).
8. **No pharmaceutical effect anywhere.** The PARTNERS platform trial is a **therapeutics** trial
   (MBP134, remdesivir) with **100 participants enrolled** against a 700–1 000 target and **no interim
   efficacy results reported to date** — 1.4% of the 7 200 cumulative cases; EBO-PEP (obeldesivir
   post-exposure prophylaxis) has **69 participants** against a 998 target with an interim analysis
   planned only at 50% recruitment. There is no licensed BDBV vaccine. Nothing in the median path, the
   regime probabilities, the spillover dampening or the underreporting nowcast is attributed to a
   product; the Ituri decline is attributed to non-pharmaceutical response performance (sample volume
   up 5.8% at lower yield, 88.7–89.2% contact follow-up on a denominator up 11%, an expanding bed base
   at 47% occupancy) and the North Kivu surge to non-pharmaceutical failure (household decontamination
   at 15.2%, isolation at 150% with 49% of patients outside treatment centres, no beds at Butembo or
   Katwa).

## 9. Self-check

* **Row counts:** numbers **16** (16/country, one country); turning_points **40** (40/country);
  spread **88** (8 × 10 neighbours + 8 `ANY_NEIGHBOUR`); underreporting **6** (6/country);
  future_underreporting **18** (18/country).
* **Headers** byte-identical to the prior round's for all five targets.
* **Interval ordering** lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 verified in all four interval-bearing
  files, at every row.
* **Numbers:** cumulative = anchor + running Σ new (7 200 + 685 + 614 + 597 + 567 = **9 663** ✓;
  3 475 + 348 + 314 + 305 + 286 = **4 728** ✓); every cumulative quantile ≥ the anchor 7 200 / 3 475
  and monotone in horizon at all five quantile levels (cases lo90 7 680 < 7 992 < 8 205 < 8 333;
  lo50 7 803 < 8 278 < 8 698 < 9 047; hi50 7 974 < 8 746 < 9 551 < 10 402; hi90 8 118 < 9 149 <
  10 309 < 11 560; deaths lo90 3 712 < 3 859 < 3 949 < 4 001; lo50 3 778 < 4 011 < 4 210 < 4 365;
  hi50 3 875 < 4 283 < 4 713 < 5 167; hi90 3 952 < 4 501 < 5 119 < 5 781); all values non-negative
  integers; implied cumulative CFR **48.0–50.0%** at matching quantile pairs, bracketing the observed
  48.26% and inside the outbreak's 35.7–61.9% provincial envelope; no median near zero, and the +4
  weekly-new lower 90% legs (238 cases, 109 deaths) are non-zero.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight country-metric-horizon cells (0.54+0.14+0.10+0.22 = 1.00; 0.44+0.15+0.16+0.25 = 1.00;
  0.38+0.16+0.22+0.24 = 1.00; 0.34+0.17+0.27+0.22 = 1.00; 0.58+0.13+0.09+0.20 = 1.00;
  0.49+0.14+0.14+0.23 = 1.00; 0.43+0.15+0.20+0.22 = 1.00; 0.39+0.16+0.25+0.20 = 1.00);
  `any_substantial_change` = 1 − `continued_trend` exactly at all eight cells; death change **<** case
  change at every horizon (0.42<0.46, 0.51<0.56, 0.57<0.62, 0.61<0.66); no 0.00 or 1.00; the series
  are point-in-time and non-monotone (continued_trend falls, plateau and peak_decline rise,
  reacceleration crests at +2).
* **Spillover:** non-decreasing across +1..+4 for all 22 series; local ≤ imported for every neighbour
  and for `ANY_NEIGHBOUR` at every horizon; `max pᵢ ≤ ANY ≤ Σ pᵢ` at all four horizons for both events
  (+4 imported 0.330 ≤ 0.629 ≤ 0.890; +4 local 0.132 ≤ 0.295 ≤ 0.336; +1 imported
  0.086 ≤ 0.211 ≤ 0.231; +1 local 0.034 ≤ 0.084 ≤ 0.087); all probabilities interior (0.001–0.629).
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile, with the legs correctly **mirrored** (1/0.780 = 1.28 is the
  *lo90* of the case factor, 1/0.365 = 2.74 the *hi90*; 1/0.870 = 1.15 and 1/0.485 = 2.06 for deaths);
  rates to 3 dp, factors to 2 dp; deaths ≥ cases on reporting_rate as required by the
  detection-at-death logic; Uganda emits no row and the reason is documented (its rate would be ≈0.90,
  above DRC's).
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly for
  both metrics (0.056+0.018+0.008+0.003+0.426 = 0.511; 0.085+0.035+0.017+0.009+0.301 = 0.447);
  `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} `late_report_+j` at every quantile;
  `still_unreported` non-increasing in every leg (cases 0.455 ≥ 0.437 ≥ 0.429 ≥ 0.426; deaths
  0.362 ≥ 0.327 ≥ 0.310 ≥ 0.301); all fractions in [0, 1]; `still_unreported_+4` ≥ the permanent
  `underreporting_rate` of §6 for both metrics.
* **Shared-frame columns identical across every CSV that carries them:** forecast_date **2026-09-15**,
  anchor_date **2026-09-12**, days_from_anchor **8 / 15 / 22 / 29**, horizon_date **2026-09-20 /
  2026-09-27 / 2026-10-04 / 2026-10-11**, current_week_ending **2026-09-13**.
* **Every figure above traces to one of the files listed in §1**; no repair of the daily file was
  needed this round and the five reconciliation checks of §2.1 (monotonicity, daily-notification sum,
  daily-death sum, WHO 21-day consolidation, published CFR) all close exactly; no external or
  remembered numbers are used anywhere.
