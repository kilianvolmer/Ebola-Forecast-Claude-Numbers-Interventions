# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-08-18

One coherent pass covering reported case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting. Repository data only.
The companion `reasoning/2026-08-11_all-forecast.md` was read as a prior and is explicitly scored
against below (§3.3); it was not copied. Its central judgement — a **high flat plateau with a slight
upward tilt** — is *upgraded* by the 8–15 August data to **continued growth with a partly
ascertainment-driven component**, which is a different conclusion reached for partly different
reasons.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths, recoveries, isolation load, 2026-05-14 → 2026-08-15. New rows this round: 08-09 **4 381/2 011**, 08-10 **4 449/2 061**, 08-11 **4 566/2 128** (isolation 570), 08-12 **4 665/·**, 08-13 **4 727/·**, 08-14 **4 843/·**, 08-15 **4 945/2 325/1 040** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: GitHub series `latest_date 2026-08-11, latest_value 4 566/2 128/918/570`; `insp_fallback` for **2026-08-15** (INSP SitRep **N°093**, `sitrep-n093-mvebdb-15-08-2026`, cases 4 945, deaths 2 325, recoveries 1 040) and `insp_gap_fallbacks` for 08-12 (N°090), 08-13 (N°091), 08-14 (N°092). **Column-assignment fault identified**: for 08-12/13/14 the fallback puts 2 184 / 2 214 / 2 272 under `national_cumulative_recovered_cases` and 634 / 749 / 777 under `national_cumulative_confirmed_deaths`; the INSP narrative shows the first triple is the **death** series (see §2) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at 20 since 2026-06-21. **No new rows this round** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot 2026-07-21 and 2026-07-28, identical: 20 confirmed, 2 deaths, 18 recoveries, 0 admissions, 0 contacts under follow-up, 831 listed / 821 completed, 15 imported + 5 local, **2 482 persons tested**, 5 465 travellers screened |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 670-678, status **active**, last confirmed case **2026-08-15**) with the full INSP N°086–N°093 and Africa CDC No. 83–No. 85 daily narrative; **Uganda country record (l. 3049-3057, status `ended`, last case 2026-06-21)**; France (10815, `silent`) and Germany (12846) medevac records; province records Ituri (1348, 08-15), North Kivu (4212, 08-15), Haut-Uélé (11388, 08-15), Tshopo (11738, 08-14), South Kivu (6463, `ended`), **Bas Uélé (13190-13198, new sixth province, first case 08-01, last 08-12)**; health-zone records Aru (6999, **08-09**), Tchomia (9598, **08-13**), Beni (7696, 08-15), Katwa (4983, 08-15), Butembo (4570, 08-15), Nia-Nia (10155, 08-15), Isiro (12696, 08-15), Wamba (11090, 08-14), Pawa (12410, 08-13), Boma Mangbetu (12523, 08-12), Gombari (13116, 08-05), Bafwasende (13143, 08-05), **Buta (13211, 08-12)**, **Tshopo HZ (13253, new 08-13)**, Mahagi (12297, 07-27), Ariwara (11973, 07-20, `silent`), Goma (5141, `ended`) |
| `data/context-summaries/context_summary.json` | Laboratory & positivity record (l. 6596-6600, through **11 Aug**); alert-management record (5476… → 6027-6031, through **15 Aug**); points-of-entry record (4861-4865, through **15 Aug**); data-provisionality/harmonisation record (3843-3847, through **15 Aug**); epidemic-trajectory record (16626-16630, INSP for **14 Aug**); contact-identification gap (20722-20726, Africa CDC **10 Aug**); regional readiness tiers (5109-5113, WHO 2 Aug); post-mortem-swab refusal record (10922-10926, through 11 Aug); Haut-Uélé IPC/logistics (20821-20825, 20843-20847), Bas-Uele non-reporting (20870-20874), North Kivu security/community records (20745-20749, 20772-20776, 20902-20906, 20958-20962), Bafwasende insecurity (20941-20945), Tshopo logistics (20975-20979) |
| `data/npi-summaries/npi_summary.json` | Contact follow-up record (l. 1172-1175, through **15 Aug**: 85.3%, 20 791 of 24 383); isolation/bed record (3852-3855, through **15 Aug**: Ituri 548 of 991 beds, North Kivu 170 of 206) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS (l. 3668-3671, **60 participants** on 5 Aug) and EBO-PEP (3854-3857, **41** on 5 Aug); CTE capacity record (849-852, through 15 Aug, Ituri 991 beds, new CTE Mongbwalu, Pawa in-hospital lethality 82.4%); records to l. 4851 (15 Aug logistics) — **no vaccination data reported at all** |
| `data/*-summaries/screened_reports.json` | Report inventory: INSP dailies to **2026-08-15** (screened 08-17), Africa CDC briefs to **2026-08-09** (screened 08-14), latest **AfroWHO weekly = 2026-08-02** (screened 08-07) — all AfroWHO weeklies fall on Sundays, re-verifying the Sunday reporting week |
| `forecasts/all/*/2026-08-11.csv`, `reasoning/2026-08-11_all-forecast.md` | Prior round: schema, row structure and calibration scoring |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-08-18** (run context; no clock available). 2026-08-18 is a Tuesday.
* **Affected set = {DRC} only**, unchanged. The spread file holds exactly four country records:
  DRC (`active`), **Uganda (`ended`, last confirmed case 2026-06-21, outbreak declared over
  28 July 2026, 42 days elapsed as of WHO's 2 August weekly, no contact under follow-up)**, France
  (`silent`, imported responder) and Germany (medevacked aid worker). Africa CDC's briefs No. 82 and
  No. 83 (7 and 8 August) retain Uganda "only as a historical continental total … excluded from DRC
  operational indicators". Uganda's risk therefore lives in exactly one file, `spread`, as the
  highest-probability **neighbour**; France and Germany stay excluded as medevac-only imports.
* `anchor_date` = **2026-08-15**; DRC anchor **4 945 cumulative confirmed cases, 2 325 confirmed
  deaths** (crude CFR 47.0%), 1 040 recoveries, **6 affected provinces**, **55 of 151 health zones
  (36.4%)** and 246 of 3 104 health areas.
  * **In-repo reconciliation, item 1 (the daily file's death column).** `DRC_numerical_data_daily.csv`
    carries deaths of **634 / 749 / 777** for 08-12/13/14 — impossible, since deaths stood at 2 128 on
    08-11 and 2 325 on 08-15. The metadata's `insp_gap_fallbacks` show why: for those three days the
    extractor assigned **2 184 / 2 214 / 2 272** to `national_cumulative_recovered_cases` and the other
    triple to `national_cumulative_confirmed_deaths`. The INSP narrative settles it: N°090 (12 Aug)
    "**4 665** confirmed cases and **2 184** confirmed deaths (case fatality **46.8%**)" —
    2 184/4 665 = 46.82% ✓; N°091 (13 Aug) "**4 727** / **2 214** (46.8%)" — 2 214/4 727 = 46.83% ✓;
    N°092 (14 Aug) "**4 843** / **2 272** (46.9%)" — 2 272/4 843 = 46.91% ✓. National MoH (INSP)
    outranks the derived aggregator, so the death series used here is 2 184 / 2 214 / 2 272, and the
    recovery figures 634/749/777 are discarded as mis-parsed (recoveries ran 918 on 11 Aug → 1 040 on
    15 Aug).
  * **Item 2 (date alignment).** The prior round showed the CSV row labelled 08-08 carries N°085's
    **reporting day of 7 August** (4 209/1 916). That one-day offset does **not** persist: N°087 for
    the reporting day of 9 August gives 4 381/2 011, matching the CSV row dated 08-09; N°088 (10 Aug)
    4 449/2 061 = row 08-10; N°089 (11 Aug) 4 566/2 128 = row 08-11; and the four fallback rows are
    keyed directly to sitreps N°090–N°093 of 12–15 August. The one casualty is the reporting day of
    **8 August** (4 294/1 960, N°086 and Africa CDC No. 83), which has **no CSV row**; it is taken
    from the narrative. Every early-August row was re-verified: 08-02 3 802/1 707 (N°080) ✓,
    08-03 3 874/1 751 (N°081) ✓, 08-04 3 973/1 801 (N°082) ✓; the broken 08-05/08-06 rows are again
    replaced by N°083 = 4 053/1 850 and N°084 = 4 120/1 887.
  * Anchor arithmetic closes: N°092 4 843 + 101 new + 1 late Makiso-Kisangani case (a footnote in
    N°093 explains the cumulative rising by 102 against 101 notified) = **4 945** ✓;
    2 272 + 53 = **2 325** ✓; 2 325/4 945 = **47.02%**, INSP's stated 47.0% ✓.
* Reporting week ends **Sunday**, re-verified from the AfroWHO weekly series
  (05-24, 05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, 07-19, 07-26, **08-02** — all 7 days apart).
* Horizons = next four Sunday week-endings on/after 2026-08-18, `days_from_anchor` from 08-15:
  **+1 2026-08-23 (8 d), +2 2026-08-30 (15 d), +3 2026-09-06 (22 d), +4 2026-09-13 (29 d)**.
  `+0` = `anchor_date`, so cumulative = anchor + running sum of the "new" legs. **The +1 leg spans
  8 days** (16–23 August) because the anchor falls on a Saturday; +2, +3 and +4 span 7 days each.
* `current_week_ending` = **2026-08-16** (epidemiological week 33, 10–16 August). It is the most
  recent *completed* reporting week as of the forecast date, and **six of its seven days**
  (10–15 August) are covered by the repo; **16 August is absent** (N°094 would be published ~17 August
  and screened ~18 August). That right-truncation is what §7 quantifies.
* Neighbour set (10) = mandated 9 + Uganda: **Uganda, South Sudan, Rwanda, Central African Republic,
  Burundi, Kenya, Republic of the Congo, Tanzania, Zambia, Angola**, plus `ANY_NEIGHBOUR`.
  `source_countries` = `DRC`.

## 3. Numbers (`forecasts/all/numbers/2026-08-18.csv`)

### 3.1 Weekly (Sunday) series rebuilt from the daily file + INSP narrative

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 06-28 | 26 | 1 307 (WHO) | 377 (WHO) | 259 | 110 | 0.42 |
| 07-05 | 27 | 1 624 | 521 | 317 | 144 | 0.45 |
| 07-12 | 28 | 1 963 | 719 | 339 | 198 | 0.584 |
| 07-19 | 29 | 2 423 | 967 | 460 | 248 | 0.539 |
| 07-26 | 30 | 3 262 | 1 437 | 839 (clean 567) | 470 (clean 296) | 0.522 |
| 08-02 | 31 | 3 802 | 1 707 | 540 | 270 | 0.500 |
| 08-09 | 32 | 4 381 | 2 011 | **579** | **304** | **0.525** |
| **08-16** | **33** | 4 945 *(6 of 7 days)* | 2 325 *(6 of 7 days)* | **564 → ≈655 (7-day)** | **314 → ≈365** | **0.557** |

Week 32 day by day, from the INSP narrative: 3 Aug +72, 4 Aug +99, 5 Aug +80, 6 Aug +67, 7 Aug +89,
8 Aug +85 (Ituri 68, NK 10, HU 7), 9 Aug +87 (Ituri 57, NK 15, HU 15). Sum
72+99+80+67+89+85+87 = **579** = 4 381 − 3 802 ✓ exactly.
Week 33 day by day: 10 Aug +68 (Ituri 53, NK 15, **Haut-Uélé transmitted no data**), 11 Aug +118
(Ituri 98, NK 18, HU 2 — INSP: "the highest daily number of confirmations since the beginning of the
outbreak"), 12 Aug +100 (Ituri 67, NK 25, HU 6, Tshopo 1, **Bas Uélé 1**), 13 Aug +62 (Ituri 41,
NK 16, HU 4, Tshopo 1), 14 Aug +116 (Ituri 85, NK 19, HU 12), 15 Aug +101 (Ituri 89, NK 8, HU 3,
Tshopo 1). Cumulative difference 4 945 − 4 381 = **564** over six days = **94.0 cases/day**
(the 1-case gap against the notified 565 is the Makiso reconciliation).
Deaths, week 33, from cumulative differences: 10 Aug +50, 11 Aug +67, 12 Aug +56, 13 Aug +30,
14 Aug +58, 15 Aug +53 = **314** over six days = **52.3 deaths/day**.
Grossing to seven days: 564 × 7/6 = **658** cases and 314 × 7/6 = **366** deaths. The trailing-7-day
total (9–15 August) is 4 945 − 4 294 = **651** cases and 2 325 − 1 960 = **365** deaths. The two
methods bracket the week; **the week-33 nowcast adopted is 655 cases and 365 deaths.**

### 3.2 Artifact separation — what is real growth and what is more testing

* **Cases in week 33 are internally clean.** Every day's cumulative difference matches the notified
  count to within one case (the single Makiso-Kisangani correction). No block reconciliation of the
  22-July type (+272/+174) occurred.
* **But testing volume expanded sharply.** Samples analysed nationally and positivity:
  326 / 89 = **27.3%** (7 Aug), 400 / 85 = **21.3%** (8 Aug), 405 / 87 = **21.5%** (9 Aug),
  376 / 78 = **20.7%** (10 Aug), 516 / 118 = **22.9%** (11 Aug). Volume is up **+23% to +58%** on
  7 August while positivity is **down about a fifth**. Since counts = volume × positivity, a
  material share of the reported rise is **improved ascertainment**, not extra incidence. The same
  signal appears on the alert side (alerts recorded 1 318 on 7 Aug → 1 426, 1 605, 1 542, 1 531,
  1 679, 1 699, **1 730** on 15 Aug) and in contact listing (contacts under follow-up 16 183 on
  9 Aug → 16 862, 20 728, 20 740, 21 926, 16 802, **24 383** on 15 Aug, +45% in six days).
* **Yet the clinical load is genuinely rising too, so it is not only paper.** Ituri transit/treatment
  admissions ran 78, 52, 83, 108, 88, **116** on 10–15 August; Ituri occupancy rose 375 → 438 → 528
  → 545 → **548** patients even as installed capacity grew 845 → 973 → 985 → **991** beds; North Kivu
  holds 170 patients on 206 beds with **suspected-case beds at 100%** and suspects of Butembo,
  Masereka, Vuhovi and Kalunguta isolated in facilities that are not transit centres.
* **Deaths carry modest backfill.** +22 retrospective deaths on 6 August (15 notified, cumulative
  +37), +15 on 8 August (29 notified, cumulative +44), +3 on 12 August (53 notified, cumulative +56).
  A separate allocation backlog is growing: **84** Ituri treatment-centre deaths awaiting allocation
  by health zone on 12 August, **98** on 13 August, **130** on 15 August. Death intervals are
  therefore widened relative to case intervals.
* **The prior round is scored.** `reasoning/2026-08-11_all-forecast.md` nowcast week 32 at 570 cases /
  293 deaths against the realised **579 / 304** — within 2% and 4%. Its +1 leg (8–16 August, 9 days)
  had median **750**, 50% 645–863, 90% 480–1 065; the realised 8–15 August is **736** and adding an
  estimated 16 August at 94/day gives ≈**830**, above the median but inside the 50% band. So the
  prior's level was good and its *direction* (flat) too conservative. This round therefore keeps the
  prior's method and lifts the growth term.

### 3.3 Growth, doubling time, Rt proxy

* 1-week: 655/579 = **1.131/week** → r = ln(1.131)/7 = 0.12310/7 = **+0.01759/day**,
  doubling 0.6931/0.01759 = **39.4 d**.
* 2-week (against week 31's WHO-certified 540): (655/540)^(1/2) = 1.2130^0.5 = **1.1014/week** →
  r = ln(1.1014)/7 = **+0.01380/day**.
* 3-week (against clean week 30, 567): (655/567)^(1/3) = 1.1552^(1/3) = **1.0493/week** →
  r = ln(1.0493)/7 = **+0.00688/day**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  r = 0.01759 → (1.09499)^2.778 = **1.29**; r = 0.01380 → (1.07452)^2.778 = **1.22**;
  r = 0.00688 → (1.03713)^2.778 = **1.11**.
  **Rt now sits clearly above 1 (1.11–1.29)** against 1.01–1.16 last round and 0.91–1.12 the round
  before. On the reported series the epidemic has re-accelerated.
* Adjustment for the ascertainment component. If positivity is taken as the transmission-intensity
  proxy, the 7 Aug → 8–11 Aug step is 27.3% → 21.6% mean, i.e. −21%, while counts rose +15%; the
  product decomposition says roughly **half** of the +13.1% weekly rise in counts is extra testing.
  The blend adopted for the central path is therefore **r ≈ +0.009/day at the anchor
  (≈ ×1.065/week)**, decaying to ≈ ×0.97/week by +4 as the response matures (beds +18%, contacts
  +45%, new CTE Mongbwalu, Ituri follow-up at its outbreak best), not the raw ×1.13.

What supports continued growth:
1. **Geographic diffusion resumed.** A **sixth province, Bas Uélé**, became affected on 12 August
   (Buta health zone, one confirmed case, **symptom onset 1 August, confirmed only on 12 August** as
   a community death by post-mortem swab, route of introduction not stated), and a new health zone,
   **Tshopo HZ**, on 13 August, taking the country from 53 of 140 to **55 of 151** health zones.
2. **North Kivu has reversed last round's read.** Daily 15, 18, 25, 16, 19, 8 = 101 in six days
   ⇒ ≈**118/week**, a new provincial high after 101 (wk 31, then its record) and ≈80 (wk 32). Its
   suspected-case beds are full, two safe burials failed at Kitovo and Butuhe (11 Aug), a positive
   body was removed by the community at Misebere/Katwa on 10 and 11 August, a body bag was refused
   at Kazebere (14 Aug), a rumour of "infected Ebola tablets" persists at Katwa (15 Aug), the police
   assigned to the Katwa and Kitatumba treatment centres are unpaid (12, 14 and 15 Aug), and a health
   centre had to be secured against arson (9 Aug).
3. **Ituri is running the epidemic again.** Daily 53, 98, 67, 41, 85, 89 = 433 in six days
   ⇒ ≈**505/week** against ≈446 in week 32 and ≈423 in week 31. Ituri supplied 88.1% of the day's
   confirmations on 15 August.
4. **Case investigation is failing where it matters most.** INSP cites addresses that could not be
   found as the reason why only **23 of 115 rings** could be opened in Ituri on 14 August and
   **21 of 171** on 15 August; "weak escalation of alerts" and "weak listing and follow-up of
   contacts around confirmed cases" remain standing surveillance challenges.
5. **Haut-Uélé remains structurally uncovered.** One of 13 planned laboratories; contact follow-up
   **61.8%** on 15 August with four health zones not reporting; IPC scores 29–68% with proven
   exposure risk in six structures; in-hospital lethality **82.4% at Pawa** and 51% at Isiro; the
   Wamba transitional isolation centre exceeding **four times** its capacity; hygiene-kit and fuel
   stockouts, the Red Cross suspended for a day at Wamba (11 Aug), no permanent vehicle for burial
   teams; and only 10 of 38 priority points of entry activated, six of them silenced by a provider
   strike on 15 August.
6. **INSP's own assessment (14 August):** transmission "remains active", Ituri the epicentre with the
   widest expansion (28 of 36 health zones), and "strengthening of the priority interventions …
   remains essential to interrupt the transmission chains rapidly".

What caps the median below the raw ×1.13:
* **Testing/ascertainment expansion** (§3.2) — the dominant offset.
* **Contact follow-up crossed its threshold for the first time**: 85.3% on 15 August
  (20 791 of 24 383), with **Ituri at 89.8% (13 582/15 126)** and Tshopo 100%; the series ran 83.4,
  84.6, 86.7, 82.7, 82.4, 84.2, 82.6, 83.2, **85.3%** on 7–15 August.
* **Capacity is no longer binding in the epicentre**: Ituri 548 patients on **991 beds (55.3%)**, a
  new CTE inaugurated at Mongbwalu (14 Aug), 30 of 32 ambulances available with 28 of 28 trips
  successful (15 Aug).
* **Haut-Uélé's own weekly count fell**: 2, 6, 4, 12, 3 over five reported days ⇒ ≈**36/week**
  against ≈45 in week 32 (one missing day, so read cautiously).
* **No pharmaceutical effect.** PARTNERS had **60** participants on 5 August and EBO-PEP **41** —
  101 against 4 945 cases (**2.0%**) — the newest figures in the repo; there is no licensed BDBV
  vaccine and INSP reports **no vaccination data at all**. Nothing in this forecast is attributed to
  a product.

### 3.4 Central path — component model

Weekly components at week 33 (7-day grossed) and their forward multipliers:

| Component | wk 32 | wk 33 (est.) | ×wk34 | ×wk35 | ×wk36 | ×wk37 | wk34–37 |
|---|---|---|---|---|---|---|---|
| Ituri | ≈446 | **505** | 1.03 | 1.01 | 0.99 | 0.96 | 520, 525, 520, 499 |
| North Kivu | ≈80 | **118** | 1.05 | 1.02 | 1.00 | 0.97 | 124, 126, 126, 122 |
| Haut-Uélé | ≈45 | **36** | 1.12 | 1.10 | 1.08 | 1.05 | 40, 44, 48, 50 |
| Tshopo + Bas Uélé | ≈3 | **5** | — | — | — | — | 7, 9, 11, 13 |
| **Total (notification basis)** | ≈574 | **664** | | | | | **691, 704, 705, 684** |

(The component total 664 sits 1.4% above the top-down nowcast 655; the difference is the missing
Haut-Uélé day of 10 August and is absorbed in the rounding below.)

Episodic retrospective backfill allowance **+10/week**, unchanged from the prior round: documented
case backfills 17 Jun – 15 Aug (DHIS2 clean-up 17 Jun; WHO reallocation of 77 cases 5 Jul; +272 on
22 Jul; Haut-Uélé 16 → 38 on 25 Jul; Katwa +6 on 2 Aug; Makiso +1 on 15 Aug) ≈ 356 over ~8.5 weeks
≈ 42/week, but only **one** case in the last 24 days, so the allowance stays low and the residual
expectation is carried in the upper interval leg instead.

⇒ weekly path 701, 714, 715, 694. Top-down cross-check at ×1.065, ×1.02, ×1.00, ×0.97 from 655:
698, 712, 712, 691. The two converge within 0.5%. **Adopted weekly medians: 700, 715, 715, 695.**

Mapping onto the horizons (the +1 leg is 8 days, 16–23 August):
* +1 = residual of week 33 (16 August alone, at 94.0/day ≈ **94**) + week 34 (**700**) = 794 → **795**.
* +2 = week 35 = **715**; +3 = week 36 = **715**; +4 = week 37 = **695**.
* Daily-rate check: 795/8 = 99.4/day, 715/7 = 102.1/day, 695/7 = 99.3/day against the current
  94.0/day — a further ~6–9% step then flat, internally consistent.

Cumulative: 4 945 + 795 = **5 740**; + 715 = **6 455**; + 715 = **7 170**; + 695 = **7 865**.
Weekly-equivalent ratios against the current 655: 700/655 = 1.069, 1.092, 1.092, 1.061 — **continued
growth for two weeks, then a flat top**. No turning point is imposed; §4 gives peak_decline only
0.06 at +1.

### 3.5 Deaths (data-estimated CFR, lagging cases)

Weekly deaths ÷ weekly new cases: 0.584 (wk28), 0.539 (wk29), 0.522 clean (wk30), 0.500 (wk31),
**0.525** (wk32), **0.557** (wk33 est.) — a three-week upward drift. Cumulative CFR 44.1% (26 Jul)
→ 44.9% (2 Aug) → 45.9% (9 Aug) → **47.0%** (15 Aug). Known-outcome CFR = 2 325/(2 325 + 1 040) =
**69.1%**. Africa CDC (7 Aug) puts provincial CFR from 33.3% (South Kivu) to **67.0%** (North Kivu);
Bas Uélé stands at 1/1 = 100.0%. Community deaths were **28 of 53 (52.8%)** on 12 August,
**14 of 30 (46.7%)** on 13 August, **38 of 58 (65.5%)** on 14 August and 33 confirmed community
deaths on 15 August; safe burials covered 66 of 82 death alerts (80.5%) on 8 August, 76 of 85
(89.4%) on 9, 70 of 92 (76.1%) on 10 and 59 of 64 (92.1%) on 11 August.

Path: **0.550, 0.545, 0.535, 0.525** — near-flat with a slight easing. Justification: the observed
three-week drift is upward (0.500 → 0.525 → 0.557) and Haut-Uélé's lethal, badly covered share is
rising (Pawa 82.4%, Isiro 51%), which argues against a fall; but the case denominator is being
inflated by the testing expansion (positivity 27.3% → 21–23%), which mechanically pushes the ratio
down, and Ituri's follow-up at 89.8% with 445 free beds should shorten presentation delay.

New deaths: 795 × 0.550 = **437**; 715 × 0.545 = **390**; 715 × 0.535 = **382**;
695 × 0.525 = **365**. Cumulative **2 762, 3 152, 3 534, 3 899**; cumulative CFR
2 762/5 740 = **48.1%** → 3 152/6 455 = **48.8%** → 3 534/7 170 = **49.3%** →
3 899/7 865 = **49.6%** — increments of +1.1, +0.7, +0.5, +0.3 points, a decelerating continuation of
the observed 44.9 → 45.9 → 47.0% rise. The rise is arithmetically forced because the weekly ratio
(≈0.53–0.55) sits above the cumulative CFR (0.470) and therefore drags it upward.

### 3.6 Intervals

Bands are placed on the cumulative **increment**, so every cumulative quantile is ≥ the anchor and
monotone in horizon. Relative to the prior round they are **narrower at +1** (only one of the week's
seven days is missing, against two last round, and the direction of travel is now unambiguous with
all three growth windows positive) and of **similar width from +2 onward** (the new
ascertainment-versus-incidence ambiguity replaces last round's directional ambiguity as the dominant
uncertainty).

Increment multipliers — 90%: [0.70, 1.38], [0.62, 1.52], [0.55, 1.64], [0.49, 1.76];
50%: [0.89, 1.12], [0.84, 1.18], [0.80, 1.23], [0.76, 1.28].
Worked example at +4, where the median increment is 2 920 cases:
lo90 = 4 945 + 0.49 × 2 920 = 4 945 + 1 431 = **6 376**; lo50 = 4 945 + 0.76 × 2 920 = **7 164**;
hi50 = 4 945 + 1.28 × 2 920 = **8 683**; hi90 = 4 945 + 1.76 × 2 920 = **10 084**.

Weekly-new legs compound week-on-week ratio uncertainty (observed clean ratios 1.069, 1.357, 1.233,
0.952, 1.072, 1.131, plus the reported-basis extremes 1.82 and 0.64 produced by the July backfill),
giving +4 weekly new cases **299–1 223**: a genuine sustained decline sits inside the lower 90% leg
and a Bas Uélé/Haut-Uélé/North Kivu-driven rebound inside the upper.
Death bands combine the case bands with a weekly death:case range of **0.40–0.65** (90%) and
0.48–0.60 (50%) and are widened relative to cases for the demonstrated retrospective death events
(+22 on 6 Aug, +15 on 8 Aug) and the 130 unallocated Ituri treatment-centre deaths. Implied
cumulative CFR at matching quantile pairs: +1 47.0 / 47.6 / 48.1 / 48.6 / 49.7%;
+4 lo90 2 948/6 376 = **46.2%**, lo50 47.8%, median 49.6%, hi50 52.0%, hi90 5 640/10 084 = **55.9%**
— in band at every horizon, bracketing the observed 47.0% and inside the envelope the outbreak has
shown (provincial CFRs 33.3–68.8%, known-outcome 69.1%).

## 4. Turning points (`forecasts/all/turning_points/2026-08-18.csv`)

**Operational classification** (endpoint of +k, not the extreme touched), on weekly reported new
confirmed cases W(+k) against the current W(0) = **655** (the week-33 nowcast):
* `reacceleration`: W(+k) > 1.25 × W(0) = **819** and rising at the endpoint.
* `continued_trend`: W(+k) ∈ [0.95, 1.25] × W(0) = **[622, 819]** with the established
  sustained-transmission-with-growth regime still running at the endpoint.
* `plateau`: W(+k) ∈ [0.85, 1.25] × W(0) = **[557, 819]** with growth stopped / turned over at the
  endpoint and no sustained decline — where up-then-down paths land.
* `peak_decline`: W(+k) < 0.85 × W(0) = **557** with the decline sustained over the final ≥ 2 weeks.

Current regime read: **growth has resumed and strengthened on the reported series**, but roughly half
of it is measurement. Rt proxy 1.11–1.29; the outbreak's highest single day (118 on 11 August); a
sixth province and a 55th health zone; North Kivu at a new provincial high; Ituri back to ~505/week.
Against that, positivity fell about a fifth on 23–58% more samples, contact follow-up crossed 85% for
the first time, and Ituri now has 445 spare beds. So mass concentrates on `continued_trend` at +1 and
+2 and migrates toward `plateau` and then `peak_decline` with horizon, while `reacceleration` is held
distinctly higher than last round because the *observed* regime is itself accelerating.

Artifact vs real turn: the 41-case day of 13 August is **not** read as a turn (the six-day mean is
94.0 and the two adjacent days are 62 and 116 — note the day's *total* was 62); the +22 and +15
retrospective death additions do **not** raise `reacceleration` (they are database events); and the
118-case day of 11 August is discounted, because 516 samples were analysed that day against 326 on
7 August, so part of the record is throughput.

Quantitative tie to §3.6 — probabilities were read off the weekly-new quantile legs and then
discounted for the "sustained"/"rising at the endpoint" qualifiers:
* P(W(+1) > 819 weekly ⇔ 936 over the 8-day leg): legs (0.50, 795), (0.75, 882), (0.95, 1 065) ⇒
  0.75 + 0.20 × (936−882)/(1 065−882) = 0.809 ⇒ P = **0.191**; discounted to **0.16** ✓
* P(W(+2) > 819): legs (0.50, 715), (0.75, 858), (0.95, 1 073) ⇒ 0.50 + 0.25 × 104/143 = 0.682 ⇒
  P = **0.318** → **0.20** ✓
* P(W(+3) > 819): legs (0.50, 715), (0.75, 901) ⇒ 0.640 ⇒ P = **0.360** → **0.22** ✓
* P(W(+4) > 819): legs (0.50, 695), (0.75, 917) ⇒ 0.640 ⇒ P = **0.360** → **0.24** ✓
* P(W(+1) < 557 weekly ⇔ 637 over 8 days): legs (0.05, 572), (0.25, 716) ⇒
  0.05 + 0.20 × 65/144 = **0.140**; discounted hard to **0.06**, because a single low week — the more
  so with one report day still missing — cannot be a *sustained* decline ✓
* P(W(+2) < 557): legs (0.05, 429), (0.25, 593) ⇒ **0.206** → **0.11** ✓
* P(W(+3) < 557): legs (0.25, 551), (0.50, 715) ⇒ **0.259** → **0.17** ✓
* P(W(+4) < 557): legs (0.25, 493), (0.50, 695) ⇒ **0.329** → **0.23** ✓

DRC cases: continued_trend 0.56 / 0.44 / 0.35 / 0.27; plateau 0.22 / 0.25 / 0.26 / 0.26;
peak_decline 0.06 / 0.11 / 0.17 / 0.23; reacceleration 0.16 / 0.20 / 0.22 / 0.24 (each set sums to
1.00; any_substantial_change 0.44 / 0.56 / 0.65 / 0.73).

DRC deaths lag cases (onset-to-death interval, plus the demonstrated retrospective death
harmonisation and the 130 unallocated treatment-centre deaths), so every death
`any_substantial_change` is set strictly below the case value at the same horizon:
0.40 / 0.50 / 0.59 / 0.68 versus 0.44 / 0.56 / 0.65 / 0.73. Allocation: continued_trend
0.60 / 0.50 / 0.41 / 0.32; plateau 0.21 / 0.24 / 0.26 / 0.28; peak_decline 0.05 / 0.09 / 0.14 / 0.19;
reacceleration 0.14 / 0.17 / 0.19 / 0.21. All values interior; the series are point-in-time and are
not required to be monotone (continued_trend falls, the other three rise).

Uganda has no rows: with the outbreak declared over (28 July), 42 days elapsed and zero contacts
under follow-up there is no regime to change; its re-introduction hazard lives entirely in §5.

## 5. Spillover (`forecasts/all/spread/2026-08-18.csv`)

`source_countries = DRC`. Ten neighbours + `ANY_NEIGHBOUR`. Terminal (+4, 29 days) importation
probabilities and their drivers, all in-repo:

* **Uganda 0.310** (prior round 0.290). Realized precedent: 20 confirmed cases, 15 imported, most
  recently a DRC–Uganda truck driver symptomatic 15 June, entering 19 June, isolated 20 June. WHO
  (data 2 Aug) states Uganda "remains at high risk of reintroduction because of the ongoing outbreak
  in the neighbouring Democratic Republic of the Congo, transmission continuing along cross-border
  mobility corridors", naming the Ariwara–Aru–Mahagi corridor towards West Nile and the
  Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert) and Beni–Kasindi routes. The corridor is **more**
  active than last round: **Aru's last confirmed case moved from 5 to 9 August** and **Tchomia's from
  3 to 13 August**, with Beni, Butembo and Katwa all active to 15 August (Mahagi 27 July and Ariwara
  20 July, now `silent`, are the two quiet zones). Traffic is enormous — 216 357 travellers checked
  on 10 August, 209 068 on 11, 158 613 on 12 and 267 847 on 13 August at ~97% screening — but only
  **one of Ituri's eleven strategic points of entry functions without interruption (9.1%)**,
  point-of-entry providers are unpaid in Ituri, North Kivu and Haut-Uélé (a strike silenced six
  Haut-Uélé posts on 15 August), screening is refused in North Kivu and providers assaulted, and
  detection yield is minimal (5–9 alerts a day against a quarter-million travellers, one positive at
  the Pluto point of control on 10 August).
  Base rate: 0 events in the 8 weeks since 21 June ⇒ Jeffreys posterior weekly hazard 0.5/8.5 =
  0.0588 ⇒ over 29 days = 4.14 weeks, 1 − 0.9412^4.14 = **0.222**; lifted for the larger
  (4 945 vs 4 209) and now clearly growing DRC epidemic, for Aru/Tchomia reactivation and for the
  point-of-entry failures, trimmed for hardened controls (the **80-bed Kasenyi CTE inaugurated
  9 August** on the Lake Albert corridor, mobile laboratories at Bwera and Arua under 24 h, the joint
  Kasenyi cross-border laboratory, 831/831 contacts completed) ⇒ **0.310**.
  P(local | imported) ≈ **0.40** (5 local followed 15 imports, against full contact completion)
  ⇒ local 0.124.
* **South Sudan 0.180** (prior 0.170). Haut-Uélé, which borders it, has become established: Isiro
  active to 15 August, Wamba to 14, Pawa to 13, Boma Mangbetu to 12, on 6 of 13 health zones. Its
  weekly count dipped (≈45 → ≈36) but on a day of missing data, and its structural weakness is
  extreme — **1 of 13** planned laboratories, contact follow-up **61.8%** with four health zones not
  reporting, IPC scores 29–68% with proven exposure risk in six structures, in-hospital lethality
  82.4% at Pawa, the Wamba isolation centre at four times capacity, hygiene-kit and fuel stockouts,
  and **10 of 38** priority points of entry activated, at which the province **has never notified a
  single alert**. Offsets: Priority 1B, a completed repeat readiness assessment showing significant
  improvement (19 July), and WHO's 2 August note that regional deployments now include South Sudan.
* **Central African Republic 0.080** (prior 0.055) — **the largest change this round**. **Bas Uélé,
  which borders CAR, became the sixth affected province on 12 August**: one confirmed case in Buta
  health zone, a man in his twenties with **symptom onset 1 August, confirmed only on 12 August** as
  a community death by post-mortem swab, with **no stated route of introduction**. The province then
  carried **every alert indicator as "not available"** on 12, 13 and 14 August — INSP saying
  explicitly that its alert data are unavailable, "so the province's epidemiological picture cannot
  be monitored from the outset of its involvement" — and it has no confirmation capacity of its own
  (its samples were referred to Tshopo from 3 August). An eleven-day silent interval in a
  CAR-adjacent province with no surveillance is a materially higher importation hazard than last
  round's mere sample referrals. Offsets: Priority 2, regional deployment ongoing in CAR.
* **Rwanda 0.075** (prior 0.070). Borders North Kivu, and **North Kivu has reversed**: ≈118 cases in
  week 33, its highest week, with Butembo/Katwa/Beni active to 15 August, suspected-case beds at
  100%, suspects held in non-transit facilities, bodies removed by the community at Katwa, refusals
  of screening at its points of entry and unpaid police at two treatment centres. Offsets: the
  Rwanda-adjacent Goma health zone is `ended` (last case 25 May) and Rwanda completed a repeat
  readiness assessment on 2 August.
* **Burundi 0.042** (prior 0.040). Adjacent South Kivu is `ended` (last case 29 May; 3 positives of
  ~300 samples = 1.0%), but it still held 6–7 suspected cases in isolation at Katana on 14–15 August
  and North Kivu's rebound lifts the Bukavu-bound axis marginally.
* **Republic of the Congo 0.038** (prior 0.032). The Tshopo/Kisangani riverine-urban hub keeps
  extending: **Tshopo health zone newly affected on 13 August** (7 of 23 health zones), growing
  insecurity at Baego in Bafwasende (15 Aug), stockouts of head covers and surgical masks (both at
  zero), 349 kg of chlorine against a 1 800 kg requirement, uncovered mobility needs of 178
  motorcycles and seven vehicles, no alert data transmitted on 13–15 August and no point-of-entry
  data on 14 August, with only 7 of 20 points of control activated (35%) at 57% completeness.
* **Kenya 0.028** (prior 0.026). No DRC land border; exposure via the Mombasa–Kampala corridor and
  air travel, and Uganda is case-free; Kenya completed a repeat readiness assessment (2 Aug) and had
  designated isolation units assessed (12 Jul). Lifted only with the national epidemic.
* **Tanzania 0.021, Zambia 0.013, Angola 0.011** (prior 0.019 / 0.012 / 0.010). No affected zone
  adjacent (South Kivu ended); all three have completed repeat readiness assessments showing
  improvement. Lifted only with the national epidemic.

Hazards are accumulated with weights **0.26 / 0.50 / 0.76 / 1.00**, i.e. days elapsed from the anchor
(8/15/22/29 → 0.276/0.517/0.759/1.000) shaded slightly down at +1 and +2 because the border-adjacent
components (Bas Uélé newly seeded, North Kivu rebounding, Aru/Tchomia reactivating) are growing
rather than constant.

`ANY_NEIGHBOUR = 1 − Π(1 − pᵢ)`: imported **0.192 / 0.344 / 0.481 / 0.588**
(Σpᵢ = 0.208 / 0.401 / 0.607 / 0.798; max pᵢ = 0.081 / 0.155 / 0.236 / 0.310 — the bound
max ≤ ANY ≤ Σ holds at every horizon); local **0.077 / 0.144 / 0.213 / 0.272**
(Σpᵢ = 0.079 / 0.153 / 0.233 / 0.306; max pᵢ = 0.032 / 0.062 / 0.094 / 0.124). Worked example at +4
imported: Π(1−pᵢ) = 0.690 × 0.820 × 0.920 × 0.925 × 0.958 × 0.962 × 0.972 × 0.979 × 0.987 × 0.989 =
0.4122 ⇒ ANY = 0.5878 → 0.588. Every series is non-decreasing, local ≤ imported for each neighbour
and for the aggregate, and all probabilities are interior. Readiness-based dampening is
evidence-based (Priority 1A/1B/2 tiers, 58% average readiness score, 31 of 47 Member States with
updated assessments, six named repeat assessments, named regional deployments); the assumed
*sensitivity of neighbour detection*, which sets the local:imported ratio at 0.40 for Uganda and 0.37
elsewhere, is flagged as a **structural prior**.

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-08-18.csv`)

Signals triangulated for DRC at 2026-08-15:
1. **Observed-vs-plausible CFR.** Reported 2 325/4 945 = **47.0%**; Africa CDC's provincial spread
   (7 Aug) runs 33.3% (South Kivu) to **67.0%** (North Kivu), with Ituri — the best-ascertained
   province (most decentralised laboratories, 991 beds at 55% occupancy, contact follow-up 89.8%) —
   at 41.7% on 2 August. Taking a true CFR of ≈36% and death ascertainment 0.72: true deaths =
   2 325/0.72 = 3 229, true cases = 3 229/0.36 = 8 969, case reporting rate = 4 945/8 969 = **0.551**.
   At 0.75/37% the same arithmetic gives 0.590; at 0.70/35% it gives 0.521. Central ≈ **0.56**.
2. **Contact identification is the binding gap — and it is now quantified.** Africa CDC on 10 August:
   the reported 82.7% follow-up rate covers only the **16 862 currently listed** contacts and not the
   completeness of contact identification, which it puts at **78 000–118 000** expected contacts for
   the 1 958 cases of the previous three weeks; there are about **eight contacts listed per case**
   against a target of 40–60, so true contact-tracing coverage is **12–18% of expected**. INSP's own
   ring metric corroborates it: only **23 of 115 rings** could be opened in Ituri on 14 August
   (20.0%) and **21 of 171** on 15 August (**12.3%**), addresses that could not be found being the
   stated reason.
3. **But ascertainment is improving, which is new.** Samples analysed and confirmations: 326/89
   (27.3%) on 7 August → 400/85 (21.3%), 405/87 (21.5%), 376/78 (20.7%), 516/118 (22.9%) on 8–11
   August — **volume +23% to +58% at about a fifth lower positivity**. Alerts recorded rose
   1 318 → **1 730** (15 Aug); contacts under follow-up 16 183 (9 Aug) → **24 383** (15 Aug, +51%);
   contact follow-up crossed its 85% threshold for the first time (85.3%, Ituri 89.8%, Tshopo 100%);
   and INSP records 94.5% of suspected cases investigated in its 14 August key messages. Ituri also
   relaunched the "silent health zones" of Damas and Kambala for regular data transmission (14 Aug).
4. **Whole provinces still do not report.** **Bas Uélé**, the sixth affected province, carried every
   alert indicator as "not available" on 12, 13 and 14 August, and its single case had **symptom
   onset 1 August and was confirmed only on 12 August** — an eleven-day silent interval in a new
   province. **Tshopo** transmitted no alert data on 13, 14 and 15 August and no point-of-entry data
   on 14 August. **Haut-Uélé** has 1 of 13 planned laboratories, contact follow-up 61.8% with four
   health zones not reporting, and has never notified a single alert at its points of entry.
5. **Alert-side ascertainment remains capped.** Of the validated suspected cases only **334 of 403
   (82.9%)** were investigated on 14 August and **306 of 380 (80.5%)** on 15 August (the 14 August
   key messages claiming 94.5%, above its own surveillance section), on alerts verified at 91.0–91.2%
   in only four of the six affected provinces. "Weak escalation of alerts" is a standing challenge.
6. **Ascertainment at death.** Community deaths were 52.8% (12 Aug), 46.7% (13 Aug) and 65.5%
   (14 Aug) of the day's confirmed deaths, with 33 confirmed community deaths on 15 August; safe
   burials covered 80.5%, 89.4%, 76.1% and 92.1% of death alerts on 8–11 August; earlier, Ituri
   swabbed only 55 of 78 (3 Aug) and 63 of 83 (4 Aug) death alerts. Deaths are frequently the
   detection event and are actively swabbed post mortem, which is why death ascertainment exceeds
   case ascertainment — but bodies are still removed by families (Katwa, 10 and 11 Aug) and body bags
   refused (Kazebere, 14 Aug).
7. **Measured backlog.** Retrospective death additions +22 (6 Aug), +15 (8 Aug), +3 (12 Aug);
   **130 confirmed deaths in Ituri treatment centres still "to be allocated"** by health zone on
   15 August (84 on 12 Aug, 98 on 13 Aug); one Makiso-Kisangani case of 14 August omitted from
   SitRep N°092 and corrected on 15 August; Haut-Uélé's cumulative figures harmonised with the
   provincial team on 12 August.
8. **Access/refusal/security.** Growing insecurity at Baego (Bafwasende, 15 Aug); a North Kivu health
   centre secured against arson (9 Aug); refusals of screening and assaults on providers at North
   Kivu points of entry (from 10 Aug); non-payment of point-of-entry providers in Ituri, North Kivu
   and Haut-Uélé, causing a strike that silenced six Haut-Uélé points of control (15 Aug); only one
   of Ituri's eleven strategic points of entry functioning without interruption.

⇒ **DRC cases reporting_rate 0.575** (50% 0.490–0.660; 90% 0.370–0.780) ⇒ underreporting_rate
**0.425** and factor **1.74** (1.52–2.04; 1.28–2.70). This is a modest *improvement* on the prior
round's 0.550, driven by signal 3 — the expansion of testing volume at falling positivity, the 51%
rise in listed contacts, the first crossing of the 85% follow-up threshold and the 31% rise in alert
volume — and only partly offset by signals 4 and 5.
**DRC deaths reporting_rate 0.715** (0.630–0.790; 0.500–0.885) ⇒ **0.285** and factor **1.40**
(1.27–1.59; 1.13–2.00) — better than cases because deaths are frequently the detection event, capped
well below 1 by signals 6 and 7.

Arithmetic closure: implied true CFR = (2 325/0.715)/(4 945/0.575) = 3 252/8 600 = **37.8%** against
the reported 47.0%, and 0.378 × (0.715/0.575) = 0.378 × 1.243 = **0.470** — the reported CFR is
exactly the true CFR times the death:case ascertainment ratio. That same 1.243 ratio is what makes
the reported CFR path of §3.5 rise rather than sit flat.

Uganda has no rows (no active transmission), so the "Uganda ≤ DRC" constraint is vacuous. Had it
applied, Uganda's reporting rate would be ≈0.90 — far above DRC's — since Uganda tested 2 482 persons
for 20 cases (0.81% positivity) and completed 831/831 contact follow-ups; emitting no Uganda row
avoids writing an inverted pair.

## 7. Late reporting for the 2026-08-16 cohort (`forecasts/all/future_underreporting/2026-08-18.csv`)

Right-truncation for epidemiological week 33 (10–16 August) as seen on 18 August is **smaller than
last round's**: the repo's newest INSP report is N°093 for the reporting day of **15 August**, so
**one of the week's seven days (16 August) is missing**, against two last round. At the observed
94.0 cases/day and 52.3 deaths/day that one day is worth ≈**94 cases and ≈52 deaths**. What is
outstanding:
* the single missing report day (the dominant term, ≈1/7 = 14.3% of the week at face value);
* **no WHO weekly consolidation for the weeks ending 9 or 16 August** (latest AfroWHO weekly =
  2 August, screened 7 August), and WHO consolidations have previously reallocated cases (77 on
  5 July) and quantified batch reporting (272 cases and 174 deaths in the week to 26 July);
* **no Africa CDC brief after the reporting date of 9 August** (screened 14 August), so the last six
  days rest on INSP alone with no second source to reconcile against;
* explicitly pending items: **Bas Uélé** alert indicators "not available" on 12–14 August;
  **Tshopo** no alert data on 13–15 August and no point-of-entry data on 14 August; **Haut-Uélé**
  four health zones not reporting contact data on 15 August and six points of control silenced by the
  provider strike; **130 Ituri treatment-centre deaths still "to be allocated"** by health zone;
* the standing confirmation pipeline: 1 of 13 Haut-Uélé laboratories operational, proximity
  laboratories still missing at Rwampara, Fataki, Bambu-mine, Boga and Mambasa;
* the demonstrated habit of episodic retrospective additions, heavier on deaths (+22 on 6 Aug against
  15 notified, +15 on 8 Aug against 29 notified, +3 on 12 Aug) than on cases (+1 on 15 Aug).

⇒ visible share of the week's *eventual reported* total ≈ **0.80 for cases** (6/7 = 0.857 trimmed for
episodic later additions and for the absent WHO/Africa CDC cross-checks) and ≈ **0.76 for deaths**
(same truncation plus the heavier retrospective death tail and the 130 unallocated CTE deaths).

**Cases.** Eventual reported share of truth = 0.575 (§6) ⇒ visible now = 0.80 × 0.575 = 0.460 ⇒
`unreported_this_week` = **0.540**. Recoverable within four weeks = 0.575 − 0.460 = 0.115, arriving
front-loaded because the single missing daily report is mechanical catch-up rather than laboratory
delay: **0.080 / 0.021 / 0.008 / 0.003** (Σ = 0.112). Residual 0.460 / 0.439 / 0.431 / **0.428**,
against the permanent 0.425 of §6 — the 0.003 gap is backfill expected after +4.
Identity: 0.080 + 0.021 + 0.008 + 0.003 + 0.428 = 0.540 ✓

**Deaths.** Eventual reported share = 0.715 ⇒ visible now = 0.76 × 0.715 = 0.543 ⇒
`unreported_this_week` = **0.457**. Recoverable = 0.715 − 0.543 = 0.172, of which 0.171 within four
weeks: **0.110 / 0.038 / 0.017 / 0.006**; residual 0.347 / 0.309 / 0.292 / **0.286** against the
permanent 0.285 ✓
Identity: 0.110 + 0.038 + 0.017 + 0.006 + 0.286 = 0.457 ✓

`still_unreported_fraction` legs are built by subtracting the same cumulative median backfill path
(cases 0.080/0.101/0.109/0.112; deaths 0.110/0.148/0.165/0.171) from each leg of
`unreported_this_week`, so every leg is non-increasing and the ordering
lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 is preserved at every horizon; all fractions lie in [0, 1] and the
bands are wide (cases `unreported_this_week` 90% 0.360–0.700; deaths 0.270–0.635).

The step **down** from last round's 0.615 to 0.540 for cases is **almost entirely** the change from
two missing report days to one (0.70 → 0.80 visible share), with a small further contribution from
the improvement in the permanent reporting rate (0.550 → 0.575); it is not a claim that the reporting
system has become fast.

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The medians rise for two weeks and then flatten
   (weekly-equivalent ratios 1.069, 1.092, 1.092, 1.061 against the current 655), so
   `continued_trend` is **modal at +1 and +2** (0.56, 0.44), `reacceleration` is held high
   (0.16 → 0.24) because the observed regime is itself accelerating, and `peak_decline` is very small
   near-term (0.06) and grows only with horizon (0.23 at +4). The link is quantitative: peak_decline
   was read off the weekly-new lower legs (P(W(+4) < 557) ≈ 0.33, discounted to 0.23) and
   reacceleration off the upper legs (P(W(+1) > 936 over 8 days) ≈ 0.19, discounted to 0.16).
   **Changed:** the first draft carried the raw ×1.13/week growth and a reacceleration-heavy regime
   split. Both were trimmed once the laboratory record was assembled and showed volume up 23–58% at
   about a fifth lower positivity — roughly half of the reported acceleration is ascertainment. The
   growth term was cut from ×1.13 to ×1.065 and `reacceleration` from 0.22 to 0.16 at +1, while
   `plateau` was lifted at +3/+4 to match the flat top of the median path.
2. **Numbers ↔ underreporting.** The reporting rate **improved** (0.550 → 0.575 cases,
   0.690 → 0.715 deaths), which is why the +1 band is **narrower** than last round's on the
   increment scale; but the 90% reporting-rate band is still wide (0.370–0.780, factor 1.28–2.70),
   which is why the +2..+4 cumulative bands stay wide and right-skewed (+4 cases 6 376–10 084). The
   forecast CFR path (48.1 → 49.6% cumulative, 0.525–0.550 weekly) is the direct reported-CFR
   consequence of the 0.575 case / 0.715 death reporting-rate pair, whose implied true CFR is 37.8%:
   0.378 × (0.715/0.575) = 0.470 = the observed 47.0% exactly. A flat-47% CFR path would contradict
   that pair. **Changed:** the case reporting rate was first drafted unchanged at 0.550; it was
   raised to 0.575 after the testing-volume/positivity decomposition and the +51% rise in listed
   contacts were assembled, and the numbers' +1 interval was correspondingly tightened.
3. **Late reporting ↔ underreporting.** `still_unreported_+4` (cases 0.428, deaths 0.286) sits just
   above the permanent `underreporting_rate` (0.425, 0.285) — same order and ≥, as instructed. The
   recoverable backfill (0.115 cases, 0.172 deaths) is counted once, as delay, never as permanent
   undercount; the residual is constructed to converge on §6 by design. The fall from last round's
   0.615 to 0.540 for cases is the one-missing-day arithmetic (0.70 → 0.80 visible share), not a
   change in the permanent undercount, which itself moved only 0.450 → 0.425.
4. **Late reporting ↔ numbers.** `unreported_this_week` = 0.540 for cases is why the +1 leg is built
   explicitly as *(residual of week 33) + (week 34)* = 94 + 700 rather than as a single opaque
   eight-day number: the 16 August gap is modelled, not ignored. It is also why the 41-Ituri-case /
   62-national-case day of 13 August is read cautiously rather than as a turn, why the +10/week
   backfill allowance is retained despite week 33 showing almost none, and why the near-term interval
   remains meaningfully wide (+1 weekly new 572–1 065) even though it is narrower than last round's.
5. **Spillover ↔ the rest.** Same affected set, same anchor, same hotspot reads. The five
   deliverables agree on *where* the epidemic is moving: Ituri up (≈505/week), North Kivu **reversed
   and at a new high** (≈118/week), Haut-Uélé established but dipping on a missing day (≈36/week),
   Tshopo extending (7 of 23 zones) and **Bas Uélé newly seeded with no surveillance at all** — so
   Uganda is lifted (Aru to 9 Aug, Tchomia to 13 Aug, Beni/Butembo/Katwa to 15 Aug, one of eleven
   strategic points of entry functioning), CAR is lifted hardest (0.055 → 0.080 on Bas Uélé),
   South Sudan on Haut-Uélé's structural weakness, Rwanda on North Kivu's rebound (which last round
   was read as "past its peak" — the reversal is propagated), Republic of the Congo on the new Tshopo
   health zone, while Burundi is held down by South Kivu's `ended` status. Because the national
   numbers are now growing, the hazard weights were changed from the prior round's 0.28/0.52/0.76/1.00
   to 0.26/0.50/0.76/1.00 (elapsed days 8/15/22/29 with slight back-loading).
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a
   neighbour, so its re-introduction risk is counted exactly once.
7. **Anchor and date reconciliation propagated everywhere.** `anchor_date` = 2026-08-15 and
   `days_from_anchor` = 8/15/22/29 appear identically in `numbers`, `turning_points` and `spread`;
   `underreporting` and `future_underreporting` carry the same `anchor_date` without horizons; the
   corrected death series 2 184 / 2 214 / 2 272 (§2) is used identically in §3 (weekly deaths),
   §4 (death regimes), §6 (CFR triangulation) and §7 (death truncation).

## 9. Self-check

* Row counts: numbers **16** (16/country, one country); turning_points **40** (40/country);
  spread **88** (8 × 10 neighbours + 8 ANY_NEIGHBOUR); underreporting **6** (6/country);
  future_underreporting **18** (18/country).
* Headers byte-identical to the prior round's for all five targets.
* Interval ordering lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 verified in all four interval files.
* Numbers: cumulative = anchor + running Σ new (4 945 + 795 + 715 + 715 + 695 = 7 865;
  2 325 + 437 + 390 + 382 + 365 = 3 899); every cumulative quantile ≥ the anchor 4 945 / 2 325 and
  monotone in horizon at all five quantile levels; all values non-negative integers; implied
  cumulative CFR 46.2–55.9% at matching quantile pairs, bracketing the observed 47.0%.
* Turning points: {continued_trend, plateau, peak_decline, reacceleration} sums to 1.00 at all eight
  country-metric-horizon cells (0.56+0.22+0.06+0.16 = 1.00; 0.44+0.25+0.11+0.20 = 1.00;
  0.35+0.26+0.17+0.22 = 1.00; 0.27+0.26+0.23+0.24 = 1.00; 0.60+0.21+0.05+0.14 = 1.00;
  0.50+0.24+0.09+0.17 = 1.00; 0.41+0.26+0.14+0.19 = 1.00; 0.32+0.28+0.19+0.21 = 1.00);
  any_substantial_change = 1 − continued_trend exactly; death change < case change at every horizon
  (0.40<0.44, 0.50<0.56, 0.59<0.65, 0.68<0.73); no 0.00 or 1.00.
* Spillover: non-decreasing across +1..+4 for all 22 series; local ≤ imported for every neighbour and
  for ANY_NEIGHBOUR; max pᵢ ≤ ANY ≤ Σ pᵢ at all four horizons for both events (+4 imported
  0.310 ≤ 0.588 ≤ 0.798; +4 local 0.124 ≤ 0.272 ≤ 0.306); all probabilities interior.
* Underreporting: underreporting_rate = 1 − reporting_rate and factor = 1/reporting_rate at every
  quantile with legs correctly mirrored (1/0.780 = 1.28 is the *lo90* of the factor;
  1/0.370 = 2.70 the *hi90*; 1/0.885 = 1.13 and 1/0.500 = 2.00 for deaths); Uganda emits no row.
* Late reporting: unreported_this_week = Σ late_report_+k + still_unreported_+4 exactly for both
  metrics (0.080+0.021+0.008+0.003+0.428 = 0.540; 0.110+0.038+0.017+0.006+0.286 = 0.457);
  still_unreported_+k = unreported_this_week − Σ_{j≤k} late_report_+j at every quantile;
  still_unreported non-increasing in every leg; all fractions in [0, 1].
* Shared-frame columns identical across every CSV that carries them: forecast_date 2026-08-18,
  anchor_date 2026-08-15, days_from_anchor 8/15/22/29, horizon_date 2026-08-23/2026-08-30/2026-09-06/
  2026-09-13, current_week_ending 2026-08-16.
* Every figure above traces to one of the files listed in §1; no external or remembered numbers.
