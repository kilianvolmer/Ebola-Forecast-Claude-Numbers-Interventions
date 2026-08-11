# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-08-11 (Tuesday; from run context — no clock available)
**anchor:** 2026-08-07 — DRC national cumulative **4,209 laboratory-confirmed cases and 1,916 confirmed deaths** (CFR 45.5%), **53 of 140 health zones** in five provinces, INSP SitRep **N°085**
**source_countries:** `DRC` (unchanged from the 2026-08-04 round; Uganda's outbreak remains declared over — §2.1)
**output:** `forecasts/spread/2026-08-11.csv` (88 data rows = 10 neighbours × 2 events × 4 horizons + 8 `ANY_NEIGHBOUR` rows)

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

---

## 1. Sources actually read (repository only, no internet, no code execution)

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths 2026-05-14 → last row labelled **2026-08-08**. Recent rows: 3,262/1,437 (07-26), 3,802/1,707 (08-02), 3,874/1,751 (08-03), 3,973/1,801 (08-04), a corrupt row at 08-06 (5/53/3/4 — a parsing artefact, see §2.3), **4,209/1,916** at the last row; suspected under investigation 13,393 (08-04), 14,673 (08-05) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-08-08**, `latest_value` 4,209 / 1,916 / 828 recovered / 595 in isolation; but `insp_fallback` gives date **2026-08-07**, report **N°85**, `insp.cd/sitrep-n085-mvebdb-07-08-2026/` — the date discrepancy resolved in §2.3 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot 2026-07-21 and **2026-07-28** (identical): 20 confirmed, 2 deaths, **15 imported / 5 local**, 0 active contacts, 821 of 831 contacts completed 21-day follow-up, 2,482 persons tested, 5,465 travellers screened |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of "**Tuesday, 28 July 2026**", "Updated 10 days ago" (i.e. scraped ≈ 7 August); case series 2026-05-15 → 2026-07-28; latest cumulative confirmed **20**. Fixes weekday alignment: 2026-08-02/09/16 are Sundays, 2026-08-11 is a Tuesday |
| `data/spread-summaries/spread_summary.json` | Country records **DRC** (active, last case **2026-08-07**) and **Uganda** (**ended**, declared over 28 July 2026, last case 2026-06-21); province records Ituri, North Kivu, South Kivu (**ended**), Haut-Uélé, Tshopo; border health-zone records **Aru, Mahagi, Ariwara, Tchomia, Boga, Beni**; newly affected zones **Gombari** (Haut-Uélé, 05-08) and **Bafwasende** (Tshopo, 05-08); **Gety** re-activated 05-08; France and Germany country records |
| `data/spread-summaries/screened_reports.json` + `report_history` blocks | Newest reports ingested: INSP daily to **2026-08-08** (SitRep N°085, reporting day 07-08), Africa CDC brief to **2026-08-07** (No. 82), WHO AFRO weekly to **2026-08-02** (external situation report 12) |
| `data/context-summaries/context_summary.json` | WHO overall risk statement to **2 August 2026**; PHEIC 16 May (low global / high regional); WHO **regional priority framework** and readiness to 2 August; Uganda risk/readiness entry to 2 August; South Sudan entry to 26 July; Kenya entry 12 July |
| `data/context-summaries/screened_reports.json` | Newest AfroWHO file `2026-08-02_afro_who_reports.pdf`; INSP/Africa CDC files for 05, 06, 07 August screened on **2026-08-11** |
| `data/npi-summaries/npi_summary.json` | DRC PoE/PoC screening series to **7 August 2026** (activation by province, traveller volumes, alerts, intercepted bodies); DRC alert-management series to 7 August; Uganda's temporary closure of official DRC crossings (27 May, last evidenced **19 July**); 18 countries with travel measures (to 17 July); Rwanda/Canada/US/Bahrain/Jordan entry restrictions on travellers from DRC/Uganda/South Sudan |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine**; PARTNERS (MBP134 + remdesivir) and EBO-PEP (obeldesivir post-exposure prophylaxis, commenced 14 July) trials, confined to DRC treatment centres; **41 participants** on 5 August (33 at CTE CME, 8 at CTE Elikya) |
| `reasoning/2026-08-04_spread-forecast.md` + `forecasts/spread/2026-08-04.csv` + `forecasts/spread/2026-07-28.csv` | **Prior** rounds. The 2026-08-04 schema, neighbour set and ordering are reproduced exactly. Used as a prior, not copied |

---

## 2. Frame

### 2.1 Affected (source) country set — unchanged: `DRC` only

`spread_summary.json`'s Uganda country record is still **`ended`**, last confirmed case 2026-06-21, and Africa CDC's executive situation briefs **No. 80 (5 Aug), No. 81 (6 Aug) and No. 82 (7 Aug)** each repeat that Uganda's 20 cases and 2 deaths "are retained only as historical continental totals and are not included in DRC operational indicators, the outbreak having been declared over on 28 July 2026". The Uganda dashboard is frozen at 20/2 with an as-of date of 28 July and was scraped ≈ 7 August with no change. **No re-introduction has occurred.**

Therefore, exactly as in the 2026-08-04 round:
- **source_countries = `DRC`** (single country);
- **Uganda is a neighbour, not a source.** For Uganda, `imported_case` = at least one *new* laboratory-confirmed BDBV case (a **re-introduction** against a cleared baseline — Africa CDC: "any later confirmed case … would constitute a re-introduction"); its historical 20 cases do not count. `local_transmission` = ≥1 onward generation from such a re-introduction.

### 2.2 Neighbour set (10 countries) — unchanged

The union of DRC's and Uganda's land-border neighbours minus the affected set {DRC}:

**Uganda, South Sudan, Rwanda, Burundi, Central African Republic, Republic of the Congo, Tanzania, Zambia, Angola, Kenya.**

- **Kenya** is retained with the same caveat as last round: it shares no land border with the DRC and, with Uganda unaffected, has no adjacency to an affected country. It is kept because it is in the task's enumerated reference set, because the repo evidences a realized long-haul-trucking pathway and WHO preparedness activity aimed at Kenya, and because dropping it discards information. It is priced as a **second-order neighbour** (below Tanzania at +4). Dropping it would remove 8 rows and change `ANY_NEIGHBOUR` imported at +4 from 0.62 to ≈0.61.
- **Exclusions.** `spread_summary.json` carries country records for **France** (1 imported case 24 June, no secondary transmission, status `silent`) and **Germany** (medevac 12 July, no secondary transmission). Both are isolated imported/medevac cases with no border adjacency → excluded as instructed; used only as evidence that international exportation is realized and that rapid isolation prevented onward spread. **Ethiopia** is WHO Priority 2 but shares no land border with the DRC → excluded.

### 2.3 Anchor — and a reconciled source discrepancy

**Discrepancy.** The processed daily CSV labels its last row **2026-08-08** with 4,209 confirmed / 1,916 deaths. `spread_summary.json` attributes exactly those figures to **INSP situation report N°085 for the reporting day of 7 August 2026**, and the CSV metadata's own `insp_fallback` block gives date `2026-08-07`, report number 85, URL `sitrep-n085-mvebdb-07-08-2026`. The CSV date is the *aggregator's* label (publication day); the *national authority's* reporting day is 7 August. Per the instruction to prefer the more authoritative source, **`anchor_date` = 2026-08-07**, value **4,209 / 1,916**.

Two further artefacts in the same CSV are noted and not used: the **2026-08-06** row (5 / 53 / 3 / 4) is a mis-parse — SitRep N°084 for reporting day 6 August actually records 4,120 / 1,887 — and the **2026-08-05** row carries only `suspected_cases_under_investigation` (14,673); SitRep N°083 for 5 August records 4,053 / 1,850. All case arithmetic below uses the narrative INSP/WHO figures, not the corrupt rows.

**Weekly week-ending is Sunday.** WHO AFRO weekly external situation reports run … 07-12, 07-19, 07-26, **08-02** (report 12) on a strict 7-day cadence, and the Uganda dashboard pins 2026-07-28 = Tuesday, so 2026-08-02, 08-09 and 08-16 are Sundays and 2026-08-11 is a Tuesday. Verified.

Horizons are the next four Sunday week-endings **on or after** forecast_date 2026-08-11:

| horizon | horizon_date (Sunday) | days_from_anchor | weeks of exposure w_k |
|---|---|---|---|
| +1 | 2026-08-16 | 9 | 1.286 |
| +2 | 2026-08-23 | 16 | 2.286 |
| +3 | 2026-08-30 | 23 | 3.286 |
| +4 | 2026-09-06 | 30 | 4.286 |

Probabilities are **cumulative** (event observed by the end of the week ending `horizon_date`).

Note on comparability: the prior round's anchor (2026-08-02) fell exactly on a Sunday, so its horizons were 7/14/21/28 days. This round's anchor is a Friday, so each horizon carries **two extra days** of exposure. I use the true exposure window w_k = days/7 rather than a flat k=1..4 (§4). Roughly 0.02 of the +4 movement for Uganda and ~0.01–0.02 for the other leading neighbours is this window effect rather than new evidence; the per-neighbour paragraphs separate the two.

---

## 3. Evidence that drives the export hazard (all traced to §1 files)

### 3.1 Source-side pressure: high and modestly re-accelerating (no longer a plateau)

- Weekly cumulative confirmed: 2,423 (19 Jul) → 3,262 (26 Jul) → **3,802 (2 Aug)** → **4,209 (7 Aug)**. WHO attributed 272 of the 839 added in the week to 26 July to retrospective reconciliation, so the underlying weekly increments run ≈567 → 540 → (see next line).
- Daily confirmations in the anchor week (INSP N°081–085): **72 (3 Aug), 99 (4 Aug), 80 (5 Aug), 67 (6 Aug), 89 (7 Aug)** = 407 over five days = **81.4/day**. The preceding six-day block (27 Jul–2 Aug: 3,802 − 3,360 = 442) ran **73.7/day**. Seven-day-equivalent: **≈516 → ≈570 confirmed cases/week, i.e. ~+10%**. Last round I assumed a flat plateau; the anchor week is modestly *above* it.
- WHO (data as of 2 Aug, report 12): 540 additional confirmed cases and 270 deaths since report 11 (+16.6% / +18.8%); the outbreak is "the largest Bundibugyo virus disease outbreak ever recorded and the second largest Ebola disease outbreak in history", **"still in an expansion phase with continued geographic expansion along major internal and cross-border mobility corridors"**.
- Geographic count still rising: 48 affected health zones (26 Jul) → 51 (2 Aug) → **53 of 140 (5 Aug)**, after **Gombari** (Haut-Uélé) and **Bafwasende** (Tshopo) were confirmed on the same day — INSP calls this "a geographic diffusion after several days of stability", both linked to the **Niania axis**.
- CFR 45.5%; North Kivu's provincial CFR is **67.0%** (Africa CDC, 7 Aug), indicating late detection.

### 3.2 The Uganda-facing border zones: Aru reactivated, Tchomia hot, Mahagi revised down

- **Aru** (Ituri; borders **both Uganda and South Sudan**; PoEs Ofoo, Odhumoni, Ombayi, Sans Plainte, Vis-à-vis, Kengezi-Base): INSP N°083 records **1 new confirmed case on 5 August**, "a community death confirmed by swab", cumulative **6 confirmed cases and 6 confirmed deaths (CFR 100.0%)**. Every Aru case has died in the community — detection there is effectively post-mortem only. Last round Aru's last case was 22 July (16 days before that anchor); it is now **2 days** before this anchor.
- **Tchomia** (Lake Albert, Uganda border): 2 new cases on 2 Aug and 2 more on 3 Aug → **45 confirmed / 24 deaths**, last case **3 August**. WHO names the **Bunia–Tchomia (Lake Albert)** corridor; a diagnostic laboratory was installed at Kasenyi (Tchomia) on 23–24 July under DRC–Uganda cross-border coordination.
- **Mahagi** (Ituri, on the Uganda border): **WHO report 12 (data as of 2 Aug) revises the zone down to 4 cumulative confirmed cases and 1 death**, last case **27 July** — resolving last round's WHO-vs-INSP discrepancy (10 vs 4) **in INSP's favour, i.e. downward**. Mahagi is therefore 11 days without a case at the anchor and is *not* the surging focus the 26 July WHO figure implied. This is a genuine dampener relative to my prior round.
- **Ariwara** last case 20 July (18 days); **Boga** last case 21 July (17 days) — both quiescent.
- **Beni** (North Kivu, Beni–Kasindi corridor to Uganda): active, last case 5 August; North Kivu overall 470 cases / 315 deaths, 12 of 34 zones, last case 7 August.
- **A realized, unscreened body movement into Uganda.** On **4 August** the point-of-entry pillar recorded "the body of a **Sudanese national in transit from Ombayi (Ariwara) to Uganda for burial**", notified and validated **but not swabbed**. This is a documented corpse leaving an affected border health zone for Uganda without laboratory clearance — the single most concrete new spillover event in the repository this week, and it bears on both Uganda and South Sudan.

### 3.3 Haut-Uélé is now the fastest-expanding province — and it faces South Sudan

- Provincial confirmed cases: 39 (26 Jul) → 53 (30 Jul) → 61 (2 Aug) → 74 (5 Aug) → 87 (6 Aug) → **91 (7 Aug)**, with 44 deaths. That is **+30 cases (+49%) in the five days of the anchor week**, against a national increase of ~11%.
- **6 of 13 health zones** affected after **Gombari** was newly confirmed on 5 August, its case "imported from PK-51 Niania (Ituri)" and subsequently dead; provincial measures included "a temporary closure of population movements on the Niania–Wamba axis".
- INSP N°085 (7 Aug): the province **"still has no standard treatment centre in its six affected health zones"**.
- WHO (2 Aug): "continued increases in Isiro and Wamba further indicate that the outbreak is becoming increasingly established in Haut-Uélé Province"; the **Bunia–Mongbwalu–Wamba–Isiro** corridor connects it to the epicentre.
- **Aba and Doruma**, the Haut-Uélé health zones on the South Sudan frontier, "remained only in alert mode, without confirmed cases" — INSP, 13 July, with no later update in the repo. This remains the closest available leading indicator for South Sudan and it is still negative.

### 3.4 Border interception is degrading exactly where the outbreak is newest

- **5 Aug:** 100 of 144 planned PoE/PoC activated nationally (69.4%) — Ituri 60/60, North Kivu 18/18, South Kivu 9/9, **Tshopo 4/19 (21.1%)**, **Haut-Uélé 9/38 (23.7%)**. Haut-Uélé's incident management system expanded its own plan from 33 to 38 points, so the *denominator* grew while activation did not.
- **6 Aug:** Haut-Uélé 9/38 (23.7%), Tshopo 6/19 (31.6%).
- **7 Aug:** Haut-Uélé **10/38 (26.3%)**, amid **stock-outs of inputs, personal protective equipment and water** and **non-payment of providers**; **15 alerts were notified at points of entry (nine in Haut-Uélé, four in Ituri, two in North Kivu) and while the six Ituri/North Kivu alerts were validated, isolated and referred, none of the nine Haut-Uélé alerts were**. In Ituri **only 1 of the 18 strategic points (5.6%) operated without interruption** against 100% in North Kivu; at the Mukulia point (North Kivu) providers and security personnel were assaulted and equipment was taken from the Vulindi point.
- Earlier in the week Haut-Uélé had "no alert … notified there since the beginning of the outbreak" (4 Aug). Nine unreferred alerts on 7 August is therefore both a detection improvement *and* evidence that the referral chain on the South-Sudan-facing frontier does not close.
- Traveller volumes remain very large: 253,043 on 2 Aug (98.0% screened, incl. 89,416 in South Kivu on the Ruzizi/Uvira axis, 100% screened); 108,150 on 4 Aug; 108,869 on 5 Aug; 108,736 on 6 Aug; **148,287 on 7 Aug (123,202 Ituri + 25,085 Haut-Uélé), 98.2% screened**. The Apodo point of control **in Gombari** alone carried 3,177 crossings on 30 July — i.e. the newly affected Haut-Uélé zone sits on a busy crossing.
- "Activation of the 29 remaining priority points of Haut-Uélé and of the 15 remaining points of Tshopo, together with strengthened cross-border coordination" remained a required action on 5 August.

### 3.5 The riverine / western corridor became concrete

- INSP's reports for **3 and 4 August** carry an immediate-action recommendation to trace **"an Ebola death that occurred on a boat which left Kisangani between 19 and 21 July 2026"**, the contact list having been shared, **with no destination named**. This is the first realized riverine exportation event in the repo.
- **Bafwasende** (Tshopo) became newly affected on **5 August** (Baego health area, the province's eighth case, patient evacuated to the Kisangani treatment unit), taking Tshopo to 6 of 23 zones and 9 confirmed cases (last case 6 Aug). INSP links it to the Niania axis and warns of a risk of **"urban, riverine and cross-border diffusion"**.
- **12 samples from suspected cases originating in Bas-Uélé Province** were received and unpacked in Kisangani on **3 August** and again on **4 August**, **with no confirmed case reported there**. Bas-Uélé is the province adjacent to the **Central African Republic**, immediately west of Haut-Uélé, and was described on 26 July as being brought "to a minimum level of readiness from a low base". First suspicion signal from the CAR-facing province — so far negative.
- Kabondo (Tshopo) still carries high-risk contacts of a body brought there who "still resist follow-up"; community feedback collected in Tshopo on 5 August included "the disease does not exist" and "you are fabricating cases to make money".

### 3.6 Realized importation precedent — the empirical base rate (the strongest dampener)

- **Uganda: 15 imported and 5 local confirmed cases** (dashboard, 28 July), pathways documented including a truck driver on the DRC–Uganda international route. Importations clustered ~11 May – 19 June and then **stopped**: **zero** importations into Uganda in the 6.7 weeks 21 June → 7 August, while border-zone transmission continued.
- **France** 1 imported case, **no** secondary transmission; **Germany** 1 medevac, **no** secondary transmission.
- **Zero** confirmed importations into any of the other nine neighbours over the 12.1 weeks 14 May → 7 August ≈ **109 country-weeks with 0 events**. A rule-of-three bound puts the 95% upper limit on the *average* per-country weekly hazard at ≈3/109 ≈ **0.028**, with a central value well below 0.01.
- WHO (2 Aug): **"no new international spread was detected during the reporting period"**, and "although Uganda and France have reported no additional cases since their previous imported events, sustained transmission in eastern DRC continues to pose a significant risk of cross-border spread". No new country has reported a case since Germany on 12 July.

### 3.7 Countervailing measures and preparedness (dampeners)

- **Uganda:** temporary closure of official DRC crossings from 27 May, last evidenced in force **19 July** (no later update — an uncertainty, §7); nationwide alert management, surveillance for non-trauma deaths, community-based surveillance, PoE screening with **enhanced surveillance and digital Passenger Locator Form requirements** (WHO, 26 July); two mobile laboratories at **Bwera and Arua**; all 831/836 contacts closed; 2,482 persons tested for 20 cases. WHO (2 Aug): Uganda "remains at high risk of reintroduction".
- **Regional preparedness improved in the anchor fortnight (WHO, 2 Aug):** readiness assessment coverage rose from 30 to **31 of 47** Member States (64% → 66%); average readiness among Priority 1 and 2 countries unchanged at **58%**; **repeat readiness assessments expanded from three to six high-priority countries — Kenya, Rwanda and Zambia joining Angola, South Sudan and Tanzania**; regional deployments continued in Burundi, CAR and DRC, **with South Sudan added during the reporting period**. WHO also plans to extend rapid community assessments to Uganda and South Sudan.
- **South Sudan** specifically: tabletop exercise 13 June, two treatment units assessed, ToT for 80+ frontline workers in Juba, completed repeat readiness assessment (19 July), tri-country DRC–Uganda–South Sudan coordination (26 July), regional deployment added (2 Aug).
- **Kenya:** designated isolation units assessed and SOPs finalised "for a potential importation event" (12 July), plus a completed repeat readiness assessment (2 Aug).
- **Rwanda** maintains entry restrictions on travellers who had been in DRC/Uganda/South Sudan; 18 countries maintain travel measures (to 17 July). WHO/Africa CDC continue to advise **against** border closures, recommending open borders with strengthened PoE screening, referral, traveller sensitisation and contact follow-up around **Mahagi, Aru and Ariwara**.
- **No licensed BDBV vaccine.** Only PARTNERS and EBO-PEP (obeldesivir PEP, 41 participants on 5 August), confined to DRC treatment centres. A neighbour cannot ring-vaccinate around an importation — this raises P(local | imported) but not P(imported).

### 3.8 Authoritative overall risk levels (calibration ceiling/floor)

- PHEIC 16 May: **low globally, high regionally**.
- WHO (7 June, unrevised in kind since): DRC national risk **very high**; risk for **countries sharing land borders with the affected countries HIGH**; other African-region and global risk low.
- **WHO (2 August, the newest authoritative statement):** overall public health risk in the DRC "remains very high, the outbreak continuing to expand"; **"the risk of further national and international spread remains high because transmission continues along major internal and cross-border mobility corridors linking the outbreak to Uganda, South Sudan and other neighbouring countries"**.
- WHO regional priority tiers (unchanged since 7 June): **1A** DRC, Uganda; **1B** South Sudan, Burundi, Rwanda; **2** Angola, CAR, Republic of the Congo, Ethiopia, Kenya, Tanzania, Zambia; **3** all others. Still the main in-repo authority for ranking the neighbours. (Not re-issued since Uganda's declaration; Uganda's 1A label now reflects exposure, not active transmission.)

---

## 4. Method: constant weekly hazard → cumulative probability (arithmetic by hand)

For each neighbour I set a **constant weekly hazard λ** of a *detected* imported BDBV case and accumulate over the true exposure window:

> **P(imported by +k) = 1 − (1 − λ)^{w_k}**, with w_k = days_from_anchor / 7 = 1.286 / 2.286 / 3.286 / 4.286, rounded to 2 dp.

A constant λ is retained despite the ~10% re-acceleration in §3.1: four weeks is short relative to the doubling implied by a 10% weekly step, and the export-relevant border zones (§3.2) did not accelerate uniformly (Aru up, Mahagi revised down). Using w_k rather than a flat k=1..4 corrects for the Friday anchor; it adds ~2 days of hazard at every horizon.

**Calibration of the λ scale (evidence, not memory):**
1. **Floor:** 0 detected importations in ≈109 country-weeks for the nine non-Uganda neighbours (§3.6) → rule-of-three 95% bound on the *average* per-country weekly rate ≈0.028, central value well under 0.01.
2. **Uganda's own record:** 15 importations in ~6 weeks with an open/closing border, then **0 in 6.7 weeks** with screening running. λ_Uganda = 0.085 implies P(≥1 in 6.7 weeks) = 1 − 0.915^6.7 = 1 − e^(−0.595) = 0.45, so observing zero had ≈55% probability — consistent, and it is why I did not go to 0.10.
3. **Ceiling:** WHO's "high" for land-border countries and its 26 July statement that Uganda and South Sudan are at high importation risk, reaffirmed in substance on 2 August.
4. Everything between is scaled by (a) WHO priority tier, (b) whether the DRC province across that border has active transmission, (c) days since the last case in the nearest affected health zone, (d) evidenced PoE/readiness on both sides.

For **local_transmission**:

> **P(local by +k) = P(imported by +k) × c_k**,

where c_k is the probability that, given a detected importation inside the window, at least one **onward generation** is also established and detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact-follow-up and 42-day "twice the maximum incubation period" rules — plus confirmation delay) must fit in the window. Baseline **c = 0.10 / 0.18 / 0.24 / 0.29** (nudged up from last round's 0.08/0.16/0.22/0.27 for the 2 extra days), adjusted **up** for weak-detection/weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity (Kenya, Rwanda, Tanzania). The empirical anchor is the contrast in §3.6: Uganda's importations generated 5 local cases and 4 health-worker infections in a weak-IPC private-clinic setting, whereas France and Germany generated none. **c_k itself is a structural prior** (no in-repo estimate exists).

### Per-neighbour assessment, λ, and numbers

**1. Uganda — highest (λ = 0.085/wk → 0.11 / 0.18 / 0.25 / 0.32).** *(prior round +4: 0.28)*
Still the only country in the set with **realized land importation** (15 imported cases, five documented pathways including long-haul trucking), and all four WHO-named cross-border corridors point at it. Upward this week: **Aru reactivated on 5 August** with a 100%-CFR community-death profile; **Tchomia** active to 3 August at 45 cases/24 deaths; **Beni** active to 5 August on the Beni–Kasindi route; the **unswabbed corpse moved from Ombayi (Ariwara) to Uganda on 4 August**; and Ituri's own interception collapsed to **1 of 18 strategic points operating without interruption** on 7 August. Downward this week: **WHO revised Mahagi from 10 to 4 cases**, last case 27 July (11 days), and Ariwara/Boga are 18/17 days quiet; Uganda retains cleared contact machinery, mobile labs at Bwera and Arua, enhanced surveillance and Passenger Locator Forms, and the most sensitive detection in the set — which raises P(*observed* importation) for a given true arrival rate but also means arrivals are being actively looked for and none has been found in 6.7 weeks. Net: λ 0.080 → 0.085. Of the +0.04 move at +4, ≈0.02 is the longer window and ≈0.02 is evidence.
Cumulative unrounded: 0.1080 / 0.1838 / 0.2532 / 0.3166.
`local_transmission` with c = 0.10/0.18/0.24/0.29 (baseline; fresh ETU and cleared contacts, offset by the precedent that onward transmission did occur there): 0.0108 / 0.0331 / 0.0608 / 0.0918 → **0.01 / 0.03 / 0.06 / 0.09**.

**2. South Sudan — second, and the largest upgrade of the round (λ = 0.055/wk → 0.07 / 0.12 / 0.17 / 0.22).** *(prior round +4: 0.17)*
Four independent pieces of new evidence push the same way. (i) **Aru**, its direct border health zone, recorded a confirmed case on **5 August** — 2 days before the anchor, against 16 days at the last round — and all 6 of its cases are community deaths (CFR 100%), i.e. arrivals there are detected only post-mortem. (ii) **Haut-Uélé**, the province facing South Sudan, grew **61 → 91 confirmed (+49%) in five days**, added **Gombari** as a sixth affected zone on 5 August, and **has no standard treatment centre in any of its six affected zones**. (iii) Its border interception is the weakest in the country — **10 of 38 priority points (26.3%)** on 7 August with stock-outs of PPE, inputs and water and unpaid providers — and on that day **nine Haut-Uélé PoE alerts were notified and none was validated, isolated or referred**. (iv) The corpse in transit on 4 August was that of a **Sudanese national**. WHO (26 July, reaffirmed in substance 2 Aug) names South Sudan with Uganda as at **high risk of importation** via the **Ariwara–Aru–Mahagi corridor … onward to Eastern Equatoria State**. Holding it down: **Aba and Doruma remain in alert mode without confirmed cases** (13 July, unchanged); 12.1 weeks with zero importations anywhere; and South Sudan is among the six countries with a completed repeat readiness assessment and was **added to regional preparedness deployments in the week to 2 August**. λ 0.045 → 0.055; of the +0.05 at +4, ≈0.01 is the window and ≈0.04 is evidence.
Cumulative unrounded: 0.0702 / 0.1213 / 0.1696 / 0.2154.
`local_transmission` with c = 0.14/0.24/0.32/0.38 (raised: weak peripheral IPC in the Equatorias offsets improved Juba capacity): 0.0098 / 0.0291 / 0.0543 / 0.0819 → **0.01 / 0.03 / 0.05 / 0.08**.

**3. Rwanda — third (λ = 0.021/wk, unchanged → 0.03 / 0.05 / 0.07 / 0.09).** *(prior +4: 0.08)*
Its adjacent DRC districts remain quiet: **Goma** ended (last case 25 May), **South Kivu** ended (last case 29 May, 42 days passed 7 July, still nothing at 7 August). **Lubero**, newly affected on 2 August on the Butembo–Beni–Goma axis, **stayed at 1 case with no further confirmation through 7 August** — last round's southward-push signal did not develop. North Kivu remains active overall (470 cases, 12/34 zones, last case 7 Aug, CFR 67%) and WHO still names Butembo–Beni–Goma as the corridor connecting the epicentre to major population centres, with Goma the funnel to Rwanda. Rwanda is Priority **1B**, has a shared contingency plan, maintains **entry restrictions** on travellers from DRC/Uganda/South Sudan, and **completed a repeat readiness assessment in the week to 2 August** (new this round). λ unchanged; the whole +0.01 at +4 is the window effect.
Cumulative unrounded: 0.0269 / 0.0474 / 0.0674 / 0.0870.
`local_transmission` with c = 0.08/0.15/0.20/0.25 (lowered: 1B, plan, entry restrictions, repeat assessment): 0.0022 / 0.0071 / 0.0135 / 0.0218 → **0.01 / 0.01 / 0.01 / 0.02**.

**4. Burundi — (λ = 0.015/wk → 0.02 / 0.03 / 0.05 / 0.06).** *(prior +4: 0.05)*
Land border only with **South Kivu, where the episode has ended**. But the province is no longer wholly inert: WHO (2 Aug) reports that **an imported confirmed death from Tshopo Province generated new contacts requiring follow-up in South Kivu — 55 contacts**, all of whom Africa CDC records as under follow-up. That is a live, if indirect, re-seeding pathway into the province facing Burundi, and it is why λ ticks 0.014 → 0.015. Offsetting: a WHO regional preparedness deployment to Burundi remains ongoing (19 July, still listed 2 Aug); the Ruzizi/Uvira axis carries enormous but **100%-screened** traffic (83,848–89,416 travellers at South Kivu's nine points). Priority **1B**. (The density of the Uvira–Bujumbura pair specifically is a structural prior.)
Cumulative unrounded: 0.0192 / 0.0340 / 0.0485 / 0.0627.
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.0021 / 0.0065 / 0.0126 / 0.0194 → **0.01 / 0.01 / 0.01 / 0.02**.

**5. Central African Republic — (λ = 0.013/wk → 0.02 / 0.03 / 0.04 / 0.05).** *(prior +4: 0.04)*
Land border with DRC's **Bas-Uélé / Nord-Ubangi**. The new evidence is specific: **12 samples from suspected cases originating in Bas-Uélé Province** were received and unpacked at Kisangani on **3 August** and again on **4 August**, **with no confirmed case reported there** — the first suspicion signal from the CAR-facing province, so far negative. Bas-Uélé was described on 26 July as being brought to "a minimum level of readiness from a low base", and it sits immediately west of the province growing at +49%/week, whose new zone **Gombari** pushes the front further north. WHO Priority **2**, with a regional preparedness deployment **ongoing** (CAR is one of only four countries in that status at 2 August). Weak health system and insecurity raise both undetected arrival and onward transmission. λ 0.011 → 0.013.
Cumulative unrounded: 0.0167 / 0.0295 / 0.0421 / 0.0545.
`local_transmission`, c = 0.17/0.28/0.36/0.42 (highest in the set): 0.0028 / 0.0083 / 0.0152 / 0.0229 → **0.01 / 0.01 / 0.02 / 0.02**.

**6. Republic of the Congo — (λ = 0.010/wk → 0.01 / 0.02 / 0.03 / 0.04).** *(prior +4: 0.03)*
The Congo River corridor stopped being hypothetical this week: INSP's reports of 3 and 4 August carry an immediate-action recommendation to trace **an Ebola death that occurred on a boat which left Kisangani between 19 and 21 July**, contacts shared, **destination unnamed**; and **Bafwasende** became Tshopo's sixth affected zone on 5 August on the Kisangani–Nia-Nia axis, with INSP warning explicitly of "urban, **riverine** and cross-border diffusion". Tshopo's PoE activation is 4–6 of 19 (21–32%) and denial is being broadcast in Kisangani. Against that: the route to Brazzaville still needs Kisangani → Kinshasa → the Pool, **Kinshasa has reported no cases**, barge transit is slow (structural prior), and ~2.5 weeks have passed since the boat departed with no downstream confirmation. λ 0.008 → 0.010, deliberately kept below CAR's.
Cumulative unrounded: 0.0128 / 0.0227 / 0.0325 / 0.0422.
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.0014 / 0.0043 / 0.0085 / 0.0131 → **0.01 / 0.01 / 0.01 / 0.01**.

**7. Tanzania — (λ = 0.007/wk, unchanged → 0.01 / 0.02 / 0.02 / 0.03).** *(prior +4: 0.03)*
Borders the DRC across Lake Tanganyika — far from all six affected provinces, and the nearest (South Kivu) has no transmission — plus Uganda, Rwanda and Burundi, none of them currently affected. WHO Priority **2** and one of the six high-priority countries with a **completed repeat readiness assessment** (2 Aug). Its role as a large regional transport hub is a structural prior.
Cumulative unrounded: 0.0090 / 0.0159 / 0.0228 / 0.0297.
`local_transmission`, c = 0.08/0.15/0.20/0.25: 0.0007 / 0.0024 / 0.0046 / 0.0074 → **0.01 / 0.01 / 0.01 / 0.01**.

**8. Kenya — (λ = 0.0055/wk → 0.01 / 0.01 / 0.02 / 0.02).** *(prior +4: 0.02)*
**No land border with the DRC**; exposure is strictly second-order, because both relevant intermediaries — Uganda and South Sudan — are unaffected. Retained above the far southern/western neighbours because the repo evidences the trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route), because air exportation is realized (France, Germany), and because WHO assessed Kenya's designated isolation units and finalised SOPs "for a potential importation event" (12 July) and Kenya **joined the repeat-readiness-assessment group in the week to 2 August**. λ nudged 0.006 → 0.0055 to preserve its ranking below Tanzania once the longer window is applied. WHO Priority **2**.
Cumulative unrounded: 0.0071 / 0.0125 / 0.0180 / 0.0234.
`local_transmission`, c = 0.07/0.13/0.18/0.22 (lowest: assessed isolation units + finalised SOPs + repeat assessment): 0.0005 / 0.0016 / 0.0032 / 0.0052 → **0.01 / 0.01 / 0.01 / 0.01**.

**9. Zambia — (λ = 0.005/wk, unchanged → 0.01 / 0.01 / 0.02 / 0.02).** *(prior +4: 0.02)*
Border with DRC's Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** in the repo's spread records, and ~1,500–2,000 km from Ituri. The mechanism is the mining/trucking circuit INSP repeatedly names ("artisanal mining activities"), with **Nia-Nia / PK 51** as the outbreak's mining epicentre and now the explicit source of both new 5 August health zones — a real but indirect labour-circuit link (the Kasumbalesa crossing itself is a structural prior). WHO Priority **2**, and Zambia **joined the repeat-readiness-assessment group** on 2 August.
Cumulative unrounded: 0.0064 / 0.0114 / 0.0163 / 0.0213.
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.0007 / 0.0022 / 0.0042 / 0.0066 → **0.01 / 0.01 / 0.01 / 0.01**.

**10. Angola — lowest (λ = 0.003/wk, unchanged → 0.01 / 0.01 / 0.01 / 0.01).** *(prior +4: 0.01)*
Border with Kongo Central / Kwango / Lunda — none affected; the greatest distance from active transmission in the set. WHO Priority **2** and one of the six countries with a completed repeat readiness assessment showing significant improvement.
Cumulative unrounded: 0.0039 / 0.0068 / 0.0098 / 0.0128 (the +1 value sits below the 0.01 reporting floor and is reported at the floor).
`local_transmission`, c = 0.11/0.19/0.26/0.31: 0.0004 / 0.0013 / 0.0026 / 0.0040 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

### Change versus the prior round (2026-08-04)

| neighbour | prior +4 imported (28 d) | this round +4 (30 d) | of which window effect | driver of the evidence component |
|---|---|---|---|---|
| Uganda | 0.28 | **0.32** | ≈+0.02 | Aru reactivated 5 Aug; unswabbed corpse Ombayi→Uganda 4 Aug; Ituri PoE 1/18 strategic points; **offset by WHO revising Mahagi 10 → 4 cases** |
| South Sudan | 0.17 | **0.22** | ≈+0.01 | Haut-Uélé 61 → 91 (+49%) in 5 days, Gombari newly affected, no standard ETC in any of its six zones, PoE 10/38 with nine unreferred alerts; Aru case 5 Aug |
| Rwanda | 0.08 | **0.09** | +0.01 | none — Lubero stalled at 1 case; South Kivu/Goma still ended; Rwanda completed a repeat readiness assessment |
| Burundi | 0.05 | **0.06** | ≈+0.005 | 55 contacts under follow-up in South Kivu from a Tshopo-imported death |
| CAR | 0.04 | **0.05** | ≈+0.005 | 12 suspect samples from **Bas-Uélé** tested at Kisangani (3–4 Aug), all unconfirmed |
| Republic of the Congo | 0.03 | **0.04** | ≈+0.003 | confirmed Ebola death on a **boat that left Kisangani 19–21 July**, destination unknown; Bafwasende newly affected |
| Tanzania | 0.03 | **0.03** | — | unchanged |
| Kenya | 0.02 | **0.02** | — | unchanged; repeat readiness assessment completed |
| Zambia | 0.02 | **0.02** | — | unchanged; repeat readiness assessment completed |
| Angola | 0.01 | **0.01** | — | unchanged |

---

## 5. `ANY_NEIGHBOUR` aggregate

**Assumption stated:** **approximate independence** across neighbours, ANY = 1 − ∏(1 − p_i) over the ten neighbours. This is only approximate: a regional surge (further Haut-Uélé growth spilling along the Aru/Aba–Doruma frontier, or one importation triggering heightened detection everywhere) would raise several p_i together, so the true joint probability of "≥1 neighbour" is somewhat **below** the independent product for the same marginals. The independent value is reported as instructed and is best read as a mild upper bound.

Aggregates are computed from the **unrounded** per-country hazards (the model's actual inputs), because 4–8 of the ten neighbours sit on the **0.01 reporting floor** and multiplying floored values inflates the aggregate — badly so for `local_transmission`.

**imported_case:**

| horizon | unrounded p_i (UG, SS, RW, BI, CF, CG, TZ, KE, ZM, AO) | Σ p_i | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|
| +1 | .1080 .0702 .0269 .0192 .0167 .0128 .0090 .0071 .0064 .0039 | 0.2802 | 0.74842 | 0.25158 | **0.25** |
| +2 | .1838 .1213 .0474 .0340 .0295 .0227 .0159 .0125 .0114 .0068 | 0.4853 | 0.59729 | 0.40271 | **0.40** |
| +3 | .2532 .1696 .0674 .0485 .0421 .0325 .0228 .0180 .0163 .0098 | 0.6802 | 0.47764 | 0.52236 | **0.52** |
| +4 | .3166 .2154 .0870 .0627 .0545 .0422 .0297 .0234 .0213 .0128 | 0.8656 | 0.38044 | 0.61956 | **0.62** |

Bounds check against the **reported 2-dp CSV values** (so the check is reproducible from the CSV): Σ = 0.30 / 0.48 / 0.68 / 0.86 and max = 0.11 / 0.18 / 0.25 / 0.32 —
0.11 ≤ 0.25 ≤ 0.30 ✔; 0.18 ≤ 0.40 ≤ 0.48 ✔; 0.25 ≤ 0.52 ≤ 0.68 ✔; 0.32 ≤ 0.62 ≤ 0.86 ✔

**local_transmission:**

| horizon | unrounded p_i (UG, SS, RW, BI, CF, CG, TZ, KE, ZM, AO) | Σ p_i | ANY = 1−∏(1−p_i) | **reported** |
|---|---|---|---|---|
| +1 | .0108 .0098 .0022 .0021 .0028 .0014 .0007 .0005 .0007 .0004 | 0.0315 | 0.0311 | **0.03** |
| +2 | .0331 .0291 .0071 .0065 .0083 .0043 .0024 .0016 .0022 .0013 | 0.0958 | 0.0924 | **0.09** |
| +3 | .0608 .0543 .0135 .0126 .0152 .0085 .0046 .0032 .0042 .0026 | 0.1793 | 0.1673 | **0.17** |
| +4 | .0918 .0819 .0218 .0194 .0229 .0131 .0074 .0052 .0066 .0040 | 0.2740 | 0.2464 | **0.25** |

**Declared rounding artefact.** Aggregating the *rounded* 2-dp values would instead give ≈0.10 / 0.13 / 0.19 / 0.25 for `local_transmission`, because `0.01` in the CSV is a **reporting floor** meaning "≤0.01 and not zero", not a literal 1%. Those figures should be read as upper bounds on the early horizons; the reported 0.03 / 0.09 / 0.17 / 0.25 are the central view. The same effect on `imported_case` is ≤0.02 and is immaterial.

Bounds check against the reported CSV values: Σ = 0.10 / 0.14 / 0.20 / 0.28; max = 0.01 / 0.03 / 0.06 / 0.09 —
0.01 ≤ 0.03 ≤ 0.10 ✔; 0.03 ≤ 0.09 ≤ 0.14 ✔; 0.06 ≤ 0.17 ≤ 0.20 ✔; 0.09 ≤ 0.25 ≤ 0.28 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.03 ≤ 0.25; 0.09 ≤ 0.40; 0.17 ≤ 0.52; 0.25 ≤ 0.62 ✔

---

## 6. Leading indicators to watch (would trigger a re-issue)

1. **Aba / Doruma (Haut-Uélé) moving from "alert mode" to a confirmed case** — now the single most direct precursor for South Sudan, and the more so because Haut-Uélé is growing at ~+49%/five days. Would roughly double λ_South Sudan. The repo's last statement on these zones is 13 July; a fresh statement either way is high-value.
2. **Whether Haut-Uélé's PoE referral chain closes.** Nine alerts notified there on 7 August, **none validated, isolated or referred**, with stock-outs of PPE, inputs and water and unpaid providers, and 10/38 priority points active. Rising activation *with* working referral converts undetected arrivals into detected ones — raising measured `imported_case` while lowering `local_transmission`.
3. **Any new confirmed case in Uganda.** It would be a re-introduction against a cleared baseline and would re-open the Uganda → Kenya / Rwanda / Tanzania / South Sudan chain, lifting four neighbours together. Watch the frozen dashboard (20/2 since 21 June) and the Bwera/Arua mobile labs. Watch specifically for any follow-up on the **unswabbed Sudanese corpse that crossed from Ombayi to Uganda on 4 August**.
4. **Whether Uganda reopens its official DRC crossings** now that its outbreak is over. The repo last evidences the closure in force on 19 July; reopening would raise λ_Uganda materially, while continued closure keeps pushing movement to informal crossings.
5. **Aru's trajectory.** Six cases, six deaths, all community — a zone on the Uganda *and* South Sudan border where cases are found only post-mortem. Any Aru case with a documented cross-border exposure is the key signal for both countries.
6. **The Kisangani boat death (departed 19–21 July).** The contact list has been shared but no destination is named. A confirmed case downstream — or in Mbandaka/Kinshasa — would sharply raise the Republic of the Congo.
7. **Bas-Uélé.** Twelve suspect samples tested negative at Kisangani on 3–4 August. A first *confirmed* Bas-Uélé case would roughly double λ_CAR.
8. **Tchomia and Beni** (last cases 3 and 5 August) and whether **Mahagi** stays quiet past 21 days from 27 July (i.e. past 17 August) — the two halves of the Uganda signal pulling in opposite directions.
9. **North Kivu's southward push** — Lubero has stalled at one case since 2 August; a second Lubero case or any case in Rutshuru/Goma is the direct precursor for Rwanda.
10. **WHO's next weekly situation report** (report 13, expected with data as of 2026-08-09; the newest in the repo is 2 August): any re-tiering of the priority framework, or any change to the "high" risk of international spread.

---

## 7. Key uncertainties and structural priors (labelled)

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie, the Northern (Mombasa) Corridor and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography / structural prior. Only the *existence* of intense cross-border movement with Uganda and South Sudan, the WHO-named corridors, the trucking-route importation, the Kasindi/Ombayi body movements, the Kisangani boat death, the Bafwasende/Wanie-Rukula river extension and the measured PoE traveller volumes are evidenced in the repo.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; anchored qualitatively on the Uganda (5 local cases, 4 HCW infections) versus France/Germany (none) contrast and on a BDBV serial interval inferred from the repo's 21-day contact-follow-up and 42-day rules.
- *Relative national detection/response capacity.* That Rwanda, Kenya and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities plus a structural prior; the repo gives no country-by-country readiness scores, only the 58% Priority 1–2 average and the list of six countries with completed repeat assessments.
- *Effect of Uganda's end-of-outbreak declaration on its border posture.* Not evidenced. I assume the closure and PoE screening persist through the window (as last reported on 19 and 26 July); relaxation would push λ_Uganda up.
- *Geographic placement of Gombari relative to the South Sudan frontier.* Treated as static geography; the repo evidences only that Gombari is a Haut-Uélé health zone, that its case was imported from PK-51 Niania, and that its Apodo point of control carried 3,177 crossings on 30 July.

**Uncertainties:**
- **Anchor-date discrepancy.** The processed CSV dates 4,209/1,916 to 2026-08-08 while INSP SitRep N°085 dates the same figures to reporting day 2026-08-07. I used the national authority's date (§2.3). If the CSV label is right, every `days_from_anchor` is one lower and all probabilities fall by ≈0.005 — immaterial at 2 dp except possibly for Uganda's +1.
- **Source-side data quality is visibly degrading.** Two of the last four CSV rows are corrupt or incomplete (§2.3); INSP's own narrative and tables disagreed on alert counts on 3 August; North Kivu's death total had to be corrected by two units on 4 August; and WHO revised Mahagi from 10 to 4 cases between reports 11 and 12. Where sources disagree on a matching date I used the more authoritative one (WHO / INSP over Africa CDC aggregation) and said so.
- **Detection, not arrival, defines the event.** In South Sudan, CAR or Zambia an importation could plausibly occur inside the window and be laboratory-confirmed after it — the DRC's own index cluster ran ~6 weeks before confirmation. This truncates all `imported_case` probabilities and, more strongly, all `local_transmission` probabilities. The bias is largest exactly where the expansion is newest: Haut-Uélé at 26.3% PoE activation with an unclosed referral chain, and Tshopo at 21–32%.
- **The nine unreferred Haut-Uélé alerts cut both ways.** They are the first alerts ever notified in that province, so detection is improving; but none was validated or referred, so the same evidence says an arriving case there would not be captured. I priced this as a net increase in λ_South Sudan and a net increase in c_k for South Sudan.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 6.7-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so it may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival.
- **No BDBV vaccine.** Any neighbour with an importation must rely on classic containment; PARTNERS and EBO-PEP are confined to DRC treatment centres. This is why `local_transmission` is not pushed to a negligible fraction of `imported_case` at +3/+4.
- **Correlated risk makes the independence assumption optimistic.** The most likely correlated scenario is now a Haut-Uélé-driven event that raises South Sudan, CAR and (via Aru) Uganda together.
- **Twelve weeks of zero importations is the strongest single argument against all of these numbers.** 0 events in ≈109 country-weeks is real evidence that the regional barrier is holding better than corridor-based reasoning suggests. It is the main reason the nine non-Uganda neighbours stay at or below 0.22 at +4 despite WHO's "high" language.
- **Interior values by design.** No probability is 0.00 or 1.00. Both extremes of the sheet (the 0.01 floor and 0.62) carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 8. Self-check performed

- All 88 probabilities ∈ [0,1], 2 dp. ✔
- Non-decreasing across +1 → +4 for all 11 `neighbour_country` values × 2 events. ✔
- `local_transmission ≤ imported_case` at every neighbour × horizon (equality only where both sit on the 0.01 reporting floor — Angola at every horizon, RoC/Tanzania/Kenya/Zambia at the early horizons — flagged in §5). ✔
- `ANY_NEIGHBOUR`: max_i p_i ≤ ANY ≤ Σ_i p_i for both events at all four horizons, checked against the reported CSV values (tables in §5). ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- Row count: 10 neighbours × 2 events × 4 horizons = 80, plus 8 aggregate rows = **88 data rows** + header. 8 rows per neighbour. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`, identical to `forecasts/spread/2026-08-04.csv` and `2026-07-28.csv`; neighbour ordering identical to the 2026-08-04 round. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France and Germany absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `days_from_anchor` = 9/16/23/30 from anchor 2026-08-07; horizon dates are Sundays verified against the WHO AFRO weekly cadence (…07-19, 07-26, 08-02) and the Uganda dashboard weekday (2026-07-28 = Tuesday). ✔
- Every epidemiological figure cited above traces to a file listed in §1; no internet, no code execution, all arithmetic done by hand and shown. ✔
