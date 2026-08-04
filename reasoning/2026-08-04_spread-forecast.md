# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-08-04 (Tuesday; from run context — no clock available)
**anchor:** 2026-08-02 — DRC national cumulative **3,802 laboratory-confirmed cases and 1,707 confirmed deaths** (CFR 44.9%), INSP SitRep N°080
**source_countries:** `DRC` — **changed this round** (Uganda's outbreak was declared over on 28 July 2026, see §2)
**output:** `forecasts/spread/2026-08-04.csv` (88 data rows = 10 neighbours × 2 events × 4 horizons + 8 `ANY_NEIGHBOUR` rows)

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

---

## 1. Sources actually read (repository only, no internet, no code execution)

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths 2026-05-14 → **2026-08-02**. Last rows: 3,200/1,405 (07-25), 3,262/1,437 (07-26), 3,360/1,487 (07-27), 3,605/1,587 (07-30), 3,674/1,621 (07-31), 3,748/1,657 (08-01), **3,802/1,707 (08-02)**; suspected under investigation 14,466 at anchor |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Confirms the anchor: INSP SitRep **N°080**, reporting day **2026-08-02**, 3,802 cases / 1,707 deaths (`insp.cd/sitrep-n080-mve-b_02-08-2026/`) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily series 2026-05-15 → **2026-07-28**; cumulative **20** confirmed; **last new case 2026-06-21**, zeros every day thereafter |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot 2026-07-21 and **2026-07-28** (identical): 20 confirmed, 2 deaths, **15 imported / 5 local**, 0 active contacts, 821 contacts completed 21-day follow-up of 831 listed, 2,482 persons tested, 5,465 travellers screened, 2,105 inbound / 1,714 outbound travellers |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of "**Tuesday, 28 July 2026**" (fixes weekday alignment: 2026-07-26 and 2026-08-02 are Sundays) |
| `data/spread-summaries/spread_summary.json` | Country records **DRC** (active, last case 02-08) and **Uganda** (**ended**, declared over 28 July 2026); province records Haut-Uélé, Tshopo, North Kivu, South Kivu, Ituri; border health-zone records **Mahagi, Aru, Ariwara, Tchomia, Boga**; newest zones **Wanie-Rukula** (Tshopo, 29-07), **Lubero** (North Kivu, 02-08), re-introductions **Kalunguta** (26-07, 31-07, 02-08) and **Vuhovi** (02-08); France and Germany country records |
| `data/context-summaries/context_summary.json` | WHO overall risk statement to **26 July 2026** (incl. named cross-border corridors); PHEIC 16 May (low global / high regional); Africa CDC PHECS 18 May; WHO **regional priority framework** and readiness scores to 19 July; **South Sudan** risk/readiness entry (to 26 July); **Kenya** readiness entry (12 July); **Bas-Uélé** preparedness mission (26 July); IPC readiness 38.0% (26 July); Haut-Uélé treatment capacity and Tshopo displaced-camp entries to 2 August |
| `data/npi-summaries/npi_summary.json` | Uganda's temporary closure of official DRC crossings (27 May, in force at 19 July) and Uganda's nationwide PoE screening / enhanced surveillance (26 July); DRC PoE/PoC screening series to **2 August 2026** (coverage by province, alerts, intercepted bodies); 18 countries with travel measures (14–17 July); Rwanda/Canada/US/Bahrain/Jordan entry restrictions on travellers from DRC/Uganda/South Sudan |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine**; PARTNERS therapeutic trial (MBP134 + remdesivir) plus EBO-PEP, confined to DRC treatment centres; 22 participants followed up as of 1 August |
| `data/context-summaries/screened_reports.json` | Newest report dates: INSP daily to **2026-08-02**, Africa CDC brief **2026-08-01**, WHO AFRO weekly **2026-07-26**; WHO AFRO cadence 05-18, 05-24, 05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, 07-19, **07-26** |
| `forecasts/numbers/2026-08-04.csv` (companion, this round) | Cross-check of anchor (2026-08-02) and horizon dates (Aug 9/16/23/30); its central path is a **plateau** of ~535–555 new confirmed cases/week over the horizon |
| `reasoning/2026-07-28_spread-forecast.md` + `forecasts/spread/2026-07-28.csv` | **Prior** round (anchor 2026-07-25, 9 neighbours, DRC+Uganda as sources). Used as a prior only; two structural changes were made against it (§2, §4) |

---

## 2. Frame — and the one big change since the prior round

### 2.1 Affected (source) country set changed: Uganda's outbreak is over

`spread_summary.json` (Uganda country record) states, on the authority of **Africa CDC executive situation brief No. 71** (reporting date 27 July, published 28 July) and repeated in **briefs No. 74, 75 and 76** (30, 31 July, 1 August): "Uganda's Ministry of Health declared the outbreak over on 28 July 2026", Uganda's figures "are retained only as historical cumulative totals", the DRC is "the only country with an ongoing outbreak", and — explicitly — "any later confirmed case in the country would constitute a re-introduction". Uganda's record status is **`ended`**, last confirmed case 2026-06-21, 0 patients in isolation, 0 contacts under follow-up. The Uganda dashboard has been frozen at 20/2 since 21 July and its case series is all-zeros from 22 June to 28 July.

The task instruction anticipates this: *"Adjust the neighbour set if this set changes."* Therefore:

- **source_countries = `DRC`** (single country).
- **Uganda moves from source to neighbour.** For Uganda the two events are read prospectively against a cleared baseline: `imported_case` = at least one *new* laboratory-confirmed BDBV case in Uganda (a **re-introduction**) by the end of week +k; its historical 20 cases do not count. `local_transmission` = ≥1 onward generation from such a re-introduction.

### 2.2 Neighbour set (10 countries)

The instruction defines the set as *"the union of DRC's and Uganda's land-border neighbours minus the affected countries"* and enumerates nine. With the affected set reduced to {DRC}, subtracting only the DRC from that same union gives **ten**:

**Uganda, South Sudan, Rwanda, Burundi, Central African Republic, Republic of the Congo, Tanzania, Zambia, Angola, Kenya.**

- **Uganda** is added (it is a DRC land neighbour and is no longer affected).
- **Kenya is retained**, but with an explicit caveat: Kenya shares no land border with the DRC, and with Uganda no longer affected Kenya has lost direct adjacency to any affected country. It is kept because it is part of the enumerated reference set, because dropping it would discard information, and because the repo evidences a realized long-haul-trucking importation pathway and WHO preparedness activity aimed at Kenya. It is treated as a **second-order neighbour** and is priced accordingly (below Tanzania at +4). The stricter alternative reading — DRC's nine land neighbours only, i.e. drop Kenya — would remove four rows and one small term from `ANY_NEIGHBOUR` (ANY imported at +4 would fall from 0.56 to ≈0.55); nothing else changes.

**Exclusions.** `spread_summary.json` carries country records for **France** (1 imported case 24 June, no secondary transmission) and **Germany** (US humanitarian worker medevac to Frankfurt, 12 July, no secondary transmission). Both are isolated imported/medevac cases with no border adjacency → excluded as instructed; they are used only as evidence that international exportation is realized and that rapid isolation prevented onward spread. **Ethiopia** is in WHO's Priority 2 list but shares no land border with the DRC → excluded.

### 2.3 Anchor and horizons

**Weekly week-ending is Sunday.** WHO AFRO weekly situation reports in `screened_reports.json` run 05-24, 05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, 07-19, **07-26** — a strict 7-day cadence. The Uganda metadata pins 2026-07-28 = Tuesday, so 2026-07-26 and 2026-08-02 are **Sundays**. Verified.

`anchor_date` = **2026-08-02** (INSP SitRep N°080; the latest reliable affected-country datum, and itself a Sunday week-ending). Horizons are the next four Sunday week-endings **on or after** forecast_date 2026-08-04:

| horizon | horizon_date (Sunday) | days_from_anchor |
|---|---|---|
| +1 | 2026-08-09 | 7 |
| +2 | 2026-08-16 | 14 |
| +3 | 2026-08-23 | 21 |
| +4 | 2026-08-30 | 28 |

Identical to the companion `forecasts/numbers/2026-08-04.csv`. Probabilities are **cumulative** (observed by the end of the week ending `horizon_date`).

---

## 3. Evidence that drives the export hazard (all traced to §1 files)

### 3.1 Source-side pressure: very high but no longer accelerating

- Weekly cumulative: 2,423 (19 July) → 3,262 (26 July) → **3,802 (2 August)**. Weekly increments **+839** then **+540**. WHO (data as of 26 July) attributes **272 of the 839** to retrospective data reconciliation, so the underlying weekly increments are roughly **~567 then ~540** — a high plateau, not growth. Two-week ratio 3,802/2,423 = ×1.57; one-week ratio ×1.17.
- Daily new confirmations in the anchor week: 62 (07-26), 98 (07-27), ~82/day across the 07-28→07-30 gap, 69 (07-31), 74 (08-01), 54–58 (08-02). Mean ≈ 77/day.
- The companion numbers forecast for the same anchor projects ~535–555 new confirmed cases/week through +4 — i.e. **flat export pressure**. This is why I use a *constant* weekly hazard rather than a growing one.
- Deaths 1,707, CFR 44.9%; 14,466 suspected cases still under investigation.
- Geographic count still rising: 48 affected health zones (23–27 July) → 49 (30 July) → **51 of 140** (2 August), after Wanie-Rukula (Tshopo) was integrated, **Lubero** (North Kivu) was newly affected and **Vuhovi** (North Kivu) recorded a re-introduction, all on 2 August, with **Kalunguta** (North Kivu) in an ongoing re-introduction episode (cases 26 and 31 July and 2 August).

### 3.2 Transmission is inside the border health zones facing Uganda — and one case fell on the anchor date

- **Tchomia** (Lake Albert, Uganda border): **active with 2 new confirmed cases on 2 August**, cumulative 43 confirmed / 24 deaths. WHO names the **Bunia–Tchomia (Lake Albert)** corridor as a cross-border route; a diagnostic laboratory was installed at **Kasenyi (Tchomia)** on 23–24 July under DRC–Uganda cross-border coordination.
- **Mahagi** (Ituri, *on* the Uganda border): active, last confirmed case **27 July**; WHO (data as of 26 July) credits it with **10 cumulative cases / 4 deaths, all 10 in the previous 21 days** (INSP's harmonised table gives 4/1 — a live source discrepancy; the more authoritative WHO figure is used for the direction of travel). WHO cites the "continued increase in Mahagi" as evidence of ongoing northward expansion.
- **Aru** (Ituri, border with **both Uganda and South Sudan**; PoEs Ofoo, Odhumoni, Ombayi, Sans Plainte, Vis-à-vis, Kengezi-Base): active, last case **22 July**, 5 cases / 5 deaths.
- **Ariwara** (Ituri): active, last case **20 July**, 7 cases / 1 death.
- **Boga** (Ituri, Uganda border): active, last case 21 July.
- **Beni** (North Kivu, on the **Beni–Kasindi** corridor to Uganda): active, 3 new cases on 2 August; **Lubero** newly affected 2 August on the Butembo–Beni–Goma axis.
- WHO's own risk statement (data as of **26 July 2026**) is the single most authoritative in-repo judgment: the risk of further spread "remains high", with the **Ariwara–Aru–Mahagi** corridor linking the affected area with **Uganda's West Nile region and onward to Eastern Equatoria State in South Sudan**, and the **Bunia–Nizi–Mahagi**, **Bunia–Tchomia (Lake Albert)** and **Beni–Kasindi** corridors as additional cross-border routes.
- WHO (26 July): "**South Sudan, together with Uganda, remains at high risk of importation**" because of sustained transmission along those corridors; Africa CDC repeats in every brief through 1 August that "sustained mobility in the affected DRC border-area health zones along or near the Ugandan border (**Mahagi, Aru and Ariwara**) keeps regional preparedness needs high".

### 3.3 Northward/westward expansion points at South Sudan, CAR and the river corridor

- **Haut-Uélé** grew from 39 cases / 21 deaths (26 July) to **61 cases / 34 deaths (2 August)** across 5 of 13 health zones (Boma Mangbetu, Isiro, Pawa, Rungu, Wamba) — no longer an importation sink but a second focus with autochthonous transmission (Africa CDC, 21 July: "new transmission in Isiro"). WHO names the **Bunia–Mongbwalu–Wamba–Isiro** internal corridor.
- **Aba and Doruma** (Haut-Uélé health zones on the South Sudan frontier) "remained only in alert mode, without confirmed cases" (INSP, 13 July; no later update in the repo). This is the closest available leading indicator for South Sudan.
- Haut-Uélé response is fragile: Wamba ETC at 125% of confirmed-case capacity, Boma Mangbetu ETC understaffed, provincial occupancy 45.6%, patient movement not balancing (45 expected vs 31 reported), a recovered patient threatening staff, police protection obtained only for the laboratory, an **escaped case recovered at Pawa on 2 August**.
- **Tshopo** deteriorated: a fifth health zone, **Wanie-Rukula**, confirmed 29 July (integrated 2 August); Kabondo credited with 1 case/1 death and **contact follow-up blocked at 0%**; a body forcibly removed from the Makiso-Kisangani hospital morgue with no documented follow-up; a Kisangani religious leader broadcasting denial of the outbreak (1 August); a displaced-persons camp at **Konga Konga** with an IPC score of **19.4%**. INSP itself flags the Haut-Uélé/Tshopo extension combined with high mobility as carrying a risk of "**urban, riverine and cross-border diffusion**".
- **Bas-Uélé** (the DRC province adjacent to CAR, immediately west of Haut-Uélé) is only now being brought "to a minimum level of readiness **from a low base**": a joint INSP/COUSP–WHO mission reached Buta on **26 July** with IPC supplies; 40 of a target 178 hospital staff briefed; 30 hygienists trained.

### 3.4 Realized importation precedent — the empirical base rate

- **Uganda: 15 imported and 5 local confirmed cases** (dashboard, 2026-07-28). Documented pathways: care-seeking travel from Bunia/Ituri, the driver who transported the index case, Congolese nationals travelling for care, health workers at a private Kampala facility, and a **truck driver on the DRC–Uganda international route** (symptoms 15 June, entered 19 June, isolated 20 June). Importations clustered ~11 May – 19 June and then **stopped**: **zero** importations into Uganda in the six weeks 21 June → 2 August, despite border-zone transmission *intensifying* over exactly that period (Mahagi first case 15 July, Tchomia growing to 43 cases).
- **France** 1 imported case, **no** secondary transmission; **Germany** 1 medevac, **no** secondary transmission. WHO: absence of secondary transmission in France "demonstrates the effectiveness of rapid public health measures but also underscores the continued risk of international spread through travel".
- **Zero** confirmed importations into any of the other nine neighbours over the ~11.5 weeks 14 May → 2 August, and **no new country** has reported a case since Germany on 12 July. That is 0 events in roughly 9 countries × 11.5 weeks ≈ **104 country-weeks** — the strongest single argument for keeping all nine non-Uganda probabilities low. A rule-of-three bound on that record puts the per-country weekly hazard below ≈0.03 with a central value well under 0.01.

### 3.5 Mobility and porosity (amplifiers)

- INSP repeats in every report through 2 August that "population movements, insecurity, artisanal mining activities and **cross-border exchanges with Uganda and South Sudan** continue to favour transmission".
- INSP's research pillar (27 July) names the causes of interprovincial and cross-border spread as **uncontrolled movement of patients and of dead bodies, a large number of uncontrolled border crossing points, and corruption at intra- and inter-provincial control points**.
- Africa CDC recorded interception of a **dead body travelling from Uganda into the DRC at the Kasindi PoE (Beni)** on 3 July — bodies move across this border in both directions. On 1 August a body of a man travelling **from Kasindi to Beni** was intercepted at PK5.
- Traveller volumes at DRC PoE/PoC are enormous and rising: **253,043** travellers passed on 2 August (98.0% screened), including **89,416 in South Kivu** (the Ruzizi/Uvira axis facing Burundi and Rwanda, 100% screened), 98,289 in Ituri and 65,338 in North Kivu.

### 3.6 Countervailing measures (dampeners)

- **DRC PoE/PoC screening is near-complete where the outbreak is oldest and weak where it is newest.** On 2 August: **100%** of planned points activated in Ituri (60/60), North Kivu (18/18) and South Kivu (9/9), but only **30.3% in Haut-Uélé (10/33)** and **21.1% in Tshopo (4/19)** — i.e. the two provinces facing South Sudan, CAR and the river corridor have the weakest interception. "Activation of the 23 priority points of entry and control of Haut-Uélé together with reinforced cross-border coordination" is still listed as a required action on 2 August. Alerts are being caught at border posts: a validated live alert at **Odhumoni** (an Aru border PoE) on 26 July, and **one confirmed positive case among the referred suspects that day**.
- **Uganda:** temporary closure of official DRC crossings from 27 May, still in force at 19 July; nationwide alert management, community-based surveillance and **point-of-entry screening continuing with "enhanced surveillance requirements … in place to support the early detection of imported cases" (WHO, 26 July)**; two mobile laboratories at the border points of **Bwera and Arua**; 2,482 persons tested for 20 confirmed cases. WHO repeatedly notes the closure may displace movement to **informal** crossings.
- 18 countries maintain travel measures (Africa CDC, 14–17 July): 10 non-African, 8 African with border screening/transport controls/movement restrictions; **Rwanda** is named among countries restricting travellers who had been in DRC/Uganda/South Sudan.
- WHO/Africa CDC advise **against** border closures, recommending open borders with strengthened PoE screening, referral, traveller sensitisation and contact follow-up around Mahagi/Aru/Ariwara.
- **Regional preparedness (WHO, to 19 July):** average readiness **58%** among Priority 1 and 2 countries (unchanged since 21 June); 30/47 Member States (64%) have updated readiness assessments; **all ten** Priority 1–2 countries have shared contingency plans; **Angola, South Sudan and Tanzania** completed repeat assessments with "significant improvements"; regional deployments ongoing in **Burundi, CAR and the DRC** (earlier: South Sudan, Kenya). South Sudan: tabletop exercise 13 June, two treatment units assessed, ToT for 80+ frontline workers in Juba, tri-country DRC–Uganda–South Sudan coordination (26 July). Kenya: designated isolation units assessed and SOPs finalised "for a potential importation event" (12 July).
- **No licensed BDBV vaccine.** Only the PARTNERS therapeutic trial (MBP134 + remdesivir) and EBO-PEP, confined to DRC treatment centres (22 participants at 1 August). A neighbour cannot ring-vaccinate around an importation: this raises P(local | imported) but not P(imported).
- Counter-dampener: DRC's own **IPC readiness is 38.0%** across 947 assessed facilities in the affected provinces (74% "Insufficient"), so onward transmission inside the source country — and therefore export pressure — is not being rapidly suppressed.

### 3.7 Authoritative overall risk levels (calibration ceiling/floor)

- PHEIC 16 May (INSP dates it 17 May): risk **low globally, high regionally**. Africa CDC PHECS 18 May.
- WHO (7 June, reiterated 14 June): national risk in DRC **very high**; risk for **countries sharing land borders with the affected countries HIGH**; other African-region countries low; global low. WHO (26 July): DRC overall risk **very high**; risk of further spread **high** along the named corridors. Africa CDC (through 17 July): "very high in the affected provinces and **high for cross-border spread**".
- WHO regional priority tiers (unchanged 7 June → 19 July): **1A** DRC, Uganda; **1B** South Sudan, Burundi, Rwanda; **2** Angola, CAR, Republic of the Congo, Ethiopia, Kenya, Tanzania, Zambia; **3** all others. These tiers remain the main in-repo authority for ranking the neighbours. (The tiering has not been re-issued since Uganda's outbreak ended; Uganda's 1A label now reflects its exposure, not active transmission.)

---

## 4. Method: constant weekly hazard → cumulative probability (arithmetic by hand)

For each neighbour I set a **constant weekly hazard λ** of a *detected* imported BDBV case and accumulate:

> **P(imported by +k) = 1 − (1 − λ)^k**, rounded to 2 dp.

A constant λ is justified this round by the plateau in §3.1 (weekly confirmations ~567 → ~540, companion forecast flat at ~535–555/week): export pressure is high but no longer growing, so a rising hazard is not warranted.

**Calibration of the λ scale (evidence, not memory):**
1. Floor: 0 detected importations in ≈104 country-weeks for the nine non-Uganda neighbours (§3.4) → central per-country weekly rate well under 0.01.
2. Uganda's own record: 15 importations in ~6 weeks with an open/closing border, then **0 in 6 weeks** with the border closed and PoE screening running, *while border-zone transmission increased*. That 0/6 record bounds λ_Uganda around ≲0.15 and is the main reason I did not go higher than 0.08.
3. Ceiling: WHO's "high" for land-border countries and its explicit 26 July statement that Uganda and South Sudan are at high importation risk. These two therefore sit an order of magnitude above the far neighbours.
4. Everything between is scaled by (a) WHO priority tier, (b) whether the DRC province on the far side of that border currently has active transmission, (c) days since the last case in the nearest affected health zone, and (d) evidenced PoE/readiness on both sides.

For **local_transmission** I use

> **P(local by +k) = P(imported by +k) × c_k**,

where c_k is the probability that, given a detected importation inside the window, at least one **onward generation** is also established/detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact follow-up and 42-day "twice the maximum incubation period" rules — plus confirmation delay) must fit inside the window. Baseline c = **0.08 / 0.16 / 0.22 / 0.27**, adjusted **up** for weak-detection/weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity (Kenya, Rwanda, Tanzania). The empirical anchor for c is the contrast in §3.4: Uganda's importations *did* generate 5 local cases and 4 health-worker infections in a weak-IPC private-clinic setting, whereas France and Germany generated none. c_k itself is a **structural prior** (no in-repo estimate exists).

### Per-neighbour assessment, λ, and numbers

**1. Uganda — highest (λ = 0.080/wk → 0.08 / 0.15 / 0.22 / 0.28).**
Now a target, not a source (§2.1). It is the only country in the set with **realized land importation** (15 imported cases, 5 pathways documented including a long-haul trucking route). All four cross-border corridors named by WHO on 26 July point at Uganda, and the DRC health zones on its border are active *now*: **Tchomia with a confirmed case on the anchor date itself** (43 cases/24 deaths), Mahagi last case 27 July and rising (WHO: 10 cases, all in the previous 21 days), Beni 3 new cases on 2 August on the Beni–Kasindi route, Aru 22 July, Boga 21 July. Africa CDC repeats through 1 August that mobility in Mahagi/Aru/Ariwara keeps regional preparedness needs high. Dampeners, all substantial: the 27 May closure of official DRC crossings (in force at least to 19 July), nationwide PoE screening with **enhanced surveillance requirements still in place at 26 July**, mobile labs at Bwera and Arua, a fresh and intact response machinery, and above all the **realized 6-week run of zero importations**. Uganda also has the most *sensitive* detection in the set, which raises the probability of the *observed* event for a given true arrival rate. Net: clearly first, but at 0.28 by +4 rather than the ~0.4 that pure exposure would suggest.
Cumulative unrounded: 0.0800 / 0.1536 / 0.2213 / 0.2836.
`local_transmission` with c = 0.08/0.16/0.22/0.27 (baseline; a fresh ETU at Mulago and cleared contact machinery, offset by the precedent that onward transmission did occur there): 0.0064 / 0.0246 / 0.0487 / 0.0766 → **0.01 / 0.02 / 0.05 / 0.08**.

**2. South Sudan — second (λ = 0.045/wk → 0.05 / 0.09 / 0.13 / 0.17).**
WHO (26 July) names it with Uganda as "at high risk of importation", via the **Ariwara–Aru–Mahagi corridor … onward to Eastern Equatoria State**. Direct land border with **Aru** (active, last case 22 July; a validated live alert at its **Odhumoni** PoE on 26 July) and with **Haut-Uélé**, which grew 39 → 61 cases in the anchor week with autochthonous transmission in Isiro/Pawa/Boma Mangbetu, a fragile ETC network, and an escaped case on 2 August. **Aba and Doruma** on the South Sudan frontier remain in alert mode without confirmed cases. Detection on the DRC side of that frontier is the weakest in the country (**Haut-Uélé 10/33 PoE activated, 30.3%**, on 2 August). WHO Priority **1B**. Dampeners: Juba-centred readiness (tabletop 13 June, two treatment units assessed, 80+ ToT), a repeat readiness assessment with "significant improvement" (19 July), tri-country coordination — these raise the chance an importation is detected quickly (which, for this event definition, cuts both ways) more than they reduce arrival. Zero importations in 11.5 weeks holds it well below Uganda.
Cumulative unrounded: 0.0450 / 0.0880 / 0.1291 / 0.1684.
`local_transmission` with c = 0.12/0.22/0.30/0.36 (raised: weak peripheral IPC in Western/Central Equatoria offsets improved Juba capacity): 0.0054 / 0.0194 / 0.0387 / 0.0606 → **0.01 / 0.02 / 0.04 / 0.06**.

**3. Rwanda — third (λ = 0.021/wk → 0.02 / 0.04 / 0.06 / 0.08).**
Its adjacent DRC districts have no active transmission — **Goma** episode **ended** (last case 25 May) and **South Kivu** ended (last case 26 May, 42 days passed 7 July, no case through 2 August) — a strong dampener. But North Kivu **re-intensified in the anchor week**: 18 new confirmations on 2 August alone (Katwa 10, Beni 3, Musienene 2, Kalunguta 1, **Lubero 1 — newly affected**, **Vuhovi 1 — re-introduction**), on the **Butembo–Beni–Goma** corridor that WHO names as connecting the epicentre to major population centres, with Goma the funnel to Rwanda. WHO Priority **1B**, contingency plan shared, and Rwanda additionally maintains **entry restrictions** on travellers from DRC/Uganda/South Sudan (a genuine dampener).
Cumulative unrounded: 0.0210 / 0.0416 / 0.0617 / 0.0815.
`local_transmission` with c = 0.08/0.15/0.20/0.25 (lowered: Priority 1B with completed plan and entry restrictions): 0.0017 / 0.0062 / 0.0123 / 0.0204 → **0.01 / 0.01 / 0.01 / 0.02**.

**4. Burundi — (λ = 0.014/wk → 0.01 / 0.03 / 0.04 / 0.05).**
Land border only with **South Kivu, where the episode has ended** (no confirmed case since 26 May; the province's anchor-week activity is rumour management — all 12 rumours of 2 August resolved within 72 hours — plus 1,951 community alerts and 140,712 people reached). This is why Burundi sits below Rwanda despite sharing Priority **1B**. Offsetting: a WHO regional preparedness deployment to Burundi was **ongoing at 19 July**, and the Ruzizi/Uvira axis carries enormous traffic — **89,416 travellers controlled at South Kivu's nine PoE on 2 August, 100% screened** (evidenced volume; the density of the Uvira–Bujumbura pair specifically is a structural prior).
Cumulative unrounded: 0.0140 / 0.0278 / 0.0414 / 0.0548.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.0014 / 0.0050 / 0.0104 / 0.0164 → **0.01 / 0.01 / 0.01 / 0.02**.

**5. Central African Republic — (λ = 0.011/wk → 0.01 / 0.02 / 0.03 / 0.04).**
Land border with DRC's **Bas-Uélé / Nord-Ubangi**, immediately west of the fastest-extending province. The evidence that most moved CAR this round is the **26 July INSP/COUSP–WHO mission to Buta (Bas-Uélé)**, described as bringing that province "to a minimum level of readiness **from a low base**" (40 of 178 target hospital staff briefed; 30 hygienists trained) — i.e. the DRC side of the CAR border is only now being prepared, while Haut-Uélé next door grew 56% in a week. WHO Priority **2**, but with a regional preparedness deployment **ongoing at 19 July** — CAR and Burundi are the only non-DRC countries in that status. Weak health system and insecurity raise both undetected-arrival and onward-transmission risk.
Cumulative unrounded: 0.0110 / 0.0219 / 0.0327 / 0.0433.
`local_transmission`, c = 0.15/0.25/0.33/0.40 (highest c in the set): 0.0017 / 0.0055 / 0.0108 / 0.0173 → **0.01 / 0.01 / 0.01 / 0.02**.

**6. Republic of the Congo — (λ = 0.008/wk → 0.01 / 0.02 / 0.02 / 0.03).**
Pathway is the **Congo River corridor**. Tshopo deteriorated in the anchor week: fifth health zone **Wanie-Rukula** confirmed 29 July, Kabondo with contact follow-up at **0%**, a body forcibly removed from the Makiso-Kisangani morgue, public denial broadcast by a Kisangani religious leader (1 August), a displaced camp at Konga Konga scoring **19.4%** on IPC, and only **21.1% of Tshopo's PoE activated**. INSP explicitly flags a risk of "urban, **riverine** and cross-border diffusion". Against that, two steps are still needed (Kisangani → Kinshasa → Brazzaville), Kinshasa itself has reported no cases, and barge transit is slow (structural prior), so a four-week window is tight. WHO Priority **2**; a high-level roundtable was co-hosted in Brazzaville.
Cumulative unrounded: 0.0080 / 0.0159 / 0.0238 / 0.0316.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.0008 / 0.0029 / 0.0060 / 0.0095 → **0.01 / 0.01 / 0.01 / 0.01**.

**7. Tanzania — (λ = 0.007/wk → 0.01 / 0.01 / 0.02 / 0.03).**
Borders the DRC across Lake Tanganyika — far from all five affected provinces, and the nearest (South Kivu) has no transmission — plus Uganda, Rwanda and Burundi. WHO Priority **2**, and one of the three high-priority countries that **completed a repeat readiness assessment with significant improvement** (19 July). Its status as a large regional transport hub is a structural prior.
Cumulative unrounded: 0.0070 / 0.0140 / 0.0209 / 0.0277.
`local_transmission`, c = 0.08/0.15/0.20/0.25: 0.0006 / 0.0021 / 0.0042 / 0.0069 → **0.01 / 0.01 / 0.01 / 0.01**.

**8. Kenya — (λ = 0.006/wk → 0.01 / 0.01 / 0.02 / 0.02).**
**No land border with the DRC**; exposure is now strictly second-order, because both of its relevant intermediaries — Uganda and South Sudan — are themselves unaffected (§2.2). Its risk is therefore a two-step chain (DRC → Uganda/South Sudan → Kenya), which is why it falls below Tanzania at +4 this round (it was third in the prior round, when Uganda was an active source). Retained above the far southern/western neighbours because the repo evidences the trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route), because air exportation is realized (France, Germany), and because WHO thought Kenya important enough to deploy, to assess designated isolation units and to finalise SOPs "for a potential importation event" (12 July). WHO Priority **2**.
Cumulative unrounded: 0.0060 / 0.0120 / 0.0179 / 0.0238.
`local_transmission`, c = 0.07/0.13/0.18/0.22 (lowest c: assessed isolation units + finalised SOPs): 0.0004 / 0.0016 / 0.0032 / 0.0052 → **0.01 / 0.01 / 0.01 / 0.01**.

**9. Zambia — (λ = 0.005/wk → 0.01 / 0.01 / 0.01 / 0.02).**
Border with DRC's Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** in the repo's spread records, and ~1,500–2,000 km from Ituri. The mechanism is the mining/trucking circuit that INSP repeatedly names ("artisanal mining activities"), with the Nia-Nia/**PK 51 mining site** as the outbreak's western epicentre — a real but indirect labour-circuit link (the Kasumbalesa crossing itself is a structural prior). WHO Priority **2**.
Cumulative unrounded: 0.0050 / 0.0100 / 0.0149 / 0.0199.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.0005 / 0.0018 / 0.0037 / 0.0060 → **0.01 / 0.01 / 0.01 / 0.01**.

**10. Angola — lowest (λ = 0.003/wk → 0.01 / 0.01 / 0.01 / 0.01).**
Border with Kongo Central/Kwango/Lunda — none affected; the greatest distance from active transmission in the set. WHO Priority **2** and one of the three countries with a **completed repeat readiness assessment showing significant improvement** (19 July).
Cumulative unrounded: 0.0030 / 0.0060 / 0.0090 / 0.0120.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.0003 / 0.0011 / 0.0023 / 0.0036 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

### Change versus the prior round (2026-07-28)

| neighbour | prior +4 imported | this round +4 | why |
|---|---|---|---|
| Uganda | *(was a source)* | **0.28** | moved from source to neighbour after the 28 July end-of-outbreak declaration; highest exposure and the only realized land importation |
| South Sudan | 0.18 | **0.17** | essentially unchanged; WHO's 26 July "high risk of importation" language retained, but the source epidemic plateaued and 11.5 weeks have now passed with no importation |
| Rwanda | 0.08 | **0.08** | unchanged: Goma/South Kivu still quiet, but North Kivu re-intensified on the Butembo–Beni–Goma axis (Lubero, Vuhovi, Kalunguta) |
| Burundi | 0.05 | **0.05** | unchanged |
| CAR | 0.04 | **0.04** | unchanged level, firmer evidence (Bas-Uélé readiness mission, Haut-Uélé growth) |
| Republic of the Congo | 0.03 | **0.03** | unchanged level; Tshopo/Kisangani control deteriorated but the two-step river route still binds |
| Tanzania | 0.03 | **0.03** | unchanged |
| Kenya | 0.06 | **0.02** | **down**: lost its adjacency to an affected country when Uganda's outbreak ended; now a two-step chain |
| Zambia | 0.02 | **0.02** | unchanged |
| Angola | 0.02 | **0.01** | slightly down: still the farthest, repeat readiness assessment improved, and 11.5 weeks with no importation anywhere |

---

## 5. `ANY_NEIGHBOUR` aggregate

**Assumption stated:** **approximate independence** across neighbours, ANY = 1 − ∏(1 − p_i) over the ten neighbours. This is only approximate: a regional surge (further growth in the Mahagi/Aru/Ariwara and Haut-Uélé foci, or one importation triggering heightened detection everywhere) would raise several p_i together, so the true joint probability of "≥1 neighbour" is somewhat **below** the independent product for the same marginals. The independent value is reported as instructed and is best read as a mild upper bound.

The reported aggregates are computed from the **unrounded** per-country hazards (the model's actual inputs), because 5–8 of the ten neighbours sit on the **0.01 reporting floor** and mechanically multiplying floored values inflates the aggregate — badly so for `local_transmission`. Both computations are shown.

**imported_case:**

| horizon | unrounded p_i (UG, SS, RW, BI, CF, CG, TZ, KE, ZM, AO) | Σ p_i | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|
| +1 | .0800 .0450 .0210 .0140 .0110 .0080 .0070 .0060 .0050 .0030 | 0.2000 | 0.81473 | 0.18527 | **0.19** |
| +2 | .1536 .0880 .0416 .0278 .0219 .0159 .0140 .0120 .0100 .0060 | 0.3908 | 0.66367 | 0.33633 | **0.34** |
| +3 | .2213 .1291 .0617 .0414 .0327 .0238 .0209 .0179 .0149 .0090 | 0.5727 | 0.54062 | 0.45938 | **0.46** |
| +4 | .2836 .1684 .0815 .0548 .0433 .0316 .0277 .0238 .0199 .0120 | 0.7466 | 0.44042 | 0.55958 | **0.56** |

Cross-check using the **reported 2-dp CSV values** instead (so the number is reproducible from the CSV to ±0.01): Σ = 0.22 / 0.39 / 0.56 / 0.73 and 1−∏ = 0.20 / 0.34 / 0.45 / 0.55 — within 0.01–0.02 of the reported figures at every horizon.

Bounds check against the reported CSV values: max p_i ≤ ANY ≤ Σ p_i at every horizon —
0.08 ≤ 0.19 ≤ 0.22 ✔; 0.15 ≤ 0.34 ≤ 0.39 ✔; 0.22 ≤ 0.46 ≤ 0.56 ✔; 0.28 ≤ 0.56 ≤ 0.73 ✔

**local_transmission:**

| horizon | unrounded p_i (UG, SS, RW, BI, CF, CG, TZ, KE, ZM, AO) | Σ p_i | ANY = 1−∏(1−p_i) | **reported** |
|---|---|---|---|---|
| +1 | .0064 .0054 .0017 .0014 .0017 .0008 .0006 .0004 .0005 .0003 | 0.0192 | 0.0190 | **0.02** |
| +2 | .0246 .0194 .0062 .0050 .0055 .0029 .0021 .0016 .0018 .0011 | 0.0702 | 0.0680 | **0.07** |
| +3 | .0487 .0387 .0123 .0104 .0108 .0060 .0042 .0032 .0037 .0023 | 0.1403 | 0.1318 | **0.13** |
| +4 | .0766 .0606 .0204 .0164 .0173 .0095 .0069 .0052 .0060 .0036 | 0.2225 | 0.2019 | **0.20** |

**Declared rounding artefact.** Aggregating the *rounded* 2-dp values would instead give 0.10 / 0.11 / 0.16 / 0.23, because `0.01` in the CSV is a **reporting floor** meaning "≤0.01 and not zero", not a literal 1%. Those figures should be read as upper bounds on the early horizons; the reported 0.02 / 0.07 / 0.13 / 0.20 are the central view. The same effect on `imported_case` is ≤0.02 (table above) and is immaterial.

Bounds check against the reported CSV values: 0.01 ≤ 0.02 ≤ 0.10 ✔; 0.02 ≤ 0.07 ≤ 0.12 ✔; 0.05 ≤ 0.13 ≤ 0.17 ✔; 0.08 ≤ 0.20 ≤ 0.25 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.02 ≤ 0.19; 0.07 ≤ 0.34; 0.13 ≤ 0.46; 0.20 ≤ 0.56 ✔

---

## 6. Leading indicators to watch (would trigger a re-issue)

1. **Any new confirmed case in Uganda.** It would be a re-introduction against a cleared baseline (Africa CDC: "any later confirmed case … would constitute a re-introduction") and would immediately re-open the Uganda → Kenya / Rwanda / Tanzania / South Sudan chain, lifting four neighbours together. Watch the Uganda dashboard (`cumulative_confirmed_cases` frozen at 20 since 21 June; `imported_cases` 15) and the Bwera/Arua mobile labs.
2. **Whether Uganda reopens its official DRC crossings** now that its outbreak is over. The repo last evidences the closure in force on 19 July; reopening would raise λ_Uganda materially, while continued closure keeps pushing movement to informal crossings (raising undetected arrival at the cost of detected arrival).
3. **Aba / Doruma (Haut-Uélé) moving from "alert mode" to a confirmed case** — the most direct precursor for South Sudan; would roughly double λ_South Sudan.
4. **Case counts in Mahagi, Tchomia, Aru, Ariwara, Boga and Beni.** Mahagi went to 10 cases (WHO, 26 July) and Tchomia recorded cases on the anchor date. A case in any of these with a documented cross-border exposure is the key signal. Watch also the WHO/INSP discrepancy on Mahagi (10 vs 4) resolving upward.
5. **Activation of Haut-Uélé's 23 remaining priority PoE/PoC** (10/33 active on 2 August) and Tshopo's (4/19). Rising activation converts undetected arrivals into detected ones — it raises measured `imported_case` while lowering `local_transmission`.
6. **Whether Isiro/Pawa/Boma Mangbetu transmission continues** (Haut-Uélé 39 → 61 in one week), which lifts both South Sudan and CAR, and whether **Bas-Uélé** reports its first case, which would sharply raise CAR.
7. **Kisangani / Tshopo**: a confirmed case not epidemiologically attached to Nia-Nia, continued 0% contact follow-up in Kabondo, or a case downstream of Wanie-Rukula on the river — any of these would raise the Republic of the Congo.
8. **North Kivu's southward push** (Lubero newly affected, Vuhovi and Kalunguta re-introduced on 2 August, Katwa 10 cases that day) reaching Goma or Rutshuru — the direct precursor for Rwanda.
9. **WHO's next weekly situation report** (expected 2026-08-02 / 08-09; the newest in the repo is 26 July): any re-tiering of the priority framework after Uganda's declaration, or a change to the "high" land-border risk level.

---

## 7. Key uncertainties and structural priors (labelled)

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie, the Northern (Mombasa) Corridor and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography / structural prior. Only the *existence* of intense cross-border movement with Uganda and South Sudan, the named WHO corridors, the trucking-route importation, the Kasindi body interceptions, the Kisangani/Wanie-Rukula river extension and the measured PoE traveller volumes are evidenced in the repo.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; c_k is a structural prior anchored qualitatively on the Uganda (5 local cases, 4 HCW infections) versus France/Germany (none) contrast, and on a BDBV serial interval inferred from the repo's 21-day contact-follow-up and 42-day rules.
- *Relative national detection/response capacity.* That Rwanda, Kenya and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities (isolation-unit assessments, SOPs, contingency plans, repeat assessments) plus a structural prior; the repo gives no country-by-country readiness scores, only the 58% Priority 1–2 average.
- *Effect of Uganda's end-of-outbreak declaration on its border posture.* Not evidenced. I assume the closure and PoE screening persist through the window (as last reported on 19 and 26 July); relaxation would push λ_Uganda up.

**Uncertainties:**
- **Uganda's dual role is the dominant judgment call.** Treating Uganda as a neighbour rather than a source follows the instruction to adjust the set, and the evidence is explicit and authoritative (Africa CDC briefs 71/74/75/76). But it is a discrete reframing: if a consumer of this forecast still regards Uganda as an affected country, the Uganda rows should be dropped and Kenya's row read as before, in which case ANY imported at +4 falls from 0.56 to ≈0.39. The Kenya retention decision (§2.2) is the mirror-image judgment and is worth ≈0.01 on ANY.
- **Detection, not arrival, defines the event.** In South Sudan, CAR or Zambia an importation could plausibly occur inside the window and be laboratory-confirmed after it — the DRC's own index cluster ran ~6 weeks before confirmation (`context_summary.json`, surveillance entry). This truncates all `imported_case` probabilities and, more strongly, all `local_transmission` probabilities. The very weak PoE activation in Haut-Uélé (30.3%) and Tshopo (21.1%) makes this bias largest exactly where the geographic expansion is newest.
- **Source-side data artefacts.** WHO attributes 272 of the 839 confirmed cases added in the week to 26 July to retrospective reconciliation; INSP's own daily deltas for 2 August (54 by subtraction vs 58 stated) and the WHO-vs-INSP Mahagi discrepancy (10 vs 4 cumulative cases) show the confirmed-case curve is still being harmonised. The true export pressure could be somewhat above or below the plateau I assumed. Where sources disagree on a matching date I used the more authoritative one (WHO / INSP over Africa CDC aggregation) and said so.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 6-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so the closure may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival.
- **No BDBV vaccine.** Any neighbour with an importation must rely on classic containment; there is no ring-vaccination fallback (PARTNERS/EBO-PEP are confined to DRC treatment centres). This is why `local_transmission` is not pushed to a negligible fraction of `imported_case` at +3/+4.
- **Correlated risk makes the independence assumption optimistic.** The single most likely correlated scenario is a re-introduction into Uganda, which would raise Kenya, Rwanda, Tanzania and South Sudan together.
- **Interior values by design.** No probability is 0.00 or 1.00. The extremes of the sheet (the 0.01 floor and 0.56) both carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 8. Self-check performed

- All 88 probabilities ∈ [0,1], 2 dp. ✔
- Non-decreasing across +1 → +4 for all 11 `neighbour_country` values × 2 events. ✔
- `local_transmission ≤ imported_case` at every neighbour × horizon (equality only where both sit on the 0.01 reporting floor — Angola at every horizon, RoC/Tanzania/Kenya/Zambia at +1 — flagged in §5). ✔
- `ANY_NEIGHBOUR`: max_i p_i ≤ ANY ≤ Σ_i p_i for both events at all four horizons, checked against the reported CSV values (tables in §5). ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- Row count: 10 neighbours × 2 events × 4 horizons = 80, plus 8 aggregate rows = **88 data rows** + header. 8 rows per neighbour. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France and Germany absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `days_from_anchor` = 7/14/21/28 from anchor 2026-08-02; horizon dates are Sundays verified against the WHO AFRO weekly cadence and the Uganda dashboard weekday. ✔
- Every epidemiological figure cited above traces to a file listed in §1; no internet, no code execution, all arithmetic done by hand and shown. ✔
