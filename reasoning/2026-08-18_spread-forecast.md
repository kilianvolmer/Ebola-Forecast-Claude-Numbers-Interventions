# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-08-18 (Tuesday; supplied by the run context — no clock available)
**anchor:** 2026-08-15 — DRC national cumulative **4,945 laboratory-confirmed cases and 2,325 confirmed deaths** (CFR 47.0%), **six affected provinces**, **55 of 151 health zones (36.4%)** and 246 of 3,104 health areas, INSP situation report **N°093**
**source_countries:** `DRC` (see §2.1 — Uganda's outbreak remains *ended*; it is priced as a neighbour at re-introduction risk)
**output:** `forecasts/spread/2026-08-18.csv` (88 data rows = 10 neighbours × 2 events × 4 horizons + 8 `ANY_NEIGHBOUR` rows)

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

---

## 1. Sources actually read (repository only, no internet, no code execution)

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths 2026-05-14 → last row **2026-08-15**. Rows used: 3,262/1,437 (07-26), 3,674/1,621 (07-31), 3,802/1,707 (08-02), 3,973/1,801 (08-04), 4,209/1,916 (row labelled 08-08), 4,381/2,011 (08-09), 4,449/2,061 (08-10), 4,566/2,128 (08-11), 4,665 (08-12), 4,727 (08-13), 4,843 (08-14), **4,945/2,325/1,040 recovered (08-15)**. Three parsing artefacts flagged in §2.3 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-08-11** (4,566 / 2,128 / 918 recovered / 570 in isolation); `insp_fallback` date **2026-08-15**, report **N°93**, `insp.cd/sitrep-n093-mvebdb-15-08-2026/`, values 4,945 / 2,325 / 1,040; `insp_gap_fallbacks` pin N°090→12 Aug, N°091→13 Aug, N°092→14 Aug, N°093→15 Aug (i.e. the CSV date labels on the newest rows *are* INSP reporting days) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and **2026-07-28**, identical: 20 confirmed, 2 deaths, **15 imported / 5 local**, 0 active contacts, 821 of 831 contacts completed 21-day follow-up, 2,482 persons tested, 5,465 travellers screened, 18 recoveries |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily case series 2026-05-15 → **2026-07-28**; last new case **2026-06-21** (cumulative 20); 0 new cases on every day from 06-22 to 07-28 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of "**Tuesday, 28 July 2026**", "**Updated 21 days ago**" (i.e. scraped ≈ **18 August 2026**, this round's forecast date) with the counter still at 20 confirmed. Also fixes the weekday grid: 2026-07-28 = Tuesday ⇒ 2026-08-23/30 and 09-06/13 are Sundays |
| `data/spread-summaries/spread_summary.json` | 50 location records. Country records **DRC** (active, last case **2026-08-15**), **Uganda** (**ended**, declared over 28 July 2026, last case 2026-06-21), France (`silent`), Germany. Province records Ituri (active, 08-15), North Kivu (08-15), Haut-Uélé (08-15), Tshopo (08-14), **Bas Uélé (NEW, active, first case 08-01, confirmed 08-12)**, South Kivu (**ended**, 05-29). Border health-zone records **Aru** (08-09), **Tchomia** (08-13), **Mahagi** (07-27), **Ariwara** (silent, 07-20), **Boga** (silent, 07-21), **Beni** (08-15). New/re-activated zones **Buta** (Bas Uélé, 08-12), **Mabalako** (re-introduction 08-12), **Tshopo HZ** (08-13), Gombari (08-05), Bafwasende (08-05), Vuhovi (08-12), Gety (08-14) |
| `data/spread-summaries/screened_reports.json` + `report_history` blocks | Newest reports ingested into the spread records: **INSP daily to reporting day 2026-08-15** (SitRep N°093, screened 2026-08-17); Africa CDC executive briefs to **2026-08-09** (No. 84); **WHO AFRO weekly external situation report 12, data as of 2026-08-02 — still the newest WHO weekly in the repo** |
| `data/context-summaries/context_summary.json` | WHO overall risk statement to **2 August 2026**; WHO regional priority framework and readiness to 2 August; South Sudan risk/readiness to 26 July; Kenya to 12 July; Bas-Uélé readiness entry to 6 August; alert management, PoE functionality, contact follow-up, IPC, security and community-behaviour entries to **15 August 2026** |
| `data/context-summaries/screened_reports.json` | Screening log: INSP files for 12–15 August screened on 15/16/**17** August; newest AfroWHO file remains `2026-08-02_afro_who_reports.pdf`; newest Africa CDC file `2026-08-09_bundibugyo_sitrep.pdf` |
| `data/npi-summaries/npi_summary.json` | DRC PoE/PoC screening and activation series to **15 August 2026**; alert/body interceptions to 15 August; Uganda measures (temporary closure of official DRC crossings from 27 May, last evidenced **19 July**; PoE screening, Passenger Locator Forms, holding facilities, mobile labs Bwera/Arua); 18 countries with travel measures (to 17 July); Rwanda/Canada/US/Bahrain/Jordan entry restrictions on travellers from DRC/Uganda/South Sudan; Haut-Uélé Niania–Wamba axis closure + 21-day quarantine centre (5 Aug); WHO "Fleuve sans Ebola" training of 85 river shipowners in Tshopo (3–4 Aug); Nia-Nia inter-provincial control point reinforced with the 32nd military region (15 Aug) |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine.** PARTNERS (MBP134 + remdesivir, launched 2 July) and EBO-PEP (obeldesivir post-exposure prophylaxis, commenced 14 July) trials, confined to DRC treatment centres (60 participants on 5 August: 40 CTE CME, 20 CTE Elikya); Ituri bed capacity 991 on 14–15 August; Haut-Uélé still without a standard treatment centre on 15 August |
| `reasoning/2026-08-11_spread-forecast.md`, `forecasts/spread/2026-08-11.csv`, `2026-08-04.csv`, `2026-07-28.csv` | **Prior** rounds. Schema, neighbour set and row ordering reproduced exactly. Used as a prior, not copied — every λ is re-derived below |

---

## 2. Frame

### 2.1 Affected (source) country set — `DRC` only, and why this differs from the task's default wording

My standing instruction names DRC **and Uganda** as the currently affected countries and lists a nine-country neighbour set. The repository does not support that: it must be adjusted, exactly as the instruction's own clause "adjust the neighbour set if this set changes" requires.

- `spread_summary.json`'s Uganda country record is **`ended`** — "Uganda's Ministry of Health declared the outbreak over on 28 July 2026 … any later confirmed case in the country would constitute a re-introduction". Africa CDC briefs No. 74–83 (reporting dates 30 July – 8 August) each repeat that Uganda's 20 cases / 2 deaths "are retained only as historical continental totals and are not included in DRC operational indicators".
- The Uganda case series ends 2026-07-28 with **zero new cases on every day since 2026-06-21**, and the dashboard metadata records it as scraped "**21 days**" after its 28 July as-of date — i.e. **on 18 August, today** — still showing 20 confirmed. No re-introduction has been detected.
- WHO report 12 (2 August): Kampala's date of last case **21 June 2026, 42 days elapsed**; Uganda's episode "remains ended".

Therefore, exactly as in the 2026-08-04 and 2026-08-11 rounds:
- **source_countries = `DRC`** (single country), and the CSV keeps that value;
- **Uganda is a neighbour, not a source.** For Uganda, `imported_case` = at least one *new* laboratory-confirmed BDBV case, i.e. a **re-introduction against a cleared baseline**; its historical 20 cases do not count. `local_transmission` = ≥1 onward generation from such a re-introduction.

This also preserves the row structure of `forecasts/spread/2026-08-11.csv` (88 data rows, same ordering), which the round brief asked for, and keeps the four rounds comparable.

### 2.2 Neighbour set (10 countries) — unchanged

The union of DRC's and Uganda's land-border neighbours minus the affected set {DRC}:

**Uganda, South Sudan, Rwanda, Burundi, Central African Republic, Republic of the Congo, Tanzania, Kenya, Zambia, Angola.**

- **Kenya** is retained with the same caveat as the last two rounds: it shares no land border with the DRC and, with Uganda unaffected, it has no adjacency to an affected country. It is kept because it is in the task's enumerated reference set, because the repo evidences a realized long-haul-trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route) and WHO preparedness activity aimed specifically at Kenya, and because dropping it discards information. It is priced as a **second-order neighbour**, below Tanzania at +4. Dropping it would remove 8 rows and lower `ANY_NEIGHBOUR` imported at +4 from 0.63 to ≈0.62.
- **Exclusions.** `spread_summary.json` carries country records for **France** (1 imported case 24 June, no secondary transmission, `silent`) and **Germany** (medevac 12 July, no secondary transmission). Both are isolated imported/medevac cases with no border adjacency → excluded as instructed; used only as evidence that international exportation is realized and that rapid isolation prevented onward spread. **Ethiopia** is a WHO Priority 2 country but shares no land border with the DRC → excluded.
- No neighbour has acquired a country record: after 13.3 weeks there is still **no confirmed BDBV case in any of the nine non-Uganda neighbours**.

### 2.3 Anchor, and the data-quality artefacts around it

**Anchor = 2026-08-15, value 4,945 confirmed / 2,325 confirmed deaths.** This is doubly attested: the CSV's last row, and `insp_fallback` in the metadata (report **N°93**, URL `sitrep-n093-mvebdb-15-08-2026`), and the spread summary's DRC record independently narrates SitRep **N°093 for the reporting day of 15 August 2026** with "101 new confirmed cases and 33 confirmed community deaths nationally, notified in Ituri (89), North Kivu (8), Haut-Uélé (3) and Tshopo (1) … no new health zone was affected. The country reaches 4 945 cumulative confirmed cases and 2 325 confirmed deaths (case fatality 47.0%) … 55 of 151 health zones (36.4%)". Unlike the previous round there is **no anchor-date discrepancy**: the CSV label and the national authority's reporting day agree.

Artefacts noted and **not** used in any arithmetic:
1. Rows **2026-08-12, 08-13, 08-14** have the *deaths* and *recovered* columns transposed (08-12 shows deaths 634 / recovered 2,184, whereas 08-11 shows deaths 2,128 / recovered 918 and 08-15 shows deaths 2,325 / recovered 1,040). Only the confirmed-case column of those rows is usable.
2. The **2026-08-06** row (5 / 53 / 3 / 4) remains a mis-parse and the **2026-08-05** row still carries only `suspected_cases_under_investigation`.
3. The row labelled **2026-08-08** (4,209 / 1,916) is publication-day-labelled: the spread summary attributes those exact figures to INSP **N°085 for the reporting day of 7 August 2026** (89 new cases: Ituri 73, North Kivu 12, Haut-Uélé 4), corroborated by Africa CDC brief No. 82 for 7 August. I therefore treat 4,209 as the **7 August** value.
4. INSP itself flags reconciliation problems: a Makiso-Kisangani case of 14 August was omitted from N°092's cumulative total (hence +102 while 101 new are reported), and 130 confirmed deaths in Ituri treatment centres remain "to be allocated" by health zone on 15 August.

**Weekly week-ending is Sunday — verified.** WHO AFRO weekly external situation reports run … 07-12, 07-19, 07-26, **08-02** (report 12) on a strict 7-day cadence, and the Uganda dashboard pins 2026-07-28 = Tuesday. Hence 2026-08-23, 08-30, 09-06 and 09-13 are Sundays, and 2026-08-18 is a Tuesday.

Horizons are the next four Sunday week-endings **on or after** forecast_date 2026-08-18:

| horizon | horizon_date (Sunday) | days_from_anchor | exposure window w_k = days/7 |
|---|---|---|---|
| +1 | 2026-08-23 | 8 | 1.1429 |
| +2 | 2026-08-30 | 15 | 2.1429 |
| +3 | 2026-09-06 | 22 | 3.1429 |
| +4 | 2026-09-13 | 29 | 4.1429 |

Probabilities are **cumulative** (event observed by the end of the week ending `horizon_date`).

**Why some calendar dates now carry *lower* probabilities than last round.** Last round's +2/+3/+4 were 2026-08-23 / 08-30 / 09-06 — this round's +1/+2/+3. For Uganda, last round gave P(by 08-23) = 0.18 with 16 days of exposure remaining; this round gives 0.10 for the same date. That is not an inconsistency: eight of those sixteen days have now elapsed **with no importation anywhere**, so the residual window is half as long. Only the +4 column (a new, later date) is directly comparable with the prior round's +4 column as a statement about "four weeks ahead"; that comparison is tabulated in §4.

---

## 3. Evidence that drives the export hazard (all traced to §1 files)

### 3.1 Source-side pressure: acceleration, not plateau

- Confirmed cases by INSP reporting day: **31 Jul 3,674 → 7 Aug 4,209** (+535 in 7 days = 76.4/day) → **15 Aug 4,945** (+736 in 8 days = **92.0/day**). Seven-day-equivalent: **≈535 → ≈644 confirmed cases/week, +20.4%.** The previous round measured ≈516 → ≈570 (+10%); the acceleration has itself accelerated.
- Daily new confirmations in the anchor week (N°090–093 plus the laboratory series): 12 Aug **100**, 13 Aug **62**, 14 Aug **116**, 15 Aug **102** (101 reported + 1 omitted from N°092). Ituri test positivity 30.9% on 15 August.
- Geographic count: 51 zones (2 Aug) → 53 (5 Aug) → **54 (12 Aug, Buta)** → **55 of 151 (13 Aug, Tshopo HZ)**, and a **sixth affected province, Bas Uélé**. Distribution on 15 August: Ituri 28/36, North Kivu 12/34, Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34, Bas Uélé 1/11.
- Provincial CFRs: North Kivu **69.9%** (588 cases / 411 deaths, 14 Aug) — "the highest of the affected provinces"; national 47.0%. Late detection persists.
- WHO's newest authoritative statement is still **2 August**: risk in the DRC "remains very high, the outbreak continuing to expand"; "the risk of further national and international spread remains **high** because transmission continues along major internal and cross-border mobility corridors linking the outbreak to Uganda, South Sudan and other neighbouring countries". Nothing in the repo revises that in either direction.

### 3.2 A sixth province — and it is the one facing the Central African Republic

This is the single largest change of the round.

- **Bas Uélé** was "declared newly affected in INSP's situation report N°090 for the reporting day of 12 August 2026, becoming the sixth affected province". Its case is in **Buta** health zone: a male in his twenties, **estimated symptom onset 1 August**, confirmed on 12 August as a **community death confirmed by post-mortem swab** — so 1 confirmed case, 1 confirmed death, CFR 100%. INSP "does not state how the disease reached the province and does not describe the case as imported or locally transmitted". No further Buta case on 13 August.
- **Bas Uélé has no functioning surveillance reporting.** It "does not appear in the provincial alert table of the report on the data of 12 August 2026", and the reports for 13 and 14 August carry **every one of its alert indicators as "not available"**, INSP stating explicitly that Bas-Uélé's alert data are unavailable, "so the province's epidemiological picture cannot be monitored from the outset of its involvement". It **depends on Tshopo's laboratory** for confirmation.
- Its readiness base is thin and recent: a joint INSP/COUSP–WHO mission reached Buta only on **26 July 2026** "to strengthen preparedness … from a low base", briefing 40 of a target 178 hospital staff and training 30 hygienists.
- Context: an onset of 1 August confirmed only on 12 August is an **11-day detection lag** in the province that borders CAR, with a fatal community case as the index detection. That is the classic signature of an undetected chain.

### 3.3 Haut-Uélé keeps compounding, and it faces South Sudan

- Provincial confirmed cases: 61 (2 Aug) → 91 (7 Aug) → 98 (8 Aug) → 113 (9 Aug) → 115 (11 Aug) → 119 (12 Aug) → 123 (13 Aug) → **135 (14 Aug) → 138 (15 Aug)**, 62 deaths (CFR 44.9%). That is **+47 (+51.6%) in the eight days of the anchor window**, against ~17% nationally. On 14 August all 12 of its new cases were in **Wamba**.
- Still **6 of 13 health zones** — no new zone since Gombari (5 Aug) — and INSP repeats on 14 and 15 August that the province **still has no standard treatment centre in any of its six affected health zones** (84 beds mounted; the Wamba transitional isolation centre exceeded its capacity, at one point "four times").
- **Aba and Doruma**, the Haut-Uélé health zones on the South Sudan frontier, "remained only in alert mode, without confirmed cases" — INSP, 13 July, **with no later update in the repository**. This remains the closest available leading indicator for South Sudan; it is still negative, but it is now 33 days stale.
- Operational fragility around that frontier: contact follow-up in Haut-Uélé **61.6% (14 Aug) and 61.8% (714/1,156, 15 Aug)** with four of its health zones not reporting; hygiene kits unavailable in all its zones and a fuel-stock alert (15 Aug); the Red Cross zonal suspension paralysed decontamination and safe burials in **Wamba** on 11 August (lifted after one day); IPC scores in its facilities **29–68% with a proven risk of exposure in six structures** (14 Aug), and the Abiangama health centre at 30% (13 Aug); frontline-worker infection extended to the province (a case admitted at the Isiro ETC, 14 Aug); refusals of safe and dignified burial at Isiro repeatedly, including a body **carried off by the community at Tuluba and left unswabbed on 15 August**.

### 3.4 Border interception degraded materially in the anchor week

- **Ituri's strategic points have all but stopped operating continuously:** only **1 of 18 strategic points (5.6%)** on 8 August, and only **1 of 11 (9.1%)** on 9, 10, 11, 12, 14 and 15 August — against a 100% target — with "weak screening at the Pont-Shari point of control for want of involvement of the uniformed services" (14 and 15 Aug).
- **Haut-Uélé remains at 10 of 38 priority points (26.3%)** on 8, 9, 11, 12 and 13 August "for lack of training, supervision and logistic and financial support"; **Tshopo 6 of 19 (32%)** on 10–11 August and **7 of 20 (35%) with 57.1% completeness** on 15 August; Tshopo transmitted no PoE data at all on some days and was "non-reporting" for alerts on 15 August.
- **A payment strike hit the border network at the anchor.** On **15 August**, "non-payment of the point-of-entry and point-of-control providers in Ituri, North Kivu and Haut-Uele caused a strike that **deprived six points of control of Haut-Uele of reporting**"; the 15 August activation figure is quoted as **94 of 107 (87.9%)** counting only Ituri 60/60, North Kivu 18/18, South Kivu 9/9 and Tshopo 7/20 — Haut-Uélé having dropped out of the denominator.
- **Refusals of screening are rising:** 2,018 (2.6%) in North Kivu on 10 August, 2,100 (2.9%) on 11 August, 2,139 (2.64%) on 13 August, 2,035 (2.46%) on 14 August, **2,187 (2.78%) on 15 August**, "motivated by denial of the disease and fear of being admitted to an Ebola treatment centre"; 465 (1%) in Haut-Uélé on 13 August, mainly at **Aungba (321)** and **Magambe (95)**.
- **Bodies crossing or leaving border zones without laboratory clearance — three fresh instances:** two bodies intercepted at **Ariwara** on **8 August** "could not be sampled because no burial (EDS) team was available"; a **dead body intercepted at the Tchomia point of entry (Kikoga health area)** on **13 August**, the same day an alert at the **Kasenyi point of entry (Tchomia)** was referred to HGR Tchomia; and one body intercepted among four Ituri alerts on 14 August. The prior round's event — the body of a **Sudanese national in transit from Ombayi (Ariwara) to Uganda for burial, notified and validated but not swabbed** on 4 August — is now 11 days old with no case reported in Uganda or South Sudan (a partially resolved negative: BDBV incubation can run to 21 days).
- Traveller volumes remain very large where the network still works: **216,357** screened at 97% on 10 August; 158,613 on 12 August; **221,313** in Ituri + North Kivu on 14 August at 97.4%, plus 84,432 declared in South Kivu at 100%.
- Security: providers and police assaulted at **Mukulia** (7–11 Aug) with authorities not respecting the health protocol; the **Vulindi** point's equipment removed; a health centre in Butsili had to be secured against arson (9 Aug); growing insecurity at **Baego (Bafwasende)** on 15 August. Offsetting: the inter-provincial control point at **Nia-Nia** was reinforced with the 32nd military region on **15 August**, and IOM briefed 15 providers of the **Kasindi** point of entry / Foner Kasindi point of control on 14 August (Kasindi is the main Uganda crossing).

### 3.5 The Uganda-facing zones: active, but not accelerating

- **Tchomia** (Lake Albert, Uganda border): 1 new case and 1 community death on 13 August → **49 confirmed / 25 deaths** (CFR 51.0%); last case **13 August (2 days before anchor)**. WHO names the **Bunia–Tchomia (Lake Albert)** corridor; a diagnostic laboratory was installed at Kasenyi under DRC–Uganda coordination and a CTE was inaugurated at Kasenyi on 9 August (80 beds).
- **Aru** (borders **both** Uganda and South Sudan; PoEs Ofoo, Odhumoni, Ombayi, Sans Plainte, Vis-à-vis, Kengezi-Base): 1 new case on **9 August** → **7 confirmed / 6 deaths** (CFR 85.7%); no further confirmation on 10 or 11 August. Six of its seven cases have been community deaths — detection there is still largely post-mortem. Its ETU is listed as saturated on the suspected-case side (15 Aug).
- **Beni** (Beni–Kasindi corridor to Uganda): active, last case **15 August**; North Kivu overall 588 cases / 411 deaths, 12 of 34 zones.
- **Mahagi** (Uganda border): still **4 confirmed / 1 death**, last case **27 July — 19 days before the anchor**, with no update since WHO report 12. **Ariwara** last case 20 July (26 days, `silent`); **Boga** last case 21 July (`silent`).
- Net: the Uganda-facing front is **still hot at the lake and at Kasindi, quiet at West Nile**. That is materially the same picture as last round, with Tchomia 6 days fresher and Mahagi/Ariwara 8 days staler.

### 3.6 North Kivu's southward axis, and the Rwanda-facing districts

- **Goma** ended (last case 25 May); **South Kivu** ended (last case 29 May) — and on **15 August** INSP records that **South Kivu no longer has any active contact**, which closes out the 55-contact cohort generated in the province by a Tshopo-imported death that WHO reported on 2 August. That specific re-seeding pathway toward Burundi has resolved negative.
- **Lubero** is still at **1 case, last confirmed 2 August** (13 days) — last round's southward-push signal has not developed.
- But North Kivu is not settling: **Mabalako recorded a re-introduction on 12 August**, a community death confirmed post-mortem 60 days after its closed single-case episode of 13 June, and **Vuhovi** likewise re-activated (12 Aug). Katwa (5 new cases on 15 Aug), Butembo, Musienene, Kyondo, Kalunguta and Beni are all active, and the province's CFR of 69.9% plus community removal of positive bodies (Misebere, Kitovo, Butuhe, Kazebere) indicate chains found late. WHO still names **Butembo–Beni–Goma** as the corridor connecting the epicentre to major population centres, with Goma the funnel toward Rwanda.

### 3.7 The riverine / western corridor

- **Tshopo** is now **7 of 23 zones, 11 confirmed cases**: the new **Tshopo health zone** (13 Aug), **Makiso-Kisangani** (case at the military hospital, 12 Aug; a further case on 14 Aug), **Kabondo** (12 Aug), **Bafwasende** (5 Aug, with growing insecurity at Baego on 15 Aug), plus Lubunga, Mangobo and Wanie-Rukula. INSP warns of a risk of "urban, **riverine** and cross-border diffusion".
- Mitigation is real but partial: WHO's "**Fleuve sans Ebola**" project trained **85 river shipowners and river-commissariat actors** on 3–4 August; isolation facilities are under construction at Kabondo and Madula and a standard Simisimi ETC at Kisangani (followed up 15 Aug). Against that, Tshopo has stockouts of head covers and surgical masks (both zero), 349 kg of chlorine against a 1,800 kg requirement, and uncovered mobility needs of 178 motorcycles and 7 vehicles (15 Aug), and it did not transmit alert data on 14–15 August.
- The **Kisangani boat death** (a confirmed Ebola death on a boat that left Kisangani 19–21 July, contact list shared, destination never named) is now ~26 days old with **no downstream confirmation** — a partially resolved negative for the Republic of the Congo.
- A dense displacement setting persists in the province: the **Kongakonga** site shelters 5,853 people in 1,342 households with 16 latrines, 11 showers, no handwashing device in any of its 46 tents, and an IPC score of 19.4%.

### 3.8 Realized importation precedent — still the strongest dampener

- **Uganda: 15 imported and 5 local confirmed cases**, five documented pathways including a truck driver on the DRC–Uganda international route. Importations clustered ~11 May – 19 June and then **stopped**: **zero** importations into Uganda in the **7.9 weeks** from 21 June to 15 August, while DRC border-zone transmission continued throughout.
- **Zero** confirmed importations into any of the other nine neighbours over the **13.3 weeks** from 14 May to 15 August ≈ **119.6 country-weeks with 0 events**. A rule-of-three bound puts the 95% upper limit on the *average* per-country weekly hazard at ≈3/119.6 ≈ **0.025**, with a central value well below 0.01.
- **France** 1 imported case, **no** secondary transmission; **Germany** 1 medevac, **no** secondary transmission. No new country has reported a case since Germany on 12 July.
- WHO (2 Aug): "**no new international spread was detected during the reporting period**", while "sustained transmission in eastern DRC continues to pose a significant risk of cross-border spread".

### 3.9 Countervailing measures and preparedness (dampeners)

- **Uganda:** temporary closure of official DRC crossings from 27 May, last evidenced in force **19 July** (no later update — an uncertainty, §7); nationwide alert management, community-based surveillance and surveillance for non-trauma deaths; PoE screening with **mandatory digital Passenger Locator Forms** and **holding facilities for high-risk travellers**; **two mobile laboratories at Bwera (Kasese) and Arua City** with <24 h turnaround, backed by CPHL Wandegeya and UVRI Entebbe; four operational laboratories; National and District Task Forces active in all 31 high-risk districts; regional EOCs at Fort Portal, Arua, Yumbe, Kampala, Kabale and Hoima; **all 831 contacts closed**, 2,482 persons tested for 20 cases. WHO (2 Aug): Uganda "remains at high risk of reintroduction".
- **Regional preparedness (WHO, 2 August — unchanged since, no newer weekly in the repo):** readiness-assessment coverage 31 of 47 Member States (66%); average readiness among Priority 1 and 2 countries **58%**; repeat readiness assessments completed in **six** high-priority countries — **Angola, South Sudan, Tanzania, Kenya, Rwanda, Zambia**; regional deployments ongoing in **Burundi, CAR, DRC and South Sudan**; rapid community assessments to be extended to Uganda and South Sudan.
- **South Sudan** specifically: tabletop exercise 13 June; two treatment units assessed; ToT for 80+ frontline workers in Juba; completed repeat readiness assessment (19 July); tri-country DRC–Uganda–South Sudan coordination (26 July); regional deployment added (2 Aug).
- **Kenya:** designated isolation units and other preparedness facilities assessed and SOPs/operational guidelines finalised "for a potential importation event" (12 July), plus a completed repeat readiness assessment (2 Aug).
- **Rwanda** maintains entry restrictions on travellers who had been in DRC/Uganda/South Sudan; 18 countries maintain travel measures (to 17 July). WHO and Africa CDC continue to advise **against** border closures, recommending open borders with strengthened PoE screening, referral, traveller sensitisation and contact follow-up around **Mahagi, Aru and Ariwara**.
- **No licensed BDBV vaccine.** Only PARTNERS and EBO-PEP, confined to DRC treatment centres (60 participants on 5 August). A neighbour cannot ring-vaccinate around an importation — this raises P(local | imported) but not P(imported).

### 3.10 Detection quality — the reason `imported_case` is truncated everywhere

- Alerts are being raised in volume: 1,542 (11 Aug) → 1,531 (12 Aug) → 1,679 (13 Aug) → 1,699 (14 Aug) → **1,730 (15 Aug)**, of which 1,575 (91.0%) verified, 380 (24.1%) validated as suspected cases, **306 (80.5%) investigated** and 263 (85.9%) transferred. But only **four provinces reported** on 14–15 August (Bas Uélé and Tshopo absent), and INSP keeps "weak escalation of alerts" among its surveillance challenges.
- **Contact identification, not follow-up, is the binding gap.** Africa CDC (10 Aug): the published 82.7% follow-up rate "reflects only the proportion of the 16,862 currently listed contacts being followed"; expected contacts for the 1,958 cases of the previous three weeks are **78,000–118,000**, each case having about **eight** contacts listed against a target of 40–60, so the **actual contact-tracing rate is 12–18% of expected**. National follow-up was 85.3% of *listed* contacts on 15 August (Ituri 89.8%, North Kivu 79.0%, Haut-Uélé 61.8%).
- **IPC readiness is critically low:** 947 facilities assessed across four provinces, average score **38.0%** against the 80% threshold; 74% "insufficient"; PPE 11%, training 13%, isolation-area set-up 17%. Reproduced unchanged by WHO on 2 August. In Ituri only **21 of 171 expected IPC rings were opened on 15 August** with 13 decontamination gaps beyond 48 hours, amid a **decontamination workers' strike**.
- Consequence: the *true* arrival rate into neighbours is almost certainly higher than the *detected* rate, and the shortfall is largest exactly where the frontier is newest (Bas Uélé with no alert data at all; Haut-Uélé at 26.3% PoE activation with six points struck out on 15 August; Tshopo at 35%).

### 3.11 Authoritative overall risk levels (calibration ceiling/floor)

- PHEIC 16 May: **low globally, high regionally**.
- WHO: DRC national risk **very high**; risk for **countries sharing land borders with the affected countries HIGH** "because of intense cross-border population movement, porous borders, insecurity and the expanding geographic spread"; other African-region and global risk **low**.
- **WHO, 2 August (newest authoritative statement in the repo):** "the risk of further national and international spread remains **high** because transmission continues along major internal and cross-border mobility corridors linking the outbreak to Uganda, South Sudan and other neighbouring countries".
- WHO regional priority tiers (unchanged since 7 June): **1A** DRC, Uganda; **1B** South Sudan, Burundi, Rwanda; **2** Angola, CAR, Republic of the Congo, Ethiopia, Kenya, Tanzania, Zambia; **3** all others. Still the main in-repo authority for ranking the neighbours. Not re-issued since Uganda's declaration, so Uganda's 1A label now reflects exposure, not active transmission.
- Named corridors: **Ariwara–Aru–Mahagi** → Uganda's West Nile and onward to **Eastern Equatoria (South Sudan)**; **Bunia–Nizi–Mahagi**; **Bunia–Tchomia (Lake Albert)**; **Beni–Kasindi**; internally **Bunia–Mongbwalu–Wamba–Isiro** and **Butembo–Beni–Goma**.

---

## 4. Method: constant weekly hazard → cumulative probability (arithmetic by hand)

For each neighbour I set a **constant weekly hazard λ** of a *detected, laboratory-confirmed* imported BDBV case and accumulate over the true exposure window:

> **P(imported by +k) = 1 − (1 − λ)^{w_k}**, w_k = days_from_anchor / 7 = 1.1429 / 2.1429 / 3.1429 / 4.1429.

A constant λ is retained despite the +20% weekly acceleration in §3.1: four weeks is short relative to the doubling implied by a 20% weekly step, the export-relevant border zones did not accelerate uniformly (Tchomia fresh, Mahagi/Ariwara staler, Aru steady), and the acceleration is partly a detection effect (Ituri positivity 30.9%, 991 beds, more laboratories). The acceleration is instead used to justify an upward nudge in λ itself.

**Calibration of the λ scale (evidence, not memory):**
1. **Floor:** 0 detected importations in ≈119.6 country-weeks for the nine non-Uganda neighbours (§3.8) → rule-of-three 95% bound on the *average* per-country weekly rate ≈0.025, central value well under 0.01.
2. **Uganda's own record:** 15 importations in ~6 weeks with an open/closing border, then **0 in 7.9 weeks** with screening, PLFs and two border mobile laboratories running. λ_Uganda = 0.088 implies P(≥1 in 7.9 weeks) = 1 − 0.912^7.9 = 1 − e^(−0.7277) = 0.517, so observing zero had ≈48% probability — consistent, and it is why λ_Uganda is not pushed to 0.10.
3. **Ceiling:** WHO's "high" for land-border countries and its statement that Uganda and South Sudan are at high importation risk, reaffirmed in substance on 2 August.
4. Everything between is scaled by (a) WHO priority tier, (b) whether the DRC province across that border has active transmission, (c) days since the last case in the nearest affected health zone, (d) evidenced PoE functionality and readiness on both sides.

For **local_transmission**:

> **P(local by +k) = P(imported by +k) × c_k**,

where c_k is the probability that, given a detected importation inside the window, at least one **onward generation** is also established and detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact-follow-up and 42-day "twice the maximum incubation period" rules — plus confirmation delay) must fit inside the window. Baseline **c = 0.09 / 0.17 / 0.23 / 0.28** (scaled down from last round's 0.10/0.18/0.24/0.29 in proportion to the ~3.3% shorter window), adjusted **up** for weak-detection/weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity (Kenya, Rwanda, Tanzania). The empirical anchor is the contrast in §3.8: Uganda's importations generated 5 local cases and 4 health-worker infections in a weak-IPC private-clinic setting, whereas France and Germany generated none. **c_k itself is a structural prior** (no in-repo estimate exists); the DRC's own 38.0% IPC average and 12–18% true contact-tracing coverage are the reason it is not pushed lower.

### Per-neighbour assessment, λ, and numbers

**1. Uganda — highest (λ = 0.088/wk → 0.10 / 0.18 / 0.25 / 0.32).** *(prior round λ 0.085; prior +4 at 28–30 d: 0.32)*
Still the only country in the set with **realized land importation** (15 imported cases, five documented pathways including long-haul trucking), and all four WHO-named international corridors point at it. Upward this week: **Tchomia** active to **13 August** at 49 cases/25 deaths with a **dead body intercepted at its own point of entry (Kikoga) on 13 August** and an alert at **Kasenyi**; **Beni** active to **15 August** on the Beni–Kasindi route; **Ituri's strategic points down to 1 of 11 operating without interruption** and a payment strike hitting PoE providers in Ituri and North Kivu on 15 August; national incidence +20%. Downward: **Mahagi is 19 days quiet, Ariwara 26 days silent, Boga silent**, so the West Nile axis has cooled; the 4 August unswabbed Sudanese corpse produced no Ugandan case in 11 days; and Uganda has run **7.9 weeks with zero importations** while operating the most sensitive detection in the set (mobile labs at Bwera and Arua, PLFs, holding facilities, 31 district task forces) — which raises P(*observed* importation) for a given true arrival rate but also means arrivals are actively being looked for and none has been found. Net λ 0.085 → **0.088**.
Cumulative unrounded: ln(0.912) = −0.0921155; ×1.1429 = −0.105275 → 1 − 0.900073 = **0.0999**; ×2.1429 = −0.197390 → 1 − 0.820871 = **0.1791**; ×3.1429 = −0.289506 → 1 − 0.748636 = **0.2514**; ×4.1429 = −0.381622 → 1 − 0.682751 = **0.3172** → **0.10 / 0.18 / 0.25 / 0.32**.
`local_transmission`, c = 0.09/0.17/0.23/0.28 (baseline: fresh ETU capacity and cleared contacts, offset by the precedent that onward transmission *did* occur there): 0.0090 / 0.0305 / 0.0578 / 0.0888 → **0.01 / 0.03 / 0.06 / 0.09**.

**2. South Sudan — second (λ = 0.060/wk → 0.07 / 0.12 / 0.18 / 0.23).** *(prior λ 0.055; prior +4: 0.22)*
The province facing it grew **91 → 138 confirmed (+51.6%) in eight days**, still has **no standard treatment centre in any of its six affected health zones**, runs contact follow-up at **61.8%** with four zones not reporting, has IPC scores of 29–68% with a proven exposure risk in six structures, and its border interception is the weakest in the country — **10 of 38 priority points (26.3%)** and then a **15 August strike that deprived six of its points of control of reporting**, dropping the province out of the national activation denominator altogether. **Aru**, its direct border health zone, confirmed a case on **9 August** and has 6 community deaths among 7 cases; two bodies at **Ariwara** on 8 August could not be sampled for want of a burial team. WHO (26 July, reaffirmed in substance 2 August) names South Sudan with Uganda as at **high risk of importation** via the Ariwara–Aru–Mahagi corridor "onward to Eastern Equatoria State". Holding it down: **Aba and Doruma remain in alert mode without confirmed cases** (though that statement is now 33 days old); 13.3 weeks with zero importations regionally; South Sudan has a completed repeat readiness assessment, a tabletop exercise, two assessed treatment units, 80+ trained frontline workers in Juba, tri-country coordination and an ongoing regional deployment. λ 0.055 → **0.060**.
Cumulative unrounded: ln(0.94) = −0.0618754 → 0.0683 / 0.1242 / 0.1767 / 0.2261 → **0.07 / 0.12 / 0.18 / 0.23**.
`local_transmission`, c = 0.13/0.23/0.31/0.37 (raised: weak peripheral IPC in the Equatorias offsets improved Juba capacity): 0.0089 / 0.0286 / 0.0548 / 0.0837 → **0.01 / 0.03 / 0.05 / 0.08**.

**3. Rwanda — third (λ = 0.023/wk → 0.03 / 0.05 / 0.07 / 0.09).** *(prior λ 0.021; prior +4: 0.09)*
Its immediately adjacent DRC districts remain quiet — **Goma ended** (25 May), **South Kivu ended** (29 May, and with **zero active contacts** as of 15 August), **Lubero still at one case** since 2 August. But North Kivu is not settling: 588 cases across 12 of 34 zones, last case 15 August, provincial **CFR 69.9%** (the highest), a **re-introduction in Mabalako on 12 August** 60 days after that zone's closed episode, Vuhovi re-activated, communities removing positive bodies at Misebere/Kitovo/Butuhe/Kazebere, screening refusals at 2.78%, and assaults on providers at Mukulia. WHO still names Butembo–Beni–Goma as the corridor to major population centres, with Goma the funnel to Rwanda. Rwanda is Priority **1B**, has a shared contingency plan, maintains **entry restrictions** on travellers from DRC/Uganda/South Sudan and completed a repeat readiness assessment. λ 0.021 → **0.023** (the Mabalako re-introduction is the specific new signal: undetected chains persist in the province that funnels toward Goma).
Cumulative unrounded: ln(0.977) = −0.0232694 → 0.0262 / 0.0486 / 0.0705 / 0.0919 → **0.03 / 0.05 / 0.07 / 0.09**.
`local_transmission`, c = 0.07/0.14/0.19/0.24 (lowered: 1B, plan, entry restrictions, repeat assessment): 0.0018 / 0.0068 / 0.0134 / 0.0221 → **0.01 / 0.01 / 0.01 / 0.02**.

**4. Central African Republic — the largest upgrade of the round (λ = 0.017/wk → 0.02 / 0.04 / 0.05 / 0.07).** *(prior λ 0.013; prior +4: 0.05)*
Last round CAR was priced on a *negative* signal — 12 suspect samples from Bas-Uélé tested at Kisangani on 3–4 August, all unconfirmed. That signal has now turned **positive**: **Bas Uélé became the outbreak's sixth affected province on 12 August**, with a confirmed case in **Buta** (community death, post-mortem swab, symptom onset 1 August — an **11-day detection lag**), and the province **transmits no alert data whatsoever** (every indicator "not available" on 13 and 14 August), depends on Tshopo for laboratory confirmation and was described on 26 July as being brought to "a minimum level of readiness from a low base". It sits immediately west of the province growing at +51.6%/8 days. WHO Priority **2**, with a regional preparedness deployment ongoing (CAR is one of only four countries in that status). A weak health system and insecurity raise both undetected arrival and onward transmission. Held back from a larger move: Buta recorded **no second case** on 13 August, Buta is a long way from the CAR frontier (geography = structural prior, §7), and CAR's own detection capacity truncates the *detected*-importation event. λ 0.013 → **0.017**; CAR now ranks above Burundi.
Cumulative unrounded: ln(0.983) = −0.0171461 → 0.0194 / 0.0361 / 0.0525 / 0.0686 → **0.02 / 0.04 / 0.05 / 0.07**.
`local_transmission`, c = 0.16/0.27/0.35/0.41 (highest in the set: weakest detection and IPC, insecurity, and a border province with no surveillance reporting at all): 0.0031 / 0.0097 / 0.0184 / 0.0281 → **0.01 / 0.01 / 0.02 / 0.03**.

**5. Burundi — (λ = 0.014/wk → 0.02 / 0.03 / 0.04 / 0.06).** *(prior λ 0.015; prior +4: 0.06)*
Land border only with **South Kivu, where the episode has ended** — and this week the province's live re-seeding pathway closed: the imported confirmed death from Tshopo that generated 55 contacts in South Kivu (WHO, 2 Aug) is resolved, INSP recording on **15 August** that **South Kivu no longer has any active contact**. Offsetting: the Ruzizi/Uvira axis carries enormous traffic that is **100% screened** (84,432 people declared checked in South Kivu on 14 August, all nine points activated), and a WHO regional preparedness deployment to Burundi remains ongoing. Priority **1B**. λ 0.015 → **0.014** — the only *downward* revision of the round. (The density of the Uvira–Bujumbura pair specifically is a structural prior.)
Cumulative unrounded: ln(0.986) = −0.0140988 → 0.0160 / 0.0298 / 0.0433 / 0.0567 → **0.02 / 0.03 / 0.04 / 0.06**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.0016 / 0.0054 / 0.0108 / 0.0170 → **0.01 / 0.01 / 0.01 / 0.02**.

**6. Republic of the Congo — (λ = 0.011/wk → 0.01 / 0.02 / 0.03 / 0.04).** *(prior λ 0.010; prior +4: 0.04)*
The riverine corridor thickened again: **Tshopo reached 7 of 23 zones and 11 confirmed cases**, with the new **Tshopo health zone** (13 Aug), a case at the **Makiso-Kisangani military hospital** (12 Aug) and another on 14 August, **Kabondo** (12 Aug) and **Bafwasende** with growing insecurity at Baego (15 Aug); Tshopo's PoE activation is 6–7 of 19–20 (32–35%) with 57.1% completeness, it transmitted no alert data on 14–15 August, and it is short of masks, head covers and chlorine. Against that: the **Kisangani boat death** (departed 19–21 July) is ~26 days old with no downstream confirmation; WHO's "**Fleuve sans Ebola**" project trained **85 river shipowners and river-commissariat actors** on 3–4 August, and isolation capacity is being built at Kabondo, Madula and Simisimi; and the route to Brazzaville still requires Kisangani → Kinshasa → the Pool, with **Kinshasa reporting no cases** and barge transit slow (structural prior). λ 0.010 → **0.011**, deliberately kept below CAR's.
Cumulative unrounded: ln(0.989) = −0.0110609 → 0.0126 / 0.0234 / 0.0342 / 0.0448 → **0.01 / 0.02 / 0.03 / 0.04**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.0013 / 0.0042 / 0.0085 / 0.0134 → **0.01 / 0.01 / 0.01 / 0.01**.

**7. Tanzania — (λ = 0.007/wk, unchanged → 0.01 / 0.01 / 0.02 / 0.03).** *(prior +4: 0.03)*
Borders the DRC across Lake Tanganyika — far from all six affected provinces, and the nearest (South Kivu) has no transmission and now no active contacts — plus Uganda, Rwanda and Burundi, none of them currently affected. WHO Priority **2** and one of the six high-priority countries with a **completed repeat readiness assessment**. Its role as a large regional transport hub (Kigoma–Kalemie, the Central Corridor) is a structural prior. λ unchanged.
Cumulative unrounded: ln(0.993) = −0.0070246 → 0.0080 / 0.0149 / 0.0218 / 0.0287 → **0.01 / 0.01 / 0.02 / 0.03**.
`local_transmission`, c = 0.07/0.14/0.19/0.24: 0.0006 / 0.0021 / 0.0041 / 0.0069 → **0.01 / 0.01 / 0.01 / 0.01**.

**8. Kenya — (λ = 0.0058/wk → 0.01 / 0.01 / 0.02 / 0.02).** *(prior λ 0.0055; prior +4: 0.02)*
**No land border with the DRC**; exposure is strictly second-order, because both relevant intermediaries — Uganda and South Sudan — are unaffected. Retained above the far southern/western neighbours because the repo evidences the trucking pathway (the 21 June Uganda case was a driver on the DRC–Uganda international route), because air exportation is realized (France, Germany), and because WHO assessed Kenya's designated isolation units and finalised SOPs "for a potential importation event" (12 July) and Kenya holds a completed repeat readiness assessment. λ nudged 0.0055 → **0.0058** for the +20% source-side acceleration, while preserving its ranking below Tanzania (0.0238 vs 0.0287 at +4). WHO Priority **2**.
Cumulative unrounded: ln(0.9942) = −0.0058169 → 0.0066 / 0.0124 / 0.0181 / 0.0238 → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.06/0.12/0.17/0.21 (lowest: assessed isolation units + finalised SOPs + repeat assessment): 0.0004 / 0.0015 / 0.0031 / 0.0050 → **0.01 / 0.01 / 0.01 / 0.01**.

**9. Zambia — (λ = 0.005/wk, unchanged → 0.01 / 0.01 / 0.02 / 0.02).** *(prior +4: 0.02)*
Border with DRC's Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** in the repo's 50 spread records, and ~1,500–2,000 km from Ituri. The mechanism is the mining/trucking circuit INSP repeatedly names ("artisanal mining activities" among the factors favouring transmission), with **Nia-Nia / PK 51** as the outbreak's mining epicentre — still active (last case 15 August) and still the acknowledged source of the Gombari and Bafwasende extensions, and now with its inter-provincial control point militarily reinforced. A real but indirect labour-circuit link (the Kasumbalesa crossing itself is a structural prior). WHO Priority **2**, with a completed repeat readiness assessment. λ unchanged.
Cumulative unrounded: ln(0.995) = −0.0050125 → 0.0057 / 0.0107 / 0.0156 / 0.0206 → **0.01 / 0.01 / 0.02 / 0.02**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.0006 / 0.0019 / 0.0039 / 0.0062 → **0.01 / 0.01 / 0.01 / 0.01**.

**10. Angola — lowest (λ = 0.003/wk, unchanged → 0.01 / 0.01 / 0.01 / 0.01).** *(prior +4: 0.01)*
Border with Kongo Central / Kwango / Lunda — none affected; the greatest distance from active transmission in the set. WHO Priority **2** and one of the six countries with a completed repeat readiness assessment showing significant improvement.
Cumulative unrounded: ln(0.997) = −0.0030045 → 0.0034 / 0.0064 / 0.0094 / 0.0124 (all below the 0.01 reporting floor, reported at the floor) → **0.01 / 0.01 / 0.01 / 0.01**.
`local_transmission`, c = 0.10/0.18/0.25/0.30: 0.0003 / 0.0012 / 0.0024 / 0.0037 → **0.01 / 0.01 / 0.01 / 0.01** (reporting floor).

### Change versus the prior round (2026-08-11)

Compared on the **+4 column** (four weeks ahead of each round's own anchor), which is the only like-for-like comparison; the calendar-date effect is explained in §2.3.

| neighbour | prior λ | this λ | prior +4 imported | this +4 | driver of the change |
|---|---|---|---|---|---|
| Uganda | 0.085 | **0.088** | 0.32 | **0.32** | Tchomia active to 13 Aug + body intercepted at its PoE; Beni 15 Aug; Ituri strategic points 1/11; PoE payment strike 15 Aug — **offset by** Mahagi 19 d / Ariwara 26 d quiet and 7.9 weeks with zero importations |
| South Sudan | 0.055 | **0.060** | 0.22 | **0.23** | Haut-Uélé 91 → 138 (+51.6%) in 8 days, still no standard ETC, contact follow-up 61.8%, PoE 10/38 with six points struck out on 15 Aug; Aru case 9 Aug; unsampled bodies at Ariwara 8 Aug |
| Rwanda | 0.021 | **0.023** | 0.09 | **0.09** | **Mabalako re-introduction 12 Aug** (60 days after a closed episode) and Vuhovi re-activation — evidence of undetected North Kivu chains; NK CFR 69.9% |
| Central African Republic | 0.013 | **0.017** | 0.05 | **0.07** | **Bas Uélé became the sixth affected province on 12 Aug** (Buta, community death, 11-day detection lag) and transmits **no alert data at all** |
| Burundi | 0.015 | **0.014** | 0.06 | **0.06** | **South Kivu has no remaining active contacts (15 Aug)** — the Tshopo-imported-death cohort closed out negative |
| Republic of the Congo | 0.010 | **0.011** | 0.04 | **0.04** | Tshopo to 7/23 zones (new Tshopo HZ, Makiso military hospital, Kabondo), PoE 35% and non-reporting — offset by "Fleuve sans Ebola" training and the boat death resolving negative |
| Tanzania | 0.007 | **0.007** | 0.03 | **0.03** | unchanged |
| Kenya | 0.0055 | **0.0058** | 0.02 | **0.02** | source-side acceleration only; still second-order |
| Zambia | 0.005 | **0.005** | 0.02 | **0.02** | unchanged |
| Angola | 0.003 | **0.003** | 0.01 | **0.01** | unchanged |
| **ANY_NEIGHBOUR** | — | — | 0.62 | **0.63** | net of the above |

---

## 5. `ANY_NEIGHBOUR` aggregate

**Assumption stated:** **approximate independence** across neighbours, ANY = 1 − ∏(1 − p_i) over the ten neighbours. This is only approximate: a regional surge (further Haut-Uélé growth spilling along the Aru/Aba–Doruma frontier, a Bas Uélé chain pushing north, or one importation triggering heightened detection everywhere) would raise several p_i together, so the true joint probability of "≥1 neighbour" is somewhat **below** the independent product for the same marginals. The independent value is reported as instructed and is best read as a mild upper bound.

Aggregates are computed from the **unrounded** per-country hazards (the model's actual inputs), because 4–8 of the ten neighbours sit on the **0.01 reporting floor** and multiplying floored values inflates the aggregate — badly so for `local_transmission`.

**imported_case** (order UG, SS, RW, CF, BI, CG, TZ, KE, ZM, AO):

| horizon | unrounded p_i | Σ p_i | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|
| +1 | .0999 .0683 .0262 .0194 .0160 .0126 .0080 .0066 .0057 .0034 | 0.26615 | 0.759746 | 0.240254 | **0.24** |
| +2 | .1791 .1242 .0486 .0361 .0298 .0234 .0149 .0124 .0107 .0064 | 0.48562 | 0.597383 | 0.402617 | **0.40** |
| +3 | .2514 .1767 .0705 .0525 .0433 .0342 .0218 .0181 .0156 .0094 | 0.69355 | 0.469729 | 0.530271 | **0.53** |
| +4 | .3172 .2261 .0919 .0686 .0567 .0448 .0287 .0238 .0206 .0124 | 0.89076 | 0.369343 | 0.630657 | **0.63** |

Worked example for +4: 0.682751 × 0.773879 = 0.528367; × 0.908104 = 0.479812; × 0.931430 = 0.446911; × 0.943265 = 0.421556; × 0.955231 = 0.402683; × 0.971317 = 0.391129; × 0.976189 = 0.381816; × 0.979448 = 0.373968; × 0.987630 = 0.369343 → ANY = 0.630657.

Bounds check against the **reported 2-dp CSV values** (so the check is reproducible from the CSV): Σ = 0.29 / 0.48 / 0.69 / 0.89 and max = 0.10 / 0.18 / 0.25 / 0.32 —
0.10 ≤ 0.24 ≤ 0.29 ✔; 0.18 ≤ 0.40 ≤ 0.48 ✔; 0.25 ≤ 0.53 ≤ 0.69 ✔; 0.32 ≤ 0.63 ≤ 0.89 ✔

**local_transmission:**

| horizon | unrounded p_i (same order) | Σ p_i | ∏(1−p_i) | ANY = 1−∏ | **reported** |
|---|---|---|---|---|---|
| +1 | .0090 .0089 .0018 .0031 .0016 .0013 .0006 .0004 .0006 .0003 | 0.02754 | 0.972752 | 0.027248 | **0.03** |
| +2 | .0305 .0286 .0068 .0097 .0054 .0042 .0021 .0015 .0019 .0012 | 0.09179 | 0.911398 | 0.088602 | **0.09** |
| +3 | .0578 .0548 .0134 .0184 .0108 .0085 .0041 .0031 .0039 .0024 | 0.17722 | 0.834531 | 0.165469 | **0.17** |
| +4 | .0888 .0837 .0221 .0281 .0170 .0134 .0069 .0050 .0062 .0037 | 0.27488 | 0.752962 | 0.247038 | **0.25** |

**Declared rounding artefact.** Aggregating the *rounded* 2-dp values would instead give ≈0.10 / 0.14 / 0.19 / 0.25 for `local_transmission`, because `0.01` in the CSV is a **reporting floor** meaning "≤0.01 and not zero", not a literal 1%. Those figures should be read as upper bounds on the early horizons; the reported 0.03 / 0.09 / 0.17 / 0.25 are the central view. The same effect on `imported_case` is ≤0.02 and is immaterial.

Bounds check against the reported CSV values: Σ = 0.10 / 0.14 / 0.20 / 0.29; max = 0.01 / 0.03 / 0.06 / 0.09 —
0.01 ≤ 0.03 ≤ 0.10 ✔; 0.03 ≤ 0.09 ≤ 0.14 ✔; 0.06 ≤ 0.17 ≤ 0.20 ✔; 0.09 ≤ 0.25 ≤ 0.29 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.03 ≤ 0.24; 0.09 ≤ 0.40; 0.17 ≤ 0.53; 0.25 ≤ 0.63 ✔

---

## 6. Leading indicators to watch (would trigger a re-issue)

1. **A second confirmed case in Bas Uélé, or any confirmed case in a Bas Uélé health zone north of Buta.** The province is now affected but reports **no alert data at all**; its first case had an 11-day detection lag. A confirmed northward extension would roughly double λ_CAR. Equally decisive in the other direction: Bas Uélé beginning to transmit alert indicators, or Buta passing 21 days from 12 August (i.e. past 2 September) with no second case.
2. **Aba / Doruma (Haut-Uélé) moving from "alert mode" to a confirmed case** — the single most direct precursor for South Sudan, and the more so with the province growing at +51.6%/8 days. The repo's last statement on these zones is **13 July**; a fresh statement either way is the highest-value single datum available.
3. **Whether the 15 August point-of-entry payment strike is settled.** Six Haut-Uélé points of control lost reporting, Ituri is at 1 of 11 strategic points operating without interruption, and Haut-Uélé dropped out of the national activation denominator. Restoration converts undetected arrivals into detected ones — raising measured `imported_case` while lowering `local_transmission`.
4. **Any new confirmed case in Uganda.** It would be a re-introduction against a cleared baseline and would re-open the Uganda → Kenya / Rwanda / Tanzania / South Sudan chain, lifting four neighbours together. The dashboard has been frozen at 20/2 since 21 June and was re-scraped today with no change; watch it and the Bwera/Arua mobile laboratories.
5. **Whether Uganda reopens its official DRC crossings** now that its outbreak is over. The repo last evidences the closure in force on **19 July**; reopening would raise λ_Uganda materially, while continued closure keeps pushing movement to informal crossings.
6. **Tchomia / Kasenyi.** Last case 13 August, with a body intercepted at its point of entry and an alert referred to HGR Tchomia the same day, on the Lake Albert crossing to Uganda. Any Tchomia or Aru case with a documented cross-border exposure is the key signal for Uganda and South Sudan respectively.
7. **Whether Mahagi and Ariwara stay quiet.** Mahagi passes 21 days from 27 July on **17 August** and 42 days on **7 September**; Ariwara passes 42 days from 20 July on **31 August**. Sustained silence on the West Nile axis is the main downward lever on λ_Uganda and λ_South Sudan.
8. **North Kivu's southward push and further re-introductions.** Mabalako's 12 August re-introduction, 60 days after a closed episode, is direct evidence of undetected chains; Lubero has stalled at one case since 2 August. A second Lubero case, or any case in Rutshuru or Goma, is the precursor for Rwanda.
9. **Kisangani / the river.** A confirmed case downstream of Kisangani — in Mbandaka or Kinshasa — would sharply raise the Republic of the Congo; conversely the "Fleuve sans Ebola" training of 85 shipowners and the Simisimi ETC are the mitigations to track.
10. **WHO's next weekly external situation report.** The newest in the repo is **report 12, data as of 2 August** — now 13 days before the anchor and 16 days before this forecast date. Reports 13 (data as of 9 Aug) and 14 (16 Aug) are missing. Any re-tiering of the priority framework, any change to the "high" risk of international spread, or any revision of the readiness figures would move several neighbours at once.

---

## 7. Key uncertainties and structural priors (labelled)

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie, the Northern (Mombasa) Corridor and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography / structural prior. Only the *existence* of intense cross-border movement with Uganda and South Sudan, the WHO-named corridors, the trucking-route importation, the Kasindi/Ombayi/Tchomia body movements, the Kisangani boat death, the Bafwasende/Wanie-Rukula river extension and the measured PoE traveller volumes are evidenced in the repo.
- *Where Buta sits inside Bas Uélé relative to the CAR frontier.* The repo evidences only that Buta is a health zone of Bas Uélé, that the province has 11 health zones and that Bas Uélé adjoins CAR. That Buta is a few hundred kilometres from the frontier rather than on it is static geography — it is the main reason λ_CAR was set at 0.017 rather than 0.025.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; anchored qualitatively on the Uganda (5 local cases, 4 health-worker infections) versus France/Germany (none) contrast, on the DRC's own 38.0% IPC average and 12–18% true contact-tracing coverage, and on a BDBV serial interval inferred from the repo's 21-day contact-follow-up and 42-day rules.
- *Relative national detection/response capacity.* That Rwanda, Kenya and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities plus a structural prior; the repo gives no country-by-country readiness scores, only the 58% Priority 1–2 average and the list of six countries with completed repeat assessments.
- *Effect of Uganda's end-of-outbreak declaration on its border posture.* Not evidenced. I assume the closure and PoE screening persist through the window (as last reported on 19 and 26 July); relaxation would push λ_Uganda up.

**Uncertainties:**
- **The regional risk picture is 16 days stale.** The newest WHO AFRO weekly in the repo is report 12 (data as of 2 August) and the newest Africa CDC brief is No. 84 (9 August), while INSP runs to 15 August. Every neighbour-side input — priority tiers, readiness scores, the "high" international-spread judgement, the list of countries with repeat assessments — is therefore two to three weeks old, whereas every source-side input is fresh. The asymmetry biases this sheet toward source-side drivers.
- **Source-side data quality is visibly degrading.** Three of the last four CSV rows have transposed death/recovery columns (§2.3); INSP had to correct an omitted Makiso case; 130 Ituri treatment-centre deaths remain unallocated by health zone; only four of six provinces transmitted alert data on 14–15 August, Bas Uélé transmitting none at all since it became affected. Where sources disagreed on a matching date I used the more authoritative one (WHO / INSP over Africa CDC aggregation) and said so.
- **Detection, not arrival, defines the event.** In South Sudan, CAR or Zambia an importation could plausibly occur inside the window and be laboratory-confirmed after it — Buta's own index case took 11 days from onset to confirmation, and the DRC's index cluster ran ~6 weeks before confirmation. This truncates all `imported_case` probabilities and, more strongly, all `local_transmission` probabilities. The bias is largest exactly where the frontier is newest.
- **The payment strike cuts both ways.** Fewer functioning points mean fewer detected arrivals (lower measured `imported_case`) but more undetected ones (higher `local_transmission` conditional on arrival). I priced it as a net increase in λ for South Sudan and Uganda and as an increase in c_k for South Sudan.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 7.9-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so it may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival.
- **No BDBV vaccine.** Any neighbour with an importation must rely on classic containment; PARTNERS and EBO-PEP are confined to DRC treatment centres. This is why `local_transmission` is not pushed to a negligible fraction of `imported_case` at +3/+4.
- **Correlated risk makes the independence assumption optimistic.** The most likely correlated scenario is now a northern-front event — Haut-Uélé/Bas Uélé growth raising South Sudan and CAR together, and (via Aru/Ariwara) Uganda with them.
- **Thirteen weeks of zero importations remains the strongest single argument against all of these numbers.** 0 events in ≈119.6 country-weeks is real evidence that the regional barrier is holding better than corridor-based reasoning suggests. It is the main reason the nine non-Uganda neighbours stay at or below 0.23 at +4 despite WHO's "high" language and despite a sixth province falling.
- **Interior values by design.** No probability is 0.00 or 1.00. Both extremes of the sheet (the 0.01 floor and 0.63) carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 8. Self-check performed

- All 88 probabilities ∈ [0,1], 2 dp. ✔
- Non-decreasing across +1 → +4 for all 11 `neighbour_country` values × 2 events. ✔
- `local_transmission ≤ imported_case` at every neighbour × horizon (equality only where both sit on the 0.01 reporting floor — Angola at every horizon, and RoC / Tanzania / Kenya / Zambia at the early horizons — flagged in §5). ✔
- `ANY_NEIGHBOUR`: max_i p_i ≤ ANY ≤ Σ_i p_i for both events at all four horizons, checked against the reported CSV values (tables in §5). ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- Row count: 10 neighbours × 2 events × 4 horizons = 80, plus 8 aggregate rows = **88 data rows** + header. 8 rows per neighbour. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`, identical to `forecasts/spread/2026-08-11.csv`; neighbour ordering identical to that round. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France and Germany absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `days_from_anchor` = 8/15/22/29 from anchor 2026-08-15; horizon dates are Sundays verified against the WHO AFRO weekly cadence (…07-19, 07-26, 08-02) and the Uganda dashboard weekday (2026-07-28 = Tuesday). ✔
- Every epidemiological figure cited above traces to a file listed in §1; no internet, no code execution, all arithmetic done by hand and shown. ✔
