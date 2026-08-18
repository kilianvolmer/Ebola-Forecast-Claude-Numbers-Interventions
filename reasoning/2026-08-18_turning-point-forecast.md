# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak (DRC; Uganda post-closure)

**forecast_date:** 2026-08-18 (from run context; no clock available)
**Output CSV:** `forecasts/turning_points/2026-08-18.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** `reasoning/2026-08-11_turning-point-forecast.md` — used as a prior and explicitly revised, not copied.
**Round:** fourth (previous rounds 2026-07-28, 2026-08-04, 2026-08-11).

This forecast estimates the **probability that the shape of the reported curve changes** at four
point-in-time weekly snapshots. It is a regime classification, not a count forecast, and says nothing
about the level of cases/deaths, spillover risk or under-ascertainment.

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC cumulative confirmed cases/deaths/recoveries, daily, 2026-05-14 → last row labelled **2026-08-15**; isolation and suspected-case columns |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data GitHub series, latest 2026-08-11; INSP fallback for 2026-08-15 = SitRep N°093) and the per-day fallback register for 2026-08-12/13/14/15 |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register (no entries after 2026-07-28; no effect this round) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (unchanged for a fourth round) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda cross-section at **2026-07-21 and 2026-07-28** (identical rows; unchanged) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 670-679), Uganda country record (3049-3057), Ituri (1348-1356), North Kivu (4212-…), Haut-Uélé (11388-…), Tshopo (11738-…, 13253-…), **Bas Uélé (13190-13198, new)**, Bunia (2810), Rwampara (2312), Mongbwalu (1834) |
| `data/context-summaries/context_summary.json` | Laboratory/positivity record (line 6600), alert-management record (6031), data-quality/reconciliation record (3847), case-management occupancy record (10508), contact-follow-up record (4441), point-of-entry functionality (4865), traveller volumes (12953), strikes/non-payment (12426), community-death share (18822), insecurity/community obstruction (14907, 17483, 19715), Haut-Uélé weakness (19275), Tshopo non-reporting (19949), health-worker infections (482), IPC-ring coverage (912) |
| `data/npi-summaries/npi_summary.json` | Contact listing and follow-up record (line 1175), IPC-ring record (9327) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial record (3671), EBO-PEP record (3857), Tshopo experimental-treatment record (4769), Mongbwalu CTE record (2087), Musienene CT record (4639) |
| `data/context-summaries/screened_reports.json` (and the three sibling registers) | Report calendar: newest **INSP = 2026-08-15** (screened 2026-08-17); newest **Africa CDC = 2026-08-09** (screened 2026-08-14); newest **WHO AFRO weekly = data as of 2026-08-02** (screened 2026-08-07) |

**Authority rule applied.** INSP (national MoH institute) daily situation reports and WHO AFRO weekly
external situation reports are authoritative; Africa CDC executive briefs are corroboration only. All
weekly incidence below is built from the **single INSP national cumulative reporting-day series**; no
WHO-weekly figure is ever mixed with a daily figure inside one ratio. No new WHO weekly has appeared
since report 12 (data as of 2 August), so all mid-August dynamics rest on INSP, corroborated by
Africa CDC through 9 August.

**Reporting calendar.** WHO AFRO weeklies in this outbreak are dated 2026-07-05, 07-12, 07-19, 07-26
and **08-02** — all Sundays; week-endings are Sundays, as the instruction states. 2026-08-16 is a
Sunday and falls *before* forecast_date 2026-08-18 (a Tuesday), so the four weekly week-endings on/after
forecast_date are **2026-08-23, 2026-08-30, 2026-09-06, 2026-09-13**. ISO weeks used below:
W29 = 13–19 Jul, W30 = 20–26 Jul, W31 = 27 Jul–2 Aug, W32 = 3–9 Aug, W33 = 10–16 Aug.

### 1.1 Anchor-date reconciliation and two CSV artifacts (both material)

**(a) The anchor label is correct this round.** The CSV's last row is labelled **2026-08-15** with
4,945 cases / 2,325 deaths / 1,040 recoveries. `DRC_numerical_data_daily_metadata.json` attributes it
to the **INSP fallback for date 2026-08-15, SitRep N°093** (`SitRep_MVEBDB_093_15_08_2026.pdf`), and
`spread_summary.json` independently states that "INSP's situation report N°093 for the reporting day of
15 August 2026 … reaches 4 945 cumulative confirmed cases and 2 325 confirmed deaths (case fatality
47.0%)". So **anchor_date = 2026-08-15** with no shift. (Contrast last round, where the row labelled
2026-08-08 was in fact the 7 August reporting day.)

**(b) The 8 August reporting day is missing from the CSV and is restored from the narrative.** The CSV
jumps from the row labelled 2026-08-08 (4,209/1,916 = the **7 August** reporting day, SitRep N°085) to
2026-08-09 (4,381/2,011 = the **9 August** reporting day, SitRep N°087). The 8 August values —
**4,294 confirmed cases and 1,960 confirmed deaths**, 85 new cases and 29 new deaths (Ituri 68, North
Kivu 10, Haut-Uélé 7) — are given twice in `spread_summary.json` (INSP SitRep N°086 *and* Africa CDC
executive brief No. 83, both for the reporting day of 8 August). Restoring that row is what makes the
day-of-week-matched W32/W33 comparison below possible; omitting it would have forced a 6-vs-7-day
comparison and overstated the acceleration.

**(c) Column swap on 12–14 August.** In the CSV rows for 2026-08-12/13/14 the value in the
`national_cumulative_confirmed_deaths` column is 634 / 749 / 777 and the value in the
`national_cumulative_recovered_cases` column is 2,184 / 2,214 / 2,272. The metadata's per-day fallback
entries carry the same mis-assignment. `spread_summary.json` shows the second series is the **death**
series: SitRep N°090 (12 Aug) = 4,665 / **2,184**; N°091 (13 Aug) = 4,727 / **2,214**; N°092 (14 Aug) =
4,843 / **2,272**. This is decisive — recoveries were 918 on 11 August and 1,040 on 15 August, so 634 /
749 / 777 cannot be recoveries either, and 2,184 → 2,214 → 2,272 → 2,325 (15 Aug) is a clean monotone
death series. **All death arithmetic below uses the narrative values, not the CSV death column.**
Reading the CSV death column literally would have shown deaths collapsing from 2,128 to 634 — a
spurious "peak" of the largest possible magnitude.

---

## 2. Countries included / excluded

**Included:**

* **DRC** — `status: active`, last confirmed case **2026-08-15**, now **six** affected provinces
  (Haut-Uélé, Ituri, North Kivu, South Kivu, Tshopo and **Bas Uélé**, new on 12 August) and **55 of 151
  health zones (36.4%)**, 246 of 3,104 health areas. Ituri concentrates 84.8% of cumulative confirmed
  cases and 88.1% of the 15 August confirmations. The primary object of this forecast.
* **Uganda** — **formally closed** (MoH declaration 2026-07-28; WHO weekly 12 records Kampala's date of
  last case as 21 June 2026 with the full 42 days elapsed). A strict reading of the inclusion rule
  ("not formally closed") would now exclude it. I retain it, flagging the tension, because (i) the
  launching brief asks for DRC "and cross-border Uganda"; (ii) WHO (2 Aug) still assesses Uganda at
  **high risk of reintroduction** along cross-border mobility corridors and Africa CDC repeats the
  Mahagi/Aru/Ariwara warning through 8 August; and (iii) the three previous rounds carried Uganda rows
  and comparability is requested. Its regime question is well posed as
  **P(renewed sustained transmission)** and its probabilities are set accordingly low.

**Excluded:**

* **France** — single imported case (physician, confirmed 2026-06-24), no secondary transmission.
* **Germany / unnamed European destination** — single imported case (aid worker medevaced 2026-07-12);
  `spread_summary.json` creates no country record because the destination is not named.
* **South Sudan, Kenya** — preparedness/at-risk only, no confirmed case.
* **Bas Uélé** is a **new sixth province of DRC**, not a new country; it does not add a forecast row.

---

## 3. DRC — anchor and growth arithmetic

**Anchor:** 2026-08-15 — **4,945 cumulative confirmed cases, 2,325 cumulative confirmed deaths**
(crude case fatality 2,325/4,945 = **47.02%**), 1,040 recoveries.

### 3.1 Reporting-day series used (INSP reporting days, cumulative cases / deaths)

19 Jul 2,423/967 · 20 Jul 2,473/999 · 21 Jul 2,536/1,033 · **22 Jul 2,905/1,269** · 23 Jul 2,973/1,309 ·
24 Jul 3,075/1,354 · 25 Jul 3,200/1,405 · 26 Jul 3,262/1,437 · 27 Jul 3,360/1,487 · (28–29 Jul no
report) · 30 Jul 3,605/1,587 · 31 Jul 3,674/1,621 · 1 Aug 3,748/1,657 · 2 Aug 3,802/1,707 ·
3 Aug 3,874/1,751 · 4 Aug 3,973/1,801 · 5 Aug 4,053/1,850 · 6 Aug 4,120/1,887 · 7 Aug 4,209/1,916 ·
**8 Aug 4,294/1,960** (restored, §1.1b) · 9 Aug 4,381/2,011 · 10 Aug 4,449/2,061 · 11 Aug 4,566/2,128 ·
12 Aug 4,665/2,184 · 13 Aug 4,727/2,214 · 14 Aug 4,843/2,272 · **15 Aug 4,945/2,325**.

Daily new confirmed cases as published: 72 (3 Aug), 99, 80, 67, 89, 85, 87, 68, **118 (11 Aug — the
highest daily figure of the outbreak)**, 100, 62, 116, **101 (15 Aug)**. Cumulative increments differ
from the published daily figures by at most 1 case/day (−1 on 11 and 12 Aug, +1 on 15 Aug, the last
explained by INSP's footnote that a Makiso-Kisangani case of 14 August had been omitted from SitRep
N°092). That is <1% noise and irrelevant to a regime classification; the arithmetic below uses
cumulative differences.

**Harmonisation adjustment (carried forward unchanged).** On 22 July cumulative cases jumped
2,536 → 2,905 (+369) and deaths 1,033 → 1,269 (+236) while INSP notified only 97 cases and 62 deaths.
Backfill = 369 − 97 = **272 cases**, 236 − 62 = **174 deaths**, exactly WHO weekly 11's figures
("272 cases and 174 deaths … identified through retrospective data reconciliation"). W30 is therefore
computed on 3,262 − 272. WHO weekly 12 confirms no comparable reconciliation inflated W31. **No
reconciliation batch is reported in W32 or W33 either** — the only reconciliation notes in the
8–15 August decks are (i) Haut-Uélé's cumulative figures "harmonised with the provincial management
team" on 12 August (a province contributing 6 cases that day) and (ii) the +1 Makiso case of 15 August.

### 3.2 Weekly (Mon–Sun) confirmed cases

| ISO week | Dates | Cases | WoW ratio |
|---|---|---|---|
| W29 | 13–19 Jul | 2,423 − 1,963 = **460** | 1.357 |
| W30 | 20–26 Jul | (3,262 − 272) − 2,423 = **567** | 1.233 |
| W31 | 27 Jul–2 Aug | 3,802 − 3,262 = **540** | 0.952 |
| W32 | 3–9 Aug | 4,381 − 3,802 = **579** | **1.072** |
| **W33 (part)** | **10–15 Aug (Mon–Sat)** | **4,945 − 4,381 = 564** | see below |

**Day-of-week-matched projection (the clean one).** W32's Mon–Sat (3–8 Aug) = 4,294 − 3,802 = **492**;
W33's Mon–Sat (10–15 Aug) = **564**. Matched ratio **564/492 = 1.146**. W32's Mon–Sat share of its week
was 492/579 = 84.97%, so full-week W33 projects to 564/0.8497 = **~664**, i.e. **W33/W32 ≈ 1.147**.
A cruder check (add the 6-day mean 564/6 = 94 for Sunday 16 Aug) gives 658, ratio 1.136. Take
**W33 ≈ 660 ± 5, +13 to +15% on W32**.

**Rolling non-overlapping 7-day windows (independent of ISO alignment):**
* Jul 26–Aug 1: 3,748 − 3,200 = **548**
* Aug 2–8: 4,294 − 3,748 = **546**
* Aug 9–15: 4,945 − 4,294 = **651**

**Growth arithmetic, cases**
* Last week, ISO (W32 579 → W33 664): r = ln(1.147)/7 = 0.13715/7 = **+0.01959/day**;
  doubling 0.6931/0.01959 = **35.4 d**; **Rt proxy (Tg = 14 d) = exp(0.2743) = 1.32**.
* Last week, rolling (546 → 651): r = ln(1.19231)/7 = 0.17591/7 = **+0.02513/day**; doubling
  **27.6 d**; **Rt proxy = exp(0.3518) = 1.42**.
* Last 2 weeks (W31 540 → W33 664): r = ln(1.2296)/14 = 0.20670/14 = **+0.01476/day**; doubling
  **46.9 d**; **Rt proxy = exp(0.2067) = 1.23**.
* Last 4 weeks (W29 460 → W33 664): r = ln(1.4435)/28 = 0.36703/28 = **+0.01311/day**; doubling
  **52.9 d**; **Rt proxy = exp(0.1835) = 1.20**.
* Daily mean: 3–9 Aug 579/7 = **82.7/day**; 10–15 Aug 564/6 = **94.0/day** (**+13.7%**).

**Read: the two-week plateau of W31–W32 that dominated last round's forecast has broken UPWARD.**
Weekly incidence went 567 → 540 → 579 → ~664; last round I projected W32 at ~533 and it came in at
**579** (+8.6% above the projection). Rt proxy is now 1.32 on the ISO week, 1.42 on rolling windows,
1.23 on two weeks and 1.20 on four weeks — every window above 1, and the short windows above the long
ones, which is the signature of re-acceleration rather than a plateau. The curve is **accelerating**.

### 3.3 Provincial decomposition of the acceleration (exact, and it reconciles)

Provincial daily confirmations from the INSP narrative:

* 9 Aug Ituri 57, NK 15, HU 15 · 10 Aug Ituri 53, NK 15 (HU no data) · 11 Aug Ituri 98, NK 18, HU 2 ·
  12 Aug Ituri 67, NK 25, HU 6, Tshopo 1, **Bas Uélé 1** · 13 Aug Ituri 41, NK 16, HU 4, Tshopo 1 ·
  14 Aug Ituri 85, NK 19, HU 12 · 15 Aug Ituri 89, NK 8, HU 3, Tshopo 1.

| Province | W32 (3–9 Aug) | W33 (10–15 Aug, 6 d) | change |
|---|---|---|---|
| Ituri | ~444 | **490** | **+10.4%** on 1 fewer day |
| North Kivu | ~81 | **116** | **+43.2%** |
| Haut-Uélé | ~52 | **42** | **−19.2%** |
| Tshopo | 2 | 3 | small |
| Bas Uélé | 0 | 1 | new province |
| **Total** | **579** | **652** | +12.6% |

The W32 provincial figures use the published daily breakdowns for 3, 4, 6, 7, 8 and 9 August plus the
5 August split inferred from the national 80 minus the laboratory positives reported that day for North
Kivu (11), Haut-Uélé (7) and Tshopo (1), i.e. Ituri ≈ 61. The column sums to **579**, exactly the
independent cumulative-difference figure for W32 — so the decomposition is internally consistent.

**This is a broad-based acceleration, and its composition has changed since last round.** Last round
the upward driver was Haut-Uélé/Tshopo geographic diffusion while Ituri fell and North Kivu flattened.
Now **North Kivu has re-accelerated hard (+43%)**, **Ituri has resumed growth (+10% on six days)** — with
Bunia jumping to 41 cases on 15 August alone, "the largest single-zone contribution of the day, close to
half of Ituri's 89" — and **Haut-Uélé has cooled**. A sixth province (Bas Uélé, Buta health zone,
symptom onset 1 August, confirmed post-mortem) and a new health zone (Tshopo HZ, 13 August) were added.
Because the two largest components are both rising, the mixture no longer produces a shelf.

### 3.4 Weekly confirmed deaths

Cumulative confirmed deaths at week-ends: 19 Jul 967; 26 Jul 1,437 raw → **1,263** adjusted (−174);
2 Aug 1,707; 9 Aug 2,011; 15 Aug 2,325.

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W29 | 967 − 719 = **248** | 1.253 |
| W30 | 1,263 − 967 = **296** | 1.194 |
| W31 | 1,707 − 1,437 = **270** | 0.912 |
| W32 | 2,011 − 1,707 = **304** | **1.126** |
| **W33 (part)** | **2,325 − 2,011 = 314 (Mon–Sat)** | see below |

**Day-of-week-matched:** W32 Mon–Sat (3–8 Aug) = 1,960 − 1,707 = **253**; W33 Mon–Sat = **314**. Matched
ratio **314/253 = 1.241**. W32's Mon–Sat share = 253/304 = 83.22%, so full-week W33 projects to
314/0.8322 = **~377**, i.e. **W33/W32 ≈ 1.24**. Adding the 6-day mean for Sunday gives 366, ratio 1.20.
Take **W33 deaths ≈ 370 ± 8, +20 to +24% on W32.**

**Rolling non-overlapping 7-day death windows:** Aug 2–8 = 1,960 − 1,657 = **303**;
Aug 9–15 = 2,325 − 1,960 = **365**.

* Deaths last week, ISO (304 → 377): r = ln(1.240)/7 = 0.21511/7 = **+0.03073/day**; doubling
  **22.6 d**; **Rt proxy = exp(0.4302) = 1.54**.
* Deaths last week, rolling (303 → 365): r = ln(1.20462)/7 = 0.18618/7 = **+0.02660/day**; doubling
  **26.1 d**; **Rt proxy = exp(0.3724) = 1.45**.
* Deaths last 2 weeks (W31 270 → W33 377): r = ln(1.3963)/14 = 0.33374/14 = **+0.02384/day**;
  **Rt proxy = 1.40**.
* Deaths last 4 weeks (W29 248 → W33 377): r = ln(1.52016)/28 = 0.41882/28 = **+0.01496/day**;
  doubling **46.3 d**; **Rt proxy = 1.23**.
* Daily deaths mean: 3–9 Aug 304/7 = **43.4/day**; 10–15 Aug 314/6 = **52.3/day** (**+20.5%**).
* Daily deaths 8–15 Aug (cumulative increments): 44, 51, 50, 67, 56, 30, 58, 53.

Crude CFR among confirmed cases: 44.90% (2 Aug) → 45.52% (7 Aug) → **47.02%** (15 Aug), i.e. +1.5
points in eight days after +0.6 in the preceding five — the post-mortem-swab ascertainment effect is
still pushing CFR up, and provincial case fatality in North Kivu reached **71.4%** (12 Aug) before
easing to 69.9% (14 Aug), the highest of the affected provinces.

**Read: deaths are accelerating faster than cases** (+20 to +24%/week against +13 to +15%; Rt proxy
1.45–1.54 on one week against 1.32–1.42 for cases). Last round I read deaths as "the metric with the
more clearly intact growth regime"; that has been confirmed and amplified. This matters because a death
series cannot be manufactured out of laboratory throughput the way a case series partly can.

### 3.5 Is the acceleration a reporting artifact? (the central question this round)

**Evidence that part of it is throughput-driven (argues for artifact):**

1. **National samples analysed rose steeply.** 326 (7 Aug) → **400** (8 Aug) → **405** (9 Aug) → 376
   (10 Aug) → **516** (11 Aug), i.e. a mean of 424/day across 8–11 August against 343/day on 6–7
   August (**+24%**), and +58% from 7 to 11 August. Confirmations mechanically follow.
2. **Apparent positivity did not rise.** 27.3% (7 Aug), then **21.3%, 21.5%, 20.7%, 22.9%** on
   8–11 August. So the *rate* of positives per sample is flat-to-slightly-lower while the denominator
   grows. On 11 August Ituri returned 119 positives including 21 re-samples, i.e. 98 new confirmations
   — re-samples are excluded from the case count, so the case series is not inflated by re-testing.
3. **Haut-Uélé's cumulative figures were "harmonised with the provincial management team" on
   12 August**, a step change in a small component of a day (100 cases) that included the outbreak's
   second-highest daily count.
4. **No laboratory data at all from Tshopo** on 14 and 15 August (province "remains non-reporting"),
   Bas-Uélé alert data unavailable on 13–15 August, and only four of six provinces transmitting alert
   data on 14–15 August — so the national total is assembled from a moving set of reporters.
5. **Right-truncation:** 14–15 August are the newest and least complete reporting days, and W33 is a
   six-day observation projected to seven.

**Evidence that the acceleration is real (argues against artifact) — and it is stronger:**

1. **Deaths rose 20–24% week-over-week and CFR rose 1.5 points in eight days.** Laboratory throughput
   does not create deaths. Ituri's 15 August admissions numbered **116 new admissions** to provincial
   treatment centres.
2. **Alert volume, validated suspected cases and contacts all rose in step.** Alerts recorded:
   1,282 (8 Aug) → 1,426 → 1,605 → 1,542 → 1,531 → 1,679 → 1,699 → **1,730** (15 Aug), **+35%**;
   validated suspected cases 258 → 242 → 389 → 324 → 328 → 330 → 403 → **380**; contacts to be followed
   17,141 (8 Aug) → 20,728 (11 Aug) → 21,926 (13 Aug) → **24,383** (15 Aug), **+42%**, with 898 and 810
   new contacts listed in Ituri on 14 and 15 August against ~350–660/day in early August. Four
   independent surveillance streams cannot all be scaled by a laboratory decision.
3. **Isolation censuses turned back up.** Ituri patients: 501 (8 Aug), 508, 417, 375 (11 Aug), 438,
   528, 545, **548** (15 Aug) — a 46% rise from the 11 August trough — with occupancy 44.4% → 55.3%
   *on a bed base that grew from 845 to 991* (Kasenyi 80-bed ETC inaugurated 9 August, Mongbwalu CTE
   inaugurated 14 August). North Kivu's long-frozen 141-bed base finally rose to 206 beds, yet it held
   170 patients (82.5%) on 15 August with suspected-case beds at **100%**.
4. **Control performance deteriorated sharply in the epicentre.** IPC rings opened in Ituri: 23 of 76
   (10 Aug), 19 of 73 (11 Aug), 19 of 143 (12 Aug), 19 of 163 (13 Aug), 23 of 115 (14 Aug),
   **21 of 171 (15 Aug)** — i.e. **12% of required rings**, attributed by INSP to a **strike of the
   decontamination workers at Nizi**, insecurity at Komanda, family refusals at Kilo, insufficient
   inputs at Mandima and untraceable addresses. Only 9 hygiene kits were handed over across the day's
   rings on 15 August. This is a genuine loss of transmission control, not a measurement change.
5. **Industrial action spread to the border network.** Non-payment of point-of-entry providers in
   **Ituri, North Kivu and Haut-Uélé**, causing a strike that deprived **six Haut-Uélé points of
   control** of reporting on 15 August; weak screening at Pont-Shari (Ituri) for want of uniformed
   services; 2,035 (2.46%) and 2,187 (2.78%) screening refusals in North Kivu on 14–15 August.
6. **Contact tracing is nowhere near sufficient.** Africa CDC (10 Aug): about **eight contacts listed
   per confirmed case against a target of 40–60**, so true coverage is **12–18%** of the 78,000–118,000
   contacts expected. National follow-up 82.4–85.3% of a grossly incomplete list; Haut-Uélé 61.6–61.8%.
7. **Late presentation persists.** Community deaths as a share of confirmed deaths: 74.6% (11 Aug),
   52.8% (12), 46.7% (13), 65.5% (14), 62.3% (15) — some improvement on the 67–71% of early August but
   still the majority; chains are still being found at the graveside.
8. **Still no vaccine.** The newest research-pillar entries (5 August) report PARTNERS at 60
   participants and EBO-PEP at 41, "no vaccination data reported" for Ituri on 3, 4 and 5 August, and
   nothing later. The single most powerful curve-bending tool remains absent in the anchor week.
9. **Geographic extent grew again**: sixth province (Bas Uélé, 12 Aug) and 55 of 151 health zones
   (13 Aug), after a week WHO had already described (2 Aug) as "still in an expansion phase".
10. **Nosocomial transmission continues**: a newly confirmed health-care provider admitted at Isiro
    (Haut-Uélé) on 14 August, extending frontline infection to the newest province; frontline staff
    again among Ituri's 15 August admissions.

**Verdict.** Roughly a third of the W33 case rise is plausibly throughput (samples +24% at flat
positivity); the rest, and essentially all of the death rise, is real. A regime read of "accelerating"
is warranted, with the caveat that the *reported* case curve would flatten mechanically if sample
throughput stops growing — which is exactly why `plateau` retains substantial mass below.

### 3.6 Other confounders that could mimic a turn without a transmission change

1. **Death-allocation backlog growing:** confirmed deaths in Ituri treatment centres still "to be
   allocated" by health zone rose 84 (12 Aug) → 98 (13 Aug) → **130** (15 Aug). The national total is
   unaffected, but an actively reconciled death database is one that steps.
2. **Pervasive internal inconsistency in the newest decks:** the 12 August report says six provinces
   reported while its alert table lists five; the 14 August report gives a 94.5% suspected-case
   investigation rate in key messages against 82.9% in its surveillance section; North Kivu's
   suspected-bed occupancy is given as 94.3% in the figures and 103% in the challenges of the same day.
3. **Backfill has historically run both ways** (+272/+174 on 22 Jul; +11 North Kivu 27 Jul; +7
   Haut-Uélé 30 Jul; −2 North Kivu 4 Aug; Haut-Uélé harmonisation 12 Aug; +1 Makiso 15 Aug).
4. **Insecurity is two-sided:** 17 North Kivu health areas remained "problem zones" on 14–15 August, a
   safe burial could not be performed at Epulu/Zunguluka for security reasons, patients absconded
   (22 cumulative escapes at Masereka). Insecurity both sustains transmission and suppresses reported
   counts, so a deterioration can move the reported curve either way.
5. **The CSV column swap of §1.1c** would, taken literally, manufacture a catastrophic apparent decline
   in deaths.

### 3.7 Regime definitions applied to DRC this round

The convention of the three previous rounds defines the **anchor trajectory as the established growth
path of Rt proxy ≈ 1.2–1.3, i.e. roughly +10% to +25%/week**. The important change this round is that
the **observed state has returned inside that band** (W33/W32 ≈ 1.15; 2-week Rt 1.23; 4-week Rt 1.20),
whereas last round the observed state was flat and the anchor path was growth. The definitional tension
that dominated the last two rounds has therefore **resolved in favour of the convention**, and no
sensitivity adjustment is needed. Hence:

* `continued_trend` — the growth path persists: weekly incidence at the horizon still rising at roughly
  +8% to +25%/week (Rt proxy ≈ 1.15–1.35).
* `plateau` — incidence levels off near the current ~660/week (~94/day): WoW ratio ≈ 0.95–1.07 with no
  sustained decline. Net near-zero change versus now.
* `peak_decline` — W33 (or W34) confirmed as the peak, followed by sustained decline: successive weeks
  materially below ~660, WoW ≈ ≤0.88 sustained.
* `reacceleration` — a marked upward break *above* the anchor path: >~+25–30%/week, e.g. a North
  Kivu/Bunia explosion, a further new province, or a large harmonisation step.

**Central mixture projection for W34, as a sanity check on the split.** Apportioning the W33 full-week
projection of ~664 by the W33 provincial shares gives Ituri ≈ 499, North Kivu ≈ 118, Haut-Uélé ≈ 43,
other ≈ 4. Applying plausible provincial factors (Ituri ×1.08 with rings at 12% and Bunia surging,
North Kivu ×1.15, Haut-Uélé ×1.00, other ×1.5) gives 539 + 136 + 43 + 6 = **724**, i.e. W34/W33 ≈
**1.09** — continued growth, but at the *lower* edge of the band and close to the plateau boundary.
A control-gain variant (Ituri ×0.95, North Kivu ×1.00) gives 474 + 118 + 43 + 5 = **640**, ratio
**0.96** — a plateau. The two plausible mixtures straddle the continued/plateau boundary, which is why
`continued_trend` is modal but `plateau` keeps ~0.22–0.26 throughout.

### 3.8 DRC probabilities and their justification

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-23 | 8 | 0.52 | 0.22 | 0.06 | 0.20 | 0.48 |
| +2 | 2026-08-30 | 15 | 0.45 | 0.25 | 0.11 | 0.19 | 0.55 |
| +3 | 2026-09-06 | 22 | 0.41 | 0.26 | 0.16 | 0.17 | 0.59 |
| +4 | 2026-09-13 | 29 | 0.38 | 0.26 | 0.20 | 0.16 | 0.62 |

* **`any_substantial_change` is revised DOWN materially from last round** (0.66 → 0.48 at +1;
  0.73 → 0.62 at +4). This is the round's headline revision and it is driven by data, not by taste:
  last round's modal call (`plateau` 0.36 at +1) **did not verify** — W32 came in at 579 against my
  ~533 projection and W33 projects to ~664, so the flattening was a two-week pause inside a growth
  regime, not a shelf. With the observed state back on the anchor path, "no substantial change" becomes
  the most likely outcome at every horizon.
* **`continued_trend` is now modal (0.52 at +1)**, up from 0.34. Every growth window is above 1
  (1.32 / 1.42 / 1.23 / 1.20), the acceleration is broad-based across the two largest provinces,
  IPC ring coverage in the epicentre has collapsed to 12% of requirement under strike and insecurity,
  contact tracing reaches 12–18% of expected contacts, and there is still no vaccine. The probability
  decays to 0.38 by +4 because four weeks is long enough for the substantial capacity scale-up
  (Ituri 845→991 beds, North Kivu 141→206, two new ETCs, 85.3% contact follow-up) to bite.
* **`plateau` is the leading change regime (0.22 → 0.26)**. Three mechanisms support it: (i) the
  throughput component — if samples analysed stop growing beyond ~500/day at ~22% positivity the
  reported curve flattens by construction; (ii) Haut-Uélé already turned down (−19%); (iii) the central
  mixture projections straddle 0.96–1.09. It rises slightly with horizon as the capacity scale-up
  matures, then stops rising because a shelf must eventually break.
* **`peak_decline` starts very low (0.06) and climbs to 0.20.** It is barely credible that a clear peak
  followed by sustained decline is visible by 23 August when the anchor week set the outbreak's highest
  daily count (118 on 11 Aug), added a sixth province, and saw deaths accelerate to Rt≈1.5. By +4 the
  bed base, the falling community-death share (74.6% → ~62%) and rising recoveries (26.5/day over
  8–15 Aug against 20.2/day the week before) make a genuine turn plausible but still a minority.
* **`reacceleration` is raised to 0.20 at +1** (from 0.16) and eased to 0.16 by +4. Upward drivers are
  concrete and near-term: North Kivu +43% in a week with 100% occupancy of its suspected-case beds and
  71% provincial case fatality (so most non-fatal infections there are still missed and can appear the
  moment detection improves); Bunia at 41 cases in a single day; sample throughput still climbing
  (+58% in four days); a sixth province just added with Bas-Uélé and Tshopo alert data unavailable; and
  a live harmonisation pipeline. It eases with horizon because sustaining >25%/week becomes harder as
  the base grows and capacity scales.
* Non-monotonicity is intentional and permitted: `continued_trend` falls, `plateau` and `peak_decline`
  rise, `reacceleration` falls slightly.

**Deaths** — same direction, damped and lagged; every death regime-change probability is strictly below
the case one at the same horizon.

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-23 | 8 | 0.62 | 0.20 | 0.04 | 0.14 | 0.38 |
| +2 | 2026-08-30 | 15 | 0.54 | 0.23 | 0.08 | 0.15 | 0.46 |
| +3 | 2026-09-06 | 22 | 0.49 | 0.24 | 0.13 | 0.14 | 0.51 |
| +4 | 2026-09-13 | 29 | 0.45 | 0.24 | 0.17 | 0.14 | 0.55 |

* **`any_substantial_change` is revised down (0.48 → 0.38 at +1; 0.65 → 0.55 at +4)** for the same
  reason as cases, and by more at the short end because the death growth regime is the *cleanest*
  signal in the file: W31 270 → W32 304 → W33 ~377, one-week Rt proxy 1.45–1.54, two-week 1.40,
  four-week 1.23, CFR still climbing 45.5% → 47.0%. Deaths are growing faster than cases, so a death
  regime change within eight days would require a break with no precursor.
* **`plateau` (0.20 → 0.24) is the leading death-change regime**, placed by the 1–3-week case-to-death
  lag: if the case curve flattens in late August, deaths level off in the +2 to +4 window.
* **`peak_decline` starts at 0.04** — deaths accelerated in the anchor week and 130 Ituri
  treatment-centre deaths are still awaiting allocation — and reaches 0.17 by +4, supported by the
  falling community-death share, the new ETC capacity, rising recoveries and North Kivu's case fatality
  easing 71.4% → 69.9%.
* **`reacceleration` (0.14–0.15)** rests on the demonstrably step-prone death series (recurrent
  provincial harmonisations in both directions), on the 130-death unallocated pool, on North Kivu's
  ~70% provincial case fatality, and on the fact that a majority of confirmed deaths are post-mortem
  community swabs, so improving swab coverage alone can step the series up.
* Death `any_change` < case `any_change` at every horizon: 0.38<0.48, 0.46<0.55, 0.51<0.59, 0.55<0.62.

---

## 4. Uganda — anchor and read

**Anchor:** 2026-07-28 — **20 cumulative confirmed cases, 2 confirmed deaths**
(`numerical_data_uganda_cases.csv` last row; `numerical_data_uganda_numerical_values.csv` row 3). Both
Uganda files are **unchanged for a fourth consecutive round** (the cross-sections for 2026-07-21 and
2026-07-28 are identical in every column), so the anchor does not advance.

Arithmetic: last new confirmed case **2026-06-21** (cumulative 19 → 20). From 2026-06-22 to the anchor
there are **37 consecutive zero days**; to forecast_date 2026-08-18, **58 days = 8.3 weeks**. Weekly
incidence has been 0 for eight consecutive weeks, so no ratio, no r, Rt undefined/0 in the reported
data. Cross-section: `active_contacts_under_follow_up` **0**; `contacts_completed_21_day_follow_up`
**821** of `contacts_listed_all_time` **831**; `current_admissions` **0**; `recoveries` **18**;
`cumulative_deaths` **2** (18 + 2 = 20, every case resolved); `total_persons_tested` **2,482** →
**0.81% positivity**; `alerts_verified` 594 of 604; `travellers_screened` 5,465; `imported_cases` 15,
`local_cases` 5. The second confirmed death dates to 2026-05-28, ~11.6 weeks before forecast_date.

**Status: formally ended** (MoH declaration 2026-07-28; WHO weekly 12 records the full 42 days
elapsed). The newest in-repo Uganda mention is Africa CDC brief No. 83 (reporting date 8 August), which
retains Uganda "only as a historical continental total … excluded from DRC operational indicators".
The salient regime change is therefore `reacceleration` = a **re-introduction that seeds renewed
sustained transmission**.

### 4.1 Balance of forces

*Upward:*
* The DRC source epidemic is **17.5% larger** than at the last anchor (4,945 vs 4,209 cumulative) and
  **4.7x** its size on the date of Uganda's last case (1,048 on 21 Jun) — and it is **re-accelerating**
  (~660 cases/week against ~535 a week ago).
* WHO (2 Aug) still assesses Uganda at **high risk of reintroduction**; the Ariwara–Aru–Mahagi corridor
  towards West Nile and the Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert) and Beni–Kasindi routes
  remain named; Africa CDC repeats the Mahagi/Aru/Ariwara warning through 8 August.
* **Border-network continuity degraded on the DRC side by industrial action**: non-payment of
  point-of-entry providers in Ituri, North Kivu and Haut-Uélé, a strike depriving six Haut-Uélé points
  of control of reporting (15 Aug), weak screening at Pont-Shari (Ituri) for want of uniformed
  services, and 2.46–2.78% screening refusals in North Kivu on 14–15 August.
* Traveller volumes remain enormous: **221,313** movements through Ituri and North Kivu points of entry
  on 14 August alone (Ituri 138,816), plus 84,432 checked in South Kivu.
* Uganda's own history is repeated importation along trucking corridors (May index cluster via
  Hoima/Kampala; 19–21 June truck driver), and the May cluster shows an importation can seed real local
  transmission (5 local cases, 4 health-worker cases).
* Post-closure Ugandan surveillance intensity is not re-reported in-repo; the status of the Bwera and
  Arua mobile laboratories after 28 July is not stated, and the Uganda files have been frozen since
  21 July, so the anchor may be stale rather than genuinely observed-zero.

*Downward:*
* **Eight consecutive weeks with zero importations** despite a source epidemic that has nearly
  quintupled — the strongest available evidence that the current hazard is far below the
  early-outbreak rate.
* The **42-day clock is complete on WHO's own accounting**; all 831 listed contacts completed 21 days
  with no linked case; zero contacts, zero admissions, 0.81% positivity on 2,482 tests; all 20 cases
  resolved.
* **The DRC expansion front is moving away from the Uganda border**, westward along the
  Nia-Nia–Isiro–Kisangani–Buta axis: the new units of the anchor week are **Bas Uélé (Buta)** and
  **Tshopo health zone**, and Mahagi, Aru, Ariwara and Tchomia do **not** appear in any of the Ituri
  daily zone breakdowns for 12–15 August (12 Aug: Bunia 23, Rwampara 18, Nizi 7, Nia-Nia 5, Fataki 4,
  Lolwa 3, Mangala 2, Mongbwalu 2, Damas 1, Drodro 1, Nyankunde 1).
* DRC-side point-of-entry **coverage** was 100% on 15 August in Ituri (60/60), North Kivu (18/18) and
  South Kivu (9/9), with a 97.4% screening rate on 14 August.

**Explicit hazard arithmetic.** Detected-importation hazard set at **λ ≈ 0.065/week**, marginally above
last round's 0.06: the eight-week zero streak and the quiet Ituri border zones pull down, while the
17.5%-larger and re-accelerating source epidemic and the strike-degraded point-of-entry continuity pull
up. (For reference, two detected introductions in the ~5.3 weeks from 15 May to 21 June would give
0.38/week, and pooling all 13.6 weeks gives 0.147/week; the recent regime is clearly different, and a
Poisson upper bound on 0 events in 8.3 weeks alone admits ~0.36/week, so this remains the least
well-constrained number in the forecast.)

Time from forecast_date to horizons: 0.71, 1.71, 2.71, 3.71 weeks.
P(≥1 detected importation) = 1 − exp(−0.065w) = **0.045, 0.105, 0.162, 0.214**.

* `reacceleration` = P(importation) × P(seeds sustained transmission *visible in the reported series* by
  the horizon), discounting at short lead for incubation plus confirmation of a *secondary* case:
  factors ≈ 0.10, 0.25, 0.35, 0.40 → 0.005, 0.026, 0.057, 0.086; plus ~0.004 for an already-circulating
  undetected chain (small, the 42 days being complete) → **0.01, 0.03, 0.06, 0.08** (rounded, with
  0.01 held as a floor).
* `plateau` = an isolated re-introduced case reported without onward growth — a level shift off zero
  netting to near-zero change ≈ P(importation) × P(no sustained spread) × 0.7, the 0.7 allowing for
  weekly-snapshot reporting lag, for a Congolese case detected at the border being attributed to DRC,
  and for Uganda's frozen in-repo series → 0.038, 0.070, 0.089, 0.107 × 0.7 ≈
  **0.03, 0.05, 0.06, 0.08**.
* `peak_decline` = a small flare that has already peaked and is receding at the horizon, requiring both
  a flare and its resolution ≈ **0.01, 0.01, 0.02, 0.02**.
* A formal end-of-outbreak declaration is **not** a regime change in the incidence curve and is
  excluded (it has already happened).

### 4.2 Uganda probabilities

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-23 | 26 | 0.95 | 0.03 | 0.01 | 0.01 | 0.05 |
| +2 | 2026-08-30 | 33 | 0.91 | 0.05 | 0.01 | 0.03 | 0.09 |
| +3 | 2026-09-06 | 40 | 0.86 | 0.06 | 0.02 | 0.06 | 0.14 |
| +4 | 2026-09-13 | 47 | 0.82 | 0.08 | 0.02 | 0.08 | 0.18 |

Slightly lower than last round at the short end (0.06 → 0.05 at +1) because the zero streak has
extended by another week, and slightly higher at the long end (0.16 → 0.18 at +4) because the DRC
source epidemic is 17.5% larger, has resumed accelerating, and the DRC-side border network is being
disrupted by unpaid-provider strikes.

**Deaths** (a change requires a *new* death in a country whose last death was 2026-05-28; with a
Ugandan case fatality of 2/20 = 10% among confirmed cases, it is strictly rarer and later than a case
change)

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-23 | 26 | 0.97 | 0.01 | 0.01 | 0.01 | 0.03 |
| +2 | 2026-08-30 | 33 | 0.95 | 0.02 | 0.01 | 0.02 | 0.05 |
| +3 | 2026-09-06 | 40 | 0.93 | 0.03 | 0.01 | 0.03 | 0.07 |
| +4 | 2026-09-13 | 47 | 0.91 | 0.04 | 0.01 | 0.04 | 0.09 |

---

## 5. Leading indicators to watch (would revise these numbers fastest)

1. **National samples analysed versus confirmations.** 326 (7 Aug) → 516 (11 Aug) at 20.7–22.9%
   positivity. If throughput plateaus near ~500/day and positivity keeps easing, the reported case curve
   flattens mechanically and `plateau` should rise above 0.35; if positivity climbs back above ~28% on
   ≥450 samples/day, `reacceleration` rises sharply.
2. **North Kivu daily confirmations, occupancy and case fatality.** 81 → 116 cases/week (+43%),
   suspected-case beds at 100% of a base only just raised 141 → 206, provincial case fatality 71.4% →
   69.9%. This is now the single most important upward driver, having replaced Haut-Uélé.
3. **Bunia.** 16 new cases on 14 August, **41** on 15 August (nearly half of Ituri's 89), cumulative
   1,157/352. Two more days above ~35 would push `reacceleration` above 0.25.
4. **IPC ring coverage in Ituri.** 21 of 171 opened on 15 August (12%), with a decontamination-workers'
   strike at Nizi, refusals at Kilo, insecurity at Komanda and only nine kits distributed. A recovery
   above ~50% would be the first genuine control improvement; continued collapse locks in growth.
5. **The unpaid-provider strikes.** Point-of-entry providers in Ituri, North Kivu and Haut-Uélé; six
   Haut-Uélé control points already off-reporting. Resolution or spread will move both the transmission
   read and the reported series.
6. **Community-death share of confirmed deaths.** 74.6% (11 Aug) → 52.8% → 46.7% → 65.5% → 62.3%
   (15 Aug). A sustained fall below ~45% is the standard precursor of a genuine peak.
7. **Death allocation and reconciliation.** 84 → 98 → **130** unallocated Ituri treatment-centre deaths;
   Haut-Uélé cumulative harmonised on 12 August. Each step breaks the reported death series.
8. **New geographic units.** Bas Uélé (Buta) entered on 12 August and Tshopo HZ on 13 August; Tshopo
   and Bas-Uélé transmit no alert or laboratory data at all. A seventh province, or Tshuapa, would be a
   step change in the reported series.
9. **Vaccination.** Still none: PARTNERS 60 participants and EBO-PEP 41 on 5 August, "no vaccination
   data reported" for Ituri. An actual ring-vaccination rollout inside the window would be the first
   genuine curve-bender of the outbreak and would raise `peak_decline` at +3/+4.
10. **Bed base versus census.** Ituri 991 beds with 548 patients (55.3%), North Kivu 206 with 170
    (82.5%), Kasenyi and Mongbwalu ETCs newly opened. Falling occupancy on a rising base would be the
    cleanest non-artifact evidence of a real turn.
11. **Uganda:** any alert or positive at Bwera/Arua/Kasenyi, any positive among cross-border truck
    drivers, whether Mahagi/Aru/Ariwara/Tchomia resume reporting cases, and whether the DRC-side
    point-of-entry strikes reach the Ituri border sites.

## 6. Key uncertainties

* **How much of the W33 case rise is laboratory throughput.** Samples rose +24% (mean) to +58% (peak)
  while positivity stayed flat at 20.7–22.9%. If the whole increment were throughput, the underlying
  case regime would be a plateau and `plateau` would deserve ~0.35–0.40 rather than 0.22 at +1. The
  reason I do not go there is that deaths rose 20–24% in the same week, alerts +35%, contacts +42% and
  Ituri's isolation census +46% from its 11 August trough — throughput cannot produce those.
* **The CSV column swap of §1.1c and the missing 8 August row (§1.1b).** Both were resolved against
  `spread_summary.json` (INSP SitRep N°086/090/091/092 plus Africa CDC brief No. 83), but the whole
  death read depends on that reconciliation. Taking the CSV literally would have shown deaths falling
  from 2,128 to 634.
* **W33 is a six-day observation.** The full-week projection (664 cases, 377 deaths) rests on the W32
  Mon–Sat share (84.97% for cases, 83.22% for deaths). Using the flat-daily-mean alternative gives 658
  and 366, ratios 1.136 and 1.204 instead of 1.147 and 1.241 — the qualitative read is unchanged across
  that range, and 14–15 August may still be revised upward.
* **The 272-case / 174-death harmonisation** still sets the W30 baseline (it does not touch the
  W31→W32→W33 comparisons that carry this round's weight).
* **Generation-time convention.** Tg = 14 d is a convention; with Tg = 12 d the last-week case Rt proxy
  on the ISO comparison is exp(0.01959×12) = 1.26 and with Tg = 16 d it is 1.37. The qualitative read
  (Rt clearly >1 on every window, short windows above long ones) is robust across that range.
* **No WHO weekly since data as of 2 August**, so the mid-August acceleration has no independent
  weekly-authoritative confirmation; it rests on INSP daily reports corroborated by Africa CDC only
  through 9 August, in decks with documented internal inconsistencies.
* **Uganda's inclusion is a judgement call** — formally closed and past 42 days, so a strict reading of
  the inclusion rule would exclude it. Its hazard is estimated from two events with an eight-week zero
  streak and its input files have been frozen since 21 July, so the anchor may be stale rather than
  genuinely zero-incidence; these remain the least well-constrained figures in the forecast.
* **Insecurity remains two-sided**: 17 North Kivu problem health areas, a burial blocked at
  Epulu/Zunguluka, patient absconding at Masereka. It sustains transmission while suppressing reported
  counts, so a deterioration could move the reported curve either way.

## 7. Self-check

* `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. OK
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact). OK
* All probabilities in [0.01, 0.97]; no 0.00 and no 1.00. OK
* Death regime-change probability <= case regime-change probability at every horizon:
  DRC 0.38<0.48, 0.46<0.55, 0.51<0.59, 0.55<0.62; Uganda 0.03<0.05, 0.05<0.09, 0.07<0.14, 0.09<0.18. OK
* Each cell is an endpoint comparison versus the anchor trajectory; no monotonicity imposed across
  horizons (DRC `continued_trend` falls while `plateau` and `peak_decline` rise and `reacceleration`
  eases; DRC deaths `reacceleration` rises then falls). OK
* 40 rows per country, 80 rows total plus header; header matches
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`. OK
* Horizon dates verified as Sundays (2026-08-02 is a Sunday per WHO weekly 12; +21/+28/+35/+42 gives
  08-23, 08-30, 09-06, 09-13) and all fall on/after forecast_date 2026-08-18; the Sunday 2026-08-16
  precedes forecast_date and is correctly excluded. OK
* `days_from_anchor`: DRC 8/15/22/29 from 2026-08-15; Uganda 26/33/40/47 from 2026-07-28. OK
* Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/*.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/context-summaries/screened_reports.json`, `data/npi-summaries/npi_summary.json` or
  `data/pharma-summaries/pharma_summary.json`. OK
