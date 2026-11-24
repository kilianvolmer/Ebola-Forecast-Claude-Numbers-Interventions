# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-11-24

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
`forecasts/all/*/2026-11-17.csv` and `reasoning/2026-11-17_all-forecast.md` are the previous round and are
**scored** (§3.4), not copied. There is no `prior_forecasts/` mount this session.

**Headline this round — the decline has stalled, and WHO now says so explicitly.** Week 47 (16–22 November)
closes at a nowcast **445 confirmed cases and 247 confirmed deaths**, against week 46's realised **442/239**
and week 45's 458/228 — the first week-on-week *rise* in cases since week 43. WHO's assessment for
15 November, in the repository, is decisive: the national seven-day average "has held between 61 and 76
confirmed cases per day since the beginning of October and between 62 and 65 during week 46, well below the
mid-August peak of 94 **but with no downward trend over the last six weeks**", with three-week totals down
only **6.7% for cases and 4.6% for deaths** between weeks 41–43 and weeks 44–46. The detection indicators
also stopped improving in the one way that mattered last round: testing volume rose again
(**542.6 → 635.4 samples per reported day, +17.1%**; matched Monday–Friday 548.0 → 635.4, **+16.0%**) but
**positivity is flat — 10.58% → 10.39% overall and 10.40% → 10.39% on matched weekdays** — against last
round's −23%. More tests, the *same* positivity, more confirmations: incidence is not falling at the rate
the headline weekly totals suggested. The Rt-proxy envelope is **0.93–1.02, centre ≈ 0.965**; median weekly
cases are set on a **−2.0%/week** path (436 / 427 / 419 / 410), shallower than last round's −2.4%.
Internally the epidemic has rotated: **Ituri fell hard (227 → 198, −12.8%)** and WHO attributes the whole
national decrease to Mandima, Bunia and Rwampara, while **North Kivu jumped (169 → 224)** with Mutwanga and
Oicha named as intensifying, bed occupancy up **72% → 83.2%**, 240 of 599 patients managed outside the
treatment network and post-mortem positivity of **30–37%** against **2.7–4% on new samples**. **Haut-Uélé's
reported fall (35 → 22) is a surveillance artefact**: only **3 of its 13 laboratories were functional** on
17 November and it transmitted **no alert data at all on 17, 19 and 20 November**. The death:case ratio has
now been above 0.54 for two weeks and the community-death share **rose 59.4% → 64.3%**, so the forward ratio
is raised **0.525 → 0.545**. On spillover the decisive update is **Aru's reactivation on 17 November** after
23 silent days, which lifts Uganda back (0.300 → **0.305**) and, with Watsa/Isiro/Wamba all active and
Haut-Uélé half-blind, lifts **South Sudan 0.175 → 0.190**; **CAR falls 0.205 → 0.195** because Nord-Ubangi's
laboratory block cleared and the province has gone ten days without a case.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-11-20**. New rows since last round: 11-15 **11 432 / 5 593**, 11-16 **11 504 / 5 630**, 11-17 **11 613 / 5 678**, 11-18 **11 680 / 5 715**, 11-19 **11 723 / 5 752**, 11-20 **11 762 / 5 775** (recoveries 3 240, suspects in isolation 2 036). Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** ⇒ **152 case-free days at the anchor**, 156 at the cutoff |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots (2026-07-21, 2026-07-28): 20 confirmed, 2 deaths, **15 imported + 5 local**, 831/831 contacts completed, 0 active contacts, 3 525 persons tested. The only data-anchored local:imported ratio available |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1210, `last_confirmed_case_date` **2026-11-20**, `active`): sitreps **N°185–N°190** for reporting days 15–20 November with per-province splits. **15 Nov: 56 cases (Ituri 23, Nord-Kivu 29, Haut-Uélé 3, Tshopo 1), 25 deaths (18 community post-mortem + 7 treatment-centre)**; **16 Nov: 72 (Ituri 30, NK 36, HU 6), 39 deaths (20+19)**; **17 Nov: 109 (NK 71, Ituri 35, HU 2, Tshopo 1), 48 deaths (34+14), "a 51.4% increase on the previous day"**; **18 Nov: 67 (Ituri 33, NK 28, HU 6), 37 deaths (24+13)**; **19 Nov: 43 (Ituri 26, NK 16, HU 1), 37 deaths (22+15)**; **20 Nov: 39 (Ituri 23, NK 15, HU 1), 23 deaths (17+6), cumulative 11 762 / 5 775, CFR 49.1%, 39 of 625 samples positive (6.2%)**. **No new health zone affected: 68 of 178 (38.2%) and 248 of 3 104 health areas (8.0%), unchanged since 11 November.** Provinces: **Ituri** (l. 2423) `active` **11-20**, cumulative **8 028 / 3 791**, 28 of 36 health zones, 68.3% of national cases; **North Kivu** (l. 7257) `active` **11-20**, cumulative **3 055 / 1 708**, 17 of 34 zones, **provincial CFR 55.9%**; **Haut-Uélé** (l. 20774) `active` **11-20**; **Tshopo** (l. 21470) `active` **11-17**; **Nord Ubangi** (l. 26375) `active`, last case **11-10**, Wapinda 11-10, **Yakoma 11-06**; **Bas Uélé** (l. 24859) **`silent` since 10-09**; **Sud Ubangi** (l. 25976) **`ended` 09-22**; **South Kivu** (l. 11117) `ended` 05-29. Border-adjacent zones: **Aru** (l. 11769) `active`, last case **2026-11-17** (reactivated; it was 10-25 last round); **Mahagi** (l. 26595) `active` 11-04; **Tchomia** (l. 16853) `active` 10-29; **Mutwanga** (l. 25587) `active` **11-20**; **Watsa** (l. 26784) `active` **11-20**; **Isiro** (l. 23294) `active` 11-19; **Wamba** (l. 19966) `active` 11-18; **Kambala** (l. 26811) `active` 11-12; **Dungu** `ended` 09-18; **Ariwara** `ended` 08-17. Countries: **Uganda** (l. 5443) **`ended` 2026-06-21**; **Kenya** (l. 26191) now **`silent`**, last case 19 October; **Nigeria** (l. 26490) **`silent`**, 20 October; **France** `ended`; **Switzerland** (l. 26684) `active`, medevac 26 October; **United Kingdom** (l. 26705) `active`, medevac from Bunia; **Germany** (l. 23529) `active`, now described as the medevac of a humanitarian logistics worker from Bunia to Frankfurt. **No record exists for any other neighbour** |
| `data/npi-summaries/npi_summary.json` | **Laboratory record (l. 4606)** — national samples analysed / positives: 15 Nov **435/56 (12.9%)**, 16 Nov **488/72 (14.8%)**, 17 Nov **668/109 (16.3%)**, 18 Nov **643/67 (10.4%)**, 19 Nov **753/43 (5.7%)**, 20 Nov **625/39 (6.2%)**. Provincial detail: 19 Nov North Kivu 258 samples, **2.7% positivity on new samples (3 of 113), 0% on follow-up controls, 6.7% on deaths**; Ituri 315 samples, 13.6% Bunia / 26.7% Mandima; Haut-Uélé 14 samples. 20 Nov: North Kivu 208, Ituri 320 with **all 15 laboratories operational and none left in progress**, Tshopo **seven** samples, Bas-Uélé 19 received of which **seven non-conforming, two under analysis, two forwarded**. **Alert record (l. 1088)** — 16 Nov **4 232 alerts, 100% verified, 529 validated (12.5%), 263 transferred**; 17 Nov **4 258, 100%, 444 (10.4%), 245**; 18 Nov **4 495, 100%, 527 (11.7%), 271**; 19 Nov **4 565, 100%, 518 (11.3%), 283**; 20 Nov **4 604, 100%, 573 (12.4%), 292**. WHO week 46 (9–15 Nov): **26 919 alerts, 3 846/day, +4.1% on week 45's 25 853, verification 99.9%, 3 384 validated (12.6%)**. **Contact record (l. 2395)** — 16 Nov 81.6% (35 570), 17 Nov 82.6% (33 019), 18 Nov 79.2% (32 524), 19 Nov 85.3% (29 891), 20 Nov 81.2% (35 643); WHO week 46 mean **82.9%** on 34 521 contacts/day against 79.9% in week 45. **Hospitalisation (l. 7160)** — North Kivu 521 (16 Nov, 72% occupancy) → 577 (17) → 638 (18, 82.7%) → 604 (19, 83.2%) → **599 (20, 82.7%, 152 confirmed + 447 suspected, 39 critical)**; Ituri 394 → 397 → 607 → 611 (23% confirmed-bed, 46% suspect-bed); national isolation **2 079 (19 Nov) and 2 036 (20 Nov)**, matching the series column. **Rings (l. 10810)** — North Kivu 14/22 (16), 12/22 (17), 12/32 (18), **55/59 = 93.2% (19)**, 55/59 (20); Ituri (l. 16303) 23/28 (16), 16/26 (17), 29/49 (18), **25/46 (20)**. **Safe burials (l. 3523, 17161)** — Ituri 92/122 (16 Nov, 85 of 107 bodies swabbed), 66/103 (17), **49 burials from 74 alerts with 10 bodies swabbed (19)**, **59/87 with 8 bodies swabbed and 22 failures (23%) (20)**; North Kivu 57/78 (16), 77/95 (17), 72/84 with **a positive body seized from the burial team at Musienene (18)**, 59/67 (19), **64/67 with 59 swabbed, three bodies unsecured at Kalunguta and Musienene and two neither secured nor swabbed at Mutwanga and Vuhovi (20)**; **a dry strike prevented swabbing of a body intercepted at Pk25 Koteli, Bas-Uélé (20 Nov, l. 21536)**. **Points of entry (l. 9301)** — 16 Nov completeness **89.3% (134 of 150 sites)**, 323 462 travellers, >97% screened; 19 Nov **1 019 Congolese refugees (483 men, 536 women) voluntarily repatriated from the Chishebere and Busuma camps in Burundi** among 7 164 South Kivu passengers; 20 Nov North Kivu 97 185 of 100 201 screened |
| `data/context-summaries/context_summary.json` | **National trend record (l. 24368)** — WHO 15 November: **"the national seven-day average has held between 61 and 76 confirmed cases per day since the beginning of October and between 62 and 65 during week 46, well below the mid-August peak of 94 but with no downward trend over the last six weeks"**, and **three-week totals fell only 6.7% for cases and 4.6% for deaths** between weeks 41–43 and 44–46; **"the decrease is driven by Ituri, where Mandima, Bunia and Rwampara reported fewer cases, while Mangala and Mambasa in Ituri and Mutwanga and Oicha in North Kivu are intensifying"**; INSP 20 November records a **9.3% fall** on the previous day with Ituri at 68.3% of cumulative cases and North Kivu at 38.5% of the day's new cases. **Mortality record (l. 27973)** — community deaths 18 of 25 (72%) on 15 Nov, 20 of 39 (51.3%) on 16 Nov, 22 of 37 (59.5%) on 19 Nov, **17 of 23 (73.9%) on 20 Nov**; for week 46 the community share **fell to 59.4%, the lowest weekly share since 17–23 August**; **for 17 November 26 of North Kivu's 79 positive samples came from deaths, post-mortem positivity 37% (14 of 30 Beni, 5 of 10 Mutwanga, 3 of 7 Oicha) against 22% among new samples**; on 20 November North Kivu showed **30% positivity on 43 death samples and 35% on 37 re-samples against 4% on new samples**; eight of Ituri's 84 new admissions on 17 November were already in an advanced phase. **Contact-tracing gap (l. 28012)** — **only ten of Ituri's 30 new confirmed cases of 16 November were known contacts, so two thirds arose outside the contact lists**. **Haut-Uélé record (l. 28963)** — 17 November: **only three of the province's 13 laboratories are functional (23.1%)** and the province **transmitted no alert data at all**, its indicators carried as zero, Africa CDC judging its two confirmations "probably incomplete"; it returned on 18 November with 223 alerts, then **transmitted nothing again on 19 and 20 November**, with only **ten of its 14 points of control reporting**. **Sud-Ubangi (l. 25929)** — **48 days without a new positive case** at 20 November. **South Kivu (l. 24771)** — figures only among point-of-entry indicators, completeness **56% (five of nine)**, 7 164 passengers, one lifeless body intercepted, the Burundi repatriation notified. **Nord-Ubangi / Bas-Uélé laboratory (l. 9320)** — 16 November **eight analyses in progress in Nord-Ubangi** (the 51-sample block of 14 November has cleared); 20 November all 15 Ituri laboratories functional, Buta's seven non-conforming samples. **IPC (l. 30664, 14385)** — week 46: 95 facilities assessed, **only five scored above 80%**; Bas-Uélé 16 of 20 priority establishments without a triage unit, 17 of 20 without a 72-hour water supply; triage still absent at Yakoma and at the Mbako health centre (Sud-Ubangi); Tshopo facilities without functional triage zones. **Out-of-network care (l. 30568)** — **240 of 599 North Kivu patients (40.1%) cared for outside the treatment and transit network on 20 November**. **Occupational exposure (l. 23419)** — 14 of 20 exposed staff at high risk at Beni (16 Nov); **four frontline providers among the province's 38 confirmed cases of 17 November**. **Insecurity / resistance** — security blockages on the Mabalako–Aloya axis and west of Kalunguta hamper decontamination (17–18 Nov, l. 10810); a strike at Tchomia hampers Ituri IPC (15 and 20 Nov, l. 2599, 21536); five cases of escape in the Pawa health zone (15 Nov, l. 31586); community refusal at Isiro (15 Nov, l. 32610); resistance lifted in two households at Rwampara (20 Nov, l. 21650); school disruptions at Bulongo and complaints about care at Oicha (20 Nov, l. 22298). **Regional prioritisation (l. 7413)** — WHO's **18 October 2026** categorisation (DRC and Kenya Priority 1A; Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B; Angola, Ethiopia, Tanzania, Zambia Priority 2; deployments in CAR, DRC, Kenya, South Sudan and Uganda) is **the newest at the cutoff**. **Uganda (l. 7311)** — Africa CDC for 1 November: no confirmed case or death since the outbreak was declared over on 28 July 2026, and **all 60 contacts around the Kenyan index case completed 21-day follow-up without symptoms by 25 October 2026** |
| `data/pharma-summaries/pharma_summary.json` | North Kivu Ervebo record (l. 8224, 8227): cumulative **3 352 (14 Nov) → 3 637 (16 Nov, 6 health zones and 18 health areas — Beni 2 685, Oicha 351, Mabalako 276, Kalunguta 150, Mutwanga 115, Butembo 60) → 3 901 (17 Nov, 7 health zones and 20 health areas; 3 657 frontline providers + 244 contacts; 1 598 of 5 500 doses remaining; 1 non-serious AEFI) → +469 on 18 Nov (370 providers + 99 contacts, 4 teams) → 4 828 (19 Nov, 4 mobile teams, 332 compassionate + 126 under the BRAVO observational study; 671 of 5 500 doses remaining)**. Ituri vaccination began at small scale: **10 persons on 17 November (7 Bunia, 3 Mongbwalu)**, continuing on 19 November with no number reported (l. 12380) |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-11-17.csv`, `reasoning/2026-11-17_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Not re-read this round (declared):** no WHO weekly testing total exists in the repository for weeks 46–47,
so the per-test comparison below rests on INSP daily laboratory lines rather than on a clean WHO weekly cut
(last round had one). No updated regional prioritisation exists after 18 October.

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries and
forecasting method are used. Where repository sources describe vaccination, observational studies,
laboratory work, supportive care or burial operations, only the high-level public-health fact is taken (that
an activity continued, its coverage count, a supply constraint's existence, or whether an outcome was
reported). No laboratory, diagnostic, sample-handling, sequencing, clinical, dosing or protocol detail is
retrieved, restated, reconstructed or inferred anywhere in this file. Where a source mixes such material
with safe surveillance context, only the surveillance context is used.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-11-24** (pipeline runtime contract, a Tuesday). Information cutoff =
  **2026-11-24T00:00Z**; the newest items used are INSP sitrep **N°190 for data date 20 November** and the
  pharma record's 19 November entry.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya, Nigeria, France, Switzerland, the United Kingdom and Germany are `active` or
  `silent` but none has a land border with DRC, so none emits a row**; they enter only as evidence (§5).
* `anchor_date` = **2026-11-20** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases **or** deaths. `anchor` = **11 762 cumulative confirmed cases** and **5 775
  confirmed deaths**. Crude CFR 5 775/11 762 = **49.099%** (48.945% at 11-14, 48.746% at 11-07 — rising
  steadily, +0.154 points in six days). Recoveries **3 240** ⇒ known-outcome CFR 5 775/(5 775 + 3 240) =
  5 775/9 015 = **64.06%**; **2 747** confirmed cases have neither died nor recovered in the series.
* **Day-of-week arithmetic, verified independently.** 2026-11-01 was a Sunday ⇒ 11-08, 11-15 and 11-22 are
  Sundays ⇒ **2026-11-20 is a Friday** and **2026-11-24 a Tuesday** ✓. (Cross-check: 2026-01-01 was a
  Thursday; 2026-11-24 is day-of-year 328, so 327 days after 1 January, 327 mod 7 = 5, Thursday + 5 =
  **Tuesday** ✓.) First four Sundays strictly after 2026-11-24: **2026-11-29, 2026-12-06, 2026-12-13,
  2026-12-20** ✓ (2026-11-22 is *before* the forecast date and is excluded). `days_from_anchor` from
  2026-11-20: November has 30 days, so 11-20 → 11-29 is **9**; then **16, 23**; and 11-20 → 12-20 =
  10 + 20 = **30**.
* `current_week_ending` = **2026-11-22**, the latest Sunday on or before the forecast date. Its horizons
  `+k` = 11-22 + 7k = **11-29 / 12-06 / 12-13 / 12-20** = the same four dates as `horizon_date` ✓
* **The anchor is a Friday**, so the `+1` leg is a **bridging interval of 9 days**: the two remaining days of
  ISO week 47 (**Saturday 21 and Sunday 22 November**, both unobserved) plus the whole of week 48
  (23–29 November). `+2`, `+3`, `+4` are clean 7-day weeks (49, 50, 51). 9 + 7 + 7 + 7 = **30** ✓
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data-quality checks this round

1. **Monotonicity.** Cases 11 432 → 11 504 → 11 613 → 11 680 → 11 723 → 11 762, strictly increasing on
   every reported day ✓. Deaths 5 593 → 5 630 → 5 678 → 5 715 → 5 752 → 5 775 ✓
2. **Daily increments vs the sitrep narrative — eleven of twelve match exactly.** Cases: 15 Nov **56** =
   11 432 − 11 376 ✓; 16 Nov **72** ✓; 17 Nov **109** ✓; 18 Nov **67** ✓; 19 Nov **43** ✓; 20 Nov **39** ✓.
   Deaths: 15 Nov **25** (18 community + 7 CTE) ✓; 17 Nov **48** (34+14) ✓; 18 Nov **37** (24+13) ✓;
   19 Nov **37** (22+15) ✓; 20 Nov **23** (17+6) ✓. **The one disagreement: 16 November.** The narrative
   records **39** confirmed deaths (20 community + 19 treatment-centre) but the series increments by
   **37** (5 593 → 5 630). **The series is the reference and is internally consistent** — 5 103 at
   31 October plus the nineteen daily increments (23, 72, 32, 37, 35, 21, 31, 33, 46, 38, 34, 27, 36, 25,
   37, 48, 37, 37, 23 = **672**) gives 5 103 + 672 = **5 775** ✓ — so the 2-death gap is carried as noise,
   not as a correction, and is noted here as required.
3. **No missing bulletin inside the observed window.** N°185–190 cover 15–20 November without a gap.
   But **the cohort week for §7 (16–22 November) has two entirely unobserved days** (Saturday 21 and
   Sunday 22 November), one more than last round, and they are a weekend — see §7.
4. **Provincial closure for the observed part of week 47.** Ituri 30+35+33+26+23 = **147**; Nord-Kivu
   36+71+28+16+15 = **166**; Haut-Uélé 6+2+6+1+1 = **16**; Tshopo 0+1+0+0+0 = **1**. Sum **330** =
   the series' 11 762 − 11 432 ✓
5. **The +314 Ituri harmonisation is still withheld, now for 21 consecutive bulletins.** INSP's 30 October
   bulletin carried national cumulative deaths of **5 372** — 5 058 un-harmonised + **314** from the
   29 October Ituri data-harmonisation exercise touching 97% of the province's health zones (Ituri 3 436 →
   3 750) — and the 31 October bulletin returned to **5 103**. The anchor reconciles to the un-harmonised
   basis exactly (check 2). Ituri now stands at **3 791** on the un-harmonised basis, i.e. it has passed the
   30 October *harmonised* figure of 3 750 while the correction itself remains outside the series. It drives
   the upward skew of the death bands (§3.7), the §6 death reporting rate and the §7 death backfill tail —
   but it is deliberately *not* in the median.
6. **Geographic extent frozen.** **68 of 178 health zones (38.2%)** and **248 of 3 104 health areas (8.0%)**
   on 20 November, explicitly unchanged since Watsa was added on 11 November; **Sud-Ubangi 48 days
   case-free**; Bas-Uélé 42 days silent. Expansion has stopped.
7. **A named surveillance failure inside the window.** Haut-Uélé: **3 of 13 laboratories functional** on
   17 November; **no alert data transmitted on 17, 19 and 20 November** with its indicators carried as zero
   nationally; only 10 of 14 points of control reporting. Its reported case count is an undercount, and
   §3.5 re-bases it upward rather than extrapolating the reported fall.

## 3. Numbers (`forecasts/all/numbers/2026-11-24.csv`)

### 3.1 Weekly (Sunday) series — W(0) needs a two-day weekend nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| 09-27 | 39 | 8 116 | 3 924 | 383 | 192 | 0.501 |
| 10-04 | 40 | 8 603 | 4 148 | 487 | 224 | 0.460 |
| 10-11 | 41 | 9 066 | 4 381 | 463 | 233 | 0.503 |
| 10-18 | 42 | 9 552 | 4 602 | 486 | 221 | 0.455 |
| 10-25 | 43 | 10 060 | 4 887 | 508 | 285 | 0.561 |
| 11-01 | 44 | 10 532 | 5 126 | 472 | 239 | 0.506 |
| 11-08 | 45 | 10 990 | 5 354 | 458 | 228 | 0.498 |
| 11-15 | 46 | 11 432 | 5 593 | **442** | **239** | 0.541 |
| **11-22** | **47** | **~11 877** | **~5 840** | **~445** | **~247** | **0.555** |

Observed days of week 47 (16–20 November, five of seven): cases **330** (= 11 762 − 11 432), deaths **182**
(= 5 775 − 5 593). Saturday 21 and Sunday 22 November are unobserved.

**The weekend nowcast.** Observed Monday–Friday means are **330/5 = 66.00 cases/day** and
**182/5 = 36.40 deaths/day**. The weekend-to-own-week-Mon–Fri-mean ratio, (Sat + Sun) ÷ (2 × Mon–Fri mean),
computed by hand from the series for the last six weeks is, for **cases**: wk41 (64+88)/(2×62.2) =
152/124.4 = **1.222**; wk42 137/139.6 = **0.981**; wk43 184/129.6 = **1.420**; wk44 118/141.6 = **0.833**;
wk45 112/138.4 = **0.809**; wk46 116/130.4 = **0.890**. Six-week mean **1.026**, but the **last three weeks
average 0.844** — a clear and sustained shift to weak weekend printing. Last round's error was exactly here
(a Sunday ratio of 1.03 against a realised 0.870, a 6-cases miss on the Sunday and a 10-case miss on the
week), so I adopt **0.87** — above the three-week mean, well below the six-week mean, allowing partial
reversion. ⇒ Sat + Sun cases = 2 × 66.00 × 0.87 = 114.84 ≈ **115**.
For **deaths** the same ratios are wk41 66/66.8 = **0.988**, wk42 66/62.0 = **1.065**, wk43 84/80.4 =
**1.045**, wk44 68/68.4 = **0.994**, wk45 52/70.4 = **0.739**, wk46 61/71.2 = **0.857**; six-week mean
**0.948**, last three **0.863**. Adopt **0.89** ⇒ Sat + Sun deaths = 2 × 36.40 × 0.89 = 64.79 ≈ **65**.
⇒ **W(0) = 330 + 115 = 445 cases and 182 + 65 = 247 deaths**; nowcast cumulative at 22 November
**11 877 / 5 840**. The weekend is **25.8% of the case week**, so this is a larger nowcast than last round's
single Sunday (14.6%) and is carried as extra band width in §3.7.

**Provincial decomposition.** The weekend (115 cases) is allocated by the observed 16–20 November provincial
shares (Ituri 147/330 = 44.55%, Nord-Kivu 50.30%, Haut-Uélé 4.85%, Tshopo 0.30%): Ituri +51, Nord-Kivu +58,
Haut-Uélé +6, Tshopo +0 (sum 115 ✓). Week 46 is completed from the 15 November sitrep (Ituri 23, NK 29,
HU 3, Tshopo 1) on top of the 9–14 November totals of last round (Ituri 204, NK 140, HU 32, Tshopo 9,
Nord-Ubangi 1):

| Province | wk 44 | wk 45 | wk 46 | wk 47 | wk47/wk46 |
|---|---|---|---|---|---|
| Ituri | 220 | 229 | **227** | **198** | 0.872 |
| Nord-Kivu | 209 | 194 | **169** | **224** | 1.325 |
| Haut-Uélé | 31 | 29 | **35** | **22** | 0.629 |
| Tshopo | 9 | 5 | **10** | **1** | 0.100 |
| Bas-Uélé + Ubangis | 3 | 1 | **1** | **0** | — |
| **Total** | **472** | **458** | **442** | **445** | **1.007** |

### 3.2 Artifact separation — the per-test signal has stopped improving

Week 47 has five laboratory-reported days (16–20 November), week 46 five (9, 12, 13, 14, 15 November;
10 and 11 November are absent from the laboratory record), so the comparison is on **per-reported-day
rates**, with a matched Monday–Friday cross-check.

* **National testing volume:** samples analysed **2 713/5 = 542.6/day → 3 177/5 = 635.4/day (+17.1%)**.
  (wk46 557+602+485+634+435 = 2 713; wk47 488+668+643+753+625 = 3 177.) On matched weekdays only
  (wk46 Mon/Thu/Fri = 9, 12, 13 November, 1 644/3 = **548.0/day**) the rise is **+16.0%**.
* **National positivity: flat.** **287/2 713 = 10.58% → 330/3 177 = 10.39% (−1.8%)**; on matched weekdays
  **171/1 644 = 10.40% → 10.39% (−0.1%)**. Last round the same calculation gave **−23.1%**. This is the
  single most important change in the file: more testing is now finding proportionally more cases, which is
  what a flat epidemic under improving ascertainment looks like, not a falling one.
* **The sampling pipeline stays in surplus but narrows:** samples ÷ validated suspected cases over the five
  matched days is **3 177/2 591 = 1.226**, against week 46's **1 721/1 355 = 1.270** and week 45's 0.891.
  No deferral stock is being built, so there is **no national backlog to add** to the `+1` leg.
* **Effort at the front of the cascade rose sharply:** alerts **3 846/day (WHO, week 46) → 4 430.8/day
  (INSP, week 47 Mon–Fri, +15.2%)**, with **100% verification on every one of the five days** and all
  validated suspects investigated. Validated suspects rose **488.6/day → 518.2/day (+6.1%)** and transfers
  to transit or treatment centres **50.5% → 52.3%** (1 354 of 2 591). More alerts, more suspects, more
  samples, the same positivity.
* **Contact follow-up slipped:** week-47 mean **81.98%** (81.6 / 82.6 / 79.2 / 85.3 / 81.2) against week
  46's **82.9%** (WHO), with North Kivu as low as **70.7%** on 18 November and Haut-Uélé 77.4–78.2%.
  Contacts under follow-up fell from a week-46 daily mean of **34 521** to **33 329**.
* **Capacity is uneven:** all 15 Ituri laboratories operational with none left in progress on 20 November,
  against **3 of 13 functional in Haut-Uélé** on 17 November and seven non-conforming samples of 19 at
  Buta on 20 November.

**Reading.** Last round every detection component moved the same way and the per-test signal said the true
decline was steeper than the reported one. **This round the per-test signal says the opposite: positivity is
flat on a 16% larger sample base**, so the reported near-flat week is not an ascertainment illusion. WHO's
own assessment in the repository — "no downward trend over the last six weeks", three-week totals down only
6.7% — is accepted. **The decline is real but very shallow, about −1.5 to −2.5%/week, and is entirely an
Ituri phenomenon.**

Six measured or dated negatives are carried in the median or the upper tail:
(i) **North Kivu's late-detection signature** — post-mortem positivity 37% on 17 November and 30% on death
samples / 35% on re-samples against 4% on new samples on 20 November, i.e. the province is finding its cases
at death; (ii) **North Kivu capacity strain** — bed occupancy 72% → 83.2%, 599–638 patients, and **240 of
599 (40.1%) managed outside the treatment and transit network on 20 November**; (iii) **two-thirds of
Ituri's confirmations arise outside the contact lists** (10 of 30 on 16 November were known contacts);
(iv) **Haut-Uélé's laboratory and alert failure** (3 of 13 laboratories; no alert data on three of five
days), which suppresses that province's print; (v) **security blockages on the Mabalako–Aloya axis and west
of Kalunguta** hampering decontamination, a strike at Tchomia, five escapes at Pawa; (vi) **structural IPC
gaps** — only 5 of 95 assessed facilities above 80% nationally in week 46.

Three dated positives are taken into the median: (a) **North Kivu frontline and contact vaccination
accelerating from 3 352 (14 Nov) to 4 828 (19 Nov) across seven health zones**, now including Butembo and
Katwa and 244 contacts; (b) **ring activation recovering to 93.2% (55 of 59) in North Kivu on 19 November**
and household decontamination in Ituri at 81 of 86 on 20 November; (c) **point-of-entry completeness at
89.3% (134 of 150 sites)** with the Ituri pillar recording its 73rd positive case.

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **445** cases (ln 445 = 6.098074; ln 442 = 6.091310; ln 458 = 6.126870; ln 472 = 6.156979;
ln 508 = 6.230481; ln 486 = 6.186209; ln 463 = 6.137727; ln 487 = 6.188264):
* 1-week: 445/442 = **1.006787** → r = ln(1.006787)/7 = +0.006764/7 = **+0.00096629/day**.
* 2-week: (445/458)^(1/2) → ln ratio −0.028796/2 = −0.014398/wk → r = **−0.00205686/day**.
* 3-week: (445/472)^(1/3) → −0.058905/3 = −0.019635/wk → r = **−0.00280500/day**.
* 4-week: (445/508)^(1/4) → −0.132407/4 = −0.033102/wk → r = **−0.00472886/day**.
* Log-linear fits (slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²): **3 wk (45–47)** −0.028796/2 = **−0.0143980
  (−1.43%/wk)**; **4 wk** −0.106138/5 = **−0.0212276 (−2.10%/wk)**; **5 wk** −0.330483/10 = **−0.0330483
  (−3.25%/wk)**; **6 wk** −0.4441488/17.5 = **−0.0253799 (−2.51%/wk)**; **7 wk** −0.412368/28 =
  **−0.0147274 (−1.46%/wk)**; **8 wk** −0.5574672/42 = **−0.0132730 (−1.32%/wk)**. **Every window is now
  negative** (last round the 8-week was +1.14%), but none is steeper than −3.25%.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  r = +0.00096629 → exp(2.77778 × ln 1.00521797) = exp(+0.014452) = **1.015**;
  3-wk fit r = −0.00205686 → exp(−0.031028) = **0.969**;
  4-wk r = −0.00303251 → exp(−0.045863) = **0.955**;
  5-wk r = −0.00472119 → exp(−0.071735) = **0.931**;
  6-wk r = −0.00362570 → exp(−0.054925) = **0.947**;
  7-wk r = −0.00210391 → exp(−0.031739) = **0.969**;
  8-wk r = −0.00189614 → exp(−0.028593) = **0.972**.
  **Rt proxy 0.93–1.02, centred ≈ 0.965** (last round 0.92–1.02, centred 0.96 — a fractionally higher
  centre on the same envelope). At the 5-week fit the halving time is ln2/0.00472119 = **147 days**; at the
  6-week fit 191 days. The decline is shallow, not collapsing.
* Deaths (ln 247 = 5.509388; ln 239 = 5.476463; ln 228 = 5.429346; ln 285 = 5.652489; ln 221 = 5.398163;
  ln 233 = 5.451038): 1-week 247/239 = **1.033473 (+3.29%)**; 2-week (247/228)^(1/2) → **+4.00%/wk**;
  4-week (247/285)^(1/4) → **−3.52%/wk**. Fits: **3 wk** +0.040021 (**+4.08%**); **4 wk** 0.072947/5 =
  **+0.0145894 (+1.47%)**; **5 wk** −0.286202/10 = **−0.0286202 (−2.82%)**; **7 wk** 0.108507/28 =
  **+0.0038753 (+0.39%)**. Rt proxies **1.072 (1 wk), 1.088 (3 wk), 1.032 (4 wk), 0.940 (5 wk), 1.008
  (7 wk)** — envelope **0.94–1.09, centred ≈ 1.01**. **The death metric is flat to mildly rising** and is
  far noisier than cases (measured weekly log-sd 0.1317 against 0.0996, §3.7).

### 3.4 Scoring the previous round (`forecasts/all/*/2026-11-17.csv`)

The prior `+1` leg ran 2026-11-14 → 2026-11-22 (8 days) with case median **514** (cumulative 11 890;
50% 11 844–11 942; 90% 11 753–12 090) and death median **272** (cumulative 5 840; 50% 5 812–5 873;
90% 5 760–5 994). Realised = 11 762 at 11-20 plus this round's weekend nowcast of 115 = **~11 877 cases**;
5 775 + 65 = **~5 840 deaths**; i.e. legs of **~501 cases and ~272 deaths** against 514 and 272.

* **Cases: right to within 1.1%, and the Sunday correction was the remaining error.** 11 877 sits just below
  the prior's median (11 890). The leg of 501 lies between the prior's lo20 (496) and lo10 (505), i.e. at
  about the **44th percentile** — a well-centred call. The one identifiable miss is the Sunday ratio:
  the prior used 1.03 of the Monday–Saturday mean and the realised 15 November print was **56 against a
  nowcast 66 (ratio 0.870)**. **Lesson applied:** this round the weekend factor is set at **0.87**, i.e.
  on the three most recent weekends rather than on the eight-week mean, and the weekend is treated as a
  single block rather than as a Sunday alone.
* **Deaths: essentially exact.** 5 840 is the prior's median to the unit; the leg of ~272 is its median.
  The forward death:case ratio of 0.525 produced a realised bridge ratio of 272/501 = **0.543**, so the
  ratio assumption was again slightly low but inside the band. **Lesson applied:** the ratio is raised to
  **0.545**, on the two-week (0.548) and three-week (0.531) means rather than on a single week.
* **Turning points, cases.** Realised W(+1) = **442** (week 46). The prior's thresholds were 429.40 /
  452.00 / 465.56 on a W(0) of 452, so 442 lands in **`continued_trend`** (442/452 = 0.9779 ∈ [0.950,
  1.000)). The prior gave `continued_trend` **0.14** — again its second-lowest regime; its modal regime,
  `reacceleration` (0.40), did not occur. **Fourth consecutive round in which `reacceleration` was modal at
  `+1` and did not occur.**
* **Turning points, deaths.** Realised W(+1) = **239**; 236.69 ≤ 239 < 251 ⇒ **`continued_trend`**, to which
  the prior gave **0.13**. Its modal regime, `peak_decline` (0.52), did not occur either.
* **Diagnosis, and what I changed.** Two rounds running, the `+1` endpoint landed inside a `continued_trend`
  band that carried only 0.13–0.14 of the mass. That is a structural property of classifying a *one-week
  endpoint* against a band only 5% wide in ρ when the measured weekly log-sd is 0.10–0.13; it is not an
  error in the arithmetic, and the specification requires endpoint classification. What I do change is
  **width**: the ρ-band half-widths are again rescaled with the measured weekly log-sd, which has fallen
  **0.1293 → 0.0996 (−23.0%)** as the week-38→39 outlier aged out, so last round's [0.950, 1.030) becomes
  **[0.962, 1.023)** — a *narrower* band, which pushes even more mass out of `continued_trend` at `+1`
  (0.13). I accept that: the band must track the data-generating noise, and tightening it is the honest
  response to a quieter series even though it makes `continued_trend` less likely to be modal.
* **Underreporting.** The prior raised the case rate to 0.605 on four favourable indicators, of which the
  decisive one was a 23% fall in positivity. **Positivity is now flat**, contact follow-up slipped and the
  community-death share rose, so the rate is cut a notch to **0.600** and σ is widened back **0.48 → 0.50**.
  The deaths rate is cut a half-notch **0.735 → 0.730** on the burial-swabbing failures of 19–20 November.
* **Late reporting.** The prior accelerated the case curve to a 4.45-day median on the sampling surplus.
  The surplus persists but has narrowed (1.270 → 1.226) and the community/post-mortem share of
  confirmations rose (32.1% → 35.5%), so the case curve is **held at 4.45 days** rather than accelerated
  again. The death curve is **slowed**: `unreported_this_week` moves **0.175 → 0.190** on the community
  share rising 57.9% → 64.3% and on the dated swabbing failures.
* **Spillover.** **No neighbour recorded a confirmed case in the seven days to the cutoff**; Uganda remains
  `ended` at 2026-06-21 and Kenya has moved from `active` to `silent`, so all nine neighbour series scored
  as non-events, consistent with prior `+1` probabilities of 0.066 (Uganda) down to 0.002. Uganda is nudged
  back up this round (§5) on **Aru's reactivation**, South Sudan is raised, CAR is cut.

### 3.5 Central path — component model

Legs: `+1` = **Saturday 21 + Sunday 22 November + week 48** (9 days); `+2` = week 49; `+3` = week 50;
`+4` = week 51.

| Component | wk 46 | wk 47 | wk 48 | wk 49 | wk 50 | wk 51 |
|---|---|---|---|---|---|---|
| Ituri | 227 | **198** | 192 (×0.97) | 186 (×0.97) | 181 (×0.97) | 175 (×0.97) |
| Nord-Kivu | 169 | **224** | 210 | 207 | 204 | 202 |
| Haut-Uélé | 35 | **22** (suppressed) | 28 | 28 | 27 | 26 |
| Tshopo | 10 | **1** (suppressed) | 4 | 4 | 5 | 5 |
| Bas-Uélé + Ubangis | 1 | **0** | 2 | 2 | 2 | 2 |
| **Total** | **442** | **445** | **436** | **427** | **419** | **410** |

Multiplier justification.
**Ituri −3%/week.** 220 → 229 → 227 → 198; the 4-week log-linear fit on those four points is
−0.162428/5 = **−0.0324856/wk (−3.20%)**. WHO attributes the entire national decrease to this province
(Mandima, Bunia and Rwampara reporting fewer cases). Detection there is at its best — **all 15 laboratories
operational with no samples left in progress on 20 November**, bed occupancy only 23% for confirmed beds —
so the fall is not a reporting artefact. Held back from a steeper decline by **Mangala and Mambasa
intensifying** (WHO), by **two-thirds of confirmations arising outside the contact lists**, by burial
swabbing at only 8 of 78 planned burials on 20 November, and by the Tchomia strike. Call: **−3%/week**.
**Nord-Kivu re-based to 210, then −1.5%/week.** 231 → 209 → 194 → 169 → 224 is three falls then a 32.5%
jump, and the jump is concentrated in a single day: the province printed **71 on 17 November** against
36, 28, 16 and 15 on the other four weekdays (a weekday mean of **23.75/day**, i.e. ~166/week, almost
exactly week 46's 169). I therefore revert the median partway, to **210**, rather than carrying 224
forward. It is set *above* the de-spiked 166 because three independent dated indicators corroborate a real
rise: **bed occupancy 72% → 83.2%** with 599–638 patients and 39 critical; **240 of 599 patients (40.1%)
managed outside the treatment and transit network**; and **post-mortem positivity of 30–37% against 2.7–4%
on new samples**, which is the signature of a province detecting infections it had already missed. WHO names
**Mutwanga and Oicha as intensifying**. Against further growth: **frontline and contact vaccination rose
3 352 → 4 828 persons in five days across seven health zones** (Beni, Oicha, Mabalako, Kalunguta, Mutwanga,
Butembo, Katwa), ring activation recovered to **93.2%**, and new-sample positivity is only 2.7–4%. The
intervention effect is taken into the median as a **damping** (−1.5%/week, not a decline), explicitly
limited because **only 671 of 5 500 doses remained on 19 November**, so the roll-out can stall inside the
window.
**Haut-Uélé re-based up to 28, then −2%/week.** The reported 22 is **not** believable as a level: only
**3 of 13 laboratories were functional** on 17 November, the province **transmitted no alert data on 17, 19
and 20 November** and Africa CDC judged its confirmations "probably incomplete". Watsa (11-20), Isiro
(11-19) and Wamba (11-18) are all active, 13 community alerts were raised at Watsa and Isiro on 20 November
alone, and a second ambulance was deployed to Watsa. I re-base to **28**, between the four-week mean (~29)
and the suppressed print, and decay slowly.
**Tshopo re-based to 4–5.** 9 → 5 → 10 → 1 on a disrupted base: **seven samples collected on 20 November**,
a deceased case having passed through a church in Kabondo, registers not up to date at assessed facilities.
Neither elimination nor escalation can be read from one case; a small positive level is the honest call.
**Bas-Uélé + Ubangis 0 → 2.** Bas-Uélé has reported no confirmed case for **42 days** but holds 43 suspects
in isolation, is building an Ebola treatment centre at Buta (60% complete), intercepted two bodies at
control points, and on 20 November had **seven of 19 samples declared non-conforming** and a **dry strike
preventing the swabbing of an intercepted body**. Nord-Ubangi is `active` with its last case on 10 November
and triage still absent at Yakoma. Sud-Ubangi is 48 days case-free. A small, non-zero level.

**No separate backlog allowance this round.** Last round added +8 cases at `+1` for Nord-Ubangi's 51 blocked
samples; **that block has cleared** (eight analyses in progress on 16 November). Nationally the
samples-to-suspects ratio is still in surplus (1.226), so there is no deferral stock to add. The
**Haut-Uélé (+6) and Tshopo (+3) re-basing above the observed week-47 rate is this round's
suppression allowance**, and it is carried in *every* week rather than only at `+1`, because the cause is
structural (laboratory functionality and data transmission), not a one-off batch.

⇒ Adopted weekly medians **436 / 427 / 419 / 410**. Week-on-week **0.9798, 0.9794, 0.9813, 0.9785**; mean
(410/445)^(1/4): ln(0.921348) = −0.081905, /4 = −0.0204763, exp = **0.979732, i.e. −2.03%/week**. Implied
r = −0.0204763/7 = **−0.00292519/day** ⇒ Rt = exp(2.77778 × ln 0.98420399) = exp(−0.044236) = **0.957**.
**Median Rt ≈ 0.96 at every horizon** — inside the §3.3 envelope (0.93–1.02) and just below its centre
(0.965). Deliberately **shallower than last round's −2.41%**, because the per-test signal no longer says the
true decline is steeper than the reported one.

**Legs.** `+1` = 115 (weekend of week 47) + 436 = **551**; `+2` = **427**; `+3` = **419**; `+4` = **410**.
Cumulative cases: 11 762 + 551 = **12 313**; + 427 = **12 740**; + 419 = **13 159**; + 410 = **13 569**.
Daily rates 61.2, 61.0, 59.9, 58.6 cases/day against the current 445/7 = 63.6/day.
Four-week-equivalent total 1 807 over 30 days = 60.2/day, i.e. **−5.3%** on the current rate.

### 3.6 Deaths (data-estimated death:case ratio)

Weekly deaths ÷ weekly new cases: 0.467 (wk38), 0.501, 0.460, 0.503, 0.455, **0.561** (wk43), **0.506**
(wk44), **0.498** (wk45), **0.541** (wk46), **0.555** (wk47 nowcast). Two-week mean
(239+247)/(442+445) = 486/887 = **0.54791**; three-week (228+239+247)/(458+442+445) = 714/1 345 =
**0.53086**; four-week (239+228+239+247)/(472+458+442+445) = 953/1 817 = **0.52449**. The observed
Monday–Friday ratio for week 47 alone is 182/330 = **0.5515**. Cumulative CFR **48.945% (11-14) → 49.099%
(11-20)**, still rising.

**Why the ratio is staying high.** The week-47 split over the five observed days is **117 community
post-mortem + 65 treatment-centre deaths = 182**, so the community share **rose 59.4% (week 46) → 64.3%**,
reversing last round's improvement; on 20 November alone it was 73.9% (17 of 23). North Kivu, whose
provincial CFR is **55.9%** against the national 49.1%, has gained share of national cases, and its
confirmations are increasingly made from post-mortem samples (30–37% positivity) rather than from living
suspects (2.7–4%). Separately, with cases declining ~2%/week and deaths lagging cases, the contemporaneous
death:case ratio drifts up mechanically.

**Path adopted: 0.545 at every horizon.** Just below the 2-week realised mean (0.548) and above the 3-week
(0.531) and 4-week (0.524) means. Raised from last round's 0.525 because the ratio has now printed ≥0.54
for two consecutive weeks on a rising community-death share; held below 0.555 because one week's ratio is
not a regime (the series has gone 0.455 → 0.561 → 0.506 → 0.498 → 0.541 → 0.555 in six weeks) and because
the week-47 figure is itself partly a weekend nowcast (65/115 = 0.565).
New deaths: `+1` = 65 (weekend) + 436 × 0.545 = 65 + 237.6 = **303**; `+2` = 427 × 0.545 = 232.7 =
**233**; `+3` = 419 × 0.545 = 228.4 = **228**; `+4` = 410 × 0.545 = 223.5 = **224**. Cumulative deaths
**6 078, 6 311, 6 539, 6 763**; cumulative CFR 6 078/12 313 = **49.363%** → 6 311/12 740 = **49.537%** →
6 539/13 159 = **49.692%** → 6 763/13 569 = **49.841%** — a rise of **+0.742 points** on the anchor's
49.099%, i.e. **+0.173 points/week**, consistent with a forward weekly ratio (0.545) sitting above the
cumulative stock ratio (0.491). In weekly level terms the death path is 237.6, 232.7, 228.4, 223.5 against
W(0) = 247, i.e. (223.5/247)^(1/4) = exp(−0.099962/4) = **0.97532, −2.47%/week** — slightly steeper than the
case path's −2.03%, the difference being the partial reversion of the week-47 ratio from 0.555 to 0.545.
The alternative (holding 0.555) would give a `+1` leg of 307, which sits between hi10 (309) and the median
of the adopted death band, so the choice is well inside the interval.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with explicit tail inflation at the 80% and 90% levels.

**σ is calibrated to the measured weekly volatility of this series.** The eight most recent week-on-week log
ratios (wk39→47) for cases are +0.240230, −0.050539, +0.048484, +0.044275, −0.073504, −0.030106,
−0.035556, +0.006764; mean **+0.0187560**, Σ(deviations²) = **0.06938200**, sample sd =
√(0.06938200/7) = **0.0996**. For deaths the same calculation on +0.154151, +0.039392, −0.052879,
+0.254325, −0.176026, −0.047124, +0.047123, +0.032925 gives mean **+0.0314859**, Σ(deviations²) =
**0.12137100**, sd = √(0.12137100/7) = **0.1317**. **Death volatility again exceeds case volatility
(0.132 vs 0.100, ratio 1.322)**, so death σ is set above case σ at every horizon on measured rather than
assumed grounds. Both fell sharply from last round (0.1293 and 0.1485) because the large wk38→39 fall
(−0.2153 cases, −0.1452 deaths) aged out of the eight-ratio window. Note that the remaining case sd is
dominated by the single wk39→40 rebound (+0.240): excluding it, the other seven ratios have sd **0.047**,
i.e. the series has been remarkably smooth for seven weeks.

**Adopted σ** — cases **0.115/0.120** (down/up) at `+1`, **0.172/0.180** at `+2`, **0.215/0.228** at `+3`,
**0.252/0.272** at `+4`; deaths **0.150/0.160**, **0.212/0.228**, **0.258/0.282**, **0.298/0.328**. Tail
inflation beyond the lognormal: cases ×0.97/×1.03 at the 80% level and ×0.92/×1.10 at the 90% level;
deaths ×0.97/**×1.06** and ×0.92/**×1.18**, the asymmetry carrying the withheld **+314**.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% case leg 420–738 around 551, ×0.76 to ×1.34). It is a **9-day bridging
  leg** containing a two-day weekend nowcast (115 of 551 = **20.9%** of the leg, against 12.8% last round)
  plus one unobserved week; σ of 0.115 is **above** the one-week measured sd of 0.0996 precisely to carry
  that larger nowcast share plus two explicit judgement calls (the Nord-Kivu spike reversion and the
  Haut-Uélé/Tshopo re-basing) that last round did not contain. The reduction from last round's 0.138 is
  −17%, damped relative to the −23% fall in measured volatility for that reason.
* σ grows to 0.172 at `+2`, 0.215 at `+3` and 0.252 at `+4` — above the √k accumulation of a random walk in
  logs (0.115 × √2 = 0.163, × √3 = 0.199, × √4 = 0.230), inflated for trend uncertainty and then damped for
  mean reversion. Widths are narrower than last round at every horizon because measured volatility fell, not
  because confidence in the direction has increased — indeed §3.2 says the *direction* is now less certain
  than it was, which is why the median path was flattened rather than the bands widened.
* Six identified mechanisms drive the tails rather than generic noise:
  (i) **the Nord-Kivu re-acceleration** — a province whose confirmations jumped 32.5% in a week, whose bed
  occupancy went 72% → 83.2%, which is managing 40% of its patients outside the treatment network and which
  is detecting 30–37% of its deaths post-mortem; if the 17 November print is a level rather than a spike the
  national weekly total is ~15 cases/week higher than the median (upper tail, weighted to `+1`/`+2`);
  (ii) **the Haut-Uélé surveillance failure** — 3 of 13 laboratories and three days of no alert data; when
  the province returns to reporting its confirmations will print together (upper tail);
  (iii) **the withheld +314 death harmonisation**, which can re-enter the national cumulative on any single
  day within the window (death upper tail only — the reason hi80/hi90 are inflated ×1.06 and ×1.18 for
  deaths against ×1.03 and ×1.10 for cases);
  (iv) **the vaccination roll-out stalling** — 4 828 persons vaccinated but only **671 of 5 500 doses
  remaining** on 19 November, so the North Kivu damping assumed in the median may not be sustained
  (upper tail, weighted to `+3`/`+4`);
  (v) **strike- and security-driven reporting failures** — the Tchomia strike, the Bas-Uélé dry strike that
  stopped a swab, blockages on the Mabalako–Aloya axis and west of Kalunguta (lower tail, and batch prints
  on release in the upper);
  (vi) **retrospective corrections of either sign** — the +314 (30 Oct, withdrawn), the −2 of 16 November
  (check 2 above), +3 (Yakoma, 28 Oct), −10 (21 Oct), +369 (22 Jul) bracket the observed range (both tails).

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (9 d) | 420 | 510 | **551** | 597 | 738 |
| cases +2 | 296 | 380 | **427** | 482 | 632 |
| cases +3 | 271 | 362 | **419** | 489 | 671 |
| cases +4 | 249 | 346 | **410** | 493 | 706 |
| deaths +1 (9 d) | 218 | 274 | **303** | 338 | 465 |
| deaths +2 | 151 | 202 | **233** | 272 | 400 |
| deaths +3 | 137 | 192 | **228** | 276 | 428 |
| deaths +4 | 126 | 183 | **224** | 279 | 453 |

Worked cumulative example at `+4` (cases): lo90 = 11 762 + (420+296+271+249) = 11 762 + 1 236 = **12 998**;
median = 11 762 + (551+427+419+410) = 11 762 + 1 807 = **13 569**; hi90 = 11 762 + (738+632+671+706) =
11 762 + 2 747 = **14 509**.

**Scenario anchoring of the 90% legs.** A sustained **−10%/week** from 445 gives week 48 = 400.5 and a `+1`
leg of 115 + 400.5 = **515.5**, between lo50 (510) and lo40 (519) — about the **28th percentile**; over four
weeks it gives 445 → 400.5 → 360.5 → 324.4 → 292.0 and a `+4` leg of **292**, between lo80 (288) and lo70
(316) — about the **19th percentile**. A return to **flat at 445** gives a `+4` leg of 445, between hi20
(439) and hi30 (455) — about the **63rd percentile**, which is the right weight for a scenario WHO's own
six-week reading makes plausible. Implied sustained weekly ratios off the `+4` leg: (249/445)^(1/4) =
**0.865 (−13.5%/week)** at lo90 and (706/445)^(1/4) = **1.122 (+12.2%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 6 407/12 998 = **49.29%**,
lo50 6 626/13 360 = **49.60%**, median **49.84%**, hi50 6 940/13 823 = **50.21%**,
hi90 7 521/14 509 = **51.84%** — all at or above the observed 49.099%, as the median path requires, and all
far below the known-outcome CFR of **64.06%**.

## 4. Turning points (`forecasts/all/turning_points/2026-11-24.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 475 → 383 → 487 → 463 → 486 → 508
→ 472 → 458 → 442 → **445**; week-on-week ratios **0.806, 1.272, 0.951, 1.050, 1.045, 0.929, 0.970, 0.965,
1.007**; Rt proxies **1.015** (1 wk), **0.969** (3-wk fit), **0.955** (4 wk), **0.931** (5 wk), **0.947**
(6 wk), **0.969** (7 wk), **0.972** (8 wk); log-linear fits **−1.43% (3 wk), −2.10% (4 wk), −3.25% (5 wk),
−2.51% (6 wk), −1.46% (7 wk), −1.32% (8 wk)**. The per-test test (§3.2) now puts the national positivity at
**10.39% against 10.40% a week earlier, on a 16% larger matched-weekday sample base** — flat, against
−23.1% last round — and WHO states for 15 November that there is **"no downward trend over the last six
weeks"** with three-week totals down only 6.7%. **The current regime is a very shallow decline of about
−1.5 to −2.5%/week, bordering on a plateau, entirely attributable to Ituri (227 → 198) while North Kivu
rose (169 → 224).** *Deaths:* weekly confirmed deaths 222 → 192 → 224 → 233 → 221 → 285 → 239 → 228 → 239
→ **247**; ratios **0.865, 1.167, 1.040, 0.948, 1.290, 0.839, 0.954, 1.048, 1.033**; measured weekly log-sd
**0.1317** against cases' **0.0996**; fits **+4.08% (3 wk), +1.47% (4 wk), −2.82% (5 wk), +0.39% (7 wk)**.
**The death regime is the same shallow decline over 5–7 weeks but with two consecutive weekly rises on a
death:case ratio that has gone 0.498 → 0.541 → 0.555 and a community-death share that rose 59.4% → 64.3%.
It is the more poorly identified of the two metrics, which is why `plateau` and `reacceleration` together
carry 0.38–0.42 of its mass at every horizon.**

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **445**
cases, **247** deaths), not by the extreme touched; up-then-down paths that end net-flat are `plateau`.
Because the present regime is a mild *decline* for both metrics, the mapping is: a materially steeper
sustained decline is `peak_decline`; an arrest of the decline is `plateau`; renewed growth is
`reacceleration`. Bands are separated by **sustained weekly ratios ρ = (W(+k)/W(0))^(1/k)**, fixed in ρ
across horizons, and their half-widths are **rescaled with the measured weekly log-sd** (cases
0.1293 → 0.0996, a −23.0% fall, so last round's ±5.0%/+3.0% becomes ±3.8%/+2.3%):

*Cases.*
* `continued_trend`: **ρ ∈ [0.962, 1.000)** — the present shallow decline persists. Brackets **all six
  log-linear fits** (0.9675 at the 5-week, 0.9868 at the 8-week) and the median path (0.9797).
* `peak_decline`: **ρ < 0.962** — a sustained decline steeper than −3.8%/week.
* `plateau`: **ρ ∈ [1.000, 1.023)** — the decline is arrested, endpoint net flat to marginally up. Note the
  realised 1-week ratio (1.007) would land here, which is the point: a flat week is now a *change*.
* `reacceleration`: **ρ ≥ 1.023** — renewed sustained growth above +2.3%/week.
* Level thresholds (445 × 0.962^k, 445, 445 × 1.023^k): `+1` **428.09 / 445.00 / 455.24**;
  `+2` **411.82 / 445.00 / 465.71**; `+3` **396.17 / 445.00 / 476.42**; `+4` **381.12 / 445.00 / 487.37**.

*Deaths.* Same construction with the bands widened by the ratio of measured sds (0.1317/0.0996 = 1.3223):
`peak_decline` ρ < **0.950**; `continued_trend` **[0.950, 1.000)**; `plateau` **[1.000, 1.030)**;
`reacceleration` ρ ≥ **1.030**. Level thresholds: `+1` **234.65 / 247.00 / 254.41**;
`+2` **222.92 / 247.00 / 262.04**; `+3` **211.77 / 247.00 / 269.90**; `+4` **201.18 / 247.00 / 278.00**.
I read the death metric's current regime as the same shallow decline as cases, on the 5-week fit (−2.82%),
the 7-week fit (+0.39%) and the fact that deaths are driven by the case curve with a lag — but I record
explicitly that the 3-week and 4-week fits are *positive* (+4.08%, +1.47%), so the death regime is weakly
identified and the resulting probabilities put only 0.12–0.26 on `continued_trend`.

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles is converted to
a **weekly rate** W(+k) and the probability mass below each level threshold is read off by linear
interpolation on the quantile ladder, so **every path is classified**. At `+2..+4` the legs are already
weekly rates (the Haut-Uélé/Tshopo re-basing is part of the *reported* weekly rate, and the specification
states that the regimes are defined on the reported series, so reporting artifacts can change them). At
`+1` the 9-day bridge is converted **proportionally**: W(+1) = leg × (1 − 115/551) = leg × **0.791289** for
cases and leg × (1 − 65/303) = leg × **0.785479** for deaths. The proportional conversion is coherent with
the multiplicative model and is the one approximation in this step.

*Cases `+1`* (ladder in weekly rates: 332.34, 364.78, 386.94, 395.64, 403.56, 410.68, 417.01, 423.34,
429.67, 436.00, 442.33, 449.45, 456.57, 464.49, 472.40, 482.69, 493.76, 523.83, 583.97 at p = 0.05…0.95):
P(W < 428.09) = 0.40 + 0.05 × (428.09 − 423.34)/(429.67 − 423.34) = 0.40 + 0.05 × 0.7504 = **0.4375**;
P(W < 445.00) = 0.55 + 0.05 × 2.67/7.12 = **0.5688**;
P(W < 455.24) = 0.60 + 0.05 × 5.79/7.12 = **0.6407**.
⇒ peak_decline **0.4375**, continued_trend 0.5688 − 0.4375 = **0.1313**, plateau 0.6407 − 0.5688 =
**0.0719**, reacceleration 1 − 0.6407 = **0.3593**. Rounded to **0.44 / 0.13 / 0.07 / 0.36** (sum 1.00).
*Cases `+2`*: P(<411.82) = 0.40 + 0.05 × 2.82/9 = **0.4157**; P(<445) = 0.55 + 0.05 × 8/10 = **0.5900**;
P(<465.71) = 0.65 + 0.05 × 7.71/11 = **0.6850** ⇒ **0.42 / 0.17 / 0.10 / 0.31**.
*Cases `+3`*: P(<396.17) = 0.35 + 0.05 × 10.17/11 = **0.3962**; P(<445) = 0.60 + 0.05 × 1/13 = **0.6038**;
P(<476.42) = 0.70 + 0.05 × 4.42/17 = **0.7130** ⇒ **0.40 / 0.21 / 0.11 / 0.28**.
*Cases `+4`*: P(<381.12) = 0.35 + 0.05 × 9.12/13 = **0.3851**; P(<445) = 0.60 + 0.05 × 6/16 = **0.6188**;
P(<487.37) = 0.70 + 0.05 × 14.37/20 = **0.7359** ⇒ **0.39 / 0.23 / 0.12 / 0.26**.
*Deaths `+1`* (weekly rates = leg × 0.785479: 171.23 … 365.25): P(<234.65) = 0.45 + 0.05 × 1.36/4.71 =
**0.4644**; P(<247) = 0.55 + 0.05 × 4.29/5.50 = **0.5890**; P(<254.41) = 0.65 + 0.05 × 1.49/6.29 =
**0.6618** ⇒ **0.46 / 0.12 / 0.07 / 0.35**.
*Deaths `+2`*: P(<222.92) = 0.40 + 0.05 × 1.92/6 = **0.4160**; P(<247) = **0.6000** (247 is exactly hi20);
P(<262.04) = 0.65 + 0.05 × 8.04/9 = **0.6947** ⇒ **0.42 / 0.18 / 0.09 / 0.31**.
*Deaths `+3`*: P(<211.77) = 0.35 + 0.05 × 5.77/8 = **0.3861**; P(<247) = 0.60 + 0.05 × 2/9 = **0.6111**;
P(<269.90) = 0.70 + 0.05 × 5.90/12 = **0.7246** ⇒ **0.39 / 0.22 / 0.12 / 0.27**.
*Deaths `+4`*: P(<201.18) = 0.35 + 0.05 × 1.18/8 = **0.3574**; P(<247) = 0.60 + 0.05 × 4/11 = **0.6182**;
P(<278.00) = 0.70 + 0.05 × 12/13 = **0.7462** ⇒ **0.36 / 0.26 / 0.13 / 0.25**.

**Reading the result.** `continued_trend` rises monotonically with horizon (cases 0.13 → 0.23; deaths
0.12 → 0.26) because the ρ-bands widen in level terms faster than σ grows, so a multi-week average is a
better-identified object than a single week. For **cases**, `peak_decline` is now modal at every horizon
(0.39–0.44) — a reversal of last round's pattern at `+1`, and a direct consequence of the median path being
flattened to −2.03%/week while the ρ-band for `continued_trend` was *narrowed* to [0.962, 1.000): a median
weekly rate of 436 sits only 2% below W(0), so a large mass of the lower half of the distribution falls past
the −3.8% threshold. `reacceleration` falls from 0.36 at `+1` to 0.26 at `+4`: a single week easily clears a
+2.3% threshold when the median weekly rate is only 2% below W(0), but sustaining it for four weeks requires
a genuine rebound — for which the Nord-Kivu evidence is the live mechanism. For **deaths** the picture is
similar but with more mass in the two "change upward" regimes (plateau + reacceleration = 0.42, 0.40, 0.39,
0.38) because the metric's 3-week and 4-week fits are positive and its measured volatility is 32% higher.
Probabilities are point-in-time and need not be monotone; for cases `peak_decline` peaks at `+1` (0.44) and
then falls, because the steepest decline is most likely to be visible soon and is harder to sustain.

## 5. Spillover (`forecasts/all/spread/2026-11-24.csv`)

**Event windows.** Both events are defined as occurring **after the information cutoff (2026-11-24) and by
`horizon_date`**, so the exposure windows are **5 / 12 / 19 / 26 days = 0.714 / 1.714 / 2.714 / 3.714
weeks**. Each neighbour is given a constant hazard λ of a first reported importation, with
cumulative P(+k) = 1 − exp(−λ × weeks), which is automatically non-decreasing.

**Evidence base at the anchor.**
* **No neighbour has reported a confirmed case since Uganda's last on 2026-06-21** — **152 case-free days**
  at the anchor and **156 at the cutoff**, with Uganda's outbreak declared over on 28 July 2026, 831/831
  contacts completed, and all 60 contacts around the Kenyan index case closed without symptoms by
  25 October.
* **Exportation precedent in this outbreak**: Uganda (15 imported + 5 local, May–June), France (medevac,
  ended 24 June), **Kenya (Nairobi; last confirmed case 19 October, now `silent`)**, **Nigeria (1 imported,
  Abuja, 20 October, now `silent`)**, Switzerland (medevac 26 October), United Kingdom (medevac from Bunia)
  and **Germany (medevac of a humanitarian logistics worker from Bunia to Frankfurt)**. **Seven of the eight
  events were air events to non-neighbours or medevacs; none is a land importation into a neighbour since
  June.** The two African importations have both gone quiet.
* **DRC trajectory near each border (from §3.1/§3.5).** *Uganda-facing:* **Aru is active again with its last
  confirmed case on 17 November** — it had been silent since 25 October when last assessed, and this is the
  single largest change on this axis; **Mutwanga active to 20 November** and named by WHO as intensifying;
  **Mahagi** active (4 November), **Tchomia** (29 October), **Kambala** (12 November), Ariwara `ended`.
  Ituri is declining (−3%/week) but North Kivu is not. *South-Sudan-facing:* **Aru (17 November)** plus the
  Uélé axis — **Watsa active to 20 November, Isiro 19 November, Wamba 18 November** — and Haut-Uélé's
  surveillance is **half-blind (3 of 13 laboratories functional, no alert data on three of five days, only
  10 of 14 points of control reporting)**, so its reported fall understates the border-adjacent hazard; the
  Kibali point of control was a focus of sensitisation on 20 November. Dungu `ended`. *CAR-facing:*
  **Nord-Ubangi has now gone ten days without a confirmed case** (last 10 November) and **its laboratory
  block has cleared** (eight analyses in progress, 16 November), so last round's "suppressed signal" premium
  is largely removed; Bas-Uélé is **42 days silent** but intercepted two bodies at control points and on
  20 November a **dry strike prevented the swabbing of an intercepted body at Pk25 Koteli**, and points of
  entry on the Nord-Ubangi/CAR axis **remained to be trained** (19 November). *Republic-of-the-Congo-facing:*
  **Sud-Ubangi `ended` and 48 days without a positive case**. *Rwanda/Burundi/Tanzania-facing:* **South Kivu
  `ended` since 29 May** and appears only in point-of-entry indicators, with the country's lowest reporting
  completeness (**56%, five of nine sites**), 7 164 passengers on 19 November and one lifeless body
  intercepted — and the **1 019-person voluntary repatriation from the Chishebere and Busuma camps in
  Burundi was executed on 19 November** (the movement notified on 12 November), an organised, dated,
  two-way DRC–Burundi corridor. *Angola/Zambia:* no affected province within ~1 500 km.
* **Movement and control.** National point-of-entry completeness **89.3% (134 of 150 sites)** on
  16 November, with **320 000–323 000 travellers registered daily** and 96–99% screened; Ituri alone carries
  about half the national flow (154 121 on 19 November, 96% screened) and recorded its **73rd positive
  point-of-entry case** (a body intercepted at Mudzi Bala on 18 November, swab positive 19 November); Haut-
  Uélé registered 43 865 travellers on 19 November across only 10 of 14 operational points of control.
  Against this, **5 943 handwashing refusals in Ituri on 17 November** and 282 screening refusals in Tshopo.
* **Preparedness (WHO, 18 October, unchanged at the cutoff).** DRC and Kenya Priority 1A; **Uganda, CAR,
  South Sudan, Republic of the Congo, Burundi, Rwanda Priority 1B**; Angola, Ethiopia, Tanzania, Zambia
  Priority 2; regional technical deployments in **CAR, DRC, Kenya, South Sudan and Uganda**. Higher
  preparedness raises the probability that an importation is *detected and reported* while lowering the
  probability that it seeds local transmission; both effects are applied below.

**Adopted `+4` importation probabilities and the implied hazards** (λ from 1 − exp(−3.714λ) = P(+4)):
**Uganda 0.305** (λ = 0.09797), **CAR 0.195** (0.05840), **South Sudan 0.190** (0.05673), **Republic of the
Congo 0.072** (0.02012), **Rwanda 0.070** (0.01954), **Burundi 0.045** (0.01240), **Tanzania 0.016**
(0.00434), **Zambia 0.010** (0.00271), **Angola 0.007** (0.00189). Worked example (Uganda):
ln(0.695) = −0.363843, /3.714 = −0.0979653 ⇒ `+1` = 1 − exp(−0.714 × 0.0979653) = 1 − exp(−0.0699472) =
**0.068**; `+2` = 1 − exp(−0.1679125) = **0.155**; `+3` = 1 − exp(−0.2658778) = **0.233**.
Changes from last round: **Uganda 0.300 → 0.305** (Aru reactivated on 17 November after 23 silent days, with
Mutwanga, Mahagi, Tchomia and Kambala all active; offset by 156 case-free days and the closed Kenyan-index
contact cohort); **South Sudan 0.175 → 0.190** (the Uélé axis — Watsa, Isiro, Wamba — plus Aru, with
Haut-Uélé's surveillance half-blind so the DRC-side signal understates the hazard); **CAR 0.205 → 0.195**
(Nord-Ubangi ten days case-free and its laboratory block cleared, Bas-Uélé 42 days silent; held above South
Sudan's old level by the Pk25 Koteli swabbing failure and untrained points of entry); **Burundi
0.042 → 0.045** (the 1 019-person repatriation *executed* on 19 November through crossings with 56%
reporting completeness and no isolation capacity); **RoC 0.080 → 0.072** (Sud-Ubangi 48 days case-free);
**Rwanda 0.072 → 0.070**; **Tanzania 0.016**, **Zambia 0.010**, **Angola 0.007** unchanged. The net effect
is a **rotation back toward the eastern and north-eastern arc**: Uganda +2%, South Sudan +9%, CAR −5%.

**Local transmission.** Conditional on a reported importation, local transmission requires unprotected
pre-detection exposure *and* enough remaining time for a secondary case to be confirmed. Of the importation
events in this outbreak, two produced detected local transmission (Uganda 5 local cases; Kenya secondary
cases among already-quarantined contacts), giving a base conditional probability ≈ 0.33 — but only in the
limit of unlimited time. A horizon-dependent fraction of the cumulative importation probability is therefore
applied: **f(+1) = 0.20, f(+2) = 0.26, f(+3) = 0.31, f(+4) = 0.35**, times a country modifier for
detection/response capacity: **CAR and South Sudan ×1.25**, **RoC ×1.15**, **Burundi ×1.05**, **Uganda and
Tanzania ×0.95**, **Angola and Zambia ×0.90**, **Rwanda ×0.80**. Example (Uganda `+4`):
0.305 × 0.35 × 0.95 = **0.101**. Uganda keeps a modifier just below 1 despite its very strong contact
tracing because it is the only neighbour with a demonstrated local chain in this outbreak.

**`ANY_NEIGHBOUR` — dependence assumption.** The nine neighbour events share common drivers (the size and
geographic breadth of DRC transmission, regional movement intensity, and the common WHO readiness
programme), so they are **positively dependent** and independence overstates P(≥1). I therefore use
**ANY = max_i p_i + 0.70 × (P_independent − max_i p_i)**, a 30% shrinkage toward the maximum, which
satisfies the required bounds by construction. Worked example (imported, `+4`): Π(1 − p_i) = 0.695 × 0.805
× 0.810 × 0.928 × 0.930 × 0.955 × 0.984 × 0.990 × 0.993 = **0.361310**, so P_indep = **0.638690**;
max = 0.305; ANY = 0.305 + 0.70 × 0.333690 = **0.539**. Bounds: 0.305 ≤ 0.539 ≤ Σp_i = 0.910 ✓. The same
calculation gives **0.145 / 0.309 / 0.437 / 0.539** (imported) and **0.032 / 0.095 / 0.168 / 0.241**
(local).

**Drivers I could not assess:** no in-repo data on any neighbour's testing volume, alert rate or laboratory
capacity (Uganda's series stops at 28 July); no bilateral movement volumes for any border except the
DRC-side point-of-control totals quoted above; no repository statement on whether any neighbour currently
has suspected cases under investigation; and no regional prioritisation newer than 18 October, so the
readiness inputs are five weeks old at the cutoff.

## 6. Underreporting (`forecasts/all/underreporting/2026-11-24.csv`) — nowcast at 2026-11-20

Share of **true** cases (by onset) and deaths (by date of death) up to the anchor that is **never** reported
as confirmed. Reports still pending belong to §7.

1. **Observed-vs-plausible CFR.** Reported 5 775/11 762 = **49.099%**. Taking death ascertainment **0.730**
   and a true CFR of **40%**: true deaths = 5 775/0.730 = **7 910.96**; true cases = 7 910.96/0.40 =
   **19 777.4**; case reporting rate = 11 762/19 777.4 = **0.5947**. At a true CFR of 38%: 20 818.3 ⇒
   **0.5650**; at 42%: 18 835.6 ⇒ **0.6245**. Central **0.565–0.624, midpoint 0.5947**.
2. **Testing volume up again** — 542.6 → **635.4 samples per reported day (+17.1%)**; matched weekdays
   548.0 → 635.4 (+16.0%). Positive.
3. **But positivity is flat, not falling** — 10.58% → **10.39%** overall and 10.40% → 10.39% on matched
   weekdays, against −23.1% last round. **This is the decisive change.** A 16% larger sample base returning
   the same positivity means the pool of undetected infection is not shrinking relative to effort, so the
   upgrade of the case reporting rate made last round is not repeated.
4. **Alert effort up 15.2%** (3 846/day → 4 430.8/day) with **100% verification on every reported day** and
   all validated suspects investigated. Positive.
5. **Validated suspects up 6.1%** (488.6 → 518.2/day); samples ÷ validated suspects **1.270 → 1.226**, still
   in surplus. Mildly positive — no deferral stock — but narrower than last round.
6. **Transfers of investigated suspects to transit or treatment centres 52.3%** (1 354/2 591) against 50.5%.
   About half of investigated suspects are still not isolated. Neutral-to-negative.
7. **Contact follow-up slipped** — 82.9% (WHO, week 46) → **81.98%** (week 47 Monday–Friday), with North
   Kivu at **70.7%** on 18 November and Haut-Uélé at 77.4–78.2%. Negative.
8. **Two-thirds of Ituri's confirmations arise outside the contact lists** — only **10 of 30** new confirmed
   cases on 16 November were known contacts. The strongest single statement in the file about how much of
   transmission is invisible to tracing. Negative.
9. **North Kivu is detecting its cases at death** — post-mortem positivity **37%** on 17 November (26 of 79
   positive samples from deaths) and, on 20 November, **30% on 43 death samples and 35% on 37 re-samples
   against 4% on new samples** (2.7% on 19 November). A province whose live-case pipeline returns almost
   nothing while its death pipeline returns a third positive is missing living cases. Negative.
10. **Community-death share rose 59.4% → 64.3%** (117 of 182 confirmed deaths, 16–20 November; 73.9% on
    20 November alone), reversing last round's improvement. Negative.
11. **Haut-Uélé surveillance failure** — **3 of 13 laboratories functional** (17 November), **no alert data
    transmitted on 17, 19 and 20 November** with indicators carried as zero nationally, Africa CDC judging
    its confirmations "probably incomplete", only 10 of 14 points of control reporting. Negative, named and
    bounded in size.
12. **Burial and swabbing gaps, specific to death ascertainment** — Ituri swabbed **10 of 74** death alerts
    on 19 November and **8** bodies on 20 November, completing 56 of 78 planned burials (22 failures, 23%);
    North Kivu left **three bodies unsecured** at Kalunguta and Musienene and two neither secured nor
    swabbed at Mutwanga and Vuhovi on 20 November, and **a positive body was seized from the burial team at
    Musienene** on 18 November; a **dry strike prevented the swabbing of an intercepted body at Pk25 Koteli**
    in Bas-Uélé on 20 November. Negative. Against it, WHO's week-46 cut: **1 226 of 1 356 burial requests
    completed (90.4%) with refusals falling 151 → 52**.
13. **Out-of-network care** — **240 of 599 North Kivu patients (40.1%) managed in ordinary health
    establishments outside the treatment and transit network** on 20 November (243 of 604 on 19 November, of
    which 238 suspected). Negative for both detection and containment.
14. **Geographic extent frozen** — 68 of 178 health zones (38.2%) and 248 of 3 104 health areas (8.0%)
    unchanged since 11 November, Sud-Ubangi 48 days case-free, Bas-Uélé 42. Mildly positive: no newly
    under-ascertained units entered the denominator.
15. **Point-of-entry detection is working and expanded** — completeness **89.3% (134 of 150 sites)**,
    ~320 000 travellers/day at 96–99% screening, Ituri's **73rd positive point-of-entry case** and two
    bodies intercepted in Bas-Uélé. Positive.
16. **Structural IPC/WASH gaps** — of 95 facilities assessed nationally in week 46 **only five scored above
    80%**; Bas-Uélé 16 of 20 priority establishments without a triage unit and 17 of 20 without a 72-hour
    water supply; triage still absent at Yakoma and at the Mbako health centre; Tshopo facilities without
    functional triage zones. Negative, mostly for transmission but also for detection of facility-acquired
    cases.
17. **The +314 Ituri death correction remains outside the series**, 21 bulletins old — direct evidence that
    the routine death channel leaks — and the 16 November narrative/series gap of 2 deaths (§2.1 check 2)
    is a second, much smaller instance.
18. **Pharmaceutical interventions take no ascertainment credit.** There is **no licensed BDBV vaccine**;
    Ervebo is used under compassionate and research arrangements (**4 828 persons in North Kivu as of
    19 November across seven health zones, 3 657 frontline providers + 244 contacts at 17 November, with
    671 of 5 500 doses remaining**, plus 10 persons in Ituri on 17 November). This affects transmission
    (§3.5), not case or death *detection*, within the window.

**Signals I could not assess:** no in-repo estimate of the paucisymptomatic fraction; no serosurvey; no
capture–recapture; no explicit onset-to-report delay distribution (bearing on §7); no denominator for
suspected cases never tested, since the suspected-case columns of the daily file are stale at 2026-08-04;
and no WHO weekly testing total for weeks 46–47, so the per-test comparison rests on INSP daily lines only.

⇒ **DRC cases `reporting_rate` 0.600** (50% 0.517–0.678; 90% 0.392–0.780) ⇒ `underreporting_rate`
**0.400** (0.322–0.483; 0.220–0.608) and `underreporting_factor` **1.67** (1.47–1.93; 1.28–2.55).
**Cut from 0.605** because the single indicator that drove last round's upgrade — falling positivity on
rising volume — has gone flat, and because signals 7–10 all moved the wrong way; held up by signals 2, 4, 5,
14 and 15, which are measured and favourable. The CFR triangulation independently centres on **0.5947** and
the median is set just above it. The ladder is a **logit-normal** with logit(0.600) = ln(1.5) =
**0.405465** and **σ = 0.50** (last round 0.48) — **widened back one notch**, reversing last round's
narrowing, because the indicator set has stopped moving in one direction; the 90% legs are widened by hand
from the logit-normal's 0.397/0.773 to **0.392/0.780** to carry the unmeasurable signals (8, 9, 11, 12).

**DRC deaths `reporting_rate` 0.730** (0.666–0.786; 0.548–0.865) ⇒ **0.270** (0.214–0.334; 0.135–0.452)
and factor **1.37** (1.27–1.50; 1.16–1.82). Ladder: logit(0.730) = ln(2.703704) = **0.994622**,
**σ = 0.45** (last round 0.44), 90% legs widened from 0.563/0.850 to **0.548/0.865**. Cut a half-notch from
0.735 on the rising community-death share (59.4% → 64.3%), on the dated swabbing failures of 19–20 November
(Ituri 10 of 74 and 8 bodies; three North Kivu bodies unsecured; the Pk25 Koteli dry strike; the Musienene
seizure) and on the still-withheld **+314**; held up by WHO's 90.4% burial completion with refusals down
151 → 52, by the point-of-entry pillar actively confirming deaths, and by the fact that post-mortem swabbing
is now the dominant confirmation channel in North Kivu — which means deaths *are* being captured there even
as living cases are missed.

Factor legs mirror correctly: 1/0.600 = **1.67** (median), 1/0.678 = **1.47** is the *lo50*,
1/0.517 = **1.93** the *hi50*, 1/0.780 = **1.28** the *lo90*, 1/0.392 = **2.55** the *hi90*; and for deaths
1/0.730 = 1.37, 1/0.786 = 1.27, 1/0.666 = 1.50, 1/0.865 = 1.16, 1/0.548 = 1.82.

**Arithmetic closure.** Implied true CFR = (5 775/0.730)/(11 762/0.600) = 7 910.96/19 603.33 =
**40.355%** against the reported 49.099%; and 0.40355 × (0.730/0.600) = 0.40355 × 1.216667 =
**0.490986** = the observed 0.49099 ✓ — the reported CFR is the true CFR times the death:case ascertainment
ratio. Last round the pair was 0.735/0.605 = 1.214876 with an implied true CFR of 40.288%; this round the
ascertainment ratio **widens fractionally to 1.216667** while the reported CFR rose 0.154 points, so the
implied true CFR is **essentially unchanged at 40.36%** — comfortably inside the 38–42% range used in
triangulation step 1 and stable across four consecutive rounds.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast); had it applied, 3 525 persons tested
for 20 confirmed cases with 831/831 contacts completed would imply a reporting rate near 0.90. **Kenya,
Nigeria, Switzerland, the UK and Germany likewise emit no row** — none is a land-border neighbour and none
is the forecast country.

## 7. Late reporting for the 2026-11-22 cohort (`forecasts/all/future_underreporting/2026-11-24.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **16–22 November 2026**, restricted to those that will *eventually* be reported as confirmed.
All three quantities are fractions **of that eventually-reported cohort**, which is what makes the
coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid. Basis unchanged from
previous rounds.

**Right-truncation as seen on 2026-11-24.** INSP dailies cover data dates through **20 November** (sitrep
N°190), and N°185–190 cover 15–20 November without a gap — but **two of the cohort's seven days (Saturday
21 and Sunday 22 November) are not covered at all**, and they are a *weekend*, on which this series has
printed at ~0.85 of the weekday rate for three consecutive weeks. That is one day's more observational
uncertainty than last round and is carried as **band width**, not as a shift in the centre: the quantity
being forecast is the cohort's true reporting-by-22-November, which does not depend on whether we have yet
seen the bulletins. The binding truncation for an onset-dated cohort remains the **onset-to-confirmation
delay**.

**Delay evidence available (and what is missing).**
* *The sampling surplus persists but narrows:* samples ÷ validated suspects **1.226** against 1.270 and
  0.891 two weeks ago. Suspects validated but not sampled within the day are by construction confirmed
  later; that drag is absent nationally, though it is no longer improving.
* *Analytical throughput rose again* (635.4 against 542.6 samples/reported day) and **all 15 Ituri
  laboratories were operational on 20 November with no samples left in progress**, so the laboratory step is
  not the constraint in the epicentre.
* *The front of the cascade is complete* — **100% verification on every one of the five reported days** and
  all validated suspects investigated.
* *Three named, dated drag channels are open:*
  **Haut-Uélé** (3 of 13 laboratories functional; no alert data transmitted on 17, 19 and 20 November — its
  confirmations will arrive late and in batches); **Bas-Uélé** (of 19 samples received at Buta on
  20 November, **seven declared non-conforming, two under analysis and two forwarded elsewhere**, plus the
  dry strike that stopped a swab at Pk25 Koteli); **Tshopo** (only **seven** samples collected on
  20 November; registers not up to date at assessed facilities).
* *A dragged, batchy backfill channel is still documented on the death side* — the **29 October Ituri
  harmonisation of 314 deaths, printed 30 October and withdrawn 31 October**, still outside the series
  21 bulletins later.
* *More than a third of confirmations are made at death:* **117 community post-mortem confirmations against
  330 case confirmations over 16–20 November (35.5%)**, up from 32.1% last round. For that share the
  onset-to-confirmation delay is essentially the onset-to-death interval, which *lengthens* the case curve
  and offsets the laboratory speed-up.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curves below are structural constructions anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and are flagged as the largest single
  judgement in this deliverable.

**Case delay curve adopted** — **held at last round's median of 4.45 days**, not accelerated again: the
laboratory step got faster but the post-mortem share of confirmations rose 32.1% → 35.5% and three provinces
have named throughput failures, so the two effects are treated as offsetting.
F(0)=0.032, F(1)=0.098, F(2)=0.196, F(3)=0.322, F(4)=0.446, F(5)=0.564, F(6)=0.660, F(13)=0.952,
F(20)=0.985, F(27)=0.9935, F(34)=0.9970. Averaging over the seven onset days (onset on day *j* has 6 − *j*
days available at the week's end):
share confirmed by **2026-11-22** = (0.660+0.564+0.446+0.322+0.196+0.098+0.032)/7 = 2.318/7 = **0.331**
⇒ `unreported_this_week` = **0.669**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.292/7 = 0.0417143/day) gives 0.701714, 0.743429, 0.785143, 0.826857, 0.868571, 0.910286, 0.952,
mean 5.788/7 = **0.827**. By `+2` (14–20 days, step 0.0047143) the mean is F(17) = **0.971**; by `+3`
(21–27, step 0.0012143) it is F(24) = **0.990**; by `+4` (28–34, step 0.0005) it is F(31) = **0.995**.
⇒ `still_unreported_fraction` **0.173 / 0.029 / 0.010 / 0.005** and `late_report_fraction`
**0.496 / 0.144 / 0.019 / 0.005**.
Identity on the median scenario: 0.496 + 0.144 + 0.019 + 0.005 + 0.005 = **0.669** ✓

**Death delay curve adopted — slowed this round.** Deaths are dated by date of death and the cohort's
observed days split **35.7% facility / 64.3% community** (the 182 confirmed deaths of 16–20 November:
65 in treatment centres, 117 community post-mortem), against 42.1%/57.9% last round. A facility death is a
death in an already-confirmed patient and enters the same day's bulletin (facility F(0) ≈ 0.86, F(1) ≈ 0.95,
F(2) ≈ 0.975, F(3) ≈ 0.99, F(4) ≈ 0.995, F(5) ≈ 0.998, F(6) ≈ 1.00); a community death requires a
post-mortem swab and a result (community F(0) ≈ 0.25, F(1) ≈ 0.58, F(2) ≈ 0.80, F(3) ≈ 0.876, F(4) ≈ 0.916,
F(5) ≈ 0.941, F(6) ≈ 0.954 — the same two component curves as last round, re-blended at the new weights).
Blending at 0.357/0.643: F(0)=0.4678, F(1)=0.7121, F(2)=0.8625, F(3)=0.9170, F(4)=0.9444, F(5)=0.9616,
F(6)=0.9707 ⇒ same-week share = 5.835971/7 = **0.8337**, trimmed to **0.810** for the **withheld +314**,
the **burial-swabbing failures of 19–20 November** (Ituri 10 of 74 alerts and 8 bodies; three North Kivu
bodies unsecured; the Musienene seizure; the Pk25 Koteli dry strike) and the **two missing weekend
bulletins** ⇒ `unreported_this_week` = **0.190** (last round 0.175 — a deterioration).
The residual decays with the same batchy shape as last round (residual ratios 0.297 / 0.149 / 0.080 / 0.040
of the week-0 residual), giving `still_unreported_fraction` **0.056 / 0.028 / 0.015 / 0.008** and
`late_report_fraction` **0.134 / 0.028 / 0.013 / 0.007**; cumulative reported shares **0.810, 0.944, 0.972,
0.985, 0.992**.
Identity: 0.134 + 0.028 + 0.013 + 0.007 + 0.008 = **0.190** ✓

**Why deaths are much less truncated than cases, and why they worsened while cases held:** the death cohort
is indexed by an event that is itself the detection trigger for nearly two-thirds of it and that occurs
inside a treatment centre for the rest, whereas the case cohort is indexed by an event (onset) that precedes
every step of the detection cascade. Deaths moved **0.175 → 0.190** because the community share of the
cohort rose by 6.4 points and because four dated swabbing failures occurred inside the cohort week; cases
held at **0.669** because a faster laboratory step and a larger post-mortem share of confirmations
offset each other.

**Intervals.** Quantiles are built from 19 scenarios indexed by delay-curve speed (median **3.2 days** at
the fast end, **7.0 days** at the slow end) with a second, orthogonal driver for tail shape — fast
laboratory catch-up (evidenced by the 1.226 sampling ratio, 635.4 samples/day, all 15 Ituri laboratories
clear on 20 November and 100% verification) against a dragged batch backlog (evidenced by Haut-Uélé's 3-of-13
laboratories and three silent alert days, Buta's seven non-conforming samples, Tshopo's seven samples, the
Tchomia and Bas-Uélé strikes and the 314-death harmonisation printed and withdrawn within 24 hours).
**Bands at the week-0 level are ~15% wider than last round** because two of the cohort's seven days are
entirely unobserved against one last round, and they are the weakest-printing days of the week. Because the
map from scenario to *incremental* `late_report_fraction` is non-monotone (a slower curve both delays and
flattens the arrivals), the identities hold exactly on each scenario but only approximately at the quantile
level, as the specification allows. Note that `late_report_+1` is **narrowly banded** (cases 0.404–0.609)
because it is hump-shaped in the scenario driver: a fast curve leaves less to arrive in `+1` because more
already arrived in week 0, and a slow curve leaves less because it has not yet arrived.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
0.390 ≥ 0.158 ≥ 0.069 ≥ 0.032; cases median 0.173 ≥ 0.029 ≥ 0.010 ≥ 0.005; cases lo90
0.066 ≥ 0.005 ≥ 0.002 ≥ 0.001; deaths hi90 0.171 ≥ 0.108 ≥ 0.067 ≥ 0.042; deaths median
0.056 ≥ 0.028 ≥ 0.015 ≥ 0.008; deaths lo90 0.019 ≥ 0.009 ≥ 0.004 ≥ 0.002) and never exceeds
`unreported_this_week` at the same level. All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
   as the Numbers file: each of the 19 leg quantiles is converted to a weekly rate — at `+1` by the
   proportional bridge factors **0.791289 (cases)** and **0.785479 (deaths)**, at `+2..+4` directly — and
   the mass below each level threshold is interpolated, so every path is classified, not the median (§4
   shows the full `+1…+4` arithmetic for both metrics). The median path's weekly ratios (0.9798, 0.9794,
   0.9813, 0.9785; Rt ≈ 0.96) sit **inside the `continued_trend` band [0.962, 1.000) at every horizon**,
   which is why `continued_trend` rises to 0.23 at `+4` for cases. **Changed from last round:**
   W(0) moves 452 → **445** (cases) and 251 → **247** (deaths); the ρ-band half-widths are **rescaled with
   the measured weekly log-sd** (cases 0.1293 → 0.0996 ⇒ [0.950, 1.030) → **[0.962, 1.023)**, a *narrower*
   band); and because the median path was flattened from −2.41% to −2.03%/week while the band narrowed,
   `peak_decline` becomes modal for cases at every horizon (0.39–0.44) where last round it was modal only at
   `+2`. For deaths the two "upward change" regimes together carry 0.38–0.42, reflecting that the 3-week and
   4-week death fits are positive.
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   22 November – 20 December**, at the §6 pair (cases **0.600**, deaths **0.730**). The assumption is
   better supported than the ascertainment *level* is precise: the samples-to-suspects ratio has gone
   0.89 → 1.27 → 1.23 over three weeks, i.e. it has settled above 1, and positivity has gone 13.18 → 10.58 →
   10.39%, i.e. it has also settled. Crucially, the §6 **downgrade** of case ascertainment and the §3
   **flattening** of the case path are the *same* observation seen twice: flat positivity on a 16% larger
   sample base means neither that detection is winning nor that incidence is collapsing. Had I kept last
   round's 0.605 and its −2.4%/week path, the two would have implied a true decline steeper than anything
   in the data. The reported death-to-case relationship is kept consistent with the different ascertainment
   of the two metrics: the implied true CFR is **40.355%** and the reported CFR is exactly
   0.40355 × (0.730/0.600) = **49.099%**; the forecast cumulative CFR at `+4` is **49.841%**, which would
   require the ascertainment ratio to drift from 1.216667 to 0.49841/0.40355 = **1.2351**, i.e. **+1.5%** —
   and I explicitly do **not** attribute that to an ascertainment change. It is the arithmetic of a forward
   weekly death:case ratio of 0.545 sitting above the cumulative stock ratio of 0.491. Death bands stay
   wider and **skewed upward**, justified by the single dated quantity, the withheld **+314**.
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
   arrive, §7 the delay among those that do. The implied share of the **cohort's true** cases reported by
   `+k` is `reporting_rate × (1 − still_unreported_+k)` = 0.600 × (0.827, 0.971, 0.990, 0.995) =
   **0.496 / 0.583 / 0.594 / 0.597**, converging on the §6 asymptote **0.600**; for deaths
   0.730 × (0.944, 0.972, 0.985, 0.992) = **0.689 / 0.710 / 0.719 / 0.724**, converging on **0.730**. At the
   week's end the cohort stands at 0.600 × 0.331 = **0.199** of true cases and 0.730 × 0.810 = **0.591** of
   true deaths already reported. All are plausible: the case figure at `+1` (0.496) is below the stock-wide
   rate because a two-week-old cohort is still filling in, and nothing exceeds its asymptote.
4. **Late reporting ↔ numbers.** The late reports arriving inside the horizon intervals are part of the
   reported counts in §3.1. §7's `late_report_fraction` of **0.496** says that roughly half of the week-47
   cohort's eventual confirmations print inside the `+1` leg as ordinary backfill, which is already the
   dominant part of that leg's 551. **No extra backlog allowance is added this round** — last round's +8 for
   Nord-Ubangi's 51 blocked samples is removed because the block cleared (eight analyses in progress,
   16 November) and nationally the samples-to-suspects ratio is still in surplus (1.226), so there is no
   deferral stock. In its place, the **+6 Haut-Uélé and +3 Tshopo re-basing** in §3.5 is the explicit
   assumption that those provinces' suppressed prints return, and §7 names exactly the same two provinces
   (plus Bas-Uélé) as the open drag channels — the two deliverables carry one assumption, not two. The
   recent flattening (458 → 442 → 445) is read in light of §7: because the §7 case curve was **held
   constant** rather than accelerated or decelerated, the flattening cannot be attributed to a changing
   backfill, which is why §3.2 reads it as a real stall in the decline rather than as a reporting artefact.
5. **Spillover ↔ the rest.** The spillover file uses the **same anchor (2026-11-20)** and the same hotspot
   read. The §3.5 component model feeds each neighbour directly: the **Ituri −3%/week** path pulls the
   Uganda-facing hazard down, but **Aru's reactivation on 17 November** and **Mutwanga's activity to
   20 November** (a North Kivu zone, in the component the model *raises*) pull it back up, which is why
   Uganda nets **+2% (0.300 → 0.305)** rather than falling with Ituri; the **Haut-Uélé component, re-based
   upward precisely because its surveillance has failed**, is why **South Sudan rises most (+9%)** — the
   same evidence that forces the re-basing in §3.5 forces the hazard up in §5; the **Bas-Uélé + Ubangis
   component, whose Nord-Ubangi laboratory block cleared and which is now ten days case-free**, is why
   **CAR falls (−5%)**, reversing last round's rise; **Tshopo's small re-based level** is interior and bears
   on no neighbour; and **South Kivu's `ended` status** is why Rwanda, Burundi and Tanzania stay low, with
   Burundi nudged up only on the executed 1 019-person repatriation corridor. The §4 regime mass feeds the
   spillover tails qualitatively: with case `reacceleration` at 0.26–0.36 and `plateau` at 0.07–0.12, the
   hazards are **not** cut at the rate a monotonically declining epidemic would justify — which is why the
   two largest neighbours' probabilities moved *up* this round despite a nominally declining median path.

## 9. Self-check

* **Files written** (none overwrites a previous round):
  `forecasts/all/numbers/2026-11-24.csv` (**16** rows), `forecasts/all/turning_points/2026-11-24.csv`
  (**40**), `forecasts/all/spread/2026-11-24.csv` (**80**), `forecasts/all/underreporting/2026-11-24.csv`
  (**6**), `forecasts/all/future_underreporting/2026-11-24.csv` (**18**).
* **Shared frame identical everywhere:** `forecast_date` 2026-11-24; `anchor_date` 2026-11-20;
  `days_from_anchor` 9 / 16 / 23 / 30; `horizon_date` 2026-11-29 / 12-06 / 12-13 / 12-20;
  `current_week_ending` 2026-11-22 with `horizon_week_ending` = the same four dates.
* **Numbers:** interval ladders ascending at every row; cumulative ≥ anchor (min 12 182 > 11 762 for cases;
  5 993 > 5 775 for deaths) and non-decreasing across horizons at every quantile (e.g. cases lo90
  12 182 ≤ 12 478 ≤ 12 749 ≤ 12 998; hi90 12 500 ≤ 13 132 ≤ 13 803 ≤ 14 509; deaths lo90
  5 993 ≤ 6 144 ≤ 6 281 ≤ 6 407; hi90 6 240 ≤ 6 640 ≤ 7 068 ≤ 7 521); `+1` cumulative = anchor + `+1` new
  at **every** quantile by construction (11 762 + 420 = 12 182 … 11 762 + 738 = 12 500); all values
  non-negative integers.
* **Turning points:** `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` at all eight metric × horizon cells
  (cases: 0.13+0.87, 0.17+0.83, 0.21+0.79, 0.23+0.77 with 0.07+0.44+0.36 = 0.87, 0.10+0.42+0.31 = 0.83,
  0.11+0.40+0.28 = 0.79, 0.12+0.39+0.26 = 0.77; deaths: 0.12+0.88, 0.18+0.82, 0.22+0.78, 0.26+0.74 with
  0.07+0.46+0.35 = 0.88, 0.09+0.42+0.31 = 0.82, 0.12+0.39+0.27 = 0.78, 0.13+0.36+0.25 = 0.74). Regimes are
  defined on **new** cases and **new** deaths; each metric uses its own series; probabilities come from the
  Numbers distribution and are non-monotone where the arithmetic makes them so.
* **Spillover:** non-decreasing across `+1..+4` for all 20 series; `local_transmission ≤ imported_case`
  everywhere (tightest: Uganda `+4` 0.101 ≤ 0.305); `ANY_NEIGHBOUR` within bounds at all eight cells
  (imported `+4`: 0.305 ≤ 0.539 ≤ 0.910; local `+4`: 0.101 ≤ 0.241 ≤ 0.345).
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` with bounds swapped, verified at the median and at lo90/hi90 for both metrics.
* **Late reporting:** medians satisfy both identities (cases 0.496+0.144+0.019+0.005+0.005 = 0.669;
  deaths 0.134+0.028+0.013+0.007+0.008 = 0.190); `still_unreported` non-increasing in *k* at every quantile
  level and never above `unreported_this_week`; all fractions in [0, 1].
* **Traceability:** every current-outbreak figure in this file traces to a repository file named in §1, and
  every CSV value traces to the arithmetic shown in §3.5–§3.7 (Numbers), §4 (turning points), §5
  (spillover), §6 (underreporting) or §7 (late reporting).
