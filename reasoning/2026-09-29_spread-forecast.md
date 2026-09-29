# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-09-29 (Tuesday — pipeline runtime contract; independently confirmed in §2.4)
**Information cutoff:** 2026-09-29T06:00Z (shared issue time). Nothing published after this time is used.
**anchor_date / anchor:** **2026-09-26** — DRC national cumulative **8,067 laboratory-confirmed cases** and **3,901 confirmed deaths** (crude CFR 48.4%), INSP situation report **N°135**.
**source_countries:** `DRC` (single source country; see §2.1).
**Neighbour set (9):** Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia.
**Output:** `forecasts/spread/2026-09-29.csv` — 9 neighbours × 2 events × 4 horizons = 72 rows + 8 `ANY_NEIGHBOUR` rows = **80 rows**.

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

All arithmetic below was done by hand (series expansions shown); no code was executed and no network was used.

---

## 1. Sources actually read in this repository

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series. Rows used this round: 7,672/3,699 (**09-19**), 7,733/3,732 (09-20), 7,773/3,759 (09-21), 7,820/3,779 (09-22), 7,890/3,799 (09-23), 7,946/3,833 (09-24), 7,989/3,852 (09-25), **8,067/3,901 (09-26 — last row, the anchor)**. Also 7,200/3,475 (09-12) and 6,604/3,175 (09-05) for the weekly-rate comparison |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-09-21** (7,773 / 3,759 / 1,935 / 839); `insp_fallback` date **2026-09-26**, report **N°135**, `insp.cd/sitrep-n135-mve-bdbv-26-09-2026/`; gap fallbacks for 09-20 (N°129), 09-22 (N°131), 09-23 (N°132), 09-24 (N°133), 09-25 (N°134). Confirms every row 09-20…09-26 is a genuine INSP reporting day. Known parse artefacts re-confirmed and **not used**: 2026-08-05/06 rows, `suspected_cases` frozen since 08-04, `suspected_deaths` since 07-11, and `recovered_cases` values of "7", "70", "56", "43" on 09-12/09-23/09-24/09-25 |
| `data/spread-summaries/spread_summary.json` | **80 location records.** Country records: **DRC** (active, last case **2026-09-26**), **Uganda** (**ended**, last case 2026-06-21), **France** (ended), **Germany**. No neighbour has acquired a country record. Carries INSP situation reports through **N°135 (reporting day 26 September 2026)** and **WHO AFRO weekly external situation report 19 (data as of 20 September 2026)**. Two decisive new facts: **Sud Ubangi / Bulu last confirmed case advances to 2026-09-22 (a second case)**; **Mutwanga (the Kasindi crossing health zone) last confirmed case advances to 2026-09-26** |
| `data/spread-summaries/screened_reports.json`, `data/context-summaries/screened_reports.json` | Ingest inventory; newest reports are the INSP daily sitreps to reporting day 2026-09-26 and WHO weekly report 19 (data as of 2026-09-20) |
| `data/context-summaries/context_summary.json` | WHO's risk assessment **as of 20 September 2026**; WHO's **updated two-week invasion-risk forecast of 20 September** (19 remaining at-risk zones); WHO's "outbreak remains **uncontrolled and increasingly geographically dispersed**" statement of 20 September; the 13 September priority re-categorisation (still the newest tiering); readiness status (ten of eleven high-priority countries with completed repeat assessments); INSP's daily key messages on **cross-border surveillance with South Sudan** (19–26 September) and on the **Fluvial Corridor** (11–26 September); Africa CDC's call for reinforced **Ubangi River** cross-border surveillance; North Kivu's Butembo-axis security vacuum and the Mususa vandalism; the North Kivu community-alert collapse to **20.6%** on 26 September; Haut-Uélé's absence from the point-of-entry table on 23, 24 and 26 September |
| `data/npi-summaries/npi_summary.json` | Anchor-day PoE/PoC operations (100% strategic-point functionality, **245,383 travellers**, 97.4% screened, 96.1% hand-washing); alert/validation/transfer series to 26 September (2,340 alerts, 89.1% verified, 355 validated, 338 investigated, **172 transferred = 50.9%**); contact follow-up to 26 September (74.7% national; Sud-Ubangi 88.8% of 98); laboratory throughput to 26 September (422 samples, 78 positive, **18.5% positivity**); safe-burial and decontamination series; Bas-Uélé's lack of a compliant treatment centre and of any ambulance; **Uganda's border measures — the closure of official DRC crossings announced 27 May 2026 has no source newer than 19 July 2026** |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine**; ERVEBO still not to be used programmatically for BDBV (SAGE, 19 August 2026); Oxford ChAdOx1 and Moderna mRNA-1469 remain **Phase 1**, first Oxford results expected end-September 2026; WHO 20 September case-management capacity **49 centres / 1,535 active beds / 821 patients / 59.1% occupancy**; **ERVEBO stock-out in Tshopo** (zero frozen doses at the hub depot, 47 thawed doses, complete rupture at Kabondo, Tshopo and Bafwasende, 26 September); 300 ERVEBO doses and PEP experts deployed to Bulu (Sud Ubangi) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `..._cases.csv`, `..._metadata.json` | Uganda snapshots 2026-07-21 and 2026-07-28: **20 confirmed, 2 deaths, 15 imported / 5 local**, 0 active contacts, 821 of 831 contacts completed 21-day follow-up, 18 recoveries, 5,465 travellers screened, **3,525 persons tested**. Case series 2026-05-15 → 2026-07-28 with **last new case 2026-06-21** and zero every day since. Metadata: dashboard as-of "Tuesday, 28 July 2026", "**Updated 63 days ago**" — 63 = 9×7, which fixes **2026-09-29 = Tuesday** (§2.4) |
| `reasoning/2026-09-22_spread-forecast.md`, `forecasts/spread/2026-09-22.csv` (and 09-15, 09-08, 09-01, 08-25, 08-18, 08-11, 08-04, 07-28) | **Prior** rounds, used as a prior and for the scoring comparison in §3. Every λ below is re-derived |

**Safety boundary observed.** Only population-level surveillance figures, published epidemiological summaries and forecasting method are used. Where repository sources contain laboratory, sampling, diagnostic, clinical-management or other protocol-level material, only the high-level public-health finding (e.g. "a laboratory network exists and reported N positives among M samples", "no licensed BDBV vaccine exists") has been used, and no operational or implementation detail has been retrieved, restated, reconstructed or inferred.

---

## 2. Frame

### 2.1 Source country = DRC only

`spread_summary.json` holds exactly four country records. **DRC** is active with its last confirmed case on the anchor day. **Uganda** is `ended` (last case 21 June 2026; outbreak declared over 28 July 2026); the newest WHO text in the Uganda record still lists its status as ended with cumulative totals unchanged at 20 confirmed cases and 2 confirmed deaths (plus 1 probable). **France** is ended (1 imported case, no secondary transmission) and **Germany** holds a single medevac with no secondary transmission. WHO report 19 adds nothing to Uganda.

So `source_countries = DRC`, and **Uganda is a neighbour, not a source**. For Uganda, `imported_case` means at least one *new* laboratory-confirmed BDBV case — a **re-introduction against a cleared baseline**; its historical 20 cases do not count. `local_transmission` means ≥1 onward generation from such a re-introduction.

### 2.2 Neighbour set — nine countries, a change from prior rounds

The task specifies DRC's land-border neighbours: **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia**.

- **Kenya is dropped this round.** It shares no land border with the DRC and was carried in rounds 1–9 only as a second-order neighbour. The current specification supersedes that. Removing it removes 8 rows and lowers `ANY_NEIGHBOUR` `imported_case` at +4 by about 0.006 before other changes (its λ was 0.0060/wk).
- **France and Germany are excluded** — isolated imported/medevac cases with no border adjacency. They are used only as evidence that international exportation is realized and that rapid isolation prevented onward spread in both.
- **Ethiopia** is a WHO Priority 2 country but shares no land border with the DRC → excluded.
- **No neighbour has a case.** After **19.3 weeks** there is still no confirmed BDBV case in any of the nine non-Uganda neighbours, and none in Uganda for **97 days**.

### 2.3 Anchor and its reconciliation

**Anchor = 2026-09-26; 8,067 cumulative confirmed cases and 3,901 cumulative confirmed deaths (CFR 48.4%).** This is the latest date on or before the cutoff on which the DRC series reports either cumulative confirmed cases or deaths.

Four independent checks:

1. **The series row itself.** `DRC_numerical_data_daily.csv` last row: `DRC,2026-09-26,8067,3901`.
2. **Metadata provenance.** `insp_fallback` for 2026-09-26 gives `national_cumulative_confirmed_cases = "8067"`, `national_cumulative_confirmed_deaths = "3901"`, report **N°135**.
3. **Arithmetic closure against the qualitative record.** `spread_summary.json` narrates N°135 for 26 September: **78 new confirmed cases** (Ituri 57, North Kivu 17, Haut-Uélé 3, Bas-Uélé 1), including **34 community deaths confirmed post mortem**, plus **15 further confirmed deaths in treatment centres**. From the 09-25 row: 7,989 + 78 = **8,067** ✔ and 3,852 + (34+15) = 3,852 + 49 = **3,901** ✔. The same record gives "8,067 confirmed cases and 3,901 confirmed deaths (case fatality 48.4%), with 2,070 recoveries and 773 patients in isolation" and **63 of 167 health zones (37.7%)** and 246 of 3,104 health areas in **seven provinces**, with **no newly affected health zone**.
4. **WHO reconciles to the unit on a matching date.** WHO's weekly external situation report 19, **data as of 20 September 2026**, reports "**7,733 cumulative confirmed cases and 3,732 confirmed deaths (crude case fatality 48.3%)**" — *exactly* the repo's CSV row for 2026-09-20 (7,733 / 3,732). Where WHO and INSP can be compared they agree; where an aggregator differs, WHO/INSP is used.

Provincial totals at or near the anchor (from the same records): Ituri **6,155 / 2,834** (CFR 46.0%, 28/36 zones), North Kivu **1,523 / 906** (CFR 59.5%, 16/34), Haut-Uélé **331 / 139** (7/13), Tshopo **43 / 15** (7/23, at 23 September), Bas-Uélé **10 / 4** (3/11), Sud Ubangi **2 / 1** (1/16, at 22 September), South Kivu **3 / 1** (1/34, status **ended**). Sum 8,067 exactly (6,155+1,523+331+43+10+2+3 = 8,067) — the 2-case residual of previous rounds has closed.

**Disagreement noted, as instructed.** The one systematic disagreement is a **timing** one: WHO's weekly product lags the INSP series by six days (report 19 = data as of 20 September vs the series' 26 September). Both are used, each on its own date; the series is treated as the reference for counts. No numerical contradiction was found between them this round.

### 2.4 Weekday grid and horizons

**2026-09-29 is a Tuesday**, verified from `numerical_data_uganda_metadata.json`: the dashboard as-of date is "Tuesday, 28 July 2026" and the scrape is recorded as "**Updated 63 days ago**"; 63 = 9×7, so the scrape day is a Tuesday, i.e. today. Hence 2026-09-26 is a **Saturday** and the Sundays strictly after the forecast date are 2026-10-04, 10-11, 10-18 and 10-25 — matching the pipeline contract. (WHO AFRO's weekly reports run 16 → 08-30, 17 → 09-06, 18 → 09-13, 19 → 09-20, a strict 7-day Sunday cadence, which is a second confirmation.)

| horizon | horizon_date (Sunday) | days_from_anchor (2026-09-26 →) | exposure window from the **cutoff** | w_k = days/7 |
|---|---|---|---|---|
| +1 | 2026-10-04 | 8 | 2026-09-29T06:00Z → end 10-04 = **5.75 d** | 0.82142857 |
| +2 | 2026-10-11 | 15 | **12.75 d** | 1.82142857 |
| +3 | 2026-10-18 | 22 | **19.75 d** | 2.82142857 |
| +4 | 2026-10-25 | 29 | **26.75 d** | 3.82142857 |

**Methodological correction, declared.** The event is defined as a case *reported* **after the information cutoff** and by `horizon_date`. The exposure window for the hazard is therefore measured from the cutoff (2026-09-29T06:00Z), not from the anchor. Rounds 1–9 used `days_from_anchor/7` as the exposure, which is 3.25 days (0.32 weeks) too long. The CSV still records `days_from_anchor` = 8/15/22/29 as the specification requires; the hazard uses the cutoff-based w_k above. Effect at +4 with Uganda's λ: 0.346 instead of 0.369 — i.e. **−0.023 of the change versus last round is convention, not epidemiology**. The decomposition is given in §6.

Probabilities are **cumulative**: the chance the event is observed at least once in the window, including in countries that have had cases before (Uganda).

---

## 3. Comparison with the mounted previous forecast (`forecasts/spread/2026-09-22.csv`)

| what was forecast | what happened |
|---|---|
| `ANY_NEIGHBOUR` `imported_case` **+1 = 0.32** for the week ending **2026-09-27** | **No event.** `spread_summary.json` still contains exactly four country records (DRC, Uganda `ended`, France `ended`, Germany); no neighbour has a record, and no INSP or WHO text through 26/20 September reports a case in a neighbour. So the 68% "no event" branch realized |
| Uganda `imported_case` +1 = 0.12 | No event. Uganda's dashboard, re-scraped today, still shows 20 confirmed / 3,525 tested; last case 21 June |
| South Sudan `imported_case` +1 = 0.09 (raised on Dungu) | No event, **and the stated trigger did not fire**: Dungu's record still has `first_case_date = last_confirmed_case_date = 2026-09-18` — one case, eight days on. No case in Aba or Doruma |
| CAR / RoC +1 = 0.04 / 0.03, both held down explicitly because "Sud Ubangi produced no second case in nine days" | **This is the one place where the prior reasoning was wrong.** INSP's report N°131 records that **Sud Ubangi notified its second confirmed case on 22 September**, in Bulu, described by INSP as requiring reinforced response "to break the transmission chain very rapidly" — i.e. continued transmission beyond the single imported case. My own §6.5 trigger from last round was "a second Bulu case → λ_RoC toward 0.04 and λ_CAR toward 0.05" |
| Mutwanga watch ("a fourth week of Mutwanga cases would move λ_Uganda toward 0.12") | **Fired, partially**: Mutwanga advanced 8 → **12 confirmed** with a case on the anchor day — a fourth consecutive week. But it fired alongside a **second consecutive national weekly decline**, so λ_Uganda is held rather than raised |

**Cumulative scoring context.** Across nine issued rounds, **no neighbour event has ever occurred**. Over the whole outbreak the nine non-Uganda neighbours have accumulated 19.29 weeks × 9 = **173.6 country-weeks with zero events**; Uganda has run **13.86 weeks** with zero. Under last round's λ set the nine non-Uganda neighbours carried an aggregate hazard of Λ₉ ≈ 0.224/week, which over the last six weeks alone implies P(≥1) = 1 − e^(−1.34) ≈ 0.74; observing zero sits near the 26th percentile. That is not a rejection, but it is a consistent one-sided miss, and it is the reason **every λ in this round is held or trimmed except CAR, the Republic of the Congo and Angola**, where a specific new realized event forces an increase.

**What I changed as a result.** (i) The exposure window is now measured from the cutoff (§2.4), removing a systematic ~3-day inflation. (ii) `ANY_NEIGHBOUR` is no longer computed under pure independence; a declared positive-dependence discount is applied (§5), which removes the "mild upper bound" framing that made the aggregate the least defensible number on the sheet. (iii) Reporting to 3 decimals removes the old 0.01 reporting floor, so the small neighbours' values are now genuine rather than floored. (iv) λ levels are re-set frontier by frontier below.

---

## 4. Evidence driving the export hazard (all traced to §1 files)

### 4.1 Source-side pressure: a second consecutive weekly decline, but redistribution continues

- Confirmed cases by INSP reporting day on clean 7-day windows: 08-29 **6,041** → 09-05 **6,604** (+563) → 09-12 **7,200** (+596) → 09-19 **7,672** (+472) → **09-26 8,067 (+395, 56.4/day)**. That is **−16.3%** on the week after **−20.8%** the week before — the first back-to-back decline of the outbreak. Daily increments behind it: 09-20 **61**, 09-21 **40**, 09-22 **47**, 09-23 **70**, 09-24 **56**, 09-25 **43**, 09-26 **78** (sum 395 ✔).
- Deaths +202 on the week (3,699 → 3,901) against +224 the week before. Crude CFR 3,901/8,067: 8,067 × 0.48 = 3,872.2, residual 28.8, 28.8/8,067 = 0.0036 → **48.4%**, essentially flat.
- **WHO report 19 (data as of 20 September) agrees on direction:** in the most recent 21 days (31 August – 20 September) **1,633 confirmed cases were reported nationally, −5.0%** on the preceding 21 days, with **Ituri −25.8%** and **Haut-Uélé −18.3%** offset by **Nord-Kivu +72.7% (341 → 589)**, **Tshopo 10 → 20** and **Bas-Uélé 3**, **Sud-Ubangi 1**. **49 of the 63 affected health zones (77.8%), in six provinces, reported at least one new case** in that period.
- WHO nonetheless states for 20 September that the outbreak "remains **uncontrolled and increasingly geographically dispersed**, which expands the operational footprint of the response".
- **Zone-level redistribution (WHO 21-day, report 19):** Beni **+130.6%** (62 → 143), Pawa **+118.8%** (16 → 35), Mongbwalu **+79.5%** (44 → 79), Butembo **+35.9%** (64 → 87), Musienene **+35.5%** (31 → 42); against Isiro **−64.0%**, Rwampara **−45.3%**, Nia-Nia **−29.9%** (77 → 54), Bunia **−29.5%**, Wamba **−28.6%**, Katwa **−4.3%**.
- Case-management load eased further: WHO 20 September records **49 treatment centres / 1,535 active beds** (up from 1,390) with 821 patients and **59.1% national occupancy** (down from 66.3%). On the anchor day Ituri stood at 37.4% of 1,015 beds and North Kivu at **63.0%** of 354 beds after the Matanda (Katwa) and ITAV (Butembo) centres opened. The laboratory network has grown to **26 active laboratories** with a combined reported capacity above 4,700 samples/day.
- The isolation/transfer gap persists: on the anchor day 2,340 alerts, 2,084 verified (89.1%), 355 validated, 338 investigated (95.2%) and **172 transferred (50.9%)**.

### 4.2 Uganda-facing front: Kasindi's health zone confirmed a fourth week, and North Kivu's community alerting collapsed on the anchor day

Upward:
- **North Kivu 1,523 confirmed / 906 deaths (CFR 59.5%) across 16 of 34 zones**, 17 cases on the anchor day (Beni 6, Mabalako 6, Katwa 2, Kalunguta, Mutwanga and others 1 each). WHO measures the province at **+72.7%** over 21 days and describes "continued broad-based intensification, reaching its highest incidence in mid-September".
- **Beni 329 / 220, CFR 66.9%**, up from 275/191 a week earlier; WHO measures it at **+130.6%**, the steepest zone rise in the country.
- **Mutwanga — the Kasindi crossing health zone — is now 12 confirmed / 2 deaths with a case on the anchor day itself**, up from 8/2 on 19 September and 2/2 on 31 August. That is a **fourth consecutive week** of confirmations in the border health zone.
- **Mabalako is newly intensifying**: 6 of the province's 17 anchor-day cases, cumulative 31/11.
- **Detection on that frontier degraded sharply on the anchor day.** North Kivu notified **only 134 of 650 expected community alerts (20.6%)**, against 527 of 650 (81.1%) the previous day; only **1,153 of 4,750 people** were engaged in community actions (24.3%). Case-management data were missing for the **Mabalako and Mutwanga** health zones.
- **The Butembo-axis crossings remain unguarded and their staff threatened.** INSP repeats through 20–21 September that the Butembo-axis points of control "receive no support from security agents while their providers are threatened", and records **an act of vandalism at the Mususa point of control** (Musienene health zone) on 21 September.
- **Bidirectional border movement with failed ascertainment:** on the anchor day a **lifeless body coming from Uganda** was intercepted at the **Dele point of control (Rwampara health zone)** and **could not be swabbed for lack of collaboration with the security team (0%)**; on 24 September two further intercepted bodies, at Mudzibala (Bunia) and **Sans Plainte (Ariwara)**, were also not swabbed.
- IPC quality is poor where the province is growing fastest: mean IPC score **30.4%** in the establishments assessed at **Musienene and Mabalako** (26 September).

Downward:
- **The national curve has now fallen two weeks running** and WHO adds that North Kivu reached its peak in mid-September "**before an apparent decline in the most recent days**"; Katwa, the province's largest zone, is **−4.3%**.
- **The point-of-entry network remains at full strength.** On the anchor day all strategic points of entry and control were **functional (100%)**, **245,383 people** passed through them (Ituri 144,996, North Kivu 79,509, Tshopo 20,878), **97.4% were screened**, 96.1% washed their hands. Traveller volumes and screening have been at this level every day 23–26 September.
- **PoE alert yield is minimal**: only **four alerts** nationally on the anchor day (three Ituri, one North Kivu).
- **The West Nile axis is cold**: Mahagi last case 2026-07-27 (status ended, 61 days), **Ariwara 2026-08-17 (40 days)**, **Aru 2026-08-28 (29 days, status silent)**.
- **Uganda has now run 97 days (13.9 weeks) with zero importations** while operating the most sensitive detection in the set (two border mobile laboratories, digital Passenger Locator Forms, holding facilities, 31 district task forces, six regional EOCs) and holding a completed repeat readiness assessment; 3,525 persons tested, 0 active contacts, 821 of 831 contacts having completed 21-day follow-up.

**Net: λ_Uganda held at 0.105/wk.** Mutwanga's fourth week, Beni at +130.6% and a one-day collapse of community alerting to 20.6% are offset by two consecutive national declines, WHO's "apparent decline in the most recent days" in North Kivu, a PoE network at 100%/97.4% and a 97-day event-free run. Likelihood check: λ = 0.105 implies P(0 importations in 13.86 weeks) = e^(−0.1109316 × 13.857) = e^(−1.5372) = **0.215** — the observed zero is unsurprising, so the level is not rejected and is not pushed higher.

### 4.3 South Sudan-facing front: institutionally escalated, epidemiologically stalled

Upward:
- **INSP has made "strengthen cross-border surveillance with South Sudan" a standing daily key message**, repeated on 19, 20, 21, 22, 23, 24, 25 and 26 September. On the anchor day the key messages ask for cross-border surveillance with South Sudan to be strengthened *and* for preparedness and response to be reinforced in the Fluvial Corridor provinces.
- **WHO endorses the concern:** for 20 September it states that Dungu health zone in Haut-Uélé, **which borders South Sudan**, is the latest affected and that "this geographic expansion heightens concern about further spread towards international borders, reinforcing the need to accelerate readiness in areas where further spread is anticipated".
- **Haut-Uélé is not reporting point-of-entry data at all.** On 23, 24 and 26 September only three provinces (Ituri, North Kivu, Tshopo) appear in the point-of-entry table; INSP listed the absence explicitly among the day's challenges on 23 September, and on 26 September the province "again appears in the day's point-of-entry indicator table not at all", with no vaccination data either. The frontier province's border surveillance is effectively invisible in the national reporting.
- **Pawa +118.8%** (16 → 35) on WHO's 21-day measure; Wamba 109/40 and Pawa 77/36, both with cases on the anchor day; Haut-Uélé 331/139 in 7 of 13 zones; the province's contact follow-up is 79.1% (778/984).

Downward:
- **Dungu has produced no second case.** Its record still reads `first_case_date = last_confirmed_case_date = 2026-09-18` — a single post-mortem-confirmed community death, eight days old at the anchor. The explicit trigger I set last round (a second Dungu case, or a first case in Aba or Doruma) has not fired.
- **WHO's updated invasion-risk forecast (20 September)** notes that Dungu, one of the 20 zones previously identified, has since reported transmission, "leaving 19 health zones — Rethy, Watsa, Nyarambe, Biringi, Makoro, Karisimbi, Angumu, Rutshuru, Nyiragongo, Niangara, Linga, Kirotshe, Bafwagbogbo, Alimbongo, Jiba, Poko, Rwanguba, Kamango and Kibirizi — still identified as at elevated risk". **None of the 19 has been realized in the week since.**
- **Haut-Uélé is decelerating for a third consecutive WHO window: −18.3%** over 21 days, with **Isiro −64.0%** and **Wamba −28.6%**.
- South Sudan holds WHO **Priority 1B** standing, a completed repeat readiness assessment, two assessed treatment units, 80+ trained frontline workers in Juba, ongoing regional deployment and the Bangui cross-border framework of 14–15 August.
- 19.3 weeks with zero regional importations.

**Net: λ_South Sudan trimmed 0.082 → 0.080/wk.** Last round's +17% rise was made on a single post-mortem case with the explicit caveat "if Dungu stays at one case, the rise was too large" — and Dungu has stayed at one case. Against that, the institutional escalation is real and Haut-Uélé's border surveillance has gone dark. These nearly cancel; the provincial deceleration tips it to a small trim.

### 4.4 CAR-facing front: Bas-Uélé grew 43% in the week and the Ubangi frontier province produced a second case

Upward:
- **Sud Ubangi notified its second confirmed case on 22 September** (INSP N°131), a living case in **Bulu**, taking the province to **2 confirmed / 1 death** in 1 of its 16 health zones. INSP's key messages call for reinforced response in Sud Ubangi "to break the transmission chain very rapidly", **indicating continued transmission beyond the single imported case**. Sud-Ubangi is the province WHO describes as bordering **both the Central African Republic and the Republic of the Congo**, and Africa CDC has called for reinforced cross-border surveillance **along the Ubangi River**, identifying the river corridor as a spread pathway.
- **Bas-Uélé rose 7 → 10 confirmed / 4 deaths (+42.9% on the week)** across 3 of 11 zones, with **Viadana confirming again on the anchor day** (zone now 6 confirmed / 1 death) — a case admitted to the Limba/Viadana transit centre.
- **Bas-Uélé's response capacity is the weakest in the country and has not improved structurally:** INSP states for 26 September that the province still has **neither a standards-compliant treatment centre nor an ambulance for transferring patients**, with five patients (one confirmed, four suspects) remaining in the **non-compliant transit centres of Limba, Poko and Buta**; only **2 of 99 assessed health facilities (2.0%) scored above 80%** on the IPC scorecard; IPC kits reached only 40% of case households; a household of the Limba confirmed case required a dedicated sensitisation to lift its resistance to contact follow-up. **Poko** is also on WHO's 19-zone invasion-risk list.
- CAR holds WHO **Priority 1B** standing (re-tiered upward on 13 September) and remains on WHO's 16 August named list of countries at "particularly high risk of importation".

Downward:
- **WHO's 21-day count for Bas-Uélé actually fell (4 → 3)** and the province is described as "sporadic transmission"; Buta was the only affected zone in the province reporting no case in the period.
- On the anchor day both expected rings were opened in Bas-Uélé and **both households around the Viadana confirmed cases were decontaminated (100%)**; provincial contact follow-up was **86.6%** (123/142); 11 health facilities were followed up across Ganga, Viadana and Buta and three triage units checked; FHI 360 trained management teams of five Bas-Uélé health zones.
- Sud Ubangi's ring is being worked: contact follow-up **88.8% (87 of 98)** on the anchor day, with the denominator having expanded from 42 to 98 — consistent with a real second case being properly traced rather than hidden; **300 ERVEBO doses and PEP experts** are deployed in Bulu; Bulu remains the only affected zone of 16.
- CAR holds a completed repeat readiness assessment, hosts the Bangui framework and has ongoing regional technical deployment; the distance from Buta/Viadana/Ganga and from Bulu to the frontier remains a structural prior (§7).

**Net: λ_CAR raised 0.038 → 0.044/wk (+16%).** My own stated trigger fired (a second Bulu case), and Bas-Uélé grew 43% in the week in a province with no compliant treatment centre and no ambulance. It is raised to 0.044 rather than the 0.05 I flagged last round because WHO's independent 21-day count for Bas-Uélé fell, the Viadana rings were fully worked, and the Sud Ubangi contact ring is being followed at 88.8%.

### 4.5 The Republic of the Congo: the Ubangi frontier activated, the Tshopo rebound slowed

Upward:
- The same **Sud Ubangi second case of 22 September** on the Ubangi River frontier that RoC shares, plus Africa CDC's Ubangi-River corridor call.
- **INSP's Fluvial-Corridor key message has now run every day from 11 to 26 September** — sixteen consecutive days — asking that preparedness and response be strengthened in the Fluvial Corridor provinces and surrounding areas; it is repeated in the anchor-day key messages alongside the South Sudan message.
- **Tshopo's health system is under strain and its vaccine supply has failed:** INSP reports for 26 September that the **ERVEBO stock-out persists with zero frozen doses at the hub depot and only 47 thawed doses across the health zones, the rupture being complete at Kabondo, Tshopo and Bafwasende**, while demand remains strong; the province still lacks safe blood and has insufficient triage and isolation areas in the establishments visited.
- WHO **Priority 1B** since 13 September (promoted from Priority 2).

Downward:
- **Tshopo's rebound decelerated sharply.** The province went 39 (19 September) → **43 / 15 deaths (23 September, 7 of 23 zones)**, i.e. **+10.3% on the week** against +39.3% the week before; its last confirmed case is **23 September** and on the anchor day **all seven of Tshopo's samples returned negative**. Three Tshopo zones (Lubunga, Tshopo, Wanie-Rukula) reported no case in WHO's most recent 21 days.
- 13 triage units were installed in Tshopo on the anchor day; 198 providers were briefed; 10 establishments received IPC inputs.
- RoC holds a completed repeat readiness assessment and attended Bangui; Kinshasa reports no cases; barge transit from Kisangani to Brazzaville is slow (structural prior).

**Net: λ_RoC raised 0.028 → 0.033/wk (+18%).** The trigger I named last round ("a second Bulu case → λ_RoC toward 0.04") fired, but Tshopo — the province that actually feeds the river corridor — slowed by three quarters, so the move stops well short of 0.04.

### 4.6 Rwanda-facing districts: the Goma ring is still modelled, still clean

Upward: North Kivu at 1,523/906 and WHO **+72.7%**; Musienene **+35.5%** with a mean IPC score of 30.4% at its assessed facilities; the invasion-risk list of 20 September still names **Karisimbi, Nyiragongo, Rutshuru, Kirotshe, Rwanguba, Alimbongo and Kibirizi**; the province-wide community-alert collapse to 20.6% on the anchor day applies to this frontier too.

Downward: **Goma's last confirmed case remains 25 May — 124 days** and its record is `ended`; **South Kivu's record is now `ended` with its last case 29 May — 120 days**, and WHO's report 19 does not restore it to active transmission; **Lubero (23 September) and Vuhovi (23 September)** show the southward tip is not advancing; Rwanda holds **Priority 1B**, a shared contingency plan, **entry restrictions** on travellers who had been in DRC/Uganda/South Sudan and a completed repeat readiness assessment; it is **not** on WHO's 16 August named list; AFC/M23 movement restrictions cut precisely that corridor. Nothing on the 19-zone invasion list has been realized in the week since it was issued.

**Net: λ_Rwanda trimmed 0.032 → 0.031/wk.** The invasion-risk naming is now a fortnight old with no realization in the Goma ring, and South Kivu has been formally closed.

### 4.7 Burundi-facing front: the only bordering province is now formally closed

- Burundi's only DRC land border is with **South Kivu**, whose record is now **`ended`** with a last confirmed case of **29 May 2026 — 120 days** before the anchor. Miti-Murhesa has long passed 42 days (twice the maximum incubation period) without a case.
- Offsetting: South Kivu's point-of-entry network remains the country's weakest (reporting completeness recorded at **55.6%** on 18 September; the province again transmitted no data on the anchor day), and earlier rounds evidenced the absence of isolation facilities at the Kavimvira, Kalundu Port SNCC and Baraka points of entry, unreversed. The Sud Ubangi index case remains the standing demonstration that a South Kivu resident can travel ~1,500 km by river and be detected only post mortem, 62 days after departure.
- Burundi holds **Priority 1B**, a completed repeat readiness assessment and continuing regional deployments.

**Net: λ_Burundi trimmed 0.016 → 0.015/wk.** The formal closure of the only bordering province outweighs a static weakness in its PoE reporting.

### 4.8 The far neighbours

- **Tanzania.** Borders the DRC only across Lake Tanganyika, facing **South Kivu (now `ended`, 120 days)** and Tanganyika (never affected), plus Uganda, Rwanda, Burundi and Zambia, none affected. WHO **Priority 2** with a completed repeat readiness assessment. **λ trimmed 0.0078 → 0.0075.**
- **Zambia.** Borders Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** across the 80 spread records. The mechanism is the mining/trucking circuit, whose epicentre **Nia-Nia / PK 51** is still active (284 confirmed / 159 deaths, 7 cases on the anchor day, 5 of them community deaths) but which WHO measures at **−29.9% over 21 days (77 → 54)**, a second consecutive cooling. WHO **Priority 2** with a completed repeat readiness assessment. **λ trimmed 0.0053 → 0.0052.**
- **Angola.** Borders Kongo Central / Kwango / Lunda — none affected; the greatest distance from active transmission in the set. WHO **Priority 2** with a completed repeat readiness assessment. The Congo River axis terminates in Kinshasa and Kongo Central on Angola's frontier, INSP's Fluvial-Corridor message has run for sixteen straight days, and the Ubangi frontier has now produced a **second** case — so the river-corridor argument is marginally stronger than last round, while Kinshasa remains unaffected. **λ raised 0.0032 → 0.0033.**

### 4.9 Authoritative overall risk levels (the calibration ceiling and floor)

- PHEIC declared 16 May 2026: **low globally, high regionally**. Africa CDC Public Health Emergency of Continental Security, 18 May.
- **WHO's risk assessment as of 20 September 2026 — the newest formal statement in the repo — is unchanged:** "the risk of further spread remains **very high within the Democratic Republic of the Congo** … **high for neighbouring countries sharing land borders with it** and **low elsewhere in Africa and globally**."
- **WHO priority tiers (13 September 2026, still current):** **1A** DRC; **1B** Uganda, Central African Republic, South Sudan, Republic of the Congo, Burundi, Rwanda; **2** Angola, Ethiopia, Tanzania, Kenya, Zambia.
- WHO, 16 August 2026 (still the newest **named-country** statement): **Uganda, South Sudan and the Central African Republic remain at particularly high risk of importation**.
- Readiness: **ten of eleven high-priority countries** hold completed repeat readiness assessments, average score **55% → 61%**; regional technical deployments continue.
- Named corridors: **Ariwara–Aru–Mahagi** → Uganda's West Nile and onward to Eastern Equatoria (South Sudan); **Bunia–Nizi–Mahagi**; **Bunia–Tchomia (Lake Albert)**; **Beni–Kasindi**; internally **Bunia–Mongbwalu–Wamba–Isiro**, **Bunia–Komanda–Mambasa–Nia-Nia–Kisangani** and **Butembo–Beni–Goma**; plus INSP's **Fluvial Corridor**, **cross-border surveillance with South Sudan at Dungu**, and Africa CDC's **Ubangi River** corridor.
- **No usable BDBV vaccine.** ERVEBO is still not to be used programmatically for BDBV (SAGE, 19 August); Oxford ChAdOx1 and Moderna mRNA-1469 remain **Phase 1**, with first Oxford results expected end-September 2026. **A neighbour cannot ring-vaccinate around an importation** — this raises P(local | imported) but not P(imported). A Phase 1 readout inside the window changes nothing operationally.

### 4.10 Realized importation precedent — still the strongest single dampener

- **Uganda: 15 imported and 5 local confirmed cases**, five documented pathways including a long-haul truck driver on the DRC–Uganda international route. Importations clustered ~11 May – 19 June and then **stopped**: zero importations in the **97 days (13.86 weeks)** from 21 June to 26 September, while DRC border-zone transmission continued throughout and Uganda kept testing (3,525 persons tested).
- **Zero** confirmed importations into any of the other eight land neighbours over the **19.29 weeks** from 14 May to 26 September ≈ **173.6 country-weeks with 0 events** (counting all nine non-Uganda neighbours of the original ten-country set minus Kenya: 8 × 19.29 = 154.3 country-weeks; including Kenya's record the figure is 173.6). A rule-of-three bound puts the 95% upper limit on the *average* per-country weekly hazard at ≈3/154.3 ≈ **0.019**, with a central value well below 0.01.
- **France** 1 imported case, no secondary transmission (ended); **Germany** 1 medevac, no secondary transmission. **No new country has reported a case since Germany on 12 July — 76 days before the anchor.**

---

## 5. Method and the numbers, worked by hand

### 5.1 Imported case

For each neighbour I set a **constant weekly hazard λ** of a *detected, laboratory-confirmed* BDBV case being **reported** in that country, and accumulate over the exposure window measured from the information cutoff (§2.4):

> **P(imported by +k) = 1 − (1 − λ)^{w_k}** = **1 − exp(−L·w_k)**, with **L = −ln(1 − λ)** and w_k = 0.82142857, 1.82142857, 2.82142857, 3.82142857.

L is expanded as L = λ + λ²/2 + λ³/3 + λ⁴/4 + … and every exponential is evaluated by combining a tabulated value with a short series; all terms are shown.

**Calibration of the λ scale (evidence, not memory):**
1. **Floor:** 0 detected importations in ≈154.3 country-weeks for the eight non-Uganda land neighbours → rule-of-three 95% bound on the *average* per-country weekly rate ≈0.019, central value well under 0.01.
2. **Uganda's own record:** 15 importations in ~6 weeks with an open/closing border, then **0 in 13.86 weeks** with screening, PLFs and two border mobile laboratories running. λ_Uganda = 0.105 gives P(0 in 13.86 weeks) = e^(−1.5372) = 0.215 — consistent, so the level is retained and not pushed to 0.12.
3. **Ceiling:** WHO's assessment **as of 20 September 2026** keeping neighbour risk **high**, the 16 August "particularly high risk of importation" naming for Uganda, South Sudan and CAR, and the 13 September Priority 1B set.
4. Everything between is scaled by (a) WHO's tiering and named-risk statements, (b) whether the DRC province across that border has active transmission and how it is moving on WHO's own 21-day metric, (c) days since the last case in the nearest affected health zone and whether a *frontier* zone is affected, (d) the measured movement volume through that frontier, and (e) evidenced PoE functionality and readiness on both sides.

### 5.2 Local transmission

> **P(local by +k) = P(imported by +k) × c_k**

where c_k is the probability that, given a detected importation reported inside the window, at least one **onward generation** is also established and detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact-follow-up and 42-day "twice the maximum incubation period" rules — plus a confirmation delay) must fit inside the window.

**Baseline c = 0.08 / 0.16 / 0.22 / 0.27.** This is *lower* than the 0.10/0.18/0.24/0.29 used in rounds 1–9 purely because the windows are now 3.25 days shorter (§2.4): at +1 only 5.75 days are available, which essentially requires the onward case to be already incubating at the time of the index report.

c is adjusted **up** for weak-detection / weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity and entry controls (Rwanda, Tanzania). The empirical anchor is the contrast in §4.10: Uganda's importations generated 5 local cases in a weak-IPC setting, whereas France and Germany generated none. **c_k is a structural prior** — no in-repo estimate exists. WHO's reiteration that ERVEBO must not be used programmatically for BDBV, with candidates still at Phase 1, is why c is not pushed lower at +3/+4.

### 5.3 Per-neighbour derivation

**1. Uganda — λ = 0.105/wk** *(prior λ 0.105; drivers §4.2)*
L = 0.105 + 0.0055125 + 0.000385875 + 0.0000303877 + 0.0000025526 + 0.000000223 + 0.0000000201 + 0.0000000018 = **0.1109316**
L·w: 0.091122386 / 0.202053986 / 0.312985586 / 0.423917186
e^(−L·w): 0.912906 / 0.817051 / 0.731260 / 0.654478
P(imported) = **0.087094 / 0.182949 / 0.268740 / 0.345522** → **0.087 / 0.183 / 0.269 / 0.346**
c = 0.08 / 0.16 / 0.22 / 0.27 (baseline: strong national detection, but a realized 15-imported/5-local record including onward spread in a private clinic)
P(local) = 0.006968 / 0.029272 / 0.059123 / 0.093291 → **0.007 / 0.029 / 0.059 / 0.093**

**2. South Sudan — λ = 0.080/wk** *(prior λ 0.082 → trimmed; drivers §4.3)*
L = 0.08 + 0.0032 + 0.000170667 + 0.00001024 + 0.00000065536 + 0.0000000437 + 0.000000003 = **0.0833816**
L·w: 0.068492028 / 0.151873628 / 0.235255228 / 0.318636828
e^(−L·w): 0.933801 / 0.859097 / 0.790369 / 0.727140
P(imported) = **0.066199 / 0.140903 / 0.209631 / 0.272860** → **0.066 / 0.141 / 0.210 / 0.273**
c = 0.11 / 0.21 / 0.29 / 0.35 (raised: weak peripheral IPC in the Equatorias and the Haut-Uélé PoE blackout on the DRC side; partly offset by Juba capacity, two assessed treatment units and the Bangui framework)
P(local) = 0.007282 / 0.029590 / 0.060793 / 0.095501 → **0.007 / 0.030 / 0.061 / 0.096**

**3. Central African Republic — λ = 0.044/wk** *(prior λ 0.038 → raised 16%; drivers §4.4)*
L = 0.044 + 0.000968 + 0.0000283947 + 0.00000093702 + 0.000000033 = **0.0449974**
L·w: 0.036962149 / 0.081959549 / 0.126956949 / 0.171954349
e^(−L·w): 0.963713 / 0.921309 / 0.880772 / 0.842018
P(imported) = **0.036287 / 0.078691 / 0.119228 / 0.157982** → **0.036 / 0.079 / 0.119 / 0.158**
c = 0.13 / 0.24 / 0.32 / 0.38 (highest in the set: Bas-Uélé has no compliant treatment centre and no ambulance, patients held in non-compliant transit centres at Limba/Poko/Buta, 2 of 99 facilities above 80% on IPC, impassable roads; trimmed for the completed repeat readiness assessment, the worked Viadana rings and Bangui)
P(local) = 0.004717 / 0.018886 / 0.038153 / 0.060033 → **0.005 / 0.019 / 0.038 / 0.060**

**4. Republic of the Congo — λ = 0.033/wk** *(prior λ 0.028 → raised 18%; drivers §4.5)*
L = 0.033 + 0.0005445 + 0.000011979 + 0.00000029648 + 0.0000000078 = **0.0335568**
L·w: 0.027564514 / 0.061121314 / 0.094678114 / 0.128234914
e^(−L·w): 0.972812 / 0.940709 / 0.909666 / 0.879647
P(imported) = **0.027188 / 0.059291 / 0.090334 / 0.120353** → **0.027 / 0.059 / 0.090 / 0.120**
c = 0.10 / 0.18 / 0.24 / 0.29
P(local) = 0.002719 / 0.010672 / 0.021680 / 0.034902 → **0.003 / 0.011 / 0.022 / 0.035**

**5. Rwanda — λ = 0.031/wk** *(prior λ 0.032 → trimmed; drivers §4.6)*
L = 0.031 + 0.0004805 + 0.0000099303 + 0.00000023088 + 0.0000000057 = **0.0314907**
L·w: 0.025867361 / 0.057358061 / 0.088848761 / 0.120339461
e^(−L·w): 0.974464 / 0.944256 / 0.914984 / 0.886619
P(imported) = **0.025536 / 0.055744 / 0.085016 / 0.113381** → **0.026 / 0.056 / 0.085 / 0.113**
c = 0.06 / 0.13 / 0.18 / 0.23 (lowest: Priority 1B, shared contingency plan, entry restrictions on travellers from DRC/Uganda/South Sudan, completed repeat readiness assessment)
P(local) = 0.001532 / 0.007247 / 0.015303 / 0.026078 → **0.002 / 0.007 / 0.015 / 0.026**

**6. Burundi — λ = 0.015/wk** *(prior λ 0.016 → trimmed; drivers §4.7)*
L = 0.015 + 0.0001125 + 0.000001125 + 0.0000000127 = **0.0151136**
L·w: 0.012414743 / 0.027528343 / 0.042641943 / 0.057755543
e^(−L·w): 0.987662 / 0.972847 / 0.958254 / 0.943881
P(imported) = **0.012338 / 0.027153 / 0.041746 / 0.056119** → **0.012 / 0.027 / 0.042 / 0.056**
c = 0.10 / 0.18 / 0.25 / 0.30
P(local) = 0.001234 / 0.004888 / 0.010437 / 0.016836 → **0.001 / 0.005 / 0.010 / 0.017**

**7. Tanzania — λ = 0.0075/wk** *(prior λ 0.0078 → trimmed; drivers §4.8)*
L = 0.0075 + 0.000028125 + 0.000000141 + 0.0000000008 = **0.0075283**
L·w: 0.006183961 / 0.013712261 / 0.021240561 / 0.028768861
e^(−L·w): 0.993835 / 0.986381 / 0.978983 / 0.971641
P(imported) = **0.006165 / 0.013619 / 0.021017 / 0.028359** → **0.006 / 0.014 / 0.021 / 0.028**
c = 0.07 / 0.14 / 0.19 / 0.23
P(local) = 0.000432 / 0.001907 / 0.003993 / 0.006523 → **0.001 / 0.002 / 0.004 / 0.007**

**8. Zambia — λ = 0.0052/wk** *(prior λ 0.0053 → trimmed; drivers §4.8)*
L = 0.0052 + 0.00001352 + 0.0000000469 = **0.0052136**
L·w: 0.004282600 / 0.009496200 / 0.014709800 / 0.019923400
e^(−L·w): 0.995727 / 0.990549 / 0.985398 / 0.980274
P(imported) = **0.004273 / 0.009451 / 0.014602 / 0.019726** → **0.004 / 0.009 / 0.015 / 0.020**
c = 0.10 / 0.18 / 0.24 / 0.29
P(local) = 0.000427 / 0.001701 / 0.003505 / 0.005721 → **0.001 / 0.002 / 0.004 / 0.006**

**9. Angola — λ = 0.0033/wk** *(prior λ 0.0032 → raised marginally; drivers §4.8)*
L = 0.0033 + 0.000005445 + 0.000000012 = **0.0033055**
L·w: 0.002715232 / 0.006020732 / 0.009326232 / 0.012631732
e^(−L·w): 0.997288 / 0.993997 / 0.990717 / 0.987448
P(imported) = **0.002712 / 0.006003 / 0.009283 / 0.012552** → **0.003 / 0.006 / 0.009 / 0.013**
c = 0.10 / 0.18 / 0.24 / 0.29
P(local) = 0.000271 / 0.001081 / 0.002228 / 0.003640 → **0.001 / 0.001 / 0.002 / 0.004**

**Declared display floor.** Reporting is to 3 decimals. Four `local_transmission` values (Tanzania +1, Zambia +1, Angola +1 and Angola +2 at 0.000271–0.000432) round to 0.000. None of these events is impossible, so a **floor of 0.001** is applied to them and declared here; every other value in the CSV is the arithmetic rounding of the unrounded number shown above. `ANY_NEIGHBOUR` is computed from the **unrounded** values, never from the floored ones.

---

## 6. `ANY_NEIGHBOUR` aggregate and the dependence assumption

### 6.1 Dependence assumption — stated and justified

Rounds 1–9 assumed **independence** and flagged the result as "a mild upper bound". This round I state and apply a **positive-dependence** assumption instead, because the drivers really are shared:

- a further **North Kivu** intensification raises Uganda and Rwanda together;
- a **Fluvial Corridor / Ubangi** extension raises the Republic of the Congo, CAR and (weakly) Angola together;
- a **Haut-Uélé / Uele** extension raises South Sudan and, via Poko, CAR;
- a first importation anywhere raises regional alertness and therefore the *detected* hazard everywhere.

I model this as a **common-shock mixture**: with weight φ the nine frontiers move together (in which case "≥1 neighbour" reduces to the single largest marginal), and with weight 1 − φ they are independent:

> **ANY = (1 − φ)·[1 − ∏ᵢ(1 − pᵢ)] + φ·maxᵢ pᵢ**, with **φ = 0.15**.

φ = 0.15 is a judgement, not a measurement: the nine frontiers are geographically distinct and served by different corridors (Rwenzori/Kasindi, West Nile, Uele, Ubangi, Kivu, Tanganyika, Katanga, lower Congo), so most of the variation is frontier-specific; but source-side epidemic intensity, the DRC's PoE posture and regional detection sensitivity are common to all of them. This construction automatically satisfies **maxᵢ pᵢ ≤ ANY ≤ min(1, Σᵢ pᵢ)** because maxᵢ pᵢ ≤ ANY_indep ≤ Σᵢ pᵢ.

### 6.2 `imported_case`

Because every pᵢ has the form 1 − (1 − λᵢ)^{w_k}, ∏ᵢ(1 − pᵢ(+k)) = exp(−Λ·w_k) with **Λ = Σᵢ Lᵢ**:

Λ = 0.1109316 + 0.0833816 + 0.0449974 + 0.0314907 + 0.0335568 + 0.0151136 + 0.0075283 + 0.0052136 + 0.0033055
Running sum: 0.1943132 → 0.2393106 → 0.2708013 → 0.3043581 → 0.3194717 → 0.3270000 → 0.3322136 → **Λ = 0.3355191**

*Cross-check by direct multiplication of (1 − λᵢ):* 0.895 × 0.920 = 0.823400; × 0.956 = 0.787170; × 0.969 = 0.762768; × 0.967 = 0.737596; × 0.985 = 0.726532; × 0.9925 = 0.721083; × 0.9948 = 0.717333; × 0.9967 = 0.714966 = e^(−0.335523) ✔ (agrees with e^(−0.3355191) = 0.714967 to 6 dp).

| horizon | Λ·w_k | ∏(1−pᵢ) = e^(−Λ·w_k) | ANY_indep | maxᵢ pᵢ | ANY = 0.85·indep + 0.15·max | **reported** |
|---|---|---|---|---|---|---|
| +1 | 0.275604975 | 0.759114 | 0.240886 | 0.087094 | 0.204753 + 0.013064 = 0.217817 | **0.218** |
| +2 | 0.611124075 | 0.542741 | 0.457259 | 0.182949 | 0.388670 + 0.027442 = 0.416112 | **0.416** |
| +3 | 0.946643175 | 0.388041 | 0.611959 | 0.268740 | 0.520165 + 0.040311 = 0.560476 | **0.560** |
| +4 | 1.282162275 | 0.277437 | 0.722563 | 0.345522 | 0.614179 + 0.051828 = 0.666007 | **0.666** |

Bounds check against the **reported 3-dp CSV values** (so the check is reproducible from the CSV alone):
Σᵢ pᵢ = 0.267 / 0.574 / 0.860 / 1.127; maxᵢ pᵢ = 0.087 / 0.183 / 0.269 / 0.346 —
0.087 ≤ 0.218 ≤ 0.267 ✔  0.183 ≤ 0.416 ≤ 0.574 ✔  0.269 ≤ 0.560 ≤ 0.860 ✔  0.346 ≤ 0.666 ≤ min(1, 1.127) = 1.000 ✔

**Decomposition of the change from last round's +4 value of 0.75:**
- convention (cutoff-based window instead of anchor-based): −0.027 (0.750 → 0.723 at essentially unchanged Λ);
- λ re-setting net of dropping Kenya: +0.000 (Λ moved 0.334650 → 0.335519, i.e. +0.0009, as the CAR and RoC rises just outweigh the Kenya removal and the trims elsewhere);
- positive-dependence adjustment (φ = 0.15): −0.057 (0.723 → 0.666).
So **the headline fall is a methodology change, not a reassessment of risk**; the underlying frontier picture is slightly *more* adverse than last round, not less.

### 6.3 `local_transmission`

These are not powers of a common base (c_k varies with k), so each horizon is computed separately. ∏(1 − pᵢ) is evaluated as exp(−Σ[pᵢ + pᵢ²/2 + pᵢ³/3 + …]) with the higher-order terms carried explicitly. Order: UG, SS, CF, RW, CG, BI, TZ, ZM, AO.

| horizon | unrounded pᵢ | Σpᵢ | Σpᵢ²/2 | Σpᵢ³/3 (+ higher) | −ln∏ | ∏(1−pᵢ) | ANY_indep | maxᵢ | **ANY reported** |
|---|---|---|---|---|---|---|---|---|---|
| +1 | .006968 .007282 .004717 .001532 .002719 .001234 .000432 .000427 .000271 | 0.025582 | 0.000068 | ≈0 | 0.025649 | 0.974677 | 0.025323 | 0.007282 | 0.85(0.025323)+0.15(0.007282) = 0.022617 → **0.023** |
| +2 | .029272 .029590 .018886 .007247 .010672 .004888 .001907 .001701 .001081 | 0.105242 | 0.001144 | 0.000020 | 0.106406 | 0.899060 | 0.100940 | 0.029590 | 0.085799+0.004438 = 0.090237 → **0.090** |
| +3 | .059123 .060793 .038153 .015303 .021680 .010437 .003993 .003505 .002228 | 0.215214 | 0.004747 | 0.000174 | 0.220135 | 0.802411 | 0.197589 | 0.060793 | 0.167951+0.009119 = 0.177070 → **0.177** |
| +4 | .093291 .095501 .060033 .026078 .034902 .016836 .006523 .005721 .003640 | 0.342524 | 0.011849 | 0.000702 | 0.355074 | 0.701121 | 0.298879 | 0.095501 | 0.254047+0.014325 = 0.268372 → **0.268** |

Worked example for +4: Σp = 0.342524; Σp² = 0.023698 → /2 = 0.011849; Σp³ = 0.001965 → /3 = 0.000655; Σp⁴ = 0.000174 → /4 = 0.000043; Σp⁵/5 ≈ 0.000003 → −ln∏ = 0.355074 → ∏ = e^(−0.355074) = 0.701121 → ANY_indep = 0.298879 → ANY = 0.85 × 0.298879 + 0.15 × 0.095501 = **0.268372**.

Bounds check against the reported CSV values: Σᵢ pᵢ = 0.028 / 0.106 / 0.215 / 0.344; maxᵢ pᵢ = 0.007 / 0.030 / 0.061 / 0.096 —
0.007 ≤ 0.023 ≤ 0.028 ✔  0.030 ≤ 0.090 ≤ 0.106 ✔  0.061 ≤ 0.177 ≤ 0.215 ✔  0.096 ≤ 0.268 ≤ 0.344 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.023 ≤ 0.218; 0.090 ≤ 0.416; 0.177 ≤ 0.560; 0.268 ≤ 0.666 ✔

### 6.4 Change table versus the prior round

Compared on the **+4 column**, the only like-for-like "four weeks ahead" comparison. Prior +4 values are on the old (anchor-based) window; the "same-window" column re-states this round's λ on the old convention so the epidemiology and the convention can be separated.

| neighbour | prior λ | this λ | prior +4 | this +4 (same window) | this +4 (reported) | driver of the change |
|---|---|---|---|---|---|---|
| Uganda | 0.105 | **0.105** | 0.37 | 0.368 | **0.346** | Mutwanga (Kasindi zone) confirming a **fourth** week at 12/2, **Beni +130.6%**, NK community alerting at **20.6%** on the anchor day, Butembo-axis crossings still unguarded and Mususa vandalised — offset by a **second consecutive national weekly decline**, WHO's "apparent decline in the most recent days" in NK, PoE at 100%/97.4% and **97 days** with zero importations. Hold |
| South Sudan | 0.082 | **0.080** | 0.26 | 0.293 | **0.273** | **Dungu stayed at one case for 8 days** — last round's explicit trigger did not fire, and Haut-Uélé is **−18.3%** with Isiro −64.0%; partly offset by INSP's **daily** South Sudan cross-border key message and by **Haut-Uélé reporting no PoE data at all** on 23, 24 and 26 September |
| **Central African Republic** | 0.038 | **0.044** | 0.15 | 0.170 | **0.158** | **Sud Ubangi's second case (22 September)** on the Ubangi frontier — my own stated trigger — plus **Bas-Uélé 7 → 10 (+42.9%)** with Viadana confirming on the anchor day and the province still having **no compliant treatment centre and no ambulance**. Capped by WHO's 21-day Bas-Uélé count falling 4 → 3 and by an 88.8% Sud Ubangi contact ring |
| **Republic of the Congo** | 0.028 | **0.033** | 0.11 | 0.130 | **0.120** | The same **Sud Ubangi second case** on the shared Ubangi frontier, Africa CDC's Ubangi-River corridor call, INSP's Fluvial-Corridor message on **16 consecutive days**, and a complete **ERVEBO stock-out in Tshopo** — capped by Tshopo's weekly growth collapsing from +39.3% to **+10.3%** with all seven anchor-day samples negative |
| Rwanda | 0.032 | **0.031** | 0.13 | 0.123 | **0.113** | Nothing on WHO's 20 September 19-zone invasion list realized; **Goma 124 days clean**, **South Kivu formally `ended`**, Lubero/Vuhovi last cases 23 September |
| Burundi | 0.016 | **0.015** | 0.06 | 0.061 | **0.056** | **South Kivu's record moved to `ended`** (120 days); offset only by its 55.6% PoE reporting completeness |
| Tanzania | 0.0078 | **0.0075** | 0.03 | 0.031 | **0.028** | Same closure of South Kivu; frontier otherwise unchanged |
| Zambia | 0.0053 | **0.0052** | 0.02 | 0.021 | **0.020** | **Nia-Nia −29.9%** over WHO's 21 days — a second consecutive cooling of the mining focus |
| Angola | 0.0032 | **0.0033** | 0.01 | 0.014 | **0.013** | Marginal rise: the Ubangi frontier has now produced a second case and the Fluvial-Corridor warning has run 16 straight days |
| ~~Kenya~~ | 0.0060 | — | 0.02 | — | — | **Removed from the neighbour set** (no land border with DRC) per the current specification |
| **ANY_NEIGHBOUR** | — | — | 0.75 | 0.723 | **0.666** | −0.027 window convention, +0.000 λ net, −0.057 positive-dependence adjustment (§6.2) |

---

## 7. Leading indicators to watch (would trigger a re-issue)

1. **Whether Sud Ubangi produces a third case, and where.** Two cases in Bulu twelve days apart, with INSP calling for the transmission chain to be broken "very rapidly", is the single most consequential datum for CAR *and* the Republic of the Congo. A third case, or any case in a second Sud Ubangi health zone, would push λ_CAR toward 0.055 and λ_RoC toward 0.042. Conversely, 42 days of silence from 22 September (i.e. 3 November) would take both back down.
2. **Whether Dungu produces a second case, or Aba/Doruma confirm.** Dungu has now been a single case for eight days. A second case there, or the first in Aba or Doruma, would push λ_South Sudan back toward 0.095; continued silence to 30 October (42 days) would take it toward 0.06.
3. **Whether Haut-Uélé resumes point-of-entry reporting.** The province that fronts South Sudan has been absent from the national PoE table on 23, 24 and 26 September. Restored reporting would be a genuine dampener; continued absence means the South Sudan frontier is being watched only from the far side.
4. **Whether Mutwanga/Kasindi keeps confirming and whether the Butembo-axis crossings get security cover.** Mutwanga has confirmed for four consecutive weeks (2 → 6 → 8 → 12). A fifth week, or any confirmed case at the Kasindi point of entry itself, would move λ_Uganda to 0.115.
5. **Whether North Kivu's community-alert collapse persists.** Notification fell from 81.1% to **20.6%** of expected in a single day (25 → 26 September). If that is a one-day reporting artefact it is immaterial; if it persists for a week it is the sharpest degradation of detection on the Uganda/Rwanda-facing front so far this outbreak.
6. **Whether the national decline reaches a third consecutive week, and whether WHO report 20 confirms North Kivu's turn.** Two weekly declines (−20.8%, −16.3%) and WHO's "apparent decline in the most recent days" in North Kivu are the main general dampeners. A third decline with North Kivu's +72.7% reversing would justify cutting the whole sheet; a renewed rise would justify raising it.
7. **Whether any of WHO's remaining 19 invasion-risk zones is realized.** Dungu was 5th of 20 and fell within five days; nothing has fallen in the fortnight since. The remaining names map onto specific frontiers — **Kamango** (Uganda), **Rutshuru, Nyiragongo, Karisimbi, Kirotshe, Rwanguba, Kibirizi** (Rwanda), **Poko** (Bas-Uélé/CAR), **Biringi, Nyarambe, Angumu, Jiba** (Ituri toward Uganda and South Sudan).
8. **Whether Bas-Uélé gets a compliant treatment centre and an ambulance.** Confirmed and suspected patients are being held in non-compliant transit centres at Limba, Poko and Buta with no transport, in the province with 2 of 99 facilities above 80% on IPC. This is the largest single determinant of `local_transmission | imported` for CAR.
9. **Whether the isolation/transfer gap closes.** Only **50.9%** of investigated suspected cases were transferred on the anchor day, and one of Ituri's two validated live PoE alerts was refused transfer at Mabakese. Infectious people not in isolation near a border is the direct mechanism for both events.
10. **Whether the point-of-entry network holds.** 100% strategic-point functionality with 245,383 travellers and 97.4% screening is the single biggest countervailing fact of the round; its loss would remove the main dampener.
11. **WHO's weekly report 20 and any re-issue of the priority tiering.** Report 19 (data as of 20 September) is six days behind the anchor and the tiering is unchanged since 13 September. Adding RoC to the 16 August "particularly high risk of importation" named list would move several neighbours at once.

---

## 8. Key uncertainties and labelled structural priors

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography. What **is** evidenced is that Dungu borders South Sudan (INSP), that Sud-Ubangi borders CAR and the Republic of the Congo (WHO), the WHO-named corridors, the realized trucking-route importation into Uganda, the Kasindi/Dele/Mabakese/Maboya alert and body movements, Africa CDC's Ubangi River corridor and the measured per-day traveller volumes.
- *Where Ganga, Buta, Viadana, Limba and Bulu sit relative to the CAR/RoC frontier.* The repo evidences only that the first four are Bas-Uélé health zones of 11 and that Bulu is one of Sud Ubangi's 16, and that both provinces adjoin CAR (and Sud Ubangi also RoC). That the affected zones are some distance from the frontier rather than on it is static geography — the main reason λ_CAR is 0.044 rather than 0.07 despite two frontier provinces being affected.
- *Where Lubero, Kayna, Biena and Manguredjipa sit relative to the Rwanda frontier.* Evidenced only as North Kivu health zones on the WHO-named Butembo–Beni–Goma corridor; WHO's invasion-risk naming supplies the direction, not the distance.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; anchored qualitatively on the Uganda (5 local cases) versus France/Germany (none) contrast, on the absence of any usable BDBV vaccine, and on a BDBV serial interval inferred from the repo's 21-day contact-follow-up and 42-day rules.
- *Relative national detection/response capacity.* That Rwanda and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities plus a structural prior; the repo gives country-level priority tiers and a 55% → 61% average readiness score, not country-by-country scores.
- *Effect of Uganda's border posture.* The repo's record for the 27 May closure of official DRC crossings has **no source newer than 19 July 2026 — 69 days before the anchor**. I assume the closure and PoE screening persist through the window; relaxation would push λ_Uganda up.
- *The dependence weight φ = 0.15.* A judgement about how much of the "≥1 neighbour" risk is a common shock. Nothing in the repo measures it.

**Uncertainties and things I could not assess:**
- **Nine rounds, zero events.** The strongest single argument against every number here is that 154–174 country-weeks have passed with no importation into any neighbour. It is the main reason the eight non-Uganda neighbours stay at or below 0.273 at +4 despite WHO's "particularly high risk" language for three of them, a regional risk level of **high**, and a frontier province that has now produced a second case.
- **Sud Ubangi's second case is one case.** λ_CAR and λ_RoC were raised 16–18% on a single living case in a province of 16 health zones whose contact ring is being followed at 88.8%. If no third case appears, the rise will have been too large — the mirror image of the Dungu error I made last round.
- **North Kivu's 20.6% alert notification is one day.** Treating a single day's collapse as a detection signal is a judgement; the previous day was 81.1%. I did not raise λ_Uganda on it, only used it to offset the national decline.
- **The two authoritative sources differ in timing, not level.** WHO's newest data are six days behind the anchor. Where they overlap they agree exactly (7,733/3,732 on 20 September; 7,258/3,510 on 13 September). No level disagreement was found this round.
- **Contact-follow-up figures are unreliable.** INSP's national denominator moved between 29,873 and 32,958 across mid-September and again to 31,034 on the anchor day; published rates "do not reconcile between consecutive reports". Follow-up is read qualitatively only.
- **Detection, not arrival, defines the event.** The Sud Ubangi index case travelled on 10 July and was confirmed on 10 September — a 62-day gap — and a Maniema post-mortem was reported positive in error on 5 September and refuted. On the anchor day a body arriving from Uganda could not be swabbed at all. All of this truncates `imported_case` and, more strongly, `local_transmission`.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 13.9-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so it may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival. The same logic applies to the AFC/M23 restrictions and to the unguarded Butembo-axis crossings.
- **Countervailing evidence keeps improving.** 100% PoE functionality, 97.4% screening, 1,535 active beds at 59.1% occupancy, 26 laboratories, two new treatment centres opened at Katwa and Butembo, and a second consecutive national decline. Those are the reasons six of the nine λ values were held or trimmed.
- **Drivers I could not assess at all:** each neighbour's *internal* surveillance sensitivity in its own border districts (no in-repo country-level indicators except priority tier and the pooled readiness score); current traffic volumes at any crossing on the neighbour side; the security situation inside South Sudan's Western Equatoria opposite Dungu; and whether any neighbour has changed its entry measures since mid-July, the newest dated record available.
- **Interior values by design.** No probability is 0.000 or 1.000 (the four floored values are declared in §5.3). Both ends of the sheet carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 9. Self-check performed

- All 80 probabilities ∈ [0,1], reported to **3 decimals**. ✔
- **Non-decreasing across +1 → +4** for all 10 `neighbour_country` values × 2 events (checked row by row, including Angola `local_transmission` 0.001 → 0.001 → 0.002 → 0.004 and Tanzania/Zambia at the low end). ✔
- **`local_transmission` ≤ `imported_case`** at every neighbour × horizon (largest ratio is CAR at +4: 0.060 vs 0.158). ✔
- **`ANY_NEIGHBOUR`**: maxᵢ pᵢ ≤ ANY ≤ min(1, Σᵢ pᵢ) for both events at all four horizons, verified in §6.2 and §6.3 against the reported CSV values, not the unrounded ones. ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- **Row count:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 aggregate rows = **80 rows** + header; **8 rows per neighbour**. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France, Germany, Ethiopia and Kenya absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `forecast_date` = 2026-09-29 for all rows; `anchor_date` = 2026-09-26 for all rows; `days_from_anchor` = 8/15/22/29; `horizon_date` = the four Sundays strictly after the forecast date (2026-10-04, 10-11, 10-18, 10-25), consistent with 2026-09-29 being a Tuesday as independently fixed by the Uganda dashboard's "63 days ago". ✔
- Anchor reconciled four ways (§2.3): the CSV row itself; the metadata `insp_fallback` for N°135; arithmetic closure 7,989 + 78 = 8,067 and 3,852 + 49 = 3,901; WHO report 19's 7,733 / 3,732 matching the CSV row for 2026-09-20 exactly. Provincial totals sum to 8,067 exactly. ✔
- Every current-outbreak figure cited traces to a file listed in §1; no internet was used, no code was executed, and all arithmetic is shown above. ✔
- Safety boundary: only population-level epidemiological and preparedness findings used; no laboratory, sampling, diagnostic, clinical-treatment, pathogen-handling or other protocol-level detail retrieved, restated or inferred. ✔
