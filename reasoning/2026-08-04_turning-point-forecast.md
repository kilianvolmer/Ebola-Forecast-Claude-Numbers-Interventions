# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak (DRC; Uganda post-closure)

**forecast_date:** 2026-08-04 (from run context; no clock available)
**Output CSV:** `forecasts/turning_points/2026-08-04.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** `reasoning/2026-07-28_turning-point-forecast.md` — used as a prior and explicitly updated, not copied.

This forecast estimates the **probability that the shape of the reported curve changes** at four
point-in-time weekly snapshots. It is a regime classification, not a count forecast, and says nothing
about the level of cases/deaths, spillover risk, or under-ascertainment.

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC cumulative confirmed cases/deaths/recoveries, daily, 2026-05-14 → **2026-08-02**; validated-suspected, isolation and contacts-seen columns |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data GitHub, INSP sitrep processed series); confirms upstream `latest_date` 2026-08-01, with the 2026-08-02 row added from the INSP report screened 2026-08-04 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda cross-section at **2026-07-21 and 2026-07-28** (identical rows) |
| `data/context-summaries/screened_reports.json` | Report calendar; newest documents = INSP daily reports for 2026-07-30, 07-31, 08-01, 08-02 and Africa CDC briefs for 07-30, 07-31, 08-01; newest WHO AFRO weekly = **2026-07-26** |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 560-568), Ituri (1136), Mongbwalu (1559), Rwampara (1982), Bunia (2425), Uganda (2629-2637), North Kivu (3655), Butembo (3958), Katwa (4306), Nia-Nia (8873) |
| `data/context-summaries/context_summary.json` | Alert/investigation record (line 5361), laboratory & positivity record (5870), data-quality/harmonisation record (3477), contact-follow-up record (3981), epidemic-curve record (15025), health-worker (442), decontamination (832), IPC (1604), funding (2013), security (2327), mobility/cross-border (2790), points of entry (4310), risk assessment (4481) |
| `data/npi-summaries/npi_summary.json` | Alert management (448), contact follow-up (1020), safe burials (1493), testing (1946), bed capacity (2702), isolation (3370), IPC (3803), point-of-entry screening (4261), decontamination (5075) |
| `data/pharma-summaries/pharma_summary.json` | Free-of-charge care (273), bed capacity (757), isolation/case management (1285), case-management kits (1628), research/vaccination pillar (3361, 3517) |

**Authority rule applied.** INSP (national MoH institute) daily situation reports and WHO AFRO weekly
external situation reports are authoritative; Africa CDC executive briefs are corroboration only. All
weekly incidence below is built from the **INSP national cumulative series** (a single source), never
by mixing a WHO-weekly figure with a daily figure inside one ratio. Uganda's end-of-outbreak
declaration is a **national MoH** act (relayed by Africa CDC), so it is treated as authoritative even
though the relaying source is an aggregator.

**Reporting calendar.** WHO AFRO weekly reports in this outbreak are dated 2026-07-05, 07-12, 07-19
and **07-26** (`screened_reports.json`, and the spread record's "weekly external situation report 11,
with data as of 26 July 2026") — all Sundays. Week-endings are Sundays, confirming the instruction.
2026-08-02 is a Sunday and lies *before* forecast_date, so the four weekly week-endings on/after
2026-08-04 are **2026-08-09, 2026-08-16, 2026-08-23, 2026-08-30**. ISO weeks: W30 = 20–26 Jul,
W31 = 27 Jul–2 Aug (consistent with INSP's own onset-curve language "sustained transmission over
weeks 25 to 30", `context_summary.json` line 3477).

---

## 2. Countries included / excluded

**Included:**

* **DRC** — `status: active`, last confirmed case **2026-08-02**, **51 of 140** health zones affected
  in five provinces (Ituri, North Kivu, South Kivu, Haut-Uélé, Tshopo), Lubero (North Kivu) newly
  affected on 2 August. Fully active; the primary object of this forecast.
* **Uganda** — **now formally closed.** Uganda's Ministry of Health declared the outbreak **over on
  2026-07-28** (Africa CDC executive brief No. 71 for reporting date 27 July, repeated in briefs
  No. 74/75/76 for 30–31 Jul and 1 Aug); `spread_summary.json` records `status: "ended"`, last
  confirmed case 2026-06-21, and states that "any later confirmed case in the country would
  constitute a re-introduction".
  Under a **strict** reading of the inclusion rule ("not formally closed") Uganda would now be
  **excluded**. I nevertheless retain it, and flag the tension explicitly, because: (i) the launching
  brief asks for DRC "and cross-border Uganda"; (ii) the *authoritative WHO* accounting as of
  2026-07-26 put Uganda on **Day 10 of a 42-day countdown begun 2026-07-16**, which does not complete
  until ~2026-08-27, so three of the four horizons lie inside the internationally recognised window
  and the declaration on 28 July is 30 days early on that clock (37 days after the last confirmed case
  of 21 June, not 42 — an internal inconsistency worth flagging); (iii) both WHO (26 Jul) and Africa
  CDC (1 Aug) continue to assess Uganda at high risk of re-introduction via Mahagi/Aru/Ariwara. The
  regime question for Uganda is therefore well posed as **P(renewed sustained transmission)**, and its
  probabilities are set low and consistent with a closed, zero-incidence country.

**Excluded:**

* **France** — single imported case (physician, confirmed 2026-06-24), no secondary transmission;
  excluded as a single imported/recovered case.
* **Germany** — single imported case (aid worker medevaced 2026-07-12, destination not even named in
  the Africa CDC briefs, so `spread_summary.json` creates no country record); excluded as a single
  imported case.
* **South Sudan, Tshuapa Province etc.** — preparedness/at-risk only; one sample referred from
  Tshuapa on 22 July tested negative. No cases, so no country/regime rows.

---

## 3. DRC — anchor and growth arithmetic

**Anchor:** 2026-08-02 — **3,802 cumulative confirmed cases, 1,707 cumulative confirmed deaths**
(case fatality 44.9%), `DRC_numerical_data_daily.csv` last row, identical to INSP SitRep N°080
(`spread_summary.json` line 568). Recoveries 727, patients in isolation 707, contacts seen 14,466.

### 3.1 Two reporting artifacts must be removed first

1. **22 July harmonisation.** Cumulative cases jumped 2,536 (21 Jul) → 2,905 (22 Jul) = **+369** and
   deaths 1,033 → 1,269 = **+236**, while INSP notified only **97 cases and 62 deaths** that day; WHO
   weekly 11 states that of the 839 cases and 470 deaths added between 19 and 26 July, **272 cases and
   174 deaths were "identified through retrospective data reconciliation"**. Backfill removed:
   cases 369 − 97 = **272**; deaths 236 − 62 = **174** — exactly WHO's figures. Both weeks W30 and W31
   are computed on the harmonisation-adjusted cumulative (i.e. 3,262 − 272 = 2,990 at 26 Jul;
   3,802 − 272 = 3,530 at 2 Aug).
2. **Two entirely missing INSP report days, 28 and 29 July** (`screened_reports.json` has no INSP file
   for either). Their cases are carried in the 30 July cumulative: 3,605 − 3,360 = **245** over
   28–30 Jul (81.7/day). Because I build weeks from cumulative differences, the weekly totals are
   complete despite the gap; only the daily shape inside the week is imputed.

### 3.2 Weekly (Mon–Sun) confirmed cases, harmonisation-adjusted

| ISO week | Dates | Cases | WoW ratio |
|---|---|---|---|
| W26 | 22–28 Jun | 1,307 − 1,048 = **259** | — |
| W27 | 29 Jun–5 Jul | 1,624 − 1,307 = **317** | 1.224 |
| W28 | 6–12 Jul | 1,963 − 1,624 = **339** | 1.069 |
| W29 | 13–19 Jul | 2,423 − 1,963 = **460** | 1.357 |
| W30 | 20–26 Jul | 2,990 − 2,423 = **567** | 1.233 |
| **W31** | **27 Jul–2 Aug** | **3,530 − 2,990 = 540** | **0.952** |

(W26 uses cumulative 1,307 at 28 Jun, derived from 1,274 on 27 Jun + the 33 notified on 28 Jun, since
1,333 − 1,274 = 59 = 33 + 26; same construction as the prior round, which reproduced 259 exactly.)

**W31 is the first week-over-week fall of the outbreak.**

**Growth arithmetic, cases**
* Last week (7 d): r = ln(540/567)/7 = ln(0.9524)/7 = −0.04879/7 = **−0.00697/day**;
  halving time ln2/0.00697 = 99 days; **Rt proxy (Tg = 14 d) = exp(−0.0976) = 0.91**.
* Last 2 weeks (14 d): r = ln(540/460)/14 = 0.16034/14 = **+0.01145/day**; doubling 60.5 d;
  **Rt proxy = exp(0.1603) = 1.17**.
* Last 4 weeks (28 d, W27→W31): r = ln(540/317)/28 = 0.53284/28 = **+0.01903/day**; doubling 36.4 d;
  **Rt proxy = exp(0.2664) = 1.31**.
* Within W31 (daily: 27 Jul 98; 28–30 Jul 81.7 each; 31 Jul 69; 1 Aug 74; 2 Aug 54): first 3 days
  261 → 87.1/day, last 4 days 279 → 69.7/day, ratio 0.80 → r = ln(0.80)/3.5 = **−0.0637/day**.

**Read: the national case curve has flattened and tipped slightly negative in the newest week, after
five weeks of +7% to +36% weekly growth. The 4-week trend is still growth (Rt ≈ 1.3); the 1-week
trend is a plateau/incipient peak (Rt ≈ 0.91).**

### 3.3 Weekly confirmed deaths

Cumulative confirmed deaths at week-ends: 19 Jul 967; 26 Jul 1,437 raw → 1,263 adjusted (−174);
2 Aug 1,707 raw → 1,533 adjusted.

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W26 | 391 − 267 = **124** | — |
| W27 | 521 − 391 = **130** | 1.048 |
| W28 | 719 − 521 = **198** | 1.523 |
| W29 | 967 − 719 = **248** | 1.253 |
| W30 | 1,263 − 967 = **296** | 1.194 |
| **W31** | **1,533 − 1,263 = 270** | **0.912** |

Daily deaths in W31: 27 Jul 50, 28–30 Jul 100 (33.3/day), 31 Jul 34, 1 Aug 36, 2 Aug 50 → 270. ✔

**Further identified death backfill inside W31** (`context_summary.json` line 3477;
`spread_summary.json` lines 568, 3655, 4306): +11 North Kivu deaths on 27 Jul ("upward harmonisation
of 11 deaths across North Kivu health zones"); +7 Haut-Uélé deaths integrated on 30 Jul; and on
2 Aug a North Kivu retrospective reclassification of **+14 deaths at Katwa** and +2 at Butembo, so the
province's retained cumulative (285) diverges from the carry-forward (271). Removing ~32 backfilled
deaths gives W31 ≈ **238**, WoW **0.804**.

* Deaths last week: r = ln(270/296)/7 = **−0.01313/day**, Rt proxy **0.83**; backfill-adjusted
  r = ln(238/296)/7 = **−0.03117/day**, Rt proxy **0.65**.
* Deaths last 2 weeks: r = ln(270/248)/14 = **+0.00607/day**, Rt proxy **1.09**.
* Deaths last 4 weeks: r = ln(270/130)/28 = 0.73096/28 = **+0.02611/day**, doubling 26.6 d,
  Rt proxy **1.44**.

**Crude CFR among confirmed cases has stopped rising:** 32.1% (5 Jul) → 36.6% (12 Jul) → 39.9%
(19 Jul) → 43.9% (25 Jul) → 44.1% (26 Jul) → 44.3% (27 Jul) → 44.0% (30 Jul) → 44.1% (31 Jul) →
44.2% (1 Aug) → 44.9% (2 Aug). The 12-point climb over three weeks (a post-mortem-swab ascertainment
effect) has flattened to +1.0 point in eight days, so deaths are now tracking cases more cleanly than
they were at the last round.

**Read: deaths have turned down at least as sharply as cases (WoW 0.91 raw, 0.80 net of identified
backfill), but on a 4-week view they are still the faster-growing series (Rt proxy 1.44 vs 1.31).**

### 3.4 Independent corroboration that the case turn is at least partly real

1. **Ituri apparent test positivity fell on a larger denominator** (`context_summary.json` line 5870).
   W30: 37.2 (20 Jul), 34.8, 33.0, 32.9, 36.3, **51.3** (25 Jul, 115/224), 28.4 (26 Jul, 53/186) →
   mean **36.27%**. W31 (5 reported days): 42.2 (27 Jul, 87/206), 25.7 (30 Jul, 62/241), 27.1 (31 Jul,
   64/238), 23.1 (1 Aug, 67/290), 25.2 (2 Aug, 53/210) → mean **28.66%**. Relative change
   28.66/36.27 = **−21%**, while the mean documented sample count rose from 205 (the two W30 days with
   printed denominators) to **237** (+16%). Stripping the re-samplings INSP itemises from the W31
   numerators (11 on 31 Jul, 18 on 1 Aug, 18 on 2 Aug) gives new-case positivity of 22.3%, 16.9% and
   18.6% on those days — a fall of roughly a third. **Falling positivity on a rising denominator is
   the opposite of a testing-scale-up artifact and cannot be produced by a reporting ceiling.**
2. **Ituri isolation occupancy is decompressing, and is nowhere near its ceiling**
   (`pharma_summary.json` line 757; `npi_summary.json` lines 2702, 3370): Ituri patients in isolation
   525 (31 Jul) → 476 (1 Aug) → 468 (2 Aug) against **821 beds**, i.e. 63.9% → 58.0% → **57.0%**
   occupancy. The national isolation count has been pinned at 690–773 for three weeks, but the
   decomposition shows this is Ituri emptying while North Kivu stays over capacity — so the
   "capacity-ceiling caps reported cases" artifact that dominated last week's `plateau` reasoning is
   **not** operating in the 85–89% of the epidemic that sits in Ituri.
3. **All three of the largest foci are off their peaks** (`spread_summary.json` lines 1136, 1559,
   1982, 2425). Bunia daily: 32 (30 Jul) → 16 → 9 → 9, versus 18/24/10/17/26/23 across 20–25 Jul.
   Rwampara: 35 (25 Jul) → 7 → 6 → 11 → 11. Mongbwalu (the original epicentre): 1 → · → 5 → 2.
   Ituri provincial daily confirmations: 87 (27 Jul) → 52 → 53 → 49 → **39** (−55% from 27 Jul).
4. **Contact tracing is expanding faster than incidence.** Contacts seen 12,122 (26 Jul) → 14,466
   (2 Aug): r = ln(14,466/12,122)/7 = 0.17690/7 = **+0.02527/day** (+19.3%/week); contacts under
   follow-up 17,863 (30 Jul) → 17,472 (1 Aug) → **18,276** (2 Aug), with 510 new contacts listed in
   Ituri on 2 Aug (`context_summary.json` line 3981; `npi_summary.json` line 1020). Note this
   identifies the previously ambiguous CSV column: `national_suspected_cases_under_investigation`
   equals **contacts seen** (13,988 on 1 Aug and 14,466 on 2 Aug match the follow-up record exactly).
5. **Response scale-up is at its maximum of the outbreak**: 19 diagnostic laboratories and testing
   units plus INRB Kinshasa/Goma (WHO, 26 Jul); 1,050 beds; free-of-charge care with 163 facilities
   preselected across 137 health areas of Ituri's 36 zones; PARTNERS and EBO-PEP trial **results
   received** and teams being prepared to open activities in Nizi with WHO support (1 Aug,
   `pharma_summary.json` lines 273, 3361, 3517); Ituri safe-and-dignified-burial rate 81 of 99 death
   alerts (82%) on 2 Aug with 60 swabs.

### 3.5 Counter-evidence: North Kivu is re-accelerating and the extension provinces are blind

1. **North Kivu daily confirmations rose through W31**: 11 (27 Jul) → 15 (30 Jul) → 12 → **22**
   (1 Aug) → **18** (2 Aug); provincial cumulative 366 → 378 → 400 → 418 (retained 414 after
   reclassification). Katwa 8 → 2 → 12 → 10; Beni 7 → 4 → 3; Butembo 4 → 1 → 5. My decomposition of
   W31 puts North Kivu at ~102 of the 540 national cases (**~19% of weekly incidence** against ~10%
   of the cumulative) — the mix is shifting to the province that is *not* turning.
2. **North Kivu positivity is rising while Ituri's falls**: 7.0% (26 Jul, 8/113) → 11.0% → 10.2% →
   9.4% → **14.4%** (1 Aug, 22/153) → **13.6%** (2 Aug, 18/132); mean W31 ≈ 11.7% against 5.2–12.5%
   in W30. North Kivu alert flow **more than doubled in a day** (571 → 731) on 2 Aug.
3. **North Kivu case fatality is 66.1–66.4%** (366/242, 378/251, 400/262). A CFR that high means
   most non-fatal North Kivu cases are never confirmed; the reported North Kivu curve is a
   fatal-case curve, so the province's true incidence is materially larger than 102/week and its
   apparent size can jump the moment detection improves.
4. **North Kivu is over capacity and short of everything**: occupancy 139.0% (31 Jul) → 128.4% →
   **131.9%** (2 Aug), described by INSP as "the most acute point of tension of the national system",
   with bed capacity not reported for seven cycles; no health zone free of IPC stockouts; only 4 of
   11 zones supplied for holistic case management; reporting completeness limited to **25 of 34**
   health zones (73.5%).
5. **Geographic expansion has not stopped**: 48 affected health zones (25 Jul) → 49 (30 Jul) → **51**
   of 140 (2 Aug), with **Lubero** (North Kivu) newly affected on 2 Aug — its first case a death —
   and **Kalunguta (31 Jul) and Vuhovi (2 Aug) reporting again** after WHO had listed both among the
   six zones with no case for more than 21 days on 26 July. Tshopo has declared a fifth zone
   (Wanie-Rukula, case confirmed 29 Jul) that is still excluded from the national totals pending
   harmonisation — a pre-announced future step in the reported series.
6. **Late presentation is getting worse, not better.** Community deaths as a share of validated
   suspected cases: 28.8% (21 Jul), 31.5% (25 Jul), 33.7% (26 Jul), 33.6% (27 Jul), then 25.1%
   (94/374, 30 Jul), 40.8% (131/321, 31 Jul), 33.9% (77/227, 1 Aug), **44.7% (123/275, 2 Aug)**. In
   Ituri, 14 of the 23 confirmed deaths on 2 Aug (61%) were community deaths. Chains are still being
   found at the graveside.
7. **Contact follow-up remains far below threshold**: 75.3% (30 Jul) → 78.0% → 80.1% → **79.2%**
   (2 Aug) against a 95% operational target; three Ituri zones at 0% (Mahagi, Kambala, Boga on
   30 Jul), Bunia at **22.0% with follow-up data not transmitted** on 30 Jul, Mangala with 904
   contacts not seen, North Kivu 152–239 contacts lost to follow-up. Household decontamination within
   48 h: 39.1% (30–31 Jul), 34.6% (1 Aug), 39.0% (53/136, 2 Aug).
8. **Still no vaccine in use.** The research/innovation/vaccination pillar was, on 1 August, only
   "preparing the teams for the opening of the activities in the Nizi health zone", with a cumulative
   22 trial participants of whom 19 on product or placebo. The single most powerful curve-bending tool
   in filovirus outbreaks remains absent.
9. **Insecurity unchanged**: "insecurity and limited access (CODECO, ADF)" remains a ranked INSP
   challenge on 30–31 Jul and 1–2 Aug — and Beni, Butembo, Lubero and Kalunguta, the zones now
   re-igniting, are ADF territory.

### 3.6 Confounders that could **mimic** the turn without a transmission change

1. **Backfill-echo arithmetic (the largest single classification risk).** The W30/W31 comparison
   depends entirely on the 272-case adjustment. Sensitivity: with backfill = 200 the ratio is
   540/639 = **0.845**; with 272 it is **0.952**; with 300 it is 540/539 = **1.00**. So the *direction*
   spans "mild decline" to "exactly flat" — robust enough to call a plateau, but **not** robust enough
   to call a peak on the arithmetic alone. It is the corroborating indicators of §3.4, not this ratio,
   that carry the down-signal.
2. **Provincial reporting completeness fell inside W31.** Alert management covered only **four of five
   provinces on 1 Aug** (Haut-Uélé presented no alert slide) and only **three of five on 2 Aug**
   (Haut-Uélé no slide, Tshopo transmitted no deck at all); South Kivu transmitted nothing on 30 Jul;
   North Kivu reports from 25 of 34 zones. Haut-Uélé has **1 of 13 planned laboratories** operational
   and received/analysed only four samples on 2 Aug; Tshopo reported no specimen at all for 1 Aug.
   Haut-Uélé daily cases fell 6 → 4 → 3 → 1 across W31 — plausibly detection collapse, not control.
   Any catch-up would look like re-acceleration.
3. **Right-truncation.** The 2 August figure (54 cases from cumulative, 58 in the INSP narrative — a
   4-case internal discrepancy) is the newest and least complete day; WHO explicitly shades the most
   recent week of its onset curve as incomplete, and INSP's own curve reading still stops at "weeks 25
   to 30". W31 may be revised upward.
4. **Death backfill is active in both directions.** +11 (NK, 27 Jul), +7 (Haut-Uélé, 30 Jul), +14
   Katwa / +2 Butembo (2 Aug) inside a single week; meanwhile Ituri death alerts rose 71 → 99 and
   swabs 34 → 60 on 1–2 Aug, so *ascertainment* of fatal cases is increasing at the same time as the
   underlying series falls. The reported death series is the noisier of the two and the more likely to
   step.
5. **Bunia's specific artifact risk.** Bunia's confirmations collapsed (32 → 9/day) in the same days
   its contact-follow-up rate read 22.0% with "follow-up data not transmitted". Part of the largest
   single contributor to the national fall may be a local reporting failure.
6. **Insecurity-driven suppression.** INSP has repeatedly attached the impact "under-estimation of
   cases" to the insecurity challenge; a security-driven fall in reported counts looks identical to a
   peak.

### 3.7 Regime definitions applied to DRC (explicit, because the anchor is itself ambiguous)

The anchor state is genuinely two-sided: Rt proxy 1.31 on a 4-week window, 1.17 on 2 weeks, 0.91 on
1 week. I define the **anchor trajectory as the established 2–4-week growth path (Rt proxy ≈ 1.2–1.3,
+10 to +25%/week)** and treat W31's flattening as an *emerging, not-yet-established* signal — the
standard treatment for a right-truncated newest week in an outbreak with documented weekly
harmonisation steps. Hence:

* `continued_trend` — the growth path persists or resumes: weekly incidence at the horizon back on a
  clear rise of roughly +10%/week or more, i.e. W31 was noise/artifact.
* `plateau` — the flattening consolidates: incidence levelled off near the current ~540/week (~77/day)
  with no sustained decline. Net near-zero change relative to the anchor path.
* `peak_decline` — W30/W31 confirmed as the peak, followed by sustained decline (successive weeks
  materially below 540, WoW ≈ ≤0.85 sustained).
* `reacceleration` — a marked upward break above the anchor path (North Kivu-driven surge, a new large
  focus, or a further provincial harmonisation step).

**Sensitivity to this choice:** if instead the single latest week (Rt 0.91) is taken as the anchor
regime, then much of my `plateau` mass reclassifies to `continued_trend` and `any_substantial_change`
for DRC cases falls by roughly 0.25 at every horizon. This is stated as the dominant definitional
uncertainty of the DRC rows.

### 3.8 DRC probabilities and their justification

**Cases**

| Horizon | date | days | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-09 | 7 | 0.38 | 0.29 | 0.17 | 0.16 | 0.62 |
| +2 | 2026-08-16 | 14 | 0.33 | 0.27 | 0.24 | 0.16 | 0.67 |
| +3 | 2026-08-23 | 21 | 0.30 | 0.25 | 0.28 | 0.17 | 0.70 |
| +4 | 2026-08-30 | 28 | 0.28 | 0.23 | 0.32 | 0.17 | 0.72 |

* **`any_substantial_change` rises sharply from the prior round (0.38→0.62 at +1).** Last week's
  forecast put 0.62 on continued growth and 0.20 on plateau at the 2026-08-02 snapshot; the outcome
  was WoW 0.952 — i.e. the plateau branch verified and the modal call did not. That miss is the main
  reason mass is moved off `continued_trend` here, on top of the new independent evidence
  (positivity −21% on +16% samples; Ituri occupancy 63.9%→57.0% at 57% of capacity; Bunia 32→9/day).
* **`plateau` is the leading alternative at short lead (0.29 at +1) and decays to 0.23.** One flat
  week is more likely to be followed by another flat week than by an immediately establishable
  sustained decline; and the composition — Ituri falling ~−25%/week while North Kivu rises
  ~+35%/week from ~19% of weekly incidence — mechanically produces a shelf rather than a clean fall.
  Explicit mixture check: Ituri 424×0.75 = 318, North Kivu 102×1.35 = 138, Haut-Uélé ~14 → ~470,
  i.e. W32/W31 ≈ 0.87 — a soft decline, not a clear peak.
* **`peak_decline` climbs 0.17 → 0.32** because a *clear peak followed by sustained decline* needs two
  to four consecutive down weeks to be visible, which only the longer horizons allow, and because the
  Ituri turn (85–89% of the epidemic) is corroborated by three mutually independent indicators. It is
  held below 0.35 even at +4 because it requires Rt < 1 in **both** Ituri and North Kivu with no
  vaccine, 79% contact follow-up, 45% of validated suspected cases being community deaths, and three
  newly affected/reactivated zones in the anchor week.
* **`reacceleration` is held flat at 0.16–0.17**, essentially unchanged from the prior round despite
  the down-turn, because the upward drivers are now *more* concrete than a week ago: North Kivu daily
  cases 11→22, positivity 7.0%→14.4%, alert flow doubling in a day, 132% bed occupancy, 66% CFR
  implying large hidden incidence, Lubero newly affected and Kalunguta/Vuhovi reactivated; plus the
  pre-announced Wanie-Rukula integration and the Haut-Uélé/Tshopo detection gap, either of which would
  create an upward step. It does not rise with horizon because more time also means more time for the
  Ituri decline and the response scale-up to dominate the national total.
* Non-monotonic structure is intentional and permitted: `plateau` falls while `peak_decline` rises;
  `reacceleration` is essentially flat with a small late tilt.

**Deaths** — same direction, damped and lagged 1–3 weeks; every death regime-change probability is
strictly below the case one at the same horizon.

| Horizon | date | days | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-09 | 7 | 0.48 | 0.28 | 0.12 | 0.12 | 0.52 |
| +2 | 2026-08-16 | 14 | 0.40 | 0.28 | 0.18 | 0.14 | 0.60 |
| +3 | 2026-08-23 | 21 | 0.35 | 0.26 | 0.24 | 0.15 | 0.65 |
| +4 | 2026-08-30 | 28 | 0.31 | 0.24 | 0.29 | 0.16 | 0.69 |

Reasons for the damping relative to cases, beyond the lag rule:
* The **4-week death growth rate is still the higher of the two** (r = +0.0261/day, Rt proxy 1.44, vs
  +0.0190 and 1.31 for cases), so deaths carry more momentum into the window even if cases level off.
* **Death backfill is demonstrably recurrent** (+11, +7, +14/+2 within one week), and Ituri death
  alerts and swabs are both rising (71→99 alerts, 34→60 swabs) — both push the reported death series
  around independently of mortality, which favours `continued_trend` at short lead and spreads
  probability at long lead.
* Offsetting these: the CFR plateau at ~44% since 25 July means the ascertainment inflation that made
  deaths grow faster than cases through July has stopped, and the raw death WoW (0.912) is already
  below the case WoW (0.952) — 0.804 net of identified backfill — so deaths may in fact have turned
  simultaneously rather than late. This is why `peak_decline` for deaths reaches 0.29 by +4.

---

## 4. Uganda — anchor and read

**Anchor:** 2026-07-28 — **20 cumulative confirmed cases, 2 confirmed deaths**
(`numerical_data_uganda_cases.csv` last row; `numerical_data_uganda_numerical_values.csv` row 3).

Arithmetic: last new confirmed case **2026-06-21** (cumulative 19 → 20). From 2026-06-22 to the
anchor there are **37 consecutive days of zero new confirmed cases**; to forecast_date, **44 days**.
Weekly incidence has been 0 for six consecutive weeks, so no ratio, no r, and Rt undefined/0 in the
reported data.

Cross-section at both 2026-07-21 and 2026-07-28 (**identical in every column** — the file is carrying
forward, so the last week adds no information beyond "no new cases"): `active_contacts_under_follow_up`
**0**; `contacts_completed_21_day_follow_up` **821** of `contacts_listed_all_time` **831**;
`current_admissions` **0**; `recoveries` **18**; `cumulative_deaths` **2** (18 + 2 = 20, every case
resolved); `total_persons_tested` **2,482** → **0.81% positivity**; `alerts_verified` 594 of 604;
`travellers_screened` 5,465; `imported_cases` 15, `local_cases` 5. Africa CDC briefs for 30–31 Jul and
1 Aug confirm no patient in isolation and no contact under follow-up.

**Status: formally ended** (MoH declaration 2026-07-28), so the salient regime change is
`reacceleration` = a **re-introduction that seeds renewed sustained transmission**. The second
confirmed death dates to 2026-05-28, ~9.6 weeks before forecast_date.

### 4.1 Balance of forces

*Upward:*
* The DRC source epidemic is **18.8% larger** in cumulative terms than at the last round (3,802 vs
  3,200) and **3.6x** its size on the date of Uganda's last case (1,048 on 21 Jun).
* DRC zones on or near the Ugandan border remain affected (Mahagi, Aru, Ariwara); WHO (26 Jul) and
  Africa CDC (1 Aug) both keep the cross-border risk assessment high, citing the
  Ariwara–Aru–Mahagi corridor toward West Nile and the Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert)
  and Beni–Kasindi routes. Tchomia reported 2 cases on 2 Aug.
* Uganda's own history is **repeated importation along trucking corridors** (May index cluster via
  Hoima/Kampala; 19–21 June truck driver), and the May cluster shows an importation can seed real
  local transmission (5 local cases, 4 health-worker cases).
* The **declaration is early on WHO's own clock**: WHO put Uganda on Day 10 of a 42-day countdown
  begun 16 July as of 26 July, which completes ~27 August; 28 July is 37 days after the last
  confirmed case, not 42. An early closure raises, slightly, the chance of a missed chain.
* Ugandan border-district surveillance intensity is not re-reported after closure, and the two mobile
  laboratories' status after 28 July is not stated in-repo.

*Downward:*
* **Six consecutive weeks with zero importations** despite a source epidemic that tripled and then
  grew a further 19% — the strongest available evidence that the current hazard is far below the
  early-outbreak rate.
* All 831 listed contacts completed 21 days with no linked case; zero contacts, zero admissions,
  0.81% positivity on 2,482 tests; every one of the 20 cases resolved.
* Formal closure implies the national authority is satisfied on 42-day grounds; DRC-side border
  screening is at 100% activation in Ituri (60/60) and North Kivu (18/18) with 266,159 travellers
  passing monitored points on 1 Aug at 98.1% screened, and **only two border alerts nationally** that
  day, both in North Kivu.
* The Ituri border side of the epidemic is the part that is now declining (Ituri daily confirmations
  87 → 39; Mahagi absent from the daily zone lists across W31).

**Explicit hazard arithmetic.** Detected-importation hazard set at **λ ≈ 0.07/week** (down from 0.08
last round: two detected introductions in the ~11.7 weeks from 15 May would give 0.17/week, but the
now-six-week zero streak and formal closure dominate; partly offset by the 19% larger source
epidemic). Time from forecast_date to horizons: 0.71, 1.71, 2.71, 3.71 weeks.
P(≥1 importation) = 1 − exp(−0.07w) = **0.05, 0.11, 0.17, 0.23**.
P(importation becomes *sustained* transmission visible in the reported series by the horizon) ≈ 0.35
unconditionally, discounted at short lead for the incubation-plus-confirmation delay before a
*secondary* case is confirmed: factors ≈ 0.10, 0.25, 0.35, 0.40 → 0.005, 0.028, 0.061, 0.092. Adding
~0.01–0.015 for an already-circulating undetected chain (justified by the early declaration) gives
`reacceleration` ≈ **0.02, 0.04, 0.06, 0.08**.
`plateau` (an isolated imported/re-introduced case reported without onward growth — a level shift off
zero netting to near-zero change) ≈ P(importation) × P(no sustained spread) ≈ **0.04, 0.06, 0.07,
0.08**. `peak_decline` (a small flare that has already peaked and is receding at the horizon) requires
both a flare and its resolution: **0.01, 0.01, 0.02, 0.02**. A formal end-of-outbreak declaration is
*not* a regime change in the incidence curve and is excluded from these events (it has already
happened).

### 4.2 Uganda probabilities

**Cases**

| Horizon | date | days | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-09 | 12 | 0.93 | 0.04 | 0.01 | 0.02 | 0.07 |
| +2 | 2026-08-16 | 19 | 0.89 | 0.06 | 0.01 | 0.04 | 0.11 |
| +3 | 2026-08-23 | 26 | 0.85 | 0.07 | 0.02 | 0.06 | 0.15 |
| +4 | 2026-08-30 | 33 | 0.82 | 0.08 | 0.02 | 0.08 | 0.18 |

**Deaths** (a change requires a *new* death in a country whose last death was 2026-05-28; with a
Ugandan CFR of 2/20 = 10% among confirmed cases, it is strictly rarer and later than a case change)

| Horizon | date | days | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-09 | 12 | 0.97 | 0.01 | 0.01 | 0.01 | 0.03 |
| +2 | 2026-08-16 | 19 | 0.95 | 0.02 | 0.01 | 0.02 | 0.05 |
| +3 | 2026-08-23 | 26 | 0.93 | 0.03 | 0.01 | 0.03 | 0.07 |
| +4 | 2026-08-30 | 33 | 0.91 | 0.03 | 0.02 | 0.04 | 0.09 |

---

## 5. Leading indicators to watch (would revise these numbers fastest)

1. **Ituri apparent positivity at stable sample volume.** 28.7% mean in W31 on 237 samples/day versus
   36.3% on ~205. Two more weeks below ~25% at ≥220 samples/day would push DRC `peak_decline` above
   0.40; a return above ~40% would move `reacceleration` up sharply.
2. **North Kivu daily confirmations, positivity and bed occupancy.** 11→22/day, 7.0%→14.4%, 131.9%.
   This is now the single most important upward driver; North Kivu sustaining >25 cases/day, or its
   CFR falling from 66% (implying detection catching up), would flip the national read.
3. **Ituri isolation occupancy.** 57.0% of 821 beds and falling is the cleanest non-artifact evidence
   of a real Ituri turn. A reversal above ~70% would negate it.
4. **Bunia's contact-follow-up transmission.** Bunia at 22.0% follow-up with "data not transmitted"
   on 30 Jul, alongside its 32→9/day fall, is the most likely local false-turn. Restoration of Bunia
   reporting with cases rebounding would reclassify part of the fall as artifact.
5. **Whether Haut-Uélé and Tshopo resume reporting.** Haut-Uélé presented no alert slide on 1–2 Aug
   and has 1 of 13 laboratories; Tshopo transmitted no deck on 2 Aug and its fifth zone
   (Wanie-Rukula, case confirmed 29 Jul) is a pre-announced step. Any catch-up will look like
   re-acceleration and must not be read as one.
6. **Community-death share of validated suspected cases.** 44.7% on 2 Aug (123/275) and rising. A
   sustained fall below ~30% would be the standard precursor of a genuine peak; continued rise argues
   the reported fall is detection, not control.
7. **Further harmonisation steps.** North Kivu +11 deaths (27 Jul), Haut-Uélé +7 deaths (30 Jul),
   Katwa +6 cases/+14 deaths (2 Aug). Every such step creates a break in the reported series.
8. **Vaccination/EBO-PEP opening at Nizi.** Trial results received and teams being prepared on 1 Aug;
   an actual ring-vaccination rollout inside the window would be the first genuine curve-bender of the
   outbreak and would raise `peak_decline` at +3/+4.
9. **Uganda:** any alert or positive at Bwera/Arua/Kasenyi, any positive among cross-border truck
   drivers, and whether the DRC border zones Mahagi/Aru/Ariwara/Tchomia resume reporting cases.

## 6. Key uncertainties

* **The anchor-regime definition (§3.7) is the dominant uncertainty for DRC.** Treating the last week
  as the anchor regime rather than the 2–4-week growth path would cut DRC `any_substantial_change` by
  roughly 0.25 at every horizon by moving `plateau` mass into `continued_trend`. The ranking of the
  three change regimes is unaffected.
* **The 272-case / 174-death harmonisation adjustment drives the W30→W31 ratio.** Backfill of 200 vs
  272 vs 300 gives ratios of 0.845, 0.952 and 1.00. The corroborating indicators, not this ratio,
  carry the down-signal.
* **Right-truncation of W31**, two entirely missing INSP report days (28–29 Jul), a 4-case internal
  discrepancy on 2 Aug (54 from cumulative vs 58 in the narrative), and provincial coverage falling to
  three of five provinces on 2 Aug all mean W31 is the least reliable week of the series.
* **Generation-time convention.** Tg = 14 d is a convention; with Tg = 12 d the last-week DRC case Rt
  proxy is exp(−0.00697×12) = 0.92, with Tg = 16 d it is 0.89. The qualitative read (Rt ≈ 1 on the
  week, clearly >1 on the month) is robust across that range.
* **Uganda's inclusion is a judgement call** (formally closed 2026-07-28 versus a WHO 42-day clock
  running to ~27 Aug), and its hazard is estimated from two events with a six-week zero streak — a
  Poisson interval on 0 events in 6 weeks alone admits up to ~0.5/week, so the Uganda
  `reacceleration` figures remain the least well-constrained in this forecast. Its input file has also
  been carried forward unchanged since 21 July.
* **Insecurity remains a two-sided confounder**: it both sustains transmission and suppresses reported
  counts, so a deterioration could move the reported curve either way.

## 7. Self-check

* `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. ✔
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact, ±0.00). ✔
* All probabilities in [0.01, 0.97]; no 0.00 and no 1.00. ✔
* Death regime-change probability ≤ case regime-change probability at every horizon:
  DRC 0.52<0.62, 0.60<0.67, 0.65<0.70, 0.69<0.72; Uganda 0.03<0.07, 0.05<0.11, 0.07<0.15,
  0.09<0.18. ✔
* Each cell is an endpoint comparison versus the anchor trajectory; no monotonicity imposed across
  horizons (DRC `plateau` falls while `peak_decline` rises; DRC `reacceleration` is flat then tilts
  up). ✔
* 40 rows per country, 80 rows total plus header; header matches
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`. ✔
* Horizon dates verified as Sundays (2026-08-02 is a Sunday; +7/+14/+21/+28 gives 08-09, 08-16,
  08-23, 08-30) and all fall on/after forecast_date 2026-08-04. ✔
* `days_from_anchor`: DRC 7/14/21/28 from 2026-08-02; Uganda 12/19/26/33 from 2026-07-28. ✔
* Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/*.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/context-summaries/screened_reports.json`, `data/pharma-summaries/pharma_summary.json` or
  `data/npi-summaries/npi_summary.json`. ✔
