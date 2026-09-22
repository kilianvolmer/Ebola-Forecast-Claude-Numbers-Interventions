# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-09-22 (Tuesday; supplied by the run context — no clock available)
**anchor:** 2026-09-19 — DRC national cumulative **7,672 laboratory-confirmed cases and 3,699 confirmed deaths** (case fatality **48.2%**), **seven affected provinces**, **63 of 167 health zones (37.7%)** and 246 of 3,104 health areas, INSP situation report **N°128**
**source_countries:** `DRC` (see §2.1 — Uganda's outbreak status is still `ended` in the newest WHO weekly and in `spread_summary.json`; it is priced as a neighbour at re-introduction risk)
**output:** `forecasts/spread/2026-09-22.csv` (88 data rows = 10 neighbours × 2 events × 4 horizons + 8 `ANY_NEIGHBOUR` rows)

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

---

## 1. Sources actually read (repository only, no internet, no code execution)

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series; last row **2026-09-18** (7,614 / 3,676). Rows used this round: 7,113/3,437 (09-11), **7,200/3,475 (09-12)**, 7,258/3,510/1,726/905 (09-13), 7,345/3,545/1,753/938 (09-14), 7,404/3,577/1,776/930 (09-15), 7,475/3,605/1,798/905 (09-16), 7,541/3,639 (09-17), **7,614/3,676 (09-18)**. The series is clean across the whole window; no reconstruction was needed |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-09-16** (7,475 / 3,605 / 1,798 / 905); `insp_fallback` date **2026-09-18**, report **N°127**, `insp.cd/sitrep-n127-mvebdb-18-09-2026/`; gap fallbacks for 09-14 (N°123) and 09-17 (N°126). Confirms the newest CSV rows are genuine INSP reporting days. The 09-17 fallback's `national_cumulative_recovered_cases = "7"` is a parse artefact and is **not used** |
| `data/spread-summaries/spread_summary.json` | **81 location records** (up from 80). Country records: **DRC** (active, last case **2026-09-19**), **Uganda** (**ended**, last case 2026-06-21), France (ended), Germany. **One new record this round: `Dungu` (health zone, Haut-Uélé, first and last case 2026-09-18, active) — §3.4, the single most important new fact of the round.** Carries INSP situation reports through **N°128 for the reporting day 19 September 2026** (national 7,672 / 3,699, CFR 48.2%, 58 new cases) and **WHO's weekly external situation report 18, data as of 13 September 2026** — both newer than anything available last round |
| `data/spread-summaries/screened_reports.json`, `data/context-summaries/screened_reports.json` | Newest reports ingested: **INSP for reporting day 2026-09-19 (screened today, 2026-09-22)**; INSP 09-17 and 09-18 (screened 09-20); WHO AFRO weekly external situation report 18 (data as of 09-13); Africa CDC briefs to 09-13 |
| `data/context-summaries/context_summary.json` | **WHO's re-categorisation of priority countries as of 13 September 2026** (§3.10); WHO's risk assessment maintained as of 13 September; **WHO's two-week invasion-risk forecast of 13 September naming 20 unaffected health zones** (§3.9); the readiness-assessment update (ten of eleven high-priority countries, average score 55% → 61%); the 16 August named-country importation tiers; the Bangui multi-country meeting (14–15 August); **Dungu borders South Sudan and INSP adds cross-border surveillance with South Sudan to its key messages for 18 and 19 September**; the Fluvial-Corridor key message repeated daily 11–19 September; Sud Ubangi's reporting and contact-follow-up trajectory to 19 September; Bas-Uélé impassable roads and CREC demotivation to 19 September; **threats against North Kivu's point-of-control providers and the absence of security agents on the Butembo axis, 16–19 September**; North Kivu unpaid IPC/WASH workforce (86.6%); the national contact-denominator instability warning to 19 September |
| `data/npi-summaries/npi_summary.json` | DRC PoE/PoC traveller volumes, screening coverage, strategic-point functionality, reporting completeness and alert detail **daily to 19 September 2026**; alert/validation/transfer series to 19 September; contact-follow-up series to 19 September; safe-burial and swabbing series to 19 September; ring-opening and decontamination to 19 September; laboratory throughput to 19 September; Uganda's measures (temporary closure of official DRC crossings announced 27 May 2026, PoE screening, mandatory digital Passenger Locator Forms, holding facilities, mobile laboratories at Bwera and Arua) — **the Uganda border-closure record has no source newer than 19 July 2026** |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine.** WHO (as of 13 September 2026) continues to state ERVEBO should not be used programmatically for BDBV, following **SAGE's 19 August 2026 conclusion**; Oxford ChAdOx1 and Moderna mRNA-1469 remain at **Phase 1**, with first Oxford results expected end-September; case-management capacity 49 centres / **1,390 active beds**, 905 patients, national occupancy 66.3% (WHO, 13 September); daily bed-occupancy series to 19 September; Tshopo vaccination coverage 30.6% of 11,703 targets at the anchor; Bas-Uélé ERVEBO stock-out history |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `..._cases.csv`, `..._metadata.json` | Uganda snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, **15 imported / 5 local**, 0 active contacts, 821 of 831 contacts completed 21-day follow-up, 18 recoveries, 5,465 travellers screened, **3,525 persons tested**. Case series 2026-05-15 → 2026-07-28, **last new case 2026-06-21**, zero every day since. Metadata: dashboard as-of "Tuesday, 28 July 2026", "**Updated 56 days ago**" — i.e. re-scraped **today, 22 September 2026**; 56 = 8×7, which fixes **2026-09-22 = Tuesday** and hence the Sunday grid used in §2.3 |
| `reasoning/2026-09-15_spread-forecast.md`, `forecasts/spread/2026-09-15.csv` (and 09-08, 09-01, 08-25, 08-18, 08-11, 08-04, 07-28) | **Prior** rounds. Schema, header and row order reproduced exactly. Used as a prior, not copied — every λ is re-derived below |

---

## 2. Frame

### 2.1 Affected (source) country set — `DRC` only, and why this differs from the task's default wording

The standing instruction names DRC **and Uganda** as currently affected. The repository does not support that, and the instruction's own clause "adjust the neighbour set if this set changes" requires the adjustment:

- `spread_summary.json`'s Uganda country record is **`ended`**; last case **21 June 2026**; Uganda's Ministry of Health declared the outbreak over on 28 July 2026, and Africa CDC retains Uganda only as a closed-outbreak historical total for continental reporting.
- The newest WHO statement in the Uganda record (weekly external situation report 17, data as of 6 September 2026) "lists Uganda's outbreak status as ended, with no new confirmed case and no new confirmed death in the last seven days and cumulative totals unchanged at 20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death". **Report 18 (data as of 13 September) adds nothing to the Uganda record**; it is entirely about the DRC.
- The Uganda case series ends 2026-07-28 with zero new cases since 2026-06-21, and the dashboard metadata records it as re-scraped "**56 days**" after its 28 July as-of date — i.e. **today** — still showing 20 confirmed and 3,525 persons tested.

Therefore, exactly as in the 2026-08-04 → 2026-09-15 rounds:
- **source_countries = `DRC`** (single country), and the CSV keeps that value;
- **Uganda is a neighbour, not a source.** For Uganda, `imported_case` = at least one *new* laboratory-confirmed BDBV case, i.e. a **re-introduction against a cleared baseline**; its historical 20 cases do not count. `local_transmission` = ≥1 onward generation from such a re-introduction.

This preserves the row structure and comparability of the eight prior rounds (88 data rows).

### 2.2 Neighbour set (10 countries) — unchanged

The union of DRC's and Uganda's land-border neighbours minus the affected set {DRC}:

**Uganda, South Sudan, Central African Republic, Rwanda, Republic of the Congo, Burundi, Tanzania, Kenya, Zambia, Angola.**

(CSV row order follows this round's risk ranking, which is unchanged from last round.)

- **Kenya** is retained with the same caveat as the previous seven rounds: it shares no land border with the DRC and, with Uganda and South Sudan unaffected, it has no adjacency to an affected country. It is kept because it is in the task's enumerated reference set, because the repo evidences a realized long-haul-trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route) and WHO preparedness activity aimed specifically at Kenya (12 July: designated isolation units assessed, SOPs finalised "for a potential importation event"), and because dropping it discards information. It is priced as a **second-order neighbour**, below Tanzania at +4. Dropping it would remove 8 rows and lower `ANY_NEIGHBOUR` imported at +4 from 0.75 to 0.74 (−0.006 unrounded).
- **Exclusions.** `spread_summary.json` carries country records for **France** (1 imported case 24 June, discharged 4 July, **no** secondary transmission, status ended) and **Germany** (US humanitarian worker medevaced from Bunia to Frankfurt on 12 July, **no** secondary transmission). Both are isolated imported/medevac cases with no border adjacency → excluded as instructed; used only as evidence that international exportation is realized and that rapid isolation prevented onward spread. **Ethiopia** is a WHO Priority 2 country but shares no land border with the DRC → excluded.
- No neighbour has acquired a country record: after **18.3 weeks** there is still **no confirmed BDBV case in any of the nine non-Uganda neighbours**, and none in Uganda for **90 days**.

### 2.3 Anchor, weekday grid and horizons

**Anchor = 2026-09-19, value 7,672 confirmed / 3,699 confirmed deaths (CFR 48.2%), INSP situation report N°128.**

Four independent checks reconcile at or around the anchor — the cleanest data position of any round so far:

1. `spread_summary.json`'s DRC record narrates N°128 for the reporting day of 19 September: "**58 new confirmed cases nationally, including 13 community deaths confirmed by post-mortem swab, together with 10 confirmed intra-CTE deaths, taking the cumulative national total to 7,672 confirmed cases and 3,699 confirmed deaths (case fatality 48.2%)**", across "**63 of 167 affected health zones (37.7%) with 246 of 3,104 affected health areas (7.9%)**" in the seven provinces (Ituri 28/36, North Kivu 16/34, Haut-Uélé 7/13, Tshopo 7/23, Bas-Uélé 3/11, South Kivu 1/34, Sud Ubangi 1/16).
2. **Arithmetic closure against the numerical CSV.** The CSV's last row (2026-09-18, N°127) is **7,614 / 3,676**. N°128's 58 new cases give 7,614 + 58 = **7,672** ✔, and its 13 community + 10 intra-CTE deaths give 3,676 + 23 = **3,699** ✔. The one-day lag of the CSV behind the qualitative summaries is therefore fully explained; no adjustment is needed.
3. **WHO reconciles to the unit on a matching date.** WHO's weekly external situation report 18, data as of **13 September**, reports "**7,258 confirmed cases including 3,510 deaths (case fatality 48.4%)**" — *exactly* the repo's INSP-derived CSV row for 2026-09-13 (7,258 / 3,510). Where WHO and INSP can be compared they agree; where an aggregator (Africa CDC) differs, WHO/INSP is used.
4. **Province records sum consistently:** 5,913 (Ituri) + 1,402 (North Kivu) + 307 (Haut-Uélé) + 39 (Tshopo) + 7 (Bas Uélé) + 1 (Sud Ubangi) + 1 (South Kivu) = 7,670 ≈ 7,672 (the same persistent 2-case residual as last round).

Residual artefacts noted and **not** used in any arithmetic: the 2026-08-05 and 2026-08-06 rows remain mis-parsed; `national_cumulative_suspected_cases` has not updated since 2026-08-04 and `suspected_deaths` since 2026-07-11; the 09-17 `recovered_cases` fallback value of "7" is a parse artefact. INSP itself warns that the **national contact-tracing denominator moves 4–8% day to day** and that published follow-up rates "do not reconcile between consecutive reports", so follow-up percentages are read qualitatively only.

**Weekly week-ending is Sunday — verified two ways.** (i) WHO AFRO weekly external situation reports run report 16 (data as of 08-30), 17 (09-06) and now **18 (09-13)** on a strict 7-day cadence with Sunday cut-offs. (ii) The Uganda dashboard pins 2026-07-28 = Tuesday and its "**56 days ago**" scrape (56 = 8×7) pins **2026-09-22 = Tuesday**, so 09-20, 09-27, 10-04, 10-11 and 10-18 are Sundays and the anchor 2026-09-19 is a **Saturday**.

Horizons are the next four Sunday week-endings **on or after** forecast_date 2026-09-22 (2026-09-20 falls before it and is excluded):

| horizon | horizon_date (Sunday) | days_from_anchor | exposure window w_k = days/7 |
|---|---|---|---|
| +1 | 2026-09-27 | 8 | 1.1428571 |
| +2 | 2026-10-04 | 15 | 2.1428571 |
| +3 | 2026-10-11 | 22 | 3.1428571 |
| +4 | 2026-10-18 | 29 | 4.1428571 |

Probabilities are **cumulative** (event observed by the end of the week ending `horizon_date`). Because the anchor is a Saturday, the windows are one day longer than whole weeks; the fractional exponents are carried explicitly in §4. The anchor advanced exactly seven days (09-12 → 09-19), so every w_k is identical to last round's and the +1…+4 columns are directly comparable **as horizons**; only the **+4 column** is a like-for-like "four weeks ahead" comparison with the prior round's +4.

---

## 3. Evidence that drives the export hazard (all traced to §1 files)

### 3.1 Source-side pressure: the national plateau has turned down for the first time, but the redistribution east and north continues

- Confirmed cases by INSP reporting day, on clean 7-day windows: 08-29 **6,041** → 09-05 **6,604** (+563, 80.4/day) → 09-12 **7,200** (+596, 85.1/day) → **09-19 7,672 (+472, 67.4/day)**. That is a **20.8% fall in the daily confirmation rate**, ending three consecutive weekly rises. The daily series behind it (N°122–N°128): 13 Sep **58**, 14 Sep **87**, 15 Sep **59**, 16 Sep **71**, 17 Sep **66**, 18 Sep **73**, 19 Sep **58**.
- **Crude CFR essentially flat: 48.3% (09-12) → 48.2% (09-19)**; 224 confirmed deaths added in the week.
- **WHO report 18 (data as of 13 September) agrees on direction and quantifies the redistribution:** "during the most recent 21 days (24 August – 13 September 2026) **1,674 confirmed cases were reported nationally, 6.1% fewer than the 1,782 of the preceding 21 days**, but the national decline masks a pronounced geographic redistribution: cases fell **25.0% in Ituri (1,338 to 1,004)** and **16.7% in Haut-Uélé (120 to 100)** while rising **76.1% in Nord-Kivu (314 to 553)**, **Tshopo rose from 8 to 13** and **Bas-Uélé from 2 to 3** cases, and one case was reported in the newly affected province of Sud-Ubangi." **Forty-nine of the 62 affected health zones (79.0%) reported at least one new confirmed case in that period while 13 (21.0%) reported none**, and six of the seven provinces have active transmission.
- **For the first time both authoritative sources point the same way at national level.** Last round INSP's rate was rising while WHO measured −5.3%; this round INSP's rate fell 20.8% and WHO measures −6.1%. That removes the "plateau" ambiguity and is the main general dampener of the round.
- Geography nonetheless expanded: **63 of 167 health zones**, the 63rd being **Dungu (Haut-Uélé)** — §3.4.
- Case-management load eased materially: WHO records **49 treatment centres / 1,390 active beds with 905 patients, national occupancy 66.3%** (13 September); **North Kivu's reported occupancy resolved from 145.6% (13 Sep) and 152.6% (14 Sep) to 94.7–98.2% of the standardized 228-bed capacity from 15 to 19 September**, described as "close to saturation" rather than over-saturated; Ituri ran 42.4–47.8% of 1,015 beds throughout.
- The transfer gap persists: on the anchor day 2,399 alerts with 2,132 verified (88.9%); on 18 September 360 validated suspected cases, all investigated (100%), **183 transferred (50.8%)**; on 16 September 417 validated, **202 transferred (48.4%)**.

### 3.2 North Kivu: WHO's 21-day measure accelerated to its steepest yet, while INSP's weekly cumulative growth halved

Provincial cumulative growth over the **7 days 12 → 19 September**, from the province records:

| province | 12 Sep | 19 Sep | growth | faces |
|---|---|---|---|---|
| **Tshopo** | 28 | **39** | **+39.3%** | riverine route west toward RoC |
| **Bas Uélé** | 5 | **7** | **+40.0%** | CAR |
| **North Kivu** | 1,269 | **1,402** | +10.5% | Uganda (Kasindi/Rwenzori), then Rwanda via Lubero/Goma |
| **Haut-Uélé** | 279 | **307** | +10.0% | South Sudan |
| National | 7,200 | **7,672** | +6.6% | — |
| Ituri (interior epicentre) | 5,615 | **5,913** | +5.3% | — |
| Sud Ubangi | 1 | **1** | **0** | RoC and CAR (Ubangi river) |

WHO's independent 21-day decomposition in report 18 (3–23 August vs 24 August – 13 September) cuts across the INSP weekly picture on the Uganda front and is the stronger evidence:
- **North Kivu +76.1%** in confirmed cases (314 → 553), deaths **+40.4%** (213 → 299); WHO describes "a sharp and sustained increase, reaching its **highest incidence since the start of the outbreak** and increasingly driving the national trajectory". This is steeper than the +47.4% WHO measured one report earlier.
- Zone level: **Beni +109.4%** (53 → 111), **Butembo +98.0%** (51 → 101), **Musienene +70.4%** (27 → 46) — "broad-based intensification".
- **Ituri −25.0%**, with Rwampara −58.9%, Nizi −42.9%, Bunia −25.8% and Nia-Nia −48.3%, against Komanda **+245.5%** (22 → 76, the steepest rise in the province), Mangala +26.1%, Mongbwalu +22.0% and Lita +16.1%.
- **Haut-Uélé −16.7%** overall, but **Pawa +375%** (8 → 38, the sharpest rise in the province) and Isiro declining.

So the two sources disagree in *magnitude* on North Kivu (+10.5% cumulative on the week vs +76.1% over 21 days). The reconciliation is that WHO's window still contains the province's late-August/early-September surge while INSP's last seven days are its first clearly slower week. I price that as **a still-high but no longer accelerating Uganda-facing hazard**, which is why λ_Uganda barely moves.

### 3.3 Uganda-facing front: the Kasindi border health zone keeps confirming and border staff are being threatened, against 90 days of zero importations

Upward:
- **North Kivu 1,402 confirmed / 850 deaths (CFR 60.6%) across 16 of 34 zones**, active on the anchor day (14 cases from Beni 4, Butembo 3, Katwa 2, Kalunguta 2, Lubero 1, Musienene 1, Vuhovi 1).
- **Beni 275/191, CFR 69.5%**, up from 222/162 on 09-12; WHO measures **+109.4% over 21 days**. Butembo 252/161 (+98.0%), Katwa 542/343.
- **Mutwanga — the Kasindi crossing health zone — now stands at 8 confirmed / 2 deaths with its most recent case on 17 September**, up from 6/2 on 12 September and 2/2 on 31 August. This is a **third consecutive week of confirmations in the border health zone itself**; in July it appeared only as a point-of-control alert site.
- **New and specifically border-relevant:** INSP reports for **16, 17, 18 and 19 September** "threats against the providers of North Kivu's points of control, together with the **absence of any support from security agents at the Butembo-axis crossings**", plus threats against community health workers at Vunyakondomi and against an infection-prevention actor. Degradation of staffing and security at the crossings that feed the Kasindi corridor is the most direct mechanism available for converting a *detected* border arrival into an *undetected* one.
- **North Kivu's response workforce is largely unpaid:** "86.6% of the members of the province's infection-prevention and WASH pillar are not aligned on the INSP motivation (payment) list" (14–18 September), alongside delayed payment of response actors and partners not honouring commitments (13–17 September), and CREC actors unpaid more than three months (12 September).
- A **displaced population** (230 people at Musimba, Musienene health zone) is present inside an affected zone (17 September). Dissatisfaction with treatment-centre care is recorded in the province (16 September).
- **Tchomia (Lake Albert crossing) last confirmed case 15 September**, still active. Mabalako 18 September, Oicha 18 September, Kyondo, Masereka and Manguredjipa 16 September, Kalunguta and Vuhovi 19 September — the Rwenzori belt remains lit.

Downward:
- **The point-of-entry network is the strongest it has been all outbreak.** On 16, 17, 18 and 19 September INSP records **all strategic points of entry and control functional (100%)**, with **265,594 travellers on the anchor day** (Ituri 137,484, North Kivu 96,239, Tshopo 18,664, Haut-Uélé 13,207), **96.6% screened**, 98.0% hand-washing, 98.7% sensitised, and **reporting completeness 96.2% (101/105)** — up from 90.6% at the last anchor. Anchor-day alerts were only three (two live persons validated, one transferred; one dead body intercepted), against six all-dead-body alerts a week earlier.
- **North Kivu's community-alert collapse reversed:** notification recovered from 38.6% of expected on 12 September to **34.9% (16 Sep) → 60.4% (17 Sep) → 67% (18 Sep)**, and safe burials in the province swabbed 100% of bodies on 16 September and 95.5% on 18 September.
- **North Kivu bed pressure eased** from over-saturation to 95.6% of the standardized capacity on the anchor day.
- **The West Nile axis is colder still:** **Mahagi 54 days silent**, **Adja 55 days**, **Ariwara 33 days** (all named by WHO among the 13 zones with no case in 24 August – 13 September, together with Aungba and Kambala), **Aru 22 days quiet** (up from 15).
- **Uganda has now run 90 days (12.9 weeks) with zero importations** while operating the most sensitive detection in the set (mobile laboratories at Bwera and Arua, mandatory digital Passenger Locator Forms, holding facilities, 31 district task forces, six regional EOCs) and holding a completed repeat readiness assessment.

**Net: λ_Uganda 0.104 → 0.105.** The border health zone is transmitting for a third week, WHO measures the province at +76.1% and its highest-ever incidence, Beni is at 69.5% CFR and +109.4%, and the Butembo-axis crossings are unguarded and their staff threatened — but the national curve turned down, the province's own weekly growth halved, the PoE network is at 100% functionality and 96.2% completeness, and the event-free run is a week longer. Essentially a hold.

### 3.4 South Sudan-facing front: **a health zone on the South Sudan border is now affected** — the largest single change of the round

- **INSP's situation report N°127 for 18 September declares `Dungu` (Haut-Uélé) the country's 63rd affected health zone**, "the only new health zone affected in the country during the last 24 hours, with **1 new confirmed case which was a community death confirmed by post-mortem swab**", giving the zone 1 confirmed case and 1 confirmed death (CFR 100.0%) and raising Haut-Uélé to **7 of its 13 health zones (53.8%)**. Crucially, "**the report notes that the zone borders South Sudan and that cross-border surveillance needs to be strengthened**".
- **INSP has escalated this into a standing key message:** it adds "the reinforcement of cross-border surveillance with South Sudan" to its key messages for **both 18 and 19 September**. Until this round the newest INSP statement on the South Sudan frontier was that **Aba and Doruma "remained only in alert mode, without confirmed cases"** — dated **13 July**, i.e. 68 days stale. That statement has now been overtaken by an actual confirmation on the frontier.
- **WHO predicted it five days earlier.** WHO's two-week invasion-risk forecast, as of **13 September**, identified 20 unaffected health zones at elevated risk — "in descending order of predicted risk **Rethy, Watsa, Nyarambe, Biringi, Dungu**, Makoro, Karisimbi, Angumu, Rutshuru, Nyiragongo, Niangara, Linga, Kirotshe, Bafwagbogbo, Alimbongo, Jiba, Poko, Rwanguba, Kamango and Kibirizi" — the highest risks "concentrated in Ituri and Haut-Uélé". **Dungu was fifth on that list and was confirmed within five days**, which both validates the model and makes the rest of the list (Kamango on the Uganda frontier; Rutshuru, Nyiragongo, Karisimbi, Kirotshe, Rwanguba toward Rwanda; Poko in Bas-Uélé) usable, dated evidence rather than speculation.
- Haut-Uélé otherwise: **307 confirmed / 126 deaths (CFR 41.0%)**, 5 cases on the anchor day (Wamba 4, Pawa 1) from 19 samples at the Isiro laboratory; Wamba 99/34 and Pawa 68/32 both active on 19 September; **Pawa +375% over WHO's 21 days**; Boma Mangbetu 18 September; Isiro 14 September; Gombari the province's only zone named among WHO's 13 with no recent case.
- Continuing weaknesses: **contact follow-up 73.6% (1,498/2,036) on the anchor day — the weakest of the six reporting provinces**; **construction of the Isiro treatment centre still suspended** (16 September), leaving 136–138 beds at 43–46% occupancy; **essential services collapsed at the Matali secondary hospital** (more than 90% loss of new antenatal cases, −80% caesarean sections, −40% chronic-patient follow-up, medicine safety stock down to 50%, 17 September); a **rumour of clandestine Ebola vaccination of schoolchildren** in Isiro requiring two public denials (15–16 September).
- Holding it down: **WHO measures the province at −16.7% over 21 days** (120 → 100 cases, deaths −38.0%), a second consecutive deceleration after +122.2% then +14.0%; a body intercepted at the **PK10 Poko-road control point (Isiro)** was validated on 17 September; 18.3 weeks with zero regional importations; South Sudan's completed repeat readiness assessment, tabletop exercise, two assessed treatment units, 80+ trained frontline workers in Juba, ongoing WHO regional deployment, the **Bangui framework of 14–15 August**, and its WHO Priority 1B standing.

**Net: λ_South Sudan 0.070 → 0.082** — the largest absolute rise of the round. A frontier health zone has gone from "alert mode only" to confirmed, and the national institute has made cross-border surveillance with South Sudan a standing priority action. The provincial 21-day decline and South Sudan's own readiness are why the rise is 17% rather than 40%.

### 3.5 CAR-facing front: Bas Uélé resumed in a second zone, but the Sud Ubangi event did not propagate

- **Bas Uélé 7 confirmed / 4 deaths (CFR 57.1%) across 3 of 11 zones**, up from 5/3 a week earlier. INSP records **2 new cases in Viadana on 15 September**, "the first notified in Viadana health zone" since its earlier episode, confirmed at the Isiro laboratory from 6 samples (positivity 33.3%). Ganga's last case is 11 September; **Buta has been silent since 12 August (38 days)**. WHO report 18 names **both Buta and Viadana** among the 13 zones with no case in 24 August – 13 September — so Viadana's 15 September cases fall *after* WHO's cut-off and are new information not yet in any WHO product.
- WHO report 18 records Bas-Uélé rising **2 → 3 cases** over consecutive 21-day periods — "sporadic transmission".
- **Response capacity remains the country's weakest**: impassable roads toward certain health zones and areas, demotivated CREC actors and weak upward reporting of community alerts on every day 12–19 September; the search for never-seen contacts still open at **day 35 at Buta and day 23 at Ganga** on 18 September; a patient absconded from isolation on 12 September. Improving: **two pre-triage units installed at the Rubi Lisanga health centre and the Mobenge reference health centre on 19 September** (Rubi Lisanga had been closed for 23 days), and Bas-Uélé contact follow-up 91.5% (193/211) on the anchor day — the province's best on record.
- **Sud Ubangi has not propagated.** The province still stands at **1 confirmed case / 1 confirmed death in 1 of its 16 health zones**, with **no further case on any day 11–19 September (9 days)**. Its contact follow-up, stuck at 41.0% (16/39) from 13 to 16 September, was finally re-measured to **73.5% (36/49) on 17 September and 100% (42/42) on 18 and 19 September**; IPC inputs, surveillance tools, a rapid intervention team and 300 ERVEBO doses arrived 14–15 September. Against that, the province **again transmitted no alert data at all on 19 September** (all indicators "not available") and still appears in none of the report's point-of-entry sections.
- WHO report 18 is the first WHO product to cover the province, describing Bulu as "the latest affected health zone and the first in a seventh province, **which borders the Central African Republic and the Republic of the Congo**", presenting it as "continued geographic expansion that **heightens concern about further spread towards international borders**". Africa CDC categorises the Sud Ubangi event's epidemiological risk as **High** because the case used public river transport (*baleinière*) and stayed in multiple high-transmission zones, flags that tracing all contacts of the river voyage is a **critical difficulty**, notes a **lack of sampling kits** in the province, and calls for **reinforced cross-border surveillance along the Ubangi River**.
- Holding it down: CAR's completed repeat readiness assessment, ongoing regional deployment and Bangui host role; the smallest movement volume of the affected provinces; and the distance from Buta/Viadana/Ganga and from Bulu to the frontier (structural prior, §7).

**Net: λ_CAR 0.036 → 0.038.** A second Bas Uélé zone reactivated and CAR was re-tiered up to Priority 1B (§3.10); but the Sud Ubangi index event produced no second case in nine days and its contact ring is now reported closed at 100%, which is the main reason the rise is small.

### 3.6 The Republic of the Congo: promoted to Priority 1B, with Tshopo the fastest-growing province of the week

- **The decisive new fact is institutional.** WHO reports for **13 September 2026** that, "**on the basis of regional cross-border risk modelling and the evolving epidemiological situation, countries have been recategorised by priority for response and preparedness**": DRC 1A; **Uganda, the Central African Republic, South Sudan, the Republic of the Congo, Burundi and Rwanda as Priority 1B**; Angola, Ethiopia, Tanzania, Kenya and Zambia as Priority 2. **The Republic of the Congo has moved up from Priority 2 to 1B** — the first time in the outbreak that WHO has ranked it alongside Uganda and South Sudan. CAR also moves 2 → 1B, reconciling the tier list with the 16 August named-country statement.
- **Tshopo was the fastest-growing province of the week: 28 → 39 confirmed / 14 deaths (CFR 35.9%), +39.3%**, across 7 of 23 zones; WHO's 21-day count rose 8 → 13. The anchor-day case was in **Makiso-Kisangani (Kisangani urban), now 20/9**, together with an intra-CTE death; Kabondo 18 September; Bafwasende 12 September; Mangobo 12 September. Three Tshopo zones (Lubunga, Tshopo, Wanie-Rukula) remain among WHO's 13 clean zones, so recent transmission is concentrated in the Kisangani agglomeration.
- Kisangani's response is visibly strained: **21 rooms and 16 latrines decontaminated at the DHK Kisangani hospital around its 29th, 32nd, 34th, 36th and 38th confirmed cases** (19 September); a **provisional closure of the DHK health establishment is being envisaged** "in the face of the increase in notified cases" (17 September); vaccination reached only **3,576 of 11,703 targeted front-line and priority workers (30.6%)** by the anchor day, with Lubunga at 11.0%, Mangobo 18.0% and Tshopo 21.0%, and **none of the 29 front-line providers of the Polyclinique Saint-Gaspard in Makiso vaccinated to date**.
- **INSP's Fluvial-Corridor key message has now run every single day from 11 to 19 September**, asking that preparedness and response be strengthened "in the provinces of the Fluvial Corridor and the surrounding zones".
- Against it: **no further Sud Ubangi case in nine days** and its contact ring reported complete; RoC holds a completed repeat readiness assessment and attended Bangui; Kinshasa still reports no cases; the route from Kisangani to Brazzaville still requires slow barge transit (structural prior).

**Net: λ_RoC 0.023 → 0.028.** WHO's own re-tiering plus a +39.3% week in the province that owns the river corridor, offset by the Sud Ubangi event failing to extend.

### 3.7 Rwanda-facing districts: WHO's invasion-risk model now names the Goma ring, but Goma itself is 117 days clean

Upward:
- The southward push persists: **Lubero 16/7 with a case on 19 September**, **Kalunguta 43/15 (19 Sep)**, **Vuhovi 22/6 (19 Sep)**, **Biena (14 Sep)**, **Manguredjipa (16 Sep)**, **Musienene 121/65 (19 Sep, +70.4% on WHO's 21-day measure)**, **Masereka (16 Sep)** — behind a province at 1,402 cases, CFR 60.6%, at its **highest incidence since the outbreak began**, with an unpaid IPC/WASH workforce and threatened point-of-control staff.
- **New, dated and authoritative:** WHO's two-week invasion-risk forecast of 13 September lists **Karisimbi, Rutshuru, Nyiragongo, Kirotshe, Rwanguba, Alimbongo and Kibirizi** among the 20 unaffected zones at elevated risk — i.e. WHO's own model now flags the Goma ring and the Rutshuru axis. Previously the southward corridor rested mainly on a structural prior about where Lubero and Kayna sit; it is now modelled explicitly.

Downward:
- **WHO report 18 again names Goma as the only Nord-Kivu health zone reporting no new confirmed case during the most recent 21 days**, in a province otherwise showing broad-based intensification. Goma's last confirmed case remains **25 May — 117 days**. The one zone that would funnel the corridor into Rwanda is still the province's only clean zone.
- **South Kivu shows no recent transmission** (WHO report 18: "the only one of the seven affected provinces without active transmission"), Miti-Murhesa among the 13 clean zones; last case 29 May — **113 days**.
- **Kayna has been quiet 15 days** (last case 4 September), so the Butembo–Lubero–Kayna extension stalled at its southern tip.
- Rwanda is Priority **1B**, has a shared contingency plan, maintains **entry restrictions** on travellers who had been in DRC/Uganda/South Sudan, holds a completed repeat readiness assessment, and is **not** named in WHO's 16 August "particularly high risk of importation" list. **AFC/M23 movement restrictions** on travel to and from Ebola-affected government-controlled areas cut precisely that corridor.

**Net: λ_Rwanda 0.030 → 0.032** — a small rise carried almost entirely by WHO's invasion-risk naming of the Goma-ring zones, capped by Goma's 117-day clean record and Kayna's stall.

### 3.8 Burundi-facing front: 113 days of silence, but a border that still cannot report

- South Kivu's episode **ended on 29 May — 113 days before the anchor** — and WHO report 18 states it is the **only affected province without active transmission**.
- Against that, INSP's point-of-entry section for 18 September lists among persistent constraints "**sub-optimal operationalization and low reporting completeness in South Kivu (55.6%)**" — the weakest provincial PoE reporting in the country, on the frontier that faces Burundi. Earlier rounds evidenced the absence of isolation facilities at the Kavimvira, Kalundu Port SNCC and Baraka points of entry; nothing in the newest reports reverses that.
- The Sud Ubangi index case remains the standing demonstration that a South Kivu resident can travel ~1,500 km by river and be detected only post-mortem, 62 days after departure.
- Burundi is Priority **1B**, holds a completed repeat readiness assessment and hosts continuing regional technical deployments.

**Net: λ_Burundi 0.016 → 0.016 (hold).** Another week of provincial silence is offset exactly by the evidence that the frontier's own PoE network reports only 55.6% of the time.

### 3.9 The far neighbours

- **Tanzania.** Borders the DRC across Lake Tanganyika — far from all seven affected provinces, and the nearest DRC border province (South Kivu) has had no confirmed case for **113 days** and shows no recent transmission on WHO's 21-day metric — plus Uganda, Rwanda, Burundi and Zambia, none currently affected. WHO Priority **2** with a completed repeat readiness assessment. Nothing on that frontier changed; **λ held at 0.0078**.
- **Kenya.** No land border with the DRC; exposure is strictly second-order because both relevant intermediaries (Uganda, South Sudan) are unaffected. Retained above the far southern/western neighbours because the repo evidences the trucking pathway, realized air exportation (France, Germany), assessed designated isolation units and finalised SOPs "for a potential importation event" (12 July) and a completed repeat readiness assessment. WHO Priority **2**. **λ held at 0.0060**.
- **Zambia.** Borders DRC's Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** across the repo's 81 spread records. The mechanism is the mining/trucking circuit, whose epicentre **Nia-Nia / PK 51** remains active (**266 confirmed / 141 deaths, 4 cases on the anchor day**) — but **WHO measures Nia-Nia at −48.3% over 21 days (89 → 46)**, a genuine cooling of the mining focus. WHO Priority **2** with a completed repeat readiness assessment. **λ trimmed 0.0055 → 0.0053**.
- **Angola.** Borders Kongo Central / Kwango / Lunda — none affected; the greatest distance from active transmission in the set. WHO Priority **2** with a completed repeat readiness assessment. The Fluvial-Corridor warning continues daily and the Congo River axis terminates in Kinshasa and Kongo Central on Angola's frontier, but the Sud Ubangi event did not extend. **λ held at 0.0032**; all four cumulative values stay at the 0.01 reporting floor.

### 3.10 Authoritative overall risk levels (calibration ceiling/floor)

- PHEIC 16 May: **low globally, high regionally**. Africa CDC Public Health Emergency of Continental Security, 18 May.
- **WHO maintains its assessment as of 13 September 2026 — the newest formal risk statement in the repo:** "the risk of further spread remains **very high within the Democratic Republic of the Congo** and **high for neighbouring countries sharing land borders with it**, while remaining **low elsewhere in Africa and globally**."
- **WHO priority tiers, re-categorised 13 September 2026 (new this round, superseding the 7 June list):** **1A** DRC; **1B** Uganda, **Central African Republic**, South Sudan, **Republic of the Congo**, Burundi, Rwanda; **2** Angola, Ethiopia, Tanzania, Kenya, Zambia. RoC and CAR both move up from Priority 2; the basis given is "regional cross-border risk modelling and the evolving epidemiological situation".
- WHO, 16 August 2026 (still the newest **named-country** statement): **Uganda, South Sudan and the Central African Republic remain at particularly high risk of importation** given their proximity, established cross-border population movements and connectivity along major mobility corridors. The 13 September re-tiering is consistent with it and extends it to RoC.
- Readiness: **ten of eleven high-priority countries** (all ten neighbours) hold completed repeat readiness assessments, **average score rising from 55% to 61%**; regional technical deployments continue in CAR, DRC and Uganda.
- Named corridors: **Ariwara–Aru–Mahagi** → Uganda's West Nile and onward to **Eastern Equatoria (South Sudan)**; **Bunia–Nizi–Mahagi**; **Bunia–Tchomia (Lake Albert)**; **Beni–Kasindi**; internally **Bunia–Mongbwalu–Wamba–Isiro**, **Bunia–Komanda–Mambasa–Nia-Nia–Kisangani** and **Butembo–Beni–Goma**; plus INSP's **Fluvial Corridor** and, new this round, **cross-border surveillance with South Sudan at Dungu** and Africa CDC's **Ubangi River** corridor.
- **No usable BDBV vaccine.** WHO (13 September) reiterates that ERVEBO should **not** be used programmatically for BDBV, following SAGE's 19 August conclusion; Oxford ChAdOx1 and Moderna mRNA-1469 remain at **Phase 1**, first Oxford results expected end-September. **A neighbour cannot ring-vaccinate around an importation** — this raises P(local | imported) but not P(imported).

### 3.11 Realized importation precedent — still the strongest single dampener

- **Uganda: 15 imported and 5 local confirmed cases**, five documented pathways including a truck driver on the DRC–Uganda international route. Importations clustered ~11 May – 19 June and then **stopped**: **zero** importations into Uganda in the **90 days (12.9 weeks)** from 21 June to 19 September, while DRC border-zone transmission continued throughout and Uganda kept testing (3,525 persons tested).
- **Zero** confirmed importations into any of the other nine neighbours over the **18.3 weeks** from 14 May to 19 September ≈ **164.6 country-weeks with 0 events**. A rule-of-three bound puts the 95% upper limit on the *average* per-country weekly hazard at ≈3/164.6 ≈ **0.018**, with a central value well below 0.01.
- **France** 1 imported case, no secondary transmission (status ended); **Germany** 1 medevac, no secondary transmission. **No new country has reported a case since Germany on 12 July — 69 days before the anchor.**
- One near-miss this round underlines that detection, not arrival, defines the event: a deceased person intercepted at the **Kindu point of entry (Maniema) on 5 September**, coming from Shabunda (South Kivu), was **initially reported positive in error** and subsequently refuted by INRB as negative. No spread to Maniema is established, but the episode shows how thin ascertainment is outside the main affected provinces.

---

## 4. Method: constant weekly hazard → cumulative probability (arithmetic by hand)

For each neighbour I set a **constant weekly hazard λ** of a *detected, laboratory-confirmed* imported BDBV case and accumulate over the exposure window:

> **P(imported by +k) = 1 − (1 − λ)^{w_k}**, with w_k = 8/7, 15/7, 22/7, 29/7 = 1.1428571, 2.1428571, 3.1428571, 4.1428571 (the anchor is a Saturday, §2.3).

Because w_k is fractional, each value is computed as **1 − exp(−L·w_k)** with **L = −ln(1−λ)** expanded by series; L and every exponential are shown.

A constant λ is retained within each neighbour. Nationally the epidemic curve **turned down for the first time** this round (INSP daily rate −20.8%; WHO 21-day −6.1%), which argues for a falling λ; but the *frontier* picture moved the other way in two places (a South Sudan-border zone infected, the Kasindi zone confirming a third week) and WHO re-tiered two neighbours upward. I therefore keep λ constant within the window and re-set the *level* per frontier from the redistribution evidence, which INSP and WHO corroborate independently.

**Calibration of the λ scale (evidence, not memory):**
1. **Floor:** 0 detected importations in ≈164.6 country-weeks for the nine non-Uganda neighbours (§3.11) → rule-of-three 95% bound on the *average* per-country weekly rate ≈0.018, central value well under 0.01.
2. **Uganda's own record:** 15 importations in ~6 weeks with an open/closing border, then **0 in 12.9 weeks** with screening, PLFs and two border mobile laboratories running. λ_Uganda = 0.105 implies P(≥1 in 12.9 weeks) = 1 − e^(−0.110931563 × 12.857) = 1 − e^(−1.426247) = 1 − 0.240237 = **0.760**, so observing zero had ≈24% probability — not rejected at conventional levels, and the reason λ_Uganda is not pushed to 0.12.
3. **Ceiling:** WHO's assessment **as of 13 September 2026** keeping neighbour risk **high**, and the 16 August "particularly high risk of importation" naming for Uganda, South Sudan and CAR, now reinforced by the 13 September Priority 1B set.
4. Everything between is scaled by (a) WHO's newest tiering and named-risk statements, (b) whether the DRC province across that border has active transmission and how fast it is moving on WHO's own 21-day metric, (c) days since the last case in the nearest affected health zone and whether a *frontier* zone is affected, (d) the measured movement volume through that frontier, and (e) evidenced PoE functionality and readiness on both sides.

For **local_transmission**:

> **P(local by +k) = P(imported by +k) × c_k**,

where c_k is the probability that, given a detected importation inside the window, at least one **onward generation** is also established and detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact-follow-up and 42-day "twice the maximum incubation period" rules — plus confirmation delay) must fit inside the window. Baseline **c = 0.10 / 0.18 / 0.24 / 0.29** (unchanged; the windows are the same length as last round), adjusted **up** for weak-detection/weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity (Kenya, Rwanda, Tanzania, Republic of the Congo). The empirical anchor is the contrast in §3.11: Uganda's importations generated 5 local cases and six secondary cases detected during contact follow-up in a weak-IPC private-clinic setting, whereas France and Germany generated none. **c_k itself is a structural prior** (no in-repo estimate exists); WHO's 13 September reiteration that ERVEBO must not be used programmatically for BDBV, with candidates still at Phase 1, is the reason it is not pushed lower at +3/+4.

### Per-neighbour assessment, λ, and numbers

**1. Uganda — highest (λ = 0.105/wk → 0.12 / 0.21 / 0.29 / 0.37).** *(prior λ 0.104; prior +4: 0.37)*
Still the only country in the set with **realized land importation** (15 imported cases, five documented pathways including long-haul trucking), and all four WHO-named international corridors point at it. Upward: **WHO report 18 measures North Kivu at +76.1% over 21 days (314 → 553), its steepest yet and "its highest incidence since the start of the outbreak"**, with **Beni +109.4%**, **Butembo +98.0%** and **Musienene +70.4%**; **Beni now 275/191 at CFR 69.5%**; **Mutwanga — the Kasindi crossing health zone — confirmed to 8/2 with a case on 17 September, a third consecutive week**; **threats against North Kivu's point-of-control providers with no security support at the Butembo-axis crossings on 16–19 September**; **86.6% of the province's IPC/WASH workforce unpaid**; Tchomia active 15 September; a displaced population inside Musienene. Downward: **the national curve turned (INSP daily rate −20.8%, WHO 21-day −6.1%)** and North Kivu's own weekly cumulative growth halved (+26.9% → +10.5%); **all strategic points of entry and control functional (100%) on 16–19 September with completeness at 96.2% and 265,594 travellers screened at 96.6% on the anchor day, and only three anchor-day alerts**; community alert notification recovered to 67%; bed pressure eased to 95.6%; **Mahagi 54 d, Adja 55 d, Ariwara 33 d and Aru 22 d quiet**; and Uganda's **12.9 weeks with zero importations**. Net λ 0.104 → **0.105**.
L = −ln(0.895) = 0.105 + 0.0055125 + 0.00038588 + 0.0000303877 + 0.0000025526 + 0.000000223 + 0.0000000201 = **0.110931563**.
Cumulative: 1 − e^(−0.12677893) = 1 − 0.880928 = **0.119072**; 1 − e^(−0.23771049) = 1 − 0.788431 = **0.211569**; 1 − e^(−0.34864206) = 1 − 0.705646 = **0.294354**; 1 − e^(−0.45957362) = 1 − 0.631553 = **0.368447** → **0.12 / 0.21 / 0.29 / 0.37**.
`local_transmission`, c = 0.10/0.18/0.24/0.29: 0.011907 / 0.038082 / 0.070645 / 0.106850 → **0.01 / 0.04 / 0.07 / 0.11**.

**2. South Sudan — second, and the largest rise of the round (λ = 0.082/wk → 0.09 / 0.17 / 0.24 / 0.30).** *(prior λ 0.070; prior +4: 0.26)*
**A health zone on the South Sudan border is now affected.** INSP's report N°127 declares **Dungu (Haut-Uélé) the country's 63rd affected health zone on 18 September** with 1 confirmed case, a community death confirmed by post-mortem swab, and states that **the zone borders South Sudan and that cross-border surveillance needs to be strengthened**; INSP adds "the reinforcement of cross-border surveillance with South Sudan" to its **key messages for both 18 and 19 September**. Until now the newest INSP statement on that frontier was that Aba and Doruma "remained only in alert mode, without confirmed cases" — dated 13 July, 68 days stale. **WHO's two-week invasion-risk forecast of 13 September had ranked Dungu fifth of 20 at-risk unaffected zones**, so the realization is both fast and model-anticipated. The province otherwise remains sustained: **307/126 (CFR 41.0%) across 7 of 13 zones**, 5 cases on the anchor day (Wamba 4, Pawa 1), **Pawa +375% on WHO's 21-day measure**, and the weakest contact follow-up of the six reporting provinces (**73.6%**), with the Isiro treatment centre still unbuilt, essential services collapsed at Matali secondary hospital and a vaccination rumour requiring two public denials. Holding it down: **WHO measures Haut-Uélé at −16.7% over 21 days** (deaths −38.0%), a second consecutive deceleration; the PK10 Poko-road body interception was validated; Gombari is the province's one clean zone; 18.3 weeks with zero regional importations; and South Sudan's Priority 1B standing, completed repeat readiness assessment, two assessed treatment units, 80+ trained Juba responders, ongoing regional deployment and the Bangui framework. λ 0.070 → **0.082**.
L = −ln(0.918) = 0.082 + 0.003362 + 0.000183789 + 0.0000113030 + 0.00000074148 + 0.0000000507 = **0.085557884**.
Cumulative: 1 − e^(−0.09778044) = 1 − 0.906848 = **0.093152**; 1 − e^(−0.18333832) = 1 − 0.832487 = **0.167513**; 1 − e^(−0.26889621) = 1 − 0.764223 = **0.235777**; 1 − e^(−0.35445409) = 1 − 0.701556 = **0.298444** → **0.09 / 0.17 / 0.24 / 0.30**.
`local_transmission`, c = 0.14/0.24/0.32/0.38 (raised: weak peripheral IPC in the Equatorias, partly offset by Juba capacity and Bangui): 0.013041 / 0.040203 / 0.075449 / 0.113409 → **0.01 / 0.04 / 0.08 / 0.11**.

**3. Central African Republic — third (λ = 0.038/wk → 0.04 / 0.08 / 0.11 / 0.15).** *(prior λ 0.036; prior +4: 0.14)*
WHO's 16 August naming of CAR with Uganda and South Sudan at "particularly high risk of importation" is now reinforced by the **13 September re-categorisation moving CAR from Priority 2 to Priority 1B**. **Bas Uélé resumed in a second zone**: INSP records **2 new cases in Viadana on 15 September**, the first there since its earlier episode and *after* WHO report 18's cut-off (WHO had named Viadana among the 13 zones with no case in 24 August – 13 September), taking the province to **7/4 (CFR 57.1%) in 3 of 11 zones**; Ganga's last case is 11 September and Buta has been silent 38 days. Capacity remains the country's weakest — impassable roads, demotivated CREC actors and weak upward alert reporting every day 12–19 September, never-seen contacts still outstanding at day 35 (Buta) and day 23 (Ganga) — though **two pre-triage units were installed at Rubi Lisanga and Mobenge on 19 September** and contact follow-up reached **91.5%**. The decisive counterweight is that **Sud Ubangi, the province on the Ubangi frontier, produced no second case in nine days** and its contact ring is now reported at **100% (42/42)**, even though the province again transmitted no alert data on 19 September and Africa CDC rates its event risk **High** with a lack of sampling kits and untraceable river-voyage contacts. Holding it down further: CAR's completed repeat readiness assessment, ongoing regional deployment and Bangui host role; its own detection capacity truncating the *detected*-importation event; and the distance from Buta/Viadana/Ganga and from Bulu to the frontier (structural prior, §7). λ 0.036 → **0.038**.
L = −ln(0.962) = 0.038 + 0.000722 + 0.0000182907 + 0.00000052128 + 0.0000000158 = **0.038740828**.
Cumulative: 1 − e^(−0.04427523) = 1 − 0.956691 = **0.043309**; 1 − e^(−0.08301606) = 1 − 0.920336 = **0.079664**; 1 − e^(−0.12175689) = 1 − 0.885363 = **0.114637**; 1 − e^(−0.16049772) = 1 − 0.851720 = **0.148280** → **0.04 / 0.08 / 0.11 / 0.15**.
`local_transmission`, c = 0.16/0.27/0.35/0.41 (highest in the set — impassable roads, weak alert reporting, outstanding never-seen contacts, an earlier absconding patient and a vaccine stock-out history — trimmed only for the repeat readiness assessment, the new pre-triage units and Bangui): 0.006929 / 0.021509 / 0.040123 / 0.060795 → **0.01 / 0.02 / 0.04 / 0.06**.

**4. Rwanda — fourth (λ = 0.032/wk → 0.04 / 0.07 / 0.10 / 0.13).** *(prior λ 0.030; prior +4: 0.12)*
The southward push kept developing behind a province at **1,402 cases, CFR 60.6%, its highest incidence since the outbreak began**: Lubero 16/7 and Kalunguta 43/15 and Vuhovi 22/6 all active on the anchor day, Musienene +70.4%, Manguredjipa and Masereka on 16 September. **New this round, WHO's own two-week invasion-risk forecast of 13 September names Karisimbi, Rutshuru, Nyiragongo, Kirotshe, Rwanguba, Alimbongo and Kibirizi among the 20 unaffected zones at elevated risk** — the Goma ring and the Rutshuru axis are now modelled, not merely inferred, which is the reason for the rise. Holding it down, decisively: **WHO report 18 again names Goma as the only North Kivu health zone with no confirmed case in the last 21 days** (last case 25 May — **117 days**); **South Kivu shows no recent transmission** (113 days); **Kayna has been quiet 15 days**, so the Butembo–Lubero–Kayna extension stalled at its tip; Rwanda is Priority **1B** with a shared contingency plan, **entry restrictions** on travellers from DRC/Uganda/South Sudan and a completed repeat readiness assessment; WHO's 16 August list does **not** name it; and **the AFC/M23 movement restrictions cut precisely that corridor**. λ 0.030 → **0.032**.
L = −ln(0.968) = 0.032 + 0.000512 + 0.0000109227 + 0.000000262 + 0.0000000067 = **0.032523191**.
Cumulative: 1 − e^(−0.03716936) = 1 − 0.963513 = **0.036487**; 1 − e^(−0.06969255) = 1 − 0.932681 = **0.067319**; 1 − e^(−0.10221574) = 1 − 0.902835 = **0.097165**; 1 − e^(−0.13473893) = 1 − 0.873944 = **0.126056** → **0.04 / 0.07 / 0.10 / 0.13**.
`local_transmission`, c = 0.08/0.15/0.20/0.25 (lowered: 1B, shared plan, entry restrictions, repeat assessment): 0.002919 / 0.010098 / 0.019433 / 0.031514 → **0.01 / 0.01 / 0.02 / 0.03**.

**5. Republic of the Congo — fifth (λ = 0.028/wk → 0.03 / 0.06 / 0.09 / 0.11).** *(prior λ 0.023; prior +4: 0.09)*
**WHO moved the Republic of the Congo from Priority 2 to Priority 1B on 13 September**, "on the basis of regional cross-border risk modelling and the evolving epidemiological situation" — the first time it has been ranked alongside Uganda and South Sudan, and the single clearest authoritative signal available for this neighbour. Behind it, **Tshopo was the fastest-growing province of the week (28 → 39, +39.3%; WHO's 21-day count 8 → 13)**, with the anchor-day case in **Makiso-Kisangani** (now 20/9) and a **provisional closure of the DHK Kisangani health establishment under consideration** after decontamination around its 29th–38th confirmed cases, while provincial vaccination has reached only **30.6% of 11,703 front-line targets** (Lubunga 11.0%, Mangobo 18.0%). WHO report 18 confirms in its own words that **Sud-Ubangi "borders the Central African Republic and the Republic of the Congo"** and that the expansion "heightens concern about further spread towards international borders", and **Africa CDC calls explicitly for reinforced cross-border surveillance along the Ubangi River**, the case having travelled by *baleinière* with untraceable contacts. **INSP's Fluvial-Corridor key message has now run every day from 11 to 19 September.** Downward: **no further Sud Ubangi case in nine days**, its contact follow-up now 100%, three Tshopo zones still clean, RoC's completed repeat readiness assessment and Bangui attendance, no cases in Kinshasa, and slow barge transit to Brazzaville (structural prior). λ 0.023 → **0.028**.
L = −ln(0.972) = 0.028 + 0.000392 + 0.0000073173 + 0.000000154 + 0.0000000034 = **0.028399474**.
Cumulative: 1 − e^(−0.03245654) = 1 − 0.968065 = **0.031935**; 1 − e^(−0.06085599) = 1 − 0.940959 = **0.059041**; 1 − e^(−0.08925549) = 1 − 0.914612 = **0.085388**; 1 − e^(−0.11765496) = 1 − 0.889003 = **0.110997** → **0.03 / 0.06 / 0.09 / 0.11**.
`local_transmission`, c = 0.11/0.19/0.25/0.30: 0.003513 / 0.011218 / 0.021347 / 0.033299 → **0.01 / 0.01 / 0.02 / 0.03**.

**6. Burundi — sixth (λ = 0.016/wk, unchanged → 0.02 / 0.03 / 0.05 / 0.06).** *(prior +4: 0.06)*
Land border only with **South Kivu, whose episode ended on 29 May — 113 days before the anchor** — and which **WHO report 18 calls the only one of the seven affected provinces without active transmission**, Miti-Murhesa being among the 13 zones with no case in the last 21 days. Offsetting: INSP's point-of-entry section for 18 September still lists "**sub-optimal operationalization and low reporting completeness in South Kivu (55.6%)**" among the country's persistent constraints — the weakest provincial PoE reporting anywhere, on Burundi's own frontier — and earlier rounds evidenced the absence of isolation facilities at Kavimvira, Kalundu Port SNCC and Baraka, unreversed. The Sud Ubangi index case remains the demonstration that a South Kivu resident can travel ~1,500 km undetected. Priority **1B** with a completed repeat readiness assessment and continuing regional deployments. λ held at **0.016**. (The density of the Uvira–Bujumbura pair specifically is a structural prior.)
L = −ln(0.984) = 0.016 + 0.000128 + 0.0000013653 + 0.0000000164 = **0.016129382**.
Cumulative: 1 − e^(−0.01843358) = **0.018265**; 1 − e^(−0.03456296) = **0.033972**; 1 − e^(−0.05069234) = **0.049429**; 1 − e^(−0.06682173) = **0.064638** → **0.02 / 0.03 / 0.05 / 0.06**.
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.002009 / 0.006455 / 0.012852 / 0.020038 → **0.01 / 0.01 / 0.01 / 0.02**.

**7. Tanzania — seventh (λ = 0.0078/wk, unchanged → 0.01 / 0.02 / 0.02 / 0.03).** *(prior +4: 0.03)*
See §3.9. Nothing on that frontier changed this round; λ held at **0.0078**.
L = −ln(0.9922) = 0.0078 + 0.00003042 + 0.000000158 + 0.0000000009 = **0.007830579**.
Cumulative: 1 − e^(−0.00894923) = **0.008909**; 1 − e^(−0.01677981) = **0.016640**; 1 − e^(−0.02461039) = **0.024310**; 1 − e^(−0.03244097) = **0.031920** → **0.01 / 0.02 / 0.02 / 0.03**.
`local_transmission`, c = 0.08/0.15/0.20/0.25: 0.000713 / 0.002496 / 0.004862 / 0.007980 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**8. Kenya — eighth (λ = 0.0060/wk, unchanged → 0.01 / 0.01 / 0.02 / 0.02).** *(prior +4: 0.02)*
See §3.9. λ held at **0.0060**, preserving its ranking below Tanzania (0.0246 vs 0.0319 at +4). WHO Priority **2**.
L = −ln(0.994) = 0.006 + 0.000018 + 0.000000072 + 0.0000000003 = **0.006018072**.
Cumulative: 1 − e^(−0.00687780) = **0.006854**; 1 − e^(−0.01289587) = **0.012813**; 1 − e^(−0.01891394) = **0.018736**; 1 − e^(−0.02493201) = **0.024624** → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.07/0.13/0.18/0.22 (lowest: assessed isolation units + finalised SOPs + repeat assessment): 0.000480 / 0.001666 / 0.003372 / 0.005417 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**9. Zambia — ninth (λ = 0.0053/wk → 0.01 / 0.01 / 0.02 / 0.02).** *(prior λ 0.0055; prior +4: 0.02)*
Border with DRC's Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** across the repo's 81 spread records. The mechanism is the mining/trucking circuit whose epicentre **Nia-Nia / PK 51** remains active (**266/141, 4 cases on the anchor day**), but **WHO measures Nia-Nia at −48.3% over 21 days (89 → 46)** — the mining focus is cooling, which is the reason for the trim. A real but indirect labour-circuit link (the Kasumbalesa crossing itself is a structural prior). WHO Priority **2** with a completed repeat readiness assessment. λ 0.0055 → **0.0053**.
L = −ln(0.9947) = 0.0053 + 0.000014045 + 0.0000000496 = **0.005314095**.
Cumulative: 1 − e^(−0.00607325) = **0.006055**; 1 − e^(−0.01138735) = **0.011323**; 1 − e^(−0.01670144) = **0.016563**; 1 − e^(−0.02201554) = **0.021775** → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.000666 / 0.002151 / 0.004306 / 0.006750 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

**10. Angola — lowest (λ = 0.0032/wk, unchanged → 0.01 / 0.01 / 0.01 / 0.01).** *(prior +4: 0.01)*
See §3.9. The Fluvial-Corridor warning persists daily and the Congo River axis terminates in Kinshasa and Kongo Central on Angola's frontier, but Sud Ubangi produced no second case and Kinshasa remains unaffected; λ held at **0.0032**. All four cumulative values remain at the 0.01 reporting floor.
L = −ln(0.9968) = 0.0032 + 0.00000512 + 0.0000000109 = **0.003205131**.
Cumulative: **0.003656 / 0.006845 / 0.010023 / 0.013191** → **0.01 / 0.01 / 0.01 / 0.01**.
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.000402 / 0.001301 / 0.002606 / 0.004089 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

### Change versus the prior round (2026-09-15)

Compared on the **+4 column** (four weeks ahead of each round's own anchor), the only like-for-like comparison.

| neighbour | prior λ | this λ | prior +4 imported | this +4 | driver of the change |
|---|---|---|---|---|---|
| Uganda | 0.104 | **0.105** | 0.37 | **0.37** | WHO's 21-day North Kivu measure accelerated to **+76.1%** with Beni +109.4% and Butembo +98.0%, **Mutwanga (Kasindi zone) confirming a third week (8/2)** and **threats against point-of-control staff with no security on the Butembo axis** — almost exactly offset by the **first national downturn** (INSP daily rate −20.8%, WHO −6.1%), NK's own weekly growth halving, **PoE 100% functional at 96.2% completeness**, alerts down to three on the anchor day, and **90 days with zero importations** |
| **South Sudan** | 0.070 | **0.082** | 0.26 | **0.30** | **Dungu — a Haut-Uélé health zone that borders South Sudan — became affected on 18 September**, and INSP added **cross-border surveillance with South Sudan to its key messages** for 18 and 19 September; WHO's 13 September invasion-risk model had ranked Dungu **5th of 20**. Partly offset by Haut-Uélé at **−16.7%** over WHO's 21 days and South Sudan's Priority 1B readiness |
| Central African Republic | 0.036 | **0.038** | 0.14 | **0.15** | **Viadana resumed on 15 September (2 cases)**, taking Bas Uélé to 7/4, and **WHO moved CAR from Priority 2 to 1B on 13 September** — largely offset by **Sud Ubangi producing no second case in nine days** with its contact ring reported at 100% |
| Rwanda | 0.030 | **0.032** | 0.12 | **0.13** | **WHO's 13 September invasion-risk forecast names Karisimbi, Rutshuru, Nyiragongo, Kirotshe and Rwanguba** among the 20 at-risk unaffected zones, upgrading the southward corridor from prior to model output — capped by **Goma still the only clean NK zone (117 days)**, South Kivu silent and Kayna stalled 15 days |
| **Republic of the Congo** | 0.023 | **0.028** | 0.09 | **0.11** | **WHO promoted RoC from Priority 2 to Priority 1B on 13 September** on cross-border risk modelling; **Tshopo +39.3% in the week** with Kisangani urban confirming and a hospital closure under consideration; WHO itself now states Sud-Ubangi borders RoC. Offset by the Sud Ubangi event not extending |
| Burundi | 0.016 | **0.016** | 0.06 | **0.06** | Another week of South Kivu silence (113 days) exactly offset by **South Kivu PoE reporting completeness of only 55.6%** |
| Tanzania | 0.0078 | **0.0078** | 0.03 | **0.03** | unchanged; own frontier still silent |
| Kenya | 0.0060 | **0.0060** | 0.02 | **0.02** | unchanged; still second-order |
| **Zambia** | 0.0055 | **0.0053** | 0.02 | **0.02** | trimmed: **WHO measures Nia-Nia, the mining epicentre, at −48.3% over 21 days** |
| Angola | 0.0032 | **0.0032** | 0.01 | **0.01** | unchanged; Fluvial-Corridor warning only |
| **ANY_NEIGHBOUR** | — | — | 0.72 | **0.75** | net of the above, driven mainly by South Sudan and the Republic of the Congo |

---

## 5. `ANY_NEIGHBOUR` aggregate

**Assumption stated:** **approximate independence** across neighbours, ANY = 1 − ∏(1 − p_i) over the ten neighbours. This is only approximate: a regional surge (further North Kivu growth lifting Uganda and Rwanda together, a Haut-Uélé/Dungu extension lifting South Sudan alone but a Fluvial-Corridor extension lifting the Republic of the Congo and CAR together, or one importation triggering heightened detection everywhere) would raise several p_i together, so the true joint probability of "≥1 neighbour" is somewhat **below** the independent product for the same marginals. The independent value is reported as instructed and is best read as a mild upper bound.

Aggregates are computed from the **unrounded** per-country hazards (the model's actual inputs), because 4 of the ten neighbours sit on the **0.01 reporting floor** for `imported_case` and 8 of them for `local_transmission`; multiplying floored values inflates the aggregate.

Because every p_i has the form 1 − (1−λ_i)^{w_k}, we have ∏_i (1 − p_i(+k)) = [∏_i (1 − λ_i)]^{w_k} = exp(−Λ·w_k) with **Λ = Σ_i L_i**:

Λ = 0.110931563 + 0.085557884 + 0.038740828 + 0.032523191 + 0.028399474 + 0.016129382 + 0.007830579 + 0.006018072 + 0.005314095 + 0.003205131 = **0.334650199**

(cross-check by direct multiplication: 0.895 × 0.918 = 0.821610; × 0.962 = 0.790389; × 0.968 = 0.765097; × 0.972 = 0.743674; × 0.984 = 0.731775; × 0.9922 = 0.726067; × 0.994 = 0.721711; × 0.9947 = 0.717882; × 0.9968 = **0.715584** = e^(−0.334650) = 0.715589 ✔ to 5 dp)

**imported_case** (order UG, SS, CF, RW, CG, BI, TZ, KE, ZM, AO):

| horizon | Λ·w_k | ∏(1−p_i) = e^(−Λ·w_k) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|
| +1 | 0.38245737 | 0.682183 | 0.317817 | **0.32** |
| +2 | 0.71710757 | 0.488162 | 0.511838 | **0.51** |
| +3 | 1.05175777 | 0.349323 | 0.650677 | **0.65** |
| +4 | 1.38640797 | 0.249972 | 0.750028 | **0.75** |

(The +4 value is easy to audit: Λ·w_4 = 1.386408 is 0.000114 above 2·ln 2 = 1.386294, so ∏ = 0.25 × e^(−0.000114) = 0.249972 and ANY = 0.750028.)

Unrounded p_i behind them:
+1: .119072 .093152 .043309 .036487 .031935 .018265 .008909 .006854 .006055 .003656 (Σ = 0.367694)
+2: .211569 .167513 .079664 .067319 .059041 .033972 .016640 .012813 .011323 .006845 (Σ = 0.666699)
+3: .294354 .235777 .114637 .097165 .085388 .049429 .024310 .018736 .016563 .010023 (Σ = 0.946382)
+4: .368447 .298444 .148280 .126056 .110997 .064638 .031920 .024624 .021775 .013191 (Σ = 1.208372)

Bounds check against the **reported 2-dp CSV values** (so the check is reproducible from the CSV): Σ = 0.38 / 0.67 / 0.95 / 1.20 and max = 0.12 / 0.21 / 0.29 / 0.37 —
0.12 ≤ 0.32 ≤ 0.38 ✔; 0.21 ≤ 0.51 ≤ 0.67 ✔; 0.29 ≤ 0.65 ≤ 0.95 ✔; 0.37 ≤ 0.75 ≤ 1.20 ✔

**local_transmission** (these are not powers of a common base because c_k varies with k, so each horizon is computed separately; ∏(1−p_i) is evaluated as exp(−Σ[p_i + p_i²/2 + p_i³/3 + …]), the higher-order terms carried explicitly):

| horizon | unrounded p_i (same order) | Σ p_i | −ln∏ | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|---|
| +1 | .011907 .013041 .006929 .002919 .003513 .002009 .000713 .000480 .000666 .000402 | 0.042579 | 0.042773 | 0.958128 | 0.041872 | **0.04** |
| +2 | .038082 .040203 .021509 .010098 .011218 .006455 .002496 .001666 .002151 .001301 | 0.135179 | 0.137132 | 0.871854 | 0.128146 | **0.13** |
| +3 | .070645 .075449 .040123 .019433 .021347 .012852 .004862 .003372 .004306 .002606 | 0.254995 | 0.261976 | 0.769530 | 0.230470 | **0.23** |
| +4 | .106850 .113409 .060795 .031514 .033299 .020038 .007980 .005417 .006750 .004089 | 0.390141 | 0.406536 | 0.665953 | 0.334047 | **0.33** |

Worked example for +4: Σp = 0.390141, Σp²/2 = 0.015317, Σp³/3 = 0.000993, Σp⁴/4 = 0.000078, Σp⁵/5 = 0.0000067, Σp⁶/6 = 0.0000006 → −ln∏ = 0.406536 → ∏ = e^(−0.406536) = 0.665953 → ANY = 0.334047.

**Declared rounding artefact.** Aggregating the *rounded* 2-dp values would instead give ≈0.10 / 0.16 / 0.25 / 0.34 for `local_transmission`, because `0.01` in the CSV is a **reporting floor** meaning "≤0.01 and not zero", not a literal 1%. Those figures should be read as upper bounds on the early horizons; the reported 0.04 / 0.13 / 0.23 / 0.33 are the central view. The same effect on `imported_case` is ≤0.03 and is immaterial.

Bounds check against the reported CSV values: Σ = 0.10 / 0.17 / 0.28 / 0.40; max = 0.01 / 0.04 / 0.08 / 0.11 —
0.01 ≤ 0.04 ≤ 0.10 ✔; 0.04 ≤ 0.13 ≤ 0.17 ✔; 0.08 ≤ 0.23 ≤ 0.28 ✔; 0.11 ≤ 0.33 ≤ 0.40 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.04 ≤ 0.32; 0.13 ≤ 0.51; 0.23 ≤ 0.65; 0.33 ≤ 0.75 ✔

---

## 6. Leading indicators to watch (would trigger a re-issue)

1. **Whether Dungu produces a second case, and whether any case appears in Aba or Doruma.** Dungu is one post-mortem confirmation in a zone INSP explicitly says borders South Sudan. A second Dungu case, or the first confirmation in Aba or Doruma, would push λ_South Sudan toward 0.10; 42 days of silence from 18 September (30 October) would take it back down. This is the highest-value single datum on the sheet.
2. **How much of WHO's 13 September invasion-risk list is realized.** Dungu was 5th of 20 and fell within five days. The remaining names map onto specific frontiers — **Kamango** (Uganda), **Rutshuru, Nyiragongo, Karisimbi, Kirotshe, Rwanguba, Kibirizi** (Rwanda), **Poko** (Bas-Uélé/CAR), **Biringi, Nyarambe, Angumu, Jiba** (Ituri/Uganda–South Sudan). Any confirmation among them moves the corresponding λ immediately.
3. **Whether Mutwanga/Kasindi keeps confirming, and whether the Butembo-axis crossings get security cover.** The Kasindi crossing zone has confirmed for three consecutive weeks (2 → 6 → 8 cases), while INSP reports for four straight days that point-of-control providers are threatened and receive no support from security agents on that axis. A fourth week of Mutwanga cases, or any confirmed case at the Kasindi point of entry itself, would move λ_Uganda toward 0.12.
4. **Whether the national downturn is confirmed by WHO report 19.** INSP's daily rate fell 20.8% and WHO measures −6.1% over 21 days. If report 19 confirms a second consecutive national decline **and** North Kivu's +76.1% reverses, the whole sheet should fall; if North Kivu keeps setting records, it should rise.
5. **Whether Sud Ubangi's contact ring really closed.** Follow-up jumped from a value carried unchanged at 41.0% for four days to 73.5% and then 100% (42/42) — and the province then transmitted no alert data at all on 19 September. If the 100% proves to be an artefact of a re-set denominator, or a second Bulu case appears, λ_RoC moves toward 0.04 and λ_CAR toward 0.05. Forty-two days of silence from 10 September (22 October) would take both down.
6. **Whether Bas Uélé's Viadana episode extends.** Two cases on 15 September in a zone WHO had just declared clean, with never-seen contacts outstanding at day 35 (Buta) and day 23 (Ganga) and impassable roads. A fourth Bas Uélé zone, or any case in Ango/Bili/Bondo/Poko on the CAR side, would raise λ_CAR immediately.
7. **Whether the restored point-of-entry network holds.** 100% strategic-point functionality on 16–19 September with completeness at 96.2% and 265,000–292,000 travellers a day is the single biggest countervailing fact of the round. Loss of that, or a spread of the Butembo-axis security vacuum, would remove the dampener.
8. **Whether the isolation/transfer gap closes.** Only 50.8% of validated suspected cases were transferred on 18 September and 48.4% on 16 September, with North Kivu's dedicated capacity at 95.6% on the anchor day. Infectious people not in isolation near a border is the direct mechanism for both events.
9. **Whether Kisangani's Tshopo rebound continues.** +39.3% in a week, Makiso-Kisangani confirming on the anchor day, a hospital closure under consideration and 30.6% front-line vaccination coverage. Tshopo is the gateway to the Fluvial Corridor and hence to RoC and CAR.
10. **WHO's next weekly and any re-issue of the Rapid Risk Assessment.** Report 18 (data as of 13 September) is six days behind the anchor, and the **13 September priority re-categorisation** is the first country-level re-ranking since 7 June. A further re-tiering — or the addition of RoC to the "particularly high risk of importation" named list, still dated 16 August — would move several neighbours at once.

---

## 7. Key uncertainties and structural priors (labelled)

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie, the Northern (Mombasa) Corridor and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography. What *is* evidenced is that **Dungu borders South Sudan** (INSP, 18 September) and that **Sud-Ubangi borders CAR and RoC** (WHO report 18) — both of which were structural priors last round and are now sourced statements — plus the WHO-named corridors, the trucking-route importation, the Kasindi/Kasenyi/Mahagi/PK10 alert and body movements, Africa CDC's Ubangi River corridor, and the measured per-day traveller volumes.
- *Where Ganga, Buta, Viadana and Bulu sit relative to the CAR frontier.* The repo evidences only that the first three are Bas Uélé health zones of 11, that Bulu is one of Sud Ubangi's 16, and that both provinces adjoin CAR. That the affected zones are some distance from the frontier rather than on it is static geography — the main reason λ_CAR is 0.038 rather than 0.06 despite two frontier provinces being affected. **Dungu is the exception: INSP states the zone itself borders South Sudan**, which is why λ_South Sudan moved much more than λ_CAR.
- *Where Lubero, Kayna, Biena and Manguredjipa sit relative to the Rwanda frontier.* Evidenced only as North Kivu health zones on the WHO-named Butembo–Beni–Goma corridor. WHO's invasion-risk naming of Rutshuru/Nyiragongo/Karisimbi/Kirotshe/Rwanguba now supplies direct evidence for the southward direction, but the *distance* from those zones to the border remains a prior.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; anchored qualitatively on the Uganda (5 local cases, six secondary cases detected during follow-up) versus France/Germany (none) contrast, on WHO's 13 September reiteration that ERVEBO must not be used programmatically for BDBV, and on a BDBV serial interval inferred from the repo's 21-day contact-follow-up and 42-day rules.
- *Relative national detection/response capacity.* That Rwanda, Kenya and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities plus a structural prior; the repo gives country-level priority tiers and the 55% → 61% average readiness score, not country-by-country scores.
- *Effect of Uganda's border posture.* The repo's record for the 27 May closure of official DRC crossings has **no source newer than 19 July 2026 — 62 days before the anchor**. I assume the closure and PoE screening persist through the window; relaxation would push λ_Uganda up.

**Uncertainties:**
- **The two authoritative sources disagree in magnitude on North Kivu.** INSP's weekly cumulative growth halved (+26.9% → +10.5%) while WHO's 21-day measure accelerated (+47.4% → +76.1%). The windows overlap differently; I priced the frontier hazard as high-but-no-longer-accelerating, which is a judgement, not a measurement.
- **Dungu is one post-mortem-confirmed community death.** λ_South Sudan rose 17% on a single case. The reasons I made the move anyway are that the case is in a zone INSP explicitly identifies as bordering South Sudan, that INSP simultaneously elevated cross-border surveillance with South Sudan to a standing key message, and that WHO's own model had ranked the zone fifth most likely to be invaded within two weeks. If Dungu stays at one case, the rise was too large.
- **Sud Ubangi's 100% contact follow-up may be an artefact.** The province's rate sat unchanged at 41.0% (16/39) for four consecutive days — which INSP's own data-quality record says "suggests the figure is being repeated rather than re-measured" — before jumping to 73.5% (36/49) and 100% (42/42) as the denominator changed. I treated the closure as real (hence the small CAR/RoC rises rather than large ones), but the province transmitted **no alert data at all on 19 September**, so its picture is only partly visible.
- **The national contact-follow-up indicator is not trustworthy.** INSP itself warns the denominator moved 35,158 → 32,094 → 29,873 → 31,902 → 30,541 → 32,958 across 14–19 September and that published rates "do not reconcile between consecutive reports"; the anchor-day rate of 79.9% (down from 87.8%) partly reflects Ituri's denominator jumping from 14,861 to 17,365. I used follow-up qualitatively only.
- **Detection, not arrival, defines the event.** The Sud Ubangi case travelled on 10 July and was confirmed on 10 September — a 62-day gap — and a Maniema post-mortem was reported positive in error on 5 September and then refuted. Both truncate all `imported_case` probabilities and, more strongly, all `local_transmission` probabilities.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 12.9-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so it may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival. The same logic applies to the AFC/M23 restrictions and to the unguarded Butembo-axis crossings.
- **The countervailing evidence improved again this round.** All strategic points of entry and control functional with completeness at 96.2%, community alert notification in North Kivu recovering to 67%, North Kivu bed pressure easing from over-saturation, Bas-Uélé follow-up at 91.5%, pre-triage units installed at Rubi Lisanga and Mobenge, and the first national downturn of the outbreak. Those are the reasons several λs moved less than the frontier data alone would suggest.
- **No usable BDBV vaccine.** Any neighbour with an importation must rely on classic containment — which is why `local_transmission` is not pushed to a negligible fraction of `imported_case` at +3/+4. First Oxford Phase 1 results are expected end-September, inside the forecast window, but a Phase 1 readout changes nothing operationally within four weeks.
- **Correlated risk makes the independence assumption optimistic.** The three most likely correlated scenarios are a **North Kivu** one (Uganda and Rwanda together), a **Fluvial Corridor** one (Republic of the Congo and CAR together) and a **Haut-Uélé/Uele** one (South Sudan and, via Poko, CAR).
- **Eighteen weeks of zero importations remains the strongest single argument against all of these numbers.** 0 events in ≈164.6 country-weeks is real evidence that the regional barrier is holding better than corridor-based reasoning suggests. It is the main reason the nine non-Uganda neighbours stay at or below 0.30 at +4 despite WHO's "particularly high risk" language for three of them, a formal regional risk level of **high**, a province at its highest-ever incidence and a South Sudan-border health zone falling inside the anchor week.
- **Interior values by design.** No probability is 0.00 or 1.00. Both extremes of the sheet (the 0.01 floor and 0.75) carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 8. Self-check performed

- All 88 probabilities ∈ [0,1], 2 dp. ✔
- Non-decreasing across +1 → +4 for all 11 `neighbour_country` values × 2 events. ✔
- `local_transmission ≤ imported_case` at every neighbour × horizon (equality only where both sit on the 0.01 reporting floor — Angola at every horizon, and Tanzania / Kenya / Zambia at the early horizons — flagged in §5). ✔
- `ANY_NEIGHBOUR`: max_i p_i ≤ ANY ≤ Σ_i p_i for both events at all four horizons, checked against the reported CSV values (tables in §5). ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- Row count: 10 neighbours × 2 events × 4 horizons = 80, plus 8 aggregate rows = **88 data rows** + header. 8 rows per neighbour. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`, identical to `forecasts/spread/2026-09-15.csv`. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France and Germany absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `days_from_anchor` = 8/15/22/29 from anchor 2026-09-19 (a Saturday); horizon dates are Sundays verified against the WHO AFRO weekly cadence (report 16 = 08-30, 17 = 09-06, **18 = 09-13**) and the Uganda dashboard weekday (2026-07-28 = Tuesday, re-scraped "56 days" later on Tuesday 2026-09-22). 2026-09-20 is excluded because it falls before forecast_date. ✔
- Anchor reconciled three ways: CSV 09-18 row (7,614/3,676) + N°128's 58 new cases and 23 new deaths = **7,672 / 3,699** ✔; WHO report 18's 7,258 / 3,510 as of 13 September = the CSV row for 2026-09-13 exactly ✔; province records sum to 7,670 ≈ 7,672 ✔. The more authoritative source (WHO/INSP over Africa CDC aggregation) was used throughout. ✔
- Every epidemiological figure cited above traces to a file listed in §1; no internet, no code execution, all arithmetic done by hand and shown. ✔
