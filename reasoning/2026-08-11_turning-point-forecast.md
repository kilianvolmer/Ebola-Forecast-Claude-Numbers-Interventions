# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak (DRC; Uganda post-closure)

**forecast_date:** 2026-08-11 (from run context; no clock available)
**Output CSV:** `forecasts/turning_points/2026-08-11.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** `reasoning/2026-08-04_turning-point-forecast.md` — used as a prior and explicitly updated, not copied.

This forecast estimates the **probability that the shape of the reported curve changes** at four
point-in-time weekly snapshots. It is a regime classification, not a count forecast, and says nothing
about the level of cases/deaths, spillover risk, or under-ascertainment.

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC cumulative confirmed cases/deaths/recoveries, daily, 2026-05-14 → last row labelled **2026-08-08**; validated-suspected, isolation and contacts-seen columns |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data GitHub, INSP sitrep processed series); documents the failed 2026-08-07 fallback (SitRep N°85) and the corrupt 2026-08-06 extraction |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register (no entries after 2026-07-28; no effect on this round) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (unchanged since last round) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda cross-section at **2026-07-21 and 2026-07-28** (identical rows; unchanged) |
| `data/context-summaries/screened_reports.json` | Report calendar; newest = INSP daily reports for 2026-08-05/06/07 and Africa CDC briefs for 2026-08-04/05/06/07 (all screened 2026-08-11); newest **WHO AFRO weekly = data as of 2026-08-02** (screened 2026-08-07) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 615-623), Uganda country record (2829-2837) and the affected-zone/province narrative through INSP SitRep N°085 and Africa CDC brief No. 82 |
| `data/context-summaries/context_summary.json` | Laboratory & positivity record (line 6256-6260), data-quality/harmonisation record (3703-3707), points-of-entry record (4611-4615), Haut-Uélé community-reach record (19273-19277), Ituri research/vaccination record (19348-19352) |
| `data/npi-summaries/npi_summary.json` | Contact-listing and follow-up record (line 1085), isolation/treatment-capacity record (line 2882) |
| `data/pharma-summaries/pharma_summary.json` | EBO-PEP / PARTNERS trial record (line 3672) |

**Authority rule applied.** INSP (national MoH institute) daily situation reports and WHO AFRO weekly
external situation reports are authoritative; Africa CDC executive briefs are corroboration only. All
weekly incidence below is built from the **INSP national cumulative series** (a single source), never
by mixing a WHO-weekly figure with a daily figure inside one ratio. Uganda's end-of-outbreak
declaration is a **national MoH** act (relayed by Africa CDC) and is corroborated by WHO's own 42-day
accounting in weekly report 12, so it is treated as authoritative.

**Reporting calendar.** WHO AFRO weekly reports in this outbreak are dated 2026-07-05, 07-12, 07-19,
07-26 and **08-02** (weekly external situation report 12, "data as of 2 August 2026") — all Sundays.
Week-endings are Sundays, confirming the instruction. 2026-08-09 is a Sunday and lies *before*
forecast_date 2026-08-11 (a Tuesday), so the four weekly week-endings on/after forecast_date are
**2026-08-16, 2026-08-23, 2026-08-30, 2026-09-06**. ISO weeks used below: W30 = 20–26 Jul,
W31 = 27 Jul–2 Aug, W32 = 3–9 Aug.

### 1.1 Anchor-date reconciliation (new this round; matters)

The DRC CSV's last row is labelled **2026-08-08** with 4,209 cases / 1,916 deaths / 828 recoveries.
Those exact values are attributed by `spread_summary.json` to **INSP SitRep N°085 for the reporting
day of 7 August 2026** ("4,209 cumulative confirmed cases and 1,916 confirmed deaths … 89 new
confirmed cases … Ituri 73, North Kivu 12, Haut-Uélé 4") and, independently, to **Africa CDC executive
brief No. 82 for reporting date 7 August 2026** (4,209 / 1,916 / 828 recoveries). The upstream GitHub
series evidently labels that row by *publication* date; `screened_reports.json` and the metadata file
name the same document `2026-08-07_INSP_report.pdf` (report number 85). Every earlier row in the CSV
is keyed to the reporting day (e.g. 2026-08-04 → 3,973 / 1,801 = SitRep N°082 for reporting day
4 August). I therefore set **anchor_date = 2026-08-07** and treat the series as complete through
7 August with **no** data for 8 August. Reading the row as an 8 August value would silently add a
zero-increment day and bias the newest week downward.

Two further extraction artifacts in the same file are excluded, both documented in
`DRC_numerical_data_daily_metadata.json`:

* the row **2026-08-06** (cases 5, deaths 53, recovered 3, suspected 4, isolation 2) is a corrupt
  grid extraction from SitRep N°084 — the true reporting-day values are **4,120 / 1,887** per
  `spread_summary.json`;
* the row **2026-08-05** carries only `national_suspected_cases_under_investigation` = 14,673 — the
  true reporting-day values are **4,053 / 1,850** (SitRep N°083).

Using the narrative values for 5 and 6 August, the reporting-day series for W32 is **complete for
3–7 August**, which is what the arithmetic below uses.

---

## 2. Countries included / excluded

**Included:**

* **DRC** — `status: active`, last confirmed case **2026-08-07**, **53 of 140** health zones affected
  in five provinces (Ituri 28/36, North Kivu 12/34, Haut-Uélé 6/13, Tshopo 6/23, South Kivu 1/34),
  246 of 3,104 health areas. WHO's weekly report 12 (data 2 Aug) describes the outbreak as "still in
  an expansion phase", the largest Bundibugyo virus disease outbreak ever recorded and the second
  largest Ebola outbreak in history. Fully active; the primary object of this forecast.
* **Uganda** — **formally closed.** MoH declared the outbreak over on **2026-07-28**; WHO's weekly
  report 12 (data as of 2 Aug) now records Kampala's date of last case as 21 June 2026 with **42 days
  elapsed**, so the internal inconsistency flagged last round (declaration 30 days early on WHO's own
  countdown) has resolved — the 42-day clock is complete on both accountings.
  Under a **strict** reading of the inclusion rule ("not formally closed") Uganda would now be
  **excluded**. I retain it, and flag the tension explicitly, because (i) the launching brief asks for
  DRC "and cross-border Uganda"; (ii) both WHO (2 Aug) and Africa CDC keep Uganda at **high risk of
  re-introduction** from the ongoing DRC outbreak along cross-border mobility corridors; and (iii) the
  two previous rounds carried Uganda rows and the brief asks for direct comparability. The regime
  question for Uganda is therefore well posed as **P(renewed sustained transmission)**, and its
  probabilities are set low and consistent with a closed, zero-incidence country.

**Excluded:**

* **France** — single imported case (physician, confirmed 2026-06-24), no secondary transmission.
* **Germany / unnamed European destination** — single imported case (aid worker medevaced
  2026-07-12); `spread_summary.json` creates no country record because the destination is not named.
* **South Sudan, Kenya, Bas-Uélé, Tshuapa** — preparedness/at-risk only. Note that Tshopo received
  **12 samples from suspected cases coming from Bas-Uélé** on 3–4 August, still unprocessed on
  7 August; if positive this would be a *sixth DRC province*, not a new country.

---

## 3. DRC — anchor and growth arithmetic

**Anchor:** 2026-08-07 — **4,209 cumulative confirmed cases, 1,916 cumulative confirmed deaths**
(crude case fatality 1,916/4,209 = **45.5%**), 828 recoveries, 595 patients in isolation.

### 3.1 Reporting-day series used (INSP reporting days, cumulative cases / deaths)

19 Jul 2,423/967 · 20 Jul 2,473/999 · 21 Jul 2,536/1,033 · **22 Jul 2,905/1,269** · 23 Jul 2,973/1,309 ·
24 Jul 3,075/1,354 · 25 Jul 3,200/1,405 · 26 Jul 3,262/1,437 · 27 Jul 3,360/1,487 · (28–29 Jul no
report) · 30 Jul 3,605/1,587 · 31 Jul 3,674/1,621 · 1 Aug 3,748/1,657 · 2 Aug 3,802/1,707 ·
3 Aug 3,874/1,751 · 4 Aug 3,973/1,801 · 5 Aug 4,053/1,850 · 6 Aug 4,120/1,887 · **7 Aug 4,209/1,916**.

**Harmonisation adjustment (unchanged from last round, and now confirmed by WHO).** On 22 July
cumulative cases jumped 2,536 → 2,905 (**+369**) and deaths 1,033 → 1,269 (**+236**) while INSP
notified only **97 cases and 62 deaths** that day. Backfill = 369 − 97 = **272 cases** and
236 − 62 = **174 deaths**, exactly WHO's weekly-11 figures ("272 cases and 174 deaths … identified
through retrospective data reconciliation"). W30 is computed on 3,262 − 272 = 2,990 / 1,437 − 174 =
1,263. WHO's weekly report 12 explicitly attributes the *lower* proportional rise of the following
week (16.6% cases, 18.8% deaths) to **the absence of a comparable reconciliation**, so **no equivalent
batch inflates W31 or W32** — this is the single most important new confirmation of the round.

### 3.2 Weekly (Mon–Sun) confirmed cases, harmonisation-adjusted

| ISO week | Dates | Cases | WoW ratio |
|---|---|---|---|
| W28 | 6–12 Jul | 1,963 − 1,624 = **339** | 1.069 |
| W29 | 13–19 Jul | 2,423 − 1,963 = **460** | 1.357 |
| W30 | 20–26 Jul | 2,990 − 2,423 = **567** | 1.233 |
| W31 | 27 Jul–2 Aug | 3,530 − 2,990 = **540** | 0.952 |
| **W32 (part)** | **3–7 Aug (Mon–Fri)** | **4,209 − 3,802 = 407** | see below |

**Day-of-week-matched comparison (the clean one).** W31's Mon–Fri (27–31 Jul) =
3,674 − 3,262 = **412**; W32's Mon–Fri (3–7 Aug) = **407**. Ratio **407/412 = 0.988** — essentially
exactly flat. W31's Mon–Fri share of its week was 412/540 = 76.3%, so full-week W32 projects to
407/0.763 = **~533**, i.e. **W32/W31 ≈ 0.987**.

**Rolling 7-day windows (independent check, no ISO alignment):**
* Jul 18–24: 3,075 − 2,267 = 808 raw − 272 = **536**
* Jul 25–31: 3,674 − 3,075 = **599**
* Aug 1–7: 4,209 − 3,674 = **535**

**Growth arithmetic, cases**
* Last week, ISO (W31→W32): r = ln(533/540)/7 = (−0.01304)/7 = **−0.00186/day**;
  **Rt proxy (Tg = 14 d) = exp(−0.0261) = 0.97**.
* Last week, rolling (599→535): r = ln(0.89315)/7 = (−0.11300)/7 = **−0.01614/day**;
  halving 42.9 d; **Rt proxy = exp(−0.2260) = 0.80**.
* Last 2 weeks (W30 567 → W32 533): r = ln(0.94004)/14 = (−0.06184)/14 = **−0.00442/day**;
  **Rt proxy = exp(−0.0618) = 0.94**.
* Last 4 weeks (W28 339 → W32 533): r = ln(1.57227)/28 = 0.45252/28 = **+0.01616/day**;
  doubling **42.9 d**; **Rt proxy = exp(0.2263) = 1.25**.
* Daily new cases, W32: 72 (3 Aug), 99, 80, 67, 89 (7 Aug) — mean 81.4/day, no internal trend, versus
  W31's Mon–Fri mean 82.4/day.

**Read: the national case curve has now been flat for two consecutive weeks at ~535 cases/week
(~77–82/day). W31's fall was real but has not extended into a decline; W32 reproduced W31 almost
exactly. Rt proxy is ~0.94–0.97 on 1–2 weeks and still 1.25 on 4 weeks. This is a plateau, not a
peak.**

### 3.3 Weekly confirmed deaths

Cumulative confirmed deaths at week-ends: 12 Jul 719; 19 Jul 967; 26 Jul 1,437 raw → **1,263**
adjusted (−174); 2 Aug 1,707 raw → 1,533 adjusted; 7 Aug 1,916 raw → 1,742 adjusted.

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W28 | 719 − 521 = **198** | 1.523 |
| W29 | 967 − 719 = **248** | 1.253 |
| W30 | 1,263 − 967 = **296** | 1.194 |
| W31 | 1,533 − 1,263 = **270** | 0.912 |
| **W32 (part)** | **1,916 − 1,707 = 209 (Mon–Fri)** | see below |

**Day-of-week-matched:** W31 Mon–Fri (27–31 Jul) = 1,621 − 1,437 = **184**; W32 Mon–Fri = **209**.
Ratio **209/184 = 1.136**. W31's Mon–Fri share = 184/270 = 68.1%, so full-week W32 projects to
209/0.681 = **~307**, i.e. **W32/W31 ≈ 1.14**.

**Rolling 7-day death windows:** Jul 18–24 = 1,354 − 893 = 461 raw − 174 = **287**;
Jul 25–31 = 1,621 − 1,354 = **267**; Aug 1–7 = 1,916 − 1,621 = **295**.

* Deaths last week (W31→W32): r = ln(307/270)/7 = 0.12841/7 = **+0.01834/day**, **Rt proxy 1.29**.
* Deaths last week, rolling (267→295): r = ln(1.10487)/7 = **+0.01427/day**, **Rt proxy 1.22**.
* Deaths last 2 weeks (W30 296 → W32 307): r = ln(1.03716)/14 = **+0.00261/day**, **Rt proxy 1.04**.
* Deaths last 4 weeks (W28 198 → W32 307): r = ln(1.55051)/28 = 0.438595/28 = **+0.01566/day**;
  doubling **44.3 d**; **Rt proxy 1.25**.
* Daily deaths W32: 44 (3 Aug), 50, 49, 37, 29 (7 Aug). The last two days are the least complete and
  the 6 August report is internally inconsistent (cover: 15 new deaths; key messages: 42; cumulative
  difference: 37), so the within-week fall should not be over-read.

Crude CFR among confirmed cases: 44.9% (2 Aug) → 45.1 → 45.3 → 45.7 → 45.8 → **45.5%** (7 Aug),
i.e. +0.6 points in five days after +1.0 point in the preceding eight — still creeping up, so the
post-mortem-swab ascertainment effect has not fully stopped.

**Read: deaths have NOT turned. Whereas last round the death series had fallen at least as fast as
cases (WoW 0.912), it rose ~14% in W32 on a day-matched basis and the 4-week death Rt proxy (1.25)
equals the case one. Deaths are the metric with the more clearly intact growth regime.**

### 3.4 Independent corroboration of the case plateau / down-signal

1. **Ituri apparent positivity keeps falling on a rising denominator**
   (`context_summary.json` line 6260). W30 daily values 37.2, 34.8, 33.0, 32.9, 36.3, 51.3 (25 Jul,
   115/224), 28.4 (26 Jul, 53/186) → mean **36.27%** on ~205 documented samples/day. W31: 42.2
   (27 Jul, 87/206), 25.7 (62/241), 27.1 (64/238), 23.1 (67/290), 25.2 (53/210) → mean **28.66%** on
   **237**/day. W32: 23.3 (3 Aug, 64/275), 36.8 (4 Aug, 91/247), 23.6 (5 Aug, 70/297), 20.8 (6 Aug,
   42/202) → mean **26.1%** on **255**/day. Three-week relative fall 26.1/36.27 = **−28%** while mean
   documented samples rose 205 → 255 (**+24%**). Falling positivity on a rising denominator cannot be
   produced by a testing ceiling or a backlog dump.
2. **Ituri isolation capacity is decompressing.** Ituri occupancy **57.0%** (2 Aug), **56.5%** (3 Aug)
   against capacity rising 821 → 833 (3 and 6 Aug) → **840 beds** (7 Aug, 412 confirmed + 428
   suspected). National patients in isolation fell 707 (2 Aug) → 717 → 674 (4 Aug) → **595** (7 Aug),
   **−15.8%** in five days, while recoveries rose 727 → **828** (+101 in 5 days, 20.2/day).
3. **North Kivu's re-acceleration — last round's chief upward driver — has stalled.** Provincial daily
   confirmations were 11 (27 Jul), 15, 12, 22, 18 (2 Aug), mean **15.6**; in W32 they were 12 (3 Aug),
   10, –, 11, 12 (7 Aug), mean **~11.2**. North Kivu positivity: W31 mean ≈ 11.7% (11.0, 10.2, 9.4,
   14.4, 13.6) versus W32 13.2% (14/106), 10.2% (10/98), 8.2% (11/134) → mean **≈10.5%**.
4. **Contact follow-up improved sharply.** National rate 79.2% (2 Aug) → 78.4 → 75.3 → 77.7 → **83.7%**
   (6 Aug) → **83.4%** (7 Aug, 14,923 of 17,896); **Ituri 88.9% (6 Aug) and 88.8% (7 Aug)** against
   82.1% on 2 Aug. Contacts under follow-up have stopped growing (18,276 on 2 Aug → 17,896 on 7 Aug),
   consistent with a stable rather than expanding transmission base.
5. **Case-management scale-up at its maximum:** WHO counts **1,050 beds across 33 treatment
   facilities** (2 Aug); the **120-bed Rwankole ETC** was inaugurated on 4 Aug; Nia-Nia fitting-out in
   its finishing phase; Isiro ETC functional.

### 3.5 Counter-evidence: geographic expansion has resumed and moved to the blind provinces

1. **Two new health zones in one day, in two different provinces.** 51 zones (2–4 Aug) → **53 of 140**
   on 5 Aug with **Gombari (Haut-Uélé)** and **Bafwasende (Tshopo)**, both linked to the Nia-Nia axis;
   INSP itself calls this "a geographic diffusion after several days of stability". WHO's weekly 12
   adds Kabondo and Wanie-Rukula (Tshopo) and Lubero (North Kivu) as newly affected in the week to
   2 Aug. WHO describes the outbreak as **still in an expansion phase**, with 42 of 51 zones in active
   transmission.
2. **Haut-Uélé is accelerating and is the least observed province.** Daily confirmations 6, 4, 3, 1
   across W31 versus 2 (3 Aug), 4, –, **13** (6 Aug), 4 (7 Aug) in W32; laboratory positives 2 → 4 → 7
   on 3–5 Aug. Yet only **1 of its 13 planned laboratories** is operational; there is **no standard
   Ebola treatment centre in any of its six affected health zones** (7 Aug); contact follow-up is
   **50.1%** (6–7 Aug); point-of-entry activation is **23.7–26.3%** and the province **has never
   notified a single point-of-entry alert since the start of the outbreak** — on 7 August 9 of the 15
   national border alerts were Haut-Uélé's and **none** was validated, isolated or referred.
3. **Tshopo transmitted no laboratory data at all on 7 August**, and its 12 samples from suspected
   cases arriving from **Bas-Uélé** were still only "received and unpacked" on 3–4 August. A sixth
   province entering the count would be a step change in the reported series.
4. **North Kivu remains over capacity and lethal**: 196 patients on 141 beds (**139%**) on 3 Aug;
   provincial case fatality **67.0–68.1%**, which means most non-fatal North Kivu infections are never
   confirmed, so the province's reported curve is a fatal-case curve whose apparent size can jump the
   moment detection improves.
5. **Late presentation is not improving.** Community deaths as a share of the day's confirmed deaths:
   **66.7%** (30 of 44, 3 Aug), **71.2%** (37 of 52, 4 Aug), **67.3%** (33 of 49, 5 Aug). Chains are
   still being found at the graveside.
6. **Still no vaccine.** The research/innovation/vaccination pillar reports **EBO-PEP 41 participants**
   (33 at CTE CME, 8 at CTE Elikya) and **PARTNERS 60** on 5 August; Africa CDC records "no vaccination
   data reported" for Ituri on 2, 4 and 5 August. Only 3 of 11–13 planned Ituri studies done and 4 of
   22 recommendations applied. The single most powerful curve-bending tool remains absent.
7. **Border-site continuity degraded.** On 7 August only **1 of Ituri's 18 strategic points of entry
   (5.6%)** operated without interruption; INSP attributes this to input/PPE/water stockouts,
   non-remuneration of providers and non-respect of protocol.
8. **Saturation persists inside Ituri** even at 56–57% province-wide occupancy: Nizi 272–278%,
   ISTM 123–140%, with extensions requested at Bambu, Nizi and Logo (6–7 Aug).

### 3.6 Confounders that could **mimic** a turn without a transmission change

1. **Backfill-echo arithmetic in the W30 baseline.** The W30 figure depends entirely on the 272-case
   adjustment: with backfill 200 the W30 total is 639 and W32/W30 = 0.83; with 272 it is 567 and
   0.94; with 300 it is 539 and 0.99. The *2-week* direction therefore spans "clear decline" to
   "exactly flat". The **W31→W32 comparison is free of this** (both weeks are un-reconciled per WHO),
   which is why it carries the weight this round.
2. **The elevated Jul 25–31 rolling window.** That window contains 25 Jul (125 cases), the highest
   single day of the outbreak and three days after the harmonisation. If part of that day is
   reconciliation echo, the apparent 599 → 535 fall (Rt 0.80) is overstated; the ISO-week comparison
   (0.99) is the conservative reading. I weight the ISO comparison more.
3. **Right-truncation and reporting-day incompleteness.** 6–7 August are the newest and least complete
   days; WHO continues to shade its most recent epidemiological week as incomplete; INSP still reads
   its own onset curve only as "sustained transmission over weeks 26 to 31".
4. **Pervasive internal inconsistency in the newest INSP decks** (`context_summary.json` line 3707):
   the 5 Aug report gives 1,851 vs 1,850 cumulative deaths in different tables, denies any geographic
   extension in its mapping section while its own highlights report two new zones, and compares the
   day's 80 cases with "85 the previous day" where **99** had been published; the 6 Aug report
   announces **15** new confirmed deaths on the cover and **42** in its key messages. Africa CDC states
   on 6 Aug that it **carried forward** the contacts-under-follow-up denominator and the
   health-worker/frontline case count for want of an updated value.
5. **Pre-announced upward steps.** Wanie-Rukula/Kabondo integration, the Bas-Uélé samples, and
   Haut-Uélé's repeated retrospective harmonisations (+7 deaths on 30 Jul; cumulative deaths 30 → 34
   on 2 Aug) each create a break in the reported series that will look like re-acceleration.
6. **Death backfill runs in both directions**: +11 (North Kivu, 27 Jul), +7 (Haut-Uélé, 30 Jul),
   +14 Katwa / +2 Butembo (2 Aug), then **−2** on 4 Aug (a North Kivu provincial total that exceeded
   the sum of its health zones). The reported death series is the noisier of the two and the more
   likely to step.
7. **Insecurity-driven suppression.** INSP still attaches the impact "under-estimation of cases" to
   insecurity; a security-driven fall in reported counts is indistinguishable from a peak.
8. **The CSV date-label artifact of §1.1.** Reading the last row as 8 August would insert a spurious
   zero-increment day and manufacture an apparent turn.

### 3.7 Regime definitions applied to DRC (kept identical to the two previous rounds)

The anchor state remains two-sided: Rt proxy **1.25 on a 4-week window**, **0.94 on 2 weeks**,
**0.97 on 1 week** for cases. As in the rounds of 28 July and 4 August, I define the **anchor
trajectory as the established 2–4-week growth path** (Rt proxy ≈ 1.2–1.3, +10 to +25%/week) — the
characterisation WHO itself still uses on 2 August ("still in an expansion phase") and INSP still uses
("sustained transmission over weeks 26 to 31") — and treat the two flat weeks as an *emerging,
not-yet-established* departure. Hence:

* `continued_trend` — the growth path resumes or persists: weekly incidence at the horizon back on a
  clear rise of roughly +10% to +25%/week, i.e. W31–W32 were a pause or an artifact.
* `plateau` — the flattening consolidates: incidence levelled off near the current ~535/week
  (~76/day), no sustained decline. Net near-zero change relative to the anchor path.
* `peak_decline` — W30–W32 confirmed as the peak, followed by sustained decline (successive weeks
  materially below 535, WoW ≈ ≤0.85 sustained).
* `reacceleration` — a marked upward break *above* the anchor growth path (>+25%/week, a
  Haut-Uélé/Tshopo-driven surge, a new province, or another provincial harmonisation step).

**Sensitivity to this choice (now the dominant definitional uncertainty).** After two flat weeks it is
defensible to call the plateau itself the anchor regime. Under that reading most of the `plateau` mass
reclassifies to `continued_trend` and DRC-cases `any_substantial_change` would fall to roughly
**0.30–0.40** at every horizon, with the ranking of the three change regimes unaffected. I keep the
established convention for comparability with `2026-07-28.csv` and `2026-08-04.csv` and state the
sensitivity explicitly.

### 3.8 DRC probabilities and their justification

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-16 | 9 | 0.34 | 0.36 | 0.14 | 0.16 | 0.66 |
| +2 | 2026-08-23 | 16 | 0.30 | 0.32 | 0.20 | 0.18 | 0.70 |
| +3 | 2026-08-30 | 23 | 0.28 | 0.28 | 0.25 | 0.19 | 0.72 |
| +4 | 2026-09-06 | 30 | 0.27 | 0.25 | 0.29 | 0.19 | 0.73 |

* **`any_substantial_change` rises modestly from the prior round (0.62→0.66 at +1; 0.72→0.73 at +4).**
  The departure from the growth path now has **two** weeks of support rather than one, and — decisively
  — WHO's own weekly 12 certifies that no reconciliation batch inflated the comparison. Against that,
  the plateau has *not* progressed to a decline, which is why the increase is small rather than large.
* **`plateau` is now the modal change regime and the modal outcome overall at short lead (0.36 at
  +1)**, up from 0.29. The mechanism is explicit and compositional: Ituri is falling (positivity
  −28% over three weeks on +24% samples; occupancy 56–57% of 840 beds; follow-up 88.8%), North Kivu
  has flattened (15.6 → 11.2 cases/day), and Haut-Uélé/Tshopo are rising off a small base — a mixture
  that mechanically produces a shelf. Rough mixture check for W33: Ituri ~430×0.90 = 387, North Kivu
  ~56×1.0 = 56, Haut-Uélé ~35×1.4 = 49, Tshopo ~5 → **~497**, i.e. W33/W32 ≈ 0.93 — a soft drift, not
  a clear peak. `plateau` decays to 0.25 by +4 because a shelf must eventually break one way.
* **`peak_decline` is trimmed at short lead (0.17→0.14 at +1) and held at the long end (0.32→0.29 at
  +4).** Last round's peak call did not verify: W32 reproduced W31 rather than falling. The
  down-indicators (§3.4) are stronger and longer-lived than a week ago, so the medium-horizon
  probability stays substantial, but a *clear peak followed by sustained decline* still requires
  Rt < 1 in Ituri, North Kivu **and** the two expansion provinces, with no vaccine, 83% national
  contact follow-up, ~67–71% of confirmed deaths being community deaths, and two newly affected zones
  in the anchor week.
* **`reacceleration` edges up (0.16→0.16, 0.17→0.19 at the long end).** The upward drivers changed
  character rather than disappearing: North Kivu cooled, but geographic diffusion resumed on 5 August
  into **Haut-Uélé and Tshopo**, the two provinces with 1 of 13 laboratories, no standard treatment
  centre, 50% contact follow-up, 24–32% point-of-entry activation and zero border-alert yield — i.e.
  exactly the conditions under which reported incidence steps up when detection catches up. Add the
  Bas-Uélé samples and the pending Wanie-Rukula/Kabondo integration.
* Non-monotonic structure is intentional and permitted: `plateau` falls while `peak_decline` rises;
  `reacceleration` is nearly flat with a small late tilt.

**Deaths** — same direction, damped and lagged; every death regime-change probability is strictly
below the case one at the same horizon.

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-16 | 9 | 0.52 | 0.26 | 0.08 | 0.14 | 0.48 |
| +2 | 2026-08-23 | 16 | 0.43 | 0.28 | 0.14 | 0.15 | 0.57 |
| +3 | 2026-08-30 | 23 | 0.38 | 0.26 | 0.20 | 0.16 | 0.62 |
| +4 | 2026-09-06 | 30 | 0.35 | 0.24 | 0.25 | 0.16 | 0.65 |

* **This is a genuine downward revision of `any_substantial_change` versus last round** (0.52→0.48 at
  +1, 0.69→0.65 at +4), the only such revision in the file. Last round deaths appeared to have turned
  (WoW 0.912 raw, ~0.80 net of identified backfill); in W32 they rose **+14%** on a day-matched basis
  (209 vs 184 Mon–Fri), the rolling-7-day series went 287 → 267 → **295**, the 2-week Rt proxy is 1.04
  and the 4-week 1.25, and CFR is still creeping (44.9% → 45.5%). The death growth regime is intact.
* **`plateau` is the leading death-change regime (0.26–0.28)** because the case plateau began around
  W30–W31 and the case-to-death lag of 1–3 weeks places the mechanical levelling of deaths in the
  +1 to +3 window.
* **`peak_decline` starts very low (0.08)** — it is barely credible that deaths peak and enter
  sustained decline by 16 August when they rose in the anchor week — and climbs to 0.25 by +4 as the
  case plateau propagates.
* **`reacceleration` (0.14–0.16)** is supported by demonstrably recurrent death backfill (+11, +7,
  +14/+2, −2 inside two weeks), by North Kivu's 67–68% provincial case fatality, by Haut-Uélé's
  repeated retrospective death harmonisations, and by the fact that ~two-thirds of confirmed deaths are
  post-mortem community swabs, so improving swab coverage alone can step the series up.

---

## 4. Uganda — anchor and read

**Anchor:** 2026-07-28 — **20 cumulative confirmed cases, 2 confirmed deaths**
(`numerical_data_uganda_cases.csv` last row; `numerical_data_uganda_numerical_values.csv` row 3).
Both Uganda files are **unchanged since the last round** (the cross-section rows for 2026-07-21 and
2026-07-28 are identical in every column), so the anchor does not advance.

Arithmetic: last new confirmed case **2026-06-21** (cumulative 19 → 20). From 2026-06-22 to the
anchor there are **37 consecutive days of zero new confirmed cases**; to forecast_date, **51 days**.
Weekly incidence has been 0 for seven consecutive weeks, so no ratio, no r, and Rt undefined/0 in the
reported data.

Cross-section: `active_contacts_under_follow_up` **0**; `contacts_completed_21_day_follow_up` **821**
of `contacts_listed_all_time` **831**; `current_admissions` **0**; `recoveries` **18**;
`cumulative_deaths` **2** (18 + 2 = 20, every case resolved); `total_persons_tested` **2,482** →
**0.81% positivity**; `alerts_verified` 594 of 604; `travellers_screened` 5,465; `imported_cases` 15,
`local_cases` 5. Africa CDC briefs through 7 August confirm no patient in isolation and no contact
under follow-up; the country is retained only as a historical continental total.

**Status: formally ended** (MoH declaration 2026-07-28; WHO weekly 12, data as of 2 Aug, records the
full **42 days elapsed** since the last confirmed case), so the salient regime change is
`reacceleration` = a **re-introduction that seeds renewed sustained transmission**. The second
confirmed death dates to 2026-05-28, ~10.9 weeks before forecast_date.

### 4.1 Balance of forces

*Upward:*
* The DRC source epidemic is **10.7% larger** than at the last round (4,209 vs 3,802 cumulative) and
  **4.0x** its size on the date of Uganda's last case (1,048 on 21 Jun).
* WHO (2 Aug) still assesses Uganda at **high risk of reintroduction**, and Africa CDC continues to
  flag the Mahagi/Aru/Ariwara border zones; the Ariwara–Aru–Mahagi corridor towards West Nile and the
  Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert) and Beni–Kasindi routes remain named.
* **Border-site continuity on the DRC side degraded**: only **1 of Ituri's 18 strategic points of entry
  (5.6%)** operated without interruption on 7 August, attributed to stockouts of inputs, PPE and water
  and to non-remuneration of providers.
* Uganda's own history is repeated importation along trucking corridors (May index cluster via
  Hoima/Kampala; 19–21 June truck driver), and the May cluster shows an importation can seed real
  local transmission (5 local cases, 4 health-worker cases).
* Post-closure Ugandan surveillance intensity is not re-reported in-repo; the status of the Bwera and
  Arua mobile laboratories after 28 July is not stated.

*Downward:*
* **Seven consecutive weeks with zero importations** despite a source epidemic that quadrupled — the
  strongest available evidence that the current hazard is far below the early-outbreak rate.
* The **42-day clock is now complete on WHO's own accounting**, removing last round's internal
  inconsistency and the small extra allowance I had made for a missed chain.
* All 831 listed contacts completed 21 days with no linked case; zero contacts, zero admissions,
  0.81% positivity on 2,482 tests; all 20 cases resolved.
* **The DRC expansion front has moved away from the Uganda border**: the new zones of the anchor week
  are Gombari (Haut-Uélé) and Bafwasende (Tshopo) on the Nia-Nia–Isiro–Kisangani axis, and Mahagi,
  Aru, Ariwara and Tchomia do not feature in the daily zone breakdowns for 3–7 August.
* DRC-side point-of-entry **coverage** is still 100% in Ituri (60/60) and North Kivu (18/18); WHO
  reports **253,043 travellers** passing operational sites in the week to 2 August with **98.0%**
  screened and **no confirmed case identified through point-of-entry screening**.

**Explicit hazard arithmetic.** Detected-importation hazard set at **λ ≈ 0.06/week** (down from 0.07
last round: two detected introductions in the ~11.7 weeks from 15 May would give 0.17/week, but the
now-seven-week zero streak, the completed 42-day clock and the quiet Ituri border zones dominate;
partly offset by the 10.7% larger source epidemic and the degraded point-of-entry continuity).
Time from forecast_date to horizons: 0.71, 1.71, 2.71, 3.71 weeks.
P(≥1 importation) = 1 − exp(−0.06w) = **0.042, 0.098, 0.150, 0.199**.
P(importation becomes *sustained* transmission visible in the reported series by the horizon),
discounted at short lead for the incubation-plus-confirmation delay before a *secondary* case is
confirmed: factors ≈ 0.10, 0.25, 0.35, 0.40 → 0.004, 0.025, 0.053, 0.080. Adding ~0.005–0.01 for an
already-circulating undetected chain (smaller than last round because the full 42 days have now
elapsed) gives `reacceleration` ≈ **0.02, 0.04, 0.05, 0.07**.
`plateau` (an isolated re-introduced case reported without onward growth — a level shift off zero
netting to near-zero change) ≈ P(importation) × P(no sustained spread) ≈ **0.03, 0.05, 0.06, 0.07**.
`peak_decline` (a small flare that has already peaked and is receding at the horizon) requires both a
flare and its resolution: **0.01, 0.01, 0.02, 0.02**. A formal end-of-outbreak declaration is *not* a
regime change in the incidence curve and is excluded (it has already happened).

### 4.2 Uganda probabilities

**Cases**

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-16 | 19 | 0.94 | 0.03 | 0.01 | 0.02 | 0.06 |
| +2 | 2026-08-23 | 26 | 0.90 | 0.05 | 0.01 | 0.04 | 0.10 |
| +3 | 2026-08-30 | 33 | 0.87 | 0.06 | 0.02 | 0.05 | 0.13 |
| +4 | 2026-09-06 | 40 | 0.84 | 0.07 | 0.02 | 0.07 | 0.16 |

Slightly lower than last round (0.07/0.11/0.15/0.18) despite longer lead times, because the 42-day
clock is now complete on WHO's own accounting and the zero streak has extended by a further ten days.

**Deaths** (a change requires a *new* death in a country whose last death was 2026-05-28; with a
Ugandan case fatality of 2/20 = 10% among confirmed cases, it is strictly rarer and later than a case
change)

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-16 | 19 | 0.97 | 0.01 | 0.01 | 0.01 | 0.03 |
| +2 | 2026-08-23 | 26 | 0.95 | 0.02 | 0.01 | 0.02 | 0.05 |
| +3 | 2026-08-30 | 33 | 0.94 | 0.02 | 0.01 | 0.03 | 0.06 |
| +4 | 2026-09-06 | 40 | 0.92 | 0.03 | 0.01 | 0.04 | 0.08 |

---

## 5. Leading indicators to watch (would revise these numbers fastest)

1. **Ituri apparent positivity at stable sample volume.** 26.1% mean in W32 on 255 samples/day versus
   28.7% on 237 (W31) and 36.3% on ~205 (W30). Two more weeks below ~22% at ≥240 samples/day would
   push DRC `peak_decline` above 0.40; a return above ~35% would move `reacceleration` up sharply.
2. **Haut-Uélé and Tshopo daily confirmations and laboratory throughput.** Haut-Uélé 13 cases on
   6 August, Gombari newly affected, 1 of 13 laboratories, no standard treatment centre, 50.1% contact
   follow-up, zero point-of-entry alert yield since the outbreak began; Tshopo transmitted no
   laboratory data at all on 7 August. This is now the single most important upward driver, replacing
   North Kivu.
3. **Whether the Bas-Uélé samples held in Tshopo return positive**, which would open a sixth province.
4. **North Kivu daily confirmations, positivity and occupancy.** 15.6 → 11.2 cases/day, ~11.7% → ~10.5%
   positivity, 139% occupancy. A renewed rise above ~20 cases/day, or a fall in its 67–68% case
   fatality (implying detection catching up), would flip the national read upward.
5. **Ituri isolation occupancy and the national isolation census.** 56.5–57.0% of 833–840 beds; national
   census 707 → 595 in five days. A reversal above ~70% would negate the cleanest non-artifact
   evidence of a real Ituri turn.
6. **National contact follow-up holding above 83%** (Ituri 88.8%). Its collapse back to the mid-70s
   would reopen the possibility that the plateau is detection-limited rather than transmission-limited.
7. **Community-death share of confirmed deaths.** 66.7% → 71.2% → 67.3% across 3–5 August. A sustained
   fall below ~50% would be the standard precursor of a genuine peak; a continued rise argues the flat
   case curve is detection, not control.
8. **Further harmonisation steps.** Haut-Uélé deaths 30 → 34 (2 Aug); North Kivu −2 correction (4 Aug);
   Wanie-Rukula and Kabondo pending integration. Every such step breaks the reported series.
9. **Vaccination.** Still none: EBO-PEP 41 participants and PARTNERS 60 on 5 August, "no vaccination
   data reported" for Ituri. An actual ring-vaccination rollout inside the window would be the first
   genuine curve-bender of the outbreak and would raise `peak_decline` at +3/+4.
10. **Uganda:** any alert or positive at Bwera/Arua/Kasenyi, any positive among cross-border truck
    drivers, whether the DRC border zones Mahagi/Aru/Ariwara/Tchomia resume reporting cases, and
    whether Ituri's strategic points of entry recover from 5.6% uninterrupted operation.

## 6. Key uncertainties

* **The anchor-regime definition (§3.7) is the dominant uncertainty for DRC and has grown since last
  round.** After two flat weeks, treating the plateau itself as the anchor regime would cut DRC-cases
  `any_substantial_change` from ~0.66–0.73 to roughly 0.30–0.40 by moving `plateau` mass into
  `continued_trend`. The ranking of the three change regimes is unaffected. The convention is kept
  identical to `2026-07-28` and `2026-08-04` for comparability.
* **The anchor-date reconciliation of §1.1.** If the upstream label were correct and 4,209/1,916 really
  belonged to 8 August, W32's Mon–Fri comparison would instead be a six-day one and the case ratio
  would read ~0.82 rather than 0.99 — a materially more negative picture. Two independent authoritative
  sources (INSP SitRep N°085, Africa CDC brief No. 82) put those values on **7 August**, so I use that;
  it is nevertheless a single-point dependency and the largest arithmetic risk in this round.
* **The 272-case / 174-death harmonisation adjustment** still drives the W30 baseline (backfill of 200
  / 272 / 300 gives W32/W30 ratios of 0.83 / 0.94 / 0.99), though the W31→W32 comparison is free of it.
* **Right-truncation of 6–7 August**, an INSP report (6 Aug) that gives 15 and 42 new deaths in the same
  document, a 5 Aug report that contradicts itself on both the death cumulative and the existence of a
  geographic extension, and Africa CDC carrying forward denominators for want of updated values, all
  mean W32 is provisional and may be revised upward.
* **Generation-time convention.** Tg = 14 d is a convention; with Tg = 12 d the last-week DRC case Rt
  proxy on the ISO comparison is exp(−0.00186×12) = 0.98, with Tg = 16 d it is 0.97. The qualitative
  read (Rt ≈ 1 on the week, ≈0.94 on two weeks, clearly >1 on the month) is robust across that range.
* **Uganda's inclusion is a judgement call** — formally closed on 2026-07-28 and now past 42 days on
  WHO's clock, so a strict reading of the inclusion rule would exclude it. Its hazard is estimated
  from two events with a seven-week zero streak; a Poisson interval on 0 events in 7 weeks alone admits
  up to ~0.43/week, so the Uganda `reacceleration` figures remain the least well-constrained in this
  forecast. Its input files have been carried forward unchanged since 21 July, so the anchor may itself
  be stale rather than genuinely zero-incidence.
* **Insecurity remains a two-sided confounder**: it both sustains transmission and suppresses reported
  counts, so a deterioration could move the reported curve either way.

## 7. Self-check

* `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. ✔
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact, ±0.00). ✔
* All probabilities in [0.01, 0.97]; no 0.00 and no 1.00. ✔
* Death regime-change probability ≤ case regime-change probability at every horizon:
  DRC 0.48<0.66, 0.57<0.70, 0.62<0.72, 0.65<0.73; Uganda 0.03<0.06, 0.05<0.10, 0.06<0.13,
  0.08<0.16. ✔
* Each cell is an endpoint comparison versus the anchor trajectory; no monotonicity imposed across
  horizons (DRC `plateau` falls while `peak_decline` rises; DRC `reacceleration` is nearly flat;
  DRC deaths `plateau` rises then falls). ✔
* 40 rows per country, 80 rows total plus header; header matches
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`. ✔
* Horizon dates verified as Sundays (2026-08-02 is a Sunday per WHO weekly 12; +14/+21/+28/+35 gives
  08-16, 08-23, 08-30, 09-06) and all fall on/after forecast_date 2026-08-11. ✔
* `days_from_anchor`: DRC 9/16/23/30 from 2026-08-07; Uganda 19/26/33/40 from 2026-07-28. ✔
* Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/*.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/context-summaries/screened_reports.json`, `data/pharma-summaries/pharma_summary.json` or
  `data/npi-summaries/npi_summary.json`. ✔
