# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-09-15 (Tuesday; supplied by the run context — no clock available)
**anchor:** 2026-09-12 — DRC national cumulative **7,200 laboratory-confirmed cases and 3,475 confirmed deaths** (case fatality **48.3%**), **seven affected provinces**, **62 of 167 health zones (37.1%)** and 246 of 3,104 health areas, INSP situation report **N°121**
**source_countries:** `DRC` (see §2.1 — Uganda's outbreak status is still `ended` in WHO's newest weekly; it is priced as a neighbour at re-introduction risk)
**output:** `forecasts/spread/2026-09-15.csv` (88 data rows = 10 neighbours × 2 events × 4 horizons + 8 `ANY_NEIGHBOUR` rows)

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

---

## 1. Sources actually read (repository only, no internet, no code execution)

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series 2026-05-14 → last row **2026-09-12**. Rows used this round: 6,604/3,175/1,548/851 (09-05), **6,686/3,226/1,563/819 (09-06)**, 6,757/3,267/1,590/813 (09-07), 6,843/3,310/1,611/833 (09-08), 6,942/3,349/1,647/823 (09-09), 7,022/3,398/1,671/837 (09-10), 7,113/3,437 (09-11), **7,200/3,475 (09-12)**. The series is clean over the whole last three weeks; no reconstruction was needed |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-09-10** (7,022 / 3,398 / 1,671 / 837); `insp_fallback` date **2026-09-12**, report **N°121**, `insp.cd/sitrep-n121-mvebdb-12-09-2026/`, and a gap fallback for 09-11 (report N°120). Confirms the two newest CSV rows are INSP reporting days. The 09-12 fallback's `national_cumulative_recovered_cases = "7"` is a parse artefact and is **not used** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and **2026-07-28**: 20 confirmed, 2 deaths, **15 imported / 5 local**, 0 active contacts, 821 of 831 contacts completed 21-day follow-up, 18 recoveries, 5,465 travellers screened, total persons tested **3,525** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily case series 2026-05-15 → 2026-07-28; last new case **2026-06-21**; 0 new cases every day from 06-22 to 07-28 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of "**Tuesday, 28 July 2026**", "**Updated 49 days ago**" — i.e. re-scraped **15 September 2026, today**. 49 = 7×7, so **2026-09-15 is a Tuesday**; this fixes the weekday grid used in §2.3. Still 20 confirmed, 3,525 persons tested |
| `data/spread-summaries/spread_summary.json` | **80 location records** (up from 78). Country records: **DRC** (active, last case **2026-09-12**), **Uganda** (**ended**, last case 2026-06-21), France (ended), Germany. **Two new records this round: `Sud Ubangi` (province, first and last case 2026-09-10, active) and `Bulu` (health zone, Sud Ubangi, 2026-09-10, active)** — §3.6. Province records at the anchor: Ituri **5,615/2,559, CFR 45.6%, 28/36 zones, 78.0% of the national cumulative**; **North Kivu 1,269/786, CFR 61.9%, 16/34 zones**; Haut-Uélé **279/115, CFR 41.2%, 6/13**; Tshopo **28/10, CFR 35.7%, 7/23**; Bas Uélé **5/3, CFR 60.0%, 3/11**; Sud Ubangi **1/1, 1/16**; South Kivu (ended, 05-29). Border/corridor health zones: **Mutwanga (Kasindi) 6/2, cases on 11 and 12 Sep**; **Beni 222/162, CFR 73.0%, 14 cases on 12 Sep**; Butembo 236/152; Katwa 523/332; Mabalako 19/9 (09-11); Kalunguta 30/12 (09-12); Kyondo (09-10); Masereka 20/8 (09-12); Musienene 115/62 (09-12); Vuhovi 17/5 (09-12); Oicha (09-10); **Lubero 15/7 (09-11)**; **Biena 16/7 (09-12)**; Manguredjipa (09-10); Kayna (09-04); Goma (**ended**, 05-25); **Tchomia 69/25 (09-12)**; Aru (08-28); Ariwara (08-17); Mahagi (**silent**, 07-27); Adja (**silent**, 07-26); Boga (08-24); Nia-Nia 237/120 (09-12); Isiro 96/41 (09-11); Pawa 57/25 (09-11); Boma Mangbetu 32/14 (09-12); Wamba (09-10); Rungu (09-02); Gombari (08-20); **Bafwasende 7/1 (09-12)**; Mangobo 4/2 (09-12); Makiso-Kisangani (09-02); Kabondo (09-02); Buta (**silent**, 08-12); Viadana (08-18); **Ganga 3/2 (09-11)**. Also **WHO's weekly external situation report 17, data as of 2026-09-06** — the newest WHO weekly, ingested this round (§3.1) |
| `data/spread-summaries/screened_reports.json`, `data/context-summaries/screened_reports.json` | Newest reports ingested: **INSP daily to reporting day 2026-09-12** (SitRep N°121, screened today 2026-09-15); **INSP 2026-09-11** (N°120, screened today); **Africa CDC briefs to 2026-09-08** (screened today); **WHO AFRO weekly external situation report 17, data as of 2026-09-06**; plus a back-filled WHO weekly (report 13, data as of 2026-08-09) screened 09-13 that predates everything above and is not used |
| `data/context-summaries/context_summary.json` | WHO's risk assessment **as of 6 September 2026** (§3.10); WHO report 17's 21-day provincial decomposition; the readiness-assessment update in which **Burundi becomes the tenth of eleven high-priority countries with a completed repeat readiness assessment**; the 16 August named-country importation tiers; the CAR risk_assessment (16 August) and the Bangui multi-country meeting (14–15 August); South Sudan risk/readiness to 26 July; Kenya to 12 July; the AFC/M23 movement-restriction record (23 August); **new records 09-07 → 09-12: Fluvial-Corridor preparedness (11–12 Sep), Sud Ubangi transmitting no surveillance data (11–12 Sep), Buta Rubi Lisanga health centre closed 23 days (10 Sep), Haut-Uélé providers unpaid >2 months and total stockout of communication materials (9–11 Sep), North Kivu CREC actors unpaid >3 months (12 Sep), Bas-Uélé impassable roads and CREC demotivation (12 Sep), a patient absconding from isolation in Bas-Uélé (12 Sep), Tely (Isiro) enumeration refusal (7–9 Sep), Munzambaye (Butembo) decontamination refusal (9–10 Sep)** |
| `data/npi-summaries/npi_summary.json` | DRC PoE/PoC traveller volumes, screening coverage, strategic-point functionality, report completeness and alert detail **daily to 12 September 2026**; contact-follow-up series to 12 September; safe-burial and swabbing series to 12 September; bed occupancy to 12 September; ring-opening and decontamination to 12 September; Uganda measures (temporary closure of official DRC crossings announced 27 May 2026, PoE screening, mandatory digital Passenger Locator Forms, holding facilities, mobile laboratories at Bwera and Arua); the AFC/M23 movement-restriction announcement; WHO/Africa CDC advice **against** border closures |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine.** WHO (as of 6 September 2026) following **SAGE's 19 August 2026 conclusion** recommends ERVEBO be used for BDBV **only within a research protocol**, evidence for programmatic use being insufficient; 70,000 ERVEBO doses allocated 17 August (20,000 to a Phase 3 trial, 20,000 to the BRAVO effectiveness study); 2,007 people vaccinated across six health zones in three provinces (Makiso-Kisangani 1,083, Mangobo 195, Kabondo 156, Bafwasende 55 …); Oxford ChAdOx1 and Moderna mRNA-1469 at **Phase 1** with first Oxford results expected end-September; PARTNERS (MBP134 + remdesivir) and EBO-PEP (obeldesivir) trials confined to DRC treatment centres; case-management capacity 49 centres / 1,366 active beds as of 6 September |
| `reasoning/2026-09-08_spread-forecast.md`, `forecasts/spread/2026-09-08.csv` (and 09-01, 08-25, 08-18, 08-11, 08-04, 07-28) | **Prior** rounds. Schema, header and row order reproduced exactly. Used as a prior, not copied — every λ is re-derived below |

---

## 2. Frame

### 2.1 Affected (source) country set — `DRC` only, and why this differs from the task's default wording

The standing instruction names DRC **and Uganda** as currently affected. The repository does not support that, and the instruction's own clause "adjust the neighbour set if this set changes" requires the adjustment:

- `spread_summary.json`'s Uganda country record is **`ended`**; last case 21 June 2026.
- **WHO's weekly external situation report 17 (data as of 6 September 2026) — the newest WHO weekly in the repo — "lists Uganda's outbreak status as ended, with no new confirmed case and no new confirmed death in the last seven days and cumulative totals unchanged at 20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death (21 cases, 3 deaths, case fatality 14.3%)", while "WHO continues to assess the risk of spread to countries sharing land borders with the Democratic Republic of the Congo as high."**
- The Uganda case series ends 2026-07-28 with zero new cases since 2026-06-21, and the dashboard metadata records it as re-scraped "**49 days**" after its 28 July as-of date — i.e. **today, 15 September** — still showing 20 confirmed and 3,525 persons tested.

Therefore, exactly as in the 2026-08-04 → 2026-09-08 rounds:
- **source_countries = `DRC`** (single country), and the CSV keeps that value;
- **Uganda is a neighbour, not a source.** For Uganda, `imported_case` = at least one *new* laboratory-confirmed BDBV case, i.e. a **re-introduction against a cleared baseline**; its historical 20 cases do not count. `local_transmission` = ≥1 onward generation from such a re-introduction.

This preserves the row structure and comparability of the seven prior rounds (88 data rows).

### 2.2 Neighbour set (10 countries) — unchanged

The union of DRC's and Uganda's land-border neighbours minus the affected set {DRC}:

**Uganda, South Sudan, Central African Republic, Rwanda, Republic of the Congo, Burundi, Tanzania, Kenya, Zambia, Angola.**

(CSV row order follows this round's risk ranking; the Republic of the Congo moves above Burundi this round — §4.)

- **Kenya** is retained with the same caveat as the previous six rounds: it shares no land border with the DRC and, with Uganda and South Sudan unaffected, it has no adjacency to an affected country. It is kept because it is in the task's enumerated reference set, because the repo evidences a realized long-haul-trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route) and WHO preparedness activity aimed specifically at Kenya (12 July: designated isolation units assessed, SOPs finalised "for a potential importation event"), and because dropping it discards information. It is priced as a **second-order neighbour**, below Tanzania at +4. Dropping it would remove 8 rows and lower `ANY_NEIGHBOUR` imported at +4 from 0.72 to ≈0.72 (−0.007 unrounded).
- **Exclusions.** `spread_summary.json` carries country records for **France** (1 imported case 24 June, discharged 4 July, **no** secondary transmission; report 17 lists the status as ended) and **Germany** (US humanitarian worker medevaced from Bunia to Frankfurt on 12 July, **no** secondary transmission). Both are isolated imported/medevac cases with no border adjacency → excluded as instructed; used only as evidence that international exportation is realized and that rapid isolation prevented onward spread. **Ethiopia** is a WHO Priority 2 country but shares no land border with the DRC → excluded.
- No neighbour has acquired a country record: after **17.3 weeks** there is still **no confirmed BDBV case in any of the nine non-Uganda neighbours**, and none in Uganda for 83 days.

### 2.3 Anchor, weekday grid and horizons

**Anchor = 2026-09-12, value 7,200 confirmed / 3,475 confirmed deaths (CFR 48.3%).**

Three sources agree at the anchor and reconcile cleanly on matching dates, which is the strongest data-quality position of any round so far:
- The 2026-09-12 CSV row reads `7200 / 3475`; the metadata's `insp_fallback` gives the same values for report **N°121**; and `spread_summary.json`'s DRC record narrates that N°121 for the reporting day of 12 September "records 87 new confirmed cases nationally, including 28 community deaths confirmed by post-mortem swab, together with 10 confirmed intra-CTE deaths, bringing the national cumulative total to 7,200 confirmed cases and 3,475 confirmed deaths (case fatality 48.3%). The new cases were notified in Ituri (44), North Kivu (37), Haut-Uélé (3) and Tshopo (3), while Bas-Uélé, South Kivu and Sud Ubangi recorded none; no new health zone was affected in the last 24 hours, the country remaining at 62 of 167 affected health zones (37.1%)."
- **WHO's report 17 (data as of 6 September) records 6,686 confirmed cases and 3,226 confirmed deaths (CFR 48.3%)** — *exactly* the repo's INSP-derived CSV row for 2026-09-06. Where WHO and INSP are compared on a matching date they now agree to the unit; no reconciliation adjustment was required. Where an aggregator (Africa CDC) differs, WHO/INSP is used.
- Province records sum consistently: 5,615 + 1,269 + 279 + 28 + 5 + 1 + 1 (South Kivu) = 7,198 ≈ 7,200.

Residual artefacts noted and **not** used in any arithmetic: the 2026-08-05 and 2026-08-06 rows remain mis-parsed; `national_cumulative_suspected_cases` has not updated since 2026-08-04 and `suspected_deaths` since 2026-07-11; the 09-12 `recovered_cases` fallback value of "7" is a parse artefact. The affected-health-zone **denominator changed from 151 to 167** between N°114 and N°121, so the 40.4% (09-05) and 37.1% (09-12) percentages are not comparable — only the numerator (61 → 62) is.

**Weekly week-ending is Sunday — verified two ways.** (i) WHO AFRO weekly external situation reports run report 15 (data as of 08-23), 16 (08-30) and now **17 (09-06)** on a strict 7-day cadence with Sunday cut-offs. (ii) The Uganda dashboard pins 2026-07-28 = Tuesday and its "**49 days ago**" scrape (49 = 7×7) pins **2026-09-15 = Tuesday**, so 09-13 and 09-20 are Sundays and the anchor 2026-09-12 is a **Saturday**.

Horizons are the next four Sunday week-endings **on or after** forecast_date 2026-09-15 (2026-09-13 falls before it and is excluded):

| horizon | horizon_date (Sunday) | days_from_anchor | exposure window w_k = days/7 |
|---|---|---|---|
| +1 | 2026-09-20 | 8 | 1.142857 |
| +2 | 2026-09-27 | 15 | 2.142857 |
| +3 | 2026-10-04 | 22 | 3.142857 |
| +4 | 2026-10-11 | 29 | 4.142857 |

Probabilities are **cumulative** (event observed by the end of the week ending `horizon_date`). Because the anchor is a Saturday, the windows are one day longer than whole weeks; the fractional exponents are carried explicitly in §4.

**Comparability with last round.** Last round's +2/+3/+4 were 2026-09-20 / 09-27 / 10-04 — this round's +1/+2/+3. Only the **+4 column** (2026-10-11, a new date) is directly comparable with the prior round's +4 as a statement about "four weeks ahead"; that comparison is tabulated at the end of §4. Where this round gives a *lower* number for the same calendar date (e.g. Uganda at 09-20: 0.20 last round with 15 days of exposure, 0.12 this round with 8 days), that is not an inconsistency — seven of those days have elapsed with no importation anywhere, so the residual window is shorter.

---

## 3. Evidence that drives the export hazard (all traced to §1 files)

### 3.1 Source-side pressure: a high plateau nationally, with WHO measuring a modest national decline that masks a violent redistribution east

- Confirmed cases by INSP reporting day, on clean 7-day windows: 08-22 **5,514** → 08-29 **6,041** (+527, 75.3/day) → 09-05 **6,604** (+563, 80.4/day) → **09-12 7,200 (+596, 85.1/day)**. That is a **third consecutive weekly rise in the daily confirmation rate** (+6.8%, then **+5.9%**), though the pace of the rise is easing. The daily series behind it (N°115–N°121): 06 Sep **82**, 07 Sep **71**, 08 Sep **86**, 09 Sep **99**, 10 Sep **80**, 11 Sep **91**, 12 Sep **87**.
- **Crude CFR essentially flat: 48.1% (09-05) → 48.3% (09-12)**; 300 confirmed deaths added in the week.
- **WHO report 17 (data as of 6 September) cuts the other way at national level and says so explicitly:** confirmed cases fell **5.3%** and deaths **9.9%** between the 21-day periods 27 July–16 August and 17 August–6 September, but WHO "cautions that the modest national decline masks divergent provincial trajectories and should be interpreted cautiously". I treat the national level as a **plateau** and price the *redistribution*, which both sources agree on.
- Geography: **62 of 167 health zones**, the 62nd being **Bulu (Sud Ubangi)**, a **seventh** affected province (§3.6). WHO report 17 records **52 of 61 health zones in five provinces (85.2%) with at least one confirmed case in the most recent 21 days**; the nine with none were Adja, Kambala and Mahagi (Ituri), **Goma (North Kivu)**, Lubunga, Tshopo and Wanie-Rukula (Tshopo), Miti-Murhesa (South Kivu) and **Buta (Bas-Uélé)**.
- Health-worker infections rose to **167 confirmed with 47 deaths** (WHO, 6 September), from 155/45.
- **Case-management load is at series highs and the transfer gap is the key operational failure:** WHO reports that during 31 August – 6 September **all 2,480 validated suspected cases were investigated (100%) but only 1,319 (53.2%) were isolated and transferred to treatment centres**; INSP's anchor-day figure is worse — 445 validated suspected cases, **197 transferred (44.3%)**. **North Kivu ran at 141.4% bed occupancy on 10 September, 139.0% on 11 September and 150.0% on 12 September (342 patients), with 49% of patients cared for outside Ebola treatment centres and no bed available at Butembo or Katwa.**

### 3.2 The central finding of this round: North Kivu has become the leading province, and Kasindi's own health zone is now confirming cases

Provincial cumulative growth over the **7 days 5 → 12 September**, from the province records:

| province | 5 Sep | 12 Sep | growth | faces |
|---|---|---|---|---|
| **Tshopo** | 22 | **28** | **+27.3%** | riverine route west toward RoC |
| **North Kivu** | 1,000 | **1,269** | **+26.9%** | Uganda (Kasindi/Rwenzori), then Rwanda via Lubero/Goma |
| **Bas Uélé** | 4 | **5** | +25.0% (1 case) | CAR |
| **Haut-Uélé** | 249 | **279** | +12.0% | South Sudan |
| National | 6,604 | **7,200** | +9.0% | — |
| Ituri (interior epicentre) | 5,326 | **5,615** | +5.4% | — |
| **Sud Ubangi** | 0 | **1** | **new province** | RoC and CAR (Ubangi river) |

WHO's independent 21-day decomposition in report 17 (27 July–16 August vs 17 August–6 September) is the strongest evidence in the repo and points the same way:
- **North Kivu +47.4%** in confirmed cases (293 → 432), deaths +12.9% (224 → 253); WHO describes "a marked and sustained increase … which reached its **highest incidence since the start of the outbreak** and has now surpassed 1,000 cumulative confirmed cases", naming **Butembo, Katwa and Beni among established hotspots showing strong resurgence**.
- **Ituri −18.3%** (1,356 → 1,108), share of cumulative cases down from 82.2% to 80.2% — though WHO names Bunia, Nizi, Mangala, Bambu, Komanda, Lita and Mandima as zones with renewed or increasing transmission, so the provincial decline is not uniform.
- **Haut-Uélé +14.0%** (100 → 114), deaths +2.4% — a sharp deceleration from the **+122.2%** WHO measured one report earlier.
- **Tshopo**: 8 confirmed cases and 2 deaths in the 21 days; **Bas-Uélé**: 3 cases and 2 deaths; **South Kivu**: no recent transmission.

On **11 September North Kivu notified 50 of the 91 national cases (54.9%) — more than any other province, the first time it has overtaken Ituri**. The interior epicentre is receding while the Uganda-facing province accelerates.

### 3.3 Uganda-facing front: the Kasindi border health zone is now producing cases, and bodies are crossing Lake Albert and Mahagi unswabbed

Upward:
- **North Kivu 1,269 confirmed / 786 deaths (CFR 61.9%) across 16 of 34 zones**, contributing 37 of the anchor day's 87 cases from Beni (14), Katwa (10), Butembo (6), Musienene (2), Biena, Kalunguta, Masereka, Mutwanga and Vuhovi.
- **Beni 222/162, CFR 73.0%** — up from 163/121 on 09-05 (**+36% in a week**), 14 cases on the anchor day; WHO names it among the hotspots in "strong resurgence". Butembo 236/152, Katwa 523/332.
- **Mutwanga — the Kasindi crossing health zone — confirmed cases on 11 and 12 September and now stands at 6/2**, from 2/2 on 31 August. In previous rounds Kasindi appeared only as a *point-of-control alert*; it is now a transmitting health zone on the border.
- **Mabalako 19/9** (from 8/6 a week earlier), **Kalunguta 30/12** (from a new episode on 3 September), **Masereka 20/8**, Kyondo, Oicha, Vuhovi 17/5, Musienene 115/62 — the whole Rwenzori belt is active.
- **Tchomia (Lake Albert crossing) 69/25**, cases on 11 and 12 September. WHO names the Bunia–Tchomia corridor.
- **Point-of-entry alerts on the anchor day are the sharpest single signal:** six alerts, **all concerning dead bodies and none a validated live alert — five in Ituri, where three bodies were intercepted at the Kasenyi point of control (Tchomia health zone) and two in the Mahagi health zone (Anzida and Barrière DGDA points of control), two of them swabbed with negative results while three passed without swab documentation (40% of bodies swabbed or secured)**. Earlier in the window a validated live alert at the **Kasindi point of control (North Kivu) was referred to CS Bunji**.
- **Detection capacity in the highest-incidence province is degrading:** North Kivu's **CREC community-engagement actors have not been paid for more than three months and are demotivated** (12 September), and community alert notification in the province collapsed from **394 of 450 expected (87.5%) on 10 September to 241 (53.5%) on 11 September and 174 (38.6%) on 12 September**. Decontamination reached only **10 of 66 identified households (15.2%)** on 12 September, with teams still to be activated, trained and motivated in Katwa, Biena, Masereka and Kyondo, and only 31 of 48 expected rings opened (64.6%). A family at Munzambaye (Butembo) refuses household decontamination (9–10 September).
- **North Kivu at 150.0% bed occupancy with 49% of patients cared for outside treatment centres and no bed at Butembo or Katwa** — infectious patients being managed in non-ETC settings within ~50 km of the Kasindi corridor.

Downward:
- **The point-of-entry network has been repaired.** On 10, 11 and 12 September INSP records **all strategic points of entry and control functional (100%)** — against "only 1 of Ituri's 11 strategic points (9.1%) without interruption" at the last anchor — with reporting completeness rising **86.3% (101/117) → 88.9% (104/117) → 90.6% (106/117)** and screening coverage 98.1% / 97.7% / 97.9% over **180,107 / 269,580 / 260,928** travellers a day. Residual holes: the Nzebi strike continues, insecurity still prevents commissioning of Avakubi, supervision mobility is short at Rwampara and Bunia, and five Haut-Uélé points (Dusu, Apodo, Aungba, Gossamu, Doko) did not report for poor network connection.
- **National contact follow-up 88.0% on 12 September** (Ituri 88.7%, North Kivu 87.6%, Bas-Uélé 83.4%, Tshopo 82.0%, Haut-Uélé 70.7%) — above the 85% threshold and above the 86.3% at the last anchor.
- **The West Nile axis keeps cooling:** **Mahagi silent (last case 27 July — 47 days)** and named by WHO report 17 among the nine zones with no case in 17 August–6 September, **Adja silent (26 July — 48 days)**, **Ariwara 26 days quiet**, **Aru 15 days quiet**, Boga 19 days quiet.
- **Uganda has now run 83 days (11.9 weeks) with zero importations** while operating the most sensitive detection in the set (mobile laboratories at Bwera and Arua, mandatory digital Passenger Locator Forms, holding facilities, 31 district task forces, six regional EOCs) and holding a completed repeat readiness assessment; WHO report 17 still lists its outbreak status as ended.

**Net: λ_Uganda 0.098 → 0.104.** The border health zone itself is transmitting, Beni is resurging at 73% CFR, WHO measures +47.4% and "highest incidence since the start", and three bodies crossed Uganda-facing points of control undocumented — but the PoE network is materially better than it was a week ago and the event-free run is a week longer.

### 3.4 South Sudan-facing front: still sustained, but the explosive growth has stopped

- **Haut-Uélé 279/115 (CFR 41.2%) across 6 of 13 zones, active on the anchor day** (3 cases, all in **Boma Mangbetu**, now 32/14). Pawa 57/25 (5 cases on 11 September), Isiro 96/41 (11 September), Wamba (10 September), Rungu (2 September), Gombari (20 August). **None of the province's zones appear among WHO's nine zones with no case in the last 21 days** — all six remain active.
- But **WHO report 17 measures the province at +14.0% over 21 days, against +122.2% in the previous report** — the single largest deceleration on the sheet, and the reason λ_South Sudan does not rise.
- Continuing weaknesses: **contact follow-up 70.7% on the anchor day — the weakest of the five reporting provinces**; **five points of entry and control (Dusu, Apodo, Aungba, Gossamu, Doko) still not transmitting** on 12 September; **response providers unpaid for more than two months** (10–11 September) with "demotivation of the personnel for want of payment"; **a total stockout of visibility tools and communication materials in all of the province's affected health zones** (9–11 September); **a refusal of enumeration at Tely (Isiro)** persisting 7–9 September; a rumour that the sick are shut in under the tents of the Isiro referral hospital (7–9 September).
- Improving: on the anchor day a body intercepted at the **PK10 Route Poko point of control (Isiro) was isolated, swabbed and validated (100% of bodies secured)** — against the Magambe failures of late August, when a body was released unswabbed on five consecutive days.
- **Aru**, on the shared Uganda/South Sudan frontier, has had **no case for 15 days**. **Aba and Doruma**, the Haut-Uélé zones on the South Sudan frontier, "remained only in alert mode, without confirmed cases" — INSP, **13 July**, still the newest statement anywhere in the repo (**61 days stale**).
- Holding it down further: 17.3 weeks with zero regional importations; South Sudan's completed repeat readiness assessment, tabletop exercise, two assessed treatment units, 80+ trained frontline workers in Juba, an ongoing WHO regional deployment and the **Bangui framework of 14–15 August**.

**Net: λ_South Sudan 0.072 → 0.070.**

### 3.5 CAR-facing front: Bas Uélé has resumed, and the outbreak has reached a province on the Ubangi

- **Bas Uélé reactivated.** INSP report N°120 for 11 September "records 1 new confirmed case in Bas Uélé Province, notified in Ganga health zone … a living case confirmed from the single sample the province received and tested that day, and explicitly describes the province as notifying a confirmed case **after more than 10 days**". The province rises to **5 confirmed / 3 deaths (CFR 60.0%) in 3 of 11 zones**; Ganga stands at 3/2. Zone clocks at the anchor: **Buta 31 days (silent, and named by WHO among the nine zones with no case in the last 21 days), Viadana 25 days, Ganga 1 day.**
- WHO report 17: "low but intermittent transmission", 3 confirmed cases and 2 deaths in the most recent 21 days.
- **Response capacity remains the country's weakest and deteriorated further:** the **Rubi Lisanga reference health centre in Buta has been closed for 23 days, interrupting the health zone's priority activities** (10 September); **a stockout of ERVEBO at Buta has suspended vaccination of the province's priority target groups** since about 5 September (INSP 9–12 September, corroborated by Africa CDC for 5, 7 and 8 September); **compliant triage units are absent from the 20 hotspot health-care establishments of five Bas-Uélé health zones** (12 September); **roads are impassable**, CREC actors lack transport and are demotivated, and report transmission from the health zones is weak (12 September); **a patient absconded from isolation on the anchor day** (one of two exits recorded).
- Improving: **Bas-Uélé contact follow-up reached 83.4% on 12 September** (151/181), up from 70.4% at the last anchor and from WHO's measured 46% weekly average in late August.
- **The decisive new fact is §3.6: Sud Ubangi, which faces CAR across the Ubangi, is now an affected province.**
- Holding it down: CAR's completed repeat readiness assessment, ongoing regional deployment and Bangui host role; the smallest movement volume of the affected provinces; and the distance from Buta/Viadana/Ganga to the frontier (structural prior, §7).

**Net: λ_CAR 0.030 → 0.036.**

### 3.6 The single most important new development: Sud Ubangi is affected, and it is a river-frontier province with no surveillance

- **INSP's situation report N°119 for 10 September 2026 declares Sud Ubangi the seventh affected province**, reached through **Bulu health zone**, which notified **1 confirmed case: a 23-year-old man who had left South Kivu Province on 10 July 2026, recorded as a community death confirmed by post-mortem swab** (the single sample analysed in the province returned positive, positivity 100.0%). The province stands at **1 confirmed case / 1 confirmed death (CFR 100.0%) with 1 of its 16 health zones affected**, raising the national count to 62 of 167.
- **The route is documented.** Report N°120 notes "the decontamination of a room of the **REKAPI polyclinic in Kabondo health zone (Tshopo Province)** after the passage of the confirmed case who had come from Sud-Ubangi, indicating that the case had **transited Kisangani**". So a case originating in South Kivu travelled the **Congo-River / Kisangani axis all the way to the Ubangi frontier** — the exact "longer-distance dissemination" pathway WHO singled out for the Kisangani transport hub on 16 August. It is no longer hypothetical.
- **The province cannot be monitored.** INSP records for 11 and 12 September that **all of Sud Ubangi's alert indicators — alerts received, verified, validated, investigated and transferred — are carried as "not available"**, that the province "appears in none of the report's point-of-entry, infection-prevention, case-management, risk-communication or logistics sections", and that **the listing of contacts around its first confirmed case was still under way on 11 September**. Only six of the seven affected provinces contribute to the national alert picture.
- **INSP has escalated this into a standing key message:** the reports for **11 and 12 September call for preparedness and response to be strengthened in the provinces of the Fluvial Corridor** and, on 12 September, "and the other at-risk provinces", placing the readiness of the Congo River axis among the priority actions.
- Against it: **no further case in Sud Ubangi on 11 or 12 September**; the index case is dead; and the province is 1 case, not a chain.

*That Sud Ubangi faces the Republic of the Congo and the Central African Republic across the Ubangi river is static border geography — a structural prior (§7). What is evidenced in the repo is the province's affected status, the Kisangani transit, the total absence of surveillance reporting there, and INSP's own Fluvial-Corridor alarm.*

### 3.7 The Republic of the Congo pathway: Tshopo still transmitting, and now a realized western jump

- **Tshopo 28/10 (CFR 35.7%) across 7 of 23 zones**, active on the anchor day with cases in **Bafwasende (2)** and **Mangobo (1)**. Bafwasende has gone 5 → 7 cases on 11 and 12 September — a road/river zone on the Kisangani–Ituri axis; Mangobo (Kisangani urban) stands at 4/2.
- WHO report 17: "low but intermittent transmission", 8 cases and 2 deaths in the most recent 21 days, with three Tshopo zones (Lubunga, Tshopo health zone, Wanie-Rukula) reporting none — so recent transmission is confined to the Kisangani agglomeration and Bafwasende.
- Tshopo's network: **18 of 30 planned points of control activated** (12 September); contact follow-up 82.0%; only **10 of 15 expected triage units installed** by 12 September; detainees show weak vaccination adherence (11 September).
- **The Sud Ubangi case transited Kisangani (§3.6)**, which is the mechanism by which the Congo-River corridor toward Mbandaka, Kinshasa and the Ubangi/Brazzaville axis would be realized.
- Against it: RoC holds a completed repeat readiness assessment and attended Bangui; Kinshasa still reports no cases; the route from Kisangani to Brazzaville still requires slow barge transit (structural prior).

**Net: λ_RoC 0.015 → 0.023 — the largest relative rise of the round, and the reason RoC moves above Burundi in the ranking.**

### 3.8 Rwanda-facing districts: the southward push continues, but Goma is the one North Kivu zone that is clean

Upward:
- **Lubero 15 confirmed / 7 deaths** — from 6/4 a week earlier (**+150%**), with 5 cases on 11 September; **Biena 16/7** (from 7/5); **Kalunguta 30/12**; **Vuhovi 17/5**; **Masereka 20/8**; **Musienene 115/62**; **Manguredjipa** (10 September); **Kayna** (4 September, North Kivu's 16th zone). This is a coherent, still-extending push down the **Butembo–Lubero–Kayna axis** that WHO names as the **Butembo–Beni–Goma** corridor.
- Behind it a province at **1,269 cases, CFR 61.9%, highest incidence since the outbreak began, 150.0% bed occupancy with 49% of patients outside treatment centres**, decontamination teams absent in Katwa, Biena, Masereka and Kyondo, and community alert notification down to 38.6%.

Downward:
- **WHO report 17 "again names Goma, in North Kivu, as the only health zone of that province reporting no confirmed case during the most recent 21 days (17 August – 6 September 2026), one of nine such health zones nationally."** Goma's last confirmed case remains **25 May — 110 days**. The one zone that would funnel the corridor into Rwanda is the one zone in the province that is clean.
- **South Kivu shows no recent transmission** (WHO report 17); Miti-Murhesa among the nine clean zones.
- Rwanda is Priority **1B**, has a shared contingency plan, maintains **entry restrictions** on travellers who had been in DRC/Uganda/South Sudan, holds a completed repeat readiness assessment, and is **not** named in WHO's 16 August "particularly high risk of importation" list.
- **AFC/M23 movement restrictions** on travel to and from Ebola-affected government-controlled areas (announced by 23 August; operational implications "still being assessed") cut precisely that corridor.

**Net: λ_Rwanda 0.028 → 0.030.**

### 3.9 Burundi-facing front: 106 days of silence, a border that cannot hold a case, but now a completed readiness assessment

- South Kivu's episode **ended on 29 May — 106 days before the anchor** — and WHO report 17 states that **no recent transmission is evident in Sud-Kivu**, the only affected province without active transmission.
- Against that, INSP repeats on 12 September that **isolation facilities remain absent at the Kavimvira, Kalundu Port SNCC and Baraka points of entry in South Kivu** — a frontier that cannot hold a detected case — and South Kivu transmitted **no alert data at all on 10 September** (alerts reported from only five of the seven affected provinces that day). The Sud Ubangi index case is a reminder that **a South Kivu resident travelled ~1,500 km and was only detected post-mortem**.
- **New dampener:** WHO now records that **ten of the eleven high-priority countries have completed repeat readiness assessments — Angola, Burundi, CAR, South Sudan, Tanzania, Kenya, the Republic of the Congo, Rwanda, Uganda and Zambia, Burundi being newly added to the previous nine.** Burundi is no longer the outlier it was in every prior round. Regional technical deployments continue there.

**Net: λ_Burundi 0.0165 → 0.016.**

### 3.10 Authoritative overall risk levels (calibration ceiling/floor)

- PHEIC 16 May: **low globally, high regionally**.
- **WHO maintains its assessment as of 6 September 2026 — the newest formal risk statement in the repo:** "the risk of further spread remains **very high within the Democratic Republic of the Congo** and **high for neighbouring countries sharing land borders with it**, while remaining **low elsewhere in Africa and globally**, the assessment reflecting sustained transmission, continued geographic expansion, high mortality, population mobility, insecurity and persistent response challenges." Report 17 restates: "WHO continues to assess the risk of spread to countries sharing land borders with the Democratic Republic of the Congo as high."
- WHO, 16 August 2026 (still the newest **named-country** statement): **Uganda, South Sudan and the Central African Republic remain at particularly high risk of importation** given their proximity, established cross-border population movements and connectivity along major mobility corridors.
- WHO regional priority tiers (unchanged since 7 June): **1A** DRC, Uganda; **1B** South Sudan, Burundi, Rwanda; **2** Angola, CAR, Republic of the Congo, Ethiopia, Kenya, Tanzania, Zambia; **3** all others. Where the **16 August named-country list** conflicts with the **7 June tier list** (CAR in Priority 2, below Burundi and Rwanda), I follow the newer, dated, explicitly importation-focused statement — the basis of CAR's placement third.
- Readiness: assessment coverage **66% of 47 Member States**, average readiness score among Priority 1 and 2 countries **58%**, **ten of eleven high-priority countries with completed repeat readiness assessments** (all ten neighbours), regional deployments continuing in Burundi, CAR, DRC and South Sudan.
- Named corridors: **Ariwara–Aru–Mahagi** → Uganda's West Nile and onward to **Eastern Equatoria (South Sudan)**; **Bunia–Nizi–Mahagi**; **Bunia–Tchomia (Lake Albert)**; **Beni–Kasindi**; internally **Bunia–Mongbwalu–Wamba–Isiro**, **Bunia–Komanda–Mambasa–Nia-Nia–Kisangani** and **Butembo–Beni–Goma**; and now, from INSP, **the Fluvial Corridor**.
- **No usable BDBV vaccine, and an explicit restriction on the substitute in use.** Following **SAGE's conclusion of 19 August 2026** that available evidence remains insufficient for programmatic use, **WHO recommends ERVEBO be used for BDBV only within a research protocol**; 2,007 people have been vaccinated across six health zones in three DRC provinces, and Bas-Uélé is in ERVEBO stock rupture. Candidate BDBV vaccines (Oxford ChAdOx1, Moderna mRNA-1469) are at **Phase 1**. **A neighbour cannot ring-vaccinate around an importation** — this raises P(local | imported) but not P(imported).

### 3.11 Realized importation precedent — still the strongest single dampener

- **Uganda: 15 imported and 5 local confirmed cases**, five documented pathways including a truck driver on the DRC–Uganda international route. Importations clustered ~11 May – 19 June and then **stopped**: **zero** importations into Uganda in the **83 days (11.9 weeks)** from 21 June to 12 September, while DRC border-zone transmission continued throughout and Uganda kept testing (3,525 persons tested).
- **Zero** confirmed importations into any of the other nine neighbours over the **17.29 weeks** from 14 May to 12 September ≈ **155.6 country-weeks with 0 events**. A rule-of-three bound puts the 95% upper limit on the *average* per-country weekly hazard at ≈3/155.6 ≈ **0.019**, with a central value well below 0.01.
- **France** 1 imported case, no secondary transmission (report 17 lists it as ended); **Germany** 1 medevac, no secondary transmission. **No new country has reported a case since Germany on 12 July — 62 days before the anchor.**

---

## 4. Method: constant weekly hazard → cumulative probability (arithmetic by hand)

For each neighbour I set a **constant weekly hazard λ** of a *detected, laboratory-confirmed* imported BDBV case and accumulate over the exposure window:

> **P(imported by +k) = 1 − (1 − λ)^{w_k}**, with w_k = 8/7, 15/7, 22/7, 29/7 = 1.142857, 2.142857, 3.142857, 4.142857 (the anchor is a Saturday, §2.3).

Because w_k is fractional, each value is computed as **1 − exp(−L·w_k)** with **L = −ln(1−λ)** expanded by series; L and every exponential are shown.

A constant λ is retained. The national daily confirmation rate rose for a third consecutive week (+5.9%) while WHO measured a −5.3% national 21-day change; the two are reconciled as a **plateau**, so neither a rising nor a falling λ is supported at national level. What *is* supported is a re-set of the *level* for each frontier from the redistribution evidence (§3.2), which INSP and WHO corroborate independently.

**Calibration of the λ scale (evidence, not memory):**
1. **Floor:** 0 detected importations in ≈155.6 country-weeks for the nine non-Uganda neighbours (§3.11) → rule-of-three 95% bound on the *average* per-country weekly rate ≈0.019, central value well under 0.01.
2. **Uganda's own record:** 15 importations in ~6 weeks with an open/closing border, then **0 in 11.9 weeks** with screening, PLFs and two border mobile laboratories running. λ_Uganda = 0.104 implies P(≥1 in 11.9 weeks) = 1 − e^(−0.109815 × 11.857) = 1 − e^(−1.302088) = 1 − 0.271944 = **0.728**, so observing zero had ≈27% probability — not rejected at conventional levels, and the reason λ_Uganda is not pushed to 0.12.
3. **Ceiling:** WHO's assessment **as of 6 September 2026** keeping neighbour risk **high**, and the 16 August "particularly high risk of importation" naming for Uganda, South Sudan and CAR.
4. Everything between is scaled by (a) WHO's newest named-risk statement, then the priority tier, (b) whether the DRC province across that border has active transmission and how fast it is growing on WHO's own 21-day metric, (c) days since the last case in the nearest affected health zone, (d) the measured daily movement volume through that frontier, and (e) evidenced PoE functionality and readiness on both sides.

For **local_transmission**:

> **P(local by +k) = P(imported by +k) × c_k**,

where c_k is the probability that, given a detected importation inside the window, at least one **onward generation** is also established and detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact-follow-up and 42-day "twice the maximum incubation period" rules — plus confirmation delay) must fit inside the window. Baseline **c = 0.10 / 0.18 / 0.24 / 0.29** (unchanged from last round; the windows are the same length), adjusted **up** for weak-detection/weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity (Kenya, Rwanda, Tanzania, Republic of the Congo). The empirical anchor is the contrast in §3.11: Uganda's importations generated 5 local cases and six secondary cases detected during contact follow-up in a weak-IPC private-clinic setting, whereas France and Germany generated none. **c_k itself is a structural prior** (no in-repo estimate exists); SAGE's 19 August conclusion restricting ERVEBO for BDBV to research protocols, leaving candidate vaccines at Phase 1, is the reason it is not pushed lower at +3/+4.

### Per-neighbour assessment, λ, and numbers

**1. Uganda — highest (λ = 0.104/wk → 0.12 / 0.21 / 0.29 / 0.37).** *(prior λ 0.098; prior +4: 0.35)*
Still the only country in the set with **realized land importation** (15 imported cases, five documented pathways including long-haul trucking), and all four WHO-named international corridors point at it. Upward this round: **North Kivu at 1,269/786, CFR 61.9%, 16 of 34 zones, and — on 11 September — 50 of the day's 91 national cases (54.9%), overtaking Ituri for the first time**; WHO report 17 measures the province at **+47.4% over 21 days and at its highest incidence since the outbreak began**, naming **Butembo, Katwa and Beni in "strong resurgence"** (**Beni 222/162 at CFR 73.0%, +36% in a week, 14 cases on the anchor day**); **Mutwanga — the Kasindi crossing health zone — confirmed cases on 11 and 12 September (6/2)**, a step up from being merely an alert site; Mabalako 19/9, Kalunguta 30/12; **Tchomia 69/25 active on the anchor day**; **six anchor-day point-of-entry alerts, all dead bodies, three at Kasenyi (Tchomia) and two in Mahagi, with only 40% swabbed or secured**; **North Kivu at 150.0% bed occupancy with 49% of patients outside treatment centres and no bed at Butembo or Katwa**; and North Kivu's CREC actors unpaid >3 months with community alert notification down to 38.6%. Downward: **all strategic points of entry and control functional (100%) on 10–12 September with completeness rising to 90.6% and 97.7–98.1% screening over 180,000–270,000 travellers a day**; national contact follow-up 88.0%; **Mahagi (47 d) and Adja (48 d) silent, Ariwara 26 d, Aru 15 d quiet**; and Uganda's **11.9 weeks with zero importations** on the most sensitive detection in the set. Net λ 0.098 → **0.104**.
L = −ln(0.896) = 0.104 + 0.005408 + 0.000374955 + 0.000029246 + 0.0000024333 + 0.000000211 + 0.0000000188 = **0.109814864**.
Cumulative: 1 − e^(−0.12550270) = 1 − 0.882053 = **0.117947**; 1 − e^(−0.23531757) = 1 − 0.790320 = **0.209680**; 1 − e^(−0.34513243) = 1 − 0.708127 = **0.291873**; 1 − e^(−0.45494729) = 1 − 0.634481 = **0.365519** → **0.12 / 0.21 / 0.29 / 0.37**.
`local_transmission`, c = 0.10/0.18/0.24/0.29: 0.011795 / 0.037742 / 0.070050 / 0.106001 → **0.01 / 0.04 / 0.07 / 0.11**.

**2. South Sudan — second (λ = 0.070/wk → 0.08 / 0.14 / 0.20 / 0.26).** *(prior λ 0.072; prior +4: 0.27)*
Haut-Uélé remains sustained and **all six of its affected zones reported cases in WHO's most recent 21 days** (279/115, CFR 41.2%, Boma Mangbetu on the anchor day, Pawa 57/25 and Isiro 96/41 on 11 September, Wamba on 10 September). Its control weaknesses persist: **contact follow-up 70.7% on the anchor day — the weakest of the five reporting provinces**; **five points of entry and control (Dusu, Apodo, Aungba, Gossamu, Doko) still not transmitting**; providers unpaid for more than two months; **a total stockout of visibility and communication materials in all its affected health zones**; enumeration refusal at Tely (Isiro) and a rumour about the Isiro referral hospital's tents. But the decisive change is that **WHO report 17 measures Haut-Uélé at +14.0% over 21 days against +122.2% one report earlier** — the growth engine has stalled — and body-securing on that corridor recovered (**the PK10 Route Poko interception on the anchor day was isolated, swabbed and validated, 100%**), against the Magambe failures of late August. Also holding it down: **Aru 15 days quiet**; **Aba and Doruma still only in alert mode** (statement now 61 days old); 17.3 weeks with zero regional importations; and South Sudan's completed repeat readiness assessment, tabletop exercise, two assessed treatment units, 80+ trained Juba responders, ongoing regional deployment and the Bangui framework. λ 0.072 → **0.070**.
L = −ln(0.930) = 0.070 + 0.00245 + 0.000114333 + 0.0000060025 + 0.000000336 + 0.0000000196 = **0.072570691**.
Cumulative: 1 − e^(−0.08293793) = 1 − 0.920408 = **0.079592**; 1 − e^(−0.15550862) = 1 − 0.855980 = **0.144020**; 1 − e^(−0.22807932) = 1 − 0.796061 = **0.203939**; 1 − e^(−0.30065001) = 1 − 0.740337 = **0.259663** → **0.08 / 0.14 / 0.20 / 0.26**.
`local_transmission`, c = 0.14/0.24/0.32/0.38 (raised: weak peripheral IPC in the Equatorias, partly offset by Juba capacity and Bangui): 0.011143 / 0.034565 / 0.065260 / 0.098672 → **0.01 / 0.03 / 0.07 / 0.10**.

**3. Central African Republic — third (λ = 0.036/wk → 0.04 / 0.08 / 0.11 / 0.14).** *(prior λ 0.030; prior +4: 0.12)*
WHO's 16 August naming of CAR with Uganda and South Sudan at "particularly high risk of importation" still stands and remains the newest neighbour-level naming in the repo. Two mechanisms strengthened this round. **(i) Bas Uélé resumed**: INSP records a living case confirmed in **Ganga on 11 September, explicitly "after more than 10 days"**, taking the province to **5/3 (CFR 60.0%) in 3 of 11 zones** — reversing last round's six-day flat line; Buta is nonetheless silent at 31 days and named by WHO among the nine zones with no case in the last 21 days, and Viadana is 25 days quiet. **(ii) Sud Ubangi, a province on the Ubangi frontier, became the seventh affected province on 10 September** (§3.6) and is transmitting **no surveillance data at all**. Against this, capacity in Bas-Uélé is the country's worst and got worse — **Rubi Lisanga reference health centre closed 23 days**, **ERVEBO stock rupture at Buta suspending priority-group vaccination**, **no compliant triage units in the 20 hotspot establishments of five health zones**, impassable roads, demotivated CREC actors, weak report transmission and **a patient absconding from isolation on the anchor day** — though contact follow-up improved markedly to **83.4%**. Holding it down: CAR's completed repeat readiness assessment, ongoing regional deployment and Bangui host role; CAR's own detection capacity truncating the *detected*-importation event; and the distance from Buta/Viadana/Ganga and from Bulu to the frontier (structural prior, §7). λ 0.030 → **0.036**.
L = −ln(0.964) = 0.036 + 0.000648 + 0.000015552 + 0.00000042 + 0.0000000121 = **0.036663984**.
Cumulative: 1 − e^(−0.04190170) = 1 − 0.958964 = **0.041036**; 1 − e^(−0.07856568) = 1 − 0.924441 = **0.075559**; 1 − e^(−0.11522966) = 1 − 0.891161 = **0.108839**; 1 − e^(−0.15189365) = 1 − 0.859080 = **0.140920** → **0.04 / 0.08 / 0.11 / 0.14**.
`local_transmission`, c = 0.16/0.27/0.35/0.41 (highest in the set — closed referral centre, no triage in 20 hotspot establishments, vaccine stock-out, a patient absconding — trimmed only for the repeat readiness assessment and Bangui): 0.006566 / 0.020401 / 0.038094 / 0.057777 → **0.01 / 0.02 / 0.04 / 0.06**.

**4. Rwanda — fourth (λ = 0.030/wk → 0.03 / 0.06 / 0.09 / 0.12).** *(prior λ 0.028; prior +4: 0.11)*
The southward push kept developing: **Lubero 6 → 15 cases (7 deaths), with 5 on 11 September**; **Biena 7 → 16**; **Kalunguta 30/12**, **Vuhovi 17/5**, **Masereka 20/8**, Musienene 115/62, Manguredjipa (10 September), Kayna (4 September) — a coherent extension down the **Butembo–Lubero–Kayna axis**, behind a province at 1,269 cases, CFR 61.9%, WHO's "highest incidence since the start of the outbreak", **150.0% bed occupancy with 49% of patients outside treatment centres**, decontamination teams absent in Katwa/Biena/Masereka/Kyondo and community alert notification at 38.6%. Holding it down, decisively: **WHO report 17 again names Goma as the only North Kivu health zone with no confirmed case in the last 21 days** (last case 25 May — **110 days**), so the one zone that funnels the corridor into Rwanda is the province's only clean zone; **South Kivu shows no recent transmission**; Rwanda is Priority **1B** with a shared contingency plan, **entry restrictions** on travellers from DRC/Uganda/South Sudan and a completed repeat readiness assessment; WHO's 16 August list does **not** name it; and **the AFC/M23 movement restrictions cut precisely that corridor**. λ 0.028 → **0.030**.
L = −ln(0.970) = 0.030 + 0.00045 + 0.000009 + 0.0000002025 + 0.0000000049 = **0.030459207**.
Cumulative: 1 − e^(−0.03481052) = 1 − 0.965788 = **0.034212**; 1 − e^(−0.06526973) = 1 − 0.936815 = **0.063185**; 1 − e^(−0.09572894) = 1 − 0.908710 = **0.091290**; 1 − e^(−0.12618814) = 1 − 0.881449 = **0.118551** → **0.03 / 0.06 / 0.09 / 0.12**.
`local_transmission`, c = 0.08/0.15/0.20/0.25 (lowered: 1B, shared plan, entry restrictions, repeat assessment): 0.002737 / 0.009478 / 0.018258 / 0.029638 → **0.01 / 0.01 / 0.02 / 0.03**.

**5. Republic of the Congo — fifth, and the largest relative rise of the round (λ = 0.023/wk → 0.03 / 0.05 / 0.07 / 0.09).** *(prior λ 0.015; prior +4: 0.06; moves above Burundi)*
The reason is §3.6: **the outbreak has made a realized ~1,500 km westward jump to a province on the Ubangi**. A case who left South Kivu on 10 July was confirmed post-mortem in **Bulu (Sud Ubangi) on 10 September**, having **transited Kisangani** (the REKAPI polyclinic in Kabondo was decontaminated after his passage) — exactly the "longer-distance dissemination" pathway WHO singled out for the Kisangani hub on 16 August, and exactly the corridor INSP now names in its **key messages for 11 and 12 September, calling for preparedness to be strengthened in the provinces of the Fluvial Corridor**. Sud Ubangi is **transmitting no surveillance data whatsoever** (all alert indicators "not available", absent from every operational section) and its contact listing was still under way on 11 September. Behind it, Tshopo continues to transmit (**28/10 across 7 of 23 zones, Bafwasende 5 → 7 on 11–12 September, Mangobo 4/2 on the anchor day**), with only 18 of 30 planned points of control activated and 10 of 15 expected triage units installed. Downward: **no further Sud Ubangi case on 11 or 12 September** and the index case is dead; WHO report 17 calls Tshopo "low but intermittent" (8 cases in 21 days) with three of its zones clean; **RoC holds a completed repeat readiness assessment** and attended **Bangui**; Kinshasa still reports no cases; and the route to Brazzaville still requires slow barge transit (structural prior). λ 0.015 → **0.023**.
L = −ln(0.977) = 0.023 + 0.0002645 + 0.0000040563 + 0.00000007 + 0.0000000013 = **0.023268628**.
Cumulative: 1 − e^(−0.02659272) = 1 − 0.973758 = **0.026242**; 1 − e^(−0.04986135) = 1 − 0.951361 = **0.048639**; 1 − e^(−0.07312997) = 1 − 0.929480 = **0.070520**; 1 − e^(−0.09639860) = 1 − 0.908102 = **0.091898** → **0.03 / 0.05 / 0.07 / 0.09**.
`local_transmission`, c = 0.11/0.19/0.25/0.30: 0.002887 / 0.009241 / 0.017630 / 0.027569 → **0.01 / 0.01 / 0.02 / 0.03**.

**6. Burundi — sixth (λ = 0.016/wk → 0.02 / 0.03 / 0.05 / 0.06).** *(prior λ 0.0165; prior +4: 0.07)*
Land border only with **South Kivu, whose episode ended on 29 May — 106 days before the anchor** — and which **WHO report 17 says shows no recent transmission**, Miti-Murhesa being among the nine zones with no case in the last 21 days. Offsetting: INSP repeats on 12 September that **there is no isolation facility at all at the Kavimvira, Kalundu Port SNCC and Baraka points of entry**, and South Kivu transmitted **no alert data on 10 September**; and the Sud Ubangi index case demonstrates that a South Kivu resident can travel enormous distances undetected. **New dampener and the reason for the trim: Burundi has now completed a repeat readiness assessment** (newly added to the previous nine, so all ten neighbours now hold one) — in every prior round it was the only Priority 1B neighbour without one. Regional deployments continue there. Priority **1B**. λ 0.0165 → **0.016**. (The density of the Uvira–Bujumbura pair specifically is a structural prior.)
L = −ln(0.984) = 0.016 + 0.000128 + 0.0000013653 + 0.0000000164 = **0.016129382**.
Cumulative: 1 − e^(−0.01843358) = 1 − 0.981735 = **0.018265**; 1 − e^(−0.03456296) = 1 − 0.966028 = **0.033972**; 1 − e^(−0.05069234) = 1 − 0.950571 = **0.049429**; 1 − e^(−0.06682173) = 1 − 0.935362 = **0.064638** → **0.02 / 0.03 / 0.05 / 0.06**.
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.002009 / 0.006455 / 0.012852 / 0.020038 → **0.01 / 0.01 / 0.01 / 0.02**.

**7. Tanzania — seventh (λ = 0.0078/wk, unchanged → 0.01 / 0.02 / 0.02 / 0.03).** *(prior +4: 0.03)*
Borders the DRC across Lake Tanganyika — far from all seven affected provinces, and the nearest DRC border province (South Kivu) has had no confirmed case for 106 days and shows no recent transmission on WHO's 21-day metric — plus Uganda, Rwanda, Burundi and Zambia, none of them currently affected. WHO Priority **2** with a completed repeat readiness assessment. Its role as a large regional transport hub (Kigoma–Kalemie, the Central Corridor) is a structural prior. Nothing on that frontier changed this round; λ held at **0.0078**.
L = −ln(0.9922) = 0.0078 + 0.00003042 + 0.000000158 + 0.0000000009 = **0.007830579**.
Cumulative: 1 − e^(−0.00894923) = **0.008909**; 1 − e^(−0.01677981) = **0.016640**; 1 − e^(−0.02461039) = **0.024310**; 1 − e^(−0.03244097) = **0.031920** → **0.01 / 0.02 / 0.02 / 0.03**.
`local_transmission`, c = 0.08/0.15/0.20/0.25: 0.000713 / 0.002496 / 0.004862 / 0.007980 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**8. Kenya — eighth (λ = 0.0060/wk, unchanged → 0.01 / 0.01 / 0.02 / 0.02).** *(prior +4: 0.02)*
**No land border with the DRC**; exposure is strictly second-order, because both relevant intermediaries — Uganda and South Sudan — are unaffected. Retained above the far southern/western neighbours because the repo evidences the trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route), because air exportation is realized (France, Germany), and because WHO assessed Kenya's designated isolation units and finalised SOPs "for a potential importation event" (12 July) and Kenya holds a completed repeat readiness assessment. λ held at **0.0060**, preserving its ranking below Tanzania (0.0246 vs 0.0319 at +4). WHO Priority **2**.
L = −ln(0.994) = 0.006 + 0.000018 + 0.000000072 + 0.0000000003 = **0.006018072**.
Cumulative: 1 − e^(−0.00687780) = **0.006854**; 1 − e^(−0.01289587) = **0.012813**; 1 − e^(−0.01891394) = **0.018736**; 1 − e^(−0.02493201) = **0.024624** → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.07/0.13/0.18/0.22 (lowest: assessed isolation units + finalised SOPs + repeat assessment): 0.000480 / 0.001666 / 0.003372 / 0.005417 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**9. Zambia — ninth (λ = 0.0055/wk, unchanged → 0.01 / 0.01 / 0.02 / 0.02).** *(prior +4: 0.02)*
Border with DRC's Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** across the repo's 80 spread records. The mechanism is the mining/trucking circuit INSP repeatedly names, with **Nia-Nia / PK 51** as the outbreak's mining epicentre — still active, **237 confirmed cases / 120 deaths, cases on 11 and 12 September** — and WHO reports for 6 September that leaders of **about 50 mining cooperatives in Ituri** were brought together to strengthen early referral and reduce community deaths, evidencing that the mining-population link remains an operational concern. A real but indirect labour-circuit link (the Kasumbalesa crossing itself is a structural prior). WHO Priority **2**, with a completed repeat readiness assessment. λ held at **0.0055**.
L = −ln(0.9945) = 0.0055 + 0.000015125 + 0.0000000554 = **0.005515180**.
Cumulative: 1 − e^(−0.00630306) = **0.006283**; 1 − e^(−0.01181824) = **0.011749**; 1 − e^(−0.01733342) = **0.017184**; 1 − e^(−0.02284860) = **0.022590** → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.000691 / 0.002232 / 0.004468 / 0.007003 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**10. Angola — lowest (λ = 0.0032/wk → 0.01 / 0.01 / 0.01 / 0.01).** *(prior λ 0.0030; prior +4: 0.01)*
Border with Kongo Central / Kwango / Lunda — none affected; the greatest distance from active transmission in the set. WHO Priority **2** and among the ten countries with a completed repeat readiness assessment. Nudged from 0.0030 to **0.0032** only because the outbreak's centre of gravity moved west onto the Congo–Ubangi river system this round and **INSP now names the Fluvial Corridor provinces among its priority preparedness actions** — the Congo River axis terminates in Kinshasa and Kongo Central, on Angola's frontier. All four cumulative values remain at or near the 0.01 reporting floor.
L = −ln(0.9968) = 0.0032 + 0.00000512 + 0.0000000109 = **0.003205131**.
Cumulative: **0.003656 / 0.006845 / 0.010023 / 0.013191** → **0.01 / 0.01 / 0.01 / 0.01**.
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.000402 / 0.001301 / 0.002606 / 0.004089 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

### Change versus the prior round (2026-09-08)

Compared on the **+4 column** (four weeks ahead of each round's own anchor), the only like-for-like comparison; the calendar-date effect is explained in §2.3.

| neighbour | prior λ | this λ | prior +4 imported | this +4 | driver of the change |
|---|---|---|---|---|---|
| Uganda | 0.098 | **0.104** | 0.35 | **0.37** | **WHO: North Kivu +47.4% over 21 days and at its highest incidence since the outbreak began, overtaking Ituri on 11 Sep (50 of 91 cases); Beni 222/162 at CFR 73.0% in "strong resurgence"; Mutwanga — the Kasindi crossing zone — confirming on 11 and 12 Sep; six anchor-day PoE alerts all dead bodies at Kasenyi/Mahagi with only 40% swabbed** — offset by **100% strategic-point functionality and 90.6% completeness**, contact follow-up 88.0%, Mahagi/Adja silent, and 11.9 weeks with zero importations |
| South Sudan | 0.072 | **0.070** | 0.27 | **0.26** | **Haut-Uélé's growth collapsed from +122.2% to +14.0% on WHO's own 21-day metric**; body-securing on the corridor recovered (PK10 Route Poko 100%) — though all six zones remain active, follow-up is 70.7% and five PoE still cannot report |
| **Central African Republic** | 0.030 | **0.036** | 0.12 | **0.14** | **Bas Uélé resumed (Ganga, 11 Sep, "after more than 10 days") and Sud Ubangi — a province on the Ubangi frontier — became the seventh affected province on 10 Sep with zero surveillance reporting**; Buta referral centre closed 23 days, ERVEBO stock-out, no triage in 20 hotspot establishments — partly offset by follow-up improving to 83.4% |
| **Republic of the Congo** | 0.015 | **0.023** | 0.06 | **0.09** | **Largest relative rise: a realized ~1,500 km westward jump — a South Kivu case transited Kisangani and was confirmed post-mortem in Bulu (Sud Ubangi) on 10 Sep; INSP's key messages for 11–12 Sep now demand strengthened preparedness in the Fluvial Corridor provinces**; Bafwasende 5 → 7 and Mangobo active — offset by no further Sud Ubangi case, RoC's repeat assessment and Bangui. **Moves above Burundi** |
| Rwanda | 0.028 | **0.030** | 0.11 | **0.12** | Lubero 6 → 15, Biena 7 → 16, Kalunguta 30/12 behind a province at 150% bed occupancy — offset decisively by **WHO again naming Goma the only North Kivu zone with no case in 21 days (110 d clear)**, South Kivu showing no recent transmission, entry restrictions and the AFC/M23 restrictions |
| Burundi | 0.0165 | **0.016** | 0.07 | **0.06** | **Burundi has now completed a repeat readiness assessment**, ending its status as the only 1B neighbour without one; South Kivu 106 days clear with no recent transmission — against no isolation facilities at Kavimvira/Kalundu/Baraka and a silent alert day |
| Tanzania | 0.0078 | **0.0078** | 0.03 | **0.03** | unchanged; own frontier still silent |
| Kenya | 0.0060 | **0.0060** | 0.02 | **0.02** | unchanged; still second-order |
| Zambia | 0.0055 | **0.0055** | 0.02 | **0.02** | unchanged; Nia-Nia mining focus still active (237/120, cases on 11 and 12 Sep) |
| Angola | 0.0030 | **0.0032** | 0.01 | **0.01** | Fluvial-Corridor warning only; still below the reporting floor |
| **ANY_NEIGHBOUR** | — | — | 0.70 | **0.72** | net of the above, mostly Uganda, CAR and the Republic of the Congo |

---

## 5. `ANY_NEIGHBOUR` aggregate

**Assumption stated:** **approximate independence** across neighbours, ANY = 1 − ∏(1 − p_i) over the ten neighbours. This is only approximate: a regional surge (further North Kivu growth lifting Uganda and Rwanda together, a Fluvial-Corridor extension lifting the Republic of the Congo and CAR together, or one importation triggering heightened detection everywhere) would raise several p_i together, so the true joint probability of "≥1 neighbour" is somewhat **below** the independent product for the same marginals. The independent value is reported as instructed and is best read as a mild upper bound.

Aggregates are computed from the **unrounded** per-country hazards (the model's actual inputs), because 4 of the ten neighbours sit on the **0.01 reporting floor** for `imported_case` and 8 of them for `local_transmission`; multiplying floored values inflates the aggregate.

Because every p_i has the form 1 − (1−λ_i)^{w_k}, we have ∏_i (1 − p_i(+k)) = [∏_i (1 − λ_i)]^{w_k} = exp(−Λ·w_k) with **Λ = Σ_i L_i**:

Λ = 0.109814864 + 0.072570691 + 0.036663984 + 0.030459207 + 0.023268628 + 0.016129382 + 0.007830579 + 0.006018072 + 0.005515180 + 0.003205131 = **0.311475718**

(cross-check by direct multiplication: 0.896 × 0.930 = 0.833280; × 0.964 = 0.803282; × 0.970 = 0.779183; × 0.977 = 0.761262; × 0.984 = 0.749082; × 0.9922 = 0.743237; × 0.994 = 0.738778; × 0.9945 = 0.734715; × 0.9968 = **0.732363** = e^(−0.311476) ✔)

**imported_case** (order UG, SS, CF, RW, CG, BI, TZ, KE, ZM, AO):

| horizon | Λ·w_k | ∏(1−p_i) = e^(−Λ·w_k) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|
| +1 | 0.35597225 | 0.700492 | 0.299508 | **0.30** |
| +2 | 0.66744797 | 0.513016 | 0.486984 | **0.49** |
| +3 | 0.97892369 | 0.375715 | 0.624285 | **0.62** |
| +4 | 1.29039940 | 0.275161 | 0.724839 | **0.72** |

Unrounded p_i behind them:
+1: .117947 .079592 .041036 .034212 .026242 .018265 .008909 .006854 .006283 .003656 (Σ = 0.342996)
+2: .209680 .144020 .075559 .063185 .048639 .033972 .016640 .012813 .011749 .006845 (Σ = 0.623102)
+3: .291873 .203939 .108839 .091290 .070520 .049429 .024310 .018736 .017184 .010023 (Σ = 0.886143)
+4: .365519 .259663 .140920 .118551 .091898 .064638 .031920 .024624 .022590 .013191 (Σ = 1.133514)

Bounds check against the **reported 2-dp CSV values** (so the check is reproducible from the CSV): Σ = 0.36 / 0.62 / 0.88 / 1.12 and max = 0.12 / 0.21 / 0.29 / 0.37 —
0.12 ≤ 0.30 ≤ 0.36 ✔; 0.21 ≤ 0.49 ≤ 0.62 ✔; 0.29 ≤ 0.62 ≤ 0.88 ✔; 0.37 ≤ 0.72 ≤ 1.12 ✔

**local_transmission** (these are not powers of a common base because c_k varies with k, so each horizon is computed separately; ∏(1−p_i) is evaluated as exp(−Σ[p_i + p_i²/2 + p_i³/3 + …]), the higher-order terms carried explicitly):

| horizon | unrounded p_i (same order) | Σ p_i | −ln∏ | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|---|
| +1 | .011795 .011143 .006566 .002737 .002887 .002009 .000713 .000480 .000691 .000402 | 0.039423 | 0.039588 | 0.961185 | 0.038815 | **0.04** |
| +2 | .037742 .034565 .020401 .009478 .009241 .006455 .002496 .001666 .002232 .001301 | 0.125577 | 0.127247 | 0.880517 | 0.119483 | **0.12** |
| +3 | .070050 .065260 .038094 .018258 .017630 .012852 .004862 .003372 .004468 .002606 | 0.237452 | 0.243438 | 0.783927 | 0.216073 | **0.22** |
| +4 | .106001 .098672 .057777 .029638 .027569 .020038 .007980 .005417 .007003 .004089 | 0.364184 | 0.378302 | 0.685023 | 0.314977 | **0.31** |

Worked example for +4: Σp = 0.364184, Σp²/2 = 0.013254, Σp³/3 = 0.000800, Σp⁴/4 = 0.0000585, Σp⁵/5 = 0.0000047, Σp⁶/6 = 0.0000004 → −ln∏ = 0.378302 → ∏ = e^(−0.378302) = 0.685023 → ANY = 0.314977.

**Declared rounding artefact.** Aggregating the *rounded* 2-dp values would instead give ≈0.10 / 0.15 / 0.24 / 0.33 for `local_transmission`, because `0.01` in the CSV is a **reporting floor** meaning "≤0.01 and not zero", not a literal 1%. Those figures should be read as upper bounds on the early horizons; the reported 0.04 / 0.12 / 0.22 / 0.31 are the central view. The same effect on `imported_case` is ≤0.03 and is immaterial.

Bounds check against the reported CSV values: Σ = 0.10 / 0.16 / 0.27 / 0.39; max = 0.01 / 0.04 / 0.07 / 0.11 —
0.01 ≤ 0.04 ≤ 0.10 ✔; 0.04 ≤ 0.12 ≤ 0.16 ✔; 0.07 ≤ 0.22 ≤ 0.27 ✔; 0.11 ≤ 0.31 ≤ 0.39 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.04 ≤ 0.30; 0.12 ≤ 0.49; 0.22 ≤ 0.62; 0.31 ≤ 0.72 ✔

---

## 6. Leading indicators to watch (would trigger a re-issue)

1. **Whether Sud Ubangi produces a second case, and whether its contact list ever closes.** The province's first case was detected only post-mortem, it is transmitting **no surveillance data at all**, and its contact listing was still "under way" on 11 September. A second Bulu case, or a case in any other Sud Ubangi health zone, would move λ_RoC toward 0.04 and λ_CAR toward 0.05. Forty-two days of silence from 10 September (22 October) would take both back down.
2. **Whether Mutwanga/Kasindi keeps confirming.** The Kasindi crossing health zone went from an alert site to a transmitting zone with cases on two consecutive days. A third consecutive week of Mutwanga cases, or any confirmed case at the Kasindi point of entry itself, is the highest-value single datum on the sheet for Uganda.
3. **Whether North Kivu's community-alert collapse is reversed.** Notification fell from 87.5% to 53.5% to **38.6%** of expected in three days while CREC actors went unpaid for more than three months, in the province with the country's highest incidence. Sustained under-notification converts *detected* border arrivals into *undetected* ones — lowering measured `imported_case` while raising `local_transmission`.
4. **Whether bodies keep crossing Uganda-facing points of control unswabbed.** Three of five intercepted bodies at Kasenyi (Tchomia) and Mahagi passed without swab documentation on the anchor day (40% secured). A repeat, or a positive post-mortem swab at either, would move λ_Uganda toward 0.12.
5. **Whether Bas Uélé's Ganga episode extends.** One living case after more than ten days, in a province whose Buta referral centre has been shut for 23 days and whose ERVEBO stock is exhausted. A fourth Bas Uélé zone, or any case in Ango/Bili/Bondo on the CAR side, would raise λ_CAR immediately; Ganga and Viadana both passing 21 days (2 October and already, respectively) with Buta already silent would lower it.
6. **Whether Haut-Uélé's deceleration holds.** WHO's own measure fell from +122.2% to +14.0% over consecutive 21-day windows. A return to double-digit weekly growth, or the first confirmed case in **Aba or Doruma** (the two South Sudan-frontier zones, still only "in alert mode" on a statement now 61 days old), would reverse the trim to λ_South Sudan.
7. **Whether the restored point-of-entry network holds.** 100% strategic-point functionality on 10–12 September and completeness rising to 90.6% is the single biggest countervailing change of the round. If the Nzebi strike spreads, or Haut-Uélé's five non-reporting points stay dark, the dampener disappears.
8. **Whether the isolation/transfer gap closes.** Only 53.2% of investigated validated suspected cases were transferred to a treatment centre in WHO's week to 6 September, and 44.3% on the anchor day, with North Kivu at 150% occupancy and 49% of patients outside treatment centres. Infectious people not in isolation near a border is the direct mechanism for both events.
9. **Whether the national plateau resolves.** INSP's daily confirmation rate has risen three weeks running (75.3 → 80.4 → 85.1/day) while WHO measures −5.3% over 21 days. If WHO's report 18 confirms a genuine national decline **and** North Kivu's +47.4% reverses, the whole sheet should fall; if North Kivu keeps accelerating, it should rise.
10. **WHO's next weekly and any re-issue of the Rapid Risk Assessment.** Report 17 (data as of 6 September) is only **6 days behind the anchor** — the freshest WHO position any round has had — but the **named-country** importation list is still dated **16 August**. A formal re-tiering (the Republic of the Congo added to the "particularly high risk" list on the Fluvial Corridor, or CAR removed) would move several neighbours at once.

---

## 7. Key uncertainties and structural priors (labelled)

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That **Sud Ubangi faces the Republic of the Congo and CAR across the Ubangi river**, and that Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie, the Northern (Mombasa) Corridor and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography. What *is* evidenced is Sud Ubangi's affected status and Kisangani transit, INSP's Fluvial-Corridor key message, the WHO-named corridors, the trucking-route importation, the Kasindi/Kasenyi/Mahagi/PK10 alert and body movements, and the measured per-day traveller volumes at points of entry and control.
- *Where Ganga, Buta, Viadana and Bulu sit relative to the CAR frontier.* The repo evidences only that the first three are Bas Uélé health zones of 11, that Bulu is one of Sud Ubangi's 16, and that both provinces adjoin CAR. That the affected zones are some distance from the frontier rather than on it is static geography — the main reason λ_CAR is 0.036 rather than 0.06 despite two frontier provinces now being affected.
- *Where Kayna, Biena, Manguredjipa and Lubero sit relative to the Rwanda frontier.* Evidenced only as North Kivu health zones on a WHO-named Butembo–Beni–Goma corridor. That they lie on the Lubero axis in the Goma direction is static geography; it is given real but bounded weight, and Goma's own 110-day clean record is the reason λ_Rwanda rose only 0.002.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; anchored qualitatively on the Uganda (5 local cases, six secondary cases detected during follow-up) versus France/Germany (none) contrast, on SAGE's 19 August restriction of ERVEBO for BDBV to research protocols, and on a BDBV serial interval inferred from the repo's 21-day contact-follow-up and 42-day rules.
- *Relative national detection/response capacity.* That Rwanda, Kenya and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities plus a structural prior; the repo gives no country-by-country readiness scores, only the 58% Priority 1–2 average, the 66% coverage figure and the list of ten countries with completed repeat assessments.
- *Effect of Uganda's end-of-outbreak declaration on its border posture.* The repo's record for the 27 May closure of official DRC crossings has no source newer than early August. I assume the closure and PoE screening persist through the window; relaxation would push λ_Uganda up.

**Uncertainties:**
- **The neighbour-level risk tiers are still three to four weeks old even though the epidemiology is six days old.** WHO report 17 (6 September) is the freshest weekly any round has had, and it restates the *regional* risk level — but the **named-country** "particularly high risk of importation" list is still **16 August**, and the Priority 1A/1B/2 framework is **7 June**. Every country-specific ranking below the top three rests on documents that predate Sud Ubangi's infection entirely.
- **Sud Ubangi is one case, and one case is thin evidence.** λ_RoC rose 53% on a single post-mortem confirmation with no onward case on 11 or 12 September. If the contact list closes clean, that rise was too large. The reason I made it anyway is that the *mechanism* — a South Kivu resident travelling the river corridor via Kisangani to the Ubangi undetected for two months — is precisely the pathway WHO and INSP have been warning about, and the receiving province has no surveillance at all.
- **The two authoritative sources disagree on direction at national level.** INSP's daily confirmation rate rose for a third week (85.1/day) while WHO measures −5.3% over 21 days and itself cautions the decline "masks divergent provincial trajectories". I priced a plateau and moved the *frontier* λs on the redistribution, which both sources corroborate.
- **The frontier picture is genuinely bimodal, which widens rather than narrows the uncertainty.** North Kivu is at its highest incidence ever and the Kasindi zone is transmitting, while Mahagi, Adja and Goma are clean; Haut-Uélé's growth collapsed while all six of its zones stayed active; Bas Uélé resumed while Buta went silent. Averaging that into one λ per neighbour hides real bimodality.
- **Detection, not arrival, defines the event.** In South Sudan, CAR, Sud Ubangi's neighbours or Zambia an importation could plausibly occur inside the window and be laboratory-confirmed after it — the Sud Ubangi case travelled on **10 July** and was confirmed **10 September**, a 62-day gap, the single starkest illustration of this truncation in the whole repo. It truncates all `imported_case` probabilities and, more strongly, all `local_transmission` probabilities.
- **The countervailing evidence genuinely improved this round, and that is unusual.** All strategic points of entry and control functional (100%), completeness up to 90.6%, national contact follow-up 88.0%, Bas-Uélé follow-up up to 83.4%, Haut-Uélé body-securing restored to 100% on the anchor day, and Burundi completing a repeat readiness assessment. Those are the reasons several λs moved less than the transmission data alone would suggest.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 11.9-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so it may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival. The same logic applies to the AFC/M23 restrictions.
- **No usable BDBV vaccine, now formally constrained.** SAGE concluded on 19 August that evidence is insufficient for programmatic ERVEBO use against BDBV, and WHO recommends it only within a research protocol; candidates are at Phase 1 with first Oxford results expected end-September. Any neighbour with an importation must rely on classic containment — which is why `local_transmission` is not pushed to a negligible fraction of `imported_case` at +3/+4.
- **Correlated risk makes the independence assumption optimistic.** The two most likely correlated scenarios this round are a **North Kivu** one (Uganda and Rwanda together) and a **Fluvial Corridor** one (Republic of the Congo and CAR together).
- **Seventeen weeks of zero importations remains the strongest single argument against all of these numbers.** 0 events in ≈155.6 country-weeks is real evidence that the regional barrier is holding better than corridor-based reasoning suggests. It is the main reason the nine non-Uganda neighbours stay at or below 0.26 at +4 despite WHO's "particularly high risk" language for three of them, a formal regional risk level of **high**, a province at its highest-ever incidence and a seventh province falling inside the anchor week.
- **Interior values by design.** No probability is 0.00 or 1.00. Both extremes of the sheet (the 0.01 floor and 0.72) carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 8. Self-check performed

- All 88 probabilities ∈ [0,1], 2 dp. ✔
- Non-decreasing across +1 → +4 for all 11 `neighbour_country` values × 2 events. ✔
- `local_transmission ≤ imported_case` at every neighbour × horizon (equality only where both sit on the 0.01 reporting floor — Angola at every horizon, and Tanzania / Kenya / Zambia at the early horizons — flagged in §5). ✔
- `ANY_NEIGHBOUR`: max_i p_i ≤ ANY ≤ Σ_i p_i for both events at all four horizons, checked against the reported CSV values (tables in §5). ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- Row count: 10 neighbours × 2 events × 4 horizons = 80, plus 8 aggregate rows = **88 data rows** + header. 8 rows per neighbour. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`, identical to `forecasts/spread/2026-09-08.csv`. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France and Germany absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `days_from_anchor` = 8/15/22/29 from anchor 2026-09-12 (a Saturday); horizon dates are Sundays verified against the WHO AFRO weekly cadence (report 15 = 08-23, 16 = 08-30, **17 = 09-06**) and the Uganda dashboard weekday (2026-07-28 = Tuesday, re-scraped "49 days" later on Tuesday 2026-09-15). 2026-09-13 is excluded because it falls before forecast_date. ✔
- Where WHO and INSP could be compared on a matching date they agreed to the unit (report 17's 6,686 / 3,226 = the CSV row for 2026-09-06); the more authoritative source (WHO/INSP over Africa CDC aggregation) was used elsewhere. ✔
- Every epidemiological figure cited above traces to a file listed in §1; no internet, no code execution, all arithmetic done by hand and shown. ✔
