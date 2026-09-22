# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-09-22

One coherent pass covering reported case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting. Repository data only; no
internet, no code execution; every figure traces to a file listed in §1 and every parameter is derived
by hand with the arithmetic shown. `reasoning/2026-09-15_all-forecast.md` and
`forecasts/all/*/2026-09-15.csv` were read as a prior and are **scored** (§3.4), not copied.

**Headline this round — the curve has turned down, but the epicentre's laboratory has turned down with
it.** Week 37 closed at **572** confirmed cases against a 587 nowcast (−2.6% miss) and week 38 (14–20
Sep) nowcasts at **470** — a **−17.8%** week and the first clear break in eight weeks of plateau, with
the Rt proxy now **0.63–0.93** (centred 0.81) against 0.95–1.14 last round. The composition matters
more than the total. **North Kivu's surge has reversed and the reversal is real**: on matched Mon–Thu
windows its samples analysed rose **586 → 699 (+19.3%)** while positives fell **143 → 89 (−37.8%)** and
positivity **halved, 24.40% → 12.73%**, helped by a **Ugandan mobile laboratory activated at Butembo on
13 September**; its weekly count fell 242 → ≈137 (−43%). **Ituri is flat, but on a collapsing testing
base**: samples **1 223 → 749 (−38.8%)** with positivity up **14.15% → 22.70% (+60%)**, alongside
strikes over unpaid arrears at Ituri points of control and decontamination teams and "demotivation of
the response actors" listed daily from 16 to 19 September. Pooled, the two provinces holding 95% of
cases tested **20.0% less** and found **18.0% fewer** — positivity essentially unchanged
(17.47% → 17.89%). So the national fall is **part real turn, part measurement contraction**. WHO's
newly available consolidation (data **13 September**) frames it the same way: nationally cases −6.1%
and deaths −14.7% over 24 Aug – 13 Sep, **Ituri −25.0% / −29.9%**, Haut-Uélé −16.7%, while North Kivu
still shows **+76.1% cases (314 → 553)** over that window, "the outbreak remains uncontrolled and
increasingly heterogeneous". Central judgement: **a genuine but shallower decline than the printed
number** — median path 450 / 417 / 388 / 363 against the current 470, i.e. about −6%/week, not −18%.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-09-18**. Six new rows since last round: 09-13 **7 258 / 3 510** (recoveries 1 726, isolation 905), 09-14 **7 345 / 3 545** (1 753, 938), 09-15 **7 404 / 3 577** (1 776, 930), 09-16 **7 475 / 3 605** (1 798, 905), 09-17 **7 541 / 3 639**, 09-18 **7 614 / 3 676**. The Sunday 2026-09-13 that was *missing* last round is now present at **58 cases / 35 deaths** (the nowcast was 73 / 43). All three cumulative series strictly monotone throughout; **no repair needed**. Suspected-case columns stale (`latest_date 2026-08-04`), not used |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub confirmed-series `latest_date 2026-09-16`, `latest_value` **7 475 cases / 3 605 deaths / 1 798 recoveries / 905 isolation**. `insp_gap_fallbacks` supply **09-14** from INSP SitRep **N°123**, **09-17** from **N°126** (`SitRep_MVEBDB_126_17_09_2026.pdf`: 7 541 / 3 639) and **09-18** from **N°127** (`SitRep_MVEBDB_127_18_09_2026.pdf`: 7 614 / 3 676). N°126's `national_cumulative_recovered_cases: "7"` is the same parse artifact seen in N°121 and is correctly carried as **blank**, so recoveries are anchored at **1 798 (09-16)** |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 875-883, status **active**, last confirmed case **2026-09-19**) carrying the verbatim INSP **N°122–N°128** daily narrative — the source of the **09-19** day (58 national cases) that is not yet in the numeric CSV; **Uganda country record (l. 4009-4016, status `ended`, last confirmed case 2026-06-21)**; France (14055, `ended`) and Germany (16973, medevac) excluded as medevac-only. Province records: Ituri (1758-1765, 09-19), North Kivu (5402-5409, 09-19), Haut-Uélé (14989-14996, 09-19), Tshopo (15470-15477, 09-19), Bas Uélé (17681-17688, 09-15), South Kivu (8358-8365, `ended`, 05-29), **Sud Ubangi (18159-18166, first and last case 2026-09-10)**. Health-zone records on the Uganda/Rwanda-facing axis: **Butembo (5940-5947, 09-19)**, **Katwa (6518-6525, 09-19)**, **Beni (9866-9873, 09-19)**, **Lubero (17349-17356, 09-19)**, **Vuhovi (17441-17448, 09-19)**, **Musienene (13844-13851, 09-19)**, **Mabalako (17789-17796, 09-18)**, **Oicha (9072-9079, 09-18)**, **Mutwanga — the Kasindi–Bwera crossing zone — (17927-17934, 09-17)**, Kyondo (9413-9420, 09-16), Masereka (12704-12711, 09-16), Kayna (18116-18123, 09-04), **Goma (6696-6703, `ended`, 05-25)**; Lake Albert / West Nile: **Tchomia (12413-12420, 09-15)**, Aru (8919-8926, 08-28), Ariwara (15725-15732, `silent`, 08-17), **Mahagi (16149-16156, `ended`, 07-27)**, Aungba (10223-10229, `silent`, 08-20), Logo (11727-11734, 09-04); Haut-Uélé: **Pawa (16342-16349, 09-19)**, **Wamba (14491-14498, 09-19)**, Isiro (16783-16790, 09-14); Tshopo: **Makiso-Kisangani (15847-15853, 09-19)**, Bafwasende (17557-17564, 09-12); Bas Uélé: Ganga (17964-17971, 09-11), Buta (17718-17725, `silent`, 08-12); **Bulu (18202-18209, Sud Ubangi, 09-10)** |
| `data/spread-summaries/screened_reports.json` | Report inventory (l. 1232-1332): INSP dailies through data date **2026-09-19** (screened **2026-09-22**, i.e. today); **a new AfroWHO weekly with data of 2026-09-13, screened 2026-09-16** — so week 37 is now WHO-consolidated and only week 38 is not; Africa CDC briefs through **2026-09-13** (screened 09-18). **No report of any kind for data date 2026-09-20**, which is what makes week 38 right-truncated (§7) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → **2026-07-28**, flat at **20 since 2026-06-21**. **No new row this round** (89 case-free days at the anchor) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, **0 current admissions, 0 active contacts under follow-up**, 831 listed / 821 completed, 15 imported + 5 local, **3 525 persons tested**, 5 465 travellers screened |
| `data/context-summaries/context_summary.json` | **Epidemic-trajectory record (l. 20207: WHO data 13 September — the 21-day national and provincial comparisons, the seven-day moving average, INSP's key messages of 18 and 19 September)**; **surveillance-data-quality record (28133: daily alert volumes and verification rates through 19 September, WHO's week 7–13 September alert-cascade decline)**; data-provisionality record (4397, the unallocated Ituri treatment-centre death block through 408 on 8 September); **laboratory record (7970: 26 active laboratories, >4 700 samples/day, provincial positivity on 13 and 19 September)**; contact-follow-up record (5291, daily national/provincial rates and denominators through 19 September); North Kivu record (17900, WHO's +76.1% / +40.4% 21-day comparison and the 62.2% provincial CFR); mortality-composition record (22926, community deaths 207 → 193, facility deaths 69 → 91, community share 75.0% → 68.0%); isolation/bed records (12675, 24738: North Kivu's re-based occupancy 94.7–98.2% of 228 standards-compliant beds and Ituri's 42.4–43.3% of 1 015); IPC/ring records (2199 Ituri, 16957 North Kivu, 17895 Haut-Uélé); safe-burial/swab records (13234, 14442, 24879); points-of-entry records (6000, 15733, 23600 Haut-Uélé, 22460); community-engagement records (18143 Ituri, 18605 North Kivu); Ituri risk-communication / unpaid-arrears record (11421); strike record (15081); health-worker record (557, **167 infections / 47 deaths**, WHO data 13 Sep, unchanged); regional-readiness and priority-recategorisation record (6293); risk-assessment record (10466, WHO 13 Sep); psychosocial/surveillance-coverage record (22051); Tshopo record (24108); Bas Uélé record (20560); referral/ambulance record (11373) |
| `data/npi-summaries/npi_summary.json` | **Provincial laboratory record (l. 3226: daily Ituri / North Kivu / Haut-Uélé / Tshopo / Bas-Uélé samples analysed and positives for 13–19 September)** — the decisive artifact-separation evidence; alert record (753, through 19 Sep); contact-tracing record (1690, through 19 Sep); safe-burial record (2488, through 19 Sep); isolation record (5345, through 18 Sep); ring/decontamination records (8030, 12413); Ituri community-engagement record (9366, daily notified community alerts 14–19 Sep); psychosocial record (18933); Haut-Uélé IPC record (17895); case-management record (4292, 49 treatment centres / 1 390 active beds at 13 Sep) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial record (4441): **MBP134 + remdesivir therapeutics**, no efficacy result reported; EBO-PEP record (4688): obeldesivir post-exposure prophylaxis, **69 participants**; vaccine-development record (5777): **no licensed BDBV vaccine anywhere** — ChAdOx1 BDBV Phase I in the United Kingdom (first participant 24 July 2026) and mRNA-1469 Phase I in Canada (4 August 2026), and WHO's explicit guidance that **licensed ERVEBO should not be used programmatically for Bundibugyo virus disease** because cross-protection is not established; vaccination-pillar record (6724, 6727): compassionate ERVEBO vaccination of frontline personnel — launch at the Grand Laboratoire of Bunia **19 September 2026** with MSF support, 987 PPL vaccinated in Bas-Uélé to date, 300 doses acquired for Sud Ubangi |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-09-15.csv`, `reasoning/2026-09-15_all-forecast.md` | Prior round: schema, row structure, and calibration scoring in §3.4 |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-09-22** (run context; no clock available). A **Tuesday**: 2026-09-06 is a
  Sunday on the verified frame, +7 = **09-13 Sun**, +7 = **09-20 Sun**, 09-21 Mon, **09-22 Tue** ✓.
* **Affected set = {DRC} only.** Uganda has no active or ongoing transmission and no
  contained-but-not-closed chain: country record `status: ended`, last confirmed case **2026-06-21**,
  outbreak declared over by the Ministry of Health on 28 July 2026, **0 active contacts under
  follow-up** with 831 of 831 identified contacts having completed 21-day follow-up, and the Uganda
  CSVs unchanged since 28 July (**89 case-free days at the anchor**: 9 days of June + 31 July +
  31 August + 18 September). Uganda's risk is therefore carried in exactly one place — `spread`, as the
  **highest-probability neighbour** (§5). France (`ended`, imported responder) and Germany (medevacked
  aid worker) stay excluded as medevac-only. If a Ugandan re-introduction is confirmed later, Uganda
  moves into the affected set and out of the neighbour set in the same pass.
* `anchor_date` = **2026-09-18**; DRC anchor **7 614 cumulative confirmed cases, 3 676 confirmed
  deaths** (crude CFR 3 676/7 614 = **48.280%**; WHO/INSP state 48.4% for 13 September, and
  3 510/7 258 = **48.360%** ✓). Recoveries **1 798 (09-16)** ⇒ known-outcome CFR on matched dates
  3 605/(3 605 + 1 798) = 3 605/5 403 = **66.72%**. Provincial CFRs at 13 September (WHO):
  **Ituri 45.6%**, **North Kivu 62.2%**, national 48.4%.
  *Why 09-18 and not 09-19:* INSP **N°128** (data 2026-09-19, screened today) is present in the
  qualitative summaries and gives **58 national cases** and **13 community + 10 intra-CTE = 23 deaths**,
  implying 7 672 / 3 699 — but the authoritative *numeric* processed series ends at 09-18. The anchor
  is therefore the last row of `DRC_numerical_data_daily.csv`, and the 09-19 day is carried explicitly
  **inside the +1 leg** (§3.5) and inside the week-38 nowcast (§3.1). Same convention as every prior
  round.
* **The anchor is a Friday**, so the `+1` leg spans **9 days** (09-19 → 09-27) and the remaining three
  legs 7 days each: 9 + 7 + 7 + 7 = **30** ✓.
* Reporting week ends **Sunday**, re-verified: the AfroWHO weekly series runs 05-24, 05-31, 06-07,
  06-14, 06-21, 06-28, 07-05, 07-12, 07-19, 07-26, 08-02, 08-09, 08-16, 08-23, 09-06, **09-13** — all
  Sundays.
* Horizons = the next four Sunday week-endings **on/after** 2026-09-22, `days_from_anchor` counted from
  09-18: **+1 2026-09-27 (9 d), +2 2026-10-04 (16 d), +3 2026-10-11 (23 d), +4 2026-10-18 (30 d)**.
  `+0` = `anchor_date`, so cumulative = anchor + running sum of the "new" legs. 2026-09-20 is a Sunday
  **before** the forecast date and therefore is not a horizon; its (unreported) day sits **inside the
  +1 leg**.
* `current_week_ending` = **2026-09-20** (epidemiological week 38, 14–20 Sep) — the most recent
  completed reporting week. It is covered by INSP **N°123 (14 Sep) through N°128 (19 Sep)**, i.e.
  **six of seven days**; **there is no report of any kind for data date 20 September** in
  `screened_reports.json`, so the cohort is right-truncated by exactly one day (§7).
* Neighbour set (10) = the mandated 9 + Uganda (Uganda re-enters because the affected set is DRC
  alone): **Uganda, South Sudan, Central African Republic, Republic of the Congo, Rwanda, Burundi,
  Kenya, Tanzania, Zambia, Angola**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data quality this round — five reconciliation checks, all exact

1. **Monotonicity.** Cases 7 200 → 7 258 → 7 345 → 7 404 → 7 475 → 7 541 → 7 614; deaths
   3 475 → 3 510 → 3 545 → 3 577 → 3 605 → 3 639 → 3 676. Strictly increasing ✓
2. **Daily notified confirmations reconcile exactly.** From INSP N°122–N°127 via `spread_summary.json`:
   **58, 87, 59, 71, 66, 73 = 414** = 7 614 − 7 200 ✓ — i.e. **zero retrospective case additions**, the
   fourth consecutive week with none. Adding N°128 (58 on 09-19) gives 7 672.
3. **Daily confirmed deaths reconcile exactly.** Each day's total = community deaths confirmed by
   post-mortem swab + confirmed intra-CTE deaths: 23+12 = **35** (09-13), 26+9 = **35**, 16+16 = **32**,
   18+10 = **28**, 16+18 = **34**, 25+12 = **37** (09-18); Σ = **201** = 3 676 − 3 475 ✓. N°128 gives
   13+10 = **23** for 09-19.
4. **The WHO consolidation reproduces the INSP series exactly, for the third time running.** WHO (data
   13 Sep) reports the 21 days 24 Aug – 13 Sep against the preceding 21 days as **cases −6.1%, deaths
   −14.7%**. From the daily file: cases (7 258 − 5 584)/(5 584 − 3 802) = 1 674/1 782 = 0.93940 ⇒
   **−6.06%** ✓; deaths (3 510 − 2 680)/(2 680 − 1 707) = 830/973 = 0.85303 ⇒ **−14.70%** ✓. **No batch
   revision at the most recent consolidation.**
5. **Published CFR pins the pair.** 3 510/7 258 = **48.360%** = the stated 48.4% for 13 September ✓;
   3 676/7 614 = **48.280%** at the anchor.
6. **Cross-check on the death composition.** WHO's week 7–13 September decomposition (193 community +
   91 facility deaths) sums to **284** = the week-37 death total computed from the daily file
   (3 510 − 3 226) ✓ — an independent confirmation that the daily series and the weekly consolidation
   are the same object.

## 3. Numbers (`forecasts/all/numbers/2026-09-22.csv`)

### 3.1 Weekly (Sunday) series

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 08-02 | 31 | 3 802 | 1 707 | 540 | 270 | 0.500 |
| 08-09 | 32 | 4 381 | 2 011 | 579 | 304 | 0.525 |
| 08-16 | 33 | 5 021 | 2 378 | 640 | 367 | 0.573 |
| 08-23 | 34 | 5 584 | 2 680 | 563 | 302 | 0.536 |
| 08-30 | 35 | 6 100 | 2 950 | 516 | 270 | 0.523 |
| 09-06 | 36 | 6 686 | 3 226 | 586 | 276 | 0.471 |
| **09-13** | **37** | **7 258** | **3 510** | **572** | **284** | **0.497** |
| **09-20** | **38** | (7 672 at 09-19) | (3 699 at 09-19) | **414 in 6 d ⇒ ≈470** | **189 in 6 d ⇒ ≈221** | **≈0.470** |

**Week 38 nowcast.** Six observed days (09-14 → 09-19, Mon–Sat) give **414** cases at 69.0/day and
**189** deaths at 31.5/day. The missing day is a **Sunday**. Sunday/(Mon–Sat) case ratios over weeks
33–37: 76/564 = 0.1348, 70/493 = 0.1420, 59/457 = 0.1291, 82/504 = 0.1627, **58/514 = 0.1128**; mean
**0.13628** ⇒ 09-20 ≈ 0.13628 × 414 = **56** and week 38 ≈ **470**. Cross-check on the Sunday *share of
the week*: 76/640 = 0.11875, 70/563 = 0.12433, 59/516 = 0.11434, 82/586 = 0.13993, 58/572 = 0.10140;
mean **0.11975** ⇒ 414/0.88025 = **470.3** ✓. For deaths the Sunday/(Mon–Sat) ratios are 53/314 =
0.1688, 38/264 = 0.1439, 39/231 = 0.1688, 51/225 = 0.2267, **35/249 = 0.1406**; mean **0.16976** ⇒
09-20 ≈ **32** and week 38 ≈ **221**; the share method gives 189/0.85548 = 220.9 ✓. Weekly death:case
221/470 = **0.470**.

**Provincial decomposition of the two most recent weeks** (from the daily province splits in N°122–N°128):

| Province | wk 36 | wk 37 | wk 38 (6 d) | wk 38 (7-d nowcast) | wk37→38 |
|---|---|---|---|---|---|
| Ituri | 349 | **294** (250 + 44 on 09-13) | **254** (57+35+41+37+46+38) | 288 | **−2.0%** |
| North Kivu | 203 | **242** (230 + 12) | **121** (21+21+27+20+18+14) | 137 | **−43.4%** |
| Haut-Uélé | 31 | **26** (26 + 0) | **26** (9+0+2+4+6+5) | 30 | **+15.4%** |
| Tshopo + Bas Uélé + Sud Ubangi | 3 | **10** (8 + 2) | **13** | 15 | +50% |
| **Total** | **586** | **572** | **414** | **470** | **−17.8%** |

Daily sums close exactly: 09-14 Ituri 57 + NK 21 + HU 9 = **87** ✓; 09-16 41+27+2+1 = **71** ✓;
09-17 37+20+4+5 = **66** ✓; 09-18 46+18+6+3 = **73** ✓; 09-19 38+14+5+1 = **58** ✓; 09-15 and 09-13 each
leave 2 cases in Bas Uélé / Sud Ubangi. Week-37 components 294+242+26+10 = **572** ✓.
**North Kivu's share of the national weekly total: 34.6% (wk36) → 42.3% (wk37) → 29.1% (wk38).**

### 3.2 Artifact separation — one leg of the fall is real, the other is measurement

**The decisive evidence is again the provincial laboratory series** (`npi_summary.json` l. 3226,
corroborated by `context_summary.json` l. 7970). Matched **Mon–Thu** windows for the two provinces that
hold 7 305 of the 7 614 cumulative cases (**95.9%**):

* **Week 37, 7–10 Sep**: Ituri 279+338+312+294 = **1 223 samples**, 41+55+47+30 = **173 positives**
  (**14.15%**). North Kivu 174+137+139+136 = **586 samples**, 27+27+46+43 = **143 positives**
  (**24.40%**).
* **Week 38, 14–17 Sep**: Ituri 203+177+204+165 = **749 samples**, 57+35+41+37 = **170 positives**
  (**22.70%**). North Kivu 151+160+217+171 = **699 samples**, 21+21+27+20 = **89 positives**
  (**12.73%**).

So **North Kivu tested 19.3% more and found 37.8% fewer, at a 47.8% lower yield** — the textbook
signature of a genuine decline. **Ituri tested 38.8% less and found 1.7% fewer, at a 60.4% higher
yield** — the textbook signature of a contracting measurement base, not of a decline. Pooled, the two
provinces tested **1 809 → 1 448 (−20.0%)** and found **316 → 259 (−18.0%)**, with positivity almost
unchanged (**17.47% → 17.89%**): at the national level the fall in confirmations is very nearly
proportional to the fall in samples analysed. Every daily positive count matches the day's notified
confirmations exactly (Ituri 46 = its 46 cases on 18 Sep; North Kivu 14 = 14 on 19 Sep), so the two
series are the same object measured two ways. Full-week Ituri volume: 203, 177, 204, 165, 200, 151 =
**1 100 samples, 254 positives, 23.09%** against ~300/day the previous week.

**Why Ituri's laboratory throughput fell.** Not capacity — WHO (data 13 Sep) records **26 active
laboratories (ten open RT-PCR, 16 RadiOne near-point-of-care) with combined capacity above 4 700
samples/day**, up from 25 labs / 3 180 a week earlier, with new capacity at Butembo. The binding
constraints are in the field: a **strike over the non-payment of the providers of three Ituri points of
control** (13–15 Sep), a **strike of the Nizi decontamination teams** (14 Sep), and "**demotivation of
Ituri's response actors linked to unpaid arrears**" together with "**a weak upward reporting of data in
several health zones**" listed among the province's challenges on 16, 17, 18 **and** 19 September;
Ituri's notified community alerts swung **96 (14 Sep), 239, 227, 139, 217, 398 (19 Sep)** against a
~450/day denominator; its community-engagement reporting covered only **8 of 28 health zones (29%)** on
17 September, 11 of 28 (39%) on 18 September and 13 of 28 (46.4%) on 19 September; its surveillance
coverage reached **21 of 153 confirmed cases under follow-up (13.7%)** on 19 September.

**Corroboration that North Kivu's decline is real.**
* A **Ugandan mobile laboratory was activated in Butembo health zone (13 September)** — more testing,
  not less, behind the falling positivity.
* Isolation was **re-based, not emptied**: the province's standards-compliant structures ran
  **94.7% (15 Sep), 96.9% (16), 95.2% (17), 98.2% (18), 95.6% (19)** of 228 beds, against a headline
  145.6–150.0% a week earlier — but the *total* census rose 332 (13 Sep) → **403 (17 Sep)** → 392 → 376,
  i.e. **more suspects isolated while fewer tested positive**, which is what a genuine decline with
  improving ascertainment looks like. Still, **40–45% of its patients are cared for outside
  standards-compliant structures** and **no bed at all is available at Butembo or Katwa**.
* **Ring opening improved**: 65.9% (13 Sep), 55.6% (15), 81.8% (16), 65.9% (17), 77.5% (18).
* **Body swabbing near-complete**: 60 of 61 (98.4%) on 17 September, 42 of 44 (95.5%) on 18 September.
* IPC/WASH scorecards on 19 September: **93.7% at the Katwa treatment centre**, 84.9% at Matanda, 83%
  at the coordination unit — against a mean of 17.6% in the province's twelve 18-September assessments,
  so the improvement is concentrated in the treatment structures.

**Countervailing (why the median declines only ~6%/week, not 18%).**
* The pooled positivity is **flat** (§3.2 first paragraph): 82% of the measured national fall can be
  accounted for by the 20% fall in samples analysed.
* **Ituri is 77.1–77.3% of cumulative cases** (INSP key messages, 18–19 Sep) and its reported count is
  held up only by a 60% rise in positivity; a partial recovery of its sample volume mechanically lifts
  reported counts.
* **Haut-Uélé turned up**, 26 → 30, with Isiro, Pawa and Wamba all notifying to 14–19 September and its
  own laboratory volume rising from 9 samples (13 Sep) to 45, 13, 16, 21, 34, 19 at 12.5–26.3%
  positivity; all six to twelve expected rings opened (100% on 16 and 18 Sep).
* **Tshopo is rebounding**: Makiso-Kisangani notifying to 19 September at 14.3–50% positivity on 4–17
  samples, an **escaped confirmed case still at home** on 13–16 September, **no safe blood**, only
  **2.2% of health facilities with an IPC score above 80%**, IPC-kit coverage falling **47.3% → 37.6%**,
  and a broken incinerator at the Makiso-Kisangani general referral hospital.
* **Bas Uélé is still searching for contacts never seen at day 35 (Buta) and day 23 (Ganga, Poko,
  Viadana)** and has neither a treatment centre nor an ambulance.
* **Sud Ubangi reported two community deaths on 18 September whose samples were sent to the INRB with
  results still awaited**, and it transmitted no alert data at all on 14, 16 and 19 September.
* **The alert cascade degraded**: WHO (7–13 Sep) records verification down **89.4% → 82.9%**,
  investigation of validated suspected cases **100% → 95.6%**, and isolation within 24 h **53.2% →
  50.4%** — "gaps along the alert-management cascade"; daily verification since ran 77.5%, 75.8%,
  86.5%, 88.9%, 78.1%, 88.9%, and investigation coverage fell below 100% for the first time on
  19 September (417 of 427, 97.7%).
* **WHO's newest assessment is explicitly non-benign**: "the outbreak remains uncontrolled and
  increasingly heterogeneous"; the national decline "masks a pronounced geographic redistribution";
  North Kivu over the 21 days to 13 September was still **+76.1% in cases (314 → 553)** and **+40.4% in
  deaths (213 → 299)**.

**Countervailing the other way (why the median does decline).**
* WHO's independent 21-day consolidation has **Ituri at −25.0% cases and −29.9% deaths** (24 Aug –
  13 Sep) — a decline established *before* the laboratory contraction, and measured on the
  consolidated database rather than on daily sample counts.
* **Haut-Uélé −16.7%** over the same window.
* North Kivu's positivity halving on rising volume is the single cleanest signal in the dataset.
* National isolation census flat-to-falling: 905 (13 Sep), 938, 930, 905, then ≈910, ≈890, ≈880 built
  from the provincial splits; Ituri's occupancy fell **46.5% (13 Sep) → 42.4% (17 Sep) → 43.3%
  (19 Sep)** of 1 015 beds.
* Recoveries rose **1 563 (6 Sep) → 1 726 (13 Sep) → 1 798 (16 Sep)**.
* Health-worker infections **held at 167 / 47 deaths** (WHO, data 13 Sep) — the first week with no
  increase.
* Points of entry **100% functional on 17, 18 and 19 September** with completeness 92.1–96.2% and
  265 594–281 145 travellers/day at 96.6–97.8% screened.

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **470** (week-38 nowcast):
* 1-week: 470/572 = **0.82168/week** → r = ln(0.82168)/7 = (−0.196405)/7 = **−0.0280579/day**; halving
  time 0.6931/0.0280579 = **24.7 d**.
* 2-week (against week 36's 586): (470/586)^(1/2) = (0.802048)^0.5 = **0.895572/week** →
  r = (−0.110294)/7 = **−0.0157563/day**.
* 3-week (against week 35's 516): (470/516)^(1/3) = (0.910853)^(1/3) = **0.969360/week** →
  r = (−0.031119)/7 = **−0.0044456/day**.
* 4-week (against week 34's 563): (470/563)^(1/4) = (0.834813)^(1/4) = **0.955872/week** →
  r = (−0.045131)/7 = **−0.0064473/day**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ shape k = (15/9)² =
  2.7778, scale θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = −0.0280579 → (1 − 0.151513)^2.7778 = exp(2.7778 × (−0.164301)) = exp(−0.456393) = **0.63**
  * r = −0.0157563 → (1 − 0.085084)^2.7778 = exp(2.7778 × (−0.088911)) = exp(−0.246975) = **0.78**
  * r = −0.0044456 → (1 − 0.024006)^2.7778 = exp(−0.067495) = **0.93**
  * r = −0.0064473 → (1 − 0.034815)^2.7778 = exp(−0.098431) = **0.91**
  **Rt proxy 0.63–0.93, centred on 0.81** against 0.95–1.14 last round. The plateau has broken
  downwards on the reported basis; §3.2 is the reason the median path does not take the 0.63 leg
  literally.

### 3.4 Scoring the prior round

`forecasts/all/numbers/2026-09-15.csv` gave, for the 12 Sep → 20 Sep (+1, 8 days) leg: cases new median
**685** (50% 602–781; 90% 465–932), cumulative **7 885** (7 803–7 974; 7 680–8 118); deaths new **348**
(50% 305–397; 90% 224–476 — leg widths as filed), cumulative **3 823** (3 778–3 875; 3 712–3 952).

Realised (with the week-38 Sunday nowcast): the 8 days 09-13 → 09-20 carried 58 + 414 − 58 … more
directly, cumulative at 09-20 ≈ 7 672 + 56 = **7 728** cases and 3 699 + 32 = **3 731** deaths, i.e. new
cases **528** and new deaths **256** over the leg.

* **Cases landed 22.9% below the median and below the 50% band** (528 vs median 685, lo50 602), but
  **inside the 90% band** (lo90 465). Cumulative 7 728 vs median 7 885, lo50 7 803, lo90 7 680 — just
  inside the 90% leg.
* **Deaths landed 26.4% below the median**, likewise inside the 90% band (256 vs lo90 224; cumulative
  3 731 vs lo90 3 712).
* Week 37 itself: nowcast 587 cases / 292 deaths, realised **572 / 284** — a **−2.6% / −2.7%** miss, the
  best nowcast of the series. The Sunday 09-13 came in at **58 / 35** against the modelled 73 / 43, i.e.
  Sundays reverted to the lighter historical share after the heavy 6 September.
* The miss was **entirely in the forward projection, not the nowcast**: last round assumed North Kivu
  ×1.15 to ≈302 in week 38; it realised ≈137. That single component accounts for 165 of the 157-case
  shortfall.

Three consequences carried into this round: (i) the Sunday multiplier is re-estimated on all five
observed Sundays (12.0% of cases, 14.5% of deaths), which is why W(0) = 470 rather than 486 on the
naive Mon–Fri extrapolation; (ii) **no province is extrapolated at more than ±15%/week** — the
asymmetric failure mode last round was trusting one province's momentum; (iii) the **death:case ratio
is lowered** from 0.505–0.512 to 0.480–0.487, because the realised leg ratio was 256/528 = **0.485**.

### 3.5 Central path — component model

The `+1` leg is **9 days** = 09-19 (**observed, 58 cases**) + the unreported Sunday 2026-09-20 (nowcast
**56**) + week 39 (09-21 → 09-27). Legs `+2`..`+4` are weeks 40, 41, 42.

| Component | wk37 | wk38 (nc) | wk39 | wk40 | wk41 | wk42 |
|---|---|---|---|---|---|---|
| Ituri | 294 | **288** | 288 (×1.00) | 272 (×0.944) | 256 (×0.941) | 241 (×0.941) |
| North Kivu | 242 | **137** | 116 (×0.85) | 99 (×0.85) | 87 (×0.88) | 78 (×0.90) |
| Haut-Uélé | 26 | **30** | 30 (×1.00) | 29 | 28 | 27 |
| Tshopo + Bas Uélé + Sud Ubangi | 10 | **15** | 16 | 17 | 17 | 17 |
| **Total** | **572** | **470** | **450** | **417** | **388** | **363** |

Multiplier justification.
**Ituri held flat then declining ~6%/week.** The underlying decline is well measured — WHO puts it at
**−25.0% over 21 days = −9.1%/week** ((0.75)^(1/3) = 0.9086), and the two-week geometric mean from the
daily file is (288/349)^(1/2) = (0.82521)^0.5 = **0.90841 ⇒ −9.2%/week**, an almost exact match. It is
*not* carried at −9%/week in week 39 because the province's reported count now rests on **39% less
testing at 60% higher positivity**: any partial recovery of sample volume converts directly into
reported cases. Week 39 is therefore set flat (the decline and the testing rebound cancel), and −6%/week
thereafter. Ituri's death alerts rose **68 (13 Sep) → 104 (18 Sep) → 99 (19 Sep)** while confirmations
stayed flat, which argues the underlying level is at or above the printed one.
**North Kivu declining ~12–15%/week, not 43%.** The −43.4% week is real in direction (19.3% more
samples, positivity 24.40% → 12.73%, rings 66–82%, swabbing 95.5–98.4%, a Ugandan mobile laboratory at
Butembo) but is a single week after three rising ones, and the province still runs its compliant beds at
**95–98% with no bed at Butembo or Katwa, 40–45% of patients outside compliant structures**, household
decontamination at only **22.4–33.3%**, decontamination teams still absent from Biena, Masereka,
Kyondo, Mabalako and Vuhovi, and contact follow-up between **69.2% (13 Sep) and 86.9%** on a ~13 000
denominator. WHO's own 21-day window still reads **+76.1%**. Held at ×0.85, ×0.85, ×0.88, ×0.90.
**Haut-Uélé flat.** 31 → 26 → 30; six of 13 zones; Isiro (14 Sep), Pawa and Wamba (19 Sep) active;
laboratory volume up from 9 to 19–45 samples/day; rings 66.7–100%; occupancy 43.5–55.9% of 136–138 beds;
but contact follow-up 65.7% (13 Sep) → 78.0–83.1%, point-of-entry completeness 54.5% → 100% (16 Sep) →
71.4% (18 Sep) with four crossings silent on 15 September. Level real *and* under-measured, so no
decline until +2.
**Tshopo + Bas Uélé + Sud Ubangi.** 15 in week 38 against 10 in week 37: Tshopo notified 1, 1, 5, 3, 1
across 15–19 September (Makiso-Kisangani) with an escaped confirmed case still at home and 2.2% IPC
compliance; Bas Uélé notified to 15 September with contacts never seen at day 23–35; Sud Ubangi has
**two community deaths pending at the INRB**. A small rising floor of 16–17/week; a larger Sud Ubangi or
Kisangani cluster sits in the upper 90% leg, not in the median.

**Retrospective backfill allowance +5/week (cases).** Weeks 35–38 all recorded **exactly zero**
retrospective case additions (§2.1 check 2) and the new WHO consolidation with data of 13 September
reproduced the INSP series exactly (§2.1 check 4), so the batch-revision channel that produced +272 in
July is quiet. The allowance is raised marginally from +4 to +5 to carry the **pending INRB results from
Sud Ubangi**, Ituri's contracted sample flow, South Kivu's absence from the 18–19 September tables and
the single unconsolidated week (38). A July-scale batch event lives in the upper 90% leg only.

⇒ Adopted weekly medians (7-day equivalents): **450, 417, 388, 363**.
Weekly-equivalent ratios against the current 470: 450/470 = **0.957**, 417/470 = **0.887**,
388/470 = **0.826**, 363/470 = **0.772** — a −4%, −11%, −17% and −23% net path.
Week-on-week ratios 0.957, 0.927, 0.930, 0.936 — a mean of about **−6.2%/week**.
Implied Rt (inverting the proxy: ratio 0.957 ⇒ r = ln(0.957)/7 = −0.0062784 ⇒
Rt = (1 − 0.0339034)^2.7778 = exp(−0.095803) = **0.91**; ratio 0.936 ⇒ r = −0.0094484 ⇒
Rt = (1 − 0.051021)^2.7778 = exp(−0.145464) = **0.86**): the median is Rt ≈ **0.91 → 0.86**, i.e. a
sustained but unspectacular decline, materially above the 0.63 that the raw week-38 ratio implies.
Daily-rate check: 64.3, 59.6, 55.4, 51.9 cases/day against the current 69.0/day.
Four-week total 1 618 against 4 × 470 = 1 880, i.e. **−13.9%**.

**+1 leg (9 days):** 58 (09-19, observed) + 56 (09-20 nowcast) + 450 (week 39) + 6 (backfill, 1.29
weeks × 5) = **570**. Cross-check: 9 days × 63.3 cases/day = 570 ✓.
**+2:** 417 + 5 = **422**. **+3:** 388 + 5 = **393**. **+4:** 363 + 5 = **368**.

Cumulative cases: 7 614 + 570 = **8 184**; + 422 = **8 606**; + 393 = **8 999**; + 368 = **9 367**.

### 3.6 Deaths (data-estimated CFR, lagging cases)

Weekly deaths ÷ weekly new cases: 0.500 (wk31), 0.525 (32), 0.573 (33), 0.536 (34), 0.523 (35),
**0.471** (36), **0.497** (37), **0.470** (38 nowcast; 189/414 = 0.4565 on the six observed days) —
two-week mean (284+221)/(572+470) = 505/1 042 = **0.4846**.
Cumulative CFR: 48.25% (09-06) → 48.36% (09-13) → **48.28%** (09-18) — flat.
Provincial CFRs at 13 September (WHO): **Ituri 45.6%**, **North Kivu 62.2%**, national 48.4%.
Week-38 provincial death:case cannot be split from the daily file, but WHO's 21-day provincial moves
(Ituri deaths −29.9% against cases −25.0%; North Kivu deaths +40.4% against cases +76.1%) show exactly
the onset-to-death lag: Ituri's deaths are falling faster than its cases, North Kivu's more slowly.

**Path adopted: 0.480, 0.485, 0.487, 0.485.**
*Upward pressure:* North Kivu's large week-37 cohort (242 cases) converts to deaths in weeks 39–40 at a
province whose cumulative lethality is **62.2%**; Ituri's safe-burial alerts rose **68 (13 Sep) → 104
(18 Sep) → 99 (19 Sep)** while its confirmations stayed flat; the unallocated Ituri treatment-centre
death block stood at **408 on 8 September and has not been refreshed since**; 12 of 79 bodies (15.2%)
went unswabbed in Ituri on 19 September and 10 at Fataki and Mandima on 15 September; a body intercepted
at Uguro (Mahagi) could not be swabbed; industrial action reached the burial and decontamination teams.
*Downward pressure (why not back to 0.52):* the community share of confirmed deaths fell **75.0% (wk36)
→ 68.0% (wk37, WHO: community 207 → 193, facility 69 → 91) → 114/189 = 60.3% (wk38)** — deaths are
increasingly captured inside facilities where they are counted promptly; post-mortem confirmations fell
from **193 of 572 (33.7%)** in week 37 to **114 of 414 (27.5%)** in week 38; North Kivu swabbed
95.5–98.4% of bodies; WHO's 21-day deaths (−14.7%) are falling faster than cases (−6.1%); recoveries
rose to 1 798.
*Net:* 0.470 → 0.480, cresting at 0.487 as North Kivu's lagged deaths land, then easing to 0.485.

New deaths: the 9-day +1 leg built two ways — (a) 570 × 0.480 = **273.6**; (b) component build 23 (the
observed 09-19) + 32 (the 09-20 Sunday nowcast) + 450 × 0.480 = 216 + 3 (backfill) = **274**. Adopted
**274** (implied leg ratio 274/570 = 0.4807). Then 422 × 0.485 = **205**; 393 × 0.487 = **191**;
368 × 0.485 = **179**.

Cumulative **3 950, 4 155, 4 346, 4 525**; cumulative CFR 3 950/8 184 = **48.26%** →
4 155/8 606 = **48.28%** → 4 346/8 999 = **48.29%** → 4 525/9 367 = **48.31%** — increments of
−0.02, +0.00, +0.01 and +0.03 points against the anchor's 48.280%, i.e. **essentially flat**, in
contrast to last round's gently rising path. §6's ascertainment pair reproduces the anchor value exactly
and the forward drift to the hundredth of a point.

### 3.7 Intervals

Bands are placed on the cumulative **increment**, so every cumulative quantile is ≥ the anchor and
monotone in horizon. Relative to last round they are **wider at every horizon**, for four reasons
specific to this round:
(i) **the direction of the aggregate changed this week**, and a regime change is the least
  well-identified state of an epidemic curve;
(ii) **the epicentre's measurement base contracted 38.8%**, so the reported series now carries a large,
  explicitly two-sided artifact: a recovery of Ituri's sample volume to ~300/day at even 18% positivity
  would add ~+20 cases/day = **+140/week** on its own, while a deepening of the strikes would suppress
  reported counts further;
(iii) **North Kivu moved 43% in one week**, so the second-largest component is demonstrably capable of
  very large single-week moves in either direction;
(iv) **Sud Ubangi has two community deaths pending at the INRB** and Tshopo an escaped confirmed case —
  small open-ended upside tails.
Offsetting (and the reason the +1 band is not wider still): six of the seven days of week 38 are already
observed, all four internal reconciliations of §2.1 close to the unit, and the WHO consolidation
validated week 37 exactly.

Weekly-new case legs are set first, then the cumulative quantiles are formed by **running sums of the
leg quantiles** — the persistent-regime (perfect-correlation) assumption, which is the right one when
the dominant uncertainty is *which regime is running* rather than week-to-week noise, and which
guarantees internal consistency between the `new` and `cumulative` rows:

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| +1 (9 d) | 420 | 508 | **570** | 638 | 780 |
| +2 | 245 | 362 | **422** | 492 | 640 |
| +3 | 180 | 328 | **393** | 470 | 670 |
| +4 | 140 | 298 | **368** | 452 | 690 |

Running sums added to the anchor 7 614 give cumulative
+1 **8 034 / 8 122 / 8 184 / 8 252 / 8 394**; +2 **8 279 / 8 484 / 8 606 / 8 744 / 9 034**;
+3 **8 459 / 8 812 / 8 999 / 9 214 / 9 704**; +4 **8 599 / 9 110 / 9 367 / 9 666 / 10 394**.
Worked example at +4: lo90 = 7 614 + (420+245+180+140) = 7 614 + 985 = **8 599**;
hi90 = 7 614 + (780+640+670+690) = 7 614 + 2 780 = **10 394**.

Scenario anchoring of the 90% legs. A sustained **−20%/week** gives weeks 39–42 of 376, 301, 241, 193
and a cumulative 8 839; **−30%/week** gives 329, 230, 161, 113 and 8 561 — the lo90 of 8 599 sits between
them. A **testing-recovery rebound of +8%/week** gives 508, 548, 592, 640 and 10 016; **+15%/week with
catch-up** gives ≈10 500 — the hi90 of 10 394 sits between them. Implied sustained weekly ratios at +4:
(140/470)^(1/4) = **0.739** (−26%/week) and (690/470)^(1/4) = **1.101** (+10%/week).

Death bands are **widened relative to cases** (at +4 the 90% leg spans 60–345 against a 179 median, a
ratio of 0.335–1.93, versus 140–690 against 368, i.e. 0.380–1.88; and the 50% leg 138–226 = 0.771–1.263
against 298–452 = 0.810–1.228) for the documented death-side backlog — **408 unallocated Ituri
treatment-centre deaths with no update since 8 September**, 12–16% of Ituri bodies unswabbed, burial
teams on strike, and North Kivu's lagged 62.2%-lethality cohort.
Implied cumulative CFR at matching quantile pairs: **+1** 48.18 / 48.21 / 48.26 / 48.33 / 48.38%;
**+4** lo90 4 123/8 599 = **47.95%**, lo50 4 380/9 110 = **48.08%**, median **48.31%**,
hi50 4 694/9 666 = **48.56%**, hi90 5 061/10 394 = **48.69%** — in band at every horizon, bracketing the
observed 48.280% and comfortably inside the outbreak's provincial envelope (**45.6% Ituri – 62.2% North
Kivu**) and its known-outcome CFR (**66.72%**).
Implied weekly death:case at matching +4 quantiles: 0.429 / 0.463 / 0.486 / 0.500 / 0.500 — inside or
just below the observed weekly range 0.470–0.573, the lower leg corresponding to the scenario in which
North Kivu's improving live-detection profile spreads to Ituri.

## 4. Turning points (`forecasts/all/turning_points/2026-09-22.csv`)

**The current regime is a newly-established decline of contested magnitude** — weekly new cases
586 → 572 → **470**, Rt proxy **0.63–0.93** centred 0.81, driven by North Kivu halving on 19% *more*
testing at *half* the positivity, while Ituri is flat on 39% *less* testing at *60% higher* positivity.
Regimes are classified against the *net* change at the endpoint of +k relative to now, W(0) = **470**,
and by path shape:

* `continued_trend`: the present regime — **a moderate reported-basis decline of roughly −4% to
  −12%/week**, which is what the median path 450/417/388/363 describes — still running at the endpoint.
* `reacceleration`: **W(+k) > 1.10 × 470 = 517** and rising at the endpoint — the scenario in which
  Ituri's sample volume recovers (and with it its reported count), Haut-Uélé and Tshopo keep rising, and
  the national curve returns above its current level.
* `plateau`: net near-zero change, **W(+k) ∈ [423, 517]** — the decline *stalls* at about the current
  level, which is a **changed** dynamic relative to a −6%/week trend and is therefore distinct from
  `continued_trend`.
* `peak_decline`: a **decisive acceleration of the decline** into sustained extinction dynamics —
  operationally W(+k) below about 0.65 × the median continued path (+1 < 293, +2 < 271, +3 < 252,
  +4 < 236) with ≥2 consecutive faster-declining weeks, i.e. a sustained rate steeper than ~−20%/week.
  (The outbreak's peak itself is behind us — the seven-day average peaked in mid-August per WHO — so
  this regime is read as *the post-peak decline steepening decisively*, not as a new peak.)

**Artifact vs real turn — the central judgement of this round.** The turn is treated as **partly real
and partly measurement**, and the probabilities carry both. Real: North Kivu's positivity halved on
19.3% more samples; WHO's independent 21-day consolidation has Ituri at −25.0%; the consolidation
reproduced the daily file exactly with zero revisions; recoveries and bed occupancy moved consistently.
Measurement: the epicentre's analysed-sample volume fell 38.8% with positivity up 60%; pooled positivity
across the two big provinces is flat; Ituri's community-alert notification and community-engagement
reporting collapsed to 29–46% of health zones amid strikes over unpaid arrears; the alert-verification
and investigation cascade degraded. The unreported day (20 September) is a Sunday that sits **inside the
+1 leg** and is carried explicitly in that leg's median (56 cases) and in its width.

**Quantitative tie to §3.7** — probabilities are read off the weekly-new quantile legs (the +1 leg
normalised to 7 days by ×7/9: lo90 327, lo50 395, median 443, hi50 496, hi90 607), then adjusted for the
"rising / sustained at the endpoint" qualifiers and for the artifact split:
* P(W(+1) > 517): legs (0.75, 496), (0.95, 607) ⇒ 0.75 + (21/111) × 0.20 = 0.788 ⇒ **0.212** → 0.17
  after a discount for "rising at the endpoint" (a one-week testing catch-up reads as a stall, not a
  rebound) ✓
* P(W(+2) > 517): legs (0.75, 492), (0.95, 640) ⇒ 0.784 ⇒ **0.216** → **0.19** ✓
* P(W(+4) > 517): legs (0.75, 452), (0.95, 690) ⇒ 0.75 + (65/238) × 0.20 = 0.805 ⇒ **0.195** → **0.18** ✓
* P(W(+1) < 293): below the lo90 leg of 327 ⇒ ≈0.03; lifted to **0.08** because a *shape*-based
  acceleration can be read at slightly higher levels, but capped hard because one week cannot establish
  "≥2 consecutive faster-declining weeks" ✓
* P(W(+2) < 271): legs (0.05, 245), (0.25, 362) ⇒ 0.05 + (26/117) × 0.20 = **0.094** → **0.15** with the
  shape clause ✓
* P(W(+4) < 236): legs (0.05, 140), (0.25, 298) ⇒ 0.05 + (96/158) × 0.20 = **0.172** → **0.27** with the
  shape clause (the regime can be realised at levels above 236 if the slope is steep and sustained) ✓
* `plateau` carries the "decline stalls" mass, held near-flat at **0.23 / 0.22 / 0.22 / 0.22**: it is
  the single most likely *alternative* to the median at +1 (because Ituri's testing recovery is the most
  concrete identified mechanism and would act soonest), and it does not grow with horizon because a
  lasting stall requires both Ituri's contraction to reverse *and* North Kivu's decline to halt.

**DRC cases:** continued_trend **0.52 / 0.44 / 0.38 / 0.33**; plateau **0.23 / 0.22 / 0.22 / 0.22**;
peak_decline **0.08 / 0.15 / 0.21 / 0.27**; reacceleration **0.17 / 0.19 / 0.19 / 0.18**
(each set sums to 1.00; any_substantial_change **0.48 / 0.56 / 0.62 / 0.67**).
Against last round (0.46 / 0.56 / 0.62 / 0.66) `any_substantial_change` is marginally higher at +1 and
+4, and the internal allocation has **rotated**: `peak_decline` now dominates `reacceleration` from +3
onwards (0.21 vs 0.19, 0.27 vs 0.18), where last round the reverse held until +4. `continued_trend` at
+1 falls 0.54 → **0.52** despite a cleaner Rt signal, precisely because the regime *just changed* and a
one-week-old regime is less credible than an eight-week-old one.

**DRC deaths** lag cases (onset-to-death interval, plus the 408-death unallocated block and the
demonstrated retrospective death harmonisation), so every death `any_substantial_change` is set strictly
below the case value at the same horizon: **0.44 / 0.51 / 0.57 / 0.62** versus 0.48 / 0.56 / 0.62 / 0.67.
Allocation: continued_trend **0.56 / 0.49 / 0.43 / 0.38**; plateau **0.21 / 0.20 / 0.21 / 0.21**;
peak_decline **0.07 / 0.13 / 0.19 / 0.25**; reacceleration **0.16 / 0.18 / 0.17 / 0.16**. All values
interior; the series are point-in-time and are not required to be monotone (continued_trend falls,
peak_decline rises, reacceleration crests at +2, plateau is flat).

**Uganda has no rows.** With the outbreak `ended`, the last case on 21 June, zero contacts under
follow-up and 89 case-free days at the anchor, there is no regime to change; its re-introduction hazard
lives entirely in §5.

## 5. Spillover (`forecasts/all/spread/2026-09-22.csv`)

`source_countries = DRC`. Ten neighbours + `ANY_NEIGHBOUR`. WHO's rapid risk assessment as of
**13 September 2026** keeps the risk of further spread **very high within DRC and high for neighbouring
countries sharing land borders**, low elsewhere, citing "sustained transmission, continued geographic
expansion, high mortality, population mobility, insecurity and persistent response challenges", and adds
that "**the extension of the outbreak to a seventh province, Sud-Ubangi, which borders the Central
African Republic and the Republic of the Congo, heightens concern about further spread towards
international borders**". WHO also **recategorised countries on 13 September**: DRC is the response
country (**Priority 1A**); **Uganda, the Central African Republic, South Sudan, the Republic of the
Congo, Burundi and Rwanda are Priority 1B**; **Angola, Ethiopia, Tanzania, Kenya and Zambia are
Priority 2** — note that Uganda has moved *out* of 1A and CAR and RoC *into* 1B, which is the single
clearest evidence-based signal of where the regional risk gradient now points. Ten of the 11
high-priority countries hold completed repeat readiness assessments.

Terminal (+4, 30 days) importation probabilities and their drivers, all in-repo:

* **Uganda 0.300** (prior round 0.330). *Realized precedent:* 20 confirmed cases, **15 imported**, 5
  local, most recently a DRC–Uganda truck driver symptomatic 15 June. *Down this round, materially:*
  **North Kivu — the Uganda-facing province — halved** (242 → ≈137, positivity 24.40% → 12.73% on 19.3%
  more samples); **a Ugandan mobile laboratory is now operating at Butembo** (13 Sep), i.e. joint
  bilateral diagnostic capacity sitting on the corridor; **all strategic points of entry functional
  (100%) on 17, 18 and 19 September** with completeness 92.1–96.2%, 265 594–281 145 travellers/day and
  96.6–97.8% screened, and **only three alerts notified at all crossings in the 24 hours of
  19 September**; Uganda case-free **89 days** with 0 contacts under follow-up, 831/831 completed and
  **3 525 persons tested for 20 cases (0.57% positivity)**; and WHO has moved Uganda from Priority 1A to
  1B. *Up this round:* the Kasindi/Beni–Butembo axis is still notifying daily — **Beni, Butembo, Katwa,
  Lubero, Vuhovi and Musienene to 19 September, Mabalako and Oicha to 18 September, Mutwanga (the
  Kasindi–Bwera crossing zone) to 17 September**; a body travelling Butembo → Mangina was intercepted at
  Mukulia (Beni); the cumulative epidemic is larger (7 614).
  *Base rate:* 0 events in the **12.714 weeks** since 21 June (89 days) ⇒ Jeffreys posterior weekly
  hazard 0.5/(12.714 + 0.5) = 0.5/13.214 = **0.03784** ⇒ over 30 d = 4.286 weeks,
  1 − 0.96216^4.286 = 1 − exp(4.286 × (−0.038576)) = 1 − exp(−0.165337) = **0.152**; lifted for the
  corridor still notifying daily, the traveller volumes and the realized 15-import precedent, trimmed
  for the cooling of North Kivu, the restored border posture and the joint laboratory ⇒ **0.300**.
  P(local | imported) = **0.40** (5 local infections followed 15 imports — the only data-anchored ratio
  in this file) ⇒ local **0.120**.
* **South Sudan 0.168** (prior 0.172). Haut-Uélé borders it and is flat-to-up (26 → 30) with Isiro
  (14 Sep), Pawa and Wamba (19 Sep) active and its laboratory volume rising from 9 to 19–45 samples/day
  at 12.5–26.3% positivity. Its measurement remains among the worst: contact follow-up **65.7%
  (13 Sep) → 83.1% (14) → 81.1% (15) → 69.3% (16) → 80.8% (17) → 78.0% (18)**; point-of-entry
  completeness 54.5% with four crossings (Dusu, Apodo, Aungba, Gossamu) failing to report on
  15 September for want of a connection, recovering to 100% on 16 September then falling to 71.4% on
  18 September; only 54.0% of its strategic crossings functional on 13–14 September against 100%
  elsewhere. *Offsets:* Priority 1B, completed repeat readiness assessment, ongoing regional deployment,
  ERVEBO doses deployed towards Isiro. Local ratio 0.37 ⇒ **0.062**.
* **Central African Republic 0.104** (prior 0.098) — **the largest upward move, on WHO's own logic.**
  WHO names the Sud-Ubangi extension as heightening concern about spread toward the CAR border, and
  **Sud Ubangi reported two community deaths on 18 September whose samples were sent to the INRB with
  results still awaited** — if positive, the province has onward transmission rather than a single
  imported index death. Bas Uélé (CAR-facing) notified to 15 September and is still searching for
  **contacts never seen at day 35 (Buta) and day 23 (Ganga, Poko, Viadana)**, with neither a treatment
  centre nor an ambulance. Sud Ubangi transmitted no alert data at all on 14, 16 and 19 September.
  *Offsets:* moved into **Priority 1B**, completed repeat readiness assessment, compassionate ERVEBO
  vaccination running at Ganga and started at Poko and Viadana (987 PPL vaccinated in Bas-Uélé).
  Local ratio 0.35 ⇒ **0.036**.
* **Republic of the Congo 0.082** (prior 0.072). The same Sud Ubangi driver — Bulu health zone faces RoC
  across the Ubangi and WHO names RoC alongside CAR — plus the **Kisangani river hub notifying to
  19 September** (Makiso-Kisangani, positivity 14.3–50% on 4–17 samples/day, an **escaped confirmed case
  still at home** on 13–16 September, **no safe blood**, only **2.2% of facilities with an IPC score
  above 80%**, IPC-kit coverage falling 47.3% → 37.6%, a broken incinerator, and the decontamination of
  an aircraft that had carried a suspected case from Buta). The Congo River corridor from Kisangani and
  the Ubangi corridor from Gemena/Zongo both point at RoC. *Offsets:* moved into **Priority 1B**, repeat
  readiness assessment. Local ratio 0.32 ⇒ **0.026**.
* **Rwanda 0.078** (prior 0.090) — **the largest downward move.** North Kivu, which lifted Rwanda last
  round, has halved on more testing at half the positivity; the Rwanda-adjacent **Goma health zone
  remains `ended`** (last case 25 May) and **South Kivu remains `ended`** (29 May) and has now dropped
  out of both the alert table (18 Sep) and the point-of-entry table (19 Sep). Against that, Lubero
  (19 Sep) and Kayna sit on the RN2 axis toward Goma, and 40–45% of North Kivu's patients are still
  cared for outside compliant structures. Priority 1B with a completed repeat readiness assessment.
  Local ratio 0.35 ⇒ **0.027**.
* **Burundi 0.042** (prior 0.046). Adjacent South Kivu is `ended` with 13 of 25 isolation beds occupied
  (52.0%, 17 Sep) and is now absent from the national alert and point-of-entry tables; North Kivu's
  decline removes the Bukavu-bound lift that held this value flat last round. Priority 1B with a
  completed repeat readiness assessment and ongoing regional deployment. Local ratio 0.36 ⇒ **0.015**.
* **Kenya 0.030** (prior 0.031). No DRC land border; exposure via the Mombasa–Kampala corridor and air
  travel, with Uganda case-free. Moves with the national epidemic (down) and with Uganda's own
  importation risk (down). Priority 2; readiness assessment completed; designated isolation units
  assessed with SOPs finalised. Local ratio 0.33 ⇒ **0.010**.
* **Tanzania 0.021, Zambia 0.014, Angola 0.011** (prior 0.023 / 0.015 / 0.012). No affected zone
  adjacent (South Kivu `ended`; Sud Ubangi far from all three); all three are Priority 2 with completed
  repeat readiness assessments. Local **0.007 / 0.005 / 0.004**.

Hazards are accumulated with weights **0.32 / 0.56 / 0.79 / 1.00** — days elapsed from the anchor
(9/16/23/30 → 0.300/0.533/0.767/1.000) shaded very slightly *forward* at +1 and +2. This **reverses last
round's back-loading**, and for exactly the reason the numbers file now declines: the border-adjacent
component is **falling rather than rising**, so prevalence in the Uganda- and Rwanda-facing provinces
will be lower later in the window than it is now.

`ANY_NEIGHBOUR = 1 − Π(1 − pᵢ)`: imported **0.244 / 0.395 / 0.517 / 0.608**
(Σpᵢ = 0.272 / 0.477 / 0.673 / 0.850; max pᵢ = 0.096 / 0.168 / 0.237 / 0.300 — the bound
max ≤ ANY ≤ Σ holds at every horizon); local **0.096 / 0.163 / 0.224 / 0.276**
(Σpᵢ = 0.100 / 0.175 / 0.247 / 0.312; max pᵢ = 0.038 / 0.067 / 0.095 / 0.120).
Worked example at +4 imported: Π(1−pᵢ) = 0.700 × 0.832 × 0.896 × 0.918 × 0.922 × 0.958 × 0.970 ×
0.979 × 0.986 × 0.989 = 0.39183 ⇒ ANY = **0.60817 → 0.608**. Every series is non-decreasing, local ≤
imported for each neighbour and for the aggregate, and all probabilities are interior (minimum 0.001,
maximum 0.608). Readiness-based dampening is **evidence-based** (the 13 September Priority 1A/1B/2
recategorisation; ten of 11 high-priority countries with completed repeat assessments; an average
readiness score of 58% among Priority 1 and 2 countries with 90% of assessments completed and submitted;
named regional deployments; the joint WHO–Africa CDC Continental Incident Management Support Team in
Kampala; the Ugandan mobile laboratory at Butembo). The assumed *sensitivity of neighbour detection*,
which sets the local:imported ratio at **0.40 for Uganda and 0.32–0.37 elsewhere**, is flagged as a
**structural prior**; only Uganda's ratio is data-anchored.

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-09-22.csv`)

Signals triangulated for DRC at **2026-09-18**:

1. **Observed-vs-plausible CFR.** Reported 3 676/7 614 = **48.280%**. The provincial spread runs
   **45.6% (Ituri — still the best-ascertained province by laboratory decentralisation and bed base,
   1 015 beds at 42.4–43.3% occupancy)** to **62.2% (North Kivu**, compliant beds at 95–98% with 40–45%
   of patients outside them). Taking a true CFR ≈ **40%** and death ascertainment **0.70**: true deaths
   = 3 676/0.70 = **5 251**; true cases = 5 251/0.40 = **13 129**; case reporting rate = 7 614/13 129 =
   **0.580**. At 0.67 / 38%: 5 487 / 14 440 ⇒ **0.527**. At 0.73 / 42%: 5 036 / 11 990 ⇒ **0.635**.
   Central ≈ **0.53–0.64**, midpoint **0.58**.
2. **The decisive negative move: the epicentre's measurement base contracted 38.8%.** Ituri's analysed
   samples fell **1 223 → 749** on matched Mon–Thu windows while positivity rose **14.15% → 22.70%**; a
   23% positivity in the province holding **77.1–77.3% of confirmed cases** is a definition of missed
   infections. Over the full week Ituri analysed 1 100 samples for 254 positives (**23.09%**) against
   ~300 samples/day the week before.
3. **The cause is field capacity, not laboratory capacity.** WHO (data 13 Sep) records **26 active
   laboratories (ten open RT-PCR, 16 RadiOne) with combined capacity above 4 700 samples/day**, up from
   25 and 3 180 a week earlier, with new capacity at Butembo. What broke is upstream: a **strike over
   non-payment of the providers of three Ituri points of control** (13–15 Sep), a **strike of the Nizi
   decontamination teams** (14 Sep), and "**demotivation of Ituri's response actors linked to unpaid
   arrears**" plus "**a weak upward reporting of data in several health zones**" listed on 16, 17, 18
   and 19 September.
4. **North Kivu's ascertainment improved sharply** — the main offsetting signal. Samples **586 → 699
   (+19.3%)**, positivity **24.40% → 12.73%**, a Ugandan mobile laboratory at Butembo, ring opening
   65.9–81.8%, body swabbing 95.5–98.4%, IPC/WASH scorecards of 93.7% (Katwa) and 84.9% (Matanda) on
   19 September, and a *rising* total isolation census (332 → 403) against *falling* confirmations.
5. **The alert cascade degraded.** WHO (7–13 Sep): 13 709 alerts (1 958/day, essentially unchanged from
   13 730) but **verification 89.4% → 82.9%**, **investigation of validated suspected cases 100% →
   95.6%**, **isolation within 24 h 53.2% → 50.4%** — "gaps along the alert-management cascade". Daily
   verification since: 77.5%, 75.8%, 86.5%, 88.9%, 78.1%, 88.9%; investigation coverage fell below 100%
   for the first time on 19 September (417/427). Ituri's validated suspects swung **1 058 → 232** in a
   single day (17 → 18 Sep), so the alert series cannot be read as a stable measure of detection effort.
6. **Community-alert notification in the epicentre is volatile and mostly short**: Ituri notified 96
   (14 Sep), 239, 227, 139, 217, 398 (19 Sep) against a ~450/day denominator, and its
   community-engagement reporting covered only **8 of 28 health zones (29%)** on 17 September, 11 of 28
   (39%) on 18 September and 13 of 28 (46.4%) on 19 September.
7. **Ituri's ring opening remains low** — **25 of 61 (41.0%)** on 13 September after 30–42% through the
   preceding week — so roughly three in five clusters have no ring opened in the epicentre and the
   published contact denominator rests on a fraction of the true one. Surveillance/psychosocial coverage
   on 19 September reached only **21 of 153 confirmed cases under follow-up (13.7%)**, **28 of 81 new
   suspected cases (34.6%)** and **10 of 28 health zones**.
8. **Post-mortem confirmation is improving but still large.** Community deaths confirmed by post-mortem
   swab were **114 of the 414 week-38 confirmations (27.5%)**, down from **193 of 572 (33.7%)** in week
   37 — one confirmation in four still made only at death.
9. **Bodies still cross control points unswabbed.** A body intercepted at **Uguro (Mahagi)** could not be
   swabbed (14 Sep) and only half of Ituri's intercepted bodies were swabbed that day; **10 bodies left
   unswabbed at Fataki and Mandima** (15 Sep); **12 of 79 (15.2%) unswabbed** in Ituri on 19 September.
10. **Whole provinces still do not report.** **Sud Ubangi transmitted no alert data at all on 14, 16 and
    19 September**; **South Kivu was absent from the alert table on 18 September and from the
    point-of-entry table on 19 September**; Tshopo has only **18 of 30** planned points of control
    activated; **Bas Uélé is still searching for contacts never seen at day 35 (Buta) and day 23 (Ganga,
    Poko, Viadana)**.
11. **Unresolved confirmations sit inside the current cohort**: Sud Ubangi's three samples of
    15 September and the **two community deaths of 18 September** were shipped to the INRB in Kinshasa
    **with results still awaited**.
12. **Health-worker infections held flat** at **167 confirmed infections and 47 deaths** (WHO, data
    13 Sep, unchanged from 6 Sep) — the first week without an increase, a mild positive; offset by the
    confirmation of the **seventh and eighth frontline providers in Tshopo** on 18 September, where 10
    of 198 assessed staff were classified at high exposure risk.

⇒ **DRC cases reporting_rate 0.555** (50% 0.465–0.645; 90% 0.340–0.775) ⇒ underreporting_rate
**0.445** (0.355–0.535; 0.225–0.660) and factor **1.80** (1.55–2.15; 1.29–2.94).
A **deterioration** on last round's 0.575: signal 2 (the epicentre's 38.8% testing contraction, at a
province holding 77% of cases) together with signals 3, 5, 6, 7, 10 and 11 outweighs signals 4, 8 and 12.
The CFR triangulation central is **0.58** and the median now sits clearly below it, because the CFR
triangulation is insensitive to a *simultaneous* fall in case and death detection whereas the laboratory
series is not.

**DRC deaths reporting_rate 0.710** (0.625–0.785; 0.495–0.880) ⇒ **0.290** (0.215–0.375; 0.120–0.505)
and factor **1.41** (1.27–1.60; 1.14–2.02).
A marginal improvement on last round's 0.700, driven by signal 8 and by WHO's mortality-composition
finding for 7–13 September — **community deaths 207 → 193 (−6.8%) while facility deaths rose 69 → 91
(+31.9%)**, taking the community share from its peak of **75.0% to 68.0%**, and to **114/189 = 60.3%** in
week 38 — deaths are increasingly captured where they are counted promptly. Held back by the **408-death
unallocated Ituri treatment-centre block, unrefreshed since 8 September**, by signal 9, and by the
industrial action reaching the burial teams.

Factor legs mirror correctly: 1/0.555 = 1.80 (median), 1/0.645 = **1.55** is the *lo50*,
1/0.465 = **2.15** the *hi50*, 1/0.775 = **1.29** the *lo90*, 1/0.340 = **2.94** the *hi90*; and for
deaths 1/0.710 = 1.41, 1/0.785 = 1.27, 1/0.625 = 1.60, 1/0.880 = 1.14, 1/0.495 = 2.02.

**Arithmetic closure.** Implied true CFR = (3 676/0.710)/(7 614/0.555) = 5 177.5/13 718.9 = **37.74%**
against the reported 48.280%; and 0.37740 × (0.710/0.555) = 0.37740 × 1.27928 = **0.48280** — the
reported CFR is exactly the true CFR times the death:case ascertainment ratio. Last round the pair was
0.700/0.575 = 1.21739 with an implied true CFR of 39.65%; this round the ascertainment ratio **widens to
1.27928** (case detection fell, death detection rose) and the implied true CFR falls **39.7% → 37.7%**.
§3.6's forecast cumulative CFR of **48.31% at +4** requires the ascertainment ratio to drift only to
0.4831/0.37740 = **1.2801**, i.e. essentially unchanged — which is exactly why the forecast CFR path is
**flat this round** rather than rising as it did last round when North Kivu's high-lethality share was
growing.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast), so the "Uganda ≤ DRC" constraint
is vacuous. Had it applied it would have been **violated**: Uganda tested **3 525 persons for 20
confirmed cases (0.57% positivity)**, completed **831/831** contact follow-ups and holds 0 contacts under
follow-up, implying a reporting rate ≈ **0.90** — far *above* DRC's 0.555. Emitting no Uganda row is
therefore the coherent choice, not an omission.

## 7. Late reporting for the 2026-09-20 cohort (`forecasts/all/future_underreporting/2026-09-22.csv`)

Right-truncation for epidemiological week 38 (14–20 Sep) as seen on 22 September: **six of seven days
are present** — INSP N°123 (14 Sep) through **N°128 (19 Sep**, screened **2026-09-22**, i.e. today) —
and **2026-09-20 is entirely absent**: `screened_reports.json` contains no report of any source for that
data date, the newest INSP report covering 19 September, the newest Africa CDC brief 13 September and
the newest AfroWHO weekly 13 September. (Note the two-tier visibility: five of the seven days are in the
*numeric* processed series, which ends 09-18; the sixth, 09-19, is visible only in the narrative
summaries screened today. Both count as reported now.) What is outstanding:

* **One wholly missing day, and it is a Sunday.** Sundays have run **10.1–14.0%** of the week's cases
  (mean over the five observed Sundays **11.98%**) and **12.3–18.5%** of its deaths (mean **14.45%**) —
  so day coverage alone accounts for a visible share of **0.880** for cases and **0.856** for deaths.
  Both are slightly *better* than last round's 0.876/0.850 because the 13 September Sunday came in light
  (58 cases, 35 deaths).
* **Same-day laboratory truncation, worse than usual.** Ituri's analysed-sample volume fell **1 223 →
  749 (−38.8%)** on matched windows while positivity rose to 22.70%; INSP's standing challenge on
  proximity laboratories (Rwampara, Fataki, Bambu-mine, Boga, Mambasa) is unresolved; and **Sud Ubangi's
  samples of 15 September and the two community deaths of 18 September were shipped to the INRB in
  Kinshasa with results still awaited** — explicitly pending confirmations inside the cohort.
* **Provincial non-transmission inside the week.** **Sud Ubangi transmitted no alert data on 14, 16 and
  19 September**; **South Kivu was absent from the alert table on 18 September and from the
  point-of-entry table on 19 September**; Ituri's point-of-entry completeness was 93.3% on 19 September
  and its community-engagement reporting covered 29–46% of health zones.
* **Alert-cascade degradation inside the cohort**: verification 77.5% (14), 75.8% (15), 86.5% (16),
  88.9% (17), 78.1% (18), 88.9% (19); investigation coverage fell to 97.7% on 19 September; Ituri's
  validated suspects swung 1 058 → 232 in a day.
* **No WHO weekly consolidation for week 38** — but, decisively, **there now is one for week 37**
  (AfroWHO weekly with data of **13 September**, screened 09-16), and **it reproduced the INSP series
  exactly** (§2.1 check 4: −6.1% cases and −14.7% deaths over 24 Aug – 13 Sep, matching 1 674/1 782 and
  830/973 computed from the daily file to the second decimal; and its 193 + 91 = 284 death decomposition
  matches the daily file's week-37 death total exactly). That is the **third consecutive consolidation
  with zero revisions**, so the batch-revision channel that produced +272 cases in July stays quiet.
* **Explicitly pending items:** **408 Ituri treatment-centre deaths still "to be allocated"** by health
  zone as of 8 September, with **no refresh in any report since**; **12 of 79 bodies (15.2%) unswabbed**
  in Ituri on 19 September and 10 at Fataki and Mandima on 15 September; safe-burial output short of
  alerts on most days (65/77, 66/75, 80/104, 81/97).
* **Retrospective additions remain exactly zero on the case side** (weeks 35–38; §2.1 checks 2–3 close
  to the unit) **and heavier on the death side** (the unrefreshed 408-death block).

⇒ visible share of the week's *eventual reported* total ≈ **0.84 for cases** (0.880 day coverage,
trimmed 4.5% for the epicentre's laboratory contraction, the INRB-pending Sud Ubangi samples, Sud
Ubangi's and South Kivu's silent days and the absent week-38 consolidation — a *larger* trim than last
round's 3.0%, because the Ituri sample channel deteriorated sharply) and ≈ **0.79 for deaths** (0.856 day
coverage, trimmed 7.7% — harder than the case side for the unrefreshed 408-death block, the unswabbed
bodies and the heavier retrospective death tail).

**Cases.** Eventual reported share of truth = 0.555 (§6) ⇒ visible now = 0.84 × 0.555 = **0.4662** ⇒
`unreported_this_week` = **0.534**. Recoverable within four weeks = 0.555 − 0.4662 = **0.0888**, arriving
strongly front-loaded because the dominant components are one missing report day and a laboratory
backlog that the next bulletins fill mechanically: **0.058 / 0.019 / 0.008 / 0.003** (Σ = 0.088).
Residual **0.476 / 0.457 / 0.449 / 0.446**, against the permanent 0.445 of §6 — the 0.001 gap is backfill
expected after +4.
Identity: 0.058 + 0.019 + 0.008 + 0.003 + 0.446 = **0.534** ✓

**Deaths.** Eventual reported share = 0.710 ⇒ visible now = 0.79 × 0.710 = **0.5609** ⇒
`unreported_this_week` = **0.439**. Recoverable = 0.710 − 0.5609 = **0.1491**, of which 0.149 within four
weeks: **0.086 / 0.036 / 0.018 / 0.009**; residual **0.353 / 0.317 / 0.299 / 0.290** against the
permanent 0.290 ✓
Identity: 0.086 + 0.036 + 0.018 + 0.009 + 0.290 = **0.439** ✓

`still_unreported_fraction` legs are built by subtracting the same cumulative median backfill path
(cases 0.058/0.077/0.085/0.088; deaths 0.086/0.122/0.140/0.149) from each leg of
`unreported_this_week`, so every leg is non-increasing and the ordering lo90 ≤ lo50 ≤ median ≤ hi50 ≤
hi90 is preserved at every horizon; all fractions lie in [0, 1] and the bands are wide (cases
`unreported_this_week` 90% **0.372–0.702**; deaths **0.283–0.622**).

The **rise** from last round's 0.511 to 0.534 for cases has two components: day coverage improved
slightly (0.876 → 0.880, because the observed 13 September Sunday was light), but the non-day trim grew
(3.0% → 4.5%) and — the larger effect — the **permanent** reporting rate fell 0.575 → 0.555, so the same
visible *fraction of the eventual reported total* corresponds to a smaller fraction of the truth. For
deaths the movement is the mirror image and nearly cancels (0.447 → 0.439): the trim hardened
7.1% → 7.7% but the permanent rate improved 0.700 → 0.710.

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The medians now *decline* (weekly-equivalent ratios **0.957, 0.887,
   0.826, 0.772** against the current 470, i.e. Rt ≈ 0.91 → 0.86), so `continued_trend` — redefined this
   round as *a moderate reported-basis decline of −4% to −12%/week persisting* — remains **modal at
   every horizon** (0.52/0.44/0.38/0.33) but `peak_decline` now **overtakes `reacceleration` from +3
   onwards** (0.21 vs 0.19 at +3; 0.27 vs 0.18 at +4), matching a median that has fallen 23% by +4.
   `plateau` (0.22–0.23) carries the single most concrete alternative mechanism — a recovery of Ituri's
   sample volume lifting reported counts back to about the current level — which is why it is highest at
   +1 and does not grow with horizon. The link is quantitative: `reacceleration` was read off the
   weekly-new upper legs (P(W(+2) > 517) ≈ 0.216, discounted to 0.19) and `peak_decline` off the lower
   legs (P(W(+4) < 236) ≈ 0.172, lifted to 0.27 by the shape clause).
   **Changed:** the first component build extrapolated North Kivu at the observed ×0.566 and Ituri at
   WHO's −9.1%/week, giving 372/295/236/190 — a collapse, with `peak_decline` ≥ 0.35 at +3. Both legs
   were revised once the matched-window laboratory arithmetic showed that (i) **Ituri's flat week rests
   on 38.8% less testing at 60% higher positivity**, so a −9%/week reported path over-claims measurement
   stability in the direction of *understating* future reported counts, and (ii) **pooled positivity
   across the two large provinces is flat**, so roughly 80% of the measured national fall is
   proportional to the fall in samples analysed. The revised path declines at ~6%/week rather than
   collapsing, and `peak_decline` was capped at 0.27 accordingly.
2. **Numbers ↔ underreporting.** The case reporting rate **fell** (0.575 → 0.555) while the death rate
   improved (0.700 → 0.710), so the numbers bands are **widened at every horizon** relative to last
   round — the +4 case 90% band spans 8 599–10 394 (a 1.93:1 ratio on the increment) against last
   round's 8 333–11 560 on a larger base, and the +1 band widens from ±[0.70, 1.34] to ±[0.74, 1.37] on
   the increment. The **death** bands remain wider than the case bands at matching horizons (+4 leg
   0.335–1.93 of the median against 0.380–1.88) because the death-side backlog is worse than the
   case-side one (408 unallocated deaths unrefreshed since 8 September; 15.2% of Ituri bodies
   unswabbed). The forecast CFR path (48.26% → 48.31% cumulative, weekly ratio 0.480–0.487) is the
   direct reported-CFR consequence of the 0.555 case / 0.710 death pair, whose implied true CFR is
   **37.74%**: 0.37740 × (0.710/0.555) = **0.48280** = the observed 48.280% exactly, and the +4 value
   requires the ascertainment ratio to drift only from 1.2793 to 1.2801 — which is precisely why the
   CFR path is flat this round where last round it rose.
3. **Late reporting ↔ underreporting.** `still_unreported_+4` (cases **0.446**, deaths **0.290**) sits at
   or just above the permanent `underreporting_rate` (0.445, 0.290) — same order and ≥, as instructed.
   The recoverable backfill (0.089 cases, 0.149 deaths) is counted once, as delay, never as permanent
   undercount; the residual is constructed to converge on §6 by design. The two deliverables tell one
   story: *the delay channel is modest and stable because three consecutive WHO consolidations have
   arrived with zero revisions; what deteriorated this week is the **permanent** case undercount, and it
   deteriorated in one specific place — the epicentre's sample flow.* Note the direction test: had the
   Ituri contraction been a *delay* (samples collected but not yet analysed) rather than a *loss*
   (samples not collected), it would have shown up as a larger `late_report_fraction` at +1 rather than
   as a lower `reporting_rate`; the record says "samples **received and analysed**", and alerts rose
   while samples fell, so the contraction is upstream of the laboratory and is treated as loss, with the
   delay interpretation carried in the upper legs of both files.
4. **Late reporting ↔ numbers.** The missing day is **2026-09-20**, which lies **inside the +1 leg**
   (09-19 → 09-27), not before the anchor. It is therefore handled explicitly and once: the +1 median is
   built as **58 (the observed 09-19) + 56 (the 09-20 nowcast) + 450 (week 39) + 6 (backfill) = 570**
   over 9 days, and the +1 90% multiplier is held wide rather than narrowed, because
   `unreported_this_week` is high (0.534). W(0) = 470 is itself a nowcast for the same reason.
   Symmetrically, the week-38 **dip is read cautiously**: the median assumes only about −6%/week, not
   the observed −17.8%, precisely because 20% of the fall in confirmations is matched by a 20% fall in
   samples analysed, Ituri's community alerts and health-zone reporting coverage collapsed mid-week, and
   the alert-verification cascade degraded — a decline measured on a surveillance base that is itself
   contracting.
5. **Spillover ↔ the rest.** Same affected set, same anchor, same hotspot reads. The five deliverables
   agree on *where* the epidemic is going: **North Kivu turning down genuinely along the Uganda-facing
   axis** (≈137/week, −43%, positivity 24.4% → 12.7% on 19% more tests, a Ugandan mobile laboratory at
   Butembo, compliant beds re-based to 95–98%), **Ituri flat but measured on a contracting base**
   (≈288/week, samples −38.8%, positivity 22.7%, rings 41%, community-engagement coverage 29–46% of
   zones amid strikes), **Haut-Uélé turning up and badly measured** (30/week, point-of-entry
   completeness 54.5–71.4%, four crossings silent), **Tshopo rebounding at Makiso-Kisangani with an
   escaped case**, and **Sud Ubangi holding two community deaths pending at the INRB**. So Uganda falls
   0.330 → **0.300** and **Rwanda 0.090 → 0.078** (their adjacent province cooled); **CAR 0.098 →
   0.104** and **Republic of the Congo 0.072 → 0.082** rise (Sud Ubangi and Kisangani, and WHO's own
   statement that the seventh province "heightens concern about further spread towards international
   borders", plus their move into Priority 1B); South Sudan 0.172 → **0.168** and Burundi 0.046 →
   **0.042** ease with the national epidemic. The hazard weights are **front-loaded (0.32/0.56/0.79/1.00)
   for the first time**, exactly mirroring the numbers file's declining median: border-province
   prevalence will be lower later in the window than it is now.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a neighbour, so
   its re-introduction risk is counted exactly once and the "Uganda ≤ DRC" reporting constraint cannot be
   violated (§6).
7. **Anchor, dates and the 9-day first leg propagated everywhere.** `anchor_date` = 2026-09-18 and
   `days_from_anchor` = **9/16/23/30** appear identically in `numbers`, `turning_points` and `spread`;
   `underreporting` and `future_underreporting` carry the same `anchor_date` without horizons;
   `horizon_date` = 2026-09-27 / 2026-10-04 / 2026-10-11 / **2026-10-18** is identical in all three files
   that carry it, and `horizon_week_ending` in `future_underreporting` uses the same four Sundays;
   `current_week_ending` = **2026-09-20**, which is *not* the anchor date and is *not* a horizon — it is
   the truncated cohort whose missing day sits inside the +1 leg. The nowcast W(0) = 470 / 221 of §3.1 is
   used identically in §3.5 (path construction), §4 (regime thresholds 517 and 236/252/271/293), §6
   (post-mortem and community-death shares) and §7 (truncation arithmetic). The 09-19 day (58 cases /
   23 deaths), available only in the narrative summaries, is used identically in all five: inside the
   week-38 nowcast, inside the +1 leg, and as a "reported now" day in §7.
8. **No pharmaceutical effect anywhere.** There is **no licensed BDBV vaccine**: the ChAdOx1 BDBV Phase I
   trial is running in the United Kingdom (first participant 24 July 2026) and mRNA-1469 Phase I in
   Canada (4 August 2026), and WHO's standing guidance is that **licensed ERVEBO should not be used
   programmatically for Bundibugyo virus disease** because cross-protection is not established. The
   **compassionate ERVEBO vaccination of frontline personnel** — officially launched at the Grand
   Laboratoire of Bunia on **19 September 2026** with MSF support, with 987 PPL vaccinated in Bas-Uélé,
   300 doses acquired for Sud Ubangi and doses deployed towards Isiro — is therefore explicitly **not**
   credited with any effect on the median path, the regime probabilities, the spillover dampening or the
   underreporting nowcast: it began on the last day of the anchor week, covers frontline workers only,
   and uses a product WHO states has no established efficacy against this species. On therapeutics, the
   PARTNERS platform trial (MBP134, remdesivir) has no interim efficacy result reported and EBO-PEP
   (obeldesivir post-exposure prophylaxis) had 69 participants against a 998 target. The North Kivu
   decline is attributed to non-pharmaceutical response performance (a Ugandan mobile laboratory at
   Butembo, 19.3% more samples at half the positivity, rings 66–82%, body swabbing 95.5–98.4%, compliant
   beds re-based) and Ituri's measurement contraction to non-pharmaceutical failure (strikes over unpaid
   arrears at points of control and among decontamination and burial teams, 38.8% fewer samples analysed,
   community-engagement reporting covering 29–46% of health zones).

## 9. Self-check

* **Row counts:** numbers **16** (16/country, one country); turning_points **40** (40/country);
  spread **88** (8 × 10 neighbours + 8 `ANY_NEIGHBOUR`); underreporting **6** (6/country);
  future_underreporting **18** (18/country).
* **Headers** byte-identical to the prior round's for all five targets.
* **Interval ordering** lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 verified in all four interval-bearing files,
  at every row.
* **Numbers:** cumulative = anchor + running Σ new (7 614 + 570 + 422 + 393 + 368 = **9 367** ✓;
  3 676 + 274 + 205 + 191 + 179 = **4 525** ✓); every cumulative quantile ≥ the anchor 7 614 / 3 676 and
  monotone in horizon at all five quantile levels (cases lo90 8 034 < 8 279 < 8 459 < 8 599; lo50
  8 122 < 8 484 < 8 812 < 9 110; hi50 8 252 < 8 744 < 9 214 < 9 666; hi90 8 394 < 9 034 < 9 704 <
  10 394; deaths lo90 3 871 < 3 983 < 4 063 < 4 123; lo50 3 916 < 4 088 < 4 242 < 4 380; hi50
  3 988 < 4 233 < 4 468 < 4 694; hi90 4 061 < 4 381 < 4 716 < 5 061); all values non-negative integers;
  implied cumulative CFR **47.95–48.69%** at matching quantile pairs, bracketing the observed 48.280%
  and inside the outbreak's provincial envelope (45.6–62.2%) and its known-outcome CFR (66.72%); no
  median near zero, and the +4 weekly-new lower 90% legs (140 cases, 60 deaths) are non-zero.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight country-metric-horizon cells (0.52+0.23+0.08+0.17 = 1.00; 0.44+0.22+0.15+0.19 = 1.00;
  0.38+0.22+0.21+0.19 = 1.00; 0.33+0.22+0.27+0.18 = 1.00; 0.56+0.21+0.07+0.16 = 1.00;
  0.49+0.20+0.13+0.18 = 1.00; 0.43+0.21+0.19+0.17 = 1.00; 0.38+0.21+0.25+0.16 = 1.00);
  `any_substantial_change` = 1 − `continued_trend` exactly at all eight cells; death change **<** case
  change at every horizon (0.44<0.48, 0.51<0.56, 0.57<0.62, 0.62<0.67); no 0.00 or 1.00; the series are
  point-in-time and non-monotone (continued_trend falls, peak_decline rises, reacceleration crests at
  +2, plateau flat).
* **Spillover:** non-decreasing across +1..+4 for all 22 series; local ≤ imported for every neighbour and
  for `ANY_NEIGHBOUR` at every horizon; `max pᵢ ≤ ANY ≤ Σ pᵢ` at all four horizons for both events
  (+4 imported 0.300 ≤ 0.608 ≤ 0.850; +4 local 0.120 ≤ 0.276 ≤ 0.312; +1 imported
  0.096 ≤ 0.244 ≤ 0.272; +1 local 0.038 ≤ 0.096 ≤ 0.100); all probabilities interior (0.001–0.608).
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile, with the legs correctly **mirrored** (1/0.775 = 1.29 is the
  *lo90* of the case factor, 1/0.340 = 2.94 the *hi90*; 1/0.880 = 1.14 and 1/0.495 = 2.02 for deaths);
  rates to 3 dp, factors to 2 dp; deaths ≥ cases on reporting_rate as required by the
  detection-at-death logic; Uganda emits no row and the reason is documented (its rate would be ≈0.90,
  above DRC's).
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly for
  both metrics (0.058+0.019+0.008+0.003+0.446 = 0.534; 0.086+0.036+0.018+0.009+0.290 = 0.439);
  `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} `late_report_+j` at every quantile;
  `still_unreported` non-increasing in every leg (cases 0.476 ≥ 0.457 ≥ 0.449 ≥ 0.446; deaths
  0.353 ≥ 0.317 ≥ 0.299 ≥ 0.290); all fractions in [0, 1]; `still_unreported_+4` ≥ the permanent
  `underreporting_rate` of §6 for both metrics (0.446 ≥ 0.445; 0.290 ≥ 0.290).
* **Shared-frame columns identical across every CSV that carries them:** forecast_date **2026-09-22**,
  anchor_date **2026-09-18**, days_from_anchor **9 / 16 / 23 / 30**, horizon_date **2026-09-27 /
  2026-10-04 / 2026-10-11 / 2026-10-18**, current_week_ending **2026-09-20**.
* **Every figure above traces to one of the files listed in §1**; no repair of the daily file was needed
  this round and the six reconciliation checks of §2.1 (monotonicity, daily-notification sum,
  daily-death sum, WHO 21-day consolidation, published CFR, WHO death decomposition) all close exactly;
  no external or remembered numbers are used anywhere.
