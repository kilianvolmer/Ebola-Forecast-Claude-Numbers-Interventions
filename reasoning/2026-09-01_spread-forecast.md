# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-09-01 (Tuesday; supplied by the run context — no clock available)
**anchor:** 2026-08-30 — DRC national cumulative **6,100 laboratory-confirmed cases and 2,950 confirmed deaths** (CFR 48.4%), **six affected provinces**, **60 of 151 health zones (39.7%)**, INSP situation report **N°108**
**source_countries:** `DRC` (see §2.1 — Uganda's outbreak remains *ended*; it is priced as a neighbour at re-introduction risk)
**output:** `forecasts/spread/2026-09-01.csv` (88 data rows = 10 neighbours × 2 events × 4 horizons + 8 `ANY_NEIGHBOUR` rows)

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

---

## 1. Sources actually read (repository only, no internet, no code execution)

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series 2026-05-14 → last row **2026-08-30**. Rows used in the arithmetic: 4,945/2,325 (08-15), 5,514/2,642 (08-22), 5,656/2,715 (08-24), 5,713/2,755 (08-25), 5,794/2,786 (08-26), **5,945/2,862 (08-28)**, isolation load 808 (08-22) → 792 (08-24) → 843 (08-26) → **896 (08-28)**. The 08-23, 08-27, 08-29 and 08-30 rows are column-transposed / mis-parsed and were **not** used raw (§2.3) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-08-28** (5,945 confirmed / 2,862 deaths / 1,327 recovered / 896 in isolation); `insp_fallback` date **2026-08-30**, report **N°108**, `insp.cd/sitrep-n108-mvebdb-30-08-2026/`; the `insp_gap_fallbacks` block pins N°101→23 Aug, N°105→27 Aug, N°107→29 Aug, N°108→30 Aug, i.e. the CSV date labels on the newest rows *are* INSP reporting days. Also the source of the transposition evidence in §2.3 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and **2026-07-28**: 20 confirmed, 2 deaths, **15 imported / 5 local**, 0 active contacts, 821 of 831 contacts completed 21-day follow-up, 18 recoveries, 5,465 travellers screened, total persons tested **3,525** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily case series 2026-05-15 → **2026-07-28**; last new case **2026-06-21** (cumulative 20); 0 new cases every day from 06-22 to 07-28 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of "**Tuesday, 28 July 2026**", "**Updated 35 days ago**" — i.e. re-scraped ≈ **1 September 2026, today** — still 20 confirmed, `latest_total_persons_tested` **3,525**. Also fixes the weekday grid: 2026-07-28 = Tuesday ⇒ 2026-09-01 is a Tuesday and 09-06 / 09-13 / 09-20 / 09-27 are Sundays (as is 2026-08-30) |
| `data/spread-summaries/spread_summary.json` | **77 location records** (up from 73 last round). Country records **DRC** (active, last case **2026-08-30**), **Uganda** (**ended**, declared over 28 July 2026, last case 2026-06-21), France (ended), Germany. Province records at the anchor: Ituri **5,016/2,274, CFR 45.x%** (08-30); North Kivu **836/566, CFR 67.x%, 15 of 34 zones** (08-30); Haut-Uélé **222/97, CFR 43.x%** (08-30); **Bas Uélé 4/3, CFR 75.0%, 3 of 11 zones** (08-30); Tshopo **19/8, 7 of 23 zones** (08-27); South Kivu (**ended**, 05-29). Border/corridor health-zone records **Tchomia** (08-29, 57/25), **Aru** (**08-28 — reactivated after 19 days, 8/6, CFR 75.0%**), **Boga** (**08-24 — reactivated after 34 days, 2/2, CFR 100%**), **Ariwara** (08-17), **Mahagi** (07-27), **Beni** (08-30, 138/100), **Mabalako** (08-30, 5/4), **Mutwanga** (08-21), **Isiro** (08-29), **Pawa** (08-30, 33/19), **Wamba** (08-30, 77/30), **Nia-Nia** (08-30, 215/113), **Makiso-Kisangani** (08-27, 9/4), **Lubero** (08-02, still 1 case). **Newly affected this round: Ganga (Bas Uélé, 24 Aug), Biena and Manguredjipa (both North Kivu, 26 Aug)** |
| `data/spread-summaries/screened_reports.json` + `report_history` blocks | Newest reports ingested: **INSP daily to reporting day 2026-08-30** (SitRep N°108); **Africa CDC executive briefs to 2026-08-28**; newest **WHO AFRO weekly external situation report 14, data as of 2026-08-16** — *unchanged from last round, and now 14 days behind the anchor* |
| `data/context-summaries/context_summary.json` | WHO overall risk statement and named-country importation tiers **16 August 2026**; CAR risk_assessment **16 August**; the Bangui multi-country meeting **14–15 August**; South Sudan risk/readiness to 26 July; Kenya to 12 July; **new security_access record for Haut-Uélé dated 26 August** (Magambe body released unswabbed, repeated 27–30 Aug); **new security_access record for North Kivu dated 29 August** (Wazalendo sensitised around three points of control); Bas-Uélé community-resistance and response-capacity records running **17–30 August**; Tshopo security record **23–30 August** |
| `data/npi-summaries/npi_summary.json` | DRC PoE/PoC traveller volumes, screening rates, alerts and report completeness **daily to 30 August 2026**; alert-management cascade to 30 August; contact-follow-up series to 30 August; Uganda measures (temporary closure of official DRC crossings from 27 May, **last evidenced in force 19 July**; PoE screening, digital Passenger Locator Forms, holding facilities, mobile labs Bwera/Arua); WHO/Africa CDC advice **against** border closures |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine.** PARTNERS (MBP134 + remdesivir) enrolling across five study sites as of 16 August; EBO-PEP post-exposure prophylaxis protocol; all confined to DRC treatment centres |
| `reasoning/2026-08-25_spread-forecast.md`, `forecasts/spread/2026-08-25.csv`, `2026-08-18.csv`, `2026-08-11.csv`, `2026-08-04.csv`, `2026-07-28.csv` | **Prior** rounds. Schema reproduced exactly. Used as a prior, not copied — every λ is re-derived below |

---

## 2. Frame

### 2.1 Affected (source) country set — `DRC` only, and why this differs from the task's default wording

My standing instruction names DRC **and Uganda** as currently affected. The repository does not support that, and the instruction's own clause "adjust the neighbour set if this set changes" requires the adjustment:

- `spread_summary.json`'s Uganda country record is **`ended`** — the Ministry of Health declared the outbreak over on 28 July 2026; last case 21 June 2026.
- WHO's newest weekly (16 August 2026) records that all identified contacts in Uganda had completed follow-up with no further cases detected, 31 consecutive days after the discharge of the last patient on 16 July 2026, "while the risk of cross-border reintroduction remained", and that Uganda stays among the countries at **particularly high risk of importation**.
- The Uganda case series ends 2026-07-28 with zero new cases on every day since 2026-06-21, and the dashboard metadata records it as scraped "**35 days**" after its 28 July as-of date — i.e. **today, 1 September** — still showing 20 confirmed and 3,525 persons tested.

Therefore, exactly as in the 2026-08-04, 08-11, 08-18 and 08-25 rounds:
- **source_countries = `DRC`** (single country), and the CSV keeps that value;
- **Uganda is a neighbour, not a source.** For Uganda, `imported_case` = at least one *new* laboratory-confirmed BDBV case, i.e. a **re-introduction against a cleared baseline**; its historical 20 cases do not count. `local_transmission` = ≥1 onward generation from such a re-introduction.

This preserves the row structure and comparability of the five prior rounds (88 data rows).

### 2.2 Neighbour set (10 countries) — unchanged

The union of DRC's and Uganda's land-border neighbours minus the affected set {DRC}:

**Uganda, South Sudan, Central African Republic, Rwanda, Burundi, Republic of the Congo, Tanzania, Kenya, Zambia, Angola.**

(CSV row order follows this round's risk ranking.)

- **Kenya** is retained with the same caveat as the last four rounds: it shares no land border with the DRC and, with Uganda and South Sudan unaffected, it has no adjacency to an affected country. It is kept because it is in the task's enumerated reference set, because the repo evidences a realized long-haul-trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route) and WHO preparedness activity aimed specifically at Kenya (12 July: designated isolation units assessed, SOPs finalised "for a potential importation event"), and because dropping it discards information. It is priced as a **second-order neighbour**, below Tanzania at +4. Dropping it would remove 8 rows and lower `ANY_NEIGHBOUR` imported at +4 from 0.67 to ≈0.66.
- **Exclusions.** `spread_summary.json` carries country records for **France** (1 imported case 24 June, discharged 4 July, **no** secondary transmission, all five flight contacts cleared) and **Germany** (US humanitarian worker medevaced from Bunia to Frankfurt on 12 July, **no** secondary transmission). Both are isolated imported/medevac cases with no border adjacency → excluded as instructed; used only as evidence that international exportation is realized and that rapid isolation prevented onward spread. **Ethiopia** is a WHO Priority 2 country but shares no land border with the DRC → excluded.
- No neighbour has acquired a country record: after **15.4 weeks** there is still **no confirmed BDBV case in any of the nine non-Uganda neighbours**.

### 2.3 Anchor, and the data-quality artefacts around it

**Anchor = 2026-08-30, value 6,100 confirmed / 2,950 confirmed deaths (CFR 48.4%).**

This is a **reconciled** value, not a raw CSV read. The CSV's 2026-08-30 row reads `39` in the *confirmed cases* column and `6100` in the *recovered* column, with deaths blank — the same parser fault the metadata records (`grid_indicators_found` lists only confirmed cases and recovered cases for that day). The authoritative national source resolves it: `spread_summary.json`'s DRC record narrates that INSP's situation report **N°108** for the reporting day of 30 August 2026 records "**59 new confirmed cases in DRC (19 community deaths confirmed by swab and 20 intra-CTE deaths), notified in Ituri (44), North Kivu (8), Haut-Uélé (6) and Bas Uélé (1), with no new confirmation in Tshopo or South Kivu; the national cumulative reaches 6,100 confirmed cases and 2,950 confirmed deaths (case fatality 48.4%)**", and the province records sum consistently (Ituri 5,016 + North Kivu 836 + Haut-Uélé 222 + Bas Uélé 4 + Tshopo 19 + South Kivu ≈ 6,100). The stray `39` is the **39.7%** health-zone percentage ("60 of 151 affected health zones, 39.7%") captured into the wrong grid cell. Per the instruction to trust the more authoritative source on a matching date, **INSP's own narrative is used and the CSV column values on that row are discarded**.

Artefacts noted and **not** used in any arithmetic:
1. **Column transposition persists on the odd rows.** 08-23 (`2680`/`1215`), 08-27 (`2824`/`1318`) and 08-29 (`2911`/`1366`) each carry *deaths* in the confirmed-cases column with confirmed cases missing — the deaths series 2,642 (08-22) → 2,680 → 2,715 → 2,755 → 2,786 → 2,824 → 2,862 → 2,911 → 2,950 is monotone and consistent with the INSP narrative. Earlier transpositions (08-12/13/14, 08-16, 08-18, 08-21) persist.
2. The **2026-08-06** row (5 / 53 / 3 / 4) remains a mis-parse and the **2026-08-05** row still carries only `suspected_cases_under_investigation`.
3. INSP reconciliations continue (Tshopo raised 14→15 by retrospective case on 19 August; one confirmed case added to Haut-Uélé by data correction on 22 August).

**Weekly week-ending is Sunday — verified.** WHO AFRO weekly external situation reports run report 11 (data as of 07-26), 12 (08-02), 14 (**08-16**) on a strict 7-day cadence with Sunday cut-offs; and the Uganda dashboard pins 2026-07-28 = Tuesday, its "35 days ago" scrape pinning **2026-09-01 = Tuesday** (35 = 5×7). Hence 2026-08-30 was a Sunday and the anchor is itself a week-ending.

Horizons are the next four Sunday week-endings **on or after** forecast_date 2026-09-01:

| horizon | horizon_date (Sunday) | days_from_anchor | exposure window w_k = days/7 |
|---|---|---|---|
| +1 | 2026-09-06 | 7 | 1 |
| +2 | 2026-09-13 | 14 | 2 |
| +3 | 2026-09-20 | 21 | 3 |
| +4 | 2026-09-27 | 28 | 4 |

Probabilities are **cumulative** (event observed by the end of the week ending `horizon_date`). Because the anchor falls exactly on a Sunday this round, the windows are whole weeks — which makes the aggregate arithmetic in §5 exact rather than approximate.

**Comparability with last round.** Last round's +2/+3/+4 were 2026-09-06 / 09-13 / 09-20 — this round's +1/+2/+3. For Uganda, last round gave P(by 09-06) = 0.18 with 15 days of exposure from a 08-22 anchor; this round gives 0.09 for the same date with 7 days remaining. That is not an inconsistency: eight of those days have elapsed **with no importation anywhere**, so the residual window is roughly half as long. Only the **+4 column** (2026-09-27, a new date) is directly comparable with the prior round's +4 as a statement about "four weeks ahead"; that comparison is tabulated at the end of §4.

---

## 3. Evidence that drives the export hazard (all traced to §1 files)

### 3.1 Source-side pressure: a second week of modest national decline — but the export-relevant provinces are still accelerating

- Confirmed cases by INSP reporting day: **15 Aug 4,945 → 22 Aug 5,514 (+569, 81.3/day) → 30 Aug 6,100 (+586 over 8 days, 73.3/day)**. That is a **−9.9% fall in the daily confirmation rate**, following last round's −12.6%.
- The daily series behind it (INSP N°102–N°108): 24 Aug **72**, 25 Aug **57**, 26 Aug **81**, 27 Aug **69**, 28 Aug **82**, 29 Aug **96**, 30 Aug **59**. The 29 August figure of 96 is the highest daily count since 18 August, so this is a **plateau at 57–96/day, not a clear decline**.
- WHO's newest assessment (data as of 16 August, report 14) is unchanged and 14 days stale: "the outbreak has **not yet entered a clear declining phase**", the seven-day moving average exceeding **90 confirmed cases per day** during the first 95 days of reporting.
- **Crude CFR is still rising**: 47.9% (22 Aug) → 48.0% (24 Aug) → 48.1% (26 Aug) → 48.2% (27 and 29 Aug) → **48.4% (30 Aug)** — the signature of late detection, not of control.
- **Geography expanded again inside the anchor week**: 57 zones (21 Aug) → **58 (24 Aug, Ganga, Bas Uélé)** → **60 (26 Aug, Biena and Manguredjipa, both North Kivu)** → 60 of 151 (39.7%) on 30 August. Distribution at the anchor: Ituri 28/36, **North Kivu 15/34 (44.1%, up from 13/34)**, Haut-Uélé 6/13, Tshopo 7/23, **Bas Uélé 3/11 (up from 2/11)**, South Kivu 1/34.

### 3.2 The key finding, repeated and strengthened: transmission keeps redistributing toward the borders

Provincial cumulative growth over the **8 days 22 → 30 August**, computed from the province records:

| province | 22 Aug | 30 Aug | growth | faces |
|---|---|---|---|---|
| **Haut-Uélé** | 173 | **222** | **+28.3%** | South Sudan |
| **Tshopo** | 15 (19 Aug) | **19** (27 Aug) | **+26.7%** | riverine route west |
| **North Kivu** | 714 | **836** | **+17.1%** | Uganda (Kasindi/Rwenzori), then Rwanda |
| **Bas Uélé** | 2 | **4** | **+100%** (small n) | CAR |
| National | 5,514 | **6,100** | **+10.6%** | — |
| Ituri (interior epicentre) | 4,716 (24 Aug) | **5,016** | **+6.4% in 6 days** | — |

Every province that faces a frontier grew faster than the nation; the interior epicentre grew slower. This reproduces, on newer INSP data, exactly what WHO's 21-day decomposition to 16 August found (national cases +7.4%; **Ituri −4.8%**; **North Kivu +72.4%**; **Haut-Uélé +156.4%**; Beni +226.7%, Wamba +281.8%, Isiro +150.0%), and it is why the national flattening does not translate into lower spillover risk this round either.

### 3.3 Uganda-facing front: two dormant border zones reactivated, and an alert at Kasindi itself

- **Aru reactivated.** INSP N°106 (28 August) records **1 new confirmed case in Aru, its first confirmation since 9 August — 19 days**, so the episode had not reached the 21-day silent threshold and continues; the zone stands at **8 confirmed cases and 6 confirmed deaths, CFR 75.0%**. Aru's record describes it as "on the border with Uganda and South Sudan (points of entry Ofoo, Odhumoni, Ombayi, Sans Plainte, Vis-à-vis and Kengezi-Base)". A CFR of 75% on a border zone means detection is happening mostly at death.
- **Boga reactivated.** INSP N°102 (24 August) records **1 new confirmed case in Boga, a confirmed community death, its first since 21 July — 34 days**; the zone rises to **2 cases / 2 deaths, CFR 100%**.
- **Tchomia (Lake Albert crossing) is producing cases almost continuously**: 21, 22, 23, 27 and **29 August**, reaching **57 confirmed / 25 deaths**. WHO names the Bunia–Tchomia (Lake Albert) corridor.
- **Beni** (Beni–Kasindi corridor): 2 new cases on 30 August → **138 confirmed / 100 deaths, CFR ≈72%**, active on the anchor day; WHO measured it at **+226.7% over 21 days** on 16 August.
- **A validated alert at the Kasindi crossing on the anchor day.** INSP's point-of-entry data for **30 August** record 10 alerts at points of control, of which five in North Kivu were validated and referred to transit centres — at **Mukulia (Beni), Matombo (Oicha), Kangote (Butembo) and Foner Kasindi (Mutwanga)**. That is a live, validated suspected case picked up at the Kasindi point of control on the day of the anchor.
- **Mabalako's re-introduction is still producing cases** (2 new on 30 August, 5 cumulative / 4 deaths), and **North Kivu added two more zones on 26 August** (Biena, a post-mortem-confirmed community death, CFR 100%; Manguredjipa, a living case), taking it to 15 of 34.
- Against that: **Mahagi is still at 4 confirmed cases with its last case on 27 July — 34 days before the anchor**; **Ariwara's last case is 17 August (13 days)**; and **Uganda has now run 10.0 weeks (70 days) with zero importations** while operating the most sensitive detection in the set (mobile laboratories at Bwera and Arua, Passenger Locator Forms, 31 district task forces, six regional EOCs) and continuing to test (3,525 persons tested).
- Net: the West Nile axis has partially **re-heated** (Aru), the Irumu/Lake Albert axis is hot (Boga, Tchomia), and the Kasindi/Rwenzori axis remains the hottest cross-border-facing front (Beni, Mutwanga, Mabalako, Butembo 165/124, Katwa 390/257, plus Biena and Manguredjipa).

### 3.4 South Sudan-facing front: an intercepted body released unswabbed, and a point-of-control network reporting at 36%

This is the sharpest operational deterioration of the round.

- **On 26 August a lifeless body intercepted at the Magambe point of control (Isiro health zone, Haut-Uélé) was released by the security before it could be swabbed**, so **none (0%) of the bodies intercepted at the province's crossings that day could be swabbed and secured. INSP repeats the incident among its security challenges in the reports for 27, 28, 29 and 30 August**, and Africa CDC corroborates it (data of 26 August, repeated among risks to watch on 28 August). **On 29 August the same crossing also recorded the refusal of a validated live suspected case to be transferred to a transit centre.** Last round's comparable event (PK6 Saplast, 17 August) was a body that *was* caught and swabbed and tested positive; this round the control failed outright, four days running.
- **Haut-Uélé's point-of-control network is the weakest in the country and is still not reporting.** On **30 August six points of control (Dusu, Apodo, PK10 Poko road, Gossamu, Salisa and Aungba) did not report**, and provincial report completeness stood at **36%** — the lowest of the six provinces (national 83.7%, 113 of 135 reports). The non-payment strike that removed five to six of these points has now run **15–30 August, sixteen consecutive days**.
- The province behind that frontier grew **+28.3% in 8 days** to **222 confirmed / 97 deaths across 6 of 13 zones**, active on the anchor day: **Pawa +5 on 30 August (33/19)**, Wamba +1 (77/30), Isiro 79/33 with its last case 29 August.
- **Aru's 28 August reactivation** (§3.3) sits on the same Ariwara–Aru–Mahagi corridor that WHO names as running "onward to Eastern Equatoria State".
- **Aba and Doruma**, the Haut-Uélé health zones on the South Sudan frontier, "remained only in alert mode, without confirmed cases" — INSP, **13 July**, with **no later update anywhere in the repository**. That is the closest available leading indicator for South Sudan; it is still negative, but it is now **48 days stale**.
- Holding it down: 15.4 weeks with zero regional importations; South Sudan has a completed repeat readiness assessment (one of the first three, 19 July), a tabletop exercise, two assessed treatment units, 80+ trained frontline workers in Juba, an ongoing WHO regional deployment, and the **Bangui framework of 14–15 August**.

### 3.5 The CAR-facing front: Bas Uélé went from two zones to three, and its supplies ran out on the anchor day

- **WHO, 16 August 2026:** "**Uganda, South Sudan and the Central African Republic** remaining at **particularly high risk of importation** given their proximity, established cross-border population movements and connectivity along major mobility corridors." A dedicated CAR risk_assessment record repeats it verbatim. This remains the newest authoritative neighbour-level statement in the repo.
- **Bas Uélé reached 3 of its 11 health zones**: Buta (12 Aug, community death, symptom onset 1 Aug — an 11-day detection lag), Viadana (18 Aug, a living case), and **Ganga (24 Aug, Agri-Uélé health area, 1 positive of 4 samples, positivity 25%)**. **Ganga then recorded the province's only new case of 30 August — a community death confirmed by post-mortem swab**, taking the zone to 2 cases / 2 deaths (CFR 100%) and the province to **4 confirmed cases and 3 confirmed deaths, CFR 75.0%**, with **30 August as its most recent case date**.
- **Detection there is almost entirely post-mortem** (3 of 4 provincial cases are confirmed deaths), which is the classic signature of an unobserved chain.
- **Response capacity is minimal and got worse at the anchor.** INSP for **30 August** reports a **stockout of hydro-alcoholic gel, single-use gowns, handwashing devices and reusable aprons** in the province; the Ganga general referral hospital scored **32.8%** on assessment (24 Aug); the province had **no ambulance** for most of the window; INSP lists "the absence of a standards-compliant treatment centre and of a partner supporting case management" among the case-management challenges on **28 and 29 August**.
- **Community resistance is obstructing containment**: the decontamination of the Buta index case's household was still blocked on 21, 22, 23, 24 and **25 August**; three isolated alerts absconded at Poko (18 Aug); a death alert at Likati produced neither swab nor safe burial because of family opposition (19 Aug).
- The province's point-of-control network is thin: **report completeness 55% on 30 August**, with three alerts that day (PK12 Isiro in Viadana, PK65 Sukisa in Koteli) all invalidated after investigation.
- Countervailing: **Buta has had no case since 12 August (18 days)** and **Viadana none since 18 August (12 days)**; three IPC rings are open (Buta, Viadana, Ganga); IPC inputs arrived at Bili, Titule and Bondo on 30 August; **CAR holds a completed repeat readiness assessment**, retains an ongoing WHO regional deployment, and **hosted the Bangui meeting of 14–15 August** that produced the draft multi-country cross-border framework.
- *That Buta, Viadana and Ganga are a few hundred kilometres inside Bas Uélé rather than on the CAR frontier is static geography — a structural prior, §7 — and remains the main reason λ_CAR is 0.032 rather than 0.05.*

### 3.6 Rwanda-facing districts: still quiet immediately, and hotter than ever two provinces deep

- **Goma ended** (last case 25 May); **South Kivu ended** (29 May); **Lubero is still at 1 case, last confirmed 2 August — 28 days**. The southward push toward Goma has now failed to develop across four consecutive rounds.
- But North Kivu is the outbreak's growth engine and is broadening fast: **836 cases / 566 deaths, CFR 67.7% (the country's highest, indicating late detection), 15 of 34 zones (44.1%, up from 13), last case 30 August**, +17.1% in 8 days, with Katwa (390/257), Butembo (165/124, CFR ≈75%), Beni, Masereka, Musienene, Mabalako, Mutwanga and the two new zones Biena and Manguredjipa all active. WHO names **Butembo–Beni–Goma** as the corridor connecting the epicentre to major population centres, with Goma the funnel toward Rwanda.
- North Kivu's control environment is degrading: **non-state armed elements are part of the security environment around its points of control** — INSP for **29 August** records that Wazalendo combatants had to be "sensitised on adhering to response activities in connection with the securing of three points of control (Mususa, Cugeki and Kyaghala)" — and on **24 August** the Ngalika morgue in Beni was stoned and a body removed by the population, prompting a decision to permanently secure all Beni morgues. Screening refusals in North Kivu reached record levels in the preceding week (3.07% on 16 August, 3% on 22 August).
- Rwanda is Priority **1B**, has a shared contingency plan, maintains **entry restrictions** on travellers who had been in DRC/Uganda/South Sudan and holds a completed repeat readiness assessment; WHO's 16 August statement does **not** name it among the countries at particularly high importation risk.
- *That Biena and Manguredjipa lie on the Lubero axis south of Butembo, i.e. in the Goma direction, is static geography — flagged as a structural prior (§7) and given only light weight.*

### 3.7 The riverine / western corridor toward the Republic of the Congo — Kisangani re-activated

- **WHO, 16 August:** "**Tshopo, and particularly the Kisangani transport hub, is of particular concern because of its connectivity with other parts of the country and the potential for longer-distance dissemination towards Kinshasa.**"
- After a quiet run from 17 to 25 August, **Tshopo confirmed cases again on 26 August (2, both in Makiso-Kisangani, positivity 16.7%) and 27 August (1 in Makiso-Kisangani, 1 in Bafwasende, positivity 25.0%)**, taking the province to **19 cumulative confirmed cases / 8 deaths across 7 of 23 zones** and **Makiso-Kisangani — the Kisangani city health zone — to 9 cases / 4 deaths**. Three confirmations in two days in the Kisangani hub is a materially different signal from last round's six quiet days.
- Tshopo's border/control network remains the weakest activated: **only 7 of its 20 planned points of control were operational** (22 August); WHO measured provincial point functionality at **35.0%** (16 August); the proportion of travellers sensitised was only **76.8% on 30 August**; a response provider was threatened by relatives of a suspected case at Mangobo (23 August) and **two units of police had to be assigned to secure the provincial laboratory on 30 August**.
- Against it: no Tshopo case on 28, 29 or 30 August; the Kisangani boat death (departed 19–21 July) is now ~41 days old with **no downstream confirmation**; "Fleuve sans Ebola" trained 85 river shipowners; isolation capacity is being built at Kabondo, Madula and the Simisimi ETC; **RoC holds a completed repeat readiness assessment** and was one of the five countries at **Bangui**; and **Kinshasa still reports no cases**.

### 3.8 Border interception nationally: high volume and high coverage, with two persistent holes

- Traveller volumes remain enormous and screening coverage high: **261,402 on 26 August (98.0% screened)**, 261,780 on 27 August (98.1%), 263,678 on 28 August (97.8%), 264,693 on 29 August (97.5%), **254,483 on 30 August (98.2% screened, 97.9% having washed hands, 96.6% sensitised)**.
- Point-of-control alert yield is running at **8–14 alerts/day** (14 on 26 Aug, 11 on 28 Aug, 8 on 29 Aug, 10 on 30 Aug), several validated and referred each day — the network is working where it is staffed.
- **Hole 1 — Haut-Uélé** (§3.4): six points not reporting on 30 August, provincial completeness **36%**, a body released unswabbed on 26 August with the failure repeated in the reports of 27–30 August.
- **Hole 2 — the western/southern completeness gap**: **Bas-Uélé 55%** and **South Kivu 55.5%** report completeness on 30 August; the **Avakubi** point of control remains non-functional for security reasons and **Pont Ituri** did not report; the **Doko** point of entry does not operate on Saturdays and Sundays.
- INSP's research pillar continues to attribute interprovincial and cross-border spread to "uncontrolled movements of patients and of dead bodies, a large number of **uncontrolled border crossing points**, and **corruption at intra-provincial and inter-provincial control points**".

### 3.9 Detection quality: alert volume up sharply, contact follow-up oscillating around threshold

- Alerts rose steeply after the anchor week: **2,026 (26 Aug), 2,033 (27 Aug), 2,025 (28 Aug), 1,830 (29 Aug), 1,628 (30 Aug)** against 1,164 on 22 August — a near-doubling. But **on 29 and 30 August alerts came from only five of the six affected provinces**, so the national totals are again incomplete.
- **National contact follow-up** oscillated around the 85% threshold rather than consolidating above it: **22,091 of 26,850 contacts seen on 26 August (82.3%, below threshold)**, 24,769 of 28,372 on 27 August (87.3%, above), 21,109 of 25,015 on 28 August (84.4%, close), 18,520 of 22,463 on 29 August (82.4%, below) and **21,002 of 24,330 on 30 August (86.3%, above)**.
- Case-management load is rising again: **896 suspected cases in isolation on 28 August**, the highest in the series (730 on 15 Aug, 808 on 22 Aug), with bed capacity exceeded in North Kivu (107%) on 28 August and **20 refusals of isolation recorded in Ituri on 30 August**.
- This cuts two ways and is priced accordingly: better detection **raises** P(*observed* importation) for a given true arrival rate, but it also **lowers** the residual undetected-arrival pool that drives `local_transmission`.

### 3.10 Realized importation precedent — still the strongest dampener

- **Uganda: 15 imported and 5 local confirmed cases**, five documented pathways including a truck driver on the DRC–Uganda international route. Importations clustered ~11 May – 19 June and then **stopped**: **zero** importations into Uganda in the **10.0 weeks (70 days)** from 21 June to 30 August, while DRC border-zone transmission continued throughout and Uganda kept testing.
- **Zero** confirmed importations into any of the other nine neighbours over the **15.43 weeks** from 14 May to 30 August ≈ **138.9 country-weeks with 0 events**. A rule-of-three bound puts the 95% upper limit on the *average* per-country weekly hazard at ≈3/138.9 ≈ **0.022**, with a central value well below 0.01.
- **France** 1 imported case, recovered and discharged 4 July, **no** secondary transmission; **Germany** 1 medevac, **no** secondary transmission. **No new country has reported a case since Germany on 12 July** — 49 days before the anchor.

### 3.11 Countervailing measures and preparedness (dampeners)

- **Uganda:** temporary closure of official DRC crossings from 27 May, last evidenced in force **19 July** (no later update — an uncertainty, §7); nationwide alert management, community-based surveillance and surveillance for non-trauma deaths; PoE screening with **mandatory digital Passenger Locator Forms** and **holding facilities**; **two mobile laboratories at Bwera (Kasese) and Arua City** with <24 h turnaround backed by CPHL Wandegeya and UVRI Entebbe; four operational laboratories; National and District Task Forces in all 31 high-risk districts; regional EOCs at Fort Portal, Arua, Yumbe, Kampala, Kabale and Hoima; **all 831/836 contacts closed** with six secondary cases detected during follow-up.
- **Regional preparedness (WHO, 16 August — now 14 days before the anchor):** readiness-assessment coverage **31 of 47 Member States (66%)**; **repeat readiness assessments completed by eight high-priority countries — Angola, the Central African Republic, South Sudan, Tanzania, Kenya, the Republic of the Congo, Rwanda and Zambia**; regional deployments continuing in **Burundi, CAR, DRC and South Sudan**; average readiness score among Priority 1–2 countries 58%.
- **The Bangui meeting, 14–15 August:** WHO, Africa CDC and CEMAC convened **CAR, DRC, the Republic of the Congo, South Sudan and Uganda**, which "identified priority risk corridors and developed a draft multi-country collaboration framework and operational plan for cross-border preparedness". Four of the ten neighbours are direct beneficiaries.
- **Rwanda** maintains entry restrictions on travellers who had been in DRC/Uganda/South Sudan. WHO and Africa CDC continue to advise **against** border closures, recommending open borders with strengthened PoE screening, referral, traveller sensitisation and contact follow-up around **Mahagi, Aru and Ariwara**.
- **Burundi is the only Priority 1B country not on the repeat-readiness-assessment list and was not at Bangui** — a mild upward factor that offsets its otherwise quiet frontier.
- **No licensed BDBV vaccine.** Only PARTNERS (MBP134, remdesivir and their combination, five study sites) and EBO-PEP, all confined to DRC treatment centres. A neighbour cannot ring-vaccinate around an importation — this raises P(local | imported) but not P(imported).

### 3.12 Authoritative overall risk levels (calibration ceiling/floor)

- PHEIC 16 May: **low globally, high regionally**.
- WHO's standing framework (7–14 June, not revised): DRC national risk **very high**; risk for **countries sharing land borders with the affected countries HIGH** "because of intense cross-border population movement, porous borders, insecurity and the expanding geographic spread"; other African-region and global risk **low**.
- **WHO, 16 August 2026 (still the newest authoritative statement in the repo):** "the risk of further geographic spread **within** the Democratic Republic of the Congo remains **very high** and the risk of **cross-border spread remains elevated**"; "continued transmission in the east and north-east increases the likelihood of cross-border movements of infected persons, **Uganda, South Sudan and the Central African Republic remaining at particularly high risk of importation**".
- WHO regional priority tiers (unchanged since 7 June): **1A** DRC, Uganda; **1B** South Sudan, Burundi, Rwanda; **2** Angola, CAR, Republic of the Congo, Ethiopia, Kenya, Tanzania, Zambia; **3** all others. Where the **16 August named-country list** (Uganda, South Sudan, CAR) conflicts with the **7 June tier list** (CAR in Priority 2, below Burundi and Rwanda), I follow the newer, dated, explicitly importation-focused statement — the basis of CAR's placement third.
- Named corridors: **Ariwara–Aru–Mahagi** → Uganda's West Nile and onward to **Eastern Equatoria (South Sudan)**; **Bunia–Nizi–Mahagi**; **Bunia–Tchomia (Lake Albert)**; **Beni–Kasindi**; internally **Bunia–Mongbwalu–Wamba–Isiro**, **Bunia–Komanda–Mambasa–Nia-Nia–Kisangani** and **Butembo–Beni–Goma**.

---

## 4. Method: constant weekly hazard → cumulative probability (arithmetic by hand)

For each neighbour I set a **constant weekly hazard λ** of a *detected, laboratory-confirmed* imported BDBV case and accumulate over the exposure window:

> **P(imported by +k) = 1 − (1 − λ)^k**, k = 1, 2, 3, 4 whole weeks (the anchor is itself a Sunday week-ending, §2.3).

A constant λ is retained. The national daily confirmation rate fell 9.9% for a second week, but the **export-relevant** provinces moved the other way again (Haut-Uélé +28.3%, Tshopo +26.7%, North Kivu +17.1% over eight days against a national +10.6%, §3.2), and two dormant Uganda-facing zones reactivated, so a declining λ is not supported; equally, WHO's "not yet a clear declining phase" does not support a rising one. Constant λ, with the level set from the redistribution evidence, is the defensible choice.

**Calibration of the λ scale (evidence, not memory):**
1. **Floor:** 0 detected importations in ≈138.9 country-weeks for the nine non-Uganda neighbours (§3.10) → rule-of-three 95% bound on the *average* per-country weekly rate ≈0.022, central value well under 0.01.
2. **Uganda's own record:** 15 importations in ~6 weeks with an open/closing border, then **0 in 10.0 weeks** with screening, PLFs and two border mobile laboratories running. λ_Uganda = 0.094 implies P(≥1 in 10 weeks) = 1 − 0.906^10 = 1 − 0.3726 = **0.627**, so observing zero had ≈37% probability — consistent, and it is why λ_Uganda is not pushed to 0.12.
3. **Ceiling:** WHO's 16 August "particularly high risk of importation" for Uganda, South Sudan and CAR, and its "cross-border spread remains elevated".
4. Everything between is scaled by (a) WHO's newest named-risk statement, then the priority tier, (b) whether the DRC province across that border has active transmission and how fast it is growing, (c) days since the last case in the nearest affected health zone, (d) evidenced PoE functionality and readiness on both sides.

For **local_transmission**:

> **P(local by +k) = P(imported by +k) × c_k**,

where c_k is the probability that, given a detected importation inside the window, at least one **onward generation** is also established and detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact-follow-up and 42-day "twice the maximum incubation period" rules — plus confirmation delay) must fit inside the window. Baseline **c = 0.09 / 0.17 / 0.23 / 0.28**, adjusted **up** for weak-detection/weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity or a completed repeat readiness assessment (Kenya, Rwanda, Tanzania, Republic of the Congo). The empirical anchor is the contrast in §3.10: Uganda's importations generated 5 local cases and 4 health-worker infections (six secondary cases detected during contact follow-up) in a weak-IPC private-clinic setting, whereas France and Germany generated none. **c_k itself is a structural prior** (no in-repo estimate exists); the absence of any licensed BDBV vaccine is the reason it is not pushed lower at +3/+4. The windows this round are one day shorter than last round's (7/14/21/28 vs 8/15/22/29); that effect on c_k is second-order and is absorbed by the 2-dp rounding, so the schedule is kept unchanged for comparability.

### Per-neighbour assessment, λ, and numbers

**1. Uganda — highest (λ = 0.094/wk → 0.09 / 0.18 / 0.26 / 0.33).** *(prior round λ 0.090; prior +4: 0.32)*
Still the only country in the set with **realized land importation** (15 imported cases, five documented pathways including long-haul trucking), and all four WHO-named international corridors point at it. Upward this round: **Aru reactivated on 28 August after 19 silent days, at CFR 75.0%**, on the frontier with Uganda and South Sudan; **Boga reactivated on 24 August after 34 silent days via a community death, CFR 100%**; **Tchomia produced cases on 21, 22, 23, 27 and 29 August** and stands at 57/25 on the Lake Albert crossing; **Beni active on the anchor day** at 138/100; **a live alert validated and referred at the Foner Kasindi point of control (Mutwanga) on 30 August**; **North Kivu jumped from 13 to 15 of 34 zones** (Biena, Manguredjipa, 26 August) with CFR 67.7%; **Mabalako's re-introduction still producing cases on 30 August**; and armed-group presence around three North Kivu points of control (29 August). Downward: **Mahagi 34 days quiet**, Ariwara 13 days quiet; the national confirmation rate fell 9.9%; screening coverage held at 97.5–98.2% over 254,000–265,000 travellers/day; and Uganda has now run **10.0 weeks with zero importations** while operating the most sensitive detection in the set. Net λ 0.090 → **0.094**.
Cumulative, exact: 1 − 0.906 = **0.094**; 1 − 0.906² = 1 − 0.820836 = **0.179164**; 1 − 0.906³ = 1 − 0.743677 = **0.256323**; 1 − 0.906⁴ = 1 − 0.673771 = **0.326229** → **0.09 / 0.18 / 0.26 / 0.33**.
`local_transmission`, c = 0.09/0.17/0.23/0.28: 0.008460 / 0.030458 / 0.058954 / 0.091344 → **0.01 / 0.03 / 0.06 / 0.09**.

**2. South Sudan — second (λ = 0.070/wk → 0.07 / 0.14 / 0.20 / 0.25).** *(prior λ 0.064; prior +4: 0.24)*
The province facing it grew **+28.3% in eight days** (173 → 222 confirmed, 97 deaths, 6 of 13 zones) with Pawa taking 5 new cases on the anchor day and Isiro active to 29 August — again the fastest-growing province in the country. On its corridor: **a body intercepted at the Magambe point of control (Isiro) on 26 August was released by the security before it could be swabbed, so 0% of intercepted bodies were secured that day, and INSP repeats the failure in the reports of 27, 28, 29 and 30 August**, with a validated live suspected case refusing transfer there on 29 August; **six Haut-Uélé points of control did not report on 30 August** and provincial report completeness stood at **36%**, the lowest in the country, the non-payment strike having run 15–30 August; and **Aru reactivated on 28 August** on the shared Uganda/South Sudan frontier at CFR 75.0%. WHO (16 August) keeps South Sudan among the three countries at **particularly high risk of importation** via the Ariwara–Aru–Mahagi corridor "onward to Eastern Equatoria State". Holding it down: **Aba and Doruma remain in alert mode without confirmed cases** (statement now 48 days old); 15.4 weeks with zero regional importations; South Sudan has a completed repeat readiness assessment, a tabletop exercise, two assessed treatment units, 80+ trained frontline workers in Juba, an ongoing regional deployment and the **Bangui framework**. λ 0.064 → **0.070**.
Cumulative, exact: 0.070 / 1 − 0.93² = 0.135100 / 1 − 0.93³ = 0.195643 / 1 − 0.93⁴ = 0.251948 → **0.07 / 0.14 / 0.20 / 0.25**.
`local_transmission`, c = 0.13/0.23/0.31/0.37 (raised: weak peripheral IPC in the Equatorias, partly offset by Juba capacity and Bangui): 0.009100 / 0.031073 / 0.060649 / 0.093221 → **0.01 / 0.03 / 0.06 / 0.09**.

**3. Central African Republic — third (λ = 0.032/wk → 0.03 / 0.06 / 0.09 / 0.12).** *(prior λ 0.026; prior +4: 0.10)*
WHO's 16 August statement naming CAR with Uganda and South Sudan at "particularly high risk of importation" still stands, and the mechanism thickened again: **Bas Uélé went from 2 to 3 of its 11 health zones** with **Ganga newly affected on 24 August**, and **Ganga produced the province's only new case of 30 August — the anchor day — a community death confirmed by post-mortem swab**, taking the province to **4 confirmed cases / 3 confirmed deaths, CFR 75.0%**. Three of the four provincial cases were detected dead, the signature of an unobserved chain. Capacity there deteriorated at the anchor: a **stockout of hydro-alcoholic gel, single-use gowns, handwashing devices and reusable aprons on 30 August**; no standards-compliant treatment centre and no case-management partner (28–29 August); the Ganga referral hospital assessed at **32.8%**; **point-of-control report completeness 55%**; and **persistent community resistance** blocking the decontamination of the Buta index household on five consecutive days (21–25 August), with three isolated alerts absconding at Poko. Held back from a larger move: **Buta has had no case in 18 days and Viadana none in 12**; three IPC rings are open; IPC inputs reached Bili, Titule and Bondo on 30 August; **CAR has completed a repeat readiness assessment**, retains a regional deployment and **hosted the Bangui meeting**; CAR's own detection capacity truncates the *detected*-importation event; and the distance from Buta/Viadana/Ganga to the frontier is static geography (§7). λ 0.026 → **0.032**.
Cumulative, exact: 0.032 / 1 − 0.968² = 0.062976 / 1 − 0.968³ = 0.092961 / 1 − 0.968⁴ = 0.121986 → **0.03 / 0.06 / 0.09 / 0.12**.
`local_transmission`, c = 0.15/0.26/0.34/0.40 (highest in the set — weakest detection and IPC, insecurity, community resistance — trimmed only for the completed repeat readiness assessment and Bangui): 0.004800 / 0.016374 / 0.031607 / 0.048794 → **0.01 / 0.02 / 0.03 / 0.05**.

**4. Rwanda — fourth (λ = 0.026/wk → 0.03 / 0.05 / 0.08 / 0.10).** *(prior λ 0.024; prior +4: 0.10)*
Its immediately adjacent DRC districts remain quiet: **Goma ended** (25 May), **South Kivu ended** (29 May), **Lubero still at one case since 2 August (28 days)** — the southward push has failed to develop across four rounds. But North Kivu is the outbreak's growth engine and is broadening: **836 cases / 566 deaths, CFR 67.7% (the country's highest, indicating late detection), 15 of 34 zones (44.1%, up from 13), last case 30 August**, +17.1% in eight days, with Katwa (390/257), Butembo (165/124), Beni, Masereka, Musienene, Mabalako, Mutwanga and the two 26 August zones all active. Control is degrading there: **Wazalendo combatants had to be sensitised around three points of control on 29 August**, the Ngalika morgue in Beni was stoned and a body removed on 24 August, and screening refusals hit records (3.07%) in the preceding week. Rwanda is Priority **1B**, has a shared contingency plan, maintains **entry restrictions** on travellers from DRC/Uganda/South Sudan and holds a completed repeat readiness assessment; WHO's 16 August statement does **not** name it among the countries at particularly high importation risk. λ 0.024 → **0.026**.
Cumulative, exact: 0.026 / 0.051324 / 0.075990 / 0.100014 → **0.03 / 0.05 / 0.08 / 0.10**.
`local_transmission`, c = 0.07/0.14/0.19/0.24 (lowered: 1B, plan, entry restrictions, repeat assessment): 0.001820 / 0.007185 / 0.014438 / 0.024003 → **0.01 / 0.01 / 0.01 / 0.02**.

**5. Burundi — fifth (λ = 0.015/wk → 0.02 / 0.03 / 0.04 / 0.06).** *(prior λ 0.014; prior +4: 0.06)*
Land border only with **South Kivu, where the episode ended on 29 May** — 93 days before the anchor. Offsetting: the province is still generating a suspected-case load (26 suspected isolated on 27 August across the Lwiro, FOMULAC, CUB and Nyangezi transit centres; 15 still followed in hospital on 29 August), so the alert flow on that frontier is live even without confirmations; **South Kivu's point-of-control report completeness was only 55.5% on 30 August**; a WHO regional preparedness deployment to Burundi remains ongoing; and Burundi is the **only Priority 1B country absent from the eight-country repeat-readiness list and absent from Bangui**. Priority **1B**. λ 0.014 → **0.015** — a minimal nudge for the completeness gap and the national intensification (60 zones, six provinces), held down by 93 days of silence across its own frontier. (The density of the Uvira–Bujumbura pair specifically is a structural prior.)
Cumulative, exact: 0.015 / 0.029775 / 0.044328 / 0.058663 → **0.02 / 0.03 / 0.04 / 0.06**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.001500 / 0.005360 / 0.011082 / 0.017599 → **0.01 / 0.01 / 0.01 / 0.02**.

**6. Republic of the Congo — sixth (λ = 0.013/wk → 0.01 / 0.03 / 0.04 / 0.05).** *(prior λ 0.011; prior +4: 0.04)*
Upward: after a quiet run 17–25 August, **the Kisangani hub re-activated — 2 confirmations in Makiso-Kisangani on 26 August and 2 more Tshopo cases on 27 August (one Makiso-Kisangani, one Bafwasende)** — taking the province to **19 cases / 8 deaths across 7 of 23 zones** and the city zone to 9 cases; WHO's 16 August warning names "Tshopo, and particularly the Kisangani transport hub … the potential for longer-distance dissemination towards Kinshasa" as the specific pathway. Tshopo's control network remains the weakest activated (**7 of 20 planned points**, 35.0% functionality, travellers sensitised only 76.8% on 30 August, police assigned to secure the provincial laboratory on 30 August, a provider threatened at Mangobo on 23 August). Downward: no Tshopo case on 28, 29 or 30 August; the Kisangani boat death is ~41 days old with no downstream confirmation; "Fleuve sans Ebola" trained 85 river shipowners; **RoC holds a completed repeat readiness assessment** and **attended Bangui**; and the route to Brazzaville still requires Kisangani → Kinshasa → the Pool, with **Kinshasa reporting no cases** and barge transit slow (structural prior). λ 0.011 → **0.013**, deliberately kept below CAR's.
Cumulative, exact: 0.013 / 0.025831 / 0.038495 / 0.051995 → **0.01 / 0.03 / 0.04 / 0.05**.
`local_transmission`, c = 0.10/0.18/0.24/0.29: 0.001300 / 0.004650 / 0.009239 / 0.015078 → **0.01 / 0.01 / 0.01 / 0.02**.

**7. Tanzania — seventh (λ = 0.0075/wk → 0.01 / 0.01 / 0.02 / 0.03).** *(prior λ 0.007; prior +4: 0.03)*
Borders the DRC across Lake Tanganyika — far from all six affected provinces, and the nearest DRC border province (South Kivu) has had no confirmed case since 29 May — plus Uganda, Rwanda, Burundi and Zambia, none of them currently affected. WHO Priority **2** and one of the eight high-priority countries with a **completed repeat readiness assessment**. Its role as a large regional transport hub (Kigoma–Kalemie, the Central Corridor) is a structural prior. λ nudged 0.007 → **0.0075** only for the national intensification (60 of 151 zones, six provinces).
Cumulative, exact: 0.0075 / 0.014944 / 0.022257 / 0.029590 → **0.01 / 0.01 / 0.02 / 0.03**.
`local_transmission`, c = 0.07/0.14/0.19/0.24: 0.000525 / 0.002092 / 0.004229 / 0.007102 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**8. Kenya — eighth (λ = 0.0060/wk → 0.01 / 0.01 / 0.02 / 0.02).** *(prior λ 0.0058; prior +4: 0.02)*
**No land border with the DRC**; exposure is strictly second-order, because both relevant intermediaries — Uganda and South Sudan — are unaffected. Retained above the far southern/western neighbours because the repo evidences the trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route), because air exportation is realized (France, Germany), and because WHO assessed Kenya's designated isolation units and finalised SOPs "for a potential importation event" (12 July) and Kenya holds a completed repeat readiness assessment. λ 0.0058 → **0.0060**, preserving its ranking below Tanzania (0.0238 vs 0.0296 at +4). WHO Priority **2**.
Cumulative, exact: 0.006 / 0.011964 / 0.017892 / 0.023785 → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.06/0.12/0.17/0.21 (lowest: assessed isolation units + finalised SOPs + repeat assessment): 0.000360 / 0.001436 / 0.003042 / 0.004995 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**9. Zambia — ninth (λ = 0.0053/wk → 0.01 / 0.01 / 0.02 / 0.02).** *(prior λ 0.005; prior +4: 0.02)*
Border with DRC's Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** across the repo's 77 spread records, and ~1,500–2,000 km from Ituri. The mechanism is the mining/trucking circuit INSP repeatedly names ("artisanal mining activities" among the factors favouring transmission), with **Nia-Nia / PK 51** as the outbreak's mining epicentre — still active, **215 confirmed cases / 113 deaths, last case 30 August** — and still the acknowledged source of the Wamba, Gombari and Bafwasende extensions. A real but indirect labour-circuit link (the Kasumbalesa crossing itself is a structural prior). WHO Priority **2**, with a completed repeat readiness assessment. λ 0.005 → **0.0053**.
Cumulative, exact: 0.0053 / 0.010572 / 0.015816 / 0.021032 → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.000530 / 0.001903 / 0.003954 / 0.006310 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**10. Angola — lowest (λ = 0.003/wk, unchanged → 0.01 / 0.01 / 0.01 / 0.01).** *(prior +4: 0.01)*
Border with Kongo Central / Kwango / Lunda — none affected; the greatest distance from active transmission in the set. WHO Priority **2** and one of the eight countries with a completed repeat readiness assessment.
Cumulative, exact: 0.003 / 0.005991 / 0.008973 / 0.011946 (the first three below the 0.01 reporting floor, reported at the floor) → **0.01 / 0.01 / 0.01 / 0.01**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.000300 / 0.001078 / 0.002243 / 0.003584 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

### Change versus the prior round (2026-08-25)

Compared on the **+4 column** (four weeks ahead of each round's own anchor), the only like-for-like comparison; the calendar-date effect is explained in §2.3.

| neighbour | prior λ | this λ | prior +4 imported | this +4 | driver of the change |
|---|---|---|---|---|---|
| Uganda | 0.090 | **0.094** | 0.32 | **0.33** | **Aru reactivated 28 Aug (CFR 75%)**, **Boga reactivated 24 Aug (CFR 100%)**, Tchomia active to 29 Aug, Beni active on the anchor day, **a validated alert at the Foner Kasindi point of control on 30 Aug**, North Kivu 13→15 of 34 zones — offset by Mahagi 34 d quiet, screening at 97.5–98.2%, and **10.0 weeks with zero importations** |
| South Sudan | 0.064 | **0.070** | 0.24 | **0.25** | Haut-Uélé **+28.3% in 8 days**; **a body released unswabbed at the Magambe control point 26 Aug, repeated in the reports of 27–30 Aug**; live suspect refusing transfer there 29 Aug; **six points not reporting and 36% provincial completeness on 30 Aug**; Aru reactivation on the shared frontier — offset by Bangui, repeat readiness assessment, Aba/Doruma still clear |
| **Central African Republic** | 0.026 | **0.032** | 0.10 | **0.12** | **Bas Uélé 2→3 zones (Ganga, 24 Aug) and a case on the anchor day itself (30 Aug, post-mortem)**, province CFR **75.0%**, **IPC stockout on 30 Aug**, five days of blocked decontamination at Buta — partly offset by 18 quiet days at Buta, 12 at Viadana, and CAR's readiness assessment and Bangui role |
| Rwanda | 0.024 | **0.026** | 0.10 | **0.10** | North Kivu 13→15 of 34 zones, +17.1%/8 d, CFR 67.7%, armed elements around three points of control (29 Aug) — offset by Goma/South Kivu ended and Lubero stalled at one case for 28 days |
| Burundi | 0.014 | **0.015** | 0.06 | **0.06** | South Kivu still silent (93 d) but its PoC completeness only 55.5% on 30 Aug and a live suspected-case load; Burundi still the only 1B country with no repeat readiness assessment and no Bangui seat |
| Republic of the Congo | 0.011 | **0.013** | 0.04 | **0.05** | **Kisangani re-activated: 3 Makiso-Kisangani confirmations on 26–27 Aug**, Tshopo to 19 cases; PoC network 7 of 20 planned, 76.8% sensitised, laboratory needing police protection — offset by three quiet days to the anchor, RoC's readiness assessment and Bangui |
| Tanzania | 0.007 | **0.0075** | 0.03 | **0.03** | national intensification only; own frontier unchanged |
| Kenya | 0.0058 | **0.0060** | 0.02 | **0.02** | still second-order |
| Zambia | 0.005 | **0.0053** | 0.02 | **0.02** | Nia-Nia mining focus still active (215/113) |
| Angola | 0.003 | **0.003** | 0.01 | **0.01** | unchanged |
| **ANY_NEIGHBOUR** | — | — | 0.66 | **0.67** | net of the above, mostly CAR, South Sudan and RoC |

---

## 5. `ANY_NEIGHBOUR` aggregate

**Assumption stated:** **approximate independence** across neighbours, ANY = 1 − ∏(1 − p_i) over the ten neighbours. This is only approximate: a regional surge (further Haut-Uélé growth spilling along the Aru/Aba–Doruma frontier, a Bas Uélé chain pushing north toward CAR, further Kasindi/Rwenzori growth lifting Uganda and Rwanda together, or one importation triggering heightened detection everywhere) would raise several p_i together, so the true joint probability of "≥1 neighbour" is somewhat **below** the independent product for the same marginals. The independent value is reported as instructed and is best read as a mild upper bound.

Aggregates are computed from the **unrounded** per-country hazards (the model's actual inputs), because 5–8 of the ten neighbours sit on the **0.01 reporting floor** and multiplying floored values inflates the aggregate — badly so for `local_transmission`.

Because the exposure windows are whole weeks this round, ∏_i (1 − p_i(+k)) = [∏_i (1 − λ_i)]^k exactly. The base product, computed step by step:

0.906 × 0.930 = 0.842580; × 0.968 = 0.815617; × 0.974 = 0.794411; × 0.985 = 0.782495; × 0.987 = 0.772323; × 0.9925 = 0.766530; × 0.994 = 0.761931; × 0.9947 = 0.757893; × 0.997 = **0.755619**.

**imported_case** (order UG, SS, CF, RW, BI, CG, TZ, KE, ZM, AO):

| horizon | unrounded p_i | Σ p_i | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|
| +1 | .094 .070 .032 .026 .015 .013 .0075 .006 .0053 .003 | 0.27180 | 0.755619 | 0.244381 | **0.24** |
| +2 | .179164 .135100 .062976 .051324 .029775 .025831 .014944 .011964 .010572 .005991 | 0.52764 | 0.755619² = 0.570960 | 0.429040 | **0.43** |
| +3 | .256323 .195643 .092961 .075990 .044328 .038495 .022257 .017892 .015816 .008973 | 0.76868 | 0.755619³ = 0.431428 | 0.568572 | **0.57** |
| +4 | .326229 .251948 .121986 .100014 .058663 .051995 .029590 .023785 .021032 .011946 | 0.99719 | 0.755619⁴ = 0.325995 | 0.674005 | **0.67** |

Bounds check against the **reported 2-dp CSV values** (so the check is reproducible from the CSV): Σ = 0.29 / 0.53 / 0.78 / 0.99 and max = 0.09 / 0.18 / 0.26 / 0.33 —
0.09 ≤ 0.24 ≤ 0.29 ✔; 0.18 ≤ 0.43 ≤ 0.53 ✔; 0.26 ≤ 0.57 ≤ 0.78 ✔; 0.33 ≤ 0.67 ≤ 0.99 ✔

**local_transmission** (these are not powers of a common base because c_k varies with k, so each horizon is computed separately; ∏(1−p_i) is evaluated as exp(−Σ[p_i + p_i²/2 + p_i³/3 + …]), the higher-order terms being carried explicitly):

| horizon | unrounded p_i (same order) | Σ p_i | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|
| +1 | .008460 .009100 .004800 .001820 .001500 .001300 .000525 .000360 .000530 .000300 | 0.028695 | 0.971624 | 0.028376 | **0.03** |
| +2 | .030458 .031073 .016374 .007185 .005360 .004650 .002092 .001436 .001903 .001078 | 0.101609 | 0.902337 | 0.097663 | **0.10** |
| +3 | .058954 .060649 .031607 .014438 .011082 .009239 .004229 .003042 .003954 .002243 | 0.199437 | 0.815554 | 0.184446 | **0.18** |
| +4 | .091344 .093221 .048794 .024003 .017599 .015078 .007102 .004995 .006310 .003584 | 0.312030 | 0.723999 | 0.276001 | **0.28** |

Worked example for +4: Σp = 0.312030, Σp²/2 = 0.010328, Σp³/3 = 0.000570, Σp⁴/4 = 0.000036 → −ln∏ = 0.322964 → ∏ = e^−0.322964 = 0.723999 → ANY = 0.276001.

**Declared rounding artefact.** Aggregating the *rounded* 2-dp values would instead give ≈0.10 / 0.15 / 0.20 / 0.29 for `local_transmission`, because `0.01` in the CSV is a **reporting floor** meaning "≤0.01 and not zero", not a literal 1%. Those figures should be read as upper bounds on the early horizons; the reported 0.03 / 0.10 / 0.18 / 0.28 are the central view. The same effect on `imported_case` is ≤0.02 and is immaterial.

Bounds check against the reported CSV values: Σ = 0.10 / 0.15 / 0.22 / 0.33; max = 0.01 / 0.03 / 0.06 / 0.09 —
0.01 ≤ 0.03 ≤ 0.10 ✔; 0.03 ≤ 0.10 ≤ 0.15 ✔; 0.06 ≤ 0.18 ≤ 0.22 ✔; 0.09 ≤ 0.28 ≤ 0.33 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.03 ≤ 0.24; 0.10 ≤ 0.43; 0.18 ≤ 0.57; 0.28 ≤ 0.67 ✔

---

## 6. Leading indicators to watch (would trigger a re-issue)

1. **Whether Aru's 28 August case is a single spillover or the resumption of a chain.** Aru sits on both the Uganda and the South Sudan frontier, has 8 cases with 6 deaths (CFR 75.0%), and its 19-day gap means the episode never cleared. A second Aru case, or any case at Ombayi / Sans Plainte / Kengezi-Base, is the highest-value single datum on the sheet — it moves Uganda **and** South Sudan together. Conversely, Aru passing 21 days from 28 August (18 September) with nothing would justify pulling both back.
2. **Whether the Haut-Uélé points of control resume swabbing and reporting.** A body released unswabbed at Magambe on 26 August with the failure repeated through 30 August, six points not reporting, and 36% provincial completeness are the most direct evidence in the repo of infectious remains crossing uncontrolled on the South Sudan-facing frontier. Restoration converts undetected arrivals into detected ones — raising measured `imported_case` while lowering `local_transmission`.
3. **Aba / Doruma (Haut-Uélé) moving from "alert mode" to a confirmed case.** Still the single most direct precursor for South Sudan, and the more so with the province at +28.3% per eight days. The repo's last statement on these zones is **13 July**, now 48 days stale.
4. **A fourth Bas Uélé health zone, or any case in a Bas Uélé zone on the CAR side of the province.** Ganga's second case on the anchor day, the province's 75.0% CFR and the 30 August IPC stockout make this the fastest-moving frontier in relative terms. A fourth zone pushes λ_CAR toward 0.045; Buta, Viadana and Ganga all passing 21 days (2, 8 and 20 September) would pull it back below 0.025.
5. **Any new confirmed case in Uganda.** It would be a re-introduction against a cleared baseline and would re-open the Uganda → Kenya / Rwanda / Tanzania / South Sudan chain, lifting four neighbours together. The dashboard has been frozen at 20/2 since 21 June and was re-scraped today with no change — watch it and the Bwera/Arua mobile laboratories.
6. **Whether Uganda reopens its official DRC crossings** now that its outbreak is over. The repo last evidences the closure in force on **19 July**; reopening would raise λ_Uganda materially, while continued closure keeps pushing movement to informal crossings.
7. **Whether the modest national decline is real.** Two consecutive weeks of falling daily rates (−12.6%, then −9.9%) but a plateau of 57–96/day, a still-rising CFR (48.4%), an isolation load at a series high (896 on 28 August) and alerts nearly doubling to ~2,000/day are jointly ambiguous. If a WHO weekly newer than report 14 confirms a genuine downturn **and** it reaches North Kivu, Haut-Uélé and Bas Uélé, the whole sheet should come down; if the decline stays confined to Ituri, it should not.
8. **A confirmed case downstream of Kisangani — in Mbandaka or Kinshasa.** Kisangani re-activated on 26–27 August after eight quiet days; a downstream case would sharply raise the Republic of the Congo. Conversely Tshopo passing 21 days from 27 August (17 September) with no case would lower it.
9. **North Kivu's control environment.** Armed-group presence around three points of control (29 August), the stoning of the Ngalika morgue and removal of a body (24 August), record screening refusals and two new zones on 26 August are the mechanisms by which arrivals shift from detected to undetected on the Uganda and (further south) Rwanda-facing side.
10. **WHO's next weekly external situation report and any re-issue of the priority framework.** Report 14 (data as of 16 August) is now **14 days behind the anchor** — the staleness has doubled since last round, and every neighbour-level risk tier in this forecast rests on it. A formal re-tiering of CAR, or any change to the "cross-border spread remains elevated" language, would move several neighbours at once.

---

## 7. Key uncertainties and structural priors (labelled)

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie, the Northern (Mombasa) Corridor and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography. Only the *existence* of intense cross-border movement with Uganda and South Sudan, the WHO-named corridors, the trucking-route importation, the Kasindi/Magambe/Tchomia/Ombayi body and alert movements, the Kisangani boat death, the Bafwasende/Wanie-Rukula river extension and the measured PoE traveller volumes are evidenced in the repo.
- *Where Ganga, Buta and Viadana sit inside Bas Uélé relative to the CAR frontier.* The repo evidences only that all three are health zones of Bas Uélé, that the province has 11 health zones and that Bas Uélé adjoins CAR. That they are a few hundred kilometres from the frontier rather than on it is static geography — it is the main reason λ_CAR was set at 0.032 rather than 0.05 despite the province's 75% CFR and a case on the anchor day.
- *Where Mutwanga, Biena and Manguredjipa sit relative to the Uganda and Rwanda frontiers.* The repo evidences only that they are North Kivu health zones newly affected on 21 and 26 August, and (for Mutwanga) that the "Foner Kasindi" point of control lies in that health zone. That Mutwanga is on the Rwenzori axis facing Uganda's Bundibugyo/Kasese side, and that Biena and Manguredjipa lie on the Lubero axis in the Goma direction, is static geography and is given only light weight.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; anchored qualitatively on the Uganda (5 local cases, 4 health-worker infections, six secondary cases detected during follow-up) versus France/Germany (none) contrast, on the absence of any licensed BDBV vaccine, and on a BDBV serial interval inferred from the repo's 21-day contact-follow-up and 42-day rules.
- *Relative national detection/response capacity.* That Rwanda, Kenya and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities plus a structural prior; the repo gives no country-by-country readiness scores, only the 58% Priority 1–2 average, the 31/47 coverage figure and the list of eight countries with completed repeat assessments.
- *Effect of Uganda's end-of-outbreak declaration on its border posture.* Not evidenced. I assume the closure and PoE screening persist through the window (as last reported on 19 July); relaxation would push λ_Uganda up.

**Uncertainties:**
- **The most important source in the sheet is now two weeks stale.** Every neighbour-level tier (the "particularly high risk of importation" list, the Priority 1A/1B/2 framework, the 21-day provincial decomposition, the Kisangani warning) comes from WHO's report 14 with data as of 16 August. No newer WHO weekly has been ingested. INSP and Africa CDC carry the anchor forward to 30 and 28 August respectively, but neither issues neighbour-level risk statements. This is the single largest epistemic gap this round.
- **The national trajectory remains ambiguous.** Two consecutive weekly falls in the daily confirmation rate, but a plateau at 57–96/day with 96 on 29 August, a CFR still climbing to 48.4%, an isolation load at a series high of 896, and alerts nearly doubling to ~2,000/day — as consistent with better case-finding as with control. I priced λ as constant rather than declining because the **export-relevant** provinces went the other way again (§3.2).
- **The reactivations cut against the "clearing frontier" reading.** Aru (19 days) and Boga (34 days) both resumed inside the anchor week, and both were detected at CFR 75–100%. That is direct evidence that apparent silence on a border zone can be undetected transmission rather than absence of transmission — which argues that the observed 15.4-week zero-importation record among neighbours is partly a *detection* record.
- **Detection, not arrival, defines the event.** In South Sudan, CAR or Zambia an importation could plausibly occur inside the window and be laboratory-confirmed after it — Buta's index case took **11 days from onset to confirmation**, and the DRC's index cluster ran ~6 weeks before confirmation. This truncates all `imported_case` probabilities and, more strongly, all `local_transmission` probabilities.
- **Source-side data quality is still visibly degrading.** Four of the last eight CSV rows are transposed or mis-parsed (§2.3), the anchor value had to be reconstructed from the INSP narrative rather than read from the CSV, and the anchor row's "confirmed cases" field actually contains the health-zone percentage. Where sources disagreed on a matching date I used the more authoritative one (INSP's narrative over the mis-parsed CSV; WHO/INSP over Africa CDC aggregation) and said so.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 10.0-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so it may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival.
- **No BDBV vaccine.** Any neighbour with an importation must rely on classic containment; PARTNERS and EBO-PEP are confined to DRC treatment centres. This is why `local_transmission` is not pushed to a negligible fraction of `imported_case` at +3/+4.
- **Correlated risk makes the independence assumption optimistic.** The most likely correlated scenario is a north-eastern one: continued Haut-Uélé growth with an uncontrolled Aru/Magambe corridor raising Uganda and South Sudan together, with Bas Uélé raising CAR alongside.
- **Fifteen weeks of zero importations remains the strongest single argument against all of these numbers.** 0 events in ≈138.9 country-weeks is real evidence that the regional barrier is holding better than corridor-based reasoning suggests. It is the main reason the nine non-Uganda neighbours stay at or below 0.25 at +4 despite WHO's "particularly high risk" language for three of them and despite three more health zones falling and two border zones reactivating inside the anchor week.
- **Interior values by design.** No probability is 0.00 or 1.00. Both extremes of the sheet (the 0.01 floor and 0.67) carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 8. Self-check performed

- All 88 probabilities ∈ [0,1], 2 dp. ✔
- Non-decreasing across +1 → +4 for all 11 `neighbour_country` values × 2 events. ✔
- `local_transmission ≤ imported_case` at every neighbour × horizon (equality only where both sit on the 0.01 reporting floor — Angola at every horizon, Republic of the Congo at +1, and Tanzania / Kenya / Zambia at the early horizons — flagged in §5). ✔
- `ANY_NEIGHBOUR`: max_i p_i ≤ ANY ≤ Σ_i p_i for both events at all four horizons, checked against the reported CSV values (tables in §5). ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- Row count: 10 neighbours × 2 events × 4 horizons = 80, plus 8 aggregate rows = **88 data rows** + header. 8 rows per neighbour. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`, identical to `forecasts/spread/2026-08-25.csv`. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France and Germany absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `days_from_anchor` = 7/14/21/28 from anchor 2026-08-30; horizon dates are Sundays verified against the WHO AFRO weekly cadence (report 11 = 07-26, 12 = 08-02, 14 = 08-16) and the Uganda dashboard weekday (2026-07-28 = Tuesday, re-scraped "35 days" later on Tuesday 2026-09-01, so 2026-08-30 is a Sunday). ✔
- Every epidemiological figure cited above traces to a file listed in §1; no internet, no code execution, all arithmetic done by hand and shown. ✔
