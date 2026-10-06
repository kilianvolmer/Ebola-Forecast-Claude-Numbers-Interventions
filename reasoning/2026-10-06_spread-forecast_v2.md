# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-10-06 (Tuesday — pipeline runtime contract; independently confirmed in §2.4)
**Information cutoff:** 2026-10-06T06:00Z (shared issue time). Nothing published after this time is used.
**anchor_date / anchor:** **2026-10-02** — DRC national cumulative **8,442 laboratory-confirmed cases** and **4,080 confirmed deaths** (crude CFR 48.3%), INSP situation report **N°141**.
**source_countries:** `DRC` (single source country; see §2.1).
**Neighbour set (9):** Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia.
**Output:** `forecasts/spread/2026-10-06.csv` — 9 neighbours × 2 events × 4 horizons = 72 rows + 8 `ANY_NEIGHBOUR` rows = **80 rows**.

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

All arithmetic below was done by hand (series expansions shown); no code was executed and no network was used.

---

## 1. Sources actually read in this repository

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series. Rows used this round: 7,614/3,676 (09-18), 7,672/3,699 (09-19), 7,733/3,732 (09-20), 7,989/3,852 (09-25), **8,067/3,901 (09-26 — last round's anchor)**, 8,116/3,924 (09-27), 8,171/3,954 (09-28), 8,224/3,982 (09-29), 8,300/4,018 (09-30), 8,376/4,042 (10-01), **8,442/4,080 (10-02 — last row, this round's anchor)**. Also 7,113/3,437 (09-11), 6,522/3,134 (09-04) and 5,945/2,862 (08-28) for the weekly-rate comparison |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-10-02** for confirmed cases (**8,442**), confirmed deaths (**4,080**), recovered (2,213) and suspected-in-isolation (846); `insp_fallback` for 2026-10-01, report **N°141**, `insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`. Known parse artefacts re-confirmed and **not used**: the 2026-08-05/06 rows, `suspected_cases` frozen at 2026-08-04 and `suspected_deaths` at 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | **81 location records** (80 last round). Country-level records: **DRC** (active, last case **2026-10-02**), **Uganda** (**ended**, last case 2026-06-21), **France** (ended), **Germany**. **No neighbour has acquired a country record.** Carries INSP sitreps N°136–**N°141 (reporting day 2 October 2026)** and Africa CDC sitrep **No. 132 (2 October 2026)**. Decisive new facts: **Alimbongo (North Kivu) newly affected on 2 October** (64th health zone); **North Kivu 1,657/979 across 17 of 34 zones**; **Mutwanga 15/3 with a case on 1 October**; **Beni 376/252**; **Ituri 6,370/2,933**; **Haut-Uélé 352/146**; **Tshopo 48/16 with INSP describing a "lull"**; **Dungu still a single case dated 2026-09-18**; **Bulu/Sud Ubangi still 2/1, last case 2026-09-22**; Bas-Uélé unchanged, last case 2026-09-26 |
| `data/spread-summaries/screened_reports.json`, `data/context-summaries/screened_reports.json` | Ingest inventory. Newest INSP sitrep = reporting day 2026-10-02; newest Africa CDC brief = 2026-10-02; **newest WHO AFRO weekly = `2026-09-20_afro_who_reports.pdf` (external situation report 19, data as of 20 September)** — i.e. WHO's formal products are 16 days behind the cutoff this round |
| `data/context-summaries/context_summary.json` | WHO risk assessment (unchanged); WHO **13 September priority tiering** (still the newest); WHO's **20 September invasion-risk forecast** (19 remaining at-risk zones, incl. Alimbongo); WHO's 16 August named list; readiness-assessment status; INSP key messages on **cross-border surveillance with South Sudan** and the **Fluvial Corridor / Sud Ubangi**, both repeated daily through **2 October**; Africa CDC's **Ubangi River** corridor call; North Kivu community-alert notification 26 Sep–2 Oct; North Kivu contact follow-up **60.2%** on 2 October; PoE reporting completeness and the **Haut-Uélé / Bas-Uélé / South Kivu / Sud Ubangi PoE blackout**; Bas-Uélé's missing treatment centre and ambulance on 2 October; Butembo-axis security |
| `data/npi-summaries/npi_summary.json` | Anchor-day PoE/PoC operations (**100% strategic-point functionality in Ituri, North Kivu and Tshopo; 268,489 travellers; 97.0% screened; 97.9% hand-washing; 8 alerts**); alert/validation/transfer series (2,493 alerts, 99.9% verified, 405 validated, 100% investigated, **207 transferred = 51.1%**); contact follow-up to 2 October (**73.1% national; North Kivu 60.2%; Sud Ubangi 77.3% of 44**); laboratory throughput (323 samples, 66 positive, **20.4% positivity**); ring/decontamination series (North Kivu 60.0% rings, 23.3% households; Ituri 53.8% rings with a **strike at Bunia**); IPC scorecard **42%** at Butembo; safe-burial series; **Uganda's border measures — the 27 May 2026 closure of official DRC crossings still has no source newer than 19 July 2026** |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine**; ERVEBO to be used for BDBV only within a research protocol (SAGE); Oxford ChAdOx1 and Moderna mRNA-1469 remain **Phase 1**; **ERVEBO stock-out halted vaccination in Ituri on 30 September** and the Tshopo stock-out persists; compassionate vaccination began in **Viadana (Bas-Uélé) on 2 October** (13 persons) |
| `data/processed/uganda/numerical_data_uganda_metadata.json`, `..._cases.csv`, `..._numerical_values.csv` | Uganda dashboard as-of "Tuesday, 28 July 2026", "**Updated 70 days ago**" → 70 = 10×7, which fixes **2026-10-06 = Tuesday** (§2.4); **20 confirmed cases, 3,525 persons tested**; case series 2026-05-15 → 2026-07-28 with **last new case 2026-06-21** and zero every day since |
| `forecasts/spread/2026-09-29.csv`, `reasoning/2026-09-29_spread-forecast.md` (and the nine earlier rounds) | **The mounted prior** (no `prior_forecasts/` mount this run; the contract directs me to treat 2026-09-29 as the prior). Used for the scoring comparison in §3. Every λ below is re-derived |

**Safety boundary observed.** Only population-level surveillance figures, published epidemiological summaries and forecasting method are used. Where repository sources contain laboratory, sampling, diagnostic, clinical-management or other protocol-level material, only the high-level public-health finding (e.g. "a laboratory network reported N positives among M samples", "no licensed BDBV vaccine exists", "a province lacks a standards-compliant treatment centre") has been used, and no operational or implementation detail has been retrieved, restated, reconstructed or inferred.

---

## 2. Frame

### 2.1 Source country = DRC only

`spread_summary.json` still holds exactly four country-level records. **DRC** is active with its last confirmed case on the anchor day. **Uganda** is `ended` (last case 21 June 2026; outbreak declared over 28 July 2026); Africa CDC's sitrep No. 132 for 2 October still counts "1 district in Uganda", i.e. the historical Kampala district, with no new district. **France** is ended (1 imported case, no secondary transmission) and **Germany** holds a single medevac with no secondary transmission.

So `source_countries = DRC`, and **Uganda is a neighbour, not a source**. For Uganda, `imported_case` means at least one *new* laboratory-confirmed BDBV case — a **re-introduction against a cleared baseline**; its historical 20 cases do not count. `local_transmission` means ≥1 onward generation from such a re-introduction.

### 2.2 Neighbour set — nine countries

The task specifies DRC's land-border neighbours: **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia**. Same set as last round.

- **France and Germany are excluded** — isolated imported/medevac cases with no border adjacency. They are used only as evidence that international exportation is realized and that rapid isolation prevented onward spread in both.
- **Kenya and Ethiopia are excluded** — no land border with the DRC (Kenya was carried in rounds 1–9 and dropped in round 10).
- **No neighbour has a case.** After **20.1 weeks** there is still no confirmed BDBV case in any of the eight non-Uganda neighbours, and none in Uganda for **103 days**.

### 2.3 Anchor and its reconciliation

**Anchor = 2026-10-02; 8,442 cumulative confirmed cases and 4,080 cumulative confirmed deaths (CFR 48.3%).** This is the latest date on or before the cutoff on which the DRC series reports either cumulative confirmed cases or deaths.

Four independent checks:

1. **The series row itself.** `DRC_numerical_data_daily.csv` last row: `DRC,2026-10-02,8442,4080,2213,,,846,`.
2. **Metadata provenance.** The GitHub confirmed-case and confirmed-death files both carry `latest_date = 2026-10-02` with `latest_value` 8,442 and 4,080; the `insp_fallback` block names report **N°141**.
3. **Arithmetic closure against the qualitative record.** `spread_summary.json` narrates N°141 for 2 October: **66 new confirmed cases** (North Kivu 33, Ituri 28, Haut-Uélé 3, Tshopo 2), including **22 community deaths confirmed post mortem**, plus **16 intra-treatment-centre confirmed deaths = 38 confirmed deaths of the day**. From the 10-01 row: 8,376 + 66 = **8,442** ✔ and 4,042 + 38 = **4,080** ✔. The same record gives "8,442 confirmed cases and 4,080 confirmed deaths (case fatality 48.3%) with 2,213 people recovered" and **64 of 167 health zones (38.3%)**, 246 of 3,104 health areas, in **seven provinces**.
4. **Provincial totals close exactly.** Ituri **6,370 / 2,933** (28/36 zones) + North Kivu **1,657 / 979** (17/34) + Haut-Uélé **352 / 146** (7/13) + Tshopo **48 / 16** (7/23) + Bas-Uélé **10 / 4** (3/11, no case 09-27…10-02) + Sud Ubangi **2 / 1** (1/16) + South Kivu **3 / 1** (ended) = 6,370+1,657 = 8,027; +352 = 8,379; +48 = 8,427; +10 = 8,437; +2 = 8,439; +3 = **8,442** ✔.

**Disagreement noted, as instructed.** The one systematic disagreement remains a **timing** one, and it has widened: WHO's newest weekly product in the repo is external situation report 19 with **data as of 20 September**, now **twelve days behind the anchor and sixteen days behind the cutoff**. Where WHO and INSP could be compared in earlier rounds they agreed to the unit (7,733/3,732 on 2026-09-20 matched the CSV row exactly). This round there is no overlapping WHO figure to compare, so **the INSP series is the sole reference for counts** and every WHO statement used below is explicitly dated 20 September or earlier. Africa CDC's 2 October brief corroborates the day's health-zone count (64) and Alimbongo independently.

### 2.4 Weekday grid and horizons

**2026-10-06 is a Tuesday**, verified from `numerical_data_uganda_metadata.json`: the dashboard as-of date is "Tuesday, 28 July 2026" and the scrape is recorded as "**Updated 70 days ago**"; 70 = 10×7, so the scrape day is a Tuesday, i.e. today (28 July + 70 days = 6 October). Hence 2026-10-02 is a **Friday**, and the Sundays strictly after the forecast date are 2026-10-11, 10-18, 10-25 and 11-01 — matching the pipeline contract.

| horizon | horizon_date (Sunday) | days_from_anchor (2026-10-02 →) | exposure window from the **cutoff** (2026-10-06T06:00Z → end of horizon_date) | w_k = days/7 |
|---|---|---|---|---|
| +1 | 2026-10-11 | 9 | **5.75 d** | 0.82142857 |
| +2 | 2026-10-18 | 16 | **12.75 d** | 1.82142857 |
| +3 | 2026-10-25 | 23 | **19.75 d** | 2.82142857 |
| +4 | 2026-11-01 | 30 | **26.75 d** | 3.82142857 |

The event is a case *reported* **after the information cutoff** and by `horizon_date`, so the hazard's exposure window is measured from the cutoff, not from the anchor (convention introduced last round and retained). The CSV still records `days_from_anchor` = 9/16/23/30 as the specification requires. Because the anchor-to-cutoff gap is 4 days this round (against 3 days last round) while the Sunday grid also moved by 7 days, **w_k is identical to last round's**, so the +1…+4 columns are directly comparable with `forecasts/spread/2026-09-29.csv` with no convention adjustment.

Probabilities are **cumulative**: the chance the event is observed at least once in the window, including in countries that have had cases before (Uganda).

---

## 3. Comparison with the mounted previous forecast (`forecasts/spread/2026-09-29.csv`)

| what was forecast | what happened |
|---|---|
| `ANY_NEIGHBOUR` `imported_case` **+1 = 0.218** for the week ending **2026-10-04** | **No event.** `spread_summary.json` still contains exactly four country records (DRC, Uganda `ended`, France `ended`, Germany); no neighbour has a record; Africa CDC's 2 October brief still counts 64 affected health zones in the DRC "alongside 1 district in Uganda". The 78.2% "no event" branch realized |
| Uganda `imported_case` +1 = 0.087 | No event. Uganda's dashboard still shows 20 confirmed / 3,525 tested; last case 21 June |
| South Sudan trimmed to λ = 0.080 on the explicit judgement that "Dungu stayed at one case, so last round's +17% rise was too large" | **Correct.** Dungu's record still reads `first_case_date = last_confirmed_case_date = 2026-09-18` — one case, now **14 days** old at the anchor and **18 days** at the cutoff. No case in any other Haut-Uélé frontier zone. The trim was the right direction |
| CAR raised to 0.044 and RoC to 0.033 on the Sud Ubangi second case (22 September), with the caveat "if no third case appears, the rise will have been too large" | **The caveat bit.** Sud Ubangi notified **no confirmed case** on any of the six reporting days 27 September – 2 October; Bulu remains 2 confirmed / 1 death, last case 22 September (14 days before the cutoff), and its contact-ring denominator has shrunk from 98 to 44. Bas-Uélé likewise notified no confirmed case 27 September – 2 October. **Both λ are trimmed back part-way this round** |
| Trigger 4: "a fifth week of Mutwanga/Kasindi confirmations would move λ_Uganda to 0.115" | **Fired.** Mutwanga went 12 (26 Sep) → **14 (30 Sep) → 15 confirmed / 3 deaths (1 Oct)** — a fifth consecutive week in the health zone that contains the Kasindi crossing. λ_Uganda moves to exactly the pre-committed 0.115 |
| Trigger 5: "if North Kivu's 20.6% community-alert notification persists for a week it is the sharpest degradation of detection on the Uganda/Rwanda-facing front so far" | **Fired.** Notification ran 20.6% (26 Sep), 39.8% (29 Sep), 42.6% (30 Sep), 39.4% (1 Oct) before recovering to 71.7% (2 Oct); North Kivu contact follow-up fell to **60.2% (8,793/14,595)** on 2 October, the weakest province, and its PoE reporting completeness fell to **81.0% (17 of 21)** |
| Trigger 6: "a third consecutive weekly national decline would justify cutting the whole sheet" | **Did not happen — the curve turned back up.** 56.4 new confirmed cases/day in the week to 26 September → **62.5/day over 27 September – 2 October (+10.8%)** |
| Trigger 7: "whether any of WHO's remaining 19 invasion-risk zones is realized" | **Fired.** **Alimbongo** (15th on WHO's 20 September list) became the country's 64th affected health zone on **2 October** with 4 confirmed cases including 2 community deaths — the second of the 20 to be realized, after Dungu |

**Cumulative scoring context.** Across ten issued rounds, **no neighbour event has ever occurred**. Over the whole outbreak the eight non-Uganda neighbours have accumulated 20.14 weeks × 8 = **161.1 country-weeks with zero events**; Uganda has run **14.71 weeks** with zero since 21 June. A rule-of-three bound puts the 95% upper limit on the *average* per-country weekly hazard for the eight at ≈ 3/161.1 = **0.0186**, whereas my current non-Uganda λ set averages (0.078+0.040+0.032+0.030+0.015+0.0075+0.0054+0.0033)/8 = 0.2112/8 = **0.0264**. That is a real, declared tension: my sheet sits above the historical average rate. I keep it there because the present configuration — seven affected provinces, 64 affected health zones, two frontier provinces affected, and WHO's standing "high for neighbouring countries" assessment — is more adverse than the average of the whole observed period, and because the rule-of-three bound is a bound on a *constant* rate that the evidence says is not constant. But the tension is the single biggest reason the whole sheet stays restrained, and it is why only one λ rose materially this round.

Week-by-week calibration of the last round specifically: under last round's Λ = 0.3355 the one week between cutoffs (2026-09-29T06:00Z → 2026-10-06T06:00Z = exactly 7.0 days) implied P(≥1 neighbour) = 1 − e^(−0.3355) = 0.285. Observing zero is the 71.5% branch — entirely unremarkable, so last round is not rejected by its own outcome.

**What I changed as a result.** (i) λ_Uganda raised to the pre-committed 0.115 on the Mutwanga fifth week plus North Kivu's acceleration and detection degradation. (ii) λ_CAR and λ_RoC trimmed back part-way (0.044 → 0.040 and 0.033 → 0.030) because the Sud Ubangi chain produced no third case, which is exactly the self-correction I committed to last round. (iii) λ_South Sudan trimmed again (0.080 → 0.078) on Dungu's continued silence. (iv) λ_Rwanda nudged up (0.031 → 0.032) on Alimbongo and province-wide North Kivu intensification. (v) Zambia nudged up (0.0052 → 0.0054) on the Nia-Nia/Mambasa/Komanda corridor staying active. (vi) Method, window convention and the φ = 0.15 dependence weight are unchanged, so every change in the CSV this round is epidemiology, not convention.

---

## 4. Evidence driving the export hazard (all traced to §1 files)

### 4.1 Source-side pressure: the decline has ended and the epidemic's centre of gravity has moved to North Kivu

- Confirmed cases by INSP reporting day on 7-day windows ending at the anchor: 08-28 **5,945** → 09-04 **6,522** (+577) → 09-11 **7,113** (+591) → 09-18 **7,614** (+501) → 09-25 **7,989** (+375) → **10-02 8,442 (+453)**. Two consecutive weekly declines (−15.2%, −25.1% on this grid) have been followed by a **+20.8% rebound**.
- On the cleaner like-for-like comparison used last round (per-day rate over the days since the previous anchor): week to 09-26 = 395/7 = **56.4 cases/day**; 09-27…10-02 = (8,442 − 8,067)/6 = 375/6 = **62.5 cases/day**, i.e. **+10.8%**. Daily increments behind it: 09-27 **49**, 09-28 **55**, 09-29 **53**, 09-30 **76**, 10-01 **76**, 10-02 **66** (sum 375 ✔).
- Deaths: 3,901 → 4,080 = +179 over 6 days = **29.8/day**, against 202/7 = 28.9/day the week before. CFR 4,080/8,442: 8,442 × 0.48 = 4,052.2, residual 27.8, 27.8/8,442 = 0.0033 → **48.3%**, essentially flat.
- **The provincial mix inverted.** North Kivu went 1,523 (09-26) → **1,657 (10-02)**, +134 in six days = **22.3/day**, against (1,523 − 1,425)/6 = 16.3/day over the preceding six days — **+37%**. Ituri went 6,155 → **6,370**, +215 in six days = **35.8/day**, against ≈45.7/day over the preceding six days (national +395 less North Kivu +98, Haut-Uélé ≈ +15, Tshopo +4, Bas-Uélé +3, Sud Ubangi +1 ⇒ Ituri ≈ +274 over 6 days) — **−22%**. North Kivu's share of national new confirmations rose from **24.8% to 35.7%**, and on the anchor day North Kivu contributed **33 of the 66 cases (50.0%)** against Ituri's 28 — **the first reporting day of the outbreak on which North Kivu led the country**.
- **Alimbongo (North Kivu) became the 64th affected health zone on 2 October** with 4 confirmed cases including 2 community deaths; North Kivu now counts **17 of its 34 zones (50.0%)**. Africa CDC's sitrep No. 132 confirms it independently and describes North Kivu's community transmission as "active and sustained".
- Test positivity on the anchor day: **66 positives of 323 samples (20.4%)** nationally, but **33 of 116 (28.4%) in North Kivu** against 28 of 171 (16.4%) in Ituri — the same inversion in the laboratory data.
- The isolation/transfer gap persists: 2,493 alerts, 2,492 verified (99.9%), **405 validated, all investigated, 207 transferred = 51.1%**.
- Case-management load: Ituri 378 patients at **37.2%** occupancy; North Kivu 364 patients, only 261 of them in standards-compliant structures, at **63.0%** occupancy. A treatment centre for Mabalako at Mangina was validated by the local security council on 2 October; construction continues at Musienene.

*Interpretation for this sheet.* A re-accelerating national curve whose growth is concentrated in the province that fronts **Uganda's Rwenzori crossings and, further south, Rwanda** is the single most important change of the round. It pushes λ_Uganda and λ_Rwanda up and leaves the Uele/Ubangi-facing hazards flat to lower.

### 4.2 Uganda-facing front: a fifth week at the Kasindi crossing zone, Beni at CFR 67%, and a week of degraded detection

Upward:
- **Mutwanga — the health zone containing the Kasindi crossing — is now 15 confirmed / 3 deaths with a case on 1 October**, having run 2 (31 Aug) → 6 → 8 → 12 (26 Sep) → 14 (30 Sep) → **15 (1 Oct)**. That is a **fifth consecutive week** of confirmations in the border health zone and the explicit trigger I set last round.
- **Beni 376 confirmed / 252 deaths, CFR 67.0%**, up from 329/220 on 26 September (+47 in six days); Beni supplied 9 of North Kivu's 33 cases on the anchor day. Beni sits on both the Kasindi–Beni axis to Uganda and the Beni–Mangina (Mabalako) axis.
- **Katwa 8, Alimbongo 4, Mabalako 3, Butembo 2, Kalunguta 2, Kayna 2, Kyondo 1, Lubero 1, Musienene 1** on the anchor day — a broad, not a single-zone, intensification along the Butembo–Beni corridor.
- **Detection on that frontier degraded for a full week.** North Kivu's community-alert notification ran **20.6% (26 Sep) → 39.8% (29 Sep) → 42.6% (30 Sep) → 39.4% (1 Oct) → 71.7% (2 Oct)** of the 650 expected; **contact follow-up fell to 60.2% (8,793 of 14,595) on 2 October**, the weakest province and far below the 95% requirement; **PoE reporting completeness in North Kivu fell to 81.0% (17 of 21)** against 96.7% in Ituri and 100% in Tshopo.
- **Containment quality on that frontier is poor:** only **15 of 25 expected rings opened (60.0%)** and **7 of 30 identified households decontaminated (23.3%)** on the anchor day, with no decontaminated household given a kit; the four IPC scorecard assessments at Butembo returned a mean of **42%**; a refusal of decontamination was recorded at Katwa.
- The Butembo-axis points of control have no security support and their staff are threatened (INSP, repeated through late September).

Downward:
- **The point-of-entry network is at full strength and busier than ever.** On the anchor day all strategic points of entry and control in Ituri, North Kivu and Tshopo were **100% functional**, **268,489 travellers** were recorded (Ituri 147,336, **North Kivu 98,712**, Tshopo 22,441), **97.0% screened**, 97.9% hand-washing, 99.0% sensitized. North Kivu's traveller volume is up from 79,509 on 26 September — more movement, but all of it inside a screened channel.
- **PoE alert yield remains minimal**: only **eight alerts** nationally (seven Ituri, one North Kivu), and all seven Ituri alerts were validated and referred.
- **The West Nile axis is cold**: Mahagi last case 2026-07-27 (ended, 67 days), **Ariwara 2026-08-17 (46 days)**, **Aru 2026-08-28 (35 days, silent)** — the corridor that actually produced Uganda's importations in May–June is quiet.
- **Uganda has run 103 days (14.71 weeks) with zero importations** while operating the most sensitive detection in the set and having tested 3,525 persons, with 0 active contacts and all 831 listed contacts having completed 21-day follow-up.

**Net: λ_Uganda raised 0.105 → 0.115 (+9.5%).** The pre-committed trigger fired, and it fired alongside North Kivu's +37% acceleration, its first-ever lead of the national daily count, a newly affected zone, and a week of measurably degraded provincial detection — rather than, as last round, against a declining national curve.
*Likelihood check:* λ = 0.115 ⇒ L = 0.1221676; P(0 importations in 14.71 weeks) = e^(−0.1221676 × 14.714) = e^(−1.7976) = **0.166**. The observed 103-day zero sits in the upper sixth of the distribution — consistent, but only just. This is the ceiling the Uganda record will bear, so 0.115 and no higher.

### 4.3 South Sudan-facing front: institutionally escalated, epidemiologically stalled for a second week

Upward:
- **INSP's "pursue cross-border surveillance with South Sudan" key message has now run every reporting day from 19 September to 2 October** — fourteen consecutive days — and is repeated in the anchor-day key messages alongside the Fluvial-Corridor message.
- **Haut-Uélé is still reporting no point-of-entry data at all.** On 28, 29, 30 September and 1 and 2 October the PoE table covers only Ituri, North Kivu and Tshopo, with Haut-Uélé, Bas-Uélé, South Kivu and Sud Ubangi "again transmitting no point-of-entry report". The frontier province's border surveillance remains invisible in national reporting.
- **Haut-Uélé's care capacity is still deficient:** INSP records for 2 October that **Pawa and Wamba still have no standards-compliant treatment centre**; provincial contact follow-up ran 77.6% (30 Sep) → 84.9% (1 Oct) → 87.0% (2 Oct).
- WHO stated for 20 September that Dungu, which borders South Sudan, is the latest affected zone and that "this geographic expansion heightens concern about further spread towards international borders".

Downward:
- **Dungu has produced no second case in a further fortnight.** Its record still reads `first_case_date = last_confirmed_case_date = 2026-09-18` — a single post-mortem-confirmed community death, **14 days** old at the anchor and **18 days** at the cutoff. Haut-Uélé's anchor-day cases came from Wamba (2) and Rungu (1); the 27 September – 1 October cases came from Pawa, Wamba, Boma Mangbetu and Isiro. No case in Aba, Doruma or any other frontier zone.
- **The province is growing slowly**: 331 (26 Sep) → **352 (2 Oct)**, +21 in six days = 3.5/day; 2 confirmed deaths on the anchor day; only 3 positives among 20 samples (15.0%).
- South Sudan holds WHO **Priority 1B** standing (13 September tiering), a completed repeat readiness assessment, two assessed treatment units, 80+ trained frontline workers in Juba, ongoing regional deployment, and the Bangui cross-border framework of 14–15 August.
- 20.1 weeks with zero regional importations.

**Net: λ_South Sudan trimmed 0.078 (from 0.080).** The institutional escalation is real and the Haut-Uélé PoE blackout is a genuine blind spot, but the only frontier zone ever affected has been silent for 18 days as of the cutoff — closing on the 21-day maximum incubation period that the repo's own contact-follow-up rule implies — and the province is the slowest-growing of the five with active transmission. A small, not a large, trim: the blackout means absence of evidence is weaker evidence here than elsewhere.

### 4.4 CAR-facing front: the Ubangi chain produced no third case and Bas-Uélé notified nothing for six days

Upward:
- **Bas-Uélé's containment capacity got worse, not better.** INSP states for 2 October that the province still has **neither a standards-compliant treatment centre nor an ambulance for transferring patients**, and that its **16 suspected patients in isolation** are being held in the **non-compliant transit centres of Limba, Poko and Buta** — up from five patients on 26 September. Of three death alerts on the anchor day (two Ganga, one Buta) only two bodies were swabbed, with a failure recorded in the Triangle health area (Buta) and persistent resistance to swabbing at Bomea (Buta).
- **Poko**, one of Bas-Uélé's zones, remains on WHO's 19-zone invasion-risk list of 20 September.
- CAR holds WHO **Priority 1B** standing and remains on WHO's 16 August named list of countries at "particularly high risk of importation" (with Uganda and South Sudan).
- INSP's Fluvial-Corridor key message now **explicitly names Sud Ubangi** (30 September, 1 and 2 October) and Africa CDC has called for reinforced cross-border surveillance **along the Ubangi River**, identifying the river corridor as a spread pathway.

Downward:
- **No third Sud Ubangi case.** The province notified no confirmed case on any of 27 September – 2 October; Bulu remains **2 confirmed / 1 death**, last case **22 September** — 10 days at the anchor, **14 days at the cutoff**. The contact-ring denominator has fallen from 98 to **44** (follow-up 77.3% on 2 October; 93.9% on 30 September), which is what a ring being closed out looks like rather than a chain propagating.
- **Bas-Uélé notified no confirmed case for six consecutive reporting days** (27 September – 2 October); it stands unchanged at **10 confirmed / 4 deaths** in 3 of 11 zones, last case 26 September.
- The response is working the rings it has: on the anchor day **all 10 health establishments of Viadana, Buta and Ganga were followed up (100%)** with all 54 providers and 10 hygienists briefed; all three Buta triage points were functional (100%); **compassionate vaccination began in Viadana on 2 October** (13 persons). Provincial contact follow-up was **94.6% (175/185)** — the best in the country.
- CAR holds a completed repeat readiness assessment, hosts the Bangui framework and has ongoing regional technical deployment; the distance from Buta/Viadana/Ganga and from Bulu to the frontier remains a structural prior (§7).

**Net: λ_CAR trimmed 0.044 → 0.040 (−9%).** Last round's rise rested on a single second Bulu case with the explicit caveat that it would be too large if no third case followed. None followed, and Bas-Uélé went silent for six days. I trim back part-way rather than all the way to 0.038 because the *containment* picture deteriorated: sixteen suspected patients are now being held in non-compliant transit centres in a province with no ambulance.

### 4.5 The Republic of the Congo: the same Ubangi silence, and Tshopo in an explicit lull

Upward:
- **INSP's Fluvial-Corridor key message has now run every day from 11 September to 2 October** — twenty-two consecutive days — asking that preparedness and response be strengthened in the Fluvial Corridor provinces and surroundings, "notably Sud Ubangi".
- **Tshopo's vaccine supply has failed and its facilities are weak:** the ERVEBO stock-out persists (with vaccination in Ituri also temporarily halted by a stock-out on 30 September); the Wandungu health centre (Kabondo) was found on 2 October to have no triage area and poor waste management; construction of the Kongakonga isolation unit and the Bafwasende treatment centre is still under way.
- RoC holds WHO **Priority 1B** standing (promoted 13 September) and a completed repeat readiness assessment.

Downward:
- **Tshopo is in an explicit lull.** The province went 43 (23 Sep) → **48 / 16 deaths (2 Oct)** across 7 of 23 zones — **+5 in nine days** against +10.3% the previous week and +39.3% the week before that; INSP "describes a lull (*accalmie*) in Tshopo compared with the previous 72 hours"; the anchor day's two cases were both living cases in Makiso-Kisangani, from 2 positives among 9 samples.
- The **same Sud Ubangi silence** described in §4.4 — the Ubangi frontier chain has not propagated.
- Tshopo's own delivery is improving: all 18 health establishments followed up in six zones with 186 providers briefed (100%) on 2 October, and 150 frontline providers of Makiso-Kisangani's private facilities completed integrated training.
- Kinshasa reports no cases; barge transit from Kisangani to Brazzaville is slow (structural prior).

**Net: λ_RoC trimmed 0.033 → 0.030 (−9%).** Symmetric with CAR: the trigger that drove last round's rise did not propagate, and the province that actually feeds the river corridor is now in a declared lull. The standing Fluvial-Corridor warning and the Tshopo supply failure keep it above its pre-rise 0.028.

### 4.6 Rwanda-facing districts: the Goma ring is still clean, but the province around it is intensifying

Upward:
- **North Kivu at 1,657 / 979 (CFR 59.1%, the highest of the heavily affected provinces) across 17 of 34 zones**, growing 22.3 cases/day and supplying half the country's anchor-day confirmations.
- **Alimbongo — 15th on WHO's 20 September invasion-risk list — was realized on 2 October.** Alimbongo is a Lubero-territory zone on the WHO-named **Butembo–Beni–Goma** corridor, i.e. the southward tip of the North Kivu focus is advancing, not static. **Kayna** (2 cases on the anchor day) and **Lubero** (1) lie on the same southward axis.
- The 20 September invasion-risk list still names **Karisimbi, Nyiragongo, Rutshuru, Kirotshe, Rwanguba and Kibirizi** — six Rwanda-facing zones.
- The province-wide detection degradation of §4.2 (community alerting 39–43% for four of seven days, contact follow-up 60.2%, PoE completeness 81.0%, ring opening 60.0%, household decontamination 23.3%) applies to this frontier too.

Downward:
- **Goma's last confirmed case remains 25 May — 130 days** and its record is `ended`; **South Kivu's record is `ended` with its last case 29 May — 126 days**; neither has been reopened.
- None of the six Rwanda-facing invasion-risk zones has been realized in the 12 days since the list was issued.
- Rwanda holds **Priority 1B**, a shared contingency plan, **entry restrictions** on travellers who had been in DRC/Uganda/South Sudan, and a completed repeat readiness assessment; it is **not** on WHO's 16 August named list. AFC/M23 movement restrictions cut precisely that corridor.

**Net: λ_Rwanda raised 0.031 → 0.032 (+3%).** A small raise: the frontier zones themselves are still clean and a long way from confirming, but the province behind them accelerated 37% in six days, realized a new zone on the southward corridor, and lost a week of alerting and follow-up quality.

### 4.7 Burundi-facing front: unchanged, and the bordering province is still formally closed

- Burundi's only DRC land border is with **South Kivu**, whose record remains **`ended`**, last confirmed case **29 May 2026 — 126 days** before the anchor, far beyond the 42-day (twice-maximum-incubation) rule.
- Offsetting, and unchanged: South Kivu **again transmitted no point-of-entry report** on each of 28 September – 2 October, so its frontier is unwatched in national reporting; earlier rounds evidenced the absence of isolation facilities at the Kavimvira, Kalundu Port SNCC and Baraka points of entry, unreversed. The Sud Ubangi index case remains the standing demonstration that a South Kivu resident can travel ~1,500 km by river and be detected only post mortem, 62 days after departure.
- Burundi holds **Priority 1B**, a completed repeat readiness assessment and continuing regional deployments.

**Net: λ_Burundi held at 0.015.** Nothing moved in either direction.

### 4.8 The far neighbours

- **Tanzania.** Borders the DRC only across Lake Tanganyika, facing **South Kivu (`ended`, 126 days)** and Tanganyika (never affected), plus Uganda, Rwanda, Burundi and Zambia, none affected. WHO **Priority 2** with a completed repeat readiness assessment. **λ held at 0.0075.**
- **Zambia.** Borders Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** across the 81 spread records. The mechanism is the mining/trucking circuit on the WHO-named **Bunia–Komanda–Mambasa–Nia-Nia–Kisangani** corridor, which stayed active rather than cooling: Nia-Nia reported 9 cases on 27 September, 3 on 29 September and 4 on 2 October, with Mandima (4 on the anchor day, 11 on 28 September) and Komanda (3 on the anchor day) also active. WHO's last 21-day measure (20 September) still had Nia-Nia at −29.9%, which caps the move. WHO **Priority 2** with a completed repeat readiness assessment. **λ raised 0.0052 → 0.0054.**
- **Angola.** Borders Kongo Central / Kwango / Lunda — none affected; the greatest distance from active transmission in the set. WHO **Priority 2** with a completed repeat readiness assessment. The Congo River axis terminates in Kinshasa and Kongo Central on Angola's frontier and INSP's Fluvial-Corridor message has run 22 straight days, but the Ubangi frontier produced no third case and Kinshasa remains unaffected — the two considerations cancel. **λ held at 0.0033.**

### 4.9 Authoritative overall risk levels (the calibration ceiling and floor)

- PHEIC declared 16 May 2026: **low globally, high regionally**. Africa CDC Public Health Emergency of Continental Security, 18 May.
- **WHO's risk assessment — newest formal statement in the repo, as of 20 September 2026 — is unchanged:** "the risk of further spread remains **very high within the Democratic Republic of the Congo** … **high for neighbouring countries sharing land borders with it** and **low elsewhere in Africa and globally**."
- **WHO priority tiers (13 September 2026, still current):** **1A** DRC; **1B** Uganda, Central African Republic, South Sudan, Republic of the Congo, Burundi, Rwanda; **2** Angola, Ethiopia, Tanzania, Kenya, Zambia.
- WHO, 16 August 2026 (still the newest **named-country** statement): **Uganda, South Sudan and the Central African Republic remain at particularly high risk of importation**.
- Readiness: repeat readiness assessments completed by **Angola, CAR, South Sudan, Tanzania, Kenya, Republic of the Congo, Rwanda and Zambia**; average readiness score among Priority 1 and 2 countries 58%; all ten Priority 1 and 2 countries have shared contingency plans; regional deployments continue in South Sudan and the DRC.
- Named corridors: **Ariwara–Aru–Mahagi** → Uganda's West Nile and onward to Eastern Equatoria (South Sudan); **Bunia–Nizi–Mahagi**; **Bunia–Tchomia (Lake Albert)**; **Beni–Kasindi**; internally **Bunia–Mongbwalu–Wamba–Isiro**, **Bunia–Komanda–Mambasa–Nia-Nia–Kisangani** and **Butembo–Beni–Goma**; plus INSP's **Fluvial Corridor (notably Sud Ubangi)**, **cross-border surveillance with South Sudan at Dungu**, and Africa CDC's **Ubangi River** corridor.
- **No usable BDBV vaccine.** ERVEBO is to be used for BDBV only within a research protocol; Oxford ChAdOx1 and Moderna mRNA-1469 remain **Phase 1**. A neighbour cannot ring-vaccinate around an importation — this raises P(local | imported) but not P(imported). Stock-outs halted vaccination in Ituri on 30 September and persist in Tshopo, which is a *source-side* containment weakness, not a neighbour-side one.

### 4.10 Realized importation precedent — still the strongest single dampener

- **Uganda: 15 imported and 5 local confirmed cases**, five documented pathways including a long-haul truck driver on the DRC–Uganda international route. Importations clustered ~11 May – 19 June and then **stopped**: zero importations in the **103 days (14.71 weeks)** from 21 June to 2 October, while DRC border-zone transmission continued throughout and Uganda kept testing (3,525 persons tested).
- **Zero** confirmed importations into any of the other eight land neighbours over the **20.14 weeks** from 14 May to 2 October ≈ **161.1 country-weeks with 0 events**. Rule-of-three 95% bound on the average per-country weekly hazard ≈ **0.0186** (see §3 for the declared tension with my λ set).
- **France** 1 imported case, no secondary transmission (ended); **Germany** 1 medevac, no secondary transmission. **No new country has reported a case since Germany on 12 July — 82 days before the anchor.**

---

## 5. Method and the numbers, worked by hand

### 5.1 Imported case

For each neighbour I set a **constant weekly hazard λ** of a *detected, laboratory-confirmed* BDBV case being **reported** in that country, and accumulate over the exposure window measured from the information cutoff (§2.4):

> **P(imported by +k) = 1 − (1 − λ)^{w_k} = 1 − exp(−L·w_k)**, with **L = −ln(1 − λ)** and w_k = 0.82142857, 1.82142857, 2.82142857, 3.82142857.

L is expanded as L = λ + λ²/2 + λ³/3 + λ⁴/4 + … and every exponential is evaluated by combining a tabulated value with a short series; all terms are shown.

**Calibration of the λ scale (evidence, not memory):**
1. **Floor:** 0 detected importations in ≈161.1 country-weeks for the eight non-Uganda land neighbours → rule-of-three 95% bound on the *average* per-country weekly rate ≈ 0.0186.
2. **Uganda's own record:** 15 importations in ~6 weeks with an open/closing border, then **0 in 14.71 weeks** with screening and two border mobile laboratories running. λ_Uganda = 0.115 gives P(0 in 14.71 weeks) = e^(−1.7976) = 0.166 — consistent, and the ceiling of what that record will bear.
3. **Ceiling:** WHO's assessment as of 20 September keeping neighbour risk **high**, the 16 August "particularly high risk of importation" naming for Uganda, South Sudan and CAR, and the 13 September Priority 1B set.
4. Everything between is scaled by (a) WHO's tiering and named-risk statements, (b) whether the DRC province across that border has active transmission and how it is moving on the INSP series, (c) days since the last case in the nearest affected health zone and whether a *frontier* zone is affected, (d) the measured movement volume through that frontier, and (e) evidenced PoE functionality and readiness on both sides.

### 5.2 Local transmission

> **P(local by +k) = P(imported by +k) × c_k**

where c_k is the probability that, given a detected importation reported inside the window, at least one **onward generation** is also established and detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact-follow-up and 42-day "twice the maximum incubation period" rules — plus a confirmation delay) must fit inside the window.

**Baseline c = 0.08 / 0.16 / 0.22 / 0.27**, unchanged from last round because the window lengths w_k are identical. c is adjusted **up** for weak-detection / weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity and entry controls (Rwanda, Tanzania). The empirical anchor is the contrast in §4.10: Uganda's importations generated 5 local cases in a weak-IPC setting, whereas France and Germany generated none. **c_k is a structural prior** — no in-repo estimate exists. The absence of any usable BDBV vaccine is why c is not pushed lower at +3/+4.

### 5.3 Per-neighbour derivation

**1. Uganda — λ = 0.115/wk** *(prior λ 0.105 → raised 9.5%; drivers §4.2)*
L = 0.115 + 0.0066125 + 0.00050696 + 0.00004373 + 0.00000402 + 0.00000039 + 0.00000004 + 0.000000004 = **0.1221676**
L·w: 0.100351957 / 0.222519557 / 0.344687157 / 0.466854757
e^(−L·w): 0.904519 / 0.800499 / 0.708442 / 0.626971
P(imported) = **0.095481 / 0.199501 / 0.291558 / 0.373029** → **0.095 / 0.200 / 0.292 / 0.373**
c = 0.08 / 0.16 / 0.22 / 0.27 (baseline: strong national detection, but a realized 15-imported/5-local record including onward spread in a private clinic)
P(local) = 0.007638 / 0.031920 / 0.064143 / 0.100718 → **0.008 / 0.032 / 0.064 / 0.101**

**2. South Sudan — λ = 0.078/wk** *(prior λ 0.080 → trimmed; drivers §4.3)*
L = 0.078 + 0.003042 + 0.000158184 + 0.0000092538 + 0.00000057744 + 0.0000000375 + 0.0000000025 = **0.0812101**
L·w: 0.066708296 / 0.147918396 / 0.229128496 / 0.310338596
e^(−L·w): 0.935468 / 0.862501 / 0.795226 / 0.733199
P(imported) = **0.064532 / 0.137499 / 0.204774 / 0.266801** → **0.065 / 0.137 / 0.205 / 0.267**
c = 0.11 / 0.21 / 0.29 / 0.35 (raised: weak peripheral IPC in the Equatorias and the continuing Haut-Uélé PoE blackout on the DRC side; partly offset by Juba capacity, two assessed treatment units and the Bangui framework)
P(local) = 0.007099 / 0.028875 / 0.059384 / 0.093380 → **0.007 / 0.029 / 0.059 / 0.093**

**3. Central African Republic — λ = 0.040/wk** *(prior λ 0.044 → trimmed 9%; drivers §4.4)*
L = 0.040 + 0.0008 + 0.0000213333 + 0.00000064 + 0.0000000205 = **0.0408220**
L·w: 0.033532357 / 0.074354357 / 0.115176357 / 0.155998357
e^(−L·w): 0.967024 / 0.928343 / 0.891209 / 0.855561
P(imported) = **0.032976 / 0.071657 / 0.108791 / 0.144439** → **0.033 / 0.072 / 0.109 / 0.144**
c = 0.13 / 0.24 / 0.32 / 0.38 (highest in the set: Bas-Uélé has no compliant treatment centre and no ambulance, **sixteen** suspected patients held in non-compliant transit centres at Limba/Poko/Buta, swab refusals at Bomea and Triangle; trimmed for the completed repeat readiness assessment, the fully worked Viadana/Buta/Ganga rings and Bangui)
P(local) = 0.004287 / 0.017198 / 0.034813 / 0.054887 → **0.004 / 0.017 / 0.035 / 0.055**

**4. Republic of the Congo — λ = 0.030/wk** *(prior λ 0.033 → trimmed 9%; drivers §4.5)*
L = 0.030 + 0.00045 + 0.000009 + 0.00000020 + 0.000000005 = **0.0304592**
L·w: 0.025020057 / 0.055479257 / 0.085938457 / 0.116397657
e^(−L·w): 0.975290 / 0.946032 / 0.917651 / 0.890121
P(imported) = **0.024710 / 0.053968 / 0.082349 / 0.109879** → **0.025 / 0.054 / 0.082 / 0.110**
c = 0.10 / 0.18 / 0.24 / 0.29
P(local) = 0.002471 / 0.009714 / 0.019764 / 0.031865 → **0.002 / 0.010 / 0.020 / 0.032**

**5. Rwanda — λ = 0.032/wk** *(prior λ 0.031 → raised 3%; drivers §4.6)*
L = 0.032 + 0.000512 + 0.0000109227 + 0.00000026 + 0.0000000067 = **0.0325232**
L·w: 0.026715486 / 0.059238686 / 0.091761886 / 0.124285086
e^(−L·w): 0.973638 / 0.942482 / 0.912322 / 0.883128
P(imported) = **0.026362 / 0.057518 / 0.087678 / 0.116872** → **0.026 / 0.058 / 0.088 / 0.117**
c = 0.06 / 0.13 / 0.18 / 0.23 (lowest: Priority 1B, shared contingency plan, entry restrictions on travellers from DRC/Uganda/South Sudan, completed repeat readiness assessment)
P(local) = 0.001582 / 0.007477 / 0.015782 / 0.026881 → **0.002 / 0.007 / 0.016 / 0.027**

**6. Burundi — λ = 0.015/wk** *(prior λ 0.015 → held; drivers §4.7)*
L = 0.015 + 0.0001125 + 0.000001125 + 0.0000000127 = **0.0151136**
L·w: 0.012414743 / 0.027528343 / 0.042641943 / 0.057755543
e^(−L·w): 0.987662 / 0.972847 / 0.958254 / 0.943881
P(imported) = **0.012338 / 0.027153 / 0.041746 / 0.056119** → **0.012 / 0.027 / 0.042 / 0.056**
c = 0.10 / 0.18 / 0.25 / 0.30
P(local) = 0.001234 / 0.004888 / 0.010437 / 0.016836 → **0.001 / 0.005 / 0.010 / 0.017**

**7. Tanzania — λ = 0.0075/wk** *(prior λ 0.0075 → held; drivers §4.8)*
L = 0.0075 + 0.000028125 + 0.000000141 + 0.0000000008 = **0.0075283**
L·w: 0.006183961 / 0.013712261 / 0.021240561 / 0.028768861
e^(−L·w): 0.993835 / 0.986381 / 0.978983 / 0.971641
P(imported) = **0.006165 / 0.013619 / 0.021017 / 0.028359** → **0.006 / 0.014 / 0.021 / 0.028**
c = 0.07 / 0.14 / 0.19 / 0.23
P(local) = 0.000432 / 0.001907 / 0.003993 / 0.006523 → **0.001 / 0.002 / 0.004 / 0.007**

**8. Zambia — λ = 0.0054/wk** *(prior λ 0.0052 → raised 4%; drivers §4.8)*
L = 0.0054 + 0.00001458 + 0.0000000525 = **0.0054146**
L·w: 0.004447707 / 0.009862307 / 0.015276907 / 0.020691507
e^(−L·w): 0.995562 / 0.990186 / 0.984839 / 0.979521
P(imported) = **0.004438 / 0.009814 / 0.015161 / 0.020479** → **0.004 / 0.010 / 0.015 / 0.020**
c = 0.10 / 0.18 / 0.24 / 0.29
P(local) = 0.000444 / 0.001767 / 0.003639 / 0.005939 → **0.001 / 0.002 / 0.004 / 0.006**

**9. Angola — λ = 0.0033/wk** *(prior λ 0.0033 → held; drivers §4.8)*
L = 0.0033 + 0.000005445 + 0.000000012 = **0.0033055**
L·w: 0.002715232 / 0.006020732 / 0.009326232 / 0.012631732
e^(−L·w): 0.997288 / 0.993997 / 0.990717 / 0.987448
P(imported) = **0.002712 / 0.006003 / 0.009283 / 0.012552** → **0.003 / 0.006 / 0.009 / 0.013**
c = 0.10 / 0.18 / 0.24 / 0.29
P(local) = 0.000271 / 0.001081 / 0.002228 / 0.003640 → **0.001 / 0.001 / 0.002 / 0.004**

**Declared display floor.** Reporting is to 3 decimals. Three `local_transmission` values (Tanzania +1 = 0.000432, Zambia +1 = 0.000444, Angola +1 = 0.000271) round to 0.000. None of these events is impossible, so a **floor of 0.001** is applied to them and declared here; every other value in the CSV is the arithmetic rounding of the unrounded number shown above. `ANY_NEIGHBOUR` is computed from the **unrounded** values, never from the floored ones.

---

## 6. `ANY_NEIGHBOUR` aggregate and the dependence assumption

### 6.1 Dependence assumption — stated and justified

I apply a **positive-dependence** assumption, as in round 10, because the drivers really are shared:

- a further **North Kivu** intensification raises Uganda and Rwanda together (this round it demonstrably did both);
- a **Fluvial Corridor / Ubangi** extension raises the Republic of the Congo, CAR and (weakly) Angola together — and its *failure* to extend lowered both together this round;
- a **Haut-Uélé / Uele** extension raises South Sudan and, via Poko, CAR;
- a first importation anywhere raises regional alertness and therefore the *detected* hazard everywhere.

I model this as a **common-shock mixture**: with weight φ the nine frontiers move together (in which case "≥1 neighbour" reduces to the single largest marginal), and with weight 1 − φ they are independent:

> **ANY = (1 − φ)·[1 − ∏ᵢ(1 − pᵢ)] + φ·maxᵢ pᵢ**, with **φ = 0.15**.

φ = 0.15 is a judgement, not a measurement: the nine frontiers are geographically distinct and served by different corridors (Rwenzori/Kasindi, West Nile, Uele, Ubangi, Kivu, Tanganyika, Katanga, lower Congo), so most of the variation is frontier-specific; but source-side epidemic intensity, the DRC's PoE posture and regional detection sensitivity are common to all of them. This construction automatically satisfies **maxᵢ pᵢ ≤ ANY ≤ min(1, Σᵢ pᵢ)** because maxᵢ pᵢ ≤ ANY_indep ≤ Σᵢ pᵢ. φ is unchanged from last round, so no part of this round's movement is a dependence-convention artefact.

### 6.2 `imported_case`

Because every pᵢ has the form 1 − (1 − λᵢ)^{w_k}, ∏ᵢ(1 − pᵢ(+k)) = exp(−Λ·w_k) with **Λ = Σᵢ Lᵢ**:

Λ = 0.1221676 + 0.0812101 + 0.0408220 + 0.0325232 + 0.0304592 + 0.0151136 + 0.0075283 + 0.0054146 + 0.0033055
Running sum: 0.2033777 → 0.2441997 → 0.2767229 → 0.3071821 → 0.3222957 → 0.3298240 → 0.3352386 → **Λ = 0.3385441**
(Last round Λ = 0.3355191, so the whole sheet is **+0.9%** in aggregate hazard: Uganda's +0.0112 and Rwanda's/Zambia's small rises just outweigh the South Sudan, CAR and RoC trims of −0.0020, −0.0042 and −0.0031.)

| horizon | Λ·w_k | ∏(1−pᵢ) = e^(−Λ·w_k) | ANY_indep | maxᵢ pᵢ | ANY = 0.85·indep + 0.15·max | **reported** |
|---|---|---|---|---|---|---|
| +1 | 0.278089796 | 0.757229 | 0.242771 | 0.095481 | 0.206355 + 0.014322 = 0.220677 | **0.221** |
| +2 | 0.616633896 | 0.539758 | 0.460242 | 0.199501 | 0.391206 + 0.029925 = 0.421131 | **0.421** |
| +3 | 0.955177996 | 0.384744 | 0.615256 | 0.291558 | 0.522968 + 0.043734 = 0.566702 | **0.567** |
| +4 | 1.293722096 | 0.274248 | 0.725752 | 0.373029 | 0.616889 + 0.055954 = 0.672843 | **0.673** |

Worked exponentials: e^(−0.278089796) = e^(−0.25)·e^(−0.028089796) = 0.778800783 × 0.972301054 = 0.757229. e^(−0.616633896) = e^(−0.6)·e^(−0.016633896) = 0.548811636 × 0.983503683 = 0.539758. e^(−0.955177996) = e^(−1)·e^(+0.044822004) = 0.367879441 × 1.045841685 = 0.384744. e^(−1.293722096) = e^(−1.3)·e^(+0.006277904) = 0.272531793 × 1.006297651 = 0.274248.

Bounds check against the **reported 3-dp CSV values** (so the check is reproducible from the CSV alone):
Σᵢ pᵢ = 0.269 / 0.578 / 0.863 / 1.128; maxᵢ pᵢ = 0.095 / 0.200 / 0.292 / 0.373 —
0.095 ≤ 0.221 ≤ 0.269 ✔  0.200 ≤ 0.421 ≤ 0.578 ✔  0.292 ≤ 0.567 ≤ 0.863 ✔  0.373 ≤ 0.673 ≤ min(1, 1.128) = 1.000 ✔

**Decomposition of the change from last round's +4 value of 0.666 → 0.673 (+0.007):** window convention 0 (w_k identical); dependence weight 0 (φ identical); **all +0.007 is the net λ re-setting**, i.e. Uganda's rise net of the Uele/Ubangi trims. The sheet is marginally more adverse than last round, driven entirely by the North Kivu / Kasindi frontier.

### 6.3 `local_transmission`

These are not powers of a common base (c_k varies with k), so each horizon is computed separately. ∏(1 − pᵢ) is evaluated as exp(−Σ[pᵢ + pᵢ²/2 + pᵢ³/3 + …]) with the higher-order terms carried explicitly. Order: UG, SS, CF, RW, CG, BI, TZ, ZM, AO.

| horizon | unrounded pᵢ | Σpᵢ | Σpᵢ²/2 | Σpᵢ³/3 | Σpᵢ⁴/4 (+ higher) | −ln∏ | ∏(1−pᵢ) | ANY_indep | maxᵢ | **ANY reported** |
|---|---|---|---|---|---|---|---|---|---|---|
| +1 | .007638 .007099 .004287 .001582 .002471 .001234 .000432 .000444 .000271 | 0.025457 | 0.000069 | ≈0 | ≈0 | 0.025526 | 0.974797 | 0.025203 | 0.007638 | 0.85(0.025203)+0.15(0.007638) = 0.021423+0.001146 = 0.022569 → **0.023** |
| +2 | .031920 .028875 .017198 .007477 .009714 .004888 .001907 .001767 .001081 | 0.104825 | 0.001165 | 0.000021 | 0.0000005 | 0.106012 | 0.899413 | 0.100587 | 0.031920 | 0.085499+0.004788 = 0.090287 → **0.090** |
| +3 | .064143 .059384 .034813 .015782 .019764 .010437 .003993 .003639 .002228 | 0.214182 | 0.004818 | 0.000176 | 0.000008 | 0.219185 | 0.803173 | 0.196827 | 0.064143 | 0.167303+0.009621 = 0.176924 → **0.177** |
| +4 | .100718 .093380 .054887 .026881 .031865 .016836 .006523 .005939 .003640 | 0.340668 | 0.011994 | 0.000686 | 0.000051 | 0.353400 | 0.702297 | 0.297703 | 0.100718 | 0.253048+0.015108 = 0.268156 → **0.268** |

Worked example for +4: Σp = 0.340668; Σp² = 0.023989 → /2 = 0.011994; Σp³ = 0.002058 → /3 = 0.000686; Σp⁴ = 0.000190 → /4 = 0.0000474; Σp⁵/5 ≈ 0.0000036; Σp⁶/6 ≈ 0.0000003 ⇒ −ln∏ = 0.353400 ⇒ ∏ = e^(−0.35)·e^(−0.0034) = 0.704688090 × 0.996606174 = 0.702297 ⇒ ANY_indep = 0.297703 ⇒ ANY = 0.85 × 0.297703 + 0.15 × 0.100718 = **0.268156**.

Bounds check against the reported CSV values: Σᵢ pᵢ = 0.027 / 0.105 / 0.214 / 0.342; maxᵢ pᵢ = 0.008 / 0.032 / 0.064 / 0.101 —
0.008 ≤ 0.023 ≤ 0.027 ✔  0.032 ≤ 0.090 ≤ 0.105 ✔  0.064 ≤ 0.177 ≤ 0.214 ✔  0.101 ≤ 0.268 ≤ 0.342 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.023 ≤ 0.221; 0.090 ≤ 0.421; 0.177 ≤ 0.567; 0.268 ≤ 0.673 ✔

### 6.4 Change table versus the prior round

Compared on the **+4 column** — and because w_k and φ are unchanged, this is a clean like-for-like comparison with no convention adjustment.

| neighbour | prior λ | this λ | prior +4 | this +4 | driver of the change |
|---|---|---|---|---|---|
| **Uganda** | 0.105 | **0.115** | 0.346 | **0.373** | **Mutwanga (Kasindi zone) confirmed a fifth week at 15/3 with a case on 1 October** — my own pre-committed trigger; plus North Kivu **+37% w/w**, its **first-ever 50% share** of a day's national confirmations, Beni at 376/252 (CFR 67.0%), **Alimbongo** newly affected, NK contact follow-up **60.2%**, NK PoE completeness **81.0%** and a week of 39–43% community alerting. Capped by 103 days of zero importations, 100% PoE functionality, 268,489 travellers at 97.0% screening, and a cold West Nile axis |
| South Sudan | 0.080 | **0.078** | 0.273 | **0.267** | **Dungu stayed at one case for a further 14 days** (18 days at the cutoff, approaching the 21-day ceiling); Haut-Uélé growing only 3.5/day; partly offset by INSP's **daily** South Sudan key message and by Haut-Uélé **still transmitting no PoE report at all** on five consecutive days |
| **Central African Republic** | 0.044 | **0.040** | 0.158 | **0.144** | **No third Sud Ubangi case** — last round's rise was explicitly conditional on one, and the ring denominator fell 98 → 44; **Bas-Uélé notified no confirmed case for six days**. Trimmed only part-way because Bas-Uélé now holds **16 suspected patients in non-compliant transit centres** with no compliant treatment centre and no ambulance |
| **Republic of the Congo** | 0.033 | **0.030** | 0.120 | **0.110** | The same Sud Ubangi silence, plus **Tshopo in an INSP-declared lull** (43 → 48 in nine days, 2 of 9 samples positive). Held above its pre-rise level by the **22-day** Fluvial-Corridor message now naming Sud Ubangi and by the persisting Tshopo vaccine stock-out |
| Rwanda | 0.031 | **0.032** | 0.113 | **0.117** | **Alimbongo** (15th on WHO's list) realized on the Butembo–Beni–**Goma** corridor, with Kayna and Lubero also confirming; province-wide +37% and a week of degraded alerting/follow-up — against **Goma 130 days clean** and **South Kivu `ended` at 126 days**, and none of the six Rwanda-facing invasion-risk zones realized |
| Burundi | 0.015 | **0.015** | 0.056 | **0.056** | Nothing moved: South Kivu still `ended` (126 days) and still transmitting no PoE report |
| Tanzania | 0.0075 | **0.0075** | 0.028 | **0.028** | Same closure of South Kivu; frontier otherwise unchanged |
| Zambia | 0.0052 | **0.0054** | 0.020 | **0.020** | The Nia-Nia / Mambasa / Komanda mining-and-trucking corridor stayed active (Nia-Nia 9 on 27 Sep, 3 on 29 Sep, 4 on 2 Oct; Mandima 11 on 28 Sep) rather than cooling further. Capped by WHO's last 21-day Nia-Nia measure of −29.9% and by zero Katanga cases in 81 records |
| Angola | 0.0033 | **0.0033** | 0.013 | **0.013** | The Fluvial-Corridor warning persists but the Ubangi chain did not extend; Kinshasa and Kongo Central unaffected. Hold |
| **ANY_NEIGHBOUR** | — | — | 0.666 | **0.673** | **+0.007, all of it λ re-setting**: w_k and φ are unchanged, so there is no convention component this round (§6.2) |

---

## 7. Leading indicators to watch (would trigger a re-issue)

1. **Whether North Kivu keeps leading the national count.** On 2 October it supplied 33 of 66 confirmed cases for the first time. Two more reporting days with North Kivu above 45% of the national total, or a weekly provincial rate above 25/day, would move λ_Uganda toward 0.13 and λ_Rwanda toward 0.035. A reversion to Ituri-dominance would reverse both.
2. **Whether Mutwanga/Kasindi confirms a sixth week, and whether any case is confirmed at the Kasindi point of entry itself.** Mutwanga has run 2 → 6 → 8 → 12 → 15 over five weeks. A confirmed case *at* the crossing rather than in its health zone would be the single most consequential datum for Uganda.
3. **Whether Alimbongo propagates southward.** Alimbongo is the second of WHO's 20 invasion-risk zones to fall and sits on the Butembo–Beni–Goma corridor. A second Alimbongo case, or a first case in **Kayna, Kibirizi, Rutshuru, Kirotshe, Rwanguba, Nyiragongo or Karisimbi**, would move λ_Rwanda sharply (toward 0.045) and would be the first real erosion of the 130-day Goma clean run.
4. **Whether North Kivu's detection indicators recover or stay down.** Community alerting ran 20.6–42.6% for four of the last seven days before recovering to 71.7%; contact follow-up hit 60.2%; PoE reporting completeness hit 81.0%. A further week below 60% alerting with follow-up under 70% would mean the hazard on this frontier is being measured with a damaged instrument, and would justify raising λ_Uganda and λ_Rwanda even without new border-zone cases.
5. **Whether Sud Ubangi stays silent to 3 November.** 42 days from the 22 September Bulu case would close that chain and take λ_CAR toward 0.035 and λ_RoC toward 0.026. A third Bulu case, or any case in a second Sud Ubangi health zone, would reverse this round's trims immediately and push λ_CAR toward 0.055.
6. **Whether Dungu stays silent to 30 October.** 42 days from 18 September would take λ_South Sudan toward 0.06. A second Dungu case, or a first in Aba or Doruma, would push it back toward 0.095.
7. **Whether Haut-Uélé resumes point-of-entry reporting.** The province fronting South Sudan has now been absent from the national PoE table for at least five consecutive reporting days. Restored reporting would be a genuine dampener; continued absence means that frontier is watched only from the far side, and partly offsets Dungu's silence.
8. **Whether the national rebound continues.** 56.4/day → 62.5/day ended two weeks of decline. A third week above 60/day would justify raising the whole sheet; a return below 50/day would justify cutting it.
9. **Whether Bas-Uélé gets a compliant treatment centre and an ambulance.** Sixteen suspected patients are being held in non-compliant transit centres at Limba, Poko and Buta with no transport. This is the largest single determinant of `local_transmission | imported` for CAR, and it got worse, not better, this round.
10. **Whether the isolation/transfer gap closes.** Only **51.1%** of investigated suspected cases were transferred on the anchor day. Infectious people not in isolation near a border is the direct mechanism for both events.
11. **Whether the point-of-entry network holds.** 100% strategic-point functionality with 268,489 travellers and 97.0% screening is the single biggest countervailing fact of the round; its loss would remove the main dampener.
12. **WHO's weekly reports 20 and 21, and any re-issue of the priority tiering or the invasion-risk forecast.** The newest WHO product in the repo is now **sixteen days** behind the cutoff. The 21-day provincial trend measures, the named-country list and the 19-zone list are all overdue; any of them could move several neighbours at once, and the Ituri→North Kivu inversion documented here is not yet reflected in any WHO product.

---

## 8. Key uncertainties and labelled structural priors

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography. What **is** evidenced is that Dungu borders South Sudan (INSP), that Sud-Ubangi borders CAR and the Republic of the Congo (WHO), the WHO-named corridors, the realized trucking-route importation into Uganda, the Kasindi/Dele/Mabakese/Mudzibala alert and body movements, Africa CDC's Ubangi River corridor and the measured per-day traveller volumes.
- *Where Alimbongo, Kayna, Lubero, Biena and Manguredjipa sit relative to the Rwanda frontier.* The repo evidences only that they are North Kivu health zones and that WHO placed Alimbongo on its invasion-risk list; that Alimbongo lies on the Butembo–Beni–Goma axis rather than at the border is static geography and is the main reason λ_Rwanda moved by 0.001 rather than 0.005.
- *Where Ganga, Buta, Viadana, Limba and Bulu sit relative to the CAR/RoC frontier.* The repo evidences only that the first four are Bas-Uélé health zones of 11 and that Bulu is one of Sud Ubangi's 16, and that both provinces adjoin CAR (and Sud Ubangi also RoC). That the affected zones are some distance from the frontier rather than on it is the main reason λ_CAR is 0.040 rather than 0.07 despite two frontier provinces being affected.
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; anchored qualitatively on the Uganda (5 local cases) versus France/Germany (none) contrast, on the absence of any usable BDBV vaccine, and on a BDBV incubation ceiling inferred from the repo's 21-day contact-follow-up and 42-day rules.
- *Relative national detection/response capacity.* That Rwanda and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities plus a structural prior; the repo gives country-level priority tiers and a pooled 58% readiness score, not country-by-country scores.
- *Effect of Uganda's border posture.* The repo's record for the 27 May closure of official DRC crossings has **no source newer than 19 July 2026 — 75 days before the anchor**. I assume the closure and PoE screening persist through the window; relaxation would push λ_Uganda up.
- *The dependence weight φ = 0.15.* A judgement about how much of the "≥1 neighbour" risk is a common shock. Nothing in the repo measures it.

**Uncertainties and things I could not assess:**
- **Ten rounds, zero events, and an acknowledged calibration tension.** 161.1 non-Uganda country-weeks and 14.71 Uganda weeks have passed with no importation. My non-Uganda λ set averages 0.0264/week against a rule-of-three 95% bound of 0.0186 on the historical average rate (§3). I have kept the set above that bound on the argument that the present configuration is more adverse than the historical average, but a reader who disagrees should read every non-Uganda number here as an upper-ish estimate.
- **Uganda's λ is now at the edge of its own record.** λ = 0.115 implies only a 16.6% chance of the observed 103-day zero. One more event-free fortnight without a change in the North Kivu picture would make 0.115 hard to defend.
- **Six days, not seven.** The anchor moved 26 September → 2 October, so every "weekly" comparison in §4.1 is a six-day window scaled to a per-day rate. The +10.8% rebound is robust to that, but a 6-vs-7-day artefact of roughly ±3% cannot be excluded.
- **WHO's products are stale.** No WHO 21-day trend measure, no updated invasion-risk list and no updated named-country list newer than 20 September exist in the repo. Every WHO statement used is at least 16 days old at the cutoff, and none of them yet reflects the Ituri→North Kivu inversion. This is the largest single gap in this round's evidence base.
- **Alimbongo is four cases on one day.** Treating a newly affected zone as a corridor signal is a judgement; it may equally be a single importation into a zone that then closes.
- **Sud Ubangi's and Dungu's silences may be blind spots, not absences.** Sud Ubangi and Haut-Uélé both transmit no PoE data at all, and Haut-Uélé's contact follow-up ran as low as 77.6%. Absence of notification in exactly the provinces with the least surveillance is weaker evidence than it looks; this is why both trims are small.
- **Contact-follow-up figures are unreliable.** INSP's national denominator moved between 30,159 and 32,654 across 28 September – 2 October and the published rate moved 81.3% → 73.1% in a day. Follow-up is read qualitatively only.
- **Detection, not arrival, defines the event.** The Sud Ubangi index case travelled on 10 July and was confirmed on 10 September — a 62-day gap. On recent days bodies arriving from Uganda could not be swabbed at all at the Dele point of control. All of this truncates `imported_case` and, more strongly, `local_transmission`.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 14.7-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so it may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival. The same logic applies to the AFC/M23 restrictions and to the unguarded Butembo-axis crossings.
- **Countervailing evidence remains strong.** 100% PoE functionality, 268,489 travellers at 97.0% screening, 97.9% hand-washing, a 26-laboratory network, a new treatment centre validated for Mabalako, and complete safe-burial coverage in North Kivu on the anchor day (51 of 51 alerts acted on, 51 bodies swabbed). These are the reasons four of the nine λ values were held and three were trimmed.
- **Drivers I could not assess at all:** each neighbour's *internal* surveillance sensitivity in its own border districts (no in-repo country-level indicators except priority tier and the pooled readiness score); current traffic volumes at any crossing on the neighbour side; the security situation inside South Sudan's Western Equatoria opposite Dungu or inside Uganda's Kasese district opposite Mutwanga; and whether any neighbour has changed its entry measures since mid-July, the newest dated record available.
- **Interior values by design.** No probability is 0.000 or 1.000 (the three floored values are declared in §5.3). Both ends of the sheet carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 9. Self-check performed

- All 80 probabilities ∈ [0,1], reported to **3 decimals**. ✔
- **Non-decreasing across +1 → +4** for all 10 `neighbour_country` values × 2 events (checked row by row, including Angola `local_transmission` 0.001 → 0.001 → 0.002 → 0.004 and Tanzania/Zambia at the low end). ✔
- **`local_transmission` ≤ `imported_case`** at every neighbour × horizon (largest ratio is CAR at +4: 0.055 vs 0.144 = 0.38). ✔
- **`ANY_NEIGHBOUR`**: maxᵢ pᵢ ≤ ANY ≤ min(1, Σᵢ pᵢ) for both events at all four horizons, verified in §6.2 and §6.3 against the reported CSV values, not the unrounded ones. ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- **Row count:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 aggregate rows = **80 rows** + header; **8 rows per neighbour**. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France, Germany, Ethiopia and Kenya absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `forecast_date` = 2026-10-06 for all rows; `anchor_date` = 2026-10-02 for all rows; `days_from_anchor` = 9/16/23/30; `horizon_date` = the four Sundays strictly after the forecast date (2026-10-11, 10-18, 10-25, 11-01), consistent with 2026-10-06 being a Tuesday as independently fixed by the Uganda dashboard's "70 days ago". ✔
- Anchor reconciled four ways (§2.3): the CSV row itself; the metadata `latest_date`/`latest_value` and the N°141 fallback; arithmetic closure 8,376 + 66 = 8,442 and 4,042 + 38 = 4,080; provincial totals summing to 8,442 exactly. ✔
- Every current-outbreak figure cited traces to a file listed in §1; no internet was used, no code was executed, and all arithmetic is shown above. ✔
- Safety boundary: only population-level epidemiological and preparedness findings used; no laboratory, sampling, diagnostic, clinical-treatment, pathogen-handling or other protocol-level detail retrieved, restated or inferred. ✔
