# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-09-29

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
`reasoning/2026-09-22_all-forecast.md` and `forecasts/all/*/2026-09-22.csv` were read as the mounted
previous forecast and are **scored** (§3.4), not copied.

**Headline this round — the decline is now corroborated by the laboratory, and the national curve has
fallen for three consecutive weeks; but the very last observed day is an epicentre flare.** Week 38
closed at **475** confirmed cases against last round's **470** nowcast (+1.1% miss — the best of the
series) and **222** deaths against 221 (+0.5%). Week 39 (21–27 Sep) nowcasts at **≈380 cases / ≈198
deaths**, a third straight decline (0.976 → 0.830 → 0.800), with the case Rt proxy now **0.59–0.84**
(centred ≈0.69) against 0.63–0.93 last round. **The decisive change is that the artifact diagnosis has
flipped.** Last round Ituri's flat week rested on 38.8% *less* testing at 60% *higher* positivity — the
signature of a contracting measurement base. On matched Mon–Thu windows this round, Ituri analysed
**749 → 821 samples (+9.6%)** and found **170 → 120 positives (−29.4%)**, positivity **22.70% → 14.62%**;
over full Mon–Sat windows Ituri's samples rose **1 100 → 1 348 (+22.5%)** while positives fell
**254 → 208 (−18.1%)** and positivity fell **23.09% → 15.43%**. Pooling the two provinces that hold
~95% of cases: samples **1 448 → 1 511 (+4.4%)**, positives **259 → 192 (−25.9%)**, positivity
**17.89% → 12.71% (−29.0%)**. That is a real decline measured on a stable-to-growing testing base, not a
measurement contraction. Against it: on **26 September** Ituri printed **57 confirmed cases, an 83.9%
one-day rise**, driven by **Mandima (25 against 9, +177.8%)** which took **43.9%** of the province's new
cases and **74.1%** of its community deaths; WHO's 21-day consolidation (31 Aug – 20 Sep vs 10–30 Aug)
still has **North Kivu +72.7% (341 → 589)** and **Mongbwalu +79.5%**; and only **35.0%** of investigated
suspected cases were isolated within 24 hours in the week to 20 September, down from 50.4%. Central
judgement: **a real decline that decelerates** — median weekly path **335 / 302 / 277 / 255** against the
current 380, i.e. about **−9.4%/week** (Rt ≈ 0.77 → 0.83), not the −20% of the last two weeks and not
the −6% of last round.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-09-26**. Eight new rows since last round: 09-19 **7 672 / 3 699**, 09-20 **7 733 / 3 732**, 09-21 **7 773 / 3 759**, 09-22 **7 820 / 3 779** (rec. 1 951, isol. 885), 09-23 **7 890 / 3 799**, 09-24 **7 946 / 3 833**, 09-25 **7 989 / 3 852**, 09-26 **8 067 / 3 901**. Both cumulative series strictly monotone throughout; **no repair needed** on cases or deaths. *One parsing artifact noted and not used:* `national_suspected_cases_in_isolation` reads **453 / 446 / 474** on 09-23/24/25, which are exactly the *national samples analysed* on those days per `npi_summary.json`; INSP's own isolation censuses for those days are **893 / 848 / …** (§2.1 note 6). Cases and deaths are unaffected. Suspected-case columns stale since 08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** (97 case-free days at the anchor: 9 days of June + 31 July + 31 August + 26 September) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, **0 current admissions, 0 active contacts**, 831 listed / 821 completed, **15 imported + 5 local**, **3 525 persons tested**, 5 465 travellers screened. Supplies the only data-anchored local:imported ratio in the spillover file |
| `data/spread-summaries/screened_reports.json` | Report inventory (l. 1290-1387): INSP dailies for data dates **09-17 … 09-26**, the 09-26 one **screened 2026-09-29 (today)**; **a new AfroWHO weekly with data of 2026-09-20, screened 2026-09-23** — so week 38 is now WHO-consolidated and only week 39 is not; Africa CDC briefs through data date **09-21** (screened 09-25). **No report of any kind for data date 2026-09-27**, which is what right-truncates the week-39 cohort (§7) |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 915-921, status **active**, last confirmed case **2026-09-26**) carrying INSP SitReps **N°130–N°135** verbatim — the daily provincial case and death decompositions used in §2.1 checks 2–3; **WHO external situation report 19, data as of 20 September: 7 733 cumulative confirmed cases and 3 732 confirmed deaths, "a further 475 confirmed cases and 222 confirmed deaths"** — an exact reproduction of the daily file; **Uganda country record (l. 4199-4207, status `ended`, last confirmed case 2026-06-21, outbreak declared over 28 July 2026)**; France (14665, `ended`) and Germany (17788, medevac) excluded as medevac-only. Province records: Ituri (1838-1844, **09-26**), North Kivu (5637-5643, **09-26**), Haut-Uélé (15689-15695, **09-26**), Bas Uélé (18576-18582, **09-26**), Tshopo (16195-16201, 09-23), **Sud Ubangi (19134-19140, 09-22 — a *second* case date, not a lone index)**, South Kivu (8713-8719, `ended`, 05-29). Health zones on the Uganda-facing axis: **Beni (10301, 09-26)**, **Katwa (6808, 09-26)**, **Oicha (9462, 09-26)**, **Mutwanga — the Kasindi–Bwera crossing zone — (18877, 09-26)**, **Mabalako (18699, 09-26)**, **Kalunguta (17961, 09-26 — re-activated after a long silence)**, Butembo (6195, 09-25), Lubero (18199, 09-23), Vuhovi (18311, 09-23), Masereka (13274, 09-23), Kyondo (9808, 09-23), Manguredjipa (19048, 09-22), Musienene (14454, 09-19), Biena (18976, 09-14), Kayna (19081, 09-04), **Goma (6991, `ended`, 05-25)**; Lake Albert/West Nile: Tchomia (12968, 09-23), Logo (12252, 09-04), Drodro (14587, 09-04), Aru (9284, `silent`, 08-28), Aungba (10662, `silent`, 08-20), Ariwara (16460, `silent`, 08-17), Mahagi (16909, `ended`, 07-27); Haut-Uélé: Wamba (15156, 09-26), Pawa (17132, 09-26), Isiro (17593, 09-23), Boma Mangbetu (17295, 09-23), **Dungu (19209, 09-18 — the newly affected zone bordering South Sudan)**, Rungu (17767, 09-02), Gombari (18369, `silent`, 08-20); Tshopo: Makiso-Kisangani (16592, 09-23), Mangobo (16776, 09-21), Kabondo (18101, 09-18), Bafwasende (18432, 09-12); Bas Uélé: **Viadana (18805, 09-26)**, Ganga (18914, 09-11), Buta (18618, `silent`, 08-12); **Bulu (19182, Sud Ubangi, 09-22)** |
| `data/context-summaries/context_summary.json` | Epidemic-trajectory record (l. 20784: WHO's 21-day provincial comparisons and INSP key messages 20–26 Sep, including the **83.9% one-day rise in Ituri and Mandima +177.8% on 26 September**); risk-assessment record (10726: WHO's **20 September** rapid risk assessment and the **Dungu/South Sudan** statement); laboratory record (8160: **26 active laboratories, >4 700 samples/day**, daily provincial positivity 18–26 Sep); alert-cascade record (29527: **isolation within 24 h of investigated suspects 50.4% → 35.0%** in the week to 20 Sep, investigation 95.6% → 99.5%); contact-follow-up record (5391: daily national and provincial rates through **26 September, 74.7%**); mortality-composition record (23618: WHO's **weekly confirmed deaths −21.8%, community 193 → 136, facility 91 → 86, community share 68.0% → 61.3%**; INSP's 22/33 on 20 Sep, 14/27 on 21 Sep, **34/49 on 26 Sep**); safe-burial record (14853: WHO 14–20 Sep coverage **86.5% (1 176/1 359)**, **Fataki 53.7% failure rate**); bed/isolation records (13036, 25561: WHO national occupancy **59.1%** on 20 Sep, North Kivu 91.2% → **63.0% of 354 beds** on 26 Sep, Ituri 43.5% → **37.4%**); IPC record (25642: **509 assessments, mean 39.5%, only 7 of 202 facilities ≥80%**); Ituri ring/community-engagement records (30469, 18645: ring opening **31.7% (20 Sep)**, reporting completeness **32.1–35.7% of 28 health zones**); North Kivu community-alert record (22943: **17.6% → 81.1% → 20.6%** of expected alerts); health-worker record (577: **six newly infected in the week to 20 Sep**, 11th/12th Tshopo providers on 22 Sep); data-provisionality record (4447: the Ituri treatment-centre death block, **408 "to be allocated" on 8 September, unrefreshed since**); points-of-entry records (7166, 16164, 15502, 23132, 30535: 243 796–269 518 travellers/day, 97.3–98.1% screened, **threats against the Butembo-axis control-point providers and vandalism at Mususa**, **six Nia-Nia points non-functional for non-payment**, **Avakubi closed for insecurity**); surveillance-data-quality records (24328, 28268: Haut-Uélé absent from the point-of-entry table, Tshopo completeness 44.4%); Tshopo record (24880: no safe blood, 2 of 99 facilities, escaped confirmed cases); readiness/priority record (6438: the **13 September Priority 1A/1B/2 recategorisation**, ten of 11 high-priority countries with completed repeat assessments); cross-border record (30781: INSP's repeated key message on **strengthening cross-border surveillance with South Sudan**, 20–26 Sep); risk-forecast record (30327: **19 currently unaffected health zones at elevated risk** after Dungu converted) |
| `data/npi-summaries/npi_summary.json` | **Provincial laboratory record (l. 3381: daily samples analysed and positives by province, 20–26 September)** — the decisive artifact-separation evidence of §3.2; alert record (793, through 26 Sep); contact-tracing record (1775, through 26 Sep); safe-burial records (2603 Ituri, 13466 North Kivu, through 26 Sep); isolation/case-management record (5555, through 26 Sep); ring/decontamination records (8360, 12888, 27438); community-engagement records (9736 Ituri, 14901 North Kivu); IPC records (14358, 17628); logistics record (6318); points-of-entry record (7166); mass-gathering guidance record (12380) |
| `data/pharma-summaries/pharma_summary.json` | Case-management record (1152, through 26 Sep); clinical record (2165: **cumulative recoveries 1 902 (20 Sep) → 2 033 (26 Sep)**); PARTNERS trial record (4576: **515 participants across five treatment centres**, MBP134/remdesivir, **no efficacy result reported**); EBO-PEP record (4828: **299 participants**, obeldesivir/remdesivir post-exposure prophylaxis, no result); vaccine-development record (5922: **no licensed BDBV vaccine anywhere**; ChAdOx1 BDBV Phase I in the UK, mRNA-1469 Phase I in Canada, initial Oxford results *expected* end-September; WHO's standing guidance that **licensed ERVEBO should not be used programmatically for BDBV** because cross-protection is not established); vaccination-pillar record (6984: compassionate ERVEBO for frontline personnel — 135/day at Bunia, **complete ERVEBO stock-out in Tshopo (0 frozen doses, 26 Sep)** and in Bas-Uélé) |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-09-22.csv`, `reasoning/2026-09-22_all-forecast.md` | The mounted previous forecast: scored in §3.4 and §8 |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-09-29** (pipeline runtime contract). Information cutoff **2026-09-29T06:00Z**;
  the newest item at or before it is INSP's report for data date **2026-09-26**, screened 2026-09-29.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread`: country record
  `status: ended`, last confirmed case **2026-06-21**, outbreak declared over 28 July 2026, **0 active
  contacts**, **97 case-free days** at the anchor. France (`ended`) and Germany (medevac) excluded.
* `anchor_date` = **2026-09-26** — the latest date on or before the cutoff on which the DRC series
  reports cumulative confirmed cases or deaths. `anchor` = **8 067 cumulative confirmed cases** and
  **3 901 confirmed deaths**. Crude CFR 3 901/8 067 = **48.357%** (WHO/INSP state 48.4%; at 09-20
  3 732/7 733 = **48.261%**). Recoveries **2 033 (26 Sep, pharma record)** ⇒ known-outcome CFR
  3 901/(3 901+2 033) = 3 901/5 934 = **65.74%**. Provincial CFRs at 26 September: **Ituri 46.0%**,
  **North Kivu 59.5%**, national 48.4%.
* The anchor is a **Saturday**, so the `+1` leg spans **8 days** (09-27 → 10-04) and the other three legs
  7 days each: 8 + 7 + 7 + 7 = **29** ✓.
* Horizons = the first four Sundays strictly after 2026-09-29, `days_from_anchor` counted from 09-26:
  **+1 2026-10-04 (8 d), +2 2026-10-11 (15 d), +3 2026-10-18 (22 d), +4 2026-10-25 (29 d)**.
* `current_week_ending` = **2026-09-27**, the latest Sunday on or before the forecast date
  (2026-09-20 Sun + 7 = 09-27 Sun; 09-28 Mon; **09-29 Tue** ✓). Its horizons `+k` = 09-27 + 7k =
  **10-04 / 10-11 / 10-18 / 10-25** = the same four dates as `horizon_date` ✓.
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.
  **Kenya is dropped from last round's list**: it has no land border with DRC and its exposure was
  air-corridor only, which the current specification excludes.

### 2.1 Data-quality checks this round — six, all exact

1. **Monotonicity.** Cases 7 672 → 7 733 → 7 773 → 7 820 → 7 890 → 7 946 → 7 989 → 8 067; deaths
   3 699 → 3 732 → 3 759 → 3 779 → 3 799 → 3 833 → 3 852 → 3 901. Strictly increasing ✓
2. **Daily notified confirmations reconcile exactly** against INSP N°130–N°135 (`spread_summary.json`)
   and against the laboratory positives (`npi_summary.json`):
   09-21 Ituri 19 + NK 13 + Haut-Uélé 5 + Tshopo 3 = **40**; 09-22 35+11+ Sud Ubangi 1 = **47**;
   09-23 31+31+6+1+1 = **70**; 09-24 35+17+3+1 = **56**; 09-25 31+9+3 = **43**;
   09-26 57+17+3+1 = **78**. Σ(21–26) = 40+47+70+56+43+78 = **334** = 8 067 − 7 733 ✓.
   Adding 09-20 (34+23+4 = **61** = 7 733 − 7 672 ✓). **Zero retrospective case additions — the fifth
   consecutive week with none.**
3. **Daily confirmed deaths reconcile exactly** (community post-mortem swab + intra-CTE):
   09-21 14+13 = **27**; 09-22 13+7 = **20**; 09-23 11+9 = **20**; 09-24 23+11 = **34**;
   09-25 10+9 = **19**; 09-26 34+15 = **49**. Σ = **169** = 3 901 − 3 732 ✓
4. **The WHO consolidation reproduces the series exactly, for the fourth time running.** WHO external
   situation report 19 (data **20 September**) gives **7 733 cumulative confirmed cases / 3 732 deaths**
   and "a further **475** confirmed cases and **222** confirmed deaths" since report 18 — identical to
   7 733 − 7 258 = 475 and 3 732 − 3 510 = 222 computed from the daily file ✓. Its mortality
   decomposition **193 → 136 community + 91 → 86 facility** sums to 136 + 86 = **222** ✓ and its stated
   **−21.8%** matches 222/284 = 0.78169 ✓. **No batch revision.**
5. **Laboratory positives equal notified confirmations, day by day**, for every day 20–26 September
   (e.g. 09-25: 31 Ituri + 9 NK + 3 Haut-Uélé = 43 = 7 989 − 7 946; 09-26: 57+17+3+1 = 78 = 8 067 − 7 989)
   — the two series are the same object measured two ways, which is what makes the positivity arithmetic
   of §3.2 a valid artifact test.
6. **One parsing artifact, isolated and not used.** The daily file's isolation column reads 453/446/474
   on 09-23/24/25; those are the *national samples analysed* on those days. INSP's own censuses were
   **893 (23 Sep)**, **848 (24 Sep)**, **773 (26 Sep)**. Confirmed cases and deaths are unaffected
   (checks 1–5 close to the unit), so no repair is applied to the forecast basis.

## 3. Numbers (`forecasts/all/numbers/2026-09-29.csv`)

### 3.1 Weekly (Sunday) series and the week-39 nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 08-02 | 31 | 3 802 | 1 707 | 540 | 270 | 0.500 |
| 08-09 | 32 | 4 381 | 2 011 | 579 | 304 | 0.525 |
| 08-16 | 33 | 5 021 | 2 378 | 640 | 367 | 0.573 |
| 08-23 | 34 | 5 584 | 2 680 | 563 | 302 | 0.536 |
| 08-30 | 35 | 6 100 | 2 950 | 516 | 270 | 0.523 |
| 09-06 | 36 | 6 686 | 3 226 | 586 | 276 | 0.471 |
| 09-13 | 37 | 7 258 | 3 510 | 572 | 284 | 0.497 |
| **09-20** | **38** | **7 733** | **3 732** | **475** | **222** | **0.467** |
| **09-27** | **39** | (8 067 at 09-26) | (3 901 at 09-26) | **334 in 6 d ⇒ ≈380** | **169 in 6 d ⇒ ≈198** | **≈0.521** |

**Week-39 nowcast.** Six observed days (21–26 Sep, Mon–Sat) give **334** cases at 55.7/day and **169**
deaths at 28.2/day. The missing day is a **Sunday**. Sunday/(Mon–Sat) case ratios over the six observed
Sundays: 76/564 = 0.1348 (08-16), 70/493 = 0.1420, 59/457 = 0.1291, 82/504 = 0.1627, 58/514 = 0.1128,
**61/414 = 0.1473** (09-20); mean **0.13812** ⇒ 09-27 ≈ 0.13812 × 334 = **46.1 → 46**, week 39 ≈ **380**.
Cross-check on the Sunday *share of the week*: 0.11875, 0.12433, 0.11434, 0.13993, 0.10140,
61/475 = 0.12842; mean **0.12120** ⇒ 334/0.87880 = **380.1** ✓. For deaths the Sunday/(Mon–Sat) ratios are
53/314 = 0.1688, 38/264 = 0.1439, 39/231 = 0.1688, 51/225 = 0.2267, 35/249 = 0.1406, **33/189 = 0.1746**;
mean **0.17057** ⇒ 09-27 ≈ **29**, week 39 ≈ **198**; the share method gives 169/0.854775 = 197.7 ✓.

**Provincial decomposition** (from the daily splits of N°130–N°135, Sunday added at the 12.12% share):

| Province | wk 37 | wk 38 | wk 39 (6 d) | wk 39 (7-d nowcast) | wk38→39 |
|---|---|---|---|---|---|
| Ituri | 294 | **288** | 208 | **236** | **−18.1%** |
| North Kivu | 242 | **144** | 98 | **111** | **−22.9%** |
| Haut-Uélé | 26 | **30** | 20 | **23** | −23.3% |
| Tshopo + Bas Uélé + Sud Ubangi | 10 | **13** | 8 | **9** | −31% |
| **Total** | **572** | **475** | **334** | **≈380** | **−20.0%** |

(Week-38 components: Ituri 254 + 34 = 288; NK 121 + 23 = 144; Haut-Uélé 26 + 4 = 30; others 13;
288+144+30+13 = **475** ✓.)

### 3.2 Artifact separation — this round the decline passes the test

**Matched Mon–Thu windows** on the two provinces holding ~95% of cumulative cases
(`npi_summary.json` l. 3381; daily samples analysed / positives):

* **Week 38, 14–17 Sep**: Ituri 203+177+204+165 = **749 samples**, 57+35+41+37 = **170 positives**
  (**22.70%**). North Kivu 151+160+217+171 = **699**, 21+21+27+20 = **89** (**12.73%**).
* **Week 39, 21–24 Sep**: Ituri 172+190+257+202 = **821 samples**, 19+35+31+35 = **120 positives**
  (**14.62%**). North Kivu 180+130+162+218 = **690**, 13+11+31+17 = **72** (**10.43%**).

So **Ituri tested 9.6% more and found 29.4% fewer, at a 35.6% lower yield**; **North Kivu tested 1.3%
less and found 19.1% fewer, at an 18.1% lower yield**. Pooled: samples **1 448 → 1 511 (+4.35%)**,
positives **259 → 192 (−25.87%)**, positivity **17.89% → 12.71% (−28.96%)**. Over full Mon–Sat windows
Ituri's volume rose **1 100 → 1 348 (+22.5%)** with positivity **23.09% → 15.43%**. National daily
positivity across 20–26 September: 15.4%, ~10%, **14.0%, 15.5%, 12.6%, 9.1%, 18.5%**.

**This is the reverse of last round's diagnosis**, and it is the single most important change in the
evidence base. Last round roughly 80% of the measured national fall was matched by a fall in samples
analysed; this round the sample base grew slightly while confirmations fell a quarter. The decline is
therefore treated as **predominantly real**, and the median is allowed to follow the data far more
closely than last round's −6%/week.

**Why the median still decelerates to ~−9%/week rather than continuing at −20%.**
* **The last observed day is an epicentre flare.** INSP's key messages for **26 September** record an
  **83.9% rise in Ituri's notifications** (57 against 31), "very marked in **Mandima** Health Zone
  (**25 confirmed cases against nine, +177.8%**)", which concentrated **43.9%** of the province's new
  cases; **27 of the day's 34 community deaths** were in Ituri, with **Mandima alone accounting for
  74.1%** of the province's community deaths. Ituri's positivity rebounded to **26.9%** that day.
* **North Kivu's 21-day trend is still strongly up.** WHO (31 Aug – 20 Sep vs 10–30 Aug): North Kivu
  **+72.7% (341 → 589)**, "reaching its highest incidence in mid-September before an apparent decline in
  the most recent days"; **Butembo +35.9% (64 → 87)**; within Ituri **Mongbwalu +79.5% (44 → 79)** even
  as Bunia −29.5%, Rwampara −45.3% and Nizi −48.6%.
* **The isolation link has broken.** In the week to 20 September only **1 284 of 3 667 investigated
  validated suspects (35.0%)** were isolated and transferred within 24 hours, **down from 50.4%** —
  WHO calls the widening gap "a critical weakness of the alert-management cascade". Six of ten
  investigated suspects remain in the community on the day of investigation.
* **Contact follow-up is deteriorating on a rising workload**: the daily seen-rate ran 81.4% (20 Sep),
  84.5%, 78.3%, 83.4%, 79.2%, 77.8%, **74.7% (26 Sep)**, against a workload up **22.4%** (26 373 → 32 292).
* **Geographic expansion continues**: **Dungu** (Haut-Uélé, borders South Sudan) newly affected 18 Sep;
  **Kalunguta** re-activated on 26 September after a long silence; **Viadana** (Bas Uélé) newly confirmed
  25–26 Sep and transferred to Isiro for want of a treatment centre; **Sud Ubangi** notified a further
  case on 22 September.
* **IPC is weak**: 509 assessments across 202 facilities, mean score **39.5%**, only **7 (3.5%)** at or
  above 80%; North Kivu scorecards 18.4–32%; household decontamination 29.3–35.0%; five North Kivu
  health zones still uncovered by decontamination teams.
* **Field constraints**: six Nia-Nia points of control non-functional for non-payment (23–26 Sep);
  Avakubi closed for insecurity; threats against the Butembo-axis control-point providers and vandalism
  at Mususa; ERVEBO stock-out in Tshopo and Bas-Uélé.

**Supporting the decline (why the median does fall).**
* The positivity arithmetic above.
* WHO's independent 21-day consolidation: **Ituri −25.8% (1 255 → 931)**, Bunia −29.5%, Rwampara −45.3%,
  Nizi −48.6%; nationally, computed from the daily file, cases (7 733−6 100)/(6 100−4 381) = 1 633/1 719
  = 0.94997 ⇒ **−5.0%** and deaths 782/939 = 0.83280 ⇒ **−16.7%**.
* **Bed pressure has eased sharply.** North Kivu's standards-compliant capacity rose 228 → 308 → **354
  beds** (Matanda CTE opened and ITAV CTE/laboratory handed over, 21 Sep) while occupancy fell
  **91.2% (20 Sep) → 90.9% → 81.5% → 70.9% → 63.0% (26 Sep)**; Ituri fell **43.5% → 37.4%** of 1 015 beds;
  national occupancy 59.1% on 20 September.
* **Recoveries are accelerating**: 1 726 (13 Sep) → **1 902 (20 Sep)** → 1 935 → 1 951 → 1 966 → 2 001 →
  **2 033 (26 Sep)**, i.e. +131 in six days against +176 in the preceding week.
* Weekly confirmed deaths **−21.8%** (WHO) with community deaths falling faster than facility deaths.
* Alert volume and verification stay high (2 340 alerts on 26 Sep, 89.1% verified; 15 668 alerts in week
  38 at 2 238/day, up 14%) and investigation of validated suspects runs **96.7–99.5%** — so the fall in
  confirmations is not a fall in case-finding effort.
* **14 of 63 affected health zones (22.2%)** reported no confirmed case in the 21 days to 20 September.

### 3.3 Growth, doubling/halving time, Rt proxy

With W(0) = **380** (week-39 nowcast):
* 1-week: 380/475 = **0.80000/week** → r = ln(0.8)/7 = (−0.223144)/7 = **−0.0318777/day**; halving time
  0.6931/0.0318777 = **21.7 d**.
* 2-week (vs week 37's 572): (380/572)^(1/2) = (0.664336)^0.5 = **0.815068** → r = **−0.0292101**.
* 3-week (vs week 36's 586): (380/586)^(1/3) = (0.648464)^(1/3) = **0.865553** → r = **−0.0206264**.
* 4-week (vs week 35's 516): (380/516)^(1/4) = (0.736434)^(1/4) = **0.926378** → r = **−0.0109248**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.7778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = −0.0318777 → (1 − 0.172140)^2.7778 = exp(2.7778 × (−0.188894)) = exp(−0.524705) = **0.59**
  * r = −0.0292101 → exp(2.7778 × (−0.171640)) = exp(−0.476777) = **0.62**
  * r = −0.0206264 → exp(2.7778 × (−0.118094)) = exp(−0.328038) = **0.72**
  * r = −0.0109248 → exp(2.7778 × (−0.060803)) = exp(−0.168897) = **0.84**
  **Rt proxy 0.59–0.84, centred ≈0.69**, against 0.63–0.93 (centred 0.81) last round.
* Deaths: 198/222 = **0.892**; (198/284)^(1/2) = **0.835**; (198/276)^(1/3) = **0.895**;
  (198/270)^(1/4) = **0.925**.

### 3.4 Scoring the mounted previous forecast (`forecasts/all/*/2026-09-22.csv`)

*Numbers.* The prior `+1` leg ran 2026-09-19 → 2026-09-27 (9 days) with case medians **570** (50%
508–638; 90% 420–780) and death medians **274** (50% 240–312; 90% 195–385); cumulative 8 184 and 3 950.
Realised through 09-26 (8 of the 9 days): cases 8 067 − 7 614 = **453**, deaths 3 901 − 3 676 = **225**;
adding the 09-27 Sunday nowcast (46 / 29) gives **≈499 cases / ≈254 deaths** and cumulative
**≈8 113 / ≈3 930**.
* **Cases landed ~12.5% below the median and just below lo50 (508), inside the 90% band.**
* **Deaths landed ~7.3% below the median, inside the 50% band (240–312).**
* **The week-38 nowcast was excellent**: 470 cases / 221 deaths against realised **475 / 222**
  (+1.1% / +0.5%); the 09-20 Sunday was nowcast at 56 / 32 and realised **61 / 33**.
* **The miss was again in the forward projection, again in the same direction.** Last round assumed
  Ituri flat in week 39 (288) on the argument that its reported count rested on contracted testing;
  Ituri realised **236** *while testing more*. That single component explains 52 of the 71-case shortfall.

*Turning points.* The prior gave case `continued_trend` 0.52 at +1 with the regime band defined as
−4% to −12%/week. Week 39 realised **−20.0%**, i.e. outside that band on the fast side but above the
prior's `peak_decline` threshold of 293 — so the realised outcome fell in the prior's unlabelled gap
between "continued" and "peak_decline". **Lesson applied:** the regime bands this round are defined on a
sustained-rate envelope of **−6% to −20%/week**, which is the honest width of the current-rate estimate.

*Underreporting.* The prior put case `reporting_rate` at **0.555**, driven down by Ituri's 38.8% testing
contraction. That contraction reversed within a week (+22.5% on matched Mon–Sat windows, positivity
23.1% → 15.4%), so the deterioration was largely transient; the rate is moved **up to 0.585**.

*Late reporting.* The prior computed `unreported_this_week` on the **true** cohort (0.534 for cases =
0.445 permanent + 0.089 recoverable). The current specification defines the cohort as *"cases … that
will eventually be reported as confirmed"* and checks coherence through
`reporting_rate × (1 − still_unreported_+k)`, which only closes if the denominator is the
**eventually-reported** cohort. **This round therefore re-bases 3.5 onto the eventually-reported cohort
and onto the onset/date-of-death basis the specification requires**, which changes the numbers
substantially (§7); the change is a definitional correction, not new evidence.

*Spillover.* No neighbour recorded a confirmed BDBV case between 2026-09-22 and the cutoff — every
country record other than DRC is `ended` or medevac-only, and the Uganda CSVs are unchanged — so all ten
prior `imported_case` series scored as non-events over the window elapsed so far (7 days of a 30-day
horizon), consistent with prior probabilities of 0.096 (Uganda) to 0.001 at +1. Nothing in that falsifies
the ordering; the level is re-based on the new border-province reads (§5).

### 3.5 Central path — component model

The `+1` leg is **8 days** = the unreported Sunday 2026-09-27 (nowcast **46**) + week 40 (28 Sep – 4 Oct).
Legs `+2`..`+4` are weeks 41, 42, 43.

| Component | wk38 | wk39 (nc) | wk40 | wk41 | wk42 | wk43 |
|---|---|---|---|---|---|---|
| Ituri | 288 | **236** | 210 (×0.89) | 189 (×0.90) | 172 (×0.91) | 158 (×0.92) |
| North Kivu | 144 | **111** | 93 (×0.84) | 81 (×0.87) | 72 (×0.89) | 65 (×0.90) |
| Haut-Uélé | 30 | **23** | 23 | 22 | 22 | 21 |
| Tshopo + Bas Uélé + Sud Ubangi | 13 | **9** | 9 | 10 | 11 | 11 |
| **Total** | **475** | **≈380** | **335** | **302** | **277** | **255** |

Multiplier justification.
**Ituri ≈−10%/week.** WHO's independent 21-day consolidation gives **−25.8%**, i.e.
(0.742)^(1/3) = **0.9053 ⇒ −9.5%/week**; the province's own two-week geometric mean from the daily file
is (236/294)^(1/2) = (0.80272)^0.5 = **0.89595 ⇒ −10.4%/week** — an almost exact match, and now measured
on a *growing* sample base. It is not carried at the single-week −18% because **Mandima flared +177.8%
on the last observed day**, **Mongbwalu is +79.5% over 21 days**, ring opening is only 31.7–51.2% and
community-engagement reporting covers 32–39% of the province's health zones.
**North Kivu ≈−13%/week.** 242 → 144 → 111 (ratios 0.595, 0.771) with positivity 12.73% → 10.43%, and
the bed constraint that had been driving unisolated transmission is genuinely relieved (228 → 354
compliant beds at 63.0% occupancy, Matanda opened, ITAV handed over). Held back from the observed −23%
by WHO's 21-day **+72.7%**, Butembo **+35.9%**, **Kalunguta re-activating**, community-alert notification
swinging **17.6% → 81.1% → 20.6%** of expectation, and 32.0% of patients still outside the treatment-centre
network. Set ×0.84, ×0.87, ×0.89, ×0.90.
**Haut-Uélé flat.** 26 → 30 → 23, but **Dungu** newly affected and only **three of seven health zones
transmit reports regularly**, with no point-of-entry table on 20, 23, 24 or 26 September and no
vaccination data — the level is real *and* under-measured, so no decline is imposed.
**Tshopo + Bas Uélé + Sud Ubangi.** A small, slightly rising floor: Tshopo has two confirmed cases
escaped from the treatment centre still at home with 10 contacts refusing follow-up, a complete ERVEBO
stock-out, a doctor dead on 24 September, five of its seven isolated confirmed patients are frontline
providers, and only two of 99 facilities meet IPC criteria; Bas Uélé confirmed Viadana and still has no
treatment centre or ambulance; Sud Ubangi notified again on 22 September. 9, 10, 11, 11.

**Retrospective backfill allowance +4/week (cases), +2/week (deaths).** Weeks 35–39 recorded **exactly
zero** retrospective case additions (§2.1 check 2) and the WHO consolidation with data of 20 September
reproduced the series exactly (check 4) — the fourth consecutive clean consolidation. The allowance
covers the single Sud-Ubangi sample still under analysis on 24 September, Haut-Uélé's irregular
transmission and the one unconsolidated week. A July-scale batch event lives in the upper 90% leg only.

⇒ Adopted weekly medians: **335, 302, 277, 255**.
Ratios against the current 380: 335/380 = **0.882**, 302/380 = **0.795**, 277/380 = **0.729**,
255/380 = **0.671**. Week-on-week 0.882, 0.902, 0.917, 0.921 — mean ≈ **−9.4%/week**.
Implied Rt: ratio 0.882 ⇒ r = ln(0.882)/7 = (−0.125570)/7 = −0.0179386 ⇒
Rt = (1 − 0.0968684)^2.7778 = exp(2.7778 × (−0.101857)) = exp(−0.282936) = **0.75**; ratio 0.921 ⇒
r = −0.0117551 ⇒ Rt = exp(2.7778 × (−0.0655787)) = exp(−0.182163) = **0.83**. Median Rt ≈ **0.75 → 0.83**.
Daily rates 47.9, 43.1, 39.6, 36.4 cases/day against the current 54.3/day.
Four-week total 1 169 against 4 × 380 = 1 520, i.e. **−23.1%**.

**+1 leg (8 days):** 46 (09-27 nowcast) + 335 (week 40) + 5 (backfill, 8/7 × 4) = **386**.
Cross-check: 8 days × 48.3 cases/day = 386 ✓.
**+2:** 302 + 4 = **306**. **+3:** 277 + 4 = **281**. **+4:** 255 + 4 = **259**.
Cumulative cases: 8 067 + 386 = **8 453**; + 306 = **8 759**; + 281 = **9 040**; + 259 = **9 299**.

### 3.6 Deaths (data-estimated death:case ratio, lagging cases)

Weekly deaths ÷ weekly new cases: 0.500 (wk31), 0.525, 0.573, 0.536, 0.523, 0.471, 0.497,
**0.467** (wk38), **≈0.521** (wk39 nowcast; 169/334 = 0.5060 on the six observed days).
Two-week mean (222+198)/(475+380) = 420/855 = **0.4912**; three-week (284+222+198)/(572+475+380) =
704/1 427 = **0.4933**.
Cumulative CFR: 48.360% (09-13) → 48.261% (09-20) → **48.357%** (09-26) — flat.

**Path adopted: 0.505, 0.500, 0.495, 0.490.** The ratio is set slightly **above** the recent two-week mean
because deaths lag cases: on a declining case curve the current week's deaths are drawn from the larger
cohorts of one to two weeks earlier, which mechanically lifts the contemporaneous deaths/cases ratio —
exactly what week 39's 0.521 shows.
*Upward pressure:* North Kivu's cohort converts at a **59.5%** provincial CFR; the **Mandima** community-death
flare (74.1% of Ituri's community deaths on 26 September); the **408 unallocated Ituri treatment-centre
deaths** carried since 8 September with no refresh; **Fataki's 53.7% safe-burial failure rate** and 13 of
78 Ituri bodies unswabbed on 20 September; swab failures at Katwa and Beni from community resistance;
only 35.0% of investigated suspects isolated within 24 h, implying later presentation.
*Downward pressure:* the community share of confirmed deaths fell **75.0% → 68.0% → 61.3%** (WHO,
week 38) and sits at 105/169 = **62.1%** in week 39 — deaths are increasingly captured in facilities where
they are counted promptly; recoveries accelerating (1 902 → 2 033 in six days); North Kivu's compliant
bed base up 55% with occupancy down to 63.0%; WHO's 21-day deaths (−16.7%) falling faster than cases (−5.0%).

New deaths: **+1** = 29 (09-27 Sunday nowcast) + 335 × 0.505 (=169.2) + 2 (backfill) = **200**
(cross-check on the leg ratio: 200/386 = 0.518, between the week-39 realised 0.521 and the week-40 target
0.505, as the lag implies). **+2** = 302 × 0.500 + 2 = **153**. **+3** = 277 × 0.495 + 2 = **139**.
**+4** = 255 × 0.490 + 2 = **127**.
Cumulative deaths **4 101, 4 254, 4 393, 4 520**; cumulative CFR 4 101/8 453 = **48.52%** →
4 254/8 759 = **48.57%** → 4 393/9 040 = **48.60%** → 4 520/9 299 = **48.61%** — a drift of +0.16 to +0.25
points against the anchor's 48.357%, the arithmetic signature of deaths lagging a falling case curve
rather than of any ascertainment change (§6, §8.2).

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level.

**How the width changes across horizons, and why.**
* **`+1` is relatively narrow** (90% leg 282–530 around 386, i.e. ×0.73 to ×1.37): six of the seven days
  of week 39 are observed and reconcile to the unit; the WHO consolidation validated week 38 exactly; and
  the artifact ambiguity that dominated last round is resolved by the positivity arithmetic. Only one
  nowcast day (09-27) sits inside the leg.
* **Width grows roughly with the square root of the horizon in the body of the distribution but faster in
  the tails** (90% legs ×0.59–×1.52 at +2, ×0.46–×1.81 at +3, ×0.37–×2.16 at +4). Three specific,
  *identified* mechanisms drive the tails rather than generic noise: (i) **Mandima demonstrated on
  26 September that one health zone can move the national daily total by 27% in a day**, so a single
  flare can lift a whole week; (ii) **35% isolation-within-24h** leaves a large unisolated infectious pool,
  which is the mechanism by which a flare becomes a rebound; (iii) symmetrically, three provinces
  (Bunia −29.5%, Rwampara −45.3%, Nizi −48.6% over 21 days) are already declining at rates that, if they
  spread to Mandima/Mongbwalu and Butembo, give a −25 to −30%/week national path.
* **Death bands are wider than case bands at matching horizons** (+4 leg 42–255 against a median of 127,
  ×0.33 to ×2.01, versus 95–560 against 259, ×0.37 to ×2.16 — comparable on the upside but materially
  wider on the downside relative to the 50% band: deaths lo50/hi50 = 94/167 = ×0.74/×1.31 against cases
  ×0.75/×1.27) because the death channel carries a documented backlog (408 unallocated Ituri deaths
  unrefreshed since 8 September; Fataki's 53.7% burial-coverage failure; swab failures from resistance)
  on top of the case-side uncertainty it inherits.

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (8 d) | 282 | 353 | **386** | 426 | 530 |
| cases +2 | 180 | 260 | **306** | 356 | 465 |
| cases +3 | 130 | 223 | **281** | 343 | 510 |
| cases +4 | 95 | 194 | **259** | 330 | 560 |
| deaths +1 (8 d) | 135 | 180 | **200** | 227 | 290 |
| deaths +2 | 82 | 128 | **153** | 185 | 250 |
| deaths +3 | 58 | 110 | **139** | 175 | 250 |
| deaths +4 | 42 | 94 | **127** | 167 | 255 |

Worked cumulative example at +4 (cases): lo90 = 8 067 + (282+180+130+95) = 8 067 + 687 = **8 754**;
median = 8 067 + (386+306+281+259) = 8 067 + 1 232 = **9 299**; hi90 = 8 067 + (530+465+510+560) =
8 067 + 2 065 = **10 132**.

**Scenario anchoring of the 90% legs.** A sustained **−25%/week** from 380 gives weeks 40–43 of 285, 214,
160, 120 and a cumulative 8 899; **−32%/week** gives 258, 176, 120, 81 and 8 725 — the lo90 of **8 754**
sits between them. A **+7%/week rebound** gives 407, 435, 466, 498 and 9 940; **+12%/week** gives 426,
477, 534, 598 and 10 214 — the hi90 of **10 132** sits between them. Implied sustained weekly ratios at
+4: (95/380)^(1/4) = **0.707** (−29%/week) and (560/380)^(1/4) = **1.101** (+10%/week).

**Implied cumulative CFR at matching quantile pairs at +4:** lo90 4 218/8 754 = **48.18%**,
lo50 4 413/9 097 = **48.51%**, median **48.61%**, hi50 4 655/9 522 = **48.89%**, hi90 4 946/10 132 =
**48.82%** — all bracketing the observed 48.357%, inside the provincial envelope (**46.0% Ituri – 59.5%
North Kivu**) and far below the known-outcome CFR (**65.74%**). Implied weekly death:case at matching +4
quantiles: 0.442 / 0.485 / 0.490 / 0.506 / 0.455 — inside or just below the observed weekly range
0.467–0.573.

## 4. Turning points (`forecasts/all/turning_points/2026-09-29.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 586 → 572 → 475 → **≈380**; three
consecutive declines, week-on-week ratios **0.976, 0.830, 0.800**; Rt proxy **0.59–0.84** centred 0.69;
halving time on the one-week rate **21.7 days**; the decline is corroborated by positivity
(17.89% → 12.71% pooled on +4.4% samples) and by WHO's 21-day Ituri −25.8%, but contradicted at the
health-zone level by Mandima (+177.8% on 26 Sep), Mongbwalu (+79.5%/21 d) and North Kivu (+72.7%/21 d).
*Deaths:* weekly confirmed deaths 276 → 284 → 222 → **≈198**; ratios **1.029, 0.782, 0.892**; noisier than
cases; the last observed day printed **49 deaths**, the highest since 13 September, 34 of them community
deaths. Deaths lag cases by the onset-to-death interval, so the death curve is currently tracking the
*larger* case cohorts of weeks 37–38.

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now
(W(0) = 380 cases, 198 deaths), not by the extreme touched; up-then-down paths are `plateau`.

* `continued_trend`: the present regime persists — a sustained decline within the honest width of the
  current-rate estimate, **weekly ratio in [0.80, 0.94]** (−6% to −20%/week). Levels: cases
  +1 [304, 357], +2 [243, 336], +3 [195, 316], +4 [156, 297]; deaths +1 [158, 186], +2 [127, 175],
  +3 [101, 164], +4 [81, 154].
* `plateau`: the decline is **arrested** — endpoint above the continued band but no higher than
  **1.10 × W(0)** (cases ≤ 418, deaths ≤ 218). Up-then-down and down-then-back-up paths land here.
* `reacceleration`: endpoint **> 1.10 × W(0)** and rising (cases > 418, deaths > 218).
* `peak_decline`: a decisive steepening into sustained extinction dynamics — endpoint **below** the
  continued band's floor, i.e. a sustained rate steeper than ~−20%/week (cases < 304 / 243 / 195 / 156;
  deaths < 158 / 127 / 101 / 81). The outbreak's own peak is behind it (the seven-day average peaked in
  mid-August per WHO), so this regime reads as *the post-peak decline steepening decisively*.

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles are converted
to a weekly rate — for `+1`, W(+1) = leg × (335/386) = leg × 0.868, removing the 09-27 Sunday and the
backfill; for `+2..+4`, W(+k) = leg × 0.985–0.987, removing the backfill — and the four regimes are then
read off as the probability mass falling in each level band, i.e. every path is classified, not just the
median. Worked examples (cases):

* **+1:** the W(+1) ladder is 245 (5th), 267, 283, 296, 306, 316, 323, 329, 332, **335** (50th), 339, 344,
  351, 359, 370, 381, 396, 418 (90th), 460 (95th). P(W < 304) interpolates between the 20th (296) and
  25th (306) percentiles: 0.20 + (8/10) × 0.05 = **0.240** → raw `peak_decline`. P(W ≤ 357) between the
  65th (351) and 70th (359): 0.65 + (6/8) × 0.05 = **0.6875**, so raw `continued_trend` = 0.6875 − 0.240 =
  **0.4475**. P(W ≤ 418) = 0.90, so raw `plateau` = 0.90 − 0.6875 = **0.2125** and raw `reacceleration` =
  **0.100**. Sum 1.000 ✓.
* **+4:** ladder 94, 126, 151, 172, 191, 209, 225, 238, 248, **255**, 263, 274, 288, 304, 325, 351, 384,
  433, 552. P(W < 156) = 0.10 + (5/21) × 0.05 = **0.1619**; P(W ≤ 297) = 0.65 + (9/16) × 0.05 = **0.6781**
  ⇒ raw `continued_trend` **0.5162**; P(W ≤ 418) = 0.85 + (34/49) × 0.05 = **0.8847** ⇒ raw `plateau`
  **0.2066**, raw `reacceleration` **0.1153**. Sum 1.000 ✓.

Two documented adjustments to the raw level-based reading:
1. **Shape correction (+2..+4).** A level-only rule mis-classifies paths that dip below the band and
   rebound into it, or that stall and then resume: by the specification these are `plateau`, not
   `continued_trend`. The share of in-band paths reaching the band via a mid-window reversal is taken as
   **0 / 6% / 12% / 18%** of the `continued_trend` mass at +1/+2/+3/+4 (growing with the number of
   intermediate weeks) and moved to `plateau`. At +4: 0.5162 × 0.18 = 0.0929 moved ⇒ ct 0.4233,
   pl 0.2995.
2. **Sustainment qualifier at +1.** A single steep week cannot establish "≥2 consecutive faster-declining
   weeks", so 0.06 of the raw +1 `peak_decline` mass (0.240 → 0.18) is returned to `continued_trend`, and
   0.01 of `reacceleration` (a one-week Mandima-type batch reads as a stall) is moved to `plateau`.

**DRC cases:** `continued_trend` **0.51 / 0.46 / 0.44 / 0.42**; `plateau` **0.22 / 0.24 / 0.27 / 0.30**;
`peak_decline` **0.18 / 0.20 / 0.18 / 0.16**; `reacceleration` **0.09 / 0.10 / 0.11 / 0.12**
(each set sums to 1.00; `any_substantial_change` **0.49 / 0.54 / 0.56 / 0.58**).

**DRC deaths** are derived the same way from their own leg ladders (W(+1) = leg × 0.845 to strip the
Sunday and backfill; ×0.984–0.987 thereafter). The death legs have a fatter lower tail, so the raw
`peak_decline` mass is higher (0.30 at +1, 0.26 at +2); the +1 sustainment qualifier is applied harder
(0.30 → 0.21) and the +2 value is shaded from 0.256 to 0.23 because deaths *lag* a decelerating case
curve and therefore cannot fall faster than cases for long. Result: `continued_trend`
**0.50 / 0.45 / 0.44 / 0.42**; `plateau` **0.19 / 0.20 / 0.24 / 0.28**; `peak_decline`
**0.21 / 0.23 / 0.21 / 0.19**; `reacceleration` **0.10 / 0.12 / 0.11 / 0.11**;
`any_substantial_change` **0.50 / 0.55 / 0.56 / 0.58**.

All values are interior; the series are point-in-time and are **not** monotone
(`continued_trend` falls, `plateau` rises, `peak_decline` crests at +2, `reacceleration` rises slowly) —
which the specification permits. Note that `any_substantial_change` rises only mildly with horizon: the
continued-regime *level* band widens geometrically with horizon, which partly offsets the widening
predictive distribution; the shape correction (adjustment 1) is what keeps the series rising rather than
falling, and it is the honest correction because a four-week window offers three chances for the
direction to reverse and return.

## 5. Spillover (`forecasts/all/spread/2026-09-29.csv`)

`source_countries = DRC`. Nine land-border neighbours + `ANY_NEIGHBOUR`; **Kenya is excluded this round**
(no DRC land border). WHO's rapid risk assessment as of **20 September 2026** is unchanged in level —
risk of further spread **very high within DRC**, **high for neighbouring countries sharing land borders**,
low elsewhere — but its named driver has moved: WHO now states that "**the expansion of the outbreak to
Dungu Health Zone in Haut-Uélé, which borders South Sudan, heightens concern about further spread towards
international borders**" and that the emergence of transmission in Dungu "further heightens the potential
for cross-border spread". INSP repeats in its key messages for **20, 21, 23, 24 and 25 September** the
need to **strengthen cross-border surveillance with South Sudan**. The 13 September priority
categorisation stands: DRC **1A**; **Uganda, CAR, South Sudan, Republic of the Congo, Burundi, Rwanda
1B**; **Angola, Ethiopia, Tanzania, Kenya, Zambia 2**, with ten of the 11 high-priority countries holding
completed repeat readiness assessments and an average readiness score of 58%.

Terminal (+4, 29 days) importation probabilities and their in-repo drivers:

* **Uganda 0.270** (prior round 0.300). *Precedent:* 20 confirmed cases, **15 imported, 5 local**, most
  recently a DRC–Uganda truck driver symptomatic 15 June. *Down:* the Uganda-facing province continues to
  cool (North Kivu 242 → 144 → ≈111/week, positivity 12.73% → 10.43%) and its bed constraint is relieved
  (228 → **354** compliant beds at **63.0%** occupancy after Matanda opened and ITAV was handed over); all
  strategic points of entry/control functional (100%) with 97.3–98.1% of 243 796–269 518 daily travellers
  screened; Uganda case-free **97 days** with 0 contacts, 831/831 completed and **3 525 persons tested for
  20 cases (0.57% positivity)**; Priority 1B with a completed repeat readiness assessment. *Up:* the
  corridor is notifying daily to 26 September — **Beni, Katwa, Oicha, Mabalako, Mutwanga (the
  Kasindi–Bwera crossing zone) and Kalunguta all 09-26**, Butembo 09-25, Lubero/Vuhovi/Masereka/Kyondo
  09-23 — **Kalunguta has re-activated**, WHO's 21-day window still shows **Butembo +35.9%** and North
  Kivu **+72.7%**, and the Butembo-axis points of control faced **threats against their providers and an
  act of vandalism at Mususa** with **no support from security agents**.
  *Base rate:* 0 events in the **13.857 weeks** since 21 June (97 days) ⇒ Jeffreys weekly hazard
  0.5/(13.857 + 0.5) = 0.5/14.357 = **0.03482** ⇒ over 29 d = 4.143 weeks,
  1 − exp(4.143 × ln 0.96518) = 1 − exp(−0.146836) = **0.137**; lifted for the corridor, the traveller
  volumes and the realised 15-import precedent, trimmed for the cooling province and the border posture
  ⇒ **0.270**. P(local | imported) = **0.40** (5 local followed 15 imports — the only data-anchored ratio
  in this file) ⇒ local **0.108**.
* **South Sudan 0.190** (prior 0.168) — **the largest upward move.** **Dungu Health Zone, which borders
  South Sudan, became affected on 18 September**, and WHO names precisely this as heightening the
  cross-border risk; INSP repeats the South Sudan cross-border key message on five of the last seven
  days. Haut-Uélé is notifying to **26 September** (Wamba, Pawa) with Isiro and Boma Mangbetu to
  23 September, and its measurement remains the worst of the reporting provinces: **only three of seven
  health zones transmit reports regularly**, it **appeared in no point-of-entry table on 20, 23, 24 or
  26 September**, it reported **no vaccination data**, and its contact follow-up ran 73.6–81.4%.
  *Offsets:* Priority 1B; a completed repeat readiness assessment; regional deployments to high-risk
  Member States **commenced with South Sudan**, including a five-day integrated master
  training-of-trainers for 80+ frontline workers in Juba; ERVEBO doses deployed towards Isiro.
  Local ratio 0.37 ⇒ **0.070**.
* **Central African Republic 0.110** (prior 0.104). **Sud Ubangi — which borders CAR and RoC — notified a
  *further* confirmed case on 22 September**, so the province is no longer a single imported index death;
  **Bas Uélé is active to 26 September** with **Viadana newly confirmed** (and transferred to Isiro in
  Haut-Uélé for want of a treatment centre) and one confirmed case held in the non-compliant Ganga
  transit centre; the province still has **no treatment centre and no ambulance** and its stock is down
  to **25 kg of chlorine and 120 litres of fuel**; Buta is silent since 12 August. *Offsets:* Priority
  1B; completed repeat readiness assessment; IPC and case-management inputs delivered to Ganga, Poko and
  Viadana with WHO support; a transit centre under construction at Buta general referral hospital.
  Local ratio 0.35 ⇒ **0.039**.
* **Republic of the Congo 0.088** (prior 0.082). The same Ubangi-river driver (Bulu health zone faces RoC;
  WHO names RoC alongside CAR) plus the **Kisangani river hub**: Makiso-Kisangani (09-23), Mangobo
  (09-21) and Kabondo (09-18) all active, **two confirmed cases escaped from the treatment centre and
  still at home** with 10 contacts refusing follow-up (22 Sep), a **complete ERVEBO stock-out** (0 frozen
  doses, 26 Sep) after a doctor's death on 24 September, **no safe blood**, **only two of the province's
  99 facilities** meeting IPC criteria and point-of-entry reporting completeness of **44.4%**. *Offsets:*
  Priority 1B; repeat readiness assessment; 13 triage units installed in Tshopo on 26 September.
  Local ratio 0.32 ⇒ **0.028**.
* **Rwanda 0.072** (prior 0.078). **Goma remains `ended`** (last case 25 May) and **South Kivu `ended`**
  (29 May) with WHO reporting no recent transmission there, and North Kivu continues to decline — but
  Lubero (09-23), Manguredjipa (09-22) and Kayna sit on the RN2 axis toward Goma and **Kalunguta, between
  Butembo and Beni on that axis, re-activated on 26 September**. Priority 1B with a completed repeat
  readiness assessment. Local ratio 0.35 ⇒ **0.025**.
* **Burundi 0.038** (prior 0.042). Adjacent South Kivu is `ended` with no recent transmission; North
  Kivu's decline removes the Bukavu-bound lift. Priority 1B, completed repeat readiness assessment,
  ongoing regional deployment. Local ratio 0.36 ⇒ **0.014**.
* **Tanzania 0.019, Zambia 0.013, Angola 0.010** (prior 0.021 / 0.014 / 0.011). No affected zone adjacent
  (South Kivu `ended`; Sud Ubangi and Bas Uélé are remote from all three, and Angola's DRC border
  provinces are unaffected); all three are Priority 2 with completed repeat readiness assessments.
  Local **0.006 / 0.004 / 0.003**.

**Drivers I could not assess** and have therefore carried only as a structural prior, flagged: the
*sensitivity of neighbour detection*, which sets the local:imported ratio at 0.32–0.37 for every
neighbour except Uganda (whose 0.40 is data-anchored at 5 local per 15 imports); the actual volume of
informal crossings on the Ubangi and the Dungu–South Sudan frontier (no in-repo data); and any
neighbour-side testing volumes other than Uganda's 3 525.

**Hazard accumulation.** Weights **0.30 / 0.55 / 0.79 / 1.00** against the elapsed-day fractions
8/29 = 0.276, 15/29 = 0.517, 22/29 = 0.759, 1.000 — shaded very slightly *forward* at +1 and +2 for the
same reason the numbers file declines: prevalence in the border-adjacent provinces will be lower later in
the window than it is now.

**`ANY_NEIGHBOUR` = 1 − Π(1 − p_i)**, under an assumption of **approximate conditional independence**:
the nine hazards act on nine different frontiers, corridors and health-zone clusters, and the one common
driver — national prevalence and its border-province composition — is already embedded in each `p_i`, so
the residual dependence is weak and positive. Weak positive dependence would shade `ANY` marginally down;
the values are therefore read as a mild upper estimate within the stated bounds.
Imported **0.221 / 0.375 / 0.497 / 0.589** (Σp_i = 0.243 / 0.447 / 0.640 / 0.810; max p_i = 0.081 /
0.149 / 0.213 / 0.270); local **0.086 / 0.153 / 0.214 / 0.265** (Σp_i = 0.089 / 0.163 / 0.234 / 0.297;
max p_i = 0.032 / 0.059 / 0.085 / 0.108). Worked example at +4 imported:
Π(1−p_i) = 0.730 × 0.810 × 0.890 × 0.912 × 0.928 × 0.962 × 0.981 × 0.987 × 0.990 = **0.41071** ⇒ ANY =
**0.58929 → 0.589**, and 0.270 ≤ 0.589 ≤ 0.810 ✓. Every series is non-decreasing, `local ≤ imported` for
each neighbour and for the aggregate at every horizon, and all probabilities are interior (0.001–0.589).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-09-29.csv`)

Signals triangulated for DRC at **2026-09-26**:

1. **Observed-vs-plausible CFR.** Reported 3 901/8 067 = **48.357%**. Provincial spread runs **46.0%
   (Ituri** — the best-ascertained province by laboratory decentralisation and bed base, 1 015 beds at
   37.4% occupancy) to **59.5% (North Kivu**, 32.0% of patients still outside the treatment-centre
   network). Taking death ascertainment **0.715** and a true CFR of **40%**: true deaths = 3 901/0.715 =
   **5 456**; true cases = 5 456/0.40 = **13 640**; case reporting rate = 8 067/13 640 = **0.591**. At a
   true CFR of 38%: 14 358 ⇒ **0.562**. At 42%: 12 990 ⇒ **0.621**. Central **0.56–0.62**, midpoint
   **0.59**.
2. **The decisive positive move: the epicentre's measurement base recovered, and yield fell with it.**
   Ituri's analysed samples rose **1 100 → 1 348 (+22.5%)** over matched Mon–Sat windows while positivity
   fell **23.09% → 15.43%**; pooled across Ituri and North Kivu, samples **+4.4%** and positivity
   **17.89% → 12.71%** on matched Mon–Thu windows. A falling positivity on a growing denominator is the
   cleanest available evidence of *improving* case ascertainment, and it directly reverses the single
   signal that drove last round's downgrade to 0.555.
3. **Capacity keeps growing.** WHO (data 20 Sep): **26 active laboratories** (ten open RT-PCR, 16 RadiOne
   near-point-of-care) with combined capacity **above 4 700 samples/day** against actual demand of
   328–474/day — the diagnostic bottleneck is no longer laboratory capacity. North Kivu's compliant bed
   base rose **228 → 308 → 354**; 49 treatment centres/units with 1 535 active beds at 59.1% national
   occupancy.
4. **Case-finding effort is intact and rising.** Alert volumes 1 764 (20 Sep), 1 898, 2 806, 2 173, 1 877,
   1 924, **2 340 (26 Sep)** at 89.1–99.0% verified; WHO records **15 668 alerts in week 38 (2 238/day,
   +14%)** and investigation of validated suspects at **99.5%**, up from 95.6%.
5. **But the cascade breaks at isolation.** Only **1 284 of 3 667 investigated validated suspects
   (35.0%)** were isolated and transferred within 24 hours in the week to 20 September, **down from
   50.4%** — WHO calls this "a critical weakness". INSP's daily figures agree (127 of 313 on 20 Sep =
   40.6%; 212 of 355 on 21 Sep = 59.7%). Suspects left in the community are both a transmission risk and
   a detection risk.
6. **Contact follow-up is deteriorating**: 81.4% (20 Sep) → 84.5% → 78.3% → 83.4% → 79.2% → 77.8% →
   **74.7% (26 Sep)**, with **no province following up all of its contacts on any day**, on a workload up
   **22.4%**. Coverage on 26 September ran from 88.8% (Sud Ubangi) down to **71.1% (Tshopo)**, with Ituri
   at 73.2%.
7. **Ring opening in the epicentre remains low**: **13 of 41 (31.7%)** on 20 September, 21 of 41 (51.2%)
   on 21 September, 2 of 6 (33.3%) on 24 September — so a majority of clusters have no ring opened and
   the published contact denominator rests on a fraction of the true one.
8. **Community-level reporting is thin and volatile.** Ituri's community-engagement reporting covered
   only **9–11 of its 28 health zones (32.1–39.3%)** on every day 20–26 September; North Kivu notified
   **17.6% (20 Sep), 30.9%, 50.4%, 47.6%, 42.0%, 81.1%, 20.6% (26 Sep)** of its expected community alerts.
9. **Post-mortem confirmation is still a large share of detection**: community deaths confirmed by
   post-mortem swab were **105 of the 334** week-39 confirmations (**31.4%**), against 136 of 475
   (28.6%) in week 38 — nearly one confirmation in three is still made only at death.
10. **Bodies still escape ascertainment.** WHO (14–20 Sep): safe-burial coverage 86.5% (1 176 of 1 359
    death alerts) but **176 alerts produced no safe burial**, with **Fataki at a 53.7% failure rate**;
    INSP records **13 of 78 Ituri bodies unswabbed** on 20 September; a swab failed at Katwa on
    26 September and four at Beni on 25 September because of community resistance.
11. **Whole provinces still report irregularly.** Haut-Uélé transmitted **no alert data at all for
    20 September** and appeared in no point-of-entry table on 20, 23, 24 or 26 September; only three of
    its seven health zones transmit regularly; Tshopo's point-of-entry completeness was **44.4%**.
12. **Health-worker infections continue** (six newly infected in the week to 20 September; the 11th and
    12th Tshopo frontline providers confirmed on 22 September; six of Tshopo's 15 isolated patients are
    frontline providers) — evidence of continuing undetected exposure.

**Signals I could not assess:** no in-repo estimate of the fraction of infections that are
paucisymptomatic and never present; no serosurvey; no capture–recapture; no explicit onset-to-report
delay distribution (bearing on §7); and no denominator for suspected cases never tested since the
suspected-case columns of the daily file are stale at 2026-08-04.

⇒ **DRC cases `reporting_rate` 0.585** (50% 0.478–0.670; 90% 0.375–0.782) ⇒ `underreporting_rate`
**0.415** (0.330–0.522; 0.218–0.625) and `underreporting_factor` **1.71** (1.49–2.09; 1.28–2.67).
An **improvement** on last round's 0.555: signals 2, 3 and 4 outweigh 5, 6, 7, 8 and 11, and the CFR
triangulation independently centres on 0.59. The median is set just below the CFR central because the CFR
route is insensitive to a simultaneous fall in case *and* death detection, whereas the cascade signals
(5–8) are one-sided negatives.

**DRC deaths `reporting_rate` 0.715** (0.625–0.792; 0.520–0.885) ⇒ **0.285** (0.208–0.375; 0.115–0.480)
and factor **1.40** (1.26–1.60; 1.13–1.92). A marginal improvement on last round's 0.710: the community
share of confirmed deaths continued to fall (**75.0% → 68.0% → 61.3%**, and 62.1% in week 39) while
facility deaths held up (91 → 86), so deaths are increasingly captured where they are counted promptly;
safe-burial coverage is 86.5% nationally. Held back by the **408 unallocated Ituri treatment-centre
deaths still unrefreshed since 8 September**, Fataki's **53.7%** failure rate and the resistance-driven
swab failures at Katwa and Beni.

Factor legs mirror correctly: 1/0.585 = **1.71** (median), 1/0.670 = **1.49** is the *lo50*,
1/0.478 = **2.09** the *hi50*, 1/0.782 = **1.28** the *lo90*, 1/0.375 = **2.67** the *hi90*; and for
deaths 1/0.715 = 1.40, 1/0.792 = 1.26, 1/0.625 = 1.60, 1/0.885 = 1.13, 1/0.520 = 1.92.

**Arithmetic closure.** Implied true CFR = (3 901/0.715)/(8 067/0.585) = 5 456.6/13 789.7 = **39.57%**
against the reported 48.357%; and 0.39570 × (0.715/0.585) = 0.39570 × 1.22222 = **0.48363** ≈ the
observed 0.48357 (rounding) — the reported CFR is exactly the true CFR times the death:case ascertainment
ratio. Last round the pair was 0.710/0.555 = 1.27928 with an implied true CFR of 37.74%; this round the
ascertainment ratio **narrows to 1.22222** (case detection recovered faster than death detection) and the
implied true CFR rises **37.7% → 39.6%**, which sits comfortably inside the outbreak's provincial reported
range and below its 65.74% known-outcome CFR.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast). Had it applied, the "Uganda ≤ DRC"
constraint would have been **violated**: 3 525 persons tested for 20 confirmed cases (0.57% positivity)
with 831/831 contacts completed implies a reporting rate near 0.90, far above DRC's 0.585. Emitting no
Uganda row is the coherent choice, not an omission.

## 7. Late reporting for the 2026-09-27 cohort (`forecasts/all/future_underreporting/2026-09-29.csv`)

**Definition used this round, and how it differs from the mounted prior.** The cohort is cases **by
symptom onset** and deaths **by date of death** occurring in the seven days **21–27 September 2026**,
restricted to those that will *eventually* be reported as confirmed. All three quantities are fractions
**of that eventually-reported cohort** — which is what makes the specification's coherence identity
`reporting_rate × (1 − still_unreported_+k)` = share of the cohort's *true* cases reported by `+k`
arithmetically valid. The mounted prior (2026-09-22) used the **true** cohort as denominator, so its
`unreported_this_week` of 0.534 bundled the permanent undercount (0.445) with the recoverable delay
(0.089). That double-counted §6 inside §7. **This round re-bases onto the eventually-reported cohort and
onto the onset / date-of-death basis**; the resulting numbers are much larger for cases and much smaller
for deaths, and the change is definitional, not evidential.

**Right-truncation as seen on 2026-09-29.** Six of the cohort's seven days are covered by INSP reports
(**N°130, data 21 Sep … N°135, data 26 Sep**, the last screened **2026-09-29**); `screened_reports.json`
contains **no report of any kind for data date 2026-09-27** — the newest INSP report covers 26 September,
the newest Africa CDC brief 21 September and the newest AfroWHO weekly 20 September. But the binding
truncation for an **onset-dated** cohort is not the missing bulletin: it is the onset-to-confirmation
delay, because a case with onset on, say, 25 September is not confirmed until its alert, investigation,
sampling and laboratory result have run.

**Delay evidence actually available in the repo (and what is missing).**
* *Fast upstream steps:* alert verification 89–99%/day and investigation of validated suspects
  **96.7–99.5%** within 24 hours of notification.
* *The slow step:* only **35.0%** of investigated validated suspects were isolated and transferred within
  24 hours in the week to 20 September (down from 50.4%) — i.e. roughly two thirds of investigated
  suspects are not sampled in a treatment or transit centre on the day of investigation.
* *Laboratory turnaround is no longer the constraint:* **26 laboratories, >4 700 samples/day capacity**
  against 328–474 analysed per day, with 16 near-point-of-care platforms; INSP lists turnaround-time data
  capture as a consolidation priority, not a backlog.
* *A third of confirmations are made at death:* **105 of 334 (31.4%)** week-39 confirmations were
  community deaths confirmed by post-mortem swab, and WHO reports that "almost half of deaths occur
  within the first week of illness" — so for that third the onset-to-confirmation delay is essentially
  the onset-to-death interval.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curve below is therefore a structural construction
  anchored on the four bullets above and on general epidemiology of Ebola surveillance, and is flagged as
  the largest single judgement in this deliverable.

**Case delay curve adopted** (cumulative share of an onset-cohort confirmed within *d* days of onset):
F(0)=0.02, F(1)=0.07, F(2)=0.15, F(3)=0.26, F(4)=0.38, F(5)=0.50, F(6)=0.60, F(13)=0.935, F(20)=0.983,
F(27)=0.991, F(34)≈0.997 (median ≈ 5 days, consistent with a fast alert step, a slow isolation step and a
31% post-mortem tail). Averaging over the seven onset days of the cohort (onset on day j has 7 − j days
available at the week's end):
share confirmed by **2026-09-27** = (F(6)+F(5)+F(4)+F(3)+F(2)+F(1)+F(0))/7 = (0.60+0.50+0.38+0.26+0.15+
0.07+0.02)/7 = 1.98/7 = **0.283 → 0.300** (rounded up for the two provinces whose near-point-of-care
platforms sit inside the health zone) ⇒ `unreported_this_week` = **0.700**.
By the end of **+1** the average available delay is 7–13 days ⇒ share **0.839**; by **+2** 14–20 days ⇒
**0.969**; by **+3** ⇒ **0.991**; by **+4** ⇒ **0.9965**.
⇒ `still_unreported_fraction` **0.180 / 0.040 / 0.014 / 0.006** and `late_report_fraction`
**0.520 / 0.140 / 0.026 / 0.008**.
Identity on the median scenario: 0.520 + 0.140 + 0.026 + 0.008 + 0.006 = **0.700** ✓

**Death delay curve adopted.** Deaths are dated by date of death and split **~38% facility / ~62%
community** (week 39: 64 intra-CTE and 105 community of 169). A facility death is a death in an
already-confirmed patient and enters the same day's bulletin (F(0)≈0.85); a community death requires a
post-mortem swab and a laboratory result, with safe-burial coverage at 86.5% and eight burials conducted
more than 24 hours after notification (F(0)≈0.25, F(1)≈0.60, F(2)≈0.82). Blending:
F(0)=0.478, F(1)=0.741, F(2)=0.884, F(3)=0.938, F(4)=0.963, F(5)=0.975, F(6)=0.982 ⇒ same-week share =
5.961/7 = **0.852 → 0.840** after a trim for the **408 unallocated Ituri treatment-centre deaths** and the
resistance-driven swab failures ⇒ `unreported_this_week` = **0.160**.
⇒ `still_unreported_fraction` **0.030 / 0.014 / 0.008 / 0.005** and `late_report_fraction`
**0.130 / 0.016 / 0.006 / 0.003**. Identity: 0.130+0.016+0.006+0.003+0.005 = **0.160** ✓

**Why deaths are so much less truncated than cases:** the death cohort is indexed by an event that is
itself the detection trigger for two thirds of it and that occurs inside a treatment centre for the other
third, whereas the case cohort is indexed by an event (onset) that precedes every step of the detection
cascade — and that cascade now has a documented 65% same-day failure at the isolation step.

**Intervals.** Quantiles are built from 19 scenarios indexed by the delay-curve speed (median 3.5 days at
the fast end, 7 days at the slow end) with a second, orthogonal driver for tail shape (fast laboratory
catch-up versus a dragged backlog — the latter evidenced by the unrefreshed 408-death block and Bas Uélé's
25 kg of chlorine, the former by the 4 700/day spare laboratory capacity). Because the map from scenario
to *incremental* `late_report_fraction` is non-monotone (a slower curve both delays and flattens the
arrivals), the identities hold exactly on each scenario but only approximately at the quantile level, as
the specification allows. `still_unreported_fraction` is non-increasing in k **at every quantile level**
(e.g. cases hi90 0.320 ≥ 0.120 ≥ 0.062 ≥ 0.034; deaths lo90 0.008 ≥ 0.003 ≥ 0.001 ≥ 0.001) and never
exceeds `unreported_this_week` at the same level. All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive
   distribution** as the Numbers file: each of the 19 leg quantiles is converted to a weekly rate
   (×0.868 at +1 to strip the 09-27 Sunday and the backfill; ×0.985–0.987 thereafter) and the mass in each
   level band is summed — every path is classified, not the median (§4 shows the +1 and +4 arithmetic
   in full). The median path's weekly ratios (0.882, 0.902, 0.917, 0.921, Rt ≈ 0.75 → 0.83) sit inside the
   `continued_trend` band at all four horizons, which is why that regime stays modal
   (0.51/0.46/0.44/0.42) while `plateau` grows (0.22 → 0.30) as the shape correction accumulates.
   **Changed from the first pass:** the first component build carried Ituri at its observed −18% and North
   Kivu at −23%, giving 315/262/219/183 and `peak_decline` ≥ 0.30 from +2. Both legs were revised once
   the 26 September day was read: Mandima's +177.8%, Mongbwalu's +79.5% over 21 days and the 35%
   isolation-within-24h rate make a four-week continuation of −20%/week an upper-tail scenario, not a
   median. `peak_decline` was capped at 0.20 accordingly, and the released mass went to
   `continued_trend`.
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   28 September – 25 October**, at the §6 pair (cases 0.585, deaths 0.715), and the assumption is
   defensible because the mechanism that moved it this round — Ituri's sample volume — has already
   recovered to roughly its pre-strike level (1 348 samples in six days against ~1 800 at its August peak
   and 1 100 a week ago) with 4 700/day of spare national capacity. The reported death-to-case
   relationship is kept consistent with the *different* ascertainment of the two metrics: the implied
   true CFR is **39.57%** and the reported CFR is exactly 0.39570 × (0.715/0.585) = **48.36%**; the
   forecast cumulative CFR rises only to **48.61%** at +4, which requires the ascertainment ratio to drift
   from 1.2222 to 0.48609/0.39570 = **1.2284**, i.e. +0.5% — so essentially the whole CFR drift in the
   Numbers file is the **lag** of deaths behind a falling case curve, not any assumed ascertainment
   change. Because the case reporting rate **improved** (0.555 → 0.585) while the death rate barely moved
   (0.710 → 0.715), the death bands are held wider than the case bands at matching horizons (§3.7).
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
   never arrive (case `underreporting_rate` 0.415, deaths 0.285), §7 the delay among reports that do
   (case `unreported_this_week` 0.700 of the eventually-reported cohort, deaths 0.160). The implied share
   of the **cohort's true** cases reported by `+k` is `reporting_rate × (1 − still_unreported_+k)`:
   cases **0.176 (week end) → 0.480 (+1) → 0.562 (+2) → 0.577 (+3) → 0.581 (+4)**, converging on the
   permanent 0.585; deaths **0.601 → 0.694 → 0.705 → 0.709 → 0.711**, converging on 0.715. Both are
   plausible: roughly one in six of the week's true infections is laboratory-confirmed inside the week
   itself, rising to about four in seven within a month, while three in five of the week's true deaths are
   confirmed within the week because two thirds of confirmed deaths are detected *at* death. **Changed:**
   the mounted prior's `still_unreported_+4` converged on the permanent `underreporting_rate` by
   construction, which is the signature of the true-cohort denominator; under the correct denominator
   `still_unreported_+4` is a small residual (0.006 cases, 0.005 deaths) and the permanent loss lives
   entirely in §6. The two files no longer overlap.
4. **Late reporting ↔ numbers.** The DRC series is indexed by **confirmation date**, so the onset-to-
   confirmation delay of §7 is already embedded in the observed weekly confirmations; §7's backfill
   therefore adds **nothing** to §3.1's counts beyond the explicit **+4/week** retrospective allowance
   (which covers additions to *already past* confirmation dates, and has been exactly zero for five
   consecutive weeks). The two files are kept consistent in two concrete ways. First, the **09-27 Sunday**
   is handled once and only once: it is the missing day of the §7 cohort *and* the first day of the §3.1
   `+1` leg, and it enters the +1 median explicitly as **46 cases / 29 deaths**, with the leg's 90% band
   held wide rather than narrowed. Second, **the recent dip is read through §7's lag**: with a median
   onset-to-confirmation delay of about five days, week 39's confirmations reflect onsets centred around
   **16–22 September**, so the −20% printed this week is evidence about mid-September transmission, and
   the *most recent* onsets — including whatever is driving Mandima — are still largely unconfirmed. That
   is a second, independent reason the median path decelerates rather than extrapolating −20%/week.
5. **Spillover ↔ the rest.** Same anchor (2026-09-26), same horizons, same hotspot reads. The five
   deliverables agree on *where* the epidemic is going: **Ituri declining but with Mandima and Mongbwalu
   flaring** (≈236/week, samples +22.5%, positivity 23.1% → 15.4%, ring opening 31.7%), **North Kivu
   declining along the Uganda-facing axis with its bed constraint relieved** (≈111/week, positivity
   12.7% → 10.4%, 354 compliant beds at 63.0%), **Haut-Uélé flat but newly extended to Dungu on the South
   Sudan border and badly measured** (three of seven zones reporting), **Tshopo unstable at Kisangani**
   (two escaped confirmed cases, ERVEBO stock-out, 2 of 99 facilities IPC-compliant) and **Bas Uélé /
   Sud Ubangi notifying sporadically toward CAR and RoC** (Viadana 26 Sep; Sud Ubangi 22 Sep). Those reads
   map one-to-one onto the spillover moves: **South Sudan 0.168 → 0.190** (Dungu), **CAR 0.104 → 0.110**
   and **RoC 0.082 → 0.088** (Sud Ubangi's second case, Viadana, the Kisangani river hub), against
   **Uganda 0.300 → 0.270**, **Rwanda 0.078 → 0.072** and **Burundi 0.042 → 0.038** (their adjacent
   provinces cooling, which is the same fact that drives §3.5's declining median). The hazard weights stay
   **front-loaded (0.30/0.55/0.79/1.00)**, mirroring a median path in which border-province prevalence
   falls through the window.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a neighbour, so
   its re-introduction hazard is counted exactly once and the "Uganda ≤ DRC" reporting-rate constraint
   cannot be violated (§6).
7. **Shared frame propagated everywhere.** `forecast_date` **2026-09-29**, `anchor_date` **2026-09-26**,
   `days_from_anchor` **8 / 15 / 22 / 29** and `horizon_date` **2026-10-04 / 2026-10-11 / 2026-10-18 /
   2026-10-25** are byte-identical in `numbers`, `turning_points` and `spread`; `underreporting` carries
   the same `anchor_date` with no horizon; `future_underreporting` carries the same `anchor_date` plus
   `current_week_ending` **2026-09-27** and `horizon_week_ending` equal to the same four Sundays. The
   nowcast W(0) = **380 / 198** of §3.1 is used identically in §3.5 (path construction), §4 (regime
   thresholds 418 / 304-357 etc.), §6 (post-mortem and community-death shares) and §7 (cohort arithmetic).
8. **Interventions assessed, not assumed — and no pharmaceutical effect is credited.** There is **no
   licensed BDBV vaccine**: ChAdOx1 BDBV is in Phase I in the United Kingdom (50 healthy adults, first
   participant 24 July 2026, ~620 000 doses manufactured) and mRNA-1469 in Phase I in Canada (from
   4 August 2026), with initial Oxford results only *expected* by end-September and no route to
   deployment inside a window ending 25 October; WHO's standing guidance is that **licensed ERVEBO should
   not be used programmatically for Bundibugyo virus disease** because cross-protection is not
   established. The **compassionate ERVEBO vaccination of frontline personnel** (135/day at Bunia,
   4 300 doses distributed in Tshopo) is therefore not credited with any effect on the median path, the
   regime probabilities, the spillover dampening or the underreporting nowcast — and in any case it is
   **stocked out** in Tshopo (0 frozen doses, 26 Sep) and Bas-Uélé. On therapeutics, the **PARTNERS**
   platform trial has enrolled **515 participants** across five treatment centres (MBP134, remdesivir)
   and **EBO-PEP** **299 participants**, with **no efficacy result reported for either**, so no mortality
   or transmission effect is credited; the death:case path (0.505 → 0.490) is set from the observed series
   and the community/facility mix, not from therapeutics. **The interventions that the evidence does
   support within the window are non-pharmaceutical and are credited**: the laboratory expansion (26 labs,
   >4 700 samples/day, Ituri's volume +22.5%) enters §6 as improved ascertainment; the bed expansion
   (North Kivu 228 → 354 compliant beds, Matanda opened 21 September, occupancy 91.2% → 63.0%) and the
   Ugandan mobile laboratory at Butembo enter §3.5 as North Kivu's ×0.84–0.90 multipliers; conversely the
   **collapse of isolation-within-24h to 35.0%**, the deteriorating contact follow-up (74.7%) and the
   payment- and security-driven failures at points of control enter as the reason the decline decelerates
   and as the upper tail of §3.7 and the `reacceleration` mass of §4.

## 9. Self-check

* **Row counts:** numbers **16** (2 metrics × 2 types × 4 horizons); turning_points **40** (2 × 5 × 4);
  spread **80** (10 entities × 2 events × 4 horizons); underreporting **6** (3 quantities × 2 metrics);
  future_underreporting **18** (9 per metric).
* **Headers** match the specification exactly in all five files, including the full 19-quantile ladder
  `lo90…hi90` in `numbers`, `underreporting` and `future_underreporting`.
* **Interval ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row in all
  three interval-bearing files.
* **Numbers:** cumulative = anchor + running Σ new (8 067 + 386 + 306 + 281 + 259 = **9 299** ✓;
  3 901 + 200 + 153 + 139 + 127 = **4 520** ✓); **`+1` cumulative = anchor + `+1` new at every quantile**
  (e.g. cases lo90 8 067 + 282 = 8 349 ✓, hi90 8 067 + 530 = 8 597 ✓); every cumulative quantile ≥ the
  anchor and non-decreasing across horizons at all 19 levels (cases lo90 8 349 < 8 529 < 8 659 < 8 754;
  hi90 8 597 < 9 062 < 9 572 < 10 132; deaths lo90 4 036 < 4 118 < 4 176 < 4 218; hi90 4 191 < 4 441 <
  4 691 < 4 946); all values non-negative integers; implied cumulative CFR 48.18–48.89% at matching
  quantile pairs, bracketing the observed 48.357%.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight metric-horizon cells (0.51+0.22+0.18+0.09; 0.46+0.24+0.20+0.10; 0.44+0.27+0.18+0.11;
  0.42+0.30+0.16+0.12; 0.50+0.19+0.21+0.10; 0.45+0.20+0.23+0.12; 0.44+0.24+0.21+0.11;
  0.42+0.28+0.19+0.11); `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` exactly at all eight cells; each
  metric's regimes are read from its own series and its own leg ladder; no 0.00 or 1.00; the series are
  point-in-time and non-monotone.
* **Spillover:** all 20 series non-decreasing across +1..+4; `local ≤ imported` for every neighbour and
  for `ANY_NEIGHBOUR` at every horizon; `max p_i ≤ ANY ≤ Σ p_i` at all four horizons for both events
  (+4 imported 0.270 ≤ 0.589 ≤ 0.810; +4 local 0.108 ≤ 0.265 ≤ 0.297; +1 imported 0.081 ≤ 0.221 ≤ 0.243;
  +1 local 0.032 ≤ 0.086 ≤ 0.089); all probabilities interior (0.001–0.589); the neighbour set is exactly
  the nine mandated land-border countries plus `ANY_NEIGHBOUR`, with Kenya removed and its removal
  documented.
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile with the legs correctly **mirrored** (1/0.782 = 1.28 is the *lo90*
  of the case factor, 1/0.375 = 2.67 the *hi90*; 1/0.885 = 1.13 and 1/0.520 = 1.92 for deaths); rates to
  3 dp, factors to 2 dp; deaths ≥ cases on `reporting_rate` at every quantile, as the detection-at-death
  logic requires; Uganda emits no row and the reason is documented.
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly on the
  median scenario for both metrics (0.520+0.140+0.026+0.008+0.006 = 0.700;
  0.130+0.016+0.006+0.003+0.005 = 0.160); `still_unreported` non-increasing in k at every quantile level
  and ≤ `unreported_this_week` at the same level; all fractions in [0, 1] to 3 dp; the identities are
  exact on every scenario and approximate at the quantile level, as specified.
* **Every current-outbreak figure above traces to one of the files listed in §1**; the six reconciliation
  checks of §2.1 close to the unit; the one parsing artifact found (isolation column, 09-23/24/25) is
  identified, quarantined and not used; no external or remembered outbreak numbers are used anywhere.
