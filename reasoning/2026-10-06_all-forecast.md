# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-10-06

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
The in-repo previous round (`forecasts/all/*/2026-09-29.csv`, `reasoning/2026-09-29_all-forecast.md`)
is **scored** in §3.4 and §8, not copied.

**Headline this round — the decline has stopped. Week 40 is up on week 39, and the positivity arithmetic
says the rebound is real, not a backlog.** Week 39 (21–27 Sep) closed at **383 confirmed cases** against
last round's **380** nowcast (+0.8%, the best of the series) and **192 deaths** against 198 (−3.0%).
Week 40 (28 Sep – 4 Oct) has five observed days carrying **326 cases and 156 deaths**, against week 39's
matched Mon–Fri **256 and 120** — **+27.3% on cases and +30.0% on deaths**. The seven-day nowcast is
**≈448 cases / ≈222 deaths**, i.e. **+17.0% / +15.6%** week-on-week after three consecutive declines
(0.976 → 0.830 → 0.806 → **1.170**). **The decisive test is clean.** On matched Mon–Thu windows the two
provinces holding ~95% of cases analysed **1 511 samples in week 39 and 1 511 in week 40** — an identical
denominator — while positives rose **192 → 243 (+26.6%)** and positivity **12.71% → 16.08% (+26.5%)**.
National positivity ran 18.1%, 14.5%, 16.2%, 16.0%, 16.8%, **20.4% (2 Oct)**. A rising positivity on a
flat testing base is a real rise in incidence, not a measurement artifact and not a batch catch-up —
the daily laboratory positives equal the daily notified confirmations to the unit on every one of the six
days, and there have been **zero retrospective additions for six consecutive weeks**.
**North Kivu is the engine**: its week-39 total of 116 was matched in five days of week 40 (116), a
**+37.9%** week; its positivity on 2 October was **28.4% (33 of 116)** and it took **50.0%** of that day's
national confirmations; **Alimbongo became a newly affected health zone on 2 October**; its cumulative
case fatality is **59.0%** against 46.0% in Ituri, which INSP reads as very late detection; **28.3% of its
hospitalised patients are outside standards-compliant structures**; and its contact follow-up is the
weakest in the country (78.5%). Ituri rebounded more modestly (235 → ≈258, +9.8%) but under a **strike of
the infection-prevention teams at Bunia** on 2 October, ring opening down to **53.8%**, **no IPC or hygiene
kit supplied anywhere in the province on 30 September, 1 or 2 October**, and **27 bodies unswabbed on
1 October and 10 on 2 October**. Nationally, contact follow-up fell to **73.1%** (23 876 of 32 654) against
a 95% threshold, and only **207 of 405 investigated suspected cases (51.1%)** were transferred to a
transit or treatment centre. Central judgement: **the decline has stalled rather than reversed into
growth** — median weekly path **442 / 425 / 405 / 385** against the current 448, i.e. about
**−3.7%/week** (Rt ≈ 0.97 → 0.90), with bands far wider than last round and a fat upper tail, because the
mechanism that produced this round's miss (a health-zone flare becoming a provincial rebound) is now
demonstrated rather than hypothetical.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-10-02**. Six new rows since last round: 09-27 **8 116 / 3 924**, 09-28 **8 171 / 3 954**, 09-29 **8 224 / 3 982**, 09-30 **8 300 / 4 018**, 10-01 **8 376 / 4 042**, 10-02 **8 442 / 4 080**; recoveries 2 088 → 2 105 → 2 121 → 2 162 → 2 182 → **2 213**. Both cumulative series strictly monotone; **no repair needed**. The isolation column now reconciles with Africa CDC's published isolation census (10-01 **869**, 10-02 **846**), so last round's parsing artifact (09-23/24/25) has not recurred. Suspected-case columns stale since 08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row**; **103 case-free days** at the anchor (9 days of June + 31 July + 31 August + 30 September + 2 October) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, **0 current admissions, 0 active contacts**, 831 listed / 821 completed, **15 imported + 5 local**, **3 525 persons tested**, 5 465 travellers screened. Supplies the only data-anchored local:imported ratio in the spillover file |
| `data/spread-summaries/screened_reports.json` | Report inventory (l. 1360-1467): INSP dailies for data dates **09-27 … 10-01** (the n°141 report screened **2026-10-05**); Africa CDC briefs for data dates **09-27, 09-29, 10-01 and 10-02, all screened 2026-10-06**; **the newest AfroWHO weekly is still the one with data of 2026-09-20, screened 2026-09-23** — so weeks 39 and 40 are both **unconsolidated by WHO**, against only one unconsolidated week last round. **No report of any kind for data dates 2026-10-03 or 2026-10-04**, which is what right-truncates the week-40 cohort (§7) |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 945-953, status **active**, **last confirmed case 2026-10-02**) carrying INSP SitReps **N°136–N°141** verbatim — the daily provincial case and death decompositions used in §2.1 checks 2–3; Ituri province record (l. 1898-1906, last case 10-02, **cumulative 6 370 confirmed cases, CFR 46.0–46.2%, 28 of 36 health zones affected**). **Uganda country record (l. 4349-4355, status `ended`, last confirmed case 2026-06-21)**; France (15145, `ended`) and Germany (18434, medevac) excluded as medevac-only. Province records: North Kivu (5832, **10-02**), Haut-Uélé (16244, **10-02**), Tshopo (16770, **10-02**), Bas Uélé (19262, 09-26), **Sud Ubangi (19865, 09-22)**, South Kivu (9008, `ended`, 05-29). Uganda/Rwanda-facing axis: **Beni (10646, 10-02)**, **Butembo (6420, 10-02)**, **Katwa (7058, 10-02)**, **Kyondo (10123, 10-02)**, **Mabalako (19410, 10-02)**, **Musienene (14934, 10-02)**, **Lubero (18875, 10-02)**, **Kalunguta (18632, 10-02)**, **Kayna (19812, 10-02)**, Oicha (9772, 10-01), **Mutwanga — the Kasindi–Bwera crossing zone — (19598, 10-01)**, Masereka (13704, 10-01), Vuhovi (18997, 10-01), Biena (19702, 09-29), Manguredjipa (19774, 09-22), **Goma (7241, `ended`, 05-25)**, and **Alimbongo (19967, North Kivu) — first and last case date 2026-10-02, a newly affected health zone**; Haut-Uélé: Wamba (15681, 10-02), Rungu (18413, 10-02), Boma Mangbetu (17921, 10-01), Pawa (17753, 09-30), Isiro (18229, 09-28), **Dungu (19940, 09-18 only — no further case)**, Gombari (19055, `silent`, 08-20); Tshopo: Makiso-Kisangani (17182, 10-02), Mangobo (17377, 09-28), Kabondo (18772, 09-18), Bafwasende (19118, 09-12); Bas Uélé: Viadana (19516, 09-26), Ganga (19635, 09-11), Buta (19304, `silent`, 08-12); **Bulu (19913, Sud Ubangi, 09-22)**; Lake Albert/West Nile: Tchomia (13388, 09-23), Logo (12662, 09-04), Drodro (15067, 09-04), Aru (9579, `silent`, 08-28), Aungba (11007, `silent`, 08-20), Ariwara (17035, `silent`, 08-17), Mahagi (17510, `ended`, 07-27) |
| `data/context-summaries/context_summary.json` | **Laboratory/positivity record (l. 32698: daily national and provincial samples analysed and positives, 27 September – 2 October)** — the decisive artifact test of §3.2; epidemic-trajectory record (21259: INSP key messages 27 Sep – 2 Oct, including the 2 October statement that Ituri holds **75.5% of cumulative confirmed cases and 42.4% of the day's new confirmations** and that **national sample positivity rose to 20.4%**, with a lull in Tshopo and no Sud Ubangi case); risk-assessment record (10916: WHO's rapid risk assessment, still **as of 20 September**, risk **very high within DRC / high for land-border neighbours / low elsewhere**, with the Dungu–South Sudan statement and the mobility-corridor list); readiness record (6613: the **13 September Priority 1A/1B/2 recategorisation** and ten of 11 high-priority countries with completed repeat readiness assessments); alert-cascade records (30364: 30 Sep **only 1 556 alerts verified (57.9%) — the lowest verification share of the series**, 1 Oct 2 402 alerts/2 393 verified/514 validated/255 transferred, 2 Oct 2 493 alerts/2 492 verified/405 validated/all investigated/207 transferred; 30715: **51.1% of investigated suspects transferred on 2 Oct, 50.9% on 1 Oct, 54.0% on 30 Sep**); contact-follow-up record (5521: 78.7% (29 Sep), **80.6% (30 Sep, 26 089/32 363)**, **81.3% (1 Oct, 25 277/31 092)**, **73.1% (2 Oct, 23 876/32 654)**, North Kivu weakest at 78.5%); mortality-composition records (24223, 18142: 2 Oct **22 of 38 confirmed deaths (57.9%) community**, 30 Sep **28 of 36**, 1 Oct **19 of 24**; **115 of 405 validated suspects (28.4%) validated among the dead**); provincial-CFR record (18781: North Kivu **59.0% on 1 Oct** against 48.3% nationally and 46.0% in Ituri); bed/isolation records (13281, 26291: Ituri **398 (30 Sep, 39.2%) → 394 (38.8%) → 378 (37.2%)**; North Kivu **256 of 354 compliant beds at 72.3% (30 Sep) → 271 at 63.0% (1 Oct) → 261 inside with 103 of 364 (28.3%) outside (2 Oct)**); ring/decontamination records (31782, 17763: Ituri **18 of 29 rings (62.1%) on 1 Oct and 21 of 39 (53.8%) on 2 Oct**, the shortfall attributed to want of teams at Komanda, Mangala and Mandima **and a strike of the teams at Bunia**; North Kivu 15 of 21 (71.4%) → 16 of 18 (88.9%) → 15 of 25 (60.0%), households 18.5% → 41.7% → 23.3%); safe-burial records (13865, 15118: Ituri **49 of 69 alerts acted on (71.0%), 38 swabbed, 10 unswabbed on 2 Oct and 27 unswabbed on 1 Oct**; **North Kivu 51 of 51 (100%) with 51 swabs**; Haut-Uélé 6 of 7 with a refusal at Isiro); IPC records (2324: **no household, health establishment or school supplied with a kit in Ituri on 30 Sep, 1 or 2 Oct**; 28355: only **2 of 15** assessed Haut-Uélé facilities at ≥80%); community-engagement records (19911: Ituri completeness **9 of 28 health zones (32.1%)**; 23513: North Kivu **466 of 650 expected community alerts (71.7%)**); points-of-entry records (16459, 29300, 6320: **268 489 travellers on 2 Oct (147 336 Ituri, 98 712 North Kivu, 22 441 Tshopo), 97.0% screened**; all strategic points 100% functional; Haut-Uélé, Bas-Uélé, South Kivu and Sud Ubangi absent from the point-of-entry table); health-worker record (622: cumulative infected **258 (29 Sep) → 270 on 1 Oct (266 DRC + 4 Uganda), +12 in two reporting days**; not reported on 2 Oct); Bas-Uélé records (28584, 29388, 29712: **156 alerts, 20 validated, all 20 investigated, not one transferred on 2 Oct**; no safe burial at all on 30 Sep or 1 Oct; chlorine 25 kg and **diesel out of stock**); Sud Ubangi record (31250: 57 alerts, one validated/investigated/transferred — **its first referral of the series** — on 2 Oct); Fluvial-Corridor and South Sudan cross-border key-message records (31132, 32206: repeated on 1 and 2 October); surveillance-data-quality records (21617: **South Kivu transmitted no alert data at all for 2 October**; 32039: the published contact-follow-up comparators do not reconcile and the denominator moved 31 092 → 32 654 in a day); Africa CDC coverage record (32829: **56 active health zones in six provinces** per report N°138 of 29 September) |
| `data/npi-summaries/npi_summary.json` | Alert record (823, through 2 Oct); contact-tracing record (1835, through 2 Oct); **laboratory record (3501: 26 active laboratories — ten open RT-PCR and 16 near-point-of-care — combined capacity >4 700 samples/day; daily samples and positives to 2 Oct: 323 analysed, 66 positive, Ituri 171/28, North Kivu 116/33, Haut-Uélé 20/3, Tshopo 9/2)**; case-management/bed records (5720, 4597, through 2 Oct); ring/decontamination records (8615, 13243, 19276); safe-burial records (2693 Ituri, 13846 North Kivu, 20759 Bas-Uélé); community-engagement records (10021 Ituri, 15346 North Kivu, 18713 Tshopo, 19934 Haut-Uélé); IPC records (6513, 11620, 14773); points-of-entry record (7391); logistics record (20298); **Mabalako CTE record (11958: the local security council validated construction of the Mabalako treatment centre at Mangina on 2 October)** |
| `data/pharma-summaries/pharma_summary.json` | Case-management record (2245: Ituri admissions/exits/occupancy and the national isolation census **869 (1 Oct) → 846 (2 Oct)**, through 2 Oct); PARTNERS trial record (4691: **515 participants across five treatment centres**, MBP134/remdesivir, **no efficacy result reported**; target 700–1 000 over six months); EBO-PEP record (4943: **299 participants**, obeldesivir/remdesivir post-exposure prophylaxis, target 998, no result); vaccine-development record (6037: **no licensed BDBV vaccine anywhere**; ChAdOx1 BDBV Phase I in the UK (50 adults, first participant 24 July, ~620 000 doses manufactured), mRNA-1469 Phase I in Canada from 4 August, initial Oxford results *expected* end-September; WHO's standing guidance that **licensed ERVEBO should not be used programmatically for BDBV** because cross-protection is not established); vaccination-pillar records (7213, 7216: Ituri **817 cumulative vaccinated at 30 September after a temporary ERVEBO stock rupture halted vaccination and research that day**, no vaccination activity reported for Ituri on 1 or 2 October; Bas-Uélé **1 147 vaccinated, 8.7% of a 13 202 target**, compassionate vaccination started at Viadana on 2 October); Bas-Uélé case-management record (6749: persisting absence of a standards-compliant CTE and of an ambulance) |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-09-29.csv`, `reasoning/2026-09-29_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Safety boundary.** Only population-level surveillance aggregates, programme-coverage indicators and
published epidemiological summaries are used. Where repository records mix operational or clinical
implementation detail with public-health context, only the high-level epidemiological finding is taken
(for example: a laboratory record is used only for the *count* of samples analysed and positives and for
the *aggregate* daily capacity; a trial record only for enrolment totals and the fact that no efficacy
result has been reported). No laboratory, sampling, diagnostic, pathogen-handling, clinical-treatment,
dosing or experimental-design detail is retrieved, restated or reconstructed anywhere in this file.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-10-06** (pipeline runtime contract). Information cutoff **2026-10-06T06:00Z**;
  the newest items at or before it are INSP's report n°141 for data date **2026-10-02** (screened
  2026-10-05) and Africa CDC's brief for data date **2026-10-02** (screened 2026-10-06).
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread`: country record
  `status: ended`, last confirmed case **2026-06-21**, **0 active contacts**, **103 case-free days** at
  the anchor. France (`ended`) and Germany (medevac) excluded.
* `anchor_date` = **2026-10-02** — the latest date on or before the cutoff on which the DRC series
  reports cumulative confirmed cases or deaths. `anchor` = **8 442 cumulative confirmed cases** and
  **4 080 confirmed deaths**. Crude CFR 4 080/8 442 = **48.330%** (INSP states 48.3%). Recoveries
  **2 213** ⇒ known-outcome CFR 4 080/(4 080+2 213) = 4 080/6 293 = **64.84%**. Provincial CFRs at
  1–2 October: **Ituri 46.0%**, **North Kivu 59.0%**, national 48.3%.
* Horizons = the first four Sundays strictly after 2026-10-06, `days_from_anchor` counted from 10-02:
  **+1 2026-10-11 (9 d), +2 2026-10-18 (16 d), +3 2026-10-25 (23 d), +4 2026-11-01 (30 d)**.
  The anchor is a **Friday**, so the `+1` leg spans **9 days** (10-03 → 10-11) and the other three legs
  7 days each: 9 + 7 + 7 + 7 = **30** ✓.
* `current_week_ending` = **2026-10-04**, the latest Sunday on or before the forecast date.
  *Weekday derivation (done by hand, because it drives the whole weekly frame).* 2024-01-01 was a Monday;
  2024 is a leap year (366 d) so 2025-01-01 was a Wednesday; 2025 is a common year (365 d) so
  **2026-01-01 was a Thursday**. Day-of-year for 4 October 2026 = 31+28+31+30+31+30+31+31+30 + 4 = **277**;
  (277 − 1) mod 7 = 276 mod 7 = **3**, so Thursday + 3 = **Sunday** ⇒ 2026-10-04 is a Sunday. The same
  arithmetic gives 20 September (day 263) → Sunday and **6 October (day 279) → Tuesday**, which agrees
  with the daily series' own weekly structure (09-20 and 09-27 are the week-38 and week-39 Sunday
  closes, and the previous round independently read 2026-09-26 as a Saturday). *Note:* the runtime
  contract's parenthetical calls 2026-10-06 "a Monday"; the contract's own horizon dates settle the
  question either way, because `horizon_week_ending` at `+1` must equal `horizon_date` = 2026-10-11, and
  2026-10-11 − 7 = **2026-10-04**. Its horizons `+k` = 10-04 + 7k =
  **10-11 / 10-18 / 10-25 / 11-01** = the same four dates as `horizon_date` ✓.
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.
  Kenya and Ethiopia are excluded: no land border with DRC.

### 2.1 Data-quality checks this round — five, all exact

1. **Monotonicity.** Cases 8 067 → 8 116 → 8 171 → 8 224 → 8 300 → 8 376 → 8 442; deaths
   3 901 → 3 924 → 3 954 → 3 982 → 4 018 → 4 042 → 4 080. Strictly increasing ✓
2. **Daily notified confirmations reconcile exactly** against INSP N°136–N°141 (`spread_summary.json`
   l. 953) and against the laboratory positives (`context_summary.json` l. 32698, `npi_summary.json`
   l. 3501):
   09-27 Ituri 27 + NK 18 + Haut-Uélé 4 = **49**; 09-28 36+12+5+ Tshopo 2 = **55**; 09-29 32+17+4 = **53**;
   09-30 43+31+2 = **76**; 10-01 49+23+3+1 = **76**; 10-02 Ituri 28 + **NK 33** + 3 + 2 = **66**.
   Σ(27 Sep – 2 Oct) = 49+55+53+76+76+66 = **375** = 8 442 − 8 067 ✓.
   **Zero retrospective case additions — the sixth consecutive week with none.**
3. **Daily confirmed deaths reconcile exactly** (community post-mortem swab + intra-CTE):
   09-27 18+5 = **23**; 09-28 17+13 = **30**; 09-29 22+6 = **28**; 09-30 28+8 = **36**;
   10-01 19+5 = **24**; 10-02 22+16 = **38**. Σ = **179** = 4 080 − 3 901 ✓
4. **Laboratory positives equal notified confirmations, day by day**, for every day 27 September –
   2 October (49/270, 55/380, 53/328, 76/474, 76/452, 66/323) — the two series are the same object
   measured two ways, which is what makes the positivity arithmetic of §3.2 a valid artifact test.
5. **No WHO consolidation this round.** The newest AfroWHO weekly still carries data of 20 September.
   Weeks 39 and 40 are therefore both unconsolidated, against one last round. This is the single reason
   the retrospective-backfill allowance is kept rather than cut to zero, and it widens the upper tail at
   `+1` slightly. The isolation column, which produced a parsing artifact last round, now matches Africa
   CDC's own isolation census exactly (869 on 1 Oct, 846 on 2 Oct), so no quarantine is needed.

## 3. Numbers (`forecasts/all/numbers/2026-10-06.csv`)

### 3.1 Weekly (Sunday) series and the week-40 nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 08-30 | 35 | 6 100 | 2 950 | 516 | 270 | 0.523 |
| 09-06 | 36 | 6 686 | 3 226 | 586 | 276 | 0.471 |
| 09-13 | 37 | 7 258 | 3 510 | 572 | 284 | 0.497 |
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| **09-27** | **39** | **8 116** | **3 924** | **383** | **192** | **0.501** |
| **10-04** | **40** | (8 442 at 10-02) | (4 080 at 10-02) | **326 in 5 d ⇒ ≈448** | **156 in 5 d ⇒ ≈222** | **≈0.496** |

**Week-40 nowcast.** Five observed days (28 Sep – 2 Oct, Mon–Fri) give **326** cases at 65.2/day and
**156** deaths at 31.2/day. The missing days are the **Saturday and Sunday**. (Sat+Sun)/(Mon–Fri) case
ratios over the four completed weeks: wk36 164/422 = 0.3886, wk37 145/427 = 0.3396, wk38 119/356 = 0.3343,
wk39 127/256 = 0.4961. Mean of all four **0.38965**; mean of wk36–38 **0.35417**; the wk39 value is
inflated by the documented 26 September Mandima flare (78 cases on one Saturday), so the midpoint
**0.375** is adopted ⇒ weekend ≈ 0.375 × 326 = **122.3 → 122**, week 40 ≈ 326 + 122 = **448**.
Cross-check on the weekend *share of the week*: mean of 0.2799, 0.2535, 0.2505, 0.3316 = **0.27888** ⇒
326/0.72112 = **452.1**; the adopted 448 sits just below it ✓.
For deaths the (Sat+Sun)/(Mon–Fri) ratios are wk36 92/184 = 0.5000, wk37 73/211 = 0.3460,
wk38 56/166 = 0.3373, wk39 72/120 = 0.6000; mean **0.44583**, mean of wk36–38 **0.39444**, adopted
**0.42** ⇒ weekend ≈ 65.5 → **66**, week 40 ≈ 156 + 66 = **222**.

**Provincial decomposition** (from the daily splits of N°136–N°141; the weekend added at the same 37.5%
uplift in each province):

| Province | wk37 | wk38 | wk39 | wk40 (5 d) | wk40 (7-d nowcast) | wk39→40 |
|---|---|---|---|---|---|---|
| Ituri | 294 | 288 | **235** | 188 | **258** | **+9.8%** |
| North Kivu | 242 | 144 | **116** | 116 | **160** | **+37.9%** |
| Haut-Uélé | 26 | 30 | **24** | 17 | **23** | −4.2% |
| Tshopo + Bas Uélé + Sud Ubangi | 10 | 13 | **8** | 5 | **7** | −12.5% |
| **Total** | **572** | **475** | **383** | **326** | **≈448** | **+17.0%** |

(Week-39 components: Ituri 19+35+31+35+31+57+27 = **235**; North Kivu 13+11+31+17+9+17+18 = **116**;
Haut-Uélé 5+0+6+3+3+3+4 = **24**; others 3+1+2+1+0+1+0 = **8**; 235+116+24+8 = **383** ✓.
Week-40 Mon–Fri: Ituri 36+32+43+49+28 = **188**; North Kivu 12+17+31+23+33 = **116**;
Haut-Uélé 5+4+2+3+3 = **17**; Tshopo 2+0+0+1+2 = **5**; 188+116+17+5 = **326** ✓.)

### 3.2 Artifact separation — the rebound passes the test

**Matched Mon–Thu windows** on the two provinces holding ~95% of cumulative cases (samples analysed /
positives, `context_summary.json` l. 32698 and `npi_summary.json` l. 3501):

* **Week 39, 21–24 Sep** (carried from last round): Ituri **821 samples / 120 positives (14.62%)**;
  North Kivu **690 / 72 (10.43%)**. Pooled **1 511 / 192 = 12.71%**.
* **Week 40, 28 Sep – 1 Oct**: Ituri 200+175+209+291 = **875 samples**, 36+32+43+49 = **160 positives**
  (**18.29%**); North Kivu 140+124+230+142 = **636**, 12+17+31+23 = **83** (**13.05%**).
  Pooled **1 511 / 243 = 16.08%**.

So the pooled denominator is **identical (1 511 = 1 511)** while positives rose **+26.6%** and positivity
**+26.5%**. Ituri tested **+6.6%** more and found **+33.3%** more at a **+25.1%** higher yield; North Kivu
tested **−7.8%** fewer and found **+15.3%** more at a **+25.1%** higher yield. National daily positivity
over 27 September – 2 October: **18.1%, 14.5%, 16.2%, 16.0%, 16.8%, 20.4%**, against 12.6–15.5% across
most of week 39. **A rise in confirmations on a flat testing base with rising yield is a real rise in
incidence**, and the day-by-day equality of laboratory positives and notified confirmations (check 4)
rules out a batch catch-up. Last round the same arithmetic established that the *fall* was real; applied
symmetrically, it now establishes that the *rise* is real.

**Why the median is nevertheless flat-to-slightly-declining rather than extrapolating +17%/week.**
* **Multi-window growth estimates disagree sharply and the longer windows are negative.** With
  W(0) = 448: 1-week 448/383 = **1.1697**; 2-week (448/475)^(1/2) = (0.943158)^0.5 = **0.97116**;
  3-week (448/572)^(1/3) = (0.783217)^(1/3) = **0.92175**; 4-week (448/586)^(1/4) = (0.764505)^(1/4) =
  **0.93505**. A log-linear fit to weeks 37–40 (ln 6.34914, 6.16331, 5.94803, 6.10479; Σ(x−x̄)(y−ȳ) =
  −0.47417, Σ(x−x̄)² = 5, slope −0.0948) gives **−9.0%/week** with the last point **+11% above trend**;
  the same fit over weeks 36–40 gives −0.093817, i.e. **−9.0%/week**. An equal-weight average of the four
  log window rates is (0.15673 − 0.029259 − 0.081479 − 0.067156)/4 = **−0.0053 ⇒ −0.5%/week**. The honest
  centre of that spread is a slow decline, not a rebound.
* **A two-week smoothed read is clearly negative**: (383+448)/2 = 415.5 against (572+475)/2 = 523.5, a
  ratio of 0.7937 over two weeks = **0.891/week = −10.9%/week**.
* **Mean reversion.** The last four week-on-week ratios are 0.976, 0.830, 0.806, **1.170**. A +17% week
  immediately after a −19% week is more consistent with oscillation around a slowly falling trend than
  with the start of a new exponential.
* **Three of the six affected provinces are quiescent or shrinking**: Haut-Uélé 30 → 24 → 23; Tshopo in a
  "lull … compared with the previous 72 hours" (INSP, 2 Oct); **Sud Ubangi has notified no confirmed case
  since 22 September** and none on 30 Sep, 1 or 2 Oct; **Bas-Uélé none since 26 September**, with all
  seven of its 2 October samples negative; **Dungu has had no further case since 18 September**.
* **Capacity is still expanding.** North Kivu's standards-compliant bed base rose from **354 (72.3%
  occupancy on 30 Sep)** to **≈430 (271 patients at 63.0% on 1 Oct)**; Ituri sits at **37.2% of its beds**
  (378 patients on 2 Oct); the Meteo CTE in Tshopo is being extended to 30 beds, the Bafwasende CTE and
  Kongakonga isolation unit are under construction, and the **Mabalako CTE at Mangina was validated on
  2 October**. Laboratory capacity (>4 700 samples/day across 26 laboratories) is nowhere near binding
  against 270–474 analysed per day.
* **Recoveries are running strongly**: 2 088 (27 Sep) → **2 213 (2 Oct)**, +125 in five days (≈175/week)
  against +186 in week 39.

**Why the median does not fall quickly either (and why the upper tail is fat).**
* **North Kivu is accelerating on every indicator at once**: +37.9% week-on-week; positivity to **28.4%**
  and **50.0% of the national daily total** on 2 October; **Alimbongo newly affected 2 October**;
  cumulative CFR **59.0%** against 46.0% in Ituri, which INSP reads as very late detection; **103 of 364
  hospitalised patients (28.3%) outside standards-compliant structures**; contact follow-up the weakest in
  the country at **78.5%**; ring opening back down to **60.0%** with household decontamination at
  **23.3%**; **466 of 650 expected community alerts (71.7%)** notified.
* **Ituri's response is degrading operationally even as its curve is flattish**: ring opening
  **62.1% → 53.8%**, attributed to want of teams at Komanda, Mangala and Mandima **and a strike of the
  teams at Bunia**; **no infection-prevention or hygiene kit supplied to any household, facility or school
  on 30 September, 1 October or 2 October**; **27 bodies unswabbed on 1 October and 10 on 2 October**;
  **a temporary ERVEBO stock rupture halted vaccination and research on 30 September**; community
  engagement reaches only **9 of 28 affected health zones (32.1%)**.
* **The national cascade breaks at referral**: only **207 of 405 investigated validated suspects (51.1%)**
  were transferred to a transit or treatment centre on 2 October (50.9% on 1 Oct, 54.0% on 30 Sep), so
  about half of investigated suspects stay in the community on the day of investigation.
* **Contact follow-up fell to 73.1%** (23 876 of 32 654) on 2 October against a 95% threshold, on a
  denominator that itself jumped 31 092 → 32 654 in a day.
* **Alert verification collapsed to 57.9% on 30 September** — "the lowest verification share of the
  series" — before recovering to 99.6% and 99.9%: the measurement base is not stable day to day.
* **Health-worker infections continue**: cumulative 258 → **270 (266 DRC + 4 Uganda) by 1 October**,
  twelve in two reporting days.
* **Bas-Uélé has an intact alert stream and no referral capacity**: 156 alerts, 20 validated, all 20
  investigated, **none transferred**; no compliant treatment centre, no ambulance, chlorine down to 25 kg
  and diesel out of stock; no safe burial carried out at all on 30 September or 1 October.

### 3.3 Growth, doubling/halving time, Rt proxy

With W(0) = **448** (week-40 nowcast):
* 1-week: 448/383 = **1.16971/week** → r = ln(1.16971)/7 = 0.156727/7 = **+0.0223896/day**; doubling time
  0.6931/0.0223896 = **31.0 d**.
* 2-week: **0.971163** → r = −0.029259/7 = **−0.00417986**; halving time 166 d.
* 3-week: **0.921753** → r = −0.081479/7 = **−0.0116399**; halving time 59.5 d.
* 4-week: **0.935050** → r = −0.067156/7 = **−0.00959368**; halving time 72.2 d.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.7778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = +0.0223896 → (1 + 0.120904)^2.7778 = exp(2.7778 × 0.114134) = exp(0.317039) = **1.37**
  * r = −0.00417986 → exp(2.7778 × (−0.0228293)) = exp(−0.0634147) = **0.94**
  * r = −0.0116399 → exp(2.7778 × (−0.0649305)) = exp(−0.180363) = **0.83**
  * r = −0.00959368 → exp(2.7778 × (−0.0531925)) = exp(−0.147757) = **0.86**
  **Rt proxy 0.83–1.37**, against 0.59–0.84 last round. The spread between the 1-week and 3-week reads is
  **0.54 in Rt units** — the widest of the series, and the quantitative reason the bands widen this round.
* Deaths with W(0) = 222: 1-week 222/192 = **1.15625**; 2-week (222/222)^(1/2) = **1.0000**;
  3-week (222/284)^(1/3) = **0.92115**; 4-week (222/276)^(1/4) = **0.94704**.

### 3.4 Scoring the previous forecast (`forecasts/all/*/2026-09-29.csv`)

*Numbers.* The prior `+1` leg ran 2026-09-27 → 2026-10-04 (8 days) with case median **386** (50% 353–426;
90% 282–530) and death median **200** (50% 180–227; 90% 135–290); cumulative 8 453 and 4 101.
Realised through 10-02 (6 of the 8 days): cases 8 442 − 8 067 = **375**, deaths 4 080 − 3 901 = **179**;
adding the 10-03/10-04 weekend nowcast (122 / 66) gives **≈497 cases / ≈245 deaths** and cumulative
**≈8 564 / ≈4 325**.
* **Cases landed ~28.8% above the median**, between the prior's hi50 (426) and hi90 (530) — about the
  **88th percentile**.
* **Deaths landed ~22.5% above the median**, between hi50 (227) and hi90 (290) — about the **85th
  percentile**.
* **The week-39 nowcast was the best of the series**: 380 cases / 198 deaths against realised **383 / 192**
  (+0.8% / −3.0%); the 09-27 Sunday was nowcast at 46 / 29 and realised **49 / 23**.
* **The miss was again in the forward projection, but this time in the opposite direction.** The prior
  projected week 40 at **335**; it realised **≈448**, i.e. **+33.7%**. The prior had identified every
  mechanism that produced the miss — Mandima's +177.8% flare on 26 September, North Kivu's 21-day +72.7%,
  Mongbwalu +79.5%, Kalunguta re-activating, 35% isolation-within-24h — and listed them as reasons the
  decline would *decelerate*, but still put them in the upper tail rather than the median. **Lesson
  applied:** when identified upside mechanisms and the measured short-run rate point the same way, the
  median must move, not only the tail. This round the median is set at the honest centre of a set of
  window estimates that spans −11% to +17%/week, i.e. **−3.7%/week**, and the predictive σ at `+1` is
  raised from ≈0.175 to ≈0.21 for cases.

*Turning points.* The prior's case regime bands were defined on W(0) = 380 with `continued_trend` =
weekly ratio in [0.80, 0.94] (levels 304–357 at +1), `plateau` ≤ 1.10 × 380 = 418 and `reacceleration`
> 418. Week 40 realised **≈448**, i.e. in the prior's **`reacceleration`** bin, which carried only
**0.09**. That is a clear and scoreable miss. **Lessons applied:** (i) `continued_trend` is defined on the
honest width of the *current-rate estimate*, which this round genuinely spans **−12% to +4%/week**
(§4), rather than on a narrow collar around the median; (ii) the +1 `reacceleration` mass rises from 0.09
to **0.21** and `any_substantial_change` from 0.49 to **0.63**; (iii) the shape correction that moves
direction-reversing paths into `plateau` is raised from 0/6/12/18% to **0/12/20/26%**, because the series
has now reversed direction twice in three weeks.

*Underreporting.* The prior put case `reporting_rate` at **0.585**, upgraded from 0.555 explicitly because
positivity had fallen on a growing sample base. That signal **reversed within a week**: positivity rose
12.71% → 16.08% on an identical Mon–Thu base of 1 511 samples. The rate is moved back **down to 0.565**,
and deaths from 0.715 to **0.700** (the community share of confirmed deaths rose again — 77.8% on 30 Sep,
79.2% on 1 Oct — and Ituri left 27 and 10 bodies unswabbed on 1 and 2 October).

*Late reporting.* The prior's cohort (week ending 09-27) is not directly scoreable, because confirmations
arriving in week 40 cannot be separated from true week-40 incidence. What is scoreable is the prior's
09-27 nowcast (46 cases / 29 deaths against 49 / 23) and its week-39 total (380/198 against 383/192):
both good. The definitional base adopted last round — fractions of the **eventually-reported** cohort on
an onset / date-of-death index — is retained unchanged, so this round's numbers are directly comparable
with the prior's.

*Spillover.* No neighbour recorded a confirmed BDBV case between 2026-09-29 and the cutoff — every country
record other than DRC is `ended` or medevac-only, and the Uganda CSVs are unchanged — so all ten prior
`imported_case` series scored as non-events over the 7 days elapsed of a 29-day horizon, consistent with
prior +1 probabilities of 0.081 (Uganda) down to 0.001. The ordering is not falsified; the levels are
re-based on the new border-province reads (§5), with **Uganda and Rwanda raised** and **South Sudan, CAR
and RoC trimmed** — the opposite of last round's moves, mirroring the opposite provincial moves.

### 3.5 Central path — component model

The `+1` leg is **9 days** = the two unreported days of week 40 (10-03 Sat + 10-04 Sun, nowcast **122**)
+ week 41 (5–11 Oct). Legs `+2`..`+4` are weeks 42, 43, 44.

| Component | wk38 | wk39 | wk40 (nc) | wk41 | wk42 | wk43 | wk44 |
|---|---|---|---|---|---|---|---|
| Ituri | 288 | 235 | **258** | 246 (×0.955) | 235 (×0.955) | 224 (×0.955) | 214 (×0.955) |
| North Kivu | 144 | 116 | **160** | 165 (×1.031) | 160 (×0.970) | 152 (×0.950) | 143 (×0.941) |
| Haut-Uélé | 30 | 24 | **23** | 23 | 22 | 21 | 20 |
| Tshopo + Bas Uélé + Sud Ubangi | 13 | 8 | **7** | 8 | 8 | 8 | 8 |
| **Total** | **475** | **383** | **≈448** | **442** | **425** | **405** | **385** |

Multiplier justification.
**Ituri ≈−4.5%/week.** Its two-week geometric rate from week 38 is (258/288)^(1/2) = (0.895833)^0.5 =
**0.94649 ⇒ −5.4%/week**; its three-week rate from week 37 is (258/294)^(1/3) = (0.877551)^(1/3) =
**0.95741 ⇒ −4.3%/week**. The one-week +9.8% is not extrapolated because Ituri's daily series is noisy
(36, 32, 43, 49, 28) and the last day is its lowest of the week, but the decline is held at only −4.5%
rather than the −10% of last round because ring opening has fallen to 53.8% under a Bunia team strike,
no IPC kits were supplied on any of the last three days, 37 bodies went unswabbed over two days, and
Mandima/Mangala/Komanda are short of teams.
**North Kivu: a short hump, then decline.** 242 → 144 → 116 → **160**; the two-week rate from week 38 is
(160/144)^(1/2) = **1.0541 ⇒ +5.4%/week** while the three-week rate from week 37 is (160/242)^(1/3) =
(0.661157)^(1/3) = **0.87118 ⇒ −12.9%/week**. The province is carried up once more (×1.031) and then down,
because the acceleration is real and broad (positivity +25.1% on a 7.8% smaller sample base, 28.4% on the
last day, Alimbongo newly affected, nine health zones notifying on 10-01/10-02) but the two constraints
that drove it are being relieved: the compliant bed base rose **354 → ≈430** with occupancy **72.3% →
63.0%**, safe burial ran **51 of 51 with 51 swabs** on 2 October, and the Mabalako treatment centre at
Mangina was validated the same day.
**Haut-Uélé gently declining.** 30 → 24 → 23, with Dungu silent since 18 September and Isiro since
28 September; held near-flat rather than falling fast because only **four of its seven health zones**
report infection-prevention activity, Pawa and Boma Mangbetu do not transmit psychosocial data, the
province is absent from the point-of-entry table, the Wamba treatment centre has no water source and the
population of the Gbonzunzu health area (Pawa) remains hostile — the level is real *and* under-measured.
**Tshopo + Bas Uélé + Sud Ubangi: a small floor, nudged up.** Measured activity is falling (13 → 8 → 7)
and INSP records a lull in Tshopo and no Sud Ubangi case since 22 September — but Bas-Uélé investigated 20
validated suspects on 2 October and **transferred none**, has no compliant treatment centre or ambulance,
is out of diesel and carried out no safe burial on two consecutive days, and INSP repeats on 1 and
2 October the need to strengthen preparedness in the **Fluvial Corridor, notably Sud Ubangi**. The floor
is set at 8/week rather than 7 to reflect that the measured silence is partly a referral failure.

**Retrospective backfill allowance +4/week (cases), +2/week (deaths).** Weeks 35–40 recorded **exactly
zero** retrospective case additions (check 2). The allowance is retained, not cut, because **two weeks are
now unconsolidated by WHO** (check 5), because Bas-Uélé's 18 samples of 1 October were still awaiting
results at a laboratory outside the province, and because alert verification collapsed to 57.9% on one
day. A July-scale batch event lives in the upper 90% leg only.

⇒ Adopted weekly medians: **442, 425, 405, 385**.
Ratios against the current 448: 442/448 = **0.9866**, 425/448 = **0.9487**, 405/448 = **0.9040**,
385/448 = **0.8594**. Week-on-week 0.9866, 0.9615, 0.9529, 0.9506 — average
(385/448)^(1/4) = **0.96305 ⇒ −3.7%/week**.
Implied Rt: ratio 0.9866 ⇒ r = ln(0.9866)/7 = −0.0019273 ⇒ Rt = exp(2.7778 × ln(1 − 0.0104074)) =
exp(2.7778 × (−0.0104619)) = exp(−0.0290608) = **0.97**; ratio 0.9506 ⇒ r = −0.0072373 ⇒
Rt = exp(2.7778 × (−0.0398661)) = exp(−0.110739) = **0.90**. Median Rt ≈ **0.97 → 0.90**.
Daily rates 63.1, 60.7, 57.9, 55.0 cases/day against the current 64.0/day.
Four-week total 1 657 against 4 × 448 = 1 792, i.e. **−7.5%**.

**+1 leg (9 days):** 122 (10-03/10-04 nowcast) + 442 (week 41) + 5 (backfill, 9/7 × 4 = 5.1) = **569**.
Cross-check: 9 days × 63.2 cases/day = 569 ✓.
**+2:** 425 + 4 = **429**. **+3:** 405 + 4 = **409**. **+4:** 385 + 4 = **389**.
Cumulative cases: 8 442 + 569 = **9 011**; + 429 = **9 440**; + 409 = **9 849**; + 389 = **10 238**.

### 3.6 Deaths (data-estimated death:case ratio, lagging cases)

Weekly deaths ÷ weekly new cases: 0.523 (wk35), 0.471, 0.497, **0.467** (wk38), **0.501** (wk39),
**≈0.496** (wk40 nowcast; 156/326 = 0.4785 on the five observed days).
Two-week mean (192+222)/(383+448) = 414/831 = **0.4982**; three-week (222+192+222)/(475+383+448) =
636/1 306 = **0.4870**.
Cumulative CFR: 48.261% (09-20) → 48.357% (09-26) → **48.330%** (10-02) — flat.

**Path adopted: 0.495, 0.490, 0.487, 0.485.** With a near-flat case curve the lag of deaths behind cases
adds little, so the ratio is set essentially at the two-week mean and allowed to drift down slowly.
*Upward pressure:* North Kivu converts at a **59.0%** provincial CFR and its share of national cases rose
from 30.3% (wk39) to 35.6% (wk40 Mon–Fri); community deaths were **77.8% (30 Sep)** and **79.2% (1 Oct)**
of confirmed deaths; **28.4%** of nationally validated suspects are validated among the dead; only 51.1%
of investigated suspects are referred, implying late presentation; Ituri left **27 then 10 bodies
unswabbed**; Bas-Uélé carried out no safe burial on two consecutive days and Haut-Uélé lost one to a
refusal at Isiro.
*Downward pressure:* North Kivu's compliant bed base rose **354 → ≈430** with occupancy **72.3% → 63.0%**
and its burial teams swabbed **51 of 51** bodies on 2 October; Ituri's occupancy is only **37.2%**;
recoveries ran **+125 in five days**; Ituri's own CFR is stable at 46.0–46.2%; the national crude CFR has
not moved in two weeks.

New deaths: **+1** = 66 (10-03/10-04 nowcast) + 442 × 0.495 (= 218.8) + 3 (backfill) = **288**
(cross-check on the leg ratio: 288/569 = 0.506, between the week-40 realised ≈0.496 and the weekend
nowcast's higher ratio, as the construction implies). **+2** = 425 × 0.490 + 2 = **210**.
**+3** = 405 × 0.487 + 2 = **199**. **+4** = 385 × 0.485 + 2 = **189**.
Cumulative deaths **4 368, 4 578, 4 777, 4 966**; cumulative CFR 4 368/9 011 = **48.47%** →
4 578/9 440 = **48.50%** → 4 777/9 849 = **48.50%** → 4 966/10 238 = **48.51%** — a drift of +0.14 to
+0.18 points against the anchor's 48.330%, the arithmetic signature of deaths lagging a slowly falling
case curve rather than of any ascertainment change (§6, §8.2).

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / comonotonic assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level.

Each leg's ladder is a lognormal in log-space, factor = exp(σ z) on the median with z the standard normal
quantile (z = −1.645, −1.282, −1.036, −0.842, −0.674, −0.524, −0.385, −0.253, −0.126, 0, …, +1.645 for
the 5th … 95th percentiles), with an explicit **upper-tail inflation** applied above the 80th percentile.
Adopted σ: cases **0.21 / 0.26 / 0.345 / 0.42** at +1/+2/+3/+4; deaths **0.205 / 0.30 / 0.40 / 0.48**.
Upper-tail inflation factors at the 85th/90th/95th: cases 1.015–1.15 rising with horizon; deaths
1.02–1.15.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest but is wider than last round** (90% leg 427–780 around 569, i.e. ×0.75 to
  ×1.37, on a σ of 0.21 against last round's 0.175). Five of the seven days of week 40 are observed and
  reconcile to the unit, and the artifact question is settled by the positivity arithmetic — but σ is
  raised because the empirical standard deviation of the last four weekly log-ratios is **0.1717**
  (ln ratios −0.0242, −0.1863, −0.2160, +0.1570; mean −0.0674; Σ(dev²) = 0.08844; /3 = 0.029480;
  sd = **0.17170**) and the trend itself is uncertain by ±0.25 in Rt units.
* **Width grows roughly with the square root of the horizon in the body and considerably faster in the
  upper tail** (90% legs ×0.65–×1.64 at +2, ×0.58–×1.94 at +3, ×0.50–×2.30 at +4). The upper tail is
  deliberately fatter than the lower: **North Kivu has just demonstrated a +38% week with a newly affected
  health zone, a 28.4% positivity day and 28.3% of its patients outside the compliant network**, which is
  exactly the configuration from which a provincial second wave grows; the symmetric downside mechanism
  (three provinces already quiescent, bed and laboratory capacity far from binding) is real but slower.
* **Death bands are wider than case bands at matching horizons** (+4 leg 86–479 around 189, ×0.46 to
  ×2.53, against cases 195–893 around 389, ×0.50 to ×2.30) because the death channel carries a documented
  recovery problem on top of the case-side uncertainty it inherits: 37 bodies unswabbed in Ituri over two
  days, two consecutive days with no safe burial anywhere in Bas-Uélé, a refusal at Isiro, and the
  community share of confirmed deaths swinging 57.9%–79.2% within three days.

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (9 d) | 427 | 506 | **569** | 640 | 780 |
| cases +2 | 280 | 360 | **429** | 511 | 704 |
| cases +3 | 236 | 324 | **409** | 516 | 795 |
| cases +4 | 195 | 293 | **389** | 516 | 893 |
| deaths +1 (9 d) | 206 | 251 | **288** | 331 | 428 |
| deaths +2 | 128 | 172 | **210** | 257 | 375 |
| deaths +3 | 103 | 152 | **199** | 261 | 434 |
| deaths +4 | 86 | 137 | **189** | 261 | 479 |

Worked cumulative example at +4 (cases): lo90 = 8 442 + (427+280+236+195) = 8 442 + 1 138 = **9 580**;
median = 8 442 + (569+429+409+389) = 8 442 + 1 796 = **10 238**; hi90 = 8 442 + (780+704+795+893) =
8 442 + 3 172 = **11 614**.

**Scenario anchoring of the 90% legs.** A sustained **−19%/week** from 448 gives weeks 41–44 of 363, 294,
238, 193 and a cumulative 9 530; **−22%/week** gives 349, 272, 212, 166 and 9 441 — the lo90 of **9 580**
sits just above them, which is right because the lo90 leg path is not a single sustained rate. A
**+15%/week rebound** gives 515, 592, 681, 783 and 11 013; **+19%/week** gives 533, 634, 755, 898 and
11 262 — the hi90 of **11 614** is above both, reflecting the comonotonic summation and the explicit
upper-tail inflation. Implied sustained weekly ratios at +4: (195/448)^(1/4) = **0.812 (−18.8%/week)** and
(893/448)^(1/4) = **1.188 (+18.8%/week)** — symmetric in log, as the lognormal construction requires
before inflation.

**Implied cumulative CFR at matching quantile pairs at +4:** lo90 4 603/9 580 = **48.05%**,
lo50 4 792/9 925 = **48.28%**, median **48.51%**, hi50 5 190/10 625 = **48.85%**, hi90 5 796/11 614 =
**49.91%** — all bracketing the observed 48.330%, inside the provincial envelope (**46.0% Ituri – 59.0%
North Kivu**) and far below the known-outcome CFR (**64.84%**). The hi90 corner is the highest because it
is the North-Kivu-dominant scenario, and North Kivu converts at 59.0%. Implied weekly death:case at
matching +4 quantiles: 0.441 / 0.467 / 0.486 / 0.506 / 0.536 — inside or just outside the observed weekly
range 0.467–0.523, as it should be.

## 4. Turning points (`forecasts/all/turning_points/2026-10-06.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 586 → 572 → 475 → 383 → **≈448**;
three declines then a **+17.0%** rebound; Rt proxy by window **1.37 (1 wk) / 0.94 (2 wk) / 0.83 (3 wk) /
0.86 (4 wk)**; a log-linear fit to weeks 37–40 gives **−9.0%/week** with the current point 11% above the
fitted line; the rebound is corroborated by positivity (12.71% → 16.08% pooled on an identical 1 511-sample
Mon–Thu base) and concentrated in North Kivu (+37.9%, 28.4% positivity on 2 October, Alimbongo newly
affected), while Ituri is up only 9.8% and Haut-Uélé, Tshopo, Bas-Uélé and Sud Ubangi are flat or
quiescent. *Deaths:* weekly confirmed deaths 276 → 284 → 222 → 192 → **≈222**; ratios 1.029, 0.782, 0.865,
**1.156**; the 2-week rate is exactly **1.000**; the last observed day printed **38 deaths**, 22 of them
community deaths; the daily series (23, 30, 28, 36, 24, 38) is markedly noisier than the case series.
Deaths lag cases by the onset-to-death interval, so the death curve is currently tracking the *smaller*
case cohorts of weeks 38–39 and will inherit week 40's rebound with a lag.

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now
(W(0) = 448 cases, 222 deaths), not by the extreme touched; up-then-down and down-then-up paths are
`plateau`. Each metric's bands are set from **its own** series.

* `continued_trend`: the present regime persists — the honest width of the current-rate estimate. For
  **cases** the window estimates are 0.9218 / 0.9712 / 0.9351 (3-, 2- and 4-week) against 1.1697
  (1-week), so the envelope is taken as a sustained weekly ratio in **[0.88, 1.04]**. For **deaths** they
  are 0.9212 / 1.0000 / 0.9470 against 1.1563, so the envelope is **[0.89, 1.06]**. This is the direct
  application of last round's lesson: the band is the width of the *estimate*, not a narrow collar on the
  median.
* `peak_decline`: a decisive sustained steepening below the envelope — cases ratio < 0.88, deaths < 0.89.
  (The outbreak's own peak is behind it, so this regime reads as *the post-peak decline resuming
  decisively after the stall*.)
* `reacceleration`: a decisive sustained rise above the envelope — cases ratio > 1.12, deaths > 1.14.
* `plateau`: the band between the envelope top and the reacceleration floor (cases 1.04–1.12, deaths
  1.06–1.14), **plus** all paths that end inside the `continued_trend` band having reversed direction
  mid-window (the shape correction below).

Level thresholds (peak_decline floor | continued ceiling | reacceleration floor):

| horizon | cases | deaths |
|---|---|---|
| +1 | 394.2 \| 465.9 \| 501.8 | 197.6 \| 235.3 \| 253.1 |
| +2 | 346.9 \| 484.6 \| 561.0 | 175.8 \| 249.4 \| 288.5 |
| +3 | 305.3 \| 503.9 \| 629.4 | 156.5 \| 264.4 \| 328.9 |
| +4 | 268.7 \| 524.1 \| 704.9 | 139.3 \| 280.3 \| 374.9 |

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles is converted
to the weekly new-case (or new-death) count in the week ending `horizon_date`. For `+2..+4` that is
W = leg − backfill (−4 cases, −2 deaths). For `+1` the leg also contains the 10-03/10-04 weekend, which is
tightly constrained by the five observed weekdays, so **90% of each quantile's deviation from the median
leg is allocated to week 41 and 10% to the weekend**: W(+1) = 442 + 0.9 × (leg − 569) for cases and
219 + 0.9 × (leg − 288) for deaths. Every path is then classified by which band its endpoint falls in and
the path weights summed.

Worked examples (cases):

* **+1.** W ladder = 314 (5th), 339, 357, 372, 385, 397, 409, 420, 431, **442** (50th), 454, 465, 478,
  492, 506, 523, 550, 583, 632 (95th).
  P(W < 394.2) interpolates between the 25th (385) and 30th (397): 0.25 + (9.2/12) × 0.05 = **0.2883**
  → raw `peak_decline`. P(W ≤ 465.9) between the 60th (465) and 65th (478): 0.60 + (0.9/13) × 0.05 =
  **0.6035**, so raw `continued_trend` = 0.6035 − 0.2883 = **0.3152**. P(W ≤ 501.8) between the 70th (492)
  and 75th (506): 0.70 + (9.8/14) × 0.05 = **0.7350**, so raw `plateau` = **0.1315** and raw
  `reacceleration` = **0.2650**. Sum 1.0000 ✓
* **+4.** W ladder = 191, 223, 248, 269, 289, 308, 327, 346, 365, **385**, 406, 429, 453, 481, 512, 561,
  627, 723, 889. P(W < 268.7) = 0.15 + (20.7/21) × 0.05 = **0.1993**; P(W ≤ 524.1) = 0.75 + (12.1/49) ×
  0.05 = **0.7623** ⇒ raw `continued_trend` **0.5630**; P(W ≤ 704.9) = 0.85 + (77.9/96) × 0.05 =
  **0.8906** ⇒ raw `plateau` **0.1283**, raw `reacceleration` **0.1094**. Sum 1.0000 ✓

Two documented adjustments to the raw level-based reading:
1. **Shape correction (+2..+4).** A level-only rule mis-classifies paths that reach the band by reversing
   direction mid-window; by the specification those are `plateau`. The share of in-band paths doing so is
   taken as **0 / 12% / 20% / 26%** of the `continued_trend` mass at +1/+2/+3/+4 — **up from last round's
   0/6/12/18%**, because the series has now reversed direction twice in three weeks (475 → 383 → 448) and
   a four-week window offers three realistic chances to reverse and return. At +4: 0.5630 × 0.26 =
   **0.1464** moved ⇒ ct 0.4166, pl 0.2747.
2. **Sustainment qualifier at +1.** A single week cannot establish a sustained regime change in either
   direction, and week 40 has just shown that a single week can move ±20% without a regime change. 0.06 of
   the raw +1 `peak_decline` mass is returned to `continued_trend` and 0.06 of the raw `reacceleration`
   mass moved to `plateau` (0.09 and 0.08 respectively for deaths, whose weekly ratios have ranged
   0.78–1.16).

**DRC cases:** `continued_trend` **0.37 / 0.41 / 0.42 / 0.42**; `plateau` **0.19 / 0.21 / 0.24 / 0.27**;
`peak_decline` **0.23 / 0.22 / 0.21 / 0.20**; `reacceleration` **0.21 / 0.16 / 0.13 / 0.11**
(each set sums to 1.00; `any_substantial_change` **0.63 / 0.59 / 0.58 / 0.58**).

**DRC deaths** are derived the same way from their own leg ladders and their own envelope [0.89, 1.06].
Raw: +1 pd 0.3383, ct 0.2761, pl 0.1084, re 0.2772; +2 pd 0.2914, ct 0.4331, pl 0.1165, re 0.1590;
+3 pd 0.2861, ct 0.4756, pl 0.1056, re 0.1327; +4 pd 0.2715, ct 0.5165, pl 0.1083, re 0.1037. After the
shape correction and a documented **lag adjustment** at +2..+4 (deaths cannot fall materially faster than
cases for long, so about 0.03 of the `peak_decline` mass is returned to `continued_trend` at each of +2,
+3 and +4) the result is: `continued_trend` **0.37 / 0.41 / 0.42 / 0.41**; `plateau`
**0.19 / 0.17 / 0.20 / 0.24**; `peak_decline` **0.25 / 0.26 / 0.25 / 0.24**; `reacceleration`
**0.19 / 0.16 / 0.13 / 0.11**; `any_substantial_change` **0.63 / 0.59 / 0.58 / 0.59**.

All values are interior; the series are point-in-time and are **not** monotone (`continued_trend` rises
then flattens, `plateau` rises, `peak_decline` falls slowly, `reacceleration` falls sharply) — which the
specification permits. `reacceleration` is highest at +1 and falls with horizon because the
reacceleration *level* threshold compounds geometrically (1.12^k) faster than the predictive distribution
widens, so sustaining +12%/week for four weeks is much harder than for one; `plateau` rises with horizon
for the mirror reason plus the accumulating shape correction.

## 5. Spillover (`forecasts/all/spread/2026-10-06.csv`)

`source_countries = DRC`. Nine land-border neighbours + `ANY_NEIGHBOUR`; Kenya and Ethiopia excluded (no
land border with DRC). WHO's rapid risk assessment is unchanged and still dated **20 September 2026** —
risk of further spread **very high within DRC**, **high for neighbouring countries sharing land borders**,
low elsewhere — with the Dungu/South Sudan statement and the mobility-corridor list (Butembo–Beni–Goma;
Bunia–Komanda–Mambasa–Nia-Nia–Kisangani; Bunia–Mongbwalu–Wamba–Isiro; Bunia–Nizi–Mahagi;
Bunia–Tchomia/Lake Albert; Beni–Kasindi). INSP repeats in its key messages for **1 and 2 October** both
the need to **pursue cross-border surveillance with South Sudan** and the need to strengthen preparedness
in the **Fluvial Corridor, notably Sud Ubangi**. The 13 September priority categorisation stands: DRC
**1A**; **Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda 1B**; **Angola, Ethiopia,
Tanzania, Kenya, Zambia 2**, with ten of the 11 high-priority countries holding completed repeat
readiness assessments.

Terminal (+4, 30 days) importation probabilities and their in-repo drivers:

* **Uganda 0.300** (prior round 0.270) — **the largest upward move, and it mirrors §3.5 exactly.**
  *Precedent:* 20 confirmed cases, **15 imported, 5 local**, most recently a DRC–Uganda truck driver
  symptomatic 15 June. *Up:* the Uganda-facing province has **reversed from decline to +37.9%/week**;
  **Beni, Butembo, Katwa, Kyondo, Mabalako, Musienene, Lubero, Kalunguta and Kayna all notified on
  2 October**, **Oicha and Mutwanga — the Kasindi–Bwera crossing zone — on 1 October**, and **Alimbongo
  became a newly affected health zone on 2 October**; North Kivu's positivity reached **28.4%** and it
  took **50.0%** of the day's national confirmations; its cumulative CFR of **59.0%** points to late
  detection; **28.3% of its hospitalised patients are outside the compliant network**; its contact
  follow-up is the country's weakest (**78.5%**); **98 712–100 612 travellers/day** are recorded in the
  province. *Down:* Uganda is case-free for **103 days** with 0 active contacts, 831/831 contacts
  completed and **3 525 persons tested for 20 cases (0.57% positivity)**; Priority 1B with a completed
  repeat readiness assessment; all strategic points of entry and control 100% functional with **97.0%** of
  268 489 daily travellers screened.
  *Base rate:* 0 events in **14.714 weeks** (103 days) ⇒ Jeffreys weekly hazard 0.5/(14.714 + 0.5) =
  0.5/15.214 = **0.032864** ⇒ over 30 d = 4.2857 weeks, 1 − exp(4.2857 × ln 0.967136) =
  1 − exp(−0.143216) = **0.133**; lifted for the corridor, the traveller volumes, the realised 15-import
  precedent and the North Kivu rebound ⇒ **0.300**. P(local | imported) = **0.40** (5 local followed
  15 imports — the only data-anchored ratio in this file) ⇒ local **0.120**.
* **South Sudan 0.175** (prior 0.190) — trimmed. **Dungu has notified no further confirmed case since
  18 September** (14 days at the anchor) and Haut-Uélé's weekly total is drifting down (30 → 24 → 23),
  with Isiro silent since 28 September and Pawa since 30 September. The level stays high because
  Haut-Uélé is still notifying daily (Wamba and Rungu on 2 October, Boma Mangbetu on 1 October), its
  measurement is the worst of the reporting provinces (**only four of seven health zones report
  infection-prevention activity**, Pawa and Boma Mangbetu transmit no psychosocial data, the province is
  absent from the point-of-entry table, the Wamba treatment centre has **no water source**, the Gbonzunzu
  population is hostile, only **2 of 15** assessed facilities reach an 80% IPC score, and its positivity
  was **37.5% on three of eight samples** on 1 October), and INSP repeats the South Sudan cross-border
  message on both of the last two reporting days. *Offsets:* Priority 1B; completed repeat readiness
  assessment; regional deployments; a Juba training-of-trainers already delivered. Local ratio 0.37 ⇒
  **0.065**.
* **Central African Republic 0.100** (prior 0.110) — trimmed. **Sud Ubangi has notified no confirmed case
  since 22 September** and none on 30 September, 1 or 2 October; **Bas-Uélé none since 26 September**,
  with **all seven of its 2 October samples negative**. But the silence is partly a referral failure:
  Bas-Uélé recorded **156 alerts on 2 October, validated 20 suspected cases, investigated all 20 and
  transferred none**, has **no standards-compliant treatment centre and no ambulance**, holds 16 suspected
  patients in non-compliant isolation, is down to **25 kg of chlorine with diesel out of stock**, and
  carried out **no safe burial at all on 30 September or 1 October**; Buta remains silent since 12 August
  with strong resistance to swabbing at Bomea. *Offsets:* Priority 1B; completed repeat readiness
  assessment; IPC and case-management inputs delivered to Buta, Ganga and Viadana; three functional triage
  points at Buta; compassionate vaccination started at Viadana on 2 October. Local ratio 0.35 ⇒ **0.035**.
* **Republic of the Congo 0.080** (prior 0.088) — trimmed. The same Ubangi-river driver (Bulu faces RoC)
  plus the **Kisangani river hub**: Makiso-Kisangani notified on 2 October and Mangobo on 28 September,
  but INSP records a **lull in Tshopo relative to the previous 72 hours**. Against that, Tshopo's
  readiness is weak (the Makiso-Kisangani incinerator is broken, facility assessments find missing triage
  areas and poor waste management, INSP proposes the provisional closure of one establishment) even as it
  builds (Meteo CTE extended to 30 beds, Bafwasende CTE and Kongakonga isolation unit under construction,
  150 private-sector providers trained). Local ratio 0.32 ⇒ **0.026**.
* **Rwanda 0.075** (prior 0.072) — raised slightly, for the same reason as Uganda. **Goma remains
  `ended`** (last case 25 May) and **South Kivu `ended`** (29 May, and it transmitted no alert data at all
  for 2 October), but **Lubero, Kayna and Musienene all notified on 2 October** on the RN2 axis toward
  Goma and **Alimbongo, in the same corridor, became newly affected on 2 October**. Priority 1B with a
  completed repeat readiness assessment. Local ratio 0.35 ⇒ **0.026**.
* **Burundi 0.040** (prior 0.038) — essentially unchanged; adjacent South Kivu is `ended` and silent, so
  only the general North Kivu rebound lifts it. Priority 1B, completed repeat readiness assessment,
  ongoing regional deployment. Local ratio 0.36 ⇒ **0.014**.
* **Tanzania 0.020, Zambia 0.013, Angola 0.011** (prior 0.019 / 0.013 / 0.010). No affected zone adjacent
  (South Kivu `ended`; Sud Ubangi and Bas Uélé are remote from all three; Angola's DRC border provinces
  are unaffected); all three are Priority 2 with completed repeat readiness assessments. Local
  **0.006 / 0.004 / 0.003**.

**Drivers I could not assess** and have therefore carried only as a structural prior, flagged: the
*sensitivity of neighbour detection*, which sets the local:imported ratio at 0.27–0.37 for every neighbour
except Uganda (whose 0.40 is data-anchored at 5 local per 15 imports); the volume of informal crossings on
the Ubangi river and on the Dungu–South Sudan frontier (no in-repo data); neighbour-side testing volumes
other than Uganda's 3 525; and the operational status of neighbour-side points of entry, which no
in-repo source reports.

**Hazard accumulation.** Weights **0.31 / 0.55 / 0.78 / 1.00** against the elapsed-day fractions
9/30 = 0.300, 16/30 = 0.533, 23/30 = 0.767, 1.000 — only marginally front-loaded, because unlike last
round the median national path is nearly flat over the window, so the daily hazard is close to constant;
the small forward shading reflects North Kivu's modelled hump at week 41 followed by decline.

**`ANY_NEIGHBOUR` = 1 − Π(1 − p_i)**, under an assumption of **approximate conditional independence**:
the nine hazards act on nine different frontiers, corridors and health-zone clusters, and the one common
driver — national prevalence and its border-province composition — is already embedded in each `p_i`, so
the residual dependence is weak and positive. Weak positive dependence would shade `ANY` marginally down;
the values are therefore a mild upper estimate within the stated bounds.
Imported **0.228 / 0.376 / 0.497 / 0.594** (Σp_i = 0.251 / 0.447 / 0.636 / 0.814; max p_i = 0.093 / 0.165
/ 0.234 / 0.300); local **0.089 / 0.154 / 0.214 / 0.267** (Σp_i = 0.092 / 0.164 / 0.234 / 0.299;
max p_i = 0.037 / 0.066 / 0.094 / 0.120). Worked example at +4 imported:
Π(1−p_i) = 0.700 × 0.825 × 0.900 × 0.920 × 0.925 × 0.960 × 0.980 × 0.987 × 0.989 = **0.406215** ⇒ ANY =
**0.593785 → 0.594**, and 0.300 ≤ 0.594 ≤ 0.814 ✓. Every series is non-decreasing, `local ≤ imported` for
each neighbour and for the aggregate at every horizon, and all probabilities are interior (0.001–0.594).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-10-06.csv`)

Signals triangulated for DRC at **2026-10-02**:

1. **Observed-vs-plausible CFR.** Reported 4 080/8 442 = **48.330%**. Provincial spread runs **46.0%
   (Ituri** — the best-ascertained province, a 1 015-bed base at 37.2% occupancy and decentralised
   testing) to **59.0% (North Kivu**, 28.3% of patients outside the compliant network, which INSP itself
   reads as very late detection). Taking death ascertainment **0.700** and a true CFR of **40%**: true
   deaths = 4 080/0.700 = **5 828.6**; true cases = 5 828.6/0.40 = **14 571.4**; case reporting rate =
   8 442/14 571.4 = **0.579**. At a true CFR of 38%: 15 338.4 ⇒ **0.550**. At 42%: 13 877.6 ⇒ **0.608**.
   Central **0.55–0.61**, midpoint **0.58**.
2. **The decisive negative move: the measurement base is flat and the yield is rising.** Pooled across
   Ituri and North Kivu on matched Mon–Thu windows, samples **1 511 → 1 511 (0.0%)** while positivity rose
   **12.71% → 16.08% (+26.5%)**; nationally, daily positivity rose to **20.4% on 2 October** on only
   **323 samples**, against 474 and 452 on the two preceding days. A *rising* positivity on a flat or
   shrinking denominator means detection is not keeping pace with incidence — the exact mirror of the
   signal that drove last round's upgrade to 0.585, and the reason the rate is now moved down.
3. **Laboratory capacity is not the constraint.** 26 active laboratories (ten open RT-PCR, 16
   near-point-of-care) with combined capacity **above 4 700 samples/day** against actual throughput of
   **270–474/day**. The binding constraint is upstream of the laboratory.
4. **Case-finding effort is high but unstable.** Alerts 2 402 (1 Oct) and 2 493 (2 Oct) with 99.6% and
   99.9% verified and **100% of validated suspects investigated** — but on 30 September only **1 556 of
   the day's alerts (57.9%) were verified**, "the lowest verification share of the series", leaving more
   than a thousand alerts unverified in a single day.
5. **The cascade breaks at referral.** Only **207 of 405 investigated validated suspects (51.1%)** were
   transferred to a transit or treatment centre on 2 October (50.9% on 1 Oct, 54.0% on 30 Sep). About half
   of investigated suspects remain in the community on the day of investigation — both a transmission risk
   and a detection risk.
6. **Contact follow-up is deteriorating**: 78.7% (29 Sep) → 80.6% → 81.3% → **73.1% (2 Oct)**, far below
   the 95% threshold, with **North Kivu the weakest (78.5%)** and Ituri at 82.9%; INSP's own comparators
   do not reconcile and the denominator moved **31 092 → 32 654 in a single day**.
7. **Ring opening in the epicentre fell back**: Ituri **18 of 29 (62.1%) on 1 October** and **21 of 39
   (53.8%) on 2 October**, attributed to want of teams at Komanda, Mangala and Mandima **and a strike of
   the teams at Bunia**; North Kivu **15 of 25 (60.0%)** with household decontamination at **7 of 30
   (23.3%)**.
8. **Community-level reporting is thin.** Ituri's community-engagement completeness covered only
   **9 of its 28 affected health zones (32.1%)** on 1 and 2 October (8 of 28 on 30 September); North Kivu
   notified **466 of 650 expected community alerts (71.7%)**.
9. **Detection at death remains a large share of detection**: **115 of the 405 suspected cases validated
   nationally on 2 October (28.4%)** were validated among the dead (28.7% on 30 Sep, 24.9% on 1 Oct), and
   community deaths were **57.9% (2 Oct), 77.8% (30 Sep) and 79.2% (1 Oct)** of confirmed deaths — roughly
   one confirmation in three is still made only at death.
10. **Bodies still escape ascertainment.** Ituri acted on **49 of 69 safe-burial alerts (71.0%)** and
    swabbed 38 bodies on 2 October, leaving **10 unswabbed** for want of inputs and teams at Mandima or
    family refusal — and **27 unswabbed on 1 October**; Bas-Uélé carried out **no safe burial at all on
    30 September or 1 October** and lost one of three to a failure at Buta on 2 October; Haut-Uélé lost one
    of seven to a refusal at Isiro. Against that, **North Kivu acted on 51 of 51 alerts (100%) and swabbed
    all 51** on 2 October.
11. **No infection-prevention or hygiene kit was supplied anywhere in Ituri** on 30 September, 1 October
    or 2 October — not one household, health establishment or school.
12. **Whole provinces report irregularly.** Only **four of Haut-Uélé's seven health zones** reported
    infection-prevention activity; Pawa and Boma Mangbetu transmit no psychosocial data; **South Kivu
    transmitted no alert data at all for 2 October**; Haut-Uélé, Bas-Uélé, South Kivu and Sud Ubangi are
    all absent from the point-of-entry table.
13. **Bas-Uélé is a structural detection hole**: an intact alert stream (156 alerts, 20 validated, all
    investigated) with **zero referrals**, no compliant treatment centre and no ambulance.
14. **Health-worker infections continue** (cumulative **258 → 270 by 1 October**, +12 in two reporting
    days; not reported at all on 2 October) — evidence of continuing undetected exposure.
15. **Treatment and isolation capacity is good and growing** (Ituri 37.2% occupancy, North Kivu compliant
    base 354 → ≈430 at 63.0%, Meteo CTE extension, Bafwasende CTE, Kongakonga isolation unit, Mabalako CTE
    validated), which supports case ascertainment at the margin and is the main countervailing positive.

**Signals I could not assess:** no in-repo estimate of the fraction of infections that are
paucisymptomatic and never present; no serosurvey; no capture–recapture; no explicit onset-to-report
delay distribution (bearing on §7); and no denominator for suspected cases never tested, since the
suspected-case columns of the daily file are stale at 2026-08-04.

⇒ **DRC cases `reporting_rate` 0.565** (50% 0.462–0.662; 90% 0.360–0.765) ⇒ `underreporting_rate`
**0.435** (0.338–0.538; 0.235–0.640) and `underreporting_factor` **1.77** (1.51–2.16; 1.31–2.78).
A **deterioration** on last round's 0.585, driven by signal 2 (the positivity reversal), signals 4–8
(verification collapse, 51% referral, 73.1% follow-up, 53.8% ring opening under strike, 32.1% community
completeness) and signals 11–13, partly offset by 3 and 15. The median is set just below the CFR
triangulation's 0.58 because the CFR route is insensitive to a simultaneous fall in case *and* death
detection, whereas the cascade signals are one-sided negatives.

**DRC deaths `reporting_rate` 0.700** (0.625–0.768; 0.500–0.868) ⇒ **0.300** (0.232–0.375; 0.132–0.500)
and factor **1.43** (1.30–1.60; 1.15–2.00). A marginal deterioration on last round's 0.715: the community
share of confirmed deaths rose again (**77.8% on 30 September, 79.2% on 1 October**, against 61.3% in
WHO's week-38 consolidation), Ituri left **27 then 10 bodies unswabbed**, Bas-Uélé buried nobody safely on
two consecutive days and Haut-Uélé lost one to a refusal at Isiro. Held up by North Kivu's **51 of 51**
burial coverage with 51 swabs and by Ituri's 71.0% coverage.

Factor legs mirror correctly: 1/0.565 = **1.77** (median), 1/0.662 = **1.51** is the *lo50*,
1/0.462 = **2.16** the *hi50*, 1/0.765 = **1.31** the *lo90*, 1/0.360 = **2.78** the *hi90*; and for
deaths 1/0.700 = 1.43, 1/0.768 = 1.30, 1/0.625 = 1.60, 1/0.868 = 1.15, 1/0.500 = 2.00.

**Arithmetic closure.** Implied true CFR = (4 080/0.700)/(8 442/0.565) = 5 828.6/14 941.6 = **39.01%**
against the reported 48.330%; and 0.39009 × (0.700/0.565) = 0.39009 × 1.238938 = **0.48327** ≈ the
observed 0.48330 (rounding) — the reported CFR is exactly the true CFR times the death:case ascertainment
ratio. Last round the pair was 0.715/0.585 = 1.22222 with an implied true CFR of 39.57%; this round the
ascertainment ratio **widens to 1.23894** (case detection deteriorated slightly more than death
detection) and the implied true CFR falls **39.6% → 39.0%**, which sits comfortably below the outbreak's
reported provincial range (46.0–59.0%) and far below its 64.84% known-outcome CFR.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast). Had it applied, the "Uganda ≤ DRC"
constraint would have been **violated**: 3 525 persons tested for 20 confirmed cases (0.57% positivity)
with 831/831 contacts completed implies a reporting rate near 0.90, far above DRC's 0.565. Emitting no
Uganda row is the coherent choice, not an omission.

## 7. Late reporting for the 2026-10-04 cohort (`forecasts/all/future_underreporting/2026-10-06.csv`)

**Definition.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in the
seven days **28 September – 4 October 2026**, restricted to those that will *eventually* be reported as
confirmed. All three quantities are fractions **of that eventually-reported cohort** — which is what makes
the specification's coherence identity `reporting_rate × (1 − still_unreported_+k)` = share of the
cohort's *true* cases reported by `+k` arithmetically valid. This is the same basis as the previous round,
so the two are directly comparable.

**Right-truncation as seen on 2026-10-06.** Five of the cohort's seven days (28 Sep – 2 Oct) are covered
by reports — INSP n°137–n°141 and Africa CDC briefs for 29 September, 1 and 2 October, the last two
screened 2026-10-06 — while `screened_reports.json` contains **no report of any kind for data date
2026-10-03 or 2026-10-04**. That is a wider bulletin truncation than last round's (6 of 7 days covered).
But the binding truncation for an **onset-dated** cohort is not the missing bulletin: it is the
onset-to-confirmation delay, because a case with onset on, say, 1 October is not confirmed until its
alert, investigation, sampling and laboratory result have run.

**Delay evidence actually available in the repo (and what is missing).**
* *Fast upstream steps:* alert verification **99.6–99.9%** on 1 and 2 October and **100%** of validated
  suspects investigated on both days (95.8% on 30 September).
* *The slow step:* only **51.1%** of investigated validated suspects were transferred to a transit or
  treatment centre on 2 October (50.9% on 1 Oct, 54.0% on 30 Sep) — about half are not sampled in a
  treatment or transit centre on the day of investigation. This is materially faster than the 35.0%
  isolation-within-24h recorded in WHO's week to 20 September, and the delay curve is shifted slightly
  faster than last round's accordingly.
* *Laboratory turnaround is not the constraint:* 26 laboratories with >4 700 samples/day of capacity
  against 270–474 analysed per day, 16 of them near-point-of-care platforms sited inside health zones.
* *Roughly a third of confirmations are made at death:* **115 of 405 validated suspects (28.4%)** were
  validated among the dead on 2 October, and community deaths confirmed by post-mortem swab were
  **57.9–79.2%** of confirmed deaths over the last three days — for that fraction the onset-to-confirmation
  delay is essentially the onset-to-death interval.
* *One brake:* **Bas-Uélé's 18 samples of 1 October were sent to the Isiro laboratory in Haut-Uélé with
  results still awaited**, and the province has no local confirmation route — a small, identified source
  of dragged delay.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curve below is a structural construction anchored on
  the bullets above and on general epidemiology of filovirus surveillance, and is flagged as the largest
  single judgement in this deliverable.

**Case delay curve adopted** (cumulative share of an onset-cohort confirmed within *d* days of onset):
F(0)=0.025, F(1)=0.080, F(2)=0.165, F(3)=0.275, F(4)=0.390, F(5)=0.505, F(6)=0.605, F(7)=0.670,
F(8)=0.725, F(9)=0.775, F(10)=0.818, F(11)=0.858, F(12)=0.900, F(13)=0.940, F(20)=0.984, F(27)=0.992,
F(34)=0.997 (median ≈ 5 days). Averaging over the seven onset days of the cohort (onset on day *j* has
7 − *j* days available at the week's end):
share confirmed by **2026-10-04** = (0.605+0.505+0.390+0.275+0.165+0.080+0.025)/7 = 2.045/7 = **0.292**
→ **0.295** (rounded up for the 16 near-point-of-care platforms sited inside the affected health zones)
⇒ `unreported_this_week` = **0.705**.
By the end of **+1** the available delays are 7–13 days ⇒ share
(0.940+0.900+0.858+0.818+0.775+0.725+0.670)/7 = 5.686/7 = **0.812**; by **+2** (14–20 d) ⇒
(0.984+0.981+0.978+0.974+0.968+0.961+0.952)/7 = 6.798/7 = **0.971**; by **+3** (21–27 d) ⇒ **0.989**;
by **+4** (28–34 d) ⇒ **0.995**.
⇒ `still_unreported_fraction` **0.188 / 0.029 / 0.011 / 0.005** and `late_report_fraction`
**0.517 / 0.159 / 0.018 / 0.006**.
Identity on the median scenario: 0.517 + 0.159 + 0.018 + 0.006 + 0.005 = **0.705** ✓

**Death delay curve adopted.** Deaths are dated by date of death and split, on the five observed days of
the cohort, **48 facility / 108 community = 30.8% / 69.2%** (13+6+8+5+16 intra-CTE against 17+22+28+19+22
community). A facility death is a death in an already-confirmed patient and enters the same day's bulletin
(F(0)≈0.85); a community death requires a post-mortem swab and a laboratory result (F(0)≈0.22, F(1)≈0.55,
F(2)≈0.78). Blending: F(0)=0.414, F(1)=0.667, F(2)=0.835, F(3)=0.906, F(4)=0.937, F(5)=0.955, F(6)=0.967
⇒ same-week share = 5.681/7 = **0.812**, trimmed to **0.805** for the 27 and 10 unswabbed Ituri bodies,
Bas-Uélé's two burial-free days and the Isiro refusal ⇒ `unreported_this_week` = **0.195**.
The same trim (declining with horizon: 0.0054 at +1, 0.0036 at +2, 0.0023 at +3, 0.0011 at +4) is applied
to the later cumulative shares, giving 0.980 / 0.992 / 0.996 / 0.998.
⇒ `still_unreported_fraction` **0.020 / 0.008 / 0.004 / 0.002** and `late_report_fraction`
**0.175 / 0.012 / 0.004 / 0.002**. Identity: 0.175+0.012+0.004+0.002+0.002 = **0.195** ✓

**Why deaths are much less truncated than cases:** the death cohort is indexed by an event that is itself
the detection trigger for roughly 70% of it and that occurs inside a treatment centre for the other 30%,
whereas the case cohort is indexed by an event (onset) that precedes every step of the detection cascade —
and that cascade now has a documented ~49% same-day failure at the referral step.

**Intervals.** Quantiles are built from 19 scenarios indexed by the delay-curve speed (median 3.5 days at
the fast end, 7.5 days at the slow end) with a second, orthogonal driver for tail shape (fast laboratory
catch-up — evidenced by the >4 700/day spare capacity and the 16 near-point-of-care platforms — versus a
dragged backlog, evidenced by Bas-Uélé's samples awaiting results at Isiro, its diesel stock-out and the
Bunia team strike). Because the map from scenario to *incremental* `late_report_fraction` is non-monotone
(a slower curve both delays and flattens the arrivals), the identities hold exactly on each scenario but
only approximately at the quantile level, as the specification allows.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases lo90
0.095 ≥ 0.010 ≥ 0.003 ≥ 0.001 and hi90 0.335 ≥ 0.105 ≥ 0.058 ≥ 0.033; deaths lo90 0.007 ≥ 0.002 ≥ 0.001
≥ 0.000 and hi90 0.066 ≥ 0.032 ≥ 0.018 ≥ 0.011) and never exceeds `unreported_this_week` at the same
level. All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive
   distribution** as the Numbers file: each of the 19 leg quantiles is converted to the weekly new count in
   the week ending `horizon_date` (W = leg − backfill at +2..+4; W(+1) = 442 + 0.9 × (leg − 569) for cases
   and 219 + 0.9 × (leg − 288) for deaths, allocating 90% of the deviation to the forecast week and 10% to
   the tightly-constrained weekend nowcast) and the mass in each level band is summed — **every path is
   classified, not the median** (§4 shows the +1 and +4 arithmetic in full). The median path's weekly
   ratios (0.9866, 0.9615, 0.9529, 0.9506; Rt ≈ 0.97 → 0.90) sit inside the `continued_trend` envelope
   [0.88, 1.04] at all four horizons, which is why that regime is modal (0.37 → 0.42) even though its
   probability is well below last round's 0.51: the envelope is wide, but so is the predictive
   distribution, and `reacceleration` now carries real mass (0.21 at +1) because the +17% week is in the
   data. **Changed from the first pass:** the first component build carried North Kivu forward at its
   observed +37.9% for one more week (giving week 41 ≈ 480 and `reacceleration` ≥ 0.30 at +1). It was
   revised down to ×1.031 once the capacity reads were applied — the compliant bed base rose 354 → ≈430
   with occupancy falling to 63.0%, burial coverage hit 51 of 51 with 51 swabs, and the Mabalako CTE was
   validated — all on the same two days as the acceleration.
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   5 October – 1 November**, at the §6 pair (cases 0.565, deaths 0.700). The assumption is defensible but
   is the weakest link this round: the mechanism that moved the rate — testing volume flat while incidence
   rose — could persist or reverse, and national throughput (270–474/day) is less than a tenth of capacity
   (>4 700/day), so a volume response is possible at any time. If it comes, reported counts would rise
   faster than true incidence; that possibility lives in the upper tail of §3.7, not in the median. The
   reported death-to-case relationship is kept consistent with the *different* ascertainment of the two
   metrics: the implied true CFR is **39.01%** and the reported CFR is exactly
   0.39009 × (0.700/0.565) = **48.33%**; the forecast cumulative CFR rises only to **48.51%** at +4, which
   would require the ascertainment ratio to drift from 1.23894 to 0.48513/0.39009 = **1.24362**, i.e.
   +0.4% — so essentially the whole CFR drift in the Numbers file is the **lag** of deaths behind a slowly
   falling case curve, not any assumed ascertainment change. Because both reporting rates moved down
   together and the death rate moved less, the death bands are held wider than the case bands at matching
   horizons (§3.7).
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
   never arrive (case `underreporting_rate` 0.435, deaths 0.300), §7 the delay among reports that do
   (case `unreported_this_week` 0.705 of the eventually-reported cohort, deaths 0.195). The implied share
   of the **cohort's true** cases reported by `+k` is `reporting_rate × (1 − still_unreported_+k)`:
   cases **0.167 (week end) → 0.459 (+1) → 0.549 (+2) → 0.559 (+3) → 0.562 (+4)**, converging on the
   permanent 0.565; deaths **0.564 → 0.686 → 0.694 → 0.697 → 0.699**, converging on 0.700. Both are
   plausible: roughly one in six of the week's true infections is laboratory-confirmed inside the week
   itself, rising to about four in seven within a month, while well over half of the week's true deaths
   are confirmed within the week because about 70% of confirmed deaths are detected *at* death. The two
   files do not overlap: `still_unreported_+4` is a small residual (0.005 cases, 0.002 deaths) and the
   permanent loss lives entirely in §6.
4. **Late reporting ↔ numbers.** The DRC series is indexed by **confirmation date**, so the
   onset-to-confirmation delay of §7 is already embedded in the observed weekly confirmations; §7's
   backfill therefore adds **nothing** to §3.1's counts beyond the explicit **+4/week** retrospective
   allowance (which covers additions to *already past* confirmation dates, and has been exactly zero for
   six consecutive weeks). The two files are kept consistent in three concrete ways. First, the
   **10-03/10-04 weekend** is handled once and only once: it is the missing portion of the §7 cohort *and*
   the first two days of the §3.1 `+1` leg, and it enters the +1 median explicitly as **122 cases /
   66 deaths**, with only 10% of the leg's quantile spread allocated to it (§4) because five observed
   weekdays constrain it tightly. Second, **the recent rise is read through §7's lag**: with a median
   onset-to-confirmation delay of about five days, week 40's confirmations reflect onsets centred around
   **23–29 September**, so the +17% printed this week is evidence about late-September transmission, and
   the *most recent* onsets — including whatever North Kivu is generating now — are still largely
   unconfirmed. That is an independent reason the `+1` leg is not set below the current run-rate. Third,
   the **absence of a WHO consolidation for two weeks** (check 5) is the reason the +4/week allowance is
   retained rather than cut to zero, and it is also why the `+1` hi90 is held at ×1.37 rather than
   narrowed.
5. **Spillover ↔ the rest.** Same anchor (2026-10-02), same horizons, same hotspot reads. The five
   deliverables agree on *where* the epidemic is going: **North Kivu accelerating along the Uganda- and
   Rwanda-facing axis** (≈160/week, +37.9%, positivity 10.4% → 13.1% Mon–Thu and 28.4% on 2 October,
   Alimbongo newly affected, CFR 59.0%, 28.3% of patients outside the compliant network), **Ituri roughly
   flat but operationally degraded** (≈258/week, ring opening 53.8% under a Bunia strike, no IPC kits for
   three days, 37 bodies unswabbed over two days), **Haut-Uélé gently declining with Dungu silent since
   18 September but badly measured** (four of seven zones reporting), **Tshopo in a lull at Kisangani**
   and **Bas-Uélé / Sud Ubangi silent but with a documented referral failure** (20 investigated, none
   transferred). Those reads map one-to-one onto the spillover moves: **Uganda 0.270 → 0.300** and
   **Rwanda 0.072 → 0.075** (the North Kivu rebound and Alimbongo), against **South Sudan 0.190 → 0.175**
   (Dungu silent), **CAR 0.110 → 0.100** and **RoC 0.088 → 0.080** (Sud Ubangi and Bas-Uélé silent, Tshopo
   in a lull) — exactly the mirror image of last round's moves, mirroring the mirror image of last round's
   provincial moves. The hazard weights are only marginally front-loaded (0.31/0.55/0.78/1.00 against
   elapsed fractions 0.300/0.533/0.767/1.000), mirroring a median path that is nearly flat rather than
   falling.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a neighbour, so
   its re-introduction hazard is counted exactly once and the "Uganda ≤ DRC" reporting-rate constraint
   cannot be violated (§6).
7. **Shared frame propagated everywhere.** `forecast_date` **2026-10-06**, `anchor_date` **2026-10-02**,
   `days_from_anchor` **9 / 16 / 23 / 30** and `horizon_date` **2026-10-11 / 2026-10-18 / 2026-10-25 /
   2026-11-01** are byte-identical in `numbers`, `turning_points` and `spread`; `underreporting` carries
   the same `anchor_date` with no horizon; `future_underreporting` carries the same `anchor_date` plus
   `current_week_ending` **2026-10-04** and `horizon_week_ending` equal to the same four Sundays. The
   nowcast W(0) = **448 / 222** of §3.1 is used identically in §3.5 (path construction), §4 (regime
   thresholds), §6 (community-death and detection-at-death shares) and §7 (cohort arithmetic).
8. **Interventions assessed, not assumed — and no pharmaceutical effect is credited.** There is **no
   licensed BDBV vaccine**: ChAdOx1 BDBV is in Phase I in the United Kingdom (50 healthy adults, first
   participant 24 July 2026, ~620 000 doses manufactured) and mRNA-1469 in Phase I in Canada (from
   4 August 2026), with initial Oxford results only *expected* by end-September and no route to deployment
   inside a window ending 1 November; WHO's standing guidance is that **licensed ERVEBO should not be used
   programmatically for Bundibugyo virus disease** because cross-protection is not established. The
   **compassionate ERVEBO vaccination of frontline personnel** (Ituri cumulative 817 at 30 September;
   Bas-Uélé 1 147, i.e. 8.7% of a 13 202 target, with the Viadana start on 2 October) is therefore not
   credited with any effect on the median path, the regime probabilities, the spillover dampening or the
   underreporting nowcast — and in any case a **temporary ERVEBO stock rupture halted vaccination and
   research in Ituri on 30 September**, with no vaccination activity reported there on 1 or 2 October, and
   Bas-Uélé's cold-chain units are not operational with neither a validated micro-plan nor vaccination
   funds available. On therapeutics, the **PARTNERS** platform trial had enrolled **515 participants**
   across five treatment centres (MBP134, remdesivir) and **EBO-PEP 299 participants** as of WHO's
   20 September reporting, with **no efficacy result reported for either**, so no mortality or transmission
   effect is credited; the death:case path (0.495 → 0.485) is set from the observed series and the
   community/facility mix, not from therapeutics. **The interventions the evidence does support within the
   window are non-pharmaceutical and are credited**: the bed expansion (North Kivu 354 → ≈430 compliant
   beds with occupancy 72.3% → 63.0%, the Mabalako CTE at Mangina validated 2 October, the Meteo CTE
   extension, the Bafwasende CTE and Kongakonga isolation unit) enters §3.5 as North Kivu's hump-then-
   decline profile and §3.6 as the downward pressure on the death:case ratio; the laboratory network
   (26 laboratories, >4 700 samples/day) enters §7 as the reason laboratory turnaround is not the delay
   constraint; conversely the **51.1% referral rate**, the **73.1% contact follow-up**, the **53.8% ring
   opening under a Bunia team strike**, the **three days with no IPC kit anywhere in Ituri** and
   **Bas-Uélé's zero referrals** enter as the reason the median does not fall quickly, as the upper tail
   of §3.7, as the `reacceleration` mass of §4 and as the downgrade in §6.

## 9. Self-check

* **Row counts:** numbers **16** (2 metrics × 2 types × 4 horizons); turning_points **40** (2 × 5 × 4);
  spread **80** (10 entities × 2 events × 4 horizons); underreporting **6** (3 quantities × 2 metrics);
  future_underreporting **18** (9 per metric).
* **Headers** match the specification exactly in all five files, including the full 19-quantile ladder
  `lo90…hi90` in `numbers`, `underreporting` and `future_underreporting`.
* **Interval ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row in all
  three interval-bearing files.
* **Numbers:** cumulative = anchor + running Σ new (8 442 + 569 + 429 + 409 + 389 = **10 238** ✓;
  4 080 + 288 + 210 + 199 + 189 = **4 966** ✓); **`+1` cumulative = anchor + `+1` new at every quantile**
  (e.g. cases lo90 8 442 + 427 = 8 869 ✓, hi90 8 442 + 780 = 9 222 ✓; deaths lo90 4 080 + 206 = 4 286 ✓,
  hi90 4 080 + 428 = 4 508 ✓); every cumulative quantile ≥ the anchor and non-decreasing across horizons at
  all 19 levels (cases lo90 8 869 < 9 149 < 9 385 < 9 580; hi90 9 222 < 9 926 < 10 721 < 11 614; deaths
  lo90 4 286 < 4 414 < 4 517 < 4 603; hi90 4 508 < 4 883 < 5 317 < 5 796); all values non-negative
  integers; implied cumulative CFR 48.05–49.91% at matching quantile pairs, bracketing the observed
  48.330%.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight metric-horizon cells (0.37+0.19+0.23+0.21; 0.41+0.21+0.22+0.16; 0.42+0.24+0.21+0.13;
  0.42+0.27+0.20+0.11; 0.37+0.19+0.25+0.19; 0.41+0.17+0.26+0.16; 0.42+0.20+0.25+0.13;
  0.41+0.24+0.24+0.11); `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` exactly at all eight cells; each
  metric's regimes are read from its own series and its own leg ladder; no 0.00 or 1.00; the series are
  point-in-time and non-monotone.
* **Spillover:** all 20 series non-decreasing across +1..+4; `local ≤ imported` for every neighbour and
  for `ANY_NEIGHBOUR` at every horizon; `max p_i ≤ ANY ≤ Σ p_i` at all four horizons for both events
  (+4 imported 0.300 ≤ 0.594 ≤ 0.814; +4 local 0.120 ≤ 0.267 ≤ 0.299; +1 imported 0.093 ≤ 0.228 ≤ 0.251;
  +1 local 0.037 ≤ 0.089 ≤ 0.092); all probabilities interior (0.001–0.594); the neighbour set is exactly
  the nine mandated land-border countries plus `ANY_NEIGHBOUR`.
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile with the legs correctly **mirrored** (1/0.765 = 1.31 is the *lo90*
  of the case factor, 1/0.360 = 2.78 the *hi90*; 1/0.868 = 1.15 and 1/0.500 = 2.00 for deaths); rates to
  3 dp, factors to 2 dp; deaths ≥ cases on `reporting_rate` at every quantile, as the detection-at-death
  logic requires; Uganda emits no row and the reason is documented.
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly on the
  median scenario for both metrics (0.517+0.159+0.018+0.006+0.005 = 0.705;
  0.175+0.012+0.004+0.002+0.002 = 0.195); `still_unreported` non-increasing in *k* at every quantile level
  and ≤ `unreported_this_week` at the same level; all fractions in [0, 1] to 3 dp; the identities are exact
  on every scenario and approximate at the quantile level, as specified.
* **Every current-outbreak figure above traces to one of the files listed in §1**; the five reconciliation
  checks of §2.1 close to the unit; no external or remembered outbreak numbers are used anywhere; no
  operational biological, laboratory, diagnostic or clinical implementation detail is used, restated or
  inferred.
