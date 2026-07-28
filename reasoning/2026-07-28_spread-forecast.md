# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-07-28 (Tuesday; taken from run context — no clock available)
**anchor:** 2026-07-25 — DRC national cumulative **3,200 laboratory-confirmed cases and 1,405 confirmed deaths** (CFR 43.9%), INSP SitRep N°72
**source_countries:** `DRC;Uganda`
**output:** `forecasts/spread/2026-07-28.csv` (80 data rows = 9 neighbours × 2 events × 4 horizons + 8 `ANY_NEIGHBOUR` rows)

This file forecasts **spillover risk to neighbours only**. It contains no forecast for DRC or Uganda themselves, and neither ever appears as a `neighbour_country`.

---

## 1. Sources actually read (repository only, no internet)

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths, 2026-05-14 → **2026-07-25** (last rows: 2,344 on 07-18; 2,473 on 07-20; 2,536 on 07-21; 2,905 on 07-22; 2,973 on 07-23; 3,075 on 07-24; **3,200 / 1,405 on 07-25**) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Confirms latest INSP date 2026-07-25, value 3,200 cases / 1,405 deaths; SitRep N°72 (`insp.cd/sitrep-n072-mvb_25-07-2026/`) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily series 2026-05-15 → 2026-07-21; cumulative **20** confirmed; **last new case 2026-06-21**, zeros every day thereafter |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot as of 2026-07-21: 20 confirmed, 2 deaths, **15 imported / 5 local**, 0 active contacts, 831 contacts completed 21-day follow-up, 5,465 travellers screened, 2,105 inbound / 1,714 outbound travellers |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of "Tuesday, 21 July 2026" (fixes weekday alignment) |
| `data/spread-summaries/spread_summary.json` | Per-location records: DRC country entry (5 provinces, 48/140 affected health zones on 23–25 July), Uganda country entry (status **silent**), and health-zone entries for **Aru, Ariwara, Mahagi, Tchomia, Boga, Goma**, provinces **Haut-Uélé, Tshopo, North Kivu, South Kivu** |
| `data/context-summaries/context_summary.json` | `population_mobility` (Ituri, to 26 July), `risk_assessment` entries: PHEIC 16 May (low global / **high regional**), Africa CDC PHECS 18 May, WHO risk tiering (very high national DRC, **high for land-border countries**), WHO **regional priority framework** (to 19 July), `risk_assessment` for South Sudan (to 19 July) and Kenya (12 July), Uganda readiness entry (to 19 July) |
| `data/npi-summaries/npi_summary.json` | Uganda's temporary closure of official DRC border crossings (27 May, still in force 19 July); WHO/Africa CDC border-health guidance and PoE screening (to 19 July); 18 countries with travel measures (10 non-African, 8 African) as of 14–17 July; Canada/US/Bahrain/Jordan/Rwanda restrictions on travellers from DRC/Uganda/South Sudan |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine**; WHO PARTNERS therapeutic trial (MBP134 + remdesivir) launched 2 July, still the only BDBV-specific product pathway; ETC/lab build-out is inside DRC and Uganda only |
| `data/context-summaries/screened_reports.json` | Newest report dates: INSP daily to **2026-07-25** (N°72), Africa CDC brief **2026-07-21**, WHO AFRO **2026-07-19** |
| `forecasts/numbers/2026-07-28.csv` (companion) | Cross-check of anchor (2026-07-25) and horizon dates (Aug 2/9/16/23) |

**Prior companion reasoning file:** none exists (`reasoning/` was empty before this run), so there is no prior spread forecast to update. This is a first issue.

---

## 2. Frame

**Weekly reporting week-ending.** WHO AFRO situation reports in `screened_reports.json` are dated 2026-05-24, 05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, **07-19** — a strict 7-day cadence. The Uganda metadata pins 2026-07-21 = Tuesday, so 2026-07-19 = **Sunday**. Week-endings are Sundays, as expected for this outbreak.

| horizon | horizon_date (Sunday) | days_from_anchor (2026-07-25) |
|---|---|---|
| +1 | 2026-08-02 | 8 |
| +2 | 2026-08-09 | 15 |
| +3 | 2026-08-16 | 22 |
| +4 | 2026-08-23 | 29 |

**Affected (source) countries.** DRC — active, last confirmed cases 2026-07-25, 48/140 health zones in five provinces (Ituri, North Kivu, South Kivu, Haut-Uélé, Tshopo). Uganda — recorded as **silent**: 20 confirmed cases, last case 2026-06-21, all 831/836 contacts completed 21-day follow-up, 42-day countdown started **16 July 2026** after the last patient's second negative test and discharge (so the earliest end-of-outbreak declaration falls after this forecast window). Uganda is retained as a *source* country per the task definition, but its contribution to the export hazard is now small; DRC dominates.

**Neighbour set (union of DRC's and Uganda's land-border neighbours, minus DRC and Uganda) — 9 countries:**
Republic of the Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya.

**Exclusions.** `spread_summary.json` carries country-level records for **France** (imported case 2026-06-24, no secondary transmission) and **Germany** (US humanitarian worker medically evacuated to Frankfurt University Hospital, 12 July). Both are isolated imported/medevac cases with no border adjacency → excluded from the neighbour set as instructed. They are used only as evidence that international exportation is realized and that rapid isolation prevented onward spread. Ethiopia appears in WHO's Priority 2 list but shares no land border with DRC or Uganda → excluded.

---

## 3. Evidence that drives the hazard (all traced)

**Source-side pressure is rising, not falling.**
- Confirmed cases: 1,926 (11 July) → 2,344 (18 July) → 3,200 (25 July). Two-week ratio 3,200 / 1,926 = **×1.66**. Daily new confirmations on 20–25 July: 50, 63, 97, 68, 102, 125. INSP attributes part of the 22 July jump (+369) to integration of harmonised Ituri/North Kivu provincial databases rather than 24-hour notifications — so the true weekly increment is somewhat below 856, but the trend is clearly upward.
- Geographic expansion continued through the anchor week: Rungu (Haut-Uélé) newly affected 23 July → 48/140 health zones, 47 in active transmission.

**Transmission has reached the international borders — this is the single most important change since mid-July.**
- **Mahagi** (Ituri, *on* the Uganda border): first case 15 July; 3 confirmed cases / 1 death by **25 July**. INSP: "widens the transmission area and reinforces the risk of cross-border propagation."
- **Ariwara** (Ituri): first case 11 July, 7 confirmed cases, last case 20 July. WHO (12 July): its confirmation "represents a further northward expansion of the outbreak **towards the borders with South Sudan and Uganda**, increasing the potential for cross-border spread through frequent population movement and trade."
- **Aru** (Ituri, border with **Uganda and South Sudan**, PoEs Ofoo, Odhumoni, Ombayi, Sans Plainte, Vis-à-vis, Kengezi-Base): silent for six weeks after 4 June, then **resumed** with a new case on 17 July (4 cases / 1 death).
- **Tchomia** (Lake Albert, Uganda border): active, last case 23 July; a diagnostic laboratory was installed and launched at **Kasenyi (Tchomia)** on 23 July and inaugurated 24 July under DRC–Uganda cross-border coordination.
- **Boga** (Ituri, Uganda border): active, last case 21 July.
- Africa CDC (15–17 and 21 July) repeatedly lists "active border-area transmission in the health zones adjacent to Uganda — **Mahagi, Aru and Ariwara**" among operational risks.

**Northward expansion into Haut-Uélé points at South Sudan.**
- Haut-Uélé: 38 confirmed cases / 20 deaths as of 25 July across 5/13 health zones (Wamba, Boma Mangbetu, Pawa, Isiro, Rungu). The province began as pure importation from Nia-Nia/PK 51 (Ituri) but Africa CDC (21 July) reports "**new transmission in Isiro**" — i.e. the province is no longer only an importation sink. Ebola diagnostic testing was installed in the province on 21 July.
- INSP records that **Aba and Doruma** health zones (Haut-Uélé, on the South Sudan frontier) "remained only in alert mode, without confirmed cases" — the closest thing to a leading indicator for South Sudan available in this repo.

**Realized importation precedent (the empirical base rate).**
- Uganda: **15 imported** confirmed cases and 5 local (dashboard, 2026-07-21). Pathways documented: care-seeking travel from Bunia/Ituri, a driver who transported the index case, Congolese nationals travelling for care, health workers at the private Kampala facility, and — most recently — a **truck driver on the DRC–Uganda international route** (symptoms 15 June, entered Uganda 19 June, isolated 20 June). Importation into Uganda clustered over ~11 May – 19 June and then **stopped for five weeks**.
- France: 1 imported case, **no secondary transmission**. Germany: 1 medevac. WHO (12 and 19 July): the absence of secondary transmission in France "demonstrates the effectiveness of rapid public health measures but also underscores the continued risk of international spread through travel."
- **Zero** confirmed importations into any of the nine neighbours over the ~10.5 weeks 14 May → 25 July, despite continuous intense transmission in Ituri. This is the strongest single argument for keeping all nine probabilities low.

**Mobility and porosity (amplifiers).**
- INSP repeats in every report published 21–26 July that "population movements, insecurity, artisanal mining activities and **cross-border exchanges with Uganda and South Sudan** continue to favour transmission."
- WHO: porous borders, informal crossings, major transit routes and pilgrimage corridors, movement of symptomatic individuals across health zones and international borders; cross-border population-mobility mapping under way with IOM.
- Africa CDC records interception of a **dead body travelling from Uganda into DRC at the Kasindi PoE (Beni)** on 3–4 July — evidence that bodies/persons move across this border in both directions.
- DRC–Uganda cross-border coordination is intensifying (Aru meeting 8–14 June with a visit to Ofoo/Vurra PoEs; DRC Minister and incident manager received by Uganda's President on 22 July; Kasenyi lab 23–24 July).

**Countervailing measures (dampeners).**
- Uganda closed official crossings with DRC on **27 May**; still in force 19 July; WHO notes this may displace movement to **informal** crossings (a partial dampener that also degrades detection).
- 18 countries maintain travel measures as of 14–17 July (10 non-African, 8 African with border screening/transport controls/movement restrictions); **Rwanda** is named among countries restricting travellers who had been in DRC/Uganda/South Sudan.
- WHO/Africa CDC explicitly advise **against** border closures and recommend keeping borders open with strengthened PoE screening, referral, traveller sensitisation and contact follow-up around Mahagi/Aru/Ariwara.
- Regional preparedness: average readiness score **58%** among Priority 1 and 2 countries (unchanged 21 June → 19 July); 30/47 Member States (64%) have updated readiness assessments; **all ten** Priority 1–2 countries have shared contingency plans (28 June). Regional deployments ongoing in **Burundi, CAR and DRC** (19 July); earlier in **South Sudan** and **Kenya**. **South Sudan, Angola and Tanzania** completed repeat readiness assessments with significant improvement (19 July). South Sudan: tabletop exercise 13 June, two treatment units assessed, ToT for 80+ frontline workers in Juba. Kenya: isolation units and preparedness facilities assessed, SOPs finalised for a potential importation event (12 July).
- **No licensed BDBV vaccine exists** (only the PARTNERS therapeutic trial inside DRC). A neighbour cannot ring-vaccinate around an importation; this raises the *consequence* of an importation and modestly raises P(local | imported), but does not change P(imported).

**Authoritative overall risk levels (used as the calibration ceiling/floor).**
- PHEIC declared 16 May (INSP dates it 17 May): risk **low globally, high regionally**. Africa CDC PHECS 18 May.
- WHO: national risk in DRC **very high**; risk for **countries sharing land borders with the affected countries: HIGH**; other African-region countries **low**; global **low**. Africa CDC (through 17 July): "very high in the affected provinces and **high for cross-border spread**."
- WHO regional priority tiers (unchanged 7 June → 19 July): **1A** DRC, Uganda; **1B South Sudan, Burundi, Rwanda**; **2** Angola, CAR, Republic of the Congo, Ethiopia, Kenya, Tanzania, Zambia; **3** all others. These tiers are the main in-repo authority for ranking the nine neighbours.

---

## 4. Method: weekly hazard → cumulative probability (arithmetic by hand)

For each neighbour I set a **constant weekly hazard** λ of a detected imported BDBV case and accumulated it:
P(by +k) = 1 − (1 − λ)^k, then rounded to 2 dp and hand-smoothed to keep monotonicity at 2 dp.

Calibration of the λ scale from evidence, not memory:
- Empirically, detected land importations = 1 country (Uganda) in 10.5 weeks, and none in the last 5 weeks. Across nine neighbours that is a *very* low realized per-country weekly rate (<0.01).
- Against that, the source epidemic is ~1.7× larger than two weeks ago and, for the first time, is transmitting **inside** border health zones facing Uganda and South Sudan, with Haut-Uélé pushing towards the South Sudan frontier. WHO calls land-border-country risk "high".
- I therefore set λ for the most exposed neighbour (South Sudan) at ~0.05/week and scale the rest down by tier and by distance from active transmission, ending at ~0.005/week for the farthest.

For `local_transmission` I used P(local by +k) = P(imported by +k) × c_k, where c_k is the probability that an importation is followed by a **detected onward generation within the same window**. c_k rises with horizon because an extra serial interval (~1.5–3 weeks for BDBV onset-to-onset plus confirmation) must fit inside the window: c_1 ≈ 0.10, c_2 ≈ 0.20, c_3 ≈ 0.28, c_4 ≈ 0.33, adjusted up for weak-detection neighbours (CAR, South Sudan) and down for neighbours with assessed isolation capacity (Kenya, Rwanda). The anchor for c is the observed contrast: Uganda's importations did produce 5 local cases (c high in a weak-IPC private-clinic setting), whereas France and Germany produced none.

### Per-neighbour assessment and numbers

**1. South Sudan — highest (λ ≈ 0.050/wk → 0.05 / 0.10 / 0.14 / 0.18).**
Direct land border with the two DRC areas where the outbreak is currently expanding: Ituri's northern border zones (**Aru** — border with both Uganda and South Sudan, case resumed 17 July; **Ariwara** — WHO explicitly names the South Sudan border, 7 cases to 20 July) and **Haut-Uélé** (38 cases, autochthonous transmission in Isiro; **Aba and Doruma on the South Sudan frontier in alert mode**). INSP names South Sudan in every report to 26 July as a cross-border risk factor. WHO Priority **1B**. Third-country travel restrictions already bracket South Sudan with DRC and Uganda. Dampeners: tabletop exercise (13 June), two treatment units assessed, ToT for 80+ workers in Juba, regional deployment commenced there first, repeat readiness assessment "significantly improved" (19 July) — these raise the chance an importation is *detected quickly* (which for this event definition cuts both ways) but do not much reduce arrival. Local transmission 0.01/0.02/0.04/0.06 (c ≈ 0.10/0.20/0.29/0.33; weak peripheral IPC in Western/Central Equatoria offsets the improved Juba capacity).

**2. Rwanda — second (λ ≈ 0.021/wk → 0.02 / 0.04 / 0.06 / 0.08).**
Land border with North Kivu (**Goma**: 1 case, last 25 May, episode now recorded **ended** at >42 days) and South Kivu (episode **ended**, last case 26 May, 42-day mark passed 7 July). So the DRC districts immediately across the Rwandan border currently have **no active transmission** — a strong dampener. Offsetting: North Kivu remains active with cases to 24–25 July in Beni, Butembo, Katwa, Kyondo, Musienene, and Goma is the funnel through which Butembo/Beni traffic reaches Rwanda; WHO earlier flagged spread "into major transport and commercial hubs including Goma". WHO Priority **1B**; Rwanda additionally maintains entry restrictions on travellers from DRC/Uganda/South Sudan (a genuine dampener). Local transmission 0.01/0.01/0.02/0.02 (low c: Rwanda is a Priority 1B country with a completed contingency plan).

**3. Kenya — third (λ ≈ 0.016/wk → 0.02 / 0.03 / 0.05 / 0.06).**
No land border with DRC; borders Uganda (currently **silent**, day ~18 of its 42-day countdown at +1) and South Sudan. Exposure is therefore second-order but through the highest-volume corridors in the region: the documented **truck-driver importation on the DRC–Uganda international route** shows long-haul trucking is a realized pathway, and the France/Germany cases show air exportation happens. WHO judged Kenya important enough to send a preparedness deployment and to assess designated isolation units and finalise SOPs "for a potential importation event" (12 July) — evidence WHO treats Kenya as a plausible destination. WHO Priority **2**. Local transmission 0.01/0.01/0.01/0.02 (lowest c of the higher-risk group, given assessed isolation units and SOPs).

**4. Burundi — (λ ≈ 0.013/wk → 0.01 / 0.03 / 0.04 / 0.05).**
Land border only with South Kivu, where the episode has **ended** (last case 26 May; 42 days passed 7 July; enhanced surveillance closed). That is the main reason Burundi sits below Rwanda despite sharing Priority **1B** status. Offsetting: WHO regional preparedness deployment to Burundi is **ongoing as of 19 July** (an indicator that WHO still ranks Burundi high), and the Uvira–Bujumbura axis is a dense corridor (structural, see §7). Local transmission 0.01/0.01/0.01/0.02.

**5. Central African Republic — (λ ≈ 0.010/wk → 0.01 / 0.02 / 0.03 / 0.04).**
Land border with DRC's Bas-Uélé / Nord-Ubangi, i.e. **immediately west of Haut-Uélé**, the province with the newest and fastest extension (Wamba → Pawa → Boma Mangbetu → Isiro → Rungu, 25 June → 23 July). WHO Priority **2**, but with a regional preparedness deployment **ongoing as of 19 July** — the only Priority 2 country besides DRC's direct neighbours receiving one in that report. Weak health system and insecurity raise both undetected-arrival and onward-transmission risk. Local transmission 0.01/0.01/0.01/0.02 (higher c than Kenya/Rwanda for the same reason).

**6. Republic of the Congo — (λ ≈ 0.008/wk → 0.01 / 0.01 / 0.02 / 0.03).**
Pathway is the Congo River corridor: the outbreak reached **Kisangani (Tshopo)** — Makiso-Kisangani, Lubunga, Mangobo, 4 confirmed cases, last 11 July, all *imported* from Nia-Nia/PK 51 with **no autochthonous Kisangani transmission reported**. Kisangani is the head of navigation to Kinshasa and thence Brazzaville. Two steps are required (Kisangani → Kinshasa → Brazzaville) and barge transit is slow, so a 4-week window is tight; Kinshasa itself has reported no cases. A high-level roundtable was co-hosted in **Brazzaville** (WHO AFRO/AfDB/UK), and RoC is WHO Priority **2**. Local transmission flat at 0.01.

**7. Tanzania — (λ ≈ 0.008/wk → 0.01 / 0.02 / 0.02 / 0.03).**
Borders DRC across Lake Tanganyika (far from all five affected provinces) plus Uganda, Rwanda and Burundi; large regional transport hub. WHO Priority **2**, and one of the three high-priority countries that **completed a repeat readiness assessment with significant improvement** (19 July) — a dampener on the detection/response side. Local transmission flat at 0.01.

**8. Zambia — (λ ≈ 0.006/wk → 0.01 / 0.01 / 0.02 / 0.02).**
Border with DRC's Haut-Katanga/Lualaba, ~1,500–2,000 km from Ituri, with **no confirmed case in any Katanga-region province** in the repo's spread records. The mining/trucking corridor (Kasumbalesa) is the only mechanism; the shared mining-labour circuit with the Ituri artisanal sites that INSP repeatedly flags is a real but indirect link. WHO Priority **2**. Local transmission flat at 0.01.

**9. Angola — lowest (λ ≈ 0.005/wk → 0.01 / 0.01 / 0.01 / 0.02).**
Border with DRC's Kongo Central/Kwango/Lunda provinces — none affected; greatest distance from active transmission of the nine. WHO Priority **2** and one of the three countries with a **completed repeat readiness assessment showing significant improvement** (19 July). Local transmission flat at 0.01.

---

## 5. `ANY_NEIGHBOUR` aggregate

**Assumption stated:** approximate independence across neighbours, i.e. ANY = 1 − ∏(1 − p_i) over the nine neighbours. This is only approximate — a regional surge (further expansion of the Ituri/Haut-Uélé border foci, or renewed importation into Uganda) would raise several p_i together, so the true joint probability of "≥1 neighbour" is somewhat **below** the independent product for the same marginals. The independent value is retained as instructed and as a mild upper bound.

**imported_case (computed from the reported 2-dp values, so it is reproducible from the CSV):**

| horizon | p_i (SS, RW, KE, BI, CF, CG, TZ, ZM, AO) | Σ p_i | ∏(1−p_i) | ANY = 1−∏ | reported |
|---|---|---|---|---|---|
| +1 | .05 .02 .02 .01 .01 .01 .01 .01 .01 | 0.15 | 0.8590 | 0.1410 | **0.14** |
| +2 | .10 .04 .03 .03 .02 .01 .02 .01 .01 | 0.27 | 0.7576 | 0.2424 | **0.24** |
| +3 | .14 .06 .05 .04 .03 .02 .02 .02 .01 | 0.39 | 0.6664 | 0.3336 | **0.33** |
| +4 | .18 .08 .06 .05 .04 .03 .03 .02 .02 | 0.51 | 0.5844 | 0.4156 | **0.42** |

Bounds check: max p_i ≤ ANY ≤ Σ p_i at every horizon (0.05 ≤ 0.14 ≤ 0.15; 0.10 ≤ 0.24 ≤ 0.27; 0.14 ≤ 0.33 ≤ 0.39; 0.18 ≤ 0.42 ≤ 0.51). ✔

**local_transmission:**

| horizon | p_i | Σ p_i | ∏(1−p_i) | ANY | reported |
|---|---|---|---|---|---|
| +1 | nine × .01 | 0.09 | 0.99⁹ = 0.9135 | 0.0865 | **0.09** |
| +2 | .02 + eight × .01 | 0.10 | 0.98·0.99⁸ = 0.9043 | 0.0957 | **0.10** |
| +3 | .04 .02 + seven × .01 | 0.13 | 0.96·0.98·0.99⁷ = 0.8769 | 0.1231 | **0.12** |
| +4 | .06 .02 .02 .02 .02 .01 .01 .01 .01 | 0.18 | 0.94·0.98⁴·0.99⁴ = 0.8329 | 0.1671 | **0.17** |

Bounds check: 0.01 ≤ 0.09 ≤ 0.09; 0.02 ≤ 0.10 ≤ 0.10; 0.04 ≤ 0.12 ≤ 0.13; 0.06 ≤ 0.17 ≤ 0.18. ✔ Also ANY(local) ≤ ANY(imported) at every horizon.

**Known rounding artefact (declared):** `0.01` is a **reporting floor** meaning "≤0.01, and not zero", not a literal 1%. Because six to eight of the nine neighbours sit on that floor at +1/+2 for `local_transmission`, mechanically aggregating the floored values inflates the early `ANY_NEIGHBOUR` local rows. Using my unrounded per-country inputs (South Sudan 0.005/0.020/0.040/0.060; Rwanda 0.002/0.008/0.018/0.024; Kenya 0.002/0.006/0.013/0.019; Burundi 0.002/0.006/0.011/0.017; CAR 0.001/0.004/0.010/0.016; RoC 0.001/0.002/0.006/0.010; Tanzania 0.001/0.003/0.006/0.010; Zambia 0.0005/0.002/0.005/0.007; Angola 0.0003/0.001/0.003/0.005) the aggregate would be ≈ **0.02 / 0.05 / 0.11 / 0.16**. The +3 and +4 rows are essentially unaffected; treat the +1 and +2 local `ANY_NEIGHBOUR` rows (0.09, 0.10) as upper bounds and the ≈0.02/0.05 figures as the central view. The same effect on the `imported_case` aggregate is ≤0.01 and is ignored.

---

## 6. Leading indicators to watch (would trigger a re-issue)

1. **Aba / Doruma (Haut-Uélé)** moving from "alert mode" to a confirmed case — the most direct precursor for South Sudan; would roughly double South Sudan's λ.
2. Case counts in **Mahagi, Aru, Ariwara, Tchomia, Boga** (Uganda/South Sudan border zones). Mahagi went 1 → 3 cases on 24–25 July; sustained growth there, or a case with a documented cross-border exposure, is the key signal.
3. Any **new imported case in Uganda**, which would break the 42-day countdown (started 16 July) and re-open the Uganda → Kenya/Rwanda/Tanzania/South Sudan chain. Watch the Uganda dashboard's `imported_cases` field (15 at 2026-07-21) and the Bwera/Arua mobile labs.
4. **PoE alerts** at Ofoo/Vurra, Kasindi (Beni), Aru's six listed crossings, and the new Kasenyi (Tchomia) laboratory — alert volume is the earliest observable of cross-border exposure.
5. Whether **Isiro/Rungu** transmission continues (i.e. Haut-Uélé becomes a self-sustaining second epicentre rather than an importation sink), which lifts both South Sudan and CAR.
6. A confirmed case in **Kisangani** *not* epidemiologically attached to Nia-Nia (one of the 7 July Kisangani cases was already described as having "no geographic link outside Kisangani") — would sharply raise Republic of the Congo.
7. WHO's next weekly risk statement (next expected 2026-07-26 / 08-02): any move of a neighbour between Priority 2 and 1B, or a change to the "high" land-border risk level.
8. Reversal of Uganda's border closure, or new closures by other neighbours (would shift movement to informal crossings and degrade detection).

---

## 7. Key uncertainties and structural priors (labelled)

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie and the Northern (Mombasa) Corridor are high-volume crossings, and that Brazzaville–Kinshasa is a very dense pair, is treated as static border geography/structural prior. Only the *existence* of intense cross-border movement with Uganda and South Sudan, the trucking-route importation, the Kasindi body interception and the Kisangani river link are evidenced in the repo.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; c_k is a structural prior anchored qualitatively on the Uganda (onward transmission occurred) vs France/Germany (none) contrast.
- *Rwanda's and Kenya's stronger detection/response capacity* relative to CAR/South Sudan is inferred from WHO's readiness activities recorded in the repo (isolation-unit assessment, SOPs, contingency plans) plus a structural prior; the repo gives no country-by-country readiness scores, only the 58% Priority 1–2 average.

**Uncertainties:**
- **Detection, not arrival, defines the event.** In South Sudan, CAR or Zambia an importation could plausibly occur inside the window but be laboratory-confirmed after it (DRC's own index cluster ran ~6 weeks before confirmation, per the surveillance entry). This truncates all `imported_case` probabilities and especially all `local_transmission` probabilities.
- **Uganda's status is pivotal and unstable.** The whole neighbour set was seeded through Uganda once. Uganda is silent but not cleared, with WHO judging it at "high risk of re-introduction" on 12 and 19 July. If Uganda re-ignites, Kenya, Rwanda, Tanzania and South Sudan all move up together — the main correlated-risk scenario that makes the independence assumption in §5 optimistic.
- **Data artefacts on the source side.** The +369 jump on 22 July and the +97 on 22 July were partly database harmonisation, and 12,010 suspected cases were under investigation at the anchor; the true transmission trend (and hence export pressure) could be somewhat flatter or steeper than the confirmed-case curve suggests.
- **Border closure is double-edged.** Uganda's closure of official crossings (27 May, still in force) plausibly suppressed the observed 5-week gap in importations, but WHO repeatedly notes displacement to informal crossings — so the closure may be shifting importation from *detected* to *undetected*, which would depress `imported_case` probabilities while raising `local_transmission` conditional on arrival.
- **No BDBV vaccine.** Any neighbour with an importation must rely on classic containment; there is no ring-vaccination fallback (PARTNERS is a therapeutic trial confined to DRC). This is the main reason `local_transmission` is not pushed to a negligible fraction of `imported_case` at +3/+4.
- **Interior values by design.** No probability is 0.00 or 1.00; the extremes of the sheet (0.01, 0.42) both carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 8. Self-check performed

- All 80 probabilities ∈ [0,1], 2 dp. ✔
- Non-decreasing across +1 → +4 for all 10 `neighbour_country` values × 2 events. ✔
- `local_transmission ≤ imported_case` at every neighbour × horizon (equality only where both sit on the 0.01 reporting floor — flagged in §5). ✔
- `ANY_NEIGHBOUR`: max_i p_i ≤ ANY ≤ Σ_i p_i for both events at all four horizons (table in §5). ✔
- Row count: 9 neighbours × 2 events × 4 horizons = 72, plus 8 aggregate rows = 80 data rows + header. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. ✔
- DRC and Uganda appear only in `source_countries`, never as `neighbour_country`; France and Germany absent. ✔
- Every epidemiological figure cited above traces to a file listed in §1. ✔
