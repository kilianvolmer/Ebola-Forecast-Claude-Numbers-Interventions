# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-08-25 (Tuesday; supplied by the run context — no clock available)
**anchor:** 2026-08-22 — DRC national cumulative **5,514 laboratory-confirmed cases and 2,642 confirmed deaths** (CFR 47.9%), **six affected provinces**, **57 of 151 health zones (37.7%)** and 246 of 3,104 health areas, INSP situation report **N°0100**
**source_countries:** `DRC` (see §2.1 — Uganda's outbreak remains *ended*; it is priced as a neighbour at re-introduction risk)
**output:** `forecasts/spread/2026-08-25.csv` (88 data rows = 10 neighbours × 2 events × 4 horizons + 8 `ANY_NEIGHBOUR` rows)

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

---

## 1. Sources actually read (repository only, no internet, no code execution)

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series 2026-05-14 → last row **2026-08-22**. Rows used for the growth arithmetic: 3,674 (07-31), 3,973/1,801 (08-04), 4,209/1,916 (row labelled 08-08), 4,566/2,128 (08-11), 4,945/2,325 (08-15), 5,021 (08-16), 5,105/2,420 (08-17), 5,208 (08-18), 5,290/2,516 (08-19), 5,375/2,557 (08-20), plus the transposed 08-21 and 08-22 rows reconciled in §2.3. Isolation load 730 (08-15) → 782 (08-17) → 837 (08-19) → 737 (08-20) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-08-20** (5,375 confirmed / 2,557 deaths / 1,167 recovered / 737 in isolation); `insp_fallback` date **2026-08-22**, report **N°100**, `insp.cd/sitrep-n0100-mvebdb-22-08-2026/`; `insp_gap_fallbacks` pin N°094→16 Aug, N°096→18 Aug, N°099→21 Aug, N°100→22 Aug — i.e. the CSV date labels on the newest rows *are* INSP reporting days. Also the source of the column-transposition evidence in §2.3 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and **2026-07-28**: 20 confirmed, 2 deaths, **15 imported / 5 local**, 0 active contacts, 821 of 831 contacts completed 21-day follow-up, 18 recoveries, 5,465 travellers screened; **total persons tested rose 2,482 → 3,525** between the two snapshots |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily case series 2026-05-15 → **2026-07-28**; last new case **2026-06-21** (cumulative 20); 0 new cases on every day from 06-22 to 07-28 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of "**Tuesday, 28 July 2026**", "**Updated 28 days ago**" — i.e. re-scraped ≈ **25 August 2026, today** — still 20 confirmed, `latest_total_persons_tested` **3,525**. Also fixes the weekday grid: 2026-07-28 = Tuesday ⇒ 2026-08-25 is a Tuesday and 08-30 / 09-06 / 09-13 / 09-20 are Sundays |
| `data/spread-summaries/spread_summary.json` | **73 location records** (up from 50 last round). Country records **DRC** (active, last case **2026-08-22**), **Uganda** (**ended**, declared over 28 July 2026, last case 2026-06-21), France (ended), Germany. Province records Ituri (08-22), North Kivu (08-22, **714 cases / 490 deaths, CFR 68.6%, 13 of 34 zones**), Haut-Uélé (08-22, **173 cases / 77 deaths, 6 of 13 zones**), Bas Uélé (08-18, **2 of 11 zones**), Tshopo (**08-16**, 15 cases, 7 of 23 zones), South Kivu (**ended**, 05-29). Border/corridor health-zone records **Tchomia** (08-22, 54/25), **Beni** (08-22, 114/84, CFR 73.7%), **Ariwara** (**08-17 — returned from `silent` to `active`**), **Aru** (08-09), **Mahagi** (07-27), **Boga** (silent, 07-21), **Isiro** (08-22, 67/28), **Nia-Nia** (08-22, 191/107), **Mabalako** (08-22, re-introduction episode continuing). **Newly affected this round: Viadana (Bas Uélé, 08-18) and Mutwanga (North Kivu, 08-21)** |
| `data/spread-summaries/screened_reports.json` + `report_history` blocks | Newest reports ingested: **INSP daily to reporting day 2026-08-22** (SitRep N°0100); **WHO AFRO weekly external situation report 14, data as of 2026-08-16** (`2026-08-16_afro_who_reports.pdf`) — a *new, much fresher* WHO weekly than last round's report 12; **Africa CDC executive brief No. 91, 2026-08-16** |
| `data/context-summaries/context_summary.json` | WHO overall risk statement **16 August 2026**; WHO regional priority framework and readiness **16 August**; the Bangui multi-country meeting of **14–15 August**; Uganda re-introduction-risk assessment to 16 August; South Sudan risk/readiness to 26 July; Kenya to 12 July; **a new CAR risk_assessment record dated 16 August**; INSP key messages to **20 August** |
| `data/context-summaries/screened_reports.json` | Screening log: INSP files for 18, 19, 20, 21, **22** August; newest AfroWHO file `2026-08-16_afro_who_reports.pdf`; newest Africa CDC file `2026-08-16_bundibugyo_sitrep.pdf` |
| `data/npi-summaries/npi_summary.json` | DRC PoE/PoC activation, traveller volumes, alerts and body interceptions **daily to 22 August 2026**; alert-management cascade to 22 August; Uganda measures (temporary closure of official DRC crossings from 27 May, **last evidenced 19 July**; PoE screening, digital Passenger Locator Forms, holding facilities, mobile labs Bwera/Arua); 18 countries with travel measures (to 17 July); Rwanda/Canada/US/Bahrain/Jordan entry restrictions on travellers from DRC/Uganda/South Sudan; WHO/Africa CDC advice **against** border closures |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine.** PARTNERS (MBP134 + remdesivir) "under way with enrolment continuing across **five study sites**" as of 16 August; EBO-PEP post-exposure prophylaxis protocol; all confined to DRC treatment centres |
| `reasoning/2026-08-18_spread-forecast.md`, `forecasts/spread/2026-08-18.csv`, `2026-08-11.csv`, `2026-08-04.csv`, `2026-07-28.csv` | **Prior** rounds. Schema reproduced exactly. Used as a prior, not copied — every λ is re-derived below |

---

## 2. Frame

### 2.1 Affected (source) country set — `DRC` only, and why this differs from the task's default wording

My standing instruction names DRC **and Uganda** as currently affected and lists a nine-country neighbour set. The repository does not support that, and the instruction's own clause "adjust the neighbour set if this set changes" requires the adjustment:

- `spread_summary.json`'s Uganda country record is **`ended`** — the Ministry of Health declared the outbreak over on 28 July 2026; last case 21 June 2026.
- WHO's newest weekly (**16 August 2026**) records that "Uganda had recorded **31 consecutive days without a new confirmed case** since its last patient was discharged on 16 July 2026 and that all identified contacts had completed follow-up with no further cases detected", while "Uganda stay[s] among the countries assessed at **particularly high risk of importation**".
- The Uganda case series ends 2026-07-28 with zero new cases on every day since 2026-06-21, and the dashboard metadata records it as scraped "**28 days**" after its 28 July as-of date — i.e. **today, 25 August** — still showing 20 confirmed.

Therefore, exactly as in the 2026-08-04, 08-11 and 08-18 rounds:
- **source_countries = `DRC`** (single country), and the CSV keeps that value;
- **Uganda is a neighbour, not a source.** For Uganda, `imported_case` = at least one *new* laboratory-confirmed BDBV case, i.e. a **re-introduction against a cleared baseline**; its historical 20 cases do not count. `local_transmission` = ≥1 onward generation from such a re-introduction.

This preserves the row structure and comparability of the four prior rounds (88 data rows).

### 2.2 Neighbour set (10 countries) — unchanged

The union of DRC's and Uganda's land-border neighbours minus the affected set {DRC}:

**Uganda, South Sudan, Central African Republic, Rwanda, Burundi, Republic of the Congo, Tanzania, Kenya, Zambia, Angola.**

(Row order in the CSV now follows this round's risk ranking, which moves CAR above Rwanda — see §4.)

- **Kenya** is retained with the same caveat as the last three rounds: it shares no land border with the DRC and, with Uganda and South Sudan unaffected, it has no adjacency to an affected country. It is kept because it is in the task's enumerated reference set, because the repo evidences a realized long-haul-trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route) and WHO preparedness activity aimed specifically at Kenya (12 July: designated isolation units assessed, SOPs finalised "for a potential importation event"), and because dropping it discards information. It is priced as a **second-order neighbour**, below Tanzania at +4. Dropping it would remove 8 rows and lower `ANY_NEIGHBOUR` imported at +4 from 0.66 to ≈0.65.
- **Exclusions.** `spread_summary.json` carries country records for **France** (1 imported case 24 June, discharged 4 July, **no** secondary transmission, all five flight contacts cleared) and **Germany** (US humanitarian worker medevaced from Bunia to Frankfurt on 12 July, **no** secondary transmission). Both are isolated imported/medevac cases with no border adjacency → excluded as instructed; used only as evidence that international exportation is realized and that rapid isolation prevented onward spread. **Ethiopia** is a WHO Priority 2 country but shares no land border with the DRC → excluded.
- No neighbour has acquired a country record: after **14.3 weeks** there is still **no confirmed BDBV case in any of the nine non-Uganda neighbours**.

### 2.3 Anchor, and the data-quality artefacts around it

**Anchor = 2026-08-22, value 5,514 confirmed / 2,642 confirmed deaths (CFR 47.9%).**

This is a **reconciled** value, not a raw CSV read. The CSV's 2026-08-22 row reads `2642` in the *confirmed cases* column and `1200` in the *recovered* column, with deaths blank. The authoritative national source resolves it: `spread_summary.json`'s DRC record narrates "INSP's situation report **N°0100** for the reporting day of 22 August 2026 records 55 new confirmed cases nationally … the national cumulative total reaches **5,514 confirmed cases and 2,642 confirmed deaths (case fatality 47.9%)**, … 57 of the 151 health zones (37.7%) of the six affected provinces", and the metadata pins report N°100 to 22 August. Per the instruction to trust the more authoritative source on a matching date, **INSP's own narrative is used and the CSV column values on that row are discarded**.

Artefacts noted and **not** used in any arithmetic:
1. **Column transposition on four of the last seven rows.** 08-18 row: 5,208 confirmed with `2476` landing in the *recovered* column (INSP N°096: 5,208 / **2,476 deaths**). 08-21 row: `2606` in *confirmed* and `5458` in *recovered* (INSP N°099: **5,458 / 2,606**). 08-22 row: as above. 08-16 row: 5,021 confirmed with `1061` recovered and deaths blank (INSP N°094: 5,021 / **2,378 deaths**). The earlier 08-12/13/14 transpositions flagged last round persist.
2. The **2026-08-06** row (5 / 53 / 3 / 4) remains a mis-parse and the **2026-08-05** row still carries only `suspected_cases_under_investigation`.
3. The row labelled **2026-08-08** (4,209 / 1,916) is publication-day-labelled: the spread summary attributes those exact figures to INSP **N°085 for the reporting day of 7 August 2026**. Treated as the **7 August** value.
4. INSP reconciliations continue: Tshopo's cumulative was raised from 14 to 15 by a retrospective case on 19 August, and one confirmed case was added to Haut-Uélé's cumulative by data correction on 22 August (not counted among the day's 55 new confirmations, hence +56 cumulative on 55 new).

**Weekly week-ending is Sunday — verified.** WHO AFRO weekly external situation reports run … report 11 (data as of 07-26), report 12 (08-02), report 14 (**08-16**) on a strict 7-day cadence with Sunday cut-offs; the Uganda dashboard pins 2026-07-28 = Tuesday and its "28 days ago" scrape pins 2026-08-25 = Tuesday.

Horizons are the next four Sunday week-endings **on or after** forecast_date 2026-08-25:

| horizon | horizon_date (Sunday) | days_from_anchor | exposure window w_k = days/7 |
|---|---|---|---|
| +1 | 2026-08-30 | 8 | 1.1429 |
| +2 | 2026-09-06 | 15 | 2.1429 |
| +3 | 2026-09-13 | 22 | 3.1429 |
| +4 | 2026-09-20 | 29 | 4.1429 |

Probabilities are **cumulative** (event observed by the end of the week ending `horizon_date`).

**Why some calendar dates carry different probabilities than last round.** Last round's +2/+3/+4 were 2026-08-30 / 09-06 / 09-13 — this round's +1/+2/+3. For Uganda, last round gave P(by 08-30) = 0.18 with 15 days of exposure remaining from a 08-15 anchor; this round gives 0.10 for the same date with 8 days remaining. That is not an inconsistency: seven of those days have elapsed **with no importation anywhere**, so the residual window is roughly half as long. Only the **+4 column** (a new, later date) is directly comparable with the prior round's +4 as a statement about "four weeks ahead"; that comparison is tabulated at the end of §4.

---

## 3. Evidence that drives the export hazard (all traced to §1 files)

### 3.1 Source-side pressure: the first weekly *decline* in confirmations — but no decline in export-relevant geography

- Confirmed cases by INSP reporting day: **8 Aug 4,294 → 15 Aug 4,945 (+651, 93.0/day) → 22 Aug 5,514 (+569, 81.3/day)**. That is the **first week-on-week fall in confirmations of the outbreak, −12.6%**, against the previous round's +20.4%.
- The daily series behind it (INSP N°094–N°0100): 16 Aug **76**, 17 Aug **84**, 18 Aug **103**, 19 Aug **81**, 20 Aug **85**, 21 Aug **83**, 22 Aug **55**.
- WHO (data as of 16 August, report 14) does **not** read this as a turn: "the outbreak has **not yet entered a clear declining phase**", its "seven-day moving average exceeding **90 confirmed cases per day** during the first 95 days of reporting — substantially higher than the 2014–2016 West Africa and 2018–2020 DRC outbreaks over comparable periods", with the crude CFR rising **45.9% → 47.4%** (INSP: 47.9% on 22 August).
- **Geography kept expanding through the anchor week**: 55 zones (13 Aug) → **56 (18 Aug, Viadana, Bas Uélé)** → **57 of 151 (21 Aug, Mutwanga, North Kivu)**. Distribution on 22 August: Ituri 28/36, North Kivu 13/34, Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34, Bas Uélé 2/11.

### 3.2 The single most important finding: transmission has **redistributed toward the borders**

WHO's 21-day comparison (21 days to 16 August vs the preceding 21 days) is the newest authoritative decomposition in the repo, and it points the wrong way for the neighbours even as the national total flattens:

- National: cases **+7.4%**, deaths **+2.7%**.
- **Ituri (the interior epicentre): cases −4.8%, deaths −12.6%.**
- **North Kivu: cases +72.4%, deaths +82.1%** — the province facing Uganda (Kasindi, Rwenzori) and, further south, Rwanda.
- **Haut-Uélé: cases +156.4%, deaths +100.0%** — the largest relative increase in the country, and the province facing South Sudan.
- Health-zone level: declines in the established interior foci **Mongbwalu (−61.5%)** and **Nizi (−34.8%)** against increases in **Beni (+226.7%)**, **Wamba (+281.8%)**, **Fataki (+246.7%)**, **Isiro (+150.0%)**, **Katwa (+71.6%)**, Bunia (+24.9%) and Rwampara (+31.5%).
- WHO's own conclusion: "a **redistribution of transmission** alongside continued geographic expansion", and the response "must … establish capacity **ahead of** transmission in newly affected and high-risk areas".

Confirmed by the provincial counters at the anchor: North Kivu **588 → 714 confirmed (+21.4%) in the 8 days** to 22 August and Haut-Uélé **138 → 173 (+25.4%) in 7 days**, both far above the national +11.5% over the same window. **This is why the national flattening does not translate into lower spillover risk this round.**

### 3.3 Uganda-facing front: cooling at West Nile, heating at Kasindi/Rwenzori

- **Tchomia** (Lake Albert, Uganda border): 1 new case on 22 August → **54 confirmed / 25 deaths** (CFR 46.3%); **last case is the anchor day itself**. WHO names the Bunia–Tchomia (Lake Albert) corridor.
- **Beni** (Beni–Kasindi corridor to Uganda): 6 new cases on 22 August → **114 confirmed / 84 deaths, CFR 73.7%**; WHO measures it at **+226.7% over 21 days** — the fastest-growing named health zone in the country.
- **Mutwanga (North Kivu) became newly affected on 21 August**, its index detection being a **community death confirmed by post-mortem swab** (1 case, 1 death, CFR 100%), INSP not stating how the disease reached it. *That Mutwanga sits on the Rwenzori axis toward Uganda's Bundibugyo/Kasese side is static border geography — a structural prior, §7.*
- **Mabalako** recorded a further case on 22 August, continuing the re-introduction episode that opened on 12 August 60 days after its closed single-case episode — direct evidence of chains found late in North Kivu.
- **Ariwara returned from `silent` to `active`** with 1 new case on **17 August** (8 confirmed / 2 deaths) — INSP records this as resuming the same episode, not a new one, and does not state how the case was acquired.
- Against that: **Mahagi is still at 4 confirmed cases with its last case on 27 July — 26 days before the anchor**; **Aru's last case is 9 August (13 days)**; **Boga remains silent (21 July)**. WHO's 21-day list of zones with no case includes Adja, Ariwara, Boga and Kambala (as of 16 August, before Ariwara's 17 August case).
- Net: the West Nile axis (Mahagi/Aru/Ariwara) has cooled to a trickle, while the **Kasindi/Rwenzori axis (Beni, Mutwanga, Mabalako, Butembo 137/106 CFR 77.4%, Katwa 342/229 CFR 67.0%) has become the hottest cross-border-facing front in the outbreak.**

### 3.4 South Sudan-facing front: a confirmed body intercepted at a Haut-Uélé control point

This is the sharpest new operational signal of the round.

- **On 17 August a dead body was intercepted at the PK6 Saplast barrier (Isiro health zone, Haut-Uélé), was swabbed and tested POSITIVE.** Infectious remains were in transit through a Haut-Uélé point of control and were caught — but the catch rate is the issue (below).
- **On 21 August a dead body was intercepted at the Sans Plainte point of control (Ombayi health area, Ariwara health zone)** and taken to the Ariwara morgue for swabbing (100% swabbed). Ombayi is the same crossing from which the body of a Sudanese national in transit to Uganda for burial was notified and validated but **not** swabbed on 4 August.
- **On 18 August two dead bodies were intercepted on the Watsa road (Aru health zone)**, of which **one** was swabbed (negative result); the other was not.
- Haut-Uélé grew **+156.4% over 21 days** (WHO), reaching **173 confirmed / 77 deaths (CFR 44.5%) across 6 of 13 zones**, with **Isiro active to 22 August** (67/28) and Wamba at +281.8%.
- **Its border-interception network is the weakest in the country and is on strike.** Activation was 28.9% (11 of 38 priority points, only 5 of 11 reporting) on 17 August and 36.4% on 18 August; on **21 August six points of control (Dusu, Apodo, Aungba, PK6 Route Niangara, Gossamu, Magambe) were on strike for lack of remuneration of the providers**, and on **22 August five were still on strike** with provincial report completeness at **5 of 11**. The strike has now run continuously from 15 to 22 August.
- **Aba and Doruma**, the Haut-Uélé health zones on the South Sudan frontier, "remained only in alert mode, without confirmed cases" — INSP, **13 July**, with **no later update anywhere in the repository**. That is the closest available leading indicator for South Sudan; it is still negative, but it is now **40 days stale**.
- WHO (26 July, reaffirmed in substance 16 August) names South Sudan with Uganda — and now CAR — at **high risk of importation** via the Ariwara–Aru–Mahagi corridor "onward to Eastern Equatoria State".

### 3.5 The CAR-facing front, and WHO's explicit re-tiering of CAR

- **WHO, 16 August 2026:** "**Uganda, South Sudan and the Central African Republic** remaining at **particularly high risk of importation** given their proximity, established cross-border population movements and connectivity along major mobility corridors." A dedicated CAR risk_assessment record repeats it: "WHO judges the Central African Republic to be at particularly high risk of importation of Bundibugyo virus disease, **together with Uganda and South Sudan**". **This is the first time CAR appears in that tier anywhere in the repo** and it is the single most authoritative neighbour-side change of the round.
- The mechanism is now two-zone rather than one: **Bas Uélé reached 2 of its 11 health zones** — Buta (12 August, a male in his twenties, symptom onset **1 August**, confirmed as a community death by post-mortem swab: an **11-day detection lag**) and **Viadana (18 August**, the province's second case, a **living** case from 1 positive of 2 samples analysed, positivity 50.0%, with an infection-prevention ring opened). WHO names Buta among seven health zones reporting cases for the first time and confirms the sixth province.
- Countervailing: **Buta has had no second case since 12 August (10 days at the anchor)**; Viadana's index case was detected **alive**, a better detection signature than a post-mortem swab; the province's alert data, unavailable on 13–14 August, are now flowing — **all six provinces reported alerts on 18, 20, 21 and 22 August**; **CAR now holds a completed repeat readiness assessment** (it joined that list between 2 and 16 August) and retains an ongoing WHO regional preparedness deployment; and on **14–15 August CAR hosted the Bangui meeting** convened by WHO, Africa CDC and CEMAC at which CAR, DRC, the Republic of the Congo, South Sudan and Uganda "identified priority risk corridors and developed a **draft multi-country collaboration framework and operational plan for cross-border preparedness**".
- *That Buta and Viadana are a few hundred kilometres inside Bas Uélé rather than on the CAR frontier is static geography — a structural prior, §7 — and is the main reason λ_CAR is 0.026 rather than 0.04.*

### 3.6 Rwanda-facing districts: still quiet immediately, hot two provinces deep

- **Goma ended** (last case 25 May); **South Kivu ended** (29 May) with **no remaining active contacts** as of 15 August; **Lubero is still at 1 case, last confirmed 2 August — 20 days**. The southward push toward Goma has now failed to develop across three consecutive rounds.
- But North Kivu is the outbreak's growth engine: **714 cases / 490 deaths, CFR 68.6% (the country's highest, indicating late detection), 13 of 34 zones, last case 22 August**, +72.4% cases and +82.1% deaths over 21 days, with Katwa, Butembo, Beni, Mabalako and now Mutwanga all active. WHO still names **Butembo–Beni–Goma** as the corridor connecting the epicentre to major population centres, with Goma the funnel toward Rwanda.
- North Kivu's **screening refusals reached their highest recorded levels** in the anchor week: 2,373 (**3.07%**) on 16 August and 2,820 (**3%**) on 22 August, "with persisting rumours about the origin of the disease among the reasons for refusal"; **only five of 18 North Kivu PoE providers had been paid** on 19 August.

### 3.7 The riverine / western corridor toward the Republic of the Congo

- **WHO, 16 August:** "**Tshopo, and particularly the Kisangani transport hub, is of particular concern because of its connectivity with other parts of the country and the potential for longer-distance dissemination towards Kinshasa.**" That is the clearest in-repo statement of the western/riverine pathway to date.
- Against it: **Tshopo has reported no new confirmed case since 16 August** — none on 19, 20, 21 or 22 August — and stands at 15 cumulative cases across 7 of 23 zones after the 19 August harmonisation. The Kisangani boat death (departed 19–21 July) is now ~33 days old with **no downstream confirmation**; "Fleuve sans Ebola" trained 85 river shipowners on 3–4 August; isolation capacity is being built at Kabondo, Madula and the Simisimi ETC.
- Tshopo's border network remains thin: 35% activation with 57.1% completeness in mid-August, **17 of 22 planned points activated on 19 August with "no isolation facility at its points of control"**, and 17 of 22 reporting on 22 August.
- **The Republic of the Congo is now materially better prepared:** it holds a **completed repeat readiness assessment** (joining the list between 2 and 16 August) and was one of the five countries at the **Bangui meeting of 14–15 August**. Kinshasa still reports no cases.

### 3.8 Border interception nationally: a genuine recovery, with two persistent holes

- **National PoE/PoC activation recovered sharply after the mid-August trough**: 87.9% (94/107) on 15 and 16 August → 76.7% on 17 August → 92.1% on 18 August → **98.7% on 19 August** → **100% on 20 August** → 98.1% on 21 August.
- Traveller volumes are enormous and screening coverage high: **313,381 people on 19 August (98.3% screened)**, 303,830 on 20 August (98.6%), **318,703 on 21 August (98.6%)**, 246,466 on 22 August (97.6%).
- **Hole 1 — Ituri's strategic points.** Only **1 of 11 strategic points of entry and control (9.09%)** functioned without interruption on 20, 21 and 22 August, unchanged since 9 August, even though reporting completeness reached 60 of 60 sites.
- **Hole 2 — the Haut-Uélé payment strike** (§3.4), which has removed five to six of that province's ten-to-eleven functioning points from service for eight consecutive days on the frontier that faces South Sudan.
- Also: report completeness fell to **5 of 9 points in South Kivu** and 5 of 11 in Haut-Uélé on 22 August; "weak screening … where uniformed personnel were not involved" persists; and INSP's research pillar attributes the outbreak's interprovincial and cross-border spread to "uncontrolled movements of patients and of dead bodies, a large number of **uncontrolled border crossing points**, and **corruption at intra-provincial and inter-provincial control points**".

### 3.9 Detection quality: materially better than last round

- **All six affected provinces transmitted alert data on 18, 20, 21 and 22 August** — against four provinces (Bas Uélé and Tshopo absent) in the previous anchor week.
- Alert cascade on 22 August: **1,164 alerts, 1,109 (95.3%) verified, 212 (19.1%) validated as suspected cases, 198 (93.4%) investigated, 123 transferred**. On 21 August **all 345 validated suspected cases were investigated (100%)**. WHO notes alert volume fell 25.2% from 9 to 16 August "while investigation performance remained very high" (99.3% of validated suspected cases investigated on 16 August).
- **National contact follow-up reached 85.5% on 20 August**, which INSP records as "corresponding to the 85% threshold" — the first time in this series that the follow-up indicator is not below its threshold. Investigation of validated suspected cases was 79.4% the same day.
- This cuts two ways and is priced accordingly: better detection **raises** P(*observed* importation) for a given true arrival rate, but it also **lowers** the residual undetected-arrival pool that drives `local_transmission`.

### 3.10 Realized importation precedent — still the strongest dampener

- **Uganda: 15 imported and 5 local confirmed cases**, five documented pathways including a truck driver on the DRC–Uganda international route. Importations clustered ~11 May – 19 June and then **stopped**: **zero** importations into Uganda in the **8.86 weeks (62 days)** from 21 June to 22 August, while DRC border-zone transmission continued throughout and Uganda kept testing (total persons tested 2,482 → **3,525**).
- **Zero** confirmed importations into any of the other nine neighbours over the **14.29 weeks** from 14 May to 22 August ≈ **128.6 country-weeks with 0 events**. A rule-of-three bound puts the 95% upper limit on the *average* per-country weekly hazard at ≈3/128.6 ≈ **0.023**, with a central value well below 0.01.
- **France** 1 imported case, recovered and discharged 4 July, **no** secondary transmission, all five flight contacts cleared; **Germany** 1 medevac, **no** secondary transmission. **No new country has reported a case since Germany on 12 July** — 41 days before the anchor.

### 3.11 Countervailing measures and preparedness (dampeners)

- **Uganda:** temporary closure of official DRC crossings from 27 May, last evidenced in force **19 July** (no later update — an uncertainty, §7); nationwide alert management, community-based surveillance and surveillance for non-trauma deaths; PoE screening with **mandatory digital Passenger Locator Forms** and **holding facilities**; **two mobile laboratories at Bwera (Kasese) and Arua City** with <24 h turnaround backed by CPHL Wandegeya and UVRI Entebbe; four operational laboratories; National and District Task Forces in all 31 high-risk districts; regional EOCs at Fort Portal, Arua, Yumbe, Kampala, Kabale and Hoima; **all 831 contacts closed**.
- **Regional preparedness (WHO, 16 August — 6 days before the anchor, versus 13 days last round):** readiness-assessment coverage **31 of 47 Member States (66%)**; **repeat readiness assessments now completed by eight high-priority countries — Angola, the Central African Republic, South Sudan, Tanzania, Kenya, the Republic of the Congo, Rwanda and Zambia** (up from six on 2 August, CAR and RoC being the additions); regional deployments continuing in **Burundi, CAR, DRC and South Sudan**.
- **The Bangui meeting, 14–15 August:** WHO, Africa CDC and CEMAC convened **CAR, DRC, the Republic of the Congo, South Sudan and Uganda**, which "identified priority risk corridors and developed a draft multi-country collaboration framework and operational plan for cross-border preparedness". Four of the ten neighbours are direct beneficiaries.
- **Rwanda** maintains entry restrictions on travellers who had been in DRC/Uganda/South Sudan; 18 countries maintain travel measures (to 17 July). WHO and Africa CDC continue to advise **against** border closures, recommending open borders with strengthened PoE screening, referral, traveller sensitisation and contact follow-up around **Mahagi, Aru and Ariwara**.
- **Burundi is the only Priority 1B country not on the repeat-readiness-assessment list and was not at Bangui** — a mild upward factor that offsets its otherwise quiet frontier.
- **No licensed BDBV vaccine.** Only PARTNERS (MBP134, remdesivir and their combination, enrolling across **five study sites**) and EBO-PEP, all confined to DRC treatment centres. A neighbour cannot ring-vaccinate around an importation — this raises P(local | imported) but not P(imported).

### 3.12 Authoritative overall risk levels (calibration ceiling/floor)

- PHEIC 16 May: **low globally, high regionally**.
- WHO's standing framework (7–14 June, not revised): DRC national risk **very high**; risk for **countries sharing land borders with the affected countries HIGH** "because of intense cross-border population movement, porous borders, insecurity and the expanding geographic spread"; other African-region and global risk **low**.
- **WHO, 16 August 2026 (newest authoritative statement in the repo):** "the risk of further geographic spread **within** the Democratic Republic of the Congo remains **very high** and the risk of **cross-border spread remains elevated**"; "continued transmission in the east and north-east increases the likelihood of cross-border movements of infected persons, **Uganda, South Sudan and the Central African Republic remaining at particularly high risk of importation**".
- WHO regional priority tiers (unchanged since 7 June): **1A** DRC, Uganda; **1B** South Sudan, Burundi, Rwanda; **2** Angola, CAR, Republic of the Congo, Ethiopia, Kenya, Tanzania, Zambia; **3** all others. Note the tension this round: WHO's **16 August named-country list** (Uganda, South Sudan, CAR) now diverges from the **7 June tier list** (which puts CAR in Priority 2 below Burundi and Rwanda). Where they disagree I follow the **newer, dated, explicitly importation-focused statement** — that is the whole basis of the CAR upgrade in §4.
- Named corridors: **Ariwara–Aru–Mahagi** → Uganda's West Nile and onward to **Eastern Equatoria (South Sudan)**; **Bunia–Nizi–Mahagi**; **Bunia–Tchomia (Lake Albert)**; **Beni–Kasindi**; internally **Bunia–Mongbwalu–Wamba–Isiro**, **Bunia–Komanda–Mambasa–Nia-Nia–Kisangani** and **Butembo–Beni–Goma**.

---

## 4. Method: constant weekly hazard → cumulative probability (arithmetic by hand)

For each neighbour I set a **constant weekly hazard λ** of a *detected, laboratory-confirmed* imported BDBV case and accumulate over the true exposure window:

> **P(imported by +k) = 1 − (1 − λ)^{w_k}**, w_k = days_from_anchor / 7 = 1.1429 / 2.1429 / 3.1429 / 4.1429.

A constant λ is retained. The national weekly count fell 12.6% for the first time (§3.1), but the **export-relevant** provinces moved the other way (North Kivu +72.4%, Haut-Uélé +156.4% over 21 days), so a declining λ is not supported; equally, WHO's "not yet a clear declining phase" does not support an increasing one. Constant λ, with the level itself set from the redistribution evidence, is the defensible choice.

**Calibration of the λ scale (evidence, not memory):**
1. **Floor:** 0 detected importations in ≈128.6 country-weeks for the nine non-Uganda neighbours (§3.10) → rule-of-three 95% bound on the *average* per-country weekly rate ≈0.023, central value well under 0.01.
2. **Uganda's own record:** 15 importations in ~6 weeks with an open/closing border, then **0 in 8.86 weeks** with screening, PLFs and two border mobile laboratories running. λ_Uganda = 0.090 implies P(≥1 in 8.86 weeks) = 1 − 0.910^8.857 = 1 − e^(−0.83532) = 1 − 0.43378 = **0.566**, so observing zero had ≈43% probability — consistent, and it is why λ_Uganda is not pushed to 0.11.
3. **Ceiling:** WHO's 16 August "particularly high risk of importation" for Uganda, South Sudan and CAR, and its "cross-border spread remains elevated".
4. Everything between is scaled by (a) WHO's newest named-risk statement, then the priority tier, (b) whether the DRC province across that border has active transmission and how fast it is growing, (c) days since the last case in the nearest affected health zone, (d) evidenced PoE functionality and readiness on both sides.

For **local_transmission**:

> **P(local by +k) = P(imported by +k) × c_k**,

where c_k is the probability that, given a detected importation inside the window, at least one **onward generation** is also established and detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact-follow-up and 42-day "twice the maximum incubation period" rules — plus confirmation delay) must fit inside the window. Baseline **c = 0.09 / 0.17 / 0.23 / 0.28**, adjusted **up** for weak-detection/weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity or a completed repeat readiness assessment (Kenya, Rwanda, Tanzania, and this round the Republic of the Congo). The empirical anchor is the contrast in §3.10: Uganda's importations generated 5 local cases and 4 health-worker infections in a weak-IPC private-clinic setting, whereas France and Germany generated none. **c_k itself is a structural prior** (no in-repo estimate exists); the absence of any licensed BDBV vaccine is the reason it is not pushed lower at +3/+4.

### Per-neighbour assessment, λ, and numbers

**1. Uganda — highest (λ = 0.090/wk → 0.10 / 0.18 / 0.26 / 0.32).** *(prior round λ 0.088; prior +4: 0.32)*
Still the only country in the set with **realized land importation** (15 imported cases, five documented pathways including long-haul trucking), and all four WHO-named international corridors point at it. Upward this round: **Tchomia active on the anchor day itself** (54/25 on the Lake Albert crossing); **Beni active on the anchor day** at 114/84 with CFR 73.7% and WHO-measured **+226.7% over 21 days** — the fastest-growing named zone in the outbreak, on the Beni–Kasindi route; **Mutwanga newly affected 21 August via a post-mortem-confirmed community death**; **Mabalako's re-introduction still producing cases on 22 August**; **Ariwara back from silent to active (17 August)**; North Kivu +72.4% overall with record screening refusals (3.07%) and only 5 of 18 PoE providers paid; Ituri's strategic points still 1 of 11. Downward: **Mahagi 26 days quiet and Aru 13 days quiet**, so the West Nile axis has cooled markedly; national confirmations fell 12.6%; the national PoE network was restored to 98–100% activation on 19–21 August with 300,000+ travellers screened daily at ~98.5%; contact follow-up reached the 85% threshold; and Uganda has now run **8.86 weeks with zero importations** while operating the most sensitive detection in the set and continuing to test (3,525 persons tested). Net λ 0.088 → **0.090**.
Cumulative unrounded: ln(0.910) = −0.0943107; ×1.1429 = −0.107797 → 1 − 0.897810 = **0.10219**; ×2.1429 = −0.202094 → 1 − 0.817018 = **0.18298**; ×3.1429 = −0.296405 → 1 − 0.743486 = **0.25651**; ×4.1429 = −0.390716 → 1 − 0.676573 = **0.32343** → **0.10 / 0.18 / 0.26 / 0.32**.
`local_transmission`, c = 0.09/0.17/0.23/0.28 (baseline: cleared contacts, mobile labs and ETU capacity, offset by the precedent that onward transmission *did* occur there): 0.00920 / 0.03111 / 0.05900 / 0.09056 → **0.01 / 0.03 / 0.06 / 0.09**.

**2. South Sudan — second (λ = 0.064/wk → 0.07 / 0.13 / 0.19 / 0.24).** *(prior λ 0.060; prior +4: 0.23)*
The province facing it recorded the **largest relative increase in the country (+156.4% cases, +100.0% deaths over 21 days)**, reaching 173 confirmed / 77 deaths across 6 of 13 zones with Isiro active to the anchor day and Wamba at +281.8%. Three fresh interception events sit directly on its corridor: a body swabbed at the **PK6 Saplast barrier (Isiro) on 17 August that tested POSITIVE**; a body intercepted at the **Sans Plainte point of control (Ombayi, Ariwara) on 21 August**; and **two bodies on the Watsa road (Aru) on 18 August, of which one was swabbed** (negative). Its border network is the country's weakest and has been **on strike since 15 August**, with five to six of ten-to-eleven functioning points out of service and provincial report completeness at 5 of 11 on 22 August; activation 28.9–36.4%. WHO (16 August) keeps South Sudan among the three countries at **particularly high risk of importation** via the Ariwara–Aru–Mahagi corridor "onward to Eastern Equatoria State". Holding it down: **Aba and Doruma remain in alert mode without confirmed cases** (statement now 40 days old); 14.3 weeks with zero regional importations; South Sudan has a completed repeat readiness assessment, a tabletop exercise, two assessed treatment units, 80+ trained frontline workers in Juba, an ongoing regional deployment and now the **Bangui framework**; and the Isiro body was, after all, *caught and swabbed*. λ 0.060 → **0.064**.
Cumulative unrounded: ln(0.936) = −0.0661396 → 0.07280 / 0.13214 / 0.18768 / 0.23967 → **0.07 / 0.13 / 0.19 / 0.24**.
`local_transmission`, c = 0.13/0.23/0.31/0.37 (raised: weak peripheral IPC in the Equatorias, partly offset by Juba capacity and Bangui): 0.00947 / 0.03039 / 0.05818 / 0.08868 → **0.01 / 0.03 / 0.06 / 0.09**.

**3. Central African Republic — third, and the largest upgrade of the round (λ = 0.026/wk → 0.03 / 0.05 / 0.08 / 0.10).** *(prior λ 0.017; prior +4: 0.07)*
**WHO on 16 August names CAR, for the first time in the repo, alongside Uganda and South Sudan as at "particularly high risk of importation".** That statement is dated, explicitly importation-focused and newer than the 7 June priority tiers that place CAR in Priority 2 below Burundi and Rwanda; per the reconciliation rule I follow the newer authoritative statement, and CAR therefore moves above Rwanda and Burundi. The mechanism has also thickened: **Bas Uélé reached 2 of 11 health zones** with **Viadana newly affected on 18 August** after Buta's index community death of 12 August (symptom onset 1 August — an 11-day detection lag). Held back from a larger move: **Buta has had no second case in 10 days**; Viadana's case was detected **alive**, and an IPC ring was opened there; the province is now transmitting alert data (all six provinces reported on 18/20/21/22 August); **CAR has completed a repeat readiness assessment**, retains a regional deployment, and **hosted the Bangui meeting of 14–15 August** that produced the draft multi-country cross-border framework; CAR's own detection capacity truncates the *detected*-importation event; and the distance from Buta/Viadana to the frontier is static geography (§7). λ 0.017 → **0.026**.
Cumulative unrounded: ln(0.974) = −0.0263439 → 0.02966 / 0.05489 / 0.07948 / 0.10341 → **0.03 / 0.05 / 0.08 / 0.10**.
`local_transmission`, c = 0.15/0.26/0.34/0.40 (highest in the set — weakest detection and IPC, insecurity — but trimmed from last round's 0.16/0.27/0.35/0.41 for the completed repeat readiness assessment and Bangui): 0.00445 / 0.01427 / 0.02702 / 0.04136 → **0.01 / 0.01 / 0.03 / 0.04**.

**4. Rwanda — fourth (λ = 0.024/wk → 0.03 / 0.05 / 0.07 / 0.10).** *(prior λ 0.023; prior +4: 0.09)*
Its immediately adjacent DRC districts remain quiet: **Goma ended** (25 May), **South Kivu ended** (29 May, no active contacts), **Lubero still at one case since 2 August (20 days)** — the southward push has failed to develop across three rounds. But North Kivu is the outbreak's growth engine: **714 cases across 13 of 34 zones, last case 22 August, CFR 68.6% (the country's highest, indicating late detection), +72.4% cases and +82.1% deaths over 21 days**, with Katwa (342/229), Butembo (137/106, CFR 77.4%), Beni, Mabalako's re-introduction and Mutwanga's post-mortem index case all active, **record screening refusals (3.07% on 16 August, 3% on 22 August)** and only 5 of 18 PoE providers paid on 19 August. WHO still names Butembo–Beni–Goma as the corridor to major population centres, with Goma the funnel to Rwanda. Rwanda is Priority **1B**, has a shared contingency plan, maintains **entry restrictions** on travellers from DRC/Uganda/South Sudan and holds a completed repeat readiness assessment; WHO's 16 August statement does **not** name it among the countries at particularly high importation risk. λ 0.023 → **0.024**.
Cumulative unrounded: ln(0.976) = −0.0242926 → 0.02738 / 0.05071 / 0.07350 / 0.09572 → **0.03 / 0.05 / 0.07 / 0.10**.
`local_transmission`, c = 0.07/0.14/0.19/0.24 (lowered: 1B, plan, entry restrictions, repeat assessment): 0.00192 / 0.00710 / 0.01396 / 0.02297 → **0.01 / 0.01 / 0.01 / 0.02**.

**5. Burundi — fifth (λ = 0.014/wk, unchanged → 0.02 / 0.03 / 0.04 / 0.06).** *(prior λ 0.014; prior +4: 0.06)*
Land border only with **South Kivu, where the episode ended on 29 May** and which had **no active contact** as of 15 August; the Tshopo-imported-death cohort that once re-seeded the province is fully resolved. Offsetting: the Ruzizi/Uvira axis carries enormous traffic that had been **100% screened** (84,432 people declared checked in South Kivu on 19 and 21 August, all nine points activated), but **provincial report completeness fell to 5 of 9 points on 22 August**; a WHO regional preparedness deployment to Burundi remains ongoing; and Burundi is the **only Priority 1B country absent from the eight-country repeat-readiness list and absent from Bangui**. Priority **1B**. λ **0.014** unchanged — the completeness drop and the readiness gap offset the continued absence of any South Kivu transmission. (The density of the Uvira–Bujumbura pair specifically is a structural prior.)
Cumulative unrounded: ln(0.986) = −0.0140989 → 0.01599 / 0.02976 / 0.04334 / 0.05674 → **0.02 / 0.03 / 0.04 / 0.06**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.00160 / 0.00536 / 0.01084 / 0.01702 → **0.01 / 0.01 / 0.01 / 0.02**.

**6. Republic of the Congo — sixth (λ = 0.011/wk, unchanged → 0.01 / 0.02 / 0.03 / 0.04).** *(prior λ 0.011; prior +4: 0.04)*
Upward: **WHO on 16 August singles out Tshopo and "particularly the Kisangani transport hub" as of particular concern "because of its connectivity with other parts of the country and the potential for longer-distance dissemination towards Kinshasa"** — the strongest in-repo articulation of the riverine pathway; Tshopo's PoE network remains thin (17 of 22 planned points activated, **no isolation facility at any of its points of control**, 35% activation with 57.1% completeness earlier in the window). Downward and of equal weight: **Tshopo has reported no new confirmed case since 16 August**, six days before the anchor, and stands at 15 cumulative cases; the Kisangani boat death is ~33 days old with no downstream confirmation; "Fleuve sans Ebola" trained 85 river shipowners and isolation capacity is being built at Kabondo, Madula and Simisimi; **RoC now holds a completed repeat readiness assessment** and **attended the Bangui meeting** as one of the five framework countries; and the route to Brazzaville still requires Kisangani → Kinshasa → the Pool, with **Kinshasa reporting no cases** and barge transit slow (structural prior). λ **0.011** unchanged, deliberately kept below CAR's.
Cumulative unrounded: ln(0.989) = −0.0110609 → 0.01256 / 0.02342 / 0.03417 / 0.04478 → **0.01 / 0.02 / 0.03 / 0.04**.
`local_transmission`, c = 0.10/0.18/0.24/0.29 (trimmed from 0.25/0.30 for the repeat readiness assessment and Bangui): 0.00126 / 0.00422 / 0.00820 / 0.01299 → **0.01 / 0.01 / 0.01 / 0.01**.

**7. Tanzania — seventh (λ = 0.007/wk, unchanged → 0.01 / 0.01 / 0.02 / 0.03).** *(prior +4: 0.03)*
Borders the DRC across Lake Tanganyika — far from all six affected provinces, and the nearest DRC border province (South Kivu) has no transmission and no active contacts — plus Uganda, Rwanda, Burundi and Zambia, none of them currently affected. WHO Priority **2** and one of the eight high-priority countries with a **completed repeat readiness assessment**. Its role as a large regional transport hub (Kigoma–Kalemie, the Central Corridor) is a structural prior. λ unchanged.
Cumulative unrounded: ln(0.993) = −0.0070246 → 0.00800 / 0.01494 / 0.02184 / 0.02869 → **0.01 / 0.01 / 0.02 / 0.03**.
`local_transmission`, c = 0.07/0.14/0.19/0.24: 0.00056 / 0.00209 / 0.00415 / 0.00689 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**8. Kenya — eighth (λ = 0.0058/wk, unchanged → 0.01 / 0.01 / 0.02 / 0.02).** *(prior +4: 0.02)*
**No land border with the DRC**; exposure is strictly second-order, because both relevant intermediaries — Uganda and South Sudan — are unaffected. Retained above the far southern/western neighbours because the repo evidences the trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route), because air exportation is realized (France, Germany), and because WHO assessed Kenya's designated isolation units and finalised SOPs "for a potential importation event" (12 July) and Kenya holds a completed repeat readiness assessment. λ held at 0.0058 (last round's nudge for source-side acceleration is not repeated now that national confirmations have flattened), preserving its ranking below Tanzania (0.0238 vs 0.0287 at +4). WHO Priority **2**.
Cumulative unrounded: ln(0.9942) = −0.0058169 → 0.00663 / 0.01239 / 0.01812 / 0.02381 → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.06/0.12/0.17/0.21 (lowest: assessed isolation units + finalised SOPs + repeat assessment): 0.00040 / 0.00149 / 0.00308 / 0.00500 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**9. Zambia — ninth (λ = 0.005/wk, unchanged → 0.01 / 0.01 / 0.02 / 0.02).** *(prior +4: 0.02)*
Border with DRC's Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** across the repo's 73 spread records, and ~1,500–2,000 km from Ituri. The mechanism is the mining/trucking circuit INSP repeatedly names ("artisanal mining activities" among the factors favouring transmission), with **Nia-Nia / PK 51** as the outbreak's mining epicentre — still active, **191 confirmed cases / 107 deaths, last case 22 August** — and still the acknowledged source of the Wamba, Gombari and Bafwasende extensions. A real but indirect labour-circuit link (the Kasumbalesa crossing itself is a structural prior). WHO Priority **2**, with a completed repeat readiness assessment. λ unchanged.
Cumulative unrounded: ln(0.995) = −0.0050125 → 0.00571 / 0.01068 / 0.01563 / 0.02055 → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.00057 / 0.00192 / 0.00391 / 0.00617 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**10. Angola — lowest (λ = 0.003/wk, unchanged → 0.01 / 0.01 / 0.01 / 0.01).** *(prior +4: 0.01)*
Border with Kongo Central / Kwango / Lunda — none affected; the greatest distance from active transmission in the set. WHO Priority **2** and one of the eight countries with a completed repeat readiness assessment.
Cumulative unrounded: ln(0.997) = −0.0030045 → 0.00343 / 0.00642 / 0.00940 / 0.01237 (the first three below the 0.01 reporting floor, reported at the floor) → **0.01 / 0.01 / 0.01 / 0.01**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.00034 / 0.00116 / 0.00235 / 0.00371 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

### Change versus the prior round (2026-08-18)

Compared on the **+4 column** (four weeks ahead of each round's own anchor), the only like-for-like comparison; the calendar-date effect is explained in §2.3.

| neighbour | prior λ | this λ | prior +4 imported | this +4 | driver of the change |
|---|---|---|---|---|---|
| Uganda | 0.088 | **0.090** | 0.32 | **0.32** | Tchomia + Beni active on the anchor day, Beni **+226.7%/21 d**, **Mutwanga newly affected 21 Aug**, Mabalako still producing cases, Ariwara reactivated — **offset by** Mahagi 26 d / Aru 13 d quiet, PoE restored to 98–100%, and 8.86 weeks with zero importations |
| South Sudan | 0.060 | **0.064** | 0.23 | **0.24** | Haut-Uélé **+156.4%/21 d**; **a body swabbed POSITIVE at the PK6 Saplast control point (Isiro) on 17 Aug**; body intercepted at Sans Plainte/Ombayi 21 Aug; two bodies on the Watsa road (Aru) 18 Aug; **PoE strike running 15–22 Aug**, completeness 5/11 — offset by Bangui, repeat readiness assessment, Aba/Doruma still clear |
| **Central African Republic** | 0.017 | **0.026** | 0.05→0.07 | **0.10** | **WHO 16 Aug names CAR with Uganda and South Sudan at "particularly high risk of importation"**; **Viadana newly affected 18 Aug** (Bas Uélé now 2/11) — partly offset by the Bangui framework CAR hosted, its new repeat readiness assessment, and 10 quiet days at Buta |
| Rwanda | 0.023 | **0.024** | 0.09 | **0.10** | North Kivu **+72.4% cases / +82.1% deaths per 21 d**, 13/34 zones, CFR 68.6%, record 3.07% screening refusals — offset by Goma/South Kivu ended and Lubero stalled at one case for 20 days |
| Burundi | 0.014 | **0.014** | 0.06 | **0.06** | South Kivu still silent, but its PoE report completeness fell to 5 of 9 and Burundi is the only 1B country with no repeat readiness assessment and no Bangui seat |
| Republic of the Congo | 0.011 | **0.011** | 0.04 | **0.04** | WHO's new **Kisangani → Kinshasa** warning offset almost exactly by **six quiet days in Tshopo**, RoC's new repeat readiness assessment and its Bangui participation |
| Tanzania | 0.007 | **0.007** | 0.03 | **0.03** | unchanged |
| Kenya | 0.0058 | **0.0058** | 0.02 | **0.02** | still second-order; last round's acceleration nudge not repeated |
| Zambia | 0.005 | **0.005** | 0.02 | **0.02** | unchanged |
| Angola | 0.003 | **0.003** | 0.01 | **0.01** | unchanged |
| **ANY_NEIGHBOUR** | — | — | 0.63 | **0.66** | net of the above, mostly the CAR upgrade |

---

## 5. `ANY_NEIGHBOUR` aggregate

**Assumption stated:** **approximate independence** across neighbours, ANY = 1 − ∏(1 − p_i) over the ten neighbours. This is only approximate: a regional surge (further Haut-Uélé growth spilling along the Aru/Aba–Doruma frontier, a Bas Uélé chain pushing north toward CAR, further Kasindi/Rwenzori growth lifting Uganda and Rwanda together, or one importation triggering heightened detection everywhere) would raise several p_i together, so the true joint probability of "≥1 neighbour" is somewhat **below** the independent product for the same marginals. The independent value is reported as instructed and is best read as a mild upper bound.

Aggregates are computed from the **unrounded** per-country hazards (the model's actual inputs), because 5–8 of the ten neighbours sit on the **0.01 reporting floor** and multiplying floored values inflates the aggregate — badly so for `local_transmission`.

**imported_case** (order UG, SS, CF, RW, BI, CG, TZ, KE, ZM, AO):

| horizon | unrounded p_i | Σ p_i | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|
| +1 | .10219 .07280 .02966 .02738 .01599 .01256 .00800 .00663 .00571 .00343 | 0.28434 | 0.745382 | 0.254618 | **0.25** |
| +2 | .18298 .13214 .05489 .05071 .02976 .02342 .01494 .01239 .01068 .00642 | 0.51834 | 0.576413 | 0.423587 | **0.42** |
| +3 | .25651 .18768 .07948 .07350 .04334 .03417 .02184 .01812 .01563 .00940 | 0.73966 | 0.445725 | 0.554275 | **0.55** |
| +4 | .32343 .23967 .10341 .09572 .05674 .04478 .02869 .02381 .02055 .01237 | 0.94918 | 0.344676 | 0.655324 | **0.66** |

Worked example for +4: 0.676573 × 0.760329 = 0.514418; × 0.896589 = 0.461221; × 0.904276 = 0.417071; × 0.943263 = 0.393408; × 0.955216 = 0.375790; × 0.971311 = 0.365009; × 0.976188 = 0.356318; × 0.979448 = 0.348993; × 0.987630 = 0.344676 → ANY = 0.655324.

Bounds check against the **reported 2-dp CSV values** (so the check is reproducible from the CSV): Σ = 0.30 / 0.50 / 0.74 / 0.94 and max = 0.10 / 0.18 / 0.26 / 0.32 —
0.10 ≤ 0.25 ≤ 0.30 ✔; 0.18 ≤ 0.42 ≤ 0.50 ✔; 0.26 ≤ 0.55 ≤ 0.74 ✔; 0.32 ≤ 0.66 ≤ 0.94 ✔

**local_transmission:**

| horizon | unrounded p_i (same order) | Σ p_i | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|
| +1 | .00920 .00947 .00445 .00192 .00160 .00126 .00056 .00040 .00057 .00034 | 0.02976 | 0.970584 | 0.029416 | **0.03** |
| +2 | .03111 .03039 .01427 .00710 .00536 .00422 .00209 .00149 .00192 .00116 | 0.09910 | 0.904637 | 0.095363 | **0.10** |
| +3 | .05900 .05818 .02702 .01396 .01084 .00820 .00415 .00308 .00391 .00235 | 0.19069 | 0.822963 | 0.177037 | **0.18** |
| +4 | .09056 .08868 .04136 .02297 .01702 .01299 .00689 .00500 .00617 .00371 | 0.29535 | 0.736879 | 0.263121 | **0.26** |

**Declared rounding artefact.** Aggregating the *rounded* 2-dp values would instead give ≈0.10 / 0.14 / 0.20 / 0.27 for `local_transmission`, because `0.01` in the CSV is a **reporting floor** meaning "≤0.01 and not zero", not a literal 1%. Those figures should be read as upper bounds on the early horizons; the reported 0.03 / 0.10 / 0.18 / 0.26 are the central view. The same effect on `imported_case` is ≤0.02 and is immaterial.

Bounds check against the reported CSV values: Σ = 0.10 / 0.14 / 0.22 / 0.31; max = 0.01 / 0.03 / 0.06 / 0.09 —
0.01 ≤ 0.03 ≤ 0.10 ✔; 0.03 ≤ 0.10 ≤ 0.14 ✔; 0.06 ≤ 0.18 ≤ 0.22 ✔; 0.09 ≤ 0.26 ≤ 0.31 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.03 ≤ 0.25; 0.10 ≤ 0.42; 0.18 ≤ 0.55; 0.26 ≤ 0.66 ✔

---

## 6. Leading indicators to watch (would trigger a re-issue)

1. **Whether the Kasindi/Rwenzori front keeps accelerating.** Beni at +226.7% over 21 days, Mutwanga newly affected on 21 August with a post-mortem-confirmed community death, Mabalako still producing cases, and Butembo/Katwa CFRs of 77.4%/67.0%. A second Mutwanga case, or any case in a Beni-territory health area adjacent to the Uganda frontier, is now the highest-value single datum for λ_Uganda — it has displaced the West Nile axis as the binding driver.
2. **Aba / Doruma (Haut-Uélé) moving from "alert mode" to a confirmed case** — still the single most direct precursor for South Sudan, and the more so with the province growing at +156.4% per 21 days. The repo's last statement on these zones is **13 July**, now 40 days stale; a fresh statement either way is the most informative datum available for that border.
3. **Whether the Haut-Uélé point-of-entry payment strike is settled.** Five to six of ten-to-eleven functioning points have been out since 15 August, with provincial report completeness at 5 of 11 on 22 August, on the frontier that faces South Sudan. Restoration converts undetected arrivals into detected ones — raising measured `imported_case` while lowering `local_transmission`.
4. **A third Bas Uélé health zone, or any case in a Bas Uélé zone on the CAR side of the province.** Buta (12 Aug) and Viadana (18 Aug) are now two zones in eight days; a third would push λ_CAR toward 0.04. Equally decisive in the other direction: Buta and Viadana both passing 21 days (2 and 8 September respectively) with no further case.
5. **Any new confirmed case in Uganda.** It would be a re-introduction against a cleared baseline and would re-open the Uganda → Kenya / Rwanda / Tanzania / South Sudan chain, lifting four neighbours together. The dashboard has been frozen at 20/2 since 21 June and was re-scraped today with no change, but its testing counter rose to 3,525 — watch it and the Bwera/Arua mobile laboratories.
6. **Whether Uganda reopens its official DRC crossings** now that its outbreak is over. The repo last evidences the closure in force on **19 July**; reopening would raise λ_Uganda materially, while continued closure keeps pushing movement to informal crossings.
7. **Whether the national weekly decline (−12.6%) is real or a reporting artefact.** 22 August's 55 confirmations were the lowest daily figure in weeks and total alerts fell to 1,164. If WHO's report 15 (data as of 23 August) confirms a genuine downturn *and* it reaches North Kivu and Haut-Uélé, the whole sheet should come down; if the decline is confined to Ituri while the border provinces keep rising, it should not.
8. **A confirmed case downstream of Kisangani — in Mbandaka or Kinshasa.** WHO has now flagged that specific pathway; such a case would sharply raise the Republic of the Congo. Conversely Tshopo passing 21 days from 16 August (i.e. 6 September) with no case would lower it.
9. **North Kivu screening refusals and PoE provider payment.** Refusals hit their record (3.07%) in the anchor week and only 5 of 18 North Kivu providers had been paid on 19 August; Ituri is still at 1 of 11 strategic points operating without interruption. These are the mechanisms by which arrivals shift from detected to undetected.
10. **WHO's next weekly external situation report and any re-issue of the priority framework.** Report 14 (data as of 16 August) is only 6 days behind the anchor — much fresher than last round — but its named-risk list (Uganda, South Sudan, CAR) now conflicts with the 7 June tier list. A formal re-tiering of CAR, or any change to the "cross-border spread remains elevated" language, would move several neighbours at once.

---

## 7. Key uncertainties and structural priors (labelled)

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie, the Northern (Mombasa) Corridor and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography. Only the *existence* of intense cross-border movement with Uganda and South Sudan, the WHO-named corridors, the trucking-route importation, the Kasindi/Ombayi/Tchomia/Watsa-road body movements, the Kisangani boat death, the Bafwasende/Wanie-Rukula river extension and the measured PoE traveller volumes are evidenced in the repo.
- *Where Mutwanga sits relative to the Uganda frontier.* The repo evidences only that Mutwanga is a health zone of North Kivu newly affected on 21 August via a post-mortem-confirmed community death. That it lies on the Rwenzori axis facing Uganda's Bundibugyo/Kasese side is static geography, and it is a material part of the λ_Uganda nudge — flagged accordingly.
- *Where Buta and Viadana sit inside Bas Uélé relative to the CAR frontier.* The repo evidences only that both are health zones of Bas Uélé, that the province has 11 health zones and that Bas Uélé adjoins CAR. That they are a few hundred kilometres from the frontier rather than on it is static geography — it is the main reason λ_CAR was set at 0.026 rather than 0.04 despite WHO's explicit re-tiering.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; anchored qualitatively on the Uganda (5 local cases, 4 health-worker infections) versus France/Germany (none) contrast, on the absence of any licensed BDBV vaccine, and on a BDBV serial interval inferred from the repo's 21-day contact-follow-up and 42-day rules.
- *Relative national detection/response capacity.* That Rwanda, Kenya and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities plus a structural prior; the repo gives no country-by-country readiness scores, only the 58% Priority 1–2 average, the 31/47 coverage figure and the list of eight countries with completed repeat assessments.
- *Effect of Uganda's end-of-outbreak declaration on its border posture.* Not evidenced. I assume the closure and PoE screening persist through the window (as last reported on 19 and 26 July); relaxation would push λ_Uganda up.

**Uncertainties:**
- **The national trajectory turned ambiguous exactly at the anchor.** Confirmations fell 12.6% week-on-week for the first time and 22 August's 55 was the lowest daily count in weeks, yet WHO (16 August) says the outbreak "has not yet entered a clear declining phase" and the CFR is still rising (45.9% → 47.4% → 47.9%). A one-week fall with a dropping alert volume (1,164 on 22 August) is as consistent with a reporting slowdown as with genuine control. I priced λ as constant rather than declining because the **export-relevant** provinces went the other way.
- **The decisive judgment of this round is a source-conflict resolution.** WHO's 7 June priority tiers put CAR in Priority 2, below Burundi and Rwanda (1B); WHO's 16 August statement names CAR with Uganda and South Sudan at "particularly high risk of importation". I followed the newer, dated, importation-specific statement and moved CAR above Rwanda and Burundi. If the tier list is the operative document, λ_CAR is too high by roughly a third and `ANY_NEIGHBOUR` imported at +4 falls to ≈0.64.
- **Detection, not arrival, defines the event.** In South Sudan, CAR or Zambia an importation could plausibly occur inside the window and be laboratory-confirmed after it — Buta's own index case took **11 days from onset to confirmation**, and the DRC's index cluster ran ~6 weeks before confirmation. This truncates all `imported_case` probabilities and, more strongly, all `local_transmission` probabilities. The bias is largest exactly where the frontier is newest.
- **The positive body at Isiro cuts both ways.** A swab that tested positive at the PK6 Saplast control point on 17 August proves infectious remains were moving through a Haut-Uélé point of control — but it also proves the point of control worked. With five to six Haut-Uélé points on strike, the ones that are *not* operating are the relevant unknown; I priced the net as an increase in λ_South Sudan and in its c_k.
- **Source-side data quality is still visibly degrading.** Four of the last seven CSV rows have transposed columns (§2.3), the anchor value had to be reconstructed from the INSP narrative rather than read from the CSV, and INSP itself made retrospective additions to Tshopo (19 August) and Haut-Uélé (22 August). Where sources disagreed on a matching date I used the more authoritative one (WHO / INSP over Africa CDC aggregation, and INSP's narrative over the mis-parsed CSV) and said so.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 8.86-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so it may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival.
- **No BDBV vaccine.** Any neighbour with an importation must rely on classic containment; PARTNERS and EBO-PEP are confined to DRC treatment centres (five study sites). This is why `local_transmission` is not pushed to a negligible fraction of `imported_case` at +3/+4.
- **Correlated risk makes the independence assumption optimistic.** The most likely correlated scenario has shifted this round from a purely northern-front event to a **north-eastern one**: continued Kasindi/Rwenzori and Haut-Uélé growth raising Uganda, Rwanda and South Sudan together, with Bas Uélé raising CAR alongside.
- **Fourteen weeks of zero importations remains the strongest single argument against all of these numbers.** 0 events in ≈128.6 country-weeks is real evidence that the regional barrier is holding better than corridor-based reasoning suggests. It is the main reason the nine non-Uganda neighbours stay at or below 0.24 at +4 despite WHO's "particularly high risk" language for three of them and despite a seventh cross-border-facing health zone falling in the anchor week.
- **Interior values by design.** No probability is 0.00 or 1.00. Both extremes of the sheet (the 0.01 floor and 0.66) carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 8. Self-check performed

- All 88 probabilities ∈ [0,1], 2 dp. ✔
- Non-decreasing across +1 → +4 for all 11 `neighbour_country` values × 2 events. ✔
- `local_transmission ≤ imported_case` at every neighbour × horizon (equality only where both sit on the 0.01 reporting floor — Angola at every horizon, and Republic of the Congo / Tanzania / Kenya / Zambia at the early horizons — flagged in §5). ✔
- `ANY_NEIGHBOUR`: max_i p_i ≤ ANY ≤ Σ_i p_i for both events at all four horizons, checked against the reported CSV values (tables in §5). ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- Row count: 10 neighbours × 2 events × 4 horizons = 80, plus 8 aggregate rows = **88 data rows** + header. 8 rows per neighbour. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`, identical to `forecasts/spread/2026-08-18.csv`. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France and Germany absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `days_from_anchor` = 8/15/22/29 from anchor 2026-08-22; horizon dates are Sundays verified against the WHO AFRO weekly cadence (report 11 = 07-26, report 12 = 08-02, report 14 = 08-16) and the Uganda dashboard weekday (2026-07-28 = Tuesday, re-scraped "28 days" later on Tuesday 2026-08-25). ✔
- Every epidemiological figure cited above traces to a file listed in §1; no internet, no code execution, all arithmetic done by hand and shown. ✔
